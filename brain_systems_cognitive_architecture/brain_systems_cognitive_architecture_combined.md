# Brain Systems & Cognitive Architecture

## Syllabus

### Starter Kit: Systems, Neurons, and Fair Tests
- Parts, Links, and What a System Does
- Many Routes at Once: Backups, Bottlenecks, and Loops
- The Neuron: A Cell That Sends Pulses
- Go, Brake, and Adjustable Connections
- Fair Tests: What Actually Caused the Difference?
- Counting Backwards: Fires Trigger Alarms, but Many Alarms Aren't Fires
- Noise, Averaging, and Lucky Hits

### Broken Brains as Experiments: Lesion Dissociations
- Learning Without Remembering: The Mirror-Drawing Case
- What the Damage Spared: Holding, Storing, and Keeping
- Double Dissociations: Two Patients, Opposite Losses
- Necessary Is Not 'Located Here'
- Case Lab: Rewriting 'Brain Center' Claims

### Headline Autopsy: What fMRI Can and Cannot Tell You
- 'Brain Scan Shows You Love Your Phone': Headline vs. Experiment
- Blood, Not Spikes: The BOLD Signal
- Slow and Blurry: Limits in Time and Space
- Thousands of Tests, Small Groups, and a Dead Salmon
- Reverse Inference: Why an Active Insula Can't Prove Love
- Converging Evidence: Timing Tools and Temporary Disruption
- Autopsy Lab: Rewrite the Broken Headline

### Memory While You Sleep: Consolidation Experiments
- Does Sleep Shield Memories or Strengthen Them?
- The Sleeping Brain Replays the Maze
- Cued in the Night: Targeted Memory Reactivation
- Fast Notebook, Slow Library: Two Learners Working Together
- Before and After: Sleep Loss and Rival Accounts
- Audit a Sleep-Boosting Gadget

### Circuits, Not Spots: How the Brain Divides Labor
- Two Roads from the Eyes
- Many-to-Many: One Region, Many Jobs; One Job, Many Regions
- Networks, Hubs, and Connectivity Claims
- Testing Architecture Myths

### Plasticity: What Experience Can and Cannot Rewire
- Connections That Strengthen and Weaken
- Visible Changes: Taxi Drivers and Jugglers
- Specificity and Transfer: Why Brain Games Disappoint
- Windows and Gates: When Change Comes Easily
- Audit a 'Rewire Your Brain' Program

### Attention and Working Memory: The Narrow Gate
- Missing the Obvious: Selection Under Load
- Biased Competition: How Goals Tilt the Contest
- Working Memory and the Multitasking Bottleneck
- Arousal, Expectation, and 'Focus Hack' Claims

### Dopamine Beyond Pleasure
- Wanting Without Liking
- Prediction Errors: Dopamine as a Teaching Signal
- Reward Loops: Where Dopamine Meets Plasticity
- One Chemical, Many Jobs: Neuromodulation
- Audit a 'Dopamine Detox' Claim

### The Plausibility Audit: Judging Unseen Claims
- Three Lenses, One Calibrated Verdict
- Look-Alike Claims, Unequal Evidence
- Unseen Claims, Unaided Verdicts

---

# Starter Kit: Systems, Neurons, and Fair Tests

## Parts, Links, and What a System Does

## Parts, Links, and What a System Does

### Advance Organizer

In 1892 the French neurologist Jules Dejerine reported on a man who had had a stroke (a loss of blood supply that damages part of the brain). The man could still write, but he **could no longer read by sight, not even what he had just written**.

How can someone write a sentence and be unable to read it back? By the end of this unit you will have a way to think about it.

This course aims to help you judge claims such as "Scientists find the brain's memory spot." The first step is knowing what it can mean to say that one part "does" something.

| Where you are | Question it answers |
| --- | --- |
| **This unit** | How do parts and the links between them produce what a whole does? |
| Next unit | What changes when there is more than one way through? |
| Later | How do brains do this, and how can claims about them be tested? |

> [!question] Entry Prediction  
> A café has three workers. **Ana** takes orders and writes each one on a paper ticket. **Ben** makes drinks from the tickets. **Cruz** takes each finished cup to the right customer.
>
> Today all three are present and skilled, but no ticket ever gets to Ben. There is no other way for him to learn an order, and he does not guess.
>
> Of the next 10 customers, how many get the drink they ordered: about 10, about 7, or 0? Pick one and say why.

> [!check]- Answer & Why  
> **0.** Ana can take all 10 orders and Ben can make any drink, but nothing carries the orders from her to him.
>
> "About 7" is tempting because two of the three workers seem unaffected. That treats the café's work as three separate shares that add up. It is really a chain of steps that depend on each other.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete café

These are the rules for this café. Each worker does only their own job, nobody fills in for anyone, and information travels only as shown.

| Worker | Receives | Does | Passes on |
| --- | --- | --- | --- |
| Ana | Spoken order | Records it | Ticket |
| Ben | Ticket | Makes the drink | Cup with a name on it |
| Cruz | Named cup | Finds the customer | Drink |

#### Step 2: The same café as a picture

```mermaid
flowchart LR
    S["Customer orders"] -->|spoken order| A["Ana: records"]
    A -->|ticket| B["Ben: makes drink"]
    B -->|named cup| C["Cruz: delivers"]
    C -->|drink| E["Customer is served"]
```

Three words describe this picture:

- A **component** (also called a **node**) is one of the parts: Ana, Ben, or Cruz.
- A **connection** (also called a **link**) is a way one part affects another or passes something to it: the ticket, or the named cup.
- A **system** is a set of components and connections that work together.

#### Step 3: Worked example

**Question:** Ben still makes every drink, but the hand-off from Ben to Cruz is removed. What happens?

| Reasoning step | Result | Why take this step |
| --- | --- | --- |
| 1. Name the job of the whole | Right drink reaches right customer | "It breaks" means nothing until you say what "it" does |
| 2. Mark the one change | Ben → Cruz link is gone | Change one thing so you can follow its effect |
| 3. Trace from the start: Ana | Gets the order, writes the ticket | Nothing she needs has changed |
| 4. Trace on: Ben | Gets the ticket, makes the drink | Nothing he needs has changed |
| 5. Trace on: Cruz | Gets no cup | Her only supply came through the removed link |
| 6. State the outcome | Drinks are made, but none are delivered | The job of the whole fails |

Notice that "coffee is being made" and "no customer gets coffee" are both true. Watching only Ben would tell you the café is fine.

#### Step 4: Your turn, with some support

> [!question] Faded Example  
> Several customers are waiting, each for a different drink. Ben still hands cups to Cruz, but **the names are no longer written on them**.
>
> 1. Job of the whole: right drink reaches right customer.
> 2. One change: the Ben → Cruz link no longer carries the name.
> 3. What do Ana and Ben do? ______
> 4. What does Cruz receive, and what is she missing? ______
> 5. What happens to the job of the whole? ______

> [!check]- Answer & Why  
> 3. Ana and Ben work as before, because everything they need still reaches them.  
> 4. Cruz receives correct drinks but cannot tell whose is whose.  
> 5. The job fails, apart from lucky guesses.
>
> A link does not have to vanish to cause trouble. **What it carries** matters too.

#### Step 5: The general rule

The café's **function** is what the whole gets done: getting the right drink to the right person. No worker does that alone. The function **emerges from interaction**, meaning it comes from the parts working *together* through their links.

> **Rule:** What a system does depends on what its parts can do **and** how they are connected. To predict the effect of a change, trace it along the links.

### First-Principles Mechanism & Misconceptions

#### Why the rule holds

A part can only work with what reaches it. Remove a part or a link, and everything that relied on it further along the arrows goes without. That is why a small change in one place can show up as a failure somewhere else.

The rule does **not** say that parts are unimportant. If Ben forgets how to make coffee, the café fails however good the links are.

It also has a limit: your prediction is only as good as your picture. If there were a second way for orders to reach Ben, the answer to the Entry Prediction could change.

#### Misconception 1: "List the parts and their jobs, and you have explained the whole"

**Predict.** A café employs an order-taker, a drink-maker and a money-handler. The money-handler leaves. Do customers still get drinks? Commit to yes, no, or can't tell.

**Refute.** You can't tell. Compare two cafés with those same jobs, where Ana handles both the order-taking or the money.

```mermaid
flowchart TB
    subgraph P["Café 1: order and pay at the front"]
        direction LR
        P1["Customer"] --> P2["Ana: takes money and writes ticket"]
        P2 -->|ticket| P3["Ben: makes drink"]
        P3 --> P4["Cruz: delivers"]
    end
    subgraph Q["Café 2: order at the bar, pay at the exit"]
        direction LR
        Q1["Customer"] -->|order| Q2["Ben: makes drink"]
        Q2 --> Q3["Cruz: delivers"]
        Q3 --> Q4["Ana: takes money"]
    end
```

Remove Ana. In Café 1 no drinks arrive. In Café 2 drinks arrive as usual, but nobody collects the money.

**Repair.** List the parts **and** who passes what to whom.

#### Misconception 2: "If removing a part stops something, that part does that thing"

**Predict.** In Café 1, Ana goes home and drinks stop. Was Ana the drink-maker?

**Refute.** She never made a single drink. Ben did, and Ben is still there with nothing to work from.

**Repair.** "Removing Ana stops the drinks" shows that drinks **depend on** Ana in this arrangement. It does not show that she produces them by herself.

#### Back to the man who could write but not read

The same thinking applies to brains, where different areas have to pass information to one another. Dejerine examined the man's brain after his death and argued that the damage had **cut the route** from seeing to knowledge of words.

```mermaid
flowchart LR
    V["Areas that handle sight"] --x|"route cut by damage"| W["Areas that handle word knowledge"]
    T["His own thoughts, or dictation"] --> W
    W --> H["Areas that guide the writing hand"]
```

This is a much simplified sketch. It shows why writing could survive: that path did not need the cut link. Reading did. The man had lost the right half of his view but could still see with the left half, so this was not simple blindness.

Later research shows that damage to a particular patch of the brain, low down and toward the back on the left, can also cause a very similar reading problem. So a lost ability can come from damage to a **part** or to a **link**. The symptom alone may not tell you which. Either way, reading relies on several areas working together, not on one self-contained "reading box."

### Contrasting Cases

| Case | What changes | What happens | What it teaches |
| --- | --- | --- | --- |
| Café 1 | Remove Ana | No drinks | Later steps depended on her |
| Café 2 | Remove Ana | Drinks, but no payment | Same worker, different arrangement, different result |
| Café 1 | Remove only the tickets | No ordered drinks | Every worker can be fine while the whole fails |
| **Non-example:** jar of 20 coins | Remove 1 coin | 19 coins remain | No coin passes anything to another, so the total is simple adding up |

The coin jar is where listing the parts *is* enough. The café is where it is not.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Explain the mechanism  
> How can a whole system fail when every one of its parts is still working?

> [!check]- Answer & Why  
> A part can only work with what reaches it. If a needed link is cut, a perfectly good part gets nothing to act on, and the steps after it go without too. The function depended on the parts **interacting**.

> [!question] 2. Tell them apart  
> Which one has a function that depends on how its parts are linked?  
> (a) A box of 12 pencils.  
> (b) A line of people passing buckets of water from a tap to a garden.

> [!check]- Answer & Why  
> **(b).** Water reaches the garden only if each person receives a bucket and passes it on. Move one person out of reach and the delivery stops. In (a), removing a pencil leaves 11 pencils, and no other pencil is affected.

> [!question] 3. Judge a new headline  
> This headline is invented: *"Brain's song-naming centre found: people with damage to this spot can't name familiar tunes."*  
> What does the finding support, what does it not support, and what would you want to know?

> [!check]- Answer & Why  
> **Supports:** naming tunes depends in some way on that spot.
>
> **Does not support:** that the spot names tunes all by itself. It could be one component in a chain, or it could hold a link between components.
>
> **Worth knowing:** Can these people still hear the tune? Do they recognise it as familiar? Can they name other things, such as pictures? The answers help show which step or hand-off is failing.

> [!question] 4. Link to your own experience  
> This is the first unit, so the link is to everyday forgetting. You meet someone, and the next day you cannot say their name. A friend says, "Your name part is faulty." Give a better analysis.

> [!check]- Answer & Why  
> Saying a name later takes several steps: catching it when spoken, keeping it, connecting it to the face, and getting it out when you see that face. Trouble at any step or hand-off could give the same result. Perhaps the room was noisy and you never caught the name. One failure does not show that a single "name part" exists or is faulty.

### Retention Anchors

**Primitives**

- **Component (node):** a part.
- **Connection (link):** how one part passes something to, or affects, another.
- **Function:** what the whole gets done, emerging from parts interacting.

**Causal edges**

- Change a part or link → whatever relies on it further along is affected.
- Same parts, different links → possibly a different result from the same removal.
- To predict: name the job → make one change → trace the links → state the outcome.

**Refuted misconceptions**

- ✗ "A list of parts explains the whole." ✓ You also need the links.
- ✗ "Removing X stops Y, so X does Y." ✓ Y depends on X; X may only supply or connect.
- ✗ "One brain area is a self-contained box for one ability." ✓ Abilities such as reading rely on areas working together.

## Many Routes at Once: Backups, Bottlenecks, and Loops

## Many Routes at Once: Backups, Bottlenecks, and Loops

**Quick refresher:** a system is a set of **components** (nodes) joined by **connections** (links), and what it does comes from how they work together.

### Advance Organizer

You can already name the parts and links of a system. Now you will ask what happens when work flows through them:

- Which jobs can happen at the same time?
- What happens if one part disappears?
- Where does work pile up?
- Can a result change what happens next?

Brains are networks too, so these questions help you judge claims such as "Scientists find the one spot that controls X."

> [!question] Entry Prediction  
> A café has one order desk, two baristas who can each make any drink, and one cook who makes sandwiches. One barista goes home. What will customers notice?
>
> **A.** The café stops. **B.** Drinks disappear. **C.** Drinks get slower. **D.** Nothing. **E.** You need more information.
>
> Choose one and say why before opening the answer.

> [!check]- Answer & Why  
> **E.** The other barista can still make drinks, so drinks do not disappear. Whether customers notice a delay depends on how many drink orders arrive. In a quiet hour they may notice nothing, and in a rush they will wait longer.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete café

The order desk sends each order to the right worker. Drinks go to Ana or Ben, and sandwiches go to Cy. A screen counts the orders still waiting. When more than 5 are waiting, the desk pauses new orders until the line shrinks.

Each worker has a **capacity**, which means the most they can handle in a given time.

#### Step 2: The same café as a network

```mermaid
flowchart LR
    C(["Customers"]) --> D["Order desk<br/>up to 120 orders per hour"]
    D -->|drink order| A["Ana: drinks<br/>30 per hour"]
    D -->|drink order| B["Ben: drinks<br/>30 per hour"]
    D -->|sandwich order| Y["Cy: sandwiches<br/>20 per hour"]
    A --> DO(["Drinks served"])
    B --> DO
    Y --> SO(["Sandwiches served"])
    A -. waiting count .-> S["Queue screen"]
    B -. waiting count .-> S
    Y -. waiting count .-> S
    S -. "over 5 waiting: pause orders" .-> D
```

#### Step 3: Name the four patterns

| Term | Plain meaning | In the café |
| --- | --- | --- |
| **Parallel processing** | Several pieces of work are handled at the same time | Ben makes a drink while Cy makes a sandwich |
| **Redundancy** | More than one part can do the same job, so there is a backup | Ana and Ben can each make any drink |
| **Bottleneck** | A limited stage where work arrives faster than it can be handled, so it waits in line | Cy, if 30 sandwich orders arrive in an hour |
| **Feedback loop** | A result travels back and changes what an earlier part does next | Long queue → desk pauses orders → queue shrinks |

Parallel processing and redundancy are different. Ben and Cy work in parallel, but neither can cover for the other.

#### Worked Example 1: Cy leaves

For the counting examples, assume one item per order, evenly spaced orders, and the screen switched off.

1. **Find the outputs.** There are two: drinks and sandwiches. *Why:* one can survive while the other fails.
2. **Look for another route.** Drinks still have routes through Ana and Ben. Sandwiches have none. *Why:* nobody else can do Cy's job.
3. **Name the result.** This is **partial loss**: one ability is gone while another remains.

#### Worked Example 2: Ana leaves

1. **Look for another route.** Ben can still make drinks, so no output is lost.
2. **Check a quiet hour.** 20 drink orders arrive and Ben can make 30. He keeps up, so there is **no visible change** in drink service.
3. **Check a rush hour.** 50 drink orders arrive and Ben can make 30. After one hour, $50 - 30 = 20$ orders are still waiting. This is a **slowdown**.

The same loss gives two different results because the amount of work differs.

#### Faded Example: Now you finish it

> [!question] Your turn  
> The café hires Dee, a second sandwich cook who makes 20 per hour. Then Cy leaves during an hour with 30 sandwich orders.
>
> 1. Is there another route? *Yes, through Dee.*
> 2. Can that route keep up? **You decide.**
> 3. What is the result, and how many orders are waiting after one hour? **You decide.**

> [!check]- Answer & Why  
> Dee cannot keep up, because 30 arrive and she makes only 20. The result is a **slowdown**, with $30 - 20 = 10$ orders waiting. Sandwiches are not lost, since a route still exists. The backup is real but too small for this load.

#### The abstract rule

Apply this to **each output separately**.

```mermaid
flowchart TD
    Q1{"After the loss, is there still<br/>a route to this output?"}
    Q1 -->|No| L["This output is lost"]
    Q1 -->|Yes| Q2{"Can the remaining route<br/>keep up with arriving work?"}
    Q2 -->|No| SL["Slowdown: work queues"]
    Q2 -->|Yes| N["No visible change at this load"]
    L --> Q3{"Are all outputs lost?"}
    Q3 -->|Yes| T["Total failure"]
    Q3 -->|No| P["Partial loss"]
```

### First-Principles Mechanism & Misconceptions

#### Why queues form

A part with limited capacity can finish only so much in an hour. If more work keeps arriving than it finishes, the extra has nowhere to go but into a line.

Two jobs can run side by side when they use separate parts with enough capacity. They must wait, or slow each other down, when they need the same limited part.

An **only route** and a **bottleneck** are not the same thing. Every café order passes through the desk, so losing it stops everything. But at 65 orders per hour the desk is not a bottleneck, because it can handle 120.

**Limits of this model:**

- A backup helps only if it can really do the same job and is still connected.
- If one output needs *both* of two branches, such as a meal deal with a drink and a sandwich, losing either branch stops that output.
- Real systems may adjust over time. The rule above predicts what happens before any adjustment.

#### Misconception 1: "A working system needs one central boss"

> [!question] Predict  
> Which part of the café decides everything? If no part does, how can the line be kept under control?

> [!check]- Answer & Why  
> **Refute:** no part decides everything. The desk routes orders, each worker decides how to do their own task, and the screen only reports a count.
>
> **Repair:** control can come from the links. The feedback loop limits the line without a manager watching. A bottleneck is also not a boss: it limits how fast work flows, which is different from deciding what everyone does.

#### Misconception 2: "If removing it changes nothing, it did nothing"

> [!question] Predict  
> Ana leaves during a quiet hour and service looks the same. Was Ana doing nothing?

> [!check]- Answer & Why  
> **Refute:** before leaving, Ana could have been making real drinks. Ben can absorb her share only while orders stay within his capacity.
>
> **Repair:** say "no visible change **in this task, at this load**." To find what a backed-up part contributes, you might need a heavier load or a different task.

#### Misconception 3: "If losing a part stops a job, that part does the job by itself"

> [!question] Predict  
> Remove the order desk and no drinks come out. Does the desk make the drinks?

> [!check]- Answer & Why  
> **Refute:** the desk never touches a drink. It is a necessary link on the route.
>
> **Repair:** "needed for a job" is weaker than "does the whole job alone." A job usually depends on several parts, and one part (the desk) can serve several jobs.

#### Does this apply to brains?

The same four patterns appear, though the café is far simpler.

- **Parallel:** the brain handles an object's color and movement partly through different sets of parts, which work at the same time and exchange messages.
- **Bottleneck:** in laboratory tasks, when two signals arrive a fraction of a second apart and each needs its own response, the second response is usually delayed. Researchers still debate whether this reflects a strict one-at-a-time stage or a shared, limited capacity.
- **Feedback:** while you reach for a cup, seeing your hand lets you correct its path.
- **Redundancy:** some abilities have partial backup. How much differs from one ability to another, and it is not guaranteed.

**Where the comparison breaks:** brain parts are not workers with neat job titles. Many take part in several abilities, and links often carry messages backward as well as forward.

### Contrasting Cases

| Case | Pattern | What to notice |
| --- | --- | --- |
| Walking while chatting | Parallel processing | The two activities usually run together with little visible trouble |
| Writing a message while following a story someone is telling | Competition for limited capacity | One or both often slow down or lose detail |
| Adjusting a shower until it feels right | Feedback loop that **corrects** | Feeling the water changes your next turn of the knob |
| A microphone squealing near its speaker | Feedback loop that **amplifies** | Sound goes out, comes back in and gets louder again |

**Non-examples that look similar:**

| Looks like | Why it is not |
| --- | --- |
| Ben and Cy as "backups" | They work at the same time but do different jobs, so there is no redundancy |
| A queue screen that nobody reads or uses | Information leaves, but nothing earlier changes, so no loop is completed |

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Losing a part can cause total failure, partial loss, slowdown or no visible change. What two things do you check to tell which, and how?

> [!check]- Answer & Why  
> Check **routes** and **capacity**, for each output. If no route remains, that output is lost: all outputs lost means total failure, and only some means partial loss. If a route remains but cannot keep up, work slows and queues. If it can keep up, you see no change at that load.

> [!question] 2. Discrimination  
> Name the pattern, if any.
>
> - (a) Either of two gate scanners can read any ticket.
> - (b) One person paints a fence while another mows the lawn.
> - (c) Hundreds of fans try to leave by one narrow stairway.
> - (d) A heater switches off when the room is warm and on again when it cools.
> - (e) A sign shows the temperature, and nothing responds to it.

> [!check]- Answer & Why
>
> - (a) **Redundancy**, because both can do the same job. They may also work in parallel.
> - (b) **Parallel processing** without redundancy, since the jobs differ.
> - (c) **Bottleneck**, because people arrive faster than the stairway lets them through.
> - (d) **Feedback loop**, because the room's temperature changes what the heater does next.
> - (e) **None of the four.** The information never changes an earlier step.

> [!question] 3. Novel transfer  
> In a library, every returned book goes through one slot to either of two scanners (40 books per hour each), then to one shelver (60 per hour). The scanners also send each title to a holds desk, which texts readers whose books are ready. 70 books arrive per hour.
>
> - (a) Where do books queue when everything works?
> - (b) One scanner breaks. Where is the main queue now?
> - (c) The holds desk closes. What kind of loss is this?

> [!check]- Answer & Why
>
> - (a) At the **shelver**. The scanners handle 80 per hour, but the shelver handles 60, so 10 more books wait each hour.
> - (b) At the **remaining scanner**. It handles 40, so 30 more books wait each hour. The shelver now receives only 40 and keeps up. A bottleneck can move when the network changes.
> - (c) **Partial loss.** Books are still shelved, but the texts stop.

> [!question] 4. Judge the headline  
> "Volunteers did fine with one brain area temporarily switched off, proving the area is useless." What is wrong with this reasoning?

> [!check]- Answer & Why  
> "Did fine" shows only no visible change in the tasks that were tested, under those conditions. Another part may have covered the job, the task may have been too light to reveal a slowdown, or the area may matter for an ability nobody tested. The headline does not show which of these is true, and it does not show that the area does nothing.

> [!question] 5. Spiral link: parts and links  
> Keep every café part, but cut the link from the queue screen back to the order desk. What changes, and what does that show about systems?

> [!check]- Answer & Why  
> The screen can still count, and the workers can still work, but a long line no longer pauses new orders. During a rush, accepted orders can keep piling up. Keeping the line in check came from the **interaction** of screen, desk and workers, so changing one link changes what the system does.

### Retention Anchors

**Primitives**

- **Parallel processing:** work handled at the same time.
- **Redundancy:** another part can do the same job.
- **Bottleneck:** work arrives faster than a limited stage handles it.
- **Feedback loop:** a result changes what an earlier part does next.

**Causal edges**

- No remaining route → that output is lost.
- Backup with too little capacity → slowdown.
- Backup with enough capacity → no visible change at that load.
- Arrivals above capacity → growing queue.

**Refuted misconceptions**

- A working system does **not** necessarily need a central boss.
- No visible change does **not** mean no contribution.
- Being needed for a job does **not** mean doing it alone.

## The Neuron: A Cell That Sends Pulses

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

## Go, Brake, and Adjustable Connections

## Go, Brake, and Adjustable Connections

### Advance Organizer

You are building a toolkit for judging claims about the brain. So far you have two pieces.

- **Systems:** parts (nodes) are joined by connections, and what the whole does emerges from how they interact.
- **Neurons:** a neuron is a cell that sends brief pulses called spikes, and it passes signals to other cells at junctions called synapses, using chemicals called neurotransmitters.

This unit answers the next question. **A neuron gets messages from many others at once, so what decides whether it sends its own spike?** And how can the same cells behave differently after practice?

| Step in this chapter | What it gives you |
| --- | --- |
| Many routes at once | How a set of connected parts behaves |
| The neuron | What one part does |
| **Go, brake, and strength (here)** | **How parts combine, and how the combination can change** |
| Fair tests (next) | How to check what caused a difference |

> [!question] Entry Prediction  
> A cell called R is receiving signals from two other cells, and R is firing. A third cell that connects to R now starts firing too. Will R fire more, fire less, or can you not tell? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **You cannot tell yet.** You need to know whether the third cell pushes R *toward* firing or *away from* firing, and how strongly. "More cells are active" does not say which way R will go.

### Intuition to Formalism

#### Step 1: A concrete scene

You feel the urge to grab your phone in class. Picture a toy **circuit** (a few connected neurons) with one receiving cell, **R**. When R fires, you reach.

| Sending cell | Fires when | Effect on R | Strength |
| --- | --- | --- | --- |
| B | the phone buzzes | go | 3 |
| G | the screen glows | go | 2 |
| T | the teacher looks your way | brake | 3 |

- An **excitatory input** ("go") pushes the receiving cell toward firing.
- An **inhibitory input** ("brake") pushes it away from firing.
- **Synaptic strength** is how big a push one connection gives.
- The **firing threshold** is the total push R needs before it fires. Here it is 4.

This is a cartoon. A real urge involves huge numbers of cells, and real pushes do not come in neat whole numbers.

#### Step 2: The picture

In the diagram below, arrows are "go" connections and the line ending in a cross is the "brake".

```mermaid
flowchart LR
    B["B: phone buzzes"] -->|"go 3"| R["R: fires if total is 4 or more"]
    G["G: screen glows"] -->|"go 2"| R
    T["T: teacher looks"] --x|"brake 3"| R
    R --> A["Reach for phone"]
```

#### Step 3: Worked example

Assume all signals arrive at the same moment. Add the "go" strengths, subtract the "brake" strengths, then compare with 4.

| Moment | Senders firing | Total | R | Why |
| --- | --- | --- | --- | --- |
| 1. Buzz only | B | $3$ | silent | One push is too small |
| 2. Buzz and glow | B, G | $3+2=5$ | **fires** | Two small pushes add up past 4 |
| 3. Buzz, glow, teacher looks | B, G, T | $3+2-3=2$ | silent | The brake pulls the total below 4 |

Compare moments 2 and 3. Moment 3 has **more** cells sending spikes, yet R does **less**. T is working hard, and its work is to hold R back.

#### Step 4: Your turn, with the same cells and a stronger connection

After weeks of checking every buzz, suppose the B-to-R connection grows from 3 to 5. No cell is added or removed.

> [!question] Faded step 1  
> The phone buzzes. No glow, no teacher. Does R fire?

> [!check]- Answer & Why  
> **Yes.** The total is $5$, which passes 4. Before the change, a buzz alone gave only $3$. The same signal now produces a different result because one connection is stronger.

> [!question] Faded step 2  
> Buzz, glow, and the teacher looks. Does R fire? Say what this means for the brake.

> [!check]- Answer & Why  
> **Yes.** $5+2-3=4$, which reaches the threshold. The brake is exactly as strong as before, but it is no longer enough. Whether a brake works depends on what it is up against.

#### Step 5: The general rule

$$
\text{total} = (\text{go pushes arriving}) - (\text{brake pushes arriving})
$$

$$
\text{the cell fires if total} \geq \text{threshold}
$$

The symbol $\geq$ means "is at least". Only senders that are firing contribute a push. Changing the strengths changes which combinations of senders reach the threshold.

### First-Principles Mechanism & Misconceptions

#### Why it works

1. A sending cell spikes and releases neurotransmitter at the synapse.
2. The chemical lands on **receptors**, which are docking proteins on the receiving cell.
3. Depending on the chemical and the receptor, the receiving cell is nudged toward firing or away from it.
4. The receiving cell combines the nudges that arrive close together in time.
5. Use can change a synapse's strength, for example by changing how much chemical is released or how many receptors receive it.

In the adult brain, the most common "go" chemical is glutamate and the most common "brake" chemical is GABA. A change in strength usually makes a "go" or "brake" connection bigger or smaller, without swapping one for the other.

#### Where the simple rule stops

- **Timing matters.** Pushes that arrive far apart may not add up.
- **Location matters.** Some brakes do more than subtract: they weaken the effect of nearby "go" signals.
- **Rate matters.** Real cells can fire faster or slower, and our cartoon only says "fires" or "silent".
- **Not every chemical is a plain go or brake.** Some, including dopamine, largely adjust how strongly cells respond. That is one reason "dopamine is the pleasure chemical" is far too simple.
- **Stronger is not automatically better.** A stronger connection can support a useful skill or an unwanted habit.

#### Misconception 1: "Inhibition means that part of the brain is switched off"

> [!question] Predict  
> In moment 3, R is silent. Is the circuit switched off?

> [!check]- Answer & Why  
> **No.**
>
> - **Refute:** B, G, and T are all firing. R is still receiving and combining their signals. One more "go" push of 2 or more would make it fire.
> - **Repair:** Inhibition is an active signal that lowers the push toward firing. It controls *when* and *how much* cells respond.

Brakes also keep the whole system stable. Look at this loop: R excites a brake cell, and that cell then holds R back.

```mermaid
flowchart LR
    S["Go signal"] -->|"go"| R["Cell R"]
    R -->|"go"| K["Brake cell K"]
    K --x|"brake"| R
```

The harder R drives K, the harder K pushes back. This is a feedback loop that limits activity. When braking fails badly, large groups of cells can fire together out of control, which is what happens in many seizures.

#### Misconception 2: "More brain activity always means better performance"

> [!question] Predict  
> A headline says: "Brain scans show Group A's brains were more active than Group B's, so Group A is better at the task." Does that follow?

> [!check]- Answer & Why  
> **No.**
>
> - **Refute:** In your circuit, more active senders can mean a silent receiver. Extra activity may be braking, effort, or signals that do not help.
> - **Measurement limit:** The common scan called fMRI tracks changes linked to blood oxygen. It does not record spikes directly, and the bright patch alone does not tell you whether the signals were "go" or "brake".
> - **Practice:** In some studies, practiced people do better while showing *less* activity in some areas. In other cases activity rises.
> - **Repair:** To know who performs better, measure performance. Activity is not a score.

### Contrasting Cases

Both circuits below have the same wiring: senders X and Y each send "go" to one receiver with threshold 4. Only the strengths differ.

| Firing | Circuit 1: strengths 5 and 5 | Circuit 2: strengths 2 and 2 |
| --- | --- | --- |
| X only | $5$: fires | $2$: silent |
| Y only | $5$: fires | $2$: silent |
| X and Y | $10$: fires | $4$: fires |
| **Job done** | "Either one is enough" (a backup) | "Both are needed" (an agreement check) |

The parts list does not tell you the job. A cell's role depends on **what connects to it, how strongly, and what is active right now**. So be wary of any claim that one spot or one cell type does one fixed thing all by itself.

**Non-example: a quiet "go" sender is not a brake.** Return to the phone circuit with its original strengths (B is 3).

| Situation | Total | What is holding R back |
| --- | --- | --- |
| B fires, G quiet, T quiet | $3$ | A missing push. G adds 0 |
| B and G fire, T fires | $2$ | A real brake. T subtracts 3 |

R is silent in both rows, but for different reasons. Silence in the output does not tell you whether braking occurred.

### Exit Check

Answer from memory before opening each box.

> [!question] 1. Mechanism recall  
> Explain how a circuit's behavior can change without gaining a single cell.

> [!check]- Answer & Why  
> Synaptic strengths can change, which changes how big a push each connection gives. A different set of active senders can then reach the threshold. The Circuit 1 and Circuit 2 comparison shows this: identical wiring, different job.

> [!question] 2. Discrimination  
> A receiver has threshold 4. Sender P alone makes it fire. When sender Q fires together with P, the receiver is silent. Later, Q is quiet and P is also quiet, and the receiver is silent. In which situation is there evidence of braking?

> [!check]- Answer & Why  
> **Only when P and Q fire together.** Adding Q's activity stopped a response that P produced alone, so Q is acting against firing. When both are quiet, there is simply no push. Silence alone is not evidence of a brake.

> [!question] 3. Novel transfer: a brake on a brake  
> Each receiver below has threshold 3.
>
> - Cell Z gets "go" 5 from a sender that always fires, and "brake" 4 from cell Y.
> - Cell Y gets "go" 5 from another sender that always fires, and "brake" 4 from cell X.
>
> What does Z do before X fires, and after X starts firing?

> [!check]- Answer & Why
>
> - **Before:** Y gets $5$ and fires. Z gets $5-4=1$ and is silent.
> - **After:** Y gets $5-4=1$ and goes silent. Z gets $5$ and **fires**.
>
> X is a braking cell, yet turning it on turned Z on, because X braked Z's brake. You cannot read a circuit's output from one connection alone.

> [!question] 4. Judge a claim  
> An advertisement says: "Our focus app works by shutting off your brain's brakes, so your whole brain can fire at full power." Is this plausible as a way to improve focus?

> [!check]- Answer & Why  
> **It is not plausible.** Focus involves favoring some signals and holding others back, and braking is part of how that happens. Removing brakes broadly would let irrelevant signals through and could destabilize activity. "More firing" is not the same as better function. The claim would also need a direct measure showing that users focus better.

> [!question] 5. Spiral link: backups and bottlenecks  
> Senders S1 and S2 each give "go" 5 to a middle cell M (threshold 4). M is the only route to the output. A brake of strength 8 onto M now starts firing. Does having two senders protect the output?

> [!check]- Answer & Why  
> **No.** M gets $5+5-8=2$, which is below 4, so M is silent and nothing reaches the output. The two senders back each other up, but M is still a **bottleneck**. Redundancy at one stage does not protect against control at a narrower stage.

### Retention Anchors

**Primitives**

- Excitatory input: pushes toward firing.
- Inhibitory input: pushes away from firing.
- Synaptic strength: the size of a connection's push, and it can change.
- Threshold: the total push needed to fire.

**Causal edges**

- Active "go" minus active "brake", compared with threshold → spike or silence.
- Use can change strength → different combinations now cause firing → different behavior from the same cells.
- Receiver drives a brake that feeds back onto it → activity is limited.
- Brake on a brake → the final cell can be released to fire.

**Refuted**

- "Inhibition is an off switch." It is an active signal.
- "More activity means better." Direction, timing, and performance matter.
- "One part, one fixed job." Role depends on connections and current activity.

**One question to ask any brain claim:** *More of which signal, acting on what, and did anyone measure the result that matters?*

## Fair Tests: What Actually Caused the Difference?

## Fair Tests: What Actually Caused the Difference?

### Advance Organizer

**Where you are:** This is Unit 5 of the Starter Kit. So far you have seen that behaviour emerges from interacting parts, and that neurons signal through synapses whose strength can change.

**The problem:** Headlines say things like "Sleep boosts memory" or "This app sharpens focus." Knowing that synapses *can* change does not tell you that *this* activity changed anything.

**What you will be able to do:** When you read "X improves Y," you will offer another explanation for the result, then design a comparison that could rule it out.

Two plain words to start:

- The **outcome** is what gets measured, such as words remembered.
- An **intervention** is something done on purpose to change an outcome, such as a nap or an app.

> [!question] Entry Prediction  
> A survey finds that students who sleep longer remember more words on a quiz. Does this show that sleeping longer *caused* the better memory?
>
> Choose **yes**, **no**, or **can't tell**, and say why before opening the answer.

> [!check]- Answer & Why  
> **Can't tell.** Sleep might help memory, but the survey only shows that the two go together. Other arrangements of causes could produce the same result. If you answered "yes" because sleep seems helpful, notice that the belief came from somewhere other than this survey.

### Concrete-to-Abstract Model

#### The case: one result, three stories

Imagine a survey of 200 students (the numbers are invented for teaching). Everyone learns 20 words and is tested the next day.

| Group | Students | Average words recalled | Percentage |
| --- | --- | --- | --- |
| Slept 8 hours or more | 100 | 16 of 20 | 80% |
| Slept less than 8 hours | 100 | 12 of 20 | 60% |

The gap is 4 words. At least three stories could produce it:

```mermaid
flowchart TB
  subgraph A["Story 1: sleep helps recall"]
    direction LR
    S1["Longer sleep"] --> R1["Better recall"]
  end
  subgraph B["Story 2: the arrow points the other way"]
    direction LR
    R2["Words stick easily"] --> D2["Studying ends early"] --> S2["Longer sleep"]
  end
  subgraph C["Story 3: something else drives both"]
    direction LR
    Z["Low stress"] --> S3["Longer sleep"]
    Z --> R3["Better recall"]
  end
```

The survey numbers cannot tell these stories apart. More than one story can also be true at once.

#### Naming what you saw

- **Correlation versus causation.** A *correlation* means two things go together: knowing one helps you guess the other. *Causation* means that changing one, with everything else left alike, changes the other.
- **Confound.** A *confound* is some other factor that differs between the groups and could affect the outcome. Stress in Story 3 is a possible confound.

Story 2 is also a rival explanation, but it is not a confound. It is the cause running backwards.

#### Building a fair test

To find out what sleep does, you have to *change* sleep yourself and see what follows. Two tools make the comparison fair.

- **Control condition:** the comparison version of the experience, matching the intervention as closely as possible except for the ingredient being tested.
- **Random assignment:** chance, such as a shuffle or coin flip, decides which condition each person gets. Neither the volunteers nor the researcher picks.

Chance pays no attention to stress, study habits or memory skill. These therefore tend to spread across both groups, especially when the groups are large. The balance is not guaranteed to be perfect.

```mermaid
flowchart TD
  V["60 volunteers learn the same 20 words"] --> F{"Chance decides"}
  F -->|"30 people"| A["Night 1: sleep"]
  F -->|"30 people"| B["Night 1: stay awake"]
  A --> A2["Night 2: sleep"]
  B --> B2["Night 2: sleep"]
  A2 --> T["Same test at the same time"]
  B2 --> T
  T --> C["Compare the two groups"]
```

Why include a second night? If you tested the next morning, the awake group would be exhausted *during the test*. Their low score might come from tiredness at that moment, not from what happened to the memory overnight. The second night lets both groups rest first.

Suppose the sleep group recalls 15 words on average and the awake group 12. The 3-word gap is now much better evidence that sleep on the first night mattered. One rival remains: staying up may have been stressful, and stress may have had its own effect. A further study could check that.

> **The invariant:** A difference in outcomes points to X only as far as X is the only thing that consistently differs between the groups.

Random assignment deals with **who** is in each group. The control condition deals with **what happens** to each group. A strong test needs both.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the focus app

> "Focus app works! Users scored 25% higher on an attention test after 4 weeks."

Fifty users averaged 40 points before and 50 points after.

| Step | What to do | Why |
| --- | --- | --- |
| 1. Name X and Y | X is using the app. Y is the attention test score. | You need to know which cause is being claimed. |
| 2. Check the arithmetic | The gain is 10 points, and 10 ÷ 40 = 25%. | The number can be correct while the explanation is wrong. |
| 3. Find rivals | People got better at the test by taking it twice. They expected to improve and tried harder. Their lives became calmer during those weeks. | Each could raise scores without the app training focus. |
| 4. Design the control | Another group plays an ordinary phone game for the same time, is told it may help focus, and takes both tests on the same days. | Test practice, expectations and passing time now apply to both groups. |
| 5. Assign by chance | Shuffle the volunteers into the two groups. | Keen or naturally focused people cannot gather in the app group by choice. |

Now suppose the results look like this:

| Group | Before | After | Gain |
| --- | --- | --- | --- |
| Focus app | 40 | 50 | 10 points |
| Ordinary game | 40 | 48 | 8 points |

The app's **extra** gain is 10 − 8 = **2 points**, which is 5% of the starting score, not 25%. Most of the improvement also happened without the app. A gap this small would need more evidence before you trusted it.

#### Faded practice: your turn

> "Morning exercise sharpens attention! Members of a school's optional exercise club get distracted less in class."

Already done for you:

- **X:** morning exercise. **Y:** how often a student gets distracted in class.
- **One rival:** students who sleep well find it easier to get up for the club *and* get distracted less.

> [!question] Complete the test
>
> 1. What should the control group do?
> 2. How should students be put into groups?
> 3. What result would support the headline?

> [!check]- Answer & Why
>
> 1. **Control:** attend a club at the same hour, with similar adult attention and company, but without exercise (for example, board games). This keeps early rising and belonging to a club alike in both groups.
> 2. **Assignment:** take students willing to join either club and let chance choose. Good sleepers then tend to be spread across both groups.
> 3. **Support:** the exercise group gets distracted noticeably less than the board-game group, counted the same way for both.
>
> A control where students simply sleep in would change several things at once: exercise, wake-up time and social contact. You would not know which one mattered.

#### Misconception repair

**"If two things go together, one must cause the other."**  
Ice cream sales and sunburns can rise together. Banning ice cream would not protect your skin, because sunny weather can drive both. A correlation is a reason to investigate. It does not rule causation out, and it does not settle it.

**"It improved from before to after, so the intervention worked."**  
"Before and after" tells you that something changed, not why. Ask what would have happened over the same period *without* the intervention. The control group is your estimate of that.

#### A brain picture does not change the rule

Suppose a headline says: "Scans prove meditation builds focus: meditators show more activity in attention-related areas."

An *fMRI* scan tracks blood-oxygen changes linked to nerve-cell activity. It does **not** record spikes directly, and its coloured patches are calculated from those blood signals.

If the study only compared people who already meditate with people who do not, it is still a correlation. People who found it easier to focus may have been more likely to keep meditating. Also, a highlighted area is not a self-contained "focus box," since functions emerge from many connected parts working together.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Why does random assignment help show that an intervention caused a difference? Name one problem it does **not** fix.

> [!check]- Answer & Why  
> Chance decides the groups, so people's existing traits cannot steer them into one condition. Those traits tend to balance out, which makes them a less likely explanation for the difference.
>
> It does not fix differences that arise from how the groups are **treated afterwards**. If only one group gets extra attention, expects to improve or is tested while tired, that can still explain the result. Matching conditions handles these.

> [!question] 2. New claim  
> "Rain sounds improve memory! Students who chose to study with rain sounds recalled 18 of 20 words. Students who chose silence recalled 15."
>
> Give one rival explanation, then design a test that addresses it.

> [!check]- Answer & Why  
> **Possible rivals:** students who chose rain sounds may have had quieter rooms to start with, liked studying more or spent longer on the words. The students picked their own groups, so such differences could produce the 3-word gap.
>
> **A fair test:** shuffle volunteers into rain-sound and silence groups. Give both the same words, room, headphones, study time and test. Tell both groups their setting might help, or tell neither. A higher average in the rain group would then be better evidence for the sound itself.
>
> **Limit:** silence tests whether rain beats no sound. To ask whether *rain in particular* matters, compare it with another steady sound at the same volume.

### Retention Anchors

| Core idea | Question to ask |
| --- | --- |
| Correlation versus causation | Did they only observe, or did they change X? |
| Confound | What else differs between the groups and could affect Y? |
| Control condition | Compared with what? |
| Random assignment | Who decided which group each person joined? |

**Causal chain to remember:** chance assignment + matched conditions → fewer rival explanations → stronger case that X changed Y.

**Boundaries:**

- Some things cannot ethically be assigned, such as years of poor sleep. Observational evidence still counts, but rivals need more careful checking.
- A fair test can show **whether** something changed an outcome. It does not by itself show **how** neurons or synapses produced the change.
- One study applies most directly to the kind of people, intervention and outcome it tested.

**Your one-line habit:** *"What else could explain this, and what comparison would tell the difference?"*

## Counting Backwards: Fires Trigger Alarms, but Many Alarms Aren't Fires

## Counting Backwards: Fires Trigger Alarms, but Many Alarms Aren't Fires

### Advance Organizer

**Goal.** When you see a signal, work out how often the thing it points to is really there.

**What you need.** Percentages: 90% of 10 is 9, and 10% of 990 is 99.

**When to use it.** Use this whenever someone moves from "people with X usually show Y" to "this person shows Y, so they probably have X." Headlines about brain scans often make that move.

In the last unit, Fair Tests, you asked, "Did this *cause* a difference?" Here you ask a different question: "I see this signal. How often is the hidden thing really there?"

> [!question] Entry Prediction  
> A brain scanner called fMRI tracks blood-oxygen changes that follow nerve cell activity. It does not record spikes directly.
>
> Suppose 9 out of 10 people who are craving chocolate show extra activity in a made-up brain area, Area A. Your scan shows extra activity in Area A.
>
> What is the chance that you are craving chocolate?  
> (a) 90% (b) About 50% (c) You can't tell yet
>
> Commit to an answer, and say why.

> [!check]- Answer & Why  
> **(c).** The 90% describes *people who are craving*. You asked about *people whose Area A is active*, which is a different group.
>
> To answer, you need to know how common craving is, and how often Area A is active in people who are *not* craving. You will get both numbers in the Faded Example.

### Conceptual Why + Worked Example

All numbers in this unit are invented for practice.

#### The problem

A kitchen smoke alarm rings on **90%** of evenings with a fire. It also rings on **10%** of evenings with no fire (burnt toast, shower steam). A fire happens on **1%** of evenings.

The alarm is ringing. How often does that mean fire?

#### Three ideas

- **Counting out of 1,000 cases** (also called *natural frequencies*): turn percentages into numbers of evenings, people or scans.
- **Base rate:** how common the thing is *before* you see any signal. Here it is 1%.
- **Direction of an "if" statement:** "If there is a fire, the alarm usually rings" is a different claim from "If the alarm rings, there is usually a fire."

#### The steps

| Step | Count | Why |
| --- | --- | --- |
| 1. Start with a crowd | 1,000 evenings | Whole numbers are easier to track than percentages. |
| 2. Apply the base rate | 10 fire, 990 no fire | This sets the size of each group. |
| 3. Apply the first ring rate to fire evenings | 90% of 10 = **9 ring** | The 90% belongs only to the fire group. |
| 4. Apply the second ring rate to no-fire evenings | 10% of 990 = **99 ring** | The 10% belongs only to the no-fire group. |
| 5. Collect every ring | 9 + 99 = **108** | You hear a ring, and it could come from either group. |
| 6. Divide | 9 / 108 ≈ **8%** | Of all the rings, this share are fires. |

#### The same count as a tree

```mermaid
flowchart TD
    A["1,000 evenings"] -->|"base rate 1%"| B["Fire: 10"]
    A -->|"the other 99%"| C["No fire: 990"]
    B -->|"90%"| D["RINGS: 9"]
    B -->|"10%"| E["Silent: 1"]
    C -->|"10%"| F["RINGS: 99"]
    C -->|"90%"| G["Silent: 891"]
    D --> H["All rings: 108, of which fires: 9"]
    F --> H
```

#### The same count as a table

|  | Rings | Silent | Total |
| --- | --- | --- | --- |
| **Fire** | 9 | 1 | 10 |
| **No fire** | 99 | 891 | 990 |
| **Total** | 108 | 892 | 1,000 |

The direction of the "if" decides which total goes on the bottom:

- **If fire, how often a ring?** Read across the *Fire row*: 9 out of 10, or 90%.
- **If a ring, how often fire?** Read down the *Rings column*: 9 out of 108, or about 8%.

The top number is 9 both times. The group you divide by changes.

In general:

$$
\text{share of rings that are fires} = \frac{\text{fire and ringing}}{\text{all ringing}}
$$

The alarm is still useful: it moved the chance of fire from 1 in 100 to about 8 in 100. You should get up and check. You just shouldn't assume the house is burning.

#### Change only the base rate

The alarm stays exactly the same.

| Base rate of fire | Rings with fire | Rings without fire | Share of rings that are fires |
| --- | --- | --- | --- |
| 1% | 9 | 99 | about 8% |
| 10% | 90 | 90 | 50% |
| 50% | 450 | 50 | 90% |

"It rings in 90% of fires" cannot tell you what a ring means. When fire is rare, a small percentage of the huge no-fire group can outnumber a large percentage of the tiny fire group.

**The tempting mistake:** "Most cases of X show signal Y, so seeing Y means X is probably happening." The first row breaks it: 90% of fires ring the alarm, yet about 92% of rings have no fire.

### Faded Example

Now return to the headline: **"Scan reveals you're craving chocolate."**

- Out of all people scanned, 20% are craving chocolate.
- Area A is active in 90% of people who are craving.
- Area A is also active in 30% of people who are *not* craving, because it responds during other things too, such as surprise or close attention.

> [!question] Fill in the blanks
>
|  | Area A active | Area A quiet | Total |
| --- | --- | --- | --- |
| **Craving** | ___ | 20 | ___ |
| **Not craving** | ___ | 560 | ___ |
| **Total** | ___ | 580 | 1,000 |
>
> 1. Fill the five blanks.
> 2. What share of people with an active Area A are craving?
> 3. Is the headline justified?

> [!check]- Answer & Why
>
|  | Area A active | Area A quiet | Total |
| --- | --- | --- | --- |
| **Craving** | 180 | 20 | 200 |
| **Not craving** | 240 | 560 | 800 |
| **Total** | 420 | 580 | 1,000 |
>
> The share is 180 / 420, or about **43%**.
>
> **The headline is not justified.** Most people with an active Area A (240 of 420) are not craving. The signal raises the chance from 20% to about 43%, which is a clue and far from a reading of your mind.
>
> **Why:** a brain area is not a single-purpose light bulb. What the brain does emerges from many connected parts working together, and one area can be active during many different activities. The more often it is active without craving, the less its activity tells you about craving.

The same trap applies to "Your phone raises dopamine, so you must be feeling pleasure." Dopamine is a neurotransmitter whose activity also changes with movement, learning and *wanting* something. A dopamine rise is not a pleasure meter.

### Boundary Conditions & Failure Modes

- **A missing number.** If you lack the base rate or either signal rate, the honest answer is usually "can't tell yet."
- **The wrong crowd.** The base rate must fit the case in front of you. If the alarm rings *and* you smell burning wires, 1% no longer describes your situation.
- **Rates that don't travel.** A signal tested on adults lying still in a lab may behave differently in children or in a noisy classroom.
- **Guessed base rates.** Try a low value and a high one. If your conclusion flips, say that it depends on the base rate.
- **A signal that never appears without X.** If the alarm *never* rang without fire, every ring would be a fire. You need evidence for that 0%, and silence still would not guarantee safety.
- **Counting is not a cause test.** The table shows how often two things occur together. To learn whether one causes the other, you still need a fair test with random assignment and a control condition.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: The drowsiness wristband  
> At any given check, 5% of students are drowsy. A wristband buzzes for 80% of drowsy students and for 20% of alert students.
>
> A wristband buzzes. How likely is it that the student is drowsy? Build the counts yourself.

> [!check]- Answer & Why  
> Out of 1,000 checks:
>
> - 50 are drowsy, and 80% of them gives **40 buzzes**.
> - 950 are alert, and 20% of them gives **190 buzzes**.
>
> The share is 40 / (40 + 190) = 40 / 230, or about **17%**.
>
> **Why so low:** alert students are 19 times as common as drowsy ones, so their 20% produces most of the buzzes.

> [!question] Problem 2: The sleep headline (transfer)  
> "80% of students who failed a quiz slept under 6 hours. Short sleep means you'll fail!"
>
> In this class, 10% of students fail. Among those who pass, 40% slept under 6 hours.
>
> 1. What share of short sleepers failed?
> 2. What share of the other students failed?
> 3. Does this show that short sleep *caused* the failing?

> [!check]- Answer & Why  
> Out of 1,000 students:
>
|  | Under 6 hours | 6 hours or more | Total |
| --- | --- | --- | --- |
| **Failed** | 80 | 20 | 100 |
| **Passed** | 360 | 540 | 900 |
| **Total** | 440 | 560 | 1,000 |
>
> 1. 80 / 440, about **18%**. Most short sleepers passed, so "you'll fail" is wrong.
> 2. 20 / 560, about **4%**.
> 3. **No.** Failing is much more common among short sleepers, but this is a correlation. Stress, for example, could be a confound that cuts sleep and also hurts scores.
>
> Don't overcorrect into "sleep doesn't matter." Experiments that randomly assign people to sleep or stay awake after learning have generally found better recall after sleep. That support comes from a fair test, not from this headline.

### Retention Anchors

**Decision trigger.** When you see "most X show Y," ask: *"Of everyone who shows Y, how many have X?"*

**Procedure.** 1,000 cases → split by base rate → apply each signal rate to its own group → collect all the signals → divide.

**Invariants**

- The four inside boxes add up to your starting crowd.
- The bottom of the fraction is the group named after "if."
- The same signal can mean different things when the base rate changes.

**Error traps**

- Reporting "90% of X show Y" as "Y is 90% proof of X."
- Forgetting the people who show Y *without* X.
- Treating one active brain area as proof of one particular thought or feeling.
- Treating "these occur together" as "this causes that."

## Noise, Averaging, and Lucky Hits

## Noise, Averaging, and Lucky Hits

### Advance Organizer

**Where you are:** Chapter 0, unit 7 of 46, in the toolkit for judging brain claims.

**Refresher:** In *Counting Backwards* (ch00.it06), you saw that a fire usually triggers the alarm, but many alarms are not caused by fires.

**Problem this unit solves:** A headline says, "Scientists find that a sound played during sleep boosts memory." Before believing it, you need to ask two questions:

1. Could the measurements have **wobbled** into this result?
2. **How many things** did the researchers try before finding it?

> [!question] Entry Prediction  
> A lab tests 20 different "memory sounds." **None of them does anything.** Each test still has a 5% chance of looking like a success by luck.
>
> About how many "successful" sounds should the lab expect: **0, 1, or 20**? Write down your answer and your reason.

> [!check]- Answer & Why  
> **About 1.** 5% of 20 is $20 \times 0.05 = 1$.
>
> If you said 0, you treated a 5% chance as "never happens." One test rarely fools you, but 20 tests give luck 20 chances. The actual number could be 0, 1, 2, or more. One is the average over many such batches of 20.

### Concrete-to-Abstract Model

#### A case: one neuron, eight tries

Suppose you play the same beep eight times and count one neuron's spikes in the second after each beep. Real neurons give varying counts even when the stimulus is repeated.

For this made-up example, pretend we know the neuron's steady response to the beep is **10 spikes**. The eight counts are:

$$
13,\ 8,\ 11,\ 6,\ 12,\ 9,\ 14,\ 8
$$

Three words describe what is going on:

- A **trial** is one run of the measurement (one beep and one count).
- The **signal** is the steady thing you are trying to find (10).
- **Measurement noise** is the trial-to-trial wobble that hides the signal (+3, −2, +1, and so on).

"Noise" does not mean sound. It also need not mean a broken instrument. The thing being measured, here a neuron, may itself vary.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 300" width="100%" role="img" font-family="sans-serif" font-size="13">  
<title>Eight noisy trials scatter around a steady signal; their average lands close to it (svg_diagram)</title>  
<text x="20" y="22" fill="currentColor">Dashed line: signal (10). Vertical bars: noise. Diamond: average.</text>  
<line x1="55" y1="152" x2="610" y2="152" stroke="currentColor" stroke-width="1.5" stroke-dasharray="7 5" />  
<text x="25" y="157" fill="currentColor">10</text>  
<g stroke="`#d97706`" stroke-width="3">  
<line x1="90" y1="152" x2="90" y2="98" />  
<line x1="145" y1="152" x2="145" y2="188" />  
<line x1="200" y1="152" x2="200" y2="134" />  
<line x1="255" y1="152" x2="255" y2="224" />  
<line x1="310" y1="152" x2="310" y2="116" />  
<line x1="365" y1="152" x2="365" y2="170" />  
<line x1="420" y1="152" x2="420" y2="80" />  
<line x1="475" y1="152" x2="475" y2="188" />  
</g>  
<g fill="`#2563eb`">  
<circle cx="90" cy="98" r="6" />  
<circle cx="145" cy="188" r="6" />  
<circle cx="200" cy="134" r="6" />  
<circle cx="255" cy="224" r="6" />  
<circle cx="310" cy="116" r="6" />  
<circle cx="365" cy="170" r="6" />  
<circle cx="420" cy="80" r="6" />  
<circle cx="475" cy="188" r="6" />  
</g>  
<g fill="currentColor" text-anchor="middle">  
<text x="90" y="86">13</text>  
<text x="145" y="208">8</text>  
<text x="200" y="122">11</text>  
<text x="255" y="244">6</text>  
<text x="310" y="104">12</text>  
<text x="365" y="190">9</text>  
<text x="420" y="68">14</text>  
<text x="475" y="208">8</text>  
<text x="285" y="280">eight single trials</text>  
<text x="570" y="132">10.1</text>  
<text x="570" y="280">average</text>  
</g>  
<path d="M570 140 L580 150 L570 160 L560 150 Z" fill="`#16a34a`" />  
</svg>

Add the counts and divide by 8: $81 \div 8 \approx 10.1$. Single trials miss by as much as 4 spikes. The average misses by about 0.1. This tidy result is constructed, and real averages usually keep more leftover wobble.

#### Why averaging works

**Averaging repeated trials** means adding the results and dividing by the number of trials.

- The signal points the same way every time, so it **stays** in the average.
- Noise goes up on some trials and down on others, so it **partly cancels**.

To see the cancellation, let each trial's noise be either +3 or −3, with equal chance, and unaffected by the other trial. Two trials have four equally likely outcomes:

| Trial 1 noise | Trial 2 noise | Noise left in the average |
| --- | --- | --- |
| +3 | +3 | +3 |
| +3 | −3 | 0 |
| −3 | +3 | 0 |
| −3 | −3 | −3 |

A single trial is **always** off by 3. A two-trial average is off by 3 only **half** the time. More trials make a large leftover error rarer.

**Invariant (the rule that stays true):** with a steady signal and independent, up-and-down noise, more repeats bring the average closer to the signal *on the whole*. The gain slows down: it takes about **4 times** as many trials to halve the typical leftover noise.

**Limit:** averaging cannot remove an error that pushes the same way every time. If your counter always adds 2 spikes, the average of a million trials is still about 2 too high. Averaging also does not remove a confound.

### Worked → Faded Practice + Misconception Repair

#### Worked Example A: sleep and word recall

One volunteer learns a new list of 20 words on each of 10 evenings. Chance decides which 5 nights are full sleep and which 5 are short sleep. Each morning she recalls what she can.

| Sleep | Words recalled | Total | Average |
| --- | --- | --- | --- |
| Full | 14, 11, 15, 12, 13 | 65 | 13 |
| Short | 11, 13, 9, 12, 10 | 55 | 11 |

1. **Look at single nights.** One short night (13) beats one full night (11). *Why it matters:* picking one night from each group could reverse the story.
2. **Average each group.** $65 \div 5 = 13$ and $55 \div 5 = 11$. *Why:* good and bad days partly cancel within each group.
3. **Compare.** The difference is 2 words. *Why:* the short-sleep nights serve as the comparison condition.
4. **Limit the claim.** This suggests better recall after full sleep *for this person on this task*. *Why:* five nights still leave noise, and one volunteer cannot tell us about everyone.

#### When luck passes the test

Researchers usually set a **cutoff** in advance: how big a difference must be before they count it as a finding. Noise can sometimes push an effect that does not exist past that line. This is a **false alarm**, or lucky hit.

A "5% cutoff" here means: *if there is no real effect, the test still passes 5 times in 100 on average.*

Now repeat this across many tests. This is **many-tests multiplication**:

$$
\text{expected false alarms} = \text{number of empty tests} \times \text{chance each one passes}
$$

An **empty test** is one where there is no real effect to find. "Expected" means the long-run average, not a promised count.

#### Worked Example B: sixty sleep sounds

A team tests 60 sounds, each against silence, using a 5% cutoff. Four sounds pass.

1. **Suppose every sound is useless.** *Why:* this shows what luck alone would produce.
2. **Count the tests:** 60. *Why:* the failed tests were chances to get lucky too.
3. **Multiply:** $60 \times 0.05 = 3$. *Why:* each empty test contributes 0.05 of a false alarm on average.
4. **Compare:** 4 passes is close to 3. *Why it matters:* these results are weak evidence that any sound works.
5. **Retest the 4 winners on new data.** If all are empty, expect $4 \times 0.05 = 0.2$ passes. *Why:* a past lucky hit gets no special luck the next time.

#### Faded Example: focus gum

> [!question] Fill the blanks  
> A company checks whether a gum changes 40 different scores (recall, reaction speed, mood, and so on). It uses a 5% cutoff. Three scores pass.
>
> 1. Number of tests: ____
> 2. Chance an empty test passes: ____
> 3. Expected false alarms if the gum does nothing: ____
> 4. What should you conclude, and what should the company do next?

> [!check]- Answer & Why
>
> 1. **40**, because every score checked counts, including those left out of an advertisement.
> 2. **0.05**.
> 3. $40 \times 0.05 = \mathbf{2}$.
> 4. Three passes is not far from what luck gives. This does **not prove** the gum does nothing. The company should name those 3 scores in advance and test them again in new people.

#### Misconception Repair

**Wrong idea 1: "It passed the cutoff, so it cannot be a fluke."**

Passing is exactly what a false alarm does. Also, a 5% cutoff does **not** mean a passing result has only a 5% chance of being a fluke. That reverses the "if" statement.

Use counting. Suppose 1,000 claims are tested, 100 are real, and a real effect passes 80% of the time:

```mermaid
flowchart TD
  A["1,000 tested claims"] --> B["100 real effects"]
  A --> C["900 empty claims"]
  B -->|"80% pass"| D["80 true hits"]
  B -->|"20% fail"| E["20 misses"]
  C -->|"5% pass"| F["45 false alarms"]
  C -->|"95% fail"| G["855 correct rejections"]
  D --> H["125 passing results"]
  F --> H
```

Of 125 passing results, 45 are flukes: $45 \div 125 = 36\%$. The base rate of real effects matters, just as the base rate of fires did.

**Wrong idea 2: "Testing more things can only make findings more trustworthy."**

| What increases? | What it does |
| --- | --- |
| Repeats of **the same question** | Shrinks random noise |
| Number of **different questions** | Gives luck more chances |

At a 5% cutoff, 20 empty tests produce 1 false alarm on average. With 1,000 empty tests, the average is 50. Testing widely can be useful for finding leads, but those leads need a stricter cutoff or a fresh test.

**A famous demonstration:** researchers put a **dead salmon** in a brain scanner and checked about 8,000 tiny spots for a response to pictures. With a 1-in-1,000 cutoff for each spot, 16 passed. Simple multiplication predicts about 8 false alarms. Real counts vary, and neighboring spots can err together. When the researchers properly accounted for the number of tests, the "findings" disappeared. The lesson is about uncorrected testing, not that every scanner result is false.

### Exit Check (Production & Transfer)

> [!question] Explain and apply  
> **Headline:** "Scientists discover 48 brain spots for true love!"
>
> The researchers checked 5,000 spots. Each empty spot had a 1% chance of passing.
>
> 1. How surprising are 48 passing spots? Show the calculation.
> 2. A researcher says, "We averaged many trials, so these cannot be flukes." Explain what averaging does and what it does not do.
> 3. Suggest one stronger check.

> [!check]- Answer & Why
>
> 1. If every spot were empty, expected false alarms would be $5{,}000 \times 0.01 = 50$. Seeing 48 is about what luck alone predicts, so the count gives no good reason to believe in "love spots." It also does not prove that none exists.
> 2. Averaging keeps a steady signal while up-and-down noise partly cancels. Some noise remains, and a cutoff that lets 1% of empty spots pass will still produce about 50 false alarms across 5,000 empty spots. Averaging also cannot fix a same-direction error or a confound.
> 3. Write down the 48 spots and test them in new data. If all are empty, about $48 \times 0.01 = 0.48$ would be expected to pass again. A much stricter cutoff also reduces false alarms, but can miss more real effects.

### Retention Anchors

**Core primitives**

- **Measurement noise:** wobble that hides a signal.
- **Averaging repeated trials:** add the results, then divide by the number of trials.
- **False alarm:** a test passes although there is no real effect.
- **Many-tests multiplication:** empty tests × false-alarm chance = expected false alarms.

**Causal edges**

- More independent repeats → more noise cancellation → a steadier average.
- More empty tests at the same cutoff → more expected false alarms.
- Retesting winners on new data → fewer lucky hits survive.

**Boundary conditions**

- Averaging does not remove bias or confounds, and a changing signal can be blurred by it.
- An expected count is a long-run average, not the exact count in one study.
- A headline that hides the number of tests leaves out information you need.

**Two questions to carry forward:** *How noisy was each measurement? How many chances did luck get?*

## Chapter 0 Synthesis: Starter Kit: Systems, Neurons, and Fair Tests

This chapter asks two linked questions: **how does a system produce a result**, and **how do we know our explanation of it is right?**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    subgraph BUILD["How the system works"]
        P["Parts: neurons"] --> SYS["Connected system"]
        L["Links: synapses"] --> SYS
        SYS --> SUM["Go inputs minus brake inputs"]
        SUM -->|"reaches threshold"| SP["Spikes: rate, timing, which cells"]
        SP --> OUT["Function or behavior"]
        SP -->|"use can change strength"| L
        OUT -->|"feedback"| SUM
        R["Routes and capacity: parallel, backup, bottleneck"] --> OUT
    end

    subgraph TEST["How we check a claim"]
        CH["Change one part or link"] --> CMP["Compare with a control, using random assignment"]
        CMP --> M["Measure the result that matters"]
        M --> N["Handle noise: repeat and average"]
        N --> LUCK["Count the tests, retest winners on new data"]
        LUCK --> CL["Careful causal claim"]
        BR["Base rates: who else shows this signal?"] --> CL
    end

    CH -.->|"acts on"| SYS
    OUT -.->|"is observed by"| M
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first idea when... | Use the second idea when... | Failure mode |
| --- | --- | --- | --- |
| **"Needed for" vs. "does it alone"** | Removing a part disrupts the job | You can show the part completes the whole job unaided | Calling a supply line or relay "the center" for an ability |
| **Parallel processing vs. redundancy** | Work happens at the same time | One part can cover another's job | Assuming two busy routes must be backups |
| **Lost output vs. bottleneck** | No route remains | A route remains, but work arrives faster than it can be handled | Reading a slowdown as total loss, or missing it at low load |
| **Spike size vs. firing rate** | Describing one spike, which is all-or-nothing | Describing how many spikes occur per second | Saying stronger messages use bigger spikes |
| **Inhibition vs. no input** | An active signal pushes away from firing | Nothing is arriving | Missing that braking a brake can release a cell |
| **Control condition vs. random assignment** | You need something to compare against | You need to decide fairly who gets which condition | Having two groups that differed from the start |
| **Confound vs. noise** | Something else differs *systematically* with X | Measurements wobble unpredictably | Trying to average away a confound |
| **Share of X showing Y vs. share of Y having X** | You start with people who have X | You start with people who show Y | Ignoring the base rate and false alarms |
| **Averaging vs. retesting** | You want a steadier estimate | You want to check whether a selected winner holds up | Treating the best of many tries as confirmed |

### Interleaved Practice Set

Before opening an answer, decide which tool or tools the problem needs. In the circuit problems, assume inputs arrive together and simply add.

> [!question] Problem 1: The vanishing backup  
> Messages arrive at 50 per second. Two parallel routes can each handle 30 per second. One route is blocked.
>
> 1. What happens over the next 10 seconds, assuming no messages are dropped and there was no queue at the start?
> 2. What would you see if messages arrived at only 20 per second?
> 3. Someone who saw only the second case says, "The blocked route did nothing." What is wrong?

> [!check]- Answer & Why
>
> 1. Capacity falls from 60 to 30 per second. The queue grows by 50 − 30 = 20 per second, reaching **200 messages** after 10 seconds.
> 2. The remaining route can handle all 20, so no queue builds and output may look unchanged.
> 3. No visible change at a light load does not mean no contribution. The backup has enough capacity for 20 per second, but not for 50.

> [!question] Problem 2: A signal in the scan  
> In a made-up example, 5% of 1,000 people have a certain attention difficulty. A brain-activity pattern appears in 80% of those with it and 10% of those without it.
>
> 1. Of the people showing the pattern, what share have the difficulty?
> 2. Does this show that the pattern *causes* the difficulty?

> [!check]- Answer & Why
>
> 1. With the difficulty: 50 people, of whom 40 show the pattern. Without it: 950 people, of whom 95 show it. The share is 40 / (40 + 95) = 40 / 135, or **about 30%**. Most people with the pattern do not have the difficulty.
> 2. **No.** This is an observed association. The difficulty could affect the activity, the activity could contribute to the difficulty, or something else, such as poor sleep, could affect both.

> [!question] Problem 3: The picture neuron  
> A researcher records one neuron while showing 40 different pictures, and tests each picture for a change in firing. One picture passes a cutoff with a 5% false-alarm chance. Over five showings of 0.5 seconds each, it produced 8, 12, 10, 14, and 6 spikes.
>
> 1. What is the average firing rate for this picture?
> 2. If *none* of the pictures had a real effect, how many would you expect to pass?
> 3. Is this "the neuron that stores the idea of that picture"? What would you do next?

> [!check]- Answer & Why
>
> 1. The total is 50 spikes over 2.5 seconds, or **20 spikes per second**.
> 2. 40 × 0.05 = **2 expected false alarms**, so one winner is unsurprising even with no real effects.
> 3. The claim is not supported. Retest the winning picture on **new trials**, mixed in random order with matched comparison pictures. Even a repeatable response would show selectivity under those conditions, not that this one cell holds a whole idea.

> [!question] Problem 4: Quiet, then loud  
> A cell fires when its total input reaches 10. Inputs A and B each give +6. A brake cell C gives −4.
>
> 1. Does the cell fire with A + B? With A + B + C?
> 2. After practice, A's strength rises to +9. What happens with A + B + C?
> 3. Without that strengthening, how else could the cell be made to fire while A and B stay at +6?

> [!check]- Answer & Why
>
> 1. A + B = 12, so it **fires**. A + B + C = 8, so it **stays silent**.
> 2. 9 + 6 − 4 = 11, so it **fires**. The same cells behave differently because a link's strength changed.
> 3. Add a cell that inhibits C. If it silences C enough to reduce the brake to −2 or weaker, the total reaches at least 10. This is a brake on a brake.

### Novel Transfer Challenge

> [!question] The reef creature's tail  
> An imaginary reef animal pulls in its tail when touched.
>
> - Touch activates two relay cells, R1 and R2, which each send +5 to motor cell M.
> - M fires when its total input reaches 5, and its firing pulls in the tail.
> - In calm water, brake cell B sends M −4.
> - A predator's smell silences B.
>
> 1. Predict whether M fires with and without R1, in both calm water and predator-scented water.
> 2. A student removes R1 from animals in a warm tank, leaves animals in a cool tank untouched, and sees weaker tail pulls in the warm tank. The water is calm in both. What is the problem?
> 3. Design a better test.
> 4. Another student tests in scented water, sees no change after removing R1, and concludes that R1 is useless. Respond.

> [!check]- Answer & Why  
> **1. Predictions**
>
| Water | R1 and R2 both present | R1 removed |
| --- | --- | --- |
| Calm | 5 + 5 − 4 = 6, **fires** | 5 − 4 = 1, **silent** |
| Predator smell | 5 + 5 = 10, **fires** | 5, **still fires** |
>
> **2. The problem:** temperature and tank are confounded with R1 removal. Either could change the tail pull.
>
> **3. A better test:** randomly assign animals to R1 removal or a **sham procedure** (the same handling and surgery without removing R1). Match temperature, housing, touch strength, and smell. Measure the tail pull itself over repeated touches, then average for each animal, watching for changes in response across repeats. Where possible, the person scoring should not know each animal's group. Test calm and scented water separately.
>
> **4. Response:** R2 is enough *when the brake is silenced*, but not in calm water according to this model. **Whether a backup is sufficient can depend on the current state of the circuit.** This also does not make R1 "the tail-pull center": the result depends on both relays, the brake, and M.

**Chapter habit:** trace the links, make one change, predict the result, then ask what comparison could prove your prediction wrong.


# Broken Brains as Experiments: Lesion Dissociations

## Learning Without Remembering: The Mirror-Drawing Case

## Learning Without Remembering: The Mirror-Drawing Case

> **[Inference] Label for this whole unit:** it mixes published findings (cited) with interpretations, predictions and invented practice cases. Tags mark those passages.

### Advance Organizer

**Where you are:** Chapter 1 uses damaged brains as clues to how healthy brains work. This unit asks whether "memory" is one ability or more than one.

**Two ideas you need first:**

- **Parts, links and function:** what a system can do comes from its parts working together through their connections.
- **Fair tests:** to say something made a difference, ask "compared with what?" and "what else was different?"

**The path:** we need a way to learn from damage (step 1), then a way to describe what the damage did and did not affect (step 2), before we can split memory into kinds (step 3) and make predictions (step 4).

> [!question] Entry Prediction  
> A man has part of his brain removed. Afterward, he has great trouble remembering new events. Over three days, he repeatedly practices tracing a star while seeing his hand only in a mirror. He does not recall the earlier practice.
>
> By day three, will his tracing be **(A)** as clumsy as at the start, **(B)** better, or **(C)** worse? Choose one and say why.

> [!check]- Answer & Why  
> **B, better.** His hands showed the effect of practice even though he could not report having practiced. If you chose A, you may have assumed that learning requires remembering the lesson. This unit takes that assumption apart.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete scene

The man was Henry Molaison, known in research papers as H.M. In 1953 he had an experimental operation meant to control his frequent epileptic seizures (sudden bursts of abnormal brain activity). Surgeons removed tissue deep on both sides of his brain, which left him severely unable to remember new events. [nova sciencenow mysteries of memory +2](https://www.pbs.org/newshour/show/nova-sciencenow-mysteries-of-memory)

The psychologist Brenda Milner gave him a star drawn with a double outline. His job was to trace the narrow path between the two lines while seeing his hand and the star only in a mirror. In the illustration below, a screen hides the real hand, so the reflection is the only guide. Push your hand away from you, and the reflected hand seems to come toward you. [neuroscientificallychallenged](https://neuroscientificallychallenged.com/?p=41371)

<!-- tapestry-visual:start id=ch01.it01.v1 -->
![A person traces a double-outlined star hidden behind a screen, watching the hand and star in an upright mirror.](Attachments/ch01_it01_v1.jpg)
*The tracer must guide the hand using only its mirror image.*
<!-- tapestry-visual:end id=ch01.it01.v1 -->

After 30 tries spread over three days, he had no awareness of having done the task before, yet he performed much better. [library.dal.ca](https://digitaleditions.library.dal.ca/intropsychneuro/chapter/introduction-to-memory/)

#### Step 2: Name the parts of the experiment

- A **brain lesion** is a patch of brain tissue that is damaged or missing.
- A lesion works as a **natural experiment** when researchers did not create it to test their question, but can still learn from what changed. H.M.'s surgery was deliberate, but its purpose was to treat seizures.
- An ability is **impaired** if it works clearly worse than expected.
- An ability is **preserved** if it still largely works despite the damage. Preserved does not have to mean perfect.

#### Step 3: A worked example

The numbers here show the method. They are **not H.M.'s data**.

[Unverified] Suppose a patient's average number of times crossing the line is 20 on day one, 10 on day two and 4 on day three. Each day, the patient says, "I have never done this."

| Step | What to do | Why |
| --- | --- | --- |
| 1. Measure performance | Count line crossings | Skill shows in what a person does |
| 2. Average each day | Get 20, 10, 4 | One try can be unusually good or bad |
| 3. Compare with the start | $20 - 4 = 16$, and $16 / 20 = 80\%$ fewer errors | Improvement needs a "compared with what?" |
| 4. Test recall separately | Ask about earlier sessions | Doing and reporting may give different answers |
| 5. Put the results together | Skill improved, recall of practice failed | One ability can be preserved while another is impaired |

#### Step 4: Your turn, with less help

> [!question] Faded Example  
> [Unverified] In an invented case, a patient with a brain lesion practices a finger-tapping pattern. It takes 40 seconds on day one and 28 seconds on day three. The patient cannot recall any practice.
>
> 1. What percentage less time did the task take?
> 2. Which ability looks preserved?
> 3. Which looks impaired?

> [!check]- Answer & Why
>
> 1. $40 - 28 = 12$, and $12 / 40 = 30\%$ less time.
> 2. [Inference] Learning the movement pattern, because performance improved with practice.
> 3. [Inference] Remembering the practice events, because the patient cannot report them.
>
> Divide by the **starting** value (40), because the question is how much changed from where the patient began.

#### Step 5: The abstract rule

- **Event memory** is memory for things that happened: "I traced a star yesterday." In this unit, we group it with learning facts you can state, such as a new neighbor's name. Call this **tell-it** memory.
- **Skill memory** is improvement in how you do something after practice. Call this **show-it** memory.

[Inference] The diagram below is a simplified model of abilities, not a map of brain locations.

```mermaid
flowchart LR
    P["Practice"] --> S["Changes that support the skill"]
    P --> E["Memory you can report"]
    L["Brain lesion"] -. "badly disrupts here" .-> E
    S --> SH["SHOW IT: tracing improves"]
    E --> T["TELL IT: recalling practice is impaired"]
```

> **Invariant rule:** test "Can they show it?" and "Can they tell it?" separately. A "no" to one does not settle the other.

### First-Principles Mechanism & Misconceptions

#### Why can damage teach us something?

An ability depends on parts and links working together. Removing tissue changes that system. If one ability suffers badly while another can still improve, that is evidence that the two do not depend on exactly the same machinery.

[Inference] Repeated practice can adjust the strength of synapses (the contact points between nerve cells) in networks used for seeing and moving. Those changes can affect the next attempt without producing a memory you can put into words.

**Link to "Many Routes at Once":** parallel processing means several routes operate at the same time. They need not do the same job. Redundancy means a backup can do the **same** job.

[Inference] Skill learning was therefore not a backup for event memory. His hands improved, but that did not give him back the ability to recall the sessions. For "tell-it" memory, the lost tissue acted somewhat like a bottleneck, a narrow point that much of the job depends on.

#### Misconception 1: "Memory is one box"

**Predict:** if one all-purpose memory box were broken, what should happen to mirror practice?

**Refute:** it should not build up from try to try. H.M.'s tracing did improve.

**Repair:** [Inference] memory includes abilities that can come apart. This does not mean the brain contains exactly two neat boxes.

[Inference] It also does not show that the removed tissue is a single-job "memory module." Losing it badly disrupted one ability. That alone does not show the tissue did that job by itself, or did nothing else.

#### Misconception 2: "No memory of practice means no learning"

**Predict:** someone says, "I've never tried this." Must their performance be at beginner level?

**Refute:** H.M.'s case shows that it need not be.

**Repair:** a person's report tells you what they can recall. Their performance tells you something else about what practice changed.

#### Where the rule has limits

- **Preserved learning is not the same as normal performance.** On some movement tasks, H.M. learned over days, although he started out worse than healthy comparison participants. [escholarship.mcgill.ca](https://escholarship.mcgill.ca/downloads/4m90dw30g)
- **Impaired is not always zero.** Over several years, H.M. became able to draw the floor plan of a house he moved into after surgery. He also showed clearly impaired but real learning about people who became famous after his surgery. [news.mit.edu](https://news.mit.edu/2013/suzanne-corkin-permanent-present-tense-0514.html)[mgh.harvard.edu](https://nmr.mgh.harvard.edu/publications/journal_articles/3854)
- **This was not a randomly assigned test.** His seizures and medicines could also have affected performance. For example, his anti-seizure drugs likely affected a brain part involved in movement. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC8832157)
- [Inference] **Not every skill is guaranteed to survive.** Damage in other places could disrupt parts a particular skill depends on.

### Contrasting Cases

A second study tested reading mirror-reversed words. People with amnesia (severe memory loss), from more than one cause, gained the skill as fast as matched healthy participants and kept it for at least three months. Patients like these can improve while possibly having no conscious recall of the practice. [altmetric](https://www.altmetric.com/details/10357373)[sites.harvard.edu](https://sites.harvard.edu/schacter-memory/files/2022/06/glisky1988.pdf)

The last two rows are invented non-examples.

| Case | Show it | Tell it | What can you conclude? |
| --- | --- | --- | --- |
| H.M. traces a star | Improves | Cannot recall practice | Skill learning can survive severe event-memory impairment |
| Amnesic patients read mirror text | Improve | Memory is impaired | [Inference] The pattern is not limited to drawing |
| [Unverified] **Non-example:** a healthy adult rides well but cannot recall learning | Rides | Cannot recall that long-ago day | [Inference] No lesion or fair comparison, so this is ordinary forgetting, not our experiment |
| [Unverified] **Non-example:** a patient neither improves nor recalls practice | No improvement | No recall | [Inference] Both look impaired, so this case shows no split |

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism Recall  
> Why can a brain lesion act like an experiment, and what comparison revealed something in H.M.'s case?

> [!check]- Answer & Why  
> A lesion changes part of the system, so we can see which abilities change and which still work. H.M. improved at mirror tracing but could not recall practicing. [Inference] This suggests that the two abilities do not rely on exactly the same machinery. It is not a randomly assigned test, so other differences still matter.

> [!question] 2. Discrimination  
> [Unverified] Three invented patients practice a new puzzle. Which shows preserved skill learning with impaired event memory?
>
> - Ana gets faster and describes yesterday's session.
> - Ben stays just as slow and cannot recall the session.
> - Carla gets faster and insists she has never seen the puzzle.

> [!check]- Answer & Why  
> [Inference] **Carla.** Her performance and her report come apart. Ana shows both abilities. Ben shows neither, so his case gives no evidence that skill learning was spared.

> [!question] 3. Novel Transfer  
> [Unverified] An invented patient has a memory pattern like H.M.'s. Predict what happens with: **(a)** practicing a computer mouse whose directions are reversed, **(b)** learning 20 new coworkers' names, **(c)** recalling last Tuesday's party, and **(d)** practicing reading upside-down text.

> [!check]- Answer & Why
>
> - **(a)** [Inference] Likely to improve, because it is a practiced hand-eye skill.
> - **(b)** [Inference] Likely to struggle severely, because names are facts to be stated. A few might stick with much repetition.
> - **(c)** [Inference] Likely to be severely impaired, because it asks for recall of an event.
> - **(d)** [Inference] Likely to improve, because practice can change how well someone reads.
>
> These are predictions to test, not guarantees.

> [!question] 4. Judge a Claim  
> [Unverified] An invented headline says: "Patient forgets every piano lesson, proving lessons are useless for him." Is that believable? What would you measure?

> [!check]- Answer & Why  
> [Inference] The conclusion does not follow. Forgetting the lessons does not show that his playing failed to improve. Measure wrong notes or timing on the same piece across many sessions, and ask separately what he recalls. Comparing with a similar piece he did not practice would help show whether practice on that piece made the difference.

> [!question] 5. Spiral Link  
> Was H.M.'s preserved skill learning an example of redundancy, with a backup taking over event memory?

> [!check]- Answer & Why  
> **No.** A backup would do the same job. He could improve a skill but still had severe trouble recalling events. [Inference] This is better described as different kinds of work that can proceed in parallel and depend on partly different machinery.

### Retention Anchors

**Three building blocks**

- **Lesion as natural experiment:** damage changes the system, and we observe what follows.
- **Preserved versus impaired:** what still largely works versus what works clearly worse.
- **Skill versus event memory:** show it versus tell it.

**Causal links**

- [Inference] Practice → changes in the system → better performance.
- [Inference] Lesion → severe trouble recalling events, while some skill learning continues → these abilities can come apart.

**Rejected ideas**

- "Memory either all works or all fails."
- "If I cannot recall practicing, I learned nothing."
- [Inference] "One lost ability proves the damaged spot is a single-purpose module."

**Next:** *What the Damage Spared: Holding, Storing, and Keeping.*

## What the Damage Spared: Holding, Storing, and Keeping

## What the Damage Spared: Holding, Storing, and Keeping

**Refresher:** In *Learning Without Remembering*, a man with memory damage got better at tracing a shape seen only in a mirror while not remembering that he had practised, so skill memory was spared and event memory was impaired.

### Advance Organizer

This chapter treats a **brain lesion** (an area of damage) as a natural experiment: see what breaks and what survives. You have already separated *skills* from *events*. Now you will look more closely at event memory and knowledge, and split them by **time**.

| Question | What it asks | Everyday example |
| --- | --- | --- |
| Can you **hold** it? | Keep it in mind right now | Repeating a code before typing it |
| Can you **form** it? | Make a new memory that lasts | Recalling tonight what happened at lunch |
| Can you **keep** it? | Still use what was stored long ago | Knowing what a bicycle is |

**The problem this solves:** headlines often speak of "the brain's memory centre," as if memory were one thing in one place. By the end of this unit you should be able to test that kind of claim.

> [!question] Entry Prediction  
> The **hippocampus** is a small structure deep in the brain, with one on each side. Suppose an adult's hippocampus is badly damaged on both sides. Predict *pass* or *struggle* for each task.
>
> 1. Hear "5, 8, 4" and repeat it at once.
> 2. Explain what a fork is for.
> 3. Meet a stranger, do something else for 10 minutes, then describe the meeting.
>
> Also write down where you think memories are stored.

> [!check]- Answer & Why  
> **1: pass. 2: pass. 3: struggle.**
>
> Task 1 only requires holding a little information for a moment. Task 2 uses knowledge stored long before the damage. Task 3 requires a *new* memory that survives after attention has moved elsewhere, and that is where hippocampal damage hits hard.
>
> If you guessed "struggle" for all three, you may be picturing the hippocampus as the place where every memory sits. The evidence below rules that out.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a number that lasted, then vanished

In 1953, Henry Molaison (known in research as H.M.) had surgery to treat severe epilepsy. Surgeons removed tissue on both sides of his brain, including much of each hippocampus and some neighbouring tissue. His seizures became less severe, but his memory changed drastically.

The researcher Brenda Milner reported that he could keep the number 584 in mind for many minutes by working at it continuously. Shortly after his attention moved to something else, the number was gone, and so was the memory of having been given one.

Two brain terms will help:

- **Cortex:** the folded outer sheet of the brain. Different patches do much of the work of seeing, hearing, language and planning.
- **Hippocampus:** a curled structure tucked deep on each side, connected with many areas of the cortex. (Anatomists count it as a special, older kind of cortex. In this unit, "cortex" means the outer sheet.)

<!-- tapestry-visual:start id=ch01.it02.v1 -->
![Cross-section of a brain with the outer folded cortex highlighted and a small curled hippocampus marked deep on the left and right sides.](Attachments/ch01_it02_v1.jpg)
*The cortex is the folded outer sheet; a hippocampus lies deep on each side.*
<!-- tapestry-visual:end id=ch01.it02.v1 -->

#### Representational: what survived and what did not

| Task for H.M. | Result | Which job? |
| --- | --- | --- |
| Repeat a short list of digits at once | About normal | Holding |
| Talk, and understand ordinary words | Largely preserved | Keeping |
| Recall facts and events from childhood | General facts available; rich detail of events is debated | Keeping |
| Recall the few years just before surgery | Patchy or lost | Keeping (recent) |
| Remember new events after surgery | Severely impaired | Forming |
| Improve at mirror drawing | Improved with practice | Skill learning |

"Severely impaired" does not mean that nothing new ever got in. H.M. later picked up a few scraps, such as some facts about people who became famous after his surgery. The gap between him and healthy people was still enormous.

#### Abstract: the rule

After serious damage to the hippocampus on both sides, ask these questions in order:

```mermaid
flowchart TD
    Q1{"Is it short and held in mind<br/>with no interruption?"}
    Q1 -->|Yes| A["Usually fine"]
    Q1 -->|No| Q2{"Is it a practised skill?"}
    Q2 -->|Yes| B["Can still improve with practice"]
    Q2 -->|No| Q3{"When was it learned?"}
    Q3 -->|After the damage| C["Usually struggles<br/>to form a lasting memory"]
    Q3 -->|Shortly before| D["Often patchy"]
    Q3 -->|Long before| E["General knowledge<br/>usually still usable"]
```

#### Worked example

*Lena is an invented patient with damage to both hippocampi. A nurse tells her the room code, "7, 3, 1, 4."*

| Step | Reasoning | Why it follows |
| --- | --- | --- |
| 1. She repeats the code at once: **succeeds** | It is short and still in mind. | Holding does not depend much on the hippocampus. |
| 2. She chats for 10 minutes, then is asked the code: **fails** | Her attention moved on, so holding ended. | Answering now needs a new lasting memory. |
| 3. She is asked what a nurse does: **succeeds** | She learned this decades earlier. | Using old general knowledge does not require forming it again. |
| 4. Overall judgement | Her problem is mainly with *forming*. | "Lena has lost her memory" is far too broad. |

> [!question] Faded example: you finish it  
> *Marco, also invented, has the same kind of damage.* Item (a) is done for you.
>
> - **(a)** Naming the town where he grew up: learned long before the damage, so **likely succeeds**.
> - **(b)** Repeating "9, 2, 6" immediately: ?
> - **(c)** Describing yesterday's birthday party, which happened after the damage: ?
> - **(d)** Getting faster at a new hand-eye puzzle over a week: ?

> [!check]- Answer & Why
>
> - **(b) Likely succeeds.** Three digits can be held in mind, and nothing has interrupted him.
> - **(c) Likely struggles.** It is a new event that had to be stored and then survive a day of other activity.
> - **(d) Likely improves.** This is skill learning, as in mirror drawing. He may still deny ever having seen the puzzle.

### First-Principles Mechanism & Misconceptions

#### Why three jobs can come apart

**Holding is ongoing activity.** The leading account is that neurons in feedback loops, largely in the cortex, keep firing spikes that stand for the item. Other short-lived changes at synapses may help too. When your attention shifts, that temporary state is easily lost.

**Lasting memory needs lasting change.** For something to return after the activity has stopped, some synapses must change strength.

**An event is scattered.** Meeting someone involves a face, a voice, a name and a room, handled by different patches of cortex. To remember the *meeting*, those pieces must become linked. The hippocampus receives signals from many of these areas and can adjust its synapses quickly. A leading explanation is that it works as a **linker**: later, one piece (the face) can bring back the others (the name, the room).

```mermaid
flowchart TB
    F["Cortex: the face"] <--> H["Hippocampus<br/>quickly links the pieces"]
    V["Cortex: the voice and name"] <--> H
    R["Cortex: the room"] <--> H
    F -.->|"links that may strengthen slowly"| V
    V -.->|"links that may strengthen slowly"| R
```

In network terms, the hippocampus is a **node** with many **connections**, and a kind of **bottleneck** for new event memories. The memory itself depends on the interaction between it and the cortex.

**Keeping can rely on other places.** Many older memories, especially general facts, come to depend less on the hippocampus over time, as connections within the cortex carry more of the load. Sleep appears to help stabilise memories. How far *detailed personal events* ever become independent of the hippocampus is still disputed.

#### Boundary conditions: where the rule bends

- **Short means short.** A list too long to hold in mind has to be stored, so damage shows up even with no delay to speak of.
- **Extent matters.** H.M.'s damage went beyond the hippocampus. Another patient, R.B., had damage confined to a small part of the hippocampus on both sides. He also had clear trouble forming new memories, though milder than H.M.'s, with little loss of old ones.
- **One side is different.** Damage to only one hippocampus usually causes a much milder problem.
- **Memory is not its only role.** The hippocampus also contributes to finding your way around. It is not a sealed "memory module" with one job.

#### Misconception check

> [!question] Predict  
> A friend says, "All your memories are stored in the hippocampus." If that were true, what should have happened to H.M.'s language, childhood knowledge and other memories when so much of it was removed?

> [!check]- Answer & Why  
> **Predict:** If the friend were right, removing that tissue should have wiped out stored memories in proportion, including old ones from all periods of life.
>
> **Refute:** H.M. could still talk, understand words and use knowledge from long before surgery. He could also learn a new skill. His heaviest loss was in forming *new* event memories.
>
> **Repair:** "The hippocampus is crucial for forming new event memories and helps with some older ones. What we store depends on changes spread across many brain areas, especially the cortex."
>
> Do not swing too far the other way. "The hippocampus has nothing to do with old memories" is also wrong, as the patchy loss of the years before surgery shows.

### Contrasting Cases

| Case | What happens | What it shows | Hippocampal damage pattern? |
| --- | --- | --- | --- |
| **A.** H.M. rehearses 584, is distracted, and loses it completely | Held, but no lasting memory | Holding and forming differ | **Yes** |
| **B.** R.B. knows his past well but struggles to learn new material | Old kept, new hard to form | Forming and keeping differ | **Yes** |
| **C.** You lose a phone number after someone interrupts you, but remember that you were asked to call | A detail is lost; the event is stored | Ordinary limits of holding | **No** (non-example) |
| **D.** You cannot recall where you put your keys because you were reading a message as you set them down | One weakly noticed detail is missing | Distraction can prevent a memory from forming well | **No** (non-example) |

Cases A and C both involve forgetting a number after an interruption. The difference is what else remains. A healthy person usually remembers that there *was* a number and who gave it. H.M. often did not retain the episode at all. **One lapse is not evidence of brain damage.**

### Exit Check (Unassisted Production)

Answer from memory before opening each explanation.

> [!question] 1. Mechanism recall  
> Why can a person with hippocampal damage repeat a short number now but fail to recall it after a distraction? Use the words *activity* and *synapses*.

> [!check]- Answer & Why  
> Repeating it at once relies on ongoing **activity** that keeps the number in mind, largely supported by the cortex. Distraction disrupts that activity. Getting the number back afterwards requires lasting changes in **synapses** that tie it to the episode, and the hippocampus is crucial for setting up those links quickly.

> [!question] 2. Discrimination  
> Someone says, "My short-term memory is awful. I can't remember what I ate for lunch yesterday." Is this short-term holding in the scientific sense?

> [!check]- Answer & Why  
> **No.** Yesterday's lunch has not been held continuously in mind since yesterday. Recalling it relies on long-term storage. The possible problem lies in forming or retrieving that memory, and an unremarkable lunch is easy for anyone to forget. Everyday "short-term" often means "recent," while the scientific meaning is "being held right now."

> [!question] 3. Novel transfer: a headline  
> "Brain's hard drive found: damage to the hippocampus deletes your life story." Which part is reasonable, and which is not? Rewrite the claim.

> [!check]- Answer & Why  
> **Reasonable:** hippocampal damage can seriously disrupt memory.
>
> **Not reasonable:** "hard drive" implies that everything is stored there, and "deletes your life story" implies that all the past is wiped. Much older knowledge usually remains, although some memories, especially recent or detailed ones, can be lost.
>
> **Better:** "Damage to both hippocampi makes lasting new event memories very hard to form, and can disrupt some older ones."

> [!question] 4. Novel transfer: a sleep experiment  
> Students learn word pairs in the evening and take a test at once. They are then randomly assigned to sleep or to stay awake all night. In the morning, the sleep group recalls more. The headline says, "Sleep moves memories out of the hippocampus."
>
> Does the result concern forming or keeping? What confound remains? Does it support the headline?

> [!check]- Answer & Why  
> **Keeping.** Both groups learned before their nights differed, and random assignment makes the groups comparable at the start (the evening scores let you check this).
>
> **Confound:** the awake group is tired *during the morning test*, which could lower scores even if their memories were equally well stored. Letting both groups have a normal night before a later test would help.
>
> **The headline is not supported.** The study counted recalled words. It did not measure where in the brain anything changed. The idea about the hippocampus may be worth testing, but this result alone does not show it.

> [!question] 5. Spiral link  
> A man with H.M.-like damage practises mirror drawing for three days. On day 3, predict (a) his drawing errors, (b) his memory of days 1 and 2, and (c) his ability to repeat "4, 1, 7" at once. What does the set of results tell you?

> [!check]- Answer & Why
>
> - **(a)** Fewer errors than on day 1, because skill learning can continue.
> - **(b)** Little or none, because forming lasting event memories is impaired.
> - **(c)** Normal or close to it, because holding a short list is spared.
>
> Together they show that "memory" is not a single ability. One injury can leave holding and skill learning working while badly disrupting new event memories.

### Retention Anchors

**Primitives**

- **Holding:** keeping a little information in mind right now.
- **Forming:** creating a memory that survives after attention moves on.
- **Keeping:** still being able to use what was stored earlier.
- **Cortex:** the folded outer sheet. **Hippocampus:** a deep structure on each side.

**Causal edges**

- Ongoing activity → holding for a short time.
- Hippocampus working with cortex → new event memories linked.
- Lasting synaptic change → memory can return after activity stops.
- Damage to both hippocampi → new event memories badly impaired; short holding and much older knowledge largely spared.

**Refuted misconceptions**

- ✗ "All memories are stored in the hippocampus." Storage is spread across the brain.
- ✗ "It has nothing to do with old memories." Some, especially recent ones, can be lost.
- ✗ "One region, one isolated job." Memory depends on regions working together.

**One-line test for any memory claim:** *Which job is it about: holding, forming or keeping?*

## Double Dissociations: Two Patients, Opposite Losses

## Double Dissociations: Two Patients, Opposite Losses

### Advance Organizer

**Where you are:** You are using damaged brains as natural experiments. You have seen that damage can impair one ability while sparing another.

**What you bring:**

- **Holding, storing, keeping:** Holding something for a few seconds, forming a new lasting memory, and keeping old memories can come apart after damage.
- **Fair tests:** A difference in results points to a cause only if no confound (some other difference) could have produced it.

**The problem this unit solves:** A patient fails task A but passes task B. That looks like proof that A and B run on different brain machinery, but the comparison may not be fair.

> [!question] Entry Prediction  
> A woman with brain damage looks at a tilted slot, like a mail slot turned at an angle. She can post a card through it accurately. But when asked to stay where she is and just turn the card to *match* the slot's angle, she is badly wrong.
>
> A friend says, "So judging an angle and acting on it are handled separately." Is this one patient enough to show that? Commit to **yes** or **no**, and give your reason.

> [!check]- Answer & Why  
> **No, not yet.** Matching the angle from a distance might simply be the *harder* task. A damaged system that does both jobs could still manage the easy one and fail the hard one. Her scores are a real clue, but they leave two explanations standing.

### Concrete-to-Abstract Model

#### Case 1: one patient, one lopsided result

The woman is a real patient, known as DF, whose brain was damaged by carbon monoxide poisoning. The scores below are **illustrative**: they show the published pattern in simple numbers and are not her actual data.

| Correct out of 20 | Post the card | Match the angle |
| --- | --- | --- |
| Healthy comparison people | 19 | 19 |
| DF | 18 | **5** |

This pattern is a **single dissociation**: damage leaves one task clearly impaired (far below healthy scores) while another task stays preserved (close to healthy scores).

You have met one before. In the mirror-drawing case, H.M. got better at drawing with practice while not remembering having practised. A skeptic could ask the same question there: is remembering a past session just harder than improving at a drawing?

That rival explanation is the **task-difficulty confound**: two tasks differ in how demanding they are, so a gap between their scores may reflect difficulty rather than separate machinery.

#### Why the rival explanation works

Suppose *one* mechanism serves both tasks, and damage leaves only part of its capacity. An easy task needs a little of that capacity. A hard task needs a lot.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 200" role="img" aria-label="With one shared mechanism, increasing damage causes the hard task to fail before the easy task, never the reverse" font-family="sans-serif" font-size="14" fill="currentColor">  
<title>One shared mechanism (svg_diagram)</title>  
<text x="320" y="20" text-anchor="middle" font-weight="bold">One shared mechanism (svg_diagram)</text>  
<rect x="40" y="75" width="160" height="45" fill="currentColor" fill-opacity="0.25" stroke="currentColor" />  
<rect x="200" y="75" width="240" height="45" fill="currentColor" fill-opacity="0.12" stroke="currentColor" />  
<rect x="440" y="75" width="160" height="45" fill="none" stroke="currentColor" />  
<text x="120" y="103" text-anchor="middle">Both fail</text>  
<text x="320" y="103" text-anchor="middle">Easy passes, hard fails</text>  
<text x="520" y="103" text-anchor="middle">Both pass</text>  
<line x1="200" y1="58" x2="200" y2="130" stroke="currentColor" stroke-width="3" />  
<line x1="440" y1="58" x2="440" y2="130" stroke="currentColor" stroke-width="3" />  
<text x="200" y="50" text-anchor="middle">Easy task needs this much</text>  
<text x="440" y="50" text-anchor="middle">Hard task needs this much</text>  
<text x="40" y="148">← less capacity left (more damage)</text>  
<text x="600" y="148" text-anchor="end">more capacity left →</text>  
<text x="320" y="183" text-anchor="middle" font-weight="bold">Nowhere on this line: hard passes while easy fails</text>  
</svg>

Read the diagram from right to left. As damage increases, the hard task fails first. So one shared mechanism can easily produce DF's pattern, *if* matching is the harder task.

It cannot produce the **reverse** pattern, assuming that having more capacity never makes a task worse.

#### Case 2: the mirror-image patient

Now take a second patient, P. P is a simplified stand-in for patients with damage near the top and back of the brain.

<!-- tapestry-visual:start id=ch01.it03.v1 -->
![Four-panel comparison. DF holds a card at the wrong angle when matching a tilted slot but posts it through correctly. Patient P holds the card at the correct angle when matching but misses the slot when posting.](Attachments/ch01_it03_v1.jpg)
*Same slot, same two tasks, opposite failures.*
<!-- tapestry-visual:end id=ch01.it03.v1 -->

In the illustration, compare across each row. DF fails at matching and succeeds at posting. P matches correctly and then misaims when posting.

| Correct out of 20 (illustrative) | Post the card | Match the angle |
| --- | --- | --- |
| Healthy comparison people | 19 | 19 |
| DF | 18 | **5** |
| P | **7** | 18 |

P's trouble is not simply a weak arm or an unseen slot. Such patients can move the arm and can say how the slot is tilted. The breakdown is in using sight to guide the hand.

#### The invariant

A **double dissociation** is two opposite single dissociations on the same two tasks:

|  | Task A | Task B |
| --- | --- | --- |
| Patient 1 | impaired | preserved |
| Patient 2 | preserved | impaired |

"Task B is just harder" would explain Patient 2 but not Patient 1. "Task A is just harder" has the opposite problem. Therefore the two abilities rely on **at least partly separate mechanisms**.

### Worked → Faded Practice + Misconception Repair

#### Worked example: holding numbers vs. forming new memories

**Tasks.** *Digit span* is the longest string of spoken digits you can repeat back immediately. *New learning* is memorizing 10 word pairs over repeated tries. Scores are again illustrative.

|  | Digit span | Word pairs learned (of 10) |
| --- | --- | --- |
| Healthy comparison people | 7 | 9 |
| H.M. | 7 | **1** |
| K.F. (another real patient) | **2** | 9 |

1. **Compare each score with healthy people.** *Why:* "1" or "2" means nothing until you know what is normal.
2. **Read H.M. alone.** Holding is preserved and new learning is impaired: a single dissociation. *Why stop short:* learning 10 pairs may simply be harder than repeating 7 digits.
3. **Read K.F. alone.** Holding is impaired and new learning is preserved. *Why it matters:* K.F. fails the task that looked easier and passes the one that looked harder.
4. **Combine them.** One shared mechanism with unequal difficulty cannot produce both rows. This is a double dissociation.
5. **State only what follows.** Holding spoken digits and forming new lasting memories rely on at least partly separate mechanisms. *Why so narrow:* K.F.'s problem was mainly with *heard* material, so this result does not speak for every kind of short-term holding.

Notice the bonus. You might picture memory as one pipeline with short-term holding as its bottleneck. K.F.'s badly reduced span did not stop new learning, which is hard to square with that simple picture.

#### Faded practice: you finish it

These two patients are invented.

| Correct out of 20 | Recognize familiar faces | Recognize everyday objects |
| --- | --- | --- |
| Healthy comparison people | 19 | 19 |
| R | **5** | 18 |
| S | 18 | **6** |

Step 1 (done): compare with 19. Step 2 (done): R alone is a single dissociation, with faces impaired and objects preserved.

> [!question] Your steps 3 to 5  
> 3. What does S show on their own?  
> 4. What do R and S show together, and why can't difficulty explain it?  
> 5. Suppose S had instead scored **12 on faces** and **18 on objects**. Would you still have a double dissociation?

> [!check]- Answer & Why  
> 3. S shows the opposite single dissociation: objects impaired, faces preserved.  
> 4. Together they form a double dissociation. If faces were merely harder, S should not fail objects while passing faces. If objects were merely harder, R should not do the reverse. So the two kinds of recognition rely on at least partly separate mechanisms.  
> 5. **No.** That S would have the same pattern as R, only milder: faces worse than objects. Two patients are not enough by themselves; their losses must run in **opposite directions**. "Faces are harder" would still explain both.

#### Misconception repair

**"One patient lost A but kept B, so A and B are separate."**  
The lopsided score fits two stories: separate mechanisms, or one shared mechanism facing unequal demands. A single dissociation is a lead worth following. To test it, look for the reverse pattern, or show that the spared task is at least as demanding as the failed one.

**"A double dissociation proves each ability lives in its own sealed-off module."**  
It shows that *something* differs between the machinery for A and for B. It does not show that *nothing* is shared. Both slot tasks use the eyes, early visual processing, understanding of the instructions, and arm control.

```mermaid
flowchart LR
    V["Eyes and early vision<br/>(shared)"] --> J["Processing for judging<br/>(partly separate)"]
    V --> G["Processing for guiding the hand<br/>(partly separate)"]
    J <-->|"exchange information"| G
    J --> M["Match the angle"]
    G --> P["Post the card"]
    C["Instructions and arm control<br/>(shared)"] --> M
    C --> P
```

The diagram shows two routes that branch, share parts, and talk to each other. DF's spared posting also has limits: with a T-shaped object and a T-shaped slot, she often got the angle wrong. Her hand guidance was not a complete, self-contained "seeing for action" unit.

Real patients are also messier than the mirror table. For example, misaiming in patients like P is often worst for things seen out of the corner of the eye. Researchers still debate how independent these two routes are.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the logic  
> In your own words, why can a difficulty difference explain one patient's lopsided scores but not two opposite patterns?

> [!check]- Answer & Why  
> With one shared mechanism, damage knocks out the more demanding task first. That can leave a patient passing the easy task and failing the hard one, but not the reverse. Two patients with opposite patterns would require each task to be harder than the other. So difficulty alone fails, and at least part of the machinery must differ.

> [!question] 2. Judge a new claim  
> A headline reads: **"Man can name animals but not tools after injury: brain's separate Tool Center found!"** He names 18 of 20 animals and 6 of 20 tools. Healthy people name 19 of each.
>
> What does this show? Name one rival explanation, say what evidence you would look for, and say whether even that evidence would justify "Tool Center."

> [!check]- Answer & Why  
> **What it shows:** a single dissociation, with tool naming impaired and animal naming preserved.
>
> **Rival explanation:** the tool pictures or words may be harder, for instance less familiar to him or to people in general. That is a task-difficulty confound. Healthy people scoring 19 on both does not fully rule it out, because both tasks may be so easy for them that a real difference in difficulty stays hidden.
>
> **Evidence to look for:** a second patient who names tools well but animals poorly, on the same pictures. Testing with tool and animal items matched for difficulty would also help.
>
> **"Tool Center"?** No. A double dissociation would support at least partly separate mechanisms. It would not show one sealed-off spot that does all tool naming by itself. Naming a tool also uses seeing, word finding and speaking, much of which serves animals too.

### Retention Anchors

**Core primitives**

- **Single dissociation:** task A impaired, task B preserved.
- **Double dissociation:** two patients with opposite patterns on the same two tasks.
- **Task-difficulty confound:** a score gap caused by unequal demands rather than separate machinery.

**Causal edges**

- One shared mechanism + more damage → the harder task fails first.
- Opposite patterns → difficulty alone cannot explain both → at least partly separate mechanisms.

**Boundary conditions**

- "Impaired" and "preserved" are judged against healthy comparison people.
- Two patients failing in the *same* direction do not make a double dissociation.
- Check for other causes of failure, such as weakness or not seeing the target.
- "Partly separate" does not mean sealed off, single-function, or sharing nothing.
- The conclusion covers the abilities actually tested, not every ability with a similar name.

## Necessary Is Not 'Located Here'

## Necessary Is Not 'Located Here'

### Advance Organizer

You have been treating brain damage (a **lesion**) as a natural experiment. In the last unit you saw a **double dissociation**: one patient loses ability A but keeps B, and another shows the opposite. That is good evidence that A and B depend on at least partly different machinery.

A tempting next step is to ask, "So *where* is A?" A headline answers: "Scientists find the brain's reading center." This unit shows why a lesion cannot say that by itself, and what it *can* say.

Keep two earlier ideas in view:

- **Parts and links:** what a system does comes from its components *and* the connections between them.
- **Many routes:** backups can hide damage, a bottleneck can make one small break very costly, and feedback loops let one part's trouble affect another.

> [!question] Entry Prediction  
> A man has a stroke (a blocked blood vessel starves a patch of brain). Afterwards he speaks normally and can write a sentence when asked. A few minutes later he **cannot read the sentence he just wrote**. He can still see the page.
>
> A headline says: "The damaged patch is the brain's reading center."
>
> Do you accept it? Before opening the answer, write down one other way this loss could happen.

> [!check]- Answer & Why  
> The headline is not established. He can still write, so much of his knowledge of words survives. One rival explanation is that the damage **stopped what he sees from reaching that knowledge**. A route can fail even when the places at both ends still work.

---

### Intuition to Formalism

#### Step 1: Needed is not the same as enough

A car with a dead battery will not start. The battery is needed. But a good battery alone, sitting on the garage floor, starts nothing. Nobody calls the battery "the car's starting center."

- A part is **necessary** for an ability if the ability cannot happen without it.
- A part is **sufficient** if that part alone is enough to produce the ability.

These are two "if" statements pointing in opposite directions:

| Claim about region R and ability F | "If" form | What would test it |
| --- | --- | --- |
| R is necessary for F | If F works, then R is working | Remove R and see whether F fails |
| R is sufficient for F | If R is working, then F works | Keep R, remove everything else, and see whether F survives |

A lesion removes something and leaves the rest. So it can bear on **necessary**. It does not test **sufficient**.

#### Step 2: Cut wiring

In 1892 the French neurologist Joseph Jules Dejerine described a man like the one in your prediction. The damage had two relevant parts:

1. It destroyed the visual area at the back of the **left** half of the brain, which receives the right half of what you see. Words could now arrive only through the **right** half's visual area.
2. It also damaged a thick cable of nerve fibers (neurons' long output lines) that carries signals between the two halves.

For most people, the machinery for language depends heavily on the left half. The right visual area could still see the page, but its signals could not get across.

```mermaid
flowchart LR
    W["Written word"] -. "via right half of view" .-> LV["Left visual area: DESTROYED"]
    W -- "via left half of view" --> RV["Right visual area: works"]
    RV -. "crossing cable: DAMAGED" .-> LANG["Left-side language network: works"]
    LV -. "no signal" .-> LANG
    LANG --> OUT["Speaking and writing: preserved"]
```

This is **disconnection**: an ability fails because parts that must communicate no longer can. The loss belongs to the broken *link*, even if the parts at each end are fine.

One limit matters here. This does not show that no patch of brain is especially important for recognizing written words. It shows that "reading was lost after this damage" cannot, alone, tell you that reading lives in the destroyed tissue.

#### Step 3: A healthy area far away stops working properly

Neurons constantly send each other excitatory and inhibitory input. Destroy one area and its partners suddenly receive a different mix. A partner can be physically intact yet work badly. This is **remote disruption of connected areas** (textbooks call one form of it *diaschisis*).

A striking experiment by James Sprague, published in 1966, used cats:

1. He removed a large area of cortex at the back of **one** side. The cats stopped responding to objects on the opposite side of view.
2. He then removed a **second** structure, a midbrain relay for orienting the eyes and head, on the other side of the brain.
3. The cats **began turning toward those objects again**.

More damage brought an ability back. The standard explanation is a push-pull imbalance:

```mermaid
flowchart TD
    C["Cortex on damaged side: REMOVED"] -. "excitatory support lost" .-> P["Orienting relay on same side: intact but quiet"]
    O["Relay on opposite side"] -- "inhibitory influence continues" --> P
    P --> B["Turning toward objects: fails"]
```

Removing the opposite relay lifted the suppression. So the first loss could not have meant that the removed cortex was the only place able to guide turning.

#### Step 4: The brain changes after the injury

Synaptic strengths are adjustable, so the damaged brain does not stay as it was on day one. **Reorganization after injury** means that surviving circuits change their connections or take on more of a job.

In a 1996 study, Randolph Nudo and colleagues made a small stroke-like injury in the hand-movement area of squirrel monkeys' cortex. With training of the affected hand, nearby surviving hand territory was preserved, and in some animals it spread into tissue that had served the elbow and shoulder. Skill recovered alongside these changes.

#### The invariant rule

When you read **"Damage to region R abolishes ability F,"** hold this:

> **Licensed:** *Something* this damage destroyed or disturbed was needed for F, in this brain, at the time of testing.

This assumes F was present before the injury and that F did not fail simply because it was the hardest task (the task-difficulty confound).

> **Not licensed:** R is sufficient for F. R is the only necessary part. F is "stored in" or "done by" R.

Then ask three questions:

| Check | Question | Rival reading |
| --- | --- | --- |
| **Wires** | Did the damage hit pathways passing through or under R? | R's own cells may matter less than the cut route |
| **Partners** | Did areas connected to R stop working properly? | A distant, intact-looking area may be the immediate problem |
| **Time** | When was F tested? | Early losses may fade, and later performance may reflect compensation |

---

### First-Principles Mechanism & Misconceptions

#### Why location is slippery

An ability usually comes from **interaction** among many nodes and links. Breaking any one of several necessary pieces can stop it. Finding one such piece leaves the others unfound.

Damage also does not respect the labels on a brain map. A stroke follows blood vessels, so it can destroy local cells and passing fibers together.

#### Misconception 1: "Damaging R removes F, so R is the F center"

**Predict.** You pull one cable and your TV loses its picture. Is the cable the "picture center"?

**Refute.** No. The picture needs the cable, and also the power, the screen and the signal source. In the brain, Dejerine's case shows a loss through a broken route, and Sprague's cats show a loss that depended partly on an imbalance elsewhere.

**Repair.** Replace "R is the F center" with "F depends on something this damage affected. What else does F depend on?"

#### Misconception 2: "F came back, so R was unimportant"

**Predict.** A main road closes. A month later, people get to work on time again. Was the road unimportant?

**Refute.** No. Traffic adjusted. A brain can recover for several different reasons:

| Why F returns | What changed | What it says about R's earlier role |
| --- | --- | --- |
| Remote disruption fades | Quieted partners work properly again | Part of the early loss was not due to losing R's own work |
| Reorganization | Surviving circuits changed | R may well have done important work before |
| New strategy | The person reaches the goal another way, such as reading letter by letter | The original method may still be lost |

**Repair.** "Necessary" applies to a particular brain at a particular time. R can be necessary the day before and after the injury, and no longer necessary a year later because the system has changed.

**Boundary conditions.** Recovery is often partial. It varies with the size and place of damage, age and practice. Young children often reorganize language after one-sided damage more successfully than adults, though not always completely.

---

### Contrasting Cases

#### Worked example

**Headline:** "Stroke reveals the brain's music center." A woman can no longer recognize familiar tunes. She was tested five days after damage to region M.

| Step | Reasoning | Why this step matters |
| --- | --- | --- |
| 1. State the observation | Tune recognition failed five days after damage in and around M | Keeps the finding separate from the headline's interpretation |
| 2. Check the basics | Could she do it before? Can she do an equally hard sound task, such as recognizing familiar voices? | Rules out a lifelong weakness or a general problem with hard tasks |
| 3. Wires | Fibers under M may link hearing areas to memory areas | A cut route would produce the same loss |
| 4. Partners | Areas connected to M may be temporarily disrupted | M's own loss may not explain the whole deficit |
| 5. Time | Five days is early, so retest months later | The loss may shrink or change |
| 6. Rewrite | "Something affected by this damage was needed for her to recognize tunes at five days." | Says what was shown and no more |

#### Your turn (faded example)

> [!question] Complete steps 3 to 6  
> **Headline:** "Planning center found." A man cannot plan a simple meal one week after damage to region P.
>
> 1. Observation: meal planning failed at one week, after damage in and around P.
> 2. Basics: he planned meals before, and he still manages an equally hard task that needs no planning.
> 3. Wires: ?
> 4. Partners: ?
> 5. Time: ?
> 6. Rewrite: ?

> [!check]- Answer & Why  
> 3. **Wires:** The damage may have cut fibers joining areas that must cooperate to plan. Those areas could be intact but unable to communicate.  
> 4. **Partners:** Areas connected to P may be working badly because their usual input changed.  
> 5. **Time:** One week is early. Retest later, and check *how* he succeeds if planning returns, since he might rely on written lists.  
> 6. **Rewrite:** "Something this damage destroyed or disturbed was needed for this man to plan a meal one week after injury."
>
> Step 2 strengthens the case that planning was specifically affected. It does not show that planning happens only in P.

#### Side by side

| Case | Tempting conclusion | Better reading |
| --- | --- | --- |
| Writes but cannot read | The destroyed patch holds reading | Seen words cannot reach language machinery |
| Second injury restores turning in cats | The first area alone controlled turning | The first injury also unbalanced a surviving circuit |
| Monkey hand skill returns with training | The injured tissue hardly mattered | Surviving tissue changed during recovery |
| **Non-example of overclaiming:** "A year after this damage, this patient still could not form new event memories" | (No location claim is made) | A suitably limited report of what was lost, in whom and when |

---

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Why can a lesion bear on whether something is necessary but not on whether R is sufficient? Name two ways damage in R could remove F even though R's own cells do not "do F."

> [!check]- Answer & Why  
> A lesion takes something away and shows what fails without it. Testing sufficiency would require R to work alone, which a lesion does not arrange.
>
> Two routes are **disconnection** (fibers through or under R are cut) and **remote disruption** (a connected area stops working properly). In both, the damage is real, but "R does F" does not follow.

> [!question] 2. Discrimination  
> Match each case to cut wiring, remote disruption or reorganization.
>
> - **A.** Damage is confined to the cable between the two halves. The person can name an unseen object felt with the right hand, but not one felt with the left.
> - **B.** Days after a stroke, a distant, undamaged area fires far less than usual. The lost ability returns as that firing returns.
> - **C.** After months of practice, tissue next to an injury now helps control finger movements it did not control before.

> [!check]- Answer & Why
>
> - **A: Cut wiring.** The left hand reports mainly to the right half, and naming depends mainly on the left half. Touch information cannot cross to be named.
> - **B: Remote disruption.** The area is undamaged but quiet, and its activity tracks the loss and return. The timing supports this reading, though it does not exclude other changes happening at once.
> - **C: Reorganization.** A surviving area has taken on a changed role.

> [!question] 3. Novel transfer  
> Rats normally run a learned maze faster after a night's sleep. Rats with damage to region S, tested two days after surgery, show no overnight gain. A headline says: "S is where sleep stores memories."
>
> Give three rival readings and one sentence the result does support. Assume an uninjured comparison group did show the gain.

> [!check]- Answer & Why  
> Rival readings include:
>
> - **Wires:** S's damage cut a route between other areas that must exchange signals during or after sleep.
> - **Partners:** Areas connected to S are temporarily disrupted two days after surgery.
> - **Time:** The rats have not yet had a chance to recover or compensate.
> - **A confound:** Surgery to S may have disturbed the rats' sleep or movement, so the gain failed for that reason.
>
> **Supported:** "Something affected by this surgery was needed for the overnight speed gain two days later." This assumes the comparison rats had matching surgery without the damage to S. Without that, surgery itself remains a confound.
>
> The result does not show that the memory is stored in S, or that S alone can produce the gain.

> [!question] 4. Spiral link: backups and bottlenecks  
> Ability F survives damage to R. Does R play no part in F? Separately, if a small break abolishes F completely, have you found F's "center"?

> [!check]- Answer & Why  
> **No to both.** A parallel or backup route can keep F going even if R normally contributes, and reorganization can do the same later. A break at a bottleneck can abolish F because signals must pass through it. That makes it necessary, but a narrow passage need not do all the work, just as a bridge is not the whole journey.

---

### Retention Anchors

**Primitives**

- **Necessary:** F cannot happen without it.
- **Sufficient:** it alone can produce F.
- **Disconnection:** parts cannot communicate.
- **Remote disruption:** damage here makes a connected area work badly.
- **Reorganization:** surviving circuits change after injury.

**Causal edges**

- Damage → cut pathway → intact areas cannot cooperate.
- Damage → changed input → a distant partner malfunctions.
- Injury → time and practice → surviving circuits may change → some ability may return.

**Refuted**

- "Loss after damage to R means R is the F center." It shows at most that something the damage affected was needed then.
- "Recovery means R was unimportant." The system may have recovered, changed or found another method.

**One line to carry:** *Check the wires, the partners and the clock before you name a place.*

## Case Lab: Rewriting 'Brain Center' Claims

## Case Lab: Rewriting 'Brain Center' Claims

### Advance Organizer

**Goal.** Take a claim of the form "Area A is the brain's center for X," rewrite it as the strongest statement a lesion study supports, and name the evidence that would support more.

**Refreshers.**

- A lesion (damaged brain tissue) can show that a site is needed without showing that the ability "lives" there, because the damage may cut wiring or disturb connected areas.
- Repeating a measurement averages out noise, and running many tests raises the chance of a lucky hit (a result that looks real but is a fluke).

**When to use this procedure.** Use it when a claim rests on what someone could or could not do after brain damage.

> [!question] Entry Prediction  
> *Invented case:* "A man with damage to Area Q can no longer recognize faces. Scientists have found the brain's face center!"
>
> Which statement does this support?
>
> 1. Area Q can recognize faces by itself.
> 2. Everyone needs Area Q to recognize faces.
> 3. In this man, damage including Area Q went along with trouble recognizing faces.

> [!check]- Answer & Why  
> **Statement 3.** Statement 1 fails because damage shows what is lost when a part is gone, not what the part can do alone. Statement 2 fails because only one brain was studied. The headline slipped in both extra claims with the single word "center."

### Conceptual Why + Worked Example

#### Dial 1: How strong is the claim?

The **claim-strength ladder** has three rungs, ordered from the most modest claim to the boldest.

| Rung | Plain meaning | What earns it |
| --- | --- | --- |
| **Involved** | A takes some part in X | Damage to A goes with worse X than in a fair comparison, but other explanations remain |
| **Necessary** | Without A, normal X fails | The loss exceeds the comparison, and look-alike explanations (such as "this task was just harder") are ruled out |
| **Sufficient** | A alone can produce X | X still happens when A is the only part doing the work |

Losing X after damage **cannot earn "sufficient."** A car with no fuel pump will not run, but a fuel pump alone is not a car. Brain abilities likewise emerge from parts interacting.

The ladder ranks boldness, but "necessary" and "sufficient" are separate tests. With redundancy (backup parts), each of two areas might be enough for a job while neither is required.

#### Dial 2: How many brains does it cover?

This is the difference between **single-case and group evidence**.

|  | Single case (one patient) | Group (many patients plus a comparison group) |
| --- | --- | --- |
| Can show | What *can* happen, such as two abilities coming apart | How *often* damage at a site goes with a loss |
| Can challenge | "Every brain always needs A" | "That first patient was typical" |
| Main weakness | One brain may be unusual | Damage differs in size and place between patients |

**"One dramatic patient settles how every brain works" is false.** You can test one patient 100 times and average away much of the day-to-day noise. You then know *that patient* better, but you have still studied only one brain. A dramatic story does not add brains.

Lucky hits matter too. If each test has a 1-in-20 chance of a false alarm, then giving a patient 20 tests produces about 1 false alarm on average.

#### The procedure

The diagram below shows the order of decisions.

```mermaid
flowchart TD
    A["Claim: Area A is the center for X"] --> B["1. Narrow X to what was tested and lost"]
    B --> C{"2. What does the comparison show?"}
    C -->|"No fair comparison"| G["No claim yet"]
    C -->|"Link, but other explanations open"| I["Rung: involved"]
    C -->|"Loss, other explanations ruled out"| N["Rung: necessary"]
    I --> R{"3. How many brains?"}
    N --> R
    R -->|"One"| S["Reach: this patient"]
    R -->|"Group"| P["Reach: so many out of so many"]
    S --> W["4. Name the site as tissue or wiring at A"]
    P --> W
    W --> U["5. State what evidence would support more"]
```

Your finished sentence should fit this frame: **"In [who or how many], tissue or wiring at [site] is [involved in / necessary for] [narrow ability]."**

#### Worked example: a real case

**Claim:** "A surgery patient proves the hippocampus is the brain's memory center."

**The evidence.** In 1953, Henry Molaison (long known as "H.M.") had surgery to treat severe seizures. Tissue was removed deep on the inner side of both temporal lobes (the parts of the brain near the temples and ears). The removal included much of the hippocampus *and* neighboring tissue. Afterward he could hardly form lasting memories of new events. He could still briefly hold information in mind, and he improved with practice at tracing a shape seen in a mirror, without remembering the practice.

| Step | Decision | Why |
| --- | --- | --- |
| 1. Narrow X | "Forming new lasting memories of events," not "memory" | Brief holding and skill learning survived, as did much of what he knew from before |
| 2. Pick the rung | **Necessary** | The change after surgery was severe, and preserved abilities argue against a general collapse |
| 3. Set the reach (from him alone) | "In this patient" | One brain, with a history of seizures |
| 4. Name the site | "Deep inner temporal lobe tissue on both sides, including hippocampus" | More than the hippocampus was removed |
| 5. Seek more | Other patients | Only more brains can widen the reach |

**What more patients added.** A 1957 report by the surgeon William Scoville and the psychologist Brenda Milner described other operated patients. Lasting memory loss appeared when removals on both sides reached back into the hippocampus region, and more extensive removals went with worse loss. A patient described in 1986, whose damage was largely confined to part of the hippocampus, also had a lasting but milder problem.

**Rewritten claim:** "In the patients studied, tissue in the hippocampus region on both sides of the brain is necessary for normal formation of new lasting event memories."

**Still not shown:** that the hippocampus does this *alone*. It works with the cortex, so "memory center" overstates both the ability and the independence of the part.

### Faded Example

**Claim (invented study):** "Scientists locate the brain's tool-naming center in Area T!"

- 20 patients have damage that includes Area T. Of these, 15 can no longer name tools normally.
- 20 patients have damage elsewhere. Of these, 3 cannot.
- Damage is similar in size in both groups.
- Both groups name animals about equally well, and healthy people find the two naming tasks equally hard.

Steps 1 and 2 are started for you.

1. **Narrow X:** naming tools, not naming in general.
2. **Rule out look-alikes:** animal naming is spared, so general speech trouble or task difficulty is an unlikely explanation.

> [!question] Fill in steps 3 to 5  
> 3. Which rung, and with what reach (use counts and percentages)?  
> 4. Write the full rewritten claim.  
> 5. What would be needed to climb one rung higher?

> [!check]- Answer & Why  
> **3. Necessary, in most but not all cases.** With Area T damage, $15/20 = 75\%$ lost normal tool naming, compared with $3/20 = 15\%$ with damage elsewhere. The comparison matters because brain damage anywhere can sometimes hurt performance.
>
> **4.** "In most adults like those studied (15 of 20), damage to tissue or wiring at Area T led to loss of normal tool naming."
>
> Do not write "everyone needs Area T." Five patients kept the ability. Their damage may have missed a key portion, they may have had backup routes, or their brains may have reorganized.
>
> **5.** The next rung is **sufficient**. You would need evidence that Area T can name tools when it is the only part doing the work. Lesion loss cannot provide this, and naming also requires seeing the object and producing words. The claim stops here.
>
> Also, 3 patients lost tool naming with damage elsewhere, so T is probably not the only site that matters.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | Safer wording |
| --- | --- | --- |
| **Ability survives damage** | Backup parts or reorganization can hide a role | "Not necessary for this person now," not "never involved" |
| **Damage cuts passing wiring** | The tissue at A may get blamed for a broken connection | "Tissue or wiring at A" |
| **Connected areas are disturbed** | A distant, undamaged area may be working poorly | "Damage at A leads to loss," without saying where the work happens |
| **Only one task tested** | You cannot tell a specific loss from a general one | "Involved in performing this task" |
| **Groups differ in other ways** | Nobody randomly assigns brain damage, so size of damage or age can be a confound | Check that the groups match |
| **One area, several abilities** | "Center for X" suggests it does only X | "Necessary for X," with no claim that X is its only job |

A **double dissociation** (two patients with opposite losses) is strong evidence that two abilities can come apart, and it counters the "one task is just harder" explanation. It still does not show that either area is sufficient, or that every brain is arranged like those two.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem (invented case)  
> "Humor center discovered!" A man had a stroke (damage from a blocked or burst blood vessel) two months ago, affecting Area J. He rated cartoons as less funny than 10 healthy people did. He was tested once, on nothing else.
>
> Write the strongest supported claim. Then name the evidence needed to climb one rung.

> [!check]- Answer & Why  
> **Claim:** "In this one man, damage that includes Area J went along with rating cartoons as less funny."
>
> **Rung: involved, at most, and tentatively.** Poor eyesight, trouble reading captions, low mood after a stroke, or general slowness could each explain the result. Healthy people also do not control for the effects of having a stroke.
>
> **To reach necessary:** compare him with stroke patients whose damage is elsewhere, and show that equally demanding tasks without humor (such as describing what a cartoon shows) are spared while humor ratings are not. Repeat the testing to reduce noise.
>
> **To widen the reach,** which is a separate dial: study a group with Area J damage and report how many show the loss.

> [!question] Transfer (invented case)  
> A woman had Area S destroyed at age 3. As an adult she speaks normally. A headline says, "Proof that Area S has nothing to do with speech." Rewrite it, and say what evidence you would want next.

> [!check]- Answer & Why  
> **Claim:** "This woman, as an adult, can speak normally without Area S."
>
> This single case does challenge "every person always needs Area S for speech." It does not show that Area S has *nothing* to do with speech. Her brain may have reorganized while young, or another part may serve as a backup.
>
> **Evidence next:** a group of people with recent damage to Area S in adulthood, compared with people with damage elsewhere. If many of them lose normal speech, Area S is usually necessary in adults, even though she manages without it.

### Retention Anchors

**Decision triggers**

- When you read "center for," "seat of," or "the X area," ask **how strong** and **how many brains**.
- When you read about one amazing patient, write "in this patient" first.

**Invariants**

- Loss after damage can support "involved" or "necessary," never "sufficient" by itself.
- More tests on one person reduce noise about that person. They do not add people.
- Rung and reach are separate: a strong claim about one brain is still about one brain.

**Error traps**

- "He lost it, so it lives there." The damage may have cut a route.
- "She kept it, so the area is useless." Backups or reorganization may be covering.
- "Necessary, so it does the job alone." A required part is usually one of several.

## Chapter 1 Synthesis: Broken Brains as Experiments: Lesion Dissociations

The chapter's argument in one line: **damage lets us see which abilities can come apart, but it takes more care to say what any one brain area does.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    L["Lesion: a natural experiment"]

    L --> T["Loss of local tissue"]
    L --> W["Cut pathway<br/>(disconnection)"]
    L --> R["Connected area works badly<br/>(remote disruption)"]

    T --> B["Behaviour compared with healthy people:<br/>what is impaired, what is preserved"]
    W --> B
    R --> B

    O["Time and practice"] --> G["Recovery or reorganization<br/>may change the picture"]
    G --> B

    B --> S["Single dissociation:<br/>A impaired, B preserved"]
    S --> C{"Could A simply be harder?"}
    C -->|"add a patient with<br/>the opposite pattern"| D["Double dissociation:<br/>at least partly separate mechanisms"]

    S --> M["Memory example:<br/>forming new event memories is badly impaired,<br/>while short holding, much older knowledge<br/>and some skill learning continue"]

    B --> N["Claim about an area:<br/>involved or necessary at most,<br/>never sufficient from loss alone"]
    N --> H["State how many brains:<br/>in this patient"]
```

*Reading tip:* top to bottom, you go from **what happened to the brain**, to **what the person can do**, to **what you are allowed to conclude**. The conclusion that skill and event memory can come apart is an inference from behaviour.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | Failure mode |
| --- | --- | --- | --- |
| **Single** vs **double dissociation** | One pattern: A impaired, B preserved | Two patients show opposite patterns on the same two tasks | Counting two patients with the *same* pattern as "double" |
| **Holding** vs **forming** | Information is used right now | It must survive after attention moves on | "She repeated it back, so she'll remember it" |
| **Forming** vs **keeping** | The problem is with *new* memories | The problem is using what was stored earlier | "Old memories are fine, so memory is fine" |
| **Skill** vs **event memory** | The person can *show* improvement | The person can *tell* you what happened | "He can't recall practising, so he learned nothing" |
| **Necessary** vs **sufficient** | The ability fails without it | It can produce the ability by itself | Jumping from "lost after damage" to "this area does it" |
| **Local loss** vs **disconnection / remote disruption** | The damaged tissue's own work may be missing | Intact areas can't communicate, or get changed input | Naming a "center" without checking wires and partners |
| **Recovery** vs **unimportance** | Function returns over time | *Not a conclusion that recovery supports* | "It came back, so the area never mattered" |
| **Claim strength** vs **reach** | Asking *how strong*: involved, necessary, sufficient | Asking *how many brains* it covers | Treating many tests on one person as many people |

### Interleaved Practice Set

All patients below are invented for practice. Answer before opening each check.

> [!question] Problem 1: The puzzle he has "never seen"  
> After damage to both hippocampi, Mr. K repeats six digits correctly. Ten minutes later he cannot recall being given them. Over five days he gets steadily faster at a tracing puzzle, but each day says it is new to him. He tells childhood stories well.
>
> Which memory jobs are impaired or spared? What is wrong with saying "the hippocampus is where memories are stored"?

> [!check]- Answer & Why
>
> - **Holding:** largely spared (digits repeated at once).
> - **Forming new event memories:** badly impaired.
> - **Keeping older knowledge:** much of it spared (childhood stories), though some memories, especially recent ones, can be lost.
> - **Skill learning:** continuing. He *shows* learning he cannot *tell* you about.
>
> The storage claim fails because old memories survive damage to both hippocampi. A better statement: the hippocampus, working with cortex, is needed to link new event memories, and storage is spread across the brain.

> [!question] Problem 2: Two opposite lists  
> Healthy people repeat about 7 digits and recall most of a short story the next day. Ms. R repeats only 2 digits but recalls the story normally the next day. Mr. S repeats 7 digits but cannot recall the story after 10 minutes.
>
> A classmate says, "Story recall is just harder than digit repetition." Do you agree?

> [!check]- Answer & Why  
> No. This is a **double dissociation**. If one shared mechanism were damaged and story recall were simply harder, Mr. S's pattern could happen, but Ms. R's should not.
>
> You can conclude that short holding and forming lasting memories rely on **at least partly separate** mechanisms. You cannot conclude that they share nothing, or where either one "lives."

> [!question] Problem 3: Forty trials  
> Healthy people score 90–100% on naming pictures of tools and of animals. Patient A scores 45% on tools and 93% on animals. Patient B scores 60% on tools and 94% on animals. Each was tested 40 times. A report announces a double dissociation "confirmed across 80 tests."
>
> Find two problems.

> [!check]- Answer & Why
>
> 1. **Both patterns point the same way.** Tools are impaired and animals preserved in both, so these are two single dissociations. A double dissociation needs someone with animals impaired and tools preserved.
> 2. **Tests are not people.** Repeated trials make each patient's score more reliable, but there are still only two brains.
>
> Also check that neither has a problem seeing the tool pictures in particular. Task difficulty remains a possible explanation.

> [!question] Problem 4: Seen but not named  
> After a stroke, Mrs. D cannot name objects she sees, though she can show how to use them. She names the same objects quickly by touch. Six months later, naming by sight has improved. A headline says: "Damaged spot was the naming center, but apparently not a vital one."
>
> Rewrite the headline.

> [!check]- Answer & Why  
> One good version: *"In this patient, something affected by the damage was needed, at that time, to name objects from sight."*
>
> - Naming by touch works, so naming as a whole was not lost.
> - Showing how to use objects suggests she still sees and recognizes them.
> - A **disconnection** between vision and language areas is a strong possibility.
> - Improvement could reflect recovery, reorganization or a new method. It does not show the spot was unimportant.

### Novel Transfer Challenge

> [!question] The "brain GPS" story  
> Two invented patients take the same two tasks. Both have had their eyesight checked and found normal.
>
> - **Task A:** pick out familiar landmarks from photos.
> - **Task B:** given a landmark's *name*, say which way to turn there to get home.
>
|  | Task A | Task B |
| --- | --- | --- |
| Healthy comparison people | Good | Good |
| Patient N | Good | Poor |
| Patient P | Poor | Good |
>
> N has damage in region R. A scan also shows that a distant, undamaged region T is unusually inactive. Eight months later, N's Task B score has improved.
>
> A headline reads: *"Two patients prove region R is the brain's GPS, and recovery shows R grew back."*
>
> What can you conclude, what can't you, and what would you check next?

> [!check]- Answer & Why  
> **You can conclude:**
>
> - N and P form a **double dissociation**, so recognizing landmarks and knowing which way to turn rely on at least partly separate mechanisms.
> - In N, something affected by the damage to R was needed, at that time, for the turning task.
>
> **You cannot conclude:**
>
> - **That R is "the GPS."** Loss does not show R is sufficient. "GPS" also covers far more than was tested.
> - **That both patients tell us about R.** Only N's damage is described.
> - **That R itself did the lost work.** T's low activity suggests possible **remote disruption**, and cut pathways are another possibility.
> - **That R grew back.** Better scores could come from T recovering, circuits reorganizing or N using a new strategy.
>
> **Check next:** whether T's activity rose as N improved, whether pathways between R and T are damaged, how N solves Task B now, and whether other people with R damage show the same pattern.
>
> **Carry forward:** first ask *what came apart*, then *how strong* a claim that supports, and *about how many brains*.


# Headline Autopsy: What fMRI Can and Cannot Tell You

## 'Brain Scan Shows You Love Your Phone': Headline vs. Experiment

## 'Brain Scan Shows You Love Your Phone': Headline vs. Experiment

### Advance Organizer

**Where you are.** Chapter 1 used brain damage to ask what happens when a part is *lost*. This chapter turns to scans of brains that are working, and to the headlines written about them.

**Two refreshers:**

- **Fair tests:** if two situations differ in only one way, a difference in the result can be traced to that one thing.
- **"Brain center" claims:** evidence may show that a region is *involved*, *necessary* or *sufficient*, and these are claims of very different strength.

**The problem this unit solves.** A headline shows a brain with a bright orange spot and says *"You love your phone!"* You will learn to work out what was actually done to produce that spot.

> [!question] Entry Prediction  
> A brain picture shows one orange spot, and everything else is gray. What were the gray areas doing during the scan? Commit to one answer.
>
> - (a) Nothing; they were resting.
> - (b) Less than the orange spot.
> - (c) You cannot tell from the color. Some may have been working very hard.

> [!check]- Answer & Why  
> **(c).** The color usually marks a *difference between two situations*. An area that worked hard in both situations has little or no difference, so it stays gray. The rest of this unit shows how that happens.

### Concrete-to-Abstract Model

#### The concrete case

The study below is invented for teaching, with simplified numbers.

A volunteer lies in an **fMRI** (functional magnetic resonance imaging) scanner. This machine takes repeated pictures of the brain and picks up an **indirect signal linked to brain activity**. It does not count spikes.

The volunteer sees two kinds of picture, many times each, in shuffled order:

- **Task:** pictures of their own phone.
- **Control:** pictures of other everyday objects, such as a stapler or a mug.

For each small spot in the brain, the researchers then:

1. **Average** the signal over all the phone trials, which reduces measurement noise.
2. **Average** the signal over all the control trials.
3. **Subtract** the control average from the phone average.
4. **Color** the spot only if the difference passes a chosen **cutoff**, a minimum needed to count.

Step 3 is the **task-minus-control contrast**: the signal in one condition minus the signal in the other, worked out spot by spot. The finished picture, with color painted by a computer onto the passing spots, is an **activation map**.

#### The structure

```mermaid
flowchart TD
    T["Task: see own phone"] --> A1["Average the task trials, spot by spot"]
    C["Control: see other objects"] --> A2["Average the control trials, spot by spot"]
    A1 --> S["Subtract: task minus control"]
    A2 --> S
    S --> Q{"Difference passes the cutoff?"}
    Q -- Yes --> P["Paint the spot"]
    Q -- No --> G["Leave it uncolored"]
    P --> M["Activation map"]
    G --> M
    M -. "claim-measurement gap" .-> H["Headline: You love your phone"]
```

The dotted arrow marks the **claim-measurement gap**: the distance between what a claim *says* and what the study actually *measured*. Here, the study measured a signal difference between two sets of pictures. The word "love" appears nowhere in the procedure.

#### The invariant

This rule holds for every activation map you meet in this unit:

> **Color answers "Where did the signal differ between these two conditions by enough to count?"**

So you cannot read a map until you know **both** conditions. This is your fair test again. Whatever differs between task and control is a possible reason for the color. Your own phone differs from a stapler in familiarity, in personal meaning, and perhaps in screen brightness and color. Any of these could be a **confound**.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: building the map

Follow four spots, A to D. For teaching, pretend a bigger number means more activity. The cutoff is a rise of **5 units or more** during the task.

**Step 1: average the trials.** Here is spot B over five trials of each kind.

- Phone: $(57+60+56+59+58) \div 5 = 58$
- Control: $(51+48+52+49+50) \div 5 = 50$

*Why:* single trials jump around. Averaging gives a steadier estimate of each condition.

**Step 2: subtract, then apply the cutoff.**

| Spot | Phone | Control | Phone − control | Colored? |
| --- | --- | --- | --- | --- |
| A | 180 | 179 | +1 | No |
| B | 58 | 50 | +8 | **Yes** |
| C | 140 | 132 | +8 | **Yes** |
| D | 40 | 46 | −6 | No |

*Why subtract:* both conditions involve looking at a picture. Subtracting cancels much of what they share and leaves what differs.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 290" role="img" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>Task minus control produces the activation map (svg_diagram)</title>  
<rect x="0" y="0" width="680" height="290" fill="`#ffffff`" />  
<g font-size="15" font-weight="bold" text-anchor="middle" fill="`#111111`">  
<text x="115" y="30">Phone pictures</text><text x="340" y="30">Control pictures</text><text x="565" y="30">Activation map</text>  
<text x="227" y="157" font-size="28">−</text><text x="452" y="157" font-size="28">=</text>  
</g>  
<g fill="`#f5f5f5`" stroke="`#555555`" stroke-width="2">  
<ellipse cx="115" cy="148" rx="95" ry="95" /><ellipse cx="340" cy="148" rx="95" ry="95" /><ellipse cx="565" cy="148" rx="95" ry="95" />  
</g>  
<g>  
<circle cx="75" cy="115" r="30" fill="`#333333`" /><circle cx="155" cy="115" r="30" fill="`#cccccc`" /><circle cx="75" cy="185" r="30" fill="`#666666`" /><circle cx="155" cy="185" r="30" fill="`#e0e0e0`" />  
<circle cx="300" cy="115" r="30" fill="`#333333`" /><circle cx="380" cy="115" r="30" fill="`#d4d4d4`" /><circle cx="300" cy="185" r="30" fill="`#6e6e6e`" /><circle cx="380" cy="185" r="30" fill="`#dadada`" />  
<circle cx="525" cy="115" r="30" fill="`#dddddd`" /><circle cx="605" cy="115" r="30" fill="`#b84300`" /><circle cx="525" cy="185" r="30" fill="`#b84300`" /><circle cx="605" cy="185" r="30" fill="`#dddddd`" />  
</g>  
<g font-size="13" text-anchor="middle" fill="`#111111`">  
<text x="155" y="120">B 58</text><text x="155" y="190">D 40</text><text x="380" y="120">B 50</text><text x="380" y="190">D 46</text><text x="525" y="120">A +1</text><text x="605" y="190">D −6</text>  
</g>  
<g font-size="13" text-anchor="middle" fill="`#ffffff`">  
<text x="75" y="120">A 180</text><text x="75" y="190">C 140</text><text x="300" y="120">A 179</text><text x="300" y="190">C 132</text><text x="605" y="120">B +8</text><text x="525" y="190">C +8</text>  
</g>  
<g font-size="12" text-anchor="middle" fill="`#333333`">  
<text x="115" y="268">darker = higher signal</text><text x="340" y="268">darker = higher signal</text><text x="565" y="268">color = rose by 5 or more</text>  
</g>  
</svg>

*Spot A has the highest signal yet stays gray. Spots B and C get the same color despite very different levels.*

**Step 3: translate the headline.**

> "In this volunteer, spots B and C gave a higher signal while viewing their own phone than while viewing other objects, by enough to pass the cutoff."

*Why stop there:* that sentence contains only what was done. It is one person, and no feeling of love was tested. On the claim ladder, a map like this can at most suggest that a spot is **involved**. To ask whether it is *necessary*, you would need evidence about what is lost when it is damaged or cut off.

#### Faded practice: you finish the map

> [!question] Your turn  
> Headline: *"Scientists find where your brain does math."*  
> **Task:** solve multiplication problems. **Control:** stare at a plus sign. Cutoff: a rise of 5 or more. Color gets brighter as the difference gets bigger.
>
| Spot | Math | Plus sign |
| --- | --- | --- |
| P | 62 | 51 |
| Q | 130 | 129 |
| R | 75 | 69 |
| S | 44 | 52 |
>
> 1. Which spots are colored, and which is brightest?
> 2. Name two things, besides multiplying, that differ between the conditions.

> [!check]- Answer & Why  
> **1.** The differences are P = +11, Q = +1, R = +6 and S = −8. **P and R** are colored, and **P is brightest**. R has a higher signal during math than P does (75 against 62), but P *changed* more. Q may be busy in both conditions. S was higher during the plus sign, so it is left out of this "higher during math" map.
>
> **2.** Possible answers: reading digits and symbols, moving the eyes across a problem, holding numbers in mind, concentrating harder. The color could reflect any of these, so "where math happens" is much broader than the contrast can support.

#### Misconception repair

**Misconception 1: "The colored spot is the only part of the brain that is working."**  
In the worked example, A had the biggest signal and stayed gray because it changed very little. Vision, attention and other processes needed in *both* conditions largely cancel out. A colored spot is also not a self-contained "phone module": it works through its connections with other areas, including some that never get colored.

**Misconception 2: "The color shows how hard that area is working."**  
Color reports something about the **difference**. Depending on the map, it shows either how big the difference is or how clearly it stands out from the noise. Check the map's color key. Neither is a reading of total effort. Change the control and the colors can change, even if the brain does exactly the same thing during the task.

**Two further cautions:**

- **Color is not a count of spikes.** The scanner's signal is an indirect stand-in for brain activity.
- **Color is not a guarantee.** A scan checks a very large number of spots, so some may pass a cutoff by chance alone. These are false alarms.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In two or three sentences, explain how a brain area can be working hard during a task and still be gray on the activation map.

> [!check]- Answer & Why  
> The map shows task **minus** control. If the area works about equally hard in both conditions, the subtraction leaves a difference near zero, which does not pass the cutoff. Gray therefore means "no difference large enough to count was shown here," not "switched off."

> [!question] 2. New headline  
> *"Brain scans prove sleep recharges your memory hub."*
>
> The study: a volunteer learns word pairs, sleeps a full night, and is then scanned.  
> **Task:** recall the learned pairs. **Control:** read new word pairs.  
> The hippocampus is colored (task higher than control).
>
> (a) Translate the color into plain words. (b) Identify the biggest claim-measurement gap. (c) Propose a comparison that would actually test the role of sleep.

> [!check]- Answer & Why  
> **(a)** In this volunteer, the signal in the hippocampus was higher while recalling learned pairs than while reading new ones, by enough to pass the cutoff.
>
> **(b)** **Sleep was never compared with anything.** Both conditions came after the same night's sleep, so the subtraction cannot show what sleep changed. "Recharges" was not measured either.
>
> **(c)** Run the same learning and scanning after a night of sleep *and* after a night awake, then compare the recall-minus-reading difference between the two. Use different word lists, repeat over several nights, and assign the sleep and awake nights at random. Also record how many pairs are recalled. Tiredness could lower attention or make the task harder, so that confound still needs checking.

### Retention Anchors

**Core ideas**

- **Task-minus-control contrast:** one condition's signal minus the other's, spot by spot.
- **Activation map:** color painted where that difference passes a cutoff.
- **Claim-measurement gap:** what the headline says compared with what was measured.

**Cause-and-effect chain**  
Choice of conditions → averaged signals → subtraction → cutoff → color → (a writer's interpretation) → headline

**Limits to remember**

- Gray does not mean idle.
- Bright does not mean "working hardest."
- Change the control, and the map can change.
- A colored spot alone does not show that the area is necessary or sufficient.
- Anything never compared cannot be explained by the contrast.

**Your translation sentence**

> "Here, the signal was higher during **[task]** than during **[control]** in **[these spots]**, by enough to pass the cutoff."

If you cannot fill in the control, you do not yet know what the color means.

## Blood, Not Spikes: The BOLD Signal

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

## Slow and Blurry: Limits in Time and Space

## Slow and Blurry: Limits in Time and Space

### Advance Organizer

You know that fMRI tracks a **blood** signal (BOLD, blood-oxygen-level-dependent), not spikes. This unit asks the next question: **how fine a detail can that signal show?**

There are two limits:

- **Time:** how close together two events can be and still be told apart.
- **Space:** how small a thing the scan can pick out.

A headline can fail on either one. If it claims a detail finer than the measurement can deliver, the study's data cannot support it.

> [!question] Entry Prediction  
> A person in a scanner sees two brief flashes, **0.2 seconds apart**. Both drive the same small patch of brain. What will the blood signal from that patch look like?
>
> A. Two separate bumps, 0.2 seconds apart  
> B. One larger bump, arriving seconds later  
> C. One bump at the exact moment of the flashes
>
> Commit to an answer and a reason.

> [!check]- Answer & Why  
> **B.** Blood flow changes over seconds. Each flash starts its own slow rise and fall, and the two overlap almost completely. The scanner records their combined total, which looks like one bump. A is what you would expect if the signal were as fast as the neurons. C ignores the time blood vessels take to respond.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one second inside a scanner

Mia lies in a scanner. A face appears. Within about half a second she recognises it, and by one second she has pressed a button.

Her neurons have done the whole job in about one second. The blood response has barely started. It peaks about **5 seconds** after a brief event and takes well over 10 seconds to settle.

This lag between neural activity and the blood response is the **hemodynamic delay** (*hemo* means blood, *dynamic* means changing, so read it as "blood-response delay").

#### Representational: two events, two nearly identical curves

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 330" role="img" font-family="sans-serif" font-size="13" width="100%">  
<title>Two brief events 0.2 seconds apart produce almost overlapping blood responses (svg_diagram)</title>  
<text x="60" y="22" fill="currentColor" font-size="14">Blood response to two events 0.2 s apart (svg_diagram)</text>  
<line x1="60" y1="240" x2="610" y2="240" stroke="currentColor" stroke-width="1" />  
<line x1="60" y1="45" x2="60" y2="285" stroke="currentColor" stroke-width="1" />  
<line x1="195" y1="60" x2="195" y2="240" stroke="currentColor" stroke-width="1" stroke-dasharray="2 4" />  
<text x="195" y="47" text-anchor="middle" fill="currentColor">peak, about 5 s</text>  
<polyline fill="none" stroke="`#3b82f6`" stroke-width="3" points="60,240 87,236 100,226 114,202 127,171 141,137 154,105 168,80 181,65 195,60 208,64 222,76 249,109 276,148 303,181 330,208 357,226 384,240 438,253 492,256 546,253 600,249" />  
<polyline fill="none" stroke="`#f97316`" stroke-width="2" stroke-dasharray="7 5" points="65,240 92,236 105,226 119,202 132,171 146,137 159,105 173,80 186,65 200,60 213,64 227,76 254,109 281,148 308,181 335,208 362,226 389,240 443,253 497,256 551,253 605,249" />  
<line x1="61" y1="262" x2="61" y2="282" stroke="`#3b82f6`" stroke-width="3" />  
<line x1="66" y1="262" x2="66" y2="282" stroke="`#f97316`" stroke-width="3" />  
<text x="76" y="276" fill="currentColor">the two events themselves</text>  
<line x1="390" y1="80" x2="425" y2="80" stroke="`#3b82f6`" stroke-width="3" />  
<text x="433" y="84" fill="currentColor">response to event A</text>  
<line x1="390" y1="104" x2="425" y2="104" stroke="`#f97316`" stroke-width="2" stroke-dasharray="7 5" />  
<text x="433" y="108" fill="currentColor">response to event B</text>  
<text x="60" y="301" text-anchor="middle" fill="currentColor">0</text>  
<text x="195" y="301" text-anchor="middle" fill="currentColor">5</text>  
<text x="330" y="301" text-anchor="middle" fill="currentColor">10</text>  
<text x="465" y="301" text-anchor="middle" fill="currentColor">15</text>  
<text x="600" y="301" text-anchor="middle" fill="currentColor">20</text>  
<text x="330" y="322" text-anchor="middle" fill="currentColor">seconds after event A (schematic shape)</text>  
</svg>

The scanner does not get these two curves separately. It gets roughly their **sum**: one broad bump.

**Temporal resolution** is the smallest time gap between two events that a measurement can tell apart (*temporal* means to do with time). Neurons work in fractions of a second. The BOLD signal is spread over seconds, so its temporal resolution is poor for split-second questions.

#### Representational: one box, one number

The scanner divides the brain into small 3D boxes. Each box is a **voxel** (think "volume pixel"). A typical voxel is 2 to 3 millimetres on each side, and each snapshot gives **one number per voxel**.

**Spatial resolution** is the smallest distance at which a measurement can tell two things apart.

How many neurons share that one number? Take a 3 mm voxel filled with cortex:

$$
3 \times 3 \times 3 = 27 \text{ cubic millimetres}
$$

Using a rough round figure of 30,000 neurons per cubic millimetre (the real value varies by area):

$$
27 \times 30{,}000 = 810{,}000 \text{ neurons}
$$

A 2 mm voxel holds $8 \times 30{,}000 = 240{,}000$. So a typical voxel pools **hundreds of thousands of neurons or more**.

```mermaid
flowchart TD
    A["Brief event"] --> B["Neural activity in hundreds of thousands of neurons<br/>(fractions of a second)"]
    B --> C["Blood vessels respond<br/>(peak about 5 s later)"]
    C --> D["One pooled number per voxel"]
    D --> E["Compare task with control"]
    E --> F["Coloured activation map"]
    B -. "fine timing is smeared here" .-> C
    C -. "who did what is lost here" .-> D
```

#### Abstract: the invariant rule

> **A claim cannot be finer than the measurement behind it.**
>
> - A slow, spread-out signal cannot settle the order of events much closer together than its spread and its variation.
> - A pooled number cannot tell you what the individual members of the pool did.

### First-Principles Mechanism & Misconceptions

#### Why the delay does not simply cancel out

You might object: "If the signal is always 5 seconds late, just subtract 5 seconds."

That would work if every patch of brain were late by **exactly the same amount** and the response were sharp. Neither is true:

1. **It is spread out.** Blood vessels widen and flow changes gradually, so one instant of activity becomes many seconds of signal.
2. **The lag varies.** Peak time can differ by a second or more between brain areas and between people, partly because their blood supply differs.

Suppose area X's signal peaks 0.5 seconds before area Y's. X's neurons may have acted first. Or Y may just have slower blood vessels, even if its neurons acted first. Blood supply is a **confound** for neural order.

#### Why the blur in space happens

A voxel adds together everything inside its box. Blood also does not respect the box edges: it drains through veins that can carry the signal some distance from the active neurons.

Research scanners can use voxels under 1 mm. That helps, but a 1 mm cube of cortex still holds tens of thousands of neurons. Smaller boxes also give weaker, noisier readings, so sharpness has a price.

#### Misconception 1: "fMRI shows the brain working in real time, like a video"

> [!question] Predict  
> A scanner takes a whole-brain snapshot every second. Does that make it a live video of thought, accurate to the second?

> [!check]- Answer & Why  
> **Refute:** No. The snapshot taken now mostly reflects activity from several seconds ago, blended with activity from other moments. Taking snapshots faster only traces the same slow curve in finer steps.
>
> **Repair:** *How often you sample* is different from *how fast the thing you sample can change*. Checking a slow thermometer ten times a second does not make it respond faster. The coloured maps in headlines are also usually built from many trials and a task-minus-control comparison, so they are summaries and not live frames.

#### Misconception 2: "A voxel is like a camera pixel showing single neurons"

> [!question] Predict  
> A voxel shows no difference between task and control. Can you conclude that none of its neurons changed what they were doing?

> [!check]- Answer & Why  
> **Refute:** No. A small group may have changed while being swamped by the rest. Or some neurons became more active while others became less active, leaving the total about the same.
>
> **Repair:** Picture one noise meter for a whole stadium section. It reports how loud the crowd is, not who said what. The analogy breaks in one way that makes fMRI even more indirect: a noise meter measures sound as it happens, while a voxel measures a blood change, seconds late, and not the spikes themselves.

The same caution applies to coloured blobs. The BOLD signal reflects input and local processing more than output firing. A blob marks where the signal **differed** between task and control. It does not show a lone "centre" doing the job by itself, and uncoloured areas are not necessarily idle.

#### Boundary conditions: what fMRI *can* do with time

- **Slow sequences are readable.** If a waiting period and a response period are separated by many seconds, their signals can be told apart.
- **Same patch, two conditions.** Comparing one area with itself keeps its blood supply the same. With careful design and many trials, shifts of a fraction of a second can sometimes be detected.

So "fMRI knows nothing about timing" is too strong. The weak point is reading **split-second order**, especially **between different areas**.

### Contrasting Cases

#### Worked example (fully solved)

**Headline:** *"Scans reveal your emotion area reacts a split second before your reasoning area."*

| Step | Reasoning | Why this step |
| --- | --- | --- |
| 1. What detail does the claim need? | Order of two areas, less than a second apart | The claim sets the bar |
| 2. What can the measurement deliver? | A blood response peaking about 5 s later, spread over seconds, with lag that differs by area | This is the limit of the tool |
| 3. Any other explanation? | The "first" area may simply have faster blood vessels | A confound can produce the same result |
| 4. Verdict | **Not supported** by comparing BOLD timing | The needed detail is finer than the dependable detail |

The verdict does not say the order is false. It says this evidence cannot show it.

#### Faded example (you finish it)

> [!question] Your turn  
> **Headline:** *"Brain scan pinpoints the single neuron that stores your grandmother's face."* The study used 3 mm voxels.
>
> 1. Detail needed: **one neuron**
> 2. Detail delivered: ______
> 3. What could produce a lit voxel: ______
> 4. Verdict: ______

> [!check]- Answer & Why  
> 2. One pooled blood-based number for a box holding roughly 810,000 neurons (if filled with cortex).  
> 3. Changes across many neurons in the box. The number cannot say which ones or how many.  
> 4. **Not supported.** The claim is finer than the measurement by a factor of hundreds of thousands. Averaging more trials would give a steadier number for the box, but would not split the box into neurons.

#### Side by side

| Claim from an fMRI study | Detail needed | Fit? |
| --- | --- | --- |
| A visual area responds more during 20 s of pictures than 20 s of blank screen | Large area, tens of seconds | **Yes**, both limits are respected |
| Activity in a patch stays raised during a 12 s wait, before the answer period | Slow phases, seconds apart | **Yes**, plausible with a suitable design |
| Area A acts a tenth of a second before area B, so A triggers B | Split-second order across areas | **No**, timing limit (and order alone would not prove cause) |
| *Non-example:* An area lights up during music, so it is necessary for enjoying music | Neither fine timing nor fine location | **No**, but for a different reason |

The last row matters. Time and space limits are not the flaw there. The flaw is on the claim-strength ladder: activation shows **involved**, not **necessary**. Check resolution, then keep checking.

### Exit Check (Unassisted Production)

Answer from memory before opening each one.

> [!question] 1. Mechanism recall  
> Explain why a scanner that takes faster snapshots still cannot reveal the split-second order of thoughts.

> [!check]- Answer & Why  
> The limit is in the signal, not mainly in the camera. The blood response peaks about 5 seconds after a brief event and is spread over many seconds, so close events overlap. Its lag also varies between areas. Faster snapshots trace this slow, uneven curve more finely but do not make it follow neurons more closely.

> [!question] 2. Discrimination  
> Which claim is more believable from fMRI, and why?  
> (a) "This patch was more active while people held a number in mind for 15 seconds than while they rested."  
> (b) "Within this voxel, neurons for the number 7 fired just before neurons for the number 3."

> [!check]- Answer & Why  
> **(a).** It needs only a difference lasting many seconds, measured for a whole patch. (b) fails twice: it needs to separate neurons inside one voxel (space) and order split-second firing (time). It also treats a blood signal as a direct record of spikes.

> [!question] 3. Novel transfer  
> An ad says: *"Our scans prove that within half a second of starting our focus app, attention travels from the front of your brain to the back."* Judge it.

> [!check]- Answer & Why  
> **Not supported by fMRI.** It needs split-second order between areas. The BOLD signal is delayed by seconds and smeared, and front and back areas may differ in how fast their blood responds. Even a real change in the map would not show that "attention travels", or that the app improves focus. The second claim would need a fair comparison, such as random assignment to the app or a control activity.

> [!question] 4. Spiral link: noise and averaging  
> A team repeats an experiment for 200 trials and averages. Which problem does this reduce: random noise, blood-vessel lag that differs between areas, or many neurons sharing a voxel?

> [!check]- Answer & Why  
> **Random noise only.** Noise goes up on some trials and down on others, so it tends to cancel. An area's slower blood supply pushes in the same direction every trial, so it survives averaging. The pooling inside a voxel happens in every measurement too. Averaging gives a **cleaner** picture of a blurred signal, not an unblurred one.

### Retention Anchors

**Lean primitives**

- **Hemodynamic delay:** the blood response lags neural activity and peaks about 5 s after a brief event.
- **Temporal resolution:** the smallest time gap a measurement can tell apart.
- **Voxel:** a small 3D box of brain that yields one number per snapshot.
- **Spatial resolution:** the smallest distance a measurement can tell apart.

**Causal edges**

- Slow blood response → close events overlap → split-second order is lost.
- Lag differs between areas → BOLD order can mislead about neural order.
- Many neurons pooled per voxel → individual neuron activity is hidden.
- Averaging → less random noise, same systematic lag and same pooling.

**Refuted misconceptions**

- ✗ "fMRI is a live video." ✓ It is a delayed, smeared blood signal, usually summarised over many trials.
- ✗ "A voxel is a pixel showing neurons." ✓ It is one pooled reading from a very large population.
- ✗ "A coloured area is a solo centre that fires." ✓ It marks a blood-signal difference between conditions, not a direct record of spikes or proof of working alone.

**One-line test:** *Is the claim finer in time or space than the signal behind it?*

## Thousands of Tests, Small Groups, and a Dead Salmon

## Thousands of Tests, Small Groups, and a Dead Salmon

### Advance Organizer

**Goal.** Given a brain-scan claim you have never seen, you will estimate how many voxels could light up by luck and raise up to three flags:

1. The study did not correct for its many tests.
2. It picked voxels using the same result it then reports.
3. It linked a trait to brains in only a few dozen people.

**Refreshers.**

- From "Headline vs. Experiment": a colored brain map shows where a task differed from a control, based on a blood signal, and the headline may claim far more than that comparison showed.
- From "Noise, Averaging, and Lucky Hits": noisy measurements sometimes look like real effects, and more tries give luck more chances.

**When to use this.** Use it whenever a claim rests on "these areas lit up" or "this brain measure tracks that personality trait, habit or ability."

> [!question] Entry Prediction  
> In 2009, Craig Bennett and colleagues put an Atlantic salmon in an fMRI scanner and showed it photos of people in social situations. The salmon was dead.
>
> The software tested 8,064 voxels (small 3D boxes of the scan image). Each voxel with nothing going on still had a 1-in-1,000 chance of passing the test by luck. How many voxels do you expect to be colored: 0, about 8, or about 800?

> [!check]- Answer & Why  
> **About 8**, because $8{,}064 \times 0.001 \approx 8$.
>
> The researchers actually found **16** colored voxels, some of them clumped inside the salmon's brain cavity. The estimate is a ballpark, so a single scan can land above or below it. The important point is that the answer is not zero, even when there is nothing to find.
>
> When the researchers adjusted the test to account for all 8,064 tries, no voxels survived.

### Conceptual Why + Worked Example

#### Why colored does not mean real

The software runs a separate test on every voxel. It colors a voxel when the result passes a **bar** that a researcher chose.

The **per-voxel false-alarm chance** is the chance that a voxel with nothing real going on passes that bar anyway. Like the fire alarms in "Counting Backwards," some alarms ring with no fire.

$$
\text{expected lucky blips} \approx \text{voxels tested} \times \text{false-alarm chance per voxel}
$$

A 1-in-1,000 chance sounds strict. Across 50,000 voxels, it produces about 50 false alarms.

**Multiple-comparisons correction** means making the evidence bar stricter because many tests were run. The strictest common version, called the Bonferroni correction, divides the accepted risk by the number of tests:

$$
\text{new bar per voxel} = \frac{0.05}{\text{number of voxels}}
$$

This keeps the chance of even one lucky voxel in the whole scan at no more than about 1 in 20. Other, gentler corrections limit how much of the colored map is likely to be luck.

Even a voxel that survives correction is not a direct recording of neurons firing. BOLD is a delayed blood signal. A colored spot also does not show that this spot does the whole job by itself, since functions emerge from connected parts.

#### Why picking and then measuring inflates the result

**Circular voxel selection** means using a result to choose voxels, then reporting the strength of that same result in the chosen voxels.

Below, strength is written as $r$, a score from −1 to +1 for how closely two things rise and fall together (0 means no straight-line link). This is a simplified cartoon in which every voxel has the same weak real link of 0.10.

| Voxel | Luck, first group | First group shows | Picked (above 0.50)? | New group shows |
| --- | --- | --- | --- | --- |
| A | +0.60 | 0.70 | Yes | 0.05 |
| B | −0.15 | −0.05 | No | 0.30 |
| C | +0.55 | 0.65 | Yes | 0.15 |
| D | +0.05 | 0.15 | No | 0.00 |
| E | −0.30 | −0.20 | No | 0.55 |

The picked voxels average about **0.68** in the first group but only **0.10** in the new group. Picking the winners also picks the voxels that had the most helpful luck, and that luck does not come back on schedule.

The fix is to **choose with one set of data and measure with another**. Researchers can also name the location before looking at their results.

In 2009, Edward Vul and colleagues reviewed studies reporting high brain-trait links and found that more than half of those surveyed had used this kind of non-independent analysis.

#### Why small groups give unstable links

**Small-sample instability** means that a link measured in few people can change greatly when you measure a different few people. One or two unusual participants can create, erase or reverse it.

In 2022, Scott Marek, Brenden Tervo-Clemmens and colleagues analyzed brain and trait data from nearly 50,000 people. With samples of 25, chance alone could move a measured link by about 0.5 in either direction. The links that held up were typically far weaker than that, and reproducing them usually took thousands of people.

So a striking link in 20 people is a poor guide to the next 20.

#### The procedure

```mermaid
flowchart TD
    A["Brain-scan claim"] --> B["Step 1: voxels tested × false-alarm chance"]
    B --> C{"Step 2: corrected for many tests?"}
    C -- No --> F1["Flag: colored voxels may be luck"]
    C -- Yes --> D{"Step 3: same data used to pick and to measure?"}
    F1 --> D
    D -- Yes --> F2["Flag: strength is inflated"]
    D -- No --> E{"Step 4: trait linked in only a few dozen people?"}
    F2 --> E
    E -- Yes --> F3["Flag: link is unstable"]
    E -- No --> V["Step 5: report every flag raised"]
    F3 --> V
```

#### Worked example (invented study)

> **"Scans Reveal the Brain's Procrastination Spot"**  
> Researchers scanned 24 students and tested 50,000 voxels for a link with a procrastination questionnaire, using a 1-in-1,000 bar per voxel. No correction is described. 63 voxels passed. In those voxels, the link was $r = 0.80$.

| Step | What you do | Why |
| --- | --- | --- |
| 1. Estimate luck | $50{,}000 \times 0.001 = 50$ | About 50 voxels could pass with no real link anywhere. The observed 63 is not far above that. |
| 2. Check correction | None. **Flag.** The strict bar would be $0.05 / 50{,}000$, or 1 in 1,000,000. | The bar used was 1,000 times looser than this. |
| 3. Check selection | Voxels were picked for their link, then that link was reported. **Flag.** | The 0.80 includes the luck that got those voxels picked. |
| 4. Check sample | A trait linked to brains in 24 people. **Flag.** | A different 24 students could give a very different value. |
| 5. Verdict | Three flags. The study offers at most a lead to test on new people. | It does not establish a "procrastination spot." |

Three flags do not prove that no link exists. They show that this study cannot tell a real link apart from luck well enough to support the headline.

### Faded Example

> **"Gratitude Lives Here, Scans Show"** (invented)  
> 18 adults were scanned. Researchers tested 40,000 voxels for a link with a gratitude questionnaire, using a 1-in-200 (0.005) bar per voxel. No correction is described. 210 voxels passed, and the link in those voxels was $r = 0.75$.

> [!question] Fill in the missing steps
>
> 1. Expected lucky blips: $40{,}000 \times 0.005 =$ ______
> 2. Correction: ______ . The strict per-voxel bar would be ______ .
> 3. Selection: is the 0.75 trustworthy as a measure of strength? Why?
> 4. Sample: ______
> 5. Verdict in one sentence: ______

> [!check]- Answer & Why
>
> 1. **200.** The 210 colored voxels are about what luck alone would give.
> 2. **None, so flag it.** The strict bar is $0.05 / 40{,}000 = 0.00000125$, or 1 in 800,000. With 40,000 tries, a 1-in-200 bar lets many false alarms through.
> 3. **No, flag it.** The voxels were chosen because they showed the link, so their luck is built into the 0.75.
> 4. **18 people is too few** for a stable trait-brain link. Flag it.
> 5. The study does not give good evidence that these voxels track gratitude, because its colored count matches luck, its strength figure is circular and its group is small.

### Boundary Conditions & Failure Modes

- **The estimate is an average, not an exact count.** Neighboring voxels tend to move together, so lucky voxels can arrive in clumps and totals can swing widely. A clump alone is not proof.
- **A count far above the estimate** suggests more than luck is involved, but not which voxels are real. The extra could also come from a confound, such as people moving their heads more during one task.
- **"Corrected" depends on the method working.** Some corrections judge clumps of voxels instead of single voxels. A 2016 test by Anders Eklund and colleagues found that some popular settings for this let through far more false results than promised.
- **Correction and circularity are separate problems.** A study can correct properly and still overstate strength by measuring it in the voxels that survived.
- **A stricter bar has a cost.** It can miss weak effects that are real. "Nothing survived" does not mean "nothing is there."
- **A location named in advance changes the count.** If researchers chose one small area before seeing results, only the tests inside it count. Choosing it after peeking does not qualify.
- **The small-group warning is aimed at differences between people.** A study comparing each person's task scan with their own control scan can detect a strong effect reliably with far fewer people.
- **Passing all three checks is not proof.** The control condition may still be poor, and a colored voxel still shows at most involvement, not that the spot is necessary or sufficient.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: unassisted  
> **"Brain Scan Predicts Who Will Ace Finals"** (invented)  
> 22 students, 60,000 voxels, a 1-in-1,000 bar per voxel, no correction mentioned. 75 voxels passed. The link between activity in those voxels and exam scores was $r = 0.82$.
>
> Give your estimate, your flags and one change that would address each flag.

> [!check]- Answer & Why  
> **Estimate:** $60{,}000 \times 0.001 = 60$ lucky blips, not far below the 75 observed.
>
> - **No correction.** Use a stricter bar. The strictest version is $0.05 / 60{,}000$, about 1 in 1.2 million.
> - **Circular selection.** Pick voxels in one group, then test their prediction in a new group. A real "prediction" has to work on people who played no part in building it.
> - **Small sample.** Exam score differences between people are being linked to brain differences, so far more than 22 students are needed.

> [!question] Problem 2: transfer to a new case (no scanner)  
> An app company tracked 30 daily habits and 20 attention scores in 25 users. It tested every habit against every score, using a 1-in-20 bar for each pair. 34 pairs passed. Its advertisement reports the 5 strongest links, measured in those same 25 users, and says these habits "sharpen your focus."
>
> What do you conclude?

> [!check]- Answer & Why  
> **Estimate:** there are $30 \times 20 = 600$ tests, so $600 \times 0.05 = 30$ lucky links are expected. Finding 34 is close to that.
>
> - **No correction** is described. The strictest bar would be $0.05 / 600$, about 1 in 12,000.
> - **Circular selection:** the 5 were chosen for being strongest, then their strength was reported from the same data.
> - **Small sample:** 25 people is too few to trust these links between differences in people.
>
> There is also an older problem: correlation is not causation. Even a link that held up would not show that the habit sharpens focus. That needs random assignment with a control condition.
>
> The voxels are gone, but the logic is the same: many tries, winners picked after looking and few people.

> [!question] Problem 3: do not flag by reflex  
> A team named one small brain area before collecting data. It scanned 30 people, each doing both a memory task and a matched control task, and corrected for every voxel tested inside that area. Location was chosen without using the new results.
>
> Which of the three flags apply?

> [!check]- Answer & Why  
> **None of the three.** The tests were corrected, the selection was independent, and the comparison is within each person, not a trait link across a few dozen people.
>
> This supports saying that the area was **involved** in the task compared with the control, if the control is well matched. It does not show that the area is necessary for memory or does the job alone.

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| "Areas lit up" | Multiply voxels tested by the false-alarm chance. |
| No mention of correction | Check the full methods; if there is none, flag it. |
| A very strong link in picked voxels | Ask whether the picking and measuring used the same data. |
| A trait linked to brains in a few dozen people | Expect the number to change in new people. |

**Invariants**

- Many tests give luck many chances.
- A winner chosen for its score tends to have had good luck.
- Small groups give jumpy links.

**Common error traps**

- "It is colored, so it is real." Color only means that a voxel passed a chosen bar.
- "The link is huge, so it must hold." A huge link in a small group is a reason for more checking.
- "A flag means the claim is false." A flag means this study has not established it.

**One-line memory hook:** *Count the tries, ask who picked the winners, then count the people.*

## Reverse Inference: Why an Active Insula Can't Prove Love

## Reverse Inference: Why an Active Insula Can't Prove Love

### Advance Organizer

**Goal:** When someone says "region R was active, so the person felt F," you will be able to work out how much that activity should change your belief.

**What you already have:**

- From *Fires and Alarms*: fires set off alarms reliably, yet many alarms aren't fires.
- From *Headline vs. Experiment*: "Brain Scan Shows You Love Your Phone" claimed more than the experiment tested.
- From *Rewriting "Brain Center" Claims*: "region R is involved in F" is much weaker than "R is the center for F."

**When to use this procedure:** use it whenever a claim starts from brain activity and ends at a thought or feeling.

> [!question] Entry Prediction  
> The **insula** is a patch of cortex folded deep inside each side of the brain. Suppose it becomes active in 60% of moments when people feel love. You see someone's insula become active. Is the chance they are feeling love 60%, higher, lower, or impossible to say?

> [!check]- Answer & Why  
> **Impossible to say yet.** The 60% starts from love and asks about the insula. Your question starts from the insula and asks about love. To turn the "if" around, you also need to know how common love is (the base rate) and how often the insula is active *without* love.

### Conceptual Why + Worked Example

#### One beep, many causes

===TAPESTRY_VISUAL_PLACEHOLDER===

<!-- tapestry-visual:start id=ch02.it05.v1 -->
![A kitchen smoke alarm beeps while burnt toast, a smoking pan, shower steam and a small real fire each send vapour toward it.](Attachments/ch02_it05_v1.jpg)
*Four causes, one beep: the sound alone cannot tell you which happened.*
<!-- tapestry-visual:end id=ch02.it05.v1 -->

In the illustration, the **beep** stands for brain activity, **real fire** stands for the feeling in the headline, and **burnt toast, smoking pan and shower steam** stand for other mental events that activate the same region.

The analogy breaks in two places. A brain region was not built to detect one particular feeling, and its activity comes in degrees rather than as a simple beep or silence.

#### Two directions, three terms

| Term | Direction | Plain meaning |
| --- | --- | --- |
| **Forward inference** | feeling → region | We set up F (with a task and a control), then see whether R responds. |
| **Reverse inference** | region → feeling | We see R respond, then guess that F happened. |
| **Region selectivity** | how exclusive R is | How much more often R is active with F than without it. |

Forward inference is what the experiment is built to do. Reverse inference is a guess running the other way. It can be a useful guess, but its strength depends on selectivity and base rate.

#### The real case

In 2011, Martin Lindstrom argued in a New York Times op-ed that insula activity showed people love their iPhones. Russell Poldrack and 44 other neuroscientists objected. **[Verified]** They noted that the insula is active in as many as one third of all brain imaging studies, and that in studies of decision making it is more often associated with negative than positive emotions. [poldrack.github.io](https://poldrack.github.io/blog/posts/nyt-letter-to-editor-uncut-version/index.html)

So the insula has low selectivity for love. It is not a single-function "love module."

#### Worked count

**[Unverified: the numbers below are invented for counting practice.]** Picture 1,000 moments.

| Step | Count | Why this step |
| --- | --- | --- |
| 1. Apply the base rate | 100 involve love, 900 don't | This is your belief *before* seeing the scan. |
| 2. Count hits | 60% of 100 = **60** | Love moments with an active insula. |
| 3. Count false alarms | One third of 900 = **300** | Non-love moments with an active insula. |
| 4. Keep only active cases | 60 + 300 = **360** | You saw activity, so quiet moments drop out. |
| 5. Find love's share | 60 of 360 ≈ **17%** | This is your belief *after* seeing the scan. |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 340" role="img" font-family="sans-serif" font-size="14">  
<title>Counting tree for the insula example (svg_diagram)</title>  
<rect x="0" y="0" width="680" height="340" fill="#ffffff" />  
<g stroke="#666666" stroke-width="1.5">  
<line x1="340" y1="56" x2="180" y2="100" />  
<line x1="340" y1="56" x2="500" y2="100" />  
<line x1="180" y1="140" x2="100" y2="186" />  
<line x1="180" y1="140" x2="255" y2="186" />  
<line x1="500" y1="140" x2="425" y2="186" />  
<line x1="500" y1="140" x2="580" y2="186" />  
<line x1="100" y1="230" x2="250" y2="278" />  
<line x1="425" y1="230" x2="400" y2="278" />  
</g>  
<g fill="#ffffff" stroke="#444444" stroke-width="1.5">  
<rect x="260" y="16" width="160" height="40" rx="6" />  
<rect x="100" y="100" width="160" height="40" rx="6" />  
<rect x="420" y="100" width="160" height="40" rx="6" />  
<rect x="185" y="186" width="140" height="44" rx="6" />  
<rect x="510" y="186" width="140" height="44" rx="6" />  
</g>  
<g fill="#ffe9b3" stroke="#a86b00" stroke-width="2">  
<rect x="30" y="186" width="140" height="44" rx="6" />  
<rect x="355" y="186" width="140" height="44" rx="6" />  
<rect x="110" y="278" width="460" height="46" rx="6" />  
</g>  
<g fill="#111111" text-anchor="middle">  
<text x="340" y="41">1,000 moments</text>  
<text x="180" y="125">100 love</text>  
<text x="500" y="125">900 not love</text>  
<text x="100" y="213">60 active</text>  
<text x="255" y="213">40 quiet</text>  
<text x="425" y="213">300 active</text>  
<text x="580" y="213">600 quiet</text>  
<text x="340" y="306">360 active moments, only 60 are love: about 17%</text>  
</g>  
</svg>

In symbols:

$$
\text{belief after} = \frac{\text{hits}}{\text{hits} + \text{false alarms}} = \frac{60}{60+300} \approx 17\%
$$

Belief rose from 10% to 17%. The activity is a weak clue, and about 83% of active moments are not love.

#### What selectivity changes

Keep 100 love moments and 60 hits, and vary only the false alarms among the other 900.

| Active without love | False alarms | Belief after | Verdict |
| --- | --- | --- | --- |
| 60% (same as with love) | 540 | 60 of 600 = 10% | No shift at all |
| About 33% | 300 | 60 of 360 ≈ 17% | Small shift |
| 1% (highly selective) | 9 | 60 of 69 ≈ 87% | Large shift |

The region is "linked to love" in every row, with the same 60% hit rate. Only the false alarms differ.

### Faded Example

> [!question] Fill the gaps  
> **Headline:** "Shoppers' amygdalas lit up at price tags, so prices terrify us."
>
> The **amygdala** is a small cluster of neurons deep in each side of the brain. It responds during fear, and also to other things such as surprising or emotionally intense events, including pleasant ones.
>
> **[Unverified: invented practice numbers.]** Out of 1,000 moments, 50 involve fear. The amygdala is active in 80% of fear moments and 20% of other moments.
>
> 1. Direction of the headline's inference: ______
> 2. Hits: 80% of 50 = 40
> 3. Non-fear moments: ______
> 4. False alarms: ______
> 5. All active moments: ______
> 6. Belief in fear before and after: ______ → ______

> [!check]- Answer & Why
>
> 1. **Reverse inference** (region → feeling).
> 2. Hits are given: 40.
> 3. 1,000 − 50 = **950**.
> 4. 20% of 950 = **190**. These are the "burnt toast" cases.
> 5. 40 + 190 = **230**.
> 6. **5% → 40 of 230 ≈ 17%**.
>
> Fear is now more likely than before, but about 83% of active moments still aren't fear. "Fear can activate the amygdala" is a forward statement, so it does not mean "amygdala activity is fear."

### Boundary Conditions & Failure Modes

**The base rate depends on the situation.** If an experiment is designed so that half of all moments involve love, the same insula gives 300 hits and about 167 false alarms. Belief after is about 64%. That is a rise from 50%, and it still falls well short of proof.

**"One third of studies" is only a rough warning.** It counts studies, not moments in one person's life, and it includes studies that may involve love. It shows that the insula is busy across many tasks, but it is not the exact false-alarm rate to plug into a particular case.

**Missing false-alarm rate.** If nobody knows how often R is active without F, you cannot compute the shift. A study linking R to F supplies only part of the picture: the hits. It does not make later activity in R proof of F.

**Lesions answer a different question.** Damage that disrupts a feeling can suggest a region is *necessary* for it. The region could still take part in many other functions, so necessity does not give you selectivity.

**The measurement comes first.** fMRI does not record neurons firing directly. It records the delayed BOLD blood signal, which mainly reflects input and local processing. A shaky activation map, for example one built with circular voxel selection, weakens the claim before you start counting.

**Chemicals are not on the map.** Ordinary fMRI does not measure dopamine. Dopamine is also not a simple pleasure chemical: it is closely tied to wanting things and to learning what predicts reward.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> **[Unverified: invented practice numbers.]** Out of 1,000 moments, 200 involve disgust.
>
> - Region A is active in 75% of disgust moments and 25% of other moments.
> - Region B is active in 50% of disgust moments and 5% of other moments.
>
> If you see each region active, what is the chance of disgust? Which region is the better clue, and why?

> [!check]- Answer & Why  
> **Region A:** 150 hits and 200 false alarms, so 150 of 350 ≈ **43%**.
>
> **Region B:** 100 hits and 40 false alarms, so 100 of 140 ≈ **71%**.
>
> **B is the better clue**, even though it responds during fewer disgust moments. It is far more selective: it is active 10 times as often with disgust as without, compared with 3 times for A.

> [!question] Transfer: a new headline  
> "Social media likes light up the brain's reward center, proving each like is a burst of dopamine pleasure." The study used fMRI and compared viewing posts with many likes against posts with few. What can you accept, what can't you, and what number would you ask for?

> [!check]- Answer & Why  
> **Can accept (if the analysis is sound):** showing many likes, compared with few, changed the BOLD signal in that region. This is the forward direction, tested by the comparison.
>
> **Can't accept:**
>
> - **"So it was pleasure."** This is reverse inference. A "reward" region can also respond when people anticipate or learn about something that matters to them, so its activity does not single out pleasure.
> - **"A burst of dopamine."** fMRI of this kind did not measure dopamine, and dopamine does not equal pleasure.
>
> **Ask for:** how often this region is active when people feel *no* pleasure, together with how often pleasure occurs in this kind of situation.

### Retention Anchors

**Decision trigger:** when you see "lit up, so they felt...", say *reverse inference* and start counting.

**Procedure:**

1. Set the base rate.
2. Count hits.
3. Count false alarms.
4. Divide hits by all active cases.
5. Compare belief before and after.

**Invariant:** if a region is active equally often with and without F, seeing it active changes nothing.

**Error traps:**

| Trap | Correction |
| --- | --- |
| "F activates R, so R means F." | You flipped the "if." |
| "A study linked R to F." | Ask what else activates R. |
| "This region is the F center." | Regions usually take part in many functions. |
| "Reverse inference is always worthless." | It can shift belief, sometimes a lot, when the region is selective. |

## Converging Evidence: Timing Tools and Temporary Disruption

## Converging Evidence: Timing Tools and Temporary Disruption

### Advance Organizer

You can now spot several limits of **fMRI** (functional magnetic resonance imaging, the "brain lights up" scanner). Three refreshers set up this unit:

- **Slow and blurry:** fMRI tracks a blood-flow response that arrives seconds late, measured in small blocks of tissue called voxels.
- **Reverse inference:** an active region alone cannot tell you which mental state a person is in, because many states can activate it.
- **Necessary is not "located here":** if damage destroys an ability, the region was needed for it, but the ability need not live entirely there.

**The problem this unit solves:** a headline often claims something that fMRI cannot test well, such as *when* something happens or whether a region is *needed*. You will learn two more tools and a way to combine evidence from several.

> [!question] Entry Prediction  
> Brain scans show that when people blind from early life read Braille (raised dots read by touch), cortex at the back of the head becomes active. That cortex normally handles vision.
>
> Which new study would best test whether they **need** that area to read Braille?
>
> - **A.** Repeat the scan with a sharper scanner
> - **B.** Record fast electrical changes from the scalp while they read
> - **C.** Briefly disrupt that area while they read, and count errors
>
> Pick one and say why before opening the answer.

> [!check]- Answer & Why  
> **C.** "Need" is a claim about cause, so the best test changes the area and watches what happens to the behavior. A sharper scan (A) gives a better picture of *where* activity occurs. Scalp recordings (B) tell you more about *when*. Neither one takes the area's contribution away.

---

### Intuition to Formalism

#### Concrete 1: Is the activity doing any work?

The Braille case is real, and researchers attacked it from different directions.

1. **Imaging** found activity at the back of the head during Braille reading. This shows the area is *involved*. The activity could still be a side effect.
2. **Temporary disruption** came next. Researchers used **TMS (transcranial magnetic stimulation)**: a coil held against the head gives brief magnetic pulses ("transcranial" means "through the skull"). The pulses induce small electric currents in the cortex underneath and disturb its normal activity for a moment.
   - In early-blind readers, TMS over the back of the head caused reading errors and distorted what they felt.
   - In sighted people feeling raised letters, the same kind of stimulation did not hurt performance.
3. **A natural experiment** agreed. A woman blind from early life had strokes damaging this cortex on both sides, and she lost her ability to read Braille although she could still feel the dots.

Each source has a weakness. The scan cannot show need. TMS is brief and its effects can spread. The stroke is a single case with damage the researchers did not choose. Their weaknesses *differ*, yet they point the same way. That is **converging evidence**.

#### Concrete 2: When does it happen?

Suppose the claim is: *"Your brain treats faces differently from objects within a fifth of a second."*

fMRI is too slow to test this. **EEG (electroencephalography)** can. Small sensors on the scalp record tiny voltage changes, thousandths of a second by thousandths of a second. (A thousandth of a second is a *millisecond*.)

Show many face pictures and many object pictures, then average the repeated trials to reduce noise. The two averaged traces differ clearly at about 170 milliseconds, less than a fifth of a second.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 220" role="img" aria-label="Timeline comparing an EEG difference at 0.17 seconds with a blood response peaking near 5 seconds" width="100%">  
<title>Timing of EEG versus the fMRI blood response (svg_diagram)</title>  
<line x1="60" y1="170" x2="610" y2="170" stroke="currentColor" stroke-width="1.5" />  
<g stroke="currentColor" stroke-width="1.5">  
<line x1="60" y1="170" x2="60" y2="176" /><line x1="195" y1="170" x2="195" y2="176" /><line x1="330" y1="170" x2="330" y2="176" /><line x1="465" y1="170" x2="465" y2="176" /><line x1="600" y1="170" x2="600" y2="176" />  
</g>  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="60" y="192" text-anchor="middle">0</text><text x="195" y="192" text-anchor="middle">2</text><text x="330" y="192" text-anchor="middle">4</text><text x="465" y="192" text-anchor="middle">6</text><text x="600" y="192" text-anchor="middle">8</text>  
<text x="330" y="212" text-anchor="middle">Seconds after the picture appears</text>  
<text x="80" y="30">EEG: face and object traces differ (about 0.17 s)</text>  
<text x="398" y="70" text-anchor="middle">fMRI blood response peaks (about 5 s)</text>  
</g>  
<line x1="71.5" y1="38" x2="71.5" y2="170" stroke="`#d9480f`" stroke-width="3" />  
<path d="M60,160 C120,160 150,165 190,150 C270,120 330,85 398,85 C470,85 500,165 600,165" fill="none" stroke="`#1c7ed6`" stroke-width="3" />  
</svg>

*Schematic (svg_diagram): the orange line marks the fast electrical difference; the blue curve sketches the slow blood response.*

EEG's weakness is **location**. It tells you *when* much better than *where*.

#### Representation: four windows on one brain

| Method | What it picks up or changes | Best at | Main blind spot |
| --- | --- | --- | --- |
| fMRI | Blood-flow signal linked to neural activity | *Where* activity changes, including deep areas | Slow; does not directly measure spikes; activity alone does not show need |
| EEG | Voltage at the scalp from many neurons' summed activity | *When*, in milliseconds | Coarse location; deep sources are hard to pick out |
| TMS | Briefly disturbs cortex under a coil | *Is it needed* for this task, at this moment? | Mainly reaches outer cortex; effects can spread |
| Lesion (injury) study | Lasting damage | *Is it needed?*, including deep areas | Damage is not chosen or tidy; the brain can reorganize |

#### Abstract rule: test the weakest link

1. **Split** the claim into its links: *where*, *when*, *needed*, and *does it work in real life*.
2. **Find** the link with the least support.
3. **Pick** a method that can actually test that link.
4. **Compare.** If independent methods agree, raise confidence in what they share. If they clash, lower confidence and find out why.

```mermaid
flowchart TD
    C["Brain claim"] --> Q{"Which link is weakest?"}
    Q -->|"Where?"| F["fMRI: map activity changes"]
    Q -->|"When?"| E["EEG: track voltage over time"]
    Q -->|"Needed?"| T["TMS or lesions: disrupt and observe"]
    Q -->|"Does it work?"| B["Behavior trial: random assignment and control"]
    F --> J{"Do independent results agree?"}
    E --> J
    T --> J
    B --> J
    J -->|"Yes"| U["Raise confidence in the shared conclusion"]
    J -->|"No"| D["Lower confidence and investigate the clash"]
```

---

### First-Principles Mechanism & Misconceptions

#### Why EEG is fast but blurry

When many neighboring cortex neurons that are lined up the same way receive input together, their small electric currents add up. The resulting voltage reaches the scalp almost instantly, which gives EEG its fine timing. It mostly reflects this summed input, not individual spikes.

On the way out, the signal spreads through the tissue and skull. Different arrangements of sources inside the head can produce very similar patterns on the scalp. Adding more sensors helps, but does not fully remove this puzzle.

#### Why TMS can test cause

With a scan, you observe activity that the task produced. With TMS, the **experimenter chooses** when and where to interfere, and can randomly order real and comparison trials. This is the fair test you met earlier: change one thing and see what differs.

The comparison matters because TMS makes a click and can twitch scalp muscles, either of which could distract someone. Researchers therefore compare with **sham** stimulation (a fake version that mimics the experience) or with stimulation at another spot.

#### Boundary conditions

- **A TMS effect** supports "this area, or its connected partners, helps and is needed under these conditions." It does not show that the area is sufficient or does the job alone.
- **No TMS effect** does not prove the area is unneeded. The pulse may have missed or been too weak, or another route may have covered for it (redundancy).
- **TMS settings** can also raise activity, so "TMS" does not always mean "switch off."
- **Safety:** TMS carries a small risk of seizure, so trained people screen participants. It is not a home gadget.

#### Misconception 1: "One striking scan proves the region causes the behavior"

> [!question] Predict  
> A colorful scan shows an area strongly active whenever people solve puzzles. If you briefly disrupted that area, would puzzle solving have to get worse?

> [!check]- Answer & Why  
> **No.**
>
> - **Refute:** the scan shows that activity and puzzle solving occur together. The area might be reacting to effort, or to something else that comes with the task.
> - **Repair:** a scan supports *involved*. To support *needed*, look for evidence from disrupting or losing the area. How vivid the colors are adds nothing to the causal claim.

#### Misconception 2: "All brain tools see the same thing at different prices"

> [!question] Predict  
> fMRI shows an area active during a task. TMS over that area leaves performance unchanged. Must one of the studies be broken?

> [!check]- Answer & Why  
> **No.**
>
> - **Refute:** the two methods ask different questions. fMRI asks whether a blood signal changed. TMS asks whether disturbing the area changes behavior.
> - **Repair:** both results can be accurate. The activity may not be needed, another route may compensate, or the TMS may have been too weak or off target. Your confidence in "this area is needed" should go down until someone sorts this out.

---

### Contrasting Cases

#### Worked example (invented headline)

**Claim:** *"Your math spot solves sums in a fifth of a second."* The only evidence is an fMRI contrast: an area was more active during sums than during rest.

| Step | Reasoning | Why this step |
| --- | --- | --- |
| 1. Split | *Where:* this spot. *When:* a fifth of a second. *Needed:* "solves" suggests it does the work. | Each part needs its own evidence. |
| 2. Check the scan | It supports some link between the area and the task. Resting is a weak control, since sums also involve reading and effort. | A contrast is only as good as its control. |
| 3. Test *when* | Use EEG to compare sums with an equally hard non-math task. | The blood response is too slow for this claim. |
| 4. Test *needed* | Use TMS during sums and the comparison task, with sham trials. | This separates a math effect from general distraction. |
| 5. Update | Suppose TMS slows only the sums, but the EEG difference first appears at 0.4 seconds. | Confidence in "helps with sums" goes up. Confidence in "a fifth of a second" goes down sharply. |

Even the good TMS result does not show that this one spot solves sums by itself.

#### Faded example (invented data)

> [!question] Your turn  
> **Claim:** *"A patch near the top of your head keeps you from getting distracted."* The evidence is an fMRI scan showing more activity there when people ignore pop-up messages.
>
> - **Step 1 (done):** the weakest link is *needed*. The scan shows activity only.
> - **Step 2 (yours):** which method and which comparison would you use?
> - **Step 3 (yours):** the results are 18 errors per 100 trials with TMS on the patch, 9 with TMS on another spot, and 8 with sham. What do you conclude, and what can you not conclude?

> [!check]- Answer & Why  
> **Step 2:** TMS during the distraction task, compared with sham and with another spot. This changes the patch's activity while controlling for the click and the scalp sensation.
>
> **Step 3:** errors roughly doubled only when the patch was targeted (18 versus 8 or 9). If trials were randomly ordered and the gap holds up on repetition, confidence that the patch or its network helps people resist distraction should rise. You cannot conclude that it does this alone, that it is sufficient, or that boosting it would improve focus.

#### Different claims, different tools

| Claim to test | Good choice | Reason |
| --- | --- | --- |
| "The brain responds differently to your own name within half a second" | EEG | The weak link is timing. |
| "Cortex at the back of the head is needed about a tenth of a second after a letter flashes" | Timed single TMS pulses | It tests need and timing together. Classic experiments found that pulses around then impaired letter identification. |
| "The hippocampus is needed to form new event memories" | Lesion evidence, supported by fMRI | It lies deep, where standard TMS cannot directly target it and EEG struggles to isolate it. |
| **Non-example:** "Three fMRI studies with the same design all found activity, so the area is proven necessary" | Not converging evidence for *need* | Repeats make the activity finding more trustworthy, but all three share the same blind spot. |

---

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Why is EEG good at *when* but weak at *where*? Why can TMS support a causal claim that a scan cannot?

> [!check]- Answer & Why  
> Voltage from neurons' summed activity reaches the scalp almost instantly, so timing is fine. It spreads on the way, and different sources can give similar scalp patterns, so location is coarse. TMS lets the experimenter *change* activity and compare behavior against a control, while a scan only observes activity that goes along with the task.

> [!question] 2. Discrimination  
> Choose a method for each claim:
>
> - **(a)** "This outer-cortex area is needed for recognizing spoken words."
> - **(b)** "The brain registers a wrong note within a third of a second."
> - **(c)** "This deep structure becomes more active when people expect a prize."

> [!check]- Answer & Why
>
> - **(a)** TMS with a control, plus lesion evidence if available, because the claim is about need.
> - **(b)** EEG, because the claim is about fast timing.
> - **(c)** fMRI, because it can map activity changes in deep tissue. The result would not show that the structure is needed, or that activity there proves a person is expecting a prize.

> [!question] 3. Novel transfer  
> An ad says: *"Our scalp-sensor headband reads the dopamine pleasure surge in your memory center, proving our app makes you learn better."* Name the weak links and the study you would want most.

> [!check]- Answer & Why
>
> - **Wrong signal:** scalp sensors like EEG record voltage, not chemicals such as dopamine.
> - **Wrong shortcut:** dopamine is not a simple pleasure meter. It is a neurotransmitter with several roles, including in learning and motivation.
> - **Weak location:** scalp sensors struggle to isolate deep memory structures, and memory depends on connected areas, not a lone "center."
> - **Untested promise:** "learn better" is a claim about behavior.
>
> The most useful study randomly assigns people to the app or to an equally time-consuming comparison activity, then tests what they remember later. Sometimes the best test of a brain-flavored claim needs no brain tool.

> [!question] 4. Spiral link: fair tests and "located here"  
> A study applies TMS to one spot, sees people speak more slowly, and announces: *"Speech is located here."* There was no comparison condition. Find two problems.

> [!check]- Answer & Why
>
> 1. **Not a fair test:** the click, scalp twitch, discomfort or simple tiredness could have slowed speech. Sham or another-spot trials are needed, in random order.
> 2. **Needed is not "located here":** even with controls, the result would show only that the spot or its connected areas contribute to normal speaking speed. Speech depends on many interacting parts.

---

### Retention Anchors

**Primitives**

- **EEG:** scalp voltages; fine timing, coarse location.
- **TMS:** brief magnetic pulses that temporarily change cortex activity; a controlled test of need.
- **Converging evidence:** independent methods with *different* weaknesses supporting the same conclusion.

**Causal edges**

- Summed neural currents → near-instant scalp voltage → fine timing
- Signal spreading through the head → uncertain source → coarse location
- Controlled TMS → behavior changes compared with sham → evidence of need
- Independent agreement → more confidence in the shared part
- Clash → less confidence → check what each method really measured

**Refuted misconceptions**

- ✗ "One vivid scan proves cause." ✓ A scan shows activity that goes with a task.
- ✗ "All brain tools see the same thing." ✓ They measure or change different things and answer different questions.
- ✗ "fMRI reads neurons firing." ✓ It reads a slower blood signal.
- ✗ "A disruption finds the one module for a job." ✓ Effects can spread, and abilities depend on connected parts.

**One-line habit:** ask *"Which link is weakest, and which method could break it?"*

## Autopsy Lab: Rewrite the Broken Headline

## Autopsy Lab: Rewrite the Broken Headline

### Advance Organizer

**Goal:** take an fMRI headline you have never seen, rewrite it so it says only what the study could support, and name the limit that blocks the stronger version.

**Two refreshers:**

- **Many tests, small groups:** testing thousands of spots can produce false alarms unless corrected, and results from small groups can swing widely.
- **Converging evidence:** fMRI, timing tools such as EEG, and temporary disruption with TMS (brief magnetic pulses) answer different questions, so agreement between them is stronger than any one alone.

**When to use this procedure:** whenever a sentence goes from "scientists scanned some brains" to a claim about causes, feelings, abilities, or *you*.

You will learn two new ideas:

1. **Group average versus individual reading.** A difference between two groups' averages is a different result from being able to tell which group one person belongs to.
2. **Downgrading a claim to match its design.** You replace each too-strong word with the strongest word the study's setup has earned. The *design* is who was studied, what was compared, and what was measured.

All studies below are invented for practice.

> [!question] Entry Prediction  
> In a scan study, heavy phone users had an average activity score of 5.5 in one brain area. Light users averaged 4.0. Assume the difference is real.
>
> A new person is scanned and scores 5. Are they a heavy user, a light user, or can you not tell? Say why before opening the answer.

> [!check]- Answer & Why  
> **You cannot tell from the averages.** An average is one number that summarizes many different people. Some light users may score above 5, and some heavy users may score below it. You need to see how much the individual scores overlap.
>
> The tempting wrong step is "5 is closer to 5.5 than to 4.0, so heavy." That ignores the spread around each average.

### Conceptual Why + Worked Example

**Headline:** *"Brain Scans Can Now Tell If You're Addicted to Your Phone"*

**Study:** researchers used a questionnaire to find 10 heavy and 10 light phone users. Each person viewed pictures of phone notifications (task) and pictures of ordinary objects (control) during fMRI. The researchers looked at one area, "Region R," chosen before the study began.

The **activity score** is how much stronger the signal in Region R was for notifications than for objects, in made-up units.

#### Start with the people, not the average

| Group | Ten individual scores | Average |
| --- | --- | --- |
| Heavy users | 2, 3, 4, 5, 5, 6, 6, 7, 8, 9 | 55 ÷ 10 = **5.5** |
| Light users | 1, 2, 2, 3, 4, 4, 5, 6, 6, 7 | 40 ÷ 10 = **4.0** |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 260" role="img" aria-label="Dot plot showing that heavy and light users have different averages but widely overlapping individual scores" width="100%">  
<title>Group averages differ, individuals overlap (svg_diagram)</title>  
<g fill="currentColor" font-family="sans-serif" font-size="13">  
<text x="320" y="18" text-anchor="middle" font-weight="bold">Averages differ, people overlap (svg_diagram)</text>  
<text x="15" y="93">Heavy users</text>  
<text x="15" y="173">Light users</text>  
<text x="332" y="42" text-anchor="middle">cut-off: 5 or more = "heavy"</text>  
<text x="398" y="118">average 5.5</text>  
<text x="316" y="198">average 4.0</text>  
<text x="140" y="228" text-anchor="middle">1</text>  
<text x="195" y="228" text-anchor="middle">2</text>  
<text x="250" y="228" text-anchor="middle">3</text>  
<text x="305" y="228" text-anchor="middle">4</text>  
<text x="360" y="228" text-anchor="middle">5</text>  
<text x="415" y="228" text-anchor="middle">6</text>  
<text x="470" y="228" text-anchor="middle">7</text>  
<text x="525" y="228" text-anchor="middle">8</text>  
<text x="580" y="228" text-anchor="middle">9</text>  
<text x="360" y="250" text-anchor="middle">activity score (task minus control)</text>  
</g>  
<line x1="125" y1="210" x2="595" y2="210" stroke="currentColor" stroke-width="1" />  
<line x1="332.5" y1="50" x2="332.5" y2="210" stroke="currentColor" stroke-width="2" stroke-dasharray="6 5" />  
<g fill="`#3b82f6`">  
<circle cx="195" cy="95" r="8" /><circle cx="250" cy="95" r="8" /><circle cx="305" cy="95" r="8" /><circle cx="360" cy="95" r="8" /><circle cx="360" cy="77" r="8" /><circle cx="415" cy="95" r="8" /><circle cx="415" cy="77" r="8" /><circle cx="470" cy="95" r="8" /><circle cx="525" cy="95" r="8" /><circle cx="580" cy="95" r="8" />  
<path d="M387.5 106 L381 117 L394 117 Z" />  
</g>  
<g fill="`#f59e0b`">  
<circle cx="140" cy="175" r="8" /><circle cx="195" cy="175" r="8" /><circle cx="195" cy="157" r="8" /><circle cx="250" cy="175" r="8" /><circle cx="305" cy="175" r="8" /><circle cx="305" cy="157" r="8" /><circle cx="360" cy="175" r="8" /><circle cx="415" cy="175" r="8" /><circle cx="415" cy="157" r="8" /><circle cx="470" cy="175" r="8" />  
<path d="M305 186 L298.5 197 L311.5 197 Z" />  
</g>  
</svg>

Now try to "read" individuals using the best cut-off for these scores: call anyone scoring 5 or more a heavy user.

- Heavy users correctly flagged: **7 of 10**.
- Light users wrongly flagged (false alarms): **4 of 10**.
- Total correct: 7 + 6 = **13 of 20**, or 65%. Coin-flipping would average 50%.

Even 65% is generous, because the cut-off was picked *after* seeing these scores. This is the same trap as choosing voxels (the scan's small 3D blocks) and then testing them on the same data.

#### Then add the base rate

Suppose only 100 of every 1,000 people are heavy users, and the rule keeps the same hit and false-alarm rates.

| Among 1,000 people | Flagged "heavy" |
| --- | --- |
| 100 heavy users | 70 |
| 900 light users | 360 |
| **Total** | **430** |

Of those flagged, only 70 ÷ 430, about **16%**, are heavy users. "Most heavy users score 5 or more" does not mean "most people scoring 5 or more are heavy users." The direction of the "if" matters.

#### The five-step autopsy

```mermaid
flowchart TD
    A["Step 1: Circle the verb and the target"] --> B["Step 2: Write what the study actually did"]
    B --> C["Step 3a: Signal limit. What was measured?"]
    C --> D["Step 3b: Design limit. What was assigned or changed?"]
    D --> E["Step 3c: Person limit. Group or individual?"]
    E --> F["Step 3d: Trust check. Could the result be shaky?"]
    F --> G["Step 4: Use the strongest wording the design earns"]
    G --> H["Step 5: Name the blocker and the study needed"]
```

| Step | Applied to the phone headline | Why this step matters |
| --- | --- | --- |
| 1. Claim | "Tell" + "you" + "addicted" | It promises a verdict about one person. |
| 2. Study | Two self-sorted groups, one area, averages compared | This sets the ceiling on the claim. |
| 3a. Signal | BOLD: delayed changes in blood oxygen, tied to neural activity | It does not count spikes (more closely reflecting a region's input and local processing), and it does not measure craving. |
| 3b. Design | Nobody was assigned to heavy use | Phone use might change the response, the response might encourage use, or something else might drive both. |
| 3c. Person | Wide overlap; 4 false alarms in 10 | An average gap does not give a reliable individual reading. |
| 3d. Trust | Only 10 per group | The size of the gap could change a lot in a new sample. |

A stronger response in Region R also does not prove "craving." That would be **reverse inference**: guessing a mental state from activity that many states could produce. Region R is not a single-purpose addiction module. Brain areas work with connected areas, and one area can take part in many tasks.

**Step 4, the rewrite:**

> In one small study, people reporting heavy phone use showed, on average, a stronger blood-oxygen response in Region R to notification pictures than light users did.

**Step 5, the blocker:** the group average versus individual gap. To earn "can tell about you," researchers would need to fix the rule in advance, test it on many new people, report hits and false alarms at a realistic base rate, and show that one person's score stays stable on a repeat scan. That last test is a real hurdle: a 2020 analysis by Elliott and colleagues found that many common task-fMRI measures repeat poorly within individuals.

Notice what survived. **The rewrite is still a finding.** You rejected what the headline added, not the measured difference.

### Faded Example

**Headline:** *"Meditation Grows Your Focus Center, Scans Show"*

**Study:** 40 adults were randomly assigned to four weeks of either a meditation app or audiobooks, for equal daily time. Afterward, all were scanned during an attention task and a simpler control task. In an area chosen in advance, the meditation group had a stronger average task-minus-control response. No attention test scores were reported.

**Filled in for you:**

- **Step 1, claim:** "grows" + "your" + "focus center."
- **Step 2, study:** randomly assigned groups, scanned after four weeks.
- **Step 3a, signal:** a blood-oxygen response during a task. Brain size was not what got compared.

> [!question] Your turn
>
> 1. **Design limit:** may you use a cause word such as "raised"? About what exactly?
> 2. **Person limit:** what can you say about one meditator?
> 3. **Steps 4 and 5:** write the downgraded headline and list what blocks the original.

> [!check]- Answer & Why
>
> 1. **Yes, for the measured response.** Random assignment makes other differences between the groups unlikely to be systematic. So being assigned the app *instead of audiobooks* can be said to have raised the average response, subject to how trustworthy one study of this size is.
> 2. **Very little.** Only group averages were compared. We don't know that every meditator's response rose, and nobody was scanned beforehand.
> 3. **Rewrite:** "Four weeks of a meditation app, compared with audiobooks, led to a stronger average blood-oxygen response in one area during an attention task."
>
> **Blockers:**
>
> - "Grows": activity was measured, not growth.
> - "Focus": no improvement in performance was shown. A stronger response is not automatically better; it could, for example, reflect more effort.
> - "Your": a group result does not establish an individual one.
> - "Center": one responding area is not shown to be the sole source of focus.
>
> **Why keep the cause word?** Downgrading means lowering a claim *as far as the design requires*, and no further.

### Boundary Conditions & Failure Modes

#### Failure 1: treating "overclaimed" as "fake"

These are separate judgments:

| Judgment | What it means | What would lead you there |
| --- | --- | --- |
| Wording too strong | The headline says more than the study tested | "Tells if you're addicted" from group averages |
| Result shaky | The measured difference may not repeat | Small groups, uncorrected tests, circular voxel picking |
| Result contradicted | Better evidence points the other way | A larger, well-designed repeat does not find it |

A headline can be badly worded while the study behind it is solid.

#### Failure 2: concluding that fMRI can never say anything about one person

Some individual uses exist. Surgeons may use fMRI, alongside other checks, to help locate language-related areas in a particular patient before an operation. Some research systems can also guess what a person is viewing after extensive training on that same person's scans. These uses rest on designs built and tested for individuals. A group average alone does not provide that.

#### Failure 3: missing a hidden measurement claim

"Scans show a dopamine surge of pure pleasure" has two problems. Ordinary fMRI does not measure dopamine, a neurotransmitter. And dopamine is not simply a "pleasure chemical": it also plays roles in wanting, learning from rewards, and movement.

#### Failure 4: having only the headline

If you can't find out who was compared or what was measured, don't invent a design. Write "A brain study reportedly found a link" and say the details needed to judge it are missing.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> **Headline:** *"Brain Scans Pinpoint Why Your Child Can't Do Math"*
>
> **Study:** 20 children who struggle with math and 20 who don't, grouped by school tests, did arithmetic (task) and number reading (control) during fMRI. The struggling group had a weaker average response in Region P. A cut-off chosen from these scans flagged 15 of the 20 struggling children and 6 of the 20 others.
>
> 1. Rewrite the headline and name the limits that block the original.
> 2. Imagine 1,000 children, 100 of whom struggle. If the flag rates stayed the same, what share of flagged children would struggle?
> 3. Does your rewrite mean the study's finding is false?

> [!check]- Answer & Why  
> **1. Rewrite:** "In one study, children who struggle with math showed, on average, a weaker blood-oxygen response in Region P during arithmetic than other children."
>
> - **"Why":** children were not assigned to groups. The weaker response could contribute to the difficulty, result from less practice, or share another cause with it.
> - **"Your child":** the groups overlap, so an average difference is not a diagnosis.
> - **"Pinpoint":** one area's response does not show it is the only area involved.
> - **"Can't":** struggling on a school test does not show an inability to learn math.
>
> **2.** Struggling children flagged: 75% of 100 = 75. Others flagged: 30% of 900 = 270. Share: 75 ÷ (75 + 270) = 75 ÷ 345, about **22%**. Most flagged children would not be struggling. Performance in new children could be even worse, since the cut-off was chosen from the study's own scans.
>
> **3. No.** The group difference may well be real. The headline's cause and individual claims go beyond it. Whether the difference repeats is a separate question.

> [!question] Transfer: a different tool  
> **Headline:** *"Magnets Prove This Spot Is the Brain's Attention Center and Could Cure Distraction"*
>
> **Study:** 24 volunteers received TMS over spot F on one day and over a comparison spot on another, in random order. After each, they searched for a target among distracting shapes. They were slower, on average, after TMS to spot F.
>
> Rewrite it. Which strong word can you keep, and what still blocks the rest?

> [!check]- Answer & Why  
> **Rewrite:** "Briefly disrupting spot F slowed people's target search, on average, compared with disrupting another spot."
>
> **Keep the cause word "slowed."** The researchers changed brain activity and randomized the order. This supports spot F's pathway contributing to full speed on this task, which is more than an fMRI activation map alone can show.
>
> **Still blocked:**
>
> - **"The attention center":** one disrupted spot does not show it is sufficient or the only part needed. The pulses can also affect connected areas.
> - **"Cure":** disruption causing slowing does not show that boosting the spot would help. No treatment or people with attention difficulties were tested.
> - **Individuals:** an average slowing does not mean everyone slowed equally, or at all.
>
> If your rewrite said only "spot F is linked to attention," you downgraded too far.

### Retention Anchors

**Decision triggers**

| When the headline says... | Ask... |
| --- | --- |
| "You," "detects," "diagnoses" | Was individual reading tested on new people? What were the false alarms? |
| "Causes," "makes," "why" | Was anything randomly assigned or directly disrupted? |
| "Feels," "craves," "loves" | Is this reverse inference? |
| "Center," "the area for" | What shows this area is necessary or sufficient? What about connected areas? |
| "Neurons fire," "chemical surge" | Did the tool measure that at all? |

**Invariants**

- fMRI's BOLD signal tracks blood-oxygen changes related to neural activity. It is not a direct count of spikes.
- A difference in group averages does not by itself identify any individual.
- The design sets the ceiling on the claim.
- A good rewrite says what *was* found, then names what blocks the stronger claim.

**Common error traps**

- "The headline overreaches, so the study is junk."
- "The difference is real, so the scan can read me."
- "All brain studies are only correlations." Random assignment and TMS can support cause claims.
- "Just add *may* to the headline." A vague hedge does not say what was measured or which limit applies.

**One-line routine:** circle the promise, state what was done, then shrink the promise until it fits.

## Chapter 2 Synthesis: Headline Autopsy: What fMRI Can and Cannot Tell You

An fMRI headline sits at the end of a long chain, and each link limits what it can honestly say.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Design: task and control"] --> B["Neural work: input, local processing, output"]
    B --> C["Blood-flow response: delayed and slow"]
    C --> D["BOLD signal in voxels: pooled and blurry"]
    D --> E["Average, then subtract task minus control"]
    E --> F["Test thousands of voxels: correct for false alarms"]
    F --> G["Activation map: differences that pass a cutoff"]
    G --> H["Interpretation"]
    H --> I["Headline"]
    H -.->|"risk: reverse inference"| J["Claim about a feeling or thought"]
    K["Small group or circular voxel picking"] -.->|"unstable or inflated results"| G
    L["EEG: finer timing"] --> M["Converging evidence"]
    N["TMS: test of need"] --> M
    G --> M
    M --> H
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first to ask... | Use the second to ask... | Failure if you mix them up |
| --- | --- | --- | --- |
| **BOLD** vs **neural firing** | Did blood oxygen balance change? | Did neurons send spikes? | Calling a blood signal "neurons firing" |
| **Temporal** vs **spatial resolution** | How close in *time* can two events be told apart? | How close in *space*? | Thinking a sharp-looking picture shows split-second order |
| **Forward** vs **reverse inference** | Given this task, what activity appears? | Given this activity, what was the mental state? | Reading "love activates R" as "R means love" |
| **Multiple-testing correction** vs **independent data** | Could trying many voxels have produced false alarms? | Was the effect measured on data not used to pick the voxels? | Fixing one problem and assuming both are fixed |
| **Group difference** vs **individual detection** | Do the averages differ? | Can one new person be classified accurately? | Saying a scan can "read you" |
| **fMRI** vs **EEG** | Roughly *where* does the signal differ? | *When* does the electrical activity change? | Asking either tool for precision it lacks |
| **fMRI** vs **TMS** | What activity goes with the task? | Does disrupting this area change behavior? | Treating activity as proof of need |

### Interleaved Practice Set

> [!question] 1. The vanishing hotspot  
> A study finds higher signal in area R during social media scrolling than during rest. A second study compares scrolling with reading news and finds no difference in R. A headline based on the first study says, "Social media sends R's neurons into overdrive." What went wrong?

> [!check]- Answer & Why
>
> - **The control matters.** Rest differs from scrolling in many ways, including reading, looking, and moving a thumb. The second result gives no evidence that R's response is special to social media.
> - **No detected difference is not proof of no difference.** The second study may have missed a small effect.
> - **"Neurons in overdrive" was not measured.** BOLD is a blood-based proxy. It can reflect input and local processing, including braking activity.
>
> **Better:** "Signal in R was higher during scrolling than during rest."

> [!question] 2. The impressive number  
> Researchers test 40,000 voxels with a false-alarm chance of 0.001 each and no correction. They find 35 colored voxels, pick the best ones, and report a correlation of 0.85 with "phone craving" in the same 16 people. How much should you trust this?

> [!check]- Answer & Why  
> Very little, for now.
>
> - **Many tries:** if there were no real effects, you would expect about 40,000 × 0.001 = **40** false alarms. Finding 35 does not stand out from that.
> - **Who picked the winners:** the same data chose the voxels and measured the link, which tends to inflate it.
> - **How many people:** 16 is a small group, so correlations can swing widely.
>
> This does not show the link is false. The study has not established it. A corrected analysis and a test in new, larger samples would help.

> [!question] 3. The love detector  
> Imagine 100 scans. People feel love in 20 of them. The insula is active in 16 of those 20, and also in 40 of the other 80. The insula lights up in a new scan from the same setting. What is the chance the person felt love?

> [!check]- Answer & Why
>
> - Active cases: 16 + 40 = **56**
> - Active cases with love: **16**
> - 16 ÷ 56 ≈ **29%**
>
> Belief rises from 20% to about 29%. The activity is a weak clue, and "no love" is still more likely (about 71%). The insula responds in many situations, so it is not selective enough here. These numbers are invented for practice.

> [!question] 4. Who went first?  
> In an fMRI study, the BOLD signal rises slightly earlier in area A than in area B. The headline says, "A tells B what to do." What two problems do you see, and what further studies would help?

> [!check]- Answer & Why
>
> - **Timing:** blood responses are slow, and their lag can differ between areas. BOLD order may not match neural order.
> - **Cause:** even a true "A before B" order would not show that A drives B. A third area could influence both.
>
> **Further evidence:** EEG or a related fast method could help with timing, although locating the source from the scalp is hard. TMS to A, compared with sham, could test whether disrupting A changes B's activity or the behavior. This works only if TMS can suitably reach A, and effects may spread through connected areas.

### Novel Transfer Challenge

> [!question] The leadership scanner  
> A company sells brain scans to find "natural leaders." It scanned 18 managers and 18 non-managers while they viewed faces versus a blank screen. It picked the voxels that best separated the two groups, then reported that in those same 36 people the scan flagged 90% of managers and wrongly flagged 20% of non-managers.
>
> A client expects that 10% of 1,000 applicants have leadership potential. The ad says, "Our scan reveals the leadership center, so you can hire with confidence."
>
> 1. Even if the 90% and 20% figures held up, what share of flagged applicants would have potential?
> 2. Name at least three other reasons the ad overreaches.
> 3. What would be a stronger test?

> [!check]- Answer & Why  
> **1. The base-rate count**
>
> - 100 applicants have potential, and 90% are flagged: **90**
> - 900 do not, and 20% are flagged: **180**
> - 90 ÷ 270 ≈ **33%**
>
> About two of every three flagged applicants would *not* have the potential. This also assumes that "being a manager" matches "having leadership potential," which has not been shown.
>
> **2. Other problems**
>
> - **Circular testing:** the voxels were picked and scored on the same people, so 90% and 20% are likely too optimistic.
> - **Small groups:** the results may change a lot in new people.
> - **Weak design for the claim:** faces versus blank screen changes many things and does not isolate leadership.
> - **Cause is unknown:** managing could change brain responses, or another difference such as age could explain the gap.
> - **"Leadership center":** a group difference does not show that an area is necessary or sufficient for leading.
>
> **3. A stronger test**  
> Fix the voxels and scoring rule in advance. Then apply them to a large, new group of applicants, and follow up on leadership performance judged by people who do not know the scan results. Check whether the scan adds anything beyond cheaper methods, such as work samples. Note that hiring only flagged people would hide how the others would have performed.
>
> **Honest rewrite:** "In a small study, brain responses to faces differed between managers and non-managers. Whether this can predict leadership in new people is untested."

**Final check for any brain headline:** *What was compared, what was measured, who was tested, and how far does the claim jump beyond that?*


# Memory While You Sleep: Consolidation Experiments

## Does Sleep Shield Memories or Strengthen Them?

## Does Sleep Shield Memories or Strengthen Them?

### Advance Organizer

You have seen that forming a new memory and keeping an old one are different jobs. This chapter asks what happens to a memory **between learning it and needing it**, especially when that gap includes sleep.

The problem is practical. A headline says "Sleep locks in what you learned." The experiment behind it may show only that people forgot less after sleeping. Your job is to tell those two claims apart and to design a comparison that could separate them.

> [!question] Entry Prediction  
> One group learns word pairs at 9 p.m., sleeps, and is tested at 9 a.m. Another learns the same pairs at 9 a.m., has a normal day, and is tested at 9 p.m. The sleep group remembers more.
>
> What has been shown? **(a)** Sleep strengthens memories. **(b)** Daytime activity damages memories. **(c)** This result cannot tell (a) from (b).
>
> Commit to one answer and give a reason.

> [!check]- Answer & Why  
> **(c).** The sleeping group differs in at least two ways: its brain was asleep, *and* it met far less new material. Either could produce the result. The groups also learned and were tested at different times of day, which is a third possible cause.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: Maya's night and Sam's day

Maya studies 20 word pairs such as *lamp–river* at night and goes to bed. Sam studies the same pairs in the morning, then attends classes, reads messages and chats with friends. Twelve hours later, each sees *lamp* and must produce *river*.

Suppose Maya recalls 16 pairs and Sam recalls 12. (These numbers are invented for illustration.)

The classic version of this finding comes from Jenkins and Dallenbach in 1924. Two students learned lists of nonsense syllables and recalled more after intervals of sleep than after equal intervals awake. With only two participants it was a small study, but the general pattern has been found many times since.

| What differs | Maya (sleep) | Sam (awake) |
| --- | --- | --- |
| New material arriving | Very little | A lot |
| Brain state | Asleep | Awake |
| Time of day at learning | Night | Morning |
| Time of day at test | Morning | Night |

A fair test changes one thing. This one changes several.

#### Representational: two routes to the same score

**Memory consolidation** is the process, unfolding after learning, by which a new memory becomes harder to disrupt. The word names *what happens to the memory*. It does not by itself say that sleep is required.

There are two accounts of why sleep might help:

- The **interference account** says sleep helps because little new material arrives to get in the way of the fresh memory. Sleep works as a **shield**.
- The **active-consolidation account** says the sleeping brain does something to the memory that makes it sturdier. Sleep works as a **worker**.

```mermaid
flowchart LR
    S["Sleep after learning"] -->|"interference account"| F["Fewer new inputs"]
    F --> D["Less disruption of the fresh memory"]
    S -->|"active account"| P["Sleeping brain processes the memory"]
    P --> T["Memory becomes sturdier"]
    D --> R["More recalled at test"]
    T --> R
```

Both routes end at the same box. A higher recall score alone cannot tell you which route produced it. Both routes could also operate at once.

#### Abstract: the invariant rule

> **To separate two accounts, hold equal what one says matters, change what the other says matters, and check that they predict different results.**

If both accounts predict the same outcome, running the study will not choose between them, however many people you test.

### First-Principles Mechanism & Misconceptions

#### Why a memory can still change after learning

Your starting model is that memories depend on adjustable connections between neurons. Changing those connections and keeping the change involves biological processes that take time. While they are under way, other brain activity, including more learning, can disrupt the result.

#### Misconception 1: "A memory is finished the moment you learn it"

**Predict.** You learn list A. Then you learn list B, either immediately or some hours later. You are tested on list A after the same total delay. If list A were finished at once, would the timing of B matter?

**Refute.** A finished memory should not care much *when* B arrives. Yet Müller and Pilzecker, who introduced the term *consolidation* in 1900, found that new material presented soon after learning hurt later recall more than material presented after a longer pause.

A natural experiment points the same way. After a head injury or damage involving the hippocampus, people often lose more of the memories formed shortly before the damage than of much older ones. This pattern varies between patients, and researchers debate how well it holds for detailed event memories.

**Repair.** Learning *starts* a memory. How well it lasts also depends on what happens afterward.

#### Misconception 2: "Less forgetting after sleep proves sleep strengthens memories"

**Predict.** Maya recalled 16 of 20 and Sam 12 of 20. How many pairs did sleep add to Maya's memory?

**Refute.** The scores do not show that sleep added any. If both knew all 20 after studying, Maya *lost* 4 and Sam lost 8. "Lost less" fits a shield as well as it fits a worker.

Reduced input can help without any sleep. In several studies, a few minutes of quiet wakeful rest after learning improved later recall compared with doing another task.

**Repair.** Say "people forgot less when the interval included sleep." To say *why*, you need a better comparison.

#### Worked Example: building a better comparison

**Step 1. Ask what the simplest shield predicts.** If only the *total amount* of new input matters, then two people with the same hours awake and asleep should forget about equally.

**Step 2. Hold that total equal.** Test everyone 24 hours after learning, with 16 hours awake and 8 asleep.

**Step 3. Change one planned feature.** One group sleeps soon after learning. The other sleeps many hours later.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 730 230" role="img" aria-label="Two 24-hour timelines with equal sleep and waking, differing in when sleep occurs" font-family="sans-serif">  
<title>Same 24-hour delay, different sleep timing (svg_diagram)</title>  
<rect x="0" y="0" width="730" height="230" fill="`#ffffff`" />  
<text x="10" y="22" font-size="15" font-weight="bold" fill="`#111827`">Same delay, different sleep timing (svg_diagram)</text>  
<text x="110" y="50" font-size="13" fill="`#111827`">Learn 9 p.m.</text>  
<text x="710" y="50" font-size="13" text-anchor="end" fill="`#111827`">Test 9 p.m.</text>  
<text x="10" y="82" font-size="14" fill="`#111827`">Sleep soon</text>  
<rect x="110" y="58" width="50" height="38" fill="`#fde68a`" stroke="`#374151`" />  
<rect x="160" y="58" width="200" height="38" fill="`#a5b4fc`" stroke="`#374151`" />  
<rect x="360" y="58" width="350" height="38" fill="`#fde68a`" stroke="`#374151`" />  
<text x="135" y="82" font-size="12" text-anchor="middle" fill="`#111827`">2 h</text>  
<text x="260" y="82" font-size="13" text-anchor="middle" fill="`#111827`">asleep 8 h</text>  
<text x="535" y="82" font-size="13" text-anchor="middle" fill="`#111827`">awake 14 h</text>  
<text x="110" y="130" font-size="13" fill="`#111827`">Learn 9 a.m.</text>  
<text x="710" y="130" font-size="13" text-anchor="end" fill="`#111827`">Test 9 a.m.</text>  
<text x="10" y="162" font-size="14" fill="`#111827`">Sleep late</text>  
<rect x="110" y="138" width="350" height="38" fill="`#fde68a`" stroke="`#374151`" />  
<rect x="460" y="138" width="200" height="38" fill="`#a5b4fc`" stroke="`#374151`" />  
<rect x="660" y="138" width="50" height="38" fill="`#fde68a`" stroke="`#374151`" />  
<text x="285" y="162" font-size="13" text-anchor="middle" fill="`#111827`">awake 14 h</text>  
<text x="560" y="162" font-size="13" text-anchor="middle" fill="`#111827`">asleep 8 h</text>  
<text x="685" y="162" font-size="12" text-anchor="middle" fill="`#111827`">2 h</text>  
<text x="365" y="210" font-size="13" text-anchor="middle" fill="`#111827`">Both: 16 h awake and 8 h asleep. Clock times at learning and test also differ.</text>  
</svg>

**Step 4. Block other causes.** Assign people to groups at random, so that habitual night owls do not all end up in one. Clock time still differs, so check recall immediately after learning and separately check whether people recall differently at 9 a.m. and 9 p.m.

**Step 5. Write the predictions before seeing results.**

| Account | Predicted result |
| --- | --- |
| Shield: only total new input matters | About equal |
| Shield: fresh memories are most easily disrupted | Sleep soon wins |
| Active consolidation (if sooner sleep helps more) | Sleep soon wins |

**Step 6. Claim only what the result allows.** If "sleep soon" wins, the simplest shield is in trouble. A smarter shield that protects memories while they are most fragile survives. This design narrows the possibilities without proving that sleep actively works on the memory.

#### Faded Example: add a later challenge

Now randomly assign people to four groups. After 12 hours of sleep or waking, half of each condition learns a competing list (*lamp–candle*) before recalling the original *lamp–river* pairs. Here are invented results out of 40 pairs.

| Interval | No competing list | Competing list first |
| --- | --- | --- |
| Sleep | 32 (80%) | 26 (65%) |
| Awake | 28 (70%) | 14 (35%) |

> [!question] Complete the reasoning
>
> 1. How large is the sleep advantage in each column?
> 2. What does the change suggest?
> 3. What does it still leave open?

> [!check]- Answer & Why
>
> 1. It is 4 pairs (32 − 28) without the competing list and 12 pairs (26 − 14) with it.
> 2. Both intervals faced the **same later challenge**, yet the memories held up differently. The memories seem to have left the interval in different conditions, with the sleep group's being sturdier. Ellenbogen and colleagues reported this kind of pattern in 2006.
> 3. It does not show *why* they are sturdier. Active processing could do it, and so could being left undisturbed while fresh. With a 12-hour design, time of day also needs checking.

#### Boundary conditions

- Results can differ with the material, the timing and the test. A finding about word pairs does not automatically apply to a skill such as playing a tune.
- Sam still recalled many pairs. These results do not show that sleep is *necessary* for keeping any memory.
- Evidence for one account is not automatically evidence against the other, because both processes can contribute.

### Contrasting Cases

| Comparison | What it holds equal or controls | What it can tell you | Main gap |
| --- | --- | --- | --- |
| Sleep vs. ordinary waking day | Length of delay | Whether forgetting differs | Input, brain state and clock time are mixed |
| Nap vs. quiet rest in a dim room, same clock time | Delay, clock time, much of the outside input | Whether sleep adds something beyond a quiet setting | Resting people may daydream or silently rehearse |
| Sleep soon vs. sleep late, 24-hour test | Delay and total sleep | Whether *when* sleep occurs matters | Early protection could explain a benefit |
| **Non-example:** survey finds good sleepers report better memory | Nothing by design | That two things go together | No assignment, no memory test; stress or health could affect both |

The survey is a non-example because nobody changed anyone's sleep. Surveying more people makes the association more precise but does not make it a fair test.

### Exit Check (Unassisted Production)

Answer from memory before opening each explanation.

> [!question] 1. Mechanism recall  
> Explain the two accounts, and why an ordinary sleep-versus-waking comparison cannot separate them.

> [!check]- Answer & Why  
> Interference: sleep reduces new input that would disrupt a fresh memory. Active consolidation: the sleeping brain does something that makes the memory sturdier. Both predict better recall after sleep, and the ordinary comparison changes input and brain state together.

> [!question] 2. Discrimination  
> People who sit quietly awake for 10 minutes after hearing a story recall more than people who do a picture puzzle. Which idea does this support, and what does it not show?

> [!check]- Answer & Why  
> It supports the idea that reducing demanding new activity can help a fresh memory, even without sleep (assuming people were randomly assigned and stayed awake). It does not show that *all* of sleep's benefit comes from this. A cause that works in one setting need not be the only cause in another.

> [!question] 3. Novel transfer: an advertisement  
> "Our nap pod strengthens memory! Students who chose to nap after a lecture recalled 75%. Students who stayed awake on their phones recalled 60%." Name two problems and design a better test.

> [!check]- Answer & Why  
> Students **chose** their group, so they may have differed beforehand. Napping also removed the flood of phone input. A better test gives everyone the same lecture, checks initial recall, then randomly assigns them to a pod nap or quiet rest without phones for the same period. Test at the same time, and record who actually slept. To test the *pod* itself, compare it with napping somewhere else. A nap benefit would not show that the pod was needed.

> [!question] 4. Novel transfer: a brain-scan headline  
> "Memory center lights up during sleep, proving sleep is saving your memories." The study scanned sleeping volunteers and gave no memory test. Judge the claim.

> [!check]- Answer & Why  
> The claim goes far beyond the design. fMRI measures a blood-oxygen signal related to neural activity, not firing directly. The hippocampus contributes to memory but is not a single-purpose memory box, so activity there does not reveal what process is happening (reverse inference). With no memory test, nothing links the signal to anything being kept. A fair downgrade: "a blood-flow signal was observed in the hippocampus during sleep."

> [!question] 5. Spiral link: damage and fair tests  
> Some people with severe amnesia have recalled much more of a story after resting quietly in a dim room than after a delay filled with tasks. What does this say about "they cannot store anything new"? What comparison makes the claim trustworthy?

> [!check]- Answer & Why  
> For those people, the blanket claim is too strong: some new information could survive when little else competed with it. This fits an interference effect, and it does not require sleep if they stayed awake. The trustworthy comparison tests the same people under both delays, with equal delay length, matched stories and varied order. Not every person with amnesia shows the benefit. It also recalls that holding something briefly and keeping it later can come apart.

### Retention Anchors

**Primitives**

- **Memory consolidation:** a new memory becomes harder to disrupt over time.
- **Interference account:** sleep as shield.
- **Active-consolidation account:** sleep as worker.

**Causal edges**

- Sleep → less new input → less disruption (a proposed route).
- Sleep → active processing → sturdier memory (another proposed route).
- Either route → more recalled, so recall alone does not identify the route.

**Refuted misconceptions**

- "Learned means finished." What happens after learning can change what lasts.
- "Forgot less after sleep means sleep strengthened it." Less input is a live explanation.

**Question to ask of any claim:** *What was held equal, and would the two accounts have predicted different results?*

## The Sleeping Brain Replays the Maze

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

## Cued in the Night: Targeted Memory Reactivation

## Cued in the Night: Targeted Memory Reactivation

### Advance Organizer

**Where you are:** Chapter 3, *Memory While You Sleep*. You have asked whether sleep only *shields* memories or also *strengthens* them. In the last unit, sleeping rats' neurons fired again in maze-like order (**neural replay**).

**The problem now:** watching replay happen does not show that it *does* anything. A stronger test is to **nudge** it during sleep and check whether memory changes. That test also tells you what to make of "learn while you sleep" products.

> [!question] Entry Prediction  
> People learn where pairs of picture cards sit on a grid, then sleep. Which setups will improve morning memory compared with a matching night that has no scent during sleep?
>
> - **A:** Rose scent while studying, then again in deep slow-wave sleep.
> - **B:** No scent while studying, then rose scent in deep sleep.
> - **C:** Rose scent while studying, then again in REM sleep.
>
> Commit to an answer and give one reason.

> [!check]- Answer & Why  
> **Only A** showed a benefit. In B, the scent has no link to the cards, so it has nothing to call up. In C, the link exists, but the cue arrives in a sleep stage where it did not help this memory. The benefit depended on both **what the cue was paired with** and **when it returned**.

### Concrete-to-Abstract Model

#### Step 1: The concrete case

In 2007, Björn Rasch and colleagues had volunteers play a memory card game while smelling roses. Later, the sleeping volunteers got the same odor again, with electrical recordings confirming which sleep stage they were in. [wcas.northwestern.edu](https://faculty.wcas.northwestern.edu/paller/ScientificAmerican2018.pdf)

<!-- tapestry-visual:start id=ch03.it03.v1 -->
![Two rows compare two nights. In both, a volunteer studies a card grid beside rose scent. During deep sleep, one row delivers rose scent again and the other delivers odorless air.](Attachments/ch03_it03_v1.jpg)
*Both nights start with rose-scented study. Only the deep-sleep delivery differs.*
<!-- tapestry-visual:end id=ch03.it03.v1 -->

In the illustration, compare the two rows. **Study with rose scent** is the same in both. Only the sleep delivery changes: **rose again** versus **odorless air**. Each person did both nights, in a balanced order (some rose first, some odorless first).

This is the fair test from Chapter 0: change one thing, hold the rest steady.

Result: people kept 97.2 percent of the card pairs they had learned after the scent night, against about 86 percent without the scent during sleep. [iol](https://www.iol.co.za/lifestyle/family/parenting/stop-and-smell-the-roses-for-a-better-memory-622809)

#### Step 2: Name the method

**Targeted memory reactivation (TMR)** means:

1. Pair a **cue** (a smell or sound) with something being learned while awake.
2. Replay that cue quietly during sleep.
3. Test whether the linked memory survives better.

"Targeted" means the experimenter tries to choose *which* memory gets reactivated.

#### Step 3: The controls that make it convincing

A **cue-specificity control** asks: *does the benefit require the link between this cue and this material?* Without it, perhaps rose scent simply improves sleep, and any memory would benefit.

| Scent at study? | Scent returns during | Benefit? | What this tells us |
| --- | --- | --- | --- |
| Yes | Deep slow-wave sleep | **Yes** | The main effect |
| **No** | Deep slow-wave sleep | No | Rose scent alone is not enough |
| Yes | **REM sleep** | No | Timing matters |
| Yes | Wakefulness | No | Smelling it again is not enough |

#### Step 4: The structure

```mermaid
flowchart LR
    A["Awake: card locations learned"] --> C["Link: rose scent and cards"]
    B["Awake: rose scent present"] --> C
    C --> E["Reactivation of the linked memory"]
    D["Deep sleep: rose scent returns"] --> E
    E --> F["Better recall next morning"]
```

[Inference] The middle step, reactivation of *these particular card memories*, is the best explanation, but the human experiment did not record it directly. Animal work supports the idea: playing task-linked sounds to sleeping rats shifted which experiences their neurons replayed.

**What about the brain scan?** In a further test, MRI showed the hippocampus activating when the odor was delivered in slow-wave sleep. This was functional MRI, which measures a **blood-flow response**, not spikes. It shows the hippocampus was *involved* in responding to the cue. It does not show card-by-card replay, or that the hippocampus did the job alone. [iol](https://www.iol.co.za/lifestyle/family/parenting/stop-and-smell-the-roses-for-a-better-memory-622809)

**Link to "shield or strengthen?"** People slept on both nights, so both had sleep's shelter from new input. The extra gain on the scent night is hard to explain by shielding alone. It supports **active consolidation**, without ruling out that shielding also helps.

> [!important] Invariant  
> **Learned awake → linked to a cue → cue returns in suitable sleep → that memory is better kept.**

#### Strengthening old versus learning new

**Strengthening old** means improving access to something already learned. **Learning new** means acquiring information you did not have before.

A rose smell is the same for every card. It carries no map of where anything is. The map had to be learned **before** sleep.

### Worked → Faded Practice + Misconception Repair

#### Worked example

**Headline:** "Smelling roses while you sleep boosts your brainpower."

| Step | Question | Finding | Why ask it? |
| --- | --- | --- | --- |
| 1 | What was measured? | Recall of card locations | "Brainpower" is far broader than the test |
| 2 | Was it learned awake first? | Yes | Separates strengthening from new learning |
| 3 | Was the cue linked to it? | Yes, scent during study | Without the link, the benefit did not appear |
| 4 | When was the cue given? | Deep slow-wave sleep | REM delivery did not help |
| 5 | What was compared? | Same person, scent versus odorless night | Isolates the effect of the sleep cue |

**Repaired claim:** "Re-presenting a study-linked scent during deep sleep improved next-day memory for card locations in a lab experiment."

**How far to trust it:** the original groups were small, so the exact size could easily differ in a repeat. A 2020 pooled analysis of roughly 90 cueing experiments found a real but **modest** average benefit in non-REM sleep, and no reliable benefit in REM or wakefulness. Non-REM includes lighter stages as well as deep sleep.

#### Faded example: you finish it

In a 2009 study by Rudoy and colleagues, people learned the screen locations of 50 objects, each with its own fitting sound (a cat with a meow). During deep sleep, **half** of the sounds were played. Afterward, locations of the cued objects were remembered better than those of the uncued ones.

> [!question] Complete the analysis
>
> 1. What serves as the comparison?
> 2. Why is this a sharp test of cue specificity?
> 3. Did the sounds teach the locations?

> [!check]- Answer & Why
>
> 1. **The 25 uncued objects**, in the same person on the same night.
> 2. Both sets shared one brain and one night of sleep. A general "sounds improve sleep" effect should help both sets, so an advantage for cued objects points to the **cue-memory link**.
> 3. **No.** A meow contains no screen position. The locations were learned awake, and the sound helped keep that earlier learning.

#### Misconception repair: "Play lessons all night and learn a new language"

**Why it sounds reasonable:** sleep helps memory, and sounds played during sleep can affect memory. It seems to follow that any audio lesson will sink in.

**Where it breaks:** the successful cueing studies above started with **waking study**. Vocabulary research fits this pattern: replaying foreign words *already studied* during non-REM sleep improved later memory for their meanings (Schreiner and Rasch, 2015).

**The honest nuance:** it is too strong to say a sleeping brain can learn *nothing* new. In one nap study, made-up words paired with real German words were played during slow-wave sleep, and the pairings later guided forced choices on an implicit memory test. That means they nudged guesses on a test that did not require consciously remembering the lesson. This is far from understanding or speaking a language, and playing audio all night was not what was tested. Loud or poorly timed audio could also disturb the sleep you are trying to use. [boris-portal.unibe.ch](https://boris-portal.unibe.ch/entities/publication/7deec59b-c78b-4c20-99ce-197cd581e594)

**Replacement rule:** study awake first. Cueing may then give some of that material a modest boost.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A friend says, "The rose study proves rose scent is good for memory." Explain why this is wrong, naming the condition that shows it.

> [!check]- Answer & Why  
> When rose scent was **absent during study** but delivered in deep sleep, there was no benefit. So the smell by itself did not improve card memory. The effect depended on a link formed while awake, followed by the linked cue returning during suitable sleep.

> [!question] 2. Judge a new claim  
> An app says: "Our users played Spanish lessons overnight and scored higher on a Spanish quiz than non-users. Learn while you sleep!" The users chose whether to use the app.
>
> 1. Does this show that sleep audio taught them Spanish?
> 2. Design a better test of whether cueing **studied** words helps.
> 3. Predict the result for words never studied.

> [!check]- Answer & Why
>
> 1. **No.** Users chose the app, so they may be more motivated or study more by day. That is a **confound**. We also don't know their starting Spanish or whether the audio played during sleep at all.
> 2. Have everyone study the same word list while awake. Randomly pick half the words to replay softly during recorded non-REM sleep, choosing a different random half for each person. Compare cued with uncued words the next morning. This holds the person and the night constant.
> 3. [Inference] Expect **no meaningful gain in recalling their meanings** from playing the Spanish word alone, because it does not supply the meaning. Playing word and translation together is a different test of new learning, and small implicit traces in a lab would not show that someone had learned Spanish.

### Retention Anchors

**Core primitives**

- **Targeted memory reactivation:** a cue linked during waking learning is presented again during sleep.
- **Cue-specificity control:** checks that the benefit depends on the cue's link to the material.
- **Strengthening old versus learning new:** keeping studied material better is different from acquiring unstudied material.

**Causal edges**

- Waking study plus cue → a cue-memory link.
- Linked cue in suitable sleep → reactivation [Inference in the human rose study] → better later recall.

**Boundary conditions**

- No link at study: the rose cue did not help.
- REM or waking delivery: no benefit in the rose experiment.
- Modest boost to studied material is **not** overnight mastery of new material.
- A hippocampal fMRI response is a blood-flow signal, not a recording of replay.

**One-line test:** *What was learned awake, what was the cue linked to, when did it return, and what was it compared with?*

## Fast Notebook, Slow Library: Two Learners Working Together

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

## Before and After: Sleep Loss and Rival Accounts

## Before and After: Sleep Loss and Rival Accounts

### Advance Organizer

You have seen evidence that sleep after learning can help keep a memory, and that the hippocampus (a fast "notebook") works with the cortex (a slow "library").

This unit solves two problems that headlines often blur:

1. **Timing.** Was sleep lost *before* learning or *after* it? These test different things.
2. **Explanation.** When sleep helps, are connections being boosted, trimmed, or both?

> [!question] Entry Prediction  
> Ana stays up all night, **then** studies a set of pictures. Ben sleeps normally, then studies the same set. Both get two normal nights before a surprise test.
>
> 1. Will Ana's catch-up sleep close the gap?
> 2. Suppose Ana had studied first and stayed up *afterward*. On average, would you expect more damage or less?
>
> Commit to both answers before opening.

> [!check]- Answer & Why
>
> 1. **On average, no.** In an experiment like this, the sleep-deprived group still remembered less after recovery sleep. Later sleep cannot easily add what was poorly taken in.
> 2. **Less, on average.** Pooled studies find that a missed night after learning hurts too, but less than a missed night before. "On average" matters: this does not predict every person or every kind of memory.

### Intuition to Formalism

#### Concrete: two ways to lose a lecture

Think of writing in a notebook. A bad night **before** class may mean your pen barely marks the page. A bad night **after** class means the notes were written, but may not be properly reviewed and filed.

**Encoding** means taking something in and forming a new memory in the first place. **Impaired encoding after sleep loss** means that a sleep-deprived brain forms that first memory less well. **Consolidation**, which you already know, is what happens to the memory afterward.

#### Representation: where the sleep loss falls

```mermaid
flowchart LR
    A["Sleep BEFORE study"] -->|"affects readiness to take in"| B["Study: memory is formed"]
    B --> C["Sleep AFTER study"]
    C -->|"affects what is kept"| D["Later test"]
```

| Sleep is lost... | Question being tested | Alternative explanation to watch | Helpful design step |
| --- | --- | --- | --- |
| Before study | Can a new memory be formed well? | The person is still tired at the test | Allow recovery sleep before testing |
| After study | Is an existing memory kept well? | The person is tired at the test, or met more distracting material while awake | Allow recovery sleep; control what happens while awake |

#### Abstract rule

> **First place the sleep change on the timeline. Before learning supports claims about encoding. After learning supports claims about consolidation.**

### First-Principles Mechanism & Misconceptions

#### Before learning: a real experiment

In one study, one group stayed awake about 36 hours before studying pictures, while another slept normally. The test came two days later, after both groups had two nights of normal sleep. The deprived group's recognition score showed a 19% deficit. Brain scans also showed weaker hippocampal activity while the memories were being formed. [bps +2](https://www.bps.org.uk/research-digest/students-its-time-ditch-pre-exam-all-nighter)

Read this carefully:

- The scan used fMRI, which tracks a blood-flow signal. It does not directly count neurons firing.
- The result shows the hippocampus is *involved* in the difference. It does not make it a stand-alone memory module.
- `[Inference]` Lapses of attention could also contribute. Recovery sleep removes much of the tiredness at *test*, not at *study*.
- The study was small, with 28 young adults. [CBS News](https://www.cbsnews.com/news/sleep-deprivation-may-impair-memory-12-02-2007/)

Wider evidence helps. A **meta-analysis** pools many studies. One used a standard score for the size of a gap, where 0 means no gap. Missing a night before learning scored about 0.62. Missing a night after learning scored about 0.28. The two numbers come from different sets of studies, so treat the comparison as a broad pattern. [nlm.nih.gov](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8893218/)[nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC8893218/)

#### After learning: the synaptic downscaling account

A **synapse** is a connection between neurons, and its strength can change. If learning while awake mostly strengthens synapses, and nothing ever turns them down, they would grow costly to run and approach their limits.

The **synaptic downscaling account** proposes that sleep weakens the majority of synapses in a selective way. This would restore room to learn and make important traces stand out. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC6612535)

Some animal evidence fits:

- In mouse cortex, the contact area of synapses was about 18% smaller after sleep than after wake. Some large synapses were spared. Size is a stand-in for strength, not strength itself. [nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov/28154076/)
- In another mouse study, blocking sharp-wave ripples during sleep-like states prevented the usual net weakening and impaired new learning. [biomed.reviewer.ly](https://biomed.reviewer.ly/app/publication/87a0a5a0-a958-4475-86f7-bb4a71427500)

So ripples, which you met as carriers of replay, may also take part in trimming.

#### Worked example: standing out without growing

This is a toy model with made-up numbers. A and B store today's lesson. C, D and E store trivia. Assume a connection below 18 has no noticeable effect.

| Rule overnight | A | B | C | D | E | Total |
| --- | --- | --- | --- | --- | --- | --- |
| Before sleep | 100 | 80 | 30 | 20 | 10 | 240 |
| Boost A and B by 20% | 120 | 96 | 30 | 20 | 10 | 276 |
| Cut everything by 20% | 80 | 64 | 24 | 16 | 8 | 192 |
| Spare A and B; cut others by 20% | 100 | 80 | 24 | 16 | 8 | 228 |

1. **Boosting** makes the lesson stronger, but the total load rises.
2. **Cutting everything equally** lowers the load. A is still $100/30 = 80/24$, about 3.3 times C. The ratio has not improved, although D and E now fall below the floor.
3. **Selective cutting** lowers the load, and A rises from 3.3 to about 4.2 times C ($100/24$). The lesson stands out more, **although A did not grow**.

> [!question] Faded Example: finish the calculation  
> P stores a memory and has strength 90. Q has 40 and R has 20. Sleep spares P and cuts Q and R by 25%. Find the new total and the P-to-Q ratio. Did the memory have to get stronger to stand out?

> [!check]- Answer & Why  
> Q becomes $40 \times 0.75 = 30$, and R becomes $20 \times 0.75 = 15$. The total falls from 150 to $90 + 30 + 15 = 135$. P-to-Q rises from $90/40 = 2.25$ to $90/30 = 3$.
>
> **No.** P stayed at 90. It stands out because a competitor shrank.

#### Misconception 1: "Sleep helps memory only by making connections stronger"

> [!question] Predict  
> Someone recalls a word list better after sleeping. Must the relevant synapses have grown stronger?

> [!check]- Answer & Why  
> **Refute:** No. Better recall is a behavior result. It does not show which way any synapse changed. The toy model shows that trimming competitors can also help a trace stand out.
>
> **Repair:** Sleep may protect or boost some connections while weakening many others. The downscaling evidence does not rule out selective strengthening.

#### Misconception 2: "Catch-up sleep fully restores whatever a sleepless night cost"

> [!question] Predict  
> After short or missed sleep, does sleeping in return *every* ability to normal?

> [!check]- Answer & Why  
> **Refute:** Not reliably. In the picture study above, the memory gap remained after two recovery nights. In a study of a week of shortened sleep, three nights with 8 hours in bed did not bring attention-speed performance fully back in the most restricted group.  
> [nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov/12603781/)  
> **Boundary:** Recovery sleep does help. Another study reported that one 8-hour night restored the alertness and performance measures it tested.  
> [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC3369235)  
> **Repair:** Ask *what* recovered, after *how much* sleep loss, and *when* the loss happened. "Fully restores whatever was lost" is too broad.

### Contrasting Cases

#### Two experiments and one look-alike

|  | Case A | Case B | Non-example |
| --- | --- | --- | --- |
| **Finding** | Randomly assigned students miss sleep, study, recover, then test | Students study, are randomly assigned to sleep or stay awake, recover, then test | Students who report more sleep get better grades |
| **Timing** | Before learning | After learning | Unclear |
| **Supports** | A claim about encoding | A claim about consolidation | An association only |
| **Does not show** | Which synapses changed | Whether boosting or trimming caused the benefit | That sleep caused the grades |

#### Weighing rival explanations

**Weighing rival explanations** means asking what each account predicts, then finding a result on which they differ. Do not just pick the most exciting story.

| Account | What it readily explains | Useful test or limit |
| --- | --- | --- |
| Shielding from interference | Less new material arrives, so less disrupts the memory | Compare sleep with quiet wakefulness |
| Active consolidation | Replay helps particular memories | Cue some memories during sleep and not others |
| Synaptic downscaling | Broad trimming restores room and reduces clutter | Measure synapses and later new learning |

These accounts can operate together.

```mermaid
flowchart TD
    S["Sleep"] --> I["Less new input"]
    S --> R["Replay of recent memories"]
    S --> T["Broad synaptic trimming"]
    I --> K["Old trace less disrupted"]
    R -->|"proposed: protect or boost selected links"| M["Memory easier to recover"]
    T -->|"proposed: reduce competing strength"| M
    T -->|"proposed: restore room"| N["Readier for new learning"]
    K --> M
```

#### Worked audit

**Claim:** "Words cued during sleep were remembered better, so sleep strengthens synapses."

| Step | Reasoning | Why this step matters |
| --- | --- | --- |
| 1. Place timing | Cues came after learning | This concerns consolidation |
| 2. Check what was measured | Recall of words | No synapse was measured |
| 3. Test the accounts | An advantage for cued words points to selective processing | General shielding alone would not explain why cued words differ |
| 4. Keep rivals alive | Cued links could be boosted, or spared while others are trimmed | Both could produce the same recall result |

**Judgment:** With suitable controls, the study supports *selective memory processing during sleep*. It does not establish that synapses grew stronger.

### Exit Check

Answer without looking back.

> [!question] 1. Mechanism recall  
> How could broad weakening of synapses help a memory? What extra condition makes it stand out more?

> [!check]- Answer & Why  
> It can reduce load, restore room, and remove some weak effects. To raise the memory's strength *relative to competitors*, the trimming can spare it or cut it proportionally less. Cutting every connection by the same percentage leaves their ratios unchanged.

> [!question] 2. Discrimination  
> Kai learns new vocabulary at 7 p.m., stays awake all night, sleeps normally the next two nights, then takes a test. Is this mainly a test of encoding or consolidation? Why include the recovery nights?

> [!check]- Answer & Why  
> **Consolidation**, because the sleep loss followed learning. Recovery nights reduce tiredness as an explanation for a poor test score. To judge cause, you still need a comparison group that learned the same way and slept that first night, ideally with random assignment.

> [!question] 3. Novel transfer  
> Headline: "Scans prove an all-nighter fills your memory center, so nothing new can get in." The study found a weaker fMRI signal in the hippocampus during study, and poorer later recall. What is supported, and what goes too far?

> [!check]- Answer & Why  
> **Supported:** Sleep loss before study can be linked to weaker encoding and a changed hippocampal blood-flow signal. A causal claim needs a controlled sleep manipulation.
>
> **Too far:** "Full" implies a storage capacity that was not measured. "Nothing new" is contradicted if participants remembered anything new. fMRI did not directly measure firing or synaptic strength, and one region's signal does not mean it works alone.

> [!question] 4. Spiral link: connections and shielding  
> A friend says, "Downscaling is just an inhibitory input, and it is the same as shielding a memory." Correct both parts.

> [!check]- Answer & Why  
> **Inhibitory input** is a signal that makes a neuron less likely to fire. **Downscaling** is a proposed change in connection strength. They are not the same thing.
>
> **Shielding** means less incoming material disrupts a memory. It does not require broad synaptic trimming. Both could happen during sleep.

### Retention Anchors

**Primitives**

- **Encoding:** forming the new memory.
- **Consolidation:** what happens to it afterward.
- **Downscaling:** a proposed broad but selective weakening of synapses during sleep.

**Causal links**

- Sleep loss **before** study → poorer encoding, on average.
- Sleep loss **after** study → poorer retention, on average.
- Selective trimming → less competition and possibly more room to learn.

**Refuted shortcuts**

- Better memory after sleep does not prove stronger synapses.
- Catch-up sleep can help, but does not guarantee full restoration.
- One explanation fitting a result does not eliminate its rivals.

**Audit question:** *When was sleep changed, what was measured, and which accounts predict that result?*

Sources:

- [Newbury et al. 2021, sleep deprivation and memory meta-analyses](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8893218/)
- [Yoo et al. 2007, memory formation without sleep](https://pubmed.ncbi.nlm.nih.gov/17293859/)
- [de Vivo et al. 2017, synapses across wake and sleep](https://pubmed.ncbi.nlm.nih.gov/28154076/)
- [Norimoto et al. 2018, hippocampal ripples and synapses](https://biomed.reviewer.ly/app/publication/87a0a5a0-a958-4475-86f7-bb4a71427500)
- [Tononi and Cirelli, sleep and synaptic down-selection](https://pmc.ncbi.nlm.nih.gov/articles/PMC6612535)
- [Belenky et al. 2003, sleep restriction and recovery](https://pubmed.ncbi.nlm.nih.gov/12603781/)
- [One-night recovery study](https://pmc.ncbi.nlm.nih.gov/articles/PMC3369235)

## Audit a Sleep-Boosting Gadget

## Audit a Sleep-Boosting Gadget

### Advance Organizer

**Goal:** Take a sleep product you have never seen and judge two things separately: *could* it work, and does it work *as much as promised*?

**Use this procedure when** an ad, headline or app says that something done during sleep will improve memory, learning or focus.

**What you already have:**

- **Cued reactivation (ch03.it03):** Sounds linked to learning, then replayed quietly in deep sleep, can favor the cued memories.
- **Sleep loss and rival accounts (ch03.it05):** A memory difference after sleep can have more than one explanation, so always ask what was compared with what.

**Two new tools:**

- **Promised versus demonstrated effect size.** An *effect size* is how big a difference is. Compare the size the seller promises with the size a fair test found, in the same units.
- **Plausible-but-unproven verdict.** The idea fits what we know about the sleeping brain, but the claimed benefit has not been shown.

> [!question] Entry Prediction  
> A made-up headband, *LullaLoop*, says: **"Gentle sounds timed to your deep-sleep brain waves. Double your memory! Based on real neuroscience."**
>
> A real lab experiment did find that timed sounds helped overnight memory for word pairs. Suppose people recalled 69 pairs in the morning after a quiet night. How many would you expect after a night with sounds? Write down a number, and say whether the ad is justified.

> [!check]- Answer & Why  
> In the best-known early experiment, the answer was about **78**, not 138. The tempting shortcut is "the science is real, so the benefit is real." That skips a step: evidence that something has *an* effect says nothing yet about *how big* the effect is, or whether *this headband* produces it.

### Why the Audit Works

An ad usually packs several claims into one sentence. Behind "double your memory" is a chain:

sound plays → you stay asleep → it lands at the right moment → deep-sleep activity changes → more is remembered → *twice* as much is remembered

Each early link can be true while the last one is false. So you check the links in order.

| Check | Ask | Warning sign |
| --- | --- | --- |
| **1. Route** | Does the mechanism fit sleep physiology (right sleep stage, right timing, right kind of memory)? | "Learn a new subject from zero while you sleep" |
| **2. Test** | Was *this product* tested against a fair comparison? | Only other people's lab studies are cited |
| **3. Size** | How does the promised size compare with the measured size? | "Double," "3×," or no number at all |
| **4. Scope** | Who was tested, on what memory, how long after, and did it repeat? | A few young adults, one night, one task |

```mermaid
flowchart TD
    A["Claim: this product boosts memory"] --> B{"1. Route fits sleep physiology?"}
    B -- No --> V1["Implausible on current knowledge"]
    B -- Yes --> C{"2. This product fairly tested?"}
    C -- No --> V2["Plausible but unproven"]
    C -- Yes --> D{"3. Measured size near the promise?"}
    D -- No --> V3["Promise overstated: report the measured size"]
    D -- Yes --> E{"4. Repeated, in people and tasks like yours?"}
    E -- No --> V4["Supported only narrowly"]
    E -- Yes --> V5["Supported"]
```

Even if a product stops at check 2, still run check 3 on the study it cites. That tells you the most the ad could reasonably be borrowing.

### Worked Example: LullaLoop, "Double Your Memory"

#### Check 1: Route

Deep slow-wave sleep is a time when memory consolidation and neural replay occur. The cited method uses EEG to detect each slow brain wave and plays a brief click during its rising, active part.

In a 2013 experiment, clicks that were out of step with the slow waves did nothing for memory. [eurekalert](https://www.eurekalert.org/news-releases/488308)

**Why this matters:** That comparison shows timing is important, which is harder to explain away than "sound versus silence." **The route passes.**

#### Check 2: Test

The ad cites the *principle*, not a trial of LullaLoop. A headband must pick up slow waves with its own sensors, in a bedroom, and play sounds without waking you.

**Why this matters:** If any of those steps fails, the chain breaks, even though the lab result stays true. **For this product: unproven.**

#### Check 3: Size

Here are the numbers behind the cited experiment. The team ran 11 adults through one night with sounds and one night without. Before bed, volunteers worked on a list of 120 word pairs and could recall about 56. They were shown the correct answers during that test, so scores could rise by morning. They rose by about 22 pairs after sounds and 13 after quiet. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC3679648)[wcas.northwestern.edu](https://faculty.wcas.northwestern.edu/paller/Neuron2013Preview.pdf)

Assuming both nights started near 56:

- Quiet night: $56 + 13 = 69$ pairs
- Sound night: $56 + 22 = 78$ pairs
- Extra memory: $(78 - 69) \div 69 \approx 13\%$
- "Double your memory" would need: $2 \times 69 = 138$ pairs, from a list of only 120

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 250" role="img" font-family="sans-serif" font-size="14">  
<title>Promised versus demonstrated recall (svg_diagram)</title>  
<desc>Quiet night about 69 word pairs, sound night about 78, doubling would need 138, but the list has only 120.</desc>  
<rect x="0" y="0" width="680" height="250" fill="`#ffffff`" />  
<text x="20" y="24" fill="`#111111`" font-weight="bold">Morning recall in word pairs (svg_diagram)</text>  
<text x="180" y="72" text-anchor="end" fill="`#111111`">Quiet night</text>  
<rect x="190" y="54" width="207" height="28" fill="`#8a8f98`" />  
<text x="405" y="73" fill="`#111111`">≈69</text>  
<text x="180" y="122" text-anchor="end" fill="`#111111`">Timed sounds</text>  
<rect x="190" y="104" width="234" height="28" fill="`#2f6fb0`" />  
<text x="432" y="123" fill="`#111111`">≈78 (demonstrated)</text>  
<text x="180" y="172" text-anchor="end" fill="`#111111`">"Double" needs</text>  
<rect x="190" y="154" width="414" height="28" fill="none" stroke="`#c0392b`" stroke-width="2" stroke-dasharray="6 4" />  
<text x="612" y="173" fill="`#c0392b`">≈138</text>  
<line x1="550" y1="42" x2="550" y2="200" stroke="`#111111`" stroke-width="2" />  
<text x="550" y="220" text-anchor="middle" fill="`#111111`">120 = the whole list</text>  
<line x1="190" y1="42" x2="190" y2="200" stroke="`#111111`" />  
<text x="190" y="220" text-anchor="middle" fill="`#111111`">0</text>  
</svg>

**Why this matters:** The overnight *gain* did nearly double (22 versus 13). Total *memory* did not. Always ask, "Double of what?"

#### Check 4: Scope

The experiment had 11 adults, one kind of material and a next-morning test. Recall noise and lucky hits (ch00.it07): small studies can land high by chance.

Later evidence is mixed:

- A 2023 pooled analysis (a study that combines many studies) covered word-pair experiments and found that reported benefits shrank year after year. [Inference] Early luck is one possible reason, but the analysis did not establish the cause. [nlm.nih.gov](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12713896/)
- Another pooled analysis saw a benefit for declarative memory (facts and events) in young adults, but nothing reliable in people over 35. [pubmed](https://www.pubmed.gov/34850995/)
- One experiment strengthened the slow waves yet found no gain in overnight memory. [eprints.whiterose.ac.uk](https://eprints.whiterose.ac.uk/id/eprint/175514/1/Harrington_et_al._Manuscript_R1_CLEAN.docx)

#### Verdict and rewrite (ch02.it07)

**Route plausible. Product unproven. "Double" unsupported.**

> *Broken:* "Headband doubles your memory."
>
> *Repaired:* "Timed sounds helped word-pair memory modestly in some lab studies of young adults; results are mixed, and this headband has not been shown to work."

### Faded Example: The Cue App

*The product and its trial are invented for practice.*

**Claim:** "Our app replays your study sounds during deep sleep. Remember **50% more** Spanish vocabulary!"

**The company's trial:** 200 people learned 40 words, each paired with a sound. They were randomly assigned to hear those sounds in deep sleep or to sleep in silence. In the morning, the silence group averaged 20 words and the app group 22. A second trial found about the same.

**Check 1: Route (done for you).** This is targeted memory reactivation. It can plausibly strengthen words *already studied*. It gives no reason to expect learning of words never studied. **Passes, for studied words.**

**Check 2: Test (half done).** The product itself was tested, with random assignment. That is a real strength.

> [!question] Fill in the rest  
> **A.** What can the silence comparison *not* tell you?  
> **B.** Check 3: How many words would the promise require? What percentage gain was measured?  
> **C.** Check 4 and verdict: Write one honest headline.

> [!check]- Answer & Why  
> **A.** It cannot show that the *matching* cues did the work. Any sound during sleep differs from silence. You need a cue-specificity control, such as unrelated sounds, or cueing only half the words and comparing them with the other half.
>
> **B.** The promise needs $20 \times 1.5 = 30$ words. The trial found 22, which is $(22-20) \div 20 = 10\%$ more. That is one fifth of the promised gain.
>
> **C.** "In two trials, a sleep-cue app added about 2 words out of 40 the next morning; it did not deliver 50%, and whether the specific cues caused the gain is untested." The small size fits wider research: a pooled analysis of 91 experiments found that cueing in non-dreaming sleep helps, with a small to moderate effect overall. Longer-term benefit was not measured here. [psychology.hku.hk](https://www.psychology.hku.hk/scnlab/files/publications/2020/Hu%20et%20al.,%202020,%20Psychological%20Bulletin.pdf)[pubmed](https://www.pubmed.gov/32027149/)

### Boundary Conditions & Failure Modes

| Where the audit can go wrong | What to do |
| --- | --- |
| **No number in the promise** ("supercharge your brain") | Ask what would be counted. With nothing to count, there is no size to verify. |
| **Brain waves offered as proof** | Bigger slow waves are not more remembered words. That is a claim-measurement gap. |
| **Gain ratio sold as memory ratio** | Rebuild the totals, as in check 3. |
| **Sounds disturb sleep** | Check for harm as well as benefit. Poor sleep can impair next-day learning. |
| **"Unproven" read as "false"** | Unproven means the evidence has not settled it. A fair product trial could change the verdict. |
| **"Implausible" read as "impossible"** | It means the claim conflicts with current knowledge. Strong new evidence could revise that. |
| **Medical claims** ("protects against dementia") | A next-morning word test in healthy young adults cannot support this. It needs long trials in the relevant people. |

### Exit Check (Unassisted Problem & Transfer)

*Both cases are invented.*

> [!question] Problem 1: NapCap  
> "Timed sounds during your nap. **Boost recall 40%!**"
>
> The company tested NapCap on 12 students. Each had one nap with sounds and one without. It measured 15 outcomes (word recall, faces, finger tapping, mood and others). Only word recall favored the sounds: 33 versus 30 out of 50.
>
> Run all four checks and give a verdict.

> [!check]- Answer & Why  
> **Route:** Plausible, *if* the nap actually reaches deep slow-wave sleep and the sounds are timed correctly. Ask for the sleep recordings.
>
> **Test:** The product was tested, but on only 12 people, and with 15 outcomes. If each outcome has a 5% false-alarm chance and they are independent, the chance of at least one lucky hit is $1 - 0.95^{15} \approx 54\%$.
>
> **Size:** The promise needs $30 \times 1.4 = 42$ words. The trial found 33, a 10% gain.
>
> **Scope:** Students, one nap, no repeat.
>
> **Verdict:** Plausible but unproven, and "40%" is unsupported. Even the 10% could easily be noise, so don't treat it as the product's true size.

> [!question] Problem 2 (transfer): The Rain Pillow  
> "Brain scans prove our rain-sound pillow fires up your memory center. **Top your exams!**"
>
> Evidence: 20 awake people lay in an fMRI scanner. The signal in the hippocampus was higher during rain sounds than during silence. The pillow plays rain all night, with no timing.
>
> What does this support?

> [!check]- Answer & Why  
> **Very little of the ad.**
>
> - **Wrong state:** The people were awake, so this says nothing direct about consolidation in sleep.
> - **Indirect measure:** fMRI tracks blood-flow changes, not spikes. The signal can reflect input and local processing as much as output firing.
> - **Reverse inference:** Hippocampus activity does not show that memory is being improved. The hippocampus also works with the cortex, not as a stand-alone "memory button."
> - **Missing outcome:** No memory test and no exam score was measured.
> - **Different method:** Nonstop rain is neither timed stimulation nor cueing of studied material, so those studies cannot be borrowed.
>
> **Verdict:** Rain might help some people sleep by covering disruptive noise. That route is **plausible but unproven** here. The evidence offered does not support better memory or grades.

### Retention Anchors

**Run in order: Route → Test → Size → Scope → Verdict.**

| When you see... | Think... |
| --- | --- |
| "Based on neuroscience" | Was *this product* tested? |
| "Doubles" or "3×" | Of what? Rebuild the totals. |
| A brain-wave or scan picture | Was memory itself measured? |
| One small, exciting study | Did it repeat, and did the size hold? |
| A sleep-learning promise | Strengthening studied material, or learning new material? |

**The rule that holds throughout:** a real mechanism, a real benefit and the *promised* benefit are three different things, and each needs its own evidence.

## Chapter 3 Synthesis: Memory While You Sleep: Consolidation Experiments

The chapter's central lesson is that **better recall after sleep is a result, not an explanation**. Each experiment tries to narrow down what produced it.

### Cross-Unit Mental Model Map

Solid arrows show links that experiments changed and measured, within their limits. Dotted arrows show proposed or inferred links.

```mermaid
flowchart TD
    A["Sleep before study"] --> B["Encoding: forming the memory"]
    B --> C["New record: fast hippocampal learning"]
    C --> D["Sleep after study"]

    D -.-> E["Less new input, so less disruption"]
    D -.-> F["Hippocampal ripples and replay"]
    Q["Cue linked during waking study"] --> R["Same cue during suitable sleep"]
    R -.-> F

    F -.-> G["Cortex adjusts in small steps, with old and new mixed"]
    E -.-> H["Later recall"]
    F -.-> H
    G -.-> H
    R --> H

    I["Ripples disrupted in rats"] --> J["Maze learning suffers"]
    I --> F

    D -.-> K["Downscaling: selective weakening of synapses"]
    K -.-> L["Possibly more room to learn next time"]
    L -.-> B

    H --> M["Audit: what was held equal, and do accounts predict different results?"]
```

The routes are not exclusive. Quiet, replay and selective weakening could each contribute.

### Side-by-Side Discrimination Table

| Confusable pair | Think of A when... | Think of B when... | Failure mode |
| --- | --- | --- | --- |
| **A:** Interference account **B:** Active consolidation | The benefit could come from less new input | Something done to sleep processing changes memory while input is matched | Treating "forgot less" as proof of strengthening |
| **A:** Encoding **B:** Consolidation | Sleep was changed **before** study | Sleep was changed **after** study | Calling every sleep-loss effect a consolidation effect |
| **A:** Neural replay **B:** Targeted reactivation | A firing pattern recurs during sleep or rest | An experimenter presents a learned cue during sleep | Saying a cue study directly recorded replay when it did not |
| **A:** Necessity **B:** Sufficiency | Removing something harms the outcome | Adding it alone produces the outcome | Reading ripple disruption as "ripples are all you need" |
| **A:** Strengthening studied material **B:** Learning new material | It was learned awake and then cued | It was never studied awake | Turning a modest boost into "learn while you sleep" |
| **A:** Small learning steps **B:** Interleaving | Limiting how much each experience changes connections | Bringing old material back alongside new | Assuming that going slowly alone protects old knowledge |
| **A:** Replay **B:** Downscaling | Asking how particular patterns get more practice | Asking how connections might be broadly but selectively weakened | Assuming that evidence for one rules out the other |

### Interleaved Practice Set

> [!question] Problem 1: The same night, two sets of words  
> Ana says, "People remember more after sleep than after a day awake, so sleep actively strengthens memory." Ben suggests a new test: people study two word sets with a different cue for each, then hear only one cue during sleep.
>
> What is wrong with Ana's reasoning, and what does Ben's design add?

> [!check]- Answer & Why  
> Ana's result fits both accounts, because sleepers also receive less new input. Time of day may differ between her groups too.
>
> In Ben's design, both word sets share the same person, night and amount of quiet. If the cued set is reliably remembered better, quiet alone does not explain the **difference between sets**.
>
> Ben should also vary which set gets cued, so that an easier set cannot create the result. A benefit would support active processing, but would not show that quiet contributes nothing.

> [!question] Problem 2: The overconfident summary  
> A student writes: "Disrupting ripples hurt maze learning in rats. So replaying the route in order is enough to create memory, and ripples move the file into the cortex."
>
> Find three overreaches.

> [!check]- Answer & Why
>
> 1. **"Enough":** disruption tests whether ripples are needed in that setting, not whether they are sufficient.
> 2. **"In order":** the pulse cut off the whole burst, so the importance of replay order is an inference.
> 3. **"Move the file":** the experiment did not show a transfer. In the two-learner account, the cortex gradually changes its own connections, and the hippocampal record need not be erased.
>
> The supported claim is narrower: intact ripples mattered for learning this task in these rats, compared with equally frequent pulses delivered after the ripples.

> [!question] Problem 3: Two all-nighters  
> Mia stays up all night and **then** studies. Leo studies, **then** stays up all night. Leo sleeps well for two nights before his test.
>
> Which memory stage does each case mainly probe? Does Mia's poor score prove that her synapses needed downscaling? Is Leo guaranteed to be fully restored?

> [!check]- Answer & Why
>
> - **Mia:** mainly encoding. A poor score fits a "less room to learn" account, but reduced attention could also explain it. It does not measure synapses.
> - **Leo:** mainly what happens after encoding. Testing him after recovery sleep reduces the problem of being tired during the test.
> - **Recovery:** it can help, but full restoration is not guaranteed.
>
> The research findings are averages across groups. Two individual scores could not establish either effect.

> [!question] Problem 4: The forgetful program  
> A simple computer network learns fruit names. It is then trained only on vegetables, in very small steps, and gradually loses its fruit knowledge.
>
> What went wrong, what would you change, and what does this suggest about replay?

> [!check]- Answer & Why  
> Shared connections kept changing to suit vegetables, with nothing requiring them to stay useful for fruit. This is interference with old knowledge, and it is **catastrophic** if the loss is severe.
>
> Mix fruit examples back in with the vegetables. Small steps help, but **interleaving** supplies the repeated pressure to preserve old knowledge.
>
> This suggests that replay *could* give the cortex extra, mixed practice. The network is a model, so its behaviour does not show that sleeping brains work this way.

### Novel Transfer Challenge

> [!question] The ferry crew's pillow speaker  
> A company sells a pillow speaker to a ferry operator with the promise: **"3× better memory. Master signal flags while you sleep."**
>
> Its evidence:
>
> - 16 trainees each learned 80 flags: Set A with a foghorn sound and Set B with a bell.
> - Everyone scored 40 out of 40 on each set at bedtime.
> - Only the foghorn played during deep sleep. Set A was the foghorn set for every trainee.
> - In the morning, average recall was 39 for Set A and 37 for Set B.
>
> Audit the claim using **Route → Test → Size → Scope → Verdict**.

> [!check]- Answer & Why  
> **Route:** A learned cue returning in deep sleep is a plausible way to reactivate memories. No brain activity is reported, so reactivation remains an inference.
>
> **Test:** Comparing two sets within the same night holds sleep and quiet equal. However, Set A was **always** the cued set, so its flags may simply be easier. The sets should be swapped between trainees. A single result also needs repeating.
>
> **Size:** Forgetting was 1 flag versus 3, which is where "3×" comes from. Recall was 39 versus 37, or **97.5% versus 92.5%**. That is 2 more flags, about 5% more recalled, and not three times the memory.
>
> **Scope:** All flags were studied awake, so nothing here shows new learning during sleep. We also do not know whether the benefit lasts, improves work on a ferry, or applies to the product being sold (if it was not the device tested). Sounds that disturb sleep could carry their own costs, which should be measured.
>
> **Verdict:** The promise is not supported. A fair statement would be: "In one small test, cued flags were recalled slightly better the next morning, but differences between the flag sets could explain it."
>
> **Best next test:** Randomly swap which set is cued, measure sleep disruption, test again a week later, and use the actual product.


# Circuits, Not Spots: How the Brain Divides Labor

## Two Roads from the Eyes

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

## Many-to-Many: One Region, Many Jobs; One Job, Many Regions

## Many-to-Many: One Region, Many Jobs; One Job, Many Regions

### Advance Organizer

Headlines love phrases like "the brain's fear center" or "the disgust spot." Such a phrase suggests a one-to-one map: one place, one job. This unit shows why that map usually fails, and what to put in its place without swinging to "every part does everything."

Three ideas you already have will carry you:

- **Two roads from the eyes:** one visual pathway mainly identifies objects and another mainly guides action, and damage can impair one while largely sparing the other.
- **Reverse inference:** "this region was active, so the person felt X" is weak when many different things activate that region.
- **Necessary is not "located here":** losing an ability after damage shows the damaged part was needed, not that the whole ability lived inside it.

The next unit builds on this one by asking how to judge claims about regions working together.

> [!question] Entry Prediction  
> The **amygdala** is a small cluster of cells deep in the brain, one on each side, often called the "fear center." A woman known in research as SM has damage to both. In earlier testing, live snakes and a haunted house produced little or no fear in her.
>
> Researchers now ask her to take one breath of air containing 35% carbon dioxide (CO₂), which causes a brief feeling of suffocation and is done under controlled lab conditions. What happens?
>
> - (a) No fear, because her fear center is gone
> - (b) Mild discomfort, with no emotional reaction
> - (c) Panic
>
> Commit to one answer and one reason before opening.

> [!check]- Answer & Why  
> **(c) Panic.** In a 2013 study, SM and two other people with damage to both amygdalae all had panic attacks after the CO₂ breath. In the comparison group without brain damage, 3 of 12 did.
>
> So the amygdala is **not necessary** for panic. If you chose (a), you used the "one place, one job" map, which is the thing this unit repairs. This is a very small group of patients, but for a claim that panic is *impossible* without an amygdala, even one clear exception counts heavily against it.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Two concrete findings

**Finding A: one place shows up everywhere.** The **insula** is a patch of cortex folded deep inside each side of the brain. In fMRI studies, its front part shows a raised BOLD signal when people:

- feel pain,
- feel disgust,
- push through a mentally effortful task.

A headline says, "Insula lights up: viewers were disgusted by the ad." But the same glow could come with effort or discomfort.

**Finding B: one outcome can be reached more than one way.** In SM, fear of an outside threat (a snake) was largely missing, yet panic from an inside body signal (CO₂) still happened. "Fear" did not depend on one single path.

#### Step 2: A picture to hold both

Think of a city transit map. One busy station is used by several lines. Elsewhere, two separate routes lead to the same destination. Close one stop, and some journeys fail while others still arrive.

<!-- tapestry-visual:start id=ch04.it02.v1 -->
![Transit map illustration. Three train lines share one station. Separately, two routes lead to one destination; a closed stop blocks one route while a train on the other route still arrives.](Attachments/ch04_it02_v1.jpg)
*Left: one station, several lines (reuse). Right: two routes to one destination, so closing a stop breaks only one journey (degeneracy).*
<!-- tapestry-visual:end id=ch04.it02.v1 -->

How the analogy maps:

| On the transit map | In the brain |
| --- | --- |
| Shared station | A region such as the insula |
| Lines through it | Different jobs: pain, disgust, effort |
| Closed stop | Damage to a region, such as the amygdala |
| Blocked route | Fear triggered by a snake, in SM |
| Open second route | Panic triggered by CO₂ |

**Where the analogy breaks:** trains run one way at a time on fixed tracks. Brain regions work in parallel, send signals back and forth in feedback loops, and can partly reorganize after injury. A station is also one place, while a brain region holds huge numbers of neurons that may not all be doing the same thing.

#### Step 3: The same facts as a diagram

The diagram below strips away the city. Plain lines mean "takes part in." Arrows show a route from trigger to outcome. It is a simplification, not a wiring map.

```mermaid
flowchart LR
    subgraph REUSE["Reuse: one region, many jobs"]
        I(("Front insula"))
        P["Pain"] --- I
        D["Disgust"] --- I
        E["Mental effort"] --- I
    end
    subgraph DEGEN["Degeneracy: many routes, one outcome"]
        S["Snake"] --> R1["Route that needs the amygdala"]
        C["CO2 breath"] --> R2["Route that works without it"]
        R1 --> F(("Fear or panic"))
        R2 --> F
    end
```

#### Step 4: The abstract rule

- **Reuse:** one region takes part in more than one function.
- **Degeneracy:** different parts or routes can each produce the same outcome. (This is a technical term, with no insult intended.)
- **Specialization without isolation:** regions differ in what they contribute, but none does a whole job alone.

> **The invariant:** regions and functions match **many-to-many**. The matching is patterned, not random.

### First-Principles Mechanism & Misconceptions

#### Why would a brain be built this way?

Recall that a system's function **emerges from interaction** among components and links. Three consequences follow.

1. **Reuse** happens because a region performs some kind of processing that many activities need. For the front insula, one leading idea is that it helps track body states and flag what matters right now `[Inference]`. Pain, disgust, and effort would all call on that.
2. **Degeneracy** happens because there can be more than one chain of links from a trigger to an outcome.
3. **Specialization** happens because each region receives particular inputs, sends to particular targets, and has its own local circuitry. Those limit what it can contribute.

Degeneracy differs from **redundancy**. Redundancy is a spare copy of the same part. Degeneracy is a *different* part or route getting a similar result.

#### How would you detect degeneracy?

Suppose damage to region M alone spares an ability, and damage to region N alone also spares it. You might wrongly conclude that neither matters. If damage to **both** abolishes the ability, then each was able to support it in the other's absence.

#### Boundary conditions

- **Overlap on a scan is not proof of shared neurons.** A voxel contains very many neurons. Pain and disgust could use different, intermingled groups inside it. Also, BOLD is a blood-flow signal that mostly tracks input and local processing, not firing directly.
- **Survival after damage has more than one explanation.** Another route may have existed all along, or the brain may have reorganized, especially when damage developed long ago. SM's damage dates back many years, so the CO₂ result alone cannot settle this.
- **Not every job has a backup.** Damage to part of the first cortical area for vision leaves a matching blind patch in what a person sees. That step acts as a bottleneck.

#### Misconception 1: "Each region is an isolated module with one job"

> [!question] Predict  
> A study shows region Z becomes active when people view faces. No other task was tested. Does this show that Z is "the face module"?

> [!check]- Answer & Why  
> **Refute:** No. A study that tests one job cannot reveal that a region has only one job. Even a strong preference for faces does not show that Z works alone.
>
> **Repair:** Say "Z is *involved* in viewing faces." To claim it is selective, compare many other tasks. To claim it is necessary, look at damage or temporary disruption. Even then, Z works with partner regions.

#### Misconception 2: "Regions do many things, so any region can do anything"

> [!question] Predict  
> If regions are reused, should a healthy region used for guiding reaching be able to fully take over object identification right after the identifying pathway is damaged?

> [!check]- Answer & Why  
> **Refute:** No. The two-pathway cases show that damage can leave object identification badly impaired while action guidance keeps working. If regions were interchangeable, such specific and lasting patterns would be hard to explain.
>
> **Repair:** "Many jobs" means a *particular set* of jobs, shaped by a region's inputs, targets, and circuitry. Reorganization after injury happens, but it is often partial.

#### Worked Example: "Insula lit up, so they were disgusted"

The numbers here are **invented for practice**. Imagine 1,000 scans:

| What the person was doing | Scans | Insula active |
| --- | --- | --- |
| Feeling disgust | 100 | 70 |
| Feeling pain | 100 | 80 |
| Doing an effortful task | 300 | 180 |
| Other activities | 500 | 120 |
| **Total** | **1,000** | **450** |

1. **Find the base rate.** Disgust occurs in 100 of 1,000 scans, or 10%. *Why:* this is your starting point before seeing any activation.
2. **Restrict to scans with an active insula.** There are 450. *Why:* the headline starts from activation and reasons backward.
3. **Count how many of those were disgust.** 70 of 450, about 16%. *Why:* this is what the headline actually needs to be high.
4. **Give the verdict.** Activation raises the chance of disgust from 10% to about 16%. It is a weak clue, and "they were disgusted" is unsupported.

Notice that 70% of disgust scans activate the insula, yet only 16% of insula-active scans are disgust. These are the two directions of an "if" statement.

> [!question] Faded Example: your turn  
> Using the same table, a headline says, "Insula active: participants were working hard."
>
> 1. Base rate of effort: 300 of 1,000 = 30% *(given)*
> 2. Scans with an active insula: 450 *(given)*
> 3. Share of those that were effort: **?**
> 4. Verdict: **?**

> [!check]- Answer & Why  
> 3. 180 of 450 = **40%**.  
> 4. Activation raises the chance of effort from 30% to 40%. Effort is the most common single label here, but 60 of every 100 insula-active scans were something else. The clue is still weak, because reuse spreads the activation across many jobs.

### Contrasting Cases

| Case | What is observed | What it supports | What it does **not** support |
| --- | --- | --- | --- |
| **Example 1:** front insula | Active in pain, disgust, and effort | Reuse at the level of a region | That the same neurons do all three |
| **Example 2:** amygdala damage | CO₂ still triggers panic | Amygdala is not necessary for panic | That the amygdala plays no part in fear |
| **Example 3:** two visual pathways | Different damage, different losses | Specialization; regions are not interchangeable | That either pathway works alone |
| **Non-example:** one-task scan | Region Z active for faces; nothing else tested | Z is involved | Either "Z has one job" or "Z has many jobs" |

The key contrast is between Examples 2 and 3. Both use brain damage. One shows an outcome **surviving** through another route; the other shows that different regions **cannot simply swap** jobs. Both can be true of the same brain.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why "the X center" usually fails in **two directions**. Use the insula for one and the amygdala for the other. Then say why this does not make regions interchangeable.

> [!check]- Answer & Why
>
> - **Region to job fails (reuse):** the front insula is active in pain, disgust, and effort, so its activity does not identify which is happening.
> - **Job to region fails (degeneracy):** panic can occur after damage to both amygdalae, so panic does not depend only on that structure.
> - **Still not interchangeable:** each region's inputs, targets, and circuitry limit what it contributes, and damage produces specific patterns of loss.

> [!question] 2. Discrimination  
> Label each as **reuse**, **degeneracy**, **specialization**, or **redundancy**. All are hypothetical.
>
> - (a) One region's BOLD signal rises during mental arithmetic and during a bitter taste.
> - (b) Damage to M alone or N alone spares a skill; damage to both removes it.
> - (c) Damage to V hurts naming objects by sight but spares reaching; damage to D does the reverse.
> - (d) A machine has two identical pumps, and one takes over when the other fails.

> [!check]- Answer & Why
>
> - (a) **Reuse**, at the level of the region. The scan does not show that the same neurons serve both.
> - (b) **Degeneracy.** Two different regions can each support the skill.
> - (c) **Specialization**, shown by a double dissociation.
> - (d) **Redundancy.** The parts are identical copies. Degeneracy involves different parts or routes reaching a similar result.

> [!question] 3. Novel transfer  
> "Scientists find the brain's craving center! Region R lights up when smokers see cigarettes, so our headset can read your cravings from R." A critic replies: "R is useless for craving, because one patient with R destroyed still craves cigarettes." Region R is also known to activate during effort and pain. Judge **both** claims.

> [!check]- Answer & Why  
> **The headset claim is not supported.** R is reused, so its activity could reflect effort or pain instead of craving. This is reverse inference. The claim also jumps from a study finding to reading one individual.
>
> **The critic also overreaches.** One patient who still craves suggests R is not necessary for *all* craving. It does not show R plays no part: another route may support craving, the brain may have reorganized, and a single case may not generalize.
>
> **Defensible verdict:** R may be involved in craving. Testing what it contributes would need comparisons across many tasks and causal evidence from more than one patient.

> [!question] 4. Spiral link  
> Early in the course, you saw that a system's function emerges from its parts **and** their links. How does that idea explain why reverse inference from one region is risky?

> [!check]- Answer & Why  
> If a function arises from interaction, then one part's activity is only a piece of the pattern. The same part can combine with different partners to serve different outcomes. Seeing that part active therefore leaves open which combination, and which job, is in play. Reverse inference is not worthless, but its strength depends on how selective the region is and on the base rates.

### Retention Anchors

**Primitives**

- **Reuse:** one region, many functions.
- **Degeneracy:** different routes, similar outcome.
- **Specialization without isolation:** distinct contributions, made with partners.

**Causal edges**

- Reuse → activity in one region weakly identifies the mental state.
- Degeneracy → an ability can survive damage to a region that normally takes part.
- Particular inputs, targets, and circuitry → regions are not interchangeable.

**Refuted**

- ✗ "Each region is an isolated one-job module."
- ✗ "Any region can do anything."
- ✗ "Overlap on a scan means the same neurons."
- ✗ "The ability survived, so the region plays no part."

**One question to ask of any "X center" headline:** what *else* activates this place, and can X happen *without* it?

## Networks, Hubs, and Connectivity Claims

## Networks, Hubs, and Connectivity Claims

### Advance Organizer

You've seen that one region can serve many jobs and one job draws on many regions. That raises a new question: **how do the regions work together, and how would anyone know?**

Headlines answer with words like *wired*, *linked*, *connected* and *synced*. These words can stand for very different evidence. This unit gives you three tools:

| Tool | Question it answers |
| --- | --- |
| **Structural connectivity** | Is there a physical route between these places? |
| **Functional connectivity** | Do their signals rise and fall together? |
| **Network hub** | Does this place hold an unusually important position among the connections? |

> [!question] Entry Prediction  
> The **corpus callosum** is a thick cable of nerve fibres joining the left and right halves of the brain. A few people are born without it. One of them rests in a scanner.
>
> Will matching areas on the left and right still show signals that rise and fall together?
>
> **A.** No, because the cable is missing. **B.** Yes. **C.** Only if they are doing a task.
>
> Commit to an answer and a reason.

> [!check]- Answer & Why  
> **B**, at least in the people studied. Researchers scanned eight adults born without this cable and eight matched comparison adults and found intact coupling between the two halves.  
> [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC3221732)[library.caltech.edu](https://authors.library.caltech.edu/27804)  
> If you chose A, you assumed that "moving together" needs a direct cable. That assumption is what this unit takes apart. These people still had other, smaller crossing bundles, so routes between the halves did exist. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC3221732)

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete

Two strangers in different cities watch the same film. Scan both, and some of their brain signals will rise and fall together, especially in areas handling sight and sound.

No fibre runs between their heads. The film drives both.

#### Step 2: Representational

Now move the idea inside one head. Region C sends input to regions A and B. A and B have **no link to each other**.

| Moment | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| C (the driver) | high | low | low | high | low | high |
| A | high | low | low | high | low | high |
| B | high | low | low | high | low | high |

A and B match at 6 of 6 moments. If you recorded only A and B, you might swear they were talking to each other.

Real signals are noisier, but the logic holds. Several arrangements can make A and B move together:

```mermaid
flowchart LR
    subgraph S1["1. Direct link"]
        A1[A] --> B1[B]
    end
    subgraph S2["2. Relay"]
        A2[A] --> M[Middle region] --> B2[B]
    end
    subgraph S3["3. Shared driver"]
        C[C] --> A3[A]
        C --> B3[B]
    end
    subgraph S4["4. Measurement problem"]
        H[Head movement] -.-> A4[A's scan signal]
        H -.-> B4[B's scan signal]
    end
```

The direct link could also run from B to A. In arrangement 4 the brain regions need not interact at all: a moving head disturbs both measurements at once.

#### Step 3: Abstract

**Structural connectivity** is the wiring: physical routes made of **axons** (the long output fibres of neurons). In living people it is usually estimated with a special MRI scan that tracks how water drifts along fibre bundles.

**Functional connectivity** is a pattern in measurements: how closely two places' signals rise and fall together over time. In fMRI, these are BOLD signals. It is usually reported as a score, where near 1 means they move closely together and near 0 means no straight-line pattern.

> **Invariant rule:** "Signals move together" is a fact about two recordings. By itself it does not show a direct wire, which way influence runs, or that either region causes the other's activity.

---

### First-Principles Mechanism & Misconceptions

#### Why the score cannot see wires

Look at what goes into the calculation: a list of numbers from A and a list of numbers from B. No cable appears anywhere in the arithmetic. The score is also **symmetrical**: A with B equals B with A, so it has no arrow.

The BOLD signal adds two limits you already know:

- It tracks blood changes tied to neural activity, mostly reflecting input and local processing. It is **not** a direct recording of neurons firing.
- It is delayed by seconds, and the delay can differ between places. The signal that rises first need not belong to the region that acted first.

#### Misconception check: Predict → Refute → Repair

> [!question] Predict  
> A study reports that regions A and B have strongly correlated signals. A friend says, "So A is directly wired to B and drives it." What is the strongest statement you would accept?

> [!check]- Answer & Why  
> Only: "A's and B's signals moved together under these conditions."
>
> **Refute.** One study measured wiring and functional connectivity in the same people. It found that strong functional connections were common between regions lacking any direct structural link, which made it impractical to work backwards from one to the other. It was small, with five participants, but the logic of relays and shared drivers predicts the same thing.  
> [nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov/19188601/)[nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC2634800)  
> **Repair.** Wiring *shapes* which signals move together, but the match is not one-to-one. The same study found that anatomy still constrains the strength and pattern of functional connectivity. [nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov/19188601/)

#### Boundary conditions

- **Don't flip the error.** Correlation is not meaningless. It can be a good clue about which places belong to a working system.
- **Low correlation does not prove "no wire."** A route can exist and be little used during the recording, or its effect can be hidden by noise.
- **A negative score does not prove inhibition.** Two signals moving in opposite directions is not the same as one neuron sending inhibitory input to another.
- **Wiring scans are estimates.** They can miss or invent routes, and they cannot show which way signals travel.

#### What would test influence?

Correlation only watches. A fair test **changes** something. For example, use TMS to briefly disrupt A, compare with a control condition, and see whether B's signal changes.

If it does, you have evidence that A influences B. You still haven't shown the route is **direct**, because a relay would produce the same result.

---

### Network Hubs

Picture an airport map. Some airports have many flights to nearby towns. Others link whole regions of the world.

A **network hub** is a node with an unusually important position, judged by how many links it has or by how many *different groups* it links.

```mermaid
flowchart TD
    subgraph G1["Group 1"]
        L((L)) --- a((a))
        L --- b((b))
        L --- c((c))
        L --- d((d))
    end
    subgraph G2["Group 2"]
        e((e)) --- f((f))
    end
    subgraph G3["Group 3"]
        g((g)) --- i((i))
    end
    H((H)) --- a
    H --- e
    H --- g
```

Node **L** has more links (four), all inside one group. Node **H** has fewer (three), but it joins three groups. Which is "the hub" depends on the counting rule, so always ask how it was counted.

#### Lesions put the idea to a test

Researchers studied 30 patients with localized brain damage, 19 of them at six hub locations predicted to matter most. These were places whose signals moved with several different brain systems. The other 11 had damage at places that scored high by simply counting links. [nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov/25225403/)[medicalxpress](https://medicalxpress.com/news/2014-09-network-neuropsychological-outcome-brain-injury.pdf)

The first group had severe, broad cognitive problems, while the comparison group's problems were narrower. [nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov/25225403/)

What this supports, and what it doesn't:

- **Supports:** where a region sits in a network can matter for how far the effects of damage spread.
- **Caution:** the groups were small, and lesions are natural experiments without random assignment.
- **Caution:** damage can also cut fibres passing through, so remote disconnection may contribute.
- **Does not show:** that a hub is *sufficient* for thinking, or is the brain's "control centre."

This also refutes the idea of regions as **isolated single-function modules**. A region can be specialized and still depend on, and affect, many others.

---

### Contrasting Cases

| Case | What was seen | What it teaches |
| --- | --- | --- |
| **Born without the corpus callosum** | Coupling between halves remained | Moving together does not require *that* direct cable |
| **Cable cut by surgery** (22 people with hard-to-treat epilepsy) | Coupling between halves dropped markedly | Wiring does matter for moving together |
| **Non-example: two people watching one film** | Signals in two heads move together | A shared driver alone can produce correlation [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/5740665) |

The first two rows look contradictory, but they aren't. Cutting a route shows it was contributing in those people. Finding coupling without that route shows it is not the only possible way. People born without the cable may rely more on other routes `[Inference]`, an example of degeneracy: many routes to one function.

Monkey surgery points the same way. Cutting the main crossing cables severely reduced coupling, but much less so when one smaller bundle was spared. Only three monkeys had surgery, so treat the detail cautiously. [psy.ox.ac.uk](https://www.psy.ox.ac.uk/publication/416333)[nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC3752223)

#### Worked example: judging a headline

*(Invented for practice.)* **"Brain scans prove your fear centre is hardwired to control your decisions."** The study: 30 people rested in an fMRI scanner, and two regions' signals correlated.

| Step | Reasoning | Why this step matters |
| --- | --- | --- |
| 1. Name the measurement | BOLD, a blood response | Firing was not recorded |
| 2. Name the connectivity | Functional | "Hardwired" claims structure, which was not measured |
| 3. Check directness | Relay or shared driver possible | Correlation does not pick among them |
| 4. Check direction and cause | Nothing was changed | "Control" needs evidence of influence |
| 5. Check the labels | "Fear centre" invites reverse inference | Activity in a region does not show someone felt fear |
| 6. Rewrite | "Two regions' signals moved together in 30 resting people." | The claim now fits the design |

#### Your turn: one step faded

> [!question] Judge the sleep headline  
> *(Invented for practice.)* **"Sleep builds a direct line from your memory store to your cortex."**
>
> The study: 40 people learned word pairs, then were randomly assigned to sleep or stay awake. Later, the sleep group remembered more and showed a higher correlation between hippocampus and cortex signals.
>
> What did random assignment earn? What is still unsupported?

> [!check]- Answer & Why  
> **Earned:** with a fair comparison, the sleep-versus-wake difference plausibly *caused* the group differences in recall and in correlation (allowing for chance and other differences between the conditions, such as tiredness at testing).
>
> **Not earned:**
>
> - A "direct line," because wiring was not measured.
> - A direction from hippocampus to cortex, because the score has no arrow.
> - That the higher correlation *caused* the better memory. Sleep was assigned; the correlation was not. Both could be separate results of sleeping.
>
> The idea that sleep helps the hippocampus and cortex coordinate during consolidation is biologically plausible. This study alone does not establish that mechanism.

#### A trap that often travels with these headlines

"Your **dopamine pleasure circuit** is connected to..." Dopamine is a neurotransmitter with several jobs, including roles in movement and in learning what is worth pursuing. It is not a simple pleasure meter. An ordinary fMRI scan also does not measure dopamine, so activity in a dopamine-rich area shows neither its release nor enjoyment.

---

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Give three ways two regions' signals can move together without a direct link between them.

> [!check]- Answer & Why  
> Any three: a relay through another region; a shared driver inside the brain; a shared outside input; a measurement disturbance such as head movement. Each works because the score compares only the two recordings and cannot tell what produced their shared pattern.

> [!question] 2. Discrimination  
> Label each as evidence about **wiring**, **moving together**, or **influence**.  
> (a) A water-drift MRI scan traces a bundle between two areas.  
> (b) Two BOLD signals have a score of 0.7.  
> (c) Disrupting A with TMS, but not a control spot, changes B's signal.

> [!check]- Answer & Why  
> (a) **Wiring**, as an estimate. It does not show the route was in use or which way signals went.  
> (b) **Moving together** only.  
> (c) **Influence** of A on B, possibly through relays, so not proof of a direct link.

> [!question] 3. Novel transfer  
> **"Gaming rewires you: gamers' dopamine pleasure hub is better connected to planning areas, making them better planners."**  
> The study compared the resting fMRI of people who already game heavily with people who don't. Correlation between two areas was higher in gamers. Planning was not tested. Give your verdict and a corrected headline.

> [!check]- Answer & Why  
> **Verdict:** unsupported.
>
> - "Rewires" and "connected" suggest wiring, but only functional connectivity was measured.
> - "Gaming causes it" fails because nobody was randomly assigned. People with this pattern may be drawn to gaming, or something else such as age or sleep habits may differ.
> - "Dopamine pleasure" was not measured.
> - "Hub" needs a stated counting rule.
> - "Better planners" was never tested.
>
> **Corrected:** "Heavy gamers and non-gamers differed in how closely two brain signals moved together at rest."

> [!question] 4. Spiral link  
> A report says A's BOLD signal rose one second before B's, "so A causes B." Use what you know about BOLD and fair tests to respond.

> [!check]- Answer & Why  
> BOLD is a slow, indirect blood response whose delay can differ between regions, so the order of the blood signals need not match the order of neural events. Even a true neural lead could come from a third region reaching A sooner than B. A stronger test would change A and compare with a control condition.

---

### Retention Anchors

**Primitives**

- **Structural connectivity:** physical routes (the wiring).
- **Functional connectivity:** signals rising and falling together.
- **Network hub:** an unusually important position, so ask how it was counted.

**Causal edges**

- Wiring → shapes which signals move together (not one-to-one).
- Direct link, relay, shared driver or measurement disturbance → can each produce correlation.
- Damage to some hubs → can produce unusually broad impairment.

**Refuted**

- ✗ Correlated means directly wired and driving each other.
- ✗ Regions are isolated single-function modules.
- ✗ fMRI directly records neurons firing.
- ✗ Dopamine simply equals pleasure.

**Headline filter:** *What was measured? Wire or rhythm? Direct? Which direction? Was anything changed?*

## Testing Architecture Myths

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

## Chapter 4 Synthesis: Circuits, Not Spots: How the Brain Divides Labor

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Regions differ in inputs, targets and circuitry"] --> B["Specialization: distinct contributions"]
    B --> C["Abilities emerge from regions working as networks"]

    B --> D["Damage harms some abilities more than others"]
    D --> E["Opposite patterns, e.g. ventral vs dorsal: partly different machinery"]
    B --> F["Lateralization: some operations lean on one hemisphere"]

    C --> G["Reuse: one region serves many functions"]
    C --> H["Degeneracy: different routes reach a similar outcome"]
    G --> I["Activity in a region weakly identifies the mental state"]
    H --> J["Damage effects can be hidden"]

    K["Structural wiring"] -->|"shapes, not one-to-one"| L["Functional connectivity: signals co-vary"]
    K --> C
    K --> M["Hubs: unusually important positions"]
    M --> N["Damage to some hubs: unusually broad impairment"]

    O["Evidence limits"] --> I
    O --> P["Task minus control: blank does not mean idle"]
    O --> Q["Correlation does not show a direct link or direction"]
    L --> Q
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure mode if confused |
| --- | --- | --- | --- |
| **A: Ventral** vs **B: Dorsal** | The problem is mainly *identifying* what is seen | The problem is mainly *guiding action* toward it | Assuming that good grasping proves good recognition, or the reverse |
| **A: Reuse** vs **B: Degeneracy** | One region takes part in many functions | One outcome can be reached by different routes | Mixing up "this place does many things" with "this thing can be done many ways" |
| **A: Specialization** vs **B: Isolated module** | A region makes a distinct contribution *with partners* | Rejected model: a region does one whole job alone | Calling any specialized region an "X center" |
| **A: Structural** vs **B: Functional connectivity** | You are describing physical routes | You are describing signals that rise and fall together | Treating correlation as a direct wire |
| **A: Activation evidence** vs **B: Damage evidence** | You want to know what changes *during* a task | You want to know what suffers *without* normal tissue | Treating "lights up" as "is required" |
| **A: Lateralized function** vs **B: "One-sided person"** | An operation leans partly on one hemisphere | Unsupported claim: a whole personality runs on one side | Jumping from language tests to "left-brained people" |
| **A: No detected difference** vs **B: No activity** | Task and control do not differ detectably | A much stronger claim that a subtraction map cannot support | Calling blank areas unused |
| **A: Spared ability** vs **B: Normal ability** | The person can still do it in some form | Speed, accuracy and effort match typical performance | Missing real impairment because the task was "passed" |

### Interleaved Practice Set

> [!question] Problem 1: Two kitchens  
> After brain damage, Ana can name a pair of scissors but reaches for them clumsily and misjudges the angle of the handles. Ben picks them up smoothly but cannot say what they are, and takes them by the blades.
>
> 1. Which visual route is mainly affected in each person?
> 2. A classmate says, "This proves the two routes never interact." What is wrong with that?
> 3. Why can Ben grasp smoothly and still handle the object badly?

> [!check]- Answer & Why
>
> 1. **Ana: mainly dorsal** (action guidance suffers). **Ben: mainly ventral** (identification suffers).
> 2. Opposite patterns suggest **partly** different machinery. They do not show sealed pipelines. Everyday object use needs both identity and guidance, so the routes must work together.
> 3. Guiding the hand to a shape is different from knowing what the object is *for*. Without identity, a smooth grasp can still be the wrong grasp.
>
> **Common wrong turn:** saying Ana's recognition or Ben's reaching must be completely normal. A spared ability may still be weaker than usual.

> [!question] Problem 2: The "disgust spot"  
> A headline reads: "Scientists find the brain's disgust center." In the study, Region Q showed a stronger fMRI signal for pictures of spoiled food than for pictures of fresh food. Other studies find Region Q active during some memory and decision tasks. One patient with damage to Region Q still reports disgust at spoiled milk.
>
> Give two separate reasons to doubt the word "center," and say what the patient does **not** prove.

> [!check]- Answer & Why
>
> - **Reuse:** Region Q is active in other tasks, so its activity alone weakly tells you that someone feels disgust.
> - **Disgust without Q:** the patient still reports it, so Q is not strictly required for every form of it. Other routes may support a similar outcome (degeneracy).
> - **What the patient does not prove:** that Q plays no part. Q may normally contribute, and the patient's disgust may differ in strength, speed or range.
>
> The scan also measures a blood-related signal, not neurons directly, and shows a *difference* between conditions. It did not test what happens when Q's activity is changed.

> [!question] Problem 3: The map and the rhythm  
> In a language task, a task-minus-control map shows mainly left-side areas. At rest, signals in left Area L and right Area R rise and fall together. A student concludes:
>
> - (a) "The right hemisphere does nothing for language."
> - (b) "L is directly wired to R and drives it."
> - (c) "So this participant is a left-brained person."
>
> Correct all three.

> [!check]- Answer & Why
>
> - **(a)** A blank area means no difference was detected between task and control. Activity shared by both conditions is subtracted away. The map supports some leftward leaning, not a silent right side.
> - **(b)** Co-varying signals can come from a direct link, a relay, a shared driver or a measurement disturbance. Correlation alone gives **no direction** either.
> - **(c)** Lateralization describes **operations**, not whole people. It is partial and varies between individuals.
>
> **Common wrong turn:** replacing (b) with "there is no wiring between them." The data do not show that. They leave the route undetermined.

> [!question] Problem 4: One big effect, one recovery  
> A stroke damages Region H, which a connectivity study had ranked as a hub. The patient has trouble with attention, planning and naming. Months later, naming seems to have returned. A student says: "H was the command center for everything, but it clearly had nothing to do with naming."
>
> Evaluate both halves of the claim.

> [!check]- Answer & Why
>
> - **"Command center":** broad impairment fits damage to a hub, which holds an unusually important **position** in a network. That is not the same as controlling everything. Also ask how "hub" was counted, and whether the stroke damaged neighboring tissue or passing connections.
> - **"Nothing to do with naming":** naming was impaired at first, which suggests H, or connections damaged with it, mattered. Later improvement may reflect other routes or compensation.
> - **Check before saying "returned":** is naming as fast and accurate as before, including for uncommon words?

### Novel Transfer Challenge

> [!question] Planning around Region T  
> *This is a simplified, fictional case for reasoning practice.*
>
> A surgical team must remove a growth near Region T in a professional woodcarver. They have:
>
> - A published **group** map showing that language usually leans left.
> - The patient's own fMRI: Region T, on the right, shows **no detected difference** in a naming task minus its control.
> - A connectivity analysis: T's signal correlates strongly with many other regions.
>
> A team member says: "T is blank, it is on the non-language side, and the patient can spare it. If he can name his tools afterward, we will know nothing was lost."
>
> 1. Find at least three errors in this reasoning.
> 2. What should the team test, given this patient's work?
> 3. What kind of extra evidence would be most useful?

> [!check]- Answer & Why  
> **1. Errors**
>
| Claim | Problem |
| --- | --- |
| "T is blank" | No detected difference is not no activity. A naming task also says little about what T does in other tasks. |
| "Non-language side" | A group pattern does not establish how this individual is organized. The right side can also contribute to language. |
| "He can spare it" | Strong correlations with many regions suggest T may be a hub. This does not prove it, but it is a reason for more caution. |
| "Naming shows nothing was lost" | Naming is one ability. Others could suffer, and even spared naming may not be normal. |
>
> **2. What to test:** more than naming. A woodcarver depends on **visually guided action** (reaching, orienting a blade, shaping a grip) and on **identifying** tools and forms. These can come apart, as the dorsal and ventral patterns show. Test speed, precision and effort, before and after.
>
> **3. Most useful extra evidence:** something that shows what happens when T's function is **changed**, such as careful, temporary stimulation testing by specialists while the patient performs relevant tasks. Also examine the **structural** connections near T, since cutting a route can affect distant regions.
>
> **Limit to keep in mind:** even a normal result on one test does not prove T is useless. Redundancy can hide effects, and untested abilities remain unknown.
>
> **The synthesis:** ask what was measured, what was changed, which abilities were tested, and whose brain the evidence describes.


# Plasticity: What Experience Can and Cannot Rewire

## Connections That Strengthen and Weaken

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

## Visible Changes: Taxi Drivers and Jugglers

## Visible Changes: Taxi Drivers and Jugglers

### Advance Organizer

**Where you are:** Chapter 5 asks what experience can and cannot rewire. The last unit looked at single connections getting stronger or weaker. This unit zooms out: can practice change brain tissue enough to show on a scan, and **how would you know practice did it?**

**Three quick refreshers:**

- **Connections That Strengthen and Weaken:** the timing of activity can produce lasting strengthening or weakening of synapses (the connections between neurons).
- **Thousands of Tests, Small Groups:** a scan analysed in thousands of places, with few people, can produce convincing-looking false alarms.
- **Fair Tests:** to say what *caused* a difference, you need a suitable control group and a way to rule out confounds (other things that differ along with the one you care about).

**The problem this unit solves:** headlines often say "experts have bigger X, so practice grows your brain." You will learn to check whether the study design can carry that claim.

> [!question] Entry Prediction  
> An invented headline says: *"Pianists have a larger hearing area, so piano practice grows your brain."* Which study would give the best evidence that **practice** did it?
>
> - **A.** Scan 200 pianists and 200 non-musicians once.
> - **B.** Scan 30 beginners before lessons and again a year later.
> - **C.** Scan 30 beginners and 30 non-players before lessons, a year later, and again after the lessons have stopped for a while.
>
> Pick one and say why before opening the answer.

> [!check]- Answer & Why  
> **C is strongest.** It follows the same people, shows what changes *without* lessons, and checks whether any change fades when practice stops.
>
> **A** has the most people, but it cannot tell you what their brains looked like before they played. More people make the *difference* more reliable without showing what *caused* it.
>
> **B** shows change over time, but a year of ordinary life or a shift in the scanner could also produce change.

---

### Concrete-to-Abstract Model

#### Case 1: One snapshot of taxi drivers

To qualify as a traditional London taxi driver, a trainee must memorise a huge network of streets and routes. In 2000, Eleanor Maguire and colleagues compared scans of 16 taxi drivers with scans of 50 other men.

The drivers' **posterior (rear) hippocampus** was larger, while the **anterior (front)** part was smaller. Time spent driving was also linked to these size differences.

This is suggestive, but two stories fit the group difference:

The diagram below shows the two stories.

The link with years of driving makes story 1 more believable. It still compares *different people*: those who stay in a job for decades may differ from those who leave.

#### Case 2: Follow the same people

Katherine Woollett and Maguire then scanned trainees **before** training and again **3 to 4 years later**. They began with 79 trainees and 31 comparison men.

| Group at the second scan | Change in rear hippocampus tissue |
| --- | --- |
| Trained and qualified | Increased |
| Trained but did not qualify | No reliable increase |
| Did not train | No reliable increase |

The groups showed no reliable difference in hippocampal volume at the start. That counts strongly against the simple version of story 2, "the qualifiers already had bigger ones."

Two new ideas:

- **Structural plasticity:** experience-related change in the physical makeup of brain tissue, such as its measured volume.
- **Before-and-after (longitudinal) design:** measuring the *same* individuals at two or more times, so each person serves as their own starting point.

**A different kind of scan:** you met the BOLD signal, which tracks blood-oxygen changes related to neural activity. These studies used **structural** scans, which estimate tissue shape and volume, including *grey matter* (tissue rich in neuron cell bodies and synapses). Neither kind of scan directly records neurons firing.

**What is still open:** nobody was randomly assigned to qualify. People who passed may have studied more, or may have differed in how readily their brains changed.

#### Case 3: Jugglers, with a stop

In 2004, Bogdan Draganski and colleagues studied 24 non-jugglers, split into two groups of 12:

1. **Scan 1:** before any training.
2. One group learned a three-ball juggling pattern over 3 months. **Scan 2** followed.
3. The jugglers were asked to stop practising for 3 months. **Scan 3** followed.

In jugglers, measured grey matter increased by a few percent in areas involved in processing visual motion and in a parietal (upper-back) area linked to the "guide action" pathway. By scan 3, the increase had partly faded. The non-jugglers showed no comparable rise and fall.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 310" width="100%" role="img" aria-label="Jugglers' measured tissue volume rises during practice and partly falls after stopping, while non-jugglers stay nearly flat">   
<title>Juggling study pattern, schematic (svg_diagram)</title>   
<g fill="currentColor" font-family="sans-serif" font-size="13">   
<text x="280" y="20" text-anchor="middle" font-weight="bold">Rise, then partial fall (svg_diagram, not to scale)</text>   
<rect x="110" y="40" width="190" height="210" opacity="0.08" />   
<text x="205" y="56" text-anchor="middle">3 months practice</text>   
<text x="395" y="56" text-anchor="middle">3 months stopped</text>   
<text x="110" y="272" text-anchor="middle">Scan 1</text>   
<text x="300" y="272" text-anchor="middle">Scan 2</text>   
<text x="490" y="272" text-anchor="middle">Scan 3</text>   
<text x="22" y="150" text-anchor="middle" transform="rotate(-90 22 150)">Measured volume</text>   
<text x="395" y="122" text-anchor="middle">Jugglers</text>   
<text x="395" y="222" text-anchor="middle">Non-jugglers</text>   
<line x1="70" y1="298" x2="110" y2="298" stroke="currentColor" stroke-width="3" />   
<text x="118" y="302">solid: jugglers</text>   
<line x1="260" y1="298" x2="300" y2="298" stroke="currentColor" stroke-width="3" stroke-dasharray="7 5" />   
<text x="308" y="302">dashed: non-jugglers</text>   
</g>   
<g fill="none" stroke="currentColor" stroke-width="3">   
<path d="M60 40 V250 H530" stroke-width="1.5" />   
<path d="M110 190 L300 90 L490 150" />   
<path d="M110 194 L300 196 L490 193" stroke-dasharray="7 5" />   
</g>   
<g fill="currentColor">   
<circle cx="110" cy="190" r="5" />   
<circle cx="300" cy="90" r="5" />   
<circle cx="490" cy="150" r="5" />   
</g>   
</svg>

**Partial reversal without use:** a change that appeared with practice shrinks part of the way back once practice stops.

Why does this help? A one-way influence, such as everyone simply getting older, does not easily explain a rise *during* practice followed by a fall *after* it, seen in one group and not the other.

#### The invariant

> **Evidence that experience changed structure gets stronger when the change happens in the same people, exceeds the change in a comparison group, and follows the timing of the experience.**

A one-time comparison has no "change" to examine. A three-scan design does.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example (invented data)

**Headline:** *"Six weeks of map drawing grows new brain cells!"*

People were randomly assigned to map drawing or no map drawing. Volume in one area, chosen before the study, is shown in units where 1,000 is the starting average.

| Group | Scan 1: before | Scan 2: after 6 weeks | Scan 3: 6 weeks after stopping |
| --- | --- | --- | --- |
| Map drawing | 1,000 | 1,020 | 1,008 |
| Comparison | 1,000 | 1,004 | 1,003 |

**Step 1: Find each group's change.** Map drawing: $1020 - 1000 = 20$. Comparison: $1004 - 1000 = 4$.  
*Why:* starting points are subtracted out, so we study change.

**Step 2: Subtract the comparison change.**

$$
\text{extra change} = 20 - 4 = 16 \text{ units} = 1.6\%
$$

*Why:* the 4 units show what can happen without map drawing, for example through scanner differences or ordinary life.

**Step 3: Check the stopping phase.** The extra amount left is $(1008 - 1000) - (1003 - 1000) = 5$ units. So $16 - 5 = 11$ units of the extra change disappeared, about 69%.  
*Why:* this shows a partial reversal, since 5 units remain.

**Step 4: Check rival explanations.** Random assignment makes large prior differences between groups less likely. We would still want to know the group sizes, the spread between people, and whether dropouts differed.  
*Why:* a small average change can arise from measurement noise, especially with few people.

**Step 5: Match the verdict to the measurement.**  
*Supported, if those checks hold:* "Map drawing caused a small average volume increase in this area, which mostly faded after stopping."  
*Not shown:* "new brain cells."  
*Why:* the scan measured estimated volume and did not count cells.

#### Your turn: one step faded

> [!question] Faded Practice  
> *"Memorising routes physically enlarges your brain."* People **chose** whether to join a route-memorising course. Average volume (invented units):
>
> - Course: 2,000 before, 2,030 after
> - Comparison: 2,000 before, 2,024 after
>
> There was no third scan. Calculate the extra change, then write a one-sentence verdict that names the biggest gaps.

> [!check]- Answer & Why  
> **Extra change:** $(2030 - 2000) - (2024 - 2000) = 30 - 24 = 6$ units, or 0.3% of the starting value.
>
> **Verdict:** "Course members' measured volume rose slightly more than the comparison group's, but this does not firmly show that memorising routes caused it."
>
> **Why:** most of the 30-unit rise also appeared without the course. People chose their group, so they may differ in ways that affect change over time. No third scan means we cannot see whether the extra 6 units follow the stopping of practice. We also need to know whether 6 units exceeds ordinary measurement noise.

#### Misconception 1: "Experts have a bigger region, so training grew it"

Imagine a **toy world** where training changes no one's brain:

- Out of 1,000 people, 200 already have a larger region.
- That head start helps: 100 of those 200 become experts.
- Of the other 800, only 100 become experts.

Among the 200 experts, 100 have the larger region (**50%**). Among the 800 non-experts, 100 have it (**12.5%**). Experts look very different, yet **nothing grew**.

This does not show that taxi drivers' or pianists' differences were all present beforehand. It shows that one snapshot cannot decide.

#### Misconception 2: "The scan shows which cells or connections changed"

A voxel about 1 mm on each side of cortex can contain tens of thousands of cells and many millions of synapses. A structural scan summarises such tissue using image signals. It does not resolve each part.

| Possible contributor to a volume change | Can this scan result alone single it out? |
| --- | --- |
| New or enlarged synapses | No |
| Longer or more branched neuron extensions | No |
| Changes in support cells (non-neuron cells) | No |
| Changes in tiny blood vessels | No |
| Shifts in tissue water | No |
| New neurons | No |

These are candidates, **not** a list of things shown to have happened in jugglers or drivers.

Think of a suitcase that gets heavier: weighing it tells you something changed, not what was packed. The comparison has a limit, since a scan estimates volume and tissue signal across many locations rather than weighing anything.

**Also avoid the "one region, one job" leap.** A change linked to route learning does not make the hippocampus a navigation-only module. It also helps form new event memories and works as part of a wider network.

---

### Exit Check (Production & Transfer)

> [!question] Explain the logic  
> Why is scanning the same people before training, after it, and after stopping stronger evidence than comparing experts with novices once? Give one job for **each** of the three scans, and say what a comparison group adds.

> [!check]- Answer & Why
>
> - **Before:** records each person's starting point, so differences that already existed are not mistaken for change.
> - **After:** shows whether those same people changed over the training period.
> - **After stopping:** shows whether the change shrinks when practice ends, which ties it more closely to the timing of practice.
> - **Comparison group:** shows how much change occurs without the training, over the same period.
>
> A one-time comparison cannot tell whether training produced the difference or the difference influenced who became an expert. Three scans are stronger, but not automatically conclusive: group assignment, dropouts, noise and multiple testing still matter.

> [!question] Judge a new claim  
> *"Learning to type builds new brain connections!"* In an invented study, 25 adults who signed up for a typing course were scanned before it, after 8 weeks, and 8 weeks after stopping. Average volume in one hand-movement area, chosen in advance, rose and then partly fell. There was no comparison group.
>
> 1. What does the design support?
> 2. What does it not establish?
> 3. If the volume had **not** fallen after stopping, would that prove typing practice caused no change?

> [!check]- Answer & Why
>
> 1. **Supported:** measured volume in the same people rose and partly fell, in step with the course. This is suggestive evidence of experience-related structural plasticity. Fixed differences between people cannot by themselves explain a change *within* the same people.
> 2. **Not established:** that typing caused it, because there is no comparison group showing what happens across those weeks without the course. "New connections" is also unsupported, since volume does not identify what changed. The result may not apply to people who would not choose such a course.
> 3. **No.** A real change could last longer than 8 weeks, or people might keep typing after the course. Reversal adds support when it happens, but it is not required for experience to have changed something.
>
> **Better headline:** *"Brain-volume measure rises and partly falls around typing course; cause and cell-level changes still uncertain."*

---

### Retention Anchors

**Core primitives**

- **Structural plasticity:** experience-related physical change in brain tissue.
- **Before-and-after design:** the same people, measured over time.
- **Partial reversal without use:** some of the gained change fades after practice stops.

**Causal edges to test**

- Training → tissue change?
- Earlier difference → becoming or remaining an expert?
- Something else over the same period → tissue change?

**Four questions for any headline**

1. Were the same people measured before and after?
2. Was there a comparison group, and how were people assigned?
3. What happened after practice stopped?
4. What did the scan actually measure?

**Boundary conditions**

- A one-time expert difference does not show growth.
- A volume change does not identify cells or connections.
- A group average does not tell you what happened in every person.
- Reversal strengthens a case but does not prove it alone, and its absence does not rule out change.

## Specificity and Transfer: Why Brain Games Disappoint

## Specificity and Transfer: Why Brain Games Disappoint

### Advance Organizer

The last unit showed that practice can go along with measurable brain differences. In the taxi driver and juggler studies, training was linked to changes in particular places, and some of the juggling change faded when practice stopped.

This unit asks how far the **benefit** of practice spreads. If you practice one thing, what else gets better? Brain-training ads depend on the answer. In 2016 the maker of Lumosity agreed to pay $2 million to settle US Federal Trade Commission charges that its advertising was deceptive.

One refresher on fair tests: to say a program **caused** an improvement, you compare it with a control condition, assign people to groups at random, and look for confounds (other differences that could explain the result).

> [!question] Entry Prediction  
> A college student practices repeating back strings of digits. After more than 230 hours, he has gone from about 7 digits to 79.
>
> Now you read him strings of **letters**. About how many can he repeat back: 7, 30 or 70? Commit to a number and a reason.

> [!check]- Answer & Why  
> About **6 or 7**, roughly where an ordinary person is. His enormous gain did not carry over to letters, even though both tasks involve hearing a list and saying it back. The next section shows why.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the runner who remembered digits

This student, known as S.F. in a study by Ericsson, Chase and Faloon (1980), was a keen runner. He learned to hear digits as race times. For example, 3-4-9-2 became "3 minutes 49.2 seconds, a very fast mile."

His method used knowledge about **numbers and running**. Letters gave that method nothing to work with.

Think of daily walks across a meadow. One footpath gets worn clear, the grass just beside it gets a little flattened, and the rest of the field stays as it was.

<!-- tapestry-visual:start id=ch05.it03.v1 -->
![A meadow with one worn footpath, slightly flattened grass along its edges, and tall undisturbed grass across the rest of the field.](Attachments/ch05_it03_v1.jpg)
*Practice wears a path: a big gain on the trained task, some spillover nearby, little or none far away.*
<!-- tapestry-visual:end id=ch05.it03.v1 -->

**How the picture maps:** the worn path is the practiced task, the flattened edge is a closely similar task, and the tall grass is a very different ability.

**Where the picture breaks:** "nearness" between tasks is not physical distance in the brain. It means how many steps and how much knowledge two tasks share. Two tasks can look alike and share little, as digits and letters did for S.F. Also, untouched grass looks like a guarantee of zero effect, while research can only say that far gains are usually small or not detected.

#### Representational: how far from the practice?

| Distance | What it means | S.F.'s case | What to expect |
| --- | --- | --- | --- |
| **Trained task** | The very thing practiced | Repeating digits | Large gain |
| **Near transfer** | A *different but closely similar* task | Another digit memory task where race times still help | Some gain, if the method still fits |
| **Far transfer** | A task or ability that differs a lot | Repeating letters, reasoning, remembering appointments | Little or none |

The middle row is a prediction from how his method worked. The digit and letter results were measured.

#### Abstract: the rule

**Training specificity** means that practice mainly improves what you practiced. **Transfer** is any carry-over to something you did not practice: **near transfer** to closely similar tasks, **far transfer** to clearly different ones.

> Expect the largest gain on the practiced task, less on close relatives, and demand direct evidence for anything farther.

### First-Principles Mechanism & Misconceptions

#### Why would the brain work this way?

1. A task uses a particular set of neurons and connections.
2. Timing-based change strengthens or weakens synapses according to the activity that actually occurs. Structural change can follow repeated use.
3. So the changes should be concentrated in the circuits the practice used.
4. Another task should benefit mainly to the extent that it relies on those same changed circuits, steps and knowledge.

[Inference] Steps 3 and 4 are a reasonable bridge from synapses to behavior. Nobody has traced S.F.'s digit skill synapse by synapse. The firmest evidence for specificity comes from testing behavior.

**"But one region serves many functions. Shouldn't training it help all of them?"** Reuse is real, but a region is not one lump that gets stronger. It holds huge numbers of different connections and works as part of larger networks. Two tasks can both involve a region while depending on different connections within it.

#### Worked example: testing a brain-game claim

> **Ad:** "Play our memory game for four weeks and boost your brainpower!"

The numbers below are invented to show the method. People are randomly assigned to the game, or to spend **equal time** looking up trivia answers online.

| Average score | Game group: before → after | Trivia group: before → after | Extra gain from the game |
| --- | --- | --- | --- |
| The memory game itself | 40 → 70 | 40 → 45 | 30 − 5 = **25** |
| A reasoning test nobody practiced | 50 → 56 | 50 → 55 | 6 − 5 = **1** |

**Step 1: Find the general claim.** "Brainpower" promises far transfer. A higher game score cannot show that.

**Step 2: Check what the control group did.** The trivia group is an **active control group**: it does another activity that takes similar time and effort and can also feel worthwhile. A **passive control group** is simply left alone or put on a waiting list.

**Step 3: Understand why that matters.** Joining a program brings more than the game: regular sessions, effort, a sense of having been trained, and a second try at the same tests. An active control aims to give both groups these things, so that the game is the main difference left.

**Step 4: Subtract.** The game group rose 6 points in reasoning, which sounds good. The trivia group rose 5 without the game. Only about 1 point can be credited to the game, and a gap that small could easily be measurement noise.

**Verdict:** strong gain on the trained task, no convincing evidence of greater brainpower.

#### Faded example: your turn

> [!question] Do chess lessons improve math?  
> Children are randomly assigned to one of three groups (invented numbers). Math scores, before → after:
>
> - Chess lessons: 60 → 68
> - Waiting list: 60 → 62
> - A different after-school games club with equal hours: 60 → 67
>
> 1. The extra gain compared with the waiting list is ___.
> 2. The extra gain compared with the games club is ___.
> 3. Which number better answers "is it **chess** that helps math?" Why?

> [!check]- Answer & Why
>
> 1. $8 - 2 = 6$ points.
> 2. $8 - 7 = 1$ point.
> 3. The games club comparison. Both groups got extra hours, adult contact and a structured activity, so those cannot easily explain a difference between them. Most of the apparent 6-point "chess effect" also appeared without chess.

#### Misconception: "the brain is a muscle"

> [!question] Predict  
> Thousands of adults do online reasoning or memory games for six weeks. Will they beat an active control group on reasoning and memory tests they never practiced?

> [!check]- Refute and Repair  
> **Refute:** Owen and colleagues (2010) analyzed 11,430 people. The training groups improved on the games they practiced. On the unpracticed tests, their gains were not meaningfully larger than those of a control group that looked up answers to obscure questions. This held even for some tests that seemed closely related to the games.
>
> **Repair:** "Exercising memory" is not one thing. You practice particular tasks using particular methods, and the gain mostly stays with them.

**Limits of the rule.** Near transfer can be real and useful. If you want to get better at something, practicing that thing is a sensible choice. Failing to find far transfer also does not prove it can never happen. Critics of the 2010 study, for instance, argued that many participants trained too little.

### Contrasting Cases

The third case below is harder than a typical app ad. A 2026 report followed older adults from a trial called ACTIVE for 20 years, using health insurance records to find dementia diagnoses. One training type was a computer task on spotting and processing visual information shown for shorter and shorter times. Some trainees were also assigned extra "booster" sessions later. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC12884427/)

The headline result was that speed-trained people who got boosters had a lower risk of diagnosed dementia, while speed-trained people without boosters did not. The comparison group received no contact at all. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC12884427/)

| Diagnosed with dementia | Count | Per 1,000 (rounded) |
| --- | --- | --- |
| No training | 239 of 491 | 487 |
| All speed-trained | 223 of 512 | 436 |
| Speed training without boosters | 92 of 201 | 458 |
| Speed training with boosters | 105 of 264 | 398 [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC12884427/) |

Now compare it with two other cases.

|  | A. Times-table drill (non-example) | B. 2010 online games | C. ACTIVE dementia report |
| --- | --- | --- | --- |
| **Claim** | "Drilling makes you faster at times tables" | "Games improve general thinking" | "Speed training lowers dementia risk" |
| **Is it a far claim?** | No | Yes | Yes |
| **Control needed or used** | A fair comparison is still needed | Active | No contact (passive) |
| **Far outcome tested?** | Not needed for this claim | Yes | Yes |
| **Verdict** | Specific claim, very plausible | Far transfer not found | **Plausible but unproven** |

Case C deserves interest: people were randomly assigned to training types, and the outcome is very far from the screen task. Its caution flags are these:

- The control group was passive, so the task itself is not isolated from the experience of taking part.
- The speed group **as a whole** did not differ clearly from controls. The clearer result is in a smaller subgroup.
- Only people who finished at least 8 of the 10 first sessions could be assigned boosters. The no-training group had no such filter, so the 398 versus 487 comparison may mix training with differences in who sticks with a program. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC12884427/)
- Boosted versus unboosted eligible trainees is the fairer comparison, and there the advantage was borderline. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC12884427/)

A fair downgrade is: "one kind of speed training, with boosters, was linked to fewer dementia diagnoses in one trial." It does not show that brain games in general prevent dementia.

```mermaid
flowchart TD
    A["Claim: practice improves a general ability"] --> B{"Randomly assigned groups?"}
    B -- No --> C["Cause not shown"]
    B -- Yes --> D{"Active control group?"}
    D -- No --> E["Taking part may explain some or all of it"]
    D -- Yes --> F{"Gain on a far-transfer test?"}
    F -- No --> G["At most trained or near gains"]
    F -- Yes --> H["Real evidence: now look for repeat studies"]
```

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Using synapses and circuits, explain why practice tends to have specific effects.

> [!check]- Answer & Why  
> Synapses change according to the activity that occurs, so change should concentrate in the circuits a task uses. Other tasks benefit mainly if they rely on the same circuits, steps or knowledge. This is a well-grounded explanation, but the step from synapses to behavior is partly inference. The behavioral tests are the direct evidence.

> [!question] 2. Discrimination  
> Someone practices one video puzzle game for a month. Label each outcome as trained, near or far:  
> (a) score on that puzzle, (b) score on a similar puzzle with new shapes, (c) remembering to take medicine.

> [!check]- Answer & Why  
> (a) **Trained:** the identical task. (b) **Near:** a new task that shares most of the steps. (c) **Far:** a different activity in daily life. A gain on (a) or (b) cannot stand in for a test of (c).

> [!question] 3. Unseen claim  
> "Brain scans prove it: our app lights up the memory center! After 8 weeks, users were 40% better at the app's recall game than people on a waiting list. Never forget a name again!" Give your verdict and at least three reasons.

> [!check]- Answer & Why  
> The promise about names is **unproven**.
>
> - The 40% is on the app's own game, which is the trained task. Names in real life were never tested.
> - A waiting list is a passive control, so taking part in a program is mixed in with the app itself.
> - "Lights up" in an fMRI scan means a difference in a blood-flow signal between conditions. It is not a direct recording of neurons firing.
> - Activity in a region linked to memory does not show that memory improved. That would be reasoning backward from activity to an ability.
>
> What would help: random assignment, an active control, and a test of learning new people's names, ideally weeks later.

> [!question] 4. Spiral link  
> In the mirror-drawing case, H.M. improved over days without remembering that he had practiced. (a) What did this show about memory? (b) Could it show that mirror drawing improved his general abilities? (c) What would a fair test of that idea need in people who can be studied in groups?

> [!check]- Answer & Why  
> (a) Skill memory can build even when forming new event memories is badly impaired. (b) No. The measured improvement was on the practiced skill, so it says nothing about other abilities. (c) Random assignment to mirror drawing or an equally demanding activity, then a test of an ability very unlike mirror drawing. Comparing against an active control guards against crediting drawing with gains that came from simply taking part.

### Retention Anchors

**Primitives**

- **Training specificity:** practice mainly improves what was practiced.
- **Near and far transfer:** carry-over to close relatives versus clearly different abilities.
- **Active control group:** a comparison group doing a similarly demanding alternative.

**Causal edges**

- Practice → activity in particular circuits → changes concentrated there [partly inferred] → gains mainly on tasks that share them.
- Passive control → experience of taking part left unmatched → the program's specific effect can be overstated.

**Refuted and repaired**

- ✗ "Memory games make you smarter, like building a muscle." → You get better mainly at the games and what closely resembles them.
- ✗ "My game score rose, so my thinking improved." → Test something you did not practice, against an active control.
- ✗ "The scan lit up, so it works." → A blood-flow difference is not a test of ability.

**One question to carry:** *Better at what, compared with whom?*

## Windows and Gates: When Change Comes Easily

## Windows and Gates: When Change Comes Easily

### Advance Organizer

You have seen **how** a connection can change ([[ch05.it01]], Connections That Strengthen and Weaken) and **what** training tends to improve ([[ch05.it03]]: mostly the trained skill, rarely distant ones). This unit asks **when** change comes easily, and what has to be true for it to last.

It helps you judge two popular claims:

- "Adults can't learn that."
- "Your brain is plastic, so you can rewire anything, fast."

(**Plastic** here means "able to change with experience.")

Two refreshers will be useful. In [[ch03.it05]], you weighed rival explanations for why sleep matters to memory. In [[ch03.it04]], a fast learner (the hippocampus) worked with a slow one (the cortex).

> [!question] Entry Prediction  
> An adult barn owl wears **prism glasses**, which bend light so that everything appears shifted to one side. Two groups of adult owls wear the same glasses for the same number of weeks. One group is handed dead mice. The other must hunt live mice.
>
> Which do you expect?
>
> - (a) Neither adjusts, because adult wiring is fixed.
> - (b) Both adjust equally, because they wore the same glasses.
> - (c) The hunters adjust more.
>
> Commit to one, and say why.

> [!check]- Answer & Why  
> **(c).** The glasses were the same, but what the owls had to *do* with what they saw and heard was different. Adult wiring could still change, and it changed much more when the information mattered for action. If you chose (b), you assumed that exposure alone sets the amount of change. This unit shows why that is incomplete.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the owl and the shifted world

An owl locates a mouse by both sight and sound. Its brain holds a **sound map**: neighboring neurons respond to sounds from neighboring places. This map is normally lined up with vision.

Prisms break that line-up. The mouse *sounds* as if it is in one place but *looks* as if it is in another.

**Figure (svg_diagram): prisms shift sight but not sound**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 260" width="100%" style="max-width:440px" role="img" aria-label="An owl hears a mouse straight ahead but sees it shifted to the right through prism glasses.">  
<title>Prisms shift sight but not sound (svg_diagram)</title>  
<line x1="220" y1="190" x2="220" y2="66" stroke="currentColor" stroke-width="2" />  
<line x1="232" y1="194" x2="335" y2="75" stroke="currentColor" stroke-width="2" stroke-dasharray="7 5" />  
<path d="M222 122 Q 258 106 292 125" fill="none" stroke="currentColor" stroke-width="1.5" />  
<text x="256" y="104" text-anchor="middle" font-size="13" fill="currentColor">shift</text>  
<circle cx="220" cy="55" r="9" fill="currentColor" />  
<circle cx="343" cy="65" r="9" fill="none" stroke="currentColor" stroke-width="2" stroke-dasharray="4 3" />  
<text x="204" y="44" text-anchor="end" font-size="13" fill="currentColor">Real mouse (heard)</text>  
<text x="343" y="40" text-anchor="middle" font-size="13" fill="currentColor">Apparent mouse (seen)</text>  
<circle cx="220" cy="213" r="23" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="212" cy="208" r="5" fill="currentColor" />  
<circle cx="228" cy="208" r="5" fill="currentColor" />  
<text x="220" y="254" text-anchor="middle" font-size="13" fill="currentColor">Owl wearing prisms</text>  
</svg>

Researchers can track whether the sound map shifts to match the new view. Across several studies from Eric Knudsen's laboratory, the pattern was this:

| Owl and situation | How much the sound map adjusted |
| --- | --- |
| Young owl, one large shift | A lot |
| Adult owl, one large shift | Little |
| Adult owl, shift built up in small steps | Considerably more |
| Adult owl, hunting live prey (vs. handed dead prey) | Several times more than the handed-prey adults |

Read the table twice. Down the first two rows, **age matters**. Down the last two, **adults are still changeable, and the conditions matter**. Adults generally still fell short of young owls.

#### Representational: what stands between experience and lasting change

```mermaid
flowchart TD
    A["Experience drives a circuit"] --> B["Connections get a chance to strengthen or weaken"]
    W["How open the circuit is: age and built-in brakes"] --> B
    C["Engagement: the input matters for what you are doing"] --> D["Chemical signals released across wide areas"]
    B --> G{"Gate: is this marked for keeping?"}
    C --> G
    D --> G
    G -->|"weakly"| F["Little lasting change"]
    G -->|"strongly"| E["Change is started"]
    E --> S["Gate: sleep and time help it consolidate"]
    S --> L["Lasting change"]
```

#### Abstract: the invariant rule

Three ideas carry this unit.

1. A **sensitive period** is a stretch of development when experience has an unusually large effect on a *particular* circuit. The same experience later has less effect. Different abilities have different periods.
2. **Adult plasticity** is real but limited. It is often smaller, slower, and more dependent on conditions.
3. **Gating** means that activity alone does not settle what changes. Attention (engagement with the input), chemical signals, and sleep affect whether a change is started and kept.

The rule: **lasting change is likely when relevant activity reaches a circuit that is open enough, the gates favor keeping it, and there is time to consolidate.**

This is a checklist, not an equation. A gate works more like a dimmer than an on/off switch, and the gates influence one another.

### First-Principles Mechanism & Misconceptions

#### Why do windows exist, and why do they narrow?

Early in life, circuits are still being set up. The brain cannot know in advance exactly how far apart your eyes will be or which speech sounds you will hear, so experience does some of the fine-tuning.

Later, brakes build up. One is a mesh-like coating that forms around certain neurons and holds their connections more stably. In adult rats, dissolving this mesh restored some youthful plasticity in the visual system. So the adult limit is partly an **active restraint**.

Why restrain change at all? `[Inference]` A circuit that rewrote itself with every new input would keep overwriting what it had learned. You met this problem as catastrophic interference in [[ch03.it04]]. Stability is the price of keeping skills, and reduced flexibility is part of that price.

#### Gate 1: Attention

Monkeys were trained to tell apart tones of slightly different pitch. The area of auditory cortex responding to the trained pitches grew. Other monkeys heard such tones while busy with a *touch* task, and their auditory cortex showed no comparable change.

**Why this is informative:** sound reached both groups' ears. What differed was whether the sound mattered to the task.

#### Gate 2: Chemical signals

Deep under the front of the brain is a small cluster of cells that releases **acetylcholine**, a chemical messenger, across much of the cortex. Researchers played rats a tone and electrically stimulated this cluster at the same moment, many times over several weeks. The cortex's map for that tone expanded greatly. The tone without stimulation did not do this.

This extends [[ch05.it01]]. Well-timed activity gives a connection the *chance* to change, and a widely broadcast signal affects whether the chance is taken. The broadcast is wide, but change depends on which circuits are active then.

#### Gate 3: Sleep

Young kittens had one eye covered for six hours, during the sensitive period for vision. Some were then allowed to sleep in the dark, and others were kept awake in the dark. The sleepers ended with roughly twice the change in visual cortex seen right after the covering. The kittens kept awake did not gain that extra change.

Both groups sat in the dark, so new sights cannot easily explain the difference. This addresses the interference rival from [[ch03.it05]]. Stress from being kept awake is harder to rule out completely.

#### Boundary conditions

- These gate experiments used animals. Applying the general principle to people is reasonable, but the sizes of the effects do not carry over. `[Inference]`
- Engagement helps strongly, but it is not an absolute requirement. Some learning happens through mere exposure, especially early in life.
- Sleep can help keep and reorganize what was experienced. It does not deliver a new skill you never encountered.
- The rat experiment used electrodes. It tells you nothing about whether a food, supplement, or app can open the same gate.

#### Misconception 1: "After childhood, the wiring is fixed"

> [!question] Predict  
> If this were true, what should happen when adults spend years memorizing a huge city street network?

> [!check]- Answer & Why  
> **Refute:** A fixed brain predicts no learning-related change. London taxi trainees studied the city's streets for three to four years. Those who qualified showed an increase in gray matter (tissue rich in cell bodies and connections) in part of the hippocampus. Comparison adults did not. Adult owls also adjusted under the right conditions.
>
> **Repair:** Adult wiring remains changeable. What declines is how easily and how far *some* circuits change. Note the limit of this design: trainees were not randomly assigned to qualify.

#### Misconception 2: "Plasticity means anyone can rewire anything quickly"

> [!question] Predict  
> A child is born with dense cataracts (cloudy lenses) in both eyes, which are removed years later. An adult with previously normal sight develops cataracts and has them removed. Who is more likely to end up with sharp vision, and why?

> [!check]- Answer & Why  
> **The adult.** The adult's visual circuits were built using clear input, so restoring the input largely restores sight. The child's circuits missed that input during a sensitive period.
>
> **Refute:** If plasticity were unlimited, the child would simply catch up. Fine detail usually remains below typical.
>
> **Repair:** The child often still gains a great deal of useful vision, even after late surgery. So "nothing can change" is wrong too. The accurate verdict is **real but incomplete**.

### Worked Example: "Adults can't learn to hear new speech sounds"

Babies in the first year become tuned to the sound differences that matter in the language around them. Japanese does not separate English "r" and "l" the way English does, and many adult Japanese speakers find the pair hard. Does that mean the door is shut?

**Step 1. Name the exact ability.**  
Telling "r" from "l" by ear. *Why:* windows belong to particular abilities, so "language learning" is too broad to judge.

**Step 2. Check for a window.**  
There is good evidence that early experience tunes speech-sound hearing. *Why:* this makes adult difficulty plausible.

**Step 3. Check whether adults changed with training.**  
Yes. Studies that had adults repeatedly identify these sounds, from several speakers, with feedback, found lasting improvement. *Why:* this directly contradicts "can't."

**Step 4. Ask how much, compared with what.**  
Here are **made-up round numbers** to show the method. Scores are correct answers out of 100.

| Group | Before | After |
| --- | --- | --- |
| Trained adults | 65 | 80 |
| Active control (different training) | 65 | 67 |
| Native listeners (benchmark) | 99 | 99 |

The gain beyond the control is $(80-65)-(67-65)=13$ points. The starting gap from native listeners was $99-65=34$ points.

$$
\frac{13}{34}\approx 38\%
$$

*Why:* the control removes gains from retaking the test, and the benchmark shows how much distance remains.

**Step 5. Give a verdict.**  
"Can't" is overstated. In this example, training produced real change but closed well under half the gap.

### Faded Example: your turn

**Claim:** "Play Mandarin tones in the background while you answer email. Your plastic brain will absorb them."

(Mandarin **tones** are pitch patterns that change a word's meaning.)

**Step 1. Ability:** telling Mandarin tones apart by ear.

**Step 2. Window:** early experience matters for speech sounds, but adults can improve with training.

> [!question] Complete Steps 3 to 5  
> **Step 3:** Which gate is the weak point, and which experiment shows why?  
> **Step 4:** What comparison would you demand?  
> **Step 5:** What is your verdict?

> [!check]- Answer & Why  
> **Step 3:** Attention. The tones are not being used for anything. The monkeys that heard tones while doing a touch task showed no comparable auditory change.
>
> **Step 4:** Randomly assign adults to background tones, active tone training, or other background audio. Test all of them before and after on new speakers. This separates the product's effect from test practice and shows how it compares with engaged training.
>
> **Step 5:** *Unproven as advertised, and likely much weaker than engaged practice.* Do not say "impossible," because mere exposure can produce some learning.

### Contrasting Cases

| Case | What it shows | Deciding feature |
| --- | --- | --- |
| One eye covered in a young cat vs. an adult cat | **Sensitive period** | The same closure has a large, lasting effect early and much less later |
| Adult learning city streets over years | **Adult plasticity** | Real change, built slowly with heavy use |
| Same tones, used in a task vs. ignored | **Gating** | Similar input, different relevance |
| Learning new words at age 60 (**non-example** of a closing window) | Vocabulary keeps growing across adulthood | Finding something effortful does not show that a window has shut |
| One relaxed evening of videos "permanently rewires" you (**non-example** of supported plasticity) | An overstated claim | No engagement test, no follow-up, no comparison |

Notice that "hard for adults" has several possible explanations: a narrowed window, too little practice time, weak engagement, or interference from older habits. Difficulty alone does not tell you which.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Name the three gates. For each, say what comparison shows that activity or experience alone was not the whole story.

> [!check]- Answer & Why
>
> - **Attention:** tones used in a task vs. tones heard during a touch task.
> - **Chemical signals:** tone paired with stimulation of the acetylcholine-releasing cluster vs. tone without it.
> - **Sleep:** sleep vs. wake in the dark after the same eye covering.
>
> Each holds the earlier experience roughly constant and varies something else. That is why a difference in change points to the gate. All three are animal studies, so treat human effect sizes as open.

> [!question] 2. Discrimination  
> Which statement is best supported?
>
> - (a) A sensitive period means that nothing can be learned after it ends.
> - (b) Adults and children change equally if adults try hard enough.
> - (c) For some abilities, early experience has an outsized effect, while adults can often still improve, sometimes only partially.
> - (d) Sleep makes any experience permanent.

> [!check]- Answer & Why  
> **(c).** It states both the age difference and the remaining capacity. (a) ignores adult training gains. (b) ignores that effort does not remove every built-in limit. (d) turns a helper of consolidation into a guarantee.

> [!question] 3. Novel transfer  
> Headline: **"Brain scans show a one-hour app session gives 60-year-olds the plasticity of a child."** The study scanned ten adults using the app. Areas that are also active in children during learning "lit up." Judge it.

> [!check]- Answer & Why  
> **Not supported.**
>
> - **Claim-measurement gap:** plasticity concerns how much a circuit or ability changes with experience. A one-time activation map does not measure that.
> - **Measurement limit:** fMRI tracks a blood-flow response related to neural activity. It does not directly record firing or connection strength.
> - **Reverse inference:** an area being active does not show that a childlike learning state is present, because regions serve more than one function.
> - **Design:** ten people, no control group, no follow-up, and no direct comparison of learning in children and these adults.
>
> A better test would randomly assign many older adults to the app or an active control, measure a named ability before, after, and months later, and compare learning rates with children if the headline insists on that claim.

> [!question] 4. Spiral link  
> A friend crams 200 new foreign words in one night, skips sleep, and says, "My brain is plastic, so they're wired in now." Use the fast and slow learners, plus connection change, to respond.

> [!check]- Answer & Why  
> Some words may be recalled the next day, since the fast learner (hippocampus) can take in new material quickly. But "wired in" overstates it. Slower integration into the cortex takes time, and sleep appears to help consolidation. A connection strengthened in the moment ([[ch05.it01]]) is not guaranteed to stay strengthened. Skipping sleep also tends to impair taking in new material afterward. The friend should test recall days later instead of assuming.

### Retention Anchors

**Primitives**

- **Sensitive period:** experience has an unusually large effect on a particular circuit.
- **Adult plasticity:** real, often slower or partial, and dependent on conditions.
- **Gates:** attention, chemical signals, and sleep affect what change is kept.

**Causal edges**

- Maturing brakes → more stability, less easy change.
- Engagement → favorable chemical signaling and a better chance of change.
- Sleep and time → support consolidation.
- Missed early input → some abilities may remain incomplete.

**Refuted**

- ~~Adult wiring is fixed.~~ Adults change, as taxi trainees, trained listeners, and hunting owls show.
- ~~Anything can be rewired quickly at any age.~~ Windows, gates, and time set limits.

**One-line test for any claim:** *Which ability, what window, which gates, how much, how fast, and compared with what?*

Next, in [[ch05.it05]], you will use that test to audit a "Rewire Your Brain" program.

## Audit a 'Rewire Your Brain' Program

## Audit a 'Rewire Your Brain' Program

### Advance Organizer

**Goal.** Given a program you have never seen that promises to "rewire your brain," decide which of its promises the evidence supports.

**Two refreshers**

- **Windows and gates:** change comes more easily at some ages and under some conditions (attention, sleep, chemical signals), and adults can still change, within limits.
- **Sleep gadget audit:** a device that shifts a sleep measurement has not thereby shown that you remember or perform better.

**When to use this procedure.** Use it when something asks for your time or money and promises a benefit *because it changes your brain*: an app, a course, a training game, a study method or a school program.

**The one idea to hold.** "Changes the brain" is not the same as "benefits you." Any experience you later remember has changed something in your brain, including reading a cereal box or practicing a piano passage with the wrong fingering. The change may be useful, useless or unwanted.

> [!question] Entry Prediction  
> Adults practiced three-ball juggling for 3 months. Brain scans before and after showed an increase in grey matter (tissue rich in neuron cell bodies and synapses) in areas that help process visual motion.
>
> An ad then says: "Science shows juggling rewires your brain, so it will make you a better student."
>
> Does the study support the ad? What is missing?

> [!check]- Answer & Why  
> **No.** The study (Draganski and colleagues, 2004) supports "practicing juggling went along with a measurable change in brain structure." It did not test school performance at all.
>
> - The scan measured **tissue**, not grades.
> - The ad jumped from the practiced skill (juggling) to a very distant one (studying), which is a **far transfer** claim.
> - The grey matter increase partly reversed after 3 months without practice, so the change was not necessarily permanent.
>
> The tempting naive step is "the brain changed, so something good happened to me in general."

### Conceptual Why + Worked Example

#### Start with two concrete cases

**A lesion case.** A man known as H.M. lost most of the hippocampus on both sides through surgery and could no longer form lasting new memories of events. Yet when he practiced tracing a star while seeing his hand only in a mirror, he improved over three days, without remembering that he had practiced.

His skill memory could grow while his event memory could not. "Memory" is not one muscle, so practicing one kind of task gives you no guarantee about another. This does not mean each ability sits alone in its own brain module. Systems are specialized but work together, and one region can serve many functions.

**A brain-game study.** In a 2010 online study by Owen and colleagues, 11,430 people took part, and those assigned to train on reasoning and other mental games for six weeks got better at the games they practiced. They did not get meaningfully better on general tests, even ones that seemed closely related.

#### The picture to keep

===TAPESTRY_VISUAL placeholder===

```mermaid
flowchart LR
    P["Practice"] -->|"very likely"| C["Brain changes"]
    P -->|"likely"| T["Better at the practiced task"]
    T -->|"sometimes"| N["Better at similar tasks (near transfer)"]
    N -->|"much harder to show"| F["Better at distant things (far transfer)"]
    C -.->|"a scan shows this, not the benefit"| Q["Does it help your real goal? Must be tested"]
```

The dotted arrow is where misleading advertising lives. A scan can show that *something* differs. Only a test of the promised ability can show that you benefit.

#### The contrast case: spaced retrieval practice

Not every brain-related learning claim is hype. **Spaced retrieval practice** is a well-supported method with two parts:

- **Retrieval:** close the book and pull the answer out of your own memory, then check it.
- **Spaced:** come back on later days instead of doing everything in one sitting.

In one experiment (Roediger and Karpicke, 2006), college students read a short passage, then either read it again or tried to recall it from memory.

| Tested after | Reread: ideas recalled per 100 | Recalled from memory: per 100 |
| --- | --- | --- |
| 5 minutes | 81 | 75 |
| 2 days | 54 | 68 |
| 1 week | 42 | 56 |

Rereading looked better after 5 minutes and worse days later. That experiment tested the *retrieval* part. Many other studies support the *spacing* part: spreading study out usually improves long-term memory compared with cramming the same material.

Notice what the claim is: **you will remember the material you practiced for longer.** It does not claim to raise your general intelligence, and it needs no brain scan to be believed, because the promised outcome was measured directly.

#### The procedure

| Step | Ask | Why this step works |
| --- | --- | --- |
| 1. **Split** | What is the brain claim, and what is each benefit claim? | Evidence for one is not evidence for the other. |
| 2. **Practiced** | What does the user actually *do*? | Training tends to be specific, so the activity predicts the likely gain better than the label does. |
| 3. **Transfer** | Where is the benefit promised: same task, similar task or distant goal? Was it measured there, with random assignment and an active control? | Practice on a test raises scores on that test. An **active control** (a group doing something comparably demanding for the same time) shows whether *this* activity adds anything. |
| 4. **Dose and timeline** | How many minutes, over how long? When was the benefit tested? Does it fade? | A small amount of practice is unlikely to remake a broad ability, and an immediate gain may not last. |
| 5. **Contrast** | What would spaced self-testing on your real goal achieve with the same minutes? | A program must be worth more than the best simple use of that time. |
| 6. **Verdict** | Rate **each** promise separately. | One program can mix a sound claim with an inflated one. |

Here "dose" simply means the amount of practice.

```mermaid
flowchart TD
    A["One benefit promise"] --> B{"Was that benefit itself measured?"}
    B -->|"No"| C{"Do the activity and dose make it believable?"}
    C -->|"Yes"| U["Plausible but unproven"]
    C -->|"No"| X["Not supported"]
    B -->|"Yes"| D{"Random assignment and active control?"}
    D -->|"No"| U
    D -->|"Yes"| E{"Gain present at a useful delay?"}
    E -->|"Yes"| S["Supported, for these people, this task and this dose"]
    E -->|"No"| X
```

#### Worked example (an invented program)

> **NeuroForge: Rewire your brain in 14 days!** Just 10 minutes a day of our shape-matching game. fMRI shows your neurons firing harder in the memory center. Users improved 40% on our memory score. Get better grades in every subject!
>
> *Fine print: 40 volunteers, scores before and after, no comparison group.*

**Step 1: Split.** There are three promises: (a) your brain changes in a "memory center," (b) your memory improves, and (c) your grades improve in every subject.

*About the fMRI line.* fMRI does not record neurons firing. It measures the BOLD signal, a delayed change in blood oxygen that follows neural activity and reflects incoming signals and local processing more than output firing. Also, "memory center" oversimplifies: the hippocampus matters for memory but does not do it alone. More activation is not automatically better either, since it could reflect greater effort.

**Step 2: Practiced.** Users match shapes on a screen. They do not practice recalling course material.

**Step 3: Transfer.** The 40% is a gain on the game's own score, for example from 50 points to 70:

$$
\frac{70 - 50}{50} = 40\%
$$

With no comparison group, repeating the test is enough to explain some or all of the rise. Grades were never measured, and they are a far transfer target.

**Step 4: Dose and timeline.** The total is $10 \times 14 = 140$ minutes, a little over 2 hours. That is ample for getting better at one game and very thin for "every subject." No later follow-up is reported.

**Step 5: Contrast.** The same 140 minutes could go into closed-book questions on your actual courses, spread over the 14 days. That practices the very material you will be graded on.

**Step 6: Verdict.**

| Promise | Verdict | Reason |
| --- | --- | --- |
| Brain changes | Possible, but not informative | No comparison group, and a change is not a benefit |
| Better on the game | Plausible but unproven as an effect of the program | Scores rose, without a fair comparison |
| Better memory in general | Not supported | Only the trained game was measured |
| Better grades everywhere | Not supported | Never measured, far transfer, small dose |

The **promised** effect (better grades) is far bigger than the **demonstrated** one (a higher game score).

### Faded Example

> **WordWeave: Rewire your brain for genius!** Flashcards make you recall Spanish words, then bring them back after 1, 3 and 7 days. 15 minutes a day, 5 days a week, for 4 weeks. In a study, 200 adults were randomly assigned to WordWeave or to rereading the same word list for the same time. One month after training ended, WordWeave users recalled 62 of every 100 words and rereaders recalled 45. "Makes your whole mind sharper."

Steps 1 and 2 are done for you.

- **Step 1: Split.** (a) "Rewires your brain," (b) you remember these Spanish words better, (c) your whole mind gets sharper.
- **Step 2: Practiced.** Recalling Spanish words from memory, with returns on later days.

> [!question] Complete Steps 3 to 6  
> 3. **Transfer:** Which promise was measured, and was the comparison fair?  
> 4. **Dose and timeline:** How many total minutes? Was the test delayed?  
> 5. **Contrast:** How does this relate to spaced self-testing?  
> 6. **Verdict:** Rate promises (b) and (c), and say what "rewires your brain" adds.

> [!check]- Answer & Why  
> 3. **Transfer:** Only (b) was measured. The comparison was fair in key ways: random assignment, and an active control using the same words for the same time. Promise (c) is far transfer and was not tested.  
> 4. **Dose and timeline:** $15 \times 5 \times 4 = 300$ minutes. The test came one month after training ended, which is a useful delay. The difference is $62 - 45 = 17$ more words per 100.  
> 5. **Contrast:** The program *is* spaced self-testing. Its sound core is a method you could also run with paper cards.  
> 6. **Verdict:**
>
> - (b) **Supported** for adults like these, for these words, at this dose and delay.
> - (c) **Not supported.** Nothing outside the word list was measured.
> - "Rewires your brain" adds nothing to the decision. Learning any word involves brain change, including learning it by rereading.
>
> **Why this matters:** rejecting the whole program because of the "genius" slogan would throw away a real benefit. Accepting the whole program because one part works would swallow an untested claim.

### Boundary Conditions & Failure Modes

| Situation | How the procedure can mislead | Adjustment |
| --- | --- | --- |
| The practiced task *is* your goal (you want to juggle) | Demanding far transfer would be beside the point | Judge gains on that task. |
| The goal is a physical skill | Flashcards are a poor comparison | Compare with spaced practice of the skill itself. |
| The study is small | "No benefit found" may reflect too little data | Say "unproven," not "proven useless." |
| The test came minutes after training | Early winners can lose later, as rereading did above | Ask for a delayed test. |
| The result is a group average | You may respond more or less than average | Do not promise an individual result. |
| Recovery after brain injury | Reorganization can matter, but a scan change still does not show regained function | Require a measure of daily abilities. |
| Using spaced retrieval | Recalling wrong answers without checking can leave errors in place, and gains on new kinds of questions are less certain | Check answers, and do not assume far transfer. |

**Timeline and sleep.** Spacing across days places nights of sleep between sessions. Recall the earlier debate: sleep may shield memories from interference, actively strengthen them, or both. Sleep is a plausible contributor to the benefit of spacing, but this does not establish that it is the whole explanation. [Inference]

**Limits of the audit.** It judges whether benefits are supported. It does not by itself judge safety, price or whether you will enjoy the activity enough to keep doing it.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> An invented ad: "**SlumberLingo** rewires your brain while you sleep. Play our audio all night and learn Spanish from zero. EEG proves it: 30 users showed bigger slow waves (the large, slow brain rhythms of deep sleep) on audio nights."
>
> Run all six steps and give a verdict on each promise.

> [!check]- Answer & Why
>
> 1. **Split:** (a) the audio changes sleep brain rhythms, (b) you learn Spanish from zero.
> 2. **Practiced:** Nothing is actively practiced. Sounds are played to a sleeping person.
> 3. **Transfer:** The EEG measured brain rhythms. No Spanish test is reported, and no fair comparison is described.
> 4. **Dose and timeline:** Long listening hours are not the same as learning. No delayed test exists. Loud or frequent sounds might also disturb sleep, which would need checking.
> 5. **Contrast:** Spaced self-testing while awake, followed by normal sleep, directly practices the words.
> 6. **Verdict:**
>    - (a) **Plausible but unproven**, since 30 users with no described fair comparison is thin.
>    - (b) **Not supported.**
>
> **Why:** targeted memory reactivation experiments replay cues during sleep for things **learned beforehand**, and the cued items are often remembered somewhat better than uncued ones. That is strengthening old learning. Evidence for acquiring new knowledge during sleep is weak and limited, nowhere near learning a language from zero.

> [!question] Transfer Case  
> An invented course says: "London taxi drivers who mastered the city's streets showed growth in part of the hippocampus. Our 2-week map-memorizing course rewires yours the same way and boosts your whole memory."
>
> Assume the taxi finding is real. What can you conclude about the course?

> [!check]- Answer & Why  
> **The course's claims are not supported by that finding.**
>
> - **Split:** growth in a brain region and "better whole memory" are different claims.
> - **Practiced:** the drivers learned a huge street network for real navigation.
> - **Transfer:** knowing London better does not show better memory for names, lectures or shopping lists. In some studies, taxi drivers did *worse* than comparison groups on certain other visual memory tests.
> - **Dose and timeline:** qualifying typically took about 3 to 4 years, not 2 weeks. The result cannot be shrunk to fit a short course.
> - **Contrast:** for a specific memory goal, spaced self-testing on that material is the better-supported choice.
>
> **Why:** a real study of a different dose and a different outcome is borrowed evidence. The course itself needs a randomized comparison with an active control and a delayed test of the abilities it promises. If it only claimed "you will learn this map," that would be far more plausible.

### Retention Anchors

**Decision triggers**

| When you see... | Ask... |
| --- | --- |
| "Rewires your brain" | Rewired to do *what*, and was that tested? |
| A colorful scan | What was measured, compared with what? |
| "Improved 40%" | On which task, against which group? |
| "Boosts memory, focus, grades" | Which of these was actually measured? |
| "In just days" | What total dose, and what delayed result? |

**Invariants**

- Brain change is not the same as personal benefit.
- Gains are most likely on what you practice, and become harder to show the farther the goal is from it.
- A verdict belongs to one promise, for certain people, at a certain dose and delay.
- A sound method stays sound even when someone advertises it with hype.

**Common error traps**

- "The scan changed, so it helps me."
- "It is marketed with brain words, so it must be useless."
- "The region lit up, so that region does the whole job."
- "fMRI saw the neurons fire."
- "It worked after 5 minutes, so it will work next month."

**Three words to carry:** *Practiced? Transferred? Realistic?* Then ask whether spaced self-testing would serve the goal better.

## Chapter 5 Synthesis: Plasticity: What Experience Can and Cannot Rewire

**The chapter in one sentence:** Experience can change the brain, but the change depends on timing and conditions, and a visible change does not by itself show a useful benefit.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    E["Experience or practice"] --> A["Activity in particular circuits"]
    W["Age and sensitive periods"] -->|"set how easily circuits change"| C
    A --> C["Connections strengthen (LTP) or weaken (LTD), depending partly on spike timing"]
    G["Gates: attention, chemical signals, sleep"] -->|"affect what change is kept"| C
    C -.->|"partly inferred"| S["Changes concentrated in the circuits used"]
    S --> P["Gains on the practiced task"]
    P -->|"often"| N["Near transfer: closely related tasks"]
    P -.->|"harder to show"| F["Far transfer: clearly different abilities"]
    E -->|"training studies measure"| V["Tissue changes visible on scans"]
    C -.->|"may contribute; the scan cannot tell"| V
    X["Practice stops"] -->|"some gained change may fade"| V
    T["Fair test: before and after, active control, delayed follow-up"] -->|"checks the claimed benefit"| N
    T --> F
```

Solid arrows show the main relationships. Dotted arrows mark links that are inferred, uncertain or harder to demonstrate.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure mode |
| --- | --- | --- | --- |
| **A: LTP** vs **B: LTD** | A connection shows a lasting *increase* in strength | A connection shows a lasting *decrease* in strength | Reading LTP as "good" and LTD as "bad" |
| **A: Connection change** vs **B: Structural change on a scan** | Strength at particular connections was measured | Tissue measures, such as gray matter volume, were compared over time | Saying a bigger volume proves stronger or new connections |
| **A: One-time expert comparison** vs **B: Before-and-after study** | You want to describe how experts and others differ | You want to know whether people changed during training | Saying training caused a difference that may have existed beforehand |
| **A: Near transfer** vs **B: Far transfer** | The new task closely resembles the practiced one | The new task draws on a clearly different ability or setting | Treating success on a similar game as better everyday thinking |
| **A: Passive control** vs **B: Active control** | You only need to know what happens without the program | You want to test what the program adds beyond taking part in a demanding activity | Giving the program credit for expectation or general engagement |
| **A: Sensitive period** vs **B: Adult plasticity** | Experience has an unusually large effect on a circuit during a certain window | Change happens later, often more slowly or partially | Turning "harder" into "impossible", or "possible" into "unlimited" |
| **A: Brain activity difference** vs **B: Ability gain** | A scan signal differs between conditions or times | Performance on a test improves | Treating a colorful scan as proof of benefit |

### Interleaved Practice Set

All scenarios below are invented for practice. Answer each one before opening the check.

> [!question] Problem 1: The violin headline  
> Researchers scan 30 violinists and 30 non-musicians once. On average, the violinists have more gray matter in a movement-related area. A headline says, "Violin lessons grow new brain cells and make you better at math."
>
> Find three gaps between the study and the headline.

> [!check]- Answer & Why
>
> 1. **Growth was not shown.** One scan cannot tell whether lessons changed the area or whether earlier differences affected who became a violinist.
> 2. **New cells were not shown.** A volume difference does not identify which cells or connections differ.
> 3. **Math was not measured.** It would also be far transfer, which is harder to show.
>
> A stronger study would randomly assign beginners to violin or an equally demanding activity, then test and scan them before, after and again later.

> [!question] Problem 2: The study headset  
> Neuron A has an excitatory connection to neuron B. In an experiment, A repeatedly fires just *after* B. A headset seller says, "Neurons active around the same time always wire together, so our device locks in whatever you study."
>
> What would you expect at the A-to-B connection, and what is wrong with the sales claim?

> [!check]- Answer & Why  
> The A-to-B connection would **tend to weaken** (LTD), because the sender fires just after the receiver.
>
> The claim ignores connection, order and repetition, and timing rules do not apply identically to every connection. It also jumps from neurons to studying. To support the product, you would need a delayed test of the studied material against a believable comparison condition.

> [!question] Problem 3: New sounds at 45  
> A 45-year-old practices telling apart two unfamiliar speech sounds for four weeks, with close attention and feedback. Accuracy rises from 55% to 80% on the practiced voice, and from 55% to 70% on a new voice. The app says, "Your brain now learns like a child's."
>
> What does the result suggest, and what does it not show?

> [!check]- Answer & Why  
> **Suggested:** Adults can improve. The gain was 25 percentage points on the practiced voice and 15 on the new one, which fits some near transfer.
>
> **Not shown:** The app did not compare this learner with children, so "learns like a child's" is unsupported. With one person and no comparison group, we also cannot be sure how much of the gain came from the app rather than repeated testing or other exposure. No brain measure or delayed test was reported.

> [!question] Problem 4: One program, several promises  
> Students are randomly assigned to a memory game or an equally demanding puzzle activity. They are tested the day after training ends.
>
| Measure | Memory game: average gain | Puzzle group: average gain |
| --- | --- | --- |
| Practiced game | 30 points | 4 points |
| Similar, unpracticed memory task | 8 points | 3 points |
| School grades | No clear difference between groups |  |
>
> A scan also shows an activity difference. The company promises "lasting gains in memory and grades." Give your verdict.

> [!check]- Answer & Why
>
> - **Practiced game:** Supported. The extra gain is 26 points.
> - **Similar memory task:** Possible near transfer. The extra gain is 5 points, but you would need to know whether it is larger than expected by chance and large enough to matter.
> - **Grades:** Not supported by this trial. That does not prove an effect is impossible at every dose or delay.
> - **Lasting:** Unknown, since testing happened only the next day.
> - **Scan:** It shows a difference in activity, which is not the same as a personal benefit.
>
> If the goal is better grades, spaced self-testing on the course material is a more direct choice.

### Novel Transfer Challenge

> [!question] The coffee-tasting academy  
> Forty adults start a six-month professional tasting course and are scanned before and after. The 25 who pass show, on average, increased volume in a smell-related brain region. The 15 who fail do not. Six months later, some of those who passed have stopped practicing, and their increase has partly faded.
>
> The academy advertises: **"Our course permanently rewires any brain and sharpens all your senses and memory."**
>
> 1. What is the most reasonable conclusion?
> 2. Which words in the advertisement go too far?
> 3. How would you design a stronger test?

> [!check]- Answer & Why  
> **1. Reasonable conclusion**  
> The people who passed changed over the course period, and partial fading without practice strengthens the case that practice was involved. It does not settle the question. People were not assigned to pass or fail, so the two groups may have differed in motivation, attendance, sleep or starting ability. There was also no group that skipped the course.
>
> **2. Overreach**
>
> - **"Permanently":** Part of the increase faded in those who stopped.
> - **"Rewires":** Volume does not show which connections or cells changed.
> - **"Any brain":** An average among those who passed does not describe every person, and it leaves out the 15 who failed.
> - **"All your senses and memory":** No such abilities were tested. A smell-region change does not establish even a tasting benefit without a performance measure.
>
> **3. Stronger test**  
> Randomly assign volunteers to the tasting course or an equally demanding course without tasting practice. Analyze everyone assigned, including those who struggle or fail. Before, after and months later, measure:
>
> - the practiced coffee discrimination,
> - unfamiliar coffees (near transfer),
> - clearly different abilities, such as word memory (far transfer),
> - brain structure, reported separately from performance.
>
> **Question to carry forward:** *Better at what, compared with whom, for how long?*


# Attention and Working Memory: The Narrow Gate

## Missing the Obvious: Selection Under Load

## Missing the Obvious: Selection Under Load

### Advance Organizer

You have seen that the brain runs **many processes at once** but also has **bottlenecks**, points where limited room holds up the flow (ch00.it02). You have also seen that a function depends on **networks of connected regions** (ch04.it03). This unit asks what happens when more arrives at your senses than your brain can fully handle.

This matters for judging claims such as "your brain records everything you see" or "this training means you will never miss a detail."

Three terms will carry the unit:

| Term | Plain meaning |
| --- | --- |
| **Selective attention** | Giving some things fuller processing than others |
| **Limited processing capacity** | You cannot fully process everything at once |
| **Inattentional blindness** | Failing to notice a visible, unexpected thing while your attention is busy elsewhere |

Here, **processing** means the work the brain does on incoming information so that you can identify it, act on it or report it.

> [!question] Entry Prediction  
> You watch a video of two teams passing basketballs, one in white shirts and one in black. Your job is to **count the white team's passes**. Partway through, a person in a gorilla suit walks into the middle, faces the camera, thumps their chest and walks off. The gorilla is on screen for about 9 seconds.
>
> Out of 1,000 people doing the count, about how many fail to notice the gorilla: **20, 150 or 500**? Write down your number and one reason. If you know this video already, predict for people who don't.

> [!check]- Answer & Why  
> **About 500.** In Simons and Chabris's 1999 study, half of the people given this chest-thumping version missed the gorilla. That version used only 12 viewers, so the exact figure is shaky. The broader result is sturdier: across 192 viewers and several versions of the video, 46% missed the unexpected event.
>
> If you guessed low, you probably assumed that anything large, moving and in front of your eyes must get noticed. The rest of this unit shows why that assumption fails.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete scene

While counting, you follow a ball that keeps moving between white-shirted players. You have to keep track of who has it, spot each pass and hold a running total. The black-shirted players are in view, but you are trying to ignore them. Then something dark and unexpected walks through.

<!-- tapestry-visual:start id=ch06.it01.v1 -->
![Two panels of a ball game. All figures are clear on the left. On the right, only the white team and ball are clear, while the black team and gorilla are faint.](Attachments/ch06_it01_v1.jpg)
*The same scene: what arrives at the eyes (left) and what a busy counter may be able to report (right).*
<!-- tapestry-visual:end id=ch06.it01.v1 -->

In the illustration, the faint outlines mean "less likely to be reported." That drawing choice has a limit: someone who misses the gorilla does not see a ghostly shape or a hole in the scene. The scene feels complete, which is why the miss is so surprising.

#### Step 2: Worked example, predicting the miss

**Problem:** 1,000 people count the white team's passes. What are they likely to miss, and why?

| Step | Question to ask | Answer here | Why this step matters |
| --- | --- | --- | --- |
| 1 | What does the task require? | Follow the ball and white shirts, keep a count | This tells you where processing is going |
| 2 | What reaches the eyes? | Everything in view, including the gorilla | This checks whether the problem is simply visibility |
| 3 | What is both unexpected and outside the task? | A dark figure that is not passing to anyone on the white team | These are the likely misses |
| 4 | How demanding is the task? | Demanding: continuous tracking and counting | A heavier demand leaves less for other things |
| 5 | State a cautious prediction | Many will miss the gorilla, roughly 500 of 1,000 in studies like this | A prediction is a rate, not a claim about one particular person |

The study also supports step 3. Viewers who counted the **black** team's passes noticed the dark gorilla considerably more often than viewers who counted the white team's. The gorilla resembled what they were already picking out.

#### Step 3: The same logic as a diagram

#### Step 4: The general rule

> **Arriving at the eyes is not the same as being processed enough to report.** When a task uses much of your limited capacity, visible things that are unexpected and unrelated to the task are more likely to go unnoticed.

#### Step 5: Faded example

> [!question] Your turn  
> **Radiologists** (doctors who read medical images) searched lung scans for **nodules**, small round spots that can be an early sign of cancer. In the last case, researchers added a picture of a gorilla, 48 times the size of an average nodule.
>
> - Step 1, the task: search for small round spots.
> - Step 2, what is in view: the lungs, any nodules and the gorilla.
> - Step 3, what is unexpected and outside the task? **You fill this in.**
> - Step 4, would expert skill guarantee noticing? **You decide, and say why.**

> [!check]- Answer & Why  
> **Step 3:** the gorilla. Nobody expects one in a lung scan, and it does not match the small spots being searched for.
>
> **Step 4:** no. In this study (Drew and colleagues, 2013), 20 of 24 radiologists did not report the gorilla. Expertise made them good at finding what they were looking for, which is a different thing from noticing whatever is there.
>
> **Limit:** 24 people and a deliberately strange object. This does not tell you how often radiologists miss real, medically important surprises.

### First-Principles Mechanism & Misconceptions

#### Why would a brain work this way?

Think back to **parallel processing** and **bottlenecks**. A great deal of early visual work happens in parallel across the whole scene. But identifying things in detail, linking them to a goal and reporting them cannot all be done fully for everything at once.

So something has to receive more processing than the rest. That is **selective attention**. It is what lets you count passes in a crowded, moving scene at all. Inattentional blindness is a cost of the same selectivity.

This explanation says *that* capacity is limited and *that* your task affects where it goes. It does not yet say *how* neurons carry out the selection, which is the subject of the next unit. Nor is there good reason to picture a single "noticing spot" in the brain. Seeing, tracking and reporting depend on many interacting regions.

#### Misconception: "Whatever reaches your eyes gets noticed and stored"

**Predict.** If this were true, anyone whose eyes pointed at the gorilla would be able to report it.

**Refute.** The radiology study used **eye tracking**, a camera method that records where someone is looking. Most of the radiologists who missed the gorilla had looked directly at its location.

**Repair.** Light reaching your eyes is **necessary** for seeing the object, but it is not **sufficient** for noticing it. The failure can happen after the eyes have done their job.

#### What the experiments cannot settle

- **"Did not report" is not "the brain did nothing."** Some processing of an unnoticed object can still occur. How much is a separate question that needs its own evidence.
- **Never noticed, or noticed and instantly forgotten?** Viewers are asked *after* the event, so a report alone cannot fully separate these. Researchers have debated this.
- **"Some processing" is not "stored."** A claim that you secretly remember the gorilla would need a memory test showing it.

#### Boundary conditions

| Change | Likely effect on noticing |
| --- | --- |
| You are told to watch for a gorilla | Most people see it, because it is now part of the task |
| The counting gets harder | More people miss it |
| The object resembles what you are tracking | More people notice it |
| The object is very striking | It may get through more often, with no guarantee |

### Contrasting Cases

| Case | What happens | Inattentional blindness? | Deciding feature |
| --- | --- | --- | --- |
| **A. Gorilla video** | A busy counter does not report a visible gorilla | **Yes** | Visible, unexpected, attention occupied |
| **B. Unicycling clown** | People talking on phones while crossing a campus square reported a passing clown less often than people walking alone without phones (about 1 in 4 versus 1 in 2) | **Plausibly** | Fits the pattern, but people were not randomly assigned |
| **C. Forgotten poster** | You comment on a poster at noon and cannot describe it next week | **No** | You noticed it; the problem came later |
| **D. Damage to visual cortex** | Damage where visual input first reaches the cortex leaves someone unable to report objects in part of their view, despite healthy eyes | **No** | Telling the person to watch for the object does not restore the report |

**Compare A with D.** In both, the eyes work and something goes unreported. In A, changing the task instruction usually rescues noticing. In D, it does not. "The eyes are fine" is therefore not enough to diagnose an attention failure.

**Look again at B.** This is a **correlation** from watching people in daily life (Hyman and colleagues, 2010). People who choose to phone while walking might differ in hurry or interest. The gorilla studies give a controlled demonstration; the clown study shows that a similar pattern appears outdoors.

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> A friend says, "People who miss the gorilla must have looked away." Explain another way it can happen, in two or three sentences.

> [!check]- Answer & Why  
> Processing capacity is limited, and counting passes claims much of it for the ball and one team. An unexpected object outside the task may reach the eyes yet receive too little processing to be noticed and reported. Looking away *can* cause a miss, but it is not required.

> [!question] 2. Discrimination  
> Which is the best example of inattentional blindness?
>
> - (a) A driver sees a red car, then cannot remember its colour that evening.
> - (b) A driver searching for a house number does not report a large dog standing in plain view.
> - (c) A driver without needed glasses cannot read a road sign.

> [!check]- Answer & Why  
> **(b).** The dog is visible and unexpected, and the driver's attention is occupied. In (a), nothing shows the car went unnoticed at the time. In (c), the problem is the quality of the visual input. Even (b) is a best explanation: you would want to confirm that the dog was in view and that the driver had not looked elsewhere.

> [!question] 3. Novel transfer: a headline  
> *"Brain scans prove you remember everything, even what you never notice."* In an imagined study, 15 people did a counting task. An unnoticed picture produced a slightly larger fMRI signal in visual cortex than a blank screen. No memory test was given. What is your verdict?

> [!check]- Answer & Why  
> **The headline is far stronger than the evidence.**
>
> - fMRI measures a **blood-oxygen signal** related to neural activity. It does not directly record neurons firing.
> - A response above a blank screen suggests *some* processing, not recognition or storage.
> - With no memory test, "remember" was never measured.
> - "Everything" cannot follow from one kind of picture in one task.
> - The sample is small, so the result needs repeating.
>
> A fair version: "An unnoticed picture may still produce a measurable response in visual brain areas."

> [!question] 4. Novel transfer: an intervention  
> An app says, "Practise our pass-counting game and you will never miss the unexpected again." Its evidence is that users' counting scores improved over two weeks. What is missing?

> [!check]- Answer & Why  
> Better counting scores show improvement on the **practised task**. They do not measure whether users notice unexpected things. You would want random assignment, an **active control group** (people doing a different, equally engaging activity) and a new surprise-noticing test in a different setting, which checks **far transfer**. Even a positive result would be unlikely to justify "never."

> [!question] 5. Spiral link: many routes and bottlenecks  
> The brain processes many things in parallel. Why doesn't that ensure you notice them all?

> [!check]- Answer & Why  
> Parallel processing at one stage does not remove a **bottleneck** at another. Much of a scene can be handled at once early on, while the fuller processing needed to identify and report things remains limited. Having many routes also does not mean every item gets all the processing it needs.

### Retention Anchors

**Primitives**

- **Selective attention:** some things get fuller processing than others.
- **Limited processing capacity:** not everything can be fully processed at once.
- **Inattentional blindness:** a visible, unexpected thing goes unnoticed while attention is elsewhere.

**Causal edges**

- Demanding task → more capacity claimed → unexpected, unrelated things missed more often.
- Object resembles what you track, or you are told to watch for it → noticed more often.

**Refuted**

- ~~Whatever reaches your eyes gets noticed and stored.~~ Reaching the eyes does not guarantee noticing, and noticing does not guarantee lasting memory.

**Claim check:** ask what was visible, what the task was, what was actually reported and whether memory was ever tested.

## Biased Competition: How Goals Tilt the Contest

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

## Working Memory and the Multitasking Bottleneck

## Working Memory and the Multitasking Bottleneck

### Advance Organizer

You have seen that signals compete for limited processing. **Refresher:** in *biased competition*, frontal and parietal areas tilt that contest toward whatever matches your goal, boosting it and suppressing its rivals.

This unit asks what happens when you have **two goals at once**. It adds three ideas:

1. **Working memory limit:** how much you can actively hold and use.
2. **Task-switching cost:** what you pay to change jobs.
3. **Automaticity:** how practice lets a task run with little attention.

Together they help you judge claims such as "I'm great at multitasking" or "this app expands your mental capacity."

> [!question] Entry Prediction  
> Maya has two pairs of tasks:
>
> - **Pair A:** walking down a familiar hallway while telling a friend about her weekend.
> - **Pair B:** writing an email to a teacher while listening to new instructions about tomorrow's exam.
>
> She says she is a skilled multitasker. Which pair can she probably do at once with little loss? Why?

> [!check]- Answer & Why  
> **Pair A.** Walking a familiar route is so well practiced that it needs little attention. Pair B asks her to build sentences and take in new sentences at the same time. Both demand attention and holding words in mind, so she will mostly alternate and lose something at the swaps. Feeling skilled does not change what the tasks demand.

### Intuition to Formalism (Concreteness Fading)

#### Scene 1: How much can you hold?

Read these letters once, look away, and repeat them: **T Q M R Z K W P L D**

Now try these: **F B I C I A N A S A**

The second string is usually much easier if you know the names FBI, CIA and NASA. Both strings have 10 letters, but the second can be held as 3 familiar units. Such a unit is called a **chunk**.

**Working memory** is short-term holding of information that you are actively using. In adults its limit is about **3–4 chunks**. Nelson Cowan's 2001 review estimated a central capacity of roughly four chunks, measured when rehearsing (repeating to yourself) and regrouping are blocked. You may have heard "seven, plus or minus two." Cowan argues that George Miller offered that figure as a loose estimate and a figure of speech, not a strict limit. [cambridge](https://www.cambridge.org/core/journals/behavioral-and-brain-sciences/article/magical-number-4-in-shortterm-memory-a-reconsideration-of-mental-storage-capacity/44023F1147D4A1D44BDC0AD226838496)[cambridge](https://www.cambridge.org/core/product/44023F1147D4A1D44BDC0AD226838496)

#### Scene 2: What does swapping cost?

> [!question] Try it and predict  
> First say the numbers 1 to 10, then the letters A to J. Next, alternate them: "1, A, 2, B, 3, C..." Which takes longer, and why? Both contain the same 20 items.

> [!check]- Answer & Why  
> Alternating usually feels clearly slower and more error-prone. Each time you swap, you must change which sequence you are following and recover your place in it. That extra time and error is the **task-switching cost**. (This is a quick demonstration, not a controlled experiment.)

Laboratory studies find the same pattern with simple tasks. Right after a switch, responses are markedly slower and usually less accurate. Time to prepare shrinks this cost but does not remove it (Monsell, 2003). [nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov/12639695/)

#### Scene 3: What practice changes

A beginner at knitting watches every stitch and cannot follow a conversation. After long practice, the same person knits a plain scarf while chatting.

The knitting has gained **automaticity**: it now runs quickly, with little attention or deliberate control. Automaticity grows best with **consistent** practice, where the same cue gets the same response every time. When the right response keeps changing, little automaticity is expected to develop, however long you practice (Schneider and Shiffrin's work from 1977). [apps.dtic.mil](https://apps.dtic.mil/sti/tr/pdf/ADA115078.pdf)

#### The picture: a turnstile and a side gate

<!-- tapestry-visual:start id=ch06.it03.v1 -->
![Two queues alternate through one turnstile, with an hourglass marking delay at each swap, while a single walker passes through an open side gate.](Attachments/ch06_it03_v1.jpg)
*Demanding tasks take turns at the narrow point; a well-practiced task barely needs it.*
<!-- tapestry-visual:end id=ch06.it03.v1 -->

**How the picture maps:** the **one-at-a-time turnstile** is limited processing capacity. The **essay queue** and **chat queue** are two demanding tasks. The **delay at each swap** is switching cost. The **side gate** is a task that has become automatic.

**Where the picture breaks:**

- There is no single turnstile-shaped spot in the brain. The limit involves interacting areas, and those areas do other jobs too.
- The side gate overstates the separation. Practice may also make each trip *through* the turnstile very quick, as you will see below.
- Real tasks are not fully one-at-a-time. Some parts, such as seeing and hearing, can overlap.

#### The same idea as a timeline

| Time slot | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| Essay | works | waits | works | waits |
| Chat reply | waits | works | waits | works |
| Switch cost | none yet | paid | paid | paid |
|  |  |  |  |  |
| Walking | runs | runs | runs | runs |
| Talking | runs | runs | runs | runs |

The top pair takes turns. The bottom pair overlaps.

#### The rule

Two tasks can run together with **little** cost when all three hold:

1. They do not need the same eyes, hands or mouth for different things at the same moment.
2. At least one is automatic.
3. The automatic one stays routine.

Otherwise, expect turn-taking and a cost at each switch. This is a prediction rule of thumb, not a law.

```mermaid
flowchart TD
    A["Two tasks at once"] --> B{"Do they need the same eyes, hands or mouth?"}
    B -- "Yes" --> T["Mostly take turns and pay at each switch"]
    B -- "No" --> C{"Is at least one automatic?"}
    C -- "No" --> T
    C -- "Yes" --> D{"Does that task stay routine?"}
    D -- "No" --> T
    D -- "Yes" --> R["Can overlap with little cost"]
```

#### Worked example

**Pair:** reading a new textbook page while following a friend's spoken story.

| Step | Finding | Why it matters |
| --- | --- | --- |
| 1. Same body channel? | No: eyes for one, ears for the other | Separate senses alone do not guarantee success |
| 2. Is one automatic? | No. Recognizing words is practiced, but understanding new ideas and a new story is not | Both need you to hold and connect ideas |
| 3. Prediction | Mostly turn-taking | Each return means rebuilding where you were |
| 4. What would change it? | Swap the reading for folding plain towels | A routine task leaves capacity for the story |

Two streams of words may interfere especially strongly. [Inference: this applies a common account of overlapping material; I did not check a study of this exact pair.]

> [!question] Faded example: you finish it  
> **Pair:** knitting a very familiar plain scarf while following a new TV mystery.
>
> - Step 1, same body channel? Mostly no: the hands knit, and the eyes and ears follow the show.
> - Step 2, is one automatic? **You decide.**
> - Step 3, prediction? **You decide.**
> - Step 4: halfway through, the pattern changes to an unfamiliar lace design. What happens?

> [!check]- Answer & Why
>
> - **Step 2:** Yes, the plain knitting is automatic after consistent practice.
> - **Step 3:** The two can largely overlap.
> - **Step 4:** The knitting now needs careful looking and counting. It is no longer routine, so it competes with the mystery. Expect her to miss clues, make stitch errors, or pause one to do the other.
>
> Automaticity belongs to a practiced task under familiar conditions, not to the person in general.

### First-Principles Mechanism & Misconceptions

#### Why is the holding space small?

Items held in mind are carried by activity in brain networks, including frontal and parietal areas. One reasonable account is that more items mean more competition within shared circuits, so each is held less well. [Inference]

The exact cause is not settled. Some researchers picture a few fixed "slots." Others picture a shared supply that can be divided unevenly, giving important items more precision. So treat "3–4 chunks" as a useful estimate, not four physical boxes. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC9844926)

#### Why does switching cost anything?

Each task has its own "settings": what to look for, what counts as a response and what to do next. Switching means letting the old settings fade and setting up the new ones. One analysis separates fading of the old task setup, preparation of the new one, and a leftover cost (Meiran and colleagues, 2000). [academia](https://www.academia.edu/16161977/Component_Processes_in_Task_Switching)

For real work such as essays, you must also recover your place and your half-formed idea. That probably makes the cost larger than in simple laboratory tasks. [Inference]

#### Misconception 1: skill means true double-tasking

> [!question] Predict  
> Suppose 200 people drive in a simulator while also doing a demanding spoken memory-and-arithmetic task. What fraction will show no loss at all: most, about half, or very few?

> [!check]- Answer & Why  
> **Very few.** In Watson and Strayer's 2010 study, most got worse, while 2.5% showed no loss. That is 5 of the 200. [link.springer.com](https://link.springer.com/article/10.3758/PBR.17.4.479)

**Refute:** "Skilled multitaskers do two demanding tasks at full quality at the same time" is wrong as a general statement. Driving may *feel* automatic, but here it still suffered for most people.

**Repair:** practice can shrink the cost, sometimes dramatically, for particular task pairs. In one study of simple choice tasks, at least some participants reached nearly perfect time sharing after fairly modest practice (Schumacher and colleagues, 2001). A later replication still found some cost remaining. [psychologicalscience](https://www.psychologicalscience.org/journals/psychological-science/1467-9280.00318/)[publications.rwth-aachen.de](https://publications.rwth-aachen.de/record/848255/files/848255.pdf)

How does the cost shrink? Dux and colleagues (2009) trained seven people every day for two weeks and scanned them with fMRI. Their evidence suggested that the front of the cortex (prefrontal cortex) came to process each task faster, rather than being bypassed. This is a small study, and fMRI tracks blood responses, not firing directly. It does not prove how every skill becomes automatic. [sciencedaily](https://www.sciencedaily.com/releases/2009/07/090716113401.htm)[nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC2713348)

So the honest claim is: **rare people and well-practiced pairs can come close, but this does not make someone a skilled multitasker at everything.**

#### Misconception 2: effort expands working memory without limit

> [!question] Predict  
> A student practiced remembering spoken digits for more than 230 hours. His digit span rose from 7 to 79. What do you think happened when he was tested with letters?

> [!check]- Answer & Why  
> His span for letters stayed ordinary. He had learned to turn digits into meaningful chunks, mainly running times, because he was a runner. The gain was limited to digit sequences. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC6647533)

**Refute:** his jump to 79 digits might look like unlimited capacity. The letter test shows that a general holding space had not grown that way. [typeset](https://typeset.io/pdf/acquisition-of-a-memory-skill-1srgxqog4x.pdf)

**Repair:** knowledge and strategy let you pack **more into each chunk**. Effort and attention matter, but evidence on rewards is mixed: some studies report higher capacity with rewards, and others find no effect. None of the sources checked for this unit shows that trying harder raises capacity without limit. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC10293016)

### Contrasting Cases

| Case | What you see | Verdict | Deciding feature |
| --- | --- | --- | --- |
| Walking a familiar hall and chatting | Both continue | Overlap | One is automatic and routine |
| The same walk, now crossing loose stepping stones | Talk stalls | Take turns | Walking stopped being routine |
| Typing a message while explaining something else aloud | Pauses and wrong words | Take turns | Both build new sentences |
| **Non-example:** years of sorting mail under rules that change daily | Still effortful | Not automatic | Lots of practice, but inconsistent |

The first two rows use the same person and nearly the same activity. Only the routine changes. The last row shows that **hours of practice alone** do not define automaticity.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain (a) why FBI-CIA-NASA is easier than 10 random letters, and (b) why alternating between two tasks costs time.

> [!check]- Answer & Why  
> (a) Stored knowledge turns 10 letters into 3 chunks, which fits within a limit of about 3–4. Random letters cannot be grouped as easily.
>
> (b) Each switch requires dropping one task's settings, setting up the other's and recovering your place. Preparation helps but usually leaves some cost.

> [!question] 2. Discrimination  
> Which pair is most likely to overlap well?
>
> - A: a practiced cook stirring a familiar sauce while listening to the news
> - B: the same cook reading a new recipe while listening to the news
> - C: a beginner learning to chop while following driving directions for tomorrow

> [!check]- Answer & Why  
> **A.** Stirring is routine and does not compete for the ears. B has two streams of new language to understand. In C, neither task is automatic. The cook in A and B is equally skilled, so the difference lies in the task pair.

> [!question] 3. Novel transfer  
> A made-up headline says: "Trained multitaskers' frontal areas show less fMRI signal, proving their brains now run both tasks side by side." Judge it.

> [!check]- Answer & Why  
> The conclusion goes beyond the measurement.
>
> - fMRI follows slow blood responses, not firing directly.
> - A weaker signal could reflect faster processing, less effort or other changes. Reading "side by side" from it is an unsafe reverse inference.
> - A better test would precisely time each task alone and together, before and after training, with a comparison group.
>
> Less signal with equal performance might suggest more efficient processing, but it would not by itself show true parallel processing.

> [!question] 4. Spiral link: bottlenecks and transfer  
> An app has you switch rapidly between sorting shapes by color and by form. Your switching gets faster. It claims you will now handle calls and reports together at work. Use what you know about bottlenecks and training specificity.

> [!check]- Answer & Why  
> The gain on the app can be real. The work claim is **far transfer**: improvement on something quite unlike the training. Calls and reports are new, language-heavy tasks that still compete for limited capacity, and practice on one sorting pair does not remove that bottleneck. To support the claim, a study should randomly assign people, include an active control group and measure real call-and-report performance.
>
> There may be many routes through a network, but backups elsewhere do not guarantee that a crowded shared step can serve two demands at once.

### Retention Anchors

**Primitives**

- **Chunk:** a familiar unit made from smaller pieces.
- **Working memory limit:** about 3–4 chunks in adults; an estimate, with its cause still debated.
- **Task-switching cost:** extra time or errors after changing tasks.
- **Automaticity:** practiced performance that needs little attention, built best by consistent cue and response.

**Causal edges**

- Knowledge → bigger chunks → more material held
- Two demanding tasks → shared limited capacity → turn-taking
- Switching → change of task settings → delay and errors
- Consistent practice → less demand on limited capacity → easier overlap
- New or surprising conditions → less reliance on automaticity → competition returns

**Refuted shortcuts**

- "I'm skilled, so I can do any two demanding things at full quality."
- "Trying harder gives me unlimited mental space."
- "It feels automatic, so adding another task is free."

**One-line rule:** ask what each task needs, whether one is truly routine and whether they collide.

## Arousal, Expectation, and 'Focus Hack' Claims

## Arousal, Expectation, and 'Focus Hack' Claims

### Advance Organizer

**Where you are.** This unit closes the study of attention as a narrow gate by testing products that claim to widen it.

**What you already have:**

- **Working memory and multitasking:** you can hold only about 3–4 chunks (meaningful pieces) at once, and switching tasks costs time and accuracy.
- **Specificity and transfer:** practice mostly improves what you practiced, with much weaker carry-over to different tasks.
- **Timing tools:** EEG (sensors on the scalp) tracks fast electrical rhythms well but locates their source only coarsely.

**The problem.** An ad says a sound, drink or app will "put your brain into focus mode." Someone tries it and does better on a test. You need to work out what that result does and doesn't show. This builds on your fair-test skills and your audit of "rewire your brain" programs.

> [!question] Entry Prediction  
> Two groups of students do the **same** one-hour memory exercise. They take a reasoning test before it and again afterwards.
>
> - Group A answered a flyer promising brain training that boosts intelligence.
> - Group B answered a plain flyer asking for research volunteers.
>
> Which group improves more, and why? Commit to an answer before opening.

> [!check]- Answer & Why  
> In a published study, the group that saw the suggestive flyer improved, by an amount matching 5 to 10 points on a standard IQ test, while the neutral-flyer group showed no gains.  
> [researchgate](https://researchgate.net/profile/Cyrus-Foroughi/publication/304250015_Placebo_effects_in_cognitive_training/links/576b541c08aef2a864d2112c/Placebo-effects-in-cognitive-training.pdf)[bps](https://www.bps.org.uk/research-digest/are-benefits-brain-training-no-more-placebo-effect)  
> **Why:** the exercise was the same, so it can't easily explain the difference. What people expected is a likely cause.
>
> **A catch:** students sorted themselves into the groups by choosing a flyer. This was not random assignment, so the groups may also have differed in motivation or in other ways. The study was also small, with 50 participants. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC4941515)[statnews](https://www.statnews.com/2016/06/20/brain-training-games-placebo-effect/)

### Concrete-to-Abstract Model

#### Case 1: The same page, three states

Maya reads the same textbook page three times on different days.

- At 3 a.m. she is drowsy and rereads one line four times.
- After breakfast she is awake and calm, and the page makes sense.
- Five minutes before an exam she is panicking, and the words slide past.

**Arousal** means how activated your body and brain are, from nearly asleep to highly keyed up. Performance is often best somewhere in the middle. This is called the **inverted-U**, because the graph looks like an upside-down U.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 300" role="img" aria-label="Rough inverted-U curves of performance against arousal; the harder task peaks earlier and lower">  
<title>Arousal and performance, rough shape (svg_diagram)</title>  
<rect x="0" y="0" width="560" height="300" fill="`#ffffff`" />  
<line x1="60" y1="240" x2="535" y2="240" stroke="`#222222`" stroke-width="2" />  
<line x1="60" y1="240" x2="60" y2="30" stroke="`#222222`" stroke-width="2" />  
<path d="M 70 225 C 160 220, 210 70, 310 70 C 410 70, 450 215, 520 225" fill="none" stroke="`#1f5fa8`" stroke-width="3" />  
<path d="M 70 228 C 120 222, 160 115, 230 115 C 300 115, 350 225, 450 232" fill="none" stroke="`#b4531f`" stroke-width="3" stroke-dasharray="8 6" />  
<text x="310" y="58" font-size="14" text-anchor="middle" fill="`#1f5fa8`">easier task</text>  
<text x="195" y="103" font-size="14" text-anchor="middle" fill="`#b4531f`">harder task</text>  
<text x="100" y="262" font-size="14" text-anchor="middle" fill="`#222222`">drowsy</text>  
<text x="295" y="262" font-size="14" text-anchor="middle" fill="`#222222`">alert</text>  
<text x="490" y="262" font-size="14" text-anchor="middle" fill="`#222222`">panicky</text>  
<text x="295" y="288" font-size="14" text-anchor="middle" fill="`#222222`">arousal (low to high)</text>  
<text x="25" y="140" font-size="14" text-anchor="middle" fill="`#222222`" transform="rotate(-90 25 140)">performance</text>  
<text x="530" y="25" font-size="12" text-anchor="end" fill="`#555555`">Sketch of the idea, not measured data</text>  
</svg>

Treat this as a **rough guide**, not a precise law:

- Harder tasks often suffer sooner from high arousal, but the peak differs between people and tasks.
- "Arousal" lumps together several body and brain states, so it is not one simple dial.
- After the fact, the curve can "explain" almost anything ("it failed, so she must have been past the peak").

The useful consequence is that **the same pick-me-up can help a drowsy person and hurt a panicky one.** "Boosts focus for everyone" should make you suspicious.

#### Case 2: Believing changes the score

An **expectation effect** is a change that comes from what you believe will happen, rather than from the active part of the product. It is often called a placebo effect.

Expecting to do better might make you try harder, feel calmer or stick with a hard item longer. `[Inference]` These are plausible routes, and the flyer study did not establish which one operated.

The score change can be **real** while the advertised explanation is **wrong**.

A fair test therefore needs random assignment and a **sham**: a fake version that looks and feels just as convincing. Ideally, participants can't tell which one they got.

#### The structure: check the claimed mechanism

A **mechanism** is the chain of steps by which something is said to work. A **claimed-mechanism check** asks whether each step was actually measured. The diagram below shows the advertised chain along the top and other routes to the same score.

```mermaid
flowchart LR
    P["Focus product"] -->|"Link 1: measured?"| B["Claimed brain change"]
    B -->|"Link 2: measured?"| S["Better test score"]
    S -->|"Link 3: transfers?"| L["Better real-life studying"]
    A["Sales pitch"] --> E["Expectation"]
    E --> S
    P --> R["Shift in arousal"]
    R --> S
    T["Second try at the test"] --> S
```

| Step | Ask |
| --- | --- |
| 1. Write the chain | What is said to change in the brain, and what ability is promised? |
| 2. Check the brain link | Was that rhythm or brain chemical measured in these people, or only named? |
| 3. Check the outcome | Was it compared fairly, with expectations matched? |
| 4. Check the limits | Does the promise exceed capacity or transfer limits? |
| 5. Shrink the claim | What is the most the evidence supports? |

**The invariant:** a better score shows that *something* changed. It does not show *why*. The "why" needs its own measurement.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the focus soundtrack

First, two terms. A **brain wave** is a repeating rhythm in the brain's electrical activity, counted in cycles per second, written **Hz**. A **binaural beat** is a wobble you hear when each ear gets a slightly different tone: 200 Hz in one and 214 Hz in the other gives a beat of $214 - 200 = 14$ Hz.

**The ad (invented):** "Our 14 Hz beat tunes your brain to its focus wave. In 20 users, attention scores rose from 60 to 69."

**Step 1: Write the chain.** Beat → brain rhythm shifts to 14 Hz → focus improves.  
*Why:* separate links can fail separately.

**Step 2: Check the brain link.** The ad reports no EEG. The rhythm change is named, not measured.  
*Why:* playing 14 Hz into the ears does not show what the brain's ongoing rhythms did.

**Step 3: Check the outcome.** The gain is $69 - 60 = 9$ points, or $9 / 60 = 15\%$. There is no control group.  
*Why:* a second try at the test, expectation or a change in arousal could each raise the score.

Now imagine a fairer follow-up with random assignment (invented numbers):

| Group | Before | After | Gain |
| --- | --- | --- | --- |
| Beat | 60 | 69 | 9 |
| Sham audio, same sales pitch | 60 | 68 | 8 |

The beat's extra effect is only $9 - 8 = 1$ point. Most of the gain happened without it.

**Step 4: Check the limits.** A gain on one attention test does not show better studying, and it does not show a larger working-memory limit.

**Step 5: Shrink the claim.** "Users scored higher the second time. The ad does not show that the beat caused it, or that any brain rhythm changed."

#### Faded practice: the focus drink

**The ad (invented):** "NeuroFizz raises your brain's focus chemicals, so you can study two subjects at once." In a study, 100 students were randomly assigned to NeuroFizz (caffeine plus a "brain blend") or plain water. Average reaction time was 300 thousandths of a second with NeuroFizz and 320 with water.

> [!question] Complete steps 2 to 5  
> Step 1 is done: drink → more "focus chemicals" in the brain → studying two subjects at once.  
> Now decide: what was measured, which other explanations remain, which limit the promise hits, and what the shrunken claim is.

> [!check]- Answer & Why  
> **Brain link:** no brain chemical was measured. A neurotransmitter (a chemical messenger between neurons) that is only mentioned in an ad is not evidence.
>
> **Outcome:** the drink group was 20 thousandths of a second faster, which is $20 / 320 = 6.25\%$. Random assignment helps balance the groups. But water tastes nothing like the drink, so students could guess their group, and expectations were not matched. Caffeine can also raise alertness by itself, so the result says nothing special about the "blend." A matched-taste drink with the same caffeine and no blend would isolate it.
>
> **Limits:** faster reactions are not better studying. Two demanding subjects at once runs straight into the multitasking bottleneck.
>
> **Shrunken claim:** "Students given this caffeinated drink reacted somewhat faster than students given water."

#### Misconception repair 1: "A beat at a brain-wave speed tunes the brain into focus"

The idea that brain rhythms fall into step with an outside rhythm is called **entrainment**. The tempting logic is "focus goes with a certain rhythm, so play that rhythm."

- **Some response is real.** Several studies found measurable brain responses to binaural beats. Registering a sound is not the same as the whole brain shifting into a focus state. [nlm.nih.gov](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10198548/)
- **The rhythm evidence is inconsistent.** A 2023 review of 14 EEG studies found that five fit the entrainment idea, eight contradicted it and one was mixed. The studies also differed a lot in their methods. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC10198548)
- **Scores are a separate question.** Another 2023 analysis pooling earlier studies reported a modest-to-medium average benefit for memory and attention, but with mixed results. [nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov/35842538/)

So "binaural beats definitely do nothing" also goes too far. A fair reading is that a score benefit is **plausible but unproven**, and automatic tuning of the brain has not been shown.

#### Misconception repair 2: "Our attention spans are now only a few seconds"

You may have heard that humans now focus for eight seconds, less than a goldfish. The figure appeared in a 2015 Microsoft marketing report, but Microsoft's own research did not produce it. It was credited to another website, and when a BBC reporter followed the trail in 2017, the program found no scientific evidence for shrinking attention spans of the kind claimed. [scienceblog](https://scienceblog.com/?p=601672)

Distraction is still real. Frequent phone checking costs you through task switching. But **how often you switch** differs from **how long you are able to focus**. Nothing here shows that sustained focus is biologically gone.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A friend says, "I used a focus app and my score went up, so it changed my brain the way it says." Explain in two or three sentences why this doesn't follow.

> [!check]- Answer & Why  
> The score could have risen through practice on the test, expectation or a shift in arousal. Even if the app did cause the gain, that would not show it worked through the advertised brain change, which needs its own measurement.
>
> **Why it matters:** "Did it work?" and "Did it work *that way*?" are different questions. (Learning of any kind changes the brain somehow, so "it changed my brain" alone tells you little.)

> [!question] 2. Transfer to a new claim  
> **Invented headline:** "Brain scans prove 10 Hz flickering glasses unlock unlimited focus." Twelve buyers wore the glasses during an fMRI scan. A frontal area showed a stronger signal with the flicker on than with the glasses off. Judge the claim.

> [!check]- Answer & Why
>
> - **Measurement:** fMRI tracks blood-oxygen changes linked to neural activity, not firing directly. It is too slow to follow a 10-per-second rhythm, so the rhythm claim was not tested.
> - **Reverse inference:** a frontal area serves many functions, so its stronger signal does not show the wearer was focusing. Seeing flicker, annoyance or effort could also contribute.
> - **Comparison:** "glasses off" is no sham. Buyers knew when the flicker was on and probably expected it to help.
> - **Sample:** 12 self-selected buyers give an unstable result from an unusual group.
> - **Outcome and limits:** no focus task was reported, and nothing supports "unlimited." The working-memory limit has not been shown to disappear.
>
> **Supportable claim:** "In 12 buyers, one frontal area's fMRI signal differed with the flicker on."

### Retention Anchors

**Core primitives**

- **Arousal and performance:** often a rough inverted-U, with middle levels tending to work best.
- **Expectation effect:** believing something will help can change the result.
- **Claimed-mechanism check:** test whether each link in "product → brain change → ability" was measured.

**Causal edges**

- Product → arousal → performance, with the direction depending on starting state and task.
- Sales pitch → expectation → score, without needing the advertised mechanism.
- Score gain → real-life benefit only if transfer is shown.

**Boundary conditions**

- An unmeasured mechanism is **unsupported**, which is not the same as proven false.
- A real score gain can come with a wrong explanation.
- The inverted-U is a sketch and cannot tell you where a particular person sits.
- Distraction being common does not mean the capacity to focus is lost.

**One line to keep:** *What changed, compared with what, and was the claimed "how" ever measured?*

## Chapter 6 Synthesis: Attention and Working Memory: The Narrow Gate

The chapter's main thread is that **capacity is limited, so signals and tasks compete.** Goals, strong sights and practice change how that competition plays out, and claims about improving it need to be tested.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    LIM["Limited processing capacity"] --> COMP["Signals compete"]

    GOAL["Current goal"] --> NET["Frontal and parietal control areas"]
    NET --> BIAS["Top-down bias in sensory areas"]
    BIAS --> COMP
    STRONG["Strong or sudden sight"] --> COMP

    COMP --> WIN["Favored signal gains influence"]
    COMP --> LOSE["Rival signals lose influence"]
    LOSE --> MISS["Unexpected things may go unnoticed"]
    LOAD["Demanding task"] -->|"claims more capacity"| MISS

    WIN --> WM["Working memory: about 3 to 4 chunks"]
    KNOW["Prior knowledge"] --> CHUNK["Bigger chunks"]
    CHUNK -->|"more material fits"| WM

    TWO["Two demanding tasks"] --> SHARE["Share limited capacity"]
    LIM --> SHARE
    SHARE --> SWITCH["Turn-taking and switching"]
    SWITCH --> COST["Delay and errors"]

    PRAC["Consistent practice"] --> AUTO["Automaticity"]
    AUTO -->|"lowers demand"| SHARE
    NEW["New or surprising conditions"] -->|"reduce reliance on"| AUTO

    AROUSE["Arousal level"] -->|"often inverted-U"| PERF["Measured performance"]
    EXPECT["Expectation that something helps"] -->|"can change"| PERF
    PERF --> CHECK["Was the claimed mechanism measured?"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure mode |
| --- | --- | --- | --- |
| **A:** Inattentional blindness **B:** Forgetting | A visible, unexpected thing was not noticed while attention was elsewhere | It was noticed, but could not be recalled later | Treating every "I don't remember it" as "I never noticed it" |
| **A:** Top-down bias **B:** Capture by a strong sight | Your goal gives matching signals an advantage | Something sudden or intense wins despite your goal | Assuming goals control everything, or that loud things always win |
| **A:** Chunking **B:** Automaticity | Knowledge groups pieces into familiar units to **hold** | Consistent practice lets an action run with little attention | Thinking a skilled person has unlimited working memory |
| **A:** Task-switching cost **B:** Easier overlap | Both tasks are demanding, so you take turns | One task is truly routine and they don't collide much | Calling rapid switching "doing both at once" |
| **A:** Arousal effect **B:** Expectation effect | Alertness or activation level changes performance | Believing in the product changes the result | Crediting the advertised ingredient without a fair comparison |
| **A:** Unsupported **B:** Shown false | The claimed link was never measured | A suitable test found evidence against it | Saying "nobody measured it, so it's wrong" |

### Interleaved Practice Set

> [!question] Problem 1: The familiar drive  
> An experienced driver chats easily on a route she takes daily. Then she reaches unexpected roadworks, stops talking mid-sentence and later cannot recall what her passenger just said. What changed?

> [!check]- Answer & Why
>
> - **Before:** much of the routine driving relied on practiced responses, leaving more capacity for conversation.
> - **At the roadworks:** new conditions reduced reliance on automaticity, so driving and talking competed again.
> - **The lost sentence:** she may have processed the words only weakly, or noticed them and then lost them. Her report alone cannot tell these apart.
>
> **Trap:** "She is skilled, so the conversation is free." Skill helps with what has been practiced and does not make every situation routine.

> [!question] Problem 2: The red bird  
> A birdwatcher is searching hard for a small red bird. She notices a red scrap of plastic at once but reports no brown deer standing in plain view. Explain both results. Did the deer's image reach her eyes?

> [!check]- Answer & Why
>
> - **Red plastic:** it resembles what she is searching for, so her goal can favor it.
> - **Deer:** it was unexpected and did not match the target, while the search claimed capacity. This fits inattentional blindness, provided the deer really was visible from where she looked.
> - **Eyes:** light from the deer could well have reached them. That does not guarantee noticing.
>
> A sudden movement by the deer might have made it more likely to win despite her goal, though not certain to.

> [!question] Problem 3: The study drink  
> A sleepy student takes an "attention drink" and does better on a simple reaction test. The label says the drink "expands working memory by energizing the frontal lobes." What can you conclude?

> [!check]- Answer & Why
>
> - The score went up, but without a comparison you don't yet know why.
> - Possible causes include a change in arousal, expectation or practice from taking the test before.
> - A reaction test does not measure how much working memory can hold.
> - The frontal-lobe link was not measured, so that explanation is **unsupported**, not proven false.
>
> A better test compares the drink with a look-alike, similar-tasting placebo and measures working memory directly. Testing the frontal-lobe claim would need a brain measure too.

> [!question] Problem 4: The code and the message  
> You must carry the code `1 9 6 9 2 0 2 4` across a room. Your friend sees it as two familiar years, 1969 and 2024. Halfway across, you both stop to answer a complicated text. Who has the advantage, and what risk remains?

> [!check]- Answer & Why
>
> - **Advantage:** your friend holds two familiar chunks, while someone treating the digits separately has eight items.
> - **Risk:** answering the text is demanding and shares limited capacity. Switching to it and back can bring delay or errors, including for your friend.
>
> Chunking reduces the load but does not protect it completely.

### Novel Transfer Challenge

> [!question] The poolside wristband  
> A lifeguard is told to watch the deep end for **splashing**. A new rule also requires him to type incident notes on a tablet while on watch.
>
> A company offers a wristband that "synchronizes brain waves to widen attention." Guards wearing it this month spotted more practice mannequins than guards did last month without it.
>
> 1. What might the lifeguard miss, and why?
> 2. What two changes to the job would you suggest?
> 3. Does the trial show that the wristband works as advertised?

> [!check]- Answer & Why  
> **1. What might be missed**
>
> - A **quiet, motionless swimmer**, who does not match "splashing." Real drowning can be quiet.
> - Events outside the deep end.
> - Anything happening while he looks at and thinks about the tablet.
>
> **2. Two useful changes**
>
> - Move note-taking off watch duty, or give it to another person. This removes a competing demanding task.
> - Broaden what he is told to look for, including stillness and someone staying underwater, and train it with a consistent scanning routine. Goals can then support more of the relevant signals, though capacity stays limited.
>
> **3. The wristband**
>
> - **Not shown.** The two months may differ in guards, crowds, mannequin placement or practice.
> - Wearing a new device may also change expectations or arousal.
> - Brain waves were not reported as measured, and neither was "wider attention" beyond the mannequin task.
>
> A fairer test would randomly give guards real or identical-looking inactive bands, without telling them which, under the same conditions. It would record detections and brain activity. Even a gain on mannequins would still need to be shown to carry over to real pool safety.

**Carry forward:** ask what is competing, what the goal favors, which tasks need limited capacity and what was actually measured.


# Dopamine Beyond Pleasure

## Wanting Without Liking

## Wanting Without Liking

### Advance Organizer

You have learned to ask what a lesion takes away, what it leaves behind, and what a measurement can actually show. This chapter turns those questions on one of the most repeated claims in popular neuroscience: that dopamine is the brain's "pleasure chemical."

Three ideas are new here:

- **Dopamine** is a signaling chemical that certain neurons release to affect other neurons.
- **Wanting (pursuit)** is going after something: approaching it, seeking it, working to get it.
- **Liking (pleasure reaction)** is how an animal or person responds to the thing once it is there, such as the response to a sweet taste in the mouth.

In daily life, wanting and liking usually arrive together, so they are easy to treat as one thing. The problem for this unit is how to find out whether they can be pulled apart.

*Quick refresher:* neurons pass "go" and "brake" messages to one another across connections whose strength can change, and they do much of this by releasing chemicals.

> [!question] Entry Prediction  
> Researchers remove nearly all the dopamine from key areas deep in a rat's brain. They then place a drop of sugar water on its tongue, and separately offer it food it could walk to.
>
> What do you predict for (a) its reaction to the sweet drop and (b) its effort to get food? Commit to both before reading on.

> [!check]- Answer & Why  
> (a) The pleasure reaction to the sweet drop stays. (b) The rat stops seeking food.
>
> If you predicted that both would disappear, that follows naturally from "dopamine is pleasure." The rest of the unit shows why that idea fails this test.

### Intuition to Formalism (Concreteness Fading)

#### The concrete scene

A rat cannot tell you that something tastes good, but its face and mouth respond in recognizable ways. A sweet taste draws rhythmic tongue movements and licking of the lips. A bitter taste draws gaping and head shaking.

Kent Berridge, Terry Robinson and colleagues used a toxin that destroys dopamine-producing neurons. In severely affected rats, dopamine in the main target areas fell by about 99%.

These rats stopped seeking food and water. They would have starved without being fed through a tube. Yet when a sweet liquid was put directly into their mouths, they still made the normal pleasure reactions, and bitter liquid still drew rejection.

In the illustration below, compare the **sweet drop** and **licking reaction** on the left with the **food nearby** and **no pursuit** on the right.

<!-- tapestry-visual:start id=ch07.it01.v1 -->
![Left: a rat licks its lips as a drop of sweet liquid enters its mouth. Right: the same rat sits motionless while food pellets lie a short distance away.](Attachments/ch07_it01_v1.jpg)
*Same dopamine-depleted rat: the reaction to sweetness remains, but the pursuit of food is gone.*
<!-- tapestry-visual:end id=ch07.it01.v1 -->

#### The representation

| Test | Rats with dopamine | Dopamine-depleted rats |
| --- | --- | --- |
| Sweet liquid in mouth | Pleasure reactions | Pleasure reactions remain |
| Bitter liquid in mouth | Rejection reactions | Rejection reactions remain |
| Food and water available | Seek and consume | Do not seek or consume |

The bitter row matters. It shows the depleted rats were not just licking at anything: their reactions still differed according to the taste.

The diagram below compresses the result.

```mermaid
flowchart LR
    D["Dopamine<br/>(nearly all removed in the lesion)"]
    T["Sweet taste in the mouth"] --> L["Liking:<br/>pleasure reaction"]
    F["Food to be obtained"] --> W["Wanting:<br/>pursuit"]
    D -. "not required for" .-> L
    D -- "supports" --> W
```

#### The abstract rule

> **If a response survives the removal of something, that thing is not required for the response. If a second response collapses in the same animals, the two responses can come apart.**

Applied here: pleasure and pursuit can separate, and dopamine is not required for the pleasure reaction.

### First-Principles Mechanism & Misconceptions

#### Worked example: testing the "pleasure chemical" claim

| Step | Reasoning | Why take this step |
| --- | --- | --- |
| 1. State the claim | "Dopamine is needed to produce pleasure." | A vague slogan cannot be tested until it says something. |
| 2. Derive a consequence | If so, removing dopamine should remove the pleasure reaction. | This names a result that would count against the claim. |
| 3. Check the result | Dopamine is almost gone, and the reaction to sweetness remains. | The expected loss did not happen. |
| 4. Judge necessity | Dopamine is not required for this reaction. | Something necessary cannot be removed while its effect carries on unchanged. |
| 5. Check pursuit | The same rats no longer seek food. | The lesion clearly did something, and it did not affect all responses equally. |
| 6. State the limits | A mouth reaction was measured, not a private feeling. | The conclusion should not outrun the measurement. |

#### Why can the two come apart?

A single behavior such as "eating something tasty" contains more than one job. One job is getting to the food. Another is reacting to its taste. A function that emerges from several interacting parts can lose one job while keeping another, if the jobs do not depend on exactly the same parts. The lesion shows that these two do not: dopamine loss hits pursuit hard and spares the taste reaction.

#### Boundary conditions

- **Movement is a possible confound.** Dopamine also matters for starting and controlling movement. Walking to food demands more movement than licking, so the lesion result alone cannot say how much of the failure to pursue is about wanting. The surviving pleasure reaction is the firmer half of the finding.
- **"Nearly all" is not "all."** The toxin spared a little dopamine and did not target every dopamine neuron.
- **Rats are not people.** In at least one taste study, people with Parkinson's disease (in which many dopamine neurons die) rated sweet tastes about as pleasant as comparison participants did. That fits the rat result, although their dopamine loss is only partial and treatment can complicate it.

#### Misconception: "Dopamine is the brain's pleasure chemical"

> [!question] Predict  
> Suppose the pleasure-chemical idea were right, and researchers **raised** dopamine signaling instead of removing it. What should happen to the pleasure reaction to sugar?

> [!check]- Answer & Why  
> It should get stronger. More of "the pleasure chemical" ought to mean more pleasure.

**Refute.** Researchers studied mice altered to have more dopamine signaling than usual. These mice went after a sweet treat more eagerly, but their pleasure reactions to sugar were no stronger. Removing dopamine did not erase the reaction, and adding to its signal did not boost it.

**Repair.** Replace "dopamine makes things feel good" with "dopamine helps drive pursuit, and a pleasure reaction can occur without it." Do not turn this into a new one-job slogan such as "dopamine is only the wanting chemical." You have just seen that it also matters for movement.

### Contrasting Cases

| Case | Pursuit | Pleasure reaction | What it can tell you |
| --- | --- | --- | --- |
| Dopamine severely depleted (rats) | Lost | Preserved | Dopamine is not required for the reaction |
| Dopamine signaling raised (mice) | Increased | Not increased | More pursuit need not mean more liking |
| **Non-example:** healthy hungry rat runs to sugar and licks it | Present | Present | Nothing about whether the two can separate |

The third row explains why the misconception is so tempting. When both responses always show up together, one cause seems enough. Only a case where one changes and the other does not can pull them apart.

#### Faded example: you finish the reasoning

Another research group studied mice genetically unable to make dopamine in their dopamine neurons. The mice were kept alive with a daily replacement treatment and tested after it had worn off. Offered plain water and sugar water, they drank less than normal mice overall but still favored the sugar water.

> [!question] Complete the steps
>
> 1. If dopamine were required to enjoy sweetness, these mice should ______.
> 2. What they did instead was ______.
> 3. Their lower overall drinking suggests ______.
> 4. One way this measurement differs from the rat study is ______.

> [!check]- Answer & Why
>
> 1. Show no preference for sugar water over plain water, because sweetness would offer them nothing extra.
> 2. Favor the sugar water. This counts against dopamine being required to respond positively to sweetness.
> 3. Something about seeking or consuming was weakened. A lower total alone does not say whether wanting, movement or both were responsible.
> 4. It measured a **choice** between bottles, not mouth reactions to a taste. A different method pointing the same way is converging evidence, but preference is not a direct reading of felt pleasure.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Describe the dopamine-depletion finding and explain why it leads to two conclusions.

> [!check]- Answer & Why  
> Rats with severely depleted dopamine stopped seeking food but still reacted with pleasure to a sweet taste in the mouth.
>
> First, dopamine is not required for the pleasure reaction, **because** the reaction survived its near-total removal from the key areas. Second, pleasure and pursuit can come apart, **because** one was lost while the other remained in the same animals.

> [!question] 2. Discrimination  
> Which measure is about wanting and which about liking?
>
> - (a) How many times a person presses a button to earn a square of chocolate
> - (b) How pleasant the person rates the chocolate while it is in their mouth
>
> If a treatment raised (a) and left (b) unchanged, what could you conclude?

> [!check]- Answer & Why  
> (a) measures wanting, since it is effort to obtain something. (b) measures liking, since it is the response once the thing is there.
>
> The treatment changed pursuit without a detected change in liking. You could not conclude anything about dopamine unless the treatment's effect on dopamine had been established. "No detected change" also depends on the measure being sensitive enough.

> [!question] 3. Novel transfer  
> A headline says: "Brain scans show this app floods you with the pleasure chemical, proving you love using it." The study used fMRI and found more activity in an area that receives dopamine. Judge the claim.

> [!check]- Answer & Why  
> The headline goes far beyond the study.
>
> - fMRI records a BOLD signal, which is tied to blood flow. It does not measure dopamine.
> - Going from "this area was more active" to "dopamine flooded it" to "people felt pleasure" is reverse inference, and many processes could raise the signal.
> - Even a real measure of dopamine release would not show pleasure, because a pleasure reaction does not require dopamine and pursuit can rise without more liking.
>
> To support "you love using it," you would at least need a measure of liking, taken separately from how often or how hard people seek the app.

> [!question] 4. Spiral link: the neuron  
> A neuron sends spikes. Where does dopamine fit into that picture?

> [!check]- Answer & Why  
> Dopamine is one of the chemicals that certain neurons release to affect other neurons. The spike is the pulse traveling along the sending neuron, and dopamine is part of how that neuron's activity reaches others. It is not itself a feeling.

> [!question] 5. Spiral link: dissociations  
> Is the depleted-rat result a **double** dissociation between wanting and liking? Explain.

> [!check]- Answer & Why  
> No. It is a **single** dissociation: one manipulation disrupted pursuit and spared the pleasure reaction.
>
> A double dissociation would also need the opposite pattern, where a different lesion or treatment disrupts the pleasure reaction while leaving pursuit intact. Without it, one alternative stays open for the pursuit loss: seeking food may simply be harder, or need more movement, than licking.

### Retention Anchors

**Primitives**

- **Dopamine:** a signaling chemical released by certain neurons.
- **Wanting:** pursuit of something.
- **Liking:** the pleasure reaction to it.

**Causal edges**

- Severe dopamine depletion → food seeking stops.
- Severe dopamine depletion → pleasure reaction to sweetness remains.
- Raised dopamine signaling in mice → more pursuit, no stronger pleasure reaction.

**Refuted misconception**

- ~~Dopamine is the brain's pleasure chemical.~~ It is not required for the pleasure reaction.

**One-line memory hook:** *The rat that would not walk to food still licked its lips at sugar.*

## Prediction Errors: Dopamine as a Teaching Signal

## Prediction Errors: Dopamine as a Teaching Signal

### Advance Organizer

A headline says: *"Brain scan shows chocolate floods your pleasure centre with dopamine. The tastier the treat, the bigger the hit."* By the end of this unit you can test the second sentence with subtraction.

**Goal.** Given a reward, what was expected and a learning history, you will predict whether many dopamine neurons briefly fire **more**, fire **less** or **do not change**, and when.

**Refreshers**

- **Wanting without liking (ch07.it01):** dopamine, a signaling chemical, is tied more closely to *wanting* (pursuit) than to *liking* (the pleasure reaction). Animals with severe dopamine loss can still show liking reactions to sweet tastes while failing to pursue food.
- **Arithmetic:** you need subtraction, including negative results, and multiplying by a fraction.

**Words used here**

| Word | Plain meaning |
| --- | --- |
| Reward | Something worth getting, such as juice for a thirsty animal |
| Cue | A signal, such as a light, that can come before a reward |
| Trial | One round of the experiment |
| Midbrain | A small area deep near the base of the brain, home to many dopamine neurons |
| Baseline | A neuron's usual firing rate when nothing new is happening |
| Burst / dip | A brief rise above, or fall below, baseline |

**When the procedure applies:** brief changes in dopamine firing around rewards and the cues that predict them. It is a model of one well-studied signal, not of everything dopamine does.

> [!question] Entry Prediction  
> A trained monkey is in one of two situations:
>
> - **A:** it receives 10 drops of juice that it fully expected.
> - **B:** it receives 2 drops of juice out of nowhere.
>
> Which produces the bigger dopamine burst at the moment the juice arrives?

> [!check]- Answer & Why  
> **B.** The rule "nicer reward, bigger burst" picks A, and it fails. In A nothing is new: the monkey expected 10 and got 10. In B it expected nothing and got 2. The burst follows the **gap** between what arrived and what was expected, not the size of the treat alone.

### Conceptual Why + Worked Example

#### Start with three recordings

In experiments led by Wolfram Schultz in the 1990s, researchers recorded spikes from single midbrain dopamine neurons in monkeys. A single recording is noisy, so they combined many trials to separate a steady pattern from lucky hits (ch00.it07).

| Situation | When the light comes on | When juice is due |
| --- | --- | --- |
| Juice arrives by surprise, no light | (no light) | Burst |
| After many light-then-juice trials | Burst | Little or no change |
| Trained, but juice is withheld | Burst | Dip |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 380" width="100%" role="img" font-family="sans-serif">  
<title>Dopamine neuron firing in three cases (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="380" fill="`#ffffff`" />  
<text x="10" y="22" font-size="14" font-weight="bold" fill="`#111111`">Firing over time (svg_diagram)</text>  
<text x="268" y="48" font-size="13" text-anchor="middle" fill="`#111111`">Light time</text>  
<text x="488" y="48" font-size="13" text-anchor="middle" fill="`#111111`">Juice time</text>  
<line x1="268" y1="56" x2="268" y2="340" stroke="`#999999`" stroke-dasharray="4 4" />  
<line x1="488" y1="56" x2="488" y2="340" stroke="`#999999`" stroke-dasharray="4 4" />  
<line x1="190" y1="120" x2="620" y2="120" stroke="`#bbbbbb`" />  
<line x1="190" y1="210" x2="620" y2="210" stroke="`#bbbbbb`" />  
<line x1="190" y1="300" x2="620" y2="300" stroke="`#bbbbbb`" />  
<text x="10" y="116" font-size="13" fill="`#111111`">1. Surprise juice</text>  
<text x="10" y="134" font-size="12" fill="`#555555`">(no light)</text>  
<text x="10" y="206" font-size="13" fill="`#111111`">2. Trained: light, juice</text>  
<text x="10" y="296" font-size="13" fill="`#111111`">3. Trained: light,</text>  
<text x="10" y="314" font-size="13" fill="`#111111`">juice withheld</text>  
<path d="M190 120 L478 120 L486 70 L498 70 L508 120 L620 120" fill="none" stroke="`#1f5fbf`" stroke-width="3" />  
<path d="M190 210 L258 210 L266 160 L278 160 L288 210 L620 210" fill="none" stroke="`#1f5fbf`" stroke-width="3" />  
<path d="M190 300 L258 300 L266 250 L278 250 L288 300 L478 300 L488 322 L518 322 L528 300 L620 300" fill="none" stroke="`#1f5fbf`" stroke-width="3" />  
<text x="508" y="85" font-size="12" fill="`#111111`">burst</text>  
<text x="508" y="195" font-size="12" fill="`#111111`">no change</text>  
<text x="528" y="325" font-size="12" fill="`#111111`">dip</text>  
<text x="190" y="362" font-size="12" fill="`#555555`">Grey line = baseline. Simplified sketch, not measured data.</text>  
</svg>

Compare rows 1 and 2. The juice is the same, but the response at juice time differs. A simple "pleasure meter" cannot explain that.

#### Why subtraction?

We want one number that says how wrong the expectation was. **Expected reward** is what you predicted. **Received reward** is what actually arrived.

| The number should be | When |
| --- | --- |
| Zero | Things go as predicted |
| Positive | Things go better than predicted |
| Negative | Things go worse than predicted |
| Larger in size | The prediction was further off |

Subtraction does all four. This number is the **reward prediction error**:

$$
\text{error} = \text{received} - \text{expected}
$$

A positive error matches a burst, zero matches no change, and a negative error matches a dip.

#### Why move only part of the way?

An error is useful if it improves the next prediction. One outcome might be a fluke, so the model moves the expectation only a **fraction** of the way toward what happened:

$$
\text{new expectation} = \text{old expectation} + \text{fraction} \times \text{error}
$$

The fraction lies between 0 and 1. At 0 you never learn. At 1 you jump to the latest outcome and chase every lucky hit. In between, the new expectation lands between the old one and the latest result.

This is a feedback loop: each correction changes the size of the next error. "Teaching signal" means that the error tells a learner which way, and how far, to correct. This unit does not cover how brain tissue carries out that correction.

#### Why the burst shifts to the cue

Apply the same subtraction to **news**. Let $V$ be the reward that the light has come to predict.

- **When the light appears:** it arrives at an unpredictable time, so just before it you expected about 0. The light raises your outlook to $V$. Error $= V - 0$.
- **When juice is due:** now you expect $V$. Error $= \text{received} - V$.

At first the light predicts nothing ($V = 0$), so all the surprise is at the juice. As $V$ grows, the error at the light grows and the error at the juice shrinks. This is the **signal shift to the predicting cue**.

```mermaid
flowchart TD
    A["Start with V, the reward the light predicts"] --> B["Light appears: error = V minus 0"]
    B --> C["Juice time: error = received minus V"]
    C --> D{"Sign of juice-time error?"}
    D -->|Positive| E["Burst"]
    D -->|Zero| F["No change"]
    D -->|Negative| G["Dip"]
    E --> H["New V = V + fraction × error"]
    F --> H
    G --> H
    H -->|Next trial| A
```

Only the juice-time error updates $V$, because what follows the light is what tests the light's prediction.

#### Worked example: learning from scratch

A light is followed by 10 drops of juice. The starting value is $V = 0$, and the learning fraction is 0.5.

**Trial 1**

1. Light: $0 - 0 = 0$. *Why: the light means nothing yet.*
2. Juice: $10 - 0 = +10$, a large burst. *Why: the juice is a complete surprise.*
3. Update: $0 + 0.5 \times 10 = 5$. *Why: move halfway toward what happened.*

**Trial 2**

1. Light: $5 - 0 = +5$. *Why: the light now promises something.*
2. Juice: $10 - 5 = +5$. *Why: half the juice was already expected.*
3. Update: $5 + 0.5 \times 5 = 7.5$.

| Trial | $V$ before | Error at light | Error at juice | $V$ after |
| --- | --- | --- | --- | --- |
| 1 | 0 | 0 | +10 | 5 |
| 2 | 5 | +5 | +5 | 7.5 |
| 3 | 7.5 | +7.5 | +2.5 | 8.75 |
| 4 | 8.75 | +8.75 | +1.25 | 9.375 |
| Much later | about 10 | about +10 | about 0 | about 10 |
| Then juice withheld | 10 | +10 | **−10** | 5 |

When the juice arrives, the two errors add to 10 on every trial. In this model, the surprise is divided differently between light and juice as learning proceeds.

The numbers are in "drops of juice," not spikes. Use them to predict direction and rough relative size, not exact firing rates.

### Faded Example

The monkey has fully learned that the light means 10 drops ($V = 10$). From now on it gets only **6 drops** every time. The learning fraction is 0.5.

> [!question] Fill in the blanks
>
| Trial | $V$ before | Error at light | Error at juice | $V$ after |
| --- | --- | --- | --- | --- |
| A | 10 | +10 | 6 − 10 = −4 | 10 + 0.5 × (−4) = 8 |
| B | 8 | ___ | ___ | ___ |
| C | ___ | ___ | ___ | ___ |
>
> Then explain: is 6 drops of juice "good news" to these neurons?

> [!check]- Answer & Why
>
| Trial | $V$ before | Error at light | Error at juice | $V$ after |
| --- | --- | --- | --- | --- |
| B | 8 | +8 | −2 | 7 |
| C | 7 | +7 | −1 | 6.5 |
>
> **Why:** the light's error equals the current $V$, and the juice error is $6 - V$. Six drops is still juice, yet the model predicts a **dip** at delivery because it is less than expected. The dips shrink as the expectation moves toward 6.

### Boundary Conditions & Failure Modes

#### Chance rewards

Suppose the light is followed by 10 drops in about 500 of every 1,000 trials and by nothing in the rest. A settled expectation sits around 5. Delivery then gives about +5 and omission about −5, which averages near zero over many trials.

$V$ keeps wobbling because each outcome moves it. A small fraction wobbles less but adapts more slowly to a real change. Recordings broadly fit this pattern: cues that predicted juice more often drew larger bursts, and the juice itself then drew smaller ones.

#### Where the simple model breaks or needs care

| Situation | Why care is needed |
| --- | --- |
| Large negative errors | A firing rate cannot fall below zero, so a dip has less room than a burst |
| The cue is itself predicted by an earlier signal | The surprise moves to the earliest unpredicted signal that reliably predicts reward |
| The cue is unreliable or goes unnoticed | Little or no prediction attaches to it |
| Reward comes early or late | These formulas have no clock, so they cannot fully describe timing surprises |
| "This is all dopamine does" | The rule describes a common pattern in many dopamine neurons, not every role of dopamine |

#### Back to the broken headline

*"The brain's pleasure centre lit up on fMRI, showing a dopamine rush from chocolate."*

| Claim | Problem |
| --- | --- |
| "fMRI showed dopamine" | fMRI measures the BOLD blood-flow signal, not dopamine |
| "Neurons there fired more" | BOLD is not a direct count of output spikes and also reflects input and local processing |
| "This is the pleasure centre" | A region can serve several functions and works within a network |
| "The activation proves pleasure" | This is reverse inference: the same activation can occur for other reasons |
| "Tastier means more dopamine" | For the brief signal in this unit, expectation matters too |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: three surprises  
> A monkey currently expects 8 drops after a light ($V = 8$). The learning fraction is 0.5. On three trials in a row it receives **12**, then **0**, then **8** drops.
>
> For each trial, give the error at the light, the error at the juice and the new $V$. Why does the third trial differ from an ordinary, fully expected 8-drop reward?

> [!check]- Answer & Why
>
| Trial | $V$ before | Error at light | Error at juice | $V$ after |
| --- | --- | --- | --- | --- |
| 1 | 8 | +8 (burst) | 12 − 8 = +4 (burst) | 10 |
| 2 | 10 | +10 (burst) | 0 − 10 = −10 (dip) | 5 |
| 3 | 5 | +5 (burst) | 8 − 5 = +3 (burst) | 6.5 |
>
> **Why:** the omission in trial 2 lowered the expectation to 5. The same 8 drops that once matched expectation are now better than predicted, so they produce a burst.

> [!question] Transfer 1: a signal before the signal  
> After light-then-juice is well learned, a bell starts sounding at unpredictable times, always shortly before the light. What happens on the first bell trial, and after much training? What if the juice is then withheld?

> [!check]- Answer & Why  
> **First trial:** the bell means nothing yet, so there is no error at the bell. The light still produces a burst and the expected juice produces little change.
>
> **After training:** the burst is at the bell. The light and juice are both predicted, so they produce little or no change.
>
> **Juice withheld:** burst at the bell, no change at the light, dip when juice was due. **Why:** each moment is judged against what was expected just before it. (A full calculation would need an extra learned value for the bell, but the logic is the same.)

> [!question] Transfer 2: a new headline  
> *"Your phone's buzz gives a bigger dopamine hit than the message, proving you enjoy alerts more than friends."* The article reports no dopamine measurement. Judge both parts.

> [!check]- Answer & Why  
> **First part: plausible but unproven.** If a buzz arrives unpredictably and reliably signals something rewarding, the model allows a burst at the buzz and a smaller one at an expected message. Messages vary, though, and an unexpectedly good one could still produce a positive error. Without a measurement, none of this is shown for these people.
>
> **Second part: not supported.** A burst at a cue is not a reading of enjoyment. It can reflect a change in expected reward. The claimed-mechanism check and the gap between wanting and liking both block the leap to "enjoy more."

### Retention Anchors

**Decision triggers**

- Someone says "dopamine hit": ask **"compared with what expectation?"**
- A cue predicts a reward: check **two moments**, the cue and the reward.
- A headline shows a brain scan: ask **what was actually measured**.

**Invariants**

- $\text{error} = \text{received} - \text{expected}$
- $\text{new expectation} = \text{old} + \text{fraction} \times \text{error}$
- Better than expected: burst. As expected: no change. Worse: dip.

**Common error traps**

- "Nicer reward, bigger burst": a large expected reward can produce less than a small surprise.
- "No burst, so no pleasure": a fully predicted treat can still be liked.
- "The burst travels to the cue, so the reward stops mattering": a bigger, smaller or missing reward still produces an error.
- "A scan lit up, so dopamine neurons fired": BOLD measures neither.

**Next Steps:** continue to ch07.it03, *Reward Loops: Where Dopamine Meets Plasticity*.

## Reward Loops: Where Dopamine Meets Plasticity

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

## One Chemical, Many Jobs: Neuromodulation

## One Chemical, Many Jobs: Neuromodulation

*Chapter 7: Dopamine Beyond Pleasure · Unit 42 of 46*

### Advance Organizer

In *Reward Loops: Where Dopamine Meets Plasticity*, a brief dopamine signal helped decide which recently active synapses changed. This unit zooms out to ask **what kind of thing a brain chemical is**.

The problem it solves is a common shortcut. Headlines say "dopamine, the pleasure chemical" or "oxytocin, the love hormone", as if each molecule carried a feeling inside it.

Two earlier ideas help:

- **The neuron (a cell that sends pulses):** a pulse travels along one cell, which then typically releases a chemical onto other cells.
- **Many-to-many:** one region takes part in many jobs, and one job uses many regions. Here you will see that **one chemical** also takes part in many jobs.

> [!question] Entry Prediction  
> Prairie voles usually form lasting pair bonds. Oxytocin has been nicknamed the "love hormone". A **receptor** is the protein on a cell that a chemical docks onto, like a lock for a key.
>
> Researchers breed voles that have **no working oxytocin receptor**. What do you predict?
>
> - (a) They never bond with a partner.
> - (b) They still bond with a partner.
> - (c) They lose all social and parenting behaviour.
>
> Commit to one, and say why.

> [!check]- Answer & Why  
> **(b).** In a 2023 study, voles bred without the receptor still preferred their partner over an opposite-sex stranger, and parents still cared for their young.  
> [nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov/36708707/)  
> This surprised researchers, because experiments in the 1990s that blocked the receptor with drugs had stopped voles from bonding.  
> [ucsf](https://www.ucsf.edu/news/2023/01/424656/fresh-questions-about-oxytocin-love-hormone-behind-pair-bonding)  
> On the claim-strength ladder, the new result says this receptor is **not necessary** for bonding in animals that develop without it. It does **not** say oxytocin plays no role. A brain that grows up without one route may use others, which is the idea of degeneracy.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete case

**Acetylcholine** is a chemical that nerves release.

- At an arm muscle, it makes the muscle **contract**.
- At the heart, it makes the beat **slow down**.

The molecule is identical in both places. The muscle and the heart carry **different kinds of receptor**, wired to different machinery inside the cell. "Acetylcholine means *go*" and "acetylcholine means *calm down*" are therefore both wrong as general statements.

#### Step 2: Two styles of signalling

So far you have mostly met fast signalling: one neuron releases a neurotransmitter at a synapse, and the next cell is pushed toward firing (excitatory) or away from it (inhibitory) within a few thousandths of a second.

**Neuromodulation** is slower, broader tuning. A released chemical changes **how strongly cells respond to other signals**, or **how readily their synapses change**. Its effects can reach many cells and can last from fractions of a second to minutes or longer.

<!-- tapestry-visual:start id=ch07.it04.v1 -->
![Left panel: a note passed between two workers. Right panel: a dial changes lighting over several desks, where workers react differently and one is unaffected.](Attachments/ch07_it04_v1.webp)
*A note delivers one message; a dial changes the conditions under which many people work.*
<!-- tapestry-visual:end id=ch07.it04.v1 -->

**How the picture maps:** the note is fast synaptic signalling, the dial is neuromodulation, and each worker's reaction depends on that cell's receptors.

**Where it breaks:** a brain chemical does not fill the whole "room". It reaches only the places where it is released and affects only cells with matching receptors. "Fast" and "modulating" also describe **what a chemical does at a given receptor**, so one chemical can do both.

#### Step 3: The same idea for dopamine

A common receptor grouping splits dopamine receptors into two families. As a simplified rule:

- **D1-like** receptors tend to make a cell respond **more** to its other inputs.
- **D2-like** receptors tend to make it respond **less**.

Both are plentiful in the **striatum**, the main input area of the basal ganglia (the deep structures in your cortex–basal ganglia loop).

```mermaid
flowchart LR
    DA["Same chemical: dopamine"]
    DA --> P1["Place: striatum"]
    DA --> P2["Place: frontal cortex"]
    P1 --> R1["D1-like receptor:<br/>tends to boost response"]
    P1 --> R2["D2-like receptor:<br/>tends to dampen response"]
    R1 --> J1["Outcome depends on circuit and context:<br/>starting movement, learning from outcomes"]
    R2 --> J1
    P2 --> J2["Outcome depends on receptor and amount:<br/>holding information in mind"]
```

#### Step 4: The abstract rule

$$
\text{effect} = f(\text{chemical},\ \text{place},\ \text{receptor},\ \text{context})
$$

Read this as "the effect depends on all four together". It is a thinking rule, not an equation you can calculate.

| Question to ask | What it means | Acetylcholine example |
| --- | --- | --- |
| **Where** does it act? | Which tissue or circuit | Arm muscle or heart |
| **On which receptor?** | Which lock the key fits | Two different receptor types |
| **In what context?** | Current amount, current activity, the situation | The heart's rate also depends on other signals arriving |

### First-Principles Mechanism & Misconceptions

#### Why a chemical carries no built-in feeling

1. A neuron releases the chemical. **Why it matters:** release happens in particular places, not everywhere.
2. Only cells with matching receptors respond. **Why:** without a dock, the molecule has no way to act on that cell.
3. The receptor triggers changes inside the cell. **Why:** the receptor, not the molecule's "meaning", sets whether response is boosted, dampened or made easier to change.
4. That cell belongs to a circuit. **Why:** behaviour comes from what the circuit does through many connected parts.

A feeling is not stored in step 1. Whatever you experience emerges from steps 2 to 4 across interacting circuits.

#### Worked example: judging a headline

*Invented headline:* "Dopamine released when people hear favourite songs. Music works on pleasure, and dopamine **is** pleasure."

| Step | Reasoning | Why take this step |
| --- | --- | --- |
| 1. Separate finding from gloss | "Dopamine was released" is a finding; "dopamine is pleasure" is an interpretation | A study can support the first without the second |
| 2. Ask where | Which area? Release in one place says little about another | Place changes the job |
| 3. Ask what else fits | Release could relate to anticipating a favourite part, learning, or the song grabbing attention | Rival explanations must be weighed |
| 4. Downgrade | "Dopamine signalling is **involved** in responses to favourite music" | "Involved" is the rung this design can reach |

Also check **how** release was measured. An ordinary fMRI scan tracks blood oxygen. It measures neither firing directly nor which chemical was released. A "lit up reward area" does not show dopamine, and reasoning backward from that area to "pleasure" is reverse inference.

#### Misconception 1: "Dopamine is the pleasure chemical"

> [!question] Predict  
> Rats have most of their dopamine supply to the forebrain destroyed. A sweet liquid is placed in their mouths. Rats show characteristic licking reactions to tastes they like. Do those reactions disappear? Will the rats still go and get food?

> [!check]- Answer & Why  
> **Refute:** in classic experiments by Berridge and Robinson, the liking reactions to sweetness remained, but the rats did not seek food on their own.
>
> **Why:** wanting (pursuit) was badly impaired while liking (the pleasure reaction) was preserved. That is a single dissociation, and it means this dopamine supply is not necessary for the basic liking reaction.
>
> **Repair:** dopamine matters for pursuit and learning. "Dopamine = pleasure" merges things a lesion can pull apart.

Dopamine also does jobs that "pleasure" cannot describe:

- **Movement.** In Parkinson's disease, dopamine-releasing neurons that supply the striatum die, and starting movements becomes hard. The medicine L-DOPA, which the brain turns into dopamine, eases this. It is not simply a happiness pill.
- **Salience** (how strongly something stands out and demands attention). Some dopamine cells are activated by unpleasant events as well as rewarding ones. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC3032992/)
- **Different effects from one drug.** Some Parkinson's medicines that stimulate dopamine receptors help movement and, in a minority of patients, also trigger compulsive gambling or shopping. The drug reaches more than one circuit.

#### Open questions about dopamine's roles

Science has not finished this story.

| Reasonably well supported | Still being worked out |
| --- | --- |
| Many dopamine neurons show reward-prediction-error-like pulses | Whether that one idea is enough: critics argue the signal may reflect salience, novelty, or learning that looks backward [thetransmitter](https://www.thetransmitter.org/dopamine/reconstructing-dopamines-link-to-reward/) |
| Dopamine matters for both movement and learning | How one chemical serves learning and also fast, moment-to-moment movement [frontiersin](https://www.frontiersin.org/journals/cellular-neuroscience/articles/10.3389/fncel.2025.1538500/full) |
| Dopamine neurons differ from one another | How many distinct signals there are, and what each one carries |

An open question does not mean "anything goes". The evidence already rules out the simple "dopamine is pleasure" equation, even while researchers argue about the better account.

#### Misconception 2: "Eating dopamine foods tops up pleasure"

> [!question] Predict  
> Bananas contain some dopamine. Does eating one deliver that dopamine into your brain?

> [!check]- Answer & Why  
> **Refute:** no. The **blood-brain barrier** is a tightly controlled lining of the brain's blood vessels, and dopamine does not readily get through it, which is why Parkinson's is treated with L-DOPA instead.  
> [image-ppubs.uspto.gov](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4933324)  
> **Why the "building block" version also fails:** your brain makes dopamine from **tyrosine**, an ingredient found in protein foods. Tyrosine does get in, but neurons regulate how fast they convert it and when they release the product. In a well-fed person, extra ingredient does not simply become extra signal.
>
> **Boundary condition:** supply is not irrelevant. In rats, a mixture that lowered brain tyrosine also reduced dopamine function. Preventing a shortage is different from boosting above normal.  
> [nature](https://www.nature.com/articles/1300835.pdf)  
> **Repair:** even a real rise in dopamine would not be a top-up of pleasure, because the effect still depends on place, receptor and context.

#### More is not automatically better

In parts of the frontal cortex, animal and human studies suggest a rough **inverted-U**: too little or too much dopamine signalling can each impair holding information in mind. The best amount differs between people and tasks, so "boosting" can help one person and hinder another.

### Contrasting Cases

| Case | Same chemical? | What differs | What happens | Lesson |
| --- | --- | --- | --- | --- |
| Acetylcholine: arm muscle vs heart | Yes | Receptor | Contraction vs slowing | Receptor can reverse the effect |
| Dopamine: movement circuit vs outcome learning | Yes | Circuit and timing | Helps movement vs helps change synapses | One chemical, many jobs |
| Oxytocin: womb vs brain | Yes | Place | Helps contractions in labour vs takes part in social behaviour | "Love hormone" leaves out most of the story |
| **Non-example:** one neuron briefly exciting the next at a single synapse | Not the point here | Fast and local | Passes a quick "push toward firing" | This is ordinary transmission, not modulation |

The non-example matters. Not every chemical signal is neuromodulation.

The first three rows also warn against a regional shortcut. Calling the striatum "the pleasure centre" repeats the chemical mistake with a brain area, since it takes part in movement, habit and outcome learning while working with other regions.

### Exit Check (Unassisted Production)

Answer from memory before opening anything.

> [!question] 1. Mechanism recall  
> Explain how one chemical can boost one cell's response and dampen another's.

> [!check]- Answer & Why  
> The two cells carry different receptor types, and each receptor is wired to different machinery inside its cell. The molecule acts as a key; the receptor and the cell determine what turning it does. The effect on behaviour then also depends on the circuit and the context.

> [!question] 2. Discrimination  
> Which statement is better supported, and why?
>
> - A: "Dopamine signalling in a particular circuit is involved in learning which actions pay off."
> - B: "Dopamine is the molecule of enjoyment."

> [!check]- Answer & Why  
> **A.** It names a place or circuit, a specific job, and a modest claim strength. B assigns one feeling to a molecule everywhere. Lesioned rats that still show liking reactions count against B, as do dopamine's roles in movement and salience.

> [!question] 3. Novel transfer  
> An advert says: "Acetylcholine is the memory chemical. Our gum raises it, so healthy students will remember more of everything." Give at least three reasons for doubt.

> [!check]- Answer & Why  
> Any three of these:
>
> - **One chemical, one job is wrong.** Acetylcholine also acts on muscles and the heart.
> - **Place and receptor are missing.** Does the gum's effect reach the relevant brain circuits at all?
> - **Delivery is assumed.** Swallowing or chewing something does not show that brain signalling rises.
> - **More is not automatically better.**
> - **Promised versus demonstrated effect.** "Remember more of everything" needs a comparison with a control gum, random assignment and memory tests across different kinds of material. Expectation alone could change results.
>
> Acetylcholine does take part in attention and learning. The weak step is going from "takes part" to "this gum improves memory".

> [!question] 4. Spiral link  
> How is "the love hormone" like calling one brain region "the memory centre"? Use the vole study or many-to-many.

> [!check]- Answer & Why  
> Both turn a many-to-many relationship into one-to-one. A region serves several jobs and a job uses several regions. Likewise, oxytocin does several things, and bonding does not rest on one molecular route: voles without the oxytocin receptor still bonded. Both labels hide reuse and degeneracy.

### Retention Anchors

**Primitives**

- **Neuromodulation:** slower, broader tuning of how cells respond and change.
- **Receptor:** the dock that determines what a chemical does to a cell.
- **Salience:** how much something demands attention.

**Causal edges**

- Chemical released in a place → acts on cells with matching receptors → changes their response or plasticity → the circuit and context shape behaviour.
- Same chemical + different receptor or place → possibly different, even opposite, effect.

**Refuted shortcuts**

- ✗ Each chemical carries one emotion.
- ✗ Dopamine is pleasure. It relates to wanting, learning, movement and salience.
- ✗ Dopamine foods top up pleasure.
- ✗ An fMRI "glow" shows dopamine or directly shows firing.

**The three questions:** *Where does it act? On which receptor? In what context?*

**Coming next:** you will use these questions to audit a "dopamine detox" claim.

## Audit a 'Dopamine Detox' Claim

## Audit a 'Dopamine Detox' Claim

### Advance Organizer

**Goal.** Take one catchy sentence that mixes *what you will do* with *what a brain chemical will do*, split it, and judge each part on its own.

**Use this procedure when** a claim names a habit or activity (screen break, sugar fast, cold shower) and also names a chemical or inner mechanism ("resets," "floods," "rebalances").

**What you need from earlier:**

- **Neuromodulation:** one chemical can do many jobs, tuning brain activity more slowly and broadly, with effects that depend on where it acts and which receptor (docking site) receives it.
- **Headline repair:** you rewrite a claim downward until it says no more than the study design can support.

**Two new terms:**

| Term | Plain meaning | Question to ask |
| --- | --- | --- |
| **Behavioral claim** | A promise about what people do, feel, or score | "Could I check this by watching, asking, or testing people?" |
| **Neurochemical claim** | A promise about what a brain chemical does | "Did anyone measure the chemical?" |

The second idea introduced here is the **unmeasured-mechanism flag**: a note you attach when a claim names an inner cause that nobody measured. It means "not shown," which is different from "shown false."

> [!question] Entry Prediction  
> Jo spends Sunday with no screens. On Monday she studies with fewer interruptions and says, "My dopamine reset." What has Jo observed, and what has she only assumed?

> [!check]- Answer & Why  
> **Observed:** fewer interruptions on one Monday. **Assumed:** a change in dopamine, and that Sunday caused the Monday result.
>
> **Why:** Jo can count interruptions, but she cannot feel or count her dopamine. With one person and no comparison, a good night's sleep, a quieter Monday, or expecting to do better could also explain it. The natural mistake is to let the real behavior change "prove" the chemical story.

### Conceptual Why

Start with the concrete case. Jo's phone is in a drawer. It cannot buzz, so it cannot pull her attention, and she cannot tap it out of habit. That story explains a calmer day **without mentioning any chemical**.

So the sentence contains two claims that can succeed or fail separately:

```mermaid
flowchart TD
    A["Claim: a day without screens resets your dopamine"] --> B["Behavioral claim: a screen-free day changes what you do later"]
    A --> C["Neurochemical claim: the day resets dopamine"]
    B --> D["Check: compare people, count behavior"]
    C --> E["Check: was dopamine measured?"]
    D --> F["Verdict on the habit"]
    E --> G["Verdict on the chemistry, with a flag if unmeasured"]
```

The diagram below the claim has no arrow from one verdict to the other. A screen break could help for ordinary reasons while the dopamine story is wrong.

**The procedure:**

1. **Split** the sentence into its promises. If the behavior payoff is only implied, write the most modest version and note that the wording is yours.
2. **Sort** each promise as behavioral or neurochemical.
3. **List what was measured.** Flag any named mechanism that was not.
4. **Judge the behavioral claim** by its comparison, its size, and how well the evidence matches the promise.
5. **Judge the neurochemical claim** against what is known about the chemical.
6. **Rewrite** as two separate sentences.

### Worked Example: "A day without screens resets your dopamine"

**Step 1: Split.** The action is "a day without screens." The stated result is "resets your dopamine." The implied payoff, in our wording, is "you will reach for your phone less afterward."  
*Why:* the payoff is what people care about, and it can be tested.

**Step 2: Sort.**

- Behavioral: "One screen-free day reduces phone checking the following week."
- Neurochemical: "One screen-free day resets dopamine."

*Why:* phone logs can test the first. They cannot test the second.

**Step 3: List what was measured.** The slogan reports no measurement at all. Attach the **unmeasured-mechanism flag** to "resets dopamine."  
*Why:* a confident verb is not a measurement.

**Step 4: Judge the behavioral claim.** A good test would randomly assign people to a screen-free day or a comparison activity, then record phone checking afterward.

A related trial exists, but it tested something else. It blocked mobile internet on phones for two weeks, and reported better well-being, mental health, and sustained attention. Read its limits: [academic.oup.com](https://academic.oup.com/pnasnexus/article/4/2/pgaf017/7997178)

- Only 119 of the 467 people who committed (25.5%) met the study's standard for sticking with it. [academic.oup.com](https://academic.oup.com/pnasnexus/article/4/2/pgaf017/7997178)
- Participants knew the study concerned smartphone use, so expectations may have shaped results. [usrtk](https://usrtk.org/healthwire/blocking-mobile-phone-internet-may-boost-mood-mental-health-attention/)
- It tested two weeks of one restriction, not one screen-free day.

*Verdict:* fewer checks *during* the day is very plausible, since the phone is out of reach. Lasting change from one day is unproven. **[Inference]** A habit built over many repetitions is unlikely to be erased by one day without its cues.

**Step 5: Judge the neurochemical claim.** "Reset" suggests a tank that drains with fun and refills with boredom.

| Tank story | What you already know |
| --- | --- |
| Dopamine is pleasure fuel | It is a signaling chemical, linked more to wanting than to liking |
| Fun drains a stored supply | Brief rises and dips track expected versus received reward, and cells keep making and recycling the chemical |
| Avoiding screens switches it off | You still move, eat, predict, and learn on a screen-free day |
| One level describes the whole brain | Effects depend on location and receptor |

*Verdict:* flagged as unmeasured, and the tank version fits poorly with known biology. Health writers have made the same point: avoiding stimulating activities does not actually lower dopamine levels. [health.harvard.edu](https://www.health.harvard.edu/blog/dopamine-fasting-misunderstanding-science-spawns-a-maladaptive-fad-2020022618917)

**Step 6: Rewrite.**

> "A screen-free day removes phone cues for that day; whether it changes later habits needs testing. No dopamine reset has been shown."

### Why a Brain Scan Would Not Automatically Remove the Flag

Suppose someone adds: "But scans show the reward area lights up!"

- **fMRI tracks blood, not dopamine.** Its BOLD signal reflects blood-oxygen changes that follow neural activity, mostly tied to incoming signals and local processing. It is also delayed by seconds.
- **Several chemicals are at work in the same place.** Dopamine may contribute to the signal, but an ordinary BOLD blob cannot say how much was released.
- **"Reward area" is a nickname.** This deep region, part of the basal ganglia, also responds to surprising or important events. Seeing it active does not tell you the person felt pleasure (reverse inference).
- **It does not work alone.** It is one part of loops linking it with the cortex, the brain's outer layer.

### Faded Example

**Headline:** "Scans show the reward area lights up when your phone buzzes, so notifications flood you with dopamine, and muting them will sharpen your focus."

The study behind it (invented for practice): 20 adults heard their own notification sound and a neutral tone while being scanned. The region's signal was higher for the notification.

> [!question] Complete the missing steps
>
> 1. **Split:** (a) the reward area responds more to the buzz; (b) ______; (c) ______.
> 2. **Sort:** (a) is a scan observation. (b) is ______. (c) is ______.
> 3. **Measured:** ______. Flag: ______.
> 4. **Judge (c):** ______.
> 5. **Judge (b):** ______.
> 6. **Rewrite:** ______.

> [!check]- Answer & Why
>
> 1. (b) Notifications flood you with dopamine. (c) Muting them sharpens focus.
> 2. (b) is neurochemical. (c) is behavioral.
> 3. Measured: BOLD signal for buzz minus tone. Not measured: dopamine or focus. Flag (b). *Why:* a blood signal is not a chemical reading.
> 4. **Plausible but unproven.** Buzzes can compete for limited attention, but this study never muted anyone or tested focus.
> 5. Not shown. "Flood" also states an amount, and no amount was measured.
> 6. "In 20 adults, a deep brain region showed a larger blood-oxygen response to their notification sound than to a tone. Dopamine release and the effect of muting were not tested."
>
> **Common trap:** treating the real scan difference as support for all three parts. It directly supports only (a).

### Boundary Conditions & Failure Modes

**When the chemistry is measured.** A PET scan uses a small radioactive tracer that competes with dopamine for receptors, giving an indirect estimate of release. Such a measurement can remove the flag for the specific thing measured, in the people and region studied. It does not show that behavior improved.

**Borrowed evidence.** Findings about addictive drugs and dopamine receptors do not show that screens or snacks do the same thing, or that one day reverses it. Check that the substance or activity, the dose, the duration, and the people match.

**The name is worse than the practice.** "Dopamine fasting" was popularized by psychiatrist Cameron Sepah, and its content has very little to do with dopamine. Do not reject a habit plan only because its label is wrong. [health.harvard.edu](https://www.health.harvard.edu/blog/dopamine-fasting-misunderstanding-science-spawns-a-maladaptive-fad-2020022618917)

**Claims with no behavior to test.** "This keeps your dopamine balanced" gives no outcome. Ask what would be different if it were true. If nothing is specified, the claim cannot yet be checked.

**Health concerns.** This procedure judges claims. It does not diagnose or treat compulsive behavior, which is a matter for a qualified clinician.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> An app promises: "One week without sugary snacks recalibrates your dopamine, so you'll stop reaching for them and fruit will taste sweeter." No study is mentioned. Audit it.

> [!check]- Answer & Why
>
> - **Behavioral claims:** (1) you will reach for sugary snacks less after the week; (2) fruit will be rated sweeter. Both can be tested, and they need separate results.
> - **Neurochemical claim:** the week "recalibrates dopamine." Flag it, since nothing was measured.
> - **Habit verdict:** eating fewer snacks while following the rule does not show the urge is gone afterward. Both promises are unproven on what the app provides.
> - **Chemistry check:** "Reaching for" concerns wanting, while enjoying a taste concerns liking. One dopamine story does not automatically explain both.
> - **Rewrite:** "Try a week without sugary snacks and see what changes; no effect on dopamine has been shown."
>
> **Why:** splitting keeps one possible success, such as less snacking, from carrying the other promises with it.

> [!question] Transfer: a different chemical  
> In an invented trial, 200 adults are randomly assigned to 10 minutes of morning outdoor light or their usual routine for three weeks. The light group reports falling asleep 12 minutes sooner than the usual-routine group. No chemicals are measured. Headline: "Morning light rebalances your serotonin and fixes your sleep." (Serotonin is another signaling chemical.) Audit it.

> [!check]- Answer & Why
>
> - **Behavioral claim:** morning light improves sleep. Random assignment supports a difference in *reported* time to fall asleep under these conditions.
> - **Limits:** people knew their group, the usual routine is not an active control, and sleep was self-reported. Twelve minutes sooner does not mean sleep is "fixed."
> - **Neurochemical claim:** "rebalances serotonin" gets the unmeasured-mechanism flag. It may or may not be involved.
> - **Rewrite:** "In a three-week trial, adults assigned to morning light reported falling asleep about 12 minutes sooner; why this happened was not tested."
>
> **Why:** a better study of behavior strengthens the behavioral claim. It does not measure a chemical.

### Retention Anchors

**Decision triggers**

- "Resets," "floods," "boosts," or "rebalances" → ask what was measured.
- A habit plus a chemical in one sentence → split it.
- A brain picture offered as support → ask what signal it records.

**Invariants**

- Behavior change alone does not show which chemical caused it.
- Unmeasured is not the same as false.
- A BOLD signal is not a dopamine reading.
- Dopamine is not simply pleasure.

**Error traps**

- Picturing a tank that fun empties and boredom refills.
- Calling the whole claim false because its chemistry is unsupported.
- Calling the chemistry true because someone felt better.
- Using a two-week study to support a one-day promise.

## Chapter 7 Synthesis: Dopamine Beyond Pleasure

**Chapter thesis:** Dopamine helps drive pursuit and learning. What it does depends on where it acts, on which receptor, and in what context.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    CUE["Cue and context"] --> ACT["Action or pursuit"]
    ACT --> SYN["Cortex-to-striatum synapses recently active"]
    ACT --> OUT["Outcome"]
    OUT --> LIKE["Liking: pleasure reaction"]
    OUT --> ERR["Prediction error: received minus expected"]
    CUE --> EXP["Expectation"]
    EXP --> ERR
    ERR --> DA["Dopamine change: burst, dip, or little change"]
    DA --> REC["Effect depends on place, receptor, context"]
    REC --> GATE["Gate: recent activity plus dopamine change"]
    SYN --> GATE
    GATE --> PLAS["Connection strength adjusts"]
    PLAS --> NEXT["Chance of repeating the action changes"]
    NEXT -->|"much repetition"| HAB["Habit: less tied to current outcome value"]
    DA --> WANT["Wanting: stronger or weaker pursuit"]
    WANT --> ACT
    ERR -->|"updates"| EXP
    DA -.->|"not required for"| LIKE
```

The map is a teaching simplification. "Dopamine change" stands for activity in particular neurons and targets, not one brain-wide level.

### Side-by-Side Discrimination Table

| A vs B | Use A when asking | Use B when asking | Test that separates them | Failure mode |
| --- | --- | --- | --- | --- |
| **Wanting vs Liking** | How hard is it pursued? | How is it received once there? | Measure effort and pleasure reaction separately | "Works harder, so enjoys it more" |
| **Reward vs Prediction error** | What was received? | How did it differ from expectation? | Give the same reward when expected and when unexpected | "Bigger reward, always bigger burst" |
| **Behaviour now vs Plasticity** | What is the circuit doing at this moment? | What will it do differently later? | Check again on a later occasion | Treating every change in behaviour as learning |
| **Goal-directed action vs Habit** | Is the action guided by the outcome's current value? | Is it triggered by the cue with less regard to that value? | Reduce the outcome's value, then test before new outcomes are delivered | "Repeated often, so it must be a habit" |
| **Chemical vs Receptor effect** | What was released? | What will the target cell do? | Identify the receptor, place, and context | "One chemical, one emotion" |
| **BOLD signal vs Dopamine measurement** | Where did blood-oxygen signals change? | Did dopamine release or signaling change? | Ask which method recorded what | "The area lit up, so dopamine flooded it" |
| **Unsupported vs False** | Was the mechanism left unmeasured? | Is there evidence against it? | Look for a direct test | "They never measured it, so it is wrong" |

### Interleaved Practice Set

> [!question] 1. The juice lever  
> A rat presses a lever for juice. In a simple learning model, the juice is worth 10 units, the starting expectation is 0, and the learning fraction is 0.5.
>
> a) Find the error on trials 1, 2, and 3, and the expectation after trial 3.  
> b) On trial 4 the juice is left out. Find the error and the new expectation.  
> c) Suppose that, instead, the rat trains for months, then drinks juice until full, and still presses in a test where no juice is delivered. What does this suggest?

> [!check]- Answer & Why  
> **a)**
>
| Trial | Expected | Received | Error | New expectation |
| --- | --- | --- | --- | --- |
| 1 | 0 | 10 | +10 | 5 |
| 2 | 5 | 10 | +5 | 7.5 |
| 3 | 7.5 | 10 | +2.5 | 8.75 |
>
> The reward stays the same while the surprise shrinks.
>
> **b)** $0 - 8.75 = -8.75$. New expectation: $8.75 + 0.5 \times (-8.75) = 4.375$. The model predicts a dip.
>
> **c)** It suggests a habit: the cue drives pressing with less dependence on what juice is worth right now. It does not show that the full rat still likes or wants the juice much. Those need their own measures.

> [!question] 2. Two labs, one headline  
> Lab A raises dopamine signaling in mice. They work harder for sweet pellets, but their facial reactions to sweetness do not change. The headline reads "Food now more pleasurable." Lab B applies dopamine at a different site, on cells with a different receptor, sees the opposite effect on cell activity, and says Lab A must be wrong. Judge both claims.

> [!check]- Answer & Why  
> **Headline:** not supported. Pursuit (wanting) rose, while the measured pleasure reaction (liking) did not.
>
> **Lab B:** its result does not overturn Lab A's. The same chemical can have different, even opposite, effects at another place or receptor. Lab B also measured cell activity, while Lab A measured behaviour.
>
> **Ask:** Where did it act? On which receptor? In what context?

> [!question] 3. The silent "hit"  
> Your phone chimes and a routine message appears, just as you expected. A friend says: "No surprise means no dopamine burst at the message, so you can't enjoy it. And a brain scan lit up at the chime, which proves a dopamine hit." What is right, and what is wrong?

> [!check]- Answer & Why
>
> - **Partly reasonable:** if the chime reliably predicts the message, the model expects little error at the message. A burst can occur at the chime instead, if the chime itself signals something better than was expected a moment earlier.
> - **Wrong:** little or no burst does not mean no liking.
> - **Wrong:** a BOLD scan measures neither dopamine nor neuron firing directly.
> - **Still open:** what your dopamine neurons actually did. Nobody recorded them.
>
> A chime followed by no message should give a negative error. A much better message than usual should give a positive one.

> [!question] 4. The two-week break  
> People removed a game app for two weeks. Afterward they reported opening it less and feeling better. A blog concludes: "One day off resets your dopamine, so games feel fun again." Audit the claim.

> [!check]- Answer & Why
>
> - **Supported, within limits:** reported use and mood changed over two weeks. Without a comparison group, even the break's role is uncertain.
> - **Not supported:** a one-day effect, because one day was not tested.
> - **Not measured:** dopamine, so "reset" is an untested mechanism. Unmeasured is not the same as false, but it cannot be presented as shown.
> - **Not established:** that games feel more fun. Opening an app less is about pursuit or habit, and feeling better overall is not a rating of liking the game.
> - **Other explanations:** fewer cues, a broken routine, more sleep, or expecting to feel better.

### Novel Transfer Challenge

> [!question] The mystery chest  
> A language app adds a chest after each lesson. It holds 10 gems with probability 1/4 and nothing otherwise. After the change, learners start more lessons, but their ratings of how much they enjoy receiving gems stay the same. The company says: "Our chests flood the brain with dopamine and increase joy."
>
> 1. Once a learner's expectation settles near the average, what are the errors for a full and an empty chest?
> 2. Why might the chests keep teaching even after many lessons?
> 3. Which parts of the company's claim are supported?
> 4. Design a test for whether lesson-starting has become a habit.

> [!check]- Answer & Why  
> **1.** Expected value: $0.25 \times 10 + 0.75 \times 0 = 2.5$. Full chest: $10 - 2.5 = +7.5$. Empty chest: $0 - 2.5 = -2.5$. Across many chests the errors average to zero: $0.25(7.5) + 0.75(-2.5) = 0$.
>
> **2.** Every outcome differs from 2.5, so each chest still produces a positive or negative error. An average error of zero does not mean each error is zero. In the simple learning rule, expectation keeps moving around the average.
>
> **3.** More lesson-starting supports increased pursuit, provided a fair comparison rules out other changes. Unchanged ratings do not support increased joy from gems. The dopamine "flood" was not measured. Prediction error offers a plausible explanation, not a demonstrated one.
>
> **4.** Make gems worthless for one randomly chosen group (for example, nothing can be bought with them), tell them so, and compare lesson-starting with a group whose gems keep their value. Test **before** they experience many new chests.
>
> - A clear drop suggests the action is still guided by gem value.
> - Little change is consistent with habit, but first rule out other reasons to continue, such as wanting to learn the language or protecting a streak.
>
> Simply removing the chests and seeing a few more lessons would not settle it, because expectations may not have updated yet.


# The Plausibility Audit: Judging Unseen Claims

## Three Lenses, One Calibrated Verdict

## Three Lenses, One Calibrated Verdict

### Advance Organizer

**Goal.** Take a brain claim you have never seen, split it into parts, and rate it on a four-step scale without help.

**When to use this.** Use it on any headline, advert or tip that says something about your brain, such as "scans show", "rewires", "boosts dopamine" or "learn while you sleep".

**What you already have:**

- **Rewriting headlines:** shrink the wording until it matches what the study did.
- **Sleep gadgets:** helping an existing memory is different from learning something new.
- **Architecture myths:** brain regions specialise, but they work in connected networks.
- **"Rewire your brain" programs:** a change in the brain is not automatically a benefit.
- **Focus hacks:** arousal and expectation can change performance, so fair comparisons matter.
- **"Dopamine detox":** behaviour changing does not show that a brain chemical changed.

> [!question] Entry Prediction  
> An advert says: "This exercise raises dopamine. Dopamine is the brain's pleasure chemical. So this exercise makes you happier."
>
> Suppose the first sentence is true. Does that settle whether the claim is true? Predict before opening.

> [!check]- Answer & Why  
> No. One true sentence can carry two weak ones.
>
> - "Pleasure chemical" is too simple. Dopamine is closely tied to **wanting** (pursuit) and to signalling that a reward was better or worse than expected. That differs from **liking** (the pleasure itself).
> - Nobody in the advert measured happiness.
>
> The claim is neither proven nor shown to be completely false. It says more than its support allows.

### Conceptual Why + Worked Example

#### Why split a claim?

A brain claim is usually a chain of smaller claims. Each smaller one is a **sub-claim**. One link can be sound while the next is broken, so a single "true or false" misses the problem.

You check the chain through three **lenses**, meaning three different questions:

| Lens | Question | Limits to check |
| --- | --- | --- |
| **Circuit** | Could these parts and connections do this? | Regions do not work as isolated one-job modules. A damaged part can be *necessary* without being *sufficient*. Attention and working memory have limited capacity. |
| **Plasticity** (how the brain changes) | Could this activity produce that change? | Training gains tend to be specific. Far transfer (gains in very different tasks) is hard to get. A change need not be a benefit. |
| **Measurement** | Did anyone observe what is claimed, against a fair comparison? | fMRI does not directly record neurons firing. Correlation is not causation. Small studies give unstable results. |

A lens can come up empty. If a claim says nothing about change, write "not claimed" and do not invent something to criticise.

**A circuit example from injury.** Henry Molaison had the hippocampus and nearby tissue removed on both sides of his brain. He could no longer form lasting new memories of events, yet he improved at a mirror-drawing skill across days. So "the memory centre" is too crude. The tissue was needed for one kind of new memory and not for all learning.

#### Plausibility is not proof

**Plausible** means there is a believable route and no known limit rules it out. **Support** means the promised result itself was looked for in a fair test. A road on a map shows that a trip is possible, not that anyone arrived.

| Verdict | Meaning |
| --- | --- |
| **Implausible** | The main promise collides with a well-established limit. |
| **Plausible but untested** | It could be so, but there is no adequate test yet. |
| **Overstated** | Something was found, but the words go further than the finding. |
| **Well-supported** | Fair, adequate tests match the claim as worded. |

The top of the scale says "well-supported", not "proven forever". "Implausible" means very strong new evidence would be needed.

#### The procedure

First write the **core promise**, which is the thing you are meant to believe or buy. Then apply the three lenses and follow the diagram below.

```mermaid
flowchart TD
    A["Write the core promise"] --> B["Check circuit, plasticity,<br/>and measurement sub-claims"]
    B --> C{"Does the promise break<br/>a well-established limit?"}
    C -- Yes --> I["Implausible"]
    C -- No --> D{"Has anything relevant<br/>been found?"}
    D -- No --> U["Plausible but untested"]
    D -- Yes --> E{"Do the words go<br/>beyond the finding?"}
    E -- Yes --> O["Overstated"]
    E -- No --> F{"Was the test fair<br/>and adequate?"}
    F -- No --> U
    F -- Yes --> W["Well-supported"]
```

#### Worked example: the sleep chime

*An invented advert:* "Play our chime while you study, then again while you sleep. Brain scans show neurons firing as memories lock in. You will remember twice as much."

*The company's evidence:* 40 students studied 40 word pairs with the chime playing. They were randomly split into two groups of 20. During deep sleep, one group heard the chime and the other heard an unrelated sound. Next morning the averages were 23 and 21 pairs recalled.

**Step 1: Core promise.** Replaying a study chime during sleep will double what you remember.

**Step 2: Circuit lens.** During deep sleep, the hippocampus replays recent activity in coordination with the cortex (the brain's outer layer). A sound linked to studying could nudge which memories get replayed. *Why this passes:* there is a believable route, called **targeted memory reactivation**.

**Step 3: Plasticity lens.** The chime targets material already studied. *Why this matters:* strengthening an old memory is far more believable than building a new one during sleep. Nothing here promises new learning.

**Step 4: Measurement lens.** Separate the two kinds of measurement.

- **Word scores:** These test the outcome directly. Both groups slept and heard a sound, so the comparison isolates the *particular* sound.
- **Brain scans:** None were reported for these students. Also, fMRI tracks blood-oxygen changes (the **BOLD** signal), which lag neural activity by seconds. It does not show individual neurons firing or memories "locking in".

**Step 5: Compare the size.** The gap is $23 - 21 = 2$ pairs, and $2 \div 21 \approx 9.5\%$. "Twice as much" means 100% more. That would be 42 pairs on a 40-pair test, which is impossible here. With only 20 students per group, even the 2-pair gap could be unstable.

**Step 6: Verdict: overstated.** The route is believable and something was found. The size and certainty go far beyond it.

#### Change the words, change the verdict

| Wording and support | Verdict | Why |
| --- | --- | --- |
| "Learn Italian from scratch while you sleep" | Implausible | A few very simple associations have been reported during sleep, nothing close to a language. |
| "Our home device helps you remember a little more", with no test of the device | Plausible but untested | A home device might wake you or play at the wrong time. |
| "This chime doubles your memory" | Overstated | The measured gain was far smaller. |
| "Cues replayed in deep sleep can modestly help memories they were paired with, on average" | Well-supported | Many controlled lab studies point this way, beyond this one company study. |

### Faded Example

*An invented headline:* "Neurons in the brain's pleasure centre fire when your phone pings. Proof that notifications give you pure pleasure."

*The study:* 18 volunteers lay in an fMRI scanner. A region often linked to reward showed a stronger BOLD signal during notification sounds than during silence. Nobody was asked how they felt.

**Step 1: Core promise (done).** Notification sounds give you pleasure, and the scan proves it.

**Step 2: Plasticity lens (done).** Not claimed. The headline says nothing about lasting change.

> [!question] Your steps
>
> - **Step 3, circuit lens:** What is wrong with "pleasure centre"?
> - **Step 4, measurement lens:** What was recorded, and what differs between the two conditions?
> - **Step 5:** Choose a verdict, then write a milder headline that fits the study.

> [!check]- Answer & Why  
> **Circuit.** "Pleasure centre" treats one region as a one-job module. Reward-linked regions work in loops with other areas and respond to things such as cues that predict reward. A response there can reflect wanting or expecting, not only liking. Dopamine was not measured either.
>
> **Measurement.** The scanner recorded a blood-flow signal, not neurons firing. Working backwards from "this region responded" to "they felt pleasure" is **reverse inference**, and it is weak when a region responds in many situations. A ping and silence also differ in sound, surprise and meaning, so any of these could matter.
>
> **Verdict: overstated.** A difference was found, but "pure pleasure" and "proof" go beyond it. It is not implausible, because a ping could well feel pleasant to some people.
>
> **Milder headline:** "Notification sounds raised the signal in a reward-linked brain region more than silence did."

### Boundary Conditions & Failure Modes

- **No mechanism offered.** "This tea improves memory" gives the circuit lens little to check. A missing explanation does not make a claim implausible. Look at what was measured.
- **A beautiful mechanism and no test.** Real terms such as "replay" or "synapse" can make a story feel finished. A believable route alone gets you no higher than plausible but untested.
- **A split result.** A learning method may work while the advert's brain explanation is wrong. Give the effect and the explanation separate verdicts.
- **Unfamiliar is not impossible.** Reserve "implausible" for a clear collision with an established limit. Some questions, including parts of what dopamine does, remain open.
- **Average is not you.** A well-supported group result does not promise the same gain for each person.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: The face game  
> *Invented advert:* "After damage to one brain area, patients could not recognise familiar faces but could still recognise objects. So this area alone handles faces. Our face game grows it and will boost your memory for everything."
>
> No test of the game is reported. Apply all three lenses and give a verdict.

> [!check]- Answer & Why  
> **Core promise:** the game will improve memory in general.
>
> **Circuit.** The injury result suggests the area is *necessary* for normal face recognition. It does not show that the area does the job *alone*. This is a single dissociation (one ability lost, another kept), which could partly reflect faces being the harder task. Damage can also cut wiring and disturb connected areas.
>
> **Plasticity.** Growth would not by itself show benefit. A jump from a face game to memory for everything is very far transfer.
>
> **Measurement.** The patients were observed, but nothing about the game was measured.
>
> **Verdict: implausible.** The main promise conflicts with training specificity. The narrower statement that this area is important for recognising faces could still be reasonable.

> [!question] Problem 2: A new setting  
> *Invented school newsletter:* "In our survey of 500 pupils, those who ate breakfast scored higher. The brain needs fuel, so serving breakfast will raise scores."

> [!check]- Answer & Why  
> **Circuit.** The brain does need a steady fuel supply, so a route is believable. That does not show that skipping this meal limits test performance.
>
> **Plasticity.** Not claimed.
>
> **Measurement.** A survey shows correlation. Sleep, home circumstances or a calmer morning could affect both breakfast and scores. These are possible **confounds**.
>
> **Verdict: overstated.** An association was found, but "will raise scores" states cause. This does not mean breakfast is useless. A milder sentence is "Pupils who ate breakfast tended to score higher."

### Retention Anchors

**Decision triggers**

- "Brain scans show" → Ask what was recorded and what it was compared with.
- "The centre for X" → Ask whether the part is involved, necessary or sufficient.
- "Dopamine equals pleasure" → Separate wanting, liking and prediction error.
- "While you sleep" → Ask whether it strengthens old material or claims new learning.
- "Rewires your brain" → Ask what changed and whether anything useful improved.

**Invariants**

- Judge the claim **as worded**.
- A plausible route is not a demonstrated result.
- One true sub-claim does not rescue the others.

**Error traps**

- Treating "overstated" as "completely false".
- Treating a real mechanism as proof.
- Being persuaded by a scan that was not part of the test.

## Look-Alike Claims, Unequal Evidence

## Look-Alike Claims, Unequal Evidence

### Advance Organizer

**Where you are:** Chapter 8, unit 45 of 46. You can already judge a claim through three lenses and give one calibrated verdict (ch08.it01):

- **Circuit:** could these neurons and connections do this?
- **Plasticity:** could this experience produce this lasting change?
- **Measurement:** did the study measure what the claim says?

Your verdict runs from **implausible**, through **plausible-but-unproven**, to **well-supported**.

**The problem this unit solves:** two claims can use the same words and the same colorful brain picture, yet one rests on far more than the other.

**Two new ideas:**

- **Evidence strength independent of brain imagery:** how well a claim is supported depends on what was tested and how, not on how scientific it looks or sounds.
- **Decisive next test:** the one study whose result would most change your verdict, up *or* down.

> [!question] Entry Prediction  
> Two cards show the **same** brain picture.
>
> - Card K: "Brain scans show color-pulse review strengthens memory."
> - Card R: "Brain scans show spaced self-quizzing strengthens memory."
>
> Which is better supported: K, R, both equally, or can't tell yet? What is the first thing you would ask?

> [!check]- Answer & Why  
> **Can't tell yet.** The headlines and pictures show what each seller *concludes*, not what was *done* to reach it. Ask: "What was compared with what, and what was measured?" Your prior knowledge may favor self-quizzing, and for good reason, but that reason comes from earlier experiments, not from this card's picture.

### Concrete-to-Abstract Model

#### Concrete: turn the cards over

Card K's method is invented. Card R stands for **spaced retrieval practice** (recalling material from memory, spread over time), which real research supports well. All study numbers below are made up for practice.

<!-- tapestry-visual:start id=ch08.it02.v1 -->
![Two claim cards with identical brain pictures and headlines. The left rests on one scan of a few people with no comparison group; the right rests on repeated randomized trials that tested memory later.](Attachments/ch08_it02_v1.jpg)
*Identical on top, unequal underneath: judge the part below the line.*
<!-- tapestry-visual:end id=ch08.it02.v1 -->

| Question | Card K | Card R |
| --- | --- | --- |
| Who was studied? | 9 volunteers, once | 3 trials, about 400 students each |
| Compared with what? | Nothing | Rereading for the same time |
| Who chose the groups? | There was only one group | Chance (random assignment) |
| What was measured? | Blood-flow changes during review | Test scores one week later |
| Result | A "memory area" lit up | About 62 vs 50 items right out of 100, in all 3 trials |

Card K never tested whether anyone remembered anything. Its verdict on memory is **plausible-but-unproven** at best. Card R's is **well-supported**.

#### Representational: what actually holds up a claim

```mermaid
flowchart TD
    L["Look of the brain picture"] -. "adds no support by itself" .-> C["Claim: this method improves memory"]
    J["Brain words"] -. "adds no support by itself" .-> C
    F["Fair comparison, groups made by chance"] --> C
    O["The claimed outcome was measured"] --> C
    R["Result repeated in new groups"] --> C
```

#### Abstract: the invariant

**Cover the picture, translate the jargon into plain words, and judge what is left.**

A scan is still data. It can support exactly what its study design tests, such as "activity differs between this task and that one." It cannot support "people remember more" unless memory was tested.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a reverse-inference headline

> "Brain scan proves QuizSpark floods students with dopamine pleasure, so they learn more."

**The study:** 14 students had fMRI scans. Activity while looking at a blank screen was subtracted from activity while using QuizSpark. A deep area often nicknamed the "reward area" was brighter. No learning test was given.

**Step 1: Split the claim.** It says (a) dopamine was released, (b) students felt pleasure, and (c) they learned more. *Why:* each part needs its own evidence.

**Step 2: Check the measurement.** fMRI tracks slow changes in blood oxygen. This signal is an indirect stand-in, reflecting mostly incoming signals and local processing. It does not directly record neurons firing, and it does not measure dopamine. A blank screen is also a weak control, since almost anything colorful and interactive differs from it. *Why:* this limits what the bright spot can mean.

**Step 3: Check the circuit logic.** "Area lit up, so they felt pleasure" is reverse inference, the trap from the active insula and love (ch02.it05). The area takes part in several jobs and works in loops with other regions. Dopamine is tied to *wanting* and to learning from better- or worse-than-expected rewards. It is not a simple pleasure chemical. *Why:* one active spot cannot identify one mental state.

**Step 4: Check plasticity.** Activity during use is not a lasting change, and a lasting change would not automatically be a benefit. *Why:* "learn more" is a claim about later.

**Step 5: Give verdicts.** Dopamine and pleasure were **not shown**, so flag them as unmeasured. "Learn more" is **plausible-but-unproven**: if the app makes students recall answers from memory, it uses a well-supported method, but this app was never tested.

**Step 6: Name the decisive next test.** Randomly assign many students to QuizSpark or to paper self-quizzing on the same material for the same time. Test everyone a week later.

- Clearly higher QuizSpark scores, repeated in new groups, would move the verdict up.
- Equal or lower scores would move it down for the claim that the app adds something.

*Why not a bigger scan?* It could sharpen the picture, but it still would not show whether students learned more. A decisive test targets the **weakest link**.

#### How to build a decisive next test

1. Find the biggest gap between the claim and the study.
2. Choose a comparison that isolates the thing being sold.
3. Measure the outcome the claim promises, at the time it matters.
4. Say in advance which result raises your verdict and which lowers it.

"Decisive" means most informative next. It does not mean one study settles the question forever.

#### Faded practice: two sleep claims

- **Card S:** "Sleep-brain recordings show that sounds during sleep boost memory." Many labs played cues during deep sleep for a random half of the items each person had studied. On average, cued items were recalled somewhat better the next morning.
- **Card T:** "Sleep-brain recordings show that sounds during sleep teach new words." Ten people heard unfamiliar foreign words overnight. Their brain waves responded to the sounds. There was no comparison and no word test.

Step 1 (done): both claim a memory benefit from sleep sounds.  
Step 2 (done): with the recordings covered, S has a fair within-person comparison and a recall test. T has neither.

> [!question] Your steps  
> For Card T, name the weakest link, design the decisive next test, and state what results would move your verdict up or down.

> [!check]- Answer & Why  
> **Weakest link:** a brain responding to a sound is not a person learning a word. Card S is about *strengthening* something already studied. T is about *learning something new*, so S's support does not carry over.
>
> **Next test:** make two lists of unfamiliar words. For each person, chance decides which list is played during sleep. Next day, test the meanings of both lists, and check that the sounds did not disrupt sleep. Each person is their own comparison. (The sounds must include the meanings, or there is nothing to learn them from.)
>
> **Up:** the played list is clearly known better, and this repeats. **Down:** no difference between lists.
>
> **Verdict now:** the broad promise of learning vocabulary in your sleep is unsupported by this study and doubtful. A few lab studies report very simple new links forming during sleep, which is far from learning a language.

#### Misconception repair: "A brain image or neuroscience jargon makes a claim better supported"

It does not. Compare:

- "Students remembered more after self-quizzing."
- "Self-quizzing engages hippocampal-cortical memory networks."

The second *sounds* deeper but reports no comparison and no result. The first at least states an outcome you can check.

A famous lesion case shows the same point. After surgery removed much of the hippocampus and nearby tissue on both sides, Henry Molaison could barely form lasting new memories of events, yet he still improved with practice at tracing a shape seen in a mirror. The key evidence was careful behavior testing, done long before detailed scans could picture his damage.

| Tempting shortcut | Repair |
| --- | --- |
| "The scan shows it" | Ask what the design tested |
| "fMRI saw neurons fire" | It tracked blood oxygen, an indirect signal |
| "That region does that one thing" | Regions are specialized but connected, and are reused across jobs |
| "Dopamine means pleasure" | It has broader roles, including wanting and learning from surprise |

### Exit Check (Production & Transfer)

> [!question] Exit Check  
> Both studies are invented.
>
> - **Claim P:** "A two-minute planning routine helps students finish homework." No pictures. In three randomized trials, students using it finished about 70 of 100 assigned tasks. Students spending two minutes reading study tips finished about 60.
> - **Claim Q:** "Neural mapping confirms NeuroFocus rewires your attention network." Twenty users played for four weeks. Their game scores rose, and their EEG maps (scalp recordings of brain electrical activity) looked different afterward. There was no comparison group.
>
> 1. Which is better supported, and why can't Q's map close the gap?
> 2. What single study would most likely change your verdict on Q?
> 3. What results would move it up or down?

> [!check]- Answer & Why  
> **1. P is better supported.** Chance formed the groups, the comparison took equal time, the promised outcome was measured, and the result was tested more than once. Q's changes could come from practicing that game, retaking it, expecting to improve, or ordinary variation between recordings. The map cannot separate these causes. EEG also locates activity only coarsely, and changed activity does not demonstrate rewiring or benefit.
>
> **2. Next test:** randomly assign a few hundred people to NeuroFocus or to an equally engaging game without its attention training, for the same four weeks. Present both as "brain training" so expectations are similar. Then test attention on everyday-style tasks *unlike* the game, scored by someone who does not know each person's group.
>
> **3. Up:** NeuroFocus users improve clearly more on the unlike tasks, and this repeats. **Down:** they improve only on the game, or no more than the other group.
>
> Even a positive result would show better performance on the tested tasks, not "rewiring."

### Retention Anchors

**Core primitives**

- **Evidence strength independent of brain imagery:** judge the comparison, the group assignment, the outcome and the repetition.
- **Decisive next test:** the study aimed at the weakest link, able to move the verdict either way.

**Causal edges**

- Random assignment → fairer comparison → stronger case that the method caused the difference.
- Measuring the promised outcome → closes the claim-measurement gap.
- Picture or jargon alone → no added support.

**Boundary conditions**

- Brain images are not worthless. They can support claims their design actually tests.
- A missing test does not prove a claim false. It leaves it unproven.
- A strong result covers the people, task and time span studied, not every promise that sounds similar.

**One-line recall:** Cover the picture, find what was compared and measured, then test the weakest link.

## Unseen Claims, Unaided Verdicts

## Unseen Claims, Unaided Verdicts

[Unverified] **This label covers the whole unit.** I cannot verify this against sources here, because the unit rests on general background knowledge. Every headline, study and number below is invented for practice. [Inference] Every verdict is a reasoned judgment.

### Advance Organizer

**Goal.** You will judge a brain claim you have never seen, without notes, and say how sure you are.

**Use this procedure when** someone says that something about the brain explains, proves, boosts or repairs what people do.

**What you need first:**

- From the last unit, *Look-Alike Claims, Unequal Evidence*: two claims can sound alike while resting on very different evidence.
- The three lenses: **circuit** (which parts are involved and how they connect), **plasticity** (what can change, and under what conditions) and **measurement** (what the method can actually show).

**Two new ideas:**

1. **Mixed-domain transfer** means using one routine on claims whose topic arrives unannounced. A single headline may mix scans, sleep and attention, and no chapter title tells you which tool to use.
2. **A written justification with a confidence level** is a short record of your verdict, your main reason, how sure you are, and what would change your mind.

> [!question] Entry Prediction  
> You see only this headline: **"Memory Region Lights Up During Naps, So Napping Will Raise Your Exam Score."**
>
> Which response is best?
>
> - A. "I can't judge anything until I read the study."
> - B. "Scans don't measure nerve cells firing directly, so the claim is false."
> - C. Something else. Write it in two sentences.

> [!check]- Answer & Why  
> **C.** [Inference] A lit region does not show that exam scores rose. That promise needs a comparison of scores between nap and no-nap groups.
>
> **Why A fails:** you can ask what evidence the claim *would need* before seeing what it has.
>
> **Why B fails:** it finds a real limit and then overreaches. "Lights up" usually refers to a blood-oxygen signal (BOLD), which is an indirect, delayed sign of neural activity. That limits what the scan shows. It does not show that naps fail to help.

### Conceptual Why + Worked Example

#### Warm-up: one headline, two verdicts

A patient with damage to the hippocampus on both sides cannot form new memories of events. With practice, the same patient still gets better at tracing a shape seen in a mirror.

A headline says: **"The hippocampus is the brain's memory center."**

| Part of the claim | What the case shows | [Inference] Verdict |
| --- | --- | --- |
| The hippocampus is needed to form new event memories | That ability is lost after the damage | Supported, and stronger with more cases |
| All memory depends on the hippocampus | Skill learning is preserved | Contradicted |

We need **splitting** first because a verdict has to attach to one statement. A headline is often a bundle, and its parts can earn different verdicts.

#### The routine

```mermaid
flowchart TD
    A["1. Split the claim into parts"] --> B["2. Name what was actually measured"]
    B --> C["3. Check each part"]
    C --> D["Circuit: what does it assume about parts and wiring?"]
    C --> E["Plasticity: what change does it assume?"]
    C --> F["Measurement: could this method show it?"]
    D --> G["4. Pick the decisive limit"]
    E --> G
    F --> G
    G --> H["5. Write verdict, reason, confidence, next test"]
```

The **decisive limit** is the weakness that most blocks the claim's main promise. A claim may have five flaws, but you lead with the one that matters most.

Your earlier labs supply the traps to look for:

| Trap | Lens | Where you practised it |
| --- | --- | --- |
| "The brain center for X" | Circuit | Rewriting "Brain Center" Claims |
| A headline that outruns its method | Measurement | Rewrite the Broken Headline |
| A sleep gadget promising too much | Plasticity and measurement | Audit a Sleep-Boosting Gadget |
| "Rewires your brain, so you benefit" | Plasticity | Audit a "Rewire Your Brain" Program |
| Gains that may come from arousal or expectation | Measurement | "Focus Hack" Claims |
| A chemical named but never measured | Measurement | Audit a "Dopamine Detox" Claim |

#### Verdicts and confidence

| Verdict | Meaning |
| --- | --- |
| Implausible | Clashes with well-established limits on how the system works or changes |
| Unsupported | Might be true, but the evidence offered does not test it |
| Plausible but unproven | Fits known mechanisms and has some relevant evidence, with important gaps |
| Well-supported | Strong, direct tests from several sources agree |

**Confidence** is how sure you are that you chose the right verdict.

- **High:** the deciding facts are in front of you.
- **Medium:** a missing detail could move the verdict.
- **Low:** the summary is too thin, or you know too little about the mechanism.

> [!question] Checkpoint  
> A classmate writes: "Unsupported, low confidence, because I can't prove the claim is false." The summary clearly states that no learning was measured, and the claim is about learning. What went wrong?

> [!check]- Answer & Why  
> "Unsupported" does not mean "false." It means the evidence does not test the claim. Since the summary plainly says learning was not measured, confidence in "unsupported" should be **high**.
>
> If this was hard, reread the two definitions above and separate the questions "What is my verdict?" and "How sure am I of that verdict?"

#### Full worked example

**Headline:** "Math Game Floods Students' Pleasure Center With Dopamine and Will Raise Grades."

**Invented study:** 18 students were scanned while playing the game and while staring at a blank screen. During the game, there was a stronger BOLD signal in the striatum. The striatum is a deep cluster of cells that belongs to the cortex–basal ganglia loop.

**Step 1: Split.**

- (a) The game changes striatum activity.
- (b) Students feel pleasure, carried by dopamine.
- (c) The game will raise grades.

*Why:* each part needs different evidence.

**Step 2: Name the measurement.** The study measured a BOLD difference between two conditions. It did not measure dopamine, reported enjoyment or grades.

*Why:* this exposes the gap between what was claimed and what was observed.

**Step 3: Check the lenses.**

- **Measurement, part (a):** a blank screen is a weak control. The game also adds sights, movements, decisions and surprises, and any of these could explain the difference. Eighteen people is also a small sample.
- **Measurement, part (a):** BOLD does not record firing directly. It follows blood-flow changes that arrive seconds later and reflect input and local processing in particular.
- **Circuit, part (b):** the striatum does many jobs, including roles in movement, habit learning and reward. Seeing it active does not tell you which job it was doing. Working backward like this is **reverse inference**.
- **Circuit, part (b):** dopamine is not simply "the pleasure chemical." It is linked to wanting (pursuit) and to the difference between expected and received reward. That is separate from liking.
- **Plasticity, part (c):** getting better at a game need not carry over to school math (far transfer).

To see why reverse inference is weak, take 1,000 invented tasks:

|  | Striatum signal rises | Total tasks |
| --- | --- | --- |
| Pleasure present | 80 | 100 |
| Pleasure absent | 270 | 900 |

The signal rose in 350 tasks, but pleasure was present in only 80 of them:

$$
\frac{80}{80+270}=\frac{80}{350}\approx 23\%
$$

**Step 4: Pick the decisive limit.** The main promise is better grades, and **grades were never measured**. Fixing the scan problems would not close that gap.

**Step 5: Write it.**

| Part | [Inference] Verdict | Confidence |
| --- | --- | --- |
| (a) Activity differs from a blank screen | Plausible but unproven | Medium |
| (b) Pleasure and dopamine | Unsupported | High |
| (c) Higher grades | Unsupported | High |

[Inference] **Justification:** "The grade promise is unsupported because no learning outcome was measured. I am highly confident in that verdict. I would revise it if students randomly assigned to the game beat students doing equally long, engaging math practice on a later school-style test."

Notice that you did **not** conclude that the game is useless.

### Faded Example

> [!question] Your turn: finish the audit  
> **Ad:** "SleepLingo: learn a language while you sleep. No studying needed."
>
> **Invented study:** 24 students studied 100 word pairs while awake. During deep slow-wave sleep, quiet sounds linked to 50 of the words were played. The other 50 got no sound. Next morning, students recalled on average 34 of the cued words and 30 of the uncued words.
>
> **Step 1, done for you:** (a) cueing strengthens studied words; (b) you can learn a language without studying.
>
> **Step 2, done for you:** next-morning recall of *already studied* words was measured. Brain activity during replay is not reported.
>
> **Now complete these:**
>
> 1. What are the two recall percentages, and how far apart are they?
> 2. What does the uncued half help rule out?
> 3. Plasticity lens: how do parts (a) and (b) differ?
> 4. Which mechanism might an ad name that this summary never measured?
> 5. Name the decisive limit, then give a verdict, confidence level and next test.

> [!check]- Answer & Why
>
> 1. $34/50 = 68\%$ and $30/50 = 60\%$. The gap is 8 percentage points, or 4 words.
> 2. It is a cue-specificity control. Both halves come from the same people on the same night, so sleep in general or a motivated group cannot easily explain the gap. You would still want words assigned to the two halves at random.
> 3. Part (a) is **strengthening old** memories. Part (b) is **learning new** material. Evidence for the first does not establish the second.
> 4. Neural replay, including its link to sharp-wave ripples. It is a reasonable proposed mechanism, but it was not observed here.
> 5. [Inference] **Decisive limit:** no unstudied words were tested.
>    - Part (a): plausible but unproven from this study alone. Medium confidence, because assignment details and repeat studies are not reported.
>    - Part (b): unsupported. High confidence that this study does not show it.
>    - **Next test:** play unstudied word pairs during sleep and compare later performance with matched pairs that were not played. Also check whether the sounds disturb sleep.
>
> **Why not call the whole ad false?** The narrow effect may be real. The error is stretching a small gain for studied words into learning a language.

### Boundary Conditions & Failure Modes

| Where the routine struggles | What to do |
| --- | --- |
| The claim is vague, such as "supports brain health" | Say it cannot be tested as worded, and name an outcome that would make it testable |
| A summary omits a control or random assignment | Write "not reported," not "not done," and lower confidence if it matters |
| The behavior result is strong but the brain explanation is weak | Give them separate verdicts. Spaced retrieval practice can be well-supported while a story about it "growing new cells" is not |
| A study reports a group average | Do not promise that one particular person will benefit |
| You have found one flaw | Ask which part it damages and how badly |

A flaw usually **weakens support**. To argue that something is false, you need a clash with well-established limits or good tests that point against it.

Too much doubt is also a failure. If you call every claim "unproven," you are no longer telling strong evidence from weak.

### Exit Check (Unassisted Problem & Transfer)

Close your notes. For each case, write your parts, decisive limit, verdicts, confidence and next test before opening the answer.

> [!question] Problem 1: unassisted  
> **Ad:** "FocusTone audio boosts dopamine and multiplies your attention."
>
> **Evidence:** 60 volunteers chose to use the audio while practising the company's focus game. After two weeks, their game scores were 20% higher.

> [!check]- Answer & Why  
> [Inference] **Decisive limit (measurement):** there is no comparison group, so practice alone could explain the gain. Expectation and the kind of people who volunteer could also contribute.
>
| Part | Verdict | Confidence |
| --- | --- | --- |
| Scores rose among these users | Plausible but unproven (a reported result, not independently checked) | Medium |
| The audio caused the rise | Unsupported | High |
| Dopamine increased | Unsupported, since it was not measured | High |
| Attention in general was "multiplied" | Implausible, given limited processing capacity | Medium, since "multiplies" is vague |
>
> **Plasticity limit:** improvement on the practised game is training-specific evidence. It does not show transfer to reading or driving.
>
> **Next test:** randomly assign people to FocusTone or to believable comparison audio, with equal practice. Hide group membership where possible, and test untrained attention tasks later. A repeated advantage for FocusTone would raise the verdict on benefit. It still would not show that dopamine caused it.

> [!question] Problem 2: transfer to a new kind of case  
> After strokes, Patient R can name objects but grasps them clumsily. Patient S grasps them accurately but cannot identify them.
>
> **Headline:** "The brain has two vision systems that never communicate, each housed in one spot that does only that job."

> [!check]- Answer & Why  
> [Inference] **Split the headline:**
>
> - **Identifying and guiding action rely partly on different circuits:** plausible from these two cases, with medium confidence. This is a double dissociation, which makes "one task is just harder" a poor explanation. Wider evidence for ventral (identify) and dorsal (guide action) pathways strengthens it.
> - **The systems never communicate:** unsupported, high confidence. Being able to fail separately does not show that healthy systems work in isolation. As a claim of total separation, it also fits poorly with the brain's extensive cross-connections.
> - **Each is one spot with only one job:** unsupported, high confidence. Only two abilities were described. Damage may also cut wiring or disrupt distant connected areas.
>
> **Decisive limit (circuit):** specialization is not isolation.
>
> **Next test:** combine larger lesion groups, measures of connections and tasks needing both abilities, such as picking up an unfamiliar-looking tool in the way its purpose requires.

**Readiness check:** you have this if you can explain *why* your decisive limit matters more than the other flaws. If you cannot, go back to step 1 and check that each part is a single statement. Then ask what observation that part needs.

### Retention Anchors

**Decision triggers**

| When you see | Ask |
| --- | --- |
| "Lights up" | Compared with what? Is a mental state being guessed from a region? |
| "Brain center" | Needed for what, tested how, and connected to what? |
| "Dopamine" | Was it measured? Is wanting being confused with liking? |
| "Rewires your brain" | Did any useful ability improve beyond the trained task? |
| "While you sleep" | Strengthening old material, or learning new material? |

**Invariants**

- Split, measure, check lenses, pick the decisive limit, write.
- A verdict and your confidence in it are different things.
- Plausibility is not proof.
- A brain image does not by itself strengthen evidence for a benefit.

**Error traps**

- "I haven't read the study, so I can say nothing." You can say what the claim would need, and mark what you don't know.
- "I found a flaw, so it's false." Name the part the flaw affects and the evidence that would change your verdict.

**Your learning arc:** you began by fixing one kind of error at a time. You can now practise choosing the right check when a claim does not announce which kind of error it contains.

## Chapter 8 Synthesis: The Plausibility Audit: Judging Unseen Claims

*The scenarios and results below are invented for practice. This sheet applies the three units' concepts and some basic study-design reasoning. I haven't checked it against outside sources.*

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Claim, exactly as worded"] --> B["Split into sub-claims"]
    B --> C{"What does each sub-claim assert?"}
    C -->|"A place"| D["Involved, necessary or sufficient?"]
    C -->|"A chemical"| E["Wanting, liking or prediction error? Was it measured?"]
    C -->|"Sleep"| F["Strengthening old material or learning new?"]
    C -->|"Brain change"| G["What changed? Did anything useful improve?"]
    D --> H["Check comparison, group assignment, outcome, repetition"]
    E --> H
    F --> H
    G --> H
    H --> I["Find the weakest link that limits the claim"]
    I --> J["Verdict on the wording"]
    I --> K["Confidence in that verdict"]
    I --> L["Decisive next test"]
    L -->|"New result can raise or lower support"| J
    M["Brain image or jargon"] -.->|"Adds support only if the design tests what it shows"| H
```

### Side-by-Side Discrimination Table

| Confusable pair (A / B) | Use A when | Use B when | Failure mode |
| --- | --- | --- | --- |
| Involved / necessary | Activity in the part changes during the task | Disrupting or losing the part impairs the task | Reading "lights up" as "can't do it without this" |
| Necessary / sufficient | Removing it impairs the function | Activating it produces the function under the tested conditions | Calling a required part the whole "centre" |
| Wanting / liking | People seek or work for something | People enjoy it when they get it | Treating effort as proof of pleasure |
| Liking / prediction error | You are describing enjoyment | You are describing the gap between expected and received reward | Calling every dopamine signal "pleasure" |
| Strengthening / new learning | Material was studied before sleep | Material is first presented during sleep | Using evidence for one to sell the other |
| Trained gain / useful improvement | The practised task gets better | A relevant, untrained ability gets better | Treating a higher game score as a better life skill |
| Plausible / demonstrated | There is a reasonable route to the effect | The effect itself was tested and observed | Letting a mechanism stand in for a result |
| Unproven / contradicted | The needed test is missing or weak | Suitable evidence points against the claim | Saying "false" when you mean "not shown" |
| Verdict / confidence | You are stating how the claim stands | You are stating how sure you are of that judgement | Reading "unproven, high confidence" as "surely false" |

### Interleaved Practice Set

For each one, give a verdict, your confidence, the decisive limit and a next test.

> [!question] 1. The sleep lesson  
> An app says: "Brain scans show you can learn a new language while you sleep." In its study, everyone learned 40 words in the evening. People were randomly assigned to hear those words or unrelated sounds during sleep. The word group recalled more the next morning. Scans were taken, but the two groups' scans were not compared.

> [!check]- Answer & Why  
> **Verdict:** overstated. The study supports a narrower claim: replaying *already studied* words helped next-morning recall in this sample.
>
> **Confidence:** high that the study does not show a language being learned during sleep. It does not settle whether any new learning can occur in sleep.
>
> **Decisive limit:** it tested strengthening of old material, while the claim promises new learning. The scans add nothing to the comparison.
>
> **Next test:** randomly choose which never-studied words are played during sleep, then test whether people know those better than unplayed ones.

> [!question] 2. The honesty centre  
> A headline says: "Scientists find the brain's honesty centre." Region R was more active when people answered truthfully than when they rested with eyes closed. In a second study, people with damage to R told the truth as often as a comparison group.

> [!check]- Answer & Why  
> **Verdict:** "honesty centre" is not supported.
>
> **Confidence:** high that these results do not establish it. Lower on what R actually contributes.
>
> **Decisive limit:** truthful answering and resting differ in listening, deciding and speaking, so the first study does not isolate honesty. The damage result counts against R being necessary for truth-telling on the task used. It does not show that R plays no part.
>
> **Next test:** compare truthful and untruthful answers that are otherwise matched. This tests involvement more fairly, but would still not show necessity or sufficiency.

> [!question] 3. The craveable snack  
> An advert says: "Our snack boosts dopamine, so you'll enjoy it more." In a blind, randomised taste study, people given the new snack pressed a button more times to earn extra pieces than people given the old one. Both groups rated enjoyment about the same. Dopamine was not measured.

> [!check]- Answer & Why  
> **Verdict:** unproven for dopamine, and not supported for greater enjoyment.
>
> **Confidence:** high about what was and was not measured. Limited about whether a small enjoyment difference was missed, since no sample size or uncertainty range is given.
>
> **Decisive limit:** more button presses suggest more wanting in this task. That does not show more liking, and it does not reveal what dopamine did.
>
> **Next test:** if enjoyment is the promise, run a larger blind comparison with enjoyment as the main outcome. A dopamine claim would also need a suitable measure of dopamine.

> [!question] 4. The memory workout  
> "RecallGym rewires your brain for better memory at work." Volunteers chose whether to use it. After six weeks, users had improved more than non-users on the app's own game, and their scans had changed. Work memory was not measured.

> [!check]- Answer & Why  
> **Verdict:** unproven.
>
> **Confidence:** high that this study does not establish the work benefit. Low on whether the app has any such benefit.
>
> **Decisive limit:** the promised outcome was never measured. Self-selection also weakens the case that the app caused the differences. A changed scan does not close either gap.
>
> **Next test:** randomly assign people to RecallGym or an equally engaging activity, then measure untrained, work-relevant memory. Repeating a positive result would strengthen it.

### Novel Transfer Challenge

> [!question] The loyalty scanner  
> A recruiting firm claims: "Applicants whose reward centre lights up at your company logo will stay longer." As evidence, it scanned 40 employees with over five years of service. Their "reward centre" was more active when they saw the company logo than when they saw a scrambled image.
>
> 1. What does the study show?
> 2. What is the weakest link?
> 3. Design the decisive next test. Would randomly assigning people solve the problem?

> [!check]- Answer & Why  
> **What it shows:** in these long-serving employees, activity in the region differed between the two images. "Reward centre" is a label, and activity there does not tell you that someone feels loyal, wants the job or likes the company.
>
> **Verdict:** the prediction is unproven. **Confidence** in that judgement is high, based on the study as described.
>
> **Weakest link:** nobody's future staying was predicted. There is also no group that left. Years at the company may have *made* the logo meaningful, so the activity could be a result of staying. A scrambled image is a poor comparison too, because any recognisable logo differs from it in familiarity and meaning.
>
> **Decisive test:** scan applicants before hiring, keep the results out of hiring decisions, set the prediction rule in advance and follow the hires over time. Check whether the scan predicts staying better than information the firm already has.
>
> **Random assignment:** it is not the key tool here. The claim is about *prediction*, not about a method causing people to stay. The main need is to measure first and see what happens later.
>
> **What would move the verdict:** accurate predictions, repeated in new applicant groups, would raise support for using the scan to predict staying. Predictions no better than existing information would undercut its practical value. Neither result would prove that the region is a "loyalty centre".

