## From Schema to Grammar: What the Mask Can and Cannot Enforce

### Advance Organizer

**Where you are:** Chapter 2 of 9, *Output Contracts: Validate, Repair, Constrain*. An **output contract** is the set of rules a model's reply must satisfy before your code acts on it.

**What you bring:**

- **ch00.it06, Validating by Hand, Then in Code:** you wrote a recursive walk that checks a value against a schema and reports the path to each error.
- **ch02.it04, Build a Grammar-Guided Generator:** at each step, the grammar state decides which tokens are allowed, the mask removes the rest, and the surviving shares are rescaled.

**The problem solved here:** model providers offer a **strict mode**, a request setting that applies a token mask built from your schema. It is easy to assume that every rule in the schema is then enforced. This unit teaches you to predict, rule by rule, what is guaranteed while the reply is generated and what your code must still check.

**Scope:** every guarantee below assumes the model finishes its reply normally. The next unit covers the other cases.

> [!question] Entry Prediction  
> Strict mode is on. Your schema says `office` is one of `"treasury"` or `"legal"`, `due_in_days` is an integer with `maximum: 30`, and `note` is a string with `maxLength: 80`.
>
> Which of these three rules could a successful reply break? Commit to an answer and a reason before opening.

> [!check]- Answer & Why  
> **It depends on the provider, and that is the point.** On Anthropic's API, `maximum` makes the request fail before any reply exists. `maxLength` is accepted but not enforced, so a successful reply can break it. The `office` rule is enforced by the mask (with a capitalization exception on some models, covered below).
>
> A schema keyword is only a **request**. It becomes a guarantee when the provider's software turns it into part of the mask.

---

### Concrete-to-Abstract Model

#### Grounded case: two failing traces

A harness asks a model to route a document, then writes the result to a database. The schema includes `"minimum": 1, "maximum": 30` on `due_in_days`. These traces are illustrative.

```text
TRACE A  (Anthropic strict mode, bounds left in the schema)
step 1  send request            -> HTTP 400: schema not supported
step 2  send the same request   -> HTTP 400
step 3  send the same request   -> HTTP 400      (no attempt cap)

TRACE B  (developer "fixes" it by deleting minimum and maximum)
step 1  send request            -> HTTP 200
        reply: {"office":"legal","due_in_days":90}
step 2  harness: json.loads succeeds, dispatch
step 3  database: row inserted, due 90 days out  (no error anywhere)
```

Trace A is a **blind retry** with a **missing stop condition**. It is noisy, so you will notice it.

Trace B is a **silent failure**. The symptom is a wrong row at step 3. The **first divergence** is earlier: the rule was deleted from the schema and never moved into code.

#### From schema to grammar

A **compiler** is a program that translates one notation into another. Here it translates a schema into a grammar, which is the set of production rules that drives the mask. Anthropic documents that its API compiles each schema into a grammar and caches it (stated on its page for Claude 5.5 and earlier models). [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/earlier-models)

Take this small schema:

```json
{
  "type": "object",
  "properties": {
    "office": {"type": "string", "enum": ["treasury", "legal"]},
    "urgent": {"type": "boolean"}
  },
  "required": ["office", "urgent"],
  "additionalProperties": false
}
```

Assume our compiler writes the fields in schema order with no extra spaces. The grammar is:

```text
S      -> '{"office":' OFFICE ',"urgent":' BOOL '}'
OFFICE -> '"treasury"' | '"legal"'
BOOL   -> 'true' | 'false'
```

Each schema rule left a visible mark. `required` put both fields into the sequence. `additionalProperties: false` means no production exists for a third field. `enum` became a list of alternatives.

#### No rule refers to itself: a state table is enough

No rule above mentions itself, so there is a fixed number of positions you can be in. List them all, and you have a **transition table**.

| State | Text allowed next | Next state |
| --- | --- | --- |
| q0 | `{"office":` | q1 |
| q1 | `"treasury"` or `"legal"` | q2 |
| q2 | `,"urgent":` | q3 |
| q3 | `true` or `false` | q4 |
| q4 | `}` | q5 (accept) |

```mermaid
flowchart LR
    q0((q0)) -->|"{ office:"| q1((q1))
    q1 -->|"treasury"| q2((q2))
    q1 -->|"legal"| q2
    q2 -->|", urgent:"| q3((q3))
    q3 -->|"true or false"| q4((q4))
    q4 -->|"}"| q5(((accept)))
```

At q1, a token that starts to spell `"finance"` has its share set to zero, however much the model favoured it. This table shows whole chunks for readability. Because a token can cover part of a chunk or several chunks, a working compiler tracks positions character by character or byte by byte.

An array of strings still needs no stack. "Item, comma, item, comma" is a **loop** back to an earlier state.

#### A rule refers to itself: you need a stack

Now let a folder contain folders:

```text
FOLDER -> '{"children":[' LIST ']}'
LIST   -> (nothing) | FOLDER MORE
MORE   -> (nothing) | ',' FOLDER MORE
```

`FOLDER` leads to `LIST`, which leads back to `FOLDER`. After one folder closes, what may follow depends on how many folders are still open. That number has no upper limit, and a table has a fixed number of states. So the generator **pushes** when a nested rule starts and **pops** when it ends.

The test is **self-reference**, not nesting. An object inside an object inside an object, with no rule pointing back, has a fixed depth and fits in a table.

#### Why providers support only some keywords

A **keyword** is a named rule in a schema, such as `maximum`. Many bounds *could* be written as grammar rules. The integers 1 to 30, for example, can be spelled out as digit alternatives. But each such feature must be built into the compiler, and some make the grammar much larger. To enforce `maxLength: 80`, a table has to remember how many characters have been written, from 0 to 80.

[Inference] Cost and engineering effort are why providers support a **subset** of JSON Schema. A keyword left out of the subset is not necessarily impossible to enforce. It is just not enforced by that provider.

#### Three fates of a rule

| Fate | What happens | How you find out | Your job |
| --- | --- | --- | --- |
| **Compiled** | The mask enforces it | Documented as supported | Keep it in the schema |
| **Rejected** | The request returns HTTP 400 | Loudly, at once | Remove it from the sent schema, check in code |
| **Not enforced** | The request succeeds and the rule is ignored by the mask | Silently, maybe never | Check in code |

Here is Anthropic's current documented behaviour:

- Numeric bounds such as `minimum` and `maximum`, and array bounds other than `minItems` of 0 or 1, return a 400 error. [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/schema-rules.md)
- `minLength` and `maxLength` are accepted but not enforced, so string length is yours to check. [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/schema-rules.md)
- `enum`, `required`, a listed set of `format` values (such as `date-time`), and a limited form of `pattern` are supported. A `pattern` is a compact text rule for which strings are allowed, also called a regular expression. [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/schema-rules.md)
- These limits are the same for JSON outputs and for strict tool calls. [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)

Subsets differ between providers:

| Rule | Anthropic | OpenAI (not fine-tuned) |
| --- | --- | --- |
| `minimum`, `maximum` | Rejected | Compiled |
| `maxItems` | Rejected | Compiled |
| `maxLength` | Accepted, not enforced | Not on the supported list, so check it |
| Self-referencing rules | Not supported | Compiled |

For the OpenAI column, a September 2026 reading of its docs found number and array bounds on the supported list, with `minLength` and `maxLength` absent. OpenAI's guide also shows recursive schemas. [Unverified] I did not confirm whether OpenAI rejects or ignores `maxLength`. Its fine-tuned models support fewer keywords. Provider subsets change, so recheck the current docs before you rely on any row. [github](https://github.com/YasinzHyper/schemafit/pull/12)[platform.openai.com](https://platform.openai.com/docs/guides/structured-outputs)

> [!important] The invariant  
> A rule is guaranteed during generation **only if** this provider, for this model, compiles that keyword into the mask. Every other rule must be checked by your code **before** anything acts on the reply.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: route a document safely

**Step 1. Write the full contract.** This is the source of truth, including rules the provider cannot enforce.

```python
import json
import anthropic

FULL = {
    "type": "object",
    "properties": {
        "office": {"type": "string", "enum": ["treasury", "legal", "records"]},
        "due_in_days": {"type": "integer", "minimum": 1, "maximum": 30,
                        "description": "Whole number from 1 to 30"},
        "note": {"type": "string", "maxLength": 80,
                 "description": "One line, at most 80 characters"},
        "copy_to": {"type": "array", "maxItems": 2,
                    "description": "At most 2 offices",
                    "items": {"type": "string",
                              "enum": ["treasury", "legal", "records"]}},
    },
    "required": ["office", "due_in_days", "note", "copy_to"],
    "additionalProperties": False,
}
```

**Step 2. Predict each rule's fate** (Anthropic).

| Rule | Fate | Reason |
| --- | --- | --- |
| Field names, types, required, closed object | Compiled | Basic structure of the grammar |
| `office` and `copy_to` values | Compiled | `enum` becomes alternatives |
| `due_in_days` from 1 to 30 | Rejected if sent | Numeric bounds unsupported |
| `maxItems: 2` | Rejected if sent | Array bound unsupported |
| `maxLength: 80` | Not enforced | Accepted and ignored |
| "One line" | Not enforced | Exists only in a `description` |

A `description` is text the model reads. It makes a good reply more likely, but it adds nothing to the mask.

**Step 3. Derive the schema you send.** Strip what will not be compiled. This is a recursive walk again.

```python
NOT_SENT = {"minimum", "maximum", "maxLength", "maxItems"}

def to_wire(schema):
    out = {k: v for k, v in schema.items() if k not in NOT_SENT}
    if "properties" in out:
        out["properties"] = {name: to_wire(sub)
                             for name, sub in out["properties"].items()}
    if "items" in out:
        out["items"] = to_wire(out["items"])
    return out
```

The descriptions stay, so the model still sees the stripped rules as guidance.

**Step 4. Write a check for every rule that is not compiled.**

```python
def leftover_errors(value):
    errors = []
    if not 1 <= value["due_in_days"] <= 30:
        errors.append("$.due_in_days: must be from 1 to 30")
    if len(value["note"]) > 80:
        errors.append("$.note: at most 80 characters")
    if "\n" in value["note"]:
        errors.append("$.note: must be one line")
    if len(value["copy_to"]) > 2:
        errors.append("$.copy_to: at most 2 items")
    return errors
```

**Step 5. Configure the call and keep the parse, then validate, then act boundary.** The schema goes in `output_config.format` with the type `json_schema`. [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)

```python
client = anthropic.Anthropic(timeout=30.0)
MAX_ATTEMPTS = 3

def request_routing(task):
    messages = [{"role": "user", "content": task}]
    for attempt in range(MAX_ATTEMPTS):
        response = client.messages.create(
            model="claude-sonnet-5-6",
            max_tokens=1024,
            messages=messages,
            output_config={"format": {"type": "json_schema",
                                      "schema": to_wire(FULL)}},
        )
        text = next(b.text for b in response.content if b.type == "text")
        value = json.loads(text)
        errors = leftover_errors(value)
        if not errors:
            return {"ok": True, "value": value}
        messages += [
            {"role": "assistant", "content": response.content},
            {"role": "user", "content": "Rejected: " + "; ".join(errors)},
        ]
    return {"ok": False, "errors": errors}
```

The causal chain: the mask fixes the structure, your checks cover the rest, the error text is fed back, the attempt cap stops the loop, and only an `ok` result may reach the database. A failed result goes to a fallback or a person.

```mermaid
flowchart TD
    F["Full schema: every rule"] -->|"strip unsupported keywords"| W["Sent schema"]
    W --> C["Provider compiles grammar"]
    C --> M["Mask limits each token"]
    M --> P["Parse the reply"]
    F -->|"rules not compiled"| V["Checks in your code"]
    P --> V
    V -->|"pass"| A["Act: write to database"]
    V -->|"fail, attempts left"| M
    V -->|"fail, cap reached"| H["Fallback or person"]
```

**Keep your full validator too.** `leftover_errors` is shown alone to make the leftover rules visible. In a real harness, also run your ch00.it06 walk against `FULL`. Anthropic notes that a reply might occasionally fail to match the schema, so the second check has a purpose. [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)

The provider's client library can automate part of this. In Python, `client.messages.parse()` rewrites a Pydantic model's schema, sends it, and validates the reply. Pydantic is a library for declaring data shapes as classes. Rules written only in a description still need your own check. [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)

#### Faded practice: a folder tree

You must generate this structure:

```json
{
  "type": "object",
  "properties": {"root": {"$ref": "#/$defs/folder"}},
  "required": ["root"],
  "additionalProperties": false,
  "$defs": {
    "folder": {
      "type": "object",
      "properties": {
        "name": {"type": "string", "maxLength": 40},
        "kind": {"type": "string", "enum": ["public", "internal"]},
        "children": {"type": "array", "maxItems": 10,
                     "items": {"$ref": "#/$defs/folder"}}
      },
      "required": ["name", "kind", "children"],
      "additionalProperties": false
    }
  }
}
```

`$defs` is a place to name reusable rules, and `$ref` means "use the rule found there".

**Done for you:** `kind` is an `enum`, so it compiles into two alternatives on both providers.

> [!question] Faded step
>
> 1. Table or stack? Name the line that decides it.
> 2. What happens if you send this to Anthropic?
> 3. What is the fate of `maxItems` and `maxLength` on each provider?

> [!check]- Answer & Why
>
> 1. **Stack.** The `items` line inside `folder` refers back to `folder`. The depth has no limit, so a fixed set of states cannot track it.
> 2. **The request fails with a 400**, because recursive schemas built with `$defs` are unsupported. The documented alternative is a flat array where each item names its parent. Your code must then check that those parent links form a proper tree.
> 3. `maxItems`: rejected by Anthropic, compiled by OpenAI. `maxLength`: accepted but not enforced by Anthropic, and not on OpenAI's supported list. Check it in code either way.  
>    [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/schema-rules.md)  
>    Note the difference between the two ideas: theory says this grammar **needs** a stack, while the provider's subset says whether you **can use** it there.

#### Misconception repair: "Strict mode enforces every JSON Schema keyword"

**Why it is tempting:** strict mode is excellent at structure, so missing fields and invented values largely disappear. It feels like the whole schema is being obeyed.

**Why it is false:** the mask enforces the compiled grammar, not your schema file. Where the two differ, a rule is either rejected (Trace A) or left unenforced. Deleting a rejected keyword to silence the error turns a loud failure into a silent one (Trace B).

**Replacement model:** for each keyword ask, "Is it compiled here?" If the answer is no or unknown, write the check.

**One more boundary, about model version.** On Claude 5.5 and earlier models, including Haiku 5.5, a returned `enum` value can differ from your schema in capitalization, with no error. There, compare these values ignoring case. A supported keyword can still have documented limits. [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/earlier-models)

---

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> A teammate says: "Strict mode is on and the request returned HTTP 200, so every rule in our schema was enforced." Explain why this does not follow.

> [!check]- Answer & Why  
> HTTP 200 shows that the request was **accepted**. It does not show that each keyword was compiled into the mask. Some keywords, such as `maxLength` on Anthropic, are accepted and not enforced. Rules written only in a `description` were never grammar rules at all. A client library may also have removed keywords before sending. To know what was guaranteed, compare each rule with the provider's supported list, and check the rest in code.

> [!question] Apply it to a new case  
> A tool sends a message to a resident, a **side effect** you cannot undo. You use `claude-haiku-5-5` with strict mode. The rules are:
>
> 1. `to`: string with `pattern: "^\\+[0-9]{10,14}$"`
> 2. `channel`: `enum` of `"sms"`, `"email"`
> 3. `send_at`: string with `format: "date-time"`
> 4. `body`: string with `maxLength: 160`
> 5. `body` description: "No web links"
> 6. `tags`: array with `minItems: 1` and `maxItems: 5`
>
> For each rule, state what you send and what you check. Then say where the send happens.

> [!check]- Answer & Why
>
| Rule | Send it? | Check in code? | Why |
| --- | --- | --- | --- |
| `pattern` | Yes | Full validator only | This pattern uses supported features |
| `enum` | Yes | Compare ignoring case, then use your own spelling | Haiku 5.5 can change capitalization |
| `date-time` | Yes | Full validator only | Supported format |
| `maxLength` | Harmless either way | **Yes** | Accepted, not enforced |
| "No web links" | Yes, as description | **Yes** | Guidance text, not grammar |
| `minItems: 1` | Yes | Full validator only | 0 and 1 are supported |
| `maxItems: 5` | **No** | **Yes** | Sending it returns a 400 |
>
> **The send happens only after every check passes.** A rejected reply is fed back with its error path, under an attempt cap, then escalated. Checking after the send would only record the damage.

---

### Retention Anchors

**Core primitives**

- **Compilation:** schema → grammar → mask.
- **State table:** enough when no rule refers to itself, including loops over arrays.
- **Stack:** needed for self-referencing rules of unlimited depth.
- **Strict-mode subset:** the keywords one provider actually supports.
- **Post-validation:** your code's check of every rule the mask did not guarantee.

**Causal edges**

- Keyword compiled → violating tokens are masked.
- Keyword rejected → HTTP 400 → an unchanged retry fails again.
- Keyword ignored or deleted → successful reply → possible silent bad write.
- Full schema kept separately from the sent schema → no rule gets lost.

**Boundary conditions**

- Support depends on the provider **and** the model, and it changes over time.
- A `description` guides the model and guarantees nothing.
- "Expressible as a grammar" is different from "supported by this provider".
- Guarantees here assume a normally finished reply.
