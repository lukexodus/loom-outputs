## The Contract Web That Carries the Risk

### Advance Organizer

**Where you are.** In *A Wall Around One Project*, you saw a special purpose vehicle (a company created to own one project) borrow non-recourse debt, so lenders can claim that project's cash and assets but not the sponsors' other wealth.

**The problem.** The project company has no other business to absorb a shock. It therefore signs contracts that try to push risks onto other parties. Your job is to follow a loss through those contracts and find **who finally pays**.

**The broken model to watch for.** A project's discounted cash flow (DCF) spreadsheet reports net present value to two decimals and contains this line:

| Risk | Cost in model | Analyst's note |
| --- | --- | --- |
| Construction delay | $0.00 | "Fixed-price contract signed" |

The number looks precise. The rest of this unit tests whether it is accurate.

> [!question] Entry Prediction  
> A builder signs to finish a power plant for a fixed price by a fixed date. It finishes 9 months late through its own fault. It is financially healthy and pays everything the contract requires.
>
> How much of the loss does the project company bear: **none, some, or all**? Name the contract term you would check.

> [!check]- Answer & Why  
> **Usually some.** A construction contract normally sets a late penalty at a preset rate per month, up to a maximum (the **cap**). If the real monthly loss exceeds the penalty rate, or the delay runs past the cap, the difference stays with the project company. "The builder is responsible" does not mean "the builder pays the whole loss."

### Concrete-to-Abstract Model

#### The concrete case: Harbor Power

Harbor Power is a project company building one power plant. It signs three contracts.

1. **Revenue contract.** This fixes how the project earns money. Here it is an **offtake contract**, meaning a buyer agrees in advance to buy the output. A utility will pay $8m per month once the plant runs. It charges Harbor $1m for each month of late supply. The contract ends on a fixed calendar date, so lost months are never recovered. (A **concession**, which you already know, is the other common form.)
2. **Fixed-price, date-certain construction contract.** The builder agrees to deliver for a set price by a set date. It pays $4m per month late, capped at $24m.
3. **Operating contract.** An operator agrees to run the plant for a fee and to pay compensation, up to a cap, if its mistakes reduce output.

#### The picture

```mermaid
flowchart LR
    L["Lenders"] -->|"non-recourse loan"| P
    S["Sponsors"] -->|"equity at risk"| P
    P["Harbor Power<br/>keeps every risk<br/>no one else takes"]
    P <-->|"revenue contract<br/>power for payment"| U["Utility"]
    P <-->|"construction contract<br/>price and date"| B["Builder"]
    P <-->|"operating contract<br/>fee and performance"| O["Operator"]
```

| Contract | Risk it tries to move | Where the protection can stop |
| --- | --- | --- |
| Revenue | Will anyone buy, and at what price? | Buyer cannot pay; plant cannot deliver; contract ends |
| Construction | Cost above the price; late finish | Excluded causes; penalty rate and cap; builder cannot pay |
| Operating | Poor running of the plant | Fault is not the operator's; cap; operator cannot pay |

Read each contract for what it actually promises. For example, a concession that only grants the right to charge tolls promises no cars, so traffic demand forecast risk stays with the project company.

#### The invariant: three tests

**Risk left inside the project company** is whatever part of a loss it cannot recover from someone else. Test every claimed transfer three ways.

```mermaid
flowchart TD
    A["A loss hits the project company"] --> B{"Covered?<br/>Does a contract name this cause?"}
    B -->|"No"| R["Left inside the project company"]
    B -->|"Yes"| C{"Capped?<br/>What do the rate and limit allow?"}
    C -->|"Excess over rate or cap"| R
    C -->|"Allowed claim"| D{"Collectable?<br/>Can the other side pay?"}
    D -->|"Unpaid part"| R
    D -->|"Paid part"| E["Borne by the other side"]
    R --> F["Hits sponsors' equity first,<br/>then can reach lenders"]
```

For a covered cause:

$$
\text{Recovery} = \text{MIN}(\text{penalty formula},\ \text{cap},\ \text{amount collectable})
$$

$$
\text{Left inside} = \text{Loss} - \text{Recovery}
$$

If the cause is not covered, recovery is zero. A contract does not erase a loss. It can only move the part that passes all three tests.

### Worked → Faded Practice + Misconception Repair

#### Worked example: a 9-month delay

The builder is at fault and financially healthy. Running costs of $2m per month are not incurred while the plant is closed.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Find the loss | Lost revenue $9 \times 8 = 72$, less avoided costs $9 \times 2 = 18$, plus utility penalty $9 \times 1 = 9$. **Loss = $63m** | Compare with and without the delay. Include what the delay triggers in *other* contracts. |
| 2. Covered? | Builder's own fault: **yes** | No coverage would mean no claim. |
| 3. Capped? | $\text{MIN}(9 \times 4,\ 24) = 24$ | The formula gives $36m, but the cap stops it at $24m. |
| 4. Collectable? | Healthy builder pays **$24m** | A claim helps only when cash arrives. |
| 5. Left inside | $63 - 24 = $ **$39m** | This is the gap nobody else covers. |

There are **two separate gaps**. Each month loses $7m but triggers only $4m of penalty, so $3m leaks from the first month. After month 6 the cap is reached, and the whole $7m leaks.

| Months late | Loss ($m) | Builder pays ($m) | Left inside ($m) |
| --- | --- | --- | --- |
| 0 | 0 | 0 | 0 |
| 3 | 21 | 12 | 9 |
| 6 | 42 | 24 | 18 |
| 9 | 63 | 24 | 39 |
| 12 | 84 | 24 | 60 |

#### Repair the model with the outside view

The builder's schedule says "on time." You learned to check such a claim against a reference class of similar past projects. Suppose (hypothetically) that class gives these weights:

| Delay | Weight | Left inside ($m) | Weighted ($m) |
| --- | --- | --- | --- |
| None | 50% | 0 | 0.0 |
| 3 months | 30% | 9 | 2.7 |
| 12 months | 20% | 60 | 12.0 |
| **Total** | **100%** |  | **14.7** |

The model's $0.00 should be an expected cost of **$14.7m**, placed in the cash flows in the periods where it would occur (and then discounted).

Run **each scenario** through the contract. The average delay is 3.3 months, which would suggest only $9.9m left inside. That shortcut misses how sharply the loss grows once the cap is hit.

> [!question] Faded step: finish the trace  
> Same contracts. The delay is **5 months**, the builder is at fault, but it is in trouble and only **$12m** can be collected from it.
>
> Given: loss $= 5 \times (8 - 2 + 1) = \$35\text{m}$, and the cause is covered.
>
> Find the allowed claim, the recovery, and the amount left inside.

> [!check]- Answer & Why
>
> - **Allowed claim:** $\text{MIN}(5 \times 4,\ 24) = \$20\text{m}$. The cap does not bite.
> - **Recovery:** $\text{MIN}(20,\ 12) = \$12\text{m}$. Ability to pay is now the tightest limit.
> - **Left inside:** $35 - 12 = \$23\text{m}$.
>
> A model that subtracts the $20m claim would show only $15m left inside and would be $8m too hopeful.

> [!question] Spot the gap  
> In year 3, a design flaw cracks a turbine. The builder's promise to repair defects lasted 2 years. The operator followed its instructions correctly. There is no insurance, and the utility pays only for power delivered. Who pays for the repair and lost sales?

> [!check]- Answer & Why  
> **The project company.** The builder's promise has expired, the operator is not at fault, and the utility owes nothing for undelivered power. Three signed contracts exist, yet none covers this event. Gaps often sit **between** contracts, where each party can correctly say "not mine."

#### Misconception: "We signed a contract, so the risk is gone"

A penalty clause is a **promised claim**, much like debt. It is worth only what the promiser can pay. A builder that fails may also leave the work unfinished, lengthening the delay, and a replacement may charge more than the unpaid balance. The same logic applies to revenue: a 20-year purchase promise from a buyer that cannot pay is not 20 years of secure cash.

**A real case.** The UK builder Carillion went into liquidation in January 2018 while building the Royal Liverpool University Hospital and the Midland Metropolitan Hospital for privately financed project companies. The signed building contracts could not make an insolvent builder finish. The private financing arrangements were later ended, public money completed both hospitals, and both opened years late.

The lesson reaches the public side too. Placing a risk in a private project company does not guarantee it stays there. If the service is essential and the company fails, a public rescue can bring cost back to taxpayers.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A colleague says: "All three contracts are signed, so set delay cost and revenue risk to zero." In two or three sentences, explain why this does not follow.

> [!check]- Answer & Why  
> A contract moves only the losses it **covers**, only up to its **rate and cap**, and only as far as the other side can **pay**. Everything else stays inside the project company, including events that fall between contracts. Zero is justified only if all three tests show full recovery in every plausible scenario.

> [!question] 2. Apply it to a new project  
> A water desalination company sells water to a city once the plant opens, at $5m per month, until a fixed end date. Running costs avoided while closed are $1m per month.
>
> The builder pays $3m per month of delay that is its fault, capped at $15m. Unexpected ground conditions are excluded. The plant opens **10 months late**: 4 months from ground conditions and 6 from the builder's errors. Only **$9m** can be collected from the builder.
>
> (a) How much loss is left inside?  
> (b) The city's finances are now deteriorating. What else must you challenge in the model?

> [!check]- Answer & Why  
> **(a) $31m.**
>
> - Loss: $10 \times (5 - 1) = \$40\text{m}$.
> - Covered: only the 6 months caused by the builder.
> - Capped: $\text{MIN}(6 \times 3,\ 15) = \$15\text{m}$.
> - Collectable: $\text{MIN}(15,\ 9) = \$9\text{m}$.
> - Left inside: $40 - 9 = \$31\text{m}$.
>
> **(b) The revenue line.** The purchase contract replaces much of the question "will anyone buy?" with "can and will the city pay?" Build scenarios for late, reduced, or missed payments into the cash flows. A signature alone does not make that revenue certain.

### Retention Anchors

**Core primitives**

- **Revenue contract:** how the project earns, through a concession or an offtake promise.
- **Fixed-price, date-certain construction contract:** a set price and finish date, backed by limited penalties.
- **Operating contract:** who runs the asset and what they owe for poor performance.
- **Risk left inside:** loss minus what is actually recovered.

**Causal chain**  
Event → loss to project company → **covered?** → **capped?** → **collectable?** → remainder hits sponsors' equity, then possibly lenders.

**Boundary conditions**

- A perfect payer still leaves a gap if the penalty rate or cap is too low.
- A generous clause is worth little if the payer cannot pay.
- Several contracts can still leave an event that none of them covers.
- Test delay and overrun scenarios using the outside view, one scenario at a time.

**One question to carry forward:** *If this goes wrong, whose cash actually leaves their account?*
