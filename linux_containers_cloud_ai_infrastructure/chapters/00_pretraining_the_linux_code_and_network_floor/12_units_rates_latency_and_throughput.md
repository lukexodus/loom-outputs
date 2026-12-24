## Units, Rates, Latency, and Throughput

### Advance Organizer

**Where you are:** Chapter 0, unit 12. You are building the measurement floor for later work on sizing memory, moving large files, and judging whether a server is fast enough.

**Prerequisite refreshers:**

- A *ratio* compares two quantities, and a *percentage* is a ratio out of 100.
- *Rearranging an equation* means doing the same operation to both sides until the unknown is alone.

**The problem this solves:** "It's 16 gigs" and "the connection is fast" are too vague to act on. By the end you can say how many bytes something is, how long it will take to move, and what kind of "fast" you mean.

**Two words first:**

- A **bit** (`b`) is a single 0 or 1.
- A **byte** (`B`) is 8 bits, and is the usual unit for files and memory.

The capital matters: `Mb` is megabits, and `MB` is megabytes, which is 8 times larger.

> [!question] Entry Prediction  
> Commit to both answers before opening the key.
>
> 1. A file holds exactly 1,000,000,000 bytes. When Linux lists it in "human-readable" form with `ls -lh`, do you expect `1.0G` or something else?
> 2. Link A moves 10 MB each second and has a 5 ms start-up delay. Link B moves 100 MB each second and has a 600 ms start-up delay. (1 ms is one thousandth of a second.) Which link delivers a 10 kB message first?

> [!check]- Answer & Why
>
> 1. It shows **`954M`**. `ls -h` counts in groups of 1,024, not 1,000, so the same bytes produce a smaller-looking number.
> 2. **Link A**, by a wide margin: about 6 ms against about 600 ms. A tiny message spends almost all its time on the start-up delay, so B's higher capacity barely helps.

### Concrete-to-Abstract Model

#### Concrete 1: one file, two sizes

Run this in your lab VM. `truncate -s` sets a file to an exact size without writing real data into it.

```bash
truncate -s 1000000000 sample.bin
ls -l sample.bin          # size column: 1000000000
ls -lh sample.bin         # size column: 954M
ls -l --si sample.bin     # size column: 1.0G
rm sample.bin
```

The file never changed. Only the **size of the counting group** changed.

- **Decimal units** count in powers of 1,000: kB, MB, GB, TB.
- **Binary units** count in powers of 1,024: KiB, MiB, GiB, TiB. The `i` means binary.

| Decimal | Bytes | Binary | Bytes | Binary unit is larger by |
| --- | --- | --- | --- | --- |
| 1 kB | 1,000 | 1 KiB | 1,024 | 2.4% |
| 1 MB | 1,000,000 | 1 MiB | 1,048,576 | about 4.9% |
| 1 GB | 1,000,000,000 | 1 GiB | 1,073,741,824 | about 7.4% |
| 1 TB | 1,000,000,000,000 | 1 TiB | 1,099,511,627,776 | about 10% |

**The safe method:** convert everything to plain bytes first, then convert to whatever unit you want.

$$
10^9\ \text{B} \times \frac{1\ \text{MiB}}{1{,}048{,}576\ \text{B}} \approx 953.7\ \text{MiB}
$$

The `B` on top cancels the `B` underneath, leaving MiB. If the units do not cancel, you have set up the fraction upside down. (`ls` rounds up, giving 954.)

#### Concrete 2: watching a rate

A **rate** is an amount divided by the time it took. **Throughput** is the rate at which work actually gets completed, such as bytes moved per second or requests finished per second.

This command copies data from `/dev/zero` (an endless supply of zero bytes) into `/dev/null` (which discards everything):

```bash
dd if=/dev/zero of=/dev/null bs=1M count=1000
```

The last line of output looks like this (your time and rate will differ):

```plaintext
1048576000 bytes (1.0 GB, 1000 MiB) copied, 0.0891 s, 11.8 GB/s
```

Check the tool's arithmetic: $1{,}048{,}576{,}000\ \text{B} \div 0.0891\ \text{s} \approx 11.8 \times 10^9\ \text{B/s}$. Here `bs=1M` means blocks of 1 MiB, and this measures copying inside the machine, not disk or network speed.

#### Concrete 3: waiting, then flowing

**Latency** is the time one item takes from a named starting point to a named finishing point. Always say which two points you mean: "until the first byte arrives" and "until the last byte arrives" are different latencies.

For a transfer, picture a fixed wait followed by a steady flow:

```mermaid
sequenceDiagram
    participant A as Sender
    participant B as Receiver
    Note over A: time 0, transfer is requested
    A->>B: first byte, after start-up delay d
    Note over B: time d, first byte has arrived
    A->>B: rest of the S bytes, flowing at rate r
    Note over B: time d + S/r, last byte has arrived
```

#### The invariant

An **invariant** is a relationship that stays true while the numbers change. Here it is:

$$
\text{amount} = \text{rate} \times \text{time}
$$

One equation gives you all three questions:

| Unknown | Rearranged form |
| --- | --- |
| Amount $S$ | $S = r \times t$ |
| Rate $r$ | $r = S / t$ |
| Time $t$ | $t = S / r$ |

When there is also a start-up delay $d$, the total completion time is:

$$
T = d + \frac{S}{r}
$$

```mermaid
flowchart LR
    A["Given values with mixed units"] --> B["Convert to bytes and seconds"]
    B --> C["Solve amount = rate x time for the unknown"]
    C --> D["Add start-up delay if asking for completion time"]
    D --> E["Convert to the requested unit and sanity-check"]
```

### Worked -> Faded Practice + Misconception Repair

#### Worked example: solve for time

**Task:** Download an 8 GiB model file (a large file of numbers that an AI program uses) over a 1 Gb/s link. The start-up delay is 20 ms. Assume the full link rate is achieved.

**Step 1: convert the size to bytes.** *Why:* the file uses a binary unit and the link uses a decimal one, so they need common ground.

$$
S = 8 \times 1{,}073{,}741{,}824 = 8{,}589{,}934{,}592\ \text{B}
$$

**Step 2: convert the link rate to bytes per second.** *Why:* the link is quoted in **bits**, the file in **bytes**.

$$
r = \frac{1{,}000{,}000{,}000\ \text{b/s}}{8\ \text{b/B}} = 125{,}000{,}000\ \text{B/s}
$$

**Step 3: divide amount by rate.** *Why:* we want time, so $t = S/r$.

$$
\frac{S}{r} = \frac{8{,}589{,}934{,}592}{125{,}000{,}000} \approx 68.72\ \text{s}
$$

**Step 4: add the delay.** *Why:* no byte arrives during it.

$$
T = 0.020 + 68.72 = 68.74\ \text{s}
$$

**Sanity check:** dividing "8" by "1" suggests 8 seconds, but that mixes up bytes and bits. The answer should be a bit more than 8 times as long, and it is.

#### Faded practice 1: solve for rate

> [!question] Complete steps 2 to 4  
> A 45 GB copy over a 1 Gb/s link took 8 minutes. What was the average throughput, and what percentage of the link did it use?
>
> - Step 1 (done for you): $S = 45{,}000{,}000{,}000$ B and $t = 480$ s.
> - Step 2: find the throughput in MB/s.
> - Step 3: convert it to Mb/s.
> - Step 4: compare it with the link.

> [!check]- Answer & Why
>
> - Step 2: $45{,}000{,}000{,}000 / 480 = 93{,}750{,}000$ B/s, which is **93.75 MB/s**. You want rate, so divide amount by time.
> - Step 3: $93.75 \times 8 =$ **750 Mb/s**. Each byte is 8 bits, so the number of bits is larger.
> - Step 4: $750 / 1000 =$ **75%**. A percentage only makes sense when both numbers share a unit, and 1 Gb/s is 1,000 Mb/s.

#### Faded practice 2: solve for amount

> [!question] You choose the steps  
> A disk copy sustains 200 MB/s for 30 minutes. How many GiB does it copy?

> [!check]- Answer & Why
>
> - Time in seconds: $30 \times 60 = 1{,}800$ s, because the rate is per second.
> - Amount: $200{,}000{,}000 \times 1{,}800 = 360{,}000{,}000{,}000$ B, using $S = r \times t$.
> - Unit: $360{,}000{,}000{,}000 / 1{,}073{,}741{,}824 \approx$ **335.3 GiB**.
>
> Writing "360 GiB" would overstate the amount, because 360 GB and 360 GiB are different sizes.

#### Misconception repair 1: "GB and GiB are the same size"

**False.** 1 GiB is about 7.4% larger than 1 GB. On a 64 GiB machine, the difference from 64 GB is about 4.7 billion bytes, enough to change whether a large program fits.

**Why the confusion persists:** labels are used inconsistently.

- Network rates and disk packaging normally use decimal units.
- Memory is often labeled "GB" when binary GiB is meant.
- `ls -lh` prints `G` for binary units.
- Linux's `/proc/meminfo` prints `kB` but means 1,024 bytes.

So when a label matters, find out what the tool or vendor means by it. An exact byte count removes the doubt.

#### Misconception repair 2: "Higher throughput implies lower latency"

**False.** Apply $T = d + S/r$ to the two links from your prediction:

| Transfer | Link A (5 ms, 10 MB/s) | Link B (600 ms, 100 MB/s) | Finishes first |
| --- | --- | --- | --- |
| 10 kB message | 5 + 1 = **6 ms** | 600 + 0.1 = **600.1 ms** | A |
| 1 GB file | 0.005 + 100 = **100.005 s** | 0.6 + 10 = **10.6 s** | B |

- For **small** transfers, the delay $d$ dominates.
- For **large** transfers, the flow time $S/r$ dominates.

You can even find the size where they tie, by setting the two times equal and solving for $S$:

$$
0.005 + \frac{S}{10{,}000{,}000} = 0.6 + \frac{S}{100{,}000{,}000} \quad\Rightarrow\quad S \approx 6.6\ \text{MB}
$$

Below about 6.6 MB, A wins. Above it, B wins.

#### Boundary conditions: when the simple model breaks

- **The rate is not steady.** A new TCP connection usually starts below full speed and ramps up, and other traffic can share the link. $d + S/r$ is then an estimate, often an optimistic one.
- **Advertised capacity is not throughput.** **Bandwidth** here means the most a link can carry. Achieved throughput is usually lower, partly because extra addressing and control data travels with your bytes.
- **The slowest stage sets the limit.** If a disk supplies 50 MB/s to a network that can carry 125 MB/s, a copy that reads as it sends cannot exceed 50 MB/s.
- **Throughput is not always 1 divided by latency.** If 4 CPU cores each work on one request taking 200 ms, and there is always more work waiting, they finish 20 requests per second, not 5. Work that overlaps in time raises throughput without shortening any one request.

### Exit Check (Production & Transfer)

Answer all three without looking back, showing your units.

> [!question] 1. Explain the cause  
> A link is upgraded from 100 Mb/s to 1 Gb/s. Its start-up delay stays at 20 ms. A teammate says every 5 kB request will now finish 10 times faster. Are they right? Explain using numbers.

> [!check]- Answer & Why  
> **No.**
>
> - Old: 100 Mb/s is 12,500,000 B/s, so $20\ \text{ms} + 0.4\ \text{ms} = 20.4$ ms.
> - New: 1 Gb/s is 125,000,000 B/s, so $20\ \text{ms} + 0.04\ \text{ms} = 20.04$ ms.
>
> The improvement is less than 2%. The upgrade shrinks only $S/r$, which was already tiny. The 20 ms delay, which makes up most of the latency, did not change.

> [!question] 2. Will it fit, and how long to load?  
> A machine has 64 GiB of memory free. A program needs to hold a 65 GB model file plus 2 GiB of working space. The disk reads at 2 GB/s, and its start-up delay is negligible. Does it fit, and how long does reading the file take?

> [!check]- Answer & Why
>
> - File size: $65{,}000{,}000{,}000 / 1{,}073{,}741{,}824 \approx 60.54$ GiB.
> - Total need: $60.54 + 2 = 62.54$ GiB, so **it fits**, with about 1.46 GiB spare.
> - Read time: $65\ \text{GB} / 2\ \text{GB/s} =$ **32.5 s**.
>
> Adding "65 + 2 = 67" mixes two different units and would wrongly reject the machine. For the read time, both size and rate are already decimal, so no conversion is needed.

> [!question] 3. Apply it somewhere new  
> A server can process one request in 50 ms. Alternatively, it can process a **batch** (a group handled together) of 8 requests in 160 ms, and all 8 answers come out at the end.
>
> (a) Find the throughput of each mode, assuming work is always waiting.  
> (b) Which mode finishes an overnight job of 90,000 requests sooner, and by how much?  
> (c) Each live user must get an answer within 100 ms. Which mode can meet this?

> [!check]- Answer & Why
>
> - (a) One at a time: $1 / 0.050 =$ **20 requests/s**. Batched: $8 / 0.160 =$ **50 requests/s**.
> - (b) One at a time: $90{,}000 / 20 = 4{,}500$ s, or 75 minutes. Batched: $90{,}000 / 50 = 1{,}800$ s, or 30 minutes. **Batching saves 45 minutes.**
> - (c) **Only one-at-a-time can**, provided requests do not have to queue. A batched request takes at least 160 ms, plus any time spent waiting for the group to fill.
>
> Batching raised throughput by a factor of 2.5 and also made latency worse. Which mode is "faster" depends on whether you care about finishing the whole job or answering one person.

### Retention Anchors

**Core primitives**

- 1 byte = 8 bits.
- kB, MB, and GB count by 1,000. KiB, MiB, and GiB count by 1,024.
- Throughput is completed work per unit time.
- Latency is elapsed time for one item between two named points.

**Causal edges**

- Amount = rate × time.
- Completion time = start-up delay + amount / rate.
- Small transfer: the delay tends to dominate. Large transfer: the throughput tends to dominate.
- Overlapping or batching work can raise throughput without lowering latency.

**Boundary conditions**

- Ambiguous labels: check what the tool means, or use exact bytes.
- Real transfers: rates vary, and the slowest stage limits the whole path.
- A calculated time is an estimate, so measure when the answer matters.
