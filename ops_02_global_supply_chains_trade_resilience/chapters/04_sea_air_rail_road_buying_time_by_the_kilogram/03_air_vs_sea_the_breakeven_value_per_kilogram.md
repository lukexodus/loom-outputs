## Air vs. Sea: The Break-Even Value per Kilogram

### Advance Organizer

From late 2023, many container lines avoided attacks in the Red Sea by sailing around southern Africa, adding roughly 10–14 days to typical Asia–Europe voyages. A European electronics assembler waiting on microcontrollers from Asia then had to ask whether paying for air freight was waste or saving.

**Goal:** calculate the goods' value per kilogram above which air's saved days repay its higher price, and predict how that threshold moves.

**Use this when** the same goods can travel by a faster, dearer mode or a slower, cheaper one, and you are planning routine replenishment.

| Term | Meaning |
| --- | --- |
| **Value density**, $v$ | Value of the goods divided by their **actual** weight ($/kg) |
| **Carrying cost rate**, $r$ | Yearly cost of holding goods, as a percentage of their value (tied-up money, insurance, ageing) |
| **Days saved**, $\Delta d$ | Sea door-to-door days minus air door-to-door days |
| **Freight premium**, $p$ | Air freight bill minus sea freight bill, divided by actual kilograms |
| **Break-even value density**, $v^*$ | The value per kilogram at which both modes cost the same |

**Refreshers**

- *Money on the Water:* goods in transit tie up money, so their carrying cost is value × $r$ × days ÷ 365.
- *Feathers and Bricks:* air bills the greater of actual and volumetric weight, commonly taking 1 m³ as about 167 kg.
- *Rearranging:* to isolate one unknown, apply the same operation to both sides of the equation.

> [!question] Entry Prediction  
> Two orders are each worth **$200,000**: 500 kg of microcontrollers and 40,000 kg of steel fittings. Sea costs $0.50/kg, air $5.00/kg, and air saves 30 days. Which should fly: both, neither, or one? What does a "choose the lowest freight rate" rule get wrong?

> [!check]- Answer & Why  
> Only the microcontrollers should fly (at $r = 25\%$). Both orders save the same carrying cost because they have the same total value and the same days saved. The fittings have 80 times as many kilograms on which to pay the air premium. A lowest-rate rule sends both by sea because it counts freight and ignores the cost of the extra days.

---

### Conceptual Why + Worked Example

#### Why the procedure works

Switching from sea to air changes two cost lines in opposite directions:

1. **Freight rises** by $p$ for every kilogram.
2. **Carrying cost falls** because each kilogram, worth $v$, spends $\Delta d$ fewer days in transit.

$$
\text{saving per kg}=v\times r\times\frac{\Delta d}{365}
$$

At break-even, the saving equals the premium:

$$
v^*\times r\times\frac{\Delta d}{365}=p
$$

Multiply both sides by 365, then divide by $r\times\Delta d$:

$$
\boxed{v^*=\frac{365\,p}{r\,\Delta d}}
$$

- If $v>v^*$, air costs less overall.
- If $v<v^*$, sea costs less overall.
- If $v=v^*$, this ledger is indifferent.

```mermaid
flowchart LR
    W["Actual weight and volume"] --> B["Air and sea freight bills"]
    Q["Freight rates"] --> B
    B --> P["Premium per actual kg"]
    V["Value per kg"] --> S["Carrying cost saved per kg"]
    D["Door-to-door days saved"] --> S
    R["Carrying cost rate"] --> S
    P --> C{"Saving exceeds premium?"}
    S --> C
    C -->|Yes| A["Choose air"]
    C -->|No| O["Choose sea"]
```

#### Complete worked example: microcontrollers

The rates and times are illustrative, not market quotes.

**Given:** 500 kg; value $200,000; chargeable weight equals actual weight; sea $0.50/kg in a shared container and 35 days; air $5.00/kg and 5 days; $r=25\%$.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Find value density | $200{,}000/500=\$400/\text{kg}$ | Puts the goods on the same per-kg basis as the premium |
| 2. Find the premium | $5.00-0.50=\$4.50/\text{kg}$ | Only the *extra* freight needs to be repaid |
| 3. Find days saved | $35-5=30$ days | Door-to-door time includes the handoffs at both ends |
| 4. Find the threshold | $v^*=(365\times4.50)/(0.25\times30)=\$219/\text{kg}$ | Gives the value density at which the saving equals the premium |
| 5. Decide | $400>219$, so **air** | Each kg saves more in carrying cost than it adds in freight |

**Ledger check**

| Cost line | Sea | Air |
| --- | --- | --- |
| Freight | $250.00 | $2,500.00 |
| In-transit carrying cost | $4,794.52 | $684.93 |
| **Total of these two lines** | **$5,044.52** | **$3,184.93** |

Sea's rate is one tenth of air's, yet choosing sea costs **$1,859.59 more**. The lowest freight rate is not necessarily the lowest cost, just as the lowest unit price is not necessarily the lowest total cost of ownership.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" width="100%" role="img" aria-label="Break-even value density (svg_diagram): the carrying saving line crosses the flat freight premium at 219 dollars per kilogram"><title>Break-even value density (svg_diagram)</title><g stroke="currentColor" stroke-width="1.5" fill="none"><path d="M70 30V300H610" /><path d="M306.5 183V300" stroke-dasharray="4 4" /></g><path d="M70 183H610" stroke="`#d97706`" stroke-width="3" fill="none" /><path d="M70 300L595.6 40" stroke="`#2563eb`" stroke-width="3" fill="none" /><circle cx="306.5" cy="183" r="6" fill="currentColor" /><circle cx="502" cy="86.3" r="5" fill="`#2563eb`" /><circle cx="75.4" cy="297" r="5" fill="`#2563eb`" /><g fill="currentColor" font-family="sans-serif" font-size="13"><text x="70" y="20">USD per kg of cargo</text><text x="610" y="175" text-anchor="end">Freight premium 4.50</text><text x="480" y="55" text-anchor="end">Carrying saving</text><text x="306.5" y="320" text-anchor="middle">Break-even 219</text><text x="502" y="320" text-anchor="middle">Chips 400</text><text x="78" y="320" text-anchor="middle">Fittings 5</text><text x="170" y="250" text-anchor="middle">Sea wins</text><text x="500" y="150" text-anchor="middle">Air wins</text><text x="340" y="348" text-anchor="middle">Value density (USD per kg)</text></g></svg>

*The premium stays flat as value density rises; the carrying saving grows in proportion to it.*

#### Why total shipment value does not decide

| Order (both worth $200,000) | Value density | Carrying saved by air | Extra freight for air | Result |
| --- | --- | --- | --- | --- |
| 500 kg microcontrollers | $400/kg | $4,109.59 | $2,250 | Air, ahead by $1,859.59 |
| 40,000 kg steel fittings | $5/kg | $4,109.59 | $180,000 | Sea, ahead by $175,890.41 |

Total value sets the size of the saving, while weight sets the size of the premium. You need both, which is what value per kilogram captures.

#### How the threshold shifts

Start from $p=\$4.50$, $\Delta d=30$, $r=25\%$, and change one input at a time.

| Change | New $v^*$ | Rule |
| --- | --- | --- |
| Premium doubles to $9.00 | $438/kg | Larger premium raises the threshold proportionally |
| Days saved rise to 40 | $164.25/kg | More days saved lower the threshold |
| Carrying rate rises to 40% | about $137/kg | Costlier money lowers the threshold |

---

### Faded Example

**Given:** optical sensor modules; actual weight 300 kg; volume 3.0 m³; value $90,000. Air is $4.80 per **chargeable** kg and takes 6 days. The shared-container sea bill is $360 and the journey takes 38 days. $r=20\%$.

> [!question] Fill in the missing steps
>
> 1. Value density: $90{,}000/300=\$300/\text{kg}$.
> 2. Chargeable air weight: ______
> 3. Air bill: ______
> 4. Premium per **actual** kg: ______
> 5. Days saved: $38-6=32$.
> 6. Break-even value density: ______
> 7. Mode, and what would happen if you had billed air on actual weight: ______

> [!check]- Answer & Why  
> 2. Volumetric weight is $3.0\times167=501$ kg, which exceeds 300 kg, so chargeable weight is **501 kg**.  
> 3. $501\times4.80=\$2{,}404.80$.  
> 4. $(2{,}404.80-360)/300=\$6.816/\text{kg}$. Divide by actual kg because $v$ is also measured per actual kg.  
> 6. $v^*=(365\times6.816)/(0.20\times32)\approx\$389/\text{kg}$.  
> 7. $300<389$, so choose **sea**. It is ahead by $466.72: the $2,044.80 premium minus the $1,578.08 carrying saving.
>
> Billing on actual weight would give $v^*\approx\$205/\text{kg}$ and wrongly select air. Bulky cargo pays for space, which raises its effective premium.

---

### Boundary Conditions & Failure Modes

| Condition | What breaks | Correction |
| --- | --- | --- |
| Customs value includes international freight | Dearer air freight also raises duty | With duty rate $t$ applied to freight, use $p(1+t)$ |
| Longer sea lead time forces a larger buffer | Transit days understate air's saving | If air permits $B$ fewer days of cover in steady replenishment, use $\Delta d+B$ |
| Buyer pays a set time **after arrival** | Faster arrival also brings payment forward, so the buyer may not save the financing cost | Count only the carrying costs that actually change for you; check whose money is tied up |
| Insurance or handling differs by mode | Freight is not the only added line | Include each difference in $p$, per actual kg |
| Minimum charges or price tiers apply | A single per-kg rate misstates the bill | Calculate $p$ from the two quoted bills |
| Port-to-port times are used | Inland legs and handoffs are omitted | Use door-to-door days |
| Cargo is restricted or too large for aircraft | A cheaper answer on paper is not feasible | Confirm carrier acceptance first |
| The source has no goods to ship | Transport speed cannot create supply | Treat it as a supply constraint; in the 2020–2022 chip shortage, factory capacity was a major limit |

A disagreement over *who bears risk* is also different from *whose money is tied up*. The Incoterms rule sets the risk-transfer point; the sales contract's payment terms set when cash moves.

The formula compares costs only. It does not price emissions or the consequences of running out.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: a rerouted chip order  
> An order of power-management chips weighs 800 kg, occupies 2.4 m³, and is worth $128,000. Air costs $3.90 per chargeable kg and takes 4 days. The sea bill is $480 and takes 24 days. $r=30\%$, and volumetric weight uses 167 kg/m³.
>
> **A.** Which mode costs less?  
> **B.** A diversion adds 12 days to sea and the sea bill rises to $960. Air is unchanged. Recalculate and explain the result.

> [!check]- Answer & Why  
> **A.** Volumetric weight is 400.8 kg, so chargeable weight is the actual 800 kg. The air bill is $3,120 and $p=(3{,}120-480)/800=\$3.30$. With $\Delta d=20$:
>
> $$
> v^*=\frac{365\times3.30}{0.30\times20}\approx\$201/\text{kg}
> $$
>
> The goods are worth $160/kg, so choose **sea**. It is ahead by about $535.89.
>
> **B.** Now $\Delta d=32$ and $p=(3{,}120-960)/800=\$2.70$:
>
> $$
> v^*=\frac{365\times2.70}{0.30\times32}\approx\$103/\text{kg}
> $$
>
> Since $160>103$, choose **air**, ahead by about $1,206.58. The diversion lowered the threshold twice: air saved more days, and the dearer sea bill shrank the premium. In a real disruption air rates may rise too, so re-quote both.

> [!question] Transfer: rail versus sea  
> Rail costs $0.35/kg more than sea and saves 16 days; $r=25\%$. You have two separate orders of 2,000 kg each: motors worth $45/kg and brackets worth $20/kg.
>
> **A.** A manager says, "Together they are worth $130,000, so send both by rail." Evaluate.  
> **B.** What carrying cost rate would make rail break even for the brackets?

> [!check]- Answer & Why  
> **A.** The same logic applies to any faster-dearer versus slower-cheaper pair:
>
> $$
> v^*=\frac{365\times0.35}{0.25\times16}\approx\$32/\text{kg}
> $$
>
> Rail the motors ($45>32$) and send the brackets by sea ($20<32$). Combined value is irrelevant. Even the combined average of $32.50/kg hides that one order clears the threshold and the other does not.
>
> **B.** Rearrange for $r$:
>
> $$
> r=\frac{365\,p}{v\,\Delta d}=\frac{365\times0.35}{20\times16}\approx39.9\%
> $$
>
> Rail becomes worthwhile for the brackets only above that rate.

---

### Retention Anchors

**Decision trigger:** someone proposes a mode based on its freight rate or the shipment's total value. Calculate value per actual kilogram and compare it with $v^*$.

$$
v^*=\frac{365\times\text{premium per actual kg}}{\text{carrying rate}\times\text{days saved}}
$$

| Invariant (other inputs fixed) | Common trap |
| --- | --- |
| Bigger premium → higher threshold | Comparing freight rates alone |
| More days saved → lower threshold | Using port-to-port days |
| Higher carrying rate → lower threshold | Entering 25 instead of 0.25 |
| Bulkier cargo can raise air's premium | Billing air on actual weight without checking volume |
| Value **density** decides within this cost ledger | Deciding from total shipment value |
