---
deck: Learning::seceng_01_threat_modeling_and_access_control_design
tags: [weave, ch03]
status: draft
---

Q: [Ch3 / Bearer Tokens] A service receives a valid bearer token. Why can't it conclude that the legitimate client sent the request?
A: Possession alone grants the authority, so anyone holding a copy can present it.
Extra: A signature check tests the token's origin and integrity, not who is holding it.

---

Q: [Ch3 / Replay] A service blocks exact duplicate HTTP requests. Why can a stolen bearer token still be replayed against it?
A: The thief can attach the copied token to a completely new request.
Extra: Token replay reuses the authority, not necessarily the original request bytes.

---

Q: [Ch3 / Leakage Surfaces] A developer pastes a request trace with a live `Authorization` header into a support ticket. What should responders assume?
A: Everyone who can read the ticket can use that token while it is accepted, so revoke it and remove the copy.
Extra: Deleting the pasted text alone does nothing to copies already read or forwarded.

---

Q: [Ch3 / Blast Radius vs Exposure Time] For a stolen token, how does narrowing its permissions differ from shortening its lifetime?
A: Narrower permissions limit what the thief can do; a shorter lifetime limits how long they can do it.
Extra: A short-lived, over-privileged token can still cause serious damage within its window.

---

Q: [Ch3 / JWT Payload] Why is a signed JWT an unsafe place to put a database password?
A: Anyone holding the token can decode the payload without a key.
Extra: Signing detects changes; it does not hide contents.

---

Q: [Ch3 / Decoded vs Verified] A handler base64-decodes a JWT and trusts `sub`. What attack does this permit?
A: An attacker can invent a payload naming any subject.
Extra: Claims become trustworthy only after verification with an allowed algorithm and trusted key.

---

Q: [Ch3 / Algorithm Selection] Why must the verifier, not the token's `alg` header alone, decide which algorithms are acceptable?
A: The header is attacker-controlled until verification succeeds, so it could steer the verifier into an unsafe check.
Extra: Unsigned-token and algorithm-confusion attacks exploit this; configure the allowed algorithms and key source.

---

Q: [Ch3 / Audience] Service B receives a correctly signed, unexpired token issued for Service A. Which check stops it?
A: Require `aud` to name Service B.
Extra: A trusted issuer can sign tokens meant for many recipients.

---

Q: [Ch3 / Audience vs Purpose] An email-link token has the right issuer, signature and audience. Why might the API still need to reject it?
A: It was issued for a different purpose than API access.
Extra: Each token kind needs an enforced distinction so that one cannot stand in for another.

---

Q: [Ch3 / Shared Issuer] A deployment API trusts a CI provider used by many organizations. Why is checking signature, issuer, audience and expiry still insufficient?
A: A stranger's job may pass all four; the API must also restrict the subject or workload claims to permitted jobs.
Extra: A shared issuer says who the workload is, not that your service should trust that workload.

---

Q: [Ch3 / Missing Claims] A validator checks `exp` only when the claim is present. How should a required-but-missing `exp` be handled?
A: Reject the token.
Extra: Otherwise omitting the claim also omits the restriction it was meant to enforce.

---

Q: [Ch3 / Authentication vs Authorization] A valid token identifies Alice, who requests another tenant's invoice by ID. What must still be decided?
A: Whether Alice may perform this action on that object in that tenant.
Extra: Token validation identifies the caller; it does not grant every action.

---

Q: [Ch3 / Logout] A browser deletes its token at logout. Why can an attacker's copy still work?
A: Deleting one copy changes nothing that a validating service reads.
Extra: Cutting access early requires revocation state that services actually check.

---

Q: [Ch3 / Opaque Tokens vs Self-Contained JWTs] When checking a presented token, where can an opaque token's current status be obtained that local JWT validation does not consult?
A: From the issuer, through introspection.
Extra: Caching introspection answers reintroduces a delay after revocation.

---

Q: [Ch3 / Token ID vs Token Version] All of one user's older tokens must be rejected, but their `jti`s are unknown. Which mechanism fits?
A: A per-user token version that services compare on each check.
Extra: A `jti` denylist targets known tokens; incrementing a user's version affects all of that user's older ones.

---

Q: [Ch3 / Exposure Window] Services validate JWTs with no revocation lookup. Lifetime is 15 minutes and leeway 60 seconds. What is the worst-case acceptance time after revocation?
A: 960 seconds (16 minutes), if the token was issued just before revocation and no renewal is possible.
Extra: A verifier clock running slow adds that lag to the window.

---

Q: [Ch3 / Cache Staleness] Why does a revocation cache's maximum age C stop being a bound if failed refreshes keep the old copy in use?
A: The stale answer can then be reused for as long as refreshes keep failing.
Extra: Enforce C by failing closed once the copy is too old.

---

Q: [Ch3 / Caches in Series] A service caches a gateway's answer for 45 s, and the gateway's own answer may already be 30 s old. What is the staleness bound?
A: 75 seconds, assuming both limits are enforced and the service's timer starts when it receives the answer.
Extra: Each serial layer can restart the clock on information that is already stale.

---

Q: [Ch3 / Parallel Services] Service A learns of revocation within 30 s and Service B within 300 s. What deadline can the system as a whole guarantee?
A: 300 seconds.
Extra: Access is cut off only when the slowest independently accepting service rejects it.

---

Q: [Ch3 / Denylist Size] With at most 2 revocations per second, a 900 s token lifetime and 60 s leeway, how many denylist entries bound the required retention?
A: At most 2 × 960 = 1,920 entries.
Extra: An entry can be dropped only after its token can no longer be accepted, including any clock lag.

---

Q: [Ch3 / Long-Running Work] A user starts a long export, then is offboarded. Why might a short token lifetime fail to stop it?
A: The export was authorized at the start and may never check again.
Extra: Jobs and open streams need periodic reauthorization or explicit termination.

---

Q: [Ch3 / Signing-Key Theft] Why doesn't a 5-minute token lifetime bound an attacker who has stolen the issuer's signing key?
A: The attacker can keep minting new tokens with fresh `exp` values.
Extra: Verifiers must stop trusting the key, and cached JWKS copies delay that removal.

---

Q: [Ch3 / Rotation Race] A thief refreshes first with a stolen one-time refresh token, then the real app presents the same token. What happens to the thief's access?
A: Reuse revokes the family, but already-issued self-contained access tokens work until they expire.
Extra: Immediate cutoff of those access tokens needs separate revocation state that services check.

---

Q: [Ch3 / Reuse Detection Boundary] A thief steals a refresh token, and only the thief ever refreshes it afterward. Why does rotation fail to detect this?
A: No spent token is presented a second time.
Extra: Rotation detects divergent reuse, not theft itself.

---

Q: [Ch3 / Atomic Rotation] Why must checking and spending a refresh token be one atomic operation?
A: Otherwise two concurrent uses can both succeed and create separate successors without detecting reuse.
Extra: Reuse detection relies on exactly one presentation being able to spend each token.

---

Q: [Ch3 / Reuse Evidence] Why doesn't a reused refresh token by itself prove theft?
A: It proves only a second presentation, which could be an honest retry after a lost response.
Extra: Revoking the family on reuse favors containment over keeping the session alive.

---

Q: [Ch3 / Delegated Programs] An agent acts using an employee's authority. Offboarding disables the employee's login but not the agent's token. What has the design missed?
A: Revocation must reach every program and delegated credential acting with the employee's authority.
Extra: Revoking one `jti` says nothing about other tokens in the delegation chain.

---

Q: [Ch3 / Offboarding Guarantee] Services poll a revocation list every 30 s. Why is "access ends within 30 s" not yet guaranteed?
A: A poll can fail or be delayed, so services must enforce a maximum list age and refuse when it is exceeded.
Extra: The deadline must also count any delay between the removal and its appearance in the list.

---

Q: [Ch3 / Revocation vs Authorization] A token's subject is absent from the revocation list. Why is that not enough to allow the request?
A: The list only removes access; current authorization must still grant the action.
Extra: "Not revoked" is not a permission.

---

Q: [Ch3 / Threat Model Transfer] A review marks "token revocation: done." What should you construct to test whether the control holds?
A: A concrete trace in which a removed user's copied token is still accepted after the deadline.
Extra: At each service, ask what the removal changed that the service actually reads.
