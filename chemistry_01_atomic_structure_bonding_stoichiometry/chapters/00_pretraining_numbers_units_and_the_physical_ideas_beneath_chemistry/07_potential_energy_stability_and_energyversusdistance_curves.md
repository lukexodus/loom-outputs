## Potential Energy, Stability, and Energy-versus-Distance Curves

### Advance Organizer

**Where this fits.** Chemistry is the study of how pieces of matter stick together, come apart, and rearrange. Every "sticking" question has the same two halves: *which arrangement is preferred?* and *how much energy does it cost to change it?* Last unit gave you the force between two charges (Coulomb's law: force ∝ q₁q₂ / r², opposite charges attract, like charges repel). A force tells you the push at one instant. This unit turns that push into an **energy picture** you can read off a graph. Later units reuse this exact graph for the pull between pieces of matter.

**Refresher (one line each).**

- *Coulomb's law:* bigger charges and shorter distances give a stronger push or pull.
- *Reading a graph:* find your x-value on the bottom axis, go straight up to the curve, then read across to the y-axis.

**Three new ideas, each defined where it first appears:**

1. Potential energy: energy stored in an arrangement.
2. Stability: tending toward lower potential energy.
3. The energy-versus-separation curve: where its lowest point sits and how deep it goes.

> [!question] Entry Prediction  
> A positive charge and a negative charge start far apart and are released. As they move toward each other, does the energy stored in the arrangement go **up** or **down**? And if it changes, where does that energy go?
>
> > [!check]- Answer & Why  
> > It goes **down**. Opposite charges attract, so they speed up as they approach. The stored energy is converted into energy of motion. When the pair meets and settles, that motion is handed to the surroundings as heat. A stored-energy decrease always shows up somewhere else, because energy is moved around, not erased.

### Intuition to Formalism (Concreteness Fading)

**Concrete: a book and a shelf.** Lift a 1 kg bag of sugar about 10 cm and you have stored roughly **1 joule (J)** in the arrangement "bag above table". Lift it 1 m and you store roughly 10 J. Let go, and the bag speeds up as it falls: the stored energy turns into motion.

Units: a **kilojoule (kJ)** is 1000 J. Converting with a factor equal to 1:

$$
10\ \text{J} \times \frac{1\ \text{kJ}}{1000\ \text{J}} = 0.010\ \text{kJ}
$$

**Potential energy** is energy stored in the *arrangement* of objects, meaning where they sit relative to each other. It is measured in J or kJ.

**Stability, concretely.** A ball in a bowl sits at the lowest point. Nudge it and it rolls back. Lift it up the side and it must be pushed against the slope. The bottom is **stable** because every nearby arrangement has *higher* potential energy. Getting there releases energy. Leaving costs energy.

**Now the charges.** Two *opposite* charges behave like the falling bag: approaching releases energy, so the arrangement gets lower. Two *like* charges behave like a squeezed spring: pushing them together stores energy.

**Zero reference.** Energy needs a starting line. We set "very far apart" to $0$. Since opposite charges release energy as they approach, every closer arrangement is *below* zero. A negative value means "lower than the far-apart reference", not "less than nothing".

**Representational: a table for a hypothetical pair, X.** Energy is in units of $10^{-19}\ \text{J}$.

| Separation $r$ (pm) | 100 | 150 | 200 | 250 | 300 | 400 | 600 | 1000 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Energy ($10^{-19}$ J) | +9.0 | −2.0 | **−5.5** | −4.7 | −4.0 | −3.0 | −2.0 | −1.2 |

Here 1 pm is $10^{-12}$ m (pico, which you already know).

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 330" role="img" aria-label="Potential energy versus separation for an attracting pair, with minimum at 200 pm and well depth 5.5e-19 J" style="max-width:100%;height:auto;font-family:sans-serif;font-size:11px">  
<title>Energy versus separation for an attracting pair (svg_diagram)</title>  
<line x1="60" y1="20" x2="60" y2="290" stroke="currentColor" />  
<line x1="60" y1="290" x2="505" y2="290" stroke="currentColor" />  
<line x1="60" y1="183" x2="505" y2="183" stroke="currentColor" stroke-dasharray="2 4" opacity="0.6" />  
<text x="52" y="187" text-anchor="end">0</text>  
<text x="52" y="64" text-anchor="end">+8</text>  
<text x="52" y="278" text-anchor="end">−6</text>  
<text x="14" y="160" transform="rotate(-90 14 160)" text-anchor="middle">Potential energy (×10⁻¹⁹ J)</text>  
<line x1="60" y1="290" x2="60" y2="295" stroke="currentColor" />  
<line x1="148" y1="290" x2="148" y2="295" stroke="currentColor" />  
<line x1="280" y1="290" x2="280" y2="295" stroke="currentColor" />  
<line x1="500" y1="290" x2="500" y2="295" stroke="currentColor" />  
<text x="60" y="308" text-anchor="middle">0</text>  
<text x="148" y="308" text-anchor="middle">200</text>  
<text x="280" y="308" text-anchor="middle">500</text>  
<text x="500" y="308" text-anchor="middle">1000</text>  
<text x="282" y="324" text-anchor="middle">Separation r (pm)</text>  
<path d="M104 45 C 115 130, 130 255, 148 267 C 165 262, 180 252, 192 244 S 220 233, 236 229 S 300 217, 324 214 S 440 203, 500 201" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="148" cy="267" r="4" fill="currentColor" />  
<line x1="148" y1="267" x2="148" y2="290" stroke="currentColor" stroke-dasharray="3 3" />  
<line x1="148" y1="267" x2="480" y2="267" stroke="currentColor" stroke-dasharray="3 3" />  
<line x1="470" y1="186" x2="470" y2="264" stroke="currentColor" />  
<polyline points="466,192 470,184 474,192" fill="none" stroke="currentColor" />  
<polyline points="466,258 470,266 474,258" fill="none" stroke="currentColor" />  
<text x="462" y="259" text-anchor="end">well depth = 5.5 × 10⁻¹⁹ J</text>  
<text x="116" y="40">squeezed: energy climbs steeply</text>  
<text x="495" y="172" text-anchor="end">far apart: energy → 0 (reference)</text>  
<text x="156" y="282">minimum at 200 pm</text>  
</svg>

**Abstract invariant (read this every time):**

1. **Position of the minimum** = the **equilibrium separation**, the distance where the pair settles.
2. **Depth of the minimum below the zero line** = the **well depth**, the energy that must be *supplied* to pull the pair completely apart.
3. **Energy released or needed for any move** $= E_{\text{start}} - E_{\text{end}}$. A positive result means energy is released. A negative result means that much must be supplied.

### Worked Example (Reading Pair X Completely)

**Task:** Using the table above, find (a) the equilibrium separation, (b) the energy to pull the pair apart, in J and kJ, (c) the energy released when the pair moves from 600 pm to 200 pm.

**Step 1: Find the lowest value.** Scan the energy row. The most negative entry is $-5.5 \times 10^{-19}\ \text{J}$, at $r = 200\ \text{pm}$. *Why:* the lowest energy is the arrangement the pair settles into. So the equilibrium separation is **200 pm**, which is $200 \times 10^{-12}\ \text{m} = 2.00 \times 10^{-10}\ \text{m}$.

**Step 2: Well depth.** The pair must climb from $-5.5 \times 10^{-19}\ \text{J}$ up to the far-apart reference of $0$.

$$
0 - (-5.5 \times 10^{-19}\ \text{J}) = 5.5 \times 10^{-19}\ \text{J}
$$

*Why subtract:* energy needed = (energy you end at) − (energy you start at). Converting with the factor equal to 1:

$$
5.5 \times 10^{-19}\ \text{J} \times \frac{1\ \text{kJ}}{1000\ \text{J}} = 5.5 \times 10^{-22}\ \text{kJ}
$$

**Step 3: Energy released, 600 pm → 200 pm.** Start $= -2.0$, end $= -5.5$ (both $\times 10^{-19}$ J).

$$
E_{\text{start}} - E_{\text{end}} = (-2.0) - (-5.5) = +3.5 \times 10^{-19}\ \text{J}
$$

*Why the sign matters:* the result is positive, so energy is **released** (the energy dropped). Going back out from 200 pm to 600 pm would *cost* $3.5 \times 10^{-19}\ \text{J}$.

**Step 4: Sanity check against the picture.** 600 pm is on the shallow right slope and 200 pm is at the bottom. Sliding downhill releases energy, so a positive answer is what we expect.

**Faded Example 1 (you fill in two steps).** Pair X moves from 300 pm to 150 pm. Energy at 300 pm is ____ and at 150 pm is ____. The change $E_{\text{start}} - E_{\text{end}}$ is ____. Is energy released or supplied?

> [!question] Faded Example 1  
> Complete the blanks and decide: released or supplied?
>
> > [!check]- Answer & Why  
> > Start $= -4.0$, end $= -2.0$ (both $\times 10^{-19}$ J). $E_{\text{start}} - E_{\text{end}} = (-4.0) - (-2.0) = -2.0 \times 10^{-19}\ \text{J}$. The negative sign means **2.0 × 10⁻¹⁹ J must be supplied**. This move climbs the steep left slope, away from the bottom, so it costs energy.

**Faded Example 2 (you do all the steps).**

> [!question] Faded Example 2  
> Pair X sits at 400 pm. (a) What is the lowest energy it can reach on this curve? (b) How much energy is released getting there? (c) Express (b) in kJ.
>
> > [!check]- Answer & Why  
> > (a) The lowest value is $-5.5 \times 10^{-19}$ J at 200 pm. (b) $(-3.0) - (-5.5) = +2.5 \times 10^{-19}\ \text{J}$ released, positive because the energy dropped. (c) $2.5 \times 10^{-19}\ \text{J} \times \frac{1\ \text{kJ}}{1000\ \text{J}} = 2.5 \times 10^{-22}\ \text{kJ}$. Both inputs have two significant figures, so keep two.

### First-Principles Mechanism & Misconceptions

**Why do systems drift to lower energy?** It is not that objects "want" anything. The mechanism has three links:

1. Opposite charges feel a pull (Coulomb). As they approach, the pull makes them **speed up**, so stored energy becomes motion.
2. The moving pieces bump into their surroundings and hand that motion over as **heat**.
3. Once the energy has left, the pair cannot climb back out by itself. It stays low.

"Lower energy is preferred" is shorthand for "the energy has gone somewhere else and isn't coming back unaided".

**Why a minimum, not a free-fall to $r=0$?** At long range the pull dominates, and the attraction energy follows the same ingredients as Coulomb's law: bigger charges and shorter distances give more. In symbols it is proportional to $q_1 q_2 / r$, with $r$ to the *first* power (stated here without derivation). Check it on Pair X: from 600 pm to 300 pm the distance halves and the energy doubles, from −2.0 to −4.0. When the two get *very* close, they start crowding each other and push back hard. That push-back produces the steep left wall. The minimum is where pull and push-back balance.

**Boundary conditions.** "Seek lower energy" is a **tendency, not a guarantee**:

- A **barrier** can block it. A woodpile sits unlit for years even though burnt leftovers would be lower in energy. It needs a spark to start.
- A second effect you will meet later, which favours spread-out, disordered arrangements, can sometimes outweigh the energy preference.
- This unit's curve describes **one pair only**. Real situations add many pieces and many pulls.

#### Misconception 1: "Stable means unreactive"

> [!question] Predict  
> Pair X at 200 pm is "stable". Does that mean it can never be pulled apart or changed?
>
> > [!check]- Answer & Why (Refute)  
> > No. It is stable only *relative to the alternatives*: it is lower in energy than the same pair far apart. A knock delivering $5.5 \times 10^{-19}$ J would separate it. The woodpile shows the reverse case: burnt leftovers are lower in energy, so burning is "downhill", yet the wood stays put because of a barrier.

**Repair:** *stable* is a statement about **energy** (lower than the alternative). *Unreactive* is a statement about **barriers** (how hard it is to get started). The two are independent.

#### Misconception 2: "Pulling attracted objects apart releases energy"

> [!question] Predict  
> Two opposite charges sit at 200 pm. You drag them to 600 pm. Is energy released or supplied?
>
> > [!check]- Answer & Why (Refute)  
> > **Supplied**: $E_{\text{start}} - E_{\text{end}} = (-5.5) - (-2.0) = -3.5 \times 10^{-19}\ \text{J}$, so 3.5 × 10⁻¹⁹ J must come from you. This is the bag of sugar lifted back onto the shelf. Falling together released energy, so un-falling must pay it back.

**Repair:** approaching a *pulling* partner releases energy, and separating it costs the same amount.

### Contrasting Cases

All energies are in $10^{-19}$ J. Pair Y has opposite charges twice as large as X's. Pair Z has **like** charges.

|  | Pair X (opposite) | Pair Y (opposite, bigger charges) | Pair Z (like) *non-example* |
| --- | --- | --- | --- |
| Energy at 600 pm | −2.0 | −4.0 | +2.0 |
| Energy at 300 pm | −4.0 | −8.0 | +4.0 |
| Lowest listed value | −5.5 at 200 pm | −11.0 at 150 pm | none; it keeps rising as $r$ shrinks |
| Energy to pull fully apart | 5.5 | ≥ 11.0 | 0; it separates on its own |
| Behaviour | settles near 200 pm | settles near 150 pm | pushed apart, no equilibrium |

**What to notice:**

- X and Y have the same shape and differ in scale. Doubling the charge product doubles the attraction energy at a given distance (the $q_1q_2$ in the rule above). A bigger pull means a deeper well.
- Z is the **non-example**: no minimum means no preferred separation. Moving apart *releases* energy, so a like pair is not a "bound" pair at all.
- Without a minimum there is no well depth. The idea only applies to curves that dip below zero.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, explain (a) why opposite charges settle at a particular separation instead of collapsing to zero distance, and (b) where the released energy goes.
>
> > [!check]- Answer & Why  
> > (a) Long-range attraction pulls them in, but at very short range crowding pushes back steeply. The minimum is where the two balance. (b) Stored energy becomes motion, and the motion is handed to the surroundings as heat. That is why the pair stays settled rather than bouncing back out.

> [!question] 2. Discrimination  
> Energies in $10^{-19}$ J at 100, 200, 400, 800 pm. Pair P: +5, −4, −2, −1. Pair Q: +20, +6, +3, +1.5. Pair R: +8, −9, −5, −2.5 (R's lowest listed value is at 200 pm). (a) Which pair is *not* bound? (b) Which of the other two needs more energy to pull apart, and at least how much? (c) True or false: "P is stable, so it cannot be separated."
>
> > [!check]- Answer & Why  
> > (a) **Q**: its energy is positive everywhere and keeps falling as the pair separates, so there is no minimum. (b) **R**: its lowest listed value is −9 versus −4 for P, so it needs at least $9 \times 10^{-19}$ J. "At least" because the true minimum could lie between listed points. (c) **False**: stable only means lower than the separated alternative, and $4 \times 10^{-19}$ J supplied separates it.

> [!question] 3. Novel transfer  
> A pair W has its minimum at 120 pm with well depth $8.0 \times 10^{-19}$ J. (a) What energy, in J and kJ, separates one pair completely? (b) 1000 pairs fall together from far apart to 120 pm. How much energy is released in total, in J? (c) Is energy released or supplied for each pair going from 120 pm to 300 pm?
>
> > [!check]- Answer & Why  
> > (a) $8.0 \times 10^{-19}\ \text{J}$, and $8.0 \times 10^{-19}\ \text{J} \times \frac{1\ \text{kJ}}{1000\ \text{J}} = 8.0 \times 10^{-22}\ \text{kJ}$. (b) Falling to the bottom releases exactly the well depth per pair: $1000 \times 8.0 \times 10^{-19} = 8.0 \times 10^{-16}\ \text{J}$. The 1000 is a counted (exact) number, so two significant figures stay. (c) **Supplied**: moving away from the minimum raises the energy.

> [!question] 4. Spiral link: Coulomb's law (ch00.it06)  
> At a fixed separation, one charge in an opposite-charge pair is doubled. (a) What happens to the Coulomb *force*? (b) Using the rule that attraction energy ∝ $q_1q_2/r$, what happens to the attraction energy at that separation? (c) If the separation doubles instead, the force changes by what factor, and the energy by what factor? Check the energy against Pair X's 300 pm and 600 pm values.
>
> > [!check]- Answer & Why  
> > (a) The force doubles (force ∝ $q_1 q_2$). (b) The energy also doubles. This is why Pair Y is twice as deep as X in the tail. (c) Force ∝ $1/r^2$, so doubling $r$ gives $1/4$ of the force. Energy ∝ $1/r$, so it gives $1/2$. Pair X confirms this: −4.0 at 300 pm becomes −2.0 at 600 pm. Energy fades more gently than force because it accumulates the pull over the whole approach.

### Retention Anchors

**Primitives**

- Potential energy = energy stored in an arrangement (J; 1 kJ = 1000 J).
- Stable = lower in energy than the alternative arrangement.
- Equilibrium separation = position of the curve's minimum.
- Well depth = energy supplied to pull the pair from the minimum to far apart (zero reference).

**Causal edges**

- Opposite charges approach → stored energy becomes motion → heat leaves to the surroundings → the pair stays low.
- Long-range attraction + short-range push-back → a minimum.
- Bigger charge product → deeper well. Same sign → no well.
- Energy released for a move = $E_{\text{start}} - E_{\text{end}}$. Positive means released, negative means supplied.

**Refuted misconceptions**

- *Stable ≠ unreactive.* Stability is about energy. Reactivity is about barriers.
- *Pulling attracted objects apart costs energy.* It never releases it.

**Boundary:** "seek lower energy" is a tendency. Barriers and a disorder effect (a later topic) can block or reverse it.

**Next:** ch00.it08 covers how several pushes and pulls acting in different directions combine, which you will need once more than one pair is involved.
