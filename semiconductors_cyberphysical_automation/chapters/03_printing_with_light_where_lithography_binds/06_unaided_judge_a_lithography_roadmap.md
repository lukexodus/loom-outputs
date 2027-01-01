## Unaided: judge a lithography roadmap

### Advance Organizer

**Where you are.** This unit closes Chapter 3, *Printing with Light*. You will take a claim you have never seen, such as "we will print X by year Y", and decide how believable it is.

**What you bring:**

- **Auditing a next-node claim:** find the metric, baseline, conditions and missing assumptions.
- **Focus and randomness:** sharper printing leaves less focus tolerance, and too little light lets chance ruin features.
- **Scanner as bottleneck:** passes per hour and uptime cap what a factory can produce.

**The problem this solves.** A microscope picture of a tiny, perfect shape is persuasive. A factory, however, must print billions of such shapes on every chip, line them up, do it quickly, and sell the result at a profit. Each of these can fail on its own.

> [!question] Entry Prediction  
> A team shows a sharp microscope picture of 100 tiny holes, all correctly open. Their real chip needs 10 billion such holes per die, and one closed hole kills the die. What does the picture tell you about die yield?
>
> - **A.** Yield will be high, because no failures were seen.
> - **B.** Yield will be about 99%, because 100 out of 100 worked.
> - **C.** Almost nothing.
>
> Commit to one, with a reason, before opening the answer.

> [!check]- Answer & Why  
> **C.** Compare two very different processes.
>
> - **Bad process:** each hole fails 1 time in 1,000. The chance that 100 holes all work is $0.999^{100} \approx 0.90$, so the picture usually looks perfect. A full die averages $10^{10} \times 10^{-3} = 10$ million failures.
> - **Good process:** each hole fails 1 time in $10^{12}$. A die averages $0.01$ failures, so about 99% of dies work.
>
> Both processes produce the same clean picture. A sample of 100 cannot measure the rare failures that matter across 10 billion holes. B confuses the share of good *holes* with the share of good *dies*.

### Concrete-to-Abstract Model

#### From one picture to a yield curve

Take the 10-billion-hole die. Let $N$ be the number of holes and $p$ the chance that one hole fails. The average number of failures per die is $N \times p$. Using the exponential yield curve, the share of dies that survive printing failures is about:

$$
\text{yield} \approx e^{-Np}
$$

| Chance one hole fails | Average failures per die | Dies that survive |
| --- | --- | --- |
| 1 in $10^{12}$ | 0.01 | about 99% |
| 1 in $10^{11}$ | 0.1 | about 90% |
| 1 in $10^{10}$ | 1 | about 37% |
| 1 in $10^{9}$ | 10 | about 0.005% |

A thousandfold change that no small picture can detect separates a business from a pile of scrap. This simple curve assumes failures strike independently. As you saw with the yield ramp, clustered or design-related failures break that assumption, so treat it as a first estimate.

#### Five limits, one that bites first

The **binding constraint** is the limit that bites first: the one that currently stops the plan, so that improving anything else does not rescue it.

To find it, give each limit a **load**, a simple ratio arranged so that **above 1 means fail**.

| Limit | Plain question | Load |
| --- | --- | --- |
| Resolution | Can the shape be printed? | smallest printable size ÷ required size |
| Alignment (overlay) | Do layers land on each other? | actual error ÷ allowed error |
| Randomness | Are chance failures rare enough? | failures per die ÷ allowed failures |
| Output | Can enough wafers get through? | scanners needed ÷ scanners available |
| Cost | Can the die be sold at a profit? | cost per good die ÷ target cost |

For resolution, the size is usually the **half-pitch**. Pitch is the distance from one line to the next, and half of it is roughly one line width:

$$
\text{smallest half-pitch} = k_1 \times \frac{\text{wavelength}}{NA}
$$

Here $k_1$ measures how hard the process is pushed. For a single exposure it cannot go below 0.25, and factories need some margin above that floor.

#### Fixing one limit moves the problem

```mermaid
flowchart TD
    R["Resolution fails"] -->|"fix: split into more passes"| M["Multiple patterning"]
    R -->|"fix: higher-NA scanner"| N["Finer printing"]
    X["Randomness fails"] -->|"fix: raise exposure dose"| D["Each pass is slower"]
    M --> A["Alignment: more passes to line up"]
    M --> O["Output: more scanner time per wafer"]
    D --> O
    N --> F["Depth of focus shrinks"]
    N --> C["Cost per good die may rise"]
    O --> C
```

So the binding constraint is **not permanent**. After every proposed fix, check all five again.

#### The evidence ladder

The **evidence ladder** ranks proof by how close it is to the real promise.

| Rung | What happens | What it can show | What it leaves open |
| --- | --- | --- | --- |
| 1. Lab demo | A few features or small test areas, often under hand-picked conditions | The shape can be printed at all | Rare failures, alignment over many wafers, speed, cost |
| 2. Trial production (often called *risk production*) | Whole chips on factory tools, with yield measured | Defect density, alignment, failure rates, early yield trend | Sustained output, long-run uptime, final cost |
| 3. Volume production | Customer chips shipped in quantity, week after week | The combination works at scale, **for what is actually shipping** | Other layers or products, and profit unless disclosed |

**The invariant:** a claim is only as strong as its weakest necessary limit, and each limit is only as proven as the highest rung where it was *measured*.

### Worked → Faded Practice + Misconception Repair

#### Worked example (invented numbers)

> **Claim:** "Harbor Fab will print 24 nm pitch wiring in volume by 2029, with a single exposure on a 0.33-NA EUV scanner, at 40,000 wafers per month."
>
> **Evidence shown:** a lab picture of the 24 nm pitch.

**Step 1. Translate the claim into a size.** A 24 nm pitch means a 12 nm half-pitch. *Why:* a node name is a product label, so you need a measurable length.

**Step 2. Resolution.** Assume a factory-ready $k_1$ of 0.33.

$$
0.33 \times \frac{13.5}{0.33} = 13.5 \text{ nm}, \qquad \text{load} = \frac{13.5}{12} = 1.13 \quad \textbf{fail}
$$

*Why a lab can still show it:* 12 nm needs $k_1 = 12 \times 0.33 / 13.5 \approx 0.29$. That is above the 0.25 floor, so a carefully tuned demo is possible. It is still below the factory setting assumed here.

**Step 3. Apply the obvious fix.** Split the two finest of 10 EUV layers into two passes each. Each wafer now needs 12 passes, not 10. *Why continue:* a fix is part of the plan only if the other limits survive it.

**Step 4. Alignment.** Assume 3 nm of error is allowed and factory tools achieve 2.5 nm, including between the split passes. Load = $2.5/3 = 0.83$. It passes, but this still needs measuring.

**Step 5. Randomness.** The company *assumes* 0.05 printing failures per die. The target is at most 0.1. Load = 0.5. It passes **on paper only**.

**Step 6. Output.** Assume 120 passes per hour, 85% uptime, 720 hours per month and 6 scanners budgeted.

- One scanner delivers $120 \times 720 \times 0.85 = 73{,}440$ passes per month.
- The plan needs $40{,}000 \times 12 = 480{,}000$ passes.
- Scanners needed: $480{,}000 / 73{,}440 = 6.54$, so 7 must be bought.
- Load = $6.54/6 = 1.09$. **Fail.** Without the split it would have been 0.91.

**Step 7. Cost.** Suppose the revised wafer costs $19,500 and yields 450 good dies. That is $43.33 per die against a $45 target. Load = 0.96, a thin pass.

**Step 8. Rank and judge.**

| Rank | Limit | Finding | Evidence that would change the verdict |
| --- | --- | --- | --- |
| 1 | Resolution (plan as stated) | Fails at 1.13 | Trial production showing single exposure holding yield at this pitch |
| 2 | Output (after the split) | Fails at 1.09 | A funded seventh scanner, or measured higher speed or uptime |
| 3 | Cost | 0.96, little room | Trial yield and a full wafer cost including the seventh scanner |
| 4 | Alignment | 0.83, assumed | Measured error over many wafers |
| 5 | Randomness | 0.5, unproven | Failure counts from billions of inspected features |

**Verdict:** not credible as stated. A revised plan might work, but it has only rung 1 evidence. Loads show *how far* a limit is exceeded, not how hard the fix is. Buying a scanner can cure an output shortfall if the cost still works. It cannot cure every resolution or randomness failure.

#### Faded practice: you finish it

> [!question] Your turn  
> **Claim:** "With a 0.55-NA scanner we will print 20 nm pitch in volume."
>
> **Resolution (done for you):** $0.33 \times 13.5 / 0.55 = 8.1$ nm against a 10 nm half-pitch. Load = 0.81, pass.
>
> **Given:**
>
> - 8 billion features per die, each failing with chance $5 \times 10^{-11}$. The target is at most 0.1 failures per die.
> - A higher dose cuts the chance to $1 \times 10^{-11}$ but slows the scanner from 150 to 110 passes per hour.
> - 30,000 wafers per month, 4 passes each on this scanner type, 2 scanners, 720 hours, 80% uptime.
>
> **Find:** (a) the binding constraint at the original dose, (b) both loads after raising the dose, (c) the output load if uptime is really 70%.

> [!check]- Answer & Why  
> **(a)** $8 \times 10^{9} \times 5 \times 10^{-11} = 0.4$ failures, so the load is $0.4/0.1 = 4$. Only about $e^{-0.4} \approx 67\%$ of dies survive. **Randomness binds**, even though resolution passes. Printing a size on average does not mean printing every copy of it.
>
> **(b)** Failures become $0.08$, so the randomness load is **0.8**. Passes needed are $30{,}000 \times 4 = 120{,}000$. One scanner gives $110 \times 720 \times 0.8 = 63{,}360$. Output load is $120{,}000 / (2 \times 63{,}360) =$ **0.95**. The pressure has moved from randomness to output.
>
> **(c)** One scanner gives $110 \times 720 \times 0.7 = 55{,}440$, so the load is **1.08**, a fail. Measured uptime over months is therefore evidence that can change the verdict.

#### Misconception repair

**"A small feature shown in a lab means mass production is near."**

A demo tests rung 1 and mostly one limit, resolution. It says little about rare failures, alignment, speed or cost. EUV is the long example: early lab printing dates to the 1980s, while volume chip production arrived around 2019. That history does not mean every demo takes decades. It means the demo alone gives you **no date**.

**"Buying the newest scanner guarantees the node."**

A higher-NA scanner relaxes the resolution limit. It does not by itself deliver alignment, rare enough failures, output, cost or a working recipe for the other manufacturing steps.

Real roadmaps show that scanner and node are separate questions (as of December 31, 2026):

- Intel's 18A node first reached high-volume manufacturing in late 2025. Intel later reported volume use of High-NA EUV for only a subset of one processor family (Core Ultra Series 3). This is rung 3 evidence with a **narrow scope**. [Inference] High-NA was not what first got 18A into volume. [sec](https://www.sec.gov/Archives/edgar/data/50863/000005086326000060/intc014890-arsa.pdf)[sec](https://www.sec.gov/Archives/edgar/data/0000050863/000005086326000155/q226earningsrelease.htm)
- In April 2026, TSMC's roadmap through 2029 relied on EUV tools rather than High-NA machines. It has since said it intends to use High-NA in volume production starting in 2030. That is a stated plan, not yet rung 3 evidence. [datacenterdynamics](https://www.datacenterdynamics.com/en/news/tsmc-and-samsung-commit-to-adopting-asmls-high-na-euv-lithography-tools-by-2030/)[pr.tsmc.com](https://pr.tsmc.com/english/news/3338)

**A related trap:** a smaller nanometer label does not mean proportionally faster or cheaper chips. "2 nm" is not a measured length, different circuit types shrink unevenly, and extra passes or lower yield can raise cost per transistor.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In three or four sentences, explain why raising the exposure dose can rescue a plan's yield and still sink the plan.

> [!check]- Answer & Why  
> More light means more photons per feature, so chance variation matters less and fewer features fail. A higher dose takes more exposure time, so each scanner completes fewer passes per hour. The factory then needs more scanners or ships fewer wafers, which can raise cost per good die. The fix moved the binding constraint from randomness toward output and cost.
>
> A complete answer links **dose → failures** and **dose → time → output → cost**. "Higher dose is better" covers only the first chain.

> [!question] 2. Judge an unseen investment pitch  
> "Skip EUV. Our 193 nm water-immersion scanners (NA 1.35) with four passes per critical layer will ship 36 nm pitch chips in volume next year."
>
> **Given:**
>
> - Single-exposure $k_1$ of 0.30. Assume, ideally, that four passes divide the smallest half-pitch by 4.
> - Trial production shows 3.6 nm of stacked alignment error, with 3 nm allowed.
> - 20,000 wafers per month, 6 critical layers, 250 passes per hour, 90% uptime, 720 hours, 3 scanners.
> - Nothing on failure rates or cost.
>
> Rank the limits, give a verdict, and name the evidence that would change it.

> [!check]- Answer & Why  
> **Resolution:** one exposure gives $0.30 \times 193 / 1.35 \approx 42.9$ nm. Four passes give about $10.7$ nm against 18 nm needed. Load = **0.60**, pass.
>
> **Alignment:** $3.6/3 =$ **1.2**, fail.
>
> **Output:** passes needed are $20{,}000 \times 6 \times 4 = 480{,}000$. One scanner gives $250 \times 720 \times 0.9 = 162{,}000$. Load $= 480{,}000/(3 \times 162{,}000) =$ **0.99**, with almost no room.
>
> **Randomness and cost:** **unknown**, which is not the same as passing.
>
> **Ranking:** alignment binds, then output. Cost is a serious open risk, because these layers take 24 passes instead of 6, each set with its own processing. Randomness also needs data.
>
> **Verdict:** not yet credible for next year. The pitch solves resolution and shifts the burden elsewhere.
>
> **What would change it:** alignment error at or below 3 nm across many wafers at full speed, measured uptime of at least 90% (or a fourth scanner), measured failure rates and yield, and a cost per good die below the target price. Even then, shipping customer chips in quantity is the rung 3 proof.

### Retention Anchors

**Core primitives**

- **Binding constraint:** the limit that currently stops the plan.
- **Five checks:** resolution, alignment, randomness, output, cost.
- **Evidence ladder:** lab demo → trial production → volume production.

**Your unaided routine**

1. Translate the label into a measurable size, volume and date.
2. Mark each limit **pass, fail or unknown**.
3. Apply the proposed fix, then recheck all five.
4. Name the evidence rung behind each number.
5. State what measurement would change your verdict.

**Causal edges**

- More patterning passes → finer features, more scanner time, more alignment burden.
- Higher dose → fewer random failures, lower output.
- Higher NA → finer features, less depth of focus, costly new equipment.

**Boundary conditions**

- $e^{-Np}$ assumes independent failures, and spare circuits can let a die survive some of them.
- Loads are only as good as their inputs.
- Volume production proves only the scope that is shipping.
- A failed check means "not as planned", not "impossible forever".
