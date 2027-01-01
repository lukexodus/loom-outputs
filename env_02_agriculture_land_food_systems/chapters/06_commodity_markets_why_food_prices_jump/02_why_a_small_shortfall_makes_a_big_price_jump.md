## Why a small shortfall makes a big price jump

### Advance Organizer

The previous unit showed that **one harvest must last a year**. Grain left over when the new harvest arrives is the **carryover stock**, and it acts as a buffer. Dividing it by a year's use gives the **stocks-to-use ratio**.

This unit answers the next question: when a harvest comes up short, what happens to the **price** (the money paid per unit)?

| You already have | This unit adds | What it lets you judge |
| --- | --- | --- |
| Yield, production, stocks | How a shortage turns into a price | Why a modest drought can become a food crisis |

> [!question] Entry Prediction  
> A region's grain harvest comes in **5% smaller** than normal. What happens to the price?  
> (a) Rises about 5% (b) Barely moves (c) Rises 50% or more (d) It depends
>
> If you choose (d), write down **what** it depends on.

> [!check]- Answer & Why  
> **(d).** Both (b) and (c) can happen with the same 5% shortfall. The main difference is how much spare grain was already in storage. "About 5%" feels natural because the two numbers look as if they should match, but no rule links them that way.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: musical chairs with sacks of grain

Picture musical chairs. Each **player** is one share of the grain that buyers normally use in a year. Each **chair** is a sack of grain that can actually be used this year.

With spare chairs stacked by the wall, losing one changes nothing: someone pulls out a spare, and the walk stays calm. With no spares, losing one chair means everyone scrambles, although almost all the chairs are still there.

<!-- tapestry-visual:start id=ch06.it02.v1 -->
![Two games of musical chairs using grain sacks as seats. Both have lost one sack. The game with spare sacks is calm; the game without spares has every player scrambling.](Attachments/ch06_it02_v1.webp)
*The same missing sack causes calm or a scramble, depending on whether spares exist.*
<!-- tapestry-visual:end id=ch06.it02.v1 -->

**How the picture maps:** missing chair → harvest shortfall; spare chairs → spare stock; scramble → buyers competing by paying more.

**Where it breaks:** in the game, the quickest person gets the seat and exactly one person is out. In a grain market, grain goes to those who **can pay**, and many buyers may each give up a little.

#### Representational: a toy grain market

All numbers here are invented to show the logic.

- A normal harvest is 100 sacks, and normal use is 100 sacks a year.
- The normal price is $20 per sack.
- At least 5 sacks must stay in trucks, silos and mills just to keep flour flowing. Call this the **working stock**. It exists, but nobody can eat it without the system stalling.
- **Spare stock** is the carryover above that working stock.

This year drought hits during the sensitive growth stage, and only **95 sacks** are harvested. If everyone kept eating at the usual rate with no spare stock, the usable grain would run out about 18 days before the next harvest ($0.05 \times 365 \approx 18$).

So someone has to use less. The table shows how high the price must climb before buyers, taken together, give up that many sacks.

| Sacks buyers must give up | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Price per sack ($) | 20 | 22 | 24 | 27 | 30 | 34 | 39 | 45 |

The steps get bigger (2, 2, 3, 3, 4, 5, 6) because the easiest cuts are made first. Each further sack has to come from someone who finds it harder to give up.

Now apply the **same 5-sack shortfall** to three storehouses:

| Storehouse | Carryover | Spare stock | Gap covered by stock | Use must fall by | New price | Price change |
| --- | --- | --- | --- | --- | --- | --- |
| Full | 30 | 25 | 5 | 0 | $20 | 0% |
| Low | 8 | 3 | 3 | 2 | $24 | +20% |
| Thin | 5 | 0 | 0 | 5 | $34 | +70% |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" role="img" aria-label="Price rises along an upward-bending curve as buyers are forced to give up more sacks" style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px" fill="currentColor">  
<title>Toy market: same shortfall, three prices (svg_diagram)</title>  
<text x="320" y="18" text-anchor="middle" font-size="15">Same 5-sack shortfall, three prices (svg_diagram)</text>  
<path d="M60 35 V300 H610" fill="none" stroke="currentColor" stroke-width="1.5" />  
<text x="52" y="264" text-anchor="end">20</text>  
<text x="52" y="184" text-anchor="end">30</text>  
<text x="52" y="104" text-anchor="end">40</text>  
<text x="18" y="170" text-anchor="middle" transform="rotate(-90 18 170)">Price per sack (dollars)</text>  
<polyline points="80,260 152,244 224,228 296,204 368,180 440,148 512,108 584,60" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="80" cy="260" r="6" /><circle cx="224" cy="228" r="6" /><circle cx="440" cy="148" r="6" />  
<text x="74" y="240">Full: 20</text>  
<text x="224" y="208" text-anchor="middle">Low: 24</text>  
<text x="428" y="138" text-anchor="end">Thin: 34</text>  
<text x="80" y="318" text-anchor="middle">0</text><text x="152" y="318" text-anchor="middle">1</text><text x="224" y="318" text-anchor="middle">2</text><text x="296" y="318" text-anchor="middle">3</text><text x="368" y="318" text-anchor="middle">4</text><text x="440" y="318" text-anchor="middle">5</text><text x="512" y="318" text-anchor="middle">6</text><text x="584" y="318" text-anchor="middle">7</text>  
<text x="335" y="345" text-anchor="middle">Sacks buyers must give up</text>  
</svg>

#### Abstract: the rule

Let $S$ be the shortfall, $B$ the spare stock (the buffer) and $C$ the cut that use must take:

$$
C = \max(0,\; S - B)
$$

Here $\max$ means "take the larger of the two", so the cut can never drop below zero. Then **the price climbs until buyers have given up $C$**. The harder that cut is for buyers, the higher the climb.

**Faded example 1.** The harvest is 7 sacks short and spare stock is 3.

> [!question] Finish it  
> Step 1 (done for you): $C = 7 - 3 = 4$ sacks.  
> Step 2: What is the new price?  
> Step 3: What is the percentage change from $20?

> [!check]- Answer & Why  
> Giving up 4 sacks requires **$30**. The change is $(30-20)/20 = +50\%$. Stocks covered only 3 of the 7 missing sacks, so buyers had to absorb the other 4.

**Faded example 2.** The harvest is 4 sacks short, the carryover is 6, and the working stock is 5.

> [!question] Do all the steps  
> Find the spare stock, the cut, the price and the percentage change.

> [!check]- Answer & Why  
> Spare stock $= 6 - 5 = 1$. Cut $= 4 - 1 = 3$. Price $=$ $27. Change $= +35\%$. Only the spare part of the carryover can fill the gap, so using all 6 sacks would overstate the buffer.

### First-Principles Mechanism & Misconceptions

Three ideas do the work.

**1. Supply is fixed until the next harvest.** A crop takes months to grow. However high the price goes today, it cannot create grain that was never grown. Until the next harvest, the market has this harvest plus its stocks.

**2. Some buyers cannot cut back much.** People still need to eat every day. Animals already on the farm still need feed. A mill built for wheat may not be able to switch quickly. So a small price rise produces only a small cut in use.

**3. Price rations what is there.** To *ration* is to decide who gets how much of something limited. A rising price does this by pushing buyers out, or making them buy less, until what they want matches what is available.

```mermaid
flowchart TD
    H["Harvest comes in short"] --> Q{"Is spare stock at least as big as the shortfall?"}
    Q -- "Yes" --> A["Stocks fill the gap"]
    A --> A2["Price barely moves"]
    A --> A3["Less buffer for next year"]
    Q -- "No" --> G["A gap remains and no new grain is due yet"]
    G --> P["Price rises"]
    P --> C["Buyers cut back, but only a little"]
    C -- "Gap still open" --> P
    C -- "Gap closed" --> E["Price stops rising"]
```

#### Who gets rationed out?

A 5% shortfall is **not** shared as 5% less for everyone. Suppose the price of grain rises 70%, and two households try to buy the same amount as before.

| Household | Share of income spent on grain before | Share needed after | Extra income needed |
| --- | --- | --- | --- |
| Richer | 5% | 8.5% | 3.5% of income |
| Poorer | 50% | 85% | 35% of income |

The richer household may hardly change what it eats. The poorer one may have to skip meals or give up other essentials. The smaller harvest **starts** the problem, but who goes hungry depends on who can still **get** the food. Food grown and food reaching people are different things, and a production figure alone cannot tell you how much hunger follows.

#### Predict → Refute → Repair

> [!question] Predict  
> A news item says: "The harvest is down 5%, so expect prices about 5% higher." Before opening the answer, name the two facts you would ask for.

> [!check]- Answer & Why  
> **Refute:** In the toy market, a 5% shortfall gave price changes of 0%, +20% and +70%. The 5% figure alone could not tell these apart.
>
> **Repair:** Ask (1) how much **spare stock** there is, which sets how much use must be cut, and (2) how **hard it is for buyers to cut**, which sets how far price must climb to force it.

#### Where the rule bends

- **Full stocks do not guarantee a flat price.** The toy says 0%, but real prices usually rise somewhat as the buffer shrinks, because people holding grain value it more.
- **"Fixed supply" depends on the market's boundary.** If one district is short but trucks can bring in plenty from outside, its price need not move much. For the world as a whole there is no outside, although harvests in different places arrive in different months.
- **Easy substitutes soften the jump.** If buyers can switch to another equally good food, cutting back is not hard.
- **Real episodes have several causes at once.** One price chart cannot show how much of a rise came from stocks alone.

### Contrasting Cases

| Case | Spare stock | Can buyers cut easily? | Can more arrive in time? | Expected price move |
| --- | --- | --- | --- | --- |
| A. Staple grain after drought, storehouses nearly empty | Very little | No | No | Large jump |
| B. Same drought, storehouses well filled | Plenty | No | No | Small |
| C. **Non-example:** one apple variety is 5% short, other varieties are plentiful | None | Yes, switch variety | No | Small |
| D. **Non-example:** one town's crop is short, with open roads to a large supplier | None locally | No | Yes | Small |

A and B differ mainly in stocks. C and D show that an empty storehouse is not enough by itself: the big jump also needs buyers who are stuck and supply that cannot be topped up.

#### A real episode: US maize, 2012

Maize is called corn in the US, and a bushel of it is about 25 kg.

- After a severe drought, the final US corn estimate was 27.5 percent below the government's May 2012 projection. The average price paid to farmers hit a record for a month in August, at $7.63 per bushel. [usda](https://www.usda.gov/sites/default/files/documents/OCR-20130214-Glauber-statement.pdf)
- The buffer was thinning too. Projected leftover stocks for 2012/13 were down 36 percent from the year before and the lowest since 1995/96. [ers.usda.gov](https://ers.usda.gov/data-products/charts-of-note/76556)

This fits the model: a short crop met a small cushion. It does **not** test the 5% case, since the US shortfall was far larger, and it does not separate the effect of stocks from other things changing at the same time.

### Exit Check (Unassisted Production)

Answer each from memory before opening it. You may look back at the toy price table for questions 2 and 5.

> [!question] 1. Mechanism recall  
> Explain why a small shortfall can cause a large price rise when stocks are thin.

> [!check]- Answer & Why  
> No new grain arrives until the next harvest, and there is little spare stock, so use has to fall. Many buyers cannot easily cut back, so the price must climb a long way before total use falls enough. A complete answer has all three links: **fixed supply, stuck buyers, price as rationing**.

> [!question] 2. Which jumps more?  
> Market X: harvest 10 sacks short, spare stock 12. Market Y: harvest 3 sacks short, spare stock 0.

> [!check]- Answer & Why  
> **Y.** X has a cut of 0 and stays at $20. Y has a cut of 3 and goes to $27 (+35%). The smaller shortfall moves price more because nothing cushions it. X is now left with only 2 spare sacks, so it is exposed next year.

> [!question] 3. Running down the buffer  
> A storehouse has 25 spare sacks, and every harvest from now on is 5 sacks short. In which year does price first rise, and to what?

> [!check]- Answer & Why  
> **Year 6, to $34.** Spare stock falls 25 → 20 → 15 → 10 → 5 → 0 over five years. In year 6 the whole 5-sack gap falls on buyers. A calm price can hide a buffer that is draining (change in stock = in − out).

> [!question] 4. Spiral link: stocks-to-use  
> Two grains each have yearly use of 150 million tonnes. Grain P carries over 12 million tonnes and grain Q carries over 45 million. Both face the same percentage shortfall. Which is more exposed?

> [!check]- Answer & Why  
> **P.** Its stocks-to-use ratio is $12/150 = 8\%$, against $45/150 = 30\%$ for Q. P has less cushion, so more of any shortfall is likely to fall on use. The ratio includes working stock, so the truly spare amount is smaller still.

> [!question] 5. Transfer: a farming claim  
> "If all farms supplying a market switch to a lower-input method (less bought fertilizer and other supplies) that yields 5% less, food prices will hardly notice, because 5% is small." Evaluate this. Assume farmland area and normal demand stay the same.

> [!check]- Answer & Why  
> **Not supported.** This is a shortfall that repeats every year. Stocks can cover it only until the spare grain is gone. After that, use must fall through higher prices, or production must be made up, for example by farming more land.
>
> Extra land may mean giving up habitat and stored carbon, so lower inputs per hectare do not by themselves show a lower total footprint. The method could still be worthwhile. Judging that needs its measured environmental gains, the actual yield gap, stock levels and how any lost production is replaced.

### Retention Anchors

**Primitives**

- **Fixed until harvest:** a high price cannot add grain that has not grown.
- **Stuck buyers:** many cannot cut back much.
- **Price rations:** it rises until use fits what is available, and ability to pay decides who goes without.

**Causal edges**

- Shortfall larger than spare stock → use must fall → price rises.
- Harder to cut back → bigger price rise.
- Stocks absorb a shortfall → less buffer for the next one.

**Refuted**

- ✗ "5% less harvest means 5% higher price." ✓ The move depends on spare stock and on how hard cutting is.
- ✗ "5% less food means everyone eats 5% less." ✓ The burden falls unevenly, most heavily on those least able to pay.

**One line to keep:** *The same missing sack is a shrug with a full storehouse and a scramble with an empty one.*

Sources: [USDA ERS, corn prices and tight stocks](https://ers.usda.gov/data-products/charts-of-note/76556) · [USDA testimony on the 2012 drought](https://www.usda.gov/sites/default/files/documents/OCR-20130214-Glauber-statement.pdf)
