## Matter, Change, and the Closed-System Mass Ledger

### Advance Organizer

This course ends with a skill: given a reaction you have never seen, predict exactly how much product forms. That skill rests on one habit, **accounting for mass**. Before we can count anything inside a reaction, we need to know when a balance reading can be trusted and when it will mislead us.

You already know heating, boiling, dissolving, and burning from everyday life. This unit asks a sharper question about them: *where does the mass go, and where does it come from?*

Three ideas get introduced here:

1. **Element, compound, and mixture:** a way to sort kinds of matter.
2. **Physical versus chemical change:** whether a new substance forms.
3. **Conservation of mass in a closed system:** a bookkeeping rule that settles every "missing mass" puzzle.

**Pre-training the words.** *Matter* is anything that has mass and takes up space. A *substance* is one specific kind of material with its own set of properties, such as iron, water, or sugar. A *property* is something you can observe or measure about it, such as color, melting temperature, or whether it burns. *Mass* is how much matter there is, measured on a balance in grams.

> [!question] Entry Prediction  
> A clump of steel wool (nearly pure iron fibers) sits on a balance in open air and reads 4.00 g. You ignite it and it glows, crackles, and turns dark grey-black.
>
> **(a)** After it cools, will the reading be higher than, lower than, or equal to 4.00 g?  
> **(b)** Now suppose the steel wool is inside a sturdy sealed flask that sits entirely on the balance, and is ignited by a heated wire. Will the flask's total reading rise, fall, or stay the same?
>
> Commit to both answers and one sentence of reasoning before opening the key.
>
> > [!check]- Answer & Why  
> > **(a)** Higher. Burned steel wool in open air typically gains mass (an illustrative result is about 4.35 g). Many people predict "lower" because burning seems to use things up, but the burned product is a new solid that has taken something *from the air*.  
> > **(b)** The same. In a sealed flask nothing can enter or leave, so whatever the steel wool gains, the air inside loses. The rest of this unit builds the bookkeeping that makes both answers predictable.

### Intuition to Formalism (Concreteness Fading)

#### Step 1 (concrete): two experiments, four readings

| Experiment | Reading before | Reading after | What the balance "sees" |
| --- | --- | --- | --- |
| Steel wool burned in open air (weighing only the steel wool) | 4.00 g | 4.35 g | Gain of 0.35 g |
| Vinegar and baking soda in an open cup (weighing the whole cup) | 210.40 g | 209.15 g | Loss of 1.25 g |

*Illustrative numbers, though real experiments give similar patterns.* One result is a gain and the other a loss, so burning and fizzing seem to disagree. They don't, once we say precisely **what is being weighed**.

#### Step 2 (representational): draw a boundary, then keep a ledger

A **system** is whatever you choose to weigh, drawn as a mental boundary around it. A system is **closed** if no matter can cross the boundary, and **open** if matter can cross. (Heat and light may cross either kind. In chemical change, the mass they carry is far too small for any balance to detect.) The mass **ledger** works like a bank account:

|  | Mass (g) |
| --- | --- |
| Before (inside boundary) | $m_{\text{before}}$ |
| + Matter that crossed in | $+\,m_{\text{in}}$ |
| − Matter that crossed out | $-\,m_{\text{out}}$ |
| = After (inside boundary) | $m_{\text{after}}$ |

```mermaid
flowchart TD
  A["Choose what is on the balance: draw the boundary"] --> B{"Can any matter cross the boundary during the change?"}
  B -- "No: sealed and rigid" --> C["Closed system: before equals after"]
  B -- "Yes: open to the air" --> D["Open system: list what came in and what went out"]
  D --> E["Ledger: after = before + in - out"]
```

#### Step 3 (abstract): the invariant

$$
m_{\text{after}} = m_{\text{before}} + m_{\text{in}} - m_{\text{out}}
$$

For a closed system, $m_{\text{in}} = m_{\text{out}} = 0$, so $m_{\text{after}} = m_{\text{before}}$. **In chemical change, total mass is conserved.** Any change in a balance reading therefore points to matter crossing the boundary.

### Worked Examples

#### Worked Example 1: steel wool, open boundary

**Boundary:** just the steel wool. **Goal:** find $m_{\text{in}}$.

1. **Before:** 4.00 g.
2. **Out:** the products are solids that stay in place, so $m_{\text{out}} \approx 0$. (The heat and light that leave carry no detectable mass.)
3. **After:** 4.35 g, read from the balance.
4. **Solve the ledger for the unknown:** $m_{\text{in}} = m_{\text{after}} - m_{\text{before}} + m_{\text{out}} = 4.35 - 4.00 + 0 = 0.35\ \text{g}$.
5. **Interpret:** 0.35 g of matter joined the steel wool. The only available source is the air, and oxygen is the part of air that burning needs.

**Sanity check:** a 2.0 L flask holds about $2.0\ \text{L} \times 1.2\ \text{g/L} = 2.4\ \text{g}$ of air, and only part of that is oxygen. A 0.35 g gain fits inside that supply. A gain of 5 g would be impossible in such a flask.

**Same event, new boundary.** Seal the steel wool in a 2.0 L flask and draw the boundary around the *whole flask*:

|  | Mass (g) |
| --- | --- |
| Before (flask + air + steel wool) | 152.40 |
| In | 0 |
| Out | 0 |
| After | 152.40 |

Inside the flask, the steel wool gains 0.35 g and the air loses 0.35 g. The two changes cancel, so the total is unchanged.

> [!note] Safety  
> Never heat a sealed container at home. The sealed flask above is a thought experiment, or a lab demonstration with proper equipment.

#### Worked Example 2: vinegar and baking soda, open boundary

Boundary: the cup and everything in it. Before: 210.40 g. After the fizzing stops: 209.15 g.

1. **In:** nothing enters. $m_{\text{in}} = 0$.
2. **Solve for out:** $m_{\text{out}} = m_{\text{before}} - m_{\text{after}} = 210.40 - 209.15 = 1.25\ \text{g}$.
3. **Identify what left:** the bubbles are carbon dioxide, a gas, which escaped into the room.
4. **Convert mass to volume** with a conversion factor (carbon dioxide is about 1.8 g per liter at room conditions):

$$
1.25\ \text{g} \times \frac{1\ \text{L}}{1.8\ \text{g}} = 0.69\ \text{L}
$$

This is about a third of a 2 L soda bottle. The gas is roughly 0.7 L of invisible matter, and the balance registered every gram of it by its absence.

### Faded Examples

> [!question] Faded Example A: the same fizz, sealed  
> A strong zip-top bag holds a small cup of vinegar and baking soda, with room to inflate. Everything sits on the balance: 210.40 g before mixing.
>
> **Step 1:** Which way can matter cross the boundary?  
> **Step 2:** Fill in $m_{\text{in}}$ and $m_{\text{out}}$.  
> **Step 3 (you finish):** Predict $m_{\text{after}}$ and say where the 1.25 g of gas is.
>
> > [!check]- Answer & Why  
> > **Step 1:** Neither way. The bag is sealed, so the boundary is closed.  
> > **Step 2:** $m_{\text{in}} = m_{\text{out}} = 0$.  
> > **Step 3:** $m_{\text{after}} = 210.40\ \text{g}$. The 1.25 g of carbon dioxide is inside the bag, puffing it up. It is the same mass that previously escaped, now trapped.
> >
> > **Fine print:** a real flexible bag shoves aside about 0.69 L of surrounding air as it inflates. That air pushes the bag upward a little, like water holding up a swimmer, so the reading may dip by about $0.69\ \text{L} \times 1.2\ \text{g/L} \approx 0.8\ \text{g}$ even though no mass left. We idealize the container as rigid to keep the ledger clean. In a rigid container the reading would not change.

> [!question] Faded Example B: fewer hints  
> A sealed rigid flask holds steel wool and air and reads 152.40 g. After burning, the steel wool alone has gained 0.35 g.
>
> **(i)** Write the ledger for the whole flask.  
> **(ii)** By how much did the *air inside* change, and in which direction?
>
> > [!check]- Answer & Why  
> > **(i)** Before 152.40 g, in 0, out 0, so after 152.40 g.  
> > **(ii)** The air lost 0.35 g. The total is fixed, so a 0.35 g gain in one part of the system must be matched by a 0.35 g loss in another part. This is how you can "see" oxygen disappearing from the air without weighing the air at all.

### First-Principles Mechanism & Misconceptions

#### What makes mass seem to change?

In a chemical change the materials you start with turn into *different* materials, but the **total** is the same. The reading changes only when matter crosses your boundary. That is the whole mechanism: **apparent gains and losses are matter in transit, not matter created or destroyed.**

This is an **empirical law**, meaning it was established by measurement. In the 1770s Antoine Lavoisier heated tin in a sealed vessel and found the total weight unchanged. When he opened the vessel, air rushed in and the weight rose. A later unit builds a particle-level explanation of *why* the law holds. For now, the evidence and the ledger are enough.

**Boundary condition.** Conservation of mass is established for **chemical change** (and physical change). Nuclear reactions, where the identity of the core of a material changes, are outside this course.

#### Misconception 1: "Burning destroys matter."

> [!question] Predict  
> A 2.50 kg log burns in an open fire pit and leaves 0.05 kg of ash. Steel wool burned in air gets *heavier*. Can "burning destroys matter" explain both results? Decide before opening the key.
>
> > [!check]- Answer & Why  
> > **Refute.** No. If burning destroyed matter, burned steel wool could never gain mass, yet it does. A single idea must explain both a loss and a gain.  
> > **Repair.** Ledger the log: log + oxygen from air (in) = ash + gases (out). The ash is only the leftover *solid*. Most of the log's mass left as invisible gases (carbon dioxide and water vapor) that drifted away. Steel wool differs only because its products are solids that stay put, so the oxygen it takes in shows up as a gain. In both cases matter crossed the boundary; none vanished.

#### Misconception 2: "Gases weigh nothing."

> [!question] Predict  
> Open-cup fizzing lost 1.25 g. If gases weighed nothing, what *could* that loss have been? Also: would a basketball weigh more or less after you pump more air into it?
>
> > [!check]- Answer & Why  
> > **Refute.** If gases were weightless, the 1.25 g loss would have no explanation. Air has mass: about 1.2 g per liter, so a 2 L bottle of air holds roughly 2.4 g. A pumped-up ball reads heavier than a flat one because pumping adds air.  
> > **Repair.** Gases are matter with low *density* (mass per volume). They *seem* weightless because we live inside air and balances are zeroed in air, so the air's own weight is hidden. Small mass, not zero mass.

### Contrasting Cases

#### Sorting matter: element, compound, mixture

An **element** is a substance that cannot be broken into simpler substances by chemical change (118 are known). A **compound** is a substance made of two or more elements, with properties unlike those of its elements, and it can be broken down only by chemical change. A **mixture** is two or more substances combined in *any* amounts, each keeping its own properties and separable by physical means such as filtering, evaporating, or picking apart.

| Material | Class | Deciding observation |
| --- | --- | --- |
| Iron | Element | Cannot be chemically broken into simpler substances |
| Oxygen | Element | Same |
| Water | Compound | Can be chemically split into two *different* elements, and it is nothing like either |
| Iron oxide (the black product) | Compound | Made from iron and oxygen, but it is not magnetic metal and not a gas |
| Air | Mixture | Its parts (nitrogen, oxygen, others) can be separated physically, and the proportions vary |
| Salt water | Mixture | Evaporating the water leaves the salt behind |

(Steel wool is mostly iron mixed with a little carbon, so strictly it is a mixture. We treat it as iron because the carbon is a very small part.)

#### Physical versus chemical change: the test is "new substance?"

A **physical change** alters form or state but not the substance. A **chemical change** produces one or more *new* substances with new properties. Bubbles, color change, heat, and light are clues, not proof, because boiling water also bubbles and a bulb also glows.

| Case | New substance? | Type | Open or closed? | Balance reading |
| --- | --- | --- | --- | --- |
| Steel wool burned in air | Yes (iron oxide) | Chemical | Open | Up |
| Same, sealed flask | Yes | Chemical | Closed | Same |
| Vinegar + baking soda, open cup | Yes (carbon dioxide gas) | Chemical | Open | Down |
| Same, rigid sealed container | Yes | Chemical | Closed | Same |
| **Non-example:** water boiling away in an open pan | **No** (steam is still water) | **Physical** | Open | **Down** |
| **Non-example:** sugar dissolving in a sealed jar | **No** (recoverable by evaporating) | **Physical** | Closed | **Same** |

**Takeaway:** a balance reading tracks *open versus closed*, not physical versus chemical. The pan loses mass without any chemical change, and the sealed jar keeps its mass through a change we can reverse. To decide the *type* of change, ask whether a new substance formed. To decide the *reading*, ask what crossed the boundary.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> State the ledger rule in words, say what "closed" lets you simplify, and explain in two sentences why steel wool burned in open air gets heavier.
>
> > [!check]- Answer & Why  
> > Mass after = mass before + matter in − matter out. In a closed system nothing crosses the boundary, so mass after equals mass before. Burned steel wool in air gains mass because oxygen from the air joins it, so matter came *in* across the boundary. The products are solids that stay, so nothing goes out, and the balance shows the gain.

> [!question] 2. Discrimination  
> For each event, state (i) physical or chemical change, and (ii) whether the balance reading goes up, goes down, or stays the same.  
> **(a)** Sugar dissolves in water inside a sealed jar on the balance.  
> **(b)** A puddle of water evaporates from an open dish on the balance.  
> **(c)** An iron nail rusts, becoming brown flaky iron oxide, in an open dish. (Rusting takes oxygen and water from the air.)  
> **(d)** An antacid tablet fizzes in water inside a sealed rigid jar.
>
> > [!check]- Answer & Why  
> > **(a)** Physical (the sugar can be recovered by evaporating the water); same, because the jar is closed.  
> > **(b)** Physical (water vapor is still water); down, because the vapor leaves the dish.  
> > **(c)** Chemical (a new substance forms); up, because the nail takes in matter from the air.  
> > **(d)** Chemical (gas and new substances form); same, because the jar is closed.  
> > The four cases cover every combination of physical or chemical with constant or changing reading, which is why the balance reading alone cannot tell you the type of change.

> [!question] 3. Novel transfer: the log  
> A 2.50 kg log burns completely in an open fire pit, leaving 0.05 kg of ash. Using the ledger, what is the *minimum* mass of gas that left the pit? Is it more or less than the 2.45 kg of mass the log appears to have lost? Why?
>
> > [!check]- Answer & Why  
> > Ledger: log + oxygen in = ash + gas out, so gas out = $2.50 - 0.05 + m_{\text{oxygen in}} = 2.45\ \text{kg} + m_{\text{oxygen in}}$. Since the oxygen mass is positive, the gas that left weighs **more than 2.45 kg**, so the minimum is 2.45 kg and the true value is larger. The log's visible loss understates the gas mass because oxygen from the air joined the products.

> [!question] 4. Novel transfer: Lavoisier's twist  
> A sealed flask containing steel wool and air reads 152.40 g. You burn the steel wool inside it (the flask stays sealed), and then loosen the lid slightly. You hear a hiss of air *entering* the flask. Predict the reading change after loosening and say why.
>
> > [!check]- Answer & Why  
> > The reading **rises**. The burning used up some of the oxygen inside, so the pressure inside drops below the room's pressure. Loosening the lid opens the boundary, and air flows in. That is $m_{\text{in}} > 0$ for a now-open system. This is what Lavoisier observed.

> [!question] 5. Spiral link: measured numbers and uncertainty  
> **(a)** The balance reads to 0.01 g, and repeat weighings agree to about ±0.02 g. A sealed flask reads 152.40 g before burning and 152.41 g after. Is that evidence that mass changed?  
> **(b)** Compute the gas mass lost from the open cup (210.40 g to 209.15 g), and state how many decimal places the answer should carry and why.
>
> > [!check]- Answer & Why  
> > **(a)** No. The 0.01 g difference is smaller than the ±0.02 g repeatability, so the two readings agree within measurement uncertainty. A conservation test asks whether before and after agree *within the uncertainty*, never whether the digits match exactly.  
> > **(b)** $210.40 - 209.15 = 1.25\ \text{g}$. Both readings are measured to two decimal places, so the difference keeps two decimal places (for subtraction, the answer keeps the fewest decimal places among the inputs). Carry extra digits through multi-step work and round once at the end.

### Retention Anchors

**Primitives**

- **Element:** cannot be chemically broken into simpler substances. **Compound:** elements chemically combined, with new properties. **Mixture:** physically combined, any amounts, parts keep their properties.
- **Chemical change** forms a new substance. **Physical change** does not.
- **System:** what you weigh. **Closed:** no matter crosses. **Open:** matter can cross.
- **Ledger:** $m_{\text{after}} = m_{\text{before}} + m_{\text{in}} - m_{\text{out}}$.

**Causal edges**

- Matter crosses the boundary → the balance reading changes.
- Boundary is closed → total mass is the same before and after.
- Reading changed → ask what came in or went out (a gas is the usual suspect).
- Type of change (physical or chemical) ≠ behavior of the reading. Boiling in an open pan loses mass without any new substance.

**Refuted misconceptions**

- *"Burning destroys matter"* → the leftover solid is only part of the products. Gases leave, oxygen joins, and nothing vanishes.
- *"Gases weigh nothing"* → air is about 1.2 g per liter. Gases are matter of low density, and the fizzing cup's 1.25 g loss was gas.

**Boundary:** mass conservation is established for chemical and physical change. Nuclear reactions are outside this course. A flexible container shifts the reading slightly through buoyancy, but that does not change the mass.
