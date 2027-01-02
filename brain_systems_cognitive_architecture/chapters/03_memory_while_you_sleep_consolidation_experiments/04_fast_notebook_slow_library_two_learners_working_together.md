## Fast Notebook, Slow Library: Two Learners Working Together

### Advance Organizer

You have seen that a sleeping rat's hippocampus **replays** a maze run: cells that fired in order while the rat ran fire again in a similar order, faster, often during brief bursts called sharp-wave ripples. You also know that synapses have **adjustable strengths**, so learning can change how strongly one neuron affects another.

This unit asks why a brain would need replay at all.

The problem is a tension between two jobs:

- **Learn fast.** Something that happens once, such as where you left your bike today, may need to be remembered.
- **Don't wreck what you know.** Years of knowledge should survive today's new experience.

The leading explanation is that the brain splits the work between two learners that change at different speeds. It is a model: some of its links have better evidence than others, and you will see which.

> [!question] Entry Prediction  
> A small artificial network (simple units joined by adjustable connections) learns all its "plus 1" sums. It is then trained **only** on "plus 2" sums. What happens to the "plus 1" sums?
>
> (a) Nothing changes (b) They get slightly rusty (c) They are largely lost
>
> Commit to one answer and a reason.

> [!check]- Answer & Why  
> **(c).** McCloskey and Cohen reported this in 1989. The old sums collapsed soon after the new training began. The network had no separate slot for each sum. The same connections served both sets, so adjusting them for "plus 2" pulled them away from the settings "plus 1" needed. When both sets were trained **mixed together**, the network could learn both.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: what damage spared and what it took

In 1953, a man known as H.M. had surgery for severe epilepsy. It removed much of the hippocampus on both sides, along with nearby tissue.

| Ability | After surgery |
| --- | --- |
| Holding a number briefly while rehearsing it | Largely preserved |
| Forming new lasting memories of events | Severely impaired |
| Learning a new hand skill (tracing a shape seen in a mirror) | Improved with practice, though he did not remember practising |
| Memories from long before surgery | Much was retained |
| Memories from the years just before surgery | Partly lost |

The last two rows are the puzzle. If all memories depended on the hippocampus equally, why would **recent** ones be more vulnerable than **old** ones? One answer is that some memories come to depend less on the hippocampus as time passes.

Read this with care. It is a single case, and the damage went beyond the hippocampus. Later testing also suggested that his **detailed** memories of personal events were poor even for the distant past.

The model built around findings like these has two parts:

- **Fast hippocampal learning:** one experience can change hippocampal connections enough to keep a record of it.
- **Slow cortical integration:** the cortex changes a little at a time, gradually fitting new information in with what it already holds.

#### Representational: a four-connection network

Why should the cortex be slow? Here is a toy network you can check by adding.

- There are four connections: c1, c2, c3, c4.
- **Fact A** uses c1, c2, c3. Its output is their sum, and it should be **9**.
- **Fact B** uses c2, c3, c4. Its output should be **0**.
- So c2 and c3 are **shared**.
- **Learning rule:** find the gap between the wanted and actual output, then split the correction equally among the three connections used.
- A negative number stands for a braking (inhibitory) influence.

**Worked example.** The network already knows A, with strengths 3, 3, 3, 0. Now it learns B instantly, closing the whole gap in one go.

1. **Test B:** 3 + 3 + 0 = 6. *Why: the shared connections already push B's output up.*
2. **Find the gap:** 0 − 6 = −6.
3. **Split it:** each of c2, c3, c4 changes by −2. *Why: only connections B uses can change its output.*
4. **New strengths:** 3, 1, 1, −2. B now gives 0.
5. **Retest A:** 3 + 1 + 1 = **5**, not 9. *Why: learning B weakened two connections that A relied on.*

This is **catastrophic interference**, or overwriting: new learning changes shared connections in a way that severely damages old knowledge. Our tiny case loses part of A. Larger networks trained on many new items can lose far more.

(This differs from the *interference account* of sleep, which concerns new waking experiences disturbing fresh memories.)

**Now mix old with new.** Take turns practising B and A, starting from the same point.

| Step | c1 | c2 | c3 | c4 | A (want 9) | B (want 0) |
| --- | --- | --- | --- | --- | --- | --- |
| Only A learned | 3 | 3 | 3 | 0 | 9 | 6 |
| Practise B | 3 | 1 | 1 | −2 | **5** | 0 |
| Practise A | 4.3 | 2.3 | 2.3 | −2 | 9 | 2.7 |
| Practise B | 4.3 | 1.4 | 1.4 | −2.9 | **7.2** | 0 |
| Practise A | 4.9 | 2.0 | 2.0 | −2.9 | 9 | 1.2 |
| Many turns later | 5.4 | 1.8 | 1.8 | −3.6 | **9** | **0** |

*(Values are rounded to one decimal.)*

A setting exists that satisfies **both** facts. Mixing finds it, because every time B pulls the shared connections one way, A gets a chance to pull back. This mixing of old and new is called **interleaving**. Making each step small as well keeps the network from lurching toward whatever it saw last.

> [!question] Faded Example  
> Start again at 3, 3, 3, 0. This time B should give **3**.
>
> 1. Learn B in one full step. What are the new strengths, and what does A give now?
> 2. Suppose instead you correct only a third of the gap each time, but practise **only B**, hundreds of times. Where does A end up?

> [!check]- Answer & Why
>
> 1. B gives 6, so the gap is −3, or −1 for each of c2, c3, c4. The strengths become 3, 2, 2, −1, and **A gives 7**.
> 2. **A still ends at about 7.** Small steps reach the same place more gradually, because nothing ever pulls the shared connections back toward what A needs. **Going slowly does not protect old knowledge by itself. The old material also has to be mixed in.**

#### Abstract: the invariant rule

> When knowledge is stored in **shared** adjustable connections, large changes made for new material alone can overwrite old material. Small changes, with new and old **interleaved**, allow settings that serve both.

In the model, the hippocampus keeps the new episode and replays it, giving the cortex many chances to adjust while old knowledge is also being revisited.

```mermaid
flowchart TD
    E["One new experience"] -->|"large, fast change"| H["Hippocampus: quick record"]
    E -->|"small change"| C["Cortex: shared connections"]
    H -->|"replay in sleep and quiet rest"| C
    O["Old knowledge, revisited or reactivated"] -->|"mixed in"| C
    C -->|"many small adjustments"| I["New fits alongside old"]
```

In the diagram, replay points **into** the cortex. No arrow removes anything from the hippocampus.

### First-Principles Mechanism & Misconceptions

#### Why not one learner that is both fast and safe?

Sharing connections has a benefit. If a robin, a sparrow and a crow use overlapping connections, the network can pick up what they have **in common**, and apply it to a bird it has never seen. The same overlap makes sudden large changes risky.

The model says the hippocampus makes the opposite trade. It tends to record similar episodes using more **separate** sets of cells. A fast change to one record then disturbs the others less, but this arrangement is weaker at drawing out what episodes share.

#### Why replay?

An experience may happen only once, while gradual adjustment needs many passes. Replay can supply extra passes without your living through the event again.

This links to your earlier network ideas. The hippocampus acts as a **bottleneck** for forming new event memories: damage it on both sides and other areas do not adequately take over. Well-established knowledge has more than one way to be reached, a form of **redundancy**. Hippocampus and cortex also signal each other in both directions, forming a **loop**. Neither is a sealed box that does "memory" alone.

#### Boundary conditions and evidence

- **"Slow" is not a fixed speed.** In a 2007 study by Tse and colleagues, rats that already knew a set of flavour-and-place pairings learned new, fitting pairs very quickly. Within about two days, those memories no longer needed the hippocampus. New material that fits existing knowledge can be integrated faster.
- **Not every memory may become independent.** Whether vivid, detailed event memories always need the hippocampus is still debated.
- **Ripples matter in rats.** Disrupting them after maze training slowed learning compared with disruption at other times. That supports a needed role for ripples in that task. It does not show exactly what changed in the cortex.
- **[Inference]** Overwriting has been demonstrated clearly in artificial networks. Using it to explain why brains have two learners is reasoning from a model.

#### Misconception: "Memories are moved like files, leaving nothing behind"

> [!question] Predict  
> If replay worked like moving a file from one folder to another, what should be true of (1) the cortex before replay and (2) the hippocampus after it?

> [!check]- Answer & Why  
> A file move implies that (1) the cortex starts with nothing of the memory and (2) the hippocampus ends with nothing. The model requires neither.

**Refute.**

- The cortex is involved from the start. It processes the sights and sounds of the experience and can change a little right then.
- Replay is neurons becoming active again in a pattern. Reactivating a pattern does not by itself delete its source.
- The cortex has no empty folder waiting. Learning changes connections that other knowledge also uses.

**Repair.** Replay is more like **repeated practice** than delivery. The cortex gradually changes its own connections, and reliance on the hippocampus may decrease. A hippocampal record may fade, persist or keep contributing.

This is also where the title's analogy breaks. A notebook suits quick recording, and a library suits large, organised knowledge. But a real library can shelve a new book without altering the others. The cortex is more like one shared, heavily cross-referenced encyclopedia, where adding an entry means editing existing pages.

### Contrasting Cases

| Situation | Overwriting? | Why |
| --- | --- | --- |
| Artificial network trained on new items only, using shared connections | **Yes, high risk** | Nothing pulls the connections back toward old items |
| Same network, new and old interleaved | **Much reduced** | Both sets keep shaping the settings |
| Rat learns a new pairing that fits a well-known layout | **Little** | The new item needs less disruption of what is there |
| *Non-example:* you lose a phone number when someone interrupts you | **Not this** | That is a failure of short-term holding, not damage to stored knowledge |
| *Non-example:* details of an old holiday fade over years | **Not shown** | Gradual fading alone does not show that new learning overwrote shared connections |

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain in three sentences why instant learning can be risky and how two learners could help.

> [!check]- Answer & Why  
> Knowledge sits in shared connections, so a large change for something new can disrupt something old. A fast-learning hippocampus can keep the new episode with less overlap between records. Replay then lets the cortex adjust in small steps, mixed with old knowledge, so that both can fit. A complete answer includes **shared connections**, **two speeds** and **interleaving**.

> [!question] 2. Discrimination  
> Which schedule best protects old knowledge, and why do the other two fail?  
> (i) New items only, big steps. (ii) New items only, tiny steps, many times. (iii) New and old mixed, small steps.

> [!check]- Answer & Why  
> **(iii).** Schedule (i) shifts the shared connections abruptly. Schedule (ii) shifts them gradually but still only toward the new items. Only (iii) keeps the old items influencing the settings.

> [!question] 3. Novel transfer  
> A headline says: *"Scans show your brain downloads the day's memories from hippocampus to cortex, so one good night makes them permanent."* The study scanned people with fMRI before and after one night. Hippocampal signal during recall went down and cortical signal went up. Judge the claim.

> [!check]- Answer & Why  
> The headline goes well beyond the measurement.
>
> - **Measurement:** fMRI tracks blood-flow changes related to neural activity. It does not directly record firing, connection strengths or a memory travelling.
> - **"Download":** less signal in one place and more in another is not a transfer of a file.
> - **"Permanent":** one night and one later test cannot show this, and integration may take many reactivations over a much longer time.
> - **Design:** you would need a comparison condition, such as an equal period awake, to tie the change to sleep.
>
> A fair version: "After a night, the pattern of brain signal during recall differed." That is compatible with gradual integration but does not establish it.

> [!question] 4. Spiral link  
> A person with damage to the hippocampus on both sides can still ride a bike, knows what a city is, but cannot recall this morning. Memories from last month before the damage are weaker than ones from 20 years earlier. Which parts does the model explain, and what can't one case settle?

> [!check]- Answer & Why  
> Bike riding is **skill memory**, which depends much less on the hippocampus. This morning's events are missing because the fast learner needed to form that record is damaged. Knowing what a city is reflects long-established knowledge. Last month's memories had less time to be integrated into the cortex than 20-year-old ones.
>
> One case cannot show that the hippocampus alone is responsible, since damage may include nearby tissue or wiring. It also cannot show that replay caused the older memories to become more secure.

### Retention Anchors

**Primitives**

- **Fast hippocampal learning:** a record can form from one experience.
- **Slow cortical integration:** small changes gradually fit new material into old.
- **Catastrophic interference:** new learning severely overwrites old knowledge held in shared connections.
- **Interleaving:** mixing old with new during learning.

**Causal edges**

- Shared connections + large changes for new material only → risk of overwriting
- Replay → extra chances for the cortex to adjust
- Small steps + interleaving → new and old can fit together
- Good fit with existing knowledge → integration can be faster

**Refuted**

- ✗ "Memories move like files." ✓ The cortex gradually changes its own connections, and nothing requires the source to be erased.
- ✗ "Going slowly is enough." ✓ Old material must also be mixed in.
- ✗ "A scan can watch a memory being transferred." ✓ fMRI shows blood-flow signals, and transfer is an interpretation.
