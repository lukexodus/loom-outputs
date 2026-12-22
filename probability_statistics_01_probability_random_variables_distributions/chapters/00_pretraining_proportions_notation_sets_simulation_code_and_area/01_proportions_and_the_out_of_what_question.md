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
