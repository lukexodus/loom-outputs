## Predicting the Sign of the System's Entropy Change

### Advance Organizer

**Where this fits.** In *Entropy and the Spreading of Energy* (ch02.it02) you saw that energy and particles tend to end up in whichever arrangement has the most microstates, the most distinct ways of arranging the particles and energy that look the same from the outside. In *Balanced Equations and Limiting Reactants* (ch00.it03) you learned that coefficients in a balanced equation are mole ratios.

**The problem this unit solves.** Looking up a number is one thing. Faced with an unfamiliar process, can you say in about thirty seconds whether the system gets more or less spread out? Here "system" means just the chemicals you are watching, and $\Delta S = S_{\text{final}} - S_{\text{initial}}$.

You will build a quick shortcut from three ideas:

1. **Phase ordering:** solid < liquid < gas in entropy.
2. **Net change in moles of gas:** count gas particles before and after.
3. **Mixing, dissolving, and heating:** three common ways to spread particles or energy.

You will also learn where the shortcut stops working. This unit predicts only the *sign* of $\Delta S$, never its size. Whether a reaction actually goes also depends on energy changes, and later units combine the two.

> [!question] Entry Prediction  
> Commit to a guess (positive, negative, or can't tell) for each process before reading on. Use only your particle picture of phases.
>
> 1. $\text{CaCO}_3(s) \rightarrow \text{CaO}(s) + \text{CO}_2(g)$
> 2. $\text{N}_2(g) + 3\,\text{H}_2(g) \rightarrow 2\,\text{NH}_3(g)$
> 3. $\text{NaCl}(s) \rightarrow \text{Na}^+(aq) + \text{Cl}^-(aq)$
>
> > [!check]- Answer & Why
> >
> > 1. **Positive.** A gas appears where there was none, and gas particles roam a huge volume.
> > 2. **Negative.** Four moles of gas become two, so fewer free particles share the space.
> > 3. **Positive** (measured for NaCl). Ions leave a rigid lattice and move freely. The full story has a complication you'll meet below.
> >
> > If you got any wrong, the model below should explain why.

### Intuition to Formalism (Concreteness Fading)

**Concrete scenario: counting spots.** Picture 2 particles that can each sit in any of 3 cells of a box. By the multiplication rule (independent choices multiply), the number of arrangements is $W = 3 \times 3 = 9$. Now double the box to 6 cells. Then $W = 6 \times 6 = 36$.

Using Boltzmann's $S = k_B \ln W$ and the log rule that a ratio inside a log becomes a difference:

$$
\Delta S = k_B \ln 36 - k_B \ln 9 = k_B \ln 4 \approx 1.39\,k_B > 0
$$

More room gives more arrangements, so entropy goes up.

**Representational: what each phase offers a particle.**

| Phase | Particle picture | Positions available | Energy-packet sharing | Entropy |
| --- | --- | --- | --- | --- |
| Solid (s) | Fixed sites in a lattice, vibrating in place | Very few: each particle is stuck to one site | Vibration only | Lowest |
| Liquid (l) | Touching but sliding past one another | Many rearrangements, but still crowded | Vibration plus some sliding | Middle |
| Gas (g) | Far apart, moving freely | Nearly the whole container | Motion through space | Highest |

Melting is a modest jump (particles gain sliding freedom). Boiling is a much bigger jump (particles gain the entire container), and the boiling jump is several times larger than the melting jump for a typical substance.

**Abstract rule.** For a process in a closed system, ask what happens to the *freedom of the particles* (positions and energy). More freedom means $\Delta S > 0$, and less means $\Delta S < 0$. Gas particles contribute vastly more freedom than liquid or solid ones, so the **net change in moles of gas** is usually the dominant clue:

$$
\Delta n_{\text{gas}} = n_{\text{gas, products}} - n_{\text{gas, reactants}}
$$

### First-Principles Mechanism & Misconceptions

**Why the gas count dominates.** Each particle in a gas can occupy almost any position in the container. Each particle in a solid occupies essentially one site. Making or removing a gas particle therefore changes $W$ by an enormous factor, while changes among solids and liquids are comparatively small.

**The three spreaders.**

- **Mixing:** each gas, once mixed, has the whole combined volume available instead of its own part. The same positional logic as the box example gives $\Delta S > 0$.
- **Heating:** more energy shared among the same particles means more ways to distribute energy packets (from ch02.it02), so $\Delta S > 0$ on heating and $\Delta S < 0$ on cooling.
- **Dissolving:** this one is a *competition* between two effects, so it needs care. The solute particles spread out and gain freedom, which raises entropy. But some solutes force nearby water molecules into an orderly arrangement, or are gas molecules squeezed into a liquid, which lowers entropy.

```mermaid
flowchart TD
  A["Balanced equation with phase labels"] --> B["Count gas moles: products minus reactants"]
  B --> C{"Net change in gas moles?"}
  C -->|"more gas"| D["Delta S positive: gas creation dominates"]
  C -->|"less gas"| E["Delta S negative: gas consumption dominates"]
  C -->|"zero"| F{"Another clear change?"}
  F -->|"solid to liquid or gas, mixing, heating, more dissolved particles"| G["Name that factor and give the sign"]
  F -->|"nothing clear, or effects compete"| H["Sign uncertain: shortcut stops here"]
```

#### Worked Example 1: gas creation

Predict the sign of $\Delta S$ for $\text{CaCO}_3(s) \rightarrow \text{CaO}(s) + \text{CO}_2(g)$.

1. **Read the phase labels.** The reactant is a solid and the products are a solid and a gas. *Why first:* phases tell you how much freedom each particle has.
2. **Count gas moles.** Reactants have 0 mol of gas and products have 1 mol, so $\Delta n_{\text{gas}} = +1$. *Why:* coefficients are mole ratios, so 1 formula unit of $\text{CaCO}_3$ yields 1 $\text{CO}_2$.
3. **Picture the particles.** One particle leaves a fixed lattice and becomes free to roam the container.
4. **Conclude.** $\Delta S > 0$. The dominant factor is gas creation.

#### Faded Example 1

Predict the sign of $\Delta S$ for $\text{N}_2(g) + 3\,\text{H}_2(g) \rightarrow 2\,\text{NH}_3(g)$. Fill in the step I left out: count the gas moles on each side.

> [!question] Your turn  
> What are $n_{\text{gas}}$ for reactants and products, what is $\Delta n_{\text{gas}}$, and what is the sign of $\Delta S$?
>
> > [!check]- Answer & Why  
> > Reactants: $1 + 3 = 4$ mol gas. Products: 2 mol gas. $\Delta n_{\text{gas}} = -2$. Four free particles become two, so there are fewer positions and fewer ways to share energy. $\Delta S < 0$, and the dominant factor is gas consumption.

#### Misconception 1: "Dissolving always increases entropy"

> [!question] Predict  
> $\text{CO}_2(g)$ dissolves in water: $\text{CO}_2(g) \rightarrow \text{CO}_2(aq)$. Is $\Delta S$ positive or negative?
>
> > [!check]- Refute & Repair  
> > **Negative.** A gas particle that roamed the whole container is now confined among liquid-water molecules, so it loses a great deal of positional freedom. The word "dissolving" does not decide the sign. What matters is whether particles gain or lose freedom.
> >
> > **Repair:** for dissolving, ask two questions. (1) Does the solute gain freedom? Solid to dissolved gains it, and gas to dissolved loses it. (2) Does the solute order nearby water? Small, highly charged ions such as $\text{Mg}^{2+}$ or $\text{Al}^{3+}$ grip surrounding water molecules strongly, and that ordering can outweigh the freedom gained, which can make $\Delta S$ negative. NaCl (large, singly charged ions) comes out positive overall.

#### Misconception 2: "More moles of product always means more entropy"

> [!question] Predict  
> Propane burns: $\text{C}_3\text{H}_8(g) + 5\,\text{O}_2(g) \rightarrow 3\,\text{CO}_2(g) + 4\,\text{H}_2\text{O}(l)$. Reactants total 6 mol and products total 7 mol, so more moles of product. Is $\Delta S$ positive?
>
> > [!check]- Refute & Repair  
> > **No, it is negative.** Gas moles fall from 6 to 3, since the 4 mol of $\text{H}_2\text{O}$ are liquid and contribute little positional freedom. The total mole count is the wrong thing to count.
> >
> > **Repair:** count *moles of gas only*, because phase labels decide which particles roam freely.

### Contrasting Cases

| Process | $\Delta n_{\text{gas}}$ | Dominant factor | Sign of $\Delta S$ |
| --- | --- | --- | --- |
| $\text{CaCO}_3(s) \rightarrow \text{CaO}(s) + \text{CO}_2(g)$ | $+1$ | Gas created | $+$ |
| $\text{N}_2(g) + 3\,\text{H}_2(g) \rightarrow 2\,\text{NH}_3(g)$ | $-2$ | Gas consumed | $-$ |
| $\text{CO}_2(g) \rightarrow \text{CO}_2(aq)$ | $-1$ | Gas confined in liquid | $-$ |
| $\text{NaCl}(s) \rightarrow \text{Na}^+(aq) + \text{Cl}^-(aq)$ | 0 | Lattice becomes free ions (with a small water-ordering cost) | $+$ |
| Heating a gas from 300 K to 400 K | 0 | More energy shared among same particles | $+$ |
| **Non-example:** $\text{C}(s) + \text{O}_2(g) \rightarrow \text{CO}_2(g)$ | 0 | None clear: one gas becomes another, with a solid vanishing | Can't tell from the shortcut |

The non-example shows the boundary. When gas moles are unchanged and no big phase change or mixing is evident, the shortcut gives you no confident sign. Say "uncertain" rather than guess. (Measured values show the sign here is only slightly positive, but you cannot know that from particle counting alone.)

> [!note] Boundary on what this unit predicts  
> $\Delta S$ compares start and end. It does not say how fast a process happens or by which path it goes, because entropy is a state function (it depends only on the state). A system can have $\Delta S > 0$ and still be very slow to change. Later chapters on kinetics cover speed. The contrast between kinetic and thermodynamic control comes later too, once energy and entropy are combined.

### Exit Check (Unassisted Production)

> [!question] Mechanism recall  
> In your own words, why does a gas have higher entropy than the same substance as a liquid? Use particles, positions, and microstates.
>
> > [!check]- Answer & Why  
> > Gas particles are far apart and can be almost anywhere in the container, so there are vastly more arrangements (larger $W$). Liquid particles are touching and can only rearrange locally. Since $S = k_B \ln W$, the larger $W$ means the larger $S$.

> [!question] Discrimination  
> Give the sign of $\Delta S$ and the dominant factor for each:  
> (a) $2\,\text{SO}_2(g) + \text{O}_2(g) \rightarrow 2\,\text{SO}_3(g)$  
> (b) $\text{Hg}(l) \rightarrow \text{Hg}(s)$  
> (c) Mixing $\text{N}_2(g)$ and $\text{Ar}(g)$ (each initially in its own half of a box) by removing a divider  
> (d) $2\,\text{Mg}(s) + \text{O}_2(g) \rightarrow 2\,\text{MgO}(s)$
>
> > [!check]- Answer & Why  
> > (a) **Negative.** Gas moles go from 3 to 2. (b) **Negative.** Freezing removes sliding freedom. (c) **Positive.** Each gas can now spread through twice the volume. (d) **Negative.** One mole of gas is consumed and only solids remain.

> [!question] Novel transfer  
> Predict the sign of $\Delta S$ for $\text{Ba(OH)}_2\cdot 8\text{H}_2\text{O}(s) + 2\,\text{NH}_4\text{SCN}(s) \rightarrow \text{Ba(SCN)}_2(aq) + 2\,\text{NH}_3(g) + 10\,\text{H}_2\text{O}(l)$ and name the dominant factor. Then predict $\text{N}_2(g) + \text{O}_2(g) \rightarrow 2\,\text{NO}(g)$ and say whether the shortcut can decide it.
>
> > [!check]- Answer & Why  
> > First reaction: **positive.** Gas is created ($\Delta n_{\text{gas}} = +2$), and rigid solids become a liquid and dissolved ions. Both effects point the same way, so any water-ordering cost does not overturn the sign. Second reaction: $\Delta n_{\text{gas}} = 2 - 2 = 0$ and there is no phase change or mixing, so the shortcut **cannot decide** the sign. It is the same boundary as the non-example above.

> [!question] Spiral link (ch02.it01 and ch00.it01)  
> A container holds 3 gas particles. If its volume doubles (each particle now has twice as many positions), by what factor does $W$ change, and what is $\Delta S$ in units of $k_B$? Is the sign what your particle picture predicts?
>
> > [!check]- Answer & Why  
> > Each particle's positions double, and the multiplication rule gives $2 \times 2 \times 2 = 8$, so $W$ rises by a factor of 8. $\Delta S = k_B \ln 8 = 3k_B \ln 2 \approx 2.08\,k_B > 0$. This matches the picture: gas particles with more room gain freedom, so entropy rises.

### Retention Anchors

- **Primitive:** $\Delta S > 0$ when particles gain positional or energy-sharing freedom, and $\Delta S < 0$ when they lose it.
- **Phase ordering:** $S_{\text{solid}} < S_{\text{liquid}} < S_{\text{gas}}$. Boiling is a much bigger jump than melting.
- **Main shortcut:** count $\Delta n_{\text{gas}}$ (gas moles only, not total moles), and let its sign set the sign of $\Delta S$.
- **Three spreaders:** mixing, heating, and dissolving. Dissolving is a competition between solute freedom and water or gas ordering.
- **Refuted:** "dissolving always raises entropy" (counterexample: $\text{CO}_2(g)$ dissolving). "More product moles means more entropy" (counterexample: propane combustion, where gas moles fall).
- **Boundary:** the shortcut weakens when $\Delta n_{\text{gas}} = 0$ or when dissolved ions order water strongly. In those cases, say "uncertain."
- **Scope:** this predicts the sign of $\Delta S$ for the system, which is one ingredient only. It says nothing about speed (kinetics) or about whether a reaction goes.
