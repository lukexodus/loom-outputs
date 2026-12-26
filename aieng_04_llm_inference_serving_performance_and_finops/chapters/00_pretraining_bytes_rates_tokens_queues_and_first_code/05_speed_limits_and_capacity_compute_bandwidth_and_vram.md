## Speed Limits and Capacity: Compute, Bandwidth, and VRAM

### Advance Organizer

You can already find how many **bytes** a model's weights occupy and how many **FLOPs** a matrix–vector layer needs. A FLOP (floating-point operation) is one addition or multiplication on numbers that can have decimal points.

Running a model for real users raises two hardware questions:

1. **Does it fit?**
2. **What is the least time each part of the work could take?**

The hardware here is a **GPU** (graphics processing unit), a chip that performs many arithmetic operations at once. It sits on a card with its own memory, called **VRAM** (video random-access memory).

This unit gives you three separate numbers to read from a GPU's **spec sheet** (the maker's table of hardware limits), and one equation to use with them.

| Refresher | One sentence |
| --- | --- |
| Bytes per number | FP32 uses 4 bytes, FP16 and BF16 use 2, INT8 uses 1, and INT4 uses half a byte. |
| Matrix–vector product | Each weight costs about two FLOPs: one multiply and one add. |
| Rearranging | From $a = b \div c$ you can also get $b = a \times c$ and $c = b \div a$. |

All GB in this unit are **decimal**: 1 GB = $10^9$ bytes. The card specs and timings below are made-up round numbers for practice, not real products.

---

> [!question] Entry Prediction
>
| Spec | Card A | Card B |
| --- | --- | --- |
| VRAM | 24 GB | 48 GB |
| Memory bandwidth | 800 GB/s | 400 GB/s |
| Peak compute (FP16) | 100 TFLOP/s | 200 TFLOP/s |
>
> Card B has twice the VRAM and twice the compute figure. **Which card can read 16 GB of weights out of its VRAM in less time?** Commit to A, B, or "same", and write one reason.

> [!check]- Answer & Why  
> **Card A**, in half the time. Reading data is limited by **memory bandwidth**, and A's is twice B's. B's larger VRAM says how much it can *hold*. B's larger compute figure says how fast it can *calculate*. Neither says how fast it can *move* data.
>
> If you picked B, you probably treated "bigger card" as "faster at everything". The rest of this unit takes that idea apart.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete picture

Picture a workshop with a storeroom, a doorway, and a team at a workbench.

<!-- tapestry-visual:start id=ch00.it05.v1 -->
![Workshop with a storeroom connected by a doorway to a workbench, labelled as GPU memory capacity, memory bandwidth, and compute throughput.](Attachments/ch00_it05_v1.png)
*A bigger storeroom does not widen the doorway or speed up the workers.*
<!-- tapestry-visual:end id=ch00.it05.v1 -->

- **Storeroom size** is how many crates can be kept. This is **VRAM capacity**, measured in bytes.
- **Doorway flow** is how many crates pass through each second. This is **memory bandwidth**, measured in bytes per second.
- **Workbench pace** is how many assembly steps the team completes each second. This is **compute throughput**, measured in FLOP/s.

**Where the picture breaks:** reading data from VRAM does not remove it, so the storeroom never empties just because data was read. The same data can be read again and again.

#### Step 2: The same structure on a GPU card

```mermaid
flowchart LR
    subgraph CARD["GPU Card A"]
        V["VRAM<br/>Capacity: 24 GB<br/>How much it holds"]
        C["Compute units<br/>Throughput: 100 TFLOP/s<br/>How fast it calculates"]
        V <-->|"Memory bandwidth: 800 GB/s<br/>How fast data moves"| C
    end
```

**Reading the units:**

- **G** (giga) means $10^9$, a billion. **T** (tera) means $10^{12}$, a trillion.
- **1 TFLOP** is an *amount* of work: a trillion operations.
- **1 TFLOP/s** is a *rate*: a trillion operations each second.
- Spec sheets often write "TFLOPS". That capital S means "per second".

#### Step 3: Worked Example 1, moving data

*How long does Card A need to read 16 GB?*

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Name the amount | 16 GB | The unit (bytes) tells you which spec line applies. |
| 2. Pick the matching rate | 800 GB/s | Bytes need a bytes-per-second rate. |
| 3. Divide | $16 \div 800 = 0.02$ s | GB cancels, leaving seconds. |
| 4. Sanity check | 16 is one fiftieth of 800 | So it should take one fiftieth of a second. ✓ |

That is **20 ms**. A millisecond (ms) is one thousandth of a second.

#### Step 4: Worked Example 2, doing arithmetic

*How long does Card A need for 1 TFLOP of FP16 arithmetic?*

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Name the amount | 1 TFLOP | This is calculation, not data movement. |
| 2. Pick the matching rate | 100 TFLOP/s | Operations need an operations-per-second rate. |
| 3. Divide | $1 \div 100 = 0.01$ s | TFLOP cancels, leaving seconds. |
| 4. Sanity check | 100 TFLOP fits in one second | So 1 TFLOP takes a hundredth of a second. ✓ |

That is **10 ms**. You now have two times from two different rates. Keep them as two separate answers.

#### Step 5: Faded example

> [!question] Fill in the blanks for Card B  
> Card B must (i) read 8 GB and (ii) perform 3 TFLOP of FP16 arithmetic. Find each time.
>
| Step | Reading | Arithmetic |
| --- | --- | --- |
| Amount | 8 GB | 3 TFLOP |
| Matching rate | ______ | ______ |
| Time in ms | ______ | ______ |

> [!check]- Answer & Why
>
| Step | Reading | Arithmetic |
| --- | --- | --- |
| Matching rate | 400 GB/s | 200 TFLOP/s |
| Time | $8 \div 400 = 0.02$ s = 20 ms | $3 \div 200 = 0.015$ s = 15 ms |
>
> The amount's unit chooses the rate: bytes go with bandwidth, and FLOPs go with compute. VRAM's 48 GB appears in neither division because it is not a rate.

#### Step 6: The abstract rule

$$
\text{time} = \frac{\text{amount}}{\text{rate}}
$$

| Job | Amount | Rate | Result |
| --- | --- | --- | --- |
| Move data | bytes | memory bandwidth (bytes/s) | seconds |
| Calculate | FLOPs | compute throughput (FLOP/s) | seconds |

**VRAM capacity** stands apart. It answers a yes-or-no question: is the number of bytes you need to keep no larger than the number the card can hold?

**Invariant:** the amount and the rate must count the same kind of thing.

---

### First-Principles Mechanism & Misconceptions

#### Why the three numbers are independent

They come from different physical features of the card:

- **Capacity** depends on how many bytes the memory chips can store.
- **Bandwidth** depends on how many data wires connect memory to the processor, and how fast each wire signals.
- **Compute throughput** depends on how many arithmetic circuits there are, and how fast they run.

A maker can fit denser memory chips on the same wires. Capacity goes up, while bandwidth can stay exactly where it was.

#### Reading a timing log

Here is a small log of measured run times. A log like this is one form of **telemetry**: measurements collected from a running system.

```text
card   job                  amount     measured_time
A      read_from_vram       16 GB      0.025   s
B      read_from_vram       16 GB      0.050   s
A      fp16_arithmetic      1 TFLOP    0.0125  s
B      fp16_arithmetic      1 TFLOP    0.00625 s
```

Rearrange the equation to get the **achieved rate**: rate = amount ÷ time.

For Card A's read, $16 \div 0.025 = 640$ GB/s. That is $640 \div 800 = 80\%$ of the spec sheet figure.

Spec sheet rates are **peaks**, meaning upper limits. A time computed from a peak rate is therefore a **floor**: the job can take longer, but not less. Every row in this log happens to reach 80%. Real percentages vary with the job and the software.

#### Misconception 1: "A GPU's speed is a single number"

> [!question] Predict  
> A colleague says, "Card B is the 2× faster card." Using the log above, is that right?

> [!check]- Answer & Why  
> **Refute:** B finishes the arithmetic in half A's time (6.25 ms against 12.5 ms). It takes **twice** A's time for the read (50 ms against 25 ms). One "2× faster" label cannot describe both.
>
> **Repair:** always finish the sentence: "faster **at what**?" Say "B has twice A's peak FP16 compute and half A's memory bandwidth."

Even "compute speed" on one card is not a single number. It depends on the number format. Suppose Card A's sheet also lists 50 TFLOP/s for FP32. Then 1 TFLOP takes 20 ms in FP32 and 10 ms in FP16. Always read the line that matches your format.

#### Misconception 2: "More VRAM means faster data movement"

> [!question] Predict  
> You swap Card A (24 GB) for Card B (48 GB). Your weights are 16 GB and fit on both. What happens to the minimum time needed to read them once?

> [!check]- Answer & Why  
> **Refute:** it goes from $16 \div 800 = 20$ ms up to $16 \div 400 = 40$ ms. More VRAM came with *slower* movement here.
>
> **Repair:** capacity decides *whether* data can be kept on the card. Bandwidth decides *how fast* it can be moved. A larger card may also have higher bandwidth, but you must read that on its own line.

#### Boundary conditions

- **The path matters.** "Memory bandwidth" covers movement between VRAM and the compute units. Loading a file from disk into VRAM uses other paths with their own, usually much lower, rates.
- **Very small jobs** also pay fixed start-up delays, which this equation ignores.
- **GB labels vary.** Some tools and spec sheets write "GB" but count in binary GiB ($2^{30}$ bytes). Check which one before judging a tight fit.
- **Fitting the weights is necessary, not sufficient.** Running a model needs VRAM for working data too.

---

### Contrasting Cases

#### Case 1: Change the number format

A model has 8 billion weights. Read them once on Card A.

|  | FP16 | INT8 |
| --- | --- | --- |
| Footprint | $8\times10^9 \times 2 = 16$ GB | $8\times10^9 \times 1 = 8$ GB |
| Read time at 800 GB/s | 20 ms | 10 ms |

The rate stayed fixed and the amount halved, so the time floor halved. This compares only data movement. It says nothing about whether the model's answers stay equally good.

#### Case 2: Traffic can exceed capacity

| Question about Card A | Calculation | Meaning |
| --- | --- | --- |
| How long to read all of VRAM once? | $24 \div 800 = 0.03$ s | 30 ms |
| How much can it read in 1 s? | $800 \times 1 = 800$ GB | About 33 full passes over 24 GB |

Reading 800 GB in a second does not require storing 800 GB. The same bytes are read repeatedly.

#### Non-example beside the examples

| Question | Use time = amount ÷ rate? | Reason |
| --- | --- | --- |
| How long to read 16 GB at 800 GB/s? | **Yes** | Bytes and bytes per second |
| How long for 2 TFLOP at 100 TFLOP/s? | **Yes** | FLOPs and FLOP/s |
| Does a 30 GB model fit in 24 GB? | **No** | A capacity comparison: $30 > 24$, so it does not fit |
| What is 24 GB ÷ 100 TFLOP/s? | **No** | Bytes and FLOPs do not cancel, so the result is not a time |

---

### Exit Check (Unassisted Production)

Write your answers before opening each block. Use no notes or sizing calculator.

> [!question] 1. Mechanism recall  
> Name the three spec sheet numbers, give the unit of each, and state the question each one answers. Then write the time equation.

> [!check]- Answer & Why
>
| Number | Unit | Question |
| --- | --- | --- |
| VRAM capacity | bytes | Can it be held? |
| Memory bandwidth | bytes/s | How fast can data move? |
| Compute throughput | FLOP/s | How fast can arithmetic be done? |
>
> time = amount ÷ rate. The two "per second" numbers go into this equation. Capacity is compared with a size.

> [!question] 2. Discrimination
>
| Spec | Card C | Card D |
| --- | --- | --- |
| VRAM | 80 GB | 16 GB |
| Memory bandwidth | 500 GB/s | 1,000 GB/s |
| Peak compute | 50 TFLOP/s | 150 TFLOP/s |
>
> (a) Which card can hold 20 GB of weights? (b) Which reads 12 GB sooner, and by how much? (c) Which finishes 3 TFLOP sooner?

> [!check]- Answer & Why  
> (a) **Only C**, because $20 \le 80$ and $20 > 16$.
>
> (b) **D**: $12 \div 1000 = 12$ ms, against C's $12 \div 500 = 24$ ms. D is 12 ms sooner.
>
> (c) **D**: $3 \div 150 = 20$ ms, against C's $3 \div 50 = 60$ ms.
>
> D is faster on both timed jobs and still cannot hold the 20 GB of weights. Speed cannot make up for missing capacity in a plan that requires all the weights in VRAM.

> [!question] 3. Novel transfer  
> (a) A requirement says 24 GB must be read from VRAM in **at most** 30 ms. What is the lowest bandwidth that could possibly meet it?
>
> (b) A disk delivers 2 GB/s. What is the least time needed to load 16 GB from it?

> [!check]- Answer & Why  
> (a) rate = amount ÷ time = $24 \div 0.030 = 800$ GB/s. This assumes the card reaches its peak. Since real jobs often fall short, you would want headroom above 800 GB/s.
>
> (b) $16 \div 2 = 8$ s. The GPU's 800 GB/s does not apply, because this data is travelling a different path. Use the rate of the path actually being used.

> [!question] 4. Spiral link: from shapes to footprint to time  
> A model holds 2,500 weight matrices, each of shape $2{,}000 \times 2{,}000$, stored in BF16. Card A runs BF16 arithmetic at 100 TFLOP/s. Each matrix is used once, in a matrix–vector product.
>
> Find (a) the footprint, (b) whether the weights fit on Card A, (c) the minimum time to read them once, and (d) the minimum time for the arithmetic.

> [!check]- Answer & Why  
> Weight count: $2{,}500 \times 2{,}000 \times 2{,}000 = 10^{10}$, or 10 billion.
>
> (a) $10^{10} \times 2$ bytes = **20 GB**.
>
> (b) **Yes**, the weights fit in 24 GB, leaving 4 GB. Whether that is enough for working data is a separate check.
>
> (c) $20 \div 800 = 0.025$ s = **25 ms**.
>
> (d) Arithmetic: $2 \times 10^{10}$ FLOPs = 0.02 TFLOP. Time: $0.02 \div 100 = 0.0002$ s = **0.2 ms**.
>
> The same weight count feeds both calculations, in different units: bytes for moving, FLOPs for calculating. Report (c) and (d) separately. How to interpret the pair is the subject of the next unit.

---

### Retention Anchors

**Primitives**

- **VRAM capacity** (bytes): what can be held.
- **Memory bandwidth** (bytes/s): how fast data moves between VRAM and compute units.
- **Compute throughput** (FLOP/s): how fast arithmetic is done.
- **time = amount ÷ rate**

**Causal edges**

- Weight count × bytes per number → footprint → fit check and movement time.
- Weight count × 2 → FLOPs for matrix–vector work → arithmetic time.
- Peak rate → time floor, not a promised time.

**Refuted misconceptions**

- "A GPU has one speed." It has separate rates for moving and calculating, and the compute rate depends on number format.
- "More VRAM moves data faster." Capacity and bandwidth are separate spec lines.

**One-line habit:** before dividing, ask, "Am I moving bytes, doing FLOPs, or only checking that something fits?"
