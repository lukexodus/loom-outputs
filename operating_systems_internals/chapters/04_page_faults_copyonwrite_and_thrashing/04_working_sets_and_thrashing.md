## Working Sets and Thrashing

### Advance Organizer

**Where this fits.** You have seen how a page fault loads a missing page, and how the kernel takes frames back when they run low. This unit asks what happens when the kernel keeps taking back pages that are needed again almost at once.

**Refreshers:**

- **Measuring a schedule (ch02.it01):** turnaround time runs from arrival to completion, and CPU utilization is the fraction of elapsed time the CPU spends running tasks.
- **Page replacement (ch04.it03):** when free frames run low, the kernel picks a victim page, often by approximating "least recently used" (LRU), and reuses its frame after saving the contents if necessary.

**The problem solved.** A machine can look almost idle while getting almost nothing done. You need to explain why, and why adding work can make it worse.

> [!question] Entry Prediction  
> Jobs A and B each loop over their own 3 pages. Each page visit needs 1 ms of CPU. Loading a missing page from disk takes 8 ms. Each job needs 3000 visits. The machine has only **4 frames** for them.
>
> Which finishes all the work sooner: running A then B, or running both at once? Guess the ratio.

> [!check]- Answer & Why  
> A then B takes about **6 s**. Both at once takes about **48 s**, roughly 8 times longer. Each job fits in 4 frames alone, but the two together need 6. The trace below shows how this makes every visit wait for the disk.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two jobs, four frames

Assumptions for this model:

- Every missing page must be read from disk. That is a **major fault**.
- Evicted pages are clean, so nothing has to be written out.
- The disk serves one request at a time.
- Both jobs share one LRU list, and there is one CPU.
- The jobs take turns, one visit each, because each fault blocks the job that caused it.

A **resident** page is one that is in a physical frame right now.

| Step | Visit | Resident afterwards (oldest → newest) | Major fault? | Evicted |
| --- | --- | --- | --- | --- |
| 1 | A1 | A1 | yes | none |
| 2 | B1 | A1 B1 | yes | none |
| 3 | A2 | A1 B1 A2 | yes | none |
| 4 | B2 | A1 B1 A2 B2 | yes | none |
| 5 | A3 | B1 A2 B2 A3 | yes | **A1** |
| 6 | B3 | A2 B2 A3 B3 | yes | **B1** |
| 7 | **A1** | B2 A3 B3 A1 | yes | A2 |
| 8 | **B1** | A3 B3 A1 B1 | yes | B2 |

A1 is thrown out at step 5 and needed again at step 7. The pattern continues: **every visit faults.** With 6 frames, only the first 6 visits would fault, and none after that.

> [!question] Faded Example: add one frame  
> Give the machine **5 frames**. Steps 1 to 5 now fill them with A1 B1 A2 B2 A3. Work out steps 6, 7 and 8. Does the extra frame stop the repeated faults?

> [!check]- Answer & Why
>
> - Step 6 (B3) evicts A1, leaving B1 A2 B2 A3 B3.
> - Step 7 (A1) faults and evicts B1, leaving A2 B2 A3 B3 A1.
> - Step 8 (B1) faults and evicts A2, leaving B2 A3 B3 A1 B1.
>
> Every visit still faults. In a strict repeating cycle of 6 pages, LRU always evicts the page whose next use is closest. Being one frame short is enough. Real programs have less regular patterns, so their decline is usually less abrupt.

#### Representational: where the time goes

| Time (ms) | CPU | Disk |
| --- | --- | --- |
| 0–8 | idle | loading A1 |
| 8–9 | A computes, then faults on A2 | loading B1 |
| 9–16 | **idle** | loading B1 |
| 16–17 | B computes, then faults on B2 | loading A2 |
| 17–24 | **idle** | loading A2 |

After the start, each 8 ms holds only 1 ms of computing. CPU utilization is $1/8 = 12.5\%$.

**Throughput** means useful work finished per unit of time. Here it is 1 visit per 8 ms, or 125 visits per second.

A simplified, constructed kernel trace of the same period looks like this. `swapper` is Linux's name for the idle task; despite the name, seeing it does not mean swapping.

```plaintext
 8.000  sched_switch: prev=swapper               next=A
 9.000  major fault:  task=A page=A2
 9.000  sched_switch: prev=A  prev_state=D       next=swapper
16.000  sched_switch: prev=swapper               next=B
17.000  major fault:  task=B page=B2
17.000  sched_switch: prev=B  prev_state=D       next=swapper
```

`D` is uninterruptible sleep. Both jobs spend most of their time there or waiting to be woken from it.

**Compare running A alone.** It takes 3 faults, then all its pages stay resident. A finishes at about 3.02 s, and B, run next, at about 6.05 s. Running both needs 6000 faults × 8 ms ≈ 48 s.

#### Abstract: the working set

The **working set** of a process is the set of *different* pages it used during a recent window. Write it $W(t, \Delta)$: at time $t$, look back over the last $\Delta$ page references. Its size is written $|W|$.

**Worked example.** Use $\Delta = 4$ on this list of page references:

| Position | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Page | 1 | 2 | 1 | 3 | 2 | 1 | 4 | 5 | 4 | 5 |

- At position 6, the window is positions 3 to 6: `1 3 2 1`. Remove repeats to get {1, 2, 3}, so the size is 3.
- At position 10, the window is positions 7 to 10: `4 5 4 5`. The set is {4, 5}, so the size is 2.

The program moved from one **phase** (stretch of similar behaviour) to another, and its working set moved with it.

> [!question] Faded Example  
> Find $W$ at position 8 with $\Delta = 4$. Why might its size overstate what the program needs from now on?

> [!check]- Answer & Why  
> The window is positions 5 to 8: `2 1 4 5`, giving {1, 2, 4, 5} with size 4. The window straddles two phases. Pages 1 and 2 were used recently but are not used again in this list.

**Boundary on the window.** If $\Delta$ is too small, it misses pages that are reused over a longer cycle. If it is too large, it keeps pages from finished phases. The working set is a model, and the kernel only estimates recent use from accessed bits.

**The rule.** Take all processes that are actively running over the same period. Combine their working sets, counting a shared frame (for example, one shared after `fork`) only once. Call the size of the result $D$, the demand. Call the number of frames available to them $M$.

$$
D > M \Rightarrow \text{some page in active use cannot stay resident}
$$

This creates a **risk** of collapse. How bad it gets depends on the access pattern and on fault cost.

#### Optional experiment: resident is not the same as recently used

This program touches 64 MiB once, then keeps reusing only 8 MiB. It is safe on a Linux machine with ample free memory.

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>

int main(void)
{
    size_t total = 64 * 1024 * 1024;
    size_t hot = 8 * 1024 * 1024;
    volatile unsigned char *p = malloc(total);
    if (p == NULL)
        return 1;
    for (size_t i = 0; i < total; i += 4096)
        p[i] = 1;
    printf("pid %ld\n", (long)getpid());
    fflush(stdout);
    for (;;)
        for (size_t i = 0; i < hot; i += 4096)
            p[i]++;
}
```

```bash
gcc -Wall -Wextra ws.c -o ws
./ws &
sleep 1
echo 1 > /proc/$!/clear_refs    # clear the "recently used" marks
sleep 1
grep -E '^(Rss|Referenced):' /proc/$!/smaps_rollup
kill $!
```

> [!question] Predict  
> `Rss` is the amount resident. `Referenced` is the amount marked as used. Roughly what will each show?

> [!check]- Answer & Why  
> Expect `Rss` a little over 64 MiB and `Referenced` around 8 MiB or slightly more. These are expected values, not captured output. All the pages remain resident, but only the reused region (plus some code and stack) gets marked again. The 1 s gap acts as the window $\Delta$.

### First-Principles Mechanism & Misconceptions

#### The loop

A **reinforcing feedback loop** is a chain of causes where the result pushes the original cause further, or keeps it going. A microphone near its own speaker is an example: sound is amplified, picked up again, and amplified more. A thermostat is a non-example, because its action *counteracts* the change.

**Thrashing** is the state in which active pages keep being evicted and reloaded, so progress is dominated by waiting for page transfers instead of computing.

```mermaid
flowchart TD
  A["Active working sets exceed frames"] --> B["A page still in use is evicted"]
  B --> C["Its owner touches it again: major fault"]
  C --> D["Owner blocks; loading needs a frame"]
  D -->|"inner loop"| B
  D --> E["CPU is often idle"]
  E -->|"if policy says: idle CPU, add work"| F["More working sets compete"]
  F -->|"outer loop"| A
```

- The **inner loop** sustains thrashing. Making room for one needed page removes another needed page. No new work has to arrive.
- The **outer loop** makes it worse. A person or program sees an idle CPU and starts more work. Deciding what is allowed to run is called **admission control**.

#### Misconception: "Low CPU utilization means we should start more processes"

> [!question] Predict  
> A and B are thrashing at 12.5% CPU. You start job C, with its own 3-page loop. What happens to CPU utilization and total throughput?

> [!check]- Answer & Why  
> **Refute:** neither improves. The disk is already busy all the time, and every visit still needs its own 8 ms load. Throughput stays at 125 visits per second, now split three ways. Total work of 9000 visits takes about 72 s.
>
> **Repair:** ask *what the idle CPU is waiting for*. If tasks wait on page loads because working sets do not fit, run **fewer** of them.

More work *can* help when memory is ample. Suppose each job computes for 1 ms, then waits 3 ms for a network reply. There are 9 frames, enough for three working sets.

<svg viewBox="0 0 420 230" width="100%" style="max-width:520px" role="img" aria-label="Visits per second rise with up to three processes, then collapse">  
 <title>(svg_diagram) Throughput versus number of processes</title>  
 <text x="10" y="16" font-size="12" fill="currentColor">(svg_diagram) Visits per second, 9 frames</text>  
 <path d="M50 30 V190 H400" fill="none" stroke="currentColor" />  
 <line x1="268" y1="35" x2="268" y2="190" stroke="currentColor" stroke-dasharray="4 4" />  
 <text x="274" y="50" font-size="11" fill="currentColor">working sets no longer fit</text>  
 <polyline points="80,140 155,90 230,40 305,165 380,165" fill="none" stroke="`#d9534f`" stroke-width="3" />  
 <g font-size="11" fill="currentColor" text-anchor="middle">  
 <text x="80" y="132">250</text><text x="155" y="82">500</text><text x="230" y="32">750</text><text x="305" y="157">125</text><text x="380" y="157">125</text>  
 <text x="80" y="206">1</text><text x="155" y="206">2</text><text x="230" y="206">3</text><text x="305" y="206">4</text><text x="380" y="206">5</text>  
 <text x="230" y="224">number of processes</text>  
 </g>  
</svg>

From 1 to 3 processes, one job computes while others wait, so throughput rises. A fourth raises demand to 12 pages for 9 frames. Under the strict-turns assumption, every visit then needs the disk.

#### Why the collapse can be severe

Let $C$ be the CPU time between faults and $F$ the disk time per fault. When the disk is the bottleneck and serves one request at a time:

$$
\text{CPU utilization} \approx \frac{C}{F}
$$

> [!question] Faded Example  
> Every visit faults, $C = 2$ ms and $F = 5$ ms. Find the utilization and the visits per second.

> [!check]- Answer & Why  
> Utilization is $2/5 = 40\%$. One visit finishes per 5 ms, so 200 visits per second. Faster loading and more work per page both soften the collapse.

**Boundaries.** This formula ignores the kernel's own CPU time. Real SSDs can serve many requests at once. If loads are fast compared with the work between faults, the disk may not be the bottleneck and the formula does not apply. A single process can also thrash by itself if its own working set exceeds the available frames.

**What helps:** run fewer memory-hungry jobs at once, improve locality so each job needs fewer pages at a time, or add RAM. More swap space only adds room to *store* evicted pages; it adds no frames.

### Contrasting Cases

| Case | Observation | Thrashing? | Why |
| --- | --- | --- | --- |
| Two active loops, too few frames | Recently evicted pages fault again, continually | **Yes** | Active demand exceeds frames |
| One loop over 5 pages, 4 frames, LRU | Every visit faults after the start | **Yes** | One process is enough |
| 2 GiB in swap, owners asleep | Little or no swap-in; active jobs run normally | **No** | Idle pages rest harmlessly |
| Program just started | Burst of major faults that then stops | **No** | The working set is being loaded once |
| 50 compute loops, all data fits | CPU fully busy, long run-queue waits | **No** | Shortage of CPU time, not frames |

> [!question] Predict → Refute → Repair  
> A colleague says, "Swap is 90% full, so this machine is thrashing." What single further observation would you ask for?

> [!check]- Answer & Why  
> Ask whether pages are **currently** moving back in, repeatedly, while tasks wait on them. Occupied swap records where pages are now. Thrashing is ongoing movement that blocks progress. A nearly full swap area may still matter for capacity, but it does not show thrashing.

### Exit Check (Unassisted Production)

Answer without scrolling back.

> [!question] 1. Mechanism recall  
> Write the inner loop in your own words, then the extra link that creates the outer loop.

> [!check]- Answer & Why  
> Too few frames → a page in active use is evicted → its owner faults on it → loading it takes a frame from another page in active use → repeat. The outer link is: tasks block → CPU looks idle → more work is admitted → demand grows.

> [!question] 2. Discrimination  
> All three machines show about 8% CPU.
>
> - **X:** tasks are in interruptible sleep waiting on sockets, with no major faults.
> - **Y:** tasks are often in `D`, and the same pages are loaded again shortly after eviction.
> - **Z:** 3 GiB of swap is occupied, nothing has been swapped in for ten minutes, and there is little incoming work.
>
> Which is thrashing?

> [!check]- Answer & Why  
> Only **Y**. X is waiting for the network and Z has little to do. Low CPU is a symptom with several causes. Repeated reloading of needed pages is what identifies Y. `D` alone would not be enough, since other I/O can cause it.

> [!question] 3. Novel transfer  
> A service adds a worker whenever CPU is below 50%. Each worker's working set is 300 MiB, with no sharing. Workers have 1024 MiB available in total. When every access step faults, $C = 0.5$ ms and $F = 10$ ms. A fourth worker has just started and CPU fell to 5%. What will the rule do, and what rule would you use?

> [!check]- Answer & Why  
> Demand is $4 \times 300 = 1200$ MiB, above 1024 MiB, while three workers needed only 900 MiB. The 5% matches $0.5/10$. The existing rule adds more workers and feeds the outer loop.
>
> Reduce to 3 workers. Add a memory condition to admission: start one only if the combined working sets will still fit, and do not add workers while existing ones are waiting on repeated page loads.

> [!question] 4. Spiral link: measuring a schedule  
> Jobs P and Q arrive together, and each needs 2 s of CPU. Run one at a time, assume faults are negligible. Run together, they thrash with $C = 1$ ms and $F = 10$ ms. Compare average turnaround. What does running one at a time cost?

> [!check]- Answer & Why  
> One at a time, they finish at 2 s and 4 s, for an average of **3 s**. Together there are $2000 + 2000 = 4000$ visits at 10 ms each, so both finish near 40 s, for an average of about **40 s**.
>
> The cost is response time: Q waits about 2 s before it first runs. That is a reasonable price when sharing would destroy throughput.

> [!question] 5. Spiral link: the TLB  
> A loop cycles over 10,000 resident pages. The TLB holds 1,000 translations. There are frequent TLB misses but no page faults. Is this the thrashing of this unit?

> [!check]- Answer & Why  
> No. The pattern is similar, since the set in use exceeds a small cache. But a TLB miss here costs a page-table walk in RAM, not a disk load, and the task does not block. It runs slower while still occupying the CPU. People may call this "TLB thrashing", so state which cache you mean.

### Retention Anchors

**Primitives**

- **Working set:** the distinct pages used in a recent window.
- **Reinforcing feedback loop:** an effect that sustains or strengthens its own cause.
- **Thrashing:** repeated eviction and reload of active pages that crowds out useful work.

**Causal edges**

- Active demand > frames → needed pages are evicted → faults → blocked tasks → low CPU.
- Loading one needed page can evict another, so the inner loop sustains itself.
- "CPU idle, so add work" raises demand and closes the outer loop.

**Refuted misconceptions**

- Low CPU utilization does **not** by itself justify more processes. Find out what tasks are waiting for.
- Occupied swap is **not** by itself thrashing. Look for ongoing reloads that stall work.
