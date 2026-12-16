## Controlling Flux and Predicting Perturbations in a Pathway

### Advance Organizer

**Where you are.** You can walk glycolysis step by step, and you know its ledger. Now you will predict what happens when something disturbs it.

**Prerequisite refreshers**

- **NAD⁺ regeneration (ch06.it04):** the GAPDH step needs empty electron carriers (NAD⁺), and fermentation empties the full ones (NADH) by passing their electrons to pyruvate.
- **Allostery (ch04.it06):** a molecule binding away from the active site can shift an enzyme toward a more active or less active shape.

**Problem solved.** A list of ten enzymes cannot tell you what a poison or a sprint will do. A **causal state machine** can: the *state* is the amount of each molecule, and each step is a rule that moves material from one amount to another. A **perturbation** is any outside change to those rules.

**Words used throughout**

| Term | Plain meaning |
| --- | --- |
| Intermediate (metabolite) | A molecule partway along the pathway |
| Flux | Amount passing through per unit time |
| Concentration | Amount sitting in a given volume right now |
| Steady state | Levels stay constant because inflow equals outflow |
| One-way step | So strongly downhill in the cell that it effectively never reverses |
| Near-equilibrium step | Runs fast both ways, so its two sides stay in a nearly fixed relationship |

| Short name | Full name |
| --- | --- |
| G6P, F6P | glucose-6-phosphate, fructose-6-phosphate |
| F1,6BP | fructose-1,6-bisphosphate |
| DHAP, GAP | the two three-carbon phosphates made by aldolase |
| 1,3BPG | 1,3-bisphosphoglycerate |
| 3PG, 2PG, PEP | 3-phosphoglycerate, 2-phosphoglycerate, phosphoenolpyruvate |
| PFK-1 | phosphofructokinase-1, the enzyme of step 3 |
| GAPDH | glyceraldehyde-3-phosphate dehydrogenase, step 6 |

---

> [!question] Entry Prediction  
> Write your answers down before reading on.
>
> 1. A poison stops GAPDH. Do F1,6BP and pyruvate go up or down?
> 2. You double the amount of PFK-1 in a cell. Does glycolytic flux double?

> [!check]- Answer & Why
>
> 1. **F1,6BP rises and pyruvate falls.** Material keeps arriving before the blocked step but cannot leave. After the block, material keeps leaving but is no longer replaced.
> 2. **Usually not.** Flux depends on the other steps too, and on how fast the cell is using ATP. You will compute this below.

---

### Concrete-to-Abstract Model

#### Grounded case: a muscle cell starts to sprint

Contraction suddenly splits ATP much faster. Glycolytic flux can rise a hundredfold or more, yet the ATP level falls only modestly. Something must sense a small change and produce a large response.

```mermaid
flowchart TD
    Glc["Glucose"] -->|"1 hexokinase: uses ATP, one-way"| G6P["G6P"]
    G6P <-->|"2 isomerase"| F6P["F6P"]
    F6P --> PFK{"3 PFK-1: uses ATP, one-way"}
    PFK --> FBP["F1,6BP"]
    FBP <-->|"4 aldolase, 5 isomerase"| TP["DHAP and GAP"]
    TP <-->|"6 GAPDH: NAD+ becomes NADH"| BPG["1,3BPG"]
    BPG <-->|"7 makes ATP"| PG3["3PG"]
    PG3 <-->|"8 mutase"| PG2["2PG"]
    PG2 <-->|"9 enolase"| PEP["PEP"]
    PEP -->|"10 pyruvate kinase: makes ATP, one-way"| PYR["Pyruvate"]
    PYR <-->|"11 NADH becomes NAD+"| LAC["Lactate"]
    INH["ATP, citrate"] -.->|"inhibit"| PFK
    ACT["AMP, ADP, F2,6BP"] -.->|"activate"| PFK
```

#### The valve at step 3: PFK-1 reads the energy state

PFK-1 has an **active site**, where F6P and ATP react, and separate **regulatory sites**, where signal molecules bind.

| Signal | What it is | Message | Effect on PFK-1 |
| --- | --- | --- | --- |
| ATP (high) | Also a substrate here | "Energy supply is ample" | Inhibits |
| Citrate | A six-carbon acid that builds up when later fuel use is well supplied | "No need to feed in more fuel" | Inhibits |
| ADP, AMP | ATP with one or two phosphates removed | "ATP is being spent" | Activate |
| F2,6BP | A signal molecule made by a separate side enzyme, **not** an intermediate of this pathway | "Regulatory order: run glycolysis" (important in liver, where hormones set its level) | Strongly activates |

How can ATP be both fuel and brake? The active site binds ATP tightly, so it is well supplied even at low ATP. The regulatory site binds ATP more weakly, so it fills only when ATP is high. A filled regulatory site favors the low-activity shape, which binds F6P poorly.

#### Why AMP is a sensitive alarm: a worked calculation

Cells have an enzyme (adenylate kinase) that keeps this reaction near equilibrium:

$$
2\,\text{ADP} \rightleftharpoons \text{ATP} + \text{AMP}, \qquad K = \frac{[\text{ATP}][\text{AMP}]}{[\text{ADP}]^2} \approx 1
$$

Use rounded, illustrative muscle values. The total of ATP + ADP + AMP stays at 5.55 mM.

| State | ATP (mM) | ADP (mM) | AMP (mM) |
| --- | --- | --- | --- |
| Rest | 5.00 | 0.50 | 0.05 |
| Working | 4.50 | 0.88 | 0.17 |

- ATP fell by **10%**.
- ADP rose by about **76%**.
- AMP rose about **3.4-fold**.

A small dip in a large pool becomes a large relative rise in a tiny pool. That amplified AMP signal helps switch PFK-1 on.

```mermaid
flowchart LR
    D["ATP use rises"] --> A["ATP dips slightly"]
    A --> M["ADP and AMP rise sharply"]
    M --> P["PFK-1 activity rises"]
    P --> J["Glycolytic flux rises"]
    J --> S["ATP supply rises to meet use"]
    S -.->|"negative feedback"| A
```

#### The invariant: bookkeeping at every molecule

For any molecule X, think of the leaky bucket from ch00.it06:

$$
\text{rate of change of } [X] = \text{rate made} - \text{rate used}
$$

Now block step $k$:

- Its **substrate** is still being made but is used more slowly, so it **rises**.
- Its **product** is made more slowly but is still being used, so it **falls**.

This gives the **crossover rule**: if step $k$ is blocked, metabolites before it accumulate, metabolites after it fall, and flux drops to what the new bottleneck allows. The direction of change "crosses over" at the blocked step.

Activating a step gives the mirror image: its substrate falls, its product rises, and flux rises. In the sprint, a pure PFK-1 activation would lower F6P and raise F1,6BP.

**Boundary:** this is the *early* response, before feedback and compensation blunt it. In a real sprinting muscle, breakdown of stored glucose (glycogen) speeds up at the same time, so F6P can rise instead of fall.

#### Control is shared: a model you can compute

Picture three narrow sections of pipe in a row. Each step has a **resistance** $R$: more enzyme or a faster enzyme means less resistance. With an overall push of 100 units:

$$
J = \frac{100}{R_1 + R_2 + R_3}
$$

Here $J$ is flux. A step's **control share** is $R_i / (R_1+R_2+R_3)$: roughly the percent change in flux for a 1% change in that enzyme.

| Case | $R_1, R_2, R_3$ | Flux | Control shares |
| --- | --- | --- | --- |
| Start | 2, 6, 2 | 10.0 | 20%, 60%, 20% |
| Double enzyme 2 | 2, 3, 2 | 14.3 | 29%, 43%, 29% |

Doubling the most controlling enzyme raised flux by only **43%**. Control also **moved** to the other steps.

Two consequences follow:

- A near-equilibrium step has very little resistance, so it usually holds little control. A one-way step is a likely control point, but being one-way does not give it all the control.
- **ATP demand also holds control.** If the cell is not using more ATP, extra supply enzyme is throttled by feedback. In yeast, overproducing PFK did not speed ethanol production. In *E. coli*, deliberately increasing ATP consumption did speed glycolysis.

This pipe model is a teaching simplification. It ignores saturation and allostery, so use it for the logic of sharing, not to calculate real cells.

---

### Worked → Faded Practice + Misconception Repair

#### Worked Example: iodoacetate on GAPDH

**Setup.** A muscle extract is fermenting glucose to lactate. You add enough iodoacetate to inactivate most GAPDH.

**Step 1: Identify the hit.** Iodoacetate bonds covalently to a cysteine side chain in the GAPDH active site.  
*Why it matters:* this is irreversible inhibition (ch04.it05). It acts like removing enzyme, so adding more GAP cannot rescue it. (Iodoacetate can also attack other cysteines; GAPDH is especially sensitive.)

**Step 2: Apply the crossover.** GAP rises. 1,3BPG and everything after it fall.  
*Why:* bookkeeping at the two sides of the block.

**Step 3: Trace how far the pile-up reaches.** TPI turns GAP into DHAP, and aldolase can run backward, so DHAP and F1,6BP rise too. Aldolase joins *two* molecules into one, so at equilibrium:

$$
[\text{F1,6BP}] \propto [\text{DHAP}] \times [\text{GAP}]
$$

If both trioses rise 5-fold, F1,6BP rises about 25-fold.  
*Why the backup stops there:* PFK-1 is one-way. F1,6BP cannot push back through it to make F6P.

**Step 4: Follow NADH separately.** GAPDH stops making NADH. Step 11 keeps consuming it while pyruvate lasts. So **NADH/NAD⁺ falls**.  
*Why:* carriers are not positions in the line. Ask who makes them and who uses them.

**Step 5: Redo the ATP ledger.** Each glucose entering still costs 2 ATP, but steps 7 and 10 receive nothing. Net yield goes from **+2 to −2**.  
*Why:* both ATP-making steps lie after the block. The ATP level falls.

**Step 6: Check the compensation.** Rising AMP activates PFK-1, which spends even more ATP and fills the pile further.  
*Why it fails:* a valve upstream cannot repair a block downstream. Once ATP runs low, steps 1 and 3 slow for lack of substrate, so later G6P and F6P levels are hard to predict from crossover alone.

**Step 7: Check the assumption.** A *small* amount of iodoacetate may barely change flux, because GAPDH normally has spare capacity and a small control share. The effect becomes large once enough enzyme is lost to make step 6 the bottleneck.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 320" role="img" aria-label="Early changes after blocking GAPDH">  
<title>Crossover at GAPDH (svg_diagram)</title>  
<rect x="0" y="0" width="700" height="320" fill="`#ffffff`" />  
<text x="350" y="22" text-anchor="middle" font-size="15" font-weight="bold" fill="`#111111`">Early change after a GAPDH block (svg_diagram)</text>  
<text x="350" y="40" text-anchor="middle" font-size="11" fill="`#444444`">Schematic directions, not measured values</text>  
<line x1="35" y1="170" x2="685" y2="170" stroke="`#333333`" stroke-width="1.5" />  
<line x1="166" y1="60" x2="166" y2="270" stroke="`#777777`" stroke-width="1.5" stroke-dasharray="5 4" />  
<text x="166" y="286" text-anchor="middle" font-size="11" fill="`#444444`">PFK-1: one-way</text>  
<line x1="362" y1="55" x2="362" y2="270" stroke="`#c0392b`" stroke-width="3" />  
<text x="362" y="286" text-anchor="middle" font-size="12" font-weight="bold" fill="`#c0392b`">GAPDH blocked</text>  
<rect x="52" y="167" width="36" height="6" fill="`#999999`" />  
<rect x="116" y="167" width="36" height="6" fill="`#999999`" />  
<rect x="180" y="65" width="36" height="105" fill="`#d97706`" />  
<rect x="244" y="92" width="36" height="78" fill="`#d97706`" />  
<rect x="308" y="92" width="36" height="78" fill="`#d97706`" />  
<rect x="380" y="170" width="36" height="70" fill="`#2563eb`" />  
<rect x="444" y="170" width="36" height="70" fill="`#2563eb`" />  
<rect x="508" y="170" width="36" height="70" fill="`#2563eb`" />  
<rect x="572" y="170" width="36" height="70" fill="`#2563eb`" />  
<rect x="636" y="170" width="36" height="70" fill="`#2563eb`" />  
<g font-size="12" text-anchor="middle" fill="`#111111`">  
<text x="70" y="160">G6P ?</text>  
<text x="134" y="160">F6P ?</text>  
<text x="198" y="187">F1,6BP</text>  
<text x="262" y="187">DHAP</text>  
<text x="326" y="187">GAP</text>  
<text x="398" y="160">1,3BPG</text>  
<text x="462" y="160">3PG</text>  
<text x="526" y="160">2PG</text>  
<text x="590" y="160">PEP</text>  
<text x="654" y="160">Pyruvate</text>  
</g>  
<text x="262" y="55" text-anchor="middle" font-size="12" fill="`#92400e`">accumulate</text>  
<text x="526" y="262" text-anchor="middle" font-size="12" fill="`#1d4ed8`">fall</text>  
</svg>

#### Faded Example: PFK-1 is inhibited

> [!question] Complete the trace  
> Citrate is added to a working muscle extract, inhibiting PFK-1. Muscle hexokinase is itself inhibited by its product, G6P. Fill in the blanks.
>
| Quantity | Early change | Reason |
| --- | --- | --- |
| F6P | rises | still made, used more slowly |
| G6P | ___ | ___ |
| F1,6BP, GAP, PEP, pyruvate | ___ | ___ |
| NADH/NAD⁺ | ___ | ___ |
| Net ATP per glucose | ___ | ___ |
| ATP made per second | ___ | ___ |
| Glucose entry at step 1 | ___ | ___ |

> [!check]- Answer & Why
>
| Quantity | Early change | Reason |
| --- | --- | --- |
| F6P | rises | still made, used more slowly |
| G6P | rises | step 2 is near equilibrium, so the F6P pile backs into G6P |
| F1,6BP, GAP, PEP, pyruvate | fall | all lie after the block |
| NADH/NAD⁺ | tends to fall | GAPDH receives less GAP, while step 11 can still use NADH for a while |
| Net ATP per glucose | stays 2 | every glucose that gets through still follows the same chemistry |
| ATP made per second | falls | rate is yield × flux, and flux fell |
| Glucose entry at step 1 | slows | accumulated G6P inhibits hexokinase |
>
> Contrast this with iodoacetate. Here the *yield* per glucose is intact and only the *rate* drops. There, the yield itself turns negative.

#### Misconception Repair

> [!warning] Misconception 1: "One rate-limiting enzyme controls the pathway"  
> **Why it tempts:** in a strictly one-way chain with fixed capacities, the slowest stage sets the throughput (ch00.it06).
>
> **Why it fails here:** most steps reverse, levels adjust, enzymes respond to signals, and ATP use pulls on the supply. Control is spread out and shifts with conditions.
>
> **When the shortcut is reasonable:** one step holds nearly all the resistance, for example after severe inhibition. Even then, do not assume it stays so once conditions change.

> [!warning] Misconception 2: "Inhibiting an enzyme depletes every metabolite"  
> **Why it fails:** inhibition slows one exit and one entrance. The molecule waiting at that exit piles up; the molecule fed by that entrance runs low. Total flux falling does not mean every concentration falls.

---

### Exit Check (Production & Transfer)

Answer all three without looking back.

> [!question] 1. Causal explanation  
> A classmate says: "PFK-1 is *the* rate-limiting enzyme, so doubling it doubles flux, and only PFK-1 matters during a sprint."
>
> (a) In the pipe model with resistances 1, 7, 2 and a push of 100, find the flux before and after doubling enzyme 2.  
> (b) Explain causally how higher ATP use raises flux, and why this undermines the word "only".

> [!check]- Answer & Why  
> (a) Before: $100/10 = 10$. After: resistances are 1, 3.5, 2, so $100/6.5 \approx 15.4$. That is a 54% rise, not 100%. The other two steps now hold a larger share of control.
>
> (b) Contraction spends ATP, so ATP dips and ADP rises. Adenylate kinase turns this into a much larger relative rise in AMP. AMP and ADP activate PFK-1, raising flux. The change **started at the demand end**, and PFK-1 responded to it. Flux depends on demand, on PFK-1, and on the capacity of the other steps and of glucose supply.

> [!question] 2. Novel application: fluoride  
> Fluoride strongly inhibits **enolase** (step 9). Red blood cells have no mitochondria and ferment glucose to lactate. Predict the early change in 3PG, 2PG, PEP, lactate, NADH/NAD⁺, net ATP per glucose, and flux. Then predict what happens to GAP a little later.

> [!check]- Answer & Why
>
> - **2PG and 3PG rise.** 2PG cannot leave, and step 8 is near equilibrium, so the pile backs into 3PG.
> - **PEP and lactate fall.** They lie after the block.
> - **NADH/NAD⁺ rises.** GAPDH still makes NADH, but pyruvate, the acceptor needed to empty it, is running out. This is the opposite of the iodoacetate case.
> - **Net ATP per glucose drops to 0.** Two are spent, two are recovered at step 7, and step 10 gets nothing. The ATP level falls because the cell keeps using it.
> - **Flux falls.**
> - **Later, GAP rises.** The shortage of NAD⁺ stalls GAPDH, creating a second bottleneck farther upstream. DHAP and F1,6BP rise with it.
>
> Real-world link: fluoride is used in blood sample tubes, but glucose keeps falling for an hour or more. Enzymes upstream of enolase continue working while the intermediates fill up.

> [!question] 3. Transfer: a perturbation that is not a block  
> Arsenate resembles phosphate. GAPDH can use it, but the arsenate version of 1,3BPG breaks apart in water on its own, giving 3PG without making ATP at step 7. Does flux stop? What is the net ATP per glucose? Does the crossover rule apply in its usual form?

> [!check]- Answer & Why
>
> - **Flux does not stop.** Carbon still reaches 3PG, and NADH is still made and emptied normally. Flux may even rise, because lower ATP activates PFK-1.
> - **Net ATP per glucose is 0:** 2 spent, 0 at step 7, 2 at step 10.
> - **No usual crossover appears**, because no step has been slowed. A side route bypasses step 7's ATP capture. 1,3BPG stays low, but you cannot infer a blocked step from that.
>
> The method that always works is the bookkeeping: for each molecule, ask what now makes it and what now uses it.

---

### Retention Anchors

**Core primitives**

- Each level changes by (rate made − rate used).
- Keep three things apart: **ATP per glucose** (yield), **ATP per second** (rate), and **ATP concentration** (level).
- PFK-1 is inhibited by ATP and citrate, and activated by AMP, ADP, and F2,6BP.

**Causal edges**

- ATP use ↑ → ATP dips → AMP ↑ sharply → PFK-1 ↑ → flux ↑
- Block step $k$ → before it ↑, after it ↓, flux ↓
- Activate step $k$ → its substrate ↓, its product ↑, flux ↑

**Prediction routine**

1. Locate the hit and its type.
2. Apply the crossover.
3. Trace near-equilibrium backup to the nearest one-way step.
4. Do NADH and ATP separately.
5. Then ask how feedback and compensation change the picture.

**Boundary conditions**

- Crossover directions describe the early response, before compensation.
- A weak inhibitor on a step with spare capacity may barely change flux.
- "The rate-limiting enzyme" is a shortcut, not a law: control is shared and depends on conditions.
