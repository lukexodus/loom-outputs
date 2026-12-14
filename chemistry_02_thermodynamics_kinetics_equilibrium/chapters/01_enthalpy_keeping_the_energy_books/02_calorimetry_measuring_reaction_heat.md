## Calorimetry: Measuring Reaction Heat

### Advance Organizer

**Goal:** turn a thermometer reading into the heat released or absorbed **per mole of reaction**, with the correct sign.

**Refreshers**

- **System and surroundings:** the *system* is the part you are tracking, the *surroundings* are everything else, and $q$ is positive when heat enters the system.
- **Moles:** a mole counts particles, so $n = \text{mass}/\text{molar mass}$, or $n = \text{molarity} \times \text{litres}$ for a dissolved substance.

**The tool:** a **calorimeter** is a container for measuring heat. The simple version is an insulated cup (one that blocks energy from getting in or out), with water and a thermometer.

**When this procedure applies:** a change happens in water inside an insulated cup, nothing boils or freezes, and you can read the temperature before and after.

> [!question] Entry Prediction
>
> 1. You give 100 g of water and 100 g of iron the **same** amount of heat. Do their temperatures rise equally?
> 2. You dissolve solid sodium hydroxide in water and the water gets warmer. Did the dissolving **absorb** or **release** heat?
>
> Commit to both answers before opening the key.

> [!check]- Answer & Why
>
> 1. **No.** With 4180 J each, the water rises 10 °C and the iron about 93 °C. Each gram of iron needs much less energy per degree.
> 2. **It released heat.** The thermometer is in the water, which *gained* energy. That energy came from the particles that were changing.

### Conceptual Why + Worked Example

#### Where the temperature change comes from

Temperature tracks the average kinetic energy of particles. When particles react or dissolve, they rearrange, and their **potential energy** changes.

Energy is conserved. If the changing particles end with less potential energy, the difference goes elsewhere, mostly into faster motion of the surrounding water molecules. The thermometer rises. If they end with more potential energy, it is taken from the water's motion, and the thermometer falls.

So in a cup of solution:

- **System:** the particles that react or dissolve.
- **Surroundings:** the water, *even though it is mixed right in with them*.

```mermaid
flowchart LR
    subgraph CUP["Insulated cup: no energy crosses the wall"]
        S["SYSTEM<br/>reacting particles<br/>heat = q_rxn"]
        W["SURROUNDINGS<br/>water in the solution<br/>heat = q_surr"]
        S -->|"reaction releases heat: water warms"| W
        W -->|"reaction absorbs heat: water cools"| S
    end
    W --> T["Thermometer reports the water's temperature change"]
```

#### Not every substance warms equally

The **specific heat capacity**, $c$, is the energy needed to raise **1 gram** of a substance by **1 °C** (the same size step as 1 K).

| Substance | $c$ in J/(g·K) | Temperature rise of 100 g given 4180 J |
| --- | --- | --- |
| Liquid water | 4.18 | 10.0 °C |
| Aluminium | 0.90 | about 46 °C |
| Iron | 0.45 | about 93 °C |
| Lead | 0.13 | about 320 °C |

#### Building the formula by counting

| Situation | Energy needed for water |
| --- | --- |
| 1 g, up 1 °C | 4.18 J |
| 50 g, up 1 °C | 50 × 4.18 = 209 J |
| 50 g, up 3 °C | 50 × 4.18 × 3 = 627 J |

In general:

$$
q = mc\,\Delta T \qquad \Delta T = T_{\text{final}} - T_{\text{initial}}
$$

Here $m$ is the mass of **the material whose temperature you are describing**. A falling temperature makes $\Delta T$ negative, so $q$ comes out negative: that material lost energy.

#### The heat balance

The cup lets no energy in or out. So whatever one side gains, the other loses:

$$
q_{\text{rxn}} + q_{\text{surr}} = 0 \quad\Longrightarrow\quad q_{\text{rxn}} = -q_{\text{surr}}
$$

You cannot put a thermometer on "the reaction". You measure the water, calculate $q_{\text{surr}}$, then **flip the sign**.

#### Per mole of reaction

A bigger batch gives more heat, so to compare results you divide by how much reaction happened:

$$
\text{moles of reaction} = \frac{\text{moles of limiting reactant used}}{\text{its coefficient}}
$$

$$
\text{heat per mole of reaction} = \frac{q_{\text{rxn}}}{\text{moles of reaction}}
$$

#### Worked example

50.0 mL of 1.00 M HCl and 50.0 mL of 1.00 M NaOH, both at 22.0 °C, are mixed in an insulated cup. The temperature rises to 28.7 °C.

$$
\text{HCl(aq)} + \text{NaOH(aq)} \rightarrow \text{NaCl(aq)} + \text{H}_2\text{O(l)}
$$

**Assumption:** the dilute solution behaves like water (1.00 g per mL and $c = 4.18$ J/(g·K)).

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Mass warmed | 100.0 mL → 100.0 g | The **whole** mixture changes temperature, not just the reactants |
| 2. Temperature change | 28.7 − 22.0 = +6.7 °C | Always final minus initial |
| 3. Water's heat | 100.0 × 4.18 × 6.7 = +2800 J | Positive: the water gained energy |
| 4. Reaction's heat | −2800 J = −2.80 kJ | Heat balance: flip the sign |
| 5. Moles of reaction | 0.0500 L × 1.00 M = 0.0500 mol | Both reactants run out together; coefficient is 1 |
| 6. Per mole | −2.80 / 0.0500 = **−56 kJ/mol** | Negative: this reaction releases heat |

Two significant figures are kept because $\Delta T = 6.7$ has two.

#### Two traps to clear

| Tempting claim | What is actually true |
| --- | --- |
| "The water warmed, so the reaction absorbed heat." | The water is the surroundings. It warmed because the reaction **gave up** energy, so $q_{\text{rxn}} < 0$. |
| "Equal heat warms everything equally." | $\Delta T = q/(mc)$. The rise depends on both the mass and the substance. |

### Faded Example

> [!question] Fill in the blanks  
> 4.00 g of solid ammonium nitrate, $\text{NH}_4\text{NO}_3$ (80.05 g/mol), dissolves in 100.0 g of water in an insulated cup. The temperature goes from 22.0 °C to 19.0 °C. Use $c = 4.18$ J/(g·K).
>
> $$
> \text{NH}_4\text{NO}_3\text{(s)} \rightarrow \text{NH}_4^+\text{(aq)} + \text{NO}_3^-\text{(aq)}
> $$
>
> 1. Mass that changed temperature: 100.0 g + ____ = ____ g
> 2. $\Delta T$ = ____ − ____ = ____ °C
> 3. $q_{\text{surr}} = mc\,\Delta T$ = ____ J
> 4. $q_{\text{rxn}}$ = ____ J
> 5. Moles dissolved = 4.00 / 80.05 = 0.0500 mol
> 6. Heat per mole = ____ kJ/mol
> 7. In one sentence, say which way energy moved.

> [!check]- Answer & Why
>
> 1. 100.0 + 4.00 = **104.0 g**. The dissolved solid is part of the solution that cooled.
> 2. 19.0 − 22.0 = **−3.0 °C**. Final minus initial keeps the minus sign.
> 3. 104.0 × 4.18 × (−3.0) = **−1300 J**. The water lost energy.
> 4. **+1300 J**. What the water lost, the dissolving particles gained.
> 5. +1.30 kJ / 0.0500 mol = **+26 kJ/mol**.
> 6. Energy moved **from the water into the dissolving particles**, raising their potential energy.

### Boundary Conditions & Failure Modes

The method assumes a **perfectly insulated cup** and a **constant** $c$. Check these before trusting a number.

| What breaks | Effect on your result |
| --- | --- |
| Releasing reaction, some heat leaks to cup and air | Water warms too little, so the size of $q_{\text{rxn}}$ is **underestimated** |
| Absorbing reaction, cup and room feed heat in | Water cools too little, so the size is again **underestimated** |
| Slow change | Heat has longer to leak before you read the peak or low point |
| Something melts, freezes, or boils | Heat moves without the usual temperature change, so $mc\,\Delta T$ alone misses it |
| Very wide temperature range | $c$ may not stay constant |
| Some limiting reactant is left unreacted | Dividing by all of it makes the per-mole value too small in size |
| Concentrated or non-water solutions | $c = 4.18$ may be a poor estimate |

**How much is not how fast.** Calorimetry tells you how much energy a change transfers. It does not tell you how quickly the change happens. Iron rusting releases heat, but so slowly that a simple cup would lose it before you could measure it.

### Exit Check (Unassisted Problem & Transfer)

Work both on paper without looking back.

> [!question] Problem 1: a new reaction  
> 1.00 g of zinc powder (65.38 g/mol) is added to 50.0 mL of 0.200 M $\text{CuSO}_4$ in an insulated cup. The temperature rises from 21.5 °C to 31.9 °C.
>
> $$
> \text{Zn(s)} + \text{CuSO}_4\text{(aq)} \rightarrow \text{ZnSO}_4\text{(aq)} + \text{Cu(s)}
> $$
>
> Find the heat per mole of reaction, with sign. Treat the solution like water and ignore the heat taken up by the solid metals.

> [!check]- Answer & Why
>
> - **Water's heat:** 50.0 × 4.18 × 10.4 = +2170 J.
> - **Reaction's heat:** −2170 J, by the heat balance.
> - **Limiting reactant:** Zn is 1.00 / 65.38 = 0.0153 mol. $\text{CuSO}_4$ is 0.0500 × 0.200 = 0.0100 mol. The ratio is 1:1, so $\text{CuSO}_4$ limits.
> - **Per mole:** −2.17 kJ / 0.0100 mol = **−217 kJ/mol**.
>
> Dividing by the zinc would be wrong because about a third of it never reacts.

> [!question] Problem 2: transfer, with no reaction at all  
> A 75.0 g piece of unknown metal at 100.0 °C is dropped into 100.0 g of water at 22.0 °C in an insulated cup. Both settle at 27.0 °C.
>
> 1. Find the metal's $c$. Is it aluminium (0.90), iron (0.45), copper (0.39), or lead (0.13)?
> 2. If some of the metal's heat had leaked into the cup, would your calculated $c$ be too high or too low?

> [!check]- Answer & Why
>
> 1. The water gains $100.0 \times 4.18 \times 5.0 = 2090$ J, so the metal's $q$ is −2090 J. Its $\Delta T$ is 27.0 − 100.0 = −73.0 °C. Then $c = (-2090)/(75.0 \times -73.0) = 0.38$ J/(g·K), which points to **copper**. The same heat balance works: one side's loss is the other side's gain.
> 2. **Too low.** The metal gave up more heat than the water received. Counting only the water's share understates the metal's loss, and therefore its $c$.

**Ready to move on if** you got both signs right, chose the correct mass each time, and identified the limiting reactant without a prompt.

### Retention Anchors

**Decision triggers**

- You see a temperature change in a solution: start with $q = mc\,\Delta T$ for the water.
- You need the reaction's heat: flip the sign.
- You see "per mole": find the limiting reactant.

**Invariants**

- In an insulated cup, $q_{\text{rxn}} + q_{\text{surr}} = 0$.
- $\Delta T$ is always final minus initial.
- Water warms means the reaction has negative $q$. Water cools means it has positive $q$.

**Error traps**

- Using the solute's mass alone as $m$.
- Reporting the water's sign as the reaction's sign.
- Leaving J where kJ/mol is needed.
- Dividing by a reactant that was left over.

**Spiral link:** the thermometer shows the particle motion you studied with temperature, and the mole turns one cup's result into a value you can compare with any other batch.
