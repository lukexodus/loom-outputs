## Tonnes of Carbon, Tonnes of CO2, Parts per Million

### Advance Organizer

**Goal.** Given an emissions figure, convert it correctly among three units and catch any claim that mixes them.

- **GtC:** gigatonnes of *carbon*, counting only the mass of the carbon atoms.
- **GtCO2:** gigatonnes of *carbon dioxide*, counting the whole molecule.
- **ppm:** parts per million, a measure of how much CO2 is in the air.

**What you bring**

- **Carbon statement:** it tracks what entered the air, land and ocean stores, and how much stayed in the air.
- **Big numbers:** 1 gigatonne (Gt) is $10^9$ (a billion) tonnes.
- **Atoms don't vanish:** reactions rearrange atoms without creating or destroying them.

**When to use this.** Use it whenever a report, offset claim or projection puts "tonnes" or "ppm" next to carbon.

> [!question] Entry Prediction  
> An environmental impact assessment (a report on a project's expected environmental effects) says:
>
> *"Clearing 500 hectares of forest holding 120 tonnes of carbon per hectare will release 60,000 tonnes of CO2."*
>
> Assume all that carbon ends up as CO2 through burning or rotting. Is 60,000 about right, too high, or too low? Commit to an answer before reading on.

> [!check]- Answer & Why  
> **Too low, by a factor of nearly four.** The multiplication $500 \times 120 = 60{,}000$ is correct, but it gives tonnes of **carbon**. Each carbon atom joins two oxygen atoms from the air, so the CO2 weighs about 220,000 tonnes. The arithmetic was right and the label was wrong.

### Conceptual Why + Worked Example

#### Why one tonne of carbon becomes 3.67 tonnes of CO2

When wood burns, its carbon atoms do not vanish. Each one combines with two oxygen atoms from the air. The **number of carbon atoms stays the same**, while the **mass grows** because oxygen has joined.

Atoms are compared using **atomic mass**, a relative weight on a shared scale. Carbon is about 12 and oxygen about 16.

$$
\text{CO}_2 = 12 + 16 + 16 = 44
$$

So every 12 units of carbon become 44 units of CO2:

$$
\frac{44\ \text{t CO}_2}{12\ \text{t C}} \approx 3.67
$$

<!-- tapestry-visual:start id=ch03.it02.v1 -->
![A balance scale with a lone carbon atom on the raised pan and a carbon dioxide molecule on the lower, heavier pan.](Attachments/ch03_it02_v1.webp)
*One carbon atom on each side, but the CO2 side is heavier because of the oxygen.*
<!-- tapestry-visual:end id=ch03.it02.v1 -->

In the picture, the **same carbon atom** sits on both sides, and the **added oxygen: 32** accounts for the whole difference between **carbon alone: 12** and the **CO2 molecule: 44**. This is only a model: real atoms cannot be weighed on a pan balance, and the drawn sizes and colours are conventions.

A tonne of carbon and a tonne of CO2 are therefore **not** the same thing. One tonne of CO2 contains only $12/44 \approx 0.27$ tonnes of carbon.

#### What ppm counts

**ppm** means the number of CO2 molecules in every million molecules of dry air (air with the water vapour left out, because it varies a lot). It is a count of molecules, not a share of the mass.

The global average for 2025 was 425.6 ppm, compared with around 278 ppm in 1750. As a percentage, 425.6 ppm is about 0.043%. [essd.copernicus.org](https://essd.copernicus.org/preprints/essd-2026-895/)

#### "Surely 0.043% is too little to matter?"

A small share can still be a large amount in the path of escaping heat.

- A sugar-cube volume of air at sea level holds roughly $10^{16}$ CO2 molecules, or ten million billion.
- If all the CO2 above you were gathered into a pure layer at surface pressure, it would be roughly 3.5 metres thick. Outgoing infrared (heat) radiation has to get through that amount of absorbing gas.
- Nitrogen, oxygen and argon make up almost all of dry air, but they absorb very little of that outgoing radiation. Their large share does not dilute what CO2 does.

What matters is how strongly a gas absorbs and how much of it the radiation meets. Its percentage alone tells you neither.

#### From ppm to gigatonnes by counting molecules

We can find the mass of carbon behind 1 ppm by counting. Three measured values go in:

- The atmosphere weighs about $5.14 \times 10^{18}$ kg.
- An average air molecule has a relative mass of about 29.
- One unit on the atomic mass scale is $1.66 \times 10^{-27}$ kg.

| Step | Calculation | Why |
| --- | --- | --- |
| Mass of one air molecule | $29 \times 1.66\times10^{-27} = 4.81\times10^{-26}$ kg | Turns relative mass into kilograms |
| Molecules in the atmosphere | $\dfrac{5.14\times10^{18}}{4.81\times10^{-26}} = 1.07\times10^{44}$ | Total mass ÷ mass of each |
| CO2 molecules in 1 ppm | $1.07\times10^{44} \times 10^{-6} = 1.07\times10^{38}$ | One in every million |
| Carbon mass in them | $1.07\times10^{38} \times (12 \times 1.66\times10^{-27}) = 2.13\times10^{12}$ kg | One carbon atom per molecule |

Since $1\ \text{Gt} = 10^{12}$ kg, **1 ppm ≈ 2.13 GtC**. Published accounts use the slightly more precise 2.124.

In CO2 terms, $2.124 \times 44/12 \approx 7.8$, so **1 ppm ≈ 7.8 GtCO2**.

```mermaid
flowchart LR
    CO2["GtCO2<br/>whole molecules"]
    C["GtC<br/>carbon atoms only"]
    PPM["ppm<br/>molecule count in air"]
    CO2 -->|"× 12/44"| C
    C -->|"× 44/12"| CO2
    C -->|"÷ 2.124"| PPM
    PPM -->|"× 2.124"| C
```

#### The procedure

1. **Tag** every number: C, CO2 or ppm, and whether it is a total or a rate (per year).
2. **Target** one common unit.
3. **Convert**, writing the units so that they cancel.
4. **Check** direction: for the same material, the CO2 figure must be larger than the C figure.
5. **Judge** what the claim can and cannot support.

#### Worked example: audit a headline

*"In 2025 humans emitted 42.8 billion tonnes of carbon, and CO2 in the air rose by 2.06 ppm."*

The data: the Global Carbon Budget 2026, a yearly scientific accounting, puts human CO2 emissions for 2025 at 11.7 ± 0.9 GtC per year, which is 42.8 GtCO2. [essd.copernicus.org](https://essd.copernicus.org/preprints/essd-2026-895/)

**1. Tag.** The 42.8 is labelled "carbon", and the 2.06 is ppm. Both cover one year.  
*Why:* a conversion is only as good as its starting label.

**2. Target.** Use GtC.  
*Why:* it links directly to both of the other units.

**3. Convert the emissions.** The source shows that 42.8 is really GtCO2:

$$
42.8\ \text{GtCO}_2 \times \frac{12\ \text{GtC}}{44\ \text{GtCO}_2} = 11.7\ \text{GtC}
$$

*Why:* this strips off the oxygen and leaves the carbon.

**4. Convert the rise.**

$$
2.06\ \text{ppm} \times \frac{2.124\ \text{GtC}}{1\ \text{ppm}} = 4.4\ \text{GtC}
$$

*Why:* now both figures count the same thing. The result matches the reported atmospheric growth of 4.4 GtC for 2025. [essd.copernicus.org](https://essd.copernicus.org/preprints/essd-2026-895/)

**5. Judge.** The headline mislabels CO2 as carbon, overstating the carbon 3.67-fold. The corrected statement is: *11.7 GtC (42.8 GtCO2) was emitted, and the air gained 4.4 GtC (about 16 GtCO2).* The gain is less than half the emissions. That gap is not a units error, and the next unit follows where the rest went.

### Faded Example

A **carbon offset** is a payment to a project elsewhere that is claimed to cancel out the buyer's emissions. This invented press release says:

*"We emitted 15,000 tonnes and bought storage of 18,000 tonnes in a forest. We are more than covered."*

The fine print shows that the company's figure is in **tonnes of carbon** and the project's is in **tonnes of CO2**.

> [!question] Fill in steps 3 to 5
>
> 1. **Tag:** emissions = 15,000 tC; storage = 18,000 tCO2.
> 2. **Target:** tonnes of CO2.
> 3. **Convert:** emissions = ______
> 4. **Check and compare:** storage is ______ % of emissions.
> 5. **Judge:** ______

> [!check]- Answer & Why  
> **3.** $15{,}000\ \text{tC} \times 44/12 = 55{,}000\ \text{tCO}_2$. The company's figure had to grow, because CO2 includes oxygen.
>
> **4.** $18{,}000 / 55{,}000 \approx 33\%$. About 37,000 tCO2 is left uncovered.
>
> **5.** The claim is false. It compared two bare "tonnes" that measure different things.
>
> Even a matching figure would not guarantee that the air ends up with less CO2. If the forest later burns, its carbon atoms do not vanish; they largely return to the air as CO2. Matching units is the first test an offset must pass, not the last.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| A label says only "tonnes" or "carbon emissions" | "Carbon" is often used loosely to mean CO2 | Find the source's unit. If you cannot, report that the claim is ambiguous |
| A label says **CO2e** | It folds other gases into one figure by a weighting not yet covered | Do not treat it as pure CO2 or apply 12/44 to get "carbon" |
| The carbon is not becoming CO2 | Carbon still in timber is not yet CO2; methane (CH4) has a ratio of 16/12, not 44/12 | Check which molecule actually exists |
| Emissions are converted to ppm | The result assumes that every molecule stays in the air | Call it **ppm-equivalent**, not the observed rise |
| ppm is multiplied by the atmosphere's mass | ppm counts molecules, and CO2 molecules are heavier than the average air molecule | Use 2.124 GtC per ppm |
| One station's monthly reading is converted | Seasonal plant growth and decay swing readings by several ppm | Compare global annual averages |

The last row echoes weather versus climate: one short, local reading is not the long-run global pattern.

To see the mass trap, take $425.6 \times 10^{-6} \times 5.14\times10^{18}$ kg, which gives about 2,200 Gt. The correct amounts are about 900 GtC or 3,300 GtCO2, so the shortcut matches neither.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: a land-use study  
> An invented study says: *"Draining 40,000 hectares of peatland (waterlogged, carbon-rich soil) releases 8 tonnes of carbon per hectare per year. Over 25 years this is 8 million tonnes of CO2, equal to 3.8 ppm."*
>
> Find every error and give corrected figures.

> [!check]- Answer & Why  
> **Total:** $40{,}000\ \text{ha} \times 8\ \text{tC/ha/yr} \times 25\ \text{yr} = 8{,}000{,}000\ \text{tC}$. Hectares and years cancel, leaving tonnes of **carbon**.
>
> **Error 1:** the 8 million is carbon, not CO2. In CO2 it is $8 \times 44/12 \approx 29$ million tonnes.
>
> **Error 2:** 8 million tonnes of carbon is 0.008 GtC, so the ppm-equivalent is $0.008 / 2.124 \approx 0.0038$ ppm. The study is 1,000 times too high, the gap between millions and billions.
>
> **Judgement:** the CO2 figure understates the release while the ppm figure hugely overstates it. Errors do not have to point the same way. The 0.0038 ppm also assumes that all the CO2 stays in the air. Its small size alone does not show that the drainage is unimportant.

> [!question] Transfer: a projection meets a blog post  
> A projection has CO2 reaching 550 ppm. A blogger replies: *"Going from 425.6 to 550 adds only 0.012% to the air, about 124 gigatonnes. Trivial."*
>
> Assess the percentage, the mass and the word "trivial".

> [!check]- Answer & Why  
> **Percentage:** correct. The rise is $550 - 425.6 = 124.4$ ppm, or about 0.012% of air molecules.
>
> **Mass:** wrong. The blogger read ppm as gigatonnes. The extra stock in the air is $124.4 \times 2.124 \approx 264$ GtC, or about 969 GtCO2.
>
> **"Trivial":** unsupported. Compared with the 1750 level of about 278 ppm, 550 ppm is close to one full doubling. Each doubling adds a substantial radiative forcing (an extra push on Earth's energy balance), which a small percentage of air does not reveal.
>
> **Limit:** 969 GtCO2 is the extra amount *present in the air*. It is not the amount that would have to be emitted to get there.

### Retention Anchors

**Decision triggers**

- You see "tonnes": ask, **"Tonnes of what?"**
- You see ppm beside gigatonnes: convert through GtC.
- You see "per year": keep rates separate from totals.

**Invariants**

| Relation | Value |
| --- | --- |
| CO2 mass ÷ its carbon mass | 44/12 ≈ 3.67 |
| 1 ppm in carbon | ≈ 2.124 GtC |
| 1 ppm in CO2 | ≈ 7.8 GtCO2 |

**Error traps**

- **Same atoms, different mass:** the CO2 figure is always the bigger one.
- **Count, not weight:** ppm is a share of molecules.
- **Small share, large amount:** a few hundred ppm is hundreds of gigatonnes of carbon.
- **Correct units, open question:** a clean conversion does not show that a claim's measurements or promises are true.
