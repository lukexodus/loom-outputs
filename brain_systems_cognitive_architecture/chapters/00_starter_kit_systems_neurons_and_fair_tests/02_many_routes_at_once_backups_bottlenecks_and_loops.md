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
