## Weighing a Body of Evidence

*How to read the examples: anything marked **Invented** is made-up teaching data, not a research finding. Real findings carry citations. Certainty ratings for invented cases are judgment calls, with the reasons shown.*

### Advance Organizer

So far you have examined **one study at a time**. Real questions usually arrive with a pile of studies that do not all agree.

You need three earlier ideas first:

- **The Studies You Never See:** dull or unwelcome results are more likely to go unpublished (publication bias), so the visible pile can lean one way.
- **Your Baseline, Not the Trial's:** apply a relative effect to *your* starting risk to get *your* absolute benefit.
- **Ranges, Not Points:** an estimate comes with a range, and a wide range means the data cannot pin the answer down.

The path through this unit is to **gather** the studies, **combine** them if that makes sense, ask **how far to trust** the result, then ask **whether it fits** your people.

> [!question] Entry Prediction  
> **Invented.** A tablet is tested for preventing heart attacks over one year, against a dummy pill. A headline says: **"5 out of 6 trials show the tablet works!"**
>
| Trial | Heart attacks on tablet | Heart attacks on dummy |
| --- | --- | --- |
| A | 4 of 100 | 10 of 100 |
| B | 3 of 100 | 8 of 100 |
| C | 6 of 150 | 12 of 150 |
| D | 5 of 100 | 9 of 100 |
| E | 1 of 50 | 4 of 50 |
| F | 396 of 4,000 | 400 of 4,000 |
>
> Write down your guess: out of 1,000 people, how many heart attacks does the tablet prevent? About 40, about 20, or fewer than 10?

> [!check]- Answer & Why  
> Combining the trials with bigger ones counting for more gives **about 6 per 1,000**. Trial F alone gives **1 per 1,000**.
>
> "5 out of 6" counts headlines. It gives trial E (100 people) the same vote as trial F (8,000 people).

---

### Intuition to Formalism

#### Step 1, concrete: count people, not headlines

For each trial, find the difference in risk in **percentage points** (dummy risk minus tablet risk).

| Trial | People | Difference (points) | People × difference |
| --- | --- | --- | --- |
| A | 200 | 6 | 1,200 |
| B | 200 | 5 | 1,000 |
| C | 300 | 4 | 1,200 |
| D | 200 | 4 | 800 |
| E | 100 | 6 | 600 |
| F | 8,000 | 0.1 | 800 |
| **Total** | **9,000** |  | **5,600** |

- **Plain average** (each trial gets one vote): $(6+5+4+4+6+0.1)/6 \approx 4.2$ points.
- **Weighted average** (each person counts once): $5{,}600 / 9{,}000 \approx 0.6$ points.

The second is a **weighted average**: studies carrying more information pull harder on the answer.

#### Step 2, picture: one line per trial

Each square below is a trial's **risk ratio** (tablet risk divided by dummy risk). The line through it is its range (95% confidence interval). A ratio of 1 means no difference. The axis is a ratio (log) axis.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 305" width="100%" role="img" aria-label="Five small trials have wide ranges crossing 1. One large trial has a narrow range near 1. The combined result sits near 1.">  
<title>Invented tablet trials: ratios and ranges (svg_diagram)</title>  
<g fill="currentColor" font-family="sans-serif" font-size="13">  
<text x="10" y="20" font-weight="bold">Invented trials (svg_diagram)</text>  
<text x="330" y="40" text-anchor="middle">← favours tablet</text>  
<text x="575" y="40" text-anchor="middle">favours dummy →</text>  
<text x="10" y="60">A (200 people)</text>  
<text x="10" y="88">B (200)</text>  
<text x="10" y="116">C (300)</text>  
<text x="10" y="144">D (200)</text>  
<text x="10" y="172">E (100)</text>  
<text x="10" y="200">F (8,000)</text>  
<text x="10" y="236" font-weight="bold">All six (9,000)</text>  
</g>  
<g stroke="currentColor" stroke-width="1.5">  
<line x1="288" y1="55" x2="499" y2="55" />  
<line x1="263" y1="83" x2="509" y2="83" />  
<line x1="324" y1="111" x2="504" y2="111" />  
<line x1="324" y1="139" x2="524" y2="139" />  
<line x1="150" y1="167" x2="552" y2="167" />  
<line x1="467" y1="195" x2="491" y2="195" />  
<line x1="480" y1="45" x2="480" y2="258" stroke-dasharray="4 4" />  
<line x1="150" y1="258" x2="610" y2="258" />  
<path d="M150 258v5M263 258v5M349 258v5M415 258v5M480 258v5M545 258v5M610 258v5" />  
</g>  
<g fill="currentColor">  
<rect x="391" y="52" width="6" height="6" />  
<rect x="385" y="80" width="6" height="6" />  
<rect x="411" y="107" width="7" height="7" />  
<rect x="422" y="136" width="6" height="6" />  
<rect x="347" y="165" width="5" height="5" />  
<rect x="470" y="186" width="18" height="18" />  
<polygon points="462,231 474,223 486,231 474,239" />  
</g>  
<g fill="currentColor" font-family="sans-serif" font-size="12" text-anchor="middle">  
<text x="150" y="277">0.03</text>  
<text x="263" y="277">0.1</text>  
<text x="349" y="277">0.25</text>  
<text x="415" y="277">0.5</text>  
<text x="480" y="277">1</text>  
<text x="545" y="277">2</text>  
<text x="610" y="277">4</text>  
<text x="380" y="298">Risk ratio</text>  
</g>  
</svg>

Two things stand out. **Every** small trial's range crosses 1, so none of them alone rules out "no effect." The large trial's range is far narrower.

#### Step 3, name the two tools

A **systematic review** is a study of studies that follows rules written down in advance: what question it asks, which studies count, and how to search for all of them, including hard-to-find ones. It then checks each study for bias.

A **meta-analysis** is the arithmetic step: combining the results into one weighted estimate (the "pooled" result) with a range. The diamond above is a pooled result, a ratio of about 0.94 with a range of about 0.83 to 1.07.

The review is the **collecting and checking**. The meta-analysis is the **combining**. You can have a review without combining, and you can combine a hand-picked pile without a proper review.

> [!question] Checkpoint  
> A company adds up its own six favourite studies and reports one average. Is that a meta-analysis? Is it a systematic review?

> [!check]- Answer & Why  
> It is a meta-analysis, because numbers were combined. It is **not** a systematic review, because nothing shows that the studies were found by rules set in advance. The average describes the chosen pile, which may differ badly from all the evidence.

---

### First-Principles Mechanism & Misconceptions

#### Why combining helps, and what it cannot do

Small studies bounce around because of random variation. Combining them adds sample size, so random ups and downs partly cancel and the range narrows.

A bias that pushes every study **the same way** does not cancel. You met this as independent versus shared errors.

$$
\text{pooled result} = \text{truth} + \underbrace{\text{random error}}_{\text{shrinks with more data}} + \underbrace{\text{shared bias}}_{\text{stays}}
$$

This is a sketch of the logic, not a formula to calculate with.

> [!question] Predict  
> **Invented.** A treatment truly does nothing: 100 bad outcomes per 1,000 in both groups. But in every study, the staff counting outcomes know who was treated, and they miss 2 in 10 outcomes in the treated group. What ratio do you expect from one study? From 50 studies combined?

> [!check]- Answer & Why (Refute and Repair)  
> Each study records 80 against 100, a ratio of **0.80**.
>
| Evidence | Ratio | Approximate 95% range |
| --- | --- | --- |
| 1 study, 1,000 per group | 0.80 | 0.60 to 1.06 |
| 50 such studies combined | 0.80 | 0.77 to 0.83 |
>
> The truth is 1.00. Combining made the wrong answer look **more** certain.
>
> **Misconception:** "It is a meta-analysis, so it is trustworthy."  
> **Repair:** A meta-analysis can be no more trustworthy than its inputs and its search allow. Ask what went in before reading the diamond.

#### A real case

Early combined analyses suggested that the drug ivermectin greatly improved COVID-19 survival. One team first reported a 56% improvement, then retracted that analysis after potentially fraudulent studies were identified. When they re-sorted the trials by quality, the apparent benefit shrank at each step (figures from the preprint version of the reanalysis): [researchsquare](https://www.researchsquare.com/article/rs-1003006/v1http://)

| Studies removed | Apparent survival improvement |
| --- | --- |
| The potentially fraudulent study | 38%, borderline |
| Also the high-risk-of-bias studies | 10%, range includes no effect |
| Also those with some concerns | 4%, range includes no effect [researchsquare](https://www.researchsquare.com/article/rs-1003006/v1http://) |

The published reanalysis concluded that the significant survival effect depended on including studies with high risk of bias or possible fraud. [academic.oup.com](https://academic.oup.com/ofid/article/6509922)

#### Certainty: how far should you trust the number?

**Certainty of evidence** means how confident we are that the true effect is close to the estimate. It is judged **separately for each outcome**.

A widely used system called GRADE has four levels: high, moderate, low and very low. Randomised trials start at high and observational studies start at low. The rating can then drop one or two levels for each of five concerns: [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC10578932)

| Check | GRADE's term | Ask yourself |
| --- | --- | --- |
| Risk of bias | Risk of bias | Could the way the studies were run have tilted the results? |
| Consistency | Inconsistency | Do the studies tell a similar story? If not, why? |
| Precision | Imprecision | Would both ends of the range lead to the same decision? |
| Fit | Indirectness | Do the studies match the people and question you care about? |
| Missing studies | Publication bias | What might never have been published? |

Observational evidence can also be rated up, mainly when the effect is large or very large. The rating involves judgment, so it is not a sum that a calculator can do. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC10578932)[cdc](https://www.cdc.gov/acip-grade-handbook/hcp/chapter-7-grade-criteria-determining-certainty-of-evidence/)

#### Worked example: rate the tablet

1. **Start:** high, because these are randomised trials.
2. **Risk of bias:** suppose A to E had no hidden allocation and no blinding, while F had both. *Why it matters:* the flawed trials could share a tilt. So rely on F: ratio 0.99, range 0.87 to 1.13.
3. **Missing studies:** five small trials all favour the tablet. *Why be suspicious:* small trials that found nothing may be sitting unpublished. This is another reason not to lean on A to E.
4. **Consistency:** only one trustworthy trial exists, so there is no second one to confirm it.
5. **Precision:** at a baseline of 100 per 1,000, the range runs from 13 fewer to 13 more heart attacks. *Why it matters:* those could lead to different decisions. Drop one level.
6. **Fit:** assume F enrolled people like ours. No drop.

**Judgment: moderate certainty that there is little or no benefit.** Another careful reader might rate it differently, but should be able to say which check they judged differently.

**A warning sign in the arithmetic.** There is more than one accepted way to weight studies. Some methods allow the true effect to differ between studies and give small studies relatively more say. On all six trials, one such method gives a ratio of about 0.62 instead of 0.94. When reasonable methods disagree this much, do not trust either single number without finding out why the studies differ.

#### External validity: does it travel?

**External validity** is how well a result applies to people and settings outside the studies. It is the idea behind the "fit" check. Compare who was studied, where, how the treatment was delivered, and what was counted.

Even when the *relative* effect travels, the *absolute* benefit changes with baseline risk.

> [!question] Checkpoint  
> **Invented.** A trustworthy meta-analysis finds a ratio of 0.80 in people whose risk was 100 per 1,000. A headline says "cuts your risk by 20%." Your risk is 10 per 1,000, and the drug causes serious bleeding in 5 extra people per 1,000. Assume the ratio holds for you. What do you get?

> [!check]- Answer & Why  
> Your risk goes from 10 to 8 per 1,000, so **2 fewer** bad outcomes per 1,000 (number needed to treat: 500). Bleeding adds **5** per 1,000 (number needed to harm: 200).
>
> The 20% is true as a ratio, but it is not your personal benefit. In the trial group the same ratio prevented 20 per 1,000. Whether 2 prevented outcomes outweigh 5 bleeds also depends on how serious each one is.

#### The whole route

```mermaid
flowchart TD
    A["Pile of headlines"] --> B["Systematic review: search by preset rules"]
    B --> C["Check each study for bias"]
    C --> D{"Similar enough to combine?"}
    D -- "No" --> E["Describe separately and ask why they differ"]
    D -- "Yes" --> F["Meta-analysis: weighted estimate and range"]
    E --> G["Rate certainty: five checks"]
    F --> G
    G --> H["Apply to your people: fit and baseline risk"]
    H --> I["Weigh absolute benefits against harms"]
```

---

### Contrasting Cases

| Case | What the pile looks like | Sound reading |
| --- | --- | --- |
| General health checks (real) | Many large randomised trials that agree | High certainty of little or no effect on deaths |
| Ivermectin (real, above) | Big combined effect that depends on weak or suspect studies | The headline effect is not trustworthy |
| Vitamin users (**invented**) | 12 observational studies, all showing 30% fewer deaths, none adjusting well for healthy habits | Consistent, but the healthy-user effect could tilt all 12; low or very low certainty |
| **Non-example:** an article listing "7 studies that prove it" | Hand-picked, no search rules, no bias check | Not a systematic review; you cannot rate the full body of evidence from it |

**Health checks in detail.** A systematic review looked at offering adults bundles of tests when they felt well. For deaths from any cause, 11 trials with 233,298 participants and 21,535 deaths gave a ratio of 1.00 (range 0.97 to 1.03), rated high certainty. [cochrane](https://www.cochrane.org/CD009009/general-health-checks-for-reducing-illness-and-mortality)

This challenges "screening always saves lives." Its boundary matters too: it is about **general health checks**, and does not show that every targeted screening programme fails. Before applying it to a particular country today, you would still need to check where and when those trials ran.

Notice that **high certainty** and **large effect** are different things. Here the certainty is high and the effect is about nil.

#### Faded example: you finish it

> [!question] Complete the weighing  
> **Invented.** Four randomised trials, all with hidden allocation and blinded outcome counting, in adults aged 40 to 65 without kidney disease. Each has 1,000 per group.
>
| Trial | Bad outcomes: treated | Bad outcomes: control |
| --- | --- | --- |
| 1 | 40 | 50 |
| 2 | 39 | 50 |
| 3 | 82 | 100 |
| 4 | 16 | 20 |
>
> The pooled range is 0.66 to 0.98. You care about **85-year-olds with kidney disease**, with a risk of 200 per 1,000.
>
> Given to you: start at high; risk of bias is not a concern.
>
> Fill in: (a) each trial's ratio and the consistency check, (b) precision, (c) fit, (d) your rating, and (e) the absolute benefit *if* the ratio holds.

> [!check]- Answer & Why  
> (a) The ratios are 0.80, 0.78, 0.82 and 0.80, which is **consistent**. The absolute differences are 10, 11, 18 and 4 per 1,000, because baselines differ. Differing absolute effects alongside similar ratios is not a conflict.
>
> (b) The range runs from a sizeable benefit to almost none (34% fewer down to 2% fewer), so there is **some concern**.
>
> (c) **Serious concern.** Your group differs in age and kidney health, which could change both benefit and harm.
>
> (d) **Low** is a defensible judgment (one level for fit, one for precision). **Moderate** could be argued if the range would not change your decision.
>
> (e) $200 \times 0.80 = 160$, so **40 fewer per 1,000**. This is a projection that rests on an untested assumption, at a baseline above any trial's. It is not an observed result.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Why can adding more studies make a range narrower while leaving the answer just as wrong?

> [!check]- Answer & Why  
> More data lets random errors partly cancel, which narrows the range. A bias shared across studies points the same way each time, so it survives the averaging. Precision tells you how much the estimate would wobble by chance, not whether it is aimed at the truth.

> [!question] 2. Discrimination  
> **Invented.** Review X combines 3 small trials: ratio 0.60, range 0.25 to 1.44. Review Y combines 10 large trials: half show strong benefit and half show clear harm, and the average is 1.00. Which check is the main problem in each?

> [!check]- Answer & Why  
> X has a **precision** problem: the range allows large benefit or considerable harm. Y has a **consistency** problem: an average of 1.00 may hide groups or treatment versions that respond in opposite ways. "No effect for anyone" does not follow. Look for the reason, and prefer explanations planned in advance to avoid a subgroup mirage.

> [!question] 3. Novel transfer: a financing proposal  
> **Invented.** Officials propose a new fee for every clinic visit. A meta-analysis of 8 observational studies says fees cut visits by 20% with no rise in deaths after 6 months. The studies covered salaried adults who were mostly healthy. The proposal targets low-income people with long-term illness. What do you conclude?

> [!check]- Answer & Why  
> This evidence cannot show that the proposal is safe.
>
> - It starts at **low** certainty, being observational.
> - **Fit** is poor: the target group has less money and more need.
> - **Visits** are not health. A drop could include needed visits as well as unneeded ones.
> - **Six months** of deaths is a short horizon, and mostly healthy adults would have few deaths, so harm would be hard to detect.
>
> Healthcare does not always work like ordinary shopping. A patient may not be able to tell which visit is unnecessary, or be in a position to walk away. "Fewer visits" is therefore not automatically "less waste." A rating of very low for health harm in the target group is defensible.

> [!question] 4. Spiral link: ranges and baselines  
> A pooled ratio is 0.75 with a range of 0.60 to 0.95. Your baseline risk is 40 per 1,000. Give the absolute benefit with its range, assuming the ratio applies.

> [!check]- Answer & Why  
> Risk on treatment is $40 \times 0.75 = 30$, with a range of $40 \times 0.60 = 24$ to $40 \times 0.95 = 38$. The benefit is **10 fewer per 1,000, range 2 to 16 fewer**.
>
> Report the range, not only the 10. It reflects uncertainty in the ratio, but not doubts about bias, fit or your baseline figure.

---

### Retention Anchors

**Primitives**

- **Systematic review:** find and check studies by rules set in advance.
- **Meta-analysis:** combine results into a weighted estimate with a range.
- **Certainty of evidence:** how confident we are that the truth is near the estimate, for one outcome.
- **External validity:** whether the result applies beyond the people and settings studied.

**Causal edges**

- More information → less random wobble → narrower range.
- Shared bias → combined → the same bias, possibly looking more precise.
- Missing null results → visible pile tilts → pooled effect misleads.
- Same ratio + different baseline → different personal benefit.

**Refuted shortcuts**

- "Most studies say yes" is not a weighing.
- "It is a meta-analysis" is not a quality guarantee.
- "Screening always saves lives" does not hold.
- "20% lower relative risk" does not mean 20 fewer in 100 for you.
- "Fees reduced visits" does not show that only waste was cut.

**Five-check recall:** *Tilted? Agreeing? Sharp? Fitting? Missing?*
