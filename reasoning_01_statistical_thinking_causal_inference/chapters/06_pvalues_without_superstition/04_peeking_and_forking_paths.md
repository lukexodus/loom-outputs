## Peeking and Forking Paths

### Advance Organizer

You already know that a **p-value** is the share of shuffles at least as extreme as what was observed, in a world where nothing is going on. You also know from *Twenty Subgroups, One 'Discovery'* that running many tests raises the chance that at least one crosses 0.05 by luck.

This unit covers two quieter ways of taking many chances, often without reporting them:

- **Optional stopping:** checking the p-value as data arrive, and stopping when it looks good.
- **Forking paths:** choosing *how* to analyze the data after seeing it.

When you read a study or test report, this is the question to add to your checklist: **how many chances did this result have to appear?**

> [!question] Entry Prediction  
> An **A/B test** compares two versions of something, such as two web pages. Suppose 1,000 teams each test two pages that are **identical**, so nothing is going on. Each team gets the same number of new visitors daily, checks the p-value every day for 10 days, and stops the first time it drops below 0.05.
>
> About how many teams announce a winner: **50, 190, or 500**? Commit to a number.

> [!check]- Answer & Why  
> **About 190.** One planned check would give about 50 false winners (5% of 1,000). Ten checks give ten chances to catch a lucky streak.
>
> It is not 500, because each day's check reuses all the earlier data, so the ten chances overlap heavily.

### Intuition to Formalism (Concreteness Fading)

#### A broken study

A team writes: *"Green button beats blue, p = 0.04. We planned 14 days, but the result was clear on day 6, so we shipped it."*

The number 0.04 may be calculated correctly. The trouble is that day 6 was picked **because** it showed 0.04. Had day 6 shown 0.30, the test would have continued.

#### Shrink it to coin flips

You suspect a coin is lopsided. It is actually fair. You check after 6 flips, again after 9, and stop if a check gives p < 0.05.

Here you need no shuffling, because you can count every equally likely sequence of heads (H) and tails (T). The p-value is the share of sequences at least as lopsided as yours.

| Check | Results that give p < 0.05 | p at the edge of that rule | False alarm chance for this check alone |
| --- | --- | --- | --- |
| After 6 flips | 6 H or 6 T | 2/64 = 0.031 | 3.1% |
| After 9 flips | at least 8 of one side | 20/512 = 0.039 | 3.9% |

Each check by itself stays under 5%. Now use **both**.

#### Worked example: two chances

Count out of all 512 sequences of 9 flips.

1. **Stopped at flip 6.** 2 of the 64 six-flip sequences trigger a stop. Each has 8 possible continuations, so this is $2 \times 8 = 16$ out of 512. You count them because you already announced a result.
2. **New alarms at flip 9, heads side.** You need 8 heads without having had 6 out of 6. So you had 5 heads in the first 6 (6 sequences), then 3 heads in a row (1 sequence). That gives 6.
3. **Tails side.** By the same reasoning, 6 more.
4. **Total.** $16 + 6 + 6 = 28$ out of 512, or **5.5%**.

Two checks, each below 5%, together exceed 5%. The second check can **add** false alarms, but it cannot take back the ones you already announced.

#### Your turn: add a third check

> [!question] Faded Example  
> You also check after 12 flips, where at least 10 of one side gives p < 0.05. There are 4,096 sequences of 12 flips.
>
> - The 28 out of 512 alarms so far equal how many out of 4,096?
> - A new heads alarm needs exactly 7 heads after 9 flips, then 3 more heads. There are 36 nine-flip sequences with 7 heads, but 3 of them had already stopped at flip 6.
> - What is the total false alarm chance after three checks?

> [!check]- Answer & Why
>
> - $28 \times 8 = 224$ out of 4,096.
> - New heads alarms: $36 - 3 = 33$. Only one of the 8 endings (HHH) works, so they add 33. Tails add another 33.
> - Total: $224 + 66 = 290$ out of 4,096, or about **7.1%**.
>
> The 3 are removed so that no sequence is counted twice: you had already stopped on them. The rate climbed from 3.1% to 5.5% to 7.1% with a perfectly fair coin.

#### The picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 320" role="img" aria-label="A running gap wanders, briefly crosses the significance line, then returns toward zero" style="max-width:100%;height:auto;font-family:sans-serif;font-size:14px">  
<title>Peeking at a test with no real difference (svg_diagram)</title>  
<line x1="60" y1="25" x2="60" y2="290" stroke="currentColor" />  
<line x1="60" y1="170" x2="620" y2="170" stroke="currentColor" stroke-opacity="0.4" />  
<polyline points="80,40 120,80 180,110 280,128 400,139 520,145 610,148" fill="none" stroke="`#d9822b`" stroke-width="2" stroke-dasharray="7 5" />  
<polyline points="80,300 120,260 180,230 280,212 400,201 520,195 610,192" fill="none" stroke="`#d9822b`" stroke-width="2" stroke-dasharray="7 5" />  
<polyline points="60,170 80,150 110,185 140,160 170,135 200,140 225,125 250,108 275,135 290,150 330,175 370,165 420,185 470,158 520,172 560,166 610,174" fill="none" stroke="`#3b82c4`" stroke-width="2.5" />  
<circle cx="250" cy="108" r="7" fill="none" stroke="`#d64545`" stroke-width="3" />  
<circle cx="610" cy="174" r="5" fill="`#3b82c4`" />  
<text x="266" y="96" fill="currentColor">Peeker stops here: "winner!"</text>  
<text x="440" y="132" fill="currentColor">p = 0.05 line</text>  
<text x="610" y="235" text-anchor="end" fill="currentColor">Planned end: nothing there</text>  
<text x="68" y="22" fill="currentColor">Gap between A and B (as a share)</text>  
<text x="340" y="312" text-anchor="middle" fill="currentColor">More data collected →</text>  
</svg>

*Schematic, not real data.* The orange funnel is the edge of "p < 0.05". The blue line is one test in which nothing is going on.

#### The abstract rule

> **A p-value threshold of 0.05 limits false alarms to about 5% only if the stopping point and the analysis would have been the same whatever the data showed.**

- **Optional stopping** (peeking until significant): the data decide when you stop.
- **Forking paths:** the data decide which analysis you report.

### First-Principles Mechanism & Misconceptions

#### Why peeking works so "well"

Early in a test, the gap between groups swings widely, like the small samples you met earlier. The luck margin shrinks as data grow (roughly $1/\sqrt{n}$ for a percentage), so the p = 0.05 line tightens too. The gap keeps wandering, and every new look is another chance to catch it outside the line.

Standard calculations for equally spaced looks, when nothing is going on:

| Looks taken (stop at first p < 0.05) | False winners per 1,000 tests |
| --- | --- |
| 1 | 50 |
| 2 | 83 |
| 5 | 142 |
| 10 | 193 |
| 20 | 248 |

With unlimited looks and unlimited data, a p below 0.05 is bound to turn up eventually.

#### Misconception: "Checking and stopping when it turns significant is harmless"

- **Predict:** "Looking does not change the data, so it cannot change the result."
- **Refute:** With 10 looks, false winners rise from 50 to about 193 per 1,000.
- **Repair:** Looking changes no data. Letting the look **decide when to stop** changes which moment gets reported.

#### Forking paths

Say a team studies whether an evening app harms sleep. After seeing the data, they can pick the outcome, the age group, how to treat extreme values, and more.

```mermaid
flowchart LR
    D["One dataset"] --> O1["Measure: hours slept"]
    D --> O2["Measure: sleep rating"]
    O1 --> A["All ages: p = 0.31"]
    O1 --> B["Under 30: p = 0.18"]
    O2 --> C["All ages: p = 0.44"]
    O2 --> E["Under 30: p = 0.03"]
    E --> H["Headline: app harms young people's sleep"]
```

*The p-values are made up to show the pattern.*

This is the problem of twenty subgroups again, with one twist: the other paths may never appear in the report. They may never even be **run**. If a researcher glances at a chart, sees that young people look different, and runs only that one test, the data still chose the test.

> [!question] Count the forks  
> A study offers 2 outcomes, 3 age choices, and 2 rules for extreme values. How many paths are there? If they were independent tests with nothing going on, what is the chance of at least one p < 0.05? Use $0.95^{12} \approx 0.54$.

> [!check]- Answer & Why  
> $2 \times 3 \times 2 = 12$ paths, and $1 - 0.54 = 0.46$, about **46%**.
>
> Real paths share data, so they are not independent and the true figure is usually lower. It is still above 5%, because each extra path that can disagree with the others adds a chance.

A well-known 2011 paper by Simmons, Nelson and Simonsohn showed by computer simulation that combining a few such choices can push false alarms to about 60%.

#### Forks can flip the direction, not only the p-value

A checkout page test reports purchases:

| Device | Old page | New page |
| --- | --- | --- |
| Phone | 20/200 = 10% | 120/800 = 15% |
| Computer | 240/800 = 30% | 70/200 = 35% |
| **Pooled** | **260/1,000 = 26%** | **190/1,000 = 19%** |

The new page is 5 points better on each device but 7 points worse pooled. This is Simpson's paradox. An analyst free to choose afterward could report either "helps" or "hurts".

```mermaid
flowchart TD
    V["Device"] --> P["Page seen"]
    V --> B["Purchase"]
    P --> B
```

Device affects both which page was seen (the new page went mostly to phones) and purchasing. It is a confounder, so compare **within** device. The diagram should settle this, ideally written down before the results are seen. Which answer is more exciting should play no part.

#### Three more traps

| Tempting belief | Why it fails | Repair |
| --- | --- | --- |
| "p < 0.05, so the claim is true." | Take 1,000 ideas, 100 of them real, and suppose all 100 get flagged. At a 5% false alarm rate, 45 of the other 900 are flagged too, so 45/145 ≈ 31% of "discoveries" are false. At a 19% rate from peeking, that is 171/271 ≈ 63%. | Ask how plausible the idea was and how many chances it had. |
| "A bigger sample removes the problem." | Multiply every count in the device table by 100 and the pooled reversal stays. More data also allows more peeks. | Size shrinks noise. Design and comparison choices deal with bias. |
| "The groups are linked, so one causes the other." | Even a pre-planned, significant link can come from a common cause or reverse causation. | Check the causal diagram separately. |

#### Boundary conditions

- **Looking is allowed.** Watching a test for broken pages is fine if significance does not decide when you stop.
- **Planned looks can be valid.** A rule fixed in advance can use a stricter line at each look. One standard rule for 5 equally spaced looks requires p below about 0.016 each time, which keeps the overall false alarm rate near 5%.
- **Stopping for harm can be right.** Protecting people matters more than a tidy p-value, but the usual reading of that p-value no longer applies unless the stopping rule was planned.
- **Exploring is useful.** Label what you find as a lead, then test it once on **new** data.
- **No study type is immune.** This applies to A/B tests, to *natural experiments* (where an outside event happens to create comparison groups), and to *regressions* (software calculations that compare cases while holding chosen variables fixed). The last two can involve many choices about groups, time windows, or variables.
- **A flexible analysis does not prove the claim false.** It means the reported p-value overstates the evidence.

### Contrasting Cases

|  | Case A | Case B | Non-example |
| --- | --- | --- | --- |
| **Report** | "p was 0.07 with 40 people, so we added 20. Now p = 0.04." | "Coffee is linked to poor sleep among night workers under 30 (p = 0.03)." No plan was filed. | "We fixed 14 days and one outcome. We checked daily for crashes and tested once, on day 14." |
| **What the data decided** | When to stop | Possibly which group to report | Neither |
| **Diagnosis** | Optional stopping | Suspected forking paths | Planned analysis |
| **What to ask for** | A sample size fixed in advance, on fresh data | The plan, all groups tried, and a repeat on new data | Still check confounding and selection |

Case A feels responsible, since more data is usually good. The flaw is that more data was added **only because** the result fell short.

In Case B you cannot prove forking from the headline. A very narrow group with no stated plan is a warning sign.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Each daily p-value is calculated correctly. In your own words, why does stopping at the first one below 0.05 still produce too many false alarms?

> [!check]- Answer & Why  
> You get many chances for luck to cross the line, and you keep the first crossing. A later return above 0.05 is never seen. So the 5% that applies to **one planned check** does not apply to **any of many checks**.

> [!question] 2. Discrimination  
> Label each as optional stopping, forking paths, or neither.
>
> - (a) A test ends on its planned date with p = 0.20, and that is reported.
> - (b) After seeing a chart, an analyst drops weekends and runs one test.
> - (c) A team meant to run for a month but stops on the first Tuesday that shows p < 0.05.

> [!check]- Answer & Why
>
> - (a) **Neither.** The result did not change the stopping point or the analysis.
> - (b) **Forking paths.** Only one test was run, but the data suggested which one. (Excluding weekends would be fine if planned for a stated reason.)
> - (c) **Optional stopping.** The result decided when the test ended.

> [!question] 3. Novel transfer  
> Headline: *"Tutoring app raises math scores."* Students chose whether to use it. The school planned one term, saw no clear result, and extended twice until p = 0.048. Reading scores were also measured but are not in the headline. Does the causal claim hold?

> [!check]- Answer & Why  
> **It is not established.** There are three separate problems.
>
> - **Self-selection and confounding:** motivated students may both choose the app and improve more.
> - **Optional stopping:** the term was extended until the result crossed 0.05.
> - **Forking paths:** math appears to have been featured while reading was left out.
>
> The app may still work. Better evidence needs a fixed end date and outcome, plus a comparison in which the groups would plausibly have matched anyway. Fixing only the p-value problems would leave the confounding in place.

> [!question] 4. Spiral link: Twenty Subgroups  
> Report X says, "We tested 20 subgroups and one gave p = 0.03." Report Y shows only that one subgroup, chosen after looking through charts of all 20. With nothing going on and independent subgroups, what is the chance that at least one of 20 tests gives p < 0.05? Use $0.95^{20} \approx 0.36$. Which report is more dangerous?

> [!check]- Answer & Why  
> $1 - 0.36 = 0.64$, about **64%**.
>
> **Report Y** is more dangerous. The search had many chances in both, but X tells you so. Y looks like a single planned test, so you cannot discount it properly. Looking through charts is an informal form of testing many things.

### Retention Anchors

**Primitives**

- **Optional stopping:** the data decide when to stop.
- **Forking paths:** the data decide which analysis to report.
- **The reader's question:** would the stopping point and analysis have been the same if the data had looked different?

**Causal edges**

- More looks → more chances to cross 0.05 by luck → more false alarms.
- More analysis choices made after seeing data → more chances for a "finding".
- Plan fixed in advance → those extra chances are limited.

**Refuted misconceptions**

- "Peeking and stopping is harmless." Ten looks give about 19% false alarms, not 5%.
- "p < 0.05 means it is true." Plausibility and the number of chances matter.
- "More data fixes it." It does not remove confounding, and it can offer more chances to peek.
- "One reported test means one chance." The data may have chosen that test.
