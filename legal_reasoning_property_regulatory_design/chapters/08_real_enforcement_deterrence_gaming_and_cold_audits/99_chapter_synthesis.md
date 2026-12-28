## Chapter 8 Synthesis: Real Enforcement: Deterrence, Gaming, and Cold Audits

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    R["Written rule"] --> C{"Actor compares options"}

    B["Limited enforcement budget"] --> T["Targeted checks plus random floor"]
    I["Self-reports, whistleblowers, private claimants"] --> P
    T --> P["Real chance of being penalized: p"]
    H["Very harsh penalty"] -->|"officials may hesitate"| P

    L["Enforcement ladder with sound reset"] --> F["Penalty actually imposed and collected: F"]
    M["Limit on collectible money"] --> F

    P --> E["Expected penalty: p x F"]
    F --> E
    E --> C
    G["Gain from violating: G"] --> C
    N["Legitimacy, reputation, respect for law"] --> C

    C --> O1["Comply"]
    C --> O2["Violate openly"]
    C --> O3["Evade or conceal"]
    C --> O4["Game a threshold or metric"]
    C --> O5["Exit or switch category"]

    O2 --> W["Where does the harm go?"]
    O3 --> W
    O4 --> W
    O5 --> W
    W --> X["Redesign: weigh gain against cost and new gaps"]
    X -->|"second-round responses"| R
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode if you mix them up |
| --- | --- | --- | --- |
| **Evasion** vs. **gaming** | The rule's words are broken and the breach is hidden | The words are met but the purpose is missed | Raising fines against someone who is not breaking the rule |
| **Gaming** vs. **real compliance** | The measured number improves but the harm does not | Behavior changes and the harm actually falls | Treating every change in behavior as cheating |
| **Regulatory arbitrage** vs. **exit** | The same practical result continues under a lighter-ruled label, form or place | The actor moves outside the rule's reach, for example into an informal market (the two can overlap) | Counting a smaller registry as less harm |
| **Raising $F$** vs. **raising $p$** | The higher penalty will be imposed and can be collected | Money is uncollectible or officials avoid the harsh penalty | A scary number that changes nothing for this violator |
| **Basic deterrence** vs. **marginal deterrence** | You ask, "Is violating at all worth it?" | You ask, "Is doing *more* harm worth it?" | A flat maximum that makes extra harm free |
| **Risk targeting** vs. **cold audit** | You have useful signals about where harm is likely | You need an unpredictable floor and a test of your signals | A formula that people learn to avoid |
| **Self-reporting** vs. **whistleblowing** | The violator has a reason to disclose | An insider or observer knows and can safely report | A discount or hotline that nobody has reason to use |
| **What a court would order** vs. **what will happen** | A case actually reaches the court | You must ask who can afford to act, and who already holds the money or land | Assuming a legal right enforces itself |

### Interleaved Practice Set

> [!question] 1. The bigger fine  
> A hauler saves ₱6,000 each time he burns scrap instead of disposing of it properly. He is caught 1 time in 10, and only half of those caught are penalized. The fine is ₱100,000, but at most ₱80,000 can be collected from him. The council proposes raising it to ₱500,000. Does the increase help? What would deter him on a money test?

> [!check]- Answer & Why  
> **The increase does not change the money comparison.**
>
> - $p = 0.10 \times 0.50 = 0.05$
> - The usable $F$ is ₱80,000, not the printed figure.
> - $p \times F = ₱4{,}000$, which is less than $G = ₱6{,}000$.
>
> With $F$ stuck at ₱80,000, $p$ must be **more than** $6{,}000 / 80{,}000 = 7.5\%$. If only half of catches lead to a penalty, the catch chance must be more than 15%.
>
> **Watch for:** a far harsher printed fine could also make officials reluctant to apply it, which would lower $p$.

> [!question] 2. The calendar ladder  
> Food stalls are inspected every January and July. A first violation gets a warning, the second a fine, and the third closure. A warning is erased after six months. Officials report that almost no stall has ever reached a fine. Is that good news?

> [!check]- Answer & Why  
> **Not necessarily.** Each visit can be treated as a first offense because the warning expires by the next one. The schedule also tells stalls when to be clean.
>
> - **Problems:** a free first rung, a quick reset and predictable checks.
> - **Repair:** add unannounced lottery visits and keep warnings on record longer, such as two years.
> - **Cost:** more record-keeping, and an honest stall carries an old mistake longer.
> - **Next escape:** reopening under a relative's name. Linking records to the real operator could block it, but proving who that is takes work.
>
> **Reversing fact:** if unannounced checks already show that stalls are clean all year, the low number of fines may reflect real compliance.

> [!question] 3. Twenty sacks  
> Dumping more than one sack in a trip carries a flat ₱20,000 fine. One sack or less is allowed. The chance of penalty for an over-limit trip is 10%. A contractor has 20 sacks, saves ₱500 per sack by dumping, and pays ₱50 per trip. Will he make one trip or twenty?

> [!check]- Answer & Why  
> **Twenty trips**, if he is only counting money.
>
| Choice | Net gain |
| --- | --- |
| One 20-sack trip | $10{,}000 - 50 - (0.10 \times 20{,}000) = ₱7{,}950$ |
| Twenty 1-sack trips | $10{,}000 - (20 \times 50) = ₱9{,}000$ |
>
> Splitting is **threshold gaming**. The flat fine also fails at **marginal deterrence**: once over the limit, extra sacks add no penalty.
>
> **Possible patch:** count each contractor's total over a week and fine per sack. If every sack counts and $p$ stays 10%, the fine must be more than ₱5,000 per sack. Check that the total can be collected. Tracking weekly totals also costs money, and he may switch to using several haulers.
>
> **Reversing fact:** if each trip cost more than about ₱105, one large trip would beat twenty small ones.

> [!question] 4. The deposit clause  
> A lease says, "Any written repair request forfeits the deposit." A tenant writes about a leaking roof, and the landlord keeps the ₱20,000 deposit. Assume a court would probably refuse to enforce the clause: the tenant has a 70% chance of winning. Suing costs her ₱15,000, which she would not get back. What is likely to happen?

> [!check]- Answer & Why  
> **The landlord will probably keep the money.** Her expected recovery is $0.70 \times 20{,}000 = ₱14{,}000$, less than the ₱15,000 cost.
>
> - The landlord already holds the deposit, so the tenant must act.
> - A weak clause can still scare other tenants out of reporting leaks.
> - A legal right and a practical remedy are different things.
>
> **Confidence:** moderate. This assumes she only weighs money and has no cheaper route.
>
> **Reversing fact:** a claim process costing ₱2,000 would make suing worthwhile on these numbers. So might several affected tenants sharing the cost.

### Novel Transfer Challenge

> [!question] The dry wells  
> In a hypothetical town, any well pumping more than 10 cubic meters a day needs a permit and a meter. A breach carries a ₱200,000 fine and permanent sealing of the well.
>
> - One officer can check 40 of the town's 400 wells each year, and announces each visit a week ahead.
> - A water-refilling station owner gains ₱40,000 a year by over-pumping without a permit. Treat one year of this as one violation.
> - Neighbors' shallow wells are slowly drying up.
>
> The mayor says, "With a penalty that harsh, nobody will dare." Audit that claim. Identify two escapes, propose a repair with its costs, and name a fact that would reverse your verdict.

> [!check]- Answer & Why  
> **Verdict: the claim is doubtful.**
>
> **Money test.** Even if all 40 visits were random surprises that always found violations, and every fine were collected, $p \times F = 0.10 \times 200{,}000 = ₱20{,}000$. That is below the ₱40,000 gain. Sealing adds a further loss, but only if officials will really do it. Advance notice lowers the real $p$ further.
>
> **Likely escapes**
>
> - Pump less during the announced week (concealment).
> - Drill two wells that each stay under 10 (threshold gaming).
> - Buy from an unregulated supplier elsewhere (exit), which may only move the water shortage.
>
> **One repair**
>
> - Make visits unannounced.
> - Suppose 80 wells are high-risk commercial ones. Give them 24 visits (30% each), and give the other 320 wells 16 random visits (5% each).
> - For the station, $0.30 \times 200{,}000 = ₱60{,}000$, which exceeds ₱40,000.
> - Count all wells run by the same operator together.
> - Use a ladder: a meaningful fine first, with sealing for repeated or serious breaches.
> - Protect neighbors who report drying wells or night pumping.
>
> **Costs and new gaps**
>
> - Low-risk wells get fewer checks.
> - Combining wells may wrongly catch separate households in one compound.
> - Operators may register wells under other names or pose as households.
> - A lower first fine must still beat the gain after allowing for $p$.
> - Neighbors may stay silent if they fear retaliation.
>
> **Property point.** Owning the land need not mean holding an unlimited right to draw water from it. This rule limits use; it does not by itself let others occupy the land.
>
> **What would happen:** expect better compliance among high-risk wells if fines are actually imposed, though some activity will probably shift elsewhere. Confidence is moderate.
>
> **Reversing fact:** if only half of detected violations are fined, the station's expected fine falls to $0.30 \times 0.50 \times 200{,}000 = ₱30{,}000$. Over-pumping would pay again on the money test.
