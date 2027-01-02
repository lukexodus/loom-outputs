## Two Roads from the Eyes

### Advance Organizer

**Place in the map.** Lesions showed *that* some abilities can break separately. This unit shows *where* one such split lies, in seeing.

**Problem it solves.** Claims such as "scientists found the brain's seeing center" treat vision as one job done in one place. You will learn to ask two better questions: *seeing for what output?* and *what would damage here leave intact?*

**Refreshers**

- **Double dissociation:** one patient loses ability A but keeps B, and another loses B but keeps A. Task difficulty alone cannot explain both, so A and B depend on at least partly different machinery.
- **Many routes at once:** a system can process in parallel routes that may share bottlenecks, back each other up, or feed signals back and forth.

> [!question] Entry Prediction  
> After brain damage, a woman cannot say whether a slot is upright, flat, or tilted. You hand her a card and ask her to post it through the slot.
>
> Will her card angle be (a) random, (b) accurate, or (c) accurate only if she first names the angle? Commit to one, with a one-sentence reason.

> [!check]- Answer & Why  
> **(b).** A well-studied patient known as DF could not reliably report the slot's angle, yet turned the card correctly as she posted it.
>
> Choosing (a) or (c) assumes that one "seeing" process must finish before any action can use it. DF shows that seeing in order to *report* and seeing in order to *act* can come apart.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two opposite losses

| Task with the same slot | Patient 1 (DF) | Patient 2 (reaching problem) |
| --- | --- | --- |
| Report the slot's angle | Poor | Largely intact |
| Post a card or hand through it | Largely accurate | Poor |
| Main damage | Lower side of the cortex, toward the back | Upper rear of the cortex |

Patient 2 stands for a type of patient. Their reaching errors are often clearest when the target is off to the side of where they are looking.

#### Representational: one fork in the road

Visual signals from the eyes reach the **first visual area** of the cortex, at the back of the head. From there, two major routes lead onward.

```mermaid
flowchart LR
    E["Eyes"] --> F["First visual area<br/>(back of head)"]
    F --> D["Dorsal pathway<br/>(upper route)"]
    F --> V["Ventral pathway<br/>(lower route)"]
    D --> A["Guide action:<br/>reach, turn, grip"]
    V --> I["Identify:<br/>name, describe, match"]
    D <-->|"cross-talk"| V
    X1["Patient 1 damage"] -.-> V
    X2["Patient 2 damage"] -.-> D
```

The illustration below places these routes in the head. The **first visual area** sits at the back. The **dorsal** route climbs toward the top, the **ventral** route runs forward along the lower side, and **cross-talk links** join them.

<!-- tapestry-visual:start id=ch04.it01.v1 -->
![Side view of a head. From the back of the brain, one arrow goes up and another goes forward along the lower side, with short two-way links between them.](Attachments/ch04_it01_v1.jpg)
*Two linked routes: the upper one guides action, the lower one identifies.*
<!-- tapestry-visual:end id=ch04.it01.v1 -->

"Two roads" is only a picture. Unlike two separate highways, these routes have many connections between them, and signals travel both forward and back.

#### Abstract: the rule

- **Regional specialization:** different brain regions contribute more to some jobs than to others, so damage in different places produces different patterns of loss.
- **Ventral (identify) pathway:** the lower route, mainly serving recognition of *what* something is and conscious report of its shape and angle. *Ventral* means toward the belly side.
- **Dorsal (guide action) pathway:** the upper route, mainly serving moment-to-moment control of movements toward things. *Dorsal* means toward the back or top side, as in a shark's dorsal fin. You may also see it called the "where" pathway.

> **Invariant:** Damage mainly to one route mostly impairs the outputs that depend on that route and mostly spares outputs the other can support. A task that needs information from both can suffer after damage to either.

#### Worked Example: lower-route damage and a mug

**Case:** damage is mainly in the ventral pathway. Predict three tasks: name the mug's shape, fit the fingers to its width while reaching, and choose the right part to hold an unfamiliar-looking tool.

| Step | Decision | Causal reason |
| --- | --- | --- |
| 1. Locate | Ventral is damaged; dorsal is relatively spared | Location determines which processing is disrupted |
| 2. Naming the shape | Likely **impaired** | The output is identification |
| 3. Fitting the grip | Likely **mostly spared** | The output is movement toward a visible object |
| 4. Using the tool's correct part | **At risk** | The hand can be guided, but choosing *which part* depends on knowing what the object is |
| 5. State the limit | "Mostly spared," never "normal" | Real damage is rarely confined neatly, and the routes interact |

#### Faded Example: your turn

> [!question] Upper-route damage  
> Damage is mainly in the dorsal pathway. A fork lies off to one side of where the patient is looking.
>
> - Step 1 (given): dorsal is damaged; ventral is relatively spared.
> - Step 2 (given): saying "that is a fork" is likely mostly spared.
> - **Step 3:** predict what happens when the patient reaches for it, and why.
> - **Step 4:** the patient knows which end is the handle. Does that guarantee a good grab? Why?

> [!check]- Answer & Why  
> **Step 3:** the reach is likely to be inaccurate, with the hand missing or poorly turned, because guiding movement depends heavily on the damaged route.
>
> **Step 4:** no. Knowing *which part* to grab is different from steering the hand *to* that part. A successful grab needs both, so intact identification cannot fully replace damaged guidance.

### First-Principles Mechanism & Misconceptions

#### Why would the labor divide?

The leading account is that the two outputs need different things from the same incoming light.

- **Identifying** needs a description that stays useful across changes in view: a mug is still a mug when it is farther away or turned around.
- **Guiding a hand** needs the object's exact position, size, and angle relative to your body *now*, and these change whenever you or the object moves.

Neurons in both routes pass spikes through excitatory and inhibitory synapses. The difference is not a special "naming neuron" or "grabbing neuron" type. It lies largely in which inputs each region receives and where its outputs go.

The causal chain is: **different demands → partly different processing routes → damage in different places → different losses.**

#### Misconception: "The pathways are sealed pipelines"

> [!question] Predict  
> If the pathways never exchanged information, DF's spared dorsal route should let her pick up tools exactly as anyone else would. What could go wrong?

> [!check]- Answer & Why  
> She could shape her hand well around a tool yet grab the wrong end. Testing found that DF often did not pick tools up by the part suited to using them. Good action needs more than good aim.

**Refute.** Skilled action often combines object identity with movement control. DF's accurate actions also got much worse when she had to wait a few seconds after the object was hidden, which suggests that acting from a remembered view draws on the lower route. Animal studies that trace nerve connections also find links between regions of the two routes.

**Repair.** The routes are **separable enough to be damaged differently**, but **linked enough to cooperate**. A double dissociation supports partly different machinery. It does not show zero communication.

#### Boundary conditions

- **Spared does not mean normal.** DF's success was weaker for more complicated shapes, such as a T-shaped slot, than for a simple slot.
- **The split is debated in detail.** A 2012 study found that DF's accurate grip size depended on being able to touch the object. Researchers have disputed how much this weakens the original interpretation.
- **Patients are imperfect natural experiments.** Damage varies, can disrupt connected areas, and may be followed by reorganization.
- **Necessary is not sufficient.** Losing an ability after damage suggests the area is needed for it. It does not show that the area can perform it alone.

### Contrasting Cases

| Case | Identify | Guide action | Judgment |
| --- | --- | --- | --- |
| **A.** Cannot match a tilted line, but turns an envelope correctly into a mailbox | Impaired | Mostly spared | Fits mainly ventral damage |
| **B.** Describes a pen's angle, but misreaches for it off to the side | Mostly spared | Impaired | Fits mainly dorsal damage |
| **C.** A healthy person picks up a hot pot by its handle | Works | Works | Both routes contribute and share information |
| **Non-example.** Severe eye damage makes someone unable to name *or* locate objects by sight | Impaired | Impaired | Damage occurs before the fork, so this reveals no route split |

#### Headline check

**"Scan finds the brain's object-recognition center."** Suppose the study shows a stronger fMRI signal in lower-side cortex during object naming than during a control task.

- **Measurement:** fMRI records a blood-flow-related (BOLD) signal, not neural firing directly.
- **Supported claim:** the region is *involved* in something that differs between the two tasks.
- **Added support:** matching lesion evidence would suggest it is *necessary* for some part of recognition.
- **Unsupported:** that it is *sufficient*, works alone, or is the only region involved.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain how someone could fail to report a slot's angle but still post a card through it.

> [!check]- Answer & Why  
> Reporting depends heavily on the ventral (identify) pathway, while guiding the card depends heavily on the dorsal (action) pathway. Damage mainly to the ventral route can disrupt the report while leaving much of the movement control available. A complete answer names both the outputs and the routes.

> [!question] 2. Discrimination  
> Patient R names objects well but reaches past them. Patient S names them poorly but grasps simple blocks well. Patient T does poorly at both. What can you infer about each?

> [!check]- Answer & Why
>
> - **R:** the pattern fits mainly dorsal damage.
> - **S:** the pattern fits mainly ventral damage.
> - **T:** the route cannot be identified from this alone. Both routes, the shared input before the fork, or another problem affecting both tasks could be responsible.
>
> R and S together form a double dissociation. T alone does not separate the abilities.

> [!question] 3. Novel transfer  
> A researcher uses TMS to temporarily disrupt part of the upper-rear cortex. Reaching toward off-center screwdrivers gets worse, but naming them does not. A headline says: "This spot is the brain's complete grabbing system." What is supported?

> [!check]- Answer & Why  
> The result supports a causal contribution of that spot to accurate reaching under the tested conditions, consistent with the dorsal pathway's role. "Complete" is unsupported: disrupting something shows it was needed, not that it is sufficient. Successful grabbing also depends on visual input, movement systems, and sometimes knowledge of the object's identity. Unchanged naming on one test does not prove all identification is unaffected.

> [!question] 4. Spiral link: double dissociation  
> Why is the pair of opposite patients stronger than DF alone? What does even the pair fail to prove?

> [!check]- Answer & Why  
> With DF alone, reporting might simply be harder than posting, so mild general damage could affect only reporting. The opposite pattern in another patient rules out that one-direction difficulty explanation. The pair still does not prove that the routes are fully independent, that each region is sufficient, or that healthy routes never exchange information.

### Retention Anchors

**Primitives**

- **Regional specialization:** regions differ in what they contribute most.
- **Ventral:** lower route, identify.
- **Dorsal:** upper route, guide action.

**Causal edges**

- Mainly ventral damage → identification suffers; much visually guided action can remain.
- Mainly dorsal damage → action guidance suffers; much identification can remain.
- Identity plus guidance → appropriate use of an object.
- Opposite patient patterns → partly different machinery.

**Refuted**

- "Vision is one process in one place."
- "The two pathways are sealed pipelines."
- "A spared ability is a normal ability."
- "A bright fMRI region is a self-sufficient center that has been directly seen firing."
