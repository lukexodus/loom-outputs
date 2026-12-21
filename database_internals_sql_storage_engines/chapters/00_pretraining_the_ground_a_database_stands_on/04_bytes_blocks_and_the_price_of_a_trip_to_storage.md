## Bytes, Blocks and the Price of a Trip to Storage

### Advance Organizer

**Where this sits.** This is ground-level preparation. Later you will ask why one database query takes 5 milliseconds and another takes 5 seconds, and much of the answer comes from how much data had to be fetched, and how.

**What you need.** Whole-number arithmetic, fractions and percentages: for example, 8,192 ÷ 200 is 40 with 192 left over, and 250 out of 2,500 is 10%.

**Problem solved.** By the end you can count the chunks needed to hold or fetch some data, and estimate the time on three kinds of hardware.

Three words come first:

- **Memory** (RAM) is the computer's fast working area. A program computes on data that is in memory.
- **Storage** is the device that keeps data when the power is off.
- A **spinning disk** (HDD) stores data on rotating platters. A **solid-state drive** (SSD) stores it on chips with no moving parts.

> [!question] Entry Prediction  
> A file on a spinning disk is divided into 2,500 chunks of 8,192 bytes each.
>
> 1. Your program asks for **one byte**. How many bytes does the disk send to memory?
> 2. Which is faster: fetching **100 chunks scattered** around the file, or reading **all 2,500** from start to end?
>
> Write down both answers and a reason for each.

> [!check]- Answer & Why
>
> 1. **8,192 bytes.** Storage hands over data only in whole chunks.
> 2. **Reading all 2,500**, by about 8 times on a typical spinning disk. Each scattered fetch makes the disk travel to a new place, and that travel costs far more than the reading itself. The worked example below shows the numbers.

### Concrete-to-Abstract Model

#### Bytes, offsets and units

A **byte** is the basic unit of data, big enough for one plain English letter. A file is a long numbered row of bytes.

A byte's **offset** is the number of bytes that come before it. The first byte is at offset 0, so offset 20,000 is the 20,001st byte.

Sizes are counted in groups of 1,024:

| Unit | Meaning | Bytes |
| --- | --- | --- |
| 1 KiB (kibibyte) | 1,024 bytes | 1,024 |
| 1 MiB (mebibyte) | 1,024 KiB | 1,048,576 |
| 1 GiB (gibibyte) | 1,024 MiB | 1,073,741,824 |

The similar-looking KB, MB and GB officially count in thousands (1 KB = 1,000 bytes), although people often use them loosely.

#### Storage moves blocks

A **block** is a fixed-size chunk of a file, and it is the smallest amount we move between storage and memory. This unit uses 8 KiB (8,192 bytes), the default block size of the PostgreSQL database. Other systems may use other sizes, such as 4 KiB.

Blocks are numbered from 0. To find the block holding a given offset, divide by the block size:

- the **whole-number result** is the block number;
- the **remainder** is the position inside that block.

For offset 20,000: 20,000 ÷ 8,192 = **2**, remainder **3,616**. To give you that one byte, the computer moves all of block 2 into memory and then picks out position 3,616.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 200" role="img" style="max-width:100%;height:auto" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>A file as a row of 8 KiB blocks (svg_diagram)</title>  
<text x="20" y="20">A file as a row of 8 KiB blocks (svg_diagram), not to scale</text>  
<rect x="20" y="70" width="200" height="50" fill="none" stroke="currentColor" />  
<rect x="220" y="70" width="200" height="50" fill="none" stroke="currentColor" />  
<rect x="420" y="70" width="200" height="50" fill="none" stroke="currentColor" />  
<rect x="190" y="80" width="60" height="30" fill="`#e8a33d`" fill-opacity="0.7" stroke="`#e8a33d`" />  
<line x1="508" y1="65" x2="508" y2="120" stroke="`#d9534f`" stroke-width="3" />  
<text x="220" y="55" text-anchor="middle">200-byte item: bytes 8100–8299</text>  
<text x="508" y="55" text-anchor="middle">1 byte: offset 20000</text>  
<text x="100" y="100" text-anchor="middle">block 0</text>  
<text x="320" y="100" text-anchor="middle">block 1</text>  
<text x="565" y="100" text-anchor="middle">block 2</text>  
<text x="20" y="140">0</text>  
<text x="220" y="140" text-anchor="middle">8192</text>  
<text x="420" y="140" text-anchor="middle">16384</text>  
<text x="620" y="140" text-anchor="end">24576</text>  
<text x="20" y="170">The 200-byte item crosses a boundary, so 2 blocks must move.</text>  
<text x="20" y="190">The single byte lies in block 2, so 1 whole block must move.</text>  
</svg>

Notice that the 200-byte item costs **two** blocks, while a full 8,192 bytes lined up exactly with one block would cost only one. Position matters as well as size.

#### Sequential and random access

- **Sequential** access: each block you fetch is the one right after the previous block.
- **Random** access: the next block is somewhere else. Here "random" means *jumping around*, even if you chose the places deliberately.

On a spinning disk, a jump means moving a mechanical arm and then waiting for the platter to turn. At 7,200 turns per minute, one turn takes 60,000 ÷ 7,200 ≈ 8.3 milliseconds, and the average wait is half a turn. Add the arm movement and you get roughly 10 milliseconds.

An SSD has no arm or platter, but every separate request still has a fixed setup cost. In a long sequential run, blocks can be requested in large groups that share that cost, and the drive can work several of its chips at once.

Times below use **µs** (microsecond, one millionth of a second) and **ms** (millisecond, one thousandth of a second, or 1,000 µs). These are rounded teaching figures for one 8 KiB block, with one request at a time. Real devices can differ from them several-fold.

| Where the block is | Random | Sequential | Random ÷ sequential |
| --- | --- | --- | --- |
| Memory | about 1 µs | about 1 µs | about 1 (simplified) |
| SSD | 100 µs | 10 µs | 10 |
| Spinning disk | 10,000 µs (10 ms) | 50 µs | 200 |

#### The general rule

```mermaid
flowchart TD
    A["Which bytes do I want?"] --> B["Which blocks contain them? Count k"]
    B --> C{"Already in memory?"}
    C -->|yes| D["time = k x memory cost"]
    C -->|no| E{"Blocks next to each other?"}
    E -->|yes| F["time = 1 random + (k - 1) sequential"]
    E -->|no| G["time = k x random"]
```

**The invariant** (the thing that stays true): cost depends on **how many blocks move and how they are reached**, not on how many bytes you wanted.

For a long run, the one initial jump hardly matters, so time ≈ k × sequential cost.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: 100,000 order records

A **record** is one tuple (its named attributes, such as customer and price) written out as bytes. Suppose there are 100,000 records of 200 bytes each. A record is not allowed to cross a block boundary, a rule PostgreSQL also follows for its stored rows. We ignore the bookkeeping bytes that real databases add to each block.

**Step 1: records per block.** 8,192 ÷ 200 = 40, with 192 bytes left over. We **round down**, because a partial record does not fit.

**Step 2: blocks in the file.** 100,000 ÷ 40 = 2,500 blocks. If this had not divided evenly, we would **round up**, because leftover records still need a block. The size is 2,500 × 8 KiB = 20,000 KiB ≈ 19.5 MiB.

**Step 3: find record number 1,234** (counting from 0).

- 1,234 ÷ 40 = 30, remainder 34, so it is record 34 inside block 30.
- Its offset is 30 × 8,192 + 34 × 200 = **252,560**.

We count whole blocks first because each block ends with 192 unused bytes. Simply computing 1,234 × 200 would ignore those gaps.

**Step 4: compare two ways to get 100 wanted records**, each in a different block, at known positions.

| Method | Blocks moved | SSD | Spinning disk |
| --- | --- | --- | --- |
| Jump to each one | 100 random | 100 × 100 µs = **10 ms** | 100 × 10 ms = **1,000 ms** |
| Read the whole file | 2,500 sequential | 2,500 × 10 µs = **25 ms** | 2,500 × 50 µs = **125 ms** |

The better method **depends on the device**. The SSD should jump. The spinning disk should read everything, even though that moves 25 times as many blocks.

**Step 5: find the break-even point.** Let k be the number of scattered blocks at which both methods cost the same, so k × random = 2,500 × sequential. Rearranged: k = 2,500 × sequential ÷ random.

- SSD: 2,500 × 10 ÷ 100 = **250 blocks**, or 10% of the file.
- Spinning disk: 2,500 × 50 ÷ 10,000 = **12.5 blocks**, or 0.5% of the file.

#### Faded example: your turn

> [!question] Complete steps 2 to 4  
> There are 50,000 records of 300 bytes. Blocks are 8 KiB, records do not cross blocks, and you want 40 records in 40 different blocks.
>
> 1. Records per block: 8,192 ÷ 300 → **27** (rounded down). *(done for you)*
> 2. Blocks in the file: 50,000 ÷ 27 → ______
> 3. Jump method: SSD ______, spinning disk ______
> 4. Whole-file method: SSD ______, spinning disk ______. Which method wins on each?

> [!check]- Answer & Why  
> 2. 50,000 ÷ 27 ≈ 1,851.9, so **1,852 blocks**. Rounding down would leave the last 23 records with nowhere to go.  
> 3. SSD: 40 × 100 µs = **4 ms**. Spinning disk: 40 × 10 ms = **400 ms**.  
> 4. SSD: 1,852 × 10 µs ≈ **18.5 ms**. Spinning disk: 1,852 × 50 µs ≈ **93 ms**.
>
> The **SSD jumps** (4 < 18.5) and the **spinning disk reads everything** (93 < 400). Both methods find the same records. Only the cost of reaching the blocks differs.

#### Misconception 1: "Reading one byte moves one byte"

This feels true because your program receives exactly one byte. Underneath, a whole block moved.

Take 1,000 wanted bytes that are not already in memory:

| Layout | Blocks moved | Bytes moved | SSD time |
| --- | --- | --- | --- |
| All next to each other, inside one block | 1 | 8,192 | 0.1 ms |
| Each in a different block | 1,000 | 8,192,000 (about 7.8 MiB) | 100 ms |

You wanted the same 1,000 bytes both times. **Keeping data that is used together in the same block** made one case 1,000 times cheaper.

#### Misconception 2: "An SSD makes storage as fast as memory"

An SSD is far faster than a spinning disk, but a random block still takes about 100 times as long as one from memory. If a memory fetch took **1 second**, then at the same scale:

- an SSD random fetch would take **100 seconds**;
- a spinning-disk random fetch would take 10,000 seconds, about **2 hours 47 minutes**.

#### Where the model applies and where it breaks

- **Smaller gap on SSDs.** Random versus sequential is 10 times here, compared with 200 times on the spinning disk. It is smaller, but it has not vanished.
- **Many requests at once.** An SSD can serve many random requests simultaneously, which raises total throughput (blocks per second) well above what one-at-a-time figures suggest.
- **Data already in memory.** No trip to storage is needed, so use the memory row of the table.
- **Short runs.** For a handful of blocks, include the initial random jump.
- **Reads only.** These estimates are for fetching. Writing has its own costs.
- **Items allowed to cross blocks.** If data is packed with no gaps, blocks needed = total bytes ÷ block size, rounded up.

### Exit Check (Production & Transfer)

Answer all three without looking back.

> [!question] 1. Explain the cause  
> Why can fetching 1 byte from storage cost the same as fetching 8,192 bytes? When would fetching just 2 bytes cost two block transfers?

> [!check]- Answer & Why  
> Storage moves whole blocks, so 1 byte and all 8,192 bytes of one block both need exactly one transfer. Two bytes cost two transfers when they lie in **different blocks**, for example at offsets 8,191 and 8,192. They are neighbors, but a boundary separates them.

> [!question] 2. New situation: sensor readings  
> A file holds 1,000,000 readings of 64 bytes each, in 8 KiB blocks. Nothing is in memory yet.
>
> - (a) How many blocks and roughly how many MiB does the file take?
> - (b) You want 500 readings stored **one after another**. What are the most blocks this can touch, and how long does that take on each device?
> - (c) You want 500 readings in **500 different blocks**. On each device, should you jump to them or read the whole file?

> [!check]- Answer & Why  
> **(a)** 8,192 ÷ 64 = 128 readings per block. 1,000,000 ÷ 128 = 7,812.5, rounded up to **7,813 blocks**. That is 7,813 × 8 = 62,504 KiB ≈ **61 MiB**.
>
> **(b)** 500 readings fill almost 4 blocks, but if the run starts near the end of a block it spills into a **fifth**. The cost is 1 random plus 4 sequential:
>
> - SSD: 100 + 4 × 10 = **140 µs**
> - Spinning disk: 10 ms + 4 × 0.05 ms = **10.2 ms**
>
> The initial jump is most of the cost, so it cannot be ignored here.
>
> **(c)**
>
| Device | Jump to 500 | Read all 7,813 | Choose |
| --- | --- | --- | --- |
| SSD | 500 × 100 µs = 50 ms | about 78 ms | jump |
| Spinning disk | 500 × 10 ms = 5,000 ms | about 391 ms | read all |

> [!question] 3. Judge a claim  
> A teammate says: "We use SSDs now, so it does not matter where records we read together are stored." Use your numbers from question 2 to reply.

> [!check]- Answer & Why  
> The claim is false. On an SSD, 500 neighboring readings took about **140 µs**, while 500 scattered ones took **50 ms**, roughly 350 times longer. There are two causes: scattered data needs about **100 times as many blocks** (500 instead of 5), and each of those blocks is reached at the **more expensive random rate**. An SSD shrinks the second effect but does nothing about the first.

### Retention Anchors

**Core primitives**

- Offset = number of bytes before a position, starting at 0.
- 1 KiB = 1,024 bytes; 1 MiB = 1,024 KiB.
- Block number = offset ÷ block size; the remainder is the position inside the block.

**Causal links**

- Storage moves whole blocks → one byte costs at least one block.
- Data used together sits together → fewer blocks → less time.
- Jumping costs more than continuing → reading extra blocks in order can beat fetching a few scattered ones.

**Procedure**

1. Count the items per block (round down if items cannot cross blocks).
2. Count the blocks needed (round up).
3. Decide whether they are in memory, sequential or random.
4. Multiply by the cost for that device.

**Boundaries**

- The device figures are rough, one-request-at-a-time read estimates.
- SSDs narrow the random/sequential gap without removing it, and remain much slower than memory.

**Next:** so far we have only fetched data. The next unit follows what happens when a program **writes** it, and what a crash can erase.
