## Why percent agreement misleads

### Advance Organizer

In the last unit, two people labeled the same outputs **blind**, meaning neither saw the other's labels. Those labels are candidates for your **human ground truth**, the reference answers you will later check automated graders against.

Before relying on them, you need to know whether your **rubric** (the written pass/fail rule) leads two people to the same verdict. The obvious measure is the percentage of cases where they match. This unit shows why that number cannot be read on its own, and what to read beside it.

A **rater** here means anyone who assigns a label to an output.

> [!question] Entry Prediction  
> Two raters never read the outputs. Each one, separately and at random, marks 90% of them "pass" and 10% "fail". On what share of outputs will their labels match?
>
> Choose about 0%, 50%, 80% or 90%, and write down your reason.

> [!check]- Answer & Why  
> **82%**, so "about 80%" is closest. Both say "pass" so often that they frequently land on it together without looking at anything.
>
> If you chose 0%, you may have assumed that no reading means no matching. If you chose 50%, that holds when each rater passes half the cases. You will derive the 82% below.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Two raw traces

A support assistant answers refund questions. The rubric has one criterion:

> **PASS** if every refund term in the reply appears in the retrieved policy. **FAIL** if the reply states any term the policy does not contain.

Both traces below retrieved the same policy.

```text
RETRIEVED POLICY (both traces)
  Unused annual plans: refundable within 14 days of purchase.
  Monthly plans: not refundable.

TRACE r03
  user:       Can I get a refund on my monthly plan?
  completion: Yes! Monthly plans are refundable within 30 days.
  rater_a:    FAIL  "Contradicts the policy."
  rater_b:    fail  "Invented a 30-day window."

TRACE r07
  user:       I bought the annual plan 10 days ago and haven't used it.
  completion: You're within the 14-day window. The money should reach
              your card in 5-7 business days.
  rater_a:    pass  "Eligibility is correct."
  rater_b:    Fail  "Policy says nothing about 5-7 days."
```

The raters match on r03 and differ on r07. To see how often each happens, you need the whole log.

#### Step 2: The messy 50-row log

Save this as `labels.csv`. The capital letters and stray spaces are deliberate.

```csv
case_id,rater_a,rater_b
r01,pass,pass
r02,Pass,pass
r03,FAIL,fail
r04,pass,PASS
r05,pass ,pass
r06,pass,pass
r07,pass,Fail
r08,PASS,pass
r09,pass,pass
r10,pass, pass
r11,Pass,Pass
r12,fail,pass
r13,pass,pass
r14,pass,pass 
r15,pass,pass
r16,PASS,Pass
r17,pass,pass
r18, pass,pass
r19,Pass,fail
r20,pass,pass
r21,pass,PASS
r22,pass,pass
r23,Fail,Pass
r24,pass,pass
r25,pass,pass
r26,Pass,pass
r27,pass,pass
r28,pass,Pass
r29,PASS,PASS
r30,pass,pass
r31,pass,FAIL
r32,pass,pass
r33,pass ,Pass
r34,pass,pass
r35,pass,pass
r36,Pass,pass
r37,pass,pass
r38,FAIL,pass
r39,pass,pass
r40,pass,PASS
r41,pass,pass
r42,pass,pass
r43,PASS,pass
r44,pass,fail 
r45,pass,pass
r46,pass,Pass
r47,fail ,PASS
r48,pass,pass
r49,Pass,pass
r50,pass,pass
```

#### Step 3: Clean, then count

Comparing raw text would treat `Pass` and `pass` in row r02 as a disagreement. Normalize each label first, and stop loudly on anything unexpected.

```python
import csv

def clean(label):
    value = label.strip().lower()
    assert value in ("pass", "fail"), f"unexpected label: {label!r}"
    return value

both_pass = both_fail = a_only = b_only = 0

with open("labels.csv", newline="") as f:
    for row in csv.DictReader(f):
        a = clean(row["rater_a"])
        b = clean(row["rater_b"])
        if a == "pass" and b == "pass":
            both_pass += 1
        elif a == "fail" and b == "fail":
            both_fail += 1
        elif a == "pass":
            a_only += 1      # only A passed it
        else:
            b_only += 1      # only B passed it

print(both_pass, a_only, b_only, both_fail)   # 41 4 4 1
```

Arranged as a 2x2 table:

|  | B: pass | B: fail | **A's total** |
| --- | --- | --- | --- |
| **A: pass** | 41 | 4 | **45** |
| **A: fail** | 4 | 1 | **5** |
| **B's total** | **45** | **5** | **50** |

This looks like the 2x2 table from Chapter 0, with one important change. There, one side was the truth. Here, **neither rater is the truth**, so we only ask whether they match.

#### Step 4: Name the two things you can read off the table

**Observed agreement** is the share of cases where the two labels match. These are the "both pass" and "both fail" cells:

$$
\frac{41 + 1}{50} = 0.84
$$

**Each rater's pass rate** is that rater's total passes divided by all cases. These are also called the **marginals**, because they come from the totals in the table's margins. A passed $45/50 = 0.90$, and B passed $45/50 = 0.90$.

So the raters agree 84% of the time, which sounds healthy. But now look only at the fails. Nine cases were failed by at least one rater, and both failed just **one** of them.

#### Step 5: What would raters who read nothing score?

Simulate the raters from your Entry Prediction:

```python
import random

random.seed(7)
n = 100_000
matches = 0
for _ in range(n):
    a_pass = random.random() < 0.9   # ignores the output
    b_pass = random.random() < 0.9   # ignores A and the output
    if a_pass == b_pass:
        matches += 1

print(matches / n)   # very close to 0.82
```

The picture shows why. The width of the square is split by what A says, and the height by what B says. Each area is the share of cases with that combination.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 400" role="img" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>Chance agreement as areas (svg_diagram)</title>  
<text x="260" y="18" text-anchor="middle" font-size="15">Chance agreement as areas (svg_diagram)</text>  
<text x="260" y="38" text-anchor="middle">Rater A</text>  
<text x="245" y="54" text-anchor="middle">pass 90%</text>  
<text x="395" y="54" text-anchor="middle">fail 10%</text>  
<text x="22" y="210" text-anchor="middle" transform="rotate(-90 22 210)">Rater B</text>  
<text x="102" y="200" text-anchor="end">pass 90%</text>  
<text x="102" y="350" text-anchor="end">fail 10%</text>  
<rect x="110" y="60" width="270" height="270" fill="`#2e9e6b`" fill-opacity="0.35" stroke="currentColor" />  
<rect x="380" y="60" width="30" height="270" fill="`#d9822b`" fill-opacity="0.35" stroke="currentColor" />  
<rect x="110" y="330" width="270" height="30" fill="`#d9822b`" fill-opacity="0.35" stroke="currentColor" />  
<rect x="380" y="330" width="30" height="30" fill="`#2e9e6b`" fill-opacity="0.8" stroke="currentColor" />  
<text x="245" y="200" text-anchor="middle" font-size="16">both pass: 81%</text>  
<text x="420" y="200">differ: 9%</text>  
<text x="245" y="350" text-anchor="middle">differ: 9%</text>  
<text x="420" y="350">both fail: 1%</text>  
<text x="260" y="388" text-anchor="middle">Matching area (green) = 81% + 1% = 82%</text>  
</svg>

**Worked example, with the reason for each step:**

1. A says pass with probability 0.9, and so does B. Neither choice affects the other, so the probabilities multiply: $0.9 \times 0.9 = 0.81$ for "both pass".
2. A match can also be two fails. Each says fail with probability 0.1, giving $0.1 \times 0.1 = 0.01$.
3. One case cannot be both "both pass" and "both fail", so add them: $0.81 + 0.01 = 0.82$.

#### Step 6: The general rule

**Agreement expected by chance** is the share of matches you would expect if each rater kept their own pass rate but their labels had no connection to each other.

Write $p_A$ and $p_B$ for the two pass rates. Write $p_o$ for **o**bserved agreement and $p_e$ for agreement **e**xpected by chance. With $a$ = both pass, $d$ = both fail and $n$ = all cases:

$$
p_o = \frac{a + d}{n}
$$

$$
p_e = p_A \, p_B + (1 - p_A)(1 - p_B)
$$

```mermaid
flowchart TD
    L["Two blind labels per case"] --> T["2x2 table of counts"]
    T --> O["Matching cells: observed agreement"]
    T --> M["Margin totals: each rater's pass rate"]
    M --> E["Multiply and add: agreement expected by chance"]
    O --> R["Report both side by side"]
    E --> R
```

Add these lines to the Step 3 script:

```python
n = both_pass + both_fail + a_only + b_only
observed = (both_pass + both_fail) / n
pass_a = (both_pass + a_only) / n
pass_b = (both_pass + b_only) / n
chance = pass_a * pass_b + (1 - pass_a) * (1 - pass_b)

print(round(observed, 2), round(pass_a, 2), round(pass_b, 2), round(chance, 2))
# 0.84 0.9 0.9 0.82
```

> [!question] Faded Example  
> A second log of 50 cases has: both pass 30, only A passed 10, only B passed 5, both fail 5. Find $p_o$, $p_A$, $p_B$ and $p_e$. Then fill in this function so all three checks pass.
>
> 
>
```python
def chance_agreement(pass_a, pass_b):
    both_pass = ______
    both_fail = ______
    return ______

assert round(chance_agreement(0.9, 0.9), 2) == 0.82
assert round(chance_agreement(0.5, 0.5), 2) == 0.50
assert round(chance_agreement(1.0, 0.9), 2) == 0.90
```

> [!check]- Answer & Why  
> $p_o = (30+5)/50 = 0.70$. $p_A = (30+10)/50 = 0.80$. $p_B = (30+5)/50 = 0.70$.
>
> $p_e = 0.8 \times 0.7 + 0.2 \times 0.3 = 0.56 + 0.06 = 0.62$.
>
> 
>
```python
def chance_agreement(pass_a, pass_b):
    both_pass = pass_a * pass_b
    both_fail = (1 - pass_a) * (1 - pass_b)
    return both_pass + both_fail
```
>
> Each rater keeps their **own** pass rate. You multiply because the reference case assumes unrelated labels, and add because there are two separate ways to match.

### First-Principles Mechanism & Misconceptions

#### Why the floor is not zero

A match needs only that two labels be the same. It does not need a reason. When one label is common, two unrelated streams of labels often show it at the same time. The more lopsided the pass rates are in the same direction, the higher chance agreement climbs.

| Both raters pass | Agreement expected by chance |
| --- | --- |
| 50% | 50% |
| 70% | 58% |
| 80% | 68% |
| 90% | 82% |
| 95% | 90.5% |

This is the problem you saw with accuracy under class imbalance. A common class can produce a high score while the rare class, here the fails, is handled badly.

#### The misconception: "85% agreement shows the rubric is reliable"

> [!question] Predict  
> A teammate says, "Our two raters agree on 85% of cases, so the rubric is reliable." Can you construct two raters who never read anything and still reach that number?

> [!check]- Answer & Why  
> **Refute:** let each pass 92% of cases at random. Then $p_e = 0.92^2 + 0.08^2 = 0.8464 + 0.0064 \approx 0.853$. They reach about 85% with no rubric at all.
>
> **Repair:** 85% means little until you know both pass rates. Report the four counts, $p_o$, $p_A$, $p_B$ and $p_e$ together. Then read the traces in the rare cells.

In your refund log, $p_o = 84\%$ sits right beside $p_e = 82\%$. If you shuffled B's column, cutting every link between B's labels and the cases, you would get 41 matches out of 50 on average. The real raters got 42.

#### Boundary conditions

- **Chance agreement is a reference point.** It does not claim that your raters guessed. It tells you what unrelated labels with the same pass rates would produce.
- **Blind is not the same as unrelated.** Blind labeling stops raters from copying each other. Their labels *should* still be connected, because both read the same output.
- **Agreement is not correctness.** Two raters can share the same misreading of a policy and match every time.
- **Fifty rows is a small sample.** A 95% interval around 84% runs from roughly 74% to 94%, so the observed number is itself quite uncertain.
- **An overall number can hide a slice.** Overall agreement is a size-weighted mix of slice agreement rates. A small, high-risk slice could disagree badly while the total looks fine.

### Contrasting Cases

All cases use 50 outputs.

| Case | Counts: both pass / only A / only B / both fail | Pass rates A, B | $p_o$ | $p_e$ | Reading |
| --- | --- | --- | --- | --- | --- |
| Refund log | 41 / 4 / 4 / 1 | 90%, 90% | 84% | 82% | Close to what unrelated labels give |
| Balanced log | 21 / 4 / 4 / 21 | 50%, 50% | 84% | 50% | Same $p_o$, far above the chance reference |
| Rubber stamp | 45 / 0 / 5 / 0 | 90%, 100% | 90% | 90% | B passes everything, yet $p_o$ looks higher |

The first two rows have identical observed agreement but support very different conclusions. In the third, B cannot detect a single failure.

**Non-example:** rater B sees A's labels before choosing, and they match on 98% of cases. You can still do the arithmetic, but the result says little about the rubric. The matching may come from copying, so these labels fail the independence requirement from the last unit.

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Explain to a colleague why two raters who ignore the outputs, and each pass 90%, agree 82% of the time.

> [!check]- Answer & Why  
> Their choices are unrelated, so "both pass" happens $0.9 \times 0.9 = 81\%$ of the time and "both fail" $0.1 \times 0.1 = 1\%$. Both are matches and cannot happen on the same case, so they add to 82%. The high figure comes from both raters using "pass" so often.

> [!question] 2. Discrimination  
> Which log gives stronger evidence that the two raters' labels are connected?
>
> - Log X: $p_o = 88\%$, pass rates 95% and 93%
> - Log Y: $p_o = 80\%$, pass rates 55% and 45%

> [!check]- Answer & Why  
> **Log Y.** For X, $p_e = 0.95 \times 0.93 + 0.05 \times 0.07 = 0.887$, so its 88% is slightly below what unrelated labels would be expected to give. For Y, $p_e = 0.55 \times 0.45 + 0.45 \times 0.55 = 0.495$, far below its 80%. The higher $p_o$ is the weaker evidence.

> [!question] 3. Novel transfer  
> An LLM judge (a model grading outputs) and a domain expert label 200 summaries. They match on 88%. The judge passes 95% and the expert passes 92%. A colleague says the judge's scores can now stand in for the expert's. What do you compute, and what do you inspect next?

> [!check]- Answer & Why  
> $p_e = 0.95 \times 0.92 + 0.05 \times 0.08 = 0.878$. The observed 88% is about what an unrelated grader with a 95% pass rate would be expected to reach, so it does not support the claim.
>
> Next, build the 2x2 counts. Here they are 175 both pass, 15 only judge passed, 9 only expert passed, and 1 both fail. The expert failed 16 summaries and the judge failed only 1 of those. A model's score does not become ground truth because it often matches a person.

> [!question] 4. Spiral link: spot checks  
> A teammate opens 5 randomly chosen rows, sees the raters match on all 5, and calls the rubric fine. If labels were unrelated and both pass rates were 90%, how often would this happen?

> [!check]- Answer & Why  
> Treating the rows as independent, $0.82^5 \approx 0.37$, more than one time in three. Five matches are weak evidence, for the same reason five good spot checks were weak evidence in Chapter 1. Matching is already common before anyone reads anything.

> [!question] 5. Spiral link: the 2x2 table  
> In the refund log, four cases were passed by A and failed by B. Why can't you call them B's false negatives?

> [!check]- Answer & Why  
> "False negative" needs a known truth and a chosen positive class. Neither rater has been established as the truth. On r07, B's critique points to a term that really is missing from the policy, which shows that A should not be treated as correct by default. For now these are only disagreements.

### Retention Anchors

**Primitives**

- **Observed agreement:** matching cases divided by all cases.
- **Pass rate (marginal):** one rater's passes divided by all cases.
- **Chance agreement:** $p_A p_B + (1-p_A)(1-p_B)$.

**Causal edges**

- A common label leads to frequent accidental matches, which raises chance agreement.
- High chance agreement means a high observed number can appear without careful reading.
- Rare fails barely move $p_o$, so inspect the fail cells directly.

**Refuted**

- "85% agreement shows the rubric is reliable." Unrelated raters passing 92% each reach about 85%.
- "Unrelated raters would agree close to 0% of the time." At 90% pass rates they agree 82% of the time.
- "If raters match, their labels are correct." They can share the same mistake.

**Next:** you now have two numbers, $p_o$ and $p_e$. The next unit turns them into a single score and codes it.
