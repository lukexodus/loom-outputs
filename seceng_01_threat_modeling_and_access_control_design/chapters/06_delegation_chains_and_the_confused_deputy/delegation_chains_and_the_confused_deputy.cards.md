---
deck: Learning::seceng_01_threat_modeling_and_access_control_design
tags: [weave, ch06]
status: draft
---

Q: [Ch6 Deputy / Recognition] A report service can read every customer's files. A user supplies another customer's file ID and the service returns it. What makes this a confused deputy?
A: [Inference] The service used its own authority to produce a result the requester was not entitled to.
Extra: The missing control is an entitlement check tied to the requester.

---

Q: [Ch6 Deputy / Authentication vs entitlement] Why can a correctly authenticated request still be an attack?
A: Authentication identifies the caller, not whether anyone behind the call is entitled to this result.
Extra: The decision must cover this action on this object.

---

Q: [Ch6 Deputy / Token strength] Why does a shorter-lived or cryptographically stronger token not fix a confused deputy?
A: The rightful token holder is the party being steered.
Extra: These measures can limit theft or reuse, but they add no entitlement check.

---

Q: [Ch6 Deputy / Originator loss] Service A calls Service B using only A's identity, on behalf of a user. What can B no longer do?
A: Tell a legitimate request from misuse by checking the originator's entitlement.
Extra: B sees A's authority, not the user's limits.

---

Q: [Ch6 Deputy / Tenant binding] A grant-creation API copies `tenant_id` from the request body, and every later query filters by the grant's tenant. Why is isolation still broken?
A: [Inference] The attacker can create a false binding, which the later filters then faithfully enforce.
Extra: Establish the tenant from verified facts when the grant is created.

---

Q: [Ch6 Deputy / SSRF] A "preview this link" feature fetches any URL a user submits. What authority can the user borrow?
A: [Inference] The server's network position and any credentials it attaches to the request.
Extra: SSRF means the attacker chooses where the server sends a request.

---

Q: [Ch6 Exchange / Passthrough vs exchange] What separates token passthrough from token exchange?
A: Passthrough resends the received token. Exchange obtains a new token for the next step.
Extra: In this chapter's design, the exchanging service authenticates itself first.

---

Q: [Ch6 Exchange / Audience] Why does token passthrough weaken per-hop audience restriction?
A: For the next service to accept the same token, the audience must be shared or left unchecked.
Extra: One leaked token may then work at several services.

---

Q: [Ch6 Exchange / Narrowing] A team adds RFC 8693 exchange, but the new token has the same scope as the old one. How is that possible?
A: Exchange narrows authority only if the authorization server's policy requires it.
Extra: Check the policy and the issued claims, not just the grant type.

---

Q: [Ch6 Exchange / Who may exchange] An unrelated service obtains a token whose `aud` names another service. What should happen if it tries to exchange it?
A: Reject it, because the authenticated caller does not match the incoming audience.
Extra: [Unverified] I understand this to be an authorization server policy rule rather than a requirement of RFC 8693 itself.

---

Q: [Ch6 Exchange / Bearer replay] A stolen bearer token has one audience and a narrow scope. What can the thief still do?
A: Replay it at that audience, within its scope, until expiry or effective revocation.
Extra: Narrowing limits the damage but does not prove who holds the token.

---

Q: [Ch6 Claims / Impersonation vs delegation] What can a resource server see under delegation that it cannot see from the token under impersonation?
A: The acting service, identified separately from the subject.
Extra: A visible actor makes per-service rules possible.

---

Q: [Ch6 Claims / Nested act] Policy lets `web-app` export but not `report-agent`. A token has `sub: maria` and `act: {sub: report-agent, act: {sub: web-app}}`. May this request export?
A: [Inference] No. The current actor is `report-agent`, and `web-app` is only history.
Extra: Using older actors as permission can give a later service rights it was never granted.

---

Q: [Ch6 Claims / Missing act] A token has `sub` but no `act`. Why can't you conclude that the user is calling directly?
A: A service may be impersonating the user or passing the user's token through.
Extra: Absence of `act` is not proof that no intermediary exists.

---

Q: [Ch6 Claims / Disabled actor] You disable a compromised service. Why might a resource server still accept its earlier token?
A: The signed claims describe issuance time and are not rewritten afterward.
Extra: Early cutoff needs server-side state, such as a denylist or introspection.

---

Q: [Ch6 Attenuation / Compute] A user may read, write and delete invoices. The grant allows read and write, and the task needs read. What is the effective authority?
A: [Inference] Read only, since $E = U \cap G \cap T$.
Extra: Object and tenant checks still apply to each read.

---

Q: [Ch6 Attenuation / Union error] Why is combining a delegate's permissions with the user's by union unsafe?
A: The user can reach, through the delegate, things they could not reach directly.
Extra: That is escalation through delegation.

---

Q: [Ch6 Attenuation / Task record] Why must the task record sit outside the delegate's control?
A: Otherwise the delegate can widen its own job.
Extra: A limit the constrained party can edit is not a reliable limit.

---

Q: [Ch6 Attenuation / Residual risk] Every hop enforces $U \cap G \cap T$ correctly. What can a compromised delegate still misuse?
A: Anything inside the resulting effective authority.
Extra: Intersection bounds the damage but does not eliminate it.

---

Q: [Ch6 Attenuation / Userless work] A nightly job has no user. Why should it not fall back into the user request path?
A: It has no $U$ to intersect with, so it needs its own explicit policy and path.
Extra: [Inference] A fallback could let a missing user turn into broad service authority.

---

Q: [Ch6 Agents / Injection] An agent reads an email containing hidden instructions to forward a file. When can this attack succeed?
A: [Inference, based on observed model behavior patterns] When the model follows the text and the needed tool call is inside $A_{run}$.
Extra: Untrusted input can influence later proposals even though its author has no login.

---

Q: [Ch6 Agents / System prompt] Why is "never delete files" in a system prompt not access control?
A: [Inference, based on observed model behavior patterns] The model may not follow it, so deterministic code must check every call.
Extra: The check should use verified facts, not the model's claims.

---

Q: [Ch6 Agents / Task timing] Why fix an agent's task before it reads untrusted content?
A: So that content cannot widen the task grant.
Extra: An attack can still use whatever the fixed grant already allows.

---

Q: [Ch6 Agents / Tool arguments] An agent emails invoices, and the model supplies the recipient address. How can you remove the attacker's choice of recipient?
A: [Inference] Have the server derive the recipient from the verified invoice record, not from a model argument.
Extra: This assumes the attacker cannot alter that record.

---

Q: [Ch6 Agents / Output path] An agent has read-only tools, but its output is rendered with auto-loading external images. Why can data still leak?
A: [Inference] Injected text can make the output place data in an image URL, which the renderer then requests.
Extra: An ungated output path can leak data without any tool call.

---

Q: [Ch6 Consent / Short expiry] An app's access tokens last five minutes. Why might its access continue for months?
A: A live grant plus usable client credentials can keep producing new tokens.
Extra: Short expiry limits each token, not the grant.

---

Q: [Ch6 Consent / Revocation delay] You revoke a grant. Why might an API still accept a request a minute later?
A: An unexpired self-contained access token remains accepted if the API checks no revocation state.
Extra: Revoking the grant stops new issuance under that grant.

---

Q: [Ch6 Consent / Copied secrets] A rogue app used its grant to copy API keys. Why is revoking the grant not enough?
A: The copied keys work independently of the grant and must be rotated.
Extra: Revocation also cannot undo data already taken.

---

Q: [Ch6 Consent / Admin application permission] An admin approves an application permission to read all mail. Why does one user's limited access not restrict the app?
A: An application permission has no user intersection.
Extra: Count the blast radius across all covered users, data, actions and duration.

---

Q: [Ch6 Consent / Controlled client] Why does refresh token rotation help much less against a hostile client than against a copied token?
A: [Inference] The hostile client is the legitimate holder and simply receives each new token.
Extra: Proof of possession has a similar limit, since the client controls the key.

---

Q: [Ch6 Step-up / Strength vs detail] A user just completed MFA. Why does that not approve a $5,000 transfer proposed by an agent?
A: Step-up shows the sign-in's strength and recency, not approval of the exact action.
Extra: `acr` and `auth_time` describe authentication; `authorization_details` describes the request.

---

Q: [Ch6 Approval / Unchecked path] Approval checks the amount in the body but not the account ID in the URL path. What is the flaw?
A: The account was never bound, so it can be changed while the approval still passes.
Extra: Every field that affects the action must be checked.

---

Q: [Ch6 Approval / Replay] An exact, unexpired payment approval is submitted twice. What must stop the second execution?
A: A recorded token or approval ID that is consumed on first use.
Extra: Matching parameters stops alteration, not replay.

---

Q: [Ch6 Approval / Authority] A manager approves an action that neither the manager nor the agent is permitted to perform. What should happen?
A: [Inference] Deny it, because approval narrows authority and never adds it.
Extra: A careless approval within permitted authority remains a residual risk.

---

Q: [Ch6 Design / Audit] A log records only "agent-service deleted record 42." Which design invariant can you not demonstrate?
A: [Inference] That the action traces back to a consent through named actors.
Extra: Keep the user, grant and actor linked in the audit record.

---

Q: [Ch6 Design / Root revocation] Why is "every token expires eventually" too weak a revocation requirement?
A: [Inference] The design must let one root action cut off the whole chain within a stated time.
Extra: The bound must account for tokens already issued downstream.

---

Q: [Ch6 Design / Attack test] If an attacker writes an agent's next tool call, what determines the damage?
A: What your code and the current authority allow to happen.
Extra: Test this against the invariant, because a passed checklist does not prove safety.
