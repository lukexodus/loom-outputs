## Chapter 7 Synthesis: Divergent Development and Growth Traps

### Cross-Unit Mental Model Map

Solid arrows show how the economy works. Dashed arrows show how you investigate it.

```mermaid
flowchart TD
    I["Institutions and state capacity<br/>rules that hold and get carried out"]
    H["Human capital<br/>skills that find productive use"]
    K["Capital accumulation<br/>investment minus wear"]
    A["Productivity<br/>more output from the same inputs"]
    M["Structural transformation<br/>workers move between sectors"]
    Y["Growth in income per person"]
    D["Divergence<br/>richer to poorer ratio rises"]
    E["Rival explanations<br/>tested with four checks"]
    B["Binding constraint<br/>what holds back now"]
    T["Trap<br/>loop, persistence, threshold"]

    I -->|"secure expected returns"| K
    I -->|"support adoption of better methods"| A
    H --> A
    A -->|"raises payoff to the next machine"| K
    K -->|"gains fade if capital grows alone"| Y
    A -->|"can sustain growth"| Y
    M -->|"up or down, depending on destination"| Y
    T -->|"holds investment or upgrading down"| K
    Y -->|"different growth rates over time"| D

    D -.->|"ask why"| E
    E -.->|"narrows the candidates"| B
    B -.->|"a trap only if a mechanism keeps it there"| T
```

**The chapter in one line:** measure the gap, list rival stories, test what holds the economy back now, and only then ask whether something keeps it stuck.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure mode if mixed up |
| --- | --- | --- | --- |
| **A: Income gap** vs **B: Divergence** | You compare two places at one date | The richer/poorer *ratio* rises over time | Calling every large gap "divergence" |
| **A: Capital accumulation** vs **B: Productivity** | Output rises because there is more equipment | Output rises from using the same inputs better | Expecting endless growth from buying machines |
| **A: Diminishing returns** vs **B: Trap** | Each extra unit adds less, other inputs fixed | A loop keeps the economy below a threshold | Calling any slowdown a trap |
| **A: Within-sector gain** vs **B: Worker shift** | Output per worker rises inside a sector | The share of workers in each sector changes | Crediting migration for gains it did not cause |
| **A: Ordinary** vs **B: Premature deindustrialisation** | Factory job share falls after a high peak at high income | Share peaks low, at low income, and the fall lasts | Treating one bad year as premature decline |
| **A: Written law** vs **B: Institution** | You mean the text | You mean what people expect to be enforced | Copying a law and expecting the same behaviour |
| **A: Poverty trap** vs **B: Debt overhang** | No saving or credit blocks a lumpy investment | Old lenders would capture the reward from new investment | Offering new loans when the problem is who gets the return |
| **A: Resource curse** vs **B: Dutch disease** | You mean the broad long-run harm from dependence | You mean the currency and sector channel | Assuming any resource discovery dooms growth |
| **A: Binding constraint** vs **B: Trap** | Relieving it would raise growth now | It also reproduces itself over time | Naming a trap without showing the loop |

### Interleaved Practice Set

All places and numbers below are invented.

> [!question] 1. The minister's claim  
> Output per worker is measured in thousands.
>
| Sector | Job share, before | Output, before | Job share, after | Output, after |
| --- | --- | --- | --- | --- |
| Farming | 60% | 2 | 40% | 3 |
| Factories | 10% | 10 | 8% | 14 |
| Informal services | 30% | 1.8 | 52% | 2.5 |
>
> A minister says: "Moving people off farms drove our growth." Is that right? Can you also conclude that deindustrialisation is premature?

> [!check]- Answer & Why  
> **Average before:** (0.60 × 2) + (0.10 × 10) + (0.30 × 1.8) = **2.74**
>
> **Average after:** (0.40 × 3) + (0.08 × 14) + (0.52 × 2.5) = **3.62**, about 32% higher.
>
> **With the old job shares and new output levels:** (0.60 × 3) + (0.10 × 14) + (0.30 × 2.5) = **3.95**
>
> The claim is wrong. Gains inside sectors drove the rise. The change in job mix *lowered* the result from 3.95 to 3.62, even though every sector improved. Many workers went to the sector with the lowest output per worker.
>
> **Premature deindustrialisation:** not established. Factory share fell from 10% to 8%, but you still need the peak's height, the income level when it peaked, and whether the fall lasts.

> [!question] 2. The missing pumps  
> Farmers in a district could earn much more with an irrigation pump. Most cannot save enough to buy one. The posted bank rate is low, but banks reject small farmers. The few who got money from relatives bought pumps and now earn far more. Officials propose buying more tractors for the district.
>
> (a) What should you test first? (b) What would separate a poverty trap from a slower-acting constraint?

> [!check]- Answer & Why  
> **(a) Test finance first.** A low posted rate does not mean credit is available. Those with outside cash invest and gain. Still compare them with others, since farmers with helpful relatives may also have better land or skills.
>
> Tractors do not address the pump problem. Their added value also depends on fuel, mechanics, land and how many tractors already exist.
>
> **(b) Look for all three trap parts.**
>
> - **Loop:** low income → no saving or credit → no pump → low income.
> - **Threshold:** a partial sum does little, but enough to buy a whole pump changes the path.
> - **Persistence:** households without help stay stuck, while those given a one-off grant stay better off after it ends.
>
> If most households can save up and buy a pump within a few seasons, finance may slow investment without creating a trap.

> [!question] 3. Gas and blame  
> A country finds gas. Its currency strengthens, clothing exports fall, and budgets come to rely on gas. It copies a respected savings rule for gas revenue, but the president can suspend it at will. A neighbour without gas grows faster. A commentator says: "Gas doomed this country. The savings rule proves leaders tried everything."
>
> Evaluate both sentences.

> [!check]- Answer & Why  
> **First sentence:** plausible mechanism, unproven verdict. The stronger currency and weaker clothing exports fit Dutch disease. They do not show that gas lowered long-run income.
>
> Apply the four checks:
>
> - **Timing:** did the slowdown begin after the discovery?
> - **Same ingredient elsewhere:** have other gas producers done well?
> - **Same result without it:** have similar countries without gas also stalled?
> - **Path change:** what happened when gas revenue rose or fell?
>
> One faster neighbour may differ in many other ways.
>
> **Second sentence:** false. A rule the restrained person can override at will may not shape expectations. Ask whether officials can carry it out, who enforces it and who can override it.

> [!question] 4. Cheap loans, no takers  
> A government owes far more than it can pay. Investors expect creditors to claim much of any future gain through higher taxes. Banks hold idle deposits, and firms borrow little. Tax records are also weak. The proposal is a cheaper business loan programme.
>
> Will it work? What would you examine instead?

> [!check]- Answer & Why  
> **Probably not much.** Idle deposits and weak borrowing point towards low or unsafe returns more than a shortage of funds.
>
> The likely mechanism is **debt overhang**: expected future taxes to repay old lenders reduce the reward from investing now.
>
> Examine whether **credible debt restructuring** would raise investors' expected return. Test this by checking whether investment plans respond to news about repayment terms.
>
> Better tax records may strengthen state capacity, but more collection alone does not remove the overhang. Its effect depends on who is taxed and what investors expect the revenue to pay for.

### Novel Transfer Challenge

> [!question] The remittance valley  
> Many families in an isolated valley receive money from relatives abroad. Local wages and rents have risen, and several furniture workshops have lost sales to imports. Workshops run generators because power often fails. Owners report that inspectors demand larger "fees" from any business that visibly grows. Many families keep savings in gold.
>
> Two changes happened last year:
>
> - **North side:** power became reliable, but workshop investment barely moved.
> - **South side:** a court effectively stopped the inspectors' demands. Outages continued, yet workshops expanded.
>
> A consultant concludes: "Remittances have trapped the valley. Fix power, schools, credit and courts all at once."
>
> What is your diagnosis, what remains uncertain, and what would you do first?

> [!check]- Answer & Why  
> **Leading candidate: owners cannot count on keeping their returns.** Demands rise with success, savings sit in a movable form, and investment grew where the demands stopped. This fits better than power being the main limit *right now*.
>
> **Uncertainty:** this is one comparison. North and South may differ in markets or skills, and the changes may have had different amounts of time to work. Check investment trends before the changes, similar firms on both sides, and which firms closed (the survivors may be the ones with political protection).
>
> **Remittances:** higher local wages and rents could squeeze firms that compete with imports, much like Dutch disease. This is an analogy to test. The facts do not show a self-reinforcing loop or a threshold, and remittances also raise families' incomes. "Trapped" is not established.
>
> **Schools and credit:** the facts give little evidence that either is binding.
>
> **First action:** make limits on inspector demands enforceable, with published fees, an appeal route and someone independent who can punish violations. Then track investment.
>
> **What next:** if workshops expand, outages may become the new binding constraint. Relieving one limit can move it elsewhere.
