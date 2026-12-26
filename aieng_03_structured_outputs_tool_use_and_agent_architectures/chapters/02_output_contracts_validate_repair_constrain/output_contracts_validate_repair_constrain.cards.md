---
deck: Learning::aieng_03_structured_outputs_tool_use_and_agent_architectures
tags: [weave, ch02]
status: draft
---

Q: [Ch2 / Parse–Validate–Act] A reply contains two tool calls. The first is valid and the second has a bad argument. Why should the gateway check both before running either?
A: Running as you check can leave a side effect from a reply that is later rejected.
Extra: Validation changes nothing, so finishing it first prevents partial execution caused by bad input, though a tool can still fail during `act`.

---

Q: [Ch2 / Parse–Validate–Act] How does a failure at `validate` differ from a failure at `act` in what you know about the outside world?
A: At `validate`, no tool ran. At `act`, the effect may or may not have happened.
Extra: A timeout after a write was sent is not evidence that the write failed, so blind retrying is unsafe.

---

Q: [Ch2 / Parse–Validate–Act] In Python, a schema field requires an integer and the model sends `true`. Why can a plain `isinstance(value, int)` check let it through?
A: `bool` is a subclass of `int`, so booleans must be excluded explicitly.
Extra: Reject the value rather than converting it to `1`, because conversion invents an intent the reply did not state.

---

Q: [Ch2 / Bounded Repair] What must a repair request carry that a plain retry does not?
A: The rejected reply and the specific failure, including its error path.
Extra: This gives the next call something to correct instead of drawing again under the same conditions.

---

Q: [Ch2 / Bounded Repair] First attempts pass 70% of the time. Why is it wrong to predict `1 - 0.3³` success within three attempts?
A: The formula assumes every attempt is independent with the same 70% success rate, but requests that already failed tend to be harder.
Extra: Some requests can have a near-zero chance of success, such as those missing required information, so measure per-attempt pass rates.

---

Q: [Ch2 / Bounded Repair] An order ID is required, but the user never gave one. Should the repair loop retry or ask the user?
A: Ask the user.
Extra: More attempts add no missing fact and can only raise the chance of a plausible invented ID.

---

Q: [Ch2 / Bounded Repair] A repair loop caps model calls at `k`. Why can a request still never reach success or fallback?
A: One model call may hang and never return.
Extra: An attempt cap bounds the count of calls, while a timeout or deadline bounds the waiting.

---

Q: [Ch2 / Token Masking] How does token masking differ from a validate-and-retry loop in when illegal output is handled?
A: Masking removes illegal tokens before each draw, while retrying rejects output after it has been generated.
Extra: Masking changes the sampling shares for this generation and does not train the model.

---

Q: [Ch2 / Token Masking] Token A has a 50% share and is illegal. Legal tokens B, C and D have 30%, 10% and 10%. What is B's share after masking?
A: 60%.
Extra: Divide by the surviving total, `30 / (30 + 10 + 10)`.

---

Q: [Ch2 / Grammar Generator] A candidate token begins with a legal character. Why is that not enough to allow it?
A: A token can span several characters, and a later one may break the grammar.
Extra: Test every character on a copy of the state, so trying a candidate never moves the real position.

---

Q: [Ch2 / Grammar Generator] After a nested `}`, why can the current symbol alone fail to determine the legal next characters?
A: The next move depends on which container is still open.
Extra: A stack remembers this by pushing on each open bracket and popping on its matching close.

---

Q: [Ch2 / Grammar Generator] Every committed token has been legal. Why must the generator still check for `DONE` before allowing the end token?
A: A legal prefix may still be an unfinished document.
Extra: A step budget stops endless generation but does not make the partial output complete.

---

Q: [Ch2 / Schema to Grammar] A schema has an array of flat objects, and another has a tree whose nodes contain child nodes. Which needs a stack for unlimited depth, and why?
A: The tree, because its rule refers to itself and each open level must be remembered.
Extra: Repeating array items is a loop, which a state table can handle without recursion.

---

Q: [Ch2 / Schema to Grammar] Why can a provider silently ignoring a `maximum` keyword be more dangerous than rejecting it with HTTP 400?
A: Ignoring it can return a successful reply with an out-of-range value that gets written, while rejection fails visibly.
Extra: Keyword support varies by provider and model and can change, so verify it for the one you use.

---

Q: [Ch2 / Schema to Grammar] Your SDK strips an unsupported length limit before sending the schema. Which schema should post-validation use?
A: The original full schema, not the stripped one that was sent.
Extra: A limit moved into a `description` only guides the model and is not enforced.

---

Q: [Ch2 / Constraint Failures] A strict-schema reply fails to parse, and its stop reason says the output limit was reached. What should change?
A: The output budget, or the size of the requested output.
Extra: The grammar restricted each token but could not make generation continue to the closing bracket.

---

Q: [Ch2 / Constraint Failures] Why should a refusal be routed differently from a malformed reply?
A: A refusal declines the task, so it should go to escalation or a defined alternative instead of format repair.
Extra: The API request can succeed while the content falls outside the schema, so check refusal and stop signals before parsing.

---

Q: [Ch2 / Constraint Failures] A required `priority` enum offers only `low` or `high`, but the input lacks the facts to decide. What does strict masking encourage?
A: An unsupported choice that looks valid.
Extra: Add an abstain option and give it its own code branch so it is never written as ordinary data.

---

Q: [Ch2 / Semantic Checks] A refund names a real order belonging to another customer. Which check must catch it?
A: An ownership check against the authenticated session user.
Extra: Existence proves only that the row is there, and a user ID written by the model cannot grant authority.

---

Q: [Ch2 / Semantic Checks] The database times out while checking whether an order exists. What should the gateway conclude?
A: It cannot verify the order, so it must not write.
Extra: Reporting "not found" would turn an unknown into a false fact.

---

Q: [Ch2 / Semantic Checks] Two concurrent refunds both read 1000 cents as refundable. Why is checking before writing insufficient?
A: The balance can change between check and write, allowing both refunds to proceed.
Extra: The write itself must enforce the limit atomically, for example with a conditional update in the same transaction.

---

Q: [Ch2 / Semantic Checks] A 1000-cent refund on a 4000-cent order is retried and still fits the remaining balance. What protection is missing?
A: Duplicate prevention, such as an idempotency key reused across retries of that one refund.
Extra: A balance rule limits the total but cannot tell a retry from a second intended refund.

---

Q: [Ch2 / Semantic Checks] A refund passes schema, existence, ownership and business-rule checks. Why can it still be wrong?
A: It can name a different eligible order from the one the customer meant.
Extra: Passing means the action is allowed, not intended, so clarify an ambiguous target with the user.

---

Q: [Ch2 / Decision Schemas] `refund_amount` makes sense only when `action` is `refund`. Why put it inside that variant instead of making it optional on one shared object?
A: The variant structure rules out invalid combinations of action and field.
Extra: Make it required within a closed variant, so a refund cannot omit it and other actions cannot carry it.

---

Q: [Ch2 / Decision Schemas] The authenticated `user_id` is already known to code. Why leave it out of the model's decision schema?
A: Asking the model to restate it creates a chance for a wrong or manipulated value.
Extra: Code should attach trusted identity after the model has made its decision.

---

Q: [Ch2 / Decision Schemas] Why place decision-relevant facts before the action union in generation order?
A: The action is then generated after those facts and can condition on them.
Extra: This relies on the provider following that field order, and a stated fact is still not a verified fact.
