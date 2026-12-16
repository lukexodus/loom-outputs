## Selective Permeability: What Crosses a Bilayer Unaided

### Advance Organizer

**Where this fits.** Chapter 1 builds the phospholipid bilayer. Before asking how cells use membranes to keep things in or out, we need a baseline: with nothing helping, what passes through a bare bilayer, and how fast?

**Terms you need.**

- A **solute** is anything dissolved in water.
- **Permeability** is how readily a solute crosses a membrane. Higher means faster crossing for the same push.
- **Unaided** means no helper molecules built into the membrane. Those helpers come in later units. This unit explains the bare sheet.

**Three one-line refreshers.**

- *Bilayer (ch01.it02):* two layers of phospholipids with their charged heads facing water and their oily hydrocarbon tails facing each other. The tails form a fluid, oil-like **core** roughly 3–4 nm thick.
- *Logs (ch00.it01):* equal steps on a log scale mean equal *ratios*, so a gap of 10 orders of magnitude means a factor of $10^{10}$.
- *Intermolecular forces (Chemistry 01):* water holds solutes by hydrogen bonds and ion-dipole attraction. Hydrocarbon tails offer only weak London dispersion.

**The problem this solves.** Without a causal rule you would have to memorize which molecules leak through membranes. This unit gives you one rule that predicts the ranking from a solute's polarity, charge, and size.

**Defaults assumed:** 37 °C, a plain phospholipid bilayer, and no voltage across it.

---

### Entry Prediction

> [!question] Entry Prediction  
> Commit to a ranking before reading on. Order these six solutes from **fastest** to **slowest** unaided crossing of a bilayer: O₂, CO₂, ethanol, water, glucose, Na⁺. Then write one sentence on what you used to decide: size, polarity, charge, or something else.

> [!check]- Answer & Why  
> Approximate ranking: **O₂ ≈ CO₂ > ethanol > water ≫ glucose ≫ Na⁺**. The top two are close to a tie. The span from top to bottom is more than 12 orders of magnitude.
>
> The ranking is **not** by size. Na⁺ is the smallest particle on the list but ranks last, and glucose, the largest, ranks above it. What matters is how much each solute loses by leaving water for an oil-like layer. O₂ loses almost nothing, glucose loses many hydrogen bonds, and Na⁺ loses its whole water shell and its charge's comfortable surroundings. If you ranked Na⁺ high because it is tiny, the repair is coming in the misconceptions section.

---

### Intuition to Formalism (Concreteness Fading)

#### 1. Concrete: a jar of oil and water

Fill a jar with water and a layer of cooking oil. Add table salt, sugar, and a pinch of orange oil-soluble pigment (beta-carotene). Shake it and let it settle. From kitchen experience you can predict the result. The salt and sugar stay in the water. The pigment moves into the oil.

The bilayer's tail core is a very thin film of this kind of oil, sandwiched between two water layers. For a solute to get across, it must **leave water, dissolve in the oily core, travel through it, and re-enter water on the far side**. A solute that refuses to dissolve in oil has a hard time crossing. One that dissolves readily crosses easily. This is the **solubility-diffusion picture**. "Diffusion" here just means the solute moving through the core by ordinary thermal jostling. It adds nothing exotic.

#### 2. Representational: the trip, the energy profile, the ledger

```mermaid
flowchart LR
  A["1. In water: solute held by hydrogen bonds or ion-dipole attraction"] --> B["2. Enter core: shed water partners, pay an energy cost"]
  B --> C["3. Cross core: wander among tails, only dispersion forces to hold on to"]
  C --> D["4. Exit core: re-form water contacts, regain the energy"]
```

The cost is paid at stage 2 and refunded at stage 4. At the midpoint, in the middle of the core, the solute sits at the top of an energy hill. How tall that hill is decides how often a solute makes it over.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 330" role="img" aria-labelledby="t1 d1" font-family="sans-serif" font-size="13" fill="currentColor">  
<title id="t1">(svg_diagram) Schematic free-energy profile of four solutes crossing a bilayer</title>  
<desc id="d1">Free energy of a solute versus position across the bilayer. Sodium ion has the tallest plateau in the tail core, glucose a middle one, ethanol a small one, and oxygen slightly below the water baseline.</desc>  
<rect x="170" y="30" width="60" height="230" opacity="0.08" />  
<rect x="230" y="30" width="220" height="230" opacity="0.16" />  
<rect x="450" y="30" width="60" height="230" opacity="0.08" />  
<line x1="60" y1="30" x2="60" y2="260" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="240" x2="620" y2="240" stroke="currentColor" stroke-width="1" stroke-dasharray="1 5" opacity="0.7" />  
<text x="66" y="232" font-size="11">in water = 0</text>  
<path d="M60,240 L150,240 C185,240 195,52 240,50 L440,50 C485,52 495,240 530,240 L620,240" fill="none" stroke="currentColor" stroke-width="3" />  
<path d="M60,240 L150,240 C185,240 195,132 240,130 L440,130 C485,132 495,240 530,240 L620,240" fill="none" stroke="currentColor" stroke-width="2.5" stroke-dasharray="8 4" />  
<path d="M60,240 L150,240 C185,240 195,202 240,200 L440,200 C485,202 495,240 530,240 L620,240" fill="none" stroke="currentColor" stroke-width="2.5" stroke-dasharray="2 4" />  
<path d="M60,240 L150,240 C185,240 195,250 240,252 L440,252 C485,250 495,240 530,240 L620,240" fill="none" stroke="currentColor" stroke-width="2.5" stroke-dasharray="10 3 2 3" />  
<text x="340" y="42" text-anchor="middle">Na⁺ (very tall hill)</text>  
<text x="340" y="122" text-anchor="middle">glucose</text>  
<text x="340" y="192" text-anchor="middle">ethanol</text>  
<text x="340" y="274" text-anchor="middle">O₂ (core slightly favorable)</text>  
<text x="115" y="296" text-anchor="middle" font-size="12">water</text>  
<text x="200" y="296" text-anchor="middle" font-size="12">heads</text>  
<text x="340" y="296" text-anchor="middle" font-size="12">hydrocarbon tail core</text>  
<text x="480" y="296" text-anchor="middle" font-size="12">heads</text>  
<text x="570" y="296" text-anchor="middle" font-size="12">water</text>  
<text x="340" y="320" text-anchor="middle" font-size="12">position across the bilayer →</text>  
<text transform="translate(24,150) rotate(-90)" text-anchor="middle" font-size="12">free energy of solute (up = less favorable)</text>  
</svg>

*Schematic only: the shapes are illustrative, not measured.*

The ledger below gives the reasoning behind each plateau height.

| Solute | What water gives it | What the oily core offers | Result |
| --- | --- | --- | --- |
| O₂ | Nothing special (no hydrogen bonds, no charge) | Dispersion contacts, which it can form anywhere | Little or no cost |
| Ethanol | One –OH that hydrogen-bonds to water | Dispersion for the ethyl group, nothing for the –OH | Small cost |
| Glucose | Five –OH groups plus a ring O, all hydrogen-bonding | Dispersion only | Large cost |
| Na⁺ | A shell of water molecules held by ion-dipole attraction | Nothing to hold a charge | Enormous cost |

---

#### 3. Abstract: the rule and its dial

**Rule.** The energy cost of moving a solute from water into the oily core, call it $\Delta G_{\text{in}}$, sets how much of the solute the core can hold. At equilibrium, the ratio of solute in oil to solute in water is

$$
K_{\text{oil/water}} = e^{-\Delta G_{\text{in}}/RT}.
$$

This is the plug-in relation $\Delta G^{\circ\prime} = -RT\ln K$ from ch00.it05, applied to "water → oil." At 37 °C, $RT \approx 2.58$ kJ/mol. A tenfold change in $K$ corresponds to $RT \ln 10 \approx 5.9$ kJ/mol, so:

> **Every extra ~6 kJ/mol of cost means ~10× less solute in the core, and so ~10× lower permeability.**

**Two dials.**

1. **Polarity and charge (the big dial).** Each hydrogen bond or charge that must be abandoned adds cost.
2. **Size (a modifier).** Within a similar polarity class, bulkier solutes squeeze through packed tails more slowly.

---

#### Worked Example: why is glucose far less permeable than ethanol?

The cost numbers below are **illustrative round numbers** chosen to show the arithmetic, not measurements.

1. **Inventory the water contacts.** Ethanol has one –OH. Glucose has five –OH groups plus a ring oxygen, and each can hydrogen-bond to water.
2. **Ask what the core offers in return.** The core has no hydrogen-bond partners, only London dispersion. So every hydrogen bond given up is a pure loss.
3. **Assign a cost.** Take about 12 kJ/mol for ethanol (the –OH is partly compensated because its ethyl group likes oil). Take about 36 kJ/mol for glucose (five –OH groups, almost no compensation).
4. **Convert cost to tenfolds.** Ethanol: $12/6 = 2$ tenfolds, so the core holds ~$10^{-2}$ of the water level. Glucose: $36/6 = 6$ tenfolds, so ~$10^{-6}$.
5. **Compare.** The polarity dial alone predicts glucose about $10^{4}$ times lower. Measured values differ by roughly $10^{6}$, and the extra two orders come from the size dial. The model gets the *direction* and most of the *magnitude* right with one idea.

---

#### Faded Example: where does CO₂ land?

> [!question] Faded Example 1: CO₂  
> **Step 1 (given):** CO₂ is linear, O=C=O. Each C=O bond is polar, but the two bond dipoles point in opposite directions.  
> **Step 2 (yours):** Is the whole molecule polar or nonpolar, and which Chemistry 01 idea tells you?  
> **Step 3 (yours):** Does CO₂ have hydrogen-bond donors to lose when leaving water? Estimate its $\Delta G_{\text{in}}$ as small, medium, or large.  
> **Step 4 (yours):** Place it in the ranking relative to O₂ and ethanol.

> [!check]- Answer & Why  
> **Step 2:** Nonpolar as a molecule. Molecular geometry decides it: the opposing dipoles cancel, so bond polarity does not become molecular polarity.  
> **Step 3:** No hydrogen-bond donors, so there is almost no water contact to lose. $\Delta G_{\text{in}}$ is small, near zero.  
> **Step 4:** Near O₂ at the top, well above ethanol and water. It is a slight shade behind O₂ because its polar bonds still interact a little with water. Measured values for both gases are hard to pin down because they are so high.

---

#### Faded Example 2: Na⁺ with fewer hints

> [!question] Faded Example 2: Na⁺  
> Na⁺ in water carries a shell of roughly four to six water molecules held by ion-dipole attraction. (a) Why can't the ion simply carry its shell into the core? (b) By Coulomb's law, what does a charge feel in a medium with no polar groups to turn toward it? (c) Using ~6 kJ/mol per tenfold, roughly how many orders of magnitude below water does an illustrative cost of 60 kJ/mol put it?

> [!check]- Answer & Why  
> **(a)** The shell is made of polar water molecules, and the tail core has nothing that can stabilize them. Bringing a shell in is just moving the same problem inside.  
> **(b)** The charge's field is unscreened: oil has no polar groups to orient around it, so the full Coulomb attraction to nearby water (and the lost stabilization) is paid as energy.  
> **(c)** $60/6 = 10$ orders of magnitude. [Inference] Real ions probably cross by catching transient water-filled defects in the packed tails, which lowers the effective cost compared with a bare ion dissolving in bulk oil. Either way, the measured permeability is tiny, roughly $10^{-12}$ to $10^{-14}$ cm/s.

---

### First-Principles Mechanism & Misconceptions

**Why leaving water costs energy.** In water, a polar solute is stabilized by hydrogen bonds or ion-dipole attraction. In the core, the only forces on offer are London dispersion, which every molecule can form but which are weak. So a solute that depended on water contacts for stability loses that stability. Nonpolar solutes like O₂ lose nothing, and the hydrophobic effect (nonpolar surfaces force nearby water into ordered cages) actually pushes them toward oil slightly, which is why the O₂ curve dips below the water baseline.

**Why the cost shows up as a rate.** Rate depends exponentially on barrier height, so modest extra cost means many times fewer molecules at the top of the hill. Permeability behaves like a rate constant, and its spread across solutes is huge.

**Speed is not direction.** Permeability tells you how *fast* a solute approaches equilibrium. Direction is set by the sign of $\Delta G$ from $\Delta G = \Delta G^{\circ\prime} + RT\ln Q$. The same bilayer can have a spontaneous direction for glucose and still let almost none through. Keep these separate.

**Boundary conditions (when the model stops working).**

- **Transport proteins** (taught later) add extra pathways that bypass the ranking. Anything that crosses by one of them is outside this unit.
- **Fluidity** shifts the numbers: warmer, shorter-chain, or less saturated tails give faster crossing for every solute, but the ranking stays.
- **Very large solutes** become impermeable regardless of polarity because they cannot wedge through the tails.
- **Protons (H⁺)** often leak faster than their charge predicts, probably through short chains of water molecules inside the bilayer. [Inference] This is a known complication outside our model.

---

#### Misconception 1: "Smaller always means more permeable"

> [!question] Predict  
> Na⁺ has a radius of about 0.1 nm. Glucose is several times larger. By size alone, which should cross faster? Which does cross faster in measurements?

> [!check]- Refute & Repair  
> **Refute.** Size alone predicts Na⁺ wins. Measured permeabilities show glucose is faster by roughly $10^{5}$ (about $10^{-7}$ versus $10^{-12}$ cm/s). Size cannot be the main dial.  
> **Repair.** What controls crossing is what the solute must *give up*. Na⁺ must shed its water shell and strand a charge in a medium that cannot stabilize it. Glucose loses hydrogen bonds, which is costly but far less so. Size is a modifier within a polarity class, not a replacement for polarity.

#### Misconception 2: "A bilayer is a sieve with fixed-size pores"

> [!question] Predict  
> If the bilayer were a sieve with a hard size cutoff, which should cross faster, water (very small) or ethanol (a bit bigger)? And what do measurements show about O₂ and water, which are about the same size?

> [!check]- Refute & Repair  
> **Refute.** A sieve says water should beat ethanol, and that O₂ and water should be about equal. Measurements show the reverse: ethanol is roughly ten times faster than water, and O₂ is a hundredfold or more faster than water despite near-equal size. A sieve has no way to give either result.  
> **Repair.** The bilayer is a *continuous* oily barrier, not a sheet with holes. Solutes do not pass through gaps. They dissolve in the oil, cross it, and dissolve back out. What they carry is a solubility, and solubility depends on polarity and charge, not just on geometry.

---

### Contrasting Cases

All values are approximate for plain phospholipid bilayers. Different lipid mixes, temperatures, and methods shift them by 10–100×. The ordering and the total span are the robust facts.

| Solute | What it loses leaving water | Size | Tier | Approx. permeability $P$ (cm/s) |
| --- | --- | --- | --- | --- |
| O₂ | Nothing | Small | Nonpolar gas | $\gtrsim 10^{0}$ |
| CO₂ | Nothing (polar bonds cancel by geometry) | Small | Nonpolar gas | $\sim 10^{-1}$ to $10^{0}$ |
| Ethanol | One hydrogen bond (offset by the ethyl group) | Small | Small uncharged polar | $\sim 10^{-2}$ to $10^{-1}$ |
| Water | Two –OH-type hydrogen bonds | Very small | Small uncharged polar | $\sim 10^{-3}$ to $10^{-2}$ |
| Glucose | Five –OH hydrogen bonds | Large | Large polar | $\sim 10^{-8}$ to $10^{-7}$ |
| Na⁺ | Water shell plus charge | Tiny | Ion | $\sim 10^{-14}$ to $10^{-12}$ |

**Non-examples (the ranking does not apply):**

| Case | Why it fails the rule |
| --- | --- |
| Glucose crossing through a transport protein | Not unaided. A helper provides a path that bypasses the oily core. |
| A paper filter holding back particles by size | A sieve, which the bilayer is not. A filter has fixed holes. A bilayer has none. |

From top to bottom the table spans $10^{0}$ to $10^{-13}$, about **13 orders of magnitude**. That span underlies the final concept: barely permeable is not impermeable. The exit check puts time scales on it.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Describe the four stages of an unaided crossing in the solubility-diffusion picture. Which stage pays the cost, and what two features of a solute set the size of that cost?

> [!check]- Answer & Why  
> (1) The solute sits in water, held by hydrogen bonds or ion-dipole attraction. (2) It enters the core, shedding those water partners, and **this is where the cost is paid**. (3) It crosses the core, held only by weak dispersion forces. (4) It exits and re-forms water contacts, regaining the energy. The cost depends mainly on **polarity and charge** (how many water contacts are lost) and secondarily on **size** (how hard it is to squeeze through packed tails).

> [!question] 2. Discrimination  
> Experiments show permeability rising in the order methanol < ethanol < propanol < butanol, even though the molecules get bigger. Does this support the sieve picture or the solubility picture? Explain using what changes along the series.

> [!check]- Answer & Why  
> It supports the **solubility picture**. A sieve would make bigger molecules slower. But each added carbon in the series makes the molecule more oil-like (more dispersion contact) while its single –OH stays the same. The energy cost of entering the core drops, so permeability climbs. Polarity beats size here.

> [!question] 3. Novel transfer  
> Ammonia (NH₃) and ammonium (NH₄⁺) are nearly the same size. The pKa of NH₄⁺ is about 9.25. At pH 7.25: (a) what fraction of the total is NH₃, using $\text{pH} = \text{pKa} + \log([\text{base}]/[\text{acid}])$? (b) Which form carries nearly all the unaided crossing, and why?

> [!check]- Answer & Why  
> **(a)** $7.25 = 9.25 + \log([\text{NH}_3]/[\text{NH}_4^+])$, so $\log(\text{ratio}) = -2$ and the ratio is $10^{-2}$. NH₃ is about 1% of the total.  
> **(b)** NH₃, even though it is only ~1%. It is uncharged and small, so its crossing cost is modest. NH₄⁺ is charged, holds a water shell, and sits in the ion tier, many orders of magnitude lower. The 100-fold scarcity of NH₃ is easily outweighed by its permeability advantage. Charge state, set by pH and pKa, changes which species crosses.

> [!question] 4. Spiral link (direction, speed, and "barely permeable")  
> A sealed bilayer bubble (a vesicle) has 10 mM glucose on one side and 1 mM on the other, with no voltage. (a) Compute $\Delta G$ for moving glucose from the 10 mM side to the 1 mM side at 37 °C. (b) Suppose water equilibrates across a small vesicle in about 0.01 s (an illustrative round number). Using the permeabilities above, roughly how long would Na⁺ take to equilibrate at the same size and push, taking $P_{\text{water}} \approx 10^{-3}$ and $P_{\text{Na}^+} \approx 10^{-12}$ cm/s? (c) Is Na⁺ impermeable?

> [!check]- Answer & Why  
> **(a)** $Q = 1/10$ and $K = 1$ (no voltage, so nothing distinguishes the sides), so $\Delta G = RT\ln Q = 2.58 \times \ln(0.1) \approx -5.9$ kJ/mol. Negative, so net movement from the 10 mM side to the 1 mM side is spontaneous. This sets direction only, not speed.  
> **(b)** Permeability acts like a rate constant, so with the same size and push, time scales inversely with it. Ratio: $10^{-3}/10^{-12} = 10^{9}$. Time $\approx 0.01 \text{ s} \times 10^{9} = 10^{7}$ s, about 116 days. Bigger vesicles take proportionally longer.  
> **(c)** No. It is *extremely slow*, not zero. On a cell's timescale of seconds to hours this is effectively blocked, which is what makes membranes useful as barriers. But "barely permeable" and "impermeable" differ by an exponent that can matter over long times.

---

### Retention Anchors

**Primitives.**

- **Solubility-diffusion:** crossing = leave water, dissolve in the oily core, cross it, re-enter water.
- **$\Delta G_{\text{in}}$** is the energy cost of entering the core. About **6 kJ/mol per tenfold** change in permeability at 37 °C.
- **Ranking:** nonpolar gases (O₂, CO₂) > small uncharged polar (ethanol, water) > large polar (glucose) ≫ ions (Na⁺).
- **Span:** about 13 orders of magnitude across the six solutes.

**Causal edges.**

- More hydrogen bonds or charge to abandon → higher $\Delta G_{\text{in}}$ → exponentially lower permeability.
- Longer hydrocarbon portion on a polar solute → more oil-like → higher permeability.
- Charge in a medium with no polar groups → unscreened Coulomb cost → ions blocked.
- Permeability sets *speed* (rate-constant-like). $\Delta G$ from $Q$ versus $K$ sets *direction*.
- Boundary: transport proteins add pathways that bypass this ranking.

**Refuted misconceptions.**

- ❌ "Smaller means more permeable." Polarity and charge are the main dial. Na⁺ is tiny but blocked because it must shed its water shell.
- ❌ "A bilayer is a sieve with fixed pores." It is a continuous oily barrier, and solutes must *dissolve* in it.
- ❌ "Barely permeable means impermeable." A tiny permeability still gives a finite crossing time, which can be minutes or months depending on the solute.
