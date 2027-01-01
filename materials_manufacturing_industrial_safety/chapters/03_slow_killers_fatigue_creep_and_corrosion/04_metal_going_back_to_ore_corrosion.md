## Metal Going Back to Ore: Corrosion

### Advance Organizer

This chapter covers **slow killers**: damage that builds while a structure appears to be doing its job. Fatigue grows a crack over many load cycles. Creep stretches a hot part over time. **Corrosion** removes the metal itself through chemical reaction with its surroundings.

Iron ore is largely iron combined with oxygen. Making steel costs a great deal of energy to pull them apart, and a wet steel surface slowly lets them recombine.

The engineering problem is that **a part that was safe on day one can become unsafe while its load never changes.**

This unit adds three ideas: the **corrosion cell**, the **galvanic couple** and **section loss raising stress**.

**Quick refreshers**

- **Atoms on springs:** metal atoms are held by bonds, and an atom that gives up electrons (tiny negative charges) becomes a positive **ion**.
- **Pulling a bar:** stress is force divided by cross-sectional area, $\sigma = F/A$, in N/mm² (MPa).
- **Spoon and mug:** metals usually bend before breaking because dislocations can slip, and sharp flaws make sudden fracture more likely.

> [!question] Entry Prediction  
> A round steel rod hangs a walkway near the sea. A bronze (mostly copper) fitting is clamped directly against it, and salt spray keeps the joint wet.
>
> 1. Which gets eaten: the steel or the bronze?
> 2. If the rod's diameter shrinks by 20% and the load stays the same, does the stress rise by less than 20%, exactly 20%, or more?
>
> Commit to both answers before reading on.

> [!check]- Answer & Why
>
> 1. **The steel.** It gives up electrons more readily than bronze, so it becomes the side that dissolves.
> 2. **Much more than 20%: about 56%.** A circle's area depends on diameter squared, so the remaining area is $0.8^2 = 0.64$ of the original. The stress becomes $1/0.64 = 1.5625$ times as large.

---

### Intuition to Formalism

#### Concrete: one drop of water on steel

Leave a drop of salty water on clean steel. After a while, a small pit appears near the middle and a ring of rust appears around it. Two different things are happening at two different places.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 330" width="100%" role="img" aria-label="(svg_diagram) Corrosion cell in a water drop on steel">  
 <title>(svg_diagram) Corrosion cell in a water drop on steel</title>  
 <rect x="0" y="0" width="640" height="330" fill="`#ffffff`" />  
 <rect x="40" y="200" width="560" height="90" fill="`#c4c8cc`" stroke="#555" />  
 <path d="M110,200 Q130,60 320,60 Q510,60 530,200 Z" fill="`#cfe8fb`" stroke="`#2b7bb9`" stroke-width="2" />  
 <path d="M290,200 Q320,250 350,200 Z" fill="`#cfe8fb`" stroke="#a33" stroke-width="2" />  
 <g stroke="#222" stroke-width="1.8" fill="none" marker-end="url(#ah)">  
 <line x1="308" y1="196" x2="260" y2="160" />  
 <line x1="332" y1="196" x2="380" y2="160" />  
 <line x1="160" y1="188" x2="218" y2="158" />  
 <line x1="480" y1="188" x2="422" y2="158" />  
 <line x1="70" y1="115" x2="135" y2="165" />  
 <line x1="570" y1="115" x2="505" y2="165" />  
 <line x1="292" y1="240" x2="190" y2="225" />  
 <line x1="348" y1="240" x2="450" y2="225" />  
 </g>  
 <ellipse cx="237" cy="147" rx="20" ry="9" fill="`#a0522d`" />  
 <ellipse cx="403" cy="147" rx="20" ry="9" fill="`#a0522d`" />  
 <g font-family="sans-serif" font-size="14" fill="#111" text-anchor="middle">  
 <text x="320" y="40">Water drop = electrolyte (carries ions)</text>  
 <text x="70" y="105">O₂ from air</text>  
 <text x="570" y="105">O₂ from air</text>  
 <text x="237" y="130">rust</text>  
 <text x="403" y="130">rust</text>  
 <text x="320" y="170">Fe²⁺</text>  
 <text x="185" y="160">OH⁻</text>  
 <text x="455" y="160">OH⁻</text>  
 <text x="235" y="256">e⁻</text>  
 <text x="405" y="256">e⁻</text>  
 <text x="145" y="220">Cathode</text>  
 <text x="495" y="220">Cathode</text>  
 <text x="320" y="270">Anode (pit): metal lost here</text>  
 <text x="320" y="315">Steel carries the electrons</text>  
 </g>  
</svg>

| Place | What happens | In symbols |
| --- | --- | --- |
| **Anode** (pit) | Iron atoms leave the solid as ions and give up electrons | $\text{Fe} \rightarrow \text{Fe}^{2+} + 2e^-$ |
| **Metal path** | Electrons travel through the steel | $e^-$ |
| **Cathode** (drop edge) | Oxygen dissolved in the water accepts those electrons | $\text{O}_2 + 2\text{H}_2\text{O} + 4e^- \rightarrow 4\,\text{OH}^-$ |
| **Electrolyte** (water) | Ions move through it, completing the loop | Salt helps it carry charge |

The iron ions and the OH⁻ (hydroxide) ions meet and, with more oxygen, form rust. The rust can therefore settle *beside* the pit instead of exactly where the metal was lost.

The edge of the drop gets oxygen easily and becomes the cathode. The oxygen-starved centre becomes the anode. **One piece of one metal can form a complete cell.**

#### Representational: break the loop

A **corrosion cell** needs an anode, a cathode, a metal path between them and an electrolyte. In this water-and-air case, the cathode also needs oxygen.

| Protection | What it interrupts | How it can fail |
| --- | --- | --- |
| Paint or coating | Water reaching the metal | A scratch or a missed spot |
| Drainage and drying | The electrolyte | A blocked drain, a water-trapping crevice |
| Plastic sleeve and washer | The metal-to-metal path | A missing or damaged insulator |
| Removing oxygen (sealed water loops) | The cathode reaction | Fresh aerated water keeps entering |

#### Representational: two metals, one winner

When two different metals touch in the same electrolyte, they form a **galvanic couple**. The one that gives up electrons more readily becomes the anode and corrodes faster. The other becomes the cathode and corrodes less.

The ranking is called the **galvanic series**. A simplified version for seawater:

| Eaten first → |  |  |  |  |  | ← Protected |
| --- | --- | --- | --- | --- | --- | --- |
| Magnesium | Zinc | Aluminium alloys | Carbon steel | Tin, lead | Copper, brass, bronze | Stainless (film intact), titanium, graphite |

*Order can shift in other environments.* A metal is described as more **noble** the further right it sits.

Two questions set the severity:

1. **How far apart are the metals?** A wider gap generally means a stronger push.
2. **How big is each wet surface?** A large cathode collects a lot of oxygen and so accepts many electrons. The anode must supply all of them. If the anode is tiny, that loss is concentrated into a small area and goes deep quickly.

```mermaid
flowchart TD
    Q1{"Is the joint wet?"} -->|No| S["Loop is open: attack effectively stops"]
    Q1 -->|Yes| Q2{"Two different metals in electrical contact?"}
    Q2 -->|No| ONE["A single metal can still corrode on its own"]
    Q2 -->|Yes| A["Less noble metal is the anode and is eaten"]
    A --> Q3{"Small anode beside large cathode?"}
    Q3 -->|Yes| F["Fast, deep, concentrated loss"]
    Q3 -->|No| M["Loss is more spread out"]
```

#### From lost metal to higher stress (worked example)

The steel hanger rod starts at 20 mm diameter and carries 30,000 N. Its yield strength is 250 MPa.

**Step 1. Find the original stress**, to know the starting margin.

$$
A_0 = \frac{\pi \times 20^2}{4} = 314\ \text{mm}^2 \qquad \sigma_0 = \frac{30{,}000}{314} = 95.5\ \text{MPa}
$$

**Step 2. Recalculate with the metal that is left**, because only remaining metal carries force. At 16 mm:

$$
A = \frac{\pi \times 16^2}{4} = 201\ \text{mm}^2 \qquad \sigma = \frac{30{,}000}{201} = 149\ \text{MPa}
$$

**Step 3. Find the diameter at which it yields.** Stress scales with $1/d^2$, so set the stress to 250 MPa and take a square root.

$$
d_y = 20 \times \sqrt{\frac{95.5}{250}} = 12.4\ \text{mm}
$$

**Step 4. Turn it into time.** Assume the surface recedes 0.25 mm per year all round. The diameter loses metal on both sides, so it shrinks 0.5 mm per year.

$$
t = \frac{20 - 12.4}{0.5} \approx 15\ \text{years}
$$

| Diameter | Area | Stress under 30,000 N | State |
| --- | --- | --- | --- |
| 20 mm | 314 mm² | 95 MPa | As designed |
| 16 mm | 201 mm² | 149 MPa | Margin shrinking |
| 12 mm | 113 mm² | 265 MPa | **Past yield** |

The margin is being spent for all 15 years. Fifteen years is **not** the safe service life: the design's required margin would be lost much earlier.

#### Faded example: your turn

> [!question] Complete steps 3 and 4  
> A flat steel strap is 50 mm wide and 8 mm thick. It carries 40,000 N, and its yield strength is 250 MPa. Each of its two wide faces loses 0.1 mm per year. Ignore loss at the edges.
>
> 1. Original area: $50 \times 8 = 400\ \text{mm}^2$.
> 2. Original stress: $40{,}000 / 400 = 100\ \text{MPa}$.
> 3. Thickness at which it yields: ?
> 4. Years to reach that thickness: ?

> [!check]- Answer & Why  
> 3. The area needed to stay at 250 MPa is $40{,}000 / 250 = 160\ \text{mm}^2$, so the thickness is $160 / 50 = 3.2\ \text{mm}$.  
> 4. The loss is $8 - 3.2 = 4.8\ \text{mm}$. Two faces lose $0.2$ mm per year in total, giving **24 years**.
>
> **Why no squaring here:** only the thickness changes, so area is proportional to thickness. In the round rod, the whole circle shrinks, so area follows diameter squared.

#### The abstract rule

> **In a wet couple, the less noble metal is consumed. Under an unchanged axial load, stress rises in inverse proportion to the area that remains:**
>
> $$
> \sigma_{\text{now}} = \sigma_0 \times \frac{A_0}{A_{\text{remaining}}}
> $$

Use the area at the **thinnest** section. An average over the whole part can hide the place that will fail.

---

### First-Principles Mechanism & Misconceptions

#### Why pits are worse than their size suggests

A pit removes a little area, but it also acts as a **notch**. Force flow crowds around it, raising the local stress. Under cyclic loading, that is a likely place for a fatigue crack to start. In corrosive water, you also cannot rely on the steel's endurance limit to keep it safe.

So the area formula is only the first check. It covers even thinning well, but it can badly understate the danger of sharp, local attack.

#### Misconception 1: "Rust is only cosmetic"

> [!question] Predict  
> Two steel plates are riveted together. Water seeps into the gap and they rust there. The outer faces look only stained. Can this matter structurally?

> [!check]- Answer & Why  
> **Refuted: yes, it can.** Metal is being lost from the hidden faces. Rust also takes up several times the volume of the steel it came from, so in a tight gap it can push parts apart and load bolts, rivets or pins in ways the designer did not intend.
>
> **Repair:** treat rust as evidence that metal has been lost. Ask how much sound metal remains, where it is thinnest, and what the trapped rust is pushing on.

**Two failures**

- **Mianus River Bridge, Connecticut, 1983.** Rust forces gradually displaced a hanger in a pin-and-hanger support, and a span section fell, killing three people. Investigators faulted the state's inspection and maintenance program.
- **Carlsbad, New Mexico, 2000.** A natural gas pipeline ruptured where *internal* corrosion had thinned its wall, and twelve people died. The operator's corrosion control had failed, and earlier federal inspections had not caught the weaknesses in it.

The lesson: **a completed inspection is not the same as a measured wall thickness.** A check protects people only if it can find the damage where it actually is and leads to action.

#### Misconception 2: "Stainless steel cannot corrode"

> [!question] Predict  
> A stainless bolt with a tight washer sits in warm seawater for a few years. What do you expect under the washer?

> [!check]- Answer & Why  
> **Refuted: it can pit and corrode there.** Stainless steel contains at least about 10.5% chromium, which forms an extremely thin oxide film that shields the metal. The film repairs itself when oxygen can reach it.
>
> Under the washer, oxygen runs short, so repair is poor. Chloride from salt attacks the film. The small damaged spot becomes an anode beside a large intact cathode.
>
> **Repair:** "stainless" means *protected by a film under suitable conditions*. Ask about salt, crevices, deposits and oxygen. Grades also differ in how well they resist.

---

### Contrasting Cases

| Case | Anode | Area situation | Outcome | Deciding feature |
| --- | --- | --- | --- | --- |
| Steel rivets in copper sheet, in seawater | Steel rivets | Tiny anode, huge cathode | Rivets are eaten quickly | Small part is less noble |
| Copper rivets in steel plate, in seawater | Steel plate | Large anode, tiny cathode | Much milder, spread out (worst near rivets) | Same metals, areas reversed |
| Scratched **zinc**-coated (galvanized) steel, wet air | Zinc | Zinc surrounds the scratch | Steel stays protected while enough zinc remains nearby | Zinc sacrifices itself |
| Scratched **tin**-coated steel, wet air | Steel in the scratch | Tiny anode, large cathode | Pit drives into the steel | Coating is more noble than what it covers |
| **Non-example:** copper touching steel in a dry indoor room | None active | No electrolyte | No meaningful galvanic attack | Loop is open |

The zinc case shows that a galvanic couple can be used deliberately. Blocks of zinc or similar metal bolted to ship hulls are **sacrificial anodes**: they are meant to be eaten and replaced.

The tin result depends on the environment. Inside a sealed food can, with very little oxygen, the behaviour can differ.

---

### Exit Check (Unassisted Production)

Answer each one before opening its explanation.

> [!question] 1. Mechanism recall  
> Name what a corrosion cell needs, say where metal is lost, and explain how a plastic washer between two metals helps.

> [!check]- Answer & Why  
> It needs an anode, a cathode, a metal path for electrons and an electrolyte for ions. In aerated water, oxygen at the cathode accepts the electrons. Metal is lost at the **anode**.
>
> The washer breaks the metal path between the two metals, stopping the galvanic couple. A bolt passing through may also need an insulating sleeve, or it can reconnect them. Each metal may still corrode slightly on its own.

> [!question] 2. Discrimination  
> Both joints sit in salt spray. **Joint P:** large aluminium sheet with small stainless screws. **Joint Q:** large stainless sheet with small aluminium rivets. Which is eaten in each, and which joint is more urgent?

> [!check]- Answer & Why  
> **Aluminium is eaten in both**, because it is less noble than film-protected stainless.
>
> **Q is more urgent.** Small aluminium rivets must supply electrons to a large cathode, so they can be consumed quickly, and they hold the joint together. P spreads the demand over a large sheet, though local damage around each screw still needs watching.

> [!question] 3. Judge a repair plan  
> A steel tank wall is bonded to a large copper fitting in brine. A crew proposes coating **only the steel**, since the steel is what rusts. What is wrong, and what would you do?

> [!check]- Answer & Why  
> Any scratch or pinhole in the coating becomes a **tiny anode beside a large bare cathode**. The loss concentrates there and can perforate the wall faster than before.
>
> Break the metal path with insulation where possible. Coat the **cathode** as well, not only the steel, to reduce the area collecting oxygen. Then inspect the insulation and coating, since both can fail.

> [!question] 4. Novel failure report  
> A steel support plate is fixed directly to a large stainless panel in a splash zone. At the contact, the plate has thinned from 10 mm to 4 mm over its full width. Its original stress there was 90 MPa, and yield strength is 250 MPa. The checklist reads: "Surface rust, cosmetic. Pass." Judge the report.

> [!check]- Answer & Why  
> Area is proportional to thickness, so stress is $90 \times 10/4 = 225\ \text{MPa}$. That is 90% of yield, and the yield-to-stress ratio has fallen from about 2.8 to 1.1. **The pass is unjustified.** The plate needs urgent engineering action, such as removing load or adding support, then replacement.
>
> **Cause:** wet steel coupled to a much larger, more noble surface. Any pits raise local stress further.
>
> **Barrier gaps:** no insulation between the metals, poor water control, and an inspection that judged appearance without measuring remaining thickness.

> [!question] 5. Spiral link: stress, strain and stiffness  
> The 2,000 mm hanger rod thins evenly along its whole length from 20 mm to 16 mm. The load stays 30,000 N and $E = 200{,}000$ MPa. How does its stretch change? Has the steel become less stiff?

> [!check]- Answer & Why  
> Stretch is strain times length, $\Delta L = (\sigma/E) \times L$.
>
> - Before: $(95.5/200{,}000) \times 2{,}000 = 0.95\ \text{mm}$
> - After: $(149/200{,}000) \times 2{,}000 = 1.49\ \text{mm}$
>
> **The steel is as stiff as before**, because $E$ belongs to the material. **The rod is less stiff**, because it has less area, so the same force stretches it about 56% more.

---

### Retention Anchors

**Primitives**

- **Corrosion cell:** anode, cathode, metal path, electrolyte.
- **Anode:** where metal is lost.
- **Galvanic couple:** two different metals in contact and in a shared electrolyte. The less noble one is eaten.
- **Section loss:** same force, less area, more stress.

**Causal edges**

- Water + connected anode and cathode → metal dissolves at the anode.
- Small anode + large cathode → concentrated, rapid loss.
- Even diameter loss → stress rises as $(d_0/d)^2$.
- Thickness loss at constant width → stress rises as $t_0/t$.
- Pit → stress concentration → likely start for a fatigue crack.

**Refuted misconceptions**

- ~~Rust is only cosmetic.~~ It signals lost metal, and trapped rust can force parts apart.
- ~~Stainless steel cannot corrode.~~ Its protective film can fail, especially with salt and crevices.
- ~~A passed checklist means a sound structure.~~ The check must be able to find and measure the damage.

**One-line test for any wet joint:** *Which metal is the anode, how small is it, and how much of it is left?*
