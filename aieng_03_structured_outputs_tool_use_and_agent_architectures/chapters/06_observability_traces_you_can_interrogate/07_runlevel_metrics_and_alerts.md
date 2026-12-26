## Run-Level Metrics and Alerts

### Advance Organizer

You can now record one run as a trace and attribute one failure to a component. This unit closes Chapter 6 by asking about **many runs**: is the agent getting worse, and will you know before users tell you?

**Refreshers**

- **ch01.it08:** small per-step error rates compound across many steps into a much larger end-to-end failure rate.
- **ch06.it06:** failure attribution means finding the first span that broke its contract and naming the component responsible.

| New word | Plain meaning |
| --- | --- |
| Run | One attempt by the agent at one whole task |
| Metric | A number computed from recorded runs |
| Baseline | The metric's value while the system is known to be healthy |
| Window | The group of runs you compute over, such as the last 100 finished |
| Alert | A rule that notifies a person when a metric crosses a line |
| False alarm | An alert that fires while the system is healthy |

> [!question] Entry Prediction  
> A refund agent needs 8 steps, all correct. No step is retried. Each step used to be right 99% of the time and is now right 97% of the time. Does the share of fully correct runs fall by about 2, 8, or 14 percentage points? Would one test run reveal the change?

> [!check]- Answer & Why  
> About **14 points**. $0.99^8 \approx 92.3\%$ and $0.97^8 \approx 78.4\%$. A run must survive all 8 steps, so the small loss is applied 8 times.
>
> One test run would probably not reveal it: the weakened agent still succeeds about 78 times in 100.

### Concrete-to-Abstract Model

#### A run that reports success and is wrong

A customer returns one item worth 150 from an order totaling 450.

```text
run 7f3a   request R-1042
span 1-5  lookups and checks          ok
span 6    model: propose refund       ok   amount=450   <- should be 150
span 7    tool: issue_refund(450)     ok
span 8    model: "Refund completed"   ok
end state claimed by the agent: success
outside check: refund row 450, returned item 150  ->  FAIL
```

Every span says `ok`, because the arguments had the right shape and the tool worked. The run is still a failure.

So count **verified success**: an outside check, here a database query, confirms the intended end state. The agent's own "done" is only a claim.

#### Every run gets exactly one end state

At the end of each run, the harness appends one record to the log, with the trace identifier, end state, and counts.

| Run-level metric | Calculation over one window |
| --- | --- |
| **Task success rate** | verified successes ÷ all runs started |
| **Budget-exhaustion rate** | runs ending `budget_exhausted` ÷ all runs started |
| **Escalation rate** | runs ending `needs_human` ÷ all runs started |

The fourth end state is `failure`. The rule that must always hold is that **every started run is counted in exactly one end state**, so the four shares add to 100%.

Suppose 100 runs give 80 successes, 5 failures, 10 escalations, and 5 exhaustions. The success rate is 80%. If you drop the escalated and exhausted runs from the bottom of the fraction, you get $80/85 \approx 94\%$, which hides 15 unfinished tasks.

A crashed process may write no end record. Also log each run's start, so that a start with no end still counts as not successful.

#### How a bad step reaches the dashboard

```mermaid
flowchart TD
    A["Step attempt"] --> B{"What happens?"}
    B -->|"Correct"| C["Next step"]
    B -->|"Error caught by a check"| D["Retry uses step budget"]
    D --> E{"Budget left?"}
    E -->|"Yes"| A
    E -->|"No"| F["budget_exhausted"]
    B -->|"Wrong but passes checks"| G["Run continues"]
    G --> H["Outside check: failure"]
    B -->|"Outcome stays unknown"| I["needs_human"]
```

A **caught** error costs attempts first and costs success only when retries or budget run out. A **silent** error costs success directly and consumes no extra budget.

This connects ch01.it08 (compounding) with ch03.it04 (budgets). Take 8 required steps and, for the middle column, no errors caught or retried. For the right column, every error is caught and retried within 10 attempts.

| Each attempt is right | Success if errors are silent | Exhaustion if errors are caught |
| --- | --- | --- |
| 99% | 92.3% | 0.01% |
| 97% | 78.4% | 0.28% |
| 90% | 43.0% | 7.0% |

Retries protect success, but they can hide a growing problem. From 99% to 97%, exhaustion grows about 24 times and is still too rare to notice in 100 runs.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: alerts for the refund agent

An **alert threshold** is the line a metric must cross to notify someone. A usable alert states four things: metric, window, threshold, and first action.

Assumed setup:

- The agent handles 200 runs a day, spread evenly. The window is the last 100 finished runs.
- It needs 8 successful steps and has a budget of 10 attempts.
- When healthy, each attempt has a 2% chance of a caught error. Each completed step has a 0.5% chance of a silent error.
- A run that completes its steps has a 3% chance of an unresolved payment outcome, which sends it to a human.

**Step 1: find the baseline and imagine faults.** Change one chance at a time and see which numbers move. These are expected values per 100 runs.

| Situation | Success | Needs human | Failure | Exhausted | Caught errors |
| --- | --- | --- | --- | --- | --- |
| Healthy | 93.1 | 3.0 | 3.8 | 0.1 | 16 |
| A: caught errors 2% → 6% | 91.4 | 2.9 | 3.7 | 1.9 | **51** |
| B: silent errors 0.5% → 2% | **82.5** | 3.0 | **14.5** | 0.1 | 16 |
| C: unresolved outcomes 3% → 10% | **86.4** | **10.0** | 3.5 | 0.1 | 16 |

Why this matters: no single metric sees all three faults. Fault A barely moves success, and fault B leaves the retry and budget numbers untouched.

Caught errors are an **early warning**. They are counted per attempt, so they move before retries run out.

**Step 2: see how healthy windows wobble.** A healthy agent will not score exactly 93 every time. A threshold too close to 93 fires on luck.

| Alert if successes out of 100 are | Healthy windows that fire | Fault B windows that fire |
| --- | --- | --- |
| 92 or fewer | 38% | 99.8% |
| 88 or fewer | 4.3% | 95% |
| **86 or fewer** | **0.9%** | **86%** |
| 84 or fewer | 0.1% | 70% |

A strict line catches more and cries wolf more. We choose 86 here; it is a judgment about these costs, not a universal standard.

**Step 3: test the whole alert set by simulation.** This script draws 10,000 windows for each situation.

```python
import random

def one_run(caught, silent, escalate):
    steps_done, attempts, errors, wrong = 0, 0, 0, False
    while steps_done < 8 and attempts < 10:
        attempts += 1
        if random.random() < caught:
            errors += 1          # validator rejects, step is retried
            continue
        if random.random() < silent:
            wrong = True         # passes validation, but is wrong
        steps_done += 1
    if steps_done < 8:
        end = "budget_exhausted"
    elif random.random() < escalate:
        end = "needs_human"
    elif wrong:
        end = "failure"          # the outside check finds it
    else:
        end = "success"
    return {"end": end, "caught_errors": errors}

def measure(runs):
    ends = [r["end"] for r in runs]
    return {
        "success": ends.count("success"),
        "needs_human": ends.count("needs_human"),
        "exhausted": ends.count("budget_exhausted"),
        "caught_errors": sum(r["caught_errors"] for r in runs),
    }

def fired(m):                    # valid only for a full window of 100
    return {
        "success": m["success"] <= 86,
        "needs_human": m["needs_human"] >= 8,
        "exhausted": m["exhausted"] >= 2,
        "caught_errors": m["caught_errors"] >= 30,
    }

faults = {
    "healthy":        (0.02, 0.005, 0.03),
    "A more caught":  (0.06, 0.005, 0.03),
    "B more silent":  (0.02, 0.020, 0.03),
    "C lost replies": (0.02, 0.005, 0.10),
}

random.seed(7)
for name, chances in faults.items():
    hits = {"success": 0, "needs_human": 0, "exhausted": 0, "caught_errors": 0}
    for _ in range(10000):
        window = [one_run(*chances) for _ in range(100)]
        for alert, on in fired(measure(window)).items():
            hits[alert] += on
    print(name, {a: f"{h / 100:.1f}%" for a, h in hits.items()})
```

**Step 4: read the output.** Each cell is the share of windows in which that alert fired.

| Situation | Success | Needs human | Exhausted | Caught errors |
| --- | --- | --- | --- | --- |
| Healthy | 1.0% | 1.0% | 0.5% | 0.2% |
| A | 4.7% | 1.0% | 56.9% | **99.8%** |
| B | **85.7%** | 1.1% | 0.4% | 0.2% |
| C | 49.2% | **79.1%** | 0.4% | 0.2% |

For fault A, the caught-error alert is far more dependable than the exhaustion alert. Keep both: exhaustion reports unfinished tasks, while caught errors report shrinking spare capacity.

**Step 5: estimate how soon it fires.** Just after a fault starts, the window mixes old healthy runs with new faulty ones. For fault B after $k$ faulty runs, the expected success count reaches 86 when:

$$
93.1 - \frac{k}{100}(93.1 - 82.5) = 86 \quad\Rightarrow\quad k \approx 67
$$

At 200 runs a day, that is about 8 hours. The same method for caught errors in fault A, $16.3 + 0.346k = 30$, gives about 40 runs, or 4.8 hours. These are typical delays; actual alerts fire sooner or later by chance.

**Step 6: attach a first action.** Each alert should carry the metric, window, value, and several affected trace identifiers.

| Alert | First action |
| --- | --- |
| Success | Open failed traces and find the first span that broke its contract |
| Needs human | Group by escalation reason and check the payment API spans |
| Exhausted | Separate step, token, cost, and deadline budgets |
| Caught errors | Group by tool and error message |

> [!question] Faded Practice  
> A full window shows 84 successes, 9 needs-human, 6 failures, 1 exhausted, and 17 caught errors.
>
> 1. Which alerts fire, and which fault does the pattern resemble?
> 2. Under that fault, the expected needs-human count rises from 3 to 10 per 100. After how many faulty runs does it reach 8? About how long is that at 200 runs a day?

> [!check]- Answer & Why
>
> 1. Success fires ($84 \le 86$) and needs-human fires ($9 \ge 8$). The other two do not. This resembles **C**: escalations rose while caught errors stayed normal. The pattern suggests where to look; the traces must establish the cause.
> 2. $3 + 0.07k = 8$, so $k \approx 71.4$. The **72nd** faulty run crosses the line, after about **8.6 hours**. Only the faulty share of the window contributes the higher rate, so detection is not immediate.

#### Misconception repair: "One successful demo shows the agent works"

A successful demo shows that success is **possible**. It says very little about how often it happens.

| True success rate | One demo passes | 3 demos all pass | 20 demos all pass |
| --- | --- | --- | --- |
| 90% | 90% | 73% | 12% |
| 78% | 78% | 47% | 0.7% |
| 60% | 60% | 22% | under 0.01% |

These figures assume runs do not affect each other. An agent that fails 4 tasks in 10 still passes a single demo more often than not.

The repair is to run many representative tasks, verify each outcome, and keep measuring after release. Demo inputs chosen because they work tell you even less.

#### Where these alerts can mislead

- **Too few runs.** Do not apply a 100-run threshold to 12 runs. Wait for a full window.
- **No finished runs.** A stopped service produces no new rates. Add an alert for no completions when work is expected, and for starts left without an end record.
- **Checking after every run.** Neighboring windows share 99 runs, so notify once until the alert clears. The false-alarm shares above are per window, not per day.
- **Clustered failures.** An outage makes neighboring runs fail together, unlike the independent draws in this simulation.
- **Intentional changes.** A new model, prompt, tool, or task mix can change the baseline. Measure it again, and do not simply loosen a threshold to silence an alert.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> Success moved from 93 to 92 per 100. Caught errors rose from 16 to 48, and exhausted runs from 0 to 2. A teammate says, "Success is fine, so nothing is wrong." What do you conclude, and what do you do next?

> [!check]- Answer & Why  
> Something is likely wrong. Retries are absorbing many more caught errors, so most tasks still succeed. The extra attempts use spare budget and add cost. If the per-attempt error rate keeps rising, more runs will run out of budget.
>
> Group the caught errors by tool and message, open sample traces, and find the first broken contract. Success alone lags here because it records only the final result.

> [!question] Apply it to a new system  
> An agent reschedules clinic appointments, with 40 runs a day. Healthy verified success is 90%. The current alert is "success below 90% over the last 10 runs." Critique it and propose a better set.

> [!check]- Answer & Why  
> "Below 90%" of 10 runs means 8 or fewer successes. A healthy agent does this in about **26%** of windows, so the alert would often fire on luck.
>
> One defensible design uses the last 40 runs, about one day, and alerts at **31 or fewer successes**. It fires in about 1.5% of healthy windows and about 89% of windows where true success is 70%. The cost is slower detection.
>
> Add alerts for escalations, budget exhaustion, caught errors, and missing completions, each with its own baseline. Verify success by checking that exactly the intended appointment changed, with no duplicate booking. Attach trace identifiers to every alert.

### Retention Anchors

**Core primitives**

- Task success rate counts verified outcomes over all runs started.
- Exhaustion and escalation rates show runs that stopped without success, and why.
- An alert needs a metric, window, threshold, and first action.

**Causal edges**

- Silent step errors lead to lower task success.
- Caught step errors lead to more attempts, then higher cost and exhaustion.
- Unresolved outcomes lead to escalation.
- Smaller windows react faster but wobble more.

**Boundary conditions**

- One successful run cannot establish a success rate.
- A rate is only as trustworthy as its success check.
- A normal success rate does not show that the steps are healthy.
- No new data does not mean no problem.
