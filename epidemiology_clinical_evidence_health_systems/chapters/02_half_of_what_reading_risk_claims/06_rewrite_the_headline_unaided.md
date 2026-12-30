## Rewrite the Headline, Unaided

### Advance Organizer

**Goal.** Take a health headline you have never seen and rewrite it as head counts per 1,000, with five slots filled or openly marked blank:

| Slot | Question it answers |
| --- | --- |
| **Who** | Which people were studied, and compared with whom? |
| **Baseline** | How many per 1,000 have the outcome *without* the thing? |
| **Time** | Over how long? |
| **Benefit** | How many fewer per 1,000 with it? |
| **Harm** | How many *extra* per 1,000 get something bad because of it? |

**Refreshers.**

- *Survival curves and hazard ratios:* a survival curve shows the share still free of an event as time passes, and a hazard ratio compares how fast events happen in two groups.
- *Your baseline, not the trial's:* the same relative effect prevents more events in high-risk people than in low-risk people, if that relative effect stays constant.

**When to use this.** Use it on any claim that something raises, lowers, halves, doubles, boosts or cuts a health outcome.

> [!question] Entry Prediction  
> An advertisement says: **"Tablet cuts heart attacks by 50%! Serious bleeding rises by only 2 percentage points."**
>
> Over 5 years, 10 in 1,000 similar people *without* the tablet have a heart attack. Before calculating, guess which is larger: the number of people spared a heart attack, or the number given an extra serious bleed.

> [!check]- Answer & Why  
> **The extra bleeds are four times as many.**
>
> - Heart attacks: half of 10 is 5, so **5 per 1,000** are spared.
> - Bleeding: 2 percentage points is 2 in every 100, so **20 per 1,000** have an extra bleed.
>
> **Why it fools people:** "50%" is a share of a small group (the 10 who would have had a heart attack). "2 points" is a share of everyone. The two numbers use different rulers.
>
> Head counts alone do not say which outcome is worse. A heart attack and a bleed may differ in how serious they are, and you must weigh that separately.

### Conceptual Why + Worked Example

#### An accurate number can still mislead

A tempting rule is: "If the number is correct, the headline cannot mislead." A real case shows why this fails.

In 1995, a British drug safety committee warned that newer contraceptive pills doubled the risk of thrombosis (a blood clot). The studies behind it showed 1 woman in 7,000 having a clot on the previous pill, and 2 in 7,000 on the newer one. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC2733256)

"Doubled" was accurate. It was also only 1 extra clot per 7,000 women. The scare was followed by an estimated 13,000 extra abortions in England and Wales the next year. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC2733256)

In head counts, clots went from about 1.4 to about 2.9 per 10,000 women. The short summary above also gives no time span, so by our method that slot stays blank.

A reader does not receive a number alone. The reader receives a number **plus a picture of how big it is**. If the headline leaves out what is needed to draw that picture, the reader fills it in, often wrongly.

#### Two new tools

**Missing-baseline detection** means noticing that a change is reported with no starting amount. The test is to try completing this sentence:

> "Without it, ___ in 1,000 have the outcome."

If you cannot, "50% lower" could mean 500 fewer per 1,000 or 1 fewer per 10,000. Do not guess the blank.

**Mismatched framing of benefits and harms** means reporting the good and the bad on different rulers, typically the benefit as a relative change (large-looking) and the harm as an absolute number (small-looking). It can also run the other way. It appears in research papers too: one review of high-impact journals found that a third of studies reporting both benefits and harms did not use the same measure for both. [researchonline.lshtm.ac.uk](https://researchonline.lshtm.ac.uk/id/eprint/8537/)

#### The procedure

```mermaid
flowchart TD
    A["1. Name the headline's number:<br/>relative, absolute, or other"] --> B["2. Find the baseline"]
    B --> C["3. Find who was studied<br/>and for how long"]
    C --> D["4. Benefit: fewer per 1,000"]
    D --> E["5. Harm: extra per 1,000,<br/>same group, same time"]
    E --> F{"6. Any slot blank?"}
    F -- Yes --> G["State exactly what<br/>cannot be judged"]
    F -- No --> H["Write the full sentence"]
    G --> H
```

#### Worked example

**Headline:** "Breakthrough tablet slashes stroke risk by 25%. Fainting was uncommon, at 3%."

**Study details** (invented for practice): adults over 60 with high blood pressure were randomly split into two groups of 4,000 and followed for 4 years. One group took the tablet, the other a placebo (a dummy tablet that looks the same).

| Outcome | Placebo group | Tablet group |
| --- | --- | --- |
| Stroke | 320 | 240 |
| Fainting that needed a clinic visit | 40 | 120 |

**Step 1. Name the number.** "25%" is a relative reduction. *Why:* it compares two risks with each other and hides how big either one is.

**Step 2. Find the baseline.** $320 \div 4{,}000 = 80$ per 1,000. *Why:* this is what happens without the tablet, the starting point for any change.

**Step 3. Who and how long.** Adults over 60 with high blood pressure, 4 years. *Why:* a risk over 4 years is a different quantity from a risk over 1 year.

**Step 4. Benefit.** With the tablet: $240 \div 4{,}000 = 60$ per 1,000. So $80 - 60 = 20$ fewer strokes per 1,000. The number needed to treat is $1{,}000 \div 20 = 50$. *Why:* subtraction gives people, not proportions of a proportion.

**Step 5. Harm.** Fainting goes from 10 to 30 per 1,000, so **20 extra**. The number needed to harm is 50. *Why:* the "3%" was the total in the tablet group. It was not the extra amount, and it hid that fainting had tripled.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 230" width="100%" role="img" aria-label="Per 1,000 people over 4 years, strokes fall from 80 to 60 and fainting rises from 10 to 30, drawn on the same scale.">  
<title>Same 1,000 people, same ruler (svg_diagram)</title>  
<g fill="currentColor" font-family="sans-serif" font-size="14">  
<text x="0" y="18" font-weight="bold" font-size="15">Per 1,000 people, same ruler (svg_diagram)</text>  
<text x="0" y="48" font-weight="bold">Strokes</text>  
<text x="0" y="74">Without tablet</text>  
<text x="0" y="102">With tablet</text>  
<text x="0" y="142" font-weight="bold">Fainting</text>  
<text x="0" y="168">Without tablet</text>  
<text x="0" y="196">With tablet</text>  
<rect x="130" y="60" width="400" height="20" fill="`#4a7fc1`" />  
<text x="540" y="75">80</text>  
<rect x="130" y="88" width="300" height="20" fill="`#4a7fc1`" />  
<rect x="430" y="88" width="100" height="20" fill="none" stroke="currentColor" stroke-dasharray="4 3" />  
<text x="446" y="103">20 fewer</text>  
<text x="540" y="103">60</text>  
<rect x="130" y="154" width="50" height="20" fill="`#d9822b`" />  
<text x="190" y="169">10</text>  
<rect x="130" y="182" width="50" height="20" fill="`#d9822b`" />  
<rect x="180" y="182" width="100" height="20" fill="`#d9822b`" fill-opacity="0.5" stroke="currentColor" />  
<text x="290" y="197">30 (20 extra)</text>  
</g>  
</svg>

Matching the rulers exposes the trick:

| Ruler | Benefit | Harm |
| --- | --- | --- |
| Relative | 25% fewer strokes | 200% more fainting (3 times as much) |
| Absolute | 20 fewer per 1,000 | 20 extra per 1,000 |

Either matched row is a fairer comparison than mixing them. Prefer the **absolute** row, because it counts people.

**Step 6. Write the sentence.**

> Out of 1,000 adults over 60 with high blood pressure, followed for 4 years, about 80 have a stroke without the tablet and about 60 with it, so 20 are spared a stroke. About 20 extra have a fainting episode that needs a clinic visit (30 instead of 10).

**Cannot judge from this:** effects beyond 4 years, effects in younger people, or other harms that were not reported.

#### Connect it to earlier units

This is "cuts your risk in half" turned into head counts, with a harm added beside it. It also extends "how many must be treated": of 50 people treated for 4 years, about 1 is spared a stroke.

Now suppose *your* stroke baseline is 20 per 1,000. If the 25% relative effect holds, the benefit shrinks to 5 per 1,000. If the extra fainting stays at 20 per 1,000 (an assumption to check, not a fact from the study), the balance of counts has changed completely.

### Faded Example

**Headline:** "New nasal spray HALVES chest infections! Nosebleeds reported by just 5%."

**Study details** (invented): 4,000 adults were randomly split into two equal groups and followed for one winter (6 months).

| Outcome | No spray (2,000) | Spray (2,000) |
| --- | --- | --- |
| Chest infection | 120 | 60 |
| Nosebleed | 20 | 100 |

> [!question] Fill the blanks
>
> 1. Baseline: ___ per 1,000 get a chest infection without the spray.
> 2. Benefit: ___ fewer per 1,000, so the number needed to treat is ___.
> 3. Harm: ___ extra nosebleeds per 1,000, so the number needed to harm is ___.
> 4. The framing mismatch is: ___.
> 5. Write the full sentence and one thing that cannot be judged.

> [!check]- Answer & Why
>
> 1. **60** per 1,000 ($120 \div 2{,}000$).
> 2. **30** fewer (from 60 to 30). NNT is $1{,}000 \div 30 \approx 33.3$, rounded up to **34**.
> 3. **40** extra (from 10 to 50). NNH is **25**.
> 4. The benefit is relative ("halves"), while the harm is an absolute total for one group ("5%"). On the relative ruler, nosebleeds are **5 times** as common.
> 5. "Out of 1,000 adults over one winter, chest infections fall from 60 to 30 with the spray, and nosebleeds rise from 10 to 50."
>
> **Cannot judge:** who these adults were (age and health are not stated), how serious either outcome was, or what happens over several winters.
>
> **Why:** nosebleeds outnumber prevented infections, but a nosebleed may be far milder. Counts set up the comparison and do not finish it.

> [!question] Now the baseline is missing  
> **"Daily energy drinks DOUBLE the risk of heart rhythm trouble."** No other figures are given. What can you write?

> [!check]- Answer & Why  
> "The baseline is not given, so the number of extra people affected **cannot be judged**. The time span, the people studied and the comparison group are also missing."
>
> You may show why it matters, clearly marked as *if* statements:
>
| If the baseline were | Doubled | Extra people |
| --- | --- | --- |
| 1 per 1,000 | 2 per 1,000 | 1 |
| 50 per 1,000 | 100 per 1,000 | 50 |
>
> **Why:** the same headline fits both rows, which differ fiftyfold in people affected. Saying "cannot be judged" is a finding. It does not mean the drinks are safe.

### Boundary Conditions & Failure Modes

#### When the arithmetic needs care

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Very rare outcome | Per 1,000 gives fractions of a person | Use per 10,000 or 100,000 for **both** benefit and harm |
| Odds ratio | Multiplying it by the baseline risk can mislead when the outcome is common | Convert risk to odds, apply the ratio, convert back |
| Hazard ratio | It compares event rates over time, not total risks | Look for survival curve values at a stated time |
| Benefit and harm over different times | Subtracting or comparing them is unfair | Report them separately and say so |
| Very few events | Random variation could produce the gap | Report the counts and the small number |

For the odds ratio row: take a baseline of 500 per 1,000 and an odds ratio of 0.5. The starting odds are 1, the new odds are 0.5, and the new risk is **333** per 1,000, not 250.

#### When the headline is not about a treatment

**Screening test: "New test is 99% accurate."** Suppose this means sensitivity and specificity are both 99%, and 1 in 1,000 people have the disease. Testing 1,000 people finds about 1 true positive and about 10 false positives. So only about 1 positive in 11 (9%) is real. The headline reports no health outcome either, so whether testing helps anyone cannot be judged from it.

**Outbreak: "Cases up 200%."** A rise from 2 to 6 per 100,000 per week and a rise from 200 to 600 both fit. Ask for the starting rate, the time window and whether the amount of testing changed.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> **"Yearly injection cuts hip fractures by 40%. Serious skin infection occurred in only 1.5% of patients."**
>
> Invented study: 6,000 women over 70 were randomly split into two equal groups and followed for 3 years. Hip fractures: 150 without the injection, 90 with it. Serious skin infection: 0.5% without it, 1.5% with it.
>
> Rewrite the headline, name the framing problem, and say what cannot be judged.

> [!check]- Answer & Why  
> **Sentence:** "Out of 1,000 women over 70, followed for 3 years, hip fractures fall from 50 to 30 with the injection, so 20 are spared one. Serious skin infections rise from 5 to 15, so 10 extra have one."
>
> - **Why 50 and 30:** $150 \div 3{,}000$ and $90 \div 3{,}000$, each scaled to 1,000.
> - **NNT and NNH:** 50 and 100.
> - **Framing problem:** the benefit is relative (40% fewer). The harm is an absolute total (1.5%), which hides that infections tripled.
> - **Cannot judge:** effects in men or younger women, effects beyond 3 years, other unreported harms, and how to weigh a fracture against an infection without knowing more about each.

> [!question] Transfer: a health-financing proposal  
> A council paper says: **"Free consultations work! Clinic visits jumped 50% in our pilot district, and the average wait is just 40 minutes."**
>
> No other figures are given. Apply the five slots. What can you conclude, and what would you ask for?

> [!check]- Answer & Why  
> **Almost no per-1,000 statement is possible yet.**
>
| Slot | Status |
| --- | --- |
| Who | One pilot district, with no comparison district |
| Baseline | Visits per 1,000 residents before the change are missing |
| Time | Missing |
| Benefit | Only clinic use is reported, with no health outcome |
| Harm or cost | The wait before the change is missing, and so is the money cost |
>
> - **Mismatched framing:** the good news is a relative jump, while the cost is a single "just 40 minutes". If the wait used to be 20 minutes, it doubled.
> - **Why more visits is not proof of better health:** when the price falls, we expect demand to rise. Some added visits may meet real need and some may not, and this figure cannot separate them.
> - **Visits are not people:** 1,500 visits per 1,000 residents could be a few residents going often.
> - **Ask for:** visits per 1,000 before and after, the same figures for a similar district over the same period, waits before and after, cost, and at least one health measure.
>
> The proposal could still be good. The paper has not yet shown how good, or at what cost.

### Retention Anchors

**Decision triggers**

- You see "halves", "doubles", "cuts" or "boosts": ask **"From how many to how many, per 1,000?"**
- You see a benefit as one kind of number and a harm as another: **put both on the same ruler.**
- You see "only", "just" or "rare": find the comparison group and compute the **extra** cases.

**Invariants**

- Benefit and harm need the same denominator (per 1,000), a comparison group and a stated time.
- A blank slot stays blank. An *if* scenario must be labelled as one.
- Every rewrite ends with what cannot be judged.

**Common error traps**

| Trap | Correction |
| --- | --- |
| "The number is accurate, so the headline is fair." | Accurate numbers mislead when the baseline, time or matching harm is missing. |
| "50% lower means my risk falls by 50 points." | It is 50% *of your baseline*, if the effect carries over to you. |
| "3% had the side effect, so it caused 3%." | Subtract the rate in the comparison group. |
| "No harm was mentioned, so there is none." | The harm slot is blank, which is not the same as zero. |
