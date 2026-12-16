## Osmosis and Tonicity: Water Across a Selective Membrane

### Advance Organizer

**Where this fits.** You know two things already:

- **Diffusion:** random thermal motion produces a *net* movement (more going one way than the other) down a concentration difference, with no force aiming any molecule.
- **Selective permeability:** a lipid bilayer lets some substances cross easily and holds others back almost completely.

This unit combines them. **What happens when water can cross a membrane but some dissolved substances cannot?**

**The problem it solves.** You will be able to predict whether a cell swells, shrinks, or keeps its size in a given liquid. This matters for fluids put into a patient's veins, for why plants wilt, and for what happens to a cell when its energy supply fails.

**Words you need first**

| Word | Plain meaning |
| --- | --- |
| **Solute** | A dissolved substance (salt, sugar, urea) |
| **Solution** | Water plus its solutes |
| **Permeant** | Able to cross this membrane in the time we care about |
| **Impermeant** | Effectively unable to cross in that time |
| **mM** | Millimolar: thousandths of a mole per liter |
| **Urea** | A small, uncharged, polar waste molecule |
| **Lysis** | A cell bursting |

> [!question] Entry Prediction  
> A red blood cell holds dissolved material at a total of 300 mM of particles, none of which can get out. You drop it into a large beaker of **300 mM urea** in water. Urea *can* cross the membrane.
>
> Does the cell swell, shrink, or stay the same size? Write down your answer and one reason.

> [!check]- Answer & Why  
> **It swells and bursts.** The numbers match (300 and 300), but urea does not stay outside. It diffuses into the cell, where there was none. The cell then holds its original 300 *plus* urea, so it has more dissolved particles than the beaker, and water follows.
>
> If you said "stays the same," you compared total concentrations. That is the most common error here, and the rest of the unit repairs it.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete scene

Take a box split by a membrane. Water can cross it. Sucrose (table sugar) cannot.

- Side A: 100 mM sucrose
- Side B: 300 mM sucrose

Water molecules on both sides are moving randomly, and some from each side cross every instant. More cross from A to B than from B to A. The difference between these two streams is the **net** water movement.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 270" role="img">  
<title>Osmosis between two compartments (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="270" fill="`#ffffff`" />  
<text x="320" y="20" text-anchor="middle" font-size="14" fill="`#111111`">Two-way water traffic, one net direction (svg_diagram)</text>  
<rect x="20" y="35" width="600" height="190" fill="`#e8f4fb`" stroke="`#333333`" stroke-width="2" />  
<line x1="320" y1="35" x2="320" y2="225" stroke="`#333333`" stroke-width="5" stroke-dasharray="12,8" />  
<g fill="`#d97706`">  
<circle cx="70" cy="75" r="9" /><circle cx="150" cy="190" r="9" /><circle cx="215" cy="80" r="9" />  
<circle cx="405" cy="65" r="9" /><circle cx="480" cy="80" r="9" /><circle cx="565" cy="62" r="9" />  
<circle cx="420" cy="195" r="9" /><circle cx="505" cy="185" r="9" /><circle cx="580" cy="200" r="9" />  
<circle cx="585" cy="125" r="9" /><circle cx="455" cy="125" r="9" /><circle cx="525" cy="130" r="9" />  
</g>  
<line x1="250" y1="125" x2="385" y2="125" stroke="`#1d4ed8`" stroke-width="9" />  
<polygon points="385,112 410,125 385,138" fill="`#1d4ed8`" />  
<line x1="380" y1="165" x2="275" y2="165" stroke="`#1d4ed8`" stroke-width="3" />  
<polygon points="275,158 261,165 275,172" fill="`#1d4ed8`" />  
<text x="120" y="135" text-anchor="middle" font-size="13" fill="`#111111`">more water crosses →</text>  
<text x="200" y="170" text-anchor="middle" font-size="13" fill="`#111111`">less returns</text>  
<text x="170" y="248" text-anchor="middle" font-size="13" fill="`#111111`">A: 100 mM sucrose (few particles)</text>  
<text x="470" y="248" text-anchor="middle" font-size="13" fill="`#111111`">B: 300 mM sucrose (more particles)</text>  
<text x="320" y="265" text-anchor="middle" font-size="12" fill="`#444444`">Dots = sucrose, which cannot cross. Water (blue) fills both sides.</text>  
</svg>

This net movement of water through a selective membrane is **osmosis**: water diffuses toward the side with **more dissolved particles**, where water is less "available" to leave.

#### Step 2: Count particles, not formula units

Water responds to the **number** of dissolved particles. Table salt breaks apart in water, so one unit of NaCl becomes two independent particles, Na⁺ and Cl⁻.

**Osmolarity** is the concentration of dissolved particles. Its unit here is **mOsm** (milliosmolar: thousandths of a mole of *particles* per liter).

| Solution (100 mM each) | Particles per unit ($i$) | Osmolarity |
| --- | --- | --- |
| Glucose | 1 (stays whole) | 100 mOsm |
| Urea | 1 (stays whole) | 100 mOsm |
| NaCl | 2 (Na⁺, Cl⁻) | 200 mOsm |
| CaCl₂ | 3 (Ca²⁺, Cl⁻, Cl⁻) | 300 mOsm |

For a mixture, multiply each concentration by its $i$, then add:

$$
\text{osmolarity} = i_1c_1 + i_2c_2 + \dots
$$

Comparing **total** osmolarity gives three labels. A solution is **hyperosmotic** (higher than the comparison), **isosmotic** (equal), or **hypoosmotic** (lower). These words describe counting only. They do not yet say what the cell's final size will be.

#### Step 3: Ask which particles stay put

**Tonicity** is what a surrounding solution does to a cell's volume in the end. Only **impermeant** solutes set it.

| Outside solution is | Impermeant osmolarity outside, compared with the cell's starting value | Final result |
| --- | --- | --- |
| **Hypotonic** | Lower | Cell swells |
| **Isotonic** | Equal | Cell keeps its volume |
| **Hypertonic** | Higher | Cell shrinks |

Why do permeant solutes drop out? An uncharged permeant solute such as urea keeps moving until its concentration is the same inside and outside. Call that concentration $p$. Water stops its net movement when the totals match:

$$
\text{impermeant}_{in} + p = \text{impermeant}_{out} + p
$$

The $p$ cancels. What remains is the invariant rule:

$$
\text{impermeant}_{in,\,final} = \text{impermeant}_{out}
$$

#### Step 4: From direction to volume

The trapped particles never leave, so their **amount** (concentration × volume) is fixed. In a beaker so large that its concentration barely changes:

$$
\frac{V_{final}}{V_{start}} = \frac{\text{impermeant}_{in,\,start}}{\text{impermeant}_{out}}
$$

This assumes a simple model cell: a freely stretching bag, no wall, with its whole volume behaving as water.

#### The procedure as a state machine

```mermaid
flowchart TD
    A["List every solute on both sides"] --> B["Count particles: mOsm = i x mM"]
    B --> C["Label each solute: permeant or impermeant"]
    C --> D["First: water moves toward higher TOTAL mOsm"]
    D --> E["Next: permeant solute diffuses down its own gradient, water follows"]
    E --> F{"Final: outside IMPERMEANT mOsm vs cell's start"}
    F -->|lower| G["Hypotonic: ends swollen"]
    F -->|equal| H["Isotonic: ends at starting volume"]
    F -->|higher| I["Hypertonic: ends shrunken"]
```

The "first, then next" order assumes water crosses much faster than the solute does.

#### Worked Example 1: impermeant solute only

**Setup:** A model cell has 300 mOsm of trapped particles. It goes into a large bath of 200 mM NaCl. Treat NaCl as impermeant: the cell effectively keeps Na⁺ out, and Cl⁻ cannot enter in quantity alone because that would separate charges.

| Step | Action | Why |
| --- | --- | --- |
| 1 | Outside = $2 \times 200 = 400$ mOsm | NaCl gives two particles |
| 2 | All 400 is impermeant | Neither ion builds up inside |
| 3 | 400 > 300, so water leaves | Water goes toward more particles |
| 4 | $V_{final}/V_{start} = 300/400 = 0.75$ | The same particles must be concentrated to 400 |

**Conclusion:** the solution is hypertonic, and the cell ends at 75% of its starting volume.

#### Worked Example 2: add a permeant solute

**Setup:** The same cell goes into 150 mM NaCl **plus** 200 mM urea.

Outside: impermeant $= 2 \times 150 = 300$; permeant $= 200$; total $= 500$ mOsm.

| State | Cell volume | Trapped particles inside | Urea inside | Total inside vs outside | What happens next |
| --- | --- | --- | --- | --- | --- |
| Start | 1.0 | 300 | 0 | 300 vs 500 | Water leaves |
| Early (limiting case: no urea has entered yet) | 0.6 | 500 | 0 | 500 vs 500 | Urea enters; its outside level is higher |
| End | 1.0 | 300 | 200 | 500 vs 500 | No further net change |

As urea enters, it raises the particle count inside, so water comes back. In a real cell, some urea enters while water is leaving, so the lowest volume lies between 0.6 and 1.0.

**Conclusion:** this solution is **hyperosmotic but isotonic**. It causes a temporary shrink and no lasting change.

#### Faded Example: your turn on the last steps

**Setup:** The same cell goes into 100 mM NaCl plus 300 mM glycerol. Glycerol is a small uncharged molecule that is permeant here.

**Step 1 (done for you):** impermeant outside $= 200$ mOsm; permeant $= 300$; total $= 500$ mOsm.

> [!question] Faded Step 2  
> Which way does water move **first**, and why?

> [!check]- Answer & Why  
> **Out of the cell.** At first glycerol is almost all outside, so the comparison is 300 inside against 500 outside. Water moves toward the higher particle count.

> [!question] Faded Step 3  
> What is the **final** volume relative to the start? Name the tonicity.

> [!check]- Answer & Why  
> $300/200 = 1.5$. The solution is **hypotonic**, and the cell ends swollen. Glycerol equalizes across the membrane and cancels out. Only the 200 mOsm of NaCl opposes the cell's 300.
>
> So the cell shrinks first and then swells past its starting size, although the outside solution began with the higher total. (A real cell might burst before reaching 1.5.)

---

### First-Principles Mechanism & Misconceptions

#### Why particles pull water their way

No solute "pulls" on water from across the membrane. The cause is statistical.

**A molecular picture.** At each face of the membrane, randomly moving water molecules arrive and sometimes cross. On the side with more solute, a smaller fraction of the molecules there are water. So slightly fewer water molecules leave that side per second than arrive from the other side. This picture is a simplification, but it gets the direction right.

**The deeper reason.** Entropy counts arrangements. When water moves into the particle-rich side, that side gets bigger and its trapped particles have more places to be. That raises the number of arrangements, so it is the overwhelmingly likely direction.

This also explains why a small ion and a large sugar count equally in the simple model. What matters is how many independent particles there are, not their size.

#### Misconception 1: "Osmosis needs energy or a pump"

A **pump** is a membrane protein that spends cellular energy to push a substance where it would not go by itself.

> [!question] Predict  
> You seal sucrose solution inside an artificial bag that passes water but not sucrose. It has no proteins and no energy source. You put it in pure water. Does anything happen?

> [!check]- Answer & Why  
> **Refute:** the bag gains water and swells. Nothing in it can spend energy.
>
> **Repair:** osmosis is **passive**. Random thermal motion supplies the movement, and the difference in particle concentration supplies the net direction. A living cell *does* spend energy to keep certain **solutes** unequal across its membrane. Water then responds to that difference at no additional energy cost.

#### Misconception 2: "Tonicity is just total concentration"

> [!question] Predict  
> Two beakers each have a total of 300 mOsm. One holds 150 mM NaCl, the other 300 mM urea. Will a 300 mOsm red blood cell behave the same in both?

> [!check]- Answer & Why  
> **Refute:** no. In NaCl it keeps its volume. In urea it swells and bursts.
>
> **Repair:** the two beakers are **isosmotic** to the cell, but only the NaCl one is **isotonic**. Ask two separate questions: *How many particles?* (osmolarity) and *Which of them stay outside?* (tonicity).

#### Boundary conditions: where the simple model breaks

| Situation | What goes wrong | Consequence |
| --- | --- | --- |
| High concentration | Particles interact, so they do not act fully independently (the "ideal solution" assumption fails) | 0.9% NaCl (154 mM) calculates to 308 mOsm but measures about 286 |
| Charged large molecules, such as proteins | They hold small oppositely charged ions near them | Simple counting can give the wrong value |
| A rigid wall (plants, many bacteria) | The stretched wall pushes back with pressure (**turgor**) | Net water entry can stop while particle concentrations are still unequal |
| Real cell contents | Part of the volume is protein and other material, not water | Volume changes are smaller than the formula predicts |
| Small outside space | Water movement changes the outside concentration too | The large-bath formula does not apply |
| Long times | A slowly crossing solute eventually counts as permeant, and living cells can adjust their own solutes | "Impermeant" always means "on this timescale" |

---

### Contrasting Cases

All cells below start with 300 mOsm of trapped particles. Assume ideal counting and that the named sugar and salts cannot cross.

| Outside solution | Total mOsm | Impermeant mOsm | Osmotic label | Tonicity | What you see |
| --- | --- | --- | --- | --- | --- |
| 300 mM sucrose | 300 | 300 | Isosmotic | Isotonic | No change |
| 150 mM sucrose | 150 | 150 | Hypoosmotic | Hypotonic | Swells (formula: 2×; a red cell is likely to burst) |
| 300 mM urea | 300 | 0 | Isosmotic | Hypotonic | Swells until it bursts |
| 150 mM NaCl + 300 mM urea | 600 | 300 | Hyperosmotic | Isotonic | Shrinks, then recovers |
| 250 mM NaCl | 500 | 500 | Hyperosmotic | Hypertonic | Shrinks and stays at 0.6× |

Compare rows 1 and 3: same total, opposite fates. Compare rows 1 and 4: different totals, same final volume.

**Non-example.** A drop of dye spreading through a glass of water is diffusion, but **not osmosis**. There is no selective membrane, so the dye simply spreads out, and no compartment gains or loses volume.

---

### Exit Check (Unassisted Production)

Answer each from memory, on paper, before opening the key.

> [!question] 1. Mechanism recall  
> Explain to a beginner why water moves toward the side with more trapped particles, and why this costs no energy.

> [!check]- Answer & Why  
> A complete answer includes:
>
> - Water molecules cross **both ways** by random thermal motion.
> - The side with more particles sends back fewer water molecules than it receives, so there is a net flow toward it.
> - Water entering that side increases the number of possible arrangements (entropy).
> - No pump is needed, because nothing is being pushed against water's own tendency.

> [!question] 2. Discrimination  
> A 300 mOsm cell goes into each of these separately: (a) 200 mM glucose, (b) 150 mM NaCl, (c) 100 mM CaCl₂, (d) 250 mM urea. Assume glucose and the salts cannot cross, urea can, and counting is ideal. Give each osmolarity and tonicity.

> [!check]- Answer & Why
>
| Solution | Osmolarity | Tonicity | Why |
| --- | --- | --- | --- |
| (a) Glucose | 200 mOsm | Hypotonic (1.5×) | One particle each; 200 < 300 |
| (b) NaCl | 300 mOsm | Isotonic | 2 × 150 |
| (c) CaCl₂ | 300 mOsm | Isotonic | 3 × 100 |
| (d) Urea | 250 mOsm | Hypotonic (bursts) | Its impermeant osmolarity is zero |
>
> Urea has a higher osmolarity than glucose yet is *more* damaging, because none of it stays outside.

> [!question] 3. Quantitative transfer  
> A 300 mOsm cell goes into 250 mM NaCl plus 100 mM glycerol (permeant). Predict the first water movement, the final volume, and the final glycerol concentration inside.

> [!check]- Answer & Why
>
> - **Outside:** impermeant 500, permeant 100, total 600 mOsm.
> - **First:** water leaves, since 600 > 300.
> - **Final volume:** $300/500 = 0.6$. The solution is hypertonic.
> - **Glycerol inside:** 100 mM, matching outside.
> - **Check:** inside total is $500 + 100 = 600$, which equals the outside total.

> [!question] 4. Novel perturbation  
> An animal cell contains proteins and other molecules that cannot leave. Na⁺ normally leaks in slowly, and pumps send it back out, so outside NaCl acts as impermeant. A toxin stops the pumps. Predict what happens to cell volume over a long period, and explain why.

> [!check]- Answer & Why  
> **The cell tends to swell, and may burst.**
>
> - Without pumping, leaked Na⁺ stays inside, and Cl⁻ can accompany it. Over this longer time, NaCl behaves as **permeant**.
> - Outside NaCl therefore stops counterbalancing the cell's contents.
> - The trapped molecules are still impermeant, so the inside keeps having extra particles, and water keeps following.
> - The swelling is gradual because salt leaks in slowly.
>
> In real cells K⁺ also leaks out, which delays the swelling, and charged proteins make exact numbers more complex than simple counting. The toxin ouabain blocks one such pump, the one that moves Na⁺ and K⁺.

> [!question] 5. Spiral link: flux, steady state, and bottlenecks  
> (a) A cell's volume has stopped changing. Has water stopped crossing? (b) In Worked Example 2, which step limits how quickly the cell recovers its size? (c) Is a living cell that keeps Na⁺ low by pumping at equilibrium?

> [!check]- Answer & Why
>
> - (a) **No.** Water flux in equals water flux out, so the net flux is zero.
> - (b) **Urea crossing the membrane.** It is the slower step, so it is the bottleneck; water can follow only as fast as urea arrives.
> - (c) **No.** It is a **steady state**: like a leaky bucket, Na⁺ leaks in and is pumped out at equal rates, with continual energy spending. Stop the energy supply and the level changes.

---

### Retention Anchors

**Primitives**

- **Osmosis:** net water diffusion through a selective membrane toward more dissolved particles.
- **Osmolarity:** particle concentration, $\sum i \times c$.
- **Tonicity:** effect on final cell volume, set by impermeant solutes only.

**Causal edges**

- More particles on one side → net water flow toward that side.
- Permeant solute evens out → it cancels from the final water balance.
- Outside impermeant concentration lower → swelling; higher → shrinking.
- Pumps stop → Na⁺ effectively permeant → water follows trapped contents → swelling.

**Refuted**

- ✗ "Osmosis needs a pump." Water movement is passive.
- ✗ "Equal total concentration means isotonic." Isosmotic urea bursts red blood cells.

**Limit to remember:** particle counting is an idealization. It weakens at high concentrations and with charged large molecules, and pressure from a wall can change the outcome.

**Next:** so far you have treated "can it cross?" as a given. The next unit, on channels and carriers, examines how proteins help particular substances cross a membrane.
