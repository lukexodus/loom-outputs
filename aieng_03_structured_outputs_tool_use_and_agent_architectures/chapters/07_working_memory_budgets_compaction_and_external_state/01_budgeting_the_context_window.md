## Budgeting the Context Window

### Advance Organizer

**Goal.** You will build a table that divides the context window into shares, then calculate the model call at which the conversation record outgrows its share.

**Refreshers**

- **Context-window rot:** in a long run, the growing message list can dilute or cut off important constraints.
- **Cost per success:** total spending, including failed runs, divided by the number of tasks that succeeded.
- **The model has no memory:** each call receives only the message list and definitions sent with that call, so earlier steps must be sent again.
- **Run budgets:** step, token, money and time limits cap a *whole run*. This unit adds a space limit for *one call*.

**When to use this procedure.** Use it whenever a loop or workflow keeps adding to the same message list, such as an agent that looks up orders, calls a courier's API, and writes refunds to a database.

> [!question] Entry Prediction  
> An agent handles late-delivery complaints. These are teaching figures, measured in tokens.
>
> - Context window: 32,000
> - Instructions: 2,000
> - Tool list (every tool's name, description and schema): 6,000
> - The user's task: 500
> - Each step appends a 300-token tool call and a 1,200-token result
> - `max_tokens` (the setting that caps reply length): 4,000
>
> A teammate says, "32,000 ÷ 1,500 is about 21, so we have room for about 20 steps."
>
> Which model call do you predict will be the first whose input alone is too big to send? Write down what you counted.

> [!check]- Answer & Why  
> **Call 17**, and trouble starts earlier.
>
> The teammate gave the whole window to the steps. Instructions and the tool list already take 8,000 on every call, and the task takes 500. The reply also needs room. Call 16 has only 1,000 tokens left for its reply, and call 13 is already past the safe line you will calculate below.

### Conceptual Why + Worked Example

#### 1. The failing run

At call 16, the agent tries to write a long case report to the database. The report needs about 1,600 tokens.

```plaintext
call  input    room left   what happens
 14   28,000     4,000     tool call, 300 tokens: ok
 15   29,500     2,500     tool call, 300 tokens: ok
 16   31,000     1,000     save_case_report({"text": "Customer rep
                           -> reply cut off at the window limit
                           -> harness: JSON parse failure
 16r  31,000     1,000     blind retry, same request: cut off again
```

The model did not forget how to write JSON. It ran out of space. An unchanged request has the same space, so a retry tends to fail the same way.

Feeding the error back makes it worse. Adding the broken 1,000-token reply and a 100-token error message gives 32,100 tokens of input, which is larger than the window.

Any refunds issued earlier in the run remain issued, while the case report is missing.

#### 2. Why it happens: one desk, set again for every call

Think of the window as a workbench of fixed size. Four things go on it, and some bare space must remain for writing the answer.

| On the bench | In the agent | How it behaves |
| --- | --- | --- |
| Instructions | System message | Fixed |
| Tool manuals | Tool list | Fixed while the tool set is unchanged |
| Running notes | **History**: the task and earlier messages | Grows every step |
| Latest result | Newest tool result | Varies in size |
| Clear space | **Reserved room for the reply** | Must be kept free |

<!-- tapestry-visual:start id=ch07.it01.v1 -->
![Top-down workbench with zones for instructions, tool manuals, running notes, latest result and empty reply space; the notes pile is sliding over the instruction sheet.](Attachments/ch07_it01_v1.png)
*One fixed bench: when the running notes grow, something else loses room.*
<!-- tapestry-visual:end id=ch07.it01.v1 -->

**What the picture maps.** The bench is the window, each zone is a share, and the growing pile is history.

**Where it breaks.** The model's bench is cleared and set again for every call. Nothing physically slides over anything either. Real overflow shows up as a rejected request or a cut-off reply.

On Anthropic's API, for example, input that alone exceeds the window returns a 400 "prompt is too long" error ([context window documentation](https://platform.claude.com/docs/en/build-with-claude/context-windows)). On Claude 4.5 models and newer, if input plus `max_tokens` exceeds the window, the request is accepted, and generation stops with `model_context_window_exceeded` if it reaches the limit. Other providers and older models can behave differently, so check yours. [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/context-windows)

#### 3. Worked example: build the budget table

An **allocation** is the number of tokens you set aside for one part of the window. Build the table in this order.

| Order | Share | Tokens | Percent | Why this number, and why now |
| --- | --- | --- | --- | --- |
| 1 | Window $W$ | 32,000 | 100% | The hard limit, so everything else must fit inside it |
| 2 | Reply reserve $R$ | 4,000 | 12.5% | Set first, because a cut-off reply cannot be safely run |
| 3 | Instructions $I$ | 2,000 | 6.25% | Measured, and needed on every call |
| 4 | Tool list $T$ | 6,000 | 18.75% | Measured: 12 tools at 500 each |
| 5 | Latest result $S$ | 4,000 | 12.5% | The **largest** result any tool can return, not the typical one |
| 6 | History $B_H$ | 16,000 | 50% | Whatever remains |

$$
B_H = W - R - I - T - S = 32000 - 4000 - 2000 - 6000 - 4000 = 16000
$$

History comes last because it is the part that grows. The other shares tell you how far it may grow.

The **overflow threshold** is this limit, $B_H$. While history stays at or below it, and the other parts stay within their shares, the call is sure to fit. Crossing it does not always cause an immediate error. It means the guarantee is gone.

To measure real sizes, use your provider's token counter. Anthropic's documentation recommends its token counting API for estimating usage before sending. [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/context-windows)

#### 4. Derive the step

Here $n$ is the model call number.

**At call 2**, the first result has just arrived and sits in the latest-result share. History holds the task (500) and the first tool call (300), so it is 800.

**At each later call**, the previous result moves into history and one new tool call is added: $1200 + 300 = 1500$.

So, from call 2 onward:

$$
H(n) = 800 + 1500\,(n-2)
$$

We want the first call where history is larger than its share:

$$
800 + 1500\,(n-2) > 16000
$$

$$
n - 2 > \frac{15200}{1500} \approx 10.13
$$

Calls are whole numbers, so $n - 2 = 11$, and **$n = 13$**.

Check both sides of the line:

| Call | History | Input with a typical 1,200 result | Room left | Status |
| --- | --- | --- | --- | --- |
| 2 | 800 | 10,000 | 22,000 | Within share |
| 12 | 15,800 | 25,000 | 7,000 | Within share |
| **13** | **17,300** | 26,500 | 5,500 | **Over share** |
| 15 | 20,300 | 29,500 | 2,500 | Less than the 4,000 reserve |
| 17 | 23,300 | 32,500 | none | Input alone is too big |

Call 13 still works with a typical result. With a 4,000-token result, its input would be 29,300, leaving only 2,700 for a 4,000-token reserve. The threshold warns you before the failure.

**The general form.** Let $U$ be the task size, $c$ the tool-call size and $r$ the typical result size. Then $H_0 = U + c$ is history at call 2, and $g = c + r$ is its growth per call. The first call over the share is:

$$
n^* = \left\lfloor \frac{B_H - H_0}{g} \right\rfloor + 3
$$

The brackets $\lfloor\ \rfloor$ mean "round down". The formula applies when $B_H \ge H_0$ and every step is the same size.

#### 5. The guard in code

The formula is a **forecast**. Real steps vary, so the harness also measures before every call.

```python
WINDOW = 32_000          # the underscore is only for readability
REPLY_RESERVE = 4_000
RESULT_SHARE = 4_000

def preflight(instructions, tools, history, result):
    history_share = (WINDOW - REPLY_RESERVE - instructions
                     - tools - RESULT_SHARE)
    if result > RESULT_SHARE:
        return "result_too_big"
    if history > history_share:
        return "history_over_share"
    return "ok"
```

```mermaid
flowchart TD
    A["Measure the four input parts"] --> B{"Latest result within its share?"}
    B -- No --> C["Replace it with a short structured error"]
    B -- Yes --> D{"History within its share?"}
    C --> D
    D -- Yes --> E["Call the model with the reply reserve"]
    D -- No --> F["End as budget-exhausted or needs-human"]
```

If the oversized result came from a **write**, the structured error must say that the write happened. Reporting it as a failure invites a duplicate write.

Record all four sizes on each model call's span, so a trace shows which part grew.

#### 6. Fitting is not the same as being used

A tempting belief is that **anything inside the window is used equally well**. The evidence says otherwise.

- Liu and colleagues found that performance on their question-answering and lookup tasks could degrade significantly when the relevant information changed position ([Lost in the Middle](https://arxiv.org/abs/2307.03172)). Models did worse when it sat in the middle than at the beginning or end. [arxiv](https://arxiv.org/abs/2307.03172v3)[labs.arxiv.org](https://ar5iv.labs.arxiv.org/html/2307.03172)
- A 2025 Chroma report testing 18 models found that they did not use their context uniformly, and became less reliable as input grew ([Context Rot](https://trychroma.com/research/context-rot)). [trychroma](https://trychroma.com/research/context-rot)

`[Inference]` These studies did not test your agent, so the size of the effect in your system is unknown until you measure it. The safe conclusions are limited:

1. The budget table prevents **overflow**. It does not guarantee that the model follows every line that fits.
2. A rule such as "refunds above ₱2,000 need approval" must be checked in code, wherever it appears in the window.
3. You may choose a working limit below the model's maximum. With $W = 24000$, the history share becomes 8,000 and the first call over it is **call 7**.

### Faded Example

A booking agent has these figures. Fill in the blanks.

| Item | Tokens |
| --- | --- |
| Window | 20,000 |
| Reply reserve | 2,000 |
| Instructions | 1,500 |
| Tool list | 3,500 |
| Latest-result share | 3,000 |
| Task | 400 |
| Each tool call | 200 |
| Each typical result | 900 |

> [!question] Complete the missing steps  
> **Given:** the fixed shares and reserve total $2000 + 1500 + 3500 + 3000 = 10000$.
>
> 1. History share $B_H =$ ______
> 2. History at call 2, $H_0 =$ ______
> 3. Growth per call, $g =$ ______
> 4. First call over the share, $n^* =$ ______
> 5. The step budget should allow at most ______ model calls, because ______

> [!check]- Answer & Why
>
> 1. $B_H = 20000 - 10000 = 10000$. History gets what the other parts leave.
> 2. $H_0 = 400 + 200 = 600$. The first result is still in the latest-result share.
> 3. $g = 200 + 900 = 1100$. One call and one older result join history each step.
> 4. $\lfloor (10000-600)/1100 \rfloor + 3 = 8 + 3 = 11$. Check: call 10 has 9,400 and call 11 has 10,500.
> 5. **10 calls**, the last call still within the share. The step budget stops a long run; the preflight check still catches unusually large steps.

### Boundary Conditions & Failure Modes

**Uneven results.** The forecast used typical results. If every result in the first example were 4,000 tokens, growth would be 4,300 per call. History would cross its share at **call 6**, not call 13. Use worst-case growth when you need a guarantee.

**Unlimited results.** If a tool has no maximum output size, you cannot justify $S$. The harness must enforce the limit before the result enters the message list.

**Parallel tool calls.** When one step returns several results, $S$ must hold their **total**.

**Fixed parts that are too large.** If $B_H < H_0$, the design does not work even at the start. For states that need only a few tools, send only those tools.

**Hidden occupants.** Reasoning text that some models produce before answering also takes space. On Anthropic's API, thinking tokens count toward the window, and some newer models keep earlier thinking blocks in later input by default. Include these in your reserve and growth figures. [platform.claude.com](https://platform.claude.com/docs/build-with-claude/context-windows)

**Prompt caching.** Reusing a stored prefix can lower cost, but cached text still occupies the window. [platform.claude.com](https://platform.claude.com/docs/build-with-claude/context-windows)

**Window budget versus run budget.** In the first example, the inputs of calls 1 through 12 add up to 201,000 tokens, although no single one exceeds 25,000. A safe window size does not mean a cheap run. Keep the run's token and cost budgets too.

**A cut-off reply.** Check the stop reason before parsing. Never execute a partial tool call, and never retry the identical request after a window overflow.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Window 50,000. Reply reserve 6,000. Instructions 3,000. Tool list 9,000. Latest-result share 8,000. Task 1,000. Each tool call 400. Each typical result 2,100.
>
> 1. Build the allocation table.
> 2. At which call does history first exceed its share?
> 3. With typical results, at which call do input plus the full reply reserve first exceed the window?

> [!check]- Answer & Why  
> **1.** Reply 6,000; instructions 3,000; tools 9,000; latest result 8,000; history $50000 - 26000 = 24000$.
>
> **2.** $H_0 = 1400$ and $g = 2500$. Then $\lfloor (24000-1400)/2500 \rfloor + 3 = 9 + 3 = 12$. Call 11 has 23,900 and call 12 has 26,400.
>
> **3.** Set $3000 + 9000 + H(n) + 2100 + 6000 > 50000$, so $H(n) > 29900$. This first happens at **call 14**, where history is 31,400.
>
> The two answers differ because question 2 protects against the largest result, while question 3 assumes a typical one.

> [!question] Transfer: parallel ordering agent  
> An inventory agent asks three suppliers for prices at once in each lookup step, then may use `place_order`.
>
> Window 40,000. Reply reserve 3,000. Instructions 2,000. Tool list 5,000. Task 600. Each step's model message is 500. Each of the three results is typically 1,500 and at most 2,000. Assume every step is a three-way lookup for this forecast.
>
> 1. Is a step budget of 10 model calls safe?
> 2. What should happen when the preflight check reports that history is over its share?
> 3. A teammate says, "Switch to a 1,000,000-token model and the order spending limit can safely live only in the instructions." Evaluate this.

> [!check]- Answer & Why  
> **1. No.** The latest-result share is $3 \times 2000 = 6000$, so $B_H = 40000 - 3000 - 2000 - 5000 - 6000 = 24000$. History starts at $600 + 500 = 1100$ and grows by $500 + 4500 = 5000$. So $n^* = \lfloor 22900/5000 \rfloor + 3 = 7$. Call 7 has 26,100. Allow at most 6 calls, or redesign the budget.
>
> **2.** Do not send that call. End as budget-exhausted or needs-human, and keep the action journal showing which orders succeeded, failed or are unknown. Restarting without it risks ordering twice.
>
> **3. Wrong.** A larger window delays overflow, but fitting does not ensure equal use of the text. `place_order` must enforce the spending limit on the server, with approval bound to the exact order where required.

### Retention Anchors

**The rule to keep true on every call:**

$$
\text{instructions} + \text{tool list} + \text{history} + \text{latest result} + \text{reply reserve} \le \text{window}
$$

**Procedure:** reserve the reply, measure the fixed parts, size the largest result, give history the remainder, then solve for the call that crosses it.

**Recalculate when you:**

- add or change a tool
- change `max_tokens` or the model
- allow parallel tool calls
- see larger results or longer replies in your traces

**Common traps:**

- Dividing the whole window by the step size
- Forgetting that the reply needs room
- Sizing the result share from a typical result
- Treating the whole-run token budget as the window limit
- Retrying an unchanged request after overflow
- Believing that text which fits will be used reliably
