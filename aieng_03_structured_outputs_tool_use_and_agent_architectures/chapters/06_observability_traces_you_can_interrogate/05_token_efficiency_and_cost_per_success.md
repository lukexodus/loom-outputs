## Token Efficiency and Cost per Success

### Advance Organizer

**Goal.** Given the traces of an agent, you will:

1. count what each step sent and received,
2. find the largest source of repeated text, and
3. compute what one *successful* task really costs.

**What you already have.** Step, token and money budgets put a ceiling on what one run may spend. Your instrumented harness records a span with token counts for every model call. Now you use those records to ask what the spending bought.

**Terms used here:**

| Term | Plain meaning |
| --- | --- |
| **Run** | One attempt at one task, from the first model call to a terminal state |
| **Input tokens** | Everything sent to the model on one call: system prompt, tool list, and messages so far |
| **Output tokens** | Everything the model writes on that call, including tool calls |
| **Successful run** | A run whose result passed an outside check, such as a database query. The model saying "done" does not count. |

**When to use this procedure:** when a bill is higher than expected, before switching models or designs, and after any change to prompts, tools, or control flow.

### Entry Prediction

A refund agent uses a small model. One of its runs ended like this:

```text
run r-0412   end state: step budget exhausted
call 1    get_order(order_id="A19")        ok
call 2    issue_refund(amount="49.00")     error: amount must be a number
call 3    issue_refund(amount="49.00")     error: amount must be a number
  ...     (same call, same error)
call 20   issue_refund(amount="49.00")     error: amount must be a number
```

Call 1 sent 2,200 input tokens and call 2 sent 2,900. Each failed attempt then adds 200 tokens to the history (100 for the model's tool call, 100 for the error).

> [!question] Predict before reading on
>
> 1. How many input tokens does call 20 send? Is the whole run closer to 20,000 or 90,000 input tokens?
> 2. What does this run add to total spend, and to the number of successes?
> 3. A teammate says: "This model is one fifth the price per token, so our agent is five times cheaper." What could make that false?

> [!check]- Answer & Why
>
> 1. Call 20 sends $2{,}900 + 18 \times 200 = 6{,}500$ tokens. The whole run sends **91,500** input tokens: 2,200 for call 1, plus 19 calls averaging 4,700. The request is re-sent in full each time, so a loop gets more expensive on every turn.
> 2. It adds real money to spend and **zero** successes.
> 3. A cheaper model may fail more often or take more steps. You pay for those runs too. The harness is also at fault here: repeated action detection should have stopped this run long before call 20.

### Conceptual Why + Worked Example

#### Why tokens pile up

The message list is the model's only input. The model does not remember call 1 when you make call 2, so your harness sends everything again. Text added early in a run is therefore paid for many times.

Here is a **successful** refund run, `r-0398`, on a larger model.

#### Step 1: List input and output tokens by step

| Call | Model's action | Added to the request since the previous call | Input | Output |
| --- | --- | --- | --- | --- |
| 1 | `get_order` | system prompt 800, tool list 1,200, user request 200 | 2,200 | 100 |
| 2 | `get_refund_policy` | last reply 100, order record 600 | 2,900 | 100 |
| 3 | `issue_refund` | last reply 100, policy text 3,000 | 6,000 | 100 |
| 4 | `update_order` | last reply 100, refund receipt 200 | 6,300 | 100 |
| 5 | final answer | last reply 100, update result 100 | 6,500 | 200 |
| **Total** |  |  | **23,900** | **600** |

*Why per step?* A single total tells you the run was expensive. The per-step list shows **where** the request grew: call 3, when the policy text arrived.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 270" role="img" aria-label="Stacked bars for five model calls showing that re-sent tokens make up most of the later requests">  
<title>(svg_diagram) Re-sent and new input tokens in each of five calls</title>  
<rect x="40" y="10" width="12" height="12" fill="`#8a94a6`" />  
<text x="58" y="20" font-size="12" fill="currentColor">sent before</text>  
<rect x="150" y="10" width="12" height="12" fill="`#e08a2e`" />  
<text x="168" y="20" font-size="12" fill="currentColor">new on this call</text>  
<rect x="40" y="174" width="50" height="66" fill="`#e08a2e`" />  
<rect x="115" y="174" width="50" height="66" fill="`#8a94a6`" />  
<rect x="115" y="153" width="50" height="21" fill="`#e08a2e`" />  
<rect x="190" y="153" width="50" height="87" fill="`#8a94a6`" />  
<rect x="190" y="60" width="50" height="93" fill="`#e08a2e`" />  
<rect x="265" y="60" width="50" height="180" fill="`#8a94a6`" />  
<rect x="265" y="51" width="50" height="9" fill="`#e08a2e`" />  
<rect x="340" y="51" width="50" height="189" fill="`#8a94a6`" />  
<rect x="340" y="45" width="50" height="6" fill="`#e08a2e`" />  
<line x1="30" y1="240" x2="400" y2="240" stroke="currentColor" />  
<g font-size="12" text-anchor="middle" fill="currentColor">  
<text x="65" y="168">2,200</text>  
<text x="140" y="147">2,900</text>  
<text x="215" y="54">6,000</text>  
<text x="290" y="45">6,300</text>  
<text x="365" y="39">6,500</text>  
<text x="65" y="258">call 1</text>  
<text x="140" y="258">call 2</text>  
<text x="215" y="258">call 3</text>  
<text x="290" y="258">call 4</text>  
<text x="365" y="258">call 5</text>  
</g>  
</svg>

#### Step 2: Compute the share of re-sent history

The **re-sent share** is the fraction of all input tokens that had already been sent on an earlier call of the same run. "History" here includes the system prompt and tool list.

If your harness only ever *appends* to the message list, the last request contains each piece of text exactly once. So:

$$
\text{re-sent share} = \frac{\text{total input} - \text{last call's input}}{\text{total input}} = \frac{23{,}900 - 6{,}500}{23{,}900} = \frac{17{,}400}{23{,}900} \approx 73\%
$$

*Why it matters:* only 6,500 distinct input tokens existed, but you sent 23,900.

#### Step 3: Locate the largest source of repeats

Take a block of $s$ tokens, first sent on call $j$, in a run of $n$ calls. It is **repeated** $n - j$ times:

$$
\text{repeated tokens} = s \times (n - j)
$$

| Block | Size $s$ | First call $j$ | Repeated tokens ($n = 5$) |
| --- | --- | --- | --- |
| **Policy text** | 3,000 | 3 | **6,000** |
| Tool list | 1,200 | 1 | 4,800 |
| System prompt | 800 | 1 | 3,200 |
| Order record | 600 | 2 | 1,800 |
| User request | 200 | 1 | 800 |
| All replies and small results | 700 total | 2 to 5 | 800 |
| **Total** |  |  | **17,400** |

The total matches Step 2, which checks your arithmetic. The policy text is the largest source.

*Why size alone is not enough:* arrival time matters. Had the policy arrived on call 4, it would have repeated only 3,000 tokens, less than the much smaller tool list.

#### Step 4: Price the run

These prices are **made up** for easy arithmetic: $2.00 per million input tokens and $10.00 per million output tokens. Output usually costs several times more per token than input.

$$
\frac{23{,}900 \times 2 + 600 \times 10}{1{,}000{,}000} = \$0.0538
$$

#### Step 5: Account for the prompt cache

A **prefix** is the unchanged stretch at the beginning of a request. With **prompt caching**, the model provider keeps its processing of a prefix and charges less when a later request starts the same way. The whole prefix has to match; after an earlier change, the rest no longer matches the stored entry. [developers.openai.com](https://developers.openai.com/docs/guides/prompt-caching)

Assume a cached token costs $0.20 per million, storing it costs nothing extra, and every previously sent token is found in the cache. Then 17,400 tokens are cached and 6,500 are fresh:

$$
\frac{6{,}500 \times 2 + 17{,}400 \times 0.20 + 600 \times 10}{1{,}000{,}000} = \$0.0225
$$

Now a failing trace. Someone adds the time to the first line of the system prompt, which this provider places at the start of the request:

```text
call 1   system: "Time now: 14:03:07. You handle refunds..."   cached: 0
call 2   system: "Time now: 14:03:09. You handle refunds..."   cached: 0
call 3   system: "Time now: 14:03:15. You handle refunds..."   cached: 0
```

No error appears, but the bill returns to the uncached price. Changing text belongs **after** stable text, and earlier messages should stay exactly as sent.

The same applies to your tool list. If your host builds it from MCP `tools/list` entries, keep the order identical on every call. The MCP specification dated 2026-07-28 says servers SHOULD return tools in a deterministic order, partly to help prompt caching. The list's `ttlMs` value is something else: a freshness hint that lets clients cache the response, not a setting for the model provider's cache. [modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/changelog.md)[modelcontextprotocol](https://modelcontextprotocol.io/specification/2026-07-28/changelog)

**Real providers differ.** As of December 2026, Anthropic's pricing has cache reads at 0.1 times the base input price and 5-minute cache writes at 1.25 times, with lower read rates on some newer models. Usage fields also differ: Anthropic's `input_tokens` excludes tokens read from or written to the cache, while some other APIs report a total that includes them. Check your provider's documentation before adding these numbers. [prompt caching +3](https://docs.claude.com/en/docs/build-with-claude/prompt-caching)

#### Step 6: Divide total spend by successes

$$
\text{cost per successful task} = \frac{\text{total spend on all runs}}{\text{number of successful runs}}
$$

The top of the fraction includes failed runs, retries, and checking calls. The bottom counts only verified successes.

Compare two models on the same 100 refund requests, without caching. "L" is the larger model. "S" costs one fifth as much per token.

|  | S | L |
| --- | --- | --- |
| Successful runs × cost each | 40 × $0.011 = $0.44 | 95 × $0.054 = $5.13 |
| Failed runs × cost each | 60 × $0.041 = $2.46 (loops like `r-0412`) | 5 × $0.060 = $0.30 |
| Total spend | $2.90 | $5.43 |
| **Cost per success** | **$0.0725** | **$0.0572** |

S has the cheaper call and even the smaller total bill. Yet each completed refund costs more with S, and 60 customers still have no refund.

**The ranking can change**, so measure after each change:

| Scenario | S per success | L per success |
| --- | --- | --- |
| As above | $0.0725 | $0.0572 |
| Repeat detector stops S's failures at call 4 ($0.0054 each) | $0.0191 | $0.0572 |
| Same, plus $1.50 of staff time for each failure | $2.27 | $0.136 |

The "cheapest call" tells you none of this. You need the number of failures, what each failure spends, and what happens afterward.

#### The procedure in code

```python
# Dollars per million tokens (made-up prices, no cache-write fee)
PRICE = {"fresh": 2.00, "cached": 0.20, "output": 10.00}

def call_cost(span):
    # Here "input_tokens" means ALL input, cached tokens included.
    fresh = span["input_tokens"] - span["cached_tokens"]
    total = (fresh * PRICE["fresh"]
             + span["cached_tokens"] * PRICE["cached"]
             + span["output_tokens"] * PRICE["output"])
    return total / 1_000_000

def resent_share(run_spans):
    # Model calls of ONE run, in order, with append-only history.
    total = sum(s["input_tokens"] for s in run_spans)
    if total == 0:
        return 0.0
    return (total - run_spans[-1]["input_tokens"]) / total

def cost_per_success(all_spans, verified_ids):
    # all_spans: every model call of every run, failures included.
    spend = sum(call_cost(s) for s in all_spans)
    # A "set" holds each value once; & keeps values found in both sets.
    run_ids = {s["run_id"] for s in all_spans}
    wins = len(run_ids & set(verified_ids))
    if wins == 0:
        return None   # no successes, so there is no cost per success
    return spend / wins
```

```mermaid
flowchart TD
    A["Spans: input, cached, output tokens"] --> B["Price every call"]
    B --> C["Total spend across ALL runs"]
    D["Outside check of database and payment records"] --> E["Count successful runs"]
    C --> F["Cost per success = spend / successes"]
    E --> F
    A --> G["Repeated tokens per block: s x (n - j)"]
    G --> H["Change the largest source"]
    H --> I["Re-run the same requests"]
    I --> A
```

### Faded Example

A delivery agent reschedules a shipment. Its history is append-only.

Starting blocks: system prompt 500, tool list 2,500 (14 tools), user request 200.

| Call | Action | Added since previous call | Input | Output |
| --- | --- | --- | --- | --- |
| 1 | `get_shipment` | starting blocks | 3,200 | 100 |
| 2 | `get_delivery_slots` | reply 100, shipment record 400 | 3,700 | 100 |
| 3 | `book_slot` | reply 100, slot list 1,600 | 5,400 | 100 |
| 4 | final answer | reply 100, booking receipt 100 | ____ | 200 |

> [!question] Fill in the missing steps
>
> 1. What is call 4's input?
> 2. What are the total input, the re-sent tokens, and the re-sent share?
> 3. Compute $s \times (n - j)$ for the tool list and the slot list. What is the largest source?
> 4. Using the made-up prices with caching as in Step 5, what does this run cost?
> 5. In 50 runs, 40 succeed at $0.019 each and 10 fail at $0.060 each. What is the cost per success?

> [!check]- Answer & Why
>
> 1. $5{,}400 + 100 + 100 = 5{,}600$. Each request is the previous one plus what was appended.
> 2. Total input is 17,900. Re-sent is $17{,}900 - 5{,}600 = 12{,}300$, about **69%**.
> 3. Tool list: $2{,}500 \times 3 = 7{,}500$. Slot list: $1{,}600 \times 1 = 1{,}600$. The **tool list** is the largest source, because it is large and present from call 1.
> 4. $(5{,}600 \times 2 + 12{,}300 \times 0.20 + 500 \times 10) / 1{,}000{,}000 \approx \$0.0187$.
> 5. Spend is $40 \times 0.019 + 10 \times 0.060 = 0.76 + 0.60 = \$1.36$. Divide by **40**, not 50, giving **$0.034**. The 10 failures are 20% of runs but about 44% of spend.

### Boundary Conditions & Failure Modes

#### A smaller request can cost more

In the delivery run, the tool list is the obvious target. Suppose each state gets its own 600-token tool set, so the list differs on every call and sits at the start of each request.

| Design | Total input | Cached | Run cost with caching | Run cost without caching |
| --- | --- | --- | --- | --- |
| One fixed 2,500-token list | 17,900 | 12,300 | $0.0187 | $0.0408 |
| Changing 600-token lists | 10,300 | 0 | $0.0256 | $0.0256 |

Smaller tool sets win without caching and lose with it in this example. They may also change how often the agent picks the right tool, so measure successes as well.

#### Where the shortcuts break

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Harness removes or edits earlier messages | "Total minus last input" is no longer correct | Compare requests block by block |
| Parallel branches | Each branch has its own message list | Analyze each list separately, then add all spend |
| Long pause, such as waiting for approval | The cache entry may expire. Anthropic's default lifetime is 5 minutes. | Read actual cached counts from spans |
| Short requests | Providers set a minimum cacheable length; for OpenAI's GPT-5.6 and later it is 1,024 tokens | Do not assume a discount |
| Few or zero successes | The number swings widely or cannot be computed | Report the counts next to the cost |
| Two designs tested on different requests | Easier requests look like a cheaper design | Use the same requests for both [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)[developers.openai.com](https://developers.openai.com/api/docs/guides/prompt-caching?site_locale=en) |

#### Extra calls are not free checks

A "review your own answer" call, or a second agent role-playing as a critic, sends more tokens. Without outside evidence, such a review does not reliably correct errors. Splitting one agent into several also repeats context at each handoff. Keep an extra call only if measurement shows it pays for itself.

Likewise, an open loop is not automatically better or cheaper than a code-defined workflow. When the path is known, a workflow can avoid extra model decisions and give each stage only what it needs.

#### Cost does not measure harm

A run that issues a refund twice and reports success is a **failure**. Never remove validation, permission checks, or idempotency protection to improve a cost figure.

### Exit Check (Unassisted Problem & Transfer)

**Problem.** An agent pays supplier invoices. Its history is append-only. Call 1 sends a system prompt (600), a tool list (900), and a request (100).

| Call | Action | Added since previous call | Input | Output |
| --- | --- | --- | --- | --- |
| 1 | `get_invoice` | starting blocks | 1,600 | 50 |
| 2 | `get_purchase_order` | reply 50, invoice record 2,400 | 4,050 | 50 |
| 3 | `schedule_payment` | reply 50, purchase order 500 | 4,600 | 50 |
| 4 | final answer | reply 50, payment receipt 50 | 4,700 | 150 |

Across 200 runs:

- 170 paid correctly, at $0.0145 each.
- 24 hit the step budget, at $0.050 each.
- 6 reported "paid", but bank records show two payments. Each cost $0.0145.

> [!question] Unassisted problem  
> Find (a) the re-sent share, (b) the largest source of repeated tokens, (c) the cost of the run in the table with caching at the made-up prices, and (d) the cost per success over 200 runs.

> [!check]- Answer & Why  
> **(a)** Total input is 14,950. Re-sent is $14{,}950 - 4{,}700 = 10{,}250$, about **69%**.
>
> **(b)** The **invoice record**: $2{,}400 \times 2 = 4{,}800$. The tool list gives $900 \times 3 = 2{,}700$.
>
> **(c)** $(4{,}700 \times 2 + 10{,}250 \times 0.20 + 300 \times 10) / 1{,}000{,}000 \approx \$0.0145$.
>
> **(d)** Spend is $170 \times 0.0145 + 24 \times 0.050 + 6 \times 0.0145 = \$3.752$. Divide by 170 to get about **$0.0221**.
>
> Dividing by 176 would trust the agent's own report and count double payments as wins. Those 6 runs also need urgent repair: recover the extra money and protect the payment write with an idempotency key.

**Transfer.** The team now makes two changes to this invoice agent.

- **Change A:** The system prompt, at the start of every request, now begins with the current time to the second. Assume the time differs on every call.
- **Change B:** A separate "reviewer agent" reads the whole 4,850-token transcript after each final answer. It has its own 900-token system prompt, writes 200 tokens, and has no tools. It gets no cache discount. A trial shows that verified successes stay at 170.

> [!question] Novel case
>
> 1. What does the run in the table now cost under Change A alone? How would you fix it?
> 2. With Change A fixed, what is the cost per success with Change B? What would you build instead?

> [!check]- Answer & Why  
> **1.** Nothing is cached: $(14{,}950 \times 2 + 300 \times 10) / 1{,}000{,}000 = \$0.0329$, about **2.3 times** the earlier cost. Remove the time from the start. If the agent needs it, append it in a new message at the end and leave that message unchanged afterward.
>
> **2.** One review costs $((900 + 4{,}850) \times 2 + 200 \times 10) / 1{,}000{,}000 = \$0.0135$, nearly as much as the whole original run. It runs on the 176 runs that reached a final answer, adding about $2.376. The new cost per success is $(3.752 + 2.376) / 170 \approx \mathbf{\$0.036}$, up from $0.022.
>
> Instead, add a verification state in code that queries the payment records. This uses outside evidence and no model tokens. It *detects* duplicates; idempotent writes are what *prevent* them.

### Retention Anchors

**Decision triggers**

- "Our bill is high": list tokens by step, then rank blocks by $s \times (n - j)$.
- "Let's use a cheaper model": compare cost per success on the same requests.
- "Cached tokens are zero": look for the first thing that changes near the start of the request.
- "Let's add a reviewer": ask what outside evidence it has and whether successes rise.

**Invariants**

- Spend includes every run. The success count includes only verified successes.
- With append-only history, re-sent tokens equal total input minus the last input.
- A cache discount depends on an unchanged prefix, and you confirm it from recorded usage.

**Error traps**

- Treating price per token or price per call as price per completed task.
- Dropping failed runs from total spend.
- Counting the model's "done" as success.
- Choosing the biggest block without counting how often it repeats.
- Shrinking a request in a way that breaks the cache, without pricing both designs.
