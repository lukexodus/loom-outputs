## 'No Significant Difference' Is Not 'No Difference'

### Advance Organizer

You read this:

> **"New review method makes no significant difference to exam pass rates (p = 0.57)."**

The study behind it had 25 students per group. With the usual method, 12 passed (48%). With the new method, 15 passed (60%).

Many readers conclude that the method does nothing. This unit shows why the study cannot tell you that.

**Where this fits.** You already have two tools:

- **p-value:** the share of shuffles, in a "nothing is going on" world, that give a gap at least as extreme as yours. It is not the chance that a claim is true.
- **Compatible range:** the estimate plus or minus the luck margin. These are the true effect sizes that fit reasonably well with the data.

Now you will ask a new question: **if a real effect existed, would this study have been likely to catch it?**

Throughout, assume the two groups would have matched without the change. The stand-in test passes, so **luck** is the only problem left to study.

### Entry Prediction

> [!question] Entry Prediction  
> Suppose the new method **really does** raise the pass rate from 50% to 60%. That is a modest, useful gain.
>
> 1,000 schools each run their own study with 25 students per group. About how many get p < 0.05 in favor of the new method?
>
> **A)** 950 **B)** 500 **C)** 250 **D)** 75
>
> Commit to one before opening the answer.

> [!check]- Answer & Why  
> **D, about 75 of 1,000.** The effect is real in all 1,000 schools, yet more than 900 studies do not find a significant gain.
>
> With only 25 per group, luck moves the gap around by far more than 10 points. A true 10-point gain is too small to stand out from that noise.

### Intuition to Formalism

#### Concrete: the bar a gap must clear

To count as significant, a gap must be too big for luck to produce easily. Call that minimum size **the bar**.

From coin steps you know that the luck margin for one percentage is about $1/\sqrt{n}$. A gap between *two* noisy percentages wobbles more, about 1.4 times as much. So a rough bar is:

$$
\text{bar} \approx \frac{1.4}{\sqrt{n}} \quad (n = \text{people in each group})
$$

This works for rates in the middle range, roughly 20% to 80%.

For 25 per group, $\sqrt{25} = 5$, and $1.4 / 5 = 0.28$. The bar is about **28 points**, but the true gain is only **10**. Since students come in whole numbers (each is 4 points), a study actually needs an 8-student gap, or 32 points.

So a study succeeds only if luck adds a large bonus on top of the real effect.

#### Representational: 1,000 studies piled up

Each block below shows how many of the 1,000 studies landed on each observed gap. Both piles come from the **same** true 10-point gain. Orange studies cleared the bar.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 400" role="img" aria-label="With 25 per group the observed gaps spread widely and only a thin right tail clears the bar; with 400 per group they cluster near 10 and most clear it" style="max-width:100%;font-family:sans-serif;font-size:12px" fill="currentColor">  
<text x="320" y="16" text-anchor="middle" font-weight="bold">Same true effect, two study sizes (svg_diagram)</text>  
<g fill="currentColor" fill-opacity="0.25">  
<rect x="67" y="179.1" width="24" height="0.9" /><rect x="93" y="178" width="24" height="2" /><rect x="119" y="176.2" width="24" height="3.8" /><rect x="145" y="173.4" width="24" height="6.6" /><rect x="171" y="169.3" width="24" height="10.7" /><rect x="197" y="164.1" width="24" height="15.9" /><rect x="223" y="158" width="24" height="22" /><rect x="249" y="152" width="24" height="28" /><rect x="275" y="147" width="24" height="33" /><rect x="301" y="144.1" width="24" height="35.9" /><rect x="327" y="144" width="24" height="36" /><rect x="353" y="146.6" width="24" height="33.4" /><rect x="379" y="151.5" width="24" height="28.5" /><rect x="405" y="157.6" width="24" height="22.4" /><rect x="431" y="163.8" width="24" height="16.2" />  
<rect x="256" y="342.3" width="24" height="7.7" /><rect x="282" y="292.2" width="24" height="57.8" />  
</g>  
<g fill="`#e07b24`">  
<rect x="457" y="169.2" width="24" height="10.8" /><rect x="483" y="173.5" width="24" height="6.5" /><rect x="509" y="176.4" width="24" height="3.6" /><rect x="535" y="178.2" width="24" height="1.8" /><rect x="561" y="179.2" width="24" height="0.8" />  
<rect x="308" y="215.6" width="24" height="134.4" /><rect x="334" y="253" width="24" height="97" /><rect x="360" y="328.6" width="24" height="21.4" /><rect x="386" y="348.6" width="24" height="1.4" />  
</g>  
<g stroke="currentColor">  
<line x1="30" y1="180" x2="625" y2="180" /><line x1="30" y1="350" x2="625" y2="350" />  
<line x1="326" y1="65" x2="326" y2="180" stroke-dasharray="5 4" /><line x1="326" y1="235" x2="326" y2="350" stroke-dasharray="5 4" />  
</g>  
<g stroke="`#e07b24`" stroke-width="3">  
<line x1="456" y1="65" x2="456" y2="180" /><line x1="307" y1="235" x2="307" y2="350" />  
</g>  
<text x="30" y="57" font-weight="bold">25 per group</text>  
<text x="625" y="85" text-anchor="end" fill="`#e07b24`">About 75 clear it</text>  
<text x="30" y="227" font-weight="bold">400 per group</text>  
<text x="625" y="255" text-anchor="end" fill="`#e07b24`">About 790 clear it</text>  
<g text-anchor="middle">  
<text x="131" y="195">-20</text><text x="261" y="195">0</text><text x="326" y="195">10</text><text x="456" y="195">30</text><text x="586" y="195">50</text>  
<text x="131" y="365">-20</text><text x="261" y="365">0</text><text x="326" y="365">10</text><text x="456" y="365">30</text><text x="586" y="365">50</text>  
<text x="320" y="388">Observed gap (points). Dashed: truth. Orange line: bar.</text>  
</g>  
</svg>

Notice two things. The small-study pile is **wide**, and only its far right tail is orange. Those orange studies all reported gaps far above the truth.

#### Three names for what you just saw

- **Power** is the chance that a study catches a real effect of a given size, meaning it reaches significance. It is a long-run frequency: 75 of 1,000 is a power of 7.5%.
- An **underpowered study** has a low chance of catching an effect big enough to matter. A common planning target is at least 80%. That figure is a convention, not a law of nature.
- The **winner's curse** is the tendency of small studies that *do* reach significance to overstate the effect.

| Per group | Rough bar | Catches per 1,000 (power) | Average gap among the catches | Truth |
| --- | --- | --- | --- | --- |
| 25 | 28 points | about 75 | about 36 points | 10 |
| 100 | 14 points | about 260 | about 19 points | 10 |
| 200 | 10 points | about 520 | about 14 points | 10 |
| 400 | 7 points | about 790 | about 11 points | 10 |
| 1,600 | 3.5 points | nearly all | about 10 points | 10 |

Look at the 200 row. When the bar equals the true effect, luck pushes about half the studies above it and half below. Power is then only about 50%.

#### Abstract: the invariant rule

> **A non-significant result says the study could not separate the effect from zero. To learn what it rules out, read the whole compatible range.**

| What the compatible range contains | Verdict |
| --- | --- |
| Zero **and** effects big enough to matter | **Inconclusive.** The study cannot tell. |
| Zero and **only** effects too small to matter | Good evidence that any effect is **small**. |
| Only positive values, or only negative values | Significant. Then ask how big, and whether it may be inflated. |

#### Worked Example

*A clinic tries text reminders, with 100 patients per group. Without reminders 50 keep their appointment, and with them 58 do (p ≈ 0.3). Headline: "Reminders don't work." Before the study, the clinic decided that a 10-point gain would be worth the cost.*

1. **Find the gap:** $58\% - 50\% = +8$ points. *Why:* this is the study's best single estimate, and it is not zero.
2. **Find the luck margin:** $1.4/\sqrt{100} = 1.4/10 = 14$ points. *Why:* this is how far luck could easily have pushed the estimate.
3. **Build the range:** $8 - 14 = -6$ and $8 + 14 = +22$. *Why:* we need every effect that still fits, not just a yes or no.
4. **Check zero:** it is inside. *Why:* this is what "not significant" reports.
5. **Check the effect that matters:** +10 is inside too, and so is +20. *Why:* this decides whether "doesn't work" is justified.
6. **Check the study's chances:** if the true gain were 10 points, only about 260 of 1,000 such studies would catch it. *Why:* a miss was the expected outcome.

**Verdict:** inconclusive. The headline claims far more than the data show.

#### Faded Example

> [!question] Your turn  
> A shop compares two checkout pages, with 400 visitors each. On the old page 30% buy, and on the new page 33% buy (p ≈ 0.4). The smallest gain that matters to the shop is 5 points.
>
> 1. Gap = ____
> 2. Luck margin = $1.4/\sqrt{400}$ = ____
> 3. Range = ____ to ____
> 4. Does it contain zero? Does it contain 5? ____
> 5. Verdict: ____

> [!check]- Answer & Why
>
> 1. **+3 points.**
> 2. $1.4/20 = 0.07$, so **7 points**.
> 3. **−4 to +10 points.**
> 4. **Both.**
> 5. **Inconclusive.** The page could be slightly worse, useless, or better by twice what the shop needs.
>
> 800 visitors sounds like a lot. Whether it is enough depends on the size of effect you need to detect.

### First-Principles Mechanism & Misconceptions

#### Why small studies miss, and why their hits are too big

Every observed gap has two causes: the true effect and the luck of this particular sample.

```mermaid
flowchart LR
    T["True effect"] --> G["Observed gap"]
    L["Luck of this sample"] --> G
    G --> F{"Clears the bar?"}
    F -->|"Yes"| Y["Reported as a finding, with its size"]
    F -->|"No"| N["Reported as 'no difference', or not reported"]
```

**Why misses happen.** In a small study the bar sits above the true effect. An ordinary amount of luck leaves the gap below it.

**Why hits are inflated.** To clear a high bar, a study needs luck pushing in its favor. Keeping only the winners is a **selection filter** on luck. You have met this as *selecting on extremes*.

**What follows.** Repeat a lucky study and the luck will usually not return. Expect the second result to be smaller. This is **regression to the mean**.

The curse fades as power rises. When nearly every study clears the bar, the filter removes almost nothing.

A tiny study can even win in the **wrong direction**. At 25 per group, about 2 of our 1,000 studies would find the new method significantly *worse*.

#### Misconception: "Not significant proves there is no effect"

> [!question] Predict  
> Return to the opening study: 48% against 60%, p = 0.57. Does this show that the new method has no effect?

> [!check]- Answer & Why  
> **No.**
>
> **Refute:** the range is $12 \pm 28$, or **−16 to +40** points. It contains zero, but it also contains +10 and +30. A method that does nothing and a method that transforms results both fit these data.
>
> **Repair:** say "This study was too small to tell." Do not say "There is no difference."
>
> The p of 0.57 is also **not** a 57% chance that the method does nothing. It only says that gaps this large are common when luck acts alone.

#### Low power also weakens the "yes" results

Imagine testing 1,000 ideas, of which 100 really work. At a 0.05 threshold, about 45 of the 900 dud ideas pass by luck.

| Power | Real hits | False hits | False share of findings |
| --- | --- | --- | --- |
| 80% | 80 | 45 | 45 of 125 = 36% |
| 20% | 20 | 45 | 45 of 65 = about 69% |

So p < 0.05 never makes a claim true by itself. It is weaker still when the study had little chance of catching anything real.

#### Boundary conditions

- **Rare outcomes need huge groups.** Say a rate truly rises from 1 to 1.5 per 1,000. With 10,000 people per group, you expect only about 10 against 15 cases. Fewer than 1 in 5 such studies would detect the rise.
- **Slicing lowers power.** "No significant effect among women" may only mean that the slice was small. The same caution applies to adjusted comparisons, including "regression" headlines (adjustment for several things at once by formula).
- **A big sample does not remove bias.** It shrinks luck only. A huge study with healthy-user bias can report a wrong gap with a very small p-value.
- **Power does not establish cause.** A well-powered association can still come from a common cause or reverse causation.
- **Plan power before looking.** Choose the sample size from the smallest effect that would matter. Do not compute power from whatever gap happened to appear.
- **Peeking is not a shortcut.** Adding people until p drops below 0.05 raises the false-alarm rate.

### Contrasting Cases

In all three, suppose the smallest gain that matters is **5 points**.

|  | Study A | Study B (not a case of low power) | Study C |
| --- | --- | --- | --- |
| Per group | 25 | 10,000 | 25 |
| Result | 48% vs 60% | 50.0% vs 50.2% | 36% vs 72% |
| Gap | +12 | +0.2 | +36 |
| Range | −16 to +40 | −1.2 to +1.6 | +8 to +64 |
| Significant? | No | No | Yes |
| Reading | **Cannot tell** | **Any gain is too small to matter** | **Signal, size probably inflated** |

A and B would get the **same headline**, yet they mean very different things. B rules out every gain worth having. A rules out almost nothing you care about.

C deserves attention, but do not budget for a 36-point gain. Ask for a larger repeat study and expect a smaller number.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a small study that reaches significance tends to overstate the effect.

> [!check]- Answer & Why  
> A small study has a high bar, often higher than the true effect. To clear it, luck must add to the real effect. Looking only at studies that cleared the bar therefore selects the ones with favorable luck.

> [!question] 2. Discrimination  
> Both results are "not significant." Study P has 49 people per group and a gap of 5 points. Study Q has 19,600 per group and a gap of 0.1 points. Which one supports "any effect is tiny"?

> [!check]- Answer & Why  
> **Only Q.**
>
> P: margin $1.4/7 = 20$ points, so the range is −15 to +25. Large effects in either direction still fit.
>
> Q: margin $1.4/140 = 1$ point, so the range is −0.9 to +1.1.
>
> The verdict "not significant" is the same. The range carries the information.

> [!question] 3. Novel transfer  
> A safety report says: "No significant increase in serious side effects." There were 2 cases among 500 people without the drug and 4 among 500 with it (p ≈ 0.7). Is the drug shown to be safe on this count?

> [!check]- Answer & Why  
> **No.** The observed rate doubled, from 4 to 8 per 1,000. A difference of 2 cases can easily arise from luck, so the doubling is not established either.
>
> With so few events, the study had little chance of telling "no increase" apart from a serious one. A sound reading is "not enough information." A thousand participants is not large when the outcome is rare.
>
> The rough $1.4/\sqrt{n}$ rule is not used here, because these rates are far from the middle range.

> [!question] 4. Spiral link: coin steps and p-values  
> A study has 100 per group. (a) How many per group are needed to halve the bar? (b) If it reports p = 0.30, is there a 70% chance that the effect is real?

> [!check]- Answer & Why  
> **(a) 400 per group.** Noise shrinks like $1/\sqrt{n}$, so halving it takes **4 times** as many people, not twice. The bar falls from 14 points to 7.
>
> **(b) No.** The p-value is calculated inside the "nothing is going on" world. It gives the share of shuffles at least as extreme. It does not give the chance that the effect is real or unreal.

### Retention Anchors

**Primitives**

- **Power:** the chance of catching a real effect of a stated size.
- **Underpowered:** likely to miss an effect that matters.
- **Winner's curse:** significant results from small studies run too big.
- **Rough bar:** $1.4/\sqrt{n}$, with $n$ per group, for rates in the middle range.

**Causal edges**

- More people → less luck noise → lower bar → more power.
- True effect + luck → observed gap → significance filter → reported finding.
- High bar + keeping only winners → inflated sizes.

**Refuted**

- ✗ "Not significant means no effect." → Read the compatible range.
- ✗ "Significant means the reported size is right." → Small-study winners run high.
- ✗ "p < 0.05 means the claim is true." → Low power raises the false share.
- ✗ "A larger sample fixes everything." → It reduces luck, not bias.

**The question to carry:** *If an effect that matters were really there, would this study probably have seen it?*
