## Why Tariffs Often Miss the Trade Deficit

### Advance Organizer

**Where this fits.** The 2018–19 tariff war showed tariffs and retaliation hitting particular goods such as steel and soybeans. This unit asks a bigger question: **did the country's total trade gap change?**

Three earlier ideas do the work:

- **Saving, investment and the external balance:** a country that invests more than it saves fills the gap with funds from abroad.
- **Real exchange rates and pass-through:** currency moves and tariffs can both change what imports cost buyers, but not always one for one.
- **The 2018–19 tariff war:** a tariff is a tax on imports, and the targeted partner may retaliate.

**The problem this solves.** A government says, "Our deficit with Country X is huge, so a tariff on X will shrink our deficit." You need to judge that claim without waiting years for the data.

Two new terms:

- A **bilateral balance** is exports minus imports with **one** partner. The **overall balance** is exports minus imports with **all partners added together**.
- An **exchange-rate offset** is a currency movement that cancels part of what a tariff was meant to do.

A negative balance is a **deficit**. A positive one is a **surplus**.

> [!question] Entry Prediction  
> In 2025 the United States raised tariffs sharply, especially on China. Its goods deficit with China fell by about $93 billion. What do you think happened to its goods deficit with **all countries combined**?
>
> A. It fell by about $93 billion.  
> B. It fell, but by much less.  
> C. It did not fall.
>
> Commit to one, and write down why.

> [!check]- Answer & Why  
> **C.** The all-country goods deficit rose. Purchases can move from one supplier to another, and the country's overall gap between saving and investment need not close just because one supplier became more expensive.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Two real episodes

**2019.** The U.S. goods deficit with China fell $73.9 billion to $345.6 billion, while the overall goods-and-services deficit fell only $10.9 billion. Deficits grew with Mexico and Vietnam. [bea](https://bea.gov/index.ph%70/news/2020/us-international-trade-goods-and-services-december-2019)[usitc](https://www.usitc.gov/research_and_analysis/trade_shifts_2019/us.htm)

**2025.** The China deficit fell $93.4 billion to $202.1 billion, yet the total goods deficit rose $25.5 billion. The deficit with Vietnam alone rose $54.7 billion. [bea](https://www.bea.gov/news/2026/us-international-trade-goods-and-services-december-and-annual-2025)[census](https://www.census.gov/foreign-trade/Press-Release/ft900/ft900_2512.pdf)

| Change in deficit ($ billions) | 2018 to 2019 | 2024 to 2025 |
| --- | --- | --- |
| Goods, China only | 73.9 smaller | 93.4 smaller |
| Goods, all partners | 21.1 smaller | 25.5 **larger** |
| Goods and services, all partners | 10.9 smaller | 2.1 smaller |

These are figures as first published, and country and total figures use slightly different counting rules. They are also **not controlled experiments**. Oil trade helped drive the 2019 change. In 2025, firms rushed imports in ahead of tariffs, so single months swung widely. [census](https://census.gov/library/stories/2020/02/new-annual-data-show-first-trade-deficit-decrease-since-2013.html)

#### Step 2: A small model you can add up

Home trades with three partners. Its government puts a tariff on Alba only.

| Partner | Balance before | Balance after | Change |
| --- | --- | --- | --- |
| Alba (tariffed) | −30 | −10 | 20 better |
| Borin | −15 | −30 | 15 worse |
| Cresta | −5 | −10 | 5 worse |
| **Total** | **−50** | **−50** | **0** |

Home now buys some goods from Borin and Cresta that it used to buy from Alba. This is **trade diversion**. Picture it as a squeezed balloon.

<!-- tapestry-visual:start id=ch07.it04.v1 -->
> [!info]- Visual Pending (`ch07.it04.v1` — failed)
> *Squeezing one bulge moves the air. Only the valve changes how much air there is.*
> Run `loom weave visuals econ_02_money_macro_cycles_global_trade` to retry rendering. (Visual render timed out after 240.0s)
<!-- tapestry-visual:end id=ch07.it04.v1 -->

**How the picture maps.** The *tariff squeezes Alba*; *Borin and Cresta swell*. The *air* is the *saving–investment gap*, and the *valve* is any change in *saving or investment*.

**Where it breaks.** A balloon shifts its air instantly and completely. Real buyers switch slowly and partly. A tariff can also nudge the valve itself, and total imports and exports can both shrink even when the gap between them stays the same.

#### Step 3: The invariant rule

To keep the arithmetic clean, assume Home receives no net income or gifts from abroad. Then its trade balance equals its current account:

$$
\text{Total trade balance} = S - I
$$

$S$ is **national saving** (private saving plus government saving) and $I$ is **investment** (spending on factories, equipment, buildings and inventories). It is also true that:

$$
\text{Total trade balance} = B_{\text{Alba}} + B_{\text{Borin}} + B_{\text{Cresta}}
$$

So the prediction rule is:

> **A tariff changes the total balance only to the extent that it changes $S - I$. Otherwise it mainly changes who Home trades with and how much it trades.**

### First-Principles Mechanism & Misconceptions

#### Why the total resists

A deficit means Home is using more goods and services than it produces, paid for by borrowing from abroad or selling assets. A tariff makes some imports dearer. That alone does not tell Home to spend less **relative to its income**.

#### The exchange-rate offset

```mermaid
flowchart TD
    A["Home taxes some imports"] --> B["Buyers purchase fewer of them"]
    B --> C["Less demand for foreign currency"]
    C --> D["Home currency tends to appreciate"]
    D --> E["Other imports look cheaper at home"]
    D --> F["Home exports look dearer abroad"]
    E --> G["Part of the trade gap returns"]
    F --> G
    H["Saving minus investment unchanged"] --> I["Total balance stays put"]
    G --> I
```

The offset can also appear as the **partner's** currency weakening. China's renminbi fell 7.0 percent against the dollar in 2018–19. One study estimates that tariffs explain about two thirds of the renminbi's broad depreciation, but at most one fifth of the dollar's appreciation. [econ2.jhu.edu](http://www.econ2.jhu.edu/People/Jeanne/JeanneSon_JIMF2024.pdf)[papers.ssrn.com](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3670489)

The offset is a **tendency, not a guarantee**:

- Currencies also move with interest rates and expectations. The dollar weakened in 2025 even as U.S. tariffs rose.
- When trade is priced in dollars, a partner's weaker currency may not lower the dollar price much. This limits the cushioning from exchange rates. [dallasfed](https://www.dallasfed.org/research/economics/2025/0904)
- Without a currency move, $S - I$ still has to match the trade balance. The adjustment then runs through prices, incomes, saving or investment.

#### Worked example: when the total does move

Home saves 200 and invests 250.

1. **Find the starting balance.** $200 - 250 = -50$. This is the gap to be explained.
2. **Add the tariff.** The government collects 20 and uses all of it to borrow less. *Why it matters:* government saving rises by 20.
3. **Check the households.** They pay higher prices and save 12 less. *Why it matters:* private losses can cancel part of the government's extra saving.
4. **Recalculate saving.** $200 + 20 - 12 = 208$. Investment stays at 250.
5. **Find the new total.** $208 - 250 = -42$. The deficit shrinks by **8**, not 20.
6. **Check the partners.** If the Alba deficit fell from 30 to 10, the others must now total $42 - 10 = 32$, up from 20.

#### Faded example: your turn

> [!question] Complete the steps  
> Home saves 300 and invests 360. Its Alba balance is −40 and its balance with everyone else is −20. After a tariff on Alba:
>
> - government saving rises by 15;
> - private saving falls by 5;
> - investment falls by 4 because firms are unsure what comes next;
> - the Alba balance becomes −15.
>
> Find the new total and the new balance with everyone else. Is all of the improvement good news?

> [!check]- Answer & Why  
> Saving is $300 + 15 - 5 = 310$. Investment is $360 - 4 = 356$. The new total is $310 - 356 = -46$, an improvement of 14.
>
> Everyone else is $-46 - (-15) = -31$, which is 11 worse than before.
>
> Of the improvement, 4 came from **less investment**. The deficit looks better, but Home is building less for the future.

#### How strong is the rule?

"Often miss" does not mean "never move". A Dallas Fed review concludes that moderate tariffs do not meaningfully reduce trade deficits. Theoretical work by Costinot and Werning argues that, outside special cases, tariffs do affect imbalances and are likely to reduce them. A 2026 Brookings draft treats the effect on the 2025 U.S. deficit as still uncertain. [Are trade deficits good or bad, and can tariffs reduce them? - Dallasfed.org +2](https://www.dallasfed.org/research/economics/2025/0904)

So treat "the total is unchanged" as your **starting point**, then look for a specific reason why saving or investment would change. The size of that change is the disputed part.

#### Misconceptions: predict, refute, repair

> [!question] Predict 1  
> "If our deficit with Alba falls by 20, our total deficit falls by 20." Always true?

> [!check]- Answer & Why  
> **Refute:** In the three-partner table, the Alba deficit fell by 20 and the total did not move.
>
> **Repair:** The statement holds only if every other balance stays fixed. Buyers switching suppliers, currency moves and retaliation all change other balances.

> [!question] Predict 2  
> Home sells 10 of wheat to Cresta, Cresta sells 10 of machines to Borin, and Borin sells 10 of phones to Home. There is no other trade. Who has a bilateral deficit, and who is cheating?

> [!check]- Answer & Why  
> **Refute:** Home has a deficit with Borin, Borin with Cresta, and Cresta with Home. Every country's **overall** balance is zero. Nothing here shows cheating.
>
> **Repair:** Bilateral gaps arise naturally when countries specialize. Unfair practices may still exist, but showing them requires direct evidence about the practice, not just the size of a gap.

> [!question] Predict 3  
> Does a deficit of 50 mean Home lost 50?

> [!check]- Answer & Why  
> **Refute:** Home received goods and services, and gave foreigners loans or assets in exchange.
>
> **Repair:** Whether this turns out well depends on what the funds support and whether the obligations can be met. Productive investment differs from spending that leaves debt and no added earning power.

### Contrasting Cases

| Case | What happens to partners | What happens to $S - I$ | Total deficit |
| --- | --- | --- | --- |
| **A.** Tariff on Alba, saving and investment unchanged | Trade shifts away from Alba | Unchanged | Unchanged |
| **B.** Tariff revenue reduces government borrowing, private saving falls less | Trade shifts, total gap narrows | Rises | Smaller |
| **C.** Tariff plus an investment boom | Alba gap can shrink while others grow | Falls | Larger |
| **Non-example:** no tariff, recession cuts investment more than saving | Imports fall broadly | Rises | Smaller, but the economy is worse off |

The non-example matters because a smaller deficit is not proof that trade policy worked, or that people are better off.

**Peg contrast.** Under a floating rate, a tariff can push Home's currency up. Under a **peg**, the central bank holds the rate fixed, so that offset is blocked at first. The identity $\text{balance} = S - I$ still applies.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Explain in three links how a tariff can cause an exchange-rate offset.

> [!check]- Answer & Why  
> Fewer tariffed imports mean less demand for foreign currency. The home currency tends to appreciate. Exports then look dearer abroad and other imports cheaper at home, which brings back part of the gap. The link is weaker when other forces move the currency.

> [!question] 2. Discrimination  
> Which claim needs more evidence: "The tariff reduced our deficit with Alba" or "The tariff reduced our deficit"? What would you check?

> [!check]- Answer & Why  
> The second is a claim about **all partners**. Check the total balance, then what happened to saving and investment. Also rule out other causes such as a recession, oil prices or imports rushed in early. Even the first claim needs care about cause.

> [!question] 3. Novel transfer  
> Meru has a balance of −50 with Kato and −30 with all others. It taxes imports from Kato. The government spends all the new revenue, and private saving and investment do not change. The Kato balance improves to −20. Predict the total, the balance with others and the pressure on Meru's floating currency.

> [!check]- Answer & Why  
> The total stays at **−80** because $S - I$ did not change. The balance with others becomes $-80 - (-20) = -60$. Meru's currency would **tend to appreciate**, other things equal. That is one route by which the other balances worsen.

> [!question] 4. Spiral link: Black Wednesday  
> In 1992 Britain was defending a minimum value for the pound against the German mark. Now suppose a country with a peg imposes a tariff, creating pressure for its currency to **rise**. What must its central bank do, and how is this different from Britain's problem?

> [!check]- Answer & Why  
> It must **sell its own currency and buy foreign currency**, adding to reserves. It can create its own currency, although doing so can raise money growth and inflation.
>
> Britain faced pressure for the pound to **fall**. It had to buy pounds using limited reserves and raise interest rates, then left the exchange-rate arrangement. This is the **defense asymmetry**.

### Retention Anchors

**Primitives**

- Bilateral balance: one partner.
- Overall balance: all partners added together.
- Exchange-rate offset: a currency move that cancels part of a tariff's effect.

**Causal edges**

- Tariff on one partner → purchases move toward other suppliers.
- Fewer imports → home currency tends to rise → part of the gap returns.
- Change in $S - I$ → change in the total balance (with no net income or gifts from abroad).

**Refuted**

- A smaller bilateral deficit does **not** guarantee an equally smaller total deficit.
- A bilateral deficit alone does **not** show cheating.
- A trade deficit is **not** automatically a loss.

**The question to ask of any tariff claim:** *What changes saving or investment?*
