## Capstone: Design, Analyze and Defend

### Advance Organizer

This is the final unit (59 of 59). You have built estimators, intervals, tests and regressions. Now you join them into one defended conclusion: **what may you say after the computer has finished?**

| Prerequisite | One-sentence refresher |
| --- | --- |
| Analysis plan (ch05.it06) | Write the question, outcome, test and stopping rule before seeing results. |
| Forking paths (ch06.it05) | Trying many analyses and reporting the best one makes chance look like discovery. |
| Mean line versus new point (ch08.it04) | An interval for an average is narrower than an interval for one new individual. |
| Residual diagnostics (ch08.it05) | Plots of prediction misses reveal bends, uneven spread and influential points. |
| Honest predictor search (ch08.it06) | A predictor found by searching must be checked on data that did not choose it. |

Three earlier ideas return here: a small p-value is not a large effect (ch03.it04), *who was sampled* differs from *who was assigned* (ch05.it03), and a significant result can still be false (ch06.it01).

Two words to fix now. A study's **design** is how its data came to exist: who was included and who received what. A **claim** is a sentence you assert about the world on the strength of those data.

> [!question] Entry Prediction  
> Two studies each follow 128 students. In both, students with a daily study reminder score several points higher, with a small p-value.
>
> - **Study A:** a coin flip decided who received the reminder.
> - **Study B:** students switched the reminder on themselves.
>
> The same correct code analyses both. Can B support "the reminder raises scores"? If the reminder truly did nothing, what gap would you expect in B? Commit to an answer.

> [!check]- Answer & Why  
> B cannot support that sentence on its own. Students who switch on a reminder may already be more motivated, and motivation raises scores. So B can show a large gap even when the reminder does nothing. In A, the coin does not know who is motivated, so motivation differs between groups only by chance, and the test and interval account for that chance.

---

### Concrete-to-Abstract Model

#### The grounded case: plan first

**Question:** does a daily reminder raise exam scores? This plan is written before any data exist.

| Plan line | Decision |
| --- | --- |
| Units | 128 volunteer students from one course |
| Assignment | Coin-flip shuffle, 64 reminder and 64 none |
| Primary outcome | Exam score (points out of 100) |
| Smallest effect worth detecting | 5 points |
| Sample size | 64 per group, checked by a power simulation that assumes SD 10 |
| Test | Two-sided permutation test, $\alpha = 0.05$ |
| Estimate | Difference in mean scores with a 95% interval |
| Stopping rule | Analyse once, after all students sit the exam |
| Exploratory only | Slope of score on weekly study hours, recorded before assignment |

The data below are **simulated**. That gives us something real studies never do: we know the truth built into the code and can check our claims against it.

#### Why the coin matters

```mermaid
graph TD
    subgraph B["Study B: students choose"]
        M1["Motivation, not recorded"] --> R1["Reminder on"]
        M1 --> S1["Exam score"]
        R1 -. "effect in question" .-> S1
    end
    subgraph A["Study A: coin decides"]
        C["Coin flip"] --> R2["Reminder on"]
        M2["Motivation, not recorded"] --> S2["Exam score"]
        R2 -. "effect in question" .-> S2
    end
```

In B, a second route connects reminder to score, through motivation. That is **confounding**. In A, the coin replaces whatever would have decided who gets the reminder, so that route is cut.

#### New concept 1: the claim ladder

The **claim ladder** ranks claims by how much the design must supply.

| Rung | Sentence form | What you need |
| --- | --- | --- |
| 1. Description | "In these data, the average was …" | Accurate recording |
| 2. Association | "Students with more X tend to have more Y" | Two variables measured on the same units, with chance variation assessed |
| 3. Causation | "Changing X changes Y" | Random assignment (or an equally strong argument that rules out other routes) |

**Reach** is a separate question: *to whom* does the claim apply? Random **sampling** from a population supports reach. Random **assignment** supports causation. A study can have either, both or neither.

```mermaid
graph LR
    D["Description"] -->|"measure two variables together"| A["Association"]
    A -->|"random assignment, groups otherwise alike"| C["Causation"]
    D -. "separate axis: random sampling" .-> G["Reach to a wider population"]
```

#### New concept 2: the limitations statement

A **limitations statement** is a short written list of what your evidence does not reach. Each entry has three parts:

**limit** → **claim it blocks** → **new evidence that would change the verdict**

"More research is needed" fails all three.

**Invariant:** computation measures uncertainty under the conditions you assumed. It cannot create the conditions the design failed to provide.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example, step 1: build the study and its analyses

Save the three blocks below, in order, as one file. First, the data maker. `drive` is motivation, which the analyst never sees.

```python
import random
from math import sqrt
from statistics import mean, variance

T = 1.979                      # 95% t critical value for about 126 degrees of freedom
rng = random.Random(2026)

def make_study(self_chosen=False, effect=4.0, n=128):
    coins = [1]*(n//2) + [0]*(n//2)
    rng.shuffle(coins)                      # the random assignment
    rows = []
    for i in range(n):
        drive = rng.gauss(0, 1)             # motivation: nobody records it
        hours = max(0, 6 + 1.5*drive + rng.gauss(0, 1.3))
        remind = coins[i]
        if self_chosen:
            remind = 1 if drive + rng.gauss(0, 0.7) > 0 else 0
        score = 55 + 1.0*hours + 5*drive + effect*remind + rng.gauss(0, 7)
        rows.append((remind, hours, score))
    return rows
```

Second, the group comparison done three ways: formula, bootstrap and permutation.

```python
def split(labels, ys):
    a = [y for g, y in zip(labels, ys) if g == 1]
    b = [y for g, y in zip(labels, ys) if g == 0]
    return a, b

def gap(a, b):
    return mean(a) - mean(b)

def compare(rows, B=10000):
    g = [r[0] for r in rows]; y = [r[2] for r in rows]
    a, b = split(g, y); d = gap(a, b)
    se = sqrt(variance(a)/len(a) + variance(b)/len(b))
    lab = g[:]; hits = 0
    for _ in range(B):                      # permutation test
        rng.shuffle(lab)
        hits += abs(gap(*split(lab, y))) >= abs(d)
    boot = sorted(gap(rng.choices(a, k=len(a)), rng.choices(b, k=len(b)))
                  for _ in range(B))        # bootstrap inside each group
    sp = sqrt(((len(a)-1)*variance(a)+(len(b)-1)*variance(b))/(len(a)+len(b)-2))
    print(f"n {len(a)} / {len(b)}  means {mean(a):.2f} / {mean(b):.2f}  SDs {sqrt(variance(a)):.2f} / {sqrt(variance(b)):.2f}")
    print(f"difference {d:.2f}   Cohen d {d/sp:.2f}")
    print(f"formula   SE {se:.2f}  t {d/se:.2f}  95% CI [{d-T*se:.2f}, {d+T*se:.2f}]")
    bse = sqrt(variance(boot))
    print(f"bootstrap SE {bse:.2f}          95% CI [{boot[int(.025*B)]:.2f}, {boot[int(.975*B)-1]:.2f}]")
    print(f"permutation p = {(hits+1)/(B+1):.4f}")
    for name, grp in (("remind", a), ("none", b)):
        print(name)
        for lo in range(30, 100, 10):
            print(f"  {lo}-{lo+9}: " + "#"*sum(lo <= v < lo+10 for v in grp))
    print("out of bins", sum(v<30 or v>=100 for v in y))
```

Third, the regression, the power check and the run.

```python
def fit(xs, ys):
    mx, my = mean(xs), mean(ys)
    sxx = sum((x-mx)**2 for x in xs)
    slope = sum((x-mx)*(y-my) for x, y in zip(xs, ys))/sxx
    return slope, my - slope*mx, sxx

def regress(rows, B=10000):
    xs = [r[1] for r in rows]; ys = [r[2] for r in rows]; n = len(xs)
    b1, b0, sxx = fit(xs, ys)
    res = [y-(b0+b1*x) for x, y in zip(xs, ys)]
    s = sqrt(sum(e*e for e in res)/(n-2)); se = s/sqrt(sxx)
    boots = []
    for _ in range(B):
        pick = rng.choices(range(n), k=n)   # resample whole students
        boots.append(fit([xs[i] for i in pick], [ys[i] for i in pick])[0])
    boots.sort()
    print(f"score = {b0:.2f} + {b1:.2f} * hours   residual SE {s:.2f}")
    print(f"slope SE {se:.3f}  95% CI [{b1-T*se:.2f}, {b1+T*se:.2f}]")
    print(f"pairs bootstrap 95% CI [{boots[int(.025*B)]:.2f}, {boots[int(.975*B)-1]:.2f}]")
    my = mean(ys)
    print("R2", round(1 - sum(e*e for e in res)/sum((y-my)**2 for y in ys), 3))
    srt = sorted(zip(xs, res))
    for k in range(4):
        part = [e for _, e in srt[k*32:(k+1)*32]]
        print(f"  hours quarter {k+1} ({srt[k*32][0]:.1f}-{srt[(k+1)*32-1][0]:.1f}): mean residual {mean(part):.2f}, SD {sqrt(variance(part)):.2f}")

def power(n, effect=5, sd=10, reps=4000, crit=T):
    hits = 0
    for _ in range(reps):
        a = [rng.gauss(effect, sd) for _ in range(n)]
        b = [rng.gauss(0, sd) for _ in range(n)]
        t = gap(a, b)/sqrt(variance(a)/n + variance(b)/n)
        hits += abs(t) > crit
    return hits/reps

print("power n=32:", power(32, crit=1.999))
print("power n=64:", power(64))
study = make_study()
print("--- A: coin-flip assignment"); compare(study)
print("--- hours regression"); regress(study)
print("--- B: students choose, true effect 0"); compare(make_study(self_chosen=True, effect=0.0))
```

#### Step 2: check the plan, then read the output

These results come from running the script under Python 3.12.3.

```text
power n=32: 0.511
power n=64: 0.80425
--- A: coin-flip assignment
n 64 / 64  means 66.20 / 61.76  SDs 10.63 / 9.61
difference 4.44   Cohen d 0.44
formula   SE 1.79  t 2.48  95% CI [0.90, 7.99]
bootstrap SE 1.76          95% CI [0.96, 7.93]
permutation p = 0.0160
remind
  30-39: #
  40-49: ####
  50-59: ##########
  60-69: ########################
  70-79: ######################
  80-89: ###
  90-99: 
none
  30-39: 
  40-49: #######
  50-59: #####################
  60-69: #####################
  70-79: #############
  80-89: ##
  90-99: 
out of bins 0
```

- **Power:** 32 per group would detect a true 5-point effect only about half the time. With 64 it is about 80%, as planned.
- **Shape check:** both histograms have one main hump and no far-off scores, so the formula interval for a difference in means is reasonable.
- **Second-method check:** formula and bootstrap nearly coincide.
- **Permutation p:** if the reminder changed nobody's score, shuffled labels would give a gap this large, in either direction, about 1.6% of the time. Its Monte Carlo error is about $\sqrt{0.016 \times 0.984 / 10000} \approx 0.0013$.

| Method | What it imitates or assumes | What it gives here |
| --- | --- | --- |
| Permutation | Labels are exchangeable if there is no effect; the coin flip justifies this | p-value |
| Bootstrap | Each group stands in for its source; students are independent | Interval |
| Welch-type formula | Independent students; group means roughly Normal | SE, t, interval |

#### Step 3: place the claim on the ladder

1. **Supported (causation):** "Among these volunteers, the reminder raised average exam scores. The estimate is 4.4 points, 95% interval 0.9 to 8.0." *Why:* the coin assigned the reminder, and the interval and test address chance. This also assumes every student sat the exam and students did not share reminders.
2. **Not settled:** "The benefit is at least 5 points." *Why:* the interval holds values well below and above 5.
3. **Not supported:** "All students would gain 4.4 points." *Why:* volunteers from one course were not randomly sampled, and 4.4 is an average, not a promise to each person.

The code's true effect is 4, inside the interval. A real analyst would not know that.

#### Step 4: write the limitations statement

| Limit | Claim it blocks | Evidence that would change the verdict |
| --- | --- | --- |
| Volunteers, one course | The effect holds for students generally | Randomly sample students across courses, then randomly assign |
| Wide interval | The effect reaches 5 points | A larger pre-planned trial; an interval wholly above 5 would support it, wholly below would reject it |
| One exam | Learning lasts | A delayed test, named in advance as an outcome |

> [!question] Faded step: finish the exploratory analysis  
> The script also printed:
>
> 
>
```text
score = 45.06 + 3.05 * hours   residual SE 8.13
slope SE 0.343  95% CI [2.37, 3.73]
pairs bootstrap 95% CI [2.47, 3.73]
R2 0.386
  hours quarter 1 (0.0-5.2): mean residual -1.16, SD 8.78
  hours quarter 2 (5.3-6.2): mean residual -0.80, SD 7.04
  hours quarter 3 (6.3-7.5): mean residual 2.21, SD 9.60
  hours quarter 4 (7.5-11.2): mean residual -0.26, SD 6.53
```
>
> 1. Rebuild the formula interval using $T = 1.979$.
> 2. Do the residual summaries show a clear bend or fan?
> 3. Write the strongest supported sentence.
> 4. Find the built-in effect of one study hour in `make_study`. Why does the interval miss it?
> 5. Write one limitation with all three parts.

> [!check]- Answer & Why
>
> 1. $3.05 \pm 1.979 \times 0.343 \approx 3.05 \pm 0.68$, giving $[2.37, 3.73]$.
> 2. No clear pattern. The mean residuals show no steady curve, and the spread neither grows nor shrinks steadily. This is a coarse check; a residual plot shows more.
> 3. "Among these students, those reporting one more weekly hour scored about 3 points higher on average (95% interval 2.4 to 3.7)." This is **association**. It was also labelled exploratory in the plan.
> 4. The built-in effect is `1.0*hours`, so one point. Motivation raises both hours and score, and the slope picks up both routes. The interval measures the **association** slope. It was never an interval for the effect of adding an hour. Random assignment of the reminder does not randomize hours.
> 5. Limit: students chose their hours. Blocks: "an extra hour adds 3 points." Would change it: randomly assign students to different amounts of supervised study and compare scores.

#### Misconception repair 1: "A correct computation guarantees a correct conclusion"

Here is Study B from the same run. The true effect in this world is **zero** (histograms omitted).

```text
n 73 / 55  means 65.28 / 57.93  SDs 7.81 / 8.18
difference 7.35   Cohen d 0.92
formula   SE 1.43  t 5.13  95% CI [4.51, 10.18]
bootstrap SE 1.43          95% CI [4.58, 10.15]
permutation p = 0.0001
```

Three methods agree. The effect looks large. No shuffle out of 10,000 matched the gap. And "the reminder raises scores" is **false**. The arithmetic correctly shows that the groups differ. It cannot say *why* they differ. Agreement between methods guards against a fragile calculation, not against a shared design flaw.

#### Misconception repair 2: "Stating limitations weakens an analysis"

Compare two reports of Study A.

- **Report 1:** "The reminder works (p = 0.016)."
- **Report 2:** "In these volunteers, the reminder raised mean scores by 4.4 points (95% interval 0.9 to 8.0). Whether this reaches the planned 5 points, or applies to other students, is open."

Report 2 is stronger because each sentence survives challenge. Report 1 invites a reader to disprove something the study never established, and then to distrust the part it did establish.

#### Trap repair: p-values and many tests

| Trap | Correct reading |
| --- | --- |
| "1.6% chance the reminder does nothing" | p is computed *assuming* it does nothing |
| "Small p, so important effect" | Read size from the estimate and interval |
| "p above 0.05, so no effect" | The study may have been too small to see it |
| "Smaller p means better study" | Study B had the smaller p and the false causal story |

**What is a significant result worth?** Suppose, as an assumption, only 10% of ideas like this are true effects, with power 0.80 and $\alpha = 0.05$. Out of 1000 ideas, 100 are true and 80 come out significant. The other 900 are null and 45 come out significant. So $45/125 = 36\%$ of significant results are false. That is far from 1.6%.

**Many tests.** Suppose you test 10 separate subgroups and no effect exists in any. The chance of at least one $p < 0.05$ is

$$
1 - 0.95^{10} \approx 0.40
$$

Report every test run. For a family of claims, use a planned correction such as Holm. Treat a surprise subgroup as exploratory and test it on new students.

#### Where the ladder breaks

| Condition | What goes wrong | Response |
| --- | --- | --- |
| More drop-outs in one group, for reasons tied to score | The remaining groups are no longer comparable | Report who is missing; do not claim causation without addressing it |
| Whole classes assigned together | Students within a class are not independent | Shuffle and resample **classes** |
| Students forward reminders | The "none" group is partly treated | State it; redesign to separate groups |
| Peeking and stopping when $p < 0.05$ | False alarms exceed 5% | Fix the stopping rule or use planned thresholds |

---

### Exit Check (Production & Transfer)

Work without looking back. Write your answers before opening the keys.

> [!question] 1. Explain the cause  
> A classmate says: "The formula, bootstrap and permutation results all agree, so the causal claim is confirmed." Explain why this does not follow, and name what would be needed.

> [!check]- Answer & Why  
> All three analyse the same rows. They address how much the result could vary by chance under their assumptions. None can see how students got into the groups. If motivation drove both the choice and the score, all three faithfully report a gap that mixes motivation with any reminder effect. A causal claim needs a design that cuts the other routes, such as random assignment.

> [!question] 2. Defend, then design  
> A transit agency compares 3,000 riders who **signed up** for arrival-time text alerts with 3,000 who did not. Signers take 2.1 more rides per week (95% interval 1.8 to 2.4). Among 20 neighbourhoods tested separately, one shows $p = 0.03$ for a special effect. The manager says: "Alerts create riders, especially there."
>
> Produce, unaided:
>
> 1. The highest rung supported, and one defensible sentence.
> 2. A verdict on the neighbourhood.
> 3. One limitation with all three parts.
> 4. A plan for a new study that can test cause, including assignment, outcome, smallest effect, sample size, test and stopping rule.
> 5. The code lines for its permutation test, given lists `invited` and `rides`, plus `rng`, `split` and `gap`.

> [!check]- Answer & Why
>
> 1. **Association:** "In these records, riders who signed up took about 2.1 more rides per week than riders who did not (95% interval 1.8 to 2.4)." Frequent riders may be more likely to sign up. The narrow interval reflects precision, not freedom from that bias.
> 2. Not established. With 20 separate tests and no real effects, the chance of at least one $p < 0.05$ is $1 - 0.95^{20} \approx 0.64$. The Bonferroni threshold is $0.05/20 = 0.0025$, and 0.03 fails it. A special neighbourhood effect would also need a comparison *between* neighbourhood effects, and fresh data.
> 3. Limit: riders chose to sign up. Blocks: "alerts create rides." Would change it: a trial that randomly offers alerts.
> 4. Randomly sample riders from those not yet signed up. By shuffle, invite half. Primary outcome: rides per week over a fixed period, for **everyone** in both groups. Smallest effect worth detecting: for example, 1 ride. Choose sample size from a power simulation using past ride data. Two-sided permutation test at 0.05, with an interval. Analyse once when the period ends. Compare invited with not invited, since that is what was randomized; the claim is about the effect of **being invited**.
> 5. One correct version:
>
> 
>
```python
observed = gap(*split(invited, rides))
lab = invited[:]; hits = 0
for _ in range(10000):
    rng.shuffle(lab)
    hits += abs(gap(*split(lab, rides))) >= abs(observed)
p = (hits + 1) / 10001
```
>
> Copy the labels, shuffle the copy, recompute the same statistic, count results at least as extreme, then add one.

> [!question] 3. The verdict changes  
> The trial runs as planned, with nearly all outcomes recorded. Invited riders average 11.3 rides and others 10.9. The standard error of the difference is 0.15. Using 1.96, give the interval. Then state what you conclude against a smallest worthwhile effect of 1 ride.

> [!check]- Answer & Why  
> The difference is $0.4$, and $0.4 \pm 1.96 \times 0.15$ gives about $[0.11, 0.69]$. The randomized design supports that **invitations increased rides** among the population sampled. The whole interval is below 1, so the evidence says the average gain is smaller than the agency's worthwhile size. It is statistically detectable but not practically large enough by that standard. This does not measure the effect of actually receiving alerts, or rule out larger gains for some riders.

---

### Retention Anchors

**Core primitives**

- **Claim ladder:** description → association → causation.
- **Reach** is its own question: sampling supports it, assignment does not.
- **Limitations statement:** limit → blocked claim → evidence that would change the verdict.

**Causal edges**

- Plan before data → fewer hidden choices → error rates mean what they say.
- Random assignment → other causes differ only by chance → causal claim becomes available.
- Random sampling → sample can speak for its population.
- More data → usually narrower intervals → does **not** remove confounding.

**Boundary conditions**

- A p-value is not the probability that the null hypothesis is true.
- An interval covers chance variation under its assumptions, not every way a study can be wrong.
- Many looks, outcomes or subgroups need correction or fresh confirmation.
- Uneven drop-out, shared treatment or grouped assignment can break a simple randomized analysis.

**Final defence, in five lines:** What was planned? How did the data arise? What is the estimate and its interval? What is the highest claim the design supports? What evidence would change my answer?
