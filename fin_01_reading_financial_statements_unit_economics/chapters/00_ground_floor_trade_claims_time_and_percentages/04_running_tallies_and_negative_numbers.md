## Running Tallies and Negative Numbers

### Advance Organizer

**Goal.** Given any three terms of a running tally, you will find the fourth. You will also read figures in parentheses, such as (400), correctly.

**Refresher.** A balance is a snapshot at one instant (a stock), activity builds up over a span of time (a flow), and you can add and subtract both as ordinary numbers.

**When this applies.** Use it when one quantity is carried from the start of a period to its end and changes along the way. Examples are subscribers, stores open, bikes owned or the amount owed on a loan.

**Why it matters.** A company report may show you where a balance started and ended. Those two numbers can hide most of what happened in between.

> [!question] Entry Prediction
>
> 1. A software company has 50,000 subscribers on 1 January and 50,200 on 31 December. A manager says, "Quiet year. Very little happened." How many people joined during the year?
> 2. A column in a report reads: 900, then (250), then 100, then (50). What is its total?

> [!check]- Answer & Why
>
> 1. **You cannot tell.** At least 200 joined. It could be 200 joiners and nobody leaving, or 18,000 joiners and 17,800 leaving. The two snapshots show only the difference.
> 2. **700.** Parentheses mark amounts to take away: $900 - 250 + 100 - 50 = 700$. If you got 1,300, you added every figure and ignored the parentheses.

### Conceptual Why: A Balance Is a Water Level

A balance changes only when something adds to it or takes from it. Picture a bathtub with the tap running and the drain open.

<!-- tapestry-visual:start id=ch00.it04.v1 -->
![Bathtub with a strong stream from the tap and a strong stream out the drain, while the opening and closing water levels are almost identical.](Attachments/ch00_it04_v1.jpg)
*Nearly the same level, yet plenty of water passed through.*
<!-- tapestry-visual:end id=ch00.it04.v1 -->

The **opening level** and **closing level** are snapshots. The **tap** (increases) and **drain** (decreases) are flows. Similar levels tell you the two flows were nearly equal. They do not tell you the flows were small.

The analogy has limits. A tub cannot go below empty, but some balances can go below zero. A report may also list several kinds of increases and decreases, not just one tap and one drain.

### The Roll-Forward

A **roll-forward** is a running tally that carries a balance from the start of a period to its end:

$$
\text{opening} + \text{increases} - \text{decreases} = \text{closing}
$$

```mermaid
flowchart LR
  O["Opening balance<br/>snapshot at start"] --> C["Closing balance<br/>snapshot at end"]
  I["Increases<br/>flow during period"] -->|add| C
  D["Decreases<br/>flow during period"] -->|subtract| C
  C -.->|becomes| N["Next period's<br/>opening balance"]
```

The last arrow matters. The end of 31 December and the start of 1 January are the same instant for practical purposes, so one period's closing balance is the next period's opening balance.

### Reading Parentheses

In financial tables, **parentheses around a number usually mean it is negative**. In a column you are totaling, subtract it.

Here is the "quiet year", next to a second company with the same start and end.

| Subscribers, Year 1 | Company A | Company B |
| --- | --- | --- |
| Opening, 1 January | 50,000 | 50,000 |
| Joined | 18,000 | 500 |
| Cancelled | (17,800) | (300) |
| **Closing, 31 December** | **50,200** | **50,200** |

Check Company A: $50{,}000 + 18{,}000 - 17{,}800 = 50{,}200$.

Two measures describe the year, and they answer different questions:

| Measure | How to find it | Company A | Company B |
| --- | --- | --- | --- |
| **Net change** (where you ended up) | closing − opening | 200 | 200 |
| **Total activity** (how much happened) | increases + decreases | 35,800 | 800 |

Company A recorded 35,800 joinings and cancellations to end up only 200 higher. It had to win 18,000 sign-ups largely to replace the people walking out. **A balance that barely changed can have had enormous activity.**

### Worked Example: Finding a Missing Term

A retail chain reports on its loan for one year. Repayments are not shown.

| Loan owed (dollars) | Amount |
| --- | --- |
| Opening, 1 January | 800,000 |
| New borrowing | 450,000 |
| Repayments | ? |
| Closing, 31 December | 830,000 |

**Step 1: Name the balance and the period.** It is the amount owed (a liability), over one year. *Why:* all four terms must describe the same thing over the same span.

**Step 2: Sort each line.** Borrowing raises what is owed. Repaying lowers it. *Why:* the direction comes from the effect on *this* balance, not from whether the event sounds good or bad.

**Step 3: Write the tally with a letter for the unknown.**

$$
800{,}000 + 450{,}000 - R = 830{,}000
$$

*Why:* one equation with one unknown can be solved.

**Step 4: Solve.**

$$
1{,}250{,}000 - R = 830{,}000 \quad\Rightarrow\quad R = 420{,}000
$$

**Step 5: Check.** $800{,}000 + 450{,}000 - 420{,}000 = 830{,}000$. A repayment size should also not come out negative. *Why:* a negative size means a line was sorted or copied wrongly, or something is missing.

**Step 6: Report in the table's style.** Repayments appear as **(420,000)**. The loan rose by only 30,000, while 870,000 of borrowing and repaying took place.

The same equation rearranges to find any one term:

| Missing term | Rearranged tally |
| --- | --- |
| Closing | opening + increases − decreases |
| Opening | closing − increases + decreases |
| Increases | closing − opening + decreases |
| Decreases | opening + increases − closing |

### Faded Example

Company A reports its second year.

| Subscribers, Year 2 | Company A |
| --- | --- |
| Opening, 1 January | ? |
| Joined | ? |
| Cancelled | (21,000) |
| Closing, 31 December | 49,900 |

> [!question] Fill the Gaps
>
> 1. Opening = ______ (Where does it come from?)
> 2. Tally: ______ + $J$ − ______ = ______
> 3. $J$ = ______
> 4. Net change = ______, written in table style as ______
> 5. Total activity = ______

> [!check]- Answer & Why
>
> 1. **50,200.** Year 1's closing snapshot is Year 2's opening snapshot.
> 2. $50{,}200 + J - 21{,}000 = 49{,}900$. The cancellation enters as one subtraction of 21,000.
> 3. $J = 49{,}900 - 50{,}200 + 21{,}000 = \mathbf{20{,}700}$. Check: $50{,}200 + 20{,}700 - 21{,}000 = 49{,}900$.
> 4. $49{,}900 - 50{,}200 = -300$, written **(300)**. The balance fell.
> 5. $20{,}700 + 21{,}000 = \mathbf{41{,}700}$. More people joined than in Year 1, yet the company ended lower because cancellations rose by even more.

### Boundary Conditions & Failure Modes

**1. Subtracting twice.** The formula already has a minus sign before "decreases". Choose one method:

- Use the formula with the size of the decrease: $900 - 250$.
- Add the signed figures as printed: $900 + (-250)$.

Writing $900 - (-250)$ turns a decrease into an increase and gives 1,150 instead of 650.

**2. Not every parenthesis is a negative number.** "(note 4)" points to an explanation. "(dollars in thousands)" means each money figure stands for 1,000 times what is printed. In a math expression, parentheses group steps. Also, some tables print decreases as plain numbers under a label such as "Repayments", so read the labels.

**3. Two unknowns.** If increases and decreases are both missing, you can find only their difference. Total activity stays hidden.

**4. A missing line.** A retail chain shows 120 stores at the start, 15 opened, (9) closed and 131 at the end. The tally gives 126, leaving 5 unexplained. Perhaps stores were taken over from another chain, or a figure is wrong. Do not quietly force it to fit. Record the gap and look for its cause.

**5. Mismatched terms.** Do not combine a full year's opening balance with three months of activity, or a count of loans with dollars owed.

**6. Balancing is not proof.** A tally can add up even when its figures are wrong, for example if two errors cancel. Arithmetic shows that the numbers agree with each other, not that the events happened.

**Below zero.** An owner's leftover claim shown as (5,000) is negative: what the business owes exceeds what it owns by 5,000. A negative count of stores or subscribers, however, signals an error.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> A furniture chain reports the following.
>
| Loan owed (dollars in thousands) | Amount |
| --- | --- |
| Opening | ? |
| New borrowing | 2,400 |
| Repayments | (3,100) |
| Closing | 5,300 |
>
> Find the opening balance, the net change in table style and the total activity in full dollars.

> [!check]- Answer & Why
>
> - **Opening:** $O + 2{,}400 - 3{,}100 = 5{,}300$, so $O = 6{,}000$, meaning $6,000,000.
> - **Net change:** $5{,}300 - 6{,}000 = -700$, written **(700)**. The amount owed fell by $700,000.
> - **Total activity:** $2{,}400 + 3{,}100 = 5{,}500$, meaning **$5,500,000**.
>
> **Why:** To undo a year, remove what was added and restore what was taken away. The heading "in thousands" applies to every money figure.

> [!question] Transfer: The Bike-Share Fleet  
> A bike-share company says, "Our fleet barely changed in March, so we lost very few bikes."
>
| Bikes | March | April |
| --- | --- | --- |
| Opening | 2,000 | 2,050 |
| Bought | 600 | 100 |
| Scrapped | ? | (80) |
| Closing | 2,050 | 2,010 |
>
> 1. Test the March claim.
> 2. Check April. What can you conclude, and what can you not?

> [!check]- Answer & Why
>
> 1. **The claim is false.** $2{,}000 + 600 - S = 2{,}050$, so $S = 550$. The fleet rose by only 50 because most of the 600 purchases replaced scrapped bikes. This assumes the table lists every kind of change.
> 2. The tally predicts $2{,}050 + 100 - 80 = 2{,}070$, but the report shows 2,010. **60 bikes are unexplained.** You can conclude that the listed lines do not account for the closing figure. You cannot conclude why. Theft, an omitted line, a counting error or deliberate misreporting are possibilities to investigate, not findings.

### Retention Anchors

**Decision triggers**

- You see a start and an end: ask, "What went in and what went out?"
- You see one blank in a tally: rearrange and solve.
- You see (number): check the heading and label, then treat an amount as negative.

**Invariants**

- Opening + increases − decreases = closing.
- This period's closing is the next period's opening.
- All terms share one unit and fit one period.

**Error traps**

- "The balance barely moved, so little happened."
- Subtracting a parenthesized figure twice.
- Forcing an unexplained gap into a known line.
- Treating a tally that adds up as proof that it is true.
