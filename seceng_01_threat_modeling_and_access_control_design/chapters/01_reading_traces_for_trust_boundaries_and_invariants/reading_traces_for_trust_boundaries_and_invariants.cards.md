---
deck: Learning::seceng_01_threat_modeling_and_access_control_design
tags: [weave, ch01]
status: draft
---

Q: [Ch01 / Principals] At 3 a.m., a CI job deploys to production using its own token, with no human involved. Who is the principal?
A: The CI job's identity, as the server resolves it from that token.
Extra: A principal is whatever identity the request is made as, so service accounts, jobs and agents count.

---

Q: [Ch01 / Actions] `GET /invoices/42/preview` also marks invoice 42 as approved. Which action must the permission rule cover?
A: Approving invoice 42, as well as viewing it.
Extra: Server behavior determines the action, and a harmless-looking method or path can hide a state change.

---

Q: [Ch01 / Tenant Ownership] An Acme employee requests document 881, which mentions Acme throughout but has an ownership record for Beta Co. Which tenant owns the asset?
A: Beta Co.
Extra: Follow ID → asset → ownership record → tenant; neither the content nor the caller's employer decides it.

---

Q: [Ch01 / Acting on Behalf] Why must an agent's request record both the agent and the user it acts for?
A: "Who did it" and "for whom" are separate facts, and permission or accountability can depend on either.
Extra: With only the agent's identity, its broad access can silently replace the user's narrower rights.

---

Q: [Ch01 / Verified Facts] The server validates a session cookie successfully. What has this established about the `X-Tenant-ID` header in the same request?
A: Nothing.
Extra: A check verifies only the fact it names; the header stays claimed until the server ties the user to that tenant.

---

Q: [Ch01 / Claimed vs Verified] A value arrived over HTTPS. What is the difference between what HTTPS protected and whether the value is true?
A: HTTPS protects it from others in transit; it does not stop the sender from choosing a false value.
Extra: The attacker may be the legitimate endpoint of the encrypted connection.

---

Q: [Ch01 / Client Controls] Your web app hides the "Delete" button from non-admins. Why does this not enforce who can delete?
A: The caller controls the client and can send the delete request without the button.
Extra: The server must decide using authority records that the caller cannot write.

---

Q: [Ch01 / Attacker-Controlled Input] A checkout request includes `price=100`. What should you ask before deciding whether the server may rely on it?
A: What would the caller gain by changing it, and what stops them?
Extra: If nothing stops a change, the decision must use a server-side price.

---

Q: [Ch01 / Stored Data] A user's display name is saved in your database and later placed into an AI agent's instructions. Why is it still untrusted?
A: An outsider chose its content, and storing it did not change that.
Extra: Ask who wrote a value, not only where it was read from.

---

Q: [Ch01 / Data Flow] Service A pulls a record from Service B. How do the call arrow and the data flow differ?
A: The call goes from A to B; the record flows from B to A.
Extra: A trust analysis that follows only call arrows can miss hostile data returning to the caller.

---

Q: [Ch01 / Trust Boundaries] What tells you a data flow crosses a trust boundary, even inside one private network?
A: Those able to shape the data differ from whoever controls the component acting on it.
Extra: Network location and ownership boundaries need not line up.

---

Q: [Ch01 / Confused Deputy] A report service can read every tenant's data and trusts the `tenant_id` passed by its caller. Why is this a confused deputy risk?
A: A caller can steer the service's broad access toward a tenant that caller has no right to read.
Extra: The risk combines an unchecked assumption with a powerful receiver.

---

Q: [Ch01 / Invariants] Why is "customer files must be secure" not yet a security invariant?
A: It does not say which event would count as breaking it, so it cannot be tested.
Extra: Use the shape "No principal may do X to Y unless Z."

---

Q: [Ch01 / Writing Invariants] Turn "tenants' invoices stay separate" into a testable rule for reads.
A: No principal may read an invoice unless it currently has read rights in the tenant that owns that invoice.
Extra: "Currently" closes the gap where old membership still appears to grant access.

---

Q: [Ch01 / Violation Condition] An invariant says "No principal may export a file unless Z." A request with Z false is rejected before any data leaves. Was the invariant violated?
A: No. Violation requires both that the export happened and that Z was false.
Extra: An attempted attack and a successful violation are different events.

---

Q: [Ch01 / Every-Path Scope] The public API correctly checks file access, but a nightly job emails files without checking. Does the invariant hold?
A: No.
Extra: It applies to every route to the asset, including jobs, copies, tools and agents.

---

Q: [Ch01 / Delegated Scope] You ask an agent only to summarize mail, but its grant also allows sending. What bounds the damage if it misbehaves: the task or the grant?
A: The grant, as enforced by the server.
Extra: Your intention does not remove a permission the agent actually holds.

---

Q: [Ch01 / Counterexample Traces] Why is naming an attack "tenant ID tampering" not enough to show a threat?
A: You must show a request sequence that reaches a violation under stated capabilities and preconditions.
Extra: Writing the requests exposes which check stops the path, or that none does.

---

Q: [Ch01 / Evidence Limits] You tried a trace and the server blocked it. What can you conclude?
A: That path failed under the capabilities and conditions examined.
Extra: It is not proof that no other route reaches the same asset.

---

Q: [Ch01 / Replay] A new control blocks your trace. Why replay the trace after the change instead of relying on the design description?
A: To confirm the control is actually on that path and rejects the violating step.
Extra: Then check other routes, because one blocked path says nothing about them.

---

Q: [Ch01 / Credential Limits] For a stolen token, how does a short lifetime differ from a list of allowed actions?
A: Lifetime limits when it works; the list limits what it can do.
Extra: The action limit exists only if the receiving server checks the list.

---

Q: [Ch01 / Token Freshness] A user is removed from a tenant, but their signed token is valid for another hour. What is needed to cut off access immediately?
A: A check against current server state, such as membership or revocation records.
Extra: A signature shows the claims were not altered since signing, not that they are still true.

---

Q: [Ch01 / Signed Claims] A service signs a token containing a role copied directly from the signup form. Why can the signature not make that role authoritative?
A: The user chose the value, and signing it did not check it.
Extra: A signature is only as meaningful as the process that decided what to sign.

---

Q: [Ch01 / Delayed Work] A user queues an export, then loses access before the worker runs. What must the worker check?
A: That the right is still valid at the time of the export.
Extra: A check at enqueue time can be stale at use time.

---

Q: [Ch01 / Delegation Across Services] A user grants read-only access to Service A, which then has Service B modify data for that user with an admin key. What delegation rule is broken?
A: Delegated access grew at a hop; it may only narrow or stay equal.
Extra: B needs a verifiable basis for both the user and the allowed action, not just A's powerful key.

---

Q: [Ch01 / Internal Services] A billing service accepts requests from anything on the private network. What security question does network location leave unanswered?
A: Who caused this request, and were they allowed to?
Extra: A compromised or confused internal component can reach it too.

---

Q: [Ch01 / Checklist vs Invariant] TLS, login and token signing all pass review, yet one tenant can read another's file. How is that possible?
A: None of those controls rejects a logged-in user requesting a file owned by another tenant.
Extra: A checklist shows that protections exist, not that each invariant is enforced on every path.

---

Q: [Ch01 / Coverage Gaps] In your control mapping, the pair "tenant-isolation invariant × search path" has no control. What should you do to test the gap?
A: Write a concrete search-request trace that tries to obtain another tenant's data.
Extra: If it succeeds, add a control, replay the trace and record any residual risk.

---

Q: [Ch01 / Starting a Threat Model] Why start a threat model from assets and the acts on them rather than from the endpoint list?
A: It exposes every route to an asset, including ones that have no public endpoint.
Extra: Queues, stored files and background jobs are easy to miss in an endpoint inventory.
