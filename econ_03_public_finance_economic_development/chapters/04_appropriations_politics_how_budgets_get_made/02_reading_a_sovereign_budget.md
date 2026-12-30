## Reading a Sovereign Budget

### Advance Organizer

**Goal.** Take a national ("sovereign") government's budget table and do four things:

- compute its two balances
- sort its spending by how hard it is to change
- find support hidden in the tax system
- test a politician's claim about closing the gap

**Two refreshers.**

- *Stocks and flows:* a deficit is this year's shortfall (a flow), while debt is the total still owed from borrowing (a stock).
- *Subsidies:* the person who is handed a subsidy is not necessarily the person who gains from it, because prices can shift.

**When to use this.** Use it whenever someone shows you a budget, promises to "cut waste", or announces a tax break as if it were free.

> [!question] Entry Prediction  
> In its 2026 budget year, the US government collected about $5.4 trillion and spent about $7.4 trillion.
>
> 1. Suppose it had spent nothing on two whole agencies, the Environmental Protection Agency ($17 billion) and the Department of Commerce ($15 billion). What share of the gap would that close?
> 2. A government can mail a family $20, or cut the family's tax bill by $20. Which adds more to the deficit?

> [!check]- Answer & Why
>
> 1. **About 1.6%.** The gap was about $1,992 billion, and $32 / 1992 \approx 0.016$. The two names sound large, but their lines are small next to the gap.
> 2. **Neither, if the family owes at least $20 in tax.** The government ends up $20 poorer and the family $20 richer either way. Only the label in the budget table differs.

### Conceptual Why + Worked Example

#### Start with a real sheet: two balances

These are the US totals for October 2025 to September 2026.

| Line | $ billions |
| --- | --- |
| Revenue | 5,403 |
| Total spending (also called "outlays") | 7,396 |
| of which: net interest on the public debt | 1,142 |

*Source: the Congressional Budget Office (CBO) summary for fiscal year 2026.* [cbo](https://www.cbo.gov/system/files/2026-11/61986-MBR.pdf)

The **overall balance** is revenue minus all spending. A negative number is a deficit.

$$
5{,}403 - 7{,}396 = -1{,}993
$$

CBO reports 1,992; the difference of 1 is rounding. [cbo](https://www.cbo.gov/system/files/2026-11/61986-MBR.pdf)

**Interest** is what the government pays lenders for money borrowed in the past. The **primary balance** leaves it out:

$$
\text{Primary balance} = \text{Revenue} - (\text{Total spending} - \text{Interest})
$$

$$
5{,}403 - (7{,}396 - 1{,}142) = -851
$$

**Why remove interest?** It separates two questions. The primary balance asks whether this year's revenue covers this year's programmes. The overall balance adds the bill left over from earlier years. Here, even with no interest bill at all, the government would still have been about $851 billion short.

Interest also took $1{,}142 / 5{,}403 \approx 21\%$ of revenue: about 21 cents of each dollar collected.

#### Sort spending by what it takes to change it

- **Interest** follows from debt already issued and the rates on it. A vote cannot simply remove it without failing to pay lenders what was promised.
- **Mandatory spending** flows under a standing law. Whoever qualifies gets paid, such as a retiree due a pension. To spend less, lawmakers must change that law.
- **Discretionary spending** is set by a vote on each year's spending bill, such as money for defence or agency staff. Without new approval, it does not continue.

"Mandatory" does not mean *more important*, and "discretionary" does not mean *optional*. The words describe the **legal route to a change**.

```mermaid
flowchart TD
    CODE["Tax owed under normal rules"] --> BREAK["Tax breaks: never collected, no spending line"]
    CODE --> REV["Revenue line"]
    REV --> PB["Primary balance"]
    MAND["Mandatory: change the standing law"] -->|subtract| PB
    DISC["Discretionary: set in the yearly vote"] -->|subtract| PB
    PB --> OB["Overall balance"]
    INT["Interest: fixed by past borrowing and rates"] -->|subtract| OB
```

For scale, CBO's February 2026 forecast for that year put mandatory spending at $4.5 trillion and net interest at $1.0 trillion, with discretionary spending at $1.9 trillion. So the *entire* discretionary budget, defence included, was about the size of the actual deficit. [budget.house.gov](https://budget.house.gov/press-release/chairman-arrington-on-cbo-baselinewe-must-reverse-the-curse)[budget.house.gov](https://budget.house.gov/imo/media/doc/cbo_baseline_february_2026.pdf)

This is why "just trim the waste" fails for a gap this large. Finding waste is worthwhile, but its size has to be compared with the size of the gap.

#### Tax breaks: spending that leaves no spending line

A **tax expenditure** is revenue a government gives up through a special rule that favours some activity or group. Common forms are:

- an **exemption** or **exclusion** (some income or purchase is not taxed)
- a **deduction** (an amount is subtracted before tax is calculated)
- a **credit** (an amount is subtracted from the tax bill itself)
- a **lower special rate**

Suppose a family owes $100 and the government wants to give it $20 for installing solar panels.

|  | Cheque route | Tax-credit route |
| --- | --- | --- |
| Tax collected | 100 | 80 |
| Cheque paid | 20 | 0 |
| Government's net gain | **80** | **80** |
| Family's net payment | **80** | **80** |

The claim "a tax break is not spending, because no money leaves the treasury" looks only at the second row. The money that never arrives has the same effect on the balance as money sent out.

The family named on the tax form may also not keep the gain. If installers respond to the credit by raising prices, they capture part of it, just as with a cash subsidy.

These breaks can be huge. The US Congress's Joint Committee on Taxation projected them at $2.3 trillion for fiscal 2026, more than all discretionary programmes. One of them, leaving employer-paid health insurance out of taxable income, was put at $240 billion, about 14 times the Environmental Protection Agency line. [crfb](https://www.crfb.org/blogs/jct-projects-tax-expenditures-will-be-23t-2026)

#### Complete worked example: Veridia

Veridia is an invented country. All figures are in billions of crowns, and revenue is **400**.

| Spending line | Amount | How it is set |
| --- | --- | --- |
| Interest | 60 | Past borrowing |
| Old-age pensions | 150 | Standing law |
| Public health insurance | 90 | Standing law |
| Defence | 70 | Yearly vote |
| Schools and roads | 80 | Yearly vote |
| Travel and consultants | 10 | Yearly vote |

A footnote adds that airlines are exempt from fuel tax, at an estimated cost of 25.

**Step 1: total the spending.** $60+150+90+70+80+10 = 460$. *Why:* headlines often quote a partial total, so build your own.

**Step 2: overall balance.** $400 - 460 = -60$. *Why:* this is the shortfall that must be covered this year, usually by borrowing.

**Step 3: primary balance.** $400 - (460 - 60) = 0$. *Why:* programmes are fully covered by revenue. The whole deficit equals the interest bill.

**Step 4: rank by difficulty of change.**

| Rank | Group | Amount | Share of spending |
| --- | --- | --- | --- |
| Hardest | Interest | 60 | 13% |
| Middle | Mandatory | 240 | 52% |
| Easier | Discretionary | 160 | 35% |

*Why:* a plan that relies on the lower rows needs only the yearly vote. "Easier" is legal, not political: cutting teachers' pay may be fiercely resisted.

**Step 5: look for tax breaks.** The airline exemption is support worth 25. Rewritten as spending, revenue becomes 425 and spending 485. The deficit is still 60. *Why:* this check shows that relabelling changes the size of the two totals, not the balance.

**Verdict.** Cutting all travel and consultants closes $10/60 \approx 17\%$ of the gap. Ending the airline exemption could close up to about 42% ($25/60$), if airlines did not change how much fuel they buy. They probably would, so treat 25 as a rough guide.

### Faded Example

**Oster**, another invented country, collects revenue of **500**.

| Spending line | Amount | How it is set |
| --- | --- | --- |
| Interest | 90 | Past borrowing |
| Pensions | 180 | Standing law |
| Child benefit | 60 | Standing law |
| Defence | 100 | Yearly vote |
| Courts and police | 80 | Yearly vote |
| Conferences | 5 | Yearly vote |

Phone makers also get a special low tax rate, estimated to cost 30.

> [!question] Fill the gaps
>
> 1. Total spending = ____
> 2. Overall balance = ____
> 3. Primary balance = 500 − (____ − ____) = ____
> 4. Mandatory total = ____, discretionary total = ____
> 5. Share of the deficit closed by scrapping conferences = ____
> 6. With the phone break rewritten as spending: revenue = ____, spending = ____, balance = ____

> [!check]- Answer & Why
>
> 1. **515.**
> 2. $500 - 515 = $ **−15**, a deficit.
> 3. $500 - (515 - 90) = $ **+75**, a primary *surplus*. Oster's revenue more than covers its programmes, but not programmes plus interest.
> 4. Mandatory **240**, discretionary **185**. Interest belongs in neither group here.
> 5. $5/15 \approx$ **33%**. A small line can matter when the gap is small. The error is assuming small lines can close *any* gap.
> 6. Revenue **530**, spending **545**, balance **−15**. Adding 30 to both sides leaves the difference unchanged.

### Boundary Conditions & Failure Modes

| Where the routine can mislead | What to do |
| --- | --- |
| **Which interest figure?** "Net" interest subtracts interest the government receives, and definitions differ. CBO notes its broader net interest measure is typically smaller than the public-debt figure used above. | State which figure you used. With the smaller one, the US primary deficit would be somewhat larger than 851. |
| **What is the "normal" tax?** A low rate on food could be called a break, or part of the basic design. | Name the comparison you are using (your counterfactual baseline). |
| **Is the estimate what repeal would raise?** People change behaviour, and tax rules interact. | Do not treat a tax-break estimate, or a sum of them, as guaranteed new revenue. |
| **Is the credit refundable?** A *non-refundable* credit cannot exceed the tax owed. A family owing $5 gets only $5 from a $20 credit. | Do not assume it matches a $20 cheque. |
| **Did a line really grow?** US Education Department outlays more than doubled in 2026, driven largely by how estimated student-loan costs were recorded. | Read the notes before concluding that services expanded. |
| **Do agency names match spending types?** One department can hold both mandatory and discretionary money. | Sort by programme where possible. [cbo](https://www.cbo.gov/system/files/2026-11/61986-MBR.pdf) |

Labels also differ between countries, so ask of each line: *what has to happen for this amount to change?*

Finally, the two balances describe one year. On their own they do not tell you whether the government can keep borrowing.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: Palisade  
> Revenue is 240 (billions). Spending lines are:
>
| Line | Amount | How it is set |
| --- | --- | --- |
| Interest | 45 | Past borrowing |
| Pensions | 90 | Standing law |
| Health entitlement | 40 | Standing law |
| Defence | 35 | Yearly vote |
| Education | 50 | Yearly vote |
| Official hospitality | 4 | Yearly vote |
>
> Steel firms also receive a tax credit estimated at 18. A minister says: "Cutting hospitality will fix the deficit, and the steel credit costs nothing."
>
> (a) Find both balances. (b) Rank the three spending types by difficulty of change. (c) Judge both claims. (d) By what percentage would *all* discretionary spending have to fall to close the deficit?

> [!check]- Answer & Why  
> **(a)** Spending is 264. Overall balance: $240 - 264 = -24$. Primary balance: $240 - (264 - 45) = +21$.
>
> **(b)** Hardest to easiest: interest (45), mandatory (130), discretionary (89).
>
> **(c)** Both claims fail. Hospitality closes $4/24 \approx 17\%$. The steel credit is revenue given up, so it affects the balance like a subsidy of about 18. Its true cost depends on what steel firms would have done without it.
>
> **(d)** $24/89 \approx 27\%$. That is more than a quarter of defence, education and hospitality combined, if cut evenly.

> [!question] Transfer: a new shock and a new policy
>
> 1. In Palisade, higher interest rates add 10 to the interest bill, with everything else unchanged. What happens to each balance?
> 2. The government offers a battery maker a ten-year **tax holiday** (no profit tax) and announces "zero budget cost". What would you need to know?

> [!check]- Answer & Why
>
> 1. The overall balance moves from −24 to **−34**. The primary balance stays **+21**, because it excludes interest. A government can see its deficit grow with no change to any programme or tax.
> 2. Ask what would happen **without** the holiday.
>    - If the factory would have been built anyway, the government gives up tax it would have collected and buys no extra investment.
>    - If it would not have been built, little profit-tax revenue is lost on this factory, since there would have been none to tax.
>    - Even then, check whether it draws workers and customers away from firms that do pay tax, and whether it costs public money in other ways, such as new roads.
>
> "No cheque written" answers none of these questions.

### Retention Anchors

**Decision triggers**

- See a deficit figure → also compute the primary balance.
- Hear "cut the waste" → divide the proposed saving by the gap.
- Hear "it's only a tax break" → rewrite it as a cheque and ask who ends up with the money.
- See a spending line → ask what legal step would change it.

**Invariants**

- Overall balance = primary balance − interest.
- Rewriting a tax break as spending raises revenue and spending equally, leaving the balance unchanged.

**Error traps**

- Subtracting interest from revenue when finding the primary balance. Interest is the item you leave *out*.
- Reading "mandatory" as untouchable, or "discretionary" as unimportant.
- Assuming that repealing a break raises exactly its estimated cost.
- Assuming the group named in a break is the group that gains.
