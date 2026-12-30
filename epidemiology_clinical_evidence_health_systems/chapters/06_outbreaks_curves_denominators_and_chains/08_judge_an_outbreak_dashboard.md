## Judge an Outbreak Dashboard

### Advance Organizer

**Goal.** Given case, testing, death and R figures you have never seen, you will decide what is truly rising, what comes from the way things are counted, and how risky a particular gathering plausibly is.

**Use this when** a chart or headline says an outbreak is growing or shrinking.

**What you already have:**

- **Outbreak curves:** plot cases by the date illness started, and expect the newest days to look low because reports arrive late.
- **Deadliness:** the share who die depends on whether you divide by confirmed cases or by all infections.
- **Speed and reach:** R says how many people each case infects on average (above one means growth), while the generation or serial interval affects how fast that growth happens.
- **Firebreaks:** immunity and layers of control can push R below one.
- **Superspreaders:** a small share of cases can cause a large share of transmission.

**Three new terms**, each explained with an example below: *test positivity*, *testing-effort artifact* and *excess mortality*.

> [!question] Entry Prediction  
> A town reports 100 cases from 2,000 tests one week. Later it reports 210 cases from 6,000 tests. The headline says "Infections more than double." What would you check, and do you agree?

> [!check]- Answer & Why  
> Reported cases rose 110%, but tests rose 200%. The share of tests that were positive **fell**, from 100 ÷ 2,000 = 5% to 210 ÷ 6,000 = 3.5%.
>
> The headline is not supported, because part or all of the rise may come from looking harder. You also cannot conclude that infections fell. The extra tests may have gone to lower-risk people, which pulls the share down by itself.

### Conceptual Why + Worked Example

#### Start with one town

A reported case is an infection that someone **looked for, found and recorded**. So the count can change when infections change, or when the looking changes.

In the picture below, both panels show the same 32 people with the same 7 infections. Only the shaded testing area differs.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 250" role="img" aria-label="Same town with 7 infected among 32 people. Testing 8 people finds 2 cases. Testing 24 people finds 5 cases." style="max-width:100%;height:auto;font-family:sans-serif">  
<title>Same town, two testing efforts (svg_diagram)</title>  
<text x="148" y="20" text-anchor="middle" font-size="15" fill="currentColor">Narrow testing (svg_diagram)</text>  
<text x="468" y="20" text-anchor="middle" font-size="15" fill="currentColor">Wide testing</text>  
<rect x="20" y="42" width="64" height="142" rx="8" fill="`#4a90d9`" fill-opacity="0.18" stroke="`#4a90d9`" stroke-width="2" />  
<rect x="340" y="42" width="192" height="142" rx="8" fill="`#4a90d9`" fill-opacity="0.18" stroke="`#4a90d9`" stroke-width="2" />  
<g fill="none" stroke="currentColor" stroke-width="1.5">  
<circle cx="68" cy="65" r="10" /><circle cx="100" cy="65" r="10" /><circle cx="132" cy="65" r="10" /><circle cx="196" cy="65" r="10" /><circle cx="228" cy="65" r="10" /><circle cx="260" cy="65" r="10" />  
<circle cx="36" cy="97" r="10" /><circle cx="68" cy="97" r="10" /><circle cx="132" cy="97" r="10" /><circle cx="164" cy="97" r="10" /><circle cx="196" cy="97" r="10" /><circle cx="228" cy="97" r="10" />  
<circle cx="36" cy="129" r="10" /><circle cx="100" cy="129" r="10" /><circle cx="132" cy="129" r="10" /><circle cx="164" cy="129" r="10" /><circle cx="196" cy="129" r="10" /><circle cx="260" cy="129" r="10" />  
<circle cx="36" cy="161" r="10" /><circle cx="68" cy="161" r="10" /><circle cx="100" cy="161" r="10" /><circle cx="132" cy="161" r="10" /><circle cx="196" cy="161" r="10" /><circle cx="228" cy="161" r="10" /><circle cx="260" cy="161" r="10" />  
<circle cx="388" cy="65" r="10" /><circle cx="420" cy="65" r="10" /><circle cx="452" cy="65" r="10" /><circle cx="516" cy="65" r="10" /><circle cx="548" cy="65" r="10" /><circle cx="580" cy="65" r="10" />  
<circle cx="356" cy="97" r="10" /><circle cx="388" cy="97" r="10" /><circle cx="452" cy="97" r="10" /><circle cx="484" cy="97" r="10" /><circle cx="516" cy="97" r="10" /><circle cx="548" cy="97" r="10" />  
<circle cx="356" cy="129" r="10" /><circle cx="420" cy="129" r="10" /><circle cx="452" cy="129" r="10" /><circle cx="484" cy="129" r="10" /><circle cx="516" cy="129" r="10" /><circle cx="580" cy="129" r="10" />  
<circle cx="356" cy="161" r="10" /><circle cx="388" cy="161" r="10" /><circle cx="420" cy="161" r="10" /><circle cx="452" cy="161" r="10" /><circle cx="516" cy="161" r="10" /><circle cx="548" cy="161" r="10" /><circle cx="580" cy="161" r="10" />  
</g>  
<g fill="`#d9534f`">  
<circle cx="36" cy="65" r="10" /><circle cx="68" cy="129" r="10" /><circle cx="100" cy="97" r="10" /><circle cx="164" cy="65" r="10" /><circle cx="164" cy="161" r="10" /><circle cx="228" cy="129" r="10" /><circle cx="260" cy="97" r="10" />  
<circle cx="356" cy="65" r="10" /><circle cx="388" cy="129" r="10" /><circle cx="420" cy="97" r="10" /><circle cx="484" cy="65" r="10" /><circle cx="484" cy="161" r="10" /><circle cx="548" cy="129" r="10" /><circle cx="580" cy="97" r="10" />  
</g>  
<text x="148" y="210" text-anchor="middle" font-size="14" fill="currentColor">8 tested, 2 cases: 25% positive</text>  
<text x="468" y="210" text-anchor="middle" font-size="14" fill="currentColor">24 tested, 5 cases: 21% positive</text>  
<text x="320" y="238" text-anchor="middle" font-size="13" fill="currentColor">Filled = infected. Shaded = tested. True infections are 7 in both.</text>  
</svg>

Cases went from 2 to 5 while infections stayed at 7.

#### Name what you saw

$$
\text{test positivity} = \frac{\text{positive tests}}{\text{all tests done in the same period}}
$$

A **testing-effort artifact** is a change in a count caused by how much testing is done, or who gets tested, rather than by a change in infections. ("Artifact" means something produced by the measuring process.)

So **more reported cases does not always mean more infections.** Fewer reported cases does not always mean fewer.

Positivity helps, but trends in it can be hard to read when case definitions or testing strategies change. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC8384351)

#### A signal that does not depend on testing

$$
\text{excess mortality} = \text{observed deaths from all causes} - \text{expected deaths}
$$

The expected figure is what earlier years suggest would have happened without the outbreak. The gap includes deaths from the disease itself and deaths caused indirectly, such as when people could not get other care. [un](https://www.un.org/en/node/176694)

For scale, WHO estimated 14.91 million excess deaths worldwide in 2020–2021, which was 9.49 million more than the reported COVID-19 deaths. [who](https://www.who.int/data/stories/global-excess-deaths-associated-with-COVID-19-january-2020-december-2021)

```mermaid
flowchart LR
    I[True infections] --> T{Who gets tested?}
    E[Testing effort and rules] --> T
    T --> C[Reported cases and positivity]
    L[Reporting delay] --> C
    I -->|delay| H[Hospital admissions]
    I -->|longer delay| D[All-cause deaths]
    O[Other causes of death, rising or falling] --> D
    D --> X[Excess = observed minus expected]
```

Testing effort feeds directly into reported cases. It does not feed into the count of all deaths.

#### The six-step dashboard check

| Step | Ask | Why |
| --- | --- | --- |
| 1. Dates | By illness onset or report date? Are recent days complete? | Delays and backlogs distort the shape. |
| 2. Testing | How many tests, what positivity, any rule change? | This exposes a change in the looking. |
| 3. Like with like | What happened within the same kind of tested group? | This separates testing changes from infection changes. |
| 4. Slower signals | Admissions, deaths, excess deaths? | They depend less on testing but arrive later. |
| 5. Speed | What is R, and from which data was it estimated? | R built on distorted counts is distorted too. |
| 6. Setting | Could an infectious person be there, and could they reach many others? | A town average is not the risk of one room. |

#### Complete worked example

A town has 200,000 people. In week 2 it added free walk-in testing for anyone.

| Figure | Week 1 | Week 3 |
| --- | --- | --- |
| Tests | 4,000 | 10,000 |
| Reported cases | 200 | 350 |
| Positivity | 5.0% | 3.5% |
| Tests for people with symptoms (positives) | 4,000 (200) | 3,800 (190) |
| Walk-in tests (positives) | none | 6,200 (160) |
| Hospital admissions | 30 | 29 |
| All-cause deaths (expected 40) | 41 | 40 |

The dashboard also shows R = 1.3, calculated from total reported cases. A 40-person indoor choir plans a two-hour practice with the windows shut.

**Step 1, dates.** Assume the counts are by onset date and both weeks are complete. *Why:* otherwise you might be comparing a finished week with an unfinished one.

**Step 2, testing.** Cases rose (350 − 200) ÷ 200 = 75%. Tests rose 150%, and the rules changed. *Why:* this is a strong warning of a testing-effort artifact.

**Step 3, like with like.** Among people with symptoms, positivity stayed at 5.0% (190 ÷ 3,800), and cases went from 200 to 190. The walk-in group supplied 160 extra cases. *Why:* this is stratification. It compares the group that was tested in both weeks.

**Step 4, slower signals.** Admissions are flat. Excess deaths went from +1 to 0, which is small enough to be ordinary random variation. *Why:* these agree with step 3, but deaths lag too much to settle a two-week question alone.

**Step 5, speed.** Do not trust R = 1.3, because its input mixes two testing systems. The like-with-like data suggest R is near 1. *Why:* a calculation cannot repair a distorted input.

**Step 6, setting.** You need the share of people who are infectious now. Reports miss infections, so **assume** the true number is 2 to 5 times the 350 reported, and that each person is infectious for about a week. That gives 700 to 1,750 people out of 200,000, or about 0.35% to 0.88%.

If $p$ is that share and $n$ is the group size:

$$
P(\text{at least one infectious person}) = 1 - (1-p)^n
$$

With $n = 40$, the result is about **13% to 30%**. *Why:* multiply the chance that each person is *not* infectious 40 times, then subtract from 1. This treats attendees as a random, independent draw, which is only approximate.

**Verdict.** The 75% rise is best explained by wider testing, and infections look roughly flat. The choir still has a real chance of including an infectious person. A long, shut-in session with singing could let that one person infect many. Airflow, a shorter session and keeping sick members home are layers that reduce the risk.

### Faded Example

Another town closed most of its free testing sites between these weeks.

| Figure | Week 1 | Week 4 |
| --- | --- | --- |
| Tests | 8,000 | 2,000 |
| Reported cases | 400 | 240 |
| Hospital admissions | 50 | 68 |
| All-cause deaths (expected 60) | 62 | 71 |

The mayor says, "Cases are down, so the outbreak is fading."

> [!question] Fill in the missing steps
>
> - Cases: **down 40%** (done for you).
> - Positivity, week 1 and week 4: ______
> - Change in admissions: ______
> - Excess deaths, week 1 and week 4: ______
> - What is truly rising, and what is a counting artifact? ______

> [!check]- Answer & Why
>
> - **Positivity:** 400 ÷ 8,000 = 5%, then 240 ÷ 2,000 = 12%.
> - **Admissions:** up 36% (18 ÷ 50).
> - **Excess deaths:** +2, then +11.
> - **Verdict:** the fall in reported cases is very likely a testing artifact. The other signals suggest infections are rising.
>
> *Why:* a 75% cut in testing lowers the number of infections that can be found. Rising positivity means the remaining tests hit infections more often. Admissions point the same way.
>
> *Limits:* positivity going from 5% to 12% does **not** mean infections rose 2.4 times, since the remaining testers are probably sicker. Excess deaths also need a cause check, because a heatwave or another disease could raise them.

### Boundary Conditions & Failure Modes

#### Quick patterns (clues, not proof)

| Cases | Positivity | First suspicion |
| --- | --- | --- |
| Up | Up | A real rise, with testing not keeping up |
| Up | Down | More testing may explain some or all of it |
| Down | Up | Less testing may be hiding a flat or rising outbreak |
| Down | Down | A real fall, if the tested crowd is comparable |

A real rise can still occur while positivity falls, if testing expands quickly. That is why step 3 matters.

#### Positivity is not prevalence

Prevalence is the share of a whole population that currently has the infection. Tested people are rarely a random slice of that population. High positivity can signal that mainly the sickest are being tested. [coronavirus.jhu.edu](https://coronavirus.jhu.edu/testing/testing-positivity)

WHO's 2020 advice was for COVID-19 positivity to stay under 5% for two weeks or more before reopening. Treat that as guidance from one disease and period, not a universal safety line. [publichealth.jhu.edu](https://publichealth.jhu.edu/2020/covid-19-testing-understanding-the-percent-positive)

#### Same test, different crowd

Screen 10,000 people when only 0.1% are infected, using a test with 90% sensitivity and 99% specificity:

- 10 are infected, and 9 test positive.
- 9,990 are not infected, and about 100 test positive anyway.

The dashboard shows 109 "cases", but only about 8% are real. In quiet periods, mass testing can create many false positives, so confirmatory testing matters.

#### Data traps

- Some places count tests and others count people tested, so their positivity figures may not be comparable. [ourworldindata](https://ourworldindata.org/grapher/positive-rate-daily-smoothed?time=2021-05-24)
- Negative self-tests may never be reported, which changes the denominator. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC8384351)
- Excess mortality depends on the expected baseline. It can be offset by deaths that were prevented, such as fewer road crashes. [un](https://www.un.org/es/node/176694)
- Excess mortality is slow, noisy in small places and weak where deaths are poorly registered.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A city of 100,000 has not changed its testing rules.
>
| Figure | Week A | Week C |
| --- | --- | --- |
| Tests | 5,000 | 5,200 |
| Reported cases | 150 | 416 |
| All-cause deaths (expected 25) | 25 | 24 |
>
> R is estimated at 1.5 from complete onset-date data. An official says, "Deaths are flat, so this is only testing." Judge the claim. Then estimate the chance that a 100-person indoor reception in week C includes an infectious person. Assume true infections are 3 times reported cases and each lasts about a week as infectious.

> [!check]- Answer & Why  
> **The claim is wrong.** Tests rose only 4%, while cases rose about 177%. Positivity rose from 3% to 8%. Unchanged rules, rising positivity and R above 1 all point to a real rise.
>
> **Flat deaths do not reassure yet.** Deaths follow infections by weeks, so week C deaths mostly reflect earlier infections. An excess of −1 is within ordinary variation.
>
> **Reception:** $p$ = (416 × 3) ÷ 100,000 ≈ 1.25%. Then $1 - (0.9875)^{100} \approx 72\%$.
>
> This is the chance that at least one infectious person is present, **not** your chance of being infected. That also depends on contact, airflow, duration, immunity and how infectious that person is. The result rests on the two stated assumptions.

> [!question] Transfer case  
> A region adds neck ultrasound to routine checkups. Thyroid cancer diagnoses rise from 10 to 30 per 100,000 per year. Deaths from thyroid cancer stay at 0.5 per 100,000 for many years. A headline reads, "Cancer epidemic; screening is saving thousands." Judge both halves.

> [!check]- Answer & Why  
> **"Epidemic" is not established.** Looking harder can find many more cases, which is a testing-effort artifact in a non-infectious disease.
>
> **"Saving thousands" is not supported.** More diagnoses with no fall in deaths is the warning pattern for overdiagnosis: finding disease that would never have caused harm. Those people may still face surgery and its complications. Screening does not automatically save lives.
>
> **What would strengthen or change the verdict:** a randomized comparison of screened and unscreened people, or strong evidence on late-stage disease and deaths over a long enough period. Flat deaths alone cannot rule out a small benefit, or a true rise offset by better treatment.

### Retention Anchors

**Decision triggers**

- "Cases are up" or "down": ask **how many tests, on whom, and under what rules**.
- Testing rules changed: compare **like with like**.
- "Deaths are flat": ask **whether enough time has passed**.
- "R is above 1": ask **what data produced it**.
- "Is this event safe?": separate **someone infectious is present** from **that person spreads it widely**.

**Invariants**

- Reported cases are not the same as infections.
- Positivity is not prevalence.
- Excess deaths mean observed minus expected, across all causes.

**Error traps**

- Calling every rise real, or every rise "just testing".
- Treating the newest incomplete days as a decline.
- Applying a town average to one crowded room as if it settled the risk.
