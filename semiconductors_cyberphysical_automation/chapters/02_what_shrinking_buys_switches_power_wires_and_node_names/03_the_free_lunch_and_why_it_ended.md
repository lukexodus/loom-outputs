## The free lunch and why it ended

For decades, shrinking a chip's switches gave **more switches and faster switches with no extra heat per square centimeter**. That was the free lunch. This unit shows why it was free and which ingredient ran out.

### Advance Organizer

You have seen how die size and defects set the cost of a good die, and what one switch flip costs in time and energy. Now you put *millions of flipping switches side by side* and ask whether the chip can stay cool.

Three refreshers:

- **Millimeters to nanometers:** 1 nm is a billionth of a meter, and shrinking a square's side to 0.7× shrinks its area to 0.7 × 0.7 ≈ 0.49×.
- **Percentages that compound:** repeated changes multiply, so doubling three times gives 8×, not 6×.
- **Cost of one flip:** delay is about $C \times V \div I$, and energy is about $C \times V^2$.

Here $C$ is capacitance (how much charge must be moved per volt), $V$ is voltage and $I$ is the current the switch can drive. Some books put ½ in the energy formula. It cancels in the ratios used here.

> [!question] Entry Prediction  
> A chip is redesigned so every length in each switch is 0.7× as long, and the voltage is also 0.7×. Twice as many switches now fit in each square centimeter, and each flips about 1.43× as often. Does the heat from each square centimeter **(a)** nearly triple, **(b)** double, **(c)** stay about the same, or **(d)** halve? Commit before reading on.

> [!check]- Answer & Why  
> **(c), about the same.** "Twice as many" and "1.43× as often" push heat up by about 2.9×. But each flip now costs only about 0.34× as much energy. $2.04 \times 1.43 \times 0.34 \approx 1.0$. If you picked (a), you probably counted the extra activity and missed the cheaper flips.

### Intuition to Formalism

#### Concrete: one square centimeter, before and after

These are round teaching numbers, not a real product.

| One square centimeter | Before | After one shrink |
| --- | --- | --- |
| Switch side length | 100 nm | 70 nm |
| Number of switches | 100 million | about 204 million |
| Average power per switch | 0.1 µW | about 0.049 µW |
| **Total heat** | **10 W** | **about 10 W** |

A µW is a millionth of a watt. The crowd of switches doubled, but each one draws half the power.

#### Representational: the ratio table (worked example)

Every entry is "new ÷ old". The recipe shrinks all lengths **and the voltage** by the same factor, 0.7. It is called **Dennard scaling**, after Robert Dennard, whose team at IBM described it in 1974.

| Step | Quantity | Ratio | Why |
| --- | --- | --- | --- |
| 1 | Length | 0.7 | The design choice |
| 2 | Area per switch | 0.49 | $0.7 \times 0.7$ |
| 3 | Switches per cm² | 2.04 | $1 \div 0.49$ |
| 4 | Voltage $V$ | 0.7 | Distances are 0.7×, so the voltage *per nanometer* stays the same and thin layers are not overstressed |
| 5 | Capacitance $C$ | 0.7 | Facing area falls to 0.49×, which lowers $C$. The gap also falls to 0.7×, which raises it. $0.49 \div 0.7 = 0.7$ |
| 6 | Current $I$ | 0.7 | A shorter path and thinner insulator help, the lower voltage hurts, and the net is 0.7 (taken from transistor physics) |
| 7 | Delay $CV/I$ | 0.7 | $0.7 \times 0.7 \div 0.7$ |
| 8 | Flips per second $f$ (clock) | 1.43 | $1 \div 0.7$ |
| 9 | Energy per flip $CV^2$ | 0.34 | $0.7 \times 0.7^2$ |
| 10 | Power per switch | 0.49 | $0.34 \times 1.43$ (energy × rate) |
| 11 | **Power per cm²** | **1.00** | $0.49 \times 2.04$ |

The **clock** is the chip's shared beat. A faster clock means more steps, and more flips, each second.

Row 11 is **power density**: watts per square centimeter. It matters because a cooler has to pull heat out *through the chip's surface*.

#### Abstract: the invariant rule

Let $s$ be the length ratio, $v$ the voltage ratio and $f$ the clock ratio. Multiply capacitance, voltage squared, clock and switch count:

$$
\text{power density ratio} = s \times v^2 \times f \times \frac{1}{s^2} = \frac{v^2 f}{s}
$$

If the clock takes the full speed-up, $f = 1/s$, and this becomes:

$$
\text{power density ratio} = \left(\frac{v}{s}\right)^2
$$

**Heat per area stays flat when voltage shrinks as much as length does.** This assumes the same fraction of switches flips each cycle, and it counts switching power only.

> [!question] Faded step: freeze the voltage  
> Lengths still shrink to 0.7×, but voltage stays put ($v = 1$). Assume the current is unchanged, so delay is still 0.7× and the clock can rise 1.43×. Fill in: energy per flip = ?, power per switch = ?, power per cm² = ?

> [!check]- Answer & Why  
> Energy per flip $= 0.7 \times 1^2 = 0.7$. Power per switch $= 0.7 \times 1.43 = 1.0$. Power per cm² $= 1.0 \times 2.04 \approx 2.04$.
>
> Each switch now draws **as much power as its bigger ancestor**, and you have packed in twice as many. Heat per area doubles with one shrink.

### First-Principles Mechanism & Misconceptions

#### Why the voltage could not keep falling

A transistor starts conducting when its gate voltage passes a turn-on level, called the **threshold voltage**. Its speed depends on how far the supply voltage sits *above* that level. So if you lower the supply and want to keep the speed, you must lower the threshold too.

The catch is that "off" is not perfectly off. Some current still seeps through, which is the leakage you met earlier. At room temperature, **each 0.1 V cut in threshold multiplies this seepage by roughly 10** (a round figure).

| Threshold voltage | Leakage, relative |
| --- | --- |
| 0.4 V | 1 |
| 0.3 V | 10 |
| 0.2 V | 100 |
| 0.1 V | 1,000 |

Think of a door with a weaker and weaker spring: it opens more easily, but it also stops staying shut.

This creates the **voltage floor set by leakage**. Below a certain threshold, the power wasted by "off" switches is too large to accept. The threshold stops falling, so the supply voltage largely stops falling with it. Around the mid-2000s, supply voltage stalled near 1 V. It has since crept down only to roughly 0.7–0.8 V in advanced logic.

**Boundary conditions**

- The floor is a trade-off, not one exact number. A battery sensor that can run slowly may choose a different voltage from a fast server.
- The steepness of the leakage ladder depends on temperature. Ordinary transistors at room temperature cannot do much better than 0.06 V per 10×.
- Later transistor shapes, with the gate wrapped further around the current path, control leakage better. They bought some voltage reduction but did not restore the old recipe.
- Leakage adds heat **on top of** the ratios in the tables above.

#### From voltage floor to power wall

```mermaid
flowchart TD
    A["Shrink the switches"] --> B["To stay cool, voltage should shrink too"]
    B --> C["Keeping speed then needs a lower threshold"]
    C --> D["Lower threshold: leakage multiplies"]
    D --> E["Voltage nearly stops falling"]
    A --> F["More switches per cm²"]
    E --> G["Flip energy falls less than before"]
    F --> H["Faster clock would raise heat per cm²"]
    G --> H
    H --> I["Cooling limit: the power wall"]
    I --> J["Hold the clock down, or keep parts idle"]
```

The **power wall** is the point where performance is limited by how much heat you can remove, rather than by how fast a switch can flip.

For scale, a kitchen hot plate putting 1,000 W into 200 cm² gives 5 W/cm². A large processor can average tens of watts per cm², with small hot spots far higher. Ordinary cooling runs out somewhere around the order of 100 W/cm².

#### Misconception 1: "Every shrink still keeps power density in check"

> [!question] Predict  
> A roadmap says: "Our next shrink is 0.7×, so heat per area stays flat, as it always has." What one number would you ask for?

> [!check]- Answer & Why  
> Ask for the **voltage ratio** (and then the clock ratio).
>
> **Refute:** heat stayed flat because of $v = s$, not because things got small. With $v = 1$ and the clock pushed, the ratio is 2.04.
>
> **Repair:** "A shrink keeps heat per area flat *only if* voltage, clock and switching activity together allow it."

#### Misconception 2: "Clock speeds leveled off because designers stopped trying"

> [!question] Predict  
> If switches can still be made to flip faster, why would a company decline to sell the faster clock?

> [!check]- Answer & Why  
> **Refute:** designers were pushing hard. Desktop clocks went from about 100 MHz in 1994 to 3.8 GHz in 2004, helped by both shrinking and design changes. In 2004 Intel dropped its announced 4 GHz Pentium 4. Since then, peak clocks have only crept to around 6 GHz. Enthusiasts using liquid nitrogen have passed 8 GHz, which shows that switches can go faster when heat is removed by extreme means.
>
> **Repair:** the limit is **heat that can be removed affordably**. Effort shifted toward several **cores** (complete processors on one chip) and toward doing more work per clock beat.

#### Misconception 3: "A smaller nanometer figure means proportionally faster and cheaper"

> [!question] Predict  
> A slide says "0.7× size, therefore 30% cheaper and 43% faster." Which part follows?

> [!check]- Answer & Why  
> **Neither follows from size alone.**
>
> **Refute:** the 43% speed-up assumed that delay falls and the chip can afford the heat. Cost depends on what a good die costs, which needs wafer cost, die area and yield.
>
> **Repair:** treat a size figure as a starting clue. Ask for voltage, clock, power, die area and yield.

### Contrasting Cases

| Case | Length $s$ | Voltage $v$ | Clock $f$ | Heat per cm² | Verdict |
| --- | --- | --- | --- | --- | --- |
| A. Dennard shrink | 0.7 | 0.7 | 1.43 | 1.00 | Free lunch |
| B. Voltage stuck, clock pushed | 0.7 | 1.0 | 1.43 | 2.04 | Runs into the wall |
| C. Voltage stuck, clock held | 0.7 | 1.0 | 1.00 | 1.43 | Still hotter |
| Non-example: same chip, clock turned down | 1.0 | 1.0 | 0.7 | 0.70 | Cooler, but nothing shrank |

Case C surprises many people: **holding the clock still is not enough**, if every new switch is kept busy.

To hold heat flat with $v = 1$, you need $f = s = 0.7$. Two shrunken copies of an old core fit in about the old area. At 0.7× clock each, they can do about $2 \times 0.7 = 1.4$ times the work, **but only if the job splits cleanly in two**. A job that cannot be split runs at 0.7× speed.

Across several shrinks, the differences compound:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 270" width="100%" role="img" font-family="sans-serif" font-size="11" fill="currentColor">  
<title>Heat per area across three shrinks (svg_diagram)</title>  
<text x="10" y="14" font-weight="bold">Heat per cm², start = 1 (svg_diagram)</text>  
<rect x="10" y="24" width="10" height="10" fill="`#4a90d9`" /><text x="25" y="33">A: Dennard</text>  
<rect x="110" y="24" width="10" height="10" fill="`#e0a030`" /><text x="125" y="33">C: clock held</text>  
<rect x="220" y="24" width="10" height="10" fill="`#d9534f`" /><text x="235" y="33">B: clock pushed</text>  
<line x1="30" y1="230" x2="470" y2="230" stroke="currentColor" />  
<rect x="50" y="210" width="24" height="20" fill="`#4a90d9`" /><rect x="76" y="210" width="24" height="20" fill="`#e0a030`" /><rect x="102" y="210" width="24" height="20" fill="`#d9534f`" />  
<rect x="160" y="210" width="24" height="20" fill="`#4a90d9`" /><rect x="186" y="201.4" width="24" height="28.6" fill="`#e0a030`" /><rect x="212" y="189.2" width="24" height="40.8" fill="`#d9534f`" />  
<rect x="270" y="210" width="24" height="20" fill="`#4a90d9`" /><rect x="296" y="189.2" width="24" height="40.8" fill="`#e0a030`" /><rect x="322" y="146.8" width="24" height="83.2" fill="`#d9534f`" />  
<rect x="380" y="210" width="24" height="20" fill="`#4a90d9`" /><rect x="406" y="171.6" width="24" height="58.4" fill="`#e0a030`" /><rect x="432" y="60" width="24" height="170" fill="`#d9534f`" />  
<g text-anchor="middle">  
<text x="62" y="206">1</text><text x="88" y="206">1</text><text x="114" y="206">1</text>  
<text x="172" y="206">1</text><text x="198" y="197">1.4</text><text x="224" y="185">2.0</text>  
<text x="282" y="206">1</text><text x="308" y="185">2.0</text><text x="334" y="142">4.2</text>  
<text x="392" y="206">1</text><text x="418" y="167">2.9</text><text x="444" y="56">8.5</text>  
<text x="88" y="247">start</text><text x="198" y="247">1 shrink</text><text x="308" y="247">2 shrinks</text><text x="418" y="247">3 shrinks</text>  
</g>  
</svg>

> [!question] Faded example: partial voltage scaling  
> A shrink has $s = 0.7$ and $v = 0.9$. (1) With the clock pushed 1.43×, what is the heat ratio? (2) What clock ratio would hold heat flat?

> [!check]- Answer & Why  
> (1) $(v/s)^2 = (0.9/0.7)^2 \approx 1.65$. Some voltage reduction helps, but not enough.
>
> (2) Set $v^2 f / s = 1$, so $f = s / v^2 = 0.7 / 0.81 \approx 0.86$. The clock would have to **fall** about 14%.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why supply voltage stopped shrinking. Then say how much leakage grows if the threshold falls from 0.3 V to 0.1 V.

> [!check]- Answer & Why  
> Keeping speed at a lower supply needs a lower threshold. A lower threshold makes "off" switches leak exponentially more, so the threshold and therefore the supply nearly stall. A 0.2 V drop is two steps of 10×, giving **100×**. The growth multiplies; it does not add.

> [!question] 2. Discrimination  
> Which statement is consistent with Dennard scaling, which has a gap, and which is not a shrink?
>
> - (a) "Lengths 0.7×, voltage 0.7×, clock 1.43×, same cooler."
> - (b) "Lengths 0.7×, voltage unchanged, clock 1.43×, same cooler."
> - (c) "Lengths unchanged, voltage 0.9×, clock unchanged."

> [!check]- Answer & Why  
> (a) is consistent: $v = s$, so the ratio is 1.
>
> (b) has a gap: the ratio is 2.04 if the same fraction of switches stays busy. The claim needs more cooling, less activity or a lower clock.
>
> (c) is not a shrink. It is a voltage reduction, with heat at $0.9^2 = 0.81$. It may be worthwhile, provided the switches remain fast enough at the lower voltage.

> [!question] 3. Novel transfer: the factory cabinet  
> A camera computer inspects parts inside a sealed factory cabinet. Its 1 cm² chip draws 10 W of switching power, and the cabinet can safely remove 12 W. A vendor offers a new chip of the same die area with $s = 0.7$, $v = 0.9$, about twice the switches, all as busy as before, and a 1.43× clock. Do you accept? What is the largest clock ratio that fits, and what has the estimate left out?

> [!check]- Answer & Why  
> **Do not accept as pitched.** Heat would be about $10 \times 1.65 = 16.5$ W, above 12 W.
>
> The allowed ratio is 1.2. From $v^2 f / s = 1.2$: $f = 1.2 \times 0.7 / 0.81 \approx 1.04$. Only about a 4% clock rise fits.
>
> Leakage was left out, so the real margin is probably smaller. Also ask how hot the factory floor gets, and what fraction of switches the inspection job really keeps busy. A less busy chip could make the pitch workable, but the vendor has to show it.

> [!question] 4. Spiral link: one switch, three situations  
> A switch side goes from 40 nm to 28 nm. The old values are $C = 1.0$ fF (femtofarad, $10^{-15}$ farad), $V = 1.0$ V and $I = 50$ µA. Find delay and energy for: the old switch; a Dennard shrink (all of $C$, $V$, $I$ at 0.7×); and a stuck-voltage shrink ($C$ at 0.7×, $V$ and $I$ unchanged). What is the area ratio?

> [!check]- Answer & Why
>
| Case | Delay $CV/I$ | Energy $CV^2$ |
| --- | --- | --- |
| Old | 20 ps | 1.0 fJ |
| Dennard | 14 ps | about 0.34 fJ |
| Voltage stuck | 14 ps | 0.70 fJ |
>
> A ps is a trillionth of a second, and an fJ is $10^{-15}$ joule. The area ratio is $28^2 / 40^2 = 0.49$.
>
> In this simplified model, both shrinks are equally fast. The stuck-voltage switch pays about **twice the energy per flip**, and that difference is the lost free lunch.

### Retention Anchors

**Primitives**

- **Dennard scaling:** lengths and voltage shrink together, so power per area stays flat.
- **Voltage floor:** lowering the threshold multiplies leakage, so voltage cannot keep falling freely.
- **Power wall:** removable heat per area limits performance.
- **Ratio rule:** heat per area $= v^2 f / s$.

**Causal edges**

- Lower threshold → much more leakage → voltage nearly stalls.
- Voltage stalls + more switches + faster clock → hotter chip.
- Heat limit → restrained clocks, more cores, or parts left idle.

**Refuted**

- "Every shrink keeps heat in check." Check the voltage, clock and activity.
- "Designers stopped trying for speed." They hit a heat limit and changed direction.
- "Smaller number means proportionally faster and cheaper." Size alone establishes neither.

**Next:** even where switches improve, wires and memory do not keep pace.
