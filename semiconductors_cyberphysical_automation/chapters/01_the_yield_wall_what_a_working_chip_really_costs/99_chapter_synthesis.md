## Chapter 1 Synthesis: The Yield Wall: What a Working Chip Really Costs

The chapter in one line: **you pay for the whole wafer, but you earn only from the dies you can sell.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Die area A"] --> G["Gross dies per wafer"]
    W["Round wafer and edge loss"] --> G
    A --> H["Average killer defects per die: A x D"]
    D["Defect density D"] --> H
    R["Ramp: causes found and fixed"] -->|lowers| D
    H --> Y["Simple yield estimate: e to the power of -AD"]
    C["Clustered defects"] -->|usually raises yield above estimate| AY["Actual flawless yield"]
    Y --> AY
    S["Design weak spot"] -->|caps| AY
    AY --> SY["Sellable yield"]
    F["Spares and binning"] -->|rescue dies| SY
    F -->|spares add area| A
    G --> N["Sellable dies per wafer"]
    SY --> N
    P["Wafer price"] --> K["Cost per sellable die"]
    N --> K
    Q["Claim audit: die size, date, meaning of good"] -.tests.-> SY
```

Larger area hurts twice: fewer dies fit on the wafer, **and** a smaller fraction of them work.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | What goes wrong if you mix them |
| --- | --- | --- | --- |
| **Gross dies** vs **sellable dies** | Asking how many rectangles fit | Working out cost per chip | Cost looks far too low |
| **Flawless yield** vs **sellable yield** | Judging how often dies escape killer defects | Counting everything you can sell, including rescued dies | A looser definition looks like a cleaner factory |
| **Defect density $D$** vs **yield $Y$** | Comparing how clean two processes are | Predicting the working share for one die size | A small-die line looks better only because its die is small |
| **Spare** vs **binning** | An extra block can replace a failed one | A die with a disabled part can sell as a lesser product | You count extra area that isn't there, or income with no buyer |
| **Random** vs **clustered defects** | Hits land independently: use $e^{-AD}$ as the estimate | Hits bunch together: check measured data | The simple curve usually predicts too low a yield |
| **Random defects** vs **design weak spot** | Cleaning the line should help | Failures follow particular layout shapes | You spend on cleaning while yield stays capped |
| **Launch yield** vs **mature yield** | Planning early volume and cost | Planning after causes have been removed | A dated number gets treated as permanent |

### Interleaved Practice Set

> [!question] 1. "Four times the silicon, four times the cost"  
> A 300 mm wafer costs $10,000 and $D = 0.2$ killer defects per cm². A colleague says a 400 mm² die will cost four times as much per good die as a 100 mm² die. Test the claim. Assume no spares or binning, use
>
> $$
> \text{Gross dies} \approx \frac{\pi (d/2)^2}{A} - \frac{\pi d}{\sqrt{2A}}
> $$
>
> and round gross dies down.

> [!check]- Answer & Why
>
|  | 100 mm² | 400 mm² |
| --- | --- | --- |
| Gross dies | 640 | 143 |
| Yield $e^{-AD}$ | $e^{-0.2} \approx 81.9\%$ | $e^{-0.8} \approx 44.9\%$ |
| Good dies (average) | about 524 | about 64 |
| Cost per good die | about $19.08 | about $155.63 |
>
> The ratio is about **8.2 times**, not 4. Gross dies fall by about 4.5 times because of edge loss, and yield falls by another factor of about 1.8. The two effects multiply.

> [!question] 2. Which line is cleaner?  
> Line A reports 90% yield on a 100 mm² die. Line B reports 75% on a 400 mm² die. A manager picks Line A as the cleaner one. Do you agree? State what you must assume.

> [!check]- Answer & Why  
> **No. On these figures, Line B is cleaner.** Rearrange $Y = e^{-AD}$ to get $D = -\ln Y / A$.
>
> - Line A: $D = -\ln(0.90)/1 \approx 0.105$ per cm²
> - Line B: $D = -\ln(0.75)/4 \approx 0.072$ per cm²
>
> At 100 mm², Line B would be expected to yield $0.75^{1/4} \approx 93\%$.
>
> **Assumptions:** both figures count flawless dies, both are from comparable dates, and defects are random and independent. If either figure includes binned dies, the comparison is not valid.

> [!question] 3. Is the spare worth it?  
> A wafer costs $9,000. A spare block makes the die larger, so fewer dies fit.
>
| Design | Gross dies | Sellable yield at launch | Sellable yield when mature |
| --- | --- | --- | --- |
| No spare | 200 | 50% | 90% |
| With spare | 180 | 70% | 92% |
>
> Which design gives the lower cost per sellable die at each stage?

> [!check]- Answer & Why
>
| Design | Launch | Mature |
| --- | --- | --- |
| No spare | $9,000 ÷ 100 = **$90.00** | $9,000 ÷ 180 = **$50.00** |
| With spare | $9,000 ÷ 126 = **$71.43** | $9,000 ÷ 165.6 = **$54.35** |
>
> The spare **wins at launch and loses when mature**. Early on, there are many dies to rescue. Later, there are few, but every wafer still gives up 20 die positions to the extra area. Switching designs may bring its own one-time cost, so decide using the expected volume at each stage.

> [!question] 4. Two surprises on the factory floor  
> **(a)** A line yields 82% on 100 mm² dies. On the same line, 400 mm² dies yield 55%. What did the simple model predict, and what might explain the gap?
>
> **(b)** On another product, engineers halve the particle defect density, yet yield barely moves. Failures keep appearing at the same layout shape. What should they do?

> [!check]- Answer & Why  
> **(a)** The prediction is $0.82^4 \approx 45\%$. The measured 55% is higher. **Clustering** is a likely explanation: several defects pile onto the same die, so fewer dies are hit overall. Check the defect locations before concluding this, and confirm that "good" means the same thing for both products.
>
> **(b)** This points to a **design-related failure**. Change the layout shape, or the process step that struggles to print or build it. More cleaning lowers random defects but does not remove this cause.

### Novel Transfer Challenge

> [!question] The television panel line  
> A factory cuts display panels from rectangular glass sheets measuring 1.5 m × 1.8 m. Each sheet costs $900 to process. The sheet can be cut, with no waste, into either:
>
> - **2 large panels** of 1.35 m² each, or
> - **6 small panels** of 0.45 m² each.
>
> Killer defects (a break that ruins the whole panel) average 0.4 per m², landing randomly and independently.
>
> 1. Find the cost per good panel for each size.
> 2. A redundant wiring design would rescue 60% of otherwise dead panels. It raises the sheet cost to $1,000 and does not change how many panels fit. For which size does it matter?
> 3. A supplier claims "95% yield on large panels." What do you ask?

> [!check]- Answer & Why  
> **1. Without redundancy**
>
|  | Large | Small |
| --- | --- | --- |
| Yield | $e^{-0.54} \approx 58.3\%$ | $e^{-0.18} \approx 83.5\%$ |
| Good panels per sheet | about 1.17 | about 5.01 |
| Cost per good panel | about $772 | about $180 |
>
> The large panel has 3 times the area but costs about **4.3 times** as much per good panel. You don't need the round-wafer edge term here, because these rectangles fill the sheet exactly.
>
> **2. With redundancy**
>
> Sellable yield = clean share + 60% of the dead share.
>
|  | Large | Small |
| --- | --- | --- |
| Sellable yield | about 83.3% | about 93.4% |
| Cost per sellable panel | about $600 | about $178 |
>
> It saves about $172 per large panel but only about $1 per small panel. Redundancy pays when there is enough failure to rescue. The small-panel gain is so slim that a slightly lower rescue rate would erase it.
>
> **3. Questions for the supplier**
>
> - **What size?** Is "large" the same 1.35 m²?
> - **What date?** Is this launch, mature or a forecast?
> - **What counts as good?** Does it include repaired or lower-grade panels?
>
> At $D = 0.4$, even the redundant design reaches only about 83%. A flawless yield of 95% would need $D \approx 0.038$ per m², roughly a tenth of yours. That is possible on a different line, but it needs evidence.
>
> **What carries over:** area, defect density, rescue methods and the definition of "good" still drive cost. The wafer's shape formula does not carry over.
