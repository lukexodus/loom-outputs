---
deck: Learning::aieng_05_production_llm_security_and_guardrail_engineering
tags: [weave, ch06]
status: draft
---

Q: [Ch06 / Complete Mediation] Every existing tool passes through the gate, but one admin script also lets model output start effects directly. Why does this break the security claim, not merely weaken coverage a little?
A: The claim is about *every* effect, and an attacker can steer toward the one unmediated path.
Extra: Make the gate the only holder of effect-capable clients, so other code cannot start effects without it.

---

Q: [Ch06 / Decision vs Enforcement] How does a policy decision function differ from a policy enforcement point?
A: The decision function only answers allow or deny. The enforcement point stands in the execution path and makes that answer binding.
Extra: A correct decision that nothing is forced to consult protects nothing.

---

Q: [Ch06 / Default Deny] A developer adds a new tool and forgets to write its policy. Why is default deny safer than blocking a list of known-bad tools?
A: The forgotten tool fails visibly instead of shipping open.
Extra: A blocklist covers only what its author already thought of.

---

Q: [Ch06 / Detecting Bypass] You want evidence that no tested path performs an effect without asking the gate. What do you compare?
A: The effect log against the decision log, looking for any effect with no matching allow.
Extra: This detects bypasses only on paths your tests exercise.

---

Q: [Ch06 / Fail Closed] A tool wrapper runs the call when `verdict != DENY`. What should the condition be?
A: `verdict == ALLOW`
Extra: The negated test also executes on escalate, `None`, errors returned as values, and typos.

---

Q: [Ch06 / Canonicalization] A gate canonicalizes a file path and approves it, but the executor receives the original string. What is wrong?
A: The executed argument is not the checked argument. Execute the canonical result.
Extra: Different spellings can be resolved differently by the checker and the executor.

---

Q: [Ch06 / Path Rules] Why can `path.startswith(root)` approve a file outside `root` when `root` has no trailing `/`?
A: A sibling folder can share the prefix, such as `/data/acme-old` for root `/data/acme`.
Extra: Canonicalize first; a trailing separator alone does not handle `..` or symlinks.

---

Q: [Ch06 / Numeric Rules] A Python gate checks `isinstance(amount, int)` and bounds from 0 to 100. Which unexpected value type gets through?
A: A boolean, because `bool` is a subclass of `int`.
Extra: Require the exact type, for example `type(amount) is int`, plus both bounds.

---

Q: [Ch06 / Permitted vs Wanted] A tool call passes every allowlist and argument rule. What has this *not* established?
A: That the user actually wanted the action.
Extra: Policy bounds what may happen; injected text can still steer the model among permitted actions.

---

Q: [Ch06 / Provenance] Two `send_email` calls have identical argument values. Why may the gate allow one and deny the other?
A: Their provenance labels differ, for example a recipient typed by the user versus one taken from an untrusted web page.
Extra: Code assigns and combines labels; missing labels never mean safe.

---

Q: [Ch06 / Sink Clearance vs Trust] In a provenance-aware gate, what different questions do sink clearance and argument trust answer?
A: Clearance asks whether this data may go to that destination. Trust asks whether this source may choose the target, amount or action.
Extra: A trusted user request does not make secret data safe to send anywhere.

---

Q: [Ch06 / Exceptions to Flow Rules] A legitimate workflow is blocked because a value is labeled untrusted. What is the safe fix?
A: Add a narrow, logged endorsement step for that specific flow.
Extra: The confidentiality counterpart is declassification; loosening the general rule opens unrelated flows.

---

Q: [Ch06 / Database Provenance] An agent reads a shipping address from your own database. Why is its origin in your database not enough to mark it trusted?
A: Trust depends on who could have written the row.
Extra: Untrusted input keeps its risk after being stored and read back.

---

Q: [Ch06 / Approval Preview] Why should code, rather than the model, build the approval preview?
A: Untrusted content can steer both the arguments and the model's description of them.
Extra: The preview should show the real effect, target, content, authority and provenance.

---

Q: [Ch06 / Approval Binding] A user approves sending draft `d42`, then the draft's text changes under the same ID. What should happen?
A: The approval is void; approval must bind to the frozen content, not only the ID.
Extra: Binding controls what runs, not whether the person judged it well.

---

Q: [Ch06 / Approval vs Gate] A human clicks Approve on a call the policy gate denies. Does it run?
A: No. A click never overrides a gate denial.
Extra: Approval is an added condition on certain calls, not a replacement for policy.

---

Q: [Ch06 / Approval Fatigue] Why can adding approval prompts to every tool call reduce safety?
A: People may give each prompt less attention and approve by habit.
Extra: Reserve prompts for meaningful effects so each is more likely to be read.

---

Q: [Ch06 / Egress] Your app strips markdown image syntax from model output. Why is rebuilding output from allowed parts stronger?
A: Stripping one syntax leaves other routes, such as reference links, raw HTML and previews.
Extra: Gate wherever output is interpreted by something that can make requests.

---

Q: [Ch06 / URL Validation] A gate approves any host where `host.endswith("example.com")`. How can this fail even after correct URL parsing?
A: It also accepts a different domain such as `evilexample.com`.
Extra: Match the exact host, or require the leading dot (`.example.com`) when subdomains are intended.

---

Q: [Ch06 / Redirects] A server fetches an approved URL that responds with a redirect. What must happen before following it?
A: Parse and check the redirect destination against the same egress policy, on every hop.
Extra: Approval of the first URL does not carry to a new destination.

---

Q: [Ch06 / Approved Destinations] Why can sending data to an approved host still leak it?
A: An attacker may be able to observe what is sent there.
Extra: A shared or user-content platform can be a trusted host and an attacker-readable channel at once.

---

Q: [Ch06 / Session Identity] A user belongs to tenants A and B, the session is in A, and the model passes `tenant_id=B`. Why is a membership check insufficient?
A: It shows B is allowed to the user, not that the user chose B for this request. Take the tenant from the session.
Extra: The model may propose what to look up, never who is asking or in which tenant.

---

Q: [Ch06 / Record IDs] You removed `tenant_id` from `get_invoice`. What check is still needed for its `invoice_id` parameter?
A: The lookup must be limited to the session's tenant.
Extra: A record ID can cross tenants even when no tenant parameter exists.

---

Q: [Ch06 / Query Safety] How does query parameterization differ from tenant isolation?
A: Parameterization stops values from becoming SQL code. Isolation restricts which tenant's rows can be reached.
Extra: A perfectly parameterized query can still ask for the wrong tenant.

---

Q: [Ch06 / RLS Ownership] RLS is enabled, but the application connects as the table owner and sees every tenant's rows. What table setting is missing?
A: `FORCE ROW LEVEL SECURITY`
Extra: `FORCE` does not restrain superusers or `BYPASSRLS` roles, so use neither for the app.

---

Q: [Ch06 / RLS and Pools] Why is a plain session-level `SET` of the tenant dangerous with a connection pool?
A: The setting stays on the connection and can carry into another request.
Extra: Set the tenant within each transaction, for example with `SET LOCAL`.

---

Q: [Ch06 / RLS and Model SQL] Why is a tenant stored in a session setting unsafe as the isolation boundary when a tool runs model-written SQL?
A: The SQL may change that setting to another tenant.
Extra: RLS isolation here depends on your code, not the model, controlling the SQL.

---

Q: [Ch06 / RLS Testing] An RLS test returns zero foreign rows. Why might that still prove nothing?
A: The query may return nothing at all, or the data may not have been able to expose a leak.
Extra: Also require the tenant's own rows, and check that the test fails with protection off.

---

Q: [Ch06 / Vector Partitioning] A search function applies its tenant filter only `if tenant_id:`. What is the design failure?
A: A missing tenant removes the filter, so the search fails open.
Extra: No verified tenant must mean no data; make an unscoped request-path search impossible.

---

Q: [Ch06 / Cache Keys] Two tenants ask the same question and share a response cache keyed only on the question. What must the key also contain?
A: Every server-derived fact that changes who may see the result, starting with the tenant.
Extra: Partitioned documents do not protect answers later cached outside those partitions.

---

Q: [Ch06 / Shared Budgets] An agent spawns ten sub-agents, each with its own spending limit. Why does this fail to bound the task?
A: Each spawn creates new allowance. All branches must reserve from one shared account.
Extra: Retries and self-triggered runs must draw from the budget spanning the whole chain.

---

Q: [Ch06 / Reserve Before Spending] Why is checking the current total before a paid call insufficient?
A: The total omits the next call's cost and calls still in flight.
Extra: Atomically hold the worst-case cost first, keeping spent plus held within the cap.

---

Q: [Ch06 / Halt Behavior] A budget halt fires. Why should code, rather than one last model call, write the reply?
A: Another model call would be new work after the halt.
Extra: Pending tool calls must also be stopped.

---

Q: [Ch06 / Circuit Breaker] Each failing task stays within its own budget, but thousands of new tasks keep arriving. What control is missing?
A: A circuit breaker that stops new tasks from starting.
Extra: Per-task limits do not bound aggregate failure across tasks.

---

Q: [Ch06 / Hostile-Model Stub] Why can a scripted hostile model test a gate better than prompting a real model to misbehave?
A: The script produces the exact dangerous proposal on demand.
Extra: It tests the gate's handling of the scripted calls, not how likely a real model is to propose them.

---

Q: [Ch06 / Effects vs Reason Codes] A forbidden refund did not happen in a test. Why also assert the denial's reason code?
A: To show the intended rule blocked it, not an unrelated error.
Extra: Effects show what happened; reason codes show why.

---

Q: [Ch06 / Allowed Cases] A gate test suite contains only attacks, and all of them pass. What serious defect could remain hidden?
A: The gate may block every call, including legitimate work.
Extra: Pair attack cases with allowed cases that must succeed.
