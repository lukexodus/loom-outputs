## Keeping Glycolysis Running: NAD+ Regeneration and Fermentation

### Advance Organizer

**Where this fits.** In the last unit (ch06.it03) you followed the payoff phase of glycolysis: the GAPDH step captures phosphate and reduces NAD+ to NADH, and substrate-level phosphorylation then hands phosphate to ADP. The ledger per glucose was 2 ATP spent, 4 made (net 2), 2 NADH, and 2 pyruvate. Earlier (ch00.it05) you learned that the direction of a reaction depends on Q compared with K, and that the cell's ΔG comes from ΔG = ΔG°' + RT ln Q.

**The problem this unit solves.** That ledger left something out. The 2 NADH are a *product*, but NAD+ is also a *reactant* at the GAPDH step. NAD+ is a reusable carrier, so a cell has a limited amount of it. This unit asks what happens when the NAD+ runs out, and how a cell gets it back.

**Three ideas to build (budget: 3).**

1. NAD+ is the limiting carrier. Without regeneration, GAPDH stalls and glycolysis stops.
2. Fermentation regenerates NAD+ by dumping electrons onto pyruvate or acetaldehyde. It makes no ATP.
3. The aerobic alternative hands NADH's electrons to the respiratory chain, so pyruvate can be oxidized further.

> [!question] Entry Prediction  
> A cell sits in a dish with plenty of glucose and healthy glycolytic enzymes. It has **no mitochondria**, and its NAD+ pool is finite (NAD+ and NADH together stay constant). You add a drug that blocks the only enzyme able to convert pyruvate to lactate. Commit to a prediction before reading on: within a minute or two, does the cell's net ATP production (a) stay about the same, (b) fall to about zero, or (c) rise? And what happens to the NADH/NAD+ ratio?

> [!check]- Answer & Why  
> (b) Net ATP production falls toward zero, and NADH/NAD+ rises. With no mitochondria, lactate formation is the cell's only route for turning NADH back into NAD+. Once the NAD+ pool is used up, the GAPDH step cannot run, and every ATP-making step after it loses its input. The model below builds this answer step by step.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete (a cup shop)

A coffee shop owns **100 reusable cups**. Each customer takes one clean cup and leaves it dirty on the counter. The shop earns money only when a customer is served.

- Coffee beans and customers are unlimited, but there are only 100 cups.
- After 100 customers, all the cups are dirty and the line stops.
- Washing cups earns no money. But without washing, income stops, and the cups can be reused indefinitely, so the shop never needs more than 100.

Now map this onto glycolysis:

| Shop | Cell |
| --- | --- |
| Clean cup | NAD+ |
| Dirty cup | NADH |
| Serving a customer | One GAPDH reaction (also the gateway to the ATP-making steps) |
| Washing | Any process that turns NADH back into NAD+ |
| Money | ATP |

Per glucose, glycolysis makes **2 triose phosphates**, and each one needs 1 NAD+ at GAPDH. So one glucose uses 2 NAD+ and produces 2 NADH. If a cell had a pool of 100 NAD+ and no regeneration, it could process only $100 / 2 = 50$ glucose molecules before running dry. (This pool size is a teaching number. Real pools differ by cell type.)

#### Stage 2: Representational (the redox loop)

```mermaid
flowchart LR
  GAP["glyceraldehyde-3-phosphate (G3P)"] -->|"GAPDH step"| BPG["1,3-bisphosphoglycerate"]
  BPG -->|"substrate-level phosphorylation: ATP made"| PYR["pyruvate"]
  NADp["NAD+ (clean cup)"] -->|"GAPDH step reduces it"| NADH["NADH (dirty cup)"]
  PYR -->|"LDH step: pyruvate accepts the electrons"| LAC["lactate"]
  NADH -->|"LDH step oxidizes it"| NADp
```

*Reading the diagram.* The top row is the sugar path. The bottom loop is the carrier cycle. The GAPDH step spins the loop one way (NAD+ → NADH), and the lactate step spins it back (NADH → NAD+). The loop turns in steady state only if the two rates match. This is the same leaky-bucket idea from ch00.it06: a bucket holds steady when inflow equals outflow. Here the "bucket" is the NAD+ pool. GAPDH drains it, and the regenerating step refills it.

#### Worked Example 1: LDH blocked, no mitochondria

Setting: the Entry Prediction cell. Trace the causal chain, with the reason for each step.

1. **Before the drug.** GAPDH uses NAD+ and makes NADH. Lactate dehydrogenase (LDH, the enzyme that moves electrons from NADH onto pyruvate, producing lactate) turns that NADH back into NAD+. Both rates are equal, so the NAD+ pool holds steady.
2. **Drug blocks LDH.** The refilling inflow drops to about zero, while GAPDH keeps draining. *Reason: the cell has no other washing route, because it has no mitochondria.*
3. **NADH/NAD+ climbs.** The total stays constant, so NAD+ falling means NADH rising.
4. **GAPDH slows.** Q for this step contains NADH in the numerator and NAD+ in the denominator, so Q rises. A rising Q makes ΔG less negative, and at Q = K the net flux is zero. This step sits near equilibrium in cells, so even a modest shift matters. *Reason: ΔG = ΔG°' + RT ln Q.*
5. **The sugar path backs up.** The slowest stage sets throughput, and the stage just before it piles up. Glyceraldehyde-3-phosphate and the sugar phosphates before it accumulate, and the ATP already spent on them is locked in unfinished intermediates.
6. **Downstream starves.** Without GAPDH output, no 1,3-bisphosphoglycerate reaches the ATP-making steps. Pyruvate production falls, and lactate (already blocked) is not made.
7. **Net result.** Glycolytic flux → near zero. Net ATP → near zero or negative (spent, not repaid). NADH/NAD+ ↑, pyruvate ↓, lactate ↓.

The size of the shift in step 4 can be computed. At 37 °C (310 K), $RT \ln 10 = 8.314 \times 310 \times 2.303 \approx 5.9$ kJ/mol. So each tenfold rise in NADH/NAD+ adds about 5.9 kJ/mol to ΔG for the GAPDH step. A hundredfold rise adds about $2 \times 5.9 \approx 12$ kJ/mol, enough to push a near-equilibrium step toward stalling or reversing.

---

### First-Principles Mechanism & Misconceptions

#### Stage 3: Abstract (the invariant)

> **Redox-balance rule.** In a steady-state glycolytic cell, the rate at which NADH is reoxidized must equal the rate at which GAPDH reduces NAD+. The pool total is constant, so a mismatch shows up immediately as a changing NADH/NAD+ ratio.

The cell has three possible "washing machines," and they differ in what they do with the electrons:

| Route | Electron acceptor | Where electrons end up | Extra ATP from this step? |
| --- | --- | --- | --- |
| Lactate fermentation | Pyruvate | Lactate | No |
| Ethanol fermentation | Acetaldehyde (made from pyruvate by releasing CO₂) | Ethanol | No |
| Aerobic route | The respiratory chain in mitochondria (details in later units; it needs oxygen to keep working) | Handed on through the chain | Yes, indirectly, and much more |

**Why pyruvate can take electrons.** Use the oxidation bookkeeping you know: C–H is more reduced than C–O. In lactate, the middle carbon of pyruvate has gone from a C=O (carbonyl) to a CH–OH. It gained a C–H bond, so it is **more reduced**. NADH donated the electron pair (as a hydride, H⁻), and so became the oxidized NAD+.

**Net equation for lactate fermentation, per glucose:**

$$
\text{glucose} \rightarrow 2\ \text{lactate} + 2\ \text{H}^+ \quad (\text{plus the 2 net ATP from glycolysis})
$$

Count the carriers: 2 NAD+ become 2 NADH at GAPDH, and 2 NADH become 2 NAD+ at LDH. The carrier **net change is zero**. This is why fermentation can run indefinitely as long as glucose lasts.

**Why do it at all if it makes no ATP?** Because the ATP-making steps sit *downstream* of GAPDH. Fermentation does not add an ATP. It keeps the earning machinery turning.

#### Misconception 1: "Fermentation makes ATP"

> [!question] Predict  
> Look at the equation above. Where in the lactate fermentation step does ADP get phosphorylated? Count the ATP per glucose (a) with fermentation and (b) if the cell could somehow regenerate NAD+ for free.

> [!check]- Refute & Repair  
> **Refute.** The LDH step moves electrons from NADH to pyruvate. No phosphate is transferred and no ATP is made or consumed. The 4 ATP made and 2 ATP spent all happen in glycolysis, giving a net of 2 either way.  
> **Repair.** Fermentation adds **0 ATP**. What it provides is **continuity**: it restores NAD+ so glycolysis can keep earning its net 2 ATP per glucose. Think "washing the cups", not "serving customers".

#### Misconception 2: "Lactate is a useless dead-end waste"

> [!question] Predict  
> Suppose a cell makes lactate in a low-oxygen period, then oxygen returns and NADH/NAD+ falls. Does lactate stay stuck as an inert end product?

> [!check]- Refute & Repair  
> **Refute.** LDH is reversible, because the reaction sits near equilibrium. The direction follows Q compared with K. When NADH/NAD+ is high, the net flow is pyruvate → lactate. When it falls, the flow can reverse, and lactate becomes pyruvate plus NADH. Many cells (and the liver, which can rebuild glucose from it) use lactate as a fuel.  
> **Repair.** Lactate is a **redox-balancing product**: a portable store of electrons (and carbon) that can be reoxidized later.

#### Boundary conditions

This model assumes glycolysis is the cell's main ATP source. A cell with strong mitochondrial supply behaves differently, because mitochondria wash NADH quickly, so blocking LDH there barely changes ATP. The model also does not tell you how a cell *raises or lowers* glycolytic flux in response to demand. That control is the subject of ch06.it05.

#### Faded Example: a mitochondrial inhibitor

A cell normally relies on mitochondria. You add a poison that stops mitochondria from accepting NADH's electrons. Complete the missing steps.

> [!question] Faded Step  
> (1) What happens to NADH/NAD+ in the cytosol right after the poison? (2) What is the cell's only remaining way to wash NADH, and what does it do to the lactate and pyruvate levels? (3) What happens to net ATP *per glucose*?

> [!check]- Answer & Why  
> (1) NADH/NAD+ **rises**, since the aerobic washing route is closed while GAPDH keeps producing NADH. (2) LDH becomes the main route: pyruvate takes the electrons and **lactate rises**, and the pyruvate-to-lactate conversion keeps pyruvate from piling up. (3) Net ATP per glucose **falls to the glycolytic 2**, because the extra yield from the respiratory chain is gone. Whether the cell can raise glucose flux to compensate depends on regulation covered in later units.

---

### Contrasting Cases

| Case | Fate of NADH | Product | ATP effect |
| --- | --- | --- | --- |
| **A. Red blood cell** (no mitochondria) | Reoxidized by LDH, always | Lactate | Only glycolytic net 2 per glucose |
| **B. Yeast without oxygen** | Reoxidized by the ethanol route | Ethanol + CO₂ | Only glycolytic net 2 per glucose |
| **C. Muscle with plentiful oxygen** | Electrons handed to the respiratory chain | Pyruvate oxidized further | Far more ATP per glucose |
| **Non-example: pyruvate → acetaldehyde + CO₂ alone** | Nothing is reoxidized (NADH not used in this step) | Acetaldehyde | Not fermentation by itself, because NAD+ is not regenerated until the next step |

**What varies and what stays the same.** The electron *acceptor* differs (pyruvate, acetaldehyde, or the chain). The invariant is the same in every successful case: **NADH is turned back into NAD+ at the rate it is made**. The non-example shows the test. Releasing CO₂ is not enough, and the step must consume NADH.

> [!question] Discrimination  
> A student claims, "Yeast makes ethanol because it needs ethanol." Using Case B, state what the cell actually needs and what ethanol is to the cell.

> [!check]- Answer & Why  
> The yeast needs **NAD+**, not ethanol. Ethanol is the *by-product* of regenerating it: acetaldehyde accepts the electrons from NADH, becoming ethanol. Same logic as lactate in a red blood cell, a different acceptor.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, explain why glycolysis stops without NAD+ regeneration even though glucose is plentiful. Name the step that stalls, and say why ATP production stops too.

> [!check]- Answer & Why  
> The GAPDH step needs NAD+ as a reactant, and the pool is finite. As NAD+ is used up, NADH/NAD+ rises, Q for GAPDH rises, and the step slows toward equilibrium. The ATP-making steps lie *after* GAPDH, so they lose their input. ATP already invested is stuck in unfinished intermediates.

> [!question] 2. Discrimination  
> For each, say whether it makes ATP and whether it regenerates NAD+: (a) the GAPDH step, (b) the LDH step, (c) the phosphate transfer from phosphoenolpyruvate to ADP.

> [!check]- Answer & Why  
> (a) GAPDH makes no ATP directly and **consumes** NAD+ (it makes NADH). (b) LDH makes **no ATP** and **regenerates** NAD+. (c) The phosphoenolpyruvate step **makes ATP** (substrate-level phosphorylation) and does not touch NAD+/NADH. The roles are separate: earning and washing.

> [!question] 3. Novel transfer  
> A cell in steady state has no mitochondria. You add an inhibitor of LDH at a level that blocks half of its activity. Predict the direction of change in (i) NADH/NAD+, (ii) lactate level, (iii) pyruvate level, (iv) glycolytic flux, (v) net ATP per glucose actually completed. Then say what changes if the cell is instead a mitochondria-rich cell with oxygen.

> [!check]- Answer & Why  
> Without mitochondria: (i) NADH/NAD+ ↑ (washing capacity is halved, so the ratio rises until GAPDH slows enough to match); (ii) lactate ↓ (less is made); (iii) pyruvate ↓ in the near term if GAPDH slows, since less is delivered; (iv) flux ↓; (v) per glucose that *is* completed, net ATP stays 2, but total ATP per minute ↓ because fewer glucose are processed. With oxygen and strong mitochondria: the mitochondria take over the washing, so changes are small. This is the boundary condition.

> [!question] 4. Spiral link (ch00.it06: steady state, flux, bottleneck)  
> Describe the NAD+ pool as a leaky bucket. What are its inflow and outflow, and what does "stall" look like in bucket terms?

> [!check]- Answer & Why  
> Outflow of NAD+ (to NADH) is the GAPDH rate, and inflow of NAD+ is the regeneration rate (LDH or the aerobic route). Steady state means inflow equals outflow, so the level stays constant. A stall is an empty bucket: regeneration is too small, NAD+ falls, and the sugar path behind it becomes the stage that piles up.

---

### Retention Anchors

**Primitives**

- NAD+ is a reusable, limited carrier. NAD+ + NADH = constant.
- GAPDH reduces NAD+ to NADH. Regeneration oxidizes NADH to NAD+.
- Fermentation = electrons from NADH onto pyruvate (lactate) or acetaldehyde (ethanol).
- Aerobic route = hand NADH's electrons to the respiratory chain.

**Causal edges**

- No regeneration → NADH/NAD+ ↑ → Q for GAPDH ↑ → ΔG less negative → flux ↓ → ATP-making steps starve.
- Fermentation makes 0 ATP; it enables glycolysis's net 2 ATP to continue.
- Each tenfold rise in NADH/NAD+ costs about 5.9 kJ/mol at 37 °C.

**Refuted misconceptions**

- ~~Fermentation makes ATP~~ → it regenerates NAD+.
- ~~Lactate is dead-end waste~~ → LDH is reversible, and lactate is a redox-balancing product that can be reused.

**Boundary:** assumes glycolysis is the main ATP source; cells with strong mitochondrial supply respond differently.
