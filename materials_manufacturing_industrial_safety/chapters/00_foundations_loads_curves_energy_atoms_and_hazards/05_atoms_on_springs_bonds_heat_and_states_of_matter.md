## Atoms on Springs: Bonds, Heat and States of Matter

### Advance Organizer

On a hot day, a steel railway track can bend sideways into a kink even though no train has touched it. A liquid metal poured into a mould comes out slightly smaller than the mould. To explain both, you need a picture of what a material is made of.

**What you bring with you**

- A **force** is a push or pull, measured in newtons.
- From the last unit: a stretched spring holds energy because work (force × distance) was done to stretch it, and it can give that energy back.
- Powers of ten let us write very small numbers.

**The path, in order**

| Step | Idea | Why it comes here |
| --- | --- | --- |
| 1 | Atoms, electrons, ions | We need the pieces first |
| 2 | Bonds as springs | A spring needs two pieces to join |
| 3 | Temperature as motion | Motion needs something on springs |
| 4 | Melting and boiling | These happen when motion overcomes the springs |

Later units build on this picture to explain how materials carry loads, how they are shaped and how they go wrong.

> [!question] Entry Prediction  
> Write down your answers before reading on.
>
> 1. A flat steel washer (a ring with a hole) is heated evenly. Does the hole get bigger, smaller or stay the same?
> 2. In the cold washer, are the atoms moving at all?

> [!check]- Answer & Why
>
> 1. **The hole gets bigger.** Every distance in the washer grows by the same fraction, including the distance across the hole. The metal does not swell inward to fill it.
> 2. **Yes.** Atoms in a solid are always jiggling. Heating makes the jiggle bigger.
>
> If you guessed otherwise, that is useful. The rest of the unit shows why.

---

### Intuition to Formalism (Concreteness Fading)

#### Start with a real problem: the rail that bends by itself

Long rails are often welded end to end and clamped down. In hot sun, the steel tries to get longer, but the clamps and the neighbouring rail hold it. A squeezing force builds up along the rail. If that force gets large enough, the rail jumps sideways into a kink.

The question is **why warm steel tries to get longer**. We will answer it from the bottom up.

#### Step 1: Atoms, electrons and ions

First, one fact about **electric charge**, a property that comes in two kinds, positive (+) and negative (−). Opposite kinds attract, and like kinds repel. You see charge at work when a rubbed balloon sticks to a wall.

An **atom** is a tiny building block of matter. It has:

- a small, heavy centre called the **nucleus**, which is positive;
- light, negative **electrons** around it.

A complete atom has equal amounts of positive and negative charge, so overall it is neutral. An atom that has lost or gained electrons is no longer neutral and is called an **ion**.

**Worked example: how small is an atom?** Take an atom about 0.25 nanometres across, where 1 nanometre (nm) is one millionth of a millimetre.

$$
\frac{1 \text{ mm}}{0.25 \text{ nm}} = \frac{1{,}000{,}000 \text{ nm}}{0.25 \text{ nm}} = 4{,}000{,}000
$$

About four million atoms fit side by side across one millimetre.

> [!question] Checkpoint 1  
> A sodium atom loses one electron. A chlorine atom gains one. What charge does each now have, and what do they do to each other?

> [!check]- Answer & Why  
> Sodium becomes a **positive** ion, because it has lost some negative charge. Chlorine becomes a **negative** ion, because it has gained some. Opposite charges attract, so the two pull together. Table salt is built from huge numbers of these two ions.

#### Step 2: Bonds behave like springs

A **bond** is the electrical attraction that holds atoms or ions together.

- Pull two bonded atoms **apart**, and they pull back.
- Push them **too close**, and they push back.
- In between is a **rest spacing**, where the pull and push balance.

That is how a spring behaves. So picture a solid as a vast three-dimensional mesh of balls joined by springs.

| Material | What the "balls" are | What holds them |
| --- | --- | --- |
| Table salt | Positive and negative ions | Opposite charges attract |
| Iron, aluminium | Positive ions | A shared "sea" of loose electrons between them |
| Ice | **Molecules** (small, tightly bonded groups of atoms; water is 2 hydrogen + 1 oxygen) | Weak attractions *between* molecules |

**Link to the last unit.** Stretching a bond takes work, and the stretched bond stores that energy. For *small* stretches, doubling the stretch stores four times the energy, which is square-law scaling.

**Link to load per area.** Pull on a thick bar and there are more bonds side by side to share the force, so each one stretches less. In a 1 mm² cross-section, our example atom gives about $4{,}000{,}000^2 = 1.6 \times 10^{13}$ atoms side by side.

> [!question] Checkpoint 2  
> Two bars of the same metal carry the same pulling force. Bar B has twice the cross-sectional area of bar A. Compare the force on each bond.

> [!check]- Answer & Why  
> Each bond in **B carries about half** as much. Twice the area means about twice as many bonds sharing the same force. This is the atom-level reason that dividing load by area is a useful comparison.

#### Step 3: Temperature is atomic motion

The balls on the springs never sit still. They jiggle in random directions. **Temperature** measures the average energy of this random motion per atom or molecule. Hotter means more vigorous jiggling.

We use two scales:

- **Degrees Celsius (°C)** puts 0 where water freezes and 100 where it boils, at ordinary sea-level conditions.
- **Kelvin (K)** starts at **absolute zero**, the lowest possible temperature, where no more motion energy can be removed.

The steps are the same size, so:

$$
T_{\text{K}} = T_{°\text{C}} + 273
$$

(The more exact figure is 273.15.)

**Worked example: is 200 °C twice as hot as 100 °C?**

1. Jiggling energy is counted from absolute zero, so convert first. *Why: 0 °C is not "no motion".*
2. $100 + 273 = 373$ K and $200 + 273 = 473$ K.
3. $473 / 373 \approx 1.27$.

The jiggling energy rises by about **27%**, not 100%. This proportional rule is a good approximation for gases, and for solids at room temperature and above. It fails near absolute zero.

> [!question] Faded example  
> A metal is at 27 °C. To what Celsius temperature must you heat it to double the average jiggling energy?  
> Step 1: $27 + 273 = 300$ K. Now finish it.

> [!check]- Answer & Why  
> Double 300 K is 600 K, and $600 - 273 =$ **327 °C**. You double on the kelvin scale because it starts at zero motion energy to remove. Doubling 27 to get 54 °C would be wrong.

> [!question] Checkpoint 3  
> A gas goes from 300 K to 1200 K. Motion energy depends on speed squared. By what factor does the typical particle speed rise?

> [!check]- Answer & Why  
> Energy rises by a factor of 4, so speed rises by $\sqrt{4} =$ **2**. This is square-root scaling.

#### Step 4: Melting, solidifying and boiling

Keep heating and the jiggling becomes so violent that the bonds can no longer hold everything in place.

<!-- tapestry-visual:start id=ch00.it05.v1 -->
![Three boxes comparing balls in a spring-linked array, a crowded irregular liquid, and widely spaced gas particles.](Attachments/ch00_it05_v1.jpg)
*More energy lets particles first trade places, then separate.*
<!-- tapestry-visual:end id=ch00.it05.v1 -->

In the picture, each **ball** stands for an atom, ion or molecule, and each **spring** stands for an attraction. The analogy breaks in three ways: there are no physical coils, atoms are not hard balls, and real motion happens in three dimensions.

- **Solid:** each particle jiggles around its own fixed place.
- **Liquid:** particles still touch, but they keep changing neighbours, so the material flows.
- **Gas:** particles are far apart and move freely between collisions.

```mermaid
stateDiagram-v2
    direction LR
    Solid --> Liquid: melting, energy in
    Liquid --> Solid: solidifying, energy out
    Liquid --> Gas: boiling, energy in
    Gas --> Liquid: condensing, energy out
```

**Condensing** means a gas turning back into a liquid.

| Material | Melts at about |
| --- | --- |
| Ice | 0 °C |
| Lead | 327 °C |
| Aluminium | 660 °C |
| Table salt | 801 °C |
| Iron | 1538 °C |
| Tungsten | 3422 °C |

As a general guide, attractions that take more energy to overcome give higher melting temperatures.

#### The invariant rule

> **Add energy:** particles jiggle more, then break out of fixed places, then break away from each other. **Remove energy:** the sequence runs backwards.

---

### First-Principles Mechanism & Misconceptions

#### Why warm solids grow

A perfectly even spring would **not** explain growth. It stretches and squeezes equally, so a bigger jiggle would leave the average spacing unchanged.

Real bonds are **lopsided**. Squeezing atoms together gets difficult very quickly, while pulling them apart is comparatively easy. A bigger jiggle therefore reaches much farther outward than inward.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 350" role="img" aria-label="Lopsided bond energy valley showing that a hotter, wider swing has its middle at a larger spacing (svg_diagram)" style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px">  
<title>Why hotter solids grow (svg_diagram)</title>  
<text x="320" y="24" text-anchor="middle" fill="currentColor" font-size="15">Why hotter solids grow (svg_diagram, not to scale)</text>  
<line x1="60" y1="316" x2="610" y2="316" stroke="currentColor" />  
<line x1="60" y1="316" x2="60" y2="60" stroke="currentColor" />  
<text x="335" y="342" text-anchor="middle" fill="currentColor">Spacing between atom centres (larger →)</text>  
<text x="40" y="190" text-anchor="middle" fill="currentColor" transform="rotate(-90 40 190)">Stored energy</text>  
<polyline points="109,84 122,155 135,206 148,242 161,266 174,280 187,288 200,290 213,288 226,283 239,277 252,268 265,259 291,239 330,210 382,177 460,141 525,122 590,109" fill="none" stroke="currentColor" stroke-width="2.5" />  
<line x1="200" y1="100" x2="200" y2="296" stroke="currentColor" stroke-dasharray="4 4" />  
<text x="200" y="309" text-anchor="middle" fill="currentColor">rest spacing</text>  
<line x1="168" y1="274" x2="243" y2="274" stroke="`#2b7bbb`" stroke-width="3" />  
<circle cx="205" cy="274" r="5" fill="`#2b7bbb`" />  
<text x="262" y="280" fill="`#2b7bbb`">cooler: small swing</text>  
<line x1="140" y1="220" x2="316" y2="220" stroke="`#d9534f`" stroke-width="3" />  
<circle cx="228" cy="220" r="5" fill="`#d9534f`" />  
<text x="330" y="232" fill="`#d9534f`">hotter: wide swing</text>  
<text x="118" y="78" fill="currentColor">steep side (squeeze)</text>  
<text x="430" y="112" fill="currentColor">gentle side (stretch)</text>  
<text x="330" y="80" fill="currentColor">Dots: middle of each swing</text>  
</svg>

Read the diagram from bottom to top. The hotter swing has its middle **farther right**, so the average spacing is larger. Billions of slightly longer spacings add up to a visibly longer object. This is called **thermal expansion**.

#### Putting a number on it

For modest temperature changes:

$$
\text{growth} = \alpha \times \text{original length} \times \text{temperature change}
$$

Here $\alpha$ ("alpha") is the fraction by which a material grows per degree. It is about $12 \times 10^{-6}$ per °C for steel and $23 \times 10^{-6}$ per °C for aluminium.

**Worked example: the rail.** A 100 m steel rail warms from 20 °C to 50 °C and is free to move.

1. Temperature change: $50 - 20 = 30$ °C. *Why: only the change causes growth.*
2. Length in millimetres: 100,000 mm. *Why: the answer will be small.*
3. Growth: $12 \times 10^{-6} \times 100{,}000 \times 30 = 36$ mm.

A clamped rail cannot take up those 36 mm, so it stores elastic energy instead. A kink releases some of it.

> [!question] Faded example  
> A 2 m aluminium bar warms by 50 °C. Set up the length in millimetres, then find the growth.

> [!check]- Answer & Why  
> $23 \times 10^{-6} \times 2000 \times 50 =$ **2.3 mm**. Growth is proportional to both the starting length and the temperature change.

#### Why temperature pauses during melting

Heat ice that is at 0 °C and, while ice and water are well mixed, the temperature stays at about 0 °C until the ice is gone. The added energy is going into loosening attractions, not into faster jiggling.

Energy is measured in **joules (J)**; 1 J is the work done by 1 newton over 1 metre.

**Worked example:** turn 10 g of ice at 0 °C into water at 50 °C.

| Stage | Calculation | Energy | Why |
| --- | --- | --- | --- |
| Melt | 10 g × 334 J per g | 3340 J | Loosen the fixed arrangement |
| Warm | 10 g × 4.2 J per g per °C × 50 °C | 2100 J | Speed up the jiggling |
| Total | 3340 + 2100 | **5440 J** | Two separate jobs |

Solidifying returns the melting energy to the surroundings. In **casting** (pouring liquid metal into a mould), the mould must carry that energy away before the part is fully solid.

> [!question] Faded example  
> Boiling water takes about 2260 J per gram. How much energy boils away 5 g of water already at 100 °C, and what is the temperature of the water still boiling?

> [!check]- Answer & Why  
> $5 \times 2260 =$ **11,300 J**, and the boiling water stays at about **100 °C**. The energy goes into separating molecules from one another.

#### Where the simple picture stops

- **Not everything melts cleanly.** Wood breaks down chemically first. Glass and many plastics soften gradually.
- **Water is unusual.** It takes up more room when it freezes. Most metals shrink when they solidify.
- **Boiling temperature depends on surroundings.** In the thinner air of a high mountain, water boils below 100 °C.
- **One bond is not a whole bar.** This picture alone does not tell you what force will break a real part.

#### Misconception: "Atoms in a solid sit perfectly still"

> [!question] Predict  
> A steel ruler has lain untouched on a desk all night. It looks motionless. What are its atoms doing?

> [!check]- Answer & Why  
> **Refute:** they are not still. Each one vibrates about its place more than a million million times every second. If there were no motion to increase, our explanation of heating, growth and melting would have no starting point.
>
> **Repair:** "solid" means each atom **keeps its place on average**, not that it is motionless. The ruler looks still because the movements are tiny (a few percent of the spacing at room temperature), extremely fast and in random directions, so they cancel out overall. Even at absolute zero a small leftover motion remains.

---

### Contrasting Cases

| Case | What the particles do | What happens to attractions | State change? |
| --- | --- | --- | --- |
| Steel rail warms by 30 °C | Jiggle more, sit slightly farther apart | Stay intact | No |
| Ice melts | Molecules begin to trade places | Between molecules: partly overcome | Yes, melting |
| Water boils | Molecules separate widely | Between molecules: overcome; **each molecule stays whole** | Yes, boiling |
| Liquid aluminium sets in a mould | Ions settle into fixed places | Lasting bonds re-form; energy leaves | Yes, solidifying |
| **Non-example:** salt disappears into water | Water pulls ions away and surrounds them | Ions separate because of the water | **No.** This is dissolving, not melting |

The non-example matters because salt "vanishing" at room temperature can look like melting. Pure salt melts only at about 801 °C.

---

### Exit Check (Unassisted Production)

Answer each without scrolling up.

> [!question] 1. Mechanism recall  
> Explain, from the atoms up, why a solid bar gets longer when heated. Include why an even spring would not be enough.

> [!check]- Answer & Why  
> Heating gives atoms more jiggling energy, so they swing more widely. Real bonds resist squeezing more sharply than stretching, so a wider swing reaches farther outward and the **average** spacing grows. An even spring would swing equally both ways and keep the same average. "Atoms get bigger" is not the explanation; the spacing between them grows.

> [!question] 2. Discrimination  
> Classify each and say what changes: (a) solder turns runny under a hot iron; (b) sugar disappears into tea; (c) steam forms in a kettle. In (c), does the water split into hydrogen and oxygen?

> [!check]- Answer & Why  
> (a) **Melting:** particles leave their fixed places. (b) **Dissolving:** the water surrounds and disperses the sugar molecules; the sugar has not melted. (c) **Boiling:** water molecules separate from each other. They **do not split**, because boiling overcomes the weak attractions between molecules, not the tight bonds inside them.

> [!question] 3. Transfer: a fit that will not go together  
> A steel gear has a hole 49.97 mm across. It must slide onto a shaft 50.00 mm across, with 0.02 mm of spare room while fitting. Starting at 20 °C, how hot must the gear be if the shaft stays cold?

> [!check]- Answer & Why  
> The hole must grow to 50.02 mm, a change of 0.05 mm.
>
> $$
> \text{temperature change} = \frac{0.05}{12 \times 10^{-6} \times 49.97} \approx 83 \text{ °C}
> $$
>
> The gear must reach about **103 °C**. The hole grows like the steel around it. On cooling it tries to return to 49.97 mm, so it grips the shaft. This is called a **shrink fit**.

> [!question] 4. Transfer: choosing a mould size  
> A workshop makes an aluminium casting mould exactly the size of the finished part wanted. What goes wrong, and why?

> [!check]- Answer & Why  
> The part comes out **too small**. Aluminium shrinks as it solidifies, and the solid shrinks further as it cools from near 660 °C to room temperature. The mould must be made oversize. Shrinkage during solidifying can also leave holes inside a part if no extra liquid can flow in to fill them.

> [!question] 5. Spiral link: energy  
> (a) A bond is stretched slightly, then twice as far, still slightly. Compare the stored energy. (b) Where does the energy put into melting go when the metal solidifies?

> [!check]- Answer & Why  
> (a) About **four times** as much, the same square-law behaviour as a stretched spring. It applies only to small stretches, since a real bond is lopsided and can break. (b) It is **released to the surroundings**, such as the mould and the air, as the particles settle back into fixed places.

---

### Retention Anchors

**Primitives**

- Atom: positive nucleus with negative electrons. Ion: an atom with a net charge.
- Bond: a lopsided "spring" with a rest spacing.
- Temperature: a measure of random particle motion. $T_{\text{K}} = T_{°\text{C}} + 273$.
- Solid: fixed places. Liquid: touching but swapping. Gas: far apart.

**Causal edges**

- Heating → wider jiggle → lopsided bonds → larger average spacing → longer object.
- Longer object that is held in place → force builds → stored energy.
- Enough energy → melting, then boiling. Energy removed → the reverse.
- During melting or boiling a pure substance under steady conditions, added energy changes the state, not the temperature.

**Refuted**

- ~~Atoms in a solid sit still.~~ They always jiggle around their places.
- ~~A hole shrinks when its plate is heated.~~ It grows with the plate.
- ~~200 °C is twice as hot as 100 °C.~~ Compare in kelvin.
- ~~Boiling water splits its molecules.~~ It separates them from each other.

**Your learning arc:** you started with a rail that bent with no train on it. You can now trace that event down to jiggling atoms and back up to a length in millimetres.
