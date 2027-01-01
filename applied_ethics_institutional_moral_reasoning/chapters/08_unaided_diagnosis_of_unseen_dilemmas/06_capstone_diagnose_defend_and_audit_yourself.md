## Capstone: Diagnose, Defend and Audit Yourself

### Advance Organizer

**Goal.** You will take a dilemma you have never seen, with no labels and no prompts, and do three things: diagnose it, defend a verdict against its strongest objection, and check your own reasoning for blind spots.

**What you bring from this chapter.**

- **Technology (ch08.it02):** you diagnosed an unseen technology case without being told where the tension lay.
- **Bioethics (ch08.it03):** you did the same where bodies, consent and scarce care were at stake.
- **Governance (ch08.it04):** you did the same where public power and legitimacy were at stake.
- **Business (ch08.it05):** you did the same where owners, workers, customers and incentives pulled apart.

**When this procedure applies.** Use it when someone must choose, the options each cost something that matters, and more facts alone would not settle the choice.

> [!question] Entry Prediction  
> Which cases belong together, in the sense that the same moral reasoning would carry over from one to the other?
>
> - **A.** A hospital has one dialysis slot and two patients who need it.
> - **B.** During a flood, a city has pumps for only one of two neighbourhoods.
> - **C.** A hospital installs software that reads nurses' messages to catch safety errors.
> - **D.** A factory owner reads workers' messages to catch safety errors.
>
> Write your pairs and your reason before opening the answer.

> [!check]- Answer & Why  
> **A goes with B, and C goes with D.** A and B both ask who gets a scarce rescue. C and D both ask when a powerful party may watch a weaker one in the name of safety.
>
> Pairing A with C because both happen in hospitals is the natural first move, and it fails. The setting tells you which facts to check. It does not tell you what is being traded.

### Conceptual Why + Worked Example

#### Why the procedure starts by stripping the case

Two new terms explain what just happened.

- **Surface features** are what a case looks like: the hospital, the drone, the app.
- **Deep structure** is the pattern underneath: who decides, who gains, who bears the risk, what is traded, and who can object.

A familiar pattern in unfamiliar dress does not need a new ethics. It needs you to find the pattern, and then ask what is really different.

That second question uses a third term. A **disanalogy** is a difference between your case and the case you are comparing it with that could change the verdict. "It runs on a computer" is usually only surface. "It applies the same tilt to thousands of people every night, and none of them can see it" is a disanalogy.

The last new term concerns you. **Favored-lens bias** is the habit of reaching first for one kind of reason (say, "count the results") and treating what it shows as the whole case. It is hard to notice because the answer feels obvious.

#### The routine

```mermaid
flowchart TD
    A["Unseen case"] --> B["1. Strip: retell it in plain roles"]
    B --> C["2. Sort: facts, values, hidden premises"]
    C --> D["3. Map: decider, options, stakeholders"]
    D --> E["4. Weigh: several families of reasons, find the crux"]
    E --> F["5. Trace: incentives and many hands"]
    F --> G["6. Commit: verdict, strongest objection, reply"]
    G --> H["7. Audit: favored lens, disanalogies"]
    H -->|"something was missed"| D
    H -->|"verdict survives"| I["State what would change your mind"]
```

The order has reasons. You sort facts from values before weighing, so that you do not argue about values when a number is simply wrong. You map stakeholders before choosing a lens, so that the lens cannot decide who counts. You audit last, because you need a verdict before you can test it.

#### Worked case: the dispatch ranker

A county ambulance service has more serious calls than ambulances on busy nights. It is offered software, sold as "smart triage", that ranks calls by how much a fast arrival is predicted to help.

The service earns a bonus when 90 of every 100 "priority 1" calls are reached within 8 minutes. The software tends to mark far villages "priority 2", because an ambulance can rarely reach them that fast anyway.

Nadia, a dispatcher, notices this. Her supervisor, who trained her, asks her to say nothing until the contract is renewed.

Here are the projected survivors per 1,000 serious busy-night calls (900 from town, 100 from villages).

| Option | Town (of 900) | Villages (of 100) | Total (of 1,000) |
| --- | --- | --- | --- |
| A. Keep the old rule: longest wait goes first | 540 | 40 | 580 |
| B. Software as sold | 585 | 25 | 610 |
| C. Software, plus a limit on how long any serious call can wait | 567 | 38 | 605 |

#### Steps 1 to 3: strip, sort, map

**Strip.** A decider is changing a queue for scarce rescue. The change raises the total and moves risk onto a smaller group that was already worse off.  
*Why this helps:* you now know it is an allocation case, whatever the software does inside.

**Sort.**

- "B gives more expected survivors" is a **factual claim**. It can be checked, and it comes from a seller with a reason to look good.
- "Smart triage" is a **loaded word**. "Smart" slips in "good".
- The **unstated premise** behind adopting B is "the highest total is the right choice".

Now apply the stipulation test: suppose every number is exactly right. A villager and the service chief can still disagree. So this is a **value disagreement**, and better data alone will not end it.

**Map.** The service chief decides. The options are A (do nothing new), B and C. The stakeholders include town callers, village callers, dispatchers, the seller, county taxpayers, and future village callers who have never heard of the ranking.

#### Step 4: weigh the reasons, then find the crux

State each reason in plain words first. The tradition's name is only a handle.

| Reason | What it sees here | What it can miss | Leans toward |
| --- | --- | --- | --- |
| Results (consequentialism) | B saves 30 more than A | Who pays for the gain | B |
| Duties and rights (deontology: some treatment is owed whatever the total) | Each caller has a claim not to be written off for living far away | How large a loss a duty is worth | A or C |
| Fair agreement (contractualism: could anyone reasonably reject the rule?) | Villagers can strongly object to falling from 40 to 25 per 100 | Weighing their complaint against the town's takes judgment | C |
| Care | Villagers far from help depend most on the service | It may favor whoever you can hear | C |
| Character (virtue ethics: what would a wise, honest chief do?) | Such a chief would not hide the trade inside a score | Exact numbers | Publish and review |

**Crux:** how much gain in the total can justify moving risk onto people who already fare worse?

Test it by changing one thing at a time. If villages fell only from 40 to 39, most of the objection would fade. If B saved 300 more instead of 30, the case for B would be much stronger. Those are morally relevant features. The brand of the software is not.

The old rule, "longest wait first", does not settle this either. Keeping it is itself a choice with a cost: 25 fewer expected survivors per 1,000 than C. **A rule cannot tell you which rule to adopt.**

#### Step 5: trace the incentives

The bonus counts only "priority 1" calls. A village call marked "priority 2" drops out of the score. The score can improve while village waits grow.

This is **Goodhart's law**: once a measure becomes a target, it stops measuring well. It needs no villain. The seller tunes the software, the chief meets the contract, the supervisor protects the renewal, and each may sincerely want to save lives. This is the lesson of *Many Hands, No Villain* (ch07.it04): **good intentions do not protect an institution from producing harm.**

#### Step 6: commit, object, reply

**Verdict.** Adopt C. Also count every serious call in the response-time score, have someone independent of the seller check the numbers, and publish town and village results separately.

**Nadia** should raise the problem now, in writing, with her supervisor, then a safety lead, then the county health board if ignored. Her loyalty is owed to the purpose of the service, and a quiet renewal would damage that purpose. Retaliation is a real risk, so she should keep records.

**Strongest objection.** "C gives up 5 expected lives per 1,000 compared with B. You are letting people die to make a table look fair."

**Reply.** The 5 are real and count heavily. But B gets them by cutting village survival from 40 to 25 per 100. C keeps villages near their old level and still saves 25 more than A.

**Moral remainder** (what is still lost after choosing well): 5 expected lives against B, and villagers still 2 per 100 below the old rule.

**What would change my mind:** if the waiting limit cost 50 lives per 1,000 and not 5, or if an independent check showed the village figures were wrong.

#### Step 7: audit yourself

**Favored lens.** If your first thought was "610 beats 580, done", you started with results. If it was "nobody may be ranked lower for where they live", you started with rights. Either can be a good start. Neither is a finished diagnosis. Rewrite the case from the seat of whoever loses under your verdict.

**Disanalogy.** The familiar comparison is a nurse sorting patients in an emergency room. Here the ranking never sees the patient, repeats the same tilt every night, and is invisible to those it ranks low. These differences raise the need for published results and a way to challenge them.

Compare two answers. "Adopt B, because 30 more lives, obviously" sounds confident. The verdict above is qualified, but it still commits, names its price and says what would reverse it. **The second shows more reasoning.**

### Faded Example

#### Case: the quieter alarm

Ben works for a maker of home smoke alarms. A software update will cut false alarms from cooking. Fewer annoyed owners will then disconnect their alarms.

Ben's lab burns suggest a catch: for slow, smouldering fires, the warning will more often come too late. The update still passes the official safety test, which uses only fast, flaming fires.

His team lead, Priya, hired him and once stood by him after a costly mistake. She asks him not to mention the catch: "We are saving lives here." The release note says "improved nuisance handling".

Yearly projections for 500,000 homes:

|  | Without update | With update |
| --- | --- | --- |
| Homes with alarms disconnected | 30,000 | 10,000 |
| Slow fires (100 per year) with a late warning, in connected homes | 5 in 100 | 12 in 100 |

About 1 home in 1,000 has a fire each year.

> [!question] Fill the missing steps  
> **Strip.** A change reduces one kind of error and increases another, and those who bear the risk are not told.
>
> **Sort.** Factual: the two projections. Value: whether trading late warnings for more connected alarms is acceptable. Loaded phrase: **(1) ______**.
>
> **Arithmetic.** Fires each year in homes that are now reconnected: **(2) ______**. Extra late warnings: **(3) ______**. Can you simply subtract one from the other? **(4) ______**
>
> **Rules.** Passing the test does not settle the matter because **(5) ______**.
>
> **Incentives.** The company is likely to notice **(6) ______** and unlikely to notice **(7) ______**.
>
> **Commit.** Ben's action, your verdict, its strongest objection, your reply, and what would change your mind: **(8) ______**.

> [!check]- Answer & Why
>
> 1. "Improved nuisance handling". "Improved" reports the gain and hides the loss.
> 2. $20{,}000 \times 1/1{,}000 = 20$ fires that now have a working alarm.
> 3. $12 - 5 = 7$ more late warnings. This treats the 100 slow fires as occurring in connected homes, as the table states.
> 4. No. Gaining a warning and receiving a late one are not the same size of change, and they fall on different households. The comparison favors the update only if you also judge how severe each change is.
> 5. There is a **rule gap**: the test never examines the kind of fire that got worse. Legal is not the same as ethical.
> 6. Fewer returns and complaints about false alarms. *Why:* these arrive quickly and are counted.
> 7. Late warnings in slow fires. *Why:* they are rare, hard to trace to an update, and nobody is assigned to count them.
> 8. **One defensible answer.** Ben puts his findings in writing to Priya, then the safety officer, then the certifier if ignored. **Verdict:** release soon, but not silently. Tell owners what changed, tell the certifier, and fund a slow-fire fix with a date. **Objection:** "Warnings will frighten people, and delay leaves homes unprotected." **Reply:** delay does cost something, roughly 1 or 2 fires a month without a working alarm, so the disclosure review should take weeks and not a year. Owners still have a claim to know what protects them while they sleep. **Change my mind:** if larger tests showed late warnings rising far more than 7 per 100, hold the update until it is fixed.
>
> **Audit.** Priya's kindness to Ben is a reason to speak to her first and respectfully. It is not a reason for silence.

### Boundary Conditions & Failure Modes

| Where it breaks | What it looks like | Repair |
| --- | --- | --- |
| Forced analogy | "This is just triage", and every difference is ignored | Name at least one disanalogy and test whether it changes the verdict |
| Missing decisive fact | The verdict flips on a number nobody has | Give both branches: "If X, then this; if not, that" |
| No time | An emergency allows seconds, not seven steps | Act on a rule agreed in advance, then review the rule afterward |
| Box-filling | Every step is written, but no crux appears | Ask which single change would flip your answer |
| Vague caution | "It depends" with no "on what" | Commit, and name the condition that would reverse you |
| Self-audit limits | Your blind spot also hides from your audit | Ask someone who leans on a different lens to challenge you |

**A caution about new technology.** A new tool can change speed, scale or reversibility, and those changes can matter a great deal. Whether some future technology will require wholly new principles is open to debate [Speculation]. The working rule is to test the existing reasons first and say exactly where they fail.

### Exit Check (Unassisted Problem & Transfer)

#### Problem 1: the warehouse floor

Rafa packs orders. A wrist tracker counts his items against a target of 120 an hour, and a screen ranks every packer by name. A countdown shows when the next truck leaves.

His manager, Dee, earns a bonus for on-time shipments and for days without a recorded injury. She brings the team water and truly likes them.

Clearing a jam safely means locking the belt first, which takes 90 seconds. The tracker keeps running. Rafa's line jams about 6 times a shift. With the truck due, Rafa reaches into the moving belt.

<!-- tapestry-visual:start id=ch08.it06.v1 -->
![A warehouse packer wearing a wrist tracker reaches into a jammed moving conveyor beside an unused lockout switch, while a manager watches a ranked screen and a countdown hangs above a waiting truck.](Attachments/ch08_it06_v1.jpg)
*One moment on the floor: tracker, ranking, countdown, manager and an unlocked belt.*
<!-- tapestry-visual:end id=ch08.it06.v1 -->

> [!question] Unassisted diagnosis  
> You run this site. Write a full diagnosis and your decision. No headings or hints are given.

> [!check]- Answer & Why  
> **Model answer.**
>
> **Pattern.** An institution rewards speed, and the risk of that speed falls on people with little power to refuse it. The wrist device is surface. Pay, rank and pressure are the structure.
>
> **Facts and values.** It is factual that the tracker runs during lockouts. Six lockouts take 9 minutes, or 18 items at 2 a minute. Whether that pressure *causes* the skipping is a factual question still to be checked. How much output may be traded for bodily safety is a value question.
>
> **Stakeholders.** Rafa, other packers (including slower, older or new ones), Dee, you, owners, customers, and future hires.
>
> **Lenses and crux.** Results: compare shipments with injuries and lost work. Rights: a worker's hand is not a fair price for a truck departure. Care: ranked, dependent workers cannot easily say no. Character: is this a workplace where a careful person looks like a poor worker? Crux: is Rafa's "choice" free when the safe act lowers his rank?
>
> **Incentives.** The tracker is a proxy for good work that counts safety as idleness. Dee's injury-free bonus rewards not *recording* injuries. Her kindness changes neither pull.
>
> **Verdict.** Stop the clock during jam clearing. Fit a guard that halts the belt automatically when opened. End the named public ranking. Pay managers for reporting near misses, not for an empty injury log. Keep the lockout rule, but do not answer this with discipline alone.
>
> **Objection and reply.** "Shipping slows, contracts are lost and these workers lose jobs." That risk is real. Measure it in a trial. But an output figure that depends on reaching into live belts was never safely available.
>
> **Remainder.** Some fast packers lose recognition they valued, and some trucks may leave later.
>
> **Change my mind.** On the ranking: good evidence that private rank alone, with jam time excluded, adds no unsafe shortcuts. The automatic guard would stay.
>
> **Audit.** If you only wrote "Rafa broke a rule", you let the rule stand in for the diagnosis. If you only wrote "protect workers", check what your plan costs them.

#### Problem 2: transfer

A farming town draws water from an underground store holding 1,200 units. Rain adds 10 units a year. Farms now pump 40. The options are to keep 40, cut to 22, or cut to 10. Many families borrowed money expecting 40, and the mayor faces election every 4 years. A councillor says, "It's like a family spending its own savings. Their money, their choice."

> [!question] Diagnose, decide and defend  
> Answer the councillor, give your verdict, and attack it yourself.

> [!check]- Answer & Why  
> **Arithmetic.** At 40, the store loses 30 a year and empties in $1{,}200 / 30 = 40$ years. At 22, it lasts $1{,}200 / 12 = 100$ years. At 10, use equals refill.
>
> **The analogy.** The disanalogy is ownership and consent. Much of the cost falls on children and unborn residents who did not agree and cannot vote. The loss may also be effectively irreversible on any human timescale.
>
> **Deep structure.** Benefits now, risks later. A mayor's 4-year term rewards delay. A high discount rate makes a distant dry town look small today, and part of that shrinking may be pure time preference: counting people less only because they live later.
>
> **A hard wrinkle.** Policy affects who gets born here, so some future residents may not be "worse off" than they would otherwise have been, since otherwise they would not exist. That is the non-identity problem. You can still argue that leaving a town without water is bad, or that whoever lives there will have rights.
>
> **One defensible verdict.** Cut toward 22 in announced steps, help indebted farms adjust, review refill data every few years, and move toward 10 if refill proves weaker or substitutes fail to appear.
>
> **Strongest objection.** "At 22 you still empty it. You have only picked later victims." This is largely right. The reply is that 100 years buys time to find other water while respecting present families' reasonable plans. Someone giving far more weight to future claims could defend 10.
>
> **Change my mind.** A much higher refill rate would support more pumping. Signs that a dry store would end the town with no alternative would push me to 10.
>
> **Audit.** If present hardship felt vivid and the year-100 residents felt abstract, write two sentences from one of them before settling.

### Retention Anchors

**Decision triggers**

| When you notice | Do this |
| --- | --- |
| "This technology is completely new" | Retell the case in plain roles, then hunt for disanalogies |
| "We just need better data" | Suppose the data is perfect and see whether the dispute remains |
| "The policy already says" | Ask whether the rule covers this, and whether it is the right rule |
| "Everyone here means well" | Trace what gets counted, rewarded and missed |
| Your answer feels instantly obvious | Argue from a second lens and from the loser's seat |

**Invariants**

- A verdict names its price, its strongest objection and what would reverse it.
- Doing nothing is an option with its own consequences.
- Choosing well can still leave someone wronged or worse off.

**Error traps**

- Sorting cases by their setting.
- Treating a total as the whole case, or a rule as the end of the argument.
- Treating sincerity as a safeguard.
- Hiding behind "it depends" without saying on what.

**The whole unit in one line:** find the pattern, find what differs, decide, and then try to show yourself wrong.
