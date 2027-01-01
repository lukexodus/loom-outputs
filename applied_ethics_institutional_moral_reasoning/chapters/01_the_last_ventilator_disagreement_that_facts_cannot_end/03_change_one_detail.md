## Change One Detail

### Advance Organizer

**Goal.** By the end of this unit you can take a hard case and find out which details are actually driving the answer.

**What you bring.** In the last unit, *Same Facts, Different Verdicts*, you saw that people can agree on every fact and still disagree, and that the **stipulation test** (fix the disputed facts by assumption, then see whether the disagreement survives) reveals this.

**When to use this procedure.** Use it when you have a **verdict** (an answer to "what should be done?") but cannot say *which feature* of the case produced it. A **feature** is any detail that could differ: age, odds, wealth, job, who arrived first.

**Three new ideas**

| Term | Plain meaning |
| --- | --- |
| **Controlled case variation** | Change one feature of a case, keep everything else the same, and see whether your verdict changes. |
| **Morally relevant vs. arbitrary feature** | A feature is **relevant** if there is a good reason for it to change what should be done in this decision. It is **arbitrary** if it is a difference with no such reason. |
| **Intuition as testable evidence** | An **intuition** is your quick sense that something is right or wrong, before you have argued for it. Treat it as a clue you can check. |

> [!question] Entry Prediction  
> A hospital has one ventilator (a machine that breathes for a patient). Ana is 30, a teacher, and has a 60 out of 100 chance of surviving with it. Ben is 70, retired, has a 40 out of 100 chance, and arrived first. You feel Ana should get it. A friend says, "So you think the younger person should win."
>
> Is your friend entitled to that conclusion? What would you need to do to find out?

> [!check]- Answer & Why  
> **No.** Ana and Ben differ in at least four ways: age, job, odds and arrival time. Your verdict could rest on any one of them, or on a combination. You might have chosen Ana even if she were 70, because of her better odds.
>
> To find out, build a version where **only age** differs and see what you say. The naive step is to notice the most vivid difference and assume it was the reason.

### Conceptual Why + Worked Example

#### Why changing one thing works

Suppose three light switches are flipped at once and a lamp comes on. You have learned nothing about which switch controls it. Flip one at a time and you can tell.

Moral cases work in a similar way. If only one feature changed and your verdict moved, then that feature, or something that came along with it, made a difference to you.

That is only half the job. Finding that a feature **did** move you does not show that it **should** have. For that you need a reason.

```mermaid
flowchart TD
    A["1. Set a base case and fix the facts"] --> B["2. Record your verdict and how sure you are"]
    B --> C["3. Change ONE feature, hold the rest fixed"]
    C --> D{"4. Did the verdict or your sureness move?"}
    D -- Yes --> E["5. This feature, or something tied to it, is doing work"]
    D -- No --> F["No effect found in THIS setting"]
    E --> G{"6. Is there a reason it SHOULD count, one you accept in matching cases?"}
    G -- Yes --> H["Treat as relevant, open to challenge"]
    G -- No --> I["Treat as arbitrary and rethink the verdict"]
    H --> J["Return to the base case"]
    I --> J
    F --> J
    J --> C
```

Step 6 uses a skill you already have. A verdict that moves is the conclusion of an argument, and you now have to **find its unstated premise** and say it out loud.

#### Worked example: the ventilator, one dial at a time

This is a stripped-down version of the two-patient ventilator case, with details set for this unit.

**Base case (all stipulated).** Dr. Reyes has one ventilator and two patients, Ana and Ben. Each will die without it. Each has a 60 out of 100 chance of surviving with it. Both are 45, have the same kind of job and income, and arrived in the same minute. Her options are Ana, Ben, or neither.

*Why start this way?* With the two patients matched, any later change in the verdict can be traced to the one thing you altered.

**Base verdict.** "Neither" is clearly worse: it gives an expected total of 0 survivors, against 0.6 for treating one person. Between Ana and Ben, nothing listed gives a reason to prefer either. That is a real result, so write it down. She still has to choose, and whoever is left out is a loss that the choice does not erase (the **moral remainder**).

The verdicts below come from one sample judge. Yours may differ, and the method still works.

| Test | Only change | Verdict | What it suggests |
| --- | --- | --- | --- |
| A. Odds | Ben's chance drops to 20 out of 100 | Moves to Ana | Odds are doing work |
| B. Wealth | Ben is rich | Stays even | Wealth is doing no work here |
| C. Age | Ben is 75, **odds still 60** | Leans to Ana | Age, or something tied to it, is doing work |

#### The reasoning behind each row

**A. Odds.** The expected total is 0.6 survivors if Ana is treated and 0.2 if Ben is. The unstated premise is: "A better chance that the treatment will save someone is a reason to give it to that person." The numbers are a **factual claim**. The premise is a **value claim**. This judge accepts it because it connects to what a ventilator is for. Ben's 20 out of 100 was still a real chance, so something is lost.

**B. Wealth.** Ben and Ana now differ, yet the difference gives no reason to treat them differently. *Not every difference counts.* Eye color, surname and bank balance can all differ without changing what a ventilator is for.

Now change one more thing: Ben's family has offered to fund a new hospital wing. An administrator might waver. Notice that "rich" and "donor" are separate features. The second one rewards the **hospital** and says nothing new about Ben's need. The administrator may sincerely want the wing in order to save future patients. Good intentions do not stop the pattern this creates: patients without money keep coming second.

**C. Age.** In real life, age often affects survival odds. Holding the odds at 60 is what makes the variation **controlled**. Age still carries other things with it, so split it again:

- **C2:** Ana is 30 and Ben is 75, but because of a separate illness each can expect about 5 more years.
- If the judge now calls it even, the **years still ahead** were doing the work.
- If the judge still leans to Ana, something like **how much life each has already had** may be doing it.

A second judge might not move at all in test C. Both judges were given identical facts, so correcting a factual error cannot close the gap. They have a **value disagreement** about whether age should count.

#### What your gut is good for

The judge's intuitions were neither obeyed blindly nor thrown away. Each one was **evidence**: it suggested a premise, and the premise could then be checked in other cases. An intuition that survives many variations and has a reason behind it earns more trust. One that turns out to follow an arbitrary feature earns less.

### Faded Example

Now a case about **whistleblowing** (reporting wrongdoing) and loyalty.

**Base case.** Liam works nights at a care home. His close colleague Rosa, who has often covered shifts for him, records night checks on residents that she did not do. She asks him to keep quiet, and he has not answered. Each skipped night carries a 2 out of 100 chance that some resident is seriously harmed. Liam can report her, talk to her first, or do nothing.

**Sample judge's base verdict:** talk to Rosa first, and report if it happens once more.

> [!question] Complete the missing steps
>
| Test | Only change | Sample verdict | Your inference |
| --- | --- | --- | --- |
| 1 (done) | Chance of harm is 20 out of 100 per night | Report today | Size of risk is doing work. Premise: the greater the danger to residents, the less delay loyalty can justify. |
| 2 | Rosa is someone Liam barely knows and who never helped him | Report today | **(a)** What moved it? Should it count? |
| 3 | Rosa skips checks because one nurse cannot cover all 30 residents, and the manager praises fully ticked logs | Take the staffing and log problem to management now | **(b)** What moved it? What incentive is at work? |
| 4 | **(c)** You design it | ? | Test whether a **promise** matters, apart from friendship. |

> [!check]- Answer & Why  
> **(a)** Something in the relationship is doing work: friendship, a debt for past help, or both. These need another split, because they are two features. Whether either *should* count is disputed. One view holds that loyalty and past help create real obligations. Another holds that a resident's safety should not depend on who the nurse's friends are. All the facts are stipulated, so this is a value disagreement.
>
> **(b)** **Why** the checks are skipped matters for which option is right, and it adds an option that was not on the list. Praising ticked logs rewards people for writing "checked" whether or not they looked. The manager may care deeply about residents and still run a system that hides risk. Replacing Rosa would leave the incentive in place. The residents' danger is the same, but responsibility is now spread more widely.
>
> **(c)** Compare two versions with the same friendship, history and risk. In one, Liam has said "I promise I won't tell." In the other, Rosa never asked. Changing only the promise is what lets you attribute any movement to it.

### Boundary Conditions & Failure Modes

#### 1. The change drags something with it

"Make Ben 75" silently lowers his odds in most readers' minds. State what stays fixed, every time.

#### 2. "It did not move" is not "it never matters"

Features can work in combination, a point the philosopher Shelly Kagan has pressed.

| Odds (Ana vs. Ben) | Does Ben arriving first move this judge? |
| --- | --- |
| 60 vs. 60 | Yes, toward Ben |
| 60 vs. 5 | No, still Ana |

Arrival order did work in one setting and none that showed in the other. Test a feature against more than one background.

#### 3. "It moved" is not "it should"

A name, a photograph or a loaded word ("a *pillar of the community*") can shift a verdict. The order in which cases are presented can too, even for trained philosophers. Run the tests in a different order and see whether your answers hold.

#### 4. A rule does not remove the judgment

A rule has to say which features count, and that is itself a value choice. One real example is a January 2021 interim policy for Indian Health Service hospitals in the United States. It rests decisions on expected survival to hospital discharge and rules out age and judgments of personal "worth". A judge who moved in test C disagrees with part of that choice. Pointing to the rule tells them what to apply, but not why they are mistaken. [hhs](https://www.hhs.gov/civil-rights/for-providers/civil-rights-covid19/ihs-interim-guidance/index.html)

#### 5. An official plan can carry a doubtful feature

Alabama's 2010 emergency guidelines recommended refusing ventilators to people with severe intellectual disabilities, and the state removed them after a complaint to federal civil rights officials. Vary one feature against what an institution's rule or practice **actually does**, not against what it says it intends. [ewtnnews](https://www.ewtnnews.com/world/us/alabama-removes-disability-triage-guidelines-after-hhs-complaint?redirectedfrom=cna)

#### 6. Stipulated certainty is not real life

Real doctors rarely know exact odds. Variation shows what your values respond to. It does not by itself give a ward a workable policy.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: the hallway cameras  
> A school uses AI software on hallway cameras to spot shoving and alert a counselor. All students are watched, and footage is deleted after 7 days. A teacher judges this **acceptable**. She then considers three separate one-feature changes:
>
> 1. Alerts go to police instead of a counselor: **unacceptable**.
> 2. A different company makes the software, which performs identically: **acceptable**.
> 3. Only students on financial aid are watched: **unacceptable**.
>
> For each, say what you can infer and whether the feature looks relevant or arbitrary. State any unstated premise. Then design a fourth test and name one incentive worth investigating.

> [!check]- Answer & Why  
> **1. Who receives alerts** is doing work. A possible premise: "Watching students is acceptable when it leads to help, but not when it can lead to criminal punishment." It looks relevant, since it changes what can happen to a student. It also bundles things, such as who is trained to respond and what gets recorded, which could be split further.
>
> **2. The company** does no work in this setting. With performance stipulated as identical, the brand gives no reason. This does not show the maker never matters, for instance if it kept copies of the footage.
>
> **3. Which students are watched** is doing work. Read carefully: the verdict moves because the school is now *using* an arbitrary feature, financial aid, to decide who bears the burden. The premise: "Family income is no reason to watch a student more closely."
>
> **A good fourth test** changes one thing, for example keeping footage for 3 years instead of 7 days, with everything else fixed. "Police get alerts and footage is kept for years" changes two.
>
> **Incentives to check:** Is the company paid more for more alerts? Are school leaders rewarded for reporting fewer fights, which might push staff to ignore alerts? Who answers to a wrongly flagged student? Meaning to keep students safe settles none of these.

> [!question] Transfer: the waste site  
> A town council can build a cheap storage site for industrial waste or a costly one. After 60 years, the chance of a leak is 10 out of 100 for the cheap site and 1 out of 100 for the costly one. A leak would harm 200 households. Council members serve 4-year terms.
>
> One member says: "If the leak risk were next year, I would never choose the cheap site. It is 60 years away, so the cheap site is fine."
>
> What variation did the member run? What must be held fixed? What would the premise have to be? What institutional tension do you see?

> [!check]- Answer & Why  
> **The variation** changes *when* the harm could occur, and the member's verdict moves.
>
> **Hold fixed:** the chance of a leak, the number of households, how bad the harm is, how sure we are of the estimates, and whether anyone could repair the site in time. Distance in time easily drags these along. If the member moves only because future people might fix the problem, timing itself was not doing the work.
>
> **If the verdict still moves,** the unstated premise is something like: "A harm to people 60 years from now counts for less than the same harm next year." That is a value claim needing a defense. Some would argue that a date alone is arbitrary. Others would argue that we owe more to people who are here now. The test locates the dispute but does not end it.
>
> **The numbers:** the expected total is 20 households harmed for the cheap site (200 × 10 ÷ 100) and 2 for the costly one. The worst case is 200 for either.
>
> **Institutional tension:** members are accountable to current voters, who pay the bill. The households at risk may not yet be born and cannot vote or object. Sincere council members can still be pulled toward the cheap site.

### Retention Anchors

**Use this when** you hear "obviously it's because…" about a case where several things differ.

**Invariants**

- One change at a time, with everything else stated as fixed.
- Ask two separate questions: *Did it move me?* and *Should it?*
- A difference counts only if there is a reason connecting it to this decision.
- An intuition is evidence: check it, then weigh it.

| Error trap | Repair |
| --- | --- |
| "They differ, so treat them differently." | Ask what reason the difference gives. |
| "My gut says so, case closed." | Vary the case and test it. |
| "Gut reactions are just bias." | Keep those that survive testing and have reasons. |
| "It didn't move, so it never matters." | Retest against another background. |
| "We have a rule, so there is no conflict." | Ask which features the rule counts, and why. |
| "We meant well." | Check what the incentives reward and who is accountable. |
