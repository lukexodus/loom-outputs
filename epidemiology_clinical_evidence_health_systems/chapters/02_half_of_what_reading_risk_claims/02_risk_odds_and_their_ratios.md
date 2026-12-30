## Risk, Odds, and Their Ratios

### Advance Organizer

**Goal:** From one set of head counts, compute two kinds of comparison, and judge when the second one can safely be read like the first.

**Refresher (ch02.it01):** A claim like "cuts your risk in half" becomes meaningful once you turn it into head counts for each group.

**Link back (ch00.it03):** You can compare two numbers by subtracting or by dividing. Subtracting gave you the *absolute difference*. This unit is about two ways of dividing.

**When to use this:** A study, headline or proposal says one group is "3 times as likely" to have something happen, or has "3 times the odds." Those phrases can mean very different things.

All studies below are invented to make the arithmetic clear.

> [!question] Entry Prediction  
> Of 1,000 patients on an old medicine, 500 felt drowsy. A report says a new medicine has "three times the odds" of drowsiness. A reader takes this to mean three times the *risk*.
>
> How many of 1,000 patients on the new medicine would that reader expect to be drowsy? What goes wrong?

> [!check]- Answer & Why  
> The reader would expect $3 \times 500 = 1{,}500$ drowsy people out of 1,000, which is **impossible**. A share of people cannot pass 100%.
>
> The study had actually counted 750 drowsy out of 1,000, which is 1.5 times the risk. The "three" describes something else, called *odds*.

---

### Conceptual Why + Worked Example

#### Same people, two denominators

Take 10 patients. Two get a headache.

- **Risk** is the share of the *whole group* with the outcome (the thing you are counting): $2/10 = 0.20$.
- **Odds** compare those *with* the outcome to those *without* it: $2/8 = 0.25$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 200" role="img" aria-label="Ten patients, two with headache. Risk divides 2 by all 10. Odds divide 2 by the other 8." style="max-width:100%;height:auto;font-family:sans-serif">  
 <title>Risk and odds from the same 10 patients (svg_diagram)</title>  
 <text x="256" y="18" text-anchor="middle" font-size="14" fill="currentColor">Risk vs odds (svg_diagram): filled = headache</text>  
 <g fill="`#d9730d`" stroke="currentColor" stroke-width="1.5">  
 <circle cx="40" cy="50" r="16" /><circle cx="88" cy="50" r="16" />  
 </g>  
 <g fill="none" stroke="currentColor" stroke-width="1.5">  
 <circle cx="136" cy="50" r="16" /><circle cx="184" cy="50" r="16" /><circle cx="232" cy="50" r="16" /><circle cx="280" cy="50" r="16" /><circle cx="328" cy="50" r="16" /><circle cx="376" cy="50" r="16" /><circle cx="424" cy="50" r="16" /><circle cx="472" cy="50" r="16" />  
 <path d="M24 74 V84 H488 V74" />  
 <path d="M24 130 V140 H104 V130" />  
 <path d="M120 130 V140 H488 V130" />  
 </g>  
 <g font-size="14" fill="currentColor" text-anchor="middle">  
 <text x="256" y="104">Risk: 2 ÷ all 10 = 0.20</text>  
 <text x="64" y="158">2 with</text>  
 <text x="304" y="158">8 without</text>  
 <text x="256" y="188">Odds: 2 ÷ 8 = 0.25</text>  
 </g>  
</svg>

**Why they differ:** Odds leave the affected people out of the bottom number. A smaller bottom number gives a bigger result.

| Risk | Odds | How close? |
| --- | --- | --- |
| 1% | $1/99 \approx 0.0101$ | Almost identical |
| 10% | $10/90 \approx 0.11$ | Close |
| 50% | $50/50 = 1$ | Odds are double |
| 90% | $90/10 = 9$ | Odds are ten times larger |

Risk stops at 1 (everyone). Odds have no ceiling.

#### Turning them into ratios

Lay the counts out as a two-way table:

|  | Outcome: yes | Outcome: no | Total |
| --- | --- | --- | --- |
| Group of interest | $a$ | $b$ | $a+b$ |
| Comparison group | $c$ | $d$ | $c+d$ |

The **risk ratio** (often called *relative risk*) divides one risk by the other:

$$
\text{risk ratio} = \frac{a/(a+b)}{c/(c+d)}
$$

The **odds ratio** divides one odds by the other:

$$
\text{odds ratio} = \frac{a/b}{c/d} = \frac{a \times d}{b \times c}
$$

For either ratio, 1 means no difference, above 1 means the outcome is more frequent in the group of interest, and below 1 means less frequent.

```mermaid
flowchart TD
    A["Counts in a two-way table"] --> B["Risk: yes ÷ row total"]
    A --> C["Odds: yes ÷ no"]
    B --> D["Risk ratio"]
    C --> E["Odds ratio"]
    D --> F{"Outcome rare in BOTH groups?"}
    E --> F
    F -->|"Yes"| G["Odds ratio is close to risk ratio"]
    F -->|"No"| H["Odds ratio can sit far from risk ratio"]
```

#### Worked example: one drug, two side effects

A study gives 1,000 people a drug and 1,000 a dummy pill. It counts a **rash** and a **headache**.

| Side effect | Drug: yes / no | Dummy pill: yes / no |
| --- | --- | --- |
| Rash | 6 / 994 | 2 / 998 |
| Headache | 600 / 400 | 200 / 800 |

| Step | Rash (rare) | Headache (common) | Why this step |
| --- | --- | --- | --- |
| 1. Risks | 0.006 and 0.002 | 0.60 and 0.20 | Divide by *everyone* in the row |
| 2. Risk ratio | $0.006/0.002 = 3$ | $0.60/0.20 = 3$ | Compare the shares |
| 3. Odds | $6/994$ and $2/998$ | $600/400 = 1.5$ and $200/800 = 0.25$ | Divide by *the rest* |
| 4. Odds ratio | $\approx 3.01$ | $1.5/0.25 = 6$ | Compare the odds |

**Read the result:** Both side effects have a risk ratio of 3. The odds ratio is about 3 for the rash but **6** for the headache.

- **Rare outcome:** 994 "without" is nearly the same as 1,000 "total," so odds barely differ from risk.
- **Common outcome:** 400 "without" is far smaller than 1,000 "total," so odds and risk separate.

The subtraction view adds what both ratios hide: the rash affects **4** extra people per 1,000, while the headache affects **400**. A ratio alone does not tell you how likely you are to be affected.

#### "Odds ratio 3" does not fix the risk ratio

Each study below has an odds ratio of exactly 3. In each one, the group of interest has three times as many "yes" people and the same number of "no" people as the comparison group.

| Comparison group (yes / no) | Group of interest (yes / no) | Risks compared | Risk ratio |
| --- | --- | --- | --- |
| 1 / 999 | 3 / 999 | 0.3% vs 0.1% | 2.99 |
| 10 / 990 | 30 / 990 | 2.9% vs 1% | 2.94 |
| 100 / 900 | 300 / 900 | 25% vs 10% | 2.5 |
| 250 / 750 | 750 / 750 | 50% vs 25% | 2.0 |
| 500 / 500 | 1,500 / 500 | 75% vs 50% | 1.5 |
| 800 / 200 | 2,400 / 200 | 92% vs 80% | 1.15 |

**Why the risk ratio shrinks:** Tripling the "yes" count also enlarges the group's *total*. When "yes" is tiny, the total hardly changes. When "yes" is large, the total grows a lot and holds the risk down.

---

### Faded Example

After a town festival, investigators compare 1,000 people who ate at one stall with 1,000 who did not.

| Outcome | Ate: yes / no | Did not eat: yes / no |
| --- | --- | --- |
| Stomach upset | 800 / 200 | 500 / 500 |
| Hospital admission | 4 / 996 | 2 / 998 |

> [!question] Fill the gaps (stomach upset)
>
> 1. Risks: $800/1000 = 0.80$ and $500/1000 = 0.50$
> 2. Risk ratio: ______
> 3. Odds: ______ and ______
> 4. Odds ratio: ______

> [!check]- Answer & Why
>
> - **Risk ratio:** $0.80/0.50 = 1.6$
> - **Odds:** $800/200 = 4$ and $500/500 = 1$. The bottom number is the people who stayed well.
> - **Odds ratio:** $4/1 = 4$
>
> Upset was very common, so "4 times the odds" is far from "1.6 times the risk."

> [!question] Predict, then check (hospital admission)  
> Before calculating, will the odds ratio be near the risk ratio or far from it? Then compute both.

> [!check]- Answer & Why  
> **Near**, because admission was rare in *both* groups.
>
> Risk ratio $= 0.004/0.002 = 2$. Odds ratio $= (4 \times 998)/(996 \times 2) \approx 2.004$.
>
> One event and one set of people can give a close match for one outcome and a wide gap for another. Judge each outcome separately.

---

### Boundary Conditions & Failure Modes

#### 1. Common outcomes stretch the odds ratio away from 1

When the risks differ, the odds ratio lies on the same side of 1 as the risk ratio, but farther from 1. This works in both directions.

In the festival study, compare *not eating* with *eating*. The risk ratio is $0.50/0.80 \approx 0.63$, while the odds ratio is $1/4 = 0.25$. Reading 0.25 as risk would turn a 37% lower risk into a "75% lower risk."

#### 2. "Rare" is a matter of degree

There is no sharp line. A common rule of thumb is under 10% in **both** groups. Within that limit, the two ratios differ by roughly 11% at most. Checking only the comparison group can mislead: in the table above, a 10% comparison risk came with a 25% risk in the other group.

#### 3. When researchers choose how many sick and well people to include

Suppose someone studying the headache data keeps all 800 people with headaches but only a random tenth of those without.

|  | Headache | No headache |
| --- | --- | --- |
| Drug | 600 | 40 |
| Dummy pill | 200 | 80 |

- The apparent "risks" are $600/640 = 94\%$ and $200/280 = 71\%$, giving a ratio of 1.3. These are **meaningless**, because the researcher's choice set the share with headaches.
- The odds ratio is $(600 \times 80)/(40 \times 200) = 6$, **unchanged**.

This is one reason odds ratios appear in research. In such a study you cannot get the risk ratio from the table. The odds ratio stands in for it well only if the outcome is rare in the wider population.

#### 4. A zero can break the division

If the number being divided by is zero, the calculation has no answer. Very small counts also make either ratio swing widely through random variation.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A hospital compares a new care routine with the old one, 500 surgery patients each.
>
| Outcome | New: yes | Old: yes |
| --- | --- | --- |
| Wound infection | 10 | 20 |
| Nausea | 150 | 300 |
>
> For each outcome, find the risk ratio and odds ratio. For which one could you safely read the odds ratio as a risk ratio?

> [!check]- Answer & Why  
> First find the "no" counts by subtracting from 500.
>
> **Infection:** risks are 2% and 4%, so the risk ratio is **0.5**. Odds ratio $= (10 \times 480)/(490 \times 20) \approx$ **0.49**.
>
> **Nausea:** risks are 30% and 60%, so the risk ratio is **0.5**. Odds ratio $= (150 \times 200)/(350 \times 300) \approx$ **0.29**.
>
> Only **infection** is safe to read that way, since it is rare in both groups. For nausea, the risk was halved, but the odds ratio suggests a cut of about 71% if misread.
>
> The absolute differences are 20 fewer infections and 300 fewer cases of nausea per 1,000.

> [!question] Transfer: a health-financing proposal  
> A proposal states: "Insured residents had an odds ratio of 3 for visiting a clinic, so expanding insurance will triple the number of people coming in."
>
> The underlying counts are 750 of 1,000 insured and 500 of 1,000 uninsured residents visiting. What is wrong?

> [!check]- Answer & Why  
> The odds are $750/250 = 3$ and $500/500 = 1$, so the odds ratio of 3 is correct. The risk ratio is $0.75/0.50 = 1.5$. ("Risk" here just means the share who visited, good or bad.)
>
> The share visiting is **1.5 times** as high, or 250 more people per 1,000. It could not triple, since that would mean 1,500 of 1,000.
>
> A planner relying on "triple" would badly overestimate demand. These counts also do not show that insurance *caused* the gap, because the two groups may differ in other ways.

---

### Retention Anchors

**Decision triggers**

- You see "odds": ask, "How common was the outcome in each group?"
- You see "times as likely": ask whether the source computed a risk ratio or an odds ratio.
- You see any ratio: also find the two risks and subtract them.

**Invariants**

- Risk = yes ÷ **everyone**. Odds = yes ÷ **the rest**.
- Rare in both groups: odds ratio ≈ risk ratio.
- Common outcome with differing risks: odds ratio is farther from 1.

**Common error traps**

- "An odds ratio of 3 means three times the risk." With the examples above, it matched anything from 2.99 down to 1.15 times the risk.
- Calling a condition rare after checking only one group.
- Computing risk from a table where the researcher chose how many sick and well people to include.
- Treating a large ratio as a large personal effect.
