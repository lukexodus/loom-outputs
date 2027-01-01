## A Projection Is Not a Forecast: Scenarios

### Advance Organizer

You can already turn a total of CO₂ emissions into an approximate amount of warming. The open question is **where the emissions number comes from**, since it lies in the future and depends on what people do.

This unit opens the chapter on reading projections. Before you audit any claim about 2050 or 2100, you need to find the hidden "if" behind the number and test whether it still holds.

**Refresher.** Warming from CO₂ roughly tracks the *cumulative* (all-time added-up) tonnes emitted. Weather is one noisy day, while climate is the long-run statistics underneath it.

Figures described as "current" are as of 31 December 2026.

### Entry Prediction

> [!question] Commit before reading on  
> A chart shows three lines reaching about 1.8 °C, 2.7 °C and 4.4 °C of warming late this century, compared with 1850–1900. A headline says: **"Scientists predict 4.4 °C."**
>
> Write down (a) whether the headline is justified, and (b) one thing you would need to know to decide.

> [!check]- Answer & Why  
> It is not justified. Each line answers a different "if": *if* emissions follow this path, *then* warming is about this much. Picking the top line silently picks an assumption about human choices. You need to know which path each line assumes, and whether the world could still follow it.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: three carbon ledgers

Three analysts use the **same physics**: about 0.45 °C of warming per 1,000 billion tonnes of CO₂ (GtCO₂). That is a central estimate with real uncertainty around it. Each assumes a different average yearly emission for the 30 years 2027–2056.

| Ledger | Assumed emissions (GtCO₂/yr) | Total over 30 years (rate × time) | Added warming |
| --- | --- | --- | --- |
| A: emissions grow | 55 | 1,650 | about 0.74 °C |
| B: stay near today | 43 | 1,290 | about 0.58 °C |
| C: roughly halve | 22 | 660 | about 0.30 °C |

These are toy ledgers: CO₂ only, and warming *added* after 2026. None of the analysts made an arithmetic error. Their answers differ because their **inputs** differ.

#### Representational: where the "if" enters

```mermaid
flowchart LR
    A["Backstory<br/>population, economy,<br/>technology, policy"] --> B["Emissions scenario<br/>assumed tonnes per year"]
    B --> C["Climate model<br/>energy and carbon physics"]
    C --> D["Conditional projection<br/>IF this path, THEN this warming"]
    E["Measured trends"] -. "is the IF still plausible?" .-> B
```

#### Abstract: the invariant rule

- An **emissions scenario** is an assumed year-by-year path of future emissions, built from a consistent backstory. It is an *input* to a climate model.
- A **conditional (if–then) projection** is the climate result that follows *if* that path happens.

For CO₂ alone, the core of it is:

$$
\text{added warming} \approx 0.45\ ^\circ\text{C} \times \frac{\text{cumulative emissions in the scenario (GtCO}_2)}{1000}
$$

Read every projected number with this sentence:

> **If** emissions follow ___, **then** warming is about ___ (range ___) **by** ___, **measured above** ___.

### First-Principles Mechanism & Misconceptions

#### Why scientists cannot just forecast 2100

Physics can tell us how the planet's energy balance responds to added CO₂. It cannot tell us which laws governments will pass, what batteries will cost, or how much coal gets burned in 2070. So scientists supply several possible answers to the human part and calculate the climate response to each.

|  | Weather forecast | Climate projection |
| --- | --- | --- |
| Starts from | Today's measured atmosphere | An assumed emissions path |
| Claims | What a particular day will be like | Long-run statistics, *if* the path happens |
| Useful range | Up to about two weeks | Decades to centuries |
| Checked by | Waiting for the day | Comparing many years with the response expected for the emissions that actually occurred |

A cold week therefore does not test a 2100 projection. It is one noisy day-to-day wiggle on a slowly moving floor.

#### Scenarios come in generations, and they expire

A **scenario generation** is a matched set built together, using the data and assumptions available at the time. Modelling groups run a new coordinated round every six to seven years. [carbonbrief](https://www.carbonbrief.org/explainer-the-cmip7-emissions-scenarios-and-how-they-explore-future-climate-change)

| Generation (label style) | Main IPCC use | How to read it |
| --- | --- | --- |
| SRES (A1FI, B1) | Reports of 2001 and 2007 | Letter codes for backstories |
| RCP (RCP8.5) | 2013 report | Number ≈ forcing in W/m² by 2100 |
| SSP (SSP5-8.5) | 2021 report | Backstory 5, about 8.5 W/m² by 2100 |
| CMIP7 set (High, Medium, Low…) | Next (seventh) report | Name describes the emissions path |

The IPCC is the UN panel that assesses climate science. CMIP is the shared project in which modelling groups run the same inputs so results can be compared.

The newest set, published in April 2026, has seven scenarios and drops the old "no climate policy" baselines. It instead explores current policies continuing, strengthening or weakening. Much of what you audit will still use SSP or RCP labels [Inference]. [carbonbrief](https://www.carbonbrief.org/explainer-the-cmip7-emissions-scenarios-and-how-they-explore-future-climate-change)

#### Plausible does not mean probable

A scenario is **plausible** if the world could still follow it, given where things stand and how they are changing. That is weaker than **probable**. The authors of the new set assign no likelihoods to any scenario, and say futures outside the range might exist. [carbonbrief](https://www.carbonbrief.org/explainer-the-cmip7-emissions-scenarios-and-how-they-explore-future-climate-change)

Check an "if" with three questions:

1. **Start:** Do its early years match what has since been measured?
2. **Size:** What average yearly emission does it need, and how does that compare with today?
3. **Drivers:** Does its backstory still fit trends in technology, policy and fuel use?

For the size check, today's figure is about 43.3 billion tonnes of total CO₂, the projection for 2026. [news.exeter.ac.uk](https://news.exeter.ac.uk/faculty-of-environment-science-and-economy/fossil-co2-emissions-decrease-in-2026/)

#### Worked example: auditing "4.4 °C"

**Claim:** "Under SSP5-8.5, warming reaches about 4.4 °C in 2081–2100, above 1850–1900."

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Decode the label | Backstory 5 (fossil-fuelled growth), about 8.5 W/m² by 2100 | The label *is* the "if" |
| 2. Say the full sentence | If emissions rise very steeply, then about 4.4 °C late this century | Stops the number travelling without its condition |
| 3. Size check | About 7,600 GtCO₂ over 2024–2100, so $7600 \div 77 \approx 99$ per year, about 2.3 times today | Warming follows the total, so the average rate shows what must happen |
| 4. Driver check | The new scenario authors judge these levels implausible | Arithmetic shows the size; trends show whether it can occur |
| 5. Verdict | Usable as a "what if", not as a description of where we are heading | The calculation and the assumption are judged separately |

The reasons for step 4 are cheaper renewables, the arrival of climate policy and recent emission trends. Not all of this is recent progress: part of the change reflects that the very high path was never particularly likely. [gmd.copernicus.org](https://gmd.copernicus.org/articles/19/2627/2026/)[carbonbrief](https://www.carbonbrief.org/explainer-the-cmip7-emissions-scenarios-and-how-they-explore-future-climate-change)

#### Faded example: your turn

The new **Low** scenario totals about 673 GtCO₂ (net, meaning emissions minus removals) over 2024–2100, with central warming of 1.8 °C in 2100.

> [!question] Fill the three blanks
>
> 1. If ______, then about ______ by ______, above ______.
> 2. Average yearly net emission = ______ ÷ 77 = ______, which is ______ % below 43.3.
> 3. For this "if" to happen, what must change?

> [!check]- Answer & Why
>
> 1. If emissions follow the Low path, then about 1.8 °C by 2100, above 1850–1900.
> 2. $673 \div 77 \approx 8.7$ GtCO₂ per year, about 80% below today. The average is used because warming depends on the total, however it is spread across years.
> 3. Emissions must fall fast and far, then removals must exceed them late in the century. This requires much stronger policy. It can be plausible as something still achievable without being the path we are on.

#### Misconception: "The top line is what scientists predict"

> [!question] Predict  
> In the newest set, which scenario do its authors call the most likely: High, or Medium (current policies)?

> [!check]- Answer & Why  
> **Neither.** No scenario is given a probability. The authors specifically caution against reading Medium as most likely. High is built to be about as high as they judge plausible if current climate policies are rolled back.

**Refute.** A top line marks an edge of the futures being explored. If it were a prediction, the lower lines on the same chart would have no purpose.

**Repair.** Treat the set as a **menu of ifs**. The height of a line tells you the consequence of its assumption, not the chance of that assumption.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 340" role="img" aria-label="Schematic of one observed past splitting into several scenario futures after 2026">  
 <rect x="0" y="0" width="680" height="340" fill="`#ffffff`" />  
 <text x="60" y="18" font-size="13" font-weight="bold" fill="#222">One past, several ifs: warming in °C above 1850–1900 (svg_diagram)</text>  
 <g stroke="`#e3e3e3`" stroke-width="1">  
 <line x1="60" y1="238" x2="520" y2="238" />  
 <line x1="60" y1="186" x2="520" y2="186" />  
 <line x1="60" y1="134" x2="520" y2="134" />  
 <line x1="60" y1="82" x2="520" y2="82" />  
 <line x1="60" y1="30" x2="520" y2="30" />  
 </g>  
 <line x1="60" y1="290" x2="520" y2="290" stroke="#555" />  
 <line x1="60" y1="30" x2="60" y2="290" stroke="#555" />  
 <g font-size="12" fill="#444">  
 <text x="42" y="294">0</text><text x="42" y="242">1</text><text x="42" y="190">2</text><text x="42" y="138">3</text><text x="42" y="86">4</text><text x="42" y="34">5</text>  
 <text x="46" y="308">2000</text><text x="164" y="308">2026</text><text x="274" y="308">2050</text><text x="504" y="308">2100</text>  
 </g>  
 <line x1="180" y1="30" x2="180" y2="290" stroke="#888" stroke-dasharray="3 4" />  
 <text x="186" y="278" font-size="12" fill="#444">futures split after here</text>  
 <path d="M60,248 L100,240 L140,227 L180,215" fill="none" stroke="#111" stroke-width="3" />  
 <path d="M180,215 C300,180 420,120 520,46" fill="none" stroke="#888" stroke-width="2" stroke-dasharray="7 5" />  
 <path d="M180,215 C270,192 420,162 520,118" fill="none" stroke="`#b2182b`" stroke-width="2.5" />  
 <path d="M180,215 C270,192 400,158 520,139" fill="none" stroke="`#d6762a`" stroke-width="2.5" />  
 <path d="M180,215 C230,198 290,190 520,196" fill="none" stroke="`#2166ac`" stroke-width="2.5" />  
 <path d="M180,215 C220,200 270,192 300,194 C360,200 440,207 520,207" fill="none" stroke="`#1b7837`" stroke-width="2.5" />  
 <g font-size="12">  
 <text x="528" y="50" fill="#666">SSP5-8.5 (older) 4.7</text>  
 <text x="528" y="121" fill="`#b2182b`">High 3.3</text>  
 <text x="528" y="143" fill="`#a85a15`">Medium 2.9</text>  
 <text x="528" y="196" fill="`#2166ac`">Low 1.8</text>  
 <text x="528" y="214" fill="`#1b7837`">Very-low 1.6</text>  
 </g>  
 <text x="60" y="330" font-size="11" fill="#555">Schematic: only the 2100 end values are to scale. Four of the seven new scenarios shown.</text>  
</svg>

The end values are central estimates from a Carbon Brief analysis using one simple climate model, not final results from the full new models. That is why its older SSP5-8.5 value (4.7 °C) differs a little from the 2021 report's 4.4 °C. [carbonbrief](https://www.carbonbrief.org/explainer-the-cmip7-emissions-scenarios-and-how-they-explore-future-climate-change)

#### Boundary conditions

- **One "if" still gives a range.** The climate's sensitivity is not known exactly. In that analysis High gives 3.3 °C, with a range of 2.6–4.4 °C. Lower emissions do not guarantee a mild result. [carbonbrief](https://www.carbonbrief.org/explainer-the-cmip7-emissions-scenarios-and-how-they-explore-future-climate-change)
- **Retiring a top line does not retire the physics.** The old calculation still says what very high emissions would do. What changed is the judgment about its "if".
- **A falling line assumes something.** A temperature that comes back down relies on large CO₂ removal actually happening, and drawing it on a chart does not deliver it. A returned temperature also need not return an ice sheet or a forest, because of hysteresis.

### Contrasting Cases

| Statement | What it is | Sound use? | The deciding feature |
| --- | --- | --- | --- |
| "70% chance of rain in this town tomorrow." | Forecast (**non-example**) | Yes, as a forecast | Predicts a particular day from today's state |
| "If policies stay as in 2025, about 2.9 °C by 2100." | Conditional projection | Yes | The "if" and the year travel with the number |
| "We tested the reservoir design against a High path as a stress test." | Conditional projection | Yes | A demanding "if" is chosen openly, and not called likely |
| Impact assessment for a dam: "Warming will be 1.8 °C by 2100, so no safety margin is needed." | Projection dressed up as forecast | No | Silently assumes the Low path and its steep emission cuts |

The last two show that the choice of scenario is not the flaw by itself. The flaw is **hiding the choice** or treating it as settled. It can mislead downward as easily as upward.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In two or three sentences, explain why a climate model can give a confident-looking number for 2100 without that number being a forecast.

> [!check]- Answer & Why  
> The model calculates how climate responds to emissions it is *given*. Those emissions depend on human choices that the physics cannot predict, so the output holds only if the assumed path happens. The precision of the calculation says nothing about the chance of the assumption.

> [!question] 2. Discrimination  
> Label each as *measurement*, *forecast* or *projection*:  
> (a) "Global average temperature rose over the past 50 years."  
> (b) "A typhoon will probably make landfall on Friday."  
> (c) "Under a high-emissions path, hot extremes become more frequent by 2070."

> [!check]- Answer & Why  
> (a) **Measurement:** it reports a past trend, with no "if" about the future. (b) **Forecast:** it predicts a particular event from the current state. (c) **Projection:** it describes long-run statistics that follow *if* a stated path happens.

> [!question] 3. Novel transfer  
> A land-use study says: "RCP8.5, the business-as-usual future, shows this wetland drying out by 2100. Since it will be lost anyway, draining it now does no extra harm."
>
> Audit the "if" and the conclusion.

> [!check]- Answer & Why
>
> - **Label:** RCP8.5 is an older-generation path with about 8.5 W/m² of forcing by 2100.
> - **Plausibility:** it is a very high path, and calling it business-as-usual does not fit current trends.
> - **Logic:** "lost under this if" became "lost anyway". The wetland's fate under lower paths has not been shown.
> - **Counterfactual:** draining must be compared with a world where it is not drained, under the same scenario. That difference includes habitat and stored carbon lost now.
> - **Evidence request:** results for current-policy and lower scenarios. This does not show the wetland is safe. It shows the study has not established that it is doomed.

> [!question] 4. Spiral link: cumulative emissions  
> The Medium scenario totals about 2,814 GtCO₂ over 2024–2100. Assume about 43 per year was emitted in 2024–2026. The remaining budget for a 50% chance of staying below 2 °C, after that, is about 1,035 GtCO₂. Compare the two.

> [!check]- Answer & Why  
> Already used: $43 \times 3 \approx 129$. Left in the scenario: $2814 - 129 = 2685$. Ratio: $2685 \div 1035 \approx 2.6$. The path emits about 2.6 times the 2 °C budget of 1,035 GtCO₂, which fits its central warming of about 2.9 °C. A scenario's cumulative total is what connects its label to its temperature. [csiro](https://www.csiro.au/en/research/environmental-impacts/emissions/global-greenhouse-gas-budgets/global-carbon-budget)

> [!question] 5. Spiral link: one year versus the trend  
> Fossil CO₂ emissions are projected to fall 0.4% in 2026. A commentator concludes: "We are now on the Very-low path" (310 GtCO₂ net over 2024–2100). Evaluate.

> [!check]- Answer & Why  
> The conclusion does not follow.
>
> - One year is not a trend, just as one cool day is not a climate shift. The fall was driven partly by solar and wind growth, and partly by the Iran conflict.
> - Fossil CO₂ is not all CO₂. With land-use emissions, the total is projected to *rise*, from 42.8 billion tonnes to 43.3 billion.
> - Very-low needs an average of $310 \div 77 \approx 4$ per year, about 91% below today. A 0.4% dip is nowhere near evidence of that. [news.exeter.ac.uk](https://news.exeter.ac.uk/faculty-of-environment-science-and-economy/fossil-co2-emissions-decrease-in-2026/)

### Retention Anchors

**Primitives**

- **Emissions scenario:** an assumed emissions path; an input.
- **Conditional projection:** if this path, then this climate result.
- **Scenario generation:** a set built from one period's knowledge; it gets replaced.
- **Plausible:** could still happen. It does not mean probable.

**Causal edges**

- Backstory → emissions path → cumulative CO₂ → projected warming.
- New measurements and trends → revised judgment about which "ifs" remain plausible.

**Read-out sentence:** If ___, then ___ (range ___) by ___, above ___.

**Three checks:** start, size, drivers.

**Refuted**

- "The highest line is the prediction." It is the consequence of the most demanding "if" in the set.
- "A projection is a long-range weather forecast." It describes long-run statistics under an assumption.
- "Dropping a high scenario means the risk is gone." Each remaining path still has a range, and several still lead well past 2 °C.
