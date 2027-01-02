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
