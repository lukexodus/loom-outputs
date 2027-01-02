## Chapter 0 Synthesis: Starter Kit: Systems, Neurons, and Fair Tests

This chapter asks two linked questions: **how does a system produce a result**, and **how do we know our explanation of it is right?**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    subgraph BUILD["How the system works"]
        P["Parts: neurons"] --> SYS["Connected system"]
        L["Links: synapses"] --> SYS
        SYS --> SUM["Go inputs minus brake inputs"]
        SUM -->|"reaches threshold"| SP["Spikes: rate, timing, which cells"]
        SP --> OUT["Function or behavior"]
        SP -->|"use can change strength"| L
        OUT -->|"feedback"| SUM
        R["Routes and capacity: parallel, backup, bottleneck"] --> OUT
    end

    subgraph TEST["How we check a claim"]
        CH["Change one part or link"] --> CMP["Compare with a control, using random assignment"]
        CMP --> M["Measure the result that matters"]
        M --> N["Handle noise: repeat and average"]
        N --> LUCK["Count the tests, retest winners on new data"]
        LUCK --> CL["Careful causal claim"]
        BR["Base rates: who else shows this signal?"] --> CL
    end

    CH -.->|"acts on"| SYS
    OUT -.->|"is observed by"| M
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first idea when... | Use the second idea when... | Failure mode |
| --- | --- | --- | --- |
| **"Needed for" vs. "does it alone"** | Removing a part disrupts the job | You can show the part completes the whole job unaided | Calling a supply line or relay "the center" for an ability |
| **Parallel processing vs. redundancy** | Work happens at the same time | One part can cover another's job | Assuming two busy routes must be backups |
| **Lost output vs. bottleneck** | No route remains | A route remains, but work arrives faster than it can be handled | Reading a slowdown as total loss, or missing it at low load |
| **Spike size vs. firing rate** | Describing one spike, which is all-or-nothing | Describing how many spikes occur per second | Saying stronger messages use bigger spikes |
| **Inhibition vs. no input** | An active signal pushes away from firing | Nothing is arriving | Missing that braking a brake can release a cell |
| **Control condition vs. random assignment** | You need something to compare against | You need to decide fairly who gets which condition | Having two groups that differed from the start |
| **Confound vs. noise** | Something else differs *systematically* with X | Measurements wobble unpredictably | Trying to average away a confound |
| **Share of X showing Y vs. share of Y having X** | You start with people who have X | You start with people who show Y | Ignoring the base rate and false alarms |
| **Averaging vs. retesting** | You want a steadier estimate | You want to check whether a selected winner holds up | Treating the best of many tries as confirmed |

### Interleaved Practice Set

Before opening an answer, decide which tool or tools the problem needs. In the circuit problems, assume inputs arrive together and simply add.

> [!question] Problem 1: The vanishing backup  
> Messages arrive at 50 per second. Two parallel routes can each handle 30 per second. One route is blocked.
>
> 1. What happens over the next 10 seconds, assuming no messages are dropped and there was no queue at the start?
> 2. What would you see if messages arrived at only 20 per second?
> 3. Someone who saw only the second case says, "The blocked route did nothing." What is wrong?

> [!check]- Answer & Why
>
> 1. Capacity falls from 60 to 30 per second. The queue grows by 50 − 30 = 20 per second, reaching **200 messages** after 10 seconds.
> 2. The remaining route can handle all 20, so no queue builds and output may look unchanged.
> 3. No visible change at a light load does not mean no contribution. The backup has enough capacity for 20 per second, but not for 50.

> [!question] Problem 2: A signal in the scan  
> In a made-up example, 5% of 1,000 people have a certain attention difficulty. A brain-activity pattern appears in 80% of those with it and 10% of those without it.
>
> 1. Of the people showing the pattern, what share have the difficulty?
> 2. Does this show that the pattern *causes* the difficulty?

> [!check]- Answer & Why
>
> 1. With the difficulty: 50 people, of whom 40 show the pattern. Without it: 950 people, of whom 95 show it. The share is 40 / (40 + 95) = 40 / 135, or **about 30%**. Most people with the pattern do not have the difficulty.
> 2. **No.** This is an observed association. The difficulty could affect the activity, the activity could contribute to the difficulty, or something else, such as poor sleep, could affect both.

> [!question] Problem 3: The picture neuron  
> A researcher records one neuron while showing 40 different pictures, and tests each picture for a change in firing. One picture passes a cutoff with a 5% false-alarm chance. Over five showings of 0.5 seconds each, it produced 8, 12, 10, 14, and 6 spikes.
>
> 1. What is the average firing rate for this picture?
> 2. If *none* of the pictures had a real effect, how many would you expect to pass?
> 3. Is this "the neuron that stores the idea of that picture"? What would you do next?

> [!check]- Answer & Why
>
> 1. The total is 50 spikes over 2.5 seconds, or **20 spikes per second**.
> 2. 40 × 0.05 = **2 expected false alarms**, so one winner is unsurprising even with no real effects.
> 3. The claim is not supported. Retest the winning picture on **new trials**, mixed in random order with matched comparison pictures. Even a repeatable response would show selectivity under those conditions, not that this one cell holds a whole idea.

> [!question] Problem 4: Quiet, then loud  
> A cell fires when its total input reaches 10. Inputs A and B each give +6. A brake cell C gives −4.
>
> 1. Does the cell fire with A + B? With A + B + C?
> 2. After practice, A's strength rises to +9. What happens with A + B + C?
> 3. Without that strengthening, how else could the cell be made to fire while A and B stay at +6?

> [!check]- Answer & Why
>
> 1. A + B = 12, so it **fires**. A + B + C = 8, so it **stays silent**.
> 2. 9 + 6 − 4 = 11, so it **fires**. The same cells behave differently because a link's strength changed.
> 3. Add a cell that inhibits C. If it silences C enough to reduce the brake to −2 or weaker, the total reaches at least 10. This is a brake on a brake.

### Novel Transfer Challenge

> [!question] The reef creature's tail  
> An imaginary reef animal pulls in its tail when touched.
>
> - Touch activates two relay cells, R1 and R2, which each send +5 to motor cell M.
> - M fires when its total input reaches 5, and its firing pulls in the tail.
> - In calm water, brake cell B sends M −4.
> - A predator's smell silences B.
>
> 1. Predict whether M fires with and without R1, in both calm water and predator-scented water.
> 2. A student removes R1 from animals in a warm tank, leaves animals in a cool tank untouched, and sees weaker tail pulls in the warm tank. The water is calm in both. What is the problem?
> 3. Design a better test.
> 4. Another student tests in scented water, sees no change after removing R1, and concludes that R1 is useless. Respond.

> [!check]- Answer & Why  
> **1. Predictions**
>
| Water | R1 and R2 both present | R1 removed |
| --- | --- | --- |
| Calm | 5 + 5 − 4 = 6, **fires** | 5 − 4 = 1, **silent** |
| Predator smell | 5 + 5 = 10, **fires** | 5, **still fires** |
>
> **2. The problem:** temperature and tank are confounded with R1 removal. Either could change the tail pull.
>
> **3. A better test:** randomly assign animals to R1 removal or a **sham procedure** (the same handling and surgery without removing R1). Match temperature, housing, touch strength, and smell. Measure the tail pull itself over repeated touches, then average for each animal, watching for changes in response across repeats. Where possible, the person scoring should not know each animal's group. Test calm and scented water separately.
>
> **4. Response:** R2 is enough *when the brake is silenced*, but not in calm water according to this model. **Whether a backup is sufficient can depend on the current state of the circuit.** This also does not make R1 "the tail-pull center": the result depends on both relays, the brake, and M.

**Chapter habit:** trace the links, make one change, predict the result, then ask what comparison could prove your prediction wrong.
