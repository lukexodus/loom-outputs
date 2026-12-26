## Setting a Target: What Each Extra Nine Costs

### Advance Organizer

In the previous unit (*Choosing Indicators from User Journeys*) you decided **what to measure**: a service level indicator (SLI), which is good events divided by valid events on something a user is trying to do.

This unit decides **how good that number has to be**. The next unit asks whether the services yours depends on allow you to reach it.

The problem is that "as reliable as possible" gives a team no way to stop. A number does, but only if you know what it allows and what it costs.

Some terms used below:

| Term | Plain meaning |
| --- | --- |
| **Outage** | A period when the service is failing its users |
| **Nines** | Shorthand for a target: 99.9% is "three nines" |
| **On-call, paged** | A person is assigned to respond, and their phone rings when something breaks |
| **Roll back** | Put the previous version of the software back |
| **Site** | A physical location, such as a data center building, where the service runs |
| **Failover** | Moving traffic from a broken copy of the service to a working one |

> [!question] Entry Prediction  
> A small online shop's checkout succeeds 99.9% of the time. Most customers use phones. An engineer proposes a target of 99.99%.
>
> Before reading on, write down:
>
> 1. How many minutes of **total** failure per 30 days does each target allow?
> 2. Will customers notice the improvement?

> [!check]- Answer & Why
>
> 1. About **43 minutes** at 99.9% and about **4 minutes** at 99.99%. The extra nine cuts the allowance to one tenth.
> 2. **Mostly not**, if failures are brief and scattered, because phone connections already fail more often than the shop does. A long outage is different, since everyone who tries during it is affected. Both points are worked out below.

---

### Intuition to Formalism

#### Concrete: one bad night

The shop runs checkout at one site. Assume every checkout request fails between the first and last lines of this record.

```plaintext
02:14  checkout process passes its memory limit, is killed, restarts, is killed again
02:16  on-call engineer's phone rings
02:21  she is awake, laptop open, reading the dashboard
02:29  she finds the crash-restart loop
02:31  she rolls back yesterday's release
02:34  checkouts succeed again
```

That is **20 minutes** of total failure, and nobody was slow or careless. Was it acceptable? The record alone cannot say. You need a target.

#### Representational: Worked Example 1, from percentage to minutes

**Step 1. Fix the period.** We use 30 days. A percentage with no period allows no particular amount of failure.

$$
30 \text{ days} \times 24 \text{ hours} \times 60 \text{ minutes} = 43{,}200 \text{ minutes}
$$

**Step 2. Turn the target into the fraction allowed to be bad.** The target describes the good part, so subtract it from 1.

**Step 3. Take that fraction of the period.** This gives the time the service may be completely down and still just meet the target.

| Target | Allowed bad fraction | Allowed bad time per 30 days | The 20-minute night uses |
| --- | --- | --- | --- |
| 99% | 0.01 | **432 min** (7 h 12 min) | about 5% of it |
| 99.9% | 0.001 | **43.2 min** | about 46% of it |
| 99.99% | 0.0001 | **4.32 min** (about 4 min 19 s) | about 463% of it |

The same night is minor under one target, serious under the second, and more than four periods' worth of failure under the third.

#### Abstract: the rule

A **service level objective (SLO)** has three parts:

1. **An indicator:** which events count, and which of them are good.
2. **A target** $T$: the fraction that must be good.
3. **A window** $W$: the period over which you judge it.

Example: "99.9% of checkout requests succeed, over the last 30 days." A window that always means "the last 30 days" is called **rolling**. One that restarts on the first of each month is a **calendar** window.

The **allowed bad time** per window is:

$$
\text{allowed bad time} = (1 - T) \times W
$$

**Link to your earlier burn-rate work.** Burn rate is the observed bad fraction divided by the allowed bad fraction. In a total outage the observed bad fraction is 1, so at 99.9% the burn rate is $1 / 0.001 = 1000$. Time to exhaustion is then $43{,}200 / 1000 = 43.2$ minutes. **Allowed bad time is the time to exhaustion during total failure.**

So 43.2 minutes does not mean "43.2 minutes of any trouble". If only 10% of requests fail, the burn rate is 100, and the same budget lasts $43{,}200 / 100 = 432$ minutes.

---

### First-Principles Mechanism & Misconceptions

#### Why each extra nine costs more

Each added nine divides the allowed bad fraction by ten. Your failures do not shrink to match. To stay inside the smaller allowance, failures must become **rarer**, **shorter**, **smaller** (hitting fewer requests), or some mix of these.

Look again at the bad night. At 4.32 minutes, the engineer has barely opened her laptop before the allowance is gone. Training her to type faster will not fix that. Recovery has to happen **without waiting for a person**.

One common approach is to keep a second copy of the service already running at a second site, with software that detects failure and switches traffic automatically. You then pay for:

- the second site and its machines, all the time, including months when nothing breaks;
- building the switching logic and practising with it, because an untested failover may not work;
- keeping data usable at both sites;
- slower, more careful releases, for example trying each one on a canary instance first.

This buys a faster recovery path. It does **not** by itself guarantee 99.99%. There is no fixed price per nine either, but costs usually rise steeply.

The picture below contrasts the two setups. On the left, **one site** and a **paged human** work within about 43 minutes. On the right, **duplicated sites** and **automatic failover** work within about 4. Both are reached over the **same patchy phone signal**.

<!-- tapestry-visual:start id=ch05.it02.v1 -->
![Left: one server site with a paged engineer and a 43-minute allowance. Right: two server sites with automatic failover and a 4-minute allowance. Both serve users on the same weak phone signal.](Attachments/ch05_it02_v1.jpg)
*The tighter target needs far more machinery and effort, but users arrive over the same unreliable connection. Minutes are allowed total-failure time per 30 days.*
<!-- tapestry-visual:end id=ch05.it02.v1 -->

#### What the user can notice

Assume, for illustration, that the phone connection loses 1 in every 100 taps of "Pay". Count failures per 10,000 taps. Overlaps between the two causes are rare enough to ignore here.

|  | Lost by phone signal | Failed by shop | Failures the user sees |
| --- | --- | --- | --- |
| Shop at 99.9% | about 100 | 10 | about **110** |
| Shop at 99.99% | about 100 | 1 | about **101** |

The shop's own failures fell tenfold. The user's experience went from about 1.10% failing to about 1.01%.

The **cost of reliability** must be weighed against the **benefit users can notice**.

**Boundary conditions.** This argument weakens when:

- **Failures are clustered.** One 40-minute outage during a sale is very visible, even though an average hides it.
- **Users have reliable connections**, such as other companies' servers calling yours.
- **Harm is severe or cannot be undone**, as with emergency calls. Lost revenue then badly understates the benefit.

#### Worked Example 2: choosing the shop's target

All money figures are invented for illustration. The shop takes $200,000 a month through checkout, and the tighter setup would add $6,000 a month.

1. **Extra requests saved.** $0.9999 - 0.999 = 0.0009$. We price only the difference, because 99.9% is already being delivered.
2. **Money at stake.** $0.0009 \times \$200{,}000 = \$180$ a month. This assumes spending is even across requests and every failed checkout is a lost sale. Many customers retry, so it is a generous estimate.
3. **Compare.** $6,000 spent to protect at most about $180.
4. **Decide.** Keep 99.9%, which leaves room for the engineer-led recovery the team actually has.

The method as a whole:

```mermaid
flowchart TD
    A["Indicator from a user journey"] --> B["Propose target and window"]
    B --> C["Compute allowed bad time"]
    C --> D{"Can current recovery fit inside it?"}
    D -->|No| E["Price faster recovery and fewer failures"]
    D -->|Yes| F["Price the cost of sustaining it"]
    E --> G{"Is the noticeable benefit worth the cost?"}
    F --> G
    G -->|Yes| H["Adopt and fund the target"]
    G -->|No| B
```

#### Faded example: your turn

> [!question] A food-delivery ordering service  
> Invented figures: $1,000,000 a month flows through orders. Moving from 99.9\% to 99.99\% over 30 days adds $25,000 a month. Customers use phones that lose about 1% of taps. Responding by hand usually takes 15 minutes.
>
> - **Step 1 (done):** Allowed bad time is 43.2 min at 99.9% and 4.32 min at 99.99%.
> - **Step 2 (half done):** Extra fraction saved is 0.0009. Money at stake is ______.
> - **Step 3:** Failures per 10,000 taps seen by the user at each target?
> - **Step 4:** Can the 15-minute response fit each target? What do you recommend?

> [!check]- Answer & Why
>
> - **Step 2:** $0.0009 \times \$1{,}000{,}000 = \$900$ a month, far below $25,000.
> - **Step 3:** About 110 at 99.9% and about 101 at 99.99%. Revenue changed from the shop example, but the fractions did not.
> - **Step 4:** One 15-minute total outage fits within 43.2 minutes but not within 4.32. So 99.99% would require a new recovery path, and the money does not justify building it. **Recommend 99.9%.** Revisit if outages land at dinner peak, where an even-spending estimate understates the loss.

#### Misconception 1: "99.99% is always the best target"

> [!question] Predict  
> Two teams run identical software. One adopts 99.9%, the other 99.99%. Is the second team necessarily serving its users better?

> [!check]- Answer & Why  
> **Refute:** No. A target is a requirement you set, and writing down a larger number changes nothing users receive. If the team pays to meet it, the gain may still be hidden behind the users' own connections.
>
> **Repair:** The best target is the loosest one that still keeps users adequately served, judged against what tighter would cost. Sometimes that really is 99.99% or higher.

#### Misconception 2: "The only good target is 100%"

> [!question] Predict  
> A team sets 100%. How much failure is allowed, and what happens at the next deployment?

> [!check]- Answer & Why  
> **Refute:** $(1 - 1) \times 43{,}200 = 0$ minutes. One failed request misses the target. A deployment is a change that can fail, so every release risks breaking it, and so does every hardware fault. No amount of money removes all of these, and users on imperfect connections could not tell that you had.
>
> **Repair:** Failure allowed by a target below 100% is deliberate room for releases, experiments and surprises. Wanting each individual failure fixed is reasonable; promising that none will occur is not.

#### Minutes are a translation

With a request-based indicator, the real budget is a **count of bad requests**. Minutes match it only when traffic is steady.

Say there are 5,000,000 requests in 30 days at a 99.9% target, so 5,000 may fail. A 10-minute total outage costs:

| When | Traffic | Failed requests | Budget used |
| --- | --- | --- | --- |
| Busy evening | 10 per second | 6,000 | 120% |
| Quiet night | 0.2 per second | 120 | 2.4% |

---

### Contrasting Cases

All figures for users and money are illustrative.

|  | Phone-based shop | Payment processor | Internal weekly-report tool |
| --- | --- | --- | --- |
| Who calls it | People on phones | Other businesses' servers | Staff in office hours |
| Connection losses per 10,000 | about 100 | about 1 | small |
| Sensible target | 99.9% | 99.99% | 99% |
| Allowed bad time, 30 days | 43.2 min | 4.32 min | 432 min |
| Deciding reason | Gain hidden by the phone signal | Failures visible and expensive | A few hours' delay does little harm |

The processor is the instructive contrast. Moving from 99.9% to 99.99% takes its callers' failures from about $10 + 1 = 11$ per 10,000 to about $1 + 1 = 2$. They will notice. If $500,000,000 a month passes through it, the 0.09\% difference puts up to $450,000 at stake, which can justify an added cost of, say, $60,000.

**Non-examples**

| Statement | Why it is not a usable SLO |
| --- | --- |
| "We offer 99.99% uptime." | No definition of "up" and no window. A server can be "up" while every checkout fails. |
| "CPU stays below 70%." | It reads the machine, not what users receive. Requests can be slow or failing while CPU is low, for instance while waiting on a database. |

---

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Derive the allowed bad time for 99.5% over 30 days. Then explain why it equals a time to exhaustion.

> [!check]- Answer & Why  
> $(1 - 0.995) \times 43{,}200 = 216$ minutes. In a total outage the burn rate is $1 / 0.005 = 200$, and $43{,}200 / 200 = 216$. Both ask how long 100% failure takes to use up the whole allowance.

> [!question] 2. Discrimination  
> Objective A is 99.9% over 7 days. Objective B is 99.9% over 30 days. One 30-minute total outage occurs, with no other failures and steady traffic. Which is missed?

> [!check]- Answer & Why  
> A allows $0.001 \times 10{,}080 = 10.08$ minutes, so it is **missed**. B allows 43.2 minutes, so it is **met**. The percentage is the same, but the longer window lets one large event be absorbed by more good time. The window is part of the objective.

> [!question] 3. Novel transfer  
> A university registration system receives 200,000 requests in 30 days, 150,000 of them evenly across one 3-hour morning. The team proposes "99% over 30 days, so we can be down 7 hours". A 2-hour total outage hits that morning. Evaluate the claim.

> [!check]- Answer & Why  
> The claim is wrong for a request-based indicator. The budget is $0.01 \times 200{,}000 = 2{,}000$ bad requests. The morning brings about 833 requests a minute, so 120 minutes fails about 100,000, which is **50 times the budget**. At peak, the budget lasts only about 2.4 minutes. The 7-hour figure assumed evenly spread traffic. The team should reconsider how registration morning is judged and protected, for example with a separate objective for that period.

> [!question] 4. Spiral link to burn rate  
> Your target is 99.9% over 30 days. A bad release makes 2% of requests fail, with steady traffic. Find the burn rate and time to exhaustion, starting from a full budget. Would the answer change under a 99.99% target?

> [!check]- Answer & Why  
> At 99.9%, the burn rate is $0.02 / 0.001 = 20$, so the budget lasts $43{,}200 / 20 = 2{,}160$ minutes (36 hours). At 99.99%, the burn rate is 200 and it lasts 216 minutes (3.6 hours). The fault is identical; the target determines how urgent it is.

---

### Retention Anchors

**Primitives**

- SLO = indicator + target + window
- Allowed bad time $= (1 - T) \times W$
- Per 30 days: **99% → 432 min, 99.9% → 43.2 min, 99.99% → 4.32 min**

**Causal edges**

- One more nine → one tenth the allowance → failures must be rarer, shorter or smaller
- Allowance shorter than human response → recovery needs automation
- Users' own connection failures → smaller noticeable benefit from tightening
- Uneven traffic → minutes stop matching the request budget

**Refuted**

- ~~99.99% is always optimal.~~ Choose by cost against benefit users can notice.
- ~~Only 100% is good.~~ It allows zero failure, leaving no room for change or faults.
