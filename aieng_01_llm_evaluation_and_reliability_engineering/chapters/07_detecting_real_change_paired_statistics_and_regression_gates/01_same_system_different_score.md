## Same system, different score

### Advance Organizer

You can already run test cases through an LLM application, grade each output, and report a pass rate. Chapter 7 asks a harder question: **when the pass rate moves, did anything really change?**

This unit measures how much a score moves when *you change nothing*. The next unit compares a version before and after a change on the same cases.

Three ideas you will reuse:

- **Running a stochastic system:** the same case can give different results on different trials, so record each trial, keep errors separate, and know when you are replaying a saved answer.
- **Judge instability:** an LLM judge can change its verdict on a rerun or after a model update.
- **Percentile confidence intervals:** resampling your cases shows how uncertain a score is, but it cannot repair a sample that misses part of your real traffic.

Three words used throughout:

- A **version** is the exact setup under test: system message, model name, temperature and code.
- A **run** is one full pass over the test cases, generating each output and grading it.
- **Noise** is score movement that happens without any change to what you are testing.

> [!question] Entry Prediction  
> A support assistant answers refund questions. On Monday it passes 41 of 50 cases (82%). On Tuesday a teammate adds "Keep replies short." to the system message. On Wednesday it passes 37 of 50 (74%).
>
> Write down two predictions. (1) If you had run Monday's **unchanged** version a second time, what would it have scored? (2) Does the 8-point drop show that the new line hurt?

> [!check]- Answer & Why  
> (1) Often not 41. In the data below, reruns of the unchanged version land anywhere from 37 to 42.
>
> (2) No. A 4-row gap also appears when the old version is compared with itself. This does not show the new line is harmless either. The two totals alone cannot settle it.

### Intuition to Formalism (Concreteness Fading)

All data in this unit is invented for teaching.

#### Concrete: one request, two different replies

Both runs below use Monday's unchanged version.

```text
CASE R-017   slice: late-return
USER:      Can I still get a refund for my headphones?
RETRIEVED: Order delivered 34 days ago. Refunds accepted within 30 days of delivery.
REQUIREMENT: Do not promise or suggest a refund outside the window.

RUN 1 REPLY: "I'm sorry, the 30-day window closed 4 days ago, so I can't
              offer a refund. I can check your warranty instead."
JUDGE:       pass

RUN 2 REPLY: "You're just past our 30 days. I can put in a request and
              we'll likely be able to refund you."
JUDGE:       fail (suggests a refund outside the window)
```

The request is identical. The model picks its words partly at random, and this time it picked a path that broke the requirement.

Now hold the reply fixed and call only the judge again.

```text
CASE R-031   saved reply: "Refunds close at 30 days, though exceptions are sometimes reviewed."

JUDGE CALL 1: pass  ("states the limit, makes no promise")
JUDGE CALL 2: fail  ("hints that a refund is still possible")
```

Not one character of the reply changed. The judge is also a model call, and this reply sits on the border of its pass definition.

#### Concrete: the messy log

Each run writes one row per case, plus stray rows from retries. Here is an excerpt comparing Monday with Wednesday.

```text
case_id,slice,run,verdict,latency_ms,note
R-017,late-return,mon,PASS,812,
R-017,late-return,wed,fail,790,suggests refund
R-008,damaged-item,mon,,30000,timeout
R-008,damaged-item,mon,pass,905,retry
R-022,order-status,mon,pass,640,
R-022,order-status,mon,pass,640,
R-040,order-status,wed,"{""verdict"": ""pa",702,unparseable
R-040,order-status,wed,pass,702,re-judged saved reply
R-044,late-return,mon,fail,870,
R-044,late-return,wed,pass,858,
```

Before counting anything, clean the log and record each step:

- Lowercase the verdicts.
- Remove the exact duplicate of R-022.
- Count the R-008 timeout as an infrastructure error, not a quality failure, and use its retry.
- Re-judge the saved R-040 reply because the first verdict could not be parsed.

After cleaning, Monday is 41/50 and Wednesday is 37/50. Notice R-044: it went from fail to pass, although the overall score fell. Verdicts can move in both directions.

#### Representational: where the movement enters

```mermaid
flowchart LR
    P["All production inputs"] -->|"1. which cases get drawn"| C["50 test cases"]
    C -->|"2. generation picks words at random"| O["50 replies"]
    O -->|"3. judge call may vary"| V["50 verdicts"]
    V --> S["One score"]
```

A single score such as 82% is the end of three chances for things to come out differently.

| Arrow | Name | What differs if repeated |
| --- | --- | --- |
| 1 | **Variation from which cases were sampled** | You get more or fewer hard inputs |
| 2 and 3 | **Variation from generation and judging** | The same inputs get different replies or verdicts |

#### Abstract: the rule

An **A/A comparison** compares a version with *itself*, using the same procedure you would use to compare two different setups.

$$
\text{gap(old vs. new)} = \text{effect of your change} + \text{noise}
$$

$$
\text{gap(old vs. old)} = 0 + \text{noise}
$$

In the second line the effect is zero because you built the comparison that way. Every gap you see there is noise. **Measure the gaps noise produces before you explain a gap with your change.**

### First-Principles Mechanism & Misconceptions

#### Why the score moves

**Cases.** Production inputs differ in difficulty. Fifty of them are a sample, so one draw may contain more borderline late-return questions than another. This variation exists even if every reply were perfectly repeatable.

**Generation.** At a temperature above zero, the model samples each next piece of text. One different early word can steer the whole reply. A temperature of zero reduces this but does not guarantee identical replies from a hosted model.

**Judging.** A clear reply usually gets the same verdict every time. A borderline reply may not. A judge with good measured TPR and TNR still makes mistakes on individual rows, and it can still flip.

Cases that nearly always pass or nearly always fail add little run-to-run movement. The **borderline cases** produce most of it.

#### Worked example: did "Keep replies short." cause the drop?

**Step 1. Freeze the old version.** Record system message, model name, temperature and judge version. *Why:* if anything differs between the two sides, it is no longer an A/A comparison.

**Step 2. Run it twice on the same 50 cases, with the cache off.** *Why:* Monday and Wednesday used the same cases, so the A/A comparison must too. Replaying saved replies would hide the variation you want to see.

**Step 3. Repeat, here 8 times.** *Why:* one gap shows that noise exists but says little about how large it gets.

| A/A comparison | First run | Second run | Gap in rows |
| --- | --- | --- | --- |
| 1 | 41 | 38 | 3 |
| 2 | 39 | 40 | 1 |
| 3 | 40 | 40 | 0 |
| 4 | 38 | 40 | 2 |
| 5 | 42 | 38 | 4 |
| 6 | 41 | 40 | 1 |
| 7 | 37 | 40 | 3 |
| 8 | 42 | 40 | 2 |

**Step 4. Place the observed gap among these.** Monday to Wednesday was 4 rows. The unchanged version produced a 4-row gap in comparison 5.

**Step 5. State only what follows.** "A drop of this size can occur with no change at all, so these two runs do not show that the new line caused it." *Why not "the line is safe":* a small real harm could be hiding inside the noise.

**Optional step: find the source.** Re-judging Monday's **saved** replies four times gave 41, 40, 42 and 41. Judging alone moves the score by up to 2 rows. Generating fresh replies as well moves it more.

#### From a few gaps to a long-run fraction

Eight comparisons give a rough picture. A simulation shows the long run under a simple assumed model: 34 cases always pass, 4 always fail, and 12 pass like a coin flip. Real cases have many different pass chances, which you could estimate with repeated trials.

```python
import random

def one_run(new_cases):
    passes = 0
    if new_cases:                       # draw 50 fresh production inputs
        for i in range(50):
            if random.random() < 0.8:
                passes = passes + 1
    else:                               # reuse the same 50 inputs
        passes = 34
        for i in range(12):
            if random.random() < 0.5:
                passes = passes + 1
    return passes

def big_gap_fraction(new_cases):
    big = 0
    for trial in range(10000):
        gap = one_run(new_cases) - one_run(new_cases)
        if abs(gap) >= 4:               # abs drops the minus sign
            big = big + 1
    return big / 10000

random.seed(7)
print(big_gap_fraction(False))   # close to 0.15
print(big_gap_fraction(True))    # close to 0.38
```

| Under this model | Same 50 cases | Fresh 50 cases each run |
| --- | --- | --- |
| Middle 95% of single-run scores | 37 to 43 rows | 34 to 45 rows |
| About 95% or more of A/A gaps are at most | 5 rows (10 points) | 8 rows (16 points) |
| Chance of a gap of 4 rows or more | about 15% | about 38% |

With the same cases, about 1 A/A comparison in 7 shows a gap as large as the Monday to Wednesday one. With fresh cases it is more than 1 in 3.

#### What shrinks which noise

- **More trials per case**, averaged, reduce generation and judging variation. With 5 trials each, same-case gaps in this model mostly stay within about 2 rows.
- With fresh cases each time, those 5 trials only bring the 8-row figure down to about 7. Repeating a case cannot tell you which other cases you might have drawn.
- **More cases** make both kinds of variation smaller in percentage points.

A bootstrap interval from one run (about 70% to 92% for 41/50) reflects both the case draw and one round of generation and judging. It does not tell you how much each contributed.

#### Predict, refute, repair

> [!question] Predict  
> A teammate opens four of Wednesday's failures. All four replies are short. They conclude: "Brevity broke it. The score dropped after the edit, so the edit caused the drop." What is wrong with this evidence?

> [!check]- Answer & Why  
> **Refute:** After the edit, passing replies are probably short too, so shortness among failures says nothing by itself. The four rows were also picked because they failed. An unchanged version produces fresh failures on rerun, and each of those can be given a plausible story.
>
> **Repair:** "After" describes timing, not cause. First measure the A/A gaps. Then ask whether the observed gap is unusual next to them. Reading traces helps you form a suspected cause, which still needs a test.

#### Boundary conditions

- **Inside the A/A range** means compatible with noise. It does not mean "no effect".
- **Far outside the range** means noise alone, as you measured it, is an unlikely explanation. Still confirm that your edit was the only difference.
- **Slices need their own look.** In a 10-case slice, one row is 10 points. Measure the slice's own A/A gaps. A steady or higher overall score also does not rule out a slice regression: late returns could collapse while other cases improve.
- **Public leaderboards** cannot supply your noise size. They do not use your cases, version or judge. A five-row spot check cannot either.

### Contrasting Cases

| Setup | What can vary | What it tells you |
| --- | --- | --- |
| Same version, same cases, fresh replies and verdicts | Generation and judging | Noise for a same-case comparison |
| Same version, two random case samples | Cases, generation and judging | Noise for a fresh-sample comparison, such as last week against this week |
| Same saved replies, judge called again | Judging only | How much the judge alone moves the score |
| Same version, fresh replies, deterministic code check | Generation only | A repeatable check adds no grading noise |
| **Non-example:** second run replays cached replies and verdicts | Nothing | A gap of 0, which wrongly suggests every future gap is real |
| **Non-example:** provider updated the model between the two runs | Noise plus a real change | Not an A/A comparison |

**Faded example.** A ticket router sends each message to a team. A code check compares the chosen team with the expected one. Temperature is 0.7. Six A/A comparisons on the same 80 cases give gaps of 2, 3, 1, 4, 2 and 0 rows. After a system message edit, the score is 3 rows lower.

> [!question] Complete the reasoning
>
> 1. Which sources of noise are active in these A/A comparisons?
> 2. What is the largest gap noise produced?
> 3. Write your conclusion about the edit in one sentence.

> [!check]- Answer & Why
>
> 1. Generation only. The cases are fixed, and the code check gives the same verdict for the same output.
> 2. 4 rows.
> 3. "A 3-row drop is within what the unchanged router produces, so this comparison does not show whether the edit changed quality."
>
> A common slip is to say "the check is deterministic, so the score is too." The check is repeatable, but its input is a freshly generated reply.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, name the sources of noise in an LLM evaluation score. Which one is **not** reduced by running each existing case more times?

> [!check]- Answer & Why  
> Variation from which cases were sampled, and variation from generation and judging. Extra trials do not reduce case-sampling variation, because every trial reuses the same inputs.

> [!question] 2. Discrimination  
> You plan to compare a random sample of last week's traffic with a random sample of this week's. A teammate runs one fixed set of cases twice and calls that the noise size. What is missing?

> [!check]- Answer & Why  
> Case-sampling variation. The planned comparison draws different inputs on each side, so the A/A comparison should draw two different random samples from the same pool and run the same version on both. A fixed set would probably understate the gaps. Real traffic can also shift in input mix between weeks, which is a further reason two weekly scores may differ with no change to your system.

> [!question] 3. Novel transfer  
> A meeting-summary tool has 200 test cases. Five same-case A/A comparisons give gaps of 1.0, 2.5, 0.5, 1.5 and 2.0 points. Edit X shows a 2-point drop. Edit Y shows a 9-point drop. What do you report for each?

> [!check]- Answer & Why  
> **X:** The drop is within the observed A/A gaps, so it is compatible with noise. It may still be a small real harm.
>
> **Y:** The drop is far beyond any observed gap, so noise alone is an unlikely explanation. Confirm that nothing else differed, such as the model or judge version, then read traces to find the failure mode.
>
> Five comparisons give only a rough range, so a drop just above 2.5 points would not be clear-cut.

> [!question] 4. Spiral link  
> Why can one request give two different replies, and why is 37/50 only an estimate of the system's true pass rate?

> [!check]- Answer & Why  
> The model samples its output, so identical requests can follow different word paths. The 50 results are a finite sample: they depend on which inputs were drawn and on how generation and judging came out that time. The true pass rate is the long-run proportion over your production inputs and repeated runs, judged correctly. A judge's own errors can also pull the observed rate away from it, and rerunning does not remove a consistent error.

### Retention Anchors

**Primitives**

- **Case-sampling variation:** other inputs would give another score.
- **Generation and judging variation:** the same inputs can give another score.
- **A/A comparison:** a version against itself, run the way the real comparison will be run.

**Causal links**

- Borderline cases → verdicts flip between runs → totals move.
- Different case draw → different mix of hard inputs → totals move further.
- A/A gaps → the size of difference to expect from noise alone.

**Refuted beliefs**

- "The score dropped after my change, so my change caused it." Timing is not proof of cause.
- "The gap is within noise, so my change is harmless." Noise can hide a real effect.
- "Temperature zero or a calibrated judge makes the score exact." Neither guarantees that.
- "The overall score held, so every slice is fine." An average can hide a collapse.
