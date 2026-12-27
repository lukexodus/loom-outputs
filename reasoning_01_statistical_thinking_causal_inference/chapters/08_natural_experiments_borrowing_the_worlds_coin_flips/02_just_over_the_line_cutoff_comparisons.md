## Just Over the Line: Cutoff Comparisons

### Advance Organizer

In *Lottery Winners*, a lottery handed out a treatment. That gave us a **natural experiment**: nobody designed a study, but the assignment was **as-if random**, meaning it behaved much like a coin flip.

Most programs don't use lotteries. They use a line: a scholarship for scores of 70 or more, extra help for scores below 40. That line is called a **cutoff**.

This unit answers one question: **when can a cutoff stand in for a coin flip, and who does the answer apply to?**

> [!question] Entry Prediction  
> A national exam awards a scholarship to everyone scoring 70 or more out of 100. A headline says: **"Winners graduate from college at 80%, others at 50%. Scholarship lifts graduation by 30 points!"**
>
> Is the scholarship's effect about 30 points, probably much less, or probably much more? Commit to one, and give a reason.

> [!check]- Answer & Why  
> **Probably much less.** Students who score higher tend to be better prepared, and better-prepared students are more likely to graduate *with or without* money. Preparation is a confounder: it affects both who gets the scholarship and who graduates. The 30-point gap mixes the scholarship's effect with that head start. The headline alone cannot say how much belongs to each.

### Intuition to Formalism (Concreteness Fading)

#### Start with a height bar

A ride admits children who reach a bar. One child clears it by a finger's width. Another falls short by a finger's width. A third towers over it, and a fourth is far below.

The first two children are nearly alike, yet one rides and one doesn't. The tall and short children differ in many ways besides riding, such as age.

<!-- tapestry-visual:start id=ch08.it02.v1 -->
![Two children of almost equal height at a ride's height bar, one let on and one kept waiting, with a much taller child and a much shorter child standing far away.](Attachments/ch08_it02_v1.webp)
*The rule splits near-twins. Compare them, not the far-apart children.*
<!-- tapestry-visual:end id=ch08.it02.v1 -->

**How the picture maps:** the height bar is the cutoff score. "Just over" and "Just under" are students scoring 70 and 69. The far-off children are the top and bottom scorers.

**Where it breaks:** an exam score contains much more luck than a child's height. Also, the method compares *groups* near the line, not one pair, because one person's effect is never directly seen.

#### Now the scores

Here are invented numbers for the scholarship exam.

| Score band | Scholarship? | Students | Graduated | Graduation rate |
| --- | --- | --- | --- | --- |
| 0–63 | No | 20,000 | 9,550 | about 48% |
| 64–66 | No | 2,500 | 1,450 | 58% |
| 67–69 | No | 2,500 | 1,500 | **60%** |
| **— cutoff: 70 —** |  |  |  |  |
| 70–72 | Yes | 2,500 | 1,650 | **66%** |
| 73–75 | Yes | 2,500 | 1,700 | 68% |
| 76–100 | Yes | 7,500 | 6,650 | about 89% |

#### Worked Example: from headline to judgment

**Step 1: Test the headline's comparison.** All winners: 10,000 of 12,500 graduated (80%). All others: 12,500 of 25,000 (50%).  
*Why it fails:* the two groups differ hugely in exam score, and so in preparation. They would not have matched anyway.

**Step 2: Find the rule and ask who could bend it.** The exam is machine-scored, with no appeals or retakes.  
*Why it matters:* nobody can choose to land on 70 instead of 69.

**Step 3: Compare only the neighbors.** 67–69 graduated at 60%, and 70–72 at 66%. The gap is 6 percentage points.  
*Why it is fairer:* these students have very similar scores. One lucky guess or one headache could have moved a student across.

**Step 4: Allow for the gentle climb.** Away from the line, each 3-point band adds about 2 points of graduation (58 to 60, and 66 to 68). Across the line it adds 6.  
*Why it matters:* about 2 of the 6 would be expected from slightly higher scores alone. That leaves a jump of **about 4 points**.

**Step 5: Check the noise.** With 2,500 students, each percentage has a luck margin of about $1/\sqrt{2500}$, or 2 points. A gap between two percentages wobbles somewhat more than that.  
*Why it matters:* read the result as "a few points", not "exactly 4".

**Step 6: Say who it is about.** For students scoring near 70, the scholarship appears to raise graduation by a few points.

#### The rule underneath

This is a **cutoff comparison**, formally called **regression discontinuity**. "Discontinuity" means a sudden break. "Regression" names a family of statistical tools you don't need here, and it is not the same thing as regression to the mean.

$$
\text{effect near the line} \approx \text{jump in the outcome at the cutoff}
$$

A simple first estimate is the rate just above minus the rate just below, then corrected for any gentle climb. Researchers use finer tools for that correction, but the logic is the same. A classic early example is Thistlethwaite and Campbell's 1960 study of students on either side of a merit-award score.

### First-Principles Mechanism & Misconceptions

#### Why the line works

A score is **skill plus luck**. Far apart, skill differs a lot. Very close to the line, skill is nearly the same on average, and luck largely decides the side.

```mermaid
flowchart LR
    Prep["Preparation"] --> Score["Exam score"]
    Luck["Exam-day luck"] --> Score
    Score -->|"rule: 70 or more"| Schol["Scholarship"]
    Schol -->|"effect we want"| Grad["Graduation"]
    Prep --> Grad
    Push["Families who appeal"] -.->|"only if gaming is possible"| Score
    Push -.-> Grad
```

Follow the solid arrows. Preparation reaches the scholarship **only through the score**, because the rule looks at nothing else. Comparing students with nearly the same score therefore holds that path almost fixed.

Preparation changes gradually from score to score. The scholarship switches all at once at 70. A sudden jump right there is hard to blame on something gradual.

#### Gaming the cutoff

**Gaming the cutoff** means that people can push themselves, or be pushed, across the line with fairly precise control. This is the dashed path in the diagram.

Suppose appeals are allowed, and determined families get 500 children regraded from just under 70 to just over. Assume the scholarship does **nothing at all**.

| Near the line | Families who appeal | Other families | Everyone |
| --- | --- | --- | --- |
| 67–69, no scholarship | 160 of 200 (80%) | 990 of 1,800 (55%) | 1,150 of 2,000 (**57.5%**) |
| 70–72, scholarship | 960 of 1,200 (80%) | 990 of 1,800 (55%) | 1,950 of 3,000 (**65%**) |

Within each kind of family, the scholarship changes nothing. Pooled together, it seems to add 7.5 points. This is unequal case mix, the engine behind Simpson's paradox, created by the gaming itself.

With thousands of students, that false gap would easily get $p < 0.05$. A small p-value says luck is a poor explanation for the gap. It does **not** say the scholarship is the right explanation.

How to look for gaming:

- **Ask about the process.** Could anyone see the score and change it, retake until passing, or choose the cutoff after seeing the scores?
- **Count people at each score.** A dip just below the line with a pile-up just above is a warning.
- **Run a balance check.** Family income and earlier grades should not jump at the line.

Passing these checks is reassuring, but it cannot prove that no gaming happened. Note also that merely *knowing* the cutoff and studying harder is not the problem. The comparison survives if students still cannot control which side of 69/70 they land on.

#### Misconception 1: "All above versus all below is just as fair"

> [!question] Predict  
> A classmate says: "Use all 37,500 students. More data beats a small slice near the line." Is the bigger comparison better?

> [!check]- Answer & Why  
> **Refute:** No. It gives 30 points, far from the few points seen among neighbors. It compares students with very different preparation.
>
> **Repair:** A larger sample shrinks random error. It does not remove systematic error. The full comparison gives a very *precise* answer to the wrong question. Winning is strongly associated with graduating, but that association is mostly not the scholarship's doing.

The choice of **window** (how far from the line you look) is a trade-off:

| Window | Students per side | Noise | Are the sides alike? |
| --- | --- | --- | --- |
| 1 score each side | about 800 | More | Most alike |
| 3 scores each side | 2,500 | Less | Very alike |
| Everyone | 12,500 and 25,000 | Least | Very unlike |

#### Misconception 2: "The effect at the line applies to everyone"

> [!question] Predict  
> An official says: "The scholarship adds about 4 points, so giving it to every student will add 4 points across the board." Does the study show that?

> [!check]- Answer & Why  
> **Refute:** No. The study compared students scoring near 70. It contains no fair comparison for students scoring 40 or 95. A top scorer might graduate anyway and gain little. A low scorer might gain more, or might face obstacles that money doesn't solve. These are possibilities, not findings.
>
> **Repair:** A cutoff effect is **local**: it is an average effect for people near the line. It is good evidence about lowering the cutoff slightly, say to 67, and weak evidence about giving the award to everyone.

#### Boundaries of each tool

| Tool | What makes groups comparable | Who the result is most directly about | What can break it |
| --- | --- | --- | --- |
| Randomized trial | Designed coin flip | People in the trial | Dropout, spillover, people not taking what was assigned |
| Lottery | As-if random draw | People who entered | A flawed draw, differential dropout |
| Cutoff | Near-luck at the line | People near the line | Gaming, too few people nearby |
| "We adjusted for…" | Slicing on measured traits | People in the data | Unmeasured confounding, holding the wrong things fixed |

If some winners turn the money down, still compare by **side of the line** (analyze as assigned). That estimates the effect of being *offered* the scholarship.

### Contrasting Cases

|  | A: Reading help | B: Free shipping | C (non-example): Honors program |
| --- | --- | --- | --- |
| Rule | Help if a machine-scored test is below 40 | Free if the basket is $50 or more | Counselor picks, "usually around 85+" |
| Can people choose their side? | Hardly | Easily, by adding one item | The counselor can |
| Fair neighbors? | Yes, if the checks pass | No: those who add an item may differ | No: there is no firm line |
| Verdict | Cutoff comparison, local to scores near 40 | Gaming | Ordinary observational comparison |

Notice that in case A the treatment sits **below** the line. The method needs a firm rule, not a particular direction.

#### Faded Example: finish the analysis

In case A, suppose the cutoff was unannounced and no retakes were allowed. The outcome is reading at grade level one year later.

| Score band | Got help? | Children | At grade level |
| --- | --- | --- | --- |
| 34–36 | Yes | 900 | 52% |
| 37–39 | Yes | 900 | 55% |
| 40–42 | No | 900 | 50% |
| 43–45 | No | 900 | 53% |

> [!question] Your turn  
> **Step 1 (done for you):** Gaming is unlikely, since the scoring is automatic and the line was unknown.  
> **Step 2:** Which two bands do you compare first?  
> **Step 3:** Away from the line, how much does the rate climb per band? What jump does that imply at the line?  
> **Step 4:** Which children is your conclusion about?

> [!check]- Answer & Why  
> **Step 2:** 37–39 against 40–42, because they are the closest neighbors on opposite sides.
>
> **Step 3:** The rate usually climbs about 3 points per band (52 to 55, and 50 to 53). Without help, 40–42 should therefore beat 37–39 by about 3. Instead it trails by 5. The jump in favor of help is about $5 + 3 = 8$ points. The luck margin for each percentage is about $1/\sqrt{900}$, roughly 3 points, so treat 8 as approximate.
>
> **Step 4:** Children scoring near 40. It does not show what help would do for a child scoring 15 or 80.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words: why can students at 69 and 70 be compared, but not students at 40 and 95? What must be true about control over the score?

> [!check]- Answer & Why  
> Near the line, preparation is nearly the same and luck largely decides the side, so the just-below group stands in for what the just-above group would have done without the award. At 40 and 95, preparation differs greatly. The argument requires that nobody can precisely control which side they land on. Otherwise the two sides may be different kinds of people.

> [!question] 2. Discrimination  
> Which is the strongest setup for a cutoff comparison?  
> (a) A loan is approved automatically at 650 or above, using a formula applicants cannot see or adjust.  
> (b) A bonus goes to sales staff who log 100 sales, and staff enter their own sales.  
> (c) A clinic offers a program to patients a nurse judges "high risk".

> [!check]- Answer & Why  
> **(a).** It has a firm line and little room to push across it. In (b), a worker at 99 can find or invent one more sale, which is gaming. In (c), there is no numeric line, and the nurse's judgment may track how sick patients are (confounding by indication).

> [!question] 3. Novel transfer  
> Restaurants scoring 90 or more on inspection post an "A" sign. A report says: "Restaurants at 90 earn 12% more than those at 89, so the sign boosts sales ($p < 0.05$)." Restaurants per score: 87 has 110, 88 has 100, **89 has 40**, **90 has 260**, 91 has 150. Judge the claim.

> [!check]- Answer & Why  
> **Not established.** The dip at 89 and pile-up at 90 suggest that inspectors round some restaurants up, perhaps after owners argue. Those moved up might be busier, better connected, or better run, and could earn more without any sign. The small p-value does not repair this bias. You would want a scoring process that inspectors cannot adjust after seeing the total, plus a check that earlier sales did not already differ at the line. Even a sound result would be about restaurants scoring near 90.

> [!question] 4. Spiral link: ice cream and the summer sun  
> In *Ice Cream, Drownings, and the Summer Sun*, what plays the role of the summer sun in the scholarship headline? How does the cutoff deal with it?

> [!check]- Answer & Why  
> **Preparation** is the common cause, raising both the chance of a scholarship and the chance of graduating, just as hot weather raises both ice cream sales and swimming. Comparing near the line is like comparing days with nearly the same temperature. The bonus is that it can also balance hidden parts of preparation, *provided* there is no gaming.

> [!question] 5. Spiral link: true for us?  
> A well-run study finds the scholarship effect at a cutoff of 70. Your region wants a similar award with a cutoff of 90 and half the money. What do you say, using *True in the Trial, True for Us?*

> [!check]- Answer & Why  
> The evidence transfers weakly. **Who** differs (students near 90, not 70), the **dose** differs (half the money), and **where** may differ (costs and colleges). The study supports the idea that such money *can* matter. It does not supply the size of the effect in your setting.

### Retention Anchors

**Primitives**

- **Cutoff comparison (regression discontinuity):** compare people just above and just below a firm line.
- **Gaming the cutoff:** people can precisely push across, so the two sides stop being alike.
- **Local effect:** the estimate is about people near the line.

**Causal edges**

- Preparation → score → scholarship
- Preparation → graduation
- Scholarship → graduation (the effect being tested)
- Gaming: a hidden trait → side of the line, and the same trait → outcome

**Refuted**

- "All above versus all below is just as fair." It brings the confounder back.
- "A bigger sample fixes it." It shrinks noise, not bias.
- "$p < 0.05$ at the line proves the effect." Gaming can produce it.
- "The effect applies to everyone." It is measured near the line.

**Five-question habit:** Is there a firm line? Could anyone push across? Do counts and earlier traits look smooth? Is the jump bigger than the gentle climb and the noise? Who is near the line?
