## Entropy and Free Energy: The ΔG Ledger

### Advance Organizer

**Where this fits.** Every pathway in this course (glycolysis, photosynthesis, membrane transport) is a chain of steps. Each step has two independent properties:

- **Direction:** can the step go this way at all, or does it only run backward?
- **Speed:** if it can go, how fast does it get there?

Last unit (ch00.it03) covered speed: molecules jiggle with a spread of energies, a reaction needs a collision energetic enough to clear an **activation barrier**, and rate depends exponentially on barrier height. That barrier is separate from the net energy change of the reaction. This unit covers **direction**.

**The problem it solves.** Energy is conserved, so energy accounting alone cannot say which way anything goes. A hot cup of coffee could, without breaking any energy rule, pull heat out of the cool room and get hotter. It never does. Something other than energy conservation picks the direction. That something is a count of arrangements, and we will turn it into a single bookkeeping line, ΔG.

**Terms used below.**

- **System:** the stuff we are tracking, such as the water in a beaker or the molecules reacting.
- **Surroundings:** everything else, such as the air, the bench, and the rest of the room.
- **Spontaneous:** allowed to happen on its own, with no continuous outside push. It does *not* mean fast, as we will see.
- **Kelvin (K):** a temperature scale starting at absolute zero. K = °C + 273.15. Thermodynamic formulas need it.

> [!question] Entry Prediction  
> You start with 100 coins laid out all heads-up, then shake the tray hard and let them settle. Without calculating, predict: (a) roughly how many heads will you see, and (b) if you shake again and again, will you ever see all 100 heads again? Commit to an answer, then open the key.
>
> > [!check]- Answer & Why  
> > (a) About 50 heads, give or take 5. (b) Essentially never. Nothing "prefers" 50 heads. There are simply vastly more ways to be near 50 heads than to be at 100. Exactly 1 of the $2^{100} \approx 1.3 \times 10^{30}$ possible head/tail patterns is all heads, while about $1.0 \times 10^{29}$ patterns have exactly 50 heads. The direction of change is a matter of counting.

### Intuition to Formalism (Concreteness Fading)

#### Stage 1 (Concrete): counting arrangements

A **microstate** is one fully specified arrangement, such as the exact sequence HTTH for four coins. A **macrostate** is a coarse description that many microstates share, such as "2 heads." Count the microstates behind each macrostate for four coins ($2^4 = 16$ total):

| Macrostate (heads) | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| Microstates | 1 | 4 | 6 | 4 | 1 |
| Share of 16 | 6% | 25% | 37.5% | 25% | 6% |

Bit-strings work the same way: $N$ bits have $2^N$ strings, and $N$ coins have $2^N$ patterns. With 100 coins, about 96% of all patterns fall between 40 and 60 heads. A 100-head outcome has 1 pattern. The system drifts toward the macrostates with the most microstates because it is overwhelmingly likelier to land there, with no force involved.

#### Stage 1b: the same counting for molecules

Replace "heads/tails" with "this gas molecule is in the left half/right half of a box." One mole of gas has about $6 \times 10^{23}$ molecules, so there are $2^{6\times10^{23}}$ arrangements. The chance that all are on the left is 1 divided by that. Using the logarithm idea (the number of tens separating two numbers), $\log_{10}(2^N) = 0.301\,N \approx 1.8 \times 10^{23}$. The count is a 1 followed by about $1.8 \times 10^{23}$ zeros. A gas spreads out because the spread-out states outnumber the bunched-up ones by that much.

#### Stage 1c: energy can be spread too

Entropy counts arrangements of **energy** as well as matter. Suppose 2 indivisible packets (quanta) of thermal energy sit among atoms:

| Atoms available | Ways to place 2 quanta |
| --- | --- |
| 2 atoms | 3 — (2,0), (1,1), (0,2) |
| 4 atoms | 10 — 4 with both on one atom + 6 on different atoms |

More atoms to spread into means more arrangements. A reaction that dumps heat into a large surroundings opens up an enormous number of new energy arrangements. This is the key to the ledger below.

#### Stage 2 (Representational): entropy as a number, and enthalpy

**Entropy ($S$)** is the logarithm of the microstate count $W$:

$$
S = k_B \ln W, \qquad k_B = 1.38 \times 10^{-23}\ \text{J/K}
$$

Using a logarithm means that when two independent parts combine, their counts multiply but their entropies add. Check with the gas: doubling the volume gives each of $N$ molecules twice as many places, so $W$ grows by $2^N$. Then $\Delta S = N k_B \ln 2 = R \ln 2 = 8.314 \times 0.693 \approx 5.76$ J/(mol·K) for one mole.

**Enthalpy ($\Delta H$)** is the heat a reaction exchanges with its surroundings at constant pressure. For our purposes it is the **net bond-energy change**: breaking bonds costs energy, and forming bonds returns it. Take $\mathrm{H_2 + \tfrac12 O_2 \to H_2O}$ (gas):

- Bonds broken: H–H (436) + ½ × O=O (½ × 498 = 249) = 685 kJ spent.
- Bonds formed: 2 × O–H (2 × 463) = 926 kJ returned.
- $\Delta H \approx 685 - 926 = -241$ kJ/mol.

A negative $\Delta H$ means heat flows *out* to the surroundings. A positive $\Delta H$ means heat is pulled *in*.

#### Stage 3 (Abstract): the one-line ledger

For a process at **constant temperature $T$ and constant pressure**, tally the total count of arrangements, system plus surroundings:

1. The system's own entropy change is $\Delta S$ (from here on, $\Delta S$ means the system's).
2. The surroundings receive heat $-\Delta H$. That heat adds energy arrangements, and the same heat adds more when the surroundings are cold (few quanta already spread out) than when hot. So $\Delta S_{\text{surr}} = -\Delta H / T$.
3. Total: $\Delta S_{\text{total}} = \Delta S - \Delta H/T$.
4. Multiply by $-T$ and name the result $\Delta G$:

$$
\boxed{\Delta G = \Delta H - T\,\Delta S}
$$

Since $T > 0$, $\Delta G < 0$ is exactly the same statement as $\Delta S_{\text{total}} > 0$. The process is allowed when the total count of arrangements, including the surroundings, goes up. Free energy ($G$) is the name for this ledger quantity.

```mermaid
flowchart TD
  A["Process at constant T and P"] --> B["Bonds break and form: net heat = DeltaH"]
  A --> C["System arrangements change: DeltaS"]
  B --> D["Heat released to surroundings = -DeltaH"]
  D --> E["Surroundings arrangements change: -DeltaH / T"]
  C --> F["Total: DeltaS_total = DeltaS - DeltaH/T"]
  E --> F
  F --> G["Multiply by -T: DeltaG = DeltaH - T*DeltaS"]
  G --> H{"DeltaG < 0 ?"}
  H -->|yes| I["Total arrangements rise: forward direction allowed"]
  H -->|no| J["Reverse direction is the allowed one"]
```

#### Worked Example 1: ice melting, and why temperature flips the sign

Melting 1 mole of ice has $\Delta H = +6.01$ kJ/mol (heat must be pulled in to loosen hydrogen bonds) and $\Delta S = +22.0$ J/(mol·K). The units differ, so convert: $\Delta S = 0.0220$ kJ/(mol·K).

| Step | At +10 °C (283.15 K) | At −10 °C (263.15 K) |
| --- | --- | --- |
| $T\Delta S$ | $283.15 \times 0.0220 = 6.23$ kJ | $263.15 \times 0.0220 = 5.79$ kJ |
| $\Delta G = \Delta H - T\Delta S$ | $6.01 - 6.23 = -0.22$ kJ/mol | $6.01 - 5.79 = +0.22$ kJ/mol |
| Verdict | melting allowed | melting not allowed (freezing is) |

**Why it flips:** the heat cost ($\Delta H$) is a fixed bill. The entropy credit ($T\Delta S$) grows with temperature. Where they are equal, $\Delta G = 0$, so the crossover is $T = \Delta H/\Delta S = 6010/22.0 \approx 273$ K, which is 0 °C, the melting point. Your freezer is just a place below the crossover.

#### Worked Example 2: a reaction that absorbs heat and still goes

Ammonium nitrate dissolving in water (the cold pack in first-aid kits) has $\Delta H \approx +25.7$ kJ/mol and $\Delta S \approx +109$ J/(mol·K) (approximate textbook values). At 298 K:

- $T\Delta S = 298 \times 0.109 = 32.5$ kJ/mol
- $\Delta G = 25.7 - 32.5 = -6.8$ kJ/mol, so it dissolves.

The pack feels cold because heat is pulled from your hand to pay the $\Delta H$ bill. It still happens because water's partial charges surround the freed ions (ion-dipole attraction) and the ions and water gain many more arrangements, so the entropy credit exceeds the bill.

#### Faded Example 3 (you finish it)

A hypothetical process has $\Delta H = -40$ kJ and $\Delta S = -100$ J/K ($= -0.100$ kJ/K).

> [!question] Step 1  
> Compute $T\Delta S$ at 300 K. Careful with the sign of $\Delta S$.
>
> > [!check]- Answer & Why  
> > $T\Delta S = 300 \times (-0.100) = -30$ kJ. The entropy term is *negative* because the system itself becomes more constrained. In $\Delta G = \Delta H - T\Delta S$, subtracting a negative number adds to $\Delta G$, so it works against the process.

> [!question] Step 2  
> Compute $\Delta G$ at 300 K and say whether the process is allowed.
>
> > [!check]- Answer & Why  
> > $\Delta G = -40 - (-30) = -10$ kJ. It is negative, so it is allowed. The heat released into the surroundings (+40 kJ, a big boost to their count) outweighs the system's own loss of arrangements.

> [!question] Step 3 (unassisted)  
> Find the crossover temperature and the sign of $\Delta G$ at 500 K.
>
> > [!check]- Answer & Why  
> > Crossover $T = \Delta H/\Delta S = (-40)/(-0.100) = 400$ K. At 500 K, $T\Delta S = -50$ kJ, so $\Delta G = -40 + 50 = +10$ kJ, which is not allowed. Hot surroundings gain less count per joule of heat received, so the system's own entropy loss wins.

*Assumption used in all examples:* $\Delta H$ and $\Delta S$ stay roughly constant over the temperature range. This is a fair approximation for modest ranges but not exact.

### First-Principles Mechanism & Misconceptions

**Why a count decides direction.** Thermal motion (ch00.it03) keeps shuffling matter and energy among all available arrangements. Shuffling lands the system in a macrostate in proportion to how many microstates it has. With $10^{23}$ particles, the likeliest macrostate is overwhelmingly likelier than any other. "Forbidden" really means "so improbable it never occurs."

**Boundary conditions.**

- $\Delta G = \Delta H - T\Delta S$ assumes **constant temperature and pressure**, with surroundings large enough to stay at $T$.
- $\Delta G$ says **nothing about speed**.
- The numbers above are for the reaction as written under stated conditions. The next unit (ch00.it05) turns this sign into a quantity that responds to how much of each substance is present.

#### Misconception 1: "Entropy means messiness"

> [!question] Predict  
> Water freezing turns a loose liquid into a rigid, tidy crystal: the system's own arrangements *decrease*. If entropy were "messiness" and nature maximised it, freezing would never happen. Yet puddles freeze below 0 °C. What do you predict is going on?
>
> > [!check]- Refute & Repair  
> > **Refute:** "Messy" is a human label, not a count. A shuffled deck looks messy, but any one specific order (including 'sorted') is exactly one microstate. What matters is *how many* arrangements share a description.
> >
> > **Repair:** Entropy counts accessible arrangements of matter *and energy*, surroundings included. Freezing has $\Delta H = -6.01$ kJ/mol, so it dumps heat into the surroundings. Below 0 °C that heat adds more arrangements to the surroundings than the water loses by ordering: $\Delta S_{\text{total}} > 0$, $\Delta G < 0$. The system gets tidier while the total count rises.

#### Misconception 2: "Spontaneous means fast"

> [!question] Predict  
> A mixture of hydrogen and oxygen has $\Delta G \approx -229$ kJ/mol for forming water ($\Delta H = -242$, $\Delta S = -44$ J/K at 298 K: $-242 + 13.2 \approx -229$). Strongly allowed. What do you predict happens if you seal the mixture in a flask and wait a year?
>
> > [!check]- Refute & Repair  
> > **Refute:** Nothing visible happens. Ordinary sugar in air is the same story: burning it to CO₂ and water has a hugely negative $\Delta G$, yet a sugar bowl sits for years.
> >
> > **Repair:** $\Delta G$ compares *start and finish*, like the heights of two valleys. It is blind to the hill between them. The activation barrier (it03) sets the rate, exponentially. At room temperature almost no collisions carry enough energy to clear the barrier. A spark supplies local energy, and then the reaction runs. A catalyst lowers the barrier and changes speed, but $\Delta G$ stays exactly the same.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 270" role="img" aria-label="(svg_diagram) Barrier height versus net free-energy change">  
 <title>(svg_diagram) Barrier height (speed) versus net free-energy change ΔG (direction)</title>  
 <line x1="40" y1="20" x2="40" y2="240" stroke="currentColor" stroke-width="1.5" />  
 <line x1="40" y1="240" x2="500" y2="240" stroke="currentColor" stroke-width="1.5" />  
 <text x="12" y="30" font-size="12" fill="currentColor">free energy</text>  
 <text x="400" y="260" font-size="12" fill="currentColor">reaction progress →</text>  
 <path d="M 50 100 L 120 100 C 170 100, 190 45, 250 45 C 310 45, 330 190, 380 190 L 450 190" fill="none" stroke="currentColor" stroke-width="2.5" />  
 <line x1="50" y1="100" x2="490" y2="100" stroke="currentColor" stroke-width="1" stroke-dasharray="5,4" />  
 <line x1="215" y1="100" x2="215" y2="46" stroke="currentColor" stroke-width="1.5" />  
 <text x="222" y="78" font-size="12" fill="currentColor">barrier → sets SPEED</text>  
 <line x1="480" y1="100" x2="480" y2="188" stroke="currentColor" stroke-width="1.5" />  
 <text x="400" y="150" font-size="12" fill="currentColor">ΔG (net)</text>  
 <text x="400" y="166" font-size="12" fill="currentColor">sets DIRECTION</text>  
 <text x="52" y="118" font-size="12" fill="currentColor">start</text>  
 <text x="400" y="208" font-size="12" fill="currentColor">finish</text>  
</svg>

### Contrasting Cases

The sign pattern of ($\Delta H$, $\Delta S$) determines how $\Delta G$ behaves as $T$ changes:

| Case | $\Delta H$ | $\Delta S$ (system) | $\Delta G = \Delta H - T\Delta S$ behavior | Verdict |
| --- | --- | --- | --- | --- |
| Ice melting | + (6.01 kJ) | + | negative only above 273 K | **Flips with T** (high-T favored) |
| Water freezing | − | − | negative only below 273 K | **Flips with T** (low-T favored) |
| Salt/NH₄NO₃ dissolving | + (25.7 kJ) | + (large) | negative at 298 K | Spontaneous, **entropy-driven** |
| $\mathrm{H_2 + \tfrac12O_2 \to H_2O}$ | − | − (small) | negative at 298 K | Spontaneous, **enthalpy-driven**; reverses only near several thousand K if values held constant [Inference] |
| *Non-example:* diamond → graphite | − | + | $\Delta G \approx -2.9$ kJ/mol, negative | Allowed, yet **never observed**: barrier enormous |

The general rule across all four sign combinations:

| $\Delta H$ | $\Delta S$ | $\Delta G$ sign |
| --- | --- | --- |
| − | + | negative at every $T$ |
| + | − | positive at every $T$ |
| − | − | negative at low $T$ only |
| + | + | negative at high $T$ only |

The non-example shows that a negative $\Delta G$ only says "permitted." It does not say "observed."

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, explain why $\Delta G = \Delta H - T\Delta S$ includes the *surroundings* even though only the system's $\Delta H$ and $\Delta S$ appear. Where does the $\Delta H$ term come from?
>
> > [!check]- Answer & Why  
> > Heat released by the system ($-\Delta H$) goes into the surroundings and changes their count of energy arrangements by $-\Delta H/T$. Adding that to the system's $\Delta S$ gives $\Delta S_{\text{total}}$. Multiplying by $-T$ gives $\Delta G$, so $\Delta G < 0$ means $\Delta S_{\text{total}} > 0$. The $\Delta H$ term is the surroundings' contribution in disguise.

> [!question] 2. Discrimination  
> For each case, state when (if ever) the process is spontaneous: (a) $\Delta H = -50$ kJ, $\Delta S = +20$ J/K; (b) $\Delta H = +30$ kJ, $\Delta S = -10$ J/K; (c) $\Delta H = +60$ kJ, $\Delta S = +150$ J/K; (d) $\Delta H = -80$ kJ, $\Delta S = -200$ J/K.
>
> > [!check]- Answer & Why  
> > (a) Always, since both terms push negative. (b) Never, since both terms push positive. (c) Only above $T = 60{,}000/150 = 400$ K, because the entropy credit must exceed the heat bill. (d) Only below $T = 80{,}000/200 = 400$ K, because the heat released helps only when the surroundings are cool enough to be sensitive to it.

> [!question] 3. Novel transfer (calculation and counting)  
> (i) A process has $\Delta H = +18$ kJ/mol and $\Delta S = +50$ J/(mol·K). Is it spontaneous at 25 °C, and above what temperature does it become so? (ii) Six coins are shaken. What is the probability of exactly 3 heads?
>
> > [!check]- Answer & Why  
> > (i) At 298 K, $T\Delta S = 298 \times 0.050 = 14.9$ kJ, so $\Delta G = 18 - 14.9 = +3.1$ kJ/mol: not spontaneous. The crossover is $18{,}000/50 = 360$ K ($\approx 87$ °C), so it is spontaneous above that. (ii) There are $2^6 = 64$ patterns, of which 20 have exactly 3 heads, so $20/64 = 31.25\%$. Having fewer coins makes the extremes far likelier than with 100 coins.

> [!question] 4. Spiral link (it03)  
> $\Delta G$ for burning sugar is hugely negative, but sugar in a bowl sits unchanged for years. Using the activation-barrier picture, explain why, and predict what happens to $\Delta G$ and to the rate if you add a catalyst and if you warm the sugar by 10 K.
>
> > [!check]- Answer & Why  
> > The barrier is high, and only the rare molecules in the high-energy tail of the thermal spread clear it, so the rate is negligible. A catalyst lowers the barrier, so the rate rises exponentially, but $\Delta G$ is unchanged because start and finish are the same. Warming by 10 K shifts the spread so more molecules clear the barrier and the rate rises, while the destination ($\Delta G$) stays essentially the same. Direction and speed are separate properties.

### Retention Anchors

**Primitives**

- **Microstate:** one exact arrangement. **Macrostate:** a description shared by many microstates.
- **Entropy** $S = k_B \ln W$: the log of the number of accessible arrangements of matter *and* energy.
- **Enthalpy** $\Delta H$: net bond-energy change as heat exchanged at constant pressure (negative = heat out).
- **Ledger:** $\Delta G = \Delta H - T\Delta S$, valid at constant $T$ and $P$; $\Delta G < 0 \Leftrightarrow \Delta S_{\text{total}} > 0$.

**Causal edges**

- More ways to arrange → more likely, because overwhelmingly more microstates → direction of change.
- Heat released to surroundings → surroundings' count rises by $-\Delta H/T$, more strongly when cold → the $\Delta H$ term.
- Higher $T$ → bigger entropy credit $T\Delta S$ → sign of $\Delta G$ can flip at $T = \Delta H/\Delta S$.
- $\Delta G$ = start versus finish; the barrier = the hill in between → direction versus speed.

**Refuted misconceptions**

- "Entropy is messiness" → it is a count of arrangements, surroundings included; freezing can be spontaneous because the heat it releases raises the total count.
- "Spontaneous means fast" → negative $\Delta G$ only permits; the barrier sets the rate, and a catalyst changes speed, never $\Delta G$.
