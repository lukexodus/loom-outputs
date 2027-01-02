## Connections That Strengthen and Weaken

### Advance Organizer

You already know that a **synapse** (a connection between two neurons) has an adjustable strength, and that inputs can be excitatory ("go") or inhibitory ("brake"). You also know the brain holds a fast learner (hippocampus) and a slow one (cortex).

This leaves a question: **what decides which way a connection gets adjusted?**

Chapter 5 asks what experience can and cannot rewire. This unit starts at the smallest scale, with one sending neuron, one receiving neuron, and the connection between them. It gives you a first test for claims like "doing these two things together wires them into your brain."

> [!question] Entry Prediction  
> Neuron **A** sends an excitatory connection to neuron **B**. An experimenter can make either one fire on command. Each pattern below is repeated dozens of times, on a separate fresh connection. A "ms" (millisecond) is one thousandth of a second.
>
> 1. A fires 10 ms **before** B.
> 2. A fires 10 ms **after** B.
> 3. A and B fire **500 ms** (half a second) apart.
>
> For each, will the A→B connection get stronger, get weaker, or stay about the same? Commit to three answers before reading on.

> [!check]- Answer & Why  
> **1: stronger. 2: weaker. 3: about the same.**
>
> In pattern 1, A's signal reaches B just before B fires, so it could have helped. In pattern 2, the signal arrives too late to have helped. In pattern 3, the two spikes are too far apart for this rule to link them.
>
> If you answered "stronger" for both 1 and 2 because the neurons were active "together", that is the main idea this unit repairs.

---

### Intuition to Formalism

#### Step 1: The concrete experiment

Picture two connected neurons growing in a dish, each touched by a very fine electrode. The researcher first measures how strongly a spike in A nudges B. Next comes a training period in which both are made to fire in a fixed order, over and over. Then the nudge is measured again.

Experiments of this kind, notably on rat hippocampal neurons in the late 1990s, found that **order mattered**. The same two neurons, with spikes equally close together, could produce opposite results.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 300" role="img" aria-label="(svg_diagram) Spike order and its effect on the A to B connection" style="width:100%;max-width:600px;font-family:sans-serif">  
<title>(svg_diagram) Spike order and its effect on the A to B connection</title>  
<rect x="0" y="0" width="600" height="300" rx="8" fill="`#ffffff`" stroke="`#cccccc`" />  
<text x="20" y="28" font-size="14" font-weight="bold" fill="`#14663a`">A first, then B: the A→B connection strengthens</text>  
<text x="20" y="72" font-size="13" fill="`#222222`">A (sender)</text>  
<text x="20" y="107" font-size="13" fill="`#222222`">B (receiver)</text>  
<line x1="130" y1="70" x2="560" y2="70" stroke="`#999999`" />  
<line x1="130" y1="105" x2="560" y2="105" stroke="`#999999`" />  
<line x1="260" y1="45" x2="260" y2="70" stroke="`#14663a`" stroke-width="5" />  
<line x1="340" y1="80" x2="340" y2="105" stroke="`#14663a`" stroke-width="5" />  
<path d="M260 115 L260 122 L340 122 L340 115" fill="none" stroke="`#222222`" />  
<text x="300" y="138" font-size="12" text-anchor="middle" fill="`#222222`">10 ms</text>  
<text x="20" y="173" font-size="14" font-weight="bold" fill="`#a12b2b`">B first, then A: the A→B connection weakens</text>  
<text x="20" y="212" font-size="13" fill="`#222222`">A (sender)</text>  
<text x="20" y="247" font-size="13" fill="`#222222`">B (receiver)</text>  
<line x1="130" y1="210" x2="560" y2="210" stroke="`#999999`" />  
<line x1="130" y1="245" x2="560" y2="245" stroke="`#999999`" />  
<line x1="340" y1="185" x2="340" y2="210" stroke="`#a12b2b`" stroke-width="5" />  
<line x1="260" y1="220" x2="260" y2="245" stroke="`#a12b2b`" stroke-width="5" />  
<path d="M260 255 L260 262 L340 262 L340 255" fill="none" stroke="`#222222`" />  
<text x="300" y="278" font-size="12" text-anchor="middle" fill="`#222222`">10 ms</text>  
<text x="560" y="292" font-size="12" text-anchor="end" fill="`#555555`">time →</text>  
</svg>

#### Step 2: Name what you saw

- **Timing-based (Hebbian) change:** a connection's strength shifts according to *when* the sender and receiver fire relative to each other. It is named after Donald Hebb, who proposed in 1949 that a neuron which repeatedly helps fire another becomes better at doing so.
- **Long-term potentiation (LTP):** a *lasting* strengthening of a connection. "Potentiation" means making more potent.
- **Long-term depression (LTD):** a *lasting* weakening of a connection. It has **nothing to do with mood**. "Depression" here only means "turned down."

"Lasting" means the change is still there well after the training stops (hours in many experiments), unlike a brief flicker.

#### Step 3: The decision path

```mermaid
flowchart TD
    S{"Is there an excitatory<br/>A to B connection?"}
    S -- "No" --> X["This rule has nothing<br/>to adjust"]
    S -- "Yes" --> Q1{"Do A and B fire within<br/>a few tens of ms?"}
    Q1 -- "No" --> N["Little change<br/>from this rule"]
    Q1 -- "Yes" --> Q2{"Which fires first?"}
    Q2 -- "A, the sender" --> P["LTP: A to B<br/>strengthens"]
    Q2 -- "B, the receiver" --> D["LTD: A to B<br/>weakens"]
```

#### Step 4: The abstract rule

Measure one number:

$$
\text{gap} = (\text{time B fires}) - (\text{time A fires})
$$

| Gap | Meaning | Typical prediction for A→B |
| --- | --- | --- |
| Small and positive (about $+1$ to $+20$ ms) | A just before B | Strengthen (LTP) |
| Small and negative (about $-1$ to $-20$ ms) | A just after B | Weaken (LTD) |
| Large in either direction | Not closely linked | Little change |

The "20 ms" is a rough guide, not a law of nature. The window differs between types of connection.

#### Worked Example: three senders, one receiver

A, C and D each send an excitatory connection to B. In a repeated pattern, B fires at time 100 ms, A at 90 ms, C at 115 ms and D at 600 ms.

| Connection | Calculation | Reasoning | Prediction |
| --- | --- | --- | --- |
| A→B | $100 - 90 = +10$ | A came shortly before B, so its signal could have contributed | Strengthens |
| C→B | $100 - 115 = -15$ | C came shortly after B, too late to contribute to that spike | Weakens |
| D→B | $100 - 600 = -500$ | Negative, but far outside the window | Little change |

Notice the order of checks: **first the size of the gap, then its sign.** D has a negative gap but does not weaken, because the timing is too distant to count.

> [!question] Faded Example: your turn  
> B now fires at 250 ms in each repetition. All connections below are excitatory except H's.
>
| Sender | Fires at | Gap | Prediction |
| --- | --- | --- | --- |
| E | 238 ms | $250 - 238 = +12$ | ? |
| F | 262 ms | ? | ? |
| G | 900 ms | ? | ? |
| H (inhibitory) | 240 ms | $+10$ | ? |

> [!check]- Answer & Why
>
> - **E: strengthens.** The gap is small and positive.
> - **F: weakens.** $250 - 262 = -12$, so F arrives just after B has fired.
> - **G: little change.** $250 - 900 = -650$. The size rules it out before the sign matters.
> - **H: this rule cannot tell you.** The table describes typical *excitatory* connections. Inhibitory connections can change too, but they follow a variety of timing patterns. Applying the excitatory rule to them would stretch the evidence.

---

### First-Principles Mechanism & Misconceptions

#### Why would order matter?

A synapse has no view of the whole brain. It can only respond to what happens at its own location. Order is a useful local clue:

- **Input, then firing:** this input was part of what came before the spike.
- **Firing, then input:** this input missed that spike.

A simplified account of the machinery runs like this. The receiving side of the connection acts as a **coincidence detector**. When the sender's neurotransmitter has arrived and the receiver then fires, a large surge of calcium enters the receiver, which sets off changes that make it *more* responsive next time. In the reverse order, the calcium rise is smaller, which sets off changes that make it *less* responsive.

This is a clue about causation, **not a test of it**. Suppose a third neuron drives A, and 10 ms later drives B. The A→B connection sits in the "strengthen" pattern even if A contributed very little to B's spike. The synapse runs no control condition.

#### Misconception 1: "Learning only adds or strengthens connections"

**Predict.** Four inputs reach B. Each has a strength from 0 to 10 and starts at 5. Imagine a rule that only ever strengthens. After weeks of activity, what can B tell apart?

**Refute.** Almost nothing. Every input that is ever active near B's firing creeps upward toward the maximum. The numbers below are a toy illustration, not measurements.

| Input's usual timing | Start | Strengthen-only rule | Two-way rule |
| --- | --- | --- | --- |
| Reliably just before B | 5 | 10 | 9 |
| Sometimes before, sometimes after | 5 | 10 | 5 |
| Reliably just after B | 5 | 10 | 1 |
| Rarely active near B | 5 | 6 | 5 |

Strengthening alone also feeds on itself:

```mermaid
flowchart LR
    A["Inputs get stronger"] --> B["Receiver fires<br/>more easily"]
    B --> C["More 'input then<br/>firing' pairings"]
    C --> A
```

**Repair.** Learning stores information in **differences** between connection strengths. Weakening helps create and preserve those differences, and helps hold back the runaway loop. It is not the only brake the nervous system has.

So LTD is not simply "damage" or "forgetting." Turning one connection down can be part of learning something.

#### Misconception 2: "Any two things active at the same time get wired together"

**Predict.** You hum a tune while reading a bus timetable. Both involve active neurons. Does the slogan "fire together, wire together" mean the two are now linked?

**Refute.** The slogan drops four conditions:

1. **A connection:** the two neurons in question must be connected.
2. **Closeness:** the window is tens of milliseconds, far narrower than "while I was doing it."
3. **Order:** just-after can weaken rather than strengthen.
4. **Repetition:** a single pairing typically does little in these experiments.

**Repair.** A better slogan is: *"A connection tends to strengthen when the sender repeatedly fires just before the receiver."*

#### Boundary conditions

- **Timing is not the whole story.** How fast and how often neurons fire, and where on the receiver the connection sits, also affect the outcome.
- **Everyday associations can span much longer gaps.** You can link a food with feeling ill hours later. This millisecond rule cannot explain that by itself.
- **The detailed evidence comes mainly from cells and animal tissue.** Human brain scans do not watch individual synapses change.
- **LTP is not a memory.** It is a strong candidate for *part of how* memories are stored.

#### What links LTP to behaviour?

In a well-known 1986 study, rats received a drug into the brain that blocks LTP in the hippocampus. Compared with control rats, they were poor at learning the location of a hidden platform in a water pool, yet could still learn to tell visible objects apart.

That is a **single dissociation**: one ability impaired, another preserved. It supports the claim that the blocked process matters for this kind of spatial learning. It does not show that LTP is *sufficient* for memory. Later experiments also found conditions in which rats could learn the location despite the block, so the simple reading needs qualification.

---

### Contrasting Cases

| Case | Connected? | Timing | Repeated? | Verdict |
| --- | --- | --- | --- | --- |
| **Example 1:** A fires 8 ms before B | Yes | Close, sender first | Many times | Expect strengthening |
| **Example 2:** A fires 8 ms after B | Yes | Close, receiver first | Many times | Expect weakening |
| **Non-example 1:** A and B fire 2 seconds apart | Yes | Too far apart | Many times | This rule predicts little change |
| **Non-example 2:** two neurons fire close together | No connection between them | Close | Many times | No connection for this rule to adjust |

Examples 1 and 2 differ **only in order**, and the outcome flips.

#### Worked claim check

> *"Neurons that fire together wire together, so replaying your goals while music plays will wire success to that song."*

| Step | Question | Finding |
| --- | --- | --- |
| 1 | What level is the rule about? | Single connections between neurons |
| 2 | What level is the claim about? | Goals, songs and life success |
| 3 | Does the claim respect the timing condition? | No. "While music plays" says nothing about millisecond order |
| 4 | Was the promised outcome measured? | No measurement of success is offered |

**Verdict:** the claim borrows a real mechanism but does not follow from it. You might well come to associate a song with your goals. That would not show the millisecond rule did it as described, or that success becomes more likely.

---

### Exit Check (Unassisted Production)

Answer each from memory before opening the explanation.

> [!question] 1. Mechanism recall  
> State the timing rule for a typical excitatory connection, and give one reason a brain needs weakening as well as strengthening.

> [!check]- Answer & Why  
> If the sender repeatedly fires shortly **before** the receiver, the connection tends to strengthen (LTP). If it repeatedly fires shortly **after**, the connection tends to weaken (LTD). Spikes far apart produce little change under this rule.
>
> Weakening is needed because strengthening alone would push active connections toward their maximum, erasing the differences that carry information and encouraging a runaway feedback loop.

> [!question] 2. Discrimination  
> X connects to Y. In Pattern P, X fires 15 ms before Y. In Pattern Q, Y fires 15 ms before X. A friend says, "Same two neurons, same 15 ms, so same result." What is wrong?

> [!check]- Answer & Why  
> The **order** is reversed. In P, X's signal arrives before Y fires, so expect X→Y to strengthen. In Q, it arrives after, so expect X→Y to weaken. The size of the gap says whether the spikes are close enough to matter, and the order says which direction to expect.

> [!question] 3. Novel transfer: a headline  
> *"Brain scans show two areas lighting up at the same moment during piano practice, proving they are wiring together."* Give at least two reasons this does not follow.

> [!check]- Answer & Why
>
> - **fMRI does not record spikes.** It measures a blood-flow signal (BOLD) that is an indirect and delayed sign of neural activity.
> - **The timing is far too coarse.** The blood response unfolds over seconds, while this rule depends on tens of milliseconds. "The same moment" on a scan says nothing about which neurons fired first.
> - **Moving together is not a change in strength.** Signals that rise and fall together show *functional* connectivity. A third area or the task itself could drive both.
> - **No change was shown.** Proving a strengthening needs at least a comparison of the connection under suitable conditions, not one snapshot of co-activity.
>
> Also, each area takes part in many functions and works within a wider network, so neither should be read as an isolated "piano module." The fair downgrade is: *these areas were both involved during the task.* (If the headline mentioned a different method, such as EEG, timing would be finer, but it still would not observe individual synapses.)

> [!question] 4. Spiral link: go and brake  
> A's excitatory signal arrives at B, but strong inhibitory input at that moment stops B from firing. This happens every time. Under the simple timing rule, should you expect A→B to strengthen?

> [!check]- Answer & Why  
> **No, not by this rule.** There is input but no receiver spike for it to come before. Brake inputs therefore affect not only what fires now but potentially which connections get changed. Real synapses are more complicated, and some local changes can occur without a full spike, so treat this as the prediction of the simple model.

> [!question] 5. Spiral link: sleep  
> You met two ideas about sleep: **neural replay** (active consolidation) and **synaptic downscaling**. How does each relate to strengthening and weakening, and is downscaling the same thing as LTD?

> [!check]- Answer & Why
>
> - **Replay** reactivates earlier firing sequences, often sped up. Because order and closeness matter, replay could plausibly drive timing-based changes. [Inference] That it *could* does not show how much of sleep's memory benefit comes from this.
> - **Downscaling** proposes that sleep turns many connections down broadly, restoring room for new learning.
> - **They are not the same as each other, and downscaling is not the same as LTD as described here.** LTD in this unit is a change at particular connections, driven by their activity. Downscaling is a proposed broad adjustment across many connections.
>
> Both involve rival or complementary accounts still being tested. Neither licenses the claim that sleep "only strengthens memories."

---

### Retention Anchors

**Primitives**

- **Timing-based (Hebbian) change:** relative spike timing shifts connection strength.
- **LTP:** lasting strengthening.
- **LTD:** lasting weakening, unrelated to mood.

**Causal edges (typical excitatory connection)**

- Sender just before receiver, repeatedly → tends to strengthen
- Sender just after receiver, repeatedly → tends to weaken
- Spikes far apart → little change from this rule
- Strengthening only → differences lost and runaway activity encouraged

**Refuted misconceptions**

- ~~Learning only strengthens.~~ It uses changes in both directions.
- ~~Anything active at the same time gets wired.~~ Connection, closeness, order and repetition all matter.

**Claim check in four questions:** Which connection or level? What timing? Was a change in strength measured? Was the promised benefit measured?

**Next:** if individual connections can change, can experience leave differences large enough to see in human brain scans? Taxi drivers and jugglers are the test cases.
