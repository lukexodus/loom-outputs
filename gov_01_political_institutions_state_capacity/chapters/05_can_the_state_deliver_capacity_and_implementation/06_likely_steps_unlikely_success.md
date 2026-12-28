## Likely Steps, Unlikely Success

### Advance Organizer

**Goal:** Given a reform that must clear several steps in a row, estimate how often it gets all the way through, and show where the losses happen.

**What you bring:**

- From *Oakland's Chain of Clearances*: a funded program can still have to pass a long line of separate approvals (**clearance points**), with delay building along the way.
- From *Counting Who You Need*: before predicting a decision, you count how many "yes" votes it takes. In a chain, **every step needs its yes**, with no spares.

**Use this procedure when** success requires step 1 **and** step 2 **and** step 3, and so on. It applies to **delivery** (carrying a policy out) after the policy has been adopted.

> [!question] Entry Prediction  
> A government funds new school roofs. Each roof project must pass ten steps, and each step succeeds 90% of the time. Out of 100 projects, about how many end with a finished roof?
>
> (a) 90 (b) 50 (c) 35 (d) 0
>
> Commit to an answer and a one-line reason before opening.

> [!check]- Answer & Why  
> **(c), about 35.** Answer (a) treats one step's odds as the whole program's odds. Answer (d) subtracts 10 projects at each of ten steps, but later steps have fewer than 100 projects left to lose. The worked example shows each loss.

### Conceptual Why + Worked Example

#### Two new tools

**Per-step success rate:** of the attempts that *reach* a step, the share that get through it. If 90 of every 100 arrivals pass, the rate is 90%, and the other 10% **stall** (stop there).

**Multiplying across steps:** each rate applies only to what survived the steps before it. So you take a share of a share of a share.

#### Worked example: the school roofs

This case is invented, and so are its numbers. The ten steps are:

1. The national ministry releases money.
2. The finance office approves the transfer.
3. The regional government budgets it.
4. The regional council votes yes.
5. The local government files a site plan.
6. A career engineer signs off.
7. The land records check out.
8. A contractor wins the bid.
9. A building permit is issued.
10. The crew finishes and passes inspection.

**Move 1: Start with 100 attempts.** *Why:* "65 of 100 projects stalled" is easier to picture than a string of percentages.

**Move 2: At each step, remove the share that stalls from those still moving.** *Why:* a project stopped at step 2 never gets to try step 3.

| Step | Arrive | Stall (10% of arrivals) | Pass |
| --- | --- | --- | --- |
| 1 | 100.0 | 10.0 | 90.0 |
| 2 | 90.0 | 9.0 | 81.0 |
| 3 | 81.0 | 8.1 | 72.9 |
| 4 | 72.9 | 7.3 | 65.6 |
| 5 | 65.6 | 6.6 | 59.0 |
| 6 | 59.0 | 5.9 | 53.1 |
| 7 | 53.1 | 5.3 | 47.8 |
| 8 | 47.8 | 4.8 | 43.0 |
| 9 | 43.0 | 4.3 | 38.7 |
| 10 | 38.7 | 3.9 | **34.9** |

Figures are rounded, so a row may look off by 0.1. A fraction of a project is an average over many tries.

```mermaid
flowchart TD
    A["100 roof projects start"] -->|"Step 1: 90 percent of 100 pass"| B["90 still moving"]
    A -.->|"10 stall"| X["Stalled projects: about 65 in all"]
    B -->|"Step 2: 90 percent of 90 pass"| C["81 still moving"]
    B -.->|"9 stall"| X
    C -->|"Step 3: 90 percent of 81 pass"| D["About 73 still moving"]
    C -.->|"About 8 stall"| X
    D -->|"Steps 4 to 10: same rule"| E["About 35 finished roofs"]
    D -.->|"About 38 stall"| X
```

**Move 3: Read the survivors as odds.** About 35 of 100 finish, so one project has roughly a 35% chance.

**The shortcut.** 90% is $0.9$. Writing $0.9^{10}$ means ten copies of $0.9$ multiplied together:

$$
0.9^{10} \approx 0.35
$$

For steps with different rates, multiply each in turn. Here $r_1$ is the rate at step 1, and $n$ is the number of steps:

$$
\text{chance of clearing every step} = r_1 \times r_2 \times \cdots \times r_n
$$

#### Why "90% per step, so about 90% overall" is wrong

The 90% at step 2 is 90% **of the 90 who arrived**, which is 81. Each new step takes another bite. No official has to be ignorant of the goal or opposed to it: a chain of mostly successful steps can still mostly fail.

#### Back to Oakland

Pressman and Wildavsky's study counted 30 decision points requiring 70 separate agreements. Their arithmetic showed that even at 99% per agreement, overall success fell below half, and at 90% it fell below 1 in 1,000. These are illustrations of the logic, not measured rates for each office. [scribd](https://www.scribd.com/document/536268875/Book-Review-Pressman2)

### Faded Example

> [!question] Fill the gaps: flood-damage home repairs  
> Each repair must clear four steps. Start with 100 damaged homes.
>
| Step | Rate | Arrive | Pass |
| --- | --- | --- | --- |
| Inspector visits | 90% | 100 | 90 |
| Regional office approves | 80% | 90 | 72 |
| Local office releases money | 70% | ___ | ___ |
| Contractor finishes repair | 50% | ___ | ___ |
>
> 1. Complete the table.
> 2. State the chance that one home gets repaired.
> 3. You can raise **one** rate by 10 points. Choose the inspector (90% to 100%) or the contractor (50% to 60%).

> [!check]- Answer & Why
>
> 1. Money step: **72 arrive, 50.4 pass**. Contractor step: **50.4 arrive, 25.2 pass**.
> 2. About **25%**. This is half the lowest single rate, because three other steps had already thinned the pool.
> 3. **The contractor.** It gives $0.9 \times 0.8 \times 0.7 \times 0.6 \approx 30$ homes. A perfect inspector gives only 28.
>
> *Why:* going from 50 to 60 makes the final result one fifth bigger. Going from 90 to 100 makes it only about one ninth bigger. The same 10-point gain is worth more at the **weakest link**. This compares benefits only; a real choice also needs the cost of each fix.

### Boundary Conditions & Failure Modes

**1. Linked steps.** Suppose the same engineer gives two sign-offs, each approved 90% of the time overall. Someone who passed the first may be nearly certain to pass the second. Multiplying $0.9 \times 0.9$ would then be too gloomy. *Fix:* always use the rate **among those who actually arrived**.

**2. Second tries.** A stall need not be permanent. Suppose each stalled project gets one retry that also works 90% of the time. Each step now passes 99 in 100, and ten steps pass about 90. That is a generous assumption, and retries take time. Later work on the Oakland logic found that persistence and bundling approvals together can make the outlook much more hopeful. [cambridge](https://cambridge.org/core/journals/journal-of-public-policy/article/abs/pressmanwildavsky-paradox-four-addenda-or-why-models-based-on-probability-theory-can-predict-implementation-success-and-suggest-useful-tactical-advice-for-implementers/9A5E9C6BE00967BB0C27236A16E95014)

**3. Either-or routes.** If *either* of two offices can approve, a project stalls there only if both routes fail. Do not treat the two offices as two required steps.

**4. Guessed rates.** A critic of the model argued that its probability figures had no evidence behind them. Try a range. Over ten steps, 85% per step yields about 20 successes in 100, while 95% yields about 60. [cambridge](https://cambridge.org/core/journals/journal-of-public-policy/article/abs/improbable-implementation-the-pressmanwildavsky-paradox-revisited/285FFE77B62DBE174EFDF725A9719AE6)

**5. No diagnosis.** The arithmetic shows *how much* is lost at a step, not *why*. You still have to ask whether there is a veto player, a gap between what a boss wants and what the worker does, or a shortage of skills. And if officials are rewarded for a high pass rate, watch for rubber-stamping (**Goodhart's Law**: a measure used as a target stops measuring well).

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: medicine to a rural clinic  
> A shipment must clear six steps, each with an 80% success rate. Out of 100 shipments, how many arrive? At which step do fewer than half remain?

> [!check]- Answer & Why  
> $100 \rightarrow 80 \rightarrow 64 \rightarrow 51 \rightarrow 41 \rightarrow 33 \rightarrow 26$
>
> About **26 arrive**, and the count drops below half at **step 4**. Each step removes one fifth of the shipments still moving, not 20 of the original 100.

> [!question] Transfer: a family benefit  
> A family must complete seven steps in a row, from finding the form to receiving a payment card. Each has a 90% rate. A minister says, "So about 90% of applying families get paid."
>
> 1. Test the claim.
> 2. Compare Plan A (keep seven steps, raise each to 95%) with Plan B (cut to four steps, each still 90%).
> 3. Name one fact you would check before trusting your comparison.

> [!check]- Answer & Why
>
> 1. $0.9^7 \approx 0.48$. About **48 in 100** get paid. The minister quoted one step's rate as the rate for all seven together.
> 2. Plan A: $0.95^7 \approx 0.70$. Plan B: $0.9^4 \approx 0.66$. **A comes out slightly ahead**, and both are large gains. Small improvements at every step add up through multiplication, just as small losses do.
> 3. Any one of these works. Can families retry a failed step? Are the rates measured among families who reached each step? Under Plan B, are three steps really gone, or packed into the other four and making them harder? Can the agency actually achieve 95% everywhere?

### Retention Anchors

**Decision trigger:** When you see "first this, then this, then this," count the required steps before judging the odds.

**Procedure:** List the steps → assign each a rate among arrivals → start with 100 → remove the stalls step by step → read the survivors.

**Invariants** (things that stay true):

- A chain's success chance is never higher than its lowest per-step rate.
- Adding a required step below 100% lowers the result, if the other rates stay the same.

**Error traps:**

- Quoting a typical step's rate as the whole program's rate.
- Subtracting the same number of projects at every step.
- Treating either-or routes as if both were required.
- Forgetting retries or links between steps.
- Treating guessed rates as measured facts.

**One picture to keep:** 100 start, each of ten steps keeps nine in ten, and about 35 finish.
