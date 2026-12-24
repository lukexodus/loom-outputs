---
deck: Learning::seceng_01_threat_modeling_and_access_control_design
tags: [weave, ch05]
status: draft
---

Q: [Ch05 / Identity Model] A deploy script runs as `deploy-svc` and authenticates with a key file. Which of the three is the principal that permissions are granted to?
A: `deploy-svc`, the identity.
Extra: The script is a program and the key file is only a credential proving the identity, so either can change without redefining authority.

---

Q: [Ch05 / Code Control] Mallory cannot read a worker's credential but can replace the code the worker runs. What authority does she effectively gain?
A: Everything the worker's identity is permitted to do.
Extra: Her code executes as that identity, so control of the code is control of its permissions.

---

Q: [Ch05 / Permissions vs Behavior] A report job only ever reads, but its service account may also delete tables. If the job is compromised, is deletion in reach?
A: Yes. The account's permissions set the reach.
Extra: An attacker chooses the calls and is not limited to what the original code usually does.

---

Q: [Ch05 / Shared Identity] Two services share one service account and one is compromised. Why does sharing make containment worse?
A: Disabling the account also stops the healthy service.
Extra: The shared name also weakens attribution, because logs cannot reliably show which service acted.

---

Q: [Ch05 / Disabled vs Stopped] An identity is disabled at 10:00. Its JWT was issued at 09:55 for 15 minutes, and the API verifies JWTs locally with no revocation check. Is it accepted at 10:05?
A: Yes, until it expires.
Extra: Disabling at the issuer stops new tokens, but a local verifier never asks the issuer about old ones.

---

Q: [Ch05 / Secret Sprawl] Why does giving a static secret a longer life tend to raise the chance of a leak?
A: There is more time for it to be copied, so there are more places it can leak from.
Extra: Sprawl is dangerous because you cannot fully list, and so cannot clean up, every copy.

---

Q: [Ch05 / Leaked Key] A developer removes a committed API key in a new commit. What action actually stops a finder from using it?
A: Revoking the key.
Extra: History, clones and logs may still hold the value, so it must stop being accepted.

---

Q: [Ch05 / Blast Radius vs Exposure Window] You restrict a key from all tenants to one tenant but leave its lifetime unchanged. Which risk measure did you reduce?
A: Blast radius.
Extra: Blast radius is what a holder can reach; exposure window is how long the copy keeps working.

---

Q: [Ch05 / Tenant Authorization] An API validates a key, then acts on whatever `tenant_id` the caller sends. What check is missing?
A: A server-side check that this caller may act for that tenant.
Extra: A valid key establishes the caller, while a caller-chosen tenant lets the caller choose the blast radius.

---

Q: [Ch05 / Signed Token Revocation] Why can't a locally verified signed JWT be individually cancelled before `exp` without extra state?
A: Its signature and claims still check out; the verifier has no record that it was withdrawn.
Extra: Removing the signing key also stops it, but stops every other token signed with that key.

---

Q: [Ch05 / Client Credentials Authorization] A job's client-credentials token is valid, but the API's rules only understand user roles. What must the API add?
A: Explicit authorization rules for the client identity.
Extra: No user took part in the flow, so no person's permissions are in the token.

---

Q: [Ch05 / Grant Selection] A backend must read a calendar on behalf of the signed-in user. Client credentials or authorization code flow?
A: Authorization code flow.
Extra: Client credentials gives the client its own authority, not the user's.

---

Q: [Ch05 / private_key_jwt vs Client Secret] Token-request contents end up in a log. Why is a `private_key_jwt` client less exposed than one sending a client secret?
A: The log holds a short-lived assertion, not the long-term credential.
Extra: The private key is never sent, and `exp` plus server-enforced `jti` single use limit replay.

---

Q: [Ch05 / Assertion Audience] A client signs a `private_key_jwt` assertion to get a token for the Orders API. Whom should the assertion's `aud` name?
A: The authorization server.
Extra: The assertion is consumed there; the resulting access token is what names the Orders API.

---

Q: [Ch05 / Registration Ceiling] A job usually requests `read`, but its client registration also allows `write`. What can a thief of its private key request?
A: Both `read` and `write`.
Extra: The thief writes the token request, so registration, not normal behavior, sets the ceiling.

---

Q: [Ch05 / Secret Zero] An app moves its database password into a secrets manager, then logs in to the manager with a static token from its environment. What happened to secret zero?
A: It moved: the static manager token is now secret zero.
Extra: It disappears only if the manager can recognize the workload without a stored secret.

---

Q: [Ch05 / mTLS vs Authorization] mTLS has verified that the caller is `billing`. What should decide whether `billing` may call `DELETE /users/{id}`?
A: A deny-by-default policy on the verified caller, method and route.
Extra: mTLS supplies a trustworthy name, not the decision, and object checks still apply.

---

Q: [Ch05 / Service vs User Identity] An mTLS-verified web service sends `X-User-ID: 42`. Has the receiver verified that user 42 made this request?
A: No. It has verified only the calling service.
Extra: User and tenant claims need their own trusted evidence and authorization checks.

---

Q: [Ch05 / Federation Subject] A cloud trust policy checks only a shared CI provider's issuer and the expected audience. What restriction is essential to keep other projects out?
A: A constraint on the subject.
Extra: A shared issuer signs tokens for many callers, and a caller-chosen audience does not identify which one is asking.

---

Q: [Ch05 / Wildcard Trust] A production role is meant for one deploy job, but its subject rule wildcards every repository in the organization. What is the flaw?
A: Unintended runs from any matching repository can get the role.
Extra: Match the exact subject after checking the format your CI system really issues.

---

Q: [Ch05 / Environment Claims] A job uses the `prod` environment, so its `sub` names the environment instead of the branch. How do you keep other branches from deploying?
A: Enforce the branch separately, for example with an environment deployment-branch rule.
Extra: Matching the environment in `sub` alone proves nothing about the branch.

---

Q: [Ch05 / Trust vs Permissions Policy] Only the intended deploy job can assume a role, but the role has full admin rights. Which policy must be tightened?
A: The permissions policy.
Extra: Trust controls who gets credentials, so malicious code inside an allowed job still gets whatever permissions allow.

---

Q: [Ch05 / Federation Audit] A review marks a pipeline safe because it "uses OIDC". How should you test that claim?
A: State the security invariant, then look for a reachable run that violates it.
Extra: Federation removes a stored cloud key but does not by itself prove that only intended runs get credentials.

---

Q: [Ch05 / Audience vs Scope] A stolen read token for the Inventory API is replayed to the Payments API. Which token property should cause rejection?
A: Audience.
Extra: Scope limits the kind of action, and neither limit helps unless the receiving API enforces it.

---

Q: [Ch05 / Tenant Isolation] A token has the correct audience and `orders:read` scope. Is that enough to return any requested order?
A: No. The API must still check the tenant and the object.
Extra: Audience and scope do not by themselves say whose data may be read.

---

Q: [Ch05 / Short Expiry Limit] Tokens last 5 minutes, but an attacker keeps the ability to request new ones from a compromised job. Why does expiry not end the attack?
A: The attacker just obtains fresh tokens.
Extra: Short life limits a copied token, not a stolen ability to issue more.

---

Q: [Ch05 / Ignored Binding] A token carries a `cnf` claim, but the API never checks it. How does a stolen copy behave?
A: As an ordinary bearer token.
Extra: Sender constraint exists only where the resource server demands proof of the key.

---

Q: [Ch05 / DPoP Key Match] An API verifies each DPoP proof with the key in its header but never compares that key with `cnf.jkt`. How can a stolen token be used?
A: The attacker signs a fresh proof with their own key.
Extra: A valid signature proves possession of some key; the thumbprint match proves it is the token's key.

---

Q: [Ch05 / DPoP Replay] An attacker captures a token and its DPoP proof, and the API does not track `jti`. What can still be done?
A: Replay them to the same method and URL while the proof is within its accepted time window.
Extra: Method and URL binding narrow replay but do not make the proof single-use.

---

Q: [Ch05 / DPoP Coverage] A transfer amount in the request body is altered while the DPoP headers stay the same. Why does DPoP verification not detect it?
A: DPoP does not sign the body.
Extra: It does not sign the query string either, so message integrity must come from elsewhere.

---

Q: [Ch05 / Key Use vs Key Theft] A workload's private key cannot be exported, but an attacker runs code inside the workload. Does sender constraint stop misuse?
A: No. The attacker can use the key in place.
Extra: Non-exportability blocks taking the key elsewhere, not asking it to sign.

---

Q: [Ch05 / Client Key Theft] All access tokens are DPoP-bound, but an attacker steals the client's `private_key_jwt` login key. Why does binding not protect you?
A: The attacker can get new tokens bound to a DPoP key they control.
Extra: Binding protects issued tokens, not a stolen ability to authenticate as the client.

---

Q: [Ch05 / Certificate Header] When may an API trust a client certificate that arrives in an HTTP header?
A: Only when it comes from a verified proxy that overwrites any client-supplied value.
Extra: Otherwise a caller can forge the header, which proves no private-key possession.

---

Q: [Ch05 / Rotation vs Lifetime] A team says monthly rotation makes its static API key as safe as a short-lived token. What is the error?
A: Rotation only limits duration, and a month is still a long window.
Extra: It does not change who can copy the key or what a copy can reach.

---

Q: [Ch05 / Migration Order] While traffic is flowing from API keys to tokens, why must the verifier change before the callers?
A: It must accept both methods so each caller can move without an outage.
Extra: After every caller has moved, remove key acceptance or the old path remains open.

---

Q: [Ch05 / Unsafe Fallback] A migrated client retries with its old API key whenever token authentication fails. Why is this unsafe?
A: The old credential stays deployed and accepted.
Extra: Successful fallback can also hide that token authentication is broken.

---

Q: [Ch05 / Cutover Evidence] No API-key requests arrived this week. Why might removing key support still break production?
A: An infrequent caller may not have run yet.
Extra: Check the inventory and the rarest jobs, since silence in a short sample does not prove migration.

---

Q: [Ch05 / Publish Before Signing] Verifiers cache signing keys for 10 minutes. Why publish a new public key at least that long, plus propagation time, before signing with it?
A: So verifiers have it before they receive tokens signed by it.
Extra: A verifier with a stale cache can reject perfectly legitimate new tokens.

---

Q: [Ch05 / Retiring a Signing Key] Tokens live 15 minutes and verifiers allow 1 minute of clock skew. How long after the last old-key signature must the old public key remain?
A: At least 16 minutes.
Extra: Outstanding tokens need it; check this against the unit's $W \ge C + D + L + S$ bound, whose symbols are not defined in the anchors.

---

Q: [Ch05 / Breach vs Planned Rotation] A token-signing private key is stolen. Should the normal overlap period apply?
A: No. Stop trusting the stolen key immediately.
Extra: Overlap would keep accepting forged tokens, even though immediate removal also breaks legitimate ones.
