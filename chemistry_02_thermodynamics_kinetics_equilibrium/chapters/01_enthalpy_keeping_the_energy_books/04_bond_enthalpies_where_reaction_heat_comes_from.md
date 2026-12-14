## Bond Enthalpies: Where Reaction Heat Comes From

### Advance Organizer

**Where you are.** Chapter 1 is "keeping the energy books." In the last unit you wrote equations like $\text{H}_2 + \text{Cl}_2 \to 2\,\text{HCl}$, $\Delta H = -184$ kJ, and read the sign. A negative $\Delta H$ means heat leaves the reaction (exothermic), and a positive one means heat enters (endothermic). That number was handed to you. This unit shows where it comes from inside the molecules.

**Two refreshers.**

- ch01.it03: $\Delta H$ is heat exchanged at constant pressure, and it scales with the coefficients.
- ch00.it01: a *bond* is the strong attraction holding atoms together inside one particle. Attractions *between* particles are separate and weaker.

**Three new ideas.**

1. Breaking a bond absorbs energy, and forming a bond releases it.
2. *Average bond enthalpy* is a table value for each type of bond.
3. $\Delta H \approx \Sigma(\text{bonds broken}) - \Sigma(\text{bonds formed})$.

**Problem solved.** You will estimate $\Delta H$ for a gas-phase reaction you have never seen, using only drawn structures and a table, and explain its sign as a net trade of bonds.

> [!question] Entry Prediction  
> In $\text{H}_2 + \text{Cl}_2 \to 2\,\text{HCl}$ (all gases), one H–H bond and one Cl–Cl bond disappear and two H–Cl bonds appear. The surroundings warm up. Commit to answers before reading on.
>
> 1. Does breaking a bond absorb energy or release it?
> 2. What must be true about *forming* the two H–Cl bonds for the surroundings to end up warmer?

> [!check]- Answer & Why  
> **Breaking absorbs energy.** Forming the two H–Cl bonds must release *more* energy than breaking H–H and Cl–Cl absorbed. Atoms in a bond sit in a potential-energy "valley" because they attract each other. Pulling them apart lifts them out of the valley, and the energy comes from the surroundings. Letting atoms fall back into a valley turns that potential energy into kinetic energy of the particles. That motion is heat (the particle-scale picture from ch00.it04). The surroundings warm only if the payout from forming exceeds the cost of breaking. If you predicted that breaking releases energy, check it against the valley picture: lifting something out of a valley cannot give energy back.

### Concrete-to-Abstract Model

**Concrete case: two magnets.** Your muscles do work to pull two snapped-together magnets apart. Let go, and they snap back with a click. The energy you spent comes back as sound and a tiny bit of warmth. Pulling apart costs energy, and falling together releases it, in equal amounts.

**Same story for atoms.** H and Cl atoms attract strongly. Separating one mole of H–Cl bonds in gas-phase molecules takes about 431 kJ, and forming them releases that same 431 kJ. That table value is a **bond enthalpy**, and it is always positive. It is quoted per mole of bonds, in kJ/mol.

**Why "average."** A C–H bond in methane is not exactly as strong as a C–H bond in ethanol, because neighboring atoms nudge it. Tables therefore list an **average bond enthalpy** over many molecules. This is why every answer in this unit is an *estimate*.

**Structural diagram.** Energy bookkeeping for $\text{H}_2 + \text{Cl}_2 \to 2\,\text{HCl}$:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 580 275" role="img" aria-labelledby="bt1" font-family="sans-serif" font-size="13">  
<title id="bt1">Energy staircase for H2 + Cl2 to 2 HCl: bonds broken cost 678 kJ, bonds formed return 862 kJ, net minus 184 kJ (svg_diagram)</title>  
<g stroke="currentColor" fill="none" stroke-width="2">  
<line x1="30" y1="200" x2="150" y2="200" />  
<line x1="230" y1="40" x2="350" y2="40" />  
<line x1="360" y1="243" x2="540" y2="243" />  
<line x1="190" y1="198" x2="190" y2="44" marker-end="url(#ah)" />  
<line x1="380" y1="44" x2="380" y2="240" marker-end="url(#ah)" />  
<line x1="150" y1="200" x2="560" y2="200" stroke-dasharray="4 4" stroke-width="1" />  
<line x1="520" y1="202" x2="520" y2="240" marker-end="url(#ah)" />  
</g>  
<g fill="currentColor">  
<text x="90" y="220" text-anchor="middle">H₂ + Cl₂</text>  
<text x="90" y="236" text-anchor="middle">(intact molecules)</text>  
<text x="290" y="28" text-anchor="middle">separate H and Cl atoms (gas)</text>  
<text x="200" y="110">break H–H: +436</text>  
<text x="200" y="126">break Cl–Cl: +242</text>  
<text x="200" y="142">= +678 kJ in</text>  
<text x="392" y="110">form 2 H–Cl:</text>  
<text x="392" y="126">2 × 431 = 862 kJ out</text>  
<text x="450" y="263" text-anchor="middle">2 HCl</text>  
<text x="510" y="190" text-anchor="end">net ΔH ≈ −184 kJ</text>  
</g>  
</svg>

**Reading it.** The up-arrow is the cost of breaking, and the down-arrow is the payout from forming. The net is the gap between the starting level and the ending level. The all-atoms stop is an accounting device, because real molecules do not fully fall apart mid-reaction. The bookkeeping still works, because any bond present on *both* sides is paid for and repaid, so it cancels. You only count bonds that change.

**Invariant.** With every bond enthalpy $E$ taken as a positive number:

$$
\Delta H \approx \sum E_{\text{bonds broken}} - \sum E_{\text{bonds formed}}
$$

This is "energy in minus energy out." A negative result means the payout wins and the reaction is exothermic.

**Table (approximate averages, kJ/mol, gas phase)**

| Bond | $E$ | Bond | $E$ | Bond | $E$ |
| --- | --- | --- | --- | --- | --- |
| H–H | 436 | C–H | 413 | C–C | 347 |
| Cl–Cl | 242 | O–H | 463 | C=C | 614 |
| Br–Br | 193 | N–H | 391 | C=O (in CO₂) | 799 |
| O=O | 498 | H–Cl | 431 | N≡N | 945 |
|  |  | H–Br | 366 |  |  |

### Worked -> Faded Practice + Misconception Repair

**Worked example: methane burning.** Estimate $\Delta H$ for $\text{CH}_4 + 2\,\text{O}_2 \to \text{CO}_2 + 2\,\text{H}_2\text{O}$, with all species as gases.

1. **Draw the structures.** Bonds are only visible once you draw them: H–C(–H)(–H)–H, O=O, O=C=O, and H–O–H. Skipping this step is the most common cause of miscounts.
2. **Ledger of bonds broken.** All reactant bonds disappear here, since each atom changes partners.

| Bond | Count | $E$ each | Total |
| --- | --- | --- | --- |
| C–H | 4 | 413 | 1652 |
| O=O | 2 | 498 | 996 |
|  |  | **Sum in** | **2648** |

3. **Ledger of bonds formed.** One CO₂ has 2 C=O bonds, and 2 H₂O have $2 \times 2 = 4$ O–H bonds. The coefficients are mole ratios, so they multiply bond counts.

| Bond | Count | $E$ each | Total |
| --- | --- | --- | --- |
| C=O | 2 | 799 | 1598 |
| O–H | 4 | 463 | 1852 |
|  |  | **Sum out** | **3450** |

4. **Subtract.** $\Delta H \approx 2648 - 3450 = -802$ kJ per mole of reaction as written.
5. **Interpret.** The payout (3450) exceeds the cost (2648), so the net is exothermic. Calorimetry gives about −802 kJ for this gas-phase version, so the estimate is excellent here.

**Faded step.** Estimate $\Delta H$ for $\text{H}_2 + \text{Br}_2 \to 2\,\text{HBr}$. The broken side is done: $436 + 193 = 629$ kJ in.

> [!question] Faded Step  
> Complete the formed side, subtract, and state the sign's meaning in words.

> [!check]- Answer & Why  
> Two H–Br bonds form: $2 \times 366 = 732$ kJ out. $\Delta H \approx 629 - 732 = -103$ kJ. Exothermic, because forming two H–Br bonds pays out more than breaking H–H and Br–Br cost. Measured: about −104 kJ. The coefficient 2 in front of HBr is what makes the formed side $2 \times 366$ rather than $366$.

**Misconception 1: "Breaking a bond releases energy."** This feels natural because reactions "let go" of something. Refutation: a bond is a valley, and climbing out costs energy (the magnets again). Every reaction that releases heat does so because *forming* bonds pays out more than *breaking* bonds cost.

> [!question] Misconception 2 Check  
> A student says: "The heat of combustion is stored in the fuel, so burning hydrogen should release the same heat per mole of H₂ whatever it burns with." Test it. Estimate $\Delta H$ for $2\,\text{H}_2 + \text{O}_2 \to 2\,\text{H}_2\text{O}$ (gas) and for $\text{H}_2 + \text{Cl}_2 \to 2\,\text{HCl}$ (computed earlier), and compare heat *per mole of H₂*.

> [!check]- Answer & Why  
> For $2\,\text{H}_2 + \text{O}_2 \to 2\,\text{H}_2\text{O}$: in $= 2(436) + 498 = 1370$; out $= 4(463) = 1852$; $\Delta H \approx -482$ kJ, which is −241 kJ per mole of H₂. For $\text{H}_2 + \text{Cl}_2$ it is −184 kJ per mole of H₂. The same fuel gives different heat because the product bonds differ (O–H versus H–Cl) and so does the partner's cost to break (O=O versus Cl–Cl). Heat comes from the *net trade* of old bonds for new ones, not from the fuel alone.

**Boundary conditions.**

- **Gas phase only.** The table ignores attractions *between* molecules. Our methane answer assumed gaseous water. Measured with liquid water the value is about −890 kJ, because condensing releases extra energy that the bond method cannot see.
- **Averages.** C=O is about 799 in CO₂ but about 745 in many other molecules, so errors of 5–10% are normal.
- **Energy ledger versus speed.** $\Delta H$ answers "how much energy ends up released?", never "how fast?" Methane and air sit unburnt until a spark breaks some bonds (the entry fee). This is a first look at **kinetic control** (the *fastest* route wins) versus **thermodynamic control** (the system settles into the *most stable* outcome). Later chapters develop both, and add a second ledger to the energy one. [Preview only]

### Exit Check (Production & Transfer)

> [!question] Exit 1: Causal Explanation  
> The N≡N bond (945 kJ/mol) is one of the strongest known. For $\text{N}_2 + 3\,\text{H}_2 \to 2\,\text{NH}_3$ (gases), estimate $\Delta H$, then explain how the reaction can release heat despite breaking such a bond.

> [!check]- Answer & Why  
> In: $945 + 3(436) = 2253$. Out: 2 NH₃ × 3 N–H each $= 6(391) = 2346$. $\Delta H \approx 2253 - 2346 = -93$ kJ (measured about −92). Breaking N≡N is very costly, but the reaction also forms *six* N–H bonds, and the payout slightly exceeds all of the cost. Strength of one bond does not decide the sign. The *total* ledger does.

> [!question] Exit 2: Novel Application  
> Estimate $\Delta H$ for $\text{H}_2\text{C{=}CH}_2 + \text{H}_2 \to \text{H}_3\text{C–CH}_3$ (gases). Draw the structures first, count only the bonds that change, and state the sign's meaning.

> [!check]- Answer & Why  
> Changed bonds: broken C=C (614) and H–H (436), so in $= 1050$. Formed: one C–C (347) and two new C–H ($2 \times 413 = 826$), so out $= 1173$. $\Delta H \approx 1050 - 1173 = -123$ kJ, exothermic because the payout exceeds the cost. Measured is about −136, so the estimate is about 10% off. This shows the average-value limit. The four C–H bonds already in ethene appear on both sides and cancel, so you skip them.

> [!question] Exit 3: Boundary Reasoning  
> Your bond-table estimate for methane burning was −802 kJ, yet a lab calorimeter reads about −890 kJ when the water is collected as liquid. Separately, a methane–air mixture at room temperature does not burn until a spark. Explain each observation without contradicting the estimate.

> [!check]- Answer & Why  
> Liquid water: the bond method assumes gas-phase molecules and ignores attractions between molecules. Forming liquid water releases extra energy as those attractions form, so the measured heat is larger (more negative). Spark: $\Delta H$ is the net energy ledger and says nothing about speed. Bonds must be broken first, and the spark supplies that starting energy. Once the reaction is under way, its own released heat keeps it going. The estimate describes *how much* energy, and the spark question is about *how fast*.

### Retention Anchors

**Core primitives**

- Bond enthalpy: kJ per mole to break one type of bond in gas-phase molecules. It is positive, and the same amount is released when the bond forms.
- Estimate: $\Delta H \approx \sum E_{\text{broken}} - \sum E_{\text{formed}}$.

**Causal edges**

- Atoms in a bond sit in a potential-energy valley, so breaking absorbs energy and forming releases it.
- Net sign: formed sum > broken sum gives negative $\Delta H$ (exothermic).
- Heat depends on the full trade of bonds, including the partner reactant and product bonds, never on the fuel alone.

**Boundary conditions**

- Average values give estimates only (errors of about 5–10% are typical).
- Gas phase only: attractions between molecules in liquids and solids are not captured.
- $\Delta H$ says how much energy, not how fast.

**Next Steps.** Next unit, ch01.it05, covers State Functions and Hess's Law in Enthalpy: Keeping the Energy Books. It will explain *why* adding up bond trades along an imagined path gives a trustworthy total.

**Related Topics.** Particles, Bonds, and Phases (ch00.it01), Energy, Temperature, and Heat at the Particle Scale (ch00.it04), Enthalpy and Thermochemical Equations (ch01.it03).
