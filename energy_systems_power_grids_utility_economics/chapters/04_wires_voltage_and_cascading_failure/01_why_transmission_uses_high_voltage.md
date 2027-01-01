## Why Transmission Uses High Voltage

### Advance Organizer

Start with a utility's filing in a rate case. The case and its numbers are invented for teaching.

> "We request funds to carry 100 MW over our line at 200 kV instead of 100 kV. The higher voltage will reduce energy lost in the wires."

A commissioner might object: "Voltage is the dangerous, powerful part. Would more of it not waste *more* energy?" By the end of this unit you can settle that with four lines of arithmetic.

**Goal.** Given the power sent, the line voltage and the wire's resistance, derive the line loss and show what doubling the voltage or the power does.

**What you already have**

- **Percentages and loss chains:** you multiply the surviving fractions of each stage to get the fraction that survives the whole chain.
- **Power plant to wall socket:** generation makes electricity, transmission carries it far, and distribution takes it to customers.
- **Fuel to light bulb:** every stage passes on less energy than it receives, and the difference mostly leaves as heat.

**When this procedure applies.** Use it for one line, from a sending end to a receiving end, where you want the energy lost as heat in the wire.

### Three new ideas

**1. Voltage and current**

- **Current** $I$ is how much electric charge flows past a point each second. It is measured in **amperes (A)**.
- **Voltage** $V$ is how much energy each unit of that charge carries between two points. It is measured in **volts (V)**, and 1 kV is 1,000 V.

Energy per unit of charge, times charge per second, gives energy per second, which is power:

$$
P = V \times I
$$

So 1 volt × 1 ampere = 1 watt. The same power can travel as **low voltage with large current** or **high voltage with small current**.

**2. Line loss**

A wire opposes the flow of current. This opposition is its **resistance** $R$, measured in **ohms (Ω)**. Pushing current through it uses up some voltage along the way, called the **voltage drop**:

$$
\text{drop} = I \times R
$$

The lost power is that drop times the current:

$$
\text{loss} = (I \times R) \times I = I^2 R
$$

Here $I^2$ means $I \times I$. The lost power becomes heat.

**3. Step-up and step-down transformers**

A **transformer** is two coils of wire around a shared iron core. It trades voltage against current while passing on nearly all the power. It works with alternating current.

- A **step-up** transformer raises voltage and lowers current, before the long line.
- A **step-down** transformer lowers voltage and raises current, near customers.

```mermaid
flowchart LR
    G["Generator<br/>moderate voltage"] --> U["Step-up transformer<br/>voltage up, current down"]
    U --> L["Transmission line<br/>high voltage, small current"]
    L --> D["Step-down transformer<br/>voltage down, current up"]
    D --> C["Distribution and customers<br/>lower voltage"]
    L -. "loss = I squared R" .-> H["Heat in the wire"]
```

> [!question] Entry Prediction  
> A line carries the same 100 MW over the same wire. Its voltage is doubled. Does the loss double, stay the same, halve, or fall to a quarter?
>
> Then: the voltage stays fixed and the power sent doubles. What happens to the loss? Write down both guesses.

> [!check]- Answer & Why  
> **Doubling the voltage cuts the loss to a quarter.** The same power now needs half the current, and loss depends on current times current: $\frac12 \times \frac12 = \frac14$.
>
> **Doubling the power makes the loss four times as large.** At fixed voltage, twice the power needs twice the current, and $2 \times 2 = 4$.

### Conceptual Why + Worked Example

A water pipe gives a picture of the trade. Water power is pressure times flow, so you can deliver the same power with high pressure and a small flow, or low pressure and a large flow. A large flow loses more to friction along the pipe.

<!-- tapestry-visual:start id=ch04.it01.v1 -->
![Two water pipes drive similar wheels, one from a tall tank with little flow and one from a low tank with heavy flow and more friction.](Attachments/ch04_it01_v1.jpg)
*Pressure stands for voltage, and flow stands for current.*
<!-- tapestry-visual:end id=ch04.it01.v1 -->

Tank pressure maps to voltage, flow to current, and pipe friction to resistance. The picture breaks down in the details: pipe friction does not follow exactly the $I^2R$ rule, and electricity needs a complete loop of conductors.

**Problem.** Send 100 MW into a line whose total wire resistance, out and back, is 10 Ω. Compare 100 kV with 200 kV at the sending end.

| Step | At 100 kV | At 200 kV | Why this step |
| --- | --- | --- | --- |
| 1. Current: $I = P/V$ | 1,000 A | 500 A | The power and voltage fix the current. |
| 2. Voltage drop: $I \times R$ | 10 kV | 5 kV | Less current uses up less voltage in the wire. |
| 3. Loss: $I^2R$ | 10 MW | 2.5 MW | This is the power turned into heat. |
| 4. Loss share: loss / $P$ | 10% | 2.5% | This allows comparison between lines. |
| 5. Power delivered | 90 MW | 97.5 MW | Power sent minus loss. |

**Check.** At 100 kV the far end has $100 - 10 = 90$ kV, and $90 \text{ kV} \times 1{,}000 \text{ A} = 90$ MW. This matches step 5.

#### The trap: which voltage?

You may see loss written as $V^2/R$. That is true only if $V$ is the **drop along the wire**. It is not the line's operating voltage.

- Correct, at 200 kV: the drop is 5 kV, so loss is $5{,}000^2 / 10 = 2.5$ MW.
- Wrong: $200{,}000^2 / 10 = 4{,}000$ MW, which is 40 times the power sent. That is impossible.

Raising the line voltage does not force the wire to use up that voltage. For a given power, it *reduces* the current and therefore the drop.

#### The general formula

Substitute $I = P/V$ into $I^2R$:

$$
\boxed{\text{loss} = \left(\frac{P}{V}\right)^2 R} \qquad\qquad \text{loss share} = \frac{\text{loss}}{P} = \frac{PR}{V^2}
$$

Here $P$ and $V$ are both measured at the sending end.

| Power sent | Voltage | Current | Loss | Loss share |
| --- | --- | --- | --- | --- |
| 100 MW | 100 kV | 1,000 A | 10 MW | 10% |
| 200 MW | 100 kV | 2,000 A | **40 MW** | 20% |
| 100 MW | 200 kV | 500 A | **2.5 MW** | 2.5% |
| 200 MW | 200 kV | 1,000 A | 10 MW | 5% |

Doubling the power does not merely double the loss. There is twice as much current, **and** each ampere loses twice the voltage along the way.

```mermaid
flowchart TD
    A["Same power and wire<br/>voltage doubles"] --> B["Current halves"]
    B --> C["Voltage drop in wire halves"]
    B --> E["Loss = drop x current"]
    C --> E
    E --> F["Loss falls to one quarter"]
```

#### Add the transformers

Suppose each transformer passes on 99.5% of its input. The 200 kV line passes on 97.5%. The loss chain is:

$$
0.995 \times 0.975 \times 0.995 \approx 0.965
$$

About 96.5% gets through. With the 100 kV line at 90%, the same chain gives about 89.1%. The transformers cost a little, and higher voltage can save much more.

### Faded Example

A line has $R = 1.5$ Ω and receives 120 MW at 60 kV. A proposal raises the voltage to 180 kV.

> [!question] Fill in steps 2 to 5
>
> 1. Current: $I = 120{,}000{,}000 / 60{,}000 = 2{,}000$ A
> 2. Loss at 60 kV: ______
> 3. Loss share at 60 kV: ______
> 4. Using only the voltage ratio, loss at 180 kV: ______
> 5. Check step 4 by finding the new current and using $I^2R$: ______

> [!check]- Answer & Why  
> 2. $2{,}000^2 \times 1.5 = 6{,}000{,}000$ W $= 6$ MW. Square the current before multiplying by resistance.  
> 3. $6/120 = 5\%$.  
> 4. The voltage is 3 times as large, so the loss is $1/3^2 = 1/9$ as large: $6/9 \approx 0.67$ MW.  
> 5. $I = 120{,}000{,}000/180{,}000 \approx 667$ A, and $667^2 \times 1.5 \approx 0.67$ MW. The two routes agree.

### Boundary Conditions & Failure Modes

**The quarter rule holds other things fixed.** It assumes the same power sent and the same resistance. A rebuilt line with different wire needs its new $R$.

**Do not use average power when power varies.** Take the 10 Ω line at 100 kV for two hours, at 50 MW and then 150 MW.

| Method | Hour 1 loss | Hour 2 loss | Total energy lost |
| --- | --- | --- | --- |
| Hour by hour | 2.5 MWh | 22.5 MWh | **25 MWh** |
| Using the 100 MW average | 10 MWh | 10 MWh | 20 MWh |

Squaring makes high-demand hours count disproportionately. Calculate each hour's loss, **then** add.

**Savings shrink at each further doubling.** For 100 MW on the 10 Ω line, going from 100 to 200 kV saves 7.5 MW. Going from 200 to 400 kV saves only about 1.9 MW.

**Higher voltage is not free.** It needs more insulation, more clearance around the wires and costlier equipment. At very high voltage, some energy also leaks into the surrounding air. $I^2R$ does not count that leak.

**The model is simplified.** Real alternating-current grids usually use three sets of conductors and need extra factors to get exact amperes and losses. Use this unit for the principle and for comparisons under the same conditions, not for engineering design.

**Ordinary transformers do not work on steady direct current.** High-voltage direct-current lines use electronic converters at their ends, which have losses of their own.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: a growing town  
> A line with $R = 6$ Ω receives 150 MW at 150 kV.
>
> 1. Find the loss and loss share.
> 2. The power sent grows to 225 MW. Find the new loss and share.
> 3. What does operating at 300 kV do at 225 MW?
> 4. What voltage would keep the loss at its original number of megawatts while sending 225 MW?

> [!check]- Answer & Why
>
> 1. $I = 1{,}000$ A. Loss $= 1{,}000^2 \times 6 = 6$ MW, or 4%.
> 2. $I = 1{,}500$ A. Loss $= 13.5$ MW, or 6%. Power rose 1.5 times, so loss rose $1.5^2 = 2.25$ times.
> 3. Doubling voltage quarters the loss: $13.5/4 = 3.375$ MW, or 1.5%.
> 4. The same loss on the same wire needs the same current, 1,000 A. So $V = 225{,}000{,}000/1{,}000 = 225$ kV.

> [!question] Transfer: audit a filing  
> A line has $R = 8$ Ω and operates at 100 kV. It receives 60 MW for half the hours of the year and 140 MW for the other half. A year has 8,760 hours.
>
> The filing says: "Average power is 100 MW, so use the loss at 100 MW for the whole year. Doubling voltage to 200 kV will halve that loss."
>
> Lost energy is worth $50 per MWh. The rebuild requires a level annual payment of $5 million. Assume $R$ is unchanged and ignore transformer differences.
>
> Find both errors, the yearly energy saved, and whether loss savings alone cover the payment.

> [!check]- Answer & Why  
> **Error 1: averaging power first.** At 60 MW the loss is $600^2 \times 8 = 2.88$ MW. At 140 MW it is $1{,}400^2 \times 8 = 15.68$ MW. With equal hours, the average **loss** is 9.28 MW, or about 81,300 MWh per year. The filing's method gives only about 70,100 MWh.
>
> **Error 2: halving.** Doubling voltage halves current, so loss falls to one quarter: 2.32 MW, or about 20,300 MWh per year.
>
> **Savings:** about $81{,}300 - 20{,}300 = 61{,}000$ MWh per year, worth about $3.05 million.
>
> **Decision:** this does not cover the $5 million payment, leaving about $1.95 million per year to be justified by other benefits. The filing understated the savings, yet correcting it still does not make the case on losses alone.

### Retention Anchors

**Decision triggers**

- "Higher voltage" → ask whether power and resistance stay the same.
- "More power on this line" → square the ratio of new power to old, if voltage and wire are unchanged.
- "Annual losses" → calculate losses over time before adding them.

**Invariants**

- $I = P/V$
- $\text{loss} = I^2R = (P/V)^2 R$
- At fixed power and wire, **double the voltage, quarter the loss**.
- At fixed voltage and wire, **double the power, four times the loss** and twice the loss share.

**Error traps**

- Putting the line's operating voltage into $V^2/R$.
- Saying doubled voltage halves the loss.
- Calculating annual loss from average power.
- Treating a lower loss as proof that an upgrade is worth its cost.
