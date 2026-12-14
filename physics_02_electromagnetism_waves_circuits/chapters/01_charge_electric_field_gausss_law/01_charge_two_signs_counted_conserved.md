## Charge: Two Signs, Counted & Conserved

### Advance Organizer

**Where this fits.** This course is about one quantity, electric charge, and what it does. Later chapters cover how charges act on each other across space, how they flow through circuits, how moving charges make magnetism, and how changing magnetism pushes charges around, which leads to light and other waves. Before any of that, we need the bookkeeping rules for charge itself.

**The problem this unit solves.** Suppose you know the charges on some objects before they interact. Can you predict the charges afterward without knowing the messy details of how they touched or rubbed? The answer is yes, because of three facts:

1. Charge comes in **two signs**, positive and negative.
2. Charge is **conserved**: it moves around but is not created or destroyed.
3. Charge is **quantized**: it comes in whole-number chunks of one smallest size, $e$.

**Prerequisite refresher (ch00.it01).** SI prefixes are powers of ten, such as nano ($10^{-9}$) and micro ($10^{-6}$), and every quantity needs a unit that makes the equation balance. We use both below.

---

> [!question] Entry Prediction  
> A balloon and a clump of your hair both start with no detectable charge. You rub them together. Afterward, the balloon measures **−4.0 nC** (nanocoulombs; "C" is the unit of charge, defined below). You have not measured the hair yet.
>
> Commit to answers before reading on:  
> (a) What do you predict the hair's charge is?  
> (b) What is the *combined* charge of balloon + hair after rubbing?  
> (c) Did the rubbing *make* the −4.0 nC, or did it move it from somewhere?
>
> > [!check]- Answer & Why  
> > (a) **+4.0 nC.** (b) **0**, the same as before. (c) It **moved**.
> >
> > If you guessed the hair is still 0, or that the total is −4.0 nC, you were treating the balloon as if it were alone. The balloon's −4.0 nC is a *surplus* that has to come from somewhere, and the only other thing in the system is the hair. The hair's matching **deficit** is +4.0 nC. The sections below explain why this works.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete (the balloon and the hair)

Rub a balloon on dry hair. Lift it away and your hair follows the balloon, and a few small paper scraps will jump to it. Something now differs about the balloon and the hair that was not there before. That something is **net charge**: an imbalance between two kinds of charge in the material.

**Pre-training: what is "charge"?** Charge is a property of some particles that decides how they push or pull on each other. All matter is built from atoms, and an atom has:

- a **nucleus** at the center, containing **protons** (charge $+e$) and neutrons (charge 0);
- **electrons** (charge $-e$) in the region around it.

Two kinds of charge exist, and we name them with signs. **Like signs push apart. Opposite signs pull together.** (Putting numbers on how strongly comes in a later unit.) Which kind is "positive" is a historical convention that goes back to Benjamin Franklin. The physics lies in the fact that the two kinds *oppose* each other.

> [!note] Defining the unit  
> The SI unit of charge is the **coulomb (C)**. The size of the proton's charge is
>
> $$
> e = 1.602\times10^{-19}\ \text{C}
> $$
>
> The electron's charge is $-e$. Because $e$ is tiny, static-electricity charges are usually quoted in nC ($10^{-9}$ C) or µC ($10^{-6}$ C).

#### Stage 2: Representational (the ledger)

An object's **net charge** is the signed total of everything in it:

$$
Q_{\text{net}} = (N_p - N_e)\,e
$$

where $N_p$ is the number of protons and $N_e$ the number of electrons. The diagram below uses **toy counts** (4 of each sign, not real numbers) to show what rubbing does.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 250" role="img" aria-labelledby="ledgerTitle" font-family="sans-serif" font-size="14" fill="currentColor">  
<title id="ledgerTitle">(svg_diagram) Toy charge ledger: two neutral objects before rubbing, two oppositely charged objects after, with two electrons moved from hair to balloon</title>  
<text x="20" y="22" font-weight="bold">BEFORE (toy counts)</text>  
<rect x="20" y="32" width="270" height="62" fill="none" stroke="currentColor" />  
<text x="30" y="52">Balloon: + + + + − − − −</text>  
<text x="30" y="80">Net = 4 − 4 = 0</text>  
<rect x="340" y="32" width="270" height="62" fill="none" stroke="currentColor" />  
<text x="350" y="52">Hair: + + + + − − − −</text>  
<text x="350" y="80">Net = 4 − 4 = 0</text>  
<text x="20" y="118">Total before = 0</text>  
<text x="190" y="148" font-weight="bold">rub: 2 electrons (− −) move from hair to balloon</text>  
<line x1="470" y1="130" x2="170" y2="130" stroke="currentColor" stroke-width="2" />  
<polygon points="170,130 180,125 180,135" fill="currentColor" />  
<text x="20" y="178" font-weight="bold">AFTER</text>  
<rect x="20" y="186" width="270" height="48" fill="none" stroke="currentColor" />  
<text x="30" y="206">Balloon: + + + + − − − − − −</text>  
<text x="30" y="226">Net = 4 − 6 = −2</text>  
<rect x="340" y="186" width="270" height="48" fill="none" stroke="currentColor" />  
<text x="350" y="206">Hair: + + + + − −</text>  
<text x="350" y="226">Net = 4 − 2 = +2</text>  
</svg>

Total after: $(-2)+(+2)=0$. The two net charges are equal and opposite, and the total is unchanged. The same story as a flow:

```mermaid
flowchart LR
  A["Balloon: neutral<br/>Q = 0"] --- R(("Rub"))
  B["Hair: neutral<br/>Q = 0"] --- R
  R -->|"n electrons move<br/>hair to balloon"| C["Balloon: Q = −n·e"]
  R -->|"n electrons leave"| D["Hair: Q = +n·e"]
  C --> T["Total: −ne + ne = 0<br/>unchanged"]
  D --> T
```

#### Worked Example: the real balloon

**Given.** Balloon and hair start neutral and form an isolated pair, meaning nothing else exchanges charge with them. After rubbing, $Q_{\text{balloon}}=-4.0\ \text{nC}$. Find the hair's charge and how many electrons moved.

**Step 1: Total before.** $Q_{\text{total}}=0+0=0$. *Why:* conservation is a statement about the total, so we need the total first.

**Step 2: Total after must equal total before.** $Q_{\text{balloon}}+Q_{\text{hair}}=0$, so

$$
Q_{\text{hair}}=0-(-4.0\ \text{nC})=+4.0\ \text{nC}.
$$

*Why:* if the total is fixed, one object's gain must be the other's loss.

**Step 3: Which way did stuff move?** The balloon became more negative, so it *gained* electrons. Electrons moved **hair → balloon**. *Why electrons and not protons:* protons are locked in nuclei, which rubbing cannot disturb, while outer electrons can be pulled off.

**Step 4: Count them.** Each electron carries $e$, so

$$
n=\frac{|\Delta Q|}{e}=\frac{4.0\times10^{-9}\ \text{C}}{1.602\times10^{-19}\ \text{C/electron}}\approx2.5\times10^{10}\ \text{electrons}.
$$

*Unit check:* C ÷ (C per electron) = electrons, a pure count. The units cancel as they should.

**Step 5: Sanity-scale it.** A small balloon has on the order of $10^{23}$ atoms [rough order-of-magnitude estimate]. About $10^{10}$ electrons moved, so roughly one atom in $10^{13}$ gave one up. That is a very tiny fraction.

#### Stage 3: Abstract rules

$$
\boxed{Q_{\text{total, isolated}}=\text{constant}}\qquad\boxed{Q=n\,e,\ \ n\in\{\dots,-2,-1,0,1,2,\dots\}}
$$

---

#### Faded Example 1 (one step removed)

A glass rod and a silk cloth start neutral and form an isolated pair. After rubbing, the rod has $+8.0$ nC. Silk takes electrons from glass in this pairing.

> [!question]  
> Find (a) the silk's charge and (b) the number of electrons that moved, with direction. Use $e = 1.602\times10^{-19}$ C.
>
> > [!check]- Answer & Why  
> > (a) Total before $=0$, so after $=0$: $Q_{\text{silk}}=-8.0$ nC.  
> > (b) $n=\dfrac{8.0\times10^{-9}}{1.602\times10^{-19}}\approx4.99\times10^{10}$ electrons, moving **rod → silk**.
> >
> > The rod ended positive because it *lost* electrons and now has more protons than electrons. The silk gained exactly those electrons. Nothing was created.

#### Faded Example 2 (two steps removed)

Three objects A, B, C start neutral and form an isolated system. After some rubbing, A has $-3.0$ nC and B has $+5.0$ nC.

> [!question]  
> What is C's charge? Write the conservation statement before you compute.
>
> > [!check]- Answer & Why  
> > Conservation: $Q_A+Q_B+Q_C=0$, so $-3.0+5.0+Q_C=0$ and $Q_C=-2.0$ nC.
> >
> > Conservation applies to *any* number of objects: the system total stays fixed. B's +5.0 nC deficit was balanced by A's and C's surpluses, a combined $-5.0$ nC.

#### Run it: counting electrons in code

> [!question]  
> Predict the three printed lines, then check your reasoning about scale.
>
> 
>
```python
e = 1.602e-19                 # coulombs per electron (magnitude)

def electrons(Q):             # Q in coulombs
    return abs(Q) / e

for Q_nC in (4.0, 8.0, 1e9):  # 1e9 nC = 1 C
    print(Q_nC, "nC ->", f"{electrons(Q_nC * 1e-9):.3e}", "electrons")
```
>
> > [!check]- Answer & Why
> >
> > 
> >
> > ```
> > 4.0 nC -> 2.497e+10 electrons
> > 8.0 nC -> 4.994e+10 electrons
> > 1000000000.0 nC -> 6.242e+18 electrons
> > ```
> >
> > The first two match the worked and faded examples. The third shows that **one coulomb is about $6.2\times10^{18}$ electrons**, an enormous charge compared with the nC-scale charges in rubbing experiments. The code multiplies by `1e-9` to convert nC to C before dividing, the same prefix scaling as in ch00.

---

### First-Principles Mechanism & Misconceptions

**Why rubbing moves charge, and why the total can't change.** Rubbing presses two materials into close contact, and some outer electrons are pulled from the material that holds them more loosely onto the material that holds them more tightly. Protons stay in their nuclei. The charge each particle carries never changes, so the total changes only if particles enter or leave the system. For an isolated system, none do.

**Boundary conditions (when the model applies).**

- **Conservation applies to the whole isolated system, not to each object.** The balloon's charge changed from 0 to −4.0 nC. That is fine, because the hair's changed by +4.0 nC.
- **Quantization is invisible at everyday scales.** One nC contains about $6\times10^9$ electrons, so adding or removing one electron changes the charge by about one part in six billion. Charge looks smooth to us, and in later units we will treat it as smooth. In a lab that counts single charges, it is not.
- **Free particles are seen in whole multiples of $e$.** Quarks, which are particles inside protons, carry $\pm\tfrac13 e$ or $\pm\tfrac23 e$, but they are never found alone. The charge of anything you can isolate is a whole multiple of $e$.
- **Net charge is conserved, though particle counts are not always.** In high-energy collisions, an electron and a positron (a particle like the electron but with charge $+e$) can appear together from energy. Charged particles are created, but the net charge created is $-e+e=0$.

#### Misconception 1: "Rubbing creates charge."

**Predict.** If rubbing *created* charge, what would you expect to measure on balloon + hair together afterward? **Nonzero** totals, and sometimes the same sign on both objects.

**Refute.** The measured result in every careful experiment is equal and opposite charges whose total is zero. A creation story has no reason to produce such a perfect cancellation, while a transfer story predicts it.

**Repair.** Rubbing **transfers** electrons that were already there. The ledger above shows the toy numbers: 8 positive and 8 negative tokens before, 8 and 8 after, only redistributed.

#### Misconception 2: "A neutral object contains no charges."

**Predict.** A neutral hair clump has 0 charge, so how many charged particles does it contain? Many students answer "none."

**Refute.** In the worked example, $2.5\times10^{10}$ electrons left the hair. They could not have been removed if they were not there. Neutral means the counts balance: $N_p=N_e$, so $Q_{\text{net}}=0$.

**Repair.** A neutral object contains vast numbers of *both* signs, in exact balance, and "charged" just means unbalanced. Net charge hides the presence of both. The charge in an everyday object cancels to zero, which is why you can touch things without noticing charges.

---

### Contrasting Cases

| Case | System | Before | After | Total change | What moved |
| --- | --- | --- | --- | --- | --- |
| 1. Balloon + hair | isolated pair | 0, 0 | −4.0 nC, +4.0 nC | **0** | $2.5\times10^{10}$ electrons hair → balloon |
| 2. Glass rod + silk | isolated pair | 0, 0 | +8.0 nC, −8.0 nC | **0** | $5.0\times10^{10}$ electrons rod → silk |
| 3. Three-object rub | isolated trio | 0, 0, 0 | −3, +5, −2 nC | **0** | electrons from B to A and C |
| 4. Pair production (limit of the idea) | electron + positron appear | 0 | $-e$ and $+e$ | **0** | charged particles created, net charge not |
| **Non-example:** balloon *alone* | the balloon only | 0 | −4.0 nC | **−4.0 nC** | not isolated: the hair was left out |

**What varies:** the materials, the sign each ends up with, the number of objects, and even whether particles are created. **What stays invariant:** the total for the isolated system, and every charge change is a whole number of $e$.

**The non-example matters.** Taking the balloon alone, the total went from 0 to −4.0 nC. That does not break conservation, because the system was drawn too small. Whenever a total seems to change, ask what is missing from the system.

**A second trap: sign is not size.** −5 nC is *more* charge, in magnitude, than +2 nC. The sign says which kind of imbalance, and the magnitude says how big.

---

### Exit Check (Unassisted Production)

> [!question]  
> **Mechanism recall.** In your own words and using electrons, explain in 2–3 sentences why the hair ends up *positive* when the balloon ends up *negative*, and why the hair's charge has the same magnitude as the balloon's.
>
> > [!check]- Answer & Why  
> > Rubbing moves electrons from the hair to the balloon. The balloon gains electrons, so it has more electrons than protons and is negative. The hair loses the same electrons, so it has more protons than electrons and is positive. Charge is conserved and the pair is isolated, so the hair's deficit equals the balloon's surplus, which gives equal magnitudes and opposite signs.

> [!question]  
> **Discrimination.** A neutral plastic ruler and a neutral cloth, forming an isolated pair, are rubbed together. Which of these reported outcomes could be real, and which could not? Give a reason for each.  
> (i) ruler $-2.0$ nC, cloth $+2.0$ nC  
> (ii) ruler $-2.0$ nC, cloth $+1.0$ nC  
> (iii) ruler $-2.0$ nC, cloth $-2.0$ nC  
> (iv) ruler $-2.4\times10^{-19}$ C, cloth $+2.4\times10^{-19}$ C
>
> > [!check]- Answer & Why  
> > Only **(i)** is possible.  
> > (ii) The total is $-1.0$ nC, not 0. Either charge leaked out of the pair (so it was not isolated) or the measurement is wrong.  
> > (iii) The total is $-4.0$ nC. It would require charge to be created.  
> > (iv) The total is zero, but $2.4\times10^{-19}$ C is $1.5\,e$, not a whole number of $e$, so it violates quantization. $2.4\times10^{-19}/1.602\times10^{-19}\approx1.5$.

> [!question]  
> **Novel transfer.** Two isolated spheres begin with X at $+5.0$ nC and Y at $-1.0$ nC. After some exchange of charge, Y measures $+2.0$ nC. Find (a) X's final charge and (b) how many electrons moved, and in which direction.
>
> > [!check]- Answer & Why  
> > (a) Total before: $+5.0+(-1.0)=+4.0$ nC, so after also $+4.0$ nC. Thus $Q_X=4.0-2.0=+2.0$ nC.  
> > (b) Y went from $-1.0$ to $+2.0$ nC, a change of $+3.0$ nC. Losing negative charge means losing electrons, so electrons moved **Y → X**. Check on X: it went from $+5.0$ to $+2.0$ nC, a change of $-3.0$ nC, which means it gained negative charge, consistent.  
> > $n=\dfrac{3.0\times10^{-9}}{1.602\times10^{-19}}\approx1.87\times10^{10}$ electrons.

> [!question]  
> **Spiral link (units and scaling, ch00.it01).** A static charge of $+2.5\ \mu$C is measured on a plastic sheet. (a) Convert it to coulombs and find how many electrons were removed. (b) Do a unit check on your formula. (c) By what factor is this larger than a $2.5$ nC charge?
>
> > [!check]- Answer & Why  
> > (a) $2.5\ \mu\text{C}=2.5\times10^{-6}$ C. Then  
> > $n=\dfrac{2.5\times10^{-6}}{1.602\times10^{-19}}\approx1.56\times10^{13}$ electrons. The sheet is positive, so these electrons *left* it.  
> > (b) C ÷ (C/electron) = electrons, a pure count.  
> > (c) $\mu$ is $10^{-6}$ and n is $10^{-9}$, so the ratio is $10^{-6}/10^{-9}=10^{3}$, a factor of **1000**. Charge scales linearly with the number of electrons moved.

---

### Retention Anchors

**Lean primitives**

- Two signs: protons $+e$, electrons $-e$. Like signs push apart and opposite signs pull together.
- $Q_{\text{net}}=(N_p-N_e)\,e$. Neutral means balanced, not empty.
- $Q=n\,e$, with $n$ a whole number. Number of electrons moved: $n=|\Delta Q|/e$, with $e=1.602\times10^{-19}$ C. One coulomb is about $6.24\times10^{18}$ electrons.
- Isolated system: $Q_{\text{total}}=\text{constant}$. In everyday rubbing, only electrons move.

**Causal edges**

- Contact pulls electrons from one object onto the other, so one object gains $n$ electrons and the other loses the same $n$.
- Equal and opposite changes mean the total is unchanged.
- Whole-electron transfers mean every charge is a whole multiple of $e$.
- A total that appears to change means the system boundary was drawn too small, or charge leaked out.

**Refuted misconceptions**

- ✗ "Rubbing creates charge." ✓ It **transfers** electrons that were already there.
- ✗ "A neutral object contains no charges." ✓ It contains huge, equal amounts of **both** signs, and "neutral" just means they balance.

**Boundary reminders:** conservation holds for the isolated *system*, not for each object. Graininess is invisible at nC scales. Charged particles can be created or destroyed in pairs, but net charge is still conserved.

**Next:** ch01.it02 asks why a charged balloon sticks to a neutral wall, and what separates materials where charge can travel from those where it cannot.
