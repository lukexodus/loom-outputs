## Lenders and Owners: Two Kinds of Claim

### Advance Organizer

**Where this fits.** This chapter builds the money arithmetic you need before judging any business or project. You can already work with percentages and growth. This unit asks a different question: **when money comes in, who gets it?**

**The problem it solves.** Picture a toll bridge that collects plenty of cash in most years. Then traffic disappoints. The company still looks busy, but its owners receive nothing and its bank is paid late. To see that coming, you must split the cash between the people waiting for it.

**Refresher.** When you borrow money, you agree to pay it back, usually with something extra.

**Words you need first**

| Word | Plain meaning |
| --- | --- |
| **Claim** | A right to receive money from a business or project |
| **Lender** | Someone who hands over money in return for a promise of set payments |
| **Owner** | Someone who puts in money in return for a share of whatever is left |
| **Interest** | The extra charged for borrowing, usually a percentage of the amount borrowed |
| **Concession** | A government's permission for a private company to build and run something, such as a bridge, for a set number of years |

---

### Entry Prediction

> [!question] Commit to an answer before reading on  
> A company holds a concession to run a toll bridge. A bank lent it money, and the company promised to pay the bank **120** this year. The owners also put money in and *hoped* to receive **80**. That plan needed 200 of cash.
>
> Traffic is weak. Only **150** is available. Who gets what?
>
> - **A.** Both take the same percentage cut: bank 90, owners 60.
> - **B.** Bank gets 120 and owners get 80, because both were expecting it.
> - **C.** Bank gets 120 and owners get 30.

> [!check]- Answer & Why  
> **C.** The bank was **promised** 120, and 150 is enough to pay it in full. The owners get what remains: $150 - 120 = 30$.
>
> **A** treats the two as equal partners in the cash, but they signed up for different things. **B** hands out 200 when only 150 exists, and it treats the owners' hope as a promise.

---

### Intuition to Formalism (Concreteness Fading)

#### Step A: The concrete scene

Harbor Bridge is an invented concession company. All figures are in millions of dollars.

- A bank lends it **1,000**.
- Its owners put in **400**.
- For the first year, the loan contract requires interest of **8%** of the amount borrowed, plus a repayment of **40** of the loan itself.

#### Worked Example: a weak year with 150 of cash

Treat the 150 as the cash left to share between bank and owners after all other bills are paid.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Find the promise | $1000 \times 0.08 + 40 = 120$ | The contract fixes this before anyone knows how the year will go |
| 2. Pay the lender | smaller of 150 and 120 = **120** | The lender cannot receive more than it was promised, or more cash than exists |
| 3. Give the owners the rest | $150 - 120 =$ **30** | No contract names an amount for the owners |
| 4. Check the split | $120 + 30 = 150$ | Every unit of cash goes to someone, and none is counted twice |
| 5. Find the unpaid promise | $120 - 120 = 0$ | The lender has nothing missing |

**Who absorbed the weak year?** Compared with the planned 200, cash is down 50. The bank's payment changed by 0. The owners' payment fell by 50, from 80 to 30.

Notice the sizes. Cash fell by $50/200 = 25\%$, but the owners' payment fell by $50/80 = 62.5\%$. The whole drop landed on the smaller slice.

#### Step B: The same year, four possible ways

These are four alternative versions of year one, not four years in a row.

| Cash available | Lender receives | Owners receive | Promise left unpaid |
| --- | --- | --- | --- |
| 260 (good) | 120 | 140 | 0 |
| 200 (planned) | 120 | 80 | 0 |
| 150 (weak) | 120 | 30 | 0 |
| 90 (bad) | 90 | 0 | 30 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 370" width="100%" role="img" aria-label="Stacked bars showing how cash of 260, 200, 150 and 90 is split between lender and owners, with a promise line at 120">  
<title>Who gets the cash (svg_diagram)</title>  
<text x="320" y="18" text-anchor="middle" font-size="15" font-weight="bold" fill="currentColor">Who gets the cash (svg_diagram)</text>  
<rect x="110" y="180" width="80" height="120" fill="`#2563eb`" />  
<rect x="110" y="40" width="80" height="140" fill="`#b45309`" />  
<rect x="240" y="180" width="80" height="120" fill="`#2563eb`" />  
<rect x="240" y="100" width="80" height="80" fill="`#b45309`" />  
<rect x="370" y="180" width="80" height="120" fill="`#2563eb`" />  
<rect x="370" y="150" width="80" height="30" fill="`#b45309`" />  
<rect x="500" y="210" width="80" height="90" fill="`#2563eb`" />  
<rect x="500" y="180" width="80" height="30" fill="none" stroke="`#dc2626`" stroke-width="2" stroke-dasharray="5 3" />  
<line x1="90" y1="180" x2="610" y2="180" stroke="currentColor" stroke-width="1.5" stroke-dasharray="8 4" />  
<line x1="90" y1="300" x2="610" y2="300" stroke="currentColor" stroke-width="1.5" />  
<text x="8" y="177" font-size="13" fill="currentColor">promise</text>  
<text x="8" y="194" font-size="13" fill="currentColor">= 120</text>  
<g font-size="13" fill="`#ffffff`" text-anchor="middle">  
<text x="150" y="245">lender 120</text>  
<text x="150" y="115">owner 140</text>  
<text x="280" y="245">lender 120</text>  
<text x="280" y="145">owner 80</text>  
<text x="410" y="245">lender 120</text>  
<text x="410" y="170">owner 30</text>  
<text x="540" y="260">lender 90</text>  
</g>  
<text x="540" y="200" font-size="13" text-anchor="middle" fill="currentColor">unpaid 30</text>  
<g font-size="13" fill="currentColor" text-anchor="middle">  
<text x="150" y="320">cash 260</text>  
<text x="280" y="320">cash 200</text>  
<text x="410" y="320">cash 150</text>  
<text x="540" y="320">cash 90</text>  
</g>  
<rect x="190" y="342" width="14" height="14" fill="`#2563eb`" />  
<text x="210" y="354" font-size="13" fill="currentColor">Lender</text>  
<rect x="290" y="342" width="14" height="14" fill="`#b45309`" />  
<text x="310" y="354" font-size="13" fill="currentColor">Owners</text>  
<rect x="390" y="342" width="14" height="14" fill="none" stroke="`#dc2626`" stroke-width="2" stroke-dasharray="4 2" />  
<text x="410" y="354" font-size="13" fill="currentColor">Unpaid promise</text>  
</svg>

Read the bars from the bottom up. The lender's block fills first and **stops at the promise line**. The owners' block is whatever rises above it.

#### Step C: The abstract rule

**Debt is a fixed promised claim.** *Debt* is money owed under a promise. The lender's amount is set in advance. A great year does not raise it, and a bad year does not shrink what was promised, although it may shrink what actually gets paid.

**Equity is the residual claim.** *Equity* is the owners' stake. *Residual* means "what is left over". It has no set amount.

**Order of payment (seniority).** *Seniority* is the ranking that says who is paid first. Here the lender ranks ahead of the owners.

Let $C$ be the cash available and $P$ the promised payment:

$$
\text{Lender} = \min(C,\ P)
$$

$$
\text{Owners} = \max(C - P,\ 0)
$$

$$
\text{Unpaid promise} = \max(P - C,\ 0)
$$

In a spreadsheet, keep the inputs apart from the calculations:

| Cell | Label (column A) | Column B |
| --- | --- | --- |
| Row 1 | Cash this year | `150` |
| Row 2 | Amount borrowed | `1000` |
| Row 3 | Interest rate | `8%` |
| Row 4 | Repayment this year | `40` |
| Row 6 | Promised to lender | `=B2*B3+B4` |
| Row 7 | Lender receives | `=MIN(B1,B6)` |
| Row 8 | Owners receive | `=MAX(B1-B6,0)` |
| Row 9 | Unpaid promise | `=MAX(B6-B1,0)` |
| Row 10 | Check (should equal cash) | `=SUM(B7:B8)` |

#### Faded Example 1: a rooftop solar company

It borrowed **500** at **10%** interest and must also repay **25** this year. The owners planned on cash of **115**. Only **60** arrives.

*Step 1 (done for you):* promise $= 500 \times 0.10 + 25 = 75$. In the planned year, the owners would receive $115 - 75 = 40$.

> [!question] Complete steps 2 to 5  
> Find the lender's receipt, the owners' receipt and the unpaid promise. Then split the drop of 55 (from 115 to 60) between the two.

> [!check]- Answer & Why
>
> - **Lender:** the smaller of 60 and 75 is **60**. It is first in line, so it takes all the cash there is.
> - **Owners:** the larger of $60 - 75$ and 0 is **0**. Nothing is left over.
> - **Unpaid:** $75 - 60 =$ **15**.
> - **The drop of 55:** the owners absorb **40**, which is everything they had planned to get. The lender absorbs the remaining **15**.
>
> The owners take the loss first, but they can only lose this year's leftover down to zero. Anything beyond that reaches the lender.

#### Faded Example 2: less support

> [!question] Same company, cash of 90  
> Split the cash, and say who absorbs the shortfall against the planned 115.

> [!check]- Answer & Why  
> Lender **75**, owners **15**, unpaid **0**. Cash is down 25, and the owners absorb all of it ($40 - 15 = 25$). The lender is untouched because 90 still covers its promise of 75.

---

### First-Principles Mechanism & Misconceptions

#### Why the two claims behave differently

The difference comes from **what each side agreed to**.

- The lender accepted a **ceiling**: it gets no extra when the bridge does brilliantly. In return, it gets a stated amount and a place at the front of the line.
- The owners accepted the **back of the line**: they may get nothing. In return, everything above the promise is theirs, with no ceiling.

So one side's protection is the other side's exposure. The lender's payment can stay steady because the owners' payment takes the swings.

#### Where the rule has limits

- **"Absorbs first" does not mean "lender is safe".** Once the owners' share is zero, every further unit of shortfall hits the lender.
- **An unpaid promise does not simply vanish.** Missing a promised payment is called a **default**. The amount is normally still owed, and the contract may let the lender take action, even take control of the business.
- **Owners usually do not get a negative share.** They are generally not required to cover a company's debts from their own pockets. A separate personal promise to pay (a **guarantee**) would change this.
- **"Owners receive" means it belongs to their side.** The company may keep the leftover inside the business instead of paying it out.
- **Real queues can be longer.** Legal rules may place other parties ahead of a lender. This unit looks only at cash left for lenders and owners.
- **Some ownership is a hybrid.** For example, *preferred shares* carry a stated payout but still rank behind lenders. The rule here describes ordinary ownership.

#### Misconception: "Owners are owed a set payment, just as lenders are"

> [!question] Predict  
> Harbor Bridge's owners put in 400 and were shown a plan in which they receive 80 a year. Cash is 150 and they receive 30. Has the company broken a promise to them by 50?

> [!check]- Answer & Why  
> **No.** The 80 was a **forecast**, meaning an expectation about what might be left. No contract states that the owners must receive it.
>
> **Refute:** if owners were owed 80, the company would owe $120 + 80 = 200$ every year and would be in default whenever cash fell below 200. That would make the owners a second set of lenders.
>
> **Repair:** use this test. *"If this person gets less, can they point to a promised amount that was broken?"* For the lender, yes. For an ordinary owner, no.

Putting money in first, or putting in a lot, does not create a promise. The **terms of the agreement** do.

---

### Contrasting Cases

#### Case 1: Two lenders and one owner group

Seniority can have several layers. Suppose a **senior** lender (paid first) is promised 120, a **junior** lender (paid next) is promised 30, and the owners come last.

```mermaid
flowchart TD
    C["Cash available this year"] --> S["1. Senior lender takes cash up to its promise"]
    S -->|"nothing left"| Z["Junior lender and owners get 0"]
    S -->|"cash left over"| J["2. Junior lender takes cash up to its promise"]
    J -->|"nothing left"| Y["Owners get 0"]
    J -->|"cash left over"| O["3. Owners get all the rest"]
```

| Cash | Senior (promised 120) | Junior (promised 30) | Owners |
| --- | --- | --- | --- |
| 200 | 120 | 30 | 50 |
| 135 | 120 | 15 | 0 |
| 100 | 100 | 0 | 0 |

Losses travel **up the queue from the back**: owners first, then the junior lender, then the senior lender.

#### Case 2: A family food stall

|  | Aunt's loan | Friend's stake |
| --- | --- | --- |
| Agreement | "Pay me 6,000 each month until repaid" | "I get 30% of whatever is left" |
| Kind of claim | Debt | Equity |
| Slow month with 6,000 left to share | Aunt gets 6,000 | Friend gets 30% of 0, which is 0 |
| Busy month with 26,000 left to share | Aunt gets 6,000 | Friend gets 30% of 20,000, which is 6,000 |

The two receive the same 6,000 in the busy month. **One good month cannot tell you which claim is which.** You find out from the terms, or from a bad month.

The friend owns 30% and the family owns the other 70%. Those two share the same place in line, behind the aunt.

#### Non-example: a confident sales pitch

A brochure says, "Investors in our company can expect 12% a year." The fine print says payments depend on what remains after lenders are paid.

This is **not** a promised claim, however confident it sounds. It is equity with a forecast attached.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a weak year reduces the owners' share before it touches the lender's.

> [!check]- Answer & Why  
> The lender has a stated promised amount and ranks first. The owners receive only what is left after that amount. A fall in cash therefore shrinks the leftover first. The lender is affected only after the leftover reaches zero.
>
> A complete answer mentions both the **fixed promise** and the **order of payment**.

> [!question] 2. Split and diagnose  
> A water-treatment concession owes its lender **45** a year. The owners planned on cash of **70**. Split the cash and name who absorbs any shortfall against the plan when cash is (a) 70, (b) 45, (c) 32.

> [!check]- Answer & Why
>
| Cash | Lender | Owners | Unpaid | Who absorbs the fall from 70 |
| --- | --- | --- | --- | --- |
| 70 | 45 | 25 | 0 | No fall |
| 45 | 45 | 0 | 0 | Owners: all 25 |
| 32 | 32 | 0 | 13 | Owners: 25, lender: 13 |
>
> Case (b) is the tipping point. The owners have lost their whole share, yet the lender is still paid in full.

> [!question] 3. Discrimination  
> Label each as debt or equity.
>
> - (i) "Pay me 9 a year for five years, then return my 100."
> - (ii) "We aim to pay our backers 12% a year, depending on results."
> - (iii) "Give me 25% of whatever remains after the bank."

> [!check]- Answer & Why
>
> - (i) **Debt.** The amounts and dates are stated.
> - (ii) **Equity**, on these words. "Aim" and "depending on results" mean there is no promised amount.
> - (iii) **Equity.** It is a share of a leftover, so its size is unknown until the bank has been paid.

> [!question] 4. Novel transfer  
> A company owes a senior lender **90** and a junior lender **40** each year. Cash is **200** in year one and **100** in year two. Year one's leftover is paid out to the owners. A manager says, "We had 300 of cash against 260 of promises, so everyone was paid." Is the manager right?

> [!check]- Answer & Why  
> **No.**
>
| Year | Cash | Senior | Junior | Owners | Unpaid to junior |
| --- | --- | --- | --- | --- | --- |
| 1 | 200 | 90 | 40 | 70 | 0 |
| 2 | 100 | 90 | 10 | 0 | 30 |
>
> Promises fall due **year by year**. The spare 70 from year one has already gone to the owners, so it is not there to cover year two. The junior lender is short by 30, while the owners keep their year-one payment in this example. Loan contracts may restrict such payouts, so always read the terms.

> [!question] 5. Prior-skill link: percentages in reverse  
> A company owes its lender **45**. This year's cash is **54**, after a **40% fall** from last year. What did the owners receive in each year, and by what percentage did their share fall?

> [!check]- Answer & Why  
> Reverse the change by dividing by the multiplier: $54 / 0.60 = 90$.
>
> Owners received $90 - 45 = 45$ last year and $54 - 45 = 9$ this year. Their share fell by $36 / 45 = 80\%$.
>
> A 40% fall in cash became an 80% fall for the owners because the lender's 45 did not move.

---

### Retention Anchors

**Primitives**

- **Debt:** a fixed, promised claim.
- **Equity:** the residual claim, meaning whatever is left.
- **Seniority:** the order in which claims are paid.

**Causal edges**

- Promise plus priority → the lender's payment stays steady while cash covers it.
- Lender's payment stays steady → the owners take the swings.
- Cash rises above the promise → the extra goes to the owners.
- Cash falls below the promise → owners get 0 and the lender is short.

**Refuted misconception**

- "Owners are owed a set payment." A forecast is not a promise.

**Three-move method**

1. Find what was promised, and to whom, in what order.
2. Pay down the queue until the cash runs out.
3. Give the owners any remainder, then name who is short.

**Next Steps:** ch00.it05, *Reading the Operating Lines of a Business*, looks further into the business that produces the cash you have just learned to split.
