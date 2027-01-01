## Energy Density: A Fuel Pellet Against a Tonne of Coal

### Advance Organizer

The last unit showed how a source gets turned into electricity. This one asks **how much stuff you need to hold a given amount of energy**.

Here is the problem it solves. On an invented spring day, a grid has more midday solar than it can use:

| Hour | Load | Solar available | Solar used | Curtailed (thrown away) |
| --- | --- | --- | --- | --- |
| 11:00 | 20,000 MW | 11,800 MW | 11,600 MW | 200 MW |
| 12:00 | 20,000 MW | 12,500 MW | 12,000 MW | 500 MW |
| 13:00 | 20,000 MW | 12,200 MW | 11,900 MW | 300 MW |
| 19:00 | 24,000 MW | 0 MW | 0 MW | 0 MW |

Summing the hourly rectangles gives 1,000 MWh curtailed. Someone proposes: "Save it for the evening, the way a coal plant saves coal in a pile." To judge that, you need to know how big the "pile" would be.

Two refreshers:

- **Quantities (ch00.it01):** "500 MW" is a rate (power), and "900 kWh" is an amount (energy).
- **Conversion (ch02.it01):** making electricity means changing energy from one form into another.

> [!question] Entry Prediction  
> You want the same energy that one tonne (1,000 kg) of coal releases when burned. Before reading on, rank these from **least** mass to **most**, and guess the battery mass:
>
> 1. Battery modules
> 2. Fuel oil
> 3. Nuclear reactor fuel pellets
> 4. Water held 100 m uphill

> [!check]- Answer & Why  
> Pellets (about 7 g), then oil (about 560 kg), then batteries (about 45 tonnes), then water (about 25,000 tonnes). The gaps are not small percentages. Each step is a jump of many times over, because the energy is held in very different ways.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: lifting water

A **pumped storage** plant uses spare electricity to pump water uphill. Later the water falls back through a turbine and makes electricity. How much energy does the lifted water hold?

- A kilogram is a **mass** (an amount of stuff).
- **Weight** is the downward pull of gravity on that mass, measured in **newtons (N)**. On Earth, each kilogram weighs about 9.8 N.
- Lifting with a force of 1 N through 1 m takes 1 joule (J).

So the stored energy is **weight times height**. For one tonne of water raised 100 m:

| Step | Calculation | Why |
| --- | --- | --- |
| Find the weight | 1,000 kg × 9.8 N/kg = 9,800 N | Gravity pulls on every kilogram |
| Multiply by height | 9,800 N × 100 m = 980,000 J | Energy is weight times height |
| Change units | 980,000 J ÷ 3,600,000 J/kWh ≈ 0.27 kWh | 1 kWh is 3.6 million J |

A whole tonne, lifted about the height of a 30-storey building, holds about a quarter of a kilowatt-hour.

#### Representational: the same measure for every store

Two new measures let you compare stores:

- **Energy per kilogram:** energy held ÷ mass. It answers "how heavy?"
- **Energy per liter:** energy held ÷ volume. It answers "how bulky?" (A liter is a cube 10 cm on each side.)

People often call either one "energy density," so always check the unit.

These are rounded working values. A fingertip-sized nuclear fuel pellet is credited with matching a tonne of coal, and we take the pellet as 7 g. For iron-based lithium batteries, a Canadian government benchmark puts single cells near 180 Wh/kg and 380 Wh/L. A module adds casing and wiring, so we use lower values. [world-nuclear](https://www.world-nuclear.org/nuclear-essentials/how-is-uranium-made-into-nuclear-fuel.aspx)[publications](https://publications.gc.ca/collections/collection_2026/rncan-nrcan/M4-273-2025-eng.pdf)

| Store | kWh per kg | kWh per liter | **Mass** for 6,700 kWh | **Volume** for 6,700 kWh |
| --- | --- | --- | --- | --- |
| Reactor fuel pellet | 950,000 | 10,000,000 | 7 g | under 1 milliliter |
| Natural gas (not compressed) | 14 | 0.01 | 480 kg | 670,000 L |
| Fuel oil | 12 | 10 | 560 kg | 670 L |
| Coal (in a heap) | 6.7 | 5.7 | 1,000 kg | 1,200 L |
| Battery modules (iron-based) | 0.15 | 0.25 | 45 tonnes | 27,000 L |
| Water raised 100 m | 0.00027 | 0.00027 | 25,000 tonnes | 25,000,000 L |

**Read the fine print.** Fuel figures are the energy released as heat, *before* it is turned into electricity, and only part of it comes out as electricity. The battery figure is electricity. The water figure is the energy of the fall, before the turbine takes its share. The comparison therefore flatters fuels somewhat, but not nearly enough to close the larger gaps.

In the picture below, find the **uranium fuel pellet**, the **one tonne of coal**, the **fuel oil drums**, the **battery modules** and the **water raised 100 m**.

<!-- tapestry-visual:start id=ch02.it02.v1 -->
![Side-by-side size comparison: a tiny fuel pellet shown magnified, a small coal heap, a few oil drums, a room-sized stack of battery modules, and a water block as tall as a multi-storey building, with a person for scale.](Attachments/ch02_it02_v1.jpg)
*Roughly equal energy, very unequal bulk (fuels counted as heat released, before conversion to electricity; pellet magnified).*
<!-- tapestry-visual:end id=ch02.it02.v1 -->

#### Abstract: the rule

For any store:

$$
\text{mass needed (kg)} = \frac{\text{energy wanted (kWh)}}{\text{energy per kilogram (kWh/kg)}}
$$

For raised water, or any raised weight, on Earth:

$$
\text{energy (J)} = \text{mass (kg)} \times 9.8 \times \text{height (m)}
$$

The 9.8 carries the unit N/kg. To find volume instead of mass, divide by energy per liter.

#### Worked example: a hillside reservoir

A reservoir releases 500,000 tonnes of water down a 200 m drop. How long could that energy supply 500 MW?

1. **Put mass in kilograms**, because the rule needs it: 500,000 t = 500,000,000 kg.
2. **Weight times height:** 500,000,000 × 9.8 × 200 = 980,000,000,000 J.
3. **Change to grid units:** divide by 3,600,000 to get about 272,000 kWh, which is 272 MWh.
4. **Divide energy by power** to get time: 272 MWh ÷ 500 MW ≈ 0.54 hours, about 33 minutes.

Half a million tonnes of water runs one large plant's worth of output for about half an hour, even before losses.

#### Faded example: your turn

A proposal would store 600 MWh by raising water **300 m**. Step 1 is done for you: one tonne holds 1,000 × 9.8 × 300 = 2,940,000 J ≈ 0.82 kWh.

> [!question] Steps 2 to 4  
> 2. How many tonnes of water are needed?  
> 3. How many tonnes of battery modules (0.15 kWh/kg) would hold the same 600 MWh?  
> 4. How many times heavier is the water?

> [!check]- Answer & Why  
> 2. 600,000 kWh ÷ 0.82 kWh per tonne ≈ **730,000 tonnes**. Dividing the energy wanted by the energy each tonne holds counts the tonnes.  
> 3. 600,000 kWh ÷ 0.15 kWh/kg = 4,000,000 kg = **4,000 tonnes**.  
> 4. 730,000 ÷ 4,000 ≈ **180 times**. Tripling the height from 100 m tripled the energy per tonne, yet water is still far heavier than batteries.

---

### First-Principles Mechanism & Misconceptions

#### Why the gaps are so large

| Store | Where the energy is | Consequence |
| --- | --- | --- |
| Raised water | Gravity pulling on the water's weight | A gentle pull, so very little energy per kilogram |
| Coal, oil, gas, battery | Rearranging the outer parts of atoms (chemical change) | Far more per kilogram than lifting |
| Reactor fuel | Splitting the tiny cores of uranium atoms (nuclear change) | Per kilogram of pellet, over 100,000 times coal |

Why does a battery trail fuel when both are chemical? Part of the answer is **what you have to carry**. Burning fuel takes oxygen from the surrounding air, which is not counted in the fuel's mass. A battery carries all of its reacting ingredients, plus their packaging, inside its own case.

**Where the rules stop:**

- Coal varies by grade, and battery values vary by chemistry and packaging.
- The raised-water rule gives the energy of the fall, not the electricity delivered.
- The pellet figure counts only the finished pellet, not the rock mined to make it.

#### Misconception 1: "Batteries are close to liquid fuels per kilogram"

> [!question] Predict  
> Suppose only **one third** of fuel oil's energy comes out as electricity. How many kilograms of battery modules match 1 kg of oil?

> [!check]- Answer & Why  
> **Refute:** 12 kWh × 1/3 = 4 kWh of electricity, and 4 ÷ 0.15 ≈ **27 kg** of battery. Even with a large handicap on the oil, the battery is many times heavier.
>
> **Repair:** Lighter nickel-based cells, which can exceed 300 Wh/kg, narrow the gap but do not close it. Batteries earn their place in other ways: they take in electricity and give it back directly. On a grid, where the battery sits still, weight matters much less than it does in an aircraft. [publications](https://publications.gc.ca/collections/collection_2026/rncan-nrcan/M4-273-2025-eng.pdf)

#### Misconception 2: "Electricity can be stored like fuel"

A coal pile is a **stock** of the fuel itself. Grid electricity is a **flow**. To keep it, you convert it into something else, then convert it back, and you lose some each way.

```mermaid
flowchart LR
    A["Surplus solar electricity (a flow)"] --> B["Charger or pump converts it"]
    B --> C[("Stock: charged battery or raised water")]
    C --> D["Battery discharge or turbine converts it back"]
    D --> E["Evening electricity (less than went in)"]
    B -.-> L["Some energy lost"]
    D -.-> M["Some energy lost"]
```

Return to the 1,000 MWh of curtailed solar. Ignoring losses, holding it takes:

- **Batteries:** 1,000,000 kWh ÷ 0.15 ≈ 6,700 tonnes of modules.
- **Water at 100 m:** 1,000,000 kWh ÷ 0.27 ≈ 3.7 million tonnes, like a lake 1 km square and about 3.7 m deep.

Neither is impossible. Both are equipment that someone has to build and pay for.

#### Misconception 3: "The densest source is automatically the cheapest"

> [!question] Predict  
> Two invented plants each produce 7,000,000 MWh a year. A utility's rate case lists these costs. Which is cheaper per MWh?
>
|  | Yearly payment that repays construction | Fuel cost per MWh |
| --- | --- | --- |
| Pellet-fuelled plant | $600 million | $10 |
| Gas-fuelled plant | $150 million | $40 |

> [!check]- Answer & Why  
> **Refute:**
>
> - Pellet plant: $600M + (7M × $10 = $70M) = $670M, or about **$96/MWh**.
> - Gas plant: $150M + (7M × $40 = $280M) = $430M, or about **$61/MWh**.
>
> **Repair:** Density tells you how much fuel must be moved and held. It says nothing by itself about the **fixed cost** of the plant around that fuel. With much dearer gas the order could flip, so you have to run the numbers. Even this cost per MWh is not the whole system cost: it leaves out when the energy arrives and what wires or storage are needed.

---

### Contrasting Cases

| Case | Heavy or light? | Bulky or compact? | What it means |
| --- | --- | --- | --- |
| **Coal pile** | Moderate | Compact | Weeks of fuel can sit beside the plant |
| **Natural gas** | Very light for its energy | Extremely bulky uncompressed | Usually arrives by pipeline as it is used |
| **Raised water** | Extremely heavy | Extremely bulky | Needs suitable hills and large reservoirs |

Gas is the case to study. It beats coal per kilogram, yet it needs over 500 times more space per unit of energy. "Dense" has no clear meaning until you say **per what**.

**A blackout where delivery mattered.** In the February 2021 Texas and south-central US freeze, many gas plants turned out to lack backup fuel on site. The official federal review attributed 31.4% of unplanned generator outages and shortfalls to fuel problems, and a larger 44.2% to freezing. Gas supply made up 87% of the fuel share. So low energy per liter did not *cause* the blackout. It is one reason gas plants depend on a supply chain that can fail, and fuel stored on site does not protect equipment that freezes. [spglobal +2](https://www.spglobal.com/market-intelligence/en/news-insights/articles/2021/4/texas-power-plants-buckled-under-cold-weather-in-february-storm-report-shows-63537104)

**Non-example.** "Our 100 MW battery weighs 1,500 tonnes, so it has 100 MW ÷ 1,500 t of energy density." This is wrong. MW is power, a rate. Energy per kilogram needs an amount, in MWh or kWh. The claim never says how long the battery can deliver 100 MW, so it cannot be judged yet.

---

### Exit Check (Unassisted Production)

Try each one without looking back.

> [!question] 1. Mechanism recall  
> Explain how to get the energy of raised water from its mass and height. Why is the result so small per kilogram?

> [!check]- Answer & Why  
> Multiply mass by 9.8 N/kg to get weight, then multiply by height to get joules. It is small because gravity's pull on each kilogram is gentle compared with the forces at work in chemical or nuclear change. Only more mass or more height increases it.

> [!question] 2. Discrimination  
> A supplier says: "Our fuel is light for its energy, so your storage tanks can be small." What is the flaw? Name a fuel that shows it.

> [!check]- Answer & Why  
> "Light for its energy" is energy per **kilogram**. Tank size depends on energy per **liter**. Uncompressed natural gas is high in the first and very low in the second.

> [!question] 3. Novel transfer  
> A brochure says: "Lifting one 30-tonne block 100 m stores a household's monthly 900 kWh." Test the claim.

> [!check]- Answer & Why  
> Energy = 30,000 × 9.8 × 100 = 29,400,000 J ≈ **8.2 kWh**. The claim is too high by about 110 times, so roughly 110 such blocks would be needed, even before losses. Weight times height is enough to reject it.

> [!question] 4. Spiral link to ch00.it01  
> A proposal promises to supply 500 MW for 4 hours from battery modules. How much energy is that, and what mass of modules (0.15 kWh/kg) does it need at minimum?

> [!check]- Answer & Why  
> Energy = 500 MW × 4 h = **2,000 MWh** = 2,000,000 kWh. Mass = 2,000,000 ÷ 0.15 ≈ 13,300,000 kg, or about **13,300 tonnes**. You must turn power into energy first, because energy per kilogram applies only to amounts. It is a minimum because losses and unused reserve would add modules.

> [!question] 5. Judgment  
> "Fuel pellets hold far more energy per kilogram than gas, so nuclear power must give customers lower bills." What is missing?

> [!check]- Answer & Why  
> Bills depend on costs, including the yearly payment for building the plant as well as fuel. Energy per kilogram describes the fuel only. You would need the fixed and variable costs and the yearly energy produced.

---

### Retention Anchors

**Primitives**

- Energy per kilogram answers "how heavy?"
- Energy per liter answers "how bulky?"
- Raised-water energy (J) = mass (kg) × 9.8 × height (m).

**Causal edges**

- Higher energy per kilogram → less mass for the same energy.
- More height or more water → more stored energy.
- Low energy per liter → large tanks, or reliance on continuous delivery.
- Storing grid electricity → convert, hold, convert back → some loss.

**Ladder by mass for equal energy:** pellet ≪ gas < oil < coal ≪ battery ≪ raised water.

**Refuted**

- Batteries do **not** come close to liquid fuels per kilogram.
- Electricity is **not** piled up like coal.
- The densest source is **not** automatically the cheapest.
