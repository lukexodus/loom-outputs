## Blood, Not Spikes: The BOLD Signal

### Advance Organizer

**Where this fits.** An activation map shows where the scanner signal differed between a task and a control condition. This unit asks what that signal *is*.

**The problem it solves.** Consider the headline *"Brain scan shows chocolate makes your neurons fire harder."* To judge it, you need to know whether the scanner can see neurons firing at all.

The tool in question is **fMRI** (functional magnetic resonance imaging), a way of using a large magnetic scanner to track changes in the brain while someone does something.

**One refresher from earlier.** Neurons pass "go" (excitatory) and "brake" (inhibitory) messages across synapses of adjustable strength, and a neuron may or may not send out its own spike as a result.

> [!question] Entry Prediction  
> A patch of brain receives a flood of "brake" messages, so its neurons send **fewer** spikes to other areas. Could the fMRI signal there go **up**?
>
> Choose yes or no, and give a reason before reading on.

> [!check]- Answer & Why  
> **Yes, it can.** Braking is work. Brake neurons have to fire, release their chemical messenger, and reset afterward. That work can bring in extra blood, which is what the scanner responds to. It does not *always* go up, and the signal can fall in some cases. The point is that the direction of the signal does not tell you the direction of the outgoing spikes.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete scene

Picture a city block of offices. Calls come in, some saying "do it" and some saying "don't." Staff talk it over. Sometimes they send a courier out to another part of town.

All of this work uses supplies, so supply trucks pull up. Now suppose your only view is a rooftop camera that can see **trucks and nothing else**. A street crowded with trucks suggests the block has been busy. It does not tell you how many couriers left.

<!-- tapestry-visual:start id=ch02.it02.v1 -->
![Busy lit offices, supply trucks in the street, and a courier leaving. A rooftop camera's viewfinder shows only the trucks.](Attachments/ch02_it02_v1.jpg)
*The camera picks up the supplies that follow the work, not the work or the couriers.*
<!-- tapestry-visual:end id=ch02.it02.v1 -->

**How the picture maps.** Lit windows are neural work, trucks are blood, the courier is an outgoing spike, and the camera is the scanner.

**Where it breaks.** An MRI scanner takes no photographs and does not count blood cells like trucks. It responds to a *magnetic* difference in the blood, explained next.

#### Step 2: The real chain

Working neurons use energy. As synapses operate, chemical signals cause nearby blood vessels to widen, and more blood flows in. This is the **blood-flow response to neural activity**.

Blood carries oxygen on **hemoglobin**, a protein in red blood cells. Here is the surprising part: the extra flow usually delivers **much more** oxygen than the area additionally uses.

Hemoglobin that has given up its oxygen is slightly magnetic and disturbs the scanner's signal. Oxygen-carrying hemoglobin barely does. So when fresh blood floods in, the *share* of oxygen-poor hemoglobin drops, there is less disturbance, and the signal rises slightly, often by only a few percent or less.

That is the **BOLD signal**: **b**lood-**o**xygen-**l**evel-**d**ependent.

```mermaid
flowchart TD
    A["Incoming go and brake messages"] --> B["Local processing in the area"]
    B -.->|"may or may not trigger"| S["Outgoing spikes"]
    A --> C["Energy use and chemical signals"]
    B --> C
    S -.->|"also contribute"| C
    C --> D["Nearby blood vessels widen"]
    D --> E["Oxygen delivery rises more than oxygen use"]
    E --> F["Share of oxygen-poor hemoglobin falls"]
    F --> G["BOLD signal rises slightly"]
    G --> H["Task minus control, then a colored map"]
```

#### Worked example: why more oxygen use can still mean less oxygen-poor blood

These are made-up round numbers that show the logic.

| Step | Rest | Active | Why |
| --- | --- | --- | --- |
| Oxygen-carrying units arriving | 100 | 150 | Flow rises 50% |
| Units emptied by the tissue | 40 | 48 | Oxygen use rises 20% |
| Share leaving empty | $40/100 = 40\%$ | $48/150 = 32\%$ | Delivery outpaced use |

The tissue used **more** oxygen, yet the blood leaving it is **less** oxygen-poor. Less magnetic disturbance means a higher BOLD signal.

> [!question] Your turn (faded example)  
> Rest is the same: 100 units arrive and 40 are emptied. In a new task, flow rises 25% and oxygen use rises 5%. What share leaves empty, and which way does BOLD move?

> [!check]- Answer & Why  
> Arriving: $100 \times 1.25 = 125$. Emptied: $40 \times 1.05 = 42$. Share empty: $42/125 = 33.6\%$.
>
> This is below the resting 40%, so BOLD **rises**. What matters here is delivery compared with use. Notice that the scanner never counted a spike anywhere in this calculation.

#### Step 3: The rule

$$
\text{BOLD rise} \neq \text{count of spikes}
$$

A BOLD rise against a control means the blood-oxygen balance shifted in a way **consistent with more processing there**. That processing may be excitatory, inhibitory, or both.

### First-Principles Mechanism & Misconceptions

#### Input and local processing versus output firing

Any brain area does two things worth separating:

- **Input and local processing:** messages arrive, and neurons within the area exchange signals back and forth.
- **Output firing:** spikes travel onward to other areas.

BOLD often tracks the first at least as closely as the second. Synaptic work is a major energy cost, and it happens whether or not the result is a burst of outgoing spikes.

In a well-known 2001 study, Logothetis and colleagues recorded fMRI and electrical activity together in monkeys. BOLD matched a measure that mainly reflects incoming and local signals somewhat better than it matched spiking.

**Boundary condition:** input and output often rise *together*, so BOLD and spiking are frequently related. BOLD is an **indirect clue** about firing, and the two can come apart. How much brake activity contributes to a given signal is still being studied.

#### Misconception 1

> [!question] Predict  
> True or false: "fMRI records neurons firing, and the colored spots are where they fired."

> [!check]- Answer & Why  
> **Refute:** False. The scanner responds to a blood-oxygen change. The colored spots come from comparing that signal between task and control.
>
> **Repair:** "This area's blood-oxygen signal differed between the two conditions." Neurons elsewhere were not necessarily silent. An uncolored area may be equally busy in both conditions, so the difference cancels out.

#### Misconception 2

> [!question] Predict  
> Area X shows a stronger BOLD signal during task A than task B. Are the neurons in X more excited during A?

> [!check]- Answer & Why  
> **Refute:** Not necessarily. More brake activity, more incoming messages that set off few spikes, or more go activity could each accompany a rise.
>
> **Repair:** "X probably had a greater processing demand during A. The scan alone does not say what kind."

#### Misconception 3

> [!question] Predict  
> An area lights up during a task. Does this show it is a self-contained unit doing that job alone?

> [!check]- Answer & Why  
> **Refute:** No. Its signal may largely reflect messages arriving **from other areas**. Cutting those connections can disrupt a function even when the areas themselves are spared.
>
> **Repair:** Read a lit area as one **node** taking part in a network. "Involved" is the safe rung on the claim-strength ladder.

### Contrasting Cases

#### Three kinds of evidence

| Evidence | What is observed | Can you say "these neurons fired more"? | What it is good for |
| --- | --- | --- | --- |
| fMRI shows a BOLD rise | Blood-oxygen change | **No**, not from this alone | Suggesting an area is involved |
| A fine wire in the brain picks up a neuron's pulses | Spikes themselves | **Yes**, for the neurons recorded | Measuring output firing |
| *Non-example of activity measurement:* damage removes one ability and spares another | Behavior after injury | **No**, firing was not measured | Testing whether an area is necessary |

A related trap is *"Scan reveals a dopamine pleasure rush."* Dopamine is one of the brain's chemical messengers. A BOLD signal is not a dopamine reading. Dopamine is also not simply "pleasure": research links it strongly to wanting and to learning from better-than-expected outcomes.

#### Worked claim audit

**Headline:** *"Alarm sounds make your neurons fire harder."*  
**Study:** In a scanner, one patch of cortex showed more BOLD signal during an alarm than during a soft hum.

1. **What was measured?** Blood-oxygen change, so "fire" is already a leap.
2. **Compared with what?** A soft hum. The finding is about the *difference*.
3. **What could produce it?** More incoming messages, more local processing (go or brake), possibly more output spikes.
4. **Fair rewrite:** "This patch was more involved in processing during the alarm than during the hum, as judged by blood oxygen."

#### Faded claim audit

> [!question] Audit this one  
> **Headline:** *"Focus app supercharges your attention neurons."*  
> **Study:** Users were scanned before and after two weeks with the app. One area showed a stronger BOLD signal afterward. There was no comparison group.
>
> Supply: (1) what was measured, (2) one problem with crediting the app, (3) a fair rewrite.

> [!check]- Answer & Why
>
> 1. **Measured:** blood-oxygen signal, not neuron firing.
> 2. **Problem:** with no control group, practice on the scanner task, expectations, or other changes over two weeks are confounds.
> 3. **Rewrite:** "After two weeks that included app use, one area's BOLD signal during the task was higher. The study cannot show the app caused this or that neurons fired more."
>
> "Stronger" also does not mean "better." The claim would need a measured improvement in attention.

### Exit Check (Unassisted Production)

Answer from memory before opening each explanation.

> [!question] 1. Mechanism recall  
> Trace the chain from neural activity to a rise in the scanner signal.

> [!check]- Answer & Why  
> Neural work, especially at synapses → chemical signals widen nearby vessels → oxygen delivery rises more than oxygen use → the share of oxygen-poor hemoglobin falls → it disturbs the magnetic signal less → BOLD rises.
>
> If you wrote "neurons use up oxygen, so the scanner sees less of it," the direction is reversed. The extra delivery more than covers the extra use.

> [!question] 2. Discrimination  
> An area's BOLD signal is higher during a task than during control. Which statement is best supported?
>
> - (a) Its neurons sent more spikes.
> - (b) Its neurons received more "go" messages.
> - (c) The blood-oxygen signal differed, consistent with greater processing of some kind.
> - (d) The area is necessary for the task.

> [!check]- Answer & Why  
> **(c).** Options (a) and (b) name a specific neural event that blood oxygen cannot pin down. Option (d) climbs from "involved" to "necessary," which needs other evidence, such as the effects of damage.

> [!question] 3. Novel transfer  
> *"Naps fire up your memory neurons!"* Volunteers were randomly assigned to nap or stay awake. During a later word-recall test, nappers showed a larger BOLD signal in the hippocampus. Recall scores were not reported. What can you conclude?

> [!check]- Answer & Why  
> Random assignment helps support that napping **changed the BOLD signal** during this test, if the groups were otherwise treated alike. It does not show that neurons fired more or were "more excited," because BOLD is indirect and can reflect braking. It also does not show that memory improved, since no scores were reported. The design can be fair while the headline's wording still outruns the measurement.

> [!question] 4. Spiral link  
> (a) Using what you know about neurons and brake messages, explain how BOLD could rise while output spikes fall.  
> (b) An area lights up in healthy people during a task, yet a patient with damage there still performs it. What does this do to the claim?

> [!check]- Answer & Why  
> **(a)** Brake neurons fire and release messengers at synapses, which takes energy and can trigger extra blood flow. The effect on the receiving neurons is to make them *less* likely to spike.
>
> **(b)** The scan supports "involved." The patient counts against "necessary," although one case needs care: other parts may duplicate the job, or the brain may have reorganized after the injury.

### Retention Anchors

**Primitives**

- **Blood-flow response:** active tissue gets extra blood.
- **BOLD:** a scanner signal that depends on the blood's oxygen balance.
- **Input and local processing vs. output firing:** work done *in* an area is not the same as spikes sent *from* it.

**Causal edges**

- Neural work → vessels widen → delivery outpaces use → less oxygen-poor hemoglobin → BOLD rises.
- Go activity and brake activity can both contribute to that work.

**Refuted misconceptions**

- ✗ "fMRI sees neurons firing." → It detects a blood-based proxy (a stand-in).
- ✗ "More BOLD means more excited neurons." → The kind of processing is not revealed.
- ✗ "A lit area works alone." → Its signal can reflect input from elsewhere.

**One question to carry into any headline:** *Was firing measured, or was it blood?*
