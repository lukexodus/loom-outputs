## Everyone Waits: Bystanders and Silent Rooms

### Advance Organizer

You have seen why people agree with a group. This unit asks why a group can **do nothing**, even when each member might have acted alone. It helps you diagnose silent meetings, unreported faults, and viral "nobody helped" stories. The next unit turns to what happens when someone tells you what to do.

**Two refreshers**

- **Counting people:** a proportion is a count divided by the group it came from, and a natural-frequency tree splits a whole number of cases into branches.
- **Why people agree:** informational influence means following others because they may know something, while normative influence means going along to avoid standing out.

> [!question] Entry Prediction  
> In a 1968 experiment, students sat in separate rooms and talked over an intercom. One voice then seemed to have a seizure and asked for help. Each student had been led to believe that either **(A)** they were the only listener, or **(B)** four other students could also hear.
>
> 1. What percentage reported the emergency before the fit ended, in A and in B?
> 2. Suppose five real listeners each behaved like the students in B. Compared with one listener in A, would the victim be much less likely, about equally likely, or much more likely to get help?

> [!check]- Answer & Why
>
> 1. About **85% in A** and **31% in B** (Darley and Latané). The groups were small, about 13 students in each of these conditions.
> 2. **About equally likely**, by calculation. Each listener stays silent with chance 0.69, so all five stay silent with chance $0.69^5 \approx 0.16$. Someone helps about 84% of the time.
>
> The second answer is not an observed result. The other listeners did not really exist, and the calculation assumes five people act without affecting one another. Each person became much less likely to act, which is a different fact from the victim going unhelped.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a man on the platform

A man sits down heavily against a pillar on a train platform. His eyes are half closed. He could be tired, or he could be seriously ill.

If you are alone, you study **him**. If you are in a crowd, you also study **the other people**. You see calm faces and think, "They don't look worried, so it is probably nothing." Meanwhile they are glancing at your calm face and thinking the same.

<!-- tapestry-visual:start id=ch05.it03.v1 -->
![Left, a lone passer-by looks directly at a slumped man. Right, five calm-faced people glance sideways at one another beside the same man, each privately unsure.](Attachments/ch05_it03_v1.jpg)
*Same event, different evidence: the crowd also reads calm faces that may be hiding the same doubt.*
<!-- tapestry-visual:end id=ch05.it03.v1 -->

In the picture, the **sideways glances** collect information, but the **calm faces** hide the **doubt**.

There is also a second problem. Even if everyone agrees the man is ill, each may think, "Someone else will call."

#### Representational: two different blocks

| Question in your head | What goes wrong | Name |
| --- | --- | --- |
| "Is something actually wrong?" | You privately doubt, but read others' calm as a sign that they know it is fine | **Pluralistic ignorance** |
| "Is it my job to act?" | The duty feels split among everyone who could act | **Diffusion of responsibility** |

```mermaid
flowchart LR
    U["Unclear event"] --> G["People glance at each other"]
    G --> C["Each sees calm faces"]
    C --> M["Each infers: others think it is fine"]
    M --> K["Each keeps looking calm"]
    K --> C
    M --> H["I hold back"]
    O["Others are able to act"] --> S["My share of the duty feels smaller"]
    S --> H
```

The loop matters: your calm becomes someone else's evidence.

#### Two numbers that are easy to confuse

- **Per-person rate:** the share of *bystanders* who help.
- **Anyone-helps rate:** the share of *emergencies* in which at least one person helps.

The first describes each helper. The second describes what happens to the victim.

**Worked example (made-up numbers).** A lone bystander helps 50% of the time. In groups of four, each person helps only 30% of the time, and we assume they decide independently. Is the victim worse off?

1. Start with 10,000 emergencies, because a large whole number keeps every branch easy to count.
2. Follow the cases where nobody has helped yet, because these are the only ones still waiting.
3. Apply the 30% rate to each of the four people in turn.

```mermaid
flowchart TD
    A["10,000 emergencies"] --> B["Person 1 helps: 3,000"]
    A --> C["No help yet: 7,000"]
    C --> D["Person 2 helps: 2,100"]
    C --> E["No help yet: 4,900"]
    E --> F["Person 3 helps: 1,470"]
    E --> G["No help yet: 3,430"]
    G --> H["Person 4 helps: 1,029"]
    G --> I["Nobody helps: 2,401"]
```

4. Subtract: $10{,}000 - 2{,}401 = 7{,}599$ emergencies get help, about **76%**.

Each person's rate **fell** from 50% to 30%, while the anyone-helps rate **rose** from 50% to 76%. (The tree counts the first helper. In real life, several people may help at once.)

#### Abstract: the invariant rule

If each of $n$ people helps with probability $p$, **and they act independently**:

$$
P(\text{anyone helps}) = 1 - (1-p)^n
$$

Here $(1-p)^n$ means multiplying the chance of "this person does not help" once for every person. Compare the result with the lone helper's rate:

| Lone rate | Each of 4 in a group | Anyone helps | Victim's chance |
| --- | --- | --- | --- |
| 50% | 30% | about 76% | Rises |
| 50% | 16% | about 50% | About the same |
| 50% | 10% | about 34% | Falls |

**The rule:** a drop in the per-person rate does not tell you which way the anyone-helps rate moved. You need both the size of the drop and the number of people.

### First-Principles Mechanism & Misconceptions

#### Why the misreading happens

You can feel your own doubt, but you can only see other people's **behavior**. They may be holding their faces steady for the same reason you are: nobody wants to overreact in public. So you compare your inside with their outside and wrongly conclude that you differ from them.

This combines both kinds of influence you already know. Informational influence says, "Maybe they know it is fine." Normative influence says, "I would look silly if I made a fuss." It is public calm without private certainty.

#### Why the splitting happens

The victim benefits no matter who helps, but the effort, risk, and awkwardness fall on whoever steps forward. When others could act, waiting feels less costly and any blame feels shared.

#### How the experiments separate them

In the **seizure study**, listeners could not see one another, so calm faces could not explain the drop. That points to responsibility being split.

In a **smoke study** by the same researchers, smoke seeped into a waiting room while students filled out forms.

| Condition | Result: someone reported the smoke |
| --- | --- |
| One student alone | 75% of students |
| Three strangers together | 38% of groups |
| One student with two actors told to stay passive | 10% of students |

If three students had each acted independently at the solo rate, we would expect $1 - 0.25^3 \approx 98\%$ of groups to report. The observed 38% was far lower, and even lower than for one person alone. People who did not report often settled on a harmless explanation for the smoke.

People watching each other are **not independent**, so the formula above can fail badly.

#### Misconception 1: "They hold back because they don't care"

> [!question] Predict  
> If indifference to others explains the silence, what should happen when the smoke threatens the bystander's *own* safety?

> [!check]- Refute and Repair  
> **Refute:** Indifference to others gives no reason to sit in your own smoky room, yet groups often did. In the seizure study, students who had not reported the fit also often appeared nervous and concerned.
>
> **Repair:** Caring can be present while action is blocked by doubt about the event or about whose job it is. Some people may not care, but silence alone does not show it.

#### Misconception 2: "A bigger crowd always means less help for the victim"

> [!question] Predict  
> In recordings of real street fights, would you expect larger crowds to make it less likely that *anyone* steps in?

> [!check]- Refute and Repair  
> **Refute:** A study of 219 public conflicts in Amsterdam, Cape Town, and Lancaster (Philpot and colleagues, published 2020) found that someone intervened in about 9 of 10. More bystanders went with a **higher** chance that the victim got help.
>
> **Limit:** This was observation, not random assignment. Serious conflicts might draw both bigger crowds and more helpers, which would be a confound.
>
> **Repair:** A crowd can lower each person's rate while adding more possible helpers. The victim's chance can rise, hold steady, or fall. The smoke study shows a fall, so "a crowd always helps" is wrong too.

#### Misconception 3: "Now that I know the name, I'm immune"

> [!question] Predict  
> You have just learned "pluralistic ignorance." In a silent room, does that tell you whether the others are calm because they know something?

> [!check]- Refute and Repair  
> **Refute:** No. The label cannot reveal what is behind their faces. A 1978 study found that teaching students about bystander research increased later helping, but many still did not help.
>
> **Repair `[Inference]`:** Turn the knowledge into actions that target each block. Say the doubt aloud ("I'm not sure he's all right. Do you see it?"). Assign the duty ("You in the green shirt, please call emergency services"). If danger seems possible, act or call without waiting for the crowd to agree.

#### Where the pattern weakens

| Condition | What to expect | Why |
| --- | --- | --- |
| Danger is clear and serious | Weaker inhibition, though not necessarily none (supported by a 2011 review of many studies) | Less room to doubt, and waiting is visibly costly |
| People cannot see others' reactions | Less misreading of faces; splitting can remain | No calm display to copy |
| One person clearly has the duty | That person feels less split responsibility | The job has an owner |
| Moving from lab to street | Check the event, the crowd, and which rate was measured | One experiment does not cover every setting |

### Contrasting Cases

| Case | Do people privately think something is wrong? | What keeps them still | Diagnosis |
| --- | --- | --- | --- |
| A lecturer asks "Any questions?" after a confusing explanation | Yes, many are lost | "Everyone else seems to get it" | Pluralistic ignorance |
| Sixty neighbors read that a playground gate is broken | Yes, clearly | "Someone has surely reported it" | Diffusion of responsibility |
| Coworkers smell something like burning and look at each other | Unsure | Calm faces, plus "a manager can check" | Both |
| **Non-example:** staff stay seated during an announced alarm test | No, they know it is a test | Accurate information | Neither |

Stillness alone diagnoses nothing. Ask what each person privately believes, what they infer about others, and who they think should act.

#### Worked example: the silent launch meeting

A team lead asks eight people, "Any concerns before we launch?" Nobody speaks. The launch fails because of a fault that three of them had noticed.

1. **State the observed behavior:** eight people were silent. This keeps what happened separate from why.
2. **Check private belief:** three had noticed the fault, so silence did not mean agreement.
3. **Check what they inferred:** if each thought, "Others aren't worried, so I've misunderstood," that is pluralistic ignorance.
4. **Check ownership:** if each thought, "The tester will raise it," that is diffusion.
5. **Name a rival explanation:** they may have feared being punished for speaking. Ask them privately before deciding.
6. **Redesign:** collect written concerns before discussion, and give one named person the job of arguing for delay. The first gets private responses before silence can spread. The second gives objecting an owner.

#### Your turn: the mystery fee

> [!question] Faded Example  
> A delivery app adds an unclear "adjustment fee" at the last checkout step. In a 5,000-member user group, one person asks, "Is this fee normal?" The post shows 900 views and no replies for a day.
>
> - **Observed behavior (given):** many views, no replies.
> - **Possible misreading:** ______
> - **Possible split duty:** ______
> - **One rival explanation:** ______
> - **One change to test:** ______

> [!check]- Answer & Why
>
> - **Misreading:** "Nobody else is bothered, so the fee must be normal." This requires viewers to be privately unsure and to treat silence as information.
> - **Split duty:** "One of the other 899 can answer or complain."
> - **Rival:** viewers never reached checkout, did not know the answer, or scrolled past without reading. A view count does not show attention.
> - **Test:** randomly assign similar questions to either a general post or one that asks a named moderator to reply, then compare reply rates. Random assignment helps rule out confounds.
>
> The fee may also be an example of drip pricing, but that explains how the price was shown, not why the group stayed quiet.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain the difference between the two blocks to action. Which one should be greatly reduced if bystanders cannot observe any reaction from others, including their silence?

> [!check]- Answer & Why  
> Pluralistic ignorance is a **misreading**: people privately doubt but take others' calm as evidence that all is well. Diffusion of responsibility is a **split duty**: people expect that others can act. Removing all view of reactions should greatly reduce the first. The second can remain, because merely knowing that others are there is enough.

> [!question] 2. Discrimination  
> Diagnose each.
>
> - (a) Each student found the reading hard but believes they are the only one.
> - (b) Everyone on a mailing list knows a link is broken and assumes the site manager has been told.
> - (c) A nurse is treating a fallen shopper, so others step back to give room.

> [!check]- Answer & Why
>
> - (a) **Pluralistic ignorance**, because each misjudges what others privately experience.
> - (b) **Diffusion of responsibility**, because the problem is clear but nobody owns the report.
> - (c) **Neither is shown.** A capable person is visibly helping, so stepping back may be the useful choice.

> [!question] 3. Novel transfer  
> A viral post says: "60 people saw a man collapse and only 2 helped. City people no longer care." What does this support, and what would you ask?

> [!check]- Answer & Why  
> Taking the post's counts as true, the per-person rate was $2/60$, about 3%, but the man **did** receive help. Two helpers may have been all there was room for. The post does not show indifference. Ask who could see the event, whether it looked serious, whether help was already under way, and what bystanders believed. One vivid story also cannot establish a change in city people over time.

> [!question] 4. Spiral link  
> A lone bystander helps 40% of the time. In groups of three, each helps 20% of the time, independently. Out of 1,000 emergencies, how many get help in each setting? Then explain why one person voicing worry might change a real group.

> [!check]- Answer & Why  
> **Alone:** 400 of 1,000. **Group of three:** the number with no help goes from 1,000 to 800, then 640, then 512. So 488 get help, which is **8.8 percentage points** higher, even though each person's rate halved.
>
> A voiced worry breaks the appearance that everyone agrees nothing is wrong. Like an ally in a conformity task, that person can make it easier for others to report what they privately think. In a real group, people affect each other, so you could no longer rely on the independence calculation.

### Retention Anchors

**Primitives**

- **Pluralistic ignorance:** private doubt, misread public calm.
- **Diffusion of responsibility:** the duty feels divided.
- **Per-person rate:** what share of bystanders help.
- **Anyone-helps rate:** what share of emergencies get at least one helper.

**Causal links**

- Unclear event → glances → calm faces → "it must be fine" → more calm faces.
- More possible helpers → smaller felt share of duty → each may act less.
- Lower individual rates and more individuals → the victim's chance may rise, hold, or fall.
- Clearer danger → typically weaker inhibition.

**Replace these beliefs**

- "Silence means they don't care" → first check doubt and ownership.
- "Bigger crowds always mean less help" → check the anyone-helps rate.
- "Knowing the name protects me" → voice the doubt, assign the task, or act.
