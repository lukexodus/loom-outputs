## The Calvin–Benson Cycle: Fixing, Reducing, Regenerating

### Advance Organizer

**Where we are.** The light reactions of the thylakoid membrane (previous unit) end with two products delivered into the **stroma**, the fluid space around the thylakoids. These are **ATP**, made by the ATP synthase that faces the stroma, and **NADPH**, the electron-carrying cousin of NADH. This unit follows what the stroma does with them: it builds sugar from CO₂.

**Two refreshers.**

- *From ch08.it03:* the light reactions turn light into a proton gradient and then into ATP, with NADPH made alongside, so the stroma is stocked with both.
- *From ch05.it02:* an uphill reaction can proceed when it is paired with ATP through a **shared intermediate**, so the summed ΔG is negative.

**Problem solved.** CO₂ is the most oxidized form of carbon, with only C–O bonds. Sugar has C–H and C–C bonds. Getting from one to the other is uphill, so something must pay for it. The question is how the plant turns one carbon per CO₂ into three-carbon sugar *continuously* without running out of its starting materials.

**Notation.** A molecule's carbon count is written C₁ for CO₂, C₃ for a three-carbon molecule, and C₅ for a five-carbon molecule. All the sugar intermediates here carry phosphate groups, so we'll track only their carbon skeletons.

> [!question] Entry Prediction  
> A leaf is in bright light, so its stroma is well supplied with ATP and NADPH. Its Calvin cycle is running steadily. Suddenly all CO₂ is removed from the air around it, but the light stays on. After a minute, which accumulates: the five-carbon acceptor **RuBP** (ribulose-1,5-bisphosphate), or the three-carbon **3-PGA** (3-phosphoglycerate)? Commit to an answer and a one-sentence reason before reading on.

> [!check]- Answer & Why  
> **RuBP rises and 3-PGA falls.** The only step that consumes RuBP needs CO₂, so it stops. The steps after it keep running on the supply of ATP and NADPH, so 3-PGA drains away and the products it feeds, including RuBP, build up. Upstream of a blocked step, material piles up; downstream, it falls. This is the same crossover rule you used for glycolysis (ch06).

### Concrete-to-Abstract Model

**Concrete case: one turn, followed by the carbon.** Imagine a single RuBP molecule (5 carbons) in the stroma and one CO₂ (1 carbon) arriving.

1. **Fixation.** The enzyme **Rubisco** (the nickname of its long name) bonds the CO₂ carbon onto RuBP. This gives a short-lived six-carbon intermediate that splits at once into **two** 3-PGA molecules. Carbon count: 5 + 1 = 6 = 3 + 3. "Fixation" means converting carbon from a gas into a carbon-containing molecule that stays in the cell.
2. **Reduction.** 3-PGA contains a carboxylate group (C with two oxygens), a heavily oxidized carbon. **Glyceraldehyde-3-phosphate (G3P)** is the same skeleton with an aldehyde (C with one oxygen), which is more reduced. Two steps get from one to the other:
   - ATP puts a phosphate on 3-PGA, making a high-energy acyl-phosphate (1,3-bisphosphoglycerate).
   - NADPH hands over a pair of electrons and the phosphate leaves, giving G3P.

   These are the glycolytic payoff steps *run backward*, with the same shared-intermediate logic and NADPH in place of NADH. In glycolysis, G3P → 3-PGA *made* ATP and NADH. Here, 3-PGA → G3P *spends* ATP and NADPH.
3. **Regeneration.** If all the G3P left the cycle, no RuBP would remain and fixation would end. So most G3P is rearranged back into RuBP. The rearrangements shuffle carbon skeletons (C₃ + C₃ → C₆, then C₆ + C₃ → C₄ + C₅, and so on) with no net change in carbon, using near-equilibrium steps like those in the middle of glycolysis. Only the last step needs ATP: it adds a second phosphate to make RuBP.

**Structural diagram** (one full set of three turns):

```mermaid
flowchart TD
  A["3 CO2 (3 x C1 = 3 carbons)"] --> F["FIX by Rubisco"]
  B["3 RuBP (3 x C5 = 15 carbons)"] --> F
  F --> P["6 x 3-PGA (6 x C3 = 18 carbons)"]
  P -->|"REDUCE: 6 ATP + 6 NADPH"| G["6 x G3P (18 carbons)"]
  G -->|"1 G3P exits: net gain, 3 carbons"| N["1 net G3P"]
  G -->|"5 G3P (15 carbons) REGENERATE: 3 ATP"| B
```

**The invariant.** Carbon is conserved at every arrow: 3 + 15 = 18 going in, and 3 + 15 = 18 coming out (1 net G3P plus 3 RuBP). The cycle works like the citric acid cycle (ch07) in one respect: an acceptor molecule is regenerated so the machine can run again. It differs in direction. The citric acid cycle *oxidizes* carbon and puts electrons on carriers, while this cycle *reduces* carbon using electrons from carriers.

### Worked → Faded Practice + Misconception Repair

**Worked Example 1: the three-turn ledger.**

| Stage | Molecules | Carbons | ATP spent | NADPH spent |
| --- | --- | --- | --- | --- |
| Fix | 3 CO₂ + 3 RuBP → 6 3-PGA | 3 + 15 → 18 | 0 | 0 |
| Reduce | 6 3-PGA → 6 G3P | 18 → 18 | 6 | 6 |
| Regenerate | 5 G3P → 3 RuBP | 15 → 15 | 3 | 0 |
| **Net** | **1 G3P gained** | **3** | **9** | **6** |

*Why each number.* Each of the 6 3-PGA needs one ATP (to make the acyl-phosphate) and one NADPH (to reduce it), giving 6 and 6. Each of the 3 RuBP needs one ATP at the last step, giving 3. Rubisco needs neither. Its reaction is strongly downhill by itself, and it is paid for by the energy already stored in RuBP. Per CO₂ fixed, the bill is $9 \div 3 = 3$ ATP and $6 \div 3 = 2$ NADPH, a 3:2 ratio.

**Worked Example 2: block Rubisco.** Say a poison inhibits Rubisco (Rubisco gets no CO₂ or RuBP turnover).

- *Step 1 (locate):* Rubisco is the fixation step, so the block sits between RuBP + CO₂ and 3-PGA.
- *Step 2 (before the block):* RuBP is no longer consumed. Regeneration keeps making it from the existing G3P, so **RuBP accumulates**.
- *Step 3 (after the block):* 3-PGA is no longer made. Reduction keeps consuming it, so **3-PGA falls**.
- *Step 4 (system effect):* once the downstream pool drains, regeneration also runs out of G3P. The whole cycle stalls, and ATP and NADPH go unused and build up in the stroma.

> [!question] Faded Step: light turned off, CO₂ still available  
> Light is switched off. For several seconds, enzymes and stored carbon remain, but no new ATP or NADPH are made. Fill in the blanks, then compare: (a) Which step runs out of fuel first, fixation, reduction, or regeneration's last step? (b) What does Rubisco do for the next few seconds? (c) Predict whether RuBP and 3-PGA rise or fall.

> [!check]- Answer & Why  
> (a) Reduction and regeneration's ATP step run short first, because both spend ATP, and reduction also spends NADPH. (b) Rubisco keeps going briefly, since it needs only CO₂ and RuBP. It converts RuBP into 3-PGA. (c) **3-PGA rises and RuBP falls.** Fixation continues, but 3-PGA cannot be reduced and RuBP cannot be rebuilt, so carbon piles up at the step just before the shortage and drains from the cycle's start. Light never reaches CO₂ directly. It acts through the ATP and NADPH supply.

**Misconception repair.**

- **"The dark reactions work at night."** The old name *dark reactions* invites this. They need ATP and NADPH, which only the light reactions make, and several Calvin-cycle enzymes are switched on by light-dependent changes in the stroma. In the dark, the ATP and NADPH supply collapses and the cycle stalls. "Light-independent" only means no photon strikes these steps. It does not mean light is irrelevant to them.
- **"Light reduces CO₂ directly."** Light is absorbed in the thylakoid membrane and makes ATP and NADPH there. NADPH, not a photon, gives electrons to 3-PGA. If you place a photon on the carbon, you have skipped the ATP and NADPH stage.

### Exit Check (Production & Transfer)

> [!question] 1. Causal explanation  
> Why can only 1 of every 6 G3P leave the cycle? What would happen to carbon fixation if all 6 left? Answer using the carbon counts.

> [!check]- Answer & Why  
> Six G3P hold 18 carbons. Rebuilding the 3 RuBP that began the round takes 15 carbons, which is 5 G3P. That leaves 3 carbons, or 1 G3P, as true profit. If all 6 left, no RuBP would be regenerated, nothing would be left for Rubisco to attach CO₂ to, and fixation would stop after one round. The acceptor must be conserved, just as oxaloacetate is in the citric acid cycle.

> [!question] 2. Bottleneck application  
> A chloroplast's stroma holds 27 ATP and 12 NADPH, all it will receive for now. Using the ledger, how many CO₂ can it fix? Which carrier runs out first, and how much of the other is left over?

> [!check]- Answer & Why  
> Each CO₂ needs 3 ATP and 2 NADPH. ATP allows $27 \div 3 = 9$ CO₂. NADPH allows $12 \div 2 = 6$ CO₂. The smaller value governs, so **6 CO₂ are fixed**, and NADPH is the limiting carrier. Six CO₂ use $6 \times 3 = 18$ ATP, leaving $27 - 18 = 9$ ATP unused. This is the one-way-chain bottleneck rule: the scarcest input sets throughput. Linear versus cyclic electron flow, tuned in ch08.it03, is how the light reactions adjust the ATP:NADPH ratio to suit this 3:2 demand.

> [!question] 3. Novel perturbation  
> A drug blocks only the NADPH-using reduction step (1,3-bisphosphoglycerate → G3P) and nothing else. In steady light and CO₂, predict the direction of change of 3-PGA, RuBP, and the NADPH:NADP⁺ ratio.

> [!check]- Answer & Why  
> **3-PGA (and the acyl-phosphate just before the block) rises, RuBP falls, and NADPH:NADP⁺ rises.** Fixation continues briefly and makes 3-PGA, but nothing converts it onward, so it piles up before the block. With no new G3P, regeneration cannot rebuild RuBP, so RuBP drains. NADPH is no longer consumed by this step, so the reduced form accumulates. This follows the crossover rule: before a block, material piles up; after it, material falls.

### Retention Anchors

**Core primitives.**

- *Fix:* Rubisco joins CO₂ to the five-carbon RuBP, and the six-carbon product splits into two 3-PGA.
- *Reduce:* ATP and NADPH convert 3-PGA to G3P, which is glycolysis's payoff run backward.
- *Regenerate:* 5 of every 6 G3P are reshuffled into RuBP, with one ATP per RuBP at the last step.
- *Ledger:* 3 CO₂ → 1 net G3P costs 9 ATP and 6 NADPH, or 3 ATP and 2 NADPH per CO₂. A full glucose (6 CO₂) costs 18 ATP and 12 NADPH.

**Causal edges.**

- Light → ATP and NADPH (light reactions) → reduction and regeneration → net sugar. Light never acts on CO₂ directly.
- Block fixation: RuBP up, 3-PGA down. Cut ATP and NADPH: 3-PGA up, RuBP down.
- The scarcest carrier (ATP or NADPH) sets throughput.

**Boundary conditions.**

- The ledger counts only the cycle itself. It excludes the extra cost of a competing Rubisco reaction, which the next unit (ch08.it05) takes up, and it excludes the cost of exporting sugar out of the chloroplast.
- Numbers like 3:2 are idealized stoichiometry, and real flux varies with conditions.
- How light switches the cycle's enzymes on and off was only noted here, not traced.
