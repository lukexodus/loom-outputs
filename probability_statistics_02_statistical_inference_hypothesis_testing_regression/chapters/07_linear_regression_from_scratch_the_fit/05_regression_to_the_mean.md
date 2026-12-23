## Regression to the Mean

### Advance Organizer

You can already fit a least-squares line. As a refresher, its **slope** is the predicted difference in $y$ for a 1-unit difference in $x$, its **intercept** is the prediction at $x=0$, and $R^2$ is the share of the variation in $y$ that the line accounts for.

This unit explains a consequence of that line that often fools people. **Pick a group because it scored extremely high or low, measure it again, and its average will usually be less extreme, even if nothing was done to it.** This is called **regression to the mean**. Here "mean" is the ordinary average, and "extreme" means far from it.

It matters whenever someone picks the worst performers, does something to them, and then claims credit for the improvement.

Francis Galton described the pattern in the 1880s while studying the heights of parents and children. It is where the word "regression" comes from.

> [!question] Entry Prediction  
> Each simulated student has a **skill** that stays fixed and **luck** that is drawn fresh for each test. Score = skill + luck, and skill and luck vary by equal amounts. The class averages 70 on both tests.
>
> You pick the top 10% on Test 1. They average about 90. **Nothing is done to them.** What will they average on Test 2?
>
> (a) about 90 (b) about 80 (c) about 70 (d) above 90
>
> Write down your choice and one reason before opening.

> [!check]- Answer & Why  
> **(b), about 80.** The group was picked for high scores, so it is rich in two things: high skill and good luck. Skill carries over to Test 2. Luck is redrawn, so it averages about zero. The group keeps part of its lead and loses the rest.

---

### Intuition to Formalism

#### Concrete: eight students you can check by hand

Skill is 80 or 60. Luck on each test is $+10$ or $-10$. Listing every combination once gives eight equally likely students.

| Student | Skill | Luck 1 | Luck 2 | **Test 1** | **Test 2** |
| --- | --- | --- | --- | --- | --- |
| A | 80 | +10 | +10 | **90** | **90** |
| B | 80 | +10 | −10 | **90** | **70** |
| C | 80 | −10 | +10 | **70** | **90** |
| D | 80 | −10 | −10 | **70** | **70** |
| E | 60 | +10 | +10 | **70** | **70** |
| F | 60 | +10 | −10 | **70** | **50** |
| G | 60 | −10 | +10 | **50** | **70** |
| H | 60 | −10 | −10 | **50** | **50** |

**Step 1. Check the class as a whole.** Both tests add to 560, so both average $560/8=70$.

**Step 2. Group students by Test 1 only.** In real life you see scores, not skill or luck.

| Test 1 group | Students | Their Test 2 scores | Test 2 average |
| --- | --- | --- | --- |
| 90 | A, B | 90, 70 | **80** |
| 70 | C, D, E, F | 90, 70, 70, 50 | **70** |
| 50 | G, H | 70, 50 | **60** |

**Step 3. Explain the top group.** A and B both had $+10$ luck on Test 1, which is partly why they are in the group. On Test 2 their luck is $+10$ and $-10$, averaging 0. Their skill of 80 remains, so they average 80.

**Step 4. Explain the bottom group.** G and H had bad luck on Test 1. Fresh luck averages 0, so they rise to their skill of 60.

#### Representational: where the averages land

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 490 370" role="img" font-family="sans-serif" font-size="12">  
 <title>Test 1 versus Test 2 for eight students (svg_diagram)</title>  
 <rect x="0" y="0" width="490" height="370" fill="`#ffffff`" />  
 <line x1="60" y1="320" x2="360" y2="320" stroke="`#333333`" />  
 <line x1="60" y1="20" x2="60" y2="320" stroke="`#333333`" />  
 <g fill="`#333333`" text-anchor="middle">  
 <text x="110" y="337">50</text><text x="210" y="337">70</text><text x="310" y="337">90</text>  
 <text x="210" y="358">Test 1 score (svg_diagram)</text>  
 <text x="42" y="274">50</text><text x="42" y="174">70</text><text x="42" y="74">90</text>  
 <text x="18" y="170" transform="rotate(-90 18 170)">Test 2 score</text>  
 </g>  
 <line x1="85" y1="295" x2="335" y2="45" stroke="`#888888`" stroke-width="2" stroke-dasharray="6 4" />  
 <line x1="85" y1="232.5" x2="335" y2="107.5" stroke="`#d35400`" stroke-width="2" />  
 <text x="340" y="44" fill="`#555555`">Test 2 = Test 1</text>  
 <text x="340" y="105" fill="`#d35400`">fitted line, slope 0.5</text>  
 <g fill="`#f5b041`">  
 <path d="M110 209 L121 220 L110 231 L99 220 Z" />  
 <path d="M210 157 L223 170 L210 183 L197 170 Z" />  
 <path d="M310 109 L321 120 L310 131 L299 120 Z" />  
 </g>  
 <g fill="`#1f4e79`">  
 <circle cx="310" cy="70" r="6" /><circle cx="310" cy="170" r="6" /><circle cx="210" cy="70" r="6" /><circle cx="210" cy="170" r="7" />  
 <circle cx="210" cy="270" r="6" /><circle cx="110" cy="170" r="6" /><circle cx="110" cy="270" r="6" />  
 </g>  
 <g fill="`#1f4e79`">  
 <text x="319" y="66">A</text><text x="319" y="174">B</text><text x="219" y="66">C</text><text x="226" y="174">D, E</text>  
 <text x="219" y="274">F</text><text x="92" y="166">G</text><text x="92" y="274">H</text>  
 </g>  
 <text x="340" y="200" fill="`#1f4e79`">circles: students</text>  
 <text x="340" y="218" fill="`#9a6a00`">diamonds: group</text>  
 <text x="340" y="234" fill="`#9a6a00`">Test 2 averages</text>  
</svg>

The dashed line means "same score again". The diamonds sit on the flatter fitted line. At Test 1 = 90 the prediction is below the dashed line, and at 50 it is above it.

#### Runnable experiment: 100,000 students

This needs Python 3.10 or later. Here `gauss(70, 8)` draws from a normal curve with mean 70 and SD 8. Setting `luck_sd = 0` switches luck off.

```python
import random
from statistics import mean, stdev, correlation

def student(luck_sd):
    skill = random.gauss(70, 8)
    test1 = skill + random.gauss(0, luck_sd)
    test2 = skill + random.gauss(0, luck_sd)
    return test1, test2

def report(group, label):
    t1 = mean(s[0] for s in group)
    t2 = mean(s[1] for s in group)
    print(f"{label}: test1 {t1:.1f}  test2 {t2:.1f}")

for luck_sd in [8, 0]:
    random.seed(7)
    students = [student(luck_sd) for _ in range(100_000)]
    xs = [s[0] for s in students]
    ys = [s[1] for s in students]
    print(f"--- luck_sd = {luck_sd} ---")
    print(f"r = {correlation(xs, ys):.2f}  SD1 = {stdev(xs):.1f}  SD2 = {stdev(ys):.1f}")
    top = sorted(students, key=lambda s: s[0], reverse=True)[:10_000]
    report(students, "everyone        ")
    report(top,      "top 10% on test1")
    top2 = sorted(students, key=lambda s: s[1], reverse=True)[:10_000]
    report(top2,     "top 10% on test2")
    rose = sum(s[1] > s[0] for s in top) / len(top)
    print(f"share of top test1 group scoring higher on test2: {rose:.3f}")
```

Printed output:

```text
--- luck_sd = 8 ---
r = 0.50  SD1 = 11.3  SD2 = 11.3
everyone        : test1 70.0  test2 70.1
top 10% on test1: test1 89.8  test2 79.9
top 10% on test2: test1 79.9  test2 89.9
share of top test1 group scoring higher on test2: 0.166
--- luck_sd = 0 ---
r = 1.00  SD1 = 8.0  SD2 = 8.0
everyone        : test1 70.0  test2 70.0
top 10% on test1: test1 84.1  test2 84.1
top 10% on test2: test1 84.1  test2 84.1
share of top test1 group scoring higher on test2: 0.000
```

With luck, the top group falls from 89.8 to 79.9. Without luck, it does not fall at all. (Its average is 84.1 there because removing luck also narrows the spread of scores.)

#### Abstract: predictions shrink when $|r|<1$

Let $d_x=x-\bar x$ and $d_y=y-\bar y$ be the lists of deviations from the means. From projection, and from the definition of correlation:

$$
b=\frac{d_x\cdot d_y}{d_x\cdot d_x},\qquad r=\frac{d_x\cdot d_y}{\lVert d_x\rVert\,\lVert d_y\rVert}
$$

Comparing the two gives $b = r\,\dfrac{s_y}{s_x}$, where $s$ is a standard deviation. Put that into the fitted line, $\hat y-\bar y=b(x-\bar x)$, where the hat means "predicted":

$$
\boxed{\;\hat z_y = r\,z_x\;}
$$

A **z-score** is the number of SDs above or below the mean. So the predicted z-score is the starting z-score multiplied by $r$. Since $r$ lies between $-1$ and $1$, the prediction is never farther from its mean, in SD units, than the starting value was.

**Check with the eight students.** $d_x\cdot d_y=800$ and $d_x\cdot d_x=d_y\cdot d_y=1600$. So $r=0.5$ and $b=0.5$. A score of 90 predicts $70+0.5(20)=80$, which matches the table.

**Check the simulation by formula.** $70+0.50\times(89.8-70)=79.9$, which matches the simulated average.

| $r$ | Predicted $z_y$ when $z_x=2$ |
| --- | --- |
| 1 | 2 (no shrinking) |
| 0.8 | 1.6 |
| 0.5 | 1.0 |
| 0 | 0 (predict the mean) |
| −0.5 | −1.0 (other side, closer in) |
| −1 | −2 (other side, same distance) |

#### Faded examples

> [!question] Faded Example 1  
> Two quizzes each have mean 60 and SD 12, with $r=0.7$. A group averages 84 on Quiz 1. Predict its Quiz 2 average.
>
> - Step 1 (done): $z_x=(84-60)/12=2$
> - Step 2: $\hat z_y=$ ?
> - Step 3: convert back to points.

> [!check]- Answer & Why  
> $\hat z_y=0.7\times 2=1.4$, so $\hat y=60+1.4(12)=76.8$. The multiplication by $r$ happens in SD units. Converting back means going 1.4 SDs above the Quiz 2 mean.

> [!question] Faded Example 2  
> Test 1 has mean 50 and SD 8. Test 2 has mean 65 and SD 10. $r=0.7$. A group averages 38 on Test 1. Predict its Test 2 average. No steps are given.

> [!check]- Answer & Why  
> $z_x=(38-50)/8=-1.5$. Then $\hat z_y=0.7(-1.5)=-1.05$, and $\hat y=65-1.05(10)=54.5$. Each test uses its **own** mean and SD. Comparing 38 with 54.5 directly would mix up the change in test difficulty with regression to the mean.

---

### First-Principles Mechanism and Misconceptions

#### Why it happens

```mermaid
flowchart TD
    S["Skill: same both days"] --> T1["Test 1 score"]
    L1["Luck on day 1"] --> T1
    S --> T2["Test 2 score"]
    L2["Fresh luck on day 2"] --> T2
    T1 --> P["You pick the top group"]
```

No arrow runs from your selection to Test 2. Picking students changes **which luck you are looking at**, not what happens to them.

In this recipe, only skill is shared between the two tests. Since variances add for independent draws,

$$
r=\frac{\text{variance of skill}}{\text{variance of skill}+\text{variance of luck}}
$$

More luck means a smaller $r$ and a bigger fall-back. No luck means $r=1$ and none. Skill and luck are only one way to get $|r|<1$; the rule $\hat z_y=r z_x$ holds for any least-squares line.

#### Boundary conditions

- **It applies in SD units, not necessarily in points.** If $r=0.5$, $s_x=10$ and $s_y=30$, a student 10 points above average (1 SD) is predicted 15 points above (0.5 SD).
- **It needs selection by the starting score.** A group picked by coin flip is not expected to be extreme, so it has no predictable fall.
- **Real changes can happen too.** An easier second test or useful tutoring adds to the pattern.
- **Group averages follow the line only roughly.** Check the scatterplot. A curved pattern or a few strange points can pull a group away from the straight-line prediction.

#### Misconception 1: "A drop (or rise) after an extreme score shows something changed"

> [!question] Predict  
> A school gives tutoring to 50 students drawn from its 100 lowest scorers. Their average rises by 8.2 points. A paired $t$ statistic on the gains is 6.0, with a p-value far below 0.001. Did the tutoring work? What number would you ask for next?

> [!check]- Answer & Why  
> **You cannot tell yet.** Ask what happened to similar students who got no tutoring. In this simulation, the other 50 of the bottom 100 were the **control group** (a comparison group given no treatment), and the tutoring **does nothing**:
>
> 
>
```python
import random
from statistics import mean, stdev

random.seed(11)
students = []
for _ in range(1000):
    skill = random.gauss(70, 8)
    students.append((skill + random.gauss(0, 8), skill + random.gauss(0, 8)))

bottom = sorted(students)[:100]        # 100 lowest on test1
random.shuffle(bottom)                 # random assignment
tutored, waiting = bottom[:50], bottom[50:]

def se(v):
    return stdev(v) / len(v) ** 0.5

g_t = [t2 - t1 for t1, t2 in tutored]  # tutoring does NOTHING here
g_w = [t2 - t1 for t1, t2 in waiting]
print(f"tutored gain {mean(g_t):.1f}, paired t = {mean(g_t)/se(g_t):.1f}")
print(f"waiting gain {mean(g_w):.1f}, paired t = {mean(g_w)/se(g_w):.1f}")
diff = mean(g_t) - mean(g_w)
print(f"difference {diff:.1f}, Welch t = {diff/(se(g_t)**2 + se(g_w)**2)**0.5:.1f}")
```
>
> 
>
```text
tutored gain 8.2, paired t = 6.0
waiting gain 8.8, paired t = 6.6
difference -0.6, Welch t = -0.3
```
>
> **Refute:** both groups rose by a similar amount. The small p-value is evidence against "the average gain is zero". It does not say **why** the gain is not zero.
>
> **Repair:** randomly assign within the extreme group, then compare treated with untreated. Both share the same selection rule, so regression to the mean affects both alike in expectation.

The simulation output gives a second clue. Students picked for being top on **Test 2** averaged lower on **Test 1** (79.9 against 89.9). Test 2 cannot have caused anything on Test 1.

#### Misconception 2: "Every individual moves toward the average"

> [!question] Predict  
> Using the eight-student table, count how many students move closer to 70, stay the same distance, or move farther away. Then decide: does the whole class bunch up on Test 2?

> [!check]- Answer & Why  
> **Closer: 2** (B, G). **Same distance: 4** (A, D, E, H). **Farther: 2** (C, F).
>
> **Refute:** A stays at 90, while C and F move **away** from the average. In the large simulation, 16.6% of the top group scored even higher the second time.
>
> The class does not bunch up either. Test 2 has the same spread as Test 1. Some students leave the extremes and others arrive.
>
> **Repair:** say "among students with this starting score, the **predicted or average** follow-up is closer to the mean". Do not say "this student will move toward the mean".

---

### Contrasting Cases

| Case | Picked for being extreme? | Is $\lvert r\rvert<1$? | What to expect |
| --- | --- | --- | --- |
| Patients chosen for very high blood pressure readings, measured again | Yes | Yes, readings fluctuate | Lower average even without treatment |
| The largest effect among 20 small studies, then repeated | Yes | Yes, estimates contain chance | A smaller effect is expected (the **winner's curse**) |
| Athletes chosen after their worst month | Yes | Yes | Better average next month, coach or no coach |
| **Non-example:** the same scores converted from points to percentages | Yes | No, $r=1$ | Same z-scores, so no shrinking |
| **Non-example:** students picked by lottery | No | Yes | No predictable rise or fall |
| **Non-example:** every student gains 5 points on an easier test | No | Not the issue | The class mean moved, which regression to the mean does not explain |

The middle column alone is not enough. You need **both** selection on an extreme value and an imperfect correlation.

---

### Exit Check (Unassisted Production)

Answer without scrolling up.

> [!question] 1. Mechanism recall  
> In two or three sentences, explain why a top group's average falls with no intervention. Why does it not fall all the way to the class mean?

> [!check]- Answer & Why  
> The group was selected partly because of good luck, and that luck is not repeated on average. It was also selected partly because of higher skill, which does carry over. So it keeps some of its lead. This describes $0<r<1$; at $r=0$ the prediction would be the mean itself.

> [!question] 2. Discrimination  
> Which results could regression to the mean alone produce?  
> (a) The 30 weakest readers join a programme and their average rises.  
> (b) Sixty weak readers are randomly split, and the programme half gains 6 points more than the waiting half.  
> (c) All machines in a factory, none of them specially chosen, produce more after a power upgrade.

> [!check]- Answer & Why  
> **(a) only.** It selects an extreme group and has no comparison.  
> (b) Both halves share the same selection, so it does not explain the **difference**. Chance still could, so you need an interval or a test.  
> (c) Nothing was selected for being extreme. That does not prove the upgrade caused the rise, since something else may have changed at the same time.

> [!question] 3. Novel transfer  
> Across a city, intersections average 8 crashes a year with SD 4, in both years, and $r=0.4$ between years. Cameras go up at the intersections that averaged 18 crashes last year. This year they average 11. A report says "cameras prevented 7 crashes per intersection." Assess that claim.

> [!check]- Answer & Why  
> $z_x=(18-8)/4=2.5$, so $\hat z_y=0.4(2.5)=1.0$. The predicted count without any camera effect is $8+1.0(4)=12$.
>
> Of the fall of 7, about 6 is expected from regression to the mean. The remaining 1 is only a **possible** camera effect, with uncertainty not yet measured. This assumes the straight-line relation and unchanged citywide conditions. It also does not show the effect is zero.

> [!question] 4. Spiral link: scatterplots and random assignment  
> Pair P of tests makes a tight upward cloud ($r=0.9$). Pair Q makes a loose one ($r=0.2$). Both have equal means and SDs on each test.  
> (i) For a group at $z_x=-2$, predict $\hat z_y$ in each pair.  
> (ii) You want to know whether tutoring helps that group. Who must be sampled, and what must be assigned at random? What does each step support?

> [!check]- Answer & Why  
> (i) P gives $-1.8$ and Q gives $-0.4$. The looser cloud has much more regression to the mean.  
> (ii) **Random assignment** of the low scorers to tutoring or waiting supports a causal conclusion about them. **Random sampling** of low scorers from a wider population supports extending it to that population. A before-and-after gain in tutored students alone supports neither a causal claim nor, by itself, a wider one.

---

### Retention Anchors

**Primitives**

- Regression to the mean: a group picked for extreme values is, on average, less extreme on an imperfectly correlated measurement.
- Least-squares prediction: $\hat z_y=r\,z_x$.

**Causal edges (skill-and-luck recipe)**

- Selecting high scores → selects some good luck → fresh luck averages zero → the group average falls part of the way.
- More luck → smaller $r$ → more shrinking.
- $|r|=1$ → no shrinking.

**Refuted misconceptions**

- "The change proves the action worked." Compare with a randomly assigned untreated group.
- "A tiny p-value shows the cause." It can be tiny when the action does nothing.
- "Everyone moves toward average." The rule concerns predictions and group averages, not each person.
