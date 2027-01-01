## Chapter 7 Synthesis: Tipping Points, Hysteresis, and Non-linear Recovery

The chapter in one line: **stress can weaken a system's pull back, a shock or further stress can move it into another state, and the way back may differ from the way out.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    CL["Climate envelope and history<br/>shape which states can occur"] --> A["Current state<br/>(one valley)"]
    S["Slow, rising stress"] --> W["Weaker pull back<br/>resilience shrinks"]
    A --> W
    W --> E["Possible early warnings<br/>slower recovery, wider swings"]
    W --> X{"Ridge crossed or<br/>valley gone?"}
    K["Sudden shock"] --> X
    X -- "No" --> R["Returns toward old state"]
    X -- "Yes" --> F["Reinforcing feedback<br/>carries the change"]
    F --> B["Alternative state"]
    B --> Q{"Test the return path"}
    D["Large stored stock,<br/>slow outflow"] --> Q
    Q -- "Retraces, perhaps late" --> P["Proportional or<br/>delayed recovery"]
    Q -- "Needs a deeper push" --> H["Hysteretic recovery"]
    Q -- "No feasible action<br/>within planning period" --> I["Irreversible on<br/>human timescales"]
    B --> L["Trace links:<br/>water, heat, carbon, species"]
    L --> RR["Rate likelihood, consequence<br/>and reversibility separately"]
    E --> RR
    H --> RR
    I --> RR
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when… | Use the second when… | Failure mode |
| --- | --- | --- | --- |
| **Amplifying** vs. **tipping** | A feedback makes a response bigger | The feedback can keep the change going by itself | Calling every feedback a tipping point |
| **Delay** vs. **hysteresis** | The system is slowly heading back along much the same path | Return needs the stress pushed further back than where it tipped | Treating slow recovery as proof of two states |
| **Hysteretic** vs. **irreversible on human timescales** | A feasible deeper push can restore it | Nothing feasible restores it within the stated period | Saying "gone forever" after one failed action |
| **Shock** vs. **stress** | A sudden shove moves the state | A lasting pressure changes the valleys themselves | Treating one storm or hot year as long-run change |
| **Current condition** vs. **resilience** | You describe where the system is now | You describe how big a shock it can absorb | "It looks fine, so it is safe" |
| **Early warning** vs. **proof of tipping** | Recovery slows or swings widen | A lasting shift and its self-maintaining loop are shown | Ignoring false alarms and missed tips |
| **Crossed** vs. **completed** | The change is now committed to continue | The change has finished playing out | "Nothing big has happened yet, so nothing was crossed" |
| **Avoided release** vs. **removal** | Carbon that would have escaped stays put | Carbon is taken out of the air and stays out | Counting protection or promised regrowth as removal |

### Interleaved Practice Set

All numbers below are invented for practice.

> [!question] 1. "We are back below the line"  
> A model shows a clear lake turning murky when phosphorus rises to 90 µg/L. On the way down, it clears only at 40 µg/L. The real lake is now murky at 60 µg/L. A manager says, "We are well below 90, so we just need to wait."
>
> What is the hysteresis gap? What is wrong with the claim, and what would you check next?

> [!check]- Answer & Why  
> **Gap:** 90 − 40 = **50 µg/L**.
>
> **The flaw:** at 60 µg/L the model allows both a clear and a murky state. The lake is already murky, so waiting at this level does not move it to the clear state in the model.
>
> **Check next:**
>
> - Is there field evidence for these thresholds, or were they typed into the program?
> - Could the delay come from phosphorus still leaving the mud?
> - Is something holding the murk in place, such as exposed grazers or fish stirring the bottom?
>
> Possible actions are lowering phosphorus further or breaking the loop. Both need testing on this lake.

> [!question] 2. Slow is not the same as stuck  
> A different lake stores 600 units of phosphorus in its mud. After inputs are cut, the store falls by a net 30 units each year. Plants are expected to return once the store reaches 300 units. After 4 years the lake is still murky, and a report says, "Recovery has failed because of hysteresis."
>
> Is that justified?

> [!check]- Answer & Why  
> **No.** After 4 years the store is 600 − (4 × 30) = **480 units**, still above 300. Reaching 300 takes (600 − 300) ÷ 30 = **10 years**, if the net loss stays steady.
>
> The result so far fits a **delay**. It does not rule out hysteresis. To test that, compare the conditions at which the lake lost its plants with the conditions at which it regains them.

> [!question] 3. The average has not moved  
> A reef's average coral cover has been steady for ten years. After disturbances of similar size, recovery used to take 4 months and now takes 9. The swings in coral cover have widened, but storms have also become stronger. The owner asks, "Will it tip next year?"
>
> What can you say?

> [!check]- Answer & Why
>
> - **Slower recovery** after similar disturbances is evidence that the pull back has weakened.
> - **Wider swings** are harder to read, because stronger storms could cause them on their own.
> - **A steady average** does not show steady resilience.
>
> You cannot name a year, or even confirm that a tip is coming. You can report a warning with its limits, rate likelihood over a stated time window, and rate consequence and reversibility separately. Uncertainty is a reason to record the unknowns and consider reducing stresses, not to leave the risk off the table.

> [!question] 4. Trees on the bog  
> A company wants to drain a treeless northern peatland, plant conifers, and sell the tree growth as a "guaranteed climate offset."
>
> Give your main objections.

> [!check]- Answer & Why
>
> - **Treeless ≠ degraded.** The open bog may be the healthy state for that water and soil.
> - **Draining** exposes stored peat to decay, which can release carbon for many years.
> - **The ledger:** tree growth minus peat and other losses gives the net carbon result. It could be a net release.
> - **Albedo:** dark conifers, especially where snow lies, can absorb more sunlight and add warming.
> - **"Guaranteed"** hides reversal risk from fire, pests or drought. Ask how large the buffer of reserve credits is.
> - **Recovery:** rewetting later may not bring back the old bog or its lost carbon on human timescales.

### Novel Transfer Challenge

> [!question] The bare seafloor  
> A rocky coast once had dense kelp forest. Predators sheltering in the kelp kept sea urchins in check. After fishing reduced the predators and a marine heatwave killed much of the kelp, urchins spread. The area is now "barren": hungry urchins eat young kelp, and the predators have little shelter.
>
> Invented study results: forest turns to barren above **12 urchins per m²**, and barren turns back to forest only below **3 per m²**. Today there are **7 per m²**.
>
> A group proposes planting kelp once and selling carbon offsets.
>
> 1. Name the loop holding the barren state.
> 2. Find the gap and say what 7 urchins per m² means.
> 3. Judge the plan.
> 4. State how you would rate the risk of losing the remaining forest nearby.

> [!check]- Answer & Why  
> **1. The loop:** urchins eat young kelp → little kelp → little shelter for predators → urchins stay numerous → young kelp gets eaten. Fishing adds pressure on the predators.
>
> **2. The gap:** 12 − 3 = **9 urchins per m²**. At 7, either state can exist, so history matters. This site is barren and is not expected to flip back through waiting at this density.
>
> **3. The plan:**
>
> - Planting once may fail if urchins eat the new kelp.
> - Options to test include removing urchins, protecting predators, and planting patches large enough to hold. Reaching below 3 is the study's route back. A big enough push at 7 *might* also work, but that needs a trial.
> - The heatwave was a shock. Long-run ocean warming is a separate stress that could make recovery harder.
> - For offsets, regrown kelp is not automatically removed carbon. Ask how much carbon is measured, where it goes, how long it stays out of the air, and what reversal buffer exists.
>
> **4. Risk rating:**
>
> - **Likelihood:** over a stated window, such as 10 years, using urchin counts, predator numbers, heatwave frequency and recovery after small disturbances.
> - **Consequence:** trace effects on fish, coastal livelihoods, carbon and neighbouring reefs, with a route and direction for each link.
> - **Reversibility:** note the measured gap and whether the actions needed are feasible.
> - **Unknowns:** list them, including whether the invented thresholds would hold at another site.
>
> **Why this matters:** an urchin count alone cannot tell you the state. You also need the history, the loop and the tested way back.
