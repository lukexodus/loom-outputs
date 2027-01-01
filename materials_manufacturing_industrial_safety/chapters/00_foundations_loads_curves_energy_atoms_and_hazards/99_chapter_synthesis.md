## Chapter 0 Synthesis: Foundations: Loads, Curves, Energy, Atoms and Hazards

One question links the chapter: **what is pushing or stored, what is holding it, and what lets it go?**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    T["Heat added"] --> J["Atoms jiggle more"]
    J --> X{"Is the part or fluid free to expand?"}
    X -->|"Yes"| L["It gets bigger"]
    X -->|"No"| F["Force or pressure builds"]
    F --> S["Load per area in MPa = force ÷ area"]
    Z["Size change: diameter × k gives area × k²"] --> S
    S --> C{"More than the material can take?"}
    F --> E["Work done and energy stored"]
    G["Graphs: slope gives rate, area can give total"] --> E
    J --> H["More vapor, faster reaction, hotter gas"]
    H --> P["Stored hazard"]
    E --> P
    C -->|"Yes"| R["Release event"]
    P --> R
    R --> D["Motion, spray, fire, exposure or damage"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure if swapped |
| --- | --- | --- | --- |
| **A:** Force (N) vs **B:** load per area (MPa) | You need the total push on a lid or bolt | You need to know how hard the material is worked | A small MPa on a large area is dismissed, although the total force is huge |
| **A:** Multiply by $k^2$ vs **B:** take a square root | You know the diameter change and want the area or pull | You know the pull needed and want the diameter | The part is badly oversized or undersized |
| **A:** Slope vs **B:** area under a line | You ask "how fast?" or "how stiff?" | You ask "how much in total?" | Stiffness gets reported as energy |
| **A:** $E = Fx$ vs **B:** $E = \frac12 Fx$ | The force stays constant | The force rises in a straight line from zero | A spring's energy is doubled on paper |
| **A:** Adding axis vs **B:** multiplying axis | Equal steps add the same amount | Equal steps multiply by the same factor | Halfway from 10 to 100 is read as 55 instead of about 32 |
| **A:** °C vs **B:** kelvin | You state a reading or a temperature change | You compare temperatures as ratios | 200 °C is called twice as hot as 100 °C |
| **A:** Free expansion vs **B:** restrained expansion | The ends can move | The ends or walls block movement | A gap is checked but the force is missed |
| **A:** Stored hazard vs **B:** release event | You ask what could hurt | You ask what would let it out | Sparks are controlled while the pressure is forgotten, or the reverse |

### Interleaved Practice Set

[Unverified] All scenario values are invented for practice and are not design data.

> [!question] Problem 1: The upgraded hanger rod  
> A round rod, 10 mm across, carries 6,000 N and stretches 0.8 mm, rising in a straight line from zero. The load must now be 13,500 N at the same MPa. Stock diameters are 12, 14 and 16 mm.
>
> 1. What is the present load per area?
> 2. Which stock size do you choose?
> 3. How much energy does the original rod hold at 6,000 N?

> [!check]- Answer & Why
>
> 1. Area $= \pi \times 5^2 = 78.5$ mm². Load per area $= 6{,}000 / 78.5 \approx 76$ MPa.
> 2. Pull multiplier $= 2.25$, so diameter multiplier $= \sqrt{2.25} = 1.5$. The minimum is 15 mm, so choose **16 mm**. Never round a required size down.
> 3. $E = \frac12 \times 6{,}000 \text{ N} \times 0.0008 \text{ m} = 2.4$ J. The force built up from zero, so the factor of one half applies.

> [!question] Problem 2: The strap test sheet  
> A strap's force and stretch readings lie on a straight line from zero to 400 N at 50 mm. The sheet has a ticked box marked "safe". A worker says, "Pulling it to 100 mm only doubles the hazard."
>
> 1. What is the slope?
> 2. What energy is stored at 50 mm?
> 3. What is wrong with the worker's claim?

> [!check]- Answer & Why
>
> 1. Slope $= 400 / 50 = 8$ N/mm.
> 2. Area of the triangle: $\frac12 \times 400 \times 0.05 = 10$ J.
> 3. **If** the line stayed straight, the force would be 800 N and the energy 40 J, which is **four times** as much. The readings stop at 50 mm, so behaviour at 100 mm is [Unverified]. The strap could bend away from the line or break. The ticked box proves none of this.
>
> Keep people out of the path the strap or hook would take if it let go.

> [!question] Problem 3: The drum in the sun  
> A sealed, rigid drum holding some flammable solvent warms from 27 °C to 57 °C. Its flat lid is 500 mm across, and the pressure inside is now 0.02 MPa above the pressure outside. A colleague says, "0.02 MPa is tiny. Just pop the clamp."
>
> 1. What net force pushes on the lid?
> 2. Is the drum more than twice as hot as before?
> 3. What is stored, and what could let it out?

> [!check]- Answer & Why
>
> 1. Area $= \pi \times 250^2 \approx 196{,}000$ mm². Force $= 0.02 \times 196{,}000 \approx 3{,}900$ N, about the weight of 390 kg.
> 2. No. In kelvin it went from 300 K to 330 K, which is 10% higher.
> 3. **Stored pressure** and **flammable vapor**. Releasing the clamp can throw the lid. Escaping vapor mixes with air and can ignite if it meets a spark, flame or hot surface.
>
> Do not open it. Keep people clear, keep ignition sources away, and follow the site procedure for cooling and venting.

> [!question] Problem 4: From flask to tank  
> A reaction runs steadily in a 1 L flask. A heat graph has ticks at 1, 10 and 100 W per litre, and the operating point sits halfway between 10 and 100. The flask's walls can remove up to 50 W per litre. The plan is a tank of the same shape with every length 10 times larger.
>
> 1. How much heat is made per litre?
> 2. Can the tank remove it, using the same coolant and temperatures?

> [!check]- Answer & Why
>
> 1. The axis multiplies, so the reading is $10 \times 3.16 \approx 32$ W per litre.
> 2. Wall area grows by $10^2 = 100$. Volume has three directions, so it grows by $10^3 = 1{,}000$. Wall area per litre falls to one tenth, so cooling is about **5 W per litre**.
>
> Heat is made far faster than it is removed (32 against 5). The temperature rises, the reaction speeds up, and it can run away. [Inference] This assumes each square metre of tank wall removes heat as well as the flask wall did.

### Novel Transfer Challenge

> [!question] The blocked-in pipe  
> A steel pipe section is completely full of liquid solvent, with no gas space, and shut between two closed valves. It was isolated on a cool morning at 25 °C. By afternoon it is at 45 °C and its gauge reads 4 MPa.
>
> A flat end plate is held by 8 bolts, each with a cross-section of 113 mm². The pressure acts on a circle 100 mm across. A mechanic plans to loosen two bolts "to let it hiss out".
>
> 1. Explain how sunshine produced the pressure.
> 2. Find the force on the plate and the average load per area that this force puts on the bolts.
> 3. Why is the plan dangerous, and what should happen instead?

> [!check]- Answer & Why  
> **1. Atoms to force.** Warming makes the particles move more, and the liquid needs more room. It expands more than the steel around it, and the closed valves give it nowhere to go. Restrained expansion becomes pressure. The change is only 298 K to 318 K, but restraint can turn a small change into a large force.
>
> **2. Force and load per area.**
>
> - Area under pressure $= \pi \times 50^2 \approx 7{,}850$ mm².
> - Force $= 4 \times 7{,}850 \approx 31{,}400$ N, about the weight of 3.1 tonnes.
> - Each bolt's share $= 31{,}400 / 8 \approx 3{,}900$ N.
> - Added load per area $= 3{,}900 / 113 \approx 35$ MPa.
>
> This is a simplified average. It leaves out the load from tightening the bolts, assumes equal sharing, and ignores the smaller area at the threads.
>
> **3. Why the plan fails.**
>
> - Loosening two bolts changes how the load is shared and can tilt the plate, so some bolts carry more than the average.
> - The seal can open suddenly and spray flammable, possibly toxic, liquid at the mechanic.
> - The spray and its vapor can meet an ignition source.
>
> **Instead:** stop the job and keep people clear. Follow the site's isolation and permit procedure, relieve the pressure through a proper drain or relief route, and confirm zero pressure before touching any bolt. For the longer term, a trapped liquid section may need a thermal relief device.
>
> **The chain:** heat → expansion → restraint → pressure × area → bolt load → release event.
