## Firebreaks: Herd Immunity and Control Layers

### Advance Organizer

**Goal.** Given an outbreak and a set of protections, you will work out how much immunity stops the growth, and whether several partial measures together can do the same job.

**What you already have.**

- $R$, the effective reproduction number, is the average number of people each case infects under current conditions. Above 1, cases grow. Below 1, they shrink. $R_0$ is that number when nobody is immune and nothing is being done.
- You can compare two numbers by subtracting (how many fewer) or by dividing (what fraction remains). Both matter here.

**Use this procedure when** an infection passes from one host to another and you have an estimate of $R_0$. It does not apply to illness that everyone catches from one shared source, such as a contaminated water tank.

> [!question] Entry Prediction  
> In a crowd with no immunity, each case of an illness infects 4 others. In one town, 80% of people are now immune, and one infected traveller arrives. Which happens?
>
> - **A.** Nobody in town can catch it.
> - **B.** Some people may catch it, but the chain tends to die out.
> - **C.** It spreads as before among the unprotected 20%.

> [!check]- Answer & Why  
> **B.** Of the 4 people the traveller would have infected, on average only 20% can catch it: $4 \times 0.20 = 0.8$. Each generation of cases is smaller than the one before, so the chain tends to fade.
>
> **A** is wrong because 20% of the town can still be infected. **C** is wrong because most of each case's contacts are now dead ends.

### Conceptual Why + Worked Example

#### The picture: a fire with too little to reach

Think of a forest fire in woodland where many patches have been cleared. A spark still lands, and nearby trees may still burn. But each burning tree has so few others within reach that the fire runs out.

<!-- tapestry-visual:start id=ch06.it06.v1 -->
![A forest with scattered cleared patches. A small fire burns a few adjacent trees and dies at the bare ground, while many healthy trees elsewhere remain unburned but could still burn.](Attachments/ch06_it06_v1.webp)
*Gaps do not have to surround every tree. They only have to leave each burning tree too few neighbours to reach.*
<!-- tapestry-visual:end id=ch06.it06.v1 -->

**How the analogy maps:** trees are people, cleared ground is immunity, and an unburned tree is someone who could still be infected.

**Where it breaks:** trees only ignite their neighbours and never move, while people travel and mix. A real firebreak can block a fire completely, but immunity only lowers the *average* number of new infections.

#### Susceptible fraction

A person is **susceptible** if they can still catch the infection. The **susceptible fraction**, written $s$, is the part of the population that is susceptible:

$$
s = \frac{\text{susceptible people}}{\text{all people}}
$$

Assume **even mixing**: every person is equally likely to meet every other person. Then a case's contacts are susceptible in the same proportion as the whole town, so

$$
R = R_0 \times s
$$

#### Worked Example 1: how much immunity is enough?

A town has 10,000 people. $R_0 = 4$, and 6,000 people are already immune.

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Find $s$ | $4{,}000 / 10{,}000 = 0.40$ | Only these people can carry the chain on. |
| 2. Find $R$ | $4 \times 0.40 = 1.6$ | Immune contacts are dead ends. |
| 3. Read it | 100 cases → 160 → 256 → about 410 | $R > 1$, so it grows by repeated multiplication. |
| 4. Set the target | $4 \times s < 1$, so $s < 0.25$ | Shrinking requires $R < 1$. |
| 5. Flip to immunity | immune share $> 0.75$ | Immune share is $1 - s$. |
| 6. Count the gap | $7{,}500 - 6{,}000 = 1{,}500$ | Just over 1,500 more people must become immune. |

Steps 4 and 5 work for any $R_0$ above 1. The result is the **herd immunity threshold**, the immune share above which $R$ falls below 1:

$$
R_0 \times s < 1 \;\Longrightarrow\; s < \frac{1}{R_0} \;\Longrightarrow\; \text{immune share} > 1 - \frac{1}{R_0}
$$

| $R_0$ | 2 | 4 | 10 | 15 |
| --- | --- | --- | --- | --- |
| Threshold | 50% | 75% | 90% | about 93% |

#### Vaccinated is not the same as immune

Suppose a vaccine is 90% effective. As a simplification, say it fully protects 90 of every 100 recipients and does nothing for the other 10.

To gain 1,500 immune people by vaccinating susceptible residents, you need $1{,}500 / 0.9 \approx 1{,}667$ vaccinations. Starting from a town with no immunity at all, the coverage needed would be

$$
\text{coverage} = \frac{\text{threshold}}{\text{effectiveness}} = \frac{0.75}{0.90} \approx 83\%
$$

**A real check with measles.** Under even mixing, one review puts the population immunity needed to stop measles at more than 92–94%. CDC reports that two doses are 97% effective. Dividing gives coverage of roughly 95–97%, close to the familiar target of at least 95% coverage with both doses. [pmc.ncbi.nlm.nih.gov +2](https://pmc.ncbi.nlm.nih.gov/articles/8482021)

#### Above the threshold, people still get sick

Return to the prediction: $R_0 = 4$ with 80% immune, so $R = 0.8$. Now let 100 infected travellers arrive over time. Call the total number of cases $T$, including the travellers. Each case leads to 0.8 more on average:

$$
T = 100 + 0.8\,T \;\Longrightarrow\; T = 500
$$

So about **400 residents still catch it**, in chains running 100 → 80 → 64 → 51 and onward toward zero. This assumes immunity levels stay about the same along the way.

The threshold promises that chains tend to shrink. It does not promise that any particular susceptible person is safe.

#### Layered transmission control

**Layered transmission control** means stacking several partial measures, where each removes a share of the transmissions that *remain*. If the measures work independently:

$$
R = R_0 \times s \times (1 - c_1) \times (1 - c_2) \times \dots
$$

Here $c_1$ is the share of transmissions that the first measure blocks.

#### Worked Example 2: no single measure is enough

The same town is at $R = 1.6$, and more vaccine is delayed. The percentages below are invented for practice.

| Measure | Blocks | $R$ if used alone |
| --- | --- | --- |
| Staying home when sick | 25% | $1.6 \times 0.75 = 1.2$ |
| Better ventilation | 20% | $1.6 \times 0.80 = 1.28$ |
| Testing and isolating | 20% | $1.6 \times 0.80 = 1.28$ |

Judged one at a time, each "fails." Now stack them:

```mermaid
flowchart LR
    A["Immunity only<br/>R = 1.6<br/>grows"] -->|"stay home: x 0.75"| B["R = 1.2<br/>grows"]
    B -->|"ventilation: x 0.80"| C["R = 0.96<br/>shrinks slowly"]
    C -->|"test and isolate: x 0.80"| D["R = 0.77<br/>shrinks faster"]
```

- **Why multiply:** ventilation can only block transmissions that staying home did not already block.
- **Why not add:** $25 + 20 + 20$ suggests a 65% cut. The true cut is $1 - (0.75 \times 0.80 \times 0.80) = 52\%$.
- **Ratio versus difference:** ventilation always leaves 0.80 of what it receives. Used first, it removes 0.32 from $R$. Used after staying home, it removes only 0.24. The relative effect is the same, but the absolute effect depends on the starting point.

A measure that is far from 100% effective can be the one that carries $R$ across 1.

### Faded Example

A boarding school has 2,000 students. $R_0 = 3$, and 800 are already immune. A vaccine is 80% effective, using the same all-or-nothing simplification.

> [!question] Fill in steps 2 to 5
>
> 1. **Current position (done for you):** $s = 1{,}200 / 2{,}000 = 0.60$, so $R = 3 \times 0.60 = 1.8$.
> 2. **Threshold:** $1 - 1/R_0 = $ ____, which means at least ____ immune students.
> 3. **Susceptible students to vaccinate to get there:** ____
> 4. **Only 250 susceptible students can be vaccinated (one dose each, 80% effective):** new immune total ____, new $R = $ ____
> 5. **Add two independent measures blocking 20% and 25%:** $R = $ ____. Does the outbreak shrink?

> [!check]- Answer & Why  
> 2. $1 - 1/3 \approx 66.7\%$. Two thirds of 2,000 is 1,333.3, so at least **1,334**. Round up, because rounding down leaves $R$ just above 1.  
> 3. The gap is $1{,}334 - 800 = 534$ immune students. Since only 80% of doses work, $534 / 0.8 = 667.5$, so **668** vaccinations.  
> 4. $250 \times 0.8 = 200$ newly immune, giving **1,000** immune. Then $s = 0.50$ and $R = 3 \times 0.50 = $ **1.5**. It still grows.  
> 5. $1.5 \times 0.80 \times 0.75 = $ **0.90**. It shrinks. Adding the cuts to get 45% would give 0.825, which overstates the protection.

### Boundary Conditions & Failure Modes

**1. Mixing is uneven.** A town of 10,000 is 80% immune overall ($R_0 = 4$, average $R = 0.8$). But one neighbourhood of 1,000 is only 50% immune and mostly mixes with itself. Inside it, $R$ is close to $4 \times 0.5 = 2$, and an outbreak can grow. A reassuring average can hide a pocket below the threshold.

**2. Layers share their failures.** Multiplying assumes independence. Suppose every transmission that ventilation would block is one that staying home already blocks. The two together then cut only 25%, leaving $R = 1.2$ instead of 0.96. This is the same problem as two tests that make the same errors.

**3. Protection is not all-or-nothing.** Immunity can fade, and some vaccines prevent severe illness better than they prevent passing the infection on. The threshold depends on how much *transmission* is blocked.

**4. Crossing the threshold mid-outbreak is not an instant stop.** People already infected go on infecting others. With $R$ just under 1, cases fall slowly and can still add up to many.

**5. Behaviour changes.** Rising cases can make people cautious, and falling cases can make them relax. This balancing loop moves $R$. If a layer that was holding $R$ below 1 is dropped, growth can resume.

**6. $R_0$ is an estimate.** It varies with crowding and contact habits, so a threshold calculated from it is approximate.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: district outbreak  
> A district has 50,000 people. $R_0 = 5$, and 45% are immune.
>
> - **a.** What is $R$ now?
> - **b.** How many more people must become immune to pass the threshold?
> - **c.** With a 90% effective vaccine, how many susceptible people must be vaccinated?
> - **d.** Only 10,000 susceptible people are vaccinated. Two measures blocking 30% and 25% are then added. Find $R$ if they are independent, and again if the 25% measure only blocks what the 30% measure already blocks.

> [!check]- Answer & Why
>
> - **a.** $s = 0.55$, so $R = 5 \times 0.55 = 2.75$.
> - **b.** The threshold is $1 - 1/5 = 80\%$, or 40,000 people. There are 22,500 immune, so just over **17,500** more are needed.
> - **c.** $17{,}500 / 0.9 \approx 19{,}444.4$, so **19,445**. Dividing by effectiveness accounts for doses that do not protect.
> - **d.** Vaccination adds 9,000 immune, giving 31,500, or 63%. So $R = 5 \times 0.37 = 1.85$.
>   - Independent: $1.85 \times 0.70 \times 0.75 \approx 0.97$. It shrinks, but only slowly, with little margin for error.
>   - Fully overlapping: $1.85 \times 0.70 \approx 1.30$. It grows.
>
> The conclusion flips on the independence assumption, so that assumption needs checking.

> [!question] Problem 2: transfer to a new setting  
> A computer worm spreads through an office of 500 machines. With no protection, each infected machine infects 8 others before it is caught. A security update fully protects a machine, and 80% have it. Assume the worm picks targets at random.
>
> A manager says: "At 80% updated, the worm can't spread. And the network filter blocks only 40% of attacks, so drop it."
>
> Evaluate both claims.

> [!check]- Answer & Why  
> **First claim: wrong.** The threshold is $1 - 1/8 = 87.5\%$, or at least 438 machines. At 80%, $R = 8 \times 0.20 = 1.6$, so the worm grows without other defences. Even above 87.5%, the machines without the update could still be infected.
>
> **Second claim: wrong.** With the filter, $R = 1.6 \times 0.60 = 0.96$, so the outbreak shrinks. Without it, $R = 1.6$ and it grows. A 40% measure is what makes the difference here.
>
> **What to check next:** whether the machines without the update are clustered in one department, and whether the filter still works on attacks sent from inside the office. Either problem could push the real $R$ above 1.

### Retention Anchors

**Decision triggers**

- "What share must be immune?" Use $1 - 1/R_0$.
- "What share must be vaccinated?" Divide the threshold by effectiveness. An answer above 100% means vaccine alone cannot do it.
- "Are these partial measures enough?" Multiply $R$ by what each one *lets through*, then compare with 1.

**Invariants**

- $R = R_0 \times s$ under even mixing.
- The line that matters is $R = 1$.
- Each independent layer multiplies. It does not subtract its percentage from the original total.

**Error traps**

| Trap | Correction |
| --- | --- |
| "Above the threshold, nobody can catch it." | Chains tend to shrink, but susceptible people can still be infected. |
| "It isn't 100% effective, so it's useless." | A partial cut can move $R$ from above 1 to below it. |
| "80% vaccinated means 80% immune." | Adjust for effectiveness, and count immunity from past infection separately. |
| "The average is above the threshold, so we're fine." | Look for under-protected groups that mix among themselves. |
| "25% plus 20% is a 45% cut." | $0.75 \times 0.80 = 0.60$ remains, so the cut is 40%, assuming independence. |
