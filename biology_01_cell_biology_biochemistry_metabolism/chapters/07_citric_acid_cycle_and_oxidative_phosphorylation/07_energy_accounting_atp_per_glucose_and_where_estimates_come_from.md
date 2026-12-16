## Energy Accounting: ATP per Glucose and Where Estimates Come From

### Advance Organizer

**Goal.** Build the ATP total for one glucose from its parts, name every assumption, and recalculate when one assumption changes.

**What you already have:**

- **Chemiosmosis (ch07.it05):** the electron transport chain stores energy as a proton-motive force ($\Delta p$), and ATP synthase spends it to make ATP.
- **Glycolysis payoff (ch06.it03):** one glucose gives a net 2 ATP, 2 NADH and 2 pyruvate.
- **Citric acid cycle (ch07.it02):** each acetyl-CoA gives 3 NADH, 1 FADH₂, 1 GTP or ATP, and 2 CO₂.

**When this procedure applies.** Use it when a fuel is oxidized completely to CO₂, oxygen is available, and you want ATP **per molecule of fuel**. It does not tell you ATP **per second**.

**The core idea.** ATP is counted through two routes:

1. **Direct:** an enzyme moves a phosphate onto ADP (or GDP). This is substrate-level phosphorylation, and it comes in whole numbers.
2. **Indirect:** electron carriers cause protons to be pumped, and returning protons drive ATP synthase. This exchange rate need not be a whole number.

> [!question] Entry Prediction  
> A classmate writes: "10 NADH × 3 ATP + 2 FADH₂ × 2 ATP + 4 ATP = 38 ATP per glucose."
>
> Which numbers in this calculation would you trust, and which would you question? Must two different tissues get the same ATP from one glucose?

> [!check]- Answer & Why  
> Trust the **carrier counts** (10 NADH, 2 FADH₂) and the **4 direct ATP**. These follow from the reactions of the pathway.
>
> Question the **3 and 2**. No enzyme converts one NADH into three ATP. NADH causes protons to be pumped, and ATP synthase and the transporters use those protons at their own ratios.
>
> Two tissues need not match, because they can carry cytosolic electrons into the mitochondrion by different routes and can leak different shares of their protons.

### Conceptual Why + Worked Example

#### Three terms before we count

- **P/O ratio:** ATP made per electron pair delivered to oxygen. The "O" is one oxygen atom, which is half an O₂.
- **Shuttle:** a relay that moves the *electrons* of cytosolic NADH into the mitochondrion, because NADH itself cannot cross the inner membrane.
- **Proton leak:** protons that return to the matrix without making or delivering ATP. Their energy becomes heat.

#### The exchange rates

Think of protons as a currency. Carriers earn it and ATP costs it.

**Earning.** An NADH entering at Complex I causes about **10 H⁺** to be pumped. Electrons from FADH₂ enter at ubiquinone, skip Complex I, and pump about **6 H⁺**.

**Spending.** One ATP delivered to the cytosol has two costs:

- **Making it:** the mammalian ATP synthase uses 8 H⁺ per 3 ATP, about **2.7 H⁺** each.
- **Transport:** ADP and phosphate must get in and ATP must get out. An ADP/ATP antiporter and a phosphate/H⁺ symporter together cost about **1 H⁺** per ATP.

| Accounting choice | H⁺ per ATP | P/O for NADH | P/O for FADH₂ |
| --- | --- | --- | --- |
| Structure-based (mammal) | about 3.7 | 10 / 3.7 ≈ 2.7 | 6 / 3.7 ≈ 1.6 |
| Conventional working value | 4 | 10 / 4 = 2.5 | 6 / 4 = 1.5 |

This unit uses the **conventional values** unless stated otherwise. They are close to measurements on isolated mitochondria and leave a little margin below the structural maximum.

#### The two shuttles

| Shuttle | How electrons travel | Enters the chain as | H⁺ per cytosolic NADH |
| --- | --- | --- | --- |
| **Malate-aspartate** (prominent in heart and liver) | NADH reduces oxaloacetate to malate. Malate enters and is oxidized, remaking NADH in the matrix. | Matrix NADH, at Complex I | about 10 |
| **Glycerol phosphate** (prominent in insect flight muscle) | NADH reduces a triose phosphate to glycerol 3-phosphate. A membrane enzyme oxidizes it and passes the electrons through FAD. | Ubiquinone, bypassing Complex I | about 6 |

The second route gives up some ATP yield. In return, it is fast and effectively one-way, so it keeps working even when the matrix already holds a high share of NADH.

#### Map of the ledger

```mermaid
flowchart TD
  G["Glucose"] --> GL["Glycolysis (cytosol)"]
  GL -->|"2 ATP net"| T["ATP total"]
  GL -->|"2 NADH"| S{"Which shuttle?"}
  GL -->|"2 pyruvate"| PDH["Pyruvate dehydrogenase"]
  S -->|"malate-aspartate"| N["NADH entry at Complex I"]
  S -->|"glycerol phosphate"| Q["Entry at ubiquinone"]
  PDH -->|"2 NADH"| N
  PDH -->|"2 acetyl-CoA"| C["Citric acid cycle"]
  C -->|"6 NADH"| N
  C -->|"2 FADH2"| Q
  C -->|"2 GTP or ATP"| T
  N -->|"10 H+ per pair"| P["Proton-motive force"]
  Q -->|"6 H+ per pair"| P
  P -->|"about 4 H+ per ATP"| T
  P -->|"leak"| H["Heat"]
```

#### Worked example: one glucose in a heart cell

**Assumptions:** malate-aspartate shuttle, 4 H⁺ per ATP, no additional leak, and 1 GTP counts as 1 ATP.

**Step 1. Collect what each stage produces.** Do this first, because these counts do not depend on any exchange rate.

| Stage | Direct ATP | NADH | FADH₂ | CO₂ |
| --- | --- | --- | --- | --- |
| Glycolysis | 2 (net) | 2 (cytosol) | 0 | 0 |
| Pyruvate dehydrogenase, ×2 | 0 | 2 | 0 | 2 |
| Citric acid cycle, ×2 | 2 | 6 | 2 | 4 |
| **Total** | **4** | **10** | **2** | **6** |

**Step 2. Check the electrons.** Carbon in glucose has an average oxidation state of 0, and carbon in CO₂ is +4. Six carbons therefore release 24 electrons, or 12 pairs. The table has 10 + 2 = 12 carriers, so nothing is missing.

Each O₂ accepts 4 electrons, so 24 electrons need **6 O₂**. This gives the overall balance:

$$
\mathrm{C_6H_{12}O_6 + 6\,O_2 \rightarrow 6\,CO_2 + 6\,H_2O}
$$

Oxygen does not attack the glucose directly. It collects electrons at the far end of the chain.

**Step 3. Route each carrier.** The shuttle turns the 2 cytosolic NADH into matrix NADH. So 10 pairs enter as NADH and 2 enter at ubiquinone.

**Step 4. Convert to protons.** Counting protons first keeps fractions out until the end.

$$
10 \times 10 + 2 \times 6 = 112\ \mathrm{H^+}
$$

**Step 5. Buy ATP with those protons.**

$$
112 / 4 = 28\ \text{ATP}
$$

**Step 6. Add the direct ATP**, which used no proton currency in this ledger.

$$
28 + 4 = \mathbf{32\ \text{ATP per glucose}}
$$

#### The same method as one line

$$
\text{ATP} = S + \frac{(10\,n_N + 6\,n_Q)(1-f)}{c}
$$

- $S$ is the direct ATP (4 for glucose).
- $n_N$ is the number of electron pairs entering as NADH at Complex I.
- $n_Q$ is the number entering at ubiquinone.
- $f$ is the fraction of pumped protons lost to **extra** leak, beyond the chosen baseline.
- $c$ is the proton price of one ATP.

#### Where did the rest of the energy go?

Oxidizing glucose has $\Delta G°' \approx -2870$ kJ/mol. The fraction captured depends on what you say one ATP is worth.

| Value used per ATP | Energy held in 32 ATP | Share of 2870 kJ |
| --- | --- | --- |
| Standard, about 30.5 kJ/mol | about 980 kJ | about 34% |
| Cell conditions, about 50 to 60 kJ/mol | about 1600 to 1900 kJ | about 56 to 67% |

The cell values are larger because the cell holds ATP far from equilibrium (ch05.it01). That is the relevant figure for useful work in a living cell. The glucose value also shifts with concentrations, but only slightly relative to 2870.

> [!warning] Misconception: "All of glucose's energy becomes ATP"  
> A large share is released as heat. This is also why each major downhill step can run firmly in one direction: a step that captured every bit of its free energy would have $\Delta G = 0$ and no net forward flux. Some of $\Delta p$ is also spent moving molecules across the membrane instead of turning the synthase.

> [!warning] Misconception: "One glucose gives exactly 36 or 38 ATP"  
> Those figures assumed whole numbers of ATP per carrier (3 and 2). The current estimate is **about 30 to 32**, and even that depends on tissue and conditions.

### Faded Example

**Case:** one glucose in an insect flight muscle cell that uses only the glycerol phosphate shuttle. Keep 4 H⁺ per ATP and no extra leak.

**Step 1 (given).** Direct ATP = 4, NADH = 10 (2 cytosolic, 8 matrix), FADH₂ = 2.

**Step 2 (given).** There are 12 electron pairs, so 6 O₂ are consumed.

> [!question] Complete steps 3 to 6  
> 3. $n_N =$ ____ and $n_Q =$ ____  
> 4. Protons pumped = ____  
> 5. ATP from protons = ____  
> 6. Total ATP = ____
>
> Then explain why O₂ use per glucose does or does not change compared with the heart cell.

> [!check]- Answer & Why  
> 3. $n_N = 8$ and $n_Q = 4$. The 2 cytosolic pairs now join the 2 FADH₂ pairs at ubiquinone.  
> 4. $8 \times 10 + 4 \times 6 = 104$ H⁺.  
> 5. $104 / 4 = 26$ ATP.  
> 6. $26 + 4 = 30$ ATP.
>
> **O₂ use stays at 6.** The same 12 electron pairs still end on oxygen. The shuttle changes where 2 pairs *enter* the chain, so it changes how many protons they pump, not how many electrons there are. Each rerouted pair loses 4 H⁺, or 1 ATP.

### Boundary Conditions & Failure Modes

| Situation | What happens to the procedure |
| --- | --- |
| **Partial uncoupling** | Set $f > 0$. Direct ATP stays in the ledger, but proton-derived ATP falls. |
| **Near-complete uncoupling** | The formula's floor of 4 can be too generous, because ATP synthase may run backward and consume ATP. |
| **Complex I lost, no bypass** (typical mammalian case) | Matrix NADH cannot be reoxidized. NAD⁺ runs out, so pyruvate dehydrogenase and the cycle stall. If cytosolic NADH goes to lactate, yield is about 2 ATP per glucose. |
| **Complex I bypassed** (some yeasts have an enzyme that does this) | NADH electrons reach ubiquinone without pumping at Complex I, so the pathway continues at about 6 H⁺ per pair. |
| **No oxygen** | The chain backs up. Use the fermentation ledger: 2 ATP per glucose. |
| **Intermediates withdrawn for biosynthesis** | Not all the carbon reaches CO₂, so the complete-oxidation total does not apply. |
| **Different species** | The number of H⁺ per turn of the synthase rotor differs, so $c$ differs. |

**The key trap with blocked complexes:** you cannot simply subtract the protons of a missing step. First ask whether electrons still have a path to oxygen. If they do not, the upstream pathway stops too.

#### Why "about 30 to 32" is an estimate

Using the structural price of about 3.7 H⁺ per ATP, the heart cell ledger gives $112 / 3.67 + 4 \approx 34.5$. Charging also for pyruvate import and for the proton cost of the malate-aspartate shuttle lowers this to about 33.5. Real membranes also leak, which lowers it further.

So 30 to 32 is a sensible working range built on rounded prices. It is not a constant of nature, and an actively leaking tissue can fall below it.

### Exit Check (Unassisted Problem & Transfer)

Work both without looking back. Use 4 H⁺ per ATP.

> [!question] Problem 1: an uncoupler  
> A cell uses the malate-aspartate shuttle. An uncoupler such as 2,4-dinitrophenol diverts **half** of all pumped protons.
>
> a) How many ATP does one glucose now give?  
> b) How much O₂ is used per glucose?  
> c) By what factor must glucose use rise to keep ATP output per second unchanged?  
> d) What happens to heat production, and why?

> [!check]- Answer & Why  
> a) $4 + 112 \times 0.5 / 4 = 4 + 14 = \mathbf{18}$ ATP. Leak affects only the proton-derived part.
>
> b) Still **6 O₂**. Complete oxidation releases the same 12 electron pairs.
>
> c) $32 / 18 \approx \mathbf{1.8}$ times. O₂ use per second rises by the same factor, assuming the chain and fuel supply can keep up.
>
> d) Heat rises. Half the protons return without doing ATP work, and more fuel is being oxidized each second.

> [!question] Problem 2: a new fuel  
> A heart cell takes up **lactate** and oxidizes it completely. Lactate is first converted to pyruvate in the cytosol, which makes 1 NADH. The cell uses the malate-aspartate shuttle. Ignore the cost of bringing lactate into the cell.
>
> a) Build the ledger: ATP per lactate and O₂ per lactate.  
> b) Recalculate ATP for a cell with no functional Complex I but with a bypass enzyme that sends matrix NADH electrons to ubiquinone.  
> c) Without that bypass, why would your method from (a) fail?

> [!check]- Answer & Why  
> a) The carriers are:
>
| Step | NADH | FADH₂ | Direct ATP |
| --- | --- | --- | --- |
| Lactate to pyruvate | 1 | 0 | 0 |
| Pyruvate dehydrogenase | 1 | 0 | 0 |
| One turn of the cycle | 3 | 1 | 1 |
| **Total** | **5** | **1** | **1** |
>
> Protons: $5 \times 10 + 1 \times 6 = 56$. ATP: $56 / 4 + 1 = \mathbf{15}$.
>
> There are 6 electron pairs, so **3 O₂** are used. Check: $\mathrm{C_3H_6O_3 + 3\,O_2 \rightarrow 3\,CO_2 + 3\,H_2O}$.
>
> b) All 6 pairs now pump 6 H⁺ each: $36 / 4 + 1 = \mathbf{10}$ ATP. O₂ use is still 3, because the electrons still reach oxygen.
>
> c) NADH would have no route into the chain, so NAD⁺ would not be regenerated. Both the lactate-to-pyruvate step and the later oxidations need NAD⁺. The problem is a stalled pathway, not merely a smaller yield per carrier.

### Retention Anchors

**Procedure:** **Count → Check → Route → Pump → Pay → Add.**

1. Count carriers and direct ATP.
2. Check electron pairs against O₂.
3. Route each pair to Complex I or ubiquinone.
4. Total the protons pumped.
5. Divide the usable protons by the price of an ATP.
6. Add the direct ATP.

**Decision triggers:**

- "Which shuttle?" changes $n_N$ and $n_Q$.
- "Leaky or uncoupled?" changes $f$.
- "Blocked complex?" means first asking whether electrons can still reach O₂.
- "Different fuel?" means rebuilding the carrier table from the start.

**Invariants for complete oxidation of one glucose:** 6 CO₂, 6 O₂ and 12 electron pairs. The shuttle and the leak change the ATP total, not these numbers.

**Error traps:**

- Treating 2.5 and 1.5 as fixed reaction stoichiometries.
- Forgetting that glycolytic NADH starts in the cytosol.
- Using glycolysis's 4 ATP made instead of its net 2.
- Confusing ATP per glucose with ATP per second.
