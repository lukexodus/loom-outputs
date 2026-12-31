## Capstone B: Unseen Panic

### Advance Organizer

**Where you are.** This is Unit 56 of 56. You receive a brief you have not seen, with gaps in it, and return three verdicts without help:

- **Exposure:** what the firm loses when prices move.
- **Fragility:** whether it can absorb that loss and pay whoever wants cash now.
- **Contagion:** who else gets hurt, and through which link.

**What you bring.**

- **Diagnose a Run Unaided:** compare the cash that can leave quickly with the cash you can raise quickly, then test whether raising it destroys equity.
- **Draw the Contagion Map:** draw firms as points and label each link with the channel that carries damage.
- **Capstone A:** test a hedge by asking what it leaves uncovered under stress.

**What is new.** Real briefs have holes. You will learn **diagnosis with missing data**, and how to attach **stated assumptions and a confidence level** to each verdict.

All firms in the practice cases are invented. Amounts are in $ millions unless stated otherwise.

> [!question] Entry Prediction  
> Kestrel Bank reports equity of $70 and holds $80 in cash. It owns AAA-rated paper (the top credit grade) and has a hedge (a contract that gains when its bonds lose). Rates and credit spreads have just jumped, and you do not know how many depositors will leave.
>
> Commit to two answers. (1) Does Kestrel belong on a map of firms that could spread trouble? (2) Can you give any verdict yet?

> [!check]- Answer & Why  
> (1) **Yes.** A top rating and a hedge do not remove price losses, short-term borrowing or links to other firms.
>
> (2) **Yes, some.** A verdict that comes out the same across every plausible value of the missing number can be given now. One that changes must be stated with the value at which it changes.

### Concrete-to-Abstract Model

#### Three real wrecks

**A rate shock.** In March 2023, Silicon Valley Bank held many long-term bonds, which had fallen in value as interest rates rose. Most of its deposits were uninsured, meaning above the government guarantee limit. It announced a loss on a bond sale, depositors tried to withdraw about $42 billion in one day, and it was closed the next morning. The US yield curve had inverted in 2022: short-term rates rose above long-term rates, a pattern that has often come before tighter lending.

**A hedging blowup.** In 2022, many UK pension funds used borrowed money in hedges against falling rates. Rates on government bonds instead shot up. The hedges demanded cash at once, funds sold government bonds to raise it, and those sales pushed rates higher still. The Bank of England stepped in to buy bonds.

**A top rating with a cliff.** In 2007–08, many AAA-rated slices of mortgage pools fell sharply in price and were downgraded. A slice could look safe while losses stayed small, then suffer badly when many loans failed together.

#### The shared skeleton

```mermaid
flowchart TD
    S["Shock: rates or spreads jump"] --> L["Loss in asset value"]
    L --> E["Thinner equity"]
    E --> R["Lenders and depositors ask for cash"]
    R --> B{"Enough ready cash?"}
    B -- "Yes" --> H["Holds for now"]
    B -- "No" --> F["Forced sale at a discount"]
    F --> E
    F --> P["Market price falls"]
    P --> O["Other holders lose"]
    R --> C["Linked firms and look-alikes come under pressure"]
```

Look at the loop from **forced sale** back to **thinner equity**. A cash problem (**illiquidity**) creates a loss, and enough loss creates **insolvency** (assets worth less than debts). During a panic you must test the two together.

#### The invariant: what a complete verdict contains

> **Claim + assumptions + confidence + the evidence that would change it.**

For missing data, work in four moves:

1. **Sort** every item into *given*, *calculated* or *missing*.
2. **Assume** a plausible low and high value for each missing item that matters.
3. **Calculate** both ends.
4. **Find the flip point**, the value at which the verdict changes.

This course uses a simple confidence rule:

| Confidence | Meaning |
| --- | --- |
| High | The verdict holds across the whole plausible range |
| Medium | It holds in your main case and flips only near an edge |
| Low | It flips well inside the plausible range |

Confidence describes **how firmly the verdict survives your unknowns**. It does not describe how bad the outcome is.

### Worked → Faded Practice + Misconception Repair

#### Worked example: Kestrel Bank

| Assets | Amount | Funding | Amount |
| --- | --- | --- | --- |
| Cash | 80 | Insured deposits | 250 |
| Government bonds | 400 | Uninsured deposits | 500 |
| AAA slice of a loan pool | 200 | Overnight loan from Finch Fund | 180 |
| Loans | 320 | Equity | 70 |
| **Total** | **1,000** | **Total** | **1,000** |

**The brief also says:**

- Government bonds have modified duration 6 (each 1 percentage point rise in rates cuts value by about 6%). They are carried at original cost, which was their market value before the shock.
- Rates rose 200 basis points (one basis point is 0.01 percentage point).
- The AAA slice pays a floating rate. Its spread duration is 4, and its spread (extra yield demanded for risk) widened 200 basis points.
- An interest-rate swap with Orchard Insurance gains $0.10 per basis point rise.
- Finch Fund is a money market fund, a pooled fund that lends short-term.
- Orchard has equity of $60, holds $300 of the same AAA slice, and owes Kestrel the swap gain.

**Step 0. Sort what is missing.** *Why first: it stops a guess from slipping in as a fact.*

The brief does not say how much money will leave, whether a lender will accept the AAA slice, what discount a loan sale needs, or whether Orchard has posted collateral (assets set aside to cover what it owes).

**Step 1. Exposure.** *Why: you need the loss before you can judge whether equity absorbs it.*

The bonds' DV01 (dollar change per basis point) is:

$$
400 \times 6 \times 0.0001 = 0.24
$$

| Item | Calculation | Effect |
| --- | --- | --- |
| Bonds | $0.24 \times 200$ | −48 |
| Swap | $0.10 \times 200$ | +20 |
| AAA slice | $200 \times 4 \times 0.02$ | −16 |
| **Net** |  | **−44** |

This is the first-order (straight-line) estimate. Curvature would make the bond loss somewhat smaller.

**Step 2. Solvency before any run.** *Why: the accounts may not show what the assets would fetch today.*

Economic equity is $70 - 44 = 26$. Assets are now worth $1000 - 48 + 20 - 16 = 956$. Leverage (assets divided by equity) is:

$$
956 / 26 \approx 36.8
$$

A further fall of under 3% in asset value would erase equity.

**Step 3. Liquidity.** *Why: positive equity cannot pay a withdrawal unless it can become cash in time.*

Runnable funding is uninsured deposits plus the Finch loan: $500 + 180 = 680$.

To borrow cash, Kestrel pledges assets. The lender applies a **haircut**, lending less than market value. **Assume** 5% on government bonds and 20% on the AAA slice, with cash available the same day.

| Ready cash | Calculation | Amount |
| --- | --- | --- |
| Cash |  | 80.0 |
| Against government bonds | $352 \times 0.95$ | 334.4 |
| Against AAA slice | $184 \times 0.80$ | 147.2 |
| **Total** |  | **561.6** |

Ready cash covers $561.6 / 680 \approx 83\%$ of runnable funding. If the lender refuses the slice, the total is 414.4, or about 61%.

**Step 4. Does the cash problem become a solvency problem?** *Why: this is the fire-sale threshold from earlier in the course.*

Suppose all 680 leaves and the slice is accepted. Kestrel is short $680 - 561.6 = 118.4$, so it must sell loans. **Assume** a 20% discount. Raising 118.4 means selling loans carried at 148:

$$
\text{sale loss} = 148 - 118.4 = 29.6 > 26
$$

Kestrel becomes insolvent. The discount at which the loss exactly equals equity is about **18%**. At a smaller discount it survives this step, barely.

Now take a middle case where 75% leaves, or 510:

| Condition | Shortfall | Loan sale loss at 20% | Equity left |
| --- | --- | --- | --- |
| Slice accepted | 0 | 0 | 26 |
| Slice refused | 95.6 | 23.9 | 2.1 |
| Slice refused and Orchard pays none of the 20 | 95.6 | 23.9 | −17.9 |

One unknown can look survivable alone and be fatal in combination.

**Step 5. Contagion.** *Why: a verdict on one firm misses where its damage goes next.*

```mermaid
flowchart LR
    F["Finch Fund"] -- "Funding: can refuse to renew 180" --> K["Kestrel Bank"]
    K -- "Credit loss: may not repay 180" --> F
    O["Orchard Insurance"] -- "Counterparty: may not pay 20" --> K
    K -- "Common asset: slice sale lowers price" --> O
    K -- "Similarity: fear spreads" --> B["Look-alike banks"]
```

Orchard loses $300 \times 4 \times 0.02 = 24$ on the slice and owes 20 on the swap. **Assuming** nothing offsets these, its equity falls from 60 to 16. Every further basis point of spread widening costs it 0.12, so about 133 more would erase the rest.

This is **wrong-way risk**: the rate rise makes Orchard owe Kestrel more just as Orchard is getting weaker.

**Step 6. Write the verdicts.**

| Verdict | Key assumptions | Confidence | What would change it |
| --- | --- | --- | --- |
| **Exposure:** loses about 44, or 64 if the swap is unpaid | No credit losses reach the slice | Medium | Pool losses data, or the slice's attachment point (pool loss at which it starts losing) |
| **Fragility:** severe | Uninsured deposits and Finch can leave quickly | High | A large capital injection or locked-in long-term funding |
| **Failure in this panic:** possible, not settled | Haircuts and discount as above | Low | Actual withdrawals, lender's terms, loan bids, Orchard's collateral |
| **Contagion:** Finch, Orchard and look-alikes are at risk | Orchard has no offset; Finch's loan is unsecured | Medium | Orchard's full balance sheet, or collateral held by Finch |

Notice that "fragile" and "will fail" are different claims with different confidence.

#### Faded practice: Dunlin Bank

Dunlin has cash 40, government bonds 200 (modified duration 5) and loans 260. It has uninsured deposits 200, insured deposits 265 and equity 35. Rates rose 150 basis points. A swap gains 0.04 per basis point. A lender will take the bonds at a 5% haircut. The share of depositors leaving is unknown.

**Done for you.** Bond DV01 is 0.10, so the bonds lose 15. The swap gains 6. Net loss is 9 and economic equity is 26.

> [!question] Your turn  
> (a) Can Dunlin pay if every uninsured depositor leaves?  
> (b) What share of *insured* deposits would also have to leave to exhaust ready cash?  
> (c) Give a liquidity verdict with assumption, confidence and flip evidence.

> [!check]- Answer & Why  
> (a) Bonds are now worth 185. Ready cash is $40 + 185 \times 0.95 = 215.75$, which exceeds 200. **Yes.**
>
> (b) The spare amount is 15.75, and $15.75 / 265 \approx 6\%$.
>
> (c) **Claim:** Dunlin can meet a full uninsured run without selling loans. **Assumption:** the lender delivers cash in time and insured depositors stay. **Confidence:** high for the uninsured run, given the lender's commitment, because no uninsured outflow share can exceed 100%. It is medium for the wider panic. **Flip evidence:** insured withdrawals above about 6%, a larger haircut, or a delay in the lender's cash.
>
> **Why it matters:** the unknown you started with did not block a verdict. Running out of ready cash would also not prove insolvency; you would next test the loan sale loss. The brief lists no links to other firms, which is a gap to report, not proof that there are none.

#### Misconception repair

**"It holds AAA paper and is hedged, so leave it off the map."**  
Kestrel has both. A rating is an opinion about credit risk. It does not promise a stable price, a buyer in a panic or a low chance of a cliff loss. The hedge covered only 20 of the 48 rate loss, did nothing for the spread loss, and added dependence on Orchard. **Hedges change which risks remain. Map what remains.**

**"No verdict is possible until every number is known."**  
Kestrel is fragile even under the kinder assumptions. Dunlin can meet any size of uninsured run, given its lender. Where an unknown does decide the result, report the flip point. "Fails if the discount exceeds 18% under a full run" is a useful finding.

**"It is only a liquidity problem."**  
Kestrel starts with positive equity. The act of raising cash can destroy it. Ask whether it is solvent **after** the sales needed to stay liquid.

### Exit Check (Production & Transfer)

Answer on paper before opening.

> [!question] Unseen brief: Alder Estates  
> Alder is a property firm with **15 in cash**. It owes Brook Bank a floating-rate loan of **300**, due in six months. It has a four-year swap, paying fixed and receiving floating, that loses **0.12 per basis point fall** in rates. Losses must be paid in cash daily.
>
> Rates fall **150 basis points**. At the same time, the spread lenders demand from Alder widens from **200 to 700 basis points**.
>
> Brook has **equity of 25** and funds itself partly with overnight borrowing. The brief does not say whether Alder has a spare credit line, what its property would sell for, or who else Brook lends to.
>
> 1. Explain causally how a hedge can put Alder in danger.
> 2. Give exposure, fragility and contagion verdicts, each with an assumption, a confidence level and flip evidence.
> 3. Which missing fact would you ask for first, and why?

> [!check]- Answer & Why  
> **1. Cause.** Falling rates lower Alder's future floating interest, but that benefit arrives over time. The swap loss must be paid in cash now. The swap also lasts four years while the loan lasts six months, so the hedge depends on Alder getting new floating-rate debt. This is both a gain–loss timing mismatch and a tenor mismatch.
>
> **2. Verdicts.**
>
| Verdict | Assumption | Confidence | What would change it |
| --- | --- | --- | --- |
| **Exposure:** margin call of about $150 \times 0.12 = 18$. New borrowing at the wider spread costs about $300 \times 0.05 = 15$ more per year, holding the base rate fixed | Straight-line estimate; new loan is priced at the new spread | High on direction, medium on size | Exact swap terms or a negotiated loan price |
| **Fragility:** short at least 3 in cash today and faces refinancing in six months | No spare credit line or other cash coming in | Medium | A committed credit line of at least 3, which fixes today's call but not the refinancing |
| **Contagion:** Alder can damage Brook, whose overnight lenders may then leave, cutting credit to Brook's other borrowers | Loan is not fully covered by collateral | Medium | Property value and collateral terms |
>
> **The flip point for Brook:** $25 / 300 \approx 8.3\%$. If Brook loses more than that share of the loan after selling collateral, the loss exceeds its equity. The loan is 12 times Brook's equity, so "Brook lends to a hedged borrower" offers no comfort.
>
> The swap counterparty is also linked. If Alder misses a margin call, the counterparty may be left with an unpaid amount or an open position to replace.
>
> **3. Ask first** about the spare credit line and any other cash due, because that decides whether Alder misses today's call. Ask next for the property value, because that decides whether Alder's trouble sinks Brook. Another answer can be right if you justify it by urgency and by which verdict it would flip.

### Retention Anchors

**Core primitives**

- **Exposure:** what changes in value or demands cash when the shock hits.
- **Fragility:** thin equity, plus cash that can be demanded faster than it can be raised.
- **Contagion:** a named channel from one firm to another, such as credit, funding, counterparty, common asset or similarity.
- **Verdict:** claim, assumptions, confidence and flip evidence.

**Causal edges**

- Shock → loss → thinner equity → run or margin call → forced sale → further loss.
- Forced sale → lower market price → losses at other holders.
- Hedge gain → a claim on someone who must be able to pay.
- Hedge loss → a cash demand that may arrive before the benefit it offsets.

**Boundary conditions**

- AAA does not mean low tail risk (risk of rare, severe loss).
- A hedge is only as good as its size, match, duration, counterparty and cash terms.
- Positive equity today does not establish survival after a fire sale.
- Missing data lowers confidence only when it can change the verdict.
- A link absent from the brief is unknown, not proven absent.

The last habit of this course is one sentence to complete for any new wreck: **"I conclude ___, assuming ___, with ___ confidence, and I would change my mind if ___."**
