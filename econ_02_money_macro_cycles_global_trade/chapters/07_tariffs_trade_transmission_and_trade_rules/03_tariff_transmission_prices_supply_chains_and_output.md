## Tariff Transmission: Prices, Supply Chains, and Output

### Advance Organizer

In the 2018–19 tariff war, the United States taxed imports such as steel, and trading partners struck back at exports such as soybeans. This unit explains how a **tariff** (a tax on imports) travels from the border to shop shelves, factories and the central bank.

Two earlier ideas do much of the work. **Stagflation**, as in the 1970s oil shocks, means weaker output arriving together with higher inflation. **Inflation expectations** can turn one price jump into a wage–price loop.

The question to solve is this: **who pays, who gains, what happens to output, and what should the central bank do?** The next unit asks why tariffs often fail to shrink the trade deficit.

> [!question] Entry Prediction  
> A country puts a 25% tariff on imported steel and appliance parts. Finished imported washing machines stay untaxed. Before reading on, predict:
>
> 1. Are domestic washer makers helped or hurt?
> 2. If the tariff stays at 25%, will it keep pushing inflation up year after year?

> [!check]- Answer & Why
>
> 1. **Washer makers are hurt.** Their parts cost more, while their imported rivals' washers do not. Steel and parts *producers* at home may gain.
> 2. **Not by itself.** A one-time tax increase mainly lifts the *level* of prices. That can take many months, but inflation need not stay higher afterwards. The exceptions come later in this unit.

---

### Intuition to Formalism

#### Concrete: inside one "home-made" washer

Imagine a washer assembled at home. The numbers are invented to show the mechanism.

<!-- tapestry-visual:start id=ch07.it03.v1 -->
> [!info]- Visual Pending (`ch07.it03.v1` — failed)
> *A washer can be assembled at home and still carry import taxes inside it.*
> Run `loom weave visuals econ_02_money_macro_cycles_global_trade` to retry rendering. (Visual render timed out after 240.0s)
<!-- tapestry-visual:end id=ch07.it03.v1 -->

The **imported motor, control board and steel drum** together cost $200. The **domestic cabinet, assembly labor** and other home costs add $300. The maker sells the washer for $550, so it keeps $50.

A 25% tariff hits the three imported parts. Suppose foreign suppliers do not cut their prices. The parts now cost $250, total cost becomes $550, and the $50 margin disappears.

This is the **imported-input cost channel**: a tariff on something firms use in production (an *input*) raises the cost of making goods at home.

#### Worked Example 1: which tariff was it?

Now add an imported finished washer that competes at $550. Compare a 25% tariff on parts with a 20% tariff on finished washers. To keep it simple, ignore shop markups and assume foreign sellers absorb none of either tariff.

| Per washer | No tariff | Parts only | Finished washers only | Both |
| --- | --- | --- | --- | --- |
| Home maker's cost | $500 | $550 | $500 | $550 |
| Imported rival's price | $550 | $550 | $660 | $660 |
| Home maker's price (assumed) | $550 | $550 | $600 | $600 |
| Home maker's margin | $50 | $0 | $100 | $50 |

**Step by step, and why:**

1. **Parts only:** cost rises by $\$200 \times 0.25 = \$50$. The rival is still at $550, so raising the price would lose customers. The maker is squeezed and has reason to produce less.
2. **Finished washers only:** the rival rises to $\$550 \times 1.20 = \$660$. The home maker can charge more and still be cheaper. This is protection.
3. **Both:** the margin is back to $50, so the maker earns no more per washer than at the start. Buyers, however, pay $600 instead of $550.

#### Real evidence

After broad US washer tariffs in 2018, one study estimated that washer prices rose by nearly 12 percent, and dryers, which were not taxed, rose by an equivalent amount. Washers and dryers are often sold as a pair. The authors estimated about 1,800 additional jobs, at an annual consumer cost of around $815,000 per job. [nber](https://www.nber.org/papers/w25767.ack)[aeaweb](https://www.aeaweb.org/research/washing-machines-2018-tariffs-effect)

---

#### Representational: from border to central bank

```mermaid
flowchart TD
    T[Tariff imposed] --> P[Imports cost more including tax]
    P --> D[Imported consumer goods dearer]
    P --> I[Imported-input cost channel]
    P --> R[Home rivals gain pricing room]
    I --> S[Short-run aggregate supply shifts left]
    D --> H[Household purchasing power falls]
    T --> X[Possible retaliation]
    X --> E[Export demand falls]
    D --> L[Price level rises]
    S --> L
    R --> L
    R --> G[Protected firms may expand]
    S --> Y[Total output tends to fall]
    H --> Y
    E --> Y
    G -. partly offsets .-> Y
    L --> C{Central bank dilemma}
    Y --> C
```

Weaker demand (from lost purchasing power and exports) can restrain some of the price rise. The tariff also raises government revenue, and what the government does with that money changes how much total spending falls.

#### Abstract: two measuring tools

**1. Tariff pass-through** is the share of a tariff that shows up in a price someone pays. At the border, starting from no tariff:

$$
\text{pass-through}=\frac{\%\text{ rise in import price including tariff}}{\text{tariff rate}}
$$

Take a 25% tariff where the foreign exporter cuts its own price by 4%. The buyer pays $0.96 \times 1.25 = 1.20$ times the old price. Pass-through is $20/25 = 80\%$.

Always ask **which price**. A shop price also includes transport, rent and the retailer's markup. If a $100 shop price is $50 of imported good plus $50 of those costs, a 10\% rise at the border adds $5. The shelf price rises 5%, provided the other $50 is unchanged.

**2. Terms of trade** measure how much a country's exports can buy in imports:

$$
\text{terms of trade}=\frac{\text{export price index}}{\text{import price index, before tariff}}\times 100
$$

A higher number is an improvement. Both indexes start at 100. In the example above, the exporter's 4% price cut gives $100/96 \times 100 \approx 104.2$. If retaliation then forces home exporters to cut their prices 5%, the result is $95/96 \times 100 \approx 99.0$.

The terms of trade are a ratio of **prices**. The trade balance is export **value** minus import **value**. Keep them separate.

**Invariant rule:** follow the tax into (a) the price paid, (b) the costs of firms that use the good, (c) the sales of rivals and exporters, and only then (d) total output, inflation and policy.

---

### First-Principles Mechanism & Misconceptions

#### Why prices and output move

A firm facing a higher input cost can raise its price, accept a smaller margin, find another supplier, or produce less. Switching suppliers takes time and may still cost more than before. Across many firms, this acts like an adverse supply shock.

Foreign exporters can absorb part of the tariff by cutting prices. A large buyer with other sources of supply has more power to make them do so. This should not be assumed. New York Fed economists and a coauthor found that for the 2025 US tariffs, nearly 90 percent were passed through to U.S. import prices. [libertystreeteconomics.newyorkfed.org](https://libertystreeteconomics.newyorkfed.org/2026/10/how-fast-do-tariffs-pass-through-into-consumer-prices/?ftag=YHFa5b931b)

#### Misconception 1: "Input tariffs help all domestic manufacturers"

- **Predict:** A steel tariff protects "manufacturing", so manufacturing employment should rise.
- **Refute:** Steel is one firm's product and another firm's input. A study of 2018–19 found that US manufacturing industries more exposed to tariffs saw relative falls in employment, as a positive effect from import protection is offset by larger negative effects from rising input costs and retaliatory tariffs. [ec.europa.eu](https://ec.europa.eu/newsroom/trade/redirection/item/877522)
- **Repair:** Sort each firm three ways. Does it **sell** the taxed good, **buy** it as an input, or **export** into a market that may retaliate? One firm can fall into several groups.

#### Misconception 2: "A tariff causes ever-rising inflation"

- **Predict:** The tax stays in place, so inflation stays high.
- **Refute:** A **level** is how high prices are. **Inflation** is how fast that level is rising. An unchanged tariff is not a new increase every year.

**Worked Example 2.** Underlying inflation is 2%. Tariffed imported goods are 8% of the consumer basket and their shop prices rise 10%. Home-made goods using tariffed inputs are 20% of the basket and rise 2%.

1. Direct effect: $0.08 \times 10\% = 0.8$ percentage points.
2. Input-cost effect: $0.20 \times 2\% = 0.4$ percentage points.
3. Total: the price level ends up about 1.2% higher than it would have been.
4. If it all arrives in year 1 with no further effects, inflation is about 3.2% that year, then 2% again.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 270" role="img" aria-label="Price level stays higher after a one-time tariff while inflation returns to two percent" style="width:100%;max-width:640px;font-family:sans-serif">  
<title>One-time tariff: price level versus inflation (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="270" fill="`#ffffff`" />  
<text x="50" y="22" font-size="13" fill="`#111111`">Price level (index, svg_diagram)</text>  
<line x1="50" y1="220" x2="300" y2="220" stroke="`#444444`" />  
<line x1="50" y1="40" x2="50" y2="220" stroke="`#444444`" />  
<polyline points="50,220 130,175 210,129 290,82" fill="none" stroke="`#666666`" stroke-width="2" stroke-dasharray="6 4" />  
<polyline points="50,220 130,148 210,101 290,54" fill="none" stroke="`#c2410c`" stroke-width="3" />  
<text x="232" y="56" font-size="11" fill="`#c2410c`">with tariff</text>  
<text x="235" y="132" font-size="11" fill="`#555555`">no tariff</text>  
<text x="18" y="224" font-size="11" fill="`#111111`">100</text>  
<text x="46" y="237" font-size="11" fill="`#111111`">0</text>  
<text x="126" y="237" font-size="11" fill="`#111111`">1</text>  
<text x="206" y="237" font-size="11" fill="`#111111`">2</text>  
<text x="286" y="237" font-size="11" fill="`#111111`">3</text>  
<text x="150" y="255" font-size="11" fill="`#111111`">Year</text>  
<text x="380" y="22" font-size="13" fill="`#111111`">Inflation rate, with tariff</text>  
<line x1="380" y1="220" x2="620" y2="220" stroke="`#444444`" />  
<rect x="400" y="76" width="40" height="144" fill="`#c2410c`" />  
<rect x="480" y="130" width="40" height="90" fill="`#94a3b8`" />  
<rect x="560" y="130" width="40" height="90" fill="`#94a3b8`" />  
<line x1="380" y1="130" x2="620" y2="130" stroke="`#111111`" stroke-dasharray="6 4" />  
<text x="405" y="70" font-size="12" fill="`#111111`">3.2%</text>  
<text x="485" y="122" font-size="12" fill="`#111111`">2.0%</text>  
<text x="565" y="122" font-size="12" fill="`#111111`">2.0%</text>  
<text x="398" y="237" font-size="11" fill="`#111111`">Year 1</text>  
<text x="478" y="237" font-size="11" fill="`#111111`">Year 2</text>  
<text x="558" y="237" font-size="11" fill="`#111111`">Year 3</text>  
</svg>

The price gap remains, but the extra inflation ends.

- **Repair:** "One-time" does not mean "instant". The New York Fed study found that effects through home-produced goods adjust over six to twelve months as higher costs move through the supply chain. It estimated that tariffs added 2.9 percentage points to goods inflation at the February 2026 peak, fading to around zero by August 2026. That covers non-oil goods only, and a tariff cut in early 2026 helped the fade. [libertystreeteconomics.newyorkfed.org](https://libertystreeteconomics.newyorkfed.org/2026/10/how-fast-do-tariffs-pass-through-into-consumer-prices/?ftag=YHFa5b931b)

**Boundary conditions.** Inflation can stay high if tariffs keep rising, or if workers and firms build the first jump into later wages and prices while total spending keeps growing. Spending growth depends partly on the central bank. Banks create deposits when they lend, so a higher policy rate that slows borrowing also slows the creation of new money.

---

#### The central bank's dilemma

A broad tariff can push prices up and output down at once. One policy rate cannot fully fix both.

| Choice | Helps | Risks |
| --- | --- | --- |
| Raise the rate | Restrains second-round inflation | Deeper output and job losses |
| Cut the rate | Supports output | Expectations may drift upward |
| Hold and "look through" | Avoids reacting to a one-time jump | Costly if the jump spreads into wages |

The case for holding is strongest when expectations are anchored, the tariff is a one-time step and demand is not overheating. In March 2026 the Federal Reserve left interest rates unchanged while waiting for one-time tariff price increases to work through. By July, three voting members voted instead to raise the benchmark interest rate by 25 basis points (0.25 percentage points). War-related oil costs were also in play, so this disagreement was not about tariffs alone. [washingtontimes](https://www.washingtontimes.com/news/2026/mar/18/fed-keeps-interest-rates-steady-says-impact-middle-east-war-uncertain/)[kbra](https://www.kbra.com/analytics/products/kfi/insights/federal-reserve-holds-rates-steady-despite-tariff-pressures)

---

### Contrasting Cases

| Case | First thing that changes | Who may gain | Who tends to lose |
| --- | --- | --- | --- |
| Tariff on finished washers | Imported rivals become dearer | Home washer makers | Washer buyers |
| Tariff on steel | An input becomes dearer | Home steel makers | Steel users and their buyers |
| Foreign retaliation on soybeans | Export demand or price falls | Competing foreign growers | Home soybean farmers |
| **Non-example:** world oil price surge | An imported input becomes dearer, with no new tariff | Oil exporters | Oil users |

The oil surge and the steel tariff can both raise costs. The difference is where the extra money goes. Tariff revenue goes to the home government, while a higher world oil price sends more money to foreign sellers and worsens an oil importer's terms of trade.

#### Faded Example: now you finish it

> [!question] The bicycle assembler  
> An assembler sells a bicycle for $330. Each uses a $120 imported frame and $180 of home costs. A 10% tariff hits frames, with full pass-through. Imported finished bicycles are untaxed.
>
> - **Step 1 (done):** new cost is $\$132 + \$180 = \$312$.
> - **Step 2:** what is the margin at the old selling price?
> - **Step 3:** what price restores the old margin, and what percent rise is that?
> - **Step 4:** what is the likely effect on the assembler's output?

> [!check]- Answer & Why
>
> - **Step 2:** $\$330 - \$312 = \$18$, down from $30. The higher frame cost comes straight out of the margin.
> - **Step 3:** $342, a rise of $12/330 \approx 3.6\%$. The price rise is less than 10% because only the frame is taxed.
> - **Step 4:** output is likely to fall. Charging $342 loses sales to untaxed imported bicycles, and holding at $330 makes production less rewarding.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain, link by link, how a tariff on an imported input can raise inflation and lower output.

> [!check]- Answer & Why  
> The tariff raises the input's price including tax. Producers' costs rise, so at any selling price they are willing to supply less. Short-run aggregate supply shifts left, which raises the price level and lowers output. Inflation is higher while prices move to the new level. It persists only if something keeps pushing, such as further tariffs or a wage–price loop supported by growing spending.

> [!question] 2. Discrimination  
> A 20% tariff is imposed where there was none. The foreign exporter cuts its price by 8%. Find border pass-through and the new terms of trade (both indexes started at 100, and export prices do not change). Does this tell you the shop price or the trade balance?

> [!check]- Answer & Why  
> The buyer pays $0.92 \times 1.20 = 1.104$, a 10.4% rise. Pass-through is $10.4/20 = 52\%$. Terms of trade are $100/92 \times 100 \approx 108.7$, an improvement.
>
> It tells you neither of the other two. The shop price depends on retail costs and markups, and the trade balance depends on quantities as well as prices. A terms-of-trade gain also does not show that the whole country is better off, because retaliation and lost purchases still matter.

> [!question] 3. Novel transfer  
> A country recently had 15% inflation, and people doubt it will stay low. Its factories import most components. It imposes a 20% tariff on all imports, and a partner retaliates against its main export. Predict prices and output, then say how the central bank's problem differs from that in a low-inflation country with anchored expectations.

> [!check]- Answer & Why  
> Consumer prices rise directly through imported goods and indirectly through components. Output tends to fall because costs rise, households can buy less and export demand drops. Protected firms that use few imports may still expand.
>
> Because expectations are not anchored, the price jump is more likely to feed into wages and later prices. Looking through it is therefore riskier. There is a stronger case for tightening, at the price of an even larger short-run output loss. The size of each effect depends on pass-through, available substitutes, what happens to the revenue and how exporters respond.

> [!question] 4. Spiral link: read a central-bank decision  
> A hypothetical statement says: "We hold the policy rate at 4%. Tariffs have raised goods prices, which we expect to be a one-time increase. Longer-term expectations remain anchored, though activity has slowed. We will act if wage growth or expectations rise materially."
>
> Identify the shock, the bank's bet, the trade-off and what would change its decision.

> [!check]- Answer & Why
>
> - **Shock:** a tariff that raises costs and prices while activity slows.
> - **Bet:** the price level will step up without creating persistent inflation, so the bank looks through it.
> - **Trade-off:** raising the rate would deepen the slowdown, while cutting it could endanger anchored expectations.
> - **Trigger:** faster wage growth or rising expectations would signal second-round effects and strengthen the case for a higher rate. The last sentence is forward guidance that depends on conditions, not a promise to hold.

---

### Retention Anchors

**Primitives**

- **Tariff pass-through:** how much of the tax appears in a price. Name the stage: border, factory or shop.
- **Imported-input cost channel:** taxed inputs make home production dearer.
- **Terms of trade:** export prices relative to import prices before tariff.

**Causal edges**

- Input tariff → higher costs → less supply, higher prices.
- Finished-good tariff → dearer imported rivals → room for home sellers to expand or raise prices.
- Retaliation → weaker export demand or prices → lower export-sector income.
- One-time tariff → higher price level → temporary extra inflation, unless second-round effects or new increases follow.

**Refuted misconceptions**

- "Input tariffs help all manufacturers": they can help the input's producers while squeezing its users.
- "Tariffs mean ever-rising inflation": a higher price level is different from permanently faster price growth.

Sources:

- [AEA: The spillover effects of trade wars](https://www.aeaweb.org/research/washing-machines-2018-tariffs-effect)
- [Flaaen, Hortaçsu and Tintelnot, washing machine study (NBER)](https://www.nber.org/papers/w25767.ack)
- [European Commission summary of Flaaen and Pierce on 2018–19 tariffs](https://ec.europa.eu/newsroom/trade/redirection/item/877522)
- [New York Fed: How Fast Do Tariffs Pass Through into Consumer Prices?](https://libertystreeteconomics.newyorkfed.org/2026/10/how-fast-do-tariffs-pass-through-into-consumer-prices/)
- [Washington Times: Fed holds rates, March 2026](https://www.washingtontimes.com/news/2026/mar/18/fed-keeps-interest-rates-steady-says-impact-middle-east-war-uncertain/)
- [KBRA: Federal Reserve holds rates, July 2026](https://www.kbra.com/analytics/products/kfi/insights/federal-reserve-holds-rates-steady-despite-tariff-pressures)
