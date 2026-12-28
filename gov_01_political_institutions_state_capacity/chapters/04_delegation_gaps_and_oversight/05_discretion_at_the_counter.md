## Discretion at the Counter

### Advance Organizer

You have been following the gap between those who give orders (**principals**) and those who carry them out (**agents**). This unit goes to the last step, where a frontline worker meets a citizen.

Three ideas carry over:

- **Who actually delivers:** a policy reaches people only when someone, often a frontline worker, does something for them or to them.
- **What you don't measure withers:** when some tasks are counted and others are not, effort drifts toward the counted ones.
- **Wrong hire or hidden slack:** an agent can disappoint because the wrong person was chosen (adverse selection) or because unwatched effort slips (moral hazard).

**The new problem:** a well-chosen, hard-working agent can still fail to deliver the rule, because there is not enough time to do all of it.

> [!question] Entry Prediction  
> A state changes welfare rules so that recipients who take jobs can keep more of their pay. Agencies promote the change. Each caseworker handles about 200 families, and the only required face-to-face meeting is a yearly eligibility re-check.
>
> What will most recipients hear about the new rule at that meeting?
>
> - A. A clear explanation, because it is now official policy
> - B. A brief but consistent mention
> - C. Little or nothing

> [!check]- Answer & Why  
> **C.** This happened under California's Work Pays reform in the 1990s. Researchers found that welfare caseworkers were hardly mentioning the new rules.  
> [escholarship](https://escholarship.org/content/qt7sr415gg/qt7sr415gg.pdf?t=krnoos)  
> A rule about *keeping more pay* can change behavior only if people know about it. Telling them took time at a meeting already filled with required paperwork.

---

### Intuition to Formalism

#### Concrete: the five-minute interview

The reform allowed recipients to keep more earned income while remaining eligible for benefits. At the counter, the fieldwork found: [escholarship](https://escholarship.org/content/qt7sr415gg/qt7sr415gg.pdf?t=krnoos)

- Caseloads were typically 200 or more per worker. [escholarship](https://escholarship.org/content/qt7sr415gg/qt7sr415gg.pdf?t=krnoos)
- Researchers often watched six or seven yearly re-check interviews back to back, none longer than five minutes. [escholarship](https://escholarship.org/content/qt7sr415gg/qt7sr415gg.pdf?t=krnoos)
- Workers tended to finish the work they were evaluated on, which here centered on paperwork. [escholarship](https://escholarship.org/content/qt7sr415gg/qt7sr415gg.pdf?t=krnoos)
- Even after five years of promotion, the information never became part of ordinary worker-client conversation. [escholarship](https://escholarship.org/content/qt7sr415gg/qt7sr415gg.pdf?t=krnoos)

<!-- tapestry-visual:start id=ch04.it05.v1 -->
![A busy caseworker processes checked forms while a queue waits and a stack of work incentive leaflets sits untouched.](Attachments/ch04_it05_v1.jpg)
*When time runs out, the checked task stays in the worker's hands and the unchecked one slides to the edge.*
<!-- tapestry-visual:end id=ch04.it05.v1 -->

In the picture, the **long queue** and **limited time** press on the worker, while the **full rulebook** asks for more than fits. **Checked paperwork** gets done. The **untouched incentive leaflets** are the reform.

#### Representational: a worked time budget

The numbers below are invented to show the logic. Dana has **360 minutes** and **24 clients** today.

| Task per client | Minutes | Checked by supervisor? |
| --- | --- | --- |
| Verify eligibility documents | 13 | Yes, files are audited |
| Explain the work incentive | 8 | No |

**Step 1. What does the rulebook demand?**  
$24 \times (13 + 8) = 504$ minutes.  
*Why:* start with the policy as written, so you have something to compare against.

**Step 2. Is there a shortfall?**  
$504 - 360 = 144$ minutes.  
*Why:* a shortfall means something must give, however much Dana cares.

**Step 3. Which task is protected?**  
Verification: $24 \times 13 = 312$ minutes.  
*Why:* a missing document shows up in an audit. A missing conversation leaves no trace.

**Step 4. What is left?**  
$360 - 312 = 48$ minutes, enough for $48 \div 8 = 6$ explanations.

**Step 5. What do citizens receive?**  
Only 6 of 24 clients, or 25%, hear about the incentive. Probably these are the ones who ask, or whose cases are quick.  
*Why:* Dana needs some way to pick, and the easiest way tends to become a habit.

The law says *everyone is told*. The office delivers *a quarter are told*.

#### Your turn: a faded example

> [!question] Finish Steps 3 to 5  
> An employment advisor has **320 minutes** and **16 job seekers**. For each, the rules require checking the job-search log (10 minutes, audited) and writing a personal job plan (20 minutes; audits check only that a plan is on file).
>
> Steps 1 and 2 are done: the rules demand $16 \times 30 = 480$ minutes, a shortfall of 160.
>
> Which part is protected, what routine do you expect, and what do job seekers receive?

> [!check]- Answer & Why  
> **Protected:** the log check, at $16 \times 10 = 160$ minutes. A plan *existing* is also protected.
>
> **Remaining:** 160 minutes, or 10 per person, half of what a real plan needs.
>
> **Likely routine:** a copy-and-paste plan with a few details changed, perhaps with real effort saved for a few people.
>
> **Received:** every file holds a plan, but many job seekers get no real planning. The audit sees 100% compliance because it checks the document, not the help.

#### Abstract: the rule that survives

For $n$ clients, $t$ minutes per client under the written rules, and $T$ available minutes:

$$
\text{shortfall} = n \times t - T
$$

**If the shortfall is positive, the rules cannot all be carried out as written. The worker's habits then decide what gets done, how well, and for whom.**

Three terms name what you just saw:

- **Street-level discretion:** the room frontline workers have, in practice, to decide how a rule applies to the person in front of them and how much effort that person gets.
- **Coping routines:** repeatable shortcuts workers use to get through more demand than they can fully serve.
- **Policy as delivered:** what citizens actually receive, as opposed to what the written policy promises.

The political scientist Michael Lipsky called such workers *street-level bureaucrats* and argued that policy is enacted through what they do. [escholarship](https://escholarship.org/content/qt7sr415gg/qt7sr415gg.pdf?t=krnoos)

---

### First-Principles Mechanism & Misconceptions

#### Why written rules cannot remove the choice

1. **Cases vary.** Someone must decide whether this late form has a good excuse.
2. **Watching is costly.** Supervisors cannot sit in on every conversation. This is information asymmetry: the worker knows what happened and the supervisor mostly sees the file.
3. **Time is finite.** Adding a rule without adding hours or removing a task adds another thing to ration.

```mermaid
flowchart TD
    A["Written rules times caseload"] --> B{"More time needed than available?"}
    H["Worker hours"] --> B
    B -- "No" --> C["Full rule is possible"]
    B -- "Yes" --> D["Something must give"]
    M["What supervisors check"] --> E["Coping routines"]
    D --> E
    E --> F["Policy as delivered"]
    F --> G["Checked items still look fine"]
    G --> I["Gap stays hidden from supervisors"]
```

This street-level room differs from the **discretion zone** you met earlier. That described how far an agency can move before its principals act. This concerns what one worker does with one person.

#### Common shapes of coping

| What is rationed | Routine | Effect on the citizen |
| --- | --- | --- |
| Access | Cap the daily queue; send people away to return | Some never reach the service |
| Attention | Replace conversation with a script or signature | People are processed but not informed |
| Effort by person | Spend more on easy or insistent cases | Equal rules, unequal help |

The third row can become **cream-skimming**: favoring the people who are easiest to count as successes.

#### Misconception: "Frontline staff simply apply the written rules"

**Predict.**

> [!question] Would more information fix it?  
> A manager says: "Workers didn't mention Work Pays because they didn't understand it. Send better materials and the problem is solved." What would you expect if she were right, and what would count against her?

> [!check]- Answer & Why  
> If ignorance were the whole cause, workers who learned the rule should start explaining it. This is the **information test**.
>
> The campaign's materials did raise workers' knowledge after several years, yet they worked best in particular settings, such as where specialized staff had the job of discussing them. Knowing a rule does not create the minutes to explain it. [escholarship](https://escholarship.org/content/qt7sr415gg/qt7sr415gg.pdf?t=krnoos)

**Refute.** The written reform existed and was promoted, but it largely failed to reach the conversation. The text of a law did not settle what people received.

A second observation points the same way. A pilot caseworker in a related job-placement program had about 70 cases and made regular follow-up calls to clients. Nine months later, her caseload was above 200 and her daily work had returned to the old pattern. Same person, different time budget. This is one observed case, so treat it as suggestive rather than proof. [escholarship](https://escholarship.org/content/qt7sr415gg/qt7sr415gg.pdf?t=krnoos)

**Repair.** The written rule is an *input*. What comes out depends on time, checks, judgment and habit.

This is also why customer-service training borrowed from business is unlikely to be enough by itself. A friendlier attitude does not add hours.

#### Boundary conditions

- **Weaker pressure:** with enough time, rationing is unnecessary. Discretion still exists.
- **Little room to choose:** if a payment is calculated and sent with no worker action, there is little to ration at that step.
- **Not always stingier:** discretion can be lenient. Staff handling appeals sometimes overlooked a late form, often for first-time offenders. [escholarship](https://escholarship.org/content/qt7sr415gg/qt7sr415gg.pdf?t=krnoos)
- **Not only workload:** office culture and supervision also matter. The California evidence is fieldwork in four counties, so take the mechanism from it, not a universal size of effect.

---

### Contrasting Cases

| Case | Time pressure | What happens | Diagnosis |
| --- | --- | --- | --- |
| **A. Welfare re-check** (California) | High | Paperwork done, work incentive rarely raised | Coping: attention is rationed |
| **B. Registry office** (hypothetical) | High | Only 40 tickets given out each morning | Coping: access is rationed |
| **C. Appeals desk** (California) | Low | Time to explain rules and resolve cases informally | Discretion, but not overload coping |
| **D. Light caseload** (hypothetical) | Low | Worker skips explanations to leave early | **Non-example:** hidden slack |

Cases A and D can look identical to a client: nobody explained the rule. The causes differ.

**A useful test:** imagine a diligent worker who fully supports the policy in that same seat. If she would *still* have to drop something, suspect coping under overload. If she could easily do it all, look at slack or at who was hired.

---

### Exit Check

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Explain how a detailed, well-written rule can still produce something different at the counter. Include all three new terms.

> [!check]- Answer & Why  
> Frontline workers have **street-level discretion**: cases vary, watching is costly and time is limited. When demand exceeds time, they develop **coping routines** that protect some tasks, often the checked ones, and shrink others. The result is **policy as delivered**, which can differ from the written rule.
>
> Extra detail does not help if it only adds tasks to the same hours.

> [!question] 2. Discrimination  
> Which of these is mainly a coping routine?
>
> - (i) A nurse with 60 patients and time to counsel only 20 gives the rest a leaflet.
> - (ii) A clerk with a short queue backdates visits he never made.
> - (iii) A legislature formally lowers the income limit for a benefit.

> [!check]- Answer & Why  
> **(i).** Demand exceeds time, and the leaflet is a repeatable way to stretch it.
>
> (ii) is falsification, and the short queue gives no overload explanation. (iii) changes the written rule itself, though workers will then apply it with their own discretion.

> [!question] 3. Novel transfer  
> A city requires building inspectors to add a 30-minute fire-safety talk with residents at every visit. No staff are added. An inspector has 420 minutes for 8 sites. Each code check takes 40 minutes and is audited. The talk is not checked.
>
> Calculate the shortfall and predict the policy as delivered.

> [!check]- Answer & Why  
> Required: $8 \times (40 + 30) = 560$ minutes. Shortfall: $560 - 420 = 140$.
>
> Code checks take 320 minutes, leaving 100. That covers 3 full talks, with 10 minutes spare.
>
> **Prediction:** if inspectors protect the audited check, at most 3 of 8 sites get a full talk, or talks are shortened so more sites get something. Residents receive much less than "a talk at every visit."
>
> The calculation shows that something must give. Which routine appears is a prediction you would check by observing visits.

> [!question] 4. Spiral link: what you don't measure withers  
> The city responds by requiring a "talk completed" box on every report and targets 100%. What happens? What would reveal it?

> [!check]- Answer & Why  
> The talk becomes partly measured: its **occurrence** is counted, its **content** is not. With 100 minutes for 8 sites, each talk can average at most 12.5 minutes if code checks stay intact. Expect every box ticked and talks cut short, possibly to a single sentence. That is gaming.
>
> A **random audit** that asks residents what they were told, or a **qualitative review** of visits, could reveal it. Neither creates time. Enforcing the full talk without more hours or fewer tasks would push the squeeze onto code checks or the number of sites visited.

---

### Retention Anchors

**Primitives**

- **Street-level discretion:** practical room to decide at the point of contact.
- **Coping routine:** a repeatable way to ration under more demand than time allows.
- **Policy as delivered:** what the citizen actually gets.

**Causal edges**

- Demand above available time → something is cut or thinned
- Checked tasks → tend to be protected
- Unchecked quality → tends to wither
- Repeated shortcuts → become the policy people experience
- Measuring only occurrence → boxes ticked without substance

**Refuted misconceptions**

- "Staff just apply the rules." Rules pass through time limits, checks and judgment.
- "They failed to deliver, so they didn't know the rule." Run the information test.
- "Every shortcut is laziness." Ask whether a diligent worker could have done it all.

**Diagnostic question:** *What must this worker do, how much time is there, what gets checked, and what will quietly give?*
