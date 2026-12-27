## Step by Step: Obedience and Its Conditions

### Advance Organizer

In *One Dissenter Changes the Room*, people faced a unanimous group, and a single ally sharply reduced how often they went along. Nobody there was giving orders.

This unit adds someone who does. **Obedience** means following a direct instruction from a person who seems to be in charge. The problem to solve is why the same kind of person follows a harmful instruction in one setting and refuses it in another.

**One refresher:** in a fair comparison, two versions differ in one thing only, so a gap in behavior can be traced to that thing (apart from chance).

> [!question] Entry Prediction  
> In the 1960s, Stanley Milgram told volunteers they were testing whether punishment helps learning. Each volunteer, the "teacher", was told to give a "learner" a stronger electric shock after each mistake, using 30 switches running up to 450 volts. A researcher told the teacher to continue. The learner was an actor and got no shocks, but the setup was designed to look real.
>
> In the comparison version, the learner could be heard crying out from the next room, and **25 of 40** teachers went to the top switch.
>
> Write down a number out of 40 for each change:
>
> 1. The learner sits in the same room.
> 2. The researcher leaves and gives instructions by phone.
> 3. Two other "teachers" (actors) refuse to continue.
> 4. No one orders any increase, and teachers choose the shock level.

> [!check]- Answer & Why  
> The counts were **16, 9, 4, and 1**.
>
> The volunteers were recruited in a similar way for each version. What changed was the situation: how hard the learner was to ignore, how present the person giving orders was, whether anyone else refused, and whether there was an order at all. If your four guesses were close together, you were probably predicting from the *person* rather than the *conditions*.

---

### Intuition to Formalism

#### Start concrete: two sales desks

Ana and Ben are new phone agents. Each is told to tell callers something slightly misleading.

|  | Ana's desk | Ben's desk |
| --- | --- | --- |
| Who instructs | A team lead sitting beside her | A manager who sent one message |
| Who is affected | A voice on the line | A customer across the counter |
| Coworkers | All read the script | Two openly refuse |

You can probably guess that Ana is more likely to comply. The experiments test each of those differences.

#### The matched comparisons

The counts below come from a 2014 reanalysis of Milgram's conditions that checked rates against his original data sheets. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC3976349)

| Version | What changed | Went to 450 V | Percent |
| --- | --- | --- | --- |
| Comparison: cries heard through a wall | none | 25 of 40 | 62.5% |
| Same room | learner closer | 16 of 40 | 40% |
| Teacher holds learner's hand on the shock plate | closer still | 12 of 40 | 30% |
| Researcher instructs by phone | authority absent | 9 of 40 | 22.5% |
| Two peers refuse | refusal is visible | 4 of 40 | 10% |

Moving the learner into the room lowers the rate by 22.5 **percentage points**. As a **percent change**, that is 36% fewer obedient teachers, since $(25-16)/25 = 0.36$.

The floor plans below show what "closer" means. The **Teacher** and **Learner** start with a **Wall** between them, then share the **Same room**, then are **Touching**.

<!-- tapestry-visual:start id=ch05.it04.v1 -->
![Three floor plans showing the learner first behind a wall, then in the same room as the teacher, then touching the teacher's hand, with the experimenter present in all three.](Attachments/ch05_it04_v1.jpg)
*Only the learner's closeness changes from left to right.*
<!-- tapestry-visual:end id=ch05.it04.v1 -->

#### The structure underneath

```mermaid
flowchart LR
    A["Instruction side<br/>present, clear, consistent"] -->|raises| C["Teacher takes<br/>the next step"]
    V["Victim side<br/>close, familiar,<br/>harm directly yours"] -->|lowers| C
    P["Peers openly refuse"] -->|lowers| C
    C --> S["Last step becomes<br/>the reference point"]
    S -->|"next request looks<br/>only slightly bigger"| C
```

#### Now name the three ideas

1. **Legitimate authority** is someone you accept as having the right to direct you in this setting. A referee has it on the pitch, but not over your dinner order.
2. **Incremental escalation** is reaching an extreme act through many small steps. Milgram's switches rose 15 volts at a time.
3. **Situational moderators** are features of a setting that turn an effect up or down. Closeness, presence, and peer refusal are three.

**The rule.** Compared with an otherwise matched case, expect obedience to:

- **fall** when the authority is absent, unclear, or divided;
- **fall** when the person harmed is closer or more familiar, or your part in the harm is more direct;
- **fall** when peers visibly refuse.

The rule predicts a *direction*. It does not give you an exact percentage for a new setting.

---

### First-Principles Mechanism & Misconceptions

#### Why might these conditions matter?

These are **candidate mechanisms**, meaning proposed explanations. The counts alone do not prove which one is right. [Inference]

- **An instruction offers a place to put responsibility.** "They told me to" is easier to believe when the person in charge is standing there.
- **Closeness makes the harm hard to set aside.** A face in the room competes with the instruction for attention.
- **Refusers show that stopping is possible.** They give a worked example of how to say no.
- **Small steps hide the total.** If you just gave 135 volts, 150 is judged as "15 more" and not as "a painful shock to a stranger."

A **rival explanation** is that many teachers were not simply submitting. They continued because they believed in the scientific goal and sided with the researcher. In a partial rerun by Jerry Burger, the researcher used four increasingly forceful prompts. The last one, which sounded most like an order, was followed by no one. That is awkward for "people just do as they're told." [chesterrep.openrepository.com](https://chesterrep.openrepository.com/server/api/core/bitstreams/c64006b8-d98e-4531-a241-12308fc60209/content)

This is not a clean test, though, because the fourth prompt only came after three others had already been resisted. [chesterrep.openrepository.com](https://chesterrep.openrepository.com/server/api/core/bitstreams/c64006b8-d98e-4531-a241-12308fc60209/content)

**A limit on escalation:** the versions in the table all used small steps. Comparing them cannot show what escalation itself adds. That would need a version with the same final act and no gradual build-up.

#### Misconception 1: "Only unusually cruel people follow harmful instructions"

> [!question] Predict  
> If cruelty drove the results, what should happen when teachers are free to choose any shock level?

> [!check]- Answer & Why  
> Cruel people would now have an open opportunity, so many should choose high shocks. In fact only 1 of 40 went to the maximum when choosing freely.  
> [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC3976349)  
> **Refute:** most did not seek out the harm. The top-switch rate also moved from 62.5% to 10% when the situation changed.
>
> **Repair:** ordinary people can be led to harm by particular conditions. Individuals still differ (some refused in the comparison version), but cruelty cannot explain the swings between versions.

#### Misconception 2: "People obey any authority under any conditions"

> [!question] Predict  
> Suppose the researcher says *stop*, while the learner insists the teacher continue. How many of 20 teachers continue?

> [!check]- Answer & Why  
> **None.** All 20 stopped.  
> [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC3976349)  
> **Refute:** teachers were not following whoever made a demand. It mattered who was asking and for what.
>
> **Repair:** obedience is conditional. It depends on whether the source is accepted as in charge, whether the instruction is clear and consistent, and what pulls the other way. Note that this case only shows people stopping when told to, which is much easier than defying an order.

#### Misconception 3: "Now that I can name this, I'm protected"

**Predict:** most readers expect that they would stop early. **Refute:** people forecasting Milgram's results badly underestimated obedience, and none of the comparisons above show that knowing about it protects anyone. **Repair:** change the situation instead of trusting the label. Decide your stopping line before the first step, check the total distance travelled, and find someone who will refuse with you. [Inference: these follow from the mechanisms, but were not tested here.]

#### Where the lab results stop

- **Chance and small groups.** Two versions that differed only in which actors played the roles produced 26 of 40 and 20 of 40. Treat gaps of about that size with caution. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC3976349)
- **Not fully fair comparisons.** Versions were run one after another, without random assignment across them.
- **Setting and script.** The work has been questioned because the researcher sometimes departed from the script and some teachers may have doubted the shocks were real.
- **Time and method.** Burger's ethically limited version stopped at 150 volts. There, 70% were willing to go further, so high compliance was not just a 1960s curiosity. It cannot tell us how many would have reached 450 volts. [NBC News](https://www.nbcnews.com/id/wbna28311281)

---

### Contrasting Cases

#### Worked example: the warranty script

**Case.** A team lead sits beside new call agents. In week 1 they say "many customers add the warranty." In week 2, "we strongly recommend it." In week 3, "your device isn't covered without it," which is false.

| Step | Diagnosis | Why this step |
| --- | --- | --- |
| 1. Is there an instruction? | Yes, from the team lead | Without one, obedience is the wrong diagnosis |
| 2. Authority | Legitimate role, physically present | Both should raise compliance |
| 3. Victim | A distant voice, though the agent speaks the lie directly | Distance raises compliance; direct involvement works against it |
| 4. Peers | No one refuses | No visible example of stopping |
| 5. Escalation | Puffery, then pressure, then falsehood | Each week is compared with the last |
| 6. Fair test | Randomly assign new agents to a lead beside them or a lead who messages them, keeping all else equal | Tells presence apart from other differences |

#### Faded example: the cancellation desk

> [!question] Your turn  
> An area manager messages gym staff: "Stall anyone who wants to cancel." Members stand at the desk. One experienced colleague openly processes cancellations at once. Fill in authority, victim, and peers. Which way does each push, compared with a manager on site, cancellations by email, and no refuser?

> [!check]- Answer & Why
>
> - **Authority:** absent. Pushes obedience down, because the order is easier to set aside.
> - **Victim:** face to face. Pushes it down, because the member's frustration is hard to ignore.
> - **Peers:** one visible refuser. Likely pushes it down by showing that refusal is possible.
>
> The prediction is *less* stalling than in the comparison case. It is not "no stalling," and the case gives no basis for a percentage.

#### Two real cases and a non-example

|  | Hospital phone order | Changed hospital order | Friends' sneakers |
| --- | --- | --- | --- |
| What happened | In a 1966 field study, 21 of 22 nurses began to give an excessive dose ordered by an unfamiliar "doctor" on the phone (they were stopped) | In a 1977 study, only 2 of 18 carried out a similar order, when the drug was familiar and they could consult others | You buy the shoes your friends all wear |
| Instruction? | Yes | Yes | **No** |
| Diagnosis | Obedience within a work hierarchy | Obedience much reduced | Peer influence, **not** obedience |

The first column is a warning. A phone order was obeyed by nearly everyone, although Milgram's phone version had low obedience. Routine, training, and workplace rank can outweigh distance. The first two studies also differ in more than one way, so neither change can be credited alone.

---

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Name three situational moderators of obedience and their direction. Then explain how incremental escalation might keep someone going.

> [!check]- Answer & Why  
> Obedience tends to fall when the authority is less present, when the victim is closer, and when peers refuse.
>
> With escalation, the previous step becomes the reference point, so the next one looks like a small change even when the total is large. This is a candidate mechanism: comparing versions that all escalated cannot isolate it.

> [!question] 2. Discrimination  
> In one version, a fellow "teacher" proposed raising the shocks, and only 4 of 20 went to the top. But the researcher had also left, and the proposal was a suggestion rather than an assigned order. Can you conclude that lower legitimacy caused the low rate?

> [!check]- Answer & Why  
> **No.** The person's standing, the researcher's presence, and the directness of the instruction all differed from the comparison version. These are confounds.  
> [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC3976349)  
> In a different version, where a peer was actually put in charge after the researcher left, 55% went to the top. To test legitimacy, change only who gives the same clear order, with the same presence. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC3976349)

> [!question] 3. Novel transfer  
> A marketing firm has two teams posting fake product reviews.
>
> - **Team X:** each worker writes the text, and a coworker clicks "post." The boss is in the room.
> - **Team Y:** each worker writes and posts. The boss emails from another city. Two coworkers have openly refused.
>
> Which team should show more compliance, and why? Name one thing you cannot conclude.

> [!check]- Answer & Why  
> **Team X.** The boss is present, nobody visibly refuses, and each worker's part in the harm is less direct. In Milgram's version where the teacher only helped while someone else pressed the switches, 37 of 40 stayed to the top.  
> [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC3976349)  
> You cannot say which of the three differences did the most work, because they change together. You also cannot carry the lab percentages over to review writing.

> [!question] 4. Spiral link: *One Dissenter Changes the Room*  
> How is "two peers refuse" like having an ally in a line-judging group? Why should you still not promise that one refuser will always stop obedience?

> [!check]- Answer & Why  
> Both break the appearance that everyone accepts what is happening, which makes a different response easier. The difference is that line judging involves group pressure on an answer, while Milgram adds an instruction from an authority.
>
> In Burger's rerun, participants who first saw one actor refuse still continued past 150 volts 63% of the time, close to the 70% without that model. It differed from Milgram's two-refuser version in several ways (including number and timing), so it does not show why. It does show that "one refuser" is not a guaranteed fix. [NBC News](https://www.nbcnews.com/id/wbna28311281)

---

### Retention Anchors

**Primitives**

- **Legitimate authority:** accepted right to direct, in this setting.
- **Incremental escalation:** small steps toward an extreme act.
- **Situational moderator:** a setting feature that turns an effect up or down.

**Causal edges**

- Authority absent or divided → obedience tends to fall.
- Victim closer, or your part more direct → tends to fall.
- Peers visibly refuse → tends to fall.
- Previous step as reference point → next step looks small. [Inference]

**Refuted**

- "Only cruel people comply." The situation shifts rates widely.
- "People obey anyone, always." Obedience is conditional.
- "Naming it protects me." Plan a stopping line and find an ally.

**Diagnostic question:** *Who is instructing, who bears the harm, who has refused, and how far have the steps already travelled?*
