## Conductors, Insulators & Induced Charge

### Advance Organizer

**Where this fits.** In the previous unit you learned that charge comes in two signs, that it is conserved (never created or destroyed, only moved), and that it is counted in whole units of $e$. This unit asks the next natural question: *what actually moves when charge moves?* The answer decides why a charged balloon sticks to a wall, why a metal can rolls toward a charged rod, and why touching a metal object can "drain" it.

**The problem it solves.** A charged rod attracts paper scraps that carry no net charge. If only charged things could be attracted, that would be impossible. By the end of this unit you will be able to predict, for a rod near a metal can or an insulating scrap of paper, which side gains which sign of charge, and why the neutral object is pulled *toward* the rod.

**Words we will pre-train as we go.** *Mobile charge*, *bound charge*, *polarization*, *induction*, *grounding*. Each is defined where it first appears.

**Refresher from ch01.it01.** Charge is conserved and comes in two signs. An object is *neutral* when its positive and negative charge are equal in amount, so the net is zero, not "there is no charge in it."

| Idea | Role in this unit |
| --- | --- |
| Two signs; like repels, unlike attracts | The only force rule we use here, qualitatively (no formula yet) |
| Conservation of charge | Charge shifts around inside an object, but the total stays fixed |
| Quantization | Moving charge means moving whole units of $e$, mostly electrons |

> [!question] Entry Prediction  
> A charged plastic rod is held near (not touching) a neutral metal can standing on a plastic stand. The rod is negatively charged. **Predict:** (a) Is the can attracted, repelled, or unaffected? (b) Is the *near* side of the can positive, negative, or neutral? (c) What is the can's *total* charge?
>
> Commit to answers before reading on.
>
> > [!check]- Answer & Why  
> > (a) Attracted. (b) The near side becomes positive and the far side negative. (c) Still zero.
> >
> > Why: the rod's negative charge pushes the can's mobile (free-to-move) negative charge to the far side. That leaves a surplus of positive charge on the near side. Unlike charges attract and like charges repel; the near positive charge is closer to the rod than the far negative charge is, so the attraction wins slightly over the repulsion. No charge entered or left the can, so its total is still zero. The rest of this unit builds this reasoning step by step.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete scene

Picture three objects on a table:

1. A **metal soda can** lying on its side (metal: copper, aluminum, steel).
2. A few **scraps of paper**.
3. A **plastic rod** you have rubbed with cloth so it carries a net negative charge (extra electrons picked up from the cloth).

Bring the rod slowly toward the can without touching. The can rolls toward the rod. Bring it near the paper: the scraps leap up and cling to it. Neither the can nor the paper was charged to begin with.

#### Step 2: What is a material made of, as far as charge goes?

Everything is made of atoms: a tiny, heavy **nucleus** carrying positive charge, surrounded by electrons carrying negative charge. An ordinary atom is neutral. The key difference between materials is *how freely the electrons can move*.

- **Conductor** (for example copper, aluminum, saltwater): some electrons are not attached to any single atom. They wander through the whole material. These are **mobile charges**. The nuclei and the remaining electrons stay put in a fixed lattice.
- **Insulator** (for example plastic, glass, dry paper, rubber): every electron is held tightly by its own atom or molecule. These are **bound charges**. They can shift a tiny distance but cannot leave their home.

> **Pre-training note:** "Mobile" and "bound" describe *freedom to travel through the material*, not whether a charge exists. A bound electron is just as real as a mobile one.

#### Step 3: Representational diagram, the metal can

In a metal, **the mobile charges are electrons, not positive charges.** The positive charges are the nuclei locked in the lattice. So "positive charge on the near side" really means "electrons have left that region, exposing the fixed positive nuclei."

(svg_diagram) Induced charge in a neutral metal can near a negative rod:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 220" role="img" aria-label="(svg_diagram) Negative rod near a neutral metal can: electrons shift to the far side, leaving positive charge on the near side">  
 <rect x="0" y="0" width="560" height="220" fill="none" />  
   
 <rect x="20" y="85" width="110" height="50" rx="8" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="75" y="115" text-anchor="middle" font-size="22" fill="currentColor">− − −</text>  
 <text x="75" y="75" text-anchor="middle" font-size="13" fill="currentColor">charged rod</text>  
   
 <rect x="250" y="60" width="260" height="100" rx="14" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="380" y="50" text-anchor="middle" font-size="13" fill="currentColor">neutral metal can</text>  
   
 <text x="278" y="95" text-anchor="middle" font-size="20" fill="currentColor">+</text>  
 <text x="278" y="115" text-anchor="middle" font-size="20" fill="currentColor">+</text>  
 <text x="278" y="135" text-anchor="middle" font-size="20" fill="currentColor">+</text>  
   
 <text x="482" y="95" text-anchor="middle" font-size="20" fill="currentColor">−</text>  
 <text x="482" y="115" text-anchor="middle" font-size="20" fill="currentColor">−</text>  
 <text x="482" y="135" text-anchor="middle" font-size="20" fill="currentColor">−</text>  
   
 <text x="380" y="115" text-anchor="middle" font-size="13" fill="currentColor">neutral interior</text>  
   
 <line x1="300" y1="175" x2="460" y2="175" stroke="currentColor" stroke-width="2" />  
 <polygon points="460,175 450,170 450,180" fill="currentColor" />  
 <text x="380" y="198" text-anchor="middle" font-size="13" fill="currentColor">electrons are pushed this way (away from rod)</text>  
   
 <line x1="140" y1="110" x2="225" y2="110" stroke="currentColor" stroke-width="2" stroke-dasharray="5 4" />  
 <polygon points="225,110 215,105 215,115" fill="currentColor" />  
</svg>

Read it like this: the rod repels the can's mobile electrons, so they pile up on the far side. The near side is left short of electrons, so it shows net positive charge. The two regions are equal in size of charge, so the total is zero.

#### Step 4: Abstract rule

> **Induced-charge rule (conductor).** Near a charged object, a conductor's mobile charges shift until the object's influence is balanced, with opposite-sign charge gathering on the side *nearest* the charged object and same-sign charge on the side *farthest*. Total charge of the conductor does not change.

"**Induced**" means "produced by the nearby presence of the charged object, with no contact."

---

#### Worked Example 1: Why the can is attracted (full causal trace)

**Setup.** Negative rod. Can on an insulating stand so charge cannot escape through the table.

1. **Identify mobile charge.** In the can's metal, electrons are mobile; nuclei are fixed.
2. **Apply like/unlike.** The rod's negative charge repels the can's electrons, which move away from the rod.
3. **Result of the shift.** Far side: surplus electrons, so net negative. Near side: deficit of electrons, so net positive. Each side's charge has the *same size* because every electron that left the near side arrived on the far side (conservation of charge).
4. **Compare the two forces on the can.** Near-side $+$ is attracted to the rod. Far-side $-$ is repelled by the rod. These are opposite pulls of equal charge size, but the near side is *closer*. Closer charges interact more strongly (you already know interaction strengthens as distance shrinks; we will make "how much" exact in the next units).
5. **Net conclusion.** Attraction beats repulsion, so the can moves toward the rod. The can's total charge is still $0$.

> [!question] Faded Step 1  
> In Worked Example 1, the rod is now **positive** instead of negative. Without looking back, state: (i) which way do the can's electrons move, (ii) the sign of charge on the near side, and (iii) whether the can is attracted or repelled.
>
> > [!check]- Answer & Why  
> > (i) Toward the rod. (ii) Negative on the near side. (iii) Attracted.
> >
> > Why: a positive rod attracts the can's mobile electrons, so they crowd to the near side, leaving the far side short of electrons (positive). Now the *nearer* charge is negative and attracted, and the *farther* charge is positive and repelled. The nearer one dominates, so the can is attracted again. The sign of the rod flips the induced pattern but not the final attraction. This is why a neutral object is attracted by either sign.

---

### Polarization: the insulator version

Paper scraps have no free electrons, so how does the rod attract them?

**Concrete picture.** Think of an insulator as a huge collection of molecules. Inside each molecule, electrons are bound but can *lean* slightly: the electron cloud shifts a tiny distance toward a positive influence (or away from a negative one). The molecule stays neutral overall, but one end becomes slightly positive and the other slightly negative.

(svg_diagram) Polarization of a bound-charge insulator, shown for three molecules near a negative rod:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 170" role="img" aria-label="(svg_diagram) Insulator molecules near a negative rod each shift their charge slightly: near ends positive, far ends negative">  
 <rect x="0" y="0" width="560" height="170" fill="none" />  
 <rect x="15" y="55" width="90" height="50" rx="8" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="60" y="87" text-anchor="middle" font-size="22" fill="currentColor">− − −</text>  
 <text x="60" y="45" text-anchor="middle" font-size="13" fill="currentColor">rod</text>  
   
 <ellipse cx="220" cy="80" rx="40" ry="25" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="200" y="87" text-anchor="middle" font-size="18" fill="currentColor">+</text>  
 <text x="240" y="87" text-anchor="middle" font-size="18" fill="currentColor">−</text>  
 <ellipse cx="340" cy="80" rx="40" ry="25" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="320" y="87" text-anchor="middle" font-size="18" fill="currentColor">+</text>  
 <text x="360" y="87" text-anchor="middle" font-size="18" fill="currentColor">−</text>  
 <ellipse cx="460" cy="80" rx="40" ry="25" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="440" y="87" text-anchor="middle" font-size="18" fill="currentColor">+</text>  
 <text x="480" y="87" text-anchor="middle" font-size="18" fill="currentColor">−</text>  
 <text x="340" y="135" text-anchor="middle" font-size="13" fill="currentColor">each molecule stays neutral, but its charge centers shift slightly</text>  
</svg>

**Definition.** **Polarization** is the slight shift of bound charge inside a neutral insulator, caused by a nearby charge, so that one side of the object (or each molecule) becomes slightly positive and the other slightly negative.

**Why the paper is attracted.** Add up all the molecules. Inside the paper, each positive end is cancelled by the next molecule's negative end. Only the two *surfaces* remain uncancelled: the surface facing the rod shows a thin layer of positive, the far surface a thin layer of negative. The same near-closer-wins argument gives a net attraction.

**Conductor versus insulator at a glance.**

|  | Metal can (conductor) | Paper scrap (insulator) |
| --- | --- | --- |
| What can move | Mobile electrons, across the whole object | Bound charge, only a tiny shift |
| Response to rod | *Induced charge*, large separation | *Polarization*, small separation |
| Net charge afterward | Zero | Zero |
| Attracted? | Yes | Yes (weaker) |

---

### First-Principles Mechanism & Misconceptions

#### Why does the mobile charge stop moving?

The electrons in the can do not keep running forever. As they pile onto the far side, they begin to repel *each other* and are attracted back toward the exposed positive near side. When the push from the rod is exactly balanced by the pull and push from the rearranged charge, nothing nets out and the movement stops. For a metal, this happens extremely fast (far faster than you can perceive), so we treat the can as having already settled.

**Consequence to remember:** in this settled state, the mobile charge inside a conductor feels *no net push*. That is the condition that defines "settled" for a conductor. (We will turn this into a precise statement about fields in later units; for now it is a qualitative rule.)

#### Charging by induction and grounding

Induction can leave the can *permanently* charged, using one extra step.

**Grounding** means connecting an object to the Earth (or a large metal pipe or building frame) with a conducting path. The Earth is so enormous that it can supply or absorb any number of electrons without noticeably changing. It acts as a bottomless reservoir of mobile charge.

**Worked Example 2: Charging a can negatively-to-positive by induction**

Start: neutral can on an insulating stand; negative rod held nearby.

1. **Bring rod near.** Electrons shift to the far side. Near side $+$, far side $-$. Total $=0$.
2. **Touch a wire from the far side to ground (the Earth).** The far side's surplus electrons are repelled by the rod and also repel each other, so they *flow out through the wire* into the Earth. The can now has fewer electrons than protons.
3. **Remove the wire first** (while the rod is still there). The can is now isolated and has a net **positive** charge, since electrons left and none came back.
4. **Then remove the rod.** The remaining charge spreads out over the whole can. It is now positively charged overall.

**Check with conservation of charge.** The can lost some electrons; the Earth gained exactly that many. The total of can + Earth is unchanged. Nothing was created or destroyed.

**Result pattern:** *induction charges an object with the sign **opposite** to the rod, and the rod never touches it or loses charge.* (Contrast with charging by contact, where the rod hands over charge of its own sign.)

(svg_diagram) Charging by induction, four steps:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 210" role="img" aria-label="(svg_diagram) Four-step induction: bring rod near, ground, remove ground, remove rod">  
 <rect x="0" y="0" width="640" height="210" fill="none" />  
   
 <text x="80" y="20" text-anchor="middle" font-size="13" fill="currentColor">1. rod near</text>  
 <rect x="10" y="60" width="30" height="40" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="25" y="86" text-anchor="middle" font-size="14" fill="currentColor">−</text>  
 <rect x="60" y="50" width="80" height="60" rx="8" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="72" y="85" text-anchor="middle" font-size="14" fill="currentColor">+</text>  
 <text x="128" y="85" text-anchor="middle" font-size="14" fill="currentColor">−</text>  
   
 <text x="240" y="20" text-anchor="middle" font-size="13" fill="currentColor">2. ground the far side</text>  
 <rect x="170" y="60" width="30" height="40" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="185" y="86" text-anchor="middle" font-size="14" fill="currentColor">−</text>  
 <rect x="220" y="50" width="80" height="60" rx="8" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="232" y="85" text-anchor="middle" font-size="14" fill="currentColor">+</text>  
 <line x1="260" y1="110" x2="260" y2="160" stroke="currentColor" stroke-width="2" />  
 <line x1="245" y1="160" x2="275" y2="160" stroke="currentColor" stroke-width="2" />  
 <line x1="250" y1="166" x2="270" y2="166" stroke="currentColor" stroke-width="2" />  
 <line x1="255" y1="172" x2="265" y2="172" stroke="currentColor" stroke-width="2" />  
 <text x="300" y="150" font-size="12" fill="currentColor">electrons leave</text>  
   
 <text x="400" y="20" text-anchor="middle" font-size="13" fill="currentColor">3. cut the ground wire</text>  
 <rect x="330" y="60" width="30" height="40" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="345" y="86" text-anchor="middle" font-size="14" fill="currentColor">−</text>  
 <rect x="380" y="50" width="80" height="60" rx="8" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="392" y="85" text-anchor="middle" font-size="14" fill="currentColor">+</text>  
   
 <text x="560" y="20" text-anchor="middle" font-size="13" fill="currentColor">4. remove the rod</text>  
 <rect x="520" y="50" width="80" height="60" rx="8" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="535" y="85" text-anchor="middle" font-size="14" fill="currentColor">+</text>  
 <text x="560" y="85" text-anchor="middle" font-size="14" fill="currentColor">+</text>  
 <text x="585" y="85" text-anchor="middle" font-size="14" fill="currentColor">+</text>  
 <text x="560" y="140" text-anchor="middle" font-size="12" fill="currentColor">net positive, spread out</text>  
</svg>

> [!question] Faded Step 2  
> Repeat Worked Example 2, but with a **positive** rod. (i) At step 1, which side of the can is negative? (ii) At step 2, with the wire touching the can's far side, do electrons flow *into* the can from the Earth or *out of* it? (iii) What is the can's final sign?
>
> > [!check]- Answer & Why  
> > (i) The near side (electrons are attracted toward the positive rod). (ii) Into the can. (iii) Negative.
> >
> > Why: with a positive rod, the far side is short of electrons (positive), and the rod's attraction plus the far side's deficit pull electrons up from the Earth. Once the wire is cut, the extra electrons are trapped. Removing the rod lets them spread out. Rule: induction always leaves the *opposite* sign to the rod.

---

#### Misconception 1: "Only charged objects can be attracted by a charged rod."

**Predict.** Suppose this were true. A neutral can or paper scrap would feel no pull at all. What would you expect to see when you bring a rod near?

**Refute.** You see the scraps jump and the can roll. A neutral object has *equal* positive and negative charge, but those two charges are not forced to stay in the same place. The rod rearranges them. The nearer sign is always opposite to the rod's sign and the farther sign matches it, so the pull on the near charge exceeds the push on the far charge.

**Repair.** "Neutral" means *net charge zero*, not *no charge present and nothing to push on*. A rod can attract a neutral object by first polarizing it or inducing charge on it.

#### Misconception 2: "Positive charges flow through a metal toward the rod."

**Predict.** If positive charge moved through the can toward a negative rod, where would those positive charges come from?

**Refute.** In a metal the positive charges are nuclei fixed in a lattice. They cannot travel. What actually moves are electrons, in the direction *away* from a negative rod (or *toward* a positive rod). The near side shows positive charge only because electrons have *left* it, exposing the stationary nuclei. The same picture is simply described as "positive charge appears on the near side," which is the source of the confusion.

**Repair.** Say "electrons move; positive charge is revealed." (In some liquids and gases, positive ions *can* move, so this rule is specific to solid metals. We will meet that case later.)

#### Boundary conditions: when the neat picture breaks

- **Conductor versus insulator is a matter of degree and timescale.** No material is perfectly one or the other. Dry paper and glass resist charge motion enormously, so shifts take effectively forever. Seawater or a damp hand lets charge move readily. Many materials in between (for example, silicon in computer chips) conduct only a little unless you treat them. Humid air lets charge leak from an insulator within minutes, which is why static experiments fail on damp days.
- **Strong fields break insulators down.** If the rod's push is strong enough, electrons are ripped out of their molecules and the "insulator" suddenly conducts. Air becomes conducting during a spark or lightning flash. That is called **dielectric breakdown**. (We will make "strong enough" quantitative later in the chapter.)
- **Grounding needs a good conducting path.** A dry plastic string will not ground anything.

---

### Contrasting Cases

| Case | What moves | Induced / polarized pattern (negative rod near) | Net charge of object | Attracted? |
| --- | --- | --- | --- | --- |
| **A. Metal can on insulating stand** | Mobile electrons, across the can | Near $+$, far $-$ (large separation) | $0$ | Yes |
| **B. Paper scrap** | Bound charge, tiny shifts per molecule | Near surface $+$, far surface $-$ (small separation) | $0$ | Yes, weakly |
| **C. Metal can, grounded then rod removed** | Electrons leave to Earth | Ends up with a net charge, here $+$ | Positive | Yes, as a charged object, even to a neutral rod later |
| **Non-example: plastic bag of sand held far from the rod (several meters away)** | Almost nothing | Shift too small to detect | $0$ | No visible effect |

**What separates the cases.**

- A and B differ only in *how far charge can travel*: whole object versus a molecule's width. The pattern (near opposite, far same) is identical.
- C differs from A in that charge was allowed to **leave** the object. That is the only way to change an object's *total* charge without touching it with a charged body.
- The non-example shows that the effect depends on *closeness*: distance weakens everything, so a tiny polarization at a great distance gives no noticeable pull.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, explain why a neutral metal can is attracted to a nearby negative rod. Your answer must name (a) what charge is mobile, (b) which way it moves, (c) the resulting sign on each side, and (d) why attraction wins over repulsion.
>
> > [!check]- Answer & Why  
> > (a) Electrons (the metal's nuclei are fixed). (b) Away from the negative rod, toward the far side. (c) Near side net positive, far side net negative, equal in size. (d) The near, opposite-sign charge is closer to the rod than the far, same-sign charge, and closer charges interact more strongly, so the attraction exceeds the repulsion.
> >
> > Why this is the key: all four parts follow from just "mobile electrons + like repels, unlike attracts + nearer pulls harder." If you skipped (d), you have not yet explained why the *net* force is attractive instead of zero.

> [!question] 2. Discrimination  
> Classify each as **induced charge in a conductor**, **polarization of an insulator**, or **neither**, and justify briefly:  
> (i) A rubber balloon, rubbed on hair, sticks to a dry wall.  
> (ii) A copper ball on an insulating thread swings toward a positive rod and then, after touching it, is pushed away.  
> (iii) Two identical neutral metal spheres sit 10 m apart with no charged object near.
>
> > [!check]- Answer & Why  
> > (i) Polarization: the wall is an insulator, so its bound charge shifts slightly, and the balloon (charged) attracts the nearer, opposite-sign surface charge.  
> > (ii) Induced charge first (the copper ball's electrons shift toward the rod, so it is attracted). After *touching*, electrons flow from the ball onto the positive rod, leaving the ball net positive, so it is now a charged object of the *same* sign as the rod and is repelled. This one example uses both induction and contact.  
> > (iii) Neither: with no nearby charge there is nothing to push the charge around, so each stays uniformly neutral.

> [!question] 3. Novel transfer  
> A neutral metal can on an insulating stand is brought near a **positive** rod. You touch the can's *near* side with your finger (you are a conductor connected to the Earth), then remove your finger, then remove the rod. (i) Which way do electrons flow when your finger touches? (ii) What is the can's final sign of charge? (iii) Would the result change if you touched the *far* side instead? Explain.
>
> > [!check]- Answer & Why  
> > (i) Electrons flow from your body (the Earth) *into* the can, because the can's near side holds attracted electrons and the positive rod pulls more in. (ii) Negative. (iii) No: the can is a single conductor, so any point of contact provides the same path for electrons to move. The rule "induction leaves the opposite sign to the rod" holds regardless of which spot you touch, as long as the connection to the Earth is made and then broken *before* the rod leaves.
> >
> > Common slip: thinking you must touch the "charged side." You do not; you only need a conducting path to the Earth.

> [!question] 4. Spiral link (ch01.it01)  
> Using only conservation of charge and quantization, explain why the Earth gaining electrons in Worked Example 2 means that "total charge is still zero" for can + Earth. Include what you can say about the *number* of electrons the can lost versus the number the Earth gained.
>
> > [!check]- Answer & Why  
> > Charge is conserved, so the total of can + Earth cannot change. Charge also comes in whole units of $e$, so electrons are counted as whole numbers. The number of electrons the can lost must equal the number the Earth gained, exactly. If the can lost $N$ electrons, the can's charge changes by $+Ne$ and the Earth's by $-Ne$, and the sum is $0$.
> >
> > Why it matters: this is the same ledger-keeping idea as in the previous unit, applied to a real process. Grounding does not make charge vanish; it moves it to a very large reservoir where its effect is negligible.

---

### Retention Anchors

**Lean primitives**

- **Mobile charge** moves through a material (electrons in a metal); **bound charge** can only shift slightly within its molecule.
- **Conductor** = lots of mobile charge. **Insulator** = almost all bound.
- **Polarization** = small bound-charge shift in an insulator. **Induced charge** = large mobile-charge shift in a conductor.
- **Grounding** = a conducting path to the Earth, a huge reservoir that supplies or absorbs electrons.

**Causal edges**

- Charged rod nearby $\rightarrow$ mobile charge rearranges $\rightarrow$ near side opposite sign, far side same sign $\rightarrow$ nearer charge pulls harder $\rightarrow$ **net attraction to a neutral object**, for either rod sign.
- Ground, then cut the wire, then remove the rod $\rightarrow$ object keeps a net charge of the sign **opposite** the rod.
- Conservation: charge gained by one body equals charge lost by another, so the grand total is unchanged.

**Refuted misconceptions**

- ✗ "Only charged objects are attracted." ✓ Neutral objects rearrange their charge and get attracted.
- ✗ "Positive charge flows through a metal." ✓ Electrons move; positive charge is *revealed* where electrons left.

**Boundary reminders**

- Conductor/insulator is a spectrum, and timescale matters; humid air leaks charge.
- A strong enough push causes breakdown, making an insulator conduct (sparks, lightning).

**Next up:** ch01.it03 puts a number on "closer charges pull harder."
