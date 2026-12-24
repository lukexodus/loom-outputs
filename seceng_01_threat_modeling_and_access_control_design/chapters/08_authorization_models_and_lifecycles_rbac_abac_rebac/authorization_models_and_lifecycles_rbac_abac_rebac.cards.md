---
deck: Learning::seceng_01_threat_modeling_and_access_control_design
tags: [weave, ch08]
status: draft
---

Q: [Ch08 / RBAC] Why must a role assignment include a tenant, not just a principal and a role?
A: Without the tenant, power granted in one tenant applies in others.
Extra: The assignment is the triple (principal, tenant, role), so authority exists only within that scope.

---

Q: [Ch08 / RBAC] An admin of tenant A requests an invoice owned by tenant B through A's URL. The role check passes. Which separate control must stop the read?
A: The object query must be filtered by the verified tenant.
Extra: A role check proves what the caller may do in a tenant, not that the requested object belongs there.

---

Q: [Ch08 / RBAC] A query is correctly tenant-filtered. Why can the endpoint still be vulnerable?
A: The filter does not show that this caller may perform this action.
Extra: A read-only member could delete a same-tenant object if the role check is missing.

---

Q: [Ch08 / Delegation] Dana can read and delete reports in tenant A. Her agent's token has only the `reports:read` scope. May the agent delete a report in A?
A: No. Delegated authority is the intersection of Dana's permissions and the token's scopes.
Extra: A scope can narrow what Dana delegates but cannot add authority she lacks.

---

Q: [Ch08 / ABAC] What causes role explosion?
A: Encoding combinations of conditions into role names, so roles multiply with the combinations.
Extra: Express changing conditions such as region or amount as attribute tests layered on roles.

---

Q: [Ch08 / ABAC] An API reads `user_is_manager=true` from the request body and allows an approval. What trust error is this?
A: Caller input is supplying its own authority.
Extra: Input may describe the request, but authority attributes must come from a trusted writer over an unaltered path.

---

Q: [Ch08 / ABAC] Why can a correctly signed attribute still lead to a wrong allow decision?
A: The signature does not prove the value was true when written or is still current.
Extra: Attribute trust also depends on who can write it and how old it may be.

---

Q: [Ch08 / ABAC] A policy permits export unless `classification == "restricted"`. The classification is missing. What should happen?
A: Deny the export.
Extra: Treating a missing value as "not restricted" turns absent data into permission.

---

Q: [Ch08 / ReBAC] In a tuple, how does a userset subject differ from a single-user subject?
A: A userset (`object#relation`) means everyone who holds that relation, so the check must follow it.
Extra: Following usersets creates chains, and one stored membership change can alter many decisions.

---

Q: [Ch08 / ReBAC vs RBAC] Why is ReBAC more than RBAC with extra roles?
A: It computes permission from object-specific relationships and chains, including sets used as subjects.
Extra: "Editor of this folder" can flow to its documents without creating a role per object.

---

Q: [Ch08 / ReBAC] A handler checks access to document A, then returns document B using another request parameter. What is the flaw?
A: BOLA: the object authorized is not the object returned.
Extra: Bind the decision and the data fetch to the same object identifier and tenant.

---

Q: [Ch08 / Relationship Check] Every tuple on an access path is individually valid. Why might the path still have to be rejected?
A: One hop may belong to a different tenant from the request.
Extra: Every lookup, including group and parent queries, must use the same verified tenant.

---

Q: [Ch08 / Relationship Check] Group A includes group B, and group B includes group A. How should the search avoid looping?
A: Remember the questions already visited and evaluate each only once.
Extra: If the search exhausts every path without success, the result is deny.

---

Q: [Ch08 / Relationship Check] A rule changes from "editor OR owner" to "editor EXCEPT banned". Why is finding one editor path no longer enough?
A: The exclusion must also be evaluated, because a ban can defeat that path.
Extra: An OR-only graph search does not correctly implement exclusion or intersection.

---

Q: [Ch08 / Confused Deputy] A powerful service acts for a user but checks only the service's own permissions. What goes wrong?
A: The user can cause actions that the user is not authorized to perform.
Extra: A delegated request must stay within what the scope, user and actor jointly allow.

---

Q: [Ch08 / New Enemy] Bob is removed from a document, then secret text is added. Which staleness lets Bob read the new text?
A: The new content is read using permission data from before his removal.
Extra: The permission change happened first, so it must govern reads of the later content.

---

Q: [Ch08 / Consistency Token] What must a service do with the consistency token saved with a piece of content?
A: Judge the read with permission data at least as new as the token, or refuse.
Extra: This preserves change ordering without requiring every decision to use the latest data.

---

Q: [Ch08 / Consistency Token] Why does a token saved with old content not guarantee that a recent revocation blocks access to it?
A: A snapshot can satisfy the token's freshness bound and still predate the revocation.
Extra: The token protects ordering for newer content, not immediate revocation of everything.

---

Q: [Ch08 / Snapshots] Why is it unsafe to assemble one decision from tuples read at different versions?
A: The combination may describe a permission state that never existed.
Extra: A decision needs one coherent, sufficiently fresh snapshot.

---

Q: [Ch08 / Escalation] A user cannot read payroll but can add members to the group that can. Why is this effectively payroll access?
A: The user can add themself, chaining an allowed action into new authority.
Extra: Treat control over groups, credentials, pipelines and trusted IdPs as potential control over their authority.

---

Q: [Ch08 / Grant Authority] A grant check requires the target's permissions to be a subset of the caller's. Why can a foreign-tenant target pass?
A: Its permission set in the caller's tenant may be empty, and the empty set is a subset of any set.
Extra: Verify that every object belongs to the tenant before comparing authority.

---

Q: [Ch08 / Grant Authority] The grant rule passes when a manipulated agent uses an administrator's identity. What did the rule fail to assess?
A: Who was secretly steering the calling identity.
Extra: The rule bounds what that identity can grant but does not establish the user's intent.

---

Q: [Ch08 / Separation of Duties] One person controls both the requester account and the approver account. Why is separation of duties broken?
A: Sensitive changes need different people, not merely different accounts.
Extra: Otherwise one compromised or malicious person can complete the whole change.

---

Q: [Ch08 / Break-Glass] An emergency role expires in one hour but can create permanent API keys. Why is the time box ineffective?
A: Authority created during the hour survives after the role expires.
Extra: Break-glass access must be unable to leave behind unintended lasting access.

---

Q: [Ch08 / Invitations] Why is possession of an invitation token alone insufficient to join a tenant?
A: The accepting identity must also match the invitee and come from the right issuer.
Extra: A forwarded or stolen link should not transfer the invitation.

---

Q: [Ch08 / Invitations] An administrator sends an invitation and loses grant authority before it is accepted. Should acceptance succeed?
A: No. The inviter's authority must still be valid at acceptance.
Extra: A pending invitation must not preserve authority that has since been withdrawn.

---

Q: [Ch08 / Membership States] How does Suspended differ from Removed?
A: Suspended can return to Active; Removed is final.
Extra: Rejoining after removal should not silently revive old grants.

---

Q: [Ch08 / Deprovisioning] An IdP disables an employee, but their app session still works. Why?
A: Blocking new IdP sign-ins does not by itself end the application's sessions or keys.
Extra: The application must receive the change and enforce it.

---

Q: [Ch08 / Exposure Window] Deprovisioning reaches an app after 5 minutes. It then stops issuing tokens, but existing 15-minute tokens get no use-time check. What is the worst-case access window after the IdP change?
A: About 20 minutes.
Extra: A token issued just before the app learns of the change adds its full lifetime to the delivery delay.

---

Q: [Ch08 / Background Jobs] A removed member's queued export runs later. Why does checking membership only at enqueue time fail?
A: Membership can change before the job executes, so the worker must check it live.
Extra: A use-time check protects only the paths that actually run it.

---

Q: [Ch08 / Orphaned Grants] Why can removing an employee leave a service account they created still working?
A: The service account authenticates as itself, not through the employee's membership.
Extra: Offboarding needs ownership reassignment or explicit revocation, plus rotation of copied secrets.

---

Q: [Ch08 / Model Choice] "A project editor may approve invoices in that project below a set limit." Which authorization combination fits?
A: ReBAC for the editor relationship to the project, plus ABAC for the current amount limit.
Extra: Tenant isolation still applies beneath both.

---

Q: [Ch08 / Database Backstop] A policy wrongly lets every tenant member delete invoices. Will database tenant isolation catch this?
A: No. It can catch a missing tenant filter, not an overly permissive same-tenant rule.
Extra: Authorization tests must cover both expected denials and expected allows across the relevant layers.

---

Q: [Ch08 / Attack Review] A new endpoint lets users edit a document's `department`, which an access policy reads. What must be reviewed?
A: Who has permission to change that decision fact, and for which objects.
Extra: Writing a policy input can grant access indirectly, even if the endpoint looks like ordinary editing.
