## Sri Lanka 2022: When Foreign Exchange Runs Out

### Advance Organizer

**Where you are.** This unit turns the balance of payments into a survival budget. From *From Flows to Fragility*, you know that a country's foreign asset position is what it owns abroad minus what it owes, and that debt owed in foreign currency is especially fragile.

**The problem it solves.** Given what a country holds, what it must buy abroad and what it must repay, can you tell when it runs out of room, and what then has to give?

**Three terms first:**

- **Dollars** here means foreign currency, the money that overseas sellers and lenders accept. Sri Lanka's own money is the rupee.
- A **sovereign bond** is a government's tradable IOU. **Principal** is the amount borrowed, separate from the interest on it.
- The **IMF** (International Monetary Fund) is an institution funded by member countries that lends foreign currency to members in trouble, with conditions attached.

> [!question] Entry Prediction  
> It is early 2022. Sri Lanka's central bank can create rupees without limit. The country's reserve of foreign money is about $3bn, its yearly imports are over $20bn, and about $7bn of foreign-currency debt payments fall due this year.
>
> 1. Can the central bank print its way out?
> 2. What do you expect to give way?

> [!check]- Answer & Why
>
> 1. **No.** Creating rupees adds rupees. It adds no dollars, and the fuel supplier and the bondholder are owed dollars.
> 2. Reserves were run down first. Then imports were squeezed, causing shortages, and many debt payments were suspended. When dollars coming in plus dollars saved cannot cover dollars due, something on the spending or paying side must shrink.

---

### Concrete-to-Abstract Model

#### The episode

| When | What happened |
| --- | --- |
| 2019 | Bombings in April hit tourism. Large tax cuts followed late in the year. Reserves ended at $7.6bn. |
| 2020 | The pandemic wiped out tourist earnings, and the government lost access to the international bond market. |
| 2020 to Jan 2022 | Maturing bonds were repaid anyway: $1bn twice, then $500m. |
| End 2021 | Reserves were down to $3.1bn, including $1.5bn borrowed from China's central bank. |
| March 2022 | Reserves stood at about $1.93bn, with fuel and food shortages spreading. |
| 12 April 2022 | The government suspended payments to private and foreign-government lenders. [sundaytimes.lk/220327/1LKAEA2022001.pdf +2](https://sundaytimes.lk/220327/1LKAEA2022001.pdf) |

#### Primitive 1: Foreign-exchange reserves

**Foreign-exchange reserves** are the foreign-currency assets held by the central bank that it can use to make payments abroad. They are a **stock**, filled and drained by **flows**.

The headline figure (**gross** reserves) can differ sharply from what is **usable**. China's $1.5bn came through a *swap line*, an agreement between two central banks to lend each other money. It counted in Sri Lanka's reserves, but it could only be used if reserves covered three months of imports. They did not. The money was on the books and out of reach. [m.investing.com](https://m.investing.com/news/forex-news/sri-lanka-will-need-5-billion-in-next-six-months-for-essentials-prime-minister-2834191?ampMode=1)

<!-- tapestry-visual:start id=ch05.it05.v1 -->
![A tank with two inflow pipes and two outflow pipes. A small pool of usable reserves sits beside a padlocked compartment holding the borrowed swap money.](Attachments/ch05_it05_v1.jpg)
*The headline level includes water that cannot reach the outlet pipes.*
<!-- tapestry-visual:end id=ch05.it05.v1 -->

In the picture, the water level is reserves and the pipes are yearly flows. **Where the analogy breaks:** real pipes are independent, but these are not. Cutting imported fuel can reduce export earnings, and lenders may close the borrowing pipe *because* they see the level falling.

#### Primitive 2: Import cover

**Import cover** asks how long reserves would pay for imports if reserves were the only source of dollars.

$$
\text{Import cover (months)} = \frac{\text{Reserves}}{\text{Annual imports} \div 12}
$$

| End of | Gross reserves | Import cover (IMF measure) |
| --- | --- | --- |
| 2019 | $7.6bn | 5.0 months |
| 2020 | $5.7bn | 3.1 months |
| 2021 | $3.1bn | 1.5 months [sundaytimes](https://sundaytimes.lk/220327/1LKAEA2022001.pdf) |

Three months is a common rule of thumb for a minimum, not a law. Definitions also vary. The IMF divides by the *coming* year's imports of goods and services. Sri Lanka's central bank reported 1.8 months for end-2021 on its own basis. Always check what is in the numerator and the denominator. [cbsl](https://www.cbsl.gov.lk/sites/default/files/cbslweb_documents/publications/AR_2021_presentation_e.pdf)

#### Primitive 3: Sudden stop

A **sudden stop** is an abrupt halt in new money from foreign lenders and investors. Old debts still fall due, but nobody will lend the replacement, so **rollover** fails.

This is the Northern Rock problem at national scale. Northern Rock relied on funding that had to keep being renewed, and then it was not. The difference is the rescuer. The Bank of England could create pounds for Northern Rock, but no Sri Lankan institution can create dollars.

Notice the timing: market access closed in 2020, but the suspension came in 2022. Reserves filled the gap until they could not.

#### The structure

```mermaid
flowchart TD
    A["Dollars in: exports, remittances, new loans"] --> R["Usable reserves"]
    R --> B["Dollars out: imports, interest, principal due"]
    S["Sudden stop: new loans dry up"] -->|shrinks inflow| A
    R --> Q{"Can reserves absorb the shortfall?"}
    Q -->|Yes| T["Reserves fall, time is bought"]
    Q -->|No| F["Forced adjustment"]
    F --> F1["Buy less from abroad"]
    F --> F2["Find new financing"]
    F --> F3["Do not pay on time: default"]
    T -.->|lenders grow warier| S
```

#### The invariant

$$
R_{\text{end}} = R_{\text{start}} + CA + N - P
$$

- $R$ is usable reserves.
- $CA$ is the current account balance, negative for a deficit. It already includes interest, so do not count interest twice.
- $N$ is new foreign money coming in (loans and investment).
- $P$ is principal falling due.

Reserves cannot go below zero. If the arithmetic gives a negative $R_{\text{end}}$, that number is not a forecast. It is the size of the **gap** that someone is forced to close.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: Sri Lanka, looking ahead into 2022

These are rounded, simplified figures based on the IMF's early-2022 report. The split of debt payments into interest and principal, and the $3bn of new financing, are my illustrative assumptions. [sundaytimes](https://sundaytimes.lk/220327/1LKAEA2022001.pdf)

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Usable reserves | $3.1 - 1.5 = 1.6$bn | Locked money cannot pay a bill. |
| 2. Usable import cover | $1.6 \div (25 \div 12) \approx 0.8$ months | Shows how thin the buffer is: under a month, not 1.5. |
| 3. Current account | $18 + 6 - 25 - 2 = -3$bn | Exports 18 and remittances 6 (money sent home by workers abroad), less imports 25 and net interest and other income paid 2. |
| 4. Apply the invariant | $1.6 - 3 + 3 - 5 = -3.4$bn | New financing is 3, principal due is 5. |
| 5. Read the result | Gap of $3.4bn | Even spending every usable dollar is not enough. |

As a cross-check, IMF staff's own projection also left about $2.8bn of financing unidentified for 2022. [sundaytimes](https://sundaytimes.lk/220327/1LKAEA2022001.pdf)

#### Step 6: What closes the gap?

| Lever | What it means here | Trade-off |
| --- | --- | --- |
| **Buy less** | Cut imports by 3.4 out of 25, about 14% | Less fuel, medicine and factory inputs, so lower output |
| **Borrow more** | Credit from friendly governments or the IMF | Takes time, carries conditions, and must be repaid |
| **Pay later or less** | Suspend payments, then *restructure* (renegotiate dates, interest or amount) | Loses lenders' trust and takes years to settle |

Squeezing imports through lower spending is costly. Suppose a quarter of spending goes on imports (illustrative). Removing $3.4bn of imports then needs total spending to fall by about $13.6bn, roughly 15% of GDP. Three quarters of that cut would hit home-produced goods and jobs, before the spending multiplier makes it worse.

**What happened** was all three. Payments were suspended. Goods imports fell from $20.6bn in 2021 to $18.3bn in 2022. The IMF approved a loan of about $3bn in March 2023. The economy shrank by roughly 7% in 2022, and inflation peaked near 70%. [cbsl](https://www.cbsl.gov.lk/sites/default/files/cbslweb_documents/publications/annual_report/2022/en/9_Chapter_05.pdf)[imf](https://www.imf.org/en/news/articles/2026/10/04/pr26318-sri-lanka-imf-reaches-sla-on-7th-review-under-the-eff)

#### Faded practice: your turn

Country K has usable reserves of $4bn, imports of $36bn a year, and principal of $6bn falling due.

- **Done for you:** import cover is $4 \div 3 \approx 1.3$ months.
- **Done for you:** exports are 24, transfers 5 and interest paid 3, so $CA = 24 + 5 - 36 - 3 = -10$bn.
- **Also given:** new financing is normally $15bn, so $R_{\text{end}} = 4 - 10 + 15 - 6 = 3$bn. It is strained but paying.

> [!question] Faded step  
> A sudden stop cuts new financing to $5bn.
>
> 1. What does the invariant give for $R_{\text{end}}$, and what does that number mean?
> 2. Creditors agree to postpone $4bn of principal. By what percentage must imports still fall?

> [!check]- Answer & Why
>
> 1. $4 - 10 + 5 - 6 = -7$bn. Reserves cannot be negative, so there is a $7bn gap.
> 2. Postponement covers $4bn, leaving $3bn. That is $3 \div 36 \approx 8.3\%$ of imports.
>
> This assumes exports hold up and leaves reserves at **zero**. A real plan needs a buffer, so the adjustment would have to be larger.

#### Misconception repair 1: "A country can print money to pay for imports and foreign debt"

It can print **its own** money. During 2020 and 2021, Sri Lanka's central bank directly financed large budget deficits, and the dollars still ran out. [sundaytimes](https://sundaytimes.lk/220327/1LKAEA2022001.pdf)

Follow the balance sheets. When the central bank lends new rupees to the government, it gains a rupee claim and issues rupee money. No dollar asset appears. Commercial banks are the same: they do not merely pass on existing deposits, since a new loan *creates* a deposit. But a rupee loan creates a **rupee** deposit.

New rupees can be used to bid for dollars, but the bidding adds no dollars to the country. It can add to inflation.

**Boundary:** a government owing debt in its own currency can create the money to repay it, at the risk of inflation. That protection does not extend to dollar debt.

This is also why a government is not simply a big household. It can tax, and it can create its own currency. No court can sell off a country to repay lenders, so debts get renegotiated. And national spending cuts shrink national income. Still, none of those powers manufactures foreign currency.

#### Misconception repair 2: "Reserves are a rainy-day fund for anything"

- **They are not spare government cash.** They sit on the central bank's balance sheet with liabilities against them. To obtain them, the government normally has to give something in exchange.
- **They are for foreign payments.** A teacher's salary is paid in rupees.
- **Some may be borrowed or locked**, like the China swap.
- **Each dollar is spent once.** The authorities used most of their reserves on external debt payments, hoping to preserve their standing with lenders. Those dollars were then unavailable for fuel. [imf](https://www.imf.org/-/media/files/publications/wp/2025/english/wpiea2025175-source-pdf.pdf)

#### A related trap: "A trade deficit is a loss"

It is not a loss in itself. The country receives goods now and pays by borrowing or selling assets. That can be sensible if the funds are stable and build future earning power. Sri Lanka's danger was the combination of foreign-currency debt coming due, a thin buffer and lenders who stopped.

---

### Exit Check (Production & Transfer)

> [!question] Explain the chain  
> Sri Lanka lost bond market access in 2020 but suspended payments in April 2022. In three or four causal links, explain what filled the interval and why waiting left fewer choices.

> [!check]- Answer & Why  
> Lenders stopped supplying new dollars → maturing bonds and the current account deficit had to be met from reserves and patchwork support → reserves and import cover collapsed → with no buffer left, the adjustment had to fall at once on imports and on payments to creditors.
>
> Waiting mattered because reserves are what let a country adjust gradually or negotiate calmly. Spending them on repayments postponed the problem without removing it.

> [!question] New case: Veldania  
> Veldania reports gross reserves of $9bn. This includes a $3bn swap usable only when gross reserves cover at least three months of imports. Imports are $48bn a year, the current account deficit is $5bn, and $7bn of principal falls due. New foreign financing drops from $11bn to $3bn.
>
> The finance minister says: "Reserves of $9bn exceed our $7bn repayment, and the central bank can print whatever else we need."
>
> 1. Assess the claim with numbers.
> 2. Name the ways to close any gap.
> 3. What further judgment decides whether a temporary loan is enough?

> [!check]- Answer & Why
>
> 1. Monthly imports are $4bn, so gross cover is 2.25 months. The swap is locked and usable reserves are $6bn, or 1.5 months. Then $R_{\text{end}} = 6 - 5 + 3 - 7 = -3$bn. The minister compares reserves with the bond alone, forgetting the deficit and the locked money. Printing local currency supplies none of the missing $3bn.
> 2. Raise at least $3bn through some mix of lower imports (or higher exports), additional financing and postponed payments. More than $3bn is needed to keep any buffer.
> 3. **Liquidity or solvency**, the question from Silicon Valley Bank. If Veldania can repay over time, a bridging loan may work. If its debt exceeds what it can realistically service, new loans only delay the problem, and restructuring is needed. The one-year budget shows a cash gap but cannot settle this alone.

**Epilogue.** By late 2026, the IMF described Sri Lanka's debt restructuring as largely complete, with gross reserves of $6.9bn at end-September. It also judged that debt risks remain high. [cbsl](https://www.cbsl.gov.lk/en/node/21260)

---

### Retention Anchors

**Core primitives**

- **Foreign-exchange reserves:** the central bank's stock of foreign-currency assets. Check how much is actually usable.
- **Import cover:** reserves divided by monthly imports.
- **Sudden stop:** new foreign money halts while old obligations remain.

**Causal edges**

- Deficit plus principal due, minus new financing → reserves drain.
- Buffer exhausted → spend less abroad, find financing or miss payments.
- Printing local currency → more local money, but no new foreign currency.
- Sharp import cuts → shortages and lower output.

**Boundary conditions**

- The constraint bites hardest when obligations are in **foreign** currency.
- A reserve number means little without imports, debt falling due and usability beside it.
- A deficit becomes dangerous through how it is financed and whether that financing can stop.
- Running out of cash does not by itself prove insolvency.
