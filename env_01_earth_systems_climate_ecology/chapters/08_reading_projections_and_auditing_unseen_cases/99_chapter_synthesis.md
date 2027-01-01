## Chapter 8 Synthesis: Reading Projections and Auditing Unseen Cases

This chapter comes down to one habit: **find what a claim depends on before you judge it.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Scenario: an assumed emissions path"] --> B["Cumulative CO₂"]
    B --> C["Climate model: grid-box ledgers and stand-in rules"]
    C --> D["Ensemble: what varied, what stayed fixed"]
    D --> E["Projection: if, then, range, by when, above what"]
    X["Missing or weakly modelled processes"] -->|"may shift the result"| E
    X --> G["Storylines and possible thresholds"]
    E --> F["Local reading: match area, period, baseline, scale"]
    F --> H["A claim or proposed action"]
    G --> H
    H --> I["Audit: control, net effect, leakage, reversal"]
    I --> J["Verdict: confidence, reason, what would change it"]
    J --> K["Monitor against a trigger"]
    K -->|"revise the action"| H
    I -->|"net removal or release"| B
    M["New measurements and trends"] -->|"revise which ifs are plausible"| A
```

### Side-by-Side Discrimination Table

| Confusable pair (A / B) | Use A when... | Use B when... | Failure mode |
| --- | --- | --- | --- |
| **Projection / weather forecast** | Asking about long-run statistics under an assumed path | Asking what a particular day or the next few days will bring | One hot or mild season is treated as proof or disproof |
| **Scenario spread / model spread** | Emissions paths differ between runs | Models differ while the path is held the same | "The range is wide, so nobody knows anything" |
| **Model spread / natural-variability spread** | The model's physics or stand-in rules differ | Only the starting state is nudged | Close agreement among nudged runs is read as total certainty |
| **Change of baseline / change of climate** | Moving the zero mark to compare numbers | The temperature in the future period itself differs | A smaller number is read as a cooler future |
| **Global average / regional value** | Describing the planet as a whole | Describing a stated area that the data can resolve | The global number is pasted onto a town |
| **Average curve / individual run or storyline** | Summarising the centre of a group | Asking how sharp or severe one path could be | A smooth average hides sudden changes |
| **Temperature recovery / system recovery** | Asking whether warming has come back down | Asking whether ice, sea level or an ecosystem has returned | "Cooler again" is read as "everything restored" |
| **Before-and-after change / net effect** | Describing what happened at a site | Estimating what the action caused | All change is credited to the intervention |
| **Unverifiable / false** | Evidence cannot settle the claim | Evidence contradicts the claim | A weak claim is "disproved" without evidence |

### Interleaved Practice Set

All cases below are invented for practice. Commit to an answer before opening each check.

> [!question] Problem 1: Two reports and one town  
> Both reports describe **global** warming for 2041–2060 under the same scenario.
>
> - Report A: 2.0 °C above 1850–1900
> - Report B: 1.1 °C above 1995–2014
>
> Globally, 1995–2014 was about 0.85 °C warmer than 1850–1900.
>
> A councillor says: "Report B is more optimistic. And our 10 km-wide town will warm by exactly 1.1 °C, as this 1 km map confirms." The map was drawn from a model with 100 km grid boxes. Audit the statement.

> [!check]- Answer & Why  
> **The reports roughly agree.** Moving A to B's baseline gives 2.0 − 0.85 = 1.15 °C, close to B's 1.1 °C. B starts counting from a warmer zero mark.
>
> **The town claim does not follow.** 1.1 °C is a global average, and places warm by unequal amounts. The town is also far smaller than one grid box.
>
> **The fine map is not enough on its own.** Ask how the 1 km detail was produced and whether it was tested against local observations. Small pixels can be drawn from coarse information.
>
> **A further trap:** do not use the global 0.85 °C offset to convert a regional figure. The offset must match the area and quantity.

> [!question] Problem 2: The smooth ramp  
> Four model runs track whether a certain ice feature has collapsed (0 = no, 1 = yes). Each run jumps from 0 to 1 in a single step: in 2040, 2050, 2060 and 2070. All four use the same model and emissions path, with nudged starting states.
>
> A summary says: "The collapse will be gradual, and since the runs share one model and path, uncertainty is small. If temperatures later fall, the ice will return."
>
> Find the three errors.

> [!check]- Answer & Why
>
> 1. **Gradual:** the average climbs in quarter steps (0.25, 0.5, 0.75, 1), but every run collapses suddenly. In 2055 the average is 0.5, yet no run is "half collapsed". Averaging made the ramp.
> 2. **Small uncertainty:** only the starting state was varied. This explores natural variability, not other model designs or emissions paths. The timing also differs by 30 years even so.
> 3. **The ice will return:** falling temperature does not guarantee recovery. The return threshold may differ from the collapse threshold (hysteresis). The summary gives no evidence either way.

> [!question] Problem 3: Run the ledger  
> Use $T \approx 1.2 + 0.45 \times$ (thousands of GtCO₂ emitted since 2020), with $T$ in °C above 1850–1900.
>
> - Path 1: 40 GtCO₂ per year, held constant from 2020 to 2050.
> - Path 2: starts at 40 and falls in a straight line to zero by 2050.
>
> (a) Estimate $T$ in 2050 for each path. (b) Test the claim "3 °C by 2050 is locked in."

> [!check]- Answer & Why  
> **(a)** Path 1: 40 × 30 = 1,200 GtCO₂, so $T \approx 1.2 + 0.45 \times 1.2 = 1.74$, about **1.7 °C**.
>
> Path 2: the average rate is 20, so the total is 600 GtCO₂ and $T \approx 1.2 + 0.45 \times 0.6 = 1.47$, about **1.5 °C**.
>
> **(b)** Reaching 3 °C needs (3 − 1.2) / 0.45 = 4 thousand GtCO₂ in 30 years. That is about 133 per year, more than three times Path 1. The claim fails this rough check by a wide margin.
>
> **Limits:** this shortcut does not separately handle other gases, and it gives a central estimate without a range. The paths look fairly close in 2050, but their gap would keep growing if Path 1 continued to emit.

> [!question] Problem 4: The mangrove claim  
> A 1-hectare planted plot went from 50 to 80 tonnes of carbon. A comparable unplanted plot went from 50 to 65 tonnes. Planting pushed fish ponds elsewhere, releasing 5 tonnes of carbon. The sponsor claims: "We permanently removed 30 tonnes."
>
> What is your estimate, and what would you monitor?

> [!check]- Answer & Why  
> **Net estimate:** (80 − 50) − (65 − 50) − 5 = 30 − 15 − 5 = **10 tonnes of carbon**.
>
> **Verdict:** "30 tonnes removed" is not supported. "Permanently" is unverified, since storms, clearing or rising seas could return carbon to the air.
>
> **Confidence:** low to moderate, because one pair of plots is weak evidence.
>
> **Monitor:** carbon stock, tree survival and nearby land clearing on a stated schedule. An example trigger: if the planted plot's advantage over the control falls to 5 tonnes or less, leakage cancels the gain, so revise the claim. More paired plots could raise or lower your confidence.

### Novel Transfer Challenge

> [!question] The glacier-fed city  
> A water utility relies on a river fed by a small mountain glacier. The glacier stores 600 million m³ of water. Each year, snow adds 10 million m³ and melt removes 25 million m³. (Treat melt as the glacier's only outflow.)
>
> The utility's proposal says:
>
> 1. "The average of our model runs shows steady meltwater until 2060, so we need no new storage."
> 2. "Last year's strong river flow confirms this."
> 3. "Planting trees upstream will increase river flow and cancel our emissions."
>
> Run the glacier ledger. Then give each claim a verdict, a confidence grade, a deciding reason and evidence that would change your mind.

> [!check]- Answer & Why  
> **Ledger:** after one year, 600 + (10 − 25) × 1 = 585 million m³. At constant rates the store loses 15 million per year and lasts about **40 years**. After that, only the 10 million of new snow could flow out each year, a 60% drop from 25.
>
> This is a rough check, not a forecast. Warming could speed the loss. A shrinking glacier also has less surface to melt, which could stretch out the decline.
>
| Claim | Verdict | Confidence in verdict | Deciding reason | Would change my mind |
| --- | --- | --- | --- | --- |
| 1. Steady until 2060 | Not established | Moderate | The scenario and spread are missing. An average may hide early drops in some runs, and a small glacier may be poorly resolved by large grid boxes | Individual runs across several scenarios and models, using a glacier model tested on local measurements, that show steady flow |
| 2. One strong year confirms it | Not supported | High | One year is not a long-run statistic. High flow could even come from faster loss of stored ice | A long record separating rain, snowmelt and ice melt, which could support a trend but not one year's "proof" |
| 3a. Trees increase flow | Doubtful | Moderate | Trees use water. The effect depends on species, soil, rainfall and location | Comparable planted and unplanted catchments showing higher flow with trees |
| 3b. Trees cancel emissions | Unverifiable | High | No emissions total, control, leakage estimate or reversal risk is given | A measured ledger showing net removal at least equal to emissions over a stated period |
>
> **Decision:** do not rule out new storage on this evidence. That does not prove a reservoir is the best answer. Compare it with options such as cutting demand, monitor glacier volume and river flow, and set a trigger for action early enough to build before supply falls short.
