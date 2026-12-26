## What to Keep, Fingerprint, or Redact

### Advance Organizer

**Position.** Chapter 6, Observability. The previous unit wrapped every model and tool call in a span. This unit decides **what goes inside each span**.

**Prerequisites**

- **Journals and compensation (ch04.it06):** a durable journal records the intent before a write and the outcome after it, so a crashed or half-finished run can be resumed or undone.
- **Prompt injection and the confused deputy (ch05.it07):** fetched or user-supplied text can carry instructions that borrow the authority of whatever reads it.
- **Instrumented harness (ch06.it02):** each call leaves a span in an append-only log, linked to its parent and to the run's trace identifier.

**Problem.** A trace is a second copy of your data. If it holds too much, it leaks. If it holds the wrong things, you cannot work out what the run did.

> [!question] Entry Prediction  
> A refund agent calls a payment service, gets a timeout, and calls again. The harness logged every request and response word for word.
>
> 1. Is this the safest log to keep?
> 2. Will it tell you why the code allowed the refund, and whether the two calls were one intended refund or two?
>
> Commit to both answers before reading on.

> [!check]- Answer & Why  
> **No to both, at least not reliably.**
>
> 1. The request and response bodies carry whatever passed through them: access keys, email addresses, card numbers typed into a support message. Logging them creates one more place from which they can be stolen.
> 2. The reason for allowing the refund lives in **your code** (the date it read, the rule it applied). Neither body contains it. Whether two calls express one intent is shown by an idempotency key and a journal entry. If the harness did not record those, more body text does not supply them.

---

### Concrete-to-Abstract Model

#### Concrete: a verbatim trace

The workflow is code-defined: the model reads a support message, code looks up the order, code checks the refund policy, then code calls the payment service and updates the database. All values below are fake.

```json
{"span_id":"s2","name":"model_call","input":"I'm Ana Reyes, ana.reyes@example.com. Card 4111 1111 1111 1111 was charged twice for ORD-7731. I need it back, I have hospital bills."}
{"span_id":"s5","name":"issue_refund","headers":{"Authorization":"Bearer pay_FAKE_9d2c"},"body":{"email":"ana.reyes@example.com","amount_cents":125000},"outcome":"timeout"}
{"span_id":"s6","name":"issue_refund","headers":{"Authorization":"Bearer pay_FAKE_9d2c"},"body":{"email":"ana.reyes@example.com","amount_cents":125000},"outcome":"ok"}
```

| What went wrong | Consequence |
| --- | --- |
| Access key stored | Anyone who reads the log may be able to issue refunds |
| Name, email, card number stored | The log now needs the protection your most sensitive table needs |
| Health remark stored | Data the task never needed is now retained |
| No idempotency key, no journal ID | You cannot tell from the log whether `s6` repeated `s5` safely |
| No policy inputs or verdict | You cannot tell why the refund was allowed |

#### Three treatments

A **secret** is a value that grants access, such as a password or access key. **Personal data** is information about an identifiable person. **Redaction** means removing or disguising such values **before** the line is written.

| Treatment | What the log holds | What you can still do | Typical use |
| --- | --- | --- | --- |
| **Keep** | The value itself | Read it, re-run decisions on it | Order ID, amount, outcome |
| **Fingerprint** | A keyed hash of the value | Check "same value or different?" | Email, phone number |
| **Drop** | The marker `[dropped]` | Know the field existed | Access keys, free text |

**Free text** is any field a person or model can write anything into. Treat it as potentially containing all of the above.

#### Why the fingerprint needs a key

A plain hash hides a value only if the value is hard to guess. A mobile number with 9 unknown digits has $10^9$ candidates. At an assumed 10 million hashes per second, trying them all takes

$$
\frac{10^9}{10^7} = 100 \text{ seconds}
$$

A **keyed hash** (HMAC) mixes in a secret string held by the harness. Without that string, an attacker who has only the log cannot test guesses. The result is still linkable: two lines with the same fingerprint refer to the same value, and many privacy laws still treat such data as personal. The trace therefore still needs access limits and a deletion date.

#### Representational: the field decision

```mermaid
flowchart TD
    F["Next field"] --> S{"Grants access?"}
    S -- yes --> D1["Drop value, keep credential name"]
    S -- no --> P{"Personal data or free text?"}
    P -- no --> N{"Needed to reconstruct the run?"}
    N -- yes --> K["Keep"]
    N -- no --> D2["Drop"]
    P -- yes --> Q{"Why would you need it later?"}
    Q -- "code decided on it" --> V["Drop value, keep the check's verdict"]
    Q -- "to match records" --> H["Keyed fingerprint"]
    Q -- "no reason" --> D3["Drop"]
```

A field nobody has classified is **dropped**. This is an **allowlist** (a list of what is permitted), the logging version of deny-by-default. A blocklist that hunts for bad patterns misses the ones you did not think of.

#### Capturing enough to replay

**Replay** means running the harness code again over a recorded run, with every model reply and tool result read from the trace. No model or real tool is called, so no side effect happens. Asking the model again is a new experiment, because sampling can give a different reply.

To follow the same path, replay needs:

| Capture | Why |
| --- | --- |
| Code, prompt, schema, and model versions | Tells you which system produced the run |
| Each accepted model reply, or its structured error | This is what drove the next step |
| Each tool result field that code reads | Branches depend on it |
| Clock and random values that code used | "Within 30 days" changes answer next month |
| Gate verdicts and their inputs | Shows why an action was allowed |
| Span order, parent links, outcomes including **unknown** | Rebuilds the sequence |

#### Linking spans to idempotency keys and journal entries

An idempotency key (ch04.it04) stays the same across retries of one intent. A span identifier is new on every attempt. A write span records both, plus the journal entry ID, and the journal entry records the span that opened it.

```mermaid
flowchart LR
    A["Span s5: unknown"] -- "journal_id J-884" --> J["Journal J-884: intent, outcome"]
    B["Span s7: success"] -- "journal_id J-884" --> J
    J -- "same idempotency key" --> P["Payment service record"]
    A -. "same key" .-> P
    B -. "same key" .-> P
```

Each source answers a different question. The **trace** says what the harness did and saw. The **journal** says what was intended and concluded, and its intent survives a crash that happens before a span is written. The **external service** says what happened on its side.

Build keys from internal IDs, such as `refund:ORD-7731:T-5520` (order and support ticket). A key containing an email address would copy that address into the trace, the journal, and the other company's logs.

#### Abstract: the invariant

Let $x$ be the original record, $r(x)$ the redacted record, and $d$ any decision the harness makes. A trace is replay-safe when

$$
d(r(x)) = d(x)
$$

where, for a dropped value, $d$ reads the recorded verdict. The trace is acceptable only if it also contains no secret and no unneeded personal data. **Both conditions must hold.**

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the refund workflow

**Step 1. Classify every field.**

| Field | Treatment | Reason |
| --- | --- | --- |
| `api_key` in request headers | Drop, record `credential_name` | Secret |
| Customer message, model's `evidence` quote | Drop | Free text; the model can copy personal data into its own output |
| `customer_email` | Fingerprint | Needed only to check it is the same recipient |
| `order_id` | Keep | Reconstruction fails without it |
| `amount_cents`, `paid_on`, `today` | Keep | The policy gate decides on them |
| Raw error body | Drop, keep `error_class` | Services often echo the request inside errors |

`order_id` still leads to a person for anyone with database access. It is kept deliberately, which is one more reason to limit who reads traces.

**Step 2. Encode the policy.** Anything unlisted is dropped, including fields added next month.

```python
import hashlib, hmac, json

KEEP, FINGERPRINT, DROP = "keep", "fingerprint", "drop"

def fingerprint(value, fp_key):
    # sort_keys makes field order irrelevant
    text = json.dumps(value, sort_keys=True, separators=(",", ":"))
    digest = hmac.new(fp_key, text.encode("utf-8"), hashlib.sha256).hexdigest()
    return "fp:" + digest[:16]

def redact(value, rule, fp_key):
    if isinstance(rule, dict):             # rule describes an object: walk into it
        if not isinstance(value, dict):
            return "[dropped]"
        safe = {}
        for name, inner in value.items():
            safe[name] = redact(inner, rule.get(name, DROP), fp_key)
        return safe
    if rule == KEEP and not isinstance(value, (dict, list)):
        return value                       # only single values can be kept
    if rule == FINGERPRINT:
        return fingerprint(value, fp_key)
    return "[dropped]"
```

**Step 3. Apply it at the single write point.**

```python
SPAN_RULES = {name: KEEP for name in (
    "trace_id", "span_id", "parent_id", "name", "start", "end", "model",
    "tokens", "outcome", "error_class", "idempotency_key", "journal_id",
    "credential_name", "args_fp")}   # builds {"trace_id": KEEP, ...}

TOOL_RULES = {
    "issue_refund": {
        "args": {"order_id": KEEP, "amount_cents": KEEP,
                 "customer_email": FINGERPRINT},
        "result": {"provider_ref": KEEP, "state": KEEP},
    },
}

def write_span(log_path, span, fp_key):
    rules = dict(SPAN_RULES)                        # copy the common rules
    rules.update(TOOL_RULES.get(span["name"], {}))  # add this tool's rules
    line = dict(span)
    if "args" in span:                              # fingerprint BEFORE redacting
        line["args_fp"] = fingerprint([span["name"], span["args"]], fp_key)
    safe = redact(line, rules, fp_key)
    with open(log_path, "a", encoding="utf-8") as log:
        log.write(json.dumps(safe) + "\n")
```

Why each choice matters:

- **One write point:** no call site can forget to redact.
- **Redact a copy:** the live tool call still receives the real email.
- **Fingerprint before redacting:** otherwise different dropped values all look like `[dropped]`, and repeated-action detection reports false repeats.
- **Keyed action fingerprint:** a plain hash over arguments containing personal data could be guessed.

`TOOL_RULES` is shown for one tool. Each other span type needs its own entry, or its `args` and `result` are dropped. Model-written values such as `order_id` qualify for Keep only **after** validation accepts them. For a rejected reply, drop the text and keep the structured error.

**Step 4. Read the result.** `trace_id` and times are omitted here for width.

```json
{"span_id":"s2","name":"model_call","reply":{"action":"refund","order_id":"ORD-7731","evidence":"[dropped]"},"outcome":"accepted"}
{"span_id":"s3","name":"read_order","result":{"order_id":"ORD-7731","paid_cents":125000,"paid_on":"2026-12-02"}}
{"span_id":"s4","name":"refund_gate","inputs":{"today":"2026-12-26","paid_on":"2026-12-02","limit_days":30},"verdict":"allow"}
{"span_id":"s5","name":"issue_refund","idempotency_key":"refund:ORD-7731:T-5520","journal_id":"J-884","outcome":"unknown","error_class":"transient"}
{"span_id":"s6","name":"find_refund","idempotency_key":"refund:ORD-7731:T-5520","result":{"state":"not_found"}}
{"span_id":"s7","name":"issue_refund","idempotency_key":"refund:ORD-7731:T-5520","journal_id":"J-884","outcome":"success","result":{"provider_ref":"rf_001"}}
```

The story is now readable: the gate allowed a refund 24 days after payment, the first call ended **unknown**, the harness read before writing again, and it retried under the same key.

**Step 5. Test both conditions.**

- **Leak test:** run with planted fake values (a fake key, email, card number), then search the log file for each. A hit fails the test. A miss does not prove safety, since a value may appear reformatted.
- **Replay test:** replay from the log and compare the sequence of states with the original. The first divergence marks a decision whose input you failed to capture.

#### Faded step

> [!question] Complete the policy for `send_receipt`  
> Arguments: `order_id`, `to_email`, `body` (text containing the customer's name), `smtp_password`. Result: `message_id`, `accepted`, `raw_response`. Code refuses to send unless `body` contains the order ID.
>
> Fill in:
>
> 
>
```python
"send_receipt": {
    "args": {"order_id": ____, "to_email": ____,
             "body": ____, "smtp_password": ____},
    "result": {"message_id": ____, "accepted": ____, "raw_response": ____},
    ____: ____,   # what preserves the body check for replay?
}
```
>
> Also propose an idempotency key.

> [!check]- Answer & Why
>
> 
>
```python
"send_receipt": {
    "args": {"order_id": KEEP, "to_email": FINGERPRINT,
             "body": DROP, "smtp_password": DROP},
    "result": {"message_id": KEEP, "accepted": KEEP, "raw_response": DROP},
    "checks": {"body_has_order_id": KEEP},
}
```
>
> - `body` contains a name and is free text, so it is dropped. Code decided on it, so the harness records `"checks": {"body_has_order_id": true}` and replay reads that verdict.
> - The verdict must appear in the rules. An unlisted field is dropped, and replay would lose it.
> - `smtp_password` should be attached by the sending code and never be a tool argument. The rule is a second line of defense. A real secret in `args` would also feed `args_fp`, so remove it at the source.
> - A suitable key is `receipt:ORD-7731:T-5520`. It names the intent, contains no address, and stays fixed across retries. It protects against duplicates only if the sending service or your own key record enforces it.

#### Misconception repair: "Logging everything verbatim is the safest choice"

The idea is attractive because you cannot know in advance which detail a future investigation will need. It fails in three ways:

1. **It adds risk.** Every secret and personal value gains another copy, often readable by more people than the database is.
2. **It can still be incomplete.** Bodies do not contain your clock reading, gate verdict, idempotency key, or journal ID.
3. **It preserves hostile text.** Injected instructions sit in the log, ready to influence a person or a model that later reads traces with authority to act.

The opposite rule, "drop anything sensitive and move on," fails too: replay diverges wherever code decided on a dropped value. The workable rule is to **decide per field, record verdicts for what you drop, and test reconstruction**.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Code accepts a phone number only if it starts with `+`. The trace stores the number as a fingerprint such as `fp:3b9a...`. Replay reruns the check on the stored value. What happens, why, and what is the repair?

> [!check]- Answer & Why  
> Replay **rejects** a number the live run accepted, because the fingerprint starts with `fp:`. This breaks $d(r(x)) = d(x)$: redaction changed the input to a decision. Record the verdict (`phone_format_ok: true`) and have replay read it.
>
> The cost: this trace can no longer test a changed version of that check. Test the check separately with made-up numbers.

> [!question] 2. Apply it to a new workflow  
> A clinic agent reschedules appointments. Its data: `patient_id`, `phone`, the patient's message (mentions a medical condition), `old_slot`, `new_slot`, a text-message service token, and that service's error body. Code allows a move only if `new_slot` is at least 24 hours ahead. It updates the database, then sends a text message, and that send times out.
>
> Produce: (a) a treatment for each item, (b) what else replay needs, (c) the links on the send span, (d) the next action.

> [!check]- Answer & Why  
> **(a)**
>
| Item | Treatment | Why |
| --- | --- | --- |
| `patient_id` | Keep, with restricted access | Needed to find the records; still personal data |
| `phone` | Keyed fingerprint | Matching only; numbers are easy to guess |
| Patient message | Drop | Free text with health data |
| `old_slot`, `new_slot` | Keep | The gate and any compensation depend on them. In a clinic these are sensitive too, so protect the trace accordingly |
| Token | Drop, keep credential name | Secret |
| Error body | Drop, keep error class and status code | May echo the number or message |
>
> **(b)** The current time the gate read, its verdict, the accepted model reply with free text removed, versions, the database update result, and the verdict of any check on a dropped value.
>
> **(c)** An idempotency key built from intent, such as `sms:appt-204:slot-881`, plus the journal ID, with outcome `unknown`. The database update has its own key and journal entry.
>
> **(d)** Do not resend blindly. Ask the message service whether that send exists. If it cannot say and does not honor keys, record `needs-human` and escalate. Do not automatically undo the database move: the message may have arrived, and undoing would make it false.

---

### Retention Anchors

**Core primitives**

- **Keep:** the value is safe enough and needed for reconstruction.
- **Keyed fingerprint:** sameness without readability.
- **Drop plus verdict:** remove the value, keep what code concluded from it.
- **Allowlist:** unclassified fields are dropped.
- **Replay:** recorded replies and results, no live calls.
- **Write links:** idempotency key (the intent), journal ID (the durable record), span ID (the attempt).

**Causal edges**

- Verbatim logging → more copies of secrets and personal data → larger damage if the log is read.
- Unrecorded clock value or verdict → replay takes another branch.
- Redaction before fingerprinting → different actions look identical.
- Missing key on write spans → a retry cannot be told apart from a second intent.

**Boundary conditions**

- A fingerprint is linkable, so it is not anonymous. Record a key version: fingerprints stop matching when the key changes.
- Code replay tests your harness, not whether the model would reply the same way again.
- If debugging truly requires raw text, keep it in a separate, tightly restricted store with an expiry date, and put only a reference in the span.
- Tool servers write their own logs. They need the same policy, because trace context links to them but does not redact them.
