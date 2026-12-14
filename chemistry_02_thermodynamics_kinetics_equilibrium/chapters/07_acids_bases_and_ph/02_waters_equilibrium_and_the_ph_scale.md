## Water's Equilibrium and the pH Scale

### Advance Organizer

**Where you are.** Chapter 7 asks how acids and bases change what is dissolved in water. So far you know that acids donate protons, bases accept them, and water can do either (it is *amphoteric*). This unit adds the first number we can attach to all of that: a scale for "how acidic is this?"

**Refreshers you need:**

- **Conjugate pairs (ch07.it01):** when $\text{H}_2\text{O}$ accepts a proton it becomes $\text{H}_3\text{O}^+$ (hydronium); when it donates one it becomes $\text{OH}^-$ (hydroxide).
- **Writing K (ch06.it02):** an equilibrium constant is products over reactants, and a pure liquid is left out of the expression.
- **Temperature and K (ch06.it07):** heating shifts an equilibrium in the endothermic direction, so K of an endothermic reaction grows with temperature.
- **Logs (ch00.it06):** $\log_{10}$ undoes powers of ten, so $\log_{10}(10^{-7}) = -7$.

**The problem this unit solves.** Concentrations of $\text{H}_3\text{O}^+$ run from about $1$ M to $10^{-14}$ M, a range of fourteen powers of ten. We need one compact scale for that range. The solvent, water, also makes a little $\text{H}_3\text{O}^+$ and $\text{OH}^-$ itself, so "neutral" needs a precise meaning.

**New ideas (three):** water's own equilibrium and its constant $K_w$; pH and pOH as negative logs; neutrality as *equal* $[\text{H}_3\text{O}^+]$ and $[\text{OH}^-]$.

> [!question] Entry Prediction  
> Pure water at 25 °C has a pH of 7.00. Now heat the same pure water, with nothing added, to 100 °C. Predict two things:
>
> 1. Does the amount of $\text{H}_3\text{O}^+$ in it go up, go down, or stay the same?
> 2. Is the hot water now acidic, basic, or still neutral?
>
> Commit to answers before opening the key.
>
> > [!check]- Answer & Why
> >
> > 1. It goes **up**. Water splitting into ions is endothermic (it absorbs heat), so by the ch06.it07 rule, heating raises its equilibrium constant and more ions exist at equilibrium.
> > 2. Still **neutral**. The splitting makes $\text{H}_3\text{O}^+$ and $\text{OH}^-$ in a strict 1-to-1 ratio, so they stay equal. Its pH falls to about 6.14, below 7, yet the water is not acidic. By the end of this unit you will be able to explain why pH 7 is not the definition of neutral.

### Concrete-to-Abstract Model

#### Step 1: One grounded case (concrete)

Picture two neighbouring water molecules. Occasionally a proton on one jumps to the other:

$$
2\,\text{H}_2\text{O}(l) \;\rightleftharpoons\; \text{H}_3\text{O}^+(aq) + \text{OH}^-(aq)
$$

This is called **autoionization** ("self-ionization"). Water acts as both the acid (donor) and the base (acceptor) in a single event.

Now count how often this happens in 1.00 L of pure water at 25 °C:

| Quantity | Amount |
| --- | --- |
| Water molecules | about 55.5 mol (1000 g ÷ 18.0 g/mol) |
| $\text{H}_3\text{O}^+$ ions | $1.0\times10^{-7}$ mol |
| $\text{OH}^-$ ions | $1.0\times10^{-7}$ mol |
| Ionized fraction | $1.0\times10^{-7} \div 55.5 \approx 1$ in $5.5\times10^{8}$ molecules |

The ionization is real but very rare. Roughly one water molecule in half a billion is split at any instant.

Because every split makes one of each ion, the two are always equal in pure water. That is also why pure water conducts electricity only very faintly.

#### Step 2: Write the constant (representational)

Apply the ch06.it02 rules to the reaction. $\text{H}_2\text{O}$ is the pure liquid solvent, so its activity is 1 and it drops out:

$$
K_w = [\text{H}_3\text{O}^+][\text{OH}^-]
$$

At 25 °C, $K_w = 1.0\times10^{-14}$. (We treat concentrations as relative to 1 M, so K carries no units.)

**The key invariant:** $K_w$ describes water *itself*, not any particular solution. In any dilute water solution at that temperature, the product $[\text{H}_3\text{O}^+][\text{OH}^-]$ equals $K_w$. Raise one ion and the other must fall. At 25 °C:

- $[\text{H}_3\text{O}^+] = 1\times10^{-3}$ M forces $[\text{OH}^-] = 1\times10^{-11}$ M.
- $[\text{H}_3\text{O}^+] = 1\times10^{-12}$ M forces $[\text{OH}^-] = 1\times10^{-2}$ M.

#### Step 3: Compress with logs (abstract)

Define **pH** and **pOH** as negative base-10 logs:

$$
\text{pH} = -\log_{10}[\text{H}_3\text{O}^+] \qquad \text{pOH} = -\log_{10}[\text{OH}^-]
$$

Take $-\log_{10}$ of both sides of $K_w = [\text{H}_3\text{O}^+][\text{OH}^-]$. The log rule "products add" turns the product into a sum:

$$
\text{pH} + \text{pOH} = -\log_{10} K_w
$$

At 25 °C this is $-\log_{10}(1.0\times10^{-14}) = 14.00$.

```mermaid
flowchart LR
  H["[H3O+]"] -->|"-log10"| pH["pH"]
  pH -->|"10^(-pH)"| H
  OH["[OH-]"] -->|"-log10"| pOH["pOH"]
  pOH -->|"10^(-pOH)"| OH
  H <-->|"[H3O+] x [OH-] = Kw"| OH
  pH <-->|"pH + pOH = -log10 Kw"| pOH
```

Read the diagram as two parallel lanes. The top lane is hydronium and the bottom lane is hydroxide. Moving along a lane is a log. Crossing between lanes uses $K_w$.

**Why a log scale?** Each step of 1 on the pH scale is a factor of 10 in concentration, so fourteen powers of ten fit on a scale from 0 to 14.

#### Step 4: What "neutral" means, and how temperature moves it

Three words need exact definitions, and each compares the two ions:

- **Acidic:** $[\text{H}_3\text{O}^+] > [\text{OH}^-]$
- **Neutral:** $[\text{H}_3\text{O}^+] = [\text{OH}^-]$
- **Basic:** $[\text{H}_3\text{O}^+] < [\text{OH}^-]$

None of these says "7." In a neutral solution both ions equal $\sqrt{K_w}$. Because autoionization is endothermic (about +56 kJ per mole of ions formed), $K_w$ rises with temperature:

| Temperature | $K_w$ (approx.) | $-\log_{10}K_w$ | Neutral pH $= \tfrac{1}{2}(-\log_{10}K_w)$ |
| --- | --- | --- | --- |
| 0 °C | $1.15\times10^{-15}$ | 14.94 | 7.47 |
| 25 °C | $1.0\times10^{-14}$ | 14.00 | 7.00 |
| 50 °C | $5.5\times10^{-14}$ | 13.26 | 6.63 |
| 100 °C | $5.1\times10^{-13}$ | 12.29 | 6.14 |

The neutral pH slides with temperature while the water stays exactly as neutral as before. pH 7.00 is the neutral point only near 25 °C.

#### Step 5: Fast versus far

Two different questions can be asked about water's equilibrium, and they have different answers:

| Question | Governed by | Answer for water |
| --- | --- | --- |
| **How far** does it go? (thermodynamic) | $K_w$, related to $\Delta G^\circ = -RT\ln K_w$ | Not far: $\Delta G^\circ \approx +79.9$ kJ/mol at 25 °C |
| **How fast** does it get there? (kinetic) | Activation barrier | Very fast: proton jumps between water molecules are among the quickest reactions known |

Since $K = k_f/k_r$ (ch06), a tiny $K_w$ means the forward rate constant is small compared with the reverse. A given water molecule ionizes only about once in ten hours [approximate], while each ion pair recombines almost instantly.

A positive $\Delta G^\circ$ does not forbid ionization. Starting from pure water, $Q$ is far below $K_w$, so $\Delta G = \Delta G^\circ + RT\ln Q$ is negative and the reaction runs until $Q = K_w$, where $\Delta G = 0$. Equilibrium is the lowest point of G along the path, and for water that point sits very close to the reactant side.

A catalyst, or a quick shake, would only speed up reaching that point. It cannot change $K_w$. Only temperature changes $K_w$.

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1: from $[\text{H}_3\text{O}^+]$ to everything else (25 °C)

**Problem.** A solution at 25 °C has $[\text{H}_3\text{O}^+] = 3.2\times10^{-4}$ M. Find pH, $[\text{OH}^-]$, pOH, and say whether it is acidic, neutral, or basic.

| Step | Work | Why |
| --- | --- | --- |
| 1. pH | $-\log_{10}(3.2\times10^{-4}) = 4 - \log_{10}3.2 = 4 - 0.505 = \mathbf{3.49}$ | Log rule: $\log(a\times10^{b}) = \log a + b$, so the power of ten supplies the whole number |
| 2. $[\text{OH}^-]$ | $\dfrac{1.0\times10^{-14}}{3.2\times10^{-4}} = \mathbf{3.1\times10^{-11}}$ M | $K_w$ links the two ions, and we rearrange for the unknown |
| 3. pOH | $14.00 - 3.49 = \mathbf{10.51}$ | From $\text{pH} + \text{pOH} = 14.00$ |
| 4. Check | $-\log_{10}(3.1\times10^{-11}) \approx 10.5$ ✓ | Two routes to pOH agree, so no slip |
| 5. Verdict | $3.2\times10^{-4} \gg 3.1\times10^{-11}$, so **acidic** | Compare the two ions directly |

A note on digits: the number of digits *after the decimal point* in a pH matches the number of significant figures in the concentration. Here $3.2$ has two, so pH gets two decimals.

#### Worked Example 2: pH below 7 that is *not* acidic (50 °C)

**Problem.** At 50 °C, $K_w = 5.5\times10^{-14}$. A solution has pH 6.80. Is it acidic, neutral, or basic?

| Step | Work | Why |
| --- | --- | --- |
| 1. $[\text{H}_3\text{O}^+]$ | $10^{-6.80} = 10^{0.20}\times10^{-7} = 1.6\times10^{-7}$ M | Undo the log by raising 10 to the negative pH |
| 2. $[\text{OH}^-]$ | $\dfrac{5.5\times10^{-14}}{1.6\times10^{-7}} = 3.5\times10^{-7}$ M | Use the $K_w$ for *this* temperature, not 25 °C |
| 3. Compare | $[\text{OH}^-] = 3.5\times10^{-7} > [\text{H}_3\text{O}^+] = 1.6\times10^{-7}$ | Definition of basic: more hydroxide than hydronium |
| 4. Cross-check | Neutral at 50 °C is pH 6.63. Our pH 6.80 is above it, so basic ✓ | Same verdict by the neutral-pH route |

A pH of 6.80 reads as "slightly acidic" if you assume 7 is neutral. At 50 °C it is slightly **basic**.

#### Faded Example (you finish it)

> [!question] Faded Step  
> At 100 °C, $K_w = 5.1\times10^{-13}$. A solution has pH 6.00.
>
> 1. Find $[\text{H}_3\text{O}^+]$.
> 2. Find $[\text{OH}^-]$ (this step is the one for you to do).
> 3. State acidic, neutral, or basic, and confirm using the neutral pH from the table.
>
> > [!check]- Answer & Why
> >
> > 1. $[\text{H}_3\text{O}^+] = 10^{-6.00} = 1.0\times10^{-6}$ M.
> > 2. $[\text{OH}^-] = \dfrac{5.1\times10^{-13}}{1.0\times10^{-6}} = 5.1\times10^{-7}$ M.
> > 3. $[\text{H}_3\text{O}^+] = 1.0\times10^{-6} > [\text{OH}^-] = 5.1\times10^{-7}$, so the solution is **acidic**. Cross-check: neutral at 100 °C is pH 6.14, and 6.00 is below it, so acidic ✓.
> >
> > The "why": at 100 °C the pH threshold between acidic and basic is 6.14, so you must always compare against the $K_w$ of that temperature.

#### Misconception Repair 1: "Neutral always means pH 7"

**Refutation.** Neutral is defined by $[\text{H}_3\text{O}^+] = [\text{OH}^-]$. Pure water at 100 °C has both ions at $\sqrt{5.1\times10^{-13}} = 7.1\times10^{-7}$ M, which is pH 6.14. If pH 7 were the definition, boiling water would have to be called acidic. Instead, at 100 °C a solution at pH 7.00 has $[\text{OH}^-] = 5.1\times10^{-6}$ M, far above its $[\text{H}_3\text{O}^+] = 1.0\times10^{-7}$ M, so it is **basic**.

*Why the misconception feels right:* most classroom work is at about 25 °C, where $-\log_{10}K_w = 14.00$ and half of it is 7.00.

#### Misconception Repair 2: "pH 2 is twice as acidic as pH 4"

**Refutation.** Compute the concentrations:

- pH 2: $[\text{H}_3\text{O}^+] = 10^{-2} = 0.01$ M
- pH 4: $[\text{H}_3\text{O}^+] = 10^{-4} = 0.0001$ M

The ratio is $\dfrac{10^{-2}}{10^{-4}} = 10^{2} = \mathbf{100}$. The pH 2 solution has **100 times** as much $\text{H}_3\text{O}^+$, not 2 times.

**General rule:** a pH difference of $\Delta$ means a concentration ratio of $10^{\Delta}$. Also note the direction: *lower* pH means *more* $\text{H}_3\text{O}^+$, because of the minus sign in the definition.

#### Boundary: very dilute solutions cannot ignore water's own ions

Suppose an acid supplies $1.0\times10^{-8}$ M of $\text{H}_3\text{O}^+$ at 25 °C (take this supply as given). A naive calculation gives $-\log_{10}(10^{-8}) = 8$, a *basic* pH from an acid, which is absurd.

The error is forgetting that water already contributes about $10^{-7}$ M of each ion, ten times more than the acid adds. The correct picture needs two conditions together:

- $[\text{H}_3\text{O}^+][\text{OH}^-] = 1.0\times10^{-14}$ (the $K_w$ rule)
- $[\text{H}_3\text{O}^+] = [\text{OH}^-] + 1.0\times10^{-8}$ (charge balance: the acid's negative partner ion carries the other $10^{-8}$ of charge)

These are satisfied by $[\text{H}_3\text{O}^+] = 1.05\times10^{-7}$ M and $[\text{OH}^-] = 9.5\times10^{-8}$ M. Check: the product is $1.0\times10^{-14}$ ✓ and the difference is $1.0\times10^{-8}$ ✓. So the pH is **6.98**, just slightly below 7, not 8.

**Rule of thumb:** when the added acid or base supplies ions near or below about $10^{-6}$ M, water's own $10^{-7}$ M can no longer be neglected.

### Exit Check (Production & Transfer)

> [!question] Exit Question 1: Causal explanation  
> A student measures pure, uncontaminated water at 100 °C and gets pH 6.14. She concludes, "It must have picked up some acid, since pure water is pH 7." In your own words, explain (a) what is wrong with her reasoning and (b) why heating moves the neutral pH in that direction. Use the words "endothermic" and "equal."
>
> > [!check]- Answer & Why  
> > (a) Pure water is neutral when $[\text{H}_3\text{O}^+] = [\text{OH}^-]$, not when pH equals 7. Autoionization always makes the two ions in a 1-to-1 ratio, so pure water stays neutral at every temperature. pH 7.00 is the neutral value only near 25 °C.
> >
> > (b) Autoionization is **endothermic**, so heating shifts it forward and $K_w$ rises (from $1.0\times10^{-14}$ to about $5.1\times10^{-13}$ at 100 °C). The two ions stay **equal** but each is now larger ($7.1\times10^{-7}$ M), and a larger $[\text{H}_3\text{O}^+]$ means a *lower* pH, namely 6.14.

> [!question] Exit Question 2: Novel application  
> At 0 °C, $K_w = 1.15\times10^{-15}$ and neutral water has pH 7.47. A sample at 0 °C has $[\text{OH}^-] = 5.0\times10^{-8}$ M.
>
> 1. Find $[\text{H}_3\text{O}^+]$ and the pH.
> 2. Decide: acidic, neutral, or basic? A classmate says "pH is about 7.6, close to 7, so basically neutral." Respond.
>
> > [!check]- Answer & Why
> >
> > 1. $[\text{H}_3\text{O}^+] = \dfrac{1.15\times10^{-15}}{5.0\times10^{-8}} = 2.3\times10^{-8}$ M. Then pH $= 8 - \log_{10}2.3 = 8 - 0.36 = \mathbf{7.64}$.
> > 2. $[\text{OH}^-] = 5.0\times10^{-8} > [\text{H}_3\text{O}^+] = 2.3\times10^{-8}$, so it is **basic**. The classmate compared against 7, but at 0 °C the neutral point is 7.47, and 7.64 lies above it. The ratio of $[\text{OH}^-]$ to $[\text{H}_3\text{O}^+]$ is about 2.2, a clear difference. The decision must come from comparing the two ions (or from the temperature's own neutral pH), never from the number 7.

> [!question] Exit Question 3: Scale and boundary  
> (a) Solution A has pH 3.0 and solution B has pH 5.0, both at 25 °C. How many times more $\text{H}_3\text{O}^+$ does A contain, and which has the larger $[\text{OH}^-]$? (b) Why can't a $1.0\times10^{-9}$ M solution of added acid have pH 9 at 25 °C?
>
> > [!check]- Answer & Why  
> > (a) A has $10^{-3}$ M and B has $10^{-5}$ M $\text{H}_3\text{O}^+$, so A has $10^{2} = 100$ times more. Since $[\text{H}_3\text{O}^+][\text{OH}^-]$ is fixed at $1.0\times10^{-14}$, the solution with *less* $\text{H}_3\text{O}^+$ has *more* $\text{OH}^-$, so B has the larger $[\text{OH}^-]$ ($10^{-9}$ M versus $10^{-11}$ M for A).
> >
> > (b) The acid's $10^{-9}$ M contribution is about 100 times smaller than the $10^{-7}$ M of $\text{H}_3\text{O}^+$ that water itself provides. The total stays near $10^{-7}$ M, so the pH is just under 7 (about 7.0), not 9. A pH of 9 would also mean $[\text{OH}^-]$ exceeds $[\text{H}_3\text{O}^+]$, which an added acid cannot cause.

### Retention Anchors

**Core primitives**

- Autoionization: $2\,\text{H}_2\text{O} \rightleftharpoons \text{H}_3\text{O}^+ + \text{OH}^-$, very rare (about 1 in $5.5\times10^{8}$ molecules at 25 °C).
- $K_w = [\text{H}_3\text{O}^+][\text{OH}^-]$, equal to $1.0\times10^{-14}$ at 25 °C.
- $\text{pH} = -\log_{10}[\text{H}_3\text{O}^+]$, $\text{pOH} = -\log_{10}[\text{OH}^-]$, and $\text{pH} + \text{pOH} = -\log_{10}K_w$ (14.00 at 25 °C).
- Acidic, neutral, and basic are defined by comparing $[\text{H}_3\text{O}^+]$ with $[\text{OH}^-]$.

**Causal edges**

- Every ionization event makes one of each ion, so pure water is always neutral.
- The product is fixed by $K_w$ at a given temperature, so raising one ion forces the other down.
- Autoionization is endothermic, so heating raises $K_w$, which lowers the neutral pH.
- One pH unit is a factor of 10 in $[\text{H}_3\text{O}^+]$, and lower pH means more $\text{H}_3\text{O}^+$.
- $K_w$ is a thermodynamic quantity (how far). It does not control speed (how fast), and catalysts or stirring cannot change it.

**Boundary conditions**

- Neutral is pH 7.00 only near 25 °C. Always compare the ions, or use that temperature's $K_w$.
- Below about $10^{-6}$ M of added acid or base, water's own $10^{-7}$ M of each ion must be included.
- The simple "pH 7" and "pH + pOH = 14" shortcuts hold only when $K_w = 1.0\times10^{-14}$.
- A pH difference of $\Delta$ means a concentration ratio of $10^{\Delta}$, never $\Delta$ times.
