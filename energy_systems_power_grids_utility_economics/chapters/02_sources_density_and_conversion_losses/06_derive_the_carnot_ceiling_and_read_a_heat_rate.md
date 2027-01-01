## Derive the Carnot Ceiling and Read a Heat Rate

### Advance Organizer

Picture two documents (both hypothetical). A utility's **rate case**, its formal request to the commission for money from customers, says a steam unit has a "heat rate of 10,500 Btu/kWh". A vendor's proposal promises a 65% efficient unit, with 800 K steam and 300 K cooling water. By the end you can judge both.

**Goal:** find the maximum efficiency of a heat engine from one rule, and turn a heat rate into an efficiency.

**Refresher:**

- From *Follow the Cooling Tower*: a heat engine takes in heat $Q_h$, turns part into work $W$, and rejects the rest $Q_c$, so $Q_h = W + Q_c$.
- You can rearrange one equation to solve for one unknown.

**Terms used here:**

- **Efficiency** ($\eta$) is useful work divided by heat taken in, $W/Q_h$.
- **Hot source** and **cold sink** are the bodies that supply and receive the heat. Treat each as so large that its temperature stays fixed.
- **Kelvin** is approximately °C + 273.

**When this applies:** any machine that makes work by moving heat from hot to cold, including coal, gas and nuclear plants.

> [!question] Entry Prediction  
> An engine draws heat from a 600 K source and rejects heat to 300 K surroundings. Engineers remove all friction and all leaks. What is the largest percentage of the heat it can turn into work: 100%, about 95%, or something else?

> [!check]- Answer & Why  
> **50%.** Friction and leaks make a real engine worse, but removing them does not remove the need to reject heat. The ledger below shows why.

---

### Conceptual Why + Worked Example

#### The one rule: keep an entropy ledger

**Entropy** is a quantity we can do bookkeeping with. When heat $Q$ enters or leaves a body at kelvin temperature $T$, record $Q/T$:

| Event | Ledger entry |
| --- | --- |
| Heat enters a body | $+Q/T$ |
| Heat leaves a body | $-Q/T$ |
| Energy leaves as work | zero |

The **second law of thermodynamics** says that the total for everything involved **cannot fall**.

**Test it on something familiar.** Let 600 J leak from a 600 K body to a 300 K body:

$$
-\frac{600}{600} + \frac{600}{300} = -1 + 2 = +1 \text{ J/K}
$$

The total rises, so this is allowed. Run it backwards, from cold to hot on its own, and the total is $-1$ J/K. That is forbidden, which matches experience.

#### Worked example 1: how much work from 600 J?

Source at 600 K, sink at 300 K, engine takes in 600 J. The engine repeats a cycle and returns to its starting state, so it adds nothing to the ledger itself.

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Debit the source | $-600/600 = -1.0$ J/K | Heat left a 600 K body. |
| 2. Try 100% efficiency | $W = 600$ J, $Q_c = 0$, total $= -1.0$ J/K | Work posts nothing, so nothing repays the debit. **Forbidden.** |
| 3. Repay the debit | $Q_c/300 \ge 1.0$, so $Q_c \ge 300$ J | Only heat sent into the sink adds a positive entry. |
| 4. Find the most work | $W \le 600 - 300 = 300$ J | Energy is conserved. |
| 5. Efficiency | $300/600 = 50\%$ | This is the ceiling for these temperatures. |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 390" role="img" font-family="sans-serif">  
<title>Entropy ledger of an ideal heat engine (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="390" fill="`#ffffff`" />  
<rect x="160" y="15" width="320" height="62" rx="6" fill="`#fde2d5`" stroke="`#b3441e`" />  
<text x="320" y="41" text-anchor="middle" font-size="16" fill="`#1a1a1a`">Hot source, 600 K</text>  
<text x="320" y="64" text-anchor="middle" font-size="14" fill="`#1a1a1a`">ledger: −1.0 J/K</text>  
<line x1="320" y1="77" x2="320" y2="134" stroke="`#b3441e`" stroke-width="10" />  
<polygon points="308,132 332,132 320,148" fill="`#b3441e`" />  
<text x="338" y="112" font-size="14" fill="`#1a1a1a`">600 J of heat</text>  
<circle cx="320" cy="188" r="40" fill="`#eeeeee`" stroke="`#333333`" />  
<text x="320" y="193" text-anchor="middle" font-size="15" fill="`#1a1a1a`">Engine</text>  
<line x1="360" y1="188" x2="500" y2="188" stroke="`#2e7d32`" stroke-width="6" />  
<polygon points="498,178 498,198 514,188" fill="`#2e7d32`" />  
<text x="440" y="172" text-anchor="middle" font-size="14" fill="`#1a1a1a`">300 J of work</text>  
<text x="440" y="213" text-anchor="middle" font-size="13" fill="`#1a1a1a`">no entropy entry</text>  
<line x1="320" y1="228" x2="320" y2="277" stroke="`#1f5f99`" stroke-width="5" />  
<polygon points="311,275 329,275 320,290" fill="`#1f5f99`" />  
<text x="338" y="260" font-size="14" fill="`#1a1a1a`">300 J rejected heat</text>  
<rect x="160" y="290" width="320" height="62" rx="6" fill="`#dcebf7`" stroke="`#1f5f99`" />  
<text x="320" y="316" text-anchor="middle" font-size="16" fill="`#1a1a1a`">Cold sink, 300 K</text>  
<text x="320" y="339" text-anchor="middle" font-size="14" fill="`#1a1a1a`">ledger: +1.0 J/K</text>  
<text x="320" y="377" text-anchor="middle" font-size="14" fill="`#1a1a1a`">Total: −1.0 + 1.0 = 0, the best the rule allows</text>  
</svg>

#### From numbers to the general rule

Write the same steps with symbols, using $T_h$ for the source and $T_c$ for the sink:

$$
\frac{Q_c}{T_c} - \frac{Q_h}{T_h} \ge 0 \quad\Rightarrow\quad Q_c \ge Q_h\frac{T_c}{T_h}
$$

Since $W = Q_h - Q_c$, dividing by $Q_h$ gives the **Carnot efficiency limit**:

$$
\eta \le 1 - \frac{T_c}{T_h}
$$

This is why the cooling tower exists. Its rejected heat is what repays the ledger. Real plants must reject **more** than the minimum, because friction and heat flowing across temperature gaps add entropy that also has to be carried away.

**Misconception: "enough engineering can reach 100%."** Reaching 100% would need a sink at 0 K or an infinitely hot source. Better engineering moves a plant **toward** the ceiling. A hotter source or colder sink **raises** the ceiling.

---

### Heat Rate: The Number in the Filing

A **heat rate** is the fuel heat used to produce one kilowatt-hour of electricity. It is usually quoted in **Btu** (British thermal unit, about 1,055 J) per kWh.

One kWh of electricity equals 3,412 Btu, so:

$$
\eta = \frac{3{,}412}{\text{heat rate}} \qquad \text{heat rate} = \frac{3{,}412}{\eta}
$$

It works like a car's litres per 100 km: it is input per unit of output, so **lower is better**. Unlike the car figure, it converts to a percentage, because input and output are both energy.

#### Worked example 2: judge both documents

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Filing's efficiency | $3{,}412 / 10{,}500 = 32.5\%$ | Electricity out divided by fuel heat in. |
| 2. Ceiling at 800 K and 300 K | $1 - 300/800 = 62.5\%$ | No engine between these temperatures can beat it. |
| 3. Lowest possible heat rate | $3{,}412 / 0.625 \approx 5{,}459$ Btu/kWh | A ceiling on efficiency is a floor on heat rate. |
| 4. Vendor's 65% claim | $65\% > 62.5\%$ | **Impossible** at the stated temperatures. |

The filing's unit is possible: it reaches about half of an 800 K to 300 K ceiling, assuming it runs at those temperatures.

**Misconception: "a higher heat rate means a better plant."** Compare two plants, each making 1 kWh:

| Plant | Fuel heat used | Efficiency |
| --- | --- | --- |
| Heat rate 7,800 | 7,800 Btu | 43.7% |
| Heat rate 10,500 | 10,500 Btu | 32.5% |

The higher number burns about 35% more fuel for the same electricity.

**Real yardsticks [Verified], US average operating heat rates for 2025** ([EIA Table 8.1](https://www.eia.gov/electricity/annual/html/epa_08_01.html)):

- Coal: 10,647 Btu/kWh, about 32.0% efficient. [eia](https://www.eia.gov/electricity/annual/html/epa_08_01.html)
- Natural gas: 7,781 Btu/kWh, about 43.9%. [eia](https://www.eia.gov/electricity/annual/html/epa_08_01.html)
- Nuclear: 10,443 Btu/kWh, about 32.7%. This figure is based on tested unit heat rates. [eia](https://www.eia.gov/electricity/annual/html/epa_08_01.html)

---

### Faded Example

A hypothetical plant has a 477 °C source, a 27 °C sink and a heat rate of 9,480 Btu/kWh. It takes in 1,500 J.

| Step | Your work |
| --- | --- |
| 1. Convert to kelvin | 750 K and 300 K |
| 2. Debit the source | $-1{,}500/750 = -2.0$ J/K |
| 3. Minimum rejected heat | ? |
| 4. Maximum work and ceiling | ? |
| 5. Actual efficiency | ? |
| 6. Share of the ceiling reached | ? |

> [!question] Fill in steps 3 to 6  
> Work each one before opening the answer.

> [!check]- Answer & Why  
> 3. $Q_c/300 \ge 2.0$, so $Q_c \ge 600$ J. The sink entry must repay the debit.  
> 4. $W \le 1{,}500 - 600 = 900$ J, so the ceiling is $900/1{,}500 = 60\%$. This matches $1 - 300/750$.  
> 5. $3{,}412/9{,}480 = 36.0\%$. The heat rate describes what the plant actually does.  
> 6. $36.0/60 = 60\%$ of the ceiling. The plant is below the limit, so the figures are consistent.

---

### Boundary Conditions & Failure Modes

```mermaid
flowchart TD
    A[Claim about a power source] --> B{Does it turn heat into work?}
    B -- No --> C[Carnot limit does not apply]
    B -- Yes --> D[Convert temperatures to kelvin]
    D --> E[Compute ceiling: 1 minus Tc over Th]
    A2[Quoted heat rate] --> F[Efficiency: 3412 over heat rate]
    E --> G{Efficiency above ceiling?}
    F --> G
    G -- Yes --> H[Claim or data is wrong]
    G -- No --> I[Allowed by the limit, not yet proven]
```

| Failure mode | What goes wrong |
| --- | --- |
| Using Celsius | $1 - 27/327$ gives 92%. The correct value for 600 K and 300 K is 50%. |
| Applying it to hydro, wind or solar panels | They do not make electricity by running a heat engine between these temperatures, so this formula is not their limit. |
| Treating the ceiling as a forecast | It is a best case. Real plants fall well below it. |
| Temperatures vary inside the plant | Using the highest source and lowest sink temperatures gives a generous upper bound. |
| Comparing unlike heat rates | Check whether electricity is **net** (after the plant's own use) or **gross**, whether fuel heat is counted on the same basis, and whether the figure is a full-load test or an operating average. |
| Calling the lowest heat rate the cheapest plant | It indicates less fuel per kWh. It says nothing about fuel price or fixed costs. |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: the proposal  
> A vendor offers a steam plant with a 627 °C source, a 27 °C sink and a heat rate of 5,000 Btu/kWh. Using an entropy ledger with 900 J of input heat, find the ceiling. Is the offer possible?

> [!check]- Answer & Why  
> The temperatures are 900 K and 300 K. The source entry is $-900/900 = -1.0$ J/K, so $Q_c \ge 300$ J and $W \le 600$ J. The ceiling is **66.7%**.
>
> The claim is $3{,}412/5{,}000 = 68.2\%$, which is **impossible**. Equivalently, the lowest allowed heat rate is about 5,118 Btu/kWh, and 5,000 is below it.

> [!question] Problem 2: the filing  
> A filing calls Unit B (12,000 Btu/kWh) better than Unit A (9,000 Btu/kWh) "because its figure is higher". Assess this.

> [!check]- Answer & Why  
> It is backwards. A is about **37.9%** efficient and B about **28.4%**. For each kWh, B burns 3,000 Btu more, or one third more fuel than A. Heat rate counts input, so a higher value means more input for the same output.

> [!question] Transfer: a storage claim  
> A company heats a rock bed to 600 K with an electric heater, then runs a heat engine from the rocks, rejecting heat at 300 K. It says you get back 90% of the electricity you put in. Assume the rocks stay at 600 K and nothing leaks. Assess the claim.

> [!check]- Answer & Why  
> **Impossible.** Even if the heater turns all the electricity into heat, the engine can return at most $1 - 300/600 = 50\%$ of that heat as work. Along the chain, $100\% \times 50\% = 50\%$ at most.
>
> Electricity saved as heat is not like fuel kept in a tank and handed back intact. To allow 90% with a 300 K sink, you would need $300/T_h \le 0.10$, or $T_h \ge 3{,}000$ K.

---

### Retention Anchors

**Decision triggers**

- You see "heat rate": divide 3,412 by it.
- You see an efficiency claim for a heat engine: ask for both temperatures.
- You see heat turned back into electricity: apply the ceiling to that step.

**Invariants**

- Total entropy cannot fall.
- $\eta \le 1 - T_c/T_h$, in kelvin.
- Lower heat rate means higher efficiency, when both figures use the same basis.

**Error traps**

- "Better engineering will reach 100%." The rejected heat is required.
- "Higher heat rate is better." It means more fuel per kWh.
- "Below the ceiling, so the claim is true." It only passes this one test.
