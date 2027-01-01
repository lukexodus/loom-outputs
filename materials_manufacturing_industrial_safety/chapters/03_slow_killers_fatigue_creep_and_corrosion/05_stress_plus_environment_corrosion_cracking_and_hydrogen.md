## Stress Plus Environment: Corrosion Cracking and Hydrogen

### Advance Organizer

**Position.** You have met fatigue (cracks driven by repeated loading), creep (slow stretching at high temperature) and corrosion (metal returning to an ore-like state). This unit covers a fourth slow killer, in which a **steady pull** and a **particular chemical surrounding** grow a crack together.

**Refreshers**

- **Tuning a metal:** alloying, work hardening, and quench and temper raise strength by making dislocation slip harder, usually at some cost in ductility and toughness.
- **Critical crack:** a crack runs suddenly once it reaches a critical size set by the stress and the metal's fracture toughness.
- **Corrosion:** in a corrosion cell, metal dissolves at the anode, electrons travel to the cathode, and an electrolyte (a liquid that carries ions) completes the circuit.

**Problem solved.** A part can carry far less than its design load, show almost no rust, pass its strength test, and still snap. You will learn to judge when that can happen.

**Terms used below**

- **Tensile stress:** stress that pulls material apart.
- **Locked-in stress:** pull left inside a part after bending, forming or welding, even with no outside load.
- **Plating:** coating a part with a thin metal layer, such as zinc, often using electric current.
- **Acid pickling:** dipping steel in acid to strip off surface scale before coating.

> [!question] Entry Prediction  
> A class 8.8 steel bolt on a seaside pump base snapped. A technician replaces it with a much stronger class 12.9 bolt, zinc-plated using electric current, and tightens it harder. What is the most serious new risk?
>
> A. None, because the extra strength adds safety.  
> B. It will slowly stretch and visibly loosen.  
> C. It may tighten normally, then snap days or weeks later with little stretching.
>
> Write your choice and one causal reason.

> [!check]- Answer & Why  
> **C.** A tightened bolt is stretched like a spring, so it is under tensile stress all the time. A very strong steel is much more easily cracked by hydrogen, which plating and seaside corrosion can both supply. **A** treats strength as the only property that matters. **B** describes a warning-giving failure, while this kind of cracking usually gives little warning.

### Concrete-to-Abstract Model

#### Three failures

**Brass that split in storage.** Brass cartridge cases, shaped cold and therefore holding locked-in stress, cracked while sitting unused. Traces of ammonia in damp air were the other ingredient. Nothing was loading them from outside.

**A swimming pool ceiling.** In Uster, Switzerland, in 1985, stainless steel rods holding up a heavy ceiling cracked in the chloride-laden pool air. The ceiling fell and 12 people died. "Stainless" had not meant crack-proof.

**New bridge rods.** In 2013, on the new eastern span of the San Francisco–Oakland Bay Bridge, 32 large high-strength steel rods broke within about two weeks of being tightened. The investigation traced this to hydrogen: the rods were susceptible and had been exposed to water.

#### The shared pattern

The first two are **stress corrosion cracking (SCC)**: slow crack growth caused by tensile stress and a specific environment acting together. The third is **hydrogen embrittlement**: hydrogen atoms enter a metal and make it crack at stresses it would otherwise survive.

Like the fire triangle, this needs all its sides at once.

```mermaid
flowchart TD
    S["Tensile stress:<br/>applied, tightening or locked in"] --> Q{"All three present?"}
    M["Susceptible metal"] --> Q
    E["Particular environment"] --> Q
    Q -->|"Yes"| G["Crack can start and creep forward"]
    G --> F["Critical size reached:<br/>sudden fracture"]
    Q -->|"One side removed"| N["This kind of cracking is stopped"]
```

The word **particular** matters. Each metal has its own troublesome surroundings.

| Metal | Surrounding that can crack it |
| --- | --- |
| Brass | Ammonia |
| Common stainless steels | Chlorides, especially when warm or concentrated |
| Ordinary carbon steel | Hot, strong alkali such as caustic soda |
| Some high-strength aluminium alloys | Salt water |

#### How a little corrosion makes a deep crack

Many of these metals are protected by a thin surface film. At a crack tip, stretching can break that film. The small bare tip then acts as an **anode**, while the large covered surface acts as a **cathode**. Metal loss concentrates at the tip, keeping the crack sharp and driving it inward. A part can therefore crack through while losing very little weight.

#### How hydrogen does it

A hydrogen atom is tiny enough to move between the atoms of solid steel, even at room temperature. It can enter during acid pickling, during plating, from damp welding materials, or in service. In service, hydrogen ions in water can gain electrons at a cathode and become hydrogen atoms on the steel surface.

```mermaid
flowchart LR
    A["Hydrogen atoms<br/>enter the steel"] --> B["They drift toward<br/>highly stretched spots"]
    B --> C["Metal there separates<br/>more easily"]
    C --> D["Crack takes a step"]
    D -->|"New stretched tip"| B
    D --> E["Sudden final fracture"]
```

Drifting takes time, which explains the **delay** between tightening and breaking. The atom-level details of the weakening are still debated. The fracture usually looks brittle, often running along grain boundaries.

<!-- tapestry-visual:start id=ch03.it05.v1 -->
![Cutaway of a stretched bolt with an enlarged thread root showing hydrogen atoms collecting just ahead of a small crack.](Attachments/ch03_it05_v1.jpg)
*The thread root crowds the force, and hydrogen drifts to the highly stretched metal there.*
<!-- tapestry-visual:end id=ch03.it05.v1 -->

In the picture, the **thread root** is a notch that causes force-flow crowding. That gives the **tightening pull** a local peak, where **hydrogen gathers** and the **crack tip** advances.

#### The invariant: stronger can mean more susceptible

Within a family of steels, **susceptibility to hydrogen embrittlement generally rises with strength**. It becomes a serious concern above roughly 1000 MPa tensile strength. This is a guide, not a sharp safe line. Three effects can stack:

1. Harder slip means the metal cannot easily flow to blunt a crack tip.
2. A higher yield strength lets the tip carry a higher local stress, which favours hydrogen collecting there.
3. A stronger bolt is often tightened to a higher stress.

For bolt classes, the first number × 100 gives the nominal tensile strength in MPa. The second digit, as tenths, gives the fraction of that strength at which the bolt yields. So class 12.9 means 1200 MPa tensile and 0.9 × 1200 = 1080 MPa yield.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the "upgraded" bolt

**Task.** Compare the crack size each bolt can tolerate when tightened to 70% of yield.

We reuse the critical crack relation with its shape factor simplified to 1:

$$
a=\frac{1}{\pi}\left(\frac{K}{\sigma}\right)^2
$$

Here $a$ is crack depth in metres, $\sigma$ is stress in MPa, and $K$ is the crack-driving level in $\text{MPa}\sqrt{\text{m}}$ that the metal can withstand. In a harmful environment, cracks can creep at a **lower** level of $K$ than the one needed for instant fracture in dry air.

The $K$ values below are **illustrative teaching values, not design data**.

| Bolt | Stress at 70% of yield | $K$ in dry air | $K$ to start creeping when wet |
| --- | --- | --- | --- |
| 8.8 | 0.7 × 640 = 448 MPa | 100 | 80 |
| 12.9 | 0.7 × 1080 = 756 MPa | 70 | 25 |

**Step 1: 8.8 when wet.** This finds the crack depth at which environmental growth can begin.

$$
a=\frac{1}{\pi}\left(\frac{80}{448}\right)^2\approx0.0102\text{ m}=10.2\text{ mm}
$$

**Step 2: 12.9 when wet.** Both changes hurt: $K$ falls and stress rises.

$$
a=\frac{1}{\pi}\left(\frac{25}{756}\right)^2\approx0.00035\text{ m}=0.35\text{ mm}
$$

**Step 3: interpret.** The stronger bolt's tolerable flaw is about 29 times smaller. A flaw of 0.35 mm could be a small nick or pit at a thread root and is easy to miss. This simple model ignores thread shape, so read it as a comparison rather than a prediction of bolt life.

#### Faded step

> [!question] Would gentler tightening rescue the 12.9 bolt?  
> Tighten the 12.9 bolt only to 448 MPa, the same stress as the 8.8. Keep $K=25$. Find the wet crack depth, compare it with 10.2 mm, and state your conclusion.

> [!check]- Answer & Why
>
> $$
> a=\frac{1}{\pi}\left(\frac{25}{448}\right)^2\approx0.00099\text{ m}\approx1.0\text{ mm}
> $$
>
> This is better than 0.35 mm but still about ten times smaller than 10.2 mm. Lowering stress helps because crack depth depends on the **square** of $1/\sigma$. It cannot cancel the much lower resistance of this steel in the wet environment.

#### Misconception repair

**Misconception:** "Upgrading to a higher-strength bolt is always safer."

**Repair:** Strength tells you the stress needed to yield or break a sound specimen. It does not tell you how well the metal tolerates a crack, or hydrogen. If the old bolt failed by cracking in a wet environment, a stronger one may **fail sooner**. This is "strong is not tough" again, with the environment making the gap wider.

**A passed test is not enough.** A plated bolt can meet its strength requirement in a quick pull test and still crack later, because hydrogen needs time to move.

**What actually helps**

| Side attacked | Possible measures |
| --- | --- |
| Metal | Choose a lower strength class that still carries the load, or a grade proven in that environment |
| Stress | Reduce tightening where the joint allows, smooth sharp corners, relieve locked-in stress |
| Environment | Keep water and the harmful chemical away with seals, drainage or suitable coatings |
| Hydrogen from manufacture | Avoid harsh pickling; bake plated high-strength parts promptly |

**Baking** means holding the part at roughly 200 °C for several hours soon after plating, so trapped hydrogen can escape or settle where it does less harm. It cannot protect against hydrogen that enters **later** in service.

A zinc coating also needs care. Where it is scratched, zinc and steel form a galvanic couple: the zinc dissolves and spares the steel from rusting, but the exposed steel is the cathode, where hydrogen can form. **No rust does not prove no risk.**

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In four or five linked statements, explain why a stronger replacement bolt can break sooner than the weaker original, even if the outside load is unchanged.

> [!check]- Answer & Why  
> A complete chain is:
>
> 1. Tightening keeps the bolt under tensile stress, often more for a stronger bolt.
> 2. The stronger steel is generally more susceptible to hydrogen, and less able to blunt a crack.
> 3. Hydrogen from manufacture or wet service drifts to stretched spots such as thread roots.
> 4. A small crack can then grow over time.
> 5. Once it reaches critical size, the bolt fractures suddenly.
>
> The unchanged outside load does not protect it, because tightening stress and local crowding act on the metal whatever the outside load is.

> [!question] 2. New case: the caustic tank  
> A welded carbon-steel tank will hold hot, strong caustic soda. The operating load is only 30% of the design load. Which proposal best attacks the cracking risk, and why?
>
> A. Use a much stronger steel with thinner walls.  
> B. After welding, reheat the welded regions in a controlled way to relax locked-in stress.  
> C. Do nothing extra, because 30% of design load leaves a large margin.

> [!check]- Answer & Why  
> **B.** Carbon steel, hot caustic and tensile stress complete the triangle. Welds can hold large locked-in stresses from uneven heating and cooling, and controlled reheating lowers them. It reduces the risk but does not remove it, so temperature, concentration and inspection still matter.
>
> **A** can raise working stress through thinner walls and may increase susceptibility. **C** counts only the operating load and misses the stress already inside the welds.

### Retention Anchors

**Core primitives**

- **SCC:** tensile stress + susceptible metal + particular environment → delayed cracking.
- **Hydrogen embrittlement:** hydrogen enters, gathers at stretched spots and helps a crack advance.
- **Strength trend:** stronger steels are generally more susceptible to hydrogen.

**Causal edges**

- Tightening or welding → tensile stress even without much outside load.
- Notch or thread root → local stress peak → likely crack origin.
- Cathode reaction, pickling or plating → possible hydrogen supply.
- Lower crack resistance + higher stress → much smaller tolerable crack.

**Boundary conditions**

- Environments are specific to the metal; a resistant metal in one liquid may crack in another.
- Without tensile stress, ordinary corrosion can still occur, but this cracking mechanism loses its driving pull.
- Baking addresses hydrogen already picked up, not a continuing supply in service.
- The strength trend does not rank unrelated materials.

**Next Steps:** In **Failure Detective: Diagnose an Unseen Break**, you will apply the slow killers from this chapter to a failed part you have not seen. Keep asking what was pulling, what surrounded the metal, how strong it was, and how long it took.
