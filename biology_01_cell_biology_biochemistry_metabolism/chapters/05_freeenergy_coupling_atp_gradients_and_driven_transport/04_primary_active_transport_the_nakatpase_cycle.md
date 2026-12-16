## Primary Active Transport: The Na+/K+-ATPase Cycle

> [!note] Verification status  
> [Unverified] The ion concentrations, the membrane voltage, and the ATP ΔG used below are rounded, textbook-style illustrative values. I cannot verify them against a source in this unit, and real values vary by cell type. The arithmetic and the sign logic are deductions from the ΔG rules you already have, and the four-state cycle is a simplified sketch.

### Advance Organizer

**Where this sits.** In this chapter you built three tools:

- ATP hydrolysis is strongly favorable in cells because the cell holds [ADP][Pi]/[ATP] far below equilibrium. A shared intermediate lets it pay for an uphill reaction (ch05.it02).
- An ion's "push" across a membrane has a concentration term and a voltage term (ch05.it03).
- A carrier is a protein whose binding site is open to one side, then the other (ch03.it03).

**The problem this unit solves.** Cells keep Na+ low inside and K+ high inside, and both gradients point *uphill* relative to what diffusion would produce. A channel or plain carrier only lets ions slide downhill. Something must push ions uphill without breaking thermodynamics.

**The answer in one sentence.** The Na+/K+-ATPase (a **pump**, meaning a transporter that moves ions uphill using a chemical energy source) is a carrier whose orientation and ion affinity are switched by a phosphate group taken from ATP. That makes it the shared-intermediate idea built into a conformational cycle.

**Terms we'll use.**

- *Phosphorylation* means attaching a phosphate group to a molecule.
- *Affinity* is how tightly a site binds a ligand. Low Kd means high affinity.
- *Occluded* means the bound ion is sealed inside the protein, open to neither side.
- *Electrogenic* means the transport moves net electric charge.

### Entry Prediction

> [!question] Entry Prediction  
> Take a plain alternating-access carrier for Na+ with no ATP. Its site is open inside, then open outside, in rapid exchange. Both orientations bind Na+ equally tightly.  
> (a) Which way would it move Na+ if inside has 12 mM and outside has 145 mM?  
> (b) For the carrier to be a *pump*, what two things about the site must ATP change, and why those two?
>
> > [!check]- Answer & Why  
> > (a) It moves Na+ **inward**, down the gradient. With equal affinity on both faces, it binds more often on the crowded outside, and the cycle carries those ions in. Carriers only lower barriers, so direction follows the gradient.  
> > (b) ATP must change the **orientation** and the **affinity**, and the two must be linked in a specific way. The site must grab Na+ tightly while facing the low-Na+ side, then face the high-Na+ side while holding Na+ loosely. Then it will let go there. Controlling when the site faces each side is what stops the carrier from simply equilibrating.

### Intuition to Formalism (Concreteness Fading)

**Stage 1: concrete analogy.** Picture a revolving door with a spring latch. People enter from the inside lobby. The door only turns when someone presses a coin-operated lever, which converts the coin into a latched, turned door. Once it has turned to face the street, the latch releases people there, and the lever resets.

- The *coin* is ATP, which is consumed.
- The *latch* is the phosphate bound to the protein.
- The door can't turn back before releasing its passengers, because the latch holds it. That is why the net movement has a direction.

**Stage 2: representational table and diagram.** The pump (a P-type pump, named because it is phosphorylated during its cycle) passes through four states. Phosphorylation happens on an **aspartate side chain**, which is a carboxyl from your functional-group vocabulary.

| State | Site faces | Na+ affinity | K+ affinity | Phosphate | Event |
| --- | --- | --- | --- | --- | --- |
| **E1** | inside | high | low | none | binds 3 Na+ and ATP |
| **E1~P (occluded)** | sealed | (Na+ trapped) | – | on the pump | ATP's phosphate moves onto the pump (ADP leaves) |
| **E2-P** | outside | low | high | on the pump | releases 3 Na+ out, binds 2 K+ from outside |
| **E2 (occluded)** | sealed | – | (K+ trapped) | removed | phosphate hydrolyzed off (Pi leaves); ATP binds, K+ released inside |

```mermaid
flowchart TD
  A["E1 — site faces INSIDE<br/>high Na+ affinity<br/>binds 3 Na+ and ATP"]
  B["E1~P — Na+ occluded<br/>phosphate moves ATP to pump<br/>ADP leaves"]
  C["E2-P — site faces OUTSIDE<br/>low Na+ affinity, high K+ affinity<br/>3 Na+ released, 2 K+ bind"]
  D["E2 — K+ occluded<br/>phosphate removed as Pi"]
  A -->|"phosphorylation"| B
  B -->|"orientation flips"| C
  C -->|"K+ binding triggers dephosphorylation"| D
  D -->|"ATP binds, K+ released inside"| A
```

**Why the order matters.** Phosphorylation occurs *after* Na+ is bound inside, so the energy is spent while the cargo is loaded. The phosphate then locks the pump into the outward-facing, low-Na+-affinity state. That is the shared intermediate: the phosphate is a covalent link between "ATP got spent" and "the site flipped and lost its grip on Na+."

**Stage 3: abstract invariant.** Per cycle the pump moves 3 Na+ out and 2 K+ in per 1 ATP. For an ion moving from source to destination:

$$
\Delta G_{\text{move}} = RT\ln\frac{[X]_{\text{dest}}}{[X]_{\text{source}}} + zF\,(\psi_{\text{dest}}-\psi_{\text{source}})
$$

The summed condition for forward operation is

$$
\Delta G_{\text{ATP}} + \sum \Delta G_{\text{move}} < 0
$$

#### Worked Example: the energy budget of one cycle

**Given** (illustrative, see the verification note): at 37 °C, $RT \approx 2.58$ kJ/mol, and $F \approx 96.5$ kJ/(V·mol).

- Na+: 12 mM inside, 145 mM outside.
- K+: 140 mM inside, 4 mM outside.
- Inside is 70 mV more negative than outside, so $\psi_{\text{out}}-\psi_{\text{in}} = +0.070$ V.
- $\Delta G_{\text{ATP}} \approx -50$ kJ/mol, taken from the −50 to −60 range in your background.

**Step 1: one Na+ moving out.**

- Concentration term: $2.58\ln(145/12) \approx 2.58 \times 2.49 \approx +6.4$ kJ/mol. This is uphill, because it moves toward the crowded side.
- Voltage term: $+1 \times 96.5 \times 0.070 \approx +6.8$ kJ/mol. This is uphill too, because a positive ion is leaving a negative interior.
- Total: **+13.2 kJ/mol** per Na+.

**Step 2: one K+ moving in.**

- Concentration term: $2.58\ln(140/4) \approx 2.58 \times 3.56 \approx +9.2$ kJ/mol. This is uphill.
- Voltage term: moving a positive ion *toward* the negative interior gives −6.8 kJ/mol, which is downhill.
- Total: **+2.4 kJ/mol** per K+.

**Step 3: sum over the cycle.**

- Na+: $3 \times 13.2 = 39.6$ kJ/mol.
- K+: $2 \times 2.4 = 4.8$ kJ/mol.
- Total: **≈ +44 kJ/mol**.

**Step 4: pay with ATP.** The summed ΔG is $-50 + 44 = -6$ kJ/mol, which is negative, so the cycle runs forward. The pump makes up the 44 kJ/mol deficit with 50 kJ/mol from ATP.

**Step 5: check the idea against ΔG°'.** If the cell used the standard-state $\Delta G^{\circ\prime} \approx -30$ kJ/mol instead, the sum would be $-30 + 44 = +14$ kJ/mol, so the pump would not run. The pump works because the cell holds ATP far from equilibrium (ch05.it01).

#### Faded Example 1

Same pump, but a hyperpolarized cell whose inside is **90 mV** more negative than outside. Concentrations and ΔG_ATP are unchanged.

> [!question] Faded Step A  
> What is the voltage term for one Na+ leaving, and what is the net voltage contribution to the cycle?
>
> > [!check]- Answer & Why  
> > One Na+ leaving: $96.5 \times 0.090 \approx +8.7$ kJ/mol. For the cycle, 3 positive charges go out and 2 come in, so the net voltage term is one charge × 8.7 = **+8.7 kJ/mol**. The K+ ions' voltage terms cancel part of the Na+ terms, leaving only the *net* charge moved.

> [!question] Faded Step B  
> The concentration terms were 3(6.4) + 2(9.2) = 37.6 kJ/mol. What is the total cycle cost at −90 mV, and does a −50 kJ/mol ATP still pay for it?
>
> > [!check]- Answer & Why  
> > Total = 37.6 + 8.7 = **46.3 kJ/mol**. The summed ΔG is $-50 + 46.3 = -3.7$ kJ/mol, so the cycle still runs forward, with less margin. A more negative interior makes every outward Na+ cost more.

### First-Principles Mechanism & Misconceptions

**Why the cycle forces direction.** Two properties are tied together: which side the site faces, and which ion it binds tightly. The phosphate makes this possible.

- Before phosphorylation, the open-inside state E1 binds Na+ tightly. Inside, Na+ is scarce but still enough to fill the site.
- Phosphorylation shifts the population of protein states toward E2-P, where the site faces outside and holds Na+ loosely. This is the allostery idea from ch02.it04: a ligand (here, a covalent phosphate) shifts which conformation is most stable.
- At the outside face the Na+ affinity is low and the Na+ concentration is high. The site still lets go, because the affinity drop is large enough, and it binds K+ instead, since K+ affinity is high in E2-P.
- Hydrolyzing the phosphate removes the shift, and the cycle resets.

The cycle repeats while it stays net-forward. The energy comes from ATP, but direction comes from the *ordering*: phosphate added before the flip, removed after K+ binds.

**Electrogenic.** Each cycle moves 3 positive charges out and 2 in, a net of one positive charge outward. That makes the pump *electrogenic*. The next unit takes up what this does to the membrane voltage.

**Thermodynamic ceiling and reversibility.**

- *Ceiling:* the pump can only push until $\sum \Delta G_{\text{move}} = |\Delta G_{\text{ATP}}|$. Past that, the cycle's summed ΔG is zero, so it stalls.
- *Reversal:* if the gradients grow until $\sum \Delta G_{\text{move}} > |\Delta G_{\text{ATP}}|$, the forward sum is positive. The reverse sum is negative, so the cycle runs backward. Ions leak *down* their gradients through the pump and ADP + Pi are turned into ATP. This follows from "the sign of ΔG sets direction" and applies to any coupled process. [Unverified] I recall that experiments in red blood cells and reconstituted vesicles have observed reversal, but I cannot verify that here.

**Boundary condition.** The 3:2:1 stoichiometry belongs to *this* pump. Other P-type pumps use different numbers, and stoichiometry sets the energy budget. The same cycle logic (phosphorylate, flip, dephosphorylate) still applies.

#### Misconception 1: "Pumps defy thermodynamics by moving ions uphill for free."

> [!question] Predict  
> If a pump moved 3 Na+ uphill with no energy source, what would be wrong with the ledger? What actually pays?
>
> > [!check]- Refute & Repair  
> > **Refute:** moving ions uphill costs about +44 kJ/mol per cycle in our example. A process with positive ΔG alone does not run, and no part of the pump changes that.  
> > **Repair:** a larger *downhill* reaction pays. ATP hydrolysis at cell conditions gives about −50 kJ/mol, so the sum is negative. Thermodynamics is intact. The pump is a device that ties the two ΔGs together.

#### Misconception 2: "ATP hydrolysis just heats the pump."

> [!question] Predict  
> If ATP were hydrolyzed freely in solution near a pump, would Na+ move? What must happen to the phosphate for the pump to use the energy?
>
> > [!check]- Refute & Repair  
> > **Refute:** free hydrolysis does release heat, and ions would not move. Energy released as heat cannot be reused to flip a site.  
> > **Repair:** the phosphate is first transferred *onto an aspartate on the pump* (a shared intermediate). The pump holds that covalent phosphate through the flip and releases it only afterward. The energy is captured as a change in the protein's preferred conformation and in its ion affinities.

### Contrasting Cases

| Case | Phosphate step? | Goes uphill? | Energy source | What it shows |
| --- | --- | --- | --- | --- |
| **Na+/K+-ATPase** | yes | yes (Na+ and K+) | ATP, summed ΔG ≈ −6 kJ/mol in the example | the full cycle; 3 Na+ + 2 K+ per ATP |
| **Ca²⁺ pump of the endoplasmic reticulum (SERCA), same P-type logic** | yes | yes (Ca²⁺) | ATP | same cycle, different stoichiometry |
| **GLUT uniporter (non-example)** | no | no | none | alternating access *without* coupling; moves down the gradient only |

**Worked check on SERCA.** [Unverified] I recall ~2 Ca²⁺ per ATP and roughly 100 nM cytosolic vs 1 mM lumenal Ca²⁺, a 10⁴-fold ratio. [Inference] Taking the voltage across that membrane as roughly zero (an assumption, not established here): each Ca²⁺ costs $2.58\ln(10^4) \approx 23.8$ kJ/mol, so 2 Ca²⁺ cost ≈ 47.6 kJ/mol. That is close to the 50 kJ/mol ATP provides, so the ceiling is nearly reached. This shows how stoichiometry sets the budget.

**Contrast point.** GLUT has the alternating-access machinery but no phosphate, so nothing biases which face holds the cargo tightly. SERCA and the Na+/K+-ATPase have it.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back: list the four states of the cycle in order. For each, say which side the site faces (or whether it is occluded), which ion is bound, and whether the pump carries a phosphate.
>
> > [!check]- Answer & Why  
> > (1) E1: faces inside; binds 3 Na+ and ATP; no phosphate. (2) E1~P: occluded Na+; phosphate on the aspartate. (3) E2-P: faces outside; releases 3 Na+ and binds 2 K+; phosphate still on. (4) E2: occluded K+; phosphate removed; then ATP binding releases K+ inside and the pump returns to E1. Phosphorylation comes *before* the flip and dephosphorylation *after* K+ binding. That order is what fixes the direction.

> [!question] 2. Discrimination  
> Which of these is primary active transport: (a) K+ leaving a cell through a K+ channel, (b) glucose moving through a GLUT uniporter, (c) Ca²⁺ moved into the ER by a pump that is phosphorylated during its cycle, (d) water crossing the membrane by osmosis?
>
> > [!check]- Answer & Why  
> > Only **(c)**. Primary active transport needs an energy source coupled directly to the transport step, here via phosphate. (a), (b), and (d) all move down gradients and need no coupling, even though (b) uses a carrier.

> [!question] 3. Novel transfer  
> At −70 mV with the same concentrations, a cell's ATP ΔG falls to **−40 kJ/mol**. Using the ≈ +44 kJ/mol cycle cost, what does the summed ΔG tell you the pump does? Then give the ATP |ΔG| at which the pump stalls.
>
> > [!check]- Answer & Why  
> > Forward sum = −40 + 44 = **+4 kJ/mol**, so the forward cycle will not run. The reverse is −4 kJ/mol, so the pump tends to run *backward*, letting ions flow down their gradients and making ATP. The stall point is where the forward sum is zero: $|\Delta G_{\text{ATP}}| = 44$ kJ/mol. This works because ΔG, not rate, sets direction, and the energy budget is simply the sum.

> [!question] 4. Spiral link (ch02.it04)  
> In allostery terms, what does the phosphate do to the pump's conformational ensemble, and why does that explain why Na+ is released outside?
>
> > [!check]- Answer & Why  
> > The covalent phosphate acts like an allosteric ligand. It shifts the population from E1 toward E2-P, where the site faces outside and has low Na+ affinity. With low affinity and high outside Na+, the site still lets go because the drop in Kd makes release favorable. Removing the phosphate shifts the population back.

### Retention Anchors

**Primitives**

- A P-type pump is an alternating-access carrier whose phosphate controls orientation *and* affinity.
- Per cycle: 3 Na+ out, 2 K+ in, 1 ATP, with net +1 charge outward (electrogenic).
- The ion cost of a cycle is $\sum[RT\ln(\text{ratio}) + zF\Delta\psi]$.

**Causal edges**

- ATP → phosphate on aspartate → pump shifts to E2-P → low Na+ affinity facing outside → Na+ released uphill.
- K+ binding → dephosphorylation → reset to E1 → K+ released inside.
- Uphill cost ≤ $|\Delta G_{\text{ATP}}|$, so the pump is forward-running; a larger cost stalls it or reverses it.

**Refuted misconceptions**

- Pumps do not move ions uphill for free: the summed ΔG is negative.
- ATP energy is not just heat: it is captured in a covalent phosphate that changes affinity and orientation.

**Boundary:** stoichiometry sets the energy budget, and it varies among pump types.
