## ATP: A Reservoir Held Far From Equilibrium

### Advance Organizer

Cells constantly need to make things happen that would not happen on their own. The free energy for much of that work passes through one molecule, **ATP** (adenosine triphosphate). This unit answers one question: **where does ATP's usable free energy come from?** How cells spend it comes next.

```mermaid
flowchart LR
    S["Energy from food or light"] -->|drives| R["Regeneration"]
    B["ADP + Pi"] --> R
    R --> A["ATP"]
    A -->|hydrolysis| B
    A -.->|free energy available| W["Cell work"]
```

**Terms used here**

| Term | Plain meaning |
| --- | --- |
| ATP | Adenosine (a sugar plus a ring-shaped base) carrying a chain of **three** phosphate groups |
| ADP | The same molecule with **two** phosphates |
| $P_i$ | "Inorganic phosphate", a free phosphate ion (mostly $\mathrm{HPO_4^{2-}}$ and $\mathrm{H_2PO_4^-}$ near pH 7) |
| Phosphoanhydride bond | The P–O–P link joining one phosphate to the next |
| ATPase | An enzyme that catalyzes ATP hydrolysis |

**Four ideas you already have**

- **$Q$ versus $K$:** $Q$ is the product-over-reactant ratio now, $K$ is its value at equilibrium, and net reaction runs in the direction that moves $Q$ toward $K$.
- **Steady state:** a level stays constant when inflow equals outflow, even though material keeps passing through.
- **Structures:** at pH 7 phosphate groups are negatively charged.
- **Catalysis:** an enzyme lowers activation energy and leaves $\Delta G$ and $K$ unchanged.

The reaction studied throughout:

$$
\mathrm{ATP^{4-} + H_2O \rightarrow ADP^{3-} + HPO_4^{2-} + H^+}
$$

$$
Q = \frac{[\mathrm{ADP}][P_i]}{[\mathrm{ATP}]} \quad (\text{concentrations in mol/L})
$$

Water and $\mathrm{H^+}$ are left out of $Q$ because the biochemical standard state already fixes them (dilute water solution, pH 7).

> [!question] Entry Prediction  
> A test tube holds ATP, ADP and $P_i$ that have reached **equilibrium**. Every ATP molecule in it has the same phosphoanhydride bonds as ATP in a living cell. How much free energy is available from net ATP hydrolysis in this tube?
>
> (a) About 30 kJ/mol (b) About 50 kJ/mol (c) Zero

> [!check]- Answer & Why  
> **(c) Zero.** At equilibrium, forward and reverse reactions run at equal rates, so there is no net direction and $\Delta G = 0$. The bonds are intact and identical to those in a cell. A bond type alone therefore cannot be the source of usable free energy. The **distance from equilibrium** matters.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: run the reservoir down

Start a tube with cell-like concentrations: 5 mM ATP, 0.5 mM ADP, 5 mM $P_i$, at 37 °C. Add an ATPase and supply **no** regeneration. Each ATP split removes one ATP and adds one ADP and one $P_i$.

| Stage | ATP | ADP | $P_i$ | $Q$ (M) | Orders of magnitude below $K$ | $\Delta G$ (kJ/mol) |
| --- | --- | --- | --- | --- | --- | --- |
| Start | 5 mM | 0.5 mM | 5 mM | $5\times10^{-4}$ | 8.4 | **−50** |
| 20% used | 4 mM | 1.5 mM | 6 mM | $2.3\times10^{-3}$ | 7.8 | −46 |
| 45% used | 2.75 mM | 2.75 mM | 7.25 mM | $7.3\times10^{-3}$ | 7.3 | −43 |
| 90% used | 0.5 mM | 5 mM | 9.5 mM | $9.5\times10^{-2}$ | 6.2 | −37 |
| 99.9% used | 5 µM | 5.495 mM | 9.995 mM | $11$ | 4.1 | −24 |
| Equilibrium | ≈ 0.4 nM | 5.5 mM | 10 mM | $1.4\times10^{5}$ | 0 | **0** |

Read the trace as cause and effect:

1. Hydrolysis raises the numerator of $Q$ and lowers the denominator.
2. $Q$ climbs toward $K$.
3. The magnitude of $\Delta G$ shrinks.
4. At $Q = K$ net change stops. Almost no ATP remains.

#### Representational: the same facts on a log ruler

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 195" width="100%" role="img" aria-label="Log-scale ruler of Q showing cell, standard, and equilibrium states (svg_diagram)" font-family="sans-serif" font-size="12" fill="currentColor">  
<title>Distance from equilibrium on a log ruler of Q (svg_diagram)</title>  
<text x="330" y="16" text-anchor="middle" font-weight="bold">Log ruler of Q at 37 °C (svg_diagram)</text>  
<line x1="40" y1="100" x2="610" y2="100" stroke="currentColor" stroke-width="2" />  
<path d="M40 95v10M91 95v10M142 95v10M193 95v10M244 95v10M295 95v10M345 95v10M396 95v10M447 95v10M498 95v10M549 95v10M600 95v10" stroke="currentColor" />  
<g text-anchor="middle" font-size="11">  
<text x="40" y="119">10⁻⁵</text><text x="91" y="119">10⁻⁴</text><text x="142" y="119">10⁻³</text><text x="193" y="119">10⁻²</text><text x="244" y="119">10⁻¹</text><text x="295" y="119">1</text><text x="345" y="119">10¹</text><text x="396" y="119">10²</text><text x="447" y="119">10³</text><text x="498" y="119">10⁴</text><text x="549" y="119">10⁵</text><text x="600" y="119">10⁶</text>  
</g>  
<circle cx="127" cy="100" r="6" /><circle cx="295" cy="100" r="6" /><circle cx="556" cy="100" r="6" />  
<g text-anchor="middle">  
<text x="127" y="48" font-weight="bold">Cell</text><text x="127" y="64">Q = 5×10⁻⁴</text><text x="127" y="80">ΔG = −50</text>  
<text x="295" y="48" font-weight="bold">Standard state</text><text x="295" y="64">Q = 1</text><text x="295" y="80">ΔG = −30.5</text>  
<text x="556" y="48" font-weight="bold">Equilibrium</text><text x="556" y="64">Q = K = 1.4×10⁵</text><text x="556" y="80">ΔG = 0</text>  
<path d="M127 130v10H556v-10" fill="none" stroke="currentColor" />  
<text x="341" y="160">8.4 orders of magnitude × 5.9 kJ/mol per order ≈ 50 kJ/mol</text>  
<text x="341" y="180">Each 10-fold change in Q shifts ΔG by 5.9 kJ/mol</text>  
</g>  
</svg>

The cell sits about $3\times10^{8}$-fold below equilibrium with these numbers. Across real cells the figure is roughly $10^8$ to $10^{10}$, so **about $10^9$-fold** is the round number to carry.

#### Abstract: the invariant rule

$$
\Delta G = \Delta G^{\circ\prime} + RT\ln Q = RT\ln\frac{Q}{K}
$$

The second form follows from $\Delta G^{\circ\prime} = -RT\ln K$.

| Symbol | Meaning | Value here |
| --- | --- | --- |
| $\Delta G^{\circ\prime}$ | Value when ATP, ADP and $P_i$ are each 1 M, pH 7 | about −30.5 kJ/mol |
| $\Delta G$ | Value at the concentrations actually present | about −50 to −60 kJ/mol in cells |
| $RT$ | Gas constant × absolute temperature | 2.58 kJ/mol at 310 K |
| $K$ | Equilibrium $Q$ | about $1.4\times10^{5}$ M |

**Invariant:** molecular structure sets where equilibrium lies ($K$). The cell's activity sets how far from it the mixture is held ($Q/K$). Usable free energy depends on that distance.

#### Worked Example: the cell's $\Delta G$

Given [ATP] = 5 mM, [ADP] = 0.5 mM, [$P_i$] = 5 mM, 37 °C.

| Step | Work | Why |
| --- | --- | --- |
| 1. Convert to M | ATP $5\times10^{-3}$, ADP $5\times10^{-4}$, $P_i$ $5\times10^{-3}$ | $\Delta G^{\circ\prime}$ is defined against 1 M |
| 2. Form $Q$ | $(5\times10^{-4})(5\times10^{-3})/(5\times10^{-3}) = 5\times10^{-4}$ | Products over reactant |
| 3. Take the log | $\ln(5\times10^{-4}) = -7.60$ | Negative because $Q<1$ |
| 4. Concentration term | $2.58\times(-7.60) = -19.6$ kJ/mol | Shift away from the 1 M reference |
| 5. Add | $-30.5 + (-19.6) = \mathbf{-50.1}$ kJ/mol | Actual cell value |

**Unit trap:** entering millimolar numbers directly gives $Q = 0.5$ and $\Delta G = -32$ kJ/mol. That is wrong by three orders of magnitude in $Q$, because this $Q$ has two concentrations on top and only one below, so the units do not cancel.

#### Faded Example

> [!question] Complete steps 3 to 5  
> A resting muscle fibre has [ATP] = 8 mM, free [ADP] = 50 µM, [$P_i$] = 4 mM, at 37 °C.
>
> 1. In M: ATP $8\times10^{-3}$, ADP $5\times10^{-5}$, $P_i$ $4\times10^{-3}$.
> 2. $Q = (5\times10^{-5})(4\times10^{-3})/(8\times10^{-3}) = 2.5\times10^{-5}$.
> 3. $\ln Q =$ ?
> 4. $RT\ln Q =$ ?
> 5. $\Delta G =$ ? Then state how many fold $Q$ lies below $K$.

> [!check]- Answer & Why  
> 3. $\ln(2.5\times10^{-5}) = -10.60$.  
> 4. $2.58\times(-10.60) = -27.3$ kJ/mol.  
> 5. $\Delta G = -30.5 - 27.3 = -57.8$ kJ/mol. $K/Q = 1.4\times10^5 / 2.5\times10^{-5} \approx 5.5\times10^{9}$.
>
> **Why it is larger than the worked example:** free ADP is 10 times lower, which alone lowers $Q$ tenfold and adds about 5.9 kJ/mol of magnitude. Higher ATP and lower $P_i$ add the rest.

---

### First-Principles Mechanism & Misconceptions

#### Why is $K$ so large?

Hydrolysis favors products because **ADP and $P_i$ together are more stable in water than ATP and water**:

```
           O        O        O
           ‖        ‖        ‖
  Ado — O— P — O —  P — O —  P — O⁻
|        |        |
           O⁻       O⁻       O⁻
                        ▲ water attacks here; this P–O–P link splits
```

| Contribution | Causal reason |
| --- | --- |
| Charge repulsion relieved | ATP packs about four negative charges close together. Splitting the chain lets two like-charged pieces separate (Coulomb's law). |
| Better charge spreading | Free $P_i$ can share its negative charge and double-bond character over more equivalent oxygen positions (**resonance**), which lowers its energy. |
| Better hydration | Water can surround and hydrogen-bond the two separate ions more effectively than the single ATP ion. |

#### Why does ATP survive long enough to be useful?

"Downhill" says nothing about speed. Water must donate an electron pair to a phosphorus surrounded by negatively charged oxygens. Those charges repel the incoming oxygen, so the activation barrier is high.

- **Thermodynamically unstable:** under cell conditions, hydrolysis is strongly favored.
- **Kinetically stable:** without a catalyst, hydrolysis near pH 7 is slow (a timescale of days or longer at room temperature).
- **Controlled release:** ATPases lower the barrier, for example by using $\mathrm{Mg^{2+}}$ and positive side chains to offset the negative charge. ATP is therefore split mainly where an enzyme permits it.

#### Why must regeneration never stop?

The ATP pool is small compared with the flow through it. **Turnover time** is how long it takes to use an amount equal to the whole pool:

$$
\tau = \frac{\text{pool}}{\text{consumption flux}}
$$

**Worked estimate (round figures, resting adult):** the body holds about 0.1 mol of ATP and uses about 100 mol per day.

1. Flux: $100 / 86{,}400\ \text{s} \approx 1.2\times10^{-3}$ mol/s.
2. Turnover: $0.1 / 1.2\times10^{-3} \approx 86$ s.

The whole pool is replaced roughly every minute and a half at rest, and within seconds in hard-working muscle. ATP is a **flux currency**: something continually spent and remade. Glycogen and fat are the stores.

```mermaid
stateDiagram-v2
    state "Steady state: Q far below K, large negative ΔG" as M
    state "Draining: Q rising, ΔG shrinking in size" as D
    state "Equilibrium: Q = K, ΔG = 0" as E
    [*] --> M
    M --> M: supply = demand
    M --> D: supply < demand
    D --> M: supply restored above demand until pool refills
    D --> E: supply stays off while ATPases stay active
```

> [!question] Faded Example: supply falls short  
> The muscle fibre above (8 mM ATP, 0.05 mM ADP, 4 mM $P_i$, $\Delta G = -57.8$) starts consuming ATP at 2.0 mM/s while regeneration supplies only 1.8 mM/s. Assume no other reactions change ADP. After 10 s, find [ATP], [ADP], [$P_i$] and $\Delta G$.

> [!check]- Answer & Why  
> Deficit $= 0.2$ mM/s × 10 s = 2 mM. So ATP = 6 mM, ADP = 2.05 mM, $P_i$ = 6 mM.
>
> $Q = (2.05\times10^{-3})(6\times10^{-3})/(6\times10^{-3}) = 2.05\times10^{-3}$, giving $\Delta G = -30.5 + 2.58\ln Q = -46.5$ kJ/mol.
>
> **Why it matters:** ATP fell only 25%, but $\Delta G$ lost 11 kJ/mol because ADP rose about 41-fold from a very small starting value. A modest 10% supply shortfall changes the energy state quickly. Real cells have extra reactions that damp the ADP rise, so this calculation overstates the change.

#### Misconception 1: "Energy is stored in a high-energy bond and released when it breaks"

> [!question] Predict  
> Does breaking the terminal P–O bond, by itself, release energy or absorb it?

> [!check]- Answer & Why  
> **Refute:** it **absorbs** energy. Breaking any covalent bond costs energy. Hydrolysis breaks one P–O and one O–H bond and forms one P–O and one O–H bond, so bond types are nearly balanced.
>
> **Repair:** the favorability comes from the whole before-and-after comparison (products are better stabilized in water) **and** from the cell holding $Q$ far below $K$. "High-energy bond" is shorthand for "a group whose hydrolysis has a large negative $\Delta G$". It is not a container of energy.

#### Misconception 2: "ATP is the cell's long-term energy store"

> [!question] Predict  
> If regeneration stopped completely in a hard-working muscle using 2 mM ATP per second from an 8 mM pool, roughly how long could that rate continue?

> [!check]- Answer & Why  
> **Refute:** at most $8/2 = 4$ s. A reserve that lasts seconds is not long-term storage.
>
> **Repair:** glycogen and fat hold the reserve. Their energy is used to **regenerate** ATP, which carries it in a small, rapidly recycled pool. In reality consumption slows as ATP falls (enzymes receive less substrate), but the cell is in trouble long before the pool is empty.

#### Boundary conditions

- **$\Delta G^{\circ\prime}$ is a convention.** $\mathrm{Mg^{2+}}$ binding (most cellular ATP is Mg-bound), pH, ionic strength and temperature shift it. Quoted values vary by several kJ/mol.
- **Use free concentrations.** Much cellular ADP is bound to proteins, so total ADP overstates free ADP and understates the size of $\Delta G$.
- **Use one compartment at a time.** Different sealed compartments can hold different ratios.
- **$\Delta G$ gives direction and available free energy, not rate.** It also does not by itself say how that energy gets used.

---

### Contrasting Cases

All at 37 °C.

| Case | ATP | ADP | $P_i$ | $\Delta G$ (kJ/mol) | What it isolates |
| --- | --- | --- | --- | --- | --- |
| X | 5 mM | 0.05 mM | 1 mM | −60 | Large distance from equilibrium |
| Y | 5 mM | 2 mM | 10 mM | −45 | **Same ATP as X**, much weaker drive |
| Z | 1 mM | 0.01 mM | 1 mM | −60 | **Same drive as X**, one fifth the ATP |
| Non-example | ≈ 0.4 nM | 5.5 mM | 10 mM | 0 | ATP's bonds are present, but there is no net drive |

- **X versus Y:** "lots of ATP" does not tell you $\Delta G$. You need the ratio $Q$.
- **X versus Z:** $\Delta G$ is free energy **per mole** reacted. The pool size affects how long the supply lasts.
- **Non-example:** an energy source requires a system displaced from equilibrium.

---

### Exit Check (Unassisted Production)

Answer each without looking back.

> [!question] 1. Mechanism recall  
> Explain in three causal steps why ATP hydrolysis gives about −50 kJ/mol in a cell although $\Delta G^{\circ\prime}$ is only about −30.5 kJ/mol.

> [!check]- Answer & Why
>
> 1. $\Delta G^{\circ\prime}$ describes the artificial case where ATP, ADP and $P_i$ are all 1 M.
> 2. Continuous regeneration keeps ADP low and ATP high, so the real $Q$ is far below 1.
> 3. $RT\ln Q$ is then negative (about −20 kJ/mol) and adds to $\Delta G^{\circ\prime}$.
>
> Equivalently, $Q$ is held about $10^8$ to $10^{10}$-fold below $K$. No change to the bond is involved.

> [!question] 2. Calculate  
> [ATP] = 3 mM, [ADP] = 1 mM, [$P_i$] = 10 mM, 37 °C. Find $\Delta G$.

> [!check]- Answer & Why  
> $Q = (10^{-3})(10^{-2})/(3\times10^{-3}) = 3.3\times10^{-3}$. $\ln Q = -5.70$. $\Delta G = -30.5 + 2.58(-5.70) = -45.2$ kJ/mol.
>
> If you got about −27, you entered millimolar values without converting.

> [!question] 3. Discrimination  
> Sample P: 10 mM ATP, 5 mM ADP, 10 mM $P_i$. Sample R: 1 mM ATP, 0.01 mM ADP, 2 mM $P_i$. Which offers more free energy per mole of ATP, and which holds more ATP to spend?

> [!check]- Answer & Why  
> $Q_P = 5\times10^{-3}$, so $\Delta G \approx -44$ kJ/mol. $Q_R = 2\times10^{-5}$, so $\Delta G \approx -58$ kJ/mol. **R offers more per mole**, while **P holds ten times more ATP**. Ratio sets drive and amount sets supply.

> [!question] 4. Novel transfer: two toxins  
> Two identical muscle fibres start at $\Delta G = -58$ kJ/mol. Toxin T blocks all ATP regeneration. Toxin U blocks all regeneration **and** every ATP-using enzyme. Predict $\Delta G$ in each a minute later.

> [!check]- Answer & Why  
> **T:** ATP is drained within seconds to tens of seconds, ADP and $P_i$ rise, $Q$ climbs, and $\Delta G$ moves toward zero.
>
> **U:** $\Delta G$ stays near −58 kJ/mol. Regeneration is off, but so is catalyzed consumption, and uncatalyzed hydrolysis is very slow. This is kinetic stability.
>
> **Principle:** $\Delta G$ changes only when concentrations change. Blocking supply matters because demand keeps running.

> [!question] 5. Spiral link: orders of magnitude  
> A compartment shows $\Delta G = -47.5$ kJ/mol at 37 °C. How many orders of magnitude below $K$ is its $Q$? What would a further 100-fold drop in $Q$ do?

> [!check]- Answer & Why  
> $47.5 / 5.9 \approx 8$ orders of magnitude ($10^8$-fold). A further 100-fold drop is two more orders, adding $2\times5.9 = 11.9$ kJ/mol of magnitude, for $\Delta G \approx -59$ kJ/mol.
>
> Equal **ratios** of $Q$ give equal **steps** of $\Delta G$, because the relationship is logarithmic.

---

### Retention Anchors

**Primitives**

- $\Delta G = \Delta G^{\circ\prime} + RT\ln Q = RT\ln(Q/K)$, with $Q = [\mathrm{ADP}][P_i]/[\mathrm{ATP}]$ in M.
- $\Delta G^{\circ\prime} \approx -30$ kJ/mol. Cell $\Delta G \approx -50$ to $-60$ kJ/mol.
- 10-fold in $Q$ = 5.9 kJ/mol at 37 °C.
- $\tau$ = pool / flux, seconds to minutes for ATP.

**Causal edges**

- Stabilized products → large $K$.
- Continuous regeneration → $Q \ll K$ → large negative $\Delta G$.
- High activation barrier → ATP persists until an enzyme acts.
- Regeneration stops while consumption continues → $Q \to K$ → $\Delta G \to 0$.

**Refuted**

- ✗ "Breaking the bond releases the energy." Bond breaking costs energy; the net favorability comes from the whole reaction and its distance from equilibrium.
- ✗ "ATP is an energy store." It is a small, fast-recycling currency.
