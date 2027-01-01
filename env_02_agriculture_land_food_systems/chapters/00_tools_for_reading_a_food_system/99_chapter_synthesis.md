## Chapter 0 Synthesis: Tools for Reading a Food System

The chapter comes down to a short routine: **name the unit, name the baseline, follow the flows, find the limit, then check who can reach the food and whether the choice pays.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    U["Units and rates: per what?"] --> C["Fair comparisons: compared with what?"]
    U --> W["Water on a field: depth and area give volume"]
    W -->|"is one input to"| H["Harvest: tonnes, food energy, protein"]
    S["Stocks and flows: soil and stores"] -->|"supply or limit"| H
    S -->|"linked over time create"| L["Loops, delays, bottlenecks"]
    P["First script: name and compute"] --> T["Time-stepping code"]
    S -->|"is simulated by"| T
    L -->|"shifting limits help explain"| R["Response curves: diminishing returns"]
    R -->|"extra harvest"| M["Price, cost, margin"]
    M -->|"shapes how much input is bought"| W
    H -->|"must travel through"| N["Supply networks: who can reach what"]
    L -->|"capacity and repair time affect"| N
    C -->|"tests claims about"| H
    C -->|"tests claims about"| N
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure mode |
| --- | --- | --- | --- |
| **A: Total** / **B: Rate** | You ask how much altogether | You compare cases of different size | "Less per plot, so less in total" |
| **A: Per hectare** / **B: Per tonne of food** | Land is what you are asking about | You compare methods for the same harvest | A saving per hectare hides the need for more land |
| **A: Depth (mm)** / **B: Volume (m³)** | Describing water on any size of area | Totalling water over a known area | Treating mm as a total amount |
| **A: Tonnes** / **B: Food energy and protein** | Moving and storing food | Asking how well it feeds people | "Heavier harvest, so more food value" |
| **A: Stock** / **B: Flow** | Amount held at a moment | Amount moving per span of time | "Less is coming in, so the store is shrinking" |
| **A: Bottleneck** / **B: Chokepoint** | Something limits *how much* gets through | A failure leaves a place with *no route* | Adding capacity away from the limit, or assuming any backup is big enough |
| **A: Reinforcing loop** / **B: Balancing loop** | A change feeds more of the same change | A change triggers a response against it | Ignoring delay, then overshooting |
| **A: Diminishing returns** / **B: Falling output** | Output still rises, by less each step | Output actually goes down | Reading "smaller gain" as "loss" |
| **A: Revenue** / **B: Margin** | Money from sales | Money left after costs | "Biggest harvest, so biggest profit" |
| **A: Before the loop** / **B: Inside the loop** | A value is set once | A value changes on each pass | Resetting the stock every time |

### Interleaved Practice Set

Try each one on paper before opening the answer.

> [!question] Problem 1: The water-saving method
>
|  | Field A | Field B |
| --- | --- | --- |
| Area | 2 ha | 3 ha |
| Water received | 900 mm | 700 mm |
| Total harvest of the same crop | 10 t | 12 t |
>
> Someone says, "B's method saves a lot of water." How far do the figures support this?

> [!check]- Answer & Why
>
|  | Field A | Field B |
| --- | --- | --- |
| Water per hectare | 9,000 m³ | 7,000 m³ |
| Total water | 18,000 m³ | 21,000 m³ |
| Harvest per hectare | 5 t | 4 t |
| Water per tonne | 1,800 m³ | 1,750 m³ |
>
> - **Per hectare,** B receives about 22% less water than A.
> - **Per tonne,** B uses only about 3% less.
> - **For the same 60 t,** A needs 12 ha and 108,000 m³. B needs 15 ha and 105,000 m³, so it uses 25% more land than A.
>
> The "lot of water" saving mostly disappears when you compare the same harvest. Two fields also cannot show that the method *caused* the difference, because soil, weather or seed may differ.

> [!question] Problem 2: The road is out  
> A town stores 48 t of rice and eats 15 t a week. Its only road fails and will take 6 weeks to repair. A boat can bring 6 t a week.
>
> 
>
```python
stock = 48
week = 0
while week < 6:
    week = week + 1
    stock = stock + 6 - 15
    print(week, stock)
```
>
> 1. What does the script print, and what does the last value mean?
> 2. How much must the boat carry each week to last the 6 weeks?
> 3. Using 3.6 million kcal per tonne of rice and 2,100 kcal per person per day, how many person-days is the shortfall?

> [!check]- Answer & Why
>
> 1. The balances are **39, 30, 21, 12, 3, −6**. A store cannot hold −6 t. It means the town is **6 t short** in week 6. The script runs, but it does not stop the stock at zero.
> 2. The six weeks need 6 × 15 = 90 t. The store covers 48 t, leaving 42 t, so the boat must carry **7 t a week**.
> 3. 6 × 3,600,000 ÷ 2,100 ≈ **10,300 person-days**.
>
> The boat is a backup route, but it is too small. The town is connected and still short.

> [!question] Problem 3: How many bags?  
> Rice sells for $200 per tonne. Fertiliser costs $40 per bag. Other costs are $600 per hectare. Other conditions stay the same.
>
| Bags per hectare | 0 | 2 | 4 | 8 |
| --- | --- | --- | --- | --- |
| Harvest (t per hectare) | 2.0 | 3.0 | 3.6 | 4.0 |
>
> 1. Which of these levels gives the best margin? Is it a profit?
> 2. What changes if rice falls to $100 per tonne?

> [!check]- Answer & Why  
> Divide by the size of each step. The extra harvest per extra bag is **0.5, 0.3, then 0.1 t**, which shows diminishing returns.
>
| Step | Extra revenue | Extra cost | Worth it? |
| --- | --- | --- | --- |
| 0 → 2 bags | $200 | $80 | Yes |
| 2 → 4 bags | $120 | $80 | Yes |
| 4 → 8 bags | $80 | $160 | No |
>
> 1. **4 bags** is best. The margin is 720 − 160 − 600 = **−$40**, which is still a loss, though smaller than the −$200 with no fertiliser.
> 2. The step from 2 to 4 bags now earns $60 and costs $80, so **2 bags** is best. The margin there is 300 − 80 − 600 = **−$380**. Choosing the best input level cannot rescue every price.

> [!question] Problem 4: "Back to normal"  
> A hill town's rice cost $50 a bag. After its bridge washed out, the price rose 40%. After repair, it fell 40%. The province's total harvest was 10% higher than last year.
>
> 1. Is the price back to normal?
> 2. Does the larger harvest show that the town had enough food during the break?

> [!check]- Answer & Why
>
> 1. No. $50 × 1.4 = $70, and $70 × 0.6 = **$42**. That is 16% below the starting price, because the fall was measured from a higher baseline.
> 2. No. The provincial total does not show that food could **reach** the town, that local stores lasted, or that people could **pay**. You would need the town's inflows, store level and prices over the same period, compared with a similar period without a break.

### Novel Transfer Challenge

> [!question] The fishing village  
> Boats land 3 t of fish a day. Each tonne sent to the city needs 1 t of ice, and the village ice plant makes 2 t a day. One truck can carry **5 t a day, fish and ice combined**.
>
> City fish sells for $1,000 per tonne. Fish left behind sells locally for $200 per tonne, and assume all of it finds a buyer.
>
> Choose between:
>
> - **Option A:** more boats, landing 1 t more fish a day, for an extra $300 a day.
> - **Option B:** a bigger ice plant, making 1 t more ice a day, for an extra $250 a day.
>
> Which is the better choice, and what limits the village afterwards? What would you still want to know?

> [!check]- Answer & Why  
> **Now:** ice is the bottleneck. The village sends 2 t to the city and sells 1 t locally, for revenue of **$2,200** a day.
>
> **Option A:** there is still ice for only 2 t. Revenue is 2,000 + (2 × 200) = $2,400. That is $200 extra for $300 more cost, so the margin **falls by $100**.
>
> **Option B:** there is now ice for 3 t, but 3 t of fish plus 3 t of ice is 6 t, which is too much for the truck. It can take only **2.5 t of fish and 2.5 t of ice**. Revenue is 2,500 + (0.5 × 200) = $2,600. That is $400 extra for $250 more cost, so the margin **rises by $150**.
>
> **Choose B.** The truck then becomes the bottleneck. If you skipped the truck limit, you would have expected a gain of $550.
>
> **Still to find out:**
>
> - Do city prices hold when more fish arrives?
> - What happens if the road fails?
> - Is the ice plant's extra half tonne of capacity needed at all?
> - Can the fish stock in the sea support current or larger catches? A positive margin does not answer that.
