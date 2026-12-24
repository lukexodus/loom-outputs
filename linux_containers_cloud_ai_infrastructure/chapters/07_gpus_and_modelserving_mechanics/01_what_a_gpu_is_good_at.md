## What a GPU Is Good At

### Advance Organizer

You already know that a process consumes two main things: **CPU time** and **memory**. This chapter adds a second processor with a second memory, the **GPU** (graphics processing unit). It began as a chip for drawing images and is now widely used for large amounts of arithmetic.

GPUs are expensive, so an operator has to answer two questions before using one:

1. Will this work run faster on a GPU at all?
2. If so, what limits its speed?

**Refreshers**

- **CPU and memory:** a process gets turns on CPU cores and keeps its working data in RAM.
- **Rate and latency:** a rate is an amount per second, latency is how long one thing takes, and time = amount ÷ rate.

**Words used below**

| Term | Plain meaning |
| --- | --- |
| Core | A part of a processor that carries out instructions |
| Host | The ordinary computer (CPU and RAM) that the GPU is plugged into |
| Operation | Here, one addition or multiplication |
| TFLOP/s | $10^{12}$ operations per second on numbers with decimal points |
| Bandwidth | Bytes per second that can be moved from one place to another |
| GB, TB | $10^9$ bytes and $10^{12}$ bytes |

> [!question] Entry Prediction  
> Each job starts with its data in host RAM and needs its result back there. For each, predict whether a GPU helps.
>
> - **A:** Add 1, once, to each of 250 million numbers.
> - **B:** Run 8,000 calculation steps, where each step needs the result of the one before.
> - **C:** Do 1,000 operations on each of 250 million numbers. No number depends on another.

> [!check]- Answer & Why
>
> - **A: likely slower.** Moving the data to the GPU and back costs more than the tiny amount of arithmetic saves.
> - **B: slower.** Only one step can run at a time, so thousands of GPU cores have nothing to do.
> - **C: faster.** There is plenty of independent work, and enough arithmetic per number to repay the cost of moving it.
>
> The sections below put numbers on all three.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Many slow workers against a few fast ones

Take these invented timings, and ignore data movement for now:

- A CPU has **8 cores**, and each finishes one step in **1 ns** (a billionth of a second).
- A GPU has **1,000 cores**, and each finishes one step in **4 ns**.

**Worked trace 1: add 10 to each of 8,000 numbers.** No addition needs any other addition's result.

| Processor | Numbers per round | Rounds | Time |
| --- | --- | --- | --- |
| CPU | 8 | 1,000 | 1,000 ns |
| GPU | 1,000 | 8 | **32 ns** |

The GPU is about 31 times faster, although each of its cores is 4 times slower.

**Worked trace 2: a chain of 8,000 steps**, where `x = x * 3 + 1` is repeated on a single `x`.

| Processor | Usable cores | Rounds | Time |
| --- | --- | --- | --- |
| CPU | 1 | 8,000 | **8,000 ns** |
| GPU | 1 | 8,000 | 32,000 ns |

Now the GPU is 4 times slower. Its other 999 cores cannot start a step whose input does not exist yet.

This is **massively parallel arithmetic**: a GPU gets its speed from doing the same kind of calculation on a very large number of independent items at once.

#### Step 2: The GPU has its own memory

A typical server GPU is a separate card with memory chips of its own, called **GPU memory** (or VRAM). It is not part of host RAM. The card connects to the host through a link called **PCIe**.

```mermaid
flowchart LR
  subgraph HOST["Host"]
    CPU["CPU cores"] <-->|"about 100 GB/s"| RAM["Host RAM"]
  end
  subgraph CARD["GPU card"]
    GMEM["GPU memory, 24 GB"] <-->|"about 1,000 GB/s"| GPU["GPU cores"]
  end
  RAM <-->|"PCIe link, about 20 GB/s"| GMEM
```

These are invented round figures for a **teaching GPU** and its host, used for the rest of the unit:

|  | Arithmetic speed | Memory bandwidth |
| --- | --- | --- |
| CPU (all cores) | 1 TFLOP/s | 100 GB/s |
| Teaching GPU | 20 TFLOP/s | 1,000 GB/s |

Notice the narrowest path: the **link**. A job whose data starts in host RAM goes through three stages:

1. Copy the input across the link into GPU memory.
2. Compute, reading and writing GPU memory.
3. Copy the result back across the link.

#### Step 3: Which is slower, the arithmetic or the feeding?

The GPU cores can only calculate on data that reaches them. So there are two clocks to compare: time spent **calculating** and time spent **moving bytes** between GPU memory and the cores.

**Worked example.** We have 250 million numbers of 4 bytes each, which is 1 GB. We read each once and write each result once, so 2 GB moves in GPU memory.

|  | **Job L** (light): add 1 | **Job H** (heavy): 1,000 operations each |
| --- | --- | --- |
| Operations | $250 \times 10^6$ | $250 \times 10^9$ |
| Calculating: operations ÷ 20 TFLOP/s | 0.0125 ms | **12.5 ms** |
| Moving: 2 GB ÷ 1,000 GB/s | **2 ms** | 2 ms |
| Slower clock | Moving | Calculating |
| Name | **Bandwidth-bound** | **Compute-bound** |

("ms" is a thousandth of a second.)

- **Compute-bound** means arithmetic speed sets the pace. Faster cores would help.
- **Bandwidth-bound** means memory bandwidth sets the pace. The cores sit waiting for data, so faster cores would barely help.

**Now add the link.** Copying 1 GB in takes 50 ms, and copying 1 GB out takes another 50 ms.

| Job | CPU time (slower of its two clocks) | GPU, including copies | GPU, data already there and result stays |
| --- | --- | --- | --- |
| L | 20 ms (moving) | 102 ms (**5.1× slower**) | 2 ms (10× faster) |
| H | 250 ms (calculating) | 112.5 ms (2.2× faster) | 12.5 ms (20× faster) |

The same job can win or lose depending on **where the data already is**.

#### Step 4: The abstract rule

Let $F$ be the operations required, $B$ the bytes moved within GPU memory, $P$ the peak arithmetic speed and $W$ the GPU memory bandwidth. Assuming calculating and moving overlap:

$$
t_{\text{GPU work}} \approx \max\left(\frac{F}{P},\ \frac{B}{W}\right)
$$

$$
t_{\text{total}} \approx t_{\text{copy in}} + t_{\text{GPU work}} + t_{\text{copy out}}
$$

You can decide the bound without timing anything. Compare the job's **operations per byte**, $F/B$, with the GPU's **balance point**, $P/W$.

- The teaching GPU's balance point is $20 \times 10^{12} / 10^{12} = 20$ operations per byte.
- Job L does 0.125 operations per byte, far below 20, so it is bandwidth-bound.
- Job H does 125 operations per byte, above 20, so it is compute-bound.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 270" role="img" font-family="sans-serif" font-size="11" fill="currentColor">  
<title>Speed limit against operations per byte (svg_diagram)</title>  
<line x1="70" y1="220" x2="470" y2="220" stroke="currentColor" />  
<line x1="70" y1="20" x2="70" y2="220" stroke="currentColor" />  
<text x="70" y="235" text-anchor="middle">0.1</text>  
<text x="170" y="235" text-anchor="middle">1</text>  
<text x="270" y="235" text-anchor="middle">10</text>  
<text x="370" y="235" text-anchor="middle">100</text>  
<text x="470" y="235" text-anchor="middle">1000</text>  
<text x="270" y="250" text-anchor="middle">operations per byte (each step ×10)</text>  
<text x="62" y="224" text-anchor="end">0.01</text>  
<text x="62" y="174" text-anchor="end">0.1</text>  
<text x="62" y="124" text-anchor="end">1</text>  
<text x="62" y="74" text-anchor="end">10</text>  
<text x="62" y="24" text-anchor="end">100</text>  
<text x="74" y="14">achievable TFLOP/s</text>  
<polyline points="70,170 300,55 470,55" fill="none" stroke="`#2f7ed8`" stroke-width="3" />  
<polyline points="70,220 270,120 470,120" fill="none" stroke="`#d9661f`" stroke-width="3" stroke-dasharray="7 4" />  
<line x1="300" y1="55" x2="300" y2="220" stroke="currentColor" stroke-dasharray="2 4" />  
<text x="304" y="210">balance point 20</text>  
<circle cx="80" cy="165" r="4" />  
<text x="88" y="180">Job L</text>  
<circle cx="380" cy="55" r="4" />  
<text x="380" y="45" text-anchor="middle">Job H</text>  
<text x="180" y="80">GPU: sloped = bandwidth limit</text>  
<text x="390" y="72">flat = compute limit</text>  
<text x="360" y="137">CPU</text>  
<text x="70" y="265">Speed limits, copies over the link not included (svg_diagram)</text>  
</svg>

### First-Principles Mechanism & Misconceptions

#### Why the GPU behaves this way

- **A CPU** spends much of its chip on making one stream of instructions fast, for example by guessing which way an `if` will go and keeping recently used data close by.
- **A GPU** spends much more of its chip on arithmetic units. Groups of them carry out the same instruction together on different data. This gives a huge total rate, but weaker performance for any single stream.
- **Thousands of arithmetic units need a great deal of data**, so GPU memory is placed close to the chip with a very wide connection. That buys bandwidth, at the price of a fixed and fairly small capacity.

One consequence: if items in a group take different branches of an `if`, the group has to handle each branch in turn, and some units sit idle. Independent work is necessary, and **similar** work is better.

#### The driver and CUDA libraries

A GPU does nothing for a program that was not built to use it. **CUDA** is NVIDIA's platform for running calculations on its GPUs. (AMD's counterpart is called ROCm.)

```mermaid
flowchart TB
  APP["Your program (user space)"] --> LIB["CUDA libraries: ready-made GPU routines (user space)"]
  LIB --> UDRV["Driver library (user space)"]
  UDRV --> KDRV["Driver kernel module (kernel space)"]
  KDRV --> HW["GPU hardware"]
```

- The **driver** is the software that controls the card. Part of it runs in the Linux kernel and part in user space.
- The **CUDA libraries** hold prewritten GPU routines. For example, cuBLAS does grid-of-numbers (matrix) arithmetic.
- To Linux, your program is still an ordinary process with a PID and host memory. It reaches the card through device files such as `/dev/nvidia0`.

The command `nvidia-smi` asks the driver for status. This output is trimmed and illustrative:

```plaintext
Driver Version: 570.xx     CUDA Version: 12.8
GPU 0   Memory-Usage: 1050MiB / 22888MiB   GPU-Util: 97%
```

- **CUDA Version** is the newest CUDA version this driver supports. It does not tell you which libraries are installed.
- A newer driver generally runs programs built with older CUDA. A program built with newer CUDA than the driver supports may fail. NVIDIA provides some compatibility exceptions, so check its compatibility table.
- 22,888 MiB is about 24 GB: binary units again.
- **GPU-Util** is the share of recent time in which some GPU routine was running. A reading of 97% does **not** show that 97% of the cores were busy, or which bound applies.

#### Misconception 1: "A GPU is a faster CPU"

> [!question] Predict  
> You install a GPU, its driver and the CUDA libraries on a server. An existing Python log parser is left unchanged. How much faster does it run?

> [!check]- Answer & Why  
> **Not faster at all.**
>
> **Refute:** nothing in the parser sends work to the GPU. Installing libraries does not rewrite a program.
>
> **Repair:** a GPU is a *different* processor. A speed-up needs (1) code that uses it, (2) lots of independent, similar work and (3) savings larger than the copying costs. A parser that reads a file line by line and branches heavily is a poor candidate even if rewritten.

#### Misconception 2: "A full GPU spills into host RAM, like swap"

> [!question] Predict  
> On a Linux server, 20 GB of a 24 GB GPU is in use. The host has 200 GB of RAM free. A CUDA program makes an ordinary request for 6 GB of GPU memory. What happens?

> [!check]- Answer & Why  
> **The request fails**, usually reported as "CUDA out of memory".
>
> **Refute:** only 4 GB is free on the card. An ordinary GPU allocation is served from GPU memory, and Linux swap does not extend it. The error goes back to the program, which may handle it or exit. The kernel OOM killer is not what rejected the request.
>
> **Repair:** budget GPU memory as its own hard limit, counting every process using that card. To fit, reduce the working data, process it in pieces or use a GPU with more memory.

**Boundary conditions for Misconception 2**

- CUDA offers **unified memory**, which a program must ask for. It can let the program use more than the card holds by moving data on demand, but data crossing the link can make this much slower.
- Some machines have CPU and GPU sharing one physical memory, or joined by a much faster, more tightly integrated link. The separate-card picture does not fully apply to them.
- Some Windows drivers can fall back to system RAM. Do not carry that experience to a Linux server.

#### Where the two-clock rule breaks

- **Very small jobs:** the fixed delay of starting work on the GPU can exceed the work itself.
- **Too little parallel work:** a chain like trace 2 is limited by the speed of one stream, so neither peak figure is relevant.
- **Waiting on something else:** disk, network or database delays are outside both clocks.
- **Peaks are optimistic:** real programs often reach well below them. Treat the result as a best-case time, not a forecast.
- **Reused data:** data kept in small, fast memory on the chip (a **cache**) need not be fetched again, which lowers $B$.

```mermaid
flowchart TD
  A{"Much independent, similar work?"} -->|No| C["Stay on CPU"]
  A -->|Yes| B{"Code or library can use the GPU?"}
  B -->|No| C
  B -->|Yes| D{"Working data fits in GPU memory?"}
  D -->|No| E["Split the work or use a larger GPU"]
  E --> F
  D -->|Yes| F{"Copy + GPU time beats CPU time?"}
  F -->|No| C
  F -->|Yes| G{"Operations per byte above balance point?"}
  G -->|Yes| H["Compute-bound"]
  G -->|No| I["Bandwidth-bound"]
```

### Contrasting Cases

A **matrix** is a grid of numbers. Take $N = 10{,}000$, with 4 bytes per number, on the teaching GPU.

|  | **Matrix × matrix** | **Matrix × single column** | **Non-example: web handler** |
| --- | --- | --- | --- |
| Work | Each of $N^2$ outputs combines $N$ pairs | Each of $N$ outputs combines $N$ pairs | Waits for a database reply |
| Operations | $2N^3 = 2 \times 10^{12}$ | $2N^2 = 2 \times 10^{8}$ | Very few |
| Main data read | $2N^2$ numbers (0.8 GB) | about $N^2$ numbers (0.4 GB) | A small request |
| Operations per byte | Can be in the hundreds or more | About 0.5 | Not the question |
| Limit | **Compute** | **Bandwidth** | **Waiting** |
| Better choice | Faster arithmetic | More bandwidth | Fix the slow dependency |

The first two are both "matrix math", yet they have different limits. In matrix × matrix, each number fetched can be **reused many times**. In matrix × column, each matrix number is used **once**. The name of a job does not decide its bound; the amount of reuse does.

The matrix × matrix figure assumes good reuse of data on the chip. Real routines read some data more than once, but well-written ones still do a lot of arithmetic per byte.

#### Faded example

> [!question] Complete the estimate  
> A job processes 500 million 4-byte numbers with **8 operations each**, reading each once and writing each result once. Use the teaching GPU and CPU.
>
> 1. Operations $F$ = ____ ; bytes moved $B$ = ____
> 2. Calculating time = ____ ; moving time = ____ ; bound = ____
> 3. GPU total, including copying in and out = ____
> 4. CPU time = ____ ; verdict = ____

> [!check]- Answer & Why
>
> 1. $F = 4 \times 10^9$. The data is 2 GB, so $B = 4$ GB (read plus write).
> 2. Calculating: $4 \times 10^9 / (20 \times 10^{12}) = 0.2$ ms. Moving: $4 / 1000$ s $= 4$ ms. **Bandwidth-bound**, at 1 operation per byte against a balance point of 20.
> 3. Copy in is $2/20$ s $= 100$ ms, and copy out is another 100 ms. Total: **204 ms**.
> 4. CPU calculating is 4 ms and moving is 40 ms, so it takes **40 ms**. The CPU wins by 5.1×.
>
> **Why:** the GPU part takes only 4 ms, but it is buried under 200 ms of copying. Faster GPU cores would change almost nothing.

### Exit Check (Unassisted Production)

Answer from memory, on paper, before opening each key.

> [!question] 1. Mechanism recall  
> Name the two clocks that compete inside a GPU job, the quantity that tells you which wins, and the extra cost when data starts in host RAM.

> [!check]- Answer & Why  
> The clocks are **calculating** ($F/P$) and **moving bytes** ($B/W$). Compare $F/B$ with the balance point $P/W$: above it the job is compute-bound, below it bandwidth-bound. Data in host RAM adds **copy time across the link**, which is separate from GPU memory bandwidth and much slower on our teaching system.

> [!question] 2. Discrimination  
> Classify each on the teaching GPU: (a) 0.5 operations per byte, data already on the GPU; (b) 300 operations per byte; (c) a request that spends 95% of its time waiting for another service.

> [!check]- Answer & Why  
> (a) **Bandwidth-bound**, since 0.5 is below 20.  
> (b) **Compute-bound**, since 300 is above 20.  
> (c) **Neither.** The time goes on waiting. Even if the other 5% took no time at all, the request would be only about 5% shorter.

> [!question] 3. Break-even  
> Job L (copy in and out 100 ms in total, 2 ms per pass on the GPU, 20 ms per pass on the CPU) is now repeated $n$ times on the same data, with one copy in and one copy out. From which whole number $n$ does the GPU win?

> [!check]- Answer & Why  
> Solve $100 + 2n < 20n$, which gives $n > 5.56$. The GPU wins **from 6 passes** (112 ms against 120 ms).
>
> **Why:** the copy cost is paid once and shared across all passes. The job stays bandwidth-bound; what changed is that the data is reused where it already sits.

> [!question] 4. Novel transfer  
> Card X does 40 TFLOP/s with 1 TB/s of bandwidth. Card Y does 20 TFLOP/s with 3 TB/s. Data is already on the card. Pick a card for each job.
>
> - Job P: $6 \times 10^{11}$ operations, 300 GB moved.
> - Job Q: $4 \times 10^{12}$ operations, 40 GB moved.

> [!check]- Answer & Why
>
| Job | Card X: calculate / move | Card Y: calculate / move | Pick |
| --- | --- | --- | --- |
| P | 15 / **300 ms** | 30 / **100 ms** | **Y**, 3× faster |
| Q | **100** / 40 ms | **200** / 13 ms | **X**, 2× faster |
>
> **Why:** P does 2 operations per byte, so bandwidth limits it. Q does 100, so arithmetic limits it. Neither card is "faster" without naming the job. Both estimates also assume the data fits on the card.

> [!question] 5. Diagnose  
> A program built with CUDA 13.0 fails at startup on a server where `nvidia-smi` shows `CUDA Version: 12.4`. The GPU is idle and has free memory. What is your leading explanation and next step?

> [!check]- Answer & Why  
> The **driver is too old** for the CUDA version the program was built with. Confirm it in the program's error output, then check NVIDIA's compatibility table. The usual fix is a newer driver, or a build of the program made for CUDA 12.
>
> **Why:** the libraries depend on the driver beneath them. Free memory and idle cores cannot make up for that mismatch.

> [!question] 6. Spiral link: what a process consumes  
> A process runs in a cgroup with `memory.max` of 8 GB and no swap. It allocates 12 GB of GPU memory on an empty 24 GB card. It then loads 10 GB of data into its own buffers in host RAM. Which step is in trouble, and why?

> [!check]- Answer & Why  
> The **12 GB GPU allocation can succeed**, because `memory.max` does not count this GPU memory. The **10 GB host load exceeds 8 GB**, and these buffers cannot simply be discarded like clean page cache. Expect a cgroup OOM kill, with exit code **137**.
>
> **Why:** a GPU program has two memory budgets as well as two kinds of processor time. A GPU "out of memory" error and a host OOM kill come from different limits and need different fixes.

### Retention Anchors

**Primitives**

- **Massively parallel arithmetic:** many independent, similar calculations at once.
- **GPU memory:** a separate, fixed budget, fed from host RAM over a link.
- **Compute-bound / bandwidth-bound:** limited by arithmetic speed / by memory bandwidth.
- **Driver and CUDA libraries:** the software layers a program needs to use an NVIDIA GPU.

**Causal edges**

- Dependent steps → cores sit idle → no GPU speed-up.
- Few operations per byte → cores wait for data → bandwidth-bound.
- Much reuse of each byte → arithmetic dominates → compute-bound.
- Data starts in host RAM → pay for copies → small jobs can lose.
- Full GPU memory → ordinary allocation fails.
- Driver too old for the program's CUDA version → program may fail to run.

**Refuted**

- ~~A GPU is a faster CPU.~~ It is a different processor that suits particular work.
- ~~A full GPU spills into host RAM like swap.~~ An ordinary allocation fails.

**One-line test:** *Is the work independent, does it fit, is it worth the trip, and how many operations does each byte get?*
