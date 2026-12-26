## Designing Decision Schemas

### Advance Organizer

**Goal.** Turn a policy written in ordinary sentences into a schema where each legal next move has its own shape, and mixed-up moves cannot be written.

**Refresher (ch02.it07).** A reply can have the right shape and still be wrong, so code checks it against records: does the item exist, does this customer own it, is the business rule satisfied?

**When to use this procedure.** Use it when one model reply makes your code do one of several *different* things, and each needs different data.

**Three new ideas:**

- **Tagged union of actions.** A *union* means "one of these shapes". Each shape is a *variant*. A *tag* is a field whose value names which variant this is.
- **Closed choices with descriptions.** A value picked from a fixed list, with text saying when each pick applies.
- **Field order: evidence before verdict.** The facts are written before the decision that depends on them.

> [!question] Entry Prediction  
> An assistant handles refunds. Its schema is one object: `action` is required, and `item_id`, `refund_amount_cents`, `message`, `deny_rule` and `escalate_note` are all optional. The *harness* (your code around the model) runs whatever fields it finds. Here is a trace:
>
> 
>
```text
step 3  model      {"action":"deny","item_id":"A7",
                    "refund_amount_cents":4200,
                    "message":"Sorry, the return window has closed."}
step 3  validator  accepted
step 4  payments   refund(order=1881, amount=4200)   200 OK   310 ms
step 4  email      send(message)                     200 OK   120 ms
```
>
> Where did the run first go wrong, and why did no error appear?

> [!check]- Answer & Why  
> The first divergence is at **step 3**: the reply says "deny" and also carries a refund amount. The refund at step 4 is a later symptom.
>
> No error appeared because the text parsed and matched the schema. The schema *permitted* the contradiction, so the validator had no rule to break. The customer got both the money and a refusal. This is a silent failure.

### Why a Big Optional Object Is Not Safer

It is tempting to think that one large object with many optional fields is *flexible*, and therefore safer. Count what it allows.

Each of the 5 optional fields can be present or absent, and there are 4 actions:

$$
4 \times 2^5 = 4 \times 32 = 128 \text{ combinations}
$$

The policy needs exactly one combination per action, so 4 are legal. The other **124 are illegal but writable**. Each one needs a check you must remember to write, or it slips through.

Replacing "optional" with "may be `null`" changes nothing: the same 124 mistakes remain.

| Design | What the schema allows | Who must reject mix-ups |
| --- | --- | --- |
| One object, optional fields | 128 presence patterns | Your hand-written rules |
| Tagged union | 4 shapes | The shape itself |

The flexibility goes to the model's *mistakes*. Your code gains nothing from it, because it can only carry out the 4 legal moves.

### Conceptual Why + Worked Example

#### The policy

> For a damage report: if the order was already refunded, deny. Otherwise, if delivery was more than 30 days ago, deny. Otherwise, if there is no photo, ask for one. Otherwise, refund the item if its price is $50 or less, and send it to a human if the price is higher. Send anything else, or anything unclear, to a human.

Code looks up the records and puts these facts in the message list:

```text
days_since_delivery: 12     photo_attached: false
refund_already_issued: false
items: A7 mug (1800 cents), B2 lamp (6400 cents)
customer: "Hi, my mug arrived cracked. Can I get my money back?"
```

#### Step 1: List the moves

Find every "then" in the policy, plus a way out: `issue_refund`, `request_photo`, `deny`, `escalate` (send to a human).

*Why:* each move is something different your code will do. A move missing from the list forces the model to pick a wrong one.

#### Step 2: Give each move only the data the model must supply

| Move | Model supplies | Code already knows |
| --- | --- | --- |
| `issue_refund` | which item | order, price, amount |
| `request_photo` | which item, message | customer address |
| `deny` | which rule, message | order |
| `escalate` | cause, note | order, history |

*Why:* there is no amount field, so the model cannot write a wrong amount. Code reads the price from the database.

#### Step 3: One closed variant per move

`anyOf` is the JSON Schema word for "the value must match one of these". Each variant has a tag with a single allowed value, requires all its fields, and is closed.

#### Step 4: Close the choices and describe them

Every value that comes from a known set becomes an `enum`. The item list is built fresh from this order's rows, so an item from another order is not in the list.

A `description` is guidance, **not enforcement**. A token mask ignores it. The model can follow it only if the text is actually in its input, so if you run your own mask, put the descriptions in the system message.

#### Step 5: Put evidence before the verdict

The model writes one token at a time, and each token's shares depend on everything before it. A fact written *before* the decision can influence it. A reason written *after* cannot change it, and can only justify it.

A tag comes first inside its variant, so shared evidence must sit **outside and above** the union.

#### The finished schema

Comments are for you; strip them before sending.

```jsonc
{
  "type": "object",                  // the outer value is an object, not a union
  "properties": {
    "evidence": {                    // written FIRST
      "type": "object",
      "properties": {
        "customer_quote":      {"type": "string"},   // code can find it in the message
        "days_since_delivery": {"type": "integer"},  // code can compare with records
        "photo_attached":      {"type": "boolean"}
      },
      "required": ["customer_quote", "days_since_delivery", "photo_attached"],
      "additionalProperties": false
    },
    "decision": {                    // written SECOND
      "anyOf": [
        {
          "type": "object",
          "description": "Damage report, within 30 days, photo, price 5000 cents or less, not yet refunded.",
          "properties": {
            "action":  {"type": "string", "enum": ["issue_refund"]},   // the tag
            "item_id": {"type": "string", "enum": ["A7", "B2"]}
          },
          "required": ["action", "item_id"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "description": "Damage report, within 30 days, not yet refunded, no photo.",
          "properties": {
            "action":  {"type": "string", "enum": ["request_photo"]},
            "item_id": {"type": "string", "enum": ["A7", "B2"]},
            "message": {"type": "string"}
          },
          "required": ["action", "item_id", "message"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "description": "Damage report that was already refunded or is older than 30 days.",
          "properties": {
            "action":  {"type": "string", "enum": ["deny"]},
            "rule":    {"type": "string", "enum": ["already_refunded", "outside_30_days"]},
            "message": {"type": "string"}
          },
          "required": ["action", "rule", "message"],
          "additionalProperties": false
        },
        {
          "type": "object",
          "description": "Price over 5000 cents, not a damage report, or unclear.",
          "properties": {
            "action": {"type": "string", "enum": ["escalate"]},
            "cause":  {"type": "string", "enum": ["over_limit", "not_damage", "unclear"]},
            "note":   {"type": "string"}
          },
          "required": ["action", "cause", "note"],
          "additionalProperties": false
        }
      ]
    }
  },
  "required": ["evidence", "decision"],
  "additionalProperties": false
}
```

A good reply to the mug case:

```json
{"evidence": {"customer_quote": "my mug arrived cracked",
              "days_since_delivery": 12, "photo_attached": false},
 "decision": {"action": "request_photo", "item_id": "A7",
              "message": "Please send a photo of the crack."}}
```

#### The shape at a glance

```mermaid
flowchart TD
    R["Model reply"] --> E["First: evidence"]
    E --> D{"Then: decision tag"}
    D --> A["issue_refund: item_id"]
    D --> B["request_photo: item_id, message"]
    D --> C["deny: rule, message"]
    D --> F["escalate: cause, note"]
    A --> V["Code checks against records"]
    B --> V
    C --> V
    F --> V
    V -->|pass| H["Run the one handler for this tag"]
    V -->|fail| X["Return the error, within the attempt cap"]
```

#### How the mask sees it (link to ch02.it05)

The union is a production rule with alternatives:

`decision → refund | photo | deny | escalate`

After the model writes `"action":"deny"`, the grammar state is inside the `deny` variant. The key `item_id` is no longer in the allowed set. The contradiction from the Entry Prediction cannot be produced.

The distinct tag values matter. `anyOf` alone means "at least one matches", but because no two variants accept the same tag, at most one can.

#### Checking the union in code

If you validate a reply yourself, read the tag first, then check only that variant. A *set*, written with `{}`, is a collection with no repeats; `a - b` keeps what is in `a` but not in `b`.

```python
FIELDS = {
    "issue_refund":  {"action", "item_id"},
    "request_photo": {"action", "item_id", "message"},
    "deny":          {"action", "rule", "message"},
    "escalate":      {"action", "cause", "note"},
}

def check_decision(d):          # d is already known to be an object
    tag = d.get("action")
    if not isinstance(tag, str) or tag not in FIELDS:
        return "decision.action: unknown value"
    missing = FIELDS[tag] - d.keys()
    extra = d.keys() - FIELDS[tag]
    if missing or extra:
        return f"decision ({tag}): missing {sorted(missing)}, extra {sorted(extra)}"
    return None
```

This checks field names only. Your recursive walk from earlier then checks types and enums inside the chosen variant. The error names one variant, which is far more useful to feed back than "matched none of four". Logging the tag in the trace also lets you count failures per move.

#### What code must still check

The union fixes *combinations*. It does not make values true.

| Check | Example rejection |
| --- | --- |
| Quote appears in the customer's message | Invented quote |
| Days and photo match the records | Model wrote 12, record says 42 |
| `issue_refund` obeys every rule | B2 costs 6400, over 5000 |
| `deny` rule is true | "outside 30 days" on day 12 |

Writing evidence first does **not** mean the model has verified itself. The evidence is still model-written text. The comparison with records is what grounds it.

### Faded Example

**Policy.** *A person asks for help getting into an account. If the account has a fraud lock, send it to security. Otherwise, if the sender's email matches the account, send a reset link. If it does not match, send it to security. If they have not said which account, ask them.*

Code supplies `email_matches` and `fraud_lock` once an account is identified.

> [!question] Fill the four blanks
>
> 
>
```text
root object, in this order:
  1. evidence: request_quote, email_matches, fraud_lock
               (the last two may be null if no account is named)
  2. decision: one of
       send_reset_link   fields: action, ____(a)____
       ask_which_account fields: action, message
       ____(b)____       fields: action, cause, note

cause choices: ____(c)____
code check before sending a link: ____(d)____
```

> [!check]- Answer & Why  
> **(a) Nothing else.** The link goes to the address already on file. If a message says "send it to my new address instead", the model has no field to put that address in. The redirect cannot be written.
>
> **(b) `send_to_security`.** It is a real move in the policy and also the way out.
>
> **(c)** For example `fraud_lock`, `email_mismatch`, `unclear`. These are closed values you can count in traces. `note` carries the free detail for the human.
>
> **(d)** From the database, not from the model's evidence: an account is identified, `fraud_lock` is false, and `email_matches` is true.
>
> Note what the schema does *not* prevent: choosing `send_reset_link` on a locked account. That is a well-formed wrong move, and check (d) stops it.

### Boundary Conditions & Failure Modes

**No way out.** Without `escalate` or a similar variant, an unclear case is forced into a guess (ch02.it06).

**Truncation and refusal.** A cut-off reply or a refusal may not match any variant. Check the stop reason before parsing.

**Two effects in one move.** If a refund must always come with a message, make that *one* variant and let code do both. A list of actions would reopen illegal pairs such as refund plus deny.

**State rules.** If records show a refund already happened, code can leave `issue_refund` out of this request's `anyOf`. Keep the code check as well.

**Too many variants.** Large schemas can exceed a provider's complexity limits, and near-identical descriptions make the model confuse moves. Merge variants only when they need the same fields *and* the same handling.

#### Provider differences (checked December 2026)

- OpenAI-style strict mode does not allow `anyOf` as the root of a schema and produces keys in schema order. The design above fits both. [docs.inference.net](https://docs.inference.net/features/structured-outputs)
- Anthropic's documentation says to use `anyOf` instead of `oneOf`. [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/schema-rules.md)
- Anthropic's ordering rules depend on model generation. Some of its pages say required properties are written before optional ones, while the page for Claude 5.5 and earlier says properties follow schema order either way. Making every field required keeps your order under either description. [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/schema-rules)[platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/earlier-models)
- For Claude 5.5 and earlier, capitalization of `enum` values is not guaranteed. A strict tag comparison could reject `Deny`, so decide how your code handles that. [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/earlier-models)
- A schema rebuilt for each order may add delay, since changing its structure invalidates the cached grammar. [Inference] A changing item list could count as such a change; measure it. [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/earlier-models)

[Inference] How much evidence-first ordering improves decisions depends on the model and task, especially if the model already reasons before replying. Compare both orders on your own test cases.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Design it unaided  
> **Policy.** *A disk alert arrives for one server. If usage is 90% or lower, close the alert with a note. If it is above 90% and old log files are the cause, delete logs older than 14 days. If it is above 90% for any other or an unclear reason, page the on-call engineer.*
>
> Code supplies the server name, the usage percentage and a listing of the largest folders. Write down the variants and their fields, the evidence fields, the field order, and the code checks.

> [!check]- Answer & Why  
> **Order:** `evidence`, then `decision`.
>
> **Evidence:** `usage_percent` and `largest_folder_line`, a line copied from the listing.
>
> **Variants:**
>
> - `close_alert`: `action`, `note`
> - `delete_old_logs`: `action` only
> - `page_engineer`: `action`, `cause` (closed, such as `not_logs` or `unclear`), `summary`
>
> **Why `delete_old_logs` has no fields:** code knows the server from the alert, and the policy fixes 14 days. A `server` or `path` field would let the model delete on the wrong machine or folder.
>
> **Code checks:** the percentage matches the record; the copied line exists in the listing; deletion requires usage above 90; closing requires 90 or lower. Code cannot fully prove that logs are the cause. It can check that the quoted line points to the log folder.

> [!question] Problem 2: Transfer by auditing a colleague's design  
> A hotel assistant uses this union, and your colleague says it is safe because it has tags:
>
> 
>
```text
cancel_booking:  action, booking_id (any string), refund_cents (optional), reasoning
keep_booking:    action, reasoning
other:           action, command (any string)
```
>
> Find the design faults and fix each.

> [!check]- Answer & Why
>
> 1. **`other.command` is an open door.** Any move can hide inside free text, so the union no longer limits anything. Replace it with `escalate` carrying a closed `cause` and a `note` that code never executes.
> 2. **`booking_id` is any string.** Use an `enum` built from this guest's bookings, and check ownership in code.
> 3. **`refund_cents` is model-written and optional.** Code should calculate the amount. If the policy has refunded and unrefunded cancellations, make two variants, such as `cancel_with_refund` and `cancel_without_refund`.
> 4. **`reasoning` comes after the tag.** The verdict is already fixed when the reason is written. Move evidence above the union.
>
> **The lesson:** tags help only when every variant is itself closed and narrow. One loose variant weakens the whole design.

### Retention Anchors

**Decision triggers**

- Field B only makes sense when `action` is X → B belongs inside variant X.
- Code already knows a value → the model does not write it.
- Values come from a known set → `enum`.
- A decision depends on facts → put the facts above the union.

**Invariants**

- One legal move = one variant.
- Every variant: distinct tag, all fields required, closed.
- There is always a way out.
- Code checks truth and business rules before any side effect.

**Error traps**

- "Optional fields are flexible": mostly flexible for mistakes.
- "It has a tag, so it is safe": check for loose strings.
- "The description says when to use it": descriptions guide but do not enforce.
- "The model stated its evidence": stated is not verified.
