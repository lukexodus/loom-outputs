## The Hospital That Hit Every Target

### Advance Organizer

**Where this fits.** Earlier units mostly asked what *a decision-maker* should do. This chapter asks how an institution full of decent people can still produce harm.

**The problem it solves.** You see a scorecard where everything is green. You need to work out what might be going wrong behind it, before anyone confesses or any scandal breaks.

**Two refreshers:**

- **How Organizations Steer People:** organizations shape behavior through roles, rules, incentives (rewards and penalties) and accountability (who has to answer for what).
- **The Dial Is a Moral Choice:** where you set a cut-off line decides who bears the errors, so choosing the line is a moral act.

**Three words for the story.** An *emergency department* is the part of a hospital that takes urgent cases. *Booking in* is formally registering a patient there. A *dashboard* is a screen of performance numbers coloured green (met) or red (missed).

> [!question] Entry Prediction  
> A hospital is told that 95 of every 100 emergency patients must leave the department (sent home or moved to a ward) within 4 hours **of being booked in**. Missing this brings public criticism and pressure on managers. The staff are caring and honest. Tonight the department is full.
>
> Write down two things you expect staff to do.

> [!check]- Answer & Why  
> Likely moves include:
>
> - delaying the booking of new arrivals, so their 4-hour clock starts later
> - treating patients who are close to 4 hours ahead of others
> - moving patients out at 3 hours 55 minutes to wherever counts as "left the department"
>
> **Why:** each move helps the number and can be done tonight. Adding beds or nurses usually cannot. If you predicted "they will just work harder," keep that guess in mind. They probably will, and it may still not be enough.

---

### Intuition to Formalism

#### Concrete: one night, one patient

This hospital is an invented teaching case. Dana is the nurse in charge. Mr. Reyes arrives by ambulance at 10:00 pm.

1. **10:00 pm.** Every space is full. Dana asks the ambulance crew to keep him in the vehicle. *Why it is tempting:* he has a paramedic beside him, which may be safer than an unwatched corridor.
2. **11:30 pm.** A space opens and Dana books him in. *Why it matters:* only now does the clock start.
3. **3:00 am.** He moves to a ward. The record shows **3 hours 30 minutes**, so he counts as a success. He actually waited **5 hours**.

Now picture the whole night. The dashboard says **Waiting target: met**. At the **Hospital door**, the view is different. For patients held outside there is **Clock not started**, yet each is a **Patient still waiting**. There is also a cost the story has not mentioned: **Ambulance cannot leave**. Someone across town who has just called for help may now wait longer. That person is an absent stakeholder who appears nowhere on this hospital's waiting screen.

<!-- tapestry-visual:start id=ch07.it01.v1 -->
![Left panel: a dashboard with all waiting-time indicators green. Right panel: ambulances queued outside the same hospital's emergency entrance, a patient on a stretcher still inside one, and an entrance clock that has not started.](Attachments/ch07_it01_v1.jpg)
*One hospital, two pictures: the measure records time after booking, while some patients wait before it.*
<!-- tapestry-visual:end id=ch07.it01.v1 -->

#### Representational: two ways of counting the same night

Suppose 100 patients attend.

| Where the clock starts | Finished within 4 hours | Against a goal of 95 in 100 |
| --- | --- | --- |
| At booking (what the dashboard counts) | 96 of 100 | Green |
| At arrival at the door (what patients live through) | 82 of 100 | Red |

The difference is $96 - 82 = 14$ patients. They succeeded on paper and waited more than 4 hours in life. No time stamp was falsified.

The number also pulls on *who is seen next*. Say one doctor is free:

| Patient | Time on the clock | What the target rewards |
| --- | --- | --- |
| Sprained ankle | 3 h 50 min | See now, because success can still be saved |
| Chest pain | 40 min | Can wait, because there is plenty of time left |
| Frail, confused man | 4 h 20 min | No hurry, because he is already counted as a failure |

Medical urgency says something very different. A good doctor may well resist this pull, but it is a pull *against* good judgement.

#### Abstract: name the pattern

- A **misaligned incentive** is a reward or penalty that favours behavior which does not serve the purpose it was meant to serve, or even damages it.
- **Metric gaming** is changing behavior so that a measure (a "metric") improves without a matching improvement in its purpose. It can be entirely within the rules.
- **Goodhart's law** says that when a measure becomes a target, it tends to stop being a good measure. It is named after the economist Charles Goodhart, who made the point about money policy in 1975. This popular wording comes from the anthropologist Marilyn Strathern. It is a strong tendency, not a law of physics.

The three fit together like this: the **incentive** is the setup, **gaming** is the behavior, and **Goodhart's law** is the result for the information. You already know *proxy measure*, a number that stands in for something harder to measure. Goodhart's law explains how a proxy that once tracked the truth can stop tracking it once people are pushed to move it.

```mermaid
flowchart TD
    P["Purpose: timely, safe care"] -->|"stood in for by"| M["Measure: minutes from booking to leaving"]
    M -->|"penalty attached"| T["Target: 95 in 100 within 4 hours"]
    T --> S["Staff under pressure look for ways to stay green"]
    S --> R["Real route: more beds and staff (slow, costly)"]
    S --> G["Gap route: book patients in later (quick, cheap)"]
    R --> B["Number improves and care improves"]
    G --> N["Number improves and care does not"]
    N --> H["Green screen hides the shortage"]
    H -->|"less pressure to fix it"| S
```

**The invariant (the part that stays true across cases):** when consequences ride on a stand-in measure, effort flows toward the easiest ways of moving the measure, including ways that never touch the purpose.

---

### First-Principles Mechanism & Misconceptions

#### Worked example: predicting the behavior

| Step | Question to ask | Hospital answer | Why this step matters |
| --- | --- | --- | --- |
| 1 | What is the purpose? | Sick people get safe, timely care | Without it you cannot tell success from imitation |
| 2 | What exactly is counted? | Time from booking to leaving | The exact wording creates the openings |
| 3 | What does the count miss? | Time before booking, order of urgency, quality of care | These gaps are where gaming can happen |
| 4 | Who feels pressure, and how much? | Managers, then nurses like Dana | No pressure means little reason to game |
| 5 | What is the easiest way to move the number, and who pays? | Delay booking; paid by held patients and people awaiting ambulances | This is your prediction, with its moral cost |

**Faded example.** A school is publicly ranked by the share of pupils who reach the pass mark on one reading test. Steps 1 and 2 are done: the purpose is that children read well, and the count is the share at or above the pass mark.

> [!question] Complete steps 3, 4 and 5  
> What does the count miss? Who feels pressure? What is the easiest way to move the number, and who pays?

> [!check]- Answer & Why
>
> - **Step 3:** it misses progress below the pass mark, progress above it, enjoyment of reading, and every skill the test does not sample.
> - **Step 4:** head teachers, then class teachers, because rankings affect reputation and possibly enrolment and jobs.
> - **Step 5:** give extra time to pupils *just below* the pass mark and drill the test format. Pupils far below and well above pay.
>
> **Why:** moving a near-miss pupil across the line changes the number. A large gain by a pupil who stays below the line changes nothing. The pass mark is a dial, and where it sits decides whose learning "counts."

#### When the prediction is weaker

Gaming becomes more likely when **all three** hold: something important rides on the number, the number has a gap, and using the gap is easier than doing the real thing.

Targets are therefore not automatically bad. Researchers Gwyn Bevan and Christopher Hood (2006), studying targets in England's National Health Service, reported real improvements *and* gaming, including ambulances waiting outside emergency departments. A green number is neither proof of success nor proof of cheating. It is a factual claim that needs checking against the purpose.

#### Misconception 1: "Good intentions protect an institution"

> [!question] Predict  
> Replace every member of staff with deeply devoted people. Does the holding in ambulances stop?

> [!check]- Answer & Why  
> **Not necessarily.**
>
> - **Refute:** devotion does not create a bed. Dana may hold Mr. Reyes *because* she cares: she fears a missed target will bring blame on her team and disruption that hurts later patients.
> - **Repair:** intentions affect what people *want*. The measure, the pressure and the shortage affect which actions look available. Judge the setup as well as the hearts inside it.

Good intentions can even feed motivated reasoning (reaching the conclusion you need to be true). "He is safer in the ambulance" is easy to believe at 10 pm, partly because it is sometimes correct.

#### Misconception 2: "Only dishonest people game a measure"

> [!question] Predict  
> If every time stamp is accurate and no rule is broken, can there still be gaming?

> [!check]- Answer & Why  
> **Yes.**
>
> - **Refute:** in the story, Dana wrote down the true booking time. The 3 h 30 min figure follows the rule exactly.
> - **Repair:** gaming is identified by a gap between *what moved* (the number) and *what was meant to move* (the care). Falsifying records is one extreme form, but honest people can game without noticing they are doing it.

"No villain" does not mean "no one answers for it." Those who designed the penalty and those who choose to hold patients can both be asked for reasons.

#### Misconception 3: "Just write a tighter rule"

Start the clock at arrival. That closes a real gap and is probably an improvement. But the pressure and the shortage remain, so look for the next opening, such as moving patients at 3 h 55 min into a side room relabelled as a ward. No clock rule settles the underlying trade-off: how much should a quick exit count against a thorough assessment?

#### This is not only a disagreement about facts

Two managers agree on every time stamp. One says holding was acceptable because it kept the hospital out of trouble, which protects future patients. The other says Mr. Reyes was left waiting to serve a number. Apply the stipulation test: even with all facts agreed, they still disagree, so a value disagreement remains.

| Lens | What it notices here |
| --- | --- |
| Consequentialism | Total harm, including the delayed ambulance call |
| Deontology | Whether Mr. Reyes is being used merely as a means to a green score |
| Care ethics | The dependent person in front of Dana, and who is attending to him |
| Virtue ethics | What practical wisdom asks of an honest nurse under pressure |

Dana also faces loyalty to people (her team wants green) against loyalty to purpose (the dashboard is hiding a shortage). Raising it openly may carry retaliation risk. Even a defensible choice can leave a moral remainder.

---

### Contrasting Cases

|  | Case A: call centre | Case B: child-protection team | Non-example 1 | Non-example 2 |
| --- | --- | --- | --- | --- |
| Situation | Staff are penalised for long average call length | Workers are judged on assessments closed within 30 days | A hospital adds beds and nurses, and waits fall | A flu surge makes waits long, and the screen shows red |
| What happens | Hard calls are cut short or passed on | Complex cases are closed with thin assessments | The number improves | The number worsens |
| Purpose | Callers' problems go unsolved | Some children may stay at risk | Patients are seen sooner | Patients suffer |
| Metric gaming? | **Yes** | **Yes** | **No:** number and purpose moved together | **No:** the number reports the problem truthfully |

One test separates these: **did the number move by a route that bypassed the purpose?** Non-example 2 shows that harm alone is not gaming.

The same test helps with Mr. Reyes. Use controlled case variation: keep his condition and the crowding the same, but change *only* whether ambulance time counts. If Dana would now bring him in, the clock was driving the decision. If she would still hold him for safety, she has a clinical reason that does not depend on the score.

---

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> In your own words, why can a measure that used to be informative stop being informative once it becomes a target?

> [!check]- Answer & Why  
> The measure is only a stand-in for the purpose. Once consequences depend on it, people have reason to move the stand-in directly, including through gaps that leave the purpose unchanged or worse. The old link between number and reality weakens. **Why it matters:** the institution can lose sight of the problem exactly when its screen looks best.

> [!question] 2. Discrimination  
> Which is metric gaming?  
> (a) A warehouse rewards items packed per hour, and packers skip the protective wrapping that no rule requires.  
> (b) A warehouse buys a faster conveyor, and items per hour rise with the same care.  
> (c) A power cut halves items per hour, and the report says so.

> [!check]- Answer & Why  
> **Only (a).** The number rises while the purpose (goods arriving intact) suffers, and no rule is broken. In (b) real performance improved. In (c) performance fell and the measure reported it honestly.

> [!question] 3. Novel transfer  
> A health authority publishes each surgeon's share of patients who die within 30 days of an operation. The aim is safer surgery. Predict two behaviors from sincere surgeons, name who pays, and state the value trade-off.

> [!check]- Answer & Why  
> **Predictions:**
>
> - Surgeons may turn down very high-risk patients, even ones who stand to gain a great deal from surgery.
> - Teams may favour keeping a dying patient on life support past day 30, when this is not what the patient would want.
>
> **Who pays:** the sickest patients who are refused, and patients and families whose end-of-life choices are bent around a date.
>
> **Trade-off:** the public's ability to hold surgeons accountable against high-risk patients' access to care. Priority to the worst off highlights those refused. A consequentialist asks whether publication saves more lives overall once refusals are counted. Respect for autonomy challenges prolonging treatment against a patient's wishes.
>
> **Why:** both behaviors improve the published figure without making any operation safer. Adjusting figures for how ill patients were could narrow the gap, but whether it closes it depends on how well risk can be measured. These are predictions to check, not proof that any surgeon does this.

> [!question] 4. Spiral link  
> Managers propose changing the line from 4 hours to 6. Using *incentives* and *the dial as a moral choice*, what changes and what does not?

> [!check]- Answer & Why  
> **Changes:** which patients are near the line, and so who gets pulled to the front. Fewer may breach, which may ease pressure and reduce gaming. It also means waits of 5 hours now count as success, so those patients bear the cost.
>
> **Does not change:** a penalty attached to a cut-off still rewards moving people across it, and time before booking is still uncounted. **Why:** moving the dial redistributes the burden. It does not remove the gap between measure and purpose.

---

### Retention Anchors

**Primitives**

- **Misaligned incentive:** a reward or penalty favouring behavior that fails or damages the purpose.
- **Metric gaming:** the measure improves without a matching gain in the purpose.
- **Goodhart's law:** a measure turned into a target tends to lose its value as a measure.

**Causal edges**

- Stand-in measure + pressure + usable gap → effort flows into the gap.
- Green number + hidden shortage → less pressure to fix the shortage.
- Cut-off line → attention crowds around the line, and those far from it can lose out.

**Refuted**

- ~~Good intentions protect institutions.~~ Caring people respond to pressure too, sometimes because they care.
- ~~Only dishonest people game.~~ Accurate records and obeyed rules can still mislead.
- ~~A tighter rule ends the problem.~~ It can close one gap while the pressure and the value trade-off remain.

**One question to carry:** *How could this number look better while the thing we care about gets worse?*
