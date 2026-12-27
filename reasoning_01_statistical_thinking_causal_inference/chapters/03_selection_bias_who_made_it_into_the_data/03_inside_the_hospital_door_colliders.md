## Inside the Hospital Door: Colliders

### Advance Organizer

This chapter asks one question of any study: **who made it into the data?**

Three quick refreshers:

- **The planes that came back:** data can mislead because the cases that matter most never arrive.
- **Arrow sketches:** an arrow from one thing to another says that wiggling the first would shift the second.
- **"Of those who…":** the group after those words is your denominator.

So far you have met filters that *hide cases*. This unit shows something stranger: a filter can **create a link** between two things that have nothing to do with each other. It takes a third arrow shape, alongside the fork and the chain.

> [!question] Entry Prediction  
> Picture a street where chest illness and back injury are unrelated. A back injury is equally common among people with and without chest illness.
>
> A clinic admits **anyone who has either problem**, and nobody else.
>
> Inside the clinic, compared with patients who have chest illness, are patients *without* chest illness **more**, **equally**, or **less** likely to have a back injury? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **More likely.** In fact, all of them have one. A patient without chest illness needed some way through the door, and under this rule the only other way is a back injury. The street did not change. The rule for getting in produced the difference.

---

### Intuition to Formalism

#### A broken study

> *"Hospital records show chest illness goes with far fewer back injuries. Could a cough protect your spine?"*

The records are invented for this unit, and every count in them can be correct. The trouble is *whose* records they are.

#### Worked example: the street, then the door

**Step 1. Count the whole street.** There are 1,000 people. Chest illness affects 200 of them (20%), and back injury affects 100 (10%). The two are independent, so the share with both is 20% × 10% = 2%, or 20 people.

| Whole street | Back injury | No back injury | Total | Share with back injury |
| --- | --- | --- | --- | --- |
| Chest illness | 20 | 180 | 200 | 20 of 200 = **10%** |
| No chest illness | 80 | 720 | 800 | 80 of 800 = **10%** |

*Why start here?* This is the wider world that the headline claims to describe. The two shares match, so there is no association.

**Step 2. Apply the door rule.** Admit anyone with either problem. The 720 people with neither stay outside.

| Inside the hospital | Back injury | No back injury | Total | Share with back injury |
| --- | --- | --- | --- | --- |
| Chest illness | 20 | 180 | 200 | 20 of 200 = **10%** |
| No chest illness | 80 | **0** | 80 | 80 of 80 = **100%** |

*Why does only one row change?* Everyone with chest illness already had a ticket in. Among people without it, only those with a back injury got one.

**Step 3. Compare.** Inside, the gap is 100% − 10% = 90 percentage points. On the street, it is 0.

**Step 4. Judge the headline.** The gap exists among patients. It was made by admission, so it gives no support to "chest illness protects your back."

<!-- tapestry-visual:start id=ch03.it03.v1 -->
![A street where half of scarf wearers and half of non-wearers have back braces, beside a room where half of scarf wearers but all non-wearers have braces.](Attachments/ch03_it03_v1.jpg)
*Removing people with neither trait leaves a room where lacking a scarf guarantees a brace.*
<!-- tapestry-visual:end id=ch03.it03.v1 -->

In the picture, compare the two groups in each scene. On the **whole street**, both are **half braced**. **Behind the door**, the group with no **orange scarf** is **all** wearing a **blue brace**. The cartoon uses an evenly mixed crowd so you can count it easily; its numbers differ from the tables.

#### The shape behind it

```mermaid
flowchart TD
  A["Chest illness"] --> K["Admitted to hospital"]
  B["Back injury"] --> K
```

There is **no arrow** between chest illness and back injury. Two arrows meet at admission.

- A **collider** is a variable that two causes both point into (two causes, one effect). Here it is admission.
- **Selecting on a shared effect** means keeping cases according to their value on a collider. Here, only "admitted" people are studied.
- **Berkson's paradox** is a link made by that filter. Joseph Berkson raised the problem in 1946 for studies built on hospital records.

**The invariant rule:** when two things each help a case get in, looking only at those who got in can link them, even if they are unrelated outside.

---

### First-Principles Mechanism & Misconceptions

#### Why the link appears

Everyone inside needs a reason to be there. If you learn that a patient lacks one reason, the other reason has to carry more of the explanation.

The door did not give anyone a back injury. It changed **which people sit side by side** in your comparison.

The trade-off needs no arrow, no shared cause, and no reverse causation. It is a fourth way to get an association: the data were filtered.

#### Misconception 1: "A link inside the group reflects a link in the world"

> [!question] Predict  
> A researcher collects 1,000 times as many people: a street of 1,000,000, with the same mix and the same door. What happens to the 90-point gap inside?

> [!check]- Answer & Why  
> **Refute:** it stays at 90 points. Every count is multiplied by 1,000, so inside you compare 20,000 of 200,000 (10%) with 80,000 of 80,000 (100%).
>
> **Repair:** a larger sample gathered through the same door repeats the same distortion. Size does not remove bias. To learn about the street, you need data that did not require passing this door.

This is also why **correlation alone does not show causation**. Here is a real association in the data with no causal arrow between the two traits.

#### Misconception 2: "Holding more things fixed can only remove bias"

Real hospital doors are not strict. Suppose each kind of person has some chance of admission, including people who come in for other reasons.

| Kind of person | On the street | Chance of admission | Admitted | Not admitted |
| --- | --- | --- | --- | --- |
| Both problems | 20 | 3 in 4 | 15 | 5 |
| Chest illness only | 180 | 1 in 2 | 90 | 90 |
| Back injury only | 80 | 1 in 2 | 40 | 40 |
| Neither | 720 | 1 in 20 | 36 | 684 |

> [!question] Predict  
> A careful analyst holds admission fixed: compare within admitted people, compare within non-admitted people, then combine the two using a common case mix. Will this recover the true answer of 10% versus 10%?

> [!check]- Answer & Why  
> **Refute:** no. Here is the work.
>
| Stratum | Back injury share, chest illness | Back injury share, no chest illness |
| --- | --- | --- |
| Admitted (181 people) | 15 of 105 ≈ 14% | 40 of 76 ≈ 53% |
| Not admitted (819 people) | 5 of 95 ≈ 5% | 40 of 724 ≈ 6% |
>
> Weight each stratum by its share of the street (181 and 819 out of 1,000). The adjusted rates come to about **7%** for chest illness and **14%** without it.
>
> **Repair:** the unadjusted street comparison was already right. Adjusting for a collider *manufactured* a gap. Whether to hold something fixed depends on where it sits in the diagram.

#### Boundary conditions

- **The door rule matters.** "Either one is enough" produces a trade-off. A bar on a combined total usually does too.
- **Other rules can do other things.** If you need *both* to get in, everyone inside has both, leaving nothing to compare. Stranger rules can bend a link the other way.
- **A real link can be bent.** If two traits truly are linked, a collider filter can inflate, mask, or flip what you see.
- **Finding a collider does not prove "no link outside."** It means the inside comparison cannot settle the question by itself.

#### Where strong designs can still break

| Design | What it can protect | How a collider gets back in |
| --- | --- | --- |
| Randomized experiment (chance decides who gets the treatment) | The comparison of groups *as assigned* | You keep only cases based on something the treatment helped cause |
| Natural experiment (an outside event, such as a lottery, hands out the treatment) | Similar protection, if the event really ignores people's traits | The same later filtering |
| Regression (software that compares cases while holding chosen variables fixed) | Removes bias from well-chosen, measured confounders | A collider is put on the list of variables held fixed |

For example, a coin gives tutoring to half of 400 students. Each half has 100 well-prepared and 100 poorly prepared students. Suppose a student passes if **either** tutored **or** well prepared.

Among passers, 100 of 200 tutored students are well prepared (50%), compared with 100 of 100 untutored students (100%). The coin made the groups match. Looking only at passers unmatched them.

---

### Contrasting Cases

#### Worked diagnosis versus your turn

**Faded example.** A town has 500 restaurants: 100 have a great view and 150 have great food, independently. A guide lists a restaurant if it has either.

| Whole town | Great food | Not great food | Total |
| --- | --- | --- | --- |
| Great view | 30 | 70 | 100 |
| No great view | 120 | 280 | 400 |

> [!question] Fill the gaps
>
> 1. Which cell does the guide remove?
> 2. Among listed restaurants **with** a great view, what share has great food?
> 3. Among listed restaurants **without** one, what share has great food?
> 4. Should a diner conclude that views ruin cooking?

> [!check]- Answer & Why
>
> 1. The 280 with neither, because they have no way onto the list.
> 2. 30 of 100 = **30%**. This row is unchanged, since a view already got them all listed.
> 3. 120 of 120 = **100%**. Without a view, great food was the only way in.
> 4. **No.** In the whole town, great food occurs in 30 of 100 (30%) and 120 of 400 (30%). The listing rule made the 70-point gap.

#### Side by side: is it a collider filter?

| Case | Arrows into "getting in" | What to expect |
| --- | --- | --- |
| A talent agency signs people for striking looks **or** a great voice | Looks → signed ← voice | Among signed people, looks and voice can appear to trade off |
| A college admits on test score **plus** interview score | Test → admitted ← interview | Among admitted students, the two scores can appear to trade off |
| **Non-example:** admission chance depends on chest illness only (1 in 2 with it, 1 in 20 without) | Chest illness → admitted | No link is created with an unrelated back injury |

Check the non-example by counting. Admitted people with chest illness number 100, of whom 10 have back injuries. Admitted people without it number 40, of whom 4 do. Both shares are **10%**. A filter is not automatically a collider filter.

#### Three shapes, three moves

This is the arrow sketch from Chapter 1 doing the job you saw in "Split or Pool?": the arrows decide.

| Shape | Sketch | What holding the middle variable fixed does |
| --- | --- | --- |
| Fork (confounder) | A ← C → B | Removes the spurious link that C produces |
| Chain (mediator) | A → M → B | Blocks the effect that travels through M |
| Collider | A → K ← B | Can **create** a link between A and B |

**A test for any study headline:**

1. Who got into the data?
2. What could help a case get in?
3. Do *both* things in the headline, or something tied to each, feed into that?
4. If yes, ask what the comparison looks like among people who did not have to pass the filter.

---

### Exit Check (Unassisted Production)

Answer from memory before opening anything.

> [!question] 1. Mechanism recall  
> Without using the word "collider," explain why a door that admits "either one" makes two unrelated traits appear to trade off.

> [!check]- Answer & Why  
> The door removes people who have neither trait. Everyone left who lacks one trait must have the other. People who have one trait got in whether or not they had the second. The two groups were filtered differently, so their shares no longer match.

> [!question] 2. Discrimination  
> For each, name the shape and say whether to hold the middle variable fixed to learn the total effect of the first thing on the second.
>
> - (a) Hot weather raises both ice cream sales and swimming accidents. You study ice cream and accidents.
> - (b) Exercise lowers blood pressure, which lowers stroke risk. You study exercise and strokes.
> - (c) Speed and strength each help an athlete make a team. You study speed and strength.

> [!check]- Answer & Why
>
> - (a) **Fork.** Hold weather fixed, because it is a common cause.
> - (b) **Chain.** Do not hold blood pressure fixed, because that blocks part of the effect you want.
> - (c) **Collider.** Do not hold team membership fixed or study only team members, because either can create a link.

> [!question] 3. Novel transfer  
> A firm hires applicants who do well on a test **or** in an interview. Among hires, high test scorers have weaker interviews. A manager says: "Test practice damages social skill." Judge the claim and name the data you would ask for.

> [!check]- Answer & Why  
> The claim does **not** hold on this evidence. Test score and interview score both feed into hiring, so the hiring rule can create the trade-off by itself.
>
> Ask for both scores from **all applicants**, including those rejected. If the trade-off vanishes, the filter made it. If it remains, the hiring filter is not the whole story, but you still need to rule out confounding and reverse causation before saying practice *causes* weak interviews.

> [!question] 4. Spiral link: split or pool?  
> In a study of two unrelated illnesses, a colleague says: "Let's split by whether people were hospitalized, just to be safe." Sketch the arrows and reply.

> [!check]- Answer & Why  
> Illness A → hospitalized ← Illness B.
>
> **Do not split.** Hospitalization is a shared effect, so comparing within its strata can create a link. Unlike splitting on a confounder, this adds bias. Use the comparison across everyone, assuming the sketch is right and no other filter or common cause is at work.

---

### Retention Anchors

**Primitives**

- **Collider:** two causes, one effect.
- **Selecting on a shared effect:** keeping cases according to what happened at the collider.
- **Berkson's paradox:** a link made by the filter.

**Causal edges**

- Trait A → getting in ← Trait B.
- Either-one door → people with neither vanish → the traits appear to trade off inside.

**Refuted**

- ✗ "A link among those let in is a link in the world." The door may have made it.
- ✗ "A bigger sample will fix it." The same door gives the same bias.
- ✗ "Adjusting can only help." Adjusting for a collider can create bias.

**One line to carry:** before explaining why two things trade off, ask whether either one could have got a case through the door.
