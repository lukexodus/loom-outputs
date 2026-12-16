## Glycolysis I: The Investment Phase

### Advance Organizer

**Where we are.** Glycolysis is a chain of ten enzyme-catalyzed steps in the cytosol that turns one six-carbon glucose into two three-carbon molecules. This unit covers only the first five steps, the **investment phase**: the cell spends energy to prepare the sugar before any energy is collected.

**What you already have.**

- *Channels and carriers (ch03.it03):* a GLUT-type carrier moves glucose passively, downhill in concentration, and never pumps it uphill.
- *Energy coupling (ch05.it02):* an uphill reaction proceeds when it shares an intermediate with ATP hydrolysis, so that the summed ΔG is negative.
- *Electron carriers (ch06.it01):* NAD⁺/NADH and FAD/FADH₂ shuttle electron pairs. You will not need them here, because **no electrons move in these five steps**. Everything is phosphate transfer and rearrangement.

**The problem this phase solves.** The cell must (1) keep glucose once it arrives, (2) get it into a shape that can be cut, (3) pass a point of no return, and (4) cut it into pieces the later steps accept. We read each step as a state change with a purpose: **trap, rearrange, commit, split**.

> [!question] Entry Prediction  
> A cell sits in blood with 5 mM glucose. Glucose enters through GLUT, which is passive. The first thing the cell does with glucose is spend one ATP to attach a phosphate to it.  
> Predict: does that phosphorylation make glucose uptake easier, harder, or leave it unchanged? Give a reason in terms of gradients and charge.
>
> > [!check]- Answer & Why  
> > It makes uptake **easier**, in two ways. First, the phosphate group carries about −2 charge at pH 7, and ions barely cross the hydrophobic core of a membrane. The product is therefore stuck inside. Second, GLUT binds *glucose* by shape and hydrogen-bond pattern, and the phosphorylated sugar no longer fits. Because phosphorylation removes free glucose, the inside concentration stays low, so the inward gradient (5 mM outside versus a very low level inside) persists and GLUT keeps carrying glucose in. ATP never drives the transport. It drives the chemistry that maintains the gradient.

### Concrete-to-Abstract Model

**Concrete case.** Follow one glucose and number its carbons C1 to C6. Glucose has a carbonyl group (C=O) at C1 and hydroxyl groups (−OH) elsewhere. The five steps below each change exactly one thing.

| Step | Enzyme | What changes | Purpose | ΔG°′ (kJ/mol) | Approx. in-cell ΔG (kJ/mol) |
| --- | --- | --- | --- | --- | --- |
| 1 | Hexokinase | ATP gives a phosphate to C6 | **Trap** | −16.7 | about −33 |
| 2 | Phosphoglucose isomerase | Carbonyl moves from C1 to C2 | **Rearrange** | +1.7 | near 0 |
| 3 | Phosphofructokinase-1 (PFK-1) | ATP gives a phosphate to C1 | **Commit** | −14.2 | about −22 |
| 4 | Aldolase | C3–C4 bond breaks: 6 C becomes 3 C + 3 C | **Split** | +23.8 | near 0 |
| 5 | Triose phosphate isomerase (TPI) | One three-carbon piece converts into the other | **Interconvert** | +7.5 | near 0 |

The in-cell values are rounded textbook figures, and they vary by tissue and conditions.

```mermaid
flowchart TD
  OUT["Glucose outside, 5 mM"] -->|"GLUT: passive, down the gradient"| IN["Free glucose, 6 C"]
  IN -->|"1 Hexokinase, ATP to ADP: TRAP"| G6P["Glucose-6-phosphate, charge about -2"]
  G6P -->|"2 Isomerase: REARRANGE"| F6P["Fructose-6-phosphate"]
  F6P -->|"3 PFK-1, ATP to ADP: COMMIT"| FBP["Fructose-1,6-bisphosphate, charge about -4"]
  FBP -->|"4 Aldolase: SPLIT"| DHAP["DHAP, 3 C, one phosphate"]
  FBP -->|"4 Aldolase: SPLIT"| G3P["G3P, 3 C, one phosphate"]
  DHAP <-->|"5 TPI: INTERCONVERT"| G3P
  G3P --> NEXT["Next unit: the payoff phase"]
```

**Why each step does its job.**

*Step 1, trap.* Hexokinase couples two reactions through a shared phosphate:

$$
\text{glucose} + P_i \rightarrow \text{G6P} + H_2O \quad (\Delta G^{\circ\prime}\approx +13.8)
$$

$$
\text{ATP} + H_2O \rightarrow \text{ADP} + P_i \quad (\Delta G^{\circ\prime}\approx -30.5)
$$

The sum is about −16.7 kJ/mol, so the reaction is strongly downhill. This is the ch05.it02 pattern: the phosphate is transferred to glucose through the enzyme, not released into solution.

*Step 2, rearrange.* Glucose-6-phosphate has its carbonyl at C1. Fructose-6-phosphate has it at C2. This shift looks pointless until step 4.

*Step 3, commit.* G6P and F6P are crossroads, because the cell has other uses for them. Fructose-1,6-bisphosphate (F1,6BP) is different: PFK-1 makes it by a strongly downhill step, so it will not slide backward. This is also the step the cell tunes to speed up or slow down glycolysis. How it tunes it comes later in this chapter.

*Step 4, split.* A carbonyl makes the bond two atoms away from it easy to break. With the carbonyl at C2, that is the C3–C4 bond, which cuts the chain **in the middle**. With the carbonyl still at C1, the same chemistry would cut C2–C3, giving a useless 2 C + 4 C split. So the order follows from the chemistry: isomerize before cleaving. This is a simplified view of the real mechanism.

Phosphates sit at C1 and C6, so each half inherits one phosphate. Both halves are therefore charged and trapped.

*Step 5.* Only one of the two three-carbon pieces, glyceraldehyde-3-phosphate (G3P), is accepted by the next phase. The other, dihydroxyacetone phosphate (DHAP), is converted into it by TPI, so that all six carbons continue.

**Invariants.** Atoms are conserved: 6 C becomes 3 C + 3 C. Two ATP are spent. Two phosphate groups are added, one ending up on each three-carbon piece.

### Worked → Faded Practice + Misconception Repair

**Worked Example 1: why can aldolase run if its ΔG°′ is +23.8?**

The standard state assumes 1 M of everything. Cells do not. Use $\Delta G = \Delta G^{\circ\prime} + RT\ln Q$ with $RT \approx 2.58$ kJ/mol at 37 °C. These concentrations are illustrative round numbers, not measurements: [F1,6BP] = 30 µM, [DHAP] = 100 µM, [G3P] = 5 µM.

1. Write Q for the reaction F1,6BP → DHAP + G3P: $Q = \dfrac{[\text{DHAP}][\text{G3P}]}{[\text{F1,6BP}]}$.
2. Plug in: $Q = \dfrac{(1\times10^{-4})(5\times10^{-6})}{3\times10^{-5}} \approx 1.7\times10^{-5}$ M.
3. Take the log: $\ln Q \approx -11.0$.
4. Compute the correction: $2.58 \times (-11.0) \approx -28.4$ kJ/mol.
5. Add: $\Delta G \approx 23.8 - 28.4 = -4.6$ kJ/mol.

**Interpretation.** Aldolase is only *slightly* downhill. It works because Q is held far below K by later steps removing the products. It stays near equilibrium, so it is reversible. Direction is fixed by the strongly downhill steps 1 and 3, not by aldolase.

> [!question] Faded Step 1  
> Suppose F1,6BP rises tenfold to 300 µM while DHAP and G3P stay fixed. Without redoing the whole calculation, how does Q change, and what is the new aldolase ΔG?
>
> > [!check]- Answer & Why  
> > Q is divided by 10, so $\ln Q$ falls by $\ln 10 \approx 2.30$. ΔG shifts by $2.58 \times (-2.30) \approx -5.9$ kJ/mol, giving about $-4.6 - 5.9 = -10.5$ kJ/mol. More substrate pushes the reaction forward harder. This is the same rule as "Q below K means net forward".

> [!question] Faded Step 2  
> Aldolase is blocked by a drug. Name the metabolite that piles up directly before the block and the ones that fall after it. Why does the pile-up form there?
>
> > [!check]- Answer & Why  
> > F1,6BP piles up, because steps 1–3 keep making it but the block stops its removal. This is the bottleneck rule from earlier units: in a one-way chain the stage before the slowest step accumulates. DHAP and G3P fall because their supply is cut off. Upstream sugar phosphates (G6P, F6P) also rise somewhat as flux slows.

**Misconception repair.**

- **"Glucose uptake is ATP-driven transport."** GLUT is passive, so flux follows the gradient. Take net flux in the linear regime as $J \approx k(C_{out} - C_{in})$, with $C_{out} = 5$ mM. With hexokinase running and free internal glucose near 0.1 mM, $J \approx 4.9k$. Block hexokinase and free glucose climbs toward 5 mM, so $J \to 0$. ATP does not push glucose through GLUT. It keeps free glucose low by converting it to something GLUT cannot carry. At high glucose the carrier saturates at $J_{max}$ (ch03.it04), but the logic is the same.
- **"Early ATP spending is wasted."** Each phosphate has a job. It traps the sugar (charge), marks the commitment point, and places one phosphate on *each* three-carbon half. Those phosphate groups are what the next unit's energy-capturing steps use. The ATP is a deposit, not a loss.

**Boundary conditions.** Tissue-specific hexokinase forms differ in detail, but the trap logic holds. Other sugars enter by their own routes, which converge on these same intermediates (for example DHAP or G3P). The order of steps 2 and 4 reflects chemistry, not arbitrary convention.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Causal Explanation  
> A drug blocks hexokinase in a cell exposed to 5 mM glucose. Predict (a) the free glucose concentration inside over time, (b) the net glucose uptake rate, and (c) why ATP consumption by this step stops. Explain using gradients, not "the cell stops wanting glucose".
>
> > [!check]- Answer & Why  
> > (a) Free internal glucose rises toward 5 mM, because nothing converts it. (b) Net uptake falls toward zero, because GLUT flux follows $C_{out} - C_{in}$ and the gradient vanishes. Glucose is still crossing both ways, but there is no net movement. (c) Hexokinase is the step that spends ATP on glucose, so blocking it stops that use of ATP. The cause chain is: block, free glucose accumulates, gradient collapses, uptake stalls.

> [!question] Exit Check 2: Novel Application  
> A cell carries a mutation that blocks TPI but leaves every other investment-phase enzyme working, and it is fed glucose. (a) Which three-carbon molecule accumulates? (b) What fraction of the glucose carbon can enter the next phase directly, and why? (c) Would aldolase run faster or slower than normal, in terms of Q?
>
> > [!check]- Answer & Why  
> > (a) DHAP accumulates, because aldolase still makes it but TPI no longer converts it. (b) About half. Each glucose gives one DHAP (3 C) and one G3P (3 C), and only G3P is accepted downstream. Carbon conservation gives 3 of 6 C. (c) Slower. DHAP builds up, so Q for aldolase, $[\text{DHAP}][\text{G3P}]/[\text{F1,6BP}]$, rises toward K. ΔG moves toward zero and the net forward rate falls, so F1,6BP also backs up.

### Retention Anchors

**Core primitives.**

- Phosphorylation adds charge, so the product cannot leak out of the membrane.
- Each step is a state change with a purpose: trap (hexokinase), rearrange (isomerase), commit (PFK-1), split (aldolase), interconvert (TPI).
- Counts: 2 ATP spent, 6 C becomes 3 C + 3 C, one phosphate on each half.

**Causal edges.**

- Phosphorylation lowers free glucose, which keeps the GLUT gradient inward.
- Isomerization moves the carbonyl to C2, which lets aldolase cut in the middle.
- Strongly downhill steps (1 and 3) fix direction. Near-equilibrium steps (2, 4, 5) stay reversible.
- Removing products keeps Q below K, so even uphill-standard steps (4, 5) proceed.
- Blocking step k makes the metabolite just before it pile up and those after it fall.

**Boundaries.**

- ΔG°′ is a standard-state number. Actual ΔG depends on Q.
- GLUT is passive. ATP acts through hexokinase's chemistry, not through the carrier.
- The step order comes from chemistry (isomerize before cleaving). Other sugars join at DHAP or G3P by their own routes.

**Next:** ch06.it03 begins from the three-carbon phosphates and examines how the payoff phase captures energy.
