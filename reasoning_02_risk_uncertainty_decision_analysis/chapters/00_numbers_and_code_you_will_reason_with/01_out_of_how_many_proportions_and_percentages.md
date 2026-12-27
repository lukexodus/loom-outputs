## Out of How Many? Proportions and Percentages

### Advance Organizer

**Where you are:** This is the first unit of Reasoning 02. Later you will judge forecasts, strategic bets and policy risk memos, and all of them lean on percentages.

**What you need:** Calculator arithmetic, including decimals. For example, $30 \div 40 = 0.75$.

**The problem this solves:** A memo can say "75%" and be completely accurate, yet leave you believing something false because you guessed the wrong group. By the end, you should be able to turn any percentage into a count of cases and say which group those cases come from.

> [!question] Entry Prediction  
> A memo on emergency generators says: "10% of Supplier A's units failed last year. 2% of Supplier B's units failed."
>
> Which supplier delivered **more failed units**: A, B, or can you not tell? Commit to an answer and a reason before opening the next box.

> [!check]- Answer & Why  
> **You cannot tell.** You do not know how many units each supplier delivered.
>
> Suppose A delivered 20 units and B delivered 1,000. Then A had 2 failures and B had 20.
>
> The percentages do tell you something else: a unit from A failed more often (100 out of every 1,000, against 20 out of every 1,000). "Which failed more often?" and "which produced more failures?" are different questions. Also, A's figure rests on only 2 failures, so treat it as rough.

### Concrete-to-Abstract Model

#### A grounded case: one group of homes, three percentages

A town has 1,000 homes. A flood hits 40 of them. The town's records show:

|  | Uninsured | Insured | Total |
| --- | --- | --- | --- |
| **Flooded** | 30 | 10 | 40 |
| **Not flooded** | 570 | 390 | 960 |
| **Total** | 600 | 400 | 1,000 |

Look only at the **30 homes that were both flooded and uninsured**. All three statements below are true:

- 3% of **all homes** were flooded and uninsured.
- 75% of **flooded homes** were uninsured.
- 5% of **uninsured homes** were flooded.

The 30 never changes. What changes is the group you compare it with.

**Same part, different wholes**

```mermaid
flowchart LR
    P["The part: 30 homes, flooded and uninsured"]
    P -->|"out of all 1,000 homes"| A["3% : 30 in every 1,000 homes"]
    P -->|"out of the 40 flooded homes"| B["75% : 750 in every 1,000 flooded homes"]
    P -->|"out of the 600 uninsured homes"| C["5% : 50 in every 1,000 uninsured homes"]
```

#### Naming the pieces

A **proportion** is a part compared with the whole group it belongs to:

$$
\text{proportion} = \frac{\text{part}}{\text{whole}}
$$

The **part** is the cases you are counting. The **whole** is every case in the group you are counting from, *including the part*.

#### One proportion, four forms

| Form | How to get it | 30 out of 40 |
| --- | --- | --- |
| **Fraction** | part over whole | $30/40$ |
| **Decimal** | part ÷ whole | $0.75$ |
| **Percent** ("per hundred") | decimal × 100 | $75\%$ |
| **Count out of 1,000** | decimal × 1,000 | 750 out of 1,000 |

To go backwards from a percent, divide by 100: $75\% = 75 \div 100 = 0.75$.

Watch small percentages. $0.5$ is $50\%$, but $0.5\%$ is $0.005$, which is only 5 out of 1,000.

#### Natural frequency

A **natural frequency** is a plain count of cases out of a stated group: "750 out of every 1,000 flooded homes were uninsured."

It is useful because the group is written into the sentence. The 1,000 is an **imagined** crowd of the same kind of case. The town did not have 1,000 flooded homes. It had 40.

> **The invariant:** Every percentage is a share **of** some group. Restate it as "___ out of every 1,000 ___", and fill in **both** blanks.

### Worked → Faded Practice + Misconception Repair

#### Worked example: a bridge safety memo

> "We inspected 5,000 bridges. 3% have a structural defect. Of the defective bridges, 40% are on evacuation routes."

**Question:** What share of all inspected bridges are both defective and on an evacuation route?

| Step | Action | Why |
| --- | --- | --- |
| 1. Name each group | 3% is of **all inspected bridges**. 40% is of **defective bridges**. | The two percentages have different wholes. |
| 2. Imagine a crowd | Picture 1,000 inspected bridges. | This gives one shared starting group. |
| 3. Apply the first percent | $0.03 \times 1{,}000 = 30$ defective | 3% belongs to all bridges. |
| 4. Apply the second percent | $0.40 \times 30 = 12$ on evacuation routes | 40% belongs to the 30, not to the 1,000. |
| 5. State the result | **12 out of every 1,000 inspected bridges** (1.2%) | The sentence names its group. |
| 6. Return to the real count | $0.012 \times 5{,}000 = 60$ bridges | The imagined crowd was only a tool. |

**Check by another route:** 3% of 5,000 is 150 defective bridges, and 40% of 150 is 60. The two routes agree.

**What the memo does not say:** the share of evacuation-route bridges that are defective. For that you need the total number of bridges on evacuation routes.

#### Faded step 1: checking a forecaster's confidence

A risk team logged 200 forecasts. 15% were labelled "90% sure". Of the forecasts with that label, 60% came true.

> [!question] Complete the steps  
> Steps 1 and 2 are done: "15%" is a share of **all forecasts**, "60%" is a share of **forecasts labelled 90% sure**, and you imagine 1,000 forecasts.
>
> 3. How many of the 1,000 carry the label?
> 4. How many of those came true?
> 5. State step 4 as a share of all forecasts.
> 6. In the real log of 200, how many carried the label and how many came true? How many would have come true if the label matched the record?

> [!check]- Answer & Why  
> 3. $0.15 \times 1{,}000 = 150$ forecasts carry the label.  
> 4. $0.60 \times 150 = 90$ came true. The 60% applies to the labelled group.  
> 5. 90 out of every 1,000 forecasts (9%) were labelled "90% sure" and came true.  
> 6. $0.15 \times 200 = 30$ were labelled, and $0.60 \times 30 = 18$ came true. A matching record would be about $0.90 \times 30 = 27$.
>
> **Why it matters:** "90% sure" reports how confident someone was. The log shows what happened: 600 out of every 1,000 such forecasts came true. Confidence does not automatically track accuracy, so compare it with a count.

#### Faded step 2: finding the hidden whole

> [!question] Work backwards  
> "Last year 24 of our substation alarms were real faults. That is 1.5% of all alarms."
>
> How many alarms were there in all? Restate the 1.5% as a count out of 1,000 and name the group.

> [!check]- Answer & Why  
> Start from $\text{proportion} = \text{part} \div \text{whole}$ and rearrange:
>
> $$
> \text{whole} = \frac{\text{part}}{\text{proportion}} = \frac{24}{0.015} = 1{,}600
> $$
>
> There were 1,600 alarms. **15 out of every 1,000 alarms** were real faults. You divide by the decimal $0.015$, not by $1.5$, because $1.5\%$ means 1.5 per hundred.

#### Misconception repair: "A percentage means something on its own"

**Why it is tempting:** "75%" sounds like a complete fact. It feels large whatever it describes.

**What breaks:**

- **The size is hidden.** 50% of 2 cases is 1 case. 50% of 2,000,000 cases is 1,000,000 cases.
- **The group can be swapped.** "75% of flooded homes were uninsured" does **not** mean "75% of uninsured homes flooded". The second figure is 5%.
- **A risk can lack a group.** "A 1% chance this deal destroys the company" could mean 10 out of every 1,000 **deals like this one**, or 10 out of every 1,000 **years of holding it**. These are very different dangers, and the memo has to say which.

**Repair: ask three questions of every percentage.**

1. What is being counted (the part)?
2. Out of which group (the whole)?
3. How many is that out of 1,000, and how many real cases were observed?

The third question matters because "3 out of 4" and "750 out of 1,000" are the same proportion, but four observed cases are much weaker evidence than a thousand.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A colleague says: "80% of serious road accidents involve experienced drivers, so experienced drivers are more dangerous than new ones."
>
> Explain why this does not follow. Invent a set of counts that shows the problem.

> [!check]- Answer & Why  
> The 80% is a share of **accidents**. The claim is about the share of **each kind of driver** who has an accident. The wholes are different.
>
> One possible set of counts: 1,000 drivers, of whom 900 are experienced and 100 are new. There are 50 serious accidents, 40 involving experienced drivers and 10 involving new ones.
>
> - $40 \div 50 = 80\%$ of accidents involve experienced drivers.
> - $40 \div 900$ is about **44 out of every 1,000 experienced drivers**.
> - $10 \div 100$ is **100 out of every 1,000 new drivers**.
>
> Here new drivers are more likely to have a serious accident. Experienced drivers account for most accidents because there are far more of them. With other group sizes the comparison could turn out differently, so the 80% alone cannot settle it.

> [!question] 2. Apply it to a supplier memo  
> A memo says: "Our 'safe' rating is failing. 40% of supplier failures were rated safe." You learn that there were 15 failures in all, and that the failed safe-rated suppliers are 2.5% of all safe-rated suppliers.
>
> How many suppliers were rated safe? Rewrite both percentages as counts out of 1,000 with their groups. Is the memo's conclusion established?

> [!check]- Answer & Why  
> Safe-rated failures: $0.40 \times 15 = 6$. Safe-rated suppliers: $6 \div 0.025 = 240$.
>
> - **400 out of every 1,000 failed suppliers** were rated safe.
> - **25 out of every 1,000 safe-rated suppliers** failed.
>
> The conclusion is **not established**. To judge the rating you need the share that failed among suppliers **not** rated safe. If that were far above 25 in 1,000, the rating would be separating suppliers usefully. If it were about 25 in 1,000 or lower, the rating would not be helping.

> [!question] 3. A very small risk  
> A report says: "Levee failure risk: 0.04%." Convert this to a decimal and a count. What problem appears with 1,000 cases, and what is missing from the sentence?

> [!check]- Answer & Why  
> $0.04\% = 0.04 \div 100 = 0.0004$. Out of 1,000 that is 0.4 of a case, which is awkward to picture. Use a bigger crowd: **4 out of every 10,000**.
>
> The group is missing. It could be 4 in 10,000 **years**, **floods** or **levee sections**. The number cannot be interpreted safely until the report says which.

### Retention Anchors

**Core primitives**

- **Proportion:** part ÷ whole, where the whole includes the part.
- **Conversions:** decimal × 100 gives percent; decimal × 1,000 gives the count out of 1,000; percent ÷ 100 gives the decimal.
- **Natural frequency:** a count of cases out of a named group.

**Causal edges**

- Change the whole → the same part gives a different percentage.
- Swap the part's description with the group's ("uninsured among flooded" and "flooded among uninsured") → you are answering a different question.
- Know the proportion and the part → you can recover the whole by dividing.

**Boundary conditions**

- If the count out of 1,000 is less than 1, use 10,000 or 100,000.
- Rounding is sometimes needed: $1/3$ is about 333 out of 1,000.
- Restating out of 1,000 does not create more evidence. Report the real number of cases too.
- If you cannot name the group, you do not yet understand the percentage.
