## Net Zero Is Not a Frozen Concentration

### Advance Organizer

So far you have built two ledgers. The **carbon ledger** tracks CO2 moving between stores, and the **heat ledger** tracks energy coming in and going out. This unit runs both at once to answer one question: **if people stop adding CO2 on balance, what does temperature do next?**

Two refreshers:

- **Remaining budget:** warming rises roughly in step with cumulative CO2 emissions, so a temperature limit implies a limited total amount that can still be emitted.
- **Ocean lag:** the ocean warms slowly, so at a fixed forcing (the extra push on the heat balance, in W/m²) temperature keeps climbing for a long time.

A projection that mixes up "constant concentration" with "net-zero emissions" can get the direction of future warming wrong.

> [!question] Entry Prediction  
> In an imagined world, the air holds 445 ppm CO2 and warming is 1.4 °C. From today, human CO2 emissions are **net zero** (people add no more CO2 than they deliberately take back out) and stay that way. A century later, is warming closest to **(a)** 2.0 °C, **(b)** 1.4 °C, or **(c)** 0 °C? Write down your choice and one reason.

> [!check]- Answer & Why  
> **(b)** is the best estimate. Choosing (a) applies the ocean lag but assumes CO2 stays at 445 ppm, which it does not. Choosing (c) assumes the added CO2 quickly leaves the air, but you have seen that part of an excess lingers for a very long time.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the carbon ledger

**Net-zero CO2 emissions** means that human CO2 added to the air, minus CO2 that people deliberately take out, equals zero over a period such as a year.

The numbers below are rounded and illustrative. GtC means billion tonnes of carbon.

| Yearly flow (GtC/yr) | Before net zero | Just after net zero |
| --- | --- | --- |
| Human CO2, net | +11 | 0 |
| Uptake by ocean and land (natural sinks) | −6 | −3 |
| **Change in the air's stock** | **+5** | **−3** |

Using about 2.1 GtC per ppm, the air goes from gaining about 2.4 ppm per year to **losing** about 1.4 ppm per year.

Why do the sinks keep working when net emissions stop? They respond mainly to the **excess already in the air**, not to this year's emissions. The ocean and land have not yet caught up with that excess. The uptake fades over the decades as they do.

#### Concrete: the heat ledger

At any moment, the extra forcing $F$ is split two ways. Some is shed to space because the planet has warmed ($\lambda \Delta T$, where $\lambda$ is the restoring strength). The rest, $N$, is the energy imbalance, and it flows mostly into the ocean.

$$
F = \lambda\,\Delta T + N \qquad\Longrightarrow\qquad \Delta T = \frac{F - N}{\lambda}
$$

#### Worked example: two futures from one starting point

Take $\lambda = 1.25$ W/m² per °C. At the starting moment, $F = 2.5$ and $N = 0.75$ W/m².

**Step 1: check the start.** $\Delta T = (2.5 - 0.75)/1.25 = 1.4$ °C.

**Step 2: World A holds concentration at 445 ppm.** $F$ stays at 2.5. The ocean gradually warms, so $N$ shrinks toward 0. The end point is $2.5/1.25 = 2.0$ °C. That leaves 0.6 °C "in the pipeline."

**Step 3: World B is net zero.** Sinks pull concentration down to about 405 ppm over a century, so $F$ falls to 2.0. The ocean is still catching up, but $N$ has fallen to 0.25.

$$
\Delta T = \frac{2.0 - 0.25}{1.25} = 1.4\ ^\circ\text{C}
$$

**Step 4: read the cause.** $F$ fell by 0.5, which pushes toward cooling. $N$ also fell by 0.5, so less heat is being diverted into the ocean, which pushes toward warming. The two changes cancel.

#### Representational: the same two worlds

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 310" role="img" aria-label="Concentration and warming over time for constant concentration versus net zero (svg_diagram)" style="max-width:100%;height:auto;font-family:sans-serif">  
<rect x="0" y="0" width="640" height="310" fill="`#ffffff`" />  
<text x="320" y="18" text-anchor="middle" font-size="14" fill="#222">Same start, two futures (svg_diagram, schematic)</text>  
<text x="170" y="42" text-anchor="middle" font-size="13" fill="#222">CO2 in the air (ppm)</text>  
<text x="490" y="42" text-anchor="middle" font-size="13" fill="#222">Warming (°C)</text>  
<path d="M50,50 V240 H290 M370,50 V240 H610" stroke="#555" fill="none" />  
<path d="M110,50 V240 M430,50 V240" stroke="#999" stroke-dasharray="3,4" fill="none" />  
<path d="M50,181 L110,86" stroke="#444" stroke-width="2.5" fill="none" />  
<path d="M110,86 H290" stroke="`#c0392b`" stroke-width="2.5" fill="none" />  
<path d="M110,86 C140,135 200,172 290,181" stroke="`#1f6fb2`" stroke-width="2.5" stroke-dasharray="8,4" fill="none" />  
<path d="M370,224 L430,177" stroke="#444" stroke-width="2.5" fill="none" />  
<path d="M430,177 C470,140 540,118 610,113" stroke="`#c0392b`" stroke-width="2.5" fill="none" />  
<path d="M430,177 H610" stroke="`#1f6fb2`" stroke-width="2.5" stroke-dasharray="8,4" fill="none" />  
<path d="M430,82 H610" stroke="`#c0392b`" stroke-dasharray="2,4" fill="none" />  
<g font-size="11" fill="#222">  
<text x="45" y="89" text-anchor="end">445</text>  
<text x="45" y="184" text-anchor="end">405</text>  
<text x="365" y="180" text-anchor="end">1.4</text>  
<text x="365" y="86" text-anchor="end">2.0</text>  
<text x="520" y="76" text-anchor="middle">A's eventual level (centuries)</text>  
<text x="110" y="255" text-anchor="middle">start</text>  
<text x="290" y="255" text-anchor="end">+100 years</text>  
<text x="430" y="255" text-anchor="middle">start</text>  
<text x="610" y="255" text-anchor="end">+100 years</text>  
</g>  
<path d="M150,285 H190" stroke="`#c0392b`" stroke-width="2.5" />  
<text x="196" y="289" font-size="12" fill="#222">A: concentration held</text>  
<path d="M370,285 H410" stroke="`#1f6fb2`" stroke-width="2.5" stroke-dasharray="8,4" />  
<text x="416" y="289" font-size="12" fill="#222">B: net-zero CO2</text>  
</svg>

#### Abstract: the invariant

> **Temperature follows $(F - N)/\lambda$.** After net zero, sinks lower $F$ while ocean catch-up lowers $N$. If the two fall by about the same amount, temperature stays about flat.

This is **sink uptake counteracting thermal lag**. The lag has not disappeared. It is being opposed.

> [!question] Faded Example: finish the second half  
> Use $\lambda = 1.2$. At net zero, $F = 3.0$ and $N = 0.6$, so $\Delta T = 2.0$ °C. A century later, $F = 2.52$ and $N = 0.24$.
>
> 1. What is the warming now, and how much did it change?
> 2. What would the eventual warming have been if $F$ had stayed at 3.0?

> [!check]- Answer & Why
>
> 1. $(2.52 - 0.24)/1.2 = 1.9$ °C, a change of −0.1 °C. $F$ fell by 0.48 but $N$ fell by only 0.36, so the sink effect slightly outweighed the lag.
> 2. $3.0/1.2 = 2.5$ °C, or 0.5 °C of further warming.
>
> The leftover temperature change after emissions stop is called the **zero emissions commitment**. It can be slightly positive or slightly negative.

### First-Principles Mechanism & Misconceptions

#### Why the two effects are similar in size

The ocean moves both **heat** and **carbon** from its surface into deep water, and that mixing is slow. Slow heat burial causes the lag, while continued carbon burial (helped by uptake on land) lowers concentration.

No conservation law forces the two to cancel. A [2026 preprint](https://egusphere.copernicus.org/preprints/2026/egusphere-2026-1875/), not yet peer-reviewed when posted, estimated that 50 years after emissions stop, leftover ocean warming adds about 0.2 °C while falling CO2 removes about the same. In the flat10MIP comparison of climate models, the change at 50 years ranged from −0.27 °C to 0.27 °C across models. "About flat" is a good central estimate with real uncertainty around it. [egusphere.copernicus.org](https://egusphere.copernicus.org/preprints/2026/egusphere-2026-1875/)[frontiersin](https://www.frontiersin.org/journals/climate/articles/10.3389/fclim.2026.1877157/full)

#### Misconception 1: "Decades of substantial warming are locked in even after net zero"

> [!question] Predict  
> A briefing says: "The ocean lag guarantees much more warming after net zero." Which assumption about CO2 is hiding inside this sentence?

> [!check]- Answer & Why  
> It assumes concentration stays **fixed** after the stop.
>
> **Refute:** fixed concentration still requires emissions that replace what the sinks absorb. Net zero supplies no such replacement, so concentration falls.
>
> **Repair:** the lag result is right for World A. For net-zero CO2 (World B), models show that warming from the remaining imbalance and cooling from continued carbon uptake roughly balance. [gmd.copernicus.org](https://gmd.copernicus.org/articles/18/5699/2025/gmd-18-5699-2025-relations.html)

So to hold concentration flat, people would have to keep emitting about as much as the sinks take up. In the table above, emitting 3 GtC/yr just after that point would give a flat concentration and **continued warming**.

#### Misconception 2: "Net zero means nothing is emitted at all"

> [!question] Predict  
> In one year, people emit 5 GtCO2 and deliberately take 5 GtCO2 out of the air. The ocean and land absorb a further 10 GtCO2. Is this net-zero CO2? What happens to the air's stock?

> [!check]- Answer & Why  
> **Yes, it is net zero.** $5 - 5 = 0$, even though emissions are not zero.
>
> **Refute:** "net" describes a subtraction of two human flows.
>
> **Repair:** the air's stock falls by 10 GtCO2 because of the natural sinks. Those sinks are **not** counted a second time to cancel human emissions. If the 10 were used to "balance" 10 GtCO2 of extra emissions, you would be back at a flat concentration (World A).

#### Overshoot and drawdown

**Overshoot** means warming passes a chosen limit and later comes back down. **Drawdown** here means lowering it through **net-negative** emissions: people take out more CO2 than they add. The IPCC concludes that warming above a level could be gradually reduced by achieving and sustaining net negative global CO2 emissions. [ipcc](https://www.ipcc.ch/report/ar6/syr/resources/spm-headline-statements)

**Worked estimate.** The IPCC's best estimate is 0.45 °C per 1000 GtCO2 of cumulative emissions. [twn](https://twn.my/title2/unsd/2021/unsd210806.htm)

1. Suppose the budget for a limit is exceeded by 600 GtCO2.
2. The overshoot is $600 \times 0.45/1000 = 0.27$ °C.
3. At a net −10 GtCO2/yr, undoing 600 GtCO2 takes $600/10 = 60$ years.

Why this is only an estimate: it assumes cooling on the way down mirrors warming on the way up. In a model experiment that took back all cumulative emissions, the leftover temperature ranged from −0.7 to +0.5 °C depending on the model. [gmd.copernicus.org](https://gmd.copernicus.org/articles/18/5699/2025/gmd-18-5699-2025.pdf)

#### Boundaries of the model

- **CO2 only.** Other gases and airborne particles also change $F$. A flat result for CO2 does not settle what total warming does.
- **Flat temperature is not a restored planet.** Deep ocean warming and ice sheet melt will keep raising sea level for centuries to millennia. [ftbchambers](https://www.ftbchambers.co.uk/index.php/elblog/view/can-we-keep-1.5-alive-key-messages-from-the-ar6-synthesis-report)
- **Cooling is not rewinding.** Bringing global temperature back down does not show that ice or ecosystems return to their earlier state, or follow the same path back.
- **Climate is not weather.** $\Delta T$ here is a long-run global average. Individual years still vary around it.

### Contrasting Cases

| Case | Net human CO2 | Concentration | Temperature tendency |
| --- | --- | --- | --- |
| Emissions held at today's rate (**non-example**) | Large, positive | Rises | Keeps warming |
| Concentration held fixed | Positive, matching sink uptake | Flat | Keeps warming toward equilibrium |
| Net-zero CO2 | Zero | Falls slowly | About flat |
| Net-negative CO2 | Below zero | Falls faster | Expected to cool gradually |

The non-example matters: **constant emissions** are not net zero, and they do not even give constant concentration here. A flat flow into a stock still fills it if inflow exceeds outflow.

```mermaid
flowchart TD
    Z["Net human CO2 flow = 0"] --> S["Sinks keep absorbing the excess"]
    S --> C["Concentration falls"]
    C --> F["Forcing F falls: cooling push"]
    O["Ocean keeps catching up"] --> N["Heat flow N falls: warming push"]
    F --> T["Warming = (F - N) / λ"]
    N --> T
    T --> R["About flat if the two falls match"]
```

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why temperature can stay about flat after net zero even though the ocean has not finished warming.

> [!check]- Answer & Why  
> Sinks keep taking up the excess CO2, so concentration and forcing fall. At the same time, the ocean catches up and takes in less heat. The first change pushes toward cooling and the second toward warming, and they are of similar size. An answer that says "the lag disappears" or "warming stops because emissions stop" misses the balance.

> [!question] 2. Discrimination  
> Scenario P keeps CO2 at 450 ppm from 2060 onward. Scenario Q reaches net-zero CO2 in 2060 at 450 ppm. Other influences are identical. Which is warmer in 2160, and why?

> [!check]- Answer & Why  
> **P is warmer.** It keeps $F$ fixed while $N$ shrinks, so $(F - N)/\lambda$ rises. In Q, concentration falls after 2060, so $F$ falls too. Sharing a concentration in 2060 does not mean sharing a future.

> [!question] 3. Novel transfer: audit an impact study  
> A coastal study states: "Global net-zero CO2 arrives in 2050 at 1.6 °C. Because of ocean lag, we add 0.6 °C of committed warming. After that, sea level stops rising once temperature stabilizes." Find two errors.

> [!check]- Answer & Why
>
> 1. **The extra 0.6 °C** borrows a constant-concentration result and applies it to net zero. The central expectation is roughly 1.6 °C, with some model spread. Non-CO2 influences would need a separate check.
> 2. **Stable air temperature does not stop sea-level rise.** The deep ocean keeps warming and ice keeps responding for a very long time.
>
> The errors push in opposite directions: the study likely overstates future air warming and understates long-run coastal risk.

> [!question] 4. Spiral link: lag and the long tail  
> Earlier you learned that part of a CO2 pulse lingers for a very long time. Why does that stop net zero from quickly returning temperature to its starting level?

> [!check]- Answer & Why  
> Sinks remove only part of the excess on century timescales. The remaining CO2 keeps $F$ well above zero. As $N$ fades, that remaining forcing is what sustains the warming. Net zero mainly **halts further CO2-driven warming**. It does not undo warming that has occurred.

### Retention Anchors

**Primitives**

- **Net-zero CO2:** human emissions minus deliberate human uptake equals zero.
- **Warming:** $\Delta T = (F - N)/\lambda$.
- **Drawdown:** net-negative human CO2, used to reverse an overshoot.

**Causal edges**

- Net zero → sinks outweigh net human input → concentration falls → $F$ falls.
- Ocean catches up → $N$ falls → warming push.
- Similar falls in $F$ and $N$ → temperature about flat.

**Refuted**

- ~~"Lots of warming is locked in after net-zero CO2."~~ That result belongs to fixed concentration.
- ~~"Net zero means zero emissions."~~ It means two human flows balance.
- ~~"Flat or falling temperature restores everything."~~ Seas, ice and ecosystems have their own timescales.

**Next:** this ledger covered CO2 alone. The next unit asks how to compare it with methane and other gases.
