## Naming the Levels: The Energy Pyramid

### Advance Organizer

**Position:** Chapter 5, Trophic Cascades and Ecological Interventions. The otter–urchin–kelp unit showed *which way* a change travels along a food chain. This unit computes *how much energy* each step of the chain has to live on.

**Problem solved:** You will be able to test whether an area can feed the animals that a plan says it will hold.

| Prerequisite | One-line refresher |
| --- | --- |
| Otters, urchins, kelp | Removing otters let urchins increase and kelp decline, an indirect effect called a trophic cascade, and otter recovery reversed it where it occurred. |
| Big numbers and percent | 10% means multiply by 0.10, and $10^7$ is ten million. |
| Joules and watts | The joule (J) measures energy, 1 kJ is 1,000 J, and 1 watt is 1 J per second. |
| Atoms don't vanish | Atoms are rearranged into new molecules but are not destroyed by eating or burning. |

> [!question] Entry Prediction  
> In one year, the kelp on 1 m² of seafloor stores 20,000 kJ in new tissue. Urchins eat kelp, and otters eat urchins. How much energy ends up as new **otter** tissue from that square metre?
>
> A) 20,000 kJ B) 2,000 kJ C) 200 kJ D) less than 200 kJ
>
> Commit to one answer and write down your reason.

> [!check]- Answer & Why  
> **D** is the best answer for a realistic chain. The worked example below gets about 40 kJ using illustrative values. Energy is lost from the chain at *each* step. Answer C assumes each step passes on exactly 10%, which is only a rough rule of thumb, and warm-blooded animals such as otters often fall far below it.

### Concrete-to-Abstract Model

#### Concrete: one square metre of kelp forest

Kelp is a **producer**: it builds its own food using sunlight, carbon dioxide and water (a process called photosynthesis). Follow the 20,000 kJ it stores in new tissue in one year. All numbers are rounded, illustrative values.

| What happens to the kelp's energy | kJ per m² per year |
| --- | --- |
| Never eaten by urchins (breaks off, dies, drifts away) | 12,000 |
| Eaten but not digested, leaves as waste | 3,000 |
| Digested, then used to stay alive, released as heat | 3,000 |
| Built into **new urchin tissue** | 2,000 |
| **Total (closure check)** | **20,000** |

Only the last line is food that an otter could ever get from an urchin. For simplicity, urchins stand in for every animal that eats this kelp.

#### Representational: where the energy goes

```mermaid
flowchart BT
    S["Sunlight"] --> P["Level 1: kelp<br/>20,000"]
    P -->|"10% passes up"| U["Level 2: urchins<br/>2,000"]
    U -->|"2% passes up"| O["Level 3: otters<br/>40"]
    P --> X1["Uneaten, waste, heat<br/>18,000"]
    U --> X2["Uneaten, waste, heat<br/>1,960"]
```

*Units: kJ stored in new tissue per m² per year.*

#### Abstract: three new names

| Term | Meaning | In the kelp forest |
| --- | --- | --- |
| **Trophic level** | A feeding step, counted from the producers ("trophic" means feeding) | Kelp = 1, urchins = 2, otters = 3 |
| **Transfer efficiency** $e$ | The share of one level's new-tissue energy that becomes new tissue at the next level | $2{,}000 / 20{,}000 = 10\%$ |
| **Energy pyramid** | The energy at each level, stacked, found by multiplying by an efficiency again and again | 20,000 → 2,000 → 40 |

$$
e = \frac{E_{\text{next level}}}{E_{\text{this level}}} \qquad E_n = E_1 \times e_1 \times e_2 \times \dots \times e_{n-1}
$$

Here $E_n$ is the energy stored in new tissue at level $n$, per m² per year. It is a **rate** (amount per time) per area, not the mass of living things present at one moment.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 230" width="100%" role="img" aria-label="Energy pyramid drawn to scale: the kelp bar is very wide, the urchin bar is one tenth as wide, and the otter bar is a thin sliver">  
 <title>Energy pyramid, drawn to scale (svg_diagram)</title>  
 <text x="350" y="20" text-anchor="middle" font-size="15" fill="currentColor">Energy pyramid, widths to scale (svg_diagram)</text>  
 <text x="350" y="50" text-anchor="middle" font-size="13" fill="currentColor">Level 3, otters: 40</text>  
 <rect x="349.4" y="58" width="1.2" height="30" fill="`#c0564b`" />  
 <text x="350" y="108" text-anchor="middle" font-size="13" fill="currentColor">Level 2, urchins: 2,000</text>  
 <rect x="320" y="116" width="60" height="30" fill="`#8e5bb5`" />  
 <text x="350" y="166" text-anchor="middle" font-size="13" fill="currentColor">Level 1, kelp: 20,000 kJ per m² per year</text>  
 <rect x="50" y="174" width="600" height="30" fill="`#3f8f5a`" />  
</svg>

**Invariant:** At every level, energy in equals energy passed up plus energy that goes elsewhere. Since some always goes elsewhere, $e$ is less than 100%, so in a chain fed only from inside its boundary, each higher level gets **less energy per year** than the one below.

**Link to watts.** A year is about $3.15 \times 10^7$ s, so the kelp's 20,000 kJ per m² per year is

$$
\frac{2.0 \times 10^7\ \text{J/m}^2}{3.15 \times 10^7\ \text{s}} \approx 0.63\ \text{W/m}^2
$$

Sunlight reaching Earth's surface averages roughly 185 W/m². The base of the pyramid therefore holds well under 1% of the incoming light.

**Direction check.** Energy moves *up* the chain, from kelp to otters. A cascade's effects can travel *down* it, from otters to kelp. These are two different arrows.

### Worked → Faded Practice + Misconception Repair

#### Worked example: why are top predators scarce?

**Problem.** An otter needs about 15,000 kJ of food per day (an illustrative value, roughly 175 W). What is the smallest area that could feed it? How much area would a hunter of otters with the *same appetite* need?

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Level 2 energy | $20{,}000 \times 0.10 = 2{,}000$ | The otter eats urchins, so its food supply is level 2. |
| 2. Level 3 energy | $2{,}000 \times 0.02 = 40$ | A warm-blooded otter spends most of its food staying warm and active, so little becomes tissue. |
| 3. Otter's yearly need | $15{,}000 \times 365 \approx 5.5 \times 10^6$ kJ | The supply is per year, so the need must be per year too. |
| 4. Otter's minimum area | $5.5 \times 10^6 / 2{,}000 \approx 2{,}700\ \text{m}^2$ | kJ per year ÷ kJ per m² per year leaves m². |
| 5. Otter hunter's minimum area | $5.5 \times 10^6 / 40 \approx 137{,}000\ \text{m}^2$ | The same need is now drawn from level 3. |

**Result.** One level higher, the same appetite needs **50 times more area** ($1 / 0.02 = 50$). Less energy per square metre means fewer animals per square kilometre.

Both areas are floors. They assume the hunter eats *all* of its prey's new tissue, which real hunters do not, so real animals need more room.

The repeated multiplication is also a short loop:

```python
energy = 20000                      # level 1, kJ per m² per year
for efficiency in [0.10, 0.02]:
    energy = energy * efficiency    # move up one level
    print(energy)                   # 2000.0, then 40.0
```

#### Faded practice: finish the pyramid

A lake has this chain (illustrative values, kJ per m² per year):

| Level | Organisms | Efficiency into this level | Energy |
| --- | --- | --- | --- |
| 1 | Algae | none | 12,000 |
| 2 | Tiny grazing animals | 15% | $12{,}000 \times 0.15 = 1{,}800$ |
| 3 | Small fish | 10% | ? |
| 4 | Large fish | 8% | ? |

> [!question] Complete the chain
>
> 1. Find the energy at levels 3 and 4.
> 2. What percent of the algae's energy reaches level 4?
> 3. A large fish needs 5,000 kJ of food per day. Find its minimum feeding area.

> [!check]- Answer & Why
>
> 1. Level 3 is $1{,}800 \times 0.10 = 180$. Level 4 is $180 \times 0.08 = 14.4$. Each step multiplies the result of the step before, not the original 12,000.
> 2. $14.4 / 12{,}000 = 0.0012 = 0.12\%$.
> 3. The yearly need is $5{,}000 \times 365 = 1{,}825{,}000$ kJ. The fish eats **level 3**, so the area is $1{,}825{,}000 / 180 \approx 10{,}100\ \text{m}^2$, about 1 hectare. Dividing by 14.4 would be wrong, because 14.4 is the large fishes' own new tissue, not their food.

#### Misconception repair 1: "Energy recycles, just like matter"

Trace one carbon atom and one joule.

|  | Path | Can kelp use it again? |
| --- | --- | --- |
| Carbon atom | CO₂ → kelp → urchin → CO₂ → kelp | **Yes.** The atom is unchanged and can be built into sugar again. |
| Joule | Sunlight → kelp → urchin → heat → infrared radiation that eventually leaves for space | **No.** Kelp cannot power photosynthesis with that heat. |

Energy is conserved, but it moves through the food web (the network of who eats whom) **one way**. Uneaten tissue and waste feed other organisms, which also release that energy as heat. Some can be stored for a very long time, but storage is not a loop back to sunlight. Switch off the Sun and the atoms remain, while the pyramid runs out of fuel.

#### Misconception repair 2: "Exactly 10% passes up every time"

"10%" is a rough average for quick estimates, not a law of nature. Measured efficiencies range from a few percent or lower to more than 20%, depending on the organisms and the conditions. Small errors compound:

| Efficiency at each of 3 steps | Share of level 1 reaching level 4 |
| --- | --- |
| 5% | 0.0125% |
| 10% | 0.1% |
| 20% | 0.8% |

The 5% and 20% cases differ by a factor of **64**. In the kelp example, assuming 10% twice gives otters 200 kJ instead of 40, a fivefold overestimate. Always ask which efficiency was measured, and for which link.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A classmate says: "Energy cycles through a food web like carbon does. Given enough time, top predators could become as common as their prey." Correct this in two or three sentences.

> [!check]- Answer & Why  
> Carbon atoms can be reused, but energy used to stay alive leaves as heat and cannot power producers again. Each level therefore receives only a fraction of the energy of the level below, *every year*. Waiting longer does not help, because the limit is on the yearly flow, so a top predator needing similar or more food than its prey must be spread over more area.

> [!question] 2. Test a new plan  
> A brochure says a 10 km² grassland reserve can support **150** big cats.
>
> - Grass stores 8,000 kJ per m² per year in new tissue.
> - Grass-to-grazer transfer efficiency is 5%.
> - Cats can catch at most one tenth of the grazers' new tissue.
> - One cat needs 40,000 kJ of food per day.
>
> Calculate the maximum number of cats. Give a verdict (supported, overstated or unverifiable) and name one piece of evidence to request.

> [!check]- Answer & Why
>
| Step | Result |
| --- | --- |
| Grazer new tissue: $8{,}000 \times 0.05$ | 400 kJ/m²/yr |
| Catchable food: $400 \times 0.10$ | 40 kJ/m²/yr |
| Reserve area: $10\ \text{km}^2$ | $1.0 \times 10^7\ \text{m}^2$ |
| Food per year: $40 \times 10^7$ | $4.0 \times 10^8$ kJ |
| One cat per year: $40{,}000 \times 365$ | $1.46 \times 10^7$ kJ |
| Ceiling: $4.0 \times 10^8 / 1.46 \times 10^7$ | **about 27 cats** |
>
> **Verdict: overstated.** The claim is about 5.5 times the ceiling. Feeding 150 cats would require catching about 55% of all grazer new tissue, far above the stated one tenth.
>
> **Evidence to request:** measured grazer production and the share that cats actually catch on this site, or proof that the cats get substantial food from outside the reserve. A claim *below* 27 would not automatically be proven either, since water, space and human hunting can also limit cat numbers.

### Retention Anchors

**Core primitives**

- **Trophic level:** feeding step, with producers at level 1.
- **Transfer efficiency:** $e = E_{n+1} / E_n$.
- **Energy pyramid:** $E_n = E_1 \times e_1 \times \dots \times e_{n-1}$.
- **Minimum area per animal:** yearly food need ÷ yearly food energy per m² from the level below.

**Causal edges**

- Uneaten tissue, waste and heat → less energy reaches the next level.
- Less energy per m² → more area per animal → fewer top predators.
- Atoms can cycle; energy passes through and leaves as heat.

**Boundary conditions**

| Situation | What to remember |
| --- | --- |
| Living mass measured at one moment | The mass pyramid can be upside down. Algae holding 10 g/m² but replaced every 5 days produce 730 g/m² a year. Grazers holding 20 g/m² but replaced every 200 days produce only about 37 g/m². The **stock** is inverted; the **flow** is not. |
| Food crosses the boundary | Drifting kelp or hunting outside a reserve can support more animals than local production allows. |
| An animal eats at several levels | Account for each food source separately. |
| Stored tissue is being eaten down | A level can be fed beyond yearly production for a while, but the stock below it shrinks. |
| Using "10%" | Treat it as a first estimate and test how the answer changes with higher and lower values. |
