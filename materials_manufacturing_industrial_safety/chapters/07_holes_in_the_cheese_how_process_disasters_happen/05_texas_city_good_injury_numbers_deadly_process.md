## Texas City: Good Injury Numbers, Deadly Process

### Advance Organizer

You have seen how several safeguards can fail together at Bhopal, and how hidden weaknesses and on-the-spot errors lined up on Piper Alpha. This unit asks what evidence would tell you that such weaknesses are building up.

Three ideas do the work:

- **Personal safety versus process safety:** two different kinds of danger.
- **Lagging injury metrics:** what injury statistics can and cannot tell you.
- **Facility siting:** where people are put relative to a hazard.

**Quick refresher.** In the Swiss cheese model, each safeguard (barrier) has holes. An **active failure** is an error or fault whose effect is immediate. A **latent condition** is a weakness that sits unnoticed or tolerated beforehand, such as the missing valve on Piper Alpha that the night shift did not know about.

> [!question] Entry Prediction  
> A refinery reports its lowest worker injury rate ever, about one third of the industry average. What does this tell you about its chance of a major explosion this year?
>
> A. Much lower than average  
> B. About one third of average  
> C. Very little, either way
>
> Commit to an answer and a one-sentence reason.

> [!check]- Answer & Why  
> **C.** The injury rate mostly counts events such as falls, cuts and strains. A major explosion depends on whether large amounts of hazardous material stay contained, and on the safeguards that keep them so. An injury count does not inspect those safeguards. Choosing A or B assumes that one kind of safety stands in for the other.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: 23 March 2005

At BP's refinery in Texas City, workers were restarting a unit that processes gasoline ingredients. Part of it was a **splitter tower**, a tall column that separates liquids by boiling point. This one was about 170 ft (52 m) tall.

1. Liquid fuel was pumped in for more than three hours while almost none was let out.
2. The level instrument could only measure the bottom 9 ft or so of the tower. It showed a modest, slowly falling level while the tower filled far above it. A separate high-level alarm failed to sound.
3. Liquid reached the overhead piping, pressure rose, and the **pressure relief valves** (valves that open to protect equipment from excess pressure) opened.
4. The discharge went to a **blowdown drum**, a catch tank with a pipe open to the sky. It was not connected to a **flare**, a system that burns released vapor safely.
5. The drum overfilled and flammable liquid erupted from the top of the stack. It formed a vapor cloud, which was most likely ignited by an idling diesel pickup.

Fifteen people died and about 180 were injured. All of the dead were in or near portable office trailers. These people were supporting maintenance work on a neighboring unit, had no part in the restart, and had not been warned that it was under way.

**Texas City layout (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 300" width="100%" role="img" aria-label="Schematic of the splitter tower, blowdown drum with open stack, vapor cloud, idling pickup and occupied trailer 121 feet from the drum">  
<rect x="0" y="0" width="640" height="300" fill="`#ffffff`" />  
<line x1="10" y1="240" x2="630" y2="240" stroke="`#333333`" stroke-width="2" />  
<ellipse cx="300" cy="208" rx="140" ry="32" fill="`#f4a261`" opacity="0.35" />  
<ellipse cx="235" cy="175" rx="60" ry="30" fill="`#f4a261`" opacity="0.35" />  
<rect x="45" y="45" width="32" height="195" fill="`#cbd5e1`" stroke="`#333333`" />  
<path d="M61 45 L61 32 L130 32 L130 205 L170 205" fill="none" stroke="`#333333`" stroke-width="4" />  
<rect x="170" y="185" width="70" height="55" fill="`#94a3b8`" stroke="`#333333`" />  
<rect x="198" y="70" width="14" height="115" fill="`#94a3b8`" stroke="`#333333`" />  
<path d="M205 70 Q215 35 245 75 M205 70 Q190 40 172 80" fill="none" stroke="`#d97706`" stroke-width="3" />  
<rect x="290" y="222" width="44" height="14" fill="`#475569`" />  
<circle cx="299" cy="238" r="5" fill="`#111111`" />  
<circle cx="325" cy="238" r="5" fill="`#111111`" />  
<rect x="400" y="202" width="130" height="38" fill="`#fecaca`" stroke="`#b91c1c`" stroke-width="2" />  
<g font-family="sans-serif" font-size="13" fill="`#111111`">  
<text x="12" y="20">Splitter tower (overfilled)</text>  
<text x="220" y="55">Open vent stack</text>  
<text x="140" y="256">Blowdown drum</text>  
<text x="290" y="160">Flammable vapor cloud</text>  
<text x="274" y="256">Idling pickup</text>  
<text x="412" y="194">Occupied trailer</text>  
</g>  
<path d="M205 272 L400 272 M205 264 L205 280 M400 264 L400 280" stroke="`#b91c1c`" stroke-width="2" fill="none" />  
<text x="302" y="292" font-family="sans-serif" font-size="13" fill="`#b91c1c`" text-anchor="middle">121 ft (37 m)</text>  
</svg>

*Schematic, not to scale. The trailer where most of the deaths occurred was about 121 ft from the drum.*

#### The twist

In 2004, the year before, this site had recorded its **lowest injury rate ever**, nearly one third of the average for oil refineries. The US Chemical Safety Board (CSB), which investigated, concluded that relying on this figure gave a false picture of how safely the hazardous process was being run.

#### Representational: two questions, two kinds of evidence

|  | **Personal safety** | **Process safety** |
| --- | --- | --- |
| Question | Are individuals getting hurt doing their tasks? | Are hazardous materials and energy staying contained? |
| Typical events | Slips, falls, cuts, lifting strains | Fires, explosions, toxic releases |
| How often | Relatively frequent | Rare |
| Who can be harmed | Usually one or a few people | Many, including bystanders |
| Useful evidence | Injury records, how tasks are done | Condition of instruments, alarms, relief and disposal systems; past releases; unrepaired faults |

```mermaid
flowchart TD
    A["Task hazards: trips, ladders, lifting"] --> B["Frequent small injuries"]
    B --> C["Injury rate"]
    D["Large stock of flammable or toxic material"] --> E{"Do the safeguards hold?"}
    E -->|Yes| F["No release"]
    E -->|No| G["Major release"]
    H["Facility siting: where people are placed"] --> I["Number of people in reach"]
    G --> J["Scale of harm"]
    I --> J
    C -. "does not test" .-> E
```

#### Abstract: the rules

> **Evidence rule.** Evidence speaks to the risk whose causes it actually observes. A low injury count is not evidence that hazardous material is well contained.

> **Siting rule.** For every place where people gather, ask what could release nearby, whether it could reach them, whether their shelter would protect them, and whether they need to be there at all.

---

### First-Principles Mechanism & Misconceptions

#### What an injury rate measures

A **recordable injury** is a work injury serious enough (more than simple first aid) that rules require it to be logged. A common US rate is:

$$
\text{injury rate} = \frac{\text{recordable cases} \times 200{,}000}{\text{hours worked}}
$$

The 200,000 hours represent 100 full-time workers for one year. This is a **lagging metric**: it counts harm after the harm has happened.

It has two blind spots for catastrophe:

- **It counts cases, not potential.** A large release that happens to injure nobody adds nothing to the rate, even though the next one could kill. A death and a cut needing stitches each count as one case.
- **Rare events leave long quiet stretches.** Suppose a plant had a 1 in 50 chance of a disaster each year (an invented figure). Then 49 years in 50 would, on average, pass without one. A quiet year looks almost the same whether the risk is acceptable or far too high.

#### Refuting the misconception

**Predict:** "Our injury rate is excellent, so our safety system works, so a disaster is unlikely."

**Refute:** Texas City had its best-ever rate shortly before 15 people died. Its catastrophe involved an instrument with too narrow a range, an alarm that did not sound, and a disposal system open to the air. Better handrails and fewer twisted ankles change none of these. Earlier chances to replace the open drum with a flare had not been taken.

**Repair:** Treat the injury rate as useful evidence about **task injuries**. For catastrophe, ask separately about the equipment and safeguards that hold the hazard.

**Boundary:** This does not make injury rates worthless or personal safety minor. A fall can kill. A low rate also does not show that process safety is *bad*. It simply does not settle the question.

#### Why siting changes the outcome

Harm needs a hazard to reach a person. The failures at the tower created the release. The location and weak construction of the trailers determined much of who was harmed by it. **Facility siting** is the deliberate decision about where buildings and people go relative to hazards.

Distance is only part of it. A light trailer can collapse or become flying debris. People also differ in need: someone running the unit may have to be nearby, in a structure designed for that hazard, while someone doing paperwork usually does not.

---

#### Worked Example: reading a report

*This plant is invented.* A solvent plant reports 3 recordable cases in 1,500,000 hours, against an industry average rate of 1.2. Its report also notes that a tank level alarm has been broken for four months, and that a contractor lunch cabin stands beside the tank.

**Step 1: compute the rate.**

$$
\frac{3 \times 200{,}000}{1{,}500{,}000} = 0.4
$$

This is one third of 1.2.  
*Why:* know what the headline number is before deciding what it covers.

**Step 2: state what it supports.** Recorded injuries are less frequent than average.  
*Why:* the rate observes injuries, so the claim stops there.

**Step 3: find the process evidence.** The level alarm has been broken for four months.  
*Why:* this is a hole in a barrier against overfilling, and a latent condition. The 0.4 does not offset it.

**Step 4: check siting.** The lunch cabin is beside the tank, and lunch does not require being there.  
*Why:* a release could reach people who have no need to be exposed.

**Judgment:** good injury record, a real gap in protection against a major release, and people poorly placed. Repair the alarm, control the filling hazard until it is repaired, and move the cabin.

#### Faded Example: your turn on steps 2 to 4

> [!question] Complete the judgment  
> *Invented case.* A gas-bottling site has a rate of 0.3 against an average of 1.0. A relief valve has twice released gas this year with no injuries. A portable office for sales staff stands next to the filling area.
>
> What does the rate support? What is the process evidence? What is the siting problem?

> [!check]- Answer & Why  
> **Rate:** recorded injuries are below average, and nothing more.
>
> **Process evidence:** two releases from the relief valve. The valve may have done its job, but something drove the pressure high enough to open it, or the valve itself is faulty. Either needs explaining. No injuries does not make these harmless, because the same release with an ignition source and people nearby could end differently.
>
> **Siting:** sales staff do not need to be beside the filling area, and a portable office may offer little protection. Relocate it.

---

### Contrasting Cases

| Case | Injury record | Major-release evidence | People placement | Judgment |
| --- | --- | --- | --- | --- |
| **Texas City** (flammable liquid) | Best ever in 2004 | Faulty level information, open disposal drum | Trailers close to the drum | Severe process and siting gaps despite the record |
| **Cold store** using ammonia, a toxic gas (invented) | No recordable injuries in two years | Corroded pipe reported, not yet repaired | Break room shares a wall with the compressor room | Same pattern with a toxic hazard: the clean record does not clear the pipe |
| **Parcel-sorting team** (invented non-example) | Many back strains | No large stock of hazardous material or stored energy identified | Staff work where the parcels are | A personal safety problem; the injury record points at a main risk |

The third row matters. A **high** injury rate does not by itself signal catastrophe risk, just as a low one does not rule it out. Start by asking what hazard the site holds.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a plant can improve its injury rate while its risk of a major release grows.

> [!check]- Answer & Why  
> The rate counts injuries that have already happened, mostly from everyday tasks. Major-release risk depends on the condition of containment and safeguards. Fewer falls can lower the rate while a corroding pipe or a broken alarm goes unrepaired. The two have largely different causes, and major releases are rare enough that a weakened plant can go a long time without one.

> [!question] 2. Discrimination  
> Which items are direct evidence about major-release risk?
>
> (a) A drop in hand cuts  
> (b) A high-pressure alarm found disconnected  
> (c) A year without lost workdays  
> (d) A small flammable leak that injured nobody

> [!check]- Answer & Why  
> **(b) and (d).** A disconnected alarm is a missing safeguard, and a leak is a loss of containment. (a) and (c) report on injuries. (d) is the tempting one to dismiss: it never appears in an injury rate, yet it shows that hazardous material got out.

> [!question] 3. Novel transfer  
> *Invented case.* A grain terminal celebrates 1,000 days without a lost-time injury (an injury causing missed work). Dust has built up thickly around an enclosed conveyor, its overheating sensor has been bypassed, and a training room sits above the conveyor. Judge the claim "we are a safe site."

> [!check]- Answer & Why  
> The claim is not supported. The 1,000 days shows an absence of recorded lost-time injuries. Grain dust is a combustible fuel that can explode when dispersed in air and ignited. The buildup supplies fuel, an overheating conveyor could supply ignition, and the bypassed sensor removes a warning. The training room puts people, who need not be there, directly in reach. Clean up and control the dust, restore the sensor, keep the conveyor from running unprotected, and move the training room.

> [!question] 4. Spiral link: Bhopal  
> Apply both ideas from this unit to Bhopal. What would an injury count have missed, and where does siting apply?

> [!check]- Answer & Why  
> At Bhopal, protections against a release of methyl isocyanate, a highly toxic chemical, were shut off, out of service or inadequate on the night. A count of everyday injuries would not test whether refrigeration, the gas scrubber or the flare were ready. Siting applies beyond the fence: densely packed homes stood close to the plant, so a toxic cloud could reach a very large number of sleeping people.

---

### Retention Anchors

**Primitives**

- **Personal safety:** protecting people from the hazards of their tasks.
- **Process safety:** keeping hazardous material and energy contained.
- **Lagging injury metric:** a count of harm that has already happened.
- **Facility siting:** deciding where buildings and people go relative to hazards.

**Causal edges**

- Safeguard weaknesses, lined up → release
- Release + people within reach + weak shelter → greater harm
- Rare events → long quiet periods that can create false confidence

**Refuted misconception**

- ~~A low injury rate shows the plant is safe from catastrophe.~~ It shows fewer recorded injuries. Containment and safeguards need their own evidence.

**One-line test:** *What could get out, what is stopping it, and who is in its way?*
