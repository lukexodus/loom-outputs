## Memory Rebuilds: Wording Changes Recall

### Advance Organizer

Chapter 3 asks what gets into the mind and what stays there. You have two tools already:

- **Attention and capacity (ch03.it01):** attention picks up only part of a scene, and working memory (what you can hold in mind at once) fits only a few chunks, so much never gets in.
- **Equivalent frames (ch01.it01):** two wordings of the same outcome, such as "75% lean" and "25% fat", can lead to different judgments.

This unit covers the gap between **taking something in** and **reporting it later**. Product reviews, customer surveys, witness statements, team debriefs and retold viral stories are all memory reports. None of them is the event itself.

> [!question] Entry Prediction  
> Students watch a short film of a car accident. **No glass breaks.** Right afterward:
>
> - 50 are asked how fast the cars were going when they **smashed into** each other.
> - 50 are asked the same question with **hit**.
> - 50 get no speed question.
>
> One week later, everyone is asked: "Did you see any broken glass?"
>
> 1. How many of each 50 say yes? Write down three numbers.
> 2. Would a single comparison between "smashed" and "hit" tell you whether "hit" also has an effect?

> [!check]- Answer & Why
>
> 1. **Smashed: 16. Hit: 7. No speed question: 6.**
> 2. **No.** You need the third group as a comparison condition. It shows that a few people report glass even with no speed question, and that "hit" lands close to that level.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two experiments

Loftus and Palmer (1974) ran both. In the first, 45 students watched crash clips and estimated speed. Each group of 9 got a different verb.

| Verb in the question | Average speed estimate (miles per hour) |
| --- | --- |
| smashed | 40.8 |
| collided | 39.3 |
| bumped | 38.1 |
| hit | 34.0 |
| contacted | 31.8 |

Stronger verbs went with faster estimates. There is a **rival explanation**, though. A witness's memory might be unchanged, with the verb only nudging the guess: "I'm not sure, but 'smashed' sounds fast, so I'll say 40." The groups were also small.

The second experiment is the one from your prediction. It asked about something new, a week later.

| Question right after the film | "Yes, I saw glass" | Proportion |
| --- | --- | --- |
| "smashed into" | 16 of 50 | 32% |
| "hit" | 7 of 50 | 14% |
| no speed question | 6 of 50 | 12% |

"Smashed" sits 18 percentage points above "hit". Notice also that most people, even in the "smashed" group, correctly said no. The wording shifted the odds of a false report. It did not control every witness.

#### Representational: a mosaic rebuilt

Picture someone rebuilding a mosaic from a few **saved tiles**. There are **gaps**. A bystander's tiles, shaded a little differently, slip into some of them. The rebuilder sees one finished **rebuilt picture** and does not notice which pieces came from elsewhere.

<!-- tapestry-visual:start id=ch03.it03.v1 -->
![A person rebuilds a mosaic of two cars from a few original tiles while a bystander slips differently shaded glass-shard tiles into the empty gaps unnoticed.](Attachments/ch03_it03_v1.jpg)
*Recall as rebuilding: outside pieces can fill gaps and pass as part of the original.*
<!-- tapestry-visual:end id=ch03.it03.v1 -->

**How the picture maps:** saved tiles are what you took in and kept, gaps are what you missed or lost, the bystander's tiles are information that arrived later, and the finished mosaic is your report.

**Where it breaks:** *you* can see the different shade in the picture. From inside a memory there is often no such color difference. Also, a mosaic is finished once, but a memory can be rebuilt every time you are asked.

The same structure as a cause-and-effect diagram:

```mermaid
flowchart TD
    E["Event"] -->|"attention takes in only part"| F["Saved fragments"]
    F --> R["Rebuilding at the moment of recall"]
    L["Later material: question wording, other people, captions"] --> R
    K["General knowledge: hard crashes often break glass"] --> R
    R --> A["Report: I saw glass"]
    W["Weak sense of where each detail came from"] --> A
    A -.->|"can feed the next rebuilding"| R
```

#### Abstract: three names for what you just saw

- **Reconstructive memory:** recall is rebuilding at the time you remember, using saved fragments, general knowledge and things learned since.
- **Misinformation effect:** misleading information met *after* an event changes what people later report about it.
- **Source confusion:** you have a piece of content but mix up where it came from. Something you heard, read or assumed gets reported as something you saw.

> **The rule:** a memory report contains what was taken in and kept, plus whatever filled the gaps. The report alone does not tell you which part is which.

### First-Principles Mechanism & Misconceptions

#### Why can one verb reach a week into the future?

1. **The record starts incomplete.** Attention and capacity limits leave gaps.
2. **The question carries content.** "Smashed" asks about speed while also suggesting a violent crash.
3. **Gaps get filled with what fits.** Violent crashes usually break glass, so glass seems to belong.
4. **The origin is easy to lose.** A week later, "there was probably glass" can feel like "I saw glass."

A verb could therefore work in two ways, and they need different evidence.

| Route | What changes | What would suggest it |
| --- | --- | --- |
| Guess nudge | The answer given at that moment | Estimates shift while the witness is unsure |
| Material folded into memory | What the witness later takes to be remembered | A new, related detail appears after a delay |

The second experiment fits the second route, but the details are still debated. McCloskey and Zaragoza (1985) argued that misleading information need not erase the original: some people never took in the detail, and others go along with what they were told. Lindsay (1990) found that source confusion does happen. People were told to ignore a later account because its details were wrong, yet some still reported those details as witnessed when the two sources were hard to tell apart.

#### Misconception 1: "Memory replays events like a recording"

> [!question] Predict  
> If memory worked like a video recording, what should the three glass counts have looked like?

> [!check]- Answer & Why  
> **About the same**, apart from chance variation, because everyone watched the same film.
>
> **Refute:** the counts were 16, 7 and 6.  
> **Repair:** treat recall as a rebuilding that later material can enter.

#### Misconception 2: "A vivid, confident memory must be accurate"

> [!question] Predict  
> The day after the September 11, 2001 attacks, students described how they heard the news, and also described an ordinary recent event. They were tested again weeks or months later. Which memory stayed closer to the first account? Which *felt* more trustworthy?

> [!check]- Answer & Why  
> **Refute:** Talarico and Rubin (2003) found that both memories lost consistency at about the same rate. The attack memory, however, stayed more vivid (clear and detailed) to its owner and was trusted more.
>
> **Repair:** how clear a memory feels and how accurate it is are separate measurements. Confidence is not worthless: in a first, uncontaminated police lineup run properly, high confidence tends to go with higher accuracy (Wixted and Wells, 2017). It is a much weaker guide after discussion, suggestion or repeated questioning.

#### Misconception 3: "I know the name of this effect, so I'm protected"

> [!question] Predict  
> People read a misleading account and are then specifically warned that it may contain errors. Does the misinformation effect disappear?

> [!check]- Answer & Why  
> **Usually not.** A review of many studies (Blank and Launay, 2014) found that such warnings cut the effect to less than half on average, without reliably removing it.
>
> **Repair:** a specific warning helps. Simply knowing a textbook term gives you no way to tell which detail came from where. `[Inference]` Procedure protects better: record accounts early, before people talk, using neutral questions.

A reward for accuracy is no automatic cure either. Rewards do not always add effort, and sometimes they weaken it. Even a harder search cannot recover a detail that never got in.

#### Boundaries: do not apply the lab result everywhere

| The effect tends to be larger when | The effect tends to be smaller when |
| --- | --- |
| The detail was minor or barely noticed | The detail was central and clearly seen |
| Delay has weakened the original | The original is still fresh |
| The later claim is plausible | The later claim is blatantly wrong |
| Sources are similar and easy to mix up | Sources are clearly distinct |

Film clips watched by students are not real emergencies. Yuille and Cutshall (1986) interviewed 13 witnesses to a real shooting months later. Their accounts were largely accurate and resisted two misleading questions. That small study does not cancel the lab findings. It shows why you must ask what this person saw, how well, and what reached them afterward.

### Contrasting Cases

| Case | Later material | What gets reported | Diagnosis |
| --- | --- | --- | --- |
| **A. Witness question:** "How fast when they smashed?" | A verb implying violence | Higher speed, sometimes glass | Suggestion in the question; misinformation effect for the false glass |
| **B. Co-witnesses:** two people see one event from different angles, then talk | A partner's observations | Things only the partner could have seen | Source confusion through social talk |
| **C. Ad after tasting:** an ad describes a drink you already tried | The ad's description | A taste closer to the ad | The same rebuilding in a consumer setting (Braun, 1999) |
| **Non-example 1:** meat labeled "75% lean" | None about a past event | A more favorable rating now | Framing effect, not a memory change |
| **Non-example 2:** "The caption said smoke, but I saw none" | A false caption | Source stated correctly | Exposure to misinformation, with no source confusion |

For case B, Gabbert and colleagues (2003) found that 71% of people who discussed the event later reported items they could only have picked up from their partner. Agreement between two witnesses who have talked can be one observation counted twice.

#### Worked example: the snack booth

*Hypothetical:* shoppers taste a new cracker at a busy booth. That evening the brand texts them: "How much did you love that loud, fresh crunch?" A week later many describe it as very crunchy, and the brand declares the recipe a success.

| Step | Diagnosis | Why this step matters |
| --- | --- | --- |
| 1. Separate event from report | The brand has week-later descriptions, not tasting data | A report may include later material |
| 2. Ask what got in | A quick bite amid distractions, so texture may be weakly recorded | Weak details leave room for filling |
| 3. Find what arrived later | A text asserting crunch while appearing only to ask | This is the suggestion |
| 4. State a candidate mechanism | The wording is folded into the rebuilt memory, and its source is lost | It names a causal path you can test |
| 5. List rivals | The cracker really was crunchy; people politely went along; mainly fans replied | Each could produce the same reports |
| 6. Design a test | Serve a deliberately soft batch. Randomly assign a loaded text, a neutral text or no text. A week later ask everyone "Describe the texture." | If more "crunchy" answers follow the loaded text, the wording caused a shift |
| 7. Redesign | Collect impressions before any messaging, with a neutral restatement: "How would you describe the texture?" | It removes the planted detail |

The word *misinformation* fits only if the suggestion misleads. If the cracker really was crunchy, the text could still influence reports, but the reports alone could not show it.

#### Faded example: your turn

> [!question] The smoke caption  
> *Hypothetical:* 80 people watch the same clip of an alarm going off in a store. There is no smoke. Half then read "Shoppers flee as smoke fills store." Half read "Alarm sounds at store." A week later, "Did you see smoke?" gets a yes from 14 of 40 in the first group and 4 of 40 in the second.
>
> 1. Give both proportions and the gap in percentage points.
> 2. Name the mechanism and say which two sources may be mixed up.
> 3. Give one rival explanation and a change to the test that would check it.

> [!check]- Answer & Why
>
> 1. $14/40 = 35\%$ and $4/40 = 10\%$, a gap of **25 percentage points**.
> 2. **Misinformation effect**, with possible **source confusion** between the caption and the clip. The caption's content is reported as something seen.
> 3. **Rival:** some people know they only read about smoke but say yes to go along. **Check:** ask "Did you see it, read it, both, or neither?" and state that "neither" or "only read it" is a fine answer. If many still choose "see," going along is a weaker explanation.

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Explain how a verb in a question could produce a false detail a week later.

> [!check]- Answer & Why  
> The original record has gaps. The verb suggests something about the event. At recall, the person rebuilds it, filling gaps with what fits that suggestion, and may lose track of the fact that the detail was never seen. A complete answer includes **gap, later material, rebuilding and lost source**.

> [!question] 2. Discrimination  
> Which case shows source confusion?
>
> - A. "A comment said the cashier shouted. I didn't hear it myself."
> - B. After a friend keeps mentioning the shouting, a shopper says "I heard her shout," though the cashier never did.
> - C. "I never noticed the price tag."

> [!check]- Answer & Why  
> **B.** Content from a friend is reported as firsthand experience. A keeps the source straight. C reports a gap without filling it.

> [!question] 3. Novel transfer  
> A team misses a delivery. The manager opens the review with "When did you all first realize the supplier was unreliable?" A month later, several members recall early doubts. What might have happened, and how would you run the review instead?

> [!check]- Answer & Why  
> The question **presumes** that everyone had doubts and that the supplier was the cause. Members may rebuild their memories to fit, and group talk may spread one person's doubt to others. This is a candidate mechanism, not proof: the doubts may have been real.
>
> **Better:** check messages written before the failure; have each person write an account alone before discussion; ask "What did you notice, and when?"; label each claim as seen firsthand, heard or inferred.

> [!question] 4. Spiral link to ch01.it01  
> Is "smashed" versus "hit" the same kind of contrast as "75% lean" versus "25% fat"? Run the outcome equivalence check.

> [!check]- Answer & Why  
> **No.** "75% lean" and "25% fat" state the same fact. "Smashed" claims a more violent collision than "hit", so the wordings are not equivalent. Both show that wording matters, but the verb can **add content** that later gets reported as memory.

### Retention Anchors

**Primitives**

- **Reconstructive memory:** recall rebuilds.
- **Misinformation effect:** misleading later information changes reports of an earlier event.
- **Source confusion:** the content survives, but its origin is mistaken.

**Causal edges**

- Limited attention and capacity → gaps.
- Gaps plus plausible later material → higher chance of a false detail.
- Similar sources → harder to tell "I saw" from "I heard."
- Talk between witnesses → accounts that agree for a shared, possibly wrong, reason.

**Refuted**

- Memory is not a replay.
- A clear, confident memory is not guaranteed to be accurate.
- Knowing an effect's name does not make you immune.
- One lab result does not apply with equal strength everywhere.

**Field test:** What got in? What arrived afterward? Can the person tell the two apart? What comparison would show that the later material made a difference?
