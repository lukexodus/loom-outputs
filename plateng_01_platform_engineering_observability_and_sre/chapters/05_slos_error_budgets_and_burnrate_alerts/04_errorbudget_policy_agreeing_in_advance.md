## Error-Budget Policy: Agreeing in Advance

### Advance Organizer

**Where you are.** This is Unit 41 of 73, in Chapter 5 on service level objectives (SLOs), error budgets and burn-rate alerts.

**One-sentence refresher.** *Setting a Target: What Each Extra Nine Costs* showed that each extra "nine" leaves a tenth as much room for failure and costs more to achieve, so a target should only be as strict as users can benefit from.

**What you already have.** An error budget is the number of failed requests your target allows in a window:

$$
\text{budget} = (1 - \text{target}) \times \text{total requests}
$$

You can also compute a burn rate and a time to exhaustion.

**The problem this unit solves.** A budget is only a number. Suppose it is mostly gone, one person wants to release a new feature, and another wants to stop all releases. An **error-budget policy** is a short written agreement, made beforehand, about what changes as the budget is spent.

You will learn three things:

- **Budget consumption tracking:** keeping a running record of how much is spent, and on what.
- **Release slowdown and reliability-work triggers:** spending levels that change how the team works. A **release** means putting a new version in front of users.
- **Named owners and exceptions:** who acts, and who may allow a departure from the rule.

> [!question] Entry Prediction  
> A checkout service aims for 99.9% of requests to succeed over 30 days. It expects 10,000,000 requests, so its budget is 10,000 failures. On day 12, 6,000 requests have already failed.
>
> A product manager wants to release a large feature tomorrow. A reliability engineer wants to stop all releases. What do you predict is the right call, and what should have been decided earlier?

> [!check]- Answer & Why  
> A reasonable policy would **slow releases down**, not necessarily stop them.
>
> **Why it is a concern:** 60% of the budget is gone with only 40% of the window elapsed. With steady traffic, that pace uses up the budget before day 30.
>
> **Why stopping may be too much:** 40% of the budget is still left.
>
> **What should have been decided:** the spending levels, the action at each level, who carries it out, who can grant an exception, and when the restriction ends. Without these, the two people are only arguing from how risky it feels.

---

### Concrete-to-Abstract Model

#### One shared reserve

Start with the thing being protected. The product team draws on the budget when a release causes failures. A cache stampede, a retry storm or an outside provider's outage draws on **the same** budget.

<!-- tapestry-visual:start id=ch05.it04.v1 -->
![A truck with a single shared fuel tank drained by both a risky new part and a breakdown leak. Marks at half spent, 90% spent and empty show increasingly cautious driving rules.](Attachments/ch05_it04_v1.jpg)
*One tank, several drains: the level decides how the crew drives, whoever used the fuel.*
<!-- tapestry-visual:end id=ch05.it04.v1 -->

**How the picture maps.** The tank is the budget for one window. Fuel leaving is a failed request. The marks are triggers, and the crew is every team that shares the service.

**Where the picture breaks:**

- A truck burns fuel just by driving. An error budget is spent only by **bad events**, so a release that causes no failures costs nothing.
- An empty tank stops the truck. An exhausted budget stops nothing by itself, and only people following the policy change what happens.
- A tank cannot go below empty. A budget can be 105% spent.
- Leftover fuel stays in the tank. Leftover budget in this unit's policy does not carry into the next window.

#### The ledger: tracking consumption

The **share spent** is:

$$
\text{share spent} = \frac{\text{bad events so far in this window}}{\text{budget for this window}}
$$

A **ledger** is the running list behind that number. Here is the checkout service's month, using a **fixed window** that starts fresh every 30 days.

| Days | What happened | Bad requests | Total so far | Share spent |
| --- | --- | --- | --- | --- |
| 1–5 | Ordinary background failures | 1,000 | 1,000 | 10% |
| 6 | Bad canary | 2,500 | 3,500 | 35% |
| 7–11 | Background | 1,000 | 4,500 | 45% |
| 12 | Cache expiry stampede | 1,500 | 6,000 | **60%** |
| 13–17 | Background | 500 | 6,500 | 65% |
| 18 | Client retry storm | 2,700 | 9,200 | **92%** |
| 19–23 | Background | 400 | 9,600 | 96% |
| 24 | Outside payment provider outage | 900 | 10,500 | **105%** |

Day 6 revisits *Trace 4: The Bad Canary*. In this month's version, the canary receives 5% of traffic and fails 15% of its requests. The service as a whole still reports 99.25% success that day, which can sound healthy. Yet that one day used a quarter of the month's budget.

The ledger records **causes** as well as totals, so the team knows where reliability work would help most.

One practical choice: the month's real request total is unknown until the month ends. This unit uses the expected total of 10,000,000. A policy should state which method it uses.

#### The policy: triggers, actions and owners

Two teams share this service. The **product team** builds features and releases them. The **SRE team** (site reliability engineering) helps keep the service within its target.

The levels and actions below are example choices for this service, not an industry standard. A **rollback** means putting the previous version back.

| Share spent | Product team does | SRE team does |
| --- | --- | --- |
| Below 50% | Releases normally, canary first | Updates the ledger and reports it weekly |
| 50% to below 90% | Watches each canary for at least one hour before widening; assigns one engineer to the largest cause | Compares canary and old version separately; helps with that cause |
| 90% to below 100% | Releases only small changes that can be rolled back; puts half of planned work into reliability | Reviews each release before it goes out |
| 100% or more | **Feature freeze:** no feature releases; reliability work comes first | Allows only reliability fixes, rollbacks, security fixes and approved exceptions |

**When restrictions end:** the share resets when the new fixed window starts. Unfinished repairs for known causes stay on the work list.

Every action needs a **named owner**, meaning one person who is answerable for seeing it happen:

| Duty | Owner |
| --- | --- |
| Keep the ledger and announce each level crossed | SRE lead |
| Apply release limits and assign reliability work | Product engineering lead |
| Approve or reject exceptions | Head of engineering |

A real policy also records each person's name and a backup.

#### Exceptions

An **exception** is an approved release that the current level would normally block. Its record states:

1. What the change is.
2. Why it cannot wait.
3. How harm will be limited, for example by a canary with a rollback ready.
4. Who approved it, and when.
5. When the permission expires.

Both teams agree beforehand what can qualify, such as a security fix or a legally required change. (Security hardening itself belongs to SecEng 04.)

#### The structure

```mermaid
flowchart TD
    F["Failed requests, any cause"] --> L["Ledger: share spent<br/>Owner: SRE lead"]
    L --> T{"Which level?"}
    T -->|"below 50%"| N["Normal releases"]
    T -->|"50% to below 90%"| S["Slower rollout and repair the largest cause"]
    T -->|"90% to below 100%"| R["Small reversible changes and more reliability work"]
    T -->|"100% or more"| Z["Feature freeze and reliability first"]
    R --> Q{"Blocked change cannot wait?"}
    Z --> Q
    Q -->|"yes"| A["Head of engineering decides and records"]
    Q -->|"no"| W["Wait until the restriction ends"]
```

**The invariant**, the rule that should hold in any good policy:

> Every trigger names a **change in behaviour**, an **owner**, and a **way out**.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: predicting the month

**Step 1: compute the budget.**

$$
(1 - 0.999) \times 10{,}000{,}000 = 10{,}000
$$

*Why:* every share in the ledger is measured against this number.

**Step 2: at day 12, find the level.** $6{,}000 / 10{,}000 = 60\%$, so the 50% row applies.

*Action:* the product team slows rollouts and assigns an engineer to the largest cause so far, the bad canary (2,500 failures). The SRE team compares canary results separately from the service-wide total.

*Why:* the combined number can hide a failing canary.

**Step 3: check the pace.** Assume steady traffic.

$$
\text{burn rate} = \frac{60\% \text{ spent}}{40\% \text{ of window elapsed}} = 1.5
$$

The average spend is 5% of budget per day. The remaining 40% would last 8 more days, until about day 20.

*Why:* the level says which rule applies. The pace says how soon the next rule may apply.

**Step 4: day 18, at 92%.** The product team now releases only small reversible changes and moves half its planned work to reliability. The SRE team reviews every release. A sensible repair is to make clients wait longer between retries and limit how many they attempt.

*Why:* this targets the loop that turned failures into more traffic and more failures.

**Step 5: day 24, at 105%.** The outage was the payment provider's, but the freeze still starts.

*Why:* users saw those checkouts fail, and the budget measures what users got.

**Step 6: day 26, an exception request.** A change in tax law requires a checkout update by day 28. The head of engineering approves it with a canary, a rollback ready and permission expiring on day 28.

*Why:* the change cannot wait for the reset. Recording it keeps one exception from quietly ending the freeze for everything else.

#### Faded practice: you finish it

A search service has a 99.5% target over a fixed 30-day window and expects 4,000,000 requests. It uses the same policy.

**Done for you:**

1. Budget: $0.005 \times 4{,}000{,}000 = 20{,}000$ failures.
2. By day 10, background failures (6,000) and a bad release (5,000) total 11,000. That is 55%, so the 50% row applies.

> [!question] Your turn  
> On day 15, a retry storm adds 7,400 failures.
>
> 3. What share is spent, and which row applies?
> 4. What does each team do?
> 5. Two changes are ready: (a) a large recommendations panel that relies on a new service, and (b) a small, reversible change that makes clients wait before retrying. What happens to each?
> 6. At the average pace so far, about how many days of budget remain?

> [!check]- Answer & Why  
> **3.** $11{,}000 + 7{,}400 = 18{,}400$, and $18{,}400 / 20{,}000 = 92\%$. The **90% row** applies.
>
> **4.** The product engineering lead limits releases to small reversible changes and moves half of planned work to reliability. The SRE team reviews each release. The SRE lead announces that the level was crossed.
>
> **5.** (a) waits, because it is large and adds a new dependency. (b) can go out after SRE review, using a canary, because it is small, reversible and aimed at the current cause. Unless (a) truly cannot wait, it is no case for an exception.
>
> **6.** Average spend is $18{,}400 / 15 \approx 1{,}227$ per day. The remaining 1,600 would last about **1.3 days**, assuming that pace continues. Repairing the retry behaviour is urgent.

#### Misconception repair

**Misconception 1: "The goal is to end every window with the budget untouched."**

The budget is an allowance for taking useful risk. Imagine a team that releases nothing all month and spends only 5%. Its ledger looks excellent, but users received no new features or fixes. They may not even notice the extra reliability beyond the target.

Leftover budget is not a fault. If most of it is left month after month, though, ask whether the team could release faster, or whether the target matches what users notice. Aiming for zero spend in practice means aiming for 100% success, which is a much stricter target than the one you agreed.

**Misconception 2: "An error-budget policy is a punishment for developers."**

Look at what triggers it: the **share spent**, not who caused the spending. The payment provider's outage started a freeze although no developer wrote a bad line.

The policy also protects developers. Below 50%, it gives them agreed permission to release normally, so "this feels risky" is not by itself enough to block them. It binds the SRE team too. A freeze is a change of priority while the reserve is gone, not a judgment about anyone.

---

### Exit Check (Production & Transfer)

> [!question] Part A: explain the cause  
> Why should the policy be agreed **before** the budget is spent? Give a chain of causes, not a slogan.

> [!check]- Answer & Why  
> When the budget is nearly gone, each side has something immediate to lose: a release date or the service's reliability. If the rule is invented then, people can shape it around the outcome they already want. The decision then tends to depend on who argues hardest, and takes time while failures may still be happening.
>
> Agreeing earlier means the levels, actions, owners and exceptions are chosen without a particular release at stake. When a level is crossed, the question becomes "which row are we in?"

> [!question] Part B: a new service  
> A photo-processing service counts a photo as good if it is processed within 60 seconds. Its target is 99% over a **rolling** 28 days, which means the window is always the most recent 28 days. It expects a steady 500,000 photos per window.
>
> It has 5,200 late photos in the current window. Of these, 3,000 came from one bad day that will leave the window 3 days from now.
>
> 1. What share is spent, and what should each team do today?
> 2. Marketing wants a holiday filter released today. It has no legal or safety deadline. What happens?
> 3. If about 150 more photos are late over the next 3 days, what is the share after the bad day leaves? What changes?
> 4. A draft policy says, "At 100%, everyone should be more careful." Rewrite it so it can be followed.

> [!check]- Answer & Why  
> **1.** The budget is $0.01 \times 500{,}000 = 5{,}000$ late photos. The share is $5{,}200 / 5{,}000 = 104\%$. The product team freezes feature releases and puts reliability first. The SRE team allows only reliability fixes, rollbacks, security fixes and approved exceptions. Lateness counts even if every photo eventually succeeds, because the target includes the 60-second limit.
>
> **2.** It waits. A holiday date may matter to the business, so marketing can ask the head of engineering for an exception. It is not automatically granted, and a refusal is not a punishment.
>
> **3.** $5{,}200 - 3{,}000 + 150 = 2{,}350$, and $2{,}350 / 5{,}000 = 47\%$. Under a rule that follows the current share, normal releases resume. A rolling window has no single reset date, so old failures leave gradually as they age.
>
> The number improving does **not** prove the cause was repaired. The repair stays on the work list. A team could also choose to require that repair before lifting the freeze, but it must write that condition in advance.
>
> **4.** One good version: "At 100% or more, the product engineering lead stops feature releases and puts reliability work first. The SRE lead announces the level and keeps the ledger. Only reliability fixes, rollbacks, security fixes and exceptions recorded by the head of engineering may ship. This ends when the share for the rolling window falls below 100%, after which the rule for the new share applies."
>
> It works because it names actions, owners, exceptions and a way out. "Be more careful" changes nothing anyone can check.

---

### Retention Anchors

**Core primitives**

- **Ledger:** bad events, their causes and the share of budget spent.
- **Triggers:** agreed levels that change releases and work priorities.
- **Owners:** named people who carry out each duty.
- **Exception:** a recorded, approved, time-limited departure from the rule.

**Causal edges**

- Failures of any cause → share spent rises → a level is crossed → behaviour changes.
- Repairing a large cause → slower future spending.
- Agreeing early → less arguing over the rules during trouble.

**Boundary conditions**

- The 50%, 90% and 100% levels are choices to agree on for each service.
- A level shows how much is spent. Burn rate adds how fast it is being spent.
- Fixed windows reset on a date. Rolling windows recover as old failures age out.
- An exhausted budget changes nothing unless someone acts on the policy.

**Next:** a weekly report can be far too slow for a sudden failure. *Deriving Burn-Rate Alert Thresholds* takes up how fast spending should get someone's attention.
