## Acids, Bases, pH, and pKa

### Advance Organizer

**Where you are.** This is the seventh unit of the pre-training chapter. Nothing in it is biology yet. It builds the measuring tools that later chapters on enzymes, transport, and energy pathways rely on.

**Problem this unit solves.** Many molecules in living systems can gain or lose a hydrogen ion (H⁺). Whether one carries the extra H⁺ depends on the acidity of its surroundings, and that decides its charge, which changes how it behaves in water. You need a fast, quantitative way to answer "in this solution, which form dominates?" and "how sensitive is that to a small change in acidity?"

**Refreshers from earlier units** (one line each):

- **Logarithm** (ch00.it01): $\log_{10}$ counts how many tens separate a number from 1, so equal steps on a log scale are equal *ratios*.
- **K versus Q** (ch00.it05): at equilibrium the product-over-reactant ratio equals $K$. If the ratio differs, the reaction runs in the direction that moves it toward $K$.
- **Polarity** (Chemistry 01): water is polar, so charged species interact strongly with it (ion-dipole forces).

**Four ideas you will build:**

1. Acids donate H⁺ and bases accept it.
2. pH is a log scale of [H⁺].
3. pKa is the pH at which a group is half protonated.
4. Buffering is resistance to pH change near a pKa.

> [!question] Entry Prediction  
> Commit to answers before reading on.  
> (a) Solution X has pH 6 and solution Y has pH 7. How many times more H⁺ does X have: about 1.1×, 2×, 6/7×, or 10×?  
> (b) Vinegar's acid is "weak" and has a pKa of 4.76 (pKa is defined below). In a solution at pH 7, would you guess it is mostly intact acid, half and half, or mostly dissociated?  
> (c) You add the same small amount of strong acid to a liter of pure water and to a liter of a buffer. Which changes pH more, and by roughly how much?

> [!check]- Answer & Why  
> (a) **10×.** pH is a base-10 logarithm, so one unit is a tenfold change. (b) **Mostly dissociated.** The pH is 2.24 units above the pKa, which works out to about 174 dissociated for every 1 intact. (c) **Pure water changes far more.** In the worked examples below, an addition that moves a buffer by under 0.1 pH units moves pure water by about 5 units. If you guessed "slightly more acidic" for (a) or "mostly undissociated" for (b), those are the two misconceptions this unit repairs.

### Concrete-to-Abstract Model

#### Concrete case: acids and bases as proton transfer

A hydrogen atom has one proton and one electron. Remove the electron and what remains is H⁺, a bare proton. This is why chemists use "proton" and "H⁺" interchangeably.

- An **acid** is a proton **donor**.
- A **base** is a proton **acceptor**.

A donor that has given up its proton becomes a base, because it can take the proton back. Together they form a **conjugate pair**. We write the acid form as HA and the base form as A⁻, which has one more unit of negative charge than HA. The reaction is reversible:

$$
\text{HA} \rightleftharpoons \text{H}^+ + \text{A}^-
$$

Water plays both roles. A small fraction of water molecules transfer a proton to each other:

$$
2\,\text{H}_2\text{O} \rightleftharpoons \text{H}_3\text{O}^+ + \text{OH}^-
$$

H₃O⁺ is what "H⁺" really is in water, because the bare proton sticks to a water molecule. We write H⁺ as shorthand.

This is an equilibrium, so it has a constant. At 25 °C:

$$
K_w = [\text{H}^+][\text{OH}^-] = 10^{-14}\ \text{M}^2
$$

In pure water, every H⁺ made is accompanied by one OH⁻, so each is $10^{-7}$ M. That is only about 2 water molecules in a billion ionized (water itself is about 55 M). The point where $[\text{H}^+] = [\text{OH}^-] = 10^{-7}$ M is called **neutral**.

#### Representational step: pH as a log scale

Concentrations of H⁺ in real solutions span more than ten orders of magnitude, so we compress them with a logarithm:

$$
\text{pH} = -\log_{10}[\text{H}^+] \qquad\Longleftrightarrow\qquad [\text{H}^+] = 10^{-\text{pH}}\ \text{M}
$$

Strictly, you divide $[\text{H}^+]$ by 1 M first so the log has no units. The minus sign makes more H⁺ mean a lower pH. Neutral water is pH 7.

| pH | [H⁺] | Relative to pH 7 | Example (approximate) |
| --- | --- | --- | --- |
| 3 | $10^{-3}$ M = 1 mM | 10,000× more H⁺ | vinegar |
| 6 | $10^{-6}$ M = 1 µM | 10× more |  |
| 7 | $10^{-7}$ M = 100 nM | reference | pure water, 25 °C |
| 7.4 | ≈ $4\times10^{-8}$ M = 40 nM | 2.5× less | blood |
| 9 | $10^{-9}$ M = 1 nM | 100× less |  |

**Invariant 1:** each pH unit is a tenfold change in [H⁺], and a difference of $\Delta$pH units is a ratio of $10^{\Delta\text{pH}}$. A 2-unit difference between two neighboring solutions is a 100-fold [H⁺] ratio, and 3 units is 1000-fold.

### Concrete-to-Abstract Model (continued): pKa and the ratio rule

#### From K to pKa

A weak acid's dissociation is an equilibrium with its own constant, the acid dissociation constant:

$$
K_a = \frac{[\text{H}^+][\text{A}^-]}{[\text{HA}]}
$$

Like pH, we put it on a log scale: $\text{pKa} = -\log_{10} K_a$. Acetic acid (the acid in vinegar) has $K_a = 1.74\times10^{-5}$, so $\text{pKa} = 4.76$. A smaller pKa means a larger $K_a$ and a stronger acid.

Now rearrange. Divide the $K_a$ expression by $[\text{H}^+]$ to get $\dfrac{K_a}{[\text{H}^+]} = \dfrac{[\text{A}^-]}{[\text{HA}]}$. Take $-\log_{10}$ of the numerator and denominator on the left, $-\log K_a = \text{pKa}$ and $-\log[\text{H}^+] = \text{pH}$, and the ratio flips sign:

$$
\boxed{\text{pH} = \text{pKa} + \log_{10}\frac{[\text{A}^-]}{[\text{HA}]}}
$$

This is the **Henderson–Hasselbalch** equation, used here as a plug-in rule. Equivalently: $\dfrac{[\text{A}^-]}{[\text{HA}]} = 10^{\,\text{pH}-\text{pKa}}$.

**Why this is the K-versus-Q idea.** If something else holds [H⁺] fixed, the HA/A⁻ pair adjusts until $Q = K_a$. Higher [H⁺] pushes the pair toward HA and lower [H⁺] pushes it toward A⁻. The pH, not the acid itself, sets the ratio.

#### The ratio table

| pH − pKa | [A⁻] : [HA] | % as A⁻ | Verdict |
| --- | --- | --- | --- |
| −2 | 1 : 100 | 1% | HA dominant |
| −1 | 1 : 10 | 9% | HA dominant |
| **0** | **1 : 1** | **50%** | **half and half** |
| +1 | 10 : 1 | 91% | A⁻ dominant |
| +2 | 100 : 1 | 99% | A⁻ dominant |

**Invariant 2:** **pKa is the pH at which a group is exactly half protonated.** Beyond 10:1 on either side (more than 1 pH unit from the pKa) one form dominates, and the charge state flips across a window of about ±1 to 2 units around the pKa.

The following diagram shows this as a state machine.

```mermaid
flowchart LR
  A["pH ≤ pKa − 1<br/>HA dominant (≥ 91%)<br/>H⁺ attached"] -->|"raise pH<br/>(less H⁺ around)"| B["pH = pKa<br/>50 : 50<br/>both forms equal"]
  B -->|"raise pH"| C["pH ≥ pKa + 1<br/>A⁻ dominant (≥ 91%)<br/>H⁺ removed"]
  C -->|"lower pH<br/>(more H⁺ around)"| B
  B -->|"lower pH"| A
```

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 270" role="img" aria-labelledby="t1" font-family="sans-serif" font-size="12">  
<title id="t1">Fraction deprotonated versus pH minus pKa (svg_diagram)</title>  
<line x1="60" y1="220" x2="440" y2="220" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="20" x2="60" y2="220" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="120" x2="440" y2="120" stroke="currentColor" stroke-dasharray="4 4" opacity="0.4" />  
<line x1="250" y1="20" x2="250" y2="220" stroke="currentColor" stroke-dasharray="4 4" opacity="0.4" />  
<line x1="186.7" y1="20" x2="186.7" y2="220" stroke="currentColor" stroke-dasharray="1 4" opacity="0.5" />  
<line x1="313.3" y1="20" x2="313.3" y2="220" stroke="currentColor" stroke-dasharray="1 4" opacity="0.5" />  
<polyline points="60,219.8 91.7,219.4 123.3,218 155,213.9 186.7,201.8 218.3,172 250,120 281.7,68 313.3,38.2 345,26.2 376.7,22 408.3,20.6 440,20.2" fill="none" stroke="currentColor" stroke-width="2.5" />  
<text x="52" y="224" text-anchor="end" fill="currentColor">0</text>  
<text x="52" y="124" text-anchor="end" fill="currentColor">0.5</text>  
<text x="52" y="24" text-anchor="end" fill="currentColor">1</text>  
<text x="60" y="238" text-anchor="middle" fill="currentColor">−3</text>  
<text x="123.3" y="238" text-anchor="middle" fill="currentColor">−2</text>  
<text x="186.7" y="238" text-anchor="middle" fill="currentColor">−1</text>  
<text x="250" y="238" text-anchor="middle" fill="currentColor">0</text>  
<text x="313.3" y="238" text-anchor="middle" fill="currentColor">+1</text>  
<text x="376.7" y="238" text-anchor="middle" fill="currentColor">+2</text>  
<text x="440" y="238" text-anchor="middle" fill="currentColor">+3</text>  
<text x="250" y="260" text-anchor="middle" fill="currentColor">pH − pKa</text>  
<text x="12" y="120" text-anchor="middle" fill="currentColor" transform="rotate(-90 12 120)">fraction as A⁻</text>  
<text x="70" y="60" fill="currentColor">HA dominant</text>  
<text x="330" y="190" fill="currentColor">A⁻ dominant</text>  
<text x="258" y="142" fill="currentColor">50 : 50 at pKa</text>  
</svg>

The S-shaped curve is the table drawn as a picture. It is steepest at the pKa, flat far from it, and **never reaches exactly 0 or 1**.

#### Buffering

A **buffer** resists pH change. It is a solution containing both members of a conjugate pair, HA and A⁻, in comparable amounts.

- Added H⁺ is soaked up by A⁻, which becomes HA: $\text{A}^- + \text{H}^+ \rightarrow \text{HA}$.
- Added OH⁻ is soaked up by HA: $\text{HA} + \text{OH}^- \rightarrow \text{A}^- + \text{H}_2\text{O}$.

Either way the *ratio* changes only a little, and because pH is the *log* of that ratio, the pH changes even less.

**Invariant 3:** buffering works best within about **±1 unit of the pKa**, where both forms are plentiful. Farther away, one form is nearly used up and cannot absorb that direction of attack. A buffer is also finite: enough added acid or base uses up one form entirely.

### Worked → Faded Practice + Misconception Repair

#### Worked Example 1: pH ↔ [H⁺]

**Goal:** find [H⁺] in blood at pH 7.4.

1. **Apply the definition:** $[\text{H}^+] = 10^{-7.4}$ M. *Why:* pH is defined as the negative log, so undoing the log gives a power of ten.
2. **Split the exponent into a whole number and a fraction:** $-7.4 = +0.6 - 8$, so $10^{-7.4} = 10^{0.6}\times10^{-8}$. *Why:* the whole number picks the power-of-ten bin (here, tens of nM), and the decimal places you within it.
3. **Estimate $10^{0.6}$:** since $10^{0.3}\approx 2$, we get $10^{0.6}\approx 2\times 2 = 4$. So $[\text{H}^+]\approx 4\times10^{-8}$ M = 40 nM.
4. **Sanity check:** pH 7 is 100 nM and pH 8 is 10 nM, so 40 nM must lie between them. On a log scale it sits a bit nearer the 10 nM end ✓.

**Scale intuition.** In a 1 fL volume (about the size of a bacterium, $10^{-15}$ L) at pH 7, the H⁺ count is $10^{-7}\ \text{mol/L}\times10^{-15}\ \text{L}\times6\times10^{23}\approx 60$ ions. In very small volumes pH reflects counts of a few dozen ions, not a smooth concentration.

> [!question] Faded Step 1: reverse direction  
> A solution has $[\text{H}^+] = 2\times10^{-5}$ M. Using the same strategy (split into a power of ten and a leading digit), find its pH. Hint: $\log_{10}2\approx0.3$.

> [!check]- Answer & Why  
> $\text{pH} = -\log(2\times10^{-5}) = -(\log 2 + \log 10^{-5}) = -(0.3 - 5) = \mathbf{4.7}$. The log of a product is a sum, so the $10^{-5}$ contributes exactly 5 and the leading digit 2 contributes the 0.3. Sanity check: $2\times10^{-5}$ lies between $10^{-5}$ (pH 5) and $10^{-4}$ (pH 4), so the pH must be between 4 and 5 ✓.

#### Worked Example 2: charge state of acetic acid

**Goal:** at pH 7 and at pH 3, is acetic acid mostly HA or A⁻, and what is its charge? Here HA is neutral and A⁻ carries −1. $\text{pKa} = 4.76$.

1. **Compute the gap:** at pH 7, $\text{pH}-\text{pKa} = 2.24$. *Why:* the exponent in the ratio rule is this gap.
2. **Convert to a ratio:** $[\text{A}^-]/[\text{HA}] = 10^{2.24} = 10^{2}\times10^{0.24}\approx100\times1.74 = 174$. *Why:* the ratio rule is the plug-in form of Henderson–Hasselbalch.
3. **Decide dominance:** 174 is far beyond 10:1, so about $174/175 = 99.4\%$ is A⁻. The group is **dominantly negative (−1)**.
4. **Repeat at pH 3:** gap $= -1.76$, ratio $= 10^{-1.76} = 10^{0.24}\times10^{-2}\approx 0.0174$. That is about 1.7% A⁻ and 98% HA, so it is **dominantly neutral**.

The same molecule is neutral in one solution and negatively charged in another, and the change happens near pH 4.76.

#### Worked Example 3: why a buffer buffers

A liter contains 0.10 mol HA and 0.10 mol A⁻ (acetic acid, pKa 4.76). Its pH is $4.76 + \log(1) = 4.76$.

1. **Add 0.010 mol strong acid (H⁺).** *Why it is absorbed:* each H⁺ meets an A⁻ and forms HA. So A⁻ falls to 0.090 mol and HA rises to 0.110 mol.
2. **Plug into the rule:** $\text{pH} = 4.76 + \log(0.090/0.110) = 4.76 + \log(0.818) = 4.76 - 0.087 = 4.67$. **Change: −0.09 units.**
3. **Compare with pure water.** Adding 0.010 mol H⁺ to 1 L of water at pH 7 gives $[\text{H}^+]\approx 0.010$ M, so pH 2, a **5-unit change**.

The buffer changed by under 0.1 units because the ratio only moved from 1.00 to 0.82, and a log compresses that.

> [!question] Faded Step 2: add base instead  
> To the same buffer (0.10 mol HA, 0.10 mol A⁻ in 1 L), add 0.010 mol of strong base (OH⁻). Fill in: which form is consumed? What are the new HA and A⁻ amounts? What is the new pH?

> [!check]- Answer & Why  
> OH⁻ reacts with HA, so **HA is consumed**: HA = 0.090 mol and A⁻ = 0.110 mol. $\text{pH} = 4.76 + \log(0.110/0.090) = 4.76 + 0.087 \approx \mathbf{4.85}$, a change of only +0.09. In unbuffered water, 0.010 mol OH⁻ in 1 L gives pOH 2 and so pH 12, a 5-unit change. The buffer works symmetrically near its pKa because both reservoirs are large relative to the 0.010 mol attack.

> [!question] Faded Step 3: charge flip with a different kind of group  
> Here the protonated form carries the charge. A side chain on a protein building block called histidine (you do not need its structure yet) has pKa ≈ 6.0. Its protonated form HA⁺ has charge +1 and its deprotonated form A is neutral. At pH 7.4, which form dominates, roughly in what ratio, and what is the dominant charge? (Gap is done for you: $7.4-6.0 = 1.4$. Finish the ratio and the verdict.)

> [!check]- Answer & Why  
> $[\text{A}]/[\text{HA}^+] = 10^{1.4} = 10\times10^{0.4}\approx 10\times2.5 = 25$. So about 96% is the **neutral** form, which beyond the 10:1 line counts as dominant. The lesson is that the *acid form is not always the neutral one*. The invariant is "losing an H⁺ lowers the charge by one," so the sign of the charge depends on the group.

> [!question] Faded Step 4: audit a loop  
> Read this code and predict the printed value for the **third** pH (4.76). Then say what the printed fraction means.
>
> 
>
```python
pKa = 4.76
for pH in [2.76, 3.76, 4.76, 5.76, 6.76]:
    ratio = 10 ** (pH - pKa)      # [A-]/[HA]
    frac = ratio / (1 + ratio)    # fraction present as A-
    print(pH, round(frac, 3))
```

> [!check]- Answer & Why  
> For pH 4.76, `pH - pKa = 0`, `ratio = 10**0 = 1`, `frac = 1/(1+1) = 0.5`. It prints `4.76 0.5`. The full output is 0.01, 0.091, 0.5, 0.909, 0.99. These are the table's percentages, so the loop traces the S-curve at five points. `ratio / (1 + ratio)` converts "A⁻ per HA" into "fraction of the total that is A⁻": with ratio 10 it gives 10/11 = 0.91.

#### Misconception Repair

**Misconception 1: "pH 6 is only slightly more acidic than pH 7."**  
The numbers 6 and 7 look close, but pH is a logarithm, so one unit is ×10. pH 6 holds $10^{-6}$ M H⁺ against $10^{-7}$ M at pH 7. That is **ten times more**, as in the table. The error comes from reading pH like a linear scale. A 2-unit gap is 100× and a 7-unit gap is ten million×.

**Misconception 2: "A weak acid is mostly undissociated at every pH."**  
"Weak" describes the size of $K_a$. It does not fix the state at a given pH. A weak acid is **50% dissociated at its pKa** and **91% dissociated one unit above it**. Acetic acid is 99% dissociated at pH 7. At very low pH it *is* mostly intact HA, which is why the statement feels true in vinegar. The ratio rule shows that the state depends on how far the pH is from the pKa, in either direction.

#### Boundary conditions

- **Temperature:** $K_w$ depends on temperature. Neutral is pH 7.0 only at about 25 °C and is nearer 6.8 at body temperature (37 °C).
- **Local environment shifts pKa.** The table values are for a group in dilute water. Inside a protein, nearby groups and nonpolar pockets can move a group's pKa by several units, so treat tabulated pKa values as a starting estimate, not a guarantee.
- **Strong acids** dissociate essentially completely at any realistic pH, so the HA/A⁻ ratio rule is not useful for them.
- **Concentrations versus real behavior:** the equations treat concentrations as ideal. In very concentrated or salty solutions, measured pH departs from the simple calculation.
- **Buffers are finite:** exceeding the buffer's total amount of HA or A⁻ breaks the protection.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: causal explanation (unaided)  
> Without looking back, explain in 3–5 sentences: (i) why a group with pKa 7.2 is about 50% protonated at pH 7.2; (ii) why, at pH 9.2, that group is mostly in the deprotonated form even though the group is a "weak acid"; (iii) why a buffer made of that group resists acid and base best near pH 7.2 and poorly at pH 9.2.

> [!check]- Answer & Why  
> (i) pKa is defined by $K_a$, and at $\text{pH}=\text{pKa}$ the ratio rule gives $[\text{A}^-]/[\text{HA}]=10^0=1$, so the two forms are equal. (ii) The gap is +2, so the ratio is 100:1, about 99% deprotonated. "Weak" refers to $K_a$ being small, not to the state at every pH. Plenty of H⁺ is removed from the surroundings, so the equilibrium shifts toward A⁻. (iii) Added acid converts A⁻ to HA and added base converts HA to A⁻. At pH 7.2 both reservoirs are large, so the ratio barely moves and the log of it barely moves. At pH 9.2 almost no HA remains, so added base uses it up quickly and the pH jumps.

> [!question] Exit Check 2: novel application (unaided)  
> Two neighboring solutions have pH 7.4 and pH 5.4. (a) What is the ratio of [H⁺] between them, and which has more? (b) A group with pKa 5.4 sits in each solution. For each, what is the dominant form, and about what percent is deprotonated? (c) Which solution would a buffer built from this group protect better, and against which direction of attack is it weak in the other? (d) Convert pH 8.3 to [H⁺]. Hint: $10^{0.7}\approx5$.

> [!check]- Answer & Why  
> (a) A 2-unit difference is $10^2=$ **100-fold**, and the pH 5.4 solution has more H⁺. (b) At pH 5.4 the gap is 0, so it is **50:50** (50% deprotonated). At pH 7.4 the gap is +2, so the ratio is 100:1 and the group is **99% deprotonated** (mostly A⁻). (c) The buffer protects better at pH 5.4, where it sits at its pKa with both forms plentiful. At pH 7.4 it is still a strong *acid absorber* (A⁻ plentiful) but a weak *base absorber* because only about 1% is HA. (d) $10^{-8.3}=10^{0.7}\times10^{-9}\approx5\times10^{-9}$ M = **5 nM**, which falls between 10 nM (pH 8) and 1 nM (pH 9) ✓.

### Retention Anchors

**Core primitives**

- Acid = H⁺ donor; base = H⁺ acceptor; HA/A⁻ is a conjugate pair, and losing H⁺ lowers charge by one.
- $\text{pH}=-\log_{10}[\text{H}^+]$, so $[\text{H}^+]=10^{-\text{pH}}$ M. Neutral is pH 7 at 25 °C because $K_w=10^{-14}$.
- $\text{pKa}=-\log_{10}K_a$ and $\text{pH}=\text{pKa}+\log\dfrac{[\text{A}^-]}{[\text{HA}]}$.

**Causal edges**

- Log scale → each pH unit is ×10 in [H⁺] → 2 units is 100×.
- Surrounding pH sets H⁺ availability → the pair adjusts until $Q=K_a$ → the ratio $[\text{A}^-]/[\text{HA}]$ is $10^{\text{pH}-\text{pKa}}$.
- Both forms plentiful → added H⁺ or OH⁻ is converted rather than accumulated → the ratio changes little → pH changes even less (log compresses).

**Boundary conditions**

- Dominant form needs a gap of at least 1 unit (≥ 10:1). The charge flip is spread over about ±2 units.
- Buffer range is about pKa ± 1, and capacity is limited by total amounts.
- pKa values shift with local environment inside proteins, and $K_w$ and "neutral" depend on temperature.

**Next unit (ch00.it08)** moves from numbers to drawings: how to read biochemical structures and spot where the proton-donating and proton-accepting groups sit.
