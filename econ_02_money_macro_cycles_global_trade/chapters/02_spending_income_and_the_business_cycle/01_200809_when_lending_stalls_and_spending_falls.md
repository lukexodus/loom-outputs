## 2008–09: When Lending Stalls and Spending Falls

### Advance Organizer

**Where you are.** Chapter 1 explained how banks create money by lending. This unit follows what happens to spending and jobs when that lending pulls back.

**One-line refresher.** Banks cannot lend without limit: they need enough capital (their own net worth), creditworthy people who want to borrow, and loans that pay more than the funding costs, which the policy interest rate influences.

**The puzzle.** How can unpaid home loans cost a job at a business that never made or took one?

**By the end** you can narrate that chain unaided and calculate an unemployment rate. The three new terms are **credit crunch**, **recession** and **unemployment rate**.

> [!question] Entry Prediction  
> A bank has made $100 of loans and has $8 of capital. It must keep capital equal to at least 8% of its loans. Borrowers fail to repay $4. No depositor withdraws anything.
>
> How much must lending shrink if the bank cannot get new capital? **(a)** Not at all, **(b)** about $4, or **(c)** far more than $4. Commit to one and say why.

> [!check]- Answer & Why  
> **(c).** The $4 loss halves the bank's capital, and $4 of capital supports only $50 of loans at 8%. The deposits being there does not help, because the binding limit is capital. The full calculation appears in the practice section.

---

### Concrete-to-Abstract Model

#### Start with one house

US home prices more than doubled between 1998 and 2006. They then fell about 30% on average from mid-2006 to mid-2009. [federalreservehistory](https://www.federalreservehistory.org/essays/great-recession-and-its-aftermath?mod=article_inline)[federalreservehistory](https://www.federalreservehistory.org/-/media/Project/FedHistory/FedHistory/Documents/essaysPDFs/The-Great-Recession-_-Federal-Reserve-History.pdf)

A **mortgage** is a loan to buy a house, with the house as **collateral** (something the lender can take if you stop paying). Consider an illustrative family:

|  | At purchase | After a 30% price fall |
| --- | --- | --- |
| House value | $300,000 | $210,000 |
| Mortgage owed | $285,000 | $285,000 |
| Family's net worth in the house | +$15,000 | −$75,000 |

While prices rose, a family struggling to pay could sell, or replace the old loan with a new one, and clear the debt. After the fall, neither exit works well. If the family defaults, the house no longer covers the loan.

Multiply this across many households. Lenders lose on the mortgages, and so do holders of **mortgage-backed securities** (assets whose payments come from bundles of home loans).

#### Short of cash or short of value?

Recall Silicon Valley Bank. Its bonds lost value as interest rates rose, and depositors then ran. The 2008 crisis also combined the two problems, with a different source of loss:

- **Short of value:** mortgage-linked assets were worth less because borrowers were not paying.
- **Short of cash:** firms relying on short-term borrowing found lenders unwilling to renew it, partly because no one could tell who held the worst losses.

In September 2008 Lehman Brothers, a large Wall Street firm, filed for bankruptcy, and strain turned into panic. [exploros](https://www.exploros.com/summary/case-study:-the-great-recession-4)

#### Losses become a credit crunch

A **credit crunch** is a sharp pull-back in lending: borrowers who would have been approved before are now refused, offered less, or charged much more over the lender's own funding cost.

In October 2008, about 85% of surveyed US banks reported tightening their standards for business loans. "Standards" are the tests a borrower must pass. [federalreserve](https://www.federalreserve.gov/boarddocs/SnloanSurvey/200811/fullreport.pdf)

By December, the US central bank had cut its policy rate target to between 0 and 0.25%. A very low policy rate did not rebuild lost capital or make doubtful borrowers safe. [exploros](https://www.exploros.com/summary/case-study:-the-great-recession-4)

#### Tighter credit reaches jobs

Picture a kitchen-cabinet maker (illustrative). It borrows to buy wood and pay wages, then repays when customers pay.

1. Its bank will not renew the loan on the old terms, so the firm has less cash to operate.
2. Its customers order less. Some cannot borrow to remodel, and others feel poorer because their home's value fell.
3. Selling less and short of cash, the firm stops hiring and lays workers off.
4. Some of those workers miss their own loan payments, which adds to lenders' losses.

Notice that spending fell through **two routes**: less available credit, and households and firms choosing to borrow and spend less. In a survey reported in January 2009, about 60% of US banks, on net, saw weaker demand for business loans. ("On net" means the share reporting weaker demand minus the share reporting stronger.) [federalreserve](https://www.federalreserve.gov/boarddocs/snloansurvey/200902/default.htm)

```mermaid
flowchart TD
    A["House prices fall"] --> B["Borrowers default and houses cover less"]
    B --> C["Lenders lose capital"]
    C --> D["Credit crunch"]
    R["Short-term funding dries up"] --> D
    A --> H["Household net worth falls"]
    D --> E["Households and firms spend less"]
    H --> E
    E --> F["Firms sell and produce less"]
    F --> G["Less hiring and more layoffs"]
    G -->|"more missed payments"| B
```

**The invariant:** a loss on *past* loans can restrict *new* loans, and spending that depended on those loans then falls. The arrow back to defaults is why the damage can feed itself.

#### Naming the damage

A **recession** is a significant fall in economic activity (spending, production, jobs) that spreads across much of the economy and lasts more than a few months. This US recession ran from December 2007 to June 2009. It began before Lehman failed, so Lehman intensified a downturn already under way. [federalreservehistory](https://www.federalreservehistory.org/-/media/Project/FedHistory/FedHistory/Documents/essaysPDFs/The-Great-Recession-_-Federal-Reserve-History.pdf)

To measure the job damage, sort adults into three groups:

- **Employed:** has a job.
- **Unemployed:** has no job, is available to work, and has recently looked for one.
- **Outside the labor force:** neither of these, such as many retirees and full-time students.

The **labor force** is the employed plus the unemployed. The **unemployment rate** is:

$$
\text{Unemployment rate}=\frac{\text{Unemployed}}{\text{Employed}+\text{Unemployed}}\times 100\%
$$

---

### Worked → Faded Practice + Misconception Repair

#### Worked example 1: how a small loss shrinks lending

This toy bank uses one flat 8% requirement. Real capital rules also weigh assets by how risky they are.

|  | Before | Right after the $4 loss |
| --- | --- | --- |
| Loans (asset) | $100 | $96 |
| Deposits and other borrowing (liability) | $92 | $92 |
| Capital (net worth) | $8 | $4 |
| Capital as a share of loans | 8% | about 4.2% |

**Step 1: put the loss on capital.** The bank still owes depositors and lenders $92, so the owners' stake absorbs the loss.

**Step 2: test the requirement.** $4/96 \approx 4.2\%$, which is below 8%.

**Step 3: find the largest permitted loan book, $L$.** Solve $0.08L = 4$, so $L = 50$.

**Step 4: find the gap.** Lending must fall from $96 to $50, a cut of $46.

**Why this matters:** the bank gets there by refusing new loans and not renewing old ones. Loans repaid and not replaced also destroy deposit money. This repairs a common picture: banks do not simply pass a pile of deposits on to borrowers. Here the $92 of funding has not moved, yet the bank cannot keep its lending up.

Real banks can also retain profits or raise new capital, and in 2008–09 many received government capital. These soften the cut.

> [!question] Faded step 1  
> A bank has $200 of loans, $20 of capital and a 10% requirement. It loses $5. You are given that loans are now $195 and capital is $15. With no new capital, how much must lending shrink?

> [!check]- Answer & Why  
> The largest permitted loan book solves $0.10L = 15$, so $L = 150$. Lending must shrink by $195 - 150 = 45$, or **$45**.
>
> Each $1 of capital supports $10 of loans here, so losing $5 removes $50 of capacity: $5 of loans already lost and $45 still to cut.

#### Worked example 2: the unemployment rate

These are rounded US figures as first reported. Unemployment was 7.7 million in December 2007 and 15.7 million in October 2009. [bls](https://www.bls.gov/news.release/archives/empsit_01082010.htm)[bls](https://www.bls.gov/news.release/archives/empsit_11062009.htm)

|  | December 2007 | October 2009 |
| --- | --- | --- |
| Employed | 146.2 million | 138.3 million |
| Unemployed | 7.7 million | 15.7 million |
| Labor force (add the two) | 153.9 million | 154.0 million |
| Unemployment rate (unemployed ÷ labor force) | 5.0% | 10.2% |

The denominator is the labor force, not the whole population, because the rate asks what share of people working or seeking work lack a job. Later data revisions put the peak at about 10%.

> [!question] Faded step 2  
> A town has 9,200 employed, 800 unemployed and 5,000 adults outside the labor force.
>
> 1. Find the unemployment rate.
> 2. Then 200 unemployed people give up searching. No jobs are created. Find the new rate.

> [!check]- Answer & Why
>
> 1. $800/(9{,}200+800) = 8\%$. The 5,000 outside the labor force are excluded.
> 2. $600/(9{,}200+600) \approx 6.1\%$.
>
> The rate **fell while no one found a job**, because people who stop looking leave both the top and the bottom of the fraction. Always check the employment count alongside the rate.

#### Misconception repair

**"A banking crisis stays inside the financial system."** Banks supply credit that other people use to operate and buy. When it tightens, a cabinet maker with no mortgage investments can lose both its loan and its customers. By late 2009, job losses were heavy in construction, manufacturing, and retail. The damage also crossed borders: world goods trade fell by roughly 12% in volume in 2009, as exporters far from any US mortgage lost orders. Tighter trade finance contributed, but weaker demand for goods was important too. [bls](https://www.bls.gov/news.release/archives/empsit_11062009.htm)

**"Recessions happen mainly because people become less willing to work."** The 2007–09 evidence points the other way:

- There were 1.8 unemployed people per job opening when the recession began and 5.8 when it ended. [bls](https://www.bls.gov/opub/mlr/2011/02/art4full.pdf)
- In 2009, openings and hiring hit record lows while layoffs hit record highs. [bls](https://www.bls.gov/opub/mlr/2010/05/art3full.pdf)
- Voluntary quitting fell. A wave of unwillingness to work would be expected to raise it.

Individual choices about working do matter for some unemployment. They do not explain this sudden rise, in which far more people were competing for fewer openings.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the chain  
> Without looking back, explain how falling house prices could cost the job of a truck driver who rents her home and has no debts. Give the cause at every link.

> [!check]- Answer & Why  
> House prices fall, so some borrowers default and their houses no longer cover what they owe. Lenders lose capital and may also lose their short-term funding. They tighten credit. Households and firms borrow and spend less, partly because credit is harder to get and partly because they feel poorer. Fewer goods are bought, so fewer need hauling. The trucking firm cuts drivers.
>
> Her own debts are irrelevant: her job depends on customers who are affected.

> [!question] 2. New case  
> In an invented country, office-building prices crash. Banks had lent heavily to office developers. The central bank cuts its policy rate, but banks still raise their loan standards.
>
|  | Before | After |
| --- | --- | --- |
| Employed | 4,750,000 | 4,500,000 |
| Unemployed | 250,000 | 450,000 |
>
> In addition, 50,000 people who lost jobs have stopped looking.
>
> (a) Why might lending stay tight despite the rate cut?  
> (b) Calculate both unemployment rates.  
> (c) What would help you tell a credit crunch from weak demand for loans?

> [!check]- Answer & Why  
> **(a)** Losses on developer loans have reduced bank capital, and borrowers look riskier. A lower policy rate can cheapen funding but does not by itself repair either problem.
>
> **(b)** Before: $250/5{,}000 = 5.0\%$. After: $450/4{,}950 \approx 9.1\%$. The 50,000 who stopped looking are outside the labor force. Had they kept searching, the rate would be $500/5{,}000 = 10\%$.
>
> **(c)** Higher standards, more refusals and wider markups over funding costs for similar borrowers point to reduced **supply** of credit. Fewer applications from qualified borrowers point to weak **demand**. Both can occur together, so a fall in total lending alone cannot separate them.

---

### Retention Anchors

**Core terms**

- **Credit crunch:** lenders sharply restrict credit or make it much costlier.
- **Recession:** a significant, widespread and lasting fall in economic activity.
- **Unemployment rate:** unemployed ÷ (employed + unemployed).

**Causal chain**

- House prices fall → defaults and losses → less capital and funding → tighter credit → less spending → fewer jobs → possibly more defaults.

**Boundary conditions**

- A price fall need not cause a crisis. The damage depends on how much was borrowed against the asset, who bears the losses, and how much capital and stable funding they have.
- Falling loan totals do not prove a credit crunch, because demand for loans may have fallen.
- The unemployment rate misses people who stopped looking, and it counts part-time workers who want more hours as employed.
