## Minimum Wage: Diagnose Before You Predict

### Advance Organizer

You already have two tools. This unit joins them.

- **Price floor (ch02.it07):** a legal minimum price set above the market price leaves sellers with units they can't sell.
- **One-employer town (ch05.it04):** an employer who must raise everyone's pay to attract one more worker hires fewer people and pays them less than they bring in.

A **minimum wage** is a price floor on labor. Workers are the sellers, employers are the buyers, and the wage is the price. A floor is **binding** when it is above the wage that would otherwise be paid.

The problem this solves is that the same law can raise, lower or leave unchanged the number of jobs. You need to diagnose the market before you predict.

> [!question] Entry Prediction  
> Two towns pass the same law raising the lowest legal wage. Will both lose jobs? Write down **yes**, **no** or **it depends**, and name what you think it depends on.

> [!check]- Answer & Why  
> It depends mainly on two things: **whether employers have power to set wages**, and **how high the floor is** compared with what workers bring in. Even with the job count settled, you still don't know who gains, because employers can change things other than the number of workers.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one cleaning market

People differ in the lowest hourly pay they will accept. The first will work for $7, the second for $8, and so on. Each extra cleaner also adds less revenue than the one before.

- **Extra revenue from a worker** is what the business gains by hiring that one person. Its formal name is *marginal revenue product*.
- **Extra cost of hiring** is how much the total wage bill rises when you add that person.

Assume everyone doing this job gets the same hourly wage.

| Workers | Wage needed to attract them | Total hourly wage bill | Extra cost of the last hire | Extra revenue from the last hire |
| --- | --- | --- | --- | --- |
| 1 | $7 | $7 | $7 | $17 |
| 2 | $8 | $16 | $9 | $16 |
| 3 | $9 | $27 | $11 | $15 |
| 4 | $10 | $40 | $13 | $14 |
| 5 | $11 | $55 | $15 | $13 |
| 6 | $12 | $72 | $17 | $12 |
| 7 | $13 | $91 | $19 | $11 |
| 8 | $14 | $112 | $21 | $10 |

**Town Many** has lots of rival employers. Each takes the going wage as given. The market settles where the wage needed equals the extra revenue: **6 workers at $12**.

**Town One** has a single employer. This is **monopsony**: a buyer of labor with power over its price. It hires while extra revenue covers extra cost, so it stops at **4 workers and pays $10**. A fifth would bring in $13 but cost $15.

#### Why a floor can raise hiring

Without a floor, the fifth worker costs $15: $11 for the new person, plus a $1 raise for each of the four already there.

With an $11 floor, the four already get $11. The fifth now costs just **$11** and brings in $13, so the employer hires. The floor removes the extra raise bill that was holding hiring back.

This is the **monopsony employment effect**.

#### Representational: jobs at each floor height

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 300" role="img" style="max-width:100%;height:auto" font-family="sans-serif" font-size="12">  
<title>Jobs at each wage floor in two towns (svg_diagram)</title>  
<text x="60" y="18" fill="currentColor" font-weight="bold">Jobs at each wage floor (svg_diagram)</text>  
<line x1="60" y1="250" x2="530" y2="250" stroke="currentColor" />  
<line x1="60" y1="250" x2="60" y2="40" stroke="currentColor" />  
<g fill="currentColor" text-anchor="middle">  
<text x="60" y="268">9</text><text x="130" y="268">10</text><text x="200" y="268">11</text><text x="270" y="268">12</text><text x="340" y="268">13</text><text x="410" y="268">14</text><text x="480" y="268">15</text>  
<text x="290" y="290">Legal minimum wage (dollars per hour)</text>  
<text x="44" y="164">3</text><text x="44" y="134">4</text><text x="44" y="104">5</text><text x="44" y="74">6</text>  
<text x="22" y="54">Jobs</text>  
</g>  
<polyline points="60,130 130,130 200,100 270,70 340,100 410,130 480,160" fill="none" stroke="`#2f80ed`" stroke-width="5" />  
<polyline points="60,70 130,70 200,70 270,70 340,100 410,130 480,160" fill="none" stroke="`#e07b24`" stroke-width="2.5" stroke-dasharray="7 5" />  
<text x="90" y="60" fill="`#e07b24`">Town Many (dashed)</text>  
<text x="90" y="150" fill="`#2f80ed`">Town One (solid)</text>  
<text x="270" y="55" fill="currentColor" text-anchor="middle">peak</text>  
<line x1="410" y1="130" x2="410" y2="250" stroke="currentColor" stroke-dasharray="3 4" />  
<text x="418" y="190" fill="currentColor">above 14: fewer</text>  
<text x="418" y="206" fill="currentColor">jobs than before</text>  
</svg>

In Town One, jobs rise, peak, then fall. A floor between $10 and $14 raises employment. At $14 it matches the old level, and above $14 it cuts jobs.

#### Abstract: the invariant rule

For a floor $m$ at or above the wage currently paid:

$$
\text{jobs} = \text{the smaller of } (\text{people willing to work at } m) \text{ and } (\text{people worth hiring at } m)
$$

Here, willing $= m - 6$ and worth hiring $= 18 - m$.

A floor **below** the current wage is non-binding, so in this model it changes nothing.

### First-Principles Mechanism & Misconceptions

#### Worked Example: a $13 floor in Town One

| Step | Result | Why this step |
| --- | --- | --- |
| 1. Does the employer set pay? | Yes, it is the only one | Decides which starting wage and job count apply |
| 2. Does the floor bind? | $13 > $10, yes | A non-binding floor would end the analysis |
| 3. Who is willing? | $13 - 6 = 7$ | Jobs need people who want them |
| 4. Who is worth hiring? | $18 - 13 = 5$ | Each job must cover its wage |
| 5. Jobs | Smaller of 7 and 5 = **5** | Nobody can be forced to hire or to work |
| 6. Compare | Up from 4, but below the peak of 6 | Higher than before is not the same as best |
| 7. Who is left out? | 2 want work and can't get it | A job gain and a surplus of applicants can coexist |

#### Misconception 1: "A minimum wage always destroys jobs"

**Predict:** an $11 floor lifts Town One's wage from $10. What happens to jobs?

**Refute:** jobs rise from 4 to 5.

**Repair:** "Higher price, smaller quantity bought" assumes the buyer takes the price as given. A monopsonist doesn't, so first ask who sets the wage.

#### Misconception 2: "A minimum wage helps every low-wage worker"

**Predict:** Town Many sets a $14 floor. Are workers better off?

**Refute:** jobs fall from 6 to 4. Two people get nothing from the higher wage because they no longer have the job.

The ledger (ch02.it08) shows the split. Worker gain means pay minus the lowest pay each would accept. Employer gain means revenue minus wages. The table assumes the four most eager workers keep the jobs.

| Per hour | Town Many, $14 floor | Town One, $12 floor |
| --- | --- | --- |
| Jobs | 6 → 4 | 4 → 6 |
| Total wages paid | $72 → $56 | $40 → $72 |
| Worker gain | $15 → $22 | $6 → $15 |
| Employer gain | $15 → $6 | $22 → $15 |
| Total gain | $30 → $28 | $28 → $30 |

**Repair:** in Town Many, workers *as a group* gain $7 while some *individuals* lose their jobs. If less eager workers get the four jobs instead, the group gain is smaller.

Total wages also fall there. From $12 to $14, the wage rises about 15% while jobs fall 40% (midpoint base), so demand for these workers is elastic over this range.

#### Non-wage adjustment margins

A **margin** is anything else the employer can change when the wage is fixed by law. Think of several dials, with headcount as only one.

```mermaid
flowchart TD
    A["Binding wage floor raises cost per hour"] --> B["Headcount"]
    A --> C["Hours and schedules"]
    A --> D["Benefits and perks"]
    A --> E["Prices to customers"]
    A --> F["Hiring standards"]
    A --> G["Work pace"]
    A --> H["Employer profit"]
    C --> I["Worker's total job value"]
    D --> I
    G --> I
    F --> J["Who gets hired"]
    B --> J
    E --> K["Customers pay part of the cost"]
```

**Worked Example.** A café has 10 workers, each doing 30 hours a week. A floor raises pay from $10 to $12.

1. **Added cost:** $10 \times 30 \times 2 = \$600$ a week. This is the gap to cover.
2. **Perk:** ending free meals worth $0.50 per hour worked saves $300 \times 0.50 = \$150$.
3. **Price:** adding $0.10 to each of 3,000 drinks brings in $300, *if sales hold*. If customers have good substitutes, sales fall and this dial works poorly.
4. **Profit:** the employer absorbs the other $600 - 150 - 300 = \$150$.

No one was fired, yet workers lost a perk and customers paid more. A steady headcount does not mean nothing changed.

Studies have looked for these dials:

- At one retail chain, a study found overall employment unchanged, but scheduling shifted so that fewer workers qualified for benefits. [pubsonline.informs.org](https://pubsonline.informs.org/stoken/default+domain/IAC-INNOVATION-IN-RETAIL/full/10.1287/msom.2023.1212)
- Research on online job ads found that high school diploma requirements became more common after minimum wage increases. [econweb.ucsd.edu](https://econweb.ucsd.edu/~j1clemens/pdfs/Clemens_Kahn_Meer_Dropouts)

#### Boundary conditions

- **Time:** over a longer run, an employer can buy ordering kiosks or redesign jobs. Demand for labor is then usually more elastic than in the first few months.
- **Employer power:** it can exist with more than one employer, for example when switching jobs is costly.
- **Model limits:** the towns are simplifications. Real markets fall between them, and nobody can read the exact peak off a chart in advance.

### Contrasting Cases

| Case | Diagnosis | Expected direction |
| --- | --- | --- |
| Remote town, one large packing plant, modest binding floor | Employer power, floor likely below extra revenue | Jobs may rise or hold; profit falls |
| City with hundreds of similar eateries, very high floor | Little employer power, floor far above the going wage | Pressure on jobs, hours, perks and prices; more applicants than openings |
| **Non-example:** floor of $9 where everyone earns at least $12 | Non-binding | No direct effect in this model |
| **Non-example:** a famous giant firm whose workers can easily move next door | Large, but not much power over wages | Do not assume monopsony from size |

#### Real data: diagnosis still needs evidence

One study of US retail found that minimum wage increases reduced employment where few firms dominated hiring least, and could even raise it where they dominated most. This fits the two-town logic. [nber](https://www.nber.org/papers/w26101)

California's $20 floor for large fast-food chains is still disputed:

- A Berkeley team estimated that weekly pay for covered workers rose about 11% with no loss of employment, while prices rose about 1.5%. [irle.berkeley.edu](https://irle.berkeley.edu/wp-content/uploads/2025/09/Effects-of-a-20-Minimum-Wage-Evidence-from-Granular-Data-on-Wages-Employment-and-Prices-April-1-2026.pdf)
- Clemens, Edwards and Meer instead estimated a 3.2% fall in employment. The Berkeley authors argue that the gap comes from choices about dates, data and comparison controls. [irle.berkeley.edu](https://irle.berkeley.edu/wp-content/uploads/2025/09/Effects-of-a-20-Minimum-Wage-Evidence-from-Granular-Data-on-Wages-Employment-and-Prices-April-1-2026.pdf)

The lesson is to state your prediction with its conditions. One policy in one industry does not settle what another floor will do elsewhere.

#### Faded Example: you finish it

Town One now sets a **$14** floor. Steps 1 and 2 are done: the employer sets pay, and $14 binds.

> [!question] Complete steps 3 to 6  
> 3. How many are willing to work?  
> 4. How many are worth hiring?  
> 5. How many jobs exist, and what are total hourly wages?  
> 6. Name one non-headcount margin that the queue of applicants makes easier to use.

> [!check]- Answer & Why  
> 3. $14 - 6 = 8$ are willing.  
> 4. $18 - 14 = 4$ are worth hiring.  
> 5. There are **4 jobs**, the same as with no floor, and total wages rise from $40 to $56. The floor moves income to the employed without adding jobs.  
> 6. **Hiring standards.** With 8 applicants for 4 places, the employer can require more experience or schooling. A beginner who used to get hired may now be passed over, even though the job count is unchanged.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a floor can make a monopsonist hire *more* people. Where does that effect stop?

> [!check]- Answer & Why  
> Without a floor, one more hire costs that worker's wage **plus raises for everyone already employed**. With a binding floor, everyone already receives the floor wage, so another willing worker costs just that wage. The extra cost of hiring falls even though the wage rose. Jobs stay above the old level only while the floor is below the extra revenue of the last worker hired before the law. Further up, the higher wage itself makes workers not worth hiring.

> [!question] 2. Discrimination  
> After a binding floor, City A has the same number of employees, but shifts are shorter. City B has fewer employees, and those remaining keep the same hours. A reporter says, "Only City B's workers were hurt." Is that justified?

> [!check]- Answer & Why  
> No. In City A the cut came through **hours** instead of headcount. A worker going from 30 hours at $10 ($300) to 24 hours at $12 ($288) earns less per week despite a 20% raise. They also gain 6 free hours, so whether they are worse off depends on what that time is worth to them. In both cities you need the wage, hours, benefits and who holds the jobs.

> [!question] 3. Novel transfer  
> A single dairy processor buys milk from many small farms. To get $L$ truckloads, it must pay every truckload a price of $8 + L$. The extra revenue from the $L$th truckload is $22 - L$. With no rule, it buys 5 truckloads at a price of 13. Predict purchases under a minimum price of **16**, then **18**. Name one non-price term it might change.

> [!check]- Answer & Why  
> This is monopsony with milk in place of labor.
>
> - **At 16:** farms offer $16 - 8 = 8$, and the processor wants $22 - 16 = 6$. It buys **6**, up from 5, because 16 is below the extra revenue of the old last truckload, $22 - 5 = 17$.
> - **At 18:** farms offer 10, and the processor wants 4. It buys **4**, fewer than before.
> - **Non-price terms:** stricter quality standards, inconvenient pickup times or charging farms for collection. Each takes back some value without breaking the minimum price.

> [!question] 4. Spiral link  
> In ch04.it06, a price cap could make a monopoly seller produce more. How is a minimum wage on a monopsonist the mirror image?

> [!check]- Answer & Why  
> A monopolist holds output down because selling one more unit means cutting the price on earlier units. A monopsonist holds hiring down because hiring one more worker means raising pay for earlier workers. A well-placed **cap** removes the first effect over a range of output, and a well-placed **floor** removes the second over a range of hiring. In both, a rule that is too tight reduces quantity again.

### Retention Anchors

**Primitives**

- Minimum wage: a price floor on labor.
- Monopsony: the extra cost of hiring exceeds the wage.
- Margins: headcount, hours, schedules, benefits, pace, prices, hiring standards, profit.

**Causal edges**

- Floor below current wage → no direct effect.
- Binding floor + no employer wage power → fewer jobs wanted by employers, more people seeking them.
- Modest binding floor + monopsony → extra hiring cost falls → jobs can rise.
- Very high floor → fewer workers worth hiring → jobs fall.
- Higher hourly cost → pressure on every dial, not just headcount.

**Refuted**

- ~~Minimum wages always destroy jobs.~~ Diagnose employer power and floor height.
- ~~Minimum wages help every low-wage worker.~~ Trace who keeps a job, at what hours, with what benefits.

**Diagnosis in one line:** Who sets the wage? How high is the floor? Which dials move? Who wins and who loses?
