## Reward Loops: Where Dopamine Meets Plasticity

> **[Unverified] This label covers the whole unit.** Cited study results were checked through search excerpts, not full papers. Uncited explanations come from background knowledge, invented examples are marked, and inferences are tagged.

### Advance Organizer

You know that dopamine can signal **reward prediction error**, the gap between the reward you expected and the reward you got. You also know that synapses (the contact points between neurons) can strengthen or weaken. This unit joins those two ideas.

The problem to solve: **a reward arrives after an action. How can the brain change the connections that helped produce that action?**

| Needed first | One-line refresher |
| --- | --- |
| Prediction errors | Better than expected tends to raise dopamine firing briefly, and worse than expected tends to lower it. |
| Adjustable connections | Activity can produce lasting changes in how strongly one neuron influences another. |
| Network claims | A function can depend on several linked areas, so "region X is involved" does not mean "X does it alone." |

> [!question] Readiness check  
> A snack you fully expected arrives exactly as usual. Should you predict a large dopamine burst at the moment it arrives?

> [!check]- Answer & Why  
> No. A fully expected reward carries little prediction error. You may still enjoy it (**liking**), which is a different thing from the teaching signal.

> [!question] Entry Prediction  
> You press a new button and a surprise cookie drops. About one second later, dopamine is released widely. Which connections are most likely to change?
>
> A. Every connection the dopamine reaches, equally  
> B. Mainly connections that were active just before the dopamine arrived  
> C. Only connections in a spot that stores the good feeling

> [!check]- Answer & Why  
> **B.** The dopamine signal is broad, but recent activity marks which connections are ready to change. A would change many unrelated connections. C confuses a teaching signal with a stored feeling.

### Intuition to Formalism

#### Step 1: Two kinds of patient, two kinds of failure

Recall the mirror-drawing case: a person with severe amnesia improved at a skill without remembering the practice.

A later study used a "weather prediction" game. People saw cards, guessed rain or sunshine, and got feedback. The cards predicted the weather only some of the time, so memorizing a single trial did not help much. The study compared people with amnesia with people with Parkinson's disease, a condition that depletes the dopamine supply to deep brain areas involved in action.

| Group | Learning the card game | Remembering the training session |
| --- | --- | --- |
| Amnesia | Learned early on | Impaired |
| Parkinson's disease | Impaired | Preserved |

This double dissociation was taken to show that separate, parallel systems support the two kinds of learning. There is a limit: with longer training, the amnesic patients did fall behind. [scilit](https://scilit.com/publications/56a4249e3f9bfd8a7a37d91ea1abf172)[socsci.uci.edu](https://sites.socsci.uci.edu/~lpearl/courses/readings/ShohamyEtAl2008.pdf)

[Inference] So the two systems are partly separable, but this does not show that each works alone, or that mirror drawing and card guessing use identical circuits.

#### Step 2: A broken headline

Invented for practice: **"Scans show the pleasure center lighting up, proving our app builds happy habits."**

| Headline step | Why it breaks |
| --- | --- |
| "Lighting up" | fMRI measures a delayed blood-oxygen signal, not firing or dopamine directly. |
| "Pleasure center, so pleasure" | This is reverse inference. Activity in a region does not pin down one mental state. |
| "Dopamine areas mean liking" | Wanting, liking, and prediction error are different things. |
| "Builds habits" | One activation map does not show that behavior changed over time. |

> [!question] Checkpoint  
> What would you need to observe to support "builds habits," even without a scanner?

> [!check]- Answer & Why  
> Behavior measured before and after, ideally with random assignment to an active control app. You would also want to know whether the cue now triggers the action when the person no longer wants the result. A brain picture cannot replace these behavioral tests.

#### Step 3: The loop

Three new terms:

- **Basal ganglia:** a group of linked structures deep in the brain that help select actions.
- **Striatum:** the main input station of the basal ganglia.
- **Thalamus:** a relay station that passes signals to and from the cortex.

A **cortex–basal ganglia loop** is a circuit running from cortex to striatum, through basal ganglia output stations, to the thalamus, and back to cortex.

```mermaid
flowchart LR
    C["Cortex: situation and possible actions"] -->|"adjustable synapses"| S["Striatum: input station"]
    S --> O["Basal ganglia output: works like a brake"]
    O -->|"holds back or releases"| T["Thalamus: relay"]
    T -->|"feeds back"| C
    D["Midbrain dopamine neurons"] -.->|"teaching signal"| S
```

The diagram below the terms shows two different jobs. The solid arrows form the route that helps pick an action. The dotted arrow carries a signal that helps adjust that route for next time. The real circuit has more branches than this.

#### Step 4: Worked example

All numbers here are invented. A light comes on, you press a button, and you sometimes get a cookie. Call the strength of the "light → press" connection 50.

| Trial | What happens | Dopamine signal | Why | New strength |
| --- | --- | --- | --- | --- |
| 1 | Surprise cookie | Large burst | Much better than expected | 50 + 8 = 58 |
| 2 | Cookie | Medium burst | Partly expected | 58 + 6 = 64 |
| 3 | Cookie | Smaller burst | Mostly expected | 64 + 4 = 68 |
| 4 | Cookie | Tiny burst | Nearly fully expected | 68 + 2 = 70 |
| 5 | No cookie | Dip | Worse than expected | 70 − 5 = 65 |

A connection that was not active around the press stays unchanged in this model. Notice also that gains shrink as the cookie becomes predictable.

As learning proceeds, the dopamine burst shifts toward the predicting cue, here the light. [Inference] That shift may help earlier events gain influence, which could help bridge longer gaps between action and reward.

> [!question] Faded example: you finish it  
> A "tone → tap" connection starts at 40. Invented changes: surprise reward +10; partly expected reward +6; fully expected reward ___; expected reward missing −4. Fill the blank and give the final strength. What happens to a connection used 30 seconds before the reward?

> [!check]- Answer & Why  
> The blank is about **0**, because there is almost no prediction error. The final strength is 40 + 10 + 6 + 0 − 4 = **52**. In this simple model the connection used 30 seconds earlier does not change, because its recent-activity mark has faded.

#### Step 5: The general rule

**Dopamine-gated synaptic change** means that dopamine helps decide whether a recently active connection is changed, and in which direction.

$$
\text{change in strength} \approx \text{recent activity} \times \text{dopamine signal compared with usual}
$$

This is a word model, not a measured law. If recent activity is zero, the change is zero. If dopamine stays at its usual level, this particular teaching effect is about zero. Bursts tend to favor strengthening and dips weakening, though real synapses do not all follow that simple pattern.

There is direct evidence for a timing window. In mouse brain tissue, dopamine enlarged **spines** (tiny bumps that receive synapses) only when it arrived 0.3 to 2 seconds after input carried by glutamate, a main excitatory neurotransmitter. The tissue came from the nucleus accumbens, part of the striatum. This shows a synaptic mechanism. It does not show that every human habit has a two-second rule. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC4225776)[arxiv](https://arxiv.org/pdf/1801.05219)

#### Step 6: From synapses to habits

**Habit learning** is the gradual process by which a familiar situation comes to trigger an action with less dependence on your current goal.

A useful test is to make the outcome less wanted. For example, let someone eat their fill of the snack, then see whether they still press for it. Continuing suggests habit-like control, while stopping suggests goal-directed control.

Creating this in human experiments is harder than popular accounts suggest. One research team reported five failed attempts to produce inflexible habits through extra training. An earlier positive result by Tricomi and colleagues exists, but later studies have not replicated its key finding. [nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov/29975092/)[link.springer.com](https://link.springer.com/article/10.3758/s13428-026-03099-6)

Outside the lab, one study tracked self-rated automaticity. The often-quoted 66 days was a median modeled estimate from 39 participants whose data fit well, and estimates ranged from 18 to 254 days. It is not a deadline, and it did not measure dopamine or synapses. [thebehavioralscientist](https://thebehavioralscientist.com/articles/how-long-to-form-a-habit)[surrey](https://www.surrey.ac.uk/news/does-it-really-take-66-days-form-habit-we-asked-expert-dr-pippa-lally?googsrc=ai-uk)

### First-Principles Mechanism & Misconceptions

Why does this design make sense?

1. **The problem:** the outcome comes after the activity that led to it.
2. **A local mark:** recently active synapses stay briefly open to change.
3. **A broad signal:** dopamine reports that things went better or worse than expected.
4. **The overlap:** change depends on both the mark and the signal.
5. **The buildup:** repeated small changes can make one response to a cue more likely.

Boundaries matter. This model does not explain all learning, and repetition alone does not guarantee a habit. Attention, sleep, and other chemical signals can also affect what is learned.

> [!question] Predict → Refute → Repair  
> A friend says, "A habit is a pleasant feeling stored in the reward center. No pleasure means no habit." What would this predict if the reward stopped being wanted?

> [!check]- Answer & Why  
> **Predict:** the action should stop as soon as the pleasure is gone.
>
> **Refute:** habit-like behavior is defined by an action continuing with reduced sensitivity to the outcome's current value. Animal experiments have been a major source of evidence for this. Dopamine prediction error is also different from the pleasure reaction.
>
> **Repair:** [Inference] A habit is better described as changed connection strengths across a circuit, which make a cue more likely to release an action. It is not a feeling kept in one spot.

| Tempting idea | Better model |
| --- | --- |
| One region does one job | The action depends on a connected loop, and regions take part in many functions. |
| Dopamine is pleasure | It has a role in teaching and pursuit that is separable from liking. |
| fMRI shows neurons firing | It shows a delayed blood-based signal linked to neural activity. |

### Contrasting Cases

All four scenarios are invented.

| Case | What you observe | Best reading |
| --- | --- | --- |
| **A. Habit-like** | Lee opens an app on seeing its icon, even after its rewards are switched off and Lee knows it. | [Inference] A learned cue response may be involved. One incident cannot establish it. |
| **B. Goal-directed** | Sam stops visiting a coffee stall once Sam no longer wants coffee. | The action tracks the current value of the outcome. |
| **C. Non-example: event memory** | Ana recalls what happened at yesterday's party. | Remembering one event is not gradual cue-action learning. |
| **D. Neighbor: sleep cueing** | A sound paired with one lesson is replayed during sleep, and that lesson is recalled better than an uncued one. | This tests reactivation and consolidation of a memory. It does not show that a habit was installed. |

Case D has a useful control: the uncued lesson. It supports a claim about the cued material. Moving from there to "sleep sounds build any good behavior" changes both the outcome and the kind of learning.

### Exit Check

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> How can a broad dopamine signal change some cortex-to-striatum connections more than others?

> [!check]- Answer & Why  
> Recent activity marks particular synapses. Dopamine arriving soon afterward acts mainly on that marked set. The signal supplies "better or worse than expected," and the activity supplies "which connections."

> [!question] 2. Discrimination  
> Kim practices a phone gesture 500 times but immediately stops when it no longer does anything useful. Has Kim's repetition proved a habit?

> [!check]- Answer & Why  
> No. Kim's action remains sensitive to its outcome, which points to goal-directed control in this test. The gesture may be fast and skilled, but repetition count alone does not show habit-like control.

> [!question] 3. Novel transfer  
> Invented claim: "Our app gives a surprise reward every Sunday for all the exercise you did that week. This directly stamps each workout into your striatum." Judge it.

> [!check]- Answer & Why  
> The direct-stamping mechanism is poorly supported. A reward days later falls far outside the seconds-long window seen in the tissue study. [Inference] The reward could still motivate exercise through memory, planning, or expectation, so this does not show the app is useless. To test the benefit, randomly assign people to it or an active control and measure exercise over time.

> [!question] 4. Spiral link  
> What does the mirror-drawing case add here, and what does it not prove? How does "adjustable synaptic strength" fit in?

> [!check]- Answer & Why  
> Mirror drawing shows that practice can improve performance without memory of the practice. It does not show that the skill is a habit or uses exactly the circuit in this unit. Adjustable strength explains how experience can leave a lasting change without a remembered episode. Dopamine gating is one way such changes can be guided.

### Retention Anchors

**Primitives**

- **Loop:** cortex → striatum → output stations → thalamus → cortex
- **Gate:** recent activity plus a dopamine change guides synaptic change
- **Habit:** a cue-driven action that depends less on the outcome's current value

**Causal chain**

- Action → recently active synapses → unexpected outcome → dopamine change → connection adjustment → altered chance of repeating the action

**Refuted ideas**

- Habit is not a stored pleasant feeling.
- No single "reward center" does the whole job.
- Dopamine is not simply pleasure.
- A bright patch on an fMRI map is neither a dopamine reading nor proof of a habit.
