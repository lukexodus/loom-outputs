## From Global to Local: Baselines and Regional Change

### Advance Organizer

**Goal.** Put two climate projections on the same starting line, then judge whether the model behind them can say anything about one particular town.

**Use this procedure when** a report says "place X will warm by Y °C", or when two reports seem to disagree.

**What you already have:**

- **Grid boxes and ensembles:** a climate model splits the world into boxes, each holding one value of temperature at a time, and an *ensemble* is a set of many model runs showing a spread of results.
- **Baselines:** a *baseline* (reference period) is the stretch of years whose average you measure change from.
- **Resolution and zones:** how finely a map divides space can change the verdict you draw from it.

**Two terms for this unit.** A **projection** is an if–then statement: *if* emissions follow a given scenario, *then* this change follows. **1850–1900** is the usual stand-in for "pre-industrial", meaning before most fossil-fuel burning.

> [!question] Entry Prediction  
> Two reports describe **global** warming by 2081–2100 under the same emissions scenario.
>
> - Report 1: **+2.0 °C** relative to 1850–1900
> - Report 2: **+1.5 °C** relative to 1995–2014
>
> Which one projects a hotter world? Write down your answer and your reason.

> [!check]- Answer & Why  
> **Report 2.** It starts counting from a later, already warmer period. The world in 1995–2014 was about 0.85 °C warmer than in 1850–1900, so on Report 1's starting line Report 2 says $1.5 + 0.85 = 2.35$ °C.
>
> The naive step that fails is comparing 2.0 with 1.5 directly. Those numbers are distances measured from different starting points.

### Conceptual Why + Worked Example

#### Step A: Why baselines must match

A warming number is a subtraction:

$$
\text{change} = \text{future average} - \text{baseline average}
$$

Changing the baseline does not change the future. It only moves the zero mark. So define the **offset** as how much warmer the recent baseline was than the early one:

$$
\text{change from early baseline} = \text{change from recent baseline} + \text{offset}
$$

To go the other way, subtract the offset. Putting two numbers on one shared zero is called **matching reference periods**.

For global temperature, the IPCC (the UN's climate science panel) adds 0.85 °C to simulated changes measured from 1995–2014 to express them relative to 1850–1900. [ipcc](https://www.ipcc.ch/report/ar6/wg1/figures/summary-for-policymakers/figure-spm-8)

#### Step B: Why a region is not the globe

A global warming figure is an **area-weighted average**: each part of Earth counts in proportion to its area. An average of 2 °C does not mean each part is 2 °C. This is **regional versus global warming**.

Take a simplified planet that is 29% land and 71% ocean, where land warms 1.5 times as much as ocean, and the global average is 2.0 °C. Let $x$ be the ocean warming:

$$
0.71x + 0.29(1.5x) = 2.0 \;\Rightarrow\; 1.145x = 2.0 \;\Rightarrow\; x \approx 1.75
$$

So the ocean warms about **1.75 °C** and the land about **2.62 °C**. Neither one is 2 °C.

The real world shows the same pattern: projected warming over land is about 1.4 to 1.7 times that over the ocean, and high latitudes near the Arctic warm much faster than low latitudes. You know some of the reasons: [ap-plat.nies.go.jp](https://ap-plat.nies.go.jp/explore-adaptation/cca-1-4.html)

| Place | Why it can differ from the global average |
| --- | --- |
| Ocean | Large heat capacity gives a thermal lag, and evaporation carries heat away |
| Dry land | Less water is available for evaporative cooling |
| Snowy or icy regions | The ice–albedo loop reinforces warming |

A consequence for Step A: **a regional projection needs a regional offset.** The global 0.85 °C belongs to the global average only.

#### Step C: Why a model has a smallest useful size

A grid box 100 km on each side covers 10,000 km². A town 5 km on each side covers 25 km², which is 1/400 of the box. The model holds one temperature for the whole box, so it cannot tell the town from the hills or sea around it. It generally needs several boxes across a feature to represent that feature's shape.

**Downscaling** means producing finer-scale estimates from coarse model output.

| Kind | How it works | Main limit |
| --- | --- | --- |
| Statistical | Uses past records to link large-area conditions to local ones | Assumes the past link still holds in a warmer climate |
| Dynamical | Runs a finer-box model over one region, fed at its edges by the global model | Inherits errors from the global model feeding it |

**Downscaling limits:** it can add local detail such as coasts and hills, but a sharper map is not automatically a truer one. It needs checking against local measurements. Small areas also tend to show more natural variability, so the forced trend is harder to pin down.

#### Worked Example: Port Alder

Port Alder is a fictional coastal town, 5 km across, with mountains behind it. Both reports use the same emissions scenario, cover 2081–2100, and come from models with 100 km boxes.

- **Report A:** "Port Alder warms **+1.6 °C** relative to 1995–2014."
- **Report B:** "Port Alder warms **+2.1 °C** relative to 1850–1900."
- **Supplied:** in this grid box, 1995–2014 was **0.9 °C** warmer than 1850–1900.

**1. Check that only the baseline differs.** Scenario and future period match. *Why:* an offset can repair a different zero, but not a different future.

**2. Pick the shared baseline.** Use 1995–2014. *Why:* either works, and this one is closer to conditions residents have lived through.

**3. Pick the offset for the same area.** Use 0.9 °C, not 0.85 °C. *Why:* these are regional numbers.

**4. Convert Report B.** $2.1 - 0.9 = 1.2$ °C. *Why:* moving the zero later, to a warmer period, makes the change smaller.

**5. Compare.** A says 1.6 °C and B says 1.2 °C. Report A projects **0.4 °C more** warming, although its original number looked smaller.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" role="img" aria-label="Temperature ladder showing two baselines and two projected futures for Port Alder" font-family="sans-serif" font-size="13" fill="currentColor" stroke="none">  
 <title>(svg_diagram) Same temperatures, different zero marks</title>  
 <g stroke="currentColor" stroke-width="1.5">  
 <line x1="10" y1="320" x2="630" y2="320" />  
 <line x1="10" y1="230" x2="630" y2="230" />  
 <line x1="10" y1="110" x2="630" y2="110" stroke-dasharray="6 4" />  
 <line x1="10" y1="70" x2="630" y2="70" stroke-dasharray="2 3" />  
 <line x1="255" y1="320" x2="255" y2="237" />  
 <line x1="345" y1="320" x2="345" y2="117" />  
 <line x1="445" y1="230" x2="445" y2="117" />  
 <line x1="545" y1="230" x2="545" y2="77" />  
 </g>  
 <polygon points="255,230 250,240 260,240" />  
 <polygon points="345,110 340,120 350,120" />  
 <polygon points="445,110 440,120 450,120" />  
 <polygon points="545,70 540,80 550,80" />  
 <text x="10" y="338">1850–1900 average: 26.0 °C</text>  
 <text x="10" y="222">1995–2014 average: 26.9 °C</text>  
 <text x="10" y="102">Report B future: 28.1 °C</text>  
 <text x="10" y="62">Report A future: 28.5 °C</text>  
 <text x="262" y="280">offset 0.9</text>  
 <text x="352" y="260">B: +2.1</text>  
 <text x="452" y="175">B: +1.2</text>  
 <text x="552" y="155">A: +1.6</text>  
 <text x="320" y="20" text-anchor="middle">(svg_diagram) Same temperatures, different zero marks</text>  
</svg>

**6. Test the town-scale claim.** The town is 1/400 of a box, and neither report describes checked downscaling. Both claims naming Port Alder are **overstated**. A supportable wording is: "The model region containing Port Alder warms by about 1.2 to 1.6 °C relative to 1995–2014, across these two reports." That range covers two reports only, not all the uncertainty.

The full procedure:

```mermaid
flowchart TD
    A["Read both projections"] --> B{"Same scenario and future period?"}
    B -- "No" --> C["Do not attribute the gap to the models alone"]
    B -- "Yes" --> D{"Same baseline?"}
    D -- "No" --> E["Apply the offset for the same area"]
    D -- "Yes" --> F["Compare the changes"]
    E --> F
    F --> G{"Can the model resolve the claimed place?"}
    G -- "Yes, and checked locally" --> H["Supported at that scale"]
    G -- "No" --> I["Overstated: restate for the larger region"]
    G -- "Not enough information" --> J["Unverifiable: request evidence"]
```

### Faded Example

Kestrel Valley is 8 km wide and 30 km long. Same scenario, same future period, 50 km grid boxes.

- **Report C:** +2.4 °C relative to 1850–1900
- **Report D:** +1.7 °C relative to 1995–2014
- **Regional offset:** 1.0 °C

> [!question] Fill in the blanks
>
> 1. Shared baseline: 1850–1900. So I must change Report ____.
> 2. Operation: ____ the offset, giving ____ °C.
> 3. Report ____ projects more warming, by ____ °C.
> 4. One box covers ____ km² and the valley covers ____ km².
> 5. Verdict on "the valley floor will warm by exactly this much": ____, because ____.

> [!check]- Answer & Why
>
> 1. **D**, because it is the one on the other baseline.
> 2. **Add**: $1.7 + 1.0 = 2.7$ °C. Moving the zero to an earlier, cooler period makes the change larger.
> 3. **D**, by **0.3** °C.
> 4. Box $= 50 \times 50 = 2{,}500$ km². Valley $= 8 \times 30 = 240$ km².
> 5. **Overstated.** The box is about ten times the valley's area and averages floor and slopes together. Fewer than one box spans the valley in either direction.

### Boundary Conditions & Failure Modes

| Situation | Why simple offsetting breaks | What to do |
| --- | --- | --- |
| Different scenarios or future periods | The futures themselves differ | Ask for matching runs |
| Regional number, global offset | The region may have warmed by a different amount | Ask for the regional offset |
| A single year used as a baseline | One year is strongly affected by weather and internal variability | Use a multi-decade average |
| Rainfall given as percent change | Percentages of different bases do not simply add | Convert through the actual amounts |
| "40 more hot days per year" | A count of days is not a temperature | Recount from daily data against the new baseline |
| Gap between reports is very small | The offset is itself an estimate with a range | Do not rank them firmly |

**The rainfall trap in numbers.** Suppose the early baseline is 2,000 mm a year, the recent one 1,900 mm, and the future 2,090 mm. The change is +10% from the recent baseline but only +4.5% from the early one. Adding the −5% baseline shift to +10% would give +5%, which is wrong.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: the Marlo hillside farms  
> Marlo is a town covering 4 km by 6 km on a mountainous island. Both firms use the same scenario and future period.
>
> - **Firm E:** +1.8 °C relative to 1981–2010. It uses a 150 km model, statistically downscaled to a 1 km map, with no comparison against Marlo's weather records. It claims: "Marlo's hillside farms will warm by exactly 1.8 °C."
> - **Firm F:** +2.3 °C relative to 1850–1900.
> - **Regional offset** between 1850–1900 and 1981–2010: 0.7 °C.
> - **Global offset** between the same periods: 0.6 °C.
>
> Which firm projects more warming, by how much? Is Firm E's claim supported? What one piece of evidence would you request?

> [!check]- Answer & Why  
> **Comparison.** On 1850–1900, Firm E says $1.8 + 0.7 = 2.5$ °C, so it is **0.2 °C higher** than Firm F. The regional offset applies. The global 0.6 °C is a distractor.
>
> **Claim.** **Overstated.** A 150 km box covers 22,500 km², about 940 times the town's 24 km². The 1 km map looks detailed, but its detail comes from a statistical link that has not been tested for Marlo. "Exactly" also ignores the spread between runs.
>
> **Evidence request.** A test of the downscaling method against past local weather records, ideally from hillside stations and from years not used to build the method. A spread across several models would also help, but would not replace the local test.

> [!question] Transfer: is the kelp forest safe?  
> A kelp forest in a bay 3 km across is assumed to collapse if local sea temperature rises **1.8 °C above its 1995–2014 average**. A developer writes: "Global warming will reach 2.0 °C above 1850–1900. Subtracting 0.85 gives 1.15 °C, so the kelp is safe."
>
> **(a)** What is wrong? **(b)** A regional model with 25 km boxes then gives **+2.6 °C** above 1850–1900 for the surrounding sea, which had warmed **0.6 °C** between the two baselines. What can you now conclude?

> [!check]- Answer & Why  
> **(a)** The arithmetic matches baselines for the *global* average, but the threshold is *local sea* temperature. A global figure cannot stand in for one patch of ocean. The "safe" verdict is **unverifiable** from this evidence.
>
> **(b)** $2.6 - 0.6 = 2.0$ °C above 1995–2014, which is **0.2 °C past** the assumed threshold. For the surrounding sea, the projection now signals risk, so "safe" is not supported. For the bay itself the result is still uncertain: it is far smaller than one box, and the margin is narrow. Request local temperature records, checked downscaling, the spread across runs, and the evidence for the 1.8 °C threshold.

### Retention Anchors

**Decision triggers**

- See a warming number? Ask: **since when, and averaged over what area?**
- See two numbers? Match scenario, future period and baseline before comparing.
- See a town name? Compare the town's size with the grid box.

**Invariants**

- Changing the baseline moves the zero mark, not the future temperature.
- An earlier, cooler baseline gives a larger change. A later, warmer one gives a smaller change.
- The offset must describe the same area and quantity as the projection.

**Error traps**

- "2 °C globally means 2 °C here." The global figure is an average of unequal places.
- "A 1 km map means 1 km knowledge." Fine pixels can be drawn from coarse information.
- "The smaller number means less warming." Check where each number starts.
