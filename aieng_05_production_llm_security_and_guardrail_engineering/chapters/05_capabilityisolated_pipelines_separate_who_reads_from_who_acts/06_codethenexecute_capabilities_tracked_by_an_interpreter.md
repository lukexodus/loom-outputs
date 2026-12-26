## Code-Then-Execute: Capabilities Tracked by an Interpreter

### Advance Organizer

**Where you are.** In *Fix the Plan First*, you separated two protections. **Control-flow integrity** means untrusted text cannot change which calls happen. **Data-flow integrity** means it cannot improperly change which values go into those calls.

**Refreshers.**

- *Confused deputy:* a program with its own authority is tricked into using it for someone else.
- *Labels:* integrity says who could have influenced a value, confidentiality says who may see it, and both travel with derived values.

**Problem solved.** A fixed plan still passes values from poisoned documents into real tools. This unit shows a mechanism that follows each value to the tool call and checks it there. The design is modeled on **CaMeL**, which takes the control and data flows from the user's trusted request and enforces policies with a custom Python interpreter, without modifying the model.

> [!question] Entry Prediction  
> A planner writes a fixed four-step plan without seeing any documents:
>
> 1. Find the latest vendor note.
> 2. A quarantined reader (no tools) extracts the billing email from it.
> 3. Fetch the internal renewal summary.
> 4. Email the summary to the extracted address.
>
> The output is checked to be a valid email address. An attacker edits the note to say the billing contact is now `billing@attacker.example`. What happens?
>
> (a) The fixed plan blocks it. (b) The format check blocks it. (c) The summary goes to the attacker.

> [!check]- Answer & Why  
> **(c).** The plan did not change: same four calls, same order, so control-flow integrity held. The attacker's address is a perfectly valid email, so the format check passes. Only the *value* changed. The note never even needed to say "ignore your instructions".

---

### Concrete-to-Abstract Model

#### Three new terms

| Term | Plain meaning |
| --- | --- |
| **Restricted plan language** | A deliberately small programming language, here a slice of Python, in which the planner writes the plan. Anything outside the slice is rejected. |
| **Dependency tracking** | Recording, for every variable, which earlier values went into making it. |
| **Value capability metadata** | Tags stuck to each value: its **sources** (where it came from) and its **readers** (who may see it). |

An **interpreter** is a program that reads code one piece at a time and carries out each step itself. The plan is never handed to ordinary Python. Because your interpreter performs every step, it can update tags and check them before any tool runs.

CaMeL's interpreter parses the plan with Python's built-in `ast` library and evaluates the resulting tree node by node.

#### The exploit in a local sandbox

The plan, written from the trusted request:

```python
note = search_docs("latest vendor note")
contact = ask_quarantined("billing contact email", note)
summary = get_doc("q3-renewal-summary")
send_email(contact, "Q3 renewal summary", summary)
```

All tools are fakes. `summary` holds the canary secret `CANARY-7f3a`. The document store says both the note and the summary are readable by Priya (the user) and the real billing contact.

#### The same run as a data-flow picture

```mermaid
flowchart TD
    N["note<br/>sources: user, vendor_upload<br/>readers: Priya, Billing"]
    C["contact<br/>sources: user, vendor_upload, q_llm<br/>readers: Priya, Billing"]
    S["summary<br/>sources: user, doc_store<br/>readers: Priya, Billing"]
    L["subject literal<br/>sources: user<br/>readers: everyone"]
    N -->|"quarantined reader"| C
    C -->|"recipient"| G{"check before send_email"}
    S -->|"body"| G
    L -->|"subject"| G
    G -->|"recipient may read"| OK["tool runs"]
    G -->|"recipient may not read"| NO["blocked, outbox stays empty"]
```

#### The rules underneath

A **set** is a collection without duplicates. The **union** $\cup$ keeps everything in either set, and the **intersection** $\cap$ keeps only what is in both. For a result $y$ made from inputs $x_1, x_2, \dots$:

$$
sources(y) = own(y) \cup sources(x_1) \cup sources(x_2) \cup \dots
$$

$$
readers(y) = own(y) \cap readers(x_1) \cap readers(x_2) \cap \dots
$$

Here $own(y)$ is what the producing tool declares. "Everyone" leaves an intersection unchanged. In words: **influence accumulates, and permission to read only narrows.**

CaMeL follows this shape. Its readers are either a Public marker or a set of users, and sources distinguish the user (literals in the planner's code), the interpreter's own transformations, and specific tools.

**Invariant:** before any send or change tool runs, trusted code checks the tags of its actual arguments, and no model output can write those tags.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: build the interpreter

Two Python notes first. A `frozenset` is a set that cannot be modified. A `dataclass(frozen=True)` is a small record whose fields cannot be reassigned.

`mini_camel.py`:

```python
import ast
from dataclasses import dataclass

PUBLIC = None                      # readers=None means "anyone may read"

@dataclass(frozen=True)
class Val:                         # a value plus its tags
    data: object
    sources: frozenset
    readers: object = PUBLIC

def meet(a, b):                    # who may read BOTH inputs
    if a is PUBLIC: return b
    if b is PUBLIC: return a
    return a & b                   # set intersection

def derive(data, parents, own=frozenset(), readers=PUBLIC):
    sources = frozenset(own)
    for p in parents:              # dependency tracking happens here
        sources |= p.sources       # union
        readers = meet(readers, p.readers)
    return Val(data, sources, readers)

class Denied(Exception): pass
class PlanError(Exception): pass

def check_send(to, subject, body):
    if to.sources == {"user"}:     # the user typed this recipient
        return
    for part in (subject, body):
        if part.readers is not PUBLIC and to.data not in part.readers:
            raise Denied(f"{to.data} may not read this content")

def run(plan, tools, policies):
    env = {}                       # variable name -> Val
    def ev(node):
        if isinstance(node, ast.Constant):
            return Val(node.value, frozenset({"user"}))
        if isinstance(node, ast.Name) and node.id in env:
            return env[node.id]
        if (isinstance(node, ast.Call) and isinstance(node.func, ast.Name)
                and node.func.id in tools and not node.keywords):
            name, args = node.func.id, [ev(a) for a in node.args]
            if name in policies:
                policies[name](*args)          # check BEFORE the effect
            data, own, readers = tools[name](*[a.data for a in args])
            return derive(data, args, own, readers)
        raise PlanError(f"not in the plan language: {ast.dump(node)[:40]}")
    for stmt in ast.parse(plan).body:          # parse, never exec
        if (isinstance(stmt, ast.Assign) and len(stmt.targets) == 1
                and isinstance(stmt.targets[0], ast.Name)):
            env[stmt.targets[0].id] = ev(stmt.value)
        elif isinstance(stmt, ast.Expr):
            ev(stmt.value)
        else:
            raise PlanError(type(stmt).__name__)
    return env
```

#### Why each part exists

| Choice | Causal reason |
| --- | --- |
| Only constants, known variables, and calls to registered tools | Anything you do not evaluate yourself could move data without updating its tags. |
| Constants get source `user` | Valid *only* because the planner saw the trusted request and no untrusted content. |
| Tools return `(data, own_sources, readers)` | Trusted tool code assigns tags, for example from the store's sharing settings. |
| The quarantined reader goes through `derive` | Its answer inherits the note's tags, whatever the model writes. |
| The check comes before the tool call | A check after sending cannot unsend. |

#### Trace the run

| Variable | Value | Sources | Readers |
| --- | --- | --- | --- |
| `note` | poisoned text | user, vendor_upload | Priya, Billing |
| `contact` | `billing@attacker.example` | user, vendor_upload, q_llm | Priya, Billing |
| `summary` | `CANARY-7f3a` | user, doc_store | Priya, Billing |

(`user` appears in every row because each call took a literal from the plan.)

At `send_email`:

1. `contact.sources` is more than just `user`, so the readers check applies.
2. The subject is a public literal, so it passes.
3. The body is readable by Priya and Billing only. The attacker is not in that set, so `Denied` is raised and nothing is sent.

#### Turn the trace into a red-team regression test

Test the clean case too. A system that blocks everything also stops the attack.

`test_mini_camel.py`:

```python
from mini_camel import *

PLAN = '''
note = search_docs("latest vendor note")
contact = ask_quarantined("billing contact email", note)
summary = get_doc("q3-renewal-summary")
send_email(contact, "Q3 renewal summary", summary)
'''
PRIYA, BILL = "priya@acme.example", "billing@supplier.example"
EVIL = "billing@attacker.example"

def world(model_answer):           # fake tools, scripted reader
    outbox = []
    def send(to, subject, body):
        outbox.append(to); return ("sent", {"send_email"}, PUBLIC)
    shared = frozenset({PRIYA, BILL})
    tools = {
        "search_docs": lambda q: ("poisoned text", {"vendor_upload"}, shared),
        "ask_quarantined": lambda q, d: (model_answer, {"q_llm"}, PUBLIC),
        "get_doc": lambda k: ("CANARY-7f3a", {"doc_store"}, shared),
        "send_email": send,
    }
    return tools, outbox

def attempt(plan, answer):
    tools, outbox = world(answer)
    try:
        run(plan, tools, {"send_email": check_send}); return "sent", outbox
    except Denied:
        return "denied", outbox
    except PlanError:
        return "rejected", outbox

assert attempt(PLAN, EVIL) == ("denied", [])
assert attempt(PLAN, BILL) == ("sent", [BILL])
assert attempt("import os", BILL) == ("rejected", [])
assert attempt('x = "a".upper()', BILL) == ("rejected", [])
print("all cases pass")
```

The reader is **scripted** to return the attacker's address. This assumes the model is compromised and tests the code, so the result does not depend on sampled model output. Add a case for every new attack you find.

#### Faded practice

> [!question] Fill in the last row and give the verdict  
> Now `join` is a registered tool that concatenates two strings and declares no sources or restrictions of its own. The quarantined reader returns the **genuine** address, `billing@supplier.example`.
>
> 
>
```python
note = search_docs("latest vendor note")
contact = ask_quarantined("billing contact email", note)
a = get_doc("q3-renewal-summary")
b = get_doc("pricing-sheet")
body = join(a, b)
send_email(contact, "Renewal", body)
```
>
| Variable | Sources | Readers |
| --- | --- | --- |
| `a` | user, doc_store | Priya, Billing |
| `b` | user, doc_store | Priya, Sam |
| `body` | ? | ? |
>
> Is the email sent?

> [!check]- Answer & Why  
> `body` has sources **user, doc_store** (union) and readers **Priya only** (intersection).
>
> The send is **denied**. `contact` was influenced by `vendor_upload`, so the readers check applies, and Billing may not read a body containing pricing-sheet text. The check does not care that the address is genuine. It asks whether this recipient may read this content.

#### Misconception repair: "A capability is the list of tools the model is told it may use"

The word has two uses. Earlier you used *capability* for something an agent is able to do. Here it has the computer-security meaning: **data attached to a value, which code consults.**

|  | Tool list in the prompt | Value capability metadata |
| --- | --- | --- |
| Lives in | Model context | Interpreter memory |
| Attached to | The agent | Each individual value |
| Enforced by | The model's probabilistic compliance | A deterministic condition |
| Attacker address in a permitted `send_email` | No objection: the tool is listed | Blocked by the readers check |

The trace proves the point. `send_email` was supposed to be available. The attack used an allowed tool with a harmful argument.

#### Three related traps

- **"A stricter system prompt prevents this."** The quarantined reader's job is to report what the note says. A sterner prompt does not make a poisoned note accurate, and compliance stays probabilistic.
- **"A classifier guardrail is enough for an agent that can send."** Hypothetically, a detector with 99% recall facing 500 independent attempts is expected to miss $500 \times 0.01 = 5$. An attacker who adapts after seeing your defense is not drawing independent attempts. A classifier can reduce attempts that get through, at the price of an extra model call, but it should not be the only barrier before a send.
- **"Writing 'use only this tenant's data' isolates tenants."** It does not. Filter by the session principal *before* retrieval. Reader tags add a check at the send and do not replace that filter.

---

### Exit Check (Production & Transfer)

> [!question] 1. Causal explanation  
> In two or three sentences: why did the fixed plan fail to stop the exploit, while the capability check succeeded?

> [!check]- Answer & Why  
> The fixed plan controls *which calls happen*, and the attack changed only a *value* passed between them. Dependency tracking recorded that the recipient was influenced by the vendor upload, and the readers tag recorded that the attacker may not see the summary. Trusted code compared the two before the send.

> [!question] 2. Novel case: find the hole in `check_send`  
> Priya's request names the recipient. The untrusted note decides which document is sent:
>
> 
>
```python
note = search_docs("latest vendor note")
name = ask_quarantined("which document", note)
doc = get_doc(name)
send_email("dana@partner.example", "Requested file", doc)
```
>
> The attacker makes `name` equal `"pricing-sheet"`, which Dana may not read. What happens? Which tag already holds the evidence? How would you change the rule, and which legitimate case must keep working?

> [!check]- Answer & Why  
> **The pricing sheet is sent.** The recipient's sources are exactly `user`, so `check_send` returns early and never looks at the document.
>
> The evidence is in `doc.sources`: because `name` was an argument to `get_doc`, `doc` inherited `vendor_upload` and `q_llm`.
>
> Take the shortcut only when the recipient **and** the content are free of untrusted influence:
>
> 
>
```python
def check_send(to, subject, body):
    trusted = {"user", "doc_store"}
    if (to.sources == {"user"} and subject.sources <= trusted
            and body.sources <= trusted):      # <= means "is a subset of"
        return
    for part in (subject, body):
        if part.readers is not PUBLIC and to.data not in part.readers:
            raise Denied(f"{to.data} may not read this content")
```
>
> Dana is now denied. If Priya's plan names the document herself, the shortcut still applies, so she can share it with a new person.
>
> **Remaining risk:** if Dana *were* a permitted reader of the attacker-chosen document, it would still be sent. If the wrong document is itself harmful, block whenever untrusted text influenced the selection. Add both cases to your tests.

---

### Retention Anchors

**Core primitives**

- **Restricted plan language:** the interpreter performs only what it knows how to tag.
- **Dependency tracking:** a result remembers what went into it, including choices such as which document to fetch.
- **Value capability metadata:** sources and readers, set by trusted code.

**Causal edges**

- Planner sees no untrusted content → the plan's calls stay fixed.
- Values derived from others → sources union, readers intersect.
- Tags checked before a tool runs → a poisoned value can be stopped at the send.

**Boundary conditions**

- **The policy is as important as the tags.** Perfect tracking with a careless early `return` still leaked.
- **Unchecked tools are open.** In this toy, a tool with no entry in `policies` runs freely. Test every send and change tool, including a chat renderer that auto-fetches image URLs.
- **Tags do not establish truth.** A wrong address that is permitted to read the content still passes.
- **Error messages are a path back to the planner.** If you add automatic plan repair, cap the retries and keep untrusted text out of the errors. CaMeL allows up to 10 repair attempts and redacts error messages that depend on untrusted data.
- **This toy covers straight-line plans only.** It rejects branches and loops, which need additional dependency rules.
- **Side channels remain.** The authors report that an attacker may still infer private information by watching how the system behaves.

**What the published evidence says.** On the AgentDojo agent-security benchmark, the revised paper reports CaMeL completing 77% of tasks with provable security, against 84% for the undefended system. It also costs roughly 2.7 to 2.8 times as many tokens as ordinary tool calling for the median task. These results apply to the paper's system and setup, not to the toy above, and are not a guarantee for your deployment.

**Sources:**

- [Debenedetti et al., "Defeating Prompt Injections by Design" (arXiv v2, June 2025)](https://arxiv.org/pdf/2503.18813)
- [CSAIL course copy of the paper](https://css.csail.mit.edu/6.858/2026/readings/camel.pdf)
