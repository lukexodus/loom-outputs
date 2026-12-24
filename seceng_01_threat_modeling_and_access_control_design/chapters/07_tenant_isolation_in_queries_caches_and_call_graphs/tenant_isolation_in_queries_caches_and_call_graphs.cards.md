---
deck: Learning::seceng_01_threat_modeling_and_access_control_design
tags: [weave, ch07]
status: draft
---

Q: [Ch07 / Isolation Invariant] A reviewer has a fully ticked isolation checklist. What single finding would still show that isolation fails?
A: A concrete, reachable cross-tenant path: a request or job for one tenant that reads, changes or learns another tenant's data.
Extra: The invariant covers every path, so one reachable counterexample disproves it.

---

Q: [Ch07 / Pooled vs Siloed] Where does the characteristic isolation failure move when you go from pooled to siloed storage?
A: From a missing per-row tenant comparison to a wrong container selection.
Extra: Separate containers help only if the caller cannot control which one is opened.

---

Q: [Ch07 / Database per Tenant] Each tenant has its own database. Why is application authorization still required?
A: Something must still decide which database this principal may open and what it may do there.
Extra: A valid login paired with a caller-chosen database selector is still a cross-tenant path.

---

Q: [Ch07 / Reach] Tenant selection code is correct today. Why still narrow the database account's reach?
A: To limit the blast radius if a later bug selects the wrong tenant.
Extra: Verified selection lowers the chance of a mistake; narrow, short-lived credentials limit its damage.

---

Q: [Ch07 / Selector vs Context] A request says `tenant=acme`. What is the difference between this value and the tenant context?
A: The request value is only what the caller asks for. Tenant context is the single tenant the server establishes after checking the principal's membership.
Extra: Ask of any tenant ID who could have written it and what checked it against the principal.

---

Q: [Ch07 / Check-Use Mismatch] A handler verifies membership for the tenant in the URL, then queries using `tenant_id` from the request body. What is wrong?
A: The checked value is not the used value, so a member of tenant A can name tenant B in the body.
Extra: Derive one tenant context and have every later access consume that same value.

---

Q: [Ch07 / Stale Claims] A user is removed from a tenant, but their signed token still carries its tenant claim. Why can access continue?
A: The claim records facts at issue time, and removing membership does not rewrite an issued token.
Extra: A current membership lookup or revocation state shortens the exposure window that a signature alone cannot.

---

Q: [Ch07 / Gateway Trust] A gateway checks membership and sets `X-Tenant-ID`, which a downstream service trusts. What condition lets an attacker bypass the check?
A: Another caller can reach the downstream service and set the header itself.
Extra: A header is only as trustworthy as the set of parties that can write it.

---

Q: [Ch07 / Delegation] A user belongs to tenants A and B and delegates an agent to work in A. Why is checking the user's memberships alone insufficient?
A: It would let the agent act in B too. The agent's own delegation must bind it to A.
Extra: Service and agent identities need explicit tenant bindings, with no "internal caller" exemption.

---

Q: [Ch07 / Membership vs Authorization] Membership in the tenant is confirmed. What must still be decided before returning a specific document?
A: Whether this principal may perform this action on this object.
Extra: Membership, like a valid token or scope, is not object-level permission.

---

Q: [Ch07 / SQL Joins] A query filters `invoices.tenant_id = $1` and joins `comments` only on `invoice_id`. What is missing?
A: A predicate tying `comments` to the trusted tenant.
Extra: A bad or colliding link can pull another tenant's comment through an otherwise filtered join.

---

Q: [Ch07 / Testing Joins] Why can a query with a missing tenant predicate on a joined table pass ordinary tests?
A: Results stay correct until data collides or a cross-tenant link exists.
Extra: To expose it, delete the predicate mentally and construct the row that would then escape.

---

Q: [Ch07 / Linked IDs] A user creates a task in their own tenant and supplies a `project_id`. What must be proved about that ID?
A: That the referenced project belongs to the same trusted tenant.
Extra: Setting the new row's tenant correctly does not stop it from linking to a foreign row.

---

Q: [Ch07 / Predicates vs Composite Keys] What does a composite foreign key containing `tenant_id` protect that a `SELECT` tenant predicate does not?
A: The stored link: it rejects a reference from one tenant's row to another tenant's row.
Extra: Predicates guard reads and changes; in PostgreSQL, foreign key checks bypass RLS, so RLS does not replace the composite key.

---

Q: [Ch07 / Zero-Row Writes] A tenant-scoped `UPDATE` affects zero rows. What must the application not do?
A: Report success.
Extra: The row may be absent or outside the tenant, and either way the requested change did not happen.

---

Q: [Ch07 / Parameterization vs Isolation] A query is parameterized. Why can it still cross tenants?
A: Parameters stop input from becoming SQL, but the input can still be a valid ID for another tenant's row.
Extra: Injection safety and row authorization are separate controls.

---

Q: [Ch07 / RLS Owners] RLS is enabled, but the application connects as the table owner. What change makes the policy apply to it?
A: `FORCE ROW LEVEL SECURITY` on the table.
Extra: Superusers and `BYPASSRLS` roles remain exempt even when RLS is forced.

---

Q: [Ch07 / RLS Silent Misses] Under RLS, an `UPDATE` targets a row hidden by the policy's `USING` clause. What does the application observe?
A: `UPDATE 0`, with no error.
Extra: `USING` filters existing rows silently, whereas a new row that fails `WITH CHECK` raises an error.

---

Q: [Ch07 / RLS Missing Context] No tenant value has been set for a transaction. How should the RLS policy behave?
A: It should match no rows.
Extra: A default tenant or "unset means all" rule turns a missing setup step into a leak.

---

Q: [Ch07 / Views and Functions] An RLS-protected table is read through a new view or function. What must you check?
A: Which role's rights apply during the access, and whether that role is exempt from RLS.
Extra: PostgreSQL views use the owner's rights by default; `security_invoker` views and `SECURITY DEFINER` functions change who is checked in opposite directions.

---

Q: [Ch07 / Backstop] RLS already filters by tenant. Why keep the application's tenant predicate?
A: So that the first control still holds if the database policy or role setup fails.
Extra: A backstop adds protection only when it sits behind another working control.

---

Q: [Ch07 / Pool Bleed] Why can a session-wide tenant setting leak data through a connection pool?
A: The setting survives on the reused connection and can apply to the next request.
Extra: Use one borrowed connection, one transaction and a transaction-local setting.

---

Q: [Ch07 / Cache Keys] A report cache is keyed by `(tenant_id, report_id)`, but its contents vary by user role. What is wrong?
A: The key omits an input that changes the answer, so one role can receive another's view.
Extra: A tenant-scoped key separates tenants but does not provide authorization within a tenant.

---

Q: [Ch07 / Copied Data] Why does table RLS not protect rows copied into a search index?
A: The index serves its own copy without evaluating the table's policy.
Extra: The server must attach the tenant filter at the index; neither client nor model may choose it.

---

Q: [Ch07 / Object Paths] Files are stored under per-tenant prefixes. Why can a stolen service credential still cross tenants?
A: The credential can read every prefix, so the path layout does not limit it.
Extra: A prefix selects a location; credential policy determines reach.

---

Q: [Ch07 / Link Lifetime] What security cost comes with lengthening a download link's lifetime to reduce load?
A: A longer window in which the link works after access should have ended.
Extra: A check when issuing or queueing does not by itself revoke an already issued link.

---

Q: [Ch07 / Queue TOCTOU] A user is authorized when a job is enqueued. Why must the worker authorize again just before the effect?
A: Membership or permission may have changed while the job waited.
Extra: Retries, replays and scheduled runs need the same check.

---

Q: [Ch07 / Signature vs Freshness] A job message has a valid signature. What does the signature fail to establish about the requester's authority?
A: That the authority is still current.
Extra: A signature gives origin and integrity, and by itself does not give one-time use either.

---

Q: [Ch07 / Confused Deputy] A worker with access to all tenants exports whatever `tenant_id` and `object_id` a job names. Why is this a confused deputy?
A: A requester can steer the worker's broad authority toward data the requester may not access.
Extra: Treat job fields as evidence to check against current authorization, not as an order.

---

Q: [Ch07 / Unknown Decision] A worker cannot reach the authorization service before an export. What should it do?
A: Not run the export; defer or fail the job.
Extra: An unknown answer is not permission, and an old approval may be stale.

---

Q: [Ch07 / Re-authorization Limits] A worker re-authorizes and delivers data, then the user's access is removed. What can re-authorization not do?
A: Recall the data already delivered.
Extra: Checking near the effect narrows the time-of-check to time-of-use gap but has limits.

---

Q: [Ch07 / Compromised Worker] Why does verifying job messages not protect against a compromised worker?
A: The attacker controls the component doing the verification and holding the access.
Extra: Limit the worker's own reach as a separate defense.

---

Q: [Ch07 / Two-Tenant Tests] Why can a fully passing suite say little about isolation if its data has only one tenant?
A: No test has a foreign tenant's data available to leak or change.
Extra: Write a trace where A attempts to reach B, and assert that B's data is neither exposed nor altered.

---

Q: [Ch07 / Fail Then Pass] You write a cross-tenant test for a suspected path. Why run it before applying the fix?
A: To show that the test actually reaches and detects the flaw.
Extra: A test that never failed may pass for an unrelated reason, such as missing fixture data.
