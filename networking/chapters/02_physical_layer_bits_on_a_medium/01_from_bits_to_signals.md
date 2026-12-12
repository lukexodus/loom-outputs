## From bits to signals

### Advance Organizer

IP packets, TCP, TLS, and HTTP all assume the same thing: a stream of 0s and 1s arrives, in order, as sent. This unit examines that assumption at its source. Chapter 2 covers the **physical layer**, the part of the stack that moves bits across a real medium such as a copper wire, a glass fiber, or radio.

That raises two problems:

1. A wire cannot carry "a 1". It can only carry something physical. What does the sender vary, and how does the receiver turn it back into bits?
2. Once the receiver can see that physical thing, *when* should it look at it?

**Refreshers.**

- From ch00.it01: a bit is a 0 or 1, and a byte is 8 bits.
- From ch00.it07: time = size / rate. At $R$ bit/s, one bit lasts $T = 1/R$ seconds, the **bit time**. At 10 Mbit/s, $T = 1/(10\times10^{6})\ \text{s} = 100\ \text{ns}$.

**New vocabulary** (each term is defined where it is first used): *signal*, *symbol and sampling*, and *clock recovery with line coding*.

> [!question] Entry Prediction  
> A sender transmits 100 zeros back to back at 10 Mbit/s ($T = 100$ ns). The rule is simple: **0 = low voltage, 1 = high voltage**, so the wire sits at a flat low level for $100 \times 100\ \text{ns} = 10\ \mu\text{s}$. The receiver counts bits with its own timer, which ticks once every 95 ns instead of 100 ns. Roughly how many zeros does the receiver conclude it received? Does anything on the wire warn it that it is wrong?

> [!check]- Answer & Why  
> The signal lasts 10,000 ns and the receiver ticks every 95 ns, so it counts about $10{,}000 / 95 \approx 105$ bits. That is five phantom zeros. Nothing on the wire warns it: a flat line looks identical whether it lasts 100 bit times or 105. The receiver's timer is its only ruler, and the sender's ruler is slightly different. The rest of this unit is about making the signal itself carry timing information.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the lantern across the valley

Alice stands on one hill with a lantern. Bob stands on another with a stopwatch.

- Their rule: every second, lantern **on = 1**, lantern **off = 0**.
- Alice sends eight 0s, so the lantern stays dark for eight seconds. Bob's stopwatch is a little fast, but over eight seconds he still counts eight.
- Alice sends a hundred 0s and Bob counts a hundred and five. He sees one long darkness with nothing in it that marks the seconds.

Now change the rule: **every second, the lantern must change state at the halfway point.** Alice's bit "1" is *dark for half a second, then lit*. Her bit "0" is *lit for half a second, then dark*. Whatever she sends, Bob sees a flip every second. Each flip is a timestamp from Alice's watch, so Bob can restart his own timing at every flip. His watch can drift only for one second at a time, which is far too short for the error to matter.

That is the whole idea of this unit. The details come next.

#### Representational: names for the pieces

| Everyday term | Networking term | Meaning |
| --- | --- | --- |
| Lantern brightness | **Signal** | A physical quantity that varies over time. On copper it is voltage (the electrical "push", measured in volts). Fiber uses light brightness and radio uses wave strength. Plotted against time, it is a *waveform*. |
| On / off | **Symbol** | One distinct signal value the sender can choose in one time slot. Two voltages means two symbols. |
| Bob looking at the lantern | **Sampling** | Reading the signal's value at a chosen instant. |
| Bob's stopwatch | **Clock** | A circuit that ticks at a steady pace. Every device has its own. |
| Lantern changing state | **Edge** (transition) | A moment where the signal jumps from one level to another. |
| The agreed on/off rule | **Line coding** | The rule that maps bits to symbol patterns. |

Two line codes are used here:

- **NRZ-L** ("non-return-to-zero, level"): the simple rule from the entry prediction. 1 = high, 0 = low, held for the whole bit time.
- **Manchester**: split each bit time into two halves. **1 = low then high, 0 = high then low.** This unit uses this convention throughout. Different textbooks and standards assign the two directions oppositely, so always check which one a document uses.

#### Worked Example: encoding `1 1 0 0 0 0 1 0` in Manchester

The rate is 10 Mbit/s, so $T = 100$ ns and each half is 50 ns.

1. **Split every bit cell into two halves.** This gives each bit a place for a guaranteed edge.
2. **Apply the rule per bit.** The direction of the middle edge carries the data: 1 gives L→H and 0 gives H→L.
3. **Write out the halves:** `LH | LH | HL | HL | HL | HL | LH | HL`.
4. **Check the invariant.** Every cell has an edge at its midpoint. Extra edges at cell boundaries appear only when neighbours need them (a 1 ends high and the next 1 starts low). The longest flat stretch anywhere is two halves, one full $T$. For example, a 1 ends high and a following 0 starts high.
5. **Decode.** Find the mid-cell edges and read the level just after each one. High means 1 and low means 0. Cell 1 is L→H, so the level after the edge is H and the bit is 1. ✓

(svg_diagram) The same bits as NRZ-L and as Manchester:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 580 270" width="100%" role="img" aria-labelledby="wf-title">  
<title id="wf-title">(svg_diagram) NRZ-L versus Manchester waveform for bits 1 1 0 0 0 0 1 0</title>  
<g font-family="sans-serif" font-size="12" fill="currentColor" text-anchor="middle">  
<text x="30" y="28" text-anchor="middle">bits</text>  
<text x="100" y="28">1</text><text x="160" y="28">1</text><text x="220" y="28">0</text><text x="280" y="28">0</text>  
<text x="340" y="28">0</text><text x="400" y="28">0</text><text x="460" y="28">1</text><text x="520" y="28">0</text>  
</g>  
<g stroke="currentColor" stroke-opacity="0.25" stroke-dasharray="3 3">  
<line x1="70" y1="36" x2="70" y2="238" /><line x1="130" y1="36" x2="130" y2="238" /><line x1="190" y1="36" x2="190" y2="238" />  
<line x1="250" y1="36" x2="250" y2="238" /><line x1="310" y1="36" x2="310" y2="238" /><line x1="370" y1="36" x2="370" y2="238" />  
<line x1="430" y1="36" x2="430" y2="238" /><line x1="490" y1="36" x2="490" y2="238" /><line x1="550" y1="36" x2="550" y2="238" />  
</g>  
<g font-family="sans-serif" font-size="11" fill="currentColor">  
<text x="70" y="62">NRZ-L (1 = high, 0 = low)</text>  
<text x="70" y="164">Manchester (1 = low then high, 0 = high then low)</text>  
</g>  
<g fill="none" stroke="currentColor" stroke-width="2">  
<path d="M70,80 H190 V120 H430 V80 H490 V120 H550" />  
<path d="M70,224 H100 V184 H130 V224 H160 V184 H220 V224 H250 V184 H280 V224 H310 V184 H340 V224 H370 V184 H400 V224 H460 V184 H520 V224 H550" />  
</g>  
<g stroke="currentColor" fill="none">  
<line x1="190" y1="134" x2="430" y2="134" />  
<polyline points="196,130 190,134 196,138" /><polyline points="424,130 430,134 424,138" />  
</g>  
<text x="310" y="148" font-family="sans-serif" font-size="11" fill="currentColor" text-anchor="middle">no edge for 4 bit times</text>  
<g fill="currentColor">  
<circle cx="100" cy="204" r="3" /><circle cx="160" cy="204" r="3" /><circle cx="220" cy="204" r="3" /><circle cx="280" cy="204" r="3" />  
<circle cx="340" cy="204" r="3" /><circle cx="400" cy="204" r="3" /><circle cx="460" cy="204" r="3" /><circle cx="520" cy="204" r="3" />  
</g>  
<text x="70" y="258" font-family="sans-serif" font-size="11" fill="currentColor">● = mid-bit edge: one in every bit cell, whatever the data</text>  
</svg>

#### Abstract rule

> **Bits do not travel; symbols do.** The sender maps each bit to symbols and holds each symbol for a fixed time slot. The receiver *samples* the signal once per slot. To sample at the right instants, it must keep a clock aligned with the sender's. It does this by using the signal's own edges as timestamps (**clock recovery**). A line code is good for timing when edges are guaranteed regardless of the data.

#### Faded Examples

**Faded A (one step left to you).** Encode `1 0 0 1`. Steps 1–2 are done: each cell is split in half, and 1 = L→H, 0 = H→L.

> [!question] Step 3: write out the four cells as halves.

> [!check]- Answer & Why  
> `LH | HL | HL | LH`. Each bit maps independently to its own pair: 1 gives `LH` and 0 gives `HL`. Every cell has a mid-edge, and the flat stretch `HL|HL` has edges inside each cell, so the receiver never goes more than one bit time without one.

**Faded B (decode, with fewer hints).** The receiver finds mid-cell edges and sees the halves `LH | LH | HL | LH`.

> [!question] What are the bits, and which rule did you use for each cell?

> [!check]- Answer & Why  
> `1 1 0 1`. In each cell the level after the mid-cell edge is the bit: `LH` ends high, so 1, and `HL` ends low, so 0. You read the *direction* of the edge, not an absolute voltage held for the whole bit time. That is why every cell must contain an edge.

### First-Principles Mechanism & Misconceptions

#### Why a receiver drifts

The sender's clock and the receiver's clock are two separate crystal circuits. Real ones differ from each other by tens to roughly a hundred parts per million. Call the fractional mismatch $\varepsilon$ (for example $\varepsilon = 0.01 = 1\%$). If the receiver samples once per bit time, each sample lands $\varepsilon T$ further from the ideal instant than the previous one:

$$
d = N\,\varepsilon\,T
$$

where $N$ is the number of bit times since the receiver last re-aligned itself. If the receiver samples at the centre of each cell, it can tolerate $d < T/2$ before it reads the neighbouring bit. So

$$
N_{\max} = \frac{0.5}{\varepsilon}
$$

| Mismatch $\varepsilon$ | Bits until a half-bit slip |
| --- | --- |
| 5% (entry prediction) | 10 |
| 1% | 50 |
| 0.01% (100 parts per million) | 5,000 |

Even a very good clock eventually fails if the signal never gives it a chance to re-align.

**Faded C.** At 1 Mbit/s, $\varepsilon = 0.02\% = 0.0002$.

> [!question] How many identical NRZ-L bits in a row can the receiver survive, and how long does that run last in time?

> [!check]- Answer & Why  
> $N_{\max} = 0.5 / 0.0002 = 2{,}500$ bits. At 1 Mbit/s, $T = 1\ \mu\text{s}$, so the run lasts $2{,}500\ \mu\text{s} = 2.5$ ms. The same equation as before applies: delay = count × time per bit. A 2.5 ms flat line is a very ordinary event for a payload full of zeros.

#### Why edges fix it

Each edge is a timestamp from the *sender's* clock. When the receiver sees an edge where it expects one, it re-aligns its timer, which resets $N$ to 0. With Manchester, no more than one bit time passes between edges, so drift can never exceed about $\varepsilon T$, however long the transmission runs. With NRZ-L, the gap between edges depends on the data, so $N$ is unbounded.

```mermaid
flowchart LR
  A["Bits from the layer above"] --> B["Line encoder: bits to symbols"]
  B --> C["Signal on the medium: level vs time"]
  C --> D["Edge detector"]
  C --> E["Sampler: read level at chosen instants"]
  D -->|"edge times"| F["Recovered clock: timer re-aligned at each edge"]
  F -->|"when to sample"| E
  E --> G["Symbols to bits"]
  G --> H["Bits to the layer above"]
```

**Boundary conditions.**

- **Cost.** Manchester guarantees edges by making the line change level up to twice per bit. Why that is expensive is the subject of the next unit. Other line codes guarantee edges more cheaply by remapping bits before transmission, but the principle is the same. The original 10 Mbit/s Ethernet used Manchester.
- **First alignment.** A receiver that has just started listening must still work out *which* edges are mid-cell and which are cell boundaries. This is a "where does the data start" problem, solved separately when we reach how a link marks the start of data.

#### Misconception 1: "The receiver just knows where each bit starts and ends."

> [!question] Both ends agree on 10 Mbit/s with NRZ-L, and their clocks differ by 100 parts per million ($\varepsilon = 0.0001$). The sender transmits an unbroken run of identical bits. After how many bits, and how many microseconds, does the receiver's sample point slide into the neighbouring bit?

> [!check]- Answer & Why  
> **Predict:** "Never, since both know the rate." **Refute:** $N_{\max} = 0.5/0.0001 = 5{,}000$ bits, which is $5{,}000 \times 100\ \text{ns} = 500\ \mu\text{s}$. An agreed rate fixes the *nominal* pace, but the *actual* ticks of two clocks differ, and the difference accumulates. **Repair:** the receiver does not know the boundaries. It *infers* them continuously from the signal's edges, so the signal must contain edges.

#### Misconception 2: "A higher voltage means a higher bit rate."

> [!question] Sender A switches between 0 V and 5 V, choosing a new level every 100 ns. Sender B switches between 0 V and 12 V, choosing a new level every 200 ns. Each level carries one bit. Which sends bits faster?

> [!check]- Answer & Why  
> **Predict:** "B, since 12 V > 5 V." **Refute:** A sends 1 bit per 100 ns = 10 Mbit/s. B sends 1 bit per 200 ns = 5 Mbit/s. Voltage says *which* symbol was chosen. The bit rate is set by *how often* a new symbol is chosen and *how many bits each symbol carries*. **Repair:** rate = symbols per second × bits per symbol. If the sender can use $2^k$ distinguishable levels, each symbol carries $k$ bits (four levels give 2 bits, since $4 = 2^2$). The number of levels matters, not how large the voltage is.

### Contrasting Cases

All cases use 10 Mbit/s and a receiver clock that is 1% off ($N_{\max} = 50$ bits).

| Case | Data and code | Edges the receiver sees | Longest gap between edges | Outcome |
| --- | --- | --- | --- | --- |
| 1 | NRZ-L, alternating `1010…` | An edge every bit | $1\,T$ | **Stays in sync.** Re-aligns every bit. |
| 2 | NRZ-L, 100 zeros | None | $100\,T$ | **Loses sync** after about 50 bits and miscounts. |
| 3 | Manchester, 100 zeros | A mid-cell edge in every bit | $\le 1\,T$ | **Stays in sync.** Same data as case 2. |
| Non-example | Case 2 with 12 V instead of 5 V | None | $100\,T$ | **Still loses sync.** Higher voltage adds no timestamps. |

What varies: the data, the line code, and the voltage. What stays the same: success depends only on the longest gap between edges. NRZ-L is not "broken", because case 1 works. It works only for some data, and the sender above it cannot be expected to avoid sending zeros. A layer whose correctness depends on what the layers above send is a leaky abstraction.

### Exit Check (Unassisted Production)

> [!question] **Mechanism recall.** In two or three sentences, explain why a receiver cannot simply count bit times from an agreed rate, and what a Manchester mid-bit edge gives it.

> [!check]- Answer & Why  
> The two clocks never tick at exactly the same pace, so a receiver counting from the agreed rate accumulates error, $d = N\varepsilon T$, with no limit during a long flat signal. A Manchester mid-bit edge is a timestamp from the sender's clock, guaranteed once per bit. The receiver re-aligns at every edge, so its error never exceeds about one bit time's worth of drift.

> [!question] **Discrimination.** A link sends three payloads using NRZ-L: (a) 1,000 bytes of `0x00`, (b) the ASCII text `hello`, (c) bytes of `0x55` (`01010101`). Rank them by risk of losing sync, with $\varepsilon = 0.01\%$ and 10 Mbit/s. What does Manchester do for each?

> [!check]- Answer & Why  
> (a) is worst. It is 8,000 identical bits with no edges, which exceeds $N_{\max} = 5{,}000$. (b) is safe: ASCII letters like `0x68` (`01101000`) and `0x6F` (`01101111`) contain runs of only a few identical bits. (c) is safest, with an edge at every bit. Manchester gives a mid-cell edge in all three, so it behaves the same whatever the data. This is the point of a line code: the physical layer must work for any payload.

> [!question] **Novel transfer (encoding).** Using this unit's convention, write the Manchester halves for ASCII `h` = `0x68` = `0110 1000`. Then say what the receiver would decode if it had assumed the opposite convention (1 = H→L).

> [!check]- Answer & Why  
> Each bit maps to a pair, with 0 = `HL` and 1 = `LH`: `0→HL`, `1→LH`, `1→LH`, `0→HL`, `1→LH`, `0→HL`, `0→HL`, `0→HL`. This gives `HL LH LH HL LH HL HL HL`. With the opposite convention, every pair decodes to the opposite bit, giving `1001 0111` = `0x97`. The waveform is the same, but the meaning depends on the agreed convention, which is the "agreed syntax and semantics" idea from protocols again.

> [!question] **Novel transfer (drift).** A link runs at 1 Mbit/s with a clock mismatch of 0.1%. What is the longest run of identical NRZ-L bits it can tolerate, and how long is that in time?

> [!check]- Answer & Why  
> $N_{\max} = 0.5 / 0.001 = 500$ bits. With $T = 1\ \mu\text{s}$, that is $500\ \mu\text{s}$. A 0.1% mismatch is ten times larger than the 0.01% case, so the tolerable run is ten times shorter (500 vs 5,000).

> [!question] **Spiral link (ch00.it05).** In ch00.it05 you framed text with a delimiter (CRLF) or a length prefix. Map those two ideas onto this unit's problem of finding bit boundaries. Why was it safe to assume bits at that earlier stage?

> [!check]- Answer & Why  
> A Manchester mid-bit edge is like a delimiter: a marker inside the stream itself that shows where a unit ends. Counting bit times from an agreed rate is like trusting a length prefix without checking it, and it fails if the count is slightly off. The text-framing unit could assume that bits arrived correctly and in order. Getting each bit's boundary right is the job of this layer, and it is what lets everything above treat the stream as clean bytes.

### Retention Anchors

- **Primitives:** signal (a physical quantity over time) → symbols chosen per time slot → sampling at chosen instants. Bit time $T = 1/R$. Bit rate = symbol rate × bits per symbol.
- **Manchester (this unit's convention):** 1 = L→H, 0 = H→L. The bit is the level after the mid-cell edge. Every cell has an edge, so the longest gap is $\le 1\,T$.
- **Causal edges:**
  - separate clocks → mismatch $\varepsilon$ → drift $d = N\varepsilon T$ → slip after $N_{\max} = 0.5/\varepsilon$ bits
  - edges in the signal → timestamps from the sender's clock → the receiver re-aligns → $N$ reset to 0
  - guaranteed edges → sync regardless of data, at the cost of more level changes per bit
- **Refuted misconceptions:**
  - The receiver does *not* just know where bits start and end. It infers boundaries from edges, and an agreed rate only sets the nominal pace.
  - Higher voltage does *not* mean a higher bit rate. Rate depends on how often symbols change and how many bits each carries.
