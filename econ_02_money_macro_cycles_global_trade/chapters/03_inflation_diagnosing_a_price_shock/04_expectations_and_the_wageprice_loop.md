## Expectations and the Wage–Price Loop

**Refresher:** In 1973 and 1979, large oil price jumps pushed costs up, giving economies higher inflation and weaker output at the same time (stagflation).

### Advance Organizer

You can already spot a **cost-push** shock (rising costs drive prices up) and **second-round effects** (that first rise feeds into other wages and prices). This unit answers the next diagnostic question:

> **Will this price shock fade, or will it keep going after the original cause has stopped?**

The answer depends heavily on the people who set wages (employers, workers, unions) and the people who set prices (firms, landlords), and on what they believe is coming.

> [!question] Entry Prediction  
> Two countries import oil. The oil price jumps once, then **stays at its new high level**. In Country A, people believe inflation will soon return to its usual 2%. In Country B, people believe this year's high inflation is the new normal. What happens next year?
>
> 1. Both return to 2%, because oil has stopped rising.
> 2. A returns close to 2%, while B stays high.
> 3. Both stay high, because oil is still expensive.

> [!check]- Answer & Why  
> **Option 2** is the best prediction, other things equal. Oil is still expensive (a high *level*) but no longer rising (a zero *rate of change*), so it adds no new inflation by itself. Option 3 confuses level with rate. Option 1 overlooks that B's wage and price setters may keep raising their own wages and prices because they expect everyone else to.

---

### Intuition to Formalism (Concreteness Fading)

#### A contract is a bet about the future

A bakery and its workers agree today on pay for the next 12 months. What matters to the workers is their **real wage**: what their pay can actually buy.

If both sides expect prices to rise 2%, a 2% raise holds the real wage steady. If they expect 8%, workers ask for about 8%. The bakery may agree if it expects to raise its bread prices about 8% too. The expectation is now written into a contract and a price list.

Britain offers a real case. Under rules introduced in late 1973, many pay deals added extra money automatically once consumer prices had risen past a set threshold. Oil and other costs soared, and the clause was triggered again and again in 1974. Higher prices raised pay, which added to firms' costs. British inflation went above 25% in 1975, with several forces at work besides these clauses.

**Inflation expectations** are the rates of inflation that households, firms and lenders think will occur over a future period, and use when making decisions.

#### Worked example: one shock, three reactions

Assumptions for this simplified economy:

- Normal wage growth and inflation are both 2%.
- Firms raise prices in line with wages, plus any new outside cost.
- Output per hour worked and demand conditions do not change.
- In Year 1, costlier oil adds 4 percentage points to inflation. Oil then stays flat.

Each cell shows **wage rise / inflation**.

| Year | A: keep expecting 2% | B: expect last year's rate | C: B plus "catch-up" |
| --- | --- | --- | --- |
| 1 | 2% / 6% | 2% / 6% | 2% / 6% |
| 2 | 2% / 2% | 6% / 6% | 10% / 10% |
| 3 | 2% / 2% | 6% / 6% | 14% / 14% |

**Why each step happens**

1. **Year 1:** Wages were agreed before the shock, so they rise 2% while prices rise 6%. Real wages fall by roughly 4%.
2. **Column A:** Nobody changes their view of normal. Inflation returns to 2%. The price level stays higher, and real wages stay lower. **The shock fades, but the loss does not vanish.**
3. **Column B:** Workers ask for 6% to keep pace with expected prices. Firms' wage costs rise 6%, so prices rise 6%. Oil is no longer pushing, yet inflation continues.
4. **Column C:** Workers also ask for the lost 4% back ($6 + 4 = 10$). Firms pass that on fully, so real wages do not recover. Workers ask again. Inflation climbs.

Column C shows a conflict over who bears the cost. The country now pays more to foreign oil sellers. If workers insist on their old real wage and firms insist on their old profit margin, their claims add up to more than is available.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 580 300" width="100%" role="img" aria-label="Line chart of inflation after one shock. With full anchoring it returns to 2 percent, with weak anchoring it fades slowly, with no anchoring it stays at 6 percent.">  
<title>Same shock, three inflation paths (svg_diagram)</title>  
<text x="60" y="18" font-size="13" fill="currentColor">Same shock, three inflation paths (svg_diagram)</text>  
<line x1="60" y1="30" x2="60" y2="250" stroke="currentColor" />  
<line x1="60" y1="250" x2="420" y2="250" stroke="currentColor" />  
<g font-size="12" fill="currentColor">  
<text x="32" y="254">0%</text>  
<text x="32" y="199">2%</text>  
<text x="32" y="144">4%</text>  
<text x="32" y="89">6%</text>  
<text x="32" y="34">8%</text>  
<text x="44" y="270">Year 0</text>  
<text x="145" y="270">1</text>  
<text x="236" y="270">2</text>  
<text x="326" y="270">3</text>  
<text x="416" y="270">4</text>  
<text x="430" y="89">a = 0: stays high</text>  
<text x="430" y="152">a = 0.25: slow fade</text>  
<text x="430" y="199">a = 1: quick return</text>  
</g>  
<polyline points="60,195 150,85 240,85 330,85 420,85" fill="none" stroke="`#d9534f`" stroke-width="3" />  
<polyline points="60,195 150,85 240,112.5 330,133 420,148.5" fill="none" stroke="`#d98c00`" stroke-width="3" stroke-dasharray="8 4" />  
<polyline points="60,195 150,85 240,195 330,195 420,195" fill="none" stroke="`#2e8b9e`" stroke-width="3" stroke-dasharray="2 4" />  
</svg>

The letter $a$ in the chart is defined below.

#### Naming the pattern

A **wage–price spiral** is a feedback loop: higher prices lead to bigger wage claims, which raise costs, which raise prices again. It can hold inflation at a high rate (column B) or push it higher (column C). Some economists reserve "spiral" for the accelerating case.

Expectations are **anchored** when people's *long-run* inflation expectations barely move as current inflation moves. They may expect high inflation next year and still expect a return to normal several years out.

```mermaid
flowchart TD
    S["New shock: imported oil costs more"] --> P["Prices rise"]
    P --> Q{"Is higher inflation expected to last?"}
    Q -->|"No: anchored"| N["Wages and prices set on the usual rate"]
    N --> F["Inflation fades, price level stays higher"]
    Q -->|"Yes"| W["Bigger wage claims"]
    Q -->|"Yes"| R["Firms raise prices in advance"]
    W --> C["Firms' costs rise"]
    C --> R
    R --> P
    M["Total spending keeps growing"] -.->|"lets buyers pay"| R
```

#### The abstract rule

Write inflation as $\pi$ and expected inflation as $\pi^e$. A useful simplification is:

$$
\pi \approx \pi^e + \text{demand pressure} + \text{new supply shock}
$$

With no demand pressure and no new shock, inflation tends toward whatever people expect. To describe how they form that expectation:

$$
\pi^e = a \times \pi_{\text{usual}} + (1-a) \times \pi_{\text{last year}}
$$

Here $a$ runs from 0 to 1 and measures **anchoring strength**. It is a teaching device, not an official statistic. After a one-time shock, the gap above the usual rate is multiplied by $(1-a)$ each year.

> [!question] Faded Example  
> The usual rate is 3%. A one-time shock adds 6 points in Year 1, so inflation is 9%. Let $a = 0.5$, with no demand pressure or further shocks.
>
> 1. Year 2: $\pi = 0.5 \times 3 + 0.5 \times 9 =$ ?
> 2. Year 3: set up the calculation yourself.
> 3. What would Year 3 be if $a = 0$?

> [!check]- Answer & Why
>
> 1. **6%.** Half the 6-point gap disappears.
> 2. $0.5 \times 3 + 0.5 \times 6 =$ **4.5%**. The remaining 3-point gap halves again.
> 3. **9%.** With no anchor, last year's rate simply repeats. The shock is over, but its inflation is carried forward by expectations.

---

### First-Principles Mechanism & Misconceptions

#### Why a belief can change a price

Many wages, rents and price lists are set **in advance** and changed only occasionally. Whoever sets them must guess what costs and rival prices will be while the agreement lasts. Nobody wants to be left behind, so the guess goes into the number.

The loop has limits:

- **Power to reset.** If workers cannot win bigger raises, or firms cannot charge more without losing their customers, the loop weakens.
- **Spending must keep up.** Higher prices can persist only if buyers can pay them without sharply cutting purchases. Bank lending can help supply that spending: when firms borrow to cover a larger payroll, the bank creates a new deposit. It is not just handing over an earlier saver's money. Creditworthy demand, bank capital and the policy interest rate limit this lending.
- **Anchors can slip.** If inflation stays high for long enough, people may stop believing it will return.

#### Misconception 1: "Expectations are just opinions"

> [!question] Predict  
> A weather forecast cannot make it rain. Can an inflation forecast make prices rise? Why might it differ?

> [!check]- Answer & Why  
> **Refute:** Clouds do not read forecasts. The people who set prices do. A firm expecting 8% cost increases may raise its price list now.
>
> **Repair:** A belief affects inflation when it **changes decisions**, especially wage and price decisions. It is not all-powerful: demand, competition and bargaining power limit what people can actually charge.

#### Misconception 2: "Persistent inflation has one cause"

> [!question] Predict  
> US inflation was high through much of the 1970s. Was that just oil? Name what else you would check.

> [!check]- Answer & Why  
> **Refute:** Inflation was already rising in the late 1960s, before the 1973 oil shock, as strong demand pushed unemployment below 4%. Later came food and oil shocks, rising expectations and policy choices that did not stop the momentum.
>
> **Repair:** Check each term of the rule: **expectations, demand pressure and new shocks**. Also ask what keeps spending growing. Several can act together, and their importance can change over time.

#### Spiral link: the 1960s Phillips curve

The short-run Phillips curve linked lower unemployment with higher inflation. Compare two US years (annual averages, rounded):

| Year | Unemployment | Consumer price inflation |
| --- | --- | --- |
| 1968 | 3.6% | 4.2% |
| 1970 | 4.9% | 5.7% |

Unemployment **and** inflation were both higher in 1970. One major explanation is that rising expected inflation **shifted the curve upward**: each unemployment rate now came with more inflation than before. This was a shift of the curve, not a movement along it. Two years of data alone cannot prove the cause.

---

### Contrasting Cases

#### Japan: two oil shocks

|  | 1974 | 1980 |
| --- | --- | --- |
| Spring pay settlements | about 33% | about 7% |
| Consumer price inflation | about 23% | about 8% |
| Setting | Inflation already high, after rapid money and credit growth | Unions showed restraint, and the central bank acted sooner |

The second episode had far less wage–price feedback. Other conditions differed too, so wage behaviour is not the whole explanation.

#### United States: two high-inflation episodes

|  | 1979–80 | 2021–23 |
| --- | --- | --- |
| Peak 12-month inflation | nearly 15% | about 9% |
| Long-run expectations | around 8% or higher | stayed around 3% |
| What followed | Lowering inflation was prolonged and painful | Inflation fell to about 3% by mid-2023 |

Anchoring helps explain the difference. Easing supply disruptions, falling energy prices and higher policy interest rates also matter in the recent episode. About 3% was still above the central bank's stated 2% goal.

#### Non-examples: not every price rise is a spiral

- **A one-time tax step.** Japan raised its sales tax on goods and services from 5% to 8% in 2014. Measured inflation jumped. A year later, that jump dropped out of the 12-month comparison, without a lasting wage–price spiral.
- **Repeated outside shocks.** If oil rises sharply again every year, inflation can stay high even with firmly anchored expectations. Persistence alone does not prove a loop.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, trace how an expectation becomes an actual price. Then explain why anchoring lets a one-time shock fade.

> [!check]- Answer & Why  
> People expect higher inflation, so they seek higher wages or plan higher prices. Higher wages raise firms' costs, which can raise prices and confirm the belief. When expectations are anchored, new wage and price decisions stay near the usual rate. Once the outside cost stops rising, little remains to carry the higher inflation forward. The price level need not fall back.

> [!question] 2. Discrimination  
> Current inflation rises from 2% to 8% in two countries.
>
|  | Long-run expected inflation | Wage growth |
| --- | --- | --- |
| X | 2.0% → 2.2% | 3% → 4% |
| Y | 2.0% → 6.0% | 3% → 9% |
>
> Which faces more persistent inflation? Calculate how far long-run expectations moved per point of current inflation.

> [!check]- Answer & Why  
> **Country Y.** X: $0.2 / 6 \approx 0.03$ points per point. Y: $4 / 6 \approx 0.67$. Y's long-run beliefs have moved substantially and its wage growth has jumped, both warning signs of a loop. X looks anchored, though further shocks could still keep its inflation high.

> [!question] 3. Novel transfer  
> A country puts a **tariff** (a tax on imports) on steel, raising prices once. Name the conditions under which this could turn into persistent inflation, and one observation that would reassure you.

> [!check]- Answer & Why  
> It is more likely to persist if higher prices raise long-run expectations, workers win compensating raises, firms pass those costs on and total spending keeps growing. Reassuring signs include stable long-run expectations and wage growth close to its earlier pace. A tariff's first price effect alone is a change in the price level, not proof of ongoing inflation.

> [!question] 4. Spiral link and rearranging  
> The usual rate is 2%. Last year's inflation was 6%. With no demand pressure or new shock, this year's inflation is 5%. Find $a$. Then explain how weak anchoring would affect the Phillips curve.

> [!check]- Answer & Why
>
> $$
> 5 = 2a + 6(1-a) = 6 - 4a \quad\Rightarrow\quad a = 0.25
> $$
>
> Expectations are weakly anchored: most of last year's gap carries over. If recent high inflation raises expected inflation, the short-run Phillips curve shifts upward. Policymakers then face higher inflation at each unemployment rate.

---

### Retention Anchors

**Primitives**

- **Inflation expectations:** forecasts that enter wage and price decisions.
- **Wage–price spiral:** wages and prices repeatedly feeding each other.
- **Anchored expectations:** long-run beliefs that barely move with current inflation.

**Causal edges**

- Shock + anchored expectations → inflation tends to fade, but the price level can stay higher.
- Shock → higher expected inflation → wage claims and price increases → continuing inflation.
- A loop that continues needs spending that keeps growing.

**Refuted**

- "Expectations are just opinions." They matter when people act on them.
- "Persistent inflation has one cause." Check expectations, demand, new shocks and what sustains spending.
