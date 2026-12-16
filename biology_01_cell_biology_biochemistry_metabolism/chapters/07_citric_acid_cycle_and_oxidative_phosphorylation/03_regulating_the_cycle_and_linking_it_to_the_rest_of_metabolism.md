## Regulating the Cycle and Linking It to the Rest of Metabolism

### Advance Organizer

You already have the citric acid cycle as a machine. A 4-carbon carrier (oxaloacetate) picks up 2 carbons (from acetyl-CoA), releases 2 CO₂, loads electrons onto NAD⁺ and FAD, and comes back as oxaloacetate.

This unit answers three questions that the bare loop cannot:

1. **Speed:** what makes the cycle run faster or slower?
2. **Supply:** what happens when the cell takes a cycle molecule to build something else?
3. **Sabotage:** if a poison blocks one step, what piles up and what runs out?

**Terms used throughout**

| Term | Plain meaning |
| --- | --- |
| Dehydrogenase | An enzyme that pulls electrons (with hydrogen) off a molecule and loads them onto a carrier such as NAD⁺ |
| Matrix | The innermost compartment of the mitochondrion, where the cycle runs |
| PDH | Pyruvate dehydrogenase, the entry gate that turns pyruvate into acetyl-CoA |
| α-KG | α-Ketoglutarate, the 5-carbon molecule in the cycle |
| Respiratory chain | Treat as a black box for now: it takes electrons from NADH and FADH₂ and, in the end, puts them on O₂ |

So for this unit, **fewer electrons supplied to the chain means less O₂ used**. The inside of that box is the next unit.

> [!question] Entry Prediction  
> Commit to answers before reading on.
>
> 1. A muscle has plenty of fuel. At rest it is full of ATP and NADH. During a sprint, ADP rises. Does the cycle run at the same speed in both states?
> 2. A cell keeps removing α-KG from the cycle to make the amino acid glutamate. Can the cycle keep running? What would it need?

> [!check]- Answer & Why
>
> 1. **No.** It is slower at rest and faster during the sprint. Several of its enzymes can sense the cell's energy state.
> 2. **Yes, but only if the 4-carbon carrier is replaced.** Each α-KG removed is a carrier that will never come back around as oxaloacetate.

---

### Intuition to Formalism (Concreteness Fading)

#### Move 1: A sprinting muscle presses the accelerator

**Concrete scene.** You are sitting, then you sprint. Within seconds your leg muscle spends ATP much faster. Two things change inside the cell:

- **ADP rises**, because ATP is being split.
- **Calcium ions (Ca²⁺) rise.** Muscle releases Ca²⁺ to trigger contraction, and some of it enters the matrix.

Both act as messages that mean "work is happening, supply more electrons."

**Representation.** The gates marked ● sense these messages.

```mermaid
flowchart TD
    PYR["Pyruvate"] -->|"● PDH: NADH + CO2"| AC["Acetyl-CoA"]
    AC --> CIT["Citrate"]
    OAA["Oxaloacetate"] --> CIT
    CIT -->|"aconitase"| ISO["Isocitrate"]
    ISO -->|"● isocitrate dehydrogenase: NADH + CO2"| AKG["α-Ketoglutarate"]
    AKG -->|"● α-KG dehydrogenase: NADH + CO2"| SCOA["Succinyl-CoA"]
    SCOA -->|"GTP or ATP"| SUC["Succinate"]
    SUC -->|"succinate dehydrogenase: FADH2"| FUM["Fumarate"]
    FUM --> MAL["Malate"]
    MAL -->|"malate dehydrogenase: NADH"| OAA
```

| Gate | Slowed by | Sped up by |
| --- | --- | --- |
| PDH | NADH, ATP (also its product, acetyl-CoA) | ADP, Ca²⁺ |
| Isocitrate dehydrogenase | NADH, ATP | ADP, Ca²⁺ |
| α-KG dehydrogenase | NADH, ATP (also its product, succinyl-CoA) | ADP, Ca²⁺ |

PDH has an extra switch. An attached phosphate group turns it **off**. ATP and NADH favor adding the phosphate, while ADP and Ca²⁺ favor keeping it off or removing it.

#### Worked Example 1: rest → sprint

| Step | What happens | Why |
| --- | --- | --- |
| 1 | ATP use jumps, so ADP rises | Contraction splits ATP |
| 2 | Ca²⁺ rises in the matrix | The contraction signal reaches the mitochondrion |
| 3 | The three gates speed up | ADP and Ca²⁺ shift these enzymes toward more active states |
| 4 | NADH is used faster downstream, so NAD⁺ is restored | The dehydrogenases need NAD⁺ as a substrate |
| 5 | Cycle flux, CO₂ output and O₂ use all rise | More carbon is oxidized, so more electrons are delivered |

**Running it backward (at rest):** ATP and NADH are high, so the gates slow. At isocitrate dehydrogenase, isocitrate tends to back up. Aconitase is near equilibrium, so citrate backs up too. Some citrate leaves the mitochondrion and inhibits phosphofructokinase-1 (PFK-1). The "we have enough energy" message has now reached glycolysis.

**Abstract rule:** high ADP/ATP and Ca²⁺, with NADH being cleared, means faster flux. High ATP and NADH means slower flux.

> [!question] Quick check  
> Why does a high NADH/NAD⁺ ratio slow the cycle even before you consider any allosteric site?

> [!check]- Answer & Why  
> **NAD⁺ is a substrate.** When most of the pool is NADH, three cycle dehydrogenases (and PDH) are short of the molecule they must load.
>
> There is also an equilibrium effect. The malate → oxaloacetate step is uphill under standard conditions (ΔG°' about +30 kJ/mol) and near equilibrium in the cell. High NADH and low NAD⁺ push it back toward malate. Oxaloacetate falls, so acetyl-CoA has less to join.

#### Move 2: The cycle is a hub, so its carriers can be borrowed

Cycle molecules are also raw materials for **biosynthesis** (building new molecules).

| Molecule withdrawn | Used to build |
| --- | --- |
| Citrate | Fatty acids (after export from the mitochondrion) |
| α-KG | Glutamate and related amino acids |
| Succinyl-CoA | Heme, the iron-holding ring in hemoglobin |
| Oxaloacetate | Aspartate and related amino acids; new glucose |

Two names describe the traffic:

- **Cataplerosis:** taking an intermediate *out* of the cycle.
- **Anaplerosis:** putting one back *in*.

The main refill in mammals is the enzyme **pyruvate carboxylase**, which adds a CO₂ (supplied as bicarbonate) to pyruvate:

$$
\text{pyruvate (3C)} + \text{HCO}_3^- + \text{ATP} \rightarrow \text{oxaloacetate (4C)} + \text{ADP} + \text{P}_i
$$

Acetyl-CoA activates this enzyme. That is useful: acetyl-CoA piling up is a sign that there is too little oxaloacetate to accept it.

#### Worked Example 2: the leaky bucket

Suppose a mitochondrion holds **10 units** of cycle carriers, and **1 unit per minute** leaves as α-KG. The numbers are illustrative.

| Time (min) | Pool, no refill | Pool, refill of 1 unit/min |
| --- | --- | --- |
| 0 | 10 | 10 |
| 3 | 7 | 10 |
| 6 | 4 | 10 |
| 10 | 0 | 10 |

The right-hand column is a **steady state**: inflow equals outflow, so the level stays constant.

**Carbon check for one α-KG exported:**

1. One pyruvate becomes oxaloacetate (4C) through pyruvate carboxylase.
2. A second pyruvate becomes acetyl-CoA (2C) through PDH, releasing 1 CO₂.
3. They join to form citrate (6C), which becomes α-KG (5C), releasing 1 CO₂.
4. α-KG leaves. Nothing needs to come back around, because step 1 supplies the next carrier.

#### Move 3: Poisons block one step

Use the same four questions every time: **Where is the block? What piles up just before it? What runs low after it? What happens to NADH and O₂?**

#### Worked Example 3: malonate

**Malonate** looks like succinate (both have two carboxylate groups), but it is one carbon shorter and cannot be oxidized. It is a **competitive inhibitor** of succinate dehydrogenase.

1. **Block:** succinate → fumarate.
2. **Pile-up:** succinate.
3. **Shortage:** fumarate, malate, oxaloacetate. With less oxaloacetate, less acetyl-CoA can enter, so the earlier part of the loop eventually runs low as well.
4. **Electrons:** FADH₂ from this step falls first. NADH production falls as oxaloacetate runs out. O₂ use falls.

**Can succinate fight back?** Yes, partly. Take $V_{max} = 100$ units, $K_m = 1$ mM, and enough malonate that $[I]/K_i = 9$.

$$
K_{m,\text{app}} = 1 \times (1 + 9) = 10 \text{ mM}
$$

| Condition | [Succinate] | Rate |
| --- | --- | --- |
| No malonate | 1 mM | $100 \times 1/(1+1) = 50$ |
| Malonate just added | 1 mM | $100 \times 1/(10+1) \approx 9$ |
| Succinate has built up | 10 mM | $100 \times 10/(10+10) = 50$ |

Restoring the old rate needs ten times more succinate. That extra carbon is parked and no longer circulating as oxaloacetate. Without anaplerosis, the cycle may run out of carrier before it gets there.

#### Faded Example: fluoroacetate

**Fluoroacetate** resembles acetate with one H replaced by F. It is not the direct blocker. The cell converts it to fluoroacetyl-CoA, and citrate synthase then joins that to oxaloacetate, making **fluorocitrate**. Fluorocitrate blocks **aconitase**.

> [!question] Complete the trace
>
> 1. Block: citrate → isocitrate (given).
> 2. What piles up?
> 3. What runs low?
> 4. What happens to NADH production and O₂ use?
> 5. What happens to glycolysis at PFK-1, at least at first?

> [!check]- Answer & Why  
> 2. **Citrate**, because it is still being made but cannot move on.  
> 3. **Isocitrate, α-KG and everything after them, including oxaloacetate.** The carrier gets trapped as citrate and is not regenerated.  
> 4. **Both fall.** All the cycle's electron-loading steps come after the block.  
> 5. **It is inhibited.** Accumulated citrate that leaves the mitochondrion is a PFK-1 inhibitor. Here it sends a false "plenty of fuel" message while the cell is losing energy supply. Later, rising AMP and ADP push PFK-1 the other way, so the net effect depends on timing and tissue.
>
> The cell's own enzymes manufacture the poison. This is often called **lethal synthesis**.

---

### First-Principles Mechanism & Misconceptions

#### Why these gates?

A step sitting near equilibrium already runs forward and backward quickly, so slowing its enzyme somewhat changes net flux very little. Control works best at **strongly downhill steps**. In the cycle these are citrate synthase, isocitrate dehydrogenase and α-KG dehydrogenase. PDH is the irreversible step just before the loop.

The signals also make sense as feedback. NADH and ATP are **outputs** of fuel oxidation. When outputs accumulate, they inhibit their own production, so supply follows demand.

#### Why does a loop need a refill at all?

Acetyl-CoA brings in 2 carbons, and each turn releases 2 CO₂. The net gain in carriers is **zero**. (The exact carbon atoms released are not the ones that just entered, but the count balances.)

#### Misconception 1

> [!question] Predict  
> "Once started, the cycle turns at a fixed speed as long as acetyl-CoA is available." A resting muscle is given extra acetyl-CoA. Does flux rise much?

> [!check]- Answer & Why  
> **Refute:** generally not. ATP and NADH are high, so the gates are throttled and NAD⁺ is limited.
>
> **Repair:** flux is set by **demand and carrier state** as well as fuel supply. Fuel availability permits flux but does not dictate it.

#### Misconception 2

> [!question] Predict  
> A liver cell is exporting cycle intermediates. A student says, "The cycle must stop. If it runs low, adding more acetyl-CoA will refill it." Evaluate both sentences.

> [!check]- Answer & Why  
> **Refute the first:** pyruvate carboxylase can replace oxaloacetate as fast as carriers are withdrawn.
>
> **Refute the second:** acetyl-CoA gives **no net gain** in carriers, since 2 carbons enter and 2 leave as CO₂. It also needs an existing oxaloacetate to get in.
>
> **Repair:** withdrawal must be matched by **anaplerosis**. Acetyl-CoA is the fuel, and oxaloacetate is part of the machine that burns it.

#### Boundary conditions

- **Short time scales:** "pile up before, run low after" describes the first response. Later, anaplerosis or other pathways can change the levels.
- **Loops wrap around:** every molecule is both before and after a block. Accumulation is clearest **just upstream**, while molecules farther back can run low once oxaloacetate is scarce.
- **Partial versus complete block:** a mild competitive block may settle at a new steady state with more substrate and nearly normal flux.
- **Organism and tissue:** the regulators listed here describe mainly mammalian mitochondria. Bacteria and plants can differ, and some have a bypass that lets acetyl units give a net gain in carriers.

---

### Contrasting Cases

| Case | Where it acts | Accumulates | Cycle NADH output | Would more substrate help? |
| --- | --- | --- | --- | --- |
| **Malonate** | Succinate dehydrogenase, active site | Succinate | Falls | Yes, partly (competitive) |
| **Fluoroacetate** | Aconitase, after conversion to fluorocitrate | Citrate | Falls | Not effectively (very tight binding) |
| **Rest (high ATP, NADH)** | Several regulated gates | Tends toward citrate and isocitrate | Falls to match demand | No, the limit is regulation |
| **Non-example:** α-KG export matched by refill | No enzyme is blocked | No marked pile-up expected | Depends on demand | Not relevant |

The first two are **damage**: the block does not lift when the cell needs energy. Rest is **regulation**: it reverses within seconds when demand rises. The last row removes molecules but is not inhibition, because the carrier pool stays constant.

---

### Exit Check (Unassisted Production)

Answer each from memory before opening the key.

> [!question] 1. Mechanism recall  
> Trace how a sudden rise in ADP and Ca²⁺ changes cycle flux, NAD⁺ demand and O₂ use. Name the enzymes affected.

> [!check]- Answer & Why  
> ADP and Ca²⁺ activate **PDH, isocitrate dehydrogenase and α-KG dehydrogenase**. More acetyl-CoA is made and more carbon moves around the loop. NAD⁺ is loaded faster, so it must be regenerated by the respiratory chain. With more electrons delivered, **O₂ use rises**. The point is matching supply to ATP demand.

> [!question] 2. Discrimination  
> Muscle extract A accumulates succinate. Extract B accumulates citrate. Each received one poison, either malonate or fluoroacetate. You add a large excess of the accumulated molecule. Identify each poison and say which block can be overcome.

> [!check]- Answer & Why  
> **A is malonate.** It competes with succinate at the active site, so a large excess of succinate raises the rate again.
>
> **B is fluoroacetate.** Fluorocitrate holds aconitase very tightly, so extra citrate does not effectively restore flux.

> [!question] 3. Apply the loop logic  
> Malonate-treated muscle has stopped accumulating succinate because oxaloacetate has run out. You add fumarate. Malonate is still present and pyruvate is plentiful. What happens to succinate, and why?

> [!check]- Answer & Why  
> **Succinate rises further.** Fumarate → malate → oxaloacetate lies after the block, so it is open. The new oxaloacetate accepts acetyl-CoA, and the carbon travels around to succinate, where it is stuck again. NADH production resumes temporarily.
>
> Experiments of this kind helped Krebs show that the pathway is a **cycle**. A straight line could not feed material from after the block back to before it.

> [!question] 4. Novel transfer  
> **Arsenite** binds tightly to the two sulfur (–SH) groups of **lipoamide**, a swinging arm that both PDH and α-KG dehydrogenase need in order to work. Predict: what accumulates, what happens to NADH and O₂ use, and whether adding pyruvate helps.

> [!check]- Answer & Why
>
> - **Two blocks:** PDH and α-KG dehydrogenase.
> - **Accumulation:** pyruvate and α-KG. Lactate is also expected to rise, because surplus pyruvate can be reduced to lactate.
> - **Shortage:** acetyl-CoA from pyruvate, plus succinyl-CoA and the molecules after it.
> - **NADH and O₂:** NADH production by PDH and the cycle falls, so O₂ use falls.
> - **More pyruvate:** no useful help. Arsenite does not compete with pyruvate. It disables the arm, which acts like having less working enzyme.

> [!question] 5. Spiral link: regulation from earlier units  
> ADP activates isocitrate dehydrogenase without being one of its substrates. Explain this with the state-population model of allostery, and say how NADH's effect fits negative feedback.

> [!check]- Answer & Why  
> The enzyme flips among a few shapes. ADP binds at a site away from the active site and binds best to the **more active** shape, so it increases that shape's share. This improves the enzyme's grip on isocitrate.
>
> NADH is a **product** of the pathway that inhibits steps making it. As NADH accumulates, production slows. As NADH is consumed, the inhibition lifts.

---

### Retention Anchors

**Primitives**

- Gates: PDH, isocitrate dehydrogenase, α-KG dehydrogenase.
- Slow signals: NADH, ATP. Fast signals: ADP, Ca²⁺.
- Cataplerosis takes carriers out. Anaplerosis puts them back.

**Causal edges**

- High energy state → gates slow → less NADH → less O₂ used.
- Carrier withdrawal without refill → oxaloacetate falls → acetyl-CoA cannot enter.
- Malonate → succinate dehydrogenase → succinate accumulates.
- Fluoroacetate → fluorocitrate → aconitase → citrate accumulates.
- Arsenite → PDH and α-KG dehydrogenase → pyruvate and α-KG accumulate.

**Refuted**

- ✗ "The cycle runs at a fixed speed." Demand and carrier state throttle it.
- ✗ "Draining an intermediate simply stops the cycle." Anaplerosis can replace it.
- ✗ "Extra acetyl-CoA refills the cycle." In mammals it adds no net carrier.

**Next:** the electron transport chain opens the black box and shows where the electrons on NADH and FADH₂ go.
