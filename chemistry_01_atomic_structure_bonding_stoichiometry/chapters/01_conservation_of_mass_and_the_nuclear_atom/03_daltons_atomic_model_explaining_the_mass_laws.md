## Dalton's Atomic Model: Explaining the Mass Laws

### Advance Organizer

You already know two patterns from measurement:

- **Closed-system mass ledger:** if nothing enters or leaves a container, its total mass stays the same, even while new substances form.
- **Fixed mass ratios (refresher):** a given compound always holds its elements in the same mass ratio, and two different compounds of the same two elements differ by small whole-number steps.

These patterns are **laws**: they say *what* happens, not *why*. This unit supplies the why with a **model**, a simplified picture that explains observations. John Dalton, an English scientist, published this one in the early 1800s.

```mermaid
flowchart LR
  A["Measured patterns: mass laws"] --> B["This unit: atom pictures that explain them"]
  B --> C["Next unit: written shorthand for the pictures"]
  C --> D["Later: predicting shapes, forces and reaction yields"]
```

> [!question] Entry Prediction  
> In a sealed, strong container, 4 g of hydrogen gas reacts completely with 32 g of oxygen gas and forms water. Write down your answers before reading on.
>
> 1. What mass of water forms?
> 2. If you could see the tiniest particles, which would you see?
>    - **A.** Hydrogen and oxygen have melted together into a new, smooth kind of stuff.
>    - **B.** The same particles as before, now grouped differently.
>    - **C.** Some hydrogen particles have turned into oxygen particles.

> [!check]- Answer & Why  
> **36 g** of water, and **B**.  
> The container is sealed, so the 4 g + 32 g is all still inside. In Dalton's model, the particles only change partners. Choice A is the "blending" idea and choice C is the "transforming" idea. Both are tested below.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete picture

An **atom** is a tiny particle, the building block of an element in this model. A **cluster** is a group of atoms joined together. A **particle diagram** draws atoms as balls so that you can follow them.

Experiments show that hydrogen gas and oxygen gas each travel as joined *pairs* of atoms, and that each water cluster holds two hydrogen atoms and one oxygen atom. Take these as given facts. (Dalton himself did not have them right.)

The numbers on the balls are bookkeeping tags that let you trace each atom. Real atoms carry no tags.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 270" width="100%" role="img" aria-label="Particle diagram of hydrogen and oxygen regrouping into water">  
<title>Water formation particle diagram (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="270" fill="`#ffffff`" />  
<text x="320" y="20" font-size="14" font-weight="bold" text-anchor="middle" fill="`#111111`">Same six atoms, new grouping (svg_diagram)</text>  
<text x="145" y="48" font-size="13" text-anchor="middle" fill="`#111111`">Before: 2 hydrogen pairs, 1 oxygen pair</text>  
<text x="505" y="48" font-size="13" text-anchor="middle" fill="`#111111`">After: 2 water clusters</text>  
<g stroke="`#111111`" stroke-width="2" fill="`#ffffff`">  
<circle cx="70" cy="90" r="15" /><circle cx="98" cy="90" r="15" />  
<circle cx="70" cy="160" r="15" /><circle cx="98" cy="160" r="15" />  
<circle cx="428" cy="112" r="15" /><circle cx="492" cy="112" r="15" />  
<circle cx="518" cy="173" r="15" /><circle cx="582" cy="173" r="15" />  
</g>  
<g stroke="`#111111`" stroke-width="2" fill="`#b03a2e`">  
<circle cx="180" cy="125" r="24" /><circle cx="224" cy="125" r="24" />  
<circle cx="460" cy="92" r="24" /><circle cx="550" cy="153" r="24" />  
</g>  
<g font-size="13" text-anchor="middle" fill="`#111111`">  
<text x="70" y="95">1</text><text x="98" y="95">2</text><text x="70" y="165">3</text><text x="98" y="165">4</text>  
<text x="428" y="117">1</text><text x="492" y="117">2</text><text x="518" y="178">3</text><text x="582" y="178">4</text>  
</g>  
<g font-size="14" text-anchor="middle" fill="`#ffffff`">  
<text x="180" y="130">5</text><text x="224" y="130">6</text><text x="460" y="97">5</text><text x="550" y="158">6</text>  
</g>  
<line x1="290" y1="125" x2="345" y2="125" stroke="`#111111`" stroke-width="3" />  
<polygon points="345,117 362,125 345,133" fill="`#111111`" />  
<text x="323" y="112" font-size="12" text-anchor="middle" fill="`#111111`">spark</text>  
<text x="145" y="215" font-size="13" text-anchor="middle" fill="`#111111`">Mass: 4 + 32 = 36 units</text>  
<text x="505" y="215" font-size="13" text-anchor="middle" fill="`#111111`">Mass: 18 + 18 = 36 units</text>  
<circle cx="150" cy="247" r="9" fill="`#ffffff`" stroke="`#111111`" stroke-width="2" />  
<text x="166" y="252" font-size="12" fill="`#111111`">hydrogen atom: 1 unit</text>  
<circle cx="370" cy="247" r="13" fill="`#b03a2e`" stroke="`#111111`" stroke-width="2" />  
<text x="390" y="252" font-size="12" fill="`#111111`">oxygen atom: 16 units</text>  
</svg>

Here one **unit** means the mass of one hydrogen atom. An oxygen atom has about 16 times that mass.

Trace the tags: balls 1 to 6 all appear on both sides. None is new, none is missing, and none changed kind.

#### Step 2: Why the mass ratio is fixed

Every water cluster has the same contents, so for any number $N$ of clusters:

$$
\frac{\text{hydrogen mass}}{\text{oxygen mass}} = \frac{N \times 2 \times 1}{N \times 1 \times 16} = \frac{1}{8}
$$

$N$ cancels. A raindrop and a lake therefore have the same ratio, **1 g of hydrogen to 8 g of oxygen**.

#### Step 3: The abstract rules

| Dalton's statement | In plain words |
| --- | --- |
| 1. Elements are made of atoms | Matter comes in tiny pieces |
| 2. Atoms of one element are identical; different elements have different atoms | Each element has its own ball, with its own mass |
| 3. Compounds join atoms in fixed, small whole-number ratios | Every compound has a set recipe |
| 4. Chemical change rearranges atoms | No atom is created, destroyed or turned into another element |

```mermaid
flowchart TD
  R["Atoms only regroup"] --> M["Total mass is conserved"]
  K["Each atom keeps its mass"] --> M
  K --> D["A compound has a fixed mass ratio"]
  W["Fixed whole-number recipe"] --> D
  W --> P["Two compounds differ by whole-number steps"]
  K --> P
```

#### Step 4: Worked example, building a balanced picture

**Problem:** Nitrogen pairs and hydrogen pairs form ammonia. Each ammonia cluster holds 1 nitrogen atom and 3 hydrogen atoms. Draw a before and after with nothing left over, then find the hydrogen and ammonia masses for 7.0 g of nitrogen. A nitrogen atom is about 14 units.

Key: ■ nitrogen atom, ● hydrogen atom, [ ] joined cluster.

1. **Start with what comes in whole.** Nitrogen arrives as `[■■]`. *Why:* you cannot start with half a pair in the before picture.
2. **Build the product.** Two nitrogen atoms make two ammonia clusters. *Why:* each cluster takes exactly one.
3. **Supply the hydrogen.** Two clusters need 2 × 3 = 6 hydrogen atoms, which is three pairs. *Why:* add whole starting clusters and never change the product's recipe, because a different recipe is a different substance.
4. **Draw it.**

```plaintext
Before:  [■■]   [●●] [●●] [●●]
After:   [■●●●]   [■●●●]
```

5. **Check.** There are 2 ■ and 6 ● on both sides.
6. **Weigh the picture.** Nitrogen is 2 × 14 = 28 units and hydrogen is 6 × 1 = 6 units. Ammonia is 2 × 17 = 34 units. Indeed, 28 + 6 = 34.
7. **Scale to grams.** A real sample is a huge number of copies of this picture, so the ratio 28 : 6 : 34 holds in grams too.

$$
\text{scale factor} = \frac{7.0\ \text{g}}{28\ \text{g}} = 0.25
$$

$$
\text{hydrogen} = 6\ \text{g} \times 0.25 = 1.5\ \text{g} \qquad \text{ammonia} = 34\ \text{g} \times 0.25 = 8.5\ \text{g}
$$

Ledger check: 7.0 g + 1.5 g = 8.5 g.

#### Step 5: Faded example, your turn for the second half

Methane burns in oxygen to give carbon dioxide and water. The recipes are: methane, 1 carbon and 4 hydrogen; carbon dioxide, 1 carbon and 2 oxygen; water, 2 hydrogen and 1 oxygen. A carbon atom is about 12 units.

Key: ◆ carbon, ● hydrogen, ○ oxygen. You are given the start: `[◆●●●●]` plus some number of `[○○]`.

> [!question] Faded Step A  
> The one carbon atom goes into one carbon dioxide cluster. How many water clusters can you build, and how many oxygen pairs must be in the before picture? Draw both sides.

> [!check]- Answer & Why
>
> 
>
```plaintext
Before:  [◆●●●●]  [○○] [○○]
After:   [○◆○]    [●○●] [●○●]
```
>
> Four hydrogen atoms make **two** water clusters. The products then need 2 + 2 = 4 oxygen atoms, which is **two** pairs. You work out the products first because they tell you how much oxygen is required. All 1 ◆, 4 ● and 4 ○ appear on both sides.

> [!question] Faded Step B  
> For 4.0 g of methane, find the masses of oxygen used, carbon dioxide formed and water formed. Check the ledger.

> [!check]- Answer & Why  
> Picture masses in units: methane 16, oxygen 64, carbon dioxide 44, water 36 (two clusters of 18).  
> Scale factor: 4.0 g ÷ 16 g = 0.25.  
> Oxygen = **16 g**, carbon dioxide = **11 g**, water = **9.0 g**.  
> Ledger: 4.0 + 16 = 20 g before, and 11 + 9.0 = 20 g after. The match follows from every atom in the picture appearing on both sides.

### First-Principles Mechanism & Misconceptions

#### The causal chain

A balance adds up the masses of everything on it. If a reaction only regroups atoms, and each atom keeps its mass, then the balance is adding the same numbers in a different order. The total cannot change.

A compound's ratio is fixed because its recipe is fixed. Atoms come in whole pieces, so a recipe can hold 1 or 2 oxygen atoms per carbon atom, but not 1.4 in a single cluster.

#### Misconception 1: "Atoms change into other elements during a reaction"

> [!question] Predict  
> Electric current splits 18 g of water. A student says, "Atoms can transform, so we might get 10 g of hydrogen and 8 g of oxygen." What do you predict?

> [!check]- Answer & Why  
> **Refute:** you get about **2 g of hydrogen and 16 g of oxygen**, the elements in water's fixed ratio. No chemical reaction has produced an element that was absent from the starting materials, which is why alchemists could not make gold from lead this way.  
> **Repair:** new *substances* appear because atoms change *partners*. The element each atom belongs to stays the same.

#### Misconception 2: "Atoms blend into a new material inside a compound"

> [!question] Predict  
> Water behaves nothing like hydrogen or oxygen: hydrogen burns, but water can put out fires. Does this show that the two kinds of atom have merged, like blue and yellow paint making green? What would blending predict about mass ratios?

> [!check]- Answer & Why  
> **Refute:** paint can be blended in any proportion, giving every shade in between. Compounds do not work that way. Carbon monoxide holds 16 g of oxygen per 12 g of carbon, and carbon dioxide holds 32 g. Adding a little extra oxygen to carbon monoxide does not create a slightly richer compound. Whole atoms must be added to whole clusters.  
> **Repair:** each atom is retained inside the cluster. A substance's behaviour depends on *how atoms are grouped*, much as "tea" and "eat" use the same letters to make different words.

#### Where the model applies, and where it breaks

| Dalton's claim or limit | What we now know | What to do |
| --- | --- | --- |
| Atoms cannot be divided | Atoms have internal parts (later units) | Treat them as whole balls for mass bookkeeping in reactions |
| Atoms of one element are identical | They can differ somewhat in mass (later units) | Use one typical mass per element for now |
| Elements never change | Radioactive processes can change one element into another | Apply the rule to **chemical** change only |
| Recipes are small whole numbers | A few solids, such as one iron oxide, vary slightly; some clusters are very large | Expect exceptions to "small" and, rarely, to "fixed" |
| The model gives recipes | It does not say *why* atoms join or in which numbers | Later units use electric charge to explain this |

A mass ratio alone does not reveal the recipe. You also need the mass of each kind of atom. Dalton assumed water was 1 hydrogen to 1 oxygen, which was wrong.

### Contrasting Cases

| Case | Zoomed-in picture | Hydrogen : oxygen by mass | Verdict |
| --- | --- | --- | --- |
| Water | Every cluster `[●○●]` | 2 : 16 = 1 : 8 | A compound |
| Hydrogen peroxide | Every cluster `[●○○●]` | 2 : 32 = 1 : 16 | A **different** compound of the same elements |
| **Non-example:** unreacted gases | Separate `[●●]` and `[○○]` side by side | Whatever you put in | A mixture, not a compound |

- **Water vs. peroxide:** for the same 1 g of hydrogen, the oxygen masses are 8 g and 16 g, a ratio of 1 : 2. This is the law of multiple proportions, produced by counting atoms.
- **Compound vs. mixture:** both contain hydrogen and oxygen atoms. Only the compound joins them in a set recipe.

### Exit Check (Unassisted Production)

Close the sections above. Write and draw by hand before opening any answer.

> [!question] 1. Mechanism recall  
> Explain in two or three sentences why (a) mass is conserved in a sealed reaction and (b) a compound has a fixed mass ratio.

> [!check]- Answer & Why  
> (a) Atoms are only regrouped, and each keeps its mass, so the total is the same sum before and after.  
> (b) Every cluster of the compound has the same whole-number recipe, and each element's atom has a set mass, so the ratio is the same for any number of clusters.  
> A full answer names both *what stays the same* and *why that fixes the number*. "Because mass is conserved" only restates the law.

> [!question] 2. Discrimination  
> ◆ is carbon, ○ is oxygen, ▲ is another element. Which changes are possible chemical reactions?
>
> - P: `[◆] [○○]` → `[○◆○]`
> - Q: `[◆] [○○]` → `[◆○]`
> - R: `[◆] [◆] [○○]` → `[◆○] [◆○]`
> - S: `[◆] [○○]` → `[○◆▲]`

> [!check]- Answer & Why  
> **P and R are possible.** Every atom is present on both sides. They form carbon dioxide and carbon monoxide.  
> **Q is impossible** as drawn, because one oxygen atom has vanished.  
> **S is impossible**, because an oxygen atom became a ▲ atom. The number of balls matches, but the *kinds* must match too.

> [!question] 3. Novel transfer  
> Two invented elements: ■ (10 units, single atoms) and ▲ (2 units, joined pairs). They form a compound with the recipe 1 ■ and 3 ▲. You start with 4 ■ and 8 pairs of ▲.
>
> 1. Draw before and after, with every atom accounted for.
> 2. Show that the mass in units is conserved.
> 3. A different sample makes 32 g of the compound. How many grams of each element did it use?

> [!check]- Answer & Why
>
> 
>
```plaintext
Before:  ■ ■ ■ ■   [▲▲] [▲▲] [▲▲] [▲▲] [▲▲] [▲▲] [▲▲] [▲▲]
After:   [■▲▲▲] [■▲▲▲] [■▲▲▲] [■▲▲▲]   [▲▲] [▲▲]
```
>
> The four ■ atoms allow four clusters, which use 12 of the 16 ▲ atoms. The other **4 ▲ atoms remain** as two pairs. Leftovers must be drawn, because atoms do not disappear just because they did not react.  
> **Mass:** before, 40 + 32 = 72 units. After, (4 × 16) + 8 = 72 units.  
> **Grams:** one cluster has ■ : ▲ : compound = 10 : 6 : 16. The scale factor is 32 ÷ 16 = 2, giving **20 g of ■ and 12 g of ▲**. Leftover atoms are not part of the compound, so they do not enter its ratio.

> [!question] 4. Spiral link: the open container  
> Charcoal (mostly carbon) burns on an open balance and the reading falls. Has the closed-system law failed? Explain with atoms.

> [!check]- Answer & Why  
> No. The balance is weighing an **open** system. Carbon atoms join oxygen atoms from the air and leave as gas clusters. They still exist and still have mass, but they are no longer on the pan. Collect everything that enters and leaves, and the ledger balances.

> [!question] 5. Spiral link: two compounds  
> Compound X has 7 g of nitrogen per 8 g of oxygen. Compound Y has 7 g of nitrogen per 4 g of oxygen. Nitrogen atoms are 14 units and oxygen atoms 16 units. X's cluster is 1 nitrogen and 1 oxygen. Find the simplest recipe for Y.

> [!check]- Answer & Why  
> Y is **2 nitrogen to 1 oxygen**. Check: (2 × 14) : 16 = 28 : 16 = 7 : 4.  
> Per the same nitrogen mass, Y has half as much oxygen as X. With whole atoms, you express "half an oxygen per nitrogen" as one oxygen per two nitrogens.

### Retention Anchors

**Primitives**

- **Atom:** the building block of an element; in this model, one mass per element.
- **Compound:** different atoms joined in a fixed whole-number recipe.
- **Chemical change:** the same atoms with new partners.

**Causal edges**

- Atoms only regroup, and each keeps its mass → total mass is conserved.
- Fixed recipe and fixed atom masses → fixed mass ratio.
- Atoms come in whole pieces → compounds of the same elements differ in whole-number steps.
- A balanced picture → a mass ratio → scale it to any number of grams.

**Refuted**

- ✗ "Reactions turn atoms into other elements." They regroup.
- ✗ "Atoms blend inside compounds." Each one is retained.

**Boundary:** indivisible, identical atoms are a simplification that later units refine. The regrouping logic of mass conservation in chemical change survives.
