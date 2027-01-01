## Reading curves: when more input gives less extra

### Advance Organizer

**Where this sits:** Chapter 0, Tools for Reading a Food System. It is the tool for checking any claim of the form "add more of this and you get more of that."

**What you bring:**

- **Rates:** a rate is an amount per something, such as kilometres per hour.
- **Fair comparisons:** a change only means something once you say what it is compared with (the baseline).

**Problem solved:** "The harvest keeps going up" can be true while each new bag of fertilizer does far less than the one before. This unit shows you how to see that in a table or a plot.

**Two plain words used throughout:**

- An **input** is something you put in, such as water or fertilizer.
- An **output** is what you get out, such as tonnes of grain.

> [!question] Entry Prediction  
> **Fertilizer** is material added to soil to feed plants. **Nitrogen** is one nutrient it can supply, which plants need to build protein.
>
> A 1-hectare maize field gives **3.0 tonnes** of grain with no added nitrogen and **5.0 tonnes** with 40 kg of added nitrogen. With **80 kg**, and everything else the same, what do you expect?
>
> - A. Exactly 7.0 tonnes
> - B. More than 5.0 but less than 7.0 tonnes
> - C. More than 7.0 tonnes
>
> Pick one and say why before opening the answer.

> [!check]- Answer & Why  
> **B is the best prediction.** In the example data below, the harvest is 6.4 tonnes.
>
> The first 40 kg relieved a serious shortage of nitrogen. The second 40 kg goes to plants that are already less short of it, so other limits, such as water or light, start to matter more.
>
> Two points alone cannot *prove* this. Choosing A assumes that the second step behaves like the first, and that assumption needs evidence.

### Concrete-to-Abstract Model

#### The case: one field, six seasons of the same test

Suppose the field is tested with six amounts of nitrogen, with the same seed, water and weather each time. These numbers are made up for teaching, and real fields are noisier.

| Nitrogen added (kg) | Grain harvested (tonnes) |
| --- | --- |
| 0 | 3.0 |
| 40 | 5.0 |
| 80 | 6.4 |
| 120 | 7.2 |
| 160 | 7.6 |
| 200 | 7.7 |

The nitrogen figures count the nitrogen itself, not the weight of the fertilizer bag.

#### The picture: axes and data points

A plot has two **axes**, which are measuring lines set at right angles:

- The **horizontal axis** (left to right) usually shows the input.
- The **vertical axis** (bottom to top) usually shows the output.

A **data point** is one dot that holds one pair of numbers. The dot above 40 and level with 5.0 means "40 kg of nitrogen went with 5.0 tonnes."

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 420" role="img" aria-label="Harvest against nitrogen added; each equal step of nitrogen adds a smaller rise" style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px">  
<title>Harvest against nitrogen added (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1.5" fill="none">  
<path d="M70 30 V360 H600" />  
<path d="M65 280 H70 M65 200 H70 M65 120 H70 M65 40 H70" />  
<path d="M170 360 V365 M270 360 V365 M370 360 V365 M470 360 V365 M570 360 V365" />  
</g>  
<g fill="currentColor" text-anchor="end">  
<text x="60" y="364">0</text>  
<text x="60" y="284">2</text>  
<text x="60" y="204">4</text>  
<text x="60" y="124">6</text>  
<text x="60" y="44">8</text>  
</g>  
<g fill="currentColor" text-anchor="middle">  
<text x="70" y="380">0</text>  
<text x="170" y="380">40</text>  
<text x="270" y="380">80</text>  
<text x="370" y="380">120</text>  
<text x="470" y="380">160</text>  
<text x="570" y="380">200</text>  
<text x="335" y="408">Input: nitrogen added (kg)</text>  
<text x="22" y="200" transform="rotate(-90 22 200)">Output: grain (tonnes)</text>  
</g>  
<path d="M70 240 H170 V160 H270 V104 H370 V72 H470 V56 H570 V52" fill="none" stroke="`#e8590c`" stroke-width="2" stroke-dasharray="5 4" />  
<polyline points="70,240 170,160 270,104 370,72 470,56 570,52" fill="none" stroke="`#1c7ed6`" stroke-width="2.5" />  
<g fill="`#1c7ed6`">  
<circle cx="70" cy="240" r="5" />  
<circle cx="170" cy="160" r="5" />  
<circle cx="270" cy="104" r="5" />  
<circle cx="370" cy="72" r="5" />  
<circle cx="470" cy="56" r="5" />  
<circle cx="570" cy="52" r="5" />  
</g>  
<g fill="`#e8590c`" font-weight="bold">  
<text x="176" y="206">+2.0</text>  
<text x="276" y="138">+1.4</text>  
<text x="376" y="94">+0.8</text>  
<text x="476" y="76">+0.4</text>  
<text x="576" y="72">+0.1</text>  
</g>  
</svg>

The blue line joins the measured dots to guide your eye. It does not prove what happens between them. The orange dashed "stairs" show that every step is equally wide (40 kg), but each rise is shorter than the last.

#### The invariant: subtract neighbours, then divide

**Extra output per extra input** is how much more you get for each additional unit you put in, between two neighbouring points:

$$
\text{extra output per extra input} = \frac{\text{later output} - \text{earlier output}}{\text{later input} - \text{earlier input}}
$$

**Diminishing returns** means that, with other things held the same, each further unit of one input adds less output than the units before it. "Returns" here simply means what you get back.

#### Why the gains fade

A **bottleneck** is the part that currently limits the whole. Adding nitrogen helps most while nitrogen is the bottleneck.

```mermaid
flowchart LR
    A["Little nitrogen: it is the main bottleneck"] -->|"add a step"| B["Large extra harvest"]
    B -->|"keep adding"| C["Plants are less short of nitrogen"]
    C --> D["Water, light or the plant's own limits matter more"]
    D -->|"add a step"| E["Small extra harvest"]
    D --> F["More of the added nitrogen goes unused by the crop"]
```

This is a simplified picture, since several limits can act at once. Unused nitrogen does not simply vanish: by mass balance it must go somewhere, such as staying in the soil, washing into water or escaping to the air.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the nitrogen field

**Step 1. Read what each column measures, with units.** Input is kg of nitrogen and output is tonnes of grain. Without units, "gain" has no meaning.

**Step 2. Check what else changed.** Seed, water and weather were held the same. If they had changed too, you could not credit the difference to nitrogen.

**Step 3. Subtract neighbouring points.** Comparing each point with the one just before it shows what *that step alone* did.

**Step 4. Divide by the step size.** This makes steps comparable. Turning tonnes into kg (1 tonne = 1000 kg) gives kg of grain per kg of nitrogen.

| Step (kg N) | Extra input (kg) | Extra grain (t) | Extra grain per kg of nitrogen (kg) |
| --- | --- | --- | --- |
| 0 → 40 | 40 | 5.0 − 3.0 = 2.0 | 2000 ÷ 40 = **50** |
| 40 → 80 | 40 | 6.4 − 5.0 = 1.4 | 1400 ÷ 40 = **35** |
| 80 → 120 | 40 | 7.2 − 6.4 = 0.8 | 800 ÷ 40 = **20** |
| 120 → 160 | 40 | 7.6 − 7.2 = 0.4 | 400 ÷ 40 = **10** |
| 160 → 200 | 40 | 7.7 − 7.6 = 0.1 | 100 ÷ 40 = **2.5** |

**Step 5. State where the gains fade.** They shrink from the second step onward and are nearly gone after 160 kg. The last step gives one twentieth as much per kg as the first (2.5 against 50).

#### Faded practice: water on a wheat field

**Irrigation** is watering crops by pipe or channel. Water is measured here as a depth in millimetres. Other conditions are held the same, and the numbers are again made up.

| Water added (mm) | Grain harvested (tonnes) |
| --- | --- |
| 0 | 1.5 |
| 100 | 3.5 |
| 200 | 4.9 |
| 350 | 5.5 |

> [!question] Finish the comparison  
> The first step is done for you: $(3.5 - 1.5) \div 100 = 0.020$ tonnes per mm, which is **2.0 tonnes per 100 mm**.
>
> 1. Find the gain per 100 mm for 100 → 200.
> 2. Find the gain per 100 mm for 200 → 350. Watch the step size.
> 3. Does this table show diminishing returns?

> [!check]- Answer & Why
>
> 1. $4.9 - 3.5 = 1.4$ tonnes over 100 mm, so **1.4 tonnes per 100 mm**.
> 2. $5.5 - 4.9 = 0.6$ tonnes over **150** mm. Then $0.6 \div 150 \times 100 =$ **0.4 tonnes per 100 mm**.
> 3. **Yes:** 2.0, then 1.4, then 0.4.
>
> Stopping at "0.6 tonnes" would overstate the last step compared with the others, because it used one and a half times as much water. Different-sized steps must be put on the same "per" basis.

#### Misconception repair: "It is still rising, so each step does as much as before"

**Rising** and **adding the same each time** are two different statements.

| What you see | What the neighbouring differences do | Shape on a plot |
| --- | --- | --- |
| Steady gains | Stay the same: +2, +2, +2 | Straight, rising line |
| Diminishing returns | Stay above zero but shrink: +2, +1.4, +0.8 | Rises, bending flatter |
| No further gain | Are zero: +0 | Flat |
| Harm from too much | Are below zero: −0.3 | Falls |

These comparisons assume equal input steps.

A second trap is to average from the start. From 0 to 160 kg, the field gained $7.6 - 3.0 = 4.6$ tonnes, or about **29 kg of grain per kg of nitrogen**. But the final step, 120 → 160, gave only **10**. The overall figure mixes the strong early steps with the weak late ones, so it cannot tell you what the *next* step will do.

### Exit Check (Production & Transfer)

> [!question] Judge the weeding claim  
> Bean plots got different total hours of hand weeding over a season. Other conditions were held the same. The numbers are made up.
>
| Weeding (hours) | Beans harvested (tonnes) |
| --- | --- |
| 0 | 0.8 |
| 5 | 1.4 |
| 10 | 1.8 |
| 20 | 2.2 |
| 30 | 2.1 |
>
> A leaflet says: "The step to 10 hours and the step to 20 hours each added 0.4 tonnes. Returns are steady, so keep weeding."
>
> 1. Test the claim using the table.
> 2. Give a possible causal reason for the pattern.
> 3. Name one thing the table cannot tell you.

> [!check]- Answer & Why  
> **1. The claim is wrong.** The two steps added the same amount but used different amounts of time.
>
| Step (hours) | Change (t) | Change per 5 hours (t) |
| --- | --- | --- |
| 0 → 5 | +0.6 | +0.60 |
| 5 → 10 | +0.4 | +0.40 |
| 10 → 20 | +0.4 | +0.20 |
| 20 → 30 | −0.1 | −0.05 |
>
> The gain per hour halved from the second step to the third. The fourth step went with a *lower* harvest.
>
> **2. A plausible reason:** early weeding removes the weeds that compete most for water, light and nutrients. Later hours find less to remove. Extra trampling might damage plants, which could explain the fall. The table does not test these explanations of the mechanism.
>
> **3. Any one of these:** the harvest at an untested amount, such as 15 hours; the exact amount where gains stop; whether a drop as small as 0.1 tonnes would repeat; whether the same pattern holds in another season or soil.

### Retention Anchors

**Core primitives**

- **Axes:** input usually runs left to right, output bottom to top.
- **Data point:** one matched pair of input and output.
- **Extra output per extra input:** change in output ÷ change in input, between neighbours.
- **Diminishing returns:** each further unit of one input adds less than the units before.

**Causal edges**

- Scarce input is the bottleneck → adding it helps a lot.
- That shortage eases → other limits matter more → the next step adds less.
- Crop uses less of what is added → the rest stays, moves or escapes somewhere.

**Boundary conditions**

- "Rising" does not mean "rising by equal amounts."
- Unequal steps must be divided by their size before you compare them.
- Other things must be held the same, or the change cannot be credited to the input.
- Gains need not shrink from the very first step, so check each step in the data.
- A curve describes the tested range. Beyond it, you are guessing.
- The curve shows what a step gives. It does not by itself say whether that step is worth taking.
