---
deck: Learning::seceng_01_threat_modeling_and_access_control_design
tags: [weave, ch09]
status: draft
---

Q: [Ch9 / STRIDE I] A correctly authenticated user adds `role: "admin"` to a profile update, and the server stores it. Is the root threat Spoofing or Tampering?
A: Tampering. The sender is who they claim to be, but they set a value they were not entitled to set.
Extra: Also tag Elevation if the stored role grants power.

---

Q: [Ch9 / STRIDE I] Why does one secret shared by several services defeat attribution, even if it never leaks to an outsider?
A: Every holder can produce the same proof, so the record cannot show which one acted.
Extra: Settling "who did it" needs a credential that separates the holders.

---

Q: [Ch9 / STRIDE I] Why can a Tampering flaw in audit-log storage turn into Repudiation?
A: If an actor can edit the record, the record can no longer settle a denial of what they did.
Extra: A log is attribution evidence only if the actors it records cannot rewrite it.

---

Q: [Ch9 / STRIDE I] `POST /export` takes `tenant_id` in its body, and the handler trusts it. What design change removes this tampering opportunity rather than filtering it?
A: Remove the field and derive the tenant from the verified credential and server-held records.
Extra: A value the caller cannot state is a value the caller cannot forge in the request.

---

Q: [Ch9 / STRIDE I] An agent hijacked by injected text edits many projects using a perfectly valid user token. Which design choice limits the damage?
A: A narrow consent grant that covers only the resources and actions the task needs.
Extra: Stronger authentication does not help, because the identity presented is genuine.

---

Q: [Ch9 / STRIDE II] A user may start 10 reports per minute, and each report job runs for an hour. Why does this rate limit fail to protect the workers?
A: It bounds arrival rate but not work held at once, so one user can accumulate about 600 running jobs.
Extra: Add a concurrency cap or quota on the shared, limited resource.

---

Q: [Ch9 / STRIDE II] A token expires in 5 minutes but can administer every tenant. Which limit is present, and which is missing?
A: Time is limited; power is not.
Extra: Short-lived and least-privilege are independent properties.

---

Q: [Ch9 / STRIDE II] A user loses access to a document, yet search still shows its title and snippet. What did the threat model fail to check?
A: That every output, including the search index, enforces who may learn the content now.
Extra: Logs, caches, errors and indexes are disclosure paths beside the main read API.

---

Q: [Ch9 / STRIDE II] A user signed in as themselves deletes another tenant's file by changing its ID. Why is this Elevation rather than Spoofing?
A: Their identity is genuine; they performed an action on a resource they were never granted.
Extra: The missing check is on the exact action and the exact resource.

---

Q: [Ch9 / STRIDE II] After an attacker replays a leaked bearer token, what determines how far the spoofing can go?
A: The authority the token carries.
Extra: Scope, audience, tenant and lifetime set the blast radius.

---

Q: [Ch9 / STRIDE II] A STRIDE cell reads "tampering possible". What is needed before it counts as evidence of a threat?
A: A concrete trace that violates a named invariant.
Extra: To dismiss it instead, state the assumption that blocks the trace.

---

Q: [Ch9 / STRIDE II] A suspicious behavior breaks none of your written invariants. What must you check before leaving it out of the model?
A: Whether a needed invariant is missing.
Extra: An incomplete rule set can make a real threat look harmless.

---

Q: [Ch9 / Attack Trees] How does blocking one leaf affect its parent under AND, compared with under OR?
A: Under AND it blocks the parent; under OR the parent stays reachable through any other child.
Extra: Recompute upward to the root after every control.

---

Q: [Ch9 / Attack Trees] An outsider can join a tenant through an old invite link or through a former member's reset flow. You expire the links. Is the goal cut?
A: No. The reset-flow path is still complete and is now a candidate for the cheapest path.
Extra: A control is judged by root reachability, not by the leaf it blocks.

---

Q: [Ch9 / Attack Trees] A control makes the cheapest path much more expensive but still possible. May you mark that leaf blocked?
A: No. A harder step is still an available step.
Extra: Raising effort changes the ranking, not reachability.

---

Q: [Ch9 / Attack Trees] Every path in your tree is now cut. What is the strongest claim you can make?
A: The goal is cut in this tree.
Extra: A missing branch is a coverage gap that the tree cannot reveal by itself.

---

Q: [Ch9 / Attack Trees] A tree was costed for an outsider. Why must it be re-costed for a tenant admin?
A: The admin starts with capabilities such as invitations and role grants, so different paths may be cheapest.
Extra: Effort is always measured from a stated starting capability.

---

Q: [Ch9 / Attack Trees] You add an approval service to block a leaf. What must happen to the tree besides marking that leaf?
A: Redraw the affected part with the new ways to attack the approval service.
Extra: New token services, approvers and caches can create new leaves.

---

Q: [Ch9 / Risk Ranking] Why is "impact 3 × effort 4 = 12" not a measurement of risk?
A: The levels are ordered labels, not quantities, so their product has no defined meaning.
Extra: Compare the actual loss and the actual attack path.

---

Q: [Ch9 / Risk Ranking] A risk was accepted because only employees could reach an endpoint. Partners now get access. What happens to the acceptance?
A: It reopens, and the threat is ranked again.
Extra: An acceptance holds only while its stated assumptions hold.

---

Q: [Ch9 / Risk Ranking] A known threat has no control and no recorded decision. Is it an accepted risk?
A: No, it is a gap.
Extra: Acceptance is explicit: a bounded remainder, a reason, assumptions, a named owner and a reopen trigger.

---

Q: [Ch9 / Composed State Machines] A manager approves an agent's payment, and the payee is changed before execution. What must the executor verify?
A: That the approval is bound to the exact action and parameters about to run.
Extra: "Something was approved" does not mean "this was approved".

---

Q: [Ch9 / Composed State Machines] A removed employee signs in through SSO, and the login handler silently recreates their membership. Which invariant is broken?
A: Authentication must not change authorization state unless a policy explicitly grants that change.
Extra: Proving who someone is does not restore what they may do.

---

Q: [Ch9 / Composed State Machines] You revoke all of a removed user's issued tokens. What must you still search for?
A: Any route that can mint new authority for them, such as a surviving grant.
Extra: Revoking a token and revoking its source are separate state changes.

---

Q: [Ch9 / Composed State Machines] Login, invitation and offboarding each pass their own tests. Why can the system still be unsafe?
A: An event order across their seams can break an invariant that no single machine checks.
Extra: At each seam, ask who owns the fact and whether the reader sees it live or as a copy.

---

Q: [Ch9 / Composed State Machines] Every query filters by the tenant in the caller's session. What does this predicate not prove?
A: That the caller should still belong to that tenant.
Extra: Tenant isolation and membership validity are separate checks.

---

Q: [Ch9 / Design Practice] The requirement says "leads can view their team's reports". What request exposes two different designs hiding in that sentence?
A: A new lead asks for a report written before they took over the team.
Extra: If two reasonable designs answer differently, the requirement needs a decision.

---

Q: [Ch9 / Design Practice] Service A calls service B for a user. Why exchange the incoming token instead of forwarding it?
A: Exchange yields a token narrowed to B's audience and the access this call needs.
Extra: A forwarded token carries authority that the next hop can misuse or replay where it is accepted.

---

Q: [Ch9 / Design Practice] A user holds `read, delete`, grants an agent `read, write`, and agent policy allows `read, delete`. What may the agent do for them?
A: Only `read`.
Extra: Delegated authority is the intersection of the person's rights, their grant and the agent's permission.

---

Q: [Ch9 / Design Practice] Removal takes 30 s to reach the token issuer, tokens live 5 min, and verifiers allow 60 s leeway. With no other revocation check, what is the worst-case access window after removal?
A: 6.5 minutes (30 s + 300 s + 60 s).
Extra: A promise of "promptly" needs a number that the whole path can meet.

---

Q: [Ch9 / Design Practice] A scoped short-lived token path is now live beside the old permanent API key. Why is the fix incomplete?
A: An attacker can still use the old key.
Extra: Migration ends when the old path is revoked and removed.

---

Q: [Ch9 / Capstone] An email assistant obeys an instruction hidden in an incoming message and sends a private file. What combination makes this a confused deputy?
A: Untrusted text steers a component that holds powerful authority.
Extra: The attacker borrows the deputy's permissions without ever holding them.

---

Q: [Ch9 / Capstone] In a delegated token, what question does `act` answer that `sub` does not?
A: Who is using the authority, while `sub` says whose authority it is.
Extra: Keeping both preserves attribution when an agent acts for a person.

---

Q: [Ch9 / Capstone] A job was authorized when queued, but its owner is removed before it runs. Where must the decisive check happen?
A: At execution, where the state change or data release occurs, against current permission.
Extra: A queue-time check is a copy that can go stale.

---

Q: [Ch9 / Capstone] What shows that a test really covers a control, rather than merely passing beside it?
A: The test fails when the control is removed.
Extra: Traceability runs from invariant to control to that test.

---

Q: [Ch9 / Capstone] An API check and a database policy are tested only together. What failure can go unnoticed?
A: One layer can be broken while the other keeps the test passing.
Extra: Test each enforcement layer on its own as well as together.

---

Q: [Ch9 / Capstone] A new attack is stopped by an existing control, but no test fails if the control is deleted. How do you classify it?
A: Untested.
Extra: It is defended today, with nothing to catch a regression.

---

Q: [Ch9 / Capstone] An attacker controls the program that holds a token's private key. Why does sender-binding no longer help?
A: The attacker can make that program produce valid proofs.
Extra: Sender-binding protects against a stolen token used without the key.

---

Q: [Ch9 / Capstone] An application connects to the database as the table owner, with row security enabled but not forced. Are the policies restraining it?
A: No. The owner bypasses them unless row security is forced.
Extra: Superusers and bypass roles skip the policies even when forced.
