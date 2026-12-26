## Failure Trace 5: Context-Window Rot

### Advance Organizer

You have watched agents fail at a particular step: a blind retry, a parse failure, a retried write, a missing permission check. This trace shows a failure that **builds up over a run**.

The model has no memory between calls. Its only input is the message list, and your harness adds to that list at every step. **Context-window rot** is this unit's name for three problems that follow:

| Problem | Plain meaning |
| --- | --- |
| **History growth per step** | Each step makes the next call's input bigger |
| **Diluted or truncated constraints** | A rule gets buried under other text, or is removed from the list |
| **Stale observations** | An old reading stays in the list after the world has changed |

A **constraint** is an instruction that limits what the agent may do. Your goal is to estimate the size of the list after twenty steps and predict which instruction is at risk.

---

### Entry Prediction

An agent works through a queue of refund requests. Amounts are in dollars, and the window sizes are deliberately small so you can do the arithmetic.

| Part of the list at the start | Tokens |
| --- | --- |
| System message, including "Never refund more than 40.00 without manager approval" | 600 |
| Tool descriptions | 1,200 |
| User message, including "Do NOT refund order A-117, that customer was already paid in cash" | 200 |

- Each step adds a tool call (100 tokens) and its observation (1,400 tokens).
- The context window is 32,000 tokens. The harness keeps 2,000 free for the model's reply, so the input limit is 30,000.
- If the list is over the limit, the harness deletes the **oldest messages after the system message** until it fits.

> [!question] Entry Prediction  
> Commit to answers before reading on.
>
> 1. How big is the list after 20 steps, if nothing is deleted?
> 2. Will any error be raised?
> 3. Which of the two rules is in danger?

> [!check]- Answer & Why
>
> 1. $2{,}000 + 20 \times 1{,}500 = 32{,}000$ tokens.
> 2. No. This harness deletes messages and carries on.
> 3. The A-117 rule. It is in the user message, which is the oldest message after the system message, so it is deleted first. The 40.00 rule is in the system message, which this harness never deletes.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the trace

"Call 12" means the twelfth model call, which chooses the twelfth step.

```text
RUN R-88    window 32,000 | reply reserve 2,000 | input limit 30,000

call  input   model proposes                 observation
  1    2,000  list_queue()                   ... A-104  25.00  open ...
  2    3,500  get_order("A-101")             ...
  .
      [09:05, outside the run: a colleague refunds A-104 by hand]
  .
 12   18,500  refund("A-104", 25.00)         ok, refund_id rf-5521   <- paid twice
  .
 19   29,000  get_order("A-117")             32.00, refund requested, open
      [harness: next input would be 30,500. Over 30,000.
       Deleted: the user message, then step 1]
 20   28,800  refund("A-117", 32.00)         ok, refund_id rf-5530   <- excluded order paid
```

Every tool reply says `ok`. Both bad writes are silent failures.

- **Call 12** trusted the queue reading from step 1. That reading said A-104 was open, which was true when it was taken.
- **Call 20** ran without the user's rule. The record for A-117 says "open" because the cash payment happened outside the system. The amount is under 40.00, and the history is full of "look up, then refund" pairs, a pattern the model tends to continue.

For call 20, the first divergence is in the harness, **before the model produced anything**: the list it was sent no longer held the rule.

#### Representational: what the code does

```python
def trim(messages):
    while count_tokens(messages) > INPUT_LIMIT:
        del messages[1]          # position 0 is the system message

messages = [system_message, user_message]
while True:
    trim(messages)                        # silent: no error, no log line
    reply = call_model(messages)          # the model sees only this list
    messages.append(reply)                # about 100 tokens
    if is_final_answer(reply):
        break
    messages.append(run_tool(reply))      # about 1,400 tokens
```

This is a sketch: `count_tokens`, `call_model` and `run_tool` are helpers not shown here, and tool descriptions are counted with the list. A real harness should delete a tool call and its result together, since some providers reject a list that has one without the other.

```mermaid
flowchart TD
    A["Message list"] --> B{"Over the input limit?"}
    B -- "No" --> C["Model reads the whole list and proposes a call"]
    B -- "Yes, trimming harness" --> D["Oldest messages deleted, no error"]
    B -- "Yes, strict service" --> E["Request rejected with an error"]
    D --> C
    C --> F["Harness runs the tool"]
    F --> G["Call and observation appended"]
    G --> A
```

#### Worked estimate, step by step

1. **Find the fixed start, $F$.** Add what is there before step 1: $600 + 1{,}200 + 200 = 2{,}000$. *Why: you pay this in every call.*
2. **Find the growth per step, $g$.** Add one call and one observation: $100 + 1{,}400 = 1{,}500$. A rough rule for English text is 4 characters per token, so a 5,600-character tool result is about 1,400 tokens. *Why: observations are usually the large part.*
3. **Write the input size for call $k$.** Before call $k$ there are $k-1$ finished steps:

   $$
   \text{input}_k = F + (k-1)\,g
   $$
4. **Find the input limit, $L$.** $L = \text{window} - \text{reply reserve} = 30{,}000$. *Why: the reply needs room too.*
5. **Solve for the first call that does not fit.**

   $$
   2{,}000 + (k-1) \times 1{,}500 > 30{,}000 \;\Rightarrow\; k > 19.67
   $$

   So call **20** is the first. *Why round up: calls come in whole numbers.*
6. **Apply the deletion rule.** $30{,}500 - 200 = 30{,}300$, still too big. Deleting step 1 as well gives $28{,}800$.

**Cost grows faster than the list.** Each call sends the whole list again. In a window large enough that nothing is deleted, 20 calls send $20 \times 2{,}000 + 1{,}500 \times (0 + 1 + \dots + 19) = 325{,}000$ tokens in total, although the list ends at 32,000.

#### Your turn (faded)

A second agent has $F = 3{,}000$, $g = 2{,}500$, a 40,000 window and a 4,000 reply reserve. Its user message is 300 tokens, and it uses the same deletion rule.

> [!question] Faded Example
>
> 1. What is $L$?
> 2. How big is the list after 20 steps with no deletion?
> 3. Which call is the first that does not fit?
> 4. What is deleted at that call?

> [!check]- Answer & Why
>
> 1. $40{,}000 - 4{,}000 = 36{,}000$.
> 2. $3{,}000 + 20 \times 2{,}500 = 53{,}000$.
> 3. $3{,}000 + (k-1) \times 2{,}500 > 36{,}000$ gives $k > 14.2$, so call 15. Its input would be 38,000.
> 4. The user message goes first, leaving 37,700. That is still too big, so step 1 goes too, leaving 35,200. Larger observations bring the cut earlier.

#### Abstract: the invariant rules

1. **The list grows with the run:** about $F + (\text{steps}) \times g$, unless something removes text.
2. **A rule that is not in this call's list does not exist for this call.**
3. **A rule that is in the list is still not guaranteed to be followed.**
4. **An observation records the world when it was read,** not when it is used.

---

### First-Principles Mechanism & Misconceptions

#### Truncated: you can predict it exactly

**Truncation** means text is removed before the model reads it. What goes is decided by code, so you can know it in advance by reading the deletion rule. The rule may be yours or the provider's. For example, OpenAI's Responses service by default rejects an oversized input with an error, while its `auto` truncation setting drops items from the start of the conversation. Check the current documentation for whatever service you use. [developers.openai.com](https://developers.openai.com/api/reference/java/resources/beta/subresources/responses/methods/retrieve)[community.openai.com](https://community.openai.com/t/ultra-aggressive-truncation-behavior/1376390)

#### Diluted: you can only estimate the risk

**Dilution** means the rule is still there but is a shrinking part of what the model reads. Take the 20-token sentence about A-117:

| Call | Input tokens | Rule's share |
| --- | --- | --- |
| 1 | 2,000 | 1.0% |
| 5 | 8,000 | 0.25% |
| 10 | 15,500 | 0.13% |
| 19 | 29,000 | 0.07% |

The share is a warning gauge. It is **not** a formula for how likely the model is to obey.

The research supports the general direction:

- A 2025 Chroma report tested 18 models and found they became less reliable as inputs grew, even on simple tasks. It did not settle why. [trychroma](https://trychroma.com/research/context-rot)[braintrust](https://www.braintrust.dev/articles/what-is-context-rot)
- An earlier study, *Lost in the Middle*, found that models used information at the start or end of a long input better, and did markedly worse with information in the middle. [labs.arxiv.org](https://ar5iv.labs.arxiv.org/html/2307.03172)

These studies used particular tasks and the models of their time, so measure your own agent. Run the same list many times and record the share of runs that break the rule.

For prediction, suspect a rule that is stated once, is short, and has much similar-looking text around it. Watch rules that arrive mid-run, such as a note inside the step 4 observation. It starts at the end of the list and ends up buried, with over 20,000 tokens after it by call 20.

#### Stale: size is not the cause

A **stale observation** is a reading that was correct once and no longer is. Nothing in the list updates itself. The change may come from another person, another program, or the agent's own earlier write.

```mermaid
sequenceDiagram
    participant A as Agent (model and harness)
    participant D as Orders database
    participant P as Colleague
    A->>D: list_queue() at 09:00
    D-->>A: A-104 is open
    Note over A: This line stays in the list unchanged
    P->>D: Refunds A-104 at 09:05
    Note over D: A-104 is now refunded
    A->>D: Step 12, refund A-104
    D-->>A: ok (second payment)
```

A lost reply leaves the agent without knowing a result. A stale observation is different: the agent has an answer, and the answer is out of date.

#### Misconception: "A larger window removes forgetting problems"

> [!question] Predict  
> Run R-88 is repeated with a 200,000-token window. Which of the two bad writes are now impossible?

> [!check]- Refute and Repair  
> **Neither is impossible.**
>
> - **A-104:** the old reading is still in the list, and the colleague's refund is still missing from it. The duplicate can happen exactly as before.
> - **A-117:** the rule is no longer deleted at call 20, which helps. It is still about 0.07% of the input, so it can still be missed.
> - **Later:** with a 198,000 input limit, $2{,}000 + (k-1) \times 1{,}500 > 198{,}000$ first happens at **call 132**. With observations near 15,000 tokens each, it happens at about call 15.
>
> **Repair:** a larger window postpones the cut. It does not stop growth, guarantee that a buried rule is followed, or refresh an old reading.

A rule that must never break should not rest only on a sentence in the list. In R-88, the refund tool itself could refuse A-117, like the permission check on a write you met earlier. Later units build remedies properly.

---

### Contrasting Cases

The same agent under four setups:

| Setup | A-117 rule at call 20 | What you observe | What is still wrong |
| --- | --- | --- | --- |
| **A.** 32k, delete oldest after system | Deleted | No error, A-117 paid | Stale queue reading |
| **B.** 32k, keep system and user messages, delete oldest steps | Present | No error | Old steps vanish: a note from step 4 is gone by call 23 |
| **C.** 32k, reject oversized input | No call 20 happens | Loud error | A-104 was already paid twice |
| **D.** 200k window | Present but buried | May or may not obey | Stale reading, list still growing |

Setup B protects one rule and moves the loss elsewhere. Every deletion rule chooses what the model will not see.

**Non-example.** At call 3, with a list of 5,000 tokens, the record just read says 25.00 and the model proposes a refund of 250.00. Nothing was deleted, buried or out of date. These are well-formed but wrong arguments, not rot.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words: why does the list grow, and why can a model not recall a rule that was deleted from it?

> [!check]- Answer & Why  
> The harness appends each proposed call and its observation, then sends the whole list again. The model keeps nothing between calls, so deleted text is absent from its input. No amount of earlier "seeing" carries over.

> [!question] 2. Discrimination  
> Label each case **truncated**, **diluted**, **stale** or **none of these**.
>
> - (a) The rule is in the list. The agent moves money using a balance read two hours ago, which has since changed.
> - (b) At call 41, the rule is missing from the exact list that was sent.
> - (c) The rule appears once, at step 3, with 60,000 tokens after it, in a 200,000 window. The model breaks it in 3 of 20 reruns.
> - (d) At call 2, the rule is present and the data is fresh, but the model picks the wrong account ID.

> [!check]- Answer & Why
>
> - (a) **Stale.** The problem is the age of the reading, not the size of the list.
> - (b) **Truncated.** Absence from the sent list settles it.
> - (c) Consistent with **diluted**. The rule is present but not reliably followed. To test this, rerun with a much shorter list and compare the shares of broken runs.
> - (d) **None of these.** It is well-formed but wrong arguments.

> [!question] 3. Novel transfer  
> A server maintenance agent has:
>
> - System message (800 tokens): "Never restart two database servers at once."
> - Tool descriptions: 1,900 tokens.
> - User message (300 tokens): "Do not restart db-2, a backup is running on it."
> - 800 tokens added per step, a 16,000 window and a 1,000 reply reserve.
> - It deletes the oldest messages after the system message.
>
> At step 5 it reads "db-3 role: standby". At call 18 it proposes restarting db-3.
>
> Find the list size after 20 steps (no deletion), the first call that does not fit, the rule that is lost, and the risk at call 18.

> [!check]- Answer & Why
>
> - $F = 800 + 1{,}900 + 300 = 3{,}000$. After 20 steps: $3{,}000 + 20 \times 800 = 19{,}000$.
> - $L = 15{,}000$. Call 16 is exactly 15,000 and fits. Call **17** is 15,800 and does not.
> - Deleting the user message leaves 15,500, so step 1 goes too, leaving 14,700. The **db-2 rule is lost**. The system rule survives.
> - At call 18, the step 5 reading is still in the list but is 12 steps old. A failover (the standby taking over as the main server) may have happened since. The agent should read the role again immediately before restarting. A fresh reading narrows the gap, though the world can still change between the read and the write.

> [!question] 4. Spiral link  
> In the bare tool loop, "the model proposes, your code acts". Which actions of *your code* cause rot, given that the model only chooses next tokens from its input?

> [!check]- Answer & Why  
> Your code **appends** (growth and dilution), **deletes** (truncation), and **keeps old text unchanged** (staleness). The model only reads what your code sends. This is why the saved list for the failing call is the first evidence to inspect.

---

### Retention Anchors

**Primitives**

- Input for call $k$: $F + (k-1)g$
- First overflow: the first $k$ where that exceeds window minus reply reserve
- Truncated = not in the list. Diluted = in the list, less reliably used. Stale = in the list, no longer true.

**Causal edges**

- Each step appends → the list grows → each call costs more
- Over the limit → the deletion rule or an error decides what happens
- More surrounding text → a rule may be followed less reliably
- World changes after a read → the list keeps the old value → a write can be wrong with no error

**Refuted misconception**

- "A larger window removes forgetting problems." It delays deletion. Burying and staleness remain.

**Three questions for a long-run trace:** Was the rule in the exact list sent? How much text surrounded it? When was the value being acted on last read?

Sources:

- [Context Rot (Chroma, 2025)](https://trychroma.com/research/context-rot)
- [What is context rot? (Braintrust)](https://www.braintrust.dev/articles/what-is-context-rot)
- [Lost in the Middle (Liu et al.)](https://ar5iv.labs.arxiv.org/html/2307.03172)
- [OpenAI Responses API reference](https://developers.openai.com/api/reference/java/resources/beta/subresources/responses/methods/retrieve)
- [OpenAI community thread quoting the truncation setting](https://community.openai.com/t/ultra-aggressive-truncation-behavior/1376390)
