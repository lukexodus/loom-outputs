## From Print Statements to Spans

### Advance Organizer

You can now build a bounded agent loop with tools, permission checks and safe retries. This chapter asks what you do when a run goes wrong anyway: **can you work out what happened inside it from what it recorded?**

| You already have | The gap | This unit adds |
| --- | --- | --- |
| Reading a trace to find where a run *first* went wrong | A flat list hides which step happened inside which | A way to arrange one run as a **tree** |

Two quick refreshers:

- **Reading a trace (ch01.it02):** you search the record of a run for the *first divergence*, the first step that differs from what should have happened, and separate it from later symptoms.
- **Finite-state orchestration (ch03.it03):** your code holds the current state and moves between states using a transition table.

A **print statement** is a line of code that writes a message to the screen. It is often the first debugging tool people use, so we start there and watch it fail.

> [!question] Entry Prediction  
> A support harness handled "Refund order A-17, I was charged twice." A second customer's run (order B-02) was active at the same time. This is an excerpt of the screen output:
>
> 
>
```text
got request
calling model
got request
calling model
calling payments
calling payments
error: timeout
calling payments
calling model
Your refund of $40 has been issued.
```
>
> The database shows **two** refunds of $40 for A-17.
>
> Commit to an answer: how many times did A-17's run contact the payment service, and which request timed out?

> [!check]- Answer & Why  
> **You cannot tell from this text.** No line says which run wrote it, so any of the three "calling payments" lines could belong to B-02. No line says which step it happened inside. "error: timeout" sits after two requests and names neither.
>
> The information was lost when it was printed. Reading more carefully cannot bring it back.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: give every step a record of its own

Instead of one message per moment, keep one record per **step**, from the moment it begins to the moment it finishes. Here is what actually happened in A-17's run (times in seconds):

| ID | Parent | Step | Start | End | Status |
| --- | --- | --- | --- | --- | --- |
| s1 | none | run: refund A-17 | 0.0 | 9.0 | ok |
| s2 | s1 | model: choose action | 0.0 | 1.2 | ok |
| s3 | s1 | tool: issue_refund | 1.2 | 7.5 | ok |
| s4 | s3 | payments attempt 1 | 1.3 | 4.3 | **error: timeout** |
| s5 | s3 | payments attempt 2 | 5.3 | 7.4 | ok |
| s6 | s1 | model: write answer | 7.5 | 9.0 | ok |

Each row is a **span**: a record of one named piece of work, with a **start**, an **end**, and a **status** saying whether that work reported success.

All six rows also carry the same **trace identifier**, `t-7f3a`: a label shared by every span of one run. B-02's spans carry a different one, `t-9c21`, so the two runs can no longer mix. (Real identifiers are long random strings. These are shortened.)

The **Parent** column names the span that this one happened inside. The inner span is the **child**, and the outer one is its **parent**.

#### Representational: the tree

Each arrow below means "contains".

```mermaid
flowchart TD
    s1["s1 run: refund A-17<br/>0.0 to 9.0 s, ok"]
    s2["s2 model: choose action<br/>0.0 to 1.2 s, ok"]
    s3["s3 tool: issue_refund<br/>1.2 to 7.5 s, ok"]
    s4["s4 payments attempt 1<br/>1.3 to 4.3 s, ERROR timeout"]
    s5["s5 payments attempt 2<br/>5.3 to 7.4 s, ok"]
    s6["s6 model: write answer<br/>7.5 to 9.0 s, ok"]
    s1 --> s2
    s1 --> s3
    s1 --> s6
    s3 --> s4
    s3 --> s5
    classDef bad fill:#fde2e2,stroke:#a11,color:#111
    class s4 bad
```

The same spans drawn against time show *when* each one ran:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 310" width="100%" role="img" aria-label="Timeline of six spans. The tool span contains two payment attempts, the first ending in a timeout, with a one second wait between them.">  
 <title>Timeline of trace t-7f3a (svg_diagram)</title>  
 <rect x="0" y="0" width="720" height="310" fill="`#ffffff`" />  
 <g font-family="sans-serif" font-size="13" fill="`#1a1a1a`">  
 <text x="12" y="24" font-weight="bold">Timeline of trace t-7f3a (svg_diagram)</text>  
 <text x="12" y="62">run: refund A-17</text>  
 <text x="28" y="98">model: choose action</text>  
 <text x="28" y="134">tool: issue_refund</text>  
 <text x="44" y="170">payments attempt 1</text>  
 <text x="44" y="206">payments attempt 2</text>  
 <text x="28" y="242">model: write answer</text>  
 <rect x="180" y="46" width="504" height="24" fill="`#d9d9d9`" stroke="#444" />  
 <rect x="180" y="82" width="67.2" height="24" fill="`#cfe0f5`" stroke="#245" />  
 <rect x="247.2" y="118" width="352.8" height="24" fill="`#d8efd3`" stroke="#263" />  
 <rect x="252.8" y="154" width="168" height="24" fill="`#fde2e2`" stroke="#a11" stroke-width="2" stroke-dasharray="6 3" />  
 <rect x="476.8" y="190" width="117.6" height="24" fill="`#d8efd3`" stroke="#263" />  
 <rect x="600" y="226" width="84" height="24" fill="`#cfe0f5`" stroke="#245" />  
 <text x="336.8" y="170" text-anchor="middle">ERROR: timeout</text>  
 <text x="448.8" y="206" text-anchor="middle">1 s wait</text>  
 <path d="M180 266H684M180 262v8M236 262v8M292 262v8M348 262v8M404 262v8M460 262v8M516 262v8M572 262v8M628 262v8M684 262v8" stroke="#444" fill="none" />  
 <g text-anchor="middle">  
 <text x="180" y="286">0</text><text x="236" y="286">1</text><text x="292" y="286">2</text><text x="348" y="286">3</text><text x="404" y="286">4</text><text x="460" y="286">5</text><text x="516" y="286">6</text><text x="572" y="286">7</text><text x="628" y="286">8</text><text x="684" y="286">9</text>  
 <text x="432" y="304">seconds</text>  
 </g>  
 </g>  
</svg>

#### Worked example: reading the tree

1. **Keep only trace `t-7f3a`.** *Why:* spans from other runs would suggest events that never happened in this one.
2. **Find the span with no parent: s1.** *Why:* it is the top, called the **root**, and everything else in the run sits under it.
3. **Attach each span under its parent, ordering children of the same parent (siblings) by start time.** *Why:* the parent link says what is inside what, and start times say what began first.
4. **Read downward.** The run chose an action, ran one refund tool, then wrote an answer. The model asked for the refund once.
5. **Look inside the tool span.** It contains two payment attempts. Attempt 1 ran for $4.3 - 1.3 = 3.0$ seconds and timed out. After a 1 second wait, attempt 2 succeeded.
6. **Compare with the database.** It shows two refunds. So the payment service carried out attempt 1 even though the reply never arrived, and attempt 2 wrote it again.

The diagnosis is now specific: the retry *inside* `issue_refund` wrote twice. It needed a key that stays the same across both attempts, with the payment service recognising that key.

#### Abstract: the invariant rules

A span records:

$$
\text{trace ID},\ \text{span ID},\ \text{parent ID},\ \text{name},\ \text{start},\ \text{end},\ \text{status}
$$

The spans of one run form a tree when:

- all of them share one trace ID;
- each has its own span ID;
- exactly one, the root, has no parent;
- every other parent ID names a span in the same trace;
- following parent links from any span ends at the root.

The widely used OpenTelemetry standard uses these same ingredients. Its status values are `Unset` (the default), `Ok` and `Error`.

### First-Principles Mechanism & Misconceptions

#### Why the parent link is necessary

A print line marks a **moment**. A span describes an **interval** that has an identity and a container.

Order alone cannot show containment. "B came after A" is true both when B happened inside A and when B happened after A had finished.

In a harness that does one thing at a time, finding the parent is like matching nested brackets. Keep a stack of the spans that are still open. A new span's parent is the one on top. When a step finishes, pop it. With parallel subtasks, each branch's parent is the span that launched the branch, not whichever sibling happens to be open.

The end time is only known once a step is over. If records are saved at that point, **children are saved before their parents**. The saved order is then not the tree order, and the parent IDs are what rebuild it.

Here is that rebuilding in code. `spans` is a list of dictionaries in any order:

```python
def start_time(span):
    return span["start"]

def show_tree(spans, trace_id, parent_id, depth):
    children = []
    for span in spans:
        if span["trace"] == trace_id and span["parent"] == parent_id:
            children.append(span)
    children.sort(key=start_time)   # order siblings by start time
    for span in children:
        indent = "    " * depth
        print(indent + span["name"], span["start"], span["end"], span["status"])
        show_tree(spans, trace_id, span["id"], depth + 1)

show_tree(spans, "t-7f3a", None, 0)   # None means "no parent": the root
```

With the six records above stored in shuffled order, plus B-02's records, it prints:

```text
run: refund A-17 0.0 9.0 ok
    model: choose action 0.0 1.2 ok
    tool: issue_refund 1.2 7.5 ok
        payments attempt 1 1.3 4.3 error: timeout
        payments attempt 2 5.3 7.4 ok
    model: write answer 7.5 9.0 ok
```

#### Misconception: "Logging the final answer is enough to debug a run"

**Predict.**

> [!question] Commit first  
> Your program saves every run's final answer. A-17's says "Your refund of $40 has been issued." A refund really was issued. Is this run healthy?

> [!check]- Answer & Why  
> **You cannot know.** A run with one refund and a run with two produce the same sentence. A final answer reports the model's last piece of text, not the actions taken on the way there.

**Refute.** A-17's answer is true and the run still sent an extra $40. Nothing raised an error that reached the top, so this is a silent failure. You would learn of it from the accounts, with no record of which step did it.

**Repair.** Record a span for each step, including the steps inside tools. The final answer is one result of the run. The tree is the account of how the run got there.

Adding more print lines does not repair it. More moments still carry no containment.

#### Boundary conditions: what a span does not tell you

- **`ok` does not mean correct.** A step can finish normally and return the wrong customer's data. Status reports how the step ended, not whether its content is true.
- **`error` does not mean nothing happened.** Attempt 1 says `error: timeout`, yet the money moved. For a write, a timeout means the outcome is **unknown**. The span records what your harness saw, not what the other system did.
- **A child's error does not automatically make the parent fail.** s3 is `ok` because a retry got a reply. Always look below an `ok` parent.
- **A missing end is information.** If the program died mid-step, the span has no end, or no saved record at all if records are saved only at the end.
- **Containment in time is typical, not guaranteed.** In a simple harness that waits for each step, a child starts and ends within its parent. Background work can outlast its parent, and two computers' clocks can disagree slightly.

### Contrasting Cases

Both runs below print exactly the same two "calling payments" lines.

**Case 1: the tool code retried**

```text
run
├── model: choose action
├── tool: issue_refund                ok
│   ├── payments attempt 1            error: timeout
│   └── payments attempt 2            ok
└── model: write answer
```

**Case 2: the model asked again**

```text
run
├── model: choose action
├── tool: issue_refund                error: timeout
│   └── payments attempt 1            error: timeout
├── model: choose action
├── tool: issue_refund                ok
│   └── payments attempt 1            ok
└── model: write answer
```

| Question | Case 1 | Case 2 |
| --- | --- | --- |
| Who decided to send again? | Tool code | The model, after seeing the error |
| Where do the two attempts sit? | Under one tool span | Under two tool spans |
| Where to look for the fix | The retry inside the tool | What the model was told, and what the loop allows |
| Possible fix | Same key on both attempts | Report "outcome unknown, check first"; a key derived from the intent; repeated-action detection |

**Non-example: labelled, timed log lines**

```text
[t-7f3a] 1.2 calling issue_refund
[t-7f3a] 1.3 calling payments
[t-7f3a] 4.3 error: timeout
[t-7f3a] 5.3 calling payments
```

This is better than the original output, because the run label separates A-17 from B-02. It is still **not** a set of spans. There are no start and end pairs, no statuses tied to steps and no parent links. You would have to guess where `issue_refund` finished.

### Exit Check (Unassisted Production)

#### Faded example: onboarding a new employee

The first two steps are done for you. Complete the rest.

| Trace | ID | Parent | Step | Start | End | Status |
| --- | --- | --- | --- | --- | --- | --- |
| t-51 | a5 | a4 | mail service: send welcome | 3.1 | 8.1 | error: timeout |
| t-51 | a2 | a1 | state: create account | 0.0 | 3.0 | ok |
| t-51 | a6 | a4 | mail service: look up message (found: sent) | 8.2 | 8.6 | ok |
| t-62 | c3 | c2 | mail service: send welcome | 4.0 | 4.4 | ok |
| t-51 | a1 | none | run: onboard Mia | 0.0 | 8.8 | ok |
| t-51 | a4 | a1 | state: send welcome email | 3.0 | 8.7 | ok |
| t-51 | a3 | a2 | db insert: user row | 0.2 | 0.5 | ok |

- **Step 1 (done):** keep trace t-51, so c3 is dropped. The root is a1.
- **Step 2 (done):** the root's children, by start time, are a2 then a4.

> [!question] Your steps 3 and 4  
> 3. Draw the whole tree.  
> 4. How many send requests did Mia's run make, and why is a4 `ok` when a5 is an error?

> [!check]- Answer & Why
>
> 
>
```text
a1 run: onboard Mia
├── a2 state: create account
│   └── a3 db insert: user row
└── a4 state: send welcome email
    ├── a5 mail service: send welcome      error: timeout
    └── a6 mail service: look up message   ok (found: sent)
```
>
> **One send request.** c3 belongs to another run. After the timeout the outcome was unknown, so the harness *read* before writing again, found the message had been sent, and did not resend. a4's job was to get the email sent, and that was confirmed, so `ok` is right.

> [!question] Mechanism recall  
> Which fields do you need to rebuild one run's tree from a mixed pile of records, and why is the order of the pile not enough?

> [!check]- Answer & Why  
> **Trace ID** selects the run. **Span ID and parent ID** say what is inside what. **Start time** orders siblings. Order in the pile is not enough because it cannot distinguish "inside" from "after", runs can be mixed together, and records saved at the end of a step put children before parents.

> [!question] Discrimination  
> A span named "db insert: invoice" has a start and no end, because the process crashed. Is the outcome success, failure or unknown? What should happen before any retry?

> [!check]- Answer & Why  
> **Unknown.** The crash may have come before or after the database committed. Read the database for that invoice first. Treating a missing end as failure and inserting again risks a duplicate.

> [!question] Novel transfer: warehouse restock  
> All of these are `ok`. Draw trace t-88, then say how many purchase orders that run submitted, and whether the submission happened inside the approval step.
>
| Trace | ID | Parent | Step | Start | End |
| --- | --- | --- | --- | --- | --- |
| t-88 | p3 | p2 | db read: warehouse A | 1 | 5 |
| t-88 | p5 | p4 | tool: submit_purchase_order | 10 | 19 |
| t-90 | q2 | q1 | tool: submit_purchase_order | 11 | 12 |
| t-88 | p2 | p1 | state: check stock | 0 | 6 |
| t-88 | p7 | p1 | state: await approval | 6 | 9 |
| t-88 | p1 | none | run: restock item 12 | 0 | 20 |
| t-88 | p6 | p2 | db read: warehouse B | 1 | 4 |
| t-88 | p4 | p1 | state: place order | 9 | 20 |

> [!check]- Answer & Why
>
> 
>
```text
p1 run: restock item 12
├── p2 state: check stock
│   ├── p3 db read: warehouse A
│   └── p6 db read: warehouse B
├── p7 state: await approval
└── p4 state: place order
    └── p5 tool: submit_purchase_order
```
>
> **One order.** q2 belongs to another run. **Not inside approval:** p5's parent is "place order", and it began at 10, after approval ended at 9.
>
> p3 and p6 overlap in time because the reads ran in parallel. The tree still holds, since siblings may overlap.
>
> The timing shows that approval came first. It does **not** show that the approval covered these exact order details.

> [!question] Spiral link: where did it first go wrong?  
> A customer asked the price of item X-100 and was quoted the wrong amount. Every span is `ok`. Where is the first divergence?
>
> 
>
```text
run: quote price
├── model: choose action    (asked for item X-10)
├── tool: get_price
│   └── db read             (returned the price of X-10)
└── model: write answer     (quoted that price)
```

> [!check]- Answer & Why  
> **The first model span.** It produced well-formed but wrong arguments: X-10 instead of X-100. The tool and database faithfully did what was asked, and the wrong quote is a later symptom. Status alone would never show this, so you must also read what each step was asked and what it returned.

### Retention Anchors

**Primitives**

- **Span:** one step, with a start, an end and a status.
- **Trace identifier:** the label shared by all spans of one run.
- **Parent and child:** the child happened inside, or was launched by, the parent.

**Causal edges**

- Shared trace ID → runs stay separate.
- Parent links → a tree → you can read what happened inside what.
- Same printed lines, different trees → different fixes.

**Refuted**

- "The final answer is enough." It can be true while the run did damage.
- "Lines in order show the structure." Order is not containment.
- "All `ok` means correct." It means the steps ended normally.
- "`error` on a write means nothing changed." The outcome is unknown until you check.
