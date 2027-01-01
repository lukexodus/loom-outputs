## Chapter 3 Synthesis: Balance Every Second: Frequency and Reserves

This chapter is one story: **supply and demand must match now**, frequency shows when they don't, and a series of defenses acts at different speeds to close the gap.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["No warehouse: power must balance every instant"] --> B{"Supply compared with demand"}
    B -->|"Supply equals demand"| C["Frequency holds at its present level"]
    B -->|"Surplus supply"| D["Machines speed up: frequency rises"]
    D --> D2["Turbines reduce output, or surplus is curtailed or stored"]
    B -->|"Shortfall"| E["Rotors give up energy: frequency falls"]
    F["Inertia"] -->|"slows the fall"| E
    E --> G["Droop: local automatic response adds power"]
    G --> H{"Enough headroom, soon enough?"}
    H -->|"Yes"| I["Frequency settles below normal"]
    I --> J["Secondary control restores normal frequency"]
    J --> K["Replacement reserve frees faster reserves"]
    K -->|"ready for next loss"| L["Reserve test: enough MW, fast, lasting, survives the loss"]
    L -->|"shapes"| H
    H -->|"No"| M["Frequency keeps falling"]
    M --> N["Load shedding: controlled loss of demand"]
    N -->|"shrinks the gap"| H
    M --> O["Generator self-protection trips"]
    O -->|"gap grows"| E
```

### Side-by-Side Discrimination Table

| Confusable pair | First idea: when it applies | Second idea: when it applies | Failure mode if mixed up |
| --- | --- | --- | --- |
| **Energy stock vs. power now** | Stock (fuel, water, battery charge): how long can we keep going? | Power (MW): can we meet demand this second? | "We have lots of fuel, so we're safe" |
| **Inertia vs. droop** | Inertia: immediate energy from locked rotors, which slows the fall | Droop: controlled extra power, which can halt the fall | Expecting inertia to hold frequency indefinitely |
| **Starting RoCoF vs. settled frequency** | RoCoF: set by gap size and stored energy $E$ | Settled value: set by gap size and total droop strength $K$, given enough headroom | Adding inertia to fix a low settled frequency |
| **Lowest point vs. settled frequency** | Lowest point: depends also on response delay | Settled value: what remains once response is in place | Judging safety from the final value while missing a deeper dip |
| **Droop vs. secondary control** | Droop: local, first seconds, leaves a deviation | Secondary: central, follows droop, restores normal | Thinking primary response returns frequency to 50 Hz |
| **Spinning vs. non-spinning reserve** | Spinning: connected headroom | Non-spinning: must start first | Counting a cold unit as help in the first seconds |
| **Large droop % vs. small droop %** | Larger %: weaker response, smaller share | Smaller %: stronger response, larger share | Reading the percentage as "strength" |
| **Load shedding vs. generator trip** | Shedding: removes demand, which *shrinks* a shortfall | Trip: removes supply, which *grows* it | Treating every disconnection as harmful in the same way |

### Interleaved Practice Set

Try each one before opening the answer. All use a simplified 50 Hz model.

> [!question] 1. Same loss, two grids  
> Grids A and B each lose 500 MW. A stores 25,000 MW·s in its rotors and B stores 12,500 MW·s. Both have a total droop strength of 2,500 MW/Hz, the same response delay and enough spare capacity.
>
> Find each starting RoCoF and settled frequency. Which grid dips lower?

> [!check]- Answer & Why  
> Use $\text{RoCoF} = f_0 \Delta P / (2E)$.
>
> - A: $50 \times 500 / (2 \times 25{,}000) = 0.5$ Hz/s
> - B: $50 \times 500 / (2 \times 12{,}500) = 1.0$ Hz/s
>
> Both settle $500 / 2{,}500 = 0.2$ Hz low, at **49.8 Hz**.
>
> **B dips lower**, because its frequency falls further while the delayed response is catching up. Inertia changes the path, while droop strength sets where it settles.

> [!question] 2. Who picks up the loss?  
> Unit X is 600 MW with 4% droop. Unit Y is 400 MW with 5% droop. The system loses 92 MW, and only these two respond.
>
> (a) With plenty of headroom, how much does each add?  
> (b) What changes if Y has only 20 MW of headroom and X has 100 MW?

> [!check]- Answer & Why  
> Response strengths from $k = C / (R f_0)$:
>
> - X: $600 / (0.04 \times 50) = 300$ MW/Hz
> - Y: $400 / (0.05 \times 50) = 160$ MW/Hz
>
> **(a)** $\Delta f = 92 / 460 = 0.2$ Hz. X adds **60 MW** and Y adds **32 MW**.
>
> **(b)** Y stops at **20 MW**, so X must supply **72 MW**. The drop becomes $72 / 300 = 0.24$ Hz, settling at **49.76 Hz**.
>
> A droop setting says what a unit is *asked* to give. Headroom limits what it *can* give.

> [!question] 3. The reserve sheet says 1,500 MW  
> The largest single loss is 800 MW. The operator has:
>
> - 500 MW of spinning headroom, delivered within 30 seconds and sustainable for hours
> - a 400 MW battery, responding within 1 second and lasting 10 minutes at full power
> - 600 MW of offline turbines, available after 20 minutes
>
> None of these is lost in the event. Is the system covered?

> [!check]- Answer & Why  
> **No.** The 1,500 MW total hides a timing hole.
>
| Time after loss | Available | Against 800 MW |
| --- | --- | --- |
| After 30 s, up to 10 min | 900 MW | Covered |
| 10 to 20 min | 500 MW | **300 MW short** |
| After 20 min | 1,100 MW | Covered |
>
> At minute 10, frequency would fall again and load might have to be shed. The operator needs at least 300 MW more that lasts through the hole, or faster-starting units. This table also doesn't check the very first seconds, which depend on inertia and how quickly the spinning headroom ramps.

> [!question] 4. The shedding that wasn't enough  
> All reserves are used up and the grid is still 1,000 MW short, with 20,000 MW·s stored in its rotors. Relays disconnect feeders carrying 1,200 MW of demand. Those feeders also host 300 MW of local generation, which is cut off with them.
>
> What happens to frequency?

> [!check]- Answer & Why  
> Net relief is $1{,}200 - 300 = 900$ MW, leaving a **100 MW shortfall**. Frequency **keeps falling**, though much more slowly.
>
> Evaluated with $f_0 = 50$ Hz, the rate of fall changes from $1.25$ Hz/s to $0.125$ Hz/s.
>
> Slower is not stable. More relief is needed before generator trip points are reached.

### Novel Transfer Challenge

> [!question] The island and the broken cable  
> An island has 300 MW of demand, supplied by:
>
> - gas units producing 170 MW (200 MW connected capacity, 4% droop)
> - solar producing a steady 50 MW
> - an undersea AC cable importing 80 MW from the mainland
>
> The island's rotors store 800 MW·s. It also has:
>
> - a 40 MW battery that delivers full power within 0.5 s and lasts 15 minutes
> - automatic shedding in 20 MW blocks
> - 40 MW of offline diesel that can be running 10 minutes after being called
>
> The cable trips. Assume demand does not change with frequency.
>
> 1. What happens to frequency on each side?
> 2. How fast does the island's frequency start to fall?
> 3. Can the battery and gas units cover the loss?
> 4. After any shedding, where does frequency settle while the battery holds 40 MW?
> 5. Can the shed customers be reconnected once the diesel is running?

> [!check]- Answer & Why  
> **1. The grid has split, so each side follows its own balance.** The island loses 80 MW of supply and its frequency falls. The mainland loses 80 MW of demand (the export), so its frequency rises.
>
> **2. Starting RoCoF:** $50 \times 80 / (2 \times 800) = 2.5$ Hz/s. This is very fast, so seconds matter.
>
> **3. No.** Gas headroom is 30 MW and the battery gives 40 MW, for a total of 70 MW against an 80 MW loss. One **20 MW block** must be shed quickly, above the generators' trip points.
>
> **4. Settled frequency: 49.8 Hz.** After shedding, the gap is $80 - 20 = 60$ MW. The battery covers 40 MW, leaving 20 MW for the gas units. Their strength is $200 / (0.04 \times 50) = 100$ MW/Hz, so $\Delta f = 20 / 100 = 0.2$ Hz. The dip before this point may be deeper.
>
> **5. Not all of them yet.** Start the diesel immediately, so it is running before the battery runs out at minute 15. After that, supply must come from:
>
> - gas headroom: 30 MW
> - diesel: 40 MW
> - total: **70 MW**
>
> With the 20 MW still shed, the gap is 60 MW, so it is covered with 10 MW to spare, and secondary control can bring frequency back to 50 Hz. Reconnecting all 20 MW would raise the gap to 80 MW, leaving the island **10 MW short**.
>
> **The lesson:** restoring frequency is not the same as restoring normal security. The island still has little margin for another loss.
