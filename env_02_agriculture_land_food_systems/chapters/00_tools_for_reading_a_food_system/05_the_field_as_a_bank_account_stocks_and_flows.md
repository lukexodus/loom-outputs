## The field as a bank account: stocks and flows

**Quick refresher:** a **rate** is an amount per something, such as 300 cubic metres (m³) of water per month. Multiply it by the number of months and the "per month" cancels, leaving an amount.

### Advance Organizer

You are building tools for reading a food system. This one answers a basic question: **is a supply of something building up or running down?**

Farms and food systems depend on stored things: water in a pond, grain in a silo (a tall storage container), nutrients in soil. News reports often mention only what is arriving, such as "rainfall is down" or "the harvest was large". Neither tells you what is happening to the store.

For example, in several of the years before the 2007–08 world food crisis, the world used more grain than it harvested, and grain reserves ran down. This was one of several causes of the crisis. To spot that kind of trouble, you have to compare what comes in with what goes out.

> [!question] Entry Prediction  
> A village grain store starts the year holding 500 tonnes. Last year, 300 tonnes were delivered into it. This year, only 260 tonnes will be delivered. People will take out 240 tonnes this year, and nothing else enters or leaves.
>
> By the end of the year, will the store hold **more**, **less** or **the same** as at the start? Commit to an answer before opening the box.

> [!check]- Answer & Why  
> **More.** The store ends at $500 + 260 - 240 = 520$ tonnes.
>
> Deliveries fell compared with last year, but they are still larger than what is taken out. The store compares this year's "in" with this year's "out". Last year's deliveries are already counted inside the starting 500 tonnes.

### Intuition to Formalism

#### 1. Concrete: a farm pond

A farmer keeps a pond to **irrigate** (water the crops by pipe or channel). It holds 800 m³ on the first of the month.

During the month, rain and a small stream add water. The farmer pumps some out. Some also **evaporates** (turns into vapour and leaves into the air), and some **seeps** (soaks out through the bottom).

<!-- tapestry-visual:start id=ch00.it05.v1 -->
![Cutaway of a farm pond. Rain and a stream carry water in. Irrigation, evaporation and seepage carry water out.](Attachments/ch00_it05_v1.jpg)
*One store of water, with two ways in and three ways out.*
<!-- tapestry-visual:end id=ch00.it05.v1 -->

Two words name the parts of this picture:

- A **stock** is the amount held at one moment. "The pond holds 800 m³ today" is a stock.
- A **flow** is the amount moving into or out of the stock over a span of time. "The stream brings 200 m³ per month" is a flow.

A quick test: you could measure a stock from a single snapshot. To measure a flow, you have to watch for a while.

A bank account works the same way: the balance is the stock, deposits are inflows and withdrawals are outflows. The comparison has limits. A bank account may be allowed to go below zero, but a pond cannot hold less than no water. A pond also loses water to the air even when the farmer does nothing.

#### 2. Representational: the same pond with numbers

```mermaid
flowchart LR
    R["Rain in: 100 m³ per month"] --> P[("STOCK: pond water<br/>starts at 800 m³")]
    S["Stream in: 200 m³ per month"] --> P
    P --> I["Irrigation out: 450 m³ per month"]
    P --> E["Evaporation out: 30 m³ per month"]
    P --> L["Seepage out: 20 m³ per month"]
```

| Step | Calculation | Result |
| --- | --- | --- |
| Total in | $100 + 200$ | 300 m³ |
| Total out | $450 + 30 + 20$ | 500 m³ |
| Change | $300 - 500$ | −200 m³ |
| Stock at month end | $800 - 200$ | **600 m³** |

#### 3. Abstract: the rule

$$
\text{change in stock} = \text{total inflow} - \text{total outflow}
$$

$$
\text{end stock} = \text{start stock} + \text{change in stock}
$$

This rule is called a **mass balance**. It is an accounting of material: what entered, what left, and therefore what must have changed. (For water we usually count volume instead of mass, which works well for farm water.)

- If in is **greater than** out, the stock **rises**.
- If in **equals** out, the stock **holds steady**.
- If in is **less than** out, the stock **falls**.

### First-Principles Mechanism & Misconceptions

#### Why the rule works

Water, grain and nutrient atoms do not appear from nowhere or vanish. Anything in the store now was either there before or came in since. Anything missing must have gone out.

To use the rule correctly:

1. **Draw a boundary.** Say exactly what counts as "inside", such as "this pond". Moving grain between two bins inside the same store is not a flow.
2. **Match substance, units and time span.** Do not subtract tonnes per week from tonnes per year.
3. **Count every crossing.** If your calculated change disagrees with the measured change, a flow is missing or mismeasured.
4. **Remember what it leaves out.** It tracks amount, not quality. A pond can hold a steady amount of water that is turning salty.

#### Worked example: water in the soil

The soil of a 1 hectare field holds water equal to a depth of 120 mm. This month there are 40 mm of rain and 30 mm of irrigation. Crops and the soil surface give off 90 mm to the air, and 5 mm drains below the reach of the roots. Is the store rising or falling, and by what volume?

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Set the boundary | Soil of this field, down to root depth | Water below the roots has left this store |
| 2. Add inflows | $40 + 30 = 70$ mm | Both cross into the soil |
| 3. Add outflows | $90 + 5 = 95$ mm | Both cross out of it |
| 4. Subtract | $70 - 95 = -25$ mm | The negative sign means falling |
| 5. Find the end stock | $120 - 25 = 95$ mm | Change applies to the starting amount |
| 6. Convert to volume | $0.025 \text{ m} \times 10{,}000 \text{ m}^2 = 250 \text{ m}^3$ | Volume is depth times area |

The field's soil lost 250 m³ of water this month, even though it was both rained on and irrigated.

#### Your turn: nitrogen in the soil

**Nitrogen** is a nutrient that crops need in order to build protein. Soil holds a stock of it.

> [!question] Faded Example  
> One hectare of soil holds 3,000 kg of nitrogen. Each year, fertiliser adds 80 kg and **manure** (animal dung spread on fields) adds 30 kg. The harvest carries away 95 kg. Water draining downward washes out 25 kg (called **leaching**), and 15 kg escapes into the air. Assume there are no other flows.
>
> - Step 1, boundary (done): the soil of this hectare, down to root depth.
> - Step 2, inflows (done): $80 + 30 = 110$ kg per year.
> - Step 3, outflows: ?
> - Step 4, change and direction: ?
> - Step 5, stock after 10 years if the flows stay the same: ?

> [!check]- Answer & Why
>
> - Outflows: $95 + 25 + 15 = 135$ kg per year. The harvest counts because its nitrogen leaves the field.
> - Change: $110 - 135 = -25$ kg per year, so the stock is **falling**.
> - After 10 years: $3{,}000 - (25 \times 10) = 2{,}750$ kg.
>
> One year's loss is less than 1% of the stock, so it is easy to miss. Over 10 years it is about 8%.

#### Misconception 1: "If the inflow is shrinking, the stock must be shrinking"

> [!question] Predict  
> A pond starts with 800 m³. Outflow is 500 m³ every month. Inflow over four months is 700, then 600, then 500, then 400 m³. In which month does the stock **first** fall?

> [!check]- Answer & Why  
> **Month 4.**
>
| Month | Start | In | Out | Change | End |
| --- | --- | --- | --- | --- | --- |
| 1 | 800 | 700 | 500 | +200 | 1,000 |
| 2 | 1,000 | 600 | 500 | +100 | 1,100 |
| 3 | 1,100 | 500 | 500 | 0 | 1,100 |
| 4 | 1,100 | 400 | 500 | −100 | 1,000 |
>
> **Refute:** the inflow shrank every month, yet the stock rose, then held, then fell.
>
> **Repair:** compare this month's inflow with this month's **outflow**, not with last month's inflow. A shrinking inflow slows the rise while it is still above the outflow. The stock falls only once inflow drops below outflow.

The reverse also holds: a growing inflow can go with a falling stock, if the outflow is still larger.

#### Misconception 2: "A large stock can be drawn on indefinitely"

An **aquifer** is an underground layer of rock, sand or gravel that holds water. Water soaking down into it from above is called **recharge**.

> [!question] Predict  
> An aquifer holds 900 million m³. Recharge is 5 million m³ per year, and farmers pump 20 million m³ per year. There are no other flows. Can they keep this up for as long as they like?

> [!check]- Answer & Why  
> **No.** The change is $5 - 20 = -15$ million m³ per year. At that rate the stock would last $900 \div 15 = 60$ years.
>
> **Refute:** 900 million is large, but every year takes a bite that recharge does not replace.
>
> **Repair:** the size of the stock sets **how long** the drawing can last. Inflow minus outflow sets **which way** the stock is moving.
>
> Trouble would probably start before year 60, because wells can fail while some water is still underground.

This happens in real places. In parts of the High Plains aquifer in the central United States, pumping for irrigation far exceeds recharge, and water levels have dropped substantially.

### Contrasting Cases

#### Same rule, different stores

| Case | What catches the eye | In compared with out | Stock |
| --- | --- | --- | --- |
| Village grain store | Deliveries are falling | In still larger | Rises |
| Aquifer above | Store is huge | Out larger | Falls |
| Pond in month 3 | Inflow is falling | Equal | Holds steady |

#### Does lower input mean lower harm?

These are illustrative figures for two farms, in kg of nitrogen per hectare per year.

|  | Farm X: more fertiliser | Farm Y: less fertiliser |
| --- | --- | --- |
| In | 150 | 50 |
| Out in harvest | 110 | 80 |
| Out to water and air | 40 | 10 |
| **Change in soil stock** | **0** | **−40** |

Farm Y sends less nitrogen into water and air, which is a real benefit. It is also running down its soil, by 800 kg per hectare over 20 years if nothing changes.

It harvests less from each hectare too. If the crop contains the same share of nitrogen on both farms, Y needs $110 \div 80 \approx 1.4$ hectares to match the harvest from one hectare of X. That extra land has an ecological cost.

So "uses less fertiliser" does not by itself show a smaller total impact. A different lower-input farm might balance its soil by growing **legumes** (such as beans or clover), which host bacteria that capture nitrogen from the air. You need the flows to know.

#### Non-example: not a mass balance

"The stream brought 20% less water this year than last year, so the pond is emptying."

This compares one inflow with an earlier inflow. It gives a percentage change from a baseline, but it says nothing about the other inflows, the outflows or the stock. The claim might be true, but this evidence cannot show it.

### Exit Check (Unassisted Production)

Answer each one before opening its box.

> [!question] 1. Explain the mechanism  
> In your own words, why must the change in a stock equal total inflow minus total outflow? Why does the starting size not decide the direction?

> [!check]- Answer & Why  
> Material does not appear or vanish, so the amount inside a boundary can change only when material crosses that boundary. The direction depends on whether more crosses in or out. The starting size is where the change begins, and it affects how long a fall can continue.

> [!question] 2. Discriminate  
> (a) Label each as a stock or a flow: grain in a silo; wheat harvested per year; nitrogen in the soil; rain per month.
>
> (b) A report says, "Grain imports fell 30%, so the national reserve must be shrinking." Does that follow?

> [!check]- Answer & Why  
> (a) Grain in a silo: stock. Harvest per year: flow. Soil nitrogen: stock. Rain per month: flow. The flows are amounts per span of time.
>
> (b) It does not follow. Imports are only one inflow. You also need home harvests, eating, animal feed, exports, spoilage and any other flows. Even a smaller total inflow can still exceed the total outflow.

> [!question] 3. Transfer to a new claim  
> A district's aquifer holds 600 million m³. Recharge is 25 million m³ per year, and pumping has been 40 million m³ per year. Farmers switch to **drip irrigation** (pipes that release water slowly near the roots), and pumping drops by 25%. A leaflet says, "The aquifer is now recovering." Check the claim.

> [!check]- Answer & Why  
> New pumping is $40 \times 0.75 = 30$ million m³ per year. The change is $25 - 30 = -5$ million per year, so the aquifer is **still falling**.
>
> The improvement is real: the loss drops from 15 million to 5 million per year. At a constant rate, the stock would last $600 \div 5 = 120$ years instead of $600 \div 15 = 40$. Recovery would need pumping below recharge.
>
> Also check whether recharge stayed at 25. If some of the water pumped before used to soak back down, drip irrigation could reduce that return too.

> [!question] 4. Link back to rates  
> A warehouse holds 1,200 tonnes of rice. It receives 40 tonnes per week and ships out 9 tonnes per day, every day. Is the stock rising or falling? If it is falling, about how long will it last?

> [!check]- Answer & Why  
> First match the time spans: $9 \text{ tonnes per day} \times 7 \text{ days per week} = 63$ tonnes per week. The change is $40 - 63 = -23$ tonnes per week, so the stock is **falling**. It would last $1{,}200 \div 23 \approx 52$ weeks, or about a year, if both flows stay the same.
>
> Comparing 40 with 9 directly would give the wrong direction.

### Retention Anchors

**Primitives**

- **Stock:** the amount held at a moment.
- **Flow:** the amount moving in or out per span of time.
- **Mass balance:** change = in − out, using one boundary, one substance, matching units and the same time span.

**Causal links**

- In greater than out → stock rises.
- In equal to out → stock holds steady.
- In less than out → stock falls.
- For the same steady net loss, a larger stock → lasts longer.

**Refuted misconceptions**

- "Shrinking inflow means shrinking stock." Compare inflow with outflow.
- "A big stock can be drawn on indefinitely." A continuing net loss will use it up.
- "Lower input automatically means lower total impact." Check the soil stock, the losses and the land needed for the same harvest.
