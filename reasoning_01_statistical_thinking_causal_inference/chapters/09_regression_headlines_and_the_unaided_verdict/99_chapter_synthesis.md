## Chapter 9 Synthesis: Regression Headlines and the Unaided Verdict

A headline hands you a slope and a story. Your job is to separate the two, test the story against its rivals, and say how sure you are.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Headline with a slope or effect"] --> B["State the claim as worded"]
    B --> C["Read the slope: people who differ in X differ in average Y"]
    C --> D{"Does the line fit the claim?"}
    D -->|"Outside the data"| E["Extrapolation"]
    D -->|"Wrong shape"| F["Bend forced straight"]
    D -->|"One far point"| G["Outlier pull"]
    C --> H{"What else could make this pattern?"}
    H --> I["Confounder: X ← Z → Y"]
    H --> J["Backward arrow: Y → X"]
    H --> K["Filter or collider: X → Z ← Y"]
    H --> L["Luck: few cases or many tries"]
    I --> M["Adjust: compare within slices of Z"]
    M --> N["Still open: crude measures and omitted variables"]
    H -.->|"Do not mistake for a rival"| O["Mediator: X → Z → Y is part of the effect"]
    E --> P["Weigh each flaw: direction and size"]
    F --> P
    G --> P
    J --> P
    K --> P
    L --> P
    N --> P
    Q["Random assignment of X"] -.->|"Guards against"| I
    Q -.->|"Guards against"| J
    P --> R["Verdict: confidence, limits, what would change it"]
```

### Side-by-Side Discrimination Table

| Confusable pair | How to tell them apart | What to do | Failure if you swap them |
| --- | --- | --- | --- |
| **Confounder vs. mediator** | Does Z affect X, or does X affect Z? | Hold a confounder. Leave a mediator free if you want the whole effect. | Holding a mediator can erase part of a real effect. |
| **Confounder vs. collider** | Do the arrows leave Z, or point into it? | Hold the confounder. Leave the collider alone. | Holding or filtering on a collider can create a link that was not there. |
| **Confounder vs. backward arrow** | Is a third thing driving both, or is Y driving X? | Adjust for the third thing. For direction, check timing or design. | Adding controls and believing direction is now settled. |
| **Crude measure vs. omitted variable** | Was it recorded too roughly, or left out? | Ask for finer measurement, or for the missing variable. | Reading "controlled for" as "gone." |
| **Extrapolation vs. forced-straight bend** | Is the claim outside the X range, or is the pattern curved inside it? | Check the range, then the shape. | Trusting a line because its slope is precise. |
| **Noise vs. bias** | Would more data collected the same way shrink it? Noise yes, bias no. | Get more data for noise. Change the collection or design for bias. | "The sample is huge, so it's right." |
| **Cannot tell vs. fails** | Is a rival merely open, or does the evidence break the claim as worded? | Name the open rival, or name the break. | Treating a flaw as proof of the opposite. |

### Interleaved Practice Set

> [!question] Problem 1: The gym headline  
> A company surveys 500 employees. Gym visits range from 0 to 4 per week. Overall, each extra weekly visit goes with **1.1 fewer** sick days per year. Sliced by age:
>
> - Under 40 (300 people): 0.2 fewer sick days per visit
> - 40 and over (200 people): 0.6 fewer sick days per visit
>
> The headline says: "Go 10 times a week and cut 3.6 sick days."
>
> Weight the slices by group size. Where does 3.6 come from, and what is wrong with the headline?

> [!check]- Answer & Why  
> **Adjusted slope:** $(300 \times 0.2 + 200 \times 0.6) / 500 = 0.36$ fewer sick days per visit. The headline multiplied this by 10.
>
> - **Confounding:** the slope shrank from 1.1 to 0.36, about two thirds smaller, once age was held. Other variables, such as existing health, may shrink it further.
> - **Backward arrow:** sick people may skip the gym.
> - **Hidden variation:** one combined number hides that the slope differs between the two age groups.
> - **Extrapolation:** nobody in the data went more than 4 times.
> - **Wording:** "go and cut" promises a personal change. The data compare different people.
>
> **Verdict:** the association is supported in this survey. The causal claim is **cannot tell** (open rivals: prior health and reverse direction). The 10-visit figure is unsupported.

> [!question] Problem 2: The app that "does nothing"  
> A trial randomly assigns 200 people to an exercise app and 200 to no app. Only 120 app users and 180 controls return for the final blood pressure reading.
>
> Among returners, the app group is 8 mmHg lower. An analyst then "controls for minutes exercised during the trial," the gap falls to 1 mmHg, and reports: "The app has no real effect."
>
> Judge both the 8 and the 1.

> [!check]- Answer & Why  
> **The 1 mmHg:** exercise minutes are a likely **mediator** (app → exercise → blood pressure). Holding them removes the very route the app is supposed to work through. "No real effect" does not follow.
>
> **The 8 mmHg:** assignment was random, but the returners are not a random remainder. Dropout was $80/200 = 40\%$ with the app and $20/200 = 10\%$ without. If less motivated or less healthy people quit the app, the benefit is **inflated**. That direction is an assumption to check, and the size is unknown from this report.
>
> **Verdict:** the app may well help, with low to moderate confidence in the size. Follow-up readings from the 100 missing people could change this.

> [!question] Problem 3: The burnout flag  
> A one-time questionnaire flags students for burnout. It catches 90% of true cases and correctly clears 90% of non-cases. About 2% of 1,000 students are truly burned out. All flagged students get counselling, and their average score improves a month later.
>
> The school announces: "Our 90% accurate tool finds burnout, and counselling fixes it."
>
> Judge each claim separately.

> [!check]- Answer & Why  
> **Claim 1, the flag:**
>
> - True cases: 20, of which **18** are flagged.
> - Non-cases: 980, of which **98** are flagged.
> - Share of flags that are real: $18/116 \approx 16\%$.
>
> The tool does pick out a higher-risk group (16% against 2%). Still, most flagged students do not have burnout, so a flag should lead to a closer check, not a label.
>
> **Claim 2, counselling:** students were chosen for having high scores. Some had a bad week and would score lower next time anyway (**drifting back**). There is no comparison group.
>
> **Verdict:** **cannot tell** whether counselling worked. It could help. Randomly ordering who gets counselling first, among flagged students, and comparing after a month would test it, as long as waiting is safe and urgent cases are seen at once.

> [!question] Problem 4: Streetlights and theft  
> Across 12 barangays, more streetlight spending goes with fewer thefts ($p = 0.04$). One barangay spends five times more than any other and has very little theft. Without it, the line is nearly flat. Theft was one of 20 outcomes checked.
>
> The report says: "Every barangay should double its lighting budget."

> [!check]- Answer & Why
>
> - **Outlier pull:** one far-out point is producing most of the slope.
> - **Luck:** if all 20 outcomes had no real link and the tests were independent, the chance of at least one $p < 0.05$ would be $1 - 0.95^{20} \approx 64\%$.
> - **What else:** the big spender may also have more patrols or wealthier residents.
> - **Travel:** "every barangay should double" reaches past what one unusual place can show, and it ignores cost.
>
> **Verdict:** the recommendation is **unsupported**. This does **not** show that lights are useless. A trial across many barangays, with theft named in advance as the outcome, could change the verdict.

### Novel Transfer Challenge

> [!question] The farm hotline  
> A rice advisory hotline has 800 registered farms. At season's end, 650 report their harvest. Calls per farm range from 0 to 8.
>
> Each extra call goes with a **0.1 ton per hectare lower** yield ($p < 0.001$), after controlling for farm size and total pesticide spending over the season.
>
> The headline says: "Hotline advice hurts: farmers who call 10 times lose a ton."
>
> 1. What is the strongest rival story, and which way does it push?
> 2. Is pesticide spending a good control?
> 3. What about the 150 missing farms?
> 4. Give your verdict and one study that could change it.

> [!check]- Answer & Why  
> **1. Strongest rival:** pest or disease trouble leads to more calls **and** lower yields. This is a common cause. Put another way, a poor crop prompts the calls, not the reverse. It pushes the slope **downward**, and could even hide a helpful effect. The report cannot tell us how large this push is.
>
> **2. Pesticide spending:** it is measured over the whole season, so it plays mixed roles.
>
> - Spending driven by pests is a rough stand-in for pest trouble, so holding it helps only partly.
> - Spending that follows hotline advice is a **mediator**, so holding it removes part of the advice's effect.
>
> A better control is pest pressure measured **before** the first call.
>
> **3. Missing farms:** 150 of 800 is about 19%. If failed crops went unreported, the direction of the distortion depends on how often those farms called. Frequent callers would make the slope steeper once included. Non-callers would flatten or even reverse it. The hotline should have their call logs, so this can be checked.
>
> **4. Verdict:**
>
> - **Association:** holds among reporting farms. The tiny p-value makes pure luck an unlikely explanation, but does nothing about bias.
> - **"Advice hurts":** **cannot tell**. Pest trouble remains an open rival.
> - **"10 calls lose a ton":** unsupported. It goes beyond the 8-call range and turns a between-farm comparison into a personal loss.
>
> **A study that could change it:** randomly invite some farms to use the hotline, then compare **all invited** with **all not invited**, including failed harvests. This tests the effect of the invitation, not of each extra call. It works only if invited farms actually call noticeably more.

**One line to carry out of the course:** *State the claim, name its strongest rival, weigh which way it pushes and how hard, then say how sure you are.*
