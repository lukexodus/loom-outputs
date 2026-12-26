## When Constraints Still Fail: Truncation, Refusal, and Forced Guesses

### Advance Organizer

In **ch02.it05** you learned that a schema can be compiled into a grammar, and a token mask then blocks every next token the grammar does not allow.

A mask controls **which** token may come next. It leaves three gaps:

| Gap | Question the mask does not answer | What goes wrong |
| --- | --- | --- |
| **Truncation** | Will the model get enough tokens to finish? | You receive half an object |
| **Refusal** | Will the model agree to do the task? | You receive an apology instead of an object |
| **Forced guess** | Does the model have the information it needs? | You receive a complete, valid, invented value |

This unit adds the checks that sit between "a reply arrived" and "my code acts on it." That matters most when acting means a **side effect**, such as writing a refund to a database.

> [!question] Entry Prediction  
> Your harness asks for this object, with a mask enforcing the schema: an `order_id` (string), a `refund_reason` (one of `damaged`, `late`, `wrong_item`) and an `amount` (number). All three are required.
>
> 1. The output token limit is reached just after the model writes the `14` of `1450`. What does your program receive?
> 2. The customer's message is only "Please refund order A-1042." What appears in `refund_reason`?
>
> Write both predictions down before continuing.

> [!check]- Answer & Why
>
> 1. A normal, successful reply (status code 200) containing **partial text** that ends in `"amount":14`. Nothing raises an error until your code tries to parse it. The reply also carries a field saying why generation stopped.
> 2. One of the three listed reasons, even though the customer gave none. The mask allows nothing else at that position.

---

### Intuition to Formalism (Concreteness Fading)

#### Failing trace 1: the loop that cannot succeed

A **stop reason** is a label the provider attaches to each reply, saying why the model stopped writing. Here the harness ignores it. The output limit (`max_tokens`, the most tokens the reply may use) is set too low.

```text
step 1  call model   max_tokens=20
        reply        {"order_id":"A-1042","refund_reason":"damaged","amount":14
        stop reason  max_tokens                      <-- never read
step 2  parse        FAIL: Expecting ',' delimiter: line 1 column 59 (char 58)
step 3  call model   max_tokens=20   + "Invalid JSON, please fix: Expecting ',' ..."
        reply        {"order_id":"A-1042","refund_reason":"damaged","amount":14
step 4  parse        FAIL: (same error)
step 5  ... repeats until the attempt cap, or forever without one
```

The **first divergence** is step 1. The parse error at step 2 is a later symptom, and it points the wrong way: it complains about a missing comma, while the real problem is missing room.

A tempting "fix" is worse. Suppose someone adds code that appends a `}` to broken replies:

```json
{"order_id":"A-1042","refund_reason":"damaged","amount":14}
```

This parses. It passes the schema. It refunds **14 instead of 1450**, and no error is raised.

#### Failing trace 2: repairing a "no"

A **refusal** is a reply in which the model declines the task, usually for safety reasons. It can arrive as ordinary prose that ignores your schema.

```text
step 1  call model
        reply        I can't help with that request.
        stop reason  refusal                         <-- never read
step 2  parse        FAIL: Expecting value: line 1 column 1 (char 0)
step 3  call model   + "Reply with JSON only."
        reply        I'm not able to assist with this.
step 4  ... three paid calls later: "model produces bad JSON"
```

The log blames formatting. The model was never having a formatting problem.

#### Failing trace 3: the confident invention

```text
ticket   "Please refund order A-1042."
reply    {"order_id":"A-1042","refund_reason":"damaged","amount":1450}
         stop reason: normal    parse: ok    schema: ok
action   create_refund(...)  -> row written, reason = "damaged"
```

Every check passed. The customer never said anything was damaged and never gave an amount.

#### Where the invention comes from

The shares below are **invented for illustration**. Look at the position just inside the quotes of `refund_reason`:

| What the model would write next | Share before mask | Allowed? | Share after rescaling |
| --- | --- | --- | --- |
| `damaged` | 12% | yes | $12 / 30 = 40\%$ |
| `late` | 9% | yes | $9 / 30 = 30\%$ |
| `wrong_item` | 9% | yes | $9 / 30 = 30\%$ |
| words meaning "it doesn't say" | 70% | **no** | 0% |

The model leaned heavily toward saying the reason was not stated. The mask deleted that route and divided its share among the survivors. Over 100 runs you would expect about 40 `damaged`, 30 `late` and 30 `wrong_item`, all with no support in the ticket.

The repair is an **explicit abstain option**: a legal way, written into the schema, to say "I cannot determine this." To *abstain* means to decline to pick.

<!-- tapestry-visual:start id=ch02.it06.v1 -->
![Two refund forms. The one with only three reasons has an unsupported box ticked. The one with a fourth cannot-tell box has that box ticked.](Attachments/ch02_it06_v1.png)
*Without an abstain box, a tick on the form says nothing about whether the note supported it.*
<!-- tapestry-visual:end id=ch02.it06.v1 -->

In the analogy, the form is the schema, the tick boxes are the `enum` values, and the added box is `cannot_determine`. **Where it breaks:** a human clerk can scribble in the margin or leave the form blank. A masked model producing a required field can do neither.

#### The abstain schema

```json
{
  "type": "object",
  "properties": {
    "order_id": {"type": "string"},
    "refund_reason": {"enum": ["damaged", "late", "wrong_item",
                               "other", "cannot_determine"]},
    "amount": {"type": ["number", "null"]}
  },
  "required": ["order_id", "refund_reason", "amount"],
  "additionalProperties": false
}
```

Two forms of abstaining appear here:

- **For a choice:** add a value to the `enum`.
- **For an open value** such as a number: let `type` be a list, so the value may be a number **or** `null`. The field stays required, so the model must write something, and "nothing known" is now a legal something.

Also tell the model when to use these, in the system message: "If the ticket does not state the reason or amount, use `cannot_determine` or `null`."

`other` and `cannot_determine` differ. `other` means "a reason was given, and it is not on the list." `cannot_determine` means "no reason can be found."

#### The abstract rule

```mermaid
flowchart TD
    R["Reply arrives"] --> S{"Why did it stop?"}
    S -->|"cut off"| L["Do not parse. Raise the limit and retry under the cap"]
    S -->|"refused"| F["Do not repair. Escalate to a person"]
    S -->|"anything unrecognized"| U["Do not act. Record it"]
    S -->|"complete"| V{"Parses and passes schema?"}
    V -->|"no"| E["Feed the error back and retry under the cap"]
    V -->|"yes"| A{"Abstained?"}
    A -->|"yes"| H["Get the missing fact or escalate"]
    A -->|"no"| D["Act"]
```

> **Act only if** the reply is complete **and** not refused **and** valid **and** not abstained.  
> Check the stop reason **before** you read the content.

---

### First-Principles Mechanism & Misconceptions

#### Why the mask cannot prevent truncation

The model is a next-token chooser with no memory (**ch00.it04**). It writes one token, then chooses the next. Generation can end because the model reaches a natural end, or because something outside the model cuts it off.

The output limit is a **counter**, separate from the grammar. The grammar may be in the middle of the object, with an unclosed `{` still on its stack. When the counter runs out, generation stops there. In state-machine terms, the run ended **before reaching an accepting state**.

A cut-off JSON *object* will not parse, because its final `}` is missing. A parse failure still does not tell you **why** it failed. The stop reason does.

#### What providers actually send

**Claude API.** The documentation says to parse JSON output only when `stop_reason` is `end_turn`, and a strict tool's input only when it's `tool_use`. At the token limit you get `max_tokens`, and thinking tokens count toward that limit, so leave room for them too. For a refusal, the status code is still 200 and `stop_reason` is `"refusal"`, and the refusal message overrides the schema. [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/troubleshooting)[platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/troubleshooting.md)

**OpenAI API.** The schema guarantee covers finished, non-refused output, so your code still handles refusals, incomplete responses and API errors. In the Chat Completions interface, `finish_reason: "length"` means the token limit was hit. A refusal appears in a separate `refusal` field on the message and can come with `finish_reason: "stop"`, so check that field first. [developers.openai.com](https://developers.openai.com/docs/guides/structured-outputs?api-mode=chat)[community.openai.com](https://community.openai.com/t/length-finish-reason-error-despite-not-exceeding-completion-limit/1134876)

Turn these into your own small set of values, so the rest of your code does not depend on one provider:

```python
def stop_from_claude(stop_reason):
    if stop_reason == "end_turn":
        return "complete"
    if stop_reason == "max_tokens":
        return "cut_off"
    if stop_reason == "refusal":
        return "refused"
    return "other"

def stop_from_openai_chat(finish_reason, refusal):
    if refusal:                      # check this first
        return "refused"
    if finish_reason == "length":
        return "cut_off"
    if finish_reason == "stop":
        return "complete"
    return "other"
```

#### Worked example: the complete gate

`call_model` returns `{"stop": ..., "text": ...}`. `schema_check` is your recursive validation walk, and returns a list of errors with their paths.

```python
import json

def get_refund(call_model, schema_check, messages):
    max_tokens = 200
    for attempt in range(3):                      # 1. attempt cap
        reply = call_model(messages, max_tokens)
        stop = reply["stop"]

        if stop == "cut_off":                     # 2. before parsing
            max_tokens = max_tokens * 2
            continue
        if stop == "refused":                     # 3. no repair
            return {"ok": False, "error": "refused", "detail": reply["text"]}
        if stop != "complete":                    # 4. unknown: do not act
            return {"ok": False, "error": "unknown_stop", "detail": stop}

        try:                                      # 5. parse
            data = json.loads(reply["text"])
            errors = schema_check(data)           # 6. validate
        except json.JSONDecodeError as e:
            errors = [str(e)]

        if errors:                                # 7. repair
            messages = messages + [
                {"role": "assistant", "content": reply["text"]},
                {"role": "user", "content": f"Invalid: {errors}. Send a corrected object."},
            ]
            continue

        if data["refund_reason"] == "cannot_determine" or data["amount"] is None:
            return {"ok": False, "error": "abstained", "detail": data}   # 8

        return {"ok": True, "value": data}        # 9. only now may code act

    return {"ok": False, "error": "attempt_cap", "detail": stop}
```

| Step | Why it is there |
| --- | --- |
| 1 | Every retry path, including truncation, must end |
| 2 | The request has to **change**. An identical request tends to fail the same way. The broken text is not added to the message list |
| 3 | A refusal is a decision, and pressing for JSON does not address it |
| 4 | A stop reason you have not planned for must never fall through to "act" |
| 5–7 | The bounded repair loop from **ch02.it02**, now reached only by complete replies |
| 8 | An abstain is a valid answer. It is returned, **not** repaired |
| 9 | The single path to a side effect |

The worst case for cut-offs is limits of 200, 400 and 800, or at most $1400$ output tokens before the harness gives up.

The repaired trace records the stop reason at every step, so the cause is visible at once:

```text
attempt=1 max_tokens=20 stop=cut_off   action=raise_limit
attempt=2 max_tokens=40 stop=complete  parse=ok schema=ok abstained=no  action=accept
```

#### Boundary conditions

- **Not every cut comes from your limit.** If the context window itself is full, raising `max_tokens` will not help. In the code above, map such a signal to `"other"` and record it.
- **A reply can be cut before any JSON appears.** If thinking used up the limit, the text may be empty.
- **Some newer models can miss the schema even without truncation or refusal.** For Claude models later than 5.5, the documentation describes a `schema_enforcement_failed` stop reason. The gate handles it as `"other"`. Do not assume every provider or model enforces a schema through the mask you studied. [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/output-that-never-matches)
- **An abstain option permits honesty; it does not guarantee it.** The model can still pick `damaged` for a ticket that says nothing.

#### Misconception 1: "Schema-constrained output is always complete"

> [!question] Predict  
> You enable strict schema mode. A colleague says, "We can delete the stop-reason check, because the output must match the schema." What happens to a 300-item list with a limit that fits about 100 items?

> [!check]- Answer & Why  
> **Refute:** you get roughly 100 items and then a cut, with the array and object left open. The mask only filtered each token as it was chosen. It could not add tokens after the limit.
>
> **Repair:** "Constrained" means *every token written so far is allowed*. It does not mean *the writing finished*. Only the stop reason tells you it finished.

#### Misconception 2: "A required enum makes the model's choice trustworthy"

> [!question] Predict  
> A field is required, with `enum` values `["approve", "reject"]`. The document to be judged failed to load, so the message holds an empty string. What comes back?

> [!check]- Answer & Why  
> **Refute:** `approve` or `reject`, fully valid. The model had nothing to judge, but no other answer was legal. This is a silent failure: a loading bug now looks like a decision.
>
> **Repair:** an `enum` limits the **set** of answers. It says nothing about whether there is a **basis** for any of them. Add `cannot_determine`, make code branch on it, and separately check that the document actually loaded.

---

### Contrasting Cases

|  | A: Line-item extraction | B: Declined request | C: Missing fact | Non-example: misread fact |
| --- | --- | --- | --- | --- |
| Situation | Long nested array from a big invoice | Model will not do the task | Ticket never states a reason | Ticket says "box arrived crushed" |
| Reply | Half an object | Prose | Valid object | Valid object with `late` |
| Stop reason | cut off | refused (or a refusal field) | complete | complete |
| Caught by | Stop-reason check | Stop-reason or refusal check | Abstain option | **None of this unit's checks** |
| Response | Raise limit or ask for less | Escalate | Ask the customer or escalate | Needs further checking |

The non-example is **not** a forced guess. The information was there, and the model chose wrongly anyway. It is the familiar "well-formed but wrong arguments" failure, and an abstain option does not fix it. The next unit takes up that problem.

#### Faded example: you finish it

> [!question] Complete the three blanks  
> A harness sorts incoming requests by urgency before creating a database row.
>
> 
>
```python
schema_urgency = {"enum": ["low", "high", ______]}        # blank 1

if reply["stop"] == "cut_off":
    ______                                                # blank 2
# ... refused, unknown, parse and validate as before ...
if data["urgency"] == "cannot_determine":
    ______                                                # blank 3
create_ticket(data)
```

> [!check]- Answer & Why
>
> 1. `"cannot_determine"`, so a vague request is not forced into `low` or `high`.
> 2. `max_tokens = max_tokens * 2` followed by `continue`, inside the capped loop. The request changes and the partial text is never parsed.
> 3. `return {"ok": False, "error": "abstained", "detail": data}`. Without this early return, `cannot_determine` flows into `create_ticket`, and adding the option protects nothing.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a token mask can guarantee that each token is legal and still hand you an unparseable reply.

> [!check]- Answer & Why  
> The mask filters the choice of each next token. The output limit is a separate counter. If the counter runs out while the grammar still has open structure, generation stops before an accepting state. Legal tokens so far do not add up to a finished object.

> [!question] 2. Discrimination  
> Name the failure and the response for each:
>
> - (a) Status 200, text is `{"items":[{"sku":"K1","qty":2},{"sku":`
> - (b) Status 200, text is `I can't assist with that.`
> - (c) The request times out and no reply arrives.
> - (d) `{"refund_reason":"cannot_determine","amount":null, ...}`

> [!check]- Answer & Why
>
> - (a) Truncation, which you confirm from the stop reason. Raise the limit under the cap. Do not patch the brackets, because you would silently lose items.
> - (b) Refusal, confirmed from the stop reason or refusal field. Escalate. A repair message treats a decision as a typing mistake.
> - (c) Neither. It is a request timeout, so there is no stop reason to read. Handle it in your request-level error path. If the call could have caused a write, remember the lost-reply problem.
> - (d) A correct abstain. Get the missing facts or escalate. It is not an error to be retried.

> [!question] 3. Novel transfer  
> A nightly job reads scanned permit applications and writes `{"permit_type": "building" | "business" | "event", "attendee_count": integer}` to a database. `attendee_count` matters only for events, and some scans are unreadable. Redesign the schema fields and list the checks before the insert.

> [!check]- Answer & Why
>
> - Add `cannot_determine` to the `permit_type` enum, so an unreadable scan is not labeled at random.
> - Add `other` if real applications can fall outside the three types.
> - Make `attendee_count` `{"type": ["integer", "null"]}` and keep it required, so a building permit or a blurry number does not force an invented count. Tell the model to use `null` in those cases.
> - Before the insert: stop reason is complete, not refused, parses, passes the schema, `permit_type` is not `cannot_determine`, and an event does not have a `null` count.
> - Send every rejected scan to a person with the reason recorded. A nightly job has nobody watching, so dropping it silently would hide the failure.

> [!question] 4. Spiral link  
> A teammate handles an abstain by feeding it back into the repair loop: "cannot_determine is not acceptable. Choose a real reason." Using what you know about repair loops and the memoryless model call, what will happen, and why?

> [!check]- Answer & Why  
> The next call sees only the message list, which now demands a real reason while containing no new facts about the order. The model is likely to comply by picking one, and if the mask or your message rules out abstaining, you have rebuilt the forced guess. A repair loop helps when the error message tells the model something it can fix. It cannot supply information the ticket never contained.

---

### Retention Anchors

**Primitives**

- **Stop reason:** why generation ended. Read it first.
- **Truncation:** a correct beginning with no end.
- **Refusal:** a successful request whose content declines the task, possibly outside your schema.
- **Abstain option:** a legal way to say "cannot determine."

**Causal edges**

- Output limit reached → grammar unfinished → parse failure → *change the limit, not the wording*
- Refusal → schema not followed → *escalate, do not repair*
- No abstain option + missing fact → mask removes "I don't know" → confident invention
- Abstain option + no code branch → the abstain gets written as if it were data

**Refuted**

- ~~Constrained output is always complete.~~ Constraints govern tokens written, not whether writing finished.
- ~~A required enum makes the choice trustworthy.~~ It guarantees membership in a list, not a reason for the pick.
- ~~A broken reply should always go to the repair loop.~~ Find out why it broke first.
