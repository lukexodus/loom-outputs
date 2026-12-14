## Activation Energy and Energy Profiles

### Advance Organizer

**Where this fits.** So far you have asked two questions about a reaction: *how much heat does it release or absorb?* (enthalpy, $\Delta H$) and *which direction does it want to go?* (Gibbs energy, $\Delta G$). You have also asked a third question in the kinetics chapters: *how fast does it go?* (rate laws, collision model). This chapter begins connecting those questions. This unit introduces the one picture that ties them together: the **energy profile**, a graph of energy versus progress through a single reaction step.

**The problem it solves.** Diamond is thermodynamically unstable relative to graphite at room conditions, and a mixture of hydrogen and oxygen is far lower in energy as water. Yet diamonds and H₂/O₂ mixtures sit unchanged for years. "Downhill in energy" does not mean "fast." Something stands between reactants and products, and the energy profile shows what.

**Refresher on prerequisites (one line each).**

- *Collision model (ch04.it02):* a reaction needs a collision with enough energy and a suitable orientation.
- *Enthalpy (ch01.it03):* $\Delta H$ is the heat exchanged at constant pressure; it is negative for exothermic and positive for endothermic reactions.
- *Bond enthalpies (ch01.it04):* breaking bonds absorbs energy and forming bonds releases it.

**New terms this unit adds (three):** *transition state*, *forward and reverse activation energy*, and the relationship *barrier difference ≈ ΔH*.

---

> [!question] Entry Prediction  
> Two reactions each convert A into B in a sealed flask at 25 °C.
>
> - Reaction 1 releases 200 kJ per mole.
> - Reaction 2 releases 20 kJ per mole.
>
> Without any other information, which reaction would you predict is faster, and how confident are you? Write down your guess and your reasoning before opening the answer.

> [!check]- Answer & Why  
> **You cannot tell.** Heat released ($\Delta H$) describes the *difference* between the energy of reactants and products, which is the start and end of the journey. Speed depends on what happens *in between*, specifically the energy that must be supplied to get over the "hill" separating them. Reaction 1 could have a huge hill and be glacially slow, while Reaction 2 could have a tiny hill and be nearly instant. This unit gives you the picture that makes this obvious. If you guessed "Reaction 1 is faster," that is the first misconception we will dismantle below.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: A concrete scenario (a ball and a bump)

Picture a ball resting in a shallow dip on a hillside. Below it, the slope drops to a deep valley. The ball is in a *higher-energy* spot (gravitational potential energy) than the valley floor, so it "wants" to roll down. But between the dip and the valley is a small ridge. The ball will not roll down until someone gives it enough push to get **over the ridge**.

Now translate to chemistry:

| Ball on a hill | Chemical reaction |
| --- | --- |
| Ball in the dip | Reactant molecules |
| Ball in the valley | Product molecules |
| Height difference, dip to valley | Energy released: $\Delta H$ (exothermic) |
| Height of ridge above the dip | Energy the molecules must acquire to react |
| The push | Energy delivered by collisions (kinetic energy converted to potential energy) |
| The ridge's very top | The moment the molecules are neither reactants nor products |

This is the **collision model** from ch04.it02 made visual: a collision must carry *enough* kinetic energy to climb the ridge. Conservation of energy (Physics 01) does the accounting: kinetic energy of the colliding pair is temporarily converted into potential energy stored in stretched and partly broken bonds. If the collision does not carry enough, the molecules climb part of the way, then slide back and separate unchanged.

#### Stage 2: The representational diagram

Chemists plot **potential energy** (vertical) against **reaction coordinate** (horizontal). The reaction coordinate is a simplified, unitless measure of "how far along the reaction we are": the left end is pure reactants, the right end is pure products, and everything between is the bond-breaking and bond-forming in progress.

**Boundary condition (important):** a one-hump curve like the one below represents a **single elementary step**, meaning one collision event in which bonds rearrange in one go. It is a *simplified* picture: the real molecular motion involves many dimensions, and the horizontal axis compresses all of them into one line. We use it because it preserves the three things we need: the two barriers and $\Delta H$.

(svg_diagram) Energy profile for an exothermic single-step reaction

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 380" role="img" aria-label="(svg_diagram) Energy profile for an exothermic single-step reaction, showing reactants, transition state, products, forward barrier Ea forward, reverse barrier Ea reverse, and delta H">  
 <rect width="620" height="380" fill="`#ffffff`" />  
   
 <line x1="70" y1="30" x2="70" y2="320" stroke="#222" stroke-width="2" />  
 <line x1="70" y1="320" x2="580" y2="320" stroke="#222" stroke-width="2" />  
 <text x="25" y="175" font-size="14" fill="#222" transform="rotate(-90 25 175)" text-anchor="middle">Potential energy</text>  
 <text x="325" y="355" font-size="14" fill="#222" text-anchor="middle">Reaction coordinate (progress of one elementary step)</text>  
   
 <path d="M 90 200 C 150 200, 190 200, 240 140 C 275 95, 300 70, 330 70 C 360 70, 385 95, 420 190 C 445 255, 470 270, 540 270" fill="none" stroke="`#1f5fbf`" stroke-width="3" />  
   
 <line x1="90" y1="200" x2="540" y2="200" stroke="#888" stroke-width="1" stroke-dasharray="5,4" />  
 <line x1="330" y1="70" x2="540" y2="70" stroke="#888" stroke-width="1" stroke-dasharray="5,4" />  
 <line x1="470" y1="270" x2="540" y2="270" stroke="#888" stroke-width="1" stroke-dasharray="5,4" />  
   
 <line x1="170" y1="200" x2="170" y2="74" stroke="`#c0392b`" stroke-width="2.5" />  
 <polygon points="170,70 164,84 176,84" fill="`#c0392b`" />  
 <text x="158" y="140" font-size="14" fill="`#c0392b`" text-anchor="end">Ea(fwd)</text>  
   
 <line x1="500" y1="270" x2="500" y2="74" stroke="`#7d3c98`" stroke-width="2.5" />  
 <polygon points="500,70 494,84 506,84" fill="`#7d3c98`" />  
 <text x="512" y="175" font-size="14" fill="`#7d3c98`">Ea(rev)</text>  
   
 <line x1="565" y1="200" x2="565" y2="266" stroke="`#1e8449`" stroke-width="2.5" />  
 <polygon points="565,270 559,256 571,256" fill="`#1e8449`" />  
 <text x="575" y="240" font-size="14" fill="`#1e8449`">ΔH (negative)</text>  
   
 <text x="110" y="190" font-size="14" fill="#222">Reactants</text>  
 <text x="400" y="295" font-size="14" fill="#222">Products</text>  
 <text x="330" y="58" font-size="14" fill="#222" text-anchor="middle">Transition state</text>  
</svg>

Read the diagram like a map:

- **Reactants** sit at the left plateau; **products** at the right plateau.
- The **vertical gap between the two plateaus** is $\Delta H$. Here products are *lower*, so $\Delta H < 0$: exothermic.
- The **peak** is the **transition state**: the arrangement of atoms at the very top of the hill, where old bonds are partly broken and new bonds are partly formed.
- The **uphill climb from reactants to the peak** is the **forward activation energy**, $E_{a,\text{fwd}}$: the minimum energy needed to react in the forward direction.
- The **climb from products back up to the same peak** is the **reverse activation energy**, $E_{a,\text{rev}}$: what the reverse reaction must overcome.

#### Stage 3: The abstract invariant rule

Both barriers are measured to the *same* peak, so the three vertical distances in the diagram are linked by geometry. Going from reactants *up* to the peak, then *down* to products gives:

$$
E_{a,\text{fwd}} - E_{a,\text{rev}} = \Delta H
$$

Rearranged to isolate one unknown (a skill you have):

$$
E_{a,\text{rev}} = E_{a,\text{fwd}} - \Delta H
$$

This is a statement of **conservation of energy**: energy is a state function (ch01.it05 idea), so the net energy change from reactants to products is the same however you split the trip into "up" and "down." Check the sign logic with the diagram: for an exothermic reaction $\Delta H < 0$, so $E_{a,\text{rev}} = E_{a,\text{fwd}} + |\Delta H|$. The reverse barrier is *taller*, because from the product side you must climb the forward barrier *plus* the extra depth you descended.

**Boundary condition:** this relationship is exact for a single elementary step with $\Delta H$ taken as the energy difference between reactants and products. For multi-step reactions, the overall $\Delta H$ still equals the net energy change, but there are several peaks; that is a later topic and we do not use it here.

---

### Worked Example 1: Reading a profile

**Problem.** An energy profile for a single-step reaction shows: reactants at 50 kJ/mol, transition state at 130 kJ/mol, products at 20 kJ/mol. Find $E_{a,\text{fwd}}$, $E_{a,\text{rev}}$, and $\Delta H$, and state whether the reaction is exothermic or endothermic.

**Step 1: Forward barrier = peak minus reactants.**  
Rationale: the forward activation energy is the climb that starts at the reactant level.

$$
E_{a,\text{fwd}} = 130 - 50 = 80 \text{ kJ/mol}
$$

**Step 2: Reverse barrier = peak minus products.**  
Rationale: the reverse reaction starts at the product level and must climb to the same peak.

$$
E_{a,\text{rev}} = 130 - 20 = 110 \text{ kJ/mol}
$$

**Step 3: ΔH = products minus reactants** (the same "final minus initial" rule as ch01.it03).

$$
\Delta H = 20 - 50 = -30 \text{ kJ/mol}
$$

**Step 4: Cross-check with the invariant rule.**

$$
E_{a,\text{fwd}} - E_{a,\text{rev}} = 80 - 110 = -30 \text{ kJ/mol} = \Delta H \;\checkmark
$$

**Step 5: Classify.** $\Delta H < 0$, so **exothermic**. Products are lower than reactants.

**Takeaway:** the reaction is exothermic *and* has a barrier of 80 kJ/mol. Both facts are true at once; they answer different questions.

---

### Faded Example 2: Your turn on an endothermic profile

**Problem.** A single-step reaction has $E_{a,\text{fwd}} = 95$ kJ/mol and $\Delta H = +40$ kJ/mol. The reactants are at 10 kJ/mol on the energy axis.

> [!question] Step A  
> At what energy is the transition state? (Hint: the forward barrier is measured up from the reactants.)

> [!check]- Answer & Why  
> $10 + 95 = 105$ kJ/mol. The forward barrier is the climb from the reactant level to the peak, so peak = reactants + $E_{a,\text{fwd}}$.

> [!question] Step B  
> At what energy are the products, and what is $E_{a,\text{rev}}$?

> [!check]- Answer & Why  
> Products: $10 + 40 = 50$ kJ/mol (since $\Delta H$ = products − reactants and it is positive, products sit *higher*). Reverse barrier: peak minus products $= 105 - 50 = 55$ kJ/mol. Cross-check: $E_{a,\text{rev}} = E_{a,\text{fwd}} - \Delta H = 95 - 40 = 55$ ✓. Notice that for an endothermic step the *reverse* barrier is the smaller one, because the reverse reaction goes downhill overall.

> [!question] Step C  
> Sketch it mentally: is the forward barrier always at least as large as $\Delta H$ for an endothermic reaction? Why or why not?

> [!check]- Answer & Why  
> Yes. The peak must be at or above both plateaus. Since products are $\Delta H$ above reactants, the climb from reactants to the peak must be at least $\Delta H$. Equivalently, $E_{a,\text{rev}} = E_{a,\text{fwd}} - \Delta H$ cannot be negative. An endothermic reaction therefore always has $E_{a,\text{fwd}} \ge \Delta H$.

---

### First-Principles Mechanism & Misconceptions

#### Why is there a hill at all?

Recall from ch01.it04 that **bond breaking absorbs energy** and **bond forming releases energy**. In a collision, the old bonds begin to stretch and weaken *before* the new bonds have formed enough to pay the energy back. At the midpoint, you have paid a large part of the bond-breaking cost but received only part of the bond-forming reward. That unpaid balance is the hill.

```mermaid
flowchart LR
    A["Collision carries kinetic energy"] --> B["Kinetic energy converts to potential energy as old bonds stretch"]
    B --> C{"Enough energy to reach the peak?"}
    C -- "Yes, and orientation suitable" --> D["Transition state: old bonds partly broken, new bonds partly formed"]
    D --> E["New bonds finish forming, energy released"]
    E --> F["Products"]
    C -- "No" --> G["Molecules slide back, separate unchanged"]
```

Two conditions from the collision model appear here: *enough energy* (the peak) and *suitable orientation* (only some alignments let bond-forming begin as bond-breaking proceeds).

#### What exactly is the transition state?

The **transition state** is the highest-energy arrangement of atoms along the path. It is a *fleeting configuration*, not a substance. Because it sits at a **maximum** of energy (a peak, not a dip), any slight nudge sends it tumbling toward either reactants or products. A molecule that sits in a *dip* can hang around; the transition state sits on a *peak*, so it has essentially no lifetime of its own.

---

#### Misconception 1: "A more exothermic reaction must be faster."

> [!question] Predict  
> Reaction X: $\Delta H = -400$ kJ/mol, $E_{a,\text{fwd}} = 150$ kJ/mol.  
> Reaction Y: $\Delta H = -50$ kJ/mol, $E_{a,\text{fwd}} = 20$ kJ/mol.  
> Same temperature, same concentrations. Which has the faster forward rate, using only the collision model? Decide before opening.

> [!check]- Refute & Repair  
> **Refute.** Reaction Y is faster. At a given temperature, far more collisions carry 20 kJ/mol than carry 150 kJ/mol, so far more collisions get over Y's lower barrier. Reaction X releases eight times more heat, but that heat comes *after* the peak. A collision does not know how much energy will be released later; it only has to supply $E_{a,\text{fwd}}$ up front.
>
> **Repair.** Keep two separate questions in your head:
>
> - *How much energy is released overall?* Read $\Delta H$ from the vertical gap between plateaus.
> - *How quickly does it start?* Read $E_{a,\text{fwd}}$ from the height of the hill above the reactants.
>
> **Where the intuition comes from:** large heat release often feels like "the reaction really wants to go." That is a statement about energy *direction* (thermodynamics), not *speed* (kinetics). Hydrogen burning in oxygen is hugely exothermic ($\Delta H \approx -286$ kJ per mole of H₂O formed from liquid water), yet a mixture sits stable at room temperature until a spark supplies the initial energy to get some molecules over the barrier.
>
> **Boundary:** *within a family of very similar reactions*, chemists sometimes see barriers shrink as exothermicity grows. That is a trend among related cases, not a law. For an unseen system, never infer speed from $\Delta H$ alone.

#### Misconception 2: "The transition state is an intermediate you could isolate."

> [!question] Predict  
> A chemist claims: "I'll cool the flask very, very cold, trap the transition state in a vial, and weigh it." Is this plausible? Think about whether the transition state sits in a dip or on a peak.

> [!check]- Refute & Repair  
> **Refute.** It is not possible. A species you could isolate must sit in an **energy dip**: if it is disturbed slightly, it falls back *into* the dip, so it persists. The transition state sits at an energy **maximum**: any disturbance sends it downhill to reactants or products. It lasts roughly the time of one bond vibration, with no stable existence to cool, trap, or weigh.
>
> **Repair.** Think "peak on the path," not "stop on the path." Reactants and products are the valleys you can bottle. The transition state is the *top of the pass* between them: you can walk through it but not camp there.
>
> **Boundary:** later in this course you will meet reaction **intermediates** in *multi-step* paths. Those sit in shallow dips between two peaks and can sometimes be detected. This unit's one-hump picture has none; the label "transition state" applies only to the peak.

---

#### Kinetic control vs. thermodynamic control (first contrast)

Because speed and stability are separate questions, a reactant can sometimes form two different products. Suppose A can become **P₁** or **P₂**:

|  | Path to P₁ | Path to P₂ |
| --- | --- | --- |
| Forward barrier | Low | High |
| Product energy | Higher (less stable) | Lower (more stable) |

At **low temperature** (few collisions carry enough energy to cross the high barrier, and products cannot easily climb back out), most molecules take the low-barrier path and P₁ dominates. This is **kinetic control**: the product that forms *fastest* wins. At **high temperature**, and if given long enough for products to climb back up and re-form reactants, molecules shuffle between outcomes until the most stable product, P₂, accumulates. This is **thermodynamic control**: the product that is *lowest in energy* wins. *Both* ideas rest on the same profile; what differs is whether the reverse barriers can be crossed during the experiment.

**Boundary:** the second regime requires the reverse reactions to actually happen at the available temperature. We return to why in the next unit and in the equilibrium chapter; for now, notice that **barrier height decides speed, and energy difference decides stability**.

---

### Contrasting Cases

| Feature | Case 1: Methane burning in air | Case 2: Diamond → graphite | Case 3 (non-example): "Reaction coordinate" mistaken for time |
| --- | --- | --- | --- |
| $\Delta H$ | Strongly negative (≈ −890 kJ/mol) | Slightly negative (≈ −2 kJ/mol) | Not applicable |
| Forward barrier | Large at room temperature (needs a flame or spark) | Enormous at room temperature | Not applicable |
| Observed at 25 °C | No visible reaction until ignited | No visible change over human lifetimes | Not applicable |
| What it teaches | Big release of energy does **not** guarantee a fast start | Even a favorable direction can be frozen by a high barrier | The horizontal axis shows *progress*, **not** clock time; a reaction can spend most of real time waiting at the reactant plateau for a high-energy collision |

**What the cases share.** In Cases 1 and 2, *both* reactions are downhill in energy and *both* are kinetically blocked at room temperature. In both, the profile makes this obvious: a negative $\Delta H$ (plateau drop) coexists with a large $E_{a,\text{fwd}}$ (tall hill).

**What differs.** Case 1 has a huge drop but is kinetically blocked only until a spark supplies energy; once a few molecules react, the heat released raises the temperature of neighbors, more collisions clear the barrier, and the reaction sustains itself. Case 2 has a barrier so tall that effectively no collisions clear it at room temperature, so nothing ever "lights" the next molecule. [Inference: diamond's barrier is large because converting it requires breaking many strong carbon–carbon bonds in a rigid network; this is a qualitative explanation rather than a computed value.]

**The non-example's lesson.** A common slip is reading the diagram left to right as a movie that plays at constant speed. It does not. It plots *energy against how far along the bond-rearrangement a single successful event has progressed*.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, explain *why* a hill exists between reactants and products even for a reaction that releases heat overall. Use the terms "bond breaking," "bond forming," and "transition state."

> [!check]- Answer & Why  
> In a collision, old bonds stretch and begin to break (absorbing energy) before the new bonds are formed enough to release energy back. At the midpoint, the transition state, the energy cost of breaking has been paid in part, but the reward of forming has been collected only in part, so the energy is at a maximum. Heat is released overall only after the new bonds finish forming and the system slides down to the product level.

> [!question] 2. Discrimination  
> A profile shows reactants at 30 kJ/mol, transition state at 85 kJ/mol, products at 5 kJ/mol. Which of the following are true? (i) $E_{a,\text{fwd}} = 55$ kJ/mol. (ii) $E_{a,\text{rev}} = 80$ kJ/mol. (iii) $\Delta H = +25$ kJ/mol. (iv) The reaction is exothermic. (v) The transition state could be isolated if cooled enough.

> [!check]- Answer & Why  
> **True: (i), (ii), (iv).** $E_{a,\text{fwd}} = 85 - 30 = 55$ ✓. $E_{a,\text{rev}} = 85 - 5 = 80$ ✓. $\Delta H = 5 - 30 = -25$ kJ/mol, so (iii) is false (sign error: products minus reactants is negative) and the reaction is exothermic, so (iv) is true. (v) is false: the transition state is a peak, not a dip, so it cannot be isolated. Cross-check: $E_{a,\text{fwd}} - E_{a,\text{rev}} = 55 - 80 = -25 = \Delta H$ ✓.

> [!question] 3. Novel transfer  
> Two single-step reactions are run at the same temperature and concentration.
>
> - Reaction P: $\Delta H = -180$ kJ/mol, $E_{a,\text{fwd}} = 120$ kJ/mol.
> - Reaction Q: $\Delta H = +30$ kJ/mol, $E_{a,\text{fwd}} = 45$ kJ/mol.
>
> (a) Which has the faster forward rate, per the collision model? (b) Find $E_{a,\text{rev}}$ for each. (c) A student says "P must be faster because it releases so much more heat." Respond in one or two sentences.

> [!check]- Answer & Why  
> (a) **Q is faster.** Its forward barrier (45) is much lower than P's (120), so many more collisions carry enough energy. (b) $E_{a,\text{rev}}(P) = 120 - (-180) = 300$ kJ/mol. $E_{a,\text{rev}}(Q) = 45 - 30 = 15$ kJ/mol. (c) Heat released is measured *after* the peak, whereas the forward rate depends on the height of the climb *before* the peak; "more exothermic" and "faster" are separate questions. Notice also that Q, though slower to reverse than... in fact Q's *reverse* is very easy (barrier of just 15 kJ/mol), which previews why endothermic reactions are easily undone. [Inference on that last remark: its quantitative consequences belong to the equilibrium chapter.]

> [!question] 4. Spiral link (ch01.it04, bond enthalpies)  
> Using the bond-enthalpy idea "bonds broken absorb, bonds formed release," explain why for a *single elementary step* the forward activation energy is expected to be less than the total energy of all the bonds that will eventually break. (Hint: think about what is happening at the transition state.)

> [!check]- Answer & Why  
> At the transition state the old bonds are only *partly* broken and the new bonds are already *partly* formed, so some of the energy cost of breaking is paid back at the same moment. Therefore the net energy needed to reach the peak is smaller than the full cost of completely breaking all old bonds. [Inference: this is a qualitative argument; the actual barrier depends on how much new-bond formation has occurred by the peak, which varies from reaction to reaction.] This also shows why $\Delta H$ from bond enthalpies (full break, then full form) is a statement about the plateaus, while $E_a$ is a statement about the peak.

> [!question] 5. Spiral link (ch04.it02, collision model) and boundary  
> State the two conditions the collision model gives for a successful reaction, and say which of them the *height* of the energy-profile peak represents. Then state one limitation of the one-hump energy profile.

> [!check]- Answer & Why  
> The two conditions are (1) enough energy and (2) suitable orientation. The peak height represents condition 1: the energy that colliding molecules must carry. The orientation condition is not shown on the vertical axis (it affects how many collisions *can* succeed, not the barrier height in this simplified picture). **Limitation:** a one-hump curve represents a single elementary step along a simplified one-dimensional reaction coordinate; real reactions with several steps have several humps and dips, and the horizontal axis is progress, not time.

---

### Retention Anchors

**Lean primitives**

- **Energy profile:** potential energy (vertical) vs. reaction coordinate (horizontal, progress not time).
- **Transition state:** the peak; a fleeting configuration, not a substance.
- **$E_{a,\text{fwd}}$** = peak − reactants. **$E_{a,\text{rev}}$** = peak − products.
- **$\Delta H$** = products − reactants = $E_{a,\text{fwd}} - E_{a,\text{rev}}$.

**Causal edges**

- Bond breaking runs ahead of bond forming → energy rises to a peak → hill.
- Higher $E_{a,\text{fwd}}$ → fewer collisions carry enough energy → slower forward rate.
- $\Delta H$ is fixed by plateau levels; $E_a$ is fixed by peak height. They answer different questions: *how much energy is released* vs. *how hard is the start*.
- Kinetic control (lowest barrier wins) vs. thermodynamic control (lowest energy wins): same profile, different question.

**Refuted misconceptions**

- ✗ "More exothermic ⇒ faster." Heat is released *after* the peak; rate depends on the climb *before* it.
- ✗ "The transition state is an isolable intermediate." It sits on a *peak*, not in a dip, and lasts about one vibration.

**Boundary to remember:** a one-hump profile is a single elementary step on a simplified reaction coordinate.

**Next unit (ch05.it02):** we ask how raising the temperature changes how many collisions clear the barrier, which leads to the Arrhenius equation.
