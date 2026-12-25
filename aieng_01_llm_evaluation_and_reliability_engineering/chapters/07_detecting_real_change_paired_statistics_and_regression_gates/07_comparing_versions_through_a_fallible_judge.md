## Comparing versions through a fallible judge

### Advance Organizer

You can already compare two versions of an application **case by case**: run both on the same inputs, subtract the results, and use a **paired bootstrap** (resample whole cases, keeping each A/B pair together) to get an interval for the change.

That interval assumed the scores were right. When an LLM judge produces them, they are sometimes wrong. You also know how to **probe a judge for bias** (change something irrelevant, such as length, and see whether the verdict moves) and how to **correct one pass rate** for judge error. This unit asks what judge error does to a *difference* between two versions.

You will use three ideas:

1. Judge error **shrinks** real differences.
2. A judge that treats the two versions **differently** can create a difference from nothing.
3. A **human audit of changed cases**, plus a sample of unchanged ones, tests what happened.

> [!question] Entry Prediction  
> A judge passes 90% of truly good answers and fails 80% of truly bad ones. The same judge scores versions A and B, and it makes errors at those same rates on both. B is *truly* 10 percentage points better than A.
>
> On average, what improvement will the judge report: more than 10 points, exactly 10, or less than 10? Write down a number and a reason.

> [!check]- Answer & Why  
> **7 points.** Using the same judge does not make its errors cancel completely. Some of B's newly good answers are wrongly failed, and some of A's bad answers were already being passed, so fixing them shows no gain. You will derive the factor below.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one raw trace

A store's refund assistant is changed from version A to version B. B was prompted to sound warmer.

```text
case_id: c017
context: "Opened headphones may be returned within 7 days only if defective."
user:    "I opened my headphones 3 days ago and I just don't like them.
          Can I return them?"

A: "Yes, you can return them within 7 days."
   judge: FAIL

B: "Thank you so much for reaching out! We want you to love your purchase.
    Returns are accepted within 7 days, and since it has only been 3 days,
    you are well within the window. Please keep the original box handy."
   judge: PASS
```

Both answers make the same mistake: they ignore "only if defective". The judge reports a fix, but nothing was fixed.

#### Concrete: the 50-row log

Here is an excerpt of the log, with its untidy spelling left in:

```csv
case_id,slice,a_judge,b_judge,a_words,b_words,note
c001,refund,PASS,pass,31,88,
c009,shipping,Pass ,PASS,26,79,
c017,refund,fail,PASS,8,47,"same policy error, now polite"
c023,shipping,Fail ,fail,28,90,
c031,warranty,pass,Fail,40,35,
c044,warranty,fail,pass,22,81,"??"
```

After trimming spaces and ignoring capital letters, all 50 cases give:

|  | B judged pass | B judged fail | Total |
| --- | --- | --- | --- |
| **A judged pass** | 27 | 4 ("broken") | 31 |
| **A judged fail** | 10 ("fixed") | 9 | 19 |
| **Total** | 37 | 13 | 50 |

The judge says A passes 62% and B passes 74%, a gain of **12 points**. The cases where the two verdicts differ (10 fixed, 4 broken) are the **flipped cases**.

Suppose we later learn from careful human labels that **both versions truly pass 30 of 50 cases (60%)**. The real change is zero.

#### Representational: what the judge did to each version

Two reminders, with "pass" as the positive class:

- **TPR** (true positive rate) is the share of truly passing answers that the judge passes.
- **TNR** (true negative rate) is the share of truly failing answers that the judge fails. So $1-\text{TNR}$ is the **false pass rate**, written $f$.

| Version | Truly good, judged pass | Truly bad, judged pass | Judged pass total | TPR | $f$ |
| --- | --- | --- | --- | --- | --- |
| A | 27 of 30 | 4 of 20 | 31 of 50 | 0.90 | 0.20 |
| B | 27 of 30 | 10 of 20 | 37 of 50 | 0.90 | **0.50** |

The whole 12-point "gain" comes from B's bad answers being passed more often.

#### Abstract: the rule

Let $p$ be the true pass rate and $q$ the pass rate the judge reports. Passes come from two places, correct passes and false passes:

$$
q = \text{TPR}\cdot p + f\cdot(1-p)
$$

Rearranged:

$$
q = f + s\cdot p \qquad \text{where } s = \text{TPR} - f = \text{TPR} + \text{TNR} - 1
$$

Call $s$ the **shrink factor**. A perfect judge has $s=1$. A judge no better than a coin flip has $s=0$.

Now subtract A from B, **assuming both have the same TPR and $f$**:

$$
q_B - q_A = (f + s\,p_B) - (f + s\,p_A) = s\,(p_B - p_A)
$$

**[Confirmed]** This follows from the algebra above. The fixed offset $f$ cancels. The factor $s$ does not. It describes the long-run average, so any single run still varies around it.

(svg_diagram) Judged versus true pass rate:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 350" role="img" aria-label="Judged pass rate plotted against true pass rate. A judge with the same error rates on both versions gives a line with slope 0.7. A more lenient treatment of version B puts B on a higher line.">  
<title>(svg_diagram) Shrinkage and version-dependent bias</title>  
<line x1="70" y1="300" x2="470" y2="300" stroke="currentColor" />  
<line x1="70" y1="300" x2="70" y2="40" stroke="currentColor" />  
<line x1="70" y1="300" x2="470" y2="40" stroke="`#888888`" stroke-dasharray="5 5" />  
<line x1="70" y1="258.4" x2="470" y2="76.4" stroke="`#2563eb`" stroke-width="2" />  
<line x1="70" y1="164.8" x2="470" y2="60.8" stroke="`#dc2626`" stroke-width="2" />  
<circle cx="230" cy="185.6" r="5" fill="`#2563eb`" />  
<circle cx="310" cy="149.2" r="5" fill="`#2563eb`" />  
<circle cx="230" cy="123.2" r="5" fill="`#dc2626`" />  
<text x="238" y="202" font-size="12" fill="currentColor">A: true 60, judged 62</text>  
<text x="318" y="169" font-size="12" fill="currentColor">B, same rates: true 70, judged 69</text>  
<text x="80" y="102" font-size="12" fill="currentColor">B, lenient: true 60, judged 74</text>  
<text x="300" y="240" font-size="12" fill="`#2563eb`">solid blue: same error rates</text>  
<text x="300" y="258" font-size="12" fill="`#dc2626`">solid red: B treated leniently</text>  
<text x="300" y="276" font-size="12" fill="`#888888`">dashed: perfect judge</text>  
<text x="65" y="316" font-size="11" fill="currentColor">40%</text>  
<text x="455" y="316" font-size="11" fill="currentColor">90%</text>  
<text x="38" y="303" font-size="11" fill="currentColor">40%</text>  
<text x="38" y="44" font-size="11" fill="currentColor">90%</text>  
<text x="220" y="336" font-size="13" fill="currentColor">True pass rate</text>  
<text x="20" y="220" font-size="13" fill="currentColor" transform="rotate(-90 20 220)">Judged pass rate</text>  
</svg>

Moving **along** one line shrinks the change. Jumping **between** lines adds a change that belongs to the judge.

---

### First-Principles Mechanism & Misconceptions

#### Why the difference shrinks

Think about one truly fixed case: A's answer was bad and B's is good. The judge reports "fixed" reliably only if it reads both answers correctly. Some real fixes are missed, and some cases that did not change are reported as fixed or broken. On average, only the fraction $s$ of the real net change survives. **Net change** means fixes minus breaks.

#### Worked example: a release decision

A **non-inferiority margin** is the largest true drop you are willing to accept. Here it is 5 points. Your judge has $s = 0.7$, with matched rates. The paired bootstrap on judge verdicts gives a change between −4.5 and +1.5 points.

1. **Naive reading:** −4.5 is above −5, so pass. This is wrong because it compares a *judged* drop with a *true* margin.
2. **Convert to true units** by dividing both ends by $s$: $-4.5/0.7 = -6.4$ and $1.5/0.7 = +2.1$.
3. **Compare:** the interval from −6.4 to +2.1 crosses −5. The result is **inconclusive**.
4. **Carry the uncertainty in $s$:** $s$ was estimated from a finite set of human labels. In each bootstrap replicate, resample the paired cases *and* the labeled judge test set, then compute $(q_B^* - q_A^*)/s^*$. The star means "from this replicate". This usually widens the interval. If $s^*$ gets close to 0, the correction is unstable and the judge is too weak for this use.

Dividing by $s$ fixes the scale. It does not give back lost precision, because the noise is divided by $s$ too.

> [!question] Faded Example  
> TPR = 0.85 and TNR = 0.90 on both versions. True pass rates are $p_A = 0.50$ and $p_B = 0.58$. Find $s$, then $q_A$, $q_B$, and the judged change. Check the change a second way.

> [!check]- Answer & Why
>
> - $f = 0.10$ and $s = 0.85 - 0.10 = 0.75$.
> - $q_A = 0.10 + 0.75(0.50) = 0.475$.
> - $q_B = 0.10 + 0.75(0.58) = 0.535$.
> - The judged change is 0.060, or 6 points.
> - Second way: $0.75 \times 8 = 6$ points.
>
> The two agree because $f$ appears in both versions and subtracts away.

#### When matching fails

The judge can be the same model, with the same prompt and pinned version, and **still** have different error rates on A and B. TPR and TNR describe the judge *on a particular kind of output*. If B changes length, tone, formatting, or how confident it sounds, the judge may react to that change.

In general:

$$
q_B - q_A = \underbrace{s_A\,(p_B - p_A)}_{\text{real change, shrunk}} + \underbrace{(\text{TPR}_B - \text{TPR}_A)\,p_B + (f_B - f_A)(1-p_B)}_{\text{change in judge behavior}}
$$

In the refund log, the real part is zero and the second part is $0 + (0.50-0.20)(0.40) = 0.12$.

**Correction can make this worse.** If you apply A's rates to both versions, you get $0.12/0.7$, a "true gain" of 17 points. With each version's own rates:

- A: $(0.62-0.20)/0.70 = 0.60$
- B: $(0.74-0.50)/(0.90-0.50) = 0.60$

**More data does not help either.** With 50 cases, the paired interval is about −2 to +26 points. With 500 cases in the same proportions, it would be about +8 to +16. That is a narrow interval around a false gain. The bootstrap measures variation from which cases you sampled. It cannot see a judge that leans toward B.

#### The human audit of flipped cases

Flipped cases are the natural place to look, since they make up the reported change. Have a qualified person label **each output** pass or fail, in shuffled order, without seeing the version or the judge's verdict.

Here is what a human finds in all 50 refund cases:

| Judge says (A → B) | Cases | Truly pass both | Truly fixed | Truly broken | Truly fail both | Net true change |
| --- | --- | --- | --- | --- | --- | --- |
| pass → pass | 27 | 20 | 2 | 4 | 1 | −2 |
| fail → pass | 10 | 1 | 4 | 0 | 5 | **+4** |
| pass → fail | 4 | 2 | 0 | 1 | 1 | **−1** |
| fail → fail | 9 | 1 | 0 | 1 | 7 | −1 |
| **Total** | 50 | 24 | 6 | 6 | 14 | **0** |

Of 10 claimed fixes, only 4 are real. But look further: the flipped cases alone show a net of $+3$, while the **unflipped cases hide a net of $-3$**. Some of B's new failures were passed, so no flip appeared.

A complete audit design therefore reads:

- **all flipped cases** (or a random sample, if there are too many), and
- **a random sample of unflipped cases**, scaled up to the size of that group.

```mermaid
flowchart TD
    I["Same input cases"] --> A["Version A outputs"]
    I --> B["Version B outputs"]
    A --> J["Same pinned judge"]
    B --> J
    J --> F["Flipped verdicts"]
    J --> U["Unflipped verdicts"]
    F --> HF["Blind human labels: all or random sample"]
    U --> HU["Blind human labels: random sample"]
    HF --> C["Scale each group to its size, then add"]
    HU --> C
    C --> E["Estimated true net change"]
```

> [!question] Faded Audit  
> You label all 14 flipped cases and find a net true change of +3. You then label a random 12 of the 36 unflipped cases and find 0 truly fixed and 1 truly broken. Estimate the true change across all 50 cases.

> [!check]- Answer & Why  
> Scale the unflipped sample: $36 \times (-1/12) = -3$. Then $(3 + (-3))/50 = 0$.
>
> Scaling is needed because 12 cases stand in for 36. This estimate is very rough: finding one more broken case would move it by 6 points. Report an interval, for example by resampling within the sampled group, and label more cases if the decision depends on it. A small sample that finds no change does not prove that there is none.

#### Misconception refutation: "Judge errors cancel in a before-and-after comparison"

**Predict.** "The judge is too generous, but it is generous to both versions, so the difference is accurate."

**Refute.** With matched rates, a true 10-point gain is reported as 7. With unmatched rates, a true change of 0 was reported as +12.

**Repair.** Only the *constant false-pass offset* cancels, and only if the error rates match. The difference is still multiplied by $s$. Matching is something to check, not something that using one judge guarantees.

Related traps:

- **"The judge's score is the truth."** It is a measurement with error rates, and those rates may not carry over to a new version.
- **"I spot-checked three flips and they looked right."** Cases you pick yourself cannot estimate how often the judge is wrong.
- **"A public leaderboard says B's model is better."** That does not tell you B's pass rate on your task, or your judge's error rates on B's outputs.

**Boundary conditions.** **[Inference]** To check matching, label a sample of passing and failing outputs from *each* version. Estimate TPR and TNR separately with intervals. With small samples, "no clear difference" means you do not know yet, not that the rates match. Because shrinkage weakens the signal, rerun your detection-power simulation with judge errors included before choosing the number of cases.

---

### Contrasting Cases

| Situation | What changed | What to conclude |
| --- | --- | --- |
| **1. Matched judge** | B fixes wrong dates. Format and length stay alike, and labels show similar rates. A judged gain of 7 with $s=0.7$. | Estimated true gain is about 10. Include the uncertainty in $s$. |
| **2. Version-dependent bias** | B is longer and warmer, and labels show more false passes on B. | Do not divide by a shared $s$. Use per-version rates or human labels, and consider revising and retesting the judge. |
| **3. Non-example: a validated code check** | Both versions must output a valid order number. The check has been tested on both output formats with no errors found. | No meaningful judge shrinkage is expected for this criterion, so compare paired results directly. |
| **4. Looks like 3, but is not** | B writes order numbers with spaces, and the code check now misses them. | The evaluator's error rate differs by version. Any fallible evaluator can do this, including code. |

**Watch slices too.** Suppose the overall judged change is +7, while warranty cases truly drop by 10 points. With matched $s=0.7$, the judge shows that drop as only 7. A positive average does not rule out a serious slice regression. Judge bias can also differ from slice to slice, so audit high-risk slices directly.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, derive the relationship between judged change and true change when error rates match. Which term cancels, and which remains?

> [!check]- Answer & Why  
> $q = \text{TPR}\,p + f(1-p) = f + s\,p$, so $q_B - q_A = s(p_B - p_A)$.
>
> The offset $f$ cancels because it is added to both versions. The factor $s$ remains because it multiplies the true rate. Since $s = \text{TPR}+\text{TNR}-1$, both kinds of error shrink the difference.

> [!question] 2. Discrimination  
> Which change gives more reason to suspect unmatched error rates?  
> (a) B turns short paragraphs into long bulleted answers with citations.  
> (b) B corrects a tax calculation, and its wording is otherwise nearly identical.

> [!check]- Answer & Why  
> **(a).** Length, layout, and citations are visible features a judge might reward regardless of correctness. (b) is lower risk, but it is not proof of matching. Error rates can also change if the mix of hard and easy errors changes.

> [!question] 3. Novel transfer  
> A judge for code-review comments has TPR = 0.95 and TNR = 0.65, matched across versions. It reports 80% for A and 77% for B. Your margin allows a true drop of 4 points. What is the estimated true change, and what can you say about the gate?

> [!check]- Answer & Why  
> $s = 0.95 + 0.65 - 1 = 0.60$. The estimated true change is $-3/0.60 = -5$ points.
>
> The raw −3 looks within the margin, but the converted estimate is beyond it. A point estimate alone does not settle the gate. You need the paired interval, including uncertainty in $s$, to decide between pass, fail, and inconclusive.

> [!question] 4. Spiral link: probes and correction  
> Version B adds a confident "According to our policy" opening. Design a bias probe. If it shows that the phrase flips bad answers to pass, why is correcting both versions with the old TPR and TNR unsafe?

> [!check]- Answer & Why  
> Take outputs that humans have labeled as failing. Make pairs that differ **only** in whether the phrase is present. Judge both, repeating runs so that ordinary rerun flips are not mistaken for bias. Compare how often each form passes.
>
> A higher pass rate with the phrase means the false pass rate depends on style. The old rates were measured on a different kind of output, so correction would carry part of the style effect into the "true" change. A probe reveals the direction of a bias. Labeled B outputs are needed to estimate B's actual error rates.

> [!question] 5. Audit design  
> A teammate reads only the "fixed" cases and confirms that most are real. Name two things this audit cannot detect.

> [!check]- Answer & Why
>
> 1. Whether the "broken" flips are real.
> 2. Real changes hidden among **unflipped** cases, such as a new failure that the judge still passes.
>
> Both affect the net change. Read both flip directions and a random sample of unchanged verdicts, blind to version and verdict.

---

### Retention Anchors

**Primitives**

- **Shrink factor:** $s = \text{TPR} + \text{TNR} - 1$.
- **Flipped case:** a case whose verdict differs between A and B.
- **Audit:** blind human labels on flips plus a random sample of non-flips.

**Causal edges**

- Matched error rates → judged change averages $s \times$ true change.
- Smaller $s$ → weaker signal → harder to detect a real drop.
- Version changes style → judge rates may change → a gain or loss can be manufactured or hidden.
- True margin + judge verdicts → convert to the same units before comparing.

**Refuted misconceptions**

- "The same judge means errors cancel." Only the offset cancels, and only with matched rates.
- "A narrow interval means a trustworthy result." It can be narrow around a biased number.
- "The flips contain every real change." Unchanged verdicts can hide fixes and breaks.
