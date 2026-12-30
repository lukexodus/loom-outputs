## A '99% Accurate' Test That Is Usually Wrong

### Advance Organizer

**Where you are:** This opens Chapter 1, the Positive-Test Paradox. It turns your counting skills on a question patients really face: "My test came back positive. Do I have the disease?"

**What you bring:**

- **Groups inside groups (ch00.it02):** "Of those" takes a share of a smaller group, so the whole you are dividing by changes.
- **Luck alone (ch00.it05):** Small counts wobble by chance, so a calculated count is a long-run average and not a promise.

**Two plain words first.** *Screening* means testing people who have no symptoms. A *positive* result means the test says "you have it", which is usually bad news.

> [!question] Entry Prediction  
> A disease affects 1 in 1,000 people. A test is "99% accurate", meaning:
>
> - of people **with** the disease, 99 in 100 test positive;
> - of people **without** it, 99 in 100 test negative.
>
> You have no symptoms, you are picked at random, and you test positive. What is the chance you have the disease?
>
> **A.** About 99% **B.** About 50% **C.** About 9% **D.** About 0.1%
>
> Commit to one, and say which numbers you used.

> [!check]- Answer & Why  
> **C, about 9%** (roughly 1 in 11).
>
> - **A** uses only the test's accuracy and ignores how rare the disease is.
> - **B** treats "have it or don't" as an even split, but the two groups are nowhere near equal in size.
> - **D** is your chance before testing. The positive result should move it up.
>
> The model below shows where 9% comes from.

### Concrete-to-Abstract Model

#### A beach before a clinic

Picture a metal detector on a beach. Lost rings are very rare and bottle caps are everywhere. The detector beeps for 99 of every 100 rings it passes over. It beeps for only 1 of every 100 caps.

It almost never misses a ring. Yet if there are thousands of caps for every few rings, that "only 1 in 100" adds up to a heap of junk.

<!-- tapestry-visual:start id=ch01.it01.v1 -->
![A beach covered in bottle caps with very few gold rings. A metal detector beeps on the rings and also on some caps, and the beeping caps outnumber the beeping rings.](Attachments/ch01_it01_v1.webp)
*Few rings, a sea of caps: even a rare mistake, repeated across many caps, outnumbers the real finds. Not drawn to scale.*
<!-- tapestry-visual:end id=ch01.it01.v1 -->

**How the picture maps:** a ring is a person with the disease, a cap is a healthy person, and a beep is a positive result.

**Where it breaks:** on a beach you dig and know the truth in seconds. In medicine, finding out can take more procedures, with cost, worry and sometimes physical risk.

#### Walk 10,000 people through the test

Now use the clinic numbers. Imagine 10,000 people, all screened.

1. **Split by the truth first.** 1 in 1,000 have the disease, so **10 do** and **9,990 do not**.
2. **Of those 10 with it,** 99% test positive: $0.99 \times 10 = 9.9$, about **10**.
3. **Of those 9,990 without it,** 1% test positive anyway: $0.01 \times 9{,}990 = 99.9$, about **100**.
4. **Collect everyone who tested positive:** about $10 + 100 = 110$.
5. **Ask how many of them are sick:** about $10 / 110$, or **9%**.

(9.9 people is a long-run average. Any one town would see somewhat more or fewer.)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 430" width="100%" role="img" font-family="sans-serif" font-size="13" text-anchor="middle">  
<title>Counting tree for 10,000 screened people (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1.5" fill="none">  
<path d="M360 60 L190 110 M360 60 L530 110 M190 170 L95 230 M190 170 L270 230 M530 170 L455 230 M530 170 L630 230 M95 300 L260 360 M455 300 L400 360" />  
<rect x="260" y="10" width="200" height="50" rx="6" />  
<rect x="90" y="110" width="200" height="60" rx="6" />  
<rect x="430" y="110" width="200" height="60" rx="6" />  
<rect x="190" y="230" width="160" height="70" rx="6" stroke-dasharray="5 4" />  
<rect x="550" y="230" width="160" height="70" rx="6" stroke-dasharray="5 4" />  
<rect x="150" y="360" width="360" height="60" rx="6" stroke-width="3" />  
</g>  
<rect x="10" y="230" width="170" height="70" rx="6" fill="`#2e7d32`" fill-opacity="0.2" stroke="`#2e7d32`" stroke-width="2.5" />  
<rect x="370" y="230" width="170" height="70" rx="6" fill="`#c62828`" fill-opacity="0.2" stroke="`#c62828`" stroke-width="2.5" />  
<g fill="currentColor">  
<text x="360" y="40" font-size="15">10,000 people</text>  
<text x="190" y="136">10 HAVE the disease</text>  
<text x="190" y="156">(1 in 1,000)</text>  
<text x="530" y="146">9,990 do NOT</text>  
<text x="95" y="260">about 10 positive</text>  
<text x="95" y="282" font-weight="bold">TRUE POSITIVES</text>  
<text x="270" y="260">about 0 negative</text>  
<text x="270" y="282">(0.1 on average)</text>  
<text x="455" y="260">about 100 positive</text>  
<text x="455" y="282" font-weight="bold">FALSE POSITIVES</text>  
<text x="630" y="270">about 9,890 negative</text>  
<text x="330" y="386" font-size="15">All positives: about 110</text>  
<text x="330" y="408" font-size="15" font-weight="bold">Really sick: about 10 of 110 ≈ 9%</text>  
</g>  
</svg>

#### Name the pieces

| Term | Plain meaning | In this town |
| --- | --- | --- |
| **Base rate** (also called **prevalence**) | Share of the group that has the condition at this time | 1 in 1,000 |
| **True positive** | Test says yes, and the person has it | about 10 |
| **False positive** | Test says yes, but the person does not have it | about 100 |

The rule that holds for any such test:

$$
\text{share of positives that are real} = \frac{\text{true positives}}{\text{true positives} + \text{false positives}}
$$

The test is still informative. Your chance rose from 1 in 1,000 to about 1 in 11, roughly 90 times higher. That is a reason for concern, but far from a verdict.

#### Same test, different crowd

| Base rate | True positives per 10,000 | False positives per 10,000 | Share of positives that are real |
| --- | --- | --- | --- |
| 1 in 10 | 990 | 90 | about 92% |
| 1 in 100 | 99 | 99 | 50% |
| 1 in 1,000 | about 10 | about 100 | about 9% |

The test never changed. As the disease gets rarer, the true pile shrinks a hundredfold while the false pile barely moves.

```mermaid
flowchart TD
    A["Disease is rarer (same test)"] --> B["Far fewer sick people"]
    A --> C["Still almost as many, or more, healthy people"]
    B --> D["True-positive pile shrinks sharply"]
    C --> E["False-positive pile stays large"]
    D --> F["Smaller share of positives are real"]
    E --> F
```

### Worked → Faded Practice + Misconception Repair

#### Worked example

A health fair offers a finger-prick test, "98% accurate" in the same two-sided sense as above. The condition affects 5 in 1,000 adults. What does a positive result mean?

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Pick a crowd | 10,000 adults | A large round number turns percentages into people you can count. |
| 2. Split by truth | 50 have it, 9,950 do not | The test behaves differently in the two groups, so separate them first. |
| 3. Of those with it | $0.98 \times 50 = 49$ true positives | Apply the share only to the group it describes. |
| 4. Of those without it | $0.02 \times 9{,}950 = 199$ false positives | A 2% error on a huge group makes a large count. |
| 5. Pool the positives | $49 + 199 = 248$ | A person holding a positive slip is somewhere in this pile. |
| 6. Divide | $49 / 248 \approx 20\%$ | The new whole is "everyone who tested positive". |

**Verdict:** about 1 in 5 positives are real, and about 4 in 5 are false alarms.

#### Your turn (faded)

> [!question] Finish the count  
> A test is "95% accurate" in the same two-sided sense. The base rate is 1 in 100.
>
> 1. Out of 10,000 people, 100 have it and 9,900 do not.
> 2. True positives: $0.95 \times 100 = 95$.
> 3. False positives: ______
> 4. All positives: ______
> 5. Share of positives that are real: ______
>
> Before calculating step 5, predict: more or less than half?

> [!check]- Answer & Why  
> 3. $0.05 \times 9{,}900 = 495$  
> 4. $95 + 495 = 590$  
> 5. $95 / 590 \approx 16\%$, about 1 in 6
>
> **Why less than half:** healthy people outnumber sick people 99 to 1. Even a 5% error rate on that large group produces about five false alarms for each real find.
>
> **Common slip:** taking 5% of all 10,000 gives 500. False positives can only come from the 9,900 who do not have the disease.

#### Misconception repair

**Tempting claim:** "The test is 99% accurate and I tested positive, so there is a 99% chance I have it."

**Why it fails:** the two sentences below sound alike but divide by different groups.

| Question | The "of those" group | Answer in our town |
| --- | --- | --- |
| Of those **who have the disease**, how many test positive? | 10 sick people | 99% |
| Of those **who test positive**, how many have the disease? | 110 positive people | about 9% |

The advertised 99% describes how the test behaves when you already know the truth. You are in the opposite position: you know the result and want the truth.

**Do not overcorrect.** "Most positives are false" is not a law about all tests. It happened here because the disease was rare compared with the test's error rate. These counts also do not show whether screening this town saves any lives. That needs separate evidence about what happens to people afterwards.

### Exit Check (Production & Transfer)

> [!question] Explain it, then use it  
> **1. Explain.** In two or three sentences, tell a friend why a test that is right 99 times in 100 can be wrong about most of its positives.
>
> **2. Apply.** A company sells office screening with the line: "99% accurate, so a positive result means you almost certainly have it." The accuracy is two-sided, as above. The condition affects 1 in 500 symptom-free office workers. Judge the claim with counts.
>
> **3. Transfer.** The same test is used at a specialist clinic, where 1 in 5 referred patients have the condition. What share of positives are real there, and why does it differ?

> [!check]- Answer & Why  
> **1.** When a disease is rare, healthy people vastly outnumber sick people. A small error rate applied to that large group can produce more false positives than there are true positives.
>
> **2.** Take 100,000 workers: 200 have it and 99,800 do not.
>
> - True positives: $0.99 \times 200 = 198$
> - False positives: $0.01 \times 99{,}800 = 998$
> - Real share: $198 / 1{,}196 \approx 17\%$
>
> The claim is wrong: only about 1 in 6 positives are real. The seller also has an incentive to quote the impressive figure, since it helps sell tests. That is a reason to check the claim, though it does not by itself show intent to mislead.
>
> **3.** Take 1,000 patients: 200 have it and 800 do not. That gives 198 true positives and 8 false positives, so $198 / 206 \approx 96\%$ are real. Referred patients are a different crowd with a much higher base rate, so there are many more sick people to find and fewer healthy people to set off false alarms.
>
> **If you answered 99% for either:** you used the test's behavior without counting who was being tested.

### Retention Anchors

**Core primitives**

- **Base rate (prevalence):** how common the condition is in the group being tested.
- **True positive:** a real find.
- **False positive:** a false alarm.

**The move:** pick a crowd → split by truth → apply the test to each part → pool the positives → divide true positives by all positives.

**Causal edge:** rarer condition, same test → fewer true positives, about as many or more false positives → a positive result is less likely to be real.

**Boundary conditions**

- The base rate must match the person's group. A randomly screened person and a referred patient can differ enormously.
- "99% accurate" here has the two-sided meaning stated at the start. A claim that means something else needs different counts.
- The share of real positives tells you nothing, on its own, about whether testing improves health.

**One picture to keep:** about 10 rings and about 100 bottle caps, all beeping.
