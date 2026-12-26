## Budgets: Steps, Tokens, Money, and Time

### Advance Organizer

**Goal.** You will compute the largest bill a loop can produce before you run it, and write code that stops the loop before it breaks a limit.

**Refreshers**

- **Model call (ch00.it04):** the model has no memory, so each call sees only the message list you send with it.
- **Infinite retry loop (ch01.it04):** a loop with no working stop condition repeats until something outside it intervenes.
- **Finite-state orchestration (ch03.it03):** your code holds the current state, and a transition table says which events may move it, including into terminal (final) states.

**Terms used here**

| Term | Meaning |
| --- | --- |
| Step | One model call, plus the tool call it asks for, if any |
| Input tokens | Tokens in everything you send the model |
| Output tokens | Tokens the model writes back |
| Micro-dollar (µ$) | One millionth of a dollar, which lets code count money in whole numbers |

**When this applies.** Use it for every model-driven loop. Fixed workflows also need deadlines and spending limits, although their number of model calls is easier to know in advance.

### A Failing Trace

A support agent must chase a late delivery. It may call a courier's API (a way for one program to ask another for data or actions). The loop is `while True`. It has an attempt cap of 3 for **invalid** replies.

```text
step  input_tokens  tool call                 observation (long courier record)
1            2,000  courier_status("A17")     ...status: pending, check later
2            3,500  courier_status("A17")     ...status: pending, check later
3            5,000  courier_status("A17")     ...status: pending, check later
4            6,500  courier_status("A17")     ...status: pending, check later
...
```

Every reply is valid JSON with a real tool and real arguments, so the attempt cap never fires.

> [!question] Entry Prediction  
> The model costs $3 per million input tokens and $15 per million output tokens (made-up prices). Each step, the model writes 500 tokens and the courier returns 1,000 tokens.
>
> A developer says: "The first call costs $0.0135. If someone kills the run after 40 steps, we lose 40 × $0.0135 = $0.54."
>
> Is the estimate right, too high, or too low? Guess the real figure.

> [!check]- Answer & Why  
> **Far too low. The real figure is $4.05, which is 7.5 times the estimate.**
>
> The first call sends 2,000 tokens. Each later call sends those again **plus** every earlier reply and observation. Call 40 sends $2000 + 39 \times 1500 = 60{,}500$ tokens. The estimate priced all 40 calls as if they were as small as call 1.

### Conceptual Why: The Bill Grows Faster Than the Step Count

The common belief is "twice the steps, twice the cost". It fails because the history is re-sent on every call.

Name two quantities:

- $c$: tokens present from the start (system message, tool descriptions, task)
- $g$: tokens each finished step adds to the history (model reply plus observation)

**Concrete**, with $c = 2000$ and $g = 1500$:

| Call | Fixed part | History part | Input this call | Input so far |
| --- | --- | --- | --- | --- |
| 1 | 2,000 | 0 × 1,500 | 2,000 | 2,000 |
| 2 | 2,000 | 1 × 1,500 | 3,500 | 5,500 |
| 3 | 2,000 | 2 × 1,500 | 5,000 | 10,500 |
| 4 | 2,000 | 3 × 1,500 | 6,500 | 17,000 |

**Picture.** Each bar is one call. The lower block stays the same size, while the upper block climbs like a staircase.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 250" width="100%" role="img" aria-label="Input tokens per call (svg_diagram): ten bars with a constant fixed block and a history block that grows by the same amount each call">  
<text x="280" y="18" text-anchor="middle" font-size="14" fill="currentColor">Input tokens per call (svg_diagram)</text>  
<g fill="`#4c78a8`">  
<rect x="40" y="180" width="36" height="20" /><rect x="90" y="180" width="36" height="20" /><rect x="140" y="180" width="36" height="20" /><rect x="190" y="180" width="36" height="20" /><rect x="240" y="180" width="36" height="20" /><rect x="290" y="180" width="36" height="20" /><rect x="340" y="180" width="36" height="20" /><rect x="390" y="180" width="36" height="20" /><rect x="440" y="180" width="36" height="20" /><rect x="490" y="180" width="36" height="20" />  
</g>  
<g fill="`#f58518`">  
<rect x="90" y="165" width="36" height="15" /><rect x="140" y="150" width="36" height="30" /><rect x="190" y="135" width="36" height="45" /><rect x="240" y="120" width="36" height="60" /><rect x="290" y="105" width="36" height="75" /><rect x="340" y="90" width="36" height="90" /><rect x="390" y="75" width="36" height="105" /><rect x="440" y="60" width="36" height="120" /><rect x="490" y="45" width="36" height="135" />  
</g>  
<g font-size="11" text-anchor="middle" fill="currentColor">  
<text x="58" y="174">2,000</text><text x="508" y="39">15,500</text>  
<text x="58" y="215">1</text><text x="108" y="215">2</text><text x="158" y="215">3</text><text x="208" y="215">4</text><text x="258" y="215">5</text><text x="308" y="215">6</text><text x="358" y="215">7</text><text x="408" y="215">8</text><text x="458" y="215">9</text><text x="508" y="215">10</text>  
</g>  
<rect x="150" y="229" width="12" height="12" fill="`#4c78a8`" /><text x="168" y="239" font-size="11" fill="currentColor">fixed start (c)</text>  
<rect x="300" y="229" width="12" height="12" fill="`#f58518`" /><text x="318" y="239" font-size="11" fill="currentColor">re-sent history</text>  
</svg>

### Deriving the Total, Term by Term

Add the input of calls 1 through $n$:

$$
I(n) = c + (c + g) + (c + 2g) + \dots + (c + (n-1)g)
$$

Collect the $c$ terms (there are $n$ of them) and the $g$ terms:

$$
I(n) = nc + g\,(0 + 1 + 2 + \dots + (n-1))
$$

To add $0$ through $9$, pair the ends: $(0+9), (1+8), (2+7), (3+6), (4+5)$. That is 5 pairs of 9, or 45. In general there are $\frac{n}{2}$ pairs of size $(n-1)$:

$$
I(n) = nc + g\,\frac{n(n-1)}{2}
$$

The second term contains $n \times n$. This is why cost does **not** grow in simple proportion to steps.

**Making it a worst case.** You need two caps that code enforces:

- $m$: the maximum output tokens, sent with every request
- $r$: the maximum size of anything else appended in a step (observation or error message), cut to size by your code

Then $g = m + r$ at most. Without $r$, one huge observation can make $g$ anything, and no worst-case bill exists. With prices $p_{in}$ and $p_{out}$ per token:

$$
\text{Bill}_{max} = I(n)\,p_{in} + n\,m\,p_{out}
$$

For $c=2000$, $m=500$, $r=1000$:

| Steps $n$ | Input tokens | Output tokens | Worst bill | Compared with half as many steps |
| --- | --- | --- | --- | --- |
| 5 | 25,000 | 2,500 | $0.1125 |  |
| 10 | 87,500 | 5,000 | $0.3375 | 3.0 × |
| 20 | 325,000 | 10,000 | $1.125 | 3.3 × |
| 40 | 1,250,000 | 20,000 | $4.05 | 3.6 × |

As runs get longer, doubling the steps comes close to **quadrupling** the bill. A shorter history also limits context-window rot (ch01.it07), though a run inside its budget can still suffer from it.

### The Four Controls

| Control | What it limits | Checked before |
| --- | --- | --- |
| **Step budget** | Number of model calls in the whole run | Each model call |
| **Token and cost budget** | Total tokens and total money | Each model call, counting that call's worst case |
| **Wall-clock deadline** | Real elapsed time, as read from a clock on the wall | Each model call and each tool call |
| **Budget-exhausted terminal state** | What happens when a limit would be broken | Entered instead of the call |

**Step budget versus attempt cap.** An attempt cap limits retries of one failing thing. A step budget limits everything, including runs where each reply looks fine.

**Reserve before you spend.** After a call, the money is gone. So ask "could the next call take me over?", not "am I over yet?".

**Deadline versus timeout.** A timeout limits one call. Ten steps, each allowed 30 s for the model and 20 s for a tool, could take 500 s. A deadline of 120 s bounds the run, so each call gets a timeout no longer than the time left.

**Code enforces, not the prompt.** "Use at most 10 steps" in a system message is a request to a next-token chooser. A counter in your harness is a limit.

```mermaid
flowchart TD
    A["Start"] --> B{"Does the next model call fit steps, tokens, cost, deadline?"}
    B -- "no" --> X["budget_exhausted"]
    B -- "yes" --> C["Call model, then charge usage"]
    C --> D{"Parse and validate"}
    D -- "invalid: append error" --> B
    D -- "finish" --> S["success"]
    D -- "ask_human" --> H["needs_human"]
    D -- "tool call" --> E{"Enough time for this tool?"}
    E -- "no" --> X
    E -- "yes" --> F["Run tool"]
    F -- "write outcome unknown" --> H
    F -- "observation, cut to size" --> B
```

### Worked Example: A Bounded Loop

**Chosen limits:** 10 steps, 90,000 input tokens, $0.34, 120 seconds. The first three sit just above the 10-step worst case computed above (87,500 tokens, $0.3375), so a normal run is not cut off early.

**Part 1: the check and the meter**

```python
import json, time

PRICE_IN, PRICE_OUT = 3, 15          # µ$ per token (= $ per million; made-up)
LIMITS = {"steps": 10, "input_tokens": 90_000, "cost": 340_000, "seconds": 120}
MAX_OUTPUT, MAX_OBS = 500, 1_000     # m and r, in tokens
MODEL_TIMEOUT, TOOL_TIMEOUT = 30, 20

def exceeded(used, next_input, time_left):
    """Name the first limit the NEXT model call could break, else None."""
    worst_cost = next_input * PRICE_IN + MAX_OUTPUT * PRICE_OUT  # assume max output
    if used["steps"] + 1 > LIMITS["steps"]:
        return "steps"
    if used["input_tokens"] + next_input > LIMITS["input_tokens"]:
        return "input_tokens"
    if used["cost"] + worst_cost > LIMITS["cost"]:
        return "cost"
    if time_left <= 0:
        return "deadline"
    return None

def charge(used, tokens_in, tokens_out):
    used["input_tokens"] += tokens_in
    used["output_tokens"] += tokens_out
    used["cost"] += tokens_in * PRICE_IN + tokens_out * PRICE_OUT
```

**Part 2: reading the reply**

```python
def parse_and_validate(reply, tools):
    """Short stand-in for your full schema validator."""
    if reply["stop_reason"] == "max_tokens":
        return {"ok": False, "error": "reply was cut off"}
    try:
        data = json.loads(reply["text"])
    except json.JSONDecodeError:
        return {"ok": False, "error": "reply was not JSON"}
    if isinstance(data, dict):
        if data.get("action") in ("finish", "ask_human"):
            return {"ok": True, "action": data}
        if (data.get("action") == "call_tool"
                and isinstance(data.get("tool"), str) and data["tool"] in tools
                and isinstance(data.get("args"), dict)):
            return {"ok": True, "action": data}
    return {"ok": False, "error": "unknown action, tool, or args"}
```

**Part 3: the loop**

`call_model`, `count_tokens` (measures a message list) and `clip` (cuts text to a token limit) are passed in, so you can test with fakes.

```python
def run(messages, call_model, count_tokens, clip, tools, write_tools):
    used = {"steps": 0, "input_tokens": 0, "output_tokens": 0, "cost": 0}
    writes = []                                    # what changed in the world
    # monotonic() only moves forward, even if someone resets the system clock
    deadline = time.monotonic() + LIMITS["seconds"]

    def stop(state, reason):                       # one record for every ending
        return {"state": state, "reason": reason, "used": used, "writes": writes}

    while True:
        next_input = count_tokens(messages)        # 1. measure
        time_left = deadline - time.monotonic()
        limit = exceeded(used, next_input, time_left)
        if limit:                                  # 2. check BEFORE spending
            return stop("budget_exhausted", limit)

        used["steps"] += 1                         # 3. failed calls count too
        try:
            reply = call_model(messages, max_tokens=MAX_OUTPUT,
                               timeout=min(MODEL_TIMEOUT, time_left))
        except (TimeoutError, ConnectionError):
            charge(used, next_input, MAX_OUTPUT)   # usage unknown: assume worst
            continue                               # loops back through the check
        charge(used, reply["input_tokens"], reply["output_tokens"])
        print("step", used["steps"], "in", reply["input_tokens"], "cost", used["cost"])
        messages.append({"role": "assistant", "content": reply["text"]})

        result = parse_and_validate(reply, tools)
        if not result["ok"]:                       # feed the error back
            messages.append({"role": "user", "content": result["error"]})
            continue
        action = result["action"]
        if action["action"] == "finish":
            return stop("success", "model finished")
        if action["action"] == "ask_human":
            return stop("needs_human", "model asked")

        name, args = action["tool"], action["args"]
        is_write = name in write_tools
        time_left = deadline - time.monotonic()    # the model call used time
        needed = TOOL_TIMEOUT if is_write else 1   # a write needs its full window
        if time_left < needed:
            return stop("budget_exhausted", "deadline")
        try:
            observation = tools[name](args, timeout=min(TOOL_TIMEOUT, time_left))
        except (TimeoutError, ConnectionError):
            if is_write:                           # lost reply: did it happen?
                writes.append((name, args, "UNKNOWN"))
                return stop("needs_human", "write outcome unknown")
            observation = "error: read tool did not answer"
        else:
            if is_write:
                writes.append((name, args, "confirmed"))
        messages.append({"role": "user", "content": clip(str(observation), MAX_OBS)})
```

**Running it against the stuck courier**

```python
def count_tokens(messages):   # fake: 2,000 fixed + 1,500 per finished step
    return 2000 + 1500 * ((len(messages) - 2) // 2)

def stuck_model(messages, max_tokens, timeout):
    text = '{"action":"call_tool","tool":"courier_status","args":{"order_id":"A17"}}'
    return {"text": text, "stop_reason": "end",
            "input_tokens": count_tokens(messages), "output_tokens": max_tokens}

tools = {"courier_status": lambda args, timeout: "status: pending, check later"}
start = [{"role": "system", "content": "..."},
         {"role": "user", "content": "Order A17 is late."}]
print(run(start, stuck_model, count_tokens, lambda t, n: t[:n], tools, set()))
```

The run prints ten step lines, the last being `step 10 in 15500 cost 337500`, and returns:

```text
{'state': 'budget_exhausted', 'reason': 'steps',
 'used': {'steps': 10, 'input_tokens': 87500, 'output_tokens': 5000, 'cost': 337500},
 'writes': []}
```

The meter matches the formula exactly. The agent is still stuck, but the damage now has a known ceiling.

**Why the terminal state is separate**

| Terminal state | Meaning | Typical next action |
| --- | --- | --- |
| `success` | The model reported completion through a valid action | Accept, after your usual business checks |
| `needs_human` | A person must decide or confirm | Put in a review queue |
| `budget_exhausted` | The run was cut off with the task unfinished | Read `reason` and `writes` before any restart |

Calling a cut-off run `success` hides unfinished work. Restarting it blindly can repeat writes already made.

### Faded Example

An invoice-correction agent has $c = 3000$, $m = 400$, $r = 600$, and at most $n = 8$ steps. Prices are 2 µ$ per input token and 10 µ$ per output token.

> [!question] Fill the five blanks
>
> 1. Input tokens for call $k$: $3000 + ___$
> 2. Total input over 8 calls: $\_\_\_$
> 3. Worst-case bill: $\_\_\_$ µ$
> 4. The pre-call cost check:
>
> 
>
```python
if used["cost"] + ______________________ > LIMITS["cost"]:
    return "cost"
```
>
> 5. The deadline is 90 s and 82 s have passed. The model asks for a write tool whose timeout is 15 s. What should the code do?

> [!check]- Answer & Why
>
> 1. $(k-1) \times 1000$. Here $g = m + r = 1000$, and call $k$ follows $k-1$ finished steps.
> 2. $8 \times 3000 + 1000 \times \frac{8 \times 7}{2} = 24{,}000 + 28{,}000 = 52{,}000$.
> 3. $52{,}000 \times 2 + 8 \times 400 \times 10 = 104{,}000 + 32{,}000 = 136{,}000$ µ$, or $0.136.
> 4. `next_input * PRICE_IN + MAX_OUTPUT * PRICE_OUT`. The real output length is unknown before the call, so reserve the maximum.
> 5. Do not start the write. Only 8 s remain, less than its 15 s window. End in `budget_exhausted` with reason `deadline`. A write cut off midway may or may not have happened, which is worse than one never sent.

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| Observations are not cut to size | $g$ has no upper limit, so the worst-case formula is void | Enforce $r$ in code and mark cut text as cut |
| Code drops or shortens old messages | The closed formula no longer describes the run | Add up the measured input of each call, as `charge` does |
| Provider discounts re-sent text (prompt caching) | Full price may overstate the bill, and some providers charge extra to store the text | Check the price list and reserve with the highest rate that can apply. Token count still grows the same way |
| Your token count is only an estimate | A call may cost slightly more than reserved | Keep a safety margin and record the usage the provider reports |
| A client library retries on its own | Extra attempts use time and possibly money without using a step | Turn automatic retries off, or count each attempt |
| A library timeout measures silence, not total time | A slow trickle of data can outlast the deadline | Check what the timeout means and add a total limit if needed |
| Context window is smaller than the budget allows | A late call is rejected | Also check `next_input + MAX_OUTPUT` against the window |
| Many runs start at once | Each run is bounded, but their sum is not | Add an account-wide or daily cap. At $0.3375 each, 10,000 runs cost $3,375 |

**A budget limits damage; it does not diagnose.** The stuck courier run still paid for ten identical checks. Noticing sooner that a run is going nowhere needs its own check.

**Long loops also lose reliability.** Every extra step is another chance to fail, so a bigger budget buys more attempts and more exposure. If the steps are known in advance, a code-defined workflow gives you a smaller, predictable number of model calls.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: size a budget  
> A permit-notification agent has $c = 4000$, $m = 300$, $r = 700$. Prices are 3 µ$ per input token and 15 µ$ per output token. The cost limit is $0.50.
>
> 1. What is the worst-case bill for 12 steps?
> 2. What is the largest step budget whose worst case fits in $0.50?
> 3. The team insists on 14 steps with $m = 300$. What is the largest whole-number $r$ that fits?

> [!check]- Answer & Why  
> **1.** $g = 1000$. Input is $48{,}000 + 1000 \times 66 = 114{,}000$ tokens. The bill is $114{,}000 \times 3 + 12 \times 300 \times 15 = 396{,}000$ µ$, or **$0.396**.
>
> **2. 13 steps.** Try values: 13 steps cost $448{,}500$ µ$, while 14 steps cost $504{,}000$ µ$. Two extra steps beyond 12 add over 10 cents because late calls are the largest.
>
> **3.** Leave $g$ unknown. Input is $14 \times 4000 + 91g$. The bill is
>
> $$
> 3(56{,}000 + 91g) + 63{,}000 = 231{,}000 + 273g \le 500{,}000
> $$
>
> so $g \le 985.3$. Since $g = 300 + r$, the largest is **$r = 685$**. Once $n$ is fixed, the bill is linear in $g$, so you can trade observation size for steps.

> [!question] Transfer: review this code  
> A colleague says this loop is "bounded to 10 steps, so it is safe". It updates refund records. Find at least four problems.
>
> 
>
```python
for step in range(10):
    reply = call_model(messages)
    action = json.loads(reply["text"])
    if action["action"] == "finish":
        break
    result = tools[action["tool"]](action["args"])
    messages.append({"role": "assistant", "content": reply["text"]})
    messages.append({"role": "user", "content": str(result)})
return {"state": "success"}
```

> [!check]- Answer & Why
>
> 1. **Exhaustion is reported as success.** After ten steps the loop falls through to the same `return` as a finished run.
> 2. **No worst-case bill.** Neither output nor observation size is capped, so 10 steps can cost any amount up to whatever the provider rejects.
> 3. **No deadline and no timeouts.** One call can hang, and a step count cannot interrupt it.
> 4. **No token or cost check.** Ten small steps and ten huge steps are treated alike.
> 5. **No record of writes.** After a failure, nobody can tell which refunds changed.
> 6. **No parse or validation handling.** Bad JSON crashes the run, possibly after an earlier write.
>
> The lesson to carry over: a step count bounds **how many**, not **how large**, **how long**, or **what was changed**.

### Retention Anchors

**Decision triggers**

- You write `while` around a model call: add all limits and a `budget_exhausted` ending.
- You add a tool that returns long text: set $r$ and recompute the bill.
- You raise the step budget: recompute with $n(n-1)/2$, not by scaling the old figure.
- A write tool is next and time is short: do not start it.

**Invariants**

- Input total is $nc + g\frac{n(n-1)}{2}$ when history only grows by $g$ per step.
- Check before the call; charge after it; charge the worst case if usage is unknown.
- Every ending names its state, reason, usage, and writes.

**Error traps**

- Multiplying the first call's cost by the number of steps
- Treating an attempt cap as a step budget
- Treating per-call timeouts as a run deadline
- Writing limits in the prompt instead of in code
- Letting a cut-off run look like a finished one
