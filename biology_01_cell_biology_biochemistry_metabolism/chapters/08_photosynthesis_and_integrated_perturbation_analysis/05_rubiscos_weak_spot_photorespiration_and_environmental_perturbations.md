## Rubisco's Weak Spot: Photorespiration and Environmental Perturbations

### Advance Organizer

**Where this fits.** The Calvin–Benson cycle (ch08.it04) starts when the enzyme Rubisco attaches CO₂ to the five-carbon sugar RuBP, producing two molecules of the three-carbon compound 3-phosphoglycerate (3PGA). This unit asks what happens when Rubisco's active site meets something other than CO₂.

**The problem it solves.** A leaf in full sun can have all the light it needs and still fix much less carbon on a hot, dry day than a simple "light in, sugar out" picture predicts. Some plants (maize, sugarcane, cacti, pineapple) have evolved elaborate anatomy or timing to avoid this loss. One competition at one active site explains both.

**Vocabulary pre-trained here.**

- **Carboxylation:** attaching CO₂ to a molecule.
- **Oxygenation:** attaching O₂ to a molecule.
- **Rubisco:** short for ribulose-1,5-bisphosphate *carboxylase/oxygenase*. The name already says it does both reactions.
- **Stomata:** adjustable pores in the leaf surface. CO₂ enters and water vapor leaves through the same pores.

**Tool borrowed from ch04.it04.** A competitor sharing an enzyme's active site raises the apparent $K_m$ and leaves $V_{max}$ unchanged. Here the "competitor" is O₂, with one twist you will see below.

> [!question] Entry Prediction  
> Air is about 21% O₂ and about 0.04% CO₂ (400 ppm), so there are roughly 500 O₂ molecules per CO₂ molecule. Rubisco's active site is a pocket for small molecules. Commit to one prediction before reading on:  
> (a) O₂ is ignored completely.  
> (b) O₂ sometimes reacts at the site, and the product is useless to the Calvin cycle.  
> (c) O₂ only blocks the site, with no reaction.  
> If (b), roughly what fraction of Rubisco's reactions do you expect to involve O₂: under 1%, around 25%, or over 75%?

> [!check]- Answer & Why  
> (b) is correct, and the fraction is around 25% under mild conditions.
>
> - **Why not "over 75%":** Rubisco prefers CO₂ by a large factor. CO₂ also dissolves in water about 25 times better than O₂, which narrows the ratio inside the watery chloroplast to about 30 O₂ per CO₂ instead of 500.
> - **Why not "under 1%":** Rubisco's preference is large but not enormous, so a 30-to-1 crowd still wins a meaningful share of events.
> - **Why not (a) or (c):** the same reactive sugar intermediate that grabs CO₂ also grabs O₂ and makes a product, so O₂ is a competing substrate and not an inert blocker.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete scenario

Picture a taxi stand with one cab (the active site) and two kinds of passengers. The driver prefers passenger type C (CO₂), but his preference is only about 90-fold per head. Type O (O₂) passengers are about 30 times more numerous. He picks up both kinds in proportion to *preference × crowd size*.

If the O-crowd grows, or the C-crowd thins out, more rides go to O. Buying more cabs (more Rubisco) does not change the mix, because every cab has the same driver.

Taking a C passenger produces two useful 3PGA. Taking an O passenger produces one 3PGA and one two-carbon molecule, **2-phosphoglycolate (2PG)**, which the Calvin cycle cannot use.

```mermaid
flowchart TD
  R["RuBP bound at the Rubisco active site"] --> G{"Which gas arrives?"}
  G -->|"CO2: carboxylation"| C["2 x 3PGA: enters the Calvin cycle"]
  G -->|"O2: oxygenation"| O["1 x 3PGA + 1 x 2PG"]
  O --> S["Salvage route: costs ATP and reducing power, releases some CO2"]
```

#### Step 2: Representational form, the competitive-inhibition arithmetic

Define $K_c$ as the CO₂ concentration giving half-maximal carboxylation and $K_o$ as the same constant for O₂. Competition from O₂ gives:

$$
K_{c,\text{app}} = K_c\left(1 + \frac{[\mathrm{O_2}]}{K_o}\right)
$$

This is ch04.it04's $K_m(1+[I]/K_i)$ with O₂ playing the inhibitor.

**Worked Example 1: how much does ordinary O₂ slow carboxylation?**  
Use illustrative round numbers: $K_c = 10\ \mu\text{M}$, $K_o = 500\ \mu\text{M}$, $[\mathrm{CO_2}] = 8\ \mu\text{M}$, $[\mathrm{O_2}] = 250\ \mu\text{M}$.

1. **Without O₂:** fraction of $V_{max}$ = $8/(10+8) = 0.44$.
2. **Compute the apparent constant:** $K_{c,\text{app}} = 10(1 + 250/500) = 15\ \mu\text{M}$.
3. **With O₂:** fraction of $V_{max}$ = $8/(15+8) = 0.35$.
4. **Interpret:** ordinary O₂ removes about 22% of the carboxylation rate. $V_{max}$ is untouched, so at very high CO₂ the penalty fades, exactly like competitive inhibition.

#### Step 3: Abstract invariant and the twist

Unlike an inert inhibitor, O₂ also *reacts*. Both reactions use the same enzyme with the same RuBP, so their rates split in proportion to catalytic efficiency × concentration:

$$
\frac{v_c}{v_o} = S\,\frac{[\mathrm{CO_2}]}{[\mathrm{O_2}]}, \qquad f_o = \frac{1}{1 + S[\mathrm{CO_2}]/[\mathrm{O_2}]}
$$

Here $S$ is Rubisco's **specificity factor**: the ratio of its CO₂ efficiency ($k_{cat}/K_m$ for CO₂) to its O₂ efficiency. $f_o$ is the share of Rubisco events that are oxygenations. Only the ratio $[\mathrm{CO_2}]/[\mathrm{O_2}]$ and $S$ matter. The amount of enzyme cancels.

**Worked Example 2: baseline leaf.** Take $S = 90$ (a typical land-plant value at 25 °C; measured values vary by species), $[\mathrm{CO_2}] = 8\ \mu\text{M}$, $[\mathrm{O_2}] = 250\ \mu\text{M}$.

1. **Ratio:** $250/8 \approx 31$ O₂ per CO₂.
2. **Rate ratio:** $v_c/v_o = 90/31 \approx 2.9$.
3. **Oxygenation share:** $f_o = 1/(1+2.9) \approx 26\%$.

**Carbon ledger.** Each oxygenation sends 2PG into a salvage route that spans several compartments (details are not needed here). Two 2PG (four carbons) are recovered as one 3PGA (three carbons) plus one CO₂. So each oxygenation costs half a CO₂ of net gain, on top of the ATP and reducing power the salvage consumes:

$$
\text{net carbon gain} \approx v_c - 0.5\,v_o
$$

Per 100 carboxylations at $v_c/v_o = 2.9$: oxygenations ≈ 35, CO₂ lost ≈ 17, **net ≈ 83**.

---

### First-Principles Mechanism & Misconceptions

#### Why Rubisco cannot simply exclude O₂

A binding site tells molecules apart using shape, charge, hydrogen-bond pattern, and hydrophobic contact. CO₂ and O₂ are both small, uncharged, and have no hydrogen-bond handles. In a simplified picture, RuBP is first converted into a very reactive form, and the gas arrives *after* that preparation. The reactive sugar attacks whichever gas shows up, so the pocket has little to discriminate with before reaction. Selectivity is therefore modest ($S \approx 90$, not $10^6$).

Photorespiration is not a design flaw in the sense of laziness. A common explanation is that Rubisco evolved when the atmosphere had far more CO₂ and almost no O₂, so the competition rarely mattered. [Inference] This is the widely accepted account, but it cannot be tested directly.

#### What changes the ratio at the active site

- **Heat.** Dissolved CO₂ falls with temperature somewhat more steeply than dissolved O₂, so the O₂:CO₂ ratio in water rises by about a tenth between 25 and 35 °C. Separately, $S$ itself declines as temperature rises. Both effects raise $f_o$.
- **Stomatal closure.** Closing the pores saves water but cuts CO₂ supply, while the Calvin cycle keeps consuming the CO₂ already inside. O₂ made by splitting water in the light reactions cannot easily leave, so it stays high. CO₂ falls and O₂ holds or rises, which raises the ratio.

| Condition (illustrative) | O₂:CO₂ | $S$ | $v_c/v_o$ | Oxygenation share | Net per 100 carboxylations |
| --- | --- | --- | --- | --- | --- |
| 25 °C, stomata open | 31 | 90 | 2.9 | 26% | ≈ 83 |
| 35 °C, stomata open | 35 | 75 | 2.1 | 32% | ≈ 77 |
| 35 °C, stomata closed (CO₂ halved) | 70 | 75 | 1.1 | 48% | ≈ 53 |

The 35 °C values for $S$ are illustrative assumptions. Real magnitudes differ among species.

**Worked Example 3: heat plus closure.** Start from the 35 °C row (ratio 35, $S = 75$). Closing stomata halves CO₂ with O₂ unchanged, so the ratio doubles to 70. Then $v_c/v_o = 75/70 \approx 1.07$, $f_o = 1/2.07 \approx 48\%$. Oxygenations per 100 carboxylations ≈ 93, CO₂ lost ≈ 47, net ≈ 53.

#### Misconception refutations (Predict → Refute → Repair)

**Misconception 1: "Photorespiration is an unrelated side process."**

- *Predict:* If it were a separate enzyme's job, removing O₂ from the air should not change the rate of carbon fixation by Rubisco.
- *Refute:* In many C₃ leaves, lowering O₂ to about 2% *raises* net CO₂ uptake noticeably (the Warburg effect). Because one active site hosts both reactions, taking away the competitor frees more events for CO₂.
- *Repair:* Photorespiration is Rubisco's oxygenase reaction plus the cleanup of its product. It is a direct result of two substrates sharing one site.

**Misconception 2: "Closing stomata helps photosynthesis."**

- *Predict:* A student reasons that a plant in heat should close its pores to protect itself, so photosynthesis improves too.
- *Refute:* Worked Example 3 shows net carbon gain falling from about 77 to about 53 per 100 carboxylations when closure is added.
- *Repair:* Closure protects the plant's water, not its carbon gain. It trades photosynthetic efficiency for survival.

**Boundary conditions.** The competition picture becomes quantitative only with a *measured* $S$ for that species and temperature. The CO₂ concentration at the active site is inferred from gas-exchange data and cannot be measured directly. The ledger counts only Rubisco events, so it ignores other respiration.

---

### Rubisco's Workaround: C₄ and CAM

Evolution kept Rubisco's chemistry and changed the environment around it, raising $[\mathrm{CO_2}]$ at the site so the ratio improves.

**Pre-trained terms.**

- **Bicarbonate (HCO₃⁻):** the charged form CO₂ takes in water.
- **PEP carboxylase:** an enzyme that attaches bicarbonate to a three-carbon molecule (PEP) to make a four-carbon acid. It has no oxygenase reaction, because its substrate is an *ion* and O₂ cannot mimic a charged group (the charge-complementarity rule from ch03).
- **Mesophyll cells:** the leaf's outer photosynthetic cells, in contact with leaf air.
- **Bundle-sheath cells:** a ring of cells around the veins, deeper inside the leaf.

```mermaid
flowchart LR
  A["Leaf air CO2"] --> B["Mesophyll cell: PEP carboxylase makes a 4-carbon acid"]
  B --> C["Bundle-sheath cell: acid releases CO2"]
  C --> D["Rubisco in high CO2: Calvin cycle"]
  C --> E["3-carbon leftover returns to mesophyll"]
  E -->|"regenerating PEP costs ATP"| B
```

**C₄ (separation in space).** The mesophyll captures CO₂ as a four-carbon acid. The acid travels to bundle-sheath cells, where it releases CO₂ and builds up a concentration several-fold above ambient, perhaps ten-fold. This is an active pump with a price: about 2 extra ATP per CO₂ delivered, beyond the Calvin cycle's own 3 ATP and 2 NADPH per CO₂.

**CAM (separation in time).** At night, stomata open (cooler, so less water loss) and PEP carboxylase stores CO₂ as an acid in the cell's large storage compartment. By day, stomata stay *shut*, the acid releases CO₂, and CO₂ inside the leaf climbs while O₂ production continues. Closing the stomata, which was a trap in the C₃ ledger, becomes safe because the CO₂ stock is already inside.

**Why not just make Rubisco more selective?** Across species, more selective Rubiscos tend to be slower, and the cause of that trade-off is debated. C₄ Rubiscos typically are *faster and less selective* than C₃ Rubiscos, which fits the picture: the pump removes the need for selectivity.

**Worked Example 4: C₄ ratio.** Take bundle-sheath CO₂ at 10 times baseline (80 µM), O₂ at 250 µM, $S = 90$, 25 °C.

1. Ratio = 250/80 ≈ 3.1.
2. $v_c/v_o = 90/3.1 \approx 29$.
3. $f_o = 1/30 \approx 3\%$. Net per 100 carboxylations ≈ 98.

The competition was not removed. It was out-numbered.

> [!question] Faded Example A  
> A different C₄ species holds bundle-sheath CO₂ at 5× baseline (40 µM), with O₂ at 250 µM and $S = 90$. Fill in: (1) the O₂:CO₂ ratio; (2) $v_c/v_o$; (3) the oxygenation share.

> [!check]- Answer & Why  
> (1) $250/40 = 6.25$. (2) $90/6.25 = 14.4$. (3) $f_o = 1/(1+14.4) \approx 6.5\%$.  
> The *why*: the share depends only on the ratio and $S$, so halving the pump's CO₂ boost roughly doubles the waste share relative to Example 4 (about 3% → 6.5%), though it is still far below the C₃ value of 26%.

> [!question] Faded Example B  
> In a closed-stomata C₃ leaf at 25 °C, O₂ accumulates from 250 µM to 500 µM while CO₂ stays at 8 µM. Using $K_c = 10$ µM, $K_o = 500$ µM, $S = 90$, find: (1) the new $K_{c,\text{app}}$; (2) the carboxylation fraction of $V_{max}$; (3) $v_c/v_o$ and $f_o$.

> [!check]- Answer & Why  
> (1) $K_{c,\text{app}} = 10(1+500/500) = 20$ µM. (2) $8/(20+8) = 0.29$, down from 0.35 in Example 1. (3) $v_c/v_o = 90 \times 8/500 = 1.44$, so $f_o = 1/2.44 \approx 41\%$.  
> The *why*: doubling O₂ doubles the competitor term and halves $v_c/v_o$ from 2.9 to 1.44, matching the ratio rule.

---

### Contrasting Cases

| Case | What raises or lowers the O₂:CO₂ ratio at Rubisco | Effect on oxygenation share | Rubisco chemistry changed? |
| --- | --- | --- | --- |
| **C₃ leaf, cool, stomata open** | Baseline: ratio ≈ 31 | ≈ 26% | No |
| **C₃ leaf, hot and dry, stomata closed** | CO₂ supply cut, heat shifts solubility and $S$ | ≈ 48% | No |
| **C₄ leaf** | Pump raises CO₂ at Rubisco in the bundle sheath | ≈ 3% | No |
| **CAM leaf (by day)** | Stored acid releases CO₂ into a sealed leaf | Low; the daytime closure that hurts C₃ is harmless | No |
| **Non-example: doubling the amount of Rubisco** | Nothing: enzyme amount cancels out of $v_c/v_o$ | Unchanged | No |

**Reading the table.** The three "fixes" (C₄, CAM, and the C₃ stress case) differ only in $[\mathrm{CO_2}]$, $[\mathrm{O_2}]$, and $S$. Doubling Rubisco is a non-example because $V_{max} = k_{cat} \times [E]_{total}$ scales *both* reactions equally, leaving the ratio untouched. More enzyme means more events, not a better mix.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, explain why photorespiration is Rubisco's oxygenase reaction and not a separate process. Name what sets the share of oxygenations.

> [!check]- Answer & Why  
> CO₂ and O₂ are small uncharged molecules that compete for the same RuBP-bound active site. When O₂ reacts, the products are one 3PGA and one 2PG, and the 2PG must be salvaged at a cost in carbon, ATP, and reducing power. The share is set by $S$ and the ratio $[\mathrm{CO_2}]/[\mathrm{O_2}]$ at the site: $f_o = 1/(1+S[\mathrm{CO_2}]/[\mathrm{O_2}])$.  
> The *why*: both reactions use the same enzyme and the same sugar, so only the efficiencies and concentrations of the two gases decide the split.

> [!question] 2. Discrimination  
> Which of these increases the oxygenation share in a C₃ leaf: (a) a CO₂-enriched greenhouse; (b) a hot afternoon with stomata closing; (c) doubling the amount of Rubisco in the leaf; (d) a cloudy day? Justify each.

> [!check]- Answer & Why  
> Only (b) raises it. (a) raises CO₂, lowering the O₂:CO₂ ratio. (c) scales both reactions equally, so the share is unchanged. (d) lowers light but does not directly change the gas ratio at the site, since the share depends on $S$ and the ratio, not on light.  
> The *why*: the share is set by the gas ratio and $S$, not by how much enzyme or light is present.

> [!question] 3. Novel transfer  
> A researcher doubles the O₂ in a leaf chamber from 21% to 42% for one C₃ plant and one C₄ plant. Predict how net CO₂ uptake changes in each, with rough numbers using $S = 90$.

> [!check]- Answer & Why  
> **C₃:** the ratio doubles (31 → 62), so $v_c/v_o$ drops from 2.9 to 1.45 and $f_o$ rises from 26% to about 41%. Net uptake falls substantially.  
> **C₄:** the bundle-sheath ratio doubles (3.1 → 6.2), so $v_c/v_o$ drops from 29 to 14.5 and $f_o$ rises from 3% to about 6.5%. Net uptake changes only slightly.  
> The *why*: the doubled O₂ halves $v_c/v_o$ in both plants, but the C₄ pump keeps the starting waste so low that even a doubling is small in absolute terms.

> [!question] 4. Spiral link (ch04.it06)  
> ch04.it06 described temperature as a global modulator: activity rises with temperature, then collapses as the enzyme denatures. Explain why a C₃ plant's net photosynthesis can fall at temperatures *below* where Rubisco starts to denature.

> [!check]- Answer & Why  
> Warming speeds both reactions, but it also shifts the competition. Dissolved CO₂ falls faster than dissolved O₂, $S$ declines, and (with stomata closing) CO₂ supply drops. All of these raise $f_o$, so more of the faster flux is wasted before denaturation matters.  
> The *why*: temperature acts on two things at once, the enzyme's speed and the *mix* of what the enzyme does, so the optimum for net gain sits below the optimum for raw speed.

---

### Retention Anchors

**Lean primitives**

- One active site, two substrates: CO₂ (carboxylation) and O₂ (oxygenation).
- $v_c/v_o = S\,[\mathrm{CO_2}]/[\mathrm{O_2}]$, and $f_o = 1/(1+S[\mathrm{CO_2}]/[\mathrm{O_2}])$.
- Each oxygenation makes one 3PGA and one 2PG, and salvage returns carbon at a cost: net gain ≈ $v_c - 0.5\,v_o$.
- Boundary: quantitative only with a measured $S$ for that species and temperature.

**Causal edges**

- Higher temperature → lower dissolved CO₂ relative to O₂ and lower $S$ → higher $f_o$.
- Stomata closing → CO₂ inside the leaf falls while O₂ holds or rises → higher $f_o$ (saves water, costs carbon).
- C₄ (space) or CAM (time) → CO₂ concentrated at Rubisco → lower $f_o$, with Rubisco's chemistry unchanged.
- More Rubisco → more events, same mix.

**Refuted misconceptions**

- *Photorespiration is a separate process.* No: it is Rubisco's oxygenase reaction, and cutting O₂ raises net uptake in C₃ leaves.
- *Closing stomata helps photosynthesis.* No: it protects water, and it lowers CO₂ and raises the O₂:CO₂ ratio, so photorespiration increases.
