## Chapter 8 Synthesis: Intermolecular Forces, Bulk Properties, and the Integrated Capstone

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    F["Chemical formula"] --> VE["Valence electron count"]
    F --> MM["Molar mass"]
    F --> EC["Total electrons and molecular size"]

    VE --> LS["Lewis structure"]
    LS --> SH["Electron domains and 3D shape"]
    SH --> POL["Bond dipoles plus symmetry give molecular polarity"]

    EC --> PZ["Polarizability and contact area"]
    PZ --> LDF["London dispersion, in every substance"]
    POL --> DD["Dipole-dipole, needs a net dipole"]
    LS --> HB["Hydrogen bond, needs H on N, O or F plus a lone pair on N, O or F"]
    F --> ION["Ions present"]
    ION --> IDP["Ion-dipole, with a polar solvent"]
    ION --> II["Ion-ion lattice attraction"]

    LDF --> TOT["Total attraction between particles"]
    DD --> TOT
    HB --> TOT
    II --> TOT
    TOT --> BP["Boiling point and melting point"]
    TOT --> SOL["Solubility: old attractions traded for new"]
    IDP --> SOL

    MM --> MOL["Mass to moles"]
    EQ["Balanced equation"] --> LR["Moles divided by coefficient gives limiting reagent"]
    MOL --> LR
    LR --> TY["Theoretical yield"]
    TY --> PY["Percent yield"]

    BP --> SEP["Which product condenses or distils first"]
    PY --> AUD["Audit atoms, charge and mass"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure mode |
| --- | --- | --- | --- |
| **A:** intermolecular attraction / **B:** covalent bond | Boiling, melting or evaporating a molecular substance | A reaction changes which atoms are connected | Claiming that boiling water produces $H_2$ and $O_2$ |
| **A:** bond polarity / **B:** molecular polarity | Asking how one bond shares its electrons ($\Delta EN$) | Predicting forces between whole molecules (shape and vector sum) | Calling $CO_2$ or $CCl_4$ polar |
| **A:** dispersion / **B:** dipole–dipole | Comparing molecules with very different electron counts or contact areas | Comparing molecules of similar size where one has a net dipole | Assuming any polar molecule outboils any nonpolar one |
| **A:** dipole–dipole / **B:** hydrogen bond | A net dipole exists but no H sits on N, O or F | A donor H on N, O or F meets a lone pair on N, O or F | Counting a C–H hydrogen as a donor |
| **A:** hydrogen bond acceptor only / **B:** donor and acceptor | An N, O or F lone pair but no N/O/F–H (ethers, aldehydes) | Both features are present (alcohols, water) | Saying an ether cannot hydrogen-bond to water, or that pure ether hydrogen-bonds to itself |
| **A:** ion–ion / **B:** ion–dipole | Ions attract ions, as in a solid lattice | Ions attract the oppositely charged end of polar solvent molecules | Using ion–dipole to explain the melting point of dry NaCl |
| **A:** formula units / **B:** ions | The question asks for moles of compound | The question asks for particles in solution | Reporting 1 mol of particles for 1 mol of $CaCl_2$ |
| **A:** mass supplied / **B:** moles ÷ coefficient | Recording what was weighed out | Deciding the limiting reagent | Picking the smaller mass as limiting |

### Interleaved Practice Set

> [!question] Problem 1: One product, three boiling points  
> A reactor makes ammonia: $N_2 + 3H_2 \rightarrow 2NH_3$. It is charged with $28.0\ g$ of $N_2$ and $9.00\ g$ of $H_2$, and $25.5\ g$ of $NH_3$ is collected.
>
> 1. Find the limiting reagent and the percent yield.
> 2. The exit gas is cooled. Explain which of $N_2$, $H_2$ and $NH_3$ liquefies first.

> [!check]- Answer & Why  
> **Limiting reagent**
>
> $$
> n_{N_2} = \frac{28.0}{28.02} = 0.999\ mol \qquad n_{H_2} = \frac{9.00}{2.016} = 4.46\ mol
> $$
>
> Divide by the coefficients: $N_2$ gives $0.999/1 = 0.999$ and $H_2$ gives $4.46/3 = 1.49$. **$N_2$ is limiting.**
>
> **Yield**
>
> $$
> m_{NH_3,\,theo} = 0.999 \times 2 \times 17.03 = 34.0\ g
> $$
>
>
>
> $$
> \%\ yield = \frac{25.5}{34.0} \times 100 = 74.9\%
> $$
>
> **Mass audit:** $H_2$ consumed is $3 \times 0.999 \times 2.016 = 6.04\ g$, which is no more than the $9.00\ g$ supplied. Then $28.0 + 6.04 = 34.0\ g$, matching the theoretical product.
>
> **Condensation:** $NH_3$ liquefies first. It has a net dipole and an N–H donor with a lone-pair acceptor, so it hydrogen-bonds. $N_2$ and $H_2$ are nonpolar and have only dispersion, so they need far lower temperatures.

> [!question] Problem 2: Same size, different behaviour  
> Rank these from lowest to highest boiling point and justify each step: ethanol ($CH_3CH_2OH$), propane ($CH_3CH_2CH_3$), acetaldehyde ($CH_3CHO$), dimethyl ether ($CH_3OCH_3$).

> [!check]- Answer & Why
>
> $$
> \text{propane} < \text{dimethyl ether} < \text{acetaldehyde} < \text{ethanol}
> $$
>
> The boiling points are about $-42$, $-25$, $20$ and $78\ ^\circ C$.
>
> - **Size check first:** the electron counts are 26, 26, 24 and 26. Dispersion is similar in all four, so it cannot decide the order.
> - **Propane:** essentially nonpolar, so dispersion is nearly all it has.
> - **Dimethyl ether:** bent at O, so the C–O dipoles do not cancel. It adds a modest dipole–dipole attraction.
> - **Acetaldehyde:** the polar $C{=}O$ bond gives a larger dipole. Its H atoms are all on carbon, so it has no donor.
> - **Ethanol:** the O–H group supplies both donor and acceptor, so it hydrogen-bonds.
>
> Ethanol and dimethyl ether share the formula $C_2H_6O$. The formula fixes the molar mass, but the **connectivity** fixes the forces.

> [!question] Problem 3: Counting what is in the beaker  
> $5.55\ g$ of $CaCl_2$ dissolves completely in water.
>
> 1. How many ions are released?
> 2. Which end of a water molecule faces each ion?
> 3. Why does no covalent bond in water break during this process?

> [!check]- Answer & Why  
> **Ion count**
>
> $$
> n_{CaCl_2} = \frac{5.55}{110.98} = 0.0500\ mol
> $$
>
> Each formula unit gives one $Ca^{2+}$ and two $Cl^-$, so there are $0.150\ mol$ of ions:
>
> $$
> 0.150 \times 6.022 \times 10^{23} = 9.03 \times 10^{22}\ \text{ions}
> $$
>
> **Orientation:** the $\delta^-$ oxygen faces $Ca^{2+}$, and a $\delta^+$ hydrogen faces $Cl^-$.
>
> **Bonds:** dissolving separates ions from the lattice and rearranges the attractions between water molecules. The new ion–dipole attractions help pay for those losses. The water molecules stay intact as $H_2O$.
>
> **Charge audit:** $(+2) + 2(-1) = 0$.

> [!question] Problem 4: Find the flaw  
> A student argues: "$NF_3$ has far more electrons than $NH_3$, and F is more electronegative than H. So $NF_3$ has stronger attractions and the higher boiling point." Measured values are $-129\ ^\circ C$ for $NF_3$ and $-33\ ^\circ C$ for $NH_3$. Repair the argument.

> [!check]- Answer & Why
>
> - **Structure:** both molecules have four electron domains on N (three bonds, one lone pair) and are trigonal pyramidal.
> - **Polarity:** in $NH_3$ the bond dipoles point toward N and reinforce the lone pair. In $NF_3$ they point toward F and oppose it. $NF_3$ therefore has only a small net dipole, despite very polar bonds.
> - **Hydrogen bonding:** $NH_3$ has N–H donors. $NF_3$ has no H, so it has no donor.
> - **Dispersion:** $NF_3$ does have more (34 electrons against 10), but here it is not enough to outweigh the hydrogen bonding in $NH_3$.
>
> **Repair:** the "larger electron count wins" shortcut is a heuristic. Check for hydrogen bonding before applying it.

### Novel Transfer Challenge

> [!question] Making antifreeze  
> Ethylene oxide, $C_2H_4O$ (a three-membered ring of two $CH_2$ groups and one O), reacts with water to give ethylene glycol, $HOCH_2CH_2OH$:
>
> $$
> C_2H_4O + H_2O \rightarrow C_2H_6O_2
> $$
>
> A batch uses $22.0\ g$ of ethylene oxide and $12.0\ g$ of water, and yields $27.9\ g$ of glycol.
>
> 1. Find the limiting reagent and the percent yield.
> 2. How many valence electrons does glycol have, and what is the shape at each O?
> 3. Ethylene oxide boils at $11\ ^\circ C$, water at $100\ ^\circ C$ and glycol at $197\ ^\circ C$. Explain the order.
> 4. The product mixture is distilled. What comes off first, and why does glycol mix so well with water?

> [!check]- Answer & Why  
> **1. Stoichiometry**
>
> $$
> n_{C_2H_4O} = \frac{22.0}{44.05} = 0.499\ mol \qquad n_{H_2O} = \frac{12.0}{18.02} = 0.666\ mol
> $$
>
> Both coefficients are 1, so **ethylene oxide is limiting**, even though it has the larger mass.
>
> $$
> m_{theo} = 0.499 \times 62.07 = 31.0\ g \qquad \%\ yield = \frac{27.9}{31.0} \times 100 = 90.0\%
> $$
>
> **Mass audit:** water consumed is $0.499 \times 18.02 = 9.00\ g$, leaving $3.00\ g$ unreacted. Then $22.0 + 9.00 = 31.0\ g$.
>
> **2. Structure**
>
> Valence electrons are $2(4) + 6(1) + 2(6) = 26$. Each O has two bonds and two lone pairs, giving four domains and a **bent** shape.
>
> **3. Boiling points**
>
> - **Ethylene oxide:** polar, with dipole–dipole and dispersion. It has no O–H, so it cannot hydrogen-bond to itself.
> - **Water:** hydrogen-bonds extensively, with 2 donors and 2 lone pairs per molecule.
> - **Glycol:** has two O–H groups, so it can form several hydrogen bonds. It also has many more electrons than water (34 against 10), so its dispersion is much stronger.
>
> **4. Separation and mixing**
>
> The leftover water distils first because it needs less energy to separate its molecules than glycol does. Glycol mixes well with water because both can donate and accept hydrogen bonds, so the attractions lost on mixing are largely replaced.
