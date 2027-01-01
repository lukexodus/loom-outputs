## Chapter 4 Synthesis: Splitting the Chip: Chiplets and Advanced Packaging

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Product brief: the musts"] --> B{"Can one die be printed and yield well?"}
    B -->|"Yes"| C["Single die stays a candidate"]
    B -->|"No, or costly"| D["Split into chiplets"]
    D --> E["Smaller dies, tested before joining: less wasted silicon"]
    D --> F["Extra link circuits and more joins"]
    D --> G{"How to arrange the dies?"}
    G -->|"2.5D: beside"| H["Interposer or substrate links"]
    G -->|"3D: on top"| I["Shortest, densest links"]
    H --> J["Bytes moved and distance set speed and link power"]
    I --> J
    I --> K["More watts through one area: hotter dies"]
    J --> K
    F --> L["Package yield = q times j, to the power n"]
    E --> M["Cost per working package"]
    L --> M
    M --> N["Add share of one-time cost; reuse lowers it"]
    L --> O["Shipments = scarcest input times package yield"]
    C --> P["Check musts first, then compare"]
    J --> P
    K --> P
    N --> P
    O --> P
    P --> Q["Verdict: choice, numbers, what would reverse it"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Think of A when | Think of B when | Common mistake |
| --- | --- | --- | --- |
| **A:** Single die / **B:** Chiplets | The die is small or already yields well | The die is too big to print, yields poorly, or can be reused | Assuming chiplets are always cheaper |
| **A:** 2.5D (beside) / **B:** 3D (on top) | Heat is high and ordinary interposer links are enough | Very dense, short links are needed and heat can escape | Calling 3D "better" without checking which die is hot |
| **A:** Substrate / **B:** Interposer | Coarser wiring is enough | Dies need finer wiring between them | Treating them as the same layer |
| **A:** Latency / **B:** Bandwidth | Small requests wait on each other | Large amounts of data stream through | Expecting more bandwidth to fix a waiting chain |
| **A:** Energy per bit / **B:** Link power | Comparing how costly two paths are | Finding the watts that must be cooled | Forgetting to multiply by bits per second |
| **A:** Die yield / **B:** Package yield | Asking how many dies come out good | Asking how many assembled products work | Counting die gains and ignoring join losses |
| **A:** Cost per unit / **B:** One-time cost | The cost repeats on every attempt | Design and setup are paid once | Comparing die prices only |
| **A:** Musts / **B:** Score | An option can be rejected outright | Ranking the options that survived | Letting a high score excuse a failed must |

### Interleaved Practice Set

The numbers below are made-up teaching values.

> [!question] 1. The hot link  
> A compute die uses 150 W. It exchanges 2 TB/s with memory. A substrate link costs 5 pJ per bit, and an interposer link costs 1 pJ per bit. Assume all link power heats the same path, with 0.25 °C/W to air at 40 °C. The limit is 95 °C.
>
> a) Which link keeps the die within its limit?  
> b) A job moves 6 TB and needs 2 s of computing, with the two overlapping. Would a processor twice as fast help?

> [!check]- Answer & Why  
> **a)** 2 TB/s is 16 × 10¹² bits per second.
>
| Link | Link power | Total power | Die temperature |
| --- | --- | --- | --- |
| Substrate | 80 W | 230 W | 40 + 230 × 0.25 = **97.5 °C**, fails |
| Interposer | 16 W | 166 W | 40 + 166 × 0.25 = **81.5 °C**, passes |
>
> **b)** No. Moving takes 6 ÷ 2 = 3 s, which is longer than the 2 s of math. A faster processor would still wait for data.
>
> **Why it matters:** the way dies are connected changes the heat, not only the speed.

> [!question] 2. Split or not?  
> Each die that passed testing is truly good with chance q = 0.99. Each join succeeds with chance j = 0.98.
>
> - **Single die:** 600 mm² (24 mm × 25 mm). One attempt costs USD 190, with one join.
> - **Four chiplets:** 165 mm² each. One attempt costs USD 150, with four joins. They need USD 8 million more in one-time cost.
>
> Which would you build for 100,000 units? For 1,000,000?

> [!check]- Answer & Why  
> **Check the musts:** the single die fits inside 26 mm × 33 mm, so it can be printed.
>
| Option | Package yield | Cost per working part, before one-time cost |
| --- | --- | --- |
| Single die | 0.99 × 0.98 = 0.970 | 190 ÷ 0.970 = USD 195.84 |
| Chiplets | 0.9702⁴ = 0.886 | 150 ÷ 0.886 = USD 169.30 |
>
> Chiplets save about USD 26.54 per unit. The flip point is 8,000,000 ÷ 26.54 ≈ **301,000 units**.
>
> - At 100,000 units, choose the **single die**.
> - At 1,000,000 units, choose **chiplets**.
>
> **What could reverse it:** worse joining raises the flip point. Reusing a chiplet in a second product spreads the one-time cost and can lower it.
>
> Note that the chiplets use 660 mm² in total, more than 600 mm², because of the link circuits. They can still be cheaper.

> [!question] 3. Where is the bottleneck?  
> Each package needs 4 chiplets, 2 memory stacks and 1 interposer. Monthly supply is 500,000 good chiplets, 180,000 memory stacks, 100,000 interposers and 110,000 assembly attempts. Package yield is 0.89.
>
> How many products ship? If memory supply rises to 240,000, how many **more** ship?

> [!check]- Answer & Why  
> Convert every supply to packages:
>
| Input | Packages it can support |
| --- | --- |
| Chiplets | 125,000 |
| Memory | **90,000** |
| Interposers | 100,000 |
| Assembly | 110,000 |
>
> Shipments are 90,000 × 0.89 = **80,100**.
>
> With more memory, it could support 120,000, but interposers now limit the total to 100,000. Shipments become 89,000, so only **8,900 more**.
>
> **Why it matters:** fixing one shortage reveals the next one.

> [!question] 4. The "four times faster" claim  
> A seller says: "We halved the connection pitch, so your chip runs four times faster." Your job moves 12 GB and computes for 3 s, with the two overlapping. Bandwidth today is 2 GB/s. What is the best speedup you can expect?

> [!check]- Answer & Why  
> Half the pitch gives four times the connections in the same area. Suppose this really gives four times the bandwidth, 8 GB/s.
>
> - **Before:** the larger of 6 s and 3 s is 6 s.
> - **After:** the larger of 1.5 s and 3 s is 3 s.
>
> The speedup is **2×**, not 4×. The limit has moved from data delivery to computing.
>
> You should also ask whether each connection keeps the same speed, whether memory can supply 8 GB/s, and whether the dies stay cool. If the job is a chain of small dependent requests, latency matters and the gain may be much smaller.

### Novel Transfer Challenge

> [!question] The sealed factory camera  
> A camera checks parts on a conveyor. It sits in a sealed box with no fan.
>
> **Musts**
>
> - Each frame is finished within 10 ms.
> - No die goes above 105 °C.
>
> **Facts**
>
> - Each frame moves 40 MB and needs 6 ms of computing. Moving and computing overlap.
> - The logic die uses 8 W and the memory uses 2 W, including link power.
> - Air in the box is 50 °C. The shared path from the package to the air is 5 °C/W.
> - In the stack, the bond between dies is 1 °C/W. The supplier can only put **logic on the bottom**, farther from the cooler.
> - Ignore other layers and heat leaving through the board.
>
| Option | Bandwidth | Cost per attempt | Joins |
| --- | --- | --- | --- |
| A: memory far away on the board | 3 GB/s | USD 45 | 2 |
| B: 2.5D, side by side | 8 GB/s | USD 60 | 2 |
| C: 3D, stacked | 20 GB/s | USD 75 | 2 |
>
> Use q = 0.99 and j = 0.98. Choose an option, give the numbers, and say what would reverse your choice. Assume one-time costs are equal.

> [!check]- Answer & Why  
> **Step 1: check the deadline.**
>
| Option | Time to move data | Frame time | Result |
| --- | --- | --- | --- |
| A | 13.3 ms | 13.3 ms | Fails |
| B | 5 ms | 6 ms | Passes |
| C | 2 ms | 6 ms | Passes |
>
> **Step 2: check the heat.** All 10 W crosses the shared path, so the temperature there is 50 + 10 × 5 = 100 °C.
>
> - **B:** the dies sit at about **100 °C** and pass.
> - **C:** the 8 W from the logic die also crosses the bond. The logic die reaches 100 + 8 × 1 = **108 °C** and fails.
>
> **Step 3: price the survivor.** B's package yield is (0.99 × 0.98)² = 0.941. Its cost is 60 ÷ 0.941 ≈ **USD 63.74** per working part.
>
> **Verdict:** choose **B**. It is the only option that meets both musts. C's extra bandwidth does not help, because computing already takes 6 ms.
>
> **What would reverse it**
>
> - **Bigger frames:** above 80 MB, B misses the 10 ms deadline. C could help only if its heat problem were solved.
> - **No overlap:** B would take 5 + 6 = 11 ms and fail. C would take 8 ms but would still be too hot.
> - **Logic on top in C:** the memory would reach 100 + 2 × 1 = 102 °C, so C would pass on heat. It would then be worth comparing if B could no longer meet the deadline.
>
> **Caution:** B has only 5 °C of margin. In a real design, you would check hotter days, dust on the box and the measured thermal resistance before approving it.
