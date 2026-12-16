## Regulating Activity: Allostery, Feedback Inhibition, and Environment

### Advance Organizer

So far you have treated inhibitors as outside molecules that slow an enzyme. Cells also use molecules **they make themselves** to speed up or slow down their own enzymes. The problem being solved is **matching supply to demand**: make more of a molecule when it is being used up, and less when it is piling up.

Four refreshers:

- **Inhibitor types:** a competitive inhibitor raises the apparent $K_m$, a pure noncompetitive one lowers $V_{max}$, and each effect is read from how the rate curve changes.
- **Allostery:** a protein flips between shapes, and binding at one site can shift which shape is common, changing activity at a distant site.
- **Steady state:** in a pathway, a level stays constant when the rate making a molecule equals the rate removing it, and that shared rate is the **flux**.
- **pH and pKa:** a group is half protonated (half holding its H⁺) when pH equals its pKa.

This unit adds three ideas: S-shaped allosteric enzymes, feedback inhibition, and the effects of pH and temperature.

---

> [!question] Entry Prediction  
> A bacterium makes the amino acid **isoleucine** from another amino acid, **threonine**, through a chain of enzymes. Isoleucine inhibits the *first* enzyme in the chain. Suddenly the cell's use of isoleucine drops to a quarter of what it was.
>
> Once things settle, does each of these go **up** or **down**?
>
> 1. The isoleucine level
> 2. The rate of the first step
> 3. The levels of the in-between molecules
>
> Write down three answers before reading on.

> [!check]- Answer & Why  
> **Isoleucine up, first-step rate down, intermediates down.**
>
> Isoleucine is being removed more slowly, so it builds up. The extra isoleucine slows the entrance to the chain. Less material enters, so less is waiting in the middle.
>
> If you said "intermediates up", you were probably picturing a blockage at the end of the chain. Here the throttle is at the **start**.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete enzyme with an S-shaped curve

The first enzyme in this chain is **threonine deaminase**. It is built from four **subunits** (separate folded chains joined into one protein), each with an active site.

Its rate does not follow the hyperbola $v = V_{max}[S]/(K_m+[S])$. It follows an **S-shaped** (**sigmoidal**) curve: sluggish at low substrate, then steeply rising, then flat.

The numbers below are illustrative, chosen for easy arithmetic:

| Threonine $[S]$ (µM) | 2.5 | 5 | 10 | 20 | 40 |
| --- | --- | --- | --- | --- | --- |
| Hyperbola, % of $V_{max}$ | 20 | 33 | 50 | 67 | 80 |
| S-shaped, % of $V_{max}$ | 6 | 20 | 50 | 80 | 94 |

Both reach half speed at 10 µM. The S-shaped enzyme changes much more sharply around that point.

A simple formula that reproduces this S shape is the **Hill equation**:

$$
\frac{v}{V_{max}} = \frac{[S]^n}{K_{0.5}^n + [S]^n}
$$

- $K_{0.5}$ is the substrate level giving half-maximal rate. It plays the role of $K_m$, but we rename it because the simple $E \to ES$ model behind $K_m$ no longer applies.
- $n$, the **Hill coefficient**, measures steepness. With $n=1$ you get the ordinary hyperbola. The table used $n=2$.

#### Step 2: Why it is S-shaped

Each enzyme molecule has two main shapes:

- **T state** ("tense"): binds substrate weakly.
- **R state** ("relaxed"): binds substrate tightly.

```mermaid
flowchart LR
    T["T state: weak substrate binding"] <--> R["R state: tight substrate binding"]
    S["Substrate: threonine"] -->|"binds R better"| R
    A["Activator: valine"] -->|"binds R better"| R
    I["Inhibitor: isoleucine"] -->|"binds T better"| T
```

At low threonine, most enzyme molecules sit in T. When one threonine does bind, it helps hold the whole four-part enzyme in R. The **other** sites are now tight binders too. Binding at one site makes binding at the others easier, which is called **cooperativity**.

So each added bit of substrate does two jobs: it fills sites, and it converts more enzyme into the better-binding form. That double effect makes the steep middle of the S.

A molecule that regulates by binding somewhere other than the active site is an **allosteric effector**.

#### Step 3: Effectors slide the curve

(svg_diagram) Threonine deaminase model: rate versus substrate with activator or inhibitor.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 310" role="img" style="max-width:100%;height:auto">  
<title>(svg_diagram) Allosteric activator shifts the S-curve left, inhibitor shifts it right</title>  
<path d="M60 30 V250 H480" fill="none" stroke="currentColor" stroke-width="1.5" />  
<path d="M60 140 H480" fill="none" stroke="currentColor" stroke-width="0.7" stroke-dasharray="2 4" />  
<polyline fill="none" stroke="`#2e9e5b`" stroke-width="2.5" points="60,250 73,237 86,206 113,140 139,98 165,74 218,52 270,43 375,36 480,33" />  
<polyline fill="none" stroke="currentColor" stroke-width="2.5" points="60,250 73,247 86,237 113,206 139,171 165,140 218,98 270,74 375,52 480,43" />  
<polyline fill="none" stroke="`#d9534f`" stroke-width="2.5" stroke-dasharray="7 4" points="60,250 73,249 86,247 113,237 139,223 165,206 218,171 270,140 375,98 480,74" />  
<g fill="currentColor" font-size="12" font-family="sans-serif">  
<text x="52" y="254" text-anchor="end">0</text>  
<text x="52" y="144" text-anchor="end">50</text>  
<text x="52" y="34" text-anchor="end">100</text>  
<text x="60" y="268" text-anchor="middle">0</text>  
<text x="165" y="268" text-anchor="middle">10</text>  
<text x="270" y="268" text-anchor="middle">20</text>  
<text x="375" y="268" text-anchor="middle">30</text>  
<text x="480" y="268" text-anchor="middle">40</text>  
<text x="270" y="288" text-anchor="middle">Threonine (µM)</text>  
<text x="60" y="18">Rate (% of Vmax)</text>  
<text x="300" y="185">solid green: + activator (K = 5)</text>  
<text x="300" y="203">solid plain: enzyme alone (K = 10)</text>  
<text x="300" y="221">dashed red: + inhibitor (K = 20)</text>  
</g>  
</svg>

**Worked example.** Threonine is 10 µM. Isoleucine binds and raises $K_{0.5}$ from 10 to 20 µM. How much does the rate fall?

1. **Without inhibitor:** $10^2/(10^2+10^2) = 100/200 = 50\%$. We start here to get a baseline.
2. **With inhibitor:** $10^2/(20^2+10^2) = 100/500 = 20\%$. Only $K_{0.5}$ changes, because isoleucine favors T and so more threonine is needed to pull the enzyme into R.
3. **Compare:** the rate falls from 50% to 20% of $V_{max}$, a 60% drop.
4. **Check a high substrate level:** at 200 µM the inhibited rate is $40000/40400 = 99\%$. Enough threonine can still pull the enzyme into R.

Valine does the reverse: it favors R, lowers $K_{0.5}$, and in the real enzyme also makes the curve less S-shaped.

**Abstract rule:** an effector changes activity by changing the **T : R population balance**. Favoring R moves the curve left (activation). Favoring T moves it right (inhibition).

#### Step 4: Put the enzyme in a pathway

A **committed step** is the first step whose product has essentially only one destination. Threonine can still go into proteins, but once it becomes α-ketobutyrate here, it is headed toward isoleucine.

**Feedback inhibition** means an end product inhibits an early committed step of its own pathway.

The real chain has five enzymes. This model shortens it to three:

```mermaid
flowchart LR
    S["Threonine"] --> E1["E1: threonine deaminase"]
    E1 --> A["A: alpha-ketobutyrate"]
    A --> E2["E2"]
    E2 --> B["B"]
    B --> E3["E3"]
    E3 --> P["P: isoleucine"]
    P --> D["Demand: protein building"]
    P -.->|"inhibits"| E1
```

#### Step 5: Worked example of supply meeting demand

At a fixed threonine level, suppose E1's rate depends on product $P$ like this:

$$
v_1 = \frac{100}{1 + ([P]/10)^2} \quad \text{µM/s}
$$

E2 is an ordinary enzyme with $v_2 = 200[A]/(30+[A])$. Demand is set by how fast the cell builds protein.

**Find the steady state when demand is 80 µM/s.**

1. **Set the flux.** At steady state, every step carries what demand removes: $J = 80$. Otherwise some level would still be changing.
2. **Find P.** E1 must supply 80: $100/(1+([P]/10)^2) = 80$, so $([P]/10)^2 = 0.25$ and $[P] = 5$ µM.
3. **Find A.** E2 must pass 80: $200[A]/(30+[A]) = 80$, so $[A] = 20$ µM.

**Now demand drops to 20 µM/s.** Follow the states in order:

| Moment | $[P]$ (µM) | E1 supply | Demand | What happens next |
| --- | --- | --- | --- | --- |
| Old steady state | 5 | 80 | 80 | Nothing changes |
| Demand just dropped | 5 | 80 | 20 | $P$ rises |
| Partway | 10 | 50 | 20 | $P$ still rises, more slowly |
| New steady state | 20 | 20 | 20 | $P$ holds |

4. **Find the new A.** $200[A]/(30+[A]) = 20$, so $[A] = 3.3$ µM.

The result: flux fell fourfold, $P$ rose from 5 to 20 µM, and $A$ fell from 20 to 3.3 µM. Nobody "told" E1 about demand. The product level **carried the message**.

This is **negative feedback**: a rise in $P$ causes changes that oppose further rise.

#### Step 6: Faded example (you finish it)

A different pathway has the same layout, with $v_1 = 60/(1+([P]/4)^2)$ and $v_2 = 90[A]/(10+[A])$.

Worked part, at demand = 30 µM/s: $1+([P]/4)^2 = 2$, so $[P] = 4$ µM. Then $90[A]/(10+[A]) = 30$, so $[A] = 5$ µM.

> [!question] Your turn
>
> 1. Demand falls to 12 µM/s. Find the new $[P]$ and $[A]$.
> 2. Demand instead rises to 72 µM/s. Is there a steady state?

> [!check]- Answer & Why
>
> 1. $60/(1+([P]/4)^2) = 12$ gives $([P]/4)^2 = 4$, so $[P] = 8$ µM. Then $90[A]/(10+[A]) = 12$ gives $[A] \approx 1.5$ µM. Product doubles, and the intermediate falls because E2 now has less to carry.
> 2. **No.** E1 can supply at most 60 µM/s, even with no product present. Removal exceeds supply, so $P$ drains toward zero and the cell gets only about 60. Feedback can release the brake, but it cannot add capacity.

#### Step 7: pH, with two groups that must be in the right form

Picture an active site with two side chains that do the chemistry:

- **Group 1** (pKa 6) works only **without** its proton, so that it can accept one.
- **Group 2** (pKa 8) works only **with** its proton, so that it can donate it.

Assuming the two ionize independently, use the plug-in rules:

$$
f_1 = \frac{1}{1+10^{(6-\text{pH})}}, \qquad f_2 = \frac{1}{1+10^{(\text{pH}-8)}}
$$

The active fraction is $f_1 \times f_2$, because one enzyme needs **both** conditions at once.

| pH | Group 1 ready | Group 2 ready | Both ready |
| --- | --- | --- | --- |
| 5 | 0.09 | 1.00 | 0.09 |
| 6 | 0.50 | 0.99 | 0.50 |
| 7 | 0.91 | 0.91 | **0.83** |
| 8 | 0.99 | 0.50 | 0.50 |
| 9 | 1.00 | 0.09 | 0.09 |

The curve is **bell-shaped**. Too acidic, and group 1 is stuck holding a proton. Too basic, and group 2 has lost the proton it needs. The optimum lies midway between the two pKa values, and each side of the bell falls off near one of them.

#### Step 8: Temperature, with two effects multiplied

$$
\text{activity} \propto (\text{speed of each folded enzyme}) \times (\text{fraction still folded})
$$

| Temperature (°C) | 20 | 30 | 40 | 50 | 60 |
| --- | --- | --- | --- | --- | --- |
| Speed per folded enzyme | 1 | 2 | 4 | 8 | 16 |
| Fraction folded | 1.00 | 0.99 | 0.90 | 0.40 | 0.05 |
| **Measured activity** | 1.0 | 2.0 | **3.6** | 3.2 | 0.8 |

These are illustrative values. At first the speed gain wins. Later the loss of folded enzyme wins.

---

### First-Principles Mechanism & Misconceptions

#### Why speed rises, then collapses

**The rise** comes from activation barriers. Temperature reflects average molecular kinetic energy, with a spread around it. Going from 30 to 40 °C raises the average by only about 3% (303 K to 313 K). But the small group of molecules energetic enough to cross the barrier grows much more, often about **twofold** for enzyme reactions. This doubling is a rough guide, not a law.

**The collapse** comes from the folded state being only marginally stable. For unfolding, $\Delta G = \Delta H - T\Delta S$. Unfolding costs bond energy (positive $\Delta H$) but gains many arrangements (positive $\Delta S$). As $T$ rises, the $T\Delta S$ term grows until unfolding is favored. In terms of $V_{max} = k_{cat}[E]_{total}$, heat raises $k_{cat}$ while shrinking the amount of **working** enzyme.

#### Why sharpness helps feedback

Using $v_1 = 100/(1+([P]/10)^n)$, compare how much $P$ must change to move the flux between 80 and 20:

| Steepness $n$ | $[P]$ at flux 80 | $[P]$ at flux 20 | Change in $[P]$ |
| --- | --- | --- | --- |
| 1 | 2.5 | 40 | 16-fold |
| 2 | 5 | 20 | 4-fold |
| 4 | 7.1 | 14 | 2-fold |

A steeper response holds the product level **steadier** across the same range of demand.

#### Misconception 1: "Feedback inhibition switches the pathway off"

> [!question] Predict  
> In the model $v_1 = 100/(1+([P]/10)^2)$, product reaches 30 µM, three times the half-inhibition level. What is the flux?

> [!check]- Answer & Why  
> $100/(1+9) = 10$ µM/s. The pathway is still running.

**Refute:** each enzyme molecule keeps binding and releasing isoleucine and flipping between T and R. Across the whole population, a *fraction* is active at any moment.

**Repair:** think of a **dimmer**, not a light switch. Flux is throttled in a graded way until supply matches demand. It can get very low, but the graded response is what lets it track demand.

#### Misconception 2: "Hotter always means a faster enzyme"

> [!question] Predict  
> Using the temperature table, you warm the enzyme from 40 °C to 60 °C. Each folded enzyme is now 4 times faster. What happens to measured activity?

> [!check]- Answer & Why  
> It **falls**, from 3.6 to 0.8. The fraction folded drops from 0.90 to 0.05, an 18-fold loss that overwhelms the 4-fold speed gain.

**Refute:** the barrier-crossing rule applies to molecules that still have an active site.

**Repair:** always ask two questions. How fast is each working enzyme? How many are still working?

#### Boundary conditions: where these models break

- **Capacity:** feedback matches demand only between near-zero flux and E1's maximum.
- **Substrate override:** an inhibitor that only raises $K_{0.5}$ weakens when substrate piles very high. Some effectors lower $V_{max}$ instead.
- **Hill equation:** it is a curve-fitting description, not a full mechanism. $n$ need not equal the number of binding sites.
- **Fixed demand:** we treated demand as independent of $[P]$. Real consuming enzymes respond to $[P]$ too.
- **pH optima:** they shift with temperature, salt, and substrate, and extreme pH can also unfold the enzyme.
- **Temperature optima:** they depend on **how long** you measure. Unfolding and damage take time, so a 1-minute test often shows a higher optimum than a 1-hour test.

---

### Contrasting Cases

#### Three ways to slow an enzyme

| Feature | Allosteric inhibitor (this example) | Competitive inhibitor | Pure noncompetitive inhibitor |
| --- | --- | --- | --- |
| Binding site | Separate regulatory site | Active site | Separate site |
| Curve shape in our cases | S-shaped, shifted right | Hyperbola, shifted right | Hyperbola, lowered |
| Half-maximal $[S]$ | Higher | Higher | Unchanged |
| $V_{max}$ | Unchanged here | Unchanged | Lower |
| Can high $[S]$ overcome it? | Yes, here | Yes | No |

The trap: "higher half-maximal $[S]$" does **not** prove the inhibitor sits in the active site.

#### Where should the brake go?

| Design | Demand drops | Result |
| --- | --- | --- |
| $P$ inhibits **E1** (feedback on the committed step) | $P$ rises a little, E1 slows | Intermediates fall, threonine stays available for other uses |
| $P$ inhibits **E3** (non-example of good design) | E3 slows, E1 keeps running | $B$ piles up, then potentially $A$, and material is wasted |

#### Regulation versus environment

| Case | Does it carry information about demand? |
| --- | --- |
| Isoleucine inhibiting E1 | **Yes.** Its level reflects supply minus use. |
| Stomach acid setting the activity of pepsin, a protein-digesting enzyme (optimum near pH 2) | **No.** pH sets the working condition. |
| Heating an enzyme (non-example of feedback) | **No.** It affects nearly every enzyme, with no link to any one product. |

---

### Exit Check (Unassisted Production)

Answer each one from memory before opening its key.

> [!question] 1. Mechanism recall  
> Explain in three or four sentences why an allosteric enzyme can give an S-shaped curve, and how an inhibitor shifts it.

> [!check]- Answer & Why  
> The enzyme exchanges between a weak-binding T state and a tight-binding R state, and mostly sits in T when substrate is scarce. Binding substrate at one site shifts the whole multi-subunit enzyme toward R, which makes the other sites bind more readily. This produces a slow start followed by a steep rise. An inhibitor binds T better, so more substrate is needed to shift the population to R, and the curve moves right.
>
> A complete answer needs **two states**, **linked sites**, and **a population shift**.

> [!question] 2. Discrimination  
> Rates are shown as % of $V_{max}$.
>
| $[S]$ (µM) | 5 | 10 | 20 | 200 |
| --- | --- | --- | --- | --- |
| Enzyme alone | 20 | 50 | 80 | 100 |
| With compound X | 6 | 20 | 50 | 99 |
>
> Is this an ordinary hyperbolic enzyme with a competitive inhibitor? What would you conclude?

> [!check]- Answer & Why  
> **No.** Without X, doubling $[S]$ from 5 to 10 raises the rate **2.5-fold**. A hyperbola can never more than double its rate when substrate doubles, so the enzyme is cooperative.
>
> X raises $K_{0.5}$ from 10 to 20 while leaving $V_{max}$ essentially unchanged. That fits an inhibitor favoring T. These data alone do **not** show where X binds. You would need a binding or structural experiment.

> [!question] 3. Novel transfer: a drug  
> Return to the isoleucine model with demand 50 µM/s, where $[P] = 10$ µM and $[A] = 10$ µM. A pure noncompetitive drug acts on **E2**, whose $K_m$ is 30 µM and normal $V_{max}$ is 200 µM/s.
>
> Predict the new steady state, or explain why none exists, if the drug lowers E2's $V_{max}$ to (a) 100 µM/s and (b) 40 µM/s.

> [!check]- Answer & Why  
> **(a)** E2 can still carry 50: $100[A]/(30+[A]) = 50$ gives $[A] = 30$ µM. Flux and $P$ are unchanged, and only $A$ rises. A rise in substrate compensates for lost capacity, because E2 is now working at half of its new maximum.
>
> **(b)** E2 can carry at most 40, less than the demand of 50. It is now the **bottleneck**. $P$ drains toward zero, which releases E1 to nearly 100 µM/s. $A$ then builds up at about $100 - 40 = 60$ µM/s with **no steady state**. Feedback makes things worse for $A$ because it senses only $P$.
>
> In a real cell, something would eventually limit the buildup, such as $A$ leaking or reacting elsewhere.

> [!question] 4. Novel transfer: broken feedback  
> A mutation stops isoleucine from binding E1, so E1 always runs at 100 µM/s. Demand is 20 µM/s. E2 and E3 can each handle more than 100. What happens to $P$ and $A$?

> [!check]- Answer & Why  
> $P$ accumulates at about $100 - 20 = 80$ µM/s. $A$ settles where E2 passes 100: $200[A]/(30+[A]) = 100$, so $[A] = 30$ µM. The intermediate stays high and threonine is wasted, because the information path from product to entrance is cut. This assumes $P$ does not leave the cell or affect other steps.

> [!question] 5. pH transfer  
> In the two-group model (pKa 6 and 8), a mutation changes the surroundings of group 2 so that its pKa becomes **10**. Predict how the pH curve changes. Calculate the active fraction at pH 8.

> [!check]- Answer & Why  
> At pH 8, $f_1 = 1/(1+0.01) = 0.99$ and $f_2 = 1/(1+0.01) = 0.99$, so the active fraction is about **0.98**, up from 0.50.
>
> The acidic side stays put, set by group 1. The basic side moves about two units higher. The bell becomes a **broad plateau** centered near pH 8. This prediction assumes the mutation changes nothing else, such as folding or $k_{cat}$.

> [!question] 6. Spiral link: barriers and temperature  
> An enzyme is warmed from 25 °C to 35 °C and its rate doubles. Did the barrier get lower? Then it is held at 70 °C, cooled back to 25 °C, and shows no activity. Why does cooling not restore it?

> [!check]- Answer & Why  
> **The barrier is essentially the same.** More molecules in the energy spread now have enough energy to cross it. Catalysts lower barriers, while heating changes how many molecules can get over them.
>
> At 70 °C the enzyme likely unfolded and then became trapped, for example by clumping together through exposed nonpolar side chains. Cooling lowers thermal motion but does not necessarily untangle clumps. Some proteins **do** refold on cooling, so loss of activity after heating is common but not universal.

---

### Retention Anchors

**Primitives**

- **T and R:** weak-binding and tight-binding shapes in rapid exchange.
- **Cooperativity:** binding at one site changes binding at others.
- **Feedback inhibition:** an end product throttles an early committed step.
- **Active enzyme:** it must be folded and have its catalytic groups in the right protonation state.

**Causal edges**

- Effector favors R → curve shifts left → more activity at the same $[S]$.
- Effector favors T → curve shifts right → less activity at the same $[S]$.
- Demand falls → $P$ rises → E1 slows → flux and intermediates fall.
- Demand rises → $P$ falls → E1 speeds up, but only to its maximum.
- pH leaves the window between the two pKa values → one catalytic group is in the wrong form → activity falls.
- Temperature rises → each enzyme speeds up **and** more enzymes unfold → activity peaks, then falls.

**Refuted**

- ✗ "Feedback shuts the pathway off." → It adjusts flux by degrees.
- ✗ "Hotter is always faster." → Only while the enzyme stays intact.
