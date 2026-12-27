## Rebuilding a Fair Overall Rate by Hand

**[Inference] This label covers the whole unit, because some parts are reasoned judgments rather than checked facts.** Those parts are marked where they appear, and practice studies marked "made up" are invented.

### Advance Organizer

**Goal.** Take two treatments that faced different kinds of cases and work out how they would compare if both faced the **same** kinds.

**What you already need.** In The Kidney Stone Table That Flips, one treatment won for small stones and for large stones but lost in the combined totals, because the two treatments got very different shares of hard cases.

**When to use this procedure.** Use it when all three are true:

1. You are comparing outcome rates between groups.
2. A recorded third thing (a confounder) affects both which group a case lands in and how it turns out.
3. You have each group's counts inside every slice of that third thing.

**The learning path.** First you will see that an overall rate is a weighted average. We need that first, because the whole method consists of changing the weights.

> [!question] Entry Prediction  
> Here are the kidney stone results. The data come from a 1986 study by Charig and colleagues.  
> [nlm.nih.gov](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9960320/)
>
| Stone size | Open surgery (success) | Keyhole removal (success) |
| --- | --- | --- |
| Small | 81 of 87 = 93.1% | 234 of 270 = 86.7% |
| Large | 192 of 263 = 73.0% | 55 of 80 = 68.8% |
| All | 273 of 350 = 78.0% | 289 of 350 = 82.6% |
>
> Suppose each treatment had faced the same blend: 357 small-stone and 343 large-stone patients. Will open surgery's overall rate be above or below 78.0%? Will keyhole removal's be above or below 82.6%?

> [!check]- Answer & Why  
> Open surgery should go **up**. It actually faced mostly large stones (263 of 350), so an evenly blended group is easier than the one it had.
>
> Keyhole removal should go **down**. It faced mostly small stones (270 of 350), so the blended group is harder than the one it had.

### Conceptual Why + Worked Example

#### Warm-up: one player, two records

A basketball player scores on 90% of easy shots and 30% of hard shots. Her skill never changes.

| Day | Easy shots | Hard shots | Expected baskets | Overall rate |
| --- | --- | --- | --- | --- |
| Monday | 8 | 2 | 7.2 + 0.6 = 7.8 | 78% |
| Tuesday | 2 | 8 | 1.8 + 2.4 = 4.2 | 42% |

The overall rate fell by 36 percentage points only because the **case mix** changed. A case mix is the share of each kind of case in a group.

An overall rate is therefore a **weighted average**: each slice's rate counts in proportion to that slice's share. That share is called its **weight**.

> [!question] Checkpoint  
> On Wednesday she takes 5 easy and 5 hard shots. What overall rate do you expect, and why?

> [!check]- Answer & Why  
> $0.5 \times 90\% + 0.5 \times 30\% = 60\%$. Each kind of shot makes up half the day, so each rate gets half the weight.

#### The idea: force both mixes to match

A **common case mix** (also called a **standard mix**) is one blend of cases that you apply to *every* group being compared.

An **adjusted rate** is the overall rate a group would have on that blend, assuming its rate inside each slice stayed the same.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 205" role="img" style="max-width:100%;height:auto" font-family="sans-serif" font-size="14">  
<title>Case mix of each treatment compared with the common mix (svg_diagram)</title>  
<text x="10" y="18" fill="currentColor" font-weight="bold">Who was in each group? (svg_diagram)</text>  
<text x="10" y="58" fill="currentColor">Open surgery</text>  
<rect x="170" y="38" width="99" height="32" fill="`#9ecae1`" />  
<rect x="269" y="38" width="301" height="32" fill="`#fdae6b`" />  
<text x="219" y="59" text-anchor="middle" fill="#111">small 87</text>  
<text x="420" y="59" text-anchor="middle" fill="#111">large 263</text>  
<text x="10" y="108" fill="currentColor">Keyhole removal</text>  
<rect x="170" y="88" width="309" height="32" fill="`#9ecae1`" />  
<rect x="479" y="88" width="91" height="32" fill="`#fdae6b`" />  
<text x="324" y="109" text-anchor="middle" fill="#111">small 270</text>  
<text x="524" y="109" text-anchor="middle" fill="#111">large 80</text>  
<line x1="10" y1="138" x2="570" y2="138" stroke="currentColor" stroke-dasharray="4 4" />  
<text x="10" y="172" fill="currentColor" font-weight="bold">Common mix</text>  
<rect x="170" y="152" width="204" height="32" fill="`#9ecae1`" />  
<rect x="374" y="152" width="196" height="32" fill="`#fdae6b`" />  
<text x="272" y="173" text-anchor="middle" fill="#111">small 357 (51%)</text>  
<text x="472" y="173" text-anchor="middle" fill="#111">large 343 (49%)</text>  
</svg>

The top two bars differ sharply. The bottom bar is the single blend both treatments will now be scored on.

#### Worked example: four steps

**Step 1. Get each rate inside each slice.**

|  | Small | Large |
| --- | --- | --- |
| Open surgery | 93.1% | 73.0% |
| Keyhole removal | 86.7% | 68.8% |

*Why:* inside a slice, stone size is roughly held fixed, so these comparisons are closer to like with like.

**Step 2. Choose one common mix.** Use everyone in the study:

- Small: 87 + 270 = 357 out of 700, a weight of 0.51.
- Large: 263 + 80 = 343 out of 700, a weight of 0.49.

*Why:* it describes the patients actually studied, and it favors neither treatment's own blend. Other choices are allowed, but you must state which you used.

**Step 3. Rebuild each overall rate with those same weights.**

First picture it in people. If open surgery treated all 700:

- Small: 93.1% of 357 is about 332 successes.
- Large: 73.0% of 343 is about 250 successes.
- Total: about 582 of 700, or about 83%.

Now write the same thing as a weighted average:

$$
\text{Open} = (93.1 \times 0.51) + (73.0 \times 0.49) = 83.3\%
$$

$$
\text{Keyhole} = (86.7 \times 0.51) + (68.8 \times 0.49) = 77.9\%
$$

*Why:* both lines now use identical weights, so a difference in stone-size mix can no longer create a gap.

**Step 4. Compare the adjusted rates.**

$$
83.3\% - 77.9\% = 5.4 \text{ percentage points in favor of open surgery}
$$

| Comparison | Open | Keyhole | Who is ahead |
| --- | --- | --- | --- |
| Raw (each on its own mix) | 78.0% | 82.6% | Keyhole by 4.6 points |
| Adjusted (same mix) | 83.3% | 77.9% | Open by 5.4 points |

*Why it matters:* the raw totals mixed two things, how well each treatment did and how hard its cases were. Step 3 removed the second, **as far as stone size measures it**.

#### The general rule

With two slices:

$$
\text{Adjusted rate} = (\text{rate}_1 \times \text{weight}_1) + (\text{rate}_2 \times \text{weight}_2)
$$

The weights add to 1 and are **the same for every group compared**. With more slices, add one term per slice.

### Faded Example

**Made-up study.** Two exercise routines for knee pain. "Success" means less pain after eight weeks.

| Starting pain | Routine P | Routine Q |
| --- | --- | --- |
| Mild | 18 of 20 = 90% | 68 of 80 = 85% |
| Severe | 48 of 80 = 60% | 10 of 20 = 50% |
| All | 66 of 100 = 66% | 78 of 100 = 78% |

> [!question] Fill in the missing steps
>
> - Step 1 (done): the slice rates are in the table.
> - Step 2: mild cases in total = 18 + ___ is **not** the right sum. Count patients, not successes. Mild patients = ___ , severe patients = ___ , so the weights are ___ and ___.
> - Step 3 (P started): adjusted P = (90 × ___) + (60 × ___) = ___
> - Step 3 (Q): write the whole line yourself.
> - Step 4: what is the gap, and what does it mean?

> [!check]- Answer & Why
>
> - Mild patients = 20 + 80 = 100. Severe = 80 + 20 = 100. The weights are **0.5 and 0.5**. Weights come from how many patients were in each slice, whatever their results.
> - P = (90 × 0.5) + (60 × 0.5) = **75%**.
> - Q = (85 × 0.5) + (50 × 0.5) = **67.5%**.
> - P is ahead by **7.5 points**, although Q led the raw totals by 12. Q looked better because it had far more mild cases.
>
> This adjusted gap is a fair causal estimate only if nothing else important differed between the two groups.

### Boundary Conditions & Failure Modes

#### Failure 1: The third thing was never recorded

**The tempting belief:** "We adjusted, so confounding is dealt with." This is false. The arithmetic can only re-weight slices that exist in your table.

```mermaid
flowchart TD
    S["Stone size (recorded)"] --> T["Treatment used"]
    S --> Y["Success"]
    T --> Y
    U["Something unrecorded"] -.-> T
    U -.-> Y
```

Re-weighting by stone size deals with the fork through stone size. It leaves the dashed fork in place.

Here is a **made-up** case where the true effect is zero. Motivated students pass 80% of the time and others 40%, whichever study app they use. Motivation is not recorded.

| App | Motivated | Others | Pass rate |
| --- | --- | --- | --- |
| X | 75 of its 100 users | 25 | 70% |
| Y | 25 of its 100 users | 75 | 50% |

If this same pattern appears in every school year, adjusting for school year still shows a 20-point gap. All of it is fake.

The kidney study has a real reason for caution. The open surgery cases date from 1972 to 1980, and the keyhole cases from 1980 to 1985. [Inference] Other things, such as general patient care, may have changed between those periods, and re-weighting by stone size cannot remove their influence. [scilit](https://scilit.com/publications/9908c9413f113371cdd1bd2536a12420)

#### Failure 2: A bigger study does not rescue it

Multiply every count in the app table by 1,000. The rates remain 70% and 50%. More data reduces luck-driven wobble, but it does not repair an unfair comparison.

A report may also say "p < 0.05." Roughly, this means a gap at least this large would be uncommon (under 5 times in 100) if there were no real difference **and the study's other assumptions held**. It does not check for a missing confounder, and it does not mean the claim is true.

#### Failure 3: The slices disagree about the winner

| Made-up | Easy | Hard |
| --- | --- | --- |
| Method A | 90% | 40% |
| Method B | 80% | 60% |

| Common mix | A | B | Ahead |
| --- | --- | --- | --- |
| 80% easy | 80% | 76% | A |
| 20% easy | 50% | 64% | B |

Here the choice of mix decides the winner. Report the slices separately: A did better on easy cases and B on hard ones.

#### Failure 4: Empty or tiny slices

If one method never treated a hard case, you have no hard-case rate to use. If it treated only two, the rate is very shaky, and a large weight would magnify that shakiness.

#### Limits of other study designs

| Approach | What it does | Where it can still fail |
| --- | --- | --- |
| Randomized trial | Chance, such as a computer draw, decides who gets which treatment | Small trials can get uneven mixes by luck; results may not carry over to very different kinds of cases |
| Natural experiment | Some outside event sorts people, somewhat like a draw | The sorting may be tied to other things that affect the outcome |
| Regression | Software fits a rule that can hold listed variables fixed | Unrecorded confounders remain; a poorly chosen rule can also mislead |

This unit assumes the slicing variable really is a confounder. Harder cases, where you must decide whether to split at all, come next.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Two repair shops (made up)
>
| Job type | Shop R fixed first time | Shop S fixed first time |
| --- | --- | --- |
| Simple | 45 of 50 | 135 of 150 |
| Complex | 90 of 150 | 30 of 50 |
>
> Shop S advertises a much higher overall success rate. Calculate the raw rates and the adjusted rates, using all jobs as the common mix. Is the advertisement's suggestion that S does better work supported?

> [!check]- Answer & Why  
> **Raw:** R = 135 of 200 = 67.5%. S = 165 of 200 = 82.5%. The gap is 15 points.
>
> **Common mix:** simple = 200 of 400 and complex = 200 of 400, so each weight is 0.5.
>
> **Adjusted:** R = (90 × 0.5) + (60 × 0.5) = 75%. S = (90 × 0.5) + (60 × 0.5) = 75%.
>
> The suggestion is **not supported**. The whole raw gap came from S taking more simple jobs. Adjustment can flip a gap, shrink it, enlarge it or, as here, remove it.

> [!question] Problem 2: Transfer (made up)  
> A headline says: "New seed raises harvests." The study covered 40,000 farms. Farmers chose their own seed. After adjusting for farm size, 72% of new-seed farms and 60% of old-seed farms had a good harvest, with p < 0.05.
>
> Is the causal claim justified? Name one specific rival explanation and one study that would test the claim better.

> [!check]- Answer & Why  
> **Not on this evidence.** Adjustment dealt with farm size only.
>
> **One rival:** soil quality. It could affect who buys the new seed and how good the harvest is. [Inference] If farmers with better soil chose the new seed more often, the 12-point gap overstates the seed's effect. If farmers with poorer soil chose it more often, the gap would understate it. The summary does not say which happened.
>
> **What does not help:** the 40,000 farms and the p-value do not show that the two groups were alike.
>
> **Better study:** let a random draw decide which farms or plots get the new seed, then compare harvests.

### Retention Anchors

**Decision triggers**

- "Group A did better overall" → ask what mix of cases each group faced.
- "After adjusting for…" → read the list, then name something important that is missing from it.

**The procedure:** slice rates → one common mix → weighted average for each group → compare.

**What must stay true**

- Every group gets the **same weights**.
- Weights count **cases**, not successes.
- If one group wins every slice, it wins under any common mix.

**Common error traps**

- Comparing rates that still use each group's own mix.
- Thinking adjustment handles things nobody recorded.
- Treating a large study or a small p-value as proof of a fair comparison.

**One sentence to keep:** give both groups the same mix, then compare, and remember that you have evened out only what you measured.
