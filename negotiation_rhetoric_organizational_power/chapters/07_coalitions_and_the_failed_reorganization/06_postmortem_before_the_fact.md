## Post-Mortem Before the Fact

A **post-mortem** is a review held after something fails, to find out why. In *Autopsy of a Stalled Deal* you did that for a deal that had already stopped moving. Here you run the review **before** the failure, while there is still time to change the plan. All companies and figures below are invented for practice, and money amounts are shown in dollars.

### Advance Organizer

**Goal.** Given a reorganization plan and its announcement, you will say where it will break, who will break it and how, and what it would cost to repair.

**You will use** four earlier skills:

- **Cold Read: Dissect an Unseen Memo:** separate what a text says from what you infer, and notice what it leaves out.
- **Draw the Real Map:** chart who actually depends on whom, and grade the evidence for each link.
- **Leave, Speak Up, or Drag Your Feet:** people who lose may exit, use voice, or quietly not comply.
- **Whom to Call First:** the order of approach changes who joins and who becomes pivotal.

**Two new tools:**

- A **failure-point forecast** is a written prediction, made before launch, naming the step where the plan breaks, who breaks it, how, why, how likely that is, and the first sign you would see.
- A **coalition repair plan** says who must be brought in, what each one gets (the price), who pays, whom you approach first, and what you do if someone says no.

**Use this procedure when** a plan changes who decides, who gets paid for what, or who does which work, and it needs people to act differently.

#### The case

Norvale Distribution has three sales regions. Each regional manager can approve price discounts, and each earns a bonus on **revenue** (total sales money). This memo goes out:

> "To serve customers better, pricing will be streamlined through a new Central Pricing Desk from the first of next month. Regional teams will be empowered to focus on relationships. No roles are being eliminated."

In practice, every discount will now need the desk's approval, which is expected to take two to three days. The desk will rely on a price spreadsheet that only one analyst, Dana, knows how to maintain. The VP of Finance will run the desk.

> [!question] Entry Prediction  
> Nobody objects at the launch meeting. What happens in the first month? Name who acts and what they do.

> [!check]- Answer & Why  
> A likely outcome: sales reps, backed by their regional managers, promise discounts to customers **first** and send them to the desk afterward. The desk must then approve or risk losing the customer. This is a fait accompli.
>
> **Why:** waiting two or three days threatens sales, sales drive the managers' bonus, and quoting first is easy to do. Silence at the launch meeting is an observation. "They agree" is an inference, and a weak one.

### Conceptual Why + Worked Example

#### Why the procedure works

A plan is a chain of steps, and people carry out each step. Someone is likely to carry out their step when doing so beats their **fallback**, meaning what they can do instead. So look for three things in the same place:

1. The plan **depends** on this person.
2. Complying leaves them **worse off than their fallback**.
3. They can resist **cheaply**, for example where it is hard to see or punish.

```mermaid
flowchart TD
    A["Take one step in the plan"] --> B{"Does it need someone's cooperation?"}
    B -- "No" --> C["Low risk at this step"]
    B -- "Yes" --> D{"Does complying beat their fallback?"}
    D -- "Yes" --> E["Likely to be carried out"]
    D -- "No" --> F{"Can they resist cheaply?"}
    F -- "No" --> G["Grudging compliance, watch for voice or exit"]
    F -- "Yes" --> H["Failure point"]
```

The five steps are: **read** the announcement, **list** what moves, **map** real dependence, **forecast** the break, and **price** the repair.

#### Step 1: Read the announcement

| Wording | What it does | Why it matters |
| --- | --- | --- |
| "To serve customers better" | Frames the change as being about customers | Internal control of discounts goes unmentioned |
| "pricing will be streamlined" | Agentless sentence plus euphemism | It hides who loses the right to decide |
| "empowered to focus on relationships" | Euphemism | Managers lose sign-off authority |
| "No roles are being eliminated" | Strategic omission | It says nothing about bonus, authority, or workload |

**Rationale:** the gaps in a memo tell you where to look for losses. They do not prove anyone intended to hide them.

#### Step 2: List what moves

Score each affected person's yearly change against today, in money-equivalent terms. These are estimates to test, not facts.

| Change for one regional manager | Value |
| --- | --- |
| Slower deals shrink the expected bonus | −$18,000 |
| Loss of standing ("I run my region") | −$6,000 |
| Less paperwork | +$4,000 |
| **Net, if they comply** | **−$20,000** |

Quoting first and filing later keeps most of the bonus but risks a reprimand. Estimate that fallback at **−$8,000**. Resisting beats complying by $12,000.

Dana's score is **−$10,000**: far more work, with no new title or pay.

**Rationale:** "worse than today" alone does not predict resistance. The comparison that matters is complying versus the fallback.

#### Step 3: Map real dependence

```mermaid
flowchart LR
    CUS["Customer"] --> REP["Sales rep"]
    REP --> RM["Regional manager"]
    RM --> DESK["Central Pricing Desk"]
    DANA["Dana and the price spreadsheet"] --> DESK
    REP -. "Possible bypass: quote first" .-> CUS
```

An org chart would show the desk in charge. The real map shows that it depends on reps and managers to **ask before promising**, and on Dana to produce prices at all. Dana has no formal authority here but is a gatekeeper who is hard to substitute. The link to Dana is observed (only Dana maintains the file). The bypass is inferred.

#### Step 4: Forecast the failure point

> **At** discount approval, **the three regional managers and their reps will** quietly not comply by quoting first, **because** complying (−$20,000) is worse than bypassing (−$8,000). **Chance:** about 7 in 10, a judgment estimate. **First sign:** requests reach the desk dated *after* the customer quote.

A second risk: Dana leaves or slows down, and the desk cannot price.

**Rationale:** a forecast with a named step, actor, and sign can turn out wrong, and you can check it early. "There may be resistance" gives you nothing to check or fix.

#### Step 5: Price the repair

| Change | Who gives something up | Value to the person |
| --- | --- | --- |
| Managers keep sign-off up to a set discount limit | Finance gives up some control | +$10,000 |
| One-year bonus guarantee | Company pays $5,000 per manager | +$5,000 |
| If the desk is silent for 4 hours, the manager's price stands | Desk carries the delay risk | +$2,000 |

Each manager moves from −$20,000 to $-20 + 10 + 5 + 2 = -3$, or **−$3,000**. That is still a loss against today, but it beats bypassing (−$8,000) by $5,000.

For Dana, add a second analyst (relief worth $8,000 to Dana) plus a lead title and raise ($8,000). Dana moves from −$10,000 to **+$6,000**.

**Is it worth paying for?** Suppose the original plan saves $600,000 a year in unneeded discounts if followed, the repaired one saves $450,000 (the limit lets some through), and either saves only $100,000 if bypassed.

- Original, bypassed 7 times in 10: $0.7 \times 100{,}000 + 0.3 \times 600{,}000 = 250{,}000$
- Repaired, bypassed 2 times in 10: $0.2 \times 100{,}000 + 0.8 \times 450{,}000 = 380{,}000$
- First-year repair cost: $55,000 (analyst) + $8,000 (raise) + $15,000 (guarantees) = $78,000
- Repaired result: $380{,}000 - 78{,}000 = 302{,}000$

The repair is ahead by **$52,000** in year one. This depends on the estimate. If the original plan's bypass chance were only 5 in 10, it would yield $350,000 and beat the repair. Test the estimate before spending.

**Whom to call first:**

1. **CEO and VP of Finance**, to approve what you may offer. Otherwise you are promising what you cannot sign off.
2. **Dana**, to confirm that a 4-hour answer is possible.
3. **The most respected regional manager**, whose support may start a bandwagon.
4. **The other two managers**, then the public announcement.

**If the lead manager refuses:** ask which loss is mispriced. Try the limit in one willing region before launching in all three.

#### Two tempting fixes that fail

**"Communicate it better."** Rewrite the memo with perfect honesty and the manager's score is still −$20,000. A strong slide showing $600,000 in savings does not change anyone's bonus or sense of who runs the region. Clear communication matters, but it cannot remove a real loss.

**"Design it so everyone wins."** The repair creates value compared with a bypassed desk, yet someone still carries costs. Managers remain $3,000 behind, Finance gets less control, and the company pays $78,000. Creating value does not end the argument over who bears the cost.

### Faded Example

A hospital replaces the ward head nurses' paper shift schedules with a central online roster. Staff nurses will swap shifts freely in the system. The announcement says: "Scheduling is being modernized to give nurses flexibility." Success will be measured by **the percentage of shifts recorded in the system**.

Steps 1 to 3 are done for you:

- **Omitted:** head nurses lose control over who gets which swap, a source of their informal influence.
- **Score per head nurse per month:** lose swap control −$500, save paperwork time +$200.
- **Fallback:** keep a private paper schedule and type it into the system afterward, scored at −$100.
- **Real dependence:** swaps only move through the system if head nurses stop running them on paper.

> [!question] Fill in Step 4  
> Compare complying with the fallback. Where does the plan fail, how, and what would the success measure show?

> [!check]- Answer & Why  
> Complying scores $-500 + 200 = -300$, or −$300. The fallback scores −$100, so resisting is better by $200.
>
> **Forecast:** head nurses keep running swaps on paper and type in the results. The dashboard can show close to 100% while the ward works as before.
>
> **Why:** this is metric gaming. The percentage recorded is a proxy for what the hospital wants, which is swaps actually arranged in the system. **A better first sign:** the share of swaps requested in the system *before* they happen.

> [!question] Fill in Step 5  
> Letting head nurses approve swaps inside the system is worth +$350 a month to each. Monthly overtime savings would be $9,000 with free swaps that really happen, $7,000 with approval, and $0 with paper schedules. Does the repair work, who pays, and whom do you approach first?

> [!check]- Answer & Why  
> Each head nurse moves to $-300 + 350 = 50$, or **+$50**, which beats the fallback of −$100.
>
> **Price:** the sponsor gives up $2,000 of the hoped-for $9,000, and staff nurses get less freedom than announced. The realistic comparison is $7,000 versus $0, because the $9,000 assumed cooperation that was unlikely to happen.
>
> **Order:** first the chief nursing officer, who can authorize the approval step. Then a respected head nurse, then the other head nurses, then staff nurses. Add a default, such as automatic approval after 24 hours for swaps that meet safety rules, so that approval cannot become a silent veto.

### Boundary Conditions & Failure Modes

| When the procedure can mislead | What to do |
| --- | --- |
| The loss comes from a **false belief** | Here communication can fix it. Ask: "Would they still lose if they understood the plan exactly?" |
| The loser cannot block or bypass | The step may proceed. Still watch for voice and exit, and ask whether the cost is fair. |
| The loss concerns **identity** | Money may be heard as an insult. Look for an identity-safe path, such as a role with real standing. |
| Your scores are wrong | You cannot see others' fallbacks directly. Grade the evidence and try a small trial first. |
| The repair creates a new loser | Run all five steps again on the repaired plan. |
| A side payment expires | At Norvale, losing the $5,000 guarantee puts managers at −$8,000, level with bypassing. Settle a lasting bonus rule before year two. |
| No affordable coalition exists | Shrink, delay, or drop the plan. If the change is compulsory, say who will lose and prepare for it. |

You can also repair without paying: **route around** a person by building a substitute, or **make resisting costlier** by making it visible. Both can work, but either can push a needed person to leave.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: the support rotation  
> A software company announces: "We're bringing support closer to the product. Every engineer will join a support rotation, a great learning opportunity."
>
> - Two of 24 engineers will answer customer problems each week.
> - Engineers' reviews count only new features shipped.
> - The engineering manager's bonus depends on release dates. A release now takes 12 weeks.
> - Mina leads the five support staff and alone knows the ten largest customers' setups. Her new title will be "ticket coordinator."
> - Neither Mina nor the engineering manager was consulted.
>
> Write a failure-point forecast and a coalition repair plan, including price and order.

> [!check]- Answer & Why  
> **Forecast 1:** at the weekly rotation, engineers quietly give support little effort and pass problems back to support staff, because only features count in reviews. The manager has reason to allow it to protect release dates. First sign: rotation tickets reassigned to support staff.
>
> **Forecast 2:** Mina leaves or withholds extra effort, because her standing drops. This may be less likely, but it is more damaging since she is hard to substitute. First sign: she stops volunteering help or raises the title issue.
>
> **Repair and price:**
>
> - Count support work in engineers' reviews.
> - Move release dates to absorb 2 of 24 engineers, about 8% of capacity. A 12-week release becomes about 13 weeks.
> - Keep Mina's lead title, put her in charge of the hardest cases, and have her design the rotation.
>
> **Order:** whoever can authorize later dates and titles, then Mina, then the engineering manager, then team leads and engineers.
>
> **Still lost:** customers wait longer for features, and engineers are still interrupted. **Why this works:** it changes reviews, dates, and standing. Calling it a "learning opportunity" changes none of them.

> [!question] Transfer: the delivery app announcement  
> A food delivery app posts: "Rider Flexibility Upgrade: pay that reflects your journey!"
>
> - Old pay: $3.00 per delivery.
> - New pay: $1.00 plus $0.50 per kilometer.
> - Of every 100 orders, 70 are 1.5 km (mostly quick-meal restaurants) and 30 are 6 km.
> - Riders may decline orders. You estimate they will accept any order paying at least $2.25.
>
> Forecast the failure, price the cheapest minimum payment that fixes it, and say whether a new headline would help.

> [!check]- Answer & Why  
> **New pay:** a short order pays $1.75 and a long one $4.00.
>
> **Forecast:** riders decline short orders, since $1.75 is below $2.25. Food waits, and the restaurants that depend on short trips complain or move to a rival app. First sign: a higher decline rate on short orders in week one.
>
> **Repair:** set a minimum of $2.25.
>
| Per 100 orders | Rider pay | Company saving vs old |
| --- | --- | --- |
| Old | $300.00 | $0 |
| Announced | $242.50 | $57.50 if all orders were still delivered |
| With minimum | $277.50 | $22.50 |
>
> The repair gives up $35 of the hoped-for saving. Riders as a group still earn $22.50 less per 100 orders, so some may leave if a rival pays more. Not everyone wins.
>
> **Headline:** a new one does not make $1.75 reach $2.25. Test the $2.25 estimate in one area first, because a higher true threshold would make this minimum fail.

### Retention Anchors

**Decision triggers**

- "Streamlined," "empowered," or "modernized": ask who loses a decision, money, time, or standing.
- A step needs someone who loses: compare complying with their fallback.
- A success measure counts entries or attendance: ask how it could look good while nothing changes.

**Invariant**

$$
\text{likely failure point} = \text{dependence} + \text{fallback beats complying} + \text{cheap resistance}
$$

This is a memory aid, not arithmetic.

**Forecast sentence**

> At [step], [who] will [leave / speak up / quietly not comply] because [fallback beats complying]. Chance: [__ in 10]. First sign: [__].

**Common error traps**

- Reading silence as agreement.
- Trusting the org chart to show who the plan depends on.
- Answering a real loss with a better memo or a better slide.
- Promising that everyone wins.
- Offering a price before you have authority to pay it.
- Repairing for launch day and forgetting when the payment ends.
