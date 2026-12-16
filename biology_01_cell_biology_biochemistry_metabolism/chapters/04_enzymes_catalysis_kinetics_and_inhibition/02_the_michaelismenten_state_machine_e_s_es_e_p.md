## The Michaelis–Menten State Machine: E + S ⇌ ES → E + P

### Advance Organizer

**Where you are:** Biology 01, Chapter 4 of 9 (Enzymes), Unit 24 of 53.

**Words used throughout:**

- **Enzyme (E):** a protein catalyst.
- **Substrate (S):** the molecule the enzyme acts on.
- **Active site:** the pocket on the enzyme where S binds.
- **Product (P):** what S has become when it leaves.
- **[S]:** the concentration of S. Square brackets always mean concentration.

**What you bring with you:**

- **Catalysis:** an enzyme lowers the activation energy barrier by stabilizing the transition state, without changing $\Delta G$ or $K$.
- **Binding:** $K_d = k_\text{off}/k_\text{on}$, the ratio of the unbinding and binding rate constants, is the ligand concentration that half-fills a site at equilibrium.
- **Saturating curves:** $y = y_\text{max}\,x/(K+x)$ rises almost in a straight line at first, reaches half its ceiling at $x = K$, then levels off.
- **Steady state:** a level stays constant because inflow equals outflow, like a leaky bucket.
- **Reading code:** you can follow a loop and track how its variables change.

**The problem this unit solves:** given an amount of substrate, how fast does an enzyme make product, and why does adding more substrate eventually stop helping?

You met this curve shape with membrane carriers: $J = J_\text{max}[S]/(K_t+[S])$. A carrier cycles between empty and loaded. An enzyme does too, except that what it releases has been chemically changed.

---

> [!question] Entry Prediction  
> A tube holds 100 copies of an enzyme. At 2 mM substrate it makes 10 product molecules per time step.
>
> 1. If you raise substrate from 2 to 4 mM, will the speed double?
> 2. In another pair of tubes, you raise it from 20 to 40 mM. Will the speed double?
> 3. If the speed stops rising, what has run out?
>
> Write down an answer and a reason for each before opening.

> [!check]- Answer & Why  
> With the enzyme built below, the speed goes from 10 to **13.3** (2 → 4 mM), and from 18.2 to only **19.0** (20 → 40 mM). It doubles in neither case.
>
> What runs short is **free enzyme**, not substrate. At 20 mM, about 91 of the 100 copies are already holding a substrate molecule. Extra substrate has very few empty sites to go to.

---

### Concrete-to-Abstract Model

#### Step 1: The grounded case

Picture a **sucrase**, an enzyme that splits table sugar (sucrose) into glucose and fructose. Water is also consumed, but there is so much of it that its level does not change, so we treat this as a one-substrate reaction. All numbers here are invented for easy arithmetic, not measured from a real sucrase.

Each of the 100 enzyme copies is in one of two forms:

- **E:** free, with an empty active site
- **ES:** the enzyme-substrate complex, with the site occupied

At 2 mM sucrose, in each time step ("tick"):

| Event | Who can do it | Fraction that does it per tick |
| --- | --- | --- |
| Bind: E + S → ES | free E | 0.30 |
| Unbind unchanged: ES → E + S | ES | 0.10 |
| React and release: ES → E + P | ES | 0.20 |

The sucrose pool is enormous compared with 100 enzymes, so [S] stays at 2 mM during our short window.

#### Step 2: The structure

```mermaid
flowchart LR
    E["E : free enzyme"] -->|"bind S (rate k1 x E x S)"| ES["ES : enzyme-substrate complex"]
    ES -->|"unbind unchanged (rate k-1 x ES)"| E
    ES -->|"react and release P (rate k2 x ES)"| E
```

A **rate constant** ($k$) is the number that turns "how much is there" into "how many events per unit time":

- $k_1 = 0.15$ per mM per tick (at 2 mM this gives the 0.30 above)
- $k_{-1} = 0.10$ per tick
- $k_2 = 0.20$ per tick

Notice that the third arrow returns to **E**. The enzyme is not used up, so the cycle can run again.

#### Step 3: Step the machine by hand

Start with all 100 copies free. In each tick, calculate all three flows from the **old** values, then update.

| Tick | Bind (0.30 × E) | Unbind (0.10 × ES) | React (0.20 × ES) | E after | ES after | Total P |
| --- | --- | --- | --- | --- | --- | --- |
| start |  |  |  | 100 | 0 | 0 |
| 1 | 30 | 0 | 0 | 70 | 30 | 0 |
| 2 | 21 | 3 | 6 | 58 | 42 | 6 |
| 3 | 17.4 | 4.2 | 8.4 | 53.2 | 46.8 | 14.4 |
| 4 | 15.96 | 4.68 | 9.36 | 51.28 | 48.72 | 23.76 |
| … | … | … | … | … | … | … |
| settled | **15** | **5** | **10** | **50** | **50** | +10 each tick |

(Fractions of a molecule are averages over many molecules.)

#### Step 4: What stays constant

Two things hold still while P keeps piling up.

1. **Conservation:** $E + ES = 100$ on every row. We write this total as $E_T$.
2. **Steady-state ES:** once settled, 15 enzymes enter ES per tick and $5 + 10 = 15$ leave it. ES stays at 50.

This is **not equilibrium**. At equilibrium, forward and reverse rates match and there is no net conversion. Here, 10 molecules of S become P every tick. Individual enzymes keep changing state, but the headcount in each state does not change.

The speed of product formation, $v$, is therefore set by how many enzymes are in ES:

$$
v = k_2[ES]
$$

---

### Worked → Faded Practice + Misconception Repair

#### Worked Example A: From the balance to a rate law

Keep the same enzyme but let [S] be any value $S$.

**1. Write the steady-state balance** (into ES = out of ES):

$$
0.15 \cdot S \cdot E = (0.10 + 0.20)\cdot ES
$$

*Why:* if inflow and outflow differed, ES would still be changing.

**2. Make one substitution,** $E = 100 - ES$:

$$
0.15 \cdot S \cdot (100 - ES) = 0.30 \cdot ES
$$

*Why:* this leaves only one unknown.

**3. Solve for ES.** Divide by 0.15, expand, and collect the ES terms:

$$
100S - S\cdot ES = 2\cdot ES \quad\Rightarrow\quad ES = \frac{100\,S}{2+S}
$$

**4. Convert to speed** with $v = 0.20 \cdot ES$:

$$
v = \frac{20\,S}{2+S}
$$

The **20** is the speed if all 100 enzymes were in ES ($0.20 \times 100$). It is called $V_\text{max}$. The **2** mM is $(0.10+0.20)/0.15$. It is called the **Michaelis constant**, $K_m$.

$$
v = \frac{V_\text{max}[S]}{K_m + [S]}
$$

#### Worked Example B: Three landmarks

| [S] | Compared with $K_m$ | Enzymes in ES | $v$ (per tick) | Share of $V_\text{max}$ |
| --- | --- | --- | --- | --- |
| 0.2 mM | $0.1 \times K_m$ | 9.1 | 1.82 | 1/11 ≈ 9% |
| 2 mM | $1 \times K_m$ | 50 | 10 | 1/2 = 50% |
| 20 mM | $10 \times K_m$ | 90.9 | 18.2 | 10/11 ≈ 91% |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 275" width="100%" role="img" font-family="sans-serif" font-size="11">  
<title>Rate versus substrate concentration with busy enzyme counts (svg_diagram)</title>  
<line x1="60" y1="230" x2="470" y2="230" stroke="currentColor" />  
<line x1="60" y1="230" x2="60" y2="20" stroke="currentColor" />  
<line x1="60" y1="30" x2="460" y2="30" stroke="currentColor" stroke-dasharray="6 4" />  
<line x1="60" y1="130" x2="100" y2="130" stroke="currentColor" stroke-dasharray="3 3" />  
<line x1="100" y1="130" x2="100" y2="230" stroke="currentColor" stroke-dasharray="3 3" />  
<polyline fill="none" stroke="currentColor" stroke-width="2.5" points="60,230 64,212 70,190 80,163 100,130 120,110 140,97 180,80 220,70 260,63 300,59 340,55 380,52 420,50 460,48" />  
<circle cx="64" cy="212" r="4" fill="currentColor" />  
<circle cx="100" cy="130" r="4" fill="currentColor" />  
<circle cx="460" cy="48" r="4" fill="currentColor" />  
<line x1="68" y1="212" x2="112" y2="212" stroke="currentColor" stroke-width="0.7" />  
<text x="116" y="216" fill="currentColor">0.1 × Km: 9 of 100 busy</text>  
<text x="112" y="142" fill="currentColor">Km: 50 of 100 busy</text>  
<text x="462" y="68" text-anchor="end" fill="currentColor">10 × Km: 91 of 100 busy</text>  
<text x="460" y="22" text-anchor="end" fill="currentColor">Vmax = 20 (all 100 in ES)</text>  
<text x="54" y="34" text-anchor="end" fill="currentColor">20</text>  
<text x="54" y="134" text-anchor="end" fill="currentColor">10</text>  
<text x="54" y="234" text-anchor="end" fill="currentColor">0</text>  
<text x="100" y="245" text-anchor="middle" fill="currentColor">2</text>  
<text x="260" y="245" text-anchor="middle" fill="currentColor">10</text>  
<text x="460" y="245" text-anchor="middle" fill="currentColor">20</text>  
<text x="265" y="265" text-anchor="middle" fill="currentColor">substrate concentration [S], mM</text>  
<text x="16" y="130" text-anchor="middle" transform="rotate(-90 16 130)" fill="currentColor">v, products per tick (svg_diagram)</text>  
</svg>

Read the three regions from the formula:

- **$[S] \ll K_m$** (much less than): the bottom is about $K_m$, so $v \approx (V_\text{max}/K_m)[S]$. The curve is nearly a straight line. At $0.1K_m$ this shortcut gives 2.0 against the exact 1.82, about 10% high.
- **$[S] = K_m$:** the formula is $V_\text{max}K_m/(2K_m) = V_\text{max}/2$.
- **$[S] \gg K_m$** (much greater than): the bottom is about $[S]$, so $v$ approaches $V_\text{max}$. Nearly all enzyme is tied up as ES.

#### Worked Example C: The same machine as a loop

```python
E_total = 100                      # enzyme copies
S = 2.0                            # mM, held constant (huge pool)
k1, k_off, k2 = 0.15, 0.1, 0.2     # k_off is k-1
ES, P = 0.0, 0.0
dt = 1.0                           # length of one step, in ticks

for step in range(20):
    E      = E_total - ES          # whatever is not ES is free
    bind   = k1 * S * E * dt       # E + S -> ES
    unbind = k_off * ES * dt       # ES -> E + S
    make_p = k2 * ES * dt          # ES -> E + P
    ES     = ES + bind - unbind - make_p
    P      = P + make_p
```

All three flows are calculated **before** ES changes, just as in the hand table.

**A limit of the simulation:** steps must be short. At $S = 20$ with `dt = 1.0`, `bind` would be $3 \times E$, meaning more enzymes bind than are free. Using `dt = 0.1` fixes this.

---

#### Faded Practice 1: Trace a new enzyme

> [!question] Finish the trace  
> $E_T = 80$, $k_1 = 0.10$ per mM per tick, $k_{-1} = 0.10$, $k_2 = 0.30$ per tick, and $[S] = 2$ mM.
>
> Tick 1 is done for you: bind $= 0.10 \times 2 \times 80 = 16$, so E = 64, ES = 16, P = 0.
>
> 1. Complete tick 2.
> 2. Use the balance to find the steady-state ES and $v$.
> 3. Find $K_m$ and $V_\text{max}$, then check your $v$ with the rate law.

> [!check]- Answer & Why  
> **Tick 2:** bind $= 0.2 \times 64 = 12.8$; unbind $= 0.1 \times 16 = 1.6$; react $= 0.3 \times 16 = 4.8$. So ES $= 16 + 12.8 - 1.6 - 4.8 = 22.4$, E $= 57.6$, P $= 4.8$.
>
> **Steady state:** $0.2(80 - ES) = 0.4\,ES$, so ES $= 26.7$ and $v = 0.3 \times 26.7 = 8$ per tick. ES is where inflow and outflow cancel.
>
> **Check:** $K_m = (0.1+0.3)/0.1 = 4$ mM and $V_\text{max} = 0.3 \times 80 = 24$. Then $v = 24 \times 2/(4+2) = 8$. ✓

#### Faded Practice 2: The derivation in letters

> [!question] Fill the gap  
> Balance: $k_1[E][S] = (k_{-1}+k_2)[ES]$
>
> Define: $K_m = (k_{-1}+k_2)/k_1$, which turns the balance into $[E][S] = K_m[ES]$.
>
> Now substitute $[E] = E_T - [ES]$, solve for $[ES]$, and write $v$.

> [!check]- Answer & Why
>
> $$
> (E_T - [ES])[S] = K_m[ES]
> $$
>
>
>
> $$
> E_T[S] = (K_m + [S])[ES]
> $$
>
>
>
> $$
> [ES] = \frac{E_T[S]}{K_m+[S]}
> $$
>
>
>
> $$
> v = k_2[ES] = \frac{V_\text{max}[S]}{K_m+[S]}, \quad V_\text{max} = k_2E_T
> $$
>
> The curve bends because of the substitution. Every enzyme counted in ES is removed from the free pool, and the total is fixed.

#### Faded Practice 3: Complete the loop

> [!question] Fill the four blanks
>
> 
>
```python
for step in range(200):
    E      = ________
    bind   = ________
    unbind = k_off * ES * dt
    make_p = ________
    ES     = ________
    P      = P + make_p
```

> [!check]- Answer & Why
>
> 
>
```python
    E      = E_total - ES
    bind   = k1 * S * E * dt
    make_p = k2 * ES * dt
    ES     = ES + bind - unbind - make_p
```
>
> `bind` depends on **free** E, not `E_total`, because an occupied site cannot take a second substrate. Both exits are subtracted from ES, but only `make_p` adds to P.

---

#### Misconception Repair 1: "The plateau means the substrate is used up"

**This is false.** At 20 mM in our example, substrate is plentiful and held constant, yet $v$ sits near the ceiling. Enzymes are busy 91% of the time.

The confusion usually comes from mixing up two graphs:

| Graph | What the horizontal axis is | Why it flattens |
| --- | --- | --- |
| $v$ against [S] (this unit) | starting [S] in **separate tubes** | free enzyme becomes scarce |
| total P against time | time in **one tube** | S runs low, or the reverse reaction catches up as P builds up |

Each point on the $v$ curve is an **initial rate**: the speed measured early, after ES has settled but before much S is consumed or much P has formed.

#### Misconception Repair 2: "$K_m$ is just $K_d$"

**Not in general.** Compare the two:

$$
K_d = \frac{k_{-1}}{k_1} \qquad K_m = \frac{k_{-1}+k_2}{k_1} = K_d + \frac{k_2}{k_1}
$$

For our sucrase, $K_d = 0.10/0.15 = 0.67$ mM, but $K_m = 2$ mM, three times larger.

The reason is that ES has **two exits**. $K_d$ counts only unbinding, while $K_m$ also counts the reaction that removes ES. The two are nearly equal only when $k_2 \ll k_{-1}$, meaning catalysis is much slower than unbinding.

---

### Exit Check (Production & Transfer)

Answer all four without looking back.

> [!question] 1. Explain the cause  
> Using E and ES, explain why doubling [S] nearly doubles $v$ when [S] is tiny but barely changes $v$ when [S] is huge.

> [!check]- Answer & Why  
> When [S] is tiny, almost all enzyme is free. Doubling [S] doubles the binding events while free E hardly changes, so ES and therefore $v$ nearly double.
>
> When [S] is huge, almost all enzyme is already ES. Binding is limited by the few free copies, and each must wait for an ES to finish or let go. ES cannot exceed $E_T$, so $v$ cannot exceed $k_2E_T$.

> [!question] 2. Apply it to a new enzyme  
> A digestive enzyme has $V_\text{max} = 60$ µM/s and $K_m = 5$ mM. Find $v$ at 0.5, 5, and 50 mM. Then say where doubling [S] gives the bigger proportional gain: from 0.5 mM or from 50 mM.

> [!check]- Answer & Why
>
> - 0.5 mM: $60 \times 0.5/5.5 = 5.5$ µM/s
> - 5 mM: $60 \times 5/10 = 30$ µM/s
> - 50 mM: $60 \times 50/55 = 54.5$ µM/s
>
> Going from 0.5 to 1 mM gives 10 µM/s, about 1.83 times faster. Going from 50 to 100 mM gives 57.1 µM/s, only 1.05 times faster. The first starts with many free sites, and the second has few.

> [!question] 3. Write the machine from a blank page  
> $E_T = 60$, $k_1 = 0.5$ per mM per second, $k_{-1} = 1$ per second, $k_2 = 4$ per second, $[S] = 10$ mM held constant, `dt = 0.01` s.
>
> Write the update loop. Before "running" it, predict the settled ES and $v$. Then compare $K_m$ with $K_d$.

> [!check]- Answer & Why
>
> 
>
```python
E_total, S, dt = 60, 10.0, 0.01
k1, k_off, k2 = 0.5, 1.0, 4.0
ES, P = 0.0, 0.0

for step in range(1000):
    E      = E_total - ES
    bind   = k1 * S * E * dt
    unbind = k_off * ES * dt
    make_p = k2 * ES * dt
    ES     = ES + bind - unbind - make_p
    P      = P + make_p
```
>
> $K_m = (1+4)/0.5 = 10$ mM, so $[S] = K_m$. ES settles at **30** and $v = 4 \times 30 =$ **120 products per second**.
>
> $K_d = 1/0.5 = 2$ mM, five times smaller than $K_m$, because an ES complex here is four times more likely to react than to fall apart unchanged.

> [!question] 4. Find where the model breaks  
> A tiny compartment holds 100 enzyme molecules and only 150 substrate molecules. Can you use $v = V_\text{max}[S]/(K_m+[S])$ with [S] calculated from all 150? Why or why not?

> [!check]- Answer & Why  
> **No.** The rate law assumes substrate far outnumbers enzyme. Here, binding can tie up a large share of the 150, so free [S] is much lower than the total. The substrate is also consumed quickly, so ES never holds a useful steady level.
>
> You would need to track S as a changing variable in the loop, subtracting `bind` and adding back `unbind`.

---

### Retention Anchors

**Core primitives**

- **States:** E (free) and ES (occupied), with $E + ES = E_T$
- **Transitions:** bind ($k_1$), unbind ($k_{-1}$), react and release ($k_2$)
- **Speed:** $v = k_2[ES]$
- **Rate law:** $v = V_\text{max}[S]/(K_m+[S])$

**Causal edges**

- More [S] → more binding → more ES → faster $v$
- More ES → less free E → each further increase in [S] helps less
- All enzyme in ES → $v = V_\text{max}$
- ES inflow = outflow → steady ES while P keeps accumulating
- $K_m = (k_{-1}+k_2)/k_1$: half of $V_\text{max}$ occurs at $[S] = K_m$

**Boundary conditions**

| Assumption | Why it is needed | If it fails |
| --- | --- | --- |
| One changing substrate | one binding step to track | more states are required |
| $[S] \gg E_T$ | free S ≈ total S | S must be tracked as it is bound |
| Steady-state ES | allows inflow = outflow | the rate law misses the start-up ticks |
| Initial rate, little P | the arrow ES → E + P is effectively one-way | the reverse reaction matters |
| No cooperativity | sites act independently | the curve can be S-shaped instead |

**One sentence to keep:** the rate levels off because there is a fixed number of enzymes, and at high [S] nearly all of them are busy.
