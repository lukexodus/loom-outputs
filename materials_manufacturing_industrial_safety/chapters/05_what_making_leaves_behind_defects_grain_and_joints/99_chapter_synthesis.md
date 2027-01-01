## Chapter 5 Synthesis: What Making Leaves Behind: Defects, Grain and Joints

The chapter's main idea is that **a part keeps a history of how it was made**. A drawing shows its shape and alloy, but may not show the voids, grain direction, surface marks, altered zones or locked-in stress that affect when it fails.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    subgraph MAKE["How the part was made"]
        C["Casting: thick or unfed region"]
        F["Forging and machining"]
        P["Metal 3D printing"]
        W["Fusion welding"]
    end

    C --> V["Shrinkage porosity"]
    P --> L["Lack-of-fusion flat gaps"]
    P --> R["Rough or grooved surface"]
    F --> R
    F --> G["Grain flow followed, crossed or exposed"]
    W --> T["Toe shape and weld flaws"]
    W --> Z["HAZ: changed structure"]
    W --> S["Locked-in tension"]

    V --> K["Stress raiser or easy crack path"]
    L --> K
    R --> K
    G --> K
    T --> K

    K --> CR["Crack starts and grows"]
    S --> CR
    LOAD["Load size, direction and repeats"] --> CR

    Z --> M["Local strength and toughness"]
    M --> AC["Critical crack size a_c"]
    LOAD --> AC
    S --> AC

    CR --> Q{"Reliably found well before a_c?"}
    AC --> Q
    NDT["NDT: a_det for this flaw, place and surface"] --> Q

    FIX["Better feeding, finishing, peening, HIP"] -. "each removes only some weaknesses" .-> K
```

### Side-by-Side Discrimination Table

| Confusable pair | A | B | Failure if you mix them up |
| --- | --- | --- | --- |
| **Shrinkage porosity** vs **lack-of-fusion flaw** | A: liquid supply was cut off during freezing. Fix the feed path or geometry. | B: material was incompletely melted and joined during printing. Fix the process settings or scan plan. | Applying a casting fix to a printing problem, or missing the direction in which a flat gap is most harmful |
| **Riser** vs **HIP** | Riser: *prevents* voids in the part by supplying liquid during freezing | HIP: *closes* sealed voids afterwards using heat and gas pressure | Expecting a riser to feed through a frozen path, or HIP to close a surface-open flaw |
| **Grain flow** vs **HAZ** | Grain flow: directional streaks from squeezing solid metal | HAZ: unmelted metal changed by welding heat | Assuming a good forging keeps its original properties after welding |
| **Compressive** vs **tensile** residual stress | Compression at the surface, as from peening or rolling, usually delays fatigue cracks | Tension, as often left beside welds, raises the peak pull | Counting only the applied load |
| **Strong** vs **tough** | Strength: resistance to yielding or breaking under stress | Toughness: resistance to fracture, including from a crack | Accepting a hard, brittle HAZ or printed part because its strength is high |
| **$a_{det}$** vs **$a_c$** | $a_{det}$: smallest flaw *reliably found* by a given inspection | $a_c$: estimated flaw size at which fracture occurs | Treating "nothing found" as "nothing there" |
| **Finer detection** vs **more frequent inspection** | Finer detection: catches cracks earlier and leaves more growth time | Shorter interval: gives more chances to catch a growing crack | Repeating a method that cannot reliably find the crack before it is critical |

### Interleaved Practice Set

> [!question] Problem 1: The handsome bracket  
> A cast aluminum bracket has a solid 60 mm cube-shaped boss joined to a wide 10 mm web. The only riser sits at the far end of the web. The castings look perfect, but fatigue cracks start in the boss. A colleague says, "Just double the riser."
>
> Will that work? What would you change, and how would you check the result?

> [!check]- Answer & Why  
> **Probably not.**
>
> - Rough modulus of the boss: $60/6 = 10$ mm. Rough modulus of the wide web: $10/2 = 5$ mm.
> - Freezing time rises roughly with modulus squared, so the boss could take about **four times** as long to freeze. This ignores heat flow between the two sections.
> - The web is likely to freeze first and cut the path from riser to boss. A bigger riser at the same place does not reopen that path.
>
> **Change:** feed the boss directly, core out or thin the boss if the design allows, or use a chill to control the freezing order.
>
> **Check:** use radiography, CT or a suitable ultrasonic method, and section some trial castings. A good surface says little about the interior. HIP may help with sealed pores, but the feeding problem should still be addressed.

> [!question] Problem 2: One small tab  
> A forged steel lever has good grain flow and a rolled fillet, and has served well for years. A technician welds a small sensor tab onto the fillet. "The tab carries no load, so nothing important changed."
>
> What is wrong with this reasoning?

> [!check]- Answer & Why  
> The tab may carry little load, but **the lever under it still does**.
>
> - Welding heat can relax or reverse the helpful compression from rolling.
> - It creates a HAZ that may be softer, or harder and more brittle, depending on the steel.
> - Shrinkage can leave tension behind.
> - The new weld toe crowds stress and may contain small flaws.
>
> The forging's earlier service record no longer describes this part. Ask for an engineering review before it returns to service. A better design might clamp the sensor or move it to a low-stress area, while checking that the clamp or new location brings no serious risk of its own.

> [!question] Problem 3: "It has been HIPed"  
> A printed titanium bracket was HIPed. Its skin is still rough, and the main repeated load pulls across the build layers. The supplier offers strength results from smooth, machined test bars pulled along the layers.
>
> Is this enough evidence?

> [!check]- Answer & Why  
> **No.** The evidence does not represent the part.
>
| Gap | Why it matters |
| --- | --- |
| Test direction | Flat gaps between layers are most harmful when pulled across |
| Surface | HIP does not smooth skin or close surface-open flaws |
| Loading | A one-time strength test does not show fatigue life |
| Property | Strength alone does not show ductility or toughness |
>
> Ask for fatigue results in the relevant direction, with the same process, heat treatment and surface condition. Also ask what the inspection can reliably find in this geometry. Machining may help, but it adds cost per part and may not reach every surface.

> [!question] Problem 4: The comfortable margin  
> At a welded toe, $K_c = 60$ MPa√m and the peak applied stress is 150 MPa. The locked-in tension may be as high as 150 MPa. The inspection reliably finds 4 mm cracks on this surface. A report says $a_c \approx 51$ mm, so the size margin is about 13.
>
> 1. Check that claim using a simple screening estimate that adds the two stresses.
> 2. A separate, trusted growth analysis gives 40,000 cycles from 4 mm to the critical size. At 200 cycles per day, what is the longest interval under the $N/2$ rule?

> [!check]- Answer & Why  
> **1. The report left out the locked-in stress.**
>
> Applied stress only:
>
> $$
> a_c = \frac{1}{\pi}\left(\frac{60}{150}\right)^2 = 0.051\ \text{m} \approx 51\ \text{mm}
> $$
>
> With 300 MPa total:
>
> $$
> a_c = \frac{1}{\pi}\left(\frac{60}{300}\right)^2 = 0.0127\ \text{m} \approx 12.7\ \text{mm}
> $$
>
> The size ratio is $12.7/4 \approx 3.2$, not 13. Doubling the stress cuts $a_c$ to one quarter. This remains a rough estimate, since it ignores crack shape and other details.
>
> **2.** $N/2 = 20{,}000$ cycles, and $20{,}000/200 = 100$ days. So inspect **at least every 100 days**, provided the growth data match the real loading and material zone.

### Novel Transfer Challenge

> [!question] The repaired lifting lug  
> A lifting lug has broken off a heat-treated cast aluminum pump housing. The workshop proposes to 3D print a new aluminum lug, HIP it and weld it on. The lug is used for overhead lifts only a few times a year, but the pump vibrates all day. The workshop says, "If dye penetrant testing passes, we can lift with it."
>
> Would you accept this? Work through the casting, the printed lug, the joint, the loading and the inspection.

> [!check]- Answer & Why  
> **Do not lift with it on that evidence.** A dropped pump can kill, so a qualified engineer needs to approve the repair or replacement.
>
> 1. **Find out why it broke.** Overload, porosity, a sharp corner and fatigue need different fixes. Examine the broken surfaces before they are ground away.
> 2. **Casting:** there may be porosity below the break, which can weaken the base and disturb the new weld.
> 3. **Printed lug:** check its properties in the direction of the lift. HIP does not close surface-open flaws or smooth the skin. Printed material may also behave differently when welded.
> 4. **Joint:** welding can soften heat-treated aluminum in the HAZ, leave tension and create a toe where cracks start. The weakest region may be *beside* a sound-looking weld.
> 5. **Loading:** few lifts does not mean few stress cycles. All-day vibration can grow a fatigue crack between lifts, which then matters during a lift.
> 6. **Inspection:** dye penetrant finds **surface-breaking** flaws only. It cannot show buried porosity or unfused regions, or prove strength. Add a suitable volume method, with a known $a_{det}$ for these materials and this shape.
>
> **Evidence to ask for:** an approved weld procedure for this exact material pair, tests on representative joints, inspection before and after welding, a proof load set by the engineer, and a follow-up inspection schedule. A proof load is also evidence with limits, especially for later fatigue.
>
> **Safer options to compare:** a replacement housing from the maker, or an approved lifting method that does not rely on the repaired lug, such as rated slings at lifting points the maker specifies.
