# Probability & Statistics 01 — Probability, Random Variables & Distributions

## Syllabus

### Pre-training: Proportions, Notation, Sets, Simulation Code and Area
- Proportions and the 'Out of What?' Question
- A Fraction of a Fraction
- Powers, Factorials and Square Roots
- Decoding Notation: f(x), Inequalities and Σ
- Sets as Filters: OR, AND, NOT
- Your First Trial Loop From a Blank File
- Trial Functions, Tallies and Seeds
- Histograms and Area: Our Stand-In for Calculus
- Assumptions, Examples and Counterexamples

### Counting and Experiments: Where Probabilities Come From
- Flip, Roll, Repeat: Long-Run Frequency
- List Every Outcome: Sample Spaces and Events
- Equally Likely Counting: Favorable Over Total
- Counting in Stages: Trees and the Product Rule
- Does Order Matter? Arrangements and Selections
- The Birthday and Hash-Collision Experiment

### From Counting Pictures to Probability Rules
- NOT and OR: Complement and Addition Rules
- Three Axioms Behind Every Rule
- Unequal Outcomes: Build a Model, Then Test It

### Conditional Probability: Shrinking the World
- Filter, Then Recount
- The Inversion Trap: P(A | B) Is Not P(B | A)
- Multiply Along the Branches
- Total Probability: A Weighted Average Across Groups

### Bayes' Rule: Updating With Evidence
- The Rare-Condition Test in 10,000 People
- Bayes' Rule, Rebuilt From the Tree
- How Did You Learn That? Monty Hall

### Independence: An Assumption You Must Defend
- Does Knowing B Change A?
- Many Independent Trials and 'At Least One'
- Shared Causes: Independent Inside, Dependent Overall
- A Second Piece of Evidence: Sequential Updating

### Random Variables, Expectation and Spread
- Random Variables: Numbers Attached to Outcomes
- Distributions: PMF and CDF
- Expectation: The Long-Run Average
- Expectation of a Transformed Value
- Linearity and Indicator Counting
- Variance and Standard Deviation
- Two Variables: Joint Tables and Sums
- Why Your Simulations Worked: Law of Large Numbers

### Discrete Distributions as Stories With Assumptions
- Binomial: Count the Paths
- Binomial Mean and Spread From Indicators
- Geometric: Waiting for the First Success
- Poisson: Rare Events in Many Tiny Slots
- Which Story Is It? Choose and Defend a Model

### Continuous Distributions, the Normal and Model Defense
- From Histograms to Density
- Uniform: CDF, Mean and Spread by Slicing
- Exponential: Waiting in Continuous Time
- The Normal Curve and z-Scores
- Why Bells Appear: The Central Limit Theorem
- Capstone: Model, Compute, Simulate, Defend

---

# Pre-training: Proportions, Notation, Sets, Simulation Code and Area

## Proportions and the 'Out of What?' Question

## Proportions and the 'Out of What?' Question

### Advance Organizer

**Where you are:** Chapter 0, Unit 1 of 48. This is the ground floor for the probability work that follows.

**What you need:** calculator arithmetic. To compute "18 divided by 150", enter `18 ÷ 150` in that order, which gives `0.12`.

**Problem this solves:** "14 requests failed" and "28% failed" sound informative, but neither can be judged until you know what group it is measured against.

**By the end, unaided, you can:**

- name the group a number is measured against
- write a count as a fraction, a decimal and a percent
- spot when two percentages cannot be compared, added or averaged directly

---

> [!question] Entry Prediction  
> A **server** is a computer that answers **requests** (for example, "show me this web page"). A **log** is a record with one entry for each thing that happened.
>
> A log shows that Server A had **18 failed requests** and Server B had **14 failed requests**.
>
> Which server fails more often: A, B, or can you not tell yet? Write your choice and one reason before opening the answer.

> [!check]- Answer & Why  
> **You cannot tell yet.** "Fails more often" asks how large the failures are compared with everything that server handled, and those totals are missing.
>
> If A handled 150 requests and B handled 50, then B fails more often, despite having fewer failures. If you picked A because 18 is bigger than 14, you compared counts without asking "out of what?"

---

### Concrete-to-Abstract Model

#### Step 1: The concrete case

Here are all 200 requests in the log. Each request went to one server and ended with one **status**, either `ok` or `failed`.

|  | ok | failed | **row total** |
| --- | --- | --- | --- |
| **Server A** | 132 | 18 | **150** |
| **Server B** | 36 | 14 | **50** |
| **column total** | **168** | **32** | **200** |

Check the table before using it: $150 + 50 = 200$ and $168 + 32 = 200$.

#### Step 2: Part and whole

A **proportion** (also called a **share**) says how big a part is compared with a whole that contains it.

$$
\text{proportion} = \frac{\text{part}}{\text{whole}}
$$

- The **whole** is the group you are measuring against. This unit calls it the **reference whole**. It goes on the bottom of the fraction, called the **denominator**.
- The **part** is the count inside that group that has the feature you care about. It goes on top, called the **numerator**.

Always work in this order:

1. **Name the whole** in words: "out of all Server B requests".
2. **Count the whole:** 50.
3. **Count the part inside it:** of those 50, 14 failed.
4. **Divide** part by whole.

#### Step 3: One value, three ways of writing it

| Form | How to get it | Server B failures |
| --- | --- | --- |
| Fraction | part over whole | $14/50$ |
| Decimal | divide top by bottom | $0.28$ |
| Percent | multiply the decimal by 100 and add % | $28\%$ |

**Percent** means "per hundred", so $28\%$ is another way to write $28/100$.

You can shrink a fraction by dividing top and bottom by the same number, which leaves its value unchanged: $14/50 = 7/25$.

To go backwards, divide the percent by 100: $7\% = 7/100 = 0.07$. Watch the zero, because $0.7$ is $70\%$.

#### Step 4: Change the whole, change the answer

Keep the **same 14 requests** (Server B and failed) and ask about them in three ways.

```mermaid
flowchart LR
    P["Same part: 14 requests<br/>Server B and failed"]
    W1["Whole: all 200 requests<br/>14/200 = 7%"]
    W2["Whole: 50 Server B requests<br/>14/50 = 28%"]
    W3["Whole: 32 failed requests<br/>14/32 = 43.75%"]
    P -->|"out of everything"| W1
    P -->|"out of Server B"| W2
    P -->|"out of failures"| W3
```

| Question in words | Whole | Percent |
| --- | --- | --- |
| Out of all requests, how many were failures on B? | 200 | $7\%$ |
| Out of B's requests, how many failed? | 50 | $28\%$ |
| Out of failed requests, how many were on B? | 32 | $43.75\%$ |

All three are correct. They answer different questions.

You can run this short script to confirm them. The `*` means multiply and `/` means divide.

```python
failed_b = 14
total_all = 200
total_b = 50
failed_all = 32

print(100 * failed_b / total_all)
print(100 * failed_b / total_b)
print(100 * failed_b / failed_all)
```

Output:

```plaintext
7.0
28.0
43.75
```

The top number never changes in the code. Only the bottom number does.

#### The invariant (what is always true)

> A proportion is a **part together with its whole**. The part sits inside the whole, so the value runs from $0$ (none of the whole) to $1$, or $100\%$ (all of it).

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: two questions that sound alike

**Q1.** What percent of Server A's requests failed?  
**Q2.** What percent of failed requests were on Server A?

| Step | Q1 | Q2 | Why this step |
| --- | --- | --- | --- |
| Name the whole | Server A's requests | all failed requests | The words after "percent of" name the whole here |
| Count the whole | 150 (row total) | 32 (column total) | The whole decides the denominator |
| Count the part | 18 | 18 | Both ask about "A and failed" |
| Fraction | $18/150$ | $18/32$ | Part over whole |
| Decimal | $0.12$ | $0.5625$ | Divide top by bottom |
| Percent | $12\%$ | $56.25\%$ | Multiply by 100 |

In a table like this, Q1 reads **along a row** and Q2 reads **down a column**.

#### Faded practice 1: the whole is given

> [!question] Fill in the rest  
> What percent of **all requests** went to Server B?
>
> - Whole: all requests, 200
> - Part: ______
> - Fraction, decimal, percent: ______

> [!check]- Answer & Why  
> Part: **50**, the Server B row total. Both its ok and failed requests went to B.
>
> $50/200 = 1/4 = 0.25 = 25\%$
>
> If you wrote 14, you counted only B's failures. The question did not mention status.

#### Faded practice 2: you supply every step

> [!question] All steps are yours  
> What percent of **Server B's requests** were ok? Name the whole first.

> [!check]- Answer & Why  
> Whole: Server B's requests, **50**. Part: ok requests among them, **36**.
>
> $36/50 = 18/25 = 0.72 = 72\%$
>
> Using 168 as the whole would answer a different question: "Out of ok requests, how many were on B?"

#### Misconception 1: "A percentage means something on its own"

**The claim:** "The failure figure is 28%, so we know how bad things are."

**Why it is wrong:** 28% of which group? You saw the same 14 requests produce 7%, 28% and 43.75%.

A bigger percentage also need not mean more requests. A 40% share of 10 requests is 4 requests ($4/10$), while a 5% share of 200 requests is 10 requests ($10/200$).

**Repair:** report the percent with its counts, such as "28% of Server B's requests (14 of 50) failed."

#### Misconception 2: "I can add or average percentages from different groups"

A fails $12\%$ of its requests and B fails $28\%$. What percent failed overall?

| Method | Result | Verdict |
| --- | --- | --- |
| Add: $12\% + 28\%$ | $40\%$ | Wrong |
| Average: $(12 + 28) \div 2$ | $20\%$ | Wrong |
| Add counts, then divide: $(18 + 14)/(150 + 50)$ | $32/200 = 16\%$ | Correct |

**Why the average fails:** it gives each *server* an equal say. The question is about *requests*, and A has 150 of them while B has only 50. The overall figure therefore sits closer to A's $12\%$.

**When the shortcuts do work:**

- **Averaging** two group percentages gives the overall figure when the groups are the **same size**. With 100 requests each and 12 and 28 failures, $40/200 = 20\%$.
- **Adding** percentages works when they share **one whole** and no request is counted twice. Here $9\%$ (A failures out of 200) $+\ 7\%$ (B failures out of 200) $= 16\%$.

#### Three traps the same table exposes

**Swapping the part's description with the whole.** "56.25% of failures were on A, so 56.25% of A's requests failed." False: the second figure is $12\%$. Swapping the wording changed the whole from 32 to 150.

**Ignoring group size.** "Most failures were on A, so A is the worse server." A does have more failures, but it also handled three times as many requests. Per request handled, B fails more often ($28\%$ against $12\%$). The sizes of the starting groups are called **base rates**, and ignoring them is **base-rate neglect**.

**Assuming every group matches the total.** "Overall failure is 16%, so each server fails about 16% of the time." The table shows $12\%$ and $28\%$. Never assume that knowing the server tells you nothing about failure. Check each row.

---

### Exit Check (Production & Transfer)

Answer on paper without looking back. Open each key only after you have written your answer.

> [!question] Exit 1: Explain the cause  
> A teammate says: "Server A produced 56.25% of our failures, so A is less reliable than B." Explain what is wrong. Name both wholes and give the comparison that should be made.

> [!check]- Answer & Why  
> $56.25\%$ is $18/32$, and its whole is **all failed requests**. It describes where failures came from.
>
> To compare how often each server fails, the whole must be **that server's own requests**: A is $18/150 = 12\%$ and B is $14/50 = 28\%$. In this log, B fails more often per request.
>
> A supplies more of the failures partly because it handles far more requests (150 against 50). A complete answer names both wholes, not just "the teammate is wrong."

> [!question] Exit 2: New setting  
> A **test** is an automatic check that code works. One run of a project gives:
>
> - Web tests: 120 run, 9 failed
> - Database tests: 40 run, 15 failed
>
> Find each of the following as a fraction, a decimal and a percent:
>
> 1. the share of web tests that failed
> 2. the share of database tests that failed
> 3. the share of all tests that failed
> 4. the share of failed tests that were database tests
>
> Then explain why averaging answers 1 and 2 does not give answer 3.

> [!check]- Answer & Why
>
|  | Whole | Fraction | Decimal | Percent |
| --- | --- | --- | --- | --- |
| 1 | 120 web tests | $9/120$ | $0.075$ | $7.5\%$ |
| 2 | 40 database tests | $15/40$ | $0.375$ | $37.5\%$ |
| 3 | 160 tests | $24/160$ | $0.15$ | $15\%$ |
| 4 | 24 failed tests | $15/24$ | $0.625$ | $62.5\%$ |
>
> The average is $22.5\%$, not $15\%$. It treats the two groups as equally large, but web has 120 tests and database has 40.
>
> Notice that answers 2 and 4 share the top number 15 and differ only in the whole.

> [!question] Exit 3: Only percentages are reported  
> A report says an app crashed in $10\%$ of phone sessions and $4\%$ of laptop sessions. A **session** is one visit to the app.
>
> 1. Can you find the overall crash percentage from this alone?
> 2. You then learn there were 50 phone sessions and 150 laptop sessions. Find the overall percentage.

> [!check]- Answer & Why
>
> 1. **No.** The two percentages have different wholes, and you do not know their sizes. You can only say the overall figure lies between $4\%$ and $10\%$.
> 2. Turn each percentage back into a count. Since $\text{proportion} = \text{part}/\text{whole}$, rearranging gives $\text{part} = \text{proportion} \times \text{whole}$.
>    - Phone crashes: $0.10 \times 50 = 5$
>    - Laptop crashes: $0.04 \times 150 = 6$
>    - Overall: $(5 + 6)/(50 + 150) = 11/200 = 0.055 = 5.5\%$
>
> The plain average, $7\%$, is too high because it gives the 50 phone sessions the same say as the 150 laptop sessions.

**Pass standard:** all three correct, with the whole named each time. If you missed a whole, redo the worked example using Server B, then retry.

---

### Retention Anchors

**Core primitives**

- Proportion = part ÷ reference whole, with the part inside the whole.
- Fraction → decimal: divide. Decimal → percent: multiply by 100. Percent → decimal: divide by 100.

**Causal links**

- Changing the whole changes the question, so the value can change even when the part does not.
- Different group sizes mean group percentages carry different weight, so combine **counts** first and divide once.
- A large group can supply most of the failures while having the lower failure percentage.

**Boundary conditions**

| Situation | What to do |
| --- | --- |
| The whole is not stated | Do not interpret the percentage until you find it |
| The whole is 0 (a server got no requests) | There is no proportion, because you cannot divide by 0 |
| The top group is not inside the bottom group, such as failed ÷ ok | The division compares two groups, but it is not a proportion of a whole |
| The whole is tiny, such as 1 failure in 2 requests | $50\%$ is arithmetically right but weak evidence about future requests, so show the counts |

**The one question to carry forward:** *Out of what?*

**Next:** A Fraction of a Fraction, where one share is taken inside another.

## A Fraction of a Fraction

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

## Powers, Factorials and Square Roots

## Powers, Factorials and Square Roots

### Advance Organizer

**Goal.** By the end you can work out four kinds of shorthand by hand: powers ($2^5$, $0.8^3$), factorials ($5!$), squares ($7^2$) and square roots ($\sqrt{49}$). You can also simplify one factorial divided by another.

**Why it matters.** Probability involves a lot of counting. Writing out every possibility works for 8 cases but not for 8 million, and this shorthand does the counting for you.

| When you see this situation | You will reach for |
| --- | --- |
| The same number is multiplied again and again | A **power** |
| Different items are all placed in order, each used once | A **factorial** |
| A number is multiplied by itself | A **square** |
| You know the result of squaring and want the starting number | A **square root** |

**Refresher (A Fraction of a Fraction).** Taking $\tfrac{1}{2}$ of $\tfrac{3}{4}$ of something means multiplying: $\tfrac{1}{2} \times \tfrac{3}{4} = \tfrac{3}{8}$ of the original whole.

**Words used below.**

- A **bit** is a symbol that is either 0 or 1.
- A **string** is a row of symbols where position matters, so 01 and 10 are different strings.
- An **ordering** is one way of lining items up from first to last.

> [!question] Entry Prediction  
> Write down a guess for each before reading on.
>
> 1. How many different 3-bit strings are there?
> 2. In how many orders can books A, B and C stand on a shelf?
> 3. What is $\sqrt{9 + 16}$? (The sign $\sqrt{\ }$ means "square root", explained in Part C.)

> [!check]- Answer & Why
>
> 1. **8.** A guess of 6 usually comes from computing $2 \times 3$. Each new position *doubles* the number of strings.
> 2. **6.** The choices shrink as books get used up: 3, then 2, then 1.
> 3. **5.** A guess of 7 comes from taking the root of 9 and of 16 separately and adding. Add first, then take the root.

### Conceptual Why + Worked Example

#### Part A: Powers

**Concrete case.** Here is every 3-bit string:

`000 001 010 011 100 101 110 111`

There are 8. The tree shows why. Read it from left to right, adding one bit at each step.

```mermaid
graph LR
  S["start"] --> a["0"]
  S --> b["1"]
  a --> aa["00"]
  a --> ab["01"]
  b --> ba["10"]
  b --> bb["11"]
  aa --> n1["000"]
  aa --> n2["001"]
  ab --> n3["010"]
  ab --> n4["011"]
  ba --> n5["100"]
  bb --> n7["110"]
  ba --> n6["101"]
  bb --> n8["111"]
```

**Why multiply?** Every branch splits into 2 again. So the count goes $2$, then $2 \times 2 = 4$, then $2 \times 2 \times 2 = 8$.

**The shorthand.** An **exponent** tells you how many copies of a number to multiply together:

$$
2^3 = 2 \times 2 \times 2 = 8
$$

The large number (2) is the **base**, the thing being multiplied. The small raised number (3) is the **exponent**, the number of copies. A base with its exponent is called a **power**. For strings, the base is the *choices per position* and the exponent is the *number of positions*.

Swapping them changes the answer: $2^3 = 8$, while $3^2 = 3 \times 3 = 9$.

**Misconception to drop: "$2^n$ means $2 \times n$."** The letter $n$ stands for a whole number that you fill in.

| $n$ | $2 \times n$ (adding 2s) | $2^n$ (multiplying 2s) |
| --- | --- | --- |
| 1 | 2 | 2 |
| 2 | 4 | 4 |
| 3 | 6 | **8** |
| 4 | 8 | **16** |
| 5 | 10 | **32** |

The two agree at $n = 1$ and $n = 2$, which is why the mistake can survive a quick test. Check with $n = 3$ or higher.

**What about $2^0$?** Going down the powers, each step divides by 2: $8, 4, 2$, and the next is $2 \div 2 = 1$. So $2^0 = 1$. The same holds for any base other than 0.

#### Worked Example A: a fraction raised to a power

**Problem.** 1,000 parts go through 3 inspections. Each inspection passes 0.8 of the parts *that reach it*. What fraction of the original parts passes all three?

| Step | Parts remaining | Why |
| --- | --- | --- |
| Start | 1,000 | This is the original whole. |
| After inspection 1 | $0.8 \times 1000 = 800$ | Take 0.8 of everything. |
| After inspection 2 | $0.8 \times 800 = 640$ | The reference whole is now the 800 survivors. |
| After inspection 3 | $0.8 \times 640 = 512$ | The reference whole is now 640. |

This is a fraction of a fraction of a fraction, with the same fraction each time:

$$
0.8^3 = 0.8 \times 0.8 \times 0.8 = 0.512 = \frac{512}{1000}
$$

In general, $p^k$ means "multiply $k$ copies of $p$". Here $p = 0.8$ and $k = 3$.

**Sense check.** $0.8 \times 3 = 2.4$ would mean that the survivors are 2.4 times the original batch, which is impossible. When a fraction between 0 and 1 is raised to higher powers, the result gets *smaller*.

#### Part B: Factorials

**Concrete case.** Here is every ordering of three different books:

`ABC ACB BAC BCA CAB CBA`

```mermaid
graph LR
  S["empty shelf"] --> A["A"]
  S --> B["B"]
  S --> C["C"]
  A --> AB["AB"]
  A --> AC["AC"]
  B --> BA["BA"]
  B --> BC["BC"]
  C --> CA["CA"]
  C --> CB["CB"]
  AB --> o1["ABC"]
  AC --> o2["ACB"]
  BA --> o3["BAC"]
  BC --> o4["BCA"]
  CA --> o5["CAB"]
  CB --> o6["CBA"]
```

**Why the numbers shrink.** The first spot has 3 choices. That book is now used, so the second spot has 2 choices. The last spot has 1. The count is $3 \times 2 \times 1 = 6$.

**The shorthand.** The **factorial** of $n$, written $n!$ and read "$n$ factorial", multiplies all the whole numbers from $n$ down to 1:

$$
3! = 3 \times 2 \times 1 = 6
$$

**Why $0! = 1$.** Follow the pattern downward.

| Factorial | Value | How to get the next row down |
| --- | --- | --- |
| $4!$ | 24 | $24 \div 4 = 6$ |
| $3!$ | 6 | $6 \div 3 = 2$ |
| $2!$ | 2 | $2 \div 2 = 1$ |
| $1!$ | 1 | $1 \div 1 = 1$ |
| $0!$ | **1** |  |

It also fits the counting: there is exactly **one** way to arrange zero books, which is to leave the shelf empty.

#### Worked Example B: cancelling factorial ratios

**Problem 1.** Find $\dfrac{8!}{6!}$.

$$
\frac{8!}{6!} = \frac{8 \times 7 \times 6!}{6!} = 8 \times 7 = 56
$$

- **Unroll the larger factorial** only until the smaller one appears, because $8! = 8 \times 7 \times 6!$.
- **Cancel** $6!$ on top with $6!$ underneath, because a number divided by itself is 1.

**Problem 2.** Find $\dfrac{10!}{8! \times 2!}$.

$$
\frac{10!}{8! \times 2!} = \frac{10 \times 9 \times 8!}{8! \times 2 \times 1} = \frac{90}{2} = 45
$$

- Cancel the **larger** factorial underneath, since that removes the most work.
- Write out the small one ($2! = 2$) and divide.

**Trap.** You cannot divide the numbers inside the factorial signs. $\dfrac{6!}{3!} = \dfrac{720}{6} = 120$, but $\left(\dfrac{6}{3}\right)! = 2! = 2$.

#### Part C: Squares and square roots

**Square.** To **square** a number is to multiply it by itself: $3^2 = 3 \times 3 = 9$. The name comes from 3 rows of 3 dots, which form a square shape.

**Square root.** A **square root** runs this backward. $\sqrt{9}$ asks: "Which number that is zero or positive, multiplied by itself, gives 9?" The answer is 3.

| Squaring | Square root | Note |
| --- | --- | --- |
| $7^2 = 49$ | $\sqrt{49} = 7$ | Exact |
| $0.3^2 = 0.09$ | $\sqrt{0.09} = 0.3$ | On a 10-by-10 unit square, 3 rows and 3 columns overlap in 9 of 100 cells. |
| $1^2 = 1$ and $2^2 = 4$ | $\sqrt{2} \approx 1.414$ | Use a calculator. The sign $\approx$ means "approximately equals". |

A negative times a negative is positive, so $(-3) \times (-3)$ is also 9. The sign $\sqrt{9}$ still means only the positive answer, 3.

#### Worked Example C: a root over a sum

**Problem.** Find $\sqrt{3^2 + 4^2}$.

1. **Square each number:** $3^2 = 9$ and $4^2 = 16$. The exponents belong to the individual numbers.
2. **Add:** $9 + 16 = 25$. The bar of the root sign groups everything under it, so finish the inside first.
3. **Take the root:** $\sqrt{25} = 5$, because $5 \times 5 = 25$.

**Misconception to drop: "$\sqrt{a^2 + b^2} = a + b$."** With $a = 3$ and $b = 4$, this would give 7. But $7^2 = 49$, not 25.

To see where the extra 24 comes from, take a grid of 7 rows and 7 columns, and split both into 3 and 4:

|  | 3 columns | 4 columns |
| --- | --- | --- |
| **3 rows** | $3^2 = 9$ cells | 12 cells |
| **4 rows** | 12 cells | $4^2 = 16$ cells |

The full grid $(3+4)^2$ has 49 cells. The sum $3^2 + 4^2$ counts only two of the four blocks, and misses the two blocks of 12.

### Faded Example

Fill in each blank on paper before opening the key. Each problem gives you less help than the one before.

> [!question] Faded 1: a power  
> How many 4-bit strings are there?
>
> Choices per position: 2. Number of positions: 4.  
> Count $= 2^{4} = 2 \times 2 \times 2 \times 2 =$ ____

> [!check]- Answer & Why  
> **16.** Each of the 4 positions doubles the count: 2, 4, 8, 16. The answer $2 \times 4 = 8$ would be only the number of 3-bit strings.

> [!question] Faded 2: a fraction to a power  
> Each of 3 stages keeps 0.2 of what reaches it. Start with 1,000 items.
>
> $1000 \to 200 \to$ ____ $\to$ ____  
> As a power: ____ $=$ ____

> [!check]- Answer & Why  
> $1000 \to 200 \to \mathbf{40} \to \mathbf{8}$, so $\mathbf{0.2^3 = 0.008}$. Each stage takes 0.2 of the *new* reference whole. The final 8 out of the original 1,000 is 0.008.

> [!question] Faded 3: factorials  
> (a) Four different books on a shelf: $4 \times$ ____ $\times$ ____ $\times$ ____ $=$ ____  
> (b) $\dfrac{7!}{5!} =$ ____

> [!check]- Answer & Why  
> (a) $4 \times 3 \times 2 \times 1 = \mathbf{24}$. Each placed book leaves one fewer choice.  
> (b) $\dfrac{7 \times 6 \times 5!}{5!} = \mathbf{42}$. Unroll $7!$ until $5!$ appears, then cancel.

> [!question] Faded 4: a root  
> Find $\sqrt{6^2 + 8^2}$. Show all three steps yourself.

> [!check]- Answer & Why  
> $6^2 + 8^2 = 36 + 64 = 100$, and $\sqrt{100} = \mathbf{10}$. Adding $6 + 8 = 14$ fails the check, since $14^2 = 196$.

### Boundary Conditions & Failure Modes

**1. A factorial breaks when choices can repeat.** You have books A, B, C and pick one to read on each of 3 evenings.

| Rule | Choices on each evening | Count |
| --- | --- | --- |
| No book may be read twice | 3, 2, 1 | $3! = 6$ |
| Repeats are allowed | 3, 3, 3 | $3^3 = 27$ |

**2. $n!$ needs items you can tell apart.** With two identical copies of A and one B, the only visible orderings are AAB, ABA and BAA. That is 3, not $3! = 6$, because swapping the two copies changes nothing.

**3. A power needs the same number every time.**

- If a code is one bit followed by one of the letters X, Y, Z, the count is $2 \times 3 = 6$. Just multiply the choices.
- If three stages keep 0.8, then 0.5, then 0.9, compute $0.8 \times 0.5 \times 0.9 = 0.36$. Writing $0.8^3$ would be wrong.

**4. Inputs have limits.**

- In this unit, factorials are only for the whole numbers 0, 1, 2, 3 and so on.
- A negative number has no square root among ordinary numbers, because no such number times itself gives a negative.

**5. Factorials grow very fast.** Many handheld calculators cannot show $100!$. Cancelling first still works: $\dfrac{100!}{98!} = 100 \times 99 = 9900$.

**6. Typing powers in Python.** Use `**`. The symbol `^` does something else.

```python
print(2 ** 3)   # shows 8, the power
print(2 ^ 3)    # shows 1, a different operation
```

### Exit Check (Unassisted Problem & Transfer)

Close the sections above. Use no calculator.

> [!question] Unassisted problem  
> Evaluate each one and show your steps.
>
> 1. $2^6$
> 2. $0.3^3$
> 3. $6!$
> 4. $\dfrac{9!}{7!}$
> 5. $\dfrac{6!}{4! \times 2!}$
> 6. $\dfrac{5!}{5! \times 0!}$
> 7. $\sqrt{0.49}$
> 8. $\sqrt{5^2 + 12^2}$

> [!check]- Answer & Why
>
> 1. **64.** Six copies of 2 multiplied together, not $2 \times 6$.
> 2. **0.027.** $0.3 \times 0.3 = 0.09$, then $0.09 \times 0.3 = 0.027$.
> 3. **720.** $6 \times 5 \times 4 \times 3 \times 2 \times 1$.
> 4. **72.** $9 \times 8 \times 7!$ over $7!$ leaves $9 \times 8$.
> 5. **15.** Cancel $4!$ to get $\dfrac{6 \times 5}{2} = 15$.
> 6. **1.** $0! = 1$, and $5!$ cancels with $5!$.
> 7. **0.7.** $0.7 \times 0.7 = 0.49$.
> 8. **13.** $25 + 144 = 169$, and $13 \times 13 = 169$. Adding $5 + 12$ would wrongly give 17.

> [!question] Transfer: new situations  
> Say which tool you are using and why.
>
> 1. Five people each order one of 3 drinks. Any drink can be ordered by several people. A list records each person's drink, person by person. How many different lists are possible?
> 2. Five runners finish a race with no ties. How many finishing orders are possible?
> 3. A message passes through 3 relays. Each relay forwards 0.9 of the messages that reach it. A friend says, "Each loses 0.1, so 0.7 get through." Test this with 1,000 messages.
> 4. Another friend writes $\sqrt{0.09 + 0.16} = 0.3 + 0.4 = 0.7$. Correct it.

> [!check]- Answer & Why
>
> 1. **$3^5 = 243$.** Drinks can repeat, so every person has 3 choices. The base is the choices (3) and the exponent is the positions (5). Using $5^3 = 125$ reverses them.
> 2. **$5! = 120$.** Each runner takes exactly one place, so the choices shrink: $5 \times 4 \times 3 \times 2 \times 1$.
> 3. **0.729, not 0.7.** The counts go $1000 \to 900 \to 810 \to 729$, which is $0.9^3$. The friend subtracted 100 each time, but the second and third relays lose 0.1 of a *smaller* group (90, then 81).
> 4. **0.5.** Add first: $0.09 + 0.16 = 0.25$, and $\sqrt{0.25} = 0.5$. Check the friend's answer: $0.7^2 = 0.49$, not 0.25.

### Retention Anchors

**Decision triggers**

| Ask yourself | If yes |
| --- | --- |
| Does each position have the same choices, with repeats allowed? | $\text{choices}^{\text{positions}}$ |
| Am I ordering *all* of $n$ different items, each used once? | $n!$ |
| Do the choices or fractions differ from step to step, in neither pattern? | Multiply the actual numbers. |

**Facts that always hold here**

- $2^0 = 1$ and $0! = 1$.
- $\sqrt{x}$ is the zero-or-positive number whose square is $x$.
- Work out everything under a root sign before taking the root.

**Error traps**

- $2^n$ is repeated **multiplication**, not $2 \times n$.
- $\sqrt{a^2 + b^2}$ is generally **not** $a + b$.
- Cancel factorials by unrolling them, never by dividing the numbers inside the signs.
- Before using $n!$, ask: "Can a choice be used again?"

## Decoding Notation: f(x), Inequalities and Σ

## Decoding Notation: f(x), Inequalities and Σ

### Advance Organizer

**Where you are:** Chapter 0 (pre-training), Unit 4 of 48.

**Refresher:** You can already work out powers, factorials (with $0! = 1$) and square roots, rearrange an equation for one unknown, and read Python one line at a time.

**Problem this unit solves:** Later chapters pack instructions such as "add up the counts for every score of 3 or higher" into a few symbols. You will learn to unpack them.

| Notation | Plain meaning |
| --- | --- |
| $f(x)$ | the output a rule gives for input $x$ |
| $\ge, >, \le, <$ | which numbers qualify |
| $\Sigma$ | add up a run of terms |

A **term** is one of the numbers being added. A **whole number** here means $0, 1, 2, 3, \dots$

> [!question] Entry Prediction  
> Commit to an answer for each before reading on.
>
> 1. What does this print? `range(1, 4)` supplies the values that `x` takes, one at a time.
>
> 
>
```python
total = 0
for x in range(1, 4):
    total = total + x
print(total)
```
>
> 2. Do "at least 3" and "more than 3" include the same whole numbers?
> 3. If $f(x) = x + 10$, what is $f(2)$?

> [!check]- Answer & Why
>
> 1. **6.** `range(1, 4)` gives 1, 2, 3. It stops *before* 4.
> 2. **No.** "At least 3" includes 3. "More than 3" starts at 4.
> 3. **12.** The 2 is the input that replaces $x$. Nothing is multiplied by $f$.

---

### Concrete-to-Abstract Model

#### Step 1: A table is already a rule

Twenty students took a 5-question quiz. The table shows how many students got each score.

| Score $x$ (questions right) | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| Number of students $f(x)$ | 1 | 2 | 3 | 7 | 5 | 2 |

Read $f(3)$ aloud as "f of 3". It means: **give the rule the input 3 and report what comes out.** Here $f(3) = 7$, so 7 students scored exactly 3.

A **function** is a rule that gives exactly one output for each input it accepts. The letter $f$ is the rule's name, and the parentheses hold the input.

The rule can also be a formula. If $g(x) = x^2 + 1$, replace every $x$ with the input:

$$
g(4) = 4^2 + 1 = 17
$$

You can also run it backwards. If $h(x) = 2x + 1$ and $h(x) = 11$, then $2x + 1 = 11$, so $x = 5$.

#### Step 2: English thresholds become lists

A **threshold** is a cut-off number. An **inequality** is a comparison using $\ge, >, \le$ or $<$. The key question is always: **is the cut-off itself included?**

| English | Symbols | Qualifying quiz scores | Students |
| --- | --- | --- | --- |
| at least 3 (3 or more) | $x \ge 3$ | 3, 4, 5 | 14 |
| strictly more than 3 | $x > 3$ | 4, 5 | 7 |
| at most 3 (3 or fewer) | $x \le 3$ | 0, 1, 2, 3 | 13 |
| strictly fewer than 3 | $x < 3$ | 0, 1, 2 | 6 |

"Strictly" means the cut-off is left out. A plain "more than" or "fewer than" leaves it out too.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 470 205" width="100%" style="max-width:470px" role="img" fill="currentColor" font-family="sans-serif" font-size="14">  
<title>Which quiz scores qualify (svg_diagram)</title>  
<text x="10" y="18">Filled = included, hollow = left out (svg_diagram)</text>  
<g stroke="currentColor" stroke-width="1" opacity="0.35"><line x1="180" y1="50" x2="430" y2="50" /><line x1="180" y1="85" x2="430" y2="85" /><line x1="180" y1="120" x2="430" y2="120" /><line x1="180" y1="155" x2="430" y2="155" /><line x1="330" y1="35" x2="330" y2="172" stroke-dasharray="4 4" /></g>  
<text x="10" y="55">at least 3</text><text x="10" y="90">more than 3</text><text x="10" y="125">at most 3</text><text x="10" y="160">fewer than 3</text>  
<g stroke="currentColor" stroke-width="2"><g fill="none"><circle cx="180" cy="50" r="7" /><circle cx="230" cy="50" r="7" /><circle cx="280" cy="50" r="7" /><circle cx="180" cy="85" r="7" /><circle cx="230" cy="85" r="7" /><circle cx="280" cy="85" r="7" /><circle cx="330" cy="85" r="7" /><circle cx="380" cy="120" r="7" /><circle cx="430" cy="120" r="7" /><circle cx="330" cy="155" r="7" /><circle cx="380" cy="155" r="7" /><circle cx="430" cy="155" r="7" /></g><g fill="currentColor"><circle cx="330" cy="50" r="7" /><circle cx="380" cy="50" r="7" /><circle cx="430" cy="50" r="7" /><circle cx="380" cy="85" r="7" /><circle cx="430" cy="85" r="7" /><circle cx="180" cy="120" r="7" /><circle cx="230" cy="120" r="7" /><circle cx="280" cy="120" r="7" /><circle cx="330" cy="120" r="7" /><circle cx="180" cy="155" r="7" /><circle cx="230" cy="155" r="7" /><circle cx="280" cy="155" r="7" /></g></g>  
<g text-anchor="middle"><text x="180" y="195">0</text><text x="230" y="195">1</text><text x="280" y="195">2</text><text x="330" y="195">3</text><text x="380" y="195">4</text><text x="430" y="195">5</text></g>  
</svg>

Two thresholds can be combined in one line: $2 < x \le 5$ means "more than 2 and at most 5", so the list is 3, 4, 5.

#### Step 3: Σ is an accumulator loop

An **accumulator** is a variable that keeps a running total. A **loop** repeats some lines, once for each value.

```python
total = 0
for x in range(1, 5):
    term = x**2
    total = total + term
print(total)
```

The symbol $\Sigma$ (the Greek capital "sigma", read as "the sum of") says the same thing:

$$
\sum_{x=1}^{4} x^2
$$

| Part of the symbol | Meaning | Python |
| --- | --- | --- |
| $x = 1$ (below) | first value of $x$ | first number in `range(1, 5)` |
| $4$ (above) | last value of $x$, **included** | second number **minus 1** |
| $x^2$ (to the right) | term made from each $x$ | `term = x**2` |
| $\Sigma$ | add all the terms | `total = 0`, then `total = total + term` |

The letter $x$ here is called the **index**: the counter that moves up by 1 each time.

```mermaid
flowchart TD
    A["total = 0"] --> B["x = bottom number of Σ"]
    B --> C{"Is x at or below the top number?"}
    C -- yes --> D["Compute the term from x"]
    D --> E["total = total + term"]
    E --> F["Move x up by 1"]
    F --> C
    C -- no --> G["total is the value of the Σ"]
```

#### Step 4: Trace it, then find what stays true

| Pass | $x$ | term $x^2$ | total before | total after |
| --- | --- | --- | --- | --- |
| 1 | 1 | 1 | 0 | 1 |
| 2 | 2 | 4 | 1 | 5 |
| 3 | 3 | 9 | 5 | 14 |
| 4 | 4 | 16 | 14 | **30** |

So $\sum_{x=1}^{4} x^2 = 1 + 4 + 9 + 16 = 30$.

**Invariant** (a statement that stays true after every pass): `total` equals the sum of all terms from the start value up to the current $x$. When $x$ reaches the top number, `total` is therefore the whole sum.

**Off-by-one guard:** when the top number is not below the bottom number,

$$
\text{number of terms} = \text{top} - \text{bottom} + 1
$$

Here $4 - 1 + 1 = 4$ terms, matching the four rows.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1: What proportion scored at least 3?

| Step | Action | Why |
| --- | --- | --- |
| 1 | "At least 3" gives $x = 3, 4, 5$ | 3 is included; 5 is the highest possible score |
| 2 | Write $\sum_{x=3}^{5} f(x)$ | First qualifying score goes below, last goes above |
| 3 | Expand: $f(3) + f(4) + f(5)$ | One term for each index value |
| 4 | Substitute: $7 + 5 + 2 = 14$ | Each $f(x)$ is read from the table |
| 5 | $14 / 20 = 0.70 = 70\%$ | The reference whole is all 20 students |

The same steps in Python are below. `def` creates a function, `return` sends back its output, and `counts[x]` picks the item at position `x`, counting positions from 0.

```python
def f(x):
    counts = [1, 2, 3, 7, 5, 2]
    return counts[x]

total = 0
for x in range(3, 6):    # 3, 4, 5
    term = f(x)
    total = total + term
print(total)             # 14
```

The top of the sum is 5, so the second number in `range` is $5 + 1 = 6$.

#### Worked Example 2: Expand a formula sum

$$
\sum_{x=0}^{3} x! = 0! + 1! + 2! + 3! = 1 + 1 + 2 + 6 = 10
$$

There are $3 - 0 + 1 = 4$ terms. Starting at 0 matters, because $0! = 1$ contributes to the total.

#### Faded Practice A: Supply the list and the total

> [!question] What proportion scored at most 2?  
> Step 1 (given): "At most 2" includes 2.  
> Step 2: List the qualifying scores.  
> Step 3: Write it with $\Sigma$.  
> Step 4: Find the count and the percentage.

> [!check]- Answer & Why  
> Scores $0, 1, 2$, so $\sum_{x=0}^{2} f(x) = 1 + 2 + 3 = 6$, and $6/20 = 30\%$.
>
> **Why:** The list starts at 0 because a score of 0 is possible. For whole numbers, "at most 2" and "fewer than 3" give the same list.

#### Faded Practice B: Loop back to Σ

> [!question] Fill in the blanks
>
> 
>
```python
total = 0
for x in range(0, 4):
    term = 2**x
    total = total + term
print(total)
```
>
> $$
> \sum_{x=0}^{\square} \square = \square
> $$

> [!check]- Answer & Why
>
> $$
> \sum_{x=0}^{3} 2^x = 1 + 2 + 4 + 8 = 15
> $$
>
> **Why:** `range(0, 4)` stops before 4, so the top number is 3. The `term` line supplies the expression to the right of $\Sigma$.

#### Misconception 1: "At least 3" and "more than 3" are the same

They differ by exactly the cut-off value. On the quiz, "at least 3" counts **14** students and "more than 3" counts **7**. The gap is $f(3) = 7$, which is half of the first group.

**Repair:** Before adding, test the cut-off itself. Ask, "Does a score of exactly 3 satisfy the sentence?"

**Boundary:** For whole numbers, $x > 3$ can be rewritten as $x \ge 4$. This rewrite fails for measurements that can take decimals: 3.5 is more than 3 but is not at least 4.

#### Misconception 2: "f(x) means f multiplied by x"

On the quiz, $f(3) = 7$ is a lookup. There is no number $f$ to multiply by 3.

A formula shows the difference too. Take $g(x) = x^2 + 1$:

| Expression | Calculation | Result |
| --- | --- | --- |
| $g(2 + 3)$ | $g(5) = 25 + 1$ | 26 |
| $g(2) + g(3)$ | $5 + 10$ | 15 |

If $g$ were a multiplying number, both rows would agree, just as $7(2+3) = 7 \times 2 + 7 \times 3$. They do not.

**Boundary:** Parentheses can still mean multiplication, as in $7(2+3)$. Read them as "input" when the letter in front has been introduced as a function.

#### Repair an off-by-one bug

> [!question] Find the error  
> A student wants $\sum_{x=3}^{5} f(x)$ for the quiz and writes `for x in range(3, 5):`. What total do they get, and how do you fix it?

> [!check]- Answer & Why  
> They get $f(3) + f(4) = 7 + 5 = 12$ instead of 14. Write `range(3, 6)`.
>
> **Why:** `range` leaves out its second number, while $\Sigma$ includes its top number. Counting terms exposes the bug: the sum needs $5 - 3 + 1 = 3$ terms, but the loop makes only 2.

---

### Exit Check (Production & Transfer)

Work all three on paper without looking back. You pass when your answers **and reasons** match.

> [!question] 1. New setting: library loans  
> A library records how many books each of 50 members borrowed last month.
>
| Books $x$ | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| Members $m(x)$ | 8 | 12 | 15 | 9 | 6 |
>
> What percentage borrowed **more than 1 but at most 3** books? Write the list, the $\Sigma$ expression and the answer.

> [!check]- Answer & Why  
> $1 < x \le 3$ gives $x = 2, 3$.
>
> $$
> \sum_{x=2}^{3} m(x) = 15 + 9 = 24, \qquad \frac{24}{50} = 48\%
> $$
>
> **Why:** 1 is left out by "more than", and 3 is kept by "at most". The reference whole is all 50 members.

> [!question] 2. Write the loop and diagnose a mistake  
> Write a five-line accumulator loop for your sum in Question 1, assuming `m(x)` is already defined. A teammate uses `range(1, 3)` instead. Which values do they add, what percentage do they report, and why is it wrong?

> [!check]- Answer & Why
>
> 
>
```python
total = 0
for x in range(2, 4):
    term = m(x)
    total = total + term
print(total)    # 24
```
>
> The teammate adds $x = 1, 2$: $12 + 15 = 27$, reported as $54\%$.
>
> **Why:** Their start wrongly includes 1. Their stop value, 3, is left out by `range`, so the members with 3 books are lost. Both ends are off by one, yet the loop still has two terms. Counting terms alone would miss this, so check the first and last values too.

> [!question] 3. Substitute, expand and explain  
> Let $r(x) = x^2 + 2$. Find $\sum_{x=0}^{3} r(x)$. Then explain why $r(3)$ does not mean "$r$ times 3".

> [!check]- Answer & Why
>
> $$
> r(0) + r(1) + r(2) + r(3) = 2 + 3 + 6 + 11 = 22
> $$
>
> **Why:** $r$ names a rule, and 3 is the input placed wherever $x$ appears: $r(3) = 3^2 + 2 = 11$. The sum has $3 - 0 + 1 = 4$ terms, including the one at $x = 0$.

---

### Retention Anchors

**Core primitives**

- $f(x)$ is the output of rule $f$ for input $x$.
- "At least" means $\ge$ and "at most" means $\le$. Both include the cut-off.
- "More than" means $>$ and "fewer than" means $<$. Both leave it out.
- $\sum_{x=a}^{b} f(x)$ adds $f(x)$ for every whole-number step from $a$ through $b$.

**Causal edges**

- English sentence → decide whether each end is included → list the values → set the bottom and top of $\Sigma$.
- $\Sigma$ includes its top $b$, but `range` excludes its stop → write `range(a, b + 1)`.
- Sum of counts → divide by the reference whole → proportion.

**Boundary conditions**

- The index of $\Sigma$ moves in whole steps of 1, and the accumulator starts at 0.
- "Number of terms $= b - a + 1$" applies when $b \ge a$.
- Parentheses set what belongs in the term: $\sum_{x=1}^{3} (x + 1) = 9$, while $\left(\sum_{x=1}^{3} x\right) + 1 = 7$.
- "More than 3" equals "at least 4" only when values are whole numbers.

**Next unit:** Sets as Filters uses OR, AND and NOT to build more detailed rules for what qualifies.

## Sets as Filters: OR, AND, NOT

## Sets as Filters: OR, AND, NOT

### Advance Organizer

In unit ch00.it01 you asked **"out of what?"** to find the reference whole of a proportion. This unit answers the matching question, **"which ones are in the part?"**

The problem it solves is that everyday phrases such as "urgent or database tickets" and "everything that isn't urgent" can be read in more than one way. You will learn to read them as **filters**: rules that answer yes or no for each item, so that two people build the same list and get the same count.

**Refresher:** a proportion is a part divided by its reference whole, and in a table you find a value where a row and a column meet.

A help desk has these 12 support tickets. Each may carry the tag `urgent`, the tag `database`, both, or neither.

| Ticket | Tags | Ticket | Tags |
| --- | --- | --- | --- |
| 1 | none | 7 | none |
| 2 | urgent | 8 | urgent, database |
| 3 | urgent, database | 9 | database |
| 4 | none | 10 | none |
| 5 | urgent | 11 | urgent |
| 6 | database | 12 | none |

> [!question] Entry Prediction  
> Five tickets are tagged `urgent` and four are tagged `database`. Your teammate asks for every ticket that is **"urgent or database."**  
> Write down which ticket numbers you would send, and how many there are.

> [!check]- Answer & Why  
> In mathematics and programming, the list is **2, 3, 5, 6, 8, 9, 11**, which is **7** tickets.  
> "Or" keeps a ticket if **at least one** tag applies, so tickets 3 and 8 (both tags) are included. Each appears once, because the list records *which tickets* qualify, not how many reasons each one has.  
> If you said 9, you counted tickets 3 and 8 twice. If you said 5, you left both of them out.

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete sorting

Pick up one ticket at a time and ask two yes/no questions: **Is it urgent? Is it about the database?**

```mermaid
flowchart TD
    T["Take one ticket"] --> Q1{"urgent?"}
    Q1 -- yes --> Q2{"database?"}
    Q1 -- no --> Q3{"database?"}
    Q2 -- yes --> R1["Both: 3, 8"]
    Q2 -- no --> R2["Urgent only: 2, 5, 11"]
    Q3 -- yes --> R3["Database only: 6, 9"]
    Q3 -- no --> R4["Neither: 1, 4, 7, 10, 12"]
```

Each question has one answer, so each ticket follows exactly one path and lands in exactly one pile. That gives a check you can always run:

$$
3 + 2 + 2 + 5 = 12
$$

If the piles do not add to 12, a ticket was lost or counted twice.

#### Stage 2: The same piles as pictures

A **Venn diagram** draws each tag as a circle inside a box. The box holds every item being discussed. An item sits inside a circle only if it has that tag.

**Venn diagram of the 12 tickets (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 330" role="img" aria-label="Venn diagram of the 12 tickets (svg_diagram)">  
<title>Venn diagram of the 12 tickets (svg_diagram)</title>  
<rect x="5" y="5" width="510" height="320" fill="`#ffffff`" stroke="`#222222`" stroke-width="2" />  
<circle cx="200" cy="170" r="100" fill="`#3b82f6`" fill-opacity="0.18" stroke="`#1d4ed8`" stroke-width="2" />  
<circle cx="320" cy="170" r="100" fill="`#f59e0b`" fill-opacity="0.18" stroke="`#b45309`" stroke-width="2" />  
<g font-family="sans-serif" font-size="16" fill="`#111111`" text-anchor="middle">  
<text x="105" y="30">U: all 12 tickets</text>  
<text x="150" y="62">A: urgent</text>  
<text x="375" y="62">B: database</text>  
<text x="155" y="176">2, 5, 11</text>  
<text x="260" y="176">3, 8</text>  
<text x="368" y="176">6, 9</text>  
<text x="260" y="305">neither: 1, 4, 7, 10, 12</text>  
</g>  
</svg>

The same counts fit in a two-way table:

|  | database: yes | database: no | Row total |
| --- | --- | --- | --- |
| **urgent: yes** | 2 | 3 | 5 |
| **urgent: no** | 2 | 5 | 7 |
| **Column total** | 4 | 8 | 12 |

#### Stage 3: Names and symbols

A **set** is a collection in which each item is either in or out, with no repeats. Curly brackets list its contents.

- **Universe** $U$: the full set of items you have declared you are talking about. Here $U = \{1, 2, \dots, 12\}$.
- **Membership**: an item in a set is a **member** of it. $3 \in A$ reads "3 is in $A$", and $4 \notin A$ reads "4 is not in $A$".
- **Size**: $\lvert A\rvert$ is the number of members of $A$.

Let $A = \{2,3,5,8,11\}$ (urgent) and $B = \{3,6,8,9\}$ (database).

| Word | Name | Symbol | Keep an item if... | On the tickets |
| --- | --- | --- | --- | --- |
| OR | **union** | $A \cup B$ | it is in at least one | $\{2,3,5,6,8,9,11\}$ |
| AND | **intersection** | $A \cap B$ | it is in both | $\{3,8\}$ |
| NOT | **complement** | $A^c$ | it is in $U$ but not in $A$ | $\{1,4,6,7,9,10,12\}$ |

The small $c$ in $A^c$ stands for "complement". It is not an exponent.

#### Worked Example: combining filters

**Task 1:** list and count "database AND NOT urgent", written $B \cap A^c$.

1. **Declare the universe:** tickets 1 to 12. *Why:* "NOT urgent" needs a pool to choose from.
2. **Build the NOT part:** $A^c = \{1,4,6,7,9,10,12\}$. *Why:* AND compares two sets, so both must exist first.
3. **Keep what is in both:** go through $B = \{3,6,8,9\}$. Tickets 6 and 9 are in $A^c$, while 3 and 8 are not. *Why:* AND requires two yes answers.
4. **Count:** $\{6,9\}$, so the size is $2$. This matches the "database only" region.

**Task 2:** list and count "NOT (urgent OR database)", written $(A \cup B)^c$.

1. **Work inside the brackets first:** $A \cup B = \{2,3,5,6,8,9,11\}$. *Why:* the NOT applies to the whole bracket.
2. **Take what is left in $U$:** $\{1,4,7,10,12\}$. *Why:* these tickets failed the OR filter.
3. **Count and check:** $5 = 12 - 7$. This is the "neither" region.

#### Faded Example

> [!question] Finish the filter "urgent OR NOT database", written $A \cup B^c$  
> Step 1 (done for you): $B^c = \{1,2,4,5,7,10,11,12\}$.  
> Step 2: list $A \cup B^c$.  
> Step 3: count it, then check the count by naming which tickets were left out.

> [!check]- Answer & Why  
> **Step 2:** $\{1,2,3,4,5,7,8,10,11,12\}$. Start with $B^c$, then add the members of $A$ not already listed, which are 3 and 8. Tickets 2, 5 and 11 are already there, so do not write them again.  
> **Step 3:** the size is **10**. The only tickets left out are 6 and 9: they are not urgent, *and* they fail "not database". Check: $12 - 2 = 10$.

#### Check it with code

Python writes OR as `|`, AND as `&`, and "in the left set but not the right set" as `-`. `range(1, 13)` gives the whole numbers from 1 up to 12 (13 is excluded), `sorted` puts members in order, and `len` counts them.

> [!question] Predict all five printed lines, then run the script
>
> 
>
```python
universe = set(range(1, 13))
urgent   = {2, 3, 5, 8, 11}
database = {3, 6, 8, 9}

print(sorted(urgent | database))
print(sorted(urgent & database))
print(sorted(universe - urgent))
print(len(urgent | database))
print(len(urgent) + len(database))
```

> [!check]- Answer & Why
>
> 
>
```text
[2, 3, 5, 6, 8, 9, 11]
[3, 8]
[1, 4, 6, 7, 9, 10, 12]
7
9
```
>
> Line 3 has to say `universe - urgent`: the code cannot find "not urgent" until you tell it what to subtract from. The last two lines differ by 2, the number of tickets in both sets.

### First-Principles Mechanism & Misconceptions

#### Why the rules work

A set stores only one fact about each item in the universe: **in or out**. OR, AND and NOT build a new in-or-out answer from old ones. A ticket with two qualifying tags still gets a single "in", which is why it is never listed twice.

#### Misconception 1: "A or B" leaves out items in both

> [!question] Predict  
> A filter reads "urgent OR database". Ticket 3 has both tags. Does it pass?

> [!check]- Answer & Why: refute and repair  
> **It passes.** The rule asks for at least one yes, and ticket 3 gives two.  
> **Why the mistake is tempting:** in daily speech, "tea or coffee?" usually means pick one.  
> **Repair:** read OR as "at least one". If you mean **exactly one**, say so: $(A \cap B^c) \cup (A^c \cap B)$, which gives $\{2,5,11,6,9\}$, a list of 5 tickets.

#### Misconception 2: the size of a union is always the two sizes added

> [!question] Predict  
> Is $\lvert A \cup B\rvert$ equal to $5 + 4$ for the tickets? If not, what went wrong?

> [!check]- Answer & Why: refute and repair  
> **No.** The union has 7 members, not 9. Adding $5 + 4$ counts tickets 3 and 8 once as urgent and again as database.  
> **Repair:** subtract the overlap once, so each of those tickets is counted exactly once:
>
> $$
> \lvert A \cup B\rvert = \lvert A\rvert + \lvert B\rvert - \lvert A \cap B\rvert = 5 + 4 - 2 = 7
> $$
>
> **Boundary:** plain addition is correct only when the intersection has no members.

#### Where this model breaks

- **No declared universe.** "Not urgent" among these 12 tickets means 7 specific tickets. Among all tickets filed this year, it means a different collection with a different count. This is "out of what?" again.
- **No clear yes/no rule.** "The kind of important tickets" is not a usable set until someone states how to decide whether a ticket belongs.
- **Repeats matter.** If ticket 3 was reopened twice and you want to count *reopenings*, a set is the wrong tool, because it records ticket 3 only once.

### Contrasting Cases

In all three examples, the same size rule applies. What changes is the overlap.

| Case | Universe and sets | Overlap | Size of union |
| --- | --- | --- | --- |
| **Partial overlap** | Tickets 1 to 12: urgent, database | $\{3,8\}$ | $5+4-2=7$ |
| **No overlap** | Parcels 1 to 10, one label at most: red $\{1,2,3\}$, blue $\{7,8\}$ | no members | $3+2-0=5$ |
| **One set inside the other** | Numbers 1 to 10: "at least 7" $\{7,8,9,10\}$, "at least 9" $\{9,10\}$ | $\{9,10\}$ | $4+2-2=4$ |

**Non-example:** "List all the files that are not photos." Files in one folder? On your laptop? Across the company? Until the universe is named, there is no fixed list and no fixed count. "List all files **in the Downloads folder** that are not photos" repairs it, provided you also have a rule for what counts as a photo.

### Exit Check (Unassisted Production)

Answer on paper, without scrolling up or running code.

> [!question] 1. Mechanism recall  
> Explain why adding the sizes of two sets can give too large a count for their union, and why subtracting the intersection once fixes it.

> [!check]- Answer & Why  
> An item in both sets is counted once in each size, so it is counted twice in the sum, although the union holds it only once. Subtracting the intersection removes one of the two counts for each such item. Subtracting it twice would remove those items entirely.

> [!question] 2. Discrimination  
> Using the 12 tickets, list and count both filters, and say in words how they differ: $(A \cap B)^c$ and $A^c \cap B^c$.

> [!check]- Answer & Why  
> $(A \cap B)^c$ means "not both": $\{1,2,4,5,6,7,9,10,11,12\}$, size **10**. Only tickets 3 and 8 are removed.  
> $A^c \cap B^c$ means "not urgent and not database", or neither: $\{1,4,7,10,12\}$, size **5**.  
> Ticket 2 shows the difference: it is not *both*, but it is still urgent. Where the NOT sits changes the filter.

> [!question] 3. Novel transfer: build from a rule  
> $U$ is the whole numbers 1 to 15. $C$ is the numbers that are at least 10. $D$ is the even numbers.  
> List and count $C \cap D$, $C \cap D^c$ and $(C \cup D)^c$.

> [!check]- Answer & Why  
> $C = \{10,11,12,13,14,15\}$ and $D = \{2,4,6,8,10,12,14\}$.
>
> - $C \cap D = \{10,12,14\}$, size **3**, because these pass both rules.
> - $C \cap D^c = \{11,13,15\}$, size **3**, because these are at least 10 and not even.
> - $(C \cup D)^c = \{1,3,5,7,9\}$, size **5**, because these pass neither rule.
>
> Check: the union has $6 + 7 - 3 = 10$ members, and $15 - 10 = 5$.

> [!question] 4. Novel transfer: counts only  
> A club has 60 members. 35 attend on Monday, 28 attend on Thursday, and 9 attend on neither day. How many attend both days? How many attend Monday only?

> [!check]- Answer & Why  
> Members attending at least one day: $60 - 9 = 51$.  
> Let $x$ be the number attending both. Then $51 = 35 + 28 - x$, so $x = 63 - 51 = $ **12**.  
> Monday only: $35 - 12 = $ **23**.  
> Check all four regions: $23 + 12 + 16 + 9 = 60$, where $16 = 28 - 12$ is Thursday only. The universe of 60 is what lets "neither" become a union count.

> [!question] 5. Spiral link: out of what?  
> For the tickets, find (a) the proportion of **all** tickets that are urgent and database, and (b) the proportion of **urgent** tickets that are database.

> [!check]- Answer & Why  
> (a) $2/12 = 1/6 \approx 16.7\%$. (b) $2/5 = 40\%$.  
> The part is the same two tickets in both. The reference whole changes from all 12 tickets to the 5 urgent ones, so the proportion changes.

### Retention Anchors

**Primitives**

- **Universe:** the declared pool of items.
- **Member:** an item that is in a set, counted once.
- **OR** ($\cup$): at least one. **AND** ($\cap$): both. **NOT** ($^c$): in the universe but outside the set.

**Causal edges**

- Each item gets one in-or-out answer → a union never lists it twice.
- Adding two sizes counts the overlap twice → subtract the overlap once.
- NOT means "the rest of the universe" → no universe, no fixed complement.

**Refuted misconceptions**

- ~~"Or" excludes items in both.~~ It includes them.
- ~~Union size is always the two sizes added.~~ Only when there is no overlap.

**Next:** in ch00.it06 you write your first loop from a blank file.

## Your First Trial Loop From a Blank File

## Your First Trial Loop From a Blank File

### Advance Organizer

**Goal:** starting from an empty file, write a program that makes a random draw many times, counts how often something happens, and divides. You will also predict roughly what it prints **before** you run it.

**What you bring:**

- A proportion is a part divided by a reference whole, so always ask "out of what?"
- You can read short Python one line at a time.
- You can run a Python script and read what it prints.

**When this procedure applies:** you want an *estimate* of how often a yes/no condition is true for something the computer can draw, such as "a die shows 6."

**Three new ideas:**

| Idea | Plain meaning |
| --- | --- |
| **Pseudo-random draw** | A number the computer produces by a fixed internal method that is designed to behave like chance. "Pseudo" means "not truly." |
| **Repeated-trial loop with a condition** | Lines that run again and again. Each pass (one **trial**) makes a draw and asks a yes/no question about it. |
| **Success counter divided by trials** | The number of "yes" passes divided by the total number of passes. "Success" only means "the thing I am counting happened." |

> [!question] Entry Prediction  
> `random.randint(1, 6)` hands back one whole number from 1 to 6. Before reading on, write down what you think this program can print.
>
> 
>
```python
import random

roll = random.randint(1, 6)
sixes = 0
for i in range(10000):          # repeat the indented lines 10,000 times
    if roll == 6:               # is the stored number equal to 6?
        sixes = sixes + 1
print(sixes / 10000)
```

> [!check]- Answer & Why  
> It can print only **1.0** or **0.0**, never something like 0.167.
>
> The draw sits *above* the loop, so it happens once. The name `roll` stores that one number. The loop then looks at the same stored number 10,000 times. If it is a 6, every pass counts (10000 / 10000). If not, no pass counts (0 / 10000).
>
> **Misconception to drop:** "one draw written before the loop gives a new value on every pass." A new value appears only when the `randint` line *runs again*.

### Conceptual Why + Worked Example

**Question:** how often does a die roll come up 6? We build the answer with 1 roll, then 10, then 10,000.

#### Stage 1: one roll

```python
import random                  # load Python's random-number toolbox

roll = random.randint(1, 6)    # draw once and store the result in roll
print(roll)
```

- `=` means "store the right side under the name on the left." It is not an equation to solve.
- `randint(1, 6)` can return 1 **and** 6, so both ends are included.
- Run it a few times. You will normally see the number change from run to run.

**Predict before simulating.** `randint` is built so that none of these numbers is favored. It can hand back six numbers, and one of them is 6. So sixes should make up *about* 1 part in 6, or $1/6 \approx 0.167$.

This shortcut depends on that "no number favored" property. Do not assume it for every situation.

#### Stage 2: ten rolls

One roll cannot tell you *how often*. You need repetition and a running count. You have met this shape before: $\Sigma$ as an accumulator loop. Here each pass adds 1 or adds nothing.

| Piece you will type | What it does |
| --- | --- |
| `for i in range(10):` | Runs the indented block 10 times (`i` numbers the passes 0 to 9) |
| Indentation (4 spaces) | Marks which lines belong to the loop or to the `if` |
| `if roll == 6:` | Runs the lines under it only when the answer is yes |
| `==` | Asks "are these equal?" (a single `=` stores) |
| `sixes = sixes + 1` | Takes the old count, adds 1, stores it back |

The structure of the whole program (diamonds are yes/no decisions):

```mermaid
flowchart TD
    A["BEFORE: import, set trials, set sixes to 0"] --> B{"Any passes left?"}
    B -- yes --> C["INSIDE: draw a new roll"]
    C --> D{"Is roll equal to 6?"}
    D -- yes --> E["Add 1 to sixes"]
    D -- no --> B
    E --> B
    B -- no --> F["AFTER: print sixes divided by trials"]
```

The complete program, with the reason for each line:

```python
import random

trials = 10                        # name it once, so loop and divisor agree
sixes = 0                          # BEFORE the loop: start counting once
for i in range(trials):
    roll = random.randint(1, 6)    # INSIDE: a fresh draw on every pass
    if roll == 6:                  # test this pass's draw
        sixes = sixes + 1          # count it only if the test says yes
print(sixes / trials)              # AFTER: successes out of all passes
```

A **trace** is a pass-by-pass record of what the program holds. Here is one run:

| Pass | `roll` | Is it 6? | `sixes` after the pass |
| --- | --- | --- | --- |
| 1 | 6 | yes | 1 |
| 2 | 1 | no | 1 |
| 3 | 6 | yes | 2 |
| 4 | 6 | yes | 3 |
| 5 | 3 | no | 3 |
| 6 | 5 | no | 3 |
| 7 | 1 | no | 3 |
| 8 | 2 | no | 3 |
| 9 | 2 | no | 3 |
| 10 | 1 | no | 3 |

The program prints `0.3`. Out of what? Out of all **10 passes**, not out of the 6 faces and not out of the 7 non-sixes.

#### Stage 3: ten thousand rolls

Change one line to `trials = 10000`. The loop and the divisor both follow it. Six actual runs at each size printed:

| Trials per run | Outputs from six separate runs |
| --- | --- |
| 10 | 0.0, 0.0, 0.1, 0.1, 0.2, 0.3 |
| 10,000 | 0.1652, 0.167, 0.1649, 0.1662, 0.166, 0.1665 |

Your numbers will differ. In these runs, the small size swung widely and the large size stayed near 0.167.

**Misconception to drop:** "a simulation gives the exact chance." Look at what is even possible:

- With 10 trials the output can only be 0.0, 0.1, 0.2 and so on. It *cannot* equal $1/6$.
- With 10,000 trials, printing exactly $1/6$ would need $10000/6 \approx 1666.67$ sixes. A count is a whole number, so this cannot happen either.

A simulation gives an **estimate** that varies from run to run. The value $1/6$ came from reasoning about the tool, not from the program.

#### The general recipe

$$
\text{estimate} = \frac{\text{passes where the condition was true}}{\text{total passes}}
$$

| Where | What goes there | How often it runs |
| --- | --- | --- |
| **Before** the loop | `import`, `trials`, counter set to 0 | Once |
| **Inside** the loop | draw, then test | Every pass |
| Inside the `if` | add 1 to the counter | Only on "yes" passes |
| **After** the loop | divide and print | Once |

### Faded Example

> [!question] Fill the four blanks  
> **Task:** estimate how often a die roll is **at least 5**, using 10,000 trials.
>
> First predict the rough output. Then fill the blanks and say why each one goes there.
>
> 
>
```python
import random

trials = 10000
wins = ____                      # blank 1
for i in range(trials):
    roll = ____                  # blank 2
    if ____:                     # blank 3
        wins = wins + 1
print(wins / ____)               # blank 4
```

> [!check]- Answer & Why  
> **Prediction:** "at least 5" means 5 or 6. That is 2 of the 6 numbers, so about $2/6 \approx 0.333$. A run should usually land within about 0.015 of that.
>
> 1. `0`: nothing has been counted before the first pass.
> 2. `random.randint(1, 6)`: it is inside the loop, so each pass gets a new draw.
> 3. `roll >= 5`: `>=` means "greater than or equal to," so 5 is included. `roll > 5` would count only 6 and print about 0.167.
> 4. `trials`: the reference whole is every pass made, including the "no" passes.
>
> Five actual runs printed 0.3278, 0.3332, 0.3364, 0.3368 and 0.33.

### Boundary Conditions & Failure Modes

Most of these mistakes produce **no error message**. Python runs the program and prints a wrong number, which is why you predict first. The examples below change the "how often is it 6?" program.

| Mistake | What you see (10,000 passes) | Why |
| --- | --- | --- |
| `sixes = 0` placed **inside** the loop | 0.0 or 0.0001 | Every pass wipes the count, so only the last pass survives |
| Loop runs 1,000 times but you divide by 10,000 | About 0.0167, ten times too small | The divisor is not the number of passes |
| Draw placed **before** the loop | 0.0 or 1.0 | One draw is reused |
| `print` indented inside the loop | A flood of 10,000 lines | It runs every pass instead of once |
| `randint(0, 6)` | About 0.143 | Seven numbers are possible, so you simulated a different die |
| `//` used in place of `/` | 0 | `//` throws away the decimal part |

One trap deserves attention: `randint(1, 6)` **includes** 6, while `range(6)` **stops before** 6 (it gives 0 to 5).

**Limits of the method, even with correct code:**

- It estimates and does not give an exact value.
- A printed `0.0` does not show that something is impossible. A rare thing can simply fail to appear, especially with few trials.
- It describes the draw you coded. A damaged physical die that favors some face is not described by `randint(1, 6)`.

### Exit Check (Unassisted Problem & Transfer)

Close the examples above. Work from an empty file.

> [!question] A. Write it from blank  
> A 20-sided die shows a whole number from 1 to 20, with no number favored. Write a program that estimates how often the roll is **strictly more than 15**, using 10,000 trials.
>
> Write your predicted output on paper **before** running it. Then run it twice.

> [!check]- Answer & Why
>
> 
>
```python
import random

trials = 10000
successes = 0
for i in range(trials):
    roll = random.randint(1, 20)
    if roll > 15:
        successes = successes + 1
print(successes / trials)
```
>
> **Prediction:** "strictly more than 15" means 16, 17, 18, 19 or 20. That is 5 of 20 numbers, or 0.25. A run should usually land within about 0.015 of it.
>
> **Check your structure:** the counter is set before the loop, the draw and test are inside it, and the print is after it. Using `>= 16` is also correct. Using `>= 15` counts six numbers and lands near 0.30.

> [!question] B. New setting: repair a broken inspection program  
> A factory model gives each item a whole number from 1 to 100, with no number favored. An item is faulty if its number is **at most 3**. A coworker wants to estimate how often items are faulty.
>
> 
>
```python
import random

draw = random.randint(1, 100)
for i in range(500):
    bad = 0
    if draw <= 3:
        bad = bad + 1
print(bad / 1000)
```
>
> 1. List every value this can print.
> 2. Name every fault.
> 3. Repair it to use 10,000 items and predict the rough output.

> [!check]- Answer & Why  
> **1.** Only `0.001` or `0.0`. The single draw is either faulty or not. The counter is reset on every pass, so it ends at 1 or 0, and that is divided by 1,000.
>
> **2.** There are three faults:
>
> - The draw is before the loop, so all 500 "items" are the same item.
> - `bad = 0` is inside the loop, so earlier counts are erased.
> - The divisor is 1,000 but the loop makes 500 passes.
>
> **3.**
>
> 
>
```python
import random

trials = 10000
bad = 0
for i in range(trials):
    draw = random.randint(1, 100)
    if draw <= 3:
        bad = bad + 1
print(bad / trials)
```
>
> The faulty numbers are 1, 2 and 3, which is 3 of 100, so expect about 0.03, usually between 0.025 and 0.035. "Success" here counts a bad thing, and the method is unchanged.

> [!question] C. Explain a disagreement  
> Two classmates run the same correct program from part A. One gets 0.2539 and the other 0.2446. Is at least one of them wrong?

> [!check]- Answer & Why  
> No. Each run makes its own draws, so the counts differ. Both are reasonable estimates of 0.25. A result such as 0.80 would be a reason to look for a bug or a wrong prediction.

**You have passed this unit** if you wrote A without looking back, predicted before running, and found all three faults in B.

### Retention Anchors

**Decision trigger:** "How often does this happen?" for something you can draw → loop, draw, test, count, divide.

**Invariants (must always hold):**

- The counter starts at 0 **once**, before the loop.
- A new draw happens **inside** every pass.
- The counter goes up by at most 1 per pass.
- The divisor equals the number of passes, so the result is between 0 and 1.

**Error traps:**

| If you see | Suspect |
| --- | --- |
| Only 0.0 or 1.0 | Draw outside the loop |
| A value near 0 that should not be | Counter reset inside the loop, or `//` |
| A result above 1, or off by a factor like 10 | Divisor differs from the number of passes |
| A result somewhat off your prediction, run after run | Wrong draw range, wrong comparison, or a wrong prediction |

**One sentence to keep:** *Set up once, draw and test every time, divide once, and treat the answer as an estimate.*

## Trial Functions, Tallies and Seeds

## Trial Functions, Tallies and Seeds

### Advance Organizer

**Goal.** By the end you can do four things without help:

1. Write a function that performs one trial and hands back its result.
2. Count how often each result appears.
3. Turn those counts into proportions that add to 1.
4. Repeat a run exactly.

**Refresher (ch00.it06).** Your first trial loop made a pseudo-random draw many times, added 1 to a success counter when a condition held, and divided that counter by the number of trials.

**When to use this procedure.** Your earlier loop answered one yes-or-no question, such as "did I roll a six?". Use a **tally** when you want a count for *every* possible result from the same run.

> [!question] Entry Prediction  
> A script rolls a simulated die 6,000 times. The die generator has no preference for any face.
>
> 1. Will each face appear exactly 1,000 times?
> 2. If you add a line that makes the run repeatable, will the counts be closer to 1,000?
>
> Write down both guesses and a reason for each.

> [!check]- Answer & Why
>
> 1. **Almost certainly not.** "No preference" describes how each roll is made. It does not force the totals to come out even, and no roll adjusts itself to make up for earlier ones.
> 2. **No.** Making a run repeatable means you get the *same* counts again. It does not move those counts toward 1,000.
>
> You will see both in real output below.

### Conceptual Why + Worked Example

#### Start with 12 rolls, by hand

Here are the first 12 rolls from the program you are about to build:

`3, 2, 4, 6, 1, 1, 5, 1, 3, 5, 1, 5`

A **tally** is one counter for each possible result. Read the rolls from left to right, and for each one add 1 to the matching counter.

| Face | 1 | 2 | 3 | 4 | 5 | 6 | Total |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Count | 4 | 1 | 2 | 1 | 3 | 1 | 12 |
| Proportion | 4/12 | 1/12 | 2/12 | 1/12 | 3/12 | 1/12 | 12/12 = 1 |

Face 1 appeared four times and face 2 only once, although the generator favors neither.

**Why the proportions add to 1.** Each roll adds exactly 1 to exactly one counter. So the counts add to the number of rolls, $n$. Dividing every count by $n$ gives proportions that add to $n/n = 1$.

#### Three new tools

**1. One-trial function.** In Python, `def` creates a named block of steps. `return` hands a value back to the line that asked for it. Our function does one trial and returns its result (also called its *outcome*).

```python
def roll_die():
    return random.randint(1, 6)   # a whole number from 1 to 6
```

This differs from the $f(x)$ you know from math, where the same input gives the same output. `roll_die()` takes no input and can return a different value each time you call it.

**2. Dictionary tally.** A Python **dictionary** is like a two-column table. The left column holds labels, called **keys**. The right column holds a **value** for each key. Here the key is a face and the value is its count.

```python
tally = {1: 0, 2: 0, 3: 0, 4: 0, 5: 0, 6: 0}   # every counter starts at 0
tally[3] = tally[3] + 1                         # "add 1 to the count for face 3"
```

**3. Random seed.** A pseudo-random generator follows a fixed recipe that only looks patternless. A **seed** is a number that sets where the recipe starts. The same start gives the same sequence of draws.

#### How the pieces connect

```mermaid
flowchart LR
    S["random.seed(7)<br/>runs once"] --> G["Generator<br/>follows a fixed recipe"]
    G --> F["roll_die()<br/>returns one face"]
    F --> T["Add 1 to tally[face]"]
    T -->|"more rolls left"| F
    T -->|"all 6,000 done"| P["Each count / 6000"]
```

#### The complete program

```python
import random

def roll_die():                        # one trial
    return random.randint(1, 6)        # return, so the loop can use the value

random.seed(7)                         # once, before any draws
tally = {1: 0, 2: 0, 3: 0, 4: 0, 5: 0, 6: 0}   # outside the loop, so counts build up

for i in range(6000):                  # repeat 6,000 times
    face = roll_die()                  # store the result of this one roll
    tally[face] = tally[face] + 1      # count it under its own label

print(tally)
for face in tally:                     # visit each key in turn
    print(face, tally[face] / 6000)    # part over the whole run
```

The line `face = roll_die()` matters. It stores one roll so that both uses of `face` on the next line refer to the same result.

#### Read the output

These numbers come from running the program on Python 3.13. Proportions are rounded to four places.

| Face | 1 | 2 | 3 | 4 | 5 | 6 | Total |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Count | 1038 | 1020 | 1000 | 969 | 953 | 1020 | 6000 |
| Proportion | 0.1730 | 0.1700 | 0.1667 | 0.1615 | 0.1588 | 0.1700 | 1.0000 |

**Check the total first.** The counts add to 6,000, so every roll was counted once.

**Misconception: "A fair generator gives every face the same count."** It does not. These counts run from 953 to 1,038. Unequal counts alone do not show that the generator or your code is broken.

#### What the seed does and does not do

Run the program again with seed 7 and you get the same six counts. Change only the seed and you get a different run:

| Seed | Count of face 1 | Proportion | Distance from an even split (1,000) |
| --- | --- | --- | --- |
| 7 | 1038 | 0.1730 | 38 |
| 8 | 988 | 0.1647 | 12 |
| 9 | 1040 | 0.1733 | 40 |
| 10 | 970 | 0.1617 | 30 |

**Misconception: "Fixing the seed makes the estimate more accurate."** Seed 7 misses the even split by 38 *every time you run it*. Repeating it reproduces the miss. A seed helps you debug and lets someone else check your work. It adds no trials and gives the generator no extra fairness.

Seed 8 happened to land closer for face 1. That does not make 8 a better seed. Trying seeds until you like the answer is choosing your result.

### Faded Example

Now flip a coin 2,000 times with seed 12.

> [!question] Fill blanks A to E
>
> 
>
```python
import random

def flip_coin():
    if random.randint(0, 1) == 1:
        ____A____              # hand back the text "heads"
    return "tails"

____B____                      # make the run repeatable with seed 12
tally = ____C____              # one counter per side

for i in range(2000):
    side = flip_coin()
    ____D____                  # count this flip

for side in tally:
    print(side, ____E____)     # proportion
```
>
> Before opening the key, state what the two counts must add to.

> [!check]- Answer & Why
>
> - **A:** `return "heads"`. `print` would only show the word. The loop needs the value handed back.
> - **B:** `random.seed(12)`. It goes once, before the first draw.
> - **C:** `{"heads": 0, "tails": 0}`. The keys must match the returned text exactly, including lowercase letters.
> - **D:** `tally[side] = tally[side] + 1`. It adds to the counter for this flip's result.
> - **E:** `tally[side] / 2000`. The reference whole is all 2,000 flips.
>
> The counts must add to 2,000. On Python 3.13 the run gives 1,005 heads and 995 tails, so the proportions are 0.5025 and 0.4975, which add to 1.

> [!question] One more step  
> Seed 13 gives 999 heads and 1,001 tails. A classmate says, "Use seed 13. It is more accurate." What is wrong with this?

> [!check]- Answer & Why  
> Seed 13 produced one run that happened to land nearer an even split. Picking it *after seeing the result* uses the answer you expected to decide which run to report. In a problem where you do not know the answer, you could not make that choice at all.

### Boundary Conditions & Failure Modes

The rule "proportions add to 1" needs three things: each trial returns **one** result, **every** result is counted, and you divide by the **total number of trials**.

| What goes wrong | What you see | Why | Fix |
| --- | --- | --- | --- |
| Function uses `print` instead of `return` | `KeyError: None` | With nothing returned, Python supplies `None`, which is not a key | Use `return` |
| A possible result has no key | `KeyError` naming that result | There is no counter to add to | List every possible result |
| Code skips results that have no key | Proportions add to less than 1 | Some trials were never counted | Add the missing key |
| Tally created inside the loop | Counts add to 1 | Every pass resets the counters | Create it before the loop |
| `random.seed(7)` inside `roll_die` | All 6,000 rolls are 3 | The recipe restarts before every draw | Seed once, outside |

For the third row, suppose the seed 7 run skipped all sixes. Only 4,980 rolls would be counted, and $4980/6000 = 0.83$.

#### Limits of "same seed, same run"

- **Same order of draws is required.** One extra `roll_die()` call before the loop shifts the sequence. With seed 7, the counts for faces 2 and 3 then become 1,021 and 999.
- **Versions can matter.** Python does not promise that `randint` gives the same seeded sequence in every version. Record the Python version along with the seed.
- **Decimals can be slightly inexact.** A computer may show a total such as `0.9999999999999999`. Check that the whole-number counts add to the number of trials, which is an exact test.

### Exit Check (Unassisted Problem & Transfer)

Close the examples above before you start.

> [!question] Unassisted problem: a four-way spinner  
> A spinner has no preference among north, east, south and west. From a blank file, simulate 8,000 spins with seed 31. Include:
>
> 1. A one-trial function that returns the direction.
> 2. A dictionary tally.
> 3. The four proportions.
> 4. A check that no spin was lost.
>
> Then explain how you would show that your run is repeatable.

> [!check]- Answer & Why
>
> 
>
```python
import random

def spin():
    number = random.randint(1, 4)
    if number == 1:
        return "north"
    if number == 2:
        return "east"
    if number == 3:
        return "south"
    return "west"

random.seed(31)
tally = {"north": 0, "east": 0, "south": 0, "west": 0}

for i in range(8000):
    direction = spin()
    tally[direction] = tally[direction] + 1

total = 0
for direction in tally:
    total = total + tally[direction]
    print(direction, tally[direction], tally[direction] / 8000)
print("counted:", total)
```
>
| Direction | north | east | south | west | Total |
| --- | --- | --- | --- | --- | --- |
| Count | 1946 | 1960 | 2021 | 2073 | 8000 |
| Proportion | 0.243250 | 0.245000 | 0.252625 | 0.259125 | 1 |
>
> - **Repeatable:** run the script twice and compare all four counts. They should match.
> - **Unequal counts:** an exact split would be 2,000 each, and lacking preference does not force that.
> - **Different numbers:** a correct program that turns draws into directions another way can give other counts. Judge it by its structure, a total of 8,000, and identical results on a second run.

> [!question] Transfer: check a friend's report  
> A friend simulates 500 deliveries. The function can return `"on time"`, `"late"` or `"cancelled"`. The report shows only this tally: `{"on time": 371, "late": 104}`. The friend writes: "I ran it ten times with seed 5 and got the same numbers, so they are confirmed accurate."
>
> 1. Find both proportions and their sum. What happened?
> 2. Judge the friend's claim.

> [!check]- Answer & Why
>
> 1. $371/500 = 0.742$ and $104/500 = 0.208$, for a sum of $0.95$. The counts total 475, so **25 deliveries are missing**. A likely cause is that the code skipped `"cancelled"` because it had no key, but you need to read the code to confirm this. Add the key and rerun.
> 2. **The claim is wrong.** Ten runs with one seed are the same run shown ten times. They show that the program is repeatable. They say nothing about whether its numbers are close to what happens with real deliveries, or even whether the code is correct. Here the same error repeated all ten times.

### Retention Anchors

**Decision triggers**

| When you need to... | Do this |
| --- | --- |
| Describe one trial | Write a function that uses `return` |
| Count every kind of result | Use a dictionary with one key per result |
| Compare counts with the whole | Divide each by the total number of trials |
| Debug or let someone check a run | Set one seed, once, before any draws |

**Invariants (things that must stay true)**

- One trial adds exactly 1 to exactly one counter.
- The counts add to the number of trials.
- The proportions add to 1, apart from tiny decimal error.

**Error traps**

- **Repeatable is not the same as accurate.**
- **No preference is not the same as equal counts.**
- **Printing a value is not the same as returning it.**

## Histograms and Area: Our Stand-In for Calculus

## Histograms and Area: Our Stand-In for Calculus

### Advance Organizer

**Where you are.** You can already state a proportion as part over a reference whole (ch00.it01: always ask "out of what?"). You can also run a trial function many times and tally what it returns, using a seed to make the run repeatable (ch00.it07).

**The problem.** Suppose you time how long a server takes to answer requests. You get values such as 0.63 s, 1.22 s and 0.31 s, and almost none repeat exactly. A tally of exact values would be a long list of ones.

**The fix.** Group nearby values into ranges, then draw one bar per range. In this unit, the **area** of a bar, not just its height, will stand for a proportion.

**Why "stand-in for calculus".** Calculus is a branch of mathematics that can find areas under curved lines. You do not need it here. Rectangles and triangles are enough.

```mermaid
flowchart LR
    A["Raw values"] --> B["Choose bin edges"]
    B --> C["Count values in each bin"]
    C --> D["Divide by total count: proportion"]
    D --> E["Divide by bin width: bar height"]
    E --> F["Width × height = proportion again"]
```

**New words**

| Word | Plain meaning |
| --- | --- |
| **Bin** | One range of values on the number line, such as "from 0 s up to 0.5 s" |
| **Edge** | A number where a bin starts or stops |
| **Width** | Right edge minus left edge |
| **Histogram** | A chart with one bar per bin, where neighbouring bars sit on a shared number line |

> [!question] Entry Prediction  
> A histogram of response times has exactly two bars.
>
> - Bar A covers 0 s to 0.5 s and has height 0.8.
> - Bar B covers 0.5 s to 2 s and has height 0.4.
>
> Which bar holds the larger share of the responses? Commit to an answer and a reason before reading on.

> [!check]- Answer & Why  
> **Bar B.** A's area is $0.5 \times 0.8 = 0.4$. B's area is $1.5 \times 0.4 = 0.6$.
>
> A is twice as tall, but B is three times as wide. In a histogram built the way this unit builds it, the share is the area.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: bin 20 response times by hand

Here are 20 response times in seconds:

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| 0.63 | 1.22 | 0.31 | 0.94 | 0.55 |
| 1.63 | 0.18 | 1.00 | 0.71 | 1.37 |
| 0.47 | 1.09 | 0.50 | 1.88 | 0.82 |
| 0.66 | 1.04 | 0.42 | 1.15 | 0.58 |

**Step 1: choose the edges.** Use 0, 0.5, 1.0, 1.5 and 2.0.  
*Why:* these cover every value, so none gets left out.

**Step 2: fix a rule for edges.** A bin includes its left edge and excludes its right edge. So 0.50 goes in "at least 0.5 and strictly less than 1.0", and 1.00 goes in the next bin.  
*Why:* each value must be counted exactly once.

**Step 3: count, then divide by 20.**  
*Why:* a count depends on how much data you have. A proportion says what share of the 20 it is.

**Step 4: set height = proportion ÷ width.**  
*Why:* we want width × height to give the proportion back.

| Bin (s) | Count | Proportion | Width | Height | Area check |
| --- | --- | --- | --- | --- | --- |
| 0 to 0.5 | 4 | 0.20 | 0.5 | 0.4 | $0.5 \times 0.4 = 0.20$ |
| 0.5 to 1.0 | 8 | 0.40 | 0.5 | 0.8 | $0.5 \times 0.8 = 0.40$ |
| 1.0 to 1.5 | 6 | 0.30 | 0.5 | 0.6 | $0.5 \times 0.6 = 0.30$ |
| 1.5 to 2.0 | 2 | 0.10 | 0.5 | 0.2 | $0.5 \times 0.2 = 0.10$ |
| **Total** | 20 | 1.00 |  |  | **1.00** |

The height is measured in **proportion per second**: how much share there is for each second of width.

**Reading a range.** What proportion is at least 0.5 s and strictly less than 1.5 s? Add the two bar areas: $0.40 + 0.30 = 0.70$.

#### Representational: same data, narrower bins

Now halve every width to 0.25 s and recount the same 20 values.

| Bin (s) | Count | Proportion | Height = proportion ÷ 0.25 |
| --- | --- | --- | --- |
| 0 to 0.25 | 1 | 0.05 | 0.2 |
| 0.25 to 0.5 | 3 | 0.15 | 0.6 |
| 0.5 to 0.75 | 6 | 0.30 | 1.2 |
| 0.75 to 1.0 | 2 | 0.10 | 0.4 |
| 1.0 to 1.25 | 5 | 0.25 | 1.0 |
| 1.25 to 1.5 | 1 | 0.05 | 0.2 |
| 1.5 to 1.75 | 1 | 0.05 | 0.2 |
| 1.75 to 2.0 | 1 | 0.05 | 0.2 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 230" width="100%" role="img" font-family="sans-serif" font-size="12" fill="currentColor">  
<title>Same 20 response times with wide and narrow bins (svg_diagram)</title>  
<text x="160" y="18" text-anchor="middle">Width 0.5 s, total area 1</text>  
<text x="480" y="18" text-anchor="middle">Width 0.25 s, total area 1</text>  
<g fill="currentColor" fill-opacity="0.2" stroke="currentColor">  
<rect x="40" y="140" width="60" height="40" />  
<rect x="100" y="100" width="60" height="80" />  
<rect x="160" y="120" width="60" height="60" />  
<rect x="220" y="160" width="60" height="20" />  
<rect x="360" y="160" width="30" height="20" />  
<rect x="390" y="120" width="30" height="60" />  
<rect x="420" y="60" width="30" height="120" />  
<rect x="450" y="140" width="30" height="40" />  
<rect x="480" y="80" width="30" height="100" />  
<rect x="510" y="160" width="30" height="20" />  
<rect x="540" y="160" width="30" height="20" />  
<rect x="570" y="160" width="30" height="20" />  
</g>  
<path d="M40 40V180H280M360 40V180H600" fill="none" stroke="currentColor" />  
<g text-anchor="end">  
<text x="35" y="144">0.4</text><text x="35" y="104">0.8</text><text x="35" y="64">1.2</text>  
<text x="355" y="144">0.4</text><text x="355" y="104">0.8</text><text x="355" y="64">1.2</text>  
</g>  
<g text-anchor="middle">  
<text x="40" y="196">0</text><text x="100" y="196">0.5</text><text x="160" y="196">1.0</text><text x="220" y="196">1.5</text><text x="280" y="196">2.0</text>  
<text x="360" y="196">0</text><text x="420" y="196">0.5</text><text x="480" y="196">1.0</text><text x="540" y="196">1.5</text><text x="600" y="196">2.0</text>  
<text x="320" y="220">response time (s); height is proportion per second</text>  
</g>  
</svg>

**Figure 1 (svg_diagram).** The narrow bars show more detail, but each chart has total area 1.

#### Faded example: you fill the gaps

> [!question] Complete the table  
> Forty page-load times were binned with **unequal** widths.
>
| Bin (s) | Count | Proportion | Width | Height |
| --- | --- | --- | --- | --- |
| 0 to 1 | 8 | 0.20 | 1 | 0.20 |
| 1 to 1.5 | 12 | ? | ? | ? |
| 1.5 to 4 | 20 | ? | ? | ? |
>
> Then check the total area.

> [!check]- Answer & Why
>
> - **1 to 1.5:** proportion $12/40 = 0.30$, width 0.5, height $0.30 / 0.5 = 0.60$.
> - **1.5 to 4:** proportion $20/40 = 0.50$, width 2.5, height $0.50 / 2.5 = 0.20$.
> - **Total area:** $0.20 + 0.30 + 0.50 = 1$.
>
> *Why:* dividing by width spreads each bar's share across its own range. The last bin holds half the data but is low because it is wide.

#### Thousands of values: the provided plotting script

A histogram can also be drawn by **matplotlib**, a collection of ready-made Python plotting code (install it with `pip install matplotlib`).

Our pretend server works in two stages, and each stage takes a pseudo-random time between 0 and 1 s.

```python
import random
import matplotlib.pyplot as plt   # ready-made plotting code

random.seed(8)                    # same draws on every run
HOW_MANY = 10000
NUMBER_OF_BINS = 8                # later, try 4 and 40

def response_time():
    return random.random() + random.random()   # stage 1 + stage 2

times = []                        # empty list to collect values
fast = 0                          # success counter
for i in range(HOW_MANY):
    t = response_time()
    times.append(t)               # add t to the end of the list
    if t < 0.5:
        fast = fast + 1

width = 2 / NUMBER_OF_BINS
edges = []
for i in range(NUMBER_OF_BINS + 1):
    edges.append(i * width)

# density=True makes each height = proportion / width
# the _ is a returned item we do not use
heights, edges, _ = plt.hist(times, bins=edges, density=True, edgecolor="black")

total_area = 0                    # Σ as an accumulator
for i in range(NUMBER_OF_BINS):
    total_area = total_area + heights[i] * width

print("total area:", round(total_area, 6))
print("proportion below 0.5 s:", fast / HOW_MANY)
plt.xlabel("response time (s)")
plt.ylabel("proportion per second")
plt.show()
```

Run it with 8 bins, then 40. The total area prints as 1.0 both times. The bars roughly trace a **triangle**: low at 0, highest at 1, low again at 2.

#### Triangle area

A triangle with the same base and height as a rectangle covers half of it:

$$
\text{triangle area} = \tfrac{1}{2} \times \text{base} \times \text{height}
$$

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 380 185" width="70%" role="img" font-family="sans-serif" font-size="12" fill="currentColor">  
<title>Triangle as half of its surrounding rectangle (svg_diagram)</title>  
<rect x="40" y="30" width="300" height="120" fill="none" stroke="currentColor" stroke-dasharray="5 4" />  
<path d="M40 150L190 30L340 150Z" fill="currentColor" fill-opacity="0.1" stroke="currentColor" />  
<path d="M40 150L115 90V150Z" fill="currentColor" fill-opacity="0.35" stroke="currentColor" />  
<path d="M190 30V150" stroke="currentColor" stroke-dasharray="2 3" />  
<g text-anchor="middle">  
<text x="40" y="168">0</text><text x="115" y="168">0.5</text><text x="190" y="168">1</text><text x="340" y="168">2</text>  
<text x="190" y="20">height 1</text>  
<text x="92" y="142">0.125</text>  
</g>  
</svg>

**Figure 2 (svg_diagram).** Each half of the dashed rectangle, left and right of the middle line, is cut corner to corner by one side of the triangle.

**Worked example.**

1. **Total:** $\tfrac{1}{2} \times 2 \times 1 = 1$. The whole shape stands for all the values.
2. **Height at 0.5:** the line climbs steadily from 0 to 1, so halfway along it is at height 0.5.
3. **Proportion below 0.5:** $\tfrac{1}{2} \times 0.5 \times 0.5 = 0.125$.

The script's printed proportion should be close to 0.125. The triangle is a clean outline; the 10,000 draws follow it only approximately.

> [!question] Faded step  
> Using the same triangle, what proportion lies between 0.5 s and 1.5 s?

> [!check]- Answer & Why  
> **0.75.** The small triangle above 1.5 mirrors the one below 0.5, so each has area 0.125. Then $1 - 0.125 - 0.125 = 0.75$.
>
> *Why:* the total area is 1, so the middle is whatever the two ends do not cover.

#### Abstract: the invariant rule

$$
\text{height} = \frac{\text{proportion in bin}}{\text{width}} \qquad \text{area} = \text{width} \times \text{height} = \text{proportion in bin}
$$

$$
\text{sum of all bar areas} = 1
$$

"Invariant" means it stays true however you choose the bins, **provided the bins cover every value once**.

### First-Principles Mechanism & Misconceptions

#### Why area works

A rectangle's area is width × height, the same product as in your unit-square picture. We chose height = proportion ÷ width, so:

$$
\text{width} \times \frac{\text{proportion}}{\text{width}} = \text{proportion}
$$

Every value lands in exactly one bin. The counts therefore add to the total count, and the proportions add to 1.

#### Misconception 1: "The tallest bar always holds the largest share"

> [!question] Predict  
> The same 20 response times are re-binned:
>
| Bin (s) | Height |
| --- | --- |
| 0 to 0.5 | 0.4 |
| 0.5 to 0.75 | 1.2 |
| 0.75 to 2.0 | 0.4 |
>
> Which bin holds the most values?

> [!check]- Answer & Why  
> **Refute:** the areas are $0.5 \times 0.4 = 0.20$, $0.25 \times 1.2 = 0.30$ and $1.25 \times 0.4 = 0.50$. The bin from 0.75 to 2.0 holds the most (10 of 20), although the middle bar is three times as tall.
>
> **Repair:** height tells you how **crowded** a range is, per second. Share is crowding × width. Comparing heights alone compares shares only when widths are equal.

#### Misconception 2: "Changing the bin width changes the total proportion"

> [!question] Predict  
> You go from 4 bins to 8 bins on the same 20 values. Does the total area double, halve or stay the same?

> [!check]- Answer & Why  
> **It stays at 1.**
>
> **Refute:** the first two narrow bars have areas $0.05 + 0.15 = 0.20$, exactly the area of the first wide bar.
>
> **Repair:** narrower bins cut the same 20 values into smaller groups. No value is created or removed. Individual heights and the outline can change a lot; the total cannot.

#### Boundary conditions: where the reading breaks

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Unequal widths, height read as share | Narrow tall bars look too important | Multiply by width |
| Height is greater than 1 | It may look impossible | It is fine: $0.25 \times 1.2 = 0.30$. A bar's **area** cannot exceed 1 |
| Height is a raw count | Total area is not 1 | Convert to proportion ÷ width |
| Values fall outside the edges | `plt.hist` leaves them out, and area 1 describes only the values kept | Ask "out of what?" and check the edges |
| Range cuts through a bar | The bar does not say where its values sit | Report an estimate, or go back to the data |

**The last row, worked.** From the 0.5 s bins, estimate the share below 0.6 s by taking a fifth of the second bar: $0.20 + 0.1 \times 0.8 = 0.28$. The raw data give $7/20 = 0.35$. The estimate missed because the values inside that bar are not evenly spread.

### Contrasting Cases

| Case | What height means | How to get a share | Is total area 1? |
| --- | --- | --- | --- |
| **A.** Histogram, heights 0.4, 0.8, 0.6, 0.2, widths 0.5 | Proportion per second | Width × height | Yes |
| **B.** Histogram of counts 4, 8, 6, 2, equal widths | Number of values | Count ÷ 20 | No |
| **C.** Triangle outline, base 2, height 1 | Proportion per second at that point | Area of the region | Yes |
| **D. Non-example:** bar chart of requests per server (web, database, cache) | Count for a named group | Count ÷ total count | Area has no meaning |

D is **not** a histogram. Server names have no positions or widths on a number line. You could draw the bars wider or swap their order without changing any information.

> [!question] Discriminate  
> In case B, can you compare two bars by height alone? Would that still work if one bin were twice as wide as the others?

> [!check]- Answer & Why  
> **With equal widths, yes:** taller means more values. **With unequal widths, the picture misleads.** The counts are still correct, but the eye reads the size of each bar, and a wide bar gets extra size just from its width. Convert to proportion ÷ width so that size matches share.

### Exit Check (Unassisted Production)

Work on paper before opening any answer.

> [!question] 1. Mechanism recall  
> Why is bar height set to proportion ÷ width, and why do the areas add to 1?

> [!check]- Answer & Why  
> Dividing by width means that width × height returns the proportion. Every value is in exactly one bin, so the proportions add to the whole, which is 1.

> [!question] 2. Discrimination  
> Three bars: 0 to 1 has height 0.2; 1 to 4 has height 0.2; 4 to 4.5 has height 0.4. Which holds the largest share, and is the total area 1?

> [!check]- Answer & Why  
> The areas are 0.2, 0.6 and 0.2, which total 1. The **middle** bar holds the largest share. The tallest bar is so narrow that it holds only 0.2.

> [!question] 3. Produce a histogram, then redraw it  
> Ten job durations in minutes: 0.4, 1.2, 1.7, 2.1, 2.3, 2.8, 3.5, 3.9, 4.6, 5.0.
>
> a. Draw it with bins of width 2, from 0 to 6.  
> b. Redraw with width 1.  
> c. Find the proportion that is at least 2 and strictly less than 5.  
> d. Show that both charts have total area 1.

> [!check]- Answer & Why  
> **a.** Counts 3, 5, 2. Proportions 0.3, 0.5, 0.2. Heights 0.15, 0.25, 0.10.
>
> **b.** Counts 1, 2, 3, 2, 1, 1. Heights 0.1, 0.2, 0.3, 0.2, 0.1, 0.1. The value 5.0 goes in the bin from 5 to 6.
>
> **c.** $0.3 + 0.2 + 0.1 = 0.6$. The width-2 chart cannot give this exactly, because 5 falls inside a bar.
>
> **d.** Width 2: $2 \times (0.15 + 0.25 + 0.10) = 1$. Width 1: the six heights add to 1.

> [!question] 4. Missing height  
> A histogram has bins 0 to 1 (height 0.3), 1 to 3 (height $h$) and 3 to 4 (height 0.1). Find $h$.

> [!check]- Answer & Why  
> $0.3 + 2h + 0.1 = 1$, so $h = 0.3$. The total area rule supplies the one equation you need. The factor 2 is the middle bin's width.

> [!question] 5. Novel transfer  
> A shape starts at height $h$ at time 0 and falls in a straight line to height 0 at time 5. Its total area is 1. Find $h$, then find the proportion at time 2.5 or later.

> [!check]- Answer & Why  
> $\tfrac{1}{2} \times 5 \times h = 1$, so $h = 0.4$.
>
> At 2.5 the line has fallen halfway, to 0.2. The remaining triangle has area $\tfrac{1}{2} \times 2.5 \times 0.2 = 0.25$.
>
> Half of the time range holds only a quarter of the share, because the shape is lower there.

> [!question] 6. Spiral link: out of what? (ch00.it01)  
> In the 20 response times, what share of **all** values is at least 1.0 and strictly less than 1.5? What share is in that range **among values at least 1.0**?

> [!check]- Answer & Why  
> Out of all 20 values: $6/20 = 0.30$. Out of the 8 values that are at least 1.0: $6/8 = 0.75$. In area terms, $0.30 / 0.40 = 0.75$. The part is the same, but the reference whole changed.

> [!question] 7. Spiral link: tallies and seeds (ch00.it07)  
> Why bin the response times instead of tallying each exact value? What does `random.seed(8)` do?

> [!check]- Answer & Why  
> Measured or pseudo-random times rarely repeat exactly, so exact tallies would mostly be ones and would show little shape. Binning tallies ranges instead. The seed makes the script produce the same draws on each run in the same setup, so you can change the bin count and know that the data did not change.

### Retention Anchors

**Primitives**

- A bin is a range; its width is right edge minus left edge.
- Height is proportion ÷ width.
- Rectangle area is width × height. Triangle area is half of base × height.

**Causal edges**

- Each value lands in one bin → proportions add to 1 → total area is 1.
- Wider bin with the same share → lower bar.
- Narrower bins → more detail and often a more jagged outline, with the same total area.

**Refuted**

- "Tallest means largest share." Check the width.
- "New bin width, new total." The total stays 1 when all values are covered.
- "A height above 1 is an error." Only area is limited to 1.

**Next Steps**

Before moving on, redraw exit item 3 from memory. The next unit looks at what you are taking for granted when you state a claim, and how to test it.

## Assumptions, Examples and Counterexamples

## Assumptions, Examples and Counterexamples

### Advance Organizer

You can already write a loop that runs many trials and counts successes. Soon you will use counts like these to judge claims about chance. First you need to know what a handful of results can show, and what it cannot.

This unit gives you three tools:

| Tool | Plain meaning | Question it answers |
| --- | --- | --- |
| **Explicit assumption** | A condition the claim depends on, written down | "Under what conditions?" |
| **Counterexample** | One case that meets every condition but breaks an "always" claim | "Is it false?" |
| **Supporting example vs. general argument** | One passing case, compared with a reason that covers every allowed case | "Has it been shown?" |

A **claim** is a sentence that is either right or wrong. An **"always" claim** says something holds for every case in a declared universe (the full collection of cases you are talking about).

> [!question] Entry Prediction  
> A **list** is a collection of items written in square brackets. `len` counts the items. This function is meant to work for any list of numbers.
>
> 
>
```python
def average(numbers):
    total = 0
    for x in numbers:
        total = total + x
    return total / len(numbers)
```
>
> It gives correct answers for `[2, 4, 6]`, `[10]`, `[5, 5, 5, 5]`, `[-3, 3]` and `[1.5, 2.5]`.
>
> Does this show it works for **every** list of numbers? Commit to yes or no, with one reason.

> [!check]- Answer & Why  
> **No.** Try `[]`, the empty list. The total is `0` and `len` is `0`, so Python divides by zero and stops with `ZeroDivisionError`.
>
> The five tests showed that five particular lists work. None of them had zero items, so they could not reveal what happens with zero items.

### Intuition to Formalism

#### Concrete: the five tests and the sixth

| List | `len` | Result |
| --- | --- | --- |
| `[2, 4, 6]` | 3 | 4.0 ✅ |
| `[10]` | 1 | 10.0 ✅ |
| `[5, 5, 5, 5]` | 4 | 5.0 ✅ |
| `[-3, 3]` | 2 | 0.0 ✅ |
| `[1.5, 2.5]` | 2 | 2.0 ✅ |
| `[]` | **0** | error ❌ |

Now repair the claim by writing down the condition it needs:

> **Assumption:** the list has at least one item.  
> **Claim:** `average` never divides by zero.

This can be shown for every allowed list at once:

1. By the assumption, `len(numbers)` is 1 or more.
2. So `len(numbers)` is never 0.
3. The only division in the function divides by `len(numbers)`.
4. So it never divides by zero.

No step mentions a particular list. That makes it a **general argument**. It shows only what it says: it does not show, for example, that every answer is free of rounding error.

#### Representational: how to judge a claim

```mermaid
flowchart TD
    A["Read the claim"] --> B{"Always, or usually?"}
    B -->|Always| C["Write the universe and assumptions"]
    C --> D{"Is there an allowed case that fails?"}
    D -->|Yes, found one| E["Claim is false"]
    D -->|None found| F{"Reason covers every case, or every case checked?"}
    F -->|Yes| G["Claim is shown under those assumptions"]
    F -->|No| H["Undecided: examples only support it"]
    B -->|Usually| I["State what usually means"]
    I --> J["Judge the share of cases, not one case"]
```

#### Abstract: the invariant rules

- One allowed case that fails makes an "always" claim **false**.
- Passing cases **support** a claim. They cover only themselves.
- To **show** an "always" claim, give a reason that works for every allowed case, or check every case when the list of cases is finite.

#### Worked Example: "squaring never makes a number smaller"

**Claim:** for every number $x$, $x^2 \ge x$. (The symbol $\ge$ means "is at least".)

| Step | Action | Why this step |
| --- | --- | --- |
| 1. State the universe | $x$ is *any* number | You cannot judge a case until you know whether it is allowed |
| 2. Try easy cases | $x = 0, 1, 2, 3, 10$ all pass | This helps you understand the claim, but proves nothing general |
| 3. Try a different *kind* of case | Fraction or decimal: $x = 0.5$ | All five easy cases were whole numbers, so decimals are untested |
| 4. Check the conclusion | $0.5^2 = 0.25$, which is less than $0.5$ | A counterexample must be allowed **and** must fail |
| 5. Verdict | The claim is false | One failure contradicts "every" |

**Repair:** add the assumption $x \ge 1$. Then $x \times x$ means "$x$ copies of the amount $x$". Since you take at least one whole copy of a positive amount, the result is at least $x$. That argument covers every allowed $x$.

The repaired claim is a *new, narrower* claim. The original one is still false.

#### Faded Example: a screening test

A test for an illness **flags** (marks as possibly ill) 9 out of every 10 sick people. It also wrongly flags 1 out of every 10 healthy people.

**Claim:** for any group of people, most flagged people are sick.

Test it on 1,000 people, of whom 10 are sick.

> [!question] Fill in the missing steps
>
> 1. Healthy people: ___
> 2. Sick people flagged: ___
> 3. Healthy people flagged: ___
> 4. Share of flagged people who are sick: ___
> 5. Verdict on the claim, and the condition that was never stated: ___

> [!check]- Answer & Why
>
> 1. $1000 - 10 = 990$ healthy.
> 2. $\frac{9}{10}$ of $10 = 9$.
> 3. $\frac{1}{10}$ of $990 = 99$.
> 4. $\frac{9}{9 + 99} = \frac{9}{108} \approx 8.3\%$. The reference whole is *all flagged people*.
> 5. **False.** The claim never said how common the illness is in the group. When few people are sick, a small share of the many healthy people outnumbers the flagged sick people.
>
> With 500 sick out of 1,000, the same test flags 450 sick and 50 healthy, so $\frac{450}{500} = 90\%$ of flagged people are sick. The claim holds in some groups and fails in others, so "any group" is wrong. Judging a flag while ignoring how common the illness is has a name: **base-rate neglect**.

### First-Principles Mechanism & Misconceptions

**Why the two directions are unequal.** "Always" means "there is no allowed case that fails". Showing one such case settles the matter. A passing case removes only one place where a failure could have been. If other places remain, a failure could be in any of them.

#### Misconception 1: "Many confirming examples prove it"

> [!question] Predict  
> A **prime** is a whole number above 1 that can be divided evenly only by 1 and itself. The formula $n^2 + n + 41$ gives a prime for every $n$ from 0 to 39. That is 40 passes in a row. Must $n = 40$ give a prime?

> [!check]- Answer & Why  
> **Refute:** $40^2 + 40 + 41 = 1681 = 41 \times 41$. It can be divided evenly by 41, so it is not prime.
>
| $n$ | 0 | 1 | 2 | 10 | 39 | **40** |
| --- | --- | --- | --- | --- | --- | --- |
| Result | 41 | 43 | 47 | 151 | 1601 | **1681** |
| Prime? | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
>
> **Repair:** say "it gives a prime for each whole number $n$ from 0 to 39". If all 40 are checked, that narrower claim is shown, because nothing in its universe is left over.

#### Misconception 2: "One counterexample refutes 'usually'"

This function makes 10 draws and counts how many fall below 0.5:

```python
import random

def successes_in_ten(seed):
    random.seed(seed)
    count = 0
    for trial in range(10):
        if random.random() < 0.5:
            count = count + 1
    return count
```

| Seed | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| Successes | 5 | 6 | 3 | 6 | 7 | **2** |

> [!question] Predict  
> Seed 5 gives only 2 successes. Which claim does this refute?
>
> - A: "Every run gives at least 3 successes."
> - B: "A run usually gives at least 3 successes."

> [!check]- Answer & Why  
> **Only A.** Seed 5 is one allowed run that fails, which is enough against "every".
>
> "Usually" allows exceptions. Suppose we define it as "more than half of the runs with seeds 0 to 999". Running all 1,000 gives 936 runs with at least 3 successes and 64 with fewer. Since $\frac{936}{1000} = 93.6\%$, claim B holds for those runs despite 64 exceptions.
>
> **Repair:** to judge "usually", first say which cases count and what share is enough. Then count or argue about that share. This result covers seeds 0 to 999, not every possible seed.

**Boundary conditions.** The counterexample rule applies to "always", "every", "never" and "no". ("Never fails" means "always succeeds".) It does not settle "usually", "often" or "about 3 in 10".

**Hidden assumptions in simulations.** When you let `random.random() < 0.3` stand for a 3-in-10 chance in real life, you assume at least that:

- 3 in 10 is the right number for the real situation.
- The real chance stays the same from one trial to the next.
- One trial does not affect another.

Running the loop more times does not test these. You wrote them into the code.

### Contrasting Cases

**Case A (counterexample).** Claim: "The share of group A that is in group B always equals the share of B that is in A."

A school has 5 drummers and 100 students who wear glasses. Exactly 4 students are both.

- Share of drummers who wear glasses: $\frac{4}{5} = 80\%$
- Share of glasses wearers who drum: $\frac{4}{100} = 4\%$

The claim is false. The top number stayed at 4, but the reference whole changed. Swapping the two shares is called the **inversion error**.

**Case B (general argument).** Claim: "If groups A and B have the same size, and that size is not zero, the two shares are equal."

Both shares have the same top number (those in both groups). By assumption, they also have the same bottom number. So they are equal, whatever the groups are.

**Case C (non-example of a counterexample).** Claim: "For every *positive* number $x$, $x + x > x$." Someone offers $x = -3$, since $-6$ is not greater than $-3$.

This breaks no promise. $-3$ is outside the universe, so it is not a counterexample.

| Case | Allowed by the assumptions? | Conclusion fails? | Effect |
| --- | --- | --- | --- |
| A: drummers | Yes | Yes | Refutes the claim |
| B: equal sizes | Covers all allowed cases | No | Shows the claim |
| C: $x = -3$ | **No** | Yes | No effect |

### Exit Check (Unassisted Production)

Answer on paper before opening any key.

> [!question] 1. Mechanism recall  
> In your own words: why can one case refute an "always" claim, while 1,000 passing cases may not prove it?

> [!check]- Answer & Why  
> "Always" says no allowed case fails. One allowed failing case directly contradicts that. The 1,000 passes speak only for those 1,000 cases, so a failure can sit among the unchecked ones. The exception: if those 1,000 are the *whole* universe, checking them all proves the claim.

> [!question] 2. Discrimination  
> Label each as **refuted**, **shown** or **not settled**.
>
> - (a) "Every odd number above 1 is prime." Evidence: 9.
> - (b) "Every number in the set {2, 4, 6, 8} is even." Evidence: all four checked.
> - (c) "My bus is usually on time." Evidence: it was late today.
> - (d) "Every whole number ending in 7 is prime." Evidence: 7, 17, 37 and 47 are prime.

> [!check]- Answer & Why
>
> - (a) **Refuted.** 9 is odd, above 1, and equals $3 \times 3$.
> - (b) **Shown.** The universe is finite and every member was checked.
> - (c) **Not settled.** One late day is compatible with "usually". You need a meaning for "usually" and a record of many days.
> - (d) **Not settled by this evidence.** The four examples only support it. The claim is in fact false, since $27 = 3 \times 9$, and that case is what would refute it.

> [!question] 3. Novel transfer  
> `numbers[0]` would mean the first item of a list. Here is a function that does not use it:
>
> 
>
```python
def largest(numbers):
    best = 0
    for x in numbers:
        if x > best:
            best = x
    return best
```
>
> **Claim:** it returns the largest item of every non-empty list of whole numbers. It passes `[1, 5, 2]`, `[7]`, `[3, 3]`, `[10, 2]` and `[0, 4]`.
>
> (a) List the assumptions. (b) Find a counterexample. (c) Say why the passes missed it. (d) Repair the *code* and argue that the claim now holds.

> [!check]- Answer & Why
>
> - (a) The list has at least one item, and every item is a whole number. Nothing says the numbers are positive.
> - (b) `[-5, -2]` returns `0`, which is not even in the list. The largest item is `-2`.
> - (c) Every tested list had at least one item that was 0 or more. No list made of only negative numbers was tried.
> - (d) Start with `best = numbers[0]`. At the start, `best` is the largest item seen so far. Each loop step keeps that true, because `best` changes only when a larger item appears. After the last item, "seen so far" is the whole list. This reasoning uses no particular list, so it covers all allowed ones.

> [!question] 4. Spiral link: your trial loop  
> From a blank file, write a program that sets seed 0, runs 10 trials, counts draws below 0.3, and prints the counter divided by 10. Then judge this claim: "The printed value is always exactly 0.3." Finally, name one assumption you would need before using this loop to stand for a real situation.

> [!check]- Answer & Why
>
> 
>
```python
import random

random.seed(0)
count = 0
for trial in range(10):
    if random.random() < 0.3:
        count = count + 1
print(count / 10)
```
>
> It prints `0.1`. Seed 0 is a counterexample, so "always exactly 0.3" is **false**. The `0.3` in the condition sets the rule for each draw. It does not force 3 successes in every group of 10.
>
> Any one of these assumptions is enough: 3 in 10 is the right number, it stays the same across trials, or one trial does not affect another.

**Gate:** move on only if you solved 3 and 4 without opening a key. If not, redo the Worked Example with the claim hidden, then try them again.

### Retention Anchors

**Primitives**

- **Explicit assumption:** a condition the claim needs, written down.
- **Counterexample:** meets every assumption *and* breaks the conclusion.
- **Supporting example:** one passing case.
- **General argument:** reasoning that covers every allowed case.

**Causal edges**

- "Always" forbids all failures → one allowed failure refutes it.
- A test covers only its own case → unchecked kinds of case can hide failures.
- A narrower assumption → a new claim, which needs its own argument.
- A changed reference whole → a changed share.

**Refuted**

- ❌ "40 passes prove it." → $n = 40$ broke the prime formula.
- ❌ "One exception kills 'usually'." → Judge the share of cases.
- ❌ "Any strange input is a counterexample." → It must satisfy the assumptions.
- ❌ "A good test means most flags are right." → It depends on how common the illness is.
- ❌ "A-among-B equals B-among-A." → Check each reference whole.

## Chapter 0 Synthesis: Pre-training: Proportions, Notation, Sets, Simulation Code and Area

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    N["Notation: f(x), inequalities, Σ"] -->|"says exactly which values qualify"| S["Sets as filters: OR, AND, NOT"]
    S -->|"picks out the part and the whole"| P["Proportion: part ÷ whole<br/>Out of what?"]
    P -->|"a share inside a share"| F["Fraction of a fraction: multiply"]
    K["Powers and factorials"] -->|"count possibilities for exact proportions"| P
    L["Trial loop: draw, test, count"] -->|"hits ÷ trials estimates"| P
    T["Trial functions, tallies, seeds"] -->|"organise and repeat"| L
    T -->|"counts per bin"| H["Histogram: area = proportion"]
    P -->|"height = proportion ÷ width"| H
    N -->|"Σ adds the bin areas to 1"| H
    K -->|"exact value to check code against"| C["Assumptions and counterexamples"]
    L -->|"gives evidence, not a general proof"| C
    F -->|"rates need the right reference group"| C
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure if swapped |
| --- | --- | --- | --- |
| Share **of all** vs share **of those** | The whole is the entire universe | The whole is an already filtered group | The answer uses the wrong denominator |
| A among B vs B among A | You divide the overlap by the size of B | You divide the overlap by the size of A | "Urgent among mobile" turns into "mobile among urgent" |
| Combine counts vs average percentages | You want the pooled rate: add parts, add wholes, divide once | You deliberately want each group to count equally | Small groups get too much weight |
| OR vs AND | At least one condition is enough | Both conditions are required | The set comes out too large or too small |
| $\text{choices}^{\text{positions}}$ vs $n!$ | Repeats are allowed, with the same choices each time | You order all $n$ different items once each | You count impossible orders or miss repeats |
| At least $k$ vs more than $k$ | $k$ counts | $k$ does not count | The boundary value is wrongly dropped or kept |
| $\sum_{x=a}^{b}$ vs `range(a, b)` | The top value $b$ is included | The stop value $b$ is excluded | The last term is lost; write `range(a, b + 1)` |
| `return` vs `print` | Other code needs the result | A person needs to see it | The function hands back `None` |
| Bar height vs bar area | You compare concentration per unit of width | You want the share in a bin | A tall narrow bar looks like the biggest group |
| Example vs counterexample | You show that one allowed case passes | You show that one allowed case fails | One pass gets treated as proof of "always" |

### Interleaved Practice Set

Write your own answer before opening each check.

> [!question] Problem 1: The support queue  
> There are 200 tickets. $M$ is the set of mobile tickets, with 80 members. $U$ is the set of urgent tickets, with 50 members. 20 tickets are in both.
>
> 1. How many tickets are in $M \cup U$?
> 2. What proportion of all tickets are in neither set?
> 3. What proportion of mobile tickets are urgent? What proportion of urgent tickets are mobile?

> [!check]- Answer & Why
>
> 1. $80 + 50 - 20 = 110$. The overlap was counted twice, so subtract it once.
> 2. $200 - 110 = 90$, and $90 / 200 = 45\%$. "Neither" means outside the union, within the universe of 200.
> 3. Urgent among mobile is $20 / 80 = 25\%$. Mobile among urgent is $20 / 50 = 40\%$. The part is the same, but the whole changes.
>
> **Check:** $\frac{80}{200} \times \frac{20}{80} = 0.40 \times 0.25 = 0.10$, which matches $20 / 200$.

> [!question] Problem 2: The suspicious estimate  
> A code has 3 positions. Each is a digit from 1 to 4, and repeats are allowed. This program is meant to estimate how often a code has a repeated digit.
>
> 
>
```python
import random

def has_repeat():
    a = random.randint(1, 4)
    b = random.randint(1, 4)
    c = random.randint(1, 4)
    return a == b or b == c

random.seed(7)
trials = 10_000
hits = 0
for i in range(trials):
    if has_repeat():
        hits += 1
print(hits / trials)
```
>
> 1. What is the exact proportion of codes with a repeat?
> 2. What proportion is the program actually estimating?
> 3. Would changing the seed fix it?

> [!check]- Answer & Why
>
> 1. There are $4^3 = 64$ codes. Codes with all digits different number $4 \times 3 \times 2 = 24$. So the codes with a repeat number $64 - 24 = 40$, and $40 / 64 = 0.625$.
> 2. The test misses `a == c`. The case `a == b` covers 16 codes, `b == c` covers 16, and 4 codes are in both. That gives $(16 + 16 - 4)/64 = 28/64 = 0.4375$.
> 3. No. A seed makes a run repeatable, not correct. The fix is `return a == b or b == c or a == c`.

> [!question] Problem 3: Read the area  
> A histogram summarises 50 request times in seconds. Each bin includes its left edge and excludes its right edge.
>
| Bin | $[0, 0.5)$ | $[0.5, 1)$ | $[1, 3)$ | $[3, 8)$ |
| --- | --- | --- | --- | --- |
| Count | 15 | 10 | 20 | 5 |
>
> 1. Find the four bar heights.
> 2. Which bar is tallest, and which bin holds the largest share?
> 3. What proportion took **at least** 1 second?
> 4. Can you find the proportion that took **more than** 3 seconds?

> [!check]- Answer & Why
>
> 1. The proportions are $0.3, 0.2, 0.4, 0.1$. Dividing by the widths $0.5, 0.5, 2, 5$ gives heights $0.6, 0.4, 0.2, 0.02$.
> 2. $[0, 0.5)$ is tallest, but $[1, 3)$ holds the largest share, $0.4$.
> 3. $0.4 + 0.1 = 0.5$.
> 4. Not exactly. The last bin includes times of exactly 3 seconds, and the histogram does not say how many there are. You only know the answer is at most $0.1$.

> [!question] Problem 4: Seven heads  
> A student sets `random.seed(1)`, simulates 10 fair coin flips, and suppose the tally shows 7 heads. Running the whole program again gives 7 heads again. The student says, "It repeated, so the chance of heads is 70%."
>
> 1. What is wrong with this argument?
> 2. Does this run refute the claim "10 fair flips always give exactly 5 heads"?

> [!check]- Answer & Why
>
> 1. The second run repeats the same draws under the same setup, so it adds no new evidence. The value $7/10 = 0.7$ is the proportion in that run, and 10 trials is a small whole.
> 2. Yes. Assuming the program correctly models 10 fair flips, a result of 7 heads is an allowed case that breaks "always exactly 5". Equally likely sides do not guarantee equal counts.

### Novel Transfer Challenge

> [!question] The courier ranking  
> A manager compares two couriers over 100 deliveries each.
>
| Courier | Sunny: on time / total | Rainy: on time / total |
| --- | --- | --- |
| A | 19 / 20 | 48 / 80 |
| B | 72 / 80 | 10 / 20 |
>
> The manager claims: "Whoever has the higher on-time rate in **every** weather type must have the higher rate overall."
>
> 1. Test the claim with these numbers.
> 2. Write each overall rate as $\sum_{c=1}^{2} w_c \, r_c$, where $w_c$ is the share of that courier's deliveries in weather $c$, and $r_c$ is the on-time rate in that weather.
> 3. Recompute both overall rates with a half-sunny, half-rainy mix, assuming each weather-specific rate stays the same.
> 4. Add one assumption that makes the manager's claim true, and argue why.

> [!check]- Answer & Why  
> **1. The claim is false.**
>
| Courier | Sunny | Rainy | Overall |
| --- | --- | --- | --- |
| A | $95\%$ | $60\%$ | $67/100 = 67\%$ |
| B | $90\%$ | $50\%$ | $82/100 = 82\%$ |
>
> A is higher in both weather types but lower overall. This meets the claim's condition and breaks its conclusion, so it is a counterexample.
>
> **2. Each term is a fraction of a fraction.**
>
> - A: $0.2 \times 0.95 + 0.8 \times 0.60 = 0.19 + 0.48 = 0.67$
> - B: $0.8 \times 0.90 + 0.2 \times 0.50 = 0.72 + 0.10 = 0.82$
>
> A's deliveries were mostly rainy, while B's were mostly sunny. The overall rates mix courier performance with weather mix. This reversal is known as **Simpson's paradox**.
>
> **3. With the same mix:**
>
> - A: $0.5 \times 0.95 + 0.5 \times 0.60 = 0.775$
> - B: $0.5 \times 0.90 + 0.5 \times 0.50 = 0.70$
>
> **4. Added assumption:** both couriers have the same weather mix. Then both sums use the same weights $w_c$. The weights are zero or positive and add to 1. If $r_c$ is higher for A in every weather type, then each term $w_c r_c$ is at least as large for A, and every term with a positive weight is strictly larger. So A's total is higher.
>
> The 50/50 calculation is one supporting example. The reasoning about the weights is the general argument.

**Carry forward:** before trusting any number, ask what was counted, out of what, and under which assumptions.


# Counting and Experiments: Where Probabilities Come From

## Flip, Roll, Repeat: Long-Run Frequency

## Flip, Roll, Repeat: Long-Run Frequency

### Advance Organizer

You are at the start of **Counting and Experiments: Where Probabilities Come From**. One coin flip cannot be called in advance, yet thousands of flips can show a stable pattern. This unit shows how to measure that pattern, when it exists, and what it does *not* promise about the next flip.

**Two refreshers**

- **Trial functions, tallies and seeds (ch00.it07):** a trial function performs one try and returns its result, a tally counts results, and a seed makes a pseudo-random run repeatable.
- **Assumptions and counterexamples (ch00.it09):** an explicit assumption is a condition you state openly, and a single counterexample defeats an "always" claim.

**Three new terms**

- A **random experiment** is an action you can repeat under the same stated conditions, without being able to say the result beforehand. A **trial** is one performance of it, such as one flip.
- **Relative frequency** is the part of the trials so far that gave the result you are watching.
- **Settling** is what relative frequency tends to do as trials pile up. You will see it before we state it.

> [!question] Entry Prediction  
> A program flips a fair coin. You will look at the proportion of heads after **10**, **100** and **10,000** flips, across many separate runs.
>
> Write down, for each size, the lowest and highest proportion you expect to see. Then answer: if the first 5 flips are all heads, is the 6th more likely to be tails?

> [!check]- Answer & Why  
> In 1,000 runs of the program below, the proportion of heads ranged over:
>
| Flips per run | Lowest run | Highest run |
| --- | --- | --- |
| 10 | 0.00 | 0.90 |
| 100 | 0.34 | 0.66 |
| 10,000 | 0.4861 | 0.5168 |
>
> These are what those runs did, not hard limits. The 6th flip is **not** more likely to be tails, because the program uses the same rule on every flip. You will test this below. Keep your guesses so you can see which way you missed.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: run it

```python
import random

def flip():
    if random.random() < 0.5:
        return "H"
    return "T"

for seed in [1, 2, 3, 4, 5]:
    random.seed(seed)
    heads = 0
    for n in range(1, 10001):      # n is the number of flips so far
        if flip() == "H":
            heads = heads + 1
        if n in [10, 100, 10000]:
            print(seed, n, heads, heads / n)
```

The line `random.random() < 0.5` is our **explicit assumption** built into a machine: every flip uses the same heads rule, whatever happened before. The numbers below come from running this in Python 3.

#### Worked Example: the first 10 flips of seed 1

Start with 0 heads and 0 flips. After each flip, add 1 to the flip count, and add 1 to the head count only for H.

| Flip $n$ | Result | Heads so far | Relative frequency | Why it moved |
| --- | --- | --- | --- | --- |
| 1 | H | 1 | 1/1 = 1.000 | The only flip was heads |
| 2 | T | 1 | 1/2 = 0.500 | Whole grew, part did not |
| 3 | T | 1 | 1/3 = 0.333 | Whole grew again |
| 4 | H | 2 | 2/4 = 0.500 | Part and whole both grew |
| 5 | H | 3 | 3/5 = 0.600 | Both grew |
| 6 | H | 4 | 4/6 = 0.667 | Both grew |
| 7 | T | 4 | 4/7 = 0.571 | Only the whole grew |
| 8 | T | 4 | 4/8 = 0.500 | Only the whole grew |
| 9 | H | 5 | 5/9 = 0.556 | Both grew |
| 10 | H | 6 | 6/10 = 0.600 | Both grew |

Notice that the **reference whole changes on every flip**. This is the success counter divided by trials from your first trial loop (ch00.it06), now read after every trial instead of only at the end.

#### Representational: five seeds, three sizes

| Seed | 10 flips | 100 flips | 10,000 flips |
| --- | --- | --- | --- |
| 1 | 0.60 | 0.47 | 0.5023 |
| 2 | 0.30 | 0.41 | 0.5038 |
| 3 | 0.60 | 0.43 | 0.5054 |
| 4 | 0.70 | 0.54 | 0.5051 |
| 5 | 0.20 | 0.50 | 0.4990 |

Read down each column. At 10 flips the runs disagree widely, and at 10,000 they nearly agree.

The picture shows seeds 1–3. Each step to the right on the bottom axis **multiplies** the number of flips by 10, so that early and late behaviour both fit.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 300" role="img" aria-label="Running proportion of heads for three seeds (svg_diagram)" style="max-width:100%;font-family:sans-serif;font-size:12px">  
<title>Running proportion of heads for three seeds (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="300" fill="`#ffffff`" />  
<text x="50" y="18" fill="`#222222`">Proportion of heads (svg_diagram)</text>  
<text x="420" y="18" fill="`#1f77b4`">seed 1</text>  
<text x="490" y="18" fill="`#d95f02`">seed 2</text>  
<text x="560" y="18" fill="`#1b7f4b`">seed 3</text>  
<path d="M50,30 V260 H625" fill="none" stroke="`#444444`" />  
<line x1="50" y1="145" x2="625" y2="145" stroke="`#777777`" stroke-dasharray="5 4" />  
<g fill="`#222222`">  
<text x="30" y="34">1.0</text>  
<text x="30" y="149">0.5</text>  
<text x="30" y="264">0.0</text>  
<text x="46" y="276">1</text>  
<text x="187" y="276">10</text>  
<text x="327" y="276">100</text>  
<text x="466" y="276">1,000</text>  
<text x="590" y="276">10,000</text>  
<text x="265" y="294">number of flips so far</text>  
</g>  
<polyline fill="none" stroke="`#1f77b4`" stroke-width="2" points="50,30 93,145 119,183 137,145 150,122 162,107 171,129 180,145 194,122 205,126 219,122 230,132 243,135 253,127 266,109 277,109 289,120 301,137 313,138 326,144 338,152 349,152 362,143 373,145 385,144 397,145 409,143 421,143 433,145 445,149 457,148 469,150 481,151 493,150 505,150 517,148 529,147 541,147 553,148 565,147 577,145 589,146 601,146 613,145 625,144" />  
<polyline fill="none" stroke="`#d95f02`" stroke-width="2" points="50,260 93,260 119,183 137,145 150,168 162,183 171,194 180,174 194,191 205,183 219,168 230,183 243,155 253,145 266,138 277,151 289,160 301,166 313,162 326,169 338,166 349,155 362,154 373,148 385,144 397,144 409,147 421,148 433,147 445,145 457,144 469,145 481,146 493,146 505,147 517,147 529,148 541,148 553,147 565,146 577,145 589,145 601,145 613,144 625,144" />  
<polyline fill="none" stroke="`#1b7f4b`" stroke-width="2" points="50,30 93,145 119,107 137,145 150,168 162,145 171,129 180,145 194,122 205,126 219,137 230,145 243,155 253,154 266,167 277,163 289,155 301,166 313,172 326,169 338,161 349,165 362,158 373,151 385,152 397,148 409,148 421,147 433,148 445,150 457,144 469,143 481,143 493,143 505,142 517,142 529,144 541,145 553,144 565,144 577,143 589,142 601,142 613,143 625,144" />  
</svg>

#### Abstract: the rule

Let $n$ be the number of trials so far and $c_n$ the number of those trials that gave the watched result. The relative frequency $f_n$ is

$$
f_n = \frac{c_n}{n}
$$

**Settling:** when trials keep being run under unchanged conditions, with no trial affected by earlier ones, $f_n$ tends to stay closer and closer to one number, its **long-run value**.

"Tends" matters. It does not move steadily toward that number, and no particular number of trials guarantees a particular closeness. Your runs are supporting examples, not a general argument. Mathematicians have proved a precise version of this rule, but we do not prove it here.

#### Faded Example: rolling a die

Now the watched result is "rolled a 6". The test in the loop becomes `random.randint(1, 6) == 6`. One run with seed 11 gave these counts.

> [!question] Fill the blanks
>
| Rolls $n$ | Sixes $c_n$ | Relative frequency |
| --- | --- | --- |
| 60 | 10 | 10/60 = 0.167 |
| 600 | 93 | ______ |
| 60,000 | 10,012 | ______ |
>
> Does this table show that 60 rolls gives a better answer than 600 rolls?

> [!check]- Answer & Why
>
> - At 600 rolls: $93/600 = 0.155$.
> - At 60,000 rolls: $10{,}012/60{,}000 \approx 0.167$.
>
> No. In this run the 60-roll figure happened to land nearer the later value. One short run can be close by luck. The advantage of more rolls is that runs **as a group** disagree less, so you are less dependent on luck.
>
> The die settles near 0.17, not 0.5. Settling means approaching *some* stable number.

### First-Principles Mechanism & Misconceptions

#### Why the line calms down

One new flip can only move $f_n$ a little once $n$ is large.

| Before | If next is H | If next is T |
| --- | --- | --- |
| 6/10 = 0.600 | 7/11 = 0.636 | 6/11 = 0.545 |
| 5,023/10,000 = 0.50230 | 5,024/10,001 = 0.50235 | 5,023/10,001 = 0.50225 |

In general, one more trial changes the relative frequency by at most $1/(n+1)$. Each flip is one vote in a growing crowd.

This explains why the line gets less jumpy. It does **not** by itself explain why the line stays near one particular number. That also needs the conditions to stay the same, as the drifting coin below shows.

```mermaid
flowchart TD
  R["Same unchanged rule for every flip"] --> F1["Flip 1"]
  R --> F2["Flip 2"]
  R --> FN["Flip n"]
  F1 --> C["Count of heads"]
  F2 --> C
  FN --> C
  C --> P["Relative frequency = heads / n"]
```

Look for the missing arrows. Nothing goes from one flip to the next, and nothing goes from the count back into a flip. The program *records* the past but never *uses* it.

#### Misconception 1: "After a run of heads, tails is due"

This is called the **gambler's fallacy**.

> [!question] Predict  
> Flip 1,000,000 times. Look **only** at flips that come right after at least 5 heads in a row. What proportion of *those* flips are heads?

> [!check]- Answer & Why (Refute and Repair)  
> **Refute:** with seed 7, there were 31,444 such flips and 15,782 were heads. That is $15{,}782/31{,}444 \approx 0.502$, about one half. Here the reference whole is only the flips that follow the streak.
>
> **Repair:** the streak is history, and the heads rule never reads it. This rests on the assumption that a flip does not depend on earlier flips. For a real device, that is something to check, not something to take for granted.

You can reproduce that test:

```python
random.seed(7)
streak = 0          # heads in a row just before this flip
watched = 0
watched_heads = 0
for i in range(1000000):
    is_head = random.random() < 0.5
    if streak >= 5:
        watched = watched + 1
        if is_head:
            watched_heads = watched_heads + 1
    if is_head:
        streak = streak + 1
    else:
        streak = 0
print(watched_heads, watched, watched_heads / watched)
```

#### Dilution, not compensation

Then how can an early streak stop mattering? Suppose you start with 10 heads in 10 flips, which is 5 more heads than half. To isolate the arithmetic, suppose all **later** flips split exactly evenly.

| Total flips | Heads | Relative frequency | Heads above half |
| --- | --- | --- | --- |
| 10 | 10 | 1.000 | 5 |
| 100 | 55 | 0.550 | 5 |
| 1,000 | 505 | 0.505 | 5 |
| 10,000 | 5,005 | 0.5005 | 5 |

The extra 5 heads are never paid back. They become a smaller part of a bigger whole.

In the 1,000 real runs, the average distance of the head **count** from half actually grew, while its share of the total shrank:

| Flips | Average distance from half, in heads | As a share of flips |
| --- | --- | --- |
| 10 | about 1.3 | about 0.13 |
| 100 | about 4.1 | about 0.04 |
| 10,000 | about 42 | about 0.004 |

#### Misconception 2: "Ten flips should land close to half"

> [!question] Predict  
> Out of 1,000 runs of 10 flips each, how many give **exactly** 5 heads?

> [!check]- Answer & Why (Refute and Repair)  
> **Refute:** only 225 of the 1,000 runs did. In 356 runs, the proportion was 0.3 or less, or 0.7 or more.
>
> **Repair:** "settles in the long run" says nothing firm about a short run. With 10 flips, a single flip is worth 0.1 of the answer.
>
| Flips per run | Runs (out of 1,000) within 0.05 of one half |
| --- | --- |
| 10 | 225 |
| 100 | 711 |
| 10,000 | 1,000 |

A related claim is "more flips **always** gets you closer". Seed 5 is a counterexample: it showed 0.500 at 100 flips and 0.499 at 10,000. In 76 of the 1,000 runs, the 100-flip figure was closer to one half than the 10,000-flip figure.

### Contrasting Cases

Here is a machine whose heads rule keeps changing. It switches between 0.8 and 0.2, and each stretch is 10 times longer than the one before.

```python
random.seed(3)
heads = 0
n = 0
for length, limit in [(100, 0.8), (1000, 0.2), (10000, 0.8), (100000, 0.2)]:
    for i in range(length):        # each pair gives a stretch length and its rule
        if random.random() < limit:
            heads = heads + 1
        n = n + 1
    print(n, heads, heads / n)
```

| Total flips | Rule in the latest stretch | Heads | Relative frequency |
| --- | --- | --- | --- |
| 100 | 0.8 | 71 | 0.710 |
| 1,100 | 0.2 | 281 | 0.255 |
| 11,100 | 0.8 | 8,234 | 0.742 |
| 111,100 | 0.2 | 28,361 | 0.255 |

Each new stretch is long enough to outweigh everything before it. If the pattern continues, the relative frequency keeps swinging, so there is **no single long-run value**.

| Case | Conditions | What $f_n$ does | Lesson |
| --- | --- | --- | --- |
| Coin program | Same rule every flip | Settles near 0.50 | Example |
| Die program | Same rule every roll | Settles near 0.17 | Example with a different value |
| Drifting machine | Rule changes in ever longer stretches | Keeps swinging | **Non-example** |

Something that happens only once, such as one particular school play, is also outside this model. You cannot repeat that same occasion to build up trials.

### Exit Check (Unassisted Production)

Close the tables above and write your answers before opening each key.

> [!question] 1. Mechanism recall  
> A run has 28 heads in its first 40 flips. A friend says, "Tails must now come more often, to bring it back to half."
>
> a) Suppose the next 160 flips split exactly evenly. Find the new relative frequency and the number of heads above half.  
> b) Explain what your result shows about the friend's claim.  
> c) At most how far can flip 41 move the relative frequency?

> [!check]- Answer & Why  
> a) Heads are $28 + 80 = 108$ out of $40 + 160 = 200$, so $f = 0.54$. Heads above half are $108 - 100 = 8$, the same as before ($28 - 20 = 8$).
>
> b) The proportion moved from 0.70 to 0.54 with no extra tails at all. Dilution is enough, so no compensation is needed. Under an unchanged, no-memory rule, the next flip ignores the earlier 28 heads.
>
> c) At most $1/41 \approx 0.024$.

> [!question] 2. Discrimination  
> Which of these would you expect to have a single long-run proportion of heads? Explain each.
>
> A) The heads rule is 0.8 on flips 1, 3, 5, … and 0.2 on flips 2, 4, 6, …  
> B) A coin is bent after flip 100, changing its behaviour, and then stays exactly that way.  
> C) The rule switches between 0.8 and 0.2, with each stretch 10 times longer than the last.

> [!check]- Answer & Why  
> **A: yes.** The rule changes from flip to flip, but the same two-flip pattern repeats steadily. It settles near 0.50. A run with seed 3 gave 0.4994 at 10,000 flips.
>
> **B: yes, in the long run.** There is one change and then stable conditions. The first 100 flips are diluted, and the value is the bent coin's long-run value. It may differ from the original.
>
> **C: no.** Each new stretch overwhelms the past and pulls the proportion somewhere else.
>
> The useful question is not "did anything ever change?" but "is there a stable pattern of conditions as trials keep accumulating?"

> [!question] 3. Novel transfer  
> An inspector checks bulbs from a factory line and finds 4 faulty among the first 50. Her colleague announces, "The long-run proportion of faulty bulbs is 0.08."
>
> What is right and what is unjustified here? Name one assumption to check and one thing to do next.

> [!check]- Answer & Why  
> **Right:** the relative frequency so far is $4/50 = 0.08$.
>
> **Unjustified:** treating a short run as the long-run value. Just 2 more or 2 fewer faulty bulbs would change it to 0.12 or 0.04.
>
> **Assumption to check:** conditions stay the same, for example the same machine, materials and settings, and one bulb being faulty does not affect the next.
>
> **Next step:** inspect many more bulbs, record the running proportion, and note any changes such as a new supplier. A steady line supports the assumption but does not prove it.

> [!question] 4. Spiral link (ch00.it06 and ch00.it07)  
> a) A classmate's loop sets `heads = 0` **inside** the flip loop, then computes `heads / n` at the end of 10,000 flips. What values can it print, and why?  
> b) Another classmate runs seed 1 five times, gets 0.5023 each time, and says, "Five runs agree, so it is confirmed." Respond.

> [!check]- Answer & Why  
> a) The counter is wiped before every flip, so at the end it holds only the last flip's count, 0 or 1. The program prints 0.0 or 0.0001. A tally must be created once, before the loop, so that it can accumulate.
>
> b) The same seed replays the same pseudo-random draws. That is one run shown five times. It checks repeatability, but to see how runs disagree you need different seeds.

### Retention Anchors

**Primitives**

- Trial: one performance of a random experiment.
- Relative frequency: $f_n = c_n / n$.
- Long-run value: the number $f_n$ settles toward, when there is one.

**Causal edges**

- More trials → each new trial has less pull on $f_n$.
- Stable conditions and no dependence on the past → $f_n$ tends to settle.
- Later trials → early streaks are **diluted**, not repaid.
- Conditions that keep shifting the overall mix → there may be no long-run value.

**Refuted**

- "Tails is due."
- "Ten flips should be close to half."
- "More flips is always closer."

**Next:** *List Every Outcome: Sample Spaces and Events* will describe precisely what one experiment can produce.

## List Every Outcome: Sample Spaces and Events

## List Every Outcome: Sample Spaces and Events

### Advance Organizer

In the last unit you flipped and rolled many times and watched relative frequencies settle. Before you can explain *why* they settle where they do, you need to say exactly **what can happen** in one trial.

| Step | Question it answers |
| --- | --- |
| Long-run frequency (last unit) | How often did it happen? |
| **Outcomes and events (this unit)** | **What can happen, and which results count?** |
| Counting (next unit) | How do those results turn into a number for the chance? |

Two refreshers:

- **Long-run frequency:** relative frequency is (number of times something happened) ÷ (number of trials), and it tends to settle as trials accumulate.
- **Sets as filters:** OR keeps members that pass either test (union, $\cup$), AND keeps members that pass both (intersection, $\cap$), and NOT keeps the members of the declared universe that fail the test (complement).

A **die** (plural: dice) is a cube with faces numbered 1 to 6. Unless stated otherwise, the two dice here are one red and one blue, so you can tell them apart.

> [!question] Entry Prediction  
> You roll the red die and the blue die together, add the faces, and repeat this 36,000 times. The possible sums are 2, 3, …, 12.
>
> 1. Will sum 2 and sum 7 show up about equally often?
> 2. If you write down both faces each time, how many different results could you write?
>
> Commit to both answers before opening.

> [!check]- Answer & Why
>
> 1. No. Sum 7 shows up far more often than sum 2. Only one combination of faces gives 2 (red 1, blue 1), while several different combinations give 7.
> 2. 36 different results: for each of the 6 red faces there are 6 blue faces.
>
> If you guessed "equal" or "11 results", keep that guess in mind. It is tested below.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: what did you write down?

Roll once. The red die shows 3 and the blue die shows 4. You could record this as:

- "red 3, blue 4", written $(3, 4)$
- "the sum is 7"
- "the sum is odd"

All three are true. They differ in **how much detail** they keep. Before you start, you choose one level of detail.

An **outcome** is one complete result of a trial, recorded at the level of detail you chose. Each trial produces exactly one outcome.

#### Representational: the 6×6 grid

Choose the most detailed record, (red, blue). Every **cell** below is one outcome. The cell's name is its (row, column) pair. The number printed inside is only that pair's sum. The sums equal to 7 are circled.

| red (row) / blue (column) | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| **1** | 2 | 3 | 4 | 5 | 6 | ⑦ |
| **2** | 3 | 4 | 5 | 6 | ⑦ | 8 |
| **3** | 4 | 5 | 6 | ⑦ | 8 | 9 |
| **4** | 5 | 6 | ⑦ | 8 | 9 | 10 |
| **5** | 6 | ⑦ | 8 | 9 | 10 | 11 |
| **6** | ⑦ | 8 | 9 | 10 | 11 | 12 |

Check two things about the grid:

- **No gaps:** whatever the dice show, there is a cell for it.
- **No overlaps:** no roll belongs to two cells. A roll of red 2, blue 5 is in row 2, column 5, and nowhere else. The cell $(5, 2)$ is a different result: red 5, blue 2.

A complete list of outcomes with no gaps and no overlaps is a **sample space**. We call it $S$.

The circled cells form a collection:

$$
A = \{(1,6),\ (2,5),\ (3,4),\ (4,3),\ (5,2),\ (6,1)\}
$$

This is the **event** "the sum is 7". An event is a set of outcomes taken from the sample space. On a given trial, the event **happens** if the outcome you got is one of its members. Rolling $(3,4)$ makes $A$ happen. Rolling $(3,5)$ does not.

#### The same idea in code

An event is a filter run over the sample space.

```python
S = []                          # sample space: one entry per grid cell
for red in range(1, 7):         # red = 1, 2, 3, 4, 5, 6
    for blue in range(1, 7):    # blue = 1, 2, 3, 4, 5, 6
        S.append((red, blue))

A = []                          # the event "sum is 7"
for outcome in S:
    red, blue = outcome
    if red + blue == 7:         # the filter: does this outcome count?
        A.append(outcome)

print(len(S))
print(len(A))
print(A)
```

Output:

```text
36
6
[(1, 6), (2, 5), (3, 4), (4, 3), (5, 2), (6, 1)]
```

#### Abstract: the invariant rule

> **Sample space $S$:** every possible result of one trial matches **exactly one** member of $S$.  
> "At least one" means no gaps. "At most one" means no overlaps.
>
> **Event $A$:** a set whose members all belong to $S$.
>
> **$A$ happens** on a trial exactly when that trial's outcome $o$ is in $A$, written $o \in A$.

```mermaid
flowchart LR
    S["Sample space S<br/>every result has exactly one place"] -->|supplies the possible values| O["Outcome o<br/>e.g. (3, 4)"]
    T["Run one trial"] -->|produces exactly one| O
    A["Event A<br/>a chosen set of members of S"] --> Q{"Is o in A?"}
    O --> Q
    Q -->|yes| Y["A happened"]
    Q -->|no| N["A did not happen"]
```

---

### Worked Example: a penny and a nickel

**Task:** flip a penny and a nickel once. Build a sample space, then mark "exactly one head" and "at least one head". H means heads and T means tails.

**Step 1. Say what one trial is.** One trial is one flip of *both* coins. *Why:* if the trial is vague, you cannot tell what a complete result looks like.

**Step 2. Choose what to record.** Record (penny, nickel). *Why:* this keeps enough detail to answer questions about either coin separately.

**Step 3. List the outcomes.**

$$
S = \{HH,\ HT,\ TH,\ TT\}
$$

**Step 4. Test for gaps and overlaps.** The penny is H or T. In each case the nickel is H or T. All those cases appear, and each appears once. *Why:* an event can only be marked correctly if every result has one definite place.

**Step 5. Turn the words into a yes/no test and apply it to every outcome.**

| Outcome | Number of heads | Exactly one head? | At least one head (1 or more)? |
| --- | --- | --- | --- |
| HH | 2 | no | **yes** |
| HT | 1 | **yes** | **yes** |
| TH | 1 | **yes** | **yes** |
| TT | 0 | no | no |

*Why test every outcome:* picking from memory is how members get missed.

**Step 6. Collect the "yes" outcomes.** "Exactly one head" is $\{HT, TH\}$. "At least one head" is $\{HH, HT, TH\}$.

### Faded Example: two four-sided dice

A **four-sided die** has faces 1 to 4. You roll a green one and a white one.

- **Step 1 (done):** one trial is one roll of both dice.
- **Step 2 (done):** record (green, white).
- **Step 3 (done):** the sample space is this grid. Copy it and write each sum in its cell.

| green (row) / white (column) | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| **1** |  |  |  |  |
| **2** |  |  |  |  |
| **3** |  |  |  |  |
| **4** |  |  |  |  |

> [!question] Your Step 4  
> Where does "green 4, white 1" go? Could it also go somewhere else? What does your answer tell you about overlaps?

> [!check]- Answer & Why  
> It goes in row 4, column 1, and nowhere else, because a roll has one green value and one white value. So no roll is in two cells. Row 1, column 4 is a different roll: green 1, white 4.

> [!question] Your Steps 5 and 6  
> Mark these events and count their outcomes:
>
> 1. $B$: the sum is at least 6.
> 2. $B$ AND the two dice match.
> 3. NOT $B$.

> [!check]- Answer & Why
>
> 1. $B = \{(2,4), (3,3), (4,2), (3,4), (4,3), (4,4)\}$: **6** outcomes. "At least 6" includes 6 itself, so sums 6, 7 and 8 all pass.
> 2. $\{(3,3), (4,4)\}$: **2** outcomes. AND keeps only members of $B$ that also pass the matching test.
> 3. The other **10** cells, with sums 2 to 5. NOT is taken inside the sample space of 16 cells.

---

### First-Principles Mechanism & Misconceptions

#### Why "exactly one" matters

Roll one die and try to use the list {"even", "greater than 3"}.

| Face rolled | "even"? | "greater than 3"? | Places it matches | Problem |
| --- | --- | --- | --- | --- |
| 1 | no | no | 0 | gap |
| 2 | yes | no | 1 | none |
| 3 | no | no | 0 | gap |
| 4 | yes | yes | 2 | overlap |
| 5 | no | yes | 1 | none |
| 6 | yes | yes | 2 | overlap |

The damage shows up when you tally. A gap means a trial happens and **nothing** gets a tally mark. An overlap means one trial gets **two** marks. In a proper sample space, each trial adds exactly one mark, so the tallies add up to the number of trials.

Note where the rule applies. **Outcomes** in a sample space must not overlap. **Events** may overlap freely: "even" and "greater than 3" are both fine events, and rolling a 4 makes both happen.

#### Misconception 1: "Each sum from 2 to 12 is equally likely"

**Predict.** The tempting argument: "There are 11 sums, so no sum has an advantage." Under that claim, what should the tallies for 2 and 7 look like?

**Refute.** They should be close to each other. Run the experiment:

```python
import random

random.seed(7)                      # makes your run repeatable
tally = {}
for total in range(2, 13):          # sums 2 to 12
    tally[total] = 0

for trial in range(36000):
    red = random.randint(1, 6)      # pseudo-random face, 1 to 6
    blue = random.randint(1, 6)
    tally[red + blue] += 1

for total in tally:
    print(total, tally[total])
```

The count beside 7 comes out **more than five times** the count beside 2. The claim of equal sums fails.

**Repair.** The list $\{2, 3, \dots, 12\}$ *is* a valid sample space: every roll has exactly one sum. The mistake is assuming that 11 entries on a list must behave alike. A list tells you what can happen, not how often.

The grid shows that the sums are built differently:

| Sum | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Grid cells in that event | 1 | 2 | 3 | 4 | 5 | 6 | 5 | 4 | 3 | 2 | 1 |

Turning cell counts into chances needs one more assumption about the cells, which the next unit states.

#### Misconception 2: "An event is a single outcome"

**Predict.** If this were true, how many outcomes would "the sum is 7" contain?

**Refute.** It would contain one. But $(1,6)$ and $(4,3)$ are different outcomes, and **both** make "the sum is 7" happen. The event has six members.

**Repair.** An event is a **set**, and a set can have any number of members from $S$:

| Event | Number of outcomes |
| --- | --- |
| "red 3 and blue 4" | 1 |
| "the sum is 7" | 6 |
| "the sum is 13" | 0: the empty set, which never happens |
| "the sum is at most 12" | 36: all of $S$, which always happens |

#### Boundary conditions: when the model works

- **It works** when you can state what one trial is and give every possible result exactly one place.
- **It breaks** if something possible is missing. A die that lands tilted against a book has no cell. Decide the rule in advance, for example: "a tilted die does not count, roll again."
- **It breaks** if listed outcomes overlap, such as "3 or less" and "3 or more".
- **It is too coarse** if you cannot decide whether an event happened from the outcome alone:

| Sample space for two dice | Can you mark "sum is 7"? | Can you mark "red shows 3"? |
| --- | --- | --- |
| 36 (red, blue) pairs | yes | yes |
| 11 sums | yes | **no**: knowing the sum is 7 does not tell you the red face |
| {even sum, odd sum} | **no** | **no** |

All three are sample spaces. Pick one detailed enough for every question you plan to ask.

---

### Contrasting Cases

One trial: roll one die.

| Proposed list | No gaps? | No overlaps? | Verdict | Can it express "roll a 6"? |
| --- | --- | --- | --- | --- |
| {1, 2, 3, 4, 5, 6} | yes | yes | sample space | yes |
| {even, odd} | yes | yes | sample space, coarser | no |
| {1, 2, 3, 4, 5} | **no** (6 is missing) | yes | **not** a sample space | no |
| {even, greater than 3} | **no** (1, 3) | **no** (4, 6) | **not** a sample space | no |

The first two rows show that one trial can have **more than one correct sample space**. The last two show the two ways a list can fail.

---

### Exit Check (Unassisted Production)

Answer on paper before opening any key.

> [!question] 1. Mechanism recall  
> State the two conditions a sample space must meet. For each, say what goes wrong with a tally when it fails.

> [!check]- Answer & Why
>
> - **No gaps:** every possible result has a place. With a gap, some trial gets no tally mark, so tallies add to less than the number of trials.
> - **No overlaps:** no result has two places. With an overlap, some trial gets two marks.
>
> Together: each trial gets exactly one mark. Matching totals alone does not prove the list is good, because missed and doubled marks can cancel out.

> [!question] 2. Discrimination  
> One whole number from 1 to 10 is drawn. Which lists are sample spaces?  
> (a) {below 5, above 5}  
> (b) {5 or less, 5 or more}  
> (c) {below 5, exactly 5, above 5}  
> (d) {even, odd}
>
> Then decide: can (c) express the event "the number is 8"?

> [!check]- Answer & Why
>
> - (a) No. The number 5 has no place (gap).
> - (b) No. The number 5 has two places (overlap).
> - (c) Yes. Every number has exactly one place.
> - (d) Yes. Every number is one or the other, never both.
>
> (c) cannot express "the number is 8": "above 5" does not tell you whether you drew 6, 7, 8, 9 or 10.

> [!question] 3. Novel transfer  
> Ana and Ben play one round of rock-paper-scissors. Rock beats scissors, scissors beats paper, paper beats rock, and matching choices tie.  
> Build a sample space that records both choices. Then list the outcomes in:  
> (a) "Ana wins"  
> (b) "Ana does not win"  
> (c) "Ana throws rock AND Ana wins"

> [!check]- Answer & Why  
> Write each outcome as (Ana, Ben), with R, P, S:
>
| Ana / Ben | R | P | S |
| --- | --- | --- | --- |
| **R** | tie | Ben wins | Ana wins |
| **P** | Ana wins | tie | Ben wins |
| **S** | Ben wins | Ana wins | tie |
>
> The nine cells are the sample space. The words inside describe each cell.
>
> - (a) $\{(R,S), (P,R), (S,P)\}$
> - (b) The other six cells: three ties **and** three Ben wins. "Does not win" is not the same as "loses".
> - (c) $\{(R,S)\}$. This event happens to have one member, and it is still a set.

> [!question] 4. Spiral link: sets as filters  
> On the two-dice grid, let $A$ = "sum is 7" and $B$ = "red shows 3". Without looking back at the code, describe and count:  
> (a) $A \cap B$  
> (b) $A \cup B$  
> (c) NOT $A$  
> (d) "sum is 7 AND sum is 8"

> [!check]- Answer & Why
>
> - (a) Only $(3,4)$: **1** outcome. It is in row 3 and also circled.
> - (b) The whole of row 3 plus the circled cells: **11** outcomes. The cell $(3,4)$ passes both tests but is one member of the set, so you mark it once.
> - (c) Every uncircled cell: **30** outcomes.
> - (d) **0** outcomes. One roll has one sum, so no cell passes both tests. The empty set is still an event.

**Exit gate:** you are ready to move on when you can do questions 3 and 4 without looking back, and can explain why a list of 11 sums is a valid sample space without making the sums equally likely.

---

### Retention Anchors

**Primitives**

- **Outcome:** one complete result of one trial, at your chosen level of detail.
- **Sample space:** all the outcomes, with no gaps and no overlaps.
- **Event:** a set of outcomes. It happens when the trial's outcome is a member.

**Causal edges**

- Choice of detail → which outcomes exist → which events you can express.
- Gap → a trial with no place. Overlap → a trial counted twice.
- Events are sets → AND, OR and NOT apply to them directly.

**Refuted**

- "Eleven sums, so they are equally likely." A list of outcomes does not say how often each occurs.
- "An event is one outcome." It can hold none, one, many or all of them.

**Mental picture:** the 6×6 grid with a diagonal line of circled 7s. Each cell is an outcome, the whole grid is the sample space, and any set of circles you draw is an event.

## Equally Likely Counting: Favorable Over Total

## Equally Likely Counting: Favorable Over Total

### Advance Organizer

**Position:** Chapter 1, Counting and Experiments · Unit 12 of 48.

**Prerequisite refreshers**

- **Proportion:** a part divided by a whole, so always ask "out of what?"
- **Sample space and event:** the sample space $S$ lists every outcome with no gaps or overlaps, and an event $E$ is a set of outcomes from that list.

**Problem solved:** you can estimate how often something happens by repeating it many times. In some setups you can get the number by **counting**, then use the repeats to catch mistakes in your count.

> [!question] Entry Prediction  
> Two fair coins are tossed together. (**Fair** means heads and tails have the same chance.) You can get 0, 1 or 2 heads. What is the chance of **exactly one head**? Write down a number and a one-sentence reason before continuing.

> [!check]- Answer & Why  
> **$\frac{1}{2}$.** There are four equally likely results (HH, HT, TH, TT), and two of them have exactly one head. An answer of $\frac{1}{3}$ treats "0, 1, 2 heads" as equally likely, which they are not.

### Concrete-to-Abstract Model

#### 1. Concrete: list the two coins

Call them coin A and coin B. They are two different objects, so "A heads, B tails" and "A tails, B heads" are two different outcomes.

| Outcome | Coin A | Coin B | Number of heads | In "exactly one head"? |
| --- | --- | --- | --- | --- |
| HH | H | H | 2 | no |
| HT | H | T | 1 | **yes** |
| TH | T | H | 1 | **yes** |
| TT | T | T | 0 | no |

Two of the four listed outcomes are in the event: $\frac{2}{4} = 0.5 = 50\%$.

#### 2. Why may each row count the same?

A **symmetry** is a swap that changes the names of outcomes but leaves the physical setup the same.

**Explicit assumption:** each coin is balanced, and neither coin affects the other.

- Swapping the names "heads" and "tails" on coin A changes nothing physical. It trades HH with TH, and HT with TT, so each traded pair has the same chance.
- The same swap on coin B trades HH with HT, and TH with TT.

Together, these swaps link all four outcomes, so all four have the same chance. This is the **equally-likely assumption from symmetry**.

#### 3. Picture: what merging does

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 230" width="100%" role="img">  
<title>(svg_diagram) Four equally likely outcomes merge into three unequal groups</title>  
<rect x="0" y="0" width="640" height="230" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="14" fill="`#111111`">  
<text x="20" y="22">(svg_diagram) Sample space: 4 equally likely outcomes</text>  
<g stroke="`#111111`" stroke-width="1.5">  
<rect x="20" y="34" width="150" height="50" fill="`#e8e8e8`" />  
<rect x="170" y="34" width="150" height="50" fill="`#ffd27f`" />  
<rect x="320" y="34" width="150" height="50" fill="`#ffd27f`" />  
<rect x="470" y="34" width="150" height="50" fill="`#e8e8e8`" />  
<rect x="20" y="134" width="150" height="50" fill="`#e8e8e8`" />  
<rect x="170" y="134" width="300" height="50" fill="`#ffd27f`" />  
<rect x="470" y="134" width="150" height="50" fill="`#e8e8e8`" />  
</g>  
<g text-anchor="middle">  
<text x="95" y="64">HH: 1 of 4</text>  
<text x="245" y="64">HT: 1 of 4</text>  
<text x="395" y="64">TH: 1 of 4</text>  
<text x="545" y="64">TT: 1 of 4</text>  
<text x="95" y="164">2 heads: 1 of 4</text>  
<text x="320" y="164">1 head: 2 of 4</text>  
<text x="545" y="164">0 heads: 1 of 4</text>  
</g>  
<text x="20" y="122">Grouped by number of heads: 3 groups of unequal size</text>  
<text x="20" y="214">Width shows chance. Orange marks "exactly one head".</text>  
</g>  
</svg>

#### 4. Cross-check by simulation

A **simulation** is a program that imitates the experiment many times. To **cross-check** a count is to compare it with the relative frequency (successes ÷ trials) from a simulation.

```python
import random

def one_trial():
    coin_a = random.choice(["H", "T"])   # each face has the same chance
    coin_b = random.choice(["H", "T"])   # a separate draw
    return coin_a + coin_b               # joins the letters, e.g. "HT"

random.seed(1)                           # same seed, same run
trials = 100_000
hits = 0                                 # success counter
for _ in range(trials):
    result = one_trial()
    if result == "HT" or result == "TH":
        hits += 1                        # add 1 for each success

print(hits / trials)
```

The output should lie between 0.495 and 0.505. **Working rule for this unit:** with 100,000 trials, a correct count and a correct simulation should differ by less than about 0.005.

#### 5. Abstract: the invariant

The **probability** of an event, written $P(E)$, is the value its relative frequency settles toward over many trials. When every outcome in $S$ is equally likely:

$$
P(E)=\frac{\text{number of outcomes in }E}{\text{number of outcomes in }S}
$$

This is **favorable over total**. "Favorable" means "in the event", even if the event is something bad. The invariant: **every outcome you count as 1 must have the same chance.**

```mermaid
flowchart TD
    A["Describe the experiment"] --> B["List the sample space:<br/>no gaps, no overlaps"]
    B --> C{"Does a symmetry give every<br/>listed outcome the same chance?"}
    C -- "No" --> D["Look for finer outcomes<br/>that are symmetric"]
    D -- "Found" --> B
    D -- "None exist" --> R["Counting does not apply:<br/>repeat the real experiment"]
    C -- "Yes, and I can state it" --> E["Favorable count divided<br/>by total count"]
    E --> F["Simulate many trials"]
    F --> G{"Do count and<br/>simulation agree?"}
    G -- "Yes" --> H["Count is supported,<br/>not proved"]
    G -- "No" --> I["Check the list, the<br/>symmetry and the code"]
    I --> B
```

### Worked -> Faded Practice + Misconception Repair

#### Worked example: two dice sum to 5

A red die and a blue die, each with faces 1 to 6, are rolled. Find $P(\text{sum is }5)$.

**Step 1, list.** Each cell is one outcome, and the number in it is the sum.

| Red \ Blue | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| **1** | 2 | 3 | 4 | **5** | 6 | 7 |
| **2** | 3 | 4 | **5** | 6 | 7 | 8 |
| **3** | 4 | **5** | 6 | 7 | 8 | 9 |
| **4** | **5** | 6 | 7 | 8 | 9 | 10 |
| **5** | 6 | 7 | 8 | 9 | 10 | 11 |
| **6** | 7 | 8 | 9 | 10 | 11 | 12 |

**Step 2, justify equal chances.** Each die is balanced, so its face labels are interchangeable, and neither die affects the other. All 36 cells are therefore equally likely.

**Step 3, count.** Four cells show 5, out of 36 cells: $P=\frac{4}{36}=\frac{1}{9}\approx 0.111$.

**Step 4, cross-check.**

```python
import random

def one_trial():
    red = random.randint(1, 6)    # whole number 1 to 6, each equally likely
    blue = random.randint(1, 6)
    return red + blue

random.seed(2)
trials = 100_000
hits = 0
for _ in range(trials):
    if one_trial() == 5:
        hits += 1

print(hits / trials)
```

The output should be near 0.111. A tempting wrong count says "there are 11 sums (2 to 12), so $\frac{1}{11}\approx 0.091$." The gap is about 0.020, well outside 0.005, so the simulation exposes it.

#### Faded example: sum at least 10

> [!question] Complete the missing steps  
> Using the same two dice:
>
> 1. Which cells have a sum of at least 10? Write them as (red, blue).
> 2. What is $P(\text{sum at least }10)$?
> 3. What should replace `one_trial() == 5` in the program?
> 4. What range should the output fall in?

> [!check]- Answer & Why
>
> 1. (4,6), (5,5), (6,4), (5,6), (6,5), (6,6). "At least 10" includes 10, 11 and 12.
> 2. $\frac{6}{36}=\frac{1}{6}\approx 0.167$. The six cells and the 36 cells are equally likely, so dividing the counts is valid.
> 3. `one_trial() >= 10`. The test must describe the same event you counted.
> 4. About 0.162 to 0.172. Counting three sums out of 11 would give $\frac{3}{11}\approx 0.273$, which the simulation rejects.

#### Misconception 1: "Two possibilities means 50–50"

**Counterexample:** roll one die and ask "six or not six?" There are two descriptions, but "six" covers 1 face and "not six" covers 5. So $P(\text{six})=\frac{1}{6}$, not $\frac{1}{2}$. The number of *names* you use says nothing about their chances.

#### Misconception 2: "HT and TH are the same outcome, so P(exactly one head) = 1/3"

The coins may look identical, but they are still two objects. Paint one red: HT and TH are now visibly different, and the paint (assumed not to affect balance) changes no chances. "One head" is a **group of two outcomes**. The simulation gives about 0.5, not 0.333.

#### Where it breaks: linked coins

Suppose a mechanism forces coin B to land the same way as coin A. Each coin alone is still heads half the time.

> [!question] Predict before running  
> In the two-coin program, replace the `coin_b` line with `coin_b = coin_a`. What will it print for "exactly one head"?

> [!check]- Answer & Why  
> **Exactly 0.0.** Only HH and TT can occur, so HT and TH never happen. Balanced coins are not enough: the four-outcome symmetry also needs the coins not to affect each other. Swapping names on coin B alone is no longer allowed, because B's result is tied to A's.

**What a cross-check cannot do:** `random.choice` already builds fairness into the program. The simulation checks your counting **under that assumption**. It cannot tell you whether a real coin is balanced. For that, you must toss the real coin many times.

### Exit Check (Production & Transfer)

Work all three without looking above.

> [!question] 1. Explain the cause  
> A classmate says: "If my list has no gaps and no overlaps, favorable over total always works." Give a counterexample and state the missing condition.

> [!check]- Answer & Why  
> For two fair coins, the list {0 heads, 1 head, 2 heads} has no gaps or overlaps, yet "1 head" has chance $\frac{1}{2}$, not $\frac{1}{3}$. The missing condition is that **every listed outcome is equally likely**, supported by a symmetry. Division counts each outcome as one identical share, so unequal outcomes give the wrong share.

> [!question] 2. Produce and catch an error  
> Two fair four-sided dice (faces 1 to 4) are rolled. You win if the two numbers differ by exactly 1. A classmate says: "The differences can be 0, 1, 2 or 3, so the chance is $\frac{1}{4}$."
>
> 1. List the outcomes and name the symmetry.
> 2. Compute the correct probability.
> 3. Write a simulation from a blank file that shows which answer is wrong.

> [!check]- Answer & Why  
> **Symmetry:** the four faces of each balanced die are interchangeable, and neither die affects the other. So all 16 (first, second) pairs are equally likely.
>
> **Winning pairs:** (1,2), (2,1), (2,3), (3,2), (3,4), (4,3). So $P=\frac{6}{16}=0.375$.
>
> 
>
```python
import random

def one_trial():
    first = random.randint(1, 4)
    second = random.randint(1, 4)
    return first - second

random.seed(3)
trials = 100_000
hits = 0
for _ in range(trials):
    difference = one_trial()
    if difference == 1 or difference == -1:
        hits += 1

print(hits / trials)
```
>
> The output should be about 0.370 to 0.380, far from 0.25. The classmate treated four groups of different sizes as equal outcomes. Your code may differ in wording, but it must draw two dice separately, test both directions of the difference and divide successes by trials.

> [!question] 3. Transfer to a new setup  
> A fair spinner is a circle that is half red, one quarter blue and one quarter green. A classmate says $P(\text{red})=\frac{1}{3}$ because there are three colors. Repair the list, name the symmetry and find the probability.

> [!check]- Answer & Why  
> Cut the red half into two quarters. The sectors are now {red 1, red 2, blue, green}, all the same size. If the pointer is equally free to stop in any direction, turning the circle by a quarter maps one sector onto the next, so the four are equally likely. Then $P(\text{red})=\frac{2}{4}=\frac{1}{2}$.
>
> Three colors are not three equal outcomes. This repair works because equal pieces exist. A tossed thumbtack (point up or on its side) has no obvious equal pieces, so record its relative frequency instead.

### Retention Anchors

**Core primitives**

| Idea | Meaning |
| --- | --- |
| Equally-likely assumption | A stated symmetry gives each listed outcome the same chance |
| Favorable over total | Outcomes in $E$ divided by outcomes in $S$ |
| Cross-check by simulation | Compare the count with successes ÷ trials |

**Causal edges**

- Interchangeable outcomes → equal chances → dividing counts is valid.
- Merging outcomes into groups → possibly unequal chances → wrong fraction.
- Count and simulation disagree → inspect the list, the assumption and the code.
- Count and simulation agree → support for the count, not a proof.

**Boundary conditions**

- **Applies:** a finite list of outcomes, with equal chances you can justify.
- **Breaks:** loaded or biased objects (some results favored), outcomes merged into unequal groups, or objects that affect each other in a way that makes listed outcomes unequal.
- **Before dividing, ask:** "Out of what, and why does each one count the same?"

## Counting in Stages: Trees and the Product Rule

## Counting in Stages: Trees and the Product Rule

### Advance Organizer

**Goal.** Count the results of a process that happens in several steps, without writing out every result.

**What you need from before**

- A **power** is repeated multiplication: $3^2 = 3 \times 3 = 9$.
- When all outcomes are equally likely, probability is **favorable outcomes divided by total outcomes**.

This unit helps you find that total.

**When the procedure applies.** Each outcome is built by a fixed series of **stages** (steps where one choice or draw happens). Examples are the characters of a code, or the dials on a lock.

---

> [!question] Entry Prediction  
> A bag holds three tiles: **a**, **b**, **c**. You make a 2-character code by drawing one tile, writing its letter, then drawing again. The position matters, so `ab` and `ba` are different codes.
>
> Write down a number for each case, and the calculation you used:
>
> 1. You **put the first tile back** before the second draw.
> 2. You **keep the first tile out**.

> [!check]- Answer & Why
>
> 1. **9 codes:** aa, ab, ac, ba, bb, bc, ca, cb, cc.
> 2. **6 codes:** ab, ac, ba, bc, ca, cb.
>
> A common first guess for case 1 is $3 + 3 = 6$, "three choices, then three more". The list shows 9. Each first letter can be followed by **all three** second letters, so there are three groups of three.

---

### Conceptual Why + Worked Example

#### Draw it: the counting tree

A **counting tree** is a diagram that splits once for each choice. Each line is a **branch**. Each end point is a **leaf**, and each leaf is one complete outcome.

**Case 1: the tile goes back**

```mermaid
flowchart LR
  S["start"] --> A["a"]
  S --> B["b"]
  S --> C["c"]
  A --> AA["aa"]
  A --> AB["ab"]
  A --> AC["ac"]
  B --> BA["ba"]
  B --> BB["bb"]
  B --> BC["bc"]
  C --> CA["ca"]
  C --> CB["cb"]
  C --> CC["cc"]
```

**Case 2: the tile stays out**

```mermaid
flowchart LR
  S["start"] --> A["a"]
  S --> B["b"]
  S --> C["c"]
  A --> AB["ab"]
  A --> AC["ac"]
  B --> BA["ba"]
  B --> BC["bc"]
  C --> CA["ca"]
  C --> CB["cb"]
```

#### Worked Example A: count from the tree's shape

| Step | Tile goes back | Tile stays out | Why |
| --- | --- | --- | --- |
| 1. Name the stages | draw 1, draw 2 | draw 1, draw 2 | One tree level per stage |
| 2. Choices at stage 1 | 3 | 3 | The bag is full |
| 3. Choices at stage 2, **on each branch** | 3 | 2 | A returned tile can be drawn again; a removed one cannot |
| 4. Is that number the same on every branch? | yes | yes | This permits multiplying |
| 5. Total leaves | $3 \times 3 = 9$ | $3 \times 2 = 6$ | 3 equal groups |

**Why multiply?** With the tile returned, the leaves come in 3 groups of 3:

$$
3 + 3 + 3 = 3 \times 3 = 9
$$

You do add, but you add **one group for every first choice**. You do not add the number of choices at stage 1 to the number at stage 2.

The same picture works as a grid. Rows are the first draw and columns are the second. A dash marks a code that cannot happen when the tile stays out.

| first \ second | a | b | c |
| --- | --- | --- | --- |
| **a** | aa / — | ab | ac |
| **b** | ba | bb / — | bc |
| **c** | ca | cb | cc / — |

With replacement, every row has 3 codes. Without it, every row has 2.

#### Name the ideas

- **With replacement:** the drawn item goes back, so the next stage chooses from the same **pool** (the collection you pick from).
- **Without replacement:** the item stays out, so the pool is one smaller at the next stage.
- **Multiplication principle** (also called the product rule): if stage 1 has $n_1$ choices, and **every** branch then has $n_2$ choices, and so on for $k$ stages, then

$$
\text{number of outcomes} = n_1 \times n_2 \times \cdots \times n_k
$$

The small number in $n_1$ is only a label meaning "stage 1".

#### Two misconceptions to remove

**"Add the choices at each stage."** For case 1 this gives $3 + 3 = 6$, but we listed 9 codes. This trap is sneaky because 6 is the correct answer to case 2. A familiar-looking number does not show that the method was right.

**"There are still 3 choices on the second draw."** If you drew `a` and kept it out, the bag holds only `b` and `c`. There are 2 choices.

#### Worked Example B: a tree too big to draw

A lock has 3 dials, each showing a digit from 0 to 9.

**Question 1: how many settings are there?**

- There are 3 stages, one per dial.
- Each dial has 10 choices, whatever the earlier dials show.
- Total: $10 \times 10 \times 10 = 10^3 = 1000$.

**Question 2: how many settings have three different digits?**

- Dial 1 has 10 choices.
- Dial 2 has 9, because one digit is already used.
- Dial 3 has 8, because two digits are used.
- Total: $10 \times 9 \times 8 = 720$.

**Question 3: what is the probability of three different digits?**  
Assume each dial is spun so that all ten digits are equally likely, and no dial affects another. Symmetry then makes all 1000 settings equally likely:

$$
\frac{720}{1000} = 0.72 = 72\%
$$

**The pattern.** Drawing $k$ times from $n$ items with replacement gives $n^k$. Without replacement, the factors go down: $n$, then $n-1$, then $n-2$. If you empty the three-tile bag, you get $3 \times 2 \times 1 = 3!$, the factorial you met earlier.

#### Check the count by simulation

This script draws codes at random many times and keeps track of which ones appear. A **set** is a Python collection that keeps only one copy of each item.

```python
import random

random.seed(1)
with_back = set()
without_back = set()

for trial in range(10000):
    first = random.choice("abc")
    second = random.choice("abc")         # first tile was returned
    with_back.add(first + second)

    first = random.choice("abc")
    left = "abc".replace(first, "")       # remove the drawn letter
    second = random.choice(left)
    without_back.add(first + second)

print(len(with_back), len(without_back))  # len = number of items
```

Expected output: `9 6`

This supports the tree. It is not a proof, because a simulation can miss an outcome that never happens to be drawn. With 10,000 trials and so few codes, a miss is practically impossible. The tree gives the reason the counts must be 9 and 6.

---

### Faded Example

> [!question] Fill in the missing steps  
> A club has 5 members. It fills three jobs in turn: president, then secretary, then treasurer. **Nobody may hold two jobs.** How many ways can the jobs be filled?
>
> 1. Stages: president, secretary, treasurer (3 stages).
> 2. President: 5 choices.
> 3. Secretary: ____ choices, because ____.
> 4. Treasurer: ____ choices, because ____.
> 5. Total: ____ × ____ × ____ = ____.
> 6. The rule changes so that one person **may** hold several jobs. New total: ____.

> [!check]- Answer & Why  
> 3. **4**, because the president is no longer available.  
> 4. **3**, because two different members are already used.  
> 5. $5 \times 4 \times 3 = 60$. Different presidents leave different people available, but there are always **4** of them, and then **3**. Equal numbers are what the rule needs.  
> 6. $5^3 = 125$. Every job can go to any of the 5 members, so this is choosing with replacement.
>
> If you got 12, you added $5 + 4 + 3$. Each president needs a whole set of secretary choices, so the groups multiply.

---

### Boundary Conditions & Failure Modes

#### 1. Branches offer different numbers of choices

A stall sells rice with egg, tofu or fish. It sells noodles with only egg or tofu.

```mermaid
flowchart LR
  S["start"] --> R["rice"]
  S --> N["noodles"]
  R --> R1["rice + egg"]
  R --> R2["rice + tofu"]
  R --> R3["rice + fish"]
  N --> N1["noodles + egg"]
  N --> N2["noodles + tofu"]
```

"2 bases × 3 toppings = 6" counts noodles with fish, which is not sold. Count each branch separately, then add the groups: $3 + 2 = 5$.

What matters is **how many** choices each branch has, not **which** choices. In the tile example without replacement, the branches offered different letters but always 2 of them, so multiplying was valid.

#### 2. Counting leaves does not make them equally likely

A dropped thumbtack lands "point up" or "on its side". That is 2 leaves, but the two shapes are not symmetrical, so you cannot claim each has probability $\frac{1}{2}$. The tree tells you what can happen. Equal likelihood needs a separate reason.

#### 3. Different leaves must mean different results for your question

The tree treats `ab` and `ba` as two leaves. That is right for a code. If your question only asks **which two tiles** you hold, those leaves describe the same result, and the leaf count is too big. The next unit deals with this.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] A. Unassisted problem  
> A machine makes a label. It draws **one letter** from tiles P, Q, R, S. It then draws **two digits**, one at a time, from tiles 1, 2, 3, 4, 5, **keeping the first digit tile out**. Every tile in a bag is equally likely to be drawn.
>
> 1. How many labels are possible? Justify the number of choices at each stage.
> 2. What is the probability that a label ends in 5? Say why you may use favorable over total.

> [!check]- Answer & Why  
> **1.** $4 \times 5 \times 4 = 80$.
>
> - The letter has 4 choices.
> - The first digit has 5 choices. Drawing a letter does not change the digit bag.
> - The second digit has 4 choices, because one digit tile was kept out.
>
> **2.** For a label ending in 5, there are 4 letters, then 4 first digits (1 to 4), then 1 last digit (5): $4 \times 4 \times 1 = 16$.
>
> $$
> \frac{16}{80} = 0.2 = 20\%
> $$
>
> Favorable over total is allowed because at every stage the tiles are equally likely, and every branch has the same number of them. No complete label is favored over another.
>
> **Common errors:** 100 means you treated the digits as returned. 13 means you added the stages.

> [!question] B. Transfer to a new case  
> Make 2-letter codes from a, b, c. **Only `a` may appear twice.** So `aa` is allowed, but `bb` and `cc` are not.
>
> How many codes are there? Can you use one single product? Explain.

> [!check]- Answer & Why  
> **7 codes.**
>
> - First letter `a`: the second can be a, b or c (3 codes).
> - First letter `b`: the second can be a or c (2 codes).
> - First letter `c`: the second can be a or b (2 codes).
>
> Total: $3 + 2 + 2 = 7$.
>
> No single product of stage choices works, because the branches do not all have the same number of choices. $3 \times 3 = 9$ includes the banned `bb` and `cc`. $3 \times 2 = 6$ misses `aa`.
>
> You can still multiply **within equal branches**: the `b` and `c` branches give $2 \times 2 = 4$, and adding the 3 from the `a` branch gives 7.

---

### Retention Anchors

**Decision triggers**

| Ask yourself | If yes |
| --- | --- |
| Is each outcome built in stages? | Picture a tree |
| Does every branch have the same number of next choices? | Multiply |
| Do the numbers differ between branches? | Count the branches separately, then add the group totals |
| Is the drawn item unavailable afterwards? | Reduce the choices for later draws from that pool |

**Invariant.** Each leaf is exactly one complete path, and every allowed path appears once.

**Error traps**

- **Adding stage choices:** "3, then 3" means 3 groups of 3, which is 9.
- **Forgetting the removed item:** ask what is in the pool **now**.
- **Assuming leaves are equally likely:** counting them is not enough; state why.

**One-line recall.** Count the choices at each stage, check that every branch matches, then multiply.

## Does Order Matter? Arrangements and Selections

## Does Order Matter? Arrangements and Selections

### Advance Organizer

**Goal.** You will count the ways to pick items from a group, decide whether the order of picking changes the result, and use that count in a probability.

**Refresher (Counting in Stages).** When a choice happens in stages, multiply the number of options at each stage. *Without replacement* means a picked item is not put back, so the next stage has one option fewer.

**When this procedure applies:**

- The items are **distinct**, meaning you can tell every one apart.
- Each item can be picked **at most once**.
- You pick $k$ items out of $n$.

> [!question] Entry Prediction  
> Four people are available: A, B, C and D.
>
> 1. You pick a **president**, then a **treasurer**. How many different results are there?
> 2. You pick a **2-person clean-up team**. How many different results are there?
>
> Both involve "pick 2 of 4". Will the two counts match? Write your guess before opening the answer.

> [!check]- Answer & Why
>
> 1. **12 results.** There are 4 choices for president, then 3 for treasurer: $4 \times 3 = 12$.
> 2. **6 results.** "A then B" and "B then A" put the same two people on the team.
>
> The naive step is to write $4 \times 3$ for both. That product counts *picking sequences*. For the team, it counts every team twice.

### Conceptual Why + Worked Example

#### Concrete: list everything

Here is every 2-person team from {A, B, C, D}, beside the orders in which it could be picked.

| Team (order ignored) | Picking orders (order recorded) | Orders per team |
| --- | --- | --- |
| {A, B} | (A, B), (B, A) | 2 |
| {A, C} | (A, C), (C, A) | 2 |
| {A, D} | (A, D), (D, A) | 2 |
| {B, C} | (B, C), (C, B) | 2 |
| {B, D} | (B, D), (D, B) | 2 |
| {C, D} | (C, D), (D, C) | 2 |
| **6 teams** | **12 picking orders** |  |

Curly braces `{ }` mean order is ignored. Round brackets `( )` mean order is recorded.

#### Representational: see the grouping

**Picking orders grouped into teams (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 310" role="img" aria-label="Twelve ordered pairs grouped into six teams (svg_diagram)">  
<title>Twelve ordered pairs grouped into six teams (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="310" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="15" text-anchor="middle" fill="`#111111`">  
<text x="320" y="24" font-weight="bold">Each team collects exactly 2 picking orders</text>  
<g fill="none" stroke="`#777777`">  
<rect x="15" y="40" width="190" height="105" rx="8" />  
<rect x="225" y="40" width="190" height="105" rx="8" />  
<rect x="435" y="40" width="190" height="105" rx="8" />  
<rect x="15" y="160" width="190" height="105" rx="8" />  
<rect x="225" y="160" width="190" height="105" rx="8" />  
<rect x="435" y="160" width="190" height="105" rx="8" />  
<path d="M65 78 L110 105 L155 78 M275 78 L320 105 L365 78 M485 78 L530 105 L575 78 M65 198 L110 225 L155 198 M275 198 L320 225 L365 198 M485 198 L530 225 L575 198" />  
</g>  
<text x="65" y="70">(A, B)</text><text x="155" y="70">(B, A)</text><text x="110" y="128" font-weight="bold">team {A, B}</text>  
<text x="275" y="70">(A, C)</text><text x="365" y="70">(C, A)</text><text x="320" y="128" font-weight="bold">team {A, C}</text>  
<text x="485" y="70">(A, D)</text><text x="575" y="70">(D, A)</text><text x="530" y="128" font-weight="bold">team {A, D}</text>  
<text x="65" y="190">(B, C)</text><text x="155" y="190">(C, B)</text><text x="110" y="248" font-weight="bold">team {B, C}</text>  
<text x="275" y="190">(B, D)</text><text x="365" y="190">(D, B)</text><text x="320" y="248" font-weight="bold">team {B, D}</text>  
<text x="485" y="190">(C, D)</text><text x="575" y="190">(D, C)</text><text x="530" y="248" font-weight="bold">team {C, D}</text>  
<text x="320" y="293">12 picking orders ÷ 2 orders per team = 6 teams</text>  
</g>  
</svg>

Division works here for one reason: **every team was counted the same number of times.**

#### Abstract: name the two counts

An **ordered arrangement** is a pick where the order or position matters. Picking $k$ of $n$ distinct items:

$$
\text{ordered count} = n \times (n-1) \times \dots \ (k \text{ factors}) = \frac{n!}{(n-k)!}
$$

For president and treasurer: $\frac{4!}{2!} = \frac{24}{2} = 12$. The division cancels the stages you never performed.

An **unordered selection** is a pick where only *who is in the group* matters. A group of $k$ items can be lined up in $k!$ orders, so the ordered count includes each group $k!$ times. Divide that repetition out.

The result is called **"n choose k"**, written $C(n,k)$ or $\binom{n}{k}$:

$$
C(n,k) = \frac{\text{ordered count}}{\text{orders per group}} = \frac{n!}{(n-k)!\,k!}
$$

Check against the list: $C(4,2) = \frac{24}{2 \times 2} = 6$. ✓

#### The swap test

Take one result, swap two of the picked items, and ask: **is this a different result?**

| Situation | Swap changes the result? | Count with |
| --- | --- | --- |
| Gold and silver medals | Yes | Ordered |
| Two equal tickets given to two friends | No | Unordered |
| A code with no repeated digit | Yes, 27 and 72 differ | Ordered |
| A hand of cards | No | Unordered |

**Misconception: "order always matters" (or "never matters").** Neither is true. The same four people gave 12 results for two named jobs and 6 for a team. The *question* decides, not the items.

#### Worked Example: a probability

**Problem.** Six students (Ana, Ben, Cal, Dee, Eli, Fay) put their names in a hat. Three names are drawn to form a team. What is the probability that Ana and Ben are both on it?

**Step 1: State the assumption.** The hat is well mixed and no name is favored, so every 3-person team is equally likely. *Why:* favorable-over-total only works with equally likely outcomes.

**Step 2: Apply the swap test.** Drawing Ana then Ben gives the same team as Ben then Ana. *So:* count unordered teams.

**Step 3: Count all teams.**

$$
C(6,3) = \frac{6 \times 5 \times 4}{3!} = \frac{120}{6} = 20
$$

*Why divide by 6:* each team of three can be drawn in $3! = 6$ orders.

**Step 4: Count favorable teams.** Ana and Ben take two places. One place remains, and 4 students can fill it: $C(4,1) = 4$.

**Step 5: Divide, using the same kind of outcome top and bottom.**

$$
\frac{4 \text{ favorable teams}}{20 \text{ teams}} = 0.2
$$

#### Same problem, counted with order

You may count picking orders instead, **if you do it in both places**.

| Convention | Favorable | Total | Result |
| --- | --- | --- | --- |
| Unordered / unordered | 4 | 20 | **0.2** ✓ |
| Ordered / ordered | $4 \times 3! = 24$ | $6 \times 5 \times 4 = 120$ | **0.2** ✓ |
| Unordered / ordered ✗ | 4 | 120 | about 0.033, too small |
| Ordered / unordered ✗ | 24 | 20 | 1.2, a part bigger than its whole |

**Misconception: "I can divide an ordered count by an unordered total."** A proportion needs the part and the whole to count the same kind of thing. A mixed fraction does not always look impossible: the 0.033 looks believable and is still wrong.

#### Cross-check by listing and simulation

`combinations` lists each unordered group once. `random.sample` draws different names, without replacement.

```python
import random
from itertools import combinations

people = ["Ana", "Ben", "Cal", "Dee", "Eli", "Fay"]

# Exact listing
total = 0
favorable = 0
for team in combinations(people, 3):
    total = total + 1
    if "Ana" in team and "Ben" in team:
        favorable = favorable + 1
print(favorable, "/", total)

# Simulation
random.seed(7)
trials = 100_000
hits = 0
for i in range(trials):
    team = random.sample(people, 3)
    if "Ana" in team and "Ben" in team:
        hits = hits + 1
print(hits / trials)
```

[Inference] This script was not executed while writing the unit. By the counting above, the first line should read `4 / 20`, and the second should be close to 0.2.

### Faded Example

> [!question] Fill in the blanks  
> You have 5 different books: V, W, X, Y, Z. All picks are random, with every possible result equally likely.
>
> **Part A: put 3 books in a bag.**
>
> 1. Does swapping two picks change the bag? ____
> 2. Picking orders: $5 \times 4 \times 3 =$ ____
> 3. Orders per bag: ____
> 4. Number of bags: ____
> 5. Bags containing V: $C($____$,$ ____$) =$ ____
> 6. Probability that V is in the bag: ____
>
> **Part B: place 3 books on a shelf, in a left, middle and right slot.**
>
> 1. Does swapping two books change the shelf? ____
> 2. Total shelves: ____
> 3. Shelves with V on the left: ____
> 4. Probability that V is on the left: ____

> [!check]- Answer & Why  
> **Part A**
>
> 1. **No.** A bag records only which books are inside.
> 2. **60.**
> 3. $3! = 6$.
> 4. $60 / 6 = 10$.
> 5. $C(4,2) = 6$. V already holds one place, so choose the other 2 books from the remaining 4.
> 6. $6/10 = 0.6$.
>
> **Part B**
>
> 1. **Yes.** The slots are different positions.
> 2. **60.** Do not divide, because each order is its own shelf.
> 3. $4 \times 3 = 12$. V is fixed on the left, then fill the middle and right.
> 4. $12/60 = 0.2$.
>
> The same five books needed different conventions because the questions recorded different information.

### Boundary Conditions & Failure Modes

#### 1. Items can repeat

Pick a letter from {A, B, C, D}, **put it back**, and pick again. The product rule gives $4 \times 4 = 16$ equally likely ordered results.

Dividing by $2!$ suggests 8 unordered results. Listing them gives **10**:

AA, AB, AC, AD, BB, BC, BD, CC, CD, DD

| Unordered result | Ordered results behind it | Probability |
| --- | --- | --- |
| AA | (A, A) only | $1/16$ |
| AB | (A, B) and (B, A) | $2/16$ |

The groups have **unequal sizes**, so dividing by $k!$ fails. The 10 unordered results are also not equally likely, so "1 out of 10" is wrong. Compute the probability from the 16 ordered results.

#### 2. Items are indistinguishable

How many different words can you make from the letters O, O, K?

The formula $3! = 6$ treats the two O's as if they were different. The actual list has **3** words: OOK, OKO, KOO. Before using $n!$, check that all $n$ items can be told apart.

#### 3. Other limits

- **Unequal chances.** If some names have extra slips in the hat, $C(n,k)$ still counts the possible teams, but favorable-over-total no longer gives the probability.
- **Picking more than you have.** Without replacement, you cannot pick $k > n$ items. These formulas are for $0 \le k \le n$.
- **Edge values.** Because $0! = 1$, $C(n,0) = 1$ (one empty group) and $C(n,n) = 1$ (take everyone).

### Exit Check (Unassisted Problem & Transfer)

Work each one on paper before opening its key.

> [!question] Problem 1: Unassisted  
> Cards numbered 1 to 7 are shuffled, and 2 are drawn together. What is the probability that both are odd? State your assumption, then check your answer using the other order convention.

> [!check]- Answer & Why  
> **Assumption:** the shuffle is fair, so every pair of cards is equally likely.
>
> **Unordered** (cards drawn together have no order):
>
> - Total: $C(7,2) = \frac{7 \times 6}{2} = 21$
> - Favorable: the odd cards are 1, 3, 5, 7, so $C(4,2) = \frac{4 \times 3}{2} = 6$
> - Probability: $6/21 = 2/7 \approx 0.286$
>
> **Ordered check:** $\frac{4 \times 3}{7 \times 6} = \frac{12}{42} = 2/7$. ✓
>
> Both work because the top and bottom use the same convention.

> [!question] Problem 2: Transfer (mixed roles)  
> From 5 people, including Dee, you randomly choose **1 presenter** and **2 note-takers**. The note-takers have identical jobs, and nobody holds two jobs. Every possible assignment is equally likely.
>
> 1. How many assignments are there?
> 2. What is the probability that Dee is a note-taker?

> [!check]- Answer & Why  
> Order matters *between* the two kinds of job, but not *within* the note-takers.
>
> 1. Choose the presenter, then the pair: $5 \times C(4,2) = 5 \times 6 = 30$.
> 2. With Dee as a note-taker, choose the other note-taker (4 ways), then the presenter from the 3 people left (3 ways): $4 \times 3 = 12$.
>
> Probability: $12/30 = 0.4$. This makes sense: 2 of the 5 people become note-takers, and no person is favored.
>
> Using $5 \times 4 \times 3 = 60$ as the number of assignments would count each note-taker pair twice.

> [!question] Problem 3: Find the flaw  
> Two fair four-sided dice, each numbered 1 to 4, are rolled. A student says: "Order does not matter, so there are 10 possible results. The chance of getting a 1 and a 2 is $1/10$." Find the error and give the correct probability.

> [!check]- Answer & Why  
> Numbers can **repeat**, and the 10 unordered results are not equally likely.
>
> Picture one red die and one blue die. There are $4 \times 4 = 16$ equally likely ordered results. A 1 and a 2 appear as (1, 2) or (2, 1), so the probability is $2/16 = 0.125$.
>
> A double such as (1, 1) appears only once in the 16. The student treated it as being just as likely as a 1 and a 2.

### Retention Anchors

**Decision path**

```mermaid
flowchart TD
    A{"Can items repeat, or are some identical?"}
    A -->|Yes| B["Do not divide by k!. List the cases and check which are equally likely"]
    A -->|No| C{"Does swapping picks change the result?"}
    C -->|Yes| D["Ordered: n! / (n-k)!"]
    C -->|No| E["Unordered: n! / ((n-k)! k!)"]
    C -->|Only between some roles| F["Count role by role in stages"]
    D --> G["Use the same convention in numerator and denominator"]
    E --> G
    F --> G
```

**Triggers**

- Named jobs, ranks, positions or codes usually signal that order matters.
- Teams, hands, committees or "drawn together" usually signal that it does not.
- Treat these words as hints, and confirm with the swap test.

**Invariants**

- Ordered count $= C(n,k) \times k!$
- Dividing is valid only when every group was counted equally often.
- Favorable and total must count the same kind of outcome, and those outcomes must be equally likely.

**Error traps**

- Writing $n \times (n-1)$ for a team and forgetting to divide.
- Dividing by $k!$ when the positions are different.
- Mixing an ordered numerator with an unordered denominator.
- Dividing by $k!$ when items can repeat.

**If you forget the formula**, rebuild it from the small case: 4 people give $4 \times 3 = 12$ picking orders, each team appears $2! = 2$ times, so there are 6 teams.

**Next:** the Birthday and Hash-Collision Experiment, where you will use counting and simulation to study repeated values.

## The Birthday and Hash-Collision Experiment

## The Birthday and Hash-Collision Experiment

### Advance Organizer

**Where you are.** You are in Chapter 1, where probabilities come from counting and experiments.

**What you need**

- **Trial functions, tallies and seeds:** a function performs one experiment, a loop repeats it and counts successes, and a seed makes the random run repeatable.
- **Product rule:** if a choice is made in stages, multiply the number of options at each stage.
- **Favorable over total:** when all outcomes are equally likely, probability is the number you care about divided by the number possible.

**The problem.** A program files usernames into numbered slots. How likely is it that **two of them land in the same slot**?

**Four words for this unit**

- A **bucket** is one numbered slot.
- A **key** is the thing being filed, such as a username.
- A **hash function** is a rule that turns a key into a bucket number.
- A **collision** (or **match**) is two keys getting the same bucket.

Birthdays have the same structure: people are the keys, and the 365 days are the buckets. We ignore February 29.

> [!question] Entry Prediction  
> A room holds 23 people. Commit to an answer for each before reading on.
>
> 1. In about what share of such rooms do at least two people share a birthday: 6%, 25% or 50%?
> 2. Is that the same as the share of rooms where someone shares **your** birthday (you are one of the 23)?

> [!check]- Answer & Why
>
> 1. About **50%**. There are 253 different pairs of people in the room, and any one of them can produce the match.
> 2. **No.** Only 22 pairs include you, and that share is about **6%**. The sections below build both numbers.

### Concrete-to-Abstract Model

#### Step 1: Run the experiment

One trial fills one room. Each person gets a pseudo-random day, and we ask whether any day has appeared twice.

```python
import random

def has_match(n, buckets):
    seen = []                              # values used so far
    for person in range(n):                # one turn per person
        value = random.randrange(buckets)  # a whole number from 0 to buckets-1
        if value in seen:                  # has someone already got it?
            return True                    # yes: this room has a match
        seen.append(value)                 # no: add it to the list
    return False                           # everyone was different

random.seed(1)
hits = 0
trials = 100000
for t in range(trials):
    if has_match(23, 365):
        hits = hits + 1
print(hits / trials)
```

Run with Python 3.12, this printed `0.50781`: about 50,800 of 100,000 rooms had a match. Other seeds or Python versions may give slightly different digits.

#### Step 2: Shrink it until you can see everything

Take **2 people and 3 possible days** (A, B, C). An **assignment** is one complete list of who got what. There are $3 \times 3 = 9$ of them.

| First person ↓ / Second → | A | B | C |
| --- | --- | --- | --- |
| **A** | **match** | different | different |
| **B** | different | **match** | different |
| **C** | different | different | **match** |

Three of the 9 cells are matches, so the probability is $3/9$.

That division needs a stated condition, called the **all-assignments-equally-likely assumption**: every one of the complete lists has the same chance. It is reasonable when:

- each value is equally likely for each person, **and**
- no one's value influences anyone else's.

In the code, we build this assumption in by calling `randrange` afresh for each person. For real birthdays or a real hash function, it is something to check.

#### Step 3: Count "at least one" the easy way

Now take **3 keys and 5 buckets**. There are $5 \times 5 \times 5 = 125$ assignments.

"At least one match" covers several patterns: keys 1 and 2 match, or 1 and 3, or 2 and 3, or all three. Counting these directly is fiddly.

The opposite group, **no match at all**, is a single pattern:

- key 1 has 5 choices,
- key 2 must avoid it, leaving 4,
- key 3 must avoid both, leaving 3.

So there are $5 \times 4 \times 3 = 60$ no-match assignments. Every assignment either has a match or does not, so $125 - 60 = 65$ have **at least one**. The probability is $65/125 = 0.52$.

This is **"at least one" by counting the complement**: count everything, then remove the cases with none.

#### Step 4: The structure and the invariant

```mermaid
flowchart TD
    A["n keys, N buckets"] --> B["All assignments: N multiplied by itself n times"]
    B --> C["No match: N x (N-1) x ... , n factors"]
    B --> D["At least one match: all minus no-match"]
    C --> D
    D --> E["Divide by all assignments (needs: all equally likely)"]
```

The **invariant** (what stays true whatever the numbers) is:

$$
\text{assignments with a match} = \text{all assignments} - \text{assignments with no match}
$$

With equally likely assignments:

$$
P(\text{at least one match}) = \frac{N^n - N(N-1)\cdots(N-n+1)}{N^n}
$$

Here $N$ is the number of buckets and $n$ is the number of keys.

> [!question] Checkpoint  
> Three keys go into only 2 buckets. Without the formula, how many assignments have no match? What is the probability of a match?

> [!check]- Answer & Why  
> **Zero** assignments have no match, so the probability is **1**. The first two keys can use up both buckets, leaving the third with 0 unused choices: $2 \times 1 \times 0 = 0$. Whenever there are more keys than buckets, a match is forced.

### Worked → Faded Practice + Misconception Repair

#### Worked example: 4 keys, 10 buckets

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Count everything | $10^4 = 10{,}000$ | Each key has 10 choices; repeats are allowed. |
| 2. Count no match | $10 \times 9 \times 8 \times 7 = 5{,}040$ | Each new key must avoid the buckets already used. |
| 3. Count at least one | $10{,}000 - 5{,}040 = 4{,}960$ | What remains has one or more matches. |
| 4. Divide | $4{,}960 / 10{,}000 = 0.496$ | All 10,000 assignments are taken as equally likely. |

**Cross-check:** calling `has_match(4, 10)` in the same 100,000-trial loop with seed 1 gave `0.49559`, close to 0.496.

For large numbers, rearrange the no-match share into small fractions so you never build huge numbers:

$$
\frac{10 \times 9 \times 8 \times 7}{10 \times 10 \times 10 \times 10} = \frac{10}{10} \times \frac{9}{10} \times \frac{8}{10} \times \frac{7}{10} = 0.504
$$

Then $1 - 0.504 = 0.496$. The same method gives these values for 365 days:

| People | Pairs | Probability of some match |
| --- | --- | --- |
| 2 | 1 | 0.0027 |
| 3 | 3 | 0.0082 |
| 22 | 231 | 0.476 |
| 23 | 253 | 0.507 |
| 57 | 1,596 | 0.990 |

#### Faded example: your turn

> [!question] Fill the gaps: 5 keys, 20 buckets
>
> 1. All assignments: $20^{\square} = \square$
> 2. No match: $20 \times 19 \times \square \times \square \times \square = \square$
> 3. At least one match: $\square - \square = \square$
> 4. Probability: $\square$

> [!check]- Answer & Why
>
> 1. $20^5 = 3{,}200{,}000$, since there are five keys with 20 choices each.
> 2. $20 \times 19 \times 18 \times 17 \times 16 = 1{,}860{,}480$, since each key avoids all earlier buckets.
> 3. $3{,}200{,}000 - 1{,}860{,}480 = 1{,}339{,}520$
> 4. $1{,}339{,}520 / 3{,}200{,}000 = 0.4186$
>
> Only 5 keys in 20 buckets already gives about a 42% chance of a collision.

#### Misconception 1: "The chance is about n/365"

This treats each person as claiming one new slice of the calendar, with a single target to hit. Test it at the extreme: with $n = 365$ it says a match is **certain**. But 365 people could all have different birthdays. At $n = 366$ it gives a number above 1, which no probability can be.

The thing that grows quickly is the number of **pairs**, $\binom{n}{2}$. For 23 people:

$$
\binom{23}{2} = \frac{23 \times 22}{2} = 253
$$

But do not replace one shortcut with another: $253/365$ is **not** the answer either. One room can contain several matching pairs, so counting pair by pair counts that room more than once.

#### Misconception 2: "Some pair matches" means "someone matches mine"

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 250" role="img" style="max-width:100%;height:auto" font-family="sans-serif" font-size="14" fill="currentColor">  
<title>Any pair versus pairs that include me (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1.5" fill="none">  
<path d="M130 55L206 110L177 200L83 200L54 110Z M130 55L177 200L54 110L206 110L83 200Z" />  
<path d="M390 55L466 110M390 55L437 200M390 55L343 200M390 55L314 110" />  
<path stroke-dasharray="3 5" opacity="0.3" d="M466 110L437 200L343 200L314 110L466 110L343 200M314 110L437 200" />  
</g>  
<g>  
<circle cx="130" cy="55" r="7" /><circle cx="206" cy="110" r="7" /><circle cx="177" cy="200" r="7" /><circle cx="83" cy="200" r="7" /><circle cx="54" cy="110" r="7" />  
<circle cx="390" cy="55" r="10" /><circle cx="466" cy="110" r="7" /><circle cx="437" cy="200" r="7" /><circle cx="343" cy="200" r="7" /><circle cx="314" cy="110" r="7" />  
</g>  
<g text-anchor="middle">  
<text x="390" y="37">me</text>  
<text x="130" y="232">Any pair: 10 chances</text>  
<text x="390" y="232">Shares mine: 4 chances</text>  
<text x="260" y="18">(svg_diagram) 5 people</text>  
</g>  
</svg>

**Any-pair match** asks whether *some* two people agree on *any* value. **Specific match** asks whether someone hits *one particular* value, mine.

Compare them with 3 people and 5 days:

| Question | Count with none | Probability of at least one |
| --- | --- | --- |
| Any pair | $5 \times 4 \times 3 = 60$ of 125 | $65/125 = 0.52$ |
| Shares mine (my day fixed) | $4 \times 4 = 16$ of 25 | $9/25 = 0.36$ |

In the second row, the other two people only have to avoid **my** day. They may match each other, so each has 4 choices.

For 23 people and 365 days, "shares mine" is $1 - (364/365)^{22} \approx 0.059$. It takes **253 other people** to push it just past one half.

> [!question] Fill the gaps: simulate "shares mine"
>
> 
>
```python
def shares_mine(n, buckets):
    mine = random.randrange(buckets)
    for other in range(____):
        if random.randrange(buckets) == ____:
            return True
    return ____
```

> [!check]- Answer & Why  
> The blanks are `n - 1`, `mine` and `False`. There are `n - 1` people besides me. Each is compared only with `mine`, so no `seen` list is needed. `False` is returned after everyone has been checked without a hit. With `n = 23`, 100,000 trials and seed 1, this gave `0.05877`.

#### Boundary: when the assumption breaks

**Uneven values.** Suppose 2 keys go into buckets A and B, but A is favored 3 to 1. Picture 4 equally likely **tickets**: A, A, A, B. Two keys, each drawing a ticket and putting it back, give $4 \times 4 = 16$ equally likely ticket assignments.

- Both in A: $3 \times 3 = 9$
- Both in B: $1 \times 1 = 1$
- Match: $10/16 = 0.625$

With one ticket per bucket, the match probability is only $2/4 = 0.5$.

For birthdays, give days 0–99 two tickets each and all other days one. This example is invented to show the effect; it is not real birth data.

```python
tickets = list(range(365)) + list(range(100))   # days 0-99 appear twice
value = random.choice(tickets)                  # replaces randrange in has_match
```

With seed 1 and 100,000 rooms of 23, this gave `0.54848`, up from `0.50781`.

It is a proven result that when choices do not influence one another, unevenness never lowers the chance of some match. These examples illustrate that result but do not prove it.

**One choice influences another.** Now the direction depends on the kind of influence.

| Situation (23 people or keys, 365 buckets) | Probability of a match | Reason |
| --- | --- | --- |
| The room includes twins born on the same day | 1 | One value fixes another. |
| Each key is given the next unused bucket | 0 | The rule prevents repeats. |

In both cases, $365^{23}$ equally likely assignments is the wrong description. Change the count or the simulation to match how values are actually produced.

### Exit Check (Production & Transfer)

Work without looking back.

> [!question] 1. Explain the cause  
> Why can 23 people give about a 50% chance of a shared birthday, when 23 is only about 6% of 365?

> [!check]- Answer & Why  
> A match can come from any pair, and 23 people form 253 pairs. Put another way, each new person must avoid **all** the days already used for the room to stay match-free. The ratio $23/365$ ignores these growing restrictions. The figure near 6% answers a different question: whether someone shares one specific person's birthday.

> [!question] 2. New case: access codes  
> A system gives each of 4 users a code from 00 to 99. All assignments are equally likely.
>
> - (a) By hand, find the probability that some two users get the same code.
> - (b) You are one of the 4. Find the probability that someone gets **your** code.

> [!check]- Answer & Why  
> **(a)** All: $100^4 = 100{,}000{,}000$. No match: $100 \times 99 \times 98 \times 97 = 94{,}109{,}400$. At least one: $5{,}890{,}600$. Probability: about **0.0589**.
>
> **(b)** The other three have $100^3 = 1{,}000{,}000$ assignments, and $99^3 = 970{,}299$ avoid your code. That leaves $29{,}701$, so the probability is about **0.0297**.
>
> (a) allows any of 6 pairs to match. (b) allows only the 3 pairs that include you.

> [!question] 3. Write it from a blank file  
> Write a program that estimates 2(a). Then state what result you expect it to be near.

> [!check]- Answer & Why
>
> 
>
```python
import random

def one_trial():
    seen = []
    for user in range(4):
        code = random.randrange(100)
        if code in seen:
            return True
        seen.append(code)
    return False

random.seed(1)
hits = 0
for t in range(100000):
    if one_trial():
        hits = hits + 1
print(hits / 100000)
```
>
> The result should be near **0.059**. The essential parts are a fresh list for each trial, checking before appending, and dividing successes by trials. If `seen` were created outside the function, codes from earlier rooms would leak into later ones.

> [!question] 4. Transfer the counting move  
> You roll a fair six-sided die 4 times, with no roll affecting another. What is the probability of **at least one six**?

> [!check]- Answer & Why  
> All sequences: $6^4 = 1{,}296$. Sequences with no six: $5^4 = 625$. At least one: $671$. Probability: $671/1296 \approx$ **0.518**. The shortcut $4/6$ counts sequences with several sixes more than once.

> [!question] 5. Defend the model  
> The code system is changed so that some codes come up more often than others, with no user's draw affecting another's. What happens to 2(a)? What if the system instead gives out codes in order: 00, 01, 02, 03?

> [!check]- Answer & Why  
> With uneven codes, the chance of a match does not fall, and in general it rises because draws crowd into the favored codes. The count $100 \times 99 \times 98 \times 97$ over $100^4$ no longer applies.
>
> With codes given in order, the chance is **0**, because the rule prevents any user from repeating an earlier code.

**Ready to move on?** You should be able to answer all five and explain each subtraction in words. If question 2 was difficult, redo the 3-person, 5-day table. If question 3 was difficult, rebuild the trial function one line at a time.

### Retention Anchors

**Core primitives**

- **At least one** = all assignments − assignments with none.
- **Any-pair match:** any two may agree. With no match, the choices are $N, N-1, N-2, \ldots$
- **Specific match:** others must hit one chosen value. With no match, each has $N-1$ choices.
- **All assignments equally likely:** this is what permits dividing one count by another here.

**Causal edges**

- More keys → many more pairs → more opportunities for a collision.
- Each used bucket → one fewer safe bucket for the next key.
- Uneven values, without influence between draws → crowding → collision chance does not fall.
- Influence between choices → collisions may become more or less likely.

**Boundary conditions**

- More keys than buckets forces a collision, however values are assigned.
- $n \le N$ does not guarantee that all values differ.
- The formula above applies to equally likely values with no choice influencing another.
- A simulation tests the rules you coded. It does not show that a real calendar or hash function follows those rules.

## Chapter 1 Synthesis: Counting and Experiments: Where Probabilities Come From

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    EXP["Random experiment"] --> DET["Choose the level of detail"]
    DET --> SS["Sample space: no gaps, no overlaps"]
    SS --> EV["Event: a set of outcomes"]

    EXP --> REP["Repeat many trials"]
    REP --> RF["Relative frequency: successes / trials"]
    RF --> LR["Tends to settle when conditions are stable and trials do not depend on the past"]

    EV --> Q{"Equal chances justified?"}
    Q -->|Yes| FT["P(E) = favorable / total"]
    Q -->|No| ALT["Do not just divide counts: use a finer outcome list or measure frequencies"]

    FT --> STG["Count in stages: trees and the product rule"]
    STG --> ORD{"Does order matter?"}
    ORD -->|Yes| PERM["Count arrangements"]
    ORD -->|No| COMB["Count selections"]

    STG --> COMP["At least one = all - none"]
    COMP --> BD["Birthday and hash collisions"]

    FT --> CHECK["Compare count with simulation"]
    LR --> CHECK
    CHECK -->|Disagree| FIX["Inspect the list, the assumption and the code"]
    CHECK -->|Agree| SUP["Support for the count, not a proof"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure mode |
| --- | --- | --- | --- |
| **A:** Relative frequency **B:** Favorable over total | You have observed or simulated trials | You have a finite sample space with justified equal chances | Treating an observed $f_n$ as the exact probability |
| **A:** Outcome **B:** Event | You mean one complete result of a trial | You mean a set of results you care about | Assuming an event must contain exactly one outcome |
| **A:** Listing outcomes **B:** Assigning equal chances | You need to know what can happen | A symmetry explains why each listed outcome is equally likely | "There are $m$ outcomes, so each has probability $1/m$" |
| **A:** Multiply **B:** Add | Choices happen in successive stages: this **and then** that | Cases are separate, non-overlapping alternatives: this **or** that | Adding stage choices, or adding cases that overlap |
| **A:** With replacement **B:** Without replacement | The item is available again | The item is removed from the pool | Keeping the same number of choices after an item is gone |
| **A:** Ordered count **B:** Unordered count | Swapping picks changes the result | Swapping picks gives the same result | Ordered numerator over unordered denominator |
| **A:** Any-pair match **B:** Specific match | Any two values may agree | Some value must hit one chosen target | Using $N-1$ choices for every later item in an any-pair problem |
| **A:** Dilution **B:** "Repayment" (never valid) | Later trials shrink an early streak's share of $f_n$ | Never, for independent trials under stable conditions | "Tails is due" |

### Interleaved Practice Set

> [!question] Problem 1: The Overdue Win  
> A game uses two fair four-sided dice (faces 1 to 4). You win when the sum is 5.
>
> A player says: "The sums run from 2 to 8, so there are seven results and my chance is $1/7$. I have also won only 6 of 40 games, so a win is due."
>
> 1. What is the actual probability of winning?
> 2. What is wrong with "a win is due"?
> 3. Suppose the player wins exactly 100 of the next 400 games. What happens to the relative frequency?

> [!check]- Answer & Why  
> **1. Probability.** The dice give $4 \times 4 = 16$ equally likely ordered pairs. The winning event is $\{(1,4), (2,3), (3,2), (4,1)\}$.
>
> $$
> P(\text{sum is } 5) = \frac{4}{16} = \frac{1}{4}
> $$
>
> The seven sums are not equally likely because different numbers of pairs produce them.
>
> **2. No win is due.** The dice do not depend on earlier games. The next chance is still $1/4$, even though the observed frequency so far is $6/40 = 0.15$.
>
> **3. Dilution.**
>
> $$
> f_{440} = \frac{6 + 100}{40 + 400} = \frac{106}{440} \approx 0.241
> $$
>
> The frequency moves close to $0.25$ without any extra wins to compensate. The player was 4 wins below a quarter after 40 games and is still 4 below after 440. The same gap is now a much smaller share of the total.

> [!question] Problem 2: Two Jobs or One Team  
> Five students are available: Ana, Ben, Cy, Dee and Eli. Selection is random, with every allowed result equally likely.
>
> - **Plan A:** choose a presenter, then a different note-taker.
> - **Plan B:** choose two helpers with identical duties.
>
> Find the probability that Ana is involved under each plan. Then find the probability that she is the presenter under Plan A.

> [!check]- Answer & Why  
> **Plan A (order matters).** There are $5 \times 4 = 20$ assignments. Ana is presenter in 4 and note-taker in 4 others.
>
> $$
> P(\text{Ana involved}) = \frac{4 + 4}{20} = \frac{2}{5}
> $$
>
> **Plan B (order does not matter).** There are $\frac{5 \times 4}{2!} = 10$ teams, and 4 of them include Ana.
>
> $$
> P(\text{Ana involved}) = \frac{4}{10} = \frac{2}{5}
> $$
>
> **Ana as presenter.**
>
> $$
> P(\text{Ana presents}) = \frac{4}{20} = \frac{1}{5}
> $$
>
> **Why.** Plans A and B give the same answer for "involved" because every team corresponds to exactly two job assignments. Either convention works if the numerator and denominator both use it. "Ana presents" refers to a role, so the unordered team list cannot express it.

> [!question] Problem 3: The Suspicious Simulation  
> Three devices each receive an ID from 0 to 9. Each ID is chosen uniformly and independently.
>
> A script meant to estimate "at least two devices share an ID" reports a value near $0.19$ over many runs. Is the script right? Find the correct probability and suggest what the script may be doing.

> [!check]- Answer & Why  
> **Correct probability.** There are $10^3 = 1000$ equally likely assignments. With no shared ID, the choices are $10, 9, 8$.
>
> $$
> P(\text{any pair matches}) = 1 - \frac{10 \times 9 \times 8}{1000} = 1 - 0.72 = 0.28
> $$
>
> **Likely bug.** The script may only check whether device 2 or device 3 matches **device 1**. That is a specific-target question:
>
> $$
> P(\text{someone matches device 1}) = 1 - \frac{10 \times 9 \times 9}{1000} = 1 - 0.81 = 0.19
> $$
>
> It misses the case where devices 2 and 3 match each other but not device 1. A large disagreement between a count and a long simulation is a reason to inspect the list, the assumptions and the code.

> [!question] Problem 4: Three Outcomes, Three Thirds?  
> A bag holds 3 red and 2 blue marbles. You draw two without replacement, with every remaining marble equally likely at each draw.
>
> A classmate writes $S = \{\text{two red}, \text{one of each}, \text{two blue}\}$ and concludes that each has probability $1/3$.
>
> Is $S$ a valid sample space? Find the correct three probabilities.

> [!check]- Answer & Why  
> **$S$ is valid** if you only care about the colour totals: it has no gaps and no overlaps. **The equal-chance claim is wrong.**
>
> Label the five marbles so that every ordered draw is equally likely. There are $5 \times 4 = 20$ such draws.
>
| Event | Ordered draws | Probability |
| --- | --- | --- |
| Two red | $3 \times 2 = 6$ | $6/20 = 3/10$ |
| One of each | $(3 \times 2) + (2 \times 3) = 12$ | $12/20 = 3/5$ |
| Two blue | $2 \times 1 = 2$ | $2/20 = 1/10$ |
>
> **Why.** Merging marble-level outcomes into colour groups creates groups of unequal size. "One of each" adds two separate paths (red then blue, blue then red), and each path multiplies its stage choices. The check $6 + 12 + 2 = 20$ confirms that every draw was counted once.

### Novel Transfer Challenge

> [!question] The Worn Keypad  
> A door uses a 4-digit code on a keypad with digits 0 to 9. You are auditing it and notice wear on certain keys. Assume every worn key appears in the code, no other key does, and all codes consistent with this are equally likely.
>
> 1. If **four** keys are worn, how many codes are possible? What is the chance that 3 different guesses include the right one?
> 2. If only **three** keys are worn, are there fewer or more possible codes? Find the count and the chance for 3 different guesses.
> 3. A test script builds three-key codes by placing the three worn digits in random order, then choosing the fourth digit at random from those three. Does this cover the sample space?
> 4. The building's staff tend to choose memorable codes. Which of your results is now in doubt?

> [!check]- Answer & Why  
> **1. Four worn keys.** Each digit appears exactly once, so order matters and nothing repeats.
>
> $$
> 4! = 24 \text{ codes}, \qquad P(\text{success in 3 guesses}) = \frac{3}{24} = \frac{1}{8}
> $$
>
> **2. Three worn keys.** One digit appears twice.
>
> - Choose the repeated digit: 3 ways.
> - Choose 2 of the 4 positions for it: $\frac{4 \times 3}{2!} = 6$ ways.
> - Arrange the other two digits in the remaining positions: $2! = 2$ ways.
>
> $$
> 3 \times 6 \times 2 = 36 \text{ codes}, \qquad P(\text{success in 3 guesses}) = \frac{3}{36} = \frac{1}{12}
> $$
>
> There are **more** codes with three worn keys, because the repeated digit is unknown and repetition creates extra arrangements to consider.
>
> **3. The script has gaps.** Its first three digits are always all different. A code such as $1123$, using worn keys 1, 2 and 3, can never be produced. Its $6 \times 3 = 18$ generation paths cannot cover 36 codes. A simulation built this way tests a different experiment from the one you described.
>
> **4. The equal-likelihood assumption fails.** The counts of 24 and 36 possible codes still hold if the wear clue is accurate. The probabilities $1/8$ and $1/12$ do not, because some codes are now favored. A guesser who tries popular codes first could do better than these values. Estimating the real chance would need evidence about how people choose codes, and a uniform simulation cannot supply it.


# From Counting Pictures to Probability Rules

## NOT and OR: Complement and Addition Rules

## NOT and OR: Complement and Addition Rules

### Advance Organizer

**Where you are:** Chapter 2 of 9, unit 16 of 48. You can already find a probability by listing outcomes and counting. This unit turns two counting shortcuts into rules.

**The problem solved:** Questions often join events with words such as **not** and **or**. These rules answer them, and they show when simple addition gives a wrong answer.

**What you need first**, because both rules are built by counting:

- **Sets as filters:** "A or B" keeps outcomes in A, in B, or in both. "A and B" keeps only outcomes in both. "Not A" keeps every outcome in the sample space (the full list of outcomes) that is outside A.
- **Equally likely counting:** if all outcomes are equally likely, probability is the number of favorable outcomes divided by the total number.

**Notation:** an **event** A is a set of outcomes. $P(A)$ is read "the probability of A". $\text{count}(A)$ is the number of outcomes in A, and $n$ is the total number of outcomes. Every die here is fair, and every card or person is picked so that each is equally likely.

> [!question] Prerequisite Check  
> Roll a 6-sided die. A is "even" and B is "greater than 3". List "A or B", "A and B", and "not A".

> [!check]- Answer & Why
>
> - A or B = {2, 4, 5, 6}, because an outcome needs to pass at least one filter.
> - A and B = {4, 6}, because an outcome must pass both.
> - Not A = {1, 3, 5}, because these are all the outcomes outside A.
>
> An outcome is listed only once, even if it passes two filters.

> [!question] Entry Prediction  
> Roll a 12-sided die. You win if the number is **even or a multiple of 3**. There are 6 even numbers and 4 multiples of 3. What is your probability of winning? Write down a number and the steps that produced it.

> [!check]- Answer & Why  
> The winning outcomes are {2, 3, 4, 6, 8, 9, 10, 12}, so the probability is $8/12 = 2/3$.
>
> If you answered $10/12$, you added $6 + 4$. That counts 6 and 12 twice, because each is both even and a multiple of 3. A die has only one face 6, so it can be listed as a winner only once.

### Concrete-to-Abstract Model

#### Step 1: NOT

Picture 12 tokens numbered 1 to 12. Pull aside the multiples of 3: {3, 6, 9, 12}. That is 4 tokens, so $12 - 4 = 8$ tokens remain.

$$
P(\text{not a multiple of 3}) = \frac{12-4}{12} = \frac{12}{12} - \frac{4}{12} = \frac{8}{12}
$$

The same steps work for any event A, since every outcome is either in A or outside it, never both. This is the **complement rule**:

$$
P(\text{not } A) = 1 - P(A)
$$

The 1 is $n/n$: the whole sample space counted against itself.

#### Step 2: OR, with no shared outcomes

Let C be "less than 3" = {1, 2}. Let D be "greater than 9" = {10, 11, 12}.

No number is in both. Events that cannot both happen on the same trial are called **mutually exclusive**. Counting one group and then the other counts nothing twice:

$$
P(C \text{ or } D) = \frac{2+3}{12} = \frac{2}{12} + \frac{3}{12} = \frac{5}{12}
$$

So, **for mutually exclusive events only**:

$$
P(A \text{ or } B) = P(A) + P(B)
$$

> [!question] Checkpoint  
> On one roll of the 12-sided die, are "odd" and "multiple of 4" mutually exclusive? Find P(odd or multiple of 4).

> [!check]- Answer & Why  
> Yes. The multiples of 4 are {4, 8, 12}, and none is odd. So the probability is $6/12 + 3/12 = 9/12$. Checking for a shared outcome comes first, because that is what permits the plain addition.

#### Step 3: OR, with shared outcomes

Now return to A = "even" and B = "multiple of 3". The picture below is a **Venn diagram**: the box is the sample space, each circle is an event, and the region where the circles cross holds the outcomes in both.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 280" role="img" aria-label="Venn regions for even and multiple of 3 on a 12-sided die (svg_diagram)">  
<rect x="0" y="0" width="440" height="280" fill="`#ffffff`" />  
<text x="220" y="22" text-anchor="middle" font-size="14" fill="`#111111`">12-sided die as Venn regions (svg_diagram)</text>  
<rect x="10" y="34" width="420" height="238" fill="none" stroke="`#333333`" />  
<circle cx="170" cy="140" r="90" fill="`#4a90d9`" fill-opacity="0.25" stroke="`#1f5f99`" />  
<circle cx="280" cy="140" r="90" fill="`#f5a623`" fill-opacity="0.25" stroke="`#a86b00`" />  
<g text-anchor="middle" fill="`#111111`" font-size="15">  
<text x="142" y="87" font-size="12">A: even</text>  
<text x="302" y="87" font-size="12">B: multiple of 3</text>  
<text x="135" y="135">2, 4</text>  
<text x="135" y="158">8, 10</text>  
<text x="225" y="135">6</text>  
<text x="225" y="158">12</text>  
<text x="315" y="147">3, 9</text>  
<text x="135" y="190" font-size="12">4 outcomes</text>  
<text x="225" y="190" font-size="12">2</text>  
<text x="315" y="190" font-size="12">2 outcomes</text>  
<text x="220" y="257">Neither: 1, 5, 7, 11</text>  
</g>  
</svg>

Count circle A (6), then circle B (4). The middle region {6, 12} was counted in **both** passes. It belongs in the answer once, so remove **one** of the two copies:

$$
\text{count}(A \text{ or } B) = 6 + 4 - 2 = 8
$$

Divide every count by $n$ to get the **overlap correction**:

$$
P(A \text{ or } B) = P(A) + P(B) - P(A \text{ and } B)
$$

If the events are mutually exclusive, $P(A \text{ and } B) = 0$, and this becomes the rule from Step 2.

#### Which rule?

```mermaid
flowchart TD
    Q["Question about one trial"] --> W{"Which word?"}
    W -->|"not A"| C["1 - P(A)"]
    W -->|"A or B"| O{"Can one outcome be in both?"}
    O -->|"No"| E["P(A) + P(B)"]
    O -->|"Yes"| S["P(A) + P(B) - P(A and B)"]
```

#### Test it by simulation

In this script, `roll % 3` is the remainder after dividing by 3, so `roll % 3 == 0` means "multiple of 3".

```python
import random

random.seed(1)
trials = 12000
even = three = both = either = 0

for t in range(trials):
    roll = random.randint(1, 12)
    a = roll % 2 == 0
    b = roll % 3 == 0
    if a:
        even += 1
    if b:
        three += 1
    if a and b:
        both += 1
    if a or b:
        either += 1

print("either:   ", either / trials)
print("plain sum:", (even + three) / trials)
print("corrected:", (even + three - both) / trials)
```

> [!question] Predict Before Running  
> Which two printed values will match exactly, and why?

> [!check]- Answer & Why  
> `either` and `corrected` match exactly. Each roll with `a or b` adds 1 to `either`. It also adds a net 1 to `even + three - both`: either $1 + 0 - 0$, $0 + 1 - 0$, or $1 + 1 - 1$.
>
> Counting predicts that both will be near $0.667$, while the plain sum will be near $0.833$. The exact digits come from the random draws.

### Worked -> Faded Practice + Misconception Repair

#### Worked example

Draw one card from cards numbered 1 to 20. Find P(multiple of 4 or multiple of 5), then P(neither).

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Name the events | A = {4, 8, 12, 16, 20}, B = {5, 10, 15, 20} | Listing makes shared outcomes visible |
| 2. Check overlap | A and B = {20} | This decides which OR rule applies |
| 3. Apply the rule | $\frac{5}{20} + \frac{4}{20} - \frac{1}{20} = \frac{8}{20}$ | Card 20 was counted twice, so remove one copy |
| 4. Use NOT | $1 - \frac{8}{20} = \frac{12}{20}$ | "Neither" means **not** (A or B) |

**Check by listing:** A or B = {4, 5, 8, 10, 12, 15, 16, 20}, which has 8 cards.

#### Faded example

> [!question] Complete steps 3 and 4  
> Cards are numbered 1 to 30. A is "multiple of 3" and B is "multiple of 5".
>
> 1. $\text{count}(A) = 10$ and $\text{count}(B) = 6$.
> 2. A and B = {15, 30}.
> 3. P(A or B) = ?
> 4. P(neither) = ?

> [!check]- Answer & Why  
> 3. $\frac{10}{30} + \frac{6}{30} - \frac{2}{30} = \frac{14}{30}$. Cards 15 and 30 each appear in both lists, so one extra copy of each is removed.  
> 4. $1 - \frac{14}{30} = \frac{16}{30}$. "Neither" is the complement of "A or B".

#### Repair 1: "P(A or B) is always P(A) + P(B)"

**This is false.** The 12-sided die is a counterexample: the plain sum gives $10/12$, but listing gives $8/12$. One counterexample is enough to defeat an "always" claim.

Notice that $10/12$ is below 1 and still wrong. A reasonable-looking total does not show that you were allowed to add. Check for overlap every time.

#### Repair 2: "A total above 1 just means very likely"

**This is false.** On the 12-sided die, let E be "9 or less" and F be "even":

$$
P(E) + P(F) = \frac{9}{12} + \frac{6}{12} = \frac{15}{12}
$$

That would mean 15 favorable faces on a die with 12 faces. A part cannot be larger than its whole, so a probability above 1 signals an error.

> [!question] Repair it  
> Find the correct value of P(E or F).

> [!check]- Answer & Why  
> E and F = {2, 4, 6, 8}, so $\frac{9}{12} + \frac{6}{12} - \frac{4}{12} = \frac{11}{12}$. Only face 11 fails both filters. The large excess came from counting four faces twice.

### Exit Check (Production & Transfer)

Answer these without looking back.

> [!question] 1. Rebuild and explain  
> Draw two overlapping events in a box. Use your picture to build the rules for "not A" and "A or B". Explain why the overlap is subtracted exactly once.

> [!check]- Answer & Why
>
> - **Not A** is everything in the box outside circle A. Its count is $n - \text{count}(A)$, so $P(\text{not } A) = 1 - P(A)$.
> - **A or B** is everything inside at least one circle. Adding the two circles counts the middle twice, so $P(A \text{ or } B) = P(A) + P(B) - P(A \text{ and } B)$.
>
> Subtracting nothing would leave two copies of the middle. Subtracting it twice would remove it completely, although those outcomes satisfy "A or B".

> [!question] 2. Find the missing overlap  
> A group has 200 students. 130 drink coffee, 90 drink tea, and 40 drink neither. One student is picked at random. What is the probability that the student drinks both?

> [!check]- Answer & Why  
> "Coffee or tea" is the complement of "neither", so it contains $200 - 40 = 160$ students.
>
> Then $160 = 130 + 90 - \text{both}$, so $\text{both} = 60$. The probability is $60/200 = 0.30$.
>
> The overlap rule is an equation, so you can solve it for whichever single quantity is missing.

> [!question] 3. Diagnose a claim  
> Among 10 equally likely simulated weekends, 6 have rain on Saturday and 7 have rain on Sunday. A friend says: "P(rain on Saturday or Sunday) is 1.3, so it is very likely." What is wrong, and what can you say about the true value?

> [!check]- Answer & Why  
> A probability cannot exceed 1. The friend counted weekends with rain on both days twice.
>
> The exact value cannot be found without the overlap. The overlap is at least $6 + 7 - 10 = 3$ weekends and at most 6. So "A or B" covers between 7 and 10 weekends, giving a probability from $0.7$ to $1$.

> [!question] 4. Transfer to hash collisions  
> Three files are each assigned to one of 10 storage slots, and all $10^3$ assignments are equally likely.
>
> (a) Find P(at least two files share a slot).
>
> (b) Each of the 3 possible pairs of files matches with probability $0.1$. Why is the answer to (a) not $0.3$?

> [!check]- Answer & Why  
> (a) Count the complement, "all slots different": $10 \times 9 \times 8 = 720$ assignments. So the probability of a shared slot is $1 - 0.720 = 0.280$.
>
> (b) The three pair-match events are not mutually exclusive. In 10 assignments, all three files share a slot. Each of those 10 is counted three times in $0.3$ but belongs once. Removing the two extra copies gives $0.3 - 2(0.01) = 0.28$.

### Retention Anchors

**Core primitives**

- **NOT:** $P(\text{not } A) = 1 - P(A)$
- **OR:** $P(A \text{ or } B) = P(A) + P(B) - P(A \text{ and } B)$
- **Mutually exclusive:** no shared outcome, so the last term is 0.

**Causal links**

- An outcome is in A or outside it → the two counts make up the whole → subtract from 1.
- An outcome is in both events → adding counts it twice → subtract one copy.
- "At least one" is awkward to count → count "none" → use the complement.

**Boundary conditions**

- This unit justifies the rules by counting **equally likely** outcomes. The next unit examines what lies underneath them more generally.
- "Or" here includes both. For **exactly one** of A or B, remove both copies of the overlap: $P(A) + P(B) - 2P(A \text{ and } B)$.
- A and "not A" are always mutually exclusive, but mutually exclusive events need not be complements. "Less than 3" and "greater than 9" leave faces 3 through 9 uncovered.
- The two-event formula does not directly cover three overlapping events. Draw the regions and count each one once.

## Three Axioms Behind Every Rule

## Three Axioms Behind Every Rule

### Advance Organizer

You have counted outcomes, simulated them, and used the complement and addition rules. Much of that work assumed equally likely outcomes. This unit answers two questions:

1. Which rules still hold if the die is **loaded** (built unevenly, so some faces come up more often)?
2. How can you tell that a proposed set of probabilities is impossible?

The answer is three **axioms**. An axiom is a starting rule that is accepted without proof and used to prove other rules.

| You already have | This unit adds | Next |
| --- | --- | --- |
| Counting, simulation, complement and addition rules | Three rules every probability assignment must obey | Working with unequal outcomes |

**Refreshers**

- **Counterexamples:** one counterexample defeats an "always" claim, while any number of supporting examples does not prove it.
- **NOT and OR:** $P(\text{not } A) = 1 - P(A)$, and $P(A \text{ or } B) = P(A) + P(B) - P(A \text{ and } B)$.

---

> [!question] Entry Prediction  
> Three people propose probabilities for **one roll of one six-sided die**. "Even" means the face is 2, 4 or 6.
>
| Face or event | Ana | Ben | Cara |
| --- | --- | --- | --- |
| 1 | 0.2 | 0.3 | 0.5 |
| 2 | 0.2 | 0.3 | 0.1 |
| 3 | 0.2 | 0.3 | 0.1 |
| 4 | 0.2 | −0.1 | 0.1 |
| 5 | 0.2 | 0.1 | 0.1 |
| 6 | 0.2 | 0.1 | 0.1 |
| Even | 0.6 | 0.3 | 0.3 |
>
> Before reading on, write down: (a) which tables are **impossible** for any die, and (b) whether a table that survives must be **correct** for the die on your desk.

> [!check]- Answer & Why  
> (a) Ana's and Ben's are impossible. Ana's six faces add to 1.2, more than the whole. Ben's add to 1.0 but give face 4 a negative share, which no proportion can have.
>
> (b) No. Cara's table breaks no rule, but nothing here says how your die was built. "Possible" and "correct" are separate tests.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: count some rolls

Here is an illustrative tally of 60 rolls (numbers chosen by hand to keep the arithmetic easy). **Relative frequency** is the count divided by the number of trials.

| Face | Count | Relative frequency |
| --- | --- | --- |
| 1 | 8 | 8/60 ≈ 0.133 |
| 2 | 11 | 11/60 ≈ 0.183 |
| 3 | 9 | 9/60 = 0.150 |
| 4 | 13 | 13/60 ≈ 0.217 |
| 5 | 7 | 7/60 ≈ 0.117 |
| 6 | 12 | 12/60 = 0.200 |
| **Total** | **60** | **1.000** |

Three facts are forced by the way counting works:

1. **No entry is below 0.** A face can appear zero times, but never fewer.
2. **The whole list comes to 1.** Every roll lands in exactly one row, so the counts add to 60, and $60/60 = 1$.
3. **Groups that cannot happen together add.** "Even" occurred $11 + 13 + 12 = 36$ times. No roll is both a 2 and a 4, so no roll was counted twice.

Now add two groups that **can** happen together. "Even" occurred 36 times and "at least 4" occurred $13 + 7 + 12 = 32$ times. Their sum is 68, more than the number of rolls, because the 25 rolls showing 4 or 6 were counted twice. The true count of "even or at least 4" is $68 - 25 = 43$.

#### Concrete: run it yourself

A **dictionary** (the `{...}` below) is a lookup table, here from each face to its tally. The symbol `%` gives the remainder after division, so `roll % 2 == 0` means "the roll is even". This simulated die picks all six faces with equal chance.

```python
import random

random.seed(7)
trials = 1000
counts = {1: 0, 2: 0, 3: 0, 4: 0, 5: 0, 6: 0}
even_count = 0

for i in range(trials):
    roll = random.randint(1, 6)
    counts[roll] = counts[roll] + 1
    if roll % 2 == 0:
        even_count = even_count + 1

for face in counts:
    print(face, counts[face] / trials)

print("lowest count:", min(counts.values()))       # smallest tally
print("all counts added:", sum(counts.values()))   # six tallies added
print("even, counted directly:", even_count)
print("even, added from faces:", counts[2] + counts[4] + counts[6])
```

Change the seed or the number of trials. The frequencies move, but the lowest count is never negative, the counts always add to `trials`, and the two "even" numbers always match.

#### Representational: a strip of length 1

Draw the whole sample space as a strip of length 1. Each face gets a piece, and the piece's length is its probability.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 220" role="img" aria-label="(svg_diagram) Fair table and Cara's table as two strips of length 1" font-family="sans-serif" font-size="14">  
<title>(svg_diagram) Two legal ways to cut a strip of length 1</title>  
<g fill="currentColor">  
<text x="20" y="22">(svg_diagram) Fair table: shaded (even) pieces total 0.5</text>  
<text x="20" y="128">Cara's table: shaded (even) pieces total 0.3</text>  
</g>  
<g stroke="currentColor" fill="none">  
<rect x="20" y="32" width="100" height="40" />  
<rect x="120" y="32" width="100" height="40" fill="`#4a90d9`" fill-opacity="0.4" />  
<rect x="220" y="32" width="100" height="40" />  
<rect x="320" y="32" width="100" height="40" fill="`#4a90d9`" fill-opacity="0.4" />  
<rect x="420" y="32" width="100" height="40" />  
<rect x="520" y="32" width="100" height="40" fill="`#4a90d9`" fill-opacity="0.4" />  
<rect x="20" y="138" width="300" height="40" />  
<rect x="320" y="138" width="60" height="40" fill="`#4a90d9`" fill-opacity="0.4" />  
<rect x="380" y="138" width="60" height="40" />  
<rect x="440" y="138" width="60" height="40" fill="`#4a90d9`" fill-opacity="0.4" />  
<rect x="500" y="138" width="60" height="40" />  
<rect x="560" y="138" width="60" height="40" fill="`#4a90d9`" fill-opacity="0.4" />  
</g>  
<g fill="currentColor" text-anchor="middle">  
<text x="70" y="57">face 1</text><text x="170" y="57">2</text><text x="270" y="57">3</text><text x="370" y="57">4</text><text x="470" y="57">5</text><text x="570" y="57">6</text>  
<text x="70" y="90">1/6</text><text x="170" y="90">1/6</text><text x="270" y="90">1/6</text><text x="370" y="90">1/6</text><text x="470" y="90">1/6</text><text x="570" y="90">1/6</text>  
<text x="170" y="163">face 1</text><text x="350" y="163">2</text><text x="410" y="163">3</text><text x="470" y="163">4</text><text x="530" y="163">5</text><text x="590" y="163">6</text>  
<text x="170" y="198">0.5</text><text x="350" y="198">0.1</text><text x="410" y="198">0.1</text><text x="470" y="198">0.1</text><text x="530" y="198">0.1</text><text x="590" y="198">0.1</text>  
</g>  
</svg>

A piece cannot have negative length. The pieces fill the strip exactly. The length of a group of separate pieces is their sum. The two strips are cut differently and obey the same three rules.

#### Abstract: the three axioms

Let $S$ be the sample space (all outcomes, no gaps or overlaps). $P$ is a function, like $f(x)$, whose input is an event and whose output is a number. Two events are **disjoint** (another word for mutually exclusive) if they share no outcome.

| Axiom | Statement | What it forbids |
| --- | --- | --- |
| **1. Non-negativity** | $P(A) \ge 0$ for every event $A$ | Any negative probability |
| **2. Total probability of 1** | $P(S) = 1$ | The whole sample space getting more or less than 1 |
| **3. Additivity over disjoint events** | If $A$ and $B$ are disjoint, $P(A \text{ or } B) = P(A) + P(B)$ | A combined event that disagrees with its separate parts |

The symbol $\ge$ means "greater than or equal to". Axiom 3 extends to any number of events, provided no two of them share an outcome. (The full mathematical version, due to Kolmogorov, also covers endless lists of disjoint events. A die does not need that.)

---

### First-Principles Mechanism & Misconceptions

#### Why these three

Probability is meant to describe proportions of a whole. Relative frequencies obey all three rules at every number of trials, and so does favorable-over-total counting:

- A count of favorable outcomes is never negative.
- All outcomes out of all outcomes is 1.
- Counts of groups with no shared outcome add.

This shows why the axioms are sensible demands. It is not a proof of them, because they are the starting point.

#### Worked example: the three-table audit

| Step | What to do | Why |
| --- | --- | --- |
| 1. Sign | Check every entry is at least 0 | Axiom 1 |
| 2. Total | Add the six faces and require 1 | The faces are disjoint and cover $S$, so Axioms 3 and 2 give a sum of 1 |
| 3. Groups | Compare each combined event with the sum of its faces | Axiom 3 |

| Table | Step 1 | Step 2 | Step 3 (even) | Verdict |
| --- | --- | --- | --- | --- |
| Ana | Passes | $6 \times 0.2 = 1.2$, fails | $0.2+0.2+0.2 = 0.6$, matches | Illegal: total |
| Ben | Face 4 is −0.1, fails | $0.9 - 0.1 + 0.2 = 1.0$, passes | $0.3 - 0.1 + 0.1 = 0.3$, matches | Illegal: negative |
| Cara | Passes | $0.5 + 5 \times 0.1 = 1.0$, passes | $0.1+0.1+0.1 = 0.3$, matches | **Legal** |

Passing one check says nothing about the others, so run all three. Ben's total looks perfect.

> [!question] Faded Example 1: finish the audit  
> A table gives faces 1 to 6 the values 0.15, 0.25, 0.10, 0.20, 0.05, 0.25. It also says $P(\text{at least 5}) = 0.35$.
>
> - Step 1 (sign): every entry is at least 0. Passes.
> - Step 2 (total): the faces add to 1.00. Passes.
> - Step 3 (groups): ______
>
> Is the table legal?

> [!check]- Answer & Why  
> "At least 5" means face 5 or face 6. These are disjoint, so Axiom 3 requires $0.05 + 0.25 = 0.30$. The table says 0.35, so it is **illegal**. Every face value is fine on its own, but the table contradicts itself.

#### Worked derivation: the complement rule

Take any event $A$.

| Step | Statement | Reason |
| --- | --- | --- |
| 1 | $A$ and "not $A$" share no outcome | Definition of complement |
| 2 | "$A$ or not $A$" is all of $S$ | Every outcome is either in $A$ or not |
| 3 | $P(S) = P(A) + P(\text{not } A)$ | Steps 1 and 2, then Axiom 3 |
| 4 | $1 = P(A) + P(\text{not } A)$ | Axiom 2 |
| 5 | $P(\text{not } A) = 1 - P(A)$ | Rearrange |

No step used equally likely faces, so the rule holds for loaded dice too.

**A bonus rule:** rearranging gives $P(A) = 1 - P(\text{not } A)$. Axiom 1 says $P(\text{not } A) \ge 0$, so $P(A) \le 1$ ("at most 1"). The upper limit follows from the three axioms and does not need to be a fourth.

```mermaid
flowchart TD
    A1["Axiom 1: non-negativity"]
    A2["Axiom 2: total of 1"]
    A3["Axiom 3: additivity over disjoint events"]
    C["Complement rule"]
    U["No probability above 1"]
    O["Overlap correction"]
    A2 --> C
    A3 --> C
    C --> U
    A1 --> U
    A3 --> O
```

> [!question] Faded Example 2: rebuild the overlap correction  
> Cut "$A$ or $B$" into three disjoint pieces: **only A**, **both**, **only B**. Fill the blanks.
>
> 1. $P(A \text{ or } B) = P(\text{only } A) + P(\text{both}) + P(\text{only } B)$, by Axiom 3.
> 2. $P(A) = $ ______
> 3. $P(B) = $ ______
> 4. So $P(A) + P(B)$ counts the piece ______ twice.
> 5. Therefore $P(A \text{ or } B) = $ ______

> [!check]- Answer & Why  
> 2. $P(\text{only } A) + P(\text{both})$  
> 3. $P(\text{only } B) + P(\text{both})$  
> 4. "both"  
> 5. $P(A) + P(B) - P(\text{both})$
>
> Additivity applies only to disjoint pieces, so you first cut the overlapping events into pieces that do not overlap. The subtraction removes the second copy of the shared piece.

#### Misconception 1: "The axioms tell me the probability"

> [!question] Predict  
> Using only the three axioms, what is $P(\text{roll a 6})$?

> [!check]- Answer & Why  
> **It cannot be determined.** The axioms allow any value from 0 to 1.
>
> **Refute:** the fair table gives face 6 the value 1/6 and Cara's gives it 0.1. Both pass every check, so the axioms cannot be choosing between them.
>
> **Repair:** the axioms restrict how numbers fit together. The numbers come from something extra, such as an explicit assumption ("the die is symmetric, so all faces are equally likely") or evidence about the physical die.

#### Misconception 2: "A legal table describes reality"

> [!question] Predict  
> A table gives face 6 the value 1 and every other face 0. Is it legal? You then roll your die and get a 2. What has been shown?

> [!check]- Answer & Why  
> **It is legal:** nothing is negative, the total is 1, and groups can be added consistently.
>
> **Refute:** your die just produced a face that the table gives probability 0. For a six-faced die, that one roll is a counterexample to the claim that the table describes it.
>
> **Repair:** ask two separate questions. "Is it legal?" is settled by the axioms. "Is it accurate for this die?" depends on the die.

#### Boundary conditions

| The axioms can | The axioms cannot |
| --- | --- |
| Reject an impossible table | Choose the numbers |
| Prove rules that hold for every legal table | Certify that a legal table matches the world |
| Work with unequal outcomes | Fix a missing or vague sample space |

**Warning about "add it up to 1":** this check applies only to rows with **no gaps and no overlaps**. Rows with overlaps may total more than 1, and an incomplete list may total less.

---

### Contrasting Cases

All cases describe one roll of one die.

| Case | What is listed | Legal? | The feature that decides it |
| --- | --- | --- | --- |
| Fair | Each face 1/6 | Yes | Passes all checks and rests on a symmetry assumption |
| Cara | 0.5, then 0.1 five times | Yes | Unequal values are allowed |
| Certain 6 | Face 6 is 1, others 0 | Yes | Zero and one are allowed values |
| Partial list | Only $P(1) = 1/6$ and $P(2) = 1/6$ | Yes, so far | Total is 1/3 because four faces are not listed |
| Overlapping list | $P(\text{even}) = 0.5$, $P(\text{at least 4}) = 0.5$, $P(\text{1 to 3}) = 0.5$ | Yes (these are the fair-die values) | Total is 1.5 because faces appear in more than one row |
| **Non-example** | Each face 1/6, but $P(\text{even}) = 0.6$ | **No** | Axiom 3 requires 0.5 |

The overlapping list and the non-example both look suspicious. Only the non-example contains a contradiction.

---

### Exit Check (Unassisted Production)

Answer on paper before opening any key.

> [!question] 1. Mechanism recall  
> State the three axioms. For each, explain why counting rolls obeys it.

> [!check]- Answer & Why
>
> - **Non-negativity:** $P(A) \ge 0$. A count cannot be negative.
> - **Total of 1:** $P(S) = 1$. Every trial lands in the sample space, so the count of $S$ equals the number of trials.
> - **Additivity:** for disjoint $A$ and $B$, $P(A \text{ or } B) = P(A) + P(B)$. No trial belongs to both, so adding counts nothing twice.
>
> An answer that leaves out "disjoint" is wrong: with overlap, plain addition counts some trials twice.

> [!question] 2. Discrimination  
> A spinner has sections 1 to 4. Judge each table and name any broken rule.
>
| Table | 1 | 2 | 3 | 4 | Extra row |
| --- | --- | --- | --- | --- | --- |
| W | 0.4 | 0.3 | 0.2 | 0.1 | none |
| X | 0.5 | 0.5 | 0.5 | −0.5 | none |
| Y | 0.25 | 0.25 | 0.25 | 0.20 | none |
| Z | 0.1 | 0.2 | 0.3 | 0.4 | $P(\text{1 or 2}) = 0.4$ |

> [!check]- Answer & Why
>
> - **W is legal:** no negatives and the total is 1.
> - **X is illegal:** it breaks non-negativity, even though the total is 1.
> - **Y is illegal:** the four disjoint sections cover everything but total 0.95.
> - **Z is illegal:** additivity requires $0.1 + 0.2 = 0.3$, not 0.4.

> [!question] 3. Novel transfer  
> A server dashboard reports, for one request: success 0.92, client error 0.05, server error 0.03, timeout 0.02. Each request is exactly one of success, client error or server error. Every timeout is also recorded as a server error.
>
> (a) The four numbers total 1.02. Is an axiom broken? (b) Find $P(\text{server error that is not a timeout})$.

> [!check]- Answer & Why  
> (a) **No.** "Timeout" sits inside "server error", so the four rows overlap. The three rows with no gaps or overlaps give $0.92 + 0.05 + 0.03 = 1.00$.
>
> (b) Server error splits into two disjoint pieces, timeout and not timeout. So $0.03 = 0.02 + x$, giving $x = 0.01$.

> [!question] 4. Challenge a claim  
> A colleague says: "A request has three outcomes, so by the axioms each has probability 1/3." What is wrong?

> [!check]- Answer & Why  
> The axioms require only that the three values are non-negative and total 1. Both (1/3, 1/3, 1/3) and (0.92, 0.05, 0.03) do that. Equal values need a separate assumption that the outcomes are equally likely, and having three names on a list is no reason to assume it.

> [!question] 5. Spiral link: complement rule  
> Without looking back, derive $P(\text{not } A) = 1 - P(A)$. Then use it to find $P(\text{not face 1})$ under Cara's table and check by addition.

> [!check]- Answer & Why  
> $A$ and "not $A$" are disjoint and together make up $S$. Additivity gives $P(S) = P(A) + P(\text{not } A)$. The total-of-1 axiom gives $P(S) = 1$. Rearranging gives the rule.
>
> Cara: $1 - 0.5 = 0.5$. By addition: $0.1 \times 5 = 0.5$.

> [!question] 6. Spiral link: overlap  
> Someone states $P(A) = 0.7$ and $P(B) = 0.6$. Can $A$ and $B$ be disjoint? What is the smallest possible $P(A \text{ and } B)$?

> [!check]- Answer & Why  
> **They cannot be disjoint.** If they were, $P(A \text{ or } B)$ would be 1.3, and no probability exceeds 1.
>
> From $0.7 + 0.6 - P(A \text{ and } B) \le 1$, we get $P(A \text{ and } B) \ge 0.3$. The axioms set this lower limit but do not pick the exact overlap. That needs more information.

---

### Retention Anchors

**Primitives**

- $P(A) \ge 0$
- $P(S) = 1$
- Disjoint $A$, $B$: $P(A \text{ or } B) = P(A) + P(B)$

**Causal edges**

- Disjoint and complete pieces → additivity plus total of 1 → the pieces sum to 1.
- $A$ with "not $A$" → complement rule → with non-negativity, $P(A) \le 1$.
- Overlapping events → cut into disjoint pieces → subtract the overlap once.

**Refuted**

- "The axioms give the numbers." Different legal tables give different numbers.
- "Legal means accurate." Legality is a consistency test, and accuracy depends on the real object.
- "Every list of probabilities totals 1." Only a list with no gaps and no overlaps must.

## Unequal Outcomes: Build a Model, Then Test It

## Unequal Outcomes: Build a Model, Then Test It

### Advance Organizer

**Where you are.** So far you have mostly found probabilities by *counting*: favorable outcomes over total outcomes. That works when symmetry gives every outcome the same chance, as with a fair coin or a fair die.

**The problem.** Many real things are lopsided. A **loaded die** has been altered so that some faces come up more often. A **router** (a program that picks which server handles each incoming request) may be set to send more traffic to a stronger server. Counting the names of the outcomes no longer gives the right answer.

**What you will be able to do:**

1. Write down the outcomes and how much chance each one gets.
2. Find the chance of any event by adding.
3. Test your description against data without being fooled by ordinary luck.

**Three refreshers**

- **Notation:** $f(x)$ means "the value $f$ gives for input $x$", $\ge$ means "at least", and $\Sigma$ means "loop through and add".
- **Simulation:** a trial function returns one outcome, a tally counts the outcomes over many trials, and a seed makes the pseudo-random run repeatable.
- **The three axioms:** no probability is negative, the whole sample space has probability 1, and probabilities of non-overlapping events add.

> [!question] Entry Prediction  
> A router is set to send 50% of requests to server A, 30% to B and 20% to C. Write down your answers before reading on.
>
> 1. What is the probability that a request does **not** go to A?
> 2. In 1,000 requests, will A get exactly 500?
> 3. If A gets 520, is the router broken?

> [!check]- Answer & Why
>
> 1. **0.5.** "Not A" means B or C. One request cannot go to both, so their chances add: $0.3 + 0.2 = 0.5$. Answering $2/3$ would treat the three servers as equally likely.
> 2. **Probably not.** 500 is the center of what the setting predicts, but each request is routed by chance, so totals vary from run to run.
> 3. **520 alone gives no good reason to think so.** You will see below that this gap is well within ordinary variation for 1,000 requests.

### Concrete-to-Abstract Model

#### Concrete: a loaded die as a bag of tickets

Suppose a loaded die behaves like drawing one ticket from a bag of 20 identical tickets, each labelled with a face:

| Face | 1 | 2 | 3 | 4 | 5 | 6 | Total |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Tickets | 2 | 2 | 2 | 3 | 3 | 8 | 20 |
| Share of tickets | 0.10 | 0.10 | 0.10 | 0.15 | 0.15 | 0.40 | 1.00 |

The **tickets** are equally likely, but the **faces** are not. What is the chance of an even face?

Count favorable tickets: faces 2, 4 and 6 hold $2 + 3 + 8 = 13$ tickets, so the chance is $13/20 = 0.65$.

Adding the shares gives the same result: $0.10 + 0.15 + 0.40 = 0.65$.

This is your old favorable-over-total rule, with the results grouped by face.

#### The general idea

- A **probability model** is a list of outcomes plus a **weight** (the probability) for each one. The outcomes must have no gaps or overlaps. The weights must be zero or more and add to 1.
- An **event** is a set of outcomes. Its probability is the sum of the weights inside it:

$$
P(E)=\sum_{o \in E} P(o)
$$

Here $o$ stands for one outcome and $P(o)$ for its weight. Adding is allowed because one trial produces only one outcome, so different outcomes never overlap.

```python
die = {1: 0.10, 2: 0.10, 3: 0.10, 4: 0.15, 5: 0.15, 6: 0.40}

def prob(model, event):
    total = 0.0
    for outcome in event:          # visit each outcome in the event
        total += model[outcome]    # add its weight
    return total

print(round(prob(die, {2, 4, 6}), 2))   # 0.65
```

`round` hides the tiny leftover digits that computer decimals can produce.

A fair die is the special case where all six weights are $1/6$. Adding three of them gives $3/6$, which is favorable over total again.

#### Predicted versus observed

A **predicted frequency** is what the model points to before you collect data:

$$
\text{predicted count} = \text{number of trials} \times P(E)
$$

For 1,000 rolls of the loaded die, the predicted count of even faces is $1000 \times 0.65 = 650$. An **observed frequency** is what actually happened. The two usually differ a little. The range of counts that a correct model produces from run to run is its **wobble**.

```mermaid
flowchart TD
    M["Model: outcomes plus weights"] --> E["Event probability: add the weights"]
    E --> P["Predicted count: trials times probability"]
    M --> S["Simulate the same number of trials, many times"]
    S --> B["Band of ordinary counts, centered near the prediction"]
    D["Observed count from the real system"] --> C{"Inside the band?"}
    P --> B
    B --> C
    C -->|Yes| Y["Consistent with the model, not proof of it"]
    C -->|No| N["Evidence against: check weights, drift, code"]
```

**The invariant** (what stays true in every model here): weights are never negative, they total 1, and an event gets exactly the weight of its outcomes.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the router

**Situation.** The router splits traffic in the ratio $5 : 3 : 2$ among A, B and C. In a log of 1,000 requests, 786 went to A or B. Does that fit the setting?

**Step 1: Write the model.** There are $5 + 3 + 2 = 10$ parts, so the weights are A = 0.5, B = 0.3 and C = 0.2. *Why:* weights must total 1, so each part is divided by the total number of parts.

**Step 2: Add the weights in the event.** $P(\text{A or B}) = 0.5 + 0.3 = 0.8$. The complement gives the same: $1 - 0.2 = 0.8$. *Why:* two routes to one answer catch arithmetic slips.

**Step 3: Predict.** $1000 \times 0.8 = 800$. *Why:* the log records counts, so the model must speak in counts.

**Step 4: Measure the wobble.** To simulate unequal weights, give each server a length on a strip from 0 to 1. A pseudo-random draw lands somewhere on the strip.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 150" role="img" aria-label="(svg_diagram) Router weights as lengths on a strip from 0 to 1">  
<title>(svg_diagram) Router weights as lengths on a strip from 0 to 1</title>  
<rect x="20" y="55" width="300" height="50" fill="`#2563a8`" />  
<rect x="320" y="55" width="180" height="50" fill="`#a85a18`" />  
<rect x="500" y="55" width="120" height="50" fill="`#3d7a45`" />  
<g font-family="sans-serif" font-size="16" fill="`#ffffff`" text-anchor="middle">  
<text x="170" y="86">A: weight 0.5</text>  
<text x="410" y="86">B: 0.3</text>  
<text x="560" y="86">C: 0.2</text>  
</g>  
<line x1="398" y1="30" x2="398" y2="55" stroke="`#888888`" stroke-width="2" />  
<polygon points="398,55 393,45 403,45" fill="`#888888`" />  
<g font-family="sans-serif" font-size="14" fill="`#888888`">  
<text x="398" y="22" text-anchor="middle">draw 0.63 goes to B</text>  
<text x="20" y="128">0</text>  
<text x="320" y="128" text-anchor="middle">0.5</text>  
<text x="500" y="128" text-anchor="middle">0.8</text>  
<text x="620" y="128" text-anchor="end">1</text>  
</g>  
</svg>

```python
import random

def route():                       # one trial
    u = random.random()            # from 0 up to, not including, 1
    if u < 0.5:
        return "A"
    if u < 0.8:
        return "B"
    return "C"

def a_or_b_count(n):               # one run of n requests
    count = 0
    for _ in range(n):
        if route() in {"A", "B"}:
            count += 1
    return count

random.seed(7)
runs = []
for _ in range(2000):              # repeat the whole run 2,000 times
    runs.append(a_or_b_count(1000))
runs.sort()
print(runs[50], runs[-51])         # trim 50 runs (2.5%) from each end
```

The printed pair brackets the middle 95% of simulated counts. Expect roughly **775 to 825**, with small differences between seeds.

**Step 5: Judge.** 786 is inside the band, so the log is consistent with the setting. *Why:* a router that really uses these weights often produces counts this far from 800. This does not **prove** the weights are exactly right, since nearby weights could also produce 786.

The 95% cut is a chosen convention, so choose it before looking at the data. Even a correct model lands outside this band about 1 time in 20.

#### Faded example: your turn

A help desk model says incoming tickets arrive with these relative amounts:

| Priority | low | medium | high | urgent |
| --- | --- | --- | --- | --- |
| Parts | 8 | 6 | 4 | 2 |

**Step 1 (done):** there are 20 parts, so the weights are 0.40, 0.30, 0.20 and 0.10.

**Step 2 (done):** the event is "high or urgent", written {high, urgent}.

> [!question] Complete steps 3 to 5  
> In 2,000 tickets, 690 were high or urgent. Simulating the model gives a middle-95% band of about 560 to 640.
>
> 3. Find $P(\text{high or urgent})$.
> 4. Find the predicted count.
> 5. State your verdict and what it does and does not show.

> [!check]- Answer & Why  
> 3. $0.20 + 0.10 = 0.30$. A ticket has one priority, so the two weights add.  
> 4. $2000 \times 0.30 = 600$.  
> 5. 690 is well outside 560 to 640, so this is strong evidence against the model **as applied to these tickets**. It does not say why. The weights may be wrong, the mix may have changed, or priorities may be recorded differently from what the model assumes.

#### Misconception 1: "Three outcomes, so each has probability 1/3"

The axioms require weights that are non-negative and total 1. They do **not** require equal weights. Equal weights are an extra assumption that needs a reason, such as physical symmetry.

**Test it.** Suppose A receives 500 of 1,000 requests. An equal-weights model predicts about 333, with a middle-95% band of about 304 to 363. The count of 500 is far outside, so that model fails. The number of names on a list tells you nothing about how chance is shared among them.

#### Misconception 2: "The data differ from the model, so the model is wrong"

Even when A's weight is exactly 0.5, a run of 1,000 requests gives exactly 500 only about 2.5% of the time. A rule that rejects every gap would reject a correct model in most runs.

The size of a gap has to be judged against the number of trials. Here A receives 52% each time, under the model $P(A)=0.5$:

| Requests | A observed | Approximate middle-95% band | Verdict |
| --- | --- | --- | --- |
| 100 | 52 | 40 to 60 | Consistent |
| 1,000 | 520 | 469 to 531 | Consistent |
| 100,000 | 52,000 | 49,690 to 50,310 | Evidence against |

As you saw when flipping and rolling repeatedly, relative frequency tends to settle as trials pile up. The band, measured as a **share**, gets narrower, so a steady 2-point gap eventually stands out.

#### Where the model breaks: drifting weights

**Drift** means the weights change while you are collecting data. Imagine someone changes the router halfway through 1,000 requests:

| Period | Weights A, B, C | Typical counts A, B, C |
| --- | --- | --- |
| First 500 | 0.7, 0.2, 0.1 | 350, 100, 50 |
| Last 500 | 0.3, 0.4, 0.3 | 150, 200, 150 |
| **All 1,000** | no single setting | **500, 300, 200** |

The totals match the 0.5, 0.3, 0.2 model perfectly, yet that model describes neither half. For 500 requests it predicts A near 250, with a band of about 228 to 272. Both 350 and 150 are far outside.

So when weights might drift, split the data by time and check each piece. The simulation also assumes every request uses the same weights **regardless of where earlier requests went**. If the router keeps sending a returning user to the same server, that assumption fails and the simulated band can be too narrow.

### Exit Check (Production & Transfer)

Close the notes above. You may run Python, but write the model and code yourself.

> [!question] 1. Explain the cause  
> Why may you add weights to get an event's probability? And why can "favorable faces over total faces" fail for a loaded die when "favorable tickets over total tickets" works?

> [!check]- Answer & Why  
> One trial produces exactly one outcome, so separate outcomes cannot happen together. The additivity axiom then lets their probabilities add.
>
> Favorable over total needs **equally likely** items. In the bag model the tickets are equally likely by assumption, but the faces own different numbers of tickets. Counting faces gives a face with 8 tickets the same importance as a face with 2.

> [!question] 2. Apply it to something new  
> When a game monster is defeated, exactly one thing happens: nothing drops (0.50), a coin drops (0.30), a potion drops, or a gem drops. A potion is 3 times as likely as a gem.
>
> - (a) Write the full model.
> - (b) Find $P(\text{potion or gem})$.
> - (c) Over 400 defeats, you see 27 gems. Write a simulation and judge the model.
> - (d) Over 40,000 defeats, you see 2,700 gems. Judge again and explain any change.

> [!check]- Answer & Why  
> **(a)** Let $g$ be the gem weight, so the potion weight is $3g$. The total is 1:
>
> $$
> 0.50 + 0.30 + 3g + g = 1 \;\Rightarrow\; 4g = 0.20 \;\Rightarrow\; g = 0.05
> $$
>
> The model is nothing 0.50, coin 0.30, potion 0.15, gem 0.05.
>
> **(b)** $0.15 + 0.05 = 0.20$.
>
> **(c)** The predicted count is $400 \times 0.05 = 20$.
>
> 
>
```python
import random

def drop():
    u = random.random()
    if u < 0.50:
        return "nothing"
    if u < 0.80:
        return "coin"
    if u < 0.95:
        return "potion"
    return "gem"

def gem_count(n):
    count = 0
    for _ in range(n):
        if drop() == "gem":
            count += 1
    return count

random.seed(1)
runs = []
for _ in range(2000):
    runs.append(gem_count(400))
runs.sort()
print(runs[50], runs[-51])
```
>
> The band is roughly 12 to 29. The count of 27 is inside, so it is consistent with the model even though it is well above 20.
>
> **(d)** The predicted count is 2,000 and the band is roughly 1,915 to 2,085. The count of 2,700 is far outside. The observed share is 6.75% both times, but with many more trials a correct 5% model very rarely strays that far. Next, check the code that picks drops and whether the weights changed during the period.
>
> To simulate 40,000 defeats, use 200 runs and `print(runs[5], runs[-6])`. This is faster, though the band endpoints will be rougher.

### Retention Anchors

**Core primitives**

- **Model:** outcomes with no gaps or overlaps, plus non-negative weights totalling 1.
- **Event probability:** the sum of the weights of the outcomes in the event.
- **Predicted count:** trials times event probability. **Observed count:** what happened.

**Causal edges**

- One outcome per trial → no overlap between outcomes → weights add.
- Chance in each trial → counts wobble → a gap alone does not refute a model.
- More trials → narrower band as a share → smaller lasting gaps can be detected.

**Boundary conditions**

- Equal weights need a stated reason. A list of names is not one.
- "Inside the band" means consistent, not proven.
- One fixed model fails when weights drift. Totals can hide it, so check over time.
- The band you simulate is only as good as the assumptions in your trial function.

## Chapter 2 Synthesis: From Counting Pictures to Probability Rules

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    E["Experiment: one outcome per trial"] --> L["Outcome list with no gaps and no overlaps"]
    L --> W["Weights: non-negative, total 1"]
    R["Stated reason for equal weights, such as symmetry"] --> EQ["Special case: favourable count over total count"]
    EQ --> W
    W --> EV["Event probability: sum the weights inside the event"]
    W -->|"satisfies"| AX["Axioms: non-negative, whole space is 1, disjoint pieces add"]
    AX --> NOT["Complement: 1 minus P of A"]
    AX --> OR["Addition: subtract the overlap once"]
    AX --> LEG["Legality check: every region is 0 or more, all total 1"]
    EV --> PRED["Predicted count: trials times probability"]
    PRED --> CMP["Compare observed count with simulated band, overall and over time"]
    CMP -->|"inside"| OK["Consistent, not proven"]
    CMP -->|"outside"| REV["Question the weights and assumptions"]
    REV --> W
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode |
| --- | --- | --- | --- |
| **Complement** vs **addition rule** | You want "not A", or "none" is easier to count than "at least one" | You want "A or B" and know the overlap | Adding many cases when one subtraction would do |
| **Mutually exclusive** vs **complements** | The events share no outcome | They share no outcome **and** together cover everything | Writing $P(B) = 1 - P(A)$ while some outcomes are in neither |
| **A or B** vs **exactly one** | "Both" counts as success: subtract the overlap once | "Both" does not count: subtract it twice | Answering one question with the other's formula |
| **Counting outcomes** vs **summing weights** | There is a stated reason for equal weights | Weights differ, or are given | Treating a list of names as equally likely |
| **Legal model** vs **accurate model** | Checking that the numbers can all be true together | Checking that they match the real object | "It totals 1, so it is right" |
| **Predicted count** vs **observed count** | Stating what the model expects | Reporting what happened | Rejecting a model over any gap at all |
| **Overall totals** vs **checks over time** | Weights have a reason to stay fixed | Weights might drift | A high stretch and a low stretch cancel and hide the change |

### Interleaved Practice Set

Decide which idea each question needs before you calculate.

> [!question] Problem 1: The uneven die  
> A die has these weights for faces 1 to 6: 0.10, 0.10, 0.15, 0.15, 0.20, 0.30. Let A be "even" and B be "greater than 3".
>
> Find $P(A \text{ or } B)$, $P(\text{neither})$ and $P(\text{exactly one})$. A friend says $P(A \text{ or } B) = 4/6$. What went wrong?

> [!check]- Answer & Why
>
> - The weights total 1.00 and none is negative, so the model is legal.
> - $P(A) = 0.10 + 0.15 + 0.30 = 0.55$
> - $P(B) = 0.15 + 0.20 + 0.30 = 0.65$
> - Overlap, faces 4 and 6: $0.15 + 0.30 = 0.45$
> - $P(A \text{ or } B) = 0.55 + 0.65 - 0.45 = 0.75$
> - $P(\text{neither}) = 1 - 0.75 = 0.25$, which matches faces 1 and 3.
> - $P(\text{exactly one}) = 0.55 + 0.65 - 2(0.45) = 0.30$, which matches faces 2 and 5.
>
> The friend counted the right faces but gave them equal weights. Counting favourable over total only works when equal weights are justified.

> [!question] Problem 2: Two error reports  
> Each visit to a site may hit a login error (L), a payment error (P), both, or neither.
>
> - Report X: $P(L) = 0.6$, $P(P) = 0.5$, $P(\text{neither}) = 0.2$
> - Report Y: $P(L) = 0.6$, $P(P) = 0.1$, $P(\text{neither}) = 0.2$
>
> For each report, find $P(\text{both})$ and decide whether the report is legal.

> [!check]- Answer & Why  
> Work backwards: $P(L \text{ or } P) = 1 - 0.2 = 0.8$, so $P(\text{both}) = P(L) + P(P) - 0.8$.
>
> **Report X:** $P(\text{both}) = 0.3$. The four disjoint regions are L only 0.3, P only 0.2, both 0.3 and neither 0.2. All are non-negative and they total 1, so it is **legal**.
>
> **Report Y:** $P(\text{both}) = -0.1$. This breaks non-negativity, so it is **illegal**. No amount of data can rescue it, because the three numbers cannot all be true of the same visits.
>
> Report X being legal does not show that it is accurate.

> [!question] Problem 3: Three outcomes, three equal weights?  
> Two fair coins are tossed, and neither affects the other. Sam lists the outcomes as "0 heads, 1 head, 2 heads" and gives each weight $1/3$.
>
> 1. Is Sam's model legal?
> 2. What does it predict for "at least one head" in 1200 trials? What does a better model predict?
> 3. You observe 894. In simulations, the middle 95% of counts is 768 to 832 under Sam's model and 871 to 929 under the better one. What do you conclude?

> [!check]- Answer & Why
>
> 1. **Yes.** The list has no gaps or overlaps, and the weights are non-negative and total 1.
> 2. Sam: $P = 1 - 1/3 = 2/3$, giving **800**. Better: the equally likely outcomes are HH, HT, TH and TT, so $P = 1 - 1/4 = 3/4$, giving **900**. "1 head" covers two of these, so its weight should be $1/2$.
> 3. 894 is far outside Sam's band, which is strong evidence against his weights. It is inside the other band, so it is **consistent** with the four-outcome model, though not proof of it.

> [!question] Problem 4: A steady total  
> A server model says that for each request, $P(\text{slow}) = 0.20$, $P(\text{failed}) = 0.05$ and $P(\text{both}) = 0.04$.
>
> 1. What is the probability that a request is neither slow nor failed?
> 2. You see 130 slow requests out of 1000 in the morning and 270 out of 1000 in the afternoon. The simulated band for slow requests is 175 to 225 per 1000, and 365 to 435 per 2000. Does the model survive?

> [!check]- Answer & Why
>
> 1. $P(\text{slow or failed}) = 0.20 + 0.05 - 0.04 = 0.21$, so $P(\text{neither}) = 0.79$.
> 2. **Not as one fixed model for the whole day.** The total, 400, is exactly the predicted count. But 130 is below the morning band and 270 is above the afternoon band. The two departures cancel in the total.
>
> The data suggest that the chance of a slow request changed. They do not say why.

### Novel Transfer Challenge

> [!question] The museum case  
> A display case has three alarms: heat (H), moisture (M) and vibration (V). The maker's model gives these probabilities for any one night:
>
| Event | Probability |
| --- | --- |
| H | 0.10 |
| M | 0.20 |
| V | 0.12 |
| H and M | 0.05 |
| H and V | 0.03 |
| M and V | 0.06 |
| All three | 0.02 |
>
> 1. A guard says the chance of some alarm is $0.10 + 0.20 + 0.12 = 0.42$. Audit this.
> 2. Find $P(\text{at least one})$, $P(\text{none})$ and $P(\text{exactly one})$.
> 3. Logs show nights with at least one alarm: **90** of the first 300 and **132** of the next 300. Under your model, simulated bands are 75 to 105 per 300 nights and 158 to 202 per 600. What do you conclude? Does the second stretch show that the guard was right?

> [!check]- Answer & Why  
> **1.** Adding the three singles counts a night with two alarms twice and a night with all three alarms three times. The stated overlaps are not zero, so 0.42 is too high.
>
> **2.** Draw three circles and fill the regions from the centre outwards. Each "pair only" region is the pair minus the centre.
>
| Region | Probability |
| --- | --- |
| All three | 0.02 |
| H and M only | 0.03 |
| H and V only | 0.01 |
| M and V only | 0.04 |
| H only | $0.10 - 0.03 - 0.01 - 0.02 = 0.04$ |
| M only | $0.20 - 0.03 - 0.04 - 0.02 = 0.11$ |
| V only | $0.12 - 0.01 - 0.04 - 0.02 = 0.05$ |
>
> - $P(\text{at least one})$ is the sum of the seven disjoint regions: **0.30**.
> - $P(\text{none}) = 1 - 0.30 =$ **0.70**.
> - $P(\text{exactly one}) = 0.04 + 0.11 + 0.05 =$ **0.20**.
>
> All regions are non-negative and, with "none", total 1, so the model is legal.
>
> **3.** The model predicts 90 per 300 nights. The first stretch matches. The second, 132, is far above the band, and the total of 222 is also outside 158 to 202. One fixed set of weights with these values does not fit both stretches.
>
> This does **not** validate the guard's reasoning. His figure predicts 126 per 300, which is close to 132, and 0.42 would be correct if the alarms never overlapped while keeping the same individual probabilities. That is a different model from the one stated. To test it, check the logs for nights with two or more alarms, and check whether each alarm's own rate changed. A count near a prediction does not show that the model behind it is right.


# Conditional Probability: Shrinking the World

## Filter, Then Recount

## Filter, Then Recount

### Advance Organizer

In Chapter 1 you counted favorable outcomes over total outcomes, and in Chapter 2 you gave outcomes unequal weights. This unit answers the next problem: **you learn something partial about a result. What are the chances now?**

For example, two dice have been rolled, you haven't seen them, and someone tells you the first one shows 5. Some outcomes are now impossible, so your "total" has to change. This is the old question **"Out of what?"** from the proportions unit.

Three quick refreshers:

- **Trial functions, tallies and seeds:** a simulation repeats a random trial many times and counts what happens, and a seed makes the run repeatable.
- **NOT and OR:** $P(\text{not } A) = 1 - P(A)$, and when adding for "A or B" you must not count the overlap twice.
- **Unequal outcomes:** a model is a list of outcomes with weights of zero or more that total 1.

Three new words:

- A **condition** is the thing you have learned ("the first die is 5").
- A **conditional probability** is a probability worked out after taking the condition into account.
- We write it $P(A \mid B)$ and read it "the probability of $A$ **given** $B$". The bar $\mid$ means "given". It is not a division sign.

> [!question] Entry Prediction  
> Two fair dice are rolled. Across all 36 outcomes, the chance that the sum is at least 8 is $15/36 \approx 0.42$. You now learn that **the first die shows 5**. What is the chance that the sum is at least 8?
>
> (a) $15/36$ (b) $4/36$ (c) $4/6$ (d) something else
>
> Commit to one, and say what you counted "out of".

> [!check]- Answer & Why  
> **(c), $4/6 \approx 0.67$.** Only 6 outcomes still fit the news: $(5,1)$ through $(5,6)$. Four of them have a sum of at least 8.
>
> (a) ignores what you learned. (b) counts the right 4 outcomes but still divides by all 36, including 30 that you know did not happen.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Run the experiment

The script below rolls two dice 36,000 times. It **keeps** only the rolls whose first die is 5, then recounts among those.

```python
import random

random.seed(7)

kept = 0      # rolls that pass the filter (first die is 5)
hits = 0      # kept rolls whose sum is at least 8

for trial in range(36000):
    first = random.randint(1, 6)
    second = random.randint(1, 6)
    if first == 5:                   # the filter
        kept = kept + 1
        if first + second >= 8:      # asked only of kept rolls
            hits = hits + 1

print("kept:", kept)
print("hits:", hits)
print("share among kept:", hits / kept)
print("share among all rolls:", hits / 36000)
```

> [!question] Predict the output  
> Roughly what will `kept` be? Which of the two shares will be near $0.67$?

> [!check]- Answer & Why
>
> 
>
```
kept: 6023
hits: 3955
share among kept: 0.6566495102108584
share among all rolls: 0.10986111111111112
```
>
> `kept` is near $36000 \times 1/6 = 6000$. The share **among kept** settles near $4/6$. The share among all rolls settles near $4/36 \approx 0.11$, which answers a different question: how often are *both* things true?
>
> Notice that only 6,023 trials helped answer the conditional question. The other 29,977 were thrown away.

#### Step 2: Picture the shrinking world

Rows are the first die, columns are the second, and each cell shows the sum.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 330" style="max-width:420px;width:100%;font-family:sans-serif;font-size:14px">  
<title>Two-dice grid filtered to first die 5 (svg_diagram)</title>  
<rect x="150" y="210" width="160" height="40" fill="`#f59e0b`" fill-opacity="0.4" />  
<g stroke="currentColor" stroke-opacity="0.3" fill="none">  
<path d="M70 50H310M70 90H310M70 130H310M70 170H310M70 210H310M70 250H310M70 290H310" />  
<path d="M70 50V290M110 50V290M150 50V290M190 50V290M230 50V290M270 50V290M310 50V290" />  
</g>  
<rect x="70" y="210" width="240" height="40" fill="none" stroke="currentColor" stroke-width="3" />  
<g fill="currentColor" text-anchor="middle">  
<text x="190" y="18">second die</text>  
<text x="25" y="170" transform="rotate(-90 25 170)">first die</text>  
<text x="90" y="42">1</text><text x="130" y="42">2</text><text x="170" y="42">3</text><text x="210" y="42">4</text><text x="250" y="42">5</text><text x="290" y="42">6</text>  
<text x="55" y="75">1</text><text x="55" y="115">2</text><text x="55" y="155">3</text><text x="55" y="195">4</text><text x="55" y="235">5</text><text x="55" y="275">6</text>  
<g opacity="0.35">  
<text x="90" y="75">2</text><text x="130" y="75">3</text><text x="170" y="75">4</text><text x="210" y="75">5</text><text x="250" y="75">6</text><text x="290" y="75">7</text>  
<text x="90" y="115">3</text><text x="130" y="115">4</text><text x="170" y="115">5</text><text x="210" y="115">6</text><text x="250" y="115">7</text><text x="290" y="115">8</text>  
<text x="90" y="155">4</text><text x="130" y="155">5</text><text x="170" y="155">6</text><text x="210" y="155">7</text><text x="250" y="155">8</text><text x="290" y="155">9</text>  
<text x="90" y="195">5</text><text x="130" y="195">6</text><text x="170" y="195">7</text><text x="210" y="195">8</text><text x="250" y="195">9</text><text x="290" y="195">10</text>  
<text x="90" y="275">7</text><text x="130" y="275">8</text><text x="170" y="275">9</text><text x="210" y="275">10</text><text x="250" y="275">11</text><text x="290" y="275">12</text>  
</g>  
<text x="90" y="235">6</text><text x="130" y="235">7</text><text x="170" y="235">8</text><text x="210" y="235">9</text><text x="250" y="235">10</text><text x="290" y="235">11</text>  
<text x="190" y="315">outline = kept world; shading = hits (svg_diagram)</text>  
</g>  
</svg>

**Worked example: $P(\text{sum} \ge 8 \mid \text{first die} = 5)$**

| Step | Do | Why |
| --- | --- | --- |
| 1. Name the condition | "First die is 5" | It decides which outcomes survive. |
| 2. Filter and count | 6 outcomes survive | This is the new denominator. |
| 3. Say it aloud | "Out of the **6** outcomes with first die 5…" | It stops you from reaching for 36. |
| 4. Count hits among survivors | Sums 8, 9, 10, 11 give **4** | A crossed-out outcome cannot be a hit. |
| 5. Divide | $4/6 = 2/3$ | Favorable over total, inside the smaller world. |
| 6. Cross-check | Simulation gave $0.657$ | It is close to $0.667$, as expected from random trials. |

This is **conditioning as restricting the sample space**: cross out every outcome that contradicts the condition, then measure within what is left. It relies on the assumption that all 36 ordered pairs are equally likely (fair dice).

#### Step 3: Put the counts in a table

A **two-way frequency table** sorts one collection of items by two questions at once and shows how many land in each combination. Here are the same 36 outcomes:

|  | sum ≥ 8 | sum ≤ 7 | Row total |
| --- | --- | --- | --- |
| **first die is 5** | **4** | **2** | **6** |
| first die is not 5 | 11 | 19 | 30 |
| Column total | 15 | 21 | 36 |

Conditioning on "first die is 5" means **keep that row and ignore the rest**. The row total, 6, is the denominator.

#### Step 4: The general rule

Start with the counts and divide both top and bottom by 36. The value of the fraction stays the same:

$$
\frac{4}{6} = \frac{4/36}{6/36}
$$

The top is the probability that both things happen. The bottom is the probability of the condition. So:

$$
P(A \mid B) = \frac{P(A \text{ and } B)}{P(B)}, \qquad \text{provided } P(B) > 0
$$

Here $B$ is the condition and $A$ is what you are asking about. In words: **the weight of the hits inside $B$, as a share of all the weight in $B$.**

### First-Principles Mechanism & Misconceptions

```mermaid
flowchart TD
    S["All outcomes, total weight 1"] --> F{"Is the outcome in B?"}
    F -- "No" --> X["Cross it out"]
    F -- "Yes" --> K["Kept world, total weight P(B)"]
    K --> Z{"Is P(B) above 0?"}
    Z -- "No" --> U["Undefined: nothing to measure inside"]
    Z -- "Yes" --> H["Weight of kept outcomes also in A"]
    H --> D["Divide by P(B)"]
```

#### Why divide by $P(B)$? A worked example with weights

A loaded die (one that is not fair) has these model weights:

| Face | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| Weight | 0.1 | 0.1 | 0.1 | 0.2 | 0.2 | 0.3 |

Find $P(\text{even} \mid \text{at least } 4)$.

1. **Filter:** faces 4, 5, 6 survive.
2. **New denominator:** $0.2 + 0.2 + 0.3 = 0.7$. The survivors no longer total 1.
3. **Hits among survivors:** faces 4 and 6, with weight $0.2 + 0.3 = 0.5$.
4. **Divide:** $0.5 / 0.7 = 5/7 \approx 0.71$.

Dividing by 0.7 rescales the survivors to $2/7, 2/7, 3/7$, which total 1 again. Face 6 was 1.5 times as heavy as face 4 before, and it still is. The news removes outcomes, but in this model it gives no reason to favor one survivor over another.

You cannot just count faces here: "2 out of 3" would be wrong because the faces do not have equal weights.

#### Faded examples

> [!question] Faded 1: a table  
> A shelf survey of 200 library books:
>
|  | borrowed | not borrowed | Total |
| --- | --- | --- | --- |
| **paperback** | 90 | 60 | 150 |
| **hardcover** | 20 | 30 | 50 |
| **Total** | 110 | 90 | 200 |
>
> One book is picked at random, each equally likely. Find $P(\text{borrowed} \mid \text{paperback})$.  
> Step 1 is done: the condition is "paperback". Now give the new denominator, the hits, and the answer.

> [!check]- Answer & Why  
> Out of the **150** paperbacks, **90** are borrowed: $90/150 = 0.6$. The hardcover row is crossed out. The formula agrees: $(90/200) / (150/200) = 0.45/0.75 = 0.6$.

> [!question] Faded 2: weights  
> A spinner has weights red 0.1, blue 0.2, green 0.3, yellow 0.4. You learn it did **not** land on yellow. Find the chance it landed on green. State $P(B)$ first.

> [!check]- Answer & Why  
> $P(B) = 1 - 0.4 = 0.6$ by the complement rule. The hit weight is 0.3, so the answer is $0.3/0.6 = 0.5$. As a check, the rescaled weights $1/6, 1/3, 1/2$ total 1.

#### Misconception 1: "$P(A \mid B)$ is the same as $P(A \text{ and } B)$"

> [!question] Predict  
> Someone claims $P(\text{sum} \ge 8 \mid \text{first} = 5) = 4/36$. If that were true, what would $P(\text{sum} \le 7 \mid \text{first} = 5)$ be, using the same method? What should the two add up to?

> [!check]- Refute & Repair  
> **Refute:** the same method gives $2/36$, so the two add to $6/36$. But every roll with first die 5 has a sum that is *either* at least 8 *or* at most 7, so they must add to 1.
>
> An even sharper test: $P(\text{first}=5 \mid \text{first}=5)$ must be 1, but $P(\text{first}=5 \text{ and first}=5)$ is only $1/6$.
>
> **Repair:** "and" is measured against the **whole world**. "Given" is measured against the **kept world**. The two values are equal only if $P(B) = 1$ or $P(A \text{ and } B) = 0$.

#### Misconception 2: "Conditioning on $B$ means $B$ caused $A$"

> [!question] Predict  
> Find $P(\text{first die} = 6 \mid \text{sum} \ge 10)$. Then decide: did the large sum *make* the first die come up 6?

> [!check]- Refute & Repair  
> The kept world is $(4,6), (5,5), (6,4), (5,6), (6,5), (6,6)$. Three of these six start with 6, so the answer is $3/6 = 0.5$, up from $1/6$.
>
> **Refute:** the sum is calculated *from* the dice after they land. It cannot have pushed the first die anywhere.
>
> **Repair:** "given $B$" means "among the cases where $B$ is true". It is a filter on records, and you can filter using something that happened or was calculated later. A changed probability tells you what the news lets you infer, not what caused what.

#### Where the model breaks

Ask for $P(\text{first} = 5 \mid \text{sum} = 13)$. No outcome survives, so you get $0/0$. The conditional probability is **undefined**, which is different from being zero. In a script, `hits / kept` with `kept = 0` stops with a `ZeroDivisionError`.

A simulation can also have very few survivors even when $P(B) > 0$. The estimate then rests on only those few trials and can be far from the true value.

In this unit, "given $B$" always means that the only thing you learned is that the outcome is in $B$.

### Contrasting Cases

All rows use two fair dice. Without any condition, $P(\text{sum} \ge 8) = 15/36 \approx 0.42$.

| Question | World you measure in | Hits | Result |
| --- | --- | --- | --- |
| Sum ≥ 8 **given** first die is 5 | 6 outcomes | 4 | $\approx 0.67$, goes up |
| Sum ≥ 8 **given** first die is 2 | 6 outcomes | 1, namely $(2,6)$ | $\approx 0.17$, goes down |
| Sum ≥ 8 **given** at least one die is 6 | 11 outcomes | 9 | $\approx 0.82$ |
| *Non-example:* first die is 5 **and** sum ≥ 8 | all 36 | 4 | $\approx 0.11$, no filter |
| *Boundary:* sum ≥ 8 **given** sum is 13 | 0 outcomes | none | undefined |

The "at least one 6" world has 11 outcomes, not 12, because $(6,6)$ must be counted only once.

Wording to watch: "given that", "among those who" and "of the ones that" signal a filter. A plain "both … and …" asks about the whole world.

### Exit Check (Unassisted Production)

Work each one without looking back. Say the denominator before you divide.

> [!question] 1. Mechanism recall  
> Explain in your own words why the formula divides by $P(B)$. What goes wrong if you skip that step?

> [!check]- Answer & Why  
> After learning $B$, only outcomes in $B$ remain, and their total weight is $P(B)$, not 1. Dividing by $P(B)$ rescales them to total 1 while keeping their sizes relative to each other. Without it you have $P(A \text{ and } B)$, which is still measured against the whole world.

> [!question] 2. Discrimination  
> Records of 500 commutes, one picked at random:
>
|  | late | on time | Total |
| --- | --- | --- | --- |
| **bus** | 60 | 240 | 300 |
| **bike** | 20 | 180 | 200 |
| **Total** | 80 | 420 | 500 |
>
> (a) Find the chance of "late, given bus". (b) Find the chance of "bus and late". (c) A colleague says conditioning shows that taking the bus *causes* lateness. Respond.

> [!check]- Answer & Why  
> (a) Out of **300** bus commutes, 60 were late: $0.20$.  
> (b) Out of **all 500**, 60 were both: $0.12$.  
> (c) Filtering shows that lateness is more common among bus records (0.20) than bike records (0.10). It does not show why. For instance, bus riders might live farther away.

> [!question] 3. Novel transfer  
> Cards numbered 1 to 4 are shuffled, and two are drawn **without replacement**, in order.  
> (a) Find $P(\text{first card} = 4 \mid \text{sum} \ge 5)$, and state your model assumption.  
> (b) What is $P(\text{first card} = 4 \mid \text{sum} = 9)$?

> [!check]- Answer & Why  
> (a) Assume all $4 \times 3 = 12$ ordered pairs are equally likely, which a thorough shuffle justifies. The pairs with sum at least 5 are $(1,4), (4,1), (2,3), (3,2), (2,4), (4,2), (3,4), (4,3)$: **8** survivors. Three of them start with 4, so the answer is $3/8 = 0.375$, up from $0.25$.  
> (b) The largest possible sum is $4 + 3 = 7$. $P(B) = 0$, so it is undefined.

> [!question] 4. Spiral link: equally likely counting  
> A fair coin is flipped three times. Given **at least one head**, what is the chance of **exactly two heads**? What lets you use counting here?

> [!check]- Answer & Why  
> By symmetry, all 8 sequences are equally likely. "At least one head" removes only TTT, leaving **7** (total minus the complement). HHT, HTH and THH are hits, so the answer is $3/7 \approx 0.43$, compared with $3/8$ before the news.

### Retention Anchors

**Primitives**

- **Conditioning:** cross out what contradicts the news, then recount.
- **Formula:** $P(A \mid B) = P(A \text{ and } B) / P(B)$, with $P(B) > 0$.
- **Two-way table:** conditioning on a row category keeps that row, and its total is the denominator.

**Causal edges**

- Learning $B$ → outcomes outside $B$ are removed → remaining weight is $P(B)$ → divide to restore a total of 1.
- Smaller world → the probability of $A$ may change.
- Fewer surviving trials → a less reliable simulation estimate.

**Refuted misconceptions**

- ✗ "Given" means "and". They use different reference wholes.
- ✗ "Given $B$" means $B$ caused $A$. It only says which cases you are counting.

**Habit:** before dividing, say "Out of the ___ where $B$ is true, ___ also have $A$."

## The Inversion Trap: P(A | B) Is Not P(B | A)

## The Inversion Trap: P(A | B) Is Not P(B | A)

### Advance Organizer

In the last unit you shrank the world: keep only the cases where something is true, then recount. This unit shows that you can shrink the world in **two different directions**, and the two answers can be far apart.

**The problem it solves:** "90% of spam says *free*" and "90% of emails that say *free* are spam" sound alike, but they are different claims. Mixing them up leads to wrong conclusions about spam filters, software bugs and security alarms.

**Two quick refreshers**

- **Filter, Then Recount:** to find $P(A \mid B)$, read "probability of $A$ given $B$", keep only the $B$ cases and count what share of them are also $A$.
- **A Fraction of a Fraction:** "90% of the 10% of emails that are spam" means $0.90 \times 0.10 = 0.09$ of all emails.

**Words used here**

- **Legit:** an email that is not spam.
- **Direction of conditioning:** which group you filter to (the one written after the bar).
- **Base rate:** the share of the *whole* collection that belongs to a group, before any filtering.

---

> [!question] Entry Prediction  
> An inbox holds 1,000 emails.
>
> - 100 are spam, and 90 of those contain the word *free*.
> - 900 are legit, and 360 of those also contain *free*.
>
> You pick an email that contains *free*. What share of such emails are spam: about **90%**, **50%**, **20%** or **10%**? Commit to one before opening the answer.

> [!check]- Answer & Why  
> **20%.** You are looking only at emails that contain *free*. There are $90 + 360 = 450$ of them, and 90 are spam: $90/450 = 0.20$.
>
> If you chose 90%, you answered a different question: "What share of *spam* contains *free*?" If you chose 10%, you gave the share of spam in the whole inbox and did not use the word at all.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: One table of counts

|  | says *free* | no *free* | **row total** |
| --- | --- | --- | --- |
| **spam** | 90 | 10 | **100** |
| **legit** | 360 | 540 | **900** |
| **column total** | **450** | **550** | **1,000** |

**Explicit assumption:** we pick one of these 1,000 emails at random, and each is equally likely to be picked. That lets a share of the count serve as a probability.

#### Step 2: Worked example, reading the same cell two ways

**Question 1: Of the spam, what share says *free*?**

1. Find the group you are already inside: **spam**. *Why:* "of the spam" tells you to discard all legit mail.
2. Read along the spam **row**. Its total is 100. *Why:* this is your new whole.
3. Count the *free* emails inside that row: 90.
4. Divide: $P(\text{free} \mid \text{spam}) = 90/100 = 0.90$.

**Question 2: Of the emails that say *free*, what share is spam?**

1. Find the group you are already inside: **says *free***. *Why:* now you discard all mail without the word.
2. Read down the *free* **column**. Its total is 450. *Why:* this is the new whole.
3. Count the spam emails inside that column: 90.
4. Divide: $P(\text{spam} \mid \text{free}) = 90/450 = 0.20$.

The cell **90** is on top both times. The first answer is a **row share** of that cell, and the second is a **column share** of it. (Which one is a row and which a column depends on how the table is laid out. What matters is which total you divide by.)

#### Step 3: The picture

In this diagram, area stands for the number of emails. The top strip is spam and the large block below it is legit.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" width="100%" role="img" aria-label="(svg_diagram) The same 90 emails compared with two different wholes">  
<rect x="0" y="0" width="640" height="360" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="13" fill="`#111111`">  
<text x="320" y="18" text-anchor="middle" font-weight="bold">(svg_diagram) Same cell of 90, two different wholes</text>  
<text x="150" y="46" text-anchor="middle">Whole = spam (100)</text>  
<text x="490" y="46" text-anchor="middle">Whole = says "free" (450)</text>  
<rect x="20" y="60" width="260" height="260" fill="`#f3f4f6`" stroke="`#9ca3af`" />  
<rect x="20" y="60" width="260" height="26" fill="`#bfdbfe`" />  
<rect x="20" y="60" width="234" height="26" fill="`#1d4ed8`" />  
<rect x="20" y="60" width="260" height="26" fill="none" stroke="`#111111`" stroke-width="3" />  
<text x="137" y="78" text-anchor="middle" fill="`#ffffff`">spam + free: 90</text>  
<text x="267" y="78" text-anchor="middle">10</text>  
<line x1="124" y1="86" x2="124" y2="320" stroke="`#9ca3af`" />  
<text x="72" y="208" text-anchor="middle">legit, free: 360</text>  
<text x="202" y="208" text-anchor="middle">legit, no free: 540</text>  
<rect x="360" y="60" width="260" height="260" fill="`#f3f4f6`" stroke="`#9ca3af`" />  
<rect x="360" y="86" width="104" height="234" fill="`#bfdbfe`" />  
<rect x="360" y="60" width="234" height="26" fill="`#1d4ed8`" />  
<path d="M360 60 H594 V86 H464 V320 H360 Z" fill="none" stroke="`#111111`" stroke-width="3" />  
<text x="477" y="78" text-anchor="middle" fill="`#ffffff`">spam + free: 90</text>  
<text x="607" y="78" text-anchor="middle">10</text>  
<text x="412" y="208" text-anchor="middle">legit, free: 360</text>  
<text x="542" y="208" text-anchor="middle">legit, no free: 540</text>  
<text x="150" y="345" text-anchor="middle" font-weight="bold">90 / 100 = 0.90</text>  
<text x="490" y="345" text-anchor="middle" font-weight="bold">90 / 450 = 0.20</text>  
</g>  
</svg>

The dark cell is the same size in both panels. The heavy outline, which marks the whole you divide by, changes.

#### Step 4: Check it by simulation

> [!question] Predict the output  
> The script below draws one random email, over and over, 100,000 times. What two numbers will it print, roughly?
>
> 
>
```python
import random
random.seed(7)

# "[x] * 90" makes 90 copies; "+" joins the lists into one inbox
emails = ([("spam", "free")] * 90 + [("spam", "none")] * 10 +
          [("legit", "free")] * 360 + [("legit", "none")] * 540)

spam_draws = free_draws = both_draws = 0
for trial in range(100_000):
    kind, word = random.choice(emails)
    if kind == "spam":
        spam_draws += 1
    if word == "free":
        free_draws += 1
    if kind == "spam" and word == "free":
        both_draws += 1

print("free, given spam:", both_draws / spam_draws)
print("spam, given free:", both_draws / free_draws)
```

> [!check]- Answer & Why  
> The first is close to **0.90** and the second close to **0.20** (expect each within about 0.01). Run it to see your exact values.
>
> Both lines divide the same counter, `both_draws`. The first divides it by the number of spam draws and the second by the number of *free* draws.

#### Step 5: Translate English into a direction

To find the direction, ask: **"Which group am I already inside?"** That group goes after the bar.

```mermaid
flowchart TD
    S["English claim"] --> Q["Ask: out of what?"]
    Q --> G["That group goes AFTER the bar"]
    G --> H["The property being counted goes BEFORE the bar"]
    H --> D["Divide the overlap count by the AFTER group's total"]
```

| English claim | Out of what? | Notation |
| --- | --- | --- |
| "90% of spam says *free*" | spam | $P(\text{free} \mid \text{spam})$ |
| "If an email is spam, the chance it says *free* is 90%" | spam | $P(\text{free} \mid \text{spam})$ |
| "Emails saying *free* turn out to be spam 20% of the time" | *free* emails | $P(\text{spam} \mid \text{free})$ |
| "9% of all emails are spam and say *free*" | all emails | $P(\text{spam and free})$ |

Words such as *of*, *among*, *if* and *when* often point to the group. Treat them as clues and confirm with "out of what?"

> [!question] Faded Example  
> In the same inbox, suppose 80 spam emails and 120 legit emails contain a link. There are still 100 spam emails.
>
> 1. Overlap (spam **and** link): **80** (done for you)
> 2. $P(\text{link} \mid \text{spam})$: the whole is ____, so the share is ____
> 3. $P(\text{spam} \mid \text{link})$: the whole is ____, so the share is ____

> [!check]- Answer & Why  
> 2. The whole is the spam group, **100**: $80/100 = 0.80$.  
> 3. The whole is every email with a link, $80 + 120 =$ **200**: $80/200 = 0.40$.
>
> The top stays 80. The bottom doubles from 100 to 200, so the share is halved.

---

### First-Principles Mechanism & Misconceptions

#### Why the two differ: same top, different bottom

$$
P(A \mid B) = \frac{P(A \text{ and } B)}{P(B)} \qquad\qquad P(B \mid A) = \frac{P(A \text{ and } B)}{P(A)}
$$

"$A$ and $B$" is the same set of cases as "$B$ and $A$", so the tops match. The bottoms are the two base rates. With $A$ = spam and $B$ = *free*:

$$
P(\text{spam} \mid \text{free}) = \frac{0.09}{0.45} = 0.20 \qquad P(\text{free} \mid \text{spam}) = \frac{0.09}{0.10} = 0.90
$$

**When do they agree?** Two fractions with the same top are equal in exactly two situations:

- **The top is zero.** $A$ and $B$ never occur together, so both answers are 0.
- **The bottoms are equal.** $P(A) = P(B)$. The events can still be different: two groups of 200 that share 50 cases give $50/200 = 0.25$ both ways.

**Boundary:** both $P(A)$ and $P(B)$ must be above zero. If the group after the bar is empty, there is nothing to take a share of, and that conditional probability is undefined.

#### Base rates: the source of the gap

Keep the writing habits fixed: 90% of spam says *free*, and 40% of legit mail does. Change only how much of the inbox is spam. Holding those two percentages fixed is an **assumption** we are choosing for this experiment.

| Spam per 1,000 | Spam with *free* | Legit with *free* | All with *free* | $P(\text{free} \mid \text{spam})$ | $P(\text{spam} \mid \text{free})$ |
| --- | --- | --- | --- | --- | --- |
| 100 | 90 | 360 | 450 | 0.90 | 0.20 |
| 500 | 450 | 200 | 650 | 0.90 | about 0.69 |
| 900 | 810 | 40 | 850 | 0.90 | about 0.95 |

The first share never moves. The second goes from 0.20 to about 0.95, although no email is written any differently.

**Base-rate neglect** means judging $P(\text{spam} \mid \text{free})$ while ignoring how common spam is. In the first row, legit mail is so plentiful that its 40% (360 emails) swamps the spam's 90% (90 emails).

#### Misconception 1: "The two directions are the same number"

> [!question] Predict  
> A friend says: "100% of spam in this inbox says *free*. So 100% of emails saying *free* are spam." Does the second sentence have to follow from the first?

> [!check]- Answer & Why  
> **Refute:** no. Suppose all 1,000 emails say *free*, and 100 are spam. Then $P(\text{free} \mid \text{spam}) = 100/100 = 1.00$, while $P(\text{spam} \mid \text{free}) = 100/1000 = 0.10$. One counterexample is enough to break an "always" claim.
>
> **Repair:** the first sentence says no spam lacks the word. It says nothing about how much legit mail has it. To reverse the direction, you need that count.

#### Misconception 2: "Most bugs come from module X, so most of X is buggy"

A **module** is one section of a program's code. A **function** is a small named piece of that code.

> [!question] Predict  
> A report says 80% of buggy functions are in module X. Does this show that most of X is buggy? Does it even show that X is buggier than the rest of the code?

> [!check]- Answer & Why  
> **It shows neither.** Here is a counterexample with 1,000 functions, each counted once as buggy or clean:
>
|  | buggy | clean | total |
| --- | --- | --- | --- |
| **module X** | 40 | 860 | 900 |
| **rest** | 10 | 90 | 100 |
| **total** | 50 | 950 | 1,000 |
>
> **Refute:** $P(\text{X} \mid \text{buggy}) = 40/50 = 0.80$, but $P(\text{buggy} \mid \text{X}) = 40/900 \approx 0.044$. The rest of the code is buggy at $10/100 = 0.10$, more than twice X's rate.
>
> **Repair:** X holds most of the bugs here because X holds most of the code. To judge how buggy X is, divide by the number of functions in X.

#### What a conditional probability does not tell you

- **It does not show cause or time order.** $P(\text{spam} \mid \text{free})$ does not mean the word *made* the email spam. The bar only says which cases you kept.
- **It describes the collection you counted.** Using 0.20 for next week's mail assumes next week's mail has a similar mix and similar wording.

---

### Contrasting Cases

| Case | Overlap | Size of $A$ | Size of $B$ | $P(A \mid B)$ | $P(B \mid A)$ | What to notice |
| --- | --- | --- | --- | --- | --- | --- |
| $A$ = spam, $B$ = *free* | 90 | 100 | 450 | 0.20 | 0.90 | Unequal sizes, large gap |
| Two groups of equal size | 50 | 200 | 200 | 0.25 | 0.25 | Equal bottoms |
| Two groups that never meet | 0 | 100 | 200 | 0 | 0 | Zero top |
| $A$ = buggy, $B$ = module X | 40 | 50 | 900 | about 0.044 | 0.80 | Small group inside a lopsided table |

**Non-examples: pairs that look like a reversal but are not**

| Pair | What actually changed |
| --- | --- |
| $P(\text{spam} \mid \text{free}) = 0.20$ and $P(\text{legit} \mid \text{free}) = 0.80$ | The property **before** the bar became its complement ("not spam"). The group is the same, so the two add to 1. |
| $P(\text{spam} \mid \text{free}) = 0.20$ and $P(\text{spam and free}) = 0.09$ | The whole changed from the 450 *free* emails to all 1,000. |

A reversal **swaps the two sides of the bar**. The two reversed values need not add to 1: here $0.90 + 0.20 = 1.10$.

---

### Exit Check (Unassisted Production)

Write each answer before opening its key.

> [!question] 1. Mechanism recall  
> Without looking back, explain why $P(A \mid B)$ and $P(B \mid A)$ can differ, and state exactly when they are equal (assume both are defined).

> [!check]- Answer & Why  
> Both have the same top, the overlap of $A$ and $B$. The first divides by $P(B)$ and the second by $P(A)$. They are equal exactly when $P(A) = P(B)$, or when the overlap is zero. No other case works, because a nonzero top divided by two different bottoms gives two different results.

> [!question] 2. Discrimination  
> Let $U$ = "the support ticket is urgent" and $N$ = "the ticket is from a new user". Write each claim in notation.
>
> 1. "30% of urgent tickets come from new users."
> 2. "New users' tickets are urgent 30% of the time."
> 3. "30% of tickets are urgent ones from new users."

> [!check]- Answer & Why
>
> 1. $P(N \mid U)$. You are inside the urgent tickets.
> 2. $P(U \mid N)$. You are inside the new users' tickets.
> 3. $P(U \text{ and } N)$. The whole is all tickets, so nothing is filtered.
>
> The number 30% is identical in all three. Only the whole tells them apart.

> [!question] 3. Construct a drastic table  
> Build a two-way table of 1,000 cases where $P(A \mid B) \ge 0.95$ and $P(B \mid A) \le 0.05$. Compute both values.

> [!check]- Answer & Why  
> One solution:
>
|  | $B$ | not $B$ | total |
| --- | --- | --- | --- |
| **$A$** | 10 | 490 | 500 |
| **not $A$** | 0 | 500 | 500 |
| **total** | 10 | 990 | 1,000 |
>
> $P(A \mid B) = 10/10 = 1.00$ and $P(B \mid A) = 10/500 = 0.02$.
>
> **Why it works:** $B$ is tiny and sits almost entirely inside a much larger $A$. Any table is correct if the overlap is at least 95% of the $B$ total and at most 5% of the $A$ total.

> [!question] 4. Novel transfer  
> A security system records 1,000 logins, of which 20 are break-ins. The alarm sounds on 19 of the break-ins and on 49 of the 980 normal logins. One login is picked at random, each equally likely. Find $P(\text{alarm} \mid \text{break-in})$ and $P(\text{break-in} \mid \text{alarm})$. Then say which one you need when the alarm has just sounded.

> [!check]- Answer & Why  
> $P(\text{alarm} \mid \text{break-in}) = 19/20 = 0.95$.
>
> All alarms: $19 + 49 = 68$. So $P(\text{break-in} \mid \text{alarm}) = 19/68 \approx 0.28$.
>
> When the alarm has sounded, you know "alarm" and are asking about "break-in", so you need **0.28**. Normal logins so outnumber break-ins that their few alarms (49) are more than the alarms from real break-ins (19).

> [!question] 5. Make the two directions agree  
> Keep 90% of spam and 40% of legit mail saying *free*, in an inbox of 1,000. How many spam emails make $P(\text{spam} \mid \text{free})$ equal $P(\text{free} \mid \text{spam})$? Assume there is at least one spam email.

> [!check]- Answer & Why  
> The overlap is not zero, so the two totals must match. Let $s$ be the number of spam emails:
>
> $$
> \text{number saying free} = 0.9s + 0.4(1000 - s) = 400 + 0.5s
> $$
>
> Set this equal to $s$: $400 + 0.5s = s$, so $s = 800$.
>
> **Check:** $720 + 80 = 800$ emails say *free*, and $720/800 = 0.90$ in both directions.

> [!question] 6. Spiral link: "Out of what?" and "Filter, then recount"  
> A company states that 25% of complaints come from new customers. A manager concludes that 25% of new customers complain. Name the whole in each statement. Then invent counts showing that the conclusion can be badly wrong.

> [!check]- Answer & Why  
> The company's whole is **complaints**. The manager's whole is **new customers**.
>
> Example: 80 complaints, 20 of them from new customers, and 2,000 new customers. Assume each complaint comes from a different customer. Filtering to complaints gives $20/80 = 25\%$. Filtering to new customers gives $20/2000 = 1\%$.
>
> The original statement never mentions how many new customers there are, so it cannot settle the manager's claim.

---

### Retention Anchors

**Primitives**

- After the bar = the group you are inside = the bottom of the fraction.
- Before the bar = the property you count inside that group.
- Base rate = a group's share of the whole, before filtering.

**Causal edges**

- Same overlap on top → any difference between the two directions comes from the bottoms.
- Unequal base rates, with some overlap → $P(A \mid B) \neq P(B \mid A)$.
- Smaller group after the bar → larger conditional share, when the overlap is not zero.
- Changing the mix of the inbox → can change $P(\text{spam} \mid \text{free})$ a great deal while $P(\text{free} \mid \text{spam})$ stays fixed.

**Refuted misconceptions**

- ✗ "90% of spam says *free*, so 90% of *free* emails are spam."
- ✗ "Most bugs are in X, so most of X is buggy."
- ✗ "Most bugs are in X, so X is the buggiest code."

**The one question to carry forward:** *Out of what?*

## Multiply Along the Branches

## Multiply Along the Branches

### Advance Organizer

**Goal.** Find the chance that two or more things happen **in sequence**, when the first result can change what is left for the second.

**Use this procedure when** an experiment happens in stages (draw, then draw again) and you can say what the chances are at each stage, given what has already happened.

**Three refreshers**

- **A fraction of a fraction** is a multiplication: $\tfrac{2}{9}$ of $\tfrac{3}{10}$ is $\tfrac{3}{10}\times\tfrac{2}{9}$.
- **A counting tree** shows stages as forks. Multiplying the number of choices at each stage counts the complete routes.
- **Filter, then recount:** $P(B \mid A)$ means "keep only the cases where $A$ happened, then find the share with $B$."

**Words used below**

| Word | Meaning |
| --- | --- |
| Fork | A point where the next stage can go different ways |
| Branch | One of those ways, labelled with its probability |
| Path | A route from the start to an end, one branch per stage |
| Leaf | The end of a path: one complete result |
| Joint event | Two or more things **both** happening, such as "first defective and second defective" |

**The anchor experiment.** A batch has 10 items: 3 defective (D) and 7 good (G). You draw two, one at a time, **without replacement** (the first item is not put back).

> [!question] Entry Prediction  
> Which is the probability that **both** items are defective? Choose, and write one sentence of reasoning.
>
> - (a) $\tfrac{3}{10}\times\tfrac{3}{10}=\tfrac{9}{100}$
> - (b) $\tfrac{3}{10}\times\tfrac{2}{9}=\tfrac{6}{90}$
> - (c) $\tfrac{3}{10}+\tfrac{2}{9}=\tfrac{47}{90}$

> [!check]- Answer & Why  
> **(b).** Every draw has a $\tfrac{3}{10}$ chance of starting with a D. In only some of those cases is the second item also D, and by then the batch holds **2 D out of 9**.
>
> (a) assumes the first D is still in the batch. (c) gives "both" a bigger chance than "the first one is D" ($\tfrac{27}{90}$), which is impossible, because "both" is only a part of "the first one is D".

---

### Conceptual Why + Worked Example

#### Step 1: State the assumption

**Assumption:** at each draw, every item still in the batch is equally likely to be picked.

This is what lets you read a probability straight from the contents: defective items left, over all items left.

#### Step 2: Count before you calculate

Imagine running the experiment 900 times, with results landing exactly in proportion. (900 is chosen so every count is a whole number.)

| First draw | Runs | Left in batch | Second draw D | Second draw G |
| --- | --- | --- | --- | --- |
| D | $\tfrac{3}{10}$ of 900 = 270 | 2 D, 7 G | $\tfrac{2}{9}$ of 270 = **60** | $\tfrac{7}{9}$ of 270 = **210** |
| G | $\tfrac{7}{10}$ of 900 = 630 | 3 D, 6 G | $\tfrac{3}{9}$ of 630 = **210** | $\tfrac{6}{9}$ of 630 = **420** |

Check: $60+210+210+420=900$.

"Both defective" happens in 60 of 900 runs. Those 60 are **a fraction of a fraction**: first keep $\tfrac{3}{10}$ of all runs, then keep $\tfrac{2}{9}$ of what you kept.

$$
\frac{60}{900}=\frac{3}{10}\times\frac{2}{9}=\frac{6}{90}
$$

A second count agrees. There are $10\times 9=90$ ordered pairs of items, and $3\times 2=6$ of them are D then D.

#### Step 3: Draw the tree

Write what is **left in the batch** at each fork before writing any probability.

```mermaid
flowchart LR
    S(["Start<br/>3 D, 7 G"])
    S -->|"3/10"| D1["1st is D<br/>left: 2 D, 7 G"]
    S -->|"7/10"| G1["1st is G<br/>left: 3 D, 6 G"]
    D1 -->|"2/9"| DD["DD = 3/10 × 2/9 = 6/90"]
    D1 -->|"7/9"| DG["DG = 3/10 × 7/9 = 21/90"]
    G1 -->|"3/9"| GD["GD = 7/10 × 3/9 = 21/90"]
    G1 -->|"6/9"| GG["GG = 7/10 × 6/9 = 42/90"]
```

The second-stage labels are **conditional probabilities**. The "2/9" means $P(\text{2nd D}\mid\text{1st D})$: it applies only inside the runs that already went down the D branch.

#### Step 4: See the multiplication as area

The square stands for all runs. Its width is split by the first draw. **Each column is then split separately** by the second draw.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 410" role="img" style="max-width:420px;width:100%;font-family:sans-serif">  
 <title>Path probability as area (svg_diagram)</title>  
 <rect x="0" y="0" width="420" height="410" fill="`#ffffff`" />  
 <text x="210" y="24" text-anchor="middle" font-size="14" fill="`#111111`">Path probability as area (svg_diagram)</text>  
 <rect x="60" y="50" width="90" height="66.7" fill="`#f4a261`" stroke="`#111111`" />  
 <rect x="60" y="116.7" width="90" height="233.3" fill="`#fde8d7`" stroke="`#111111`" />  
 <rect x="150" y="50" width="210" height="100" fill="`#8ecae6`" stroke="`#111111`" />  
 <rect x="150" y="150" width="210" height="200" fill="`#e3f2fa`" stroke="`#111111`" />  
 <text x="105" y="88" text-anchor="middle" font-size="13" fill="`#111111`">DD 6/90</text>  
 <text x="105" y="238" text-anchor="middle" font-size="13" fill="`#111111`">DG 21/90</text>  
 <text x="255" y="105" text-anchor="middle" font-size="13" fill="`#111111`">GD 21/90</text>  
 <text x="255" y="255" text-anchor="middle" font-size="13" fill="`#111111`">GG 42/90</text>  
 <text x="52" y="88" text-anchor="end" font-size="13" fill="`#111111`">2/9</text>  
 <text x="368" y="105" text-anchor="start" font-size="13" fill="`#111111`">3/9</text>  
 <text x="105" y="372" text-anchor="middle" font-size="12" fill="`#111111`">1st D: 3/10</text>  
 <text x="255" y="372" text-anchor="middle" font-size="12" fill="`#111111`">1st G: 7/10</text>  
 <text x="210" y="396" text-anchor="middle" font-size="12" fill="`#111111`">The two cut heights differ: the batch differs.</text>  
</svg>

Each rectangle's area is width × height, which is first-branch probability × second-branch probability.

#### Step 5: Name the rule

You already know $P(B\mid A)=\dfrac{P(A \text{ and } B)}{P(A)}$, for $P(A)>0$. Multiply both sides by $P(A)$:

$$
P(A \text{ and } B)=P(A)\times P(B\mid A)
$$

This is the **multiplication rule** for joint events. On a tree: **multiply along a path**. With more stages, keep multiplying, and each label takes into account everything earlier on that path.

#### Step 6: Add the paths that satisfy the event

One run ends at exactly **one** leaf, so different leaves cannot happen together. Their probabilities can therefore be added.

| Event | Paths | Calculation |
| --- | --- | --- |
| Exactly one defective | DG, GD | $\tfrac{21}{90}+\tfrac{21}{90}=\tfrac{42}{90}\approx 0.467$ |
| At least one defective | DD, DG, GD | $\tfrac{6+21+21}{90}=\tfrac{48}{90}\approx 0.533$ |
| Second item defective | DD, GD | $\tfrac{6}{90}+\tfrac{21}{90}=\tfrac{27}{90}=\tfrac{3}{10}$ |

Look at the last row. **Before** you see the first item, the chance that the second is D is $\tfrac{3}{10}$. **After** you learn the first result, it becomes $\tfrac{2}{9}$ or $\tfrac{3}{9}$. These answer different questions.

#### Step 7: Check the leaves

$$
\frac{6+21+21+42}{90}=\frac{90}{90}=1
$$

#### Step 8: Test it by simulation

`["D"] * 3` makes a list of three D's. `random.sample(batch, 2)` picks two different items from the list, in order.

```python
import random

random.seed(1)
batch = ["D"] * 3 + ["G"] * 7
trials = 100_000
tally = {"DD": 0, "DG": 0, "GD": 0, "GG": 0}

for _ in range(trials):
    first, second = random.sample(batch, 2)
    tally[first + second] += 1

for path, count in tally.items():
    print(path, count / trials)
```

Expect values close to 0.067, 0.233, 0.233 and 0.467, typically within about 0.005. A simulation supports your tree; the counting argument is what justifies it.

---

### Faded Example

A crate holds 8 batteries: **2 dead** (X) and **6 working** (W). You test two without replacement. Find $P(\text{exactly one dead})$.

> [!question] Fill every blank (__)
>
| Path | First branch | Left after first draw | Second branch | Path probability |
| --- | --- | --- | --- | --- |
| XX | $\tfrac{2}{8}$ | 1 X, 6 W | $\tfrac{1}{7}$ | $\tfrac{2}{56}$ |
| XW | $\tfrac{2}{8}$ | 1 X, 6 W | __ | __ |
| WX | __ | __ | __ | __ |
| WW | __ | __ | __ | __ |
>
> Then: which paths give "exactly one dead"? What is its probability? Do the leaves total 1?

> [!check]- Answer & Why
>
| Path | First | Left | Second | Path probability |
| --- | --- | --- | --- | --- |
| XX | $\tfrac{2}{8}$ | 1 X, 6 W | $\tfrac{1}{7}$ | $\tfrac{2}{56}$ |
| XW | $\tfrac{2}{8}$ | 1 X, 6 W | $\tfrac{6}{7}$ | $\tfrac{12}{56}$ |
| WX | $\tfrac{6}{8}$ | 2 X, 5 W | $\tfrac{2}{7}$ | $\tfrac{12}{56}$ |
| WW | $\tfrac{6}{8}$ | 2 X, 5 W | $\tfrac{5}{7}$ | $\tfrac{30}{56}$ |
>
> Exactly one dead = XW or WX: $\tfrac{24}{56}=\tfrac{3}{7}\approx 0.429$.
>
> Leaves: $\tfrac{2+12+12+30}{56}=1$.
>
> **Why:** the second fork has 7 in the denominator because one battery has left the crate. Which count in the numerator drops depends on which kind left.

---

### Boundary Conditions & Failure Modes

#### Trap 1: Copying the first-stage labels

If you write $\tfrac{3}{10}$ and $\tfrac{7}{10}$ on every second fork of the anchor tree, the leaves are:

$$
\frac{9+21+21+49}{100}=1
$$

**The wrong tree still totals 1.** The leaf check catches missing branches, many arithmetic slips and forks that do not add to 1. It does **not** prove that the labels describe the experiment. Check the "left in batch" count at every fork.

The first-stage labels **do** repeat if you return the item and remix before the second draw. The batch is restored, so then $P(\text{DD})=\tfrac{9}{100}$. The labels follow the contents.

#### Trap 2: Adding along a path

For GG, adding gives $\tfrac{7}{10}+\tfrac{6}{9}\approx 1.37$. A probability cannot exceed 1. "And then" keeps a part of a part, so **multiply along**. Separate leaves are separate ways to succeed, so **add across**.

#### Trap 3: Treating a branch label as the whole path

$\tfrac{2}{9}$ is **not** $P(\text{DD})$. It skips the fact that you first had to draw a D. This is the same kind of slip as ignoring a base rate: the first share has been dropped.

#### Trap 4: Reading a label backwards

A second-stage label gives $P(\text{second}\mid\text{first})$. It does not automatically give $P(\text{first}\mid\text{second})$.

- Forward, from the branch: $P(\text{2nd G}\mid\text{1st D})=\tfrac{7}{9}$
- Backward, filtering leaves: $P(\text{1st D}\mid\text{2nd G})=\dfrac{P(\text{DG})}{P(\text{DG})+P(\text{GG})}=\dfrac{21}{63}=\dfrac{3}{9}$

Same two results, different reference group, different answer.

#### When the model breaks

| Situation | What to do |
| --- | --- |
| Items are not equally likely to be picked (defects sit on top and you grab from the top) | Contents alone no longer give the labels. You need information about how items are picked. |
| A branch becomes impossible (only 1 D, already drawn) | Label it 0 or remove it. The fork must still total 1. |
| You do not know how the first result affects the second stage | Do not guess the second labels. State what is missing. |

---

### Exit Check (Unassisted Problem & Transfer)

Close the worked example before you start.

> [!question] Problem 1: Unassisted  
> A box holds 12 light bulbs: 4 faulty (F) and 8 sound (S). Two are drawn without replacement, each remaining bulb equally likely.
>
> 1. Draw the tree. Label all six branches.
> 2. Find all four path probabilities and check their total.
> 3. Find $P(\text{exactly one faulty})$.
> 4. Find $P(\text{2nd faulty}\mid\text{1st sound})$ and $P(\text{1st sound}\mid\text{2nd faulty})$. Explain why they differ.

> [!check]- Answer & Why  
> **Branches.** First: F $\tfrac{4}{12}$, S $\tfrac{8}{12}$. After F: F $\tfrac{3}{11}$, S $\tfrac{8}{11}$. After S: F $\tfrac{4}{11}$, S $\tfrac{7}{11}$.
>
> **Paths.** FF $\tfrac{12}{132}$, FS $\tfrac{32}{132}$, SF $\tfrac{32}{132}$, SS $\tfrac{56}{132}$. Total $\tfrac{132}{132}=1$.
>
> **Exactly one faulty.** $\tfrac{64}{132}=\tfrac{16}{33}\approx 0.485$. Two different paths qualify, so add them.
>
> **Forward.** $P(\text{2nd F}\mid\text{1st S})=\tfrac{4}{11}$, read from the branch: 11 bulbs remain and 4 are faulty.
>
> **Backward.** Keep only the leaves with 2nd F (FF and SF, total $\tfrac{44}{132}$), then take the SF share: $\tfrac{32}{44}=\tfrac{8}{11}$.
>
> **Why they differ.** The first restricts to "1st was sound" and asks about the second. The other restricts to "2nd was faulty" and asks about the first.

> [!question] Problem 2: Transfer  
> You have 4 keys and exactly 1 opens a door. You try them one at a time in random order, setting each failed key aside. You **stop as soon as the door opens**.
>
> 1. Draw the tree. Notice where paths end.
> 2. Find the probability that the door first opens on the 3rd try.
> 3. Find every leaf probability and check the total.
> 4. A forgetful person puts each failed key back and remixes. Now find the probability of first success on the 3rd try.

> [!check]- Answer & Why  
> **Tree.** Each fork has "opens" and "fails". An "opens" branch ends at once, so paths have different lengths.
>
> **3rd try.** Fail, fail, open: $\tfrac{3}{4}\times\tfrac{2}{3}\times\tfrac{1}{2}=\tfrac14$. One key leaves the unknown group after each failure.
>
> **All leaves.**
>
| Opens on try | Calculation | Probability |
| --- | --- | --- |
| 1 | $\tfrac14$ | $\tfrac14$ |
| 2 | $\tfrac34\times\tfrac13$ | $\tfrac14$ |
| 3 | $\tfrac34\times\tfrac23\times\tfrac12$ | $\tfrac14$ |
| 4 | $\tfrac34\times\tfrac23\times\tfrac12\times 1$ | $\tfrac14$ |
>
> Total: 1.
>
> **Forgetful version.** $\tfrac34\times\tfrac34\times\tfrac14=\tfrac{9}{64}\approx 0.141$. All 4 keys are back before each try, so the labels repeat. (This tree can go on past 4 tries.)

---

### Retention Anchors

**Decision triggers**

- "Then", "followed by", "both", "all of them" → follow one path and **multiply**.
- "Exactly one", "either order", "in any of these ways" → find every matching leaf and **add**.
- "Without replacement" → update the contents before labelling the next fork.

**Invariants**

- The branches leaving any one fork total 1.
- All leaves total 1.
- A path probability is never larger than any branch probability on it.

**Error traps**

| Trap | Self-check question |
| --- | --- |
| Copied labels | "What is left **now**?" |
| Added along a path | "Is this one run passing through both stages?" |
| Quoted a branch as a joint probability | "Did I include how I reached this fork?" |
| Reversed the condition | "Which group am I restricted to?" |

**One line to keep:** update the batch, multiply along, add across, check the total.

## Total Probability: A Weighted Average Across Groups

## Total Probability: A Weighted Average Across Groups

### Advance Organizer

**Goal.** Find the overall rate of an event when the cases split into groups with different rates, and predict how that rate moves when the group sizes change.

**Words used here**

- **Request:** one job sent to a server, such as loading a page.
- **Error rate:** failed requests divided by all requests *in the group being discussed*.
- **Share:** the fraction of all requests that belongs to one group.
- **Weight:** how much one group's rate counts in the total. Here the weight is the group's share.

**Refreshers**

- **The three axioms:** probabilities are never negative, the whole sample space has probability 1, and probabilities of non-overlapping events add.
- **Multiply along the branches:** $P(A \text{ and } E) = P(A)\times P(E \mid A)$.

**Links back.** Keep asking **"Out of what?"** of every rate. $P(E \mid A)$ means: filter to group $A$, then recount.

**When this procedure applies.** You know how cases split into groups, you know the event's rate inside each group, and you want the rate across everyone.

> [!question] Entry Prediction  
> A fleet handles 1,000 requests. Type A servers take 900 of them and fail on 2%. Type B servers take 100 and fail on 12%.
>
> 1. Is the overall error rate 3%, 7% or 14%?
> 2. Next week both error rates stay the same. Can the overall rate still change?

> [!check]- Answer & Why
>
> 1. **3%.** A produces $900 \times 0.02 = 18$ errors and B produces $100 \times 0.12 = 12$. That is 30 errors out of 1,000 requests. The answer 7% is the plain average $(2+12)/2$, which treats 100 requests as if they counted as much as 900. The answer 14% adds two rates that are measured out of different wholes.
> 2. **Yes.** If more requests go to B, a larger share of them faces the 12% rate. The worked example shows the overall rate doubling.

### Conceptual Why + Worked Example

#### Count first

| Server type | Requests | Errors | Successes | Error rate (out of what?) |
| --- | --- | --- | --- | --- |
| A | 900 | 18 | 882 | 18 out of 900 A requests = 0.02 |
| B | 100 | 12 | 88 | 12 out of 100 B requests = 0.12 |
| **All** | **1,000** | **30** | **970** | 30 out of 1,000 requests = **0.03** |

Errors can be added because they are counts of separate requests. The two rates cannot simply be added or averaged, because one is "out of 900" and the other is "out of 100".

#### Picture it

In the square below, each column's **width** is a group's share and each dark strip's **height** is its error rate. So each dark area is share × rate.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 395" role="img" style="max-width:100%;height:auto">  
<title>Fleet as a unit square (svg_diagram)</title>  
<rect x="0" y="0" width="600" height="395" fill="`#ffffff`" />  
<text x="60" y="28" font-family="sans-serif" font-size="15" fill="`#111111`">Total dark area = overall error rate (svg_diagram)</text>  
<rect x="60" y="50" width="360" height="300" fill="`#dbeafe`" stroke="`#1e3a8a`" />  
<rect x="420" y="50" width="40" height="300" fill="`#fef3c7`" stroke="`#92400e`" />  
<rect x="60" y="344" width="360" height="6" fill="`#1e3a8a`" />  
<rect x="420" y="314" width="40" height="36" fill="`#92400e`" />  
<text x="240" y="180" text-anchor="middle" font-family="sans-serif" font-size="15" fill="`#111111`">Type A: width 0.9</text>  
<text x="240" y="330" text-anchor="middle" font-family="sans-serif" font-size="13" fill="`#111111`">height 0.02, dark area 0.018</text>  
<text x="470" y="280" font-family="sans-serif" font-size="14" fill="`#111111`">Type B: width 0.1</text>  
<text x="470" y="325" font-family="sans-serif" font-size="13" fill="`#111111`">height 0.12</text>  
<text x="470" y="343" font-family="sans-serif" font-size="13" fill="`#111111`">dark area 0.012</text>  
<text x="260" y="375" text-anchor="middle" font-family="sans-serif" font-size="13" fill="`#111111`">width = share of requests (total 1)</text>  
<text x="35" y="200" text-anchor="middle" transform="rotate(-90 35 200)" font-family="sans-serif" font-size="13" fill="`#111111`">height = error rate (0 to 1)</text>  
</svg>

The whole square has area 1. The dark area is $0.018 + 0.012 = 0.030$. A wide column has a strong say in the total, and a thin column has a weak one.

#### Now name the pattern

A **partition** of the sample space is a set of groups that satisfies both rules:

1. **No overlap:** no case is in two groups.
2. **No gaps:** every case is in some group.

So each case lands in **exactly one** group. Here the experiment is "pick one of the 1,000 requests, each equally likely". Types A and B partition those requests.

```mermaid
flowchart LR
  S["One request picked at random"] -->|"P(A) = 0.9"| A["Type A"]
  S -->|"P(B) = 0.1"| B["Type B"]
  A -->|"P(E given A) = 0.02"| AE["A and E: 0.018"]
  B -->|"P(E given B) = 0.12"| BE["B and E: 0.012"]
  AE --> T["E: 0.018 + 0.012 = 0.030"]
  BE --> T
```

Let $E$ be the event "the request fails". For groups $G_1, G_2, \dots, G_k$ that form a partition (each with at least some cases), the **law of total probability** says:

$$
P(E) = \sum_{i=1}^{k} P(G_i)\times P(E \mid G_i)
$$

In words: for each group, multiply its share by its rate, then add.

**Why it works**

| Step | Reason |
| --- | --- |
| Cut $E$ into the pieces "$G_i$ and $E$" | No gaps, so every failure lands in some piece |
| Add the pieces' probabilities | No overlap, so no failure is counted twice |
| Write each piece as $P(G_i)\,P(E \mid G_i)$ | Multiply along that branch |

#### The five-step procedure, fully worked

**Problem.** Traffic is moved so that A takes 600 of every 1,000 requests and B takes 400. Both error rates stay the same. Find the overall rate.

| Step | Work | Why |
| --- | --- | --- |
| 1. Name the event | $E$ = request fails | Fixes what is being counted |
| 2. Check the partition | Each request goes to A or B, never both, and there is no third option | The adding step depends on this |
| 3. List shares and rates | Shares 0.6 and 0.4; rates 0.02 and 0.12 | Shares are out of all requests; rates are out of one group |
| 4. Multiply in each group | $0.6 \times 0.02 = 0.012$ and $0.4 \times 0.12 = 0.048$ | Gives each group's part of all requests |
| 5. Add and check | $0.012 + 0.048 = \mathbf{0.060}$ | It must lie between 0.02 and 0.12, and it does |

The overall rate **doubled**, although neither group got any worse.

**Why the check in step 5 always holds:** the shares are non-negative and add to 1. If every group had the highest rate, the total would equal that highest rate, so real rates cannot push it higher. The same argument works for the lowest rate.

#### How the mix moves the answer

Let $s$ be B's share, so A's share is $1-s$:

$$
P(E) = (1-s)(0.02) + s(0.12) = 0.02 + 0.10\,s
$$

| B's share $s$ | 0 | 0.1 | 0.4 | 0.5 | 1 |
| --- | --- | --- | --- | --- | --- |
| Overall rate | 0.02 | 0.03 | 0.06 | 0.07 | 0.12 |

With two groups and fixed rates:

$$
\text{change in overall rate} = \text{change in B's share} \times (\text{B's rate} - \text{A's rate})
$$

Moving from $s=0.1$ to $s=0.4$ gives $0.3 \times 0.10 = 0.03$.

The plain average, 0.07, appears only at $s=0.5$. With two groups, the plain average is right only if the shares are equal or the two rates are equal.

#### Check it by simulation

```python
import random

random.seed(42)          # same seed, same run
share_b = 0.1

def request_fails():
    # random.random() gives a number from 0 up to, not including, 1
    if random.random() < share_b:          # request goes to B
        return random.random() < 0.12
    return random.random() < 0.02          # request goes to A

trials = 200_000
errors = 0
for _ in range(trials):
    if request_fails():
        errors += 1

print(errors / trials)
```

The printed value should be close to 0.030, typically within 0.001. Change `share_b` to 0.4 and it should be close to 0.060. The simulation never uses the formula, so it is a separate check on it.

### Faded Example

A fleet now has three server types. Every request goes to exactly one.

| Type | Share of requests | Error rate | Share × rate |
| --- | --- | --- | --- |
| A | 0.5 | 0.01 | 0.005 |
| B | 0.3 | 0.04 | ____ |
| C | 0.2 | 0.10 | ____ |

> [!question] Fill the gaps
>
> 1. Why do A, B and C form a partition?
> 2. Fill the two blanks and find $P(E)$.
> 3. Between which two values must $P(E)$ lie?
> 4. A share of 0.1 moves from C to A, with all rates unchanged. Find the new $P(E)$.

> [!check]- Answer & Why
>
> 1. Every request goes to exactly one type, so there is no overlap and no gap. The shares also total $0.5+0.3+0.2=1$. A total of 1 is a useful check, but by itself it does not prove there is no overlap.
> 2. The blanks are $0.012$ and $0.020$, so $P(E) = 0.005+0.012+0.020 = 0.037$. In counts, that is $5+12+20=37$ errors per 1,000.
> 3. Between 0.01 and 0.10. The plain average of the rates is 0.05, which overstates the result because the worst type handles the fewest requests.
> 4. $0.6(0.01)+0.3(0.04)+0.1(0.10) = 0.006+0.012+0.010 = 0.028$. It fell by $0.009 = 0.1 \times (0.10-0.01)$, because that share now faces A's rate instead of C's.

### Boundary Conditions & Failure Modes

#### 1. Groups overlap

Out of 1,000 requests, 700 are reads and 500 are uploads. That totals 1,200, so 200 requests are **both** (think of a request that reads a file and uploads a copy).

| Non-overlapping piece | Requests | Errors |
| --- | --- | --- |
| Read only | 500 | 4 |
| Upload only | 300 | 15 |
| Both | 200 | 10 |
| **All** | **1,000** | **29** |

Reads have 14 errors out of 700 (0.02). Uploads have 25 out of 500 (0.05). Using these as two groups gives $0.7(0.02)+0.5(0.05)=0.039$, which is wrong. The 10 errors in "both" were counted twice. The true rate is 0.029.

**Fix:** use the three non-overlapping pieces as your groups.

#### 2. Some cases belong to no group

Out of 1,000 requests, 900 go to A (rate 0.02), 75 go to B (rate 0.12) and 25 go to an untracked server.

- A and B give $18 + 9 = 27$ errors.
- The untracked 25 could contain anywhere from 0 to 25 errors.
- So the overall rate is only known to lie between 0.027 and 0.052.

The value $27/975 \approx 0.028$ is the rate among **tracked** requests. It answers a different question.

#### 3. The wrong "whole" is used for the weights

Suppose there are 5 machines of type A and 5 of type B, but A receives 90% of requests. For a randomly picked **request**, the weights are 0.9 and 0.1, not 0.5 and 0.5.

#### 4. The rates change along with the mix

"Move traffic to B and the rate becomes 0.06" assumes B still fails 12% of the time under four times the load. That is an **explicit assumption** about the system. If B's rate rises under load, use the new rate.

#### 5. The condition gets reversed

In the first fleet, $P(E \mid B) = 12/100 = 0.12$: failures among B requests. But $P(B \mid E) = 12/30 = 0.40$: B requests among failures. Filter first, then recount.

### Exit Check (Unassisted Problem & Transfer)

Work these without looking back.

> [!question] 1. Unassisted problem  
> Old servers fail 5% of requests and take 30% of traffic. New servers fail 1% and take the rest. Every request goes to exactly one kind.
>
> (a) Find the overall error rate.  
> (b) Old servers' share drops to 10%, with rates unchanged. Predict the direction and size of the change, then verify it.

> [!check]- Answer & Why  
> (a) $0.3(0.05)+0.7(0.01)=0.015+0.007=0.022$.
>
> (b) The rate falls, because traffic leaves the worse group. The change is $0.2 \times (0.05-0.01)=0.008$, giving 0.014. Verify: $0.1(0.05)+0.9(0.01)=0.005+0.009=0.014$.

> [!question] 2. Transfer: parcel delivery  
> Last week there were 800 city parcels (5% late) and 200 rural parcels (25% late). This week there were 400 city parcels (4% late) and 600 rural parcels (20% late). A manager says, "Both areas improved, so the overall late rate must have fallen." Test the claim.

> [!check]- Answer & Why  
> Last week: $40 + 50 = 90$ late out of 1,000, or 9%. This week: $16 + 120 = 136$ late out of 1,000, or 13.6%. The claim is false. Each group improved, but many more parcels moved into the group with the higher late rate. This counterexample defeats the "must have fallen" claim.

> [!question] 3. Work backwards  
> Group A fails at 2% and group B at 12%, and together they form a partition. The overall rate is 4%.
>
> (a) What is B's share?  
> (b) What would you conclude if the reported overall rate were 15%?

> [!check]- Answer & Why  
> (a) $0.04 = 0.02 + 0.10s$, so $s = 0.2$.
>
> (b) It is impossible under this setup, since a weighted average of 2% and 12% cannot exceed 12%. A number is wrong, the rates belong to a different period, or some cases are outside both groups.

> [!question] 4. Is this a partition?  
> Requests are grouped as "took less than 100 ms" and "took more than 100 ms".

> [!check]- Answer & Why  
> Not necessarily. A request taking exactly 100 ms belongs to neither group, which leaves a gap. Use "less than 100 ms" and "at least 100 ms".

### Retention Anchors

**Decision triggers**

- "I know the rate in each group and want the rate for everyone."
- "The mix changed. What happens to the total?"

**Invariants**

- Each case is in exactly one group.
- Group shares add to 1.
- The overall rate lies between the lowest and highest group rates.
- Overall rate = sum of (share × rate).

**Error traps**

| Trap | Correction |
| --- | --- |
| "Average the rates." | Weight each rate by its group's share |
| "Rates did not change, so the total did not." | The shares can change the total |
| "The shares add to 1, so it is a partition." | Also check for overlap and gaps directly |
| "$P(E \mid B)$ and $P(B \mid E)$ are the same." | They are out of different wholes |

**Next Steps:** In "The Rare-Condition Test in 10,000 People", you will split a population into two groups, total one result across both, and then ask which group the people with that result came from.

## Chapter 3 Synthesis: Conditional Probability: Shrinking the World

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["News arrives: B is true"] --> B["Shrink the world: keep only cases in B"]
    B --> C["Recount: P(A given B) = P(A and B) / P(B)"]
    C --> D["Rearrange: P(A and B) = P(B) x P(A given B)"]
    D --> E["Tree: multiply along one path"]
    E --> F["Add the paths that end in A, one from each group"]
    F --> G["Total probability: P(A) = sum of share x rate"]
    G --> H["Reverse question: P(B given A)"]
    E --> H
    H --> I["New world is A: one path on top, total of A paths on the bottom"]
    I --> B
```

The whole chapter is one move and its consequences. You **choose a reference group**, then count inside it. Trees build the overlaps, total probability adds them up, and a reverse question uses that total as its new denominator.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode |
| --- | --- | --- | --- |
| $P(A \mid B)$ vs $P(A \text{ and } B)$ | You already know the case is in $B$ | You are picking from everyone and want both | Using the wrong denominator |
| $P(A \mid B)$ vs $P(B \mid A)$ | You are inside group $B$ | You are inside group $A$ | Swapping them when group sizes differ |
| Multiply vs add | Stages happen together along one path | Different paths each satisfy the event | Adding along a path, or multiplying separate leaves |
| Weighted vs simple average of rates | Group shares are known and may differ | The groups have equal shares (both methods then agree) | Letting a tiny group count as much as a huge one |
| With vs without replacement | The item goes back, so the next fork keeps the same labels | The item stays out, so the labels update | Copying first-draw probabilities onto the second draw |

### Interleaved Practice Set

Before each calculation, ask: **"Out of what?"**

> [!question] Problem 1: The sock drawer  
> A drawer has 6 black socks and 4 white socks. You pull out two at random, without putting the first one back.
>
> 1. What is the probability that the **second** sock is white?
> 2. What is the probability that the two socks match?
> 3. You are told they match. What is the probability that both are white?

> [!check]- Answer & Why  
> The four leaves are:
>
> - Black, black: $\frac{6}{10} \times \frac{5}{9} = \frac{30}{90}$
> - Black, white: $\frac{6}{10} \times \frac{4}{9} = \frac{24}{90}$
> - White, black: $\frac{4}{10} \times \frac{6}{9} = \frac{24}{90}$
> - White, white: $\frac{4}{10} \times \frac{3}{9} = \frac{12}{90}$
>
> They total $\frac{90}{90}$.
>
> 1. Add the leaves ending in white: $\frac{24 + 12}{90} = 0.4$.
> 2. Add the matching leaves: $\frac{30 + 12}{90} = \frac{42}{90} = \frac{7}{15}$.
> 3. The world is now the matching leaves only: $\frac{12}{42} = \frac{2}{7}$.
>
> **Why:** you multiply along each path, add across paths, then filter and recount.

> [!question] Problem 2: The help desk
>
| Channel | Last month: share of tickets | Last month: solved same day | This month: share of tickets | This month: solved same day |
| --- | --- | --- | --- | --- |
| Chat | 80% | 70% | 40% | 75% |
| Email | 20% | 40% | 60% | 45% |
>
> A manager sees that the overall same-day rate fell and says, "The team got worse." Is that right?

> [!check]- Answer & Why
>
> - Last month: $0.8 \times 0.70 + 0.2 \times 0.40 = 0.64$
> - This month: $0.4 \times 0.75 + 0.6 \times 0.45 = 0.57$
>
> The overall rate did fall, but **both channels improved**. Many more tickets now arrive by email, which is the slower channel.
>
> **Why:** the overall rate depends on the shares as well as the group rates.

> [!question] Problem 3: The study group  
> Out of 200 students, 50 joined a study group and 40 of them passed. The other 150 did not join, and 90 of them passed.
>
> Someone argues: "Most students who passed never joined, so joining is not linked to passing."
>
> Find $P(\text{pass} \mid \text{joined})$, $P(\text{joined} \mid \text{pass})$ and $P(\text{pass and joined})$. Then judge the argument.

> [!check]- Answer & Why
>
> - $P(\text{pass} \mid \text{joined}) = 40/50 = 0.80$
> - $P(\text{joined} \mid \text{pass}) = 40/130 = 4/13 \approx 0.31$
> - $P(\text{pass and joined}) = 40/200 = 0.20$
>
> The argument uses the wrong comparison. Most passers did not join largely because most **students** did not join. To see whether joining is linked to passing, compare $P(\text{pass} \mid \text{joined}) = 0.80$ with $P(\text{pass} \mid \text{did not join}) = 90/150 = 0.60$.
>
> They are linked in this data. That still does not show the group **caused** the difference, since students who joined may already have studied more.

> [!question] Problem 4: Two pieces of news about two dice  
> You roll two fair dice. Compare the probability of double sixes after each message:
>
> - Message X: "The **first** die is a 6."
> - Message Y: "**At least one** die is a 6."
>
> Then suppose you simulate 100 rolls to estimate the answer for Message Y. About how many rolls would you expect to keep?

> [!check]- Answer & Why
>
> - **Message X** leaves 6 outcomes, and 1 is double sixes: $1/6$.
> - **Message Y** leaves 11 outcomes (6 with the first die a 6, plus 6 with the second, minus the 1 counted twice): $1/11$.
>
> Message Y keeps a larger world with the same single success, so the probability is smaller.
>
> In a simulation, you would expect to keep about $100 \times 11/36 \approx 31$ rolls. The estimate rests on those 31 or so, not on all 100, so it can be quite unsteady. With about 31 kept and a true chance of $1/11$, seeing only 1 or as many as 5 double sixes would not be strange.

### Novel Transfer Challenge

> [!question] The private coin survey  
> A class wants to know how many students have skipped an assigned reading, without making anyone confess. Each student secretly flips a fair coin:
>
> - **Heads:** answer the question truthfully.
> - **Tails:** flip a second coin. Say "yes" if it lands heads and "no" if it lands tails, whatever the truth is.
>
> Assume everyone follows the rules, and that exactly 40% of students say "yes."
>
> 1. What share of students have really skipped a reading?
> 2. A randomly chosen student, Sam, said "yes." What is the probability that Sam really has skipped?
> 3. A friend says, "Someone who has skipped says yes 75% of the time, so Sam has a 75% chance of having skipped." What is wrong?
>
> *Hint: call the unknown share $p$ and draw the tree.*

> [!check]- Answer & Why  
> **Find the rate inside each group first.**
>
> - Has skipped: $P(\text{yes}) = 0.5 \times 1 + 0.5 \times 0.5 = 0.75$
> - Has not skipped: $P(\text{yes}) = 0.5 \times 0 + 0.5 \times 0.5 = 0.25$
>
> **1. Use total probability, solving for the share.**
>
> $$
> 0.40 = p(0.75) + (1-p)(0.25) = 0.25 + 0.50p
> $$
>
> So $p = 0.30$.
>
> **2. Filter to the "yes" answers, then recount.** Picture 1,000 students:
>
|  | Says yes | Says no | Total |
| --- | --- | --- | --- |
| Has skipped | 225 | 75 | 300 |
| Has not skipped | 175 | 525 | 700 |
| Total | 400 | 600 | 1,000 |
>
> $$
> P(\text{skipped} \mid \text{yes}) = \frac{225}{400} = 0.5625
> $$
>
> **3. The friend swapped the condition.** 75% is $P(\text{yes} \mid \text{skipped})$, which is out of the 300 who skipped. The question asks about the 400 who said yes, and 175 of them never skipped.
>
> **The big idea:** the coin hides what any one person did, but the group rate can still be recovered because you know how the noise behaves. A "yes" raises the chance that Sam skipped from 30% to about 56%, without proving it.


# Bayes' Rule: Updating With Evidence

## The Rare-Condition Test in 10,000 People

## The Rare-Condition Test in 10,000 People

All conditions, tests and numbers in this unit are invented for practice.

### Advance Organizer

**Where you are.** You can already restrict a sample space to compute $P(A \mid B)$, and you know that $P(A \mid B)$ and $P(B \mid A)$ can differ. This unit uses both to answer one practical question: **a test came back positive, so what is the chance the condition is really there?**

**The problem it solves.** A test maker can tell you how often the test says "positive" for people who have a condition. A person holding a positive result wants the reverse: how often people with a positive result have the condition.

**Three refreshers, one sentence each:**

- A fraction of a fraction is a multiplication: 99% of 1% of a group is $0.99 \times 0.01$ of the group.
- $P(A \mid B)$ and $P(B \mid A)$ have the same overlap on top but divide by different reference wholes.
- A total rate across groups is each group's rate weighted by that group's share.

**Words for this unit.** A test is **positive** when it says "the condition is here" and **negative** when it says it is not.

| Term | Plain meaning | Reference whole (what you divide by) | Symbol |
| --- | --- | --- | --- |
| **Prior** (base rate) | Share who have the condition *before* seeing any test result | Everyone in the population | $P(C)$ |
| **Sensitivity** | Share who test positive, among those **with** the condition | People with the condition | $P(+ \mid C)$ |
| **False-positive rate** | Share who test positive, among those **without** it | People without the condition | $P(+ \mid \text{no } C)$ |
| **Posterior** | Share who have the condition, among those **who tested positive** | People with a positive result | $P(C \mid +)$ |

> [!question] Entry Prediction  
> In a population, 1 in 100 people has a condition. A leaflet calls its test "99% accurate", which here means two things:
>
> - It is positive for 99 of every 100 people who have the condition.
> - It is positive for 1 of every 100 people who do not.
>
> One person is picked at random from this population, tested, and gets a positive result. Write down your guess for the chance that they have the condition.

> [!check]- Answer & Why  
> **50%.** Many people answer 99%. But 99% describes people who *have* the condition. The people with a positive result also include healthy people flagged by mistake, and there are far more healthy people to begin with. Keep your guess and compare it with the count below.

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Worked example by counting

Imagine exactly 10,000 people who match the rates perfectly.

**Step 1. Split by the truth first.**  
1% of 10,000 = **100 have the condition**, so **9,900 do not**.  
*Why first:* the prior applies to everyone, while each test rate applies only inside one of these two groups.

**Step 2. Apply the test inside each group.**

- With the condition: 99% of 100 = **99 positive**, and 1 negative.
- Without it: 1% of 9,900 = **99 positive**, and 9,801 negative.

*Why:* each rate has its own reference whole. The 1% is 1% of 9,900, not of 10,000.

**Step 3. Keep only the positive results.**  
$99 + 99 = 198$ people.  
*Why:* you have learned that the result is positive, so the 9,802 negative people are no longer possible cases.

**Step 4. Ask what share of those left have the condition.**

$$
P(C \mid +) = \frac{99}{198} = 0.5
$$

*Why:* this is $P(A \mid B) = P(A \text{ and } B) / P(B)$, written in head counts.

#### Stage 2: See it three ways

**Count tree**

```mermaid
flowchart TD
  A["10,000 people"] -->|"1% have it"| B["100 with condition"]
  A -->|"99% do not"| C["9,900 without"]
  B -->|"99% positive"| D["99 positive and have it"]
  B -->|"1% negative"| E["1 negative, missed"]
  C -->|"1% positive"| F["99 positive by mistake"]
  C -->|"99% negative"| G["9,801 negative"]
  D --> H["198 positives"]
  F --> H
  H --> I["99 of 198 have it = 50%"]
```

**Icon grid**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 540" width="100%" style="max-width:480px" role="img" aria-label="Grid of 10,000 people where the positives with and without the condition form two strips of equal size">  
<title>Icon grid of 10,000 people (svg_diagram)</title>  
<text x="40" y="22" font-size="15" fill="`#888888`">10,000 people, one dot each (svg_diagram)</text>  
<text x="40" y="42" font-size="12" fill="`#888888`">Left column: 100 with condition. Other 99 columns: 9,900 without.</text>  
<rect x="40" y="50" width="400" height="400" fill="url(#people10k)" stroke="`#888888`" />  
<rect x="40" y="50" width="4" height="396" fill="`#e8710a`" />  
<rect x="40" y="446" width="4" height="4" fill="`#9334e6`" />  
<rect x="44" y="50" width="396" height="4" fill="`#1a73e8`" />  
<rect x="40" y="466" width="12" height="12" fill="`#e8710a`" />  
<text x="60" y="477" font-size="13" fill="`#888888`">99 positive, have the condition (vertical strip)</text>  
<rect x="40" y="488" width="12" height="12" fill="`#1a73e8`" />  
<text x="60" y="499" font-size="13" fill="`#888888`">99 positive, do not have it (horizontal strip)</text>  
<rect x="40" y="510" width="12" height="12" fill="`#9334e6`" />  
<text x="60" y="521" font-size="13" fill="`#888888`">1 negative, has the condition (bottom-left dot)</text>  
</svg>

The two coloured strips are the same size. A positive result puts you somewhere on those strips, and half of that area is orange.

**Two-way table**

|  | Positive | Negative | Row total |
| --- | --- | --- | --- |
| **Has condition** | **99** | 1 | 100 |
| **Does not** | 99 | 9,801 | 9,900 |
| **Column total** | 198 | 9,802 | 10,000 |

Look at the top-left cell, 99:

- As a **row share**, $99/100 = 99\%$. That is the sensitivity.
- As a **column share**, $99/198 = 50\%$. That is the posterior.

#### Stage 3: Run the experiment

The counts above assumed the rates come out exactly. Random draws will not be exact, so check what happens with them. This script creates one simulated person at a time.

```python
import random

random.seed(7)                      # same draws each time you run it

def one_person():
    has_condition = random.random() < 0.01
    if has_condition:
        positive = random.random() < 0.99
    else:
        positive = random.random() < 0.01
    return has_condition, positive  # returns two True/False values

positives = 0
positives_with_condition = 0

for trial in range(200_000):
    has_condition, positive = one_person()
    if positive:                    # ignore everyone who tested negative
        positives += 1
        if has_condition:
            positives_with_condition += 1

print(positives_with_condition, positives)
print(positives_with_condition / positives)
```

> [!question] Predict before running  
> Roughly how many positives will there be, and what will the last line be close to? Which line of code does the job of "restrict the sample space"?

> [!check]- Answer & Why  
> Expect roughly **4,000 positives** (198 per 10,000, times 20), about half of them with the condition. The last line should be close to **0.50**, typically within about 0.02. The line `if positive:` restricts the sample space, because only positive people reach either counter. If you change 200,000 to 500, the share can wander much further from 0.50, since only about 10 people would test positive.

#### Stage 4: The invariant rule

Whatever the numbers, the method is the same:

1. Split the population using the **prior**.
2. Apply **sensitivity** to the group with the condition and the **false-positive rate** to the group without.
3. Keep only the positives.
4. Divide:

$$
P(C \mid +) = \frac{\text{positives with the condition}}{\text{positives with the condition} + \text{positives without it}}
$$

#### Faded example: you finish it

> [!question] Fill the blanks  
> Prior 2%, sensitivity 95%, false-positive rate 10%, in 10,000 people.
>
> 1. With the condition: **200**. Without: **9,800**. *(done for you)*
> 2. Positive with the condition: ____
> 3. Positive without it: ____
> 4. All positives: ____
> 5. Posterior: ____

> [!check]- Answer & Why  
> 2. $0.95 \times 200 = 190$, because sensitivity applies only to the 200.  
> 3. $0.10 \times 9{,}800 = 980$, because the false-positive rate applies only to the 9,800.  
> 4. $190 + 980 = 1{,}170$, which is every route to a positive result.  
> 5. $190 / 1{,}170 \approx 16.2\%$. Most positives are mistakes here, although the test catches 95% of real cases.

### First-Principles Mechanism & Misconceptions

#### Why the prior matters so much

The test does not create the two groups. It only takes a slice out of each one. The prior decides how big each group is **before** the slicing.

In the worked example, each set of positives is a fraction of a fraction:

- With condition: 99% of 1% = 0.99% of everyone.
- Without condition: 1% of 99% = 0.99% of everyone.

A large slice of a small group equals a small slice of a large group. That is why the answer is exactly half.

#### Predicting the direction

| Change (others held fixed) | Effect on the counts | Posterior |
| --- | --- | --- |
| Prior goes up | More real positives, fewer false ones | Goes **up** |
| False-positive rate goes up | More false positives, real ones unchanged | Goes **down** |
| Sensitivity goes up | More real positives, false ones unchanged | Goes **up** |

These directions assume the prior is strictly between 0% and 100% and both test rates are above 0%.

Two edge cases help check your intuition:

- If the false-positive rate is **0%**, every positive is real, so the posterior is 100% (as long as some real positives exist).
- If the false-positive rate **equals** the sensitivity, the test flags both groups at the same rate. The posterior then equals the prior, so the result told you nothing.

#### Misconception 1: "99% accurate, so a positive is 99% likely to be right"

> [!question] Predict  
> Keep sensitivity at 99% and the false-positive rate at 1%, but make the prior **0.1%**. Use 100,000 people. Is a positive result still right about half the time, more often, or less often? Compute it.

> [!check]- Answer & Why  
> **Much less often: about 9%.**
>
> - **Refute:** 100 people have the condition, giving 99 positives. The other 99,900 give 999 positives. So the share is $99/1{,}098 \approx 9.0\%$. The test did not change at all, yet the answer moved from 50% to 9%. No single "accuracy" number can be the posterior.
> - **Repair:** always ask "how common was the condition in the first place?" Ignoring that question is called **base-rate neglect**.

#### Misconception 2: "Sensitivity is the chance I have it, given a positive result"

> [!question] Predict  
> A useless "test" says positive for **everyone**. The prior is 1%. What is its sensitivity, and what is $P(C \mid +)$?

> [!check]- Answer & Why  
> Sensitivity is **100%**, and the posterior is **1%**.
>
> - **Refute:** all 100 people with the condition test positive, so none are missed. But all 9,900 others test positive too, so the posterior is $100/10{,}000 = 1\%$. This counterexample breaks the claim that the two are always equal.
> - **Repair:** sensitivity reads **along the row** of people who have the condition. The posterior reads **down the column** of people who tested positive.

#### Boundary: when the model breaks

The method needs a prior that describes **the group this person was actually drawn from**. It also assumes that the two test rates hold for that group.

A person who already shows symptoms is not a random member of the general population.

> [!question] Different starting group  
> Suppose that among people **with symptoms**, 20% have the condition. Assume the test rates stay at 99% and 1%. What is the posterior after a positive result?

> [!check]- Answer & Why  
> In 10,000 symptomatic people, 2,000 have it, giving 1,980 positives. The other 8,000 give 80 positives. So the posterior is $1{,}980/2{,}060 \approx 96.1\%$. Using the general 1% prior would have given 50% and badly understated the case. In real testing, the test rates can also differ between groups, so "rates stay the same" is an assumption to check.

This unit also covers **one test result per person**. Do not reuse these numbers for a repeat test, which needs an extra assumption you have not met yet.

### Contrasting Cases

Cases A to C use a randomly picked person. Case D does not.

| Case | Situation | Prior used | Sensitivity | False-positive rate |
| --- | --- | --- | --- | --- |
| A | Original | 1% | 99% | 1% |
| B | More common condition | **10%** | 99% | 1% |
| C | Noisier test | 1% | 99% | **5%** |
| D (non-example) | Person has symptoms, but someone applies A's prior | 1% (wrong group) | 99% | 1% |

> [!question] Direction first, then numbers  
> Without calculating, is the posterior in B higher or lower than in A? What about C? Then compute both. Finally, say what is wrong with D.

> [!check]- Answer & Why
>
| Case | Real positives | False positives | Posterior | Why |
| --- | --- | --- | --- | --- |
| A | 99 | 99 | 50% | Equal-sized strips |
| B | 990 | 90 | $990/1{,}080 \approx 91.7\%$ | Higher prior: more real, fewer false |
| C | 99 | 495 | $99/594 \approx 16.7\%$ | Five times as many false positives |
| D | Not valid | Not valid | Not valid | The arithmetic is fine, but 1% does not describe this person's group |
>
> All counts are out of 10,000.

### Exit Check (Unassisted Production)

Close the notes above and write each answer before opening it.

> [!question] 1. Mechanism recall  
> A test is right for 99% of people with a condition and for 99% of people without it. Explain in your own words how a positive result can still be right only half the time.

> [!check]- Answer & Why  
> The positives come from two groups of very different sizes. When only 1% have the condition, 99% of that small group equals 1% of the large group without it. Among positives, real and false results are then equal in number. A full answer mentions **group sizes (the prior)** and that the **reference whole** changes to "people who tested positive".

> [!question] 2. Discrimination  
> Name each quantity for an email spam filter, where "flagged" plays the role of "positive".
>
> - (i) Of 10,000 emails, 800 are spam.
> - (ii) Of the 800 spam emails, 720 are flagged.
> - (iii) Of the 9,200 non-spam emails, 276 are flagged.
> - (iv) Of the 996 flagged emails, 720 are spam.

> [!check]- Answer & Why
>
> - (i) **Prior**, 8%: the reference whole is all emails.
> - (ii) **Sensitivity**, 90%: the reference whole is spam emails.
> - (iii) **False-positive rate**, 3%: the reference whole is non-spam emails.
> - (iv) **Posterior**, about 72.3%: the reference whole is flagged emails.
>
> Items (ii) and (iv) share the count 720 but divide by different totals.

> [!question] 3. Novel transfer  
> A factory sensor checks parts. 3% of parts are cracked. The alarm sounds for 90% of cracked parts and for 5% of sound parts.
>
> - (a) What share of alarms are cracked parts?
> - (b) A better supplier lowers the crack rate to 1%. Predict the direction of the change, then compute.
> - (c) Back at 3% cracked, the false-alarm rate drops to 2%. Predict the direction, then compute.

> [!check]- Answer & Why  
> Use 10,000 parts.
>
> - (a) Cracked: 300, giving 270 alarms. Sound: 9,700, giving 485 alarms. Share: $270/755 \approx 35.8\%$.
> - (b) **Down.** Cracked: 100, giving 90 alarms. Sound: 9,900, giving 495. Share: $90/585 \approx 15.4\%$. The sensor is the same, but there are fewer real cracks to find.
> - (c) **Up.** Real alarms stay at 270, while false alarms fall to 194. Share: $270/464 \approx 58.2\%$.

> [!question] 4. Spiral link: fraction of a fraction, inversion, total probability  
> Prior 4%, sensitivity 75%, false-positive rate 2%. **Without head counts**, find $P(C \text{ and } +)$, then $P(+)$, then $P(C \mid +)$. Why does $P(C \mid +)$ differ from $P(+ \mid C)$?

> [!check]- Answer & Why
>
> - $P(C \text{ and } +) = 0.04 \times 0.75 = 0.03$, a fraction of a fraction.
> - $P(+) = 0.03 + (0.96 \times 0.02) = 0.03 + 0.0192 = 0.0492$, the total across both groups.
> - $P(C \mid +) = 0.03/0.0492 \approx 61.0\%$.
>
> $P(+ \mid C)$ and $P(C \mid +)$ both have the overlap 0.03 on top. The first divides by $P(C) = 0.04$, giving 75%. The second divides by $P(+) = 0.0492$.

### Retention Anchors

**Primitives**

- **Prior:** share with the condition in the relevant group, before the result.
- **Sensitivity:** positives among those **with** the condition.
- **False-positive rate:** positives among those **without** it.
- **Posterior:** true share among the **positives**.

**Causal edges**

- Prior ↑ → more real and fewer false positives → posterior ↑
- False-positive rate ↑ → more false positives → posterior ↓
- Sensitivity ↑ → more real positives → posterior ↑

**Refuted**

- ✗ "99% accurate means a positive is 99% right." With the same test, the posterior was 9%, 50% or 92% as the prior changed.
- ✗ "Sensitivity is the posterior." The flag-everyone test has 100% sensitivity and a 1% posterior.

**One move to remember:** count 10,000 people, split by truth, then by test result, and divide within the positives.

## Bayes' Rule, Rebuilt From the Tree

## Bayes' Rule, Rebuilt From the Tree

### Advance Organizer

**Goal.** A build fails its checks. You want to know which of three computers produced it. By the end, you can answer with a four-column table and derive the formula behind it yourself.

**Words used in this story**

- A **build server** is a computer that turns source code into a finished file.
- That finished file is an **artifact**. A **failed** artifact is one that does not pass its checks.
- A **hypothesis** is a candidate explanation, such as "Server A built this one."
- The **evidence** is what you observed, such as "this artifact failed."

**What you already have**

- **Multiply along the branches (ch03.it03):** the probability of a whole tree path is the first branch times the conditional probability on the next branch.
- **Total probability (ch03.it04):** an overall rate is each group's rate weighted by that group's share, then added up.
- **The rare-condition test (ch04.it01):** the posterior is the share of true cases among all the positive results.

**When to use this procedure.** You have a list of possible explanations. You know how common each one was before the observation, and how often each one produces what you observed. You want the probability of each explanation *after* seeing it.

---

> [!question] Entry Prediction  
> One day's builds are split like this:
>
| Server | Share of all builds | Share of *its own* builds that fail |
| --- | --- | --- |
| A | 60% | 3% |
| B | 30% | 5% |
| C | 10% | 12% |
>
> You pick up one failed artifact. Each failed artifact from that day is equally likely to be the one in your hand.
>
> Which server most likely built it, and with roughly what probability? Write both down before reading on.

> [!check]- Answer & Why  
> **Server A, with probability 40%.**
>
> The tempting answer is C, because C fails most often: 12% of its builds. But C builds very little. A fails rarely, yet it builds so much that it contributes more failed artifacts than either of the others.
>
> A failure rate tells you how often *a server's builds* fail. The question asks how often *failed builds* come from that server. Those have different reference wholes.

---

### Conceptual Why + Worked Example

#### Step 1: Count it out

Imagine exactly 1,000 builds that match the shares and rates. These are natural frequencies, meaning expected counts and not a promise about any particular day.

```mermaid
flowchart LR
    R["1,000 builds"] -->|"0.60"| A["Server A: 600"]
    R -->|"0.30"| B["Server B: 300"]
    R -->|"0.10"| C["Server C: 100"]
    A -->|"0.03"| AF["A and fail: 18"]
    A -->|"0.97"| AP["A and pass: 582"]
    B -->|"0.05"| BF["B and fail: 15"]
    B -->|"0.95"| BP["B and pass: 285"]
    C -->|"0.12"| CF["C and fail: 12"]
    C -->|"0.88"| CP["C and pass: 88"]
    AF --> F["All failed: 45"]
    BF --> F
    CF --> F
```

You are holding a failed artifact, so the 955 passing builds are no longer possible. Your sample space shrinks to the 45 failures.

| Server | Failed artifacts | Share of the 45 |
| --- | --- | --- |
| A | 18 | 18/45 = 0.400 |
| B | 15 | 15/45 = 0.333 |
| C | 12 | 12/45 = 0.267 |
| **Total** | **45** | **1.000** |

That is the whole method. Everything below is a tidier way to write it.

#### Step 2: Check it by simulation

This script creates 100,000 pretend builds and looks only at the failures. A *dictionary*, written with `{ }`, is a small lookup table from a name to a value.

```python
import random

random.seed(7)
fail_rate = {"A": 0.03, "B": 0.05, "C": 0.12}
failed_by = {"A": 0, "B": 0, "C": 0}

for trial in range(100_000):
    draw = random.random()      # first draw: which server?
    if draw < 0.60:
        server = "A"
    elif draw < 0.90:
        server = "B"
    else:
        server = "C"

    if random.random() < fail_rate[server]:   # second draw: fail?
        failed_by[server] += 1

total_failed = sum(failed_by.values())
for server, count in failed_by.items():
    print(server, count / total_failed)
```

The printed shares should land close to 0.40, 0.33 and 0.27. They will not match exactly, because this is a finite run of random trials.

Notice the last line: it divides by **all** failures, from all three servers.

#### Step 3: Name the columns

One new name is needed. The **likelihood** of a hypothesis is the probability of the evidence *if that hypothesis is true*. Here it is $P(F \mid A)$, where $F$ means "the artifact failed."

Be careful: in everyday speech "likelihood of A" sounds like "how probable A is." Here it does **not** mean that. It asks how readily A would produce a failure.

| Hypothesis | Prior $P(H)$ | Likelihood $P(F \mid H)$ | Product $P(H)\times P(F \mid H)$ | Posterior $P(H \mid F)$ |
| --- | --- | --- | --- | --- |
| A | 0.60 | 0.03 | 0.018 | 0.018 / 0.045 = **0.400** |
| B | 0.30 | 0.05 | 0.015 | 0.015 / 0.045 = **0.333** |
| C | 0.10 | 0.12 | 0.012 | 0.012 / 0.045 = **0.267** |
| **Total** | 1.00 | *(do not add)* | **0.045** | 1.000 |

**Why each move works**

1. **Prior:** how common each explanation was before you saw the failure. The priors total 1 because every build has exactly one of these three servers.
2. **Likelihood:** how often that explanation produces the evidence. This column need not total 1, since each entry has a different reference whole.
3. **Product:** multiply along the branches. It gives the share of *all builds* that are both from that server and failed. It matches 18, 15 and 12 out of 1,000.
4. **Add the products:** total probability. It gives $P(F) = 0.045$, the 45 out of 1,000.
5. **Divide each product by that sum:** this changes the reference whole from all builds to failed builds.

Step 5 is called **normalizing**: rescaling the products so they total 1. The proportions between them stay at 18 : 15 : 12.

#### Step 4: Derive the rule from the tree

The event "A **and** failed" can be reached in two orders.

```mermaid
flowchart LR
    S["All builds"] -->|"P(A)"| A["Built by A"]
    A -->|"P(F given A)"| J["A and F"]
    S -->|"P(F)"| F["Failed"]
    F -->|"P(A given F)"| J
```

Both paths describe the same builds (the 18), so they have the same probability:

$$
P(F)\times P(A \mid F) \;=\; P(A \text{ and } F) \;=\; P(A)\times P(F \mid A)
$$

You want $P(A \mid F)$. Divide both outer sides by $P(F)$, which must be greater than 0:

$$
P(A \mid F) = \frac{P(A)\times P(F \mid A)}{P(F)}
$$

This is **Bayes' rule**. Now expand the bottom using total probability:

$$
P(A \mid F) = \frac{P(A)\,P(F \mid A)}{P(A)\,P(F \mid A) + P(B)\,P(F \mid B) + P(C)\,P(F \mid C)}
$$

For any evidence $E$ and a list of hypotheses $H_1, H_2, \dots$:

$$
P(H_i \mid E) = \frac{P(H_i)\,P(E \mid H_i)}{\sum_j P(H_j)\,P(E \mid H_j)}
$$

Here $H_i$ is the one hypothesis you are asking about. The $\Sigma$ loop uses $j$ to visit **every** hypothesis, including $H_i$.

#### Two traps, tested against the numbers

**Trap 1: "The largest likelihood gives the largest posterior."**

False. In this example the ranking is completely reversed.

| Server | Likelihood rank | Posterior rank |
| --- | --- | --- |
| C | 1st (0.12) | 3rd (0.267) |
| B | 2nd (0.05) | 2nd (0.333) |
| A | 3rd (0.03) | 1st (0.400) |

The evidence did count in C's favor: C rose from 10% to 26.7%. That rise was not enough to overtake A's head start.

Skipping the priors is called **base-rate neglect**. It would give C the answer $0.12 / (0.03+0.05+0.12) = 60\%$. That calculation silently assumes all three servers build equal amounts.

**Trap 2: "The denominator only needs the server I am asking about."**

False. That gives $0.018 / 0.018 = 1$ for A. The same move gives 1 for B and 1 for C, so three rival explanations would each be certain. The bottom must count **every way the failure could have happened**.

**Keep the direction straight.** $P(F \mid C) = 0.12$ is the share of C's builds that fail. $P(C \mid F) \approx 0.267$ is the share of failures that C built.

---

### Faded Example

Same three computers, a different day. The evidence is now "the artifact is oversized" (event $O$). Each build comes from exactly one server, and each oversized artifact is equally likely to be the one in your hand.

> [!question] Fill the missing cells
>
| Hypothesis | Prior | Likelihood | Product | Posterior |
| --- | --- | --- | --- | --- |
| A | 0.50 | 0.04 | 0.020 | ① ___ |
| B | 0.40 | 0.10 | ② ___ | ③ ___ |
| C | 0.10 | 0.20 | ④ ___ | ⑤ ___ |
| **Total** | 1.00 |  | ⑥ ___ | ⑦ ___ |
>
> Then explain in one sentence why A and C end up as they do, even though C's likelihood is five times A's.

> [!check]- Answer & Why
>
| Hypothesis | Prior | Likelihood | Product | Posterior |
| --- | --- | --- | --- | --- |
| A | 0.50 | 0.04 | 0.020 | 0.25 |
| B | 0.40 | 0.10 | 0.040 | 0.50 |
| C | 0.10 | 0.20 | 0.020 | 0.25 |
| **Total** | 1.00 |  | 0.080 | 1.00 |
>
> **Why the products:** each is the share of all builds that are from that server *and* oversized.
>
> **Why divide by 0.080:** that is the share of all builds that are oversized, from any server. Your artifact is known to be one of them.
>
> **Why A and C tie:** A builds five times as much as C, while C produces oversized files five times as often. The two effects cancel. Per 1,000 builds, each contributes 20 oversized artifacts.

---

### Boundary Conditions & Failure Modes

The table is trustworthy when the hypotheses **do not overlap** and **leave nothing out** (a partition), and when the priors and likelihoods describe the pool your evidence came from.

#### Failure 1: Hypotheses overlap

Suppose on another day the failure logs list 18 artifacts under A, 15 under B and 12 under C. However, 5 of them passed through both A and C, so they appear twice.

There are only $45 - 5 = 40$ distinct failures. The share that A touched is $18/40 = 0.45$, not $18/45 = 0.40$. The three "touched it" shares are 0.45, 0.375 and 0.30, which total more than 1.

**Repair:** use categories that cannot both be true, such as "A only," "B only," "C only" and "both A and C."

#### Failure 2: The true explanation is missing

Suppose that, besides the 1,000 server builds, a developer's laptop (D) also made 50 builds, and 30% of those failed. That adds 15 failures.

| Source | Failures | True share of 60 | Share when D was left out |
| --- | --- | --- | --- |
| A | 18 | 0.30 | 0.400 |
| B | 15 | 0.25 | 0.333 |
| C | 12 | 0.20 | 0.267 |
| D | 15 | 0.25 | not listed |

The incomplete table still totaled 1. Normalizing **forces** the listed posteriors to total 1, so that total cannot show that your list is complete.

#### Failure 3: Other ways it breaks

- **Zero denominator:** if no listed hypothesis can produce the evidence, yet you saw it, the model is wrong. Do not divide; revise the model.
- **Zero prior:** a hypothesis given prior 0 stays at 0, however well it explains the evidence.
- **Wrong pool:** if your artifact came from a folder that receives only B and C builds, a prior of 0.60 for A does not describe it.
- **Replacing $P(F \mid A)$ with $P(F)$:** this assumes the server makes no difference to failing. The formula would then return $P(A \mid F) = P(A)$. Here the assumption is false, since $P(F \mid A) = 0.03$ and $P(F) = 0.045$.

---

### Exit Check (Unassisted Problem & Transfer)

Close the material above. Use paper and a calculator.

> [!question] Unassisted problem  
> Every artifact is built by exactly one of servers X, Y or Z. Each artifact that crashes on startup is equally likely to be the one you are inspecting.
>
| Server | Share of builds | Share of its builds that crash |
| --- | --- | --- |
| X | 20% | 9% |
| Y | 70% | 1% |
| Z | 10% | 5% |
>
> 1. Fill a prior, likelihood, product and posterior table for a crashing artifact.
> 2. Starting from two ways of writing $P(X \text{ and } K)$, where $K$ means "crashes," derive the formula for $P(X \mid K)$.
> 3. Return to the original servers A, B and C (shares 60%, 30%, 10%; failure rates 3%, 5%, 12%). An artifact **passed**. Find the probability that C built it.

> [!check]- Answer & Why  
> **1.**
>
| Hypothesis | Prior | Likelihood | Product | Posterior |
| --- | --- | --- | --- | --- |
| X | 0.20 | 0.09 | 0.018 | 0.600 |
| Y | 0.70 | 0.01 | 0.007 | 0.233 |
| Z | 0.10 | 0.05 | 0.005 | 0.167 |
| **Total** | 1.00 |  | 0.030 | 1.000 |
>
> Here the largest likelihood does win. That can happen, but you only know it after weighing by the priors.
>
> **2.** $P(X \text{ and } K) = P(X)\,P(K \mid X)$ and also $P(K)\,P(X \mid K)$. Setting them equal and dividing by $P(K) > 0$ gives
>
> $$
> P(X \mid K) = \frac{P(X)\,P(K \mid X)}{P(X)P(K \mid X) + P(Y)P(K \mid Y) + P(Z)P(K \mid Z)}
> $$
>
> The bottom is $P(K)$, built by total probability over all three servers.
>
> **3.** The evidence changed, so the likelihoods change to their complements: 0.97, 0.95 and 0.88.
>
> $$
> P(C \mid \text{pass}) = \frac{0.10 \times 0.88}{0.60\times0.97 + 0.30\times0.95 + 0.10\times0.88} = \frac{0.088}{0.955} \approx 0.092
> $$
>
> C drops slightly from 0.10, because C passes less often than builds do overall.

> [!question] Transfer: a support inbox  
> Each message has exactly one topic. You know these figures:
>
| Topic | Share of messages | Share of that topic containing "refund" |
| --- | --- | --- |
| Billing | 30% | 40% |
| Technical | 45% | 2% |
| Shipping | 15% | 14% |
>
> The remaining 10% of messages have some other topic, and nobody has measured how often those say "refund."
>
> A message contains "refund." Each such message is equally likely to be this one.
>
> 1. A colleague says $P(\text{billing} \mid \text{refund}) = 0.40 / (0.40+0.02+0.14) \approx 0.71$. What went wrong?
> 2. What are the smallest and largest possible values of $P(\text{billing} \mid \text{refund})$?

> [!check]- Answer & Why  
> **1.** The colleague added likelihoods and ignored the topic shares. That is base-rate neglect: it treats the three topics as equally common. It also leaves out the "other" messages.
>
> **2.** The three known products are:
>
> - Billing: $0.30 \times 0.40 = 0.120$
> - Technical: $0.45 \times 0.02 = 0.009$
> - Shipping: $0.15 \times 0.14 = 0.021$
>
> Their sum is 0.150. "Other" adds $0.10 \times r$, where $r$ is its unknown rate, somewhere from 0 to 1.
>
> $$
> P(\text{billing} \mid \text{refund}) = \frac{0.120}{0.150 + 0.10\,r}
> $$
>
> - **Largest** (when $r = 0$): $0.120/0.150 = 0.80$
> - **Smallest** (when $r = 1$): $0.120/0.250 = 0.48$
>
> **Why:** the missing information sits in the denominator. You cannot give one exact value, but you can give an honest range. Dropping "other" would amount to assuming $r = 0$.

---

### Retention Anchors

**Decision trigger.** You know $P(\text{evidence} \mid \text{explanation})$ and you are asked for $P(\text{explanation} \mid \text{evidence})$. Reach for the table.

**The procedure**

1. List hypotheses that do not overlap and leave nothing out.
2. Write each prior.
3. Write each likelihood for the evidence you actually saw.
4. Multiply across each row.
5. Add **all** the products.
6. Divide each product by that sum.

**Invariants**

- Priors total 1, and posteriors total 1.
- Likelihoods across hypotheses have no required total.
- A posterior rises above its prior when its likelihood exceeds $P(E)$, and falls when its likelihood is below it. This assumes the prior is strictly between 0 and 1.

**Error traps**

| Trap | Self-check question |
| --- | --- |
| Picking the largest likelihood | "Did I weigh by how common each one is?" |
| Flipping the condition | "What is the reference whole after the bar?" |
| Short denominator | "Did I count every route to the evidence?" |
| Trusting a total of 1 | "Could something be missing from my list?" |

**One line to remember:** *how common it was, times how readily it produces this, divided by the total over all explanations.*

## How Did You Learn That? Monty Hall

## How Did You Learn That? Monty Hall

A game show has three doors. One hides a car and two hide goats. You pick **door 1**. Then **door 3** is opened and you see a goat. You may stay with door 1 or switch to door 2.

Unless a case says otherwise, the car is equally likely to be behind each door, you always pick door 1, and the door you see opened is door 3.

### Advance Organizer

You already know how to **filter, then recount**: keep only the cases that match what happened, then take a share of those. You also know Bayes' rule as that same move written with fractions.

- **Refresher on trial functions:** a Python function plays one game, a loop repeats it, counters tally the results, and a random seed makes the run repeatable.
- **Refresher on Bayes' rule:** for each possible explanation, multiply its prior (starting probability) by its likelihood (chance of producing the evidence), then divide by the total over all explanations.

This unit asks where those likelihoods come from. Three new ideas answer that:

| New term | Plain meaning |
| --- | --- |
| **Evidence-generating protocol** | The rule that decides what you get to see, in every case, including cases that did not happen this time |
| **Likelihood of what was actually revealed** | For each car location, the chance that the rule shows you exactly what you saw |
| **Answer sensitivity to stated assumptions** | How much the final number moves when you change the rule or the starting probabilities |

> [!question] Entry Prediction  
> Write down your answers before reading on.
>
> 1. What is the probability the car is behind door 2: $1/3$, $1/2$, $2/3$, or "cannot say"?
> 2. Would your answer change if door 3 had swung open by accident?

> [!check]- Answer & Why
>
> 1. **Cannot say yet.** The story never tells you why door 3 was the one opened.
> 2. **It can.** A host who deliberately avoids the car gives $2/3$. A door opened blindly, which happens to show a goat, gives $1/2$. Both assume the details spelled out below.
>
> The picture in front of you is identical in both cases. The process that produced it is different.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: run two hosts

| Step | **Host K** (knows where the car is) | **Host B** (opens blindly) |
| --- | --- | --- |
| Your door | Never opens it | Never opens it |
| Which other door | Always a goat door. If both are goats, flips a coin | Flips a coin between doors 2 and 3 |
| Can the car be shown? | No | Yes. We discard those games, since you saw a goat |
| Switch offered? | Always | Whenever a goat is shown |

Each column is a **protocol**. You can play either one with a die and a coin. Roll the die to hide the car (1–2 means door 1, 3–4 means door 2, 5–6 means door 3), then follow the column.

The script below does the same thing many times. `random.choice` picks one item from a list, with each item equally likely.

```python
import random

def one_game(host_knows):
    car = random.choice([1, 2, 3])
    allowed = [2, 3]            # you picked door 1
    if host_knows:
        if car == 2:
            allowed = [3]       # must avoid the car
        if car == 3:
            allowed = [2]       # must avoid the car
    opened = random.choice(allowed)
    return car, opened

def run(host_knows, games=100_000):
    kept = 0
    switch_wins = 0
    for _ in range(games):
        car, opened = one_game(host_knows)
        if opened == 3 and car != 3:   # you saw door 3, with a goat
            kept += 1
            if car == 2:
                switch_wins += 1
    print(host_knows, kept, switch_wins / kept)

random.seed(1)
run(True)
run(False)
```

> [!question] Predict before you run it  
> Each line prints the host type, the number of games kept, and the share of kept games where switching wins. Will the two shares match? Will the two kept counts match?

> [!check]- Answer & Why  
> Neither matches.
>
> - Host K (`True`) keeps about 50,000 games, with a share near $0.667$.
> - Host B (`False`) keeps about 33,000 games, with a share near $0.500$.
>
> Both hosts open door 3 in about half of all games. Host B reveals the car in about a third of those openings, and the filter throws them away. Every game thrown away this way had the car behind door 3.

#### Representational, worked example: count Host K

Use 600 games, a number that splits evenly at every step.

```mermaid
flowchart TD
    A["600 games: you pick door 1"] --> C1["Car behind 1: 200"]
    A --> C2["Car behind 2: 200"]
    A --> C3["Car behind 3: 200"]
    C1 -->|coin flip| O12["Host opens 2: 100"]
    C1 -->|coin flip| O13["Host opens 3: 100 (KEEP, staying wins)"]
    C2 -->|forced| O23["Host opens 3: 200 (KEEP, switching wins)"]
    C3 -->|forced| O32["Host opens 2: 200"]
```

1. **Split by car location: 200 each.** This is the prior, fixed before the host does anything.
2. **Apply the host's rule to each branch.** The rule needs the car's location, so each branch behaves differently.
3. **Keep only what you saw, "host opened door 3".** That leaves $100 + 200 = 300$ games.
4. **Recount.** Switching wins in $200$ of the $300$, so the probability is $2/3$.

The key is step 2. A car behind door 2 sends **all** its games to door 3. A car behind door 1 sends only **half** of them there.

#### Faded example: count Host B

> [!question] Fill the blanks
>
| Car behind | Games | Host opens door 3 | Of those, goat seen |
| --- | --- | --- | --- |
| 1 | 200 | 100 | ___ |
| 2 | 200 | ___ | ___ |
| 3 | 200 | ___ | ___ |
>
> Games kept: ___. Switching wins in ___ of them, so the probability is ___.

> [!check]- Answer & Why
>
| Car behind | Games | Host opens door 3 | Of those, goat seen |
| --- | --- | --- | --- |
| 1 | 200 | 100 | 100 |
| 2 | 200 | 100 | 100 |
| 3 | 200 | 100 | 0 |
>
> Games kept: $200$. Switching wins in $100$, so the probability is $1/2$.
>
> Host B's coin ignores the car. Doors 1 and 2 therefore send the same number of games into what you saw, and neither gains on the other.

#### Abstract: the invariant rule

Let $H_i$ mean "the car is behind door $i$". Let $E$ be **what was actually revealed, by this process**: "door 3 was opened and showed a goat."

$$
P(H_i \mid E) = \frac{P(H_i)\,P(E \mid H_i)}{\sum_j P(H_j)\,P(E \mid H_j)}
$$

The sum in the bottom runs over all three doors. Only the protocol can supply $P(E \mid H_i)$.

| Protocol | $P(E \mid H_1)$ | $P(E \mid H_2)$ | $P(E \mid H_3)$ | $P(H_2 \mid E)$ |
| --- | --- | --- | --- | --- |
| Host K | $1/2$ | $1$ | $0$ | $2/3$ |
| Host B | $1/2$ | $1/2$ | $0$ | $1/2$ |

For Host K:

$$
P(H_2 \mid E) = \frac{\frac13 \cdot 1}{\frac13 \cdot \frac12 + \frac13 \cdot 1 + \frac13 \cdot 0} = \frac{1/3}{1/2} = \frac23
$$

A row of likelihoods does not have to add to 1. Each entry answers a separate "if the car were here" question.

**Procedure:** write the protocol, write $E$ exactly, list the priors, find each likelihood, multiply, then divide by the total.

### First-Principles Mechanism & Misconceptions

#### Why the rule matters

Evidence shifts probability toward the explanations that were more likely to produce it. Under Host K, a car behind door 2 **forces** the opening of door 3, while a car behind door 1 produces it only half the time. So seeing door 3 opened favors door 2.

Under Host B, both surviving locations produce your observation equally often. The goat rules out door 3 and does nothing to separate doors 1 and 2.

#### Misconception 1: "Two closed doors remain, so it must be 50–50"

> [!question] Predict  
> With Host K there are 100 doors. You pick one. He opens 98 goat doors and leaves one other door closed. If your pick was the car, he chooses which door to leave closed at random, all equally. Is it 50–50?

> [!check]- Refute & Repair  
> **No.** Your first pick is right in $1$ game out of $100$. In the other $99$, Host K is forced to leave the car's door closed. Switching wins with probability $99/100$.
>
> **Repair:** two options get $1/2$ each only when something makes them equally likely. Counting the options is not enough.

The same error in the three-door game comes from filtering on the wrong event. "Door 3 has a goat" is true in 400 of Host K's 600 games. "Host K **opened** door 3" happens in only 300. The other 100 games have a goat behind door 3, but he opened door 2.

#### Misconception 2: "Only what was revealed matters, not how"

> [!question] Predict  
> Two friends watch different shows. Both see door 3 open on a goat. One show has Host K and the other Host B. Must the friends give door 2 the same probability?

> [!check]- Refute & Repair  
> **No.** The counts are $200/300$ for Host K and $100/200$ for Host B.
>
> **Repair:** condition on "I was shown this, by this rule". Assuming that the opened door has nothing to do with the car's location is exactly Host B's rule. The story has to justify that assumption.

#### Misconception 3: reading the condition backward

Host K's 600 games, as a two-way table:

|  | Opens 2 | Opens 3 | Total |
| --- | --- | --- | --- |
| Car behind 1 | 100 | 100 | 200 |
| Car behind 2 | 0 | **200** | 200 |
| Car behind 3 | 200 | 0 | 200 |
| Total | 300 | 300 | 600 |

The bold cell has two different shares:

- **Row share:** $P(\text{opens 3} \mid H_2) = 200/200 = 1$
- **Column share:** $P(H_2 \mid \text{opens 3}) = 200/300 = 2/3$

"If the car is at 2 he must open 3" does **not** mean "if he opens 3 the car must be at 2".

#### Misconception 4: forgetting the base rate

Suppose this studio puts the car behind door 1 half the time, and behind doors 2 and 3 a quarter each. The host follows rule K.

> [!question] Predict  
> Opening door 3 is twice as likely if the car is at 2 as if it is at 1. Is door 2 now twice as probable as door 1?

> [!check]- Refute & Repair  
> **No, they are equal.**
>
| Car | Prior | Likelihood | Product |
| --- | --- | --- | --- |
| 1 | $1/2$ | $1/2$ | $1/4$ |
| 2 | $1/4$ | $1$ | $1/4$ |
| 3 | $1/4$ | $0$ | $0$ |
>
> So $P(H_2 \mid E) = 1/2$. **Repair:** door 1's larger prior exactly offsets door 2's larger likelihood. You need both.

#### Sensitivity: change one assumption

Keep Host K, but drop the fair coin. When the car is behind door 1, he opens door 3 with probability $q$. Only one likelihood changes:

$$
P(H_2 \mid E) = \frac{\frac13 \cdot 1}{\frac13 \cdot q + \frac13 \cdot 1} = \frac{1}{1+q}
$$

| Host K's habit when both doors are goats | $q$ | $P(H_2 \mid E)$ |
| --- | --- | --- |
| Always opens door 2 | $0$ | $1$ |
| Fair coin | $1/2$ | $2/3$ |
| Always opens door 3 | $1$ | $1/2$ |

So "the host knows" is still not enough to get $2/3$.

Notice two different questions. **Across all games**, always switching wins $2/3$ of the time for every $q$, because it wins whenever your first pick was not the car. **Given that you saw door 3**, the answer is $1/(1+q)$.

#### Boundary conditions

- **The model applies** when the priors and the full protocol are stated, or openly assumed.
- **It has no single answer** when the protocol is unstated. Say so, then give the answer under each protocol you consider.
- **The model is wrong** if you observe something it says is impossible. If "Host K" ever reveals the car, he is not following rule K.

### Contrasting Cases

All cases show the same scene: door 3 open, goat visible, switch offered, equal priors.

| Case | How door 3 came to be open | $P(E \mid H_1), P(E \mid H_2), P(E \mid H_3)$ | Switch wins |
| --- | --- | --- | --- |
| A: careful host | Rule K with a fair coin | $1/2,\ 1,\ 0$ | $2/3$ |
| B: blind host | Coin flip between doors 2 and 3 | $1/2,\ 1/2,\ 0$ | $1/2$ |
| C: trickster | Opens a goat door and offers a switch **only if you picked the car** (coin flip between goats) | $1/2,\ 0,\ 0$ | $0$ |
| Non-example | "A door opened and there was a goat." | Cannot be filled in | No single number |

In case C, the **offer itself** is evidence. You only receive it when your first pick is right. The non-example is an incomplete problem, and calling it 50–50 would quietly add an assumption.

### Exit Check (Unassisted Production)

Close the material above. Use paper.

> [!question] 1. Mechanism recall  
> Backstage, you hear the producer tell the host where the car is and say, "Never show it." You pick door 1. She opens door 3, shows a goat, and offers a switch.
>
> Write a knowing-host protocol and a blind-host protocol. Compute both probabilities for door 2. Which does the story support, and what are you still assuming?

> [!check]- Answer & Why
>
> - **Knowing:** never opens your door or the car, flips a coin between two goats, always offers. Likelihoods are $1/2, 1, 0$, so door 2 gets $2/3$.
> - **Blind:** flips a coin between doors 2 and 3, and games showing the car are discarded. Likelihoods are $1/2, 1/2, 0$, so door 2 gets $1/2$.
>
> The story supports the **knowing** protocol, because she has the information and an instruction to use it. You are still assuming equal priors, a fair coin between goats, that she never opens your door, and that she offers the switch whatever you picked.

> [!question] 2. Discrimination  
> A host never shows the car or your door. When both other doors hide goats, she opens door 3 with probability $3/4$. You see door 3 open. What is the probability for door 2?

> [!check]- Answer & Why  
> The likelihoods are $3/4, 1, 0$.
>
> $$
> P(H_2 \mid E) = \frac{1}{1 + 3/4} = \frac47
> $$
>
> Check by counting 600 games: door 3 is opened $150$ times with the car at 1 and $200$ times with the car at 2, giving $200/350 = 4/7$. Her preference for door 3 makes seeing it opened weaker evidence for door 2 than with a fair coin.

> [!question] 3. Novel transfer  
> A bag holds three cards: red/red, red/white, and white/white (front/back). One card is drawn, each equally likely. You see one red face. Find the probability the other face is red when:
>
> - (a) the face shown was chosen by coin flip;
> - (b) a friend looks at both faces and shows red whenever the card has any red.

> [!check]- Answer & Why  
> "Other face is red" means the card is red/red.
>
| Protocol | Likelihood of seeing red: RR, RW, WW | $P(\text{RR} \mid \text{red seen})$ |
| --- | --- | --- |
| (a) coin flip | $1,\ 1/2,\ 0$ | $2/3$ |
| (b) friend prefers red | $1,\ 1,\ 0$ | $1/2$ |
>
> Here the blind process gives $2/3$ and the knowing one gives $1/2$, the reverse of cases A and B. Do not memorize "knowing means $2/3$". Compute the likelihoods.

> [!question] 4. Spiral link: filter, then recount  
> Here is a log of 12 games with a Host K. Each entry is (car door, opened door).
>
> (2,3) (1,2) (3,2) (2,3) (1,3) (3,2) (3,2) (2,3) (1,2) (3,2) (1,3) (2,3)
>
> You see door 3 opened. Find the share of matching games where switching wins. Then find what you get if you wrongly keep every game where door 3 hides a goat.

> [!check]- Answer & Why
>
> - **Correct filter, opened = 3:** six games, of which four have the car at 2. The share is $4/6 = 2/3$.
> - **Wrong filter, car ≠ 3:** eight games, of which four have the car at 2. The share is $4/8 = 1/2$.
>
> The wrong filter lets in two games where the host opened door 2. You did not see those happen.

> [!question] 5. Spiral link: assumptions and counterexamples  
> Claim: "Whenever a host who knows the car's location opens a goat door, the other closed door has probability $2/3$." Disprove it, then repair it.

> [!check]- Answer & Why  
> **One counterexample is enough.** A knowing host who opens door 3 whenever he is allowed to gives $1/2$ when you see door 3. The trickster in case C gives $0$.
>
> **Repaired claim:** *if* the car is equally likely behind all three doors, and the host never opens your door or the car, picks evenly between two goats, and always offers the switch, *then* the other closed door has probability $2/3$.
>
> Running the script supports this for the rule you coded. The counting argument shows why it must hold under those assumptions.

### Retention Anchors

**Primitives**

- **Protocol:** the rule that produces what you see.
- **Likelihood of the reveal:** $P(\text{I am shown exactly this} \mid \text{hypothesis})$.
- **Sensitivity:** change an assumption and recompute.

**Causal links**

- Car location + host rule → which door opens
- Unequal likelihoods of that opening → probability shifts between the closed doors
- Prior × likelihood, divided by the total → posterior
- Missing protocol → missing likelihoods → no single answer

**Refuted**

- "Two doors means 50–50." Options need not be equally likely.
- "Only what was revealed matters." How it was revealed sets the likelihoods.
- "He must open 3 if the car is at 2, so 3 opening means the car is at 2." This reverses the condition.
- "The larger likelihood wins." The prior counts too.

**Carry forward:** under Host K, learning which door opened changed the probability for door 2 from $1/3$ to $2/3$. The next unit asks directly: does knowing B change A?

## Chapter 4 Synthesis: Bayes' Rule: Updating With Evidence

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Hypotheses: no overlap, nothing left out"] --> B["Priors: how common each one is"]
    C["Protocol: how the evidence reaches you"] --> D["Likelihoods: P(this evidence, given each hypothesis)"]
    R["Test error rates: sensitivity and false-positive rate"] --> D
    A --> D
    B --> E["Products: prior x likelihood"]
    D --> E
    E --> F["P(E): sum of ALL the products"]
    E --> G["Posterior: each product divided by P(E)"]
    F --> G
    D --> H{"Likelihood compared with P(E)"}
    F --> H
    H -->|"above"| I["Probability rises"]
    H -->|"below"| J["Probability falls"]
    H -->|"equal"| K["Probability stays put"]
    T["10,000-people count"] -.->|"same calculation in whole numbers"| E
    X["Protocol unknown"] -.->|"likelihoods undetermined"| D
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode | Self-check |
| --- | --- | --- | --- | --- |
| $P(E \mid H)$ vs $P(H \mid E)$ | You assume $H$ and ask how often $E$ follows | You saw $E$ and ask how believable $H$ is | Reading "99% sensitive" as "99% sure" | What comes after the bar? |
| Prior vs posterior | You have not yet used this evidence | You have used it | Ignoring how rare the condition was | Is the result already counted? |
| Sensitivity vs false-positive rate | Looking **with** the condition | Looking **without** it | Assuming the two must total 100% | Which group is my whole? |
| Likelihood vs $P(E)$ | Asking how well one explanation produces $E$ | Asking how often $E$ happens overall | Dividing by only some routes to $E$ | Did I add every row? |
| *What* you saw vs *how* you came to see it | The fact alone is the same under every procedure that could deliver it | Different procedures make that fact more or less likely | Calling two remaining options 50–50 | What rule produced this observation? |
| Test sensitivity vs sensitivity analysis | Finding positives among true cases | Changing an assumption and recomputing | One word, two unrelated jobs | Am I describing a test, or stress-testing my answer? |

### Interleaved Practice Set

> [!question] Problem 1: The night alarm  
> On a given night there is an intruder (prior 1%), a roaming cat (9%), or neither (90%). The alarm sounds with probability 95%, 40% and 1% respectively. It sounds. A neighbour says, "It catches 95% of intruders, so there's a 95% chance this is one."
>
> Find the three posteriors. Then say what goes wrong if you leave out "neither".

> [!check]- Answer & Why
>
| Hypothesis | Prior | Likelihood | Product | Posterior |
| --- | --- | --- | --- | --- |
| Intruder | 0.01 | 0.95 | 0.0095 | 17.4% |
| Cat | 0.09 | 0.40 | 0.0360 | 66.1% |
| Neither | 0.90 | 0.01 | 0.0090 | 16.5% |
| **Total** | 1.00 |  | 0.0545 | 100% |
>
> The neighbour quoted $P(\text{alarm} \mid \text{intruder})$ instead of $P(\text{intruder} \mid \text{alarm})$.
>
> Without "neither", the sum is 0.0455, giving intruder 20.9% and cat 79.1%. These still total 100%, so the total cannot warn you that a route to the alarm is missing.

> [!question] Problem 2: Who gets tested?  
> A test has 90% sensitivity and a 5% false-positive rate. In the general population, 2% have the condition. At a clinic that tests only people with a certain symptom, 20% have it. Assume the error rates are the same in both groups.
>
> Find the posterior after a positive result in each setting. Why do they differ?

> [!check]- Answer & Why  
> Count 10,000 people in each setting.
>
| Setting | True positives | False positives | Posterior |
| --- | --- | --- | --- |
| General population | 180 | 490 | $180/670 \approx 27\%$ |
| Symptom clinic | 1,800 | 400 | $1800/2200 \approx 82\%$ |
>
> The rule for who gets tested changes the relevant group, and so changes the prior. "I tested positive" is not enough information until you know how you came to be tested.

> [!question] Problem 3: Two ways to hear "red"  
> A bag holds three cards: red/red, red/blue and blue/blue. One is drawn at random.
>
> - **Protocol A:** you are shown one randomly chosen face, and it is red.
> - **Protocol B:** a friend checks both faces and truthfully answers "yes" to "Is there any red?"
>
> Under each protocol, what is the probability that the card is red/red?

> [!check]- Answer & Why
>
| Card | Prior | Likelihood, A | Product, A | Likelihood, B | Product, B |
| --- | --- | --- | --- | --- | --- |
| Red/red | 1/3 | 1 | 1/3 | 1 | 1/3 |
| Red/blue | 1/3 | 1/2 | 1/6 | 1 | 1/3 |
| Blue/blue | 1/3 | 0 | 0 | 0 | 0 |
>
> - **A:** $\dfrac{1/3}{1/3 + 1/6} = \dfrac{2}{3}$
> - **B:** $\dfrac{1/3}{1/3 + 1/3} = \dfrac{1}{2}$
>
> Both rule out blue/blue. They differ in how readily the red/blue card produces what you learned.

> [!question] Problem 4: Guess the direction first  
> Machines A, B and C make 50%, 30% and 20% of all brackets. Their defect rates are 2%, 3% and 6%. You pick up a defective bracket.
>
> Before computing any posterior, say which machines become more probable and which less. Then find which machine is now most probable.

> [!check]- Answer & Why  
> $P(\text{defect}) = 0.010 + 0.009 + 0.012 = 0.031$.
>
> Compare each likelihood with 3.1%. A (2%) and B (3%) fall, while C (6%) rises. B falls only slightly because its rate is close to the average.
>
> The posteriors are A $10/31 \approx 32\%$, B $9/31 \approx 29\%$ and C $12/31 \approx 39\%$.
>
> C is most probable despite making the fewest brackets. That does not make it certain: most defective brackets (19 of every 31) still come from A or B.

### Novel Transfer Challenge

> [!question] The empty search  
> A lost hiker is in either the North valley (prior 60%) or the South valley (prior 40%). A search team sweeps the North valley. If the hiker is there, one sweep finds them 75% of the time. If not, it cannot find them. The sweep comes back empty.
>
> 1. What is the probability that the hiker is in the North now?
> 2. A second North sweep also finds nothing. It has the same 75% detection rate, whether or not the first one missed. What is the probability now?
> 3. Go back to the first sweep. You then learn that fog limited its detection rate to 37.5%. Redo part 1. What should the coordinator take from this?

> [!check]- Answer & Why  
> The evidence is "nothing found". Its likelihood is the **miss** rate for North and 1 for South.
>
> **1.** North: $0.6 \times 0.25 = 0.15$. South: $0.4 \times 1 = 0.40$.
>
> $$
> P(\text{North} \mid \text{empty}) = \frac{0.15}{0.55} = \frac{3}{11} \approx 27\%
> $$
>
> **2.** Yesterday's posterior is today's prior. North: $\frac{3}{11} \times \frac{1}{4} = \frac{3}{44}$. South: $\frac{8}{11} \times 1 = \frac{32}{44}$.
>
> $$
> P(\text{North} \mid \text{two empty sweeps}) = \frac{3}{35} \approx 9\%
> $$
>
> **3.** North: $0.6 \times 0.625 = 0.375$. South: $0.4$.
>
> $$
> P(\text{North} \mid \text{empty, fog}) = \frac{0.375}{0.775} \approx 48\%
> $$
>
> The same report, "we found nothing", moves North from 60% to 27% after a clear sweep but only to 48% after a foggy one. Ask how thoroughly the team could look before writing off a valley. An empty search lowers the probability, but it reaches zero only if a sweep could not have missed.


# Independence: An Assumption You Must Defend

## Does Knowing B Change A?

## Does Knowing B Change A?

### Advance Organizer

You can already **filter, then recount**: to find $P(A \mid B)$, keep only the outcomes where $B$ happened, then find the share of those where $A$ happens. You can also **multiply along the branches**: $P(A \text{ and } B) = P(B) \times P(A \mid B)$.

This unit asks one question about that filtering step: **did it change anything?**

```mermaid
flowchart LR
    C["Count outcomes"] --> F["Filter, then recount"]
    F --> M["Multiply along branches"]
    M --> I["HERE: did the filter change the share?"]
    I --> N["Next: many independent trials"]
```

The answer matters because "these two things don't affect each other" is easy to say and often left unchecked. Here you learn to check it.

> [!question] Entry Prediction  
> Roll two fair dice, a first and a second. For each pair, you are told that $B$ happened. Does the chance of $A$ stay the same? Write yes or no for each before reading on.
>
> 1. $A$ = "sum is 7", $B$ = "first die is 3"
> 2. $A$ = "sum is 6", $B$ = "first die is 3"
> 3. $A$ = "sum is 7", $B$ = "sum is 11"

> [!check]- Answer & Why
>
> 1. **Yes.** The chance is $1/6$ both before and after, even though the sum is built from the first die.
> 2. **No.** It moves from $5/36$ to $1/6$.
> 3. **No.** It drops from $1/6$ to $0$, because one roll cannot have both sums.
>
> If you answered from how connected the descriptions *sound*, you probably missed the first one. The rest of the unit replaces that instinct with a count.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a fully worked count

**Is "sum is 7" affected by learning "first die is 3"?**

**Step 1: State the model.** There are 36 ordered pairs (first, second), each with weight $1/36$. *Why:* every later number depends on these weights. "Fair dice, neither one steering the other" is the assumption being made.

**Step 2: Find the share of $A$ with no information.** The sum-7 pairs are (1,6), (2,5), (3,4), (4,3), (5,2), (6,1), so $P(A) = 6/36 = 1/6$. *Why:* this is the starting value, or base rate, to compare against.

**Step 3: Filter to $B$, then recount.** The first die is 3 in (3,1) through (3,6), which is 6 pairs. Only (3,4) sums to 7, so $P(A \mid B) = 1/6$. *Why:* learning $B$ throws away the other 30 pairs.

**Step 4: Compare.** $1/6 = 1/6$. Learning $B$ did not move the chance of $A$.

Now run the same steps for $C$ = "sum is 6". The starting share is $P(C) = 5/36$. Inside the first-die-3 row, only (3,3) works, so $P(C \mid B) = 1/6 = 6/36$. The chance moved.

#### Representational: see why

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 300" role="img" aria-label="(svg_diagram) Two dice grids comparing sum 7 and sum 6 inside the first-die-3 row" style="max-width:100%;height:auto">  
<title>(svg_diagram) Sum 7 meets every row once; sum 6 skips row 6</title>  
<rect x="0" y="0" width="520" height="300" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="12" fill="`#111111`">  
<text x="130" y="18" text-anchor="middle" font-weight="bold">A: sum is 7 (svg_diagram)</text>  
<text x="390" y="18" text-anchor="middle" font-weight="bold">C: sum is 6</text>  
<text x="130" y="36" text-anchor="middle">columns: second die</text>  
<text x="390" y="36" text-anchor="middle">columns: second die</text>  
<rect x="40" y="120" width="180" height="30" fill="`#bcd7f5`" />  
<rect x="300" y="120" width="180" height="30" fill="`#bcd7f5`" />  
<g fill="`#f2a13a`">  
<rect x="190" y="60" width="30" height="30" /><rect x="160" y="90" width="30" height="30" /><rect x="130" y="120" width="30" height="30" /><rect x="100" y="150" width="30" height="30" /><rect x="70" y="180" width="30" height="30" /><rect x="40" y="210" width="30" height="30" />  
<rect x="420" y="60" width="30" height="30" /><rect x="390" y="90" width="30" height="30" /><rect x="360" y="120" width="30" height="30" /><rect x="330" y="150" width="30" height="30" /><rect x="300" y="180" width="30" height="30" />  
</g>  
<path d="M40 60H220M40 90H220M40 120H220M40 150H220M40 180H220M40 210H220M40 240H220M40 60V240M70 60V240M100 60V240M130 60V240M160 60V240M190 60V240M220 60V240M300 60H480M300 90H480M300 120H480M300 150H480M300 180H480M300 210H480M300 240H480M300 60V240M330 60V240M360 60V240M390 60V240M420 60V240M450 60V240M480 60V240" stroke="`#666666`" stroke-width="1" fill="none" />  
<g text-anchor="middle">  
<text x="55" y="54">1</text><text x="85" y="54">2</text><text x="115" y="54">3</text><text x="145" y="54">4</text><text x="175" y="54">5</text><text x="205" y="54">6</text>  
<text x="315" y="54">1</text><text x="345" y="54">2</text><text x="375" y="54">3</text><text x="405" y="54">4</text><text x="435" y="54">5</text><text x="465" y="54">6</text>  
<text x="28" y="79">1</text><text x="28" y="109">2</text><text x="28" y="139">3</text><text x="28" y="169">4</text><text x="28" y="199">5</text><text x="28" y="229">6</text>  
<text x="288" y="79">1</text><text x="288" y="109">2</text><text x="288" y="139">3</text><text x="288" y="169">4</text><text x="288" y="199">5</text><text x="288" y="229">6</text>  
<text x="130" y="262">Rows: first die. Blue row: B.</text>  
<text x="390" y="262">Row 6 has no orange cell.</text>  
<text x="130" y="282">Row share 1/6 = grid share 6/36</text>  
<text x="390" y="282">Row share 1/6, grid share 5/36</text>  
</g>  
</g>  
</svg>

Sum 7 appears **exactly once in every row**, so whichever first die you learn, the share is still $1/6$. Sum 6 misses row 6, because a first die of 6 leaves no way to reach 6. Learning "first die is 3" rules out that dead row, so the chance rises.

#### Abstract: the rule

Two events are **independent** when learning that one happened leaves the probability of the other unchanged:

$$
P(A \mid B) = P(A) \qquad \text{(needs } P(B) > 0)
$$

Otherwise they are **dependent**.

Substitute this into the multiplication rule, $P(A \text{ and } B) = P(B) \times P(A \mid B)$, and you get the **product test**:

$$
P(A \text{ and } B) = P(A) \times P(B)
$$

For sum 7: $\tfrac{1}{36} = \tfrac{1}{6} \times \tfrac{1}{6}$, so they are independent. For sum 6: $\tfrac{1}{36} \ne \tfrac{5}{36} \times \tfrac{1}{6} = \tfrac{5}{216}$, so they are dependent.

#### Faded example: you fill the gaps

> [!question] Faded Step 1  
> $A$ = "sum is even", $B$ = "first die is even". The model is two fair dice.
>
> - $P(A) = 18/36$ (given)
> - $P(B) = $ ____
> - $P(A \text{ and } B)$: the first die is even, so for an even sum the second must be ____. That gives ____ pairs out of 36.
> - Product $P(A) \times P(B) = $ ____
> - Verdict: ____

> [!check]- Answer & Why  
> $P(B) = 1/2$. The second die must be even, giving $3 \times 3 = 9$ pairs, so $P(A \text{ and } B) = 1/4$. The product is $1/2 \times 1/2 = 1/4$. **Independent.**
>
> *Why:* whether the first die is even or odd, exactly half the second-die faces make the sum even.

> [!question] Faded Step 2  
> Change only $A$, to "**product** is even" (the two dice multiplied). Do the whole test yourself.

> [!check]- Answer & Why  
> The product is odd only when both dice are odd (9 pairs), so $P(A) = 27/36 = 3/4$. If the first die is even, the product is certainly even, so $P(A \mid B) = 1$. Since $1 \ne 3/4$, they are **dependent**.
>
> *Why:* one even factor settles the matter, so learning $B$ tells you everything about $A$.

---

### First-Principles Mechanism & Misconceptions

#### Why the test works

Picture the unit square. Split its width into "$B$" and "not $B$". Inside each column, shade the fraction where $A$ happens.

- **Independent:** the shading in the $B$ column reaches the same height as the shading across the whole square. The overlap is then a plain rectangle of width $P(B)$ and height $P(A)$.
- **Dependent:** the $B$ column is shaded higher or lower than the overall share.

The product test also treats $A$ and $B$ identically. So if both have positive probability and $P(A \mid B) = P(A)$, then $P(B \mid A) = P(B)$ too.

This does **not** say $P(A \mid B) = P(B \mid A)$. Each direction returns to its own starting value, and those two values can differ.

#### Misconception 1: "They can't both happen, so they're independent"

**Predict:** One fair die. $A$ = "roll is even", $B$ = "roll is odd". The two share no outcome. Independent?

**Refute:** $P(A) = 1/2$, but $P(A \mid B) = 0$. Learning $B$ changes the chance of $A$ as much as it possibly can here.

**Repair:** **Mutually exclusive** means the events never happen together: $P(A \text{ and } B) = 0$. **Independent** means the overlap has one particular size: $P(A) \times P(B)$. If both events have positive probability, that product is above zero, so exclusive events must be dependent.

*Boundary:* if one event has probability 0, both sides of the product test are 0. Such a pair can be exclusive and pass the test.

#### Misconception 2: "The descriptions are unrelated, so the events are independent"

**Predict:** Pick one of 40 students, each equally likely. Is "takes the bus" independent of "wears glasses"?

|  | Bus | No bus | Total |
| --- | --- | --- | --- |
| Glasses | 12 | 4 | 16 |
| No glasses | 8 | 16 | 24 |
| Total | 20 | 20 | 40 |

**Refute:** $P(\text{bus}) = 20/40 = 0.50$, but $P(\text{bus} \mid \text{glasses}) = 12/16 = 0.75$. In this group, they are dependent.

**Repair:** words and stories can suggest an assumption, but the counts or weights decide whether it holds in the model. Dependence also does not say that glasses *cause* bus riding. It only says that knowing one changes the share of the other.

#### Boundary: simulated counts are not proof

This script estimates the two dice comparisons:

```python
import random

random.seed(2026)
N = 36000
count_B = count_A = count_AB = count_C = count_CB = 0

for trial in range(N):
    d1 = random.randint(1, 6)
    d2 = random.randint(1, 6)
    B = (d1 == 3)
    A = (d1 + d2 == 7)
    C = (d1 + d2 == 6)
    if B:
        count_B += 1
    if A:
        count_A += 1
    if C:
        count_C += 1
    if A and B:
        count_AB += 1
    if C and B:
        count_CB += 1

print("sum 7:", count_A / N, "given first=3:", count_AB / count_B)
print("sum 6:", count_C / N, "given first=3:", count_CB / count_B)
```

Expect the two sum-7 numbers to be close to each other, both near $0.167$. Expect the sum-6 numbers to sit apart, near $0.139$ and $0.167$. Run it, then change the seed and watch the digits move.

Two limits apply:

1. **The script builds in the dice assumption.** It draws `d2` without looking at `d1`. It cannot tell you whether two physical dice behave that way.
2. **A small gap proves nothing exact.** Independent events usually show a small nonzero gap by chance, and slightly dependent events can show an equally small one.

For the second limit, imagine 1,000 equally likely tickets: 500 have property $A$, 500 have property $B$, and 251 have both. Then $P(A \mid B) = 0.502$ while $P(A) = 0.5$. The events are **dependent**, but a simulation of 1,000 draws typically wobbles by more than that gap.

#### How to defend an independence claim

1. **Name the model:** the outcomes and their weights.
2. **Compute both sides** of the test exactly, if the model allows it.
3. **State the scope:** "independent in this model". If you only have samples, say "the counts show little or no gap", and say what you are assuming.

---

### Contrasting Cases

All four cases use one six-sided die and $A$ = "roll is even". The loaded die has weight $2/7$ on face 6 and $1/7$ on each other face.

| Case | $B$ | $P(A)$ | $P(A \mid B)$ | $P(A \text{ and } B)$ | $P(A) \times P(B)$ | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| Fair die | more than 4 | $1/2$ | $1/2$ | $1/6$ | $1/6$ | Independent |
| Fair die | more than 3 | $1/2$ | $2/3$ | $1/3$ | $1/4$ | Dependent, overlapping |
| Fair die | roll is odd | $1/2$ | $0$ | $0$ | $1/4$ | Dependent, exclusive |
| Loaded die | more than 4 | $4/7$ | $2/3$ | $2/7 = 14/49$ | $12/49$ | Dependent |

- **Rows 1 and 2:** moving the cutoff by one face destroys independence.
- **Row 3:** this is the non-example. Exclusive events sit at an extreme of dependence.
- **Rows 1 and 4:** the event descriptions are identical and only the weights differ. Independence belongs to **events inside a model**, not to the sentences describing them.

```mermaid
flowchart TD
    M["Write the model: outcomes and weights"] --> K["Find P(A), P(B), P(A and B)"]
    K --> T{"Is P(A and B) exactly P(A) × P(B)?"}
    T -->|Yes| I["Independent in this model"]
    T -->|No| D{"Is P(A and B) zero?"}
    D -->|Yes| X["Dependent and exclusive"]
    D -->|No| O["Dependent and overlapping"]
```

---

### Exit Check (Unassisted Production)

Close the sections above. Write each answer before opening its key.

> [!question] 1. Mechanism recall  
> Starting from the multiplication rule, show why independence gives the product test. Which form of the definition cannot be used when $P(B) = 0$, and why?

> [!check]- Answer & Why  
> $P(A \text{ and } B) = P(B) \times P(A \mid B)$. Independence says $P(A \mid B) = P(A)$, so substituting gives $P(A) \times P(B)$.
>
> The conditional form cannot be used when $P(B) = 0$: filtering to $B$ leaves nothing to take a share of. The product form is still defined and reads $0 = 0$.

> [!question] 2. Discrimination  
> Two fair dice. Classify each pair as independent, dependent and exclusive, or dependent and overlapping.
>
> - (a) "doubles" (both dice match) and "sum is 7"
> - (b) "doubles" and "sum is 8"
> - (c) "doubles" and "first die is 5"

> [!check]- Answer & Why
>
> - **(a) Dependent and exclusive.** Doubles always give an even sum, so the overlap is 0, while the product is $1/6 \times 1/6 > 0$.
> - **(b) Dependent and overlapping.** Sum 8 has 5 pairs and only (4,4) is a double. $1/36 = 6/216$, but $(6/36) \times (5/36) = 5/216$. Close is not equal.
> - **(c) Independent.** Only (5,5) is in both, and $1/36 = 1/6 \times 1/6$. Every first-die value has exactly one matching partner.

> [!question] 3. Build your own  
> Using one fair die, invent an exclusive-yet-dependent pair other than even and odd. Prove both properties with numbers.

> [!check]- Answer & Why  
> One example: $A$ = "roll is 1", $B$ = "roll is 6". No face is both, so $P(A \text{ and } B) = 0$, which makes them exclusive. But $P(A) \times P(B) = 1/36 \ne 0$, which makes them dependent.
>
> Any answer works if the events share no face **and** each contains at least one face. An empty event would pass the product test.

> [!question] 4. Novel transfer: an exact test  
> You pick one of 500 recorded orders, each equally likely. 100 were late, 150 were express, and 30 were both.
>
> - (a) Is "late" independent of "express"?
> - (b) One more order, late and express, is added. Test again.
> - (c) Does (a) show that lateness and express shipping are independent for future orders?

> [!check]- Answer & Why
>
> - **(a) Independent.** $P(\text{late} \mid \text{express}) = 30/150 = 0.2$ and $P(\text{late}) = 100/500 = 0.2$.
> - **(b) Dependent.** $31/151 \approx 0.2053$, while $101/501 \approx 0.2016$. The exact test asks for equality, and one record broke it. The dependence is very weak, but it is not zero.
> - **(c) No.** It is exact only for the model "pick one of these 500 records". Extending it to future orders is a new assumption that needs its own defense.

> [!question] 5. Reading simulated counts  
> In 1,000 simulated trials from a model you cannot inspect, $A$ occurred 300 times, $B$ 400 times, and both 128 times. What can you conclude?

> [!check]- Answer & Why  
> The estimated $P(A)$ is $0.30$ and the estimated $P(A \mid B)$ is $128/400 = 0.32$. The observed gap is small. This could come from independent events plus random wobble, or from a mild real dependence. These counts alone **cannot prove** either one.
>
> More trials would narrow the wobble, but exact proof needs the model's weights.

> [!question] 6. Spiral link: NOT and OR  
> $P(A) = 0.2$ and $P(B) = 0.3$. Find $P(A \text{ or } B)$ and $P(\text{neither})$ if the events are (a) independent and (b) mutually exclusive.

> [!check]- Answer & Why  
> Use overlap correction, $P(A \text{ or } B) = P(A) + P(B) - P(A \text{ and } B)$, then take the complement.
>
> - **(a)** The overlap is $0.2 \times 0.3 = 0.06$, so $P(A \text{ or } B) = 0.44$ and $P(\text{neither}) = 0.56$.
> - **(b)** The overlap is $0$, so $P(A \text{ or } B) = 0.50$ and $P(\text{neither}) = 0.50$.
>
> The individual probabilities do not fix the overlap. The relationship between the events does.

---

### Retention Anchors

**Primitives**

- Independent: $P(A \mid B) = P(A)$, meaning the filter leaves the share unchanged.
- Product test: $P(A \text{ and } B) = P(A) \times P(B)$.
- Mutually exclusive: $P(A \text{ and } B) = 0$.

**Causal edges**

- Same share of $A$ inside $B$ as overall → the overlap equals the product.
- Exclusive, with both probabilities positive → learning one rules out the other → dependent.
- Change the weights → independence may appear or vanish.
- Finite samples wobble → near-equality is evidence to weigh, not proof.

**Refuted**

- ✗ "Exclusive means independent."
- ✗ "Unrelated-sounding means independent."
- ✗ "Linked-sounding means dependent."
- ✗ "The simulated numbers nearly match, so independence is proven."

## Many Independent Trials and 'At Least One'

## Many Independent Trials and 'At Least One'

### Advance Organizer

**Goal.** For a set of repeated trials, you will find three things by hand: the probability that the event **never** happens, that it happens **at least once**, and that one **particular sequence** of results occurs. You will also defend the assumption that makes the multiplication legal.

**Running example.** A program sends 50 **requests** (messages asking another computer, the **server**, for something). Each request **fails** (gets no successful answer) with probability 0.02. What is the chance that at least one of the 50 fails?

**Refreshers**

- **Powers:** $0.98^3$ means $0.98 \times 0.98 \times 0.98$.
- **Birthday experiment:** you found "at least one match" by computing "no match" and subtracting from 1.
- **Independence:** A and B are independent when learning that B happened leaves the chance of A unchanged, $P(A \mid B) = P(A)$.

**Use this procedure when** you have a fixed number of trials and you can defend that earlier results do not change the chances for later ones.

> [!question] Entry Prediction  
> Commit to an answer before reading on.
>
> 1. Since $50 \times 0.02 = 1$, is at least one failure among the 50 requests certain?
> 2. A fair coin is flipped six times. Which exact sequence is more likely: HHHHHH or HTHTTH?

> [!check]- Answer & Why
>
> 1. **No.** The probability is about 0.64. All 50 requests can succeed, and that happens about 36% of the time. Multiplying $50 \times 0.02$ counts some batches more than once.
> 2. **They are equally likely**, each $1/64$. HTHTTH *looks* more typical because it resembles the large group of mixed sequences, but it is only one member of that group.

### Conceptual Why + Worked Example

#### Start with only two requests

Picture 10,000 pairs of requests that split exactly in these proportions. The first request fails in 2% of pairs. Assume the first result tells you nothing about the second, so the second fails in 2% of **each** group.

```mermaid
flowchart TD
    A["10,000 pairs of requests"]
    A -->|"1st fails: 0.02"| B["200 pairs"]
    A -->|"1st succeeds: 0.98"| C["9,800 pairs"]
    B -->|"2nd fails: 0.02"| D["4 pairs: both fail"]
    B -->|"2nd succeeds: 0.98"| E["196 pairs: only 1st fails"]
    C -->|"2nd fails: 0.02"| F["196 pairs: only 2nd fails"]
    C -->|"2nd succeeds: 0.98"| G["9,604 pairs: neither fails"]
```

Read the bottom row:

- **Neither fails:** 9,604 pairs. This is 98% of 98%, so $0.98 \times 0.98 = 0.9604$.
- **At least one fails:** $10{,}000 - 9{,}604 = 396$ pairs, so the probability is 0.0396.
- **The shortcut $2 \times 0.02$** gives 0.04, or 400 pairs. It counts the 4 "both fail" pairs twice: once for the first request and once for the second.

#### Why multiplying works for more trials

Let $S_1, S_2, S_3$ mean "request 1, 2, 3 succeeds". The multiplication rule for joint events always says:

$$
P(S_1 \text{ and } S_2 \text{ and } S_3) = P(S_1) \times P(S_2 \mid S_1) \times P(S_3 \mid S_1 \text{ and } S_2)
$$

**Independent trials** means that knowing any combination of earlier results leaves the chance for the next one unchanged. Every conditional factor then becomes plain 0.98:

$$
P(\text{all three succeed}) = 0.98 \times 0.98 \times 0.98 = 0.98^3
$$

In the birthday experiment the factors kept changing, because each new person had fewer unused birthdays available. Here the factor stays the same.

#### Worked example: all 50 requests

**Step 0. State the assumption.** Every request fails with probability 0.02, whatever happened to the others.  
*Why:* steps 3 and 5 are only valid if this holds.

**Step 1. Turn the question around.** "At least one fails" covers exactly 1 failure, exactly 2, and so on up to 50. Its complement, "none fail", is a single case.  
*Why:* one case is much easier to compute than fifty.

**Step 2. Find the chance one request succeeds.** $1 - 0.02 = 0.98$.  
*Why:* "none fail" means "every request succeeds".

**Step 3. Multiply across the 50 trials.**

$$
P(\text{none fail}) = 0.98^{50} \approx 0.3642
$$

*Why:* independence gives the same factor 50 times.

**Step 4. Subtract from 1.**

$$
P(\text{at least one fails}) = 1 - 0.3642 = 0.6358
$$

*Why:* "none" and "at least one" do not overlap, and together they cover every batch.

**Step 5. Price one specific sequence:** only request 3 fails.

$$
0.98 \times 0.98 \times 0.02 \times \underbrace{0.98 \times \cdots \times 0.98}_{47 \text{ factors}} = 0.02 \times 0.98^{49} \approx 0.0074
$$

*Why:* each position contributes the probability of the result named for that position.

"Exactly one failure, **anywhere**" is a different event. It contains 50 such sequences that cannot happen together, so add them: $50 \times 0.02 \times 0.98^{49} \approx 0.3716$.

#### The general pattern

With $n$ independent trials, each having probability $p$ of the event:

| Question | Calculation |
| --- | --- |
| It never happens | $(1-p)^n$ |
| It happens at least once | $1-(1-p)^n$ |
| One specific sequence with the event in $k$ named positions | $p^k (1-p)^{n-k}$ |

#### Why $n \times p$ fails

| $n$ (with $p = 0.02$) | $n \times p$ | $1 - 0.98^n$ |
| --- | --- | --- |
| 1 | 0.02 | 0.0200 |
| 5 | 0.10 | 0.0961 |
| 50 | 1.00 | 0.6358 |
| 100 | 2.00 | 0.8674 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 320" width="520" style="max-width:100%;height:auto" role="img" aria-label="At least one failure compared with n times p (svg_diagram)" font-size="12" font-family="sans-serif">  
<title>At least one failure compared with n times p (svg_diagram)</title>  
<path d="M60 30 V270 H480" fill="none" stroke="currentColor" stroke-width="1.5" />  
<path d="M60 70 H480" fill="none" stroke="currentColor" stroke-width="1" stroke-dasharray="5 4" />  
<path d="M60 270 L312 30" fill="none" stroke="`#ea580c`" stroke-width="2.5" />  
<polyline points="60,270 102,233.4 144,203.5 186,179.1 228,159.1 270,142.8 312,129.5 375,114 480,96.5" fill="none" stroke="`#3b82f6`" stroke-width="2.5" />  
<circle cx="270" cy="70" r="4" fill="`#ea580c`" />  
<circle cx="270" cy="142.8" r="4" fill="`#3b82f6`" />  
<g fill="currentColor">  
<text x="50" y="274" text-anchor="end">0</text>  
<text x="50" y="174" text-anchor="end">0.5</text>  
<text x="50" y="74" text-anchor="end">1.0</text>  
<text x="60" y="288" text-anchor="middle">0</text>  
<text x="165" y="288" text-anchor="middle">25</text>  
<text x="270" y="288" text-anchor="middle">50</text>  
<text x="375" y="288" text-anchor="middle">75</text>  
<text x="480" y="288" text-anchor="middle">100</text>  
<text x="270" y="310" text-anchor="middle">number of requests n</text>  
<text x="18" y="150" text-anchor="middle" transform="rotate(-90 18 150)">value</text>  
<text x="480" y="62" text-anchor="end">1 = certain</text>  
<text x="320" y="36">n × p</text>  
<text x="278" y="86">1.00</text>  
<text x="276" y="161">0.64</text>  
<text x="350" y="142">1 − 0.98ⁿ</text>  
</g>  
</svg>

The straight line passes 1, which no probability can do. The true curve climbs more slowly and stays below 1. The value $n \times p$ is a ceiling on the answer, not the answer. It is close only when it is small.

#### Why HHHHHH is not special

Six flips give $2^6 = 64$ equally likely sequences. HHHHHH is one of them, and so is HTHTTH. Each has probability $(1/2)^6 = 1/64$.

The event "3 heads and 3 tails in **any** order" contains $\binom{6}{3} = 20$ sequences, so its probability is $20/64$. A large group being likely does not make any one member more likely.

#### Check the arithmetic by simulation

```python
import random

P_FAIL = 0.02
N_REQUESTS = 50
N_BATCHES = 100_000

def one_batch():
    failures = 0
    for request in range(N_REQUESTS):
        if random.random() < P_FAIL:
            failures = failures + 1
    return failures

random.seed(7)
none_failed = 0
for batch in range(N_BATCHES):
    if one_batch() == 0:
        none_failed = none_failed + 1

print("P(none), simulated:        ", none_failed / N_BATCHES)
print("P(at least one), simulated:", (N_BATCHES - none_failed) / N_BATCHES)
print("P(none), by multiplying:   ", round(0.98 ** 50, 5))
```

Output:

```text
P(none), simulated:         0.36283
P(at least one), simulated: 0.63717
P(none), by multiplying:    0.36417
```

The relative frequency lands close to the calculation, as in your long-run flip and roll experiments. Note what this does **not** show. The script never lets one draw depend on an earlier result, so independence is built in. It checks your arithmetic, not whether a real server behaves this way.

### Faded Example

A program uploads 20 files. Each upload fails with probability 0.05.

> [!question] Fill the blanks  
> **Step 0.** Assumption: each upload fails with probability 0.05, ______.
>
> **Step 1.** $P(\text{one upload succeeds}) =$ ______
>
> **Step 2.** $P(\text{none of the 20 fail}) =$ ______ $\approx$ ______
>
> **Step 3.** $P(\text{at least one fails}) =$ ______ $\approx$ ______
>
> **Step 4.** $P(\text{only the first upload fails}) =$ ______ $\approx$ ______
>
> **Step 5.** Why is $20 \times 0.05$ not the answer to step 3?

> [!check]- Answer & Why  
> **Step 0.** "whatever happened to the other uploads." Without this, the later factors could differ from the first.
>
> **Step 1.** $1 - 0.05 = 0.95$. Success is the complement of failure.
>
> **Step 2.** $0.95^{20} \approx 0.3585$. "None fail" means 20 successes in a row, one factor each.
>
> **Step 3.** $1 - 0.3585 = 0.6415$. "At least one" is the complement of "none".
>
> **Step 4.** $0.05 \times 0.95^{19} \approx 0.0189$. There is one failure factor and 19 success factors.
>
> **Step 5.** It equals 1, which would mean certainty, yet all 20 succeed about 36% of the time. Adding counts batches with several failures several times.

### Boundary Conditions & Failure Modes

#### When one failure raises the chance of the next

Two common causes of this:

- A **retry** (resending a failed request right away) often reaches a server that is still in trouble.
- An **outage** (a stretch of time when the server is down) makes neighboring requests fail together.

Consider a made-up model where only the previous result matters:

- The first request fails with probability 0.02.
- After a failure, the next request fails with probability 0.50.
- After a success, the next request fails with probability $1/98$.

Each request still fails 2% of the time overall: $0.02 \times 0.50 + 0.98 \times \tfrac{1}{98} = 0.02$. Yet the pairs look very different:

| Out of 10,000 pairs | Independent | Failures clump |
| --- | --- | --- |
| Both fail | 4 | 100 |
| Exactly one fails | 392 | 200 |
| Neither fails | 9,604 | 9,700 |

"Both fail" is now 25 times as likely. For 50 requests, the multiplication rule still works if you use the correct conditional factors:

$$
P(\text{none fail}) = 0.98 \times \left(\tfrac{97}{98}\right)^{49} \approx 0.593
$$

So "at least one fails" drops from 0.636 to about **0.407**. Failures are packed into fewer batches. Knowing the 2% rate alone is not enough to answer the question.

#### Test the assumption with a log

A **log** is a recorded history of what happened. Here are 10,000 recorded pairs of back-to-back requests.

|  | Next failed | Next succeeded | Total |
| --- | --- | --- | --- |
| Previous failed | 90 | 110 | 200 |
| Previous succeeded | 110 | 9,690 | 9,800 |
| Total | 200 | 9,800 | 10,000 |

> [!question] Can you defend independence here?

> [!check]- Answer & Why  
> **No.** After a failure, the next request failed $90/200 = 45\%$ of the time. After a success, it failed $110/9{,}800 \approx 1.1\%$ of the time. The previous result changes the chance greatly.
>
> Real data rarely gives exactly equal shares, and a small gap can be chance. This gap is very large. Similar shares would *support* independence but would not prove it, since this table only compares neighboring requests.

#### Other limits

| Situation | What to do |
| --- | --- |
| Independent trials with different probabilities | Multiply each trial's own factor. A single power no longer works. |
| Drawing without replacement | Update each factor using what has already been removed. |
| Failures that affect later trials | Use conditional probabilities. Do not use $(1-p)^n$. |

To defend independence, say what could connect the trials (same server, same network, retries), what the records show, and what would make you withdraw the assumption.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> A nightly job sends 12 emails. Each one bounces (is returned undelivered) with probability 0.1. Treat the emails as independent.
>
> 1. Find $P(\text{no bounces})$.
> 2. Find $P(\text{at least one bounce})$.
> 3. Find the probability that the first two bounce and the other ten are delivered.
> 4. A colleague says the answer to part 2 is $12 \times 0.1$. Give one reason this must be wrong.
> 5. Defend the independence assumption, and name one event that would break it.

> [!check]- Answer & Why
>
> 1. $0.9^{12} \approx 0.2824$. All 12 must be delivered, each with probability 0.9.
> 2. $1 - 0.2824 = 0.7176$. This is the complement of "no bounces".
> 3. $0.1^2 \times 0.9^{10} \approx 0.0035$. The sequence names a result for every position. It is not "exactly two bounces anywhere".
> 4. $12 \times 0.1 = 1.2$, and a probability cannot exceed 1. It counts nights with several bounces more than once.
> 5. A reasonable defense: the emails go to unrelated addresses on unrelated mail systems, so one bounce says little about another. It would break if the sending service were blocked, or if many addresses shared one mail server that went down. Records of past sends should be checked too.

> [!question] Transfer: a new situation  
> A box holds 10 cables, and 2 are faulty. You test 3, one after another, **without** putting any back. All selections are equally likely.
>
> 1. Before testing, each draw on its own has a 0.2 chance of being faulty. May you compute $P(\text{no faulty cable})$ as $0.8^3$?
> 2. Find $P(\text{at least one faulty cable})$.
> 3. Find the probability of the sequence faulty, good, good.

> [!check]- Answer & Why
>
> 1. **No.** The draws are not independent. Removing a good cable changes the mix left in the box. $0.8^3 = 0.512$ would apply if you put each cable back and mixed the box.
> 2. $P(\text{none faulty}) = \frac{8}{10} \times \frac{7}{9} \times \frac{6}{8} = \frac{7}{15}$, so $P(\text{at least one}) = \frac{8}{15} \approx 0.533$. The complement method still works; only the factors change.
> 3. $\frac{2}{10} \times \frac{8}{9} \times \frac{7}{8} = \frac{7}{45} \approx 0.156$. Each factor is conditional on the earlier draws.

### Retention Anchors

**Decision triggers**

- "At least one" → compute "none", then subtract from 1.
- "This exact sequence" → multiply one factor per position, in order.
- "Any order" → count the qualifying sequences and add their probabilities.
- Before raising anything to a power → check for **same probability** and **independent trials**.

**Invariants**

- $P(\text{at least one}) + P(\text{none}) = 1$.
- Every probability lies from 0 to 1.

**Error traps**

| Trap | Correction |
| --- | --- |
| At least one $= n \times p$ | It is $1-(1-p)^n$ for independent trials with the same $p$. |
| At least one $= 1 - p^n$ | That is "not **all** trials have the event". |
| A patterned sequence is less likely | All exact sequences of fair flips of the same length are equally likely. |
| Same overall failure rate means same answer | Dependence between trials can change it greatly. |
| A matching simulation proves independence | A simulation only reflects the assumptions written into it. |

## Shared Causes: Independent Inside, Dependent Overall

## Shared Causes: Independent Inside, Dependent Overall

### Advance Organizer

**Where this fits.** You can test independence with $P(A \text{ and } B) = P(A)\times P(B)$, and you can multiply across independent trials. This unit shows one common way that assumption fails, even when two things never touch each other.

**Refreshers**

- **Total probability:** an overall probability is the average of the group probabilities, each weighted by its group's share.
- **At least one:** for $n$ independent trials with the same probability $p$, $P(\text{at least one}) = 1-(1-p)^n$.

**Words used here**

- A **replica** is a second copy of a server (a computer that provides a service), kept so the service survives if one copy dies.
- A **rack** is the metal frame holding the computers, often with one shared electricity supply.
- A **redundant** part is a spare that does the same job as another.

**The problem it solves.** You buy two replicas so that both rarely fail together. How rarely is "rarely"?

### Entry Prediction

> [!question] Commit before reading on  
> Replicas A and B sit in one rack. Each one fails on 14% of days. Neither can affect the other. They share a power supply that is unstable on some days.
>
> On what percentage of days do **both** fail?
>
> (a) about 2% (b) about 5% (c) about 14%

> [!check]- Answer & Why  
> **(b), about 5%**, for the rack modeled below. The tempting answer is (a), from $0.14 \times 0.14 = 0.0196$.
>
> That product assumes that news about A tells you nothing about B. Here it does: A failing is a clue that the power is unstable today, which puts B at risk too. The 14% figures alone cannot give you the answer. You need to know what links the two.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete rack

One trial is one day. These are made-up teaching numbers:

| Power today | Share of days | Chance A fails | Chance B fails |
| --- | --- | --- | --- |
| **Fault** (unstable), called $F$ | 0.20 | 0.50 | 0.50 |
| **Normal**, called not $F$ | 0.80 | 0.05 | 0.05 |

Once the power state is set, A and B each get their own separate stroke of luck. Nothing passes from A to B.

```mermaid
flowchart TD
    F["Power state today<br/>fault 0.20, normal 0.80"]
    A["Does replica A fail?"]
    B["Does replica B fail?"]
    F -->|"sets A's chance"| A
    F -->|"sets B's chance"| B
```

There is no arrow between A and B. The power state is a **common cause**: one condition that changes the chances of both events.

#### Step 2: Simulate it

Save this as `rack.py` and run it.

```python
import random

def one_day():
    fault = random.random() < 0.20          # shared by both replicas
    p = 0.50 if fault else 0.05
    a = random.random() < p                 # A gets its own draw
    b = random.random() < p                 # B gets its own draw
    return fault, a, b

random.seed(1)
N = 1_000_000
n_a = n_b = n_both = 0
n_fault = a_fault = b_fault = both_fault = 0

for day in range(N):
    fault, a, b = one_day()
    n_a += a
    n_b += b
    n_both += a and b
    if fault:
        n_fault += 1
        a_fault += a
        b_fault += b
        both_fault += a and b

print("P(A)            ", n_a / N)
print("P(B)            ", n_b / N)
print("P(both)         ", n_both / N)
print("P(A) x P(B)     ", (n_a / N) * (n_b / N))
print("fault days: both", both_fault / n_fault)
print("fault days: AxB ", (a_fault / n_fault) * (b_fault / n_fault))
```

In Python, `True` counts as 1 and `False` as 0 when added, so `n_a += a` counts A's failures. The output:

```plaintext
P(A)             0.139668
P(B)             0.140119
P(both)          0.051727
P(A) x P(B)      0.019570140491999996
fault days: both 0.24837068074331917
fault days: AxB  0.24890966534296236
```

Look at the two pairs. Over **all days**, "both" is far from the product. Over **fault days only**, "both" matches the product closely.

#### Step 3: Worked Example by counting

Take 10,000 days that split exactly as the model says.

**1. Split by the cause.** This comes first because each replica's chance is only known once the power state is known. So there are 2,000 fault days and 8,000 normal days.

**2. Multiply inside each group.** Within one power state, A's luck and B's luck are separate, so the product rule is justified *there*.

- Fault days: $2000 \times 0.5 \times 0.5 = 500$ days with both failing.
- Normal days: $8000 \times 0.05 \times 0.05 = 20$ days with both failing.

**3. Fill in the rest of each group.**

| Group | Both fail | Only A | Only B | Neither | Total |
| --- | --- | --- | --- | --- | --- |
| Fault | 500 | 500 | 500 | 500 | 2,000 |
| Normal | 20 | 380 | 380 | 7,220 | 8,000 |
| **All days** | **520** | **880** | **880** | **7,720** | **10,000** |

**4. Add across groups.** The groups do not overlap and cover every day.

$$
P(A \text{ and } B) = \frac{520}{10000} = 0.052
$$

**5. Compare with the shortcut.** $P(A) = P(B) = 1400/10000 = 0.14$, so the shortcut gives $0.14^2 = 0.0196$. The true value is about **2.7 times larger**.

**6. Name the link.** A and B are linked through the shared power state.

$$
P(B \mid A) = \frac{520}{1400} \approx 0.37 \qquad \text{but} \qquad P(B) = 0.14
$$

Learning that A failed raises the chance that B failed. So A and B are **not independent**.

#### Step 4: Picture it (svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 470 275" width="100%" role="img" aria-label="Two unit squares, one for normal days and one for fault days (svg_diagram)">  
<text x="20" y="18" font-size="13" fill="currentColor">Normal days (80%)</text>  
<text x="250" y="18" font-size="13" fill="currentColor">Fault days (20%)</text>  
<rect x="20" y="28" width="200" height="200" fill="none" stroke="currentColor" />  
<rect x="20" y="28" width="10" height="200" fill="`#3b82f6`" fill-opacity="0.45" />  
<rect x="20" y="218" width="200" height="10" fill="`#f59e0b`" fill-opacity="0.55" />  
<rect x="250" y="28" width="200" height="200" fill="none" stroke="currentColor" />  
<rect x="250" y="28" width="100" height="200" fill="`#3b82f6`" fill-opacity="0.35" />  
<rect x="250" y="128" width="200" height="100" fill="`#f59e0b`" fill-opacity="0.45" />  
<text x="20" y="247" font-size="12" fill="currentColor">corner = 0.05 × 0.05</text>  
<text x="250" y="247" font-size="12" fill="currentColor">corner = 0.50 × 0.50</text>  
<text x="20" y="266" font-size="12" fill="currentColor">Blue (left strip): A fails. Orange (bottom strip): B fails.</text>  
</svg>

In each square, A is one straight vertical cut and B is one straight horizontal cut. The corner where they overlap is width × height. That is independence **inside one condition**. The all-days answer averages the two corner areas, weighted 0.80 and 0.20.

#### Step 5: The general rule

**Conditional independence given a cause** means that once you know the state of the cause, A and B are independent. Here it must hold in both states:

$$
P(A \text{ and } B \mid F) = P(A \mid F)\times P(B \mid F)
$$

$$
P(A \text{ and } B \mid \text{not } F) = P(A \mid \text{not } F)\times P(B \mid \text{not } F)
$$

When you do not know the state, combine them by total probability:

$$
P(A \text{ and } B) = P(F)\,P(A\mid F)\,P(B\mid F) \;+\; P(\text{not }F)\,P(A\mid \text{not }F)\,P(B\mid \text{not }F)
$$

The order is: **multiply inside each condition, then average.** The shortcut does the reverse: it averages first, then multiplies.

**Dependence created by mixing conditions** is the gap between those two orders. Pooling unlike days together produces a link that is absent within either kind of day.

### Faded Example

> [!question] Two network links in one trench  
> Two backup internet cables, A and B, run through the same street trench. Digging happens near the trench on 5% of days. On a digging day, each cable is cut with probability 0.40. Otherwise each fails with probability 0.02. Within each kind of day, they fail independently.
>
> **Step 1 (done).** The common cause is digging. Split the days: 0.05 and 0.95.
>
> **Step 2 (done).** $P(A) = 0.05\times0.40 + 0.95\times0.02 = 0.039$, and the same for B.
>
> **Step 3 (yours).** Find $P(\text{both fail})$.
>
> **Step 4 (yours).** Compare it with the shortcut and name the linking mechanism.

> [!check]- Answer & Why  
> **Step 3.** $0.05\times0.40^2 + 0.95\times0.02^2 = 0.008 + 0.00038 = 0.00838$. You multiply inside each kind of day because only there are the two cables unrelated.
>
> **Step 4.** The shortcut gives $0.039^2 = 0.001521$. The true value is about **5.5 times larger**. The link is shared exposure to digging: one cut cable is a clue that digging is happening, which endangers the other.

### First-Principles Mechanism & Misconceptions

#### Why a link appears

The chain has three links:

1. A fails.
2. That is evidence about the cause. By Bayes' rule, $P(F \mid A) = \dfrac{0.20\times0.50}{0.14} \approx 0.71$, up from 0.20.
3. A fault day is dangerous for B, so B's failure becomes more likely.

Information travels from A back to the cause and then to B. **Dependence does not require one event to physically affect the other.**

#### Misconception 1: "Redundant parts fail independently, so P(both) = p²"

> [!question] Predict  
> A team adds a third replica to the same rack. They claim all three fail together with probability $0.14^3$. Is that too high, too low, or right?

> [!check]- Refute & Repair  
> **Too low, by about 9 times.**
>
> - Claim: $0.14^3 \approx 0.0027$.
> - Repair: $0.20\times0.5^3 + 0.80\times0.05^3 = 0.025 + 0.0001 = 0.0251$.
>
> A spare protects only against causes it does not share. Nearly all of the triple failures come from fault days, and every replica is exposed to those.

#### Misconception 2: "Independent within each condition, so independent overall"

> [!question] Predict  
> A and B pass the product test on fault days and on normal days. Must they pass it on all days together?

> [!check]- Refute & Repair  
> **No.** The rack is a counterexample. It passes in both groups ($500/2000 = 0.5^2$ and $20/8000 = 0.05^2$), yet overall $0.052 \neq 0.0196$.
>
> **Repair:** write down *which condition* your independence claim assumes. "Independent given the power state" and "independent" are different claims.

#### When does mixing create dependence?

Let $c = P(F)$. Let $a_1, a_0$ be A's failure chances with and without the fault, and $b_1, b_0$ the same for B. When A and B are independent within each state:

$$
P(A \text{ and } B) - P(A)\,P(B) = c\,(1-c)\,(a_1-a_0)\,(b_1-b_0)
$$

For the rack: $0.2\times0.8\times0.45\times0.45 = 0.0324 = 0.052 - 0.0196$.

> [!note]- Why this formula holds  
> Write $a_1 = a_0 + d$ and $b_1 = b_0 + e$.
>
> - $P(A \text{ and } B) = a_0b_0 + c\,(a_0e + b_0d + de)$
> - $P(A)P(B) = (a_0+cd)(b_0+ce) = a_0b_0 + c\,(a_0e+b_0d) + c^2de$
>
> Subtracting leaves $c\,de - c^2de = c(1-c)\,de$.

This tells you the boundaries:

- **No link** if the state never varies ($c = 0$ or $c = 1$).
- **No link** if the cause leaves either A's chance or B's chance unchanged.
- **Positive link** if the cause pushes both chances the same way.
- **Negative link** if it pushes them in opposite directions.

#### When this model breaks

The calculation of 0.052 is only as good as the claim that power is the **only** link. It breaks if:

- a shared cooling fan or a bad software update also hits both replicas, or
- A's failure sends its work to B and overloads it. That is direct influence, not a common cause.

### Contrasting Cases

| Setup | What links A and B? | $P(A \text{ and } B)$ compared with $P(A)P(B)$ |
| --- | --- | --- |
| **Shared feed** (our rack) | Power state raises both chances | Larger: 0.052 vs 0.0196 |
| **Separate feeds**, each faulting on its own with chance 0.20 | **Non-example:** no common cause | Equal: both 0.0196 |
| **Hot corner** that raises only A's failure chance | **Non-example:** the condition changes only one | Equal |
| **Traffic switch** (below) | One condition raises one chance and lowers the other | Smaller |

**The traffic switch.** Each day, one of two machines is picked with equal chance to be busy, and the other is idle. A busy machine fails with probability 0.20 and an idle one with 0.02. Failures are independent once you know who is busy.

- $P(A) = P(B) = 0.5\times0.20 + 0.5\times0.02 = 0.11$
- $P(\text{both}) = 0.5\times(0.20\times0.02) + 0.5\times(0.02\times0.20) = 0.004$
- Shortcut: $0.11^2 = 0.0121$

Here A failing suggests A was busy, so B was probably idle and safe.

### Exit Check (Unassisted Production)

Write each answer before opening its key.

> [!question] 1. Mechanism recall  
> In two or three sentences, explain how A and B can be dependent although neither affects the other.

> [!check]- Answer & Why  
> A shared cause changes both chances. Seeing A fail is evidence about the state of that cause, which changes the chance that B fails. Within a known state the clue adds nothing, because you already know the state.
>
> A complete answer names the cause, the evidence step, and the effect on B.

> [!question] 2. Discrimination  
> For which can you use $P(A)\times P(B)$ directly, assuming no other links?
>
> - (i) Two home freezers on the same house electricity, which sometimes goes out.
> - (ii) Two freezers in different countries, on unrelated electricity supplies.
> - (iii) Two dice rolled by one person.

> [!check]- Answer & Why  
> **(ii) and (iii).** In (i), an outage is a common cause that pushes both chances up.
>
> Sharing a person in (iii) is not enough to create a link. In the usual fair-dice model, nothing about the person changes the chances from roll to roll in a way that affects both.

> [!question] 3. Novel transfer: compute and simulate  
> Two couriers deliver in the same city. It rains on 30% of days. Each is late with probability 0.40 in rain and 0.10 when dry, independently given the weather.
>
> 1. Find $P(\text{both late})$ and compare it with the shortcut.
> 2. Find $P(\text{second late} \mid \text{first late})$.
> 3. Write a simulation from scratch to check both.
> 4. Name the linking mechanism.

> [!check]- Answer & Why
>
> 1. $P(\text{late}) = 0.3\times0.4 + 0.7\times0.1 = 0.19$. Then $P(\text{both}) = 0.3\times0.16 + 0.7\times0.01 = 0.055$. The shortcut gives $0.19^2 = 0.0361$, which is too low.
> 2. $0.055 / 0.19 \approx 0.29$, higher than 0.19.
> 3. One working version:
>
> 
>
```python
import random

def one_day():
    rain = random.random() < 0.30
    p = 0.40 if rain else 0.10
    first = random.random() < p
    second = random.random() < p
    return first, second

random.seed(1)
N = 1_000_000
n_first = n_both = 0
for day in range(N):
    first, second = one_day()
    n_first += first
    n_both += first and second

print(n_both / N)        # near 0.055
print(n_both / n_first)  # near 0.29
```
>
> The weather must be drawn **once per day** and shared. Drawing it separately for each courier would erase the link.
>
> 4. Weather is the common cause, and mixing rainy and dry days creates the dependence.

> [!question] 4. Spiral link: at least one, and total probability  
> In the original rack, find $P(\text{at least one of A, B fails})$. Is $1-(1-0.14)^2$ too high or too low?

> [!check]- Answer & Why  
> Apply "at least one" inside each state, then average:
>
> $$
> 0.20\times(1-0.5^2) + 0.80\times(1-0.95^2) = 0.15 + 0.078 = 0.228
> $$
>
> The table agrees: $1 - 7720/10000 = 0.228$. The shortcut gives $1 - 0.86^2 = 0.2604$, which is **too high**.
>
> Failures cluster on the same days, so they cover fewer separate days. "Both" goes up while "at least one" goes down.

> [!question] 5. Direction of conditioning  
> A colleague says: "On fault days both fail only 25% of the time. So when both fail, there is only a 25% chance it was a fault day." Correct this.

> [!check]- Answer & Why  
> The colleague swapped $P(\text{both} \mid F) = 0.25$ with $P(F \mid \text{both})$. From the table:
>
> $$
> P(F \mid \text{both}) = \frac{500}{520} \approx 0.96
> $$
>
> Fault days are uncommon (a base rate of 0.20), but they produce nearly all the double failures. The reference group for the second question is the 520 double-failure days, not the 2,000 fault days. You need both the base rate and the failure chances.

> [!question] 6. Boundary check  
> Real logs cover 8,000 normal-power days. A failed on 400, B failed on 400, and both failed on 100. Does "the power state is the only link" survive?

> [!check]- Answer & Why  
> **No.** Independence within normal days predicts $8000\times0.05\times0.05 = 20$ double failures. Seeing 100 is five times as many, far more than ordinary chance variation would explain.
>
> Something else still links the replicas on normal days, such as cooling, software, or one failure overloading the other. The counts show that a link remains, but not which one. A model using only power would understate the risk.

### Retention Anchors

**Primitives**

- **Common cause:** one condition that changes the chances of both events.
- **Conditional independence:** the product rule holds once the condition is known.
- **Mixing:** pooling unlike conditions can create dependence.

**Causal edges**

- A fails → the bad condition is more likely → B's failure is more likely.
- Unknown cause → multiply **inside** each condition → average by the condition's share.

**Refuted**

- ✗ "Redundant means independent." A shared cause can make joint failure far more likely than $p^2$.
- ✗ "Independent in each group means independent overall." The rack is a counterexample.

**Defend before you multiply:** What could push both events at once? Have I conditioned on it? Is anything else still linking them?

## A Second Piece of Evidence: Sequential Updating

## A Second Piece of Evidence: Sequential Updating

### Advance Organizer

**Goal.** By the end you can update a probability with two pieces of evidence, first with counts and then with a one-line shortcut. You can also say when the shortcut is **not allowed**.

**What you bring (one-line refreshers):**

- **Bayes' rule** (ch04.it02): among everyone who shows the evidence, the posterior is the share for whom the hypothesis is true.
- **Shared causes** (ch05.it03): two results can be independent inside each group but dependent when the groups are mixed, or stay linked even inside a group if something else is shared.

A **hypothesis** is a possibility you are trying to judge, such as "this person has the condition." **Evidence** is something you observe, such as a positive test.

**When this procedure applies.** You already have one updated probability, and a new observation arrives about the same question.

**The setting.** It follows the style of the 10,000-person rare-condition test (ch04.it01). The numbers below are chosen for this unit.

| Fact | Value |
| --- | --- |
| People | 10,000 |
| Have the condition | 1% (100 people) |
| Test A: positive if you have it (sensitivity) | 90% |
| Test A: positive if you don't (false-positive rate) | 5% |

> [!question] Entry Prediction  
> Ama tests positive on Test A. Then one of two things happens.
>
> 1. A **different** test, B, using a different method on a new sample, is also positive. B has sensitivity 80% and false-positive rate 20%.
> 2. The lab **reruns Test A on the same tube** of blood, and it is positive again.
>
> Which raises your belief more? Write a rough probability for each. What would you need to know about the tube?

> [!check]- Answer & Why  
> With the assumptions built below, case 1 gives about **42%** and case 2 about **19%**.
>
> Test B is weaker than Test A, yet it teaches you more than the rerun. B can go wrong for its own separate reasons. The rerun reads the same tube, so whatever fooled the first run (for example, contamination) is still there.
>
> Many people predict about 77% for the rerun. That number treats the rerun as a brand-new witness.

---

### Conceptual Why + Worked Example

#### Part 1: Today's posterior is tomorrow's prior

**Step 1: Update on Test A.**

| Group | People | A positive |
| --- | --- | --- |
| Has condition | 100 | 90% of 100 = **90** |
| No condition | 9,900 | 5% of 9,900 = **495** |

$$
P(\text{condition} \mid A^+) = \frac{90}{90+495} = \frac{90}{585} = \frac{2}{13} \approx 15.4\%
$$

*Why:* Ama is positive, so only the 585 positive people are still relevant. This is restricting the sample space.

**Step 2: Start again from those 585 people.**

The old posterior, 15.4%, is now your **prior** (your starting belief before the next piece of evidence). The group of 10,000 has shrunk to 585: 90 with the condition and 495 without.

**State the assumption before using B's numbers:** among people *with* the condition, B is positive 80% of the time whether or not A was positive. Among people *without* it, B is positive 20% of the time whether or not A was positive.

This is **conditional independence**: once you know which group a person is in, A's result tells you nothing more about B's result.

| Group (already A positive) | People | B also positive |
| --- | --- | --- |
| Has condition | 90 | 80% of 90 = **72** |
| No condition | 495 | 20% of 495 = **99** |

$$
P(\text{condition} \mid A^+ \text{ and } B^+) = \frac{72}{72+99} = \frac{72}{171} = \frac{8}{19} \approx 42.1\%
$$

*Why:* it is the same move as Step 1 on a smaller group. The base rate has not been forgotten. It is carried inside the 90 and the 495.

#### Part 2: Odds, a second way to write the same belief

**Odds** compare the count **for** with the count **against**. **Probability** compares the count for with the **total**.

| Stage | For : against (odds) | For out of total (probability) |
| --- | --- | --- |
| Before testing | 100 : 9,900 = **1 : 99** | 100 / 10,000 = **1/100** |
| After A positive | 90 : 495 = **2 : 11** | 90 / 585 = **2/13** |
| After A and B positive | 72 : 99 = **8 : 11** | 72 / 171 = **8/19** |

**Odds and probability are not the same number.** Odds of 8 : 11 mean 8 cases for every 11 against, so there are 19 cases in total and the probability is 8/19.

To convert:

$$
\text{odds} = \frac{p}{1-p} \qquad\qquad p = \frac{\text{odds}}{1+\text{odds}}
$$

For example, odds of 1 : 1 mean probability 1/2, not 1.

#### Part 3: The likelihood ratio

Look at what Test A did to the two sides of the odds:

- The "for" side was multiplied by 0.90.
- The "against" side was multiplied by 0.05.

So the odds were multiplied by $0.90 / 0.05 = 18$. This number is the **likelihood ratio**:

$$
\text{LR} = \frac{P(\text{evidence} \mid \text{hypothesis true})}{P(\text{evidence} \mid \text{hypothesis false})}
$$

It says how many times more often this evidence appears when the hypothesis is true than when it is false. For Test B, $\text{LR} = 0.80 / 0.20 = 4$.

**The whole problem in one line:**

$$
\underbrace{\frac{1}{99}}_{\text{prior odds}} \times \underbrace{18}_{A^+} \times \underbrace{4}_{B^+} = \frac{72}{99} = \frac{8}{11} \quad\Rightarrow\quad p = \frac{8}{8+11} = \frac{8}{19}
$$

*Why it matches the counts:* each test keeps one fraction of the "for" side and another fraction of the "against" side. Only the **ratio** of those fractions changes the odds. The group totals never need to be computed along the way.

If B had come first, you would multiply by 4 and then by 18, and reach the same answer.

#### Part 4: The rerun, where the shortcut fails

Now use the same tube twice. Suppose the lab's records show this:

- The 90 true positives had the detectable signal in their tube. **All 90** are positive again.
- Of the 495 false positives, **396** had a contaminated tube, which stays positive.
- The other **99** were one-off reading glitches. To keep the counts whole, assume none of them happens twice.

```mermaid
flowchart TD
    subgraph SEP["Separate checks: errors arise separately"]
        H1["Has condition or not"] --> A1["Test A result"]
        H1 --> B1["Test B result"]
    end
    subgraph SAME["Rerun: both runs read one tube"]
        H2["Has condition or not"] --> T["What is in the tube"]
        C["Contamination"] --> T
        T --> R1["Run 1"]
        T --> R2["Run 2"]
    end
```

In the top picture, knowing the person's true status cuts the only link between the two results. In the bottom picture it does not, because contamination still connects the runs.

| Group (already positive once) | People | Rerun positive |
| --- | --- | --- |
| Has condition | 90 | **90** (100%) |
| No condition | 495 | **396** (80%) |

$$
P(\text{condition} \mid \text{both runs positive}) = \frac{90}{90+396} = \frac{5}{27} \approx 18.5\%
$$

The rerun's likelihood ratio **given the first positive** is $1.00 / 0.80 = 1.25$, not 18.

| Method | Odds | Probability |
| --- | --- | --- |
| Wrong: $\frac{1}{99} \times 18 \times 18$ | 36 : 11 | about 76.6% |
| Right: $\frac{1}{99} \times 18 \times 1.25$ | 5 : 22 | about 18.5% |

**Refuted: "Repeating a test always adds its full weight again."** The second run adds only what it can tell you that the first did not. Here that is very little, though not zero, because it weeds out the glitches.

#### Check it by simulation

The script builds both stories, then looks only at people who were positive twice.

```python
import random
random.seed(1)

def one_person(second_check):
    sick = random.random() < 0.01
    if second_check == "test B":
        # "x if sick else y" picks x for sick people, y for others
        first = random.random() < (0.90 if sick else 0.05)
        second = random.random() < (0.80 if sick else 0.20)
    elif sick:
        signal = random.random() < 0.90          # in the tube or not
        first = signal
        second = signal                          # same tube
    else:
        dirty = random.random() < 0.04           # shared cause
        first = dirty or random.random() < 0.01  # or a glitch
        second = dirty or random.random() < 0.01
    return sick, first, second

for second_check in ["test B", "rerun"]:
    double_positive = 0
    sick_among_them = 0
    for trial in range(1_000_000):
        sick, first, second = one_person(second_check)
        if first and second:
            double_positive += 1
            if sick:
                sick_among_them += 1
    print(second_check, sick_among_them / double_positive)
```

The first printed share should be near 0.42 and the second near 0.185. Small differences come from random draws.

---

### Faded Example

Same 10,000 people. Fill in each blank before opening the key.

> [!question] Faded 1: A positive, then B **negative** (separate errors)  
> Start after A: 90 with the condition, 495 without.
>
> 1. With the condition and B negative: 90 × ____ = ____
> 2. Without it and B negative: 495 × ____ = ____
> 3. Posterior probability: ____
> 4. Likelihood ratio of a B negative: ____ / ____ = ____
> 5. Odds route: (2 : 11) × ____ = ____, so the probability is ____

> [!check]- Answer & Why
>
> 1. 90 × 0.20 = **18**. Sensitivity is 80%, so 20% of people with the condition are missed.
> 2. 495 × 0.80 = **396**. The false-positive rate is 20%, so 80% correctly test negative.
> 3. 18 / (18 + 396) = **1/23 ≈ 4.3%**.
> 4. 0.20 / 0.80 = **1/4**. Both numbers must describe the evidence actually seen, a *negative*.
> 5. (2 : 11) × 1/4 = **1 : 22**, so **1/23**.
>
> A ratio below 1 lowers the odds. The result is still above the original 1%, because A's positive (×18) is stronger than B's negative (÷4).

> [!question] Faded 2: A cleaner lab, same tube rerun  
> In another lab, all 90 true positives repeat. Of the 495 false positives, only 297 repeat.
>
> 1. Rerun rate among first-positives with the condition: ____
> 2. Rerun rate among first-positives without it: ____
> 3. Likelihood ratio of the rerun, given the first positive: ____
> 4. Posterior odds: (2 : 11) × ____ = ____
> 5. Posterior probability: ____

> [!check]- Answer & Why
>
> 1. 90/90 = **1**.
> 2. 297/495 = **0.60**.
> 3. 1 / 0.60 = **5/3**.
> 4. (2 : 11) × 5/3 = **10 : 33**.
> 5. 10 / 43 ≈ **23.3%**. Counts agree: 90 / (90 + 297).
>
> Fewer false positives repeat here, so the rerun is more informative than before. It is still far weaker than ×18.

---

### Boundary Conditions & Failure Modes

**1. Exact copies add nothing.** Photocopying a positive report gives a second positive 100% of the time in both groups. Its likelihood ratio, given the original, is 1/1 = 1.

**2. Shared error sources.** Contamination, one faulty machine, one person misreading both results, or two reports from one source can all link errors. You can still update in two steps, but the second ratio must be measured **given the first result**:

$$
\text{posterior odds} = \text{prior odds} \times \text{LR(first)} \times \text{LR(second, given first)}
$$

Separate errors let you replace the last term with the second test's ordinary ratio. Dependence can push that last term down or up, so do not guess it.

**3. Check independence inside each group, not in the whole crowd.** Even with separate errors, A and B are linked overall. In everyone, B is positive 20.6% of the time. Among A positives, it is positive about 29.2% of the time. The shared cause is the condition itself, which is exactly what makes B informative about the same question (ch05.it03).

**4. A likelihood ratio is not the answer.** Two positives give a combined ratio of 72. That does not mean odds of 72 : 1. Ignoring the 1 : 99 prior is **base-rate neglect**.

**5. Do not flip the condition.** $P(\text{both positive} \mid \text{condition}) = 0.90 \times 0.80 = 72\%$. But $P(\text{condition} \mid \text{both positive}) \approx 42\%$. Swapping them is **conditional inversion**.

**6. Two hypotheses only, as written here.** The odds shortcut compares "true" with "false." With three or more explanations, use Bayes' rule and normalize over all of them. If evidence *never* occurs when the hypothesis is false, you cannot divide by zero; go back to the counts.

---

### Exit Check (Unassisted Problem & Transfer)

Work on paper without looking back.

> [!question] Problem: Two inspections  
> A factory has 10,000 circuit boards, and 2% are defective.
>
> - A camera check flags 90% of defective boards and 10% of good ones.
> - An electrical check flags 70% of defective boards and 5% of good ones.
>
> Assume their errors are separate within defective boards and within good boards.
>
> (a) Using counts, find the probability of a defect after the camera flags a board, then after the electrical check also flags it.  
> (b) Confirm with odds × likelihood ratios.  
> (c) Find the probability if the camera flags the board but the electrical check passes it.

> [!check]- Answer & Why  
> **(a)** There are 200 defective and 9,800 good boards. The camera flags 180 and 980, giving 180/1,160 ≈ **15.5%**. These 1,160 boards are the new starting group. The electrical check flags 70% of 180 = 126 and 5% of 980 = 49, giving 126/175 = **72%**.
>
> **(b)** Prior odds are 2 : 98 = 1 : 49. The ratios are 0.90/0.10 = 9 and 0.70/0.05 = 14. So (1 : 49) × 9 × 14 = 126 : 49 = 18 : 7, and 18/25 = **72%**. Multiplying is justified by the stated conditional independence.
>
> **(c)** A pass has ratio 0.30/0.95 = 6/19. From the counts: 180 × 0.30 = 54 defective and 980 × 0.95 = 931 good, giving 54/985 ≈ **5.5%**. The second result counts against a defect, but the camera flag keeps the probability above 2%.

> [!question] Transfer: Two news sites  
> Before reading anything, the odds that a bridge is closed today are 1 : 9. Site A posts "closed" on 80% of closed days and 10% of open days. Site B, viewed on its own, has the same two rates. Both post "closed."
>
> (a) B simply reposts whatever A does. What is the probability of closure?  
> (b) Instead, on each day B has a 50% chance of copying A and a 50% chance of checking for itself, at the same rates and with separate errors. This choice does not depend on whether the bridge is closed. What is the probability now?  
> (c) A friend computes (1 : 9) × 8 × 8. Explain the mistake.

> [!check]- Answer & Why  
> A's ratio is 0.80/0.10 = 8, so after A the odds are 8 : 9.
>
> **(a)** Once A has posted, B posts for certain, closed or open. Its ratio is 1/1 = 1. The odds stay 8 : 9, giving 8/17 ≈ **47.1%**.
>
> **(b)** Add the two routes to B posting, given that A posted.
>
> - Closed: 0.5 × 1 + 0.5 × 0.80 = 0.90.
> - Open: 0.5 × 1 + 0.5 × 0.10 = 0.55.
>
> The ratio is 0.90/0.55 = 18/11. Then (8 : 9) × 18/11 = 16 : 11, giving 16/27 ≈ **59.3%**.
>
> **(c)** The friend gets 64 : 9, about 87.7%. That uses B's stand-alone ratio as if B made its own errors. B's copying means the sites share A's mistakes. Having equal stand-alone accuracy says nothing about whether errors are separate.

**Gate to move on:** you should be able to get both routes in (a) and (b) of the first problem to agree, and explain in your own words why the news sites cannot simply be multiplied.

---

### Retention Anchors

**Mental picture:** a second, separate test is a new witness. A rerun of a contaminated tube is mostly the same witness repeating itself.

**Decision triggers**

- New evidence on the same question: your posterior becomes your prior.
- Several updates to chain: use odds × likelihood ratios.
- About to multiply: ask, "Once I know the truth, could these two still be wrong for the same reason?"
- If yes: find the second result's rates **given the first**.

**Invariants**

- Posterior odds = prior odds × likelihood ratio.
- A ratio above 1 raises the odds, below 1 lowers them, and exactly 1 changes nothing.
- Counts and odds must give the same answer when they use the same assumptions.

**Error traps**

- Reading odds of 8 : 11 as probability 8/11. It is 8/19.
- Treating a likelihood ratio as the posterior.
- Reading $P(\text{evidence} \mid \text{hypothesis})$ as $P(\text{hypothesis} \mid \text{evidence})$.
- Giving a repeat or a copy the full weight of new evidence.

## Chapter 5 Synthesis: Independence: An Assumption You Must Defend

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    Q["Does knowing B change the chance of A?"]
    Q -->|No| I["Independent: product rule holds"]
    Q -->|Yes| D["Dependent: use conditional probabilities"]
    X["Mutually exclusive, both possible"] -->|forces| D

    I -->|"repeated independent trials"| T["Multiply one factor per trial"]
    T --> N["Probability of none"]
    N -->|"subtract from 1"| L["Probability of at least one"]

    C["Shared cause"] -->|"pushes both events"| D
    C -->|"condition on it"| CI["May be independent inside each condition"]
    CI -->|"multiply inside, then average"| J["Overall joint probability"]

    E["Two pieces of evidence"] --> K{"Independent once the truth is known?"}
    K -->|Yes| R["Prior odds times each likelihood ratio"]
    K -->|No| G["Use second result's rates given the first"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | What goes wrong if you swap them |
| --- | --- | --- | --- |
| **Independent** vs **mutually exclusive** | Knowing $B$ leaves $A$'s chance unchanged | $A$ and $B$ cannot both happen | You multiply when the overlap is actually 0 |
| **Independent given a condition** vs **independent overall** | The condition is known or fixed | The product test passes across the whole mixed population | A shared cause gets ignored and joint risk can be badly misjudged |
| **At least one** vs **all** | You want one or more: $1-(1-p)^n$ | You want every trial: $p^n$ | You answer a much stricter or looser question |
| **Exact sequence** vs **any order** | Each position is specified | Only the count matters | You count one arrangement when several qualify |
| **New evidence** vs **repeat or copy** | The second result has its own route to error | It can fail for the same reason as the first | You become far too confident |
| **Likelihood ratio** vs **posterior odds** | Measuring how strongly evidence favors a hypothesis | Stating where belief ends up, including the prior | A rare hypothesis looks much more likely than it is |

The multiplication rules for "at least one" and "all" above require independent trials with the same $p$.

### Interleaved Practice Set

> [!question] 1. The café counter  
> In 200 orders, 80 were takeaway, 50 included a pastry, and 20 were both.
>
> (a) In this sample, are "takeaway" and "pastry" independent?
>
> (b) Assume separate orders are independent, each with a 0.25 chance of including a pastry. What is the chance that at least one of the next 3 orders includes one?

> [!check]- Answer & Why  
> **(a)** $P(T)=0.40$, $P(\text{pastry})=0.25$, and their product is $0.10$. The observed overlap is $20/200=0.10$, so the two are independent **within this sample**. This supports independence in the café's wider business but does not prove it.
>
> **(b)** $1-0.75^3 = 1-0.421875 \approx 0.578$.
>
> Adding $3 \times 0.25 = 0.75$ counts orders that overlap. Also notice that (a) is about two features of **one** order, while (b) assumes independence between **different** orders. Showing one does not show the other.

> [!question] 2. Two internet lines  
> A storm occurs on 10% of days. On a storm day, each of two lines fails with probability 0.30. On other days, each fails with probability 0.02. Once the weather is known, the lines fail independently.
>
> What is the chance both fail on a random day? How does this compare with multiplying the two overall failure probabilities?

> [!check]- Answer & Why  
> Multiply inside each condition, then average:
>
> $$
> P(\text{both}) = 0.10(0.30^2) + 0.90(0.02^2) = 0.00936
> $$
>
> Each line's overall failure probability is $0.10(0.30)+0.90(0.02)=0.048$. Multiplying gives $0.048^2 \approx 0.0023$.
>
> The true joint risk is about **4 times larger**. In fact, $P(B \text{ fails} \mid A \text{ fails}) = 0.00936/0.048 = 0.195$. One failure makes a storm more likely, which makes the other failure more likely.

> [!question] 3. The suspicious email  
> 20% of emails are spam.
>
| Clue | Chance if spam | Chance if not spam |
| --- | --- | --- |
| Has a link | 0.60 | 0.20 |
| Says "prize" | 0.40 | 0.05 |
>
> Assume the clues are independent once you know whether the email is spam.
>
> (a) An email has both clues. What is the chance it is spam?
>
> (b) Are the two clues independent across all emails?

> [!check]- Answer & Why  
> **(a)** Prior odds are $1:4$. The likelihood ratios are $3$ and $8$.
>
> $$
> \tfrac14 \times 3 \times 8 = 6
> $$
>
> Odds of $6:1$ give a probability of $6/7 \approx 0.857$.
>
> **(b)** No.
>
> - $P(\text{link}) = 0.2(0.6)+0.8(0.2) = 0.28$
> - $P(\text{prize}) = 0.2(0.4)+0.8(0.05) = 0.12$
> - $P(\text{both}) = 0.2(0.6)(0.4)+0.8(0.2)(0.05) = 0.056$
>
> The product $0.28 \times 0.12 = 0.0336$ is not $0.056$. Spam status is a shared cause: the clues are independent inside each group but dependent overall.

> [!question] 4. The night sensor  
> A sensor gives a false alarm on any night with probability 0.1, independently of other nights. Consider 3 nights.
>
> (a) What is the chance of alarm, quiet, quiet, in that order?
>
> (b) What is the chance of exactly one alarm?
>
> (c) Are "no alarms" and "exactly one alarm" independent?

> [!check]- Answer & Why  
> **(a)** $0.1 \times 0.9 \times 0.9 = 0.081$.
>
> **(b)** The alarm can fall on any of 3 nights: $3 \times 0.081 = 0.243$.
>
> **(c)** No. They are mutually exclusive, so their overlap is 0. But $P(\text{none}) \times P(\text{exactly one}) = 0.729 \times 0.243 > 0$. Learning that one happened rules out the other.
>
> Independent **nights** do not make every pair of events built from those nights independent.

### Novel Transfer Challenge

> [!question] The aquarium's two thermometers  
> A fish tank overheats on 10% of afternoons. Two thermometers share one battery pack. The pack is weak on 20% of afternoons, whether or not the tank is overheating.
>
| Battery | Chance each reads HOT if overheating | Chance each reads HOT if not |
| --- | --- | --- |
| Good | 0.9 | 0.1 |
| Weak | 0.5 | 0.5 |
>
> Once you know **both** the tank's state and the battery's state, the readings are independent. Both read HOT.
>
> (a) A shop assistant works out each thermometer's overall rates and multiplies the two likelihood ratios. What answer do they get?
>
> (b) What is the correct chance of overheating?
>
> (c) How would your answer change if you checked the battery first?

> [!check]- Answer & Why  
> **(a) The tempting method.** For one thermometer:
>
> - $P(\text{HOT} \mid \text{over}) = 0.8(0.9)+0.2(0.5) = 0.82$
> - $P(\text{HOT} \mid \text{fine}) = 0.8(0.1)+0.2(0.5) = 0.18$
>
> Multiplying the ratio twice gives odds of $\tfrac19 \times \left(\tfrac{0.82}{0.18}\right)^2$, or a probability of about **0.70**. This wrongly treats the readings as independent once only the tank's state is known. The battery still links them.
>
> **(b) Keep the battery inside the calculation.**
>
> - $P(\text{both HOT} \mid \text{over}) = 0.8(0.81)+0.2(0.25) = 0.698$
> - $P(\text{both HOT} \mid \text{fine}) = 0.8(0.01)+0.2(0.25) = 0.058$
>
> $$
> P(\text{over} \mid \text{both HOT}) = \frac{0.1(0.698)}{0.1(0.698)+0.9(0.058)} = \frac{0.0698}{0.1220} \approx 0.57
> $$
>
> The shortcut overstated the case.
>
> **(c) Condition on the shared cause.**
>
> - **Good battery:** the combined likelihood ratio is $9 \times 9 = 81$. The odds become $9:1$, a probability of **0.90**.
> - **Weak battery:** each ratio is $0.5/0.5 = 1$. The probability stays at **0.10**, because the readings tell you nothing.
>
> **The chapter in one move:** before multiplying, ask what could affect both results. Then either find it out or average over it.


# Random Variables, Expectation and Spread

## Random Variables: Numbers Attached to Outcomes

## Random Variables: Numbers Attached to Outcomes

### Advance Organizer

So far you have listed **outcomes** (the detailed results of an experiment), grouped them into **events** (sets of outcomes) and given events probabilities. Many questions, though, are about a *number* taken from the result: how far you move in a board game, or how many heads appeared.

This unit builds the bridge from outcomes to numbers. The next unit organizes the probabilities of those numbers.

Three refreshers:

- **Function notation:** $f(x)$ means "feed $x$ into the rule $f$ and get the result", and $x \le 4$ means "4 or anything smaller".
- **Sample space:** a list of every outcome, with no gaps or overlaps.
- **Probability model:** outcomes plus a weight (probability) for each, with the weights totalling 1.

**Running experiment.** Roll a red die and a blue die and write the outcome as (red, blue). We **assume** both dice are fair and neither affects the other, so all 36 pairs have weight $1/36$.

> [!question] Entry Prediction  
> Add the two dice. The possible sums are 2 through 12, which is 11 different numbers. What is the probability that the sum is at most 4?
>
> (A) $3/11$ (B) $6/36$ (C) $4/36$
>
> Commit to one and write down your reason.

> [!check]- Answer & Why  
> **(B), $6/36$.** The sums 2, 3 and 4 are three of the 11 numbers, but those 11 numbers are not equally likely. The equally likely things are the 36 dice pairs. Six pairs give a sum of at most 4. Choosing (A) counts *numbers* where you need to count *outcomes* with their weights.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: write a number on every outcome

Picture 36 cards, one for each dice pair. On each card, write the sum. The grid below is that stack of cards laid out.

| red \ blue | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| **1** | **2** | **3** | **4** | 5 | 6 | 7 |
| **2** | **3** | **4** | 5 | 6 | 7 | 8 |
| **3** | **4** | 5 | 6 | 7 | 8 | 9 |
| **4** | 5 | 6 | 7 | 8 | 9 | 10 |
| **5** | 6 | 7 | 8 | 9 | 10 | 11 |
| **6** | 7 | 8 | 9 | 10 | 11 | 12 |

Now keep the same 36 outcomes but write a different number: the **larger** of the two dice (for a double, use the shared number).

| red \ blue | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| **1** | **1** | **2** | **3** | **4** | 5 | 6 |
| **2** | **2** | **2** | **3** | **4** | 5 | 6 |
| **3** | **3** | **3** | **3** | **4** | 5 | 6 |
| **4** | **4** | **4** | **4** | **4** | 5 | 6 |
| **5** | 5 | 5 | 5 | 5 | 5 | 6 |
| **6** | 6 | 6 | 6 | 6 | 6 | 6 |

The cells are identical outcomes in both grids. Only the rule for writing the number changed. Bold marks the cells with a number at most 4.

#### Worked Example: translate "sum at most 4" back into outcomes

Call the sum rule $X$.

| Step | Work | Why this step |
| --- | --- | --- |
| 1. State the model | 36 pairs, each $1/36$ | Probability weights sit on outcomes |
| 2. State the rule | $X(\text{red}, \text{blue}) = \text{red} + \text{blue}$ | It says which number each outcome gets |
| 3. Find qualifying values | 2, 3, 4 | "At most 4" includes 4 |
| 4. Collect outcomes | (1,1), (1,2), (2,1), (1,3), (2,2), (3,1) | An event is a set of outcomes |
| 5. Add their weights | $6 \times 1/36 = 1/6$ | The outcomes do not overlap |

For the larger-die rule, call it $Y$, the statement "$Y \le 4$" collects the whole 4-by-4 bold square: 16 outcomes, so the probability is $16/36 = 4/9$. The words "at most 4" are the same, but the rule differs, so the event differs.

#### Experiment: let the computer apply the rules

```python
import random

random.seed(1)                  # makes the run repeatable

def one_trial():
    red = random.randint(1, 6)  # whole number from 1 to 6
    blue = random.randint(1, 6)
    return (red, blue)          # the outcome

def X(outcome):                 # rule: the sum
    red, blue = outcome
    return red + blue

def Y(outcome):                 # rule: the larger die
    red, blue = outcome
    return max(red, blue)       # max picks the larger

trials = 100000
x_hits = 0
y_hits = 0
for i in range(trials):
    outcome = one_trial()
    if X(outcome) <= 4:
        x_hits += 1
    if Y(outcome) <= 4:
        y_hits += 1

print(x_hits / trials)
print(y_hits / trials)
```

> [!question] Predict before running  
> Roughly what two decimals should print? Then run the script and compare.

> [!check]- Answer & Why  
> The first should be near $6/36 \approx 0.167$ and the second near $16/36 \approx 0.444$. They will not match exactly, because a finite number of trials gives a relative frequency that wobbles around the model's probability. Notice the order in the code: first an **outcome** is produced by chance, then a fixed **rule** turns it into a number.

#### Abstract: the invariant rule

Let $S$ be the sample space and $s$ one outcome in it.

**1. A random variable** $X$ is a rule that gives *every* outcome $s$ in $S$ *exactly one* number, $X(s)$.

```mermaid
flowchart LR
    subgraph Outcomes
        A["(1,3)"]
        B["(2,2)"]
        C["(3,1)"]
        D["(2,5)"]
        E["(6,1)"]
    end
    subgraph Values["Values of X = sum"]
        F["4"]
        G["7"]
    end
    A --> F
    B --> F
    C --> F
    D --> G
    E --> G
```

Each outcome sends out one arrow. A number may receive many arrows.

**2. $\{X = x\}$ is an event.** Curly braces mean "the set of". It is the set of all outcomes that the rule sends to the number $x$:

$$
\{X = x\} = \{\text{all outcomes } s \text{ in } S \text{ with } X(s) = x\}
$$

In the diagram, you follow the arrows **backward** from $x$. Its probability is the sum of the weights of those outcomes ($\sum$ means "add them all up"):

$$
P(X = x) = \sum_{s \text{ in } \{X = x\}} \text{weight of } s
$$

The same backward lookup works for $\{X \le x\}$, $\{X > x\}$ and other conditions.

**3. The support** is the set of possible values of $X$: the numbers it can actually take with probability above 0 under the model. Here the support of the sum is $\{2, 3, \dots, 12\}$, and the support of the larger die is $\{1, 2, \dots, 6\}$.

#### Faded Example: you finish it

A bag holds two red marbles (R1, R2) and one blue marble (B). Draw two, one after the other, **without replacement**. Assume every ordered draw is equally likely. Let $N$ be the number of red marbles drawn.

- **Step 1, model (done):** R1R2, R2R1, R1B, BR1, R2B, BR2, each with weight $1/6$.
- **Step 2, rule (done):** $N(s)$ counts the red marbles in draw $s$.

> [!question] Complete steps 3–5  
> 3. Write the value of $N$ for each of the six outcomes.  
> 4. Give the support.  
> 5. List the outcomes in $\{N \le 1\}$ and find its probability.

> [!check]- Answer & Why  
> 3. R1R2 → 2, R2R1 → 2, and the other four → 1.  
> 4. The support is $\{1, 2\}$. The value 0 is impossible because there is only one blue marble, so two draws must include a red one. The support comes from the experiment, so do not assume a count starts at 0.  
> 5. $\{N \le 1\} = \{\text{R1B, BR1, R2B, BR2}\}$, with probability $4/6 = 2/3$.

---

### First-Principles Mechanism & Misconceptions

#### Why "exactly one number"?

A random variable keeps the detail you care about and drops the rest. The probabilities still live on the outcomes, so every question about $X$ must be traced back to them.

For that tracing to work, the events $\{X = x\}$ must split the sample space into separate pieces that cover all of it (a **partition**).

- An outcome with **no** number would fall in no piece, and its weight would go missing.
- An outcome with **two** numbers would fall in two pieces, and its weight would be counted twice.

#### Misconception 1: "$X$ is an unknown number to solve for"

> [!question] Predict  
> $X$ is the sum of two dice. You see $\{X = 7\}$. Does this tell you that $X$ has been solved and equals 7?

> [!check]- Refute & Repair  
> **No.** In algebra, $x + 3 = 10$ has one solution to find. Here, 6 of the 36 outcomes are sent to 7 and the other 30 are not. There is nothing to solve.
>
> **Repair:** read $\{X = 7\}$ as "the collection of outcomes that the rule sends to 7": (1,6), (2,5), (3,4), (4,3), (5,2), (6,1). The name "random variable" misleads. $X$ is a fixed rule, and the chance lies in *which outcome happens*.

#### Misconception 2: "$X$ and $x$ are the same thing"

> [!question] Predict  
> Three rolls give (2,5), (6,6) and (1,3). With $X$ as the sum, what changes from roll to roll: the rule $X$, the observed number, or both?

> [!check]- Refute & Repair  
> Only the **observed number** changes: 7, then 12, then 4. The rule "add the dice" is identical every time.
>
> **Repair:** capital $X$ is the rule. Lowercase $x$ stands for one particular number, either a value you observed or a value you are asking about. So $P(X = x)$ reads "the chance that the rule's output equals this chosen number".

#### Boundary: the rule and the probability model are separate

Suppose the blue die is rigged to **always copy** the red die. Now each double has weight $1/6$ and every other pair has weight 0.

The sum rule has not changed, but its support is now $\{2, 4, 6, 8, 10, 12\}$. Also, $P(X = 7) = 0$, and $P(X \le 4) = P\big((1,1) \text{ or } (2,2)\big) = 2/6$.

The earlier answer of $1/6$ depended on the dice not affecting each other. Here they are dependent: $P(\text{red}=1 \text{ and blue}=2) = 0$, while the product of the separate probabilities is $1/36$. Always state the model before computing.

---

### Contrasting Cases

#### A case with unequal weights

Flip a coin with $P(\text{heads}) = 0.7$ twice, assuming the flips are independent. Let $H$ be the number of heads.

| Outcome | HH | HT | TH | TT |
| --- | --- | --- | --- | --- |
| Weight | 0.49 | 0.21 | 0.21 | 0.09 |
| $H(s)$ | 2 | 1 | 1 | 0 |

The support is $\{0, 1, 2\}$. The event $\{H = 1\}$ is $\{\text{HT}, \text{TH}\}$, with probability $0.21 + 0.21 = 0.42$. Three values do **not** mean $1/3$ each.

#### Examples and non-examples

| Proposed rule | Sample space | Random variable? | Reason |
| --- | --- | --- | --- |
| Sum of the dice | 36 pairs | Yes | One number per outcome |
| Larger die | 36 pairs | Yes | Doubles are covered |
| "A number showing on one die" | 36 pairs | **No** | (2,5) could give 2 or 5 |
| Red ÷ (red − blue) | 36 pairs | **No** | Doubles require dividing by 0, so they get no number |
| "Colour of the larger die" | 36 pairs | **No** | A colour is not a number, and doubles have no larger die |
| Larger die | Sums only: 2 to 12 | **No** | Sum 6 could come from (1,5), (2,4) or (3,3), giving 5, 4 or 3 |

The last row shows that the sample space must record enough detail for the rule to work. A broken rule can often be repaired. "Red ÷ (red − blue), but 0 for doubles" is a valid random variable.

---

### Exit Check (Unassisted Production)

Close the material above and write each answer before opening its key.

> [!question] 1. Mechanism recall  
> In your own words, define a random variable and $\{X = x\}$. Why must each outcome receive exactly one number?

> [!check]- Answer & Why  
> A random variable is a rule giving each outcome exactly one number. $\{X = x\}$ is the set of outcomes given the number $x$. "Exactly one" makes these events separate pieces covering the whole sample space, so each weight is counted once: none lost and none doubled.

> [!question] 2. Discrimination  
> On the 36 dice pairs, which are random variables?  
> (a) Red minus blue  
> (b) The number 5, whatever is rolled  
> (c) "The value of the die that shows an even number"

> [!check]- Answer & Why  
> **(a) Yes.** Every pair gets one number, and negative numbers are allowed.  
> **(b) Yes.** Each outcome gets exactly one number, even though it is always the same one. Its support is $\{5\}$.  
> **(c) No.** (1,3) has no even die, and (2,4) has two different even values.

> [!question] 3. Novel transfer  
> A spinner has three equal sections labelled 1, 2 and 3. Spin it twice, with neither spin affecting the other. A game scores the **product** of the two spins.  
> Define a random variable, give its support, translate $\{X \le 4\}$ into outcomes and find its probability.

> [!check]- Answer & Why  
> There are 9 ordered outcomes, each $1/9$, because the sections are equal and the spins are independent. Define $X(a, b) = a \times b$.
>
> The support is $\{1, 2, 3, 4, 6, 9\}$. The value 5 is missing because no pair multiplies to 5.
>
> $\{X \le 4\} = \{(1,1), (1,2), (2,1), (1,3), (3,1), (2,2)\}$, so the probability is $6/9 = 2/3$. You count the pairs, not the four qualifying values 1, 2, 3 and 4.

> [!question] 4. Spiral link: inequalities and events  
> Cards numbered 1, 2, 3, 4 are shuffled. Draw two without replacement, keeping their order. Let $M$ be the **smaller** number. Give the support, then find $P(M \ge 2)$ and $P(M > 2)$.

> [!check]- Answer & Why  
> There are $4 \times 3 = 12$ equally likely ordered outcomes. The support is $\{1, 2, 3\}$, since 4 can never be the smaller of two different cards.
>
> $\{M \ge 2\}$ means both cards come from 2, 3, 4. That gives $3 \times 2 = 6$ outcomes, so the probability is $1/2$.
>
> $\{M > 2\}$ leaves only (3,4) and (4,3), so the probability is $2/12 = 1/6$. The strict sign removes every outcome with $M = 2$.

> [!question] 5. Spiral link: direction of conditioning  
> With two fair, unrelated dice and $Y$ the larger die, compare $P(Y = 6 \mid \text{red} = 6)$ with $P(\text{red} = 6 \mid Y = 6)$. Why do they differ?

> [!check]- Answer & Why  
> Given red $= 6$, the larger die must be 6, so the first probability is $6/6 = 1$.
>
> Given $Y = 6$, there are 11 outcomes, and 6 of them have red $= 6$, so the second is $6/11$.
>
> Both count the same 6 overlapping outcomes but divide by different reference wholes. The base rates differ: $P(\text{red} = 6) = 6/36$, while $P(Y = 6) = 11/36$. Swapping the direction of a condition changes the question.

---

### Retention Anchors

**Lean primitives**

- **Random variable:** a rule that gives every outcome exactly one number.
- **$\{X = x\}$:** the set of outcomes that the rule sends to $x$.
- **Support:** the set of values that can actually occur.
- **$X$ versus $x$:** the rule versus one particular number.

**Causal edges**

- Chance selects an outcome → the rule turns it into a number.
- Question about a number → collect the matching outcomes → add their weights.
- Change the rule → the event behind "$\le 4$" can change.
- Change the model → probabilities and support can change while the rule stays the same.

**Refuted misconceptions**

- "$X$ is an unknown to solve for." It is a rule applied to whichever outcome occurs.
- "$X$ and $x$ are the same." The rule stays fixed while observed numbers vary.
- "Each value is equally likely." Weights belong to outcomes, and values can collect different amounts.

## Distributions: PMF and CDF

## Distributions: PMF and CDF

### Advance Organizer

**Where you are.** This is Unit 31 of 48, in the chapter on random variables. You can already turn an outcome into a number. Now you will record **how much probability each number gets**.

**Two quick refreshers:**

- **Random variable** (ch06.it01): a rule that gives each outcome a number, such as "count the heads".
- **Histogram area** (ch00.it08): when bar areas show proportions, all the areas together equal 1.

**The problem solved here.** Questions such as "exactly 2 heads?", "at most 2?" and "more than 1 but at most 3?" can all be answered from one small table, without listing the outcomes again each time.

> [!question] Entry Prediction  
> Flip a fair coin 3 times and let $X$ be the number of heads. Write down your guesses before reading on.
>
> 1. Are $P(X = 2)$ and $P(X \le 2)$ the same? If not, which is bigger?
> 2. Are $P(1 < X \le 3)$ and $P(1 \le X \le 3)$ the same?

> [!check]- Answer & Why
>
> 1. $P(X=2) = 3/8$, but $P(X \le 2) = 7/8$. "At most 2" also collects the outcomes with 0 heads and 1 head.
> 2. They differ: $4/8$ against $7/8$. The second range includes $X = 1$, which carries probability $3/8$.
>
> If you guessed "same" for either one, watch what happens **at the endpoint** in the sections below.

### Concrete-to-Abstract Model

#### Step 1: Count the outcomes

**Assumptions:** the coin is fair and the flips are independent. Each 3-flip sequence therefore has probability $\tfrac12 \times \tfrac12 \times \tfrac12 = \tfrac18$.

Group the 8 outcomes by the number that $X$ gives them:

| Value $x$ | Outcomes in the event $\{X = x\}$ | Probability |
| --- | --- | --- |
| 0 | TTT | 1/8 |
| 1 | HTT, THT, TTH | 3/8 |
| 2 | HHT, HTH, THH | 3/8 |
| 3 | HHH | 1/8 |

#### Step 2: Check the count by simulation

This reuses the trial function, tally and seed from ch00.it07. One trial is 3 flips, and it returns the number of heads.

```python
import random

random.seed(31)
RUNS = 8000

def one_trial():
    heads = 0
    for flip in range(3):
        if random.random() < 0.5:
            heads = heads + 1
    return heads

tally = {0: 0, 1: 0, 2: 0, 3: 0}
for run in range(RUNS):
    x = one_trial()
    tally[x] = tally[x] + 1

running = 0
print("x count share running_share")
for x in [0, 1, 2, 3]:
    running = running + tally[x]
    print(x, tally[x], tally[x] / RUNS, running / RUNS)
```

```plaintext
x count share running_share
0 1023 0.127875 0.127875
1 3025 0.378125 0.506
2 2962 0.37025 0.87625
3 990 0.12375 1.0
```

The model predicts counts of 1000, 3000, 3000 and 1000 out of 8000. The simulation comes close but does not match exactly. The `share` column estimates each value's probability, and `running_share` estimates the probability of "this value or less".

#### Step 3: The probability mass function (PMF)

Picture 1 unit of clay, which stands for all the probability. It is split into lumps, and each lump sits on a possible value. **Mass** means the size of a lump.

The **probability mass function (PMF)** gives the lump at each value:

$$
p(x) = P(X = x)
$$

Capital $X$ is the random variable. Small $x$ is a particular number you ask about.

For our coin, $p(0)=1/8$, $p(1)=3/8$, $p(2)=3/8$ and $p(3)=1/8$. A number outside the support (the set of possible values) gets no clay, so $p(1.5)=0$.

Every PMF has no negative lumps, and its lumps add to 1.

#### Step 4: The cumulative distribution function (CDF)

**Cumulative** means "piled up so far". The **cumulative distribution function (CDF)** collects all the probability at $x$ **or to its left**:

$$
F(x) = P(X \le x)
$$

Build it as a running total of the PMF:

| $x$ | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| PMF $p(x)$ | 1/8 | 3/8 | 3/8 | 1/8 |
| CDF $F(x)$ | 1/8 | 4/8 | 7/8 | 8/8 |

$F$ answers for **every** number, not only the four in the table. For example, $F(1.7) = 4/8$ because "at most 1.7 heads" means 0 or 1 head. Also, $F(-2)=0$ and $F(10)=1$.

#### Step 5: See both graphs

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 290" width="100%" role="img" aria-label="PMF bar chart and CDF staircase for heads in 3 flips (svg_diagram)" font-family="sans-serif" font-size="12" fill="currentColor">  
<title>PMF bars and CDF staircase for heads in 3 flips (svg_diagram)</title>  
<line x1="55" y1="240" x2="305" y2="240" stroke="currentColor" />  
<line x1="55" y1="240" x2="55" y2="30" stroke="currentColor" />  
<g fill="`#3b82f6`" fill-opacity="0.55" stroke="`#3b82f6`">  
<rect x="61" y="215" width="58" height="25" />  
<rect x="121" y="165" width="58" height="75" />  
<rect x="181" y="165" width="58" height="75" />  
<rect x="241" y="215" width="58" height="25" />  
</g>  
<g text-anchor="middle">  
<text x="90" y="208">1/8</text><text x="150" y="158">3/8</text><text x="210" y="158">3/8</text><text x="270" y="208">1/8</text>  
<text x="90" y="256">0</text><text x="150" y="256">1</text><text x="210" y="256">2</text><text x="270" y="256">3</text>  
<text x="180" y="280">PMF: lump at each value (svg_diagram)</text>  
</g>  
<text x="48" y="44" text-anchor="end">1</text>  
<line x1="51" y1="40" x2="55" y2="40" stroke="currentColor" />  
<line x1="410" y1="240" x2="700" y2="240" stroke="currentColor" />  
<line x1="410" y1="240" x2="410" y2="30" stroke="currentColor" />  
<g stroke="`#3b82f6`" stroke-width="3">  
<line x1="414" y1="240" x2="455" y2="240" />  
<line x1="460" y1="215" x2="515" y2="215" />  
<line x1="520" y1="140" x2="575" y2="140" />  
<line x1="580" y1="65" x2="635" y2="65" />  
<line x1="640" y1="40" x2="695" y2="40" />  
</g>  
<g stroke="`#3b82f6`" stroke-dasharray="4 3">  
<line x1="460" y1="235" x2="460" y2="220" />  
<line x1="520" y1="210" x2="520" y2="145" />  
<line x1="580" y1="135" x2="580" y2="70" />  
<line x1="640" y1="60" x2="640" y2="45" />  
</g>  
<g fill="`#3b82f6`">  
<circle cx="460" cy="215" r="4.5" /><circle cx="520" cy="140" r="4.5" /><circle cx="580" cy="65" r="4.5" /><circle cx="640" cy="40" r="4.5" />  
</g>  
<g fill="none" stroke="`#3b82f6`" stroke-width="2">  
<circle cx="460" cy="240" r="4.5" /><circle cx="520" cy="215" r="4.5" /><circle cx="580" cy="140" r="4.5" /><circle cx="640" cy="65" r="4.5" />  
</g>  
<text x="466" y="232">+1/8</text><text x="526" y="181">+3/8</text><text x="586" y="106">+3/8</text><text x="646" y="57">+1/8</text>  
<g text-anchor="end">  
<text x="403" y="44">1</text><text x="403" y="69">7/8</text><text x="403" y="144">4/8</text><text x="403" y="219">1/8</text><text x="403" y="244">0</text>  
</g>  
<g text-anchor="middle">  
<text x="460" y="256">0</text><text x="520" y="256">1</text><text x="580" y="256">2</text><text x="640" y="256">3</text>  
<text x="555" y="280">CDF: running total (svg_diagram)</text>  
</g>  
</svg>

**Reading the bars.** As in ch00.it08, probability is shown as area. Each bar has width 1, so its area equals its height, and the total area is 1.

**Reading the staircase.** It stays flat where there is no probability and jumps where there is some. **The jump height equals the PMF bar.** A filled dot shows the value of $F$ at the jump. An open dot shows a height that $F$ does *not* take there. The filled dot is on top because $\le$ includes the point.

#### Step 6: Interval probability as a CDF difference

To find $P(1 < X \le 3)$, start with everything up to 3, then remove everything up to 1:

$$
P(1 < X \le 3) = F(3) - F(1) = \tfrac88 - \tfrac48 = \tfrac48
$$

**Why it works.** The event $\{X \le b\}$ splits into two pieces that cannot both happen: $\{X \le a\}$ and $\{a < X \le b\}$. Their probabilities add, so for any $a \le b$:

$$
P(a < X \le b) = F(b) - F(a)
$$

The left end $a$ is **excluded** and the right end $b$ is **included**. For other endpoints (with $a < b$), add or remove the lump at the endpoint:

| Wanted | Compute | Adjustment |
| --- | --- | --- |
| $P(a < X \le b)$ | $F(b)-F(a)$ | none |
| $P(a \le X \le b)$ | $F(b)-F(a)+p(a)$ | put $a$ back |
| $P(a < X < b)$ | $F(b)-F(a)-p(b)$ | take $b$ out |
| $P(a \le X < b)$ | $F(b)-F(a)+p(a)-p(b)$ | both |

#### The structure in one picture

```mermaid
flowchart LR
    A["Outcomes with weights"] -->|"X assigns numbers"| B["Events X = x"]
    B -->|"add the weights"| C["PMF p(x)"]
    C -->|"running total"| D["CDF F(x)"]
    D -->|"jump height"| C
    D -->|"F(b) - F(a)"| E["P(a < X ≤ b)"]
```

**Invariant (always true here):** the PMF and CDF hold the same information. Running totals turn $p$ into $F$, and jump heights turn $F$ back into $p$.

### Worked → Faded Practice + Misconception Repair

#### Worked example: sum of two four-sided dice

Roll two fair four-sided dice (faces 1 to 4), and let $S$ be their sum. Find $P(4 < S \le 6)$ and $P(4 \le S \le 6)$.

**1. State the model.** The dice are fair and independent, so each of the $4 \times 4 = 16$ ordered pairs has probability $1/16$. *Why first? Without weights, there is nothing to add.*

**2. Count the pairs for each sum.** For example, $S=4$ comes from (1,3), (2,2) and (3,1). *Why ordered pairs? They are equally likely, while the sums are not.*

**3. Build both tables.**

| $s$ | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $p(s)$ | 1/16 | 2/16 | 3/16 | 4/16 | 3/16 | 2/16 | 1/16 |
| $F(s)$ | 1/16 | 3/16 | 6/16 | 10/16 | 13/16 | 15/16 | 16/16 |

*Check: the last CDF entry is 1, so no probability is missing.*

**4. Subtract.** $P(4 < S \le 6) = F(6) - F(4) = 13/16 - 6/16 = 7/16$. *Why subtract $F(4)$? It removes sums of 4 or less.*

**5. Adjust for the endpoint.** $P(4 \le S \le 6) = 7/16 + p(4) = 10/16$. *Why add? Step 4 removed the lump at 4, and this question wants it.*

#### Faded example: your turn

> [!question] Larger of two dice  
> Use the same two dice, and let $M$ be the larger number shown (or the shared number if they tie).
>
| $m$ | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| $p(m)$ | 1/16 | 3/16 | 5/16 | 7/16 |
| $F(m)$ | ? | ? | ? | ? |
>
> 1. Fill in $F$.
> 2. Find $P(1 < M \le 3)$.
> 3. Find $P(1 < M < 3)$.
> 4. Find $P(M > 2)$.

> [!check]- Answer & Why
>
> 1. $F$: 1/16, 4/16, 9/16, 16/16. Each entry is the previous one plus the new lump.
> 2. $F(3)-F(1) = 8/16$. This removes the value 1 and keeps 2 and 3.
> 3. $8/16 - p(3) = 3/16$. Only the value 2 lies strictly between 1 and 3.
> 4. $1 - F(2) = 12/16$. "More than 2" is the complement of "at most 2".

#### Misconception repair 1: "$F(x)$ is the probability that $X$ equals $x$"

**It is not.** $F(x)$ is the probability of $x$ **or less**. In the coin example:

- $F(2) = 7/8$, while $p(2) = 3/8$.
- $F(1.5) = 4/8$, although $X$ can never equal 1.5.
- $F(0)+F(1)+F(2)+F(3) = 20/8$. Probabilities of separate values could never total more than 1.

The two agree at the smallest possible value, where nothing lies to the left. That one match does not make a general rule.

#### Misconception repair 2: "$<$ and $\le$ always give the same probability"

**Counterexample:** $P(X < 2) = 4/8$, but $P(X \le 2) = 7/8$. The difference is exactly $p(2)=3/8$.

**Boundary condition:** swapping the signs changes nothing only when the endpoint carries zero probability. So $P(X<1.5) = P(X \le 1.5)$.

#### Defend the assumption: independence

Suppose you flip once and simply **copy** that result for flips 2 and 3. Each flip still shows heads half the time, but now $p(0)=p(3)=1/2$ and $p(1)=p(2)=0$.

The variable is still "number of heads", yet the PMF is completely different. A PMF belongs to a stated model, including how the flips depend on each other.

#### Spiral check: direction and base rates

> [!question] One PMF per coin type  
> A box holds 90% fair coins and 10% two-headed coins. You pick one at random and flip it 3 times, getting $X=3$. Someone says, "A two-headed coin always gives 3 heads, so this coin is surely two-headed." Imagine 800 picks and test the claim.

> [!check]- Answer & Why  
> Of 800 picks, 720 are fair, and $1/8$ of those (90) give 3 heads. The other 80 are two-headed, and all 80 give 3 heads.
>
> So $P(\text{two-headed} \mid X=3) = 80/170 \approx 0.47$, while $P(X=3 \mid \text{two-headed}) = 1$.
>
> The claim reverses the direction of conditioning. It also ignores the base rate: fair coins are so common that they produce more than half of all the 3-head results.

### Exit Check (Production & Transfer)

Work without looking back.

> [!question] 1. Build it from scratch  
> A bag holds 3 red and 2 blue marbles. Draw 2 without replacement, with every pair equally likely. Let $R$ be the number of red marbles.
>
> 1. Build the PMF and CDF tables.
> 2. Draw the bar chart and the staircase.
> 3. Find $P(0 < R \le 2)$ and $P(0 \le R < 2)$.
> 4. Explain in your own words why $F(b)-F(a)$ excludes $a$ but includes $b$.

> [!check]- Answer & Why  
> There are $\binom52 = 10$ pairs. No red: 1 pair. One red: $3 \times 2 = 6$ pairs. Two red: $\binom32 = 3$ pairs.
>
| $r$ | 0 | 1 | 2 |
| --- | --- | --- | --- |
| $p(r)$ | 0.1 | 0.6 | 0.3 |
| $F(r)$ | 0.1 | 0.7 | 1.0 |
>
> **Graphs:** the bars have heights 0.1, 0.6 and 0.3. The staircase is at 0 left of $r=0$, then jumps to 0.1 at 0, to 0.7 at 1 and to 1 at 2. At each jump, the upper dot is filled and the lower dot is open.
>
> $P(0<R\le2) = F(2)-F(0) = 0.9$.
>
> $P(0\le R<2) = F(2)-F(0)+p(0)-p(2) = 0.9+0.1-0.3 = 0.7$. As a check, $p(0)+p(1)=0.7$.
>
> **Why:** $F(b)$ contains every value up to and including $b$. Subtracting $F(a)$ removes every value up to and including $a$.

> [!question] 2. Transfer: a prize machine  
> A machine pays $W$ tokens. You are given only its CDF:
>
| Range of $w$ | $w<0$ | $0\le w<5$ | $5\le w<20$ | $20\le w<100$ | $w\ge100$ |
| --- | --- | --- | --- | --- | --- |
| $F(w)$ | 0 | 0.60 | 0.85 | 0.99 | 1 |
>
> 1. Recover the PMF.
> 2. Find $P(W=10)$ and $F(10)$.
> 3. Find $P(W>5)$, $P(W\ge5)$ and $P(2<W\le50)$.
> 4. A friend says, "$F(20)=0.99$, so $P(W<20)=0.99$." Explain the error.

> [!check]- Answer & Why
>
> 1. The jumps give $p(0)=0.60$, $p(5)=0.25$, $p(20)=0.14$ and $p(100)=0.01$. They add to 1.
> 2. $P(W=10)=0$ because there is no jump at 10. $F(10)=0.85$ because it includes the payouts 0 and 5.
> 3. $P(W>5) = 1-F(5) = 0.15$. $P(W\ge5) = 0.15+p(5) = 0.40$. $P(2<W\le50) = F(50)-F(2) = 0.99-0.60 = 0.39$.
> 4. $F(20)$ means $P(W\le20)$, which includes the lump at 20. So $P(W<20) = 0.99-0.14 = 0.85$.

**Ready to move on?** You should be able to build both tables, draw both graphs and handle all four endpoint cases unaided. If an endpoint tripped you up, circle that value on the staircase and ask, "Is its jump included?"

### Retention Anchors

**Core primitives**

- PMF: $p(x)=P(X=x)$, the lump **at** $x$.
- CDF: $F(x)=P(X\le x)$, everything **up to and including** $x$.
- Interval: $P(a<X\le b)=F(b)-F(a)$ for $a \le b$.

**Causal edges**

- Model assumptions → outcome weights → PMF → CDF.
- A lump of probability at $x$ → a jump of the same height at $x$.
- No probability in a stretch → a flat staircase there.

**Boundary conditions**

- This unit covers variables whose possible values can be listed one by one.
- $<$ and $\le$ differ exactly when the endpoint has $p>0$.
- A CDF never goes down. It starts at 0 far to the left and reaches or approaches 1 far to the right.
- A simulated tally **estimates** a PMF. The stated model **defines** it.
- Changing fairness or independence can change both graphs.

## Expectation: The Long-Run Average

## Expectation: The Long-Run Average

### Advance Organizer

**Where you are:** Chapter 6, unit 32 of 48. A probability mass function (PMF) lists every value a random variable can take, with the probability of each.

**The problem:** a game can have several possible results with different chances. You want **one number** that answers, "Over many plays, do I come out ahead?"

**Refreshers**

- **Notation:** $P(X = x)$ is the probability that the random variable $X$ takes the value $x$, and $\Sigma$ means "loop over the items and keep a running total."
- **Long-run frequency:** as trials accumulate, the share of trials giving a result settles near its probability.
- **PMF:** its probabilities are never negative, and they add to 1.

**Two tools needed first.** Our number is an average, and games involve losses.

- A **loss** is written as a negative number. Winning 7 and then losing 2 gives $7 + (-2) = 5$. Losing 2 three times gives $3 \times (-2) = -6$.
- An **average** is the total divided by how many results there are. For results $7, -2, -2$, the total is $3$ and the average is $3 \div 3 = 1$.

> [!question] Warm-up check  
> Your results are $-2, -2, 1, 7$. What is the average per play?

> [!check]- Answer & Why  
> The total is $-2 - 2 + 1 + 7 = 4$, and there are 4 plays, so the average is $1$. No single play has to equal the average for this calculation. Here one play happens to equal it.

### The Game

Roll one die. We **assume it is fair**, so each of the six faces has probability $1/6$. Let $X$ be your **net result** in tokens for one play (what you gain or lose overall).

| Roll | Net result $x$ | $P(X=x)$ |
| --- | --- | --- |
| 1, 2, 3 | $-2$ | $3/6$ |
| 4, 5 | $+1$ | $2/6$ |
| 6 | $+7$ | $1/6$ |

> [!question] Entry Prediction  
> Over 10,000 plays, will your average net result per play be closest to $-2$, $0$, $0.5$ or $2$? Write down your choice **and your reason** before reading on.

> [!check]- Answer & Why  
> It will be close to $0.5$. The value $-2$ is the most frequent result, but it is not the only one, and the rarer $+7$ counts for a lot. The number $2$ is the plain average $(-2+1+7)/3$, which wrongly treats all three results as equally likely.

### Concrete-to-Abstract Model

#### Step 1: Play it 10,000 times

```python
import random

def play():
    roll = random.randint(1, 6)
    if roll <= 3:
        return -2
    elif roll <= 5:
        return 1
    else:
        return 7

random.seed(7)
tally = {-2: 0, 1: 0, 7: 0}
total = 0
for n in range(1, 10001):
    x = play()
    tally[x] += 1
    total += x
    if n in (10, 100, 1000, 10000):
        print(n, total, total / n, tally)
```

This is the output from running it with Python 3.12.3:

| Plays | Count of $-2$ | Count of $1$ | Count of $7$ | Total | Average |
| --- | --- | --- | --- | --- | --- |
| 10 | 6 | 3 | 1 | $-2$ | $-0.2$ |
| 100 | 50 | 40 | 10 | $10$ | $0.1$ |
| 1,000 | 511 | 333 | 156 | $403$ | $0.403$ |
| 10,000 | 5,101 | 3,204 | 1,695 | $4{,}867$ | $0.4867$ |

After 10 plays this run was behind. After 10,000 plays its average was close to $0.5$.

#### Step 2: Regroup the total by value

You don't need to add 10,000 numbers one at a time. Group the equal results:

$$
\text{total} = (-2)(5101) + (1)(3204) + (7)(1695) = 4867
$$

Now divide **each group** by 10,000:

$$
\text{average} = (-2)(0.5101) + (1)(0.3204) + (7)(0.1695) = 0.4867
$$

Each value is multiplied by **the share of plays on which it happened**. Those shares settle near the probabilities $3/6$, $2/6$ and $1/6$. Put the probabilities in their place:

$$
(-2)\tfrac{3}{6} + (1)\tfrac{2}{6} + (7)\tfrac{1}{6} = \tfrac{-6 + 2 + 7}{6} = \tfrac{3}{6} = 0.5
$$

#### Step 3: Name what you just did

- A **probability-weighted average** multiplies each value by its probability, then adds. The probability is the value's **weight**: how much that value counts.
- The **expectation** of $X$, written $E[X]$ and also called the **expected value**, is that weighted average:

$$
E[X] = \sum_x x \cdot P(X = x)
$$

Read it as: "for each possible value $x$, multiply it by its probability, and add everything up." This unit uses random variables with a finite list of values.

```mermaid
flowchart TD
    M["Assumption: fair die"] --> P["PMF: values and probabilities"]
    P --> W["Multiply each value by its probability"]
    W --> E["Add the products to get E of X"]
    S["Simulated plays"] --> C["Share of plays giving each value"]
    C --> A["Multiply each value by its share, then add"]
    A -. "settles near, as plays accumulate" .-> E
    E --> V{"Sign of E of X"}
    V -->|"above 0"| G["Gain on average"]
    V -->|"equal to 0"| F["Break even on average: a fair game"]
    V -->|"below 0"| L["Lose on average"]
```

> [!question] Checkpoint  
> Why is the $-2$ multiplied by $3/6$, while the $7$ is multiplied by only $1/6$?

> [!check]- Answer & Why  
> Over many plays, about 3 in every 6 give $-2$ and only about 1 in every 6 gives $7$. Each value enters the total as often as it occurs, so its probability sets how much it contributes to the average per play.

#### Step 4: See it as a balance point

Picture a seesaw along a number line. At each value, place a weight equal to its probability. The **balance point** is where the support must go so that neither side tips.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 265" width="100%" role="img" aria-label="Balance point of the PMF bar chart (svg_diagram)">  
<title>Balance point of the PMF bar chart (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="265" fill="`#ffffff`" />  
<text x="320" y="24" text-anchor="middle" font-family="sans-serif" font-size="15" fill="`#111111`">Balance point of the PMF bar chart (svg_diagram)</text>  
<rect x="65" y="60" width="30" height="120" fill="`#4a78b5`" />  
<rect x="230" y="100" width="30" height="80" fill="`#4a78b5`" />  
<rect x="560" y="140" width="30" height="40" fill="`#4a78b5`" />  
<line x1="50" y1="180" x2="610" y2="180" stroke="`#111111`" stroke-width="3" />  
<g font-family="sans-serif" font-size="14" fill="`#111111`" text-anchor="middle">  
<text x="80" y="52">3/6</text>  
<text x="245" y="92">2/6</text>  
<text x="575" y="132">1/6</text>  
<text x="80" y="199">−2</text>  
<text x="245" y="199">1</text>  
<text x="575" y="199">7</text>  
<text x="217" y="225">balance point 0.5</text>  
<text x="140" y="258">2.5 to the left</text>  
<text x="400" y="258">6.5 to the right</text>  
</g>  
<polygon points="217.5,182 204,207 231,207" fill="`#d9822b`" />  
<line x1="80" y1="240" x2="214" y2="240" stroke="`#111111`" stroke-width="1.5" />  
<line x1="221" y1="240" x2="575" y2="240" stroke="`#111111`" stroke-width="1.5" />  
<line x1="217.5" y1="234" x2="217.5" y2="246" stroke="`#111111`" stroke-width="1.5" />  
</svg>

On a seesaw, a weight's **pull** is its size times its distance from the support. Measuring weight in sixths:

| Value | Weight | Distance from 0.5 | Pull |
| --- | --- | --- | --- |
| $-2$ | 3 | 2.5, left | 7.5 |
| $1$ | 2 | 0.5, right | 1.0 |
| $7$ | 1 | 6.5, right | 6.5 |

The left pull is $7.5$, and the right pull is $1.0 + 6.5 = 7.5$. They balance.

**Why this always works.** Put the support at any number $m$. The quantity $(x - m)$ is negative on the left and positive on the right, so balance means the signed pulls add to zero. Multiply out each bracket, and add the two kinds of terms separately:

$$
\sum (x-m)\,P(X=x) = \sum x\,P(X=x) - m\sum P(X=x) = E[X] - m
$$

The last step uses the fact that the probabilities add to 1. The result is zero exactly when $m = E[X]$. So the balance point **is** the expectation.

> [!question] Checkpoint  
> $X$ is $0$ with probability $0.75$ and $8$ with probability $0.25$. Where is the balance point? Check both pulls.

> [!check]- Answer & Why  
> $E[X] = 0(0.75) + 8(0.25) = 2$. The left pull is $0.75 \times 2 = 1.5$, and the right pull is $0.25 \times 6 = 1.5$. The support sits nearer the heavier weight, because a light weight needs more distance to match it.

### Worked -> Faded Practice + Misconception Repair

#### Worked example

A bag holds 10 tickets, each equally likely to be drawn. One ticket gives a net $+20$, two give $+5$, and seven give $-5$. The ticket goes back after each play. Does the game pay off on average?

| Step | Work | Why |
| --- | --- | --- |
| 1. Define $X$ | Net result of one draw | The verdict needs gains and losses in one number. |
| 2. Build the PMF | $P(20)=0.1$, $P(5)=0.2$, $P(-5)=0.7$ | Equally likely tickets allow counting: favorable over total. |
| 3. Check it | $0.1+0.2+0.7=1$ | A missing or double-counted case would show here. |
| 4. Weight each value | $2$, $1$, $-3.5$ | Each value counts according to how often it occurs. |
| 5. Add | $E[X] = -0.5$ | This combines gains and losses. |
| 6. Judge | Negative, so it does not pay off | Over many plays you lose about 0.5 per play on average. |

**Sanity check:** $E[X]$ must lie between the smallest and largest values. Here $-0.5$ is between $-5$ and $20$.

**Assumption to defend:** returning the ticket keeps the same PMF on every play. Without replacement, the bag and the probabilities would change from draw to draw.

#### Faded example 1

> [!question] Finish the last steps  
> A spinner has 8 equal sectors. One gives a net $+10$, three give $+2$, and four give $-4$.
>
> The PMF is $P(10)=1/8$, $P(2)=3/8$, $P(-4)=4/8$.
>
> The first product is $10 \times 1/8 = 10/8$. Find the other two products, then $E[X]$, then give the verdict.

> [!check]- Answer & Why  
> The other products are $6/8$ and $-16/8$. So $E[X] = (10+6-16)/8 = 0$. The game breaks even on average. The gains, weighted by their chances, exactly cancel the weighted losses. A result of $0$ never occurs on any single spin.

#### Faded example 2

> [!question] Build the PMF yourself  
> Flip two fair coins, where one flip does not affect the other. Two heads gives a net $+5$, exactly one head gives $0$, and two tails gives $-3$. Find $E[X]$.

> [!check]- Answer & Why  
> The equally likely outcomes are HH, HT, TH and TT. So $P(5)=1/4$, $P(0)=2/4$, $P(-3)=1/4$. Then $E[X] = 1.25 + 0 - 0.75 = 0.5$. The value $0$ still needs its probability in the PMF, even though its product adds nothing.

#### Misconception 1: "The expected value is the most likely value"

In the die game, the most likely value is $-2$, but $E[X] = +0.5$. They even disagree about gaining or losing. "Most likely" looks only at **which bar is tallest**. Expectation uses **every value and every probability**.

#### Misconception 2: "The expected value must be a value X can take"

The die game can give only $-2$, $1$ or $7$, never $0.5$. An expectation is a balance point, and a seesaw's support can sit where there is no weight.

#### Boundary: it does not forecast one play

$E[X] = 0.5$ does **not** say that your next play will give 0.5, or even that you will probably win. In this game you lose on half of all plays.

It also does not say that a win is "due." If rolls do not affect one another, then after five losses the next play still has the same PMF.

#### Weight trap: use the probability over all plays

A ticket has a $0.02$ chance of reaching a bonus round. **Among those that reach it**, $0.9$ win the prize. A winner nets $+95$, and every other ticket nets $-5$.

> [!question] What weight does $+95$ get?

> [!check]- Answer & Why  
> It gets $0.02 \times 0.9 = 0.018$, not $0.9$. Out of 1,000 tickets, about 20 reach the bonus round and about 18 win.
>
> $E[X] = 95(0.018) + (-5)(0.982) = 1.71 - 4.91 = -3.2$.
>
> Using $0.9$ ignores how rarely the bonus round is reached, which is the same kind of error as ignoring a base rate. $0.9$ is the chance of winning *given* that you reached the round, not the chance of winning overall.

### Exit Check (Production & Transfer)

Answer all three without looking back. Move on when you can give both the number and the reason.

> [!question] 1. Explain the cause  
> A friend asks, "Why should multiplying values by probabilities tell me anything about my average over many plays?" Explain using counts.

> [!check]- Answer & Why  
> The total over many plays is each value times the number of times it occurred, all added. Dividing by the number of plays turns each count into a relative frequency. As plays accumulate under the same conditions, relative frequencies settle near the probabilities. So the average settles near the sum of value times probability.

> [!question] 2. New setting: start from a CDF  
> Let $X$ be the number of replacement parts a repair needs. It can be $0, 1, 2$ or $5$. The cumulative distribution function (CDF), $F(x) = P(X \le x)$, is $F(0)=0.50$, $F(1)=0.80$, $F(2)=0.95$, $F(5)=1.00$.
>
> Find $E[X]$. Then explain why "the next repair will need $E[X]$ parts" is wrong.

> [!check]- Answer & Why  
> Each jump in the CDF is a PMF value: $0.50, 0.30, 0.15, 0.05$.
>
> $E[X] = 0(0.50) + 1(0.30) + 2(0.15) + 5(0.05) = 0.85$.
>
> No repair can need 0.85 parts. It is the average per repair over many repairs with this same distribution. The most likely value for any one repair is $0$. Weighting the CDF values themselves would be wrong, because they are running totals rather than the probabilities of single values.

> [!question] 3. New setting: a protection plan  
> A shop sells a phone protection plan for 300 credits. Assume a $0.08$ chance that the phone needs one repair costing the shop 2,500 credits, and otherwise no repair.
>
> (a) Does the plan pay off for the shop on average?
>
> (b) How large can the repair probability be before the shop starts losing on average?

> [!check]- Answer & Why  
> **(a)** The shop's net is $+300$ with probability $0.92$, and $300 - 2500 = -2200$ with probability $0.08$.
>
> $E[X] = 300(0.92) + (-2200)(0.08) = 276 - 176 = 100$. It pays off on average, although an individual plan can lose 2,200.
>
> **(b)** Call the repair probability $p$:
>
> $300(1-p) + (-2200)p = 300 - 2500p$
>
> This is zero when $p = 0.12$. Above $0.12$, the shop loses on average. The verdict depends on the assumed probability, so that assumption needs evidence.

### Retention Anchors

**Your learning arc:** average of results → grouped by value → weighted by relative frequency → weighted by probability → balance point.

**Core primitives**

- **Weighted average:** multiply each value by its weight, then add. With probabilities as weights, they already total 1.
- **Expectation:** $E[X] = \sum_x x \cdot P(X=x)$.
- **Balance point:** the pulls to the left and right of $E[X]$ are equal.

**Causal edges**

- A larger probability gives a value more weight.
- A value far from the others can move the balance point a lot, even with a small probability.
- Repeated plays under the same conditions → shares settle near probabilities → the average settles near $E[X]$.

**Boundary conditions**

- $E[X]$ is not a forecast of a single play.
- It need not be the most likely value, or a possible value at all.
- A short run can average far from it, as the 10-play result did.
- It is only as good as the PMF. A different die, bag or probability can change the answer.
- It does not tell you how widely results swing from play to play.

## Expectation of a Transformed Value

## Expectation of a Transformed Value

### Advance Organizer

**Goal.** By the end, you can find the long-run average of something *computed from* a random quantity, such as a bill, a cost or a travel time. You can also say when a popular shortcut is safe.

**Refreshers.**

- $x^2$ ("x squared") means $x \times x$.
- The expectation $E[X] = \sum x \cdot P(X = x)$ is the probability-weighted average of the values of $X$, which is also the balance point of its bar chart.

**Two new phrases.**

- A **transformed value** $g(X)$ is what you get by applying a rule $g$ to the number $X$. If $g(x) = x^2$, a load of 3 becomes a cost of 9.
- A **straight-line rule** has the form $g(x) = ax + b$: multiply by a fixed number $a$, then add a fixed number $b$. Its graph is a straight line.

**When this procedure applies.** You have the list of values $X$ can take and their probabilities, but the quantity you care about is $g(X)$. In this unit the list of values is always finite.

### Entry Prediction

A server's **load** $X$ is the number of requests in one minute, counted in hundreds. A minute at load $x$ costs $x^2$ dollars.

| Load $x$ | 1 | 2 | 3 | 10 |
| --- | --- | --- | --- | --- |
| $P(X=x)$ | 0.5 | 0.2 | 0.2 | 0.1 |

The mean load is $E[X] = 2.5$.

> [!question] Entry Prediction  
> Without calculating the full answer, pick one. The long-run average cost per minute is:  
> **A.** exactly $2.5^2 = 6.25$ dollars **B.** less than 6.25 dollars **C.** more than 6.25 dollars  
> Write down your reason.

> [!check]- Answer & Why  
> **C.** It is $13.10, more than twice $6.25. A minute at load 10 is rare, but it costs $100. Squaring makes big loads count far more heavily, and squaring the *average* load misses that.

### Conceptual Why + Worked Example

#### Step 1: Count 1,000 typical minutes

Turn the probabilities into counts out of 1,000, then total the bill.

| Load $x$ | Minutes out of 1,000 | Cost of one such minute $x^2$ | Total cost of those minutes |
| --- | --- | --- | --- |
| 1 | 500 | 1 | 500 |
| 2 | 200 | 4 | 800 |
| 3 | 200 | 9 | 1,800 |
| 10 | 100 | 100 | 10,000 |
| **Sum** | 1,000 |  | **13,100** |

The average cost is $13{,}100 / 1{,}000 = 13.10$ dollars per minute.

#### Step 2: Do the same thing with probabilities

Dividing each row by 1,000 turns "minutes" back into probabilities.

| $x$ | $P(X=x)$ | $g(x)=x^2$ | $g(x)\cdot P(X=x)$ | $x \cdot P(X=x)$ |
| --- | --- | --- | --- | --- |
| 1 | 0.5 | 1 | 0.5 | 0.5 |
| 2 | 0.2 | 4 | 0.8 | 0.4 |
| 3 | 0.2 | 9 | 1.8 | 0.6 |
| 10 | 0.1 | 100 | 10.0 | 1.0 |
| **Sum** | 1.0 |  | $E[X^2] = 13.1$ | $E[X] = 2.5$ |

**Why this works:** squaring relabels each row with a cost. It does not change *how often* that row happens. So each new number keeps its old probability.

In general:

$$
E[g(X)] = \sum_x g(x)\cdot P(X = x)
$$

The order is: **transform each value, weight it, then add.** The expectation you already know is the case $g(x) = x$.

#### Step 3: Compare the two orders

```mermaid
flowchart TD
    D["Table of loads and probabilities"] --> A1["Route A: square each load"]
    A1 --> A2["Weight each cost and add"]
    A2 --> A3["Average cost = 13.10"]
    D --> B1["Route B: weight each load and add"]
    B1 --> B2["Average load = 2.5"]
    B2 --> B3["Square the average = 6.25"]
```

Route A answers "What do I pay on average?" Route B answers "What would I pay for a minute at the average load?" These are different questions.

Watch the notation: $E[X^2]$ means *square first, then average*. $(E[X])^2$ means *average first, then square*.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 400" width="100%" role="img" font-family="sans-serif" font-size="12">  
 <title>Weighted points on the cost curve (svg_diagram)</title>  
 <text x="70" y="20" fill="currentColor" font-size="14">Average of costs vs cost of average (svg_diagram)</text>  
 <text x="70" y="46" fill="currentColor">Round dots are (load, cost) pairs on the curve.</text>  
 <text x="70" y="64" fill="currentColor">Probabilities, left to right: 0.5, 0.2, 0.2, 0.1</text>  
 <line x1="60" y1="350" x2="490" y2="350" stroke="currentColor" />  
 <line x1="60" y1="350" x2="60" y2="80" stroke="currentColor" />  
 <path d="M 60 350 Q 260 350 460 30" fill="none" stroke="`#888888`" stroke-width="2" />  
 <circle cx="100" cy="346.8" r="4" fill="currentColor" />  
 <circle cx="140" cy="337.2" r="4" fill="currentColor" />  
 <circle cx="180" cy="321.2" r="4" fill="currentColor" />  
 <circle cx="460" cy="30" r="4" fill="currentColor" />  
 <line x1="160" y1="350" x2="160" y2="308" stroke="currentColor" stroke-dasharray="4 3" />  
 <circle cx="160" cy="330" r="5" fill="`#2b8cbe`" />  
 <rect x="154" y="302" width="12" height="12" fill="`#d9534f`" />  
 <line x1="160" y1="301" x2="160" y2="262" stroke="`#d9534f`" />  
 <text x="100" y="254" fill="`#d9534f`">E[g(X)] = 13.1 (square marker)</text>  
 <line x1="166" y1="331" x2="246" y2="337" stroke="`#2b8cbe`" />  
 <text x="250" y="341" fill="`#2b8cbe`">g(E[X]) = 6.25 (on the curve)</text>  
 <text x="100" y="367" text-anchor="middle" fill="currentColor">1</text>  
 <text x="140" y="367" text-anchor="middle" fill="currentColor">2</text>  
 <text x="160" y="381" text-anchor="middle" fill="currentColor">2.5</text>  
 <text x="180" y="367" text-anchor="middle" fill="currentColor">3</text>  
 <text x="460" y="367" text-anchor="middle" fill="currentColor">10</text>  
 <text x="52" y="194" text-anchor="end" fill="currentColor">50</text>  
 <text x="52" y="34" text-anchor="end" fill="currentColor">100</text>  
 <text x="300" y="394" text-anchor="middle" fill="currentColor">load x</text>  
 <text x="20" y="200" text-anchor="middle" transform="rotate(-90 20 200)" fill="currentColor">cost (dollars)</text>  
</svg>

The square marker is the weighted average of the four points. The curve bends upward, so this balance point sits **above** the curve.

#### Step 4: Check by simulation

`x ** 2` is Python for $x^2$. The function draws one minute's load with the table's probabilities.

```python
import random

def one_minute():
    r = random.randrange(10)   # 0..9, equally likely
    if r < 5:
        return 1               # 5 chances in 10
    elif r < 7:
        return 2               # 2 chances in 10
    elif r < 9:
        return 3               # 2 chances in 10
    else:
        return 10              # 1 chance in 10

random.seed(7)
trials = 100_000
total_load = 0
total_cost = 0
for t in range(trials):
    x = one_minute()
    total_load += x
    total_cost += x ** 2       # transform inside the loop

mean_load = total_load / trials
print("average load:        ", round(mean_load, 3))
print("average cost:        ", round(total_cost / trials, 3))
print("cost of average load:", round(mean_load ** 2, 3))
```

Output:

```plaintext
average load:         2.496
average cost:         13.032
cost of average load: 6.23
```

The simulated 13.032 is close to the predicted 13.1. The shortcut's 6.23 is nowhere near it, and running more trials will not close that gap, because it computes a different quantity.

#### Step 5: When the rule is a straight line

Now change the price: $3 per hundred requests plus a $2 fixed fee each minute, so $g(x) = 3x + 2$.

| $x$ | $P(X=x)$ | $3x+2$ | $(3x+2)\cdot P(X=x)$ |
| --- | --- | --- | --- |
| 1 | 0.5 | 5 | 2.5 |
| 2 | 0.2 | 8 | 1.6 |
| 3 | 0.2 | 11 | 2.2 |
| 10 | 0.1 | 32 | 3.2 |
| **Sum** | 1.0 |  | **9.5** |

The shortcut gives $3(2.5) + 2 = 9.5$. They match, and here is why they *must*. Each row contributes $(ax+b)\cdot P(X=x)$, so split every row into two pieces and add each kind of piece separately:

$$
E[aX+b] = a\underbrace{\sum x\,P(X=x)}_{E[X]} + b\underbrace{\sum P(X=x)}_{1} = aE[X] + b
$$

This is the **rescaling rule**. The multiplier $a$ factors out of every row. The added $b$ survives whole because the probabilities total 1.

> **Misconception to drop: "Adding a constant leaves the expectation unchanged."** The $2 fee is paid *every* minute, so the average bill rises by exactly $2, from $7.50 to $9.50. Every bar shifts by 2, so the balance point shifts by 2.

### Faded Example

A new service has this load table. A minute at load $x$ costs $x^2$ dollars.

> [!question] Fill the blanks
>
| $x$ | $P(X=x)$ | $x^2$ | $x^2 \cdot P(X=x)$ |
| --- | --- | --- | --- |
| 1 | 0.4 | 1 | 0.4 |
| 2 | 0.3 | 4 | ____ |
| 4 | 0.2 | ____ | ____ |
| 6 | 0.1 | ____ | ____ |
>
> 1. $E[X^2] =$ ____
> 2. Given $E[X] = 2.4$, find $(E[X])^2 =$ ____
> 3. The price changes to $2x^2 + 5$. Treat $X^2$ as the random quantity being rescaled and find $E[2X^2 + 5] =$ ____

> [!check]- Answer & Why  
> Row 2: $4 \times 0.3 = 1.2$. Row 4: $16$ and $16 \times 0.2 = 3.2$. Row 6: $36$ and $36 \times 0.1 = 3.6$.
>
> 1. $E[X^2] = 0.4 + 1.2 + 3.2 + 3.6 = 8.4$. Each cost keeps the probability of the load that produced it.
> 2. $2.4^2 = 5.76$, which is not 8.4.
> 3. $2(8.4) + 5 = 21.8$. The price is a straight-line rule **applied to $X^2$**, so you may rescale $E[X^2]$. You may not rescale $(E[X])^2$: $2(5.76) + 5 = 16.52$ is wrong.

### Boundary Conditions & Failure Modes

| Rule $g(x)$ | Straight line? | Is $E[g(X)] = g(E[X])$ guaranteed? |
| --- | --- | --- |
| $3x + 2$ | Yes | Yes |
| $7 - 2x$ | Yes ($a$ is negative) | Yes |
| $5$ (flat fee) | Yes ($a = 0$) | Yes |
| $x^2$ | No | No |
| $60/x$ | No | No |
| $\min(x, 3)$, the smaller of $x$ and 3 | No (it flattens) | No |

**The error can go either way.** Return to the first load table and bill at most 3 units: $g(x) = \min(x,3)$. The values become 1, 2, 3, 3, so

$$
E[g(X)] = 1(0.5) + 2(0.2) + 3(0.2) + 3(0.1) = 1.8
$$

The shortcut gives $\min(2.5, 3) = 2.5$, which is too **high**. With $x^2$ it was too low.

> **Misconception to drop: "$E[g(X)]$ equals $g(E[X])$ for every $g$."** One counterexample, $13.1 \neq 6.25$, is enough to defeat an "always" claim.

**A match can be a coincidence of the data.** If $X$ is always 3, then $E[X^2] = 9 = (E[X])^2$. One matching example does not prove the shortcut. Only the straight-line argument above covers every distribution.

**Assumptions to state.**

- The probabilities must be right for the period you care about. If day and night loads differ, a daytime table does not describe the whole day.
- The formula needs no assumption that one minute's load is independent of the next. It uses only the probabilities for a single minute.

### Exit Check (Unassisted Problem & Transfer)

Close the sections above and work these on paper.

> [!question] Problem 1: batch processing  
> A worker receives $X$ files per batch.
>
| $x$ | 2 | 4 | 9 |
| --- | --- | --- | --- |
| $P(X=x)$ | 0.5 | 0.3 | 0.2 |
>
> A batch needs $x^2$ MB of memory.  
> (a) Find $E[X]$.  
> (b) Find the average memory per batch.  
> (c) A colleague squares your answer to (a). What do they get, and what is wrong with it?  
> (d) Processing time is $5x + 20$ seconds. Find its expectation two ways.

> [!check]- Answer & Why  
> (a) $2(0.5) + 4(0.3) + 9(0.2) = 1 + 1.2 + 1.8 = 4$ files.
>
> (b) $4(0.5) + 16(0.3) + 81(0.2) = 2 + 4.8 + 16.2 = 23$ MB.
>
> (c) $4^2 = 16$ MB. That is the memory for a batch of average size, not the average memory. It misses how heavily 9-file batches count once squared.
>
> (d) By table: $30(0.5) + 40(0.3) + 65(0.2) = 15 + 12 + 13 = 40$ s. By the rule: $5(4) + 20 = 40$ s. They agree because the rule is a straight line. The fixed 20 s is included in full.

> [!question] Problem 2: transfer  
> A delivery route is 60 km. Each trip is made entirely at 20 km/h or entirely at 60 km/h, each with probability 0.5. A planner says: "The average speed is 40 km/h, so the average trip takes $60/40 = 1.5$ hours." Is this right? Defend your answer with 100 trips.

> [!check]- Answer & Why  
> **No.** Trip time is $g(s) = 60/s$, which is not a straight-line rule.
>
> Out of 100 trips, 50 take $60/20 = 3$ hours and 50 take $60/60 = 1$ hour. The total is $150 + 50 = 200$ hours, so the average is **2 hours**.
>
> The planner computed $g(E[S])$, but the question asks for $E[g(S)]$. A slow trip adds 1.5 hours compared with the planner's figure, while a fast trip saves only 0.5 hours.

### Retention Anchors

**Decision triggers**

- "What is the average *cost, time or size* computed from $X$?" Add a $g(x)$ column, multiply by $P(X=x)$, and add.
- "Is $g$ of the form $ax+b$?" If yes, $aE[X]+b$ is guaranteed. If no, build the table.

**Invariants**

- Transforming the values leaves their probabilities unchanged.
- Probabilities total 1, so an added constant $b$ raises the expectation by exactly $b$.

**Error traps**

- Plugging the mean into a curved or capped rule.
- Reading $E[X^2]$ as $(E[X])^2$.
- Transforming the probability, for example squaring 0.1 along with 10.
- Dropping the fixed fee.
- Treating one matching example as proof.

## Linearity and Indicator Counting

## Linearity and Indicator Counting

### Advance Organizer

**Where you are.** You can find $E[X]$ from the chances of each value, and $E[g(X)]$ for a transformed value. This unit finds the expectation of a **sum**.

**Problem solved.** Some counts have many tangled parts, so listing every value and its chance is painful. You will learn to split such a count into yes/no pieces and add.

**Quick refreshers**

- **Selections:** $\binom{n}{2} = n(n-1)/2$ counts unordered pairs of $n$ things.
- **Birthday experiment:** you found the chance of *at least one* match by counting the complement, "no match".
- **Does knowing B change A?** If $P(A \mid B) \ne P(A)$, events $A$ and $B$ are dependent.
- **Transformed values:** $E[g(X)]$ is the probability-weighted average of $g(x)$, and it need not equal $g(E[X])$.

**Words for this unit.** A **hash table** is a row of numbered **slots**. A rule called a **hash function** picks a slot for each item, called a **key**. A **colliding pair** is two keys in the same slot.

> [!question] Entry Prediction  
> Put 23 keys into 365 slots, each key equally likely to get any slot.
>
> 1. Is the average number of colliding pairs closest to 0.05, 0.7 or 11?
> 2. The pairs share keys, so their collisions can be linked. Can you still add the pairs' chances: yes, no, or only approximately?
>
> Commit to both answers and one reason.

> [!check]- Answer & Why  
> **About 0.7, and yes, exactly.** One particular pair collides with chance only $1/365$, but there are 253 pairs. Adding works because an average of a sum can be regrouped into a sum of averages, whether or not the parts are linked. The table below shows why.

### Concrete-to-Abstract Model

#### Concrete: 3 keys, 2 slots

Call the slots A and B. **Assumption:** all $2^3 = 8$ assignments are equally likely. The outcome `AAB` means keys 1 and 2 are in A and key 3 is in B.

For each pair, write 1 if it collides and 0 if not. Let $N$ be the number of colliding pairs.

| Outcome | Pair 1,2 | Pair 1,3 | Pair 2,3 | $N$ |
| --- | --- | --- | --- | --- |
| AAA | 1 | 1 | 1 | 3 |
| AAB | 1 | 0 | 0 | 1 |
| ABA | 0 | 1 | 0 | 1 |
| ABB | 0 | 0 | 1 | 1 |
| BAA | 0 | 0 | 1 | 1 |
| BAB | 0 | 1 | 0 | 1 |
| BBA | 1 | 0 | 0 | 1 |
| BBB | 1 | 1 | 1 | 3 |
| **Column total** | **4** | **4** | **4** | **12** |

- **Across first:** add each row to get $N$, then average: $12/8 = 1.5$.
- **Down first:** each column gives a chance of $4/8$, and $4/8 + 4/8 + 4/8 = 1.5$.

Both routes add the same 1s in a different order.

These columns **are linked**. Normally $P(\text{2,3 collide}) = 1/2$. But if pairs 1,2 and 1,3 both collide, all three keys share a slot, so pair 2,3 collides with chance 1. The three events are dependent, and the addition still worked.

#### Representational: indicator variables

An **indicator variable** $I_A$ is a random variable that is **1 if event $A$ happens, else 0**. Each pair column above is one.

Its expectation is the chance of its event:

$$
E[I_A] = 1 \cdot P(A) + 0 \cdot (1 - P(A)) = P(A)
$$

**Counting by summing indicators** means writing a count as one indicator per thing that could be counted:

$$
N = I_{12} + I_{13} + I_{23}
$$

```mermaid
flowchart TD
    O["One outcome: AAB"] --> A["I12 = 1"]
    O --> B["I13 = 0"]
    O --> C["I23 = 0"]
    A --> N["Count in this outcome: N = 1"]
    B --> N
    C --> N
    A -. "average over all 8 outcomes" .-> PA["P(1,2 collide) = 1/2"]
    B -. "average over all 8 outcomes" .-> PB["P(1,3 collide) = 1/2"]
    C -. "average over all 8 outcomes" .-> PC["P(2,3 collide) = 1/2"]
    PA --> E["E[N] = 3/2"]
    PB --> E
    PC --> E
```

#### Abstract: linearity of expectation

First, one bridge. You know $E[X] = \sum_x x \, P(X = x)$. Each $P(X = x)$ is a sum of outcome weights. So you may instead visit every outcome, written $\omega$, and add "value times weight":

$$
E[X] = \sum_{\omega} X(\omega) \, P(\omega)
$$

Now take two random variables from the **same experiment**:

$$
E[X + Y] = \sum_{\omega} \big(X(\omega) + Y(\omega)\big) P(\omega) = \sum_{\omega} X(\omega) P(\omega) + \sum_{\omega} Y(\omega) P(\omega) = E[X] + E[Y]
$$

The only moves were multiplying out and reordering an addition. Nothing asked whether knowing $X$ changes the chances for $Y$.

**Linearity of expectation**, the invariant:

$$
E[X_1 + X_2 + \dots + X_n] = E[X_1] + E[X_2] + \dots + E[X_n]
$$

Source check: the MIT course text by Lehman, Leighton and Meyer states that this needs no independence ([section 18.5](https://eng.libretexts.org/Bookshelves/Computer_Science/Programming_and_Computation_Fundamentals/Mathematics_for_Computer_Science_(Lehman_Leighton_and_Meyer)/04%3A_Probability/18%3A_Random_Variables/18.05%3A__Linearity_of_Expectation)). [eng.libretexts.org](https://eng.libretexts.org/Bookshelves/Computer_Science/Programming_and_Computation_Fundamentals/Mathematics_for_Computer_Science_(Lehman_Leighton_and_Meyer)/04%3A_Probability/18%3A_Random_Variables/18.05%3A__Linearity_of_Expectation)

Together with your rescaling rule, this gives $E[aX + bY + c] = aE[X] + bE[Y] + c$ for fixed numbers $a$, $b$, $c$.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: 23 keys, 365 slots

**1. State the model.** All $365^{23}$ assignments are equally likely. *Why:* every chance below depends on this. A real hash function follows a fixed rule, so treating its choices as random is an assumption about the keys and the function.

**2. Say what is counted.** Count colliding **pairs**. *Why:* three keys in one slot make 3 pairs, so "pairs" and "crowded slots" are different counts.

**3. Make one indicator per pair.** There are $\binom{23}{2} = 253$. *Why:* every possible colliding pair gets exactly one column, listed before any key is placed.

**4. Solve one pair alone.** Two keys have $365^2$ equally likely placements, and 365 of them match:

$$
P(\text{this pair collides}) = \frac{365}{365^2} = \frac{1}{365}
$$

*Why the other 21 keys drop out:* they do not affect whether these two match.

**5. Add.**

$$
E[N] = \frac{253}{365} \approx 0.693
$$

In general, $n$ keys and $m$ slots under this model give $E[N] = \binom{n}{2} / m$.

**6. Check by simulation.**

```python
import random

def one_trial(n_keys, n_slots):
    slots = []
    for key in range(n_keys):
        slots.append(random.randrange(n_slots))   # pick slot 0 .. n_slots-1
    pairs = 0
    for i in range(n_keys):
        for j in range(i + 1, n_keys):            # each pair exactly once
            if slots[i] == slots[j]:
                pairs += 1                        # this pair's indicator is 1
    return pairs

random.seed(1)
trials = 100_000
total_pairs = 0
trials_with_a_collision = 0
for t in range(trials):
    pairs = one_trial(23, 365)
    total_pairs += pairs
    if pairs > 0:
        trials_with_a_collision += 1

print("average colliding pairs:", total_pairs / trials)
print("share with at least one:", trials_with_a_collision / trials)
```

Output on Python 3.12.3:

```
average colliding pairs: 0.69241
share with at least one: 0.50708
```

Another Python version might give slightly different digits. The average is close to 0.693 because it equals each count times its relative frequency, added up, and relative frequencies settle as trials accumulate.

**Read the two lines carefully.** $E[N] \approx 0.693$ is an average **count**. $P(N \ge 1) \approx 0.507$ is the birthday **chance**. A trial with 3 pairs adds 3 to the first but only 1 to the second. With 100 keys, $E[N] = 4950/365 \approx 13.6$, which clearly is not a probability.

#### Faded example: shuffled keycards

Four people put their keycards in a box. Each draws one without replacement, and all $4! = 24$ orders are equally likely. Let $M$ be the number who get their own card.

Given: $I_k = 1$ if person $k$ gets their own card, so $M = I_1 + I_2 + I_3 + I_4$.

> [!question] Your steps
>
> 1. Find $P(I_1 = 1)$ by counting orders.
> 2. Are the four events independent? Give a conditional probability as evidence.
> 3. Find $E[M]$.

> [!check]- Answer & Why
>
> 1. Fix person 1's own card. The other three can be arranged in $3! = 6$ ways, so the chance is $6/24 = 1/4$. By symmetry, this holds for each person.
> 2. **No.** If persons 1, 2 and 3 get their own cards, only person 4's card remains. So $P(I_4 = 1 \mid \text{first three match}) = 1$, not $1/4$.
> 3. $E[M] = 4 \times 1/4 = 1$. Linearity uses each person's own chance and needs nothing about the links.
>
> **Full count check:** 9 orders have 0 matches, 8 have 1, 6 have 2 and 1 has 4. So $E[M] = (0 + 8 + 12 + 4)/24 = 1$.

#### Misconception repair

Flip one fair coin. Let $X$ indicate heads and $Y$ indicate tails.

| Outcome | Weight | $X$ | $Y$ | $X+Y$ | $XY$ |
| --- | --- | --- | --- | --- | --- |
| Heads | 0.5 | 1 | 0 | 1 | 0 |
| Tails | 0.5 | 0 | 1 | 1 | 0 |

**Wrong idea 1: "Expectations add only under independence."** Here, learning $X = 1$ drops the chance of $Y = 1$ from 0.5 to 0. Yet $E[X+Y] = 1 = 0.5 + 0.5$.

**Wrong idea 2: "$E[XY]$ always equals $E[X] \times E[Y]$."** $XY$ is always 0, so $E[XY] = 0$. But $E[X] \times E[Y] = 0.25$.

**Why products differ.** $\sum X(\omega) Y(\omega) P(\omega)$ cannot be split into one sum for $X$ and another for $Y$. For indicators, $I_A \times I_B$ is 1 only when both events happen, so

$$
E[I_A I_B] = P(A \text{ and } B)
$$

This equals $P(A) \times P(B)$ exactly when $A$ and $B$ are independent. It can be true, but you must check it.

#### Where the shortcut works and breaks

| You want | Combine separate expectations? |
| --- | --- |
| Sum or difference of finitely many variables | Yes, linked or not |
| Fixed multiples and added constants | Yes |
| Product $E[XY]$ | Not in general |
| Ratio $E[X/Y]$ | Not in general |
| Square $E[X^2]$ | Not in general |

Assumptions can still matter **inside** each term. Linearity needs no independence to add the chances, but finding a particular chance may need it. Sums with endlessly many terms, or a random number of terms, need extra conditions not covered here.

### Exit Check (Production & Transfer)

> [!question] Answer unaided, on paper
>
> 1. **Explain:** why does $E[X+Y] = E[X] + E[Y]$ not require independence?
> 2. **New application:** 3 keys go into 4 slots. Each key is equally likely to get any slot, and the keys are placed independently. Find the expected number of **empty slots**. Say where independence is used.
> 3. **Defend:** a bag holds 2 red and 2 blue balls. Draw two without replacement. Let $X$ indicate "first is red" and $Y$ indicate "second is red". Find $E[X+Y]$ and $E[XY]$. Compare $E[XY]$ with $E[X] \times E[Y]$.

> [!check]- Answer & Why  
> **1.** Expectation is a weighted sum over outcomes. Within each outcome, $X+Y$ is ordinary addition, so the big sum can be regrouped into one sum for $X$ and one for $Y$. No step multiplies probabilities or conditions one variable on the other.
>
> **2.** Make one indicator per **slot**. A given slot is empty when all three keys miss it:
>
> $$
> P(\text{slot empty}) = \left(\tfrac{3}{4}\right)^3 = \tfrac{27}{64}
> $$
>
>
>
> $$
> E[\text{empty slots}] = 4 \times \tfrac{27}{64} = \tfrac{27}{16} \approx 1.69
> $$
>
> Independence of the **keys** justifies multiplying $3/4$ three times. Adding the four slots uses no independence. The slot events are in fact dependent, since all four cannot be empty.
>
> **3.** $P(X=1) = 1/2$. For the second draw, add both paths: $\tfrac12 \cdot \tfrac13 + \tfrac12 \cdot \tfrac23 = \tfrac12$. So $E[X+Y] = 1$.
>
> $E[XY] = P(\text{both red}) = \tfrac12 \cdot \tfrac13 = \tfrac16$, while $E[X] \times E[Y] = \tfrac14$. They differ because drawing a red ball first lowers the chance of red second from $1/2$ to $1/3$.

### Retention Anchors

**Core primitives**

- **Indicator:** 1 if it happens, else 0, with $E[I_A] = P(A)$.
- **Counting:** count = sum of indicators.
- **Linearity:** expectation of a sum = sum of expectations.

**Causal edges**

- Expectation is a weighted sum, so additions can be regrouped.
- Regrouping never uses a link between variables, so independence is not needed.
- Each indicator's expectation is a probability, so an expected count is a sum of probabilities.

**Recipe:** name the things that could be counted → give each an indicator → find each chance under a stated model → add.

**Boundary conditions**

- Do not carry the shortcut over to products.
- An expected count is not the chance of at least one.
- Change the model and the individual chances may change.

## Variance and Standard Deviation

## Variance and Standard Deviation

### Advance Organizer

**Where you are.** You can already compute the **expectation** $E[X]$, the probability-weighted average of a random variable $X$. It tells you where a distribution balances. This unit measures how far the values sit from that balance point.

**Two quick refreshers.**

- **Squares and square roots:** $40^2 = 40 \times 40 = 1600$, and $\sqrt{1600} = 40$ undoes it.
- **Linearity:** the expectation of a sum equals the sum of the expectations, which is also why adding indicator variables counts things on average.

**The problem.** **Latency** is the time a server takes to answer a request, measured here in **milliseconds** (ms, thousandths of a second). These tables are our model of one request to each of two servers.

| Server A: latency $x$ | Requests per 1,000 | $p(x)$ |
| --- | --- | --- |
| 96 ms | 125 | 0.125 |
| 100 ms | 750 | 0.750 |
| 104 ms | 125 | 0.125 |

| Server B: latency $x$ | Requests per 1,000 | $p(x)$ |
| --- | --- | --- |
| 90 ms | 800 | 0.8 |
| 140 ms | 200 | 0.2 |

**Model assumption:** future requests follow these proportions. If conditions change, for example during a traffic surge, the tables may no longer apply.

Both means are 100 ms:

- A: $96(0.125) + 100(0.75) + 104(0.125) = 100$
- B: $90(0.8) + 140(0.2) = 100$

> [!question] Entry Prediction  
> A **deviation** is a value minus the mean. Server B's deviations are $90 - 100 = -10$ and $140 - 100 = +40$.
>
> Before reading on, commit to an answer: is B's probability-weighted average deviation **positive** (because the slow requests are far out), **negative** (because fast requests are more common), or **zero**? Why?

> [!check]- Answer & Why  
> It is **zero**: $0.8(-10) + 0.2(+40) = -8 + 8 = 0$.
>
> The mean is the balance point. The many small misses on the left exactly offset the few large misses on the right. A number that is zero here cannot tell you how spread out B is.

---

### Concrete-to-Abstract Model

#### 1. Concrete: run the experiment

This script draws 100,000 requests from each table. `random.choices` picks a value in proportion to the weights and returns a list, so `[0]` takes the single item out.

```python
import random

random.seed(7)
n = 100_000

def server_a():
    return random.choices([96, 100, 104], weights=[125, 750, 125])[0]

def server_b():
    return random.choices([90, 140], weights=[800, 200])[0]

for name, one_trial in [("A", server_a), ("B", server_b)]:
    total = 0
    signed = 0
    squared = 0
    for _ in range(n):
        x = one_trial()
        total += x                  # for the average latency
        signed += x - 100           # deviation, sign kept
        squared += (x - 100) ** 2   # deviation, squared
    print(name, total / n, signed / n, squared / n)
```

Run it. The three printed averages should be close to these values, though not exactly equal to them:

| Server | Average latency | Average deviation | Average **squared** deviation |
| --- | --- | --- | --- |
| A | 100 | 0 | 4 |
| B | 100 | 0 | 400 |

Only the last column separates the servers.

The script draws each request without regard to earlier ones. That is a choice made for this simulation. Calculating the spread of **one** request from its table needs no independence assumption.

#### 2. Representational: see the squares

A **squared deviation** $(x - \text{mean})^2$ can be drawn as a square whose side is the distance from the mean.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 420" width="100%" role="img" aria-label="Variance as weighted square area (svg_diagram)" font-family="sans-serif" font-size="13">  
<title>Variance as weighted square area (svg_diagram)</title>  
<text x="20" y="28" fill="currentColor" font-weight="bold">Server B: a square on each deviation (svg_diagram)</text>  
<rect x="160" y="50" width="240" height="240" fill="currentColor" fill-opacity="0.10" stroke="currentColor" />  
<rect x="100" y="230" width="60" height="60" fill="currentColor" fill-opacity="0.30" stroke="currentColor" />  
<text x="280" y="140" text-anchor="middle" fill="currentColor">side 40 ms</text>  
<text x="280" y="160" text-anchor="middle" fill="currentColor">area 1600 ms²</text>  
<text x="280" y="180" text-anchor="middle" fill="currentColor">0.2 × 1600 = 320</text>  
<text x="95" y="202" text-anchor="middle" fill="currentColor">area 100 ms²</text>  
<text x="95" y="220" text-anchor="middle" fill="currentColor">0.8 × 100 = 80</text>  
<line x1="40" y1="290" x2="480" y2="290" stroke="currentColor" stroke-width="2" />  
<text x="100" y="308" text-anchor="middle" fill="currentColor">90</text>  
<text x="160" y="308" text-anchor="middle" fill="currentColor">100 (mean)</text>  
<text x="400" y="308" text-anchor="middle" fill="currentColor">140</text>  
<text x="20" y="348" fill="currentColor" font-weight="bold">Server A (same scale)</text>  
<rect x="136" y="366" width="24" height="24" fill="currentColor" fill-opacity="0.30" stroke="currentColor" />  
<rect x="160" y="366" width="24" height="24" fill="currentColor" fill-opacity="0.30" stroke="currentColor" />  
<line x1="40" y1="390" x2="480" y2="390" stroke="currentColor" stroke-width="2" />  
<text x="134" y="408" text-anchor="middle" fill="currentColor">96</text>  
<text x="160" y="408" text-anchor="middle" fill="currentColor">100</text>  
<text x="188" y="408" text-anchor="middle" fill="currentColor">104</text>  
<text x="210" y="380" fill="currentColor">0.125 × 16 + 0.125 × 16 = 4</text>  
</svg>

Think back to histograms, where bar area shows proportion. Moving area farther from the balance point makes these squares larger.

#### 3. Abstract: name the invariant

Write $\mu$ (the Greek letter "mu") as a short name for $E[X]$.

The **variance** of $X$ is the expected squared deviation from the mean:

$$
\text{Var}(X) = E\big[(X-\mu)^2\big] = \sum_x (x-\mu)^2\,p(x)
$$

This is $E[g(X)]$, which you already know, with $g(x) = (x-\mu)^2$: transform each value, then take the weighted average.

Squaring makes latency units into **ms²**, which is not a length of time. The square root brings us back to ms. The result is the **standard deviation** (SD), written $\sigma$ (the Greek letter "sigma"):

$$
\sigma = \sqrt{\text{Var}(X)}
$$

So A has $\sigma = \sqrt{4} = 2$ ms, and B has $\sigma = \sqrt{400} = 20$ ms.

#### 4. A second route to the same number

Because $\mu$ is a fixed number, linearity gives:

$$
E[(X-\mu)^2] = E[X^2 - 2\mu X + \mu^2] = E[X^2] - 2\mu E[X] + \mu^2
$$

Since $E[X] = \mu$, the last two terms become $-2\mu^2 + \mu^2 = -\mu^2$. Therefore:

$$
\text{Var}(X) = E[X^2] - (E[X])^2
$$

You saw earlier that $E[g(X)]$ and $g(E[X])$ can differ. For squaring, the gap between them **is** the variance.

```mermaid
flowchart TD
  A["PMF: values x with probabilities p(x)"] --> B["Mean: add x times p(x)"]
  B --> C["Deviation: x minus mean"]
  C --> D["Square each deviation"]
  D --> E["Weight by p(x) and add: variance"]
  E --> F["Square root: standard deviation"]
  A --> G["Add x squared times p(x)"]
  G --> H["Subtract the mean squared"]
  B --> H
  H -. "same number" .-> E
```

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: Server B

**Step 1: find the mean.** Every deviation is measured from it.

$$
\mu = 90(0.8) + 140(0.2) = 72 + 28 = 100 \text{ ms}
$$

**Steps 2 to 4: build one row per value.**

| $x$ | $p(x)$ | Step 2: $x-\mu$ | Step 3: $(x-\mu)^2$ | Step 4: $(x-\mu)^2 p(x)$ |
| --- | --- | --- | --- | --- |
| 90 | 0.8 | $-10$ | 100 | 80 |
| 140 | 0.2 | $+40$ | 1600 | 320 |
| **Total** | 1.0 |  |  | **400 ms²** |

- **Why subtract?** Spread is about position relative to the center.
- **Why square?** It removes the sign and gives far misses extra influence.
- **Why multiply by $p(x)$?** A common miss must count more than a rare one. Ignoring the weights gives $(100 + 1600)/2 = 850$, which is wrong. It is the same kind of mistake as ignoring base rates.

**Step 5: take the square root** to return to ms: $\sigma = \sqrt{400} = 20$ ms.

**Step 6: check by the second route.** Square the **values**, then weight them.

$$
E[X^2] = 8100(0.8) + 19600(0.2) = 6480 + 3920 = 10400
$$

$$
10400 - 100^2 = 400 \checkmark
$$

**Interpretation:** an SD of 20 ms describes the scale of B's typical misses from its 100 ms mean, with large misses counting extra.

It is **not** the plain average distance, which here is $0.8(10) + 0.2(40) = 16$ ms. That is also a valid measure of spread, but a different one. Nor is the SD the largest miss, which is 40 ms.

#### Faded example: Server D

Server D has mean $7 + 60 + 33 = 100$ ms.

> [!question] Complete the table
>
| $x$ | $p(x)$ | $x-\mu$ | $(x-\mu)^2$ | $(x-\mu)^2 p(x)$ |
| --- | --- | --- | --- | --- |
| 70 | 0.1 | $-30$ | ? | ? |
| 100 | 0.6 | ? | ? | ? |
| 110 | 0.3 | ? | ? | ? |
>
> Then find the variance and SD with units, and check the variance with $E[X^2] - \mu^2$.

> [!check]- Answer & Why
>
| $x$ | $p(x)$ | $x-\mu$ | $(x-\mu)^2$ | $(x-\mu)^2 p(x)$ |
| --- | --- | --- | --- | --- |
| 70 | 0.1 | $-30$ | 900 | 90 |
| 100 | 0.6 | 0 | 0 | 0 |
| 110 | 0.3 | $+10$ | 100 | 30 |
>
> $\text{Var}(X) = 120$ ms² and $\sigma = \sqrt{120} \approx 10.95$ ms.
>
> Check: $E[X^2] = 490 + 6000 + 3630 = 10120$, and $10120 - 10000 = 120$.
>
> **Why:** the value at the mean adds nothing to the variance, but its probability still matters. The 0.6 sitting at the center leaves only 0.4 to be spread away from it.

#### Misconception 1: "Variance is the average signed deviation"

It cannot be. For **every** random variable with a finite list of values:

$$
E[X - \mu] = E[X] - \mu = 0
$$

The average signed deviation is 0 for A, B, D and any other such table, however spread out. Variance averages the **squared** deviations. It is never negative, and it equals 0 only when all the probability sits on one value.

#### Misconception 2: "Equal means imply similar behaviour"

Suppose a request fails if it takes **more than** 120 ms.

- Server A: $P(X > 120) = 0$
- Server B: $P(X > 120) = 0.2$, or 200 failures per 1,000 requests

The means are identical, yet users of these servers would have very different experiences.

#### Where the summary breaks: equal variance too

Now meet Server C, the mirror image of B:

| Server | Values (probability) | Mean | Variance | $P(X > 120)$ |
| --- | --- | --- | --- | --- |
| B | 90 (0.8), 140 (0.2) | 100 | 400 | 0.2 |
| C | 60 (0.2), 110 (0.8) | 100 | 400 | 0 |

B has occasional **slow** requests. C has occasional **fast** ones. Squaring erased the direction. Mean and variance are two summaries of a distribution, not the whole distribution. When a threshold matters, go back to the PMF.

---

### Exit Check (Production & Transfer)

> [!question] Do all three parts without looking back  
> **1. Explain.** Why can't the average signed deviation measure spread? Why does the SD have the same units as $X$?
>
> **2. Compute.** Delivery time $X$ on Route P is 20 minutes with probability 0.5, 35 minutes with probability 0.4, and 60 minutes with probability 0.1. Find the variance from the definition, check it with $E[X^2] - (E[X])^2$, and interpret the SD.
>
> **3. Transfer.** Route Q takes 15, 30 or 45 minutes, each with probability $\tfrac13$. A delivery is late if it takes **more than** 45 minutes. Compare the two routes' means, variances and chances of being late. Would your choice change if "late" meant **45 minutes or more**?

> [!check]- Answer & Why  
> **1.** Positive and negative deviations cancel exactly, because $E[X-\mu] = \mu - \mu = 0$. Variance is in squared units, and taking the square root returns the original units.
>
> **2.** $\mu = 10 + 14 + 6 = 30$ minutes.
>
| $x$ | $p(x)$ | $x-\mu$ | $(x-\mu)^2$ | weighted |
| --- | --- | --- | --- | --- |
| 20 | 0.5 | $-10$ | 100 | 50 |
| 35 | 0.4 | $+5$ | 25 | 10 |
| 60 | 0.1 | $+30$ | 900 | 90 |
>
> $\text{Var}(X) = 150$ minutes².
>
> Check: $E[X^2] = 200 + 490 + 360 = 1050$, and $1050 - 900 = 150$.
>
> $\sigma = \sqrt{150} \approx 12.2$ minutes. This is the scale of a typical miss from the 30-minute mean, with large misses counting extra. It is not a maximum or a guaranteed range. Notice that the rare 60-minute trip supplies 90 of the 150.
>
> **3.** Route Q has mean $(15+30+45)/3 = 30$ and variance $(225+0+225)/3 = 150$. Both summaries match Route P.
>
| Late rule | Route P | Route Q | Better choice |
| --- | --- | --- | --- |
| more than 45 | 0.1 | 0 | Q |
| 45 or more | 0.1 | $\tfrac13$ | P |
>
> **Why:** equal mean and variance do not fix the shape. The better route depends on exactly which outcomes count as late, so you need the PMF. These answers also assume that the stated probabilities describe the trip you are about to make.

If you missed part 2, redo the Server D table from a blank page. If you missed part 3, redraw both PMFs as bar charts and shade the late outcomes under each rule.

---

### Retention Anchors

**Core primitives**

- **Squared deviation:** $(x-\mu)^2$
- **Variance:** $\text{Var}(X) = \sum_x (x-\mu)^2 p(x)$, in squared units
- **Standard deviation:** $\sigma = \sqrt{\text{Var}(X)}$, in original units
- **Check:** $\text{Var}(X) = E[X^2] - (E[X])^2$

**Causal edges**

- Signed deviations cancel → square them before averaging.
- Squaring → far values have a strong influence, and direction is lost.
- Squared units → take the square root for an interpretable scale.

**Boundary conditions**

- The results describe the PMF you assumed. A wrong or outdated model gives a misleading spread.
- SD is not the plain average distance or the largest distance.
- SD alone does not tell you what fraction of outcomes lies near the mean.
- Equal means and variances can hide different shapes and different threshold risks.

## Two Variables: Joint Tables and Sums

## Two Variables: Joint Tables and Sums

### Advance Organizer

**Where you are.** You can describe one random variable with a PMF, a mean $E[X]$ and a variance. This unit handles **two** variables measured on the same trial.

**Refreshers**

- **Does Knowing B Change A?** A is independent of B when $P(A \mid B) = P(A)$, so learning that B happened leaves the chance of A unchanged.
- **Variance and Standard Deviation.** Variance is the probability-weighted average of squared distance from the mean, and standard deviation is its square root.

**Problem solved.** Totals are everywhere: two dice, two delays, two costs. Means of totals are easy to add. Spread is different, because it depends on how the two values behave **together**.

> [!question] Entry Prediction  
> All dice here are fair and six-sided. Game A: roll one die and **double** it. Game B: roll two dice and **add** them.  
> Both totals average 7. Which has the larger variance, or are they equal? Write your answer and one causal reason before continuing.

> [!check]- Answer & Why  
> Game A has the larger variance, exactly twice that of Game B.  
> When you double, a high roll counts twice and nothing can offset it. When you use two dice, a high roll on one is often paired with a middle or low roll on the other, so totals bunch near 7. The next section counts this.

### Concrete-to-Abstract Model

#### 1. Count both games

Let $X$ be the first die and $Y$ the second. There are 36 equally likely outcomes for two rolls. For comparison, Game A is also written out of 36.

| Total $t$ | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Ways for $2X$ | 6 | 0 | 6 | 0 | 6 | 0 | 6 | 0 | 6 | 0 | 6 |
| Ways for $X+Y$ | 1 | 2 | 3 | 4 | 5 | 6 | 5 | 4 | 3 | 2 | 1 |
| $(t-7)^2$ | 25 | 16 | 9 | 4 | 1 | 0 | 1 | 4 | 9 | 16 | 25 |

Multiply each squared distance by its number of ways, add, and divide by 36:

$$
\text{Var}(2X) = \frac{420}{36} \approx 11.67 \qquad \text{Var}(X+Y) = \frac{210}{36} \approx 5.83
$$

#### 2. Cross-check by simulation

Run this. The two printed values should land near 11.67 and 5.83.

```python
import random

def variance(values):
    mean = sum(values) / len(values)
    total = 0
    for v in values:
        total += (v - mean) ** 2
    return total / len(values)

random.seed(1)
doubled = []
summed = []
for trial in range(100000):
    x = random.randint(1, 6)
    y = random.randint(1, 6)
    doubled.append(2 * x)
    summed.append(x + y)

print("doubled:", variance(doubled))
print("summed: ", variance(summed))
```

#### 3. See the structure

A **joint table** lists $P(X = x \text{ and } Y = y)$ for every pair of values. Each pair gets one **cell**.

Compare the table for two dice with the table for one die read twice.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 430 236" role="img" aria-label="(svg_diagram) Two joint tables with the same margins but different cells">  
<title>(svg_diagram) Same margins, different joint tables</title>  
<g font-family="sans-serif" font-size="13" fill="`#808080`" text-anchor="middle">  
<text x="112" y="20">(svg_diagram) Two dice: X, Y</text>  
<text x="112" y="40">every cell 1/36</text>  
<text x="318" y="20">One die twice: X, X</text>  
<text x="318" y="40">diagonal 1/6, rest 0</text>  
<text x="112" y="218">X: 1 to 6</text>  
<text x="318" y="218">X: 1 to 6</text>  
<text x="22" y="128">Y</text>  
<text x="228" y="128">X</text>  
</g>  
<rect x="40" y="52" width="144" height="144" fill="`#4a7bd0`" fill-opacity="0.3" />  
<g fill="`#d0704a`">  
<rect x="246" y="52" width="24" height="24" />  
<rect x="270" y="76" width="24" height="24" />  
<rect x="294" y="100" width="24" height="24" />  
<rect x="318" y="124" width="24" height="24" />  
<rect x="342" y="148" width="24" height="24" />  
<rect x="366" y="172" width="24" height="24" />  
</g>  
<path stroke="`#808080`" stroke-width="1" fill="none" d="M40 52H184M40 76H184M40 100H184M40 124H184M40 148H184M40 172H184M40 196H184M40 52V196M64 52V196M88 52V196M112 52V196M136 52V196M160 52V196M184 52V196M246 52H390M246 76H390M246 100H390M246 124H390M246 148H390M246 172H390M246 196H390M246 52V196M270 52V196M294 52V196M318 52V196M342 52V196M366 52V196M390 52V196" />  
</svg>

The **margins** are the row totals and column totals, traditionally written in the edges of the table. Each margin is the PMF of one variable on its own.

In **both** pictures every row and every column totals $\tfrac{1}{6}$. The insides are completely different. So the margins alone do not tell you how two variables move together.

#### 4. Independent random variables

$X$ and $Y$ are **independent** when **every** cell equals the product of its two margins:

$$
P(X = x \text{ and } Y = y) = P(X = x) \times P(Y = y) \quad \text{for all } x, y
$$

- For two dice, each cell is $\tfrac{1}{36} = \tfrac16 \times \tfrac16$. All pass. This rests on an explicit assumption: neither roll affects the other.
- For one die read twice, the cell (1, 1) is $\tfrac16$, not $\tfrac1{36}$. One failing cell is a counterexample, so the pair is dependent.

#### 5. The two variance rules

**Scaling.** $\text{Var}(aX) = a^2\,\text{Var}(X)$.

Multiplying by $a$ multiplies the mean by $a$, so every distance from the mean is also multiplied by $a$. Squaring turns that into $a^2$. A shift $+b$ moves values and mean together, so $\text{Var}(aX + b) = a^2\,\text{Var}(X)$.

**Check:** one die has variance $\tfrac{35}{12}$, and $4 \times \tfrac{35}{12} \approx 11.67$. ✓

**Sums.** Let $D = X - E[X]$ and $F = Y - E[Y]$ be the two distances from the means. The total's distance from its mean is $D + F$. Square it and average:

$$
\text{Var}(X+Y) = \text{Var}(X) + 2\,E[DF] + \text{Var}(Y)
$$

$E[DF]$ is the **cross term**: multiply $D \times F$ in each cell, weight by the cell's probability, and add. It is positive when the variables tend to be high together, and negative when one tends to be high while the other is low.

Under independence each cell weight splits into $P(x) \times P(y)$, so the cross term splits too:

$$
E[DF] = \Big(\sum_x P(x)\,d\Big)\Big(\sum_y P(y)\,f\Big) = 0 \times 0
$$

Each bracket is zero because the mean is the balance point. Therefore, **for independent variables**:

$$
\text{Var}(X+Y) = \text{Var}(X) + \text{Var}(Y)
$$

**Check:** $\tfrac{35}{12} + \tfrac{35}{12} \approx 5.83$. ✓

```mermaid
flowchart TD
    J["Joint table: probability in every cell"] --> M["Margins: total each row and column"]
    M --> T{"Does every cell equal row total x column total?"}
    T -->|"Yes, all cells"| I["Independent: add the two variances"]
    T -->|"No, at least one cell"| D["Dependent: find the PMF of X + Y from the cells, then its variance"]
```

### Worked → Faded Practice + Misconception Repair

#### Worked example: drinks and snacks

Out of 100 customers, $X$ is the number of drinks bought and $Y$ the number of snacks. Each count divided by 100 is a probability.

|  | $Y=0$ | $Y=1$ | $Y=2$ | Row total |
| --- | --- | --- | --- | --- |
| $X=0$ | 30 | 15 | 5 | 50 |
| $X=1$ | 10 | 15 | 25 | 50 |
| Column total | 40 | 30 | 30 | 100 |

**Step 1: read the margins**, because each variable's mean and variance use only its own PMF. $X$ has probabilities 0.5, 0.5. $Y$ has probabilities 0.4, 0.3, 0.3.

**Step 2: means and variances.**

- $E[X] = 0.5$ and $\text{Var}(X) = 0.5(0.25) + 0.5(0.25) = 0.25$
- $E[Y] = 0.3(1) + 0.3(2) = 0.9$
- $\text{Var}(Y) = 0.4(0.81) + 0.3(0.01) + 0.3(1.21) = 0.69$

**Step 3: test independence cell by cell.**

| Cell $(x, y)$ | Row × column | Actual | Match? |
| --- | --- | --- | --- |
| (0, 0) | 0.5 × 0.4 = 0.20 | 0.30 | No |
| (0, 1) | 0.5 × 0.3 = 0.15 | 0.15 | Yes |
| (0, 2) | 0.5 × 0.3 = 0.15 | 0.05 | No |
| (1, 0) | 0.5 × 0.4 = 0.20 | 0.10 | No |
| (1, 1) | 0.5 × 0.3 = 0.15 | 0.15 | Yes |
| (1, 2) | 0.5 × 0.3 = 0.15 | 0.25 | No |

The variables are dependent. Notice that two cells pass anyway, so one matching cell proves nothing.

**Step 4: see the direction with Filter, Then Recount.** Keep only the $X=1$ row: $P(Y=2 \mid X=1) = 25/50 = 0.50$, compared with $P(Y=2) = 0.30$. Knowing about the drink changes the snack probabilities.

Do not flip the condition. Filtering to the $Y=2$ column instead gives $P(X=1 \mid Y=2) = 25/30 \approx 0.83$. It has a different reference whole, so it is a different number.

**Step 5: the total $S = X + Y$.** Add the cells that give the same total.

| $s$ | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| $P(S=s)$ | 0.30 | 0.15 + 0.10 = 0.25 | 0.05 + 0.15 = 0.20 | 0.25 |

$E[S] = 0.25 + 0.40 + 0.75 = 1.40$, which equals $0.5 + 0.9$. Means add even under dependence.

$$
\text{Var}(S) = 0.30(1.96) + 0.25(0.16) + 0.20(0.36) + 0.25(2.56) = 1.34
$$

But $\text{Var}(X) + \text{Var}(Y) = 0.94$. The gap of 0.40 is twice the cross term: more drinks tends to come with more snacks, which stretches the totals apart.

#### Faded practice: you finish it

|  | $Y=0$ | $Y=1$ | Row total |
| --- | --- | --- | --- |
| $X=0$ | 0.10 | 0.40 | 0.50 |
| $X=1$ | 0.40 | 0.10 | 0.50 |
| Column total | 0.50 | 0.50 | 1.00 |

Given: $E[X] = E[Y] = 0.5$ and $\text{Var}(X) = \text{Var}(Y) = 0.25$.

> [!question] Your steps
>
> 1. Test cell (0, 0) for independence.
> 2. Build the PMF of $S = X + Y$.
> 3. Find $\text{Var}(S)$ and compare it with 0.50. Explain the direction of the gap.
> 4. Find $\text{Var}(3X - 2)$.

> [!check]- Answer & Why
>
> 1. $0.5 \times 0.5 = 0.25$, but the cell is 0.10. One failure is enough: dependent.
> 2. $P(S=0) = 0.10$, $P(S=1) = 0.80$, $P(S=2) = 0.10$.
> 3. $E[S] = 1$, so $\text{Var}(S) = 0.10(1) + 0.80(0) + 0.10(1) = 0.20$. This is **below** 0.50 because a high $X$ usually comes with a low $Y$. They offset each other, and totals bunch at 1.
> 4. $3^2 \times 0.25 = 2.25$. The $-2$ shifts every value and the mean equally, so it adds no spread.

#### Misconception repair

**"Var(X + Y) always equals Var(X) + Var(Y)."** Let $X$ be a die and $Y = 7 - X$. The total is **always 7**, so its variance is 0. Yet $\text{Var}(X) + \text{Var}(Y) \approx 5.83$. The rule needs a justification for the cross term being zero, and independence is one.

**"X + X spreads like two independent copies."** $X$ and $Y$ can have identical PMFs and still be different variables. $X + X$ is $2X$, with variance $4\,\text{Var}(X)$. An independent sum $X + Y$ has variance $2\,\text{Var}(X)$, because the second die can offset the first.

**Boundary: the reverse claim is false.** Variances adding does not prove independence. Let $X$ be $-1, 0, 1$ with equal chances and $Y = X^2$. Then $Y$ is completely determined by $X$, yet the cross term works out to zero. Test independence with the cells, not with variances.

### Exit Check (Production & Transfer)

Work all three without looking back.

> [!question] 1. Explain the cause  
> In two or three sentences, explain to a classmate why doubling one die spreads totals more than adding two independent dice, even though both average 7.

> [!check]- Answer & Why  
> A good answer says that doubling makes the second amount copy the first, so a high value is always reinforced and a low value too. With independent dice, a high first roll can be paired with any second roll, often a middle or low one. That partial offsetting puts more probability near 7, giving variance 5.83 instead of 11.67.

> [!question] 2. New game  
> Roll a fair die $X$. Separately flip a fair coin, with $Y = 1$ for heads and $0$ for tails. The score is $S = 2X + 10Y$. Find $E[S]$, $\text{Var}(S)$ and the standard deviation. State the assumption you used.

> [!check]- Answer & Why  
> $E[S] = 2(3.5) + 10(0.5) = 12$. Means add with or without independence.  
> Assume the die and coin do not affect each other. Then the variances of $2X$ and $10Y$ add:  
> $\text{Var}(S) = 4 \times \tfrac{35}{12} + 100 \times 0.25 \approx 11.67 + 25 = 36.67$.  
> The standard deviation is $\sqrt{36.67} \approx 6.06$. Add variances first and take the square root last, because standard deviations do not add this way.

> [!question] 3. Two servers, one network  
> $X = 1$ if server A fails today and $Y = 1$ if server B fails, otherwise 0.
>
|  | $Y=0$ | $Y=1$ |
| --- | --- | --- |
| $X=0$ | 0.85 | 0.05 |
| $X=1$ | 0.05 | 0.05 |
>
> A colleague says: "Each fails with probability 0.1, so both fail with probability 0.01, and the variance of the number of failures is $0.09 + 0.09 = 0.18$." Check both claims and name a plausible cause of any error.

> [!check]- Answer & Why  
> The margins are indeed 0.1 each. But $P(\text{both}) = 0.05$, five times the claimed 0.01, so the servers are dependent.  
> $S = X + Y$ takes values 0, 1, 2 with probabilities 0.85, 0.10, 0.05, so $E[S] = 0.2$.  
> $\text{Var}(S) = 0.85(0.04) + 0.10(0.64) + 0.05(3.24) = 0.26$, not 0.18.  
> A **common cause**, such as the shared network going down, would make failures arrive together. The table shows the dependence, but it cannot by itself prove which cause produced it.

### Retention Anchors

**Core primitives**

- A **joint table** gives a probability to every pair of values.
- **Margins** give each variable's own PMF.
- **Independence** means every cell equals row total × column total.

**Causal edges**

- Margins do not determine the inside of the table.
- Scaling by $a$ scales distances by $a$, so variance scales by $a^2$.
- Independence makes the cross term zero, so variances add.
- Moving together makes the cross term positive and the total spread larger. Opposite movement makes it negative and the spread smaller.

**Boundary conditions**

- $E[X+Y] = E[X] + E[Y]$ needs no independence.
- $\text{Var}(aX + b) = a^2\,\text{Var}(X)$ holds for any random variable with a finite list of values.
- $\text{Var}(X+Y) = \text{Var}(X) + \text{Var}(Y)$ can fail when the variables move together or in opposite directions.
- Matching variances do not prove independence.

## Why Your Simulations Worked: Law of Large Numbers

## Why Your Simulations Worked: Law of Large Numbers

### Advance Organizer

In chapter 1 you flipped and rolled in code, and the relative frequency (successes divided by trials) settled down as the trials piled up. This unit explains **why it settled**, **how fast**, and **when it won't**.

Three short refreshers:

- **Histograms and area:** each bar's share shows what proportion of results landed in that bin, and all the shares add to 1.
- **Long-run frequency:** repeating a random trial many times gives a success proportion that tends to steady.
- **"At least one" with independent trials:** when one trial doesn't change the chances for another, their probabilities multiply.
- **Sums of random variables:** means always add, and variances add when the variables are independent.

Words used in this unit:

| Term | Plain meaning | Coin example |
| --- | --- | --- |
| **Sample** | one batch of $n$ trials | 10 flips |
| **Sample mean** $\bar X_n$ ("X-bar") | add the batch's $n$ results, divide by $n$ | share of heads |
| $\mu$ ("mu") | expected value of **one** trial | 0.5 |
| $\sigma$ ("sigma") | standard deviation (SD) of **one** trial | 0.5 |
| **Wobble** | informal word for how much a result varies from batch to batch; we measure it with SD |  |

For the coin, score each flip $X = 1$ for heads and $0$ for tails. Then $\mu = 0.5$, the variance is $0.5(1-0.5)^2 + 0.5(0-0.5)^2 = 0.25$, and $\sigma = \sqrt{0.25} = 0.5$.

> [!question] Entry Prediction  
> You flip a fair coin 100 times, then in a new experiment 10,000 times (100 times more).
>
> 1. The typical gap between the **share** of heads and 0.5 becomes: about 100 times smaller, about 10 times smaller, or unchanged?
> 2. The typical gap between the **number** of heads and half the flips becomes: smaller, unchanged, or bigger?
>
> Write both answers down before opening.

> [!check]- Answer & Why
>
> 1. **About 10 times smaller.** Independent wobbles partly cancel, but only at a square-root rate, and $\sqrt{100} = 10$.
> 2. **About 10 times bigger.** The typical gap grows from about 5 heads to about 50. The share still tightens because you divide that gap by a number that grew 100 times.
>
> If you missed either one, good: the rest of the unit builds exactly this.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Count every outcome by hand

A sample mean is **itself a random variable**: it is a rule that turns the outcome of a whole batch into one number. Run a new batch and you may get a new number. So it has a PMF, an expectation and an SD.

For 4 fair flips there are $2^4 = 16$ equally likely sequences:

| Heads | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| Sample mean $\bar X_4$ | 0 | 0.25 | 0.50 | 0.75 | 1 |
| Sequences | 1 | 4 | 6 | 4 | 1 |
| Squared gap from 0.5 | 0.25 | 0.0625 | 0 | 0.0625 | 0.25 |

Weight each squared gap by its number of sequences:

$$
\text{Var}(\bar X_4)=\frac{1(0.25)+4(0.0625)+6(0)+4(0.0625)+1(0.25)}{16}=\frac{1}{16}
$$

So the SD of $\bar X_4$ is $\sqrt{1/16} = 0.25$.

Doing the same for 1 and 2 flips gives a pattern:

| Flips $n$ | Variance of the mean | SD of the mean | Compare with $\sigma = 0.5$ |
| --- | --- | --- | --- |
| 1 | $1/4$ | 0.500 | $0.5/\sqrt1$ |
| 2 | $1/8$ | 0.354 | $0.5/\sqrt2$ |
| 4 | $1/16$ | 0.250 | $0.5/\sqrt4$ |

Four times as many flips cut the SD **in half**, not to a quarter.

#### Step 2: Simulate what is too big to count

This script runs 10,000 batches for each batch size.

```python
import random

random.seed(1)

def proportion_of_heads(n):              # one batch of n flips
    heads = 0
    for flip in range(n):
        if random.random() < 0.5:
            heads = heads + 1
    return heads / n                     # the sample mean

for n in [10, 100, 1000]:
    means = []
    for experiment in range(10000):
        means.append(proportion_of_heads(n))

    average = sum(means) / len(means)
    total = 0
    for m in means:
        total = total + (m - average) ** 2
    sd = (total / len(means)) ** 0.5     # power 0.5 = square root

    near = 0
    for m in means:
        if abs(m - 0.5) <= 0.0500001:    # abs = distance; tiny extra absorbs rounding
            near = near + 1

    print(n, round(average, 4), round(sd, 4), near / len(means))
```

Output:

| $n$ | Average of the means | SD of the means | Formula $0.5/\sqrt n$ | Share of batches within 0.05 of 0.5 |
| --- | --- | --- | --- | --- |
| 10 | 0.5004 | 0.1595 | 0.1581 | 0.248 |
| 100 | 0.4998 | 0.0503 | 0.0500 | 0.725 |
| 1,000 | 0.5000 | 0.0158 | 0.0158 | 0.999 |

The **center stays put** while the **spread shrinks**.

#### Step 3: See it

The histograms below come from the same simulation. All three share one horizontal scale and one height scale, with bins 0.05 wide.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 460" role="img" aria-label="Histograms of simulated sample means (svg_diagram)" style="max-width:100%;font-family:sans-serif">  
<title>Sample means for n = 10, 100, 1000 (svg_diagram)</title>  
<text x="60" y="20" font-size="14" fill="#888">n = 10 flips per batch (SD 0.160)</text>  
<line x1="45" y1="140" x2="615" y2="140" stroke="#888" />  
<g fill="`#4a7bd0`">  
<rect x="47.5" y="139.96" width="25" height="0.04" /><rect x="101.5" y="138.9" width="25" height="1.1" /><rect x="155.5" y="135.4" width="25" height="4.6" /><rect x="209.5" y="128" width="25" height="12" /><rect x="263.5" y="120.3" width="25" height="19.7" /><rect x="317.5" y="115.2" width="25" height="24.8" /><rect x="371.5" y="120.1" width="25" height="19.9" /><rect x="425.5" y="127.8" width="25" height="12.2" /><rect x="479.5" y="135.4" width="25" height="4.6" /><rect x="533.5" y="139" width="25" height="1" /><rect x="587.5" y="139.9" width="25" height="0.1" />  
</g>  
<text x="330" y="109" font-size="12" text-anchor="middle" fill="#888">0.248</text>  
<text x="60" y="165" font-size="14" fill="#888">n = 100 (SD 0.050)</text>  
<line x1="45" y1="270" x2="615" y2="270" stroke="#888" />  
<g fill="`#4a7bd0`">  
<rect x="209.5" y="269.97" width="25" height="0.03" /><rect x="236.5" y="269.4" width="25" height="0.6" /><rect x="263.5" y="263.6" width="25" height="6.4" /><rect x="290.5" y="246.1" width="25" height="23.9" /><rect x="317.5" y="231.7" width="25" height="38.3" /><rect x="344.5" y="246" width="25" height="24" /><rect x="371.5" y="263.9" width="25" height="6.1" /><rect x="398.5" y="269.4" width="25" height="0.6" /><rect x="425.5" y="269.96" width="25" height="0.04" />  
</g>  
<text x="330" y="225" font-size="12" text-anchor="middle" fill="#888">0.383</text>  
<text x="60" y="305" font-size="14" fill="#888">n = 1,000 (SD 0.016)</text>  
<line x1="45" y1="420" x2="615" y2="420" stroke="#888" />  
<g fill="`#4a7bd0`">  
<rect x="290.5" y="414.8" width="25" height="5.2" /><rect x="317.5" y="331.4" width="25" height="88.6" /><rect x="344.5" y="413.8" width="25" height="6.2" />  
</g>  
<text x="330" y="325" font-size="12" text-anchor="middle" fill="#888">0.886</text>  
<g font-size="12" text-anchor="middle" fill="#888">  
<text x="60" y="438">0</text><text x="195" y="438">0.25</text><text x="330" y="438">0.5</text><text x="465" y="438">0.75</text><text x="600" y="438">1</text>  
<text x="330" y="456">share of heads in one batch</text>  
</g>  
</svg>

#### Step 4: The general rule

Take $n$ independent trials with the same distribution, so each has mean $\mu$ and SD $\sigma$:

$$
\bar X_n = \frac{X_1 + X_2 + \dots + X_n}{n}
$$

| Quantity | Expectation | Variance |
| --- | --- | --- |
| One trial | $\mu$ | $\sigma^2$ |
| Sum of $n$ trials | $n\mu$ (linearity) | $n\sigma^2$ (**needs independence**) |
| Sum divided by $n$ | $\mu$ | $n\sigma^2 / n^2 = \sigma^2/n$ |

Take the square root to get the **standard deviation of the mean**:

$$
\text{SD}(\bar X_n)=\frac{\sigma}{\sqrt n}
$$

To make the SD 10 times smaller, you need **100 times** as many trials.

#### Worked example: rolling a die

A fair die has $\mu = 3.5$ and variance $35/12 \approx 2.917$, so $\sigma \approx 1.708$. Find the wobble of the average of 100 rolls, then of 10,000 rolls.

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Check the assumptions | Same die each time; one roll doesn't affect another | Otherwise variances may not simply add |
| 2. Find one-roll spread | $\sigma \approx 1.708$ | The formula starts from a single trial |
| 3. Use $n = 100$ | $1.708/\sqrt{100} = 0.171$ | Averaging divides spread by $\sqrt n$ |
| 4. Use $n = 10{,}000$ | $1.708/\sqrt{10{,}000} = 0.0171$ | 100 times the rolls gives one tenth the spread |
| 5. Interpret | Averages of 100 rolls typically land within a few tenths of 3.5 | SD is a typical distance, not a hard limit |

#### Faded example: a points game

> [!question] Complete steps 2 to 4  
> A game pays 10 points with probability 0.2 and 0 points otherwise. Plays are independent.
>
> 1. **Given:** $\mu = 0.2(10) + 0.8(0) = 2$.
> 2. Find the variance and SD of one play.
> 3. Find the SD of the average over 64 plays.
> 4. How many plays make the SD of the average equal to 0.1?

> [!check]- Answer & Why  
> 2. Variance $= 0.2(10-2)^2 + 0.8(0-2)^2 = 12.8 + 3.2 = 16$, so $\sigma = 4$. We square the gaps so that misses above and below the mean both count as spread.  
> 3. $4/\sqrt{64} = 0.5$ points.  
> 4. Solve $4/\sqrt n = 0.1$. Then $\sqrt n = 40$, so $n = 1{,}600$. Cutting the SD to one fifth (0.5 to 0.1) took 25 times the plays.

### First-Principles Mechanism & Misconceptions

#### Why averaging settles

In one batch, some results land above $\mu$ and some below. In the average, they partly cancel. It would take many results leaning the same way to drag the average far off, and independent trials have nothing pushing them to lean together.

```mermaid
flowchart TD
    A["Independent trials, same distribution"] --> B["Variance of the sum is n × σ²"]
    B --> C["Dividing by n divides variance by n²"]
    C --> D["Variance of the mean is σ² / n"]
    D --> E["SD of the mean is σ / √n"]
    E --> F["Large misses from μ become rare"]
    G["Shared cause across all trials"] -. "breaks the first link" .-> A
```

The **law of large numbers** states the last link:

> Pick any margin, however small. With independent trials from the same distribution (here, one with finitely many values), the probability that $\bar X_n$ misses $\mu$ by at least that margin approaches 0 as $n$ grows.

**Why a small variance forces this:** suppose a fraction $f$ of batches miss by at least $d$. Each contributes at least $d^2$ to the average squared gap, so the variance is at least $f d^2$. Therefore:

$$
f \le \frac{\sigma^2}{n\,d^2}
$$

The right side shrinks to 0 as $n$ grows. For the coin with $d = 0.05$ and $n = 1{,}000$, it promises $f \le 0.1$. The simulation found about 0.001, so this is a safe ceiling and often a generous one.

Chapter 1 showed one run settling as it grew. The statement above is about the chance of a miss at each size $n$. A stronger theorem, not proved here, covers the single running record too.

#### Misconception 1: "Later trials make up for an early imbalance"

> [!question] Predict  
> Your first 10 fair flips give 8 heads. Over the next 990 flips, how many heads should you expect: fewer than 495, exactly 495, or more?

> [!check]- Answer & Why  
> **Exactly 495** is the expected value. The coin keeps no record of the first 10 flips, so each later flip still has probability 0.5.

**Refute:** "tails is due" would require the next flip's probability to depend on earlier flips. That contradicts independence.

**Repair:** early imbalance is **diluted**, not repaid. Starting from 8 heads in 10:

| Total flips | Expected total heads | Excess over half | Expected share |
| --- | --- | --- | --- |
| 10 | 8 (observed) | 3 | 0.8 |
| 100 | $8 + 45 = 53$ | 3 | 0.53 |
| 1,000 | $8 + 495 = 503$ | 3 | 0.503 |
| 10,000 | $8 + 4{,}995 = 5{,}003$ | 3 | 0.5003 |

The expected excess stays at 3. Only the denominator grows.

#### Misconception 2: "The head count gets closer to exactly half"

> [!question] Predict  
> Which is more likely: exactly 2 heads in 4 flips, or exactly 5 heads in 10 flips?

> [!check]- Answer & Why  
> **2 heads in 4.** It has probability $6/16 = 0.375$. Exactly 5 in 10 has $252/1024 \approx 0.246$. More flips spread the probability over more possible counts.

**Refute:** the head count is the sum, with variance $n(0.25)$, so its SD is $0.5\sqrt n$. That **grows**.

**Repair:** the law is about the **share**, not the count.

| Flips | SD of head count | SD of head share |
| --- | --- | --- |
| 100 | 5 | 0.05 |
| 10,000 | 50 | 0.005 |
| 1,000,000 | 500 | 0.0005 |

#### Boundary: trials that share a cause

Pick one of two bent coins at random, with heads probability 0.2 or 0.8. Then use **that same coin** for the whole batch. Before the pick, each flip has heads probability 0.5.

The simulation changes by choosing `chance = random.choice([0.2, 0.8])` once per batch and testing `random.random() < chance`. With seed 2 and 2,000 batches per size:

| Flips per batch | SD of the share | Share of batches within 0.05 of 0.5 |
| --- | --- | --- |
| 10 | 0.329 | 0.025 |
| 100 | 0.304 | 0.000 |
| 1,000 | 0.300 | 0.000 |
| 10,000 | 0.300 | 0.000 |

The flips are independent **once you know the coin**, but dependent overall. Each batch settles near 0.2 or 0.8, never near 0.5. More flips remove the flip-to-flip noise but not the uncertainty from the one shared pick.

Drifting conditions also break the setup. If a sensor's error rate changes during the day, a long average blends old and new rates and need not describe the rate right now.

#### Which direction does the law point?

The law starts from a **known model** and describes data. It does not by itself give the probability of a model after seeing data.

Take 1,000 coins: 999 fair and 1 double-headed. Pick one at random and get 5 heads in 5 flips.

- $P(\text{5 heads} \mid \text{fair}) = 1/32 \approx 0.03$.
- Expected count of all-heads cases from fair coins: $999/32 \approx 31.2$. From the double-headed coin: $1$.
- $P(\text{fair} \mid \text{5 heads}) \approx 31.2/32.2 \approx 0.97$.

Reading "3%" as "only a 3% chance the coin is fair" swaps the condition. It also ignores the base rate: fair coins vastly outnumber the double-headed one.

### Contrasting Cases

| Case | What is averaged | Same distribution and independent? | What happens as $n$ grows |
| --- | --- | --- | --- |
| Fair coin | 1 for heads, 0 for tails | Yes | Share concentrates near 0.5 |
| Fair die | Face value | Yes | Average concentrates near 3.5, a value no single roll shows |
| **Non-example:** head count | Nothing; it is a total | Trials qualify, but you never divided by $n$ | Typical gap from $n/2$ grows |
| **Non-example:** one bent coin picked for the batch | 1 or 0 | Not independent overall | Share settles near the chosen coin's 0.2 or 0.8 |
| **Non-example:** drifting sensor | 1 for error, 0 otherwise | Distribution changes | No single fixed rate to settle on |

The die shows that the "expected value" need not be an expected single result. It is where long averages gather.

### Exit Check (Unassisted Production)

Answer from memory, in writing, before opening anything.

> [!question] 1. Mechanism recall  
> Derive the SD of $\bar X_n$ starting from one-trial variance $\sigma^2$. Say where independence is used and why the answer has $\sqrt n$ rather than $n$.

> [!check]- Answer & Why  
> Independence lets variances add, so the sum has variance $n\sigma^2$. Dividing the sum by $n$ divides variance by $n^2$, leaving $\sigma^2/n$. SD is the square root of variance, giving $\sigma/\sqrt n$. The square root appears because it is the **variance**, not the SD, that shrinks in proportion to $1/n$.

> [!question] 2. Compute and predict  
> Each bolt is defective with probability 0.1, independently. Score 1 for defective and 0 otherwise. Find the SD of the defective **share** for 900 bolts and for 90,000 bolts. Then find the SD of the defective **count** for both.

> [!check]- Answer & Why  
> One bolt: $\mu = 0.1$ and variance $= 0.1(0.9)^2 + 0.9(0.1)^2 = 0.09$, so $\sigma = 0.3$.
>
> Share: $0.3/30 = 0.01$, then $0.3/300 = 0.001$. That is 10 times smaller.
>
> Count: multiply the share's SD by $n$, giving 9, then 90. That is 10 times bigger. The total accumulates wobble, while dividing by $n$ makes the share tighten.

> [!question] 3. Discriminate  
> A fair coin is flipped independently. Which claims are sound?
>
> - (a) After 10 tails in a row, heads is more likely next.
> - (b) After 10,000 flips, the head count will very likely be within 5 of 5,000.
> - (c) After 10,000 flips, the head share will very likely be within 0.02 of 0.5.
> - (d) The law guarantees that 20 flips will give a share near 0.5.

> [!check]- Answer & Why  
> **Only (c).** The SD of the share is 0.005, so a margin of 0.02 is 4 SDs. The ceiling $\sigma^2/(n d^2)$ already limits the chance of a miss that large to about 0.063, and the actual chance is far smaller.
>
> (a) fails because independent flips keep probability 0.5. (b) fails because the count's SD is 50, so a window of 5 is narrow. (d) fails because the law describes what happens as $n$ grows and guarantees no particular small batch.

> [!question] 4. Novel transfer  
> A thermometer is bought from a box where half read 1.5 degrees high and half 1.5 degrees low. You don't know which you got. Each reading also has independent random noise with mean 0 and SD 2. The true temperature stays fixed, and you average 400 readings from your one thermometer. What gets smaller, and what doesn't?

> [!check]- Answer & Why  
> The random noise in the average has SD $2/\sqrt{400} = 0.1$ degrees. The 1.5 degree offset stays in full, because every reading shares it. Your average settles near the true temperature plus or minus 1.5. A tightly repeating number can still be wrong.

> [!question] 5. Spiral link  
> In chapter 1, a simulated success share settled as trials accumulated. In chapter 5, you saw trials that were independent inside a condition but dependent overall. Explain the first result, and name what you must check so the second doesn't undermine it.

> [!check]- Answer & Why  
> The success share is a sample mean of 1s and 0s. With independent trials and a fixed success probability, its SD is $\sigma/\sqrt n$, so large misses become rare. You must check whether some shared cause, picked once or changing over time, affects many trials together. If it does, adding variances as though trials were independent is unjustified, and the share may settle on a condition-specific value or keep shifting.

### Retention Anchors

**Primitives**

- A sample mean is a random variable: a new batch can give a new value.
- $E[\bar X_n] = \mu$.
- $\text{SD}(\bar X_n) = \sigma/\sqrt n$ for independent trials with the same distribution.
- Law of large numbers: for any fixed margin, the chance of the mean missing $\mu$ by that much approaches 0.

**Causal edges**

- Independence → variances add → dividing by $n$ → spread of the mean shrinks.
- 100 times the trials → one tenth the wobble of the mean → 10 times the wobble of the total.
- Shared cause → trials lean together → more trials may not remove the error.

**Refuted**

- "Tails is due." Imbalance gets diluted, not repaid.
- "The head count closes in on half." The share closes in; the count's typical gap grows.
- "More data always finds the truth." Not with a shared offset or drifting conditions.

## Chapter 6 Synthesis: Random Variables, Expectation and Spread

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    M["Chance model: outcomes and their weights"] --> RV["Random variable: rule from outcome to number"]
    RV --> PMF["PMF: lump of probability at each value"]
    PMF -->|"accumulate from the left"| CDF["CDF: probability up to and including x"]
    PMF -->|"weight values and add"| EV["Expectation: balance point"]
    PMF -->|"transform values, keep weights"| GX["Expectation of g of X"]
    EV --> LIN["Linearity: expected sum = sum of expectations"]
    LIN -->|"count = sum of indicators"| IND["Expected count = sum of chances"]
    EV -->|"measure distance from it"| VAR["Variance: average squared deviation"]
    GX -->|"choose g = squared deviation"| VAR
    VAR -->|"square root"| SD["Standard deviation: original units"]
    RV -->|"two rules on the same outcomes"| JT["Joint table: weights on pairs"]
    JT -->|"row and column totals"| PMF
    JT --> VS["Variance of a sum: depends on co-movement"]
    VAR --> VS
    VS -->|"independent trials: variances add"| SM["SD of sample mean = sigma / root n"]
    LIN -->|"mean of sample mean = mu"| SM
    SM --> LLN["Law of large numbers: averages settle near the expectation"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | Failure mode |
| --- | --- | --- | --- |
| $X$ vs $x$ | You mean the rule | You mean one particular value | Solving for $X$ as if it were one unknown number |
| PMF $p(x)$ vs CDF $F(x)$ | The question says "exactly" | The question says "at most" or asks about a range | Reading a running total as a single lump |
| $<$ vs $\le$ | The endpoint is excluded | The endpoint is included | Losing or double-counting the lump at the endpoint |
| $E[X]$ vs most likely value | You want the long-run average | You want the value with the tallest PMF bar | Forecasting that one play will give $E[X]$ |
| $E[g(X)]$ vs $g(E[X])$ | You want the average cost, score or time | Safe as a shortcut when $g(x)=ax+b$ | Plugging the mean into a cap, square or threshold |
| Expected count vs $P(\text{at least one})$ | You want the average number of events | You want the chance that any event happens | Treating a sum of chances as the "any" chance |
| Variance vs SD | You are combining independent spreads | You are describing spread in original units | Adding SDs directly |
| $E[X+Y]$ vs $\text{Var}(X+Y)$ | Means always add | Variances add under independence | Carrying "no independence needed" over to variance |
| $2X$ vs $X_1+X_2$ | One result is doubled | Two separate results are added | Assuming equal means imply equal spread |
| Sample total vs sample mean | You track the accumulated amount | You track the amount per trial | Expecting the total's gap to shrink because the mean's does |

### Interleaved Practice Set

> [!question] 1. The capped prize  
> A spinner gives a number $X$ with this CDF at its only possible values: $F(0)=0.4$, $F(1)=0.7$, $F(2)=0.9$, $F(6)=1$.
>
> You pay ₱12 to play and receive ₱10 per point, but only up to 3 points.
>
> 1. Find $P(0<X\le 2)$ and $P(X<2)$.
> 2. Find $E[X]$.
> 3. Find the expected net result per play.
> 4. A friend says, "The average spin is above 1.2, so the game makes money." Is the friend right?

> [!check]- Answer & Why  
> **PMF first.** The jumps of the CDF give $p(0)=0.4$, $p(1)=0.3$, $p(2)=0.2$, $p(6)=0.1$.
>
> 1. $P(0<X\le 2)=F(2)-F(0)=0.5$. $P(X<2)=F(1)=0.7$, because the lump at 2 is excluded.
> 2. $E[X]=0(0.4)+1(0.3)+2(0.2)+6(0.1)=1.3$.
> 3. $E[\min(X,3)]=0+0.3+0.4+3(0.1)=1.0$. The expected net is $10(1.0)-12=-₱2$.
> 4. No. Plugging in the mean gives $10(1.3)-12=+₱1$, which even has the wrong sign. The cap cuts the rare 6 down to 3, so you must apply the cap to each value **before** averaging. The last step, multiplying by 10 and subtracting 12, is linear and safe.

> [!question] 2. Two backup jobs  
> Each of two backup jobs fails with probability 0.1. Let $N$ be the number of failures. Compare:
>
> - **Model A:** the failures are independent.
> - **Model B:** a shared power supply makes both fail together or both succeed.
>
> For each model, find $E[N]$, $\text{Var}(N)$ and $P(N\ge 1)$. A ₱500 penalty applies only if **both** fail. What is the expected penalty?

> [!check]- Answer & Why
>
|  | Model A | Model B |
| --- | --- | --- |
| $P(N=0), P(N=1), P(N=2)$ | $0.81, 0.18, 0.01$ | $0.90, 0, 0.10$ |
| $E[N]$ | $0.2$ | $0.2$ |
| $\text{Var}(N)$ | $0.18$ | $0.36$ |
| $P(N\ge 1)$ | $0.19$ | $0.10$ |
| Expected penalty | ₱5 | ₱50 |
>
> **Why:** each job's indicator has expectation 0.1, so linearity gives 0.2 in both models. Variances add $(0.09+0.09)$ only in Model A. In Model B, the jobs move together, so the spread is larger.
>
> The shared cause lowers the chance of **some** failure but makes the costly **double** failure ten times as likely. The mean alone cannot show this.

> [!question] 3. The patient player  
> A game's net result $W$ is $+₱18$ with probability 0.1 and $-₱2$ with probability 0.9. Plays are independent.
>
> 1. Find $E[W]$ and $\text{SD}(W)$.
> 2. Compare doubling the stake on one play $(2W)$ with playing twice $(W_1+W_2)$.
> 3. For 36 plays and for 3600 plays, find the SD of the average and of the total.
> 4. After 20 straight losses, is a win due?

> [!check]- Answer & Why
>
> 1. $E[W]=18(0.1)-2(0.9)=0$. $\text{Var}(W)=324(0.1)+4(0.9)=36$, so the SD is ₱6.
> 2. Both have mean 0. $\text{Var}(2W)=4(36)=144$, so the SD is ₱12. $\text{Var}(W_1+W_2)=36+36=72$, so the SD is about ₱8.49. Separate independent plays can partly offset each other, while one doubled play cannot.
>
| Plays | SD of average $(6/\sqrt n)$ | SD of total $(6\sqrt n)$ |
| --- | --- | --- |
| 36 | ₱1 | ₱36 |
| 3600 | ₱0.10 | ₱360 |
>
> 4. No. Independence means the next win chance is still 0.1. A run of 20 losses has probability $0.9^{20}\approx 0.12$ for a given block of 20 plays, so it is not very unusual. Later plays dilute its effect on the average without repaying it.

### Novel Transfer Challenge

> [!question] Pooled build testing  
> A team checks software builds in batches of 4. One combined test runs first. If it passes, all 4 builds are cleared. If it fails, each of the 4 is then tested alone. Assume the combined test is perfectly accurate and each build is broken independently with probability 0.1.
>
> Let $T$ be the number of tests used on one batch.
>
> 1. Give the PMF of $T$ and find $E[T]$. Is pooling better on average than testing all 4 alone?
> 2. There are 25 independent batches. Find the expected total number of tests and its SD.
> 3. Now suppose the 4 builds **within** a batch always break together, still with probability 0.1. What happens to $E[T]$?
> 4. A colleague computes: "A batch has 0.4 broken builds on average, which is less than 1, so a batch usually needs just 1 test, and $E[T]=1$." Find the error.

> [!check]- Answer & Why
>
> 1. All 4 pass with probability $0.9^4=0.6561$. So $P(T=1)=0.6561$ and $P(T=5)=0.3439$.
>
>    $E[T]=1(0.6561)+5(0.3439)=2.3756$. This beats 4 individual tests on average, although an unlucky batch uses 5.
> 2. Linearity gives $25(2.3756)=59.39$ tests, compared with 100 individual tests.
>
>    Write $T=1+4I$, where $I$ indicates a failed batch. Then $\text{Var}(T)=16(0.3439)(0.6561)\approx 3.610$. Independent batches let variances add: $\text{Var}(\text{total})\approx 90.25$, so the SD is about 9.50 tests.
> 3. A batch now fails with probability 0.1, so $E[T]=1(0.9)+5(0.1)=1.4$. Each build's own chance of being broken is unchanged, but the breakages cluster into fewer batches, so pooling saves more. Dependence changes the result here because $T$ depends on whether **at least one** build is broken.
> 4. An expected count of 0.4 is not the chance of at least one, which is 0.3439. "Usually 1 test" is true under the independent model, but the most likely value is not the expectation. The rare-looking 5-test case happens often enough to raise $E[T]$ to 2.3756.


# Discrete Distributions as Stories With Assumptions

## Binomial: Count the Paths

## Binomial: Count the Paths

### Advance Organizer

**Where you are.** You can multiply along the branches of a tree and list a random variable's probabilities. This unit combines the two to answer one recurring question: **if the same yes/no experiment runs several times, what is the chance of exactly $k$ "yes" results?**

| You already have | One-sentence refresher | Its job here |
| --- | --- | --- |
| Selections | $\binom{n}{k}=\frac{n!}{k!\,(n-k)!}$ ("n choose k") counts the ways to pick $k$ positions out of $n$ when the order of picking is irrelevant. | Counts paths |
| Tree branches | The probability of a whole path is the product of the probabilities on its branches. | Prices one path |
| Many independent trials | "At least one" equals $1 - P(\text{none})$. | A shortcut for tails |
| PMF and CDF | The PMF gives $P(X=k)$, and the CDF gives $P(X\le k)$. | Describes the result |

A **request** below means one message sent to a server (a computer that answers messages). It either fails or gets through.

> [!question] Entry Prediction  
> You send 3 requests. Each fails with probability $0.2$, independently of the others. What is the chance that **exactly one** fails?
>
> A) $0.128$ B) $0.2$ C) $0.384$ D) $0.6$
>
> Pick one and write down your reason before opening the answer.

> [!check]- Answer & Why  
> **C, 0.384.** One particular story, such as "first fails, other two get through", has probability $0.2 \times 0.8 \times 0.8 = 0.128$. The failure can happen in any of 3 positions, so there are 3 such stories: $3 \times 0.128 = 0.384$.
>
> If you chose A, you priced one path and missed the other two. If you chose D, you added $0.2$ three times, which counts overlapping events more than once.

### Concrete-to-Abstract Model

#### Step 1: Draw every path

Write **F** for a failed request and **O** for an OK one. Read the tree from left to right, one request per level. The last column collects paths with the same number of failures.

```mermaid
flowchart LR
    S["Start"] -->|"F 0.2"| F["F"]
    S -->|"O 0.8"| O["O"]
    F -->|"F 0.2"| FF["FF"]
    F -->|"O 0.8"| FO["FO"]
    O -->|"F 0.2"| OF["OF"]
    O -->|"O 0.8"| OO["OO"]
    FF -->|"F 0.2"| FFF["FFF = 0.008"]
    FF -->|"O 0.8"| FFO["FFO = 0.032"]
    FO -->|"F 0.2"| FOF["FOF = 0.032"]
    FO -->|"O 0.8"| FOO["FOO = 0.128"]
    OF -->|"F 0.2"| OFF["OFF = 0.032"]
    OF -->|"O 0.8"| OFO["OFO = 0.128"]
    OO -->|"F 0.2"| OOF["OOF = 0.128"]
    OO -->|"O 0.8"| OOO["OOO = 0.512"]
    FFF --> K3["3 fails: total 0.008"]
    FFO --> K2["2 fails: total 0.096"]
    FOF --> K2
    OFF --> K2
    FOO --> K1["1 fail: total 0.384"]
    OFO --> K1
    OOF --> K1
    OOO --> K0["0 fails: total 0.512"]
```

Let $X$ be the number of failed requests.

| $k$ (failures) | Paths | Number of paths × one path | $P(X=k)$ | Out of 1,000 batches |
| --- | --- | --- | --- | --- |
| 0 | OOO | $1 \times 0.512$ | 0.512 | 512 |
| 1 | FOO, OFO, OOF | $3 \times 0.128$ | 0.384 | 384 |
| 2 | FFO, FOF, OFF | $3 \times 0.032$ | 0.096 | 96 |
| 3 | FFF | $1 \times 0.008$ | 0.008 | 8 |

The four probabilities total $1$, so no path is missing or counted twice. The last column shows the counts the model predicts, not a guarantee for any particular 1,000 batches.

#### Step 2: Check the count by simulation

```python
import random

random.seed(1)                  # same seed, same pseudo-random draws
runs = 100000
tally = [0, 0, 0, 0]            # position k counts runs with k failures

for run in range(runs):
    fails = 0
    for request in range(3):
        if random.random() < 0.2:   # this request fails
            fails = fails + 1
    tally[fails] = tally[fails] + 1

for k in range(4):
    print(k, tally[k] / runs)
```

Run it. The four proportions should land close to $0.512, 0.384, 0.096, 0.008$, typically within about $0.005$.

Notice what the script builds in: every request uses the same $0.2$, and no draw looks at an earlier one. The simulation checks your arithmetic **under those assumptions**. It cannot tell you whether a real server obeys them.

#### Step 3: Name the pattern

Within one row of the table, every path has the same probability. With one failure, each path multiplies one $0.2$ and two $0.8$s, just in a different order.

To count the paths in a row, choose **which positions hold the F**. FOO, OFO and OOF are different paths, and each is fixed by one chosen position: 1, 2 or 3. So there are $\binom{3}{1}=3$. With two failures, you choose 2 positions: $\binom{3}{2}=3$.

Now the vocabulary:

- A **Bernoulli trial** is one experiment with exactly two outcomes, labeled **success** and **failure**. "Success" only means *the outcome you are counting*. Here a failed request is the "success", which sounds odd but is standard.
- A **binomial setting** is a **fixed number $n$** of Bernoulli trials, with the **same success probability $p$** on every trial, where the trials are **independent** (learning some results does not change the chances for the others). $X$ counts the successes.
- The **binomial PMF** is then, for $k = 0, 1, \dots, n$:

$$
P(X=k)=\underbrace{\binom{n}{k}}_{\text{number of paths}}\;\underbrace{p^{k}\,(1-p)^{n-k}}_{\text{probability of one such path}}
$$

A power of $0$ means there are no such factors, so it equals $1$.

| Ingredient | What it lets you do |
| --- | --- |
| Two outcomes | Use $p$ and $1-p$ on every split |
| Fixed $n$ | Draw a tree with a known number of levels |
| Same $p$ | Give all paths with $k$ successes the same probability |
| Independence | Put $p$ on a branch whatever happened before it |

The paths are separate complete stories (no two can both happen), which is why you **add** them.

### Worked → Faded Practice + Misconception Repair

#### Worked example

**Problem.** A program attempts 5 uploads. Each fails with probability $0.1$, independently. Find $P(X=2)$ and $P(X\ge 2)$, where $X$ counts failed uploads.

| Step | Work | Why |
| --- | --- | --- |
| 1. Check the setting | Fail or not; $n=5$; $p=0.1$ each time; independent (given) | The formula is justified only if all of these hold |
| 2. Count paths | $\binom{5}{2}=10$ | Choose which 2 of 5 uploads fail |
| 3. Price one path | $0.1^2 \times 0.9^3 = 0.00729$ | 2 failures and $5-2=3$ non-failures |
| 4. Combine | $P(X=2)=10\times 0.00729=0.0729$ | 10 separate paths of equal probability |
| 5. Flip the tail | $P(X\ge2)=1-P(X=0)-P(X=1)$ | The opposite of "2 or more" is "0 or 1" |
| 6. Compute | $P(X=0)=0.9^5=0.59049$ and $P(X=1)=5\times0.1\times0.9^4=0.32805$ | Same count × path rule |
| 7. Finish | $P(X\ge2)=1-0.91854=0.08146$ | This is $1 - F(1)$, where $F$ is the CDF |

Watch the boundary in step 7: $P(X\ge 2)$ subtracts $F(1)$, **not** $F(2)$, because 2 belongs to the event you want.

#### Faded example

A spam filter receives 4 spam messages. It misses each one with probability $0.3$, and we **assume** the misses are independent. Let $X$ count the misses.

Given: $n=4$, $p=0.3$, and $P(X=3)=\binom{4}{3}(0.3)^3(0.7)^1 = 4 \times 0.027 \times 0.7 = 0.0756$.

> [!question] Your step  
> Finish the calculation of $P(X\ge 3)$. Then find $P(X\ge 1)$ by the shortest route.

> [!check]- Answer & Why  
> $P(X=4)=\binom{4}{4}(0.3)^4(0.7)^0 = 0.0081$. There is only one path: every message is missed.
>
> $P(X\ge3)=0.0756+0.0081=\mathbf{0.0837}$. Add them because "exactly 3" and "exactly 4" cannot both happen.
>
> $P(X\ge1)=1-P(X=0)=1-0.7^4=1-0.2401=\mathbf{0.7599}$. The complement needs one term instead of four.

#### Misconception 1: "$p^k(1-p)^{n-k}$ is the probability of $k$ successes"

It is the probability of $k$ successes **in one specified order**.

Test the claim on the 3 requests. It would give probabilities $0.512,\ 0.128,\ 0.032,\ 0.008$ for $0, 1, 2, 3$ failures. These total only $0.680$. Some number of failures from 0 to 3 must occur, so the total has to be $1$. The missing $0.320$ is the four paths that were never counted.

#### Misconception 2: "Any count of successes is binomial"

Counting something does not make it binomial. Here are two counterexamples.

**Drawing without replacement.** A box holds 5 parts, 2 of them defective. You take 2 parts and keep them out, then count the defective ones. The first draw is defective with probability $2/5$. The second is defective with probability $1/4$ after a defective first draw, but $2/4$ after a good one. Independence fails.

| Defective count | Correct (multiply along the tree) | Wrong binomial, $n=2$, $p=0.4$ |
| --- | --- | --- |
| 0 | $\frac35\times\frac24=0.3$ | 0.36 |
| 1 | $\frac35\times\frac24+\frac25\times\frac34=0.6$ | 0.48 |
| 2 | $\frac25\times\frac14=0.1$ | 0.16 |

**Clustered failures.** Use a deliberately extreme server. With probability $0.2$ it is down and all 3 requests fail. Otherwise all 3 get through. Each request *on its own* still fails with probability $0.2$, but:

| Event | Shared-server model | Binomial model |
| --- | --- | --- |
| Exactly 1 failure | 0 | 0.384 |
| All 3 fail | 0.2 | 0.008 |

The true chance of total failure is 25 times the binomial figure. The server's state is a **common cause**: seeing one request fail tells you about the others. Knowing $p$ for a single trial is never enough to justify independence.

### Exit Check (Production & Transfer)

Close the sections above and work on paper.

> [!question] 1. Explain the machine  
> Six trials form a binomial setting with $p=0.1$. A classmate says $P(X=2)=0.1^2\times0.9^4$. Explain what that number really is, correct the answer, and say why you multiply in one place and add in another.

> [!check]- Answer & Why  
> $0.1^2\times0.9^4=0.006561$ is the probability of **one** ordering, such as success, success, then four failures.
>
> There are $\binom{6}{2}=15$ ways to choose which trials succeed. Every ordering has two factors of $0.1$ and four of $0.9$, so all 15 are equally likely. Therefore $P(X=2)=15\times0.006561=\mathbf{0.098415}$.
>
> You **multiply** along one path because it requires all six results together, and independence with the same $p$ supplies each factor. You **add** across paths because any one of them produces $X=2$ and no two can happen at once.

> [!question] 2. New situation  
> A quiz has 5 questions with 4 options each. A student guesses every answer at random, separately for each question. Check the conditions, then find the chance of at least 3 correct.

> [!check]- Answer & Why  
> **Conditions:** each answer is right or wrong; $n=5$ is fixed; random guessing gives $p=1/4$ on every question; separate guesses justify independence.
>
| $k$ | Paths × one path | Probability |
| --- | --- | --- |
| 3 | $10 \times (1/4)^3 (3/4)^2$ | $90/1024$ |
| 4 | $5 \times (1/4)^4 (3/4)^1$ | $15/1024$ |
| 5 | $1 \times (1/4)^5$ | $1/1024$ |
>
> $P(X\ge3)=106/1024\approx\mathbf{0.104}$.
>
> A student who knows some of the material would break the "same $p$" condition, because the chance of a correct answer would differ between questions.

> [!question] 3. Binomial or not?  
> Decide each case and name the condition that holds or fails.
>
> - (a) Roll a fair die 10 times and count the sixes.
> - (b) Deal 5 cards from a 52-card deck and count the hearts.
> - (c) Flip a coin until the first head and count the flips.
> - (d) Count the dark lamps among 20 lamps that share one power switch, which is sometimes off.

> [!check]- Answer & Why
>
> - (a) **Binomial:** $n=10$, $p=1/6$, and one roll does not affect another.
> - (b) **Not binomial:** cards are not replaced. After one heart, the chance of the next is $12/51$; after a non-heart, it is $13/51$.
> - (c) **Not binomial:** the number of trials is not fixed in advance. It is the very thing being counted.
> - (d) **Not binomial:** the shared switch is a common cause. When it is off, all 20 lamps are dark together.

**Ready to move on** when you can do all three without notes: rebuild the formula from paths, compute an "at least $k$" probability with the correct boundary, and name the condition that fails in a non-binomial story.

### Retention Anchors

**Core primitives**

- A Bernoulli trial has two outcomes, and "success" means the one you count.
- A binomial setting has a fixed $n$, the same $p$ and independent trials.
- $P(X=k)=\binom{n}{k}p^k(1-p)^{n-k}$ is **path count × probability of one path**.

**Causal edges**

- Independence and the same $p$ make all paths with $k$ successes equally likely.
- Choosing the success positions counts those paths.
- Separate paths add.
- For a tail, add the required terms or subtract the complement: $P(X\ge k)=1-P(X\le k-1)$.

**Boundary conditions**

- Drawing without replacement from a small batch changes the chances as you go.
- Shared causes make failures cluster.
- Chances that differ between trials, or a number of trials that is not fixed, also rule out this formula.

## Binomial Mean and Spread From Indicators

## Binomial Mean and Spread From Indicators

### Advance Organizer

**Goal.** By the end you can do three things by hand:

- Derive the mean $np$ and the variance $np(1-p)$ of a success count.
- Predict a typical range of counts.
- Say which assumption each step needs.

**Refreshers**

- **Linearity and indicator counting:** an indicator $I$ is 1 if the event happens and 0 if not, so a count is a sum of indicators, and the expectation of a sum is the sum of the expectations.
- **Joint tables and sums:** a joint table gives the probability of each pair of values, and for *independent* random variables, the variance of their sum is the sum of their variances.
- **Binomial setting:** $X$ counts successes in a fixed number $n$ of independent trials with the same success probability $p$, and $P(X=k)=C(n,k)\,p^k(1-p)^{n-k}$.

**When this procedure applies.** You want the center and spread of a success count without adding up all $n+1$ bars of the PMF. "Success" only means *the thing being counted*. It can be something bad, such as a timeout.

> [!question] Entry Prediction  
> A program sends 100 requests. Each times out with probability $0.2$.
>
> 1. If the requests are independent, how often is the timeout count **exactly** 20: nearly always, about half the time, or about 1 run in 10?
> 2. Now suppose all requests share one network link that is sometimes bad and sometimes good, while each request *still* times out 20% of the time overall. What changes: the average count, the spread, both, or neither?
>
> Write down both answers before opening the key.

> [!check]- Answer & Why
>
> 1. **About 1 run in 10** (the exact value is about $0.099$). The value 20 is the center, but the nearby counts 18, 19, 21 and 22 also get substantial probability.
> 2. **The average stays at 20, but the spread can change enormously.** Averages of indicators add whether or not the trials affect each other. Spread depends on whether the trials tend to succeed or fail *together*.

### Conceptual Why + Worked Example

#### Step 1: One trial, two rows

Take one request. Let $I=1$ if it times out and $I=0$ if not, with $p=0.2$.

Picture 1,000 such requests in natural frequencies: 200 give a 1 and 800 give a 0. The average value is $200/1000 = 0.2$. We call this mean $\mu$ (the Greek letter "mu").

| Value of $I$ | Probability | Value × probability | Squared deviation $(I-\mu)^2$ | Squared deviation × probability |
| --- | --- | --- | --- | --- |
| 1 (timeout) | 0.2 | 0.2 | $(1-0.2)^2 = 0.64$ | 0.128 |
| 0 (no timeout) | 0.8 | 0 | $(0-0.2)^2 = 0.04$ | 0.032 |
| **Total** | 1 | **mean = 0.2** |  | **variance = 0.16** |

Notice that $0.16 = 0.2 \times 0.8$. This is not a coincidence. Replace $0.2$ with $p$:

| Value of $I$ | Probability | Squared deviation |
| --- | --- | --- |
| 1 | $p$ | $(1-p)^2$ |
| 0 | $1-p$ | $p^2$ |

The mean is $E[I] = 1\cdot p + 0\cdot(1-p) = p$. The variance is the weighted average of the squared deviations:

$$
\operatorname{Var}(I) = (1-p)^2p + p^2(1-p) = p(1-p)\big[(1-p)+p\big] = p(1-p)
$$

A single success/failure (Bernoulli) trial therefore has **mean $p$** and **variance $p(1-p)$**.

**Sanity check.** If $p=0$ or $p=1$, the variance is 0, because the result never changes.

#### Step 2: Add $n$ copies

The count is a sum of one indicator per request:

$$
X = I_1 + I_2 + \dots + I_n
$$

**Mean.** By linearity, which needs no independence:

$$
E[X] = E[I_1]+\dots+E[I_n] = np
$$

**Variance.** *Because the trials are independent*, their variances add:

$$
\operatorname{Var}(X) = \operatorname{Var}(I_1)+\dots+\operatorname{Var}(I_n) = np(1-p)
$$

**Standard deviation** (back in units of "requests"):

$$
\sigma = \sqrt{np(1-p)}
$$

#### Step 3: Why independence matters, in the smallest case

Take $n=2$ and $p=0.2$. Compare independent requests with "copied" requests, where the second always does what the first does.

| Independent | $I_2=0$ | $I_2=1$ |  | Copied | $I_2=0$ | $I_2=1$ |
| --- | --- | --- | --- | --- | --- | --- |
| $I_1=0$ | 0.64 | 0.16 |  | $I_1=0$ | 0.80 | 0 |
| $I_1=1$ | 0.16 | 0.04 |  | $I_1=1$ | 0 | 0.20 |

Both tables have the same margins: each request times out with probability 0.2.

| Count $X$ | 0 | 1 | 2 | Mean | Variance |
| --- | --- | --- | --- | --- | --- |
| Independent | 0.64 | 0.32 | 0.04 | 0.4 | $0.32 = 2(0.16)$ |
| Copied | 0.80 | 0 | 0.20 | 0.4 | $0.64 = 4(0.16)$ |

For the copied pair, $X = 2I_1$, so the scaling rule gives $\operatorname{Var}(X) = 2^2(0.16)$. The mean is unchanged, while the variance doubles.

#### Step 4: Predict a typical range for $n=100$

| Move | Calculation | Why |
| --- | --- | --- |
| Check assumptions | $n=100$ fixed, $p=0.2$ each, independent (assumed) | The variance step depends on all of these |
| Center | $\mu = 100(0.2) = 20$ | Add 100 indicator means |
| Variance | $100(0.2)(0.8) = 16$ | Add 100 indicator variances |
| Spread | $\sigma = \sqrt{16} = 4$ | Return to count units |
| Typical range | $20 \pm 2(4)$, so **12 to 28** | Counts within about 2 standard deviations are treated as ordinary |

"Mean ± 2 standard deviations" is a **working yardstick**. It does not promise a fixed percentage for every distribution. Here, adding the PMF bars from 12 through 28 gives about $0.967$.

**Refuting "the count will almost always be exactly $np$."** Here $P(X=20)\approx 0.099$, so about 9 runs in 10 give some other count. The mean is the balance point of the distribution, not a promised result.

#### Step 5: Simulate it, then break independence

This revisits **shared causes**: trials can be independent *inside* each condition and dependent *overall*. In the second experiment, one draw per batch makes the link bad ($p=0.35$) or good ($p=0.05$), each with probability 0.5. Each request's overall timeout probability is still

$$
0.5(0.35) + 0.5(0.05) = 0.2
$$

```mermaid
flowchart TB
    subgraph A["Independent requests"]
        D1["own chance, p = 0.2"] --> I1["I1"]
        D2["own chance, p = 0.2"] --> I2["I2"]
        D3["own chance, p = 0.2"] --> I3["... I100"]
        I1 --> X1["X = sum of indicators"]
        I2 --> X1
        I3 --> X1
    end
    subgraph B["Shared link condition"]
        L["one link state: bad or good"] --> J1["I1"]
        L --> J2["I2"]
        L --> J3["... I100"]
        J1 --> X2["X = sum of indicators"]
        J2 --> X2
        J3 --> X2
    end
```

```python
import random

def one_batch(n, p):
    count = 0                      # running sum of indicators
    for i in range(n):
        if random.random() < p:    # this request's indicator is 1
            count = count + 1
    return count

def shared_cause_batch(n):
    if random.random() < 0.5:      # ONE draw decides the link for the whole batch
        return one_batch(n, 0.35)  # bad link
    return one_batch(n, 0.05)      # good link

def report(name, counts):
    runs = len(counts)
    mean = sum(counts) / runs
    total = 0
    for x in counts:
        total = total + (x - mean) ** 2
    variance = total / runs
    inside = 0
    for x in counts:
        if 12 <= x <= 28:
            inside = inside + 1
    print(name)
    print("  mean", round(mean, 2), " variance", round(variance, 2), " sd", round(variance ** 0.5, 2))
    print("  exactly 20:", round(counts.count(20) / runs, 3), "  from 12 to 28:", round(inside / runs, 3))
    for low in range(0, 50, 5):
        share = 0
        for x in counts:
            if low <= x <= low + 4:
                share = share + 1
        share = share / runs
        print(f"  {low:2}-{low+4:2} {share:6.1%} " + "#" * round(share * 50))

random.seed(7)
independent = []
shared = []
for run in range(100_000):
    independent.append(one_batch(100, 0.2))
for run in range(100_000):
    shared.append(shared_cause_batch(100))
report("Independent requests", independent)
report("Shared link condition", shared)
```

Output:

```text
Independent requests
  mean 19.99  variance 16.02  sd 4.0
  exactly 20: 0.097   from 12 to 28: 0.967
   0- 4   0.0%
   5- 9   0.2%
  10-14   7.7% ####
  15-19  38.3% ###################
  20-24  40.6% ####################
  25-29  12.0% ######
  30-34   1.1% #
  35-39   0.0%
  40-44   0.0%
  45-49   0.0%
Shared link condition
  mean 19.96  variance 238.87  sd 15.46
  exactly 20: 0.0   from 12 to 28: 0.045
   0- 4  21.9% ###########
   5- 9  26.8% #############
  10-14   1.4% #
  15-19   0.0%
  20-24   0.6%
  25-29   5.5% ###
  30-34  16.9% ########
  35-39  18.1% #########
  40-44   7.4% ####
  45-49   1.2% #
```

**Read the result.** Both experiments average about 20. The shared-link counts form two clumps, one near 5 and one near 35, and 20 itself almost never occurs.

**Refuting "$np(1-p)$ holds even when trials are dependent."** The formula predicts variance 16, but the shared-link runs give about 239. Seeing one timeout makes a bad link more likely, which makes other timeouts more likely. The indicators are therefore not independent.

### Faded Example

A sensor records 400 readings. Assume each is corrupted with probability $0.1$, independently of the others. Fill every blank.

> [!question] Complete the procedure
>
> 1. One indicator: $I=$ ______ if the reading is corrupted, otherwise ______.
> 2. Two-row table:
>
| $I$ | Probability | $(I-\mu)^2$ | Product |
| --- | --- | --- | --- |
| 1 | ______ | ______ | ______ |
| 0 | ______ | ______ | ______ |
>
> 3. $E[I]=$ ______ and $\operatorname{Var}(I)=$ ______
> 4. $E[X]=$ ______. The rule that lets these add is ______.
> 5. $\operatorname{Var}(X)=$ ______. The extra assumption needed is ______.
> 6. $\sigma=$ ______, so the typical range is ______ to ______.

> [!check]- Answer & Why
>
> 1. $I=1$ if corrupted, otherwise $0$. This makes the sum of the indicators equal to the count.
> 2. Table:
>
| $I$ | Probability | $(I-\mu)^2$ | Product |
| --- | --- | --- | --- |
| 1 | 0.1 | 0.81 | 0.081 |
| 0 | 0.9 | 0.01 | 0.009 |
>
> 3. $E[I]=0.1$ and $\operatorname{Var}(I)=0.081+0.009=0.09=(0.1)(0.9)$.
> 4. $E[X]=400(0.1)=40$, by **linearity of expectation**.
> 5. $\operatorname{Var}(X)=400(0.09)=36$, which needs **independence**.
> 6. $\sigma=\sqrt{36}=6$, so the range is $40\pm12$, or **28 to 52**. The exact binomial probability of this range is about $0.963$. The probability of exactly 40 is only about $0.066$.

### Boundary Conditions & Failure Modes

| Situation | Is mean $=np$? | Is variance $=np(1-p)$? | What to do |
| --- | --- | --- | --- |
| Fixed $n$, same $p$, independent | Yes | Yes | Use both formulas |
| Dependent trials, each with probability $p$ | **Yes** | **Not guaranteed** | Keep the mean and find the spread from the joint behavior or a simulation |
| Independent trials with different probabilities $p_i$ | Use $\sum p_i$ | Use $\sum p_i(1-p_i)$ | Add indicator by indicator (the count is no longer binomial) |
| The number of trials is not fixed in advance | This setup does not apply | This setup does not apply | Do not substitute a made-up $n$ |

Two further cautions:

- **The range is rough.** When $np$ or $n(1-p)$ is small, the distribution can be very lopsided. Compute the PMF bars directly when the probability matters.
- **A formula cannot establish its assumptions.** "Each request fails 20% of the time" says nothing about whether the requests fail independently.

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before you start.

> [!question] Unassisted problem  
> A quiz has 25 questions, each with 5 choices and one correct answer. A student guesses every question uniformly at random, with each guess independent.
>
> 1. Derive the mean and variance of the number correct, starting from one indicator. Do not begin with the final formulas.
> 2. Mark the exact line where independence is used.
> 3. Give the standard deviation and a typical range.
> 4. The student scores 11. Is that ordinary under these assumptions?

> [!check]- Answer & Why
>
> 1. Let $I_i=1$ if question $i$ is correct and $0$ otherwise, with $p=1/5=0.2$. Then $E[I_i]=0.2$ and
>
>    $$
>    \operatorname{Var}(I_i)=(0.8)^2(0.2)+(0.2)^2(0.8)=0.16
>    $$
>
>    With $X=I_1+\dots+I_{25}$, linearity gives $E[X]=25(0.2)=5$.
> 2. Independence is used on this line: $\operatorname{Var}(X)=\sum\operatorname{Var}(I_i)=25(0.16)=4$. It is not needed for the mean.
> 3. $\sigma=\sqrt4=2$, so the typical range is $5\pm4$, or **1 to 9**.
> 4. **No, it is unusual.** It is $3$ standard deviations above the mean, and $P(X\ge 11)\approx 0.0056$. This does not prove the student was not guessing. It shows that such a score would be rare if the assumptions held.

> [!question] Transfer: a new dependence  
> A box holds 4 chips, exactly 2 of them defective. You draw 2 **without replacement**, with every pair equally likely. Let $X$ be the number of defective chips drawn.
>
> 1. What is the probability that each draw, viewed on its own, is defective?
> 2. Find the distribution of $X$, then its mean and variance.
> 3. Compare with $np$ and $np(1-p)$. Explain any difference.

> [!check]- Answer & Why
>
> 1. Each draw has probability $1/2$. For the second draw, add the two paths: $\tfrac12\cdot\tfrac13+\tfrac12\cdot\tfrac23=\tfrac12$.
> 2. Multiply along the branches:
>
| $X$ | 0 | 1 | 2 |
| --- | --- | --- | --- |
| Probability | $\tfrac12\cdot\tfrac13=\tfrac16$ | $\tfrac46$ | $\tfrac12\cdot\tfrac13=\tfrac16$ |
>
> The mean is $0\cdot\tfrac16+1\cdot\tfrac46+2\cdot\tfrac16=1$. The variance is $(0-1)^2\tfrac16+0+(2-1)^2\tfrac16=\tfrac13$.
>
> 3. The mean matches $np=2(0.5)=1$, but the variance $1/3$ is **smaller** than $np(1-p)=0.5$. After one defective chip is drawn, another becomes less likely, so the draws offset each other. Dependence can widen the spread (shared link) or narrow it (this box).

### Retention Anchors

**Decision triggers**

- "How many of these $n$ things happen?" → define one indicator per thing.
- "What is the average count?" → add the probabilities.
- "How much does the count vary?" → **check independence first**, then add the variances.
- "What count should I expect to see?" → give a range around $np$, not a single number.

**Invariants**

| Quantity | One trial | $n$ independent trials with the same $p$ |
| --- | --- | --- |
| Mean | $p$ | $np$ |
| Variance | $p(1-p)$ | $np(1-p)$ |
| Standard deviation | $\sqrt{p(1-p)}$ | $\sqrt{np(1-p)}$ |

**Error traps**

- Treating $np$ as the count that will happen.
- Reporting the variance when asked for the standard deviation.
- Multiplying the standard deviation by $n$. Variances add under independence, and you take the square root **afterward**.
- Concluding that trials are independent because they share the same $p$.

**One-line rebuild:** make the two-row table, add $n$ copies for the mean, and check independence before adding the variances.

## Geometric: Waiting for the First Success

## Geometric: Waiting for the First Success

### Advance Organizer

**Where you are.** A *distribution* is the list of values a random variable can take, with the probability of each. This chapter treats each named distribution as a story with assumptions. The **binomial** story fixes the number of tries and counts successes. Today's **geometric** story reverses that: keep trying until the first success and count how long it took.

**What you bring.**

- **At least one (ch05.it02):** for independent tries with the same success chance $p$, $P(\text{at least one success in } k \text{ tries}) = 1-(1-p)^k$.
- **Expectation (ch06.it03):** $E[X]$ is the probability-weighted average, which is also what the average of many repetitions settles near.
- **Algebra:** you can rearrange an equation to find one unknown.

**The problem.** A script calls an unreliable server. It retries until one call works. How many calls should you expect, and how likely is a very long wait?

**The story's assumptions:**

1. Each try ends in success or failure.
2. Every try has the same success probability $p$, with $p>0$.
3. Tries are **independent**: earlier results do not change the chance on a later try.
4. You keep going until the first success.

> [!question] Entry Prediction  
> Each call succeeds with probability $0.2$, and the assumptions above hold. Write down an answer and a reason for each.
>
> 1. The script has failed 5 times in a row. Is the chance that call 6 succeeds **higher than**, **equal to**, or **lower than** $0.2$?
> 2. The average wait turns out to be 5 calls. What share of runs needs **more than** 5 calls: almost none, about a third, or about half?

> [!check]- Answer & Why
>
> 1. **Equal to $0.2$.** Assumptions 2 and 3 say call 6 has the same chance no matter what happened before. A failure streak does not build up any "credit".
> 2. **About a third** ($0.8^5 \approx 0.328$). An average of 5 is not a deadline. Some runs finish on call 1, and others take 15 or more.
>
> If you chose differently, keep your reason in mind. The tables below test it directly.

---

### Concrete-to-Abstract Model

#### Step 1: Simulate the retries

Run this script. `random.random()` draws a pseudo-random number from 0 up to 1, so it falls below `0.2` about 20% of the time.

```python
import random

def tries_until_success(p):
    tries = 0
    while True:
        tries = tries + 1
        if random.random() < p:      # this try succeeds
            return tries             # stop at the FIRST success

random.seed(7)
p = 0.2
runs = 100000

results = []
for i in range(runs):
    results.append(tries_until_success(p))

for k in range(1, 6):
    print("first success on try", k, ":", results.count(k) / runs)

over_5 = 0
for x in results:
    if x > 5:
        over_5 = over_5 + 1

print("needed more than 5 tries:", over_5 / runs)
print("of those, succeeded on try 6:", results.count(6) / over_5)
print("average tries:", sum(results) / runs)
```

Your output should be close to these values:

| Quantity | Expect about |
| --- | --- |
| First success on tries 1, 2, 3, 4, 5 | 0.20, 0.16, 0.128, 0.102, 0.082 |
| Needed more than 5 tries | 0.328 |
| Of those, succeeded on try 6 | 0.20 |
| Average tries | 5.0 |

#### Step 2: Count it by hand

Picture 3,125 runs that behave *exactly* in proportion. Real runs wobble around these counts. At each try, 20% of the runs **still waiting** succeed and leave.

| Try $k$ | Waiting before try $k$ | Succeed on try $k$ | Share of **all 3,125** | Share of **those still waiting** |
| --- | --- | --- | --- | --- |
| 1 | 3,125 | 625 | 0.2 | 0.2 |
| 2 | 2,500 | 500 | 0.16 | 0.2 |
| 3 | 2,000 | 400 | 0.128 | 0.2 |
| 4 | 1,600 | 320 | 0.1024 | 0.2 |
| 5 | 1,280 | 256 | 0.08192 | 0.2 |

After try 5, there are 1,024 runs still waiting.

The last two columns answer different questions because they use different reference wholes. The share of all runs **falls**, since fewer runs survive to reach later tries. The share among survivors **stays at 0.2**.

#### Step 3: See the structure

```mermaid
flowchart LR
    T1["Try 1"] -->|"success 0.2"| S1["X = 1<br/>0.2"]
    T1 -->|"fail 0.8"| T2["Try 2"]
    T2 -->|"success 0.2"| S2["X = 2<br/>0.8 × 0.2"]
    T2 -->|"fail 0.8"| T3["Try 3"]
    T3 -->|"success 0.2"| S3["X = 3<br/>0.8 × 0.8 × 0.2"]
    T3 -->|"fail 0.8"| R["X > 3<br/>0.8 × 0.8 × 0.8"]
```

Let $X$ be the **number of tries up to and including the first success**. Its possible values are $1, 2, 3, \dots$ with no fixed upper limit.

#### Step 4: Name the pattern

**Geometric PMF** (probability mass function: the probability of each exact value). To get $X=k$, you need $k-1$ failures and then one success:

$$
P(X=k)=(1-p)^{k-1}\,p
$$

There is only one possible order (F, F, …, F, S), so there is no "n choose k" factor. When $k=1$, there are no failures, and $(1-p)^0=1$.

**Tail** (the chance the wait is longer than $k$). $X>k$ means exactly that the first $k$ tries all failed:

$$
P(X>k)=(1-p)^k
$$

Its complement is your "at least one" rule: $P(X\le k)=1-(1-p)^k$. As $k$ grows, $(1-p)^k$ shrinks toward 0, so a run that never finishes gets no share of the probability in the limit.

#### Step 5: Memorylessness

Suppose $m$ tries have already failed. What is the chance of needing **more than $n$ further** tries?

Use $P(A\mid B)=P(A \text{ and } B)/P(B)$. Anyone waiting more than $m+n$ tries has also waited more than $m$, so "A and B" is simply $X>m+n$.

$$
P(X>m+n \mid X>m)=\frac{(1-p)^{m+n}}{(1-p)^{m}}=(1-p)^n=P(X>n)
$$

This property is called **memorylessness**: given your past failures, the remaining wait has the same distribution as a brand-new wait.

#### Step 6: The first-step equation for the mean

Go back to the 3,125 runs and count **all tries made**.

- Every run makes a first try, giving 3,125 tries.
- 2,500 runs fail it. By memorylessness, each is back at the start and needs $E[X]$ **more** tries on average.

$$
\text{total tries}=3125+2500\,E[X]
$$

Divide by 3,125 runs to get the average:

$$
E[X]=1+0.8\,E[X]
$$

```mermaid
flowchart TD
    A["Start: E of X tries expected"] --> B["Make one try: costs 1"]
    B -->|"success, chance p"| C["Stop: 0 more tries"]
    B -->|"fail, chance 1 − p"| D["Same position as the start:<br/>E of X more tries expected"]
    D -.->|"same unknown"| A
```

In general:

$$
E[X]=1+(1-p)\,E[X]\quad\Rightarrow\quad p\,E[X]=1\quad\Rightarrow\quad E[X]=\frac1p
$$

Solving this way requires $E[X]$ to be a finite number. That is true whenever $p>0$; this unit uses the fact without proving it.

**Invariant (what stays the same):** while you are still waiting, the next try succeeds with chance $p$, and the expected number of further tries is $1/p$.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the server, $p=0.2$

**Check the model first.** Each call succeeds or fails. We are *assuming* a constant $p$, independent calls, and unlimited retries.

| Question | Calculation | Why this step |
| --- | --- | --- |
| First success on call 4? | $0.8^3\times0.2=0.1024$ | Three failures, then one success |
| More than 4 calls? | $0.8^4=0.4096$ | Only requires four failures |
| Success within 4 calls? | $1-0.4096=0.5904$ | Complement of the line above |
| Already failed 4; more than 3 further calls? | $0.8^3=0.512$ | Memorylessness: restart the count |
| Mean number of calls? | $E=1+0.8E$, so $E=5$ | One call, plus a restart 80% of the time |
| Mean number of **failures**? | $5-1=4$ | Exactly one of the calls is the success |

**Two counting conventions.** $X$ counts *tries* and starts at 1. Let $Y=X-1$ count *failures before success*; it starts at 0, with $P(Y=k)=(1-p)^k p$ and $E[Y]=1/p-1$. Books and software differ, so check which one is meant.

**Planning a retry limit.** How many calls give at least a 95% chance of success? You need $0.8^k\le0.05$. Repeated multiplication gives $0.8^{13}\approx0.055$ (not enough) and $0.8^{14}\approx0.044$ (enough). The answer is **14 calls**, far more than the mean of 5.

#### Faded example: your turn

> [!question] A sensor connects on each attempt with probability $0.25$, independently, until it succeeds  
> Fill in the blanks.
>
> 1. $P(X=3)=(\_\_\_)^{2}\times\_\_\_=\_\_\_$
> 2. $P(X>3)=\_\_\_$
> 3. $P(X>6\mid X>4)=P(X>\_\_\_)=\_\_\_$
> 4. $E[X]=\_\_\_+\_\_\_\times E[X]$, so $E[X]=\_\_\_$
> 5. Expected failed attempts $=\_\_\_$

> [!check]- Answer & Why
>
> 1. $(0.75)^2\times0.25=0.140625$. Two failures must come before the success.
> 2. $0.75^3=0.421875$. All of the first three attempts fail.
> 3. $P(X>2)=0.75^2=0.5625$. Four failures are already known, so only the **2** further attempts matter.
> 4. $E[X]=1+0.75\,E[X]$, so $0.25\,E[X]=1$ and $E[X]=4$. The "1" is the try you always make.
> 5. $4-1=3$. Remove the one successful attempt.

#### Misconception 1: "After many failures, success is due"

**Why it is wrong under this model:** try 6 uses a fresh draw. Nothing in it reads the earlier results. In the table, the survivors' success share was 0.2 on every row.

**"But the long-run frequency must settle at 0.2!"** It does, by **dilution**, with no need for compensation. Start with 10 straight failures and then continue at the normal rate:

| Later tries | Expected successes | Overall success share |
| --- | --- | --- |
| 990 | 198 | $198/1{,}000=0.198$ |
| 9,990 | 1,998 | $1{,}998/10{,}000=0.1998$ |

The early streak is never repaid. It just becomes a tiny part of a large total.

**A related reference-whole error:** $P(X=6)=0.8^5\times0.2\approx0.066$ is measured **before anything happens**. $P(X=6\mid X>5)=0.2$ is measured **among runs that already failed 5 times**.

#### Misconception 2: "The mean is 5, so 5 tries guarantees success"

$P(X>5)=0.8^5\approx0.328$, so about one run in three is still waiting. Rolling a die until the first six is similar: the mean is 6 rolls, yet $(5/6)^6\approx0.335$ of runs need more.

The mean is a **balance point**, not a limit. More than half of server runs finish within 4 calls ($0.5904$), while a few very long waits pull the average up to 5.

#### Where the model breaks: a persistent outage

Suppose 5% of retry sessions happen during an outage that lasts the whole session, so $p=0$. In the other 95%, $p=0.2$ and calls are independent.

You see 5 failures. Weight each explanation by how common it is (its **base rate**):

| Server state | Prior | Chance of 5 failures | Product |
| --- | --- | --- | --- |
| Up | 0.95 | 0.32768 | 0.3113 |
| Down | 0.05 | 1 | 0.0500 |
| Total | 1.00 |  | 0.3613 |

$$
P(\text{down}\mid 5 \text{ failures})=\frac{0.0500}{0.3613}\approx0.138
$$

$$
P(\text{next call succeeds}\mid 5 \text{ failures})\approx(1-0.138)\times0.2\approx0.172
$$

Before any calls, the success chance was $0.95\times0.2=0.19$. After 5 failures it is **lower**, and after 20 failures it is about $0.036$. The failures are evidence that something is wrong.

- **Independence:** calls are independent *once you know the server state*. When the state is unknown, this shared cause makes the calls dependent.
- **Conditional inversion:** $P(5 \text{ failures}\mid\text{down})=1$, but $P(\text{down}\mid 5 \text{ failures})\approx0.138$.
- **Base-rate neglect:** treating "up" and "down" as equally common would give about $0.75$ instead of $0.138$.

---

### Exit Check (Production & Transfer)

Work without looking back. A calculator is fine.

> [!question] 1. Explain the cause  
> A friend says: "My chance is 0.2 and the average wait is 5. I've failed 4 times, so try 5 has to work." Assume the geometric model holds. Identify **two** errors and explain each.

> [!check]- Answer & Why  
> **Error 1: treating the average as a guarantee.** The mean averages short and long waits. $P(X>5)=0.8^5\approx0.328$, so many runs go past it.
>
> **Error 2: thinking past failures raise the next chance.** Independence and constant $p$ mean try 5 still succeeds with probability $0.2$. After 4 failures, the expected number of *further* tries is still 5.

> [!question] 2. New setting: treasure chests  
> Each chest in a game contains a rare item with probability $0.1$, independently. You open chests until you get one.
>
> a. Find the chance the first item is in chest 3.  
> b. Find the chance you need more than 10 chests.  
> c. You have opened 20 empty chests. Find the chance you need more than 5 further chests.  
> d. Write and solve the first-step equation. State the expected number of chests **and** of empty chests.  
> e. Each chest costs 30 coins. Find the expected total cost.

> [!check]- Answer & Why  
> a. $0.9^2\times0.1=0.081$: two empty chests, then the item.
>
> b. $0.9^{10}\approx0.349$: the first 10 are all empty.
>
> c. $0.9^5\approx0.590$: memorylessness makes the 20 earlier chests irrelevant to the remaining wait.
>
> d. $E=1+0.9E$, so $E=10$ chests. Empty chests: $10-1=9$.
>
> e. Cost is $30X$, so $E[30X]=30\,E[X]=300$ coins. This is an average, not a spending limit.

> [!question] 3. Transfer: is it still geometric?  
> In 10% of login sessions, the network is down for the whole session. Otherwise each attempt succeeds with probability $0.5$, independently. A user has failed 3 times.
>
> a. Find the probability the network is down.  
> b. Find the probability the next attempt succeeds.  
> c. Which geometric assumption fails for a randomly chosen session?

> [!check]- Answer & Why  
> a. Down: $0.1\times1=0.1$. Up: $0.9\times0.5^3=0.1125$. So $P(\text{down}\mid 3 \text{ failures})=0.1/0.2125\approx0.471$. Both the evidence and the base rate matter.
>
> b. $(1-0.471)\times0.5\approx0.265$, down from $0.9\times0.5=0.45$ on the first attempt. Weight the success chance by the updated chance of each state.
>
> c. Across randomly chosen sessions, **independence** fails: each failure changes what you believe about the shared network state, and therefore the next success chance. Sessions also do not share one $p$. Within a session known to be up, the geometric model applies. In a session known to be down, no success ever arrives.

**Ready to move on** if you can solve 2(a–d) unaided and say why the answer to 3(b) changes while the answer to 2(c) does not depend on the past.

---

### Retention Anchors

**Core primitives** ($X$ counts tries, including the success)

| Idea | Formula | Meaning |
| --- | --- | --- |
| Exact wait | $P(X=k)=(1-p)^{k-1}p$ | $k-1$ failures, then success |
| Long wait | $P(X>k)=(1-p)^k$ | First $k$ tries all fail |
| Memorylessness | $P(X>m+n\mid X>m)=P(X>n)$ | Past failures do not shorten the remaining wait |
| Mean wait | $E=1+(1-p)E$, so $E=1/p$ | One try, then perhaps start again |
| Failures only | $Y=X-1$, $E[Y]=1/p-1$ | Drop the successful try |

**Causal edges**

- Constant $p$ and independence → multiply along the single failure path → PMF and tail.
- Fresh, identical future → memorylessness → first-step equation.
- Hidden shared cause → failures carry information → dependence.

**Boundary conditions.** Check these before using the formulas:

- **$p$ changes between tries** (learning, fatigue, backing off until a server recovers): these formulas do not apply as written.
- **Persistent outage or other hidden state:** update the state using base rates.
- **A retry cap** (give up after 3): the number of tries made cannot exceed 3, so it is not geometric.
- **$p=0$:** success never arrives, and $1/p$ is undefined.

## Poisson: Rare Events in Many Tiny Slots

## Poisson: Rare Events in Many Tiny Slots

### Advance Organizer

**Where you are.** Chapter 7 treats each distribution as a story with assumptions. The binomial story counts successes in a fixed number of trials, $n$. This unit handles counts where no natural $n$ exists, such as calls to a help line in one minute. You can count the calls that happened, but not the "calls that could have happened."

**Three refreshers**

- **Powers and factorials:** $3^2 = 3\times3 = 9$, $3! = 3\times2\times1 = 6$, and $0! = 1$.
- **At least one:** with independent trials, $P(\text{at least one}) = 1 - P(\text{none})$.
- **Binomial mean and spread:** adding $n$ independent success/failure indicators, each with success chance $p$, gives mean $np$ and variance $np(1-p)$.

**Two words.** A **window** is the stretch you count over (one minute, one page). A **rate** is the *average* count per window.

Our running case is a help line that averages **3 calls per minute**.

> [!question] Entry Prediction  
> Chop one minute into more and more tiny time slots, keeping the average at 3 calls per minute. What happens to the chance of **no calls** in the whole minute?
>
> - (A) It shrinks toward 0, because there are more slots where a call could happen.
> - (B) It grows toward 1, because each slot almost never has a call.
> - (C) It settles at some number strictly between 0 and 1.
>
> Commit to one and give your reason.

> [!check]- Answer & Why  
> **(C).** It settles near **0.0498**.
>
> More slots give more chances for a call, but each chance is proportionally smaller. Argument (A) notices only the first change, and argument (B) notices only the second. The two changes balance.

### Concrete-to-Abstract Model

#### Grounded case: one minute, chopped finer

Cut the minute into 60 one-second slots. Assume:

1. Each slot holds either 0 calls or 1 call.
2. Every slot has the same chance $p$ of a call.
3. Slots are independent.

That is a binomial setting. To average 3 calls we need $np = 3$, so $p = 3/60 = 0.05$.

The weak point is assumption 1: two calls can arrive in the same second. Finer slots make that less of a problem.

| Slots $n$ | Slot length | $p = 3/n$ | Mean $np$ | Variance $np(1-p)$ |
| --- | --- | --- | --- | --- |
| 60 | 1 s | 0.05 | 3 | 2.85 |
| 600 | 0.1 s | 0.005 | 3 | 2.985 |
| 6,000 | 0.01 s | 0.0005 | 3 | 2.9985 |

Here is $P(X = k)$, where $X$ is the number of calls in the minute. The last column is the formula you are about to build.

| $k$ | $n=60$ | $n=600$ | $n=6{,}000$ | **Poisson** |
| --- | --- | --- | --- | --- |
| 0 | 0.04607 | 0.04941 | 0.04975 | **0.04979** |
| 1 | 0.14548 | 0.14899 | 0.14932 | **0.14936** |
| 2 | 0.22588 | 0.22423 | 0.22406 | **0.22404** |
| 3 | 0.22985 | 0.22460 | 0.22410 | **0.22404** |
| 4 | 0.17238 | 0.16845 | 0.16807 | **0.16803** |
| 5 | 0.10162 | 0.10090 | 0.10083 | **0.10082** |
| 6 | 0.04903 | 0.05028 | 0.05040 | **0.05041** |
| 7 | 0.01990 | 0.02144 | 0.02159 | **0.02160** |

Each row settles. In natural frequencies, out of 1,000 minutes you expect about 50 with no calls, 149 with one, and 224 with two.

#### Run it: simulate and compute

```python
import math, random

def binom(n, p, k):
    return math.comb(n, k) * p**k * (1 - p)**(n - k)

def poisson(lam, k):
    return math.exp(-lam) * lam**k / math.factorial(k)

lam = 3
print(" k   n=60     n=600    n=6000   Poisson")
for k in range(8):
    row = [binom(n, lam/n, k) for n in (60, 600, 6000)]
    print(f"{k:2d}  " + "  ".join(f"{x:.5f}" for x in row) + f"  {poisson(lam,k):.5f}")

for lam in (3, 1):
    probs = [poisson(lam, k) for k in range(60)]
    total = sum(probs)
    mean = sum(k*pr for k, pr in enumerate(probs))
    var = sum((k-mean)**2*pr for k, pr in enumerate(probs))
    print(f"lambda={lam}: total={total:.6f} mean={mean:.6f} variance={var:.6f}")

def one_minute():
    calls = 0
    for slot in range(600):
        if random.random() < 3/600:
            calls += 1
    return calls

random.seed(1)
trials = 20000
tally = {}
for t in range(trials):
    c = one_minute()
    tally[c] = tally.get(c, 0) + 1
print("simulated shares")
for k in range(8):
    print(k, f"{tally.get(k,0)/trials:.4f}")
```

The simulated shares for $k = 0,1,2,3$ are **0.0492, 0.1447, 0.2302, 0.2240**. They are close to the table but not identical, because 20,000 random minutes still carry chance variation.

#### A new number: $e$

A **settling value** is a number that a calculation gets closer and closer to as you push it further. Watch $(1 + 1/n)^n$:

| $n$ | 1 | 10 | 100 | 1,000 | 1,000,000 |
| --- | --- | --- | --- | --- | --- |
| $(1+1/n)^n$ | 2 | 2.59374 | 2.70481 | 2.71692 | 2.71828 |

That settling value is called $e \approx 2.71828$.

Our "no calls" chance has a similar shape. Every one of the $n$ slots must be empty, so it is $(1 - 3/n)^n$:

| $n$ | 60 | 600 | 6,000 | settles at |
| --- | --- | --- | --- | --- |
| $(1-3/n)^n$ | 0.04607 | 0.04941 | 0.04975 | 0.04979 |

That value is $1/e^3$, written $e^{-3}$. A negative exponent means "1 divided by the positive power." In general:

$$
\left(1-\frac{\lambda}{n}\right)^n \text{ settles toward } e^{-\lambda} = \frac{1}{e^{\lambda}}
$$

The symbol $\lambda$ ("lambda") stands for the average count in the window. For a decimal $\lambda$, use your calculator's $e^x$ key or `math.exp(-lam)`.

The tables *support* this pattern but do not prove it. The general proof uses calculus, and we take the result as given.

#### From slots to a formula

Start with the binomial PMF, using $p = \lambda/n$, and regroup it into four pieces:

$$
P(X=k) = \underbrace{\frac{n(n-1)\cdots(n-k+1)}{n^k}}_{A}\times\underbrace{\frac{\lambda^k}{k!}}_{B}\times\underbrace{\left(1-\frac{\lambda}{n}\right)^{n}}_{C}\times\underbrace{\frac{1}{(1-\lambda/n)^{k}}}_{D}
$$

Check it with $k=2$, $\lambda=3$, $n=6000$:

| Piece | Value here | As $n$ grows, with $k$ fixed |
| --- | --- | --- |
| $A$ | 0.999833 | settles to 1 |
| $B$ | 4.5 | does not change |
| $C$ | 0.049750 | settles to $e^{-\lambda}$ |
| $D$ | 1.001001 | settles to 1 |
| Product | 0.224060 | settles to $B \times e^{-\lambda}$ |

```mermaid
flowchart TD
  W["One window with average count λ"] --> S["Cut into n independent slots"]
  S --> B["Binomial with p = λ/n"]
  B --> L["Make n large, so p is small and np stays λ"]
  L --> E["All-slots-empty chance settles to e^(−λ)"]
  L --> R["Pieces A and D settle to 1"]
  E --> P["Poisson PMF"]
  R --> P
```

#### The invariant: the Poisson PMF

$$
\boxed{P(X=k) = e^{-\lambda}\,\frac{\lambda^k}{k!}}\qquad k = 0, 1, 2, 3, \ldots
$$

- $\lambda$ is the average count **for the window you are asking about**.
- $k$ has no upper limit, although large values become extremely unlikely.
- **Mean $= \lambda$ and variance $= \lambda$.** The slot model has mean $np=\lambda$ and variance $np(1-p) = \lambda(1-p)$. As $p$ shrinks, $(1-p)$ settles to 1. The standard deviation is therefore $\sqrt{\lambda}$.

The script confirms this numerically. For $\lambda=3$ it prints mean 3.000000 and variance 3.000000. For $\lambda=1$ both are 1.000000. It adds only the first 60 values of $k$, since the rest are negligible here.

**The story it assumes**

| Assumption | Help-line meaning |
| --- | --- |
| Events arrive one at a time | A fine enough slot almost never holds two calls |
| Separate stretches are independent | A call now does not change the chance of a call later |
| The rate is constant | Equal-length stretches have equal chances |

"Rare" describes **each tiny slot**, not the whole window. A window can average 30 events.

### Worked → Faded Practice + Misconception Repair

#### Worked example 1: probabilities by hand

**Problem.** With $\lambda = 3$ per minute, find $P(\text{at least 3 calls})$.

| Step | Calculation | Why |
| --- | --- | --- |
| 1 | $e^{-3} = 0.0498$ | The chance of an empty minute |
| 2 | $P(0) = 0.0498\times 3^0/0! = 0.0498$ | $3^0=1$ and $0!=1$ |
| 3 | $P(1) = 0.0498\times 3/1 = 0.1494$ | One call |
| 4 | $P(2) = 0.0498\times 9/2 = 0.2240$ | Two calls |
| 5 | $P(\le 2) = 0.4232$ | Different counts are mutually exclusive, so add |
| 6 | $P(\ge 3) = 1 - 0.4232 = 0.5768$ | The complement avoids an endless sum |

**Shortcut.** Each term is the previous one times $\lambda/k$. For example, $P(3) = P(2)\times 3/3 = 0.2240$.

#### Worked example 2: change the window

**Problem.** Find the chance of no calls in **20 seconds**.

1. A 20-second window is $20/60 = 1/3$ of a minute.
2. It holds one third as many slots, each with the same $p$. So $np$ is one third as large: $\lambda_{20} = 3\times\frac13 = 1$.
3. $P(0) = e^{-1} = 0.3679$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 110" width="100%" role="img" aria-label="Rate splits across windows" fill="none" stroke="currentColor">  
 <title>Splitting a one-minute rate into three windows (svg_diagram)</title>  
 <text x="300" y="18" text-anchor="middle" fill="currentColor" stroke="none" font-size="14">One minute: λ = 3 (svg_diagram)</text>  
 <rect x="30" y="32" width="180" height="40" />  
 <rect x="210" y="32" width="180" height="40" />  
 <rect x="390" y="32" width="180" height="40" />  
 <text x="120" y="57" text-anchor="middle" fill="currentColor" stroke="none" font-size="14">20 s: λ = 1</text>  
 <text x="300" y="57" text-anchor="middle" fill="currentColor" stroke="none" font-size="14">20 s: λ = 1</text>  
 <text x="480" y="57" text-anchor="middle" fill="currentColor" stroke="none" font-size="14">20 s: λ = 1</text>  
 <text x="300" y="96" text-anchor="middle" fill="currentColor" stroke="none" font-size="13">An empty minute means all three blocks are empty</text>  
</svg>

#### Misconception 1: "λ stays the same when the window changes"

Test it. An empty minute means three independent empty 20-second blocks, so their probabilities must multiply to $P(\text{empty minute}) = 0.0498$.

| Choice for a 20 s block | $P(\text{empty block})$ | Three blocks multiplied | Matches 0.0498? |
| --- | --- | --- | --- |
| Wrong: keep $\lambda=3$ | 0.0498 | 0.00012 | No |
| Right: use $\lambda=1$ | 0.3679 | 0.0498 | Yes |

**Repair:** first write down the window, then compute $\lambda = \text{rate}\times\text{window length}$. Rescale $\lambda$, not the final probability.

#### Faded example: your turn

A book averages **0.4 typos per page**. Assume the Poisson story holds. A chapter has 5 pages. The window is now a stretch of paper instead of time.

> [!question] Fill the blanks
>
> 1. $\lambda$ for the chapter $= 0.4 \times$ ____ $=$ ____
> 2. $P(\text{exactly 1 typo}) = e^{-\square}\times$ ____ $/$ ____ $=$ ____
> 3. $P(\text{at least 1 typo}) = 1 -$ ____ $=$ ____

> [!check]- Answer & Why
>
> 1. $\lambda = 0.4\times5 = 2$. The question asks about 5 pages, so the average must be for 5 pages.
> 2. $P(1) = e^{-2}\times 2^1/1! = 0.2707$.
> 3. $P(\ge1) = 1 - e^{-2} = 1 - 0.1353 = 0.8647$. "No typos" is the single case to subtract.

#### Misconception 2: "Any count of events over time is Poisson"

Both counterexamples below average 3 calls per minute.

**Bursts.** Every caller rings twice in quick succession. The number of *callers* is Poisson with $\lambda=1.5$, and calls $= 2\times$ callers. An odd number of calls is now impossible.

**Varying rate.** Half of all minutes are quiet ($\lambda=1$) and half are busy ($\lambda=5$). You do not know which kind you have. By the law of total probability:

$$
P(0) = 0.5\,e^{-1} + 0.5\,e^{-5} = 0.1873
$$

| Model, mean 3 | $P(0)$ | $P(1)$ |
| --- | --- | --- |
| Poisson | 0.0498 | 0.1494 |
| Bursts in pairs | 0.2231 | 0 |
| Quiet/busy mix | 0.1873 | Not Poisson either |

- **Bursts break independence:** one call guarantees a partner.
- **Mixing creates dependence:** an empty first half suggests a quiet minute, which changes the chance for the second half.
- **Spread changes too:** with pairs, the variance is $2^2\times1.5 = 6$, not 3.

If you **know** a minute is busy, and the Poisson assumptions hold within it, use $\lambda=5$. If the rate follows a known schedule within a window, do not split the window's $\lambda$ in proportion to time. A slow first half and a busy second half need different values.

**Another boundary.** In 10 fair coin flips, the mean number of heads is 5, but $p=0.5$ is not small. The binomial variance is 2.5, not 5. A Poisson model would even allow 11 heads.

### Exit Check (Production & Transfer)

Work without looking back. Write your reasoning before opening each answer.

> [!question] 1. Explain the cause  
> A classmate says, "Poisson variance equals the mean just because someone defined it that way." Use slots to explain where the equality comes from. Why is it not exact with 60 slots and $\lambda=3$?

> [!check]- Answer & Why  
> Each slot is a success/failure indicator with mean $p$ and variance $p(1-p)$. The $n$ slots are independent, so both means and variances add:
>
> - Mean $= np = \lambda$
> - Variance $= np(1-p) = \lambda(1-p)$
>
> They differ only by the factor $(1-p)$. With 60 slots, $p=0.05$, so the variance is $3\times0.95=2.85$. As slots become finer, $p$ shrinks and the factor settles to 1. The equality follows from many independent, rarely successful slots.

> [!question] 2. Produce it in a new setting  
> A sky watcher sees meteors at an average of **12 per hour**. Assume the Poisson story holds. For a **10-minute** watch:
>
> 1. Find $\lambda$.
> 2. Find $P(0)$, $P(2)$, and $P(\text{at least 3})$.
> 3. State the mean, variance, and standard deviation. Then change the script's `(3, 1)` to your $\lambda$ alone, written `(value,)`, and check the mean and variance numerically.
> 4. Out of 1,000 such watches, about how many see nothing?
> 5. Name one event that would break the model.

> [!check]- Answer & Why
>
> 1. $\lambda = 12\times10/60 = 2$, because the window is one sixth of an hour.
> 2. $P(0)=e^{-2}=0.1353$ and $P(2)=e^{-2}\times4/2=0.2707$. Also $P(1)=0.2707$, so $P(\ge3)=1-(0.1353+0.2707+0.2707)=0.3233$.
> 3. Mean 2, variance 2, standard deviation $\sqrt2\approx1.41$. The script should print 2.000000 for both mean and variance.
> 4. About 135, from $1000\times0.1353$.
> 5. Possible answers: one rock breaks into several visible streaks (bursts), or meteor activity rises sharply during the night (the rate is not constant).

> [!question] 3. Transfer: which kind of hour was it?  
> A support inbox has **calm** hours (Poisson, $\lambda=0.5$) and **outage** hours (Poisson, $\lambda=4$). Outages make up **10%** of hours. In one hour you receive exactly **3 messages**.
>
> Find $P(\text{outage}\mid 3)$. Explain why it is not the same as $P(3\mid\text{outage})$.

> [!check]- Answer & Why  
> **Likelihoods**
>
> - $P(3\mid\text{calm}) = e^{-0.5}\times0.5^3/3! = 0.0126$
> - $P(3\mid\text{outage}) = e^{-4}\times4^3/3! = 0.1954$
>
> **Bayes' rule**
>
> $$
> P(\text{outage}\mid3)=\frac{0.10\times0.1954}{0.10\times0.1954+0.90\times0.0126}\approx0.632
> $$
>
> In 1,000 hours, about 19.5 are outage hours with 3 messages and 11.4 are calm hours with 3 messages. The share of outages is $19.5/30.9\approx0.63$.
>
> **Why the two differ.** $P(3\mid\text{outage})\approx0.195$ asks how often outage hours produce 3 messages. $P(\text{outage}\mid3)\approx0.63$ asks how many of the 3-message hours are outages.
>
> **Base-rate trap.** Three messages are about 15 times as likely during an outage. If you ignored that outages are uncommon and treated both kinds as equally likely beforehand, you would get about 0.94.

### Retention Anchors

**Core primitives**

- $P(X=k)=e^{-\lambda}\lambda^k/k!$
- $\lambda$ = average count in the stated window
- Mean = variance = $\lambda$, and standard deviation = $\sqrt\lambda$
- $e\approx2.71828$

**Causal edges**

- More slots with $np$ fixed → smaller $p$ → binomial probabilities settle to Poisson.
- All slots empty → $(1-\lambda/n)^n$ → $e^{-\lambda}$.
- $(1-p)$ settles to 1 → variance matches the mean.
- Longer window at a constant rate → proportionally larger $\lambda$.

**Boundary conditions**

- **Use it** when events arrive one at a time, separate stretches are independent, and the rate is constant.
- **It breaks** with bursts, an unknown mix of rates, or too few trials with a $p$ that is not small.
- **A varying rate** means you cannot rescale $\lambda$ by window length alone.

## Which Story Is It? Choose and Defend a Model

## Which Story Is It? Choose and Defend a Model

### Advance Organizer

So far you have started with a **story** (a description of how chance works) and computed probabilities from it. This unit runs the other way: you start with data and ask which story could have produced it. Three terms come first.

- A **generating mechanism** is the real process that produces each number, such as "test 20 chips and count the faulty ones."
- A **family** is a named type of probability rule with adjustable settings, such as binomial with settings $n$ and $p$.
- A **diagnostic** is a number or pattern that a story predicts and that you can compare with data.

Here are the earlier tools you need, one sentence each.

| Tool | Refresher |
| --- | --- |
| Arrangements and selections | $\binom{n}{k}$ counts the ways to choose $k$ items when order does not matter. |
| Build a model, then test it | A model assigns probabilities, and observed frequencies can count against it. |
| Binomial | For successes in $n$ independent tries with the same $p$, the mean is $np$ and the variance is $np(1-p)$. |
| Geometric | For the try on which the first success arrives, $P(X=k)=(1-p)^{k-1}p$ and the mean is $1/p$. |
| Poisson | For events in many tiny time slots, each with a small chance, $P(X=k)=e^{-\lambda}\lambda^k/k!$. |

### The four mystery datasets

These are constructed teaching data. Each column records 100 repetitions of some process. A table of how often each value occurred is called a **tally**.

| Value | A | B | C | D |
| --- | --- | --- | --- | --- |
| 0 | 12 | 14 | 45 | 0 |
| 1 | 27 | 26 | 5 | 41 |
| 2 | 28 | 27 | 17 | 23 |
| 3 | 20 | 18 | 5 | 15 |
| 4 | 9 | 10 | 13 | 8 |
| 5 | 3 | 4 | 3 | 5 |
| 6 | 1 | 1 | 8 | 4 |
| 7 | 0 | 0 | 1 | 2 |
| 8 | 0 | 0 | 3 | 1 |
| 9 | 0 | 0 | 0 | 1 |
| **Total** | **100** | **100** | **100** | **100** |

> [!question] Entry Prediction  
> Write down your answers before reading on.
>
> 1. Which column looks least like the others?
> 2. Which two columns would be hardest to tell apart?
> 3. Can the numbers alone tell you which process made each column?

> [!check]- Answer & Why
>
> 1. C is a strong choice: it has many zeros and jumps up and down. D also differs because it never shows 0.
> 2. A and B are nearly twins.
> 3. No. The numbers can make some stories hard to believe, but different processes can produce nearly the same tally.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Compute two summaries (worked)

Columns A, B and C each have a mean of exactly 2. For A:

$$
\text{mean}=\frac{0(12)+1(27)+2(28)+3(20)+4(9)+5(3)+6(1)}{100}=\frac{200}{100}=2
$$

**Variance** is the average squared distance from the mean, so weight each squared distance by its tally.

| Value $x$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $(x-2)^2$ | 4 | 1 | 0 | 1 | 4 | 9 | 16 |
| Tally in A | 12 | 27 | 28 | 20 | 9 | 3 | 1 |
| Product | 48 | 27 | 0 | 20 | 36 | 27 | 16 |

The products add to 174, so the variance is $174/100=1.74$. The same steps give 1.92 for B and 5.30 for C.

The means match, but C is far more spread out. That is a clue about its mechanism.

#### Step 2: Reveal the stories

| Column | What one number records |
| --- | --- |
| A | Faulty chips among 20 tested from a very large production run |
| B | Support messages arriving in one 10-minute window |
| C | Customers entering a café in one 1-minute window |
| D | The attempt on which a device first connects |

A story suggests a **candidate** family. You must then examine each assumption the family makes.

#### Step 3: Audit and reject a candidate (worked: column C)

**Candidate:** Poisson with $\lambda=2$. The reason to try it is that C counts arrivals in equal time windows with no set maximum.

| Assumption | Evidence or doubt |
| --- | --- |
| The arrival rate is steady | Unknown, because the tally does not show when each window happened. |
| Arrivals come one at a time, not in clumps | Doubtful. Friends often enter together, and the counts 2, 4, 6 and 8 spike above their odd neighbors. |
| One arrival does not change the chance of another | Doubtful for the same reason: one friend entering makes another very likely. |

**Test the variance.** For Poisson, mean and variance are both $\lambda$. To see why, start with a binomial having $np=\lambda$. Its variance is $np(1-p)=\lambda(1-p)$, which approaches $\lambda$ as $p$ becomes tiny. C has mean 2 but variance 5.30.

**Test the zeros.** Poisson predicts $P(0)=e^{-2}\approx0.135$, or about 13.5 empty windows out of 100. C has 45.

**Is that just luck?** If the story were true, the number of empty windows in 100 separate windows would be binomial with $n=100$ and $p=0.135$. Its standard deviation (typical distance from the mean) is

$$
\sqrt{100(0.135)(0.865)}\approx3.4
$$

The gap is $45-13.5=31.5$, about nine standard deviations.

**Verdict:** reject this Poisson model. Group arrivals are a plausible explanation, which you could check by recording group sizes.

#### Step 4: A small-batch inspection (worked)

A box holds 10 parts, and 3 are faulty. You test 4 **without replacement**, meaning a tested part does not go back. Let $X$ be the number of faulty parts you find.

A binomial with $n=4$ and $p=0.3$ looks tempting. But after a faulty first part, the next chance of a fault is $2/9$. After a good first part, it is $3/9$. The tries are not independent.

So count directly. There are $\binom{10}{4}=210$ equally likely selections. To get $k$ faulty parts, choose $k$ of the 3 faulty and $4-k$ of the 7 good.

| $k$ | Count | Exact probability | Binomial $(4, 0.3)$ |
| --- | --- | --- | --- |
| 0 | $1\times35=35$ | 0.167 | 0.240 |
| 1 | $3\times35=105$ | 0.500 | 0.412 |
| 2 | $3\times21=63$ | 0.300 | 0.265 |
| 3 | $1\times7=7$ | 0.033 | 0.076 |
| 4 | impossible | 0 | 0.008 |

Both have mean $4(0.3)=1.2$. The exact variance is 0.56, while the binomial variance is 0.84. **A matching mean can hide a wrong model.**

Now use a box of 1,000 parts with 300 faulty, and test 4:

$$
P(X=0)=\frac{700}{1000}\cdot\frac{699}{999}\cdot\frac{698}{998}\cdot\frac{697}{997}\approx0.2395
$$

The binomial gives $0.7^4=0.2401$. Removing a few parts from a large box barely changes the fraction left. Here the binomial is a good **approximation**, although the draws are still not exactly independent. A common rule of thumb allows this when the sample is at most about one tenth of the batch. How close is close enough depends on the decision you are making.

#### Step 5: Your turn (faded: column D)

**Candidate:** geometric, because D records the try on which the first success arrives. It assumes each try has the same chance $p$ and that tries are independent.

A useful diagnostic is this: among the runs still waiting, the fraction that succeeds on the next try should stay about the same.

| Try | Still waiting before it | Succeed on it | Fraction |
| --- | --- | --- | --- |
| 1 | 100 | 41 | 0.41 |
| 2 | 59 | 23 | 0.39 |
| 3 | ? | 15 | ? |
| 4 | ? | 8 | ? |

> [!question] Complete the audit  
> Fill in the four missing values. Then state what the pattern supports and what it does not prove.

> [!check]- Answer & Why  
> Try 3 has $59-23=36$ still waiting, so the fraction is $15/36\approx0.42$. Try 4 has $36-15=21$, so the fraction is $8/21\approx0.38$.
>
> The fractions stay near 0.4, which fits a constant chance of success. This is the memorylessness idea seen in data.
>
> It does not prove independent tries. For example, you would still want to know whether one device made all the attempts, or whether a long run of failures changed how it behaved.
>
> Note that $p$ can be estimated as $1/\text{mean}=1/2.44\approx0.41$. The model's mean then matches automatically, so that match is not extra evidence.

#### Step 6: The general rule

```mermaid
flowchart TD
    Q{"What does one number record?"}
    Q -->|"Successes in a set number of tries"| S{"Drawn without replacement from a small batch?"}
    Q -->|"Try of the first success"| G["Candidate: geometric"]
    Q -->|"Events in a window, no set maximum"| P["Candidate: Poisson"]
    S -->|"Yes"| E["Count selections exactly"]
    S -->|"No"| B["Candidate: binomial"]
    G --> A["Audit every assumption"]
    P --> A
    B --> A
    A --> T{"Data contradict the model by more than luck?"}
    T -->|"Yes"| R["Reject and look for the broken assumption"]
    T -->|"No"| K["Keep provisionally, not proven"]
```

| Family | Assumptions to defend | Diagnostics |
| --- | --- | --- |
| Binomial | Set $n$, two outcomes per try, same $p$, independent tries | Values 0 to $n$; variance $=\text{mean}\times(1-p)$ |
| Geometric | Two outcomes per try, same $p$, independent tries, stop at first success | Values 1, 2, 3, …; steady success fraction among those waiting |
| Poisson | Steady rate, no clumps, independent arrivals | Values 0, 1, 2, …; variance near the mean |

**Invariant rule:** choose a candidate from the mechanism, test its predictions against data, and keep "not rejected" separate from "proven."

### First-Principles Mechanism & Misconceptions

#### Why clumps widen the spread

Suppose groups arrive as Poisson with mean 1 per window, and every group is a pair. The customer count is $X=2G$, where $G$ is the number of groups.

$$
E[X]=2(1)=2,\qquad \text{Var}(X)=2^2(1)=4
$$

The variance is twice the mean because people no longer arrive separately. One random event moves the count by two. Such a model also never gives an odd count, so the real café must include some other group sizes.

#### Why a shared cause also widens the spread

Imagine each batch of 20 chips comes from either a good day ($p=0.05$) or a bad day ($p=0.15$), with equal chances. Within a day, chips are independent.

> [!question] Predict, then run  
> Both processes below average 2 faulty chips. Will their variances match?

```python
import random

def count_successes(n, p):
    hits = 0
    for _ in range(n):
        if random.random() < p:
            hits = hits + 1
    return hits

def mean_and_variance(values):
    mean = sum(values) / len(values)
    total = 0
    for x in values:
        total = total + (x - mean) ** 2
    return mean, total / len(values)

random.seed(1)
steady = []
mixed = []
for _ in range(100000):
    steady.append(count_successes(20, 0.10))
    p_today = random.choice([0.05, 0.15])   # one rate for the whole batch
    mixed.append(count_successes(20, p_today))

print(mean_and_variance(steady))
print(mean_and_variance(mixed))
```

> [!check]- Answer & Why  
> No. Both means will be close to 2. The steady variance will be close to 1.8, and the mixed variance close to 2.75.
>
> The extra spread comes from the day changing. Good days center at 1 and bad days at 3. The average spread within a day is 1.75, and the day centers add $1^2=1$ more.
>
> The chips are independent *inside* a day but dependent *overall*: finding one faulty chip makes a bad day more likely, which raises the chance for the others.

#### Misconception 1: "The shape picks the distribution"

**Predict:** A looks like a textbook Poisson shape. Does that make it Poisson?

**Refute:** Compare the two candidates for one observed value of 2.

- Binomial $(20, 0.1)$ gives probability 0.285.
- Poisson $(2)$ gives probability 0.271.

The ratio is only about 1.05. If the 100 repetitions are independent under each model, you can multiply the ratios for all 100 values. For column A, a computer calculation gives about **1.6 to 1** in favor of binomial. That is weak evidence.

**Repair:** use the mechanism. A has exactly 20 tested chips, so 21 faults is impossible. Binomial respects that limit, while Poisson gives it a tiny positive probability. Poisson can still be a useful approximation here without being the literal story.

#### Misconception 2: "A close histogram shows the assumptions hold"

**Predict:** B fits Poisson well. Does this show that its rate was steady?

**Refute:** Take B's 100 counts and suppose they occurred in order from smallest to largest, with every quiet window early and every busy window late. The tally and histogram are unchanged, yet the steady-rate story is clearly doubtful. A tally throws away time order.

**Repair:** plot or list the counts in time order, and ask about shared causes such as outages that trigger many messages.

#### The hidden inversion and base rate

"This data is likely if the model is true" is different from "the model is likely given this data."

Here is a hypothetical set of 1,000 message streams. Only 200 truly meet the Poisson assumptions. A visual fit check passes 90% of those and 30% of the other 800.

| Stream type | Total | Pass the check |
| --- | --- | --- |
| Meets assumptions | 200 | 180 |
| Does not | 800 | 240 |
| **All** | **1,000** | **420** |

Although $P(\text{pass}\mid\text{meets})=0.90$, we get

$$
P(\text{meets}\mid\text{pass})=180/420\approx0.43
$$

Reading 90% as the answer reverses the condition. It also ignores the **base rate**, the share that met the assumptions before any check.

#### Boundary conditions

- **Small samples give weak tests.** Even truly Poisson data will rarely have variance exactly equal to its mean. With 100 windows and a mean near 2, variance divided by mean commonly lands around 0.7 to 1.3. A's 0.87 and B's 0.96 are unremarkable, while C's 2.65 is far outside.
- **One diagnostic is not a full audit.** Variance near the mean can occur in data that are not Poisson.
- **Impossible values are decisive.** If the data are recorded correctly, one value outside a model's possible values defeats that exact model.
- **Useful is different from true.** An approximation may be accurate enough for one question and too rough for another, especially one about rare large counts.

### Contrasting Cases

| Story | Choice | What decides it |
| --- | --- | --- |
| Count sixes in 12 die rolls | Binomial | Set number of tries; same chance; independent rolls |
| Count rolls until the first six | Geometric | The number of tries is the random quantity |
| Count aces in 5 cards dealt from 52 | Exact selection count; binomial is a possible approximation | No replacement; 5 of 52 is just under one tenth |
| **Non-example:** draw cards without replacement until the first ace | Not geometric | The chance changes: $4/52$, then $4/51$ after a non-ace |
| **Non-example:** count café customers who arrive in groups | Not simple Poisson | Arrivals are clumped |

### Exit Check (Unassisted Production)

Answer without looking back. Write your reasoning before opening each key.

> [!question] 1. Mechanism recall  
> Why can arrivals in pairs make the variance larger than the mean? Use $X=2G$ with $G$ Poisson with mean 3.

> [!check]- Answer & Why  
> The mean is $2(3)=6$. The variance is $2^2(3)=12$. Doubling the values doubles the mean but multiplies the variance by four, because variance uses squared distances. In the story, two arrivals are tied to one cause.

> [!question] 2. Discrimination  
> A box has 8 parts, 2 of them faulty, and you test 3 without replacement. Find the exact probability of no faults. Compare it with the binomial value, and say whether you would use the binomial.

> [!check]- Answer & Why  
> Exact: $\binom{6}{3}/\binom{8}{3}=20/56\approx0.357$. Binomial: $(0.75)^3\approx0.422$.
>
> Do not use it here. You remove 3 of 8 parts, so each result noticeably changes what remains. The sample is far above the one-tenth rule of thumb.

> [!question] 3. Novel transfer  
> A library counts books returned in 50 five-minute windows.
>
| Returns | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| Windows | 24 | 3 | 7 | 6 | 10 |
>
> Test a Poisson model. Find the mean, variance and expected number of zero windows, using $e^{-1.5}\approx0.223$. Judge the zeros against luck and give a verdict on each assumption.

> [!check]- Answer & Why  
> Mean: $(3+14+18+40)/50=1.5$.
>
> Variance: $[24(2.25)+3(0.25)+7(0.25)+6(2.25)+10(6.25)]/50=132.5/50=2.65$.
>
> Expected zeros: $50(0.223)\approx11.2$, but there are 24. The standard deviation of the zero count is $\sqrt{50(0.223)(0.777)}\approx2.9$, so the gap is over four standard deviations. **Reject** the Poisson model.
>
> - Steady rate: unknown without time order, and changing rates could explain the extra spread.
> - No clumps: doubtful, since one person may return several books.
> - Independent arrivals: doubtful for the same reason.
>
> The data reject the model but do not tell you which explanation is correct.

> [!question] 4. Defend a model  
> You count how many of the next 30 people in a lunch line belong to your class. Classmates often queue together. Name a candidate family, assess each assumption, and say what data would count against it.

> [!check]- Answer & Why  
> A starting candidate is binomial.
>
> - Set $n$: supported, since you count 30 people, assuming the line has that many.
> - Two outcomes: supported, since each person is in your class or not.
> - Same $p$: doubtful if different classes reach lunch at different times.
> - Independence: doubtful because classmates queue together.
>
> Over many comparable lines, variance well above $30p(1-p)$, by more than luck would explain, would count against it. So would long blocks of classmates far more often than the model predicts. From the story alone, I would not trust the binomial model without that check.

> [!question] 5. Direction of conditioning  
> A fit check passes 95% of streams that meet a model's assumptions and 40% of those that do not. Only 10% of streams meet them. A stream passes. What is the chance it meets the assumptions?

> [!check]- Answer & Why  
> Out of 1,000 streams, 100 meet the assumptions and 95 of them pass. The other 900 include 360 that pass. The answer is $95/(95+360)=95/455\approx0.21$.
>
> The answer is not 95%, because that is the chance of passing *given* the assumptions hold. Most passing streams come from the much larger group that does not meet them.

> [!question] 6. Spiral link: examples and counterexamples  
> A student says, "Ten datasets matched my model, so it is always right. And any surprising result disproves it." Correct both claims.

> [!check]- Answer & Why  
> Matching examples support a model but do not establish an "always" claim. A surprising result is also not automatically a disproof, because chance produces unusual results.
>
> An impossible, correctly recorded value defeats the exact model. A possible but highly unlikely pattern is evidence against it, with strength depending on how unlikely it is compared with rival explanations.

### Retention Anchors

**Primitives**

- Mechanism: how one number is produced.
- Audit: give evidence or doubt for every assumption.
- Diagnostics: possible values, mean, variance, tally pattern, and time order when available.

**Causal edges**

- Arrivals in clumps → spread above the simple Poisson prediction.
- A shared changing rate → overall dependence and extra spread.
- Sampling without replacement → each result changes what remains.
- Small sample from a large batch → little change per draw → binomial is a good approximation.

**Refuted misconceptions**

- Shape does not identify a mechanism.
- A close histogram does not verify assumptions.
- $P(\text{fit}\mid\text{model})$ is not $P(\text{model}\mid\text{fit})$, and base rates matter.
- A matching mean does not establish independence or the right spread.

**One sentence to keep:** a model can survive a test without being proven, so say what supports it, what remains doubtful and what would make you reject it.

## Chapter 7 Synthesis: Discrete Distributions as Stories With Assumptions

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    T["Bernoulli trial: success or not, with probability p"]
    T --> A{"Same p and independent trials?"}
    A -->|"Yes: fix n, count successes"| B["Binomial: path count x one path probability"]
    A -->|"Yes: repeat until first success"| G["Geometric: failures, then one success"]
    A -->|"No or doubtful"| X["Audit: changing p, shared causes, no replacement"]

    B --> I["Write the count as a sum of indicators"]
    I -->|"add probabilities: independence not needed"| M["Mean = np"]
    I -->|"independence lets variances add"| V["Variance = np(1-p)"]

    G --> TL["P(X > k) = (1-p)^k"]
    B -.->|"zero successes in k trials"| TL
    TL --> ML["Memorylessness: a fresh future after failures"]
    ML --> E["First-step equation gives mean wait 1/p"]

    B -->|"n large, p small, np = lambda"| P["Poisson: rare events in a window"]
    R["One at a time, independent stretches, constant rate"] --> P
    P --> PV["Mean = variance = lambda"]

    V --> D{"Does the data spread match?"}
    PV --> D
    D -->|"No: for example, clumps"| X
    D -->|"Yes"| S["Model survives this check, but is not proven"]
```

**The thread running through the chapter:** first ask how the number is produced, then check the assumptions, and only then pick a formula.

### Side-by-Side Discrimination Table

**The three stories**

|  | Binomial | Geometric | Poisson |
| --- | --- | --- | --- |
| **Question** | How many successes in $n$ tries? | Which try gives the first success? | How many events in this window? |
| **Fixed in advance** | Number of tries | Stop at first success | Length of window |
| **Possible values** | $0, 1, \dots, n$ | $1, 2, 3, \dots$ | $0, 1, 2, \dots$ |
| **Parameter** | $n, p$ | $p$ | $\lambda$ |
| **Mean** | $np$ | $1/p$ | $\lambda$ |
| **Variance** | $np(1-p)$ | Not derived in this chapter | $\lambda$ |
| **Typical failure** | Small batch without replacement, shared causes | Learning, fatigue, hidden outage, retry cap | Bursts, changing or mixed rates |

**Pairs that are easy to confuse**

| Confusion | How to tell them apart |
| --- | --- |
| Binomial vs. geometric | Is the number of **tries** fixed (binomial) or random (geometric)? |
| Binomial vs. Poisson | Poisson has no natural ceiling. It approximates a binomial when $n$ is large and $p$ is small. |
| Same $p$ vs. independent | Equal individual chances do not stop outcomes from moving together. |
| Mean rule vs. variance rule | Means of indicators always add. Variances add under independence, but not automatically otherwise. |
| Tries $X$ vs. failures $Y$ | $Y = X - 1$, so $E[Y] = 1/p - 1$. |
| Memorylessness vs. "I'm due" | Under the geometric model, past failures change nothing. With a hidden cause, they can make success **less** likely. |
| Good fit vs. correct model | A matching histogram or mean supports a model but does not verify how the data were produced. |

### Interleaved Practice Set

Before calculating, say which story you are using and why.

> [!question] 1. The sales calls  
> Each call ends in a sale with probability $0.2$, independently of the other calls.
>
> a) What is the chance the first 5 calls all fail?  
> b) Given that they did, what is the chance the **next** 5 also all fail?  
> c) In 5 calls, what is the chance of at least 2 sales?  
> d) In 10 calls, what are the mean and standard deviation of the number of sales?

> [!check]- Answer & Why  
> **a)** This is a geometric tail: $P(X>5) = 0.8^5 \approx 0.328$.
>
> **b)** Also $\approx 0.328$. Under constant $p$ and independence, the process is memoryless.
>
> **c)** The number of tries is fixed, so use the binomial and its complement:
>
> - $P(0) = 0.8^5 = 0.32768$
> - $P(1) = 5(0.2)(0.8^4) = 0.4096$
> - $P(\ge 2) = 1 - 0.32768 - 0.4096 \approx 0.263$
>
> **d)** Mean $= 10(0.2) = 2$. Variance $= 10(0.2)(0.8) = 1.6$, so the standard deviation is $\sqrt{1.6} \approx 1.26$.
>
> **Why it matters:** one set of calls supports two different questions. "How long until?" and "how many out of?" need different models.

> [!question] 2. The chip factory  
> A shift makes 600 chips. Assume each is defective with probability $0.005$, independently.
>
> a) Estimate the chance of at least 2 defective chips in a shift.  
> b) Records from many shifts show a mean of about 3 defects but a variance of about 11. What do you conclude?

> [!check]- Answer & Why  
> **a)** The exact model is binomial. Since $n$ is large and $p$ is small, Poisson with $\lambda = np = 3$ is a good approximation:
>
> $$
> P(X\ge 2) = 1 - e^{-3}(1+3) \approx 0.801
> $$
>
> The exact binomial answer is about $0.802$.
>
> **b)** The model predicts a variance of $600(0.005)(0.995) \approx 2.99$, or about 3 under Poisson. A variance near 11 is far larger, even though the mean matches.
>
> A likely explanation is a defect rate that differs between shifts, or a shared cause that makes defects cluster. The data alone do not say which. Check the time order, machines and material batches.
>
> **Why it matters:** the mean can look right while the probabilities of unusually good or bad shifts are badly wrong.

> [!question] 3. The small box  
> A box holds 10 parts, 3 of them defective. You inspect 4 **without replacement**.
>
> a) Find the chance of seeing no defective parts.  
> b) What is the expected number of defective parts you see?  
> c) Can you use $np(1-p)$ for the variance?  
> d) What changes if the box holds 10,000 parts, 3,000 of them defective?

> [!check]- Answer & Why  
> **a)** The chance changes after each draw, so multiply along the path:
>
> $$
> \frac{7}{10}\cdot\frac{6}{9}\cdot\frac{5}{8}\cdot\frac{4}{7} = \frac{1}{6} \approx 0.167
> $$
>
> The binomial formula would give $0.7^4 \approx 0.240$, which is a large error.
>
> **b)** $4(0.3) = 1.2$. Each draw, viewed before any results are known, has a $0.3$ chance of being defective, and indicator means add even with dependence.
>
> **c)** No. The draws are dependent. Finding a defective part makes another one less likely, so the spread is **smaller** than $4(0.3)(0.7) = 0.84$.
>
> **d)** Each draw barely changes what remains, so binomial is now a good approximation: the chance of no defective parts is about $0.240$.

> [!question] 4. Retry, then give up  
> A request succeeds on each try with probability $0.6$, independently. The system stops after success or after **3 tries**.
>
> a) What is the chance a request fails completely?  
> b) What is the expected number of tries made?  
> c) For 200 independent requests, find the mean and standard deviation of the number that fail completely.  
> d) Would a server outage affect your answer to c)?

> [!check]- Answer & Why  
> **a)** All three tries fail: $0.4^3 = 0.064$.
>
> **b)** The cap means the number of tries is not geometric. List the cases:
>
| Tries made | 1 | 2 | 3 |
| --- | --- | --- | --- |
| Probability | $0.6$ | $0.4(0.6)=0.24$ | $0.4^2=0.16$ |
>
> The expected value is $1(0.6) + 2(0.24) + 3(0.16) = 1.56$. This is below the uncapped $1/0.6 \approx 1.67$.
>
> **c)** Each request is now one Bernoulli trial where "success" means **total failure**. The count is binomial:
>
> - Mean $= 200(0.064) = 12.8$
> - Standard deviation $= \sqrt{200(0.064)(0.936)} \approx 3.46$
>
> **d)** Yes. An outage is a shared cause that makes many requests fail together. Independence breaks, so the binomial spread no longer applies and will likely understate the risk of a very bad batch.

### Novel Transfer Challenge

> [!question] The meteor camera  
> A night-sky camera records meteors. Assume they arrive one at a time, independently, at a constant average of **6 per hour**. Software splits each hour into six 10-minute blocks and marks each block "active" if it contains **at least one** meteor.
>
> a) What is the chance a given block is active?  
> b) Find the mean and standard deviation of the number of active blocks in an hour. Why is the mean not 6?  
> c) Counting from the start, what is the expected number of the first active block?  
> d) Find the chance that the first 3 blocks are all empty in **two different ways**.  
> e) On a real night, clouds drift over for long stretches. After 3 empty blocks, a student says, "An active block is due." Respond.

> [!check]- Answer & Why  
> **a)** Start with Poisson. A 10-minute block has $\lambda = 6 \times \tfrac{1}{6} = 1$, so
>
> $$
> p = 1 - e^{-1} \approx 0.632
> $$
>
> **b)** Each block is now a Bernoulli trial. The blocks do not overlap, so they are independent, and they share the same $p$. The number of active blocks is Binomial$(6, 0.632)$.
>
> - Mean $= 6(0.632) \approx 3.79$
> - Standard deviation $= \sqrt{6(0.632)(0.368)} \approx 1.18$
>
> The mean is below 6 because a block with three meteors still counts as **one** active block. The software counts blocks, not meteors.
>
> **c)** The first active block follows a geometric model, so the mean is $1/p \approx 1.58$. This assumes watching continues until an active block appears, even past one hour.
>
> **d)**
>
> - Geometric tail: $(1-p)^3 = (e^{-1})^3 = e^{-3} \approx 0.050$
> - Poisson over 30 minutes: $\lambda = 3$, so $P(0) = e^{-3} \approx 0.050$
>
> The two stories agree because they describe the same event.
>
> **e)** Under the original assumptions, the next block still has a $0.632$ chance of being active. Nothing is ever "due."
>
> With drifting clouds, the assumptions fail. The **recorded** rate is no longer constant, and neighboring blocks are linked. Three empty blocks are evidence that clouds may be present, which would make the next block **less** likely to be active. How much less depends on how often clouds occur and how long they stay.
>
> **What would test the model:** compare the results with a cloud-cover log, and check whether empty blocks cluster in time more than the independent model predicts.

**Final self-check.** For any new problem, can you say what one number counts, what is fixed, which assumption is weakest, and what evidence would make you drop the model?


# Continuous Distributions, the Normal and Model Defense

## From Histograms to Density

## From Histograms to Density

### Advance Organizer

**Where this fits.** You can already describe a random variable whose values you can list, such as a die roll (1, 2, …, 6) or the number of successes in 10 trials. A wait time is different. It could be 2 minutes, 2.4 minutes, 2.4137 minutes, or any number in between.

**The problem it solves.** You can't make a table with one row for every possible wait. This unit gives you a replacement for that table: a curve whose **areas** are probabilities.

**Two refreshers:**

- **Histograms and area:** if each bar's *area* equals the share of the data in that bin, all the bar areas add to 1.
- **PMF and CDF:** a PMF gives $P(X = x)$ for each listable value $x$, and a CDF gives $P(X \le x)$ by adding up PMF values.

> [!question] Entry Prediction  
> A computer creates 100,000 random wait times between 0 and 10 minutes. You count the waits in a bin that starts at 2 minutes. Then you make the bin 10 times narrower, from 1 minute wide to 0.1 minute wide. Predict what happens to:
>
> 1. the **share** of waits in the bin
> 2. the **share divided by the bin width**

> [!check]- Answer & Why
>
> 1. The share drops to roughly a tenth. A bin that is a tenth as wide catches roughly a tenth as many waits.
> 2. The share divided by width stays roughly the same. The top and bottom of the fraction shrink together.
>
> The second number is the key to this unit.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: shrink the bins

Let $T$ be the wait at a help desk, in minutes. We **assume** that short waits are more common than long ones and that no wait exceeds 10 minutes. This is a teaching model, not a fact about real help desks.

```python
import random

random.seed(43)
N = 100_000
waits = []
for i in range(N):
    waits.append(random.triangular(0, 10, 0))

for width in [2, 1, 0.5, 0.1, 0.01, 0.001]:
    count = 0
    for t in waits:
        if 2 <= t < 2 + width:
            count = count + 1
    share = count / N
    print(width, count, share, share / width)

exact = 0
for t in waits:
    if t == 2:
        exact = exact + 1
print("exactly 2:", exact)
```

How to read it:

- `100_000` is just 100000.
- `random.triangular(0, 10, 0)` draws a number from 0 to 10. The last input says where draws are most crowded (here, at 0). The crowding falls off in a straight line to 10.
- `2 <= t < 2 + width` asks whether the wait is in the bin that starts at 2.

Output from Python 3.13, arranged as a table:

| Bin width | Count | Share | Share ÷ width |
| --- | --- | --- | --- |
| 2 | 27,793 | 0.27793 | 0.139 |
| 1 | 14,975 | 0.14975 | 0.150 |
| 0.5 | 7,821 | 0.07821 | 0.156 |
| 0.1 | 1,593 | 0.01593 | 0.159 |
| 0.01 | 149 | 0.00149 | 0.149 |
| 0.001 | 22 | 0.00022 | 0.220 |
| exactly 2 | 0 | 0 | no width to divide by |

Notice three things:

1. The **share** heads toward 0 as the bin narrows.
2. The **share ÷ width** heads toward about 0.16.
3. The last two rows wobble because only 149 and 22 waits landed there. Very narrow bins need far more runs to settle.

#### Representational: from bars to a line

With more runs and narrower bins, the tops of the bars trace a smooth shape. In this model it is a straight line.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 260" role="img" style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px">  
<title>Wide histogram bars become a density line with shaded area (svg_diagram)</title>  
<g fill="`#5b8def`" fill-opacity="0.35" stroke="`#5b8def`">  
<rect x="50" y="56" width="50" height="144" />  
<rect x="100" y="88" width="50" height="112" />  
<rect x="150" y="120" width="50" height="80" />  
<rect x="200" y="152" width="50" height="48" />  
<rect x="250" y="184" width="50" height="16" />  
</g>  
<polygon points="430,200 430,72 505,120 505,200" fill="`#f0a030`" fill-opacity="0.55" />  
<line x1="380" y1="40" x2="630" y2="200" stroke="`#5b8def`" stroke-width="3" />  
<g stroke="#888" stroke-width="1.5">  
<line x1="50" y1="200" x2="305" y2="200" />  
<line x1="50" y1="200" x2="50" y2="30" />  
<line x1="380" y1="200" x2="635" y2="200" />  
<line x1="380" y1="200" x2="380" y2="30" />  
</g>  
<g fill="#888">  
<text x="46" y="218">0</text>  
<text x="96" y="218">2</text>  
<text x="196" y="218">6</text>  
<text x="290" y="218">10</text>  
<text x="376" y="218">0</text>  
<text x="426" y="218">2</text>  
<text x="501" y="218">5</text>  
<text x="620" y="218">10</text>  
<text x="18" y="44">0.2</text>  
<text x="348" y="44">0.2</text>  
<text x="110" y="240">Bins 2 minutes wide</text>  
<text x="420" y="240">Density line (svg_diagram)</text>  
<text x="440" y="170">area</text>  
<text x="440" y="186">0.39</text>  
</g>  
</svg>

#### Abstract: the rule

A **density** $f$ is a curve (straight pieces count) that obeys three rules:

1. It never goes below zero: $f(t) \ge 0$.
2. The total area between it and the horizontal axis is 1.
3. $P(a < T < b)$ is the area under it between $a$ and $b$. This is what **area under the curve** means.

The height is measured in **proportion per unit width**, here "share of waits per minute."

For our help desk:

$$
f(t) = 0.2 - 0.02t \quad \text{for } 0 \le t \le 10, \qquad f(t) = 0 \text{ otherwise}
$$

Check the total area: it is a triangle, so $\tfrac12 \times 10 \times 0.2 = 1$. ✓

At $t = 2$ the height is $f(2) = 0.2 - 0.04 = 0.16$, which is what the shrinking bins were heading toward.

#### Worked Example 1: triangular density

**Find $P(2 < T < 5)$.**

| Step | Work | Why |
| --- | --- | --- |
| 1. Find the edge heights | $f(2) = 0.16$, $f(5) = 0.10$ | The region's top is a straight line between these |
| 2. Cut off a rectangle | $3 \times 0.10 = 0.30$ | Width 3, up to the lower height |
| 3. Add the triangle on top | $\tfrac12 \times 3 \times 0.06 = 0.09$ | The leftover height is $0.16 - 0.10$ |
| 4. Add | $0.30 + 0.09 = 0.39$ | The two pieces don't overlap |

**Check against the simulation:** the share of the 100,000 waits between 2 and 5 was 0.38749. That is close to 0.39.

#### Worked Example 2: flat density

A sensor responds after a delay $D$ between 0 and 0.25 seconds. Assume no part of that range is favored, so the density is **flat** (the same height everywhere).

**Find the height, then $P(0.05 < D < 0.15)$.**

1. The total area must be 1, so $0.25 \times \text{height} = 1$, which gives height $= 4$.
2. The region is a rectangle of width $0.15 - 0.05 = 0.10$.
3. Its area is $0.10 \times 4 = 0.4$.

The height is 4, yet every probability is at most 1, because the width is small.

#### Faded Example A

> [!question] Fill the blanks  
> A delay $W$ has a flat density from 0 to 5 seconds.
>
> 1. Height: $5 \times \text{height} = 1$, so height $=$ ____
> 2. $P(1 < W < 2.5) =$ width ____ $\times$ height ____ $=$ ____

> [!check]- Answer & Why  
> Height $= 0.2$, because the whole rectangle must have area 1. The width is 1.5, so $P = 1.5 \times 0.2 = 0.3$. You multiply by the height because height is probability *per second* and you have 1.5 seconds.

#### Faded Example B

> [!question] Fill the blanks  
> $X$ lies between 0 and 4. Its density is a triangle that starts at height 0 at $x = 0$, rises in a straight line to a peak at $x = 2$, and falls back to 0 at $x = 4$. Find $P(1 < X < 3)$.
>
> 1. Peak height: ____
> 2. Heights at $x = 1$ and $x = 3$: ____
> 3. $P(1 < X < 3) =$ ____

> [!check]- Answer & Why
>
> 1. $\tfrac12 \times 4 \times h = 1$, so $h = 0.5$.
> 2. Each is halfway up a side, so both are 0.25.
> 3. Cut off the two small end triangles: each has area $\tfrac12 \times 1 \times 0.25 = 0.125$. So $P = 1 - 0.25 = 0.75$.
>
> Using the complement (1 minus what you don't want) is often less work than adding up the middle region.

### First-Principles Mechanism & Misconceptions

#### Why divide by width?

A raw share depends on your bin choice: a wider bin collects more waits. Dividing by width removes most of that effect and tells you how **crowded** the waits are near a spot. To get a probability back, multiply crowding by width:

$$
P(t \le T < t + w) \approx f(t) \times w \quad \text{for small } w
$$

```mermaid
flowchart TD
    A["Share of runs in a bin"] --> B["Divide by bin width"]
    B --> C["Height: crowding near a spot"]
    C --> D["Narrow the bins with many runs"]
    D --> E["Density curve f"]
    E --> F["Area from a to b = P of a to b"]
    E --> G["One point has width 0, so area 0"]
```

#### Why any single exact value has probability zero

The event $T = 2$ sits inside the bin from 2 to $2 + w$, however small $w$ is. So:

$$
P(T = 2) \le P(2 \le T \le 2 + w) \approx 0.16 \times w
$$

Choose $w = 0.001$ and the bound is 0.00016. Choose $w = 0.000001$ and it is 0.00000016. The only number that is at least 0 and below every such bound is **0**.

A useful result follows: adding or removing an endpoint changes nothing.

$$
P(a < T < b) = P(a \le T \le b)
$$

#### Misconception 1: "The height at $x$ is $P(X = x)$"

> [!question] Predict  
> The help desk has $f(2) = 0.16$. Does that mean 16% of waits are exactly 2 minutes? What count would you expect out of 100,000?

> [!check]- Answer & Why  
> **Refute:** that belief predicts about 16,000 waits of exactly 2. The simulation found **0**.
>
> **Repair:** 0.16 is a rate, "probability per minute" near 2. It becomes a probability only after you multiply by a width: about $0.16 \times 0.1 = 0.016$ for the bin from 2 to 2.1. The simulation gave 0.01593.

**A second proof that height is not probability.** Measure the same waits in hours. The range 0 to 10 minutes becomes 0 to $\tfrac16$ hour. The width shrinks by a factor of 60, so the heights must grow by 60 to keep the area at 1. The peak goes from 0.2 per minute to **12 per hour**. A probability can't be 12, but a density height can.

#### Misconception 2: "Probability zero means impossible"

> [!question] Predict  
> Your first simulated wait is some specific number. Before you drew it, what was the model's probability of exactly that number? Did it happen?

> [!check]- Answer & Why  
> **Refute:** its probability was 0, and it happened. All 100,000 draws did this.
>
> **Repair:** separate two cases.
>
| Value | $P(T = \text{value})$ | Nearby intervals | Status |
| --- | --- | --- | --- |
| 2 | 0 | Have positive probability | Possible |
| 12 | 0 | Small ones have zero probability | Outside the model |
>
> "Why don't all those zeros add to zero?" The addition rule covers events you can list as first, second, third, and so on. The numbers between 2 and 3 can't be listed that way, so you can't add point by point. You measure area instead.

(A computer stores only finitely many digits, so it has a very large but limited set of values. The zero is a property of the continuous model that the computer approximates.)

#### Boundary condition: a lump breaks the model

Suppose 30% of callers are answered instantly, so their wait is exactly 0. The other 70% follow the triangular model. Shrink a bin starting at 0:

| Width $w$ | Share in the bin | Share ÷ width |
| --- | --- | --- |
| 1 | $0.3 + 0.7 \times 0.19 = 0.433$ | 0.433 |
| 0.1 | $0.3 + 0.7 \times 0.0199 \approx 0.3139$ | about 3.14 |
| 0.01 | $0.3 + 0.7 \times 0.001999 \approx 0.3014$ | about 30.1 |

The share settles at 0.3 instead of 0, and the height grows without limit. No density can describe this.

**Repair:** handle the two parts separately. Put probability 0.3 on the single value 0, as in a PMF. Spread the other 0.7 with the heights $0.7 \times f(t)$. Here endpoints matter: $P(T \le 0) = 0.3$, but $P(T < 0) = 0$.

**Test to use:** shrink a bin around a suspicious value. If the share heads to 0, a density can work there. If it stalls above 0, there is a lump.

### Contrasting Cases

| Case | Total check | Density? | What a height means |
| --- | --- | --- | --- |
| Flat, height 0.2 on 0 to 5 | $5 \times 0.2 = 1$ | Yes | Same crowding everywhere |
| Flat, height 4 on 0 to 0.25 | $0.25 \times 4 = 1$ | Yes, although height > 1 | 4 per second |
| Triangle, $0.2 - 0.02t$ on 0 to 10 | $\tfrac12 \times 10 \times 0.2 = 1$ | Yes | Short waits more crowded |
| **Non-example:** height 0.5 on 0 to 3 | area 1.5 | No, total is not 1 | Not a probability model |
| **Non-example:** fair die bars | six values of $\tfrac16$ add to 1 | No, this is a PMF | The height *is* $P(X = x)$ |
| **Non-example:** instant-answer lump | density part has area 0.7 | Not by density alone | The other 0.3 sits on one point |

### Exit Check (Unassisted Production)

Answer each on paper before opening its key.

> [!question] 1. Mechanism recall  
> Explain in your own words why $P(T = 7) = 0$ under the triangular model, although a wait near 7 minutes can certainly occur.

> [!check]- Answer & Why  
> The value 7 fits inside every bin from 7 to $7 + w$. That bin's probability is about $f(7) \times w = 0.06w$, which can be made as small as you like. So the point itself can only have probability 0. Intervals around 7 still have positive area, so waits near 7 occur.

> [!question] 2. Discrimination  
> Which of these can be densities?
>
> - (a) Height 5 on 0 to 0.2
> - (b) A triangle with base from 0 to 1 and peak height 2
> - (c) Height 1 on 0 to 2
> - (d) A line that dips below zero but has net area 1

> [!check]- Answer & Why  
> (a) Yes: area $0.2 \times 5 = 1$. (b) Yes: area $\tfrac12 \times 1 \times 2 = 1$. (c) No: area 2. (d) No: a negative height would give some interval a negative probability. Heights above 1 are fine; wrong total area or negative heights are not.

> [!question] 3. Novel transfer  
> A crack appears at position $X$ along a 0.5 m rod. The density is 0 at the left end and rises in a straight line to height $h$ at the right end. Find $h$, then $P(0.2 < X < 0.4)$, then $P(X = 0.3)$.

> [!check]- Answer & Why
>
> - **Height:** $\tfrac12 \times 0.5 \times h = 1$, so $h = 4$ and $f(x) = 8x$.
> - **Edge heights:** $f(0.2) = 1.6$ and $f(0.4) = 3.2$.
> - **Area:** rectangle $0.2 \times 1.6 = 0.32$, plus triangle $\tfrac12 \times 0.2 \times 1.6 = 0.16$, for a total of **0.48**.
> - **Single point:** $P(X = 0.3) = 0$, because it has no width. The height there, 2.4, is a rate per meter.

> [!question] 4. Spiral link: PMF versus density  
> For a fair die $X$, compare $P(2 < X < 5)$ with $P(2 \le X \le 5)$. Why does the help desk wait $T$ behave differently?

> [!check]- Answer & Why  
> The die gives $P(2 < X < 5) = \tfrac26$ (values 3 and 4) but $P(2 \le X \le 5) = \tfrac46$. The endpoints carry their own probability, $\tfrac16$ each. For $T$, each endpoint has probability 0, so both versions equal 0.39.

> [!question] 5. Spiral link: base rates and the direction of conditioning  
> 90% of callers use the staffed line (the triangular model). 10% use a callback line whose wait has a flat density from 0 to 10. A caller waited more than 8 minutes. What is the probability they used the callback line?

> [!check]- Answer & Why  
> Areas to the right of 8:
>
> - Staffed: $\tfrac12 \times 2 \times 0.04 = 0.04$
> - Callback: $2 \times 0.1 = 0.2$
>
> Out of 1,000 callers, 36 of the 900 staffed callers and 20 of the 100 callback callers wait over 8 minutes. So $P(\text{callback} \mid T > 8) = \tfrac{20}{56} \approx 0.36$.
>
> A long wait is 5 times as likely on the callback line, yet most long waits are still staffed calls. Ignoring the 90/10 split is **base-rate neglect**. Also, $P(T > 8 \mid \text{callback}) = 0.2$ is not the same as $P(\text{callback} \mid T > 8) \approx 0.36$.

> [!question] 6. Spiral link: independence  
> Under the triangular model, $P(T > 5) = 0.25$. Two friends call. Is the probability that both wait more than 5 minutes equal to $0.25 \times 0.25$?

> [!check]- Answer & Why  
> Only if their waits are **independent**, and the model for one wait doesn't say whether they are. Counterexample: the friends share one phone call, so their waits are identical. Then $P(\text{both} > 5) = 0.25$, not 0.0625. A long queue affecting both of them would also link their waits. State and defend independence before you multiply.

### Retention Anchors

**Primitives**

- Density height = share per unit width (a rate).
- Probability = area under the density over an interval.
- Total area = 1, and height is never negative.

**Causal edges**

- Narrower bin → smaller share → but share ÷ width settles.
- Width 0 → area 0 → a single exact value has probability 0.
- Narrower range of values → taller density, possibly above 1.
- Lump on one value → share stalls above 0 → a density alone fails.

**Refuted misconceptions**

- ✗ "$f(x)$ is $P(X = x)$." ✓ $f(x) \times$ small width ≈ probability near $x$.
- ✗ "Probability 0 means impossible." ✓ In a continuous model, each value that occurs had probability 0.

## Uniform: CDF, Mean and Spread by Slicing

## Uniform: CDF, Mean and Spread by Slicing

### Advance Organizer

**Goal.** By the end you can do these unaided for a value spread evenly over a range:

- Draw its density and its running-total graph.
- Find interval probabilities and percentiles.
- Approximate its mean and variance by cutting the range into slices.

**Anchor example.** When many clients fail at once and all retry immediately, they hit the server together again. So each client waits a random extra delay first, called **retry jitter**. In our model, one client's wait $X$ is spread evenly from 0 to 10 seconds.

**Two refreshers**

- **Density** is share of probability per unit of width, so probability is *area* under the density curve, the total area is 1, and any single exact value has probability 0.
- **Variance** is the probability-weighted average of squared distances from the mean, and the **standard deviation** is its square root, in the original units.

**When this procedure applies:** the value can be any number in a range, and equal-width pieces of that range are equally likely.

> [!question] Entry Prediction  
> A *different* retry policy has density 0.2 per second from 0 to 4 s, then drops to 1/30 per second from 4 to 10 s. Its **running total** at time $x$ is the probability of waiting $x$ seconds or less.
>
> 1. At 4 s the density drops sharply. Does the running total drop too?
> 2. Both this policy and ours live between 0 and 10 s. Do they have the same chance of waiting 4 s or less?
>
> Commit to an answer before opening.

> [!check]- Answer & Why
>
> 1. **No.** The running total collects area, and after 4 s it is still collecting, only more slowly. Nothing is ever taken back.
> 2. **No.** Ours gives $4 \times 0.1 = 0.4$. This one gives $4 \times 0.2 = 0.8$. Sharing the same minimum and maximum says nothing about how probability is spread between them.

---

### Conceptual Why + Worked Example

#### Step 1: Count first

Picture 1,000 retries spread *perfectly* evenly. These are idealised counts, and real random draws wobble around them. Each 1-second bin holds 100 retries.

| Wait is at most (s) | 0 | 1 | 2 | 3 | … | 7 | … | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Retries collected | 0 | 100 | 200 | 300 | … | 700 | … | 1000 |
| Share collected | 0 | 0.1 | 0.2 | 0.3 | … | 0.7 | … | 1 |

The bottom row answers "what share waited $x$ seconds or less?" You met this in the discrete case as the **cumulative distribution function (CDF)**:

$$
F(x) = P(X \le x)
$$

#### Step 2: Go from bins to area

**Why is the density 0.1?** It is flat because no stretch of time is favoured. The rectangle is 10 s wide and its area must be 1, so its height is $1/10 = 0.1$ per second.

A flat density over a range is called the **uniform distribution**.

**Why is the CDF a straight ramp?** $F(x)$ is the area to the left of $x$. Between 0 and 10 that area is a rectangle of width $x$ and height 0.1:

$$
F(x) = \begin{cases} 0 & x < 0 \\ 0.1x & 0 \le x \le 10 \\ 1 & x > 10 \end{cases}
$$

Each extra second adds the same area, 0.1, so the ramp climbs at a constant rate. **The density height is how fast the CDF climbs.**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 410" width="100%" style="max-width:520px" role="img" fill="currentColor" font-family="sans-serif" font-size="13">  
<title>Density and CDF of a uniform wait from 0 to 10 seconds (svg_diagram)</title>  
<text x="60" y="24" font-weight="bold">Density f(x): share per second (svg_diagram)</text>  
<rect x="180" y="70" width="160" height="80" fill="currentColor" opacity="0.2" />  
<text x="260" y="115" text-anchor="middle">area = 0.4</text>  
<path d="M60 40 V150 H490" fill="none" stroke="currentColor" stroke-width="1" />  
<path d="M60 70 H460 V150" fill="none" stroke="currentColor" stroke-width="3" />  
<text x="52" y="74" text-anchor="end">0.1</text>  
<text x="60" y="167" text-anchor="middle">0</text>  
<text x="180" y="167" text-anchor="middle">3</text>  
<text x="340" y="167" text-anchor="middle">7</text>  
<text x="460" y="167" text-anchor="middle">10</text>  
<text x="60" y="203" font-weight="bold">CDF F(x): area collected so far</text>  
<path d="M60 215 V370 H490" fill="none" stroke="currentColor" stroke-width="1" />  
<path d="M60 370 L460 230 H490" fill="none" stroke="currentColor" stroke-width="3" />  
<path d="M60 328 H180 V370 M60 272 H340 V370" fill="none" stroke="currentColor" stroke-dasharray="4 4" />  
<path d="M60 328 V272" fill="none" stroke="currentColor" stroke-width="6" />  
<text x="70" y="304">rise = 0.4</text>  
<text x="52" y="234" text-anchor="end">1</text>  
<text x="52" y="276" text-anchor="end">0.7</text>  
<text x="52" y="332" text-anchor="end">0.3</text>  
<text x="52" y="374" text-anchor="end">0</text>  
<text x="60" y="389" text-anchor="middle">0</text>  
<text x="180" y="389" text-anchor="middle">3</text>  
<text x="340" y="389" text-anchor="middle">7</text>  
<text x="460" y="389" text-anchor="middle">10</text>  
<text x="490" y="404" text-anchor="end">seconds</text>  
</svg>

The shaded **area** on top equals the **rise** in height below.

You can watch the same shares appear from random draws. In Python, adding up `True`/`False` values counts the `True` ones.

```python
import random

random.seed(1)
waits = [random.uniform(0, 10) for _ in range(100_000)]
for x in (3, 7):
    print(x, sum(w <= x for w in waits) / len(waits))
```

Run it: the shares should land close to 0.3 and 0.7.

#### Step 3: Interval probability

*What is the chance of waiting between 3 and 7 seconds?*

$$
P(3 < X \le 7) = F(7) - F(3) = 0.7 - 0.3 = 0.4
$$

**Why subtract?** $F(7)$ collects everything up to 7, including the part up to 3 that we don't want.

**Do the endpoints matter?** Not here. Each single point has probability 0, so $<$ and $\le$ give the same answer.

#### Step 4: Percentile (run the CDF backwards)

The **90th percentile** is the wait with 90% of the probability at or below it. You know the share and want the time:

$$
F(x) = 0.9 \;\Rightarrow\; 0.1x = 0.9 \;\Rightarrow\; x = 9 \text{ s}
$$

So 90% of retries have fired by 9 s. The 50th percentile, also called the **median**, is 5 s.

#### Step 5: Mean and variance from thin slices

**The problem.** For a discrete value you computed $E[X] = \sum x \cdot P(X = x)$. Here every single $x$ has probability 0, so that sum has nothing to work with.

**The fix.** Cut the range into slices. A slice *does* have probability (its area). Pretend all of it sits at the slice's midpoint, then use the discrete formulas you already know.

With 5 slices, each is 2 s wide and holds $2 \times 0.1 = 0.2$.

| Midpoint $m$ | Probability $p$ | $m \cdot p$ | $(m-5)^2$ | $(m-5)^2 \cdot p$ |
| --- | --- | --- | --- | --- |
| 1 | 0.2 | 0.2 | 16 | 3.2 |
| 3 | 0.2 | 0.6 | 4 | 0.8 |
| 5 | 0.2 | 1.0 | 0 | 0 |
| 7 | 0.2 | 1.4 | 4 | 0.8 |
| 9 | 0.2 | 1.8 | 16 | 3.2 |
| **Total** | **1** | **mean = 5** |  | **variance = 8** |

Finish the $m \cdot p$ column first, because the last two columns need the mean.

**Why is 8 only approximate?** Moving each slice's probability to its midpoint erases the spread *inside* the slice, so the variance comes out too small. Thinner slices erase less.

#### Step 6: Many slices in code

```python
def density(x):                 # flat: 0.1 per second on 0..10
    return 0.1

def slice_mean_var(a, b, n):
    width = (b - a) / n
    mids = [a + (i + 0.5) * width for i in range(n)]
    probs = [density(m) * width for m in mids]          # area of each slice
    mean = sum(m * p for m, p in zip(mids, probs))      # zip pairs them up
    var = sum((m - mean) ** 2 * p for m, p in zip(mids, probs))
    return mean, var

for n in (5, 10, 100, 1000):
    mean, var = slice_mean_var(0, 10, n)
    print(n, round(mean, 6), round(var, 6))
```

| Slices $n$ | Mean | Variance |
| --- | --- | --- |
| 5 | 5.0 | 8.0 |
| 10 | 5.0 | 8.25 |
| 100 | 5.0 | 8.3325 |
| 1000 | 5.0 | 8.333325 |

The variance settles toward $8.333\ldots = 100/12$. The standard deviation is $\sqrt{100/12} \approx 2.89$ s.

#### Step 7: Now generalise

For a uniform wait from $a$ to $b$:

| Quantity | Formula | Why |
| --- | --- | --- |
| Density | $\dfrac{1}{b-a}$ on $[a,b]$, else 0 | Rectangle with area 1 |
| CDF inside the range | $\dfrac{x-a}{b-a}$ | Share of the width passed |
| Percentile for share $q$ | $a + q(b-a)$ | CDF solved for $x$ |
| Mean | $\dfrac{a+b}{2}$ | Balance point of a symmetric shape |
| Variance | $\dfrac{(b-a)^2}{12}$ | Scaling the range by $k$ scales variance by $k^2$ |

The 12 comes from the value your slices approach on a width-1 range, which is $1/12$. The table above shows the pattern numerically. It is not a proof, although the result is a standard proven one.

**How this connects to discrete distributions**

|  | Discrete | Continuous |
| --- | --- | --- |
| Probability lives in | separate points (PMF) | area over intervals (density) |
| CDF shape | staircase with jumps | climbs without jumps |
| Mean | $\sum x \cdot p$ | slice sum, then thinner slices |

---

### Faded Example

The policy changes: there is now a fixed 2 s floor, and the wait is **uniform from 2 to 8 s**.

**Step 1 (done for you).** The width is $8 - 2 = 6$, so the density is $1/6$ per second on $[2, 8]$. It is 0 elsewhere, because no wait can fall there.

> [!question] Fill in steps 2 to 5  
> 2. $F(x)$ for $x$ below 2, from 2 to 8, and above 8.  
> 3. $P(3 < X \le 6.5)$  
> 4. The 25th percentile.  
> 5. Mean and variance using **3 slices**. Is your variance above or below the true value?

> [!check]- Answer & Why  
> **2.** $F(x) = 0$ below 2, $(x-2)/6$ from 2 to 8, and 1 above 8. You subtract 2 because area only starts collecting at the floor.
>
> **3.** $F(6.5) - F(3) = 4.5/6 - 1/6 = 7/12 \approx 0.583$. Check: the interval is 3.5 s of a 6 s range.
>
> **4.** $(x-2)/6 = 0.25$ gives $x = 3.5$ s. It is a quarter of the way *from 2*, not a quarter of 8.
>
> **5.** The midpoints are 3, 5 and 7, each with probability $1/3$. The mean is 5. The variance is $(4 + 0 + 4)/3 = 8/3 \approx 2.67$. The true value is $36/12 = 3$, so slicing is **below**, because the spread inside each slice was erased.

---

### Boundary Conditions & Failure Modes

#### Misconception 1: "The CDF goes down wherever the density goes down"

Take the two-step policy from your prediction:

| $x$ (s) | 0 | 2 | 4 | 6 | 8 | 10 |
| --- | --- | --- | --- | --- | --- | --- |
| Density just after $x$ | 0.2 | 0.2 | 1/30 | 1/30 | 1/30 | 0 |
| $F(x)$ | 0 | 0.4 | 0.8 | 0.867 | 0.933 | 1 |

$F$ never falls. Density is never negative, so collected area can only grow or stay the same.

- **High density** means a steep climb.
- **Low density** means a gentle climb.
- **Zero density** means the CDF stays flat.

#### Misconception 2: "A fixed minimum and maximum makes it uniform"

| Both live on 0 to 10 s | Uniform | Two-step |
| --- | --- | --- |
| $P(X \le 4)$ | 0.4 | 0.8 |
| Median | 5 s | 2.5 s |
| 90th percentile | 9 s | 7 s |
| Mean | 5 s | 3 s |

The test for uniform is **equal widths, equal probabilities**, and the range limits alone cannot tell you that.

#### Other ways the model breaks

| Code or situation | What happens | Why the uniform density fails |
| --- | --- | --- |
| `random.randint(0, 10)` | 11 whole-number values, each $1/11$ | It is discrete: $P(X=3)$ is not 0 |
| `min(random.uniform(0, 10), 6)` | Exactly 6 occurs with probability 0.4 | All waits above 6 pile onto one point, so the CDF jumps |
| Arrival time at the server, including network delay | The spread depends on the network too | Even jitter at the client does not guarantee even arrivals |

#### A separate assumption: independence

"Each wait is uniform" describes **one** client. It does *not* say different clients' waits are independent.

Counterexample: suppose every client seeds its random generator with the same number and runs the same code. Across many possible seeds, one client's wait can still look uniform. But all clients pick the **same** wait and collide anyway. The shared seed is a common cause, so you must justify independence separately.

---

### Exit Check (Unassisted Problem & Transfer)

Close the sections above and use paper and a calculator.

> [!question] Problem: a short jitter  
> A wait is uniform from **0 to 0.5 s**.
>
> 1. Draw the density and the CDF, labelling heights.
> 2. Find $P(0.1 < X < 0.25)$ and $P(X = 0.2)$.
> 3. Find the 80th percentile.
> 4. Approximate the mean and variance with 5 slices.
> 5. A teammate says "your density is above 1, so it's a bug." Respond.

> [!check]- Answer & Why  
> **1.** The density is flat at $1/0.5 = 2$ per second on $[0, 0.5]$. The CDF is 0 before 0, ramps as $F(x) = 2x$, reaches 1 at 0.5 and stays there.
>
> **2.** $F(0.25) - F(0.1) = 0.5 - 0.2 = 0.3$. $P(X = 0.2) = 0$, because a single point has no width and so no area.
>
> **3.** $2x = 0.8$, so $x = 0.4$ s.
>
> **4.** The midpoints are 0.05, 0.15, 0.25, 0.35 and 0.45, each with probability 0.2. The mean is 0.25 s. The squared distances are 0.04, 0.01, 0, 0.01 and 0.04, so the variance is $0.1 \times 0.2 = 0.02$ s². This is slightly under the true $0.25/12 \approx 0.0208$.
>
> **5.** Density is not a probability. It is probability *per second*. The area is $2 \times 0.5 = 1$, which is exactly right.

> [!question] Transfer: three kinds of retry  
> A wait has density 0.3 per second on 0 to 2 s, 0.025 on 2 to 6 s, and 0.15 on 6 to 8 s.
>
> 1. Check that this is a valid density.
> 2. Find $F(2)$, $F(6)$ and $F(8)$. Does $F$ ever decrease?
> 3. Find the median and the 80th percentile.
> 4. Using one slice per flat piece, find the mean and variance. Which of the two is exact, and why?

> [!check]- Answer & Why  
> **1.** The areas are $0.6 + 0.1 + 0.3 = 1$, and no height is negative.
>
> **2.** $F(2) = 0.6$, $F(6) = 0.7$, $F(8) = 1$. It never decreases. In the low-density middle it just climbs slowly.
>
> **3.** The median falls in the first piece: $0.3x = 0.5$, so $x \approx 1.67$ s. For the 80th percentile, 0.7 is collected by 6 s, so you need 0.1 more at 0.15 per second: $6 + 0.1/0.15 \approx 6.67$ s.
>
> **4.** The midpoints are 1, 4 and 7, with probabilities 0.6, 0.1 and 0.3.
>
> - Mean: $0.6 + 0.4 + 2.1 = 3.1$ s. This is **exact**, because each flat piece balances at its own midpoint.
> - Variance: $0.6(2.1^2) + 0.1(0.9^2) + 0.3(3.9^2) = 7.29$ s². This is **too small**, because the spread inside each piece was erased. Thinner slices give about 7.72.
>
> The trap is using $(a+b)/2 = 4$ for the mean. That formula is only for a uniform wait, and this one is uniform *within pieces*, not overall.

---

### Retention Anchors

**Decision triggers**

| When you hear… | Do this |
| --- | --- |
| "Evenly spread between $a$ and $b$" | Draw a rectangle of height $1/(b-a)$ |
| "Chance of at most $x$" | Evaluate $F(x)$ |
| "Chance between $c$ and $d$" | Compute $F(d) - F(c)$ |
| "Time by which a share $q$ has happened" | Solve $F(x) = q$ |
| "Mean or spread of a density" | Slice, weight by area, refine |

**Invariants**

- Total area under a density is 1.
- A CDF starts at 0, ends at 1 and never decreases.
- Area between two points on the density equals the rise of the CDF between them.

**Error traps**

- Reading a density height as a probability.
- Assuming uniform just because there is a minimum and a maximum.
- Using $1/n$ as every slice's probability when the density is not flat.
- Treating a coarse slice variance as exact.
- Treating "each client is uniform" as "clients are independent".

**Say it from memory:** *The CDF is the area collected so far, and the density is how fast it is being collected.*

## Exponential: Waiting in Continuous Time

## Exponential: Waiting in Continuous Time

### Advance Organizer

**Where you are.** You have counted *how many trials* until a first success and *how many arrivals* land in a window of time. Now you measure *how long* until the next arrival, where the time can be any positive number, such as 0.7 or 3.1416 minutes.

**Three refreshers**

- **Geometric:** with success chance $p$ on each independent trial, the chance that the first $n$ trials all fail is $(1-p)^n$, and the mean wait is $1/p$ trials.
- **Poisson:** many tiny independent time slots, each with a small chance of an arrival, give a Poisson count of arrivals.
- **Uniform and CDF:** the CDF $F(t)=P(T\le t)$ is the accumulated probability up to $t$, and an interval's probability is a difference of two CDF values.

**Calculator tools you need**

| Tool | Meaning | Example |
| --- | --- | --- |
| $e$ | the settling number, about 2.71828 | the $e^x$ button |
| Negative exponent | "one divided by" | $e^{-2}=1/e^2\approx 0.1353$ |
| Multiplying powers | add the exponents, because you are counting repeated factors | $e^2\times e^3=e^5$ |
| $\ln$ | the button that undoes $e^x$: it finds the exponent | $\ln(0.5)\approx -0.6931$ |

**Problem solved.** By the end you can find the chance that a wait exceeds a given time or lands between two times, and judge whether the model fits a real situation.

> [!question] Entry Prediction  
> Messages arrive at random moments, at a steady average of one every 2 minutes. Write down both answers before reading on.
>
> 1. What share of waits last longer than 2 minutes: less than half, half, or more than half?
> 2. You have waited 6 minutes with nothing. Is the chance of a message in the next minute now higher, lower, or the same as when you started?

> [!check]- Answer & Why
>
> 1. **Less than half**, about 37%. Many waits are short and a few are very long, so the average is not the halfway point.
> 2. **The same**, about 39% both times, *if* arrivals have a constant rate and do not influence each other. The 6 empty minutes do not change what the coming minute is made of. The sections below build both results.

### Concrete-to-Abstract Model

#### Concrete: chop time into slices

Let $T$ be the number of minutes until the next message. The **rate** is $\lambda = 0.5$ messages per minute.

Cut time into short slices. Treat each slice as one independent success-or-failure trial, where "success" means a message arrives. A slice of width $w$ gets success chance $p=\lambda w$, so a half-length slice gets half the chance.

"Still waiting after 2 minutes" means **every slice in those 2 minutes was empty**.

| Slice width $w$ (min) | Slices in 2 min, $n$ | Chance per slice, $p$ | $(1-p)^n$ |
| --- | --- | --- | --- |
| 1 | 2 | 0.5 | 0.2500 |
| 0.5 | 4 | 0.25 | 0.3164 |
| 0.1 | 20 | 0.05 | 0.3585 |
| 0.01 | 200 | 0.005 | 0.3670 |
| 0.001 | 2,000 | 0.0005 | 0.3678 |

The answers settle near $0.3679$, which is $e^{-1}$. This is the same settling you saw with many slots and small $p$.

#### Watch it happen

Run this script. It waits slice by slice, 20,000 times.

```python
import random

random.seed(7)
rate = 0.5          # messages per minute
width = 0.01        # minutes per slice
p = rate * width    # chance of a message in one slice

def one_wait():
    slices = 1
    while random.random() >= p:   # this slice was empty
        slices += 1
    return slices * width

trials = 20000
over_2 = 0
total = 0
for _ in range(trials):
    wait = one_wait()
    total += wait
    if wait > 2:
        over_2 += 1

print("share longer than 2 min:", over_2 / trials)
print("average wait:", total / trials)
```

Expect a share near 0.37 and an average near 2 minutes. Small differences come from random variation.

#### Representation: two routes to one formula

For any time $t$, cut it into $n$ slices. Each has $p=\lambda t/n$, so the chance that all are empty is $(1-\lambda t/n)^n$, which settles at $e^{-\lambda t}$.

The Poisson count gives the same result directly. A window of length $t$ holds on average $\lambda t$ arrivals, and waiting longer than $t$ means the count is zero:

$$
P(\text{count}=0)=\frac{e^{-\lambda t}(\lambda t)^0}{0!}=e^{-\lambda t}
$$

```mermaid
flowchart TD
  A["Constant rate and independent time slices"] --> B["Slice route: all n slices empty"]
  A --> C["Count route: zero Poisson arrivals by time t"]
  B -->|"make slices finer"| D["Still waiting: P(T > t) = e^(−λt)"]
  C --> D
  D --> E["Arrived by t: 1 − e^(−λt)"]
  D --> F["Past empty time leaves the remaining wait unchanged"]
```

#### Abstract: the exponential waiting time

A waiting time with this pattern is called **exponential** with rate $\lambda$. The chance of still waiting is called the **survival probability**:

$$
P(T>t)=e^{-\lambda t}\qquad (t\ge 0)
$$

From it you get two more results:

- **CDF:** $P(T\le t)=1-e^{-\lambda t}$
- **Interval:** $P(a<T\le b)=e^{-\lambda a}-e^{-\lambda b}$

Any single exact time has probability zero, so $<$ and $\le$ give the same answers.

#### Gaps between arrivals

After a message arrives, the next slices are fresh trials with the same $p$. So **every gap between Poisson arrivals** follows this same exponential pattern.

The mean gap follows from the geometric mean. It takes $1/p$ slices on average, each $w$ minutes long:

$$
\frac{1}{p}\times w=\frac{w}{\lambda w}=\frac{1}{\lambda}
$$

The slice width cancels. At 0.5 messages per minute, the mean gap is $1/0.5=2$ minutes.

#### The invariant: each minute keeps the same fraction

Picture 1,000 separate waits. The counts below are the expected numbers, rounded.

| Minutes passed | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| Still waiting | 1,000 | 607 | 368 | 223 | 135 |

Each minute keeps about 60.7% of **those who were still waiting**.

Now restrict attention to the 368 still waiting at minute 2. About 135 of them are still waiting 2 minutes later: $135/368\approx 0.37$. A brand-new wait lasts over 2 minutes with that same chance, $368/1000$.

In symbols, anyone waiting past $s+t$ has also waited past $s$, so:

$$
P(T>s+t\mid T>s)=\frac{e^{-\lambda(s+t)}}{e^{-\lambda s}}=\frac{e^{-\lambda s}\,e^{-\lambda t}}{e^{-\lambda s}}=e^{-\lambda t}
$$

This is **continuous memorylessness**: given that you are still waiting, the extra wait behaves like a new wait.

Keep the conditional direction straight:

| Statement | In words | Value |
| --- | --- | --- |
| $P(T>4)$ | from the start, wait passes minute 4 | 0.135 |
| $P(T>4\mid T>2)$ | already at minute 2, wait passes minute 4 | 0.368 |
| $P(T>2\mid T>4)$ | passed minute 4, so did it pass minute 2? | 1 |

### Worked -> Faded Practice + Misconception Repair

#### Worked example

A dispatch desk receives calls at a steady average of 12 per hour, independently of one another. Find:

- (a) the chance of no call for more than 10 minutes
- (b) the chance the next call comes between minute 5 and minute 10
- (c) after 10 quiet minutes, the chance of at least 5 more

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Match units | $\lambda=12/60=0.2$ per minute | $\lambda$ and $t$ must use the same time unit. |
| 2. Mean gap | $1/0.2=5$ minutes | This gives a sense of scale. |
| 3. Part (a) | $P(T>10)=e^{-2}\approx 0.1353$ | "No call for more than 10 minutes" is survival. |
| 4. Part (b) | $e^{-1}-e^{-2}\approx 0.3679-0.1353=0.2326$ (0.2325 before rounding) | Take those still waiting at 5 and remove those still waiting at 10. |
| 5. Part (c) | $P(T>15\mid T>10)=P(T>5)=e^{-1}\approx 0.3679$ | Constant rate and independence give memorylessness. |

#### Faded practice

> [!question] Complete steps 3 to 5  
> Customers reach a kiosk at a steady average of 3 per 10 minutes, independently.
>
> 1. Rate: $\lambda=3/10=0.3$ per minute.
> 2. Chance of waiting more than 5 minutes: $e^{-0.3\times 5}=e^{-1.5}\approx 0.2231$.
> 3. Chance the next customer arrives between minute 2 and minute 5: ______
> 4. After 4 quiet minutes, chance someone arrives within the next 2: ______
> 5. The **median** wait $m$ is the time that half of all waits exceed. Solve $e^{-0.3m}=0.5$ for $m$: ______

> [!check]- Answer & Why  
> 3. $e^{-0.6}-e^{-1.5}\approx 0.5488-0.2231=0.3257$. It is a difference of two survival values.  
> 4. $1-e^{-0.6}\approx 0.4512$. Memorylessness lets you restart the clock. "Within" asks for arrival, so take 1 minus survival.  
> 5. Apply $\ln$ to both sides: $-0.3m=\ln 0.5\approx -0.6931$, so $m\approx 2.31$ minutes. This is shorter than the mean of 3.33 minutes.

#### Misconception 1: "It has lasted so long that it is overdue"

Under the exponential model, nothing builds up during an empty stretch. It is the same reason a run of failed independent trials does not make the next success more likely.

Real parts can behave differently. Compare two parts that both have a mean life of 5 years:

- **Part A** is exponential.
- **Part B** has a life spread uniformly from 0 to 10 years.

| Current age | A: chance of 2 more years | B: chance of 2 more years |
| --- | --- | --- |
| New | $e^{-0.4}\approx 0.67$ | $8/10=0.80$ |
| 5 years | 0.67 | $3/5=0.60$ |
| 8 years | 0.67 | $0/2=0$ |

Part B really does become riskier with age, because its life cannot exceed 10 years. So "old means due" needs a reason in how the thing works. A long wait alone is not that reason. An exponential model **breaks when components wear out or age**.

#### Misconception 2: "The mean wait is also the typical halfway wait"

The mean is $1/\lambda$. The median solves $e^{-\lambda m}=0.5$, which gives:

$$
m=\frac{\ln 2}{\lambda}\approx\frac{0.693}{\lambda}
$$

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 270" width="100%" role="img" aria-label="Survival curve showing median and mean (svg_diagram)">  
<title>Median and mean on the survival curve (svg_diagram)</title>  
<text x="300" y="20" text-anchor="middle" font-size="14" fill="currentColor">Share still waiting at rate 0.5 per minute (svg_diagram)</text>  
<path d="M60 40 V220 H540" fill="none" stroke="currentColor" stroke-width="1.5" />  
<polyline points="60,40 90,79.8 120,110.8 150,135 180,153.8 210,168.4 240,179.8 270,188.7 300,195.6 360,205.2 420,211 480,214.6 540,216.7" fill="none" stroke="currentColor" stroke-width="3" />  
<path d="M60 130 H143.2 V220" fill="none" stroke="currentColor" stroke-dasharray="6 4" />  
<path d="M180 153.8 V220" fill="none" stroke="currentColor" stroke-dasharray="2 3" />  
<text x="155" y="122" font-size="12" fill="currentColor">median 1.39 min: share 0.50</text>  
<text x="192" y="150" font-size="12" fill="currentColor">mean 2 min: share 0.37</text>  
<g font-size="12" fill="currentColor" text-anchor="middle">  
<text x="42" y="44">1.0</text><text x="42" y="134">0.5</text><text x="42" y="224">0</text>  
<text x="60" y="238">0</text><text x="180" y="238">2</text><text x="300" y="238">4</text><text x="420" y="238">6</text><text x="540" y="238">8</text>  
<text x="300" y="260">minutes waited</text>  
</g>  
</svg>

Out of 1,000 waits, about 500 end by 1.39 minutes and about 632 end by 2 minutes. A few very long waits pull the balance point, the mean, to the right.

### Exit Check (Production & Transfer)

Work these without looking back. Write your reasoning before opening each key.

> [!question] A. Explain the cause  
> Using time slices, explain why 6 empty minutes do not change the chance of a message in the next minute. Name the assumptions your explanation needs.

> [!check]- Answer & Why  
> The next minute is made of its own slices. Each has the same chance $p$ as any earlier slice (**constant rate**), and earlier empty slices do not affect them (**independence**). So the chance that the next minute is all empty is the same at minute 0 and at minute 6. With rate 0.5, the chance of a message in that minute is $1-e^{-0.5}\approx 0.39$. If either assumption fails, the argument fails.

> [!question] B. New calculation  
> A sensor's lifetime is modeled as exponential with a **mean of 4 years**. Find:
>
> 1. the chance it survives more than 4 years
> 2. the chance it fails between year 2 and year 6
> 3. the chance it survives past year 10, given that it works at year 6
> 4. the median lifetime

> [!check]- Answer & Why  
> Convert the mean to a rate first: $\lambda=1/4=0.25$ per year.
>
> 1. $e^{-1}\approx 0.3679$. Fewer than half last as long as the mean.
> 2. $e^{-0.5}-e^{-1.5}\approx 0.6065-0.2231=0.3834$.
> 3. $e^{-0.25\times 4}=e^{-1}\approx 0.3679$. Only the 4 additional years count under this model.
> 4. $\ln 2/0.25\approx 2.77$ years.

> [!question] C. Transfer: a mixed queue  
> Of support calls, 80% are *simple*, with exponential length of mean 2 minutes. The other 20% are *hard*, with exponential length of mean 10 minutes. You do not know which kind a call is.
>
> 1. Find $P(T>5)$.
> 2. A call has passed 5 minutes. Find the chance it is hard.
> 3. Find $P(T>10\mid T>5)$. Is the length of a randomly chosen call memoryless?

> [!check]- Answer & Why
>
> 1. Weight each kind by its share: $0.8e^{-2.5}+0.2e^{-0.5}\approx 0.0657+0.1213=0.1870$.
> 2. Bayes' rule: $0.1213/0.1870\approx 0.649$. Hard calls are only 20% at the start (the base rate) but about 65% of calls that pass 5 minutes. This is not $P(T>5\mid\text{hard})\approx 0.607$, which conditions in the other direction.
> 3. $P(T>10)=0.8e^{-5}+0.2e^{-1}\approx 0.0790$, so $P(T>10\mid T>5)=0.0790/0.1870\approx 0.422$. That is much larger than $P(T>5)\approx 0.187$, so **it is not memoryless**.
>
> Each kind of call is memoryless by itself. The mixture is not, because elapsed time is evidence about which kind you have. A long call is more likely to keep going, the opposite of "overdue to end."

> [!question] D. Judge the model  
> For which wait is memorylessness most reasonable? Defend your choice and reject the other two.
>
> 1. Time until a particular radioactive atom decays
> 2. Time until a car tyre's tread wears out
> 3. Time until a train that runs punctually every 15 minutes, when you know the last departure time

> [!check]- Answer & Why  
> **The atom.** Radioactive decay is the standard physical example: an undecayed atom does not age. The tyre accumulates wear, so its past changes its future. The punctual train follows a schedule, so after 14 minutes the next one is about 1 minute away.

### Retention Anchors

**Core primitives**

- Rate $\lambda$: average arrivals per unit of time
- Survival: $P(T>t)=e^{-\lambda t}$
- Arrived by $t$: $1-e^{-\lambda t}$
- Interval: $e^{-\lambda a}-e^{-\lambda b}$
- Mean $1/\lambda$, median $\ln 2/\lambda$

**Causal edges**

- Finer geometric trials → survival settles at $e^{-\lambda t}$.
- Zero Poisson arrivals by time $t$ → still waiting at time $t$.
- Constant rate and independent slices → memorylessness.
- Mixed rates → elapsed time becomes evidence → memorylessness is lost.

**Boundary conditions**

- **Use it** when events occur at a steady rate, with no aging, schedule, or influence from past arrivals.
- **Doubt it** when parts wear out, early defects weed out weak items, the rate changes by time of day, one arrival triggers others, or different kinds of cases are mixed.
- Among continuous positive waiting times, only the exponential is exactly memoryless. Showing that age changes the remaining-wait probabilities is therefore enough to reject it as an exact model.

## The Normal Curve and z-Scores

## The Normal Curve and z-Scores

### Advance Organizer

**Goal.** Given a quantity that is described well by a bell-shaped curve, you will find the probability of being below, above or between values, and find the value that cuts off a chosen share.

**Three ideas you already have:**

- **Variance and standard deviation:** the standard deviation (SD) is the square root of the average squared deviation from the mean, so it measures typical spread in the original units.
- **Density:** a density curve shows proportion per unit width, so probability is the area under it and the total area is 1.
- **Uniform slicing:** you found the area, mean and spread of a flat density by cutting it into thin slices. Here the density is curved, so a table stores the areas for you.

**When the procedure applies.** You need a mean, an SD and a good reason to believe the shape is a bell. The mean and SD alone are not enough.

#### Start with data: two noisy timers

Two pretend services, A and B, have request times in milliseconds (ms) that jitter. This script draws 10,000 times for each and counts how many land within 1, 2 and 3 SDs of the mean.

```python
import random
random.seed(7)

def share_within(mu, sigma, k, times):
    hits = 0
    for t in times:
        if mu - k * sigma <= t <= mu + k * sigma:
            hits = hits + 1
    return hits / len(times)

for name, mu, sigma in [("A", 200, 10), ("B", 300, 40)]:
    times = []
    for i in range(10000):
        times.append(random.gauss(mu, sigma))
    for k in [1, 2, 3]:
        print(name, k, share_within(mu, sigma, k, times))
```

Here `mu` (written $\mu$) is the mean and `sigma` (written $\sigma$) is the SD.

| Within | Service A ($\mu=200$, $\sigma=10$) | Service B ($\mu=300$, $\sigma=40$) |
| --- | --- | --- |
| 1 SD | 0.6828 | 0.6898 |
| 2 SDs | 0.9559 | 0.9532 |
| 3 SDs | 0.9981 | 0.9973 |

The two services have different centers and spreads, yet the shares nearly match. That is the pattern this unit uses.

> [!question] Entry Prediction
>
> 1. Service A has a request at **225 ms**. Service B has a request at **360 ms**. A is 25 ms above its mean and B is 60 ms above its mean. Which request is more unusual for its own service?
> 2. A classmate computes "(distance from the mean) ÷ SD = 1.5" and says, "So the probability is 1.5%." What is wrong?

> [!check]- Answer & Why
>
> 1. **A's request is more unusual.** It is $25/10 = 2.5$ SDs above its mean. B's is only $60/40 = 1.5$ SDs above. Raw milliseconds mislead because B is normally much noisier. Under the bell model, about 6 in 1,000 of A's requests exceed 225 ms, while about 67 in 1,000 of B's exceed 360 ms.
> 2. **1.5 is a distance, counted in SDs.** It is not a probability. Such a distance can be negative or larger than 1. You need one more step, an area lookup, to turn it into a probability.

### Conceptual Why + Worked Example

#### The picture: one bell, slid and stretched

The bars below are histograms of simulated times, drawn as density, using 10 ms bins. The smooth lines are bell curves.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 270" width="100%" role="img">  
<title>(svg_diagram) Two timing histograms with bell curves</title>  
<g fill="`#4c78a8`" fill-opacity="0.35">  
<rect x="73.1" y="210.2" width="22.1" height="9.8" /><rect x="96.2" y="159.7" width="22.1" height="60.3" /><rect x="119.2" y="66" width="22.1" height="154" /><rect x="142.3" y="66.8" width="22.1" height="153.2" /><rect x="165.4" y="157.4" width="22.1" height="62.6" /><rect x="188.5" y="210.8" width="22.1" height="9.2" />  
</g>  
<g fill="`#f58518`" fill-opacity="0.35">  
<rect x="119.2" y="218.7" width="22.1" height="1.3" /><rect x="142.3" y="217.5" width="22.1" height="2.5" /><rect x="165.4" y="215.1" width="22.1" height="4.9" /><rect x="188.5" y="212.3" width="22.1" height="7.7" /><rect x="211.5" y="207.8" width="22.1" height="12.2" /><rect x="234.6" y="202" width="22.1" height="18" /><rect x="257.7" y="198.9" width="22.1" height="21.1" /><rect x="280.8" y="189.9" width="22.1" height="30.1" /><rect x="303.8" y="183.9" width="22.1" height="36.1" /><rect x="326.9" y="176.8" width="22.1" height="43.2" /><rect x="350" y="174.3" width="22.1" height="45.7" /><rect x="373.1" y="175" width="22.1" height="45" /><rect x="396.2" y="177.4" width="22.1" height="42.6" /><rect x="419.2" y="182.5" width="22.1" height="37.5" /><rect x="442.3" y="189.8" width="22.1" height="30.2" /><rect x="465.4" y="196.6" width="22.1" height="23.4" /><rect x="488.5" y="203.6" width="22.1" height="16.4" /><rect x="511.5" y="207.6" width="22.1" height="12.4" /><rect x="534.6" y="212.6" width="22.1" height="7.4" /><rect x="557.7" y="215.2" width="22.1" height="4.8" /><rect x="580.8" y="216.7" width="22.1" height="3.3" /><rect x="603.8" y="218.6" width="22.1" height="1.4" />  
</g>  
<path fill="none" stroke="`#4c78a8`" stroke-width="2.5" d="M61.5,219.6 L73.1,218 L84.6,212.1 L96.2,195.7 L104.8,172.1 L113.5,137.8 L122.1,97.6 L130.8,61.6 L136.5,46 L142.3,40.5 L148.1,46 L153.8,61.6 L162.5,97.6 L171.2,137.8 L179.8,172.1 L188.5,195.7 L200,212.1 L211.5,218 L223.1,219.6" />  
<path fill="none" stroke="`#f58518`" stroke-width="2.5" d="M96.2,219.5 L142.3,218 L188.5,213.9 L225.4,207.5 L262.3,198.2 L299.2,187.4 L336.2,178.6 L373.1,175.1 L410,178.6 L446.9,187.4 L483.8,198.2 L520.8,207.5 L557.7,213.9 L603.8,218 L650,219.5" />  
<path stroke="currentColor" d="M50,220 H650 M50,220 V30" />  
<g fill="currentColor" font-size="13" text-anchor="middle">  
<text x="50" y="237">160</text><text x="142" y="237">200</text><text x="258" y="237">250</text><text x="373" y="237">300</text><text x="488" y="237">350</text><text x="604" y="237">400</text><text x="350" y="260">request time (ms)</text>  
<text x="215" y="55">A: μ = 200, σ = 10</text><text x="440" y="155">B: μ = 300, σ = 40</text>  
</g>  
</svg>

A **normal curve** is a particular symmetric, bell-shaped density set by two numbers:

- **$\mu$ slides it.** A larger mean moves the bell to the right.
- **$\sigma$ stretches it.** A larger SD makes the bell wider and therefore lower, because the total area must stay 1.

Its formula is below, with $\pi \approx 3.14159$ and $e$ the number you met before. You will not compute areas from it by hand.

$$
f(x)=\frac{1}{\sigma\sqrt{2\pi}}\,e^{-\frac{1}{2}\left(\frac{x-\mu}{\sigma}\right)^2}
$$

The good fit above is built in: `random.gauss` generates numbers *from* a normal rule. It says nothing about whether real request times behave this way.

#### The z-score: a common ruler

A **z-score** says how many SDs a value sits above (positive) or below (negative) the mean:

$$
z=\frac{x-\mu}{\sigma}
$$

**Why this lets one table serve every bell:**

1. **Same event.** For A, "$T \le 215$" and "$\frac{T-200}{10} \le 1.5$" are true for exactly the same requests. So they have the same probability.
2. **New mean and SD.** Call the converted quantity $Z$. Your rescaling rules give it mean $(\mu-\mu)/\sigma = 0$ and variance $\sigma^2/\sigma^2 = 1$.
3. **Same area.** Converting divides every slice's width by $\sigma$. The density height is multiplied by $\sigma$. So width × height, the slice's area, is unchanged.
4. **Still a bell.** Sliding and stretching a normal curve gives another normal curve.

The bell with $\mu=0$ and $\sigma=1$ is the **standard normal**.

#### The table: stored areas

The **standard normal table** gives the area **to the left** of $z$, written $\Phi(z)=P(Z\le z)$. The symbol $\Phi$ is the Greek capital "phi". Find the row for the first decimal of $z$ and the column for the second.

| z | .00 | .01 | .02 | .03 | .04 | .05 | .06 | .07 | .08 | .09 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **0.0** | .5000 | .5040 | .5080 | .5120 | .5160 | .5199 | .5239 | .5279 | .5319 | .5359 |
| **0.5** | .6915 | .6950 | .6985 | .7019 | .7054 | .7088 | .7123 | .7157 | .7190 | .7224 |
| **1.0** | .8413 | .8438 | .8461 | .8485 | .8508 | .8531 | .8554 | .8577 | .8599 | .8621 |
| **1.2** | .8849 | .8869 | .8888 | .8907 | .8925 | .8944 | .8962 | .8980 | .8997 | .9015 |
| **1.3** | .9032 | .9049 | .9066 | .9082 | .9099 | .9115 | .9131 | .9147 | .9162 | .9177 |
| **1.5** | .9332 | .9345 | .9357 | .9370 | .9382 | .9394 | .9406 | .9418 | .9429 | .9441 |
| **1.6** | .9452 | .9463 | .9474 | .9484 | .9495 | .9505 | .9515 | .9525 | .9535 | .9545 |
| **1.7** | .9554 | .9564 | .9573 | .9582 | .9591 | .9599 | .9608 | .9616 | .9625 | .9633 |
| **2.0** | .9772 | .9778 | .9783 | .9788 | .9793 | .9798 | .9803 | .9808 | .9812 | .9817 |
| **2.5** | .9938 | .9940 | .9941 | .9943 | .9945 | .9946 | .9948 | .9949 | .9951 | .9952 |

**Three moves cover every case:**

| You want | Compute | Why |
| --- | --- | --- |
| Left of $z$ | $\Phi(z)$ | The table stores it |
| Right of $z$ | $1-\Phi(z)$ | Complement: total area is 1 |
| Between $a$ and $b$ | $\Phi(b)-\Phi(a)$ | CDF difference |

For a negative $z$, the bell's mirror symmetry gives $\Phi(-z)=1-\Phi(z)$. The area left of $-z$ equals the area right of $+z$.

#### A sanity check: 68–95–99.7

About **68%** of a normal quantity lies within 1 SD of the mean, **95%** within 2 and **99.7%** within 3. These match the script's counts. By symmetry, about 16% lies above $+1$ SD, 2.5% above $+2$ and 0.15% above $+3$.

```mermaid
flowchart LR
    X["value x (ms)"] -->|"z = (x - mu) / sigma"| Z["z-score (SDs)"]
    Z -->|"read table"| P["area to the left (probability)"]
    P -->|"find area in table"| Z
    Z -->|"x = mu + z * sigma"| X
```

#### Worked example: Service A

Assume A's time $T$ is normal with $\mu=200$ and $\sigma=10$.

**(a) $P(T\le 215)$**

- Standardize: $z=(215-200)/10=1.5$. *This changes milliseconds into SDs so the table applies.*
- Read row 1.5, column .00: **0.9332**. *The table gives left area, which matches "at most".*
- Check: 1.5 SDs is between 1 and 2, so the answer should be between 84% and 97.5%. It is.

**(b) $P(T>215)$**

- $1-0.9332=$ **0.0668**. *"Above" is the complement of "at most". A single exact value has zero probability, so $<$ and $\le$ give the same answer.*

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 220" width="100%" role="img">  
<title>(svg_diagram) Area above 215 ms shaded, with millisecond and z axes</title>  
<path fill="`#e45756`" fill-opacity="0.55" d="M411.4,170 L411.4,124.7 L426.3,137.1 L441.1,147 L456,154.6 L470.9,160.1 L485.7,163.9 L500.6,166.4 L515.4,167.9 L530.3,168.9 L560,169.7 L560,170 Z" />  
<path fill="none" stroke="`#4c78a8`" stroke-width="2.5" d="M40,169.7 L67.9,168.9 L86.4,167.8 L105,165.5 L123.6,161.7 L142.1,155.4 L160.7,145.9 L179.3,132.7 L197.9,115.7 L216.4,95.8 L235,74.8 L253.6,55.1 L272.1,39.9 L281.4,34.7 L300,30.4 L318.6,34.7 L327.9,39.9 L346.4,55.1 L365,74.8 L383.6,95.8 L402.1,115.7 L420.7,132.7 L439.3,145.9 L457.9,155.4 L476.4,161.7 L495,165.5 L513.6,167.8 L532.1,168.9 L560,169.7" />  
<path stroke="currentColor" d="M40,170 H560" />  
<g fill="currentColor" font-size="13" text-anchor="middle">  
<text x="151" y="188">180</text><text x="226" y="188">190</text><text x="300" y="188">200</text><text x="374" y="188">210</text><text x="411" y="188">215</text><text x="449" y="188">220</text>  
<text x="151" y="206">−2</text><text x="226" y="206">−1</text><text x="300" y="206">0</text><text x="374" y="206">1</text><text x="411" y="206">1.5</text><text x="449" y="206">2</text>  
<text x="580" y="188">ms</text><text x="580" y="206">z</text>  
<text x="300" y="120">0.9332</text><text x="480" y="135">0.0668</text>  
</g>  
</svg>

**(c) $P(185<T\le 205)$**

- Standardize both ends: $z=-1.5$ and $z=0.5$.
- $\Phi(0.5)=0.6915$.
- $\Phi(-1.5)=1-0.9332=0.0668$. *Use mirror symmetry for the negative value.*
- Subtract: $0.6915-0.0668=$ **0.6247**. *This removes the unwanted area left of 185.*

**(d) The 90th percentile**

The 90th percentile is the value with 90% of the probability at or below it. Now you run the procedure backward.

- Search *inside* the table for the area closest to 0.9000. It is 0.8997, at $z=1.28$. *You know the area and need the distance.*
- Rearrange $z=(x-\mu)/\sigma$ to get $x=\mu+z\sigma$.
- $x=200+1.28\times 10=$ **212.8 ms**.
- Check: 1 SD above the mean (210 ms) has about 84% below it, so 90% should be slightly higher. It is.

### Faded Example

> [!question] Service B: fill in the blanks  
> Assume $T$ is normal with $\mu=300$ and $\sigma=40$.
>
> **(a)** $P(T\le 350)$: $z=(350-300)/40=1.25$. Table value: ______
>
> **(b)** $P(T>260)$: $z=$ ______. Since $z$ is negative, $\Phi(z)=$ ______. The right-hand area is ______.
>
> **(c)** $P(260<T\le 350)=$ ______ $-$ ______ $=$ ______
>
> **(d)** Only 5% of requests take longer than $x$. The area to the **left** of $x$ is ______, so $z\approx$ ______ and $x=$ ______ ms.

> [!check]- Answer & Why  
> **(a)** **0.8944** (row 1.2, column .05).
>
> **(b)** $z=-1$. $\Phi(-1)=1-0.8413=0.1587$. The right-hand area is $1-0.1587=$ **0.8413**. This equals $\Phi(1)$, as the mirror symmetry requires.
>
> **(c)** $0.8944-0.1587=$ **0.7357**. Both values must be left areas before you subtract.
>
> **(d)** The left area is **0.95**, because the table stores left areas and the 5% is on the right. The table shows 0.9495 at 1.64 and 0.9505 at 1.65, so take the midpoint $z\approx 1.645$. Then $x=300+1.645\times 40=$ **365.8 ms**.

### Boundary Conditions & Failure Modes

#### Failure 1: the quantity is skewed

**"Real data is normal by default" is false.** A skewed distribution has one tail much longer than the other. Suppose a request takes a fixed 150 ms plus an exponential wait with mean 50 ms. A simulation of 10,000 such requests gives a mean near 200 ms and an SD near 50 ms.

If you borrow a bell with those two numbers:

| Question | Bell says | Actual model says |
| --- | --- | --- |
| $P(T<150)$ | 0.1587 | 0 (150 ms is a floor) |
| $P(T>300)$ | 0.0228 | $e^{-150/50}=e^{-3}\approx 0.0498$ |

The mean and SD match, but the probabilities do not. The bell invents fast requests and misses more than half of the slow ones.

#### Failure 2: hard bounds

A delay spread uniformly from 0 to 100 ms has $\mu=50$ and $\sigma=100/\sqrt{12}\approx 28.9$. A bell with these values puts $z=-1.73$ at zero, so it claims about 4.2% of delays are negative. That is impossible, and the flat shape is not a bell anyway.

A bounded quantity can still be approximated well by a bell if almost no bell area falls outside the bounds and the shape matches. Look at a histogram of the data before using the table.

#### Failure 3: reading the condition backward

Healthy requests are normal with $\mu=200$, $\sigma=10$. An alarm fires when $T>220$, so $P(\text{alarm}\mid\text{healthy})=0.0228$.

> [!question] Check  
> "An alarm fired, so there is only a 2.28% chance the request was healthy." Test this with 10,000 requests, of which 99% are healthy. Degraded requests are normal with $\mu=230$, $\sigma=10$.

> [!check]- Answer & Why
>
> - Healthy alarms: $9900\times 0.0228\approx 226$.
> - Degraded alarms: for $z=(220-230)/10=-1$, the right area is 0.8413, so $100\times 0.8413\approx 84$.
> - $P(\text{healthy}\mid\text{alarm})\approx 226/310\approx$ **73%**.
>
> The claim swaps $P(\text{alarm}\mid\text{healthy})$ with $P(\text{healthy}\mid\text{alarm})$. It also ignores the base rate: healthy requests are so common that their rare false alarms outnumber the real detections.

### Exit Check (Unassisted Problem & Transfer)

Work on paper, using only the table, before opening the key.

> [!question] Unassisted problem  
> A temperature sensor's readings (°C) are modeled as normal with $\mu=50$ and $\sigma=4$. Find:
>
> - **(a)** $P(X\le 57)$
> - **(b)** $P(X>44)$
> - **(c)** $P(45<X\le 52)$
> - **(d)** the 10th percentile
> - **(e)** the probability that at least one of 3 readings exceeds 57. State the assumption you need and give one way it could fail.

> [!check]- Answer & Why  
> **(a)** $z=1.75$, so the answer is **0.9599**.
>
> **(b)** $z=-1.5$. The area to the right of $-1.5$ equals $\Phi(1.5)=$ **0.9332**, by symmetry.
>
> **(c)** $z=-1.25$ and $0.5$. $\Phi(-1.25)=1-0.8944=0.1056$. So $0.6915-0.1056=$ **0.5859**.
>
> **(d)** A left area of 0.10 is below one half, so $z$ is negative. The mirror area 0.90 gives $z\approx 1.28$, so $z=-1.28$. Then $x=50-1.28\times 4=$ **44.88 °C**.
>
> **(e)** If the readings are independent: $1-0.9599^3\approx 1-0.8845=$ **0.1155**. This could fail through a common cause, such as a heat source near the sensor that pushes all three readings up together. A normal shape for each reading does not make the readings independent.

> [!question] Transfer: a new case  
> File-save times have mean 20 ms and SD 15 ms. A colleague says, "Use the normal table." In 2,000 recorded saves, 130 took longer than 50 ms.
>
> 1. What does the bell claim for $P(T<0)$?
> 2. How many of 2,000 saves does the bell predict above 50 ms?
> 3. What should you conclude, and what could you report in place of the bell's answer?

> [!check]- Answer & Why
>
> 1. $z=(0-20)/15\approx -1.33$, so $P=1-0.9082=$ **0.0918**. The bell claims about 9% of saves take negative time, which is impossible.
> 2. $z=(50-20)/15=2.00$, so $P=1-0.9772=0.0228$. That predicts about **46** of 2,000.
> 3. The observed 130 is nearly three times the prediction. **The bell is a poor model here**, probably because the times are bounded below by 0 and have a long right tail `[Inference]`. Report the observed share, $130/2000=0.065$, as the estimate, and look at the histogram. Computing a z-score is still allowed ($z=2$ means 2 SDs above the mean), but turning it into 2.28% requires the normal shape.

### Retention Anchors

**Decision triggers**

| The question says | Do this |
| --- | --- |
| "At most" or "below" | Standardize, then $\Phi(z)$ |
| "More than" or "above" | $1-\Phi(z)$ |
| "Between" | $\Phi(b)-\Phi(a)$ |
| "Which value cuts off this share?" | Convert to left area, find $z$, then $x=\mu+z\sigma$ |
| "Which is more unusual?" | Compare z-scores, if both shapes are comparable bells |

**Invariants**

- Total area is 1, and half lies on each side of $\mu$.
- $\Phi(-z)=1-\Phi(z)$.
- The 68–95–99.7 pattern holds for every normal curve.
- Left area above 0.5 means $z>0$. Left area below 0.5 means $z<0$.

**Error traps**

- A z-score is a distance in SDs, not a probability.
- A mean and an SD do not establish a bell shape.
- The table gives left area, so check which side the question asks for.
- $P(\text{alarm}\mid\text{healthy})$ is not $P(\text{healthy}\mid\text{alarm})$.
- Bell-shaped readings are not automatically independent readings.

## Why Bells Appear: The Central Limit Theorem

## Why Bells Appear: The Central Limit Theorem

### Advance Organizer

The **Law of Large Numbers** told you *where* an average settles. This unit tells you *what shape* the leftover wobble has.

| Question | Tool |
| --- | --- |
| Where does the average settle as trials pile up? | Law of Large Numbers (ch06.it08) |
| How wide is the wobble around that value? | SD of a sum or mean, σ/√n |
| **What shape is the wobble?** | **Central Limit Theorem (this unit)** |

**The problem it solves:** the chance of at least 60 heads in 100 flips takes 41 binomial terms added together. This unit gets it with one z-score and one table lookup.

**Refreshers**

- **Law of Large Numbers:** with more independent trials, the observed average tends to settle near the expected value.
- **Binomial mean and spread:** a success count with $n$ independent trials and success chance $p$ has mean $np$ and variance $np(1-p)$.
- **Exponential:** a model for waiting times, with many short waits and a few long ones.
- **z-score:** $z = (\text{value} - \text{mean})/\text{SD}$ says how many SDs a value sits from the mean.

One symbol to fix now: **$\Phi(z)$** ("phi of z") is the standard normal table's entry, the area to the **left** of $z$.

> [!question] Entry Prediction  
> Waits at a counter follow an exponential distribution with mean 2 minutes. Their histogram is a steep slide, highest near 0.
>
> 1. You record 10,000 **single** waits. What shape is the histogram?
> 2. You add up waits in groups of 30, and record 10,000 **totals**. What shape is that histogram?

> [!check]- Answer & Why
>
> 1. Still a steep slide. Recording more waits shows the same source shape more clearly.
> 2. Roughly a bell, leaning slightly toward long totals. A very small total needs all 30 waits to be short together, and there are far more ways to get a middling total.
>
> The bell comes from **adding**, not from collecting more data.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Count dice totals

A **histogram** here is a bar chart showing how often each total occurs. The **tails** are its far left and right ends.

- **One die:** each face 1 to 6 has one way. The chart is flat.
- **Two dice:** totals 2 to 12 have 1, 2, 3, 4, 5, 6, 5, 4, 3, 2, 1 ways out of 36. The chart is a triangle.
- **Three dice:** a total of 3 has only 1 way (1+1+1). A total of 10 has 27 ways out of 216.

In the figure, the horizontal axis is the z-score, so the panels can be compared. Bar heights are rescaled so that total area stays 1. The orange curve is the standard normal curve.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 365" width="100%" role="img">  
<title>Dice totals approaching a bell (svg_diagram)</title>  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="20" y="25">1 die: flat (svg_diagram)</text><text x="330" y="25">2 dice: triangle</text><text x="20" y="208">3 dice: rounded</text><text x="330" y="208">10 dice: very close to the bell</text>  
<text x="20" y="361">−3 SD</text><text x="155" y="361">mean</text><text x="270" y="361">+3 SD</text><text x="330" y="361">−3 SD</text><text x="465" y="361">mean</text><text x="580" y="361">+3 SD</text>  
</g>  
<g fill="`#6b8fd6`"><rect x="80.1" y="87.8" width="26.0" height="82.2" /><rect x="108.4" y="87.8" width="26.0" height="82.2" /><rect x="136.7" y="87.8" width="26.0" height="82.2" /><rect x="165.0" y="87.8" width="26.0" height="82.2" /><rect x="193.3" y="87.8" width="26.0" height="82.2" /><rect x="221.6" y="87.8" width="26.0" height="82.2" /></g>  
<polyline fill="none" stroke="`#d9702b`" stroke-width="2" points="20,169 32,167 44,165 56,161 68,154 80,145 92,133 105,117 117,100 129,83 141,68 153,58 165,55 177,58 189,68 201,83 213,100 225,117 238,133 250,145 262,154 274,161 286,165 298,167 310,169" />  
<line x1="20" y1="170" x2="310" y2="170" stroke="currentColor" />  
<g fill="`#6b8fd6`"><rect x="364.9" y="150.6" width="18.4" height="19.4" /><rect x="384.9" y="131.2" width="18.4" height="38.8" /><rect x="405.0" y="111.9" width="18.4" height="58.1" /><rect x="425.0" y="92.5" width="18.4" height="77.5" /><rect x="445.0" y="73.1" width="18.4" height="96.9" /><rect x="465.0" y="53.7" width="18.4" height="116.3" /><rect x="485.0" y="73.1" width="18.4" height="96.9" /><rect x="505.0" y="92.5" width="18.4" height="77.5" /><rect x="525.0" y="111.9" width="18.4" height="58.1" /><rect x="545.0" y="131.2" width="18.4" height="38.8" /><rect x="565.1" y="150.6" width="18.4" height="19.4" /></g>  
<polyline fill="none" stroke="`#d9702b`" stroke-width="2" points="330,169 342,167 354,165 366,161 378,154 390,145 402,133 415,117 427,100 439,83 451,68 463,58 475,55 487,58 499,68 511,83 523,100 535,117 548,133 560,145 572,154 584,161 596,165 608,167 620,169" />  
<line x1="330" y1="170" x2="620" y2="170" stroke="currentColor" />  
<g fill="`#6b8fd6`"><rect x="34.3" y="341.0" width="15.0" height="4.0" /><rect x="50.6" y="333.1" width="15.0" height="11.9" /><rect x="67.0" y="321.3" width="15.0" height="23.7" /><rect x="83.3" y="305.4" width="15.0" height="39.6" /><rect x="99.6" y="285.7" width="15.0" height="59.3" /><rect x="116.0" y="261.9" width="15.0" height="83.1" /><rect x="132.3" y="246.1" width="15.0" height="98.9" /><rect x="148.7" y="238.2" width="15.0" height="106.8" /><rect x="165.0" y="238.2" width="15.0" height="106.8" /><rect x="181.3" y="246.1" width="15.0" height="98.9" /><rect x="197.7" y="261.9" width="15.0" height="83.1" /><rect x="214.0" y="285.7" width="15.0" height="59.3" /><rect x="230.4" y="305.4" width="15.0" height="39.6" /><rect x="246.7" y="321.3" width="15.0" height="23.7" /><rect x="263.0" y="333.1" width="15.0" height="11.9" /><rect x="279.4" y="341.0" width="15.0" height="4.0" /></g>  
<polyline fill="none" stroke="`#d9702b`" stroke-width="2" points="20,344 32,342 44,340 56,336 68,329 80,320 92,308 105,292 117,275 129,258 141,243 153,233 165,230 177,233 189,243 201,258 213,275 225,292 238,308 250,320 262,329 274,336 286,340 298,342 310,344" />  
<line x1="20" y1="345" x2="310" y2="345" stroke="currentColor" />  
<g fill="`#6b8fd6`"><rect x="327.3" y="343.8" width="8.2" height="1.2" /><rect x="336.3" y="342.8" width="8.2" height="2.2" /><rect x="345.2" y="341.2" width="8.2" height="3.8" /><rect x="354.2" y="338.7" width="8.2" height="6.3" /><rect x="363.1" y="335.1" width="8.2" height="9.9" /><rect x="372.1" y="330.1" width="8.2" height="14.9" /><rect x="381.0" y="323.6" width="8.2" height="21.4" /><rect x="390.0" y="315.3" width="8.2" height="29.7" /><rect x="398.9" y="305.4" width="8.2" height="39.6" /><rect x="407.9" y="294.1" width="8.2" height="50.9" /><rect x="416.8" y="281.9" width="8.2" height="63.1" /><rect x="425.8" y="269.4" width="8.2" height="75.6" /><rect x="434.7" y="257.4" width="8.2" height="87.6" /><rect x="443.7" y="246.9" width="8.2" height="98.1" /><rect x="452.6" y="238.7" width="8.2" height="106.3" /><rect x="461.6" y="233.4" width="8.2" height="111.6" /><rect x="470.5" y="231.6" width="8.2" height="113.4" /><rect x="479.5" y="233.4" width="8.2" height="111.6" /><rect x="488.4" y="238.7" width="8.2" height="106.3" /><rect x="497.4" y="246.9" width="8.2" height="98.1" /><rect x="506.3" y="257.4" width="8.2" height="87.6" /><rect x="515.3" y="269.4" width="8.2" height="75.6" /><rect x="524.2" y="281.9" width="8.2" height="63.1" /><rect x="533.2" y="294.1" width="8.2" height="50.9" /><rect x="542.1" y="305.4" width="8.2" height="39.6" /><rect x="551.1" y="315.3" width="8.2" height="29.7" /><rect x="560.0" y="323.6" width="8.2" height="21.4" /><rect x="569.0" y="330.1" width="8.2" height="14.9" /><rect x="577.9" y="335.1" width="8.2" height="9.9" /><rect x="586.9" y="338.7" width="8.2" height="6.3" /><rect x="595.8" y="341.2" width="8.2" height="3.8" /><rect x="604.8" y="342.8" width="8.2" height="2.2" /><rect x="613.7" y="343.8" width="8.2" height="1.2" /></g>  
<polyline fill="none" stroke="`#d9702b`" stroke-width="2" points="330,344 342,342 354,340 366,336 378,329 390,320 402,308 415,292 427,275 439,258 451,243 463,233 475,230 487,233 499,243 511,258 523,275 535,292 548,308 560,320 572,329 584,336 596,340 608,342 620,344" />  
<line x1="330" y1="345" x2="620" y2="345" stroke="currentColor" />  
</svg>

#### Step 2: Start from a lopsided shape

**Skew** means one tail is much longer than the other. A single exponential wait is strongly skewed. Here are totals of 1, 4 and 30 waits, again in z-units.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 220" width="100%" role="img">  
<title>Summed exponential waits approaching a bell (svg_diagram)</title>  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="15" y="20">1 wait (svg_diagram)</text><text x="222" y="20">Total of 4 waits</text><text x="429" y="20">Total of 30 waits</text>  
<text x="82" y="207">mean</text><text x="289" y="207">mean</text><text x="496" y="207">mean</text>  
</g>  
<g fill="none" stroke="`#6b8fd6`" stroke-width="2.5">  
<polyline points="15,190 64,190 64,40 72,73 80,99 88,119 96,135 104,147 112,157 121,164 129,170 137,174 145,178 153,180 161,183 169,184 178,185 186,186 194,187 202,188 210,188" />  
<polyline points="222,190 230,190 238,190 246,186 254,172 263,152 271,136 279,126 287,123 295,125 303,131 311,139 320,148 328,156 336,163 344,169 352,174 360,178 368,181 376,184 384,186 393,187 401,188 409,188 417,189" />  
<polyline points="429,189 437,187 445,184 453,178 462,169 470,159 478,149 486,139 494,133 502,129 510,130 518,135 526,141 535,149 543,158 551,165 559,172 567,177 575,181 583,184 592,186 600,188 608,189 616,189 624,190" />  
</g>  
<g fill="none" stroke="`#d9702b`" stroke-width="1.5" stroke-dasharray="5 4">  
<polyline points="15,187 23,185 31,182 39,177 48,171 56,163 64,154 72,145 80,137 88,132 96,130 104,132 112,137 121,145 129,154 137,163 145,171 153,177 161,182 169,185 178,187 186,189 194,189 202,190 210,190" />  
<polyline points="222,187 230,185 238,182 246,177 254,171 263,163 271,154 279,145 287,137 295,132 303,130 311,132 320,137 328,145 336,154 344,163 352,171 360,177 368,182 376,185 384,187 393,189 401,189 409,190 417,190" />  
<polyline points="429,187 437,185 445,182 453,177 462,171 470,163 478,154 486,145 494,137 502,132 510,130 518,132 526,137 535,145 543,154 551,163 559,171 567,177 575,182 583,185 592,187 600,189 608,189 616,190 624,190" />  
</g>  
</svg>

Solid blue is the true shape of the total. Dashed orange is the normal curve.

Run this script to see it by simulation. For each group size it prints the share of totals within 1 SD of the mean, above +2 SD, and below −2 SD.

```python
import random

def run(n, trials=20000, seed=1):
    random.seed(seed)
    mean = 2 * n          # expected total, in minutes
    sd = 2 * n ** 0.5     # SD of the total, in minutes
    near = high = low = 0
    for _ in range(trials):
        total = sum(random.expovariate(0.5) for _ in range(n))
        z = (total - mean) / sd
        if -1 <= z <= 1: near += 1
        if z > 2: high += 1
        if z < -2: low += 1
    print(n, round(near/trials, 3), round(high/trials, 3), round(low/trials, 3))

for n in (1, 4, 30):
    run(n)
```

| Waits added | Within 1 SD | Above +2 SD | Below −2 SD |
| --- | --- | --- | --- |
| 1 (script) | 0.864 | 0.051 | 0.000 |
| 4 (script) | 0.702 | 0.045 | 0.000 |
| 30 (script) | 0.680 | 0.031 | 0.013 |
| **Normal curve** | **0.683** | **0.023** | **0.023** |

The middle matches early. The two tails are still unequal at 30.

#### Step 3: The invariant rule

Let $S = X_1 + X_2 + \dots + X_n$, where the terms are independent, come from the same distribution, and each has mean $\mu$ and SD $\sigma$ (a finite number).

**Central Limit Theorem (CLT):** when $n$ is large enough, the z-score of the sum behaves approximately like a standard normal value:

$$
Z = \frac{S - n\mu}{\sigma\sqrt{n}}, \qquad P(S \le s) \approx \Phi\!\left(\frac{s - n\mu}{\sigma\sqrt{n}}\right)
$$

This is the **normal approximation with matched mean and SD**: you replace the true shape with a normal curve that has the same center and spread.

An average is a sum divided by $n$, so the same shape applies to $\bar{X}$, with mean $\mu$ and SD $\sigma/\sqrt{n}$.

The pictures above are supporting examples, not a general argument. The proof needs mathematics beyond this course.

#### Step 4: The half-step (continuity correction)

A head count jumps in whole numbers, but the normal curve is smooth. The bar for "60 heads" covers the stretch from **59.5 to 60.5**. So "at least 60" must start at 59.5.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 235" width="100%" role="img">  
<title>Continuity correction for at least 60 heads (svg_diagram)</title>  
<g fill="`#6b8fd6`" stroke="currentColor" stroke-width="0.5"><rect x="40" y="63" width="50" height="117" /><rect x="90" y="90" width="50" height="90" /><rect x="140" y="113" width="50" height="67" /><rect x="190" y="132" width="50" height="48" /></g>  
<g fill="`#d9702b`" stroke="currentColor" stroke-width="0.5"><rect x="240" y="148" width="50" height="32" /><rect x="290" y="159" width="50" height="21" /><rect x="340" y="167" width="50" height="13" /><rect x="390" y="172" width="50" height="8" /><rect x="440" y="175" width="50" height="5" /></g>  
<polyline fill="none" stroke="currentColor" stroke-width="2" points="40,49 65,64 90,77 115,90 140,102 165,113 190,124 215,133 240,141 265,148 290,154 315,159 340,163 365,167 390,170 415,172 440,174 465,175 490,176" />  
<line x1="240" y1="45" x2="240" y2="180" stroke="`#2e9e5b`" stroke-width="3" />  
<line x1="265" y1="75" x2="265" y2="180" stroke="`#d64545`" stroke-width="2" stroke-dasharray="5 4" />  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="40" y="20">At least 60 heads (svg_diagram)</text><text x="180" y="40">cut at 59.5: whole bar kept</text><text x="270" y="80">cut at 60: half a bar lost</text>  
<text x="57" y="198">56</text><text x="107" y="198">57</text><text x="157" y="198">58</text><text x="207" y="198">59</text><text x="257" y="198">60</text><text x="307" y="198">61</text><text x="357" y="198">62</text><text x="407" y="198">63</text><text x="457" y="198">64</text>  
<text x="215" y="222">number of heads</text>  
</g>  
</svg>

| You want | Use this boundary |
| --- | --- |
| $S \ge k$ | $k - 0.5$ and above |
| $S > k$ | $k + 0.5$ and above |
| $S \le k$ | $k + 0.5$ and below |
| $S < k$ | $k - 0.5$ and below |
| $S = k$ | from $k - 0.5$ to $k + 0.5$ |

Use it when $S$ moves in steps of 1. A continuous total, such as minutes of waiting, gets **no** correction.

#### Worked Example 1: at least 60 heads in 100 fair flips

| Step | Calculation | Why |
| --- | --- | --- |
| 1. See the sum | $X$ = 100 indicators, 1 for each head | The CLT is about sums |
| 2. Check trust | Independent flips; $np = 50$, $n(1-p) = 50$ | No shared cause, no skew |
| 3. Match center | $\mu_X = 100 \times 0.5 = 50$ | Curve sits where the count sits |
| 4. Match spread | SD $= \sqrt{100 \times 0.5 \times 0.5} = 5$ | Curve is as wide as the count |
| 5. Correct | $X \ge 60$ becomes 59.5 and above | Keep the whole bar for 60 |
| 6. Standardize | $z = (59.5 - 50)/5 = 1.90$ | Convert to table units |
| 7. Take right area | $1 - \Phi(1.90) = 1 - 0.9713 = 0.0287$ | The table gives left area |

The exact binomial value is **0.0284**. Without the half-step, $z = 2.00$ gives 0.0228, which is clearly worse.

#### Worked Example 2: a continuous total

36 customers have independent exponential service times, each with mean 2 minutes. For an exponential, the SD equals the mean, so $\sigma = 2$. Find the chance the total exceeds 90 minutes.

1. **Center:** $36 \times 2 = 72$ minutes, because expectations add.
2. **Spread:** $2 \times \sqrt{36} = 12$ minutes, because variances of independent terms add.
3. **No correction:** time is continuous.
4. **z-score:** $(90 - 72)/12 = 1.50$.
5. **Right area:** $1 - 0.9332 = 0.0668$.

The exact value is **0.0742**. The approximation is usable but a little low, because some of the right skew remains.

#### Faded Example

> [!question] Fill in the blanks  
> A process has 150 independent trials, each with success chance 0.4. Estimate $P(X \ge 70)$.
>
> - Expected successes on each side: $np = $ ____, $n(1-p) = $ ____
> - Mean $=$ ____, SD $=$ ____
> - Boundary after correction $=$ ____
> - $z = $ ____
> - Using $\Phi(1.58) = 0.9429$, the answer is ____

> [!check]- Answer & Why
>
> - $np = 60$ and $n(1-p) = 90$, both well above 10.
> - Mean $= 60$. SD $= \sqrt{150 \times 0.4 \times 0.6} = \sqrt{36} = 6$.
> - Boundary $= 69.5$, because "at least 70" must include the whole bar for 70.
> - $z = (69.5 - 60)/6 \approx 1.58$.
> - $1 - 0.9429 = 0.0571$. The exact value is 0.0575.

---

### First-Principles Mechanism & Misconceptions

#### Why a bell appears

1. **Middle totals have many recipes.** An extreme total needs nearly every term to lean the same way. A middle total can be made by many mixes of high and low terms.
2. **Highs and lows partly cancel.** So the spread of a sum grows like $\sqrt{n}$, not like $n$.
3. **Single-term quirks fade.** As many comparable, independent terms are added, the flatness of a die or the slide of a wait matters less. The mean and SD set where the bell sits and how wide it is.

Each part depends on a condition. If one term is huge, nothing cancels it. If all terms share a cause, they lean the same way together.

#### When to trust it

```mermaid
flowchart TD
    A{"Is it a sum or average of many terms?"} -->|No| X["The CLT promises no bell"]
    A -->|Yes| B{"Do the terms share a cause?"}
    B -->|Yes| C["Condition on the cause and handle each case separately"]
    B -->|No| D{"Do one or a few terms carry most of the variance?"}
    D -->|Yes| X
    D -->|No| E{"Enough terms for the amount of skew?"}
    E -->|No| F["Use exact calculation or simulation"]
    E -->|Yes| G["Match mean and SD, correct if whole steps, use z"]
    G --> H["Treat far-tail answers as rough"]
```

For binomial counts, a common **rule of thumb** is $np \ge 10$ and $n(1-p) \ge 10$. It is a screening check, not a guarantee. For other sums, look at a simulated histogram.

#### Misconception 1: "With a large sample, the raw data becomes normal"

**Predict:** you go from 100 recorded waits to 1,000,000. Does the share of waits under 1 minute move toward a bell's shape?

**Refute:** each bin settles toward its own exponential probability.

| Wait (minutes) | 0 to 1 | 1 to 2 | 2 to 3 | 3 to 4 |
| --- | --- | --- | --- | --- |
| Long-run share | 0.393 | 0.239 | 0.145 | 0.088 |

The first bin stays tallest. A normal shape would peak near the mean of 2.

**Repair:** more data makes the histogram look more like **its source**. The CLT concerns the histogram of **sums or means from many repeated samples**.

#### Misconception 2: "n = 30 is always enough"

**Predict:** 100 items, each independently defective with chance 0.01. With $n$ far above 30, how good is the normal estimate of $P(X \ge 4)$?

**Refute:**

- Mean $= 1$, SD $= \sqrt{0.99} = 0.995$
- $z = (3.5 - 1)/0.995 = 2.51$, giving **0.0060**
- The exact value is **0.0184**, about three times larger.
- The matched curve also puts about 6.6% of its area below −0.5, where no defect count can exist.

**Repair:** the needed $n$ depends on the shape of each term. Here $np = 1$, so the count is still strongly skewed. Dice totals look bell-shaped with very few terms; rare events need many more.

---

### Contrasting Cases

| Case | What is added | Bell? | Deciding feature |
| --- | --- | --- | --- |
| **A.** Total of 100 dice | 100 similar, independent, symmetric terms | Yes, very good | All conditions hold |
| **B.** Defects among 100, $p = 0.01$ | 100 independent, very skewed terms | No | Too few expected defects |
| **C.** 99 flips paying 1 peso and 1 flip paying 1,000 pesos | 100 independent terms | No, two separate humps | One term dominates |
| **D.** 100 people late, all affected by the same rain | 100 linked terms | No, two humps | Shared cause |
| **Non-example.** 10,000 single waits plotted | Nothing is added | CLT does not apply to this plot | Raw data, not sums |

**Case C in numbers:** each small flip has variance 0.25, so 99 of them give 24.75. The big flip alone has variance $1000^2 \times 0.25 = 250{,}000$.

**Case D in numbers:** it rains with chance 0.2. Each person is late with chance 0.6 if it rains and 0.1 if not, independently **given the weather**.

- The average count is $100 \times (0.2 \times 0.6 + 0.8 \times 0.1) = 20$.
- The true $P(X \ge 30)$ is about **0.20**, almost entirely from rainy days.
- Wrongly treating people as independent with $p = 0.2$ gives $z = (29.5 - 20)/4 \approx 2.38$, or about **0.009**.

The marginal chance of 0.2 per person was right. The independence assumption was wrong, and it made the answer about 20 times too small.

---

### Exit Check (Unassisted Production)

Answer on paper before opening each key. Useful table values: $\Phi(1.73) = 0.9582$, $\Phi(1.90) = 0.9713$.

> [!question] 1. Mechanism recall  
> Explain to a classmate why adding many terms tends to give a bell, and name the two numbers you need to place and size it.

> [!check]- Answer & Why  
> Middle totals can be formed in many ways, while extreme totals need most terms to lean the same way. With many comparable, independent terms, the quirks of one term's shape fade. You need the **mean of the sum** ($n\mu$) and its **SD** ($\sigma\sqrt{n}$). The SD uses $\sqrt{n}$ because independent variances add.

> [!question] 2. Discrimination  
> Which can use a normal approximation? Give a reason for each.
>
> - (a) Heads in 400 fair flips
> - (b) Winners among 500 tickets, each independently winning with chance 0.002
> - (c) The histogram of 5,000 individual incomes, which has a long right tail
> - (d) The number of 200 houses without power, when one storm can cut a whole street or town

> [!check]- Answer & Why
>
> - (a) **Yes.** Independent terms, $np = n(1-p) = 200$.
> - (b) **No.** $np = 1$, so the count is strongly skewed despite $n = 500$.
> - (c) **No.** These are raw values, not sums or means. More incomes would show the skew more clearly.
> - (d) **Not as independent terms.** The storm is a shared cause. Condition on what the storm did, then ask whether the remaining failures are independent.

> [!question] 3. Novel transfer  
> You roll 100 fair dice. One die has mean 3.5 and variance $35/12$. Estimate the chance the total is at least 380.

> [!check]- Answer & Why
>
> - Mean $= 350$.
> - Variance $= 100 \times 35/12 \approx 291.7$, so SD $\approx 17.08$.
> - Totals move in steps of 1, so use 379.5.
> - $z = (379.5 - 350)/17.08 \approx 1.73$.
> - $1 - 0.9582 = 0.0418$, or about **4.2%**. The exact value is 0.0420.
>
> Variances add, SDs do not: $100 \times 1.708$ would badly overstate the spread.

> [!question] 4. Spiral link: inversion and base rates  
> A box holds 10,000 coins: 100 are biased with $P(\text{heads}) = 0.7$, and the rest are fair. You pick one at random, flip it 100 times and see at least 60 heads. For a biased coin this has chance about 0.99. For a fair coin it has chance about 0.029.
>
> A friend says, "A fair coin does this only 2.9% of the time, so there is a 97.1% chance this coin is biased." Find the correct probability.

> [!check]- Answer & Why  
> Use natural frequencies:
>
> - Biased coins showing at least 60 heads: $100 \times 0.99 = 99$
> - Fair coins showing at least 60 heads: $9{,}900 \times 0.029 \approx 287$
> - $P(\text{biased} \mid \ge 60) = 99/(99 + 287) \approx 0.26$
>
> The friend made two errors. They swapped $P(\text{result} \mid \text{fair})$ with $P(\text{fair} \mid \text{result})$, and they ignored the **base rate**: only 1 coin in 100 is biased. The normal curve gives the likelihood of the evidence; Bayes' rule is still needed to get the posterior.

> [!question] 5. Spiral link: shared causes and long runs  
> In Case D, imagine 1,000,000 people under the same one day of weather. Does the late share settle near 0.2? Is the count bell-shaped across many such days?

> [!check]- Answer & Why  
> **No to both.** On a rainy day the share settles near 0.6, and on a dry day near 0.1. Adding people averages away individual luck but not the common weather. Across many days you get two narrow humps.
>
> The Law of Large Numbers and the CLT can each be applied **within** one weather condition, where the people are independent.

---

### Retention Anchors

**Primitives**

- CLT: sums and means of many comparable, independent terms are approximately normal.
- Matched curve for a sum: mean $n\mu$, SD $\sigma\sqrt{n}$. For a mean: $\mu$ and $\sigma/\sqrt{n}$.
- Whole-step counts need the half-step; continuous totals do not.

**Causal edges**

- Many recipes for middle totals → a peak in the middle.
- Stronger skew → more terms needed.
- A dominant term or a shared cause → the bell can fail at any $n$.
- Farther into the tail → trust the approximate value less.

**Refuted**

- ✗ "Big samples make raw data normal." Raw data keeps its source shape.
- ✗ "30 is always enough." $n = 100$ with $p = 0.01$ is still badly skewed.
- ✗ "A small $P(\text{data} \mid \text{fair})$ is a small $P(\text{fair} \mid \text{data})$." Base rates still count.

## Capstone: Model, Compute, Simulate, Defend

## Capstone: Model, Compute, Simulate, Defend

### Advance Organizer

**Where you are.** This is the last unit. You already have the tools: counting, conditional probability, Bayes' rule, distributions, expectation, variance and simulation. Here you use them together on one problem and then defend the answer.

**Refreshers**

- **Monty Hall:** what you learn from evidence depends on the process that produced it.
- **Sequential updating:** an old posterior can become the new prior, but multiplying evidence requires conditional independence.
- **Choosing a model:** pick a distribution whose assumptions match how the data arise.
- **Central Limit Theorem:** averages of many independent values with finite variance are roughly bell-shaped.

**The problem solved.** Someone asks, "How often will this go wrong?" A bare number is not a sufficient answer. You need to say what the number assumes, show that the arithmetic is right, and report what happens if an assumption is false.

**The case.** You support an online payment service. All numbers are invented for practice.

| Term | Plain meaning |
| --- | --- |
| Incident | A real fault that needs a person |
| Alert | A warning raised by the monitoring software |
| Retry | Trying a failed request again |
| Arrivals | Alerts landing in the on-call person's queue |
| Latency | How long a request takes, in milliseconds (ms) |

> [!question] Entry Prediction  
> Each attempt at a payment fails 10% of the time. The system tries at most 3 times. A teammate computes $0.1^3 = 0.001$, runs a million simulated payments, and also gets about 0.001.
>
> 1. Has the teammate shown that the real service loses 1 payment in 1,000?
> 2. Suppose failures tend to come in bad spells, while the overall per-attempt rate stays 10%. Will the loss rate stay about the same, double, or grow more than tenfold?

> [!check]- Answer & Why
>
> 1. **No.** The hand calculation and the simulation both assumed that attempts are independent. Their agreement never tested that assumption.
> 2. **It can grow more than tenfold.** In the bad-spell model below it is about 17 times larger. If the first attempt failed, you are probably in a bad spell, so the next attempt is more likely to fail too.

---

### Concrete-to-Abstract Model

#### Start concrete: 1,000 payments, two possible worlds

In both worlds, 100 of 1,000 first attempts fail.

- **World A (independent).** A failure says nothing about the next attempt. Of the 100 first failures, 10 fail again, and of those, 1 fails a third time.
- **World B (bad spells).** 10% of payments arrive during a bad spell, where each attempt fails with probability 0.55. The other 90% fail with probability 0.05. The overall rate is $0.1(0.55) + 0.9(0.05) = 0.10$, as before. But about 17 of 1,000 payments fail all three times.

A log that records only the single-attempt failure rate cannot tell these worlds apart.

#### Three new tools

**1. A written model with listed assumptions.** Before calculating, write down four things:

- the **question**, as one probability or average;
- the **inputs**, which are measured numbers;
- the **assumptions**, which are claims about the world that could be false;
- the **calculation** that follows from them.

**2. Simulation as an independent check of hand arithmetic.** Write code that acts out the story one step at a time, without typing your formula into it. It is then a second route to the same answer. Here "independent check" means *a separate route*. It does not mean probabilistic independence.

**3. Stress-testing an assumption.** Change one assumption to a believable alternative, keep the measured inputs the same, and recompute. Report how far the answer moves.

```mermaid
flowchart TD
    W["Real system"] -->|"measure"| I["Inputs"]
    A["Assumptions"] --> M["Written model"]
    I --> M
    M --> H["Hand arithmetic"]
    M -->|"act out the story in code"| S["Simulation"]
    H --> K{"Agree within noise?"}
    S --> K
    K -->|"yes"| Y["Arithmetic and code are consistent"]
    K -->|"no"| N["Look for a slip, a bug or a rough approximation"]
    A -->|"change one"| T["Stressed model"]
    I --> T
    T --> R["Report how the answer moves"]
    W -->|"collect new observations"| V["Test which assumptions hold"]
    R -->|"shows what to observe"| V
```

**The invariant (what always holds):** an answer comes from inputs *plus* assumptions. A simulation built on those assumptions can check the calculation. Only observations of the real system can check the assumptions.

#### How close is "close enough"?

A simulated proportion wobbles from run to run. Its standard deviation is $\sqrt{p(1-p)/n}$, the $\sigma/\sqrt{n}$ rule applied to success/failure trials. Here $p$ is your hand answer and $n$ is the number of trials. A gap within about 3 or 4 of these is ordinary noise. A larger gap needs an explanation.

---

### Worked → Faded Practice + Misconception Repair

#### Worked Example 1: Is this alert real?

**Model card**

| Part | Content |
| --- | --- |
| Question | $P(\text{incident} \mid \text{alert})$ for one checked time window |
| Inputs | $P(I)=0.02$, $P(A \mid I)=0.95$, $P(A \mid \text{not } I)=0.05$ |
| Assumption 1 | These rates still describe the current period |
| Assumption 2 | Past windows were correctly labelled incident or not |

**Step 1: count out of 10,000 windows.** Counts keep the base rate visible.

|  | Alert | No alert | Total |
| --- | --- | --- | --- |
| Incident | 190 | 10 | 200 |
| No incident | 490 | 9,310 | 9,800 |
| Total | 680 | 9,320 | 10,000 |

**Step 2: restrict to the alert column**, because an alert is what you observed.

$$
P(I \mid A) = \frac{190}{680} = \frac{19}{68} \approx 0.279
$$

**Why this is not 0.95.** The value 0.95 is $P(A \mid I)$, the share of *incidents* that alert. You want the share of *alerts* that are incidents. Swapping them is the inversion error. Ignoring the 9,800 quiet windows, which produce 490 false alerts, is base-rate neglect.

**Step 3: mean and variance.** Take 20 alerts and assume each is independently real with probability $19/68$. The number of real ones, $X$, is then binomial.

- $E[X] = 20 \times 19/68 \approx 5.59$
- $\text{Var}(X) = 20 \times (19/68) \times (49/68) \approx 4.03$, so the standard deviation is about 2.01.

**Step 4: simulate the story.**

```python
import random

random.seed(2)
alerts = 0
real = 0
for _ in range(1_000_000):
    incident = random.random() < 0.02
    if incident:
        alert = random.random() < 0.95
    else:
        alert = random.random() < 0.05
    if alert:
        alerts += 1
        if incident:
            real += 1
print(real / alerts)
```

About 68,000 trials end in an alert, so expect a result between roughly 0.272 and 0.286. The code never uses Bayes' rule. It generates windows and counts.

**Step 5: stress Assumption 1.** In a quiet month, suppose $P(I)=0.005$. Out of 10,000 windows there are 47.5 true alerts on average and 497.5 false ones. The posterior is $47.5/545 \approx 0.087$. The same monitor and the same alert now mean much less.

#### Faded step: a second warning

A separate health check also fails. It has $P(F \mid I)=0.90$ and $P(F \mid \text{not } I)=0.10$. Return to the 0.02 base rate. The odds after the first alert are $19:49$.

> [!question] Complete the two calculations
>
> 1. Assume the alert and the health check are independent once you know whether there is an incident. Find $P(I \mid A, F)$.
> 2. Now a network glitch can trigger both. Among windows with **no incident but an alert**, the health check fails 50% of the time. Keep $P(F \mid I, A)=0.90$. Find $P(I \mid A, F)$ again.

> [!check]- Answer & Why
>
> 1. The likelihood ratio is $0.90/0.10 = 9$. The odds become $19 \times 9 : 49 = 171:49$, so the probability is $171/220 \approx 0.777$.
> 2. The ratio is now $0.90/0.50 = 1.8$. The odds become $34.2:49$, so the probability is $34.2/83.2 \approx 0.411$.
>
> **Why it falls:** once a false alert has occurred, a glitch is a likely explanation, and it also explains the failed check. The second warning partly repeats the first. The health check's overall false-failure rate can still be 0.10 if it fails less often in windows without an alert.

#### Worked Example 2: Do retries save the payment?

**Model card**

| Part | Content |
| --- | --- |
| Questions | $P(\text{all 3 attempts fail})$; mean and variance of attempts $N$ |
| Input | Each attempt fails with overall probability 0.10 |
| Assumption 1 | Attempts are independent |
| Assumption 2 | Stop at the first success, or after 3 attempts |

**Hand arithmetic.** You reach attempt 2 only if attempt 1 fails. You reach attempt 3 only if the first two fail.

| $n$ | How it happens | $P(N=n)$ |
| --- | --- | --- |
| 1 | succeed | 0.90 |
| 2 | fail, succeed | $0.1 \times 0.9 = 0.09$ |
| 3 | fail, fail, then either result | $0.1 \times 0.1 = 0.01$ |

- All three fail: $0.1^3 = 0.001$
- $E[N] = 1(0.90) + 2(0.09) + 3(0.01) = 1.11$
- $\text{Var}(N) = 0.90(1-1.11)^2 + 0.09(2-1.11)^2 + 0.01(3-1.11)^2 = 0.1179$

**Stress Assumption 1 with World B.** Attempts share one state (good or bad). Within a state they are independent, so calculate each state and weight by its share.

- All three fail: $0.1(0.55^3) + 0.9(0.05^3) = 0.01675$
- First two fail: $0.1(0.55^2) + 0.9(0.05^2) = 0.0325$
- So $P(N=1)=0.90$, $P(N=2)=0.10-0.0325=0.0675$, and $P(N=3)=0.0325$
- $E[N] = 1.1325$
- $\text{Var}(N) = 0.90(1-1.1325)^2 + 0.0675(2-1.1325)^2 + 0.0325(3-1.1325)^2 \approx 0.180$

**Simulate both worlds.** Notice where the state is drawn: **once per payment**, outside the attempt loop.

```python
import random

def one_payment(fail_prob):
    for attempt in range(1, 4):
        if random.random() >= fail_prob:    # success
            return attempt, False
    return 3, True                          # lost

def run(trials, bad_spells):
    values = []
    lost = 0
    for _ in range(trials):
        p = 0.10
        if bad_spells:
            if random.random() < 0.10:      # one state per payment
                p = 0.55
            else:
                p = 0.05
        attempts, failed = one_payment(p)
        values.append(attempts)
        if failed:
            lost += 1
    mean = sum(values) / trials
    total = 0
    for v in values:
        total += (v - mean) ** 2
    print(lost / trials, mean, total / trials)

random.seed(1)
run(1_000_000, False)
run(1_000_000, True)
```

**What to expect**

| Quantity | World A | World B | Change |
| --- | --- | --- | --- |
| Lost payment | 0.001 (sim. about 0.0009 to 0.0011) | 0.01675 (sim. about 0.0162 to 0.0173) | **16.75 times** |
| Mean attempts | 1.11 | 1.1325 | about 2% higher |
| Variance | 0.118 | 0.180 | about 53% higher |

**The defense, in three sentences:**

> If attempts are independent, we lose 1 payment in 1,000. If failures cluster as in World B, we lose about 17 in 1,000. To decide, I would check in the logs how often attempt 2 fails *given that attempt 1 failed*.

That check works because independence predicts 0.10, while World B predicts $0.0325/0.10 = 0.325$.

#### Misconception Repair

**Misconception 1: "The simulation matches, so the model is right."**

The World A code gives 0.001 even if the real service behaves like World B. The code never looks at the real service. It can expose a slip such as computing $3 \times 0.1$, but it cannot expose a false assumption that you typed into both routes.

**Misconception 2: "The number is precise, so I can trust it."**

You could run 100 million trials and pin World A's loss rate down to about 0.00100. More trials reduce the wobble around *that model's* answer. They do nothing to close the gap to 0.01675. Writing $19/68$ as 0.2794118 has the same problem: the extra digits say nothing about whether the base rate is still 0.02.

#### Faded Example: Will the queue overflow?

**Model card.** Alerts from many services arrive at an average of 4 per hour. The on-call person can handle 7 per hour. Assume a Poisson model: arrivals occur independently at a steady rate. Find $P(X \ge 8)$.

**Given steps.** $P(X=0)=e^{-4}=0.01832$. Each next term is the previous one times $4/k$, which follows from the Poisson formula.

| $k$ | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| $P(X=k)$ | 0.01832 | 0.07326 | 0.14653 | 0.19537 |

The simulation builds each hour from random gaps between arrivals, so it is a separate route from the formula.

```python
import random

def one_hour(rate):
    t = random.expovariate(rate)     # time of first arrival, in hours
    count = 0
    while t <= 1.0:
        count += 1
        t += random.expovariate(rate)
    return count

random.seed(3)
trials = 200_000
over = 0
for _ in range(trials):
    rate = 4                         # YOU change this for step 3
    if one_hour(rate) >= 8:
        over += 1
print(over / trials)
```

> [!question] Finish it
>
> 1. Compute the terms for $k=4$ to $7$, then $P(X \ge 8)$.
> 2. If this queue's alerts are each real with probability $19/68$, how many real ones do you expect per hour? Does this need independence?
> 3. **Stress steady arrivals.** Half of hours are quiet (rate 1) and half are stormy (rate 7). Use $P(X \ge 8) \approx 0.00001$ when quiet and $0.4013$ when stormy. Find the overall mean, the overflow probability and the variance, then edit the code.

> [!check]- Answer & Why
>
> 1. The terms are 0.19537, 0.15629, 0.10420 and 0.05954. The sum from 0 to 7 is about 0.94887, so $P(X \ge 8) \approx 0.0511$. The simulation should land near 0.049 to 0.053.
> 2. $4 \times 19/68 \approx 1.12$. Linearity of expectation does **not** need independence. It does assume that this precision applies to the mixed queue.
> 3. The mean is $0.5(1)+0.5(7)=4$, unchanged. Overflow is $0.5(0.00001)+0.5(0.4013) \approx 0.201$, about four times larger.
>
>    For variance, measure each state from the overall mean 4. If a state has mean $m$, write $X-4=(X-m)+(m-4)$ and square it. The middle term averages to zero, leaving the state's variance plus $(m-4)^2$. Quiet gives $1+9=10$ and stormy gives $7+9=16$. The average is **13**, compared with 4 under the Poisson model.
>
>    Code change, inside the loop:
>
>    
>
   ```python
   if random.random() < 0.5:
       rate = 1
   else:
       rate = 7
   ```
>
>    Expect about 0.197 to 0.204. **Why:** storms make arrivals in the same hour occur together. Hourly counts with a variance far above their mean are a warning against a single steady-rate Poisson model.

---

### Exit Check (Production & Transfer)

Close the examples above. Use a calculator and a **blank code file**.

> [!question] Part 1: Explain the cause  
> A colleague says, "Our million-run simulation matched the hand answer to three digits, so independence is confirmed." Explain why this is wrong, and name one observation that could actually test independence.

> [!check]- Answer & Why  
> The simulation was told to draw outcomes independently, so it reproduces the consequences of independence. A match checks that the code and arithmetic agree. It uses no new information about the real system.
>
> A useful test compares, in real logs, the failure rate of attempt 2 after a failed attempt 1 with the overall attempt failure rate. A large gap, beyond sampling noise, is evidence against independence. Similar rates support it for these data but do not prove that it will always hold.

> [!question] Part 2: Model, compute, simulate, defend  
> Single-request latency is modelled as exponential with mean 200 ms. For this distribution, the standard deviation also equals the mean. A dashboard raises a warning when the **average of 100 requests** exceeds 240 ms.
>
> 1. Write a model card with its assumptions.
> 2. By hand, find $P(\text{one request} > 600)$.
> 3. By hand, assuming independent requests, find the mean, variance and SD of the 100-request average. Approximate $P(\text{average} > 240)$.
> 4. A colleague suggests a normal curve with mean 200 and SD 200 for a single request. Judge that choice.
> 5. Now all 100 requests in a batch share one condition: half of batches have mean latency 100 ms and half have 300 ms. Within a batch, requests are independent. Recompute parts 2 and 3.
> 6. From a blank file, simulate the batch warning in both worlds. Report what changed and what data you would collect.

> [!check]- Answer & Why  
> **1. Model card.** The question is the chance of a slow request or a slow batch average. The input is a mean of 200 ms. The assumptions are exponential latency, the same distribution for every request, and independence between requests.
>
> **2.** $P(T>600)=e^{-600/200}=e^{-3}\approx 0.050$.
>
> **3.** The mean is 200. The variance is $200^2/100=400$, so the SD is 20 ms. Then $z=(240-200)/20=2$, and the normal approximation gives about **0.023**.
>
> **4.** A poor choice for one request. It gives $P(T<0)=P(Z<-1)\approx 0.16$, and latency cannot be negative. It also gives $P(T>600)=P(Z>2)\approx 0.023$, less than half the exponential value. Matching mean and SD does not match the shape.
>
> **5.** One request: $0.5e^{-6}+0.5e^{-2}\approx 0.069$.
>
> For the batch average:
>
> - Slow batches have mean 300 and SD $300/10=30$. Here $z=-2$, so the chance of a warning is about 0.977.
> - Fast batches have mean 100 and SD 10. Here $z=14$, so the chance is essentially 0.
> - Overall the chance is about **0.49**.
>
> The mean is still 200. The variance is the average within-batch variance, $0.5(900)+0.5(100)=500$, plus the squared distance of each batch mean from 200, which is $10{,}000$. That gives 10,500, an SD of about 102 ms instead of 20.
>
> **6.**
>
> 
>
```python
import random

def batch_average(mean_ms):
    total = 0
    for _ in range(100):
        total += random.expovariate(1 / mean_ms)
    return total / 100

def run(trials, shared):
    slow = 0
    for _ in range(trials):
        mean_ms = 200
        if shared:
            if random.random() < 0.5:    # once per batch
                mean_ms = 100
            else:
                mean_ms = 300
        if batch_average(mean_ms) > 240:
            slow += 1
    print(slow / trials)

random.seed(4)
run(100_000, False)    # about 0.028
run(100_000, True)     # about 0.49
```
>
> **Why the first result is about 0.028 and not 0.023:** the gap is larger than simulation noise. The 0.023 came from a normal *approximation*. With 100 skewed values, the average is still slightly skewed to the right. Here the simulation of the stated model is the better estimate.
>
> **Defense.** With independent requests, about 3% of batches raise a warning. With the shared condition, about 49% do. The single-request tail moves much less, from 5% to 7%, because a shared condition matters most when you average: it does not cancel out across the batch. I would record latency by batch and check whether requests in the same batch tend to be slow together.
>
> **You pass** if you listed your assumptions, got the hand values, drew the shared condition once per batch, and stated both the change and a way to test it.

---

### Retention Anchors

**Core primitives**

- **Written model:** question, inputs, assumptions, calculation.
- **Simulation check:** act out the story in code and compare within noise.
- **Stress test:** change one assumption, keep the measured inputs, report the movement.

**Causal edges**

- Rare condition → false alerts can outnumber true ones → $P(I \mid A)$ can be far below $P(A \mid I)$.
- Shared cause → failures or delays occur together → joint and tail probabilities can change greatly.
- Same assumptions in formula and code → agreement, whether or not those assumptions are true.
- More trials → less simulation wobble, with no repair to a wrong model.

**Boundary conditions**

- Multiply probabilities only when independence, or the stated conditional independence, is justified.
- Linearity of expectation works with or without independence. Adding variances does not work in general without it.
- A Poisson model needs a steady rate and independent arrivals.
- A normal approximation can be inaccurate with skew, strong dependence or far tails.
- A stress test covers only the alternatives you tried. An answer that survives it can still fail in another way.
- Using simulation as evidence *about the real world* breaks down when it is built on the very assumptions in question.

**The habit to keep:** say what you assumed, what you computed, how you checked it, and what would change your answer.

## Chapter 8 Synthesis: Continuous Distributions, the Normal and Model Defense

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    H["Histogram: share in each bin"] -->|"share ÷ width, narrow the bins"| D["Density: height is a rate"]
    D -->|"collect area from the left"| F["CDF: area so far"]
    F -->|"subtract two values"| P["Probability of an interval"]

    D -->|"flat from a to b"| U["Uniform model"]
    K["Poisson: no arrivals by time t"] -->|"still waiting at t"| E["Exponential model"]
    D -->|"decaying curve"| E

    U -->|"add or average many independent terms"| C["Central Limit Theorem"]
    E -->|"add or average many independent terms"| C
    C -->|"sums and means become roughly bell-shaped"| N["Normal model"]
    D -->|"symmetric bell"| N
    N -->|"standardize"| Z["z-score, then left area"]

    U --> P
    E --> P
    Z --> P

    P --> M["Written model: question, inputs, assumptions, calculation"]
    M -->|"is the calculation right?"| S["Simulation check"]
    M -->|"what if an assumption is wrong?"| T["Stress test"]
    S --> A["Defended answer"]
    T --> A
```

### Side-by-Side Discrimination Table

| Confusable pair (A vs B) | Use A when | Use B when | Failure if swapped |
| --- | --- | --- | --- |
| **Density height** vs **probability** | Describing how tightly values pack near a point | Asking for the chance of a range | You read a height such as 3 as a "300% chance" |
| **Density** $f$ vs **CDF** $F$ | You need the shape, or an area to slice | You need "at most", "between" or a percentile | You subtract heights when you should subtract areas |
| **Uniform** vs **exponential** | Equal-width ranges inside fixed limits are equally likely | Waiting for an event with a constant rate and no upper limit | You invent a hard deadline, or assume flatness without evidence |
| **Exponential** vs **Poisson** | The random thing is the *time* to the next arrival | The random thing is the *number* of arrivals in a set time | You answer "how long" with a count model, or the reverse |
| **Raw values** vs **sums or means** | Asking about one item | Asking about a total or average of many comparable items | You use a bell for one skewed item because $n$ is large |
| **SD of a sum** $\sigma\sqrt{n}$ vs **SD of a mean** $\sigma/\sqrt{n}$ | The question is about a total | The question is about an average | Your z-score is off by a factor of $n$ in the spread |
| **Half-step** vs **no half-step** | A normal curve approximates whole-number counts | The total is already continuous | You shift a boundary that needs no shift, or miss half a bar |
| $P(\text{alarm} \mid \text{healthy})$ vs $P(\text{healthy} \mid \text{alarm})$ | Judging how often healthy items trigger alerts | Judging what an alert in hand means | You ignore the base rate |
| **Simulation check** vs **stress test** | Testing that the calculation matches the story | Testing how much the answer depends on the story | You treat agreement between code and formula as proof about reality |

### Interleaved Practice Set

Try each one before opening the answer. First decide *which tool applies*, then compute.

> [!question] Problem 1: The overheating alert  
> Healthy machines have temperatures that are Normal with mean 70 and SD 4. Faulty machines are Normal with mean 82 and SD 4. An alarm sounds above 78, and 1% of machines are faulty.
>
> An alarm sounds. What is the chance that the machine is faulty? Use $\Phi(1) = 0.8413$ and $\Phi(2) = 0.9772$.

> [!check]- Answer & Why  
> **Standardize the threshold for each group.**
>
> - Healthy: $z = (78-70)/4 = 2$, so $P(\text{alarm} \mid \text{healthy}) = 1 - 0.9772 = 0.0228$.
> - Faulty: $z = (78-82)/4 = -1$, so $P(\text{alarm} \mid \text{faulty}) = \Phi(1) = 0.8413$.
>
> **Bring in the base rate.**
>
> $$
> P(\text{faulty} \mid \text{alarm}) = \frac{0.01 \times 0.8413}{0.01 \times 0.8413 + 0.99 \times 0.0228} \approx 0.27
> $$
>
> **Why:** The alarm catches most faulty machines, but healthy machines are far more common. About 73% of alarms are false under this model.

> [!question] Problem 2: Accept or reject the model  
> For each story, say whether the proposed model is reasonable and why.
>
> - **A.** Time to the next website visitor during a steady hour with independent visits. *Proposed: exponential.*
> - **B.** Lifetime of a battery that becomes more likely to fail as it ages. *Proposed: exponential.*
> - **C.** Number of bad chips among 400 independent chips, each bad with chance 0.005. *Proposed: normal.*
> - **D.** A courier will arrive "between 2 and 4 pm", with nothing else known. *Proposed: uniform.*

> [!check]- Answer & Why
>
> - **A. Reasonable.** A steady rate and independent arrivals give an exponential wait.
> - **B. Reject as an exact model.** Aging changes the chance of surviving longer, so memorylessness fails.
> - **C. Poor choice.** The mean is $400 \times 0.005 = 2$ and the SD is about 1.41. The matched normal curve puts nearly 4% of its area below $-0.5$, where no count can be. A Poisson model with mean 2 fits much better: $P(0) = e^{-2} \approx 0.135$.
> - **D. Not yet justified.** Two limits do not show that the time is evenly spread between them. You could use uniform as a stated working assumption and then stress-test it.

> [!question] Problem 3: Forty-eight downloads  
> Each download time is uniform from 2 to 8 seconds, with mean 5 and SD about 1.732.
>
> 1. What is the chance that one download takes more than 7 seconds?
> 2. If 48 downloads are independent, estimate the chance that their total exceeds 264 seconds. Use $\Phi(2) = 0.9772$.
> 3. Now suppose one shared connection makes all 48 times identical. What is that chance?

> [!check]- Answer & Why
>
> 1. The area is width times height: $(8-7) \times \tfrac{1}{6} \approx 0.167$.
> 2. The total has mean $48 \times 5 = 240$ and SD $1.732 \times \sqrt{48} \approx 12$. Then $z = (264-240)/12 = 2$, so the chance is about $0.023$. No half-step is needed because time is continuous.
> 3. The total is $48X$. It exceeds 264 when $X > 5.5$, which has probability $(8-5.5)/6 \approx 0.42$.
>
> **Why:** Each download is still uniform and the mean total is still 240. Dependence removes the cancelling of fast and slow downloads, so the tail chance rises from about 2% to 42%.

> [!question] Problem 4: The quiet help desk  
> Tickets arrive independently at a steady rate of 3 per hour.
>
> 1. You have already waited 30 minutes with no ticket. What is the chance of waiting at least 30 more?
> 2. Find the median wait.
> 3. The density of the waiting time at time 0 equals 3 per hour. What does that say about the first minute?

> [!check]- Answer & Why
>
> 1. Memorylessness gives $P(T > 0.5) = e^{-3 \times 0.5} = e^{-1.5} \approx 0.22$. The 30 minutes already spent do not change it.
> 2. The median is $\ln 2 / 3 \approx 0.231$ hours, about 13.9 minutes. This is shorter than the 20-minute mean because a few long waits pull the mean up.
> 3. The height is a rate, so the chance is about height times width: $3 \times \tfrac{1}{60} = 0.05$. The exact value is $1 - e^{-0.05} \approx 0.049$.

### Novel Transfer Challenge

> [!question] The rooftop rain tank  
> A rooftop farm models each day's rainfall like this:
>
> - With probability 0.6, it is exactly 0 mm.
> - Otherwise, it is uniform from 0 to 20 mm.
>
> The daily mean is 4 mm and the daily SD is about 6.11 mm. The planning period is 90 days, and days are first assumed independent.
>
> 1. Can a density alone describe one day? Find the chance of at most 5 mm.
> 2. Find the approximate total that the farm will reach or exceed with 90% probability. A left area of 0.10 corresponds to $z \approx -1.28$.
> 3. Stress test: rain comes in 5-day spells, so all days in a spell are identical and the 18 spells are independent. What happens to your figure?
> 4. A simulation of the independent-day model agrees with part 2. What has that shown, and what has it not?

> [!check]- Answer & Why  
> **1. No.** There is a lump of probability 0.6 at exactly 0, and a density gives any single value zero probability. You need the lump *plus* a spread-out part:
>
> $$
> P(X \le 5) = 0.6 + 0.4 \times \tfrac{5}{20} = 0.70
> $$
>
> **2. About 286 mm.** The total has mean $90 \times 4 = 360$ and SD $6.11 \times \sqrt{90} \approx 58$. One day is far from bell-shaped, but a total of 90 independent days is roughly normal. So
>
> $$
> x = 360 - 1.28 \times 58 \approx 286
> $$
>
> **3. It falls to about 194 mm.** Each spell contributes $5X$, with SD $5 \times 6.11 = 30.55$. The total SD is $30.55 \times \sqrt{18} \approx 130$, while the mean stays 360. Then $360 - 1.28 \times 130 \approx 194$. With only 18 skewed terms, treat this normal figure as rough.
>
> **4. It supports the calculation, not the weather assumptions.** The code and the formula share the same story, so they can agree while both misdescribe real rain.
>
> **A defensible report:** "Assuming independent, similar days, we expect to reach at least about 286 mm with 90% probability. Under 5-day spells this drops to about 194 mm. Real records on spells and seasonal changes could change the answer, so the tank plan should not rely on 286 mm alone."

