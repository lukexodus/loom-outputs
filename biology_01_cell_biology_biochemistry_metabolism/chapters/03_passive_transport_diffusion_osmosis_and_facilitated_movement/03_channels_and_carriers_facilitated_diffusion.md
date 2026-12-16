## Channels and Carriers: Facilitated Diffusion

### Advance Organizer

In the last two units you learned two facts that now collide:

1. **Unit ch01.it03 (selective permeability):** the oily core of a bilayer is a poor place for ions and large polar molecules. Moving them through it unaided is so slow that it barely happens.
2. **Unit ch03.it01 (diffusion):** a concentration difference drives net movement from high to low, with no force needed, as long as molecules can actually move.

Glucose, K⁺, and water are all things a cell must exchange quickly, and the bilayer alone blocks most of them. **Facilitated diffusion** is how proteins solve this. They give the solute a route across the membrane, and the gradient still decides which way things go.

This unit introduces two protein designs:

- **Channel:** a gated pore with a selectivity filter.
- **Carrier (uniporter):** a protein that moves one solute by cycling through shapes.

Both make crossing easier. Neither changes which direction is downhill.

> [!question] Entry Prediction  
> A cell sits in a solution with **10 mM** glucose outside and **1 mM** glucose inside. You insert a protein that gives glucose an easy route across the membrane. Predict (a) which way net glucose movement goes, and (b) what the inside concentration is after a very long time. Commit to an answer before reading on.
>
> > [!check]- Answer & Why  
> > (a) Net movement is **inward**, from high to low. (b) The inside concentration rises toward **10 mM**, where the two sides match. The protein only gives glucose a route. It does not add an energy source, so the gradient still sets direction, and at equal concentrations there is no net push either way. (If the cell is consuming glucose, the inside level stays below 10 mM as a steady state, but net flow is still inward.)

### Intuition to Formalism (Concreteness Fading)

**Concrete scenario: two ways through a wall.**  
Imagine a crowded room (outside) next to an emptier room (inside), separated by a wall that people can't get through. Two modifications are possible:

- **A doorway.** A fixed opening, sometimes with a door that opens and closes. People walk through whenever it is open, and mostly in the direction of the emptier room, because that is where the random wandering of a crowd leads.
- **A revolving door with one seat.** One person at a time gets in on the crowded side, the door rotates, and the person gets out on the other side. The door has no engine. It just works better when people are queueing on the crowded side.

Neither modification pushes anyone from the emptier room to the crowded one. They only make the existing flow possible.

**Representational: the same two ideas, drawn out.**

| Feature | Channel (doorway) | Carrier / uniporter (revolving door) |
| --- | --- | --- |
| Structure | A pore running all the way through, usually with a gate | A binding site that faces only one side at a time |
| What changes during use | The gate opens or closes | The whole protein switches between two shapes |
| Selectivity comes from | A **selectivity filter**, a narrow stretch of the pore that fits one solute | **Binding-site complementarity** (ch02.it03) |
| Typical speed | Very fast (about 10⁷–10⁸ ions per second per channel) | Much slower (hundreds to thousands per second) |
| Solutes | Ions, water | Sugars, amino acids |

A carrier is slower because the protein must physically change shape on every trip, while an open channel just lets the solute stream through. This unit only needs you to see that difference. Exactly how flux depends on concentration is the next unit's job.

**Terms pre-trained:**

- **Pore:** a water-filled tunnel through a protein.
- **Gated:** the pore can switch between open and closed, as a protein state machine (ch02.it04).
- **Selectivity filter:** the narrowest part of a pore, built to accept one solute and reject similar ones.
- **Uniporter:** a carrier that moves one kind of solute in one direction at a time.

**Abstract invariant rule.**  
For one uncharged solute with a protein-provided route:

$$
\text{net flux direction} = \text{direction of decreasing concentration}
$$

This holds whatever the route looks like. The protein sets how easy the trip is, and the gradient sets which way is downhill.

### First-Principles Mechanism & Misconceptions

#### Why a pore needs a "filter": the energy ledger

An ion in water is surrounded by a shell of water molecules whose partial charges point toward it (ion-dipole forces, Chemistry 01). Squeezing into a narrow pore means **stripping off this shell** (dehydration), which costs energy. A pore that only offered a hydrocarbon wall would make this cost impossible to pay.

The **K⁺ channel** solves it with a filter lined by backbone carbonyl oxygens (the C=O groups of the peptide chain). These are partial negative charges, spaced to sit where water molecules had been around a K⁺. The ion gives up its water partners and immediately gains new ones. The books balance and K⁺ slides through.

**Na⁺ is smaller than K⁺.** The filter's oxygens are held rigidly at K⁺-sized distances, so they cannot reach in close enough to pay back Na⁺'s dehydration cost. Na⁺ keeps its water shell and stays out. This is why a *smaller* ion is blocked: selectivity here means **matching the dehydrated ion**, not just fitting through a hole. (The overall picture is well established. Finer details of exactly which interactions dominate are still researched.)

#### The carrier as a four-state machine

```mermaid
flowchart LR
  A["1. Open-out<br/>site empty, faces outside"] <-->|"solute binds / unbinds (outside)"| B["2. Bound-out<br/>solute in site, faces outside"]
  B <-->|"protein switches shape"| C["3. Bound-in<br/>solute in site, faces inside"]
  C <-->|"solute unbinds / binds (inside)"| D["4. Open-in<br/>site empty, faces inside"]
  D <-->|"protein switches shape back"| A
===END_MERMAID_DIAGRAM===
```

The key design rule is **alternating access**: the binding site is open to *one* side at a time, never both. That prevents a leak straight through, because a solute can only cross by riding along inside the protein as it changes shape.

Every arrow works in both directions. Nothing in the cycle is one-way, and that is why the gradient decides.

#### Worked Example: glucose uniporter, with numbers

**Setup.** A glucose carrier (a uniporter). Outside: **5 mM**. Inside: **0.5 mM**, kept low because the cell uses glucose as it arrives (a steady state, ch00).

**Step 1: what does loading look like on each side?**  
Binding depends on collisions, and collision frequency rises with concentration (ch00.it03). The outside-facing site meets glucose ten times as often as the inside-facing site does. So state 1 → 2 happens about ten times more often than state 4 → 3.

**Step 2: does the machine have a built-in direction?**  
No. Each switch (2 ⇄ 3) is reversible with the same barrier height in both directions. The only asymmetry is how often the site gets loaded on each side.

**Step 3: tally the trips.**  
More carriers cross loaded from the outside than from the inside, so the net result is **inward** flux. The carrier does not push. It just takes more of the available rides in the direction where more glucose is waiting.

**Step 4: the ledger.**  
Both sides hold the same molecule, so $\Delta G^{\circ\prime}=0$ for moving glucose across. Only the reaction quotient matters (ch00.it05, spiral link):

$$
\Delta G = RT\ln Q,\qquad Q=\frac{c_{\text{in}}}{c_{\text{out}}}
$$

At 37 °C ($T = 310$ K), $RT = 8.314 \times 310 \approx 2.58$ kJ/mol.

$$
\Delta G = 2.58 \ln\!\left(\frac{0.5}{5}\right) = 2.58 \times (-2.30) \approx -5.9 \text{ kJ/mol}
$$

The sign is negative, so inward movement is spontaneous. This matches the tally in Step 3.

**Step 5: where does it stop?**  
At $c_{\text{in}} = c_{\text{out}}$, $Q = 1 = K$ and $\Delta G = 0$. Loading rates match on both sides, trips continue in both directions, and the net flux is zero. This is dynamic equilibrium (ch00.it05).

> [!question] Faded Example 1  
> Same carrier. Now the cell is loaded: **inside 4 mM, outside 1 mM**. At 310 K, compute $\Delta G$ for moving one mole of glucose **inward**, and state the direction of net flux.
>
> > [!check]- Answer & Why  
> > $Q = 4/1 = 4$, so $\Delta G = 2.58 \ln 4 = 2.58 \times 1.39 \approx +3.6$ kJ/mol. Inward movement is *uphill*, so the net flux is **outward**. The carrier works identically in both directions, so it runs the other way as soon as the gradient reverses.

> [!question] Faded Example 2  
> A toxin jams the carrier in the open-out state. Inside is 0.5 mM and outside is 5 mM, as before. What happens to (a) $\Delta G$ for inward movement and (b) the actual flux?
>
> > [!check]- Answer & Why  
> > (a) $\Delta G$ stays at about −5.9 kJ/mol, because it depends only on the two concentrations. (b) The flux drops to essentially zero, because the route is blocked. This is a concrete case of "the sign of $\Delta G$ sets direction, never speed": inward movement is still favorable but nothing can proceed.

#### Misconception 1: "Channels pump ions"

> [!question] Predict  
> A K⁺ channel opens in a membrane where K⁺ is higher on the *outside* than the inside. (Treat this as a one-solute concentration problem. Charged solutes also respond to voltage, which a later chapter adds.) Which way does net K⁺ flux go, and what does the channel contribute?
>
> > [!check]- Answer & Why  
> > Net flux goes **inward**, toward lower concentration. The channel contributes a *pathway*, not a force. A pump, by contrast, would move K⁺ in a direction the gradient does not favor, and that needs an energy source.

**Refute.** "Pump" suggests the protein is pulling or pushing. A channel has no moving parts that add energy. It is a lined tunnel plus a gate. If the K⁺ gradient is reversed, K⁺ flows the other way through the same pore. The channel cannot choose a direction.

**Repair.** Say "channels *conduct*; gradients *drive*." The channel's job is lowering the cost of crossing, and where the solute goes is set by the concentrations (and, for ions, voltage).

#### Misconception 2: "A facilitated-diffusion transporter can build a gradient"

> [!question] Predict  
> Start with equal glucose (3 mM) on both sides and a working uniporter. Can the uniporter, given enough time, drive the inside to 30 mM?
>
> > [!check]- Answer & Why  
> > No. At equal concentrations $\Delta G = 0$, so there is no net movement at all. Going to 30 mM would require moving glucose uphill, with positive $\Delta G$ for each mole.

**Refute.** Two facts block it:

1. Every step of the four-state cycle is reversible. The carrier loads and unloads on both sides.
2. The carrier is back in its starting state after each cycle. So the only net change in free energy is that of moving the solute, which is negative only when the solute goes downhill.

**Repair.** Carriers and channels **speed equilibration**. They do not move equilibrium. Building a gradient requires **coupling** to a separate energy source, and that is a later topic.

### Contrasting Cases

| Case | Route provided? | Direction set by | Can it build a gradient? |
| --- | --- | --- | --- |
| **K⁺ channel** (gated pore, filter matches dehydrated K⁺) | Yes, a pore | The gradient | No |
| **Aquaporin (water channel)**: pore passes water but not ions | Yes, a pore | Water's own gradient (osmosis, ch03.it02) | No |
| **Glucose uniporter** (four-state carrier) | Yes, a shape-cycling site | The glucose gradient | No |
| **Non-example 1: O₂ crossing the bilayer directly** | No protein; nonpolar gas dissolves in the core | The gradient | No (this is simple diffusion, ch01.it03) |
| **Non-example 2: an ATP-driven pump** | Yes, a protein route | Energy supply, *against* the gradient if needed | **Yes**, because it is coupled to energy (later chapters) |

**What to notice.**

- The first three share the same constraints. The only thing varying is the *route*: a pore for ions or water, a shape-cycling site for sugars.
- Non-example 1 has no protein, so there is nothing to "facilitate."
- Non-example 2 looks like a carrier but is not facilitated diffusion, because the free-energy source is what lets it go uphill.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, list the four states of a uniporter cycle in order and explain in one sentence why the net flux goes from high to low concentration.
>
> > [!check]- Answer & Why  
> > **Open-out → bound-out → bound-in → open-in → (back to open-out).** Every step is reversible, and the outside-facing site is loaded more often on the side with higher concentration, so more solute rides inward than outward when the outside is higher. The machine itself has no preferred direction.

> [!question] 2. Discrimination  
> Classify each as channel, carrier (uniporter), pump, or simple diffusion:  
> (a) A protein with a narrow filter lined with carbonyl oxygens; solute stream passes at about 10⁷ per second.  
> (b) A protein whose binding site faces outside, then shape-switches to face inside; no energy source supplied.  
> (c) A protein that moves a solute from 1 mM to 50 mM using ATP.  
> (d) A small nonpolar molecule dissolving into the lipid core and emerging on the other side.
>
> > [!check]- Answer & Why  
> > (a) Channel: fixed pore, filter, high speed. (b) Carrier: alternating access, one site facing one side at a time. (c) Pump: uphill movement requires coupling to energy. (d) Simple diffusion: no protein involved.

> [!question] 3. Novel transfer  
> A hypothetical carrier moves a sugar X, uncharged. Inside is 2 mM and outside is 8 mM. A mutation lowers the carrier's barrier even further, so each cycle is faster. Predict (a) the direction of net flux, (b) the long-time inside concentration, and (c) whether the mutation changes (b).
>
> > [!check]- Answer & Why  
> > (a) Inward, because outside is higher. (b) Toward **8 mM**, where inside equals outside (if the cell is not consuming X). (c) No. A faster carrier gets to equilibrium sooner but does not change where equilibrium is. Both directions become easier, so the balance point stays at $Q = K = 1$.

> [!question] 4. Spiral link: $Q$, $K$, and $\Delta G$ (ch00.it05)  
> For the sugar X in question 3 at 310 K ($RT \approx 2.58$ kJ/mol), compute $Q$ and $\Delta G$ for *inward* movement at the starting concentrations. Then state $Q$ and $\Delta G$ at equilibrium.
>
> > [!check]- Answer & Why  
> > $Q = c_{\text{in}}/c_{\text{out}} = 2/8 = 0.25$, so $\Delta G = 2.58 \ln 0.25 = 2.58 \times (-1.39) \approx -3.6$ kJ/mol, which is negative, so inward is spontaneous. At equilibrium $Q = K = 1$ and $\Delta G = 0$. $Q < K$ means net change toward products (here, "inside" counts as the product side), exactly the rule from ch00.it05.

> [!question] 5. Selectivity  
> Why does a K⁺ channel exclude Na⁺ even though Na⁺ is the *smaller* ion?
>
> > [!check]- Answer & Why  
> > Selectivity is matching the **dehydrated** ion. The filter's oxygens are spaced to replace water around K⁺. Na⁺ is too small to be reached by those rigidly placed oxygens, so entering would cost water-shell energy without enough payback. Na⁺ stays hydrated and outside the filter.

**Boundary conditions for this unit.** The model above applies to **one uncharged solute** (or to an ion when voltage is ignored). For charged solutes, voltage adds a second driving term, which a later chapter develops. How *fast* flux grows with concentration (for channels versus carriers) is the topic of the next unit, ch03.it04.

### Retention Anchors

**Lean primitives**

- **Channel** = gated pore + selectivity filter. **Carrier (uniporter)** = alternating-access state machine.
- Selectivity = matching the *dehydrated* solute (energy ledger of leaving water and gaining filter partners).
- Carrier cycle: open-out → bound-out → bound-in → open-in → open-out, with every step reversible.

**Causal edges**

- Protein route → lower cost of crossing → faster approach to equilibrium.
- Concentration gradient → more loading on the high side → net flux high → low.
- Equal concentrations → equal loading both sides → dynamic equilibrium ($Q = K$, $\Delta G = 0$).
- Block the route → flux stops, but $\Delta G$ and the direction it would take are unchanged.

**Refuted misconceptions**

- ✗ "Channels pump ions." → Channels conduct; the gradient drives.
- ✗ "A facilitated-diffusion transporter can build a gradient." → It only speeds equilibration. Building a gradient needs energy coupling.
