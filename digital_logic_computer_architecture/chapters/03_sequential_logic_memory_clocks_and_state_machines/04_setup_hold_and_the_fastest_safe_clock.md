## Setup, Hold, and the Fastest Safe Clock

### Advance Organizer

**Where you are:** Chapter 3, Sequential Logic. You can build circuits that compute (adders) and circuits that remember (registers). This unit joins them and asks **how fast the clock may tick before the answers go wrong.**

**Two refreshers:**

- **D flip-flop:** at each rising clock edge (the clock going from 0 to 1), it copies its input **D** to its output **Q** and keeps it until the next rising edge. A register is a group of flip-flops sharing one clock.
- **Gate delay:** gates take time to respond, and in a ripple-carry adder the carry passes through the full adders one at a time. The slowest route is the **critical path**.

**Time units:** $\text{period} = 1/\text{frequency}$, and 1 ns = 1000 ps. So a 1 GHz clock has a period of 1000 ps.

---

> [!question] Entry Prediction  
> One register feeds an adder, and a second register captures the sum. It works at 2 GHz.
>
> 1. If you keep raising the clock frequency, do you get more correct additions per second forever?
> 2. If some register-to-register circuit captures wrong values, will slowing the clock always fix it?
>
> Commit to yes or no for each, with one reason.

> [!check]- Answer & Why  
> **Both are no.**
>
> 1. The adder needs a certain time to produce its answer, and a faster clock does not shorten that time. Eventually the second register captures before the answer is ready.
> 2. Some failures happen because new data arrives **too soon** after a clock edge. Waiting longer for the next edge does nothing about that.

---

### Concrete-to-Abstract Model

#### The concrete case

```mermaid
flowchart LR
    CLK([Clock]) -.-> RA[Register A]
    CLK -.-> RB[Register B]
    CLK -.-> RS[Result register]
    RA -->|4 bits| ADD[4-bit ripple-carry adder]
    RB -->|4 bits| ADD
    ADD -->|4-bit sum| RS
```

Use these delays. They are simplified teaching values.

| Part | Delay |
| --- | --- |
| Register: clock edge until Q shows the new value | 40 ps |
| Each full adder: any input to either output | 50 ps |
| Result register: D must be steady **before** the edge | 30 ps |
| Result register: D must stay steady **after** the edge | 20 ps |

Registers A and B used to hold `0000` and `0000`. At time 0, a clock edge makes them capture `0111` and `0001`. The correct sum is `1000`.

| Time | What happens | Adder's sum output |
| --- | --- | --- |
| 0 ps | Clock edge | `0000` (old) |
| 40 ps | A and B outputs show the new numbers | `0000` |
| 90 ps | Full adders respond to the new bits; first carry appears | `0110` |
| 140 ps | Carry reaches bit 1 | `0100` |
| 190 ps | Carry reaches bit 2 | `0000` |
| 240 ps | Carry reaches bit 3 | **`1000`** (correct) |

The output passes through **wrong values** before it settles. That is harmless, as long as the result register does not capture during that time.

The result register needs the answer 30 ps before the next edge. So the next edge can come no earlier than $240 + 30 = 270$ ps.

#### Naming the three timing numbers

- **Clock-to-output delay** ($t_{cq}$): the time from a clock edge until Q shows the newly captured value. Here, 40 ps.
- **Setup time** ($t_{su}$): how long D must be steady **before** the edge. Here, 30 ps.
- **Hold time** ($t_h$): how long D must stay steady **after** the edge. Here, 20 ps.

"Steady" means not changing. The diagram shows one flip-flop around one clock edge.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 260" width="100%" role="img" aria-label="Setup, hold, and clock-to-output timing around a rising clock edge (svg_diagram)">  
<title>Setup, hold, and clock-to-output timing (svg_diagram)</title>  
<rect x="200" y="90" width="200" height="52" fill="currentColor" fill-opacity="0.14" />  
<line x1="320" y1="30" x2="320" y2="230" stroke="currentColor" stroke-dasharray="4 4" />  
<text x="320" y="20" text-anchor="middle" font-size="13" fill="currentColor">rising edge, 0 ps (svg_diagram)</text>  
<text x="10" y="60" font-size="14" fill="currentColor">CLK</text>  
<path d="M70 70 H320 V40 H600" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="260" y="103" text-anchor="middle" font-size="12" fill="currentColor">setup 30 ps</text>  
<text x="362" y="103" text-anchor="middle" font-size="12" fill="currentColor">hold 20 ps</text>  
<text x="10" y="128" font-size="14" fill="currentColor">D</text>  
<path d="M70 110 H155 L175 135 H445 L465 110 H600 M70 135 H155 L175 110 H445 L465 135 H600" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="260" y="127" text-anchor="middle" font-size="12" fill="currentColor">must not change</text>  
<text x="10" y="193" font-size="14" fill="currentColor">Q</text>  
<path d="M70 175 H470 L490 200 H600 M70 200 H470 L490 175 H600" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="220" y="192" text-anchor="middle" font-size="12" fill="currentColor">old value</text>  
<text x="545" y="192" text-anchor="middle" font-size="12" fill="currentColor">new value</text>  
<path d="M320 218 H480 M320 212 V224 M480 212 V224" fill="none" stroke="currentColor" />  
<text x="400" y="240" text-anchor="middle" font-size="12" fill="currentColor">clock-to-output 40 ps</text>  
</svg>

If D changes inside the shaded window, the flip-flop **guarantees nothing**. Q may get the old value, the new value, or hover between 0 and 1 for an unpredictable time before settling.

#### The two rules

Let $T$ be the clock period. For every route from one register, through gates, to another register:

**Setup rule (the slowest route must finish in time):**

$$
t_{cq} + t_{\text{logic, longest}} + t_{su} \le T
$$

**Hold rule (the fastest route must not arrive too soon):**

$$
t_{cq} + t_{\text{logic, shortest}} \ge t_h
$$

The smallest $T$ that satisfies the setup rule on **every** route is the **minimum clock period**:

$$
T_{min} = t_{cq} + t_{\text{logic, longest}} + t_{su}
$$

$$
f_{max} = \frac{1}{T_{min}} \qquad \text{so} \qquad f_{max}\text{ in GHz} = \frac{1000}{T_{min}\text{ in ps}}
$$

For our adder, $T_{min} = 40 + 200 + 30 = 270$ ps, so $f_{max} \approx 3.70$ GHz. Round a maximum frequency **down**, because rounding up would break the limit.

The hold rule uses the shortest route, through one full adder to sum bit 0: $40 + 50 = 90 \ge 20$. It passes.

*Assumption used throughout:* the clock edge reaches every register at exactly the same instant. Real chips have small differences, called clock skew, which this unit ignores.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: an add/subtract circuit

A row of XOR gates (20 ps) now sits between Register B and the adder, so the circuit can invert B for subtraction. The other delays are unchanged. Assume the add/subtract control signal is not changing.

| Step | Work | Why |
| --- | --- | --- |
| 1. List the routes | A → adder; B → XOR → adder | Data from A skips the XOR gates |
| 2. Longest logic delay | $20 + 4 \times 50 = 220$ ps | The setup rule is about the last bit to arrive |
| 3. Minimum period | $40 + 220 + 30 = 290$ ps | Launch, compute, then settle before capture |
| 4. Maximum frequency | $1000 / 290 \approx 3.44$ GHz | Frequency is the reciprocal of period |
| 5. Shortest logic delay | A → first full adder = 50 ps | The hold rule is about the first change to arrive |
| 6. Hold check | $40 + 50 = 90 \ge 20$ ✓ | The old value stays long enough |

At this speed, 1000 additions in a row, one per clock cycle, take $1000 \times 290$ ps $= 290$ ns.

#### Faded example: adding a zero flag

A new circuit has no XOR gates. A 4-input NOR gate reads the four sum bits and feeds a one-bit **zero-flag** flip-flop. The result register still captures the sum.

New delays: $t_{cq} = 50$, each full adder $= 60$, NOR gate $= 40$, $t_{su} = 30$, $t_h = 20$ (all in ps).

> [!question] Finish the analysis  
> Done for you: the longest logic route to the **result register** is $4 \times 60 = 240$ ps.
>
> 1. What is the longest logic route to the **zero-flag flip-flop**?
> 2. What are $T_{min}$ and $f_{max}$ for the whole circuit?
> 3. Does the hold rule pass?

> [!check]- Answer & Why
>
> 1. $240 + 40 = 280$ ps. The NOR gate cannot settle until the last sum bit reaches it.
> 2. $T_{min} = 50 + 280 + 30 = 360$ ps, so $f_{max} \approx 2.77$ GHz. All these registers share one clock, so the slowest route sets the limit for everything.
> 3. The shortest route is one full adder (60 ps) to the result register: $50 + 60 = 110 \ge 20$, so it passes. The route to the flag is even longer at its shortest, so it passes too.

#### Misconception 1: "A faster clock always means faster computation"

Return to the first adder, where `0111 + 0001` finishes at 240 ps.

| Period | Answer must be ready by | Result |
| --- | --- | --- |
| 300 ps | 270 ps | Correct, with 30 ps to spare |
| 270 ps | 240 ps | Correct, with nothing to spare |
| 250 ps | 220 ps | **Setup violation:** bit 3 changes at 240 ps, inside the window |

Raising the frequency does give more additions per second **up to $f_{max}$**. Beyond it, correct results are no longer guaranteed. To go further, you must shorten a delay, usually on the critical path.

A particular chip may still work slightly above the calculated limit if its parts are faster than their quoted delays. That is spare margin, not a guarantee.

#### Misconception 2: "Slowing the clock fixes every timing violation"

Connect one flip-flop's Q **directly** to the next flip-flop's D. Real parts vary, so $t_{cq}$ can have a fastest and a slowest value. Use the **slowest for setup** and the **fastest for hold**.

Suppose the fastest $t_{cq}$ is 10 ps and $t_h$ is 25 ps:

1. At the clock edge, both flip-flops begin to capture.
2. Only 10 ps later, the first one's new output reaches the second one's D.
3. The second one needed its old input until 25 ps. This is a **hold violation**.

The period $T$ is **not in the hold rule**. At 1 MHz the data still changes 10 ps after the edge.

**Repair:** add delay to that route. Two NOT gates in a row keep the same logic value. At 10 ps each, the new arrival time is $10 + 20 = 30 \ge 25$ ps. ✓

---

### Exit Check (Production & Transfer)

Work both without looking back.

> [!question] 1. Explain the cause  
> In two or three sentences, explain why the clock period appears in the setup rule but not in the hold rule.

> [!check]- Answer & Why  
> The setup rule compares data launched at one edge with the capture at the **next** edge, so the time between edges (the period) matters. The hold rule concerns new data arriving too soon and disturbing the capture happening at the **same** edge. No later edge is involved, so changing the period cannot help.

> [!question] 2. Diagnose a failing chip  
> A chip has two register-to-register routes on one clock:
>
> - **Route P:** through an 8-bit ripple-carry adder, 40 ps per full adder.
> - **Route Q:** a plain wire, with no gates.
>
> Flip-flops: $t_{cq}$ is 20 ps at fastest and 50 ps at slowest, $t_{su} = 40$ ps, $t_h = 30$ ps. The chip gives wrong results at 2 GHz and **still** gives wrong results at 100 MHz.
>
> a) Find $f_{max}$ as set by the setup rule.  
> b) Find the cause of the failure and propose a fix using NOT gates (10 ps each).  
> c) After your fix, a new adder cuts Route P's longest delay to 200 ps and leaves its shortest delay unchanged. What is the new $f_{max}$?

> [!check]- Answer & Why  
> **a)** Route P's longest delay is $8 \times 40 = 320$ ps. $T_{min} = 50 + 320 + 40 = 410$ ps, so $f_{max} \approx 2.43$ GHz. Both 2 GHz (500 ps) and 100 MHz (10,000 ps) satisfy the setup rule, so setup is not the problem.
>
> **b)** Route Q breaks the hold rule: $20 + 0 = 20 < 30$ ps. Add two NOT gates, giving $20 + 20 = 40 \ge 30$. This preserves the logic value. Route Q's setup time requirement becomes $50 + 20 + 40 = 110$ ps, far below 410 ps, so it does not limit the clock.
>
> Route P was already safe for hold: its shortest route is one full adder, and $20 + 40 = 60 \ge 30$.
>
> **c)** $T_{min} = 50 + 200 + 40 = 290$ ps, so $f_{max} \approx 3.44$ GHz. A shorter critical path raises the limit. Hold is unaffected because the shortest delays did not change.

---

### Retention Anchors

**Core primitives**

- $t_{cq}$: clock edge to new output.
- $t_{su}$: input steady **before** the edge.
- $t_h$: input steady **after** the edge.
- $T_{min} = t_{cq} + t_{\text{logic, longest}} + t_{su}$

**Causal edges**

- Longer critical path → larger $T_{min}$ → lower $f_{max}$.
- Data ready too late for the next edge → setup violation.
- New data arriving too soon after the same edge → hold violation.

**Boundary conditions**

- A slower clock cures setup violations, **never** hold violations.
- Check setup with the **slowest** delays and hold with the **fastest**.
- These rules as written assume no clock skew.
