## Frequency Trees: Deriving Bayes by Counting

### Advance Organizer

**Goal.** Given a test, alarm or study result that says "yes", work out how often that "yes" is right. You will build the picture from head counts and then get the formula from it.

**What you need**

- **From the unit on the positive test that is probably wrong:** when a condition is rare, false alarms from the large group without it can outnumber the real detections.
- **Equation skill:** you can rearrange a single simple equation to find one unknown.

**When to use this procedure.** Use it when the truth is yes or no, the result is yes or no (a "positive" means the result said yes), and you have three numbers:

| Number | Question it answers |
| --- | --- |
| **Base rate** | Out of everyone checked, what share really has the thing? |
| **Detection rate** (sensitivity) | Of those who have it, what share test positive? |
| **False-alarm rate** | Of those who do *not* have it, what share test positive? |

> [!question] Entry Prediction  
> A headline says: "New test is 99% accurate." Here that means it catches 99% of real cases and falsely flags 1% of people without the condition. The condition affects 1 in 1,000 people tested.
>
> Someone tests positive. Is the chance they really have it closest to **99%, 50% or 10%**? Commit to an answer first.

> [!check]- Answer & Why  
> **Closest to 10%** (about 9%).
>
> Picture 100,000 people. 100 have the condition and 99 of them test positive. The other 99,900 don't, yet 1% of them (999 people) also test positive. Only 99 of the 1,098 positives are real.
>
> **Why 99% feels right:** 99% describes people who *have* the condition. The question is about people who *tested positive*, which is a different group.

---

### Conceptual Why + Worked Example

**The broken claim.** A bank reports: "Our fraud alarm catches 90% of fraud and wrongly flags only 5% of honest payments, so a flagged payment is very likely fraud." Fraud is 2% of payments. Does the claim hold?

The tool for checking it is a **natural-frequency tree**: start with a crowd of whole cases, split it by what is *really true*, then split each branch by what the *test said*. Every box holds a count.

| Step | Do this | Why it works |
| --- | --- | --- |
| 1 | Pick a round crowd: 10,000 payments | Any size gives the same final share; a big one avoids fractions of a payment |
| 2 | Split by truth: 2% of 10,000 = **200 fraud**, so **9,800 honest** | The other two rates are shares *of these groups*, so the groups must exist first |
| 3 | Split the fraud branch: 90% of 200 = **180 alarms**, 20 quiet | The detection rate applies only to fraud |
| 4 | Split the honest branch: 5% of 9,800 = **490 alarms**, 9,310 quiet | The false-alarm rate applies only to honest payments |
| 5 | Collect every alarm: 180 + 490 = **670** | A person seeing an alarm doesn't know which branch it came from |
| 6 | Divide: 180 / 670 ≈ **27%** | Of all alarms, this is the portion that is real |

```mermaid
flowchart TD
    A["10,000 payments"] -->|"2% fraud"| B["200 fraud"]
    A -->|"98% honest"| C["9,800 honest"]
    B -->|"90% caught"| D["180 alarms: REAL"]
    B -->|"10% missed"| E["20 quiet"]
    C -->|"5% flagged"| F["490 alarms: FALSE"]
    C -->|"95% passed"| G["9,310 quiet"]
    D --> H["670 alarms in all"]
    F --> H
```

The result of step 6 is the **share of positives that are real** (medical reports call it the *positive predictive value*). Here about 73% of alarms are false, so the bank's claim fails.

The lines in this tree mean "splits into". They are **not** causal arrows like those in a causal diagram.

#### The same counts as a two-way table

The four end boxes of the tree are the four cells of a table.

|  | Alarm | Quiet | Total |
| --- | --- | --- | --- |
| **Fraud** | 180 | 20 | 200 |
| **Honest** | 490 | 9,310 | 9,800 |
| **Total** | 670 | 9,330 | 10,000 |

This is your "of those who…" slicing again:

- **Of those who are fraud**, what share set off the alarm? Read across the row: 180 / 200 = 90%.
- **Of those who set off the alarm**, what share are fraud? Read down the column: 180 / 670 ≈ 27%.

The top number is 180 both times. The group you divide by changes.

#### From branches to one line

Replace the numbers with letters: $N$ for the crowd, $b$ for base rate, $s$ for detection rate and $f$ for false-alarm rate, with the rates written as decimals.

- Real positives (follow the top branches): $N \times b \times s$
- False positives (follow the other branches): $N \times (1-b) \times f$

You multiply along a path because it takes **a share of a share**. The second share is measured *inside* the first group.

Now divide the real positives by all positives:

$$
\text{share of positives that are real} = \frac{N\,b\,s}{N\,b\,s + N\,(1-b)\,f} = \frac{b\,s}{b\,s + (1-b)\,f}
$$

This is **Bayes' rule**. It is your tree written on one line.

**Check it:** $\dfrac{0.02 \times 0.90}{0.02 \times 0.90 + 0.98 \times 0.05} = \dfrac{0.018}{0.067} \approx 0.27$. It matches the count.

Two things to notice:

- **$N$ cancels.** Checking a million payments instead of 10,000 makes both alarm piles 100 times bigger and leaves the share unchanged.
- **The bottom is a weighted average.** It is the overall alarm rate: the two groups' alarm rates (90% and 5%), weighted by group size (2% and 98%). It comes to 6.7%. The honest group is so large that the overall rate sits close to *its* rate.

#### What happens as the base rate falls

Keep the same alarm (90% detection, 5% false alarms) and change only how common fraud is.

| Base rate | Real alarms per 10,000 | False alarms per 10,000 | Share of alarms that are real |
| --- | --- | --- | --- |
| 20% | 1,800 | 400 | about 82% |
| 2% | 180 | 490 | about 27% |
| 0.2% | 18 | 499 | about 3.5% |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 200" role="img" aria-label="Three equal bars representing all alarms. The real portion is 82 percent at a 20 percent base rate, 27 percent at 2 percent, and 3.5 percent at 0.2 percent.">  
<title>Real share of alarms as the base rate falls (svg_diagram)</title>  
<text x="0" y="18" font-size="14" font-weight="bold" fill="currentColor">Inside the alarm pile (svg_diagram)</text>  
<text x="0" y="55" font-size="13" fill="currentColor">Base rate 20%</text>  
<rect x="110" y="38" width="400" height="24" fill="`#9ca3af`" fill-opacity="0.35" stroke="currentColor" />  
<rect x="110" y="38" width="327" height="24" fill="`#2563eb`" />  
<text x="518" y="55" font-size="13" fill="currentColor">82%</text>  
<text x="0" y="95" font-size="13" fill="currentColor">Base rate 2%</text>  
<rect x="110" y="78" width="400" height="24" fill="`#9ca3af`" fill-opacity="0.35" stroke="currentColor" />  
<rect x="110" y="78" width="107" height="24" fill="`#2563eb`" />  
<text x="518" y="95" font-size="13" fill="currentColor">27%</text>  
<text x="0" y="135" font-size="13" fill="currentColor">Base rate 0.2%</text>  
<rect x="110" y="118" width="400" height="24" fill="`#9ca3af`" fill-opacity="0.35" stroke="currentColor" />  
<rect x="110" y="118" width="14" height="24" fill="`#2563eb`" />  
<text x="518" y="135" font-size="13" fill="currentColor">3.5%</text>  
<rect x="110" y="166" width="14" height="14" fill="`#2563eb`" />  
<text x="130" y="178" font-size="13" fill="currentColor">Real alarm</text>  
<rect x="240" y="166" width="14" height="14" fill="`#9ca3af`" fill-opacity="0.35" stroke="currentColor" />  
<text x="260" y="178" font-size="13" fill="currentColor">False alarm</text>  
</svg>

**Why it moves this way:** a falling base rate shrinks the real pile in step with it. The false pile barely changes, because almost everyone was already honest. It can never exceed 5% of the crowd (500 alarms).

> [!question] Predict: which lever helps more?  
> At a 0.2% base rate, you may make **one** upgrade: (A) raise detection from 90% to a perfect 100%, or (B) cut false alarms from 5% to 2.5%. Which raises the real share more?

> [!check]- Answer & Why  
> **B.**
>
> - A: real alarms go from 18 to 20, so the share is 20 / (20 + 499) ≈ **3.9%**.
> - B: false alarms drop to about 250, so the share is 18 / (18 + 250) ≈ **6.7%**.
>
> When the thing is rare, the alarm pile is mostly false alarms, so shrinking that pile matters most.

#### "But surely a very accurate test makes the base rate irrelevant?"

It does not. Take the 99% test from the Entry Prediction and change only the group being tested.

| Who is tested | Base rate | Share of positives that are real |
| --- | --- | --- |
| People with telling symptoms | 30% | about 98% |
| Everyone, symptoms or not | 0.1% | about 9% |

It is the same test giving the same "positive", with very different meanings. A better test lowers the base rate at which trouble starts, but does not remove the problem.

The one exception is a test with a false-alarm rate of **exactly zero**. Then every positive is real, however rare the condition (as long as the test catches some cases).

---

### Faded Example

A camera on a bottling line flags cracked bottles. It catches 96% of cracked bottles and wrongly flags 8% of good ones. Currently 5% of bottles are cracked.

> [!question] Fill in the missing steps
>
> 1. Crowd: 10,000 bottles.
> 2. Split by truth: 500 cracked and 9,500 good.
> 3. Cracked branch: 96% of 500 = 480 flagged.
> 4. Good branch: ______ flagged.
> 5. All flagged bottles: ______.
> 6. Share of flags that are real: ______.
> 7. Write steps 2 to 6 as one line using $b$, $s$ and $f$: ______.
> 8. A new supplier cuts cracked bottles to 1%. **Predict** up or down, then recount: ______.

> [!check]- Answer & Why  
> 4. 8% of 9,500 = **760**. The false-alarm rate applies to *good* bottles, not all 10,000.  
> 5. 480 + 760 = **1,240**. Flags come from both branches.  
> 6. 480 / 1,240 ≈ **39%**.  
> 7. $\dfrac{0.05 \times 0.96}{0.05 \times 0.96 + 0.95 \times 0.08} = \dfrac{0.048}{0.124} \approx 0.39$  
> 8. **Down.** Now 100 bottles are cracked (96 flagged) and 9,900 are good (792 flagged). The share is 96 / 888 ≈ **11%**.
>
> The camera did not get worse. Better bottles left it fewer real cracks to find among about as many false alarms.

---

### Boundary Conditions & Failure Modes

The arithmetic is exact for the numbers you feed it. It goes wrong when those numbers or the question don't fit.

| Failure | What goes wrong | What to do |
| --- | --- | --- |
| **Base rate from the wrong group** | A rate for clinic patients gets applied to the general public | Ask "out of which group did this case come?" |
| **Test rates from the wrong group** | Detection was measured only on severe, obvious cases, so it overstates how well mild ones are caught | Check that the group studied matches the group tested; testing more of the wrong group won't fix it |
| **Unclear results dropped** | Cases with no clear yes or no vanish, much like a completers-only analysis | Give them their own branch and count them |
| **Base rate unknown** | One confident answer hides a guess | Run the tree at a low and a high plausible base rate |
| **Treating a flag as a cause** | "The flag predicts it" becomes "the flagged feature causes it" | Keep predictive and causal claims separate |

**Testing twice.** A second positive can help a lot. In the Entry Prediction, the new crowd is the 1,098 first-time positives: 99 real and 999 false. Test them again and about 98 real and 10 false stay positive, so the share rises to about 91%.

This works **only if the second test's mistakes are unrelated to the first's**. If something in a person's blood fooled the first test, it may fool the repeat too.

#### Study results are "positives" too

| Source of the "yes" | What the design can help with | What it cannot promise |
| --- | --- | --- |
| **Randomized A/B test** (chance decides who sees which version) | Balances confounders on average | A "winner" can still be a false alarm; uneven dropout can bring selection back |
| **Natural experiment** (a rule or accident sorts people roughly by luck) | Can stand in for randomizing | Fails if the sorting was related to who the people were |
| **Regression headline** (a formula compares cases while holding listed variables fixed) | Holds measured confounders fixed, if the formula suits the data | Unmeasured confounding remains; a link is not automatically a cause |

If the design is flawed, ideas with no real effect get a "yes" more often than advertised. That raises $f$, and the share of findings that are real falls.

---

### Exit Check (Unassisted Problem & Transfer)

Close the sections above. Draw your own tree.

> [!question] Unassisted problem  
> A watch app advertises: "Detects 98% of irregular heartbeats, so take every alert seriously: it's almost certainly right." It falsely alerts 3% of people with normal rhythm. Among its users, 0.5% have an irregular rhythm.
>
> 1. Build the tree and find the share of alerts that are real.
> 2. Check your answer with the one-line formula.
> 3. The app is now sold to teenagers, where the base rate is 0.1%. Predict the direction, then compute.
> 4. At what base rate would an alert be a 50–50 call?

> [!check]- Answer & Why  
> **1.** Take 100,000 users. 500 have it, and 490 are alerted. 99,500 don't, and 2,985 are alerted. The share is 490 / 3,475 ≈ **14%**. The advertised conclusion fails: about 6 of every 7 alerts are false.
>
> **2.** $\dfrac{0.005 \times 0.98}{0.005 \times 0.98 + 0.995 \times 0.03} \approx 0.14$
>
> **3.** **Down.** 100 have it (98 alerted) and 99,900 don't (2,997 alerted). The share is 98 / 3,095 ≈ **3%**.
>
> **4.** A 50–50 call means the two piles are equal:
>
> $$
> b\,s = (1-b)\,f \;\Rightarrow\; b\,(s+f) = f \;\Rightarrow\; b = \frac{f}{s+f} = \frac{0.03}{1.01} \approx 3\%
> $$
>
> Below about 3%, most alerts are false. An alert can still justify a follow-up check, because it raised the chance from 0.5% to about 14%. It is far from "almost certainly".

> [!question] Transfer: a new kind of "positive"  
> Many journals treat a result marked **p < 0.05** as a pass. Roughly, the rule is built so that an idea with *no* real effect still passes about 5% of the time, if the study is run as planned.
>
> Suppose 10% of the ideas a field tests are real, and studies detect a real one 80% of the time. (These are illustrative numbers.)
>
> 1. A study passes. What share of such passes are real?
> 2. A colleague says, "Make every study huge and passes will be trustworthy." With detection at 100%, what is the share?

> [!check]- Answer & Why  
> **1.** Out of 1,000 ideas, 100 are real and 80 pass. 900 are not, and 45 pass. The share is 80 / 125 = **64%**. So 36% of passing results are false here, not 5%.
>
> The 5% is "of the ideas with no effect, how many pass". The 36% is "of the passes, how many have no effect".
>
> **2.** 100 / (100 + 45) ≈ **69%**. A bigger study catches more real effects, but this pass rule still lets through 5% of the empty ideas.
>
> Size also does **not** remove bias. If the comparison is confounded, a huge study can detect the confounded gap very reliably and report it as a finding.

---

### Retention Anchors

**Decision triggers**

- "The test is X% accurate, so a positive means X%." → Draw the tree.
- An alarm, screen or "significant finding" for something rare. → Ask for the base rate.
- "Accurate" with no detail. → Ask for the detection rate and false-alarm rate separately.

**The procedure in five words:** crowd, truth, result, collect, divide.

**Invariants**

- Split by **truth first**, then by result.
- The bottom of the fraction holds **all** positives, real and false.
- Changing the crowd size doesn't change the answer.
- With the test rates fixed (and false alarms above zero), a **lower base rate means a lower share of real positives**.

**Error traps**

| Trap | Fix |
| --- | --- |
| Reporting the detection rate as the answer | Divide by those who tested positive, not by those who have it |
| Applying the false-alarm rate to the whole crowd | Apply it only to those **without** the thing |
| "A great test beats a low base rate" | Compare the real pile with the false pile |
| "More people tested will fix it" | $N$ cancels |
