## Anatomy of a Government Shutdown

### Advance Organizer

**Where this fits.** In *One Decision, Many Hands*, you saw that a single policy passes through several actors. This unit asks which of those actors can stop it, and what happens when one does.

You will reuse two earlier tools:

- **Closer-than-status-quo test:** an actor supports a change only if it lands closer to their preferred position than where things stand now.
- **Three ways a policy fails:** it never gets adopted (adoption failure), it is adopted but not carried out (delivery failure), or it produces the opposite of what was wanted (backfire).

**The problem it solves.** Sometimes nearly everyone says a decision must be made, and it still isn't. To diagnose this you need three new ideas: **veto player**, **default outcome**, and **deadlock**.

**Words you will need:**

| Term | Plain meaning |
| --- | --- |
| Fiscal year | The government's budget year. The US federal one starts October 1. |
| Appropriation | A law giving permission to spend money on stated purposes |
| Continuing resolution | A short-term law that keeps funding going, usually at about existing levels |
| Furlough | Temporary leave with no work and no current pay |
| Filibuster rule | A Senate rule under which ending debate on most bills takes 60 of 100 votes |

> [!question] Entry Prediction  
> A country's budget year ends at midnight. Lawmakers have not passed a new budget. At 12:01, what happens?
>
> (a) Government keeps spending at last year's levels.  
> (b) Much of government must stop.  
> (c) The leader's proposed budget takes effect.  
> (d) You can't tell without knowing something else.
>
> Choose one and write down your reason before opening the answer.

> [!check]- Answer & Why  
> **(d).** What happens at 12:01 is set by rules written *before* this fight, and countries write them differently. The US federal government generally follows something like (b). The Philippines follows something like (a). If you picked (a) or (b), you probably carried over the rule from a system you know. The habit to build is to go and find the rule.

### Intuition to Formalism

#### Concrete: October 2025

A new US fiscal year began on October 1, 2025, with no funding law in place. The House had passed a stopgap on September 19 by 217 to 212. It stalled in the Senate, where it repeatedly fell short of 60 votes. Republicans held 53 Senate seats, so they needed at least seven votes from outside their party. [verisk](https://www.verisk.com/blog/the-longest-federal-government-shutdown-in-history-ends)

Most Senate Democrats withheld those votes. They wanted the bill to deal with extra subsidies for health insurance bought under the Affordable Care Act (ACA), due to expire December 31. Republicans would not negotiate on health care until the government reopened. [aol](https://www.aol.com/news/house-just-voted-end-longest-012335663.html)[Time](https://time.com/7333543/government-shutdown-over/)

Picture the new funding law as a door with several locks.

<!-- tapestry-visual:start id=ch02.it01.v1 -->
![A closed door labelled new funding law has three locks, with keys held by the House majority, 60 senators, and the President or an override. On the near side an office is going dark, labelled default: funding lapses.](Attachments/ch02_it01_v1.webp)
*All the locks must open. Until they do, everyone stays on the near side, living with the default.*
<!-- tapestry-visual:end id=ch02.it01.v1 -->

**How the picture maps:** each lock is one required consent, two open locks out of three get you nothing, and the darkening office is what happens while the door stays shut.

**Where the picture breaks:**

- Locks don't bargain, face voters, or change their minds. Actors do all three.
- The President's lock can be bypassed if two-thirds of both the House and the Senate vote to override.
- The 60-senator lock exists for some kinds of bill and not others.

#### Representational: who was on the list?

Use one test on each actor. It is a counterfactual question: **if this actor says no and everyone else says yes, can the bill still become law?**

| Actor | Where its power comes from | Can the bill pass despite its no? | Required? |
| --- | --- | --- | --- |
| House majority | Constitution | No | Yes |
| Senate bloc of 41 or more | Senate's own 60-vote rule | No | Yes |
| President | Constitution | Only with a two-thirds override in both chambers | Yes, unless overridden |
| House Democrats | Minority of seats | Yes, the September bill passed the House | No |
| Federal employees | They bear heavy costs | Yes | No |

Being loud, or being badly hurt, does not put an actor on the list.

```mermaid
flowchart TD
    P["Proposed funding bill"] --> H{"House majority says yes?"}
    H -- yes --> S{"Senate clears 60 votes and passes it?"}
    S -- yes --> Pr{"President signs?"}
    Pr -- yes --> L["New law replaces the default"]
    Pr -- no --> O{"Two-thirds of both chambers override?"}
    O -- yes --> L
    H -- no --> D["No new law: at the deadline the default applies"]
    S -- no --> D
    O -- no --> D
    D --> R["Each actor feels the default and reconsiders"]
    R --> P
```

#### How it ended

After 43 days, eight members of the Senate Democratic caucus joined Republicans, giving the 60 votes. The deal funded the government into January, left out the subsidies, and promised a December Senate vote on them. It also reversed recent mass layoffs and guaranteed back pay. In December the Senate rejected both parties' health proposals, and the extra subsidies expired. [Trump signs funding bill to end longest US government shutdown +3](https://www.aol.com/news/longest-us-government-shutdown-history-012606615.html)

#### Abstract: the invariant rule

- **Veto player:** an actor whose consent is required to make a particular change. It can be one person, or a group deciding by its own voting rule. A president's formal "veto" is one example of a much wider idea.
- **Default outcome:** what happens if the required consents are not all given by the time it matters.
- **Deadlock:** a standoff in which no proposal gets every required yes, so the default takes hold or stays in place.

For a proposed deal and a default $d$:

$$
\text{deal replaces } d \ \text{ only if every veto player accepts the deal over } d
$$

This upgrades your earlier test. **Compare each proposal with the default, which may or may not be the status quo.** It says "only if" because an actor who prefers a deal to the default may still hold out for a better one.

**The diagnostic routine:**

1. **List** every actor whose consent is required.
2. **State** the default and when it bites.
3. **Compare**, for each veto player, the deal with the default. Ask the survival question: what does a yes or a no do to their hold on their position?
4. **Judge** who can live with the default longer. That side can usually demand more.

### Worked Example: same wishes, different default

A mayor and a council must agree on parks spending (in millions). The mayor's preferred figure is 100 and the council's is 60. Last year's figure was 90. Someone proposes 80.

**Rule A: with no agreement, last year's 90 continues.**

| Actor | Gap from 80 | Gap from default (90) | Vote on 80 | Why |
| --- | --- | --- | --- | --- |
| Mayor | 20 | 10 | No | The default is nearer to the mayor's wish |
| Council | 20 | 30 | Yes | 80 improves on the default |

The result is deadlock, and spending stays at 90. The mayor can wait comfortably. Any cut that pleases the council moves away from the mayor.

**Rule B: with no agreement, spending drops to 0.**

| Actor | Gap from 80 | Gap from default (0) | Vote on 80 | Why |
| --- | --- | --- | --- | --- |
| Mayor | 20 | 100 | Yes | Closing the parks is far worse |
| Council | 20 | 60 | Yes | Even the council wants some parks |

Now 80 can pass. But 90 also beats zero for both of them, so they can still fight over *which* deal. If the mayor's re-election depends more on open parks than the council's does, the council can hold out and the mayor will likely concede more.

Only the default changed between A and B. Both preferred figures stayed the same.

### First-Principles Mechanism & Misconceptions

**Why the default shapes bargaining:**

required consent → each actor compares the deal with the default → a tolerable default makes refusing cheap → the actor who can refuse cheaply gets more of what it wants

The default matters even when it never happens, because everyone negotiates with it in mind. Its costs can also grow over time (missed paychecks, travel disruption), which can turn an earlier no into a yes.

#### Misconception 1: "Deadlock happens because politicians are irrational or childish"

> [!question] Predict  
> In October 2025, would giving both sides better information about the harm of a shutdown have ended it quickly?

> [!check]- Answer & Why  
> **Probably not.** Apply the information test: would the missing fact change the choice? Both sides knew shutdowns are costly and knew the subsidy deadline. What divided them was what each would give up by saying yes.

**Refute.** Each side had a coherent incentive. For Senate Democrats, the funding vote was a moment when their votes were needed, so giving them away meant losing a chance to press for the subsidies. For Republicans, conceding during a shutdown could invite the same tactic again `[Inference]`, and many also objected to the subsidies on their merits.

**Repair.** Refusing can be reasonable for each actor while costly for the public as a whole. Actors can still misjudge, for example by wrongly expecting the other side to give in first. Don't start from "they are foolish" or "they didn't know." Start from the incentive explanation and test it against rivals.

#### Misconception 2: "If talks fail, things continue as before"

> [!question] Predict  
> Congress failed to agree on the health subsidies. Did they continue at the old level?

> [!check]- Answer & Why  
> **No.** The law providing the extra help had an end date. The default was *expiry*, so doing nothing changed what people paid.

**Refute.** This one fight had two defaults, and neither was "carry on as before." Agency funding would lapse, and the extra subsidies would end.

**Repair.** A default can continue, stop, shrink, expire, or trigger something new. Find the rule for this particular decision.

#### Misconception 3: "The constitution tells you who has power"

The constitution matters, but look at where the two hardest features of this case came from:

- The 60-vote hurdle comes from a Senate rule.
- The shutdown default comes from the Antideficiency Act, a statute that generally bars spending commitments without an appropriation. Its effect was sharpened by Attorney General opinions in 1980 and 1981. Before them, agencies often kept operating through funding gaps. [everycrsreport](https://www.everycrsreport.com/reports/R48930.html)[everycrsreport](https://www.everycrsreport.com/files/2026-05-26_RS20348_07052cf62f659c4b684f1ad762c81b435dedb6e4.pdf)

**Repair.** Read the constitution together with chamber rules, ordinary laws, legal interpretations, and informal practice.

#### What the default does inside government

A private firm short of cash might borrow or draw on savings. A US agency head generally cannot spend without legal permission, however capable the manager. Furloughed staff also may not volunteer to work unpaid. [brookings](https://www.brookings.edu/articles/what-is-a-government-shutdown-and-why-are-we-likely-to-have-another-one/)

At the start of the 2025 shutdown, the Congressional Budget Office estimated about 600,000 employees would keep working as "excepted" staff and 650,000 would be furloughed. Excepted workers, such as air traffic controllers, work now and are paid later. So a failure to *adopt* a budget can quickly become a failure to *deliver* services. [arrington.house.gov](https://arrington.house.gov/uploadedfiles/61823-quantitative-effects-of-a-shutdown-1.pdf)

**Boundary conditions:**

- "Veto player" is always relative to a specific decision under a specific procedure.
- A minority that can be outvoted is not a veto player, however fiercely it objects.
- Deadlock is not automatically bad. That depends on whether the available deal is better or worse than the default, which people may honestly dispute.

### Contrasting Cases

|  | US funding, 2025 | Philippine budget, 2019 | US tax and spending bill, mid-2025 |
| --- | --- | --- | --- |
| Disagreement | Intense | Intense | Intense |
| Required consents | House, 60 senators, President | House, Senate, President (subject to override) | House majority, Senate majority, President |
| Default | Funding lapses | Previous budget is re-used | Existing law continues, including scheduled expiry of some tax cuts |
| Deadlock? | Yes | Yes | No |

**Philippines.** A dispute between the House and Senate, involving alleged insertions and questionable allocations, left the government on the 2018 budget until the President signed the new one on April 15. The constitution itself provides this re-enactment default. Offices stayed funded, but the budget department warned of delays to social programs. A quieter default still has costs, especially for anything new. [newsinfo.inquirer.net](https://newsinfo.inquirer.net/1107024/duterte-signs-2019-national-budget-vetoes-p95-3b)[dbm](https://www.dbm.gov.ph/wp-content/uploads/Our%20Budget/2019/3._Reenacted_Budget.pdf)

**The non-example.** The 2025 tax and spending law used *budget reconciliation*, a special procedure that lets certain budget bills pass the Senate by simple majority. All Senate Democrats opposed it, and it passed 51–50 with the Vice President breaking the tie. The same Senate Democrats who could block the funding bill could not block this one. The constitution and party seat counts were unchanged, but the procedure changed the list.

### Faded Example: the bus agreement

A city's bus funding agreement with its province ends June 30. The province currently pays 40% of running costs. Renewal needs a majority of the 15-member city council, the mayor's signature (10 council members can override), and a majority of the provincial assembly. If there is no renewal, the provincial money stops. The city wants to keep the 40% share. The assembly majority, mostly from rural districts without this bus service, wants 25%. A riders' association is campaigning loudly.

**Step 1 (done for you).** Veto players are the council majority, the mayor (unless 10 council members will override), and the assembly majority. The riders' association can apply pressure, but its consent is not required.

> [!question] Step 2  
> State the default, including what riders experience.

> [!check]- Answer & Why  
> The provincial share stops on July 1, so 40% of running funds disappears. Unless the city replaces the money, service must shrink or fares must rise. Continuing as before is *not* the default, because the agreement has an end date.

> [!question] Step 3  
> Who can more easily hold out, and what does that predict?

> [!check]- Answer & Why  
> Likely the **assembly majority**. Its voters mostly don't ride these buses, so the default costs those members little. City officials face riders directly. Expect the final share to fall below 40%, possibly close to 25%. This would change if rural members needed something the city controls, or if their voters relied on the buses.

> [!question] Step 4  
> Name one change to the *default*, made in advance of a future dispute, that would shift bargaining.

> [!check]- Answer & Why  
> Example: "The old shares continue until a new agreement is signed." A lapse would then cost the city nothing right away, and the assembly, which wants a lower share, would be the side needing agreement. This changes bargaining without changing anyone's preferred share. It also has a cost: an outdated arrangement could persist for years.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a default that never actually happens can still decide who wins a negotiation.

> [!check]- Answer & Why  
> Each actor judges every offer against what they would get with no agreement. An actor for whom the default is tolerable can refuse more offers, so others must concede to win its consent. This works through expectation, whether or not the deadline is ever missed. If your answer only said "the default is what happens if talks fail," add the link to *how cheap it is to say no*.

> [!question] 2. Discrimination  
> A parliament has 100 seats and needs 51 votes for a bill. A governing coalition holds Party A (45), Party B (8), and Party C (7). The opposition (40) will vote no.
>
> (i) Which single parties are veto players?  
> (ii) Party C quits the coalition and now votes no. What changes?

> [!check]- Answer & Why  
> (i) **Only Party A.** Without B, A + C = 52. Without C, A + B = 53. Either can be replaced by the other, though A needs *at least one* of them. Without A there are only 15 votes.
>
> (ii) A + B = 53, and A alone has 45. **Party B becomes a veto player.** Its bargaining position improves even though it gained no seats. A coalition breakdown can change the list of required consents.

> [!question] 3. Novel transfer  
> A 100-seat parliament must pass a budget by December 31, or it is dissolved and an election is held. The Lead Party (46 seats) governs with the Farm Party (8). The opposition (46) has committed to voting no. The Farm Party demands a costly fuel rebate for farmers. Polls show the Lead Party gaining, and the Farm Party at 3%, below the 5% of the vote needed to win any seats.
>
> Diagnose the veto players, default, incentives, and likely bargaining. Then say what would reverse your prediction.

> [!check]- Answer & Why  
> **Veto players:** Lead Party and Farm Party, since 46 and 8 are each short of 51 alone and the opposition is committed to no.
>
> **Default:** an election, which is a new event and not a continuation of anything.
>
> **Incentives:** the Farm Party risks losing every seat, while the Lead Party may gain. The rebate is a concentrated benefit for the Farm Party's supporters with a diffuse cost to taxpayers.
>
> **Prediction:** the Lead Party can hold out, and the Farm Party is likely to accept a smaller rebate. It still needs something to show farmers, because surrendering completely could also cost it support.
>
> **Reversal:** if the Lead Party were collapsing in the polls and the Farm Party rising above 5%, the same default would favour the Farm Party. The demand alone does not tell you who is strong.

> [!question] 4. Spiral link  
> A clinic expansion is stuck for a year because the upper house will not approve it. It finally passes, but no clinics open because the health agency cannot recruit nurses. Name the failure at each stage. Would removing a veto player fix the second?

> [!check]- Answer & Why  
> The year of refusal delayed adoption. While it lasted, it was an **adoption failure** (deadlock). The unopened clinics are a **delivery failure**. Removing a veto player would not recruit a single nurse. Delivery depends on whether the people and organization doing the work have the staff, skills, money, and reasons to do it. Diagnose the stage before proposing the remedy.

### Retention Anchors

**Primitives**

- **Veto player:** an actor whose consent is required for this change.
- **Default outcome:** what happens without all the required consents.
- **Deadlock:** no proposal gets every required yes, so the default applies.

**Causal edges**

- Procedure → who must consent
- Default → what each offer is compared with
- Cheaper refusal → more bargaining strength
- Coalition change → possibly a different set of veto players
- Budget adoption failure → possible delivery failure in services

**Refuted**

- "Deadlock is just childishness." Refusal can follow from coherent incentives.
- "Failed talks change nothing." Find the default.
- "The constitution settles who holds power." Check rules, laws, and interpretations too.
- "An agency can manage its way around a lapse like a firm." Its spending needs legal permission.

**Four-question recall:** *Who must say yes? What happens if they don't? Who can bear that longer? What would change the answer?*
