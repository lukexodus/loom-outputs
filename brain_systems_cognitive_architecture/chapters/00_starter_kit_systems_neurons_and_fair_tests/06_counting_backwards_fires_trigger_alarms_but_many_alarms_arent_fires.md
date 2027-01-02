## Counting Backwards: Fires Trigger Alarms, but Many Alarms Aren't Fires

### Advance Organizer

**Goal.** When you see a signal, work out how often the thing it points to is really there.

**What you need.** Percentages: 90% of 10 is 9, and 10% of 990 is 99.

**When to use it.** Use this whenever someone moves from "people with X usually show Y" to "this person shows Y, so they probably have X." Headlines about brain scans often make that move.

In the last unit, Fair Tests, you asked, "Did this *cause* a difference?" Here you ask a different question: "I see this signal. How often is the hidden thing really there?"

> [!question] Entry Prediction  
> A brain scanner called fMRI tracks blood-oxygen changes that follow nerve cell activity. It does not record spikes directly.
>
> Suppose 9 out of 10 people who are craving chocolate show extra activity in a made-up brain area, Area A. Your scan shows extra activity in Area A.
>
> What is the chance that you are craving chocolate?  
> (a) 90% (b) About 50% (c) You can't tell yet
>
> Commit to an answer, and say why.

> [!check]- Answer & Why  
> **(c).** The 90% describes *people who are craving*. You asked about *people whose Area A is active*, which is a different group.
>
> To answer, you need to know how common craving is, and how often Area A is active in people who are *not* craving. You will get both numbers in the Faded Example.

### Conceptual Why + Worked Example

All numbers in this unit are invented for practice.

#### The problem

A kitchen smoke alarm rings on **90%** of evenings with a fire. It also rings on **10%** of evenings with no fire (burnt toast, shower steam). A fire happens on **1%** of evenings.

The alarm is ringing. How often does that mean fire?

#### Three ideas

- **Counting out of 1,000 cases** (also called *natural frequencies*): turn percentages into numbers of evenings, people or scans.
- **Base rate:** how common the thing is *before* you see any signal. Here it is 1%.
- **Direction of an "if" statement:** "If there is a fire, the alarm usually rings" is a different claim from "If the alarm rings, there is usually a fire."

#### The steps

| Step | Count | Why |
| --- | --- | --- |
| 1. Start with a crowd | 1,000 evenings | Whole numbers are easier to track than percentages. |
| 2. Apply the base rate | 10 fire, 990 no fire | This sets the size of each group. |
| 3. Apply the first ring rate to fire evenings | 90% of 10 = **9 ring** | The 90% belongs only to the fire group. |
| 4. Apply the second ring rate to no-fire evenings | 10% of 990 = **99 ring** | The 10% belongs only to the no-fire group. |
| 5. Collect every ring | 9 + 99 = **108** | You hear a ring, and it could come from either group. |
| 6. Divide | 9 / 108 ≈ **8%** | Of all the rings, this share are fires. |

#### The same count as a tree

```mermaid
flowchart TD
    A["1,000 evenings"] -->|"base rate 1%"| B["Fire: 10"]
    A -->|"the other 99%"| C["No fire: 990"]
    B -->|"90%"| D["RINGS: 9"]
    B -->|"10%"| E["Silent: 1"]
    C -->|"10%"| F["RINGS: 99"]
    C -->|"90%"| G["Silent: 891"]
    D --> H["All rings: 108, of which fires: 9"]
    F --> H
```

#### The same count as a table

|  | Rings | Silent | Total |
| --- | --- | --- | --- |
| **Fire** | 9 | 1 | 10 |
| **No fire** | 99 | 891 | 990 |
| **Total** | 108 | 892 | 1,000 |

The direction of the "if" decides which total goes on the bottom:

- **If fire, how often a ring?** Read across the *Fire row*: 9 out of 10, or 90%.
- **If a ring, how often fire?** Read down the *Rings column*: 9 out of 108, or about 8%.

The top number is 9 both times. The group you divide by changes.

In general:

$$
\text{share of rings that are fires} = \frac{\text{fire and ringing}}{\text{all ringing}}
$$

The alarm is still useful: it moved the chance of fire from 1 in 100 to about 8 in 100. You should get up and check. You just shouldn't assume the house is burning.

#### Change only the base rate

The alarm stays exactly the same.

| Base rate of fire | Rings with fire | Rings without fire | Share of rings that are fires |
| --- | --- | --- | --- |
| 1% | 9 | 99 | about 8% |
| 10% | 90 | 90 | 50% |
| 50% | 450 | 50 | 90% |

"It rings in 90% of fires" cannot tell you what a ring means. When fire is rare, a small percentage of the huge no-fire group can outnumber a large percentage of the tiny fire group.

**The tempting mistake:** "Most cases of X show signal Y, so seeing Y means X is probably happening." The first row breaks it: 90% of fires ring the alarm, yet about 92% of rings have no fire.

### Faded Example

Now return to the headline: **"Scan reveals you're craving chocolate."**

- Out of all people scanned, 20% are craving chocolate.
- Area A is active in 90% of people who are craving.
- Area A is also active in 30% of people who are *not* craving, because it responds during other things too, such as surprise or close attention.

> [!question] Fill in the blanks
>
|  | Area A active | Area A quiet | Total |
| --- | --- | --- | --- |
| **Craving** | ___ | 20 | ___ |
| **Not craving** | ___ | 560 | ___ |
| **Total** | ___ | 580 | 1,000 |
>
> 1. Fill the five blanks.
> 2. What share of people with an active Area A are craving?
> 3. Is the headline justified?

> [!check]- Answer & Why
>
|  | Area A active | Area A quiet | Total |
| --- | --- | --- | --- |
| **Craving** | 180 | 20 | 200 |
| **Not craving** | 240 | 560 | 800 |
| **Total** | 420 | 580 | 1,000 |
>
> The share is 180 / 420, or about **43%**.
>
> **The headline is not justified.** Most people with an active Area A (240 of 420) are not craving. The signal raises the chance from 20% to about 43%, which is a clue and far from a reading of your mind.
>
> **Why:** a brain area is not a single-purpose light bulb. What the brain does emerges from many connected parts working together, and one area can be active during many different activities. The more often it is active without craving, the less its activity tells you about craving.

The same trap applies to "Your phone raises dopamine, so you must be feeling pleasure." Dopamine is a neurotransmitter whose activity also changes with movement, learning and *wanting* something. A dopamine rise is not a pleasure meter.

### Boundary Conditions & Failure Modes

- **A missing number.** If you lack the base rate or either signal rate, the honest answer is usually "can't tell yet."
- **The wrong crowd.** The base rate must fit the case in front of you. If the alarm rings *and* you smell burning wires, 1% no longer describes your situation.
- **Rates that don't travel.** A signal tested on adults lying still in a lab may behave differently in children or in a noisy classroom.
- **Guessed base rates.** Try a low value and a high one. If your conclusion flips, say that it depends on the base rate.
- **A signal that never appears without X.** If the alarm *never* rang without fire, every ring would be a fire. You need evidence for that 0%, and silence still would not guarantee safety.
- **Counting is not a cause test.** The table shows how often two things occur together. To learn whether one causes the other, you still need a fair test with random assignment and a control condition.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: The drowsiness wristband  
> At any given check, 5% of students are drowsy. A wristband buzzes for 80% of drowsy students and for 20% of alert students.
>
> A wristband buzzes. How likely is it that the student is drowsy? Build the counts yourself.

> [!check]- Answer & Why  
> Out of 1,000 checks:
>
> - 50 are drowsy, and 80% of them gives **40 buzzes**.
> - 950 are alert, and 20% of them gives **190 buzzes**.
>
> The share is 40 / (40 + 190) = 40 / 230, or about **17%**.
>
> **Why so low:** alert students are 19 times as common as drowsy ones, so their 20% produces most of the buzzes.

> [!question] Problem 2: The sleep headline (transfer)  
> "80% of students who failed a quiz slept under 6 hours. Short sleep means you'll fail!"
>
> In this class, 10% of students fail. Among those who pass, 40% slept under 6 hours.
>
> 1. What share of short sleepers failed?
> 2. What share of the other students failed?
> 3. Does this show that short sleep *caused* the failing?

> [!check]- Answer & Why  
> Out of 1,000 students:
>
|  | Under 6 hours | 6 hours or more | Total |
| --- | --- | --- | --- |
| **Failed** | 80 | 20 | 100 |
| **Passed** | 360 | 540 | 900 |
| **Total** | 440 | 560 | 1,000 |
>
> 1. 80 / 440, about **18%**. Most short sleepers passed, so "you'll fail" is wrong.
> 2. 20 / 560, about **4%**.
> 3. **No.** Failing is much more common among short sleepers, but this is a correlation. Stress, for example, could be a confound that cuts sleep and also hurts scores.
>
> Don't overcorrect into "sleep doesn't matter." Experiments that randomly assign people to sleep or stay awake after learning have generally found better recall after sleep. That support comes from a fair test, not from this headline.

### Retention Anchors

**Decision trigger.** When you see "most X show Y," ask: *"Of everyone who shows Y, how many have X?"*

**Procedure.** 1,000 cases → split by base rate → apply each signal rate to its own group → collect all the signals → divide.

**Invariants**

- The four inside boxes add up to your starting crowd.
- The bottom of the fraction is the group named after "if."
- The same signal can mean different things when the base rate changes.

**Error traps**

- Reporting "90% of X show Y" as "Y is 90% proof of X."
- Forgetting the people who show Y *without* X.
- Treating one active brain area as proof of one particular thought or feeling.
- Treating "these occur together" as "this causes that."
