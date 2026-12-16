## The Speed Gap and Locality

### Advance Organizer

Your pipelined processor assumed that the MEM stage finishes in one clock cycle. This unit removes that assumption.

A large main memory is far slower than a processor. Computers reduce the damage with a small fast memory, and it works only because of *patterns* in which addresses programs use. You will learn to see those patterns in an address trace.

**We need three earlier ideas first**, because every example below uses them:

| Prerequisite | One-sentence refresher | Why we need it |
| --- | --- | --- |
| State and trace tables | A trace table records the state before and after each step. | What the fast memory holds is state. |
| Time and clock rates | A 1 GHz clock has a period of 1 ns, and total time adds up the time of every counted event. | We will compare running times. |
| Loads | A load reads data memory at effective address = base + offset. | Each load adds one address to the trace. |

A **memory access** is one read or write of memory at some address. This unit uses reads only.

#### How bad is the gap?

Take these **model numbers**, chosen for easy arithmetic and not measured on any particular computer:

- One clock cycle takes 1 ns.
- One read from main memory takes 100 ns, which is 100 cycles.
- 25% of instructions are loads.

If every load goes to main memory, each one makes the pipeline wait 99 extra cycles. Ignoring other stalls and the time to fetch instructions:

$$
\text{CPI} = 1 + 0.25 \times 99 = 25.75
$$

A pipeline designed for a CPI near 1 now runs about 26 times slower than that.

---

> [!question] Entry Prediction  
> A **cache** is a small, fast memory between the processor and main memory that keeps copies of some data.
>
> Two loops each perform 8 reads of 4 bytes:
>
> - **Loop A** adds up 8 array elements stored one after another.
> - **Loop B** follows a chain: each location holds the address of the next, and the locations are scattered.
>
> Will a cache help A, B, both, or neither? Write down your choice and one reason.

> [!check]- Answer & Why  
> In this unit's model, A gets much faster (800 ns drops to 206 ns) and B does not improve at all (800 ns stays 800 ns). The number of reads is the same. What differs is *which addresses* are read. You will derive both figures below.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A desk and a distant library

You study at a small desk, and the library is across town.

- If you need the same book again, it is already on your desk.
- When you make the trip, you also grab the books shelved next to the one you wanted, because you will probably want them soon.
- If each book you need is in an unrelated place and you never reopen one, the desk saves you nothing.

The analogy breaks in one important place: you know books by title, while a cache knows data only by **address**.

#### Step 2: The memory hierarchy

A **memory hierarchy** is an arrangement of several memories, from small and fast near the processor to large and slow farther away.

| Level (nearest first) | Model size | Model time per access |
| --- | --- | --- |
| Registers | 32 values | within one 1 ns cycle |
| Cache | 64 KiB | 1 ns |
| Main memory | 16 GiB | 100 ns |
| Storage drive (keeps files with power off) | 1000 GiB | 100,000 ns |

Real sizes and times differ between machines. The pattern to keep is that moving down the table gives **more space, more delay, and lower cost per byte**.

> [!question] Checkpoint 1  
> Why not build all 16 GiB to be as fast as the cache? Give one reason using what you know about circuits.

> [!check]- Answer & Why  
> A bigger memory needs more selection logic (larger decoders and multiplexers) and longer wires, so its propagation delay grows. The fastest kinds of storage circuit also use more circuitry per bit, which makes a large amount of them bulky and expensive. The hierarchy is a compromise: a little fast memory and a lot of slow memory.

#### Step 3: What happens on a load

```mermaid
flowchart TD
    L["Load instruction produces address a"] --> Q{"Does the cache hold a copy of address a?"}
    Q -->|"Yes: hit"| H["Cache supplies the value in 1 ns"]
    Q -->|"No: miss"| M["Main memory is read, 100 ns in total"]
    M --> F["Hardware copies the data and its neighbors into the cache"]
    F --> V["Value reaches the register"]
    H --> V
```

A **hit** means the cache has the data. A **miss** means it does not, so main memory must be read.

**This unit's cache model:**

1. The cache starts empty.
2. A miss at address $a$ copies 16 bytes into the cache: addresses $a$ through $a+15$.
3. Nothing is thrown out during our short traces.

This model is simplified. The exact rule for which neighbors get copied comes next in the course.

#### Step 4: Marking a trace

Give each access one mark by looking only at **earlier** accesses:

| Mark | Meaning | Test |
| --- | --- | --- |
| **R** (reuse) | Same location again | This address appeared before. |
| **N** (neighbor) | Close to an earlier one | Not R, but fewer than 16 bytes from an earlier address. |
| **X** (new) | Unrelated so far | Neither R nor N. |

"Close" has no single universal distance. The 16-byte limit is this unit's working rule.

> [!question] Checkpoint 2  
> Mark this trace: 300, 304, 300, 900.

> [!check]- Answer & Why  
> **X, N, R, X.** 300 is the first access. 304 is 4 bytes from 300. The second 300 is an exact repeat. 900 is far from everything seen.

#### Worked Example A: the array sum

```python
total = 0
for i in range(8):
    total = total + a[i]
```

Assume `a` starts at address 2000, each element is 4 bytes, and `total` and `i` stay in registers. So only the array reads appear in the data trace.

**Step 1: find the addresses.** Element address = $2000 + i \times 4$.

**Step 2: mark each one, then ask whether the cache already holds it.**

| # | Address | Mark | Result | Why | Time (ns) |
| --- | --- | --- | --- | --- | --- |
| 1 | 2000 | X | miss | Cache is empty. Copies 2000–2015. | 100 |
| 2 | 2004 | N | hit | Inside 2000–2015 | 1 |
| 3 | 2008 | N | hit | Inside 2000–2015 | 1 |
| 4 | 2012 | N | hit | Inside 2000–2015 | 1 |
| 5 | 2016 | N | miss | Not copied yet. Copies 2016–2031. | 100 |
| 6 | 2020 | N | hit | Inside 2016–2031 | 1 |
| 7 | 2024 | N | hit | Inside 2016–2031 | 1 |
| 8 | 2028 | N | hit | Inside 2016–2031 | 1 |

**Step 3: add the time.** $2 \times 100 + 6 \times 1 = 206$ ns. Without a cache it would be $8 \times 100 = 800$ ns.

> [!question] Checkpoint 3  
> Access 5 is marked N but it misses. Is that a contradiction?

> [!check]- Answer & Why  
> No. The **mark** describes the program's pattern: 2016 is near 2012. The **hit or miss** also depends on the machine: one miss copied only 16 bytes, ending at 2015. A nearby address helps only if it was actually copied.

#### Worked Example B: the scattered chain

```python
p = 5000
for step in range(8):
    p = memory[p]   # read the address stored at p
```

Suppose the stored values lead through these locations:

| # | Address read | Value found (next address) | Mark | Result |
| --- | --- | --- | --- | --- |
| 1 | 5000 | 9200 | X | miss |
| 2 | 9200 | 1300 | X | miss |
| 3 | 1300 | 7700 | X | miss |
| 4 | 7700 | 3100 | X | miss |
| 5 | 3100 | 8400 | X | miss |
| 6 | 8400 | 2600 | X | miss |
| 7 | 2600 | 6800 | X | miss |
| 8 | 6800 | 0 | X | miss |

Total: $8 \times 100 = 800$ ns. Each miss does copy neighbors, but the program never asks for them.

#### Faded Example: a repeated factor

```python
for i in range(4):
    total = total + a[i] * scale
```

`a` starts at 3200 and `scale` is at 6000. Assume `scale` is read from memory on every pass, after `a[i]`.

> [!question] Complete rows 4 to 8 and the total time
>
| # | Address | Mark | Result |
| --- | --- | --- | --- |
| 1 | 3200 | X | miss |
| 2 | 6000 | X | miss |
| 3 | 3204 | N | hit |
| 4 | ? | ? | ? |
| 5 | ? | ? | ? |
| 6 | ? | ? | ? |
| 7 | ? | ? | ? |
| 8 | ? | ? | ? |

> [!check]- Answer & Why
>
| # | Address | Mark | Result |
| --- | --- | --- | --- |
| 4 | 6000 | R | hit |
| 5 | 3208 | N | hit |
| 6 | 6000 | R | hit |
| 7 | 3212 | N | hit |
| 8 | 6000 | R | hit |
>
> Total: $2 \times 100 + 6 \times 1 = 206$ ns. Rereading `scale` hits because its copy is still in the cache. Walking along `a` hits because the first miss copied the neighbors.

#### The abstract rule

You have now seen both patterns, so here are their names:

- **Temporal locality** (nearness in time): a location used now is likely to be used again soon. These are your **R** marks.
- **Spatial locality** (nearness in space): after a location is used, nearby addresses are likely to be used soon. These are your **N** marks.

**Locality** is the general name for both. It is a tendency of many programs, not a guarantee.

**Invariant for this model:** a hit can happen only on an access marked R or N. An R access always hits, because nothing is thrown out. An N access hits only if an earlier miss copied it.

---

### First-Principles Mechanism & Misconceptions

#### Why a cache works

The hardware cannot know the future. It makes two bets based on the past:

| Hardware action | Bet | Pays off when the trace has |
| --- | --- | --- |
| Keep a copy of fetched data | "You will want this again." | temporal locality |
| Copy the neighbors too | "You will want what is beside it." | spatial locality |

#### Boundary conditions

- **No reuse and no adjacency:** the cache gains almost nothing. On real hardware, checking the cache before going to main memory also costs some time.
- **Reuse that comes too late:** a cache is small and cannot keep everything. Our "nothing is thrown out" assumption is reasonable only for tiny traces.
- **Pattern versus machine:** R and N marks describe opportunities. Actual hits depend on how the cache is built.

#### Misconception 1: "A cache stores whole variables or files by name"

Suppose memory holds these 4-byte items:

| Address | 2000 | 2004 | 2008 | 2012 |
| --- | --- | --- | --- | --- |
| Name in the source code | `a[0]` | `a[1]` | `count` | `flag` |

> [!question] Predict  
> The cache is empty. The program reads `a[0]`, then reads `count`. Does the second read hit?

> [!check]- Answer & Why  
> **Refute:** it hits, although `count` is a different variable and is not part of the array. The miss at 2000 copied addresses 2000–2015.
>
> **Repair:** the cache works with **addresses and bytes**. It does not know variable names, where an array ends, or which file data came from. It may hold only part of a large array, along with unrelated neighbors.

#### Misconception 2: "A program must load data into the cache itself"

> [!question] Predict  
> Look at Worked Example A. Which line of code puts the array into the cache?

> [!check]- Answer & Why  
> **Refute:** no line does. The loop only asks to read `a[i]`.
>
> **Repair:** the load instruction is the same for a hit and a miss. Cache **hardware** checks for the data, fetches it on a miss, and keeps the copy automatically. Some processors offer optional hint instructions that request data early, but programs do not need them for the cache to work. A program influences the cache through *which addresses it reads, and in what order*.

---

### Contrasting Cases

| Case | Address trace | Marks | Locality | Time with cache | Time without |
| --- | --- | --- | --- | --- | --- |
| Same value reread | 400, 400, 400, 400 | X R R R | temporal | 103 ns | 400 ns |
| Array walk | 2000, 2004, 2008, 2012 | X N N N | spatial | 103 ns | 400 ns |
| Chain with locations side by side | 4000, 4004, 4008, 4012 | X N N N | spatial | 103 ns | 400 ns |
| **Non-example:** scattered chain | 5000, 9200, 1300, 7700 | X X X X | neither | 400 ns | 400 ns |

Compare the last two rows. The code that follows the chain can be identical, yet the result differs. **Locality belongs to the address trace**, not to the look of the code or the name of the data structure.

---

### Exit Check (Unassisted Production)

Answer each one before opening it.

> [!question] 1. Mechanism recall  
> The array sum never reads an address twice. Why does the cache still help?

> [!check]- Answer & Why  
> A miss copies the requested data **and its neighbors**. Later elements sit at those neighboring addresses, so they are already in the cache. This is spatial locality, and it can pay off on the first pass.

> [!question] 2. Discrimination  
> Mark each trace and name its locality: temporal, spatial, both, or neither.
>
> - P: 100, 900, 100, 900
> - Q: 800, 804, 800, 804
> - R: 100, 900, 1700, 2500

> [!check]- Answer & Why
>
> - **P:** X X R R, **temporal** only. The jumps are large, but the same locations come back.
> - **Q:** X N R R, **both**. 804 is beside 800, and both are then reused.
> - **R:** X X X X, **neither**. A regular pattern is not enough: these addresses are evenly spaced but far apart.

> [!question] 3. Novel transfer: instruction fetch  
> Instruction fetches are memory accesses too. A loop has four 4-byte instructions at 640, 644, 648, and 652, and runs 3 times. Apply this unit's model to the fetches. What are the marks, the number of misses, and the total time?

> [!check]- Answer & Why  
> The trace has 12 fetches. The first pass is X N N N, and the next two passes are all R. Only the fetch at 640 misses, because it copies 640–655.
>
> Time: $1 \times 100 + 11 \times 1 = 111$ ns, compared with 1200 ns without a cache. Running instructions in order (PC + 4) gives spatial locality, and looping gives temporal locality.

> [!question] 4. Produce your own  
> Write one 6-read trace with temporal but no spatial locality, and another with spatial but no temporal locality.

> [!check]- Answer & Why  
> Sample answers:
>
> - Temporal only: 100, 500, 900, 100, 500, 900
> - Spatial only: 800, 804, 808, 812, 816, 820
>
> Check the first: it has repeats, and all *different* addresses are at least 16 bytes apart. Check the second: it has no repeats, and each address after the first is fewer than 16 bytes from an earlier one.

> [!question] 5. Spiral link: trace the state  
> Starting with an empty cache, read 2000, 2008, 2112, 2004. Build a table showing the cache contents before and after each read, plus hit or miss. Then find the total time.

> [!check]- Answer & Why
>
| Read | Cache before | Result | Cache after |
| --- | --- | --- | --- |
| 2000 | empty | miss | 2000–2015 |
| 2008 | 2000–2015 | hit | 2000–2015 |
| 2112 | 2000–2015 | miss | 2000–2015, 2112–2127 |
| 2004 | 2000–2015, 2112–2127 | hit | 2000–2015, 2112–2127 |
>
> Total: $2 \times 100 + 2 \times 1 = 202$ ns. A miss changes the state. In this model, a hit leaves the contents unchanged. The last read hits because the far read in between did not remove the earlier copy.

**Ready to move on** when you can mark a new trace, say whether caching helps, and explain why without looking back.

---

### Retention Anchors

**Primitives**

- **Memory hierarchy:** small and fast near the processor, large and slow farther away.
- **Cache:** a small fast memory that hardware fills automatically. Found is a hit, not found is a miss.
- **Temporal locality:** the same location again soon.
- **Spatial locality:** a nearby location soon.

**Causal edges**

- Large speed gap → loads that go to main memory stall the pipeline.
- Keeping copies → rewards reuse.
- Copying neighbors → rewards adjacent accesses.
- Neither reuse nor adjacency → almost no gain.

**Refuted misconceptions**

- A cache does **not** store variables or files by name. It holds copies of bytes identified by address.
- A program does **not** have to load the cache itself. Hardware does it during ordinary memory accesses.

**Your learning arc:** speed gap → memory hierarchy → marking a trace → two kinds of locality → predicting whether a cache helps.
