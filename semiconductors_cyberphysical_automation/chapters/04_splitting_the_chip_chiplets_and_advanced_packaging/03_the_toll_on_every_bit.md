## The toll on every bit

### Advance Organizer

**Where you are.** You have seen why a big die can be split into **chiplets** (smaller dies that work together as one chip), placed side by side or stacked. This unit asks what it costs for those pieces to talk to each other and to memory.

**What you need from earlier.**

- **Charge and energy:** a wire holds charge like a small bucket (capacitance). Filling it takes energy, which ends up as heat, and power is energy used per second.
- **Wires and memory lag:** transistors improved faster than the wires and memory that supply them with data.
- **Side by side or stacked:** chiplets can share a package substrate (the base board inside the package), sit on a silicon interposer (a slice of silicon carrying fine wiring), or be stacked with vertical connections.

**Words used here.** A **bit** is a single 0 or 1. A **byte** is 8 bits. A **link** is any path that carries bits from one place to another. **Memory** is where data waits until the processor needs it.

**The problem solved.** A pitch says "our processor is three times faster." You will be able to tell whether that speed can actually be used.

> [!question] Entry Prediction  
> A chip performs 1 trillion additions per second. Its memory delivers 100 billion bytes per second. It must add up a list occupying 8 billion bytes, where each number takes 8 bytes.
>
> You double the chip's speed. Does the job take **(A)** about half as long, **(B)** somewhat less time, or **(C)** about the same time? Commit to a reason.

> [!check]- Answer & Why  
> **(C), about the same.** The additions need only 1 millisecond, but delivering the list needs 80 milliseconds. The processor was already waiting for data, so a faster processor just waits more. The worked example below shows the steps.

### Concrete-to-Abstract Model

#### Start with one wire

Take a thin on-chip wire with a capacitance of about 0.2 picofarads per millimetre, driven at 0.8 volts. (**Pico** means $10^{-12}$. A **farad** is the unit of capacitance.)

The energy drawn from the supply to charge it once is capacitance × voltage²:

| Wire length | Capacitance | Energy per charge |
| --- | --- | --- |
| 1 mm | 0.2 pF | about 0.13 pJ |
| 10 mm | 2 pF | about 1.3 pJ |

A **pJ** (picojoule) is $10^{-12}$ joules. Ten times the length means ten times the capacitance, so ten times the energy. A real bit stream does not recharge the wire on every bit, so the average is lower, but it still grows with length.

This gives the first new idea, **energy per bit moved**: the energy spent to carry one bit from its source to its destination.

#### Then leave the die

Longer and bulkier paths generally cost more per bit. These are **rounded teaching values**; real figures depend on the design.

| Path | Rough distance | Energy per bit |
| --- | --- | --- |
| Short wire on one die | about 1 mm | 0.1 pJ |
| Up or down a die stack | under 0.1 mm | 0.1 pJ |
| Chiplet to chiplet, through interposer | a few mm | 0.5 pJ |
| Chiplet to chiplet, through substrate | several mm or more | 1.5 pJ |
| Reading memory stacked beside the processor | a few mm | 4 pJ |
| Reading memory chips on the circuit board | several cm | 20 pJ |

The last two rows include the energy to read the memory itself, not only the wires.

<!-- tapestry-visual:start id=ch04.it03.v1 -->
![Side view showing a processor with a stacked die and a neighbouring chiplet on an interposer and substrate, plus a distant memory chip on the circuit board, with data paths of increasing length.](Attachments/ch04_it03_v1.jpg)
*Three trips for a bit: up a stack, across an interposer, or out across the board (not to scale).*
<!-- tapestry-visual:end id=ch04.it03.v1 -->

In the picture, compare the path to the **stacked die** with the path to the **far memory chip**. Shortening that trip is a major reason for advanced packaging.

#### The first invariant: link power

Energy per bit tells you the toll for one crossing. Multiply by the number of crossings per second to get power:

$$
P_{\text{link}} = E_{\text{bit}} \times R
$$

Here $R$ is bits per second. A handy shortcut: **pJ per bit × terabits per second = watts**, because $10^{-12} \times 10^{12} = 1$. (**Tera** means $10^{12}$.)

#### Two different kinds of "fast"

- **Latency** is the wait between asking for data and receiving the first of it.
- **Bandwidth** is how much data arrives per second once it is flowing.

Think of a shower. Latency is how long you wait for hot water to arrive. Bandwidth is how many litres per minute then come out. The analogy breaks in one way: a chip can have many requests waiting at once, while you usually wait for one stream.

For a single request:

$$
\text{time} \approx \text{latency} + \frac{\text{bytes requested}}{\text{bandwidth}}
$$

Take a latency of 100 nanoseconds (billionths of a second) and a bandwidth of 50 billion bytes per second.

| Request | Waiting | Flowing | Total | What doubling bandwidth does |
| --- | --- | --- | --- | --- |
| 64 bytes | 100 ns | 1.3 ns | about 101 ns | almost nothing |
| 1 billion bytes | 100 ns | 20 ms | about 20 ms | nearly halves it |

Now suppose a program makes a million 64-byte requests, and each answer says where to look next. The requests cannot overlap, so the total is about 101 ms. The same 64 million bytes, streamed as one block, would take about 1.3 ms.

#### The second invariant: what limits the job

```mermaid
flowchart LR
  M["Memory holds the data"] -->|"bandwidth limits bytes per second"| L["Link: each bit pays an energy toll"]
  L --> P["Processor limits operations per second"]
  P --> Q{"Which takes longer: moving or computing?"}
  Q -->|"moving"| W["Memory-limited: processor waits"]
  Q -->|"computing"| C["Compute-limited: faster processor helps"]
```

When moving and computing happen at the same time (our simplifying assumption), run time is roughly the **larger** of:

$$
t_{\text{compute}} = \frac{\text{operations}}{\text{operations per second}} \qquad t_{\text{data}} = \frac{\text{bytes moved}}{\text{bandwidth}}
$$

The **memory wall** is the situation where processors can compute much faster than memory can feed them, so data delivery becomes the binding constraint. It bites hardest when a job does little work on each byte.

### Worked → Faded Practice + Misconception Repair

#### Worked example: two jobs, one chip

The chip does $10^{12}$ operations per second, and memory delivers 100 billion bytes per second.

- **Job A (adding a list):** 8 billion bytes, 1 billion additions.
- **Job B (heavy math):** 0.8 billion bytes, 800 billion operations.

| Step | Job A | Job B | Why this step |
| --- | --- | --- | --- |
| 1. Compute time | 1 ms | 800 ms | How long if data were always ready |
| 2. Data time | 80 ms | 8 ms | How long to deliver the bytes |
| 3. Take the larger | **80 ms** | **800 ms** | The slower activity sets the pace |
| 4. Double processor speed | 80 ms | **400 ms** | Helps only the compute-limited job |
| 5. Instead, double bandwidth | **40 ms** | 800 ms | Helps only the memory-limited job |

For Job A, the chip performs 1 billion additions in 80 ms. That is 12.5 billion per second, or just **1.25%** of what it can do.

**Now price the movement.** Suppose a system streams 500 billion bytes per second from memory.

1. Convert to bits: $500 \times 10^9 \times 8 = 4$ terabits per second. Energy figures here are per *bit*.
2. Memory on the circuit board: $20 \times 4 = 80$ W.
3. Stacked memory beside the processor: $4 \times 4 = 16$ W.

At the same data rate, the shorter path saves 64 W.

#### Faded practice: the price of splitting a die

A design is split into two chiplets that exchange 2 trillion bytes per second. The power allowed for this link is 20 W.

> [!question] Your turn
>
> 1. Convert the traffic to terabits per second.
> 2. Find the link power through the substrate (1.5 pJ per bit) and through the interposer (0.5 pJ per bit).
> 3. Which fits the allowance?
> 4. Rearrange $P = E_{\text{bit}} \times R$ to find the most traffic the substrate link can carry within 20 W.

> [!check]- Answer & Why
>
> 1. $2 \times 8 = 16$ terabits per second.
> 2. Substrate: $1.5 \times 16 = 24$ W. Interposer: $0.5 \times 16 = 8$ W.
> 3. Only the interposer fits.
> 4. $R = P / E_{\text{bit}} = 20 / 1.5 \approx 13.3$ terabits per second, about 1.67 trillion bytes per second.
>
> **Why it matters:** on one die, over about 1 mm at 0.1 pJ per bit, this traffic would cost only 1.6 W. Splitting the die can improve yield, but traffic that now crosses between chiplets pays a higher toll. The interposer lowers that toll, at the price of another piece of silicon to manufacture.

#### Misconception repair

**"Once the chips are connected, distance no longer matters."** A connection only makes transfer *possible*. A longer wire has more capacitance, so each bit generally costs more energy. Long wires also add delay. Two layouts with the same wiring diagram can therefore differ sharply in power.

**"A faster processor speeds up any task."** Job A shows otherwise. A faster processor shortens only the compute time. A newer node name on the processor does not change this either: a node name is a product label, not a promise about how fast data arrives.

**A related trap: "Moving memory closer removes all the waiting."** Stacked memory mainly raises bandwidth and lowers energy per bit. Much of memory latency arises inside the memory itself, so a chain of dependent requests may improve very little.

### Exit Check (Production & Transfer)

> [!question] Transfer: the factory inspection pitch  
> A vendor says: "Our new processor computes 3× faster, so your visual inspection station will run 3× faster."
>
> Each product image is 200 million bytes and needs 2 operations per byte. The current chip does 2 trillion operations per second. Memory on the circuit board delivers 20 billion bytes per second at 20 pJ per bit. Assume moving and computing overlap.
>
> 1. Test the claim and explain the cause of your result.
> 2. An alternative keeps the old processor but uses stacked memory: 200 billion bytes per second at 4 pJ per bit. Find the time per image, the link power while data is flowing, and the link energy per image.
> 3. What should the vendor have stated?

> [!check]- Answer & Why  
> **1. The claim fails for this workload.**
>
> - Operations per image: $200 \times 10^6 \times 2 = 4 \times 10^8$.
> - Compute time: 0.2 ms now, about 0.067 ms with the new chip.
> - Data time: $200 \times 10^6 / (20 \times 10^9) = 10$ ms.
>
> Both processors take about 10 ms per image. Data delivery is the binding constraint, so the speedup is about 1×, not 3×.
>
> **2. Stacked memory:**
>
> - Data time is 1 ms, still longer than 0.2 ms of computing, so the station processes images about **10× faster**.
> - Power while flowing: 1.6 terabits per second × 4 pJ = **6.4 W**, compared with $0.16 \times 20 = 3.2$ W before.
> - Energy per image: 1.6 billion bits × 4 pJ = **6.4 mJ** (thousandths of a joule), compared with 32 mJ before.
>
> Power rises while data is flowing because ten times as many bits move each second. Energy per image falls fivefold because each bit is cheaper. Energy and power answer different questions.
>
> **3. The missing conditions:** which workload, how many operations per byte, what memory bandwidth, and what baseline. "3× compute" is a claim about the processor, not about your station. The station may also have other bottlenecks, such as the camera or the product handling, which these numbers do not cover.

### Retention Anchors

**Core primitives**

- **Latency:** wait until the first data arrives.
- **Bandwidth:** data delivered per second.
- **Energy per bit moved:** the toll for each bit's trip.
- **Memory wall:** computing outpaces the delivery of data.

**Causal edges**

- Longer wire → more capacitance → more energy per bit.
- Energy per bit × bits per second → link power.
- Few operations per byte → processor waits → extra processor speed is wasted.
- Shorter, denser connections → cheaper bits and more room for bandwidth.

**Boundary conditions**

- "Run time ≈ the larger of the two times" assumes moving and computing overlap. If they happen one after the other, add them.
- Small requests that depend on each other are limited by latency, even with huge bandwidth.
- Compute-heavy jobs on little data do benefit from a faster processor.
- The energy table holds rounded teaching values. For a real claim, ask for the measured figure and what it includes.

**One-line test for any chip claim:** *How many bytes must move, how far, and is that slower than the math?*
