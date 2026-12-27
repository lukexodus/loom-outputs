## What Everyone Knows Drowns What One Knows

### Advance Organizer

**Where this fits.** This unit opens the chapter on groups, crowds and viral spread. In Chapter 5 you asked why people *agree* with each other. Now you ask why a group can talk honestly, feel thorough and still choose badly.

**Two quick refreshers:**

- **Natural frequencies (ch00.it03):** "40 out of 100 meetings" is easier to reason with than "a probability of 0.4".
- **Why people agree (ch05.it01):** people follow others because others may know something (informational influence) or to avoid standing out (normative influence).

**The problem this solves.** Committees, families, flatmates and project teams meet so that they can combine what different people know. You will learn to predict when that combining fails.

> [!question] Entry Prediction  
> A food cooperative is hiring a shop manager. Three members, Ana, Ben and Carla, each get an information sheet about two candidates, Dana and Eli. Treat every listed strength as equally important.
>
> Each sheet shows **3 strengths for Dana** and **2 for Eli**. One of Eli's two strengths is different on each sheet, but the members don't know that. They discuss honestly, with no time pressure and no boss.
>
> What does the group tend to do?  
> **(a)** Pick Eli, because talking brings out everything.  
> **(b)** Pick Dana.  
> **(c)** Split evenly between them over many such meetings.
>
> Choose one and write a one-line reason before opening the answer.

> [!check]- Answer & Why  
> **(b)**. Put all the sheets together and Eli has 4 strengths to Dana's 3. But each person starts out seeing Dana ahead, 3 to 2, and the talk tends to circle the facts everyone already has.
>
> "Tends to" matters. Some groups will still pick Eli. If you chose (a), you predicted what a meeting is *supposed* to do. The rest of this unit explains why it often doesn't.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete case, fact by fact

| Strength | For | Ana | Ben | Carla | Who holds it |
| --- | --- | --- | --- | --- | --- |
| Has run a shop | Dana | ✓ | ✓ | ✓ | all three |
| Knows local suppliers | Dana | ✓ | ✓ | ✓ | all three |
| Can start Monday | Dana | ✓ | ✓ | ✓ | all three |
| Good with staff | Eli | ✓ | ✓ | ✓ | all three |
| Cut food waste | Eli | ✓ |  |  | Ana only |
| Fixed a chaotic weekend schedule | Eli |  | ✓ |  | Ben only |
| Rescued a losing budget | Eli |  |  | ✓ | Carla only |

Now name the parts:

- **Shared information:** facts every member already holds before the talk (the top four rows).
- **Unique information:** facts only one member holds (the bottom three rows).
- **Hidden profile:** a split of facts where the best option shows only when unique information is combined, while what each member holds alone points to a worse option.

("Profile" means the overall picture of an option. Here Eli's full picture is hidden, although every piece of it is in the room.)

In the picture below, the pile of **shared cards** grows in the middle because all three people can put down the same ones. Each **unique card** lies face down at its owner's seat. Face down means *not yet said aloud*. The owner can read it, but nobody else can.

<!-- tapestry-visual:start id=ch07.it01.v1 -->
![Three people around a table. Many duplicate face-up cards are piled in the center, and one face-down card sits in front of each person.](Attachments/ch07_it01_v1.jpg)
*Shared facts pile up in the middle; each unique fact waits at one seat until its owner says it.*
<!-- tapestry-visual:end id=ch07.it01.v1 -->

#### Step 2: Worked example, three counts

**Count 1: what does each person see?**  
Ana sees Dana 3, Eli 2. So do Ben and Carla.  
*Why count this:* it gives each person's starting preference. All three walk in favoring Dana.

**Count 2: what would the group see if everything were pooled?**  
Dana 3, Eli 4.  
*Why count this:* it shows which choice the group *could* reach. The winner has flipped, so this is a hidden profile.

**Count 3: what is likely to actually get said?**  
Suppose, just for illustration, that each person who holds a fact has a 40-in-100 chance of bringing it up, independently of the others. Follow one **shared** fact through 100 meetings:

| Who might say it | Meetings where it is still unsaid | New meetings where it gets said |
| --- | --- | --- |
| Ana | 100 | 40 |
| Ben | 60 | 24 |
| Carla | 36 | about 14 |
| **Total** |  | **about 78** |

A **unique** fact has only one possible speaker, so it gets said in just **40** of 100 meetings.

*Why this matters:* now add up the average number of strengths that reach the table per meeting.

- Dana: $3 \times 0.78 \approx 2.3$
- Eli: $0.78 + (3 \times 0.40) \approx 2.0$

Eli has more strengths, yet on average **Dana has more strengths spoken aloud**. Nobody lied, bullied or ignored anyone. Who held what was enough to tilt the talk.

#### Step 3: Faded example (you finish it)

> [!question] Your turn: choosing a venue  
> Three organizers compare two venues. This time the facts are **drawbacks**, so fewer is better.
>
> - All three know two drawbacks of the Town Hall: no parking, dull room.
> - Each knows **one different** drawback of the Riverside room: it floods, music must stop early, or there is no step-free entrance.
>
> Done for you, **Count 1:** each person sees Riverside 1 drawback, Town Hall 2, so each prefers Riverside.
>
> Now do **Count 2** (pooled) and **Count 3** (average drawbacks spoken, using 78 in 100 for shared and 40 in 100 for unique). Is this a hidden profile?

> [!check]- Answer & Why  
> **Count 2:** Riverside 3, Town Hall 2. The Town Hall is the better choice.
>
> **Count 3:** Riverside $3 \times 0.40 = 1.2$. Town Hall $2 \times 0.78 \approx 1.6$.
>
> It is a hidden profile, because the pooled winner differs from each person's winner. In the average meeting the Town Hall *sounds* worse, although Riverside has more drawbacks. Scattering bad news one piece per person hides it just as well as scattering good news.

#### Step 4: The general rule

1. A member's view is built from the **shared facts plus their own unique facts**.
2. The pooled view is the **shared facts plus everyone's unique facts**.
3. If those two views pick different winners, there is a **hidden profile**.
4. In a hidden profile, expect the group to **lean toward the option its members already see as best**, which is the weaker one.

For the curious, the table in Count 3 has a shortcut. If each holder mentions a fact with chance $p$, and $h$ people hold it:

$$
\text{chance it gets said} = 1 - (1-p)^{h}
$$

More holders means fewer ways for the fact to stay unsaid.

---

### First-Principles Mechanism & Misconceptions

#### Why it happens: two leaks

A unique fact must get through two gates: it has to be **said**, and then it has to **count**.

```mermaid
flowchart TD
    A[Facts split: many shared, decisive ones unique] --> B[Shared facts have more possible speakers]
    A --> C[Each member starts by favoring the weaker option]
    B --> D[Leak 1: unique facts often go unsaid]
    C --> E[Members hear agreement early]
    E --> F[Talk may close before unique facts appear]
    C --> G[Leak 2: a spoken unique fact is treated as minor]
    D --> H[Weaker option tends to win]
    F --> H
    G --> H
```

- **More speakers.** This is the arithmetic above. It needs no psychological flaw at all.
- **Early agreement.** "I'm leaning Dana." "Me too." Each person can reasonably take the others' view as evidence (informational influence) or not want to be the awkward one (normative influence).
- **Confirmation bias.** Once someone leans Dana, Carla's budget story is easy to file as "nice, but not decisive".
- **Checkability.** A shared fact gets an instant "yes, I saw that too". A unique one has no second witness. [Inference] Hearing a familiar fact repeated may also make it feel weightier through processing fluency.

#### Misconception 1: "Discussion automatically pools what everyone knows"

**Predict.** A manager says, "We talked for an hour with everyone present, so all the relevant facts must have come out." Do you accept this?

**Refute.** Presence is not pooling. A research review of 65 studies covering 3,189 groups found that groups brought up far more of the information members had in common than of the information only one held. It also found that groups facing a hidden profile were about one eighth as likely to reach the right answer as groups whose members had all the information. [journals.sagepub.com](https://journals.sagepub.com/doi/10.1177/1088868311417243)

**Repair.** A discussion *samples* what members know, and the sample favors what many hold. Pooling has to be arranged:

1. Collect facts **before** anyone states a preference.
2. Ask each person, "What do you have that others might not?"
3. Write every fact in one visible list, then compare the options.

These steps target the leaks. They don't guarantee a right answer.

#### Misconception 2: "Now that we know about this, we're safe"

Announcing "let's not just repeat what we all know" tells nobody *which* of their facts is unique. It also leaves every starting preference in place. [Inference] A warning alone is therefore a weak fix compared with changing the procedure.

#### Misconception 3: "Offer a bonus for the right answer and they'll pool"

A reward can raise effort, but effort helps only if it goes into the right action. [Inference] Members who don't suspect that anything is missing may simply argue harder for Dana. Stakes are not a substitute for getting the facts onto the table, and they should not be assumed to help without a comparison.

#### Boundary conditions

The original experiments, by Stasser and Titus in 1985, had student groups choose among made-up candidates, with the researchers controlling who held which fact. That design shows cause clearly, but real meetings differ. The review found that results varied with group size, the amount of information, the proportion of it that was unique, how provably correct the answer was, and how strongly the profile was hidden. [journals.sagepub.com](https://journals.sagepub.com/doi/10.1177/1088868311417243)

Expect less trouble when:

- the facts that decide the matter are already shared;
- one unique fact settles it beyond argument (for example, "Dana lacks a legally required license") **and it gets said**;
- the group knows who holds which kind of knowledge, such as "only Carla has seen the accounts", so someone asks her.

Do not assume that every bad meeting was a hidden profile. You need evidence about **who knew what before the talk**.

---

### Contrasting Cases

**Case A: a pricing trap.** Three flatmates choose an internet provider. All saw Provider X advertised at $500 a month and Provider Y at $600, all fees included. Each noticed **one different** extra fee for X: $40 for the router, $50 for service, $40 for the line.

| What is seen | X | Y | Looks cheaper |
| --- | --- | --- | --- |
| Flatmate 1 | $540 | $600 | X |
| Flatmate 2 | $550 | $600 | X |
| Flatmate 3 | $540 | $600 | X |
| All fees pooled | $630 | $600 | **Y** |

This is a hidden profile built on partitioned pricing (the price split into separate pieces).

**Compare it with two non-examples:**

| Case | Who holds what | Do individual and pooled winners differ? | Verdict |
| --- | --- | --- | --- |
| **A** (above) | One different fee each | Yes: X, then Y | Hidden profile |
| **B** | All see X at $500. Each knows a different extra fee for Y, the dearer option | No: X both times | Unique information, but **no** hidden profile |
| **C** | All three read the same full $630 bill for X and still choose it | No unique information at all | **Not** a hidden profile; check price salience or anchoring on $500 |

The lesson from B: scattered facts are harmless to the *choice* when pooling would not change the winner. The lesson from C: if everyone had everything, look for a different mechanism.

---

### Exit Check (Unassisted Production)

Answer from memory before opening anything.

> [!question] 1. Mechanism recall  
> Everyone in a meeting is honest and wants the best result. Give two separate reasons why a unique fact may still fail to change the decision.

> [!check]- Answer & Why  
> Any two of these:
>
> - **It may not be said**, because it has only one possible speaker.
> - **The talk may end early**, because members already agree from their partial views.
> - **It may be said but discounted**, through confirmation bias or because no one else can back it up.
>
> A full answer separates "never reached the table" from "reached the table but didn't count". They call for different repairs.

> [!question] 2. Discrimination  
> Which is a hidden profile?  
> **(i)** Five tenants all have the same inspection report and choose the flat with the most vivid photos.  
> **(ii)** Three buyers each know a different fault in the car they all currently prefer. Together, the faults make the other car the better buy.  
> **(iii)** Three buyers each know a different extra strength of the car they all currently prefer.

> [!check]- Answer & Why  
> **Only (ii).** Pooling reverses the winner.
>
> In (i) there is no unique information, so vividness is a candidate mechanism. In (iii) there is unique information, but pooling only strengthens the existing choice.

> [!question] 3. Novel transfer  
> Four hiking club members choose between a North and a South trail. All four know three strengths of North (views, short drive, café) and one of South (shade). Each also knows one different strength of South: a water refill point, a halfway exit, phone signal, fewer slippery sections. All strengths count equally.
>
> (a) Predict the choice and show your counts.  
> (b) Propose one change to the meeting.  
> (c) How would you test whether the change works?

> [!check]- Answer & Why  
> **(a)** Each member sees North 3, South 2. Pooled, it is North 3, South 5. This is a hidden profile, so expect a lean toward **North**.
>
> As a check with the 40-in-100 assumption: a fact held by four people gets said about 87 times in 100. North averages about $3 \times 0.87 = 2.6$ spoken strengths, and South about $0.87 + 4 \times 0.40 = 2.5$.
>
> **(b)** Have everyone list all their facts before anyone names a favorite, then combine the lists.
>
> **(c)** Randomly assign many groups to the usual discussion or the list-first procedure, give them the same facts, and compare the proportion choosing South. Random assignment helps rule out that one set of groups simply cared more or started out better informed.
>
> A rival explanation in the real club is that members value views more than the other strengths. That breaks the "all count equally" assumption, so you would need to check their priorities.

> [!question] 4. Spiral link to Chapter 5  
> Someone suggests: "Have Ana, Ben and Carla vote secretly before talking. That removes pressure, so they'll choose Eli." What is wrong with this?

> [!check]- Answer & Why  
> A private response can reveal **public compliance**, where someone says "Dana" aloud while privately preferring Eli. Here there is no such gap to reveal: from their own sheets, all three **privately and sincerely** prefer Dana.
>
> Secrecy can reduce normative influence, but it adds no facts. A hidden profile can occur with **no social pressure at all**. Unanimity here shows that the members' partial views match, not that the choice is right.

---

### Retention Anchors

**Primitives**

- **Shared information:** held by all before the talk.
- **Unique information:** held by one member only.
- **Hidden profile:** each member's facts favor a weaker option, while all the facts together favor a better one.

**Causal edges**

- More holders → more chances to be said → shared facts dominate the talk.
- Partial views → early agreement → less search for what is missing.
- Early preference → confirmation bias → unique facts discounted.

**Diagnostic in three counts:** What did each person see? What would pooling show? What was likely to be said?

**Refuted**

- ✗ Discussion automatically pools knowledge.
- ✗ Knowing the trap's name protects you from it.
- ✗ Higher stakes reliably bring hidden facts out.
- ✗ Every bad group decision, lab-like or not, is a hidden profile.
