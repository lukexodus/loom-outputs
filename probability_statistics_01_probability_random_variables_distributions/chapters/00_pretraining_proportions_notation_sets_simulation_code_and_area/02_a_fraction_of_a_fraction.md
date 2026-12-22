## A Fraction of a Fraction

### Advance Organizer

**Goal.** By the end of this unit you can work out "a percentage of a percentage" in two ways, by multiplying and by counting people, and say which group each percentage is measured on.

**What you need from before.** A proportion is a part divided by a **reference whole** (the group you are measuring against), so for every percentage you ask "**out of what?**"

**When this procedure applies.** Use it when one group sits *inside* another, and you know:

1. what share of everyone is in the bigger group, and
2. what share **of that group** has some further trait.

A smaller group inside a bigger one is called a **subgroup**. A percentage describing how often something happens in a group is often called a **rate**.

> [!question] Entry Prediction  
> An app has many users. **30% of users** are on mobile. **20% of those mobile users** hit a crash.
>
> What percentage of **all users** are mobile users who hit a crash: **50%, 10%, 20% or 6%**? Write down your choice and one sentence of reasoning before opening the answer.

> [!check]- Answer & Why  
> **6%.**
>
> - **50%** adds the two numbers. That would make the crashed mobile users a bigger group than all mobile users (30%), which is impossible for a group inside it.
> - **10%** subtracts them. Nothing is being removed from 30% in steps of percentage points. We are taking a *fifth of* the mobile group.
> - **20%** is a real number here, but it is out of **mobile users**, and the question asks out of **all users**.
> - **6%** is 20% of the 30%.

### Conceptual Why + Worked Example

#### Picture it: 100 cells

Draw a square that stands for **all users**, and cut it into 10 columns and 10 rows. You get 100 equal cells, so each cell is 1% of users. This drawing is called a **unit square**: the whole square counts as 1.

- 30% are mobile, so shade **3 whole columns** (30 cells).
- 20% of *those* crashed, so inside each shaded column, darken **2 of its 10 cells**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 364" width="100%" role="img" aria-label="Grid showing 20 percent of 30 percent (svg_diagram)">  
<title>A fraction of a fraction on a 10 by 10 grid (svg_diagram)</title>  
<rect x="0" y="0" width="500" height="364" fill="`#ffffff`" />  
<text x="20" y="20" font-family="sans-serif" font-size="14" fill="`#111111`">20% of 30%, drawn on 100 cells (svg_diagram)</text>  
<text x="20" y="42" font-family="sans-serif" font-size="13" fill="`#111111`">mobile: 3 of 10 columns</text>  
<rect x="20" y="50" width="84" height="280" fill="`#a9d0f5`" />  
<rect x="20" y="274" width="84" height="56" fill="`#d9730d`" />  
<path d="M20 50V330M48 50V330M76 50V330M104 50V330M132 50V330M160 50V330M188 50V330M216 50V330M244 50V330M272 50V330M300 50V330M20 50H300M20 78H300M20 106H300M20 134H300M20 162H300M20 190H300M20 218H300M20 246H300M20 274H300M20 302H300M20 330H300" stroke="`#555555`" stroke-width="1" fill="none" />  
<rect x="312" y="90" width="12" height="12" fill="`#a9d0f5`" stroke="`#555555`" />  
<text x="330" y="101" font-family="sans-serif" font-size="13" fill="`#111111`">mobile, no crash: 24</text>  
<rect x="312" y="120" width="12" height="12" fill="`#d9730d`" stroke="`#555555`" />  
<text x="330" y="131" font-family="sans-serif" font-size="13" fill="`#111111`">mobile and crash: 6</text>  
<rect x="312" y="150" width="12" height="12" fill="`#ffffff`" stroke="`#555555`" />  
<text x="330" y="161" font-family="sans-serif" font-size="13" fill="`#111111`">not mobile: 70</text>  
<text x="20" y="352" font-family="sans-serif" font-size="13" fill="`#111111`">6 dark cells out of all 100 cells = 6%</text>  
</svg>

The white cells are users who are not on mobile. Some of them may have crashed too, but we have no information about that, and this question does not need it.

#### Count it: 1,000 users

Now replace percentages with an imagined crowd. Counts of people out of a round total are called **natural frequencies**. They keep the "out of what?" visible, because every number is a group you could point to.

**Step 1. Pick the starting whole.** Imagine 1,000 users.  
*Why:* 1,000 is large enough that most percentages turn into whole people.

**Step 2. Size the first group.** 30% of 1,000 is **300 mobile users**.  
*Why:* the 30% is measured on everyone.

**Step 3. Check whose rate comes next.** "20% of **those**" means 20% of mobile users.  
*Why:* this decides which number you take 20% of: 300, not 1,000.

**Step 4. Take the share inside the group.** 20% of 300 is **60 users**.

**Step 5. Compare with the starting whole.** $\frac{60}{1000} = 0.06 = 6\%$.  
*Why:* the question asked out of all users.

```mermaid
flowchart TD
    A["1,000 users"] -->|"30% of all users"| B["300 mobile"]
    A --> C["700 not mobile"]
    B -->|"20% of mobile users"| D["60 mobile and crashed"]
    B --> E["240 mobile, no crash"]
    C --> F["crashes here: not measured"]
```

| Percentage | Part | Out of what? |
| --- | --- | --- |
| 30% | 300 mobile users | all 1,000 users |
| 20% | 60 crashed mobile users | the 300 mobile users |
| 6% | 60 crashed mobile users | all 1,000 users |

The same 60 people give both 20% and 6%. Only the reference whole changed.

#### Why multiplying works

In the grid, you kept 3 columns out of 10, then 2 cells out of 10 in each kept column. That gives $3 \times 2 = 6$ dark cells, out of $10 \times 10 = 100$ cells:

$$
\frac{3}{10} \times \frac{2}{10} = \frac{6}{100}
$$

So **"a fraction of a fraction" means multiply them**. In decimals, $0.30 \times 0.20 = 0.06$. In general words:

$$
\text{share of all in the group} \times \text{share of that group with the trait} = \text{share of all with both}
$$

If you like, run the count as a script. Each line is one step from above.

```python
users = 1000
mobile = users * 30 / 100
mobile_crash = mobile * 20 / 100
print(mobile)                 # 300.0
print(mobile_crash)           # 60.0
print(mobile_crash / users)   # 0.06
```

### Faded Example

A help desk receives support tickets. **40% of all tickets** are about billing. **35% of billing tickets** get reopened.

> [!question] Fill in the blanks  
> What share of all tickets are reopened billing tickets?
>
> 1. Starting whole: imagine **1,000 tickets**.
> 2. First group: 40% of 1,000 = **400 billing tickets**.
> 3. The 35% is measured out of: ______
> 4. Reopened billing tickets: ______
> 5. As a share of all tickets: ______ out of 1,000 = ______%
> 6. Check by multiplying: ______ × ______ = ______

> [!check]- Answer & Why  
> 3. **The 400 billing tickets**, because the sentence says "35% *of billing tickets*".  
> 4. $0.35 \times 400 = $ **140**.  
> 5. **140 out of 1,000 = 14%**. We switch the whole back to all tickets because that is what was asked.  
> 6. $0.40 \times 0.35 = 0.14$. It matches the count, as it should: both take 35% of the 40%.
>
> Sense check: 14% is smaller than 40%. Reopened billing tickets are inside billing tickets, so their share cannot be larger.

### Boundary Conditions & Failure Modes

#### Trap 1: adding or subtracting the percentages

Test the shortcut on an extreme case. If **100%** of mobile users crashed, the crashed mobile users would be exactly the mobile users: 30%. Multiplying gives $0.30 \times 1.00 = 0.30$, which is right. Adding gives 130% of users, which cannot exist.

Adding **does** work for separate groups with no one in common, measured on the same whole. For example, crashed mobile users plus crashed non-mobile users gives all crashed users.

#### Trap 2: borrowing a rate measured on everyone

This is where the procedure **breaks**: the second rate was measured on a different group from the one you are splitting.

Suppose the team now counts crashes on all devices:

|  | Crashed | No crash | Total |
| --- | --- | --- | --- |
| Mobile | 60 | 240 | 300 |
| Not mobile | 40 | 660 | 700 |
| All users | 100 | 900 | 1,000 |

The crash rate across **everyone** is $\frac{100}{1000} = 10\%$. A tempting calculation is $0.30 \times 0.10 = 3\%$ mobile-and-crashed. The table shows the true figure is 60 out of 1,000, or **6%**.

The shortcut failed because mobile users crash at 20%, not 10%. A rate for everyone holds inside a subgroup only if that subgroup really has the same rate, and you need information to know that. (Later units call this question **independence**: whether belonging to one group leaves the rate of something else unchanged.)

The same problem arises if the 20% came from a different crowd, such as last year's mobile users or a group of volunteer testers.

#### Trap 3: flipping the sentence

These two statements sound alike but have different wholes:

| Statement | Calculation | Result |
| --- | --- | --- |
| Share of **mobile users** who crashed | $60 \div 300$ | 20% |
| Share of **crashed users** who are on mobile | $60 \div 100$ | 60% |

The part is 60 both times. Swapping the words changes what you divide by.

#### Trap 4: forgetting how big the first group is

Keep the 20% mobile crash rate, but change how many users are on mobile:

| Mobile share | Mobile users out of 1,000 | Crashed mobile users |
| --- | --- | --- |
| 30% | 300 | 60 |
| 5% | 50 | 10 |

The rate inside the group is identical, yet one app has six times as many affected users. A rate inside a group cannot tell you its share of everyone until you know the group's size.

#### Practical limits

- **Fractions of a person:** 25% of 30 users is 7.5. Start with 10,000 instead of 1,000, and you get 25% of 300, which is 75.
- **Imagined counts are a picture of the percentages.** A real batch of 1,000 users need not contain exactly 60 crashed mobile users.

### Exit Check (Unassisted Problem & Transfer)

Close the sections above and work on paper.

> [!question] Exit 1: Unassisted problem  
> In a warehouse, **25% of parcels** are international. **8% of international parcels** are delayed.
>
> 1. What share of all parcels are international and delayed? Solve it by counting out of 1,000 **and** by multiplying.
> 2. State the reference whole for 25%, for 8% and for your answer.

> [!check]- Answer & Why  
> **Counting:** 1,000 parcels → 250 international → 8% of 250 = 20 delayed. So $20 \div 1000 = 2\%$.
>
> **Multiplying:** $0.25 \times 0.08 = 0.02 = 2\%$.
>
> **Wholes:** 25% is out of all parcels, 8% is out of international parcels, and 2% is out of all parcels.
>
> **Why:** the 8% describes only the 250 international parcels, so it is applied to them. The final question returns to all 1,000.

> [!question] Exit 2: Transfer  
> At a gym, **20% of members** are students. Across **all members**, **50%** visit every week. A colleague says: "So 10% of members are students who visit every week."
>
> 1. Is the colleague's figure justified?
> 2. You then learn that **80% of students** visit every week. What share of all members are weekly-visiting students?
> 3. What share of **weekly visitors** are students?

> [!check]- Answer & Why
>
> 1. **Not justified.** The 50% was measured on all members, not on students. Students might visit more or less often than members as a whole.
> 2. 1,000 members → 200 students → 80% of 200 = 160. So **16%** of all members ($0.20 \times 0.80 = 0.16$). The colleague's 10% was too low.
> 3. Weekly visitors are 50% of 1,000 = 500 people. Of these, 160 are students: $160 \div 500 = $ **32%**.
>
> **Why 32% differs from 80%:** 80% asks "out of students, how many visit weekly?" and divides by 200. 32% asks "out of weekly visitors, how many are students?" and divides by 500.

If you missed Exit 1, redraw the grid for the app example. If you missed Exit 2, label the "out of what?" of every percentage before calculating.

### Retention Anchors

**Decision trigger.** When you see "X% **of those**", find who "those" are, then multiply.

**Procedure.** Pick 1,000 → size the group → check whose rate comes next → split the group → compare with the whole the question asks about.

**Invariants** (things that stay true):

- The share of all with both traits is never larger than the share of the first group.
- Counting people and multiplying decimals give the same answer.
- Every percentage has its own "out of what?"

**Error traps:**

- Adding or subtracting nested percentages.
- Using everyone's rate inside a subgroup without evidence that it applies there.
- Reading "mobile users who crashed" as "crashed users who are on mobile".
- Judging how many people are affected without knowing the size of the group.
