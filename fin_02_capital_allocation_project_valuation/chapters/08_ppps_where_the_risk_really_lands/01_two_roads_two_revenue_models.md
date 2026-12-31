## Two Roads, Two Revenue Models

### Advance Organizer

In chapter 7 you saw that a project company sits at the centre of a web of contracts (revenue, construction, operating and loan), each deciding which risks stay inside the company. In Wreck 3, a private toll road concession met far less traffic than forecast, and the trouble came back to the public.

This unit takes one line of that web, **the revenue contract**, and asks:

**When fewer people use the asset than expected, who loses money?**

The setting is a **public-private partnership (PPP)**. This is a long-term contract in which a public body has a private company finance, build and run a public asset, such as a road or hospital. The company is repaid over many years by users, by government, or both. Usage of the term differs between countries, and this unit uses it in this broad sense.

> [!question] Entry Prediction  
> Two identical roads have the same building cost, loan and traffic forecast.
>
> - **Road U:** the private company charges drivers a toll and keeps it.
> - **Road A:** the government keeps the tolls and pays the company a fixed yearly fee for keeping the road open and in good condition.
>
> Traffic arrives 30% below forecast. Which company is in trouble? Does anyone else lose money? Write down your answer before reading on.

> [!check]- Answer & Why  
> Road U's company is in trouble, because its income falls with every missing driver. Road A's company is paid the same as before, so **the government loses instead**: it collects fewer tolls but owes the same fee. The missing money has not disappeared. The contract has placed it on a different party.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete case

Each road costs $500m to build. The money comes from a $400m loan and $100m from the **sponsor** (the owner, whose money is the equity). Each year the loan requires a fixed **debt service** (interest plus repayment) of $36m.

To isolate the effect of traffic, we ignore tax, inflation and timing gaps in cash. We also assume running costs and the toll stay the same when traffic changes.

In a forecast year, the two companies look identical:

| Forecast year ($m) | Road U | Road A |
| --- | --- | --- |
| Revenue | 70 (10m trips × $7 toll) | 70 (fixed fee) |
| Running costs | 20 | 20 |
| Cash flow available for debt service (CFADS) | 50 | 50 |
| Debt service | 36 | 36 |
| Left for the sponsor | 14 | 14 |
| Debt service coverage ratio (DSCR) | 1.39 | 1.39 |

The **DSCR** is CFADS divided by debt service. A value of 1.39 means there is $1.39 of available cash for each $1 owed to lenders that year.

The 1.39 looks precise, but on Road U it rests entirely on a guess of 10m trips. A figure with two decimal places is only as accurate as that forecast.

#### Step 2: Worked example, Road U with 7m trips

1. **Find revenue.** $7 \times 7 = 49$, so $49m. *Why:* the company earns only when a driver pays.
2. **Subtract running costs.** $49 - 20 = 29$. *Why:* we assumed the road must be maintained and staffed however many cars use it.
3. **Compare with debt service.** $29 / 36 \approx 0.81$. *Why:* the loan payment is a fixed promise and does not shrink with traffic.
4. **Allocate the loss.** CFADS fell by $21m. The sponsor loses its $14m first, and the remaining $7m is a shortfall to lenders. *Why:* equity is the residual claim, paid after debt.

If the company holds an $18m debt service reserve account (a cash cushion for lenders), it can cover a $7m gap for about two and a half years. The cushion delays the lenders' problem without curing it. If traffic stays low, lenders may step in and restructure the loan.

#### Step 3: Worked example, Road A with 7m trips

1. **Find the company's revenue.** It is still $70m. *Why:* the fee depends on the road being available, and it is.
2. **Find the company's coverage.** $(70 - 20) / 36 \approx 1.39$. *Why:* none of the company's inputs changed.
3. **Find the government's position.** It collects $7 \times 7 = 49$ and pays 70, so it is $21m short. *Why:* it kept the tolls, so it kept the uncertainty about them.
4. **Find the cost per trip.** It was $70 / 10 = 7$ dollars and is now $70 / 7 = 10$ dollars. *Why:* the public pays the same total for less use.

#### Step 4: The picture

```mermaid
flowchart TD
    S["Traffic 30 percent below forecast<br/>Toll cash down 21m a year"] --> Q{"Does the company's revenue<br/>move with usage?"}
    Q -->|"Yes: company keeps tolls"| E["Sponsor loses 14m first"]
    E --> L["Lenders are then short 7m"]
    Q -->|"No: fixed availability fee"| P["Company still receives 70m"]
    P --> G["Government collects 49m, pays 70m<br/>Public is short 21m"]
```

| Who loses in one year ($m) | Road U | Road A |
| --- | --- | --- |
| Sponsor | 14 | 0 |
| Lenders | 7 | 0 |
| Government (taxpayers) | 0 | 21 |
| **Total** | **21** | **21** |

#### Step 5: Name the pattern

- **User-pays demand risk:** the company's revenue comes from users' charges, so low usage cuts its cash. The sponsor absorbs the loss first, then the lenders.
- **Availability payment:** a regular fee from a public body, paid for keeping the asset open to an agreed standard, however many people use it. Failing the standard leads to deductions.

For price per use $p$, change in usage $\Delta Q$, and everything else held fixed:

$$
\text{User-pays: change in company cash} = p \times \Delta Q
$$

$$
\text{Availability payment: change in company cash} = 0
$$

In the second case, the $p \times \Delta Q$ lands on whoever collects the charges. If nobody charges users, no cash shortfall appears, but the public still pays the full fee for less use.

**The invariant rule:** demand risk sits with whoever's money, or value received, changes when usage changes.

#### Step 6: Your turn (faded examples)

> [!question] Faded Example 1: When do Road U's lenders start to be exposed?
>
> - Step 1 (done): lenders are just covered when DSCR = 1.00, so CFADS = $36m.
> - Step 2 (done): revenue must cover running costs too, so revenue = 36 + 20 = $56m.
> - Step 3 (yours): how many trips is that, and how far below forecast?

> [!check]- Answer & Why  
> $56 / 7 = 8$m trips, which is **20% below forecast**. Down to that point, the year's loss falls on the sponsor alone, because its $14m is a buffer beneath the lenders. Below 8m trips the buffer is gone and lenders are short. A lock-up rule in the loan could stop payments to the sponsor even earlier.

> [!question] Faded Example 2: Road A closes some lanes  
> Poor maintenance triggers a 10% deduction from the $70m fee. Running costs stay at $20m.
>
> - Step 1 (done): the deduction is $7m, so revenue is $63m.
> - Steps 2 and 3 (yours): find the DSCR, and say who loses the $7m.

> [!check]- Answer & Why  
> CFADS is $63 - 20 = 43$, and DSCR is $43 / 36 \approx 1.19$. **The sponsor loses the $7m**, receiving $7m instead of $14m. An availability payment protects the company from low usage, but not from its own poor performance. If the loan locked up payouts below 1.20, the remaining $7m would also be held inside the company for now.

---

### First-Principles Mechanism & Misconceptions

#### Why the risk lands where it does

The road does not know which contract it has. Drivers stay away for the same reasons either way. What differs is the **payment formula**, which decides whose income is connected to the number of drivers.

Under user-pays, that connection runs into a company with a fixed loan payment. A moderate fall in traffic therefore becomes a large fall in the sponsor's cash: here, 30% less traffic removes all of it.

Under an availability payment, the connection runs to the public body. The company's steadier contracted cash can usually support more debt. That comes from the revenue contract, and it does not show that debt is always cheaper or safer. A large fixed loan on an uncertain toll forecast makes failure more likely.

#### Boundary conditions

- **"Protected from demand" does not mean "safe".** The company still faces deductions, running-cost overruns and the chance that the public body fails to pay.
- **Contracts can mix the two.** A fixed fee plus a per-user amount splits demand risk, so read the formula rather than the label.
- **Upside moves too.** If traffic beats the forecast, Road U's sponsor gains. On Road A, the government collects the extra tolls.
- **User-pays does not seal the public off.** As in Wreck 3, a failing project that the public relies on can still end in a public rescue.

#### Misconception: "A PPP means private money pays, so the public pays nothing"

> [!question] Predict  
> A minister announces: "A private company is putting up all $500m, so this road costs the public nothing." The contract is Road A's. What is wrong with the claim?

> [!check]- Answer & Why  
> The company **finances** the road (puts up money first). It does not **fund** it (bear the final bill). Its lenders and sponsor expect repayment with a return, and here that comes from a government fee of $70m every year of the contract.

**Refute.** The government need not borrow the $500m today, but it has promised a long series of payments. Tolls may cover all, some or none of them. On Road U, the public still pays, as drivers paying tolls.

**Repair.** Replace "Who puts up the money?" with two questions:

1. **Who ultimately pays it back?** Users, taxpayers or both.
2. **Who is short if usage disappoints?** Follow the payment formula.

A PPP can move some risks to private parties. It does not remove the cost, and it does not automatically move all risk away from the public.

---

### Contrasting Cases

| Case | Who pays the company | What its revenue depends on | Who loses if usage is low | PPP? |
| --- | --- | --- | --- | --- |
| Toll bridge; company keeps tolls | Users | Number of crossings | Sponsor, then lenders | Yes |
| Privately financed and run hospital; fixed yearly fee | Government | Rooms and services meeting standards | Public, which pays in full for less use | Yes |
| Road with no toll booths; government pays per vehicle (a "shadow toll") | Government | Number of vehicles | Sponsor, then lenders; government pays less | Yes |
| **Non-example:** government borrows, pays a builder on completion, then runs the road itself | Government pays for construction only | Delivering the building work | Public | No |

**What to notice.** The hospital and the shadow-toll road both have government writing the cheque, yet demand risk sits in opposite places. "Who pays?" is not enough. Ask **"Does the payment change with usage?"**

The non-example lacks a private company that finances and operates the asset over the long term. Hiring a private builder alone does not make a PPP.

---

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Why can the same traffic shortfall ruin one project company and leave another's cash unchanged?

> [!check]- Answer & Why  
> The revenue formulas differ. Under user-pays, revenue is price times usage, so fewer users mean less cash against a fixed loan payment. Under an availability payment, revenue depends on the asset meeting its standard, so the shortfall falls on the public side.

> [!question] 2. Discrimination  
> Who bears demand risk under each clause?
>
> - (a) "The authority pays $40m a year while all classrooms meet the standard."
> - (b) "The operator retains all passenger fares."
> - (c) "The authority pays the operator $3 for each passenger carried."

> [!check]- Answer & Why
>
> - (a) **The public.** Pupil numbers do not change the fee.
> - (b) **The operator's owners, then its lenders.** Fewer fares mean less cash.
> - (c) **The operator's owners, then its lenders.** Government pays, but the amount still moves with passenger numbers.

> [!question] 3. Novel transfer  
> A private company runs a plant that turns seawater into drinking water. A public water utility sells the water to households. At forecast, sales are $90m a year, running costs $30m and debt service $45m. Demand then falls 25%, and running costs stay the same.
>
> Find who loses, and how much, if the company is paid (i) a fixed $90m for keeping the plant available, or (ii) whatever the water sales bring in.

> [!check]- Answer & Why  
> At forecast, CFADS is $60m and the sponsor receives $15m. Sales fall to $67.5m.
>
> **(i) Availability payment:** company CFADS stays at $60m and DSCR at about 1.33. The utility collects $67.5m and pays $90m, so **the public side is short $22.5m**.
>
> **(ii) User-pays:** company CFADS is $67.5 - 30 = 37.5$ and DSCR about 0.83. **The sponsor loses $15m and lenders are short $7.5m**, before any reserve.
>
> Both total $22.5m. The contract changed where it landed.

> [!question] 4. Spiral link: back to Wreck 3  
> Suppose that toll road had instead been paid for by availability payment. What would have changed when traffic disappointed, and what would not?

> [!check]- Answer & Why  
> **Changed:** the company's revenue would not have fallen with traffic, so the shortfall would not by itself have broken its ability to pay lenders. The public would have carried it from the start, through fees not matched by tolls or by use.
>
> **Unchanged:** the forecast would still have been wrong, and the road would still have been used less than planned. A revenue model assigns the consequences of a bad forecast without improving the forecast.

---

### Retention Anchors

**Primitives**

- **PPP:** a long-term contract for private finance, building and operation of a public asset.
- **User-pays demand risk:** company cash moves with usage.
- **Availability payment:** company cash depends on the asset meeting its standard.

**Causal edges**

- Low usage + user-pays → less CFADS → sponsor loses first → then lenders.
- Low usage + availability payment → company cash unchanged → public pays the same for less.
- Poor performance + availability payment → deductions → the company loses.
- Government pays per user → demand risk stays with the company.

**Refuted misconceptions**

- ~~Private finance means no public cost.~~ Users or taxpayers still repay it.
- ~~A PPP moves all risk away from the public.~~ It depends on the contract, and a rescue can bring losses back.
- ~~Government pays, so government bears demand risk.~~ Check whether payment varies with usage.
- ~~A precise coverage ratio is a reliable one.~~ It is only as good as the forecast beneath it.

**One question to carry:** *When one fewer person turns up, whose money or value changes?*
