---
deck: Learning::aieng_03_structured_outputs_tool_use_and_agent_architectures
tags: [weave, ch00]
status: draft
---

Q: [Code / return vs print] A function prints the correct total, but `result = f()` leaves `result` as `None`. Why?
A: The function printed the value but never returned it.
Extra: `print` shows a value to a person; `return` hands it to the calling code.

---

Q: [Code / Nested access] In `order["items"][0]["name"]`, what does the `[0]` step do?
A: It takes the first element of the list stored under `"items"`.
Extra: Each bracket pair moves one level inward, and list positions start at `0`.

---

Q: [Control Flow / Exceptions vs bad values] A reply loads cleanly with `"quantity": -3`. Will a surrounding `try`/`except` handle it?
A: No. Nothing was raised, so you need an explicit `if` test or validation rule.
Extra: `except` reacts to raised exceptions, not to values that are merely wrong.

---

Q: [Control Flow / Retry limit] A loop says `while status != 200:` and resends a read request. What essential rule is missing?
A: A rule for giving up, such as a maximum number of attempts.
Extra: If the condition never becomes false and nothing else exits, the loop runs forever.

---

Q: [Control Flow / range] How many attempts does `for attempt in range(1, 4):` allow if nothing exits early?
A: Three: attempts 1, 2 and 3.
Extra: `range(a, b)` stops before `b`.

---

Q: [Control Flow / Giving up] Why is returning `""` risky when every retry has failed?
A: The caller may treat it as a real answer.
Extra: Raise an error or return a clearly marked fallback so failure stays visible.

---

Q: [APIs / Timeout vs error status] How does a timeout differ from a 500 reply in what you receive?
A: A 500 is a reply with a status code; a timeout gives no reply and no status code.
Extra: For a write, neither one proves that nothing changed.

---

Q: [APIs / Unknown write] An `INSERT` request times out. What should you do before resending it?
A: Read by its reference to see whether the row exists.
Extra: A blind resend can create a duplicate.

---

Q: [APIs / Meaning of not found] After a timed-out write, a lookup by reference finds nothing. What can you conclude?
A: Only that the write has not been seen yet.
Extra: The original request may still take effect later.

---

Q: [Databases / UPDATE scope] You mean to mark one order as shipped but omit `WHERE`. What changes?
A: Every row in the table gets the update.
Extra: `WHERE` limits which rows an `UPDATE` touches.

---

Q: [Databases / commit] A `sqlite3` insert is visible on the same connection but gone after the program restarts. What step was likely missed?
A: `commit`.
Extra: With `sqlite3` as used in this course, an uncommitted write does not persist.

---

Q: [Model Call / No memory] Why must a follow-up model call include the earlier messages?
A: The model keeps no memory between calls, so it can use only what this request supplies (plus its training).
Extra: Resending history makes each call larger and more costly.

---

Q: [Model Call / Missing facts] A model is asked for an order's delivery date, which is in neither its training nor the request. What is the risk?
A: It may produce a plausible but invented date.
Extra: It chooses likely next tokens; likely text is not a verified fact.

---

Q: [Model Call / Context window] Why can a very long input leave too little room for the answer?
A: Input and reply share one token limit.
Extra: The context window covers both, not the input alone.

---

Q: [Model Call / Temperature] Next-token shares are 70%, 20% and 10%. What does raising the temperature tend to do?
A: It evens out the shares, so less likely tokens are drawn more often.
Extra: Temperature changes the odds of a draw, not what the model knows.

---

Q: [Model Call / Program-owned values] Your program already knows the record ID for an update. Should the model supply it in its reply?
A: No. Keep the ID in a program variable and use it directly.
Extra: Passing a known value through generated text adds a chance of changing it.

---

Q: [JSON / Two gates] Contrast a failure at the loading gate with a failure at the schema gate.
A: Loading fails when text is not readable as JSON; schema validation fails when a loaded value breaks the shape rules.
Extra: A successful load says nothing about required keys or expected types.

---

Q: [JSON Schema / properties vs required] A key is listed under `properties` but not `required`, and the object omits it. Does validation fail?
A: No. The key is optional.
Extra: `properties` constrains a key if present; `required` demands presence.

---

Q: [JSON Schema / Open objects] Why can the misspelled optional key `gift_nte` pass validation unnoticed?
A: The object is open, so unlisted keys are allowed.
Extra: `"additionalProperties": false` closes that object.

---

Q: [JSON Schema / Nested closing] The outer object has `"additionalProperties": false`. Can an inner object still accept extra keys?
A: Yes, unless the inner object's schema also closes it.
Extra: Closing applies to one object level and does not pass down.

---

Q: [JSON Schema / Empty arrays] Why does `[]` satisfy an array schema that has only `type` and `items` rules?
A: There is no element that can break the `items` rule.
Extra: A non-empty requirement needs its own rule, such as `minItems`.

---

Q: [Python JSON / Non-standard numbers] `json.loads` accepts the text `NaN`. Does this show the text is valid JSON?
A: No. Python's loader accepts `NaN`, `Infinity` and `-Infinity` as extensions.
Extra: The `parse_constant` argument can be used to reject them.

---

Q: [Python JSON / Duplicate keys] Loading `{"qty": 1, "qty": 9}` with default `json.loads` gives what value for `qty`?
A: `9`; the earlier value is silently discarded.
Extra: A later schema check cannot see the lost duplicate.

---

Q: [Validation / bool trap] Why can `isinstance(value, int)` wrongly accept `true` from JSON as an integer?
A: It loads as `True`, and Python's `bool` is a subclass of `int`.
Extra: Exclude `bool` explicitly in the integer check.

---

Q: [Validation / Recursive errors] A nested value is invalid and the recursive call detects it, but the top-level error list is empty. What is the likely bug?
A: The caller did not add the self-call's errors to its own list.
Extra: Each recursive call checks one level, so its results must travel back up.

---

Q: [Validation / Unsupported keywords] Your hand-written validator meets a schema keyword it does not implement. What should it do?
A: Refuse the schema and report the unsupported keyword.
Extra: Silently ignoring it would make an unchecked rule look enforced.

---

Q: [Validation / Shape vs truth] An order has a numeric price and passes its schema with no errors. How do you establish that the price is correct?
A: Compare it with a trusted source, such as the product database.
Extra: An empty error list means the value follows the rules, not that it is true.

---

Q: [State Machines / Legal move] A step named `refund` exists in the transition table. Why might it still be illegal now?
A: It may not be listed in the current state's row.
Extra: Legality depends on the pair of current state and event.

---

Q: [State Machines / Acceptance] A run made only legal moves but stopped in a non-terminal state. Is it accepted?
A: No. Acceptance also requires ending in a terminal state.
Extra: An unfinished run can contain no illegal move.

---

Q: [State Machines / Side effects] Why check the transition table before sending a payment rather than only after the run?
A: A later check can detect the illegal payment but cannot prevent it.
Extra: The guard must sit ahead of the side effect.

---

Q: [State Machines / Cycles] A table allows `retrying → retrying`. Why does it not guarantee that the run ends?
A: That legal self-loop can repeat indefinitely.
Extra: Bound it with a counter or with separate states for each attempt.

---

Q: [Grammars / Fixed states vs stack] Why can a fixed-state machine not check bracket nesting of unlimited depth?
A: It must eventually treat two different depths as the same state.
Extra: Adding states only raises the depth at which it fails.

---

Q: [Grammars / Why a stack] Why is counting opening and closing brackets insufficient for mixed `[]` and `{}`?
A: Counts lose the order in which each bracket type must be closed.
Extra: A stack makes the most recently opened bracket close first.

---

Q: [Grammars / Recursion exit] What goes wrong if every alternative of a recursive rule leads back to that rule?
A: No derivation from it can finish.
Extra: At least one route must end the recursion.

---

Q: [Grammars / Bracket check vs JSON] Why can `[1 1]` pass a bracket-stack check yet fail to load as JSON?
A: Its brackets match, but the comma between the two values is missing.
Extra: Matching brackets is only one of JSON's grammar requirements.

---

Q: [Chance / Chained success] Five independent steps each succeed with share 0.95, and any failure stops the run. About what share finishes?
A: About 0.77, which is 0.95 multiplied by itself five times.
Extra: A chain can be noticeably less reliable than any one of its steps.

---

Q: [Chance / Surviving runs] Of 1,000 runs, step 1 passes 90% and step 2 independently passes 80%. How many runs stop at step 2?
A: 180, which is 20% of the 900 that reached it.
Extra: Runs stopped at step 1 never attempt step 2.

---

Q: [Chance / Shared cause] Two steps fail only when one shared service is down, which affects 10% of runs for the whole run. Why is `0.9 × 0.9` wrong?
A: The steps are not independent; the run succeeds with share 0.9.
Extra: Model the shared outage once.

---

Q: [Chance / Simulation] The calculation predicts 729 successes in 1,000 runs, but a simulation gives 741. Does this alone show a bug?
A: No. A gap of this size is ordinary random variation.
Extra: The calculated count is an expectation, not a guaranteed result.

---

Q: [Synthesis / Gates before action] A model reply is meant to trigger a refund. It loads and matches the schema. Which check covers whether refunding is allowed at this point?
A: The transition check against the current state.
Extra: Loading checks syntax, the schema checks shape, and the state machine checks order; facts need their own check.
