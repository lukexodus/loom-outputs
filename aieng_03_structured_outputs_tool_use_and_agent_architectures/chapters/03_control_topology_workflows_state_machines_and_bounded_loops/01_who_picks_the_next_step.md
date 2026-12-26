## Who Picks the Next Step?

### Advance Organizer

You have built the **bare tool loop** (ch01.it01): the model writes a tool call as text, and your **harness** (the code around the model) parses it, runs it and appends the result. You have also seen **compounding step errors** (ch01.it08): small failure chances at each step multiply into a large one.

This chapter is about **control topology**, meaning the shape of which step can follow which. This first unit asks two questions that you should be able to answer about any design:

1. **Who owns control flow?** In other words, who decides what runs next and when to stop?
2. **What can this system actually do, including the bad things?**

> [!question] Entry Prediction  
> Two teams build a refund assistant with the same model and the same four tools: `get_order`, `find_refund`, `issue_refund`, `send_email`.
>
> - **Build A:** The model chooses tools in a loop. The system prompt says, "Look up the order first. Refund at most once. Then send an email."
> - **Build B:** The program calls the steps in a fixed order. The model only reads the customer's message and writes the email.
>
> In which build can a single run call `issue_refund` twice? Commit to an answer before reading on.

> [!check]- Answer & Why  
> **Build A can. Build B, as described, cannot.**
>
> In A, the model picks each next step, and nothing in the *code* stops it from picking `issue_refund` again. The prompt makes that less likely but does not block it. In B, the program contains one place that calls `issue_refund`, and the run passes it at most once.

---

### Intuition to Formalism

#### Concrete: two failing traces from Build A

A **trace** is the step-by-step record of one run. A **read** only looks at data. A **write** causes a side effect, a change that persists outside the program.

```text
TRACE 1: silent double refund
step 1  model → get_order(4417)          obs: {owner: "ana", total: 40}
step 2  model → issue_refund(4417, 40)   obs: TIMEOUT (no reply)
step 3  model → issue_refund(4417, 40)   obs: {status: "ok"}
step 4  model → send_email(...)          obs: ok
step 5  model → finish: "Your refund is on the way!"
```

The first refund went through, but its reply was lost. Step 3 is the **first divergence**: the model retried a write without checking whether it had already happened. No error was raised, and Ana got $80 for a $40 order.

```text
TRACE 2: retry with no end
step 1  model → get_order("4417a")   obs: error, not found
step 2  model → get_order("4417a")   obs: error, not found
step 3  model → get_order("4417a")   obs: error, not found
...     (nothing in the code ever says stop)
```

The request never changes, so the mistake tends to repeat, and there is no stop condition.

#### A picture to hold

<!-- tapestry-visual:start id=ch03.it01.v1 -->
![On the left, a train follows fixed track through inspection stations. On the right, a hiker faces many trails, one leading off a cliff, with a water bottle almost empty.](Attachments/ch03_it01_v1.png)
*Left: the route is laid before the trip. Right: the route is chosen step by step, and some steps go over the edge.*
<!-- tapestry-visual:end id=ch03.it01.v1 -->

How the picture maps to the software:

| Picture | Software |
| --- | --- |
| Fixed track | Step order written in your program |
| Inspection station | A check in code (shape, ownership, business rule) |
| Open trails | Every order of tool calls the model may choose |
| Cliff edge | A harmful action that is hard to undo |
| Water running low | The context window, which each step's history uses up |

**Where the analogy breaks:**

- A hiker can see a cliff and will avoid it for self-preservation. A model gives no such guarantee.
- You can fence off the model's cliffs with checks in code.
- A train on the right track can still carry the wrong cargo: a fixed order of steps does not make the values inside them correct.

#### Representational: the two shapes

Build A, where the model chooses:

```mermaid
flowchart TD
    H["History so far"] --> M["Model picks the next step"]
    M -->|"get_order"| T["Code runs the tool"]
    M -->|"find_refund"| T
    M -->|"issue_refund"| T
    M -->|"send_email"| T
    M -->|"finish"| S(["stop"])
    T -->|"observation appended"| H
```

Build B, where the code chooses:

```mermaid
flowchart TD
    M1["Model: extract order number"] --> C1["Code: get_order"]
    C1 -->|"missing or wrong owner"| X1(["rejected"])
    C1 -->|"owner matches"| C2["Code: find_refund"]
    C2 -->|"refund exists"| X2(["already refunded"])
    C2 -->|"no refund"| C3["Code: issue_refund"]
    C3 -->|"reply ok"| M2["Model: draft email"]
    C3 -->|"timeout"| C4["Code: find_refund again"]
    C4 -->|"found"| M2
    C4 -->|"not found"| X3(["escalate to human"])
    M2 --> C5["Code: send_email"]
    C5 --> X4(["done"])
```

The same two shapes in Python:

```python
# Build A: model-driven loop
while True:
    reply = call_model(history)
    action = parse_and_validate(reply)
    if action["name"] == "finish":
        break
    result = tools[action["name"]](**action["args"])
    history += [reply, as_message(result)]
```

```python
# Build B: code-defined workflow
def handle_refund(message):
    order_id = model_extract_order_id(message.text)   # model call 1
    order = get_order(order_id)
    if order is None or order["owner"] != message.sender:  # sender from login
        return "rejected"
    if find_refund(order_id):                 # asks the payment service
        return "already_refunded"
    try:
        issue_refund(order_id, order["total"])  # amount from the database
    except TimeoutError:
        if not find_refund(order_id):           # check, never blindly resend
            return "escalate"
    send_email(order["owner"], model_draft_email(order))  # model call 2
    return "done"
```

#### Abstract: three terms and one rule

- **Code-defined workflow:** Your program decides which step runs next and when to stop. The model may fill in values inside a step.
- **Model-driven loop:** The model's reply decides which step runs next and when to stop. Your code carries out the choice and may refuse it.
- **Set of reachable paths**, written $R$: every sequence of executed steps, from start to stop, that the code *permits*, for any model reply and any outside response.

> **Invariant rule:** Every run is one member of $R$. Prompt wording changes how often each member happens. Only code changes which sequences are members.

These two names follow a common industry split between "workflows" and "agents" (Anthropic's 2024 guide *Building effective agents* draws it). People use "agent" loosely, so always ask who picks the next step.

---

### First-Principles Mechanism & Misconceptions

#### Why prompts cannot shrink $R$

The model produces each reply by sampling from next-token shares that depend on the message list. Your sentence "refund at most once" is part of that list, so it shifts the shares. It gives you no guarantee that the share of a second `issue_refund` call is zero.

The same causal chain explains three other facts:

- **Fetched text can steer a loop.** An observation joins the history, and the history shapes the next choice. Instructions hidden in a fetched page can therefore push the loop toward a tool you never intended. In a workflow, such text can corrupt a value, but it cannot add a step that the code never calls.
- **History growth matters more in a loop.** The model must re-read a longer list at every choice, so early rules get diluted and old observations go stale.
- **A trace shows one path, not $R$.** A hundred clean test runs show a hundred members. They do not show that a bad member is absent.

#### Worked example: listing $R$

**Build B.** Follow every branch in the code.

| Path | Steps | Ending |
| --- | --- | --- |
| 1 | extract → get_order | rejected |
| 2 | extract → get_order → find_refund | already refunded |
| 3 | …→ find_refund → issue_refund → draft → email | done |
| 4 | …→ issue_refund (timeout) → find_refund → draft → email | done |
| 5 | …→ issue_refund (timeout) → find_refund | escalate |

Then add the failures. Any call that raises an uncaught error ends the run early. One such cut-off path is bad: the refund succeeds, drafting the email fails, and the customer is never told. **Workflows have bad paths too.** The advantage is that you can find them by reading the code, then fix them.

**Build A.** The loop has no stop limit, so $R$ is infinite. To get a countable slice, look only at runs with at most 4 tool calls followed by `finish`, ignoring arguments. Each call has 4 choices:

$$
1 + 4 + 4^2 + 4^3 + 4^4 = 341
$$

How many of these call `issue_refund` at least twice? For $n$ calls, subtract the sequences with no refund call ($3^n$) and with exactly one ($n \times 3^{n-1}$) from all $4^n$.

| Calls $n$ | All | No refund | Exactly one | Two or more |
| --- | --- | --- | --- | --- |
| 0 | 1 | 1 | 0 | 0 |
| 1 | 4 | 3 | 1 | 0 |
| 2 | 16 | 9 | 6 | 1 |
| 3 | 64 | 27 | 27 | 10 |
| 4 | 256 | 81 | 108 | 67 |
| **Total** | **341** | **121** | **142** | **78** |

So 78 of the 341 sequences contain a repeated refund call. This does **not** mean 78 out of 341 *runs* go wrong. A good model may take those sequences rarely. It means the code allows all 78.

> [!question] Faded example  
> Using the same slice (at most 4 calls), how many sequences call `issue_refund` as the very first step, before any lookup? The first step is done for you: the first slot is fixed, so only the other $n-1$ slots are free.

> [!check]- Answer & Why  
> For each length $n \ge 1$ there are $4^{n-1}$ sequences:
>
> $$
> 1 + 4 + 16 + 64 = 85
> $$
>
> Length 0 contributes nothing because it has no first call. The prompt said "look up the order first," yet all 85 remain permitted, because the code never checks for a lookup.

#### Misconception: "More freedom makes a system better in every way"

> [!question] Predict  
> A teammate says: "Our tool server offers 20 tools. Give the loop all of them instead of 4. It can handle more requests, so it is strictly better." For runs of exactly 3 calls, how does the number of possible sequences change?

> [!check]- Answer & Why  
> It goes from $4^3 = 64$ to $20^3 = 8000$. Some of the new sequences may solve new requests. Many others may include writes this task never needed, and each one is now a branch the model can take.

**Refute.** Freedom buys flexibility, and you pay for it in several ways:

- **Safety:** more reachable paths, including harmful ones.
- **Testing:** fewer of the paths can ever be tried.
- **Reliability:** more model choices that can each fail. Suppose each model step succeeds 95% of the time, failures are independent, there is no recovery, and code steps never fail. Build B has 2 model steps: $0.95^2 \approx 0.90$. A 5-turn run of Build A has 5: $0.95^5 \approx 0.77$.

Splitting the loop into several role-playing "agents" (separate model personas that hand work to each other) does not automatically help. If each still picks its own next step, the handoffs are extra choices. Any paths that disappear do so because *code* restricted someone's tools.

**Repair.** Treat freedom as something to grant for a reason. If you can write the steps down before seeing the input, write them in code. Use a model-driven loop when the next useful step depends on discoveries you cannot list ahead of time, and fence its writes with code.

#### Boundary conditions

- **Same path, wrong values.** If Ana has two orders and the model extracts the wrong one, path 3 runs perfectly and refunds the wrong order. The ownership check passes.
- **Guards also work inside loops.** If `issue_refund` itself refuses when a refund already exists, repeated *proposals* can still happen, but a second *refund* is removed from $R$. The loop remains model-driven.
- **A schema limits one reply.** A token mask or strict schema controls what a single reply may look like. It does not control the order of replies, unless code changes the allowed choices from step to step.
- **One run at a time.** Two simultaneous runs could both see "no refund" and both pay. Preventing that needs a guarantee from the database or payment service.

---

### Contrasting Cases

|  | Refunds | Bug investigation | Invoice import |
| --- | --- | --- | --- |
| **Task** | Refund a broken item | Find why last night's report is wrong | Store 500 invoices |
| **What happens** | Code calls fixed steps | Model chooses which logs and tables to read | `for` loop: model extracts, code validates and inserts |
| **Who picks the next step** | Code | Model | Code |
| **Type** | Code-defined workflow | Model-driven loop | Code-defined workflow |
| **Why it fits** | Steps are known, writes move money | The next lookup depends on the last finding; all tools are reads | Every invoice gets the same treatment |

The invoice import is the **non-example** to remember. It has a loop and calls a model 500 times, but it is *not* a model-driven loop. The program decides what happens next every time.

The bug investigation is where freedom earns its price. Its worst paths waste calls or reach a wrong conclusion, but they change no data. That safety holds only if the tools truly cannot write, which the code or the tool server must enforce. Reads of private data would still need permission checks.

---

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Why can a sentence in the system prompt not remove a path from $R$, while an `if` statement can?

> [!check]- Answer & Why  
> The sentence is model input. It changes next-token shares, and so how likely a choice is, without guaranteeing zero. The `if` runs in your program after the model has replied, and it decides whether the action executes at all. $R$ is defined by what the code permits.

> [!question] 2. Discrimination  
> Which of these is a model-driven loop?
>
> - **(a)** Code asks the model for output, validation fails, and code feeds the error back, up to 3 attempts.
> - **(b)** The prompt says "Always do steps 1, 2, 3 in order," and the model calls tools until it says it is finished.
> - **(c)** The model returns `"billing"`, `"shipping"` or `"other"`, and code uses `if` / `elif` to run the matching function.

> [!check]- Answer & Why  
> **Only (b).**
>
> In (b), the model decides each step and the stop, and the written order is only a request. In (a), code decides whether to retry and when to give up. In (c), the model's value influences the branch, but every branch and what follows it was written in code in advance. "The model affects the path" is different from "the model owns control flow."

> [!question] 3. Novel transfer  
> A server assistant runs in a loop with `read_logs`, `query_db`, `restart_service` and `delete_old_files`. (i) Name one bad reachable path. (ii) Redesign it so it can still investigate freely.

> [!check]- Answer & Why  
> **(i)** For example: `delete_old_files` as the first step, destroying the evidence before any log is read. Or `restart_service` over and over because the error persists.
>
> **(ii)** Give the loop only the two read tools, and end it with a proposed fix as schema-constrained output. Then let code-defined steps validate the proposal, ask a human to approve it, run the one approved write and stop. This keeps flexibility where the next step is unknown and removes model control where mistakes persist. Writing "be careful when deleting" would leave the bad paths in $R$.

> [!question] 4. Spiral link: compounding errors  
> Each model step succeeds with chance 0.98, independently, with no recovery. Compare a workflow with 2 model steps to a loop run with 6. Does your answer tell you which system can double-refund?

> [!check]- Answer & Why  
> Workflow: $0.98^2 \approx 0.960$, so about a 4% chance of at least one failure. Loop: $0.98^6 \approx 0.886$, so about 11%.
>
> It does **not** tell you about double refunds. The product estimates *how often* a run stays correct. $R$ tells you *what can happen* when it does not. A very reliable system can still permit a rare, expensive path, so check both.

---

### Retention Anchors

**Primitives**

- **Code-defined workflow:** code picks the next step and the stop.
- **Model-driven loop:** the model picks, and code executes or refuses.
- **Set of reachable paths ($R$):** every executed sequence the code permits, bad ones included.

**Causal edges**

- Model chooses the next step → more possible sequences → harder to test and bound.
- More model decisions → more factors in the success product → lower end-to-end success, under the assumptions above.
- Prompt wording → changes likelihood. Code checks → change what is possible.
- Observations enter history → they can steer a loop's next step.

**Refuted**

- ~~"More freedom is better in every way."~~ Freedom trades predictability for flexibility.
- ~~"We told the model not to, so it can't."~~ An instruction is not a fence.
- ~~"It has a `while` or `for`, so the model is in charge."~~ Ask who picks the next step.
- ~~"Workflows are safe."~~ Their paths are easier to list, but those paths can still fail or carry wrong values.

The next unit looks more closely at particular shapes a code-defined workflow can take.
