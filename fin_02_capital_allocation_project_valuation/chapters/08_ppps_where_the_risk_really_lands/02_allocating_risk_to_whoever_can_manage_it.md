## Allocating Risk to Whoever Can Manage It

### Advance Organizer

**Where you are.** You have seen two ways a public-private partnership (PPP) earns money. You have also seen the contracts that pass risks out of the project company (the company created just to build and run the project). This unit asks the question underneath both: **who should hold each risk?**

Three refreshers:

- **Two revenue models:** the government pays for keeping the asset usable (an *availability payment*), or users pay and the private side bears the risk that too few turn up.
- **Project risk, not company risk:** a risk specific to one project belongs in that project's cash flows.
- **Contract web:** the project company hands risks to builders and operators by contract, and whatever it does not hand over stays inside it.

**The problem this solves.** A government can write almost any risk into the private partner's contract. The partner will charge for it. You need a way to tell whether the charge is worth paying.

> [!question] Entry Prediction  
> A company will build and run a city's toll bridge. For an extra 50 million, it will also bear the risk that traffic falls short. If the city keeps that risk, its expected (chance-weighted) cost is 30 million. The company cannot influence how many people drive. An official says: "Pay the 50, and the city can never lose on traffic." Do you agree? Commit to an answer.

> [!check]- Answer & Why  
> **Disagree.** The city pays 50 to avoid an average cost of 30, and nothing about the traffic improves. "Never lose" is also too strong: a partner can only absorb as much loss as it has money to absorb. The rest of this unit turns these two objections into a rule.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete case

A city plans a toll bridge. The tolls are collected in pesos. The private bidder intends to borrow in US dollars, because the interest rate looks lower. Four things could go wrong:

1. **Construction:** building costs more than planned.
2. **Demand:** fewer vehicles cross than forecast.
3. **Political:** a government decision changes the project's money, here by the city freezing the toll.
4. **Currency:** the peso falls, so each dollar of loan repayment costs more pesos.

#### Step 2: Write a risk register

A **risk register** is a table with one row per risk. It records what triggers the risk, how likely it is, what it costs if it happens, and who can influence it. All figures below are invented, in millions, and already in today's money.

| Risk | Trigger | Chance if city holds it | Cost if it happens | Who can influence it? |
| --- | --- | --- | --- | --- |
| Construction | Poor planning, late materials | 40% | 200 | The builder, strongly |
| Demand | Weak economy, drivers use other routes | 30% | 200 | Hardly anyone in the deal |
| Political | City freezes the toll | 10% | 300 | The city |
| Currency | Peso falls | 25% | 240 | Nobody in the deal |

#### Step 3: Compare the price with the cost of keeping

Expected cost is chance × cost. The **price charged for transferred risk** is what the partner adds to its bid to take a risk on. It has two parts: the partner's own expected cost, plus a charge for carrying the uncertainty.

| Risk | City keeps: expected cost | Partner holds: expected cost | Carrying charge | Partner's price |
| --- | --- | --- | --- | --- |
| Construction | 40% × 200 = **80** | 20% × 150 = 30 | 15 | **45** |
| Demand | 30% × 200 = **60** | 30% × 200 = 60 | 40 | **100** |
| Political | 10% × 300 = **30** | 30% × 300 = 90 | 40 | **130** |
| Currency | 25% × 240 = **60** | 25% × 240 = 60 | 40 | **100** |

Read each row causally:

- **Construction: transfer it.** A builder on a fixed-price, fixed-date contract loses money on every overrun, and it has the means to prevent one. The city pays 45 to shed 80, a gain of 35.
- **Demand: keep it.** The partner cannot change the traffic, so its expected cost equals the city's. The city would pay 40 extra for nothing. It can keep the risk by using an availability payment.
- **Political: keep it.** The example assumes that a city which pays nothing for a toll freeze is more willing to impose one. The chance rises from 10% to 30%, and the partner prices that in.
- **Currency: don't just move it; try to remove it.** Suppose borrowing in pesos costs 20 more in extra interest. Debt and tolls are then in the same currency. Paying 20 beats keeping (60) and transferring (100). The "cheaper" dollar loan was not cheaper.

#### Step 4: The picture

```mermaid
flowchart TD
    A["Take one risk from the register"] --> B{"Is removing it at source the cheapest option?"}
    B -- "Yes" --> R["Remove it, e.g. borrow in the currency you earn"]
    B -- "No" --> C{"Who can change its chance or damage?"}
    C -- "Public authority" --> K["Keep it public"]
    C -- "Private partner" --> D{"Partner's price below public's expected cost?"}
    C -- "Neither" --> E["Ask who can absorb it most cheaply"]
    E --> D
    D -- "No" --> K
    D -- "Yes" --> F{"Can the partner actually pay if it happens?"}
    F -- "Yes" --> T["Transfer it by contract"]
    F -- "No" --> S["Split it, or keep it"]
```

#### Step 5: The abstract rule

The **best-manager allocation principle** says each risk goes to whoever can manage it best. World Bank guidance, building on Timothy Irwin's work, unpacks "manage" into three abilities: influencing how likely the event is, limiting the harm it does to the project, and, where neither is possible, bearing it most cheaply. [ppp.worldbank.org](https://ppp.worldbank.org/print/pdf/node/5865)[ppp.worldbank.org](https://ppp.worldbank.org/public-private-partnership/allocating-risks)

Money then tests the allocation. Let $E_{\text{public}}$ be the expected cost if the government keeps the risk, $E_{\text{partner}}$ the expected cost in the partner's hands, and $C$ the carrying charge. The price is $P = E_{\text{partner}} + C$. Transfer only if $P < E_{\text{public}}$, which is the same as:

$$
E_{\text{public}} - E_{\text{partner}} > C
$$

In words: **the saving from better management must be bigger than the charge for carrying.**

---

### First-Principles Mechanism & Misconceptions

#### Why the lever and the bill must sit together

| Holder has... | Result |
| --- | --- |
| A lever and pays the bill | It works to prevent the loss |
| The bill but no lever | You pay a carrying charge and behavior does not change |
| A lever but no bill | It may be careless, since someone else pays |

#### Why carrying a risk costs money

- **Money must stand behind it.** Shakier cash flow means lenders lend less against it. The owners must put in more equity, and they require a higher return than lenders do.
- **Some risks move with the whole economy.** Traffic tends to fall in a recession. That market-wide part raises beta and so the required return. An overrun on one bridge is mostly firm-specific, which a diversified investor can spread.
- **One-project companies cannot spread much.** Even a firm-specific risk can carry a charge when lenders and owners have only this one asset to rely on.

How large can the price be? A European Investment Bank study of road projects found that PPP construction was priced about 24% above conventional public purchasing, other things equal. Its authors noted that the gap is close to typical overruns on publicly bought roads, which points to risk transfer as the main source of the difference. These are prices agreed in advance, in one sector. They do not show whether the trade was worth it. [deutsche-digitale-bibliothek](https://www.deutsche-digitale-bibliothek.de/item/NOCZHQ5CKX2OX6M73DSQW6HE3V2RU7GT)[econpapers.repec.org](https://econpapers.repec.org/RePEc:ris:eibefr:2006_001)

#### Misconception: "The more risk pushed to the private partner, the better the deal"

> [!question] Predict  
> For the bridge, rank three plans from cheapest to dearest for the city: **keep all four** risks, **transfer all four**, or **choose row by row**.

> [!check]- Answer & Why  
> **Refute:** transferring everything is the worst plan.
>
| Plan | Calculation | Expected cost to city |
| --- | --- | --- |
| Choose row by row | 45 + 60 + 30 + 20 | **155** |
| Keep all | 80 + 60 + 30 + 60 | **230** |
| Transfer all | 45 + 100 + 130 + 100 | **375** |
>
> **Repair:** transfer is a purchase. Buy it only where the partner's management saves more than the carrying charge. A contract that moves the most risk can simply be the most expensive one.

#### Boundary conditions

- **Capacity to pay.** A partner's loss is limited by its equity at risk. Lenders may take more, but if the service is essential, a large enough loss can end in a public rescue. Calling a PPP "off the government's books" therefore does not show that the government is free of the risk. The next unit follows how it comes back.
- **Split bundled risks.** "Construction delay" may mix land the city has not yet acquired (keep) with late materials ordered by the builder (transfer).
- **The register is judgment, not measurement.** A neat "40%" is still an estimate. Test it against similar past projects and find the break-even. For construction, transfer pays while the city's overrun chance exceeds 45 ÷ 200 = 22.5%. For demand, it would need to exceed 100 ÷ 200 = 50%, against an assumed 30%.
- **Expected cost assumes the holder can survive the bad case.** A small town facing a ruinous loss might reasonably pay more than the average cost to be protected.

---

### Contrasting Cases

#### Case A: demand risk was transferred, and the transfer held

Sydney's Cross City Tunnel opened in 2005 as a privately financed toll road. Forecasts had called for 90,000 vehicles a day. Use topped out near 35,000, the company broke its loan conditions, and by December 2006 it was in receivership (lenders had an outside manager take control). Investors and lenders absorbed losses, and the tunnel passed to new private owners. [apo](https://apo.org.au/node/60231)[financeasia](https://www.financeasia.com/article/new-buyers-bail-out-failed-cross-city-tunnel/84223)

So a transfer can protect the public. It does not prove the price or forecast was sound. A winning bidder may simply have been the most optimistic one.

#### Case B: currency risk sat with a company that could not carry it

In 1997, Manila's water system was split into two concessions. The West zone company, Maynilad, assumed 90% of the public water agency's foreign debt, and the peso then slid from roughly 26 to roughly 50 per US dollar by 2000. The contract did allow exchange losses to be recovered, but the company paid first and got the money back over the life of the contract. Recovery on paper did not supply cash when the bills arrived. Maynilad stopped paying the government its concession fees and went bankrupt in 2003. [ppp.worldbank.org](https://ppp.worldbank.org/public-private-partnership/sites/default/files/2022-05/private%20sector%20participation%20manila.pdf)[Wikipedia](https://en.wikipedia.org/wiki/Water_privatization_in_Metro_Manila)

Currency was not the only cause. Very low winning tariffs and failure to cut water losses also mattered.

#### Non-example: a register that allocates nothing

An authority lists 30 risks and writes "private partner" beside every one. It has no expected costs, no price, and no check that the partner can pay. This is a wish list, not an allocation.

| Question | Tunnel | Maynilad | Non-example |
| --- | --- | --- | --- |
| Could the holder influence the risk? | Only partly (e.g. the toll) | Not the exchange rate | Never asked |
| Could the holder absorb it? | Losses stayed with financiers | No | Never checked |
| Lesson | Transfer can hold | Allocation can fail | A label is not a transfer |

---

### Faded Example

> [!question] Complete the allocation  
> A city plans a rail line. Which risks should it transfer? Then total three plans: keep all, transfer all, choose row by row.
>
| Risk | City keeps | Partner's price |
| --- | --- | --- |
| Station building delay | 50% × 120 = ? | 40 |
| Too few riders (partner cannot influence) | 20% × 250 = ? | 85 |
| Track maintenance overrun (partner designs and maintains) | 60% × 50 = ? | 18 |

> [!check]- Answer & Why
>
> - **Delay:** keeping costs 60 and the price is 40, so **transfer**.
> - **Riders:** keeping costs 50 and the price is 85, so **keep**. The partner has no lever.
> - **Maintenance:** keeping costs 30 and the price is 18, so **transfer**. A partner that will maintain the track has reason to build it well.
>
> Keep all = 60 + 50 + 30 = **140**. Transfer all = 40 + 85 + 18 = **143**. Choose row by row = 40 + 50 + 18 = **108**.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism  
> From memory: why is it usually poor value to transfer a risk that the partner cannot influence? Use $E_{\text{public}}$, $E_{\text{partner}}$ and $C$. When could it still make sense?

> [!check]- Answer & Why  
> With no lever, $E_{\text{partner}}$ is about equal to $E_{\text{public}}$. The saving is about zero, so it cannot exceed a positive charge $C$. It can still make sense if the partner can **absorb** the risk more cheaply than the public, for example by spreading it across many projects. Then the price itself can fall below the public's true cost of keeping it, including the harm of a loss it would struggle to bear.

> [!question] 2. Discrimination  
> Who should hold each, and why?  
> (a) Delay because the city has not acquired the land.  
> (b) Delay because the builder ordered steel late.  
> (c) Higher cost of running the toll booths because of poor staff scheduling.

> [!check]- Answer & Why
>
> - **(a) City.** It controls land acquisition.
> - **(b) Partner,** passed to the builder. The builder controls ordering.
> - **(c) Partner,** passed to the operator. Scheduling is its lever.
>
> (a) and (b) both show up as "delay". Allocate by **cause and control**, not by the symptom.

> [!question] 3. Novel transfer  
> A water treatment PPP faces a 10% chance of a 400 million flood loss. The sponsor has 80 million of equity at stake and offers to "take the whole flood risk" for 30 million. Assume there is no insurance, lenders absorb nothing extra, and the city must rescue the plant because water is essential. Should the city accept?

> [!check]- Answer & Why  
> **No.** It looks attractive because 30 is less than the city's expected cost of 10% × 400 = 40. But the partner can absorb only 80. The city still carries 10% × (400 − 80) = 32. Total cost with the "transfer" is 30 + 32 = **62**, compared with **40** for keeping it. The city would pay 30 to remove only 8 of expected cost. Check capacity before comparing prices.

> [!question] 4. Spiral link: required return and the contract web  
> A bridge company faces (i) a one-off construction overrun and (ii) lower traffic in recessions. Which should raise the required return more? Which contract moves (i) out of the project company, and what happens to anything that contract leaves out?

> [!check]- Answer & Why  
> **(ii)** has the larger market-wide part, so it raises beta and the required return. An overrun is mostly firm-specific, so put its expected cost in the cash flows rather than padding the discount rate. A **fixed-price, date-certain construction contract** moves (i) to the builder. Anything it excludes **stays in the project company**, so read the exclusions, and check that the builder can pay.

---

### Retention Anchors

**Primitives**

- **Risk register:** one row per risk, with trigger, chance, cost and who can influence it.
- **Best-manager allocation principle:** control the likelihood, control the damage, or absorb it most cheaply.
- **Price charged for transferred risk:** partner's expected cost + carrying charge.

**Causal edges**

- Lever + bill → prevention.
- Bill without lever → extra price and no improvement.
- Lever without bill → weaker care.
- Loss larger than the holder's capacity → the transfer is partly on paper.
- Transfer only when $E_{\text{public}} - E_{\text{partner}} > C$, **and** the partner can pay.

**Refuted**

- ✗ "More transfer means a better deal." In the bridge case, transferring everything cost 375 against 155 for choosing row by row.
- ✗ "Signing it over removes it from the public." A partner can only bear what it can pay.
- ✗ "A precise register is an accurate one." Every chance is an assumption to test.
