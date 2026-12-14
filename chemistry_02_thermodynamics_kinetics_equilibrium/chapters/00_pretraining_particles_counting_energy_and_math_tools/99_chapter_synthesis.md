## Chapter 0 Synthesis: Pre-training: Particles, Counting, Energy, and Math Tools

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    P["Particles and attractions<br/>bonds inside vs pulls between"]
    M["Moles<br/>grams to moles to particles"]
    E["Balanced equations<br/>atoms, charge, mass conserved<br/>moles divided by coefficient"]
    EN["Energy at the particle scale<br/>KE, PE, temperature, heat"]
    G["Concentration, gases, pressure<br/>c = n/V and PV = nRT"]
    C["Counting arrangements<br/>more ways means more likely"]
    L["Exponentials and logs<br/>multiplying shifts the log"]
    S["Slopes and replotting<br/>y = mx + b form"]
    V["Charge, current, voltage<br/>Q = It and E = QV"]
    F["Chapter 1 preview<br/>system, surroundings, first law"]

    P -->|"phase changes rearrange attractions, changing PE"| EN
    P -->|"samples hold far too many particles to count singly"| M
    M -->|"moles give the fair comparison"| E
    M -->|"n sets concentration and pressure"| G
    EN -->|"T sets average KE, so wall hits and pressure"| G
    C -->|"even split has overwhelmingly more arrangements"| EN
    C -->|"huge counts need log arithmetic"| L
    L -->|"ln y vs x straightens repeated-factor change"| S
    S -->|"slope and intercept carry the constants"| G
    M -->|"1 mol of electrons is about 9.65e4 C"| V
    V -->|"E = QV, energy per charge"| EN
    EN --> F
    E --> F
    V --> F
    C --> F
```

**How to read it:** the top row (particles, moles, equations) answers *what is there and how much*. Energy, gases, counting, and charge answer *what the particles do and where energy goes*. Logs and slopes are the tools that let you read constants out of data later. Chapter 1 puts the energy bookkeeping into formal terms.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when… | Use B when… | Failure mode |
| --- | --- | --- | --- |
| **Bonds inside particles** vs **attractions between particles** | A: asking what makes a molecule or ion what it is (identity, formula) | B: asking about melting, boiling, dissolving (phase and arrangement) | Claiming boiling water breaks O–H bonds, or that NaCl(aq) holds intact NaCl molecules |
| **Grams** vs **moles** | A: reading what you weighed on a balance | B: comparing particle counts, mole ratios, or reactant amounts | Assuming equal grams means equal particles, or comparing masses to find the limiting reactant |
| **Molar mass of an atom** vs **of the species in the sample** | A: the sample really is single atoms (O) | B: the sample is molecules or formula units (O₂, NaCl) | Using 16.00 when the sample is O₂ (32.00) |
| **Temperature** vs **heat** | A: average KE per particle, a property of the sample (in kelvin) | B: energy in transit between samples at different temperatures | Treating them as the same, or expecting temperature to rise during a phase change |
| **Kinetic control** vs **thermodynamic control** | A: asking how *fast* (hump height) | B: asking which end state is *more stable* (final PE) | Reading "nothing seems to happen" as "stable," or reading "a reaction is possible" as "it is fast" |
| **Concentration** vs **amount** | A: moles per liter of solution ($c = n/V$) | B: total moles ($n$), which sets how much can react | Thinking dilution removes solute. It only adds space |
| **Partial** vs **total pressure** | A: one gas's push, as if alone in the box | B: the sum of all pushes | Weighting by molar mass. At equal $n$, $T$, $V$ all gases push equally |
| **Linear** vs **proportional** | A: any straight line ($y = mx + b$) | B: a line through the origin ($b = 0$, $y/x$ constant) | Calling Celsius-scale pressure "proportional," or assuming a doubled input doubles the output |
| **$\log(a+b)$** vs **$\log a + \log b$** | A: adding inside the log (no shortcut) | B: multiplying inside the log (adds the logs) | Splitting a sum into separate logs, or doubling a log when the number doubles (it adds 0.301) |
| **$\log$ (base 10)** vs **$\ln$ (base $e$)** | A: powers of ten, orders of magnitude | B: continuous exponential change ($e^x$) | Pressing the wrong key, then mismatching the inverse ($10^x$ vs $e^x$) |
| **Outcome** vs **overall result** | A: one complete specific arrangement (HTHT) | B: a group of outcomes (two heads) | Thinking a patterned sequence is less likely, or that a streak makes the opposite "due" |
| **Counting** vs **speed** | A: where a freely shuffling system tends to end up | B: how long it takes to get there (kinetics) | Treating "overwhelmingly likely end state" as "fast" |
| **Charge** vs **current** vs **voltage** | A: $Q$ is an amount (C). $I$ is a rate (C/s) | B: $V$ is energy per charge (J/C), measured between two points | Saying current is "used up," or that voltage is the amount of charge stored |

### Interleaved Practice Set

> [!question] **Problem 1: A sealed reaction vessel**  
> A rigid 10.0 L vessel is held at 500 K. It starts with 4.04 g of H₂ and 48.00 g of O₂, both as gases. The reaction is $2\,\text{H}_2 + \text{O}_2 \rightarrow 2\,\text{H}_2\text{O}$, and at 500 K all substances are gases. Take molar masses H₂ = 2.02, O₂ = 32.00, H₂O = 18.02 g/mol, and $R = 0.08206\ \text{L·atm/(mol·K)}$. Assume the reaction runs to completion.  
> (a) Which reactant is limiting, and how much of the other is left?  
> (b) What is the total pressure before and after the reaction?  
> (c) Total mass is unchanged, but pressure falls. Explain why both statements are true.

> [!check]- Answer & Why  
> **(a)** Convert to moles first: H₂ is $4.04/2.02 = 2.00$ mol, and O₂ is $48.00/32.00 = 1.50$ mol. Divide by coefficients: H₂ gives $2.00/2 = 1.00$, and O₂ gives $1.50/1 = 1.50$. The smaller number belongs to **H₂, so H₂ is limiting** and sets 1.00 "run" of the reaction. That consumes 1.00 mol O₂, leaving **0.50 mol O₂**, and forms **2.00 mol H₂O**.  
> **(b)** Before: $n = 3.50$ mol, so $P = nRT/V = 3.50 \times 0.08206 \times 500 / 10.0 \approx 14.4$ atm. After: $n = 2.00 + 0.50 = 2.50$ mol, so $P \approx 10.3$ atm. The partial pressures are about 8.21 atm for H₂O and 2.05 atm for O₂, and they add to the total.  
> **(c)** Mass is conserved: before, $4.04 + 48.00 = 52.04$ g. After, $2.00 \times 18.02 + 0.50 \times 32.00 = 52.04$ g. Pressure depends on the **number of gas particles**, not their mass. Three moles of H₂ and O₂ combine into two moles of H₂O, so fewer particles hit the walls.  
> *Uncertainty note:* treating the mixture as ideal at about 10 atm and 500 K is an approximation. The ideal-gas law is least reliable at high pressure and low temperature, so the numbers are estimates.

> [!question] **Problem 2: A fading reactant**  
> A reactant's concentration is measured at 0, 10, 20, 30 s: 0.80, 0.40, 0.20, 0.10 M.  
> (a) Compute the slope of concentration vs time for each neighbouring pair. Is the plot a line?  
> (b) What should you plot instead, and what is its slope (with units)? Give the slope for both $\ln$ and $\log_{10}$.  
> (c) If the pattern continues, what is $\log_{10}$ of the concentration at 50 s? Use $\log 0.80 = -0.097$ and $\log 2 = 0.301$.

> [!check]- Answer & Why  
> **(a)** Slopes: $-0.040$, $-0.020$, $-0.010$ M/s. They keep changing, so it is a **curve** and no single slope describes it.  
> **(b)** Equal steps in $t$ multiply $c$ by the same factor (×0.5), so plot **$\ln c$ vs $t$**. Values are about $-0.223, -0.916, -1.609, -2.303$, and the slope is $\ln(0.5)/10\ \text{s} \approx -0.0693\ \text{s}^{-1}$. With $\log_{10}$ the slope is $-0.301/10 \approx -0.0301\ \text{s}^{-1}$. Same data, different base, so the slope differs by the factor $\ln 10$.  
> **(c)** From 0 to 50 s, the concentration halves five times, so the log shifts by $-5 \times 0.301 = -1.505$. That gives $-0.097 - 1.505 = -1.602$, which matches $c = 0.025$ M ($\log 2.5 - 2 = 0.398 - 2$).  
> *Uncertainty note:* the 50 s value is an extrapolation. It assumes the halving pattern continues, which four data points cannot prove.

> [!question] **Problem 3: Shuffling gas in a two-chamber box**  
> A box is divided into equal left and right halves with an open gap. Each particle is independently equally likely to be in either half.  
> (a) With 4 particles, list the arrangements with a 2–2 split and give the probability of a 2–2 split and of all four on the left.  
> (b) With 100 particles, what is the probability that all are on the left? Use $\log 2 = 0.301$.  
> (c) For one mole of particles, what is the order of magnitude of that probability?  
> (d) If all particles are momentarily on the left, is the right half "due" to receive some? What does a roughly even split mean for pressure?

> [!check]- Answer & Why  
> **(a)** Total outcomes: $2^4 = 16$. The 2–2 arrangements are LLRR, LRLR, LRRL, RLLR, RLRL, RRLL: 6 of them, so $6/16 = 0.375$. All left: 1 arrangement, so $1/16 = 0.0625$.  
> **(b)** Probability $= 1/2^{100}$. $\log_{10}(2^{100}) = 100 \times 0.301 = 30.1$, so $2^{100} \approx 1.3 \times 10^{30}$ and the probability is about $7.9 \times 10^{-31}$.  
> **(c)** $\log_{10}(2^N) = N \times 0.301 \approx 1.8 \times 10^{23}$ for $N \approx 6.02 \times 10^{23}$, so the probability is about $10^{-1.8 \times 10^{23}}$. The *exponent itself* is of order $10^{23}$. Without logs you cannot even write this number sensibly.  
> **(d)** No. Independent choices carry no memory, so there is no "due." Each particle is still 50/50. An even split is overwhelmingly likely simply because it has vastly more arrangements. At equal $n$, $V$, and $T$ per half, $PV = nRT$ gives **equal pressures** in the two halves.  
> *Boundary:* counting gives probability only because the outcomes are equally likely, and it says where the gas tends to end up, not how fast.

> [!question] **Problem 4: A battery, a wire, and silver ions**  
> A 1.50 V source drives a steady 2.00 A through a single loop for 965 s. The loop includes a cell holding 0.500 L of 0.100 M Ag⁺(aq). Assume each electron that passes converts one Ag⁺ ion to solid silver, and the solution volume stays 0.500 L.  
> (a) How much charge passes, and how many moles of electrons is that?  
> (b) How much energy does the source supply?  
> (c) What is the Ag⁺ concentration afterward?  
> (d) A student says "the current is smaller after the cell because some got used up there." Evaluate.

> [!check]- Answer & Why  
> **(a)** $Q = It = 2.00 \times 965 = 1930$ C. Moles of electrons: $1930 / (9.65 \times 10^4) = 0.0200$ mol (about $1.20 \times 10^{22}$ electrons).  
> **(b)** $E = IVt = 2.00 \times 1.50 \times 965 \approx 2.90 \times 10^3$ J, which equals $QV = 1930 \times 1.50$.  
> **(c)** Start: $0.100 \times 0.500 = 0.0500$ mol Ag⁺. Used: 0.0200 mol (one Ag⁺ per electron, by the stated assumption). Left: 0.0300 mol, so $c = 0.0300/0.500 = 0.0600$ M.  
> **(d)** Refuted. Charge is conserved, so the current is **the same, 2.00 A, at every point** in a single loop. What drops across a component is the **energy per coulomb**, which is voltage.  
> *Uncertainty note:* the one-electron-per-Ag⁺ link is given as an assumption in this problem. This chapter does not establish it, so it is not a general rule here.

### Novel Transfer Challenge

> [!question] **Pressure of an unknown gas vs temperature**  
> A student seals 0.100 mol of an unidentified gas in a rigid 2.00 L flask and measures pressure at four temperatures:
>
| $t$ (°C) | 27 | 127 | 227 | 327 |
| --- | --- | --- | --- | --- |
| $P$ (atm) | 1.23 | 1.64 | 2.05 | 2.46 |
>
> (a) Is $P$ proportional to $t$ in °C? Show using slopes and the intercept.  
> (b) Replot against the correct temperature scale. What is the slope (with units), and what does it equal in terms of $n$, $R$, $V$?  
> (c) A classmate predicts that heating from 27 °C to 54 °C will double the pressure. Is she right?  
> (d) Explain the pressure rise in terms of particles. If you repeated the experiment after half the gas leaked out, what would change in your plot?  
> (e) The line, extended, hits $P = 0$ at some temperature. Should you trust that?

> [!check]- Answer & Why  
> **(a)** The slope between neighbouring points is constant at $0.41/100\ \text{°C} \approx 0.0041\ \text{atm/°C}$, so it **is a line**. But at $t = 0$ the intercept is about $1.12$ atm, not zero ($b \ne 0$). It is linear, **not proportional**: 127 °C is about 4.7× the temperature of 27 °C, but the pressure is only about 1.33× larger.  
> **(b)** Convert with $T_K = t + 273.15$: 300.15, 400.15, 500.15, 600.15 K. Now $P/T$ is constant at about $0.0041\ \text{atm/K}$, and the line passes through the origin. From $P = (nR/V)\,T$, slope $= nR/V = 0.100 \times 0.08206 / 2.00 = 0.00410\ \text{atm/K}$. This matches the data.  
> **(c)** No. $T$ goes from 300.15 K to 327.15 K, a factor of about 1.09, so $P \approx 1.34$ atm, not 2.46. Doubling applies to *kelvin*, not Celsius.  
> **(d)** Higher $T$ means a higher average KE, so faster particles hit the walls harder and more often at fixed $V$ and $n$. Pressure rises. If half the gas leaked, $n$ halves, so the **slope halves** (about 0.00205 atm/K). The line would still pass through the origin.  
> **(e)** Only cautiously. The extrapolation gives $P = 0$ at $-273.15$ °C (0 K). That is a straight-line extension far outside the measured range, and real gases liquefy before then. $PV = nRT$ fails at low temperature, so the zero-pressure point is a property of the ideal-gas model, not a verified measurement.
