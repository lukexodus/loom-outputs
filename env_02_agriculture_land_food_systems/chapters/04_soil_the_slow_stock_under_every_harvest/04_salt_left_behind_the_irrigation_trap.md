## Salt left behind: the irrigation trap

### Advance Organizer

**Where you are.** This chapter treats soil as a slow stock under every harvest. This unit follows one thing that can build up in that stock: **salt**.

**Refreshers**

- **Daily water ledger (ch02.it04):** the change in soil water equals water coming in minus water going out.
- **Flood or drip (ch02.it06):** each applied litre is transpired, evaporated, run off or drained deep.
- **Pumping faster than rain refills (ch02.it07):** an aquifer's water table falls when more is taken out than is recharged.
- **Bank account (ch00.it05):** a stock changes only through its inflows and outflows.

**Problem solved.** Irrigation can raise a harvest greatly and then, years later, damage the field that produces it. You will be able to say why, estimate how fast, and judge proposed fixes.

> [!question] Entry Prediction  
> A dry-country field gets no rain. For 10 years it is irrigated with fresh water that tastes fine to drink, in exactly the amount that the crop and soil surface give off as vapour. How much salt has collected in the field?
>
> **A.** Essentially none, because the water was fresh  
> **B.** A trace, which the crop uses up  
> **C.** Many tonnes on each hectare
>
> Commit to one answer and one reason before opening.

> [!check]- Answer & Why  
> **C.** "Fresh" means *little* salt, not *no* salt. The field receives a very large volume of water, and the water leaves as vapour while nearly all the salt stays. With the numbers used below, the total is about 24 tonnes per hectare.
>
> If you chose **A**, you judged by concentration and left out volume. If you chose **B**, note that crops generally take up only a small part of the salt supplied.

### Concrete-to-Abstract Model

#### A district that gained land, then lost some

This is a made-up district that needs 900 tonnes of wheat a year. Land needed is demand ÷ yield.

| Period | Yield (t/ha) | Land needed (ha) |
| --- | --- | --- |
| Rain only | 1.5 | 600 |
| New canal, early years | 4.5 | 200 |
| Years later, white crust appearing | 3.0 | 300 |

The canal spared 400 hectares. Later, 100 of those hectares are needed again.

Farmers first add more nitrogen fertilizer, but the yield barely responds. The **limiting factor** has shifted: the roots are now struggling to get water, even from moist soil, because salty water is harder for them to draw in.

#### Term 1: Salinisation

**Salinisation** is the build-up of salts in the root zone until they hold back plant growth. "Salts" here means dissolved minerals of several kinds, table salt among them.

You have seen the basic idea in a kettle: water leaves as vapour, and a mineral crust stays behind. A field differs in one important way. It has a bottom, so liquid water can carry dissolved minerals out downward.

#### Term 2: Waterlogging from a rising water table

Canal water that drains below the roots does not disappear. It adds to the water table. This is the reverse of the falling aquifer in ch02.it07.

Suppose 200 mm drains down each year, but only 100 mm can flow away underground. The extra 100 mm stays. Soil already holds some water, so assume only 0.2 (one fifth) of its volume is still empty and able to fill:

$$
\text{rise per year}=\frac{100\text{ mm}}{0.2}=500\text{ mm}=0.5\text{ m}
$$

A water table starting 12 m down gets to 2 m down after $(12-2)/0.5=20$ years. That is a long **delay** in which everything can look fine.

**Waterlogging** means the soil around the roots stays filled with water. It does two kinds of harm:

1. Roots need air, and the water pushes it out of the pores.
2. Water **wicks upward** from the shallow water table, as it climbs into a paper towel. It evaporates near the surface and leaves its salt there. This water is often saltier than the canal water.

In the picture below, follow the **rising water table** from left to right until **wicking upward** reaches the **root zone** and a **salt crust** forms.

<!-- tapestry-visual:start id=ch04.it04.v1 -->
![Three soil cross-sections over time. The water table rises from deep below a healthy crop into the root zone, water moves upward and evaporates, and a white salt crust forms above weakened plants.](Attachments/ch04_it04_v1.jpg)
*Over the years the water table climbs, water wicks up, and evaporation leaves salt behind.*
<!-- tapestry-visual:end id=ch04.it04.v1 -->

#### Term 3: Drainage and salt flushing

**Salt flushing** means applying more water than the crop and soil surface give off, so the surplus carries salt down below the roots.

**Drainage** here means giving that salty water a way out: natural underground flow, ditches, buried perforated pipes or pumped wells.

You need both. Flushing without an exit raises the water table.

In Pakistan's Indus basin, long canal irrigation raised water tables and left large areas waterlogged and salty. From around 1960, public projects installed pumped wells to pull the water table down.

#### The structure

```mermaid
flowchart TD
    I["Irrigation: water plus a little salt"] --> R["Root zone: water stock and salt stock"]
    R -->|"vapour: water only"| A["Air"]
    R -->|"drainage: water plus salt"| T["Water table"]
    T -->|"drains or underground outflow"| O["Downstream: water plus salt"]
    T -->|"if near the roots: wicking brings water and salt back"| R
```

#### The invariant

$$
\text{change in root-zone salt}=\text{salt in}-\text{salt out}
$$

**Vapour removes water but no salt.** Salt mainly leaves the root zone dissolved in liquid water. The small amount removed inside harvested plants is ignored here.

### Worked → Faded Practice + Misconception Repair

#### Worked Example 1: How much salt arrives?

A field gets 1,000 mm of water in a year, carrying 0.3 grams of salt per litre (g/L).

**Step 1: Turn depth into volume**, because concentration is per litre. One millimetre over one hectare is 10,000 L. So 1,000 mm is 10,000,000 L.

**Step 2: Multiply by concentration**, so that litres cancel.

$$
10{,}000{,}000\text{ L}\times0.3\frac{\text{g}}{\text{L}}=3{,}000{,}000\text{ g}
$$

**Step 3: Convert to a readable unit.** This is 3 tonnes of salt on one hectare in one year.

**Shortcut:** salt (kg/ha) = water (mm) × concentration (g/L) × 10.

#### Worked Example 2: Add salt to the water ledger

The script uses yearly steps. Each year it adds the incoming salt, mixes it into the root-zone water, and lets the surplus water carry away its share.

```python
crop_use = 800        # mm per year given off as vapour (leaves and soil)
held = 200            # mm of water the root zone holds at field capacity
salt_in_water = 0.3   # g per litre in the irrigation water

for irrigation in [800, 1000]:
    salt = 0.0                          # kg per hectare in the root zone
    drainage = irrigation - crop_use    # water ledger: the surplus
    print("Irrigation:", irrigation, "Drainage:", drainage)
    for year in range(1, 11):
        salt = salt + irrigation * salt_in_water * 10   # salt arrives
        salt = salt * held / (held + drainage)          # salt leaves by drainage
        conc = salt / (held * 10)                       # g per litre
        print(year, round(salt), round(conc, 2))
```

`crop_use` changes the water line but carries no salt term. That is the key idea written as code.

The model assumes no rain, a well-mixed root zone, salt that stays dissolved, and an open exit for drainage.

| Year | 800 mm: salt kg/ha | 800 mm: g/L | 1,000 mm: salt kg/ha | 1,000 mm: g/L |
| --- | --- | --- | --- | --- |
| 1 | 2,400 | 1.2 | 1,500 | 0.75 |
| 2 | 4,800 | 2.4 | 2,250 | 1.12 |
| 5 | 12,000 | 6.0 | 2,906 | 1.45 |
| 10 | 24,000 | 12.0 | 2,997 | 1.5 |

With no drainage, salt climbs every year. With 200 mm of drainage, it levels off where salt out equals salt in. This is a **feedback loop**: saltier root-zone water makes each millimetre of drainage carry away more salt.

#### Worked Example 3: How much flushing water?

Keep the root zone at 1.5 g/L, with 800 mm crop use and 0.3 g/L irrigation water. Let $D$ be drainage in mm.

**Step 1: Set salt in equal to salt out**, because we want the stock to stop changing. Irrigation must be $800+D$.

$$
(800+D)\times0.3=D\times1.5
$$

**Step 2: Solve.** $240+0.3D=1.5D$, so $240=1.2D$ and $D=200$ mm.

**Step 3: State the total.** Apply 1,000 mm, and make sure the 200 mm has somewhere to go.

#### Faded Practice

> [!question] Your turn  
> The canal water is now 0.6 g/L. Crop use is still 800 mm, and the root zone must stay at 2.2 g/L.
>
> 1. $(800+D)\times\_\_\_=D\times\_\_\_$
> 2. Find $D$ and the total irrigation.
> 3. The water table is 8 m down. All of $D$ reaches it, nothing flows away, and the empty share is 0.2. How long until it is 2 m down?

> [!check]- Answer & Why
>
> 1. $(800+D)\times0.6=D\times2.2$. Salt arrives with *all* the irrigation water but leaves only with the drainage.
> 2. $480=1.6D$, so $D=300$ mm and irrigation is **1,100 mm**. Saltier supply water needs a bigger flush, even with a more tolerant limit here.
> 3. The rise is $300/0.2=1{,}500$ mm, or 1.5 m a year. The time is $(8-2)/1.5=$ **4 years**. Flushing solves the salt problem briefly and creates a waterlogging problem unless drains are added.

#### Misconception Repair: "Fresh water cannot make land salty"

**Why it seems right:** the water does not taste salty, and the first harvests may be excellent.

**Why it is wrong:** a small concentration times a huge volume is a large mass. Evaporation and transpiration remove the water and leave nearly all of that mass behind or around the roots.

**A second trap: "Less water is always the greener choice."** In the script, 800 mm saves 200 mm each year compared with 1,000 mm. Yet its salt keeps rising. If yield falls, meeting the same demand takes more land.

Drip irrigation can reduce waste and slow water-table rise. It can also leave salt collecting at the edges of each wetted patch. It may still need occasional rain or a planned flush.

### Exit Check (Production & Transfer)

> [!question] Explain and apply  
> **1. Explain.** In your own words, trace how a field watered from a fresh river can end up with a salt crust.
>
> **2. Subsidy.** A flat district has a water table 6 m down and no drains. Farmers apply 900 mm, of which 700 mm leaves as vapour. Natural underground flow removes 100 mm a year. The government makes canal water free, and use rises to 1,100 mm. The empty share is 0.2. How does the time to reach 2 m down change?
>
> **3. Claim.** "Our drip farm applies exactly the 800 mm our crops use, from a 0.4 g/L river. Nothing is wasted, so the soil is safe." There is no rain. Evaluate it.

> [!check]- Answer & Why  
> **1.** River water brings a little dissolved salt. Vapour takes away water but not salt, so the salt stock grows unless drainage removes as much as arrives. If surplus water raises the water table near the roots, wicking also carries groundwater salt to the surface.
>
> **2.** *Before:* drainage is $900-700=200$ mm. The net gain is 100 mm, so the rise is 0.5 m a year, and the 4 m gap closes in **8 years**.  
> *After:* drainage is $1{,}100-700=400$ mm. The net gain is 300 mm, so the rise is 1.5 m a year, and the gap closes in **under 3 years**.  
> Free water weakens the reason to hold back. The estimate assumes all drainage reaches the water table and outflow stays at 100 mm. Useful responses include charging for water or limiting it, and building drainage.
>
> **3.** The claim fails. Drainage is zero, and salt arrives at $800\times0.4\times10=3{,}200$ kg per hectare each year. "No wasted water" does not mean "no added salt." The farm needs periodic flushing water, an exit for it, and repeated checks of root-zone salt.

### Retention Anchors

**Core primitives**

- **Salinisation:** salt building up in the root zone until it limits growth
- **Waterlogging:** roots sitting in water-filled soil, here because the water table has risen
- **Flushing and drainage:** surplus water moves salt down, and an exit takes it away

**Causal edges**

- Irrigation → adds water and salt
- Evaporation and transpiration → remove water → salt is left behind
- Surplus with an exit → salt leaves the root zone → it arrives somewhere downstream
- Surplus without enough exit → water table rises → waterlogging and upward salt movement

**Boundary conditions**

- Enough rain with free drainage can flush salt naturally.
- Crops differ in salt tolerance. Barley, for example, tolerates far more than beans.
- A deep water table lowers the risk from wicking, but salt brought by irrigation can still build up.
- Drainage moves the salt problem unless the salty water has an acceptable destination.
- A low yield may have other causes. Measure root-zone salt before blaming it.

**One line to keep:** *water can leave as vapour, but salt cannot leave with it.*
