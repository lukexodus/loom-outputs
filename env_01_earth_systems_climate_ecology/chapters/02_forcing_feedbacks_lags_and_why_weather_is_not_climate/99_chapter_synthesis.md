## Chapter 2 Synthesis: Forcing, Feedbacks, Lags, and Why Weather Is Not Climate

The chapter is one story. Something **pushes** the energy budget, loops **amplify or damp** the response, the ocean **delays** it, and weather **wobbles** around the moving result.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    CO2["More CO2"] --> HIGH["Heat escapes from higher, colder air"]
    HIGH --> OUT["Less heat escapes to space"]
    OUT --> F["Positive forcing F"]
    OTHER["Changes in haze or land brightness"] -->|"push of either sign"| F

    F --> N["Energy imbalance N = F - λΔT"]
    N --> OCEAN["Ocean and surface gain heat"]
    CAP["Heat capacity"] -->|"sets the pace"| OCEAN
    OCEAN --> T["Temperature change ΔT"]

    T --> IR["More infrared emitted"]
    IR -->|"balancing: shrinks N"| N
    T --> AMP["More water vapour, less ice"]
    AMP -->|"reinforcing: adds to N"| N

    T --> FLOOR["Shifted long-run climate"]
    FLOOR --> DAY["Weather on a particular day"]
    WOB["Internal wobble"] --> DAY
    FLOOR --> ODDS["Changed odds of crossing a threshold"]
    WOB -->|"spread of values"| ODDS
    BASE["Chosen baseline years"] -->|"changes the quoted number"| QUOTE["Reported warming"]
    FLOOR --> QUOTE
```

### Side-by-Side Discrimination Table

| Confusable pair (A vs B) | Use A when... | Use B when... | Failure mode |
| --- | --- | --- | --- |
| **Forcing** vs **feedback** | A change from outside the loop starts the push | Warming itself triggers the push | Adding a feedback to F instead of letting it change λ |
| **Forcing** vs **warming** | You are sizing the nudge, in W/m² | You are describing the temperature response, in °C | Reading 3.9 W/m² as 3.9 °C |
| **Reinforcing** vs **balancing** | The return push goes with the change | The return push opposes it | Reading "positive" as "good," or "reinforcing" as "runaway" |
| **Transient** vs **equilibrium** warming | The imbalance is not yet zero | The imbalance has reached zero | Treating F ÷ λ as a forecast for a particular year |
| **Restoring strength (λ)** vs **heat capacity** | You ask how far temperature will go | You ask how fast it will get there | Saying a bigger ocean means less final warming |
| **Weather** vs **climate** | You mean one time and place | You mean long-run averages, spread and tallies | Using one cold week to test a long-run trend |
| **Forced change** vs **internal wobble** | A changed energy budget shifts the floor | Heat moving within the system causes ups and downs | Picking a short window that starts on a warm spike |
| **Shift in average** vs **change in odds** | You ask how far the typical value moved | You ask how often a threshold is crossed | Reading "4.5 times as likely" as "4.5 degrees hotter" |

### Interleaved Practice Set

The numbers below are made up for practice. Use λ = 1.3 W/m² per °C unless told otherwise.

> [!question] 1. The quiet decade  
> A forcing has been held at +2.6 W/m². The measured imbalance is now +1.3 W/m². The last five years showed no rise in surface temperature, so a friend says, "Warming has finished."
>
> How much warming has happened, how much is still to come, and is your friend right?

> [!check]- Answer & Why
>
> - Final warming: 2.6 ÷ 1.3 = **2.0 °C**.
> - Still to come: 1.3 ÷ 1.3 = **1.0 °C**.
> - So warming so far is **1.0 °C**.
>
> Your friend is not right. An imbalance above zero means the system is still gaining heat. Five flat years at the surface can come from internal wobble, such as more heat moving into the ocean for a while. The energy budget is the better check.

> [!question] 2. A stronger loop  
> CO2 doubles, giving F = +3.9 W/m². New evidence suggests a reinforcing feedback is stronger than assumed, so λ is 1.0 instead of 1.3. A classmate says, "That adds 0.3 W/m² of forcing, so warming rises by about 0.2 °C."
>
> Find the error. Then compare with the case λ = 1.6.

> [!check]- Answer & Why  
> The loop is a **feedback**, so it changes λ, not F. Its push also grows as temperature rises, so it is not a fixed 0.3 W/m².
>
| λ (W/m² per °C) | ΔT = 3.9 ÷ λ |
| --- | --- |
| 1.0 | 3.9 °C |
| 1.3 | 3.0 °C |
| 1.6 | about 2.4 °C |
>
> Weakening λ by 0.3 adds 0.9 °C. Strengthening it by 0.3 removes only about 0.6 °C. The range is lopsided, with the longer side on the warm end.

> [!question] 3. The snowy forest plan  
> A large tree-planting plan removes enough CO2 to give a push of −0.5 W/m². The trees also cover bright snow with dark leaves, giving +0.8 W/m².
>
> Does the plan warm or cool the planet, and by how much once settled? Why does removing CO2 count as a negative push at all?

> [!check]- Answer & Why  
> Net forcing is −0.5 + 0.8 = **+0.3 W/m²**, a warming push. Once settled, ΔT = 0.3 ÷ 1.3, or about **+0.23 °C**.
>
> Less CO2 lets heat escape from a lower, warmer level. More heat leaves for space, which on its own pushes toward cooling. Here the darker surface outweighs it. This result depends on the location and numbers, so it does not show that tree planting in general causes warming.

> [!question] 4. Only 1.2 degrees  
> In one town, 4 of every 100 summer days in 1951–1980 were above 35 °C. In the last decade it was 18 of every 100. Summers there are 1.2 °C warmer than in 1850–1900. A columnist writes: "It is only 1.2 degrees, and last Tuesday's 36 °C could have happened anyway."
>
> What should you say?

> [!check]- Answer & Why
>
> - Days above 35 °C became 18 ÷ 4 = **4.5 times as frequent** as in 1951–1980. A modest shift in the average can greatly change how often a high threshold is crossed.
> - Tuesday could indeed have happened before. That does not mean the odds stayed the same.
> - The two statements use different baselines (1850–1900 and 1951–1980), so do not treat the 1.2 °C as the shift that produced the 4.5.
> - The counts show that the frequency changed. Saying how much of that change comes from climate change needs an attribution study that compares the odds with and without human forcing.

### Novel Transfer Challenge

> [!question] The sunshade that stops  
> Imagine a planet where greenhouse gases give +3.9 W/m² of forcing. For many decades, people have sprayed reflective particles high in the air, giving −2.6 W/m². Assume temperature has fully settled. Then spraying stops, and the particles fall out within about two years.
>
> 1. How much warming was there while spraying continued?
> 2. What is the imbalance just after the particles are gone?
> 3. How much warming is now in the pipeline?
> 4. The first winter afterwards is unusually cold. Does that show the sunshade did nothing?
> 5. What would you expect to happen to the number of very hot days?

> [!check]- Answer & Why
>
> 1. Net forcing was 3.9 − 2.6 = +1.3 W/m², so ΔT = 1.3 ÷ 1.3 = **1.0 °C**.
> 2. Forcing is now +3.9, while warming is still about 1.0 °C. So N = 3.9 − (1.3 × 1.0) = **+2.6 W/m²**.
> 3. Pipeline warming is 2.6 ÷ 1.3 = **2.0 °C**, for a total of 3.0 °C at equilibrium. The ocean sets how fast this arrives, so it does not all appear when the particles vanish. It would still come much faster than under a slow, gradual rise in forcing, because the whole step arrives within about two years.
> 4. No. One winter is weather. Check the long-run trend and the energy budget.
> 5. Very hot days would likely become **more frequent** as the climate floor rises. To say "how many times more," you need a threshold, place, season, comparison period and the spread of temperatures.
>
> **The big idea:** the sunshade offset part of the forcing without removing the greenhouse gases. The particles lasted only a short time, while much of the added CO2 stays for centuries. A steady temperature can therefore hide a large push.
