## Ranges, Not Points

### Advance Organizer

You are in **Is the Difference Real and Causal?** The last unit (*Could Luck Have Done This?*) showed that a p-value measures how surprising a result would be in a world where the treatment does nothing.

That leaves a practical question open: **how big might the effect be?** A patient, a clinic, or a city health fund needs a size in order to decide anything.

This unit gives you a tool for reading that size as a range. The next unit, *The Coffee Drinkers Who Also Smoke*, asks what else besides luck could produce a gap between two groups.

*All study numbers in this unit are invented for practice.*

> [!question] Entry Prediction  
> A pharmacist tells you a new medicine is worth its cost and side effects only if it prevents **at least 20 hospital visits per 1,000 users**. Two studies are on the counter.
>
| Medicine | Hospital visits prevented per 1,000 | p-value |
| --- | --- | --- |
| P | 2 | below 0.001 |
| Q | 60 | about 0.26 |
>
> Which one has been shown to help enough to matter? Has either been shown to do nothing? Commit to an answer before reading on.

> [!check]- Answer & Why  
> **Neither has been shown to help enough, and neither has been shown to do nothing.**
>
> P's tiny p-value says a gap that size would be very surprising if P did nothing. It does not make 2 per 1,000 any bigger, and 2 is far below 20.
>
> Q's best guess is large, but luck alone could easily produce a gap like that. Q might be excellent, useless, or somewhat harmful. A p-value alone does not tell you which of these are still open.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one inhaler, studied at different sizes

A new inhaler is meant to prevent asthma attacks that end in hospital. Over one year:

- With the usual inhaler, 20 of every 100 people are admitted.
- With the new inhaler, 14 of every 100 are admitted.

The best single guess of the benefit (called the **point estimate**) is $200 - 140 = 60$ fewer admissions per 1,000.

In *Luck Alone* you saw that small groups wobble. If you ran this study again with new people, you would not get exactly 60. You might get 20, or 110. So how much should you trust the 60?

#### Representational: test many possible truths

Last unit you asked one question: *if the true effect were zero, would my result be surprising?* You can ask the same question about **any** possible true effect.

Here it is for a study with 100 people in each group, which observed 60 fewer per 1,000.

| Suppose the truth is... | Is observing 60 surprising? | Keep this possibility? |
| --- | --- | --- |
| 100 **more** admissions | Very (p about 0.003) | No |
| No effect | Not very (p about 0.26) | **Yes** |
| 60 fewer | Not at all (p about 1) | **Yes** |
| 120 fewer | Not very (p about 0.26) | **Yes** |
| 220 fewer | Very (p about 0.003) | No |

Keep every truth under which your result would not be very surprising, using the common cut-off of p = 0.05. The survivors form one unbroken range: **from 44 more admissions to 164 fewer, per 1,000**.

That range is the **95% confidence interval**.

#### Representational: more people, narrower range

Now keep the same admission rates and change only the number of people.

| People per group | Best guess (fewer per 1,000) | 95% confidence interval | Width |
| --- | --- | --- | --- |
| 100 | 60 | 44 more to 164 fewer | 208 |
| 400 | 60 | 8 to 112 fewer | 104 |
| 2,500 | 60 | 39 to 81 fewer | 42 |
| 10,000 | 60 | 50 to 70 fewer | 21 |

The best guess never moved. What changed is **precision**: how tightly the data pin down the effect. A narrower interval means a more precise study.

Notice the pattern: **4 times the people gives about half the width**. To get 10 times narrower, you need about 100 times the people.

#### Abstract: the invariant rule

> **A confidence interval is the range of true effects reasonably compatible with the data. Read both ends, and ask whether each one would matter to a real person.**

"Matter" needs a line drawn in advance: the **smallest worthwhile effect**. This is the least benefit that justifies the cost, effort, and harms. Statistics cannot supply it. It comes from your benefit-harm ledger.

This separates two questions:

- **Statistical importance** (usually called *statistical significance*): does the interval leave out "no effect"?
- **Practical importance:** is the effect big enough to be worth having?

"No effect" is **0** for a difference (such as absolute risk reduction) and **1** for a ratio (such as a risk ratio, odds ratio, or hazard ratio).

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 320" role="img" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>(svg_diagram) Five ways an interval can sit against no effect and the smallest worthwhile benefit</title>  
<rect x="0" y="0" width="700" height="320" fill="`#ffffff`" />  
<line x1="320" y1="42" x2="320" y2="262" stroke="`#444444`" stroke-width="2" stroke-dasharray="5 4" />  
<line x1="420" y1="42" x2="420" y2="262" stroke="`#c2570c`" stroke-width="2" />  
<text x="320" y="30" font-size="13" text-anchor="middle" fill="`#222222`">No effect (0)</text>  
<text x="420" y="30" font-size="13" text-anchor="start" fill="`#c2570c`">Smallest worthwhile (20)</text>  
<g font-size="13" fill="`#222222`">  
<text x="10" y="67">A. Worth it</text>  
<text x="10" y="107">B. Real, too small</text>  
<text x="10" y="147">C. Helps, enough?</text>  
<text x="10" y="187">D. Cannot tell</text>  
<text x="10" y="227">E. Nothing worthwhile</text>  
</g>  
<g stroke="`#1d4ed8`" stroke-width="5">  
<line x1="470" y1="62" x2="620" y2="62" />  
<line x1="335" y1="102" x2="385" y2="102" />  
<line x1="345" y1="142" x2="545" y2="142" />  
<line x1="220" y1="182" x2="595" y2="182" />  
<line x1="290" y1="222" x2="360" y2="222" />  
</g>  
<g fill="`#111111`">  
<circle cx="545" cy="62" r="6" />  
<circle cx="360" cy="102" r="6" />  
<circle cx="445" cy="142" r="6" />  
<circle cx="408" cy="182" r="6" />  
<circle cx="325" cy="222" r="6" />  
</g>  
<line x1="170" y1="262" x2="670" y2="262" stroke="`#222222`" stroke-width="1.5" />  
<g font-size="12" text-anchor="middle" fill="`#222222`">  
<text x="220" y="280">-20</text>  
<text x="320" y="280">0</text>  
<text x="420" y="280">20</text>  
<text x="520" y="280">40</text>  
<text x="620" y="280">60</text>  
</g>  
<g font-size="12" fill="`#222222`">  
<text x="170" y="304">← more admissions</text>  
<text x="670" y="304" text-anchor="end">fewer admissions per 1,000 →</text>  
</g>  
</svg>

Each dot is the best guess, and each bar is the interval. The dot alone would never tell you which of the five situations you are in.

#### Worked example: the inhaler with 2,500 per group

**Setup:** 500 of 2,500 people are admitted on the usual inhaler and 350 of 2,500 on the new one. The smallest worthwhile benefit is 20 fewer per 1,000.

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Best guess | $200 - 140 = 60$ fewer per 1,000 | Use an absolute difference, so it means something for people |
| 2. Interval | 39 to 81 fewer (reported by the study) | Shows which effects remain compatible |
| 3. No effect | 0 is outside the range | Luck alone is a poor explanation |
| 4. Weak end | 39 is above 20 | Even the less hopeful end is worthwhile |
| 5. Strong end | 81 is above 20 | The hopeful end is worthwhile too |
| 6. Per person | NNT about 17, range about 12 to 26 | $1000 \div 81$ and $1000 \div 39$ |

**Verdict:** worth it (pattern A). From *How Many Must Be Treated*: NNT is 1 divided by the absolute risk reduction, so a **bigger** benefit gives a **smaller** NNT.

#### Faded example: you finish it

A tablet is studied in 4,000 people per group over five years. Heart attacks occur in 240 on usual care and 192 on the tablet. The reported interval is **2 to 22 fewer per 1,000**. The smallest worthwhile benefit is **10 fewer per 1,000**.

> [!question] Complete steps 1, 3, 4, 5, and 6
>
> 1. Best guess per 1,000?
> 2. Interval: 2 to 22 fewer (given)
> 3. Is "no effect" inside it?
> 4. Does the weak end matter?
> 5. Does the strong end matter?
> 6. What is your verdict?

> [!check]- Answer & Why
>
> 1. $240 \div 4 = 60$ and $192 \div 4 = 48$ per 1,000, so **12 fewer**.
> 2. **No.** The result is statistically significant.
> 3. **No.** 2 per 1,000 means treating about 500 people to prevent one heart attack, which is below the line.
> 4. **Yes.** 22 per 1,000 means an NNT of about 45.
> 5. **It probably helps, but it is unsettled whether it helps enough** (pattern C).
>
> The trap is stopping at step 1 or step 3. The best guess (12) clears the line and the result is significant, yet effects well below the line are still compatible with the data.

---

### First-Principles Mechanism & Misconceptions

#### Why intervals shrink

Each person's outcome carries some luck. In a small group, a few unusual people can swing the rate a lot. In a large group, lucky and unlucky cases tend to offset each other, so the observed rate stays closer to the true one.

Less wobble means fewer possible truths could plausibly have produced your result, so the range tightens.

For yes-or-no outcomes, **the number of events matters, not just the number of people**. A study of 2,000 people in which only 6 have the outcome is still very imprecise.

#### What "95%" means

The 95% describes the **method**. If many sound studies were run and each built an interval this way, about 95 in 100 of those intervals would contain the true effect.

It is not a promise about this particular interval. Values near the middle also fit the data better than values at the edges, and the edges are not cliffs.

#### Boundary conditions

- **The interval covers luck only.** If the two groups differed to begin with, or outcomes were counted unfairly, a narrow interval can be precisely wrong.
- **It describes an average effect.** It is not the range of what will happen to you personally.
- **The verdict depends on the line.** A cheap, safe measure may be worthwhile at 2 per 1,000. A costly or harmful one may need far more.

#### Misconception 1: "Significant means important"

> [!question] Predict  
> A study of 150,000 people per group reports that a medicine lowers admissions from 20 to 18 per 1,000, with p below 0.001. The interval is 1 to 3 fewer. Is this a major benefit?

> [!check]- Answer & Why  
> **Refute:** No. The interval says the benefit is about 1 to 3 per 1,000. Even the hopeful end means treating about 333 people to spare one admission.
>
> **Repair:** A small p-value can come from a large effect, a huge study, or both. Here the huge study lets us see a tiny effect clearly. *Significant* answers "can we tell it apart from zero?" It does not answer "is it big?"

This is also why healthcare differs from ordinary shopping. You can usually tell whether a new kettle boils faster. You cannot tell from your own year whether you were the 1 person in 500 who was spared. A buyer who cannot observe the benefit has a hard time walking away from a weak product.

#### Misconception 2: "The interval includes no effect, so it does nothing"

> [!question] Predict  
> The 100-per-group inhaler study gives an interval from 44 more to 164 fewer admissions per 1,000. A headline says: "New inhaler does not work." Is the headline justified?

> [!check]- Answer & Why  
> **Refute:** No. Zero is compatible with the data, but so are 60 fewer and 150 fewer.
>
> **Repair:** "We could not rule out zero" differs from "we showed it is zero." To argue that a worthwhile benefit is absent, the **whole interval** must sit below the smallest worthwhile effect. This study is far too imprecise for that.

#### The reading procedure

Count benefit as positive. "Low end" means the less favorable end.

```mermaid
flowchart TD
    A["Set the smallest worthwhile benefit"] --> H{"Whole interval on the harm side?"}
    H -- Yes --> X["Points to harm"]
    H -- No --> B{"Low end reaches the worthwhile line?"}
    B -- Yes --> W["Worth it"]
    B -- No --> C{"High end reaches the worthwhile line?"}
    C -- Yes --> E{"Includes no effect?"}
    E -- No --> U["Helps, but enough is unsettled"]
    E -- Yes --> I["Cannot tell yet"]
    C -- No --> D{"Includes no effect?"}
    D -- No --> S["Real but too small"]
    D -- Yes --> N["Worthwhile benefit looks ruled out"]
```

---

### Contrasting Cases

The smallest worthwhile benefit is 20 fewer per 1,000 in all four.

| Study | Headline | Interval (per 1,000) | Practical reading |
| --- | --- | --- | --- |
| 100 per group | "No significant effect" | 44 more to 164 fewer | Cannot tell |
| 37,000 per group | "No significant effect" | 1 more to 3 fewer | Worthwhile benefit looks ruled out |
| 150,000 per group | "Highly significant" | 1 to 3 fewer | Real but too small |
| 2,500 per group | "Highly significant" | 39 to 81 fewer | Worth it |

Compare rows 1 and 2: **same headline, very different knowledge**. Compare rows 2 and 3: **opposite headlines, nearly the same practical answer**.

#### A relative-risk headline

"Supplement **halves** the risk of stroke!" The study had 1,000 people per group, with 4 strokes without the supplement and 2 with it.

- Risk ratio: 0.5
- 95% interval: about **0.09 to 2.7**
- Reading: compatible with a 91% lower risk, no change (ratio 1), or 2.7 times the risk

"Halves" reports only the middle. With 6 strokes in total, the data say very little. The interval looks lopsided around 0.5 because ratios are spaced by multiplication, as on a ratio (log) axis.

#### A health-funding proposal

A seller says text reminders will prevent 30 missed vaccine visits per 1,000 children. The interval is **2 to 58**. The health fund recovers its cost only at **25 or more**.

The reminders probably do something, but the data do not show they will pay for themselves. A seller has a reason to quote 30, or even 58. The fund should ask what happens to its budget if the truth is 2.

#### Non-example

"Patients wait between 5 and 90 minutes at this clinic" is **not** a confidence interval. It describes how individuals differ from each other.

A confidence interval for the **average** wait describes uncertainty about one summary number. Surveying more patients would narrow it, but some people would still wait 5 minutes and others 90.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain to a friend what a confidence interval is and why a study four times larger usually gives a narrower one. Does narrower mean the effect is bigger?

> [!check]- Answer & Why  
> It is the range of true effects reasonably compatible with the data. A larger study has less wobble from luck, so fewer possible truths fit the result. Four times the people gives about half the width.
>
> Narrower does **not** mean bigger. It means the size is pinned down better, and that size may turn out to be tiny.

> [!question] 2. Discrimination  
> The smallest worthwhile benefit is 10 fewer per 1,000. Give a verdict for each interval.
>
> - (i) 3 more to 4 fewer
> - (ii) 12 to 30 fewer
> - (iii) 8 more to 25 fewer
> - (iv) 1 to 6 fewer

> [!check]- Answer & Why
>
> - (i) **Worthwhile benefit looks ruled out.** Even the hopeful end, 4, is below 10.
> - (ii) **Worth it.** Both ends clear 10.
> - (iii) **Cannot tell.** It allows harm, no effect, and a benefit well above 10.
> - (iv) **Real but too small.** It excludes zero, yet never reaches 10.
>
> (i) and (iii) both include zero, but only (i) is informative enough to argue against a worthwhile benefit.

> [!question] 3. Novel transfer: a screening leaflet  
> A screening study follows 56,000 people per group for ten years.
>
| Outcome | Deaths prevented per 1,000 | 95% interval |
| --- | --- | --- |
| Deaths from this cancer | 1 | 0.2 to 1.8 fewer |
| Deaths from any cause | 1 | 2.5 more to 4.5 fewer |
>
> A leaflet says: "Screening saves lives." A critic says: "The all-cause result includes zero, so screening saves no lives." Judge both.

> [!check]- Answer & Why  
> **The leaflet claims more than was shown.** Deaths from this cancer probably fall, by a small amount (an NNS of about 1,000, with a range of roughly 560 to 5,000). The all-cause interval allows fewer deaths, no change, or more deaths.
>
> **The critic is also wrong.** The all-cause interval is 7 per 1,000 wide, too wide to detect a change of 1 per 1,000. It does not show that the change is zero.
>
> Whether screening is worthwhile also depends on the harms: false positives, follow-up procedures, and overtreatment.

> [!question] 4. Spiral link  
> A tablet prevents **10 to 40** admissions per 1,000 users (95% interval). It also causes about 20 extra stomach bleeds per 1,000.
>
> (a) Convert both ends to NNT and compare them with the NNH.  
> (b) A clinic gave it to 12 people and none were admitted. Should that settle the question?

> [!check]- Answer & Why  
> (a) The NNT runs from $1000 \div 40 = 25$ to $1000 \div 10 = 100$. The NNH is $1000 \div 20 = 50$. At the hopeful end, the tablet prevents more admissions than it causes bleeds. At the other end, it causes more bleeds than it prevents admissions. The balance is unsettled, and it also depends on how serious each event is.
>
> (b) **No.** Twelve people is a very small group, and zero admissions could easily happen by luck. There is also no comparison showing how many of those 12 would have been admitted without the tablet.

---

### Retention Anchors

**Primitives**

- **Point estimate:** the best single guess of the effect.
- **95% confidence interval:** the effects reasonably compatible with the data.
- **Precision:** how narrow the interval is.
- **Smallest worthwhile effect:** the line set by costs, harms, and what people value.
- **No-effect value:** 0 for differences, 1 for ratios.

**Causal edges**

- More people and more events → less wobble → narrower interval.
- Narrower interval → better-known size (not a bigger size).
- Very large study → even a trivial effect can become statistically significant.
- Small study or rare events → wide interval → often cannot tell.

**Refuted misconceptions**

- ~~Significant means large or important.~~ It means the data are hard to square with no effect.
- ~~An interval including no effect proves the intervention does nothing.~~ Check what else the interval includes.
- ~~A relative-risk headline tells you your benefit.~~ Ask for the baseline risk, the absolute difference, and the interval.

**One-line habit:** read both ends, then ask, "Would I care if the truth were there?"
