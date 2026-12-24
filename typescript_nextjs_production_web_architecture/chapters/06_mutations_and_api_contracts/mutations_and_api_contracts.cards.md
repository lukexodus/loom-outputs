---
deck: Learning::typescript_nextjs_production_web_architecture
tags: [weave, ch06]
status: draft
---

Q: [Ch06 / Route Handlers] A payment provider must notify your Next.js app when a charge completes. Server Action or `route.ts`, and why?
A: `route.ts`, because a caller outside your page needs a stable HTTP contract.
Extra: Server Action wire details are framework internals that an external system should not depend on.

---

Q: [Ch06 / Route Handlers] Why does `await request.json() as Body` leave the handler unprotected?
A: `as` is erased, so nothing checks the value at runtime.
Extra: Malformed JSON makes `request.json()` throw, so catch that and return 400.

---

Q: [Ch06 / Route Handlers] A handler returns `Response.json({ error: "Not found" })` with no options. What outcome does HTTP report?
A: Success, with status 200.
Extra: Set the failure status explicitly, because clients and monitoring act on the status.

---

Q: [Ch06 / Route Handlers] `Number(url.searchParams.get("limit"))` runs on a URL with no `limit`. Why is this a bug risk?
A: `get` returns `null`, and `Number(null)` silently becomes `0`.
Extra: Conversion is not validation; define the missing case, then check format and range.

---

Q: [Ch06 / Route Handlers] In a Next.js 15+ handler, why is reading `context.params.id` directly wrong?
A: `params` is a Promise and must be awaited first.
Extra: Awaiting it only retrieves the value; the value is still untrusted.

---

Q: [Ch06 / Route Handlers] A body is valid JSON but has `quantity: -3`. Which validation stage should reject it?
A: The meaning check, before any database work.
Extra: Valid syntax says the text can be parsed, not that the value makes sense.

---

Q: [Ch06 / Route Handlers] A stored row breaks an assumption and your mapping code throws. Why is this a 500 rather than a 4xx?
A: The caller cannot fix it by changing the request.
Extra: Log the cause and return a generic Problem Details body.

---

Q: [Ch06 / Route Handlers] Why should every error built by your handlers share one Problem Details shape?
A: So clients can handle failures through one predictable contract.
Extra: The status gives the HTTP outcome; the body adds detail without exposing internal causes.

---

Q: [Ch06 / Server Actions] Only admins see the "Delete" button. Why can a non-admin still invoke the delete action?
A: The action is reachable by an HTTP POST that does not have to come from your UI.
Extra: Authorize inside the action, or in the server-side data function it calls.

---

Q: [Ch06 / Server Actions] Why should a Server Action receive `id: unknown` instead of trusting `id: string`?
A: The annotation checks nothing at runtime, and `unknown` forces you to parse before use.
Extra: A function call that looks local can carry arbitrary client input.

---

Q: [Ch06 / Server Actions] A signed-in user submits a well-formed invoice ID that belongs to someone else. Which check must stop it?
A: Authorization: check ownership against server data.
Extra: Authentication establishes who is calling, not what they may change.

---

Q: [Ch06 / Server Actions] An admin page checks the role before rendering a form. Why must its action check again?
A: The page check guards rendering, while the action can be called separately and later.
Extra: Permission may also have changed since the page rendered.

---

Q: [Ch06 / Server Actions] What is the boundary between the Server Action origin check and authorization?
A: The origin check limits cross-site browser requests; authorization decides whether this caller may perform this operation.
Extra: A script can construct its own headers, so the origin check does not restrict scripts.

---

Q: [Ch06 / Server Actions] An action ends with `return updatedUserRow`. What production risk does this create?
A: Private fields in the row can be sent to the client.
Extra: Return only the fields the UI needs, even if the UI would not display the others.

---

Q: [Ch06 / Forms] A chosen username is already taken. Should the action return a variant or throw, and why?
A: Return a variant, because this is an expected outcome the form should explain.
Extra: Throwing hands control to the error boundary, which replaces the UI inside it.

---

Q: [Ch06 / Forms] An action catches every exception and returns "invalid input". What should the catch do instead?
A: Translate only failures it can identify and rethrow the rest.
Extra: Otherwise outages and bugs are disguised as user mistakes.

---

Q: [Ch06 / Forms] After adopting `useActionState`, `formData.get` is "not a function". What is the likely cause?
A: The action treats its first argument as `formData`, but that argument is now the previous state.
Extra: The signature is `(previousState, formData)`.

---

Q: [Ch06 / Forms] Why must a Server Action used with `useActionState` distrust `previousState`?
A: It arrives from the browser and can be forged.
Extra: Re-read authoritative values such as price, role or balance on the server.

---

Q: [Ch06 / Forms] What is the boundary between disabling a button with `isPending` and guaranteeing one write?
A: Disabling discourages another click; the server must enforce duplicate protection.
Extra: Retries and direct requests never consult your button.

---

Q: [Ch06 / Forms] Which is the better fit for `useOptimistic`: toggling a bookmark or confirming a bank transfer?
A: The bookmark, because success is very likely and a wrong guess is harmless.
Extra: Money movement should not look complete before the server confirms it.

---

Q: [Ch06 / Forms] Why keep an optimistic value in `useOptimistic` rather than writing it into confirmed state?
A: The temporary value gives way to confirmed state when the action finishes, so a rejected guess does not persist.
Extra: The server's answer is the record.

---

Q: [Ch06 / Forms] A rejected submission clears an uncontrolled field. How do you preserve what the user typed?
A: Return the submitted value in the error state and use it as `defaultValue`.
Extra: Do not echo sensitive values such as passwords without a deliberate reason.

---

Q: [Ch06 / Forms] Why can a broad `try/catch` around `redirect()` stop the redirect?
A: `redirect()` works by throwing, so the catch can swallow it.
Extra: Call it after the `try/catch`, once success is known.

---

Q: [Ch06 / Version Skew] Client and server import the same TypeScript type. Why can they still disagree in production?
A: They may be running different builds.
Extra: Shared types check only code compiled together; old tabs, rolling deploys and rollbacks mix versions.

---

Q: [Ch06 / Version Skew] A request needs a new required field, but old tabs are still open. What must the server do first?
A: Accept requests both with and without the field.
Extra: Require it only after supported clients all send it.

---

Q: [Ch06 / Version Skew] You want to remove a response field. What must be true before the server stops sending it?
A: No client version still in use depends on it.
Extra: Deploying the new client does not update tabs that are already open.

---

Q: [Ch06 / Version Skew] Why can adding `"refunded"` to a response's status union break an older client?
A: The old code has no handling for the new value.
Extra: Deploy receivers that can handle it before any sender emits it.

---

Q: [Ch06 / Version Skew] A new release writes a new stored status, then gets rolled back. What compatibility work should have shipped earlier?
A: Support for reading that status in the version you might roll back to.
Extra: A rollback restores old code but does not automatically restore old data.

---

Q: [Ch06 / API Contracts] Why map a database row to a response field by field instead of spreading the row?
A: So storage changes or newly added private columns do not automatically change the public contract.
Extra: A row type describes storage; a contract type is a promise to other code.

---

Q: [Ch06 / Retries] A write request times out. What can the client conclude about the write?
A: Nothing: the outcome is unknown.
Extra: The server may have committed before the response was lost, so a blind retry can duplicate it.

---

Q: [Ch06 / Retries] What is the difference between a safe operation and an idempotent one?
A: Safe asks only to read; idempotent may change state, but repeating it has the same intended effect as doing it once.
Extra: An idempotent operation need not return the same response every time.

---

Q: [Ch06 / Retries] A checkout client makes a new idempotency key for every retry. Why does protection fail?
A: The server sees each attempt as a different intent.
Extra: Create one key per intent and reuse it across attempts.

---

Q: [Ch06 / Retries] Why can two concurrent requests both pass a check-then-insert deduplication test?
A: Both can check before either insert is visible.
Extra: A unique constraint atomically picks one winner.

---

Q: [Ch06 / Retries] Why must the key claim and the database effect share one transaction?
A: So a failure cannot commit one without the other.
Extra: A committed claim with no effect could make every retry skip work that never happened.

---

Q: [Ch06 / Retries] A used idempotency key arrives with a different payload. Why reject it instead of returning the stored result?
A: It conflicts with the original intent, so the old result would misrepresent the new request.
Extra: Store a payload fingerprint with the key to detect this.

---

Q: [Ch06 / Retries] A transaction deduplicates an order, then its code sends an email. Why is the email not covered?
A: The database transaction cannot atomically commit or roll back an external effect.
Extra: Use provider-supported idempotency or a delivery design that tolerates retries.

---

Q: [Ch06 / Pagination] Why can offset pagination repeat an item while new rows are added to the top of a feed?
A: Insertions shift existing rows to later positions.
Extra: A cursor resumes relative to a sort position instead of a row count.

---

Q: [Ch06 / Pagination] Why is ordering only by `created_at` insufficient for a cursor?
A: Tied timestamps have no defined unique order, so rows can be skipped or repeated.
Extra: End the sort with a unique column and include both values in the cursor.

---

Q: [Ch06 / Pagination] A cursor passes a database timestamp with microseconds through a JavaScript `Date`. What can go wrong?
A: Precision is cut to milliseconds, so the next page can skip or repeat rows.
Extra: The cursor must preserve each sort key at full precision.

---

Q: [Ch06 / Pagination] For `ORDER BY created_at DESC, id DESC`, which comparison selects rows after the cursor?
A: `(created_at, id) < (cursor_created_at, cursor_id)`
Extra: Descending order continues toward smaller sort positions.

---

Q: [Ch06 / Pagination] You fetch `limit + 1` rows to detect another page. Which row supplies the next cursor?
A: The last row actually returned, not the extra row.
Extra: With a strict comparison, using the extra row's position would skip it.

---

Q: [Ch06 / Pagination] A cursor passes schema validation and contains `tenantId`. Why not use that value to control visibility?
A: A valid shape does not prove the server issued it or that the caller may access that tenant.
Extra: Derive visibility filters from server-side identity and logic.

---

Q: [Ch06 / Pagination] Why should an invalid cursor return 400 instead of page 1?
A: Falling back hides the client's error and can silently repeat results.
Extra: A missing cursor can mean "start"; a malformed one should not.

---

Q: [Ch06 / Pagination] Items are sorted by a frequently changing score. Why can a cursor still skip or repeat them?
A: Items can move across the saved sort position between requests.
Extra: Use a stable sort key or paginate over a snapshot.
