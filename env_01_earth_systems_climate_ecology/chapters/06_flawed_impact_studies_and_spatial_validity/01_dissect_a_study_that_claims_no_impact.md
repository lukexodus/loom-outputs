## Dissect a Study That Claims 'No Impact'

### Advance Organizer

**Where you are:** Chapter 6 of 9, on flawed impact studies. You already compare a world *with* a project to a world *without* it. Now you apply that test to environmental studies.

**Quick refreshers**

- **Additionality:** a project gets credit only for what would not have happened without it.
- **Weather is not climate:** single observations bounce around a level that can itself move.
- **Average and spread:** the average is the total divided by the number of values, and the spread is the highest value minus the lowest.

**New words**

- An **impact claim** is a statement about what a project *did* to something, such as "the road did not harm the frogs."
- A **survey** is one organised count, made with a stated method.

**The problem solved:** a report shows counts from before and after construction. You need to say what those two sets of numbers can and cannot tell you. All cases and numbers here are invented for teaching.

> [!question] Entry Prediction  
> A road is built beside a marsh. Frog counts averaged **40 per survey before** and **40 per survey after**. The report says, "The road had no impact on frogs."
>
> What did the road do? Choose one and write your reason: **(a)** nothing, **(b)** harmed the frogs, **(c)** helped them, **(d)** these counts cannot say.

> [!check]- Answer & Why  
> **(d).** The counts show that the number of frogs was the same at two times. The claim is about something else: how many frogs there would have been **without the road**. Nobody counted that. If you chose (a), keep your reason and test it against the figure below.

### Concrete-to-Abstract Model

#### Concrete: the marsh

| Period | Three yearly surveys | Average | Spread | Typical yearly rainfall |
| --- | --- | --- | --- | --- |
| Before road | 44, 36, 40 | 40 | 8 | 900 mm |
| After road | 38, 45, 37 | 40 | 8 | 1,300 mm |

The years after construction were much wetter. Frogs breed in pooled water, so extra rain *could* have raised frog numbers. If so, a road that did harm could be hidden behind a rise that never showed up.

#### Picture: one set of counts, three possible worlds

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 340" role="img" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>One set of frog counts fits three without-road worlds (svg_diagram)</title>  
<rect x="0" y="0" width="700" height="340" fill="`#ffffff`" />  
<text x="20" y="24" font-size="15" font-weight="bold" fill="`#111111`">Same counts, three worlds (svg_diagram)</text>  
<line x1="80" y1="300" x2="480" y2="300" stroke="`#333333`" stroke-width="1.5" />  
<line x1="80" y1="40" x2="80" y2="300" stroke="`#333333`" stroke-width="1.5" />  
<text x="30" y="144" font-size="13" fill="`#111111`">40</text>  
<text x="30" y="64" font-size="13" fill="`#111111`">60</text>  
<text x="30" y="204" font-size="13" fill="`#111111`">25</text>  
<text x="20" y="325" font-size="12" fill="`#111111`">frogs per survey</text>  
<line x1="300" y1="45" x2="300" y2="300" stroke="`#888888`" stroke-width="1.5" stroke-dasharray="3 4" />  
<text x="254" y="318" font-size="12" fill="`#111111`">road built</text>  
<text x="130" y="318" font-size="12" fill="`#111111`">before</text>  
<text x="450" y="318" font-size="12" fill="`#111111`">after</text>  
<line x1="150" y1="140" x2="465" y2="60" stroke="`#b03a2e`" stroke-width="2" stroke-dasharray="7 5" />  
<line x1="150" y1="140" x2="465" y2="200" stroke="`#1f618d`" stroke-width="2" stroke-dasharray="7 5" />  
<line x1="150" y1="140" x2="465" y2="140" stroke="`#111111`" stroke-width="3" />  
<circle cx="150" cy="140" r="6" fill="`#111111`" />  
<circle cx="465" cy="140" r="6" fill="`#111111`" />  
<circle cx="465" cy="60" r="6" fill="`#ffffff`" stroke="`#b03a2e`" stroke-width="2" />  
<circle cx="465" cy="200" r="6" fill="`#ffffff`" stroke="`#1f618d`" stroke-width="2" />  
<text x="480" y="56" font-size="13" fill="`#b03a2e`">World 1: 60 without road</text>  
<text x="480" y="74" font-size="13" fill="`#b03a2e`">road's effect = −20</text>  
<text x="480" y="136" font-size="13" fill="`#111111`">World 2: 40 without road</text>  
<text x="480" y="154" font-size="13" fill="`#111111`">road's effect = 0</text>  
<text x="480" y="198" font-size="13" fill="`#1f618d`">World 3: 25 without road</text>  
<text x="480" y="216" font-size="13" fill="`#1f618d`">road's effect = +15</text>  
<text x="150" y="128" font-size="12" fill="`#111111`">measured: solid line and filled dots</text>  
</svg>

The filled dots were measured. The hollow dots are *possibilities* that no one observed. World 2, where the report is right, is only one of them.

#### Abstract: the invariant

Name three quantities:

- $B$: the average **before** (measured)
- $O$: the average **observed** after, with the project (measured)
- $W$: the after-average in the world **without** the project (never observed)

The measured change is $C = O - B$. Add and subtract $W$, which leaves the total unaltered:

$$
O - B = (W - B) + (O - W)
$$

$$
C = A + E
$$

Here $A = W - B$ is the change that would have happened **anyway**, and $E = O - W$ is the project's **net effect**.

```mermaid
flowchart LR
    R["Other things that changed over time<br/>rain, heat, disease, human rules"] -->|"A: not measured"| C["Measured change<br/>C = A + E"]
    P["The project"] -->|"E: what the claim is about"| C
```

**The invariant:** before-and-after counts give you one number, $C$. That is one equation with two unknowns, so it cannot fix $E$.

This mixing of the project's effect with everything else that changed over the same time is called **before–after confounding** (to *confound* is to mix up).

It is the noisy-days idea again. Each count bounces like a day's weather, and the level underneath can move too. Three wet years are also not proof that the climate changed. They only need to differ from the earlier years to affect the frogs.

#### What would help

A **comparison site** is a place *without* the project, counted over the same period. It gives evidence about $A$. A study that has none has a **missing comparison site**. Which places qualify is the next unit's job.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the jetty and the crabs

A jetty (a landing platform for boats) is built on a shore. A campaigner says, "The jetty wiped out 30 crabs per survey."

| Period | Surveys | Average |
| --- | --- | --- |
| Before jetty | 84, 76, 80 | 80 |
| After jetty | 53, 47, 50 | 50 |

The after-years also had unusually hot seawater.

| Step | Do this | Why |
| --- | --- | --- |
| 1. State the claim | Project: jetty. Measured: crabs per survey. Claim: $E = -30$. | You cannot test a claim until you know which quantity it is about. |
| 2. Find $C$ | $50 - 80 = -30$, a 37.5% drop. | This is what the counts establish. The drop is large compared with spreads of 8 and 6, so it is unlikely to be only yearly bounce. |
| 3. List other changes | Hot seawater could lower crab numbers. | Anything that moves the count without the jetty belongs in $A$. |
| 4. Test $-30 = A + E$ | See the next table. | If several answers fit, the counts have not chosen among them. |
| 5. Look for a comparison | No shore without a jetty was counted. | Nothing in the study measures $A$. |
| 6. Give a verdict | **Unverifiable.** | A real drop is shown. Its cause is not. |

| Without-jetty average $W$ | $A = W - 80$ | $E = 50 - W$ | Meaning |
| --- | --- | --- | --- |
| 50 | −30 | 0 | Heat did it all |
| 80 | 0 | −30 | Campaigner is right |
| 35 | −45 | +15 | Heat did harm, jetty softened it |

**Evidence request:** crab counts from a shore with no jetty, in the same years, using the same method.

#### Your turn: the weir and the fish

A weir (a low wall across a river) is built. The developer says it had **no impact** on fish.

- **Step 1, done for you:** the claim is $E = 0$.
- **Step 2, done for you:** fish averaged 24 per survey before and 24 after, so $C = 0$.
- **Extra fact:** a fishing ban began in the same year as construction.

> [!question] Faded Steps 3–6  
> Write out: **(3)** the other change and which way it could push $A$; **(4)** two pairs of $(A, E)$ that fit, with different conclusions about the weir; **(5)** what is missing; **(6)** your verdict and one evidence request.

> [!check]- Answer & Why  
> **(3)** The ban could raise fish numbers, giving a positive $A$. The counts do not say by how much.
>
> **(4)** $0 = A + E$. One fit is $A = 0, E = 0$: the weir did nothing. Another is $A = +12, E = -12$: without the weir there would have been 36 fish, so the weir cost 12.
>
> **(5)** There is no comparison site, so $A$ is unmeasured.
>
> **(6)** **Unverifiable.** Request fish counts from a river stretch under the same ban with no weir, in the same years, using the same method. A flat line is informative only once you know whether it *should* have stayed flat.

#### Repair two tempting errors

**Error 1: "It changed after construction, so construction caused it."**  
"After" tells you the order of events. Heat, drought or disease also arrive after construction dates. In the crab case, a 30-crab drop fits a jetty effect of −30, 0 or even +15.

**Error 2: "Nothing changed, so there was no impact."**  
$C = 0$ means only that $E = -A$. The effect is zero *only if* nothing else would have moved the count. A project's harm and another factor's benefit can cancel exactly.

**Do not overcorrect.** "Unverifiable" does not mean "the claim is false" or "the project caused harm." It means this evidence cannot decide.

### Exit Check (Production & Transfer)

> [!question] Part 1: Explain the cause  
> In two or three sentences, and without copying the text above, explain why before-and-after counts cannot show what a project did, **whether they match or differ**.

> [!check]- Answer & Why  
> A strong answer has three links:
>
> 1. A project's effect is the difference between the world with it and the world without it.
> 2. Before-and-after counts both come from the real world, and the "before" count need not equal what the without-project world would show later.
> 3. So the measured change mixes the project's effect with whatever else changed. A zero change can hide effects that cancel, and a nonzero change can come from something else.
>
> If your answer says only "other factors exist," add *why that matters*: those factors make $A$ unknown, which leaves $E$ undetermined.

> [!question] Part 2: Dissect a new study  
> A solar farm is built on grassland.
>
> - Birds fell from **30 to 18** per survey. A critic says the panels removed 12.
> - Soil carbon stayed at **60 tonnes of carbon per hectare**. The developer says there was "no carbon impact."
> - The after-years were wetter than the before-years, and a bird disease spread through the region.
> - No grassland without panels was studied.
>
> For **each** claim, write $C$, two pairs of $(A, E)$ that disagree about the farm, a verdict and an evidence request.

> [!check]- Answer & Why
>
|  | Birds | Soil carbon (t C/ha) |
| --- | --- | --- |
| $C$ | −12 | 0 |
| One fit | $A = -12, E = 0$ (disease did it all) | $A = 0, E = 0$ (no effect) |
| Another fit | $A = 0, E = -12$ (critic is right) | $A = +4, E = -4$ (wet years would have added carbon, and the farm prevented it) |
| Verdict | Unverifiable | Unverifiable |
>
> **Evidence request:** bird counts and soil samples from grassland without panels, over the same years, with the same methods, including the same soil depth.
>
> **Why:** both claims skip $A$. The critic silently assumes $A = 0$, and so does the developer. The values +4 and −4 are illustrations of what *could* fit, not estimates. This is the "two worlds, one forest" test: stored carbon that stays level can still be less than what would otherwise have been there.

### Retention Anchors

**Core primitives**

- **Impact claim:** a statement about what a project did, which makes it a statement about two worlds.
- **Before–after confounding:** the project's effect is mixed with other changes over the same time.
- **Missing comparison site:** no place without the project was watched to give evidence about what would have happened anyway.

**Causal edges**

- Other changes → $A$ → measured change
- Project → $E$ → measured change
- $C = A + E$, so $C$ alone cannot give $E$

**Boundary conditions**

- Before-and-after counts are still useful: they estimate *what changed*. They do not, alone, show *why*.
- Counts carry their own bounce and counting error, so even $C$ is an estimate.
- Other evidence, such as a suitable comparison site, can narrow down $A$. The verdict can change when that evidence arrives.

**One line to keep:** ask not only "What changed?" but "Compared with what would have happened?"
