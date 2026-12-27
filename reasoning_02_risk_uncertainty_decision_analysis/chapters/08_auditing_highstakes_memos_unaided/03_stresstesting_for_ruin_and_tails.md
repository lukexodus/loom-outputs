## Stress-Testing for Ruin and Tails

### Advance Organizer

**Goal:** given a high-stakes memo, decide whether its plan survives three stresses:

1. **Repeated exposure:** the same risk is faced again and again.
2. **A common cause:** one event makes several bad things happen together.
3. **A fatter tail:** very large losses are more likely than the memo assumes. The "tail" is the far end of the range of possible outcomes.

**When to use it:** when some outcome could end the game (bankruptcy, closure, irreversible harm), or when the plan leans on "that would almost never happen."

**Quick refreshers**

| Earlier unit | What you need from it |
| --- | --- |
| Reconstructing the Real Decision (ch08.it01) | Restate the memo as choices, chances and consequences, including unstated choices. |
| Flip Points (ch02.it05) | A flip point is the value of an input at which the conclusion changes. |
| Sharing Risk and Hidden Common Causes (ch05.it05) | Spreading risk helps much less when one cause hits everything. |
| When the Average Will Not Settle (ch06.it04) | With very heavy tails, a running average can keep jumping instead of settling. |
| Reading Tail Summaries (ch06.it06) | "Exceeded 1% of the time" says nothing about *how far* beyond that the loss goes. |

> [!question] Entry Prediction  
> Once a year for 20 years you play a game. With 96% chance you collect a prize. With 4% chance you lose everything and are out for good. The most likely result of *every single year* is a win. What is your chance of still playing after 20 years: about 96%, 80% or 44%?

> [!check]- Answer & Why  
> About **44%**. You must survive every year, so the chances multiply: $0.96^{20} = 0.442$. The most likely outcome of one year says little about the whole run. As in Ruin and Repeated Exposure (ch05.it03), ruin is absorbing: later prizes cannot repair it.

### Conceptual Why + Worked Example

A memo usually describes one year, one project or one "expected" case. A **stress test** deliberately pushes on the plan to find where it breaks.

Picture an engineer who does not stop at the expected traffic, but loads a model bridge with heavier and heavier trucks.

<!-- tapestry-visual:start id=ch08.it03.v1 -->
![An engineer places a heavy toy truck on a model bridge while a partly hidden joint beneath the deck starts to crack. Smaller trucks that the bridge carried safely sit nearby.](Attachments/ch08_it03_v1.jpg)
*Carrying the expected load does not show where the structure breaks.*
<!-- tapestry-visual:end id=ch08.it03.v1 -->

The bridge is the plan, the **expected load** is the memo's likely scenario, the **heavier test load** is each stress, the **hidden weak joint** is something the plan quietly depends on, and the **first crack** is the point of ruin.

The analogy breaks in one important place. A physical test *discovers* how strong a joint really is. A paper stress test only shows what follows from the numbers you feed it, so those numbers need reasons.

#### The procedure

| Step | Action | Why it works |
| --- | --- | --- |
| 1. Ruin screen | Mark the **ruin line** (the loss you cannot recover from). Find every path that crosses it. | An average can hide a path that ends everything. |
| 2. Repeat | Compound the yearly ruin chance over the whole horizon. | Small chances accumulate. |
| 3. Common cause | Ask what single event could hit several "independent" parts. | Multiplying chances is only valid under independence. |
| 4. Tail-assumption check | Name what the memo assumes about very large losses, test it, then use a heavier tail. | Extreme cases carry much of the danger. |
| 5. Flip points under heavier tails | Find the input value at which the plan stops passing. | Your stress numbers are uncertain, so show how much they matter. |

Steps 1 and 2 together form the **ruin screen**. You also need a limit for how much ruin chance is tolerable. That limit is a value choice made before looking at results, ideally by those who bear the loss. It is not a mathematical fact.

#### The memo

> "Drop flood cover on our three riverside warehouses and save $800,000 a year. Each warehouse has a 4\% yearly chance of flooding, costing $4M. In the most likely year, nothing floods."

Added details: the horizon is 20 years, the cash reserve is $10M, savings are paid out to the owners each year, the reserve is restored before the next year, and the owners' limit is **at most a 2% chance of ruin over 20 years**.

**First, check what the memo gets right.**

- A year with no floods has chance $0.96^3 = 88.5\%$.
- Expected flood loss is $3 \times 0.04 \times 4 = 0.48$ million a year.
- Dropping cover therefore gains $320,000 a year *on average*, or $6.4M over 20 years if the firm keeps going.

*Rationale:* this is the strongest form of the case. Stress it only after you can state it fairly.

#### Steps 1 and 2: ruin screen

The ruin line is a one-year loss above $10M. Two floods cost $8M, so the firm survives. Three cost $12M, so it closes.

The memo treats the warehouses as independent, so the yearly ruin chance is $0.04^3 = 0.000064$. Over 20 years:

$$
1-(1-0.000064)^{20} \approx 0.13\%
$$

**Result: passes.** *Rationale:* repetition alone does not sink the plan, *if* independence holds.

#### Step 3: common cause

All three sit on one river. Test the harshest simple version: a regional storm, with a 4% yearly chance, floods all three together.

```mermaid
flowchart LR
  D["Decision: flood cover?"] -->|"Keep, pay $0.8M a year"| K["Flood loss covered if insurer pays"]
  D -->|"Drop, save $0.8M a year"| S(("Shared storm this year?"))
  S -->|"4%"| R["All 3 flood: $12M exceeds $10M reserve. RUIN"]
  S -->|"96%"| C["Firm continues"]
  C -.->|"next year, up to 20 years"| S
```

Each warehouse still floods 4% of the time, and expected loss is still $0.04 \times 12 = 0.48$ million. **The average has not moved.** But the 20-year ruin chance is now

$$
1-0.96^{20} = 55.8\%
$$

**Result: fails.** More than half of firms like this would close, so the *typical* firm is ruined even though the *average* calculation shows a gain. One firm lives through one sequence of years. It cannot collect the average of many firms. This is the non-ergodic trap.

**How much sharing is enough to fail?** The yearly ruin chance $p^*$ that just reaches the limit satisfies $1-(1-p^*)^{20} = 0.02$, so

$$
p^* = 1 - 0.98^{1/20} \approx 0.10\%
$$

That is about 1 year in 990. You do not need every flood to be shared. If roughly 1 flood in 40 comes from a storm that hits all three, the plan already fails.

#### Step 4: tail-assumption check

Suppose the author replies: "We will arrange guaranteed credit and raise the reserve to $24M, twice the worst case. We are 99\% confident no storm costs more than $12M."

Ask three questions.

**What is assumed?** A hard ceiling of $12M.

**Does the way losses arise support it?** A bell-shaped pattern suits a sum of many small, independent effects. A flood is one shared force, and losses can cascade: water cuts power, stock spoils, customers leave. That is grounds to test a fat tail.

**Has this confidence been earned?** Of the team's last 20 "99% confident" loss ceilings, 4 were exceeded. Their hit rate is 80%, not 99%. Confidence has not tracked accuracy.

Now use outside evidence. In a reference class of 20 shared floods at comparable firms, 5 cost more than the equivalent of $12M, which is 1 in 4. Apply a **power-law doubling rule**: each time the loss size doubles, divide the chance of exceeding it by a fixed number. Try two values, since you do not know which is right.

| A shared storm costs more than | Chance if ÷4 per doubling | Chance if ÷2 per doubling (heavier) |
| --- | --- | --- |
| $12M | 1/4 | 1/4 |
| $24M | 1/16 | 1/8 |
| $48M | 1/64 | 1/16 |
| $96M | 1/256 | 1/32 |
| $192M | 1/1,024 | 1/64 |

For contrast, a bell curve centred on $12M with a standard deviation of $2M would put $24M six standard deviations out, about 1 chance in a billion per storm. The ÷4 tail says 1 in 16. The choice of shape drives the answer.

With the $24M reserve:

| Tail | Yearly ruin chance | 20-year ruin chance | Against 2% limit |
| --- | --- | --- | --- |
| ÷4 | $0.04 \times \tfrac{1}{16} = 0.25\%$ | 4.9% | Fails |
| ÷2 | $0.04 \times \tfrac{1}{8} = 0.5\%$ | 9.5% | Fails |

#### Step 5: flip points under heavier tails

To pass, yearly ruin must stay below 0.10%. With storms at 4%, the share of storms exceeding the reserve must be below $0.10/4$, about **1 in 40**.

- Under ÷4, $24M fails and $48M passes, so the reserve flip point lies between them.
- Under ÷2, $96M fails and $192M passes. The flip point is at least twice as high as the ÷4 case could ever require.

Also, under an unlimited ÷2 tail the average loss never settles, so "$320,000 gain on average" loses its footing.

**Stress results:** repetition passes under independence; common cause fails; the enlarged reserve fails under both fatter tails. "Nothing floods in the most likely year" was true and did not protect the plan.

### Faded Example

> "Cancel the backup generators at our two server sites and save $450,000 a year. Each site has a 5\% yearly chance of a power failure costing $3M. The failures are independent."

Horizon 10 years; reserve $5M, restored yearly with savings paid out; limit **5% over 10 years**.

**Done for you**

- Expected loss is $2 \times 0.05 \times 3 = 0.30$ million, so the average gain is $150,000 a year.
- Only a double failure ($6M) crosses the ruin line.
- Under independence: $0.05^2 = 0.25\%$ a year and $1-0.9975^{10} = 2.5\%$ over 10 years. Passes.

> [!question] Fill the missing steps  
> **Common cause:** both sites use one power grid. A grid failure (3% a year) takes down both. Separately, each site has its own 2% yearly failure chance.
>
> - (a) What is each site's total yearly failure chance?
> - (b) What is the yearly chance both are down? (Treat a double failure as ruin.)
> - (c) What is the 10-year ruin chance, and does it pass?
>
> **Fatter tail:** the author raises the reserve to $12M. In a reference class, 1 in 5 grid failures costs more than $6M, and the chance halves with each doubling of size.
>
> - (d) Find the yearly and 10-year ruin chances.
>
> **Flip point:**
>
> - (e) Keeping that tail, what yearly grid-failure chance would push 10-year ruin to 5%?

> [!check]- Answer & Why
>
> - **(a)** $1-(0.97 \times 0.98) = 4.94\%$. A site stays up only if *both* causes miss it. This is close to the memo's 5%, so the memo could have the single-site figure right and still be badly wrong about the pair.
> - **(b)** $0.03 + 0.97 \times 0.02^2 = 3.04\%$. Add the grid path to the path with no grid failure but two separate ones.
> - **(c)** $1-(1-0.030388)^{10} \approx 26.6\%$. **Fails.** The shared cause made double failure about 12 times as likely.
> - **(d)** Exceeding $12M has chance $\tfrac15 \times \tfrac12 = \tfrac1{10}$ per grid failure. Yearly ruin is $0.03 \times 0.1 = 0.3\%$, and 10-year ruin is about 3.0\%. **Passes.** Two separate failures cost only $6M, which the new reserve covers.
> - **(e)** $p^* = 1-0.95^{1/10} \approx 0.51\%$ a year. Since ruin is one tenth of the grid-failure chance, the flip point is about **5.1%**, against an assumed 3%. A stress can show that a repaired plan survives, and by what margin.

### Boundary Conditions & Failure Modes

| Situation | How the procedure can mislead | What to do |
| --- | --- | --- |
| No path reaches ruin, even when losses repeat | Forcing a disaster story onto a small, recoverable bet | Say the ruin screen is clear; expected value may be a sound guide. |
| No defensible probability (deep uncertainty) | Invented figures look precise | Report flip points and say the chances are unknown. |
| An extreme tail with no mechanism or evidence | Any plan can be made to fail | Give a reason for the stress and try more than one tail. |
| A real, documented ceiling on loss | An unlimited power law overstates danger | Verify the ceiling, then stop the tail there. |
| Damage carries over between years | Restarting with a full reserve understates ruin | Track the reserve year by year, for example in a simulation loop. |
| The protection shares the cause | The insurer or backup fails in the same storm | Stress the protection too. |
| "It has never happened" | Zero observed failures is read as zero chance | Ask how many chances there were to observe one. |
| Only the proposal is screened | Keeping the old plan may also carry ruin | Screen every choice, including doing nothing. |

A failed stress rejects the plan *as specified*. A different choice, such as buying cover only for very large losses, might cap the downside. It needs its own screen.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> An events company runs two outdoor festivals on the same weekend on one coast.
>
> **Memo:** "Drop cancellation cover and save $150,000 a year. Each festival has an 8\% yearly chance of cancellation, costing $700,000, independently. We are 95% confident a fully cancelled weekend costs no more than $1.4M."
>
> **Facts:** horizon 5 years; reserve $1M, restored yearly with savings paid out; limit 5% over 5 years.
>
> - A tropical storm, 6% a year, cancels both. Each also has a separate 2% chance of cancellation for its own reasons.
> - Of the team's last 12 "95% confident" cost ceilings, 3 were exceeded.
> - In a reference class, 1 in 4 storm cancellations cost more than $1.4M. The chance halves with each doubling.
>
> Run all the stresses on the memo. Then test a revised $2.8M reserve and find its flip point for the storm chance.

> [!check]- Answer & Why  
> **The memo's case:** expected loss is $2 \times 0.08 \times 0.7 = 0.112$ million, an average gain of $38,000 a year. A year with no cancellation has chance $0.92^2 = 84.6\%$.
>
> **Repetition:** ruin needs both cancelled ($1.4M). $0.08^2 = 0.64\%$ a year gives 3.2% over 5 years. Passes, assuming independence.
>
> **Common cause:** both cancel with chance $0.06 + 0.94 \times 0.02^2 = 6.04\%$ a year, giving about 26.8% over 5 years. **Fails.**
>
> **Confidence check:** 9 of 12 ceilings held, a 75% hit rate against a claimed 95%. The sample is small, but 3 misses is far above the 0.6 expected. Do not treat $1.4M as a ceiling.
>
> **Revised reserve with a fat tail:** exceeding $2.8M has chance $\tfrac14 \times \tfrac12 = \tfrac18$ per storm. Yearly ruin is $0.06/8 = 0.75\%$, giving 3.7% over 5 years. **Passes.**
>
> **Flip point:** the yearly ruin limit is $1-0.95^{1/5} \approx 1.02\%$. The storm chance may rise to $1.02 \times 8 \approx 8.2\%$ before the plan fails. The margin over 6% is real but modest, and depends on the assumed tail.

> [!question] Transfer: no single blow can finish you  
> A charity's memo says: "Put the whole endowment in one venture each year. Half the time it multiplies our money by 1.8, half the time by 0.4. The average gain is 10% a year, and no single year can wipe us out."
>
> The charity must close permanently if its money falls below 20% of today's level. Look at 10 years. Does the plan pass? What changes if only a quarter of the money goes into the venture each year and the rest is held as cash?

> [!check]- Answer & Why  
> **The average is real:** $0.5 \times 1.8 + 0.5 \times 0.4 = 1.1$, and $1.1^{10} \approx 2.59$.
>
> **The typical path is not the average:** five good and five bad years give $1.8^5 \times 0.4^5 = 0.72^5 \approx 0.19$, below the 20% line. Paths with fewer good years end lower still, so at least half finish below it. **Fails.** The per-round growth factor is $\sqrt{0.72} \approx 0.85$.
>
> **Ruin can come early:** two bad years at the start leave $0.4^2 = 0.16$. That alone has a 25% chance, and closure is absorbing.
>
> **Quarter stake:** the yearly multipliers become 1.2 and 0.85. Since $1.2 \times 0.85 = 1.02$, the typical path grows to $1.02^5 \approx 1.10$. This removes the typical-path shrinkage, but a full ruin screen must still check bad runs, for instance by simulation.

### Retention Anchors

**Decision triggers**

| When the memo says | You ask |
| --- | --- |
| "In the most likely case..." | Which unlikely path ends the game? |
| "On average we gain..." | What happens to one player over the whole run? |
| "The chance of all failing is tiny" | What could make them fail together? |
| "Worst case" or "1-in-1,000" | Who set that, from what evidence, with what tail shape? |
| "We are 99% confident" | What was the hit rate of earlier 99% claims? |

**Invariants**

- Survival over $n$ independent, identical years is $(1-p)^n$.
- A common cause can leave the average unchanged while multiplying the ruin chance.
- A flip point depends on the tail shape you assumed, so state the two together.

**Error traps**

- Treating a fine most-likely scenario as a fine plan.
- Running each stress on the original plan and never re-testing the repair.
- Using a bell curve for losses driven by shared forces or cascades.
- Reading a stated confidence level as a measured accuracy.
