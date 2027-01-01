## Rain on a field: hectares, millimetres and cubic metres

### Advance Organizer

A dry week hits a farming district. A headline says, "Relief: 15 mm of rain fell yesterday." One farmer grows vegetables on a small plot, and another grows rice on a field twenty times larger. Was it enough, and how much water did each one get?

Food problems do not always start on the field. In 2008, the world price of rice roughly tripled within months, even though world harvests were at or near record levels. Export bans and panic buying did much of the damage. So when someone blames a food crisis on water, you need to be able to check the water yourself.

**Goal:** turn any depth of rain or added water into an amount of water you can count, and work backwards from an amount to a depth.

**What you already have:** a *rate* is an amount per something (pesos per kilogram, litres per minute). Units cancel when you multiply or divide, which lets you check your working.

**When this applies:** you know the area of a piece of ground and either the depth of water on it or the amount of water spread across it.

> [!question] Entry Prediction  
> Two fields get the same rain. A gauge at each reads 20 mm. One field is ten times the size of the other. A neighbour says, "Both got 20 mm, so both got the same amount of water."
>
> Is the neighbour right? Commit to an answer and a reason before opening.

> [!check]- Answer & Why  
> No. Both got the same **depth**, but the larger field got **ten times as much water**. The 20 mm tells you how deep the water would stand. It says nothing about how far that layer stretches. To get an amount of water, you need the area too.

### Conceptual Why + Worked Example

#### Idea 1: millimetres of rain are a depth

Put an empty, straight-sided, flat-bottomed can in the open before it rains. Afterwards, measure how deep the water is. That depth is the rainfall. A millimetre (mm) is one thousandth of a metre, about the thickness of a coin.

A wider can catches more water, but it also spreads that water over a wider bottom. The depth comes out the same. This is why one small gauge can describe rain over nearby ground.

So "20 mm of rain" means that the water would stand 20 mm deep on flat ground **if none soaked in, ran off or dried up**.

In the picture below, the **same depth** covers a **small field** and a **field four times larger**. Collected up, the small one fills **one tank** and the large one fills **four tanks**.

<!-- tapestry-visual:start id=ch00.it03.v1 -->
![A small field and a field four times larger hold water of equal depth. The water from the small field fills one tank, while the water from the large field fills four identical tanks.](Attachments/ch00_it03_v1.jpg)
*Same depth of water, four times the area, four times the water.*
<!-- tapestry-visual:end id=ch00.it03.v1 -->

#### Idea 2: a hectare is an area

A **square metre** (m²) is a square 1 m on each side. A **hectare** (ha) is 10,000 m², the area of a square 100 m on each side. It is a bit less than one and a half football pitches.

A hectare does not have to be square. Each of these rectangles is exactly 1 ha:

| Length | Width | Area |
| --- | --- | --- |
| 100 m | 100 m | 10,000 m² = 1 ha |
| 200 m | 50 m | 10,000 m² = 1 ha |
| 500 m | 20 m | 10,000 m² = 1 ha |

To change square metres into hectares, divide by 10,000. A field 150 m by 80 m is 12,000 m², which is 1.2 ha.

#### Idea 3: volume is depth times area

*Volume* is how much space something fills. We count large amounts of water in **cubic metres** (m³). One cubic metre is a box 1 m long, 1 m wide and 1 m high, and it holds 1,000 litres.

A layer of water is a very flat box, so its volume is its area multiplied by its depth. **Both must be measured in metres first.**

Take 1 mm of water over 1 ha:

- The area is $10{,}000\ \text{m}^2$.
- The depth is $1\ \text{mm} = 0.001\ \text{m}$. We convert so that metres multiply with metres.
- The volume is:

$$
10{,}000\ \text{m}^2 \times 0.001\ \text{m} = 10\ \text{m}^3
$$

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 280" width="100%" role="img">   
<title>(svg_diagram) One millimetre of water over one hectare is ten cubic metres</title>   
<polygon points="130,150 430,150 530,70 230,70" fill="``#3b82f6``" fill-opacity="0.25" stroke="currentColor" />   
<polygon points="130,150 430,150 430,162 130,162" fill="``#3b82f6``" fill-opacity="0.55" stroke="currentColor" />   
<polygon points="430,150 530,70 530,82 430,162" fill="``#3b82f6``" fill-opacity="0.4" stroke="currentColor" />   
<text x="330" y="115" text-anchor="middle" font-size="17" fill="currentColor">1 ha = 10,000 m²</text>   
<text x="280" y="184" text-anchor="middle" font-size="15" fill="currentColor">100 m</text>   
<text x="492" y="136" font-size="15" fill="currentColor">100 m</text>   
<line x1="105" y1="156" x2="130" y2="156" stroke="currentColor" />   
<text x="100" y="161" text-anchor="end" font-size="15" fill="currentColor">1 mm deep</text>   
<text x="320" y="228" text-anchor="middle" font-size="17" fill="currentColor">Water in this thin layer: 10 m³</text>   
<text x="320" y="255" text-anchor="middle" font-size="13" fill="currentColor">Thickness exaggerated, not to scale</text>   
</svg>

**Check it a second way.** On just 1 m², a 1 mm layer is $1 \times 0.001 = 0.001\ \text{m}^3$, which is 1 litre. A hectare has 10,000 of those squares, giving 10,000 litres, or 10 m³. Both routes agree.

#### The reusable rule

You have found a rate: **10 m³ for each millimetre on each hectare.**

$$
\text{volume in m}^3 = 10 \times \text{depth in mm} \times \text{area in ha}
$$

The units cancel as they did with other rates:

$$
\frac{10\ \text{m}^3}{\text{mm} \times \text{ha}} \times \text{mm} \times \text{ha} = \text{m}^3
$$

To go backwards, rearrange the rule:

$$
\text{depth in mm} = \frac{\text{volume in m}^3}{10 \times \text{area in ha}}
$$

#### Worked example

A rice field of 2.5 ha should receive 50 mm of water this week. Rain supplies 18 mm. A pump can deliver 40 m³ each hour. How long must it run? Assume all the water stays on the field.

| Step | Working | Why this step |
| --- | --- | --- |
| 1. Find the missing depth | $50 - 18 = 32$ mm | The pump only has to supply what rain did not |
| 2. Turn depth into volume | $10 \times 32 \times 2.5 = 800$ m³ | A pump delivers volume, so depth alone is not enough |
| 3. Turn volume into time | $800 \div 40 = 20$ hours | m³ divided by m³ per hour leaves hours |

**Sense check:** 1 mm on this field is 25 m³, and 32 lots of 25 is 800.

### Faded Example

> [!question] Finish the working  
> A field is 300 m by 200 m. A pond holds 900 m³ of usable water. The farmer wants to give the field 40 mm. Assume nothing is lost.
>
> **Step 1 (done for you):** area $= 300 \times 200 = 60{,}000$ m², which is $60{,}000 \div 10{,}000 = 6$ ha.
>
> **Step 2:** one millimetre on this field needs ______ m³.
>
> **Step 3:** the pond can supply a depth of ______ mm.
>
> **Step 4:** the farmer is still short by ______ m³.

> [!check]- Answer & Why  
> **Step 2:** $10 \times 1 \times 6 = 60$ m³. Each of the 6 hectares needs 10 m³ for each millimetre.
>
> **Step 3:** $900 \div 60 = 15$ mm. You are asking how many 1 mm layers fit into the pond's water.
>
> **Step 4:** the missing depth is $40 - 15 = 25$ mm, so the missing volume is $25 \times 60 = 1{,}500$ m³.
>
> A pond that sounds large covers less than half of this one application.

### Boundary Conditions & Failure Modes

The rule is exact geometry. The trouble comes from what you assume the water does.

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Water runs off, dries up or soaks below the roots | Water that arrived is more than water the crop used | Say "water applied", not "water used by the crop" |
| Canals or pipes leak | The source must supply more than reaches the field | Ask where the volume was measured |
| Rain is patchy | One gauge may not represent a large area | Look for several gauges |
| Only part of the farm is watered | Using the whole farm area overstates the volume | Use the watered area |

#### Less water per hectare is not automatically less water

These numbers are invented to show the trap. Method B uses 20% less water on each hectare, but also harvests less.

| Per hectare, per season | Method A | Method B |
| --- | --- | --- |
| Water depth | 1,000 mm | 800 mm |
| Water volume | 10,000 m³ | 8,000 m³ |
| Harvest | 100 sacks | 70 sacks |
| Water for each sack | 100 m³ | about 114 m³ |

To get 100 sacks using Method B, you need about 1.43 ha and about 11,400 m³ of water. That is **more land and about 14% more water** than Method A.

This does not make low-water methods bad. If Method B harvested 90 sacks, it would need only about 89 m³ per sack and would beat A on water. Compare for the **same harvest**, and check what else changed, such as soil, weather or crop type.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A vegetable plot of 0.8 ha needs 45 mm of water this week. The rain gauge shows 12 mm. A pump delivers 24 m³ per hour. Assuming no losses, how long should it run?

> [!check]- Answer & Why  
> **11 hours.**
>
> - Missing depth: $45 - 12 = 33$ mm, because rain already supplied part of it.
> - Volume: $10 \times 33 \times 0.8 = 264$ m³, because the pump delivers an amount of water, not a depth.
> - Time: $264 \div 24 = 11$ hours.
>
> If you got 13.75 hours, you probably left out the area of 0.8 ha.

> [!question] Transfer: test a claim  
> An announcement says: "Drought over for our farmers. We are releasing 2,000,000 m³ of stored water to 50,000 hectares." Suppose the crops need about 40 mm each week. Does the claim hold up?

> [!check]- Answer & Why  
> **No, not on these figures.**
>
> $$
> \text{depth} = \frac{2{,}000{,}000}{10 \times 50{,}000} = 4\ \text{mm}
> $$
>
> Spread evenly, the release is 4 mm, which is one tenth of one week's need. The large number sounds impressive because it has not been divided by the large area.
>
> It could still matter if it went only to a much smaller area, or arrived alongside rain. Those are the questions to ask. Leaks on the way would make the depth reaching fields even smaller.

### Retention Anchors

**Decision triggers**

- You see "mm" of water: ask **"over what area?"**
- You see a large number of m³: divide by the area and **read it as a depth**.
- You see "saves water": ask **"per hectare, or for the same harvest?"**

**What never changes**

- 1 ha = 10,000 m²
- 1 mm on 1 m² = 1 litre
- 1 mm on 1 ha = 10 m³

**Common traps**

- Treating a depth as a total amount of water.
- Multiplying square metres by millimetres without converting to metres.
- Assuming all the water that arrives is used by the crop.
- Using a water calculation to explain a price rise that may come from trade, transport or buying behaviour.

Next, you move from the water put onto a field to what comes off it at harvest.
