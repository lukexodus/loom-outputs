## The Planet's Bank Statement: Sunlight In, Heat Out

### Advance Organizer

This unit opens **Earth's Energy Balance Sheet**. It answers one question: *is the whole planet gaining energy, losing it, or holding steady?* Later, when you judge climate projections and environmental claims, you will reuse this habit of listing what goes in, what goes out and what changes.

Two refreshers:

- **Ledger rule:** change in a stock (a stored amount) = inflows − outflows.
- **W/m²:** watts per square metre means joules arriving or leaving each second on each square metre.

Four terms before you start:

- **Radiation** is energy that travels as light or light-like waves. It can cross empty space.
- **Infrared** is radiation your eyes cannot see. You feel it as warmth near a sun-heated wall after dark, without touching the wall.
- To **emit** is to give off radiation. To **reflect** is to bounce it away.
- **Top of atmosphere** is the upper edge of the air, where space begins. Every planet-wide number here is measured there.

> [!question] Entry Prediction  
> Averaged over the whole planet, about 340 W/m² of sunlight arrives. How much energy do you think goes back out to space?  
> (a) None  
> (b) About 100 W/m²  
> (c) Nearly all 340 W/m²

> [!check]- Answer & Why  
> **(c).** About 100 W/m² is sunlight that bounces straight back. About another 240 W/m² leaves as infrared. What goes out is very close to what comes in.
>
> If you chose (b), you may have counted only the light that bounces off. Earth also *emits* its own radiation.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a strange bank account

Imagine an account where 340 pesos are sent in each second. Of these, 100 bounce back before ever entering, and 239 are spent. The account grows by 1 peso each second.

| Bank account | Planet |
| --- | --- |
| Money sent in | **Incoming sunlight** |
| Deposit that bounces | **Reflected sunlight** |
| Spending | **Outgoing infrared (heat) radiation** |
| Growth or shrinkage | **Energy imbalance** |
| Account balance | Energy stored on Earth (the stock) |

**Where the analogy breaks:** nobody decides Earth's "spending", and these flows never pause. The imbalance also tells you only how fast the stored energy is *changing*, not how much is stored.

#### Representational: follow the flows

The numbers below are rounded teaching values in W/m².

```mermaid
flowchart LR
    SUN["Sun"] -->|"incoming sunlight 340"| TOP{"Top of atmosphere"}
    TOP -->|"reflected sunlight 100"| SPACE["Space"]
    TOP -->|"the part that goes in 240"| STOCK[("Earth's stored energy")]
    STOCK -->|"outgoing infrared 239"| SPACE
```

Reflected sunlight turns back without adding to the store. Infrared carries energy out of the store.

#### Abstract: the invariant rule

$$
\text{energy imbalance} = \text{incoming} - \text{reflected} - \text{emitted}
$$

| Sign of imbalance | Stored energy | Verdict for the planet |
| --- | --- | --- |
| Positive (+) | Rising | Warming |
| Negative (−) | Falling | Cooling |
| Zero | Unchanged | Steady |

Here "emitted" means the outgoing infrared.

#### Worked Example

A whole-planet, one-year average reads: incoming 340, reflected 100, emitted 239 (all W/m²).

1. **Check that the numbers match.** All use W/m², cover the whole planet and cover the same year. *Why:* a ledger only works when its entries describe the same thing over the same period.
2. **Sort by direction.** Incoming is the inflow. Reflected and emitted both head out. *Why:* the direction decides whether you add or subtract.
3. **Total what goes out.** $100 + 239 = 339$ W/m².
4. **Subtract.** $340 - 339 = +1$ W/m².
5. **Read the sign.** It is positive, so stored energy is rising and the planet is warming.

**How big is +1?** It is 1 joule per second on every square metre. Earth's area is about $5.1 \times 10^{14}$ m², and a year has about $3.15 \times 10^{7}$ seconds.

$$
1\ \frac{\text{J}}{\text{s}\cdot\text{m}^2} \times 5.1\times10^{14}\ \text{m}^2 \times 3.15\times10^{7}\ \text{s} \approx 1.6\times10^{22}\ \text{J}
$$

Seconds and square metres cancel, leaving joules. A small number per square metre becomes a huge yearly total.

#### Faded Examples

> [!question] Faded Example 1  
> Incoming 340, reflected 101, emitted 241. Steps 1 and 2 pass as before. Complete steps 3 to 5.

> [!check]- Answer & Why  
> Total out: $101 + 241 = 342$. Imbalance: $340 - 342 = -2$ W/m². The sign is negative, so more energy leaves than arrives. The stock is falling and the planet is **cooling**, even though 340 W/m² of sunlight still arrives.

> [!question] Faded Example 2  
> Incoming is 340, reflected is 100 and the imbalance is +1.5. What is the emitted infrared?

> [!check]- Answer & Why  
> Rearrange the rule: emitted = incoming − reflected − imbalance $= 340 - 100 - 1.5 = 238.5$ W/m². Emitted is slightly *less* than the 240 that goes in, which is why the stock rises.

### First-Principles Mechanism & Misconceptions

#### Why the rule works

Energy is not created or destroyed in this account. Earth is surrounded by space, so the energy that matters here crosses the top of the atmosphere as radiation. Whatever goes in and does not come out must still be on Earth.

#### Misconception 1: "Earth takes in sunlight and sends nothing back"

> [!question] Predict  
> Suppose this were true apart from reflection, so 240 W/m² stayed every second. How would a year's gain compare with the +1 case?

> [!check]- Answer & Why  
> **Refute:** it would be 240 times larger, about $240 \times 3.15\times10^{7} \approx 7.6\times10^{9}$ J on every square metre in one year, piling up year after year. Satellites also directly measure infrared leaving Earth, including from the night side, where no sunlight is arriving.
>
> **Repair:** Earth emits infrared day and night. The question is never *whether* energy leaves, but *how the total leaving compares with the total arriving*.

#### Misconception 2: "A hot afternoon shows the planet gained energy"

> [!question] Predict  
> Your town has its hottest afternoon on record. What can you conclude about Earth's total stored energy?

> [!check]- Answer & Why  
> **Refute:** nothing, from that reading alone. It describes one place at one time. Elsewhere it is night or unusually cold, and energy also moves from place to place without the planet's total changing.
>
> **Repair:** a claim about the planet needs planet-wide evidence over a long enough period.

#### Weather is not climate

**Weather** is the conditions at a place over hours or days. **Climate** is the pattern, including averages and spread, over many years (30 is a common choice).

A hot afternoon is weather. A cold week does not disprove planetary warming, just as a hot one does not prove it.

#### Boundary conditions

- **Match the entries.** Use the same unit, area, period and measuring level.
- **Steady does not mean still.** At zero imbalance, large flows continue in and out.
- **Imbalance is not temperature.** +1 W/m² does not mean 1 degree of warming. Here "warming" means gaining energy, and not every thermometer rises at once.
- **It is a small gap between large numbers.** If emitted infrared in the worked example were read just 1% too high (about 241.4), the answer would flip from +1 to −1.4. Always ask how accurate each entry is.

#### A real-world reading

A record based on NASA's CERES satellite instruments shows that the imbalance averaged +1.25 W/m² from January 2020 through December 2024. The period matters: the mean for mid-2005 to mid-2015 was +0.71 W/m². [columbia](https://www.columbia.edu/~jeh1/Data/EEI/)

The satellites follow changes over time well but cannot fix the absolute size of the gap on their own, so the record is calibrated against ocean heat measurements. The extra energy collects mainly in the ocean, with some in land, ice and air. [earths contemporary sea level budget net energy imbalance warming climate +2](https://www.earthdata.nasa.gov/learn/data-in-action/earths-contemporary-sea-level-budget-net-energy-imbalance-warming-climate)

### Contrasting Cases

All values are whole-planet yearly averages in W/m², invented for comparison.

| Case | Incoming | Reflected | Emitted | Imbalance | What to notice |
| --- | --- | --- | --- | --- | --- |
| A | 340 | 100 | 240 | 0 | Steady |
| B | 340 | 110 | 230 | 0 | Different split, still steady |
| C | 340 | 99 | 240 | +1 | Less reflected, so warming |
| D | 340 | 100 | 242 | −2 | More emitted, so cooling |

**Non-example:** one spot at midnight has incoming 0, reflected 0 and emitted 230. The subtraction gives −230 W/m² for that spot at that moment. It is **not** evidence that the planet is cooling, because it leaves out the rest of the globe and the rest of the year.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Name the three flows, write the rule and explain what a zero result means.

> [!check]- Answer & Why  
> Incoming sunlight, reflected sunlight and outgoing infrared. Imbalance = incoming − reflected − emitted. Zero means stored energy is unchanged because outflows match the inflow. Energy is still flowing.

> [!question] 2. Discrimination  
> Which best supports "the planet gained energy last year"?  
> (a) A city's record-hot afternoon  
> (b) Whole-planet yearly averages: incoming 340.0, reflected 99.2, emitted 239.6  
> (c) A noon reading over one desert showing a large gain  
> (d) A whole-planet yearly average of emitted infrared: 240

> [!check]- Answer & Why  
> **(b).** It covers all three flows for the whole planet and a full year: $340.0 - 99.2 - 239.6 = +1.2$ W/m². (a) and (c) are local snapshots. (d) has only one entry, so no difference can be found.

> [!question] 3. Novel transfer  
> A project report says: "Earth receives 340 W/m² and reflects 100, so it gains 240 W/m²." The same dataset lists emitted infrared as 238.8. Find the error, give the correct imbalance and find the gain on 1 m² in one day (86,400 s).

> [!check]- Answer & Why  
> The report leaves out an outflow: the emitted infrared. Imbalance $= 340 - 100 - 238.8 = +1.2$ W/m². Daily gain $= 1.2 \times 86{,}400 = 103{,}680$ J on 1 m². The planet is warming, but 200 times more slowly than the report implies.

> [!question] 4. Spiral link: The Ledger Rule  
> The imbalance falls from +1.5 to +0.5 W/m². Is Earth's stored energy now falling?

> [!check]- Answer & Why  
> **No.** It is still rising, only more slowly. The stock falls only when outflows exceed inflows, which means a negative imbalance. A shrinking rate of gain is not a loss.

### Retention Anchors

**Primitives**

- Incoming sunlight: the inflow.
- Reflected sunlight: leaves without adding to the store.
- Outgoing infrared: emitted by Earth, day and night.
- Energy imbalance: incoming − reflected − emitted.

**Causal edges**

- Positive imbalance → stored energy rises → warming.
- Negative imbalance → stored energy falls → cooling.
- Zero imbalance → stored energy steady, with flows continuing.

**Refuted**

- ✗ "Earth sends no energy back." It reflects sunlight and emits infrared.
- ✗ "A hot afternoon means the planet gained energy." Local weather is not a planetary budget.

**Next Steps:** *Why Divide by Four: A Disk of Sunlight on a Sphere* shows where the incoming value of about 340 W/m² comes from.
