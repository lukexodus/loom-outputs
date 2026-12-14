## Concentration, Gases, and Pressure

### Advance Organizer

**Where you are:** Unit 5 of 57, still in pre-training. You can already count particles. Now you will measure **how crowded they are**. Later units on reaction speed and equilibrium depend on crowding, because particles must meet in order to react.

**What you bring:**

- **Moles** count particles in fixed-size batches, and moles = mass ÷ molar mass.
- **Kelvin temperature** tracks the average kinetic (motion) energy of particles, while heat is energy moving from hotter to colder.
- **Rearranging** lets you solve $PV = nRT$ for whichever one quantity is unknown.

**New words**

| Word | Plain meaning |
| --- | --- |
| **Solute** | The substance that gets dissolved, such as salt |
| **Solvent** | The substance doing the dissolving, such as water |
| **Solution** | The uniform mixture of the two |
| **Volume ($V$)** | How much space something takes up, here in liters (L). 1000 mL = 1 L |
| **Gas pressure ($P$)** | The total push of gas particles hitting each patch of wall, here in kilopascals (kPa). Ordinary air is about 101 kPa |

**Three ideas to learn:** molarity and dilution, the ideal gas law, and partial pressure.

> [!question] Entry Prediction  
> Commit to an answer **and a reason** before reading on.
>
> 1. You add water to salt water until its volume doubles. What happens to the moles of salt? What happens to the salt in each liter?
> 2. Two identical sealed boxes are at the same temperature. One holds 1 mol of H₂ (2 g) and the other 1 mol of O₂ (32 g). Which has the higher pressure?

> [!check]- Answer & Why
>
> 1. The moles of salt **stay the same**, and the salt per liter is **halved**. Adding water removes no salt. It only spreads the salt through more space.
> 2. The pressures are **equal**. Both boxes hold the same number of molecules. The O₂ molecules are heavier but move more slowly at the same temperature, and the two effects cancel. You will verify this with numbers below.

### Concrete-to-Abstract Model

#### A. Solutions: how much solute per liter

**Concrete case.** Take 5.85 g of table salt, NaCl (58.5 g/mol). That is $5.85 \div 58.5 = 0.100$ mol. Dissolve it and add water until the **whole solution** measures 0.500 L.

$$
\frac{0.100 \text{ mol}}{0.500 \text{ L}} = 0.200 \text{ mol/L}
$$

This "moles per liter of solution" is called **molarity**, or concentration ($c$):

$$
c = \frac{n}{V}
$$

Here $n$ is moles of solute and $V$ is liters of solution. The unit mol/L is written **M** and read "molar," so this solution is 0.200 M.

Now add water until the volume is 1.000 L.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 280" role="img" aria-label="Dilution diagram (svg_diagram)">  
<title>Dilution: same particles, more space (svg_diagram)</title>  
<text x="320" y="22" text-anchor="middle" font-size="16" fill="currentColor">Dilution: same solute, more space (svg_diagram)</text>  
<rect x="60" y="150" width="160" height="70" fill="`#4a90d9`" fill-opacity="0.25" />  
<path d="M60 60 V220 H220 V60" fill="none" stroke="currentColor" stroke-width="3" />  
<g fill="`#d9822b`"><circle cx="80" cy="168" r="7" /><circle cx="120" cy="164" r="7" /><circle cx="160" cy="170" r="7" /><circle cx="200" cy="165" r="7" /><circle cx="95" cy="200" r="7" /><circle cx="138" cy="195" r="7" /><circle cx="175" cy="204" r="7" /><circle cx="204" cy="194" r="7" /></g>  
<rect x="420" y="80" width="160" height="140" fill="`#4a90d9`" fill-opacity="0.25" />  
<path d="M420 60 V220 H580 V60" fill="none" stroke="currentColor" stroke-width="3" />  
<g fill="`#d9822b`"><circle cx="445" cy="100" r="7" /><circle cx="530" cy="97" r="7" /><circle cx="490" cy="125" r="7" /><circle cx="555" cy="140" r="7" /><circle cx="440" cy="155" r="7" /><circle cx="510" cy="170" r="7" /><circle cx="465" cy="200" r="7" /><circle cx="560" cy="202" r="7" /></g>  
<path d="M255 140 H375 M363 131 L377 140 L363 149" fill="none" stroke="currentColor" stroke-width="3" />  
<text x="315" y="125" text-anchor="middle" font-size="14" fill="currentColor">add water only</text>  
<text x="140" y="244" text-anchor="middle" font-size="14" fill="currentColor">0.100 mol in 0.500 L</text>  
<text x="140" y="264" text-anchor="middle" font-size="14" fill="currentColor">0.200 M</text>  
<text x="500" y="244" text-anchor="middle" font-size="14" fill="currentColor">0.100 mol in 1.000 L</text>  
<text x="500" y="264" text-anchor="middle" font-size="14" fill="currentColor">0.100 M</text>  
</svg>

Each dot stands for the same fixed batch of dissolved salt. There are eight dots before and eight after.

**The invariant** (the thing that does not change) is the moles of solute. Since $n = cV$, we can write the "before" (1) and "after" (2) moles as equal:

$$
c_1V_1 = c_2V_2
$$

$V_2$ is the **total final volume**, not the volume of water you added.

#### B. Gases: pressure comes from collisions

**Try it, or picture it.** Seal the tip of an air-filled syringe with your finger and push the plunger. It pushes back harder the further you go. The same molecules now have less room, so they hit each patch of wall more often.

The table changes **one thing at a time** from a starting gas.

| Case | Moles $n$ | Volume $V$ | Temperature $T$ | Pressure $P$ |
| --- | --- | --- | --- | --- |
| Start | 0.100 mol | 2.00 L | 300 K | 125 kPa |
| Twice the particles | **0.200 mol** | 2.00 L | 300 K | 249 kPa |
| Half the space | 0.100 mol | **1.00 L** | 300 K | 249 kPa |
| Twice the Kelvin temperature | 0.100 mol | 2.00 L | **600 K** | 249 kPa |

(Values are rounded, which is why doubling 125 shows as 249.)

- **More particles** means more hits.
- **Less space** means each particle reaches a wall more often.
- **Higher temperature** means faster particles, which hit more often and harder.

One equation holds all four rows. It is the **ideal gas law**:

$$
PV = nRT
$$

$R = 8.314 \ \dfrac{\text{L·kPa}}{\text{mol·K}}$ is a fixed number that makes these units agree. So use **kPa, L, mol, and K**. To get kelvin, add 273 to the Celsius temperature.

Check the first row: $P = \dfrac{0.100 \times 8.314 \times 300}{2.00} = 125$ kPa.

Notice that **molar mass appears nowhere** in this equation. An "ideal" gas is a model in which particles take up no space and do not attract each other.

#### C. Mixtures: each gas presses on its own

**Concrete case.** A 2.00 L box at 300 K holds 0.080 mol of N₂ and 0.020 mol of O₂. Each gas spreads through the **whole box**, so apply $PV = nRT$ to each one separately.

```mermaid
flowchart TD
    B["One box: 2.00 L at 300 K"]
    B --> N["N2: 0.080 mol fills all 2.00 L"]
    B --> O["O2: 0.020 mol fills all 2.00 L"]
    N --> PN["N2 alone presses 99.8 kPa"]
    O --> PO["O2 alone presses 24.9 kPa"]
    PN --> T["Total pressure: 124.7 kPa"]
    PO --> T
```

The pressure one gas contributes is its **partial pressure**, written $p$. The total is the sum:

$$
p_i = \frac{n_iRT}{V} \qquad P_{\text{total}} = p_1 + p_2 + \dots
$$

The small $i$ means "one particular gas." N₂ is 0.080 of 0.100 total moles, or 80%, and it supplies 80% of the pressure. So **share of the moles = share of the pressure**. This assumes the gases do not react with each other.

#### D. Where the models break

**Gas law.** It works well at low pressure and at temperatures far above where the gas turns liquid. It fails at **high pressure** and **low temperature**.

| What the ideal model ignores | When it matters | Effect on real pressure |
| --- | --- | --- |
| Attractions between particles | Low temperature, crowded gas | Tends to be **lower** than predicted |
| Space the particles themselves occupy | Very high pressure | Tends to be **higher** than predicted |

For example, 1.00 mol of CO₂ in 1.00 L at 300 K should give about 2490 kPa by $PV = nRT$. The real value is about 2200 kPa, because CO₂ molecules attract one another. Cool a gas enough and it condenses into a liquid, where the gas law no longer applies at all.

**Solutions.** Volumes of dilute water solutions add almost exactly, and we assume that here. Some liquids do not: 50 mL of ethanol plus 50 mL of water gives only about 96 mL. Molarity also shifts slightly with temperature, because liquids expand when warmed.

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1: dilution

**Problem:** You take 25.0 mL of 2.00 M glucose and add water to a total of 200.0 mL. Find the new concentration.

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Convert volumes | 0.0250 L and 0.2000 L | M means moles per **liter** |
| 2. Count solute | $2.00 \times 0.0250 = 0.0500$ mol | Count before anything changes |
| 3. Apply the invariant | still 0.0500 mol | Only water was added |
| 4. Divide by new space | $0.0500 \div 0.2000 = 0.250$ M | Concentration is moles per liter |
| 5. Sanity check | $2.00 \div 8 = 0.250$ ✓ | 8 times the volume gives one eighth the concentration |

> [!question] Faded Step  
> 50.0 mL of 0.600 M sugar solution is diluted to 300.0 mL. Volumes in liters are 0.0500 L and 0.3000 L.  
> Moles of sugar = ______ . New concentration = ______ .

> [!check]- Answer & Why  
> Moles $= 0.600 \times 0.0500 = 0.0300$ mol. New concentration $= 0.0300 \div 0.3000 = 0.100$ M.  
> **Why:** water adds space but no sugar. The volume became 6 times larger, so the concentration became one sixth.

#### Worked Example 2: mixing two solutions

**Problem:** Mix 100 mL of 0.30 M NaCl with 200 mL of 0.60 M NaCl.

1. **Count each source**, because moles can be added: $0.30 \times 0.100 = 0.030$ mol and $0.60 \times 0.200 = 0.120$ mol.
2. **Add the moles:** 0.150 mol.
3. **Add the volumes** (dilute-solution assumption): 0.300 L.
4. **Divide:** $0.150 \div 0.300 = 0.50$ M.

The answer is **not** the plain average, 0.45 M. The stronger solution supplied more volume, so the result sits closer to 0.60 M.

#### Worked Example 3: a gas mixture, then compression

**Problem:** A 5.00 L container at 300 K holds 1.00 g of He (4.00 g/mol) and 8.00 g of O₂ (32.0 g/mol). Find the pressures. Then compress to 2.00 L at the same temperature.

1. **Convert grams to moles**, because pressure depends on particle count: He is $1.00 \div 4.00 = 0.250$ mol, and O₂ is $8.00 \div 32.0 = 0.250$ mol.
2. **Treat each gas alone:** $p = \dfrac{0.250 \times 8.314 \times 300}{5.00} = 125$ kPa for He, and the same for O₂.
3. **Add:** $P_{\text{total}} = 249$ kPa.
4. **Compress:** $n$, $R$, and $T$ are unchanged, so the product $pV$ is unchanged and $p_1V_1 = p_2V_2$.
5. **Solve for each gas:** $p_2 = 125 \times \dfrac{5.00}{2.00} = 312$ kPa. The total is 624 kPa (using unrounded values).

Eight times the mass of O₂ gave **exactly the same** partial pressure as the He.

> [!question] Faded Step  
> A 4.00 L container at 300 K holds 2.80 g of N₂ (28.0 g/mol) and 0.600 g of H₂ (2.00 g/mol). Assume they do not react.  
> Given: N₂ is 0.100 mol. Find the moles of H₂, both partial pressures, and the total.

> [!check]- Answer & Why  
> H₂ is $0.600 \div 2.00 = 0.300$ mol.  
> $p_{N_2} = \dfrac{0.100 \times 8.314 \times 300}{4.00} = 62.4$ kPa.  
> $p_{H_2} = \dfrac{0.300 \times 8.314 \times 300}{4.00} = 187$ kPa.  
> Total $= 249$ kPa.  
> **Why:** H₂ has less mass here but three times as many molecules, so it supplies three times the pressure.

#### Misconception Repair 1: "Diluting reduces the moles of solute"

**It does not.** The solute has nowhere to go when you pour water in. What falls is the moles **per liter**. Compare three actions on one beaker:

| Action | Moles of solute in the beaker | Concentration |
| --- | --- | --- |
| Add water | Same | Down |
| Pour some solution out | Down | Same |
| Evaporate some water (solute stays dissolved) | Same | Up |

#### Misconception Repair 2: "Heavier molecules exert more partial pressure"

Compare equal numbers of H₂ and O₂ molecules in equal boxes at equal $T$.

Equal temperature means equal **average kinetic energy**, $\tfrac12 mv^2$, where $m$ is mass and $v$ is speed. An O₂ molecule has 16 times the mass, so its $v^2$ must be 16 times smaller. Its typical speed is therefore 4 times smaller.

| Per molecule, compared with H₂ | H₂ | O₂ |
| --- | --- | --- |
| Mass | 1 | 16 |
| Typical speed | 1 | 1/4 |
| Wall hits per second (slower means fewer) | 1 | 1/4 |
| Push per hit (depends on mass × speed) | 1 | $16 \times \tfrac14 = 4$ |
| **Pressure: hits × push** | **1** | $\tfrac14 \times 4 = $ **1** |

O₂ hits harder but less often. Mass matters only when you convert **grams into moles**.

### Exit Check (Production & Transfer)

Answer from memory, in writing, before opening any key.

> [!question] 1. Explain the cause  
> A gas is squeezed to half its volume at constant temperature. A solution is diluted to double its volume. Using particles, explain what happens to the pressure and the concentration, and name what stays fixed in both cases.

> [!check]- Answer & Why  
> The **number of solute or gas particles** stays fixed in both cases.
>
> - **Gas:** the same particles occupy half the space, so they hit each patch of wall twice as often. Their speed is unchanged because $T$ is unchanged. Pressure doubles.
> - **Solution:** the same solute particles occupy twice the space, so each liter holds half as many. Concentration halves.
>
> If your answer said particles were created, destroyed, or sped up, revisit the invariant.

> [!question] 2. Connected flasks  
> A 2.00 L flask holds He at 150 kPa. A 3.00 L flask holds Ar at 100 kPa. Both are at the same temperature. A valve between them is opened (ignore the tube's volume, and keep the temperature constant).  
> a) Find each partial pressure and the total.  
> b) Which gas has more moles? Which has more mass? (He is 4.00 g/mol and Ar is 39.9 g/mol.)

> [!check]- Answer & Why  
> a) Each gas now spreads through $2.00 + 3.00 = 5.00$ L.  
> $p_{He} = 150 \times \dfrac{2.00}{5.00} = 60.0$ kPa.  
> $p_{Ar} = 100 \times \dfrac{3.00}{5.00} = 60.0$ kPa.  
> Total $= 120$ kPa.  
> **Why:** each gas keeps its own moles and temperature, so its own $pV$ is unchanged.
>
> b) The **moles are equal**, because the partial pressures are equal in the same $V$ and $T$. Argon has about **10 times more mass**, because each mole of it weighs about 10 times as much.

> [!question] 3. New situation: ions in a mixture  
> Mix 40.0 mL of 0.500 M CaCl₂ with 60.0 mL of 0.200 M NaCl. Both separate completely into ions in water, and nothing solid forms. Find the concentration of Cl⁻.

> [!check]- Answer & Why
>
> - From CaCl₂: $0.500 \times 0.0400 = 0.0200$ mol of CaCl₂. Each unit releases **2** Cl⁻, giving 0.0400 mol.
> - From NaCl: $0.200 \times 0.0600 = 0.0120$ mol of NaCl, giving 0.0120 mol of Cl⁻.
> - Total: 0.0520 mol in 0.1000 L, so **0.520 M**.
>
> **Why:** count the particles you were asked about, using the formula's mole ratio, then divide by the total volume.  
> **Charge check:** Na⁺ is 0.120 M and Ca²⁺ is 0.200 M. Positive charge is $0.120 + 2(0.200) = 0.520$, which matches the negative charge from Cl⁻.

> [!question] 4. Judge the model  
> A classmate uses $PV = nRT$ for a gas that is highly compressed and cooled almost to the point of turning liquid. Should the result be trusted? Why?

> [!check]- Answer & Why  
> **No, not as an accurate value.** The crowded, slow particles feel each other's attractions, and their own size takes up a noticeable part of the space. The ideal model ignores both. Near condensation, the real pressure is typically lower than predicted. If liquid forms, some particles are no longer in the gas at all.

### Retention Anchors

**Core primitives**

| Idea | Relation | Say it in words |
| --- | --- | --- |
| Molarity | $c = n/V$ | Moles of solute per liter of solution |
| Dilution | $c_1V_1 = c_2V_2$ | Same solute, new space |
| Ideal gas | $PV = nRT$ | Particle count, space, and temperature set pressure |
| Partial pressure | $p_i = n_iRT/V$ | Each gas acts as if it had the box to itself |
| Total pressure | $P = \sum p_i$ | Add the separate pushes ($\sum$ means "add them all") |

**Causal edges**

- Add solvent → same solute, more space → lower concentration.
- Compress a gas at fixed $T$ → more wall hits → higher pressure.
- Raise $T$ at fixed $V$ → faster particles → higher pressure.
- Equal moles of gas at equal $T$ and $V$ → equal pressure, whatever the molar mass.

**Boundary conditions**

- $PV = nRT$ needs kelvin, and it fails at high pressure and low temperature.
- $c_1V_1 = c_2V_2$ applies when the amount of solute is unchanged, so no reaction and nothing removed.
- Adding volumes is an approximation that is good for dilute water solutions.

**One habit:** count the particles first, then divide by the space they occupy.
