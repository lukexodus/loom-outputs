## Biased Competition: How Goals Tilt the Contest

### Advance Organizer

In ch06.it01 (Missing the Obvious: Selection Under Load), you saw that people can miss things in plain view, because processing capacity is limited and attention selects.

This unit asks **how** the selecting happens. The short version is that sights compete, and your current goal tilts the contest.

| Question | Where it is handled |
| --- | --- |
| Does the brain miss things? | ch06.it01 |
| **How does one sight win over another?** | **This unit** |
| How is information held in mind, and what limits juggling it? | ch06.it03 |

This matters for judging claims, because headlines often promise to locate or strengthen "the brain's attention center."

> [!question] Entry Prediction  
> A nerve cell (neuron) in a sight-processing area of a monkey watches one small patch of the scene. It responds strongly to red.
>
> - A red bar alone in its patch: **40 spikes per second**
> - A green bar alone in its patch: **10 spikes per second**
>
> Now **both** bars sit in the patch, and the monkey is attending somewhere else. What is your guess: about 50, about 40, or about 25?

> [!check]- Answer & Why  
> **About 25.** The green bar does not add to the red one (50), and it is not simply ignored (40). It drags the response **down**, toward what green alone would produce. The two sights are interfering with each other. These are made-up round numbers that follow a pattern recorded in monkeys.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: finding a friend

You are looking for your friend, who wears a **red** jacket. Someone in a **green** jacket stands right beside them. Both send signals into your **visual cortex** (the sight-processing areas of the cortex, mostly toward the back of your head).

#### Step 1: Competition between signals

Many visual neurons watch a patch of the scene large enough to hold both jackets. Such a neuron has only one firing rate to send onward, so it cannot fully report both. This is a small, local bottleneck.

Neurons that favor red and neurons that favor green also press the brake on each other, through inhibitory connections (ch00.it04). **Competition between signals** means that a stronger response to one sight tends to come at the cost of the response to the other.

#### Step 2: The goal arrives

"Find the red jacket" is a goal you hold in mind. Areas in the **frontal** cortex (behind your forehead) and **parietal** cortex (toward the top and back of your head) help carry it. Together they act as a **control network**, meaning a set of connected areas that steer processing elsewhere.

They send signals back to visual areas that give extra support to neurons matching the goal. This is **top-down bias**: "top-down" means coming from your goal, rather than from the sight itself, and "bias" means a head start for one competitor.

```mermaid
flowchart TD
    G["Goal: find the red jacket"] --> C["Control network<br/>(frontal + parietal areas)"]
    S["Scene: red and green jackets side by side"] --> R["Visual neurons favoring RED"]
    S --> N["Visual neurons favoring GREEN"]
    C -->|"extra support (bias)"| R
    R -->|"brake"| N
    N -->|"brake"| R
    R --> W["Red has the stronger say in what is passed onward"]
```

In the diagram below the scene, neither color starts with an advantage from the goal. The bias supplies it, and the mutual braking widens the difference.

#### Step 3: Gain boost and suppression

**Gain** works like a volume knob on a neuron's response. A **gain boost** turns up the neurons carrying the goal-matching sight. **Suppression** turns down the influence of the rival. Suppression here means weaker, not silent.

#### Worked example

Return to the red-preferring neuron: red alone gives 40, green alone gives 10.

Think of the response to both bars as a shared vote. Let $w$ be red's share of the say, so green gets the rest, $1 - w$.

$$
\text{response to both} = w \times 40 + (1 - w) \times 10
$$

| Situation | Red's share $w$ | Calculation | Response | Why |
| --- | --- | --- | --- | --- |
| No goal for either | 0.5 | 20 + 5 | **25** | Equal strength, so an equal say |
| Goal: attend red | 0.8 | 32 + 2 | **34** | Bias favors red, so the response moves toward "red alone" |
| Goal: attend green | 0.2 | 8 + 32 | **40 × 0.2 + 10 × 0.8 = 16** | Bias favors green, so the response moves toward "green alone" |

The scene is identical in all three rows. Only the goal changed.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 170" width="100%" role="img">  
<title>The goal slides the response between the two alone values (svg_diagram)</title>  
<rect x="0" y="0" width="600" height="170" fill="`#ffffff`" />  
<text x="300" y="22" text-anchor="middle" font-size="14" fill="`#111111`">Response to BOTH bars, spikes per second (svg_diagram)</text>  
<line x1="60" y1="95" x2="540" y2="95" stroke="`#111111`" stroke-width="2" />  
<line x1="290" y1="60" x2="170" y2="60" stroke="`#1b7f3a`" stroke-width="3" />  
<polygon points="158,60 172,53 172,67" fill="`#1b7f3a`" />  
<line x1="310" y1="60" x2="430" y2="60" stroke="`#c0262d`" stroke-width="3" />  
<polygon points="442,60 428,53 428,67" fill="`#c0262d`" />  
<text x="225" y="48" text-anchor="middle" font-size="12" fill="`#1b7f3a`">goal: green</text>  
<text x="375" y="48" text-anchor="middle" font-size="12" fill="`#c0262d`">goal: red</text>  
<circle cx="60" cy="95" r="7" fill="`#1b7f3a`" />  
<circle cx="156" cy="95" r="6" fill="`#111111`" />  
<circle cx="300" cy="95" r="6" fill="`#111111`" />  
<circle cx="444" cy="95" r="6" fill="`#111111`" />  
<circle cx="540" cy="95" r="7" fill="`#c0262d`" />  
<text x="60" y="120" text-anchor="middle" font-size="13" fill="`#111111`">10</text>  
<text x="156" y="120" text-anchor="middle" font-size="13" fill="`#111111`">16</text>  
<text x="300" y="120" text-anchor="middle" font-size="13" fill="`#111111`">25</text>  
<text x="444" y="120" text-anchor="middle" font-size="13" fill="`#111111`">34</text>  
<text x="540" y="120" text-anchor="middle" font-size="13" fill="`#111111`">40</text>  
<text x="60" y="142" text-anchor="middle" font-size="12" fill="`#111111`">green alone</text>  
<text x="300" y="142" text-anchor="middle" font-size="12" fill="`#111111`">no goal</text>  
<text x="540" y="142" text-anchor="middle" font-size="12" fill="`#111111`">red alone</text>  
</svg>

#### Faded example

> [!question] Your turn: one step  
> A different neuron prefers upright bars. Upright alone gives 60, flat alone gives 20. Both are in its patch. With no goal, it fires 40. The goal is now "attend the upright bar," giving upright a share of 0.75. What is the response, and which way did it move?

> [!check]- Answer & Why  
> $0.75 \times 60 + 0.25 \times 20 = 45 + 5 = 50$. It moved **up** from 40, toward "upright alone," because the bias gave the preferred bar more of the say.

> [!question] Your turn: the whole chain  
> Same neuron, but now the goal is "attend the flat bar" (upright's share is 0.25). Give the number and explain why attending can make this neuron fire **less**.

> [!check]- Answer & Why  
> $0.25 \times 60 + 0.75 \times 20 = 15 + 15 = 30$. The flat bar now has more of the say, and this neuron responds weakly to flat bars. Attention does not turn every neuron up. It favors the **attended sight**, which can lower the firing of neurons that prefer something else.

#### The invariant rule

> When sights compete for the same neurons, the response lands between what each would produce alone. A goal shifts it toward the attended sight.

The shared-vote formula is a summary of the pattern. It is not a wiring diagram, and real neurons do not follow it exactly.

### First-Principles Mechanism & Misconceptions

#### The causal chain

1. **Limited room:** the same neurons and pathways cannot carry everything in full detail at once.
2. **Rivalry:** inhibitory links let signals weaken one another.
3. **A nudge:** control areas add support to goal-matching neurons.
4. **A snowball:** the supported neurons brake their rivals harder, and are braked less in return.
5. **A winner:** the favored signal has more influence on later areas, such as those that identify objects or guide action.

[Inference] The nudge can be small and still matter, because the rivalry enlarges it. The exact circuitry that delivers the bias is still being worked out.

#### How do we know the control areas cause it?

Seeing frontal activity during attention would only be correlation. Two other kinds of evidence go further.

- **Stimulation:** in monkeys, very weak electrical stimulation of a particular frontal area increased the responses of visual neurons watching the matching location. This shows that a signal from that area **can cause** a boost.
- **Lesion:** some people with damage to the parietal cortex, usually on the right, can report an object on their left when it appears **alone**. When another object appears on their right **at the same time**, they report only the right one.

The lesion result is a revealing dissociation. Seeing one item is preserved, while seeing it against a rival is impaired. One common explanation is that the left item's signal has lost support and now loses the competition.

In humans, fMRI studies also fit the picture. Two nearby pictures shown together produce a weaker signal in visual areas than the same pictures shown one at a time, and attending to one reduces that interference. Remember that fMRI records a **blood-flow response**, not spikes, so this is supporting evidence from a different kind of measurement.

#### Boundary conditions

- **Closeness matters.** Competition is typically strongest when both sights fall within the same neurons' patches.
- **The goal can lose.** A sudden flash or a very bright object can win through its own strength.
- **The bias is momentary.** It changes activity now. It is not the same as a lasting change in synaptic strength.
- **It is not only about location.** A goal can favor a color or a direction of motion as well as a place.

#### Misconception: "one attention center shines a spotlight"

> [!question] Predict  
> If a single attention center at the front of the brain did all the selecting, what should happen after damage **far from the front**, in the parietal cortex? And where should you find the boosting and dampening?

> [!check]- Refute & Repair  
> **The one-center view predicts:** parietal damage should leave attention alone, and the selecting should happen at the front.
>
> **Refute:** parietal damage can disrupt selection between competing items. The boost and suppression also show up in visual areas themselves.
>
> **Repair:** selection **emerges from interaction**. Frontal and parietal areas supply bias, and the competition plays out among visual neurons. These control areas also take part in other jobs, so none of them is a single-purpose "attention module."
>
> **What the spotlight picture gets right:** favoring one place does improve its processing. **Where it breaks:** there is no lone operator aiming a beam, rivals are actively dampened, and you can select by color across the whole scene.

### Contrasting Cases

| Case | Is there a rival? | What tilts the contest? | Verdict |
| --- | --- | --- | --- |
| Searching a shelf for a blue book | Yes, the other books | Your goal (color) | Biased competition with **top-down** bias |
| A phone screen lights up while you read | Yes, the page | The sight's own brightness and suddenness | Competition, tilted mainly by the **sight itself** |
| Parietal damage: one item seen, but one of two missed | Only in the two-item condition | Support is uneven after damage | Competition exposed by a **lesion** |
| **Non-example:** a very faint star you cannot see, even while looking for it in an empty sky | No meaningful rival | Nothing to tilt | The signal is too weak; this failure is **not** explained by competition |
| **Non-example:** after weeks of practice, you spot a certain bird faster | Possibly, but that is not what changed over weeks | Practice | A **lasting change** from learning, which momentary bias alone does not explain |

The test is to ask two questions. Are signals interfering with one another? If so, what is giving one of them the advantage?

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Starting from "find the red jacket," explain how red comes to win. Use all three ideas: competition, top-down bias, and boost with suppression.

> [!check]- Answer & Why  
> The red and green signals weaken each other (**competition**). Frontal and parietal areas hold up the goal by giving extra support to red-matching neurons (**top-down bias**). Those neurons respond more strongly relative to their rivals (**gain boost**), while green's influence is reduced (**suppression**). The braking between them is why a nudge to one side also costs the other.

> [!question] 2. Discrimination  
> Which observation best shows competition? (a) A neuron fires more for a bright bar than a dim one. (b) A neuron's response to its preferred bar drops when a second, non-preferred bar is added to its patch. (c) A neuron fires less during a blank screen.

> [!check]- Answer & Why  
> **(b).** The preferred bar has not changed, yet the response fell because another sight arrived. In (a) and (c) only the strength or presence of the input changes, so no rivalry is needed to explain them.

> [!question] 3. New numbers  
> A neuron gives 50 to shape A alone and 30 to shape B alone. Both are shown, and the goal gives A a share of only 0.2. What is the response? Is the neuron's preferred shape being favored?

> [!check]- Answer & Why  
> $0.2 \times 50 + 0.8 \times 30 = 10 + 24 = 34$. **No.** The goal favors B, so the response sits close to B's value, even though the neuron responds more to A.

> [!question] 4. Novel transfer: judge the headline  
> "Scientists find the brain's attention center: a frontal region lights up when people focus." The study compared fMRI during a focusing task with fMRI during rest. What can you conclude?

> [!check]- Answer & Why  
> A supportable version is: "This frontal region showed a stronger blood-flow response during this task than during rest, so it may be **involved**."
>
> - The "light" is a task-minus-control map of blood flow, not a direct recording of neurons firing.
> - Rest differs from the task in many ways (looking, deciding, responding), so the difference may not be due to focusing. That is a confound.
> - "Involved" is not "necessary," "sufficient," or "the only center."
> - The region may do many jobs, and selection depends on frontal, parietal, and sensory areas interacting.
>
> The headline also invites a risky next step, **reverse inference**: "this region lit up in a new study, so those people were paying attention."

> [!question] 5. Spiral link: brakes and adjustable connections (ch00.it04)  
> A friend says, "Attending to red strengthens the red synapses, which is why red wins." Correct this.

> [!check]- Answer & Why  
> Attention's bias is a change in **activity** right now: added support for some neurons, with braking on their rivals. It can flip to green a moment later. Lasting strengthening of synapses is a different process (such as long-term potentiation). Attention can help **gate** which experiences lead to lasting change, but the momentary boost is not itself proof that any connection was strengthened.

> [!question] 6. Spiral link: many-to-many (ch04.it02)  
> Parietal damage can disrupt selection. Does it follow that "the parietal cortex is the attention region"?

> [!check]- Answer & Why  
> **No.** The damage shows that an intact parietal cortex matters for this ability in those patients. It does not show that the parietal cortex is sufficient, that it acts alone, or that it does only this. One job draws on many regions, and one region serves many jobs. Damage can also disturb connected areas that were not directly injured.

### Retention Anchors

**Primitives**

- **Competition:** signals weaken each other's influence.
- **Top-down bias:** a goal, carried by frontal and parietal areas, supports matching signals.
- **Boost and suppression:** the favored signal gains influence and the rival loses it.

**Causal edges**

- Limited room → competition
- Goal → control network → bias in sensory areas
- Bias + mutual braking → one signal dominates
- Strong or sudden sight → can win despite the goal

**Refuted**

- ~~One attention center shines a spotlight.~~ Selection emerges from interacting areas.
- ~~Each brain region is an isolated single-job module.~~ Control areas share this job and have others.
- ~~fMRI shows neurons firing.~~ It shows a blood-flow response.
- ~~Attention turns every neuron up.~~ Some responses fall when the goal favors another sight.

**One-line model:** sights compete, goals tilt, and the tilt is spread across a network.
