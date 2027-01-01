## Finding Flaws Before They Find You

### Advance Organizer

**Where you are:** This unit closes Chapter 5, on what making leaves behind. You have seen how manufacturing can plant flaws. Now you ask whether anyone can find them in time.

**What you bring:**

- **The critical crack:** a crack grows out of control when it reaches a *critical size*, set by the stress and the material's fracture toughness.
- **Castings:** metal shrinks as it freezes, which can leave hidden pores.
- **Printed parts:** poorly melted spots can leave flat gaps between layers.
- **Welds:** the edge of the weld bead (the *toe*) and the heated metal beside it are common places for cracks to start.

**The problem solved:** Someone says, "We will inspect it." You will be able to judge whether that inspection can find the dangerous flaw, and say what it would miss.

> [!question] Entry Prediction  
> A technician coats a steel hook with a bright dye that soaks into cracks, wipes the surface clean, then applies a white powder that draws trapped dye back out. No marks appear. Which statement would you sign?
>
> A. The hook has no cracks.  
> B. The hook has no cracks large enough to matter.  
> C. No crack open to the surface was found, and large ones of that kind are unlikely where the test was done properly.

> [!check]- Answer & Why  
> **C.** The dye can only enter a crack that opens onto the surface, so the test says nothing about buried flaws. It also misses some very small or tightly closed cracks. **A** claims far more than the test can show. **B** might be true, but you cannot know until you compare the smallest findable crack with the critical crack for this hook.

---

### Concrete-to-Abstract Model

#### A disk that passed

In 1989 a DC-10 airliner (United Flight 232) lost the large spinning fan disk in its tail engine. A fatigue crack had grown from a flaw in the metal at the surface of the central hole. The flaw was a "hard alpha" spot, a small brittle patch in the titanium. [faa](https://www.faa.gov/lessons_learned/transport_airplane/accidents/N1819U)[library.unt.edu](https://webarchive.library.unt.edu/eot2008/20090118102717/http:/ntsb.gov/Recs/letters/1990/A90_88_91.pdf)

The disk had been checked with a glowing version of the dye test only 760 load cycles earlier (roughly, 760 flights). The crack was then already about 13 mm long, and a properly performed inspection should have found it. [faa](https://www.faa.gov/lessons_learned/transport_airplane/accidents/N1819U)

So a suitable method, applied to a findable crack, still did not catch it. An inspection is a physical measurement carried out by people following a procedure, and it can fail.

#### Three ideas

**1. Non-destructive testing (NDT)** means examining a part for flaws without cutting or breaking it.

**2. Detection limit** ($a_{det}$) is the smallest flaw that a particular inspection finds *reliably*. It is not a sharp line: the chance of finding a flaw rises as the flaw gets bigger. Engineers might quote the size found at least 9 times in 10. The value depends on the method, material, surface, location, procedure and inspector.

**3. Margin between detectable and critical flaw** is the room between $a_{det}$ and the critical size $a_c$. A quick measure is the ratio $a_c / a_{det}$. A ratio of 1 or less means the part can break before the crack is reliably findable.

#### What each method senses, and what it misses

| Method | How it works | Good at | Misses |
| --- | --- | --- | --- |
| **Visual** | Eye, magnifier or camera | Large cracks, dents, corrosion | Fine tight cracks; anything under the surface or paint |
| **Dye penetrant** | Liquid seeps into openings and is drawn back out | Surface-open cracks in non-porous parts | Buried flaws; cracks closed or plugged by dirt, oil or smeared metal |
| **Magnetic particle** | Part is magnetized; iron powder gathers where the field leaks | Surface and just-below-surface cracks in magnetic steels | Aluminium, titanium, many stainless steels; deep flaws; cracks running along the magnetic field |
| **Eddy current** | A changing magnetic field drives small swirling electric currents; flaws disturb them | Fine surface cracks in metals, including around holes | Deep flaws; non-conductors such as most plastics; cracks lying along the current flow |
| **Ultrasonic** | A very high-pitched sound pulse is sent in; echoes are timed | Buried flaws and their depth, thick parts | Flaws edge-on to the beam; flaws just under the entry surface; signals confused by rough surfaces or coarse grains |
| **Radiography** | X-rays pass through onto a detector; gaps let more through | Pores and voids, as in castings | Thin, tight, flat flaws lying across the beam |

#### Direction matters

A flat flaw is like a sheet of paper: large from the front, almost nothing from the edge. Sound and X-rays prefer opposite views of it.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 330" role="img" aria-label="A flat flaw seen by ultrasound and X-rays from above (svg_diagram)">  
<rect x="0" y="0" width="640" height="330" fill="`#ffffff`" />  
<text x="320" y="22" text-anchor="middle" font-family="sans-serif" font-size="15" fill="`#111111`">Beam direction versus flaw direction (svg_diagram)</text>  
<text x="160" y="48" text-anchor="middle" font-family="sans-serif" font-size="13" fill="`#111111`">Flaw lying flat</text>  
<text x="480" y="48" text-anchor="middle" font-family="sans-serif" font-size="13" fill="`#111111`">Flaw standing upright</text>  
<rect x="40" y="90" width="240" height="130" fill="`#e5e7eb`" stroke="`#374151`" />  
<rect x="360" y="90" width="240" height="130" fill="`#e5e7eb`" stroke="`#374151`" />  
<ellipse cx="135" cy="155" rx="48" ry="5" fill="`#111111`" />  
<ellipse cx="450" cy="155" rx="6" ry="40" fill="`#111111`" />  
<line x1="110" y1="66" x2="110" y2="147" stroke="`#1d4ed8`" stroke-width="3" />  
<polygon points="104,139 116,139 110,150" fill="`#1d4ed8`" />  
<line x1="126" y1="147" x2="126" y2="70" stroke="`#1d4ed8`" stroke-width="3" stroke-dasharray="6 4" />  
<polygon points="120,78 132,78 126,66" fill="`#1d4ed8`" />  
<line x1="160" y1="66" x2="160" y2="234" stroke="`#c2410c`" stroke-width="3" />  
<polygon points="154,226 166,226 160,238" fill="`#c2410c`" />  
<line x1="446" y1="66" x2="446" y2="112" stroke="`#1d4ed8`" stroke-width="3" />  
<polygon points="440,104 452,104 446,115" fill="`#1d4ed8`" />  
<line x1="454" y1="66" x2="454" y2="234" stroke="`#c2410c`" stroke-width="3" />  
<polygon points="448,226 460,226 454,238" fill="`#c2410c`" />  
<line x1="40" y1="242" x2="280" y2="242" stroke="`#374151`" stroke-width="5" />  
<line x1="360" y1="242" x2="600" y2="242" stroke="`#374151`" stroke-width="5" />  
<line x1="448" y1="242" x2="460" y2="242" stroke="`#111111`" stroke-width="9" />  
<text x="160" y="266" text-anchor="middle" font-family="sans-serif" font-size="12" fill="`#1d4ed8`">Sound: strong echo, seen</text>  
<text x="160" y="284" text-anchor="middle" font-family="sans-serif" font-size="12" fill="`#c2410c`">X-ray: hardly any shadow, missed</text>  
<text x="480" y="266" text-anchor="middle" font-family="sans-serif" font-size="12" fill="`#1d4ed8`">Sound: little echo, likely missed</text>  
<text x="480" y="284" text-anchor="middle" font-family="sans-serif" font-size="12" fill="`#c2410c`">X-ray: may show as a line</text>  
<text x="320" y="315" text-anchor="middle" font-family="sans-serif" font-size="11" fill="`#374151`">Solid blue: sound pulse. Dashed blue: echo. Orange: X-ray. Bottom bar: X-ray detector.</text>  
</svg>

#### The invariant

```mermaid
flowchart TD
    A["Name the flaw: type, place, direction"] --> B{"Can this method see it?"}
    B -- "No" --> C["Blind spot: change or add a method"]
    B -- "Yes" --> D["Assume a flaw of size a_det is present"]
    D --> E{"Is a_det well below a_c?"}
    E -- "No" --> F["Lower stress, raise toughness, or use a finer method"]
    E -- "Yes" --> G["Find N: cycles to grow from a_det to a_c"]
    G --> H{"Is inspection interval at most N / 2?"}
    H -- "No" --> I["Inspect more often, or use a finer method"]
    H -- "Yes" --> J["Plan is workable: record its blind spots"]
```

**Invariant:** *Never assume the flaw size is zero. Assume a flaw just at the detection limit is already there, then ask whether you get at least two chances to find it before it turns critical.*

"Well below" has no single universal ratio. The size ratio is a first check, and the growth time $N$ is the decisive one.

---

### Worked → Faded Practice + Misconception Repair

#### The tool from earlier

For a crack of size $a$ under stress $\sigma$, the crack-driving value is $K = \sigma\sqrt{\pi a}$. Fracture occurs when $K$ reaches the toughness $K_c$, so:

$$
a_c = \frac{1}{\pi}\left(\frac{K_c}{\sigma}\right)^2
$$

Here $a$ is the **depth** of a surface crack, or **half the width** of a buried one. We leave out the correction factor for crack shape and position. For a surface crack, including it usually makes $a_c$ somewhat smaller.

#### Worked example: a rotating axle

*All inspection and growth figures below are invented for practice.*

**Given:** Peak stress at the shoulder is $\sigma = 200$ MPa and $K_c = 50$ MPa√m. The axle is to be inspected every 80,000 cycles. The worry is a surface fatigue crack at the shoulder.

**Step 1: Find the critical depth**, because every inspection is judged against it.

$$
a_c = \frac{1}{\pi}\left(\frac{50}{200}\right)^2 = \frac{0.0625}{3.14} = 0.0199 \text{ m} \approx 20 \text{ mm}
$$

**Step 2: Check that each method can see the flaw.** The crack is at the surface of magnetic steel, so both visual and magnetic particle testing can in principle see it.

**Step 3: Compare sizes and growth time.** Test data give the cycles needed to reach 20 mm.

|  | Visual | Magnetic particle |
| --- | --- | --- |
| Reliable detection depth $a_{det}$ | 10 mm | 2 mm |
| Margin $a_c / a_{det}$ | about 2 | about 10 |
| Cycles $N$ from $a_{det}$ to $a_c$ | 60,000 | 400,000 |
| Longest interval, $N/2$ | 30,000 | 200,000 |
| 80,000-cycle plan | **Fails** | **Passes** |

**Why visual fails despite a ratio of 2:** a crack just under 10 mm could escape one inspection and break the axle 60,000 cycles later, before the next one. Cracks usually grow slowly while small and quickly when large, so a finer method buys much more time.

**Step 4: State the blind spots.** Magnetic particle testing can miss buried flaws and cracks running along the magnetic field, so magnetize in two directions. It also tends to show the crack's *length on the surface*, while the formula needs *depth*. The procedure must justify the link between them.

#### Faded step: the "upgrade"

> [!question] Your turn  
> A designer switches to a stronger steel and makes the axle thinner. Now $\sigma = 400$ MPa and $K_c = 30$ MPa√m. Magnetic particle testing still has $a_{det} = 2$ mm.
>
> 1. Compute $a_c$.
> 2. Compute the margin.
> 3. Would inspecting every 1,000 cycles rescue the plan? Name two changes that could help.

> [!check]- Answer & Why
>
> 1. $a_c = \frac{1}{\pi}\left(\frac{30}{400}\right)^2 = \frac{0.005625}{3.14} = 0.0018$ m $= 1.8$ mm.
> 2. $1.8 / 2 = 0.9$, which is below 1.
> 3. **No.** The axle reaches its critical crack before the crack is reliably findable, so inspecting more often does not create a dependable chance to catch it. Options include lowering the stress (a thicker section), choosing a tougher steel, or proving that a finer method reliably finds cracks far below 1.8 mm. A finer method would still need growth data to set the interval.
>
> **Why it collapsed:** doubling the stress divides $a_c$ by 4, and the lower toughness multiplies it by $(30/50)^2 = 0.36$. A **stronger** steel is not automatically a **tougher** one, and using its extra strength can push the critical crack out of sight.

#### Misconception repair: "It passed, so it has no flaws"

A pass means **no flaw was reported by this method, in the areas examined, under this procedure**. It leaves four possibilities open:

| What may remain | Why |
| --- | --- |
| Flaws smaller than $a_{det}$ | Below reliable reach |
| Flaws of the wrong type, place or direction | Blind spots |
| A findable flaw that was missed | "9 times in 10" still means 1 miss in 10 |
| Cracks that start or grow afterwards | A pass describes only the day of the test |

Two looks help. If two looks were fully independent, each with a 1-in-10 chance of missing, both would miss with chance $\frac{1}{10} \times \frac{1}{10} = \frac{1}{100}$. Real looks often share a weakness. A blind spot repeated twice is still a blind spot.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A part's material and inspection method stay the same, but its working stress rises. Explain why the inspection may no longer protect it, even though $a_{det}$ has not changed.

> [!check]- Answer & Why  
> Higher stress shrinks the critical size, with $a_c$ proportional to $1/\sigma^2$. The margin between $a_{det}$ and $a_c$ narrows. Cracks also tend to grow faster at higher stress ranges, so $N$ falls and the old interval may no longer give two looks. How good an inspection is depends on the part and load it is protecting.

> [!question] 2. New case: a printed titanium bracket  
> The bracket is built in horizontal layers. Repeated loading pulls **across** the layers ($\sigma = 300$ MPa, $K_c = 40$ MPa√m). The worry is buried, flat, poorly fused gaps between layers.
>
> - **Plan A:** dye penetrant, plus X-rays shot straight down through the layers.
> - **Plan B:** machine the top surface smooth, then use ultrasound from the top every 30,000 cycles. It reliably finds flat flaws 2 mm across. Growth from 2 mm across to critical takes 90,000 cycles.
>
> Judge both plans, and name what the better one still misses.

> [!check]- Answer & Why  
> **Critical size:** $a_c = \frac{1}{\pi}\left(\frac{40}{300}\right)^2 \approx 0.0057$ m $= 5.7$ mm. The flaw is buried, so this is a half-width, and the critical full width is about **11 mm**.
>
> **Plan A fails.** Dye cannot enter a buried gap. The X-rays cross the thin dimension of each flat gap, so there is almost no shadow. A clean result would say very little about the flaw you care about, however large it is.
>
> **Plan B is workable.** The sound meets the flaws face-on. The margin is $11 / 2 \approx 5.7$ (comparing full widths). The longest interval is $90{,}000 / 2 = 45{,}000$ cycles, and 30,000 is within it.
>
> **Still missed:** flaws just under the machined surface, upright cracks edge-on to the beam, flaws smaller than about 2 mm, and regions that the shape of the bracket keeps the sound from reaching. Surface cracks on unmachined faces need their own method, such as dye penetrant after suitable surface preparation. Magnetic particle testing is no use because titanium is not magnetic enough.

---

### Retention Anchors

**Core primitives**

- **NDT:** looking for flaws without destroying the part.
- **Detection limit $a_{det}$:** the smallest flaw *reliably* found by a specific inspection.
- **Margin:** the room between $a_{det}$ and $a_c$, checked as a size ratio and as growth cycles.

**Causal edges**

- Higher stress or lower toughness → smaller $a_c$ → less margin.
- Finer detection → earlier finding → more cycles available → longer allowable interval.
- Flaw direction and depth → which beam or field can see it.
- Margin of 1 or less → more frequent inspection does not give dependable protection.

**Boundary conditions**

- $a_{det}$ applies only to the flaw types, places, materials and surfaces for which it was proven.
- The $N/2$ rule needs believable crack-growth data for the real loading.
- $a_c = \frac{1}{\pi}(K_c/\sigma)^2$ is a simplified estimate that omits crack shape and locked-in stress from making the part.
- **A pass is evidence with limits, never proof of a flawless part.**
