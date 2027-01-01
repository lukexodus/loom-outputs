## Field to mouth: losses and last-mile chokepoints

### Advance Organizer

You are in Chapter 8, on food security. The question has moved from "was the food grown?" to "did it get eaten?"

- **Supply networks (refresher):** food moves through **nodes** (farms, stores, markets) joined by **links** (roads, ships, trucks), and a **chokepoint** is a place it must pass with few or no other routes.
- **Four tests (refresher):** food security needs availability (the food is there), access (people can get it), utilisation (it nourishes them) and stability (this holds over time).

This unit solves one problem: when too little food reaches people, should you grow more, save what is being lost, or open what is blocked?

> [!question] Entry Prediction  
> A district harvests 1,000 tonnes of maize from 500 hectares. Farm storage loses 20%. The road to town then loses 5% of what is left. The town needs 900 tonnes. (These numbers are invented to keep the arithmetic clear.)
>
> Which gets more maize to town: **A**, planting 10% more land at the same yield, or **B**, cutting the storage loss from 20% to 5%?

> [!check]- Answer & Why  
> **B.**
>
> - Today: $1000 \times 0.80 \times 0.95 = 760$ t arrive.
> - Plan A: $1100 \times 0.80 \times 0.95 = 836$ t arrive, a gain of 76 t.
> - Plan B: $1000 \times 0.95 \times 0.95 = 902.5$ t arrive, a gain of 142.5 t.
>
> Extra food grown in Plan A still passes through the same leaky store. Plan B saves food that already used land, water and fertilizer.

### Concrete-to-Abstract Model

#### Three new ideas

**Post-harvest loss** is food that drops out of the chain after harvest and before it reaches a shop or seller to the public. Insects and rats eat it, mould spoils it, sacks spill it, or rough handling crushes it.

**Storage and cold chain** are the protections against that loss. Storage keeps dry foods such as grain away from water and pests, for example in sealed bags that starve insects of air. A **cold chain** is an unbroken series of cooled steps (cool room, cooled truck, cooled shop) for foods that spoil quickly, such as milk, fish and many vegetables. One long warm gap can undo the cooling before it.

A **last-mile chokepoint** is a narrow or fragile link in the final stretch to the eaters: one bridge, one ferry, too few trucks. "Last mile" means the final stretch, whatever its actual length.

#### Add the bridge

Now suppose all the maize must cross one bridge, which can carry only 800 tonnes before the next harvest.

```mermaid
flowchart LR
  F["Field: 1,000 t harvested"] --> S["Farm storage: loses 20%"]
  S -->|"800 t"| R["Road: loses 5%"]
  R -->|"760 t"| B{"Bridge: room for 800 t"}
  B -->|"760 t"| T["Town: needs 900 t"]
  S -.->|"200 t lost"| X["Pests and mould"]
  R -.->|"40 t lost"| Y["Spills and damage"]
```

| Tonnes | Today | A: more land | B: better storage |
| --- | --- | --- | --- |
| Harvested | 1,000 | 1,100 | 1,000 |
| Reaches the bridge | 760 | 836 | 902.5 |
| Crosses the bridge | 760 | 800 | 800 |
| Gain for the town | none | 40 | 40 |

Both plans now gain only 40 t, and neither meets the need for 900 t. The bridge did not matter while only 760 t arrived. Once more food shows up, the **bottleneck shifts** to the bridge.

#### The picture to keep

<!-- tapestry-visual:start id=ch08.it04.v1 -->
![A hose from a tap to a bucket, with two leaks and a pinch near the bucket.](Attachments/ch08_it04_v1.jpg)
*Leaks lose food; a pinch holds it back.*
<!-- tapestry-visual:end id=ch08.it04.v1 -->

The tap is the harvest, the holes are post-harvest losses, the pinch is a last-mile chokepoint and the bucket is the people eating. Opening the tap wider cannot push much past a tight pinch. The analogy breaks in three ways. Food stuck behind a real chokepoint can rot while it waits. Opening the food "tap" costs land, water and fertilizer. Food that reaches the end still has to be affordable.

#### The invariant

Work along the chain one link at a time:

$$
\text{out of a leaky link} = \text{amount in} \times (1 - \text{fraction lost})
$$

$$
\text{out of a narrow link} = \text{the smaller of (amount in, link's room)}
$$

So **an extra tonne at the field helps only as much as the later links let through.** Always trace it to the mouth.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: tomatoes

A region harvests 100 t of tomatoes. Losses are 10% at packing, then 20% in hot trucks, then 10% at the wholesale market. Buyers have room for all that arrives. You can either raise the harvest by 20%, or cool the trucks so that their loss falls to 5%.

**Step 1. Trace the flow.** Each percentage applies to what is *left*, because food already lost cannot be lost again.

| Link | Goes in | Lost | Comes out |
| --- | --- | --- | --- |
| Packing | 100 | 10 | 90 |
| Truck | 90 | 18 | 72 |
| Market | 72 | 7.2 | 64.8 |

Check by mass balance: $100 - 10 - 18 - 7.2 = 64.8$ t.

**Step 2. Test each option at the mouth**, since that is where the goal is.

- More harvest: $120 \times 0.9 \times 0.8 \times 0.9 = 77.76$ t, a gain of 12.96 t.
- Cooled trucks: $100 \times 0.9 \times 0.95 \times 0.9 = 76.95$ t, a gain of 12.15 t.

**Step 3. Compare cost per extra tonne eaten**, because the gains are similar but the bills may not be. Suppose each extra tonne grown costs $150, and cooling costs $2,400 per harvest.

- More harvest: $20 \times 150 = 3000$, and $3000 / 12.96 \approx$ $231 per extra tonne.
- Cooling: $2400 / 12.15 \approx$ $198 per extra tonne.

**Step 4. Count the physical costs.** Growing more needs more land or inputs such as water and fertilizer. Cooling burns fuel or electricity. Neither is free.

**Verdict:** cooling is cheaper here. It would not be if the equipment cost much more, or if the market had no buyers able to pay for the extra tomatoes. Keeping vegetables fit to eat also serves utilisation, not just tonnage.

#### Faded practice: the island ferry

A farming area harvests 500 t of rice for an island town. Storage loses 16%, then the road loses 5%. One ferry can carry 380 t before the stormy season stops sailings.

> [!question] Complete steps 2 to 4  
> **Step 1 (done):** $500 \times 0.84 \times 0.95 = 399$ t reach the dock. The ferry takes 380 t.
>
> **Step 2:** How much reaches the island if the harvest rises by 10%?
>
> **Step 3:** How much reaches it if storage loss falls to 4%?
>
> **Step 4:** How much does a second ferry add, if it raises total room to 440 t? What limits delivery after that?

> [!check]- Answer & Why  
> **Step 2:** $550 \times 0.84 \times 0.95 = 438.9$ t reach the dock, but only **380 t** cross. The gain is zero.
>
> **Step 3:** $500 \times 0.96 \times 0.95 = 456$ t reach the dock, but only **380 t** cross. The gain is again zero.
>
> **Step 4:** The island now gets **399 t**, a gain of 19 t. The ferries have room to spare, so the limit is now what reaches the dock. Look next at storage or harvest.
>
> **Why:** a fix before a full chokepoint only makes the queue longer. Once the chokepoint is widened, ask again where the limit is.

Notice that the island can be short of rice while 19 t or more sit on the other shore. A shortage does not by itself show that too little was grown. It also does not show that growing was fine: trace the numbers first.

#### Misconception repair: "Food loss is mainly household waste everywhere"

This mixes up two measures. **Loss** happens after harvest and before retail. **Waste** happens at shops, eating places and homes. By definition, a family throwing out dinner is waste, not loss.

Both are large:

- **Before retail:** FAO, the UN's food and farming agency, estimates that 13.3 percent of food was lost between farm and retail in 2023. [fao](https://www.fao.org/sustainable-development-goals-data-portal/data/indicators/1231-global-food-losses/en)
- **Retail and after:** the UN Environment Programme estimates that 19 per cent of food available to consumers was wasted in 2022, and households made up 60 percent of that waste. [wedocs.unep.org](https://wedocs.unep.org/server/api/core/bitstreams/5a45a93c-93b9-4606-a9db-ed69d7158931/content)

Households are a major source, but they are one part of the chain. Do not simply add 13.3% and 19%: they are shares of different amounts, measured in different ways.

"Everywhere" fails too, because averages hide big differences:

- **By place:** FAO puts pre-retail loss at 23.0 percent in sub-Saharan Africa against 10.0 percent in Northern America and Europe. [fao](https://www.fao.org/sustainable-development-goals-data-portal/data/indicators/1231-global-food-losses/en)
- **By food:** it puts fruits and vegetables at 25.4 percent in 2023, and cereals and pulses at 8.4 percent. (Pulses are dry beans, peas and lentils.) [fao](https://www.fao.org/sustainable-development-goals-data-portal/data/indicators/1231-global-food-losses/en)

This does not mean homes in poorer countries waste nothing. The UN Environment Programme found that average household waste per person differs little across high and middle income groups. Find the leak for *this* food in *this* place. [wedocs.unep.org](https://wedocs.unep.org/server/api/core/bitstreams/5a45a93c-93b9-4606-a9db-ed69d7158931/content)

#### Link back: 2010 and 2022

In 2010, drought cut Russia's wheat harvest and Russia then banned exports: a production shock made worse by policy. In 2022, war blocked Ukraine's Black Sea shipping route, so grain that existed was stuck. That was a chokepoint far upstream, not a last-mile one. Costly fertilizer that year also made "just grow more" more expensive.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In the first maize case (no bridge limit), why does one extra tonne harvested put less than one tonne in town? When would it put nothing there?

> [!check]- Answer & Why  
> The extra tonne passes through the same losses: $1 \times 0.80 \times 0.95 = 0.76$ t arrives. It adds nothing if a later link, such as a bridge, is already full. It then waits, spoils or stays unsold behind that link.

> [!question] 2. A new case  
> Hill farms grow 200 t of vegetables a week for a city. Packing loses 15%. A landslide leaves one rough detour that can move only 100 t a week. Of what is trucked, 15% is lost on the way. An official proposes cheaper fertilizer to raise the harvest by 15% and "end the city's shortage."
>
> Judge the proposal. Then name one change that would help this week.

> [!check]- Answer & Why  
> **Today:** $200 \times 0.85 = 170$ t are packed, 100 t are trucked and $100 \times 0.85 = 85$ t arrive. About 70 t are stuck.
>
> **Proposal:** $230 \times 0.85 = 195.5$ t are packed, but still only 100 t are trucked and 85 t arrive. The city gains nothing. More food is stranded, and farmers may use extra fertilizer on crops nobody receives, adding cost and possible nitrogen losses. The stated aim and the physical result do not match.
>
> **Helpful now:** widen the detour or open a second route. Reducing damage on the trucks also helps: cutting that loss from 15% to 5% delivers $100 \times 0.95 = 95$ t. This works because the loss happens *after* the limit on loading.
>
> **Also:** a cool room at the farms could save some stranded food for later, but it does not widen the road. Check too whether city households can afford what arrives, since a price spike can block access even when trucks get through.

### Retention Anchors

**Core ideas**

- **Post-harvest loss:** food that drops out between harvest and retail.
- **Storage and cold chain:** protection that keeps food usable while it waits and travels.
- **Last-mile chokepoint:** a narrow or fragile link close to the eaters.

**Cause chains**

- Losses in a row → multiply the fractions that survive → less than the harvest is eaten.
- Full chokepoint → more food upstream → a longer queue and more spoilage, not more meals.
- Saved food → more meals without growing more → but the protection has its own money and energy costs.

**Boundary conditions**

- Saving a loss beats growing more only if it costs less, or its physical burden is worth less, per extra tonne eaten.
- A fix before a full chokepoint adds nothing at the mouth until the chokepoint is widened.
- Food that arrives is not the same as food a household can afford.
- Household waste matters, but it is not the same thing as food loss, and the mix differs by food and place.
