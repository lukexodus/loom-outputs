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
