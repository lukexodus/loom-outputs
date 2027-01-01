## The Flagging System: Who Pays for Its Errors?

### Advance Organizer

**Goal.** Given any system that **flags** people (marks them for extra attention), you will work out from raw counts what share of flagged people are innocent, and which group pays for the mistakes.

**What you already have:**

- **Counting chances (ch00.it04):** an expected total is the number of cases times the chance, so 1,000 people at 1 chance in 100 gives about 10.
- **Same Camera, Two Residents (ch02.it01):** one camera can land very differently on two people who live under it.

**When to use this procedure:** whenever a system gives a yes-or-no alert about a person, such as a face match at a station, a cheating alert in an exam, or a fraud warning on a bank card.

**Four new terms**

| Term | Plain meaning |
| --- | --- |
| **False alarm** | The system flags someone who is *not* what it is looking for |
| **Missed case** | The system fails to flag someone who *is* |
| **Base rate** | How many in every 100 (or 1,000) people checked really are the thing sought, *before* the system looks |
| **Error burden** | Who bears the mistakes, how often, and how heavily |

---

> [!question] Entry Prediction  
> A city puts face-matching cameras in a train station to find people on a wanted list. About 1 rider in 1,000 is on the list. The seller says the system is "99% accurate" (99% means 99 out of every 100).
>
> The camera flags a rider. Out of 100 flagged riders, about how many do you think are really on the list: 99, 90, 50, or 9?

> [!check]- Answer & Why  
> **About 9**, if "99% accurate" means it catches 99 of 100 listed riders and wrongly flags 1 of 100 unlisted riders.
>
> The tempting answer, 99, forgets that unlisted riders vastly outnumber listed ones. A small share of a huge crowd can be far bigger than a large share of a tiny one. The worked example shows the counts.

---

### Conceptual Why + Worked Example

**The case.** 100,000 riders pass the cameras in a week. A flag means a guard stops the rider for 20 minutes to check identity. The numbers in this unit are invented.

The system has two separate error records:

- Of every 100 **listed** riders, it flags 99 and misses 1.
- Of every 100 **unlisted** riders, it wrongly flags 1 and lets 99 pass.

**Step 1. Fix a crowd: 100,000 riders.**  
*Why:* percentages hide how many people are involved. A whole crowd lets you count them.

**Step 2. Split the crowd by the truth, using the base rate.**  
$100{,}000 \div 1{,}000 = 100$ listed, so $99{,}900$ are unlisted.  
*Why:* each error record applies to a different set of people, so you must know how big each set is.

**Step 3. Apply each record to its own set.**

- Listed: $99$ flagged, $1$ **missed case**
- Unlisted: $999$ **false alarms**, $98{,}901$ passed

**Step 4. Gather everyone who was flagged.**  
$99 + 999 = 1{,}098$.  
*Why:* the guard sees only a flag. From the guard's position, both kinds of rider arrive in the same pile.

**Step 5. Divide the false alarms by all flags.**  
$999 \div 1{,}098 \approx 0.91$. **About 91 of every 100 flagged riders are innocent** (here, "innocent" means not on the list).

```mermaid
flowchart TD
    A["100,000 riders"] --> B["100 listed"]
    A --> C["99,900 unlisted"]
    B --> D["99 flagged correctly"]
    B --> E["1 missed case"]
    C --> F["999 false alarms"]
    C --> G["98,901 pass"]
    D --> H["Flagged pile: 1,098"]
    F --> H
    H --> I["999 of 1,098 are innocent: about 91 in 100"]
```

#### Why "99% accurate" misled you

The system really is right 99 times in 100 overall: $(99 + 98{,}901) \div 100{,}000$. But two different questions hide here:

| Question | Answer |
| --- | --- |
| If I am unlisted, how often am I flagged? | 1 in 100 |
| If I am flagged, how often am I unlisted? | 91 in 100 |

"Accuracy" is also a weak score when the target is rare. A camera that **never flags anyone** would be right 99,900 times in 100,000, or 99.9%, while finding nobody.

The general form of Step 5:

$$
\text{share of flagged who are innocent} = \frac{\text{false alarms}}{\text{false alarms} + \text{correct flags}}
$$

#### One rule, two neighbourhoods

Split the same riders into two equal groups of 50,000. Each has 50 listed riders, so the base rate is the same. The city applies **one rule**: every face is scanned, every flag is stopped.

But the camera works worse on Riverside riders. Their station entrance is dim, and the system was built using few faces like many of theirs. It wrongly flags 15 in 1,000 unlisted Riverside riders, against 5 in 1,000 from Hillcrest. It still catches 99 of 100 listed riders in both.

These are expected totals (weekly averages), so fractions are fine.

| Weekly count | Hillcrest | Riverside |
| --- | --- | --- |
| Unlisted riders | 49,950 | 49,950 |
| False alarms | about 250 | about 749 |
| Correct flags | 49.5 | 49.5 |
| Share of flagged who are innocent | about 83 in 100 | about 94 in 100 |

The city total is still 999 false alarms. That total hides the fact that **Riverside carries three times as many as Hillcrest**. The rule was identical and the burden was not.

#### Now the moral question

- The **transit chief** says: "Finding 99 wanted people is worth 999 short stops." This leans on a **maximizing** idea: choose what gives the most good in total.
- A **Riverside resident** says: "The people already getting the worst of this should not pay three times as much for everyone's safety." This leans on **priority to the worst off**.

They can agree on every number above and still disagree. That is a **value disagreement**, and checking the facts again will not settle it. Even a defensible choice leaves a **moral remainder**: innocent people were stopped, and something is still owed to them, such as an explanation or a way to complain.

Good intentions do not change the counts either. A chief who sincerely wants safe trains still produces about 749 wrong Riverside stops a week. **Accountability** means someone must answer for that number.

---

### Faded Example

A school uses software to flag cheating in an online exam. There are **10,000 students**, and 2 in 100 cheat. The software flags 90 of 100 cheaters and wrongly flags 5 of 100 honest students.

> [!question] Fill the missing steps  
> **Step 1.** Crowd: 10,000 students. *(done)*  
> **Step 2.** Split by truth: 200 cheaters, 9,800 honest. *(done)*  
> **Step 3.** Cheaters flagged = ____ ; missed cases = ____ ; false alarms = ____  
> **Step 4.** Total flagged = ____  
> **Step 5.** Share of flagged who are honest = ____  
> **Step 6.** 2,000 students share noisy rooms. Of the honest ones (1,960), 13 in 100 are flagged. Of the 7,840 honest students in private rooms, 3 in 100 are flagged. What share of all false alarms falls on shared-room students, who are 20 in 100 of the school?

> [!check]- Answer & Why  
> **Step 3.** $200 \times 90 \div 100 = 180$ flagged; $20$ missed; $9{,}800 \times 5 \div 100 = 490$ false alarms. Each rate applies only to its own set.
>
> **Step 4.** $180 + 490 = 670$.
>
> **Step 5.** $490 \div 670 \approx 0.73$, about **73 in 100**. A flag alone is more often wrong than right.
>
> **Step 6.** Shared rooms: $1{,}960 \times 13 \div 100 \approx 255$. Private rooms: $7{,}840 \times 3 \div 100 \approx 235$. Shared-room students get $255 \div 490$, about **52 in 100** of all false alarms, while being only 20 in 100 of students. "Same software for all" places more than half the wrong accusations on one fifth of the school.

---

### Boundary Conditions & Failure Modes

**1. The target is not rare.** The "most flags are wrong" result is not automatic. Keep the station system (99 caught, 1 false alarm, per 100) and change only the base rate:

| Listed riders | Share of flagged who are innocent |
| --- | --- |
| 1 in 10,000 | about 99 in 100 |
| 1 in 1,000 | about 91 in 100 |
| 1 in 100 | 50 in 100 |
| 1 in 2 | 1 in 100 |

**2. The base rate is unknown.** Do not invent one precise figure. Try a low and a high value and see whether your judgement changes. Be careful with figures based on who was caught before: they partly reflect who was checked.

**3. Error rates were measured somewhere else.** A result from well-lit test photos may not hold at a dim entrance, or for every group. Ask for rates **by group, under real conditions**.

**4. Equal error rates can still burden unequally.** A rider who passes the camera ten times a week has ten chances to be wrongly flagged; a weekly rider has one. And if errors keep hitting the same faces, the same people are stopped again and again.

**5. A human "double-check" may not check.** If guards are praised for detentions and never for releasing people, their **incentive** is to trust the flag. A real second check changes the outcome counts, so count again after it.

**6. Arithmetic does not give the verdict.** It tells you who is wrongly stopped and how often. It does not tell you how much a 20-minute stop weighs against a missed suspect.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: The shop door  
> A store camera flags people who have been banned from the store. Of 20,000 shoppers, 5 in 1,000 are banned. It flags 98 of 100 banned people and wrongly flags 2 of 100 others. The manager says, "It's 98% accurate, so anyone flagged is almost surely banned."
>
> What share of flagged shoppers are innocent? What is wrong with the manager's reasoning?

> [!check]- Answer & Why  
> Banned: $100$, so $98$ flagged and $2$ missed. Others: $19{,}900$, so $398$ false alarms. Flagged: $496$.
>
> $398 \div 496 \approx 0.80$, about **80 in 100 are innocent**.
>
> The manager swapped two questions. "98 in 100" describes how the camera treats people whose status is already known. It does not say what a flag tells you. That also depends on how rare banned shoppers are.

> [!question] Problem 2 (new setting): The infection alarm  
> A hospital uses one alarm to spot a dangerous infection. A flag means a nurse does an extra blood test. Two patient groups each have 1,000 people, 20 of them infected.
>
> - Group A: the alarm catches 90 of 100 infected and wrongly flags 10 of 100 others.
> - Group B: it catches 60 of 100 infected and wrongly flags 4 of 100 others.
>
> A director says, "Group B gets fewer false alarms, so the system treats B better. Everyone gets the same alarm and we mean well." Which group carries the heavier burden?

> [!check]- Answer & Why
>
|  | Group A | Group B |
| --- | --- | --- |
| Caught | 18 | 12 |
| Missed cases | 2 | 8 |
| False alarms | 98 | about 39 |
| Share of flagged not infected | about 84 in 100 | about 77 in 100 |
>
> Group B does get fewer false alarms, but it has **four times as many missed cases**. If a missed dangerous infection is much worse than an extra blood test, **B carries the heavier burden**.
>
> That "if" is a value claim, stated openly. The counts show which errors fall on whom; weighing them needs a moral reason. The director counted only one kind of error. The same alarm and good intentions did nothing for the six additional B patients who were missed.
>
> Compare the station: there, a false alarm meant a guard stopping someone. Here it means a blood test. The weight of an error depends on what happens to the person next.

---

### Retention Anchors

**Triggers**

- Someone quotes one "accuracy" number: ask for the false alarms **and** the missed cases.
- Someone says "it flagged them, so they probably did it": ask for the base rate.
- Someone says "same rule for everyone": count the errors **group by group**.

**The five moves**  
Crowd → split by truth → apply each rate → pool the flags → divide false alarms by all flags.

**Invariants**

- "Flagged if innocent" and "innocent if flagged" are different questions.
- When the target is rare, even a small false alarm rate can make most flags wrong.
- Numbers locate the burden; values decide whether it is acceptable.

**Error traps**

- Reading "99% accurate" as "99% right when it flags."
- Letting a city-wide total hide one group's share.
- Counting only the errors that are easy to see.
- Treating a sincere purpose as if it reduced the number of people wrongly stopped.
