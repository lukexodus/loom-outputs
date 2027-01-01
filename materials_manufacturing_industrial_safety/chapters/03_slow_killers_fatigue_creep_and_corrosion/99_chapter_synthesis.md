## Chapter 3 Synthesis: Slow Killers: Fatigue, Creep and Corrosion

A part can pass its strength check on day one and still fail later, because damage builds up or the part's condition changes. For any part, ask four things: **what is pulling, what surrounds it, what is it made of, and for how long?**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    L1["Repeating load"] --> F["Fatigue: crack is born and grows"]
    R["Stress raiser: hole, groove, weld, thread, pit"] --> F

    L2["Held load"] --> C["Creep: strain builds with time"]
    H["High temperature for this material"] --> C

    W["Electrolyte plus connected anode and cathode"] --> K["Corrosion: metal lost at the anode"]
    K -->|"section loss"| S["Higher stress on what remains"]
    K -->|"pits"| R
    S --> F
    S --> C
    S --> O["Overload of the remaining metal"]

    T["Tensile stress: load, tightening or welding"] --> SCC["Stress corrosion cracking"]
    E["Susceptible metal in a particular environment"] --> SCC
    T --> HE["Hydrogen-assisted cracking"]
    HY["Hydrogen supply in a susceptible strong steel"] --> HE

    F --> CR["Crack reaches critical size"]
    SCC --> CR
    HE --> CR
    CR --> X["Sudden fracture"]
    C --> RU["Too much movement, or rupture"]

    I["Inspection interval: half the growth time or less"] -.->|"aims to catch the crack first"| CR

    X --> D["Diagnose: Facts, Face, Force, Fit, Fault, Find out"]
    RU --> D
    O --> D
```

### Side-by-Side Discrimination Table

| Failure mode | What it needs | What drives the clock | Typical clue | Tempting wrong move |
| --- | --- | --- | --- | --- |
| **Fatigue** | Cyclic stress | Number and size of cycles | Beach marks, small final fracture zone or larger | "Below yield, so safe forever" |
| **Creep** | Held stress, heat relative to melting point | Time at stress and temperature | Slow stretch, sag or bulge | "It held today, so it will keep holding" |
| **Corrosion (metal loss)** | Anode, cathode, metal path, electrolyte | Time wet, and area ratio in a galvanic couple | Thinning, pits, rust | "It's only cosmetic" |
| **Stress corrosion cracking** | Tensile stress, susceptible metal, particular environment | Time under stress in that environment | Fine, often branching cracks, little stretching | "It's corrosion-resistant, so it can't crack" |
| **Hydrogen embrittlement** | Hydrogen, tensile stress, susceptible (often very strong) steel | Time for hydrogen to gather and the crack to advance | Delayed break, such as a plated bolt after tightening | "Use an even stronger bolt" |
| **Ductile overload** (contrast) | One load too big for what remains | A single event | Necking, stretching | Stopping before asking why the load or strength changed |
| **Brittle fracture** (contrast) | A flaw, tensile stress, low toughness | A single fast event | Flat face, chevrons | Blaming load alone and ignoring temperature and flaw |

**Close pairs**

| If you are torn between | Ask this |
| --- | --- |
| Fatigue or one-off overload | Does the face show a crack that grew in stages before the final break? |
| Creep or ductile overload | Did the shape change gradually at temperature, or in one event? |
| SCC or hydrogen | Is a harmful environment attacking in service, or did hydrogen enter during plating, pickling or a cathode reaction? Both can apply. |
| Runout or endurance limit | Did one test merely stop unbroken, or does testing show the curve levels off for this metal and condition? |
| Detectable size or critical size | Can we *find* it now, or will it *break* the part now? |

### Interleaved Practice Set

> [!question] 1. The thinner hanger  
> A round steel hanger rod in a wet washdown area has corroded evenly from 20 mm to 18 mm in diameter. A pump makes its load rise and fall all day, with the same forces as when it was new. The inspection interval is 5 months, based on a crack growth time of 10 months worked out for the new rod.
>
> (a) By how much has the stress risen?  
> (b) Can you keep the 5-month interval?

> [!check]- Answer & Why  
> **(a)** Stress rises as $(d_0/d)^2 = (20/18)^2 \approx 1.23$, about **23% higher**.
>
> **(b) Not on this evidence.** The highest and lowest stresses both scale up, so the stress *range* is also about 23% higher. Expect faster crack growth and a smaller critical crack. Pits would raise local stress further. The 10-month figure no longer describes this rod.
>
> Get a new growth estimate for the corroded condition, inspect now, and repair or replace the rod if it no longer meets its design requirement. Also stop the cause of the corrosion.

> [!question] 2. "We're only halfway"  
> A welded bracket sees 500 load cycles a day. Inspectors can reliably find a 2 mm crack, and the critical size is 20 mm. Test data in dry air show 9,000 cycles to grow from 2 to 10 mm, then 1,000 cycles from 10 to 20 mm. The bracket actually works in warm salty mist.
>
> (a) Based on the dry data, what is the longest interval allowed by the half rule?  
> (b) A 10 mm crack is found. A supervisor says, "Half the length, so half the life is left." Respond.  
> (c) Can you use the answer to (a) in the plant?

> [!check]- Answer & Why  
> **(a)** Growth time is $9{,}000 + 1{,}000 = 10{,}000$ cycles. Half is 5,000 cycles, or **10 days at most**.
>
> **(b)** Wrong. Only 1,000 of the 10,000 cycles remain in this data, about **2 days**, and that may be optimistic. A longer crack usually grows faster. Take the bracket out of service for repair or replacement.
>
> **(c) No.** A curve is valid only for conditions like those tested. Salty mist can speed crack birth and growth, and welds carry local stress peaks. Get data for the real environment, and meanwhile inspect much more often than the dry-air figure suggests.

> [!question] 3. One fix for two problems  
> Problem A: a lead support sheet has slowly sagged over years at 25 °C. Lead melts at 327 °C.  
> Problem B: a very strong zinc-plated steel bolt snapped hours after tightening, with no added load.
>
> A manager says, "Both were too weak. Buy stronger materials." Evaluate this.

> [!check]- Answer & Why  
> **A is likely creep.** The temperature ratio is $298 / 600 \approx 0.50$, above the rough 0.4 warning level. Room temperature is "hot" for lead. Reduce the stress, add support, or choose a more creep-resistant material. Short-term strength alone does not settle this.
>
> **B suggests hydrogen embrittlement.** Plating can supply hydrogen, tightening supplies tensile stress, and the thread root concentrates it. A *stronger* steel would generally be **more** susceptible. Check the fracture face, then consider a suitable lower strength grade, a lower-hydrogen coating process and proper baking.
>
> The two problems have different causes, so one blanket fix is unsafe.

> [!question] 4. Which bolts go first?  
> In a seawater splash zone, design A uses small carbon steel bolts in a large stainless steel plate. Design B uses small stainless bolts in a large carbon steel plate. Waves load both joints repeatedly. The checklist asks only, "Are all bolts present?"
>
> (a) Which design is more urgent?  
> (b) If an affected 12 mm bolt section corrodes evenly to 9 mm, how much does its stress rise for the same force?  
> (c) What is wrong with the checklist?

> [!check]- Answer & Why  
> **(a) Design A.** The less noble steel is the anode. It is small and connected to a large cathode, so loss is concentrated and fast. In B the anode is large, which usually spreads the attack, though you should still check around the holes.
>
> **(b)** $(12/9)^2 \approx 1.78$, about **78% higher**. Pits can then start fatigue cracks under the wave loading.
>
> **(c)** A bolt can be present and badly wasted or cracked. The check must *find and measure* section loss and cracks, including in hidden areas. Fix the design too, for example with compatible metals or insulation that breaks the electrical path, while keeping water out.

### Novel Transfer Challenge

> [!question] The seafood cooker basket  
> A stainless steel basket is lowered into hot salty water and lifted out 60 times a day, every day. It hangs from four welded lugs. After 14 months, one lug breaks during a normal lift.
>
> - The broken face has curved bands spreading from a small pit beside the weld, and a rough final zone.
> - Fine branching cracks appear elsewhere near the weld.
> - The load was normal, and the lug shows no noticeable stretching.
> - Inspection can reliably find a 3 mm crack. For this duty and environment, growth from 3 mm to critical is estimated at 8 weeks.
>
> The proposals are: "It broke while lifting, so it was overload," "Use a much stronger steel," and "Inspect yearly."
>
> Give your diagnosis, respond to all three proposals, set an inspection limit, and say what you would do today.

> [!check]- Answer & Why  
> **Provisional diagnosis: fatigue starting at a corrosion pit beside the weld, with stress corrosion cracking as a likely second mechanism.**
>
> - The curved bands and ordinary load point to fatigue.
> - The pit and weld are stress raisers.
> - Branching cracks, salt, stainless steel and welding stress point toward SCC.
> - Creep is unlikely. Even at 100 °C, the ratio is only about $373 / 1700 \approx 0.22$.
>
> **Still to check:** have a laboratory examine the fracture face and a cross-section to separate fatigue from SCC, and confirm the alloy and weld quality.
>
> **The proposals**
>
> - *Overload:* the lift was the trigger, not necessarily the root cause. The lug had probably lost its capacity gradually.
> - *Much stronger steel:* this does not remove the pit, weld, salt or load cycles, and may reduce crack tolerance. Choose for environmental resistance and toughness, and improve the weld detail.
> - *Yearly inspection:* 52 weeks is far longer than the 8-week growth time, so a crack could start and break the lug between checks.
>
> **Interval:** no more than $8 \div 2 = 4$ weeks, which is $60 \times 28 = 1{,}680$ lifts. Shorten it if the evidence suggests faster growth.
>
> **Today:** stop using the basket. The other three lugs share the same history, and they may now have carried extra load. Inspect them before any further lift, and preserve the broken pieces without grinding or scrubbing the fracture face. Four weeks is a maximum for checking a sound, approved lug. It is not permission to run a known crack.
