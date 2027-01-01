## Wires and memory don't keep up

### Advance Organizer

You have seen that shrinking a transistor can make it switch faster, and that leakage and heat limit how far that goes. This unit adds two more limits:

1. The **wires** that connect transistors do not speed up when they get thinner.
2. Different kinds of **circuit** do not shrink by the same amount.

Together they explain why a roadmap can truthfully promise much better transistors while the finished chip improves far less.

**Three refreshers**

- **Charge, voltage, current, resistance:** current is charge moving per second, and $V = I \times R$.
- **Charge buckets:** a capacitance $C$ is like a bucket that holds charge $Q = C \times V$.
- **One flip:** switching takes about $C \times V \div I$ seconds, the charge to move divided by the rate of moving it.

> [!question] Entry Prediction  
> A new manufacturing generation makes every wire 0.7 times as wide and 0.7 times as tall. Transistors now switch in 0.7 times the old time. One signal wire must still cross 5 mm of chip.
>
> Does that wire's delay (a) fall to about 0.7 times, (b) stay about the same, or (c) roughly double? Write down a choice and one reason.

> [!check]- Answer & Why  
> **(c), roughly double.** The thinner wire has about half the cross-section, so about twice the resistance. It is still 5 mm long, and the charge needed to fill it is about the same. The same charge through twice the resistance takes about twice as long. If you chose (a), you applied the transistor's improvement to something that is not a transistor.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: filling a tank through a pipe

Picture two identical tanks filled from the same water supply, one through a wide pipe and one through a narrow pipe. The narrow one takes longer. The tank is no bigger; the water just arrives more slowly.

<!-- tapestry-visual:start id=ch02.it04.v1 -->
![Two equal tanks at the same moment: the one fed by a wide pipe is nearly full, the one fed by a narrow pipe is partly full.](Attachments/ch02_it04_v1.jpg)
*Same tank, narrower path, longer fill time.*
<!-- tapestry-visual:end id=ch02.it04.v1 -->

In this analogy the pipe is the wire, the water pressure is voltage, the water flow is current, the tank is the capacitance to be charged, and the fill time is the delay.

The analogy breaks in two places. A wire's "tank" is spread along the pipe itself, so a longer wire means more resistance **and** more to fill. Also, do not borrow numbers from plumbing: a wire's resistance goes exactly as one over its cross-section area, while water flow follows a different rule.

#### Representational: look at the wire end-on

The **cross-section** is the face you would see if you sliced across the wire: width times height.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 215" width="100%" role="img" aria-label="Wire cross-section before and after shrinking (svg_diagram)">  
<title>Wire cross-section before and after shrinking (svg_diagram)</title>  
<text x="270" y="20" text-anchor="middle" font-size="14" fill="currentColor">Wire seen end-on (svg_diagram)</text>  
<text x="130" y="50" text-anchor="middle" font-size="13" fill="currentColor">Old</text>  
<rect x="100" y="60" width="60" height="120" fill="`#c87533`" stroke="currentColor" />  
<text x="130" y="200" text-anchor="middle" font-size="13" fill="currentColor">width 100 nm</text>  
<text x="92" y="124" text-anchor="end" font-size="13" fill="currentColor">height 200 nm</text>  
<line x1="195" y1="150" x2="330" y2="150" stroke="currentColor" stroke-width="2" />  
<polygon points="330,144 342,150 330,156" fill="currentColor" />  
<text x="268" y="120" text-anchor="middle" font-size="13" fill="currentColor">area × 0.49</text>  
<text x="268" y="140" text-anchor="middle" font-size="13" fill="currentColor">resistance × 2.04</text>  
<text x="391" y="86" text-anchor="middle" font-size="13" fill="currentColor">New</text>  
<rect x="370" y="96" width="42" height="84" fill="`#c87533`" stroke="currentColor" />  
<text x="391" y="200" text-anchor="middle" font-size="13" fill="currentColor">width 70 nm</text>  
<text x="420" y="142" text-anchor="start" font-size="13" fill="currentColor">height 140 nm</text>  
</svg>

#### Abstract: the two rules

**Wire resistance** rises with length $L$ and falls with cross-section (width $w$ times height $h$):

$$
R = \rho \times \frac{L}{w \times h}
$$

Here $\rho$ ("rho") is the **resistivity**, a number saying how strongly the material itself resists. Copper's is low.

**Wire delay** (engineers say **RC delay**) is roughly the wire's resistance times its capacitance:

$$
t_{\text{wire}} \approx R \times C
$$

This is the one-flip rule again. The charge to deliver is $C \times V$, and the current is about $V \div R$. Dividing one by the other cancels $V$ and leaves $R \times C$. (Because both are spread along the wire, the true value is about half this. We compare ratios, so the half cancels.)

#### Worked Example 1: shrink a 1 mm wire

These are round teaching numbers. Use $\rho = 1.7 \times 10^{-8}\ \Omega\cdot\text{m}$ for copper, and a capacitance of 200 fF per mm (1 fF, a femtofarad, is $10^{-15}$ F).

| Step | Old wire | New wire | Why this step |
| --- | --- | --- | --- |
| Cross-section | 100 nm × 200 nm $= 2 \times 10^{-14}$ m² | 70 nm × 140 nm $= 9.8 \times 10^{-15}$ m² | Both sides shrink, so area falls by $0.7^2 = 0.49$ |
| Resistance | 850 Ω | about 1,735 Ω | Same length through half the area |
| Capacitance | 200 fF | 200 fF | Explained below |
| Delay $R \times C$ | 170 ps | about 347 ps | 1 ps (picosecond) $= 10^{-12}$ s |

The wire is about **2.04 times slower**, although nothing about it got longer.

**Why does capacitance stay put?** A wire stores charge against its neighbours. More facing area stores more; a wider gap stores less. After the shrink, each millimetre of side wall is 0.7 times as tall, but the gap to the neighbour is also 0.7 times as wide. The two effects cancel.

#### Worked Example 2: a whole signal path

A chip steps forward on a steady beat called the **clock**. Each tick must be long enough for the slowest chain of switches and wires, the slowest **path**, to finish.

Suppose that path takes 100 ps today, and the shrink is 0.7 in wire width, height and spacing.

| Part of the path | Old | Factor | New | Why |
| --- | --- | --- | --- | --- |
| Transistors switching | 70 ps | 0.7 | 49 ps | The transistors got faster |
| Short wires between neighbours | 20 ps | 1.0 | 20 ps | Length also shrinks: $R$ is $0.7 \div 0.49 = 1.43$ times, $C$ is 0.7 times |
| One long wire across the chip | 10 ps | 2.04 | 20.4 ps | Length stays: $R$ is 2.04 times, $C$ is unchanged |
| **Total** | **100 ps** |  | **89.4 ps** | Delays along a path add |

Transistors alone would allow $1 \div 0.7 = 1.43$ times the clock rate. The path allows only $100 \div 89.4 = 1.12$ times. A 43% gain has become a 12% gain.

> [!question] Faded Example: you finish it  
> Width, height and spacing all shrink to 0.5 times. A short wire (its length also halves) and a long wire (its length stays) each take 40 ps today.
>
> For each, find the resistance factor, the capacitance factor and the new delay. Start from: cross-section area becomes $0.5 \times 0.5 = 0.25$ times.

> [!check]- Answer & Why  
> **Short wire:** $R$ is $0.5 \div 0.25 = 2$ times. $C$ is 0.5 times, because there is half as much wire. Delay is $2 \times 0.5 = 1$, so it stays at **40 ps**.
>
> **Long wire:** $R$ is $1 \div 0.25 = 4$ times. $C$ is unchanged. Delay is **160 ps**.
>
> Even the wire that shrank in every direction gained no speed. Its shorter length only paid back the penalty of being thinner.

### First-Principles Mechanism & Misconceptions

#### Why the wire loses

```mermaid
flowchart TD
    S["Shrink to a new generation"] --> T["Transistors switch faster"]
    S --> W["Wire cross-section gets smaller"]
    W --> R["Resistance per mm rises"]
    S --> C["Capacitance per mm stays about the same"]
    R --> D["Delay per mm of wire rises"]
    C --> D
    T --> P["Path delay = switching time + wire time"]
    D --> P
    P --> G["Chip gain is smaller than transistor gain"]
```

**Length counts twice.** Doubling a wire's length doubles $R$ and doubles $C$, so delay becomes four times as large.

**Boundary conditions**

- **Boosters help long wires.** Designers cut a long wire into pieces and put a small signal-boosting circuit between them. If 1 mm takes 100 ps, an unbroken 4 mm wire takes $100 \times 4^2 = 1{,}600$ ps. Four 1 mm pieces with three boosters of 20 ps each take 460 ps. The price is more transistors, which use space, switching power and leakage power.
- **Not every wire is thinned.** Chips have several layers of wiring, and some upper layers are kept fat for long trips. Fat wires take more room.
- **Real thin copper is worse than our estimate.** In very narrow wires, electrons hit the walls more often, so $\rho$ itself rises. A protective lining also takes up part of the cross-section.

#### Why some circuits barely shrink

A chip mixes at least three kinds of circuit.

| Kind | What it does | How well it shrinks | Main reason |
| --- | --- | --- | --- |
| **Logic** | Computes with switches | Best | It mostly needs switches that turn fully on or off |
| **On-chip memory** (SRAM) | Holds data close to the logic, usually six transistors per stored bit | Slowly in recent generations | Already packed very tightly; tinier transistors vary more from one to the next, so bits become unreliable |
| **Analog** | Handles smoothly varying signals: radio, sensor inputs, links off the chip | Poorly | Precision needs area, because a larger part averages out random variation |

A real case: in figures TSMC presented in late 2022, the smallest memory cell in one new generation measured 0.021 µm², the same as in the generation before, although its logic did shrink. This is one company and one step, so "memory never shrinks again" would be too strong a conclusion.

#### Misconception 1: "Everything shrinks by the same factor"

> [!question] Predict  
> A 100 mm² die has 50 mm² of logic, 30 mm² of memory and 20 mm² of analog. A pitch says the new generation makes circuits take 0.6 times the area, so the die will be 60 mm². Using illustrative factors of 0.6 for logic, 0.85 for memory and 0.95 for analog, what is the new area?

> [!check]- Answer & Why  
> **Refute:** $50 \times 0.6 + 30 \times 0.85 + 20 \times 0.95 = 30 + 25.5 + 19 = 74.5$ mm², not 60.
>
> **Repair:** shrink each kind of circuit separately, then add. The pitch applied the logic figure to the whole die. The die is about 24% larger than promised, so a wafer holds roughly 19% fewer of them (ignoring edge loss), and each is a bigger target for killer defects. Memory and analog also rise from 50% of the die to about 60%, so the next logic-only improvement matters even less.

#### Misconception 2: "A faster transistor means a proportionally faster chip"

> [!question] Predict  
> A vendor says, "Our transistors switch in half the time, so our chip runs at twice the clock rate." A path is 50% switching time and 50% wire time, and wire time does not change. What is the real speed-up?

> [!check]- Answer & Why  
> **Refute:** take 100 ps. It becomes $25 + 50 = 75$ ps, which is $100 \div 75 = 1.33$ times the rate, not 2.
>
> **Repair:** only the switching share gets the transistor's improvement. Even with instant transistors, this path would still take 50 ps, so it could never exceed 2 times. Heat may cap the clock lower still.

### Contrasting Cases

All cases use the same shrink of 0.7 in width, height and spacing where the wire is thinned.

| Case | Length | Cross-section | Delay factor | Lesson |
| --- | --- | --- | --- | --- |
| A: wire between neighbouring gates | 0.7 times | Thinned | about 1.0 | Shorter and thinner cancel |
| B: wire across the whole chip | Same | Thinned | about 2.0 | The full penalty |
| C: long wire on a fat upper layer | Same | Not thinned | about 1.0 | Avoids the penalty, but saves no room |
| D: path that is almost all switching | Negligible wire | Not relevant | about 0.7 | Gets nearly the transistor gain |
| **Non-example:** chip lowers its clock because it is too hot | Any | Any | Not a wire-delay effect | This is the power wall, a separate limit |

When a chip disappoints, ask which limit is acting: wire delay, or heat. They call for different fixes.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why halving a wire's width and height, at the same length, makes it about four times slower.

> [!check]- Answer & Why  
> Area falls to a quarter, so resistance becomes four times as large. Capacitance per millimetre stays about the same if the gaps shrink too, since facing area and gap fall together. Delay goes as $R \times C$, so it becomes about four times as large. A full answer covers **both** $R$ and $C$.

> [!question] 2. Discrimination  
> Rank these by delay factor. **P:** length, width and height all halved. **Q:** width and height halved, length unchanged. **R:** length doubled, width and height unchanged. Assume gaps scale with width and height.

> [!check]- Answer & Why  
> **Q = R = 4 times, P = 1 time.**
>
> P: $R$ is 2 times and $C$ is 0.5 times. Q: $R$ is 4 times and $C$ is 1 time. R: $R$ is 2 times and $C$ is 2 times. Q and R reach the same result by different routes, and none of the three gets faster.

> [!question] 3. Novel transfer: audit a roadmap claim  
> "Our new transistors switch twice as fast and logic takes half the area, so our chip will be twice as fast and half the size."
>
> The die is 40 mm² logic, 40 mm² memory and 20 mm² analog, with area factors of 0.5, 0.85 and 1.0. The slowest path is 60 ps of switching plus 40 ps on one long wire. The wire's width, height and gaps shrink to 0.7 times, and its length shrinks in step with the side of the die.
>
> Find the new area and path time. Then name one assumption the claim leaves out.

> [!check]- Answer & Why  
> **Area:** $20 + 34 + 20 = 74$ mm², so 26% smaller, not 50%.
>
> **Wire length:** side length goes as the square root of area, $\sqrt{0.74} = 0.86$.
>
> **Wire delay:** $R$ is $0.86 \div 0.49 = 1.76$ times and $C$ is 0.86 times, giving about 1.51 times, or 60.4 ps.
>
> **Path:** $30 + 60.4 = 90.4$ ps, about **1.11 times faster**, not 2.
>
> **Missing assumptions** (any one): that the chip can stay within its heat limit; that this path is still the slowest one; whether boosters or fatter wires will be used, and what area and power they cost.
>
> The analog block did not shrink at all. That is one reason a designer might consider making it as a separate die on an older generation, a choice that brings its own costs of joining the dies.

> [!question] 4. Spiral link: back to $V = I \times R$  
> A wire has 500 Ω of resistance and 100 fF of capacitance, driven with 1 V. Estimate the current and the time to deliver the charge. What changes if resistance doubles?

> [!check]- Answer & Why  
> $I = V \div R = 2$ mA. $Q = C \times V = 100$ fC. Time is about $Q \div I = 50$ ps, which equals $R \times C$.
>
> At 1,000 Ω the current halves to 1 mA while the charge stays the same, so the time doubles to 100 ps. (Current really tapers as the wire fills; this is an estimate for comparing cases.)

### Retention Anchors

**Primitives**

- $R = \rho L \div (w \times h)$: longer means more resistance, fatter means less.
- $t_{\text{wire}} \approx R \times C$.
- Path delay = switching time + wire time.
- New die area = each circuit type's area times its own shrink factor, then added.

**Causal edges**

- Thinner wire → higher $R$, with about the same $C$ per mm → more delay per mm.
- Same length → slower wire. Length shrunk in step → about the same delay.
- Double the length → about four times the delay, unless boosters break it up.
- Memory and analog shrink less than logic → the whole die shrinks less than logic does.

**Refuted**

- "Everything shrinks by the same factor." Logic, memory and analog each have their own.
- "A faster transistor means a proportionally faster chip." Only the switching share of a path speeds up with the transistor.

**Next:** with transistors, wires and circuit types all improving by different amounts, what can a single label such as "3 nm" tell you?
