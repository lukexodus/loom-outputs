## Chapter 8 Synthesis: Food Security: From Food Existing to Food Eaten

The chapter follows one question: **food exists, so does it get eaten, by whom, and will that last?**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    S["Shocks: poor harvest, war, flood, blocked trade, lost jobs"]
    H["Harvest"]
    L["Losses and last-mile chokepoints"]
    SI["Stocks and imports"]
    AV["Availability: is food there?"]
    P["Food price"]
    I["Wages, sales and other income"]
    AC["Access: can this household get it?"]
    HD["Health and diet quality"]
    U["Utilisation: does the body benefit?"]
    C["Coping: skip meals, sell assets, borrow"]
    ST["Stability: do availability, access and use last?"]
    D["Diagnosis: compare, split by group, try to disprove"]
    R["Response: food, cash, reserves, trade"]

    H --> L
    L --> AV
    SI --> AV
    S --> H
    S --> L
    S --> P
    S --> I
    AV -->|"scarcity raises"| P
    P -->|"hurts net buyers, can help net sellers"| AC
    I --> AC
    AC --> U
    HD --> U
    AC -->|"when it falls short"| C
    C -->|"can weaken future income"| I
    C -->|"threatens"| ST
    AV -.-> ST
    AC -.-> ST
    U -.-> ST
    D -->|"chooses and revises"| R
    R --> AV
    R --> AC
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when asking | Use the second when asking | What goes wrong if you mix them |
| --- | --- | --- | --- |
| **Availability** vs **Access** | How much food is in this region, compared with what is needed? | Can this household get enough of it? | You send grain to a place with full stalls, while people still lack money. |
| **Access** vs **Utilisation** | Can people obtain food? | Do their bodies benefit from it? | You count calories and miss poor diet quality or illness. |
| **A shortfall today** vs **Instability** | Is there enough now? | Will it hold across seasons and shocks? | A good harvest month hides a hungry season. |
| **Net seller** vs **Net buyer** | Do they sell more kg than they buy? | Do they buy more kg than they sell? | You assume every farmer gains from high prices. |
| **Post-harvest loss** vs **Household waste** | What drops out between harvest and retail? | What is thrown away after it reaches the home? | You fix kitchens when the food is rotting in storage. |
| **Reducing loss** vs **Widening a chokepoint** | Where does food spoil or disappear? | What limits how much can pass through? | You save grain that then waits behind a blocked link. |
| **In-kind food** vs **Cash** | Is food missing, and can sellers not restock? | Is food obtainable, sellers able to restock, and buying power missing? | Cash pushes up prices, or free food undercuts local sellers. |
| **Reserve release** vs **Export ban** | Can stored food bridge a gap until more arrives? | Should food be kept from leaving the country? | A reserve is treated as endless, or a ban's harm to importers is ignored. |

### Interleaved Practice Set

> [!question] 1. The "good news for farmers" headline  
> A farm household sells 300 kg of rice a year and buys 500 kg. The price rises from 20 to 30 coins per kg, and its farm costs rise by 1,000 coins. Before the change, it had 2,000 coins to spare each year. Assume that buying and selling prices are the same, and that amounts, other income and bills stay fixed.
>
> A headline says, "High rice prices are good news for farmers." What happens to this household, and which food security tests are now at risk?

> [!check]- Answer & Why  
> It sells 300 kg and buys 500 kg, so its net sales are −200 kg.
>
> $$
> \text{change in spare} = (-200 \times 10) - 1{,}000 = -3{,}000
> $$
>
> Its spare money goes from **+2,000 to −1,000**.
>
> - **Access** is at risk because the household is now 1,000 coins short.
> - **Stability** is at risk if it copes by selling tools or animals.
> - **Utilisation** may suffer if it switches to a less varied diet, but the facts given do not show this.
>
> The household grows food and is still harmed, because it is a net buyer.

> [!question] 2. The new grain store  
> A district harvests 1,000 t of grain. Drying keeps 90%, then storage keeps 80% of what remains. One bridge can carry 600 t in the season, and grain that cannot cross in time is lost. Retail then keeps 95%.
>
> You can afford **one** project:
>
> - **A:** better stores, so that storage keeps 90%.
> - **B:** a stronger bridge that carries 750 t.
>
> Which adds more food at the mouth? Does your choice prove that hungry households will be fed?

> [!check]- Answer & Why
>
| Case | Reaches the bridge | Crosses | Left after retail |
| --- | --- | --- | --- |
| Now | 720 t | 600 t | 570 t |
| A | 810 t | 600 t | 570 t |
| B | 720 t | 720 t | 684 t |
>
> **Choose B.** It adds 114 t, while A alone adds nothing because the bridge is already full.
>
> Doing both would give 750 × 0.95 = 712.5 t, so better stores become useful once the bridge is wider.
>
> This does **not** prove that hungry households will be fed. It shows that more food gets through. You still need to check who can afford it. With a real budget, you would also compare the cost of each extra tonne.

> [!question] 3. Two towns, one budget meeting
>
> - **Town A:** A factory has closed. Shops are stocked, food prices are near normal, and traders can restock. Many families are skipping meals.
> - **Town B:** A flood has cut the only road. Shelves are emptying and prices have tripled.
>
> A minister proposes banning grain exports to help both towns. What would you do instead, and what would change your mind?

> [!check]- Answer & Why  
> **Town A: cash.** The main failure is access through lost income. Food is there and sellers can replace it.
>
> **Town B: food delivered by whatever safe route exists**, drawing on reserves if needed, while the road is repaired. Extra cash would chase a supply that cannot be restocked.
>
> **The export ban** does not clear Town B's road or replace Town A's wages. It can also reduce supply on the world market and raise costs for importing countries.
>
> **What would change the plan:**
>
> - In Town A, prices climb or traders stop restocking, so add food supply.
> - In Town B, the road reopens and traders restock, so move towards cash.

> [!question] 4. The proud national report  
> A report says, "Calories available per person are 5% higher than ten years ago. Our country is food secure." Other records show that child stunting is still common, and many rural families eat less in the months before harvest.
>
> Judge the claim using all four tests.

> [!check]- Answer & Why
>
| Test | Verdict | Reason |
| --- | --- | --- |
| Availability | Improved on average, but adequacy is not fully shown | A rise of 5% does not say whether the starting level was enough, or how food is spread across regions. |
| Access | Problem for some families | Eating less before harvest is a warning. Check prices, income and stocks. |
| Utilisation | Warning sign | Common stunting may involve diet quality, illness or both. It does not identify the cause by itself. |
| Stability | Fails for the affected families | Their food intake does not last through the year. |
>
> The claim is not supported. A national average cannot describe every household, and calories cannot show nutrition.

### Novel Transfer Challenge

> [!question] The dry season in goat country  
> There are 500 herding households. Each has 12 goats, needs 60 kg of grain a month and earns money only by selling goats. A drought will last six months.
>
|  | Normal | Drought |
| --- | --- | --- |
| Price of one goat | 60 coins | 30 coins |
| Price of 1 kg of grain | 0.50 coins | 0.75 coins |
>
> The national harvest is normal. Local stalls have grain, the road is open and traders say they can restock. You have 100,000 coins for the six months.
>
> For the arithmetic, ignore goat deaths, milk, births and programme running costs, and allow fractions of a goat.
>
> 1. How many goats must a household sell over six months in a normal period, and in the drought?
> 2. What does the normal national harvest fail to tell you?
> 3. If you share the money equally as cash, how many goats must each household still sell?
> 4. What happens if grain rises to 1.00 coin per kg? Compare with buying and delivering grain yourself at a fixed 0.90 coins per kg.

> [!check]- Answer & Why  
> **1. The squeeze**
>
> Each household needs 360 kg over six months.
>
> - Normally, one goat buys 120 kg, so it sells **3 goats**.
> - In the drought, one goat buys 40 kg, so it sells **9 goats**.
>
> That would leave 3 of its 12 goats. This is the Bengal wage-price squeeze in another form: what the household has to sell now commands much less food.
>
> **2. What the national figure misses**
>
> - **Access** has collapsed even though grain is on the stalls.
> - **Stability** is threatened because selling the herd damages future income.
> - **Utilisation** needs checking, since losing goats may also mean losing milk. Grain alone is not a full diet.
>
> **3. Cash at today's price**
>
> Each household gets about 33.3 coins a month, which buys about 44.4 kg. Over six months, it must still find about 93 kg, so it sells about **2.3 goats**.
>
> **4. If the grain price rises**
>
| Grain price at stalls | Goats sold with cash | Goats sold with delivered grain |
| --- | --- | --- |
| 0.75 | about 2.3 | about 3.4 |
| 1.00 | about 5.3 | about 4.6 |
>
> Delivered grain provides about 37 kg per household each month. Any remaining grain is bought at the stall price, with goats still selling for 30 coins.
>
> **Decision:** start with cash, because sellers are working and it protects more goats at today's price. Watch stall prices and restocking every few weeks. If the price stays above 0.90, or traders cannot keep up, consider switching to delivered grain, after checking that you can still deliver it at that cost.
>
> **The doubt to state:** goat prices might fall further if many households sell at once, and traders' promise to restock has not yet been tested.

**Chapter habit:** ask whether food is there, who can get it, whether they benefit and whether it will last. Then say what evidence would change your answer.
