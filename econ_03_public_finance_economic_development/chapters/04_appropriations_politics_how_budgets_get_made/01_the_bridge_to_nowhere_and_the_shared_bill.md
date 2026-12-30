## The Bridge to Nowhere and the Shared Bill

### Advance Organizer

In the last chapter you audited a subsidy: compare it with what would have happened anyway, then ask whether the gain beats the cost. This chapter asks a different question. **Why does spending that fails that audit still get funded?**

Here is the case. The proposed Gravina Island bridge in Alaska was expected to cost nearly $400 million and would have linked Ketchikan (population 8,200) to an island with 50 residents and an airport, already reachable by a five-minute ferry. In 2005 it secured a $223 million earmark. An **earmark** is a line in a law that reserves money for one named project. [politifact](https://www.politifact.com/truth-o-meter/statements/701)[yahoo](https://www.yahoo.com/news/alaskas-bridge-nowhere-plan-finally-scrapped-000330625.html)

Two tools you already have will do most of the work:

- **Compared to what?** The bridge's benefit is only the improvement over the ferry.
- **Cost of raising public funds:** taxes block some worthwhile trades, so spending $1 of tax money can cost society more than $1. This unit uses an illustrative $1.20.

> [!question] Entry Prediction  
> Suppose a $398 million bridge is paid for equally by 435 voting districts (the number of seats in the US House). All the benefit goes to your district, and residents value it at $60 million. This benefit figure is **invented** for practice. Ignore the extra cost of raising taxes for now.
>
> 1. Would your district want the bridge?
> 2. Roughly how small could the benefit be before your district stopped wanting it?
> 3. Is the country as a whole better off?

> [!check]- Answer & Why
>
> 1. **Yes.** Your district pays $398/435 \approx 0.9$ million dollars and gets 60 million.
> 2. About **$0.9 million**. Your district compares the benefit with its *own share* of the cost, not with the whole cost.
> 3. **No.** The country gains $60 million and pays $398 million, a net loss of $338 million.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A dinner table

Ten people agree to split one bill equally. Pasta costs $20 and lobster costs $60. To you, lobster is worth $15 more than pasta.

Eating alone, you would choose pasta, because paying $40 extra for $15 of extra enjoyment is a bad deal. At the shared table, your share of that extra $40 is only $4. You gain $15, pay $4, and come out $11 ahead.

The catch is that everyone can reason the same way.

<!-- tapestry-visual:start id=ch04.it01.v1 -->
![Ten diners at a long table order lobster. One imagines only a thin slice of the cost, while a single shared bill grows so long that it spills onto the floor.](Attachments/ch04_it01_v1.jpg)
*Each order looks cheap to the person ordering, but the table pays for all of it.*
<!-- tapestry-visual:end id=ch04.it01.v1 -->

The table maps onto government like this: a diner is a district, lobster is a local project, and the shared bill is the national budget. The analogy breaks in three places. Diners order for themselves, while districts act through representatives. Diners can see each other's plates, while taxpayers rarely see thousands of projects. A real bill may also not be split equally.

Here is your payoff compared with everyone eating pasta:

| Your choice | If the other 9 choose pasta | If the other 9 choose lobster |
| --- | --- | --- |
| Pasta | $0 | −$36 |
| Lobster | +$11 | **−$25** |

Read down each column: lobster always improves your result by $11. Yet when everyone orders it, everyone ends up $25 worse off than if all had chosen pasta. Nobody cheated or miscalculated.

#### Step 2: The same structure as a flow

```mermaid
flowchart TD
    A["Cost goes into one national pot"] --> B["District sees only its small share"]
    C["Benefit lands in one district"] --> D["District comes out ahead"]
    B --> D
    D --> E["District asks for the project"]
    A --> F["Each outside payer loses very little"]
    F --> G["Few find it worth fighting"]
    E --> H["Many districts do the same"]
    G --> H
    H --> I["Total spending can exceed total value"]
```

#### Step 3: The rule

Define:

- $C$ = money cost of the project
- $m$ = cost to society of each tax dollar raised (here 1.2)
- $N$ = number of districts splitting the cost equally
- $b$ = benefit to your district
- $B$ = benefit to the whole nation, including your district

$$
\text{District payoff} = b - \frac{mC}{N} \qquad \text{National payoff} = B - mC
$$

Trouble lives where the first is positive and the second is negative:

$$
b > \frac{mC}{N} \quad \text{while} \quad B < mC
$$

Three names describe the parts:

- **Concentrated benefits, diffuse costs:** a few people each gain a lot, and many people each pay a little. ("Diffuse" means thinly spread.)
- **Pork-barrel project:** spending aimed at one area's benefit but paid from the shared national pot. The label is often used as an insult. Here it describes *who gains and who pays*, and whether the project loses value is a separate test.
- **Fiscal common-pool problem:** many groups draw on one shared pot, each counting only its own slice of the cost, so together they ask for too much. ("Fiscal" means to do with government money.)

#### Worked Example: the bridge, with every step

The $398 million cost is the real projection. The $60 million benefit and the equal split are assumptions.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Full social cost | $1.2 \times 398 = 477.6$ million | Raising the money does damage beyond the cash collected |
| 2. District's share | $477.6 / 435 \approx 1.1$ million | The district bears only its slice |
| 3. District payoff | $60 - 1.1 = +58.9$ million | This drives what local voters want |
| 4. National payoff | $60 - 477.6 = -417.6$ million | All benefits are local here, so $B = b$ |
| 5. Verdict | District supports, nation loses | The two tests use different costs |

The district would support this bridge for any benefit above about $1.1 million. The nation gains only above $477.6 million.

The invented $60 million is not a measurement of the real bridge. Supporters argued that it would improve airport access and open up island land, and a real audit would have to estimate those gains.

#### Faded Example: your turn

> [!question] A harbor deepening  
> A harbor project costs $87 million. It is split equally across 435 districts, with $m = 1.2$. All of its benefit, $5 million, goes to one district.
>
> - Step 1, full social cost: $1.2 \times 87 = 104.4$ million
> - Step 2, district's share: ______
> - Step 3, district payoff: ______
> - Step 4, national payoff: ______
> - Step 5, verdict: ______

> [!check]- Answer & Why
>
> - Share: $104.4/435 = 0.24$ million.
> - District payoff: $5 - 0.24 = +4.76$ million.
> - National payoff: $5 - 104.4 = -99.4$ million.
> - Verdict: the district supports a project that destroys value. It gets all of the $5 million but bears only $0.24 million of a $104.4 million cost.

---

### First-Principles Mechanism & Misconceptions

#### Why the pattern holds

**The asker pays only a slice.** A district that receives a project keeps the benefit and passes most of the cost to outsiders.

**The payers have little reason to resist.** Split across roughly 300 million Americans, $398 million is about $1.30 each. Spending even a few minutes opposing it could cost you more than that. Ketchikan, by contrast, had a lot at stake.

**The pot behaves like a commons.** In *Clubs and Commons*, a common-pool resource was one that is hard to keep people out of, where one person's use leaves less for others. The national budget fits: every district can ask, and a dollar spent on one project cannot be spent on another.

#### Misconception 1: "Projects pass only if national benefits exceed costs"

**Predict.** If this were true, lawmakers would test each project against its full national cost before funding it.

**Refute.** The bridge earmark sat inside one huge highway law. It was one of 6,371 earmarks, and the final bill passed the House 412-8 and the Senate 91-4. Those votes were on the whole package, so they do not show that anyone judged the bridge worth its cost. For a typical district, an equal share of the $223 million was only about $0.5 million. [HuffPost](https://www.huffpost.com/entry/bridge-to-nowhere_n_3727865)[webharvest](https://www.webharvest.gov/congress109th/20061114010640/http:/www.house.gov/transportation/highway/issues/safetealu.pdf)

**Repair.** Funding a project does not certify that it passes a national cost-benefit test. The district's test is $b > mC/N$, which is far easier to pass than $B > mC$. A local majority for a request is still not a national majority for a law. How requests are assembled into passing bills takes more machinery than this unit covers.

#### Misconception 2: "Wasteful spending exists only because officials are corrupt"

**Predict.** If this were true, replacing every official with an honest one would end the waste.

**Refute.** Take a completely honest representative who does exactly what local voters want. In the worked example, voters gain $58.9 million, so the representative asks for the bridge. At the dinner table, every diner was honest too.

**Repair.** Corruption happens and can make things worse, but it is **not required**. The way costs are shared is enough to produce waste. Change who pays, and the same honest person gives a different answer.

#### What happened when the bill came closer to home

After national criticism, Congress removed the bridge earmark but still gave the money to Alaska's transportation department to use freely. The bridge now competed with other things Alaska could buy. In 2007 the state dropped it, with the governor citing a funding shortfall of about $329 million and little appetite in Congress to fill it. [factcheck](https://www.factcheck.org/?p=14585)

[Inference] This fits the model, since a project looks different when it uses up your own funds. It does not prove the model, because public embarrassment was also at work.

#### Boundary conditions

- **If the district pays everything** (and keeps all the benefit), its test matches the national one.
- **Local benefit does not mean waste.** A project with $B > mC$ is worth doing even if one area gets most of it.
- **Benefits can spill over.** Count gains to outsiders in $B$, not only local gains.
- **Shares follow economic incidence.** The $1.30 figure assumes an equal split. Federal highway money comes largely from fuel taxes, and who really bears those depends on tax shifting, not on who sends in the payment.
- **The model predicts a pull, not every vote.** Lawmakers may also care about reputation or the national interest.

---

### Contrasting Cases

Cases B, C and D use invented numbers.

| Case | Who gains | Who pays | Total value | Classification |
| --- | --- | --- | --- | --- |
| **A. The bridge** ($60m assumed benefit) | One area | National pot | Loses | Pork-barrel and value-destroying |
| **B. Flood wall:** $600m benefit, $398m cost ($mC$ = $477.6m) | One area | National pot | Gains $122.4m | Targeted spending, but worth doing |
| **C. Sugar price rule:** 4,000 growers gain $400,000 each; 300 million buyers lose $8 each | Few growers | Many buyers, through prices | Loses $0.8bn | Concentrated and diffuse, but not a spending project |
| **D. Non-example:** town builds its own bridge | Town | Town | Same test for both | No cost-spreading problem |

Compare A with B: the *structure* is identical, but the verdict differs. You need the national test to call something wasteful.

Compare A with C: no government cheque is needed for the concentrated-benefit pattern. In C, growers gain $1.6 billion while buyers lose $2.4 billion.

In D the town may still make a mistake, but it cannot gain by pushing the cost onto outsiders.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, why can an honest representative support a project that costs the nation more than it is worth?

> [!check]- Answer & Why  
> The district receives the benefit but bears only a small share of the cost. The representative can serve local voters faithfully and still push a losing project, because the rest of the cost falls on people in other districts. Those people each lose too little to put up much of a fight.

> [!question] 2. Discrimination  
> There are 100 districts splitting national costs equally, and $m = 1.2$. Each project costs $100 million and all benefit is local. Which does the district support, and which destroy value?
>
> - **P:** a nationally funded road worth $150 million
> - **Q:** a nationally funded monument worth $10 million
> - **R:** a locally funded monument worth $10 million

> [!check]- Answer & Why  
> The full social cost is $120 million. A nationally funded project costs the district $1.2 million.
>
> - **P:** supported (+$148.8m) and creates value (+$30m). Targeted does not mean wasteful.
> - **Q:** supported (+$8.8m) but destroys value (−$110m). This is the common-pool failure.
> - **R:** rejected (−$110m) and would destroy value. The district faces the whole cost, so its test matches the national one.

> [!question] 3. Novel transfer  
> A national fund pays 80% of city stadium projects, and the city pays 20%. A stadium costs $100 million, $m = 1.2$, and all of its $30 million benefit is local. The city's taxpayers also bear 1% of national taxes.
>
> (a) Does the city want it? (b) What city share would make it just indifferent? (c) Does that share fix the problem for all stadiums?

> [!check]- Answer & Why  
> The full social cost is $120 million.
>
> **(a)** The city pays $0.2 \times 120 = 24$ directly, plus $0.01 \times 96 = 0.96$ through national taxes, for a total of $24.96 million. It gains about $5 million and says yes. The nation loses $90 million.
>
> **(b)** Let $f$ be the city's share:
>
> $$
> 120f + 0.01 \times 120(1-f) = 30
> $$
>
>
>
> $$
> 1.2 + 118.8f = 30, \quad f \approx 0.242
> $$
>
> That is about 24%.
>
> **(c)** No. A stadium worth $60 million would still be requested, although the nation would lose $60 million. When all benefits are local, the city needs to face essentially the whole cost. If some benefits spill over to outsiders, the city's cost share should roughly match its share of the benefit, so that good projects are not rejected.

> [!question] 4. Spiral link: commons and subsidy audit  
> (a) In the bridge story, what is the common-pool resource? Suggest one rule to protect it.
>
> (b) Suppose a state would have built a project anyway, and then receives a national grant for it. What is the grant's additionality?

> [!check]- Answer & Why  
> **(a)** The shared national budget, not the bridge. Possible rules, echoing how communities manage commons, include a cap on each district's requests, publishing each request with its sponsor's name, or requiring a local cost share. Each limits taking or makes it easier to monitor. None guarantees good projects.
>
> **(b)** About zero extra project. The grant replaces state money, which the state is then free to use elsewhere. Judge the grant by what that freed money actually changes, not by the project named on it.

---

### Retention Anchors

**Primitives**

- District test: $b > mC/N$
- National test: $B > mC$
- **Concentrated benefits, diffuse costs:** big gains for a few, small losses for many
- **Pork-barrel project:** local target, national bill
- **Fiscal common-pool problem:** each draws on the shared pot while counting only a slice of the cost

**Causal edges**

- Cost spread wider → each district's share falls → more projects look worthwhile locally
- Loss per payer is tiny → little reason to resist
- Many districts do the same → total spending can exceed total value
- Local payers cover more of the cost → local test moves toward the national one

**Refuted**

- ✗ "Funded means benefits beat costs." Local support and package votes do not apply that test to each project.
- ✗ "Waste requires corruption." Honest people facing a shared bill can produce it.
- ✗ "All targeted spending is waste." Check $B$ against $mC$.

**One-line habit:** For any project, ask *who gains, who really pays, and would the gainers still want it if they paid the whole bill?*
