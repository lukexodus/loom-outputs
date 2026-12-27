## Chapter 8 Synthesis: Auditing High-Stakes Memos Unaided

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Memo recommends an action"] --> B["Rebuild the decision:<br/>all, part, nothing;<br/>who pays, who can recover"]
    B --> C["Ledger:<br/>where each number came from"]
    C --> D["Probability as a range:<br/>base rate plus evidence"]
    D --> E["Expected value<br/>and flip points"]
    B --> F["Ruin test:<br/>repetition, compounding,<br/>shared causes, tails"]
    D --> F
    E --> G{"What can break<br/>the choice?"}
    F --> G
    G -->|"Flip point inside range"| H["Cheap test<br/>or staged step"]
    H -->|"Result updates the odds"| D
    G -->|"Path to ruin"| I["Cap the loss<br/>or decline"]
    I -->|"Re-test the repair"| F
    G -->|"Neither"| J["Verdict: action, odds,<br/>flip points, downside bearer"]
    J --> K["Score the dated claim later"]
    K -->|"Corrects future confidence"| D
```

### Side-by-Side Discrimination Table

| A vs B | Use A when | Use B when | Failure if confused |
| --- | --- | --- | --- |
| **Expected value** vs **time average** | Bets are small, numerous, independent and survivable | One party's results compound across rounds | A positive average hides a shrinking typical path |
| **Stated confidence** vs **hit rate** | Recording what the forecaster claims | Deciding how much weight the claim earns | A firm tone becomes a probability |
| **Detection rate** vs **chance given a flag** | Asking how often bad cases get flagged | Asking how often flagged cases are bad | False alarms and the base rate vanish |
| **Independent failures** vs **shared cause** | Nothing important links the failures | One event can hit several at once | Multiplying small chances makes ruin look nearly impossible |
| **Thin tail** vs **fat tail** | Evidence shows extremes fade very quickly | Cascades or shared forces can produce huge outcomes | Protection looks wasteful until it is needed |
| **Probability range** vs **deep uncertainty methods** | Each end of the range has a reason | No probabilities can be defended | Invented precision drives the verdict |
| **Flip point** vs **best estimate** | Finding what would change the action | Stating what you currently believe | The memo never shows how fragile it is |
| **Decision quality** vs **outcome quality** | Judging what was knowable at the time | Recording what happened, for later scoring | Lucky bad choices get repeated |

### Interleaved Practice Set

> [!question] Problem 1: The flagged supplier  
> A memo says: "Our screen catches 90% of bad suppliers. It flagged this one, so it is 90% likely to be bad. Drop it."
>
> About 5% of suppliers are bad, and the screen flags 10% of good ones. Keeping a bad supplier loses 400,000. Dropping any supplier costs 100,000. An audit costs 20,000, causes no harmful delay, and (assume) is always right.
>
> What should be done?

> [!check]- Answer & Why  
> **Count 1,000 suppliers.** 50 are bad and 45 of them are flagged. 950 are good and 95 of them are flagged. So the chance of bad given a flag is 45 / 140, about **32%**, not 90%.
>
> **Compare expected losses.**
>
> - Keep: 0.321 × 400,000 ≈ 128,600
> - Drop: 100,000
> - Audit, then drop only if bad: 20,000 + 0.321 × 100,000 ≈ **52,100**
>
> **Verdict:** audit first.
>
> **Why:** without the audit, dropping beats keeping because 32% is above the flip point of 100,000 / 400,000 = 25%. The memo's action beats keeping, but its reasoning is wrong and it left out the best of these options.

> [!question] Problem 2: The treasury loop  
> "Each round, our venture gains 50% or loses 40%, with equal odds. The average is +5%, so we should reinvest the whole treasury every round." The treasury also funds payroll.
>
> Audit the claim. Compare staking all, half and a quarter.

> [!check]- Answer & Why
>
| Stake | Win / loss multiplier | Average per round | Typical growth per round |
| --- | --- | --- | --- |
| All | 1.50 / 0.60 | +5% | √0.90 − 1 ≈ **−5.1%** |
| Half | 1.25 / 0.80 | +2.5% | √1.00 − 1 = **0%** |
| Quarter | 1.125 / 0.90 | +1.25% | √1.0125 − 1 ≈ **+0.6%** |
>
> After five wins and five losses, the all-in treasury holds 0.9⁵ ≈ 59% of its start.
>
> **Verdict:** reject all-in. Of these three, a quarter has the best typical growth. Set a payroll reserve aside first, and ask where "equal odds" came from.
>
> **Why:** results multiply, so the average across many possible treasuries is not what one treasury typically experiences.

> [!question] Problem 3: Three sites, one update  
> "Each of our three sites fails in a given year with 2% probability. All three failing is 0.02³, which is negligible. Six clean years confirm it."
>
> You learn that a bad software update reaching all sites has about a 1% annual chance of taking all three down. The 2% per-site figure already includes this. What changes over 10 years?

> [!check]- Answer & Why  
> **The memo's model:** 0.02³ = 0.000008 per year, or about 0.008% over 10 years.
>
> **With the shared cause:** the annual chance of losing all three is about 1%, roughly 1,250 times higher. Over 10 years it is 1 − 0.99¹⁰ ≈ **9.6%**.
>
> **The clean record:** at 1% per year, six clean years happen about 0.99⁶ ≈ 94% of the time. They are expected even if the danger is real.
>
> **Repair:** stagger updates, keep a rollback path, and consider one site on a separate system. Then ask what the repaired sites still share.
>
> **Why:** the same 2% average per site can carry very different joint risk.

> [!question] Problem 4: The confident launch  
> A director is "90% confident" demand will be high. Of 20 earlier calls she made at 90%, 12 came true.
>
> A full launch gains 800 if demand is high and loses 500 if low. A half launch gains 400 or loses 250. Not launching changes nothing, assuming current business continues. The firm fails if it loses more than 450.
>
> Write the verdict.

> [!check]- Answer & Why  
> **Odds:** use about 60% as a starting estimate. A range of 40% to 80% is a judgment call, reflecting only 20 calls and doubt about how similar they were to this one.
>
| Option | Expected value at 60% | Worst case |
| --- | --- | --- |
| Full | +280 | −500, firm fails |
| Half | +140 | −250, firm survives |
| None | 0 | 0 |
>
> **Flip point:** both launches beat doing nothing on average above 500 / 1,300 ≈ 38%.
>
> **Verdict:** *Launch at half scale now. I believe demand will be high at about 0.6. Stop if early sales show low demand.* The team and owners bear up to 250 of loss.
>
> **What would change it:** evidence putting demand below 38% means do not launch. A loss cap that keeps a full launch survivable would reopen that option. Agree in advance what "low early sales" means, with a number and a date.
>
> **Why:** correcting the overconfidence does not reverse the sign of the expected value. The full launch fails on survival.

### Novel Transfer Challenge

> [!question] The fish pond cooperative  
> Forty households share one water source. Each now raises a fish strain that multiplies its working capital by 1.10 per season (treat this as reliable).
>
> A memo proposes that **everyone switch entirely** to a new strain:
>
> - A normal season multiplies capital by 1.50.
> - A disease season multiplies it by 0.20.
> - The hatchery is "95% confident" disease risk is only 10% per season, citing two clean seasons.
> - "The average multiplier is 1.37, and with 40 households the risk is spread."
>
> A household whose capital falls below half its current level cannot restock. You may assume a household can divide its capital between the strains.
>
> Audit the memo and write a verdict.

> [!check]- Answer & Why  
> **1. Real decision.** The options include switching nothing, a quarter, half or everything. Households bear the loss and may not recover.
>
> **2. Probability.** "95% confident" is not a track record. Even if the true risk were 20%, two clean seasons would occur 0.8² = 64% of the time. Treat 5% to 30% as an illustrative range until there are records from comparable ponds.
>
> **3. Spreading.** The households share water and would share a strain. Disease could reach all 40 together, so their number alone does not diversify it.
>
> **4. Ruin.** Under a full switch, one disease season leaves 0.20, so the household is out. At 10% per season, with independent seasons, the chance of at least one in five seasons is 1 − 0.9⁵ ≈ **41%**. The 1.37 average hides this.
>
> **5. Compare shares.**
>
| Share switched | Normal / disease | Average at 10% | Consecutive disease seasons survived |
| --- | --- | --- | --- |
| None | 1.10 / 1.10 | 1.10 | Not affected |
| Quarter | 1.20 / 0.875 | 1.17 | 5 |
| Half | 1.30 / 0.65 | 1.24 | 1 |
| All | 1.50 / 0.20 | 1.37 | 0 |
>
> The survival column starts from current capital with no good seasons in between.
>
> **6. Flip point.** For a quarter share, typical growth beats the old strain when disease risk is below about **28%**. This solves 0.72 × 1.2 and 0.28 × 0.875 as a weighted geometric mean of about 1.10. The top of the range, 30%, is just past it, so the case is not airtight.
>
> **Defensible verdict:** *Do not switch everything. Trial at most a quarter share in a few separated ponds. I believe seasonal disease risk is somewhere from 5% to 30%. Stop if disease appears, and expand only after records from more seasons and comparable farms support it.*
>
> **What would change it:** evidence of risk above about 28%, disease persisting between seasons, or spread into the old strain would argue for not switching. The last would break the assumed reliable 1.10.
>
> **Strongest rival:** "A small trial gives up income that poor households need now." That is a real cost. The answer is that a full switch risks their ability to earn in any later season.
>
> **Why:** this needs the whole chapter: options, the source of the odds, a shared cause, compounding with a ruin threshold, and a flip point.
