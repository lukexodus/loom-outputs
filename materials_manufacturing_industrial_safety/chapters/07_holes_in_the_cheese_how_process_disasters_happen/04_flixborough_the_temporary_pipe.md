## Flixborough: The Temporary Pipe

### Advance Organizer

In the Swiss cheese unit, each safeguard was a slice and each weakness a hole. A **latent condition** is a hole that sits unnoticed, and an **active failure** is the act or event that exposes it. This unit is about one common way new holes get made: **someone changes something, and nobody treats it as a change.**

You also met stress corrosion cracking: tensile stress, a susceptible metal and a particular chemical environment together grow cracks. That mechanism starts this story.

> [!question] Entry Prediction  
> A reactor is taken out of a chemical plant. Skilled workers join the gap with a smaller pipe that has two bends in it. It is meant to be temporary. They test it with gas at 9 bar. The safety valve opens at 11 bar. The plant then runs for two months without trouble.
>
> Which of these shows the pipe is safe: (A) skilled workmanship, (B) the pressure test, (C) two months of running, (D) none of them? Commit to one, with a reason.

> [!check]- Answer & Why  
> **D.** Good workmanship builds what was drawn, but it cannot show the drawing was right. The test reached 9 bar, while the safety valve allowed up to 11 bar. Two months of running covers only the conditions that happened to occur. Nothing had shown what the pipe would do between 9 and 11 bar.

---

### Intuition to Formalism

#### Concrete: what happened

The Nypro plant at Flixborough, England, warmed **cyclohexane** (a flammable liquid, somewhat like petrol) with air in six large vessels in series, at 8.6 barg and 155 °C. These vessels are the **reactors**. [thechemicalengineer](https://www.thechemicalengineer.com/features/flixborough-50-years-on-lessons-for-managers-and-engineers-today/)

- **barg** means bar above normal air pressure. $1 \text{ bar} = 0.1 \text{ N/mm}^2$.
- At 155 °C, cyclohexane is far above its normal boiling point (about 81 °C). Any large hole lets it burst into flammable vapor.
- Neighboring reactors were joined by wide pipe connections containing **bellows**: accordion-like metal sections that flex as hot equipment expands.

In March 1974, a crack about 2 m long was found in Reactor 5. It was later traced to stress corrosion cracking from nitrate-treated cooling water sprayed onto the vessel to dilute a leak. [thechemicalengineer](https://www.thechemicalengineer.com/features/flixborough-50-years-on-lessons-for-managers-and-engineers-today/)

Reactor 5 was removed, and Reactors 4 and 6 were joined directly. The original connections were 28 inches (700 mm) across. The substitute pipe was 500 mm (20 inches). The two openings sat at different heights, so the pipe needed a **dog-leg** (a sideways step made with two angled bends). It rested on scaffolding. [thechemicalengineer](https://www.thechemicalengineer.com/features/flixborough-50-years-on-lessons-for-managers-and-engineers-today/)

The design was drawn in chalk on the workshop floor. The works mechanical engineer had left, and an electrical engineer was temporarily coordinating the engineering department. [thechemicalengineer](https://www.thechemicalengineer.com/features/flixborough-50-years-on-lessons-for-managers-and-engineers-today/)

On 1 June, at 4:53 pm, the bypass failed completely and the vapor exploded. Twenty-eight workers died. [icheme](https://www.icheme.org/media/11817/hazards-26-poster-12-application-of-detonation-diagnostics-to-the-flixborough-explosion.pdf)[thechemicalengineer](https://www.thechemicalengineer.com/features/flixborough-50-years-on-lessons-for-managers-and-engineers-today/)

#### Representational: why the shape mattered

**Bypass geometry (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 330" role="img" width="100%">  
<title>Bypass geometry (svg_diagram): offset pressure pushes on a dog-leg pipe between two bellows</title>  
<rect x="0" y="0" width="640" height="330" fill="`#ffffff`" />  
<rect x="20" y="40" width="110" height="180" rx="14" fill="`#dfe6ee`" stroke="#333" />  
<rect x="265" y="130" width="110" height="160" rx="14" fill="none" stroke="#888" stroke-dasharray="6 5" />  
<rect x="510" y="115" width="110" height="180" rx="14" fill="`#dfe6ee`" stroke="#333" />  
<line x1="220" y1="125" x2="220" y2="310" stroke="`#8a6d3b`" stroke-width="4" />  
<line x1="420" y1="215" x2="420" y2="310" stroke="`#8a6d3b`" stroke-width="4" />  
<line x1="150" y1="310" x2="500" y2="310" stroke="#333" stroke-width="2" />  
<path d="M180,110 L270,110 L370,200 L460,200" fill="none" stroke="`#9aa5b1`" stroke-width="30" stroke-linejoin="miter" />  
<polyline points="130,95 140,88 148,132 156,88 164,132 172,88 180,110" fill="none" stroke="#333" stroke-width="2.5" />  
<polyline points="460,200 468,178 476,222 484,178 492,222 500,178 510,185" fill="none" stroke="#333" stroke-width="2.5" />  
<line x1="165" y1="70" x2="260" y2="70" stroke="`#c0392b`" stroke-width="5" marker-end="url(#ah)" />  
<line x1="485" y1="250" x2="390" y2="250" stroke="`#c0392b`" stroke-width="5" marker-end="url(#ah)" />  
<g font-family="sans-serif" font-size="14" fill="#111">  
<text x="75" y="130" text-anchor="middle">Reactor 4</text>  
<text x="565" y="240" text-anchor="middle">Reactor 6</text>  
<text x="320" y="275" text-anchor="middle">5 (removed)</text>  
<text x="213" y="55" text-anchor="middle">pressure push</text>  
<text x="438" y="272" text-anchor="middle">pressure push</text>  
<text x="155" y="155" text-anchor="middle">bellows</text>  
<text x="490" y="165" text-anchor="middle">bellows</text>  
<text x="355" y="130">20-inch dog-leg</text>  
<text x="180" y="300" text-anchor="middle">scaffold</text>  
</g>  
</svg>

A bellows flexes easily, so it cannot hold back the push of the pressure inside. That push lands on the pipe, and the pipe and its supports must resist it.

In a straight pipe, the two end pushes would lie on one line and simply squeeze it. In a dog-leg they are **offset**, so together they try to **twist** the pipe. A compressed bellows can also **squirm**, which means buckling sideways like a spring pushed too hard.

#### Worked Example 1: how big is the push?

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Convert the pressure | $8.6 \text{ bar} = 0.86 \text{ N/mm}^2$ | This puts pressure in load per area. |
| 2. Find the bellows opening area | $\frac{\pi}{4} \times 700^2 \approx 385{,}000 \text{ mm}^2$ | The flexible opening sets the area being pushed on. |
| 3. Multiply | $0.86 \times 385{,}000 \approx 331{,}000 \text{ N}$ | Force = load per area × area. |
| 4. Picture it | $331{,}000 \div 9.81 \approx 34{,}000 \text{ kg}$ | It is the weight of about **34 tonnes**. |

This is an estimate using the nominal diameter. A published figure for the load from this offset is 38 tonnes. No such calculation was made before startup. [thechemicalengineer](https://www.thechemicalengineer.com/features/flixborough-50-years-on-lessons-for-managers-and-engineers-today/)

> [!question] Faded Example  
> Repeat steps 1 to 4 at the safety valve setting of 11 bar. Then find what percentage of 11 bar the 9 bar test reached.

> [!check]- Answer & Why  
> $1.1 \times 385{,}000 \approx 424{,}000$ N, about **43 tonnes**. The test reached $9 \div 11 \approx 82\%$ of that pressure. A test should go beyond the highest pressure the system allows, and this one stopped short of it.

#### The untested gap

**Pressure ladder in barg (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 150" role="img" width="100%">  
<title>Pressure ladder (svg_diagram): the predicted failure pressure lies between the test pressure and the relief valve setting</title>  
<rect x="0" y="0" width="640" height="150" fill="`#ffffff`" />  
<rect x="120" y="60" width="160" height="30" fill="`#f5b7b1`" />  
<line x1="30" y1="75" x2="615" y2="75" stroke="#333" stroke-width="2" />  
<g stroke="#111" stroke-width="3">  
<line x1="88" y1="62" x2="88" y2="88" /><line x1="120" y1="62" x2="120" y2="88" /><line x1="228" y1="62" x2="228" y2="88" /><line x1="280" y1="62" x2="280" y2="88" /><line x1="544" y1="62" x2="544" y2="88" />  
</g>  
<g font-family="sans-serif" font-size="13" fill="#111" text-anchor="middle">  
<text x="80" y="45">8.6 running</text>  
<text x="228" y="45">10.3 predicted squirm</text>  
<text x="544" y="45">14.3 required water test</text>  
<text x="115" y="110">9 gas test</text>  
<text x="290" y="110">11 relief valve opens</text>  
<text x="200" y="138">shaded: reachable, never tested</text>  
</g>  
</svg>

The **relief valve** is a valve that opens to release pressure at a set value. Later calculations showed the bellows were likely to squirm at 10.3–10.4 barg, below the relief setting of 11.0 barg. The change had created a weak point that the existing safeguard could not protect. [thechemicalengineer](https://www.thechemicalengineer.com/features/flixborough-50-years-on-lessons-for-managers-and-engineers-today/)

The required test was a water test at 14.3 barg. Water barely compresses, so it stores little energy if something breaks. Compressed gas stores a great deal and releases it violently. [thechemicalengineer](https://www.thechemicalengineer.com/features/flixborough-50-years-on-lessons-for-managers-and-engineers-today/)

#### Abstract: the invariant rule

> **Any change that is not like-for-like is a new design. Review it as one, before startup, however long it will stay.**

**Like-for-like** means the replacement matches the original in every way that matters: material, size, rating, how it was made, and how it is used.

Three terms turn the rule into practice:

1. **Management of change**: a written procedure that catches every change that is not like-for-like (to hardware, materials, settings, procedures or staffing) and requires approval before it takes effect.
2. **Temporary modification**: a change meant to be removed later. It gets the full review, **plus** a removal date and a named person responsible.
3. **Competent independent review**: a check by someone who knows the specific ways this change could fail, did not design it, and is not the one pushing to restart.

```mermaid
flowchart TD
    A[Proposed change or job] --> B{Like-for-like in every way that matters?}
    B -- Yes --> C[Normal maintenance controls]
    B -- No or unsure --> D[Management of change]
    D --> E[List every job the original did]
    E --> F[List new ways to fail]
    F --> G[Competent independent review]
    G -- Rejected --> H[Redesign or stay shut]
    G -- Approved --> I[Install, test, record, brief shifts]
    I --> J{Temporary?}
    J -- Yes --> K[Set removal date and owner]
    J -- No --> L[Start up]
    K --> L
```

#### Worked Example 2: screening the bypass

| Question | Answer | Reasoning |
| --- | --- | --- |
| Like-for-like? | No | Size, shape and support all differ. |
| What must the connection do? | Contain hot liquid, allow expansion, withstand pressure pushes | A replacement must do **all** of these, not just carry flow. |
| New ways to fail? | Twisting, bellows squirm, overload at the angled welded joints, scaffold giving way | The offset and the flexible ends create loads that need calculating. |
| Review and proof before startup? | Mechanical engineer, bellows maker's advice, water test, removal date | The risk is mechanical, so the competence must be mechanical. |

The managers who decided on the bypass included qualified chemical engineers. Seniority and a degree are not enough: competence has to match the failure in question. [thechemicalengineer](https://www.thechemicalengineer.com/features/flixborough-50-years-on-lessons-for-managers-and-engineers-today/)

---

### First-Principles Mechanism & Misconceptions

#### Why changes are dangerous

An original design holds many decisions, and most are invisible in the finished hardware. A straight pipe does not announce that its straightness keeps the pushes lined up. When you change one feature, you can silently remove a protection you never knew was there.

#### Misconception: "It's only temporary, so a quick check will do"

> [!question] Predict  
> A manager says, "It's only there until Reactor 5 is repaired. A sketch is enough." Which physical quantity in Worked Example 1 depends on how long you **intend** to leave the pipe in place?

> [!check]- Refute & Repair  
> **None.** The force depends on pressure and area. The twist depends on the offset. The pipe carries these loads from the first minute, whatever its label says.
>
> Temporary work is often **riskier**: it is rushed, uses whatever parts are on hand and skips the drawings. Here, fabrication took about 30 hours.  
> [thechemicalengineer](https://www.thechemicalengineer.com/features/flixborough-50-years-on-lessons-for-managers-and-engineers-today/)  
> **Boundary:** a short service life can reduce damage that builds up over time, such as fatigue or corrosion. It does nothing to reduce the strength needed for the highest pressure. Only a review can decide what may safely be relaxed.
>
> **Repair:** temporary means the same review **plus** an end date.

#### Misconception: "The paperwork was signed, so it was checked"

A **permit to work** controls how a job is done safely, for example whether the line is isolated and who may work on it. Every box can be correctly ticked while a badly designed pipe is installed. A checklist helps only if it forces the right question and sends it to someone able to answer it.

#### What is established and what is uncertain

The official inquiry concluded that the modification destroyed the integrity of an otherwise sound plant. The exact **final trigger** is still debated, partly because the bypass had survived for two months:

- The inquiry favored failure of the bypass assembly in a single step.
- The UK safety regulator's summary notes that a fire on a nearby 8 inch pipe may have caused it. [hse](https://hse.gov.uk/comah/sragtech/caseflixboroug74.htm)
- Another proposal is that water mixed with the hot cyclohexane and boiled suddenly. Later laboratory tests showed this could raise pressure by almost 4 bar, but that does not prove it happened. [thechemicalengineer](https://www.thechemicalengineer.com/features/flixborough-50-years-on-lessons-for-managers-and-engineers-today/)

Keep **root cause** and **final trigger** separate. Uncertainty about the trigger does not make an unreviewed, weak bypass acceptable.

#### The holes lined up

| Safeguard (slice) | Hole | Type |
| --- | --- | --- |
| Qualified engineering leadership | Mechanical engineer's post not properly filled | Latent |
| Understand a failure before restarting | Cause of the crack unknown; other reactors not inspected | Latent |
| Design check | Chalk sketch, no load calculations | Latent |
| Pressure test | Gas, below the relief setting | Latent |
| Relief valve | Set above the bypass's predicted squirm pressure | Latent |

---

### Contrasting Cases

Changes rarely announce themselves. They look like maintenance, purchasing or ordinary operating decisions.

| Case | Looks like | Change? | Review needed |
| --- | --- | --- | --- |
| **Non-example:** a gasket (seal) replaced with the same material, size, rating and specification | Maintenance | No, like-for-like | Normal job controls |
| Bolts "upgraded" to a much higher-strength steel on wet, corrosive equipment | An improvement | **Yes** | Materials and corrosion engineer |
| Reactor temperature setpoint (target value) raised to increase output | Operating decision | **Yes**, although no hardware moves | Process and mechanical engineers |
| Clamped hose used around a faulty valve "for the weekend" | A quick fix | **Yes**, temporary | Mechanical review, removal date |
| Stirrers switched off to save power (done at Flixborough in 1973) | Economy | **Yes** | Process engineer: how will mixing and temperature behave? |

The bolt case is a trap: **stronger is not automatically tougher or safer.** Higher-strength steels are generally more susceptible to hydrogen embrittlement, so the "upgrade" can crack where the weaker bolt survived.

> [!question] Faded Example  
> Operators want to run at 165 °C instead of 155 °C. Screening question 1: it is not like-for-like. Question 2: the original setting held the reaction rate and vapor pressure within what the equipment and relief valve were designed for. **You complete:** (3) what new ways could it fail, and (4) who reviews it, and what must be shown before startup?

> [!check]- Answer & Why  
> **(3)** A faster heat-releasing reaction could run away. Vapor pressure rises, leaving less margin below the relief setting. More vapor would escape from any leak. Seals and metals may behave worse at the higher temperature.
>
> **(4)** A process engineer for the chemistry and relief capacity, and a mechanical or materials engineer for the equipment limits, both independent of the output target. Before startup, show that the new worst case stays within design limits and that the relief system can handle it. Update alarms and procedures, and brief every shift.

---

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Explain why pressure inside a dog-leg pipe with a bellows at each end creates a problem that a straight pipe would not.

> [!check]- Answer & Why  
> The bellows cannot resist the pressure's push, so it loads the pipe. In a dog-leg, the two end pushes are not on the same line, so they try to twist it. This loads the angled joints and supports and can make the bellows squirm. In a straight pipe, the pushes line up and produce no twist, although squeezing a pipe between bellows still needs proper support and review.

> [!question] 2. Discrimination  
> Which need management of change? (a) A pump seal replaced with the same maker's identical part. (b) A same-shaped seal in a different rubber because stock ran out. (c) A high-level alarm moved to a higher setting. (d) The only corrosion specialist leaves, and an operations supervisor takes over the duties.

> [!check]- Answer & Why  
> **b, c and d.** In (b), the shape matches but chemical and temperature resistance may not. In (c), operators now get less time to react. In (d), a needed competence has disappeared even though no hardware changed. **(a)** is like-for-like.

> [!question] 3. Novel transfer  
> A cast metal valve body on a hot solvent line cracks. A spare is three weeks away. The team proposes a 3D-printed copy with the same shape and the same alloy name. "It's identical and temporary." Name the flaw in this argument and the review needed.

> [!check]- Answer & Why  
> The **manufacturing process changed**, so it is not like-for-like. A printed part can be weaker in one build direction, contain lack-of-fusion flaws (unbonded spots between layers), have a rougher surface and lock in stress.
>
> It needs a temporary modification through management of change. A competent independent materials or mechanical engineer should check material data for this build and post-processing, the chemical environment, and the worst pressure and temperature. Require suitable non-destructive testing and a pressure test, then set a removal date. Also find out why the cast body cracked, or the copy may meet the same fate.

> [!question] 4. Spiral link  
> Why was spraying cooling water on Reactor 5 a change in disguise? Name the three ingredients of the resulting crack mechanism. Was the missing review of this practice a latent condition or an active failure?

> [!check]- Answer & Why  
> It introduced a **new chemical environment** onto a vessel that had not been assessed for it, while looking like a sensible response to a leak. The ingredients were **tensile stress** (from internal pressure and possibly locked-in stress), a **susceptible metal** (the mild steel shell) and a **specific environment** (nitrates).
>
> The unreviewed practice was a **latent condition**: its harm built up quietly and showed itself later. The act of spraying can be described as active, but the hole that mattered was that nobody was required to ask what the water might do.

---

### Retention Anchors

**Primitives**

- **Like-for-like:** the same in every way that matters, not merely the same shape.
- **Management of change:** catch it, review it, approve it, then start.
- **Temporary modification:** full review plus an end date and an owner.
- **Competent independent review:** the right knowledge, from someone not pushing the change.

**Causal edges**

- Change → an original protection silently removed → new failure path.
- Offset pipe + flexible ends + pressure → twisting and bellows squirm.
- Test below the allowed pressure → an untested gap.
- New chemical environment + stress + susceptible metal → cracking.

**Refuted**

- "Temporary needs less review." The loads are the same from the first minute.
- "It has run fine, so it is safe." That covers only the conditions already seen.
- "A stronger part is an automatic upgrade." Toughness and cracking resistance may get worse.
- "Signed paperwork means checked." Only if someone competent answered the right question.

**Startup reflex:** *What changed? What did the original protect against? Who is qualified to check it? What proves it before we start?*

**Next:** Texas City.
