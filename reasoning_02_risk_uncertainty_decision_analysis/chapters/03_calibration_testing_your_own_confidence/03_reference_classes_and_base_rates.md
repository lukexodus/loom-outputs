## Reference Classes and Base Rates

### Advance Organizer

In your first calibration test, you compared how sure you felt (**confidence level**) with how often you were right (**hit rate**). The difference was your **calibration gap**. This unit tackles the next question: *where should a forecast's number come from in the first place?*

The tool you need is proportion, which is a part divided by its whole. "5 out of what?" matters as much as the 5.

The method is to look at how often similar cases turned out, and only then look at what is special about yours.

> [!question] Entry Prediction  
> A team must move a company's billing system to new software. The lead has a detailed task list and says, "I'm 90% sure we finish within 6 months."
>
> 1. Write down **your** probability that they finish within 6 months.
> 2. Which **one** extra fact would help you most?
>    - (A) A more detailed task list
>    - (B) How enthusiastic the team is
>    - (C) How long earlier, similar migrations took

> [!check]- Answer & Why  
> **(C).** A more detailed list mostly describes the problems the team has already thought of. Earlier projects also ran into problems nobody listed, and their finishing times include the effects.
>
> Detail and enthusiasm can raise confidence without raising accuracy. Keep your number, because you will compare it with the worked example below.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete cases

Suppose you find records of 20 billing migrations at firms of similar size (illustrative data).

| Outcome | Months taken | Count out of 20 |
| --- | --- | --- |
| Done within 6 months | 5, 5, 6, 6, 6 | 5 |
| 7 to 9 months | 7, 8, 8, 9, 9 | 5 |
| 10 to 12 months | 10, 10, 11, 12 | 4 |
| More than 12 months | 13, 14, 15, 18 | 4 |
| Abandoned | never finished | 2 |

Three terms describe what you just did:

- A **reference class** is the set of past cases you treat as similar to yours. Here it is these 20 migrations.
- A **base rate** is the share of that class in which the event happened. Here, 5 of 20 finished within 6 months, which is 25%.
- The **outside view** starts from that share. Its opposite, the **inside view**, builds a forecast only from the details of your own case, such as the task list.

#### Step 2: Worked example

**1. Make the question checkable.** "Is the new system handling all billing 6 months from the start date?"  
*Why:* without an event and a deadline, you cannot count which past cases succeeded.

**2. Count the base rate.**

$$
\text{base rate}=\frac{\text{cases where it happened}}{\text{all cases in the class}}=\frac{5}{20}=0.25
$$

*Why:* the 2 abandoned projects stay in the 20. Removing them would count only projects that survived.

**3. Look for a real difference.** Your team works on this full time. In the records:

| Staffing | Done within 6 months |
| --- | --- |
| Full time | 4 of 10 (40%) |
| Part time | 1 of 10 (10%) |

*Why:* an adjustment needs two answers of "yes". Does your case really have this feature? Do past cases show that the feature goes with different results?

**4. Adjust, with caution.** Move from 25% toward 40%, and settle on about **30%**.  
*Why:* with only 10 full-time cases, one project changes the rate by 10 points. This is small-sample noise. Stopping partway is a judgment, so record the range (25% to 40%) along with your number.

#### Step 3: Use the number in a decision

Management can book the shutdown of the old system for month 6. That saves $90k if the new system is ready and costs $60k if it is not.

```mermaid
flowchart LR
    D["Choose"] -->|Book shutdown| C(("Ready in 6 months?"))
    D -->|Stay flexible| Z["0"]
    C -->|"Yes, chance p"| W["Gain 90k"]
    C -->|"No, chance 1 - p"| L["Lose 60k"]
```

The expected value of booking, in thousands of dollars, is

$$
90p-60(1-p)=150p-60
$$

The break-even probability is $p=0.40$. At your forecast of 0.30, booking is worth $-15$, or a loss of $15k on average. At the lead's 0.90, it looks like a gain of $75k. The starting number changes the choice.

#### Step 4: The general rule

```mermaid
flowchart TD
    A["Write the event and deadline"] --> B["List 2 or 3 candidate reference classes"]
    B --> C["Count cases and successes in each"]
    C --> D["Pick a starting base rate and keep the range"]
    D --> E{"Does a real difference have evidence behind it?"}
    E -->|Yes| F["Adjust toward the subgroup rate"]
    E -->|No| G["Stay at the base rate"]
    F --> H["Check whether the decision flips within the range"]
    G --> H
```

**Invariant rule:** outside view first, then case-specific adjustments, each backed by evidence.

### First-Principles Mechanism & Misconceptions

#### Why this works

A plan is a list of branches someone managed to imagine. A record of past cases also contains the effects of branches nobody imagined: a key person leaving, bad data, a supplier delay. You don't have to name each one for it to be counted.

This connects to missing branches in decision trees. A base rate is a partial defence against them, though it cannot include something that never happened in the class.

#### Misconception 1: "This case is unique, so past frequencies don't apply"

> [!question] Predict  
> A team writing a new school curriculum expects to finish in 1.5 to 2.5 years. One member knows of similar teams. How much could their record differ from this estimate?

> [!check]- Refute and Repair  
> Daniel Kahneman reports this case from his own experience in *Thinking, Fast and Slow*. The colleague recalled that about 40% of similar teams never finished, and that those which did took 7 to 10 years. Kahneman's project took about 8 years.
>
> **Refute:** every past project was unique in its details. They still shared causes of delay.
>
> **Repair:** treat "we are different" as a claim to test. Name the difference, then show evidence that it changes results. A class needs members with similar causes at work, not identical members.

#### Misconception 2: "The first reference class I find is the right one"

Your billing project belongs to several classes at once.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 400" role="img" aria-labelledby="rc-title" font-family="sans-serif" font-size="14">  
<title id="rc-title">Three rival reference classes for one project (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="400" fill="`#ffffff`" />  
<text x="320" y="22" text-anchor="middle" font-weight="bold" fill="`#111111`">Three rival classes, one project (svg_diagram)</text>  
<circle cx="250" cy="170" r="130" fill="`#4c78a8`" fill-opacity="0.18" stroke="`#4c78a8`" stroke-width="2" />  
<circle cx="390" cy="170" r="130" fill="`#f58518`" fill-opacity="0.18" stroke="`#f58518`" stroke-width="2" />  
<circle cx="320" cy="270" r="110" fill="`#54a24b`" fill-opacity="0.18" stroke="`#54a24b`" stroke-width="2" />  
<g text-anchor="middle" fill="`#111111`">  
<text x="185" y="110">Similar billing</text>  
<text x="185" y="129">migrations</text>  
<text x="185" y="148" font-weight="bold">5/20 = 25%</text>  
<text x="455" y="110">All our software</text>  
<text x="455" y="129">projects</text>  
<text x="455" y="148" font-weight="bold">33/60 = 55%</text>  
<text x="320" y="325">This team's jobs</text>  
<text x="320" y="345" font-weight="bold">6/8 = 75%</text>  
<circle cx="320" cy="195" r="6" fill="`#111111`" />  
<text x="320" y="218">Your project</text>  
</g>  
</svg>

The billing class counts "done within 6 months". The other two count "met its own deadline". Compare classes with four questions:

| Question | Why it matters |
| --- | --- |
| Do the cases share the causes that drive the result? | Fixing a small report is unlike replacing billing. |
| Is the same event counted the same way? | A generous deadline is easy to meet. |
| Are there enough cases? | In 6 of 8, one case moves the rate 12.5 points. |
| Are failures and abandoned cases included? | Leaving them out inflates the rate. |

The billing class is the best starting point here. It matches the task and the event, although it knows less about your company.

With a break-even of 40%, the three rates of 25%, 55% and 75% do not agree on the decision. Say so in your memo. When sound classes disagree, the chance is **contested**, not known.

#### Boundary conditions

**No close class.** Widen it to cases with similar causes, report a wider range, and prefer choices you can reverse. If no defensible class exists, you are facing deep uncertainty.

**A changed world.** Old cases mislead if the tools, rules or process that drove their results have changed.

**Extreme cases.** Do not assume results cluster evenly around a typical value. Suppose 19 projects each overran by $10k and one by $810k. The mean is $50k and the median is $10k. Neither tells you that 1 in 20 overran by more than $500k. Report that share and the worst case, and remember that the next worst case may be larger.

**Ruin.** A base rate describes a group of cases. If 1 in 20 ventures ends in ruin and you stake everything 20 times in a row, with independent rounds, your chance of surviving is $0.95^{20}\approx0.36$. A small one-time risk is not a small repeated risk.

### Contrasting Cases

| Case | Reasoning offered | Verdict |
| --- | --- | --- |
| **Hiring:** still employed in 2 years? | 9 of 15 past hires into this role stayed, so start at 60%. | ✅ Clear event, relevant class, known count |
| **Renovation:** kitchen done by 1 June? | 6 of this contractor's 24 similar kitchens met a comparable schedule, so start at 25%. | ✅ Same kind of job and same event |
| **Non-example: plan only** | "The week-by-week plan fits, so 95%." | ❌ Inside view with no comparison |
| **Non-example: memorable stories** | "I can name 3 famous failed launches, so launches usually fail." | ❌ No denominator: 3 out of how many? |
| **Non-example: class too narrow** | "The one oak kitchen we did in spring was on time, so 100%." | ❌ One case is mostly noise |

> [!question] Faded Example: finish the forecast  
> A delivery company asks: "Will our new-city launch break even within 12 months?"
>
> - **Given:** 3 of 12 earlier launches did.
> - **Given:** the new city is densely populated. Among earlier launches, 2 of 4 dense cities broke even, against 1 of 8 other cities.
> - **Given:** success gains $500k and failure loses $200k. Not launching is worth 0.
>
> Find (1) the base rate, (2) a justified adjusted forecast and range, (3) the break-even probability, and (4) your advice.

> [!check]- Answer & Why
>
> 1. **Base rate:** $3/12=25\%$.
> 2. **Adjustment:** density applies to this city and goes with better results (50% against 12.5%). Only 4 dense cases exist, so move partway, perhaps to 35%, within a range of 25% to 50%.
> 3. **Break-even:** $500p-200(1-p)=0$ gives $p=2/7\approx29\%$.
> 4. **Advice:** at 35% the expected value is +$45k, but at 25\% it is −$25k. The decision flips within the range. If one dense launch had failed instead, the dense rate would be 1 of 4, the same as the overall rate. Look for more cases or test on a smaller scale before committing.

### Exit Check (Unassisted Production)

Answer each from memory. Before opening an answer, write your confidence from 50% to 100%. Afterwards, compare your average confidence with your hit rate. Four questions are too few to judge your calibration, so save the results with later ones.

> [!question] 1. Mechanism recall  
> Why should the base rate come before the details of the case?

> [!check]- Answer & Why  
> Past results include the effects of problems a plan may never list. Starting there anchors the forecast to what happened. Details then move it only as far as evidence supports. Starting with details invites a tidy story that raises confidence more than accuracy.

> [!question] 2. Discrimination  
> Which gives a usable starting point for "Will we launch by the fixed date?"
>
> - (a) "Our lead has done this and feels 80% sure."
> - (b) "7 of 28 fixed-date launches at firms like ours met the date."
> - (c) "Several big launches in the news slipped."

> [!check]- Answer & Why  
> **(b)**, with a base rate of 25%. It has a defined class, the same event and a denominator. (a) is a degree of belief without a comparison class. It may matter if the lead has a checked record of accurate forecasts. (c) has no total, and news favours dramatic cases.

> [!question] 3. Novel transfer  
> A city memo says: "Our top engineering firm makes us 85% sure the flood barrier will be done in 3 years. Cancel next year's temporary flood defences."
>
> Records show these on-time rates:
>
> - flood barriers nationally: 2 of 8
> - city projects over $10m: 14 of 40
> - this firm's jobs, mostly small road repairs: 24 of 30
>
> Cancelling saves $2m if the barrier is ready. If it is not, the expected cost is $18m. What do you advise?

> [!check]- Answer & Why  
> **Keep the temporary defences.** The rates are 25%, 35% and 80%. The first two are better starting points because the firm's small road repairs involve different causes of delay. The first has only 8 cases, so report roughly 25% to 35%.
>
> Cancelling is worth $2p-18(1-p)=20p-18$ million, so it breaks even at $p=90\%$. Even the memo's 85% gives −$1m. The advice holds across every class. A severe flood may also cause harm that an average hides.

> [!question] 4. Spiral link  
> A vendor says, "We have completed 9 migrations successfully, so yours is safe." What do you ask, and which branch may be missing from the tree?

> [!check]- Answer & Why  
> Ask, **"9 out of how many attempts?"** Nine of 10 is 90%, while 9 of 30 is 30%. Also ask what counted as success. The missing branch may be "abandoned partway" or "finished but failed in use". Both belong in the denominator, and any that can happen to you belong in your decision tree.

### Retention Anchors

**Primitives**

- **Reference class:** the past cases you compare yours with.
- **Base rate:** cases where the event happened, divided by all cases in the class.
- **Outside view:** start from the base rate, then adjust for your case.

**Causal edges**

- Past results → include problems your plan may not list.
- Different class → different base rate → possibly a different decision.
- Smaller class → noisier rate → more caution in using it.
- Evidence of a real difference → adjustment away from the base rate.

**Refuted misconceptions**

- "My case is unique." Unique details can coexist with shared causes.
- "The first class will do." Compare rival classes and check whether the choice changes.
- "More detail and confidence mean more accuracy." Only checking forecasts against results shows accuracy.
- "The average describes the risk." Check extreme cases, ruin and repeated exposure separately.
