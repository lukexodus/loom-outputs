## Four exits: how nitrogen escapes a field

### Advance Organizer

Between late 2020 and spring 2022, the world price of urea, the most widely used nitrogen fertiliser, more than tripled. Every kilogram that drifted or washed off a field became far more expensive to lose.

Your field nitrogen ledger (ch03.it05) compares nitrogen put in with nitrogen taken out in the harvest. The difference, the **surplus**, either stays in the soil or leaves by another route. This unit names the four main routes and shows how to predict which one takes the most.

From your daily water ledger (ch02.it04): rain and irrigation come in, while crop water use, **runoff** (water flowing off over the surface) and **deep drainage** (water sinking below the roots) go out. Water carries much of the nitrogen story.

> [!question] Entry Prediction  
> Which exit takes the most nitrogen in each case, and who gets hurt?
>
> - **Field A:** flat, sandy soil. Nitrate fertiliser is spread, then 70 mm of rain falls overnight.
> - **Field B:** urea is left lying on damp soil, followed by a week of hot, windy, dry weather.

> [!check]- Answer & Why  
> **A: down, toward groundwater.** Sand soaks water in quickly and holds little of it, so the rain drains below the roots and takes dissolved nitrate along. People drinking from nearby wells are at risk.
>
> **B: up, into the air as ammonia.** Nothing washes the urea into the soil, and warmth and wind help the gas escape. People and natural habitats downwind receive it. The farmer pays in both cases.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one farm, one wet night

A farmer fertilises in the afternoon. That night a storm arrives. By morning, water has sunk through the sandy patch, a low corner is still flooded, and a brown stream is running off the sloping edge. In the days around a storm like this, nitrogen can leave in four directions.

<!-- tapestry-visual:start id=ch03.it06.v1 -->
![Field cross-section showing nitrogen moving down to groundwater and a well, up into the air as ammonia, out of a flooded patch as gases, and down a slope into a stream.](Attachments/ch03_it06_v1.jpg)
*Down, up, out of the soggy patch, and off the slope: four exits with different victims.*
<!-- tapestry-visual:end id=ch03.it06.v1 -->

#### First, the forms nitrogen takes

Which exit is open depends on what **form** the nitrogen is in.

| Form | Plain meaning | How it behaves |
| --- | --- | --- |
| **Urea** | A common fertiliser, also found in urine | Dissolves easily; soil usually turns it into ammonium within days |
| **Ammonium** | Dissolved nitrogen with a positive charge | Clings to clay; can turn into ammonia; soil bacteria turn it into nitrate |
| **Ammonia** | A sharp-smelling gas | Floats away |
| **Nitrate** | Dissolved nitrogen with a negative charge | Barely held by most soils, so it travels with water |
| **Organic nitrogen** | Nitrogen locked inside manure solids and plant remains | Released gradually by mineralisation (decay) |

#### Representational: from conditions to exits

```mermaid
flowchart TD
    N["Nitrogen the crop has not yet taken up"]
    N -->|"urea or ammonium on surface, warm and windy"| A["Ammonia loss to air"]
    N -->|"nitrate, water draining down"| L["Leaching to groundwater"]
    N -->|"nitrate, soil waterlogged, air shut out"| D["Denitrification: nitrogen gas and nitrous oxide"]
    N -->|"fertiliser or manure near surface, water flowing over slope"| R["Runoff into streams"]
```

#### Abstract: the invariant rule

> **A loss needs nitrogen in a suitable form, plus a condition that moves or converts it, plus a path out.**

To find the likely biggest exit, ask:

1. **Is water moving, and which way?** Down favours leaching. Over the surface favours runoff.
2. **Is air shut out of the soil?** Standing water or soggy soil favours denitrification.
3. **Is urea, ammonium or manure exposed on the surface in warm, windy weather?** That favours ammonia loss.

Several exits can operate after the same storm. "Dominant" means the one taking the largest share.

#### Worked example: the sandy field

A 1-hectare sandy field has room for 20 mm more water before reaching field capacity. Then 60 mm of rain falls. The ground is flat and all the rain soaks in. Assume the drainage carries away 10 kg of nitrogen as nitrate.

| Step | Working | Why do it |
| --- | --- | --- |
| 1. Check runoff | Flat sand, all soaks in: 0 mm | Rules out the over-the-surface exit |
| 2. Find drainage | $60 - 20 = 40$ mm | Water beyond what the soil can hold moves down |
| 3. Convert to volume | $0.040\ \text{m} \times 10{,}000\ \text{m}^2 = 400\ \text{m}^3$ | Depth times area gives the carrier's size |
| 4. Find concentration | $10{,}000\ \text{g} \div 400\ \text{m}^3 = 25\ \text{g/m}^3 = 25\ \text{mg/L}$ | This shows how strong the draining water is |
| 5. Compare | The World Health Organization drinking-water guideline is about 11 mg of nitrogen per litre as nitrate | The water leaving the roots is over twice that |

This is water leaving the root zone, not yet water in a well. Mixing with cleaner groundwater can dilute it, and it may take years to arrive.

#### Faded example: your turn

> [!question] The sloping field  
> A 2-hectare sloping field has room for 25 mm more water. A storm drops 50 mm, but only 20 mm soaks in. The water that runs off carries 6 kg of nitrogen. Find the runoff depth, the drainage, the runoff volume and the nitrogen concentration. Which water exit dominates?

> [!check]- Answer & Why
>
> - **Runoff:** $50 - 20 = 30$ mm, because water that cannot soak in flows away.
> - **Drainage:** none. The 20 mm that entered fits within the 25 mm of spare room.
> - **Volume:** $0.030\ \text{m} \times 20{,}000\ \text{m}^2 = 600\ \text{m}^3$.
> - **Concentration:** $6{,}000\ \text{g} \div 600\ \text{m}^3 = 10\ \text{mg/L}$.
>
> **Runoff** is the water exit here. The same storm can cause leaching on one field and none on another, because the soak-in rate and spare room differ.

### First-Principles Mechanism & Misconceptions

#### Why each exit works

**Leaching to groundwater** is nitrogen, mostly nitrate, carried below the reach of roots by draining water. Many soil particle surfaces are negatively charged. Nitrate is negative too, so it is not held. Some weathered tropical soils can hold more of it, especially deeper down.

**Ammonia loss to air** happens when ammonium at or near the surface turns into ammonia gas. Urea is especially prone, because its breakdown makes the spot around each granule alkaline (the opposite of acidic), which favours the gas. Enough gentle rain to wash it into the soil sharply reduces the loss.

**Gas loss from waterlogged soil (denitrification)** happens when water fills the pores and oxygen runs short. Some bacteria then use nitrate in place of oxygen. They release mostly ordinary nitrogen gas, which is harmless, plus some **nitrous oxide**. Warmth and decaying material to feed on speed this up. Smaller amounts of nitrous oxide can also form without waterlogging.

**Runoff into streams** carries dissolved nitrogen and loose bits of manure over the surface. It is favoured by slopes, rain faster than the soil can absorb, and fertiliser applied just before a storm. Streams can also receive leached nitrate later, through underground flow.

#### Who bears the harm

| Exit | Who is harmed | How | How fast |
| --- | --- | --- | --- |
| Leaching | Well users, especially infants | High nitrate can reduce the blood's ability to carry oxygen | Often years |
| Ammonia | Downwind people and habitats | Helps form fine particles that damage lungs; fertilises wild land when it comes down | Days to weeks |
| Nitrous oxide | Everyone, including later generations | Per kilogram, warms about 273 times as much as carbon dioxide over 100 years; also damages the ozone layer | Lasts about a century |
| Runoff | Downstream water users and fishing communities | Feeds algae; their decay uses up oxygen and can kill fish | Days to a season |

Algae growth depends on the limiting factor. Nitrogen often limits it in coastal seas, while phosphorus often limits it in lakes and rivers.

#### Misconception: "Manure is natural, so it can't pollute"

> [!question] Predict  
> Two fields receive the same total nitrogen, one as manure and one as synthetic fertiliser, both left on the surface. Will the manure lose none, less or possibly more to the air?

> [!check]- Answer & Why  
> **Possibly more.** Much manure nitrogen is already ammonium, or quickly becomes it, and can leave as ammonia.

**Refute.** The Intergovernmental Panel on Climate Change's 2019 default estimates, used for national accounting, put gas losses as ammonia and nitrogen oxides at about **21%** of nitrogen from organic sources such as manure, against **11%** for synthetic fertiliser. These are broad averages. Urea, for instance, loses more than the synthetic average, and nitrate fertiliser far less.

**Repair.** A nitrogen atom's fate depends on its form, the weather, the soil and the amount the crop can take up, not on whether it came from an animal or a factory. Manure also keeps releasing nitrogen by mineralisation, including when little or no crop is there to catch it. Manure is a useful nutrient source, and it needs the same ledger as any other.

### Contrasting Cases

| Case | Conditions | Likely main exit | Deciding clue |
| --- | --- | --- | --- |
| 1 | Urea on a warm, damp, flat surface; dry windy week | Ammonia to air | Exposed and not washed in |
| 2 | Nitrate in flat clay that stays flooded for days | Denitrification | Water present but barely draining, oxygen short |
| 3 | Manure on a steep slope just before a downpour | Runoff | Material on the surface and water flowing over it |
| 4 | Nitrate in sand during long steady rain | Leaching | Water moving down |
| **Non-example** | Nitrogen hauled away in harvested grain | None of the four | It left the field as the intended product |

Compare cases 2 and 4: both are wet, but **wet and draining** differs from **wet and stuck**.

Now compare sources. A smaller manure dose before a storm on a slope can lose more than a larger synthetic dose in mild weather with a growing crop. Lower input does not automatically mean a smaller footprint. Check losses per hectare **and** per tonne of harvest.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Why does nitrate leach more readily than ammonium?

> [!check]- Answer & Why  
> Nitrate is negatively charged, so most soil particle surfaces do not hold it, and it moves with draining water. Ammonium is positive and clings to clay. That protection is temporary, because bacteria can turn ammonium into nitrate.

> [!question] 2. Discrimination  
> Name the likely exit: (a) a strong ammonia smell two days after spreading slurry (liquid manure) in hot weather; (b) a murky stream below a fertilised hillside right after a storm; (c) a low, flat patch flooded for a week, with no water flowing off and very little draining.

> [!check]- Answer & Why  
> (a) **Ammonia to air:** the smell is the gas leaving. (b) **Runoff:** the timing and slope point to surface flow, though testing the water would confirm the nitrogen load. (c) **Denitrification:** oxygen is short and water is barely moving down or across.

> [!question] 3. Novel transfer  
> A government halves the farm price of urea. Hillside maize farmers respond by applying more just before the typhoon season. Predict the effect on the profitable rate, the likely exits and who pays.

> [!check]- Answer & Why  
> Cheaper urea raises the most profitable rate, because each extra kilogram now needs less extra harvest to repay its cost. With diminishing returns, the crop takes up a smaller share of the later kilograms, so surplus tends to grow.
>
> Heavy rain on slopes makes **runoff** a leading candidate, and **leaching** is possible where water soaks in freely. Warm dry spells before the rain would add ammonia loss. Downstream users and well users bear costs that are not in the farmer's price. To judge the subsidy, you would also need the change in harvest, the slope, the soil and the rainfall timing.

> [!question] 4. Spiral link  
> The same 50 mm storm hits a sandy field and a clay field, both starting with nitrate in the soil. Using bucket size and the water ledger, compare the likely exits.

> [!check]- Answer & Why  
> Sand has large pores, soaks water in quickly and holds relatively little, so more is likely to drain and **leach** nitrate. Clay has fine pores, holds more and passes water slowly. It is more prone to **runoff** on slopes and **denitrification** where water sits. These are tendencies: a clay field with cracks or a very dry start can behave differently.

### Retention Anchors

**Primitives**

- Form: urea, ammonium, ammonia, nitrate, organic nitrogen
- Movers: draining water, flowing water, shortage of oxygen, warmth and wind

**Causal edges**

- Nitrate + drainage → leaching → well users
- Surface urea or manure + warm wind → ammonia → downwind people and habitats
- Nitrate + waterlogging → nitrogen gas + nitrous oxide → farmer loses nitrogen; climate bears the nitrous oxide
- Surface nitrogen + flow over land → runoff → downstream users

**Refuted**

- "Manure can't pollute." It can leave by all four exits.
- "Lower input always means lower harm." Form, conditions and harvest matter too.
