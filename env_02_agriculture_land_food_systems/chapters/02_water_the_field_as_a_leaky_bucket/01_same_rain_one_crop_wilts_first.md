## Same rain, one crop wilts first

### Advance Organizer

In 2010, drought and heat cut Russia's wheat harvest, the government banned wheat exports, and world wheat prices rose sharply. When a harvest fails in a dry spell, one physical question sits underneath: **how much water could the crop still reach when the rain stopped?**

A lower yield also raises a land question. To grow the same number of tonnes, you need more hectares.

**Where this fits:** Chapter 2 treats a field as a leaky bucket. This unit finds the usable part of that bucket.

**What you need first**, because the bucket is measured in these terms:

- **Water depth:** 1 mm of water spread over 1 hectare is 10 m³.
- **Stocks and flows:** a stock is what is stored now, and its change equals flow in minus flow out.

**One new everyday term:** the **root zone** is the layer of soil that the crop's roots reach.

> [!question] Entry Prediction  
> Two fields grow the same crop with roots 1 m deep. Both are soaked, left to drain, and then get no more rain.
>
> - Field A's soil now contains **360 mm** of water.
> - Field B's soil now contains **220 mm** of water.
>
> In which field will the crop run out of usable water first? Write down A or B, and why.

> [!check]- Answer & Why  
> You cannot tell from these two numbers alone. You also need to know how much water each soil **keeps away from the roots**. If A locks away 240 mm and B locks away only 80 mm, then A has 120 mm usable and B has 140 mm. The crop in A runs out first, although its soil holds more water.

---

### Intuition to Formalism

#### Step 1: Concrete, a sponge

Lift a soaked sponge out of a sink.

1. Water streams out on its own, then the dripping stops.
2. You squeeze it and get more water out.
3. After your hardest squeeze, it still feels damp.

Soil behaves in a similar way. Some water drains out on its own, roots can pull out some more, and some stays behind. The comparison has a limit: roots do not squeeze soil. They pull water out of it.

#### Step 2: Picture, the layered store

<!-- tapestry-visual:start id=ch02.it01.v1 -->
![A plant's roots in cutaway soil beside a water column with three bands: water that drains away at the top, water roots can take in the middle, and water held too tightly at the bottom. Field capacity and wilting point mark the two boundaries.](Attachments/ch02_it01_v1.jpg)
*Only the middle band, between field capacity and wilting point, is usable water. The bands are a way of counting, not real layers in the ground.*
<!-- tapestry-visual:end id=ch02.it01.v1 -->

**Where the picture misleads:** real soil does not stack these three kinds of water on top of each other. All through the root zone, water sits around and between the soil grains. The bands only show **how much** of it falls in each class.

Now name the two lines and the gap between them.

| Term | Plain meaning |
| --- | --- |
| **Field capacity (FC)** | The water a thoroughly wetted soil still holds after the freely draining water has left, typically after one to a few days |
| **Wilting point (WP)** | The water level at which roots can no longer pull enough out, so the plant wilts and does not recover unless water is added |
| **Plant-available water (PAW)** | The water between those two levels, within the root zone |

#### Step 3: Rule

Soil water is often stated as **mm of water per metre of soil**. Imagine taking all the water out of a block of soil 1 m deep and spreading it flat over the same area. Its depth in millimetres is that number.

$$
\text{PAW} = (\text{FC} - \text{WP}) \times \text{root depth}
$$

The units cancel correctly:

$$
\frac{\text{mm of water}}{\text{m of soil}} \times \text{m of soil} = \text{mm of water}
$$

For the water usable **right now**, replace FC with the current level:

$$
\text{usable now} = (\text{current} - \text{WP}) \times \text{root depth}
$$

If the current level is below WP, usable water is zero. If it is above FC, do not count the extra as stored, because it is on its way out.

---

### Worked Examples

All field numbers in this unit are made up for teaching.

#### Example 1: How big is the usable store?

FC = 280 mm per m, WP = 130 mm per m, roots reach 0.8 m.

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Usable water per metre | 280 − 130 = 150 mm per m | Remove the part roots cannot get |
| 2. Scale to the roots | 150 × 0.8 = **120 mm** | Water below the roots is out of reach |
| 3. Per hectare | 120 × 10 = **1,200 m³** | 1 mm on 1 ha is 10 m³ |

#### Example 2: Rain arrives

The same field now contains 250 mm per m. Then 40 mm of rain falls, and we assume all of it soaks in.

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Usable now | (250 − 130) × 0.8 = 96 mm | This is the starting stock |
| 2. Room left | (280 − 250) × 0.8 = 24 mm | The store holds water only up to FC |
| 3. Rain kept | 24 mm | It fills the room |
| 4. Rain passing through | 40 − 24 = **16 mm** | It drains below the roots |
| 5. Usable after draining | 96 + 24 = **120 mm** | The store is full |

> [!question] Your turn (faded example)  
> FC = 300 mm per m, WP = 140 mm per m, roots reach 0.5 m. The soil now contains 200 mm per m.
>
> - The largest usable store is (300 − 140) × 0.5 = **80 mm**.
> - (a) How much is usable now?
> - (b) 70 mm of rain soaks in. How much stays, and how much drains below?

> [!check]- Answer & Why  
> (a) (200 − 140) × 0.5 = **30 mm**. You subtract WP because water below that line is unusable.
>
> (b) Room = (300 − 200) × 0.5 = 50 mm. So **50 mm stays** and **20 mm drains below**. The store ends at 80 mm, not 100 mm, because it cannot hold more than its full usable amount once drained.

---

### First-Principles Mechanism & Misconceptions

#### Why there are two lines

Water is pulled in competing directions.

- **Gravity** pulls it down.
- **The soil** grips it, because water clings to grain surfaces and stays in tiny spaces between grains.
- **Roots** pull it toward the plant.

When soil is very wet, much of the water is held loosely, and gravity can drain it. Drainage slows to a small trickle around **field capacity**.

As roots remove water, what remains is gripped more and more tightly. At the **wilting point**, the soil's grip is too strong for the roots to get enough.

```mermaid
flowchart LR
    R[Rain or watering] --> Q{Room below field capacity?}
    Q -->|Fills the room| S[(Root zone store)]
    Q -->|Excess| D[Drains below roots]
    S -->|Water above wilting point| C[Roots take it up]
    S -->|Water below wilting point| H[Stays held in soil]
```

This diagram shows only the routes needed for this unit.

#### Boundaries of the model

- **Neither line is a sharp switch.** FC is approached gradually, and WP is a standard reference level that real crops only roughly follow.
- **Trouble starts before WP.** Water gets harder to extract as the store empties, so a crop can grow poorly while some "usable" water remains.
- **A droopy leaf is not proof.** A plant can sag on a hot afternoon and recover by evening, even with water in the soil.
- **Draining water is not totally useless.** Roots can take some while it passes. It just cannot be counted on later.
- **Blocked drainage changes things.** Soil can then stay above FC, and roots can run short of air.

#### Misconception 1: "Moist soil means all that water is available"

> [!question] Predict  
> A soil contains 230 mm of water per metre. Its WP is 240 mm per metre. How much can the crop use?

> [!check]- Answer & Why  
> **None.** The soil holds plenty of water, but all of it is below the wilting point.
>
> **Repair:** do not ask only "Is there water?" Ask "How much is there **above WP**, within reach of the roots?"

#### Misconception 2: "Extra rain on a full soil is saved for later"

> [!question] Predict  
> A root zone is already at field capacity. It gets 30 mm of rain, followed by two dry weeks. How much larger is the store when the dry weeks begin, after drainage?

> [!check]- Answer & Why  
> **0 mm larger.** There was no room, so the extra drains below the roots or never soaks in.
>
> **Repair:** rain adds to the usable store only as far as there is room below FC.

---

### Contrasting Cases

Each row changes one thing. Assume water leaves the root zone at a steady 5 mm per day. Real rates vary, so the day counts show the comparison and are not forecasts.

| Comparison | First case | Second case | Lesson |
| --- | --- | --- | --- |
| **Root depth** (FC 280, WP 130, starting full) | 0.5 m: 75 mm, 15 days to WP | 1.5 m: 225 mm, 45 days to WP | Deeper roots reach a bigger store |
| **Soil** (roots 1 m, starting full) | FC 360, WP 240: 120 mm, 24 days | FC 220, WP 80: 140 mm, 28 days | The **gap** matters, not FC alone |
| **Starting level** (same soil and roots, 30 mm rain) | Room for 50 mm: keeps 30 mm | Already full: keeps 0 mm | Same rain, different gain |

**Non-example: a rain barrel.** A barrel has a full level, but you can drain it to the last drop and count nearly all of it as usable. Soil has a large locked portion at the bottom, so "water inside" and "water usable" differ.

#### What the bucket cannot settle

- **"Lower input always means a lower footprint."** Using less water can reduce yield, which can raise the land needed. Compare totals for the same amount of food.
- **"Local food always means lower emissions."** Distance is only one part. A nearby crop grown in a heated greenhouse can cause more emissions than one shipped from a warmer place.
- **"A shortage means too little was grown."** A bigger harvest does not guarantee that food reaches buyers at a price they can pay. Check distribution and access too.

---

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism  
> Explain why a drained soil has an upper limit, and why roots cannot empty it completely.

> [!check]- Answer & Why  
> Above field capacity, much water is held too loosely to stay against gravity, so it drains. As roots remove water, the rest is gripped more tightly. At the wilting point, roots can no longer pull enough out, although water remains.

> [!question] 2. Discrimination  
> Both fields have roots 1 m deep. Field X contains 230 mm per m, with WP 240. Field Y contains 150 mm per m, with WP 80. Which has more usable water?

> [!check]- Answer & Why  
> **Field Y**, with 70 mm. Field X has zero. Y contains less total water but has more above its wilting point.

> [!question] 3. New situation  
> FC = 260, WP = 110, roots 0.6 m, current level 240 mm per m. A farmer adds 50 mm by watering, which all soaks in, and says: "I have banked 50 mm for the dry month." Test the claim. At 5 mm per day, how long until the wilting point?

> [!check]- Answer & Why
>
> - Usable before: (240 − 110) × 0.6 = 78 mm.
> - Room: (260 − 240) × 0.6 = 12 mm.
> - Kept: **12 mm**. Drained below: **38 mm**.
> - Usable after: 90 mm, which lasts **18 days**.
>
> The claim is wrong. The store could take only 12 mm. The crop may also struggle before day 18.

> [!question] 4. Spiral link: hectares and stocks  
> The field in question 3 covers 20 ha. How many m³ were added, how many joined the store, and how many left it by draining?

> [!check]- Answer & Why  
> Each mm on 20 ha is 200 m³.
>
> - Added: 50 × 200 = **10,000 m³**.
> - Joined the store: 12 × 200 = **2,400 m³**.
> - Drained: 38 × 200 = **7,600 m³**.
>
> Mass balance checks: change in stock = 10,000 − 7,600 = 2,400 m³.

> [!question] 5. A sustainability claim  
> A region needs 600 t of grain. With watering, yield is 6 t/ha. Without it, yield is 4 t/ha. Someone says: "Stopping watering is automatically better for nature." Evaluate this.

> [!check]- Answer & Why  
> Watered land needed: 600 ÷ 6 = 100 ha. Unwatered: 600 ÷ 4 = 150 ha.
>
> Stopping saves water but needs **50 more hectares** for the same food, which may mean giving up habitat and stored carbon. "Automatically" is not justified. You would need to know what the water source can spare and what the extra land is now.

**Ready to move on?** You should be able to explain the two lines in your own words and solve question 3 without looking back. If the subtraction feels unclear, return to the sponge, then redo Example 1.

---

### Retention Anchors

**Primitives**

- **Root zone:** the soil the roots reach.
- **Field capacity:** the level left after free drainage.
- **Wilting point:** the level below which roots cannot get enough.
- **Plant-available water:** (FC − WP) × root depth.

**Causal edges**

- Room below FC → rain can add to the store.
- No room → extra water drains or stays out.
- Deeper roots or a wider FC to WP gap → larger usable store.
- Larger usable store → more dry days before WP, at the same rate of loss.

**Refuted**

- ✗ All water in moist soil is available. ✓ Only water above WP, within root reach, can be used.
- ✗ Rain on full soil is saved. ✓ The drained store does not rise above FC.

**Next:** you can now compute the size of the bucket from given numbers. The next unit asks **why different soils have different numbers**.
