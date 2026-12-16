## From Latches to the Clocked D Flip-Flop

### Advance Organizer

**Where you are:** gates → SR latch → **D latch → D flip-flop** → groups of stored bits.

**The problem:** an SR latch remembers one bit, but it can change *whenever* S or R becomes 1. A large circuit has many memory bits, and it needs an agreed moment for them to update.

**Two refreshers**

- **SR latch:** S = 1 sets Q to 1, R = 1 resets Q to 0, S = R = 0 holds the old Q, and S = R = 1 is forbidden.
- **2-to-1 multiplexer:** a select line chooses which of two data inputs reaches the output.

**We need a few words first**, because every example below uses them.

| Term | Plain meaning |
| --- | --- |
| Signal | The 0 or 1 on a wire, which can change over time |
| Waveform | A drawing of a signal over time: up means 1, down means 0 |
| Rising edge | The instant a signal goes from 0 to 1 |
| Falling edge | The instant a signal goes from 1 to 0 |
| **Clock signal (CLK)** | A signal that alternates 0, 1, 0, 1 at a steady rate, used to say *when* things may happen |

**Worked example: a clock's speed.** One rising edge arrives every 10 ns, so the period is 10 ns. Frequency is 1 / period:

$$
f = \frac{1}{10 \times 10^{-9}\text{ s}} = 100{,}000{,}000 \text{ per second} = 100 \text{ MHz}
$$

MHz means "million cycles per second."

> [!question] Entry Prediction  
> A memory box has a data input D and a clock input CLK. It is told to "take D when the clock says go." CLK is 1 from 5 ns to 10 ns. D is 1 at 5 ns, then drops to 0 at 7 ns.  
> What does the box output at 12 ns? Write down your answer and the rule you used.

> [!check]- Answer & Why  
> It depends on what "go" means, and that is the subject of this unit.
>
> - If the box takes D **the whole time** CLK is 1, it sees the drop at 7 ns and outputs **0**.
> - If the box takes D **only at the instant** CLK rises (5 ns), it outputs **1**.
>
> Both kinds of box exist.

### Intuition to Formalism (Concreteness Fading)

#### The picture to keep in your head

- An **open window**: for as long as it is open, whatever happens outside gets in.
- A **camera shutter**: it clicks at one instant, and the photo stays the same afterwards.

#### Step 1: Build the window (the D latch)

We want one data wire D, and the clock deciding whether D is let in. Put two AND gates in front of an SR latch:

- S = D AND CLK
- R = (NOT D) AND CLK

```mermaid
flowchart LR
  D["D (data)"] --> A1["AND"]
  C["CLK"] --> A1
  D --> N["NOT"]
  N --> A2["AND"]
  C --> A2
  A1 -->|S| SR["SR latch"]
  A2 -->|R| SR
  SR --> Q["Q (stored bit)"]
```

| CLK | D | S | R | Q |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | holds old value |
| 0 | 1 | 0 | 0 | holds old value |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 1 | 1 | 0 | 1 |

No row has both S and R equal to 1, because D and NOT D are never both 1 once the gates have settled. The forbidden input is designed out.

This is the **level-sensitive D latch**. "Level-sensitive" means it responds to the clock's *level* (whether it is 1 or 0):

- CLK = 1: the latch is **transparent** (window open), so Q follows D.
- CLK = 0: the latch is **closed**, so Q holds.

**The same thing seen as a multiplexer.** Let CLK be the select line. Choice 0 is the latch's own output fed back, and choice 1 is D.

$$
Q_{\text{new}} = \overline{CLK}\cdot Q_{\text{old}} + CLK \cdot D
$$

```mermaid
flowchart LR
  D["D"] -->|input 1| M["2-to-1 multiplexer"]
  C["CLK"] -->|select| M
  M --> Q["Q"]
  Q -->|input 0, feedback| M
```

> [!question] Checkpoint 1  
> A D latch holds Q = 1. In order: CLK is 0 and D changes to 0. Then CLK becomes 1. Then CLK becomes 0. Then D becomes 1. Give Q after each of the four events.

> [!check]- Answer & Why  
> **1, 0, 0, 0.**
>
> 1. The latch is closed, so D is ignored.
> 2. The window opens, and Q takes D = 0.
> 3. The window closes, keeping 0.
> 4. The latch is closed, so the new D is ignored.
>
> If you missed one, ask at each event "is CLK 1 right now?" before looking at D.

#### Step 2: Turn two windows into a camera (the D flip-flop)

**We need the D latch first because** the camera is built from two of them.

Think of an entrance with two doors, wired so that one is shut whenever the other is open. Nobody can walk straight through.

Place two D latches in a row. The first is open when CLK = 0, and the second is open when CLK = 1. M is the wire between them.

```mermaid
flowchart LR
  D["D"] --> L1["First D latch: open when CLK = 0"]
  L1 -->|M| L2["Second D latch: open when CLK = 1"]
  L2 --> Q["Q"]
  C["CLK"] --> N["NOT"]
  N --> L1
  C --> L2
```

| Moment | First latch | Second latch | Effect |
| --- | --- | --- | --- |
| CLK = 0 | open | closed | M follows D, Q holds |
| Rising edge | closes | opens | M keeps the last D, and Q receives it |
| CLK = 1 | closed | open | M cannot change, so Q cannot change |
| Falling edge | opens | closes | Q keeps its value |

This is the **edge-triggered D flip-flop**. "Edge-triggered" means it takes in data at a clock *edge*. Ours uses the rising edge.

#### Worked Example: one input, both devices

Both start with Q = 0. CLK rises at 5, 15, and 25 ns.

| Time (ns) | CLK | D | Latch Q | M | Flip-flop Q | What happens |
| --- | --- | --- | --- | --- | --- | --- |
| 0–3 | 0 | 0 | 0 | 0 | 0 | Starting values |
| 3–5 | 0 | 1 | 0 | 1 | 0 | Only M follows D |
| 5–7 | 1 | 1 | 1 | 1 | **1** | Edge: flip-flop samples 1 |
| 7–10 | 1 | 0 | **0** | 1 | 1 | Latch follows D, flip-flop does not |
| 10–15 | 0 | 0 | 0 | 0 | 1 | Both outputs hold |
| 15–17 | 1 | 0 | 0 | 0 | **0** | Edge: samples 0 |
| 17–20 | 1 | 1 | **1** | 0 | 0 | Only the latch follows |
| 20–25 | 0 | 1 | 1 | 1 | 0 | Both outputs hold |
| 25–27 | 1 | 1 | 1 | 1 | **1** | Edge: samples 1 |
| 27–30 | 1 | 0 | **0** | 1 | 1 | Only the latch follows |
| 30–35 | 0 | 0 | 0 | 0 | 1 | Both outputs hold |

The same data as waveforms (dashed lines mark rising edges):

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 260" width="100%" role="img" aria-label="Latch versus flip-flop waveforms (svg_diagram)">  
<title>Latch versus flip-flop waveforms (svg_diagram)</title>  
<rect x="0" y="0" width="660" height="260" fill="`#ffffff`" />  
<g stroke="`#999999`" stroke-dasharray="4 4"><line x1="160" y1="18" x2="160" y2="232" /><line x1="320" y1="18" x2="320" y2="232" /><line x1="480" y1="18" x2="480" y2="232" /></g>  
<g font-family="sans-serif" font-size="13" fill="`#111111`"><text x="8" y="50">CLK</text><text x="8" y="105">D</text><text x="8" y="160">Latch Q</text><text x="8" y="215">FF Q</text><text x="76" y="250">0</text><text x="156" y="250">5</text><text x="233" y="250">10</text><text x="313" y="250">15</text><text x="393" y="250">20</text><text x="473" y="250">25</text><text x="553" y="250">30</text><text x="625" y="250">35 ns</text></g>  
<g fill="none" stroke-width="2.5"><path stroke="`#111111`" d="M80,60 H160 V30 H240 V60 H320 V30 H400 V60 H480 V30 H560 V60 H640" /><path stroke="`#1f5fbf`" d="M80,115 H128 V85 H192 V115 H352 V85 H512 V115 H640" /><path stroke="`#b45309`" d="M80,170 H160 V140 H192 V170 H352 V140 H512 V170 H640" /><path stroke="`#15803d`" d="M80,225 H160 V195 H320 V225 H480 V195 H640" /></g>  
</svg>

#### The abstract rules

- **D latch:** while CLK = 1, Q = D. While CLK = 0, Q holds.
- **Rising-edge D flip-flop:** at each rising edge, Q takes the value D had just before the edge. At all other times, Q holds.

**How to draw a flip-flop output:** mark every rising edge, read D at each mark, and draw Q flat until the next mark.

#### Faded Example: you finish it

> [!question] Complete the last two columns  
> Both start at Q = 0. The first four rows are done for you.
>
| Time (ns) | CLK | D | Latch Q | Flip-flop Q |
| --- | --- | --- | --- | --- |
| 0–3 | 0 | 1 | 0 | 0 |
| 3–5 | 0 | 0 | 0 | 0 |
| 5–7 | 1 | 0 | 0 | 0 |
| 7–10 | 1 | 1 | 1 | 0 |
| 10–15 | 0 | 1 | ? | ? |
| 15–17 | 1 | 1 | ? | ? |
| 17–20 | 1 | 0 | ? | ? |
| 20–25 | 0 | 0 | ? | ? |
| 25–27 | 1 | 0 | ? | ? |
| 27–29 | 1 | 1 | ? | ? |
| 29–30 | 1 | 0 | ? | ? |
| 30–35 | 0 | 0 | ? | ? |

> [!check]- Answer & Why
>
| Time (ns) | Latch Q | Flip-flop Q | Why |
| --- | --- | --- | --- |
| 10–15 | 1 | 0 | Latch holds, flip-flop has seen no new edge |
| 15–17 | 1 | 1 | Edge at 15 samples D = 1 |
| 17–20 | 0 | 1 | Only the latch follows D |
| 20–25 | 0 | 1 | Both hold |
| 25–27 | 0 | 0 | Edge at 25 samples D = 0 |
| 27–29 | 1 | 0 | Short pulse on D passes through the latch only |
| 29–30 | 0 | 0 | Latch follows D back down |
| 30–35 | 0 | 0 | Both hold |

### First-Principles Mechanism & Misconceptions

**Why the latch lets changes through:** while CLK = 1, the AND gates keep passing D to the SR latch. Nothing limits this to one moment.

**Why the flip-flop does not:** there is never an open path from D all the way to Q. One of the two latches is always closed.

#### Misconception 1: "A flip-flop follows D whenever the clock is high"

> [!question] Predict  
> In the worked example, CLK is 1 from 25 to 30 ns, and D drops to 0 at 27 ns. What is the flip-flop's Q at 28 ns?

> [!check]- Answer & Why (Refute and Repair)  
> **Q = 1.**
>
> - **Refute:** at 28 ns the first latch is closed. M is still 1, and the drop in D cannot get past the first latch. The open second latch sees only M.
> - **Repair:** do not read "clock is high" as "flip-flop is listening." Say "it took a picture at 25 ns."

#### Misconception 2: "One edge pushes a value through a whole chain"

```mermaid
flowchart LR
  IN["D_in"] --> F1["Flip-flop 1"]
  F1 -->|Q1| F2["Flip-flop 2"]
  F2 -->|Q2| F3["Flip-flop 3"]
  F3 --> OUT["Q3"]
  C["CLK (shared)"] --> F1
  C --> F2
  C --> F3
```

> [!question] Predict  
> Q1, Q2, and Q3 start at 0. D_in is 1 at the first rising edge. It then changes to 0, well before the second edge, and stays 0. Give Q1 Q2 Q3 after edges 1, 2, and 3.

> [!check]- Answer & Why (Refute and Repair)
>
| After edge | Q1 | Q2 | Q3 |
| --- | --- | --- | --- |
| 1 | 1 | 0 | 0 |
| 2 | 0 | 1 | 0 |
| 3 | 0 | 0 | 1 |
>
> - **Refute:** at edge 1, flip-flop 2 samples Q1 as it was *just before* the edge, which is 0. Gates have propagation delay, so Q1's new 1 appears slightly after the edge. By then flip-flop 2's first latch has closed.
> - **Repair:** at each edge, first write down every D value from *before* the edge, then update all the outputs together. The bit moves **one stage per edge**.

#### Boundaries: when this model applies

- **D must hold still around the sampling edge.** If D changes at, or extremely close to, the rising edge, these rules do not tell you what Q will be. Every exercise here keeps D still at that moment.
- A latch has the same kind of sensitive moment at its **closing** edge (CLK going from 1 to 0).
- The waveforms draw outputs as changing instantly. Real outputs change slightly later, which matters for the chain argument above.
- The two-latch drawing is a logical model that treats CLK and NOT CLK as switching at the same instant. Real circuit designs have to account for the NOT gate's delay.
- Falling-edge flip-flops also exist. They sample when CLK goes from 1 to 0.
- A starting value of Q is an assumption stated by each example. The rules above do not determine it.

### Contrasting Cases

| Circuit | When can Q change? | D changes while CLK = 1 | Remembers? |
| --- | --- | --- | --- |
| SR latch | Whenever S or R is 1 | It has no D or CLK input | Yes |
| D latch | The whole time CLK = 1 | Q follows | Yes |
| D flip-flop | Only at rising edges | Q ignores it | Yes |
| **Non-example:** D AND CLK | Whenever D or CLK changes the result | Output follows | **No** |

The AND gate passes D while CLK = 1, just as a latch does. When CLK = 0 its output is 0, whatever D was before. Without feedback there is no memory.

**Same wiring, different device.** Take the three-stage chain, hold CLK at 1, and set D_in to 1:

- With **three D latches** sharing CLK, all are open, so the 1 runs through all three after their gate delays.
- With **three flip-flops**, a CLK that merely stays at 1 has no new rising edge, so nothing moves.

### Exit Check (Unassisted Production)

Answer all five before opening any key.

> [!question] 1. Mechanism recall  
> Using the two latches, explain why changing D while CLK = 1 does not change a rising-edge flip-flop's Q.

> [!check]- Answer & Why  
> The first latch is open only when CLK = 0, so it is closed now. M keeps the value captured at the rising edge. The second latch is open, but it sees only M, not D.

> [!question] 2. Discrimination  
> Both outputs start at 0. Which output, X or Y, comes from the flip-flop? Name one slot that proves it.
>
| Slot | A | B | C | D | E | F | G | H |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CLK | 0 | 1 | 1 | 0 | 1 | 1 | 0 | 1 |
| D | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 |
| X | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 |
| Y | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 |

> [!check]- Answer & Why  
> **Y is the flip-flop, X is the latch.** In slot C, D rises while CLK stays 1. X follows immediately, which only the latch does. Y waits for the next rising edge (slot E). Slot F also proves it: X follows D down while Y holds.

> [!question] 3. Draw it yourself  
> Both outputs start at 0. Write the latch output and the flip-flop output for all ten slots, then sketch them as waveforms.
>
| Slot | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CLK | 0 | 1 | 1 | 1 | 0 | 0 | 1 | 1 | 0 | 1 |
| D | 1 | 1 | 0 | 1 | 1 | 0 | 0 | 1 | 1 | 1 |

> [!check]- Answer & Why
>
| Slot | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Latch Q | 0 | 1 | 0 | 1 | 1 | 1 | 0 | 1 | 1 | 1 |
| Flip-flop Q | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 |
>
> The rising edges are at the starts of slots 2, 7, and 10, where the sampled D values are 1, 0, and 1. The flip-flop changes only there. The latch copies D in every slot with CLK = 1 and holds in every slot with CLK = 0.

> [!question] 4. Novel transfer  
> Connect a flip-flop's Q through a NOT gate back to its own D. Start with Q = 0 and use a 100 MHz clock.  
> (a) What is Q after each of four rising edges? (b) What is Q's frequency? (c) Why would a D latch behave badly in the same wiring?

> [!check]- Answer & Why  
> (a) **1, 0, 1, 0.** At each edge, D holds NOT of the old Q. The new D arrives after the edge, so it waits for the next one.  
> (b) **50 MHz.** Q flips once every 10 ns, so one full 0-then-1 cycle takes 20 ns.  
> (c) While CLK = 1, the latch is open. Q changes, NOT Q changes D, and D changes Q again, over and over. How many flips occur depends on gate delays and on how long CLK stays high.

> [!question] 5. Spiral link: multiplexers  
> You have one 2-to-1 multiplexer. What do you connect to its select line and two data inputs to make a D latch? What changes if you swap the two data inputs?

> [!check]- Answer & Why  
> Connect CLK to select, the output Q back to input 0, and D to input 1. Select = 0 means "keep what you have," and select = 1 means "take D."  
> Swapping the data inputs gives a latch that is open when CLK = 0 and holds when CLK = 1. That is exactly the first latch in our flip-flop.

**Ready to move on when** you can do questions 3 and 4 unaided and explain your reasons. If question 3 went wrong in CLK = 0 slots, revisit Step 1. If the flip-flop changed between edges, revisit Step 2.

### Retention Anchors

**Primitives**

- **Clock:** a steady 0/1 signal that sets *when*.
- **D latch:** an open window while CLK = 1.
- **Rising-edge D flip-flop:** a camera shutter at each 0 → 1.

**Causal links**

- SR latch + two AND gates and a NOT → D latch.
- Two D latches with opposite clocks → D flip-flop.
- One latch always closed → no open path from D to Q.
- Each flip-flop samples the old value → one stage per edge in a chain.

**Refuted**

- ✗ "A flip-flop follows D while CLK is high." It samples at the edge and then holds.
- ✗ "One edge carries a bit through the whole chain." Each edge moves it one stage.
