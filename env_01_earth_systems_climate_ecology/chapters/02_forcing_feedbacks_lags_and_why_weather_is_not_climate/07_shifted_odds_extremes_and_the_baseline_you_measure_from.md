## Shifted Odds: Extremes and the Baseline You Measure From

### Advance Organizer

**Goal.** By the end, you can take a claim such as "only 1 °C warmer, so little changes" or "climate change caused this heatwave" and test it by counting.

**Refresher.** One day's temperature is *weather*, while *climate* is the long-run statistics of many days. An *average* gives the typical value, the *spread* gives the range, and a *tally above a threshold* counts the unusual cases.

**Three terms used here:**

- A **threshold** is a fixed line you choose, such as "34 °C or hotter."
- **Exceedance frequency** is how often days reach or pass that line.
- **Chance** (or "odds," used loosely here) is the count over the line divided by the total count.

**When to use this procedure:** whenever someone quotes a warming amount, a change in extreme events, or a link between one event and climate change.

---

> [!question] Entry Prediction  
> A town records the daily high on 100 summer days in an earlier climate. The average is 30 °C, and **2 days** reach 34 °C or hotter.
>
> Later, every day in that tally is 1 °C warmer. About how many days now reach 34 °C or hotter?
>
> (a) still about 2 (b) about 3 (c) about 4 (d) about 9
>
> Commit to an answer and a reason before opening the key.

> [!check]- Answer & Why  
> **(d), 9 days, for this town's tally.** The days that now reach 34 °C are the old 34s *plus all the old 33s*. There were 2 of the former and 7 of the latter.
>
> The naive step is to scale the count by the size of the average change. The count actually depends on **how many days were sitting just below the line**.

---

### Conceptual Why + Worked Example

#### Part A: Count what crosses the line

| Daily high (°C) | 26 | 27 | 28 | 29 | 30 | 31 | 32 | 33 | 34 | 35 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Earlier (days) | 2 | 7 | 12 | 18 | 22 | 18 | 12 | 7 | **2** | **0** |
| Later (days) | 0 | 2 | 7 | 12 | 18 | 22 | 18 | 12 | **7** | **2** |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 430" role="img" aria-label="Two tally charts of 100 summer days. Shifting every day 1 degree warmer raises days at 34 degrees or hotter from 2 to 9.">  
<title>(svg_diagram) The same tally, shifted 1 °C past a fixed threshold</title>  
<rect width="660" height="430" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="13" fill="`#222222`">  
<text x="20" y="22" font-weight="bold">(svg_diagram) Earlier: average 30 °C</text>  
<text x="20" y="232" font-weight="bold">Later: average 31 °C</text>  
<g fill="`#8a9bb0`">  
<rect x="70" y="178" width="42" height="12" /><rect x="128" y="148" width="42" height="42" /><rect x="186" y="118" width="42" height="72" /><rect x="244" y="82" width="42" height="108" /><rect x="302" y="58" width="42" height="132" /><rect x="360" y="82" width="42" height="108" /><rect x="418" y="118" width="42" height="72" /><rect x="476" y="148" width="42" height="42" />  
<rect x="128" y="388" width="42" height="12" /><rect x="186" y="358" width="42" height="42" /><rect x="244" y="328" width="42" height="72" /><rect x="302" y="292" width="42" height="108" /><rect x="360" y="268" width="42" height="132" /><rect x="418" y="292" width="42" height="108" /><rect x="476" y="328" width="42" height="72" />  
</g>  
<g fill="`#d2492a`">  
<rect x="534" y="178" width="42" height="12" /><rect x="534" y="358" width="42" height="42" /><rect x="592" y="388" width="42" height="12" />  
</g>  
<g text-anchor="middle">  
<text x="91" y="174">2</text><text x="149" y="144">7</text><text x="207" y="114">12</text><text x="265" y="78">18</text><text x="323" y="54">22</text><text x="381" y="78">18</text><text x="439" y="114">12</text><text x="497" y="144">7</text><text x="555" y="174">2</text><text x="613" y="184">0</text>  
<text x="149" y="384">2</text><text x="207" y="354">7</text><text x="265" y="324">12</text><text x="323" y="288">18</text><text x="381" y="264">22</text><text x="439" y="288">18</text><text x="497" y="324">12</text><text x="555" y="354">7</text><text x="613" y="384">2</text>  
<text x="91" y="206">26</text><text x="149" y="206">27</text><text x="207" y="206">28</text><text x="265" y="206">29</text><text x="323" y="206">30</text><text x="381" y="206">31</text><text x="439" y="206">32</text><text x="497" y="206">33</text><text x="555" y="206">34</text><text x="613" y="206">35</text>  
<text x="91" y="418">26</text><text x="149" y="418">27</text><text x="207" y="418">28</text><text x="265" y="418">29</text><text x="323" y="418">30</text><text x="381" y="418">31</text><text x="439" y="418">32</text><text x="497" y="418">33</text><text x="555" y="418">34</text><text x="613" y="418">35</text>  
</g>  
<line x1="526" y1="30" x2="526" y2="405" stroke="`#222222`" stroke-width="2" stroke-dasharray="6 4" />  
<text x="534" y="40">34 °C or hotter</text>  
</g>  
</svg>

| Step | Do this | Why |
| --- | --- | --- |
| 1. Fix the threshold | 34 °C or hotter, in both tallies | If the line moves too, you cannot isolate the change. |
| 2. Count over the line | Earlier: 2. Later: 7 + 2 = 9 | The extremes are what you are asking about. |
| 3. Convert to chance | 2/100 = 2%; 9/100 = 9% | This allows records of different lengths to be compared. |
| 4. Take the ratio | 9% ÷ 2% = **4.5 times as often** | This states the change in exceedance frequency. |

**The causal idea:** far above the average, each column is much shorter than its neighbour toward the middle. A shift moves a taller column across the line.

Try other lines on the same tallies:

| Threshold | Earlier | Later | Change |
| --- | --- | --- | --- |
| 33 °C or hotter | 9 | 21 | about 2.3 times |
| 34 °C or hotter | 2 | 9 | 4.5 times |
| 35 °C or hotter | 0 | 2 | newly appears in this record |
| 27 °C or cooler | 9 | 2 | cool days become much rarer |

So in this town a modest shift does *not* barely change the extremes. Here, the rarer hot threshold is multiplied more.

#### Part B: State the zero point

A **reference (baseline) period** is the stretch of years whose average you treat as zero. "Warming of X °C" means X above *that* average.

For a real case, the Copernicus climate service reports that 2025 averaged 14.97°C globally, 0.59°C above the 1991–2020 average, and 1.47°C above its estimate for 1850–1900. The later number stands for the "pre-industrial" climate, before large-scale industry had much effect. The period 1850–1900 is the earliest for which instruments can support a global estimate. [climate.copernicus.eu](https://climate.copernicus.eu/sites/default/files/custom-uploads/GCH-2025/GCH2025-full-report.pdf)[climate.copernicus.eu](https://climate.copernicus.eu/GCH2025-about-data-and-methods)

The year and its temperature are identical in both statements. Only the zero moved:

$$
\underbrace{1.47}_{\text{above 1850–1900}} = \underbrace{0.59}_{\text{above 1991–2020}} + \underbrace{0.88}_{\text{gap between the two baselines}}
$$

A recent baseline already contains some of the warming, so it gives a smaller number. Neither baseline is wrong, but they answer different questions:

- **Versus 1850–1900:** how far have we moved from the early instrumental climate?
- **Versus 1991–2020:** how unusual is this compared with recent decades?

#### Part C: Attribution as changed odds

**Attribution** here means working out how much human influence changed the chance of a kind of event. You compare the same threshold in two worlds. The world without human influence cannot be observed today, so scientists usually simulate it with computer models.

Suppose a model study of our town finds that the "Earlier" tally describes summers without human influence, and the "Later" tally describes summers with it.

```mermaid
flowchart LR
    T["Same threshold: 34 °C or hotter"] --> N["Without human influence (modelled): 2 days in 100"]
    T --> H["With human influence: 9 days in 100"]
    N --> R["Ratio: 9 ÷ 2 = 4.5 times as likely"]
    H --> R
    R --> S["Of 9 such days, about 2 expected anyway and about 7 extra"]
```

**Worked conclusion for one 34 °C day:**

1. The chance without human influence was 2%, so such a day was possible anyway.
2. The chance with it is 9%, so such days are 4.5 times as likely.
3. The extra share is $(9-2)/9 \approx 78\%$ of such days, over the long run.
4. You cannot label *this* day as one of the 2 or one of the 7.

This is why "wholly caused by climate change" and "unrelated to climate change" are both wrong here. The single day is weather, and the change in its odds is climate.

**Real examples of the same logic:**

- A study of Europe's 2003 heatwave concluded it was very likely (confidence level >90%) that human influence had at least doubled the risk of a summer that hot. Its threshold had a stated baseline: 1.6°C above the 1961 to 1990 mean. [ideas.repec.org](https://ideas.repec.org/a/nat/nature/v432y2004i7017d10.1038_nature03089.html)[archive.ipcc.ch](https://archive.ipcc.ch/publications_and_data/ar4/wg1/en/ch9s9-4-3-3.html)
- The UN's climate science panel (the IPCC) looked at hot extremes over land that occurred once a decade on average in 1850–1900. It estimated that such an event now occurs 2.8 times per decade at about 1 °C of warming, and 4.1 times at 1.5 °C. [ipcc](https://www.ipcc.ch/report/ar6/wg1/figures/summary-for-policymakers/figure-spm-6)[stats.birs.ca](https://stats.birs.ca/ubco-workshops/2022/22w5079/files/Aur%c3%a9lien%20Ribes/RibesA_Kelowna.pdf)

---

### Faded Example

Two reports describe the same town today. **Report X** uses a recent baseline, and **Report Y** uses the early one. Every day now is 2 °C warmer than in the Early tally (average 30 °C). The Recent period was 1 °C warmer than Early.

| Daily high (°C) | 26 | 27 | 28 | 29 | 30 | 31 | 32 | 33 | 34 | 35 | 36 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Early | 2 | 7 | 12 | 18 | 22 | 18 | 12 | 7 | 2 | 0 | 0 |
| Recent | 0 | 2 | 7 | 12 | 18 | 22 | 18 | 12 | 7 | 2 | 0 |
| Now | ? | ? | ? | ? | ? | ? | ? | ? | ? | ? | ? |

> [!question] Fill in the missing steps
>
> 1. Threshold: 34 °C or hotter (given).
> 2. Counts: Early = 2, Recent = 9, Now = ______
> 3. Report Y's multiplier (Now vs. Early) = ______
> 4. Report X's multiplier (Now vs. Recent) = ______
> 5. Warming quoted by Y = ______ and by X = ______
> 6. Is either report's arithmetic wrong? What must both disclose?

> [!check]- Answer & Why  
> **Now tally:** shift every Early column two places right. From 28 to 36 °C the counts are 2, 7, 12, 18, 22, 18, 12, 7, 2, and 26 and 27 °C have zero.
>
> 2. Now = 12 + 7 + 2 = **21** days.
> 3. 21 ÷ 2 = **10.5 times**.
> 4. 21 ÷ 9 ≈ **2.3 times**.
> 5. Y quotes **2 °C**, and X quotes **1 °C**.
> 6. Neither is wrong arithmetically. Both must state the baseline next to the number. X's smaller figures describe change *since a period that had already warmed*. Presenting them as the total change since the early climate would be an error.

---

### Boundary Conditions & Failure Modes

| Where it breaks | What goes wrong | What to do |
| --- | --- | --- |
| The spread or shape changes | "Slide the whole tally" predicts the wrong counts. | Count from an actual or modelled later tally. |
| Very rare events, short records | A count of 2 could easily have been 0 or 5 through natural variation. | Use longer records or many model runs, and report a range. |
| Earlier count is zero | You cannot divide by zero. | Say "not seen in that record," which does not mean impossible. |
| Borrowing a multiplier | 4.5 belongs to this town, season, and threshold. | Recount for each new case. |
| Comparing two time periods | A difference alone does not show what caused it. | For attribution, compare worlds with and without human influence. |
| Mixing baselines | Numbers are subtracted or ranked unfairly. | Convert to one baseline first. |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: warm nights  
> A model study gives nightly low temperatures for 200 nights without human influence:
>
| °C | 22 | 23 | 24 | 25 | 26 | 27 |
| --- | --- | --- | --- | --- | --- | --- |
| Nights | 10 | 30 | 60 | 60 | 30 | 10 |
>
> The average is 24.5 °C. With human influence, every night is 1 °C warmer.
>
> 1. For "27 °C or warmer," find both chances and the ratio.
> 2. Last night was 27 °C. Write one accurate sentence about the role of climate change.
> 3. A recent baseline period averaged 25.0 °C. What warming does the 25.5 °C climate show against it, and against 24.5 °C?

> [!check]- Answer & Why
>
> 1. Without: 10/200 = **5%**. With: the old 26s and 27s now count, so (30 + 10)/200 = **20%**. The ratio is **4**.
> 2. For example: "Human influence made nights this warm about 4 times as likely in this study, though such nights could occur without it." About 3 in 4 such nights are extra, but you cannot say whether last night was one of them.
> 3. **0.5 °C** against the recent baseline and **1.0 °C** against 24.5 °C. The climate is the same, and the zero differs.

> [!question] Transfer: a flawed impact assessment  
> An assessment for a riverside project says: "Water will be only 0.6 °C warmer than our 2005–2024 baseline, so fish-stressing days will barely change."
>
> Its appendix shows:
>
| Period | Average water temperature | Stress days per year |
| --- | --- | --- |
| 1961–1990 | 0.9 °C below the 2005–2024 average | 5 |
| 2005–2024 | project baseline | 15 |
| Projected | 0.6 °C above the 2005–2024 average | 30 |
>
> 1. What is the projected warming against 1961–1990?
> 2. How do stress days change against each period?
> 3. Name the flaw in the assessment's sentence.
> 4. Does the table alone show that human influence multiplied stress days by 6?

> [!check]- Answer & Why
>
> 1. 0.6 + 0.9 = **1.5 °C**.
> 2. **2 times** the 2005–2024 count (15 to 30), and **6 times** the 1961–1990 count (5 to 30).
> 3. It judges the change in extremes by the size of the average shift. Its own appendix shows stress days doubling. It also leaves out how much change had already happened before its baseline.
> 4. **No.** It compares periods. Attribution needs the same future or present conditions with and without human influence. Other causes, such as less shade or lower river flow, could also change water temperature.

---

### Retention Anchors

**Decision triggers**

- When you see "only X degrees," ask **"How many cases cross the threshold, before and after?"**
- When you see a warming number, ask **"Above which years?"**
- When you see "caused by climate change," ask **"How did the odds change, compared with what?"**

**Invariants**

- Changing the baseline changes the quoted number, not the measured temperature.
- A frequency ratio is meaningful only with a stated threshold, place, season, and comparison period.
- Odds describe a class of events. They do not tag an individual day.

**Error traps**

- Expecting a small average shift to mean a small change in extremes.
- Reading "4.5 times as likely" as "4.5 degrees hotter" or "4.5 times as severe."
- Treating "this could have happened anyway" as "climate change had no effect."
