## Conformational Switching and Allostery

### Advance Organizer

**Where this fits.** The last unit gave you a picture of a protein binding a ligand (a molecule that docks onto it): the binding site has a shape and charge pattern, many weak contacts add up, and occupancy follows $\text{fraction bound} = [L]/([L]+K_d)$. That picture treated the protein as one fixed shape. Real proteins flex, and that flexing is what this unit adds.

**What problem it solves.** A cell cannot make or destroy a protein every time conditions change, because that takes minutes to hours. It can, however, flip existing proteins between "working" and "not working" shapes in a fraction of a second. This unit gives you the model for how that flipping is controlled: a protein is a **state machine** with a few shapes, and binding events change which shape is most populated.

**Prerequisite refreshers (one sentence each).**

- *Kd and occupancy:* $K_d$ is the ligand concentration at which half of the binding sites are occupied, and a smaller $K_d$ means tighter binding.
- *K versus Q, and ΔG under cell conditions:* the sign of ΔG says which way a reversible change drifts, and the ratio of two populations at equilibrium is set by $\Delta G = -RT\ln K$.

**New vocabulary, pre-trained.**

- **Conformation**: one of the 3D arrangements a protein can adopt, with the same covalent bonds but folded or tilted differently.
- **State**: a conformation treated as a named category. We will call two of them **T** ("tense", the weak binder) and **R** ("relaxed", the tight binder).
- **Population**: the fraction of the protein copies in a sample that are in a given state at a given moment.

---

### Entry Prediction

> [!question] Entry Prediction  
> A protein flickers rapidly between two shapes. Shape **T** binds a ligand weakly ($K_d = 100\ \mu\text{M}$). Shape **R** binds it tightly ($K_d = 1\ \mu\text{M}$). With no ligand present, 90% of the copies are in T and 10% are in R. You now add 10 µM ligand and wait for everything to settle.
>
> Commit to a prediction: does the fraction of copies in R go **down**, **stay near 10%**, or **go up**? And if it changes, why would a ligand, which only *binds*, change the *shape* populations?

> [!check]- Answer & Why  
> It goes **up**, to about 53% R (computed below). The shapes flicker in rapid exchange, so the populations are not frozen. Whenever a copy happens to be in R, the ligand holds on to it 100 times more tightly than it holds on to T. Copies stuck to a ligand in R tend to stay in R, while copies in T mostly lose the ligand again. The ligand therefore acts like a ratchet that keeps catching the R shape. Nothing forces the protein to change shape. The ligand only changes which shape is the better place to be.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete scenario

Imagine a huge crowd of identical protein copies, each flickering between T and R. At any instant most are T and a few are R. Ligand molecules drift through and stick to whichever copy they meet, and R copies hold on much longer.

Here are the numbers, using the same protein as the prediction.

- Baseline exchange without ligand: T : R = 9 : 1. The ratio of free T to free R is called $L_0$ (so $L_0 = 9$).
- Ligand: $[L] = 10\ \mu\text{M}$.
- Within one state, bound : free $= [L]/K_d$. This is just the occupancy curve rearranged.

#### Step 2: Representational table

Each state's total population is its free part plus its bound part. The free part is its baseline share, and bound = free × $[L]/K_d$, so total = baseline × $(1 + [L]/K_d)$.

| State | Baseline weight (free) | $[L]/K_d$ | Total weight = baseline × $(1+[L]/K_d)$ | Share |
| --- | --- | --- | --- | --- |
| T | 9 | $10/100 = 0.1$ | $9 \times 1.1 = 9.9$ | $9.9/20.9 = 47\%$ |
| R | 1 | $10/1 = 10$ | $1 \times 11 = 11$ | $11/20.9 = 53\%$ |

The R share rose from 10% to 53%. The ligand binds R about 100 times more tightly, which beats R's 9-to-1 baseline disadvantage.

```mermaid
flowchart LR
  T["T free (weak binder)"] <-->|"baseline T:R = 9:1"| R["R free (tight binder)"]
  T -->|"+ L, Kd = 100 uM"| TL["T with L bound"]
  R -->|"+ L, Kd = 1 uM"| RL["R with L bound"]
  TL <-->|"exchange continues"| RL
```

#### Step 3: Abstract rule

For any state, with several independent binding sites $i$:

$$
\text{Weight}_{\text{state}} = \text{baseline}_{\text{state}} \times \prod_i \left(1 + \frac{[X_i]}{K_{d,i,\text{state}}}\right)
$$

$$
\text{fraction in R} = \frac{\text{Weight}_R}{\text{Weight}_T + \text{Weight}_R}
$$

**Default stated:** we define R as the *active* state, so "output" means the fraction in R.

#### Free-energy view (spiral link to the ΔG ledger)

At 37 °C, $RT \approx 2.58\ \text{kJ/mol}$.

- T→R is uphill without ligand: $\Delta G = RT\ln 9 \approx +5.7\ \text{kJ/mol}$.
- Ligand binds R better than T by $RT\ln 100 \approx 11.9\ \text{kJ/mol}$.
- With a saturating ligand, the net change is $5.7 - 11.9 = -6.2\ \text{kJ/mol}$. That gives $K = e^{6.2/2.58} \approx 11$, so R:T ≈ 11:1.

Equivalently, from the rule at saturation, R:T $= K_{d,T}/(K_{d,R}\,L_0) = 100/9 \approx 11$. The ligand does not add energy to the protein. It rewrites the ledger by paying a bigger binding bonus to one state.

---

### Faded Examples: Regulators at a Separate Site

An **allosteric regulator** binds at a *different* site from the main one. The name comes from *allo* ("other") plus *site*. The rule is unchanged, because each independent site contributes its own factor to each state's weight.

Take the same protein (baseline T:R = 9:1) and add a second, separate site. An **inhibitor** binds there with $K_d = 1\ \mu\text{M}$ to T but $100\ \mu\text{M}$ to R. Here is the worked step for 10 µM inhibitor and no main ligand.

1. Factor for T: $1 + 10/1 = 11$. Factor for R: $1 + 10/100 = 1.1$.
2. Weights: T $= 9 \times 11 = 99$, R $= 1 \times 1.1 = 1.1$.
3. Fraction in R $= 1.1/100.1 \approx 1.1\%$.

The inhibitor never touches the main site. It binds T tightly, which pulls the population toward T and starves the active state.

> [!question] Faded Example 1  
> An **activator** binds the separate site with $K_d = 1\ \mu\text{M}$ to R and $100\ \mu\text{M}$ to T. Add 10 µM activator, with no main ligand. Fill in the three steps: the factor for each state, the weights, and the fraction in R.

> [!check]- Answer & Why  
> Factor for T: $1 + 10/100 = 1.1$. Factor for R: $1 + 10/1 = 11$. Weights: T $= 9 \times 1.1 = 9.9$, R $= 1 \times 11 = 11$. Fraction in R $= 11/20.9 \approx 53\%$. The activator is the mirror image of the inhibitor. It pays its binding bonus to R, so R grows from 10% to 53%.

> [!question] Faded Example 2  
> Now add **both** 10 µM main ligand (from the first example: $K_{d,T}=100$, $K_{d,R}=1\ \mu\text{M}$) **and** 10 µM of the inhibitor above. Fill in the factors, the weights, and the fraction in R. What does the inhibitor do to the ligand's effect?

> [!check]- Answer & Why  
> T $= 9 \times 1.1 \times 11 = 108.9$. R $= 1 \times 11 \times 1.1 = 12.1$. Fraction in R $= 12.1/121.0 = 10\%$. The ligand alone raised R from 10% to 53%, and the inhibitor alone cut it to 1.1%. Together they land back at the 10% baseline. The two sites never touch, yet their effects multiply because both act on the same shared quantity: the T-versus-R balance.

---

### First-Principles Mechanism & Misconceptions

#### Why binding shifts populations (and the two paths)

The causal chain has three links.

1. The shapes interconvert quickly, so the populations track the lowest-free-energy mix.
2. Binding releases free energy, and the amount differs by state (tighter binding means a bigger release).
3. Equilibrium therefore favors the state with more binding payoff, in proportion to ligand concentration.

There are two stories for *how* the ligand finds the state it prefers.

- **Conformational selection:** the ligand binds the R copies that already exist, and so pulls the population toward R.
- **Induced fit:** the ligand binds a T copy first, and the protein then converts to R while holding it.

Both are legs of the same square in the diagram. At equilibrium the populations depend only on the four binding and exchange values, not on which path is taken. The paths differ in *speed*, and real proteins may use either or both.

#### Misconception 1: "A protein has one fixed shape that a ligand fits like a rigid lock"

> [!question] Predict  
> In the first example, every protein copy is a single rigid shape with $K_d = 100\ \mu\text{M}$. How would the "fraction bound" at 10 µM compare with the flexible protein?

> [!check]- Answer & Why  
> A rigid $K_d = 100\ \mu\text{M}$ protein would be only about $10/110 \approx 9\%$ bound at 10 µM. The flexible one is much more occupied, because the R fraction rises and R binds tightly. The lock-and-key picture misses the extra binding gained by population shift.

**Refute.** The protein samples several shapes in rapid exchange. A ligand does not require a perfectly matching shape to already exist. It stabilizes the shape it fits best and raises that shape's population.

**Repair.** Replace the lock with a *menu of shapes with changing popularity*. The ligand is a vote for one state.

#### Misconception 2: "Allosteric regulators bind the active site"

> [!question] Predict  
> A molecule lowers a protein's activity by 90% but binds at a pocket 3 nm away from the main site. Which model explains the effect: it blocks the main site, or something else?

> [!check]- Answer & Why  
> Something else. It binds a separate site and prefers T. That shifts the T–R balance, so fewer copies are in R, the active state, and activity drops. A molecule that merely occupied the main site would block ligand binding directly, which is a different mechanism with a different signature.

**Refute.** The active site (the main site where the protein does its job) is not where allosteric regulators bind. They bind elsewhere, and the *distance* between sites is bridged by the shared conformational state.

**Repair.** Information travels between sites through *populations*, not through space. Two sites "talk" because both read the same T–R ratio.

> [!info] Boundary conditions  
> The two-state model is a simplification. [Confirmed] Real proteins sample more than two conformations and many have continuous motions. The T/R model is useful for *predicting direction and shape of responses*, but it is not a literal map of every protein. It also assumes fast exchange between states and independent binding sites.

---

### Cooperativity: Why the Curve Becomes S-Shaped

**Cooperativity** means that binding at one site makes binding at another site easier. Two sites sharing the same T–R switch produce it automatically.

Take a protein with **two identical main sites**. Use baseline T:R = 100:1 ($L_0 = 100$), $K_{d,R}=1\ \mu\text{M}$, and $K_{d,T}=100\ \mu\text{M}$. Each state's weight now has a *squared* factor, because there are two sites:

$$
\text{Weight}_T = 100\,(1+[L]/100)^2,\qquad \text{Weight}_R = (1+[L]/1)^2
$$

| [L] (µM) | % of protein in R | Cooperative: fraction of sites bound | Hyperbola, same half point ($[L]/([L]+10)$) |
| --- | --- | --- | --- |
| 0 | 1% | 0 | 0 |
| 1 | 4% | 0.03 | 0.09 |
| 3 | 13% | 0.12 | 0.23 |
| 10 | 50% | 0.50 | 0.50 |
| 30 | 85% | 0.86 | 0.75 |
| 100 | 96% | 0.97 | 0.91 |

**Reading the table.** Half the sites are bound at 10 µM in both columns, but the cooperative curve starts *lower* and finishes *higher*. Going from 10% to 90% of sites bound takes about 2.6 µM to 39 µM (roughly a 15-fold range of ligand). A hyperbola needs an 81-fold range for the same change.

**Mechanism.** At low ligand, nearly all copies are in T, which binds weakly, so little happens. Once some ligand binds, the first binding events pull copies into R. R has tight sites, so a second ligand now binds *much* more easily. The first ligand has primed the second site by paying part of the T→R cost. This is the S-shape, or **sigmoidal** response. It acts like a sharper switch than a single site can provide.

---

### Contrasting Cases

|  | Case A: Allosteric inhibitor | Case B: Allosteric activator | Case C: Cooperative main ligand | **Non-example 1:** states exist, but equal $K_d$ | **Non-example 2:** molecule blocks the main site |
| --- | --- | --- | --- | --- | --- |
| Binds where? | Separate site | Separate site | Main sites (several) | Main site | Main site |
| Prefers which state? | T | R | R | Neither | Not state-dependent |
| Effect on R population | Down (10% → 1%) | Up (10% → 53%) | Up as ligand rises, steeply | **None** | None needed |
| Response shape | Shifts the curve right | Shifts the curve left | Sigmoidal | Hyperbolic | Hyperbolic, with competition |
| Why | Pays its bonus to T | Pays its bonus to R | Each binding event helps the next | Ligand has no preference, so no net push | The action is occupancy, not population shift |

**Take-away.** What separates the allosteric cases from the non-examples is **different affinity for different states**. If the two states bind a molecule equally well, binding cannot shift the populations. If a molecule only occupies the main site, it works by getting in the way and not by changing shape.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, explain why adding a ligand that binds R more tightly than T can raise the fraction of protein in R, even though the ligand never "pushes" on the protein. Include the role of rapid exchange between states.

> [!check]- Answer & Why  
> Because T and R are in rapid exchange, populations follow free energy. Binding to R releases more free energy than binding to T, so the R-bound arrangement is the lower-energy place to be. The system redistributes toward R until populations match the new balance. The ligand does not push. It changes the free-energy ledger by paying a larger bonus to one state. Without rapid exchange, copies could not move to the favored state.

> [!question] 2. Discrimination  
> A student measures three molecules acting on a protein. (a) Molecule X binds far from the main site and lowers activity. (b) Molecule Y binds the main site and prevents the normal ligand from binding. (c) Molecule Z binds far from the main site and raises activity. Label each as allosteric or not, and say which state X and Z prefer.

> [!check]- Answer & Why  
> X is allosteric and prefers **T** (it lowers the R fraction). Y is **not allosteric**: it works by occupying the main site, with no shift in conformational populations required. Z is allosteric and prefers **R**. The location (separate site) plus a state-dependent affinity are the signature of allostery.

> [!question] 3. Novel transfer  
> A mutation stabilizes T so that the baseline T:R becomes 99:1 ($L_0 = 99$) in the one-site protein from the first example ($K_{d,T}=100\ \mu\text{M}$, $K_{d,R}=1\ \mu\text{M}$). Compute the fraction in R at 10 µM ligand, compare it with the original 53%, and state what the mutation does to the ligand level needed for half activity.

> [!check]- Answer & Why  
> T $= 99 \times 1.1 = 108.9$, R $= 1 \times 11 = 11$, so R $= 11/119.9 \approx 9\%$. The original protein reached 53% at the same ligand level. The mutation leaves each state's binding unchanged, but it moves the baseline toward T, so the ligand must pay off a bigger uphill cost before R dominates. A higher ligand concentration is needed for half activity.

> [!question] 4. Cooperativity sketch  
> Without computing, sketch (in words or a quick drawing) the fraction-bound versus ligand curve for a two-site protein with a strong R preference, and for a protein with two *independent* sites of the same $K_d$. Explain why one curve is steeper in the middle.

> [!check]- Answer & Why  
> The independent-site protein follows a hyperbola, rising fastest at zero ligand and flattening smoothly. The two-site switch curve is S-shaped: flat and low at first, steep through the middle, then flat near full occupancy. It is steeper because the first binding events shift copies into R, which makes the remaining sites bind more tightly. Binding events help each other. In independent sites, one binding event tells the other site nothing.

> [!question] 5. Spiral link: the ΔG ledger  
> In the one-site protein, suppose R binds the ligand only **10 times** more tightly than T (instead of 100), with the same baseline T:R = 9:1. Using $RT \approx 2.58\ \text{kJ/mol}$, compute the ΔG for T→R without ligand, the extra binding free energy for R, and the net ΔG with saturating ligand. Then state the R fraction at saturation.

> [!check]- Answer & Why  
> T→R without ligand: $RT\ln 9 \approx +5.7\ \text{kJ/mol}$ (uphill). Extra binding bonus for R: $RT\ln 10 \approx 5.9\ \text{kJ/mol}$. Net: $5.7 - 5.9 \approx -0.3\ \text{kJ/mol}$, which is nearly zero. So R:T ≈ 10/9 and the R fraction at saturation is about $10/19 \approx 53\%$. A modest 10-fold preference only just pays off the T→R cost, so the shift is small. A 100-fold preference (bonus 11.9 kJ/mol) gives a decisive swing toward R.

---

### Retention Anchors

**Lean primitives**

- A protein is a state machine: a few shapes in rapid exchange, each with its own $K_d$ and population.
- State weight = baseline × $\prod(1 + [X]/K_d)$. Fraction in R = $W_R/(W_T+W_R)$.
- Allostery = a regulator at a separate site shifts T–R populations, so activity changes at a distance.
- Cooperativity = several sites sharing one T–R switch, giving a sigmoidal curve.

**Causal edges**

- Rapid exchange → populations track free energy.
- Ligand binds R tighter → R-bound is the lower-free-energy arrangement → R fraction rises.
- Binding at site 1 raises R → R binds site 2 tighter → site 2 fills at lower ligand.
- Regulator prefers T → T weight rises → R fraction falls → activity falls.
- Same $K_d$ in both states → no preference → no shift, however many states exist.

**Refuted misconceptions**

- ✗ "One fixed shape; a ligand fits like a rigid lock." → ✓ Several shapes in exchange, and the ligand stabilizes the best-fitting one.
- ✗ "Allosteric regulators bind the active site." → ✓ They bind elsewhere and act through shared conformational populations.

**Boundary:** two-state T/R models predict direction and sigmoid shape, but real proteins sample a continuum.
