---
deck: Learning::seceng_01_threat_modeling_and_access_control_design
tags: [weave, ch02]
status: draft
---

Q: [Ch02 / Authentication vs Authorization] A request carries a valid session for Bob. What question about the request is still unanswered?
A: Whether Bob may perform this action on this resource in this context.
Extra: Authentication establishes the subject, which is only one input to the authorization decision.

---

Q: [Ch02 / Phishing resistance] Why can a lookalike site defeat a one-time code used as MFA?
A: The code can be moved between sites, so the fake site forwards it to the real one and receives the session.
Extra: A method is phishing-resistant only if what the fake site obtains cannot be used at the real one.

---

Q: [Ch02 / Session rotation] An app keeps the pre-login session ID after the user signs in. How can an attacker exploit this?
A: Plant a known session ID in the victim's browser, wait for them to log in, then use that ID as them.
Extra: Rotation breaks the attack by killing the old ID and issuing a new one at login.

---

Q: [Ch02 / Credential theft] An API key that works only as an internal key is copied. Why does "internal" not limit whom the server believes the caller is?
A: The server identifies the key's principal from the key itself, whoever is holding it.
Extra: The copy stays useful until expiry or revocation, so permanent keys leave no automatic end to the exposure.

---

Q: [Ch02 / Passkeys] A team adopts passkeys for login. Why can an account still be taken over without breaking the passkey?
A: An attacker can go after a stolen session, a weaker fallback method, or account recovery.
Extra: Phishing resistance covers the passkey ceremony, not every other way into the account.

---

Q: [Ch02 / Repeated decisions] A user's approver role is removed while their session is still valid. What should their next approval request get, and why?
A: A denial, because authorization is decided again on each request using current facts.
Extra: A valid session preserves identity, not permissions that were true at login.

---

Q: [Ch02 / Delegation] Alice can delete invoices. She grants an agent permission only to read them. May the agent delete one on her behalf?
A: No. The action must be allowed by both Alice's permissions and the grant to the agent.
Extra: The reverse also holds: a broad grant cannot give the agent powers Alice does not have.

---

Q: [Ch02 / IDOR] A handler runs `SELECT * FROM invoices WHERE id = :id` for a logged-in user. Why is this IDOR if nothing else checks access?
A: The client chooses the record and the server returns it without deciding whether this principal may read it.
Extra: A verified tenant condition in the query makes a cross-tenant ID match no rows.

---

Q: [Ch02 / Ownership predicate] A query adds `AND tenant_id = :tenant`, with `:tenant` read from the request body. Why is it still unsafe?
A: The attacker controls both the record ID and the tenant it is compared against.
Extra: The tenant must come from a server-verified fact about the requester.

---

Q: [Ch02 / Child objects] A request updates a line item by its ID, and the line has no tenant column. How should ownership be established?
A: Follow its keys to the parent invoice and check the parent's tenant.
Extra: An indirect relationship still needs an ownership predicate.

---

Q: [Ch02 / Object checks on create] A `POST` adds a new line to an invoice named in the path. Why is an ownership check needed when the line does not yet exist?
A: The write affects an existing parent invoice, which may belong to another tenant.
Extra: Creation can attach data to someone else's object.

---

Q: [Ch02 / Object vs action] A read-only user voids an invoice in their own tenant. The query has a correct tenant predicate. What check is missing?
A: A decision on whether this user may perform the void action.
Extra: Ownership limits which records are reachable, not which operations the user may perform on them.

---

Q: [Ch02 / Limits of ownership] An attacker uses Alice's stolen session on Alice's own invoices. Why does a correct tenant predicate not stop them?
A: The server attributes the request to Alice, so her tenant matches.
Extra: Session theft must be addressed by protecting, expiring, and revoking sessions.

---

Q: [Ch02 / ID swap test] After swapping an ID for another tenant's and tracing it into SQL, what predicted result reveals a gap?
A: The other tenant's row is returned or changed.
Extra: [Inference] The supplied anchor breaks off at "or cha"; this card reads it as "changed".

---

Q: [Ch02 / Escalation direction] A clerk reads another tenant's report; a different clerk creates an administrator account. Which is horizontal and which is vertical?
A: Reading across tenants is horizontal; creating an administrator is vertical.
Extra: Horizontal moves into another party's data or actions, vertical into higher-level powers.

---

Q: [Ch02 / Function-level authorization] The admin button is hidden from ordinary users. Why can one of them still perform the admin operation?
A: They can send the request directly to a route that does not check function-level permission.
Extra: The interface guides honest users; the server must enforce the rule.

---

Q: [Ch02 / Mass assignment] A profile `PATCH` copies every body field into the user row. Why is an ownership check on that row insufficient?
A: The caller may own the row but still write protected columns, such as their own role.
Extra: Ownership restricts which record is written; a field allowlist restricts which fields.

---

Q: [Ch02 / Field vs value] `status` is correctly on an update allowlist, but a clerk sends `status: "approved"`. What must still be checked?
A: Whether this principal may set that value from the record's current state.
Extra: Allowing a field does not allow every value or state transition.

---

Q: [Ch02 / Route coverage] `GET /invoices/:id` has a complete authorization check. What does that establish about `DELETE /invoices/:id`?
A: Nothing by itself; verify that the `DELETE` route also enforces its own decision.
Extra: Each method is a separate route, even when the path is identical.

---

Q: [Ch02 / PDP vs PEP] A policy service returns "deny", but the handler performs the write anyway. Which role failed?
A: The PEP, the enforcement point on the path to the write.
Extra: The PDP's decision has no effect unless the PEP obeys it.

---

Q: [Ch02 / Gateway limits] A gateway verifies login but has no invoice data. Why can it not prevent cross-tenant invoice access by ID?
A: It lacks the resource facts needed to make the object-level decision.
Extra: It also has no effect on internal callers or other routes that bypass it.

---

Q: [Ch02 / Deferred execution] A user may export data when a job is queued but loses access before the worker runs. What should the worker do?
A: Recheck with current facts and refuse the export.
Extra: A queue separates request time from access time, and permissions can change between them.

---

Q: [Ch02 / Fail closed] The lookup for a resource's tenant times out during an authorization check. What should the function return, and why?
A: Deny, because the facts needed to match an allow rule are missing.
Extra: A failed lookup is uncertainty, not permission.

---

Q: [Ch02 / Test coverage] Why can a suite containing only refusal tests pass while the authorization function is useless?
A: A function that always denies satisfies every one of them.
Extra: Pair refusal tests with success tests, which an always-deny function fails.

---

Q: [Ch02 / Test sensitivity] A wrong-tenant test still passes after you deliberately remove the tenant rule. What does this reveal?
A: The test does not isolate the tenant rule; something else is causing the refusal.
Extra: Make every other condition valid so that tenant mismatch is the only reason to deny.

---

Q: [Ch02 / Check versus use] A handler authorizes the invoice in `path.id` but updates the invoice in `body.invoice_id`. What is the flaw?
A: The object checked can differ from the object used.
Extra: An attacker can name an allowed invoice for the check and a forbidden one for the write.

---

Q: [Ch02 / Check order] A handler updates a record, then checks permission and returns `403`. Why is the response not evidence of safety?
A: The forbidden write may already have taken effect.
Extra: Check before every effect, and have tests inspect the stored data as well as the status.

---

Q: [Ch02 / Access-granting columns] Being an invoice's assignee permits approval. Why must changes to `assignee_id` be authorized?
A: A caller could assign themselves and thereby grant themselves approval access.
Extra: Data that feeds a policy decision is itself security-sensitive.

---

Q: [Ch02 / Audit method] Why is building an authorization matrix from the existing code a flawed audit?
A: It records current behavior as intended policy, so missing checks look like permissions.
Extra: Derive the matrix from requirements first, then compare the code against it.
