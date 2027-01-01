## Same Camera, Two Residents

### Advance Organizer

In Chapter 1, two patients needed one ventilator, and helping one visibly meant not helping the other. Surveillance trade-offs are harder to see. A camera can help one person and burden another at the same moment, without anyone choosing between them face to face.

This unit gives you four tools for seeing that burden: **autonomy**, **information flow**, **consent** and the **chilling effect**. You will keep using your case map from earlier: who decides, what the options are, and who is affected.

> [!question] Entry Prediction  
> A street has cameras. Daniel walks past them to a weekly appointment at a counselling clinic. He has done nothing wrong. Footage is deleted after 30 days, and so far nobody has watched any clip of him.
>
> What does the camera cost him? Pick one and write one sentence of reasoning.
>
> - (a) Nothing.
> - (b) Something, but only if someone misuses the footage.
> - (c) Possibly something, even if nobody ever looks.

> [!check]- Answer & Why  
> **(c).** If Daniel *knows* he may be recorded, he may change what he does: take a longer route, or stop going. That cost happens before anyone presses play.
>
> Answer (b) catches a real danger but misses this one. Answer (a) assumes that only wrongdoers have a reason to avoid being seen.

### Intuition to Formalism

#### The concrete case: Alder Street

*(This case is invented, and its details are stipulated: take them as true.)*

**Rosa** runs a small grocery. After two break-ins she began closing at 6 p.m., because she was afraid to lock up after dark.

The street's business association then installed six cameras that together cover the whole street. Signs announce them. Footage is kept for 30 days. Any of the five committee members can watch it, and police can ask for it.

Rosa now closes at 9 p.m. She earns more and walks to her bus without dread.

**Daniel** lives around the corner. Every Thursday he visits a counselling clinic two doors from Rosa's shop. Two committee members know his family. Since the cameras went up, he has been taking a dark back lane to the clinic's rear gate, adding 12 minutes. Some weeks he skips.

<!-- tapestry-visual:start id=ch02.it01.v1 -->
![Split scene sharing one street camera. On the left, a shopkeeper calmly locks her shutter at night. On the right, a man looks up at the camera and turns into a back lane instead of walking to the clinic door.](Attachments/ch02_it01_v1.jpg)
*Same camera, two residents: Rosa gains three evening hours; Daniel loses an easy, open walk to his appointment.*
<!-- tapestry-visual:end id=ch02.it01.v1 -->

#### The representation: two effects from one device

| Question | Rosa | Daniel |
| --- | --- | --- |
| What does the camera see? | Her shutter, her closing time | His walk to a clinic |
| What can they now do? | Stay open late | Less than before, as he sees it |
| What do they fear? | Another break-in | A neighbour learning about his counselling |
| Can the committee see the effect? | Yes: longer hours, fewer break-ins | Hardly: a missed appointment leaves no record on the street |

```mermaid
flowchart TD
    C["Camera network"] --> K["People know they may be recorded"]
    C --> F["Footage is stored and can be searched"]
    K --> B["Burglars are discouraged"]
    B --> R["Rosa stays open later"]
    K --> D["Daniel detours or skips"]
    F --> P["To police, about a break-in"]
    F --> N["To a neighbour, about Daniel's visits"]
```

#### The abstract version: four ideas

**1. Autonomy** is a person's ability to run their own life by their own reasons. Notice that it sits on *both* sides here. The camera widens Rosa's autonomy and narrows Daniel's. "Safety versus freedom" is too crude, because Rosa's safety is part of her freedom.

**2. Privacy as appropriate information flow.** Privacy is not simply secrecy. Information comes with expectations from the setting where it arose. What you tell a doctor may properly go to a nurse treating you, but not to your boss. The philosopher Helen Nissenbaum calls this idea *contextual integrity*. To check a flow, ask five things:

- **About whom** is the information?
- **What** information is it?
- **From where** does it come (which setting, and collected by whom)?
- **To whom** does it go?
- **On what terms** (for what purpose, with what limits)?

Then ask: *does this movement fit the setting the information came from?*

**3. Meaningful consent** is agreement that really can give permission. It needs all of these:

- **Informed:** the person understands what will happen.
- **Free:** they can say no, or later stop, without giving up something important.
- **Specific:** they agreed to *this* flow, not to "whatever we decide".

**4. A chilling effect** happens when people hold back from acceptable activity because they know or believe they may be watched and fear what could follow. Nobody has to forbid anything, and nobody has to be punished.

> **The invariant rule:** do not judge "the camera" as one thing. For each person, trace what it lets them do and what it leads them to stop doing. For each flow of information, ask whether it fits the setting it came from.

#### Worked example: one camera, three flows

**Step 1. Separate the flows.** The same footage can travel to different places, so a single verdict on "recording" would blur them.

**Step 2. Run the five questions on each.**

| Flow | What moves, to whom, on what terms | Fits? |
| --- | --- | --- |
| A | Clip of a break-in goes to police investigating that break-in | Yes |
| B | A committee member browses clips and tells a neighbour about Daniel's Thursdays | No |
| C | The association sells route records to an insurance company | No |

**Step 3. Give the reason.** A fits because the recipient and purpose match why people on the street accept a camera at all: dealing with crimes there. B fails because being glimpsed by a passer-by is different from being searchable by someone who knows you. C fails because the information leaves the setting for a buyer and a purpose unconnected to street safety.

**Step 4. Check autonomy and chill.** Rosa's gain depends mainly on burglars knowing the cameras are there and on flow A. It does not need B or C. Daniel's fear is about B.

**Step 5. Look for options.** The committee (the decision-maker) can do more than keep or remove the cameras. It can black out the clinic doorway in the recording, allow viewing only after a reported incident, log who viewed what, and forbid sale or sharing.

**Step 6. Name what is left over.** A blacked-out doorway might also hide an attack there. Daniel may not trust the blackout and keep detouring. Even a good design can leave a **moral remainder**: a real loss that the best choice does not erase.

### First-Principles Mechanism & Misconceptions

#### Why does watching change behaviour?

1. A passer-by sees you once and may forget. A recording **lasts**.
2. A lasting record can be **replayed** by people who were not there.
3. A network can **join** clips, turning separate sightings into a routine: every Thursday, 4 p.m.
4. You cannot tell who will watch, so you plan around the viewer you **fear**.
5. So you **adjust** before anything happens.

The same chain discourages the burglar and Daniel. We call the first *deterrence* and count it as a gain. We call the second a *chilling effect* and count it as a cost. The difference lies in our judgement about the activity, and the camera cannot make that judgement.

**Boundary conditions.** Chill and bad flow are different problems:

| Variation on Alder Street | Chilling effect? | Inappropriate flow? |
| --- | --- | --- |
| The cameras are empty dummies, and Daniel believes they work | Yes | No: nothing is recorded |
| The cameras are hidden, Daniel has no idea, and clips go to his employer | No: he cannot adjust to what he does not know about | Yes |

**What real cameras do.** The Alder Street benefit is stipulated. In research, a 40-year review found that camera schemes are associated with a significant and modest decrease in crime. The review also advised that cameras be narrowly targeted on vehicle crimes and property crime and not used alone. So a real committee should not assume a large effect. [krimdok.uni-tuebingen.de](https://krimdok.uni-tuebingen.de/Record/1665499265?print=1)[ojp](https://www.ojp.gov/ncjrs/virtual-library/abstracts/cctv-surveillance-crime-prevention-40-year-systematic-review-meta)

As for chill, one study found that traffic to Wikipedia articles on topics that raise privacy concerns for Wikipedia users decreased after news of US government online monitoring broke in 2013. That concerns online reading, not streets. `[Inference]` A similar mechanism could operate on a street, but this study does not measure how strongly. [citizenlab](https://citizenlab.ca/2016/04/jon-penney-publishes-paper-chilling-effects-online-surveillance/)

#### Misconception 1: "If you have nothing to hide, surveillance costs you nothing."

> [!question] Predict  
> Rosa says, "I have nothing to hide, so the cameras cost me nothing." Find one thing the cameras record about her that she might not want some people to have.

> [!check]- Answer & Why  
> Her closing routine: when she locks up, alone, and which way she walks, perhaps carrying the day's cash. None of it is wrongdoing. In the wrong hands it could put her in danger.

**Refute.** The slogan assumes that the only thing worth hiding is guilt. Daniel's counselling and Rosa's routine are both innocent, and exposure to the wrong recipient could still cost them.

**Repair.** Ask, "Who could receive this, and what could they then do?" instead of "Has this person done something wrong?"

#### Misconception 2: "Being on a public street, or clicking 'agree', settles consent."

> [!question] Predict  
> The committee says, "There are signs. Anyone who walks here has consented." Which of the three consent conditions does this meet for Daniel?

> [!check]- Answer & Why  
> At most part of one. He is **informed** that cameras exist, though not who watches or for how long. He is not **free** to refuse without cost, since refusing means a dark detour or no appointment. He agreed to nothing **specific**.

**Refute.** A sign gives notice. Notice is not permission. An "agree" button has the same weakness if the terms are unreadable, if refusing means losing something you need such as your school timetable, or if the wording permits almost any later use.

**Repair.** A click or a footstep is evidence to examine, not the end of the question. Failed consent does not by itself make a flow wrong: flow A may be justified by other reasons. But then the decision-maker must **state those reasons**, not pretend Daniel agreed.

#### Three more shortcuts that fail

| Shortcut | Why it fails here |
| --- | --- |
| "One of them just has the facts wrong." | Grant every fact, including fewer break-ins and Daniel's detour. They can still disagree about what matters more. That is a **value disagreement**. |
| "Just make a rule: record only public space." | The clinic doorway faces public space. The rule does not say who may watch, or what Daniel's loss is worth. |
| "The committee means well." | Good aims do not control what a stored clip does later. And if the committee hears only about break-ins, it has little **incentive** to look for skipped appointments. |

There is also a trap in who gets heard. Rosa can speak at a meeting. For Daniel to object, he may have to reveal the very thing he is protecting. He is an **absent stakeholder** even though he lives there, so someone must raise his position for him.

### Contrasting Cases

| Case | Who is helped | Who is constrained | Flow and consent | What it teaches |
| --- | --- | --- | --- | --- |
| **Hospital:** a camera on a medicine cupboard; staff are told; clips are viewed only when stock is missing | Patients who rely on that stock | Staff, somewhat | Narrow recipient and purpose. Consent is weak if the job depends on accepting it | A flow can be defensible on reasons other than consent |
| **School:** families must click "agree" to see timetables; the app sends pupils' late-night use to advertisers | Mainly the company | Pupils and families | Leaves the school setting; consent is neither free nor specific | A click can sit on top of a bad flow |
| **Workplace:** staff learn that managers read chat messages; questions about stress leave stop | Possibly the firm, if it stops leaks | Staff who need help | A personal concern now reaches a boss | Chill shows up as *silence* |
| **Non-example:** a sensor stores only the number of people passing each hour | Street planners | No identified person | No information about a particular person moves | Not every sensor raises the same privacy concern |

#### Your turn: a faded example

A landlord replaces keys with a phone app. Tenants must tap "agree" to get into their homes. The app records each entry. The manager starts remarking on one tenant's late nights and visitors, and she stops inviting friends over.

> [!question] Complete the missing steps
>
> 1. **Flow (given):** her entry times go from the door system to the manager, who uses them for personal comment.
> 2. **Does it fit the setting?** ____
> 3. **Consent:** informed? free? specific? ____
> 4. **Chilling effect:** which activity is held back, and why? ____
> 5. **One option besides keeping or scrapping the app:** ____

> [!check]- Answer & Why  
> 2. **No.** A door system exists to let residents in and keep the building secure. Commenting on a tenant's social life serves neither.  
> 3. Informed: unclear, since the case does not say she was told. Free: **no**, because refusing means no access to her home. Specific: **no** evidence that she agreed to this use.  
> 4. **Having friends over**, an acceptable part of running her own life, because she expects to be watched and judged.  
> 5. For example: offer an ordinary key; keep entry records only briefly; open them only after a reported security incident, and tell tenants when that happens. Each limits the flow or restores a real choice.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Explain how a camera can reduce someone's autonomy even if no one ever watches the footage.

> [!check]- Answer & Why  
> The person knows or believes a lasting record exists, cannot control who might see it, and so changes or drops an acceptable activity to avoid a feared viewer. The loss lies in the narrowed choice, which does not wait for anyone to watch.

> [!question] 2. Discrimination  
> For each, say whether it shows a chilling effect, an inappropriate flow, both, or neither.
>
> - (i) Pupils stop visiting the school counsellor after a visible camera is aimed at her door. The head teacher posts the clips in a parents' group.
> - (ii) A nurse's private health record is secretly read by a curious manager. The nurse never finds out.
> - (iii) A man stops jogging through a park because the path is flooded.

> [!check]- Answer & Why
>
> - (i) **Both.** Pupils hold back from seeking help, and clips move from school safety to parental gossip.
> - (ii) **Inappropriate flow only.** A health record has gone to someone with no care role in the case. She cannot be chilled by what she does not know.
> - (iii) **Neither.** His behaviour changed, but watching played no part.

> [!question] 3. Novel transfer  
> A hospital proposes video-and-sound monitors in two-bed rooms to catch falls. Mrs. Lim's daughter wants one, because her mother has fallen before. The other patient, Mrs. Cruz, has stopped phoning her son about money and family matters since a trial monitor appeared. The hospital reports its fall numbers to its board every month.
>
> Diagnose: the competing values, the hidden trade-off, the consent problem, the institutional incentive, and at least three options.

> [!check]- Answer & Why
>
> - **Competing values:** Mrs. Lim's safety and ability to move about with help nearby, against Mrs. Cruz's autonomy and private family talk.
> - **Hidden trade-off:** sound may add little to fall detection while capturing a great deal of private speech. That is a factual question the hospital should test, not assume.
> - **Consent:** the daughter's wish is not automatically her mother's consent, and neither covers Mrs. Cruz. A patient who needs the bed may not feel free to refuse.
> - **Incentive:** falls are counted and reported; unmade phone calls are not. The board may see the benefit far more clearly than the cost.
> - **Options:** do nothing new; use a bed-exit sensor with no video or sound; use video without sound or storage, watched only by ward nurses; move a high-risk patient near the nurses' station; offer rooms without monitors.
>
> A strong answer may favour different options. It must show what each protects, what it costs, and who bears that cost.

> [!question] 4. Spiral link  
> (a) In *One Ventilator, Two Patients*, one resource could not be shared. How is Alder Street different? (b) Using your case map, name the decision-maker and the stakeholder least likely to be heard.

> [!check]- Answer & Why  
> (a) The ventilator went to one patient or the other. The camera system can be **redesigned** in parts (angle, sound, viewers, storage time, permitted uses), so look for options that keep much of Rosa's gain while reducing Daniel's loss. Redesign may shrink the dilemma without removing it, and a moral remainder can stay.  
> (b) The association's committee decides. Daniel is least likely to be heard, because objecting may expose his counselling. A fair process needs a way to raise concerns privately or through someone else.

### Retention Anchors

**Primitives**

- **Autonomy:** running your own life by your own reasons. It can be on both sides of a case.
- **Appropriate flow:** the recipient, content and terms fit the setting the information came from.
- **Meaningful consent:** informed, free and specific.
- **Chilling effect:** acceptable activity held back because of real or believed watching.

**Causal edges**

- Lasting record → unknown viewers → anticipation → changed behaviour.
- Same watching → burglar held back (deterrence) *and* patient held back (chill).
- Counted benefits + uncounted absences → a decision-maker who can easily overlook the cost.

**Refuted**

- "Nothing to hide, nothing to lose": innocent information can harm in the wrong hands.
- "Public street or 'agree' settles it": notice and clicks are not automatically consent.
- "Facts, rules or good intentions will settle it": none of these alone weighs one resident's gain against another's loss.

**Next:** *The Flagging System: Who Pays for Its Errors?* asks what changes when a system not only records people but also singles some of them out, sometimes wrongly.
