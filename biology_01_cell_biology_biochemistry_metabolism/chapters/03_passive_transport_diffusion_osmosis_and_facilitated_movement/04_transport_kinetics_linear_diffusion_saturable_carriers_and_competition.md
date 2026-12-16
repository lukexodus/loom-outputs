## Transport Kinetics: Linear Diffusion, Saturable Carriers, and Competition

### Advance Organizer

**Where you are.** Chapter 3 is about passive transport, where molecules cross a membrane downhill with no energy supplied. The previous unit gave you two kinds of helper proteins. A **channel** is a gated pore with a selectivity filter. A **carrier** (uniporter) is an alternating-access protein: its binding site opens to one side, then flips to open to the other. Both only lower the barrier. Direction still follows the gradient, and neither runs uphill.

**Three refreshers you need.**

- *Rates and saturating curves (ch00.it02):* the curve $y = y_{max}\,x/(K + x)$ is nearly a straight line when $x \ll K$, reaches half of $y_{max}$ exactly at $x = K$, and flattens at $y_{max}$.
- *Binding and Kd (ch02.it03):* $K_d$ is the ligand concentration at which half the binding sites are occupied, and fraction bound $= [L]/([L]+K_d)$.
- *Steady state and bottlenecks (ch00.it06):* in a one-way chain, the slowest stage sets the throughput.

**The problem this unit solves.** You will be handed numbers from an experiment: concentration in, flux out. Flux is the amount of solute crossing per unit time. From those numbers you must say which kind of transporter you are looking at, estimate its two key numbers, and predict what a drug or a mutation does to the curve.

**Measurement setup used throughout.** Put solute at concentration $C$ on the outside, start with the inside empty, and measure how much enters in the first few seconds. Because the inside is about empty, nothing flows back, and the concentration difference driving the flow is simply $C$.

> [!question] Entry Prediction  
> A membrane patch is full of carriers for a sugar. With 2 mM sugar outside, it moves 33 flux units (fu) of sugar inward per unit time. You raise the outside concentration 32-fold, to 64 mM. The inside is still empty. Commit to one prediction:  
> (a) about 1,060 fu (32 times more)  
> (b) about 100 fu  
> (c) still about 33 fu  
> (d) about 0 fu, because the gradient is "used up"
>
> > [!check]- Answer & Why  
> > The answer is (b), about 94 fu, which is close to 100. The sugar must ride a limited number of carriers. Each carrier handles one sugar per cycle, and each cycle takes a fixed time. At 2 mM many carriers sit idle, so more sugar means more loading and more flux. At 64 mM nearly every carrier is already busy, so extra sugar has nobody left to ride. (a) assumes flux is proportional to concentration, which is only true for channels and plain diffusion. (c) is wrong because the flux still rises a lot, from 33 to 94. (d) is wrong because the gradient is enormous: 64 mM against about 0. The limit is carrier capacity, not the driving force. The next section builds this with numbers.

### Concrete-to-Abstract Model

#### Step 1: A grounded case

The numbers below are illustrative, not measured values. Consider two patches of membrane. Patch L has channels or plain diffusion through the membrane. Patch C has a one-site carrier.

| Outside C (mM) | Patch L flux (fu) | Patch C flux (fu) | Patch C flux ÷ C |
| --- | --- | --- | --- |
| 0.5 | 1 | 11.1 | 22.2 |
| 1 | 2 | 20.0 | 20.0 |
| 2 | 4 | 33.3 | 16.7 |
| 4 | 8 | 50.0 | 12.5 |
| 8 | 16 | 66.7 | 8.3 |
| 16 | 32 | 80.0 | 5.0 |
| 32 | 64 | 88.9 | 2.8 |
| 64 | 128 | 94.1 | 1.5 |

Patch L doubles its flux whenever concentration doubles, so its flux ÷ C is a constant 2. That is the signature of **linear** transport, $J = P \cdot C$, where the constant $P$ is the slope. This is Fick's first law in this setup. Each solute molecule independently finds a pore or wanders through the lipid, so more molecules means proportionally more crossings.

Patch C does not double. Its flux ÷ C keeps falling, which means each extra mM buys less and less. That is **saturable** transport.

#### Step 2: The picture

(svg_diagram) The plot below shows both patches on one linear axis.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 340" role="img" aria-label="(svg_diagram) Linear channel flux versus saturating carrier flux">  
<title>(svg_diagram) Linear channel flux versus saturating carrier flux</title>  
<line x1="60" y1="290" x2="490" y2="290" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="290" x2="60" y2="25" stroke="currentColor" stroke-width="1.5" />  
<g fill="currentColor" font-size="12" font-family="sans-serif">  
<text x="56" y="294" text-anchor="end">0</text>  
<text x="56" y="194" text-anchor="end">50</text>  
<text x="56" y="94" text-anchor="end">100</text>  
<text x="60" y="308" text-anchor="middle">0</text>  
<text x="165" y="308" text-anchor="middle">16</text>  
<text x="270" y="308" text-anchor="middle">32</text>  
<text x="375" y="308" text-anchor="middle">48</text>  
<text x="480" y="308" text-anchor="middle">64</text>  
<text x="270" y="330" text-anchor="middle">outside concentration C (mM)</text>  
<text x="14" y="160" transform="rotate(-90 14 160)" text-anchor="middle">flux J (fu)</text>  
<text x="400" y="75">Jmax = 100 (carriers all busy)</text>  
<text x="98" y="215">Kt = 4 mM, J = 50</text>  
<text x="395" y="52">Patch L: straight line</text>  
<text x="300" y="132">Patch C: bends, then plateaus</text>  
</g>  
<line x1="60" y1="90" x2="480" y2="90" stroke="currentColor" stroke-width="1" stroke-dasharray="6 4" />  
<line x1="60" y1="190" x2="86.3" y2="190" stroke="currentColor" stroke-width="1" stroke-dasharray="2 3" />  
<line x1="86.3" y1="190" x2="86.3" y2="290" stroke="currentColor" stroke-width="1" stroke-dasharray="2 3" />  
<line x1="60" y1="290" x2="480" y2="34" stroke="currentColor" stroke-width="2" />  
<polyline fill="none" stroke="currentColor" stroke-width="2.5" points="60,290 63.3,267.8 66.6,250 73.1,223.4 86.3,190 112.5,156.6 138.8,140 165,130 217.5,118.6 270,112.2 375,105.4 480,101.8" />  
<circle cx="86.3" cy="190" r="4" fill="currentColor" />  
</svg>

#### Step 3: Why the carrier bends (a causal state machine)

```mermaid
flowchart LR
  A["State 1: site open to OUTSIDE, empty"] -->|"solute binds; rate rises with C"| B["State 2: site open to OUTSIDE, occupied"]
  B -->|"flip: takes a fixed time"| C["State 3: site open to INSIDE, occupied"]
  C -->|"solute leaves; inside is nearly empty"| D["State 4: site open to INSIDE, empty"]
  D -->|"flip back: takes a fixed time"| A
```

At low $C$, a carrier spends most of its cycle in State 1, waiting for a solute to collide with it. Collision frequency is proportional to concentration, so doubling $C$ halves the wait and flux doubles. At high $C$, a solute binds almost the instant a carrier returns to State 1, so waiting vanishes. The carrier now runs as fast as its two flip steps allow. Those steps are the bottleneck, as in the one-way chain of ch00.it06, and extra solute can only queue up outside.

#### Step 4: The invariant and its two read-off numbers

Because the carrier is loaded in proportion to occupancy, the same hyperbola you met for binding applies:

$$
J = J_{max}\,\frac{C}{K_t + C}
$$

- **$J_{max}$** is the plateau, the flux when every carrier is busy. It equals (number of carriers) × (maximum cycles per second of one carrier). Twice the carriers means twice $J_{max}$.
- **$K_t$** is the **half-saturation constant**: the concentration at which $J = J_{max}/2$. It is the carrier's analog of $K_d$. Here $J_{max} = 100$, and $J = 50$ at $C = 4$ mM, so $K_t = 4$ mM. A small $K_t$ means the carrier is nearly full at low concentration.
- Useful plug-ins: at $C = K_t$ you reach 50% of $J_{max}$, at $3K_t$ you reach 75%, and at $9K_t$ you reach 90%. At low $C$, $J \approx (J_{max}/K_t)\,C$, a line with slope 25 fu per mM here.

Honest caveat: $K_t$ is defined from flux, so it also reflects how fast the carrier flips, not just how tightly it grips the solute. Treat it as "the concentration giving half of $J_{max}$." It will often resemble $K_d$ but need not equal it.

#### Step 5: Two ways to perturb a carrier

Compare the control carrier with two perturbations. Perturbation 1 is a **loss of 50% of carriers**. Perturbation 2 is a **competitor**, an analog (a similar-shaped molecule) that binds the same site and takes up carriers, but is not counted in our flux. Its presence raises the *apparent* $K_t$, meaning the $K_t$ you read off the measured curve, to 12 mM.

| C (mM) | Control ($J_{max}$ 100, $K_t$ 4) | Half the carriers ($J_{max}$ 50, $K_t$ 4) | Competitor ($J_{max}$ 100, apparent $K_t$ 12) |
| --- | --- | --- | --- |
| 2 | 33.3 | 16.7 | 14.3 |
| 8 | 66.7 | 33.3 | 40.0 |
| 64 | 94.1 | 47.1 | 84.2 |

Losing carriers scales the whole curve down, so every flux halves, because the fraction of carriers busy at a given $C$ is unchanged. The competitor leaves the ceiling alone but shifts the curve right: some carriers are held by the analog, so more solute is needed to win them. Raising $C$ lets the solute outcompete the analog, so at 64 mM the competitor's flux nearly catches up with control. The two perturbations are distinguishable at **high** concentration.

### Worked → Faded Practice + Misconception Repair

#### Worked example (every step with its reason)

An amino-acid transporter gives these initial fluxes:

| C (mM) | 1 | 2 | 5 | 10 | 20 | 50 | 100 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| J (fu) | 10.0 | 17.1 | 30.0 | 40.0 | 48.0 | 54.5 | 57.1 |

**Step 1: Linear or saturable?** Compute $J/C$: 10.0, 8.6, 6.0, 4.0, 2.4, 1.1, 0.57. It falls steadily. *Why:* a constant ratio means proportional (linear) flux, and a falling ratio means diminishing returns, so this is saturable.

**Step 2: Estimate $J_{max}$.** The flux is still creeping upward at 100 mM (54.5 → 57.1), so the plateau is a little above the last value. Estimate $J_{max} \approx 60$. *Why:* the plateau is only approached, never reached, so the highest measurement slightly underestimates it.

**Step 3: Estimate $K_t$.** Half of 60 is 30, and $J = 30$ at $C = 5$ mM, so $K_t = 5$ mM. *Why:* $K_t$ is by definition the concentration giving half of $J_{max}$.

**Step 4: Cross-check.** At $C = 20 = 4K_t$, the fraction is $20/25 = 80\%$ of 60, which is 48. The data say 48.0. ✓ *Why:* a second independent point guards against a bad plateau estimate.

**Step 5: Predict a perturbation.** (a) Losing 50% of carriers gives $J_{max} = 30$, $K_t$ still 5, so at 10 mM $J = 30\times10/15 = 20$, half of 40. (b) A competitor raising apparent $K_t$ to 15 gives, at 10 mM, $J = 60\times10/25 = 24$, and at 100 mM, $J = 60\times100/115 \approx 52$, almost back to the ceiling. *Why:* the carrier-loss case rescales the ceiling, while the competitor case only rescales the concentration needed.

#### Faded example (you finish it)

> [!question] Faded Step  
> A different transporter gives these fluxes:
>
| C (mM) | 0.5 | 1 | 2 | 4 | 8 | 16 | 32 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| J (fu) | 8.0 | 13.3 | 20.0 | 26.7 | 32.0 | 35.6 | 37.6 |
>
> **Step 1 (done):** $J/C$ = 16, 13.3, 10, 6.7, 4, 2.2, 1.2. It is falling, so the transporter is saturable.  
> **Step 2 (yours):** Estimate $J_{max}$ and $K_t$.  
> **Step 3 (yours):** A toxin destroys 25% of the carriers. What is the flux at 4 mM afterward?
>
> > [!check]- Answer & Why  
> > **Step 2:** The flux is flattening near 38 and still rising slightly, so $J_{max} \approx 40$. Half of that is 20, which occurs at $C = 2$ mM, so $K_t = 2$ mM. Check: at $C = 16 = 8K_t$ the fraction is $16/18 \approx 89\%$ of 40, about 35.6, which matches the data.  
> > **Step 3:** Keeping 75% of the carriers gives $J_{max} = 30$, with $K_t$ unchanged at 2. Then $J = 30\times4/(2+4) = 20$ fu. This equals $0.75 \times 26.7$, as expected when the whole curve scales down. $K_t$ is unchanged because each remaining carrier binds exactly as before. Only the number of carriers changed.

#### Misconception repair

**Misconception 1: "Raising concentration always raises transport proportionally."** It is tempting because the linear case is the intuitive first model, and it really is correct for channels and simple diffusion. A carrier is a shared, limited resource. In the table, going from 8 to 64 mM is an eightfold increase in concentration, but flux rises only from 66.7 to 94.1, about 1.4-fold.

**Misconception 2: "Saturation means the gradient has been used up."** Saturation means the *carriers* are at capacity, not that the driving force is gone. At 64 mM outside and about 0 inside, the gradient is at its largest. Patch L in the same table keeps climbing, which would be impossible if the gradient had vanished. Likewise, a competitor does not remove the gradient. It removes available carriers, and raising $C$ can recover the lost flux. Net flux stops only when the two sides reach equal concentration, which is a separate situation from saturation.

**A caution.** A straight line over a narrow range does not prove there is no carrier. A carrier whose $K_t$ is far above every concentration you tested looks linear, because $C \ll K_t$ gives $J \approx (J_{max}/K_t)\,C$. Test over a wide range before deciding.

### Exit Check (Production & Transfer)

> [!question] Causal explanation (no notes)  
> Explain in 3–5 sentences why carrier flux plateaus even though a large gradient remains. Then explain why a competing analog raises apparent $K_t$ but leaves $J_{max}$ unchanged.
>
> > [!check]- Answer & Why  
> > Each carrier moves one solute per cycle, and the cycle includes flip steps that take a fixed time. At low $C$ carriers spend most of the cycle waiting for a solute, so flux tracks concentration. At high $C$ every carrier is loaded as soon as it returns, so waiting disappears, the flip steps become the bottleneck, and flux stops growing. The gradient is still large and still points inward, but carriers cannot use more of it.
> >
> > A competing analog occupies some carriers' sites, so at any given $C$ fewer carriers are free for the solute. The solute needs a higher concentration to reach half of the maximum, which means $K_t$ rises. At very high $C$ the solute outcompetes the analog and loads essentially every carrier, so the ceiling, set by the number of carriers and their cycle speed, is unchanged.

> [!question] Novel application  
> A carrier is tested with 10, 30, 100, and 300 mM substrate under three conditions:
>
| C (mM) | Control | Drug A | Drug B |
| --- | --- | --- | --- |
| 10 | 40.0 | 20.0 | 20.0 |
| 30 | 60.0 | 40.0 | 30.0 |
| 100 | 72.7 | 61.5 | 36.4 |
| 300 | 77.4 | 72.7 | 38.7 |
>
> At 10 mM both drugs cut the flux in half, and a colleague concludes they work the same way. (1) Estimate $J_{max}$ and $K_t$ for the control, Drug A, and Drug B. (2) Which drug behaves like a competing analog, and which like a loss of carriers? (3) Predict each drug's flux at 1,000 mM.
>
> > [!check]- Answer & Why  
> > **(1)** Control: the flux is flattening near 80, so $J_{max} \approx 80$, and $J = 40$ at $C = 10$, so $K_t = 10$ mM. Drug A: the flux is still climbing toward about 80 at 300 mM, so $J_{max} \approx 80$, and $J = 40$ at $C = 30$, so $K_t \approx 30$ mM. Drug B: the flux plateaus near 40, so $J_{max} \approx 40$, and $J = 20$ at $C = 10$, so $K_t = 10$ mM.  
> > **(2)** Drug A shifts $K_t$ (10 → 30) and keeps $J_{max}$, so it behaves like a competitor. Drug B halves $J_{max}$ and keeps $K_t$, so it behaves like a 50% loss of carriers. The 10 mM measurement hides this because the two effects happen to cancel there. The high-concentration rows separate them: at 300 mM Drug A nearly recovers (72.7 versus 77.4), while Drug B stays at half (38.7).  
> > **(3)** Drug A: $80\times1000/1030 \approx 78$ fu, nearly the control ceiling. Drug B: $40\times1000/1010 \approx 40$ fu, still half. One concentration cannot distinguish perturbations, so you need the whole curve, especially its high end.

### Retention Anchors

**Core primitives**

- Flux $J$ is amount crossing per time. Linear transport follows $J = P\cdot C$, so $J/C$ is constant.
- Saturable carrier transport follows $J = J_{max}\,C/(K_t + C)$. $J_{max}$ is the plateau, and $K_t$ is the concentration giving $J_{max}/2$.
- Reading rules: 50% of $J_{max}$ at $K_t$, 75% at $3K_t$, 90% at $9K_t$. The low-$C$ slope is $J_{max}/K_t$.

**Causal edges**

- Few carriers busy → flux limited by solute arrival → flux ∝ $C$. All carriers busy → flux limited by the fixed-time flip steps → plateau.
- $J_{max}$ = number of carriers × maximum cycle rate. Halving the carriers halves $J_{max}$ and leaves $K_t$ alone.
- A competitor takes carriers, so more solute is needed to reach half-maximum. $K_t$ rises, $J_{max}$ stays, and the difference fades at high $C$.
- Saturation is carrier capacity. The gradient is still there, and net flux stops only at equal concentrations.

**Boundary conditions**

- The model holds for one-site carriers at steady state, measured as initial influx with the inside near empty.
- Cooperative or multi-site transporters need extra terms. Real channels can also bend at very high concentration.
- $K_t$ is read from flux and may differ from $K_d$.
- A line over a short range may be a carrier far from its $K_t$. Raw data can also contain a linear background (diffusion through the lipid) added to the saturable part.
