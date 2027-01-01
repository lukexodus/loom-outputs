## Balls and Valleys: Resilience and Thresholds

### 1. Advance Organizer

**Where you are:** Chapter 7, the second unit.

- **From ch07.it01 (The Lake That Would Not Clear):** one lake can have two self-maintaining states, and undoing the stress may not bring the old state back (hysteresis).
- **From ch01.it04 (Warmer Things Glow Harder):** a warmer surface emits more radiation, which pushes its temperature back toward equilibrium.

**The problem this unit solves:** an impact study says, "The ecosystem has barely changed, so it can take more." You need a way to tell whether "barely changed" also means "still safe."

**The new tool:** picture the system as a ball in a landscape of valleys.

> [!question] Entry Prediction  
> All numbers here are invented for teaching. **Plant cover** is the percentage of a shallow lake's bed that has rooted water plants.
>
> - **Year 1:** cover is 80% and the water is clear. A storm rips out 20 percentage points. The plants grow back.
> - **Year 10:** after more farm runoff, cover is 70% and the water is still clear. The same storm hits.
>
> What happens in year 10? (a) Cover returns to about 70%. (b) It stays near 50%. (c) It keeps falling until the water turns murky. Commit to one, and note how sure you are.

> [!check]- Answer & Why  
> **(c)**, in this lake. You could not know that from 80% and 70% alone. Those figures show where the lake *rests*. They do not show how far it can be pushed before it stops coming back. The next section supplies that missing number.

### 2. Intuition to Formalism

#### Step 1: Concrete (a lake's yearly balance)

Plant cover is a stock. Growth adds to it and die-off removes from it. The **stress** is phosphorus flowing in each year. Phosphorus is a limiting nutrient here, so more of it feeds more algae, which shade the plants.

The table shows the **net change** in cover over one year (percentage points), depending on where the lake starts. A plus sign means cover grows. A minus sign means it shrinks.

| Starting cover | A: 2 t phosphorus/yr | B: 4 t/yr | C: 6 t/yr |
| --- | --- | --- | --- |
| 10% | −2 | −4 | −5 |
| 35% | +6 | −5 | −12 |
| 60% | +8 | +2 | −15 |
| 90% | −5 | −8 | −20 |

Read column B from the top. Below some level, cover slides down toward a murky state. Above that level, cover moves toward a clear state.

The places where net change is zero are these:

| Stress | Murky resting point | Dividing point | Clear resting point |
| --- | --- | --- | --- |
| A | 5% | 20% | 80% |
| B | 5% | 55% | 70% |
| C | 5% | none | none |

#### Step 2: Representational (the same facts as a picture)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 250" role="img" width="100%">  
<title>Basins along the plant-cover axis at three stress levels (svg_diagram)</title>  
<text x="0" y="16" fill="currentColor" font-size="13" font-weight="bold">Basins at three stress levels (svg_diagram)</text>  
<rect x="120" y="35" width="100" height="34" fill="`#f2c98a`" />  
<rect x="220" y="35" width="400" height="34" fill="`#a9d8e8`" />  
<rect x="120" y="95" width="275" height="34" fill="`#f2c98a`" />  
<rect x="395" y="95" width="225" height="34" fill="`#a9d8e8`" />  
<rect x="120" y="155" width="500" height="34" fill="`#f2c98a`" />  
<text x="0" y="57" fill="currentColor" font-size="13">A: 2 t/yr</text>  
<text x="0" y="117" fill="currentColor" font-size="13">B: 4 t/yr</text>  
<text x="0" y="177" fill="currentColor" font-size="13">C: 6 t/yr</text>  
<line x1="220" y1="29" x2="220" y2="75" stroke="currentColor" stroke-width="4" />  
<line x1="395" y1="89" x2="395" y2="135" stroke="currentColor" stroke-width="4" />  
<circle cx="520" cy="52" r="8" fill="`#1a1a1a`" />  
<circle cx="470" cy="112" r="8" fill="`#1a1a1a`" />  
<circle cx="145" cy="172" r="8" fill="`#1a1a1a`" />  
<line x1="224" y1="52" x2="511" y2="52" stroke="`#1a1a1a`" stroke-dasharray="5 4" />  
<line x1="399" y1="112" x2="461" y2="112" stroke="`#1a1a1a`" stroke-dasharray="5 4" />  
<text x="370" y="47" fill="`#1a1a1a`" font-size="12" text-anchor="middle">margin 60</text>  
<text x="430" y="107" fill="`#1a1a1a`" font-size="12" text-anchor="middle">15</text>  
<text x="170" y="57" fill="`#1a1a1a`" font-size="12" text-anchor="middle">murky</text>  
<text x="580" y="57" fill="`#1a1a1a`" font-size="12" text-anchor="middle">clear</text>  
<text x="255" y="117" fill="`#1a1a1a`" font-size="12" text-anchor="middle">murky basin</text>  
<text x="555" y="117" fill="`#1a1a1a`" font-size="12" text-anchor="middle">clear basin</text>  
<text x="390" y="177" fill="`#1a1a1a`" font-size="12" text-anchor="middle">no clear basin: every start drifts to murky</text>  
<line x1="120" y1="205" x2="620" y2="205" stroke="currentColor" />  
<text x="120" y="222" fill="currentColor" font-size="12" text-anchor="middle">0</text>  
<text x="220" y="222" fill="currentColor" font-size="12" text-anchor="middle">20</text>  
<text x="395" y="222" fill="currentColor" font-size="12" text-anchor="middle">55</text>  
<text x="520" y="222" fill="currentColor" font-size="12" text-anchor="middle">80</text>  
<text x="610" y="222" fill="currentColor" font-size="12" text-anchor="middle">100</text>  
<text x="370" y="242" fill="currentColor" font-size="12" text-anchor="middle">plant cover (% of lake bed)</text>  
</svg>

Now bend that axis into hills and valleys, so that the ball always rolls in the direction the lake drifts.

<!-- tapestry-visual:start id=ch07.it02.v1 -->
![Three landscapes in a row. A ball sits in a deep right-hand valley, then in a shallow right-hand valley beside a low ridge, then rolls left after the right-hand valley has disappeared.](Attachments/ch07_it02_v1.webp)
*Stress reshapes the landscape: the clear-water valley shrinks, then disappears.*
<!-- tapestry-visual:end id=ch07.it02.v1 -->

**How the picture maps to the lake:**

| Picture | Lake |
| --- | --- |
| Ball's left–right position | Current plant cover |
| Downhill direction | Direction the lake drifts by itself |
| Valley bottom | State where it rests |
| Ridge | Dividing point between the two outcomes |
| Changing the landscape's shape | Changing the stress |
| Kicking the ball | A sudden shock |

**Where the analogy breaks:** a real ball has momentum and can swing past the bottom, while this "lake ball" only creeps downhill. Height is not a physical altitude. Real lakes also have many variables, not one axis, and nobody can see their landscape directly. It has to be inferred from evidence.

#### Step 3: Abstract (three terms and one rule)

- **Basin of attraction:** all the starting states from which the system drifts, on its own, to the same resting state. It is the whole valley, from ridge to edge.
- **Tipping threshold:** the boundary beyond which the system no longer drifts back. It shows up in two ways. In the *state*, it is the ridge (55% cover under B). In the *stress*, it is the level at which the valley disappears (somewhere between B and C).
- **Resilience:** how large a shock the system can absorb and still return to the same state. On our axis, it is the distance from where the ball rests to the ridge. A low ridge and a shallow valley are the visual signs that the pull back is weak.

With $b$ for the clear resting point, $r$ for the ridge and $D$ for the size of a sudden drop, resilience is $R = b - r$. The lake flips when the drop lands below the ridge:

$$
b - D < r \quad\Longleftrightarrow\quad D > b - r = R
$$

**The invariant:** *a shock moves the ball; stress reshapes the landscape; the state flips when the ball ends up beyond the ridge.*

### 3. First-Principles Mechanism & Misconceptions

#### Why there is a ridge at all

Water plants help keep their own water clear. They hold down sediment, take up nutrients and shelter water fleas that eat algae.

- **Near a valley bottom**, balancing effects win. A small push gets undone.
- **Past the ridge**, a reinforcing feedback wins. Fewer plants mean murkier water, which means even fewer plants.

More phosphorus feeds more algae, so it takes more plant cover to hold the water clear. That **raises the ridge** (20% → 55%). The extra shading also **lowers the clear resting point** (80% → 70%). The two close in on each other. When they meet, the clear valley is gone.

```mermaid
flowchart TD
    S["Slow stress: phosphorus inflow"] -->|reshapes landscape| L["Ridge and resting point move closer"]
    L --> R["Resilience R shrinks"]
    K["Sudden shock: storm"] -->|moves the ball| D["Drop of size D"]
    R --> C["Compare D with R"]
    D --> C
    C -->|"D smaller than R"| Y["Drifts back to clear"]
    C -->|"D larger than R"| N["Drifts on to murky"]
```

The same split separates two ideas that are often confused. A storm is **weather**: it can kick the ball. **Climate** is the long-run statistics of weather. A change in climate can reshape a landscape and can also change how often large kicks arrive. One stormy week is not, by itself, a change in climate.

#### Worked Example: the same storm, twice

The storm removes $D = 20$ points.

| Step | Under A | Under B | Why this step |
| --- | --- | --- | --- |
| 1. Find the start | 80 | 70 | The ball rests at the clear bottom |
| 2. Find the ridge | 20 | 55 | It decides which way the ball rolls |
| 3. Resilience $b - r$ | 60 | 15 | This is the room available |
| 4. Cover after storm | 60 | 50 | The shock moves only the ball |
| 5. Compare with ridge | above | **below** | Position relative to the ridge sets the drift |
| 6. Outcome | returns to 80 | falls to 5 | The lake follows its basin |

#### Misconception: "It looks unchanged, so it is far from its threshold"

**Predict.** A development's impact study says: "Over ten years, cover fell only from 80% to 70%. The lake is stable and can accept more runoff."

> [!question] Before reading on  
> By what percentage did cover fall? By what percentage did resilience fall?

> [!check]- Answer & Why  
> Cover: $(70-80)/80 = -12.5\%$. Resilience: $(15-60)/60 = -75\%$. The visible number is the resting point. Resilience depends on the *gap* between the resting point and the ridge, and the ridge was moving toward it unseen.

**Refute.** Cover lost only one eighth of its value while the lake lost three quarters of its safety margin. Equal steps of stress also gave very unequal results: 2 → 4 t/yr took cover from 80 to 70, but 4 → 6 t/yr took it from 70 to 5. Extending the first step as a straight line would have predicted about 60.

**Repair.** "Looks the same" is evidence about where the ball *is*. A safety claim also needs evidence about where the ridge *is*, such as:

- which past shocks this lake absorbed, at which stress levels;
- what happened in comparable lakes that received more phosphorus;
- controlled tests on enclosed patches: remove some plants and see whether they grow back.

Locating a real ridge is hard and often uncertain. A study that cannot locate it has not shown that the lake is safe.

#### Faded Example: you finish it

> [!question] Stress B+ (4.8 t/yr)  
> The clear resting point is 66% and the ridge is 60%. (1) Find the resilience. (2) Does a 10-point storm flip the lake? (3) Would that storm have flipped it under B?

> [!check]- Answer & Why
>
> 1. $66 - 60 = 6$ points.
> 2. Yes. $66 - 10 = 56$, which is below the ridge at 60 (equivalently, $10 > 6$).
> 3. No. $70 - 10 = 60$, which is above B's ridge at 55.
>
> A previously harmless shock now flips the state. From B to B+, cover fell by under 6% while resilience fell by 60%.

#### Undoing the damage is not a straight road back

Suppose the lake went murky under C, and managers cut phosphorus back to B. The clear valley reappears, but the ball is at 5%, inside B's murky basin, which reaches to 55%. **The lake stays murky.** This is the hysteresis you met in ch07.it01: the current state depends on history, not only on today's stress.

Managers can also kick the ball. Removing small fish lets water fleas increase, algae decline and plants return (a trophic cascade used in reverse). From 5%, the kick must carry cover past 55% under B, but only past 20% under A. Such fish removals have tended to fade where nutrient inflows stayed high, so reshaping the landscape and kicking the ball work best together.

**Boundary conditions for the rule $D > R$:**

- The shock is sudden, and stress stays fixed while it acts.
- The ball starts at the valley bottom. After an earlier knock that has not yet healed, the room left is *current cover − ridge*, which is smaller.
- One state axis is an adequate summary.
- Some systems have only one valley, so this rule has no ridge to use.

### 4. Contrasting Cases

| Feature | Shallow lake | Kelp coast | Non-example: planet cooled by one volcanic eruption |
| --- | --- | --- | --- |
| State | Plant cover | Amount of kelp (large seaweed) | Global surface temperature |
| Two states? | Clear / murky | Kelp forest / bare rock full of sea urchins | No: one, in the simple ch01.it04 picture |
| Slow stress | Phosphorus inflow | Fishing out animals that eat urchins | None needed for this case |
| Sudden shock | Storm strips plants | Storm strips kelp, or urchin numbers surge | Eruption's particles reflect sunlight |
| What holds the state | Plants keep water clear | Kelp shelters urchin predators; bare rock does not | Warmer emits more, cooler emits less |
| Can stress make a once-harmless shock flip it? | Yes | Yes | No ridge in this picture: it drifts back |

**What to notice:** the lake and kelp coast share a structure despite having different organisms: a self-maintaining state, a slow stress and a sudden shock. The eruption is a shock with a clear visible effect (Pinatubo in 1991 cooled the globe by roughly half a degree Celsius for a year or so), yet the temperature came back. **A big visible change does not prove a threshold was crossed, and a small one does not prove you are far from it.**

### 5. Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Explain, without the lake numbers, how a system can survive a shock one year and be flipped by the same shock later while looking almost the same.

> [!check]- Answer & Why  
> Slow stress moves the ridge closer to the resting state, while the resting state itself may shift only a little. Resilience, the gap between them, shrinks. The same shock now carries the system past the ridge, where a reinforcing feedback takes it to the other state. A full answer separates **stress** (reshapes the landscape) from **shock** (moves the ball).

> [!question] 2. Discrimination  
> Label each as mainly a *shock* or a *change in stress*, and say what it acts on: (a) a one-night sewage spill that kills a patch of plants; (b) farm drainage that adds more phosphorus every year from now on; (c) a single volunteer day that replants part of the bed.

> [!check]- Answer & Why  
> (a) Shock: it moves the ball toward the murky side. (The one-off nutrient pulse may briefly affect the landscape too.)  
> (b) Stress: it reshapes the landscape, raising the ridge.  
> (c) A helpful kick: it moves the ball toward the clear side but leaves the landscape as it was. If the ball does not cross the ridge, it rolls back.

> [!question] 3. Novel transfer: a carbon offset  
> A project sells credits for protecting a dry pine forest. It says: "Stored carbon has risen steadily for ten years, so the risk of reversal is low." In this region, hot fires can replace pines with flammable shrubs that burn often enough to stop pine seedlings. Summers have been getting drier. Give a verdict (supported, overstated or unverifiable) and one evidence request.

> [!check]- Answer & Why  
> The **measured past storage** may be supported. The **low reversal risk** claim is *unverifiable* from the evidence given. Rising carbon shows where the ball has been, not how far the ridge now is. Drying is a stress that may be shrinking the pine valley, and a fire is the shock. A credit does not guarantee lasting removal.
>
> Good requests include: fire outcomes in comparable stands under drier conditions (did pines regrow or did shrubs take over?), and how large the buffer reserve is compared with the carbon that a flip would release.

> [!question] 4. Spiral link: the planet's one valley  
> Extra forcing is 4 W/m². Restoring strength is 2 W/m² per °C. Then a reinforcing feedback reduces it to 1. Find the equilibrium warming in both cases and say what happens to the valley. Has a threshold been shown?

> [!check]- Answer & Why  
> $4/2 = 2$ °C, then $4/1 = 4$ °C. Weaker restoring strength means **gentler valley walls**, so the same forcing moves the resting point twice as far. No threshold has been shown: a stronger reinforcing feedback can enlarge the response while there is still a single valley. A ridge requires the reinforcing effect to *overpower* the restoring one over some range of states.

### 6. Retention Anchors

**Primitives**

- **Basin of attraction:** where you start determines where you drift.
- **Tipping threshold:** the ridge in the state, or the stress level where a valley vanishes.
- **Resilience:** how big a shock can be absorbed, roughly the distance to the ridge.

**Causal edges**

- Stress → ridge and resting point move closer → resilience shrinks.
- Shock larger than resilience → ball crosses the ridge → reinforcing feedback → other state.
- Stress lowered again → valley returns, but the ball may still be in the other basin.

**Refuted misconceptions**

- ✗ "It looks unchanged, so it is safe." The resting point and the ridge move differently.
- ✗ "Remove the added stress and it rolls straight back." History matters.
- ✗ "A storm is climate change." A shock and the long-run statistics are different things.

**One question to carry into any assessment:** *"You showed me where the system is. Where is your evidence for how far it can be pushed?"*
