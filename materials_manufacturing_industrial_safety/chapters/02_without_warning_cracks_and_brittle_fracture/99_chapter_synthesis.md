## Chapter 2 Synthesis: Without Warning: Cracks and Brittle Fracture

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    GEO["Hole, corner or notch"] --> FLOW["Force-flow crowding"]
    TIP["Sharper tip: larger a/ρ"] --> FLOW
    FLOW --> PEAK["Local peak = Kt × average stress"]
    COLD["Colder structural steel"] --> SLIP["Slip gets harder, cleavage wins more easily"]
    PEAK --> YQ{"Can the metal yield enough there?"}
    SLIP --> YQ
    YQ -- "Yes" --> SPREAD["Local yielding spreads the load"]
    YQ -- "No" --> CRACK["Crack starts, or an existing flaw is loaded"]
    SPREAD -- "Load keeps rising" --> DUCT["Ductile tear: neck, dull fibrous face"]
    CRACK --> TEST{"Y·σ·√(πa) ≥ K_Ic ?"}
    STRESS["Higher tensile stress σ"] --> TEST
    SLIP --> TOUGH["Lower toughness"]
    TOUGH --> TEST
    TEST -- "No" --> HOLD["Crack does not run under these conditions"]
    TEST -- "Yes" --> RUN["Crack runs"]
    RUN -- "Little yielding" --> BRIT["Brittle face: flat, grainy, chevrons"]
    RUN --> PATH{"Metal continuous ahead?"}
    PATH -- "Welded" --> ON["Crack can carry onward"]
    PATH -- "Plate edge" --> STOP["Crack tends to be interrupted"]
    BRIT --> READ["Follow V tips back to the origin"]
    READ -. "Investigate geometry and flaws there" .-> GEO
```

**One-line chain:** geometry raises local stress, a flaw gives the crack a start, stress and toughness decide whether it runs, temperature can change the toughness, connectivity affects how far it goes, and the fracture face records where it began.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | Failure mode if mixed up |
| --- | --- | --- | --- |
| **Ductile** vs **brittle** signature | There is a neck or distortion and a dull, fibrous face | There is little deformation and a flat, grainy face, often with chevrons | Judging by shine alone; missing a mixed break |
| $K_t$ vs $K$ | Asking how much a hole or rounded notch raises local stress (no units) | Asking how hard a sharp crack is loaded, $K = Y\sigma\sqrt{\pi a}$ (MPa√m) | Treating a sharp crack as just another hole with a modest multiplier |
| $K$ vs $K_{Ic}$ | Describing the **demand** from this stress, crack and geometry | Describing the **resistance** of this material under stated conditions | Calling a material property a load, or the reverse |
| **Yield strength** vs **fracture toughness** | Checking whether the section deforms permanently | Checking whether a crack runs | Buying a stronger steel that tolerates a smaller crack |
| **Charpy energy** vs $K_{Ic}$ | Comparing or screening notched-bar behaviour at a stated temperature (J) | Calculating critical crack size (MPa√m) | Putting joules into the crack equation |
| **Crack start** vs **crack run** | Looking at corners, holes, weld flaws and local peaks | Looking at $a$, $\sigma$, toughness and the path ahead | Fixing where it goes while leaving where it begins, or the reverse |
| **Origin** vs **root cause** | Locating the starting spot on the face | Explaining why that spot was able to fail (design, material, load, temperature, process) | Closing an investigation at "it started at the corner" |

### Interleaved Practice Set

> [!question] 1 · The same crack on two days  
> A wide, thick steel plate carries a tensile stress of 200 MPa and has a 15 mm deep edge crack ($Y = 1.12$). Fracture tests give $K_{Ic} = 100$ MPa√m on a warm day and $40$ MPa√m on a cold one. Yield strength stays above 200 MPa throughout.  
> (a) Does the crack run on either day? (b) Find $a_c$ for each. (c) What would you expect the broken face to look like?

> [!check]- Answer & Why  
> **(a)** $K = 1.12 \times 200 \times \sqrt{\pi \times 0.015} \approx 48.6$ MPa√m. This is below 100, so it holds when warm. It is above 40, so it **runs when cold**.
>
> **(b)** $a_c = \frac{1}{\pi}\left(\frac{K_{Ic}}{Y\sigma}\right)^2$ gives about **63 mm warm** and **10 mm cold**. Toughness fell by a factor of 2.5, so $a_c$ fell by $2.5^2 = 6.25$.
>
> **(c)** Little deformation, a flat grainy face, and possibly chevrons pointing back to the edge crack.
>
> **Key idea:** neither the load nor the crack changed. The material's resistance did. An average stress below yield does not show that a cracked part is safe.

> [!question] 2 · The window corner  
> A cracked plate has a cut-out with a corner radius of 1 mm. Idealise the corner as a notch of depth $a = 16$ mm, with $K_t \approx 1 + 2\sqrt{a/\rho}$. Average stress is 60 MPa and yield strength is 250 MPa. Two fixes are proposed:  
> **A:** use a steel with 500 MPa yield strength but lower toughness.  
> **B:** keep the steel and enlarge the radius to 16 mm.  
> Which is better, and why?

> [!check]- Answer & Why
>
| Case | $K_t$ | Estimated peak | Compared with yield |
| --- | --- | --- | --- |
| Original | 9 | 540 MPa | Above 250 |
| Fix A | 9 | 540 MPa | Still above 500 |
| Fix B | 3 | 180 MPa | Below 250 |
>
> **Choose B.** It lowers the peak itself. A leaves the force-flow crowding unchanged, barely addresses the yield problem and gives up toughness, so any crack that forms has a smaller critical size.
>
> **Limits:** the formula is an idealisation, and 540 MPa is an elastic estimate. A ductile steel would yield locally before reaching it. B also needs checking that the larger radius fits the part and that no crack is already present.

> [!question] 3 · The overconfident report  
> A test panel with an 8 mm crack broke at 240 MPa with no visible neck. A service panel of the same steel, geometry, thickness and temperature will carry 120 MPa. A report states: "Stress is halved, so a crack up to 16 mm is the limit. Any flat fracture face like this one proves a 240 MPa overload."  
> Find both errors.

> [!check]- Answer & Why  
> **Error 1:** at fracture, $\sigma_f\sqrt{a}$ is roughly constant, so $a_c \propto 1/\sigma^2$. Halving stress allows **four times** the crack: $8 \times (240/120)^2 = 32$ mm.
>
> **Error 2:** a fracture face shows *how* a part broke. It does not by itself give the load. A low stress with a long crack or low toughness can also leave a flat face.
>
> **Limits:** 32 mm is the predicted critical size, not an allowable size; a real design stays well below it. The scaling also assumes $Y$ is unchanged, which may fail if the longer crack is large compared with the panel width.

> [!question] 4 · Reading backwards  
> After a cold night, a welded steel frame is found split across two joined members. The face is mostly flat and grainy. Chevron V tips point towards a small square-cornered access hole. The steel passed a tensile test at room temperature. Build the most plausible failure story, and name what is still unproven.

> [!check]- Answer & Why  
> **Plausible chain:** the square corner crowded the force flow → the local peak was high → a crack or existing flaw started there → cold lowered the steel's toughness → the crack became critical → the welded connection let it continue into the next member.
>
> **Still unproven:** the actual stress, whether a flaw existed beforehand, the steel's toughness at that temperature, and weld quality.
>
> **Evidence to get:** close examination of the origin, Charpy or fracture tests at service temperature, a stress analysis including the hole, and weld inspection records.
>
> **Trap:** the room-temperature tensile test measured neither cold behaviour nor resistance to a sharp crack. "Welding caused it" is also incomplete, because a continuous path explains spread more than initiation.

### Novel Transfer Challenge

> [!question] The lifting lug in the freezer warehouse  
> A frozen-fish warehouse welds a steel lifting lug to a long overhead beam. The lug has a sharp inside corner, and the store runs at −30 °C. It passed a proof load (a deliberate test load) at 25 °C.
>
| Data | Value |
| --- | --- |
| Local stress near the corner under the lifting load | 240 MPa |
| Possible undetected weld crack at that corner | 10 mm, $Y = 1.12$ |
| $K_{Ic}$ at 25 °C | 90 MPa√m |
| $K_{Ic}$ at −30 °C | 35 MPa√m |
| Yield strength | above 240 MPa at both temperatures |
>
> Treat the proof load as producing the same 240 MPa.
>
> 1. Why could the lug pass the proof test and still fracture in service?
> 2. A manager proposes a higher-strength steel. What must you ask?
> 3. Propose three independent safeguards.

> [!check]- Answer & Why  
> **1. Temperature changes the outcome.**  
> $K = 1.12 \times 240 \times \sqrt{\pi \times 0.010} \approx 47.6$ MPa√m.
>
| Condition | Demand vs resistance | Critical crack $a_c$ | Result |
| --- | --- | --- | --- |
| 25 °C | 47.6 < 90 | about 36 mm | Holds |
| −30 °C | 47.6 > 35 | about 5.4 mm | Crack runs |
>
> The warm proof test was not representative of cold service. This estimate applies the local peak across the whole crack. Stress usually falls away from a notch, so treat it as a rough, cautious screen.
>
> **2. Ask about toughness, not only strength:** Charpy and $K_{Ic}$ values at −30 °C or colder, for the plate, the weld metal and the heat-affected zone (the metal next to the weld that was altered by its heat). Higher strength does not reduce $K_t$ and does not guarantee a larger $a_c$.
>
> **3. Safeguards that act on different links:**
>
> - **Geometry:** use a generous inside radius to lower the peak.
> - **Material and process:** specify low-temperature toughness for steel and weld, with a qualified welding procedure.
> - **Flaw control:** inspect the weld with a method shown to reliably find cracks well below the critical size, with a safety margin.
>
> Also write the minimum service temperature into the design requirement. Dimension checks and a warm load test cannot catch a cold-toughness requirement that was never specified.
>
> **Transfer rule:** ask *how cold, how sharp, how stressed, how connected, and tested how?*
