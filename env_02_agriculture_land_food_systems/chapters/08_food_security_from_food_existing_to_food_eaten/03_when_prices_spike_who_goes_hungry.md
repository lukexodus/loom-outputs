## When prices spike, who goes hungry?

### Advance Organizer

**Goal.** You will write a short script showing what one food price rise does to households with different incomes, food spending and farm sales.

**When to use it.** Use it when someone says a price spike is "bad for the poor" or "good for farmers". World food prices jumped in 2007–2008, 2010–2011 and 2021–2022, and each time the same price hit different homes differently. [nature](https://www.nature.com/articles/s43016-023-00816-8.pdf)

**What you already have**

- **Stepping through time in code:** a loop applies the same update rule again and again. Here the loop runs over households and over two prices.
- **The 2008 rice panic:** export restrictions and panic buying can drive a price up sharply, even without a matching collapse in the harvest.
- **Four tests of food security:** food must be *available*, households must have *access* to it (be able to get it), bodies must be able to *use* it (a healthy enough diet and body), and all of this must stay *stable* over time.

> [!question] Entry Prediction  
> A small farm family grows rice. Each month it **sells 30 kg** and **buys 90 kg** (it sells at harvest and buys through the year; we average this by month). The price of rice rises from 40 to 60 pesos per kg.
>
> Their sales money rises by half. Are they better off?

> [!check]- Answer & Why  
> **No. They are 1,200 pesos a month worse off.**
>
> - They earn $30 \times 20 = 600$ pesos more from selling.
> - They pay $90 \times 20 = 1{,}800$ pesos more for buying.
> - The change is $600 - 1{,}800 = -1{,}200$.
>
> The naive step is to look only at the money coming in. A farm can be a seller and a bigger buyer at the same time.

---

### Conceptual Why + Worked Example

#### Three ideas

**1. Food share of household spending** is the part of all a household's spending that goes on food.

$$
\text{food share} = \frac{\text{money spent on food}}{\text{all money spent}} \times 100\%
$$

Richer households tend to spend more money on food, but a smaller percentage of their total. In 2022, food took over 40 percent of consumer spending in low-income African and South Asian countries. A high share leaves little else to cut when food gets dearer. [ourworldindata](https://ourworldindata.org/engels-law-food-spending)[ers.usda.gov](https://ers.usda.gov/data-products/charts-of-note/107494)

**2. Net food buyer or seller.** "Net" means after subtracting one direction from the other.

$$
\text{net kg sold} = \text{kg sold} - \text{kg bought}
$$

A positive number means a **net seller**. A negative number means a **net buyer**.

**3. Coping strategies** are the things a household does to get through when its money no longer covers its usual food and bills.

#### Why the procedure works

A price rise pushes money two ways. Each kg you sell brings in more, and each kg you buy costs more. If both happen at the same price and the amounts stay the same:

$$
\text{change in spare money} = (\text{kg sold} - \text{kg bought}) \times \text{price rise}
$$

**Spare money** is what remains after food and after bills that cannot wait, such as rent and school costs.

```mermaid
flowchart TD
    A["Food price rises"] --> B["Each kg bought costs more"]
    A --> C["Each kg sold earns more"]
    B --> D["Net effect on spare money"]
    C --> D
    E["Spare money before the rise"] --> F{"Spare money now below zero?"}
    D --> F
    F -- "No" --> G["Usual food still affordable"]
    F -- "Yes" --> H["Coping strategies"]
    H --> I["Change what or how much they eat"]
    H --> J["Find more money"]
```

#### Worked example: four households

All figures are invented, per month, in pesos. "Rice" stands for all the food a household buys. We assume that all money is spent in the month, that nothing else changes price, and for now that farming has no costs.

| Household | Wage | Rice sold (kg) | Rice bought (kg) | Bills |
| --- | --- | --- | --- | --- |
| City cleaner | 8,000 | 0 | 80 | 4,000 |
| City accountant | 40,000 | 0 | 80 | 15,000 |
| Small farm | 5,000 | 30 | 90 | 2,000 |
| Larger farm | 2,000 | 400 | 60 | 8,000 |

**By hand first, for the cleaner.** This shows what the computer will repeat.

| Step | At 40 | At 60 | Why this step |
| --- | --- | --- | --- |
| Money in | 8,000 | 8,000 | Nothing to sell, so no gain |
| Food cost (80 kg) | 3,200 | 4,800 | Cost of eating the same as before |
| Food share | 40% | 60% | Shows how much of the budget food takes |
| Spare after bills | +800 | −800 | Shows whether the old life still fits |

A negative spare means this is impossible as planned. The cleaner is 800 pesos short, which is $800 \div 60 \approx 13.3$ kg of rice if only rice is cut.

#### The same steps as a script

```python
old_price = 40   # pesos per kg
new_price = 60

# name, wage, kg sold, kg bought, bills
households = [
    ("City cleaner",     8000,   0, 80,  4000),
    ("City accountant", 40000,   0, 80, 15000),
    ("Small farm",       5000,  30, 90,  2000),
    ("Larger farm",      2000, 400, 60,  8000),
]

for name, wage, sold, bought, bills in households:   # one household at a time
    print(name)
    for price in [old_price, new_price]:             # same rules, two prices
        money_in = wage + sold * price               # selling gains from price
        food_cost = bought * price                   # buying loses from price
        food_share = 100 * food_cost / money_in
        spare = money_in - food_cost - bills
        print(f"  price {price}: money in {money_in}, food share {food_share:.0f}%, spare {spare}")
        if spare < 0:                                # runs only when money falls short
            print(f"  SHORT: {-spare / price:.1f} kg of {bought} kg unaffordable")
    change = (sold - bought) * (new_price - old_price)
    print(f"  net kg sold {sold - bought}, change in spare {change:+}")
```

**Reading the new notation**

- Each line in round brackets is one household's list of inputs. The `for` line gives each input its name.
- `f"..."` is text in which anything inside `{ }` is replaced by its value.
- `:.0f` shows no decimals, `:.1f` shows one, and `:+` always shows the plus or minus sign.
- `if` runs the indented line only when the condition is true.

#### Output

```text
City cleaner
  price 40: money in 8000, food share 40%, spare 800
  price 60: money in 8000, food share 60%, spare -800
  SHORT: 13.3 kg of 80 kg unaffordable
  net kg sold -80, change in spare -1600
City accountant
  price 40: money in 40000, food share 8%, spare 21800
  price 60: money in 40000, food share 12%, spare 20200
  net kg sold -80, change in spare -1600
Small farm
  price 40: money in 6200, food share 58%, spare 600
  price 60: money in 6800, food share 79%, spare -600
  SHORT: 10.0 kg of 90 kg unaffordable
  net kg sold -60, change in spare -1200
Larger farm
  price 40: money in 18000, food share 13%, spare 7600
  price 60: money in 26000, food share 14%, spare 14400
  net kg sold 340, change in spare +6800
```

#### What the output shows

**Compared with what?** The cleaner and the accountant both pay 50% more for rice and both lose 1,600 pesos. The cleaner's food share jumps 20 **percentage points** (the plain gap between two percentages, 40 to 60). The accountant's rises 4 points. Only the cleaner runs short.

**"High prices help farmers" fails.** Both farms earn more from sales. The small farm still loses, because it buys more than it sells. The larger farm gains a lot.

**Food share alone does not name the loser.** The larger farm's share rose slightly, from 13% to 14%, yet it is far better off. Check the net position and the spare money too.

**Why a small shortfall can make a big price jump.** The accountant can keep buying 80 kg. When supply is short and many buyers do not cut back, the price has to climb until *someone* does. Here that is the cleaner and the small farm.

**Food existing is not food eaten.** The script never asks whether the shops are empty. Two households run short even if rice is on every shelf. A poor harvest may start a spike, but who goes hungry depends on who can still command food.

#### What happens after "SHORT": coping strategies

| Coping strategy | Immediate effect | Later cost | Test under strain |
| --- | --- | --- | --- |
| Drop fish, eggs, vegetables to keep rice | Feels less hungry | Less protein and fewer nutrients | Utilisation |
| Smaller or fewer meals; adults go short so children eat | Money lasts longer | Weaker health | Utilisation |
| Borrow | Keeps meals going | Repayments shrink future spare money | Stability |
| Sell a goat or tools | Cash now | A stock is drawn down, so less income later | Stability |
| Take a child out of school to earn | More income | Lost education | Stability |

The script shows *who needs* to cope. It cannot tell you *which* strategy they will choose.

---

### Faded Example

A rice farm sells 200 kg and buys 50 kg a month. It earns 1,000 in wages and has 500 in bills. Rice goes from 40 to 60. Fertilizer gets dearer too, so monthly farm costs rise from 6,000 to 9,500.

> [!question] Fill the four blanks, then predict: does this net seller gain?
>
> 
>
```python
wage, sold, bought, bills = 1000, 200, 50, 500

for price, farm_cost in [(40, 6000), (60, 9500)]:   # before, after
    money_in = wage + sold * price - ______         # money the home can spend
    food_cost = ______ * price
    food_share = 100 * food_cost / ______
    spare = ______
    print(price, money_in, food_cost, round(food_share), spare)
```
>
> `round( )` gives the nearest whole number.

> [!check]- Answer & Why
>
> 
>
```python
    money_in = wage + sold * price - farm_cost
    food_cost = bought * price
    food_share = 100 * food_cost / money_in
    spare = money_in - food_cost - bills
```
>
> Output:
>
> 
>
```text
40 3000 2000 67 500
60 3500 3000 86 0
```
>
> **It loses 500 pesos of spare money, although it sells far more rice than it buys.**
>
> - The price gain on net sales is $(200 - 50) \times 20 = 3{,}000$.
> - Extra farm cost is $9{,}500 - 6{,}000 = 3{,}500$.
> - The change is $3{,}000 - 3{,}500 = -500$.
>
> Farm costs come out first because that money cannot also buy food. An energy price rise can reach this home twice: through dearer food and through dearer fertilizer.

---

### Boundary Conditions & Failure Modes

| The script assumes | When that breaks | What to do |
| --- | --- | --- |
| A farm sells and buys at one price | The price paid to farmers is often below the shop price, and may rise by less | Use two prices: `sell_price` and `buy_price` |
| Selling and buying can be averaged by month | A family may sell cheap at harvest and buy dear months later | Run one step per month with that month's price |
| Amounts stay fixed | Buyers switch foods; sellers may sell more | Read the result as a first hit, then ask what changed |
| Wages and planting stay the same | Over longer periods, unskilled wages may rise, and farmers may grow more [openknowledge.worldbank.org](https://openknowledge.worldbank.org/server/api/core/bitstreams/798ffd29-1de7-5175-b8fb-8d7e811ef097/content) | Do not stretch a one-month result over several years |
| All food eaten is bought | Home-grown food eaten never passes through money | Record it separately; it shields the household |
| One household acts as one person | Some members may go short while others do not | Ask who inside the home eats less |

**Size matters as well as sign.** A home that buys 1 kg more than it sells is a net buyer, but barely affected. A nine-country World Bank study found that almost half of net food buyers were only marginal ones. [ipcc](https://www.ipcc.ch/apps/njlite/ar5wg2/njlite_download2.php?id=8912)

**Do not turn four invented homes into a national verdict.** The effect of a spike depends on how many households of each kind there are. A 2008 World Bank analysis noted that dearer staples raise the real incomes of food sellers, many of them poor, while hurting net consumers, many also poor. [documents1.worldbank.org](https://documents1.worldbank.org/curated/en/253001468150585777/pdf/wps4594.pdf)

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: write the script  
> Rice rises from **50 to 65** pesos per kg. Write a script that prints, for each household at both prices, the food share and spare money, plus any shortfall in kg. Then say who must cope.
>
| Household | Wage | Sold (kg) | Bought (kg) | Farm cost before → after | Bills |
| --- | --- | --- | --- | --- | --- |
| Fishing family | 9,000 | 0 | 60 | 0 → 0 | 5,500 |
| Rice grower | 1,000 | 150 | 40 | 3,000 → 3,600 | 2,000 |
| Tiny plot | 4,500 | 20 | 70 | 500 → 700 | 1,000 |

> [!check]- Answer & Why
>
> 
>
```python
households = [
    ("Fishing family", 9000,   0, 60,    0,    0, 5500),
    ("Rice grower",    1000, 150, 40, 3000, 3600, 2000),
    ("Tiny plot",      4500,  20, 70,  500,  700, 1000),
]

for name, wage, sold, bought, cost_before, cost_after, bills in households:
    print(name)
    for price, farm_cost in [(50, cost_before), (65, cost_after)]:
        money_in = wage + sold * price - farm_cost
        food_cost = bought * price
        food_share = 100 * food_cost / money_in
        spare = money_in - food_cost - bills
        print(f"  price {price}: food share {food_share:.0f}%, spare {spare}")
        if spare < 0:
            print(f"  SHORT: {-spare / price:.1f} kg")
```
>
| Household | Food share | Spare money | Result |
| --- | --- | --- | --- |
| Fishing family | 33% → 43% | 500 → −400 | Short 6.2 kg; must cope |
| Rice grower | 36% → 36% | 1,500 → 2,550 | Gains 1,050 |
| Tiny plot | 70% → 89% | 500 → −450 | Short 6.9 kg; must cope |
>
> **Why:** the fishing family sells food (fish), but its fish price did not change in this problem, and it buys all its rice. The grower's net sales of 110 kg earn 1,650 more, which beats 600 of extra cost. The tiny plot is a farm, yet it is a net buyer *and* faces higher costs.

> [!question] Transfer: a headline  
> *"The harvest was normal, shops are full and coffee farmers' incomes are up 10%. Coffee farmers face no food security problem."*
>
> One coffee-growing family's sales rose from 6,000 to 6,600 pesos (already after farm costs). It has no other income, buys 80 kg of rice and has 2,500 in bills. Rice rose from 40 to 60. Judge the claim.

> [!check]- Answer & Why
>
|  | Before | After |
| --- | --- | --- |
| Money in | 6,000 | 6,600 |
| Rice cost | 3,200 | 4,800 |
| Food share | 53% | 73% |
| Spare | +300 | −700 |
>
> **The claim does not hold for this family.** It is about 11.7 kg of rice short each month ($700 \div 60$).
>
> - **Wrong comparison:** income rose 10%, but the rice price rose 50%.
> - **Availability is not access:** a normal harvest and full shops do not give the family the money to buy.
> - **Other tests:** coping may lower diet quality (utilisation) or drain savings and assets (stability).
> - **Limit:** one family shows the headline can be false. It does not show how many coffee farmers are in this position.

---

### Retention Anchors

**Decision triggers**

- "Food prices are up" → ask **who sells more than they buy**.
- "Farmers benefit" → check **kg sold minus kg bought**, both prices and farm costs.
- "Incomes rose" → ask **compared with which price rise**.
- "There is plenty of food" → ask **who can still afford it**.

**Invariant** (same buying and selling price, fixed amounts)

$$
\text{change in spare} = \text{net kg sold} \times \text{price rise} - \text{extra farm cost}
$$

**Procedure**

1. List each household's wage, sales, purchases, farm costs and bills.
2. Loop over the old and new price.
3. Work out food share and spare money.
4. Where spare money is negative, ask how they will cope and what it costs later.

**Common traps**

- Treating every farm household as a seller.
- Reading higher sales money as higher well-being.
- Judging by food share alone.
- Treating coping as if it solved the problem, when it may move the harm into the future.
