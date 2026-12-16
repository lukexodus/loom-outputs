## Chapter 5 Synthesis: Free-Energy Coupling: ATP, Gradients, and Driven Transport

The chapter in one sentence: cells hold some things **far from equilibrium**, then link their return toward equilibrium to jobs that would not happen on their own.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Fuel breakdown or light"] --> B["Proton pumping across a membrane"]
    B --> C["Proton-motive force<br/>(voltage plus pH difference)"]
    C -->|"drives ATP synthase"| D["ATP/ADP ratio held<br/>far from equilibrium"]
    A -->|"direct phosphoryl transfer"| D
    D --> E["Large negative ΔG<br/>of ATP hydrolysis"]
    E -->|"shared intermediate"| F["Uphill chemical reactions"]
    E -->|"phosphorylated pump changes shape"| G["Na⁺/K⁺ pump:<br/>3 Na⁺ out, 2 K⁺ in"]
    G --> H["Na⁺ and K⁺<br/>concentration gradients"]
    H -->|"ions leak through channels"| I["Membrane voltage"]
    G -->|"small direct share"| I
    H --> J["Electrochemical<br/>driving force"]
    I --> J
    J -->|"passive leaks"| K["Gradients tend to run down"]
    K -->|"opposed by pumping"| H
    J -->|"cotransport"| L["Solute driven uphill"]
    C -->|"H⁺ cotransport"| L
```

Read it as a chain of conversions. Each arrow that does work has a **physical link**, such as an intermediate, a shape change or a shared transporter. Without the link, the free energy is released as heat.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | Failure mode |
| --- | --- | --- | --- |
| **ΔG°′** vs **ΔG** | comparing reactions under standard conditions | deciding direction in a real cell | Using −30 kJ/mol as ATP's value in the cell |
| **Direction (ΔG)** vs **rate (kinetics)** | asking "can it go this way?" | asking "how fast?" | Assuming a very negative ΔG means a fast reaction |
| **ATP amount** vs **ATP/ADP·Pᵢ ratio** | asking how long the supply lasts at a given flux | asking how much work each ATP can do | Thinking that some ATP left means enough ΔG left |
| **Coupled** vs **merely simultaneous** | a shared intermediate or shape change links the steps | two processes only happen near each other | Adding ΔG values and assuming that guarantees coupling |
| **E_X (Nernst)** vs **V_m** | finding where one ion would be at equilibrium | describing the membrane's actual voltage | Treating V_m as if it always equals E_K |
| **Equilibrium** vs **steady state** | net flux is zero with no energy input | levels are constant because pumping cancels leaks | Reading "unchanging" as "costs nothing" |
| **Channel** vs **pump** vs **cotransporter** | channel: downhill only | pump: spends ATP (or light, or redox energy); cotransporter: spends another solute's gradient | Expecting a channel to build a gradient |
| **Concentration gradient** vs **electrochemical gradient** | the solute is uncharged | the solute is charged | Predicting ion flow from concentrations alone |
| **Immediate** vs **delayed** effect of pump block | seconds: lose the pump's small direct voltage share | longer: gradients run down, transport fails, cells swell | Expecting the voltage to collapse at once |

### Interleaved Practice Set

Try each one before opening the answer. For all problems, use 37 °C, RT = 2.58 kJ/mol, F = 96.5 kJ/(mol·V), and 61.5 mV per tenfold ratio for a monovalent ion.

> [!question] 1. A pump with ATP still in the tank  
> A cell has Na⁺ at 12 mM inside and 145 mM outside, K⁺ at 140 mM inside and 4 mM outside, and V_m = −70 mV. ATP hydrolysis initially gives ΔG = −55 kJ/mol. Oxygen is then cut off, and Q = [ADP][Pᵢ]/[ATP] rises 100-fold.
>
> Can the Na⁺/K⁺ pump run forward before and after, assuming the ion gradients have not yet changed?

> [!check]- Answer & Why  
> **Cost of one cycle**
>
> - Each Na⁺ out: 2.58 × ln(145/12) + 96.5 × 0.070 = 6.4 + 6.8 = 13.2 kJ/mol
> - Each K⁺ in: 2.58 × ln(140/4) − 96.5 × 0.070 = 9.2 − 6.8 = 2.4 kJ/mol
> - Total: 3(13.2) + 2(2.4) = **about 44.4 kJ/mol**
>
> **Before:** −55 + 44.4 = −10.6 kJ/mol, so the pump runs forward.
>
> **After:** each tenfold rise in Q adds 5.9 kJ/mol, so ATP's ΔG becomes about −55 + 11.8 = −43 kJ/mol. The sum is now about +1 kJ/mol, so the pump **stalls** and would tend slightly to reverse.
>
> **Why it matters:** the pump can fail while ATP is still present. What counts is the distance from equilibrium, not only the amount of ATP.

> [!question] 2. Two machines that waste ATP  
> Glutamate + NH₄⁺ → glutamine has ΔG°′ = +14.2 kJ/mol. ATP hydrolysis has ΔG°′ = −30.5 kJ/mol.
>
> - **Variant enzyme:** it moves phosphate from ATP to glutamate, but water removes that phosphate before NH₄⁺ can react.
> - **Variant pump (hypothetical):** ATP phosphorylates it, but water removes the phosphate before the pump changes shape.
>
> The summed ΔG for glutamine synthesis is negative. Will either variant do its job?

> [!check]- Answer & Why  
> The normal summed value is +14.2 − 30.5 = **−16.3 kJ/mol**, so coupling is thermodynamically possible. **Neither variant achieves it.**
>
> In both, the intermediate is destroyed before its energy is used for the next step. The net result is just ATP hydrolysis, and the free energy leaves as **heat**. No glutamine forms through this route, and no ions are moved.
>
> **Why:** a negative sum on paper says coupling is allowed. A mechanism has to actually connect the steps.

> [!question] 3. "More K⁺ outside, so K⁺ must flow in"  
> A cell has 140 mM K⁺ inside. Outside K⁺ is raised from 4 to 12 mM. V_m starts at −70 mV and settles at −55 mV.
>
> A classmate says that K⁺ now has a steady net flow into the cell. Check this.

> [!check]- Answer & Why  
> **Equilibrium potential for K⁺**
>
> - Before: 61.5 × log₁₀(4/140) ≈ −95 mV
> - After: 61.5 × log₁₀(12/140) ≈ −66 mV
>
> **Driving force (V_m − E_K)**
>
> - Before: −70 − (−95) = +25 mV, so net K⁺ flow is **outward**.
> - Just after the change, with V_m still −70: −70 − (−66) = −4 mV, so net flow is briefly **inward**.
> - After settling: −55 − (−66) = +11 mV, so net flow is **outward** again.
>
> The classmate is right only for the brief initial moment. Inside K⁺ is still far higher than outside, and the direction depends on concentration **and** voltage together. V_m does not settle exactly at E_K because other ions also leak.

> [!question] 4. The sugar that leaves  
> A symporter carries 2 Na⁺ with 1 uncharged glucose. At first, Na⁺ is 12 mM inside and 145 mM outside, V_m = −70 mV, and glucose is 1000 times more concentrated inside than outside.
>
> The Na⁺/K⁺ pump is blocked. Much later, Na⁺ inside is 70 mM and V_m = −35 mV. What happens to glucose transport at the start and at the later time?

> [!check]- Answer & Why  
> **At the start:** each Na⁺ entering gives −13.2 kJ/mol. The maximum glucose ratio is exp(2 × 13.2 / 2.58), about **28,000-fold**. The actual ratio of 1000 is below this, so glucose can still be imported. Blocking the pump does not remove the Na⁺ gradient instantly.
>
> **Later:** each Na⁺ now gives 2.58 × ln(70/145) − 96.5 × 0.035 = −1.9 − 3.4 = −5.3 kJ/mol. The maximum ratio is exp(2 × 5.3 / 2.58), about **60-fold**.
>
> Since 1000 is greater than 60, the symporter runs **backward**, and glucose and Na⁺ leave the cell.
>
> **Why:** the symporter never used ATP directly, but it depended on the gradient that ATP maintained.

### Novel Transfer Challenge

> [!question] Can a waste product pay the energy bill?  
> A fermenting bacterium makes large amounts of lactate⁻. To keep its membrane charged, it normally runs its F-type ATPase **in reverse**, spending ATP to pump H⁺ out.
>
> It also has a transporter that exports **1 lactate⁻ together with 2 H⁺**. Assume the pH is the same inside and outside.
>
> 1. With lactate at 200 mM inside and 2 mM outside, how negative a membrane voltage could this transporter help build?
> 2. Lactate outside later rises to 40 mM while V_m is −100 mV. What happens?
> 3. Why could the first situation save the cell ATP?
>
> *Hint: first work out the net charge that leaves in each cycle.*

> [!check]- Answer & Why  
> **Net charge:** two positive charges and one negative charge leave, so **+1 moves out** per cycle. This makes the inside more negative. Because the pH values are equal, H⁺ has no concentration term.
>
> **Stall condition:** the energy from lactate running down its concentration difference equals the electrical cost of moving +1 out.
>
> **1.** The lactate ratio is 100, or two tenfold steps. The limit is 61.5 × 2 = 123, so V_m can be pushed to about **−123 mV**.
>
> **2.** The ratio is now only 5. The limit is 61.5 × log₁₀(5), about 43 mV in size. The actual voltage of −100 mV is much stronger than this, so the transporter tends to run **backward**. It brings lactate and 2 H⁺ into the cell, which drains the voltage.
>
> **3.** In the first situation, the outward lactate gradient does some of the H⁺ pumping. The ATPase then has less pumping to do and uses less ATP. The benefit depends on lactate being removed from the surroundings, for example by neighboring microbes or by flow.
>
> **What you combined:** ATP-driven pumping, electrochemical gradients, cotransport stoichiometry and the stall condition. A gradient of a "waste" solute can be a source of free energy, just like a Na⁺ gradient.
