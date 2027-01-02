## Testing Architecture Myths

### Advance Organizer

You have seen that brain regions specialize, that they work through connected networks, and that a "hub" is a region with unusually many connections. Those ideas now face two famous claims:

1. "I'm a left-brained (logical) person" or "a right-brained (creative) person."
2. "We only use 10% of our brains."

Each contains or borrows something real. Your job is to keep the real part, discard the rest, and name the evidence that separates them.

Two terms come first:

- A **hemisphere** is one half, left or right, of the brain.
- The **corpus callosum** is the thick cable of connections linking the two hemispheres.

> [!question] Entry Prediction  
> Commit to both answers before opening the check.
>
> 1. Core language abilities depend more on the left hemisphere in most people. Does it follow that a person who is good with words is "left-brained"?
> 2. A brain scan picture colors only a few small patches during a task. What do you predict the uncolored parts are doing?

> [!check]- Answer & Why
>
> 1. **No.** The first statement is about *where one ability is handled*. The second is about *which half a person relies on overall*. A person who is good with words could also be using the right side heavily, for words and for everything else.
> 2. **They can be very busy.** The colors usually mark where the signal *differed* between a task and a comparison condition. No color means no difference was detected, which is not the same as no activity.

### Concrete-to-Abstract Model

#### Two strokes (an illustrative pair)

A stroke is damage caused when part of the brain loses its blood supply.

| Ability | Ana: left-side damage | Ben: right-side damage |
| --- | --- | --- |
| Building a spoken sentence | Badly impaired | Largely preserved |
| Noticing things on the left side of space | Largely preserved | Badly impaired |
| Using tone of voice to show feeling | Largely preserved | Impaired: speech sounds flat |

This is a **double dissociation**: each person loses something the other keeps. A single hard-task explanation cannot account for both patterns. Group studies find that serious language loss follows left-side damage far more often, and severe, lasting neglect of one side of space follows right-side damage more often.

That supports **lateralization**: some operations are handled more by one hemisphere than by the other. It is real but **partial**, in three ways:

- **It varies by operation.** Word choice and grammar lean left. Tone of voice and some aspects of getting a speaker's point draw heavily on the right.
- **It varies by person.** One study of healthy adults found right-side language dominance in about 40 of every 1,000 strongly right-handed people, and about 270 of every 1,000 strongly left-handed people. So most left-handers still lean left for language.
- **It is a matter of degree.** "Leans left" does not mean the right side does nothing.

One pattern is much more clear-cut: each hemisphere mainly moves, and receives touch from, the **opposite** side of the body.

#### One task, both sides

```mermaid
flowchart LR
    T["Task: follow a friend's sarcastic story"]
    subgraph LH["Left hemisphere"]
        L1["Words and grammar"]
    end
    subgraph RH["Right hemisphere"]
        R1["Tone of voice and intent"]
    end
    T --> L1
    T --> R1
    L1 <-->|"corpus callosum"| R1
    L1 --> U["You get the joke"]
    R1 --> U
```

The diagram is simplified: each box shows the side that contributes *more*, not the only side involved. Understanding emerges from the exchange between them. This is **specialization without isolation**.

#### From one task to the whole brain

Different tasks recruit different networks. Across the range of things you do, these networks cover the brain. This is **distributed whole-brain use**: no large region has been found to sit permanently idle, although not everything is highly active at the same moment.

> **Invariant:** Specialization belongs to particular operations. It does not sort people into halves, and it does not leave the other tissue unused.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the "right-brained painter"

> **Headline:** "Scan proves artists are right-brained: painter's right side lights up as she sketches."

**Step 1. Find the claim.** It is about a *kind of person*. The evidence is about *one person doing one task*.  
*Why:* this gap is visible before you look at any scan. A single case cannot establish what artists in general do.

**Step 2. Ask what "lights up" means.** fMRI does not record neurons firing. It measures a blood-based signal (BOLD) that follows neural activity after a delay, then compares task with control. BOLD tracks incoming signals and local processing as well as output firing.  
*Why:* the color is a processed difference, several steps away from spikes.

The illustration below shows why the comparison matters.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 230" width="100%" role="img" aria-label="Ten brain patches are active in both tasks, but the map colors only the one patch that differs.">  
<title>Activity versus the colored difference map (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="230" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="14" fill="`#111111`">  
<text x="10" y="24" font-weight="bold">Ten brain patches, illustrative (svg_diagram)</text>  
<text x="10" y="69">Comparison task activity</text>  
<text x="10" y="119">Sketching task activity</text>  
<text x="10" y="169">Map: detected difference</text>  
<text x="10" y="213">An uncolored square in the map means "no detected difference", not "idle".</text>  
</g>  
<g fill="`#7fa8d9`" stroke="`#33567f`">  
<rect x="220" y="50" width="34" height="30" /><rect x="260" y="50" width="34" height="30" /><rect x="300" y="50" width="34" height="30" /><rect x="340" y="50" width="34" height="30" /><rect x="380" y="50" width="34" height="30" /><rect x="420" y="50" width="34" height="30" /><rect x="460" y="50" width="34" height="30" /><rect x="500" y="50" width="34" height="30" /><rect x="540" y="50" width="34" height="30" /><rect x="580" y="50" width="34" height="30" />  
<rect x="220" y="100" width="34" height="30" /><rect x="260" y="100" width="34" height="30" /><rect x="300" y="100" width="34" height="30" /><rect x="340" y="100" width="34" height="30" fill="`#2f5f9e`" /><rect x="380" y="100" width="34" height="30" /><rect x="420" y="100" width="34" height="30" /><rect x="460" y="100" width="34" height="30" /><rect x="500" y="100" width="34" height="30" /><rect x="540" y="100" width="34" height="30" /><rect x="580" y="100" width="34" height="30" />  
</g>  
<g fill="`#ffffff`" stroke="`#777777`">  
<rect x="220" y="150" width="34" height="30" /><rect x="260" y="150" width="34" height="30" /><rect x="300" y="150" width="34" height="30" /><rect x="340" y="150" width="34" height="30" fill="`#f08c2e`" /><rect x="380" y="150" width="34" height="30" /><rect x="420" y="150" width="34" height="30" /><rect x="460" y="150" width="34" height="30" /><rect x="500" y="150" width="34" height="30" /><rect x="540" y="150" width="34" height="30" /><rect x="580" y="150" width="34" height="30" />  
</g>  
</svg>

The top two rows show what the tissue is imagined to be doing. They are not raw scan readings.

**Step 3. Check the comparison.** If the control is "stare at a blank page," the difference includes seeing lines, moving a hand, and planning shapes, not just "creativity." Areas that work equally hard in both conditions drop out of the map.  
*Why:* the control decides what can show up.

**Step 4. Check the left-right comparison.** A map colors only spots that pass a chosen cut-off. A right spot just above it and a left spot just below it can look completely different while being nearly equal.  
*Why:* to claim "more right than left," researchers must compare the two sides directly.

**Step 5. Check the backward step.** "Right side active, therefore creative thinking" is reverse inference. Those areas are reused for many things.

**Step 6. Rewrite.** "In one painter, some right-side areas showed a larger blood-flow signal during sketching than during a comparison task."

#### What the "two types of people" claim ignores

A 2013 study examined brain scans of 1,011 people aged 7 to 29, taken while they lay at rest. It looked at functional connectivity (which signals move together). Particular connection patterns leaned left or right, but people did **not** sort into overall left-network users and right-network users.

Keep the limit in view: this study did not measure creativity or logic. It tested the proposed brain basis of the two types, and did not find it.

#### Faded example: the 10% app

> **Ad:** "During mental math, only 6,000 of 60,000 brain voxels lit up. You use just 10% of your brain. Our app unlocks the rest."

(A voxel is one small 3D block of the scan image. The numbers are invented for practice.)

**Step 1 (done).** The claim moves from one task's map to the brain's total use.

**Step 2 (done).** 6,000 ÷ 60,000 = 10% of voxels passed the cut-off for a task-versus-control difference.

> [!question] Complete Steps 3 to 5  
> 3. What can you say about the other 54,000 voxels?  
> 4. If 90% of the brain really were spare, what should strokes usually do? What actually happens?  
> 5. Rewrite the ad's first two sentences so the evidence supports them.

> [!check]- Answer & Why  
> 3. They showed **no detected difference** between these two conditions. They may be active in both, may change too weakly to pass the cut-off amid measurement noise, or may matter more in other tasks. The map cannot say they are idle.  
> 4. Most damage should then have **no effect**. Instead, damage in most places has some measurable effect, depending on location and size. Some small strokes do go unnoticed, but redundancy and degeneracy (several routes to one function) can explain that without any large unused reserve.  
> 5. "During mental math, 10% of voxels showed a detectably different signal from the comparison task." Nothing here shows that an app can recruit spare tissue.

#### Misconception repair

| Myth | Evidence it ignores | What is true |
| --- | --- | --- |
| People are left-brained logicians or right-brained creatives | Both sides contribute to complex tasks; the 2013 scans found no two overall types | Some operations are lateralized, and people differ in abilities |
| We use only 10% of our brains | Effects of damage; activity and energy use even at rest; what a difference map leaves out | Only part of the brain is strongly active at any one moment |
| Each region is a stand-alone module | Network connections, reuse, effects of cut wiring | Regions specialize while depending on one another |

Two further points help with the 10% claim:

- **Cost.** The brain is about 2% of body weight but uses about 20% of the body's energy at rest. This sits badly with the idea that 90% is dead weight.
- **"More at once" is not better.** Useful processing depends on a *pattern*: some neurons firing while others stay quiet. Abnormally widespread, synchronized firing occurs in seizures.

You can still learn a great deal more than you know now. That possibility does not require any unused 90%.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In three or four sentences, explain why a map coloring 5% of the brain cannot show that the other 95% is unused. Add one line of evidence that does not come from scanning.

> [!check]- Answer & Why  
> A strong answer has this chain: the map shows **differences** between task and control, so activity shared by both cancels out. Only differences that pass a cut-off get color. BOLD is also an indirect blood-based signal, so a blank area is not a measurement of zero firing. Outside scanning, damage to areas left blank on one task's map can still impair abilities, often on other tasks.

> [!question] 2. Judge a new advertisement  
> "Your logical left brain tires out by day. Our overnight audio wakes the sleeping 90%, so your creative right brain absorbs a new language from scratch."  
> Separate what is false, what is unsupported, and what real finding the ad may be borrowing.

> [!check]- Answer & Why
>
> - **False:** a dormant 90% waiting to be woken, and a person's thinking split into a daytime logic half and a night-time creative half. Language itself leans **left** in most people and uses both sides.
> - **Unsupported:** absorbing a new language from scratch overnight. Lab evidence for new learning during sleep is narrow and small, far short of this promise.
> - **Borrowed:** sleeping brains replay recent experience, and targeted memory reactivation (replaying learning-linked sounds during deep sleep) can modestly strengthen **previously learned** material. Strengthening old memories is not the same as learning new ones.

> [!question] 3. Judge a quiz result  
> A 12-question online quiz reports: "You are 70% right-brained." What did it measure, and what did it not measure?

> [!check]- Answer & Why  
> It measured your **answers to 12 questions**, perhaps reflecting preferences or how you see yourself. It did not measure either hemisphere. The percentage has no demonstrated link to brain activity, and preferring art to puzzles would not show which side you rely on. This is a claim-measurement gap.

### Retention Anchors

**Core primitives**

- **Lateralization:** some operations lean on one hemisphere. Real, partial, and variable.
- **Distributed whole-brain use:** networks for different tasks together span the brain.

**Causal edges**

- One-sided damage → some abilities suffer more than others → evidence for lateralized necessity.
- Task minus control → shared activity disappears from the map → blank does not mean idle.
- A task needs several operations → regions on both sides exchange signals → ability emerges from the network.

**Boundary conditions**

- A lateralized **function** does not imply a one-sided **person**.
- "Not all at once" does not imply "never used."
- Redundancy can hide the effect of damage; a hidden effect does not prove spare, useless tissue.
- A group pattern does not tell you how one individual's brain is organized.

**Three questions to ask of any such claim:** Is it about an operation or a whole person? Does blank mean "no activity" or "no detected difference"? What did the study actually measure?
