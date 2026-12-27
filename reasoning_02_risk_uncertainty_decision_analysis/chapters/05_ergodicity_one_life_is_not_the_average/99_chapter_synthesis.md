## Chapter 5 Synthesis: Ergodicity: One Life Is Not the Average

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["A risky choice, repeated"] --> B{"Do results change the next stake, or can you be forced out?"}
    B -->|"No: same stakes, no forced exit"| C["One player's long-run average can match expected value"]
    B -->|"Yes"| D["Crowd average and one path can separate"]
    D --> E["Results multiply your wealth"]
    E --> F["Swings create volatility drag"]
    F --> G["Judge one path by its per-round growth factor"]
    D --> H["Some outcomes are absorbing"]
    H --> I["Survival chances multiply, so cumulative risk grows"]
    G --> J["Choose how much to stake"]
    I --> J
    J --> K["Split or pool the risk"]
    K -->|"Losses independent and affordable"| L["Fatal outcomes become rarer"]
    M["Hidden common cause"] -->|"Losses cluster"| N["Protection weakens"]
    K --> N
    N --> I
```

**The chapter in one line:** first ask whether the crowd average describes one path. If it doesn't, check growth, survival, stake size and shared causes.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | Failure if you mix them up |
| --- | --- | --- | --- |
| **Ensemble average** vs **time average** | You care about the total across many players | You care about one player over many rounds | A rising crowd mean hides that most players fall |
| **Average factor** vs **per-round growth factor** | You want the mean result across players in a round | You want the typical compounding path of one player | "+5% on average" is read as growth while the path shrinks |
| **Recoverable loss** vs **absorbing state** | You can still play and climb back | No return is possible | A game-ending outcome is treated as one more bad round |
| **Risk per exposure** vs **cumulative risk** | You face the risk once | You face it again and again | "Only 1% a year" sounds safe over a whole career |
| **Expected value** vs **growth factor** | Asking *whether* there is an edge | Asking *how much* of your wealth to stake | A good bet is staked so heavily that the typical path shrinks |
| **Pooling** vs **diversification** | People combine losses and share them by a rule | You split your own stake across separate bets | You assume you're covered without asking who pays, or from what |
| **Independent losses** vs **common cause** | One loss tells you nothing about the others | One event raises the chance of many losses | Many bets behave almost like one big bet |

### Interleaved Practice Set

> [!question] Problem 1: Two games that look alike  
> You start with 100 dollars. Each round is a fair coin flip.
>
> - **Game A:** win 50 dollars or lose 40 dollars.
> - **Game B:** your whole wealth rises 50% or falls 40%.
>
> Both offer +5 dollars expected value on the first round. Would you expect to be about 500 dollars ahead after 100 rounds in either game?

> [!check]- Answer & Why  
> **Game B: no.** A typical path has 50 wins and 50 losses. Each win-loss pair multiplies wealth by 1.5 × 0.6 = 0.9. After 50 pairs, 100 × 0.9⁵⁰ leaves about **0.52 dollars**. The crowd mean is about 13,150 dollars, pulled up by a few huge winners.
>
> **Game A: only if you can keep playing.** With enough spare cash to cover any losing streak, a typical 50/50 record gives 2,500 − 2,000 = **+500 dollars**.
>
> With only 100 dollars, two opening losses leave you 20 dollars, which can't cover the next 40-dollar loss. That happens 25% of the time. A forced exit breaks the match between one path and the expected value.
>
> **Why:** check both whether stakes change with wealth *and* whether you can be forced out.

> [!question] Problem 2: "Only 2%"  
> A delivery company has 500 riders. Each has a 2% chance per year of an injury that ends their riding career. The manager says, "That's about 10 a year. It's stable and we can plan for it." A new rider expects to work for 30 years. Is the manager's view enough for her?

> [!check]- Answer & Why  
> **No.** The figure of 10 a year describes the crowd of riders. She lives one path and must get through every year.
>
> Assuming the risk stays at 2% each year she is still riding:
>
> - Survival: 0.98³⁰ ≈ 55%
> - Cumulative risk: about **45%**
>
> Halving the yearly risk to 1% gives 0.99³⁰ ≈ 74% survival, so about **26%** cumulative risk.
>
> **Why:** the company can be right about its yearly total while each rider faces a large career-long risk. The injury is absorbing *for riding*, even if she can later do other work.

> [!question] Problem 3: The farm pool  
> 100 farms share losses equally. A farm that fails loses 20,000 dollars, and each member can afford to pay at most 4,000 dollars a year.
>
> - In a normal year (96% chance), each farm independently has a 5% chance of failing.
> - In a drought year (4% chance), each farm has a 60% chance of failing.
>
> The organizer says, "Ten years without trouble. Our share is about 1,000 dollars. We're safe." Evaluate this.

> [!check]- Answer & Why  
> **The claim is unsafe.**
>
> - **Normal year:** about 5 farms fail, so the share is about 1,000 dollars.
> - **Drought year:** about 60 farms fail, so the share is about 12,000 dollars. That is three times what members can pay.
>
> **The quiet record:** the chance of 10 drought-free years is 0.96¹⁰ ≈ 66%. A clean decade is quite likely even with this danger present.
>
> **The long run:** over 25 years, the chance of at least one drought is 1 − 0.96²⁵ ≈ **64%**.
>
> **What would help:** an outside backstop or insurer not exposed to the same drought, or a large enough reserve. Adding more farms in the same drought area would not fix it.

> [!question] Problem 4: Five baskets  
> You have 1,000 dollars in five positions of 200 dollars each. Every round, each position either gains 80% or loses 50%, with equal chances. You rebalance into five equal parts after each round.
>
> You later learn that **one shared coin flip decides all five**. What are you really staking, and what happens to the typical path over 10 rounds? What if you stake only half your wealth?

> [!check]- Answer & Why  
> You have **one bet with 100% of your wealth**, not five separate bets.
>
| Choice | Average factor | Per-round factor | Typical wealth after 10 rounds |
| --- | --- | --- | --- |
| All staked, shared flip | 1.15 | √(1.8 × 0.5) ≈ 0.949 | about 590 dollars |
| Half staked, shared flip | 1.075 | √(1.4 × 0.75) ≈ 1.025 | about 1,276 dollars |
>
> If the five flips had truly been independent, the per-round factor with everything staked would be about **1.11**, or about 2,800 dollars after 10 rounds (found by weighting all possible win counts).
>
> **Why:** the number of positions matters less than whether they can lose together. When they share a cause, control the *total* amount exposed to it.

### Novel Transfer Challenge

> [!question] The beekeeper's plan  
> A beekeeper's money is all in hives in one valley. In a good season (50%) the value of the hives doubles. In a bad season (50%) it falls 60%. Separately, there is a 3% chance per year of a pesticide event that kills every hive in the valley, and she could not afford to restart.
>
> She says: "My average growth is 20% a season, and I've had no wipeout in 8 years. I'll keep everything in bees." She plans to work for 20 more years, with one season per year.
>
> Diagnose her reasoning and design a safer plan.

> [!check]- Answer & Why  
> **1. The average is not her path.** The average factor is 1.2, but the per-season factor is √(2 × 0.4) ≈ **0.894**. Her typical path shrinks even before any pesticide event.
>
> **2. The wipeout risk builds up.** Over 20 years it is 1 − 0.97²⁰ ≈ **46%**. Eight quiet years prove little, since 0.97⁸ ≈ 78% of such stretches would be quiet.
>
> **3. Fix the stake size.** Suppose she keeps half her wealth in bees and half in safe savings, rebalancing each season. The factors become 1.5 or 0.7, giving √1.05 ≈ **1.025** per season, before pesticide losses. A wipeout now takes half her wealth, not all of it.
>
> **4. Fix the common cause.** She can split the bee half between two distant valleys. *If* their pesticide events are independent, the chance of losing both in the same year is 0.03² = 0.09%. This assumes she can restock a lost valley before another event.
>
> **5. Know what each fix does not do.** Two valleys may still share good and bad seasons, so splitting hives alone would not remove the volatility drag. Savings reduce that drag. A shared disease, queen supplier or regional heatwave could also hit both valleys.
>
> **A sound memo answer:** "Keep no more than half in bees, separate the sites, and check what could damage both." Half is not proven to be the best stake. With these season odds alone, the growth-maximizing stake is about one third, and extra wipeout risk argues for caution.
