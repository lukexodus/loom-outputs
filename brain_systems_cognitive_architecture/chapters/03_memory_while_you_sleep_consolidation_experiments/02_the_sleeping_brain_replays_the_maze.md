## The Sleeping Brain Replays the Maze

### Advance Organizer

**Where you are.** In the last unit, you compared two accounts of why sleep helps memory. The **interference account** says sleep shields a memory from new input. The **active-consolidation account** says the sleeping brain does something to the memory itself.

**One refresher.** A neuron sends brief electrical pulses called spikes, and its firing rate is how often it sends them.

**The problem this unit solves.** If the sleeping brain does work on a memory, what is that work, and how could anyone show that it matters? You will learn to read one of the sharpest kinds of test: interrupt a specific brain event, then compare with an interruption that misses it.

> [!question] Entry Prediction  
> Two groups of rats learn the same maze. After training each day they rest and sleep, and their brains produce many very brief bursts of activity.
>
> - **Group A** gets a small electrical pulse the moment each burst starts, cutting it short.
> - **Group B** gets the same kind of pulse, equally often, but just *after* each burst.
>
> Which group remembers the maze better in the following days: A, B, or neither? Write one sentence saying why.

> [!check]- Answer & Why  
> **Group B does better.** Both groups are disturbed by pulses, but only Group A loses the bursts. If the pulses alone were the problem, both groups would suffer alike.
>
> If you answered "neither, because they both slept," you were treating sleep as one uniform block. What matters here is *what happens inside* the sleep.

### Concrete-to-Abstract Model

#### Step 1: The concrete case

A rat runs along a maze track. In its **hippocampus**, certain neurons each fire mainly when the rat is at one particular spot. Call four of them W, X, Y and Z. As the rat runs, they fire in that order.

Later the rat falls asleep. Electrodes in the hippocampus pick up W, X, Y, Z firing in that order again, although the rat is lying still.

#### Step 2: Sleep is not one state

Sleep cycles through **sleep stages**, identified largely from electrical recordings. Two matter most here (there are also lighter stages).

| Feature | Deep slow-wave sleep | REM (rapid eye movement) sleep |
| --- | --- | --- |
| Electrical recording | Large, slow waves | Faster, smaller waves, closer to waking |
| Body | Still, some muscle tone | Eyes dart, most body muscles go slack |
| Dreaming | Can occur, often less vivid | Vivid dreams are common |
| In a typical human night | More in the first half | More in the second half |
| The bursts in this unit | Frequent | Largely absent |

Neurons keep firing in both stages.

#### Step 3: The burst and what it carries

A **sharp-wave ripple** is a brief event in the hippocampus, usually around a tenth of a second or less. Many neurons fire together, and the electrode records a very fast wiggle (roughly 150 to 250 cycles per second in rats). Ripples occur in deep slow-wave sleep and also in quiet, awake rest.

**Neural replay** is the re-occurrence, during sleep or rest, of a firing pattern that appeared during earlier behaviour. Much of it is packed into ripples, and it runs fast.

$$
\text{speed-up} = \frac{\text{time taken while running}}{\text{time taken during replay}}
$$

If W to Z took 3 seconds on the track and 0.15 seconds in sleep, the speed-up is $3 / 0.15 = 20$ times.

A ripple is the **burst**. Replay is the **pattern** that may be inside it. They are related, but they are not the same thing.

*Why not use fMRI?* fMRI measures a slow blood-oxygen response, not spikes, and that response unfolds over seconds. It cannot resolve the order of firing inside a tenth of a second, so these experiments use implanted electrodes.

#### Step 4: The structure

```mermaid
flowchart TD
    A["Running: neurons W, X, Y, Z fire in order"] --> B["Later: rest and deep slow-wave sleep"]
    B --> C["Sharp-wave ripple (brief burst)"]
    C --> D["Replay: W, X, Y, Z again, much faster"]
    D -.->|"proposed"| E["Better maze memory"]
    P["Pulse ON the ripple"] -->|"cuts it short"| C
    Q["Same pulse AFTER the ripple"] -.->|"misses it"| C
```

The illustration below shows the key comparison. Read it left to right as time passing.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 290" width="100%" role="img" aria-label="Two timelines with equal numbers of pulses. In group A each pulse cuts a ripple short. In group B each pulse arrives after the ripple has finished.">  
 <title>Same pulses, different timing (svg_diagram)</title>  
 <text x="20" y="24" font-size="16" font-weight="bold" fill="currentColor">Same pulses, different timing (svg_diagram)</text>  
 <text x="20" y="58" font-size="14" fill="currentColor">Group A: pulse lands ON the ripple</text>  
 <line x1="30" y1="105" x2="110" y2="105" stroke="currentColor" stroke-width="1" />  
 <line x1="158" y1="105" x2="280" y2="105" stroke="currentColor" stroke-width="1" />  
 <line x1="328" y1="105" x2="450" y2="105" stroke="currentColor" stroke-width="1" />  
 <line x1="498" y1="105" x2="610" y2="105" stroke="currentColor" stroke-width="1" />  
 <polyline points="110,105 114,97 118,113 122,87 126,123" fill="none" stroke="`#2f80ed`" stroke-width="2" />  
 <polyline points="280,105 284,97 288,113 292,87 296,123" fill="none" stroke="`#2f80ed`" stroke-width="2" />  
 <polyline points="450,105 454,97 458,113 462,87 466,123" fill="none" stroke="`#2f80ed`" stroke-width="2" />  
 <line x1="127" y1="105" x2="158" y2="105" stroke="`#2f80ed`" stroke-width="2" stroke-dasharray="3 4" />  
 <line x1="297" y1="105" x2="328" y2="105" stroke="`#2f80ed`" stroke-width="2" stroke-dasharray="3 4" />  
 <line x1="467" y1="105" x2="498" y2="105" stroke="`#2f80ed`" stroke-width="2" stroke-dasharray="3 4" />  
 <line x1="127" y1="72" x2="127" y2="135" stroke="`#e8590c`" stroke-width="4" />  
 <line x1="297" y1="72" x2="297" y2="135" stroke="`#e8590c`" stroke-width="4" />  
 <line x1="467" y1="72" x2="467" y2="135" stroke="`#e8590c`" stroke-width="4" />  
 <text x="20" y="170" font-size="14" fill="currentColor">Group B: pulse arrives AFTER the ripple</text>  
 <line x1="30" y1="217" x2="610" y2="217" stroke="currentColor" stroke-width="1" />  
 <polyline points="110,217 114,209 118,225 122,199 126,235 130,193 134,241 138,197 142,235 146,205 150,227 154,213 158,217" fill="none" stroke="`#2f80ed`" stroke-width="2" />  
 <polyline points="280,217 284,209 288,225 292,199 296,235 300,193 304,241 308,197 312,235 316,205 320,227 324,213 328,217" fill="none" stroke="`#2f80ed`" stroke-width="2" />  
 <polyline points="450,217 454,209 458,225 462,199 466,235 470,193 474,241 478,197 482,235 486,205 490,227 494,213 498,217" fill="none" stroke="`#2f80ed`" stroke-width="2" />  
 <line x1="194" y1="184" x2="194" y2="247" stroke="`#e8590c`" stroke-width="4" />  
 <line x1="364" y1="184" x2="364" y2="247" stroke="`#e8590c`" stroke-width="4" />  
 <line x1="534" y1="184" x2="534" y2="247" stroke="`#e8590c`" stroke-width="4" />  
 <text x="20" y="276" font-size="13" fill="currentColor">Blue: ripple (dashed = lost). Orange: pulse. Schematic, not to scale.</text>  
</svg>

**The invariant.** When two groups differ only in *when* the pulse arrives, a difference in memory points to what was happening at that moment.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the ripple-interruption experiment

Girardeau and colleagues (2009) trained rats daily, for about two weeks, on an eight-armed maze in which the same three arms always held food. After each session the rats spent an hour resting and sleeping while a computer watched for ripples.

| Step | What you find | Why it matters |
| --- | --- | --- |
| 1. What was changed? | Test rats got a pulse as soon as a ripple was detected. Control rats got it after a short random delay of about 80 to 120 milliseconds (thousandths of a second). | Timing is the intended difference. |
| 2. What was matched? | Maze, training, rest period, implanted hardware and kind of pulse, triggered once per detected ripple. | Surgery, jolts and disturbance cannot easily explain a gap between groups. |
| 3. What happened? | Test rats learned the maze less well. Control rats learned about as well as rats without implants. | Pulses alone did little harm. Pulses that hit ripples did. |
| 4. Which claim rung? | Normal ripple-time activity is **necessary for normal learning** of this task. | It does not show that ripples are *sufficient*: nobody added ripples and got better memory here. |
| 5. What about sleep theories? | Both groups had a rest period without maze training, yet they differed. | Shielding from new input cannot by itself explain the gap. This supports active consolidation, without ruling out that shielding also helps. |

This is the fair-test logic from Chapter 0: to say what caused a difference, make the groups alike in everything except the thing you are testing.

**One limit to keep.** The pulses disrupted *ripples*, along with whatever firing they contained. That replayed order is the ingredient that helps is a well-supported `[Inference]`, but this design did not scramble the order while leaving the burst intact.

#### Faded step: repair a weaker study

> [!question] Fill in the blanks  
> A second lab interrupts ripples in one group of rats. Its control group has the same implants but receives **no pulses at all**. The pulsed group learns the maze worse. The lab announces: "Ripples are needed for memory."
>
> 1. The two groups differ in ______ and also in ______.
> 2. A different explanation for the result is ______.
> 3. The repaired control group should receive ______.

> [!check]- Answer & Why
>
> 1. The groups differ in **whether ripples are disrupted** and also in **whether the brain is pulsed at all**.
> 2. The pulses themselves could harm memory, for example by disturbing sleep or irritating the rat, whether or not they touch a ripple. That is a confound.
> 3. **The same number and strength of pulses, timed to miss the ripples.**
>
> An untouched group is still informative as a baseline, but it cannot separate "lost ripples" from "got zapped."

#### Misconception repair

**"The brain switches off during sleep."** It does not. In deep sleep, large groups of neurons fire and fall quiet in coordinated rhythms, and ripples are bursts of intense firing. In REM, the electrical recording looks much closer to waking. What drops is much of your responsiveness to the outside world, which is different from the neurons stopping.

**"Replay is a literal video rerun of the day."** Replay is a pattern of spikes in some neurons, detected statistically. It contains no pictures. It differs from a video in several ways:

- It is usually **compressed** in time during ripples.
- It comes in **fragments**, not one continuous day.
- It can run in **reverse** order, which has been observed especially during awake rest.
- It can join pieces into paths the rat **did not travel** in that exact sequence.

Replay is also not the same thing as dreaming. A rat cannot report a dream, and a replay recording does not tell you what anything felt like.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the control  
> Without looking back, predict the later maze memory of rats whose ripples are hit versus rats pulsed equally often between ripples. Then explain in two or three sentences why the second group is needed.

> [!check]- Answer & Why  
> **Prediction:** rats whose ripples are hit learn or remember the maze worse. Rats pulsed between ripples do close to normally.
>
> **Why the control isolates the bursts:** both groups have the implant, the pulses and the disturbance they cause. The intended difference is whether a pulse lands on a ripple, so the memory gap can be traced to disrupting what happens during ripples. "The rats were zapped" cannot explain it, because both groups were.
>
> A complete answer names what is **matched** as well as what differs.

> [!question] 2. A spoiled comparison  
> In a new study, the ripple-hit group remembers worse than the delayed-pulse group. The recordings also show that the ripple-hit rats got **40% less sleep**. What can you conclude about ripples, and what would you ask for next?

> [!check]- Answer & Why  
> You cannot cleanly attribute the gap to ripples. The groups now differ in **two** ways: ripple disruption and amount of sleep. Delayed pulses were meant to match the disturbance, and the sleep figures show that the match failed.
>
> Ask for a version in which both groups get equal sleep, with the stages measured, and the pulses still differ in timing. This does not show that ripples are unimportant. It shows that *this* study cannot settle it.

> [!question] 3. Judge the headline  
> "Your brain switches off at night and replays your whole day like a recording, so a good sleep locks in everything you saw." Identify two parts that go beyond the evidence in this unit.

> [!check]- Answer & Why  
> Any two of these:
>
> - **"Switches off":** neurons stay active, and replay itself requires firing.
> - **"Whole day like a recording":** replay is partial, usually compressed and sometimes reordered.
> - **"Locks in everything":** showing that disrupting ripples hurts maze learning is a claim about necessity in one task. It does not show that sleep preserves every experience.
> - **"Your" brain:** the causal experiment here was in rats. Direct recordings in people are much rarer and come mostly from patients with electrodes implanted for medical reasons.
>
> A fair rewrite: "During sleep and rest, the hippocampus can reactivate some recent activity patterns, and in rats, disrupting the bursts that carry much of this impairs maze learning."

### Retention Anchors

**Core primitives**

- **Sleep stages:** distinct states, including deep slow-wave sleep (large slow waves) and REM (more wake-like activity, vivid dreams common).
- **Sharp-wave ripple:** a very brief, fast burst of coordinated hippocampal firing.
- **Neural replay:** an earlier firing pattern occurring again during sleep or rest, often sped up.

**Causal edges**

- Behaviour produces a firing pattern, which can recur during later ripples.
- A pulse on the ripple cuts it short, and maze learning suffers.
- An equally frequent pulse after the ripple spares it, and learning stays near normal.

**Boundary conditions**

- Disrupting ripples tests necessity, not sufficiency.
- It targets the burst, so the role of replayed order is an inference.
- One task in rats does not establish a rule for every memory or for people.
- A timing control works only if the groups really are matched on everything else, including sleep.
