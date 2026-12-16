## Pathways and Electron Carriers: NAD+/NADH and FAD/FADH2

### Advance Organizer

**Where you are.** Chapter 6 treats glycolysis and fermentation as a *causal state machine*: a system with a current state, rules for moving between states, and inputs that change those rules. Before we meet any specific pathway, you need two reading tools. One is how a pathway is wired. The other is what the small molecules called *electron carriers* do inside it.

**One-sentence refreshers:**

- *ch00.it08:* A hydroxyl (–OH) carbon and a carbonyl (C=O) carbon are the two groups we will track.
- *ch00.it10:* Oxidation is loss of electrons, reduction is gain, and $\Delta G^{\circ\prime} = -nF\Delta E^{\circ\prime}$ converts a voltage gap into free energy.
- *ch04.it01:* An enzyme lowers the activation barrier but leaves $\Delta G$ and $K$ unchanged.
- *ch05.it02:* Reactions couple through a shared intermediate, and their $\Delta G$ values add.

**Terms we will use (pre-trained):**

- A **coenzyme** is a small helper molecule that an enzyme needs alongside it.
- A **dehydrogenase** is an enzyme that removes hydrogen from a substrate and hands it to a coenzyme.
- A **hydride** ($\text{H}^-$) is a proton plus two electrons, which is a pair of electrons riding on a hydrogen nucleus.

**Problem this unit solves.** Given any step in a pathway, you should be able to answer four questions:

1. What was oxidized?
2. Which carrier was reduced?
3. Is the step near equilibrium or one-way *in the cell*?
4. How does the carrier's oxidized-to-reduced ratio push the step?

**Spiral link (ch00.it06):** A cell is an open system at steady state. A level can stay constant while material flows through it, like a leaky bucket with inflow equal to outflow. The carrier ratio is exactly such a level.

> [!question] Entry Prediction  
> A cell has a small, fixed total supply of NAD+ plus NADH. A dehydrogenase converts an alcohol group (C–OH) into a ketone (C=O) by reducing NAD+ to NADH. A toxin then blocks every process that normally uses up NADH, while the dehydrogenase itself stays fully intact and the alcohol is plentiful.
>
> Predict what happens to the NAD+/NADH ratio over time, and what happens to the alcohol-to-ketone step. Commit to a causal chain before you read on.

> [!check]- Answer & Why  
> The NAD+/NADH ratio falls, and the alcohol-to-ketone step slows and eventually stalls. It may even run backward.
>
> 1. Each turnover converts one NAD+ into NADH, and nothing converts NADH back, so the sum stays fixed while the ratio shifts toward NADH.
> 2. The reaction quotient $Q$ contains $[\text{NADH}]/[\text{NAD}^+]$, so a falling ratio raises $Q$.
> 3. As $Q$ approaches $K$, $\Delta G$ approaches zero, and net flux vanishes.
>
> Nothing is wrong with the enzyme and the fuel has not run out. The *oxidized carrier* ran out. The rest of this unit makes that chain quantitative.

### Concrete-to-Abstract Model

#### Step 1: Tracking electrons with carbon bookkeeping

Electrons are invisible, so we track them with a counting rule from electronegativity (ch00.it10). For each carbon atom:

- Each bond to **H** counts **−1**, because H is less electronegative than C (2.20 vs 2.55), so the carbon gains a share of the electrons.
- Each bond to **O** counts **+1**, and a double bond counts +2, because O pulls electrons away from carbon.
- Each bond to another carbon counts **0**.

The sum is the carbon's *oxidation state*. It is bookkeeping, not a literal charge.

| Carbon type | Bonds on that carbon | Oxidation state |
| --- | --- | --- |
| CH₃ (end of chain) | 3 H, 1 C | −3 |
| CH₂ (inside a chain) | 2 H, 2 C | −2 |
| Primary alcohol (–CH₂OH) | 2 H, 1 O, 1 C | −1 |
| Secondary alcohol (>CHOH) | 1 H, 1 O, 2 C | 0 |
| Aldehyde (–CHO) | 1 H, C=O (+2), 1 C | +1 |
| Ketone (>C=O) | C=O (+2), 2 C | +2 |
| Carboxylate (–COO⁻) | C=O (+2), 1 O (+1), 1 C | +3 |
| CO₂ | two C=O | +4 |

**Reading the table.** Moving *down* the table is oxidation, and electrons leave the carbon. A carbon-rich molecule is a good fuel because its carbons sit high in the table, with many C–H bonds and few C–O bonds. Fat-like CH₂ carbons sit at −2. Sugar carbons average 0. CO₂ at +4 is the bottom of the ladder. The distance a carbon falls is the number of electrons it releases: 2 electrons for alcohol → ketone, 4 for a CH₂ carbon all the way to a carbon at +2.

Two things to remember:

- **Where electrons leave a fuel:** at carbons whose C–H bond is replaced by a C–O bond.
- **Where they go:** onto a carrier.

#### Step 2: The carriers

A dehydrogenase pulls a hydride off the carbon (the C–H bond leaves with *both* its electrons) and the –OH proton drops into water. For a secondary alcohol:

$$
\text{R–CHOH–R}' + \text{NAD}^+ \;\rightleftharpoons\; \text{R–CO–R}' + \text{NADH} + \text{H}^+
$$

The hydride lands on the ring of **NAD+** (nicotinamide adenine dinucleotide, built from vitamin B3). That is a two-electron transfer, matching the +2 change in the carbon.

**FAD** (flavin adenine dinucleotide, from vitamin B2) takes two hydrogen atoms, which is two electrons and two protons, to become FADH₂.

|  | NAD+ / NADH | FAD / FADH₂ |
| --- | --- | --- |
| What moves | A hydride (2 electrons) | 2 electrons + 2 protons |
| Relation to the enzyme | Free-floating, visits many enzymes | Usually tightly bound to one enzyme as a permanent helper |
| Electron pressure $E^{\circ\prime}$ | About −0.32 V | Depends strongly on the holding enzyme (roughly −0.2 V free, near 0 V in some enzymes) |
| Role in the pathway | Shuttle between enzymes | Passes electrons on from its own enzyme |

The $E^{\circ\prime}$ values are approximate and vary with conditions.

Both carriers are **reusable**. They are not fuels. The same molecules cycle between oxidized and reduced forms.

```mermaid
flowchart LR
  A["Fuel carbon<br/>reduced: C-H / C-OH"] --> E1["Dehydrogenase step"]
  N1["NAD+<br/>oxidized carrier"] --> E1
  E1 --> B["Product carbon<br/>oxidized: C=O"]
  E1 --> N2["NADH<br/>reduced carrier"]
  N2 --> E2["Some NADH-consuming process<br/>(any electron acceptor)"]
  E2 --> N1
  E2 --> C["Acceptor, now reduced"]
```

#### Step 3: The ratio is a state variable

NAD+ and NADH are the *same pool* in two states. Their sum is constant over short times, and what changes is the split, which acts like a two-bucket leaky system (ch00.it06). Dehydrogenases pour NAD+ into the NADH bucket, and NADH-consuming processes pour it back. The **steady-state ratio** is set where the two rates match. Typical free ratios are roughly hundreds-to-one NAD+:NADH in the cytosol and single digits in the mitochondrial matrix (approximate). Cells hold different ratios in different compartments.

Audit this tiny state machine:

```python
nad, nadh = 10, 0
for step in range(12):
    if nad > 0:        # a dehydrogenase step needs oxidized carrier
        nad -= 1
        nadh += 1
    # nothing here gives NAD+ back
print(nad, nadh)
```

**Trace:** after step $k$ (for $k \le 10$), `nad` $= 10-k$ and `nadh` $= k$. After 10 steps, `nad` is 0 and the `if` fails for steps 10 and 11. The output is `0 10`. The loop did not run out of fuel. It ran out of *oxidized carrier*.

#### Step 4: Pathways have level channels and waterfalls

Picture a chain of pools linked by channels. Most channels are wide and level, so water sloshes both ways and neighboring pools settle to related levels. A few links are waterfalls: water goes one way and never returns. A metabolic pathway is built the same way.

(svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 300" role="img" aria-labelledby="t1 d1" width="100%">  
<title id="t1">(svg_diagram) Free-energy staircase of a pathway: mostly level steps, two waterfalls</title>  
<desc id="d1">Eight metabolite states A to H plotted by free energy. Steps A to C, D to F, and G to H are nearly level (near equilibrium). Steps C to D and F to G are steep drops (one-way).</desc>  
<line x1="45" y1="20" x2="45" y2="265" stroke="currentColor" stroke-width="1.5" />  
<text x="18" y="145" font-size="12" fill="currentColor" transform="rotate(-90 18,145)" text-anchor="middle">free energy (schematic)</text>  
<polyline points="70,40 140,46 210,49 280,124 350,133 420,136 490,226 560,232" fill="none" stroke="currentColor" stroke-width="2.5" />  
<g fill="currentColor">  
<circle cx="70" cy="40" r="4" /><circle cx="140" cy="46" r="4" /><circle cx="210" cy="49" r="4" /><circle cx="280" cy="124" r="4" /><circle cx="350" cy="133" r="4" /><circle cx="420" cy="136" r="4" /><circle cx="490" cy="226" r="4" /><circle cx="560" cy="232" r="4" />  
</g>  
<g font-size="12" fill="currentColor" text-anchor="middle">  
<text x="70" y="28">A</text><text x="140" y="34">B</text><text x="210" y="37">C</text><text x="280" y="112">D</text><text x="350" y="121">E</text><text x="420" y="124">F</text><text x="490" y="214">G</text><text x="560" y="220">H</text>  
<text x="140" y="80">level: ΔG ≈ −1 to −2</text>  
<text x="330" y="165">level: ΔG ≈ −1 to −3</text>  
<text x="525" y="258">level: ΔG ≈ −2</text>  
</g>  
<g font-size="12" fill="currentColor" text-anchor="end">  
<text x="250" y="125">waterfall: ΔG ≈ −25</text>  
<text x="440" y="205">waterfall: ΔG ≈ −30</text>  
</g>  
<text x="320" y="290" font-size="12" fill="currentColor" text-anchor="middle">pathway steps →</text>  
</svg>

**Why the structure arises.** The ΔG of the whole pathway is the sum of the steps. Level steps contribute almost nothing, so a few steep drops carry the whole downhill total and fix the pathway's direction. How lopsided a step is follows from its ΔG. For a single step, a simplified rule gives the ratio of backward to forward flux:

$$
\frac{J_{\text{rev}}}{J_{\text{fwd}}} \approx e^{\Delta G/RT}, \qquad RT \approx 2.58\ \text{kJ/mol at 310 K}
$$

| Step's ΔG in the cell (kJ/mol) | Reverse ÷ forward flux | Reading |
| --- | --- | --- |
| −1 | 0.68 | Heavy back-and-forth, little net progress |
| −5 | 0.14 | Still substantial reverse traffic |
| −10 | 0.02 | Mostly one-way |
| −25 | 6 × 10⁻⁵ | Effectively one-way |
| −30 | 9 × 10⁻⁶ | Effectively one-way |

**Invariant:** *near equilibrium* (roughly $|\Delta G|$ within a few kJ/mol, so $Q$ within about tenfold of $K$) means the step is reversible, tracks its neighbors' levels, and its direction can flip if the surroundings change. *Strongly downhill* means the step fixes direction and is where the cell can regulate flow.

This is a judgment about $\Delta G$ **under cell conditions**, not a label on a reaction type. Both of these are dehydrogenase reactions, and either can be near equilibrium or one-way depending on the cell's concentrations.

### Worked → Faded Practice + Misconception Repair

#### Worked example (fully annotated)

A hypothetical dehydrogenase oxidizes a secondary alcohol to a ketone:

$$
\text{alcohol} + \text{NAD}^+ \rightleftharpoons \text{ketone} + \text{NADH}
$$

Given: $\Delta G^{\circ\prime} = +25$ kJ/mol, so the step is *uphill at standard conditions*. At 310 K, $RT\ln 10 = 5.93$ kJ/mol, so $\Delta G = \Delta G^{\circ\prime} + 5.93\,\log_{10} Q$.

**Cell state 1:** the ketone is kept 1000-fold below the alcohol ($[\text{ketone}]/[\text{alcohol}] = 10^{-3}$) and $[\text{NAD}^+]/[\text{NADH}] = 100$.

1. **Write $Q$.** $Q = \dfrac{[\text{ketone}]}{[\text{alcohol}]} \cdot \dfrac{[\text{NADH}]}{[\text{NAD}^+]}$. *Why:* products over reactants, and the carrier appears in the ratio.
2. **Plug in.** $Q = 10^{-3} \times 10^{-2} = 10^{-5}$.
3. **Find $K$.** $\log_{10}K = -25/5.93 = -4.22$, so $K \approx 6\times10^{-5}$. *Why:* at equilibrium $\Delta G = 0$, so $\Delta G^{\circ\prime} = -RT\ln K$.
4. **Compare.** $Q = 10^{-5} < K = 6\times10^{-5}$, so the net direction is forward (alcohol → ketone). *Why:* $Q < K$ means products are below their equilibrium level.
5. **Compute $\Delta G$.** $\Delta G = 25 + 5.93\times(-5) = 25 - 29.7 = -4.7$ kJ/mol. *Check:* $2.577\ln(Q/K) = 2.577\ln 0.17 = -4.6$. ✓
6. **Classify.** $-4.7$ kJ/mol gives reverse/forward $\approx e^{-1.8} = 0.16$. This is **near equilibrium**, though modestly forward. An *uphill standard-state* reaction ($+25$) runs forward in the cell because the cell keeps the ketone very low.

**Cell state 2 (perturbation):** the cell is flooded with NADH, so $[\text{NAD}^+]/[\text{NADH}]$ drops to 10.

7. $Q = 10^{-3}\times10^{-1} = 10^{-4}$, and $Q/K = 1.7 > 1$.
8. $\Delta G = 25 - 23.7 = +1.3$ kJ/mol, so the step now **runs in reverse**: the ketone is reduced and NADH is re-oxidized.

**Causal summary:** a higher NADH/NAD+ ratio raises $Q$, which pushes ΔG upward, and the dehydrogenase works in the **reducing direction**.

#### Faded example

A primary alcohol is oxidized to an aldehyde with $\Delta G^{\circ\prime} = +20$ kJ/mol. Use $5.93\,\log_{10}Q$.

- **Given and done for you:** with $[\text{aldehyde}]/[\text{alcohol}] = 10^{-2}$ and $[\text{NAD}^+]/[\text{NADH}] = 100$, $Q = 10^{-2}\times10^{-2} = 10^{-4}$ and $\Delta G = 20 - 23.7 = -3.7$ kJ/mol (near equilibrium, forward).
- **Your step:** the NAD+/NADH ratio falls to 1. Compute $Q$ and $\Delta G$, and state the net direction and which carrier is being converted.

> [!question] Faded Step  
> Complete the calculation for NAD+/NADH = 1 and state what the dehydrogenase does.

> [!check]- Answer & Why  
> $Q = 10^{-2}\times 1 = 10^{-2}$, so $\Delta G = 20 + 5.93\times(-2) = 20 - 11.9 = +8.1$ kJ/mol. The step runs **backward**: the aldehyde is reduced to alcohol while NADH is oxidized to NAD+.
>
> Why: a crowded NADH pool raises $Q$ above $K$. Net change always runs toward lowering $Q$, so the system turns the excess NADH back into NAD+. Notice that the oxidized product in the forward direction (the aldehyde) is now consumed by the reverse reaction as it re-oxidizes NADH. The carrier, not the enzyme, set the direction.

#### Misconception repair

**Misconception 1: "NADH is a fuel that gets burned up."**  
*Refutation:* The *fuel* is the carbon, which falls down the table from Step 1. NADH is a shuttle: it picks up an electron pair at one enzyme and drops it elsewhere, returning as NAD+. The Python loop shows why this matters. The pool is conserved ($\text{nad}+\text{nadh}=10$ throughout), and the loop stalled with 10 NADH because nothing regenerated NAD+. A dehydrogenase step needs oxidized carrier, so without regeneration the pathway stops no matter how much fuel remains.

How much pressure an NADH electron pair carries can be quantified with a preview from ch00.it10. If an acceptor at $E^{\circ\prime}=+0.82$ V (the O₂/H₂O couple) took the pair, then $\Delta G^{\circ\prime} = -2(96.5)(0.82-(-0.32)) \approx -220$ kJ/mol. That is a very large drop, and it is why NADH is a good shuttle. How cells actually use that drop comes later.

**Misconception 2: "Every pathway step is irreversible."**  
*Refutation:* The table of reverse/forward ratios shows most steps are near equilibrium. A step at $\Delta G = -1$ kJ/mol sends a third as much material backward as forward. It carries net flow only because a waterfall downstream keeps removing product. A pathway needs only a few strongly downhill steps to set its direction.

**Boundary conditions.** "Near equilibrium" depends on cell concentrations, so it can change when the NADH/NAD+ ratio shifts. "Irreversible" does not mean reverse flow is exactly zero, only that it is negligible. And $\Delta G^{\circ\prime}$ alone cannot classify a step, as the worked example's $+25$ kJ/mol reaction running forward in the cell shows.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Causal explanation  
> In your own words, explain why a dehydrogenase step can slow down or stall when the cell's NADH-consuming processes are blocked, even though the enzyme and its fuel are both abundant. Your answer must mention $Q$, $K$, and the carrier ratio, and must state which direction the carrier pool moves.

> [!check]- Answer & Why  
> Each forward turnover converts NAD+ into NADH. With the consuming process blocked, the total pool stays fixed while the NAD+/NADH ratio falls. $Q$ includes $[\text{NADH}]/[\text{NAD}^+]$, so $Q$ rises toward $K$, $\Delta G$ rises toward zero, and net flux stalls (and can reverse if $Q > K$). The enzyme still works at a molecular level, but forward and reverse rates equalize.
>
> The key logic is that direction is set by $Q$ versus $K$ and is independent of how much enzyme or fuel is present. Net rate is the difference between forward and reverse flux, and the carrier ratio sets how large the reverse flux is.

> [!question] Exit Check 2: Novel application  
> Use the Worked-example enzyme ($\Delta G^{\circ\prime}=+25$ kJ/mol, $K\approx6\times10^{-5}$, $[\text{ketone}]/[\text{alcohol}]=10^{-3}$).
>
> (a) A different cell compartment keeps $[\text{NAD}^+]/[\text{NADH}] = 1000$. Compute $\Delta G$, the reverse/forward flux ratio, and classify the step.
>
> (b) A different enzyme converts an aldehyde (carbon at +1) to a carboxylate (carbon at +3) using NAD+. How many electrons move per turnover, and which carrier form accumulates if nothing re-oxidizes the carrier?
>
> (c) A student says "dehydrogenase reactions are reversible, so they can never control a pathway." What is wrong with this claim?

> [!check]- Answer & Why  
> **(a)** $Q = 10^{-3}\times10^{-3} = 10^{-6}$, so $\Delta G = 25 + 5.93\times(-6) = 25 - 35.6 = -10.6$ kJ/mol. The reverse/forward ratio is $e^{-10.6/2.577} \approx 0.016$, about 1.6%. The step is mostly one-way (borderline, close to the −10 row of the table), and it is pushed there by the oxidized carrier pool being 10 times larger than in the worked example.
>
> **(b)** The carbon moves +1 → +3, so 2 electrons per turnover, delivered as a hydride, and NADH accumulates. This matches the +2 oxidation-state change per hydride, and the carrier is again the electron destination.
>
> **(c)** Reaction type does not determine reversibility. Whether a dehydrogenase step is near equilibrium or one-way depends on its ΔG under cell conditions, including the carrier ratio. The same type of reaction can be near equilibrium in one compartment and strongly downhill in another, as (a) shows. Also, level steps do not control direction, but that does not mean no steps do: the few steps with large negative ΔG fix direction and are the points where regulation acts.

### Retention Anchors

**Core primitives**

- **Carbon bookkeeping:** C–H counts −1, C–O counts +1, and C–C counts 0. Moving down the oxidation table releases electrons.
- **NAD+/NADH:** a diffusible two-electron (hydride) shuttle, with E°′ about −0.32 V.
- **FAD/FADH₂:** a two-electron, two-proton carrier, usually bound to its enzyme.
- **Plug-in rule at 310 K:** $\Delta G = \Delta G^{\circ\prime} + 5.93\,\log_{10}Q$ kJ/mol, and $J_{\text{rev}}/J_{\text{fwd}} \approx e^{\Delta G/RT}$.

**Causal edges**

- Fuel carbon oxidized → carrier reduced → carrier ratio shifts toward the reduced form.
- Higher NADH/NAD+ → larger $Q$ → ΔG rises → dehydrogenases push in the reducing direction.
- No carrier regeneration → oxidized pool drains → dehydrogenase steps stall (the fuel is not the limit).
- Direction of a pathway is carried by a few strongly downhill steps, while most steps are level and track their neighbors.

**Boundary conditions**

- Near-equilibrium versus one-way is a $\Delta G$ judgment under *cell* conditions, not a property of the reaction type or of $\Delta G^{\circ\prime}$.
- Oxidation states are bookkeeping, not literal charges.
- $e^{\Delta G/RT}$ is a single-step simplification.
- Typical ratios and E°′ values here are approximate and vary by compartment and enzyme.

**Next:** ch06.it02 applies this reading, step by step, to the first reactions of glycolysis.
