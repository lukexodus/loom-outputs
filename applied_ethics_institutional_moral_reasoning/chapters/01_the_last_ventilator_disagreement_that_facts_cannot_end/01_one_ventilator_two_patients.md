## One Ventilator, Two Patients

### Advance Organizer

**Where you are:** Chapter 1 of 9, unit 6 of 44.

**What you already have:**

- **Mapping a case:** name who decides, what the options are (including doing nothing), and who is affected.
- **Counting chances:** turn "so many out of 100" into an expected total, the number you would expect on average.

**The problem this unit solves:** Sometimes you choose carefully, choose well, and something that matters is still lost. You need a way to say what you would do without pretending the loss is not there.

> [!question] Entry Prediction  
> A hospital has one free ventilator (a machine that breathes for someone who cannot breathe well enough alone). Two patients need it now. The doctor is highly skilled, means well, and knows each patient's chances exactly.
>
> Can she find a choice that has **no moral cost**? Answer yes or no, and write down why.

> [!check]- Answer & Why  
> **No, if there is truly only one machine and both patients would benefit from it.** Skill helps her choose well, good intentions shape how she treats people, and exact figures tell her what is at stake. None of these creates a second ventilator. Whoever goes without it loses something.
>
> If you said yes, check whether your answer quietly added something, such as another machine or a patient who did not really need it. That changes the case.

### Concrete-to-Abstract Model

#### Meet the two patients

It is night in an intensive care unit, the part of a hospital for the most seriously ill. Dr. Amara has **one free ventilator**. In one bed is **Rosa, 71**, who arrived first. In the other is **Daniel, 34**, who arrived 25 minutes later. One of them must be connected within minutes, and no other machine can arrive in time.

<!-- tapestry-visual:start id=ch01.it01.v1 -->
![A quiet intensive-care bay with a single unused ventilator between two occupied beds, an older woman on the left and a younger man on the right, while a doctor considers both.](Attachments/ch01_it01_v1.jpg)
*One machine, two people who need it: whichever way it goes, one of them goes without.*
<!-- tapestry-visual:end id=ch01.it01.v1 -->

Each **patient chart** holds these facts. Treat them as given.

| On the chart | Rosa | Daniel |
| --- | --- | --- |
| Age | 71 | 34 |
| Arrived | 8:40 pm | 9:05 pm |
| Survives **with** ventilator | 50 out of 100 | 80 out of 100 |
| Survives **without** it | 10 out of 100 | 20 out of 100 |

#### Map the case, then count

**Who decides:** Dr. Amara.

**Options:** give it to Rosa, give it to Daniel, or leave it unused (doing nothing).

**Who is affected:** Rosa, Daniel, their families and the nurses. Also people absent from the picture, such as later patients who must rely on how this hospital decides.

Now imagine 100 nights exactly like this one.

| Option | Rosa survives | Daniel survives | Expected survivors |
| --- | --- | --- | --- |
| Give to Rosa | 50 | 20 | $50 + 20 = 70$ |
| Give to Daniel | 10 | 80 | $10 + 80 = 90$ |
| Leave unused | 10 | 20 | $10 + 20 = 30$ |

#### Commit, then look at what is left

A **verdict** is your decision about what should be done. Here is one defensible verdict, built in three parts.

1. **Verdict:** Give the ventilator to Daniel.
2. **Reason:** Across 100 such nights, 20 more people are expected to survive than if it went to Rosa.
3. **What is still lost or owed:** Rosa's chance falls from what it could have been, 50 in 100, to 10 in 100. She got there first, and that is set aside. She is owed every other treatment available, comfort, and an honest explanation.

The reason joins two kinds of statement. "90 is more than 70" is a factual claim, given the chart. "Saving more people matters more here than who arrived first" is a value claim. If you only say "Daniel has better odds," that value claim is your unstated premise.

```mermaid
flowchart TD
    S["One ventilator, two people who need it"] --> D{"Dr. Amara chooses"}
    D --> A["Give to Daniel"]
    D --> B["Give to Rosa"]
    D --> C["Leave unused"]
    A --> AG["Gains: 90 expected survivors per 100 nights"]
    A --> AL["Loses: Rosa's better chance, and priority for arriving first"]
    B --> BG["Gains: Rosa's arrival first is honored"]
    B --> BL["Loses: Daniel's better chance, and 20 expected survivors"]
    C --> CL["Loses: 60 expected survivors compared with choosing Daniel"]
```

#### Now name the pattern

- A **value trade-off** means getting more of one thing that matters by accepting less of another. Here, choosing Daniel gets more expected survivors and gives up honoring who came first.
- A **moral dilemma** is a choice where every available option, including doing nothing, sacrifices something that matters morally. Some philosophers use the term more narrowly, for cases where every option is actually wrong. This course uses the broader meaning.
- A **moral remainder** is what is still lost or owed after you have made the best choice available.

**The pattern to keep:** *I would do X, because Y. Even so, Z is lost, or is owed to someone.*

Someone could instead choose Rosa: "She came first, and people who come first should not be passed over." That answer also needs its remainder, which includes 20 fewer expected survivors per 100 nights and what is owed to Daniel.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the promise at the care home

Priya and Sam work nights at a care home, a residence for people who need daily help. Sam says, "Promise you won't repeat this." Priya promises. He then admits he has been signing the record to say the fire doors were checked when he had not checked them.

| Step | Analysis | Why this step |
| --- | --- | --- |
| 1. Who decides | Priya | It fixes whose choice we are judging. |
| 2. Options | Stay silent; report him tonight; check the doors now and tell Sam he has one day to report it himself, or she will | Look past the first two options. A third may lose less. |
| 3. Who is affected | Sam, residents (some unable to speak up for themselves), other staff, the manager | The people with the least voice are easy to miss. |
| 4. What pulls apart | Keeping her word to Sam against protecting residents | This is the value trade-off. |
| 5. Verdict | The third option | A judgment has to land somewhere. |
| 6. Reason | It deals with tonight's danger, gets the truth to the manager soon, and gives Sam a chance to tell it himself | The reason says why this loss is preferred to the others. |
| 7. Remainder | Her promise is still broken. Sam may lose his trust in her, or his job. She owes him a face-to-face warning and a fair account of what he said. | A better option made the loss smaller. It did not remove it. |

**Look at the institution too.** Suppose the home gives one person too many doors to check in the time allowed, and praises complete records. The rule says "check every door," but the incentive rewards ticking every box. A home can care sincerely about residents and still produce false records. Someone should be accountable for that setup, not only Sam.

#### Your turn: the flood wall

A town council can pay for **only one** of these:

- **A flood wall** that lasts 50 years. Each year there is a 2 in 100 chance of a severe flood that would kill about 30 people without the wall. Assume the wall prevents those deaths.
- **A night clinic** kept open for 10 years, preventing about 2 deaths each year.

**Already done for you:**

- **Who decides:** the council.
- **Count:** the wall prevents $50 \times \frac{2}{100} \times 30 = 30$ expected deaths. The clinic prevents $10 \times 2 = 20$.
- **Verdict:** build the wall.
- **Reason:** it prevents 10 more expected deaths.

> [!question] Complete the last step  
> Name the moral remainder. Who loses, what is owed to them, and which affected people cannot speak at the council meeting?

> [!check]- Answer & Why  
> **Who loses:** people who will need the clinic in the next 10 years, including about 20 expected to die without it. Their loss is comparatively near and predictable. The flood may never come.
>
> **What is owed:** an honest public statement of what was given up, a serious search for other night care (such as transport to another clinic), and follow-through if the council had promised to keep the clinic open.
>
> **Who cannot speak:** future residents, including children not yet born, who would live behind the wall or without it.
>
> **Why this counts:** a larger expected total supports the verdict, but it does not cancel the loss to people who needed the clinic. If your answer was only "30 is more than 20," you gave a reason and left out the remainder.

#### Repair: "A skilled enough person can always avoid any moral cost"

Skill matters a great deal. It can uncover a third option, as in the care home, and shrink what is lost. Sometimes it finds an option that protects everything at stake, and then there was no dilemma after all. So always look.

But skill cannot **guarantee** that such an option exists. Dr. Amara has one machine and two people who would benefit from it. Several things that sound like escapes are not:

- **A rule.** "First to arrive gets it" tells her what to do. Daniel still goes without.
- **Good intentions.** Caring deeply about both patients does not connect both to one machine.
- **Better facts.** More accurate chances can change which verdict has the better reason. They cannot by themselves remove the need to choose.

The opposite mistake is just as serious: "Every option costs something, so any choice is as good as another." The options still differ. Leaving the ventilator unused gives 30 expected survivors, while using it on Daniel gives 90.

A remainder also does not prove that the chooser did wrong. Philosophers disagree about how much blame or guilt, if any, fits someone who chose as well as possible.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Why can a skilled, caring, fully informed Dr. Amara still not avoid a moral remainder? What change to the case would remove the conflict between Rosa and Daniel?

> [!check]- Answer & Why  
> There is one ventilator, both patients would benefit, and both need it now. Giving it to one therefore means withholding that benefit from the other. Skill, care and information affect how well she chooses and how she treats people, but not how many machines are available.
>
> A second working ventilator, available in time for the other patient, would remove this conflict. **Why this matters:** the remainder comes from the options actually open to her, so changing those options can change or remove it.

> [!question] 2. Apply it to a new case  
> A 10-person company promised 300 blind users that its old reading app would keep working for two more years. Money is now short. Keeping the app running means laying off 2 workers now. Shutting it down in 3 months saves those jobs, but the replacement app will not be ready until 12 months from now.
>
> Give a **verdict**, a **reason**, and the **remainder**. Check for a third option first.

> [!check]- Answer & Why  
> **Third option to test:** keep only the basic reading function running, at lower cost. The case does not say this is possible, so someone must find out before relying on it.
>
> **One strong answer, if no third option works:** keep the old app running and lay off the 2 workers. **Reason:** the company made a specific promise, and 300 users would otherwise face about 9 months without the replacement, possibly unable to read things they depend on. **Remainder:** 2 people lose their income. They are owed early notice, honest reasons, and whatever pay and job-search help the company can give. Leaders should also answer for how they made a promise they could barely afford.
>
> **A different verdict can also pass.** You might save the jobs and end the app, but you must then name the broken promise and the 9-month gap, and say what users are owed.
>
> **Why:** you are being checked on whether you commit, support the choice, and stay honest about its cost. "It depends" with no verdict is incomplete, and so is a verdict that claims everyone comes out fine.

### Retention Anchors

**Core primitives**

| Term | Plain meaning |
| --- | --- |
| Value trade-off | More of one thing that matters, less of another |
| Moral dilemma | Every available option sacrifices something that matters morally |
| Moral remainder | What is still lost or owed after the best available choice |

**Causal edges**

- Limited options → protecting one thing means giving up another.
- A better option → a smaller remainder, or sometimes none.
- A verdict → still needs a reason, and an honest account of the remainder.

**Boundary conditions**

- Not every hard choice is a dilemma. First check for an option that protects everything at stake.
- A remainder does not make all options equal.
- A rule can settle what to do without settling what is owed.

**One line to carry forward:** *I would do X, because Y, and Z is still lost or owed.*
