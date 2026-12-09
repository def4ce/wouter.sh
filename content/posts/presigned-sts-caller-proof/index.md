---
title: "Proving which AWS account is calling, with a presigned STS request"
date: 2026-12-09T09:32:24+01:00
draft: false
toc: false
images:
tags:
  - aws
  - iam
  - security
  - platform-engineering
categories:
---

We run a shared gateway that tenant teams register their own routes on. A tenant's infrastructure stack calls a registration function in the gateway account, through a cross-account custom resource, and the function writes a row that says "this account owns this route". That raises a simple question: which account is actually calling?

In a cross-account setup like this, the easy answer is "whichever account the payload says", and that answer is not good enough. This post is about a better one, a trick we didn't invent but found surprisingly little written about: let the caller hand you a presigned `sts:GetCallerIdentity` request, and redeem it yourself.

## The problem

The tenant side is a small function in the tenant account. It assumes a role in the gateway account and invokes the registration function with that role. By the time the call lands, the only principal the gateway can see is its own role. The tenant's account ID arrives as a field in the JSON.

In that shape, a claimed account in the payload is only a claim. Checks that happen when the role is assumed don't help much either, because the function never sees them. Unless you verify the caller inside the function, the account ID is whatever the caller wrote, and every write that trusts it is only as safe as the least careful tenant.

## The constraints

- No shared secrets. We didn't want to hand out and rotate a key per tenant.
- No credentials on the wire. The tenant must never send its access keys to us, even temporary ones.
- No new public endpoint just to learn who's calling.
- A proof for one request must not work for a different request.
- Tenants upgrade on their own schedule, so old callers have to keep working for a while.

## The pattern

STS already answers "who am I?" for anyone holding valid credentials. `GetCallerIdentity` returns the account and ARN of whoever signed the request, and it needs no IAM permission. SigV4 lets you presign a request, which turns it into a URL that anyone can send later. So the caller signs the question, and the service asks it.

![Caller presigns, service redeems at STS](caller-proof.svg)

On the caller side:

1. Build the request payload as usual: action, entry, service name, claimed account, a correlation ID.
2. Hash a canonical form of that payload, plus the exact target the call goes to. We use RFC 8785 JSON canonicalisation and SHA-256.
3. Presign `GetCallerIdentity` for the regional STS endpoint with a short expiry. Sign two headers, `host` and a custom binding header whose value is that hash.
4. Put only the presigned query string into the payload. No keys, no token in a separate field.

On the service side:

1. Parse the query string strictly. Allow only the parameters SigV4 and STS need, the right action, and exactly the two signed headers you expect.
2. Recompute the hash from the payload you actually received. Take the target from how you were invoked, not from the payload.
3. Send the request to STS yourself, with a host, path and headers you choose. The caller doesn't get to pick any of them.
4. Read the account from the response. Reject a mismatch with the claimed account, and reject your own account and the organisation's management account outright.

STS can check the signature because AWS issued the caller's temporary credentials and SigV4 is a symmetric HMAC over the request. A changed payload means the hash in your header differs from the signed one, and STS refuses. So does a proof older than its expiry. When the request is valid, AWS has just told you which account signed it.

### The detail that's easy to get wrong

Our tenant function holds two sets of credentials at the moment it signs: its own execution role and the gateway role it just assumed. It has to sign with its **own**. Sign with the assumed role and STS answers, correctly, "the gateway account". That's exactly the identity we reject.

### A sketch

This isn't our code, just the shape. The caller:

```ts
import { createHash } from "node:crypto";
import { SignatureV4 } from "@smithy/signature-v4";
import { HttpRequest } from "@smithy/protocol-http";
import { Sha256 } from "@aws-crypto/sha256-js";
import { fromEnv } from "@aws-sdk/credential-providers";
import canonicalize from "canonicalize"; // RFC 8785

export const BINDING_HEADER = "x-proof-binding";

export function bindingHash(fields: Record<string, unknown>): string {
  return createHash("sha256").update(canonicalize(fields)!).digest("hex");
}

// fromEnv() reads the function's own role, not a role it assumed later.
export async function makeProof(region: string, hash: string): Promise<string> {
  const host = `sts.${region}.amazonaws.com`;
  const signer = new SignatureV4({
    service: "sts",
    region,
    credentials: fromEnv(),
    sha256: Sha256,
  });
  const signed = await signer.presign(
    new HttpRequest({
      method: "GET",
      protocol: "https:",
      hostname: host,
      path: "/",
      query: { Action: "GetCallerIdentity", Version: "2011-06-15" },
      headers: { host, [BINDING_HEADER]: hash },
    }),
    { expiresIn: 60 },
  );
  return new URLSearchParams(signed.query as Record<string, string>).toString();
}
```

The service:

```ts
import { BINDING_HEADER, bindingHash } from "./proof";

const ALLOWED = new Set([
  "Action", "Version", "X-Amz-Algorithm", "X-Amz-Credential", "X-Amz-Date",
  "X-Amz-Expires", "X-Amz-SignedHeaders", "X-Amz-Signature", "X-Amz-Security-Token",
]);

interface Call {
  action: string;
  entry: unknown;
  service: string;
  account: string;
  requestId: string;
  proof: string;
}

export async function whoSigned(call: Call, invokedAs: string, region: string, refused: Set<string>) {
  const q = new URLSearchParams(call.proof);
  for (const key of q.keys()) {
    if (!ALLOWED.has(key) || q.getAll(key).length !== 1) throw new Error("bad proof");
  }
  if (q.get("Action") !== "GetCallerIdentity") throw new Error("bad proof");
  if (q.get("X-Amz-SignedHeaders") !== `host;${BINDING_HEADER}`) throw new Error("bad proof");

  const hash = bindingHash({
    target: invokedAs,
    action: call.action,
    entry: call.entry,
    service: call.service,
    account: call.account,
    requestId: call.requestId,
  });

  const res = await fetch(`https://sts.${region}.amazonaws.com/?${q}`, {
    headers: { [BINDING_HEADER]: hash, accept: "application/json" },
    signal: AbortSignal.timeout(2_000),
  });
  if (!res.ok) throw new Error("proof rejected by STS");

  const { Account, Arn } =
    (await res.json()).GetCallerIdentityResponse.GetCallerIdentityResult;
  if (refused.has(Account) || Account !== call.account) throw new Error("wrong account");
  return { account: Account as string, arn: Arn as string };
}
```

Use one shared library for the hash on both sides. Two hand-rolled canonicalisers will disagree on some float or Unicode escape one day, and the symptom is an "invalid signature" that nobody can explain.

### Rolling it out

We couldn't break every tenant at once, so we split the entry point. New callers invoke a separate alias of the same function, and that alias always requires a proof, except for read-only lookups. Old callers keep using the unqualified function. In warn mode those calls still succeed, but we mark their rows unverified and count them in a metric, which gives us the list of teams that still have to upgrade. Enforce mode is an IAM change, not a code change: remove the old invoke grant and IAM denies old callers before the function runs.

Proving identity is half the fix. The other half is that every write is conditional on the row's owner. A verified tenant can only change rows its own account owns, and a delete for someone else's row is a no-op.

## What we rejected

**A function URL with IAM auth.** The function would see the verified principal for free. But it's a public HTTPS endpoint, every tenant has to SigV4-sign requests to it, and the custom resource can't call it without changing the tenant side anyway. That adds an internet-facing way in to close a gap a signed STS request closes without one.

**A separate function for cross-account callers.** That gives clean separation, but it means two code paths, two deploys and two sets of alarms that have to stay in step. An alias on one function separates the entry points just as well.

**A nonce or receipt table to block replay.** The short expiry, the payload hash and the owner-conditioned writes already limit a replay to the same call, from the same account, within a minute. That call is idempotent. A table would add state, permissions and a cleanup job for no extra protection.

**Trusting the context you already have.** Conditions on the role's trust policy are worth keeping, but they are checked when the role is assumed, and the function never sees their outcome. A claimed account in the payload is just a claim. Anything the handler can't verify itself doesn't count.

## The tradeoffs

- Every write makes an extra call to STS. We give it a short timeout and one retry, and if STS is down the write fails and the deploy retries later. Registration is rare, so that's fine for us.
- Clock skew is now your problem. An expired proof almost always means the signer's clock is off, or the call was slow. Check the clock of the function that signs, not of the deploy runner, which confused us more than once.
- The proof is a bearer token for a minute. Keep the query string, the session token and the binding header out of every log line and every error that bubbles back into a deploy failure. Redact on both sides.
- A warn phase is a real window: until you enforce, callers without a proof are still taken at their word. Owner-conditioned writes shrink the damage, but only the proof closes the gap, so keep that phase short.

## When not to use it

If the caller can reach you over something that already authenticates it with IAM, such as API Gateway with IAM auth or an SQS queue policy, use that. The request context gives you the verified principal and you write nothing.

It also doesn't help when the caller isn't on AWS, or when you need finer identity than "this role in this account". And if your proof has to survive longer than a few minutes, look at a real token issuer instead.

## Prior art

We didn't invent this. The [Kubernetes AWS IAM Authenticator](https://github.com/kubernetes-sigs/aws-iam-authenticator) uses a presigned `GetCallerIdentity` URL as the bearer token for cluster access, and [HashiCorp Vault's AWS auth method](https://developer.hashicorp.com/vault/docs/auth/aws) does the same for its `iam` login type, with a header that binds the request to one Vault server. Binding the hash of the whole payload is the same idea, taken one step further.
