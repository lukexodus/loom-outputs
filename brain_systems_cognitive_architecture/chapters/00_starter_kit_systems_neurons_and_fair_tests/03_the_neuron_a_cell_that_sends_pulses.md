## The Neuron: A Cell That Sends Pulses

### Advance Organizer

**Where you are:** Chapter 0, unit 3 of 46. In *Parts, Links, and What a System Does*, you saw that a system's behaviour comes from its components (nodes), its connections (links), and how they interact.

**What this unit adds:** the brain's version of a node and a link.

**The problem it solves:** headlines say neurons "fire harder" or a "pleasure chemical floods the brain". To judge such claims, you need to know what one cell can actually send, and how it sends it.

| New idea | Plain meaning |
| --- | --- |
| **Neuron** | A cell specialised for receiving and passing on signals |
| **Spike** and **firing rate** | A brief electrical pulse, and how many pulses occur per second |
| **Synapse** and **neurotransmitter** | A meeting point between cells, and the chemical that carries the message there |

> [!question] Entry Prediction  
> You rest a fingertip lightly on a table, then press hard. A nerve cell in your fingertip reports the touch using brief electrical pulses. What mainly changes when you press harder?
>
> - **A.** Each pulse gets bigger.
> - **B.** The pulses come more often.
> - **C.** Each pulse travels faster.
>
> Pick one and say why before opening the answer.

> [!check]- Answer & Why  
> **B.** The pulses from that cell stay about the same size, but more of them arrive each second. Pressing harder also tends to bring *more* nerve cells into action.
>
> **Why not A?** The size of a pulse is set by the cell that makes it, not by how hard you press.
>
> **Why not C?** A pulse's speed depends mainly on the physical build of the fibre carrying it, not on the strength of the touch.

### Concrete-to-Abstract Model

#### 1. A concrete case: hanging weights on a frog muscle

In 1926, Edgar Adrian and Yngve Zotterman recorded signals from a single sensory nerve fibre attached to a stretch detector in a frog muscle. They stretched the muscle with different weights.

With a heavier weight, the pulses **did not grow**. They came **more often**.

The picture below shows this pattern. Its numbers are made up for easy counting and are not the original measurements.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 245" width="100%" role="img" aria-label="Light press gives 5 spikes and heavy press gives 15 spikes in half a second, all the same height (svg_diagram)">  
<title>Same spike height, different firing rate (svg_diagram)</title>  
<g fill="currentColor" font-family="sans-serif" font-size="14">  
<text x="8" y="58">Light press</text>  
<text x="8" y="77">5 spikes</text>  
<text x="8" y="158">Heavy press</text>  
<text x="8" y="177">15 spikes</text>  
<text x="290" y="232">time: half a second →</text>  
</g>  
<g stroke="currentColor" fill="none">  
<path d="M120 80H625 M120 180H625" stroke-width="1.5" />  
<path d="M120 30H625 M120 130H625" stroke-width="1" stroke-dasharray="4 5" opacity="0.5" />  
<path d="M170 80V30 M270 80V30 M370 80V30 M470 80V30 M570 80V30" stroke-width="3" />  
<path d="M137 180V130 M170 180V130 M204 180V130 M237 180V130 M270 180V130 M304 180V130 M337 180V130 M370 180V130 M404 180V130 M437 180V130 M470 180V130 M504 180V130 M537 180V130 M570 180V130 M604 180V130" stroke-width="3" />  
<path d="M120 210H625" stroke-width="1" />  
</g>  
</svg>

Every vertical line reaches the same dashed height. Only the **spacing** differs.

#### 2. The cell that sends the pulses

A **neuron** is a living cell built to receive signals and pass them on. A human brain has roughly 86 billion of them. A typical brain neuron has:

- **Dendrites:** branches that mostly receive incoming messages.
- **Cell body:** the main part of the cell, where the effects of those messages come together.
- **Axon:** a long, thin output fibre that carries pulses away.
- **Axon endings:** the tips that pass a message to other cells.

The illustration below places these parts in order from input to output.

<!-- tapestry-visual:start id=ch00.it03.v1 -->
![A neuron drawn left to right with dendrites, cell body, long axon and axon endings, one ending separated by a small gap from a second neuron.](Attachments/ch00_it03_v1.jpg)
*Signals usually run from dendrites, through the cell body, down the axon, and across a gap to the next cell.*
<!-- tapestry-visual:end id=ch00.it03.v1 -->

Real neurons come in many shapes. The touch neuron in your fingertip, for example, starts its pulses when pressure bends its ending in the skin, not when another neuron sends it a message.

#### 3. The spike: all or nothing

A neuron keeps a small **voltage** (a difference in electrical charge) between its inside and outside. Incoming messages nudge that voltage. One nudge is often small and soon fades.

If enough nudges combine to reach a trigger point, called the **threshold**, the neuron produces a **spike**, also called an **action potential**. It is a pulse lasting about a thousandth of a second.

Tiny gates in the cell's outer wall open and let charged particles rush in. This sets off the next patch of axon, which sets off the next, like a line of falling dominoes. Because each patch rebuilds the pulse from the cell's own stored charge, the spike does not fade on the way.

So a spike is **all-or-nothing**: below threshold there is no spike, and above it there is a full one.

**Firing rate** is the number of spikes per second:

$$
\text{firing rate} = \frac{\text{number of spikes}}{\text{number of seconds}}
$$

After a spike, the cell needs a very brief recovery. A stronger steady input can push it back to threshold sooner after each recovery, so more spikes fit into each second.

#### 4. The synapse: where one cell reaches the next

A **synapse** is the meeting point where a neuron passes a message to another cell. At most synapses in your brain, the two cells are separated by a tiny gap.

1. A spike arrives at an axon ending.
2. The ending may release a **neurotransmitter**, a chemical messenger. Release does not happen every single time.
3. The molecules drift across the gap.
4. They attach to **receptors**, which are docking proteins on the receiving cell.
5. This changes the receiving cell, often by nudging its voltage.
6. The chemical is then cleared away, by being taken back up or broken down.

The electrical spike itself does not jump this gap. In this unit, every nudge pushes the receiving cell *toward* its threshold. That is a deliberate simplification, and the next unit adds to it.

#### 5. The whole chain

```mermaid
flowchart TD
    A["Sending neurons release neurotransmitter"] --> B["Receptors on the receiving neuron respond"]
    B --> C{"Do the combined nudges reach threshold?"}
    C -->|No| D["No spike, and the nudges fade"]
    C -->|Yes| E["A full-size spike starts"]
    E --> F["The spike is rebuilt along the axon"]
    F --> G["Axon endings may release neurotransmitter"]
    G --> H["The next cell receives a chemical message"]
```

**The invariant (what stays true across cases):** for a typical spiking neuron, *many incoming messages combine, the spike is all-or-nothing, and the output passes on to other cells*. A stronger message is usually carried by **more spikes per second, more neurons, or both**.

"More neurons" uses an idea you already know: **parallel processing**, with many components working at the same time.

### Worked → Faded Practice + Misconception Repair

#### Worked example A: Will it spike?

This is a **toy model** with simplified rules:

- The neuron needs **at least 3 nudges** in one time window to spike.
- Each window lasts 0.01 seconds and allows at most one spike.
- Nudges do not carry over to the next window.

Real neurons often need many more inputs, and their timing is not split into neat windows.

| Window | Nudges | Reaches threshold? | Output | Why |
| --- | --- | --- | --- | --- |
| 1 | 1 | No | Nothing | Too few nudges combined |
| 2 | 3 | Yes | One spike | The trigger point is reached |
| 3 | 5 | Yes | One spike, **same size** | Extra nudges do not enlarge it |

That gives 2 spikes in 0.03 seconds. Each spike then travels down the axon, where the endings may release neurotransmitter onto the next cells.

#### Worked example B: Light press versus heavy press

Each active neuron is counted over 0.5 seconds. These are illustrative numbers.

| Step | Light press | Heavy press | Reason |
| --- | --- | --- | --- |
| Spikes per neuron | 5 | 15 | Count the pulses |
| Firing rate | $5 \div 0.5 = 10$ per second | $15 \div 0.5 = 30$ per second | Divide by time |
| Active neurons | 2 | 6 | Harder pressure reaches more detectors |
| Total spikes per second | $2 \times 10 = 20$ | $6 \times 30 = 180$ | Combine the neurons |
| Spike size | Same in a given neuron | Same in that neuron | All-or-nothing |

The stronger message appears in the **rate** and the **number of neurons**.

#### Faded practice: You finish it

> [!question] Complete windows 3 to 5  
> Use the same toy rules.
>
| Window | Nudges | Output |
| --- | --- | --- |
| 1 | 2 | Nothing |
| 2 | 4 | One spike |
| 3 | 3 | ? |
| 4 | 1 | ? |
| 5 | 9 | ? |
>
> Then find the firing rate over all five windows (0.05 seconds). Finally, say what can happen when a spike reaches an axon ending.

> [!check]- Answer & Why
>
> - **Window 3:** one spike, because 3 nudges meets the threshold.
> - **Window 4:** nothing, because 1 nudge is too few.
> - **Window 5:** one full-size spike. Nine nudges do not make a giant spike, and this toy allows one per window.
>
> There are 3 spikes (windows 2, 3 and 5), so the rate is $3 \div 0.05 = 60$ spikes per second.
>
> At an axon ending, a spike can trigger release of neurotransmitter, which crosses the gap and attaches to receptors on the next cell.

#### Misconception repair 1: "A stronger stimulus makes a bigger spike"

Think of a toilet flush. A gentle push that is too weak does nothing. A push past the trigger point gives a full flush, and shoving harder does not make it bigger. The tank also needs time to refill.

The match is: push → input, trigger point → threshold, full flush → spike, refill → recovery. The analogy breaks because a spike is a pulse that **travels** along a fibre, and neurons can spike many times per second.

**Boundary:** spike size can vary a little, for instance during very rapid firing. A few kinds of neuron, including some in the eye, signal with smoothly varying voltage instead of spikes. Timing of spikes can also carry information.

#### Misconception repair 2: "One neuron holds a whole idea or memory"

Consider a made-up code with three neurons:

| What is shown | Neuron A | Neuron B | Neuron C |
| --- | --- | --- | --- |
| Apple | active | active | quiet |
| Ball | quiet | active | active |

Neuron B is active for both, so B alone cannot tell you which was shown. The **pattern** can.

A spike carries no label saying "apple". Its effect depends on which neuron sent it, where that neuron connects, and what other neurons are doing. This is **function emerging from interaction**.

Some recorded human neurons do respond very selectively, for example to pictures of one particular famous person. That shows a cell can be a picky participant. It does not show that the cell holds the whole idea alone, since researchers can record only a tiny sample of the cells that may be involved.

The same caution applies to a whole brain area described as the single "centre" for a complex ability. Abilities generally depend on several connected parts.

#### Headline check: "Dopamine, the pleasure chemical"

**Dopamine** is a neurotransmitter. Its effect depends on which neurons release it, which receptors receive it, and what those cells connect to.

It is involved in movement, motivation, and signalling when outcomes are better than expected. The movement problems of Parkinson's disease, for example, are closely tied to the loss of dopamine-releasing neurons. "Dopamine equals pleasure" is therefore far too simple.

Similarly, a colourful **fMRI** brain scan does not show individual spikes. fMRI tracks changes related to blood oxygen, which are an indirect sign of brain activity.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the chain  
> A sound gets louder. In your own words, trace a signal from an incoming message on a brain neuron to the next cell. Then explain how "louder" can be carried without bigger spikes.

> [!check]- Answer & Why  
> A strong answer includes these links:
>
> 1. Neurotransmitter from sending cells attaches to receptors on the neuron.
> 2. The resulting nudges combine.
> 3. If they reach threshold, a full-size spike starts.
> 4. The spike travels along the axon.
> 5. The axon endings may release neurotransmitter onto the next cells.
>
> A louder sound can produce **higher firing rates**, activity in **more neurons**, or both. Spike size is set by the cell's own machinery, so it is a poor carrier of loudness.

> [!question] 2. A new situation  
> Neuron A sends messages to neuron B. A substance blocks the receptors on B at their synapses. A still spikes and releases its neurotransmitter normally. What happens to the message from A to B? Must B now be completely silent?

> [!check]- Answer & Why  
> The message from A is reduced or lost, depending on how completely the receptors are blocked. The chemical is released, but it cannot have its usual effect without attaching to receptors.
>
> B need **not** be silent. It may receive messages from other neurons, through receptors the substance does not block. A working sender is not enough: the **link** and the receiver matter too.

> [!question] 3. Judge the claim  
> Invented advertisement: *"Our headband makes your neurons fire bigger spikes, flooding you with dopamine, the pure pleasure chemical."* Which parts clash with what you learned?

> [!check]- Answer & Why
>
> - **"Bigger spikes":** implausible as a way to send a stronger message, because spikes are all-or-nothing. A change in *how often* or *how many* neurons fire would be a different claim, and would still need evidence.
> - **"Flooding you with dopamine":** the advertisement gives no evidence of release, where it happens, or how it was measured. Spikes in general do not all release dopamine, only dopamine-releasing neurons do.
> - **"Pure pleasure chemical":** too simple. Dopamine's effects depend on receptors and circuits, and include roles in movement and motivation.

### Retention Anchors

**Core primitives**

- **Neuron:** a cell that receives and passes on signals.
- **Spike (action potential):** a brief, all-or-nothing electrical pulse.
- **Firing rate:** spikes divided by seconds.
- **Synapse:** the meeting point where a neuron passes a message to another cell.
- **Neurotransmitter:** the chemical messenger at a chemical synapse.

**Causal chain**

Incoming chemical messages → combined voltage nudges → threshold reached → spike travels down axon → neurotransmitter may be released → receptors on the next cell respond.

**Boundary conditions**

- A stronger message **usually** means more spikes, more neurons, or both. Timing can matter too.
- Not every neuron signals with spikes, and not every synapse is chemical: some pass electrical signals directly.
- One neuron can be highly selective, but that does not show it holds a whole idea or memory by itself.
- A neurotransmitter has no single fixed "feeling". Its effect depends on receptors and circuits.

**One-line memory hook:** *Same-sized pulses; the message is in how often, which cells, and where they connect.*
