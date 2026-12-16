## How Enzymes Catalyze: Transition-State Stabilization

### Advance Organizer

**Where this fits.** Earlier chapters built four tools that this unit combines:

- **ch00.it03:** a reaction must climb an activation barrier, and only the fastest molecules in the thermal spread make it over.
- **ch00.it05:** ΔG and the equilibrium constant K decide where a reaction ends up, while Q versus K decides the direction of net change.
- **ch00.it07:** side chains flip between protonated and deprotonated forms around their pKa.
- **ch02.it03:** a protein pocket grabs a ligand through many weak contacts, so a smaller $K_d$ means tighter binding.

**The problem this unit solves.** Many reactions that life depends on are favorable ($\Delta G < 0$) but absurdly slow. Splitting a peptide bond with water at neutral pH, for example, takes on the order of hundreds of years (approximate, from lab measurements on small model peptides). A cell cannot wait centuries, and it cannot use boiling acid. It needs the same reaction, ending in the same place, millions of times faster, in mild conditions. Enzymes do this.

**Terms we will use.**

| Term | Plain meaning |
| --- | --- |
| Catalyst | A substance that speeds a reaction and is not used up by it |
| Enzyme | A catalyst that is (almost always) a protein |
| Substrate | The molecule an enzyme acts on; the reactant |
| Active site | The pocket on the enzyme where the chemistry happens |
| Transition state (TS) | The fleeting, highest-energy arrangement at the top of the barrier, with old bonds partly broken and new ones partly formed. It lasts roughly one bond vibration (about $10^{-13}$ s), so it cannot be bottled. |
| Cofactor | A non-protein helper that the enzyme needs: a metal ion, or an organic helper called a coenzyme |

The next unit turns this picture into a counting machine: how reaction rate depends on how much substrate is present. First we need to know what the enzyme does to the barrier.

---

> [!question] Entry Prediction  
> A reaction A → B has $\Delta G = -20$ kJ/mol, so it is favorable, but its barrier is so high that it takes years. You add an enzyme that lowers the barrier. Commit to answers before reading on:
>
> 1. Does K for A ⇌ B go up, down, or stay the same?
> 2. What happens to the speed of the *reverse* reaction B → A?
> 3. When everything settles, is the final A:B mix different with the enzyme than without it?

> [!check]- Answer & Why
>
> 1. **K stays the same.** K is set by the energy difference between reactant and product (ΔG), and the enzyme does not move either of those energy levels.
> 2. **The reverse reaction speeds up by the same factor as the forward one.** Forward and reverse travel over the same barrier top, so lowering it helps both directions equally.
> 3. **The final mix is identical.** The enzyme only changes how *fast* the system gets there. It never changes *where* it ends up.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the mountain pass

Picture two valleys separated by a ridge. Molecules are hikers. The high valley is the reactant and the low valley is the product. Hikers have no engine. They cross only when random thermal jostling happens to give one enough energy to reach the ridge top.

A road crew cannot change the elevation of either valley floor, because those heights are fixed by the molecules themselves (that is ΔG). But the crew *can* dig a lower pass. Two things follow:

- Hikers cross from the high valley to the low valley faster.
- Hikers in the low valley who wander back also use the lower pass, so the return trip speeds up too.

The pass is the same for both directions. It is the highest point on the easiest route between the valleys, and that is exactly what a transition state is.

#### Representational: the energy diagram

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 330" role="img" style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px">  
<title>Energy diagram: catalyzed versus uncatalyzed barrier (svg_diagram)</title>  
<line x1="60" y1="30" x2="60" y2="285" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="285" x2="620" y2="285" stroke="currentColor" stroke-width="1.5" />  
<text x="20" y="160" transform="rotate(-90 20 160)" text-anchor="middle" fill="currentColor">Free energy</text>  
<text x="340" y="312" text-anchor="middle" fill="currentColor">Reaction progress →</text>  
<path d="M80 200 L160 200 C230 200 230 60 300 60 C370 60 370 240 440 240 L520 240" fill="none" stroke="currentColor" stroke-width="2.5" />  
<path d="M80 200 L160 200 C230 200 230 140 300 140 C370 140 370 240 440 240 L520 240" fill="none" stroke="`#1D9E75`" stroke-width="2.5" stroke-dasharray="7 4" />  
<line x1="100" y1="60" x2="300" y2="60" stroke="currentColor" stroke-width="1" stroke-dasharray="2 4" opacity="0.6" />  
<line x1="130" y1="140" x2="300" y2="140" stroke="currentColor" stroke-width="1" stroke-dasharray="2 4" opacity="0.6" />  
<line x1="160" y1="200" x2="560" y2="200" stroke="currentColor" stroke-width="1" stroke-dasharray="2 4" opacity="0.6" />  
<line x1="520" y1="240" x2="560" y2="240" stroke="currentColor" stroke-width="1" stroke-dasharray="2 4" opacity="0.6" />  
<line x1="100" y1="200" x2="100" y2="62" stroke="currentColor" stroke-width="1.5" marker-end="url(#ah)" />  
<line x1="130" y1="200" x2="130" y2="142" stroke="`#1D9E75`" stroke-width="1.5" marker-end="url(#ah)" />  
<line x1="560" y1="202" x2="560" y2="238" stroke="currentColor" stroke-width="1.5" marker-start="url(#ah)" marker-end="url(#ah)" />  
<text x="92" y="135" text-anchor="end" fill="currentColor">Ea</text>  
<text x="138" y="176" fill="`#1D9E75`">Ea′ (smaller)</text>  
<text x="568" y="224" fill="currentColor">ΔG</text>  
<text x="568" y="240" fill="currentColor">(same)</text>  
<text x="300" y="45" text-anchor="middle" fill="currentColor">Uncatalyzed TS</text>  
<text x="300" y="128" text-anchor="middle" fill="`#1D9E75`">Catalyzed TS</text>  
<text x="120" y="222" text-anchor="middle" fill="currentColor">Reactant</text>  
<text x="480" y="262" text-anchor="middle" fill="currentColor">Product</text>  
<text x="400" y="40" fill="currentColor">solid = uncatalyzed</text>  
<text x="400" y="58" fill="`#1D9E75`">dashed = enzyme-catalyzed</text>  
</svg>

Read the diagram by asking what moved and what did not:

| Feature | Uncatalyzed vs catalyzed | Consequence |
| --- | --- | --- |
| Reactant energy level | Same | Starting point unchanged |
| Product energy level | Same | **ΔG and K unchanged** |
| Peak (transition state) | **Lower** | Barrier $E_a$ shrinks to $E_a'$ |
| Forward rate | Faster | Climb from the left is easier |
| Reverse rate | Faster by the same factor | Climb from the right is easier by the same amount |

#### Abstract: the invariant rule

From ch00.it03, rate depends exponentially on barrier height:

$$
\text{rate} \propto e^{-E_a/RT}
$$

If an enzyme lowers the barrier by $\Delta E_a$, the speedup is the ratio of the two rates:

$$
\text{speedup} = e^{\Delta E_a/RT} \quad\Longleftrightarrow\quad \log_{10}(\text{speedup}) = \frac{\Delta E_a}{RT\ln 10}
$$

At 25 °C, $RT\ln 10 \approx 5.7$ kJ/mol. **Every 5.7 kJ/mol shaved off the barrier buys a factor of 10.** (At 37 °C the figure is about 5.9 kJ/mol.)

This rule assumes the enzyme changes the barrier and not the collision frequency. That is a fair first model, but it is a model.

---

#### Worked Example A: a 40 kJ/mol drop

An enzyme lowers a barrier by 40 kJ/mol at 25 °C (298 K). How much faster is the reaction?

1. **Compute $RT$.** $R = 8.314$ J/(mol·K), so $RT = 8.314 \times 298 = 2478$ J/mol $\approx 2.48$ kJ/mol. This is the typical thermal energy scale per mole, so barriers are best measured against it.
2. **Compare the drop to $RT$.** $40 / 2.48 \approx 16.1$. The barrier fell by about 16 thermal units, and each thermal unit contributes one factor of $e$ in the exponent.
3. **Convert $e^{16.1}$ to a power of ten.** Divide the exponent by $\ln 10 = 2.303$: $16.1/2.303 \approx 7.0$. So the speedup is $10^{7.0}$. (This is the "how many tens" idea from ch00.it01.)
4. **Shortcut check.** $40 / 5.7 \approx 7$ factors of ten. It agrees.

**Result:** about ten million times faster, and not twice or a hundred times. That is why a modest-looking energy change on a diagram is decisive in a cell.

#### Faded Example A

> [!question] Your turn (one step removed)  
> An enzyme lowers a barrier by **17 kJ/mol** at 25 °C. Using $5.7$ kJ/mol per factor of 10, find the speedup. State the step that does the work.

> [!check]- Answer & Why  
> $17 / 5.7 \approx 3.0$, so the speedup is about $10^3$ (a thousandfold). The key step is dividing the barrier drop by $RT\ln 10$, which converts energy into "how many tens." Because the dependence is exponential, a barrier drop of just under three times the 5.7 kJ/mol unit still produces a factor of a thousand.

---

#### Worked Example B: K does not move

An uncatalyzed reaction A ⇌ B has forward rate constant $k_f = 1\times10^{-9}\ \text{s}^{-1}$ and reverse $k_r = 1\times10^{-11}\ \text{s}^{-1}$ (rate constants as in ch00.it05).

1. **Uncatalyzed K.** $K = k_f/k_r = 10^{-9}/10^{-11} = 100$. So $\Delta G°' = -RT\ln K = -2.48 \times 4.605 \approx -11.4$ kJ/mol.
2. **Add an enzyme with a $10^7$ speedup.** Both directions cross the same lowered barrier top, so both constants are multiplied by $10^7$: $k_f' = 10^{-2}\ \text{s}^{-1}$ and $k_r' = 10^{-4}\ \text{s}^{-1}$.
3. **Catalyzed K.** $K' = 10^{-2}/10^{-4} = 100$. It is the same, and $\Delta G°'$ is unchanged.
4. **What did change.** The forward step alone takes about $1/k_f$ to occur: $10^{9}$ s $\approx$ 32 years uncatalyzed, versus $10^{2}$ s $\approx$ 100 seconds with the enzyme.

**Result:** the destination (100 parts B per part A) is identical. Only the travel time dropped from decades to minutes.

#### Faded Example B

> [!question] Your turn  
> A reaction has $K = 50$ without an enzyme. An enzyme speeds the *forward* direction by $10^5$. (a) What is the reverse speedup? (b) What is K with the enzyme? (c) How many kJ/mol did the barrier drop?

> [!check]- Answer & Why  
> (a) $10^5$. One barrier top serves both directions. (b) $K = 50$, because both rate constants were multiplied by the same factor and the ratio cancels it. (c) $5 \times 5.7 \approx 28.5$ kJ/mol, since $10^5$ is five factors of ten.

---

### First-Principles Mechanism & Misconceptions

#### Why does the barrier drop? Binding the peak, not the valley

At the transition state, atoms sit in an awkward, strained, often partly charged arrangement that the substrate never adopts at rest. An enzyme's active site is shaped and charged to fit *that* arrangement. From ch02.it03, a pocket that matches an arrangement in shape, charge, hydrogen-bond pattern, and hydrophobic contact binds it more tightly (smaller $K_d$).

So the bookkeeping is:

- The substrate in the pocket is held with moderate stability.
- Extra contacts, such as hydrogen bonds to a developing negative charge, snap into place **only at the peak**.
- The peak therefore drops in energy by more than the resting state does.

In an idealized picture, if the transition state binds tighter than the substrate by a factor of $10^7$ in $K_d$ terms, the barrier falls by about 40 kJ/mol, which matches the $10^7$ speedup. The "energy" that pays for the lower barrier is the *binding energy of many weak contacts*, not energy the enzyme creates.

> [!question] Predict  
> Suppose an enzyme bound the substrate extremely tightly, but bound the transition state *only equally tightly* (same stabilization). Does it speed up the reaction?

> [!check]- Answer & Why  
> No. The substrate sinks by some amount and the peak sinks by the same amount, so the *gap* between them (the barrier) is unchanged. Speedup comes only from stabilizing the peak **more** than the resting state. This is why active sites are complementary to the transition state, not to the substrate's resting shape.

```mermaid
flowchart TD
  A["Active site shape and charges match the transition state, not the resting substrate"] --> B["Extra weak contacts form only at the barrier peak"]
  B --> C["Transition-state energy drops, so Ea falls"]
  C --> D["Forward rate rises by e^(drop/RT)"]
  C --> E["Reverse rate rises by the same factor"]
  D --> F["System approaches equilibrium faster"]
  E --> F
  G["Reactant and product energies untouched"] --> H["ΔG and K unchanged"]
  H --> I["Final mixture identical, with or without enzyme"]
```

#### Four active-site strategies

Each strategy lowers the transition-state energy in a different physical way. Their relative contributions vary from enzyme to enzyme and are still actively studied.

| Strategy | What it does physically | Why that lowers the barrier | Example |
| --- | --- | --- | --- |
| **Proximity & orientation** | Holds two reactants close, with reactive atoms facing each other | In solution, reactants must collide in a rare alignment, which is an entropy cost (ch00.it06). Binding energy pays that cost *in advance*, so little is left to pay at the peak | Two substrates clamped side by side |
| **Strain / transition-state fit** | Pocket shape forces the substrate toward the strained peak geometry | The substrate is already partway up the barrier when bound | A planar bond forced to bend |
| **Acid-base catalysis** | A side chain donates or accepts a proton at the right moment | It neutralizes charge building up at the peak, or makes a weak attacker stronger. Histidine (pKa near 6–7) can do both at pH 7 | His takes a proton from a bound water |
| **Covalent catalysis** | A side chain attacks the substrate and forms a *temporary* covalent bond, then lets go | It opens an alternative route with two small barriers instead of one big one | Ser–OH or Cys–SH attacking a carbonyl |

A worked sketch combines several of these. In a serine protease (such as chymotrypsin), a serine attacks the peptide's carbonyl carbon (covalent catalysis). A nearby histidine pulls a proton off the serine to help it attack (acid-base catalysis). At the peak, the carbonyl oxygen becomes negatively charged, and a nook lined with N–H groups pointing at that oxygen stabilizes it (transition-state fit). The same enzyme uses all three at once.

---

#### Specificity and cofactors

**Specificity** comes from the same binding-site complementarity as ch02.it03: only substrates whose shape and charge fit the pocket reach the catalytic groups in the right position. Chymotrypsin and trypsin both cut peptide bonds with the same serine-histidine chemistry, but chymotrypsin's pocket is greasy and fits large nonpolar side chains, while trypsin's has a negatively charged Asp at the bottom that attracts positively charged Lys or Arg. The chemistry is shared, and the pocket picks the substrate.

Twenty amino-acid side chains cannot do every job well, so many enzymes recruit **cofactors**:

- **Metal ions** (Zn²⁺, Mg²⁺, Fe) use Coulomb's law. In carbonic anhydrase, Zn²⁺ pulls on a bound water so strongly that water gives up a proton readily (its effective pKa drops), supplying an attacking OH⁻ even at pH 7.
- **Coenzymes** are small organic helpers, often built from vitamins. NAD⁺ (made from the vitamin niacin) carries electrons and is reduced to NADH in redox reactions. Note the nuance: the enzyme is regenerated, but NAD⁺ is chemically converted to NADH and must be turned back by another reaction. Think of it as a second reactant that the cell recycles.

---

#### Misconception 1: "Enzymes make unfavorable reactions go"

> [!question] Predict  
> A reaction A ⇌ B has $\Delta G°' = +15$ kJ/mol. A cell adds an enzyme with a $10^8$-fold speedup. Will B now accumulate and dominate?

> [!check]- Answer & Why (Refute)  
> No. $K = e^{-15/2.48} = e^{-6.05} \approx 0.0024$. At equilibrium there are only about 2 B for every 1000 A, **with or without the enzyme**. The enzyme gets the system to that mixture $10^8$ times faster, and the mixture itself is set by K.

**Repair.** An enzyme speeds *approach* to equilibrium and never moves where equilibrium sits. If a cell needs B, it must change **Q**, not K. If the cell holds $[B]/[A] = 10^{-4}$ (for instance by consuming B quickly), then:

$$
\Delta G = \Delta G°' + RT\ln Q = 15 + 2.48 \times \ln(10^{-4}) = 15 - 22.8 \approx -7.8\ \text{kJ/mol}
$$

Now the reaction runs forward. The *cell's concentrations* did the pulling (Q below K), and the enzyme only made the trip quick. Other strategies for driving unfavorable steps come in later units.

#### Misconception 2: "Enzymes supply energy, or get used up"

> [!question] Predict  
> After an enzyme converts a million substrate molecules, roughly how many enzyme molecules remain, and did the enzyme "add energy"?

> [!check]- Answer & Why (Refute)  
> All of them remain: each is regenerated unchanged. Even when the enzyme forms a temporary covalent bond to the substrate, it finishes the sequence of binding, converting, and releasing the product with its original form restored and ready for the next substrate molecule. And no energy is added: the energy to climb the barrier still comes from random thermal motion (ch00.it03). The enzyme lowers the climb required, so many more molecules in the thermal "tail" qualify.

**Repair.** The catalyst is the *road*, not the *fuel*. The next unit formalizes this bind-convert-release cycle. **Boundary:** proteins do eventually unfold or get degraded and replaced by the cell, but that is aging, not a per-reaction cost of catalysis.

#### Where the model applies and where it breaks

- **Applies:** any reaction with a real barrier, at fixed temperature, where the enzyme stabilizes the peak more than the resting substrate.
- **Breaks (nothing to speed):** a reaction already at equilibrium shows no net change. Exchange is faster in both directions, but the mix stays put.
- **Breaks (not a catalyst):** anything that shifts K or the direction by changing concentrations, or by heating, is not catalysis.
- **Caveat:** the $10^7$ rule treats the barrier as the only thing that changes, while real enzymes also affect collision geometry (the proximity/orientation entry).

---

### Contrasting Cases

Three catalytic cases and one non-example, all asked the same questions:

| Case | Dominant trick | Barrier | ΔG and K | Forward / reverse | Direction |
| --- | --- | --- | --- | --- | --- |
| **Serine protease** splitting a peptide bond | Covalent + acid-base + stabilizing the developing O⁻ | ↓ | Unchanged | Both ↑ equally | Unchanged (set by Q vs K) |
| **Carbonic anhydrase** (CO₂ + H₂O ⇌ HCO₃⁻ + H⁺) | Zn²⁺ makes OH⁻ available at pH 7 | ↓ | Unchanged | Both ↑ equally | Unchanged |
| **Dehydrogenase with NAD⁺** (a redox reaction) | Coenzyme moves electrons; pocket aligns substrate | ↓ | Unchanged | Both ↑ equally | Unchanged |
| **Non-example: heating the flask** | More molecules cross by raw energy | Same | Can *shift* K | Both ↑ (unequally if ΔH ≠ 0) | May change |

**Why the non-example matters:** heating speeds the reaction by giving more molecules enough energy, so it does not lower the barrier, and it can shift K because K depends on temperature. In a cell, heating would also unfold the enzyme (ch02), so heating is a blunt tool and enzymes are a precise one.

**What varies and what stays fixed:** the three catalytic cases differ in *mechanism* (which of the four strategies they rely on) but are identical in their *effect on the diagram* (peak down, valleys unchanged). The mechanism changes between enzymes and the effect does not.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In three sentences or fewer, explain (a) how an enzyme speeds up a reaction, using the words *transition state* and *binding*, and (b) why it cannot change K.

> [!check]- Answer & Why  
> (a) The active site is complementary to the transition state, so extra weak contacts form only at the barrier peak. That lowers the peak's energy relative to the resting substrate, shrinking $E_a$ and raising the rate exponentially. (b) K depends only on the energy difference between reactant and product (ΔG), and the enzyme moves neither level. It lowers one barrier top that both directions share, so both rate constants rise by the same factor and their ratio is unchanged.

> [!question] 2. Discrimination  
> Name the active-site strategy best illustrated by each sketch (proximity/orientation, strain/TS fit, acid-base, or covalent):  
> (a) A Glu side chain hands a proton to an atom that is leaving the substrate.  
> (b) Two substrates are held side by side with their reactive atoms facing each other.  
> (c) A Cys thiol attacks a carbonyl, forming a bond to the substrate that is later cleaved to release product.  
> (d) The pocket is shaped like a bent, flattened version of the substrate, so binding distorts it.

> [!check]- Answer & Why  
> (a) **Acid-base catalysis.** A side chain moves a proton, which neutralizes charge building at the peak. (b) **Proximity/orientation.** The binding energy pre-pays the alignment cost. (c) **Covalent catalysis.** A temporary bond creates a two-small-barrier route, and the final release regenerates the enzyme. (d) **Strain / TS fit.** Binding pushes the substrate partway toward the peak geometry.

> [!question] 3. Novel transfer  
> At 25 °C, an enzyme lowers the barrier for A ⇌ B by **34.2 kJ/mol**. The reaction has $\Delta G°' = +5.7$ kJ/mol. (a) What is the speedup in each direction? (b) What is K, with and without the enzyme? (c) The uncatalyzed forward step takes about 1 year ($3\times10^7$ s). How long with the enzyme? (d) A cell holds $[B]/[A] = 0.01$. Which way does the net reaction go, and what is ΔG? Does the enzyme decide that direction?

> [!check]- Answer & Why  
> (a) $34.2/5.7 = 6.0$, so $10^6$ in both directions. (b) $\log_{10}K = -\Delta G°'/5.7 = -1$, so $K = 0.1$, with or without the enzyme. (c) $3\times10^7 / 10^6 = 30$ s. (d) $Q = 0.01 < K = 0.1$, so net change goes **forward** (A → B). $\Delta G = 5.7 + 5.7\log_{10}(0.01) = 5.7 - 11.4 = -5.7$ kJ/mol. The *direction* comes from Q versus K, which the cell's concentrations set. The enzyme only decides how quickly the system moves in that direction.

> [!question] 4. Spiral link (ch00.it01: orders of magnitude)  
> One enzyme (orotidine monophosphate decarboxylase) is reported to speed its reaction by about $10^{17}$. Its uncatalyzed half-life is reported as about 78 million years ($\approx 2.5\times10^{15}$ s). (a) What barrier drop does this imply at 25 °C? (b) What would the half-life be with the enzyme? (c) Compared with the $10^7$ enzyme, is $10^{17}$ "about twice as good"?

> [!check]- Answer & Why  
> (a) 17 factors of ten $\times\ 5.7 \approx 97$ kJ/mol. (b) $2.5\times10^{15}/10^{17} \approx 0.025$ s, tens of milliseconds, so 78 million years becomes a blink. (c) No. On a log scale, equal steps are equal *ratios*. $10^{17}$ is $10^{10}$ (ten billion) times bigger than $10^7$, and the extra 10 orders of magnitude cost only about 57 kJ/mol of additional barrier reduction.

---

### Retention Anchors

**Primitives**

- Barrier ($E_a$): the energy gap from reactant up to the transition state. ΔG: the gap from reactant to product.
- Transition state: the fleeting peak arrangement that the active site is built to bind.
- Speedup $= e^{\Delta E_a/RT}$; at 25 °C, **5.7 kJ/mol of barrier drop ≈ ×10**. 40 kJ/mol ≈ $10^7$.

**Causal edges**

- Active site fits the TS → extra contacts at the peak only → peak energy drops → both directions speed up equally → equilibrium is reached sooner.
- Reactant and product levels untouched → ΔG and K unchanged → final mixture unchanged.
- Direction is set by Q versus K (the cell's concentrations), never by the enzyme.
- Four strategies: proximity/orientation, strain/TS fit, acid-base, covalent. Cofactors (metal ions, coenzymes such as NAD⁺) add chemistry that side chains lack.
- Specificity = pocket complementarity: the same chemistry with a different pocket gives a different substrate (trypsin vs chymotrypsin).

**Refuted misconceptions**

- ✗ "Enzymes make unfavorable reactions go." ✓ They change speed only. K is set by ΔG, and a cell uses low Q to drive such steps.
- ✗ "Enzymes supply energy or get used up." ✓ Thermal motion supplies the climb. The enzyme is a lowered pass and is regenerated each cycle.
