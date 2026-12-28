## Tracing a Delegation Chain

### Advance Organizer

**Goal.** Given a failure you have never seen, map who handed the job to whom, find the link where it went most wrong, and propose a fix that suits that kind of problem.

**What you already have**

- **Police patrols and fire alarms:** an overseer can check for problems directly, or let affected people raise the alarm.
- **Many bosses, more slack:** an agent with several principals who disagree has more room to choose whom to satisfy.
- **Discretion at the counter:** overloaded frontline workers invent shortcuts, and those shortcuts become the policy people actually receive.

**Two plain words used here.** A **link** is one handoff from a principal (who asks) to an agent (who acts). A **remedy** is a change meant to close the gap between what was asked and what was done.

**When to use this procedure.** Use it when a goal or a rule was adopted but the results fell short, and the work passed through several hands.

> [!question] Entry Prediction  
> In the early 1990s, Uganda's national government sent money to primary schools through district governments. Of every 100 shillings meant for schools, only about 13 arrived, on average.
>
> A reformer proposes sending more auditors (inspectors who check accounts) from the capital. A rival proposes printing, in newspapers, how much money was sent to each district.
>
> Which would you try first? Where could the auditor plan fail?

> [!check]- Answer & Why  
> Printing the amounts is a strong first move. Parents and head teachers lose if the money vanishes, and they are on the spot. What they lacked was the figure to compare against.
>
> Auditors could work, but each one is a new agent. An auditor may visit rarely, be misled, or be paid to look away. Adding a checker adds a link, and that link can fail too.
>
> If you chose auditors, keep your reason in mind and test it with the question "who acts on what the auditor finds?"

### Conceptual Why + Worked Example

#### The idea behind the steps

Public work is passed down. Voters choose lawmakers and executives. Those officials direct ministries or agencies. Managers direct frontline workers. Each receiver becomes the principal of the next person down.

This sequence of handoffs is a **delegation chain**. Instructions travel down it, and information about results is supposed to travel back up.

A failure usually *shows* at the bottom: an empty classroom, a long queue. It may have *started* higher up. The **weakest link** is the handoff whose repair would change the outcome most. You find it by asking two things:

1. Where do "what was asked" and "what was delivered" differ most?
2. If only that link had worked, would the result have been much better?

Then you do **gap-to-remedy matching**: name the type of gap before choosing the fix. A fix for hidden slack does nothing for a worker who lacks the hours to do the job.

#### The five steps

| Step | Do this | Why it matters |
| --- | --- | --- |
| 1. Draw | List the links from voters to frontline, as they really operate | A constitution or organization chart shows formal authority, which may differ from who actually controls money and punishment |
| 2. Compare | At each link, note what was asked, what was delivered, and what the principal could see | Stops you blaming whoever is most visible |
| 3. Locate | Pick the weakest link using both questions above | Effort goes where it changes results |
| 4. Type | Diagnose the kind of gap | Different causes need different fixes |
| 5. Match | Choose a remedy, name who will run it, and name a likely side effect | A remedy is itself delegated |

#### Worked example: Uganda's school grants

The money was a **capitation grant**: a set sum per pupil, meant for running costs other than salaries.

**Step 1. Draw.**

```mermaid
flowchart TD
    V["Voters"] -->|"choose"| G["President and Parliament"]
    G -->|"budget and rules"| M["National ministries"]
    M -->|"grant released: 100"| D["District officials"]
    D -->|"about 13 arrives, 1991-95"| S["Head teacher"]
    S -->|"spends on the school"| P["Pupils"]
    N["Newspaper lists amounts sent"] -.->|"information"| S
    S -.->|"parents and heads can challenge"| D
```

*Why:* drawing the money's actual route exposes a middle layer that a "government funds schools" summary hides. The top of the diagram is simplified.

**Step 2. Compare.** Surveys of schools found that between 1991 and 1995 the average school got just 13 percent of its grant. Local officials and politicians kept most of the rest. [ideas.repec.org](https://ideas.repec.org/a/oup/qjecon/v119y2004i2p679-705..html)

*Why:* comparing what left the center with what reached schools turns a vague complaint ("schools are poor") into a gap of about 87 in every 100.

**Step 3. Locate.** The widest gap sits between the district and the school. Had only that handoff worked, schools would have had their money.

*Why:* teachers may look like the failure when classrooms lack books, but they could not spend money that never came.

**Step 4. Type.** District officials had different goals from the center, and neither the center nor the schools were effectively watching the handoff. This is **hidden slack** (moral hazard: actions taken after being trusted with a task, out of the principal's sight).

*Why:* check the ignorance explanation first. Schools did lack information about their share. But officials who diverted funds were not making an honest mistake about where the money belonged. Incentives explain the diversion; schools' ignorance helped it continue.

**Step 5. Match.** The government started printing the monthly grant transfers to districts in newspapers. This equipped schools to sound a fire alarm. In a repeat survey, the average school received 80 percent of its yearly entitlement in 2001. [documents1.worldbank.org](https://documents1.worldbank.org/curated/en/883011468777296898/text/WPS3239.txt)

**Side effect.** The benefit was uneven. Schools closer to a newspaper outlet saw bigger drops in diversion, so information remedies can leave remote or poorly connected people behind. [documents1.worldbank.org](https://documents1.worldbank.org/curated/en/883011468777296898/text/WPS3239.txt)

**How sure can we be?** A before-and-after jump can have other causes, since other policies changed in the late 1990s. The comparison by distance to newspapers helps separate out the campaign. A later re-analysis supported the finding on diverted money, but not the claim that pupils learned more. [iiep.unesco.org](https://etico.iiep.unesco.org/en/information-reduces-corruption-and-improves-enrolment-not-schooling-replication-study-newspaper)

### Matching Gaps to Remedies

Use this to carry out Step 4. A case can have more than one gap.

```mermaid
flowchart TD
    A["Weakest link located"] --> B{"Can this agent do the job as given?"}
    B -->|"No: too few hours or funds"| C["Overload"]
    B -->|"No: lacks skill or commitment"| H["Wrong hire"]
    B -->|"Yes"| D{"Do the bosses' orders agree?"}
    D -->|"No"| E["Conflicting principals"]
    D -->|"Yes"| F{"What can the principal see?"}
    F -->|"Little"| I["Hidden slack"]
    F -->|"Mainly a score"| J["Gamed measure"]
    F -->|"The actual conduct"| K{"Does the supervisor act?"}
    K -->|"No"| L["Broken enforcer"]
    K -->|"Yes, but limited powers"| R["Open drift"]
```

| Gap type | Remedy that fits | Likely side effect |
| --- | --- | --- |
| Overload | Add staff or money, or narrow the task and set priorities openly | Higher cost, or some people openly served later |
| Wrong hire | Screen before hiring: skill tests, record checks, trial periods | Slower hiring; good candidates screened out |
| Conflicting principals | Have the principals settle which goal comes first | The losing side may block or reopen the deal |
| Hidden slack | Patrols, random audits, fire alarms | Paperwork; defensive, by-the-book behavior |
| Gamed measure | Paired measures, random audits, qualitative review | Costlier and slower to judge performance |
| Broken enforcer | Move the power to verify and punish to someone with a stake | Turf fights; the new enforcer may have biases |
| Open drift | Set procedures in advance, or give the overseer stronger powers to correct | Less room to adapt to unusual cases |

**The trap to refute: "More monitoring fixes every delegation problem."** Monitoring supplies information. It does not supply hours, settle a quarrel between bosses, or make a reluctant supervisor punish anyone.

### Faded Example: Absent Nurses in Rajasthan

In rural Udaipur, India, government nurses were often missing from village clinics. The district health administration and a non-governmental organization (NGO, a private non-profit group) tried monitoring.

**Step 1. Draw (done for you).** Voters → state government → district health administration → doctors at the supervising health center → nurses → villagers.

**Step 2. Compare (done for you).**

- The NGO logged attendance using date-and-time stamping machines protected by passwords. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC2826809)
- Nurses absent too often faced pay cuts, then suspension for a repeat month. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC2826809)
- At first attendance improved sharply. In one group of clinics, monitored nurses were present about 60 percent of the time in late 2006, compared with under 30 percent without monitoring. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC2826809)
- Later, supervisors let more days be marked "exempt" (excused). After a year and a half the scheme had no effect at all. [econpapers.repec.org](https://econpapers.repec.org/RePEc:tpr:jeurec:v:6:y:2008:i:2-3:p:487-500)
- The supervising center was able to check excuses but did not. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC2826809)
- Health officials felt little pressure from voters, and villagers' use of the clinics stayed flat even while nurses were showing up. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC2826809)

> [!question] Your turn: Steps 3 to 5  
> **Step 3.** Which link is weakest, and why is it not simply "the nurses"?
>
> **Step 4.** What type of gap is it?
>
> **Step 5.** Propose a remedy, say who runs it, and name one side effect. Would a second stamping machine help?

> [!check]- Answer & Why  
> **Step 3.** The weakest link is between the health administration (including the supervising doctors) and the nurses, on the *supervisor's* side. Nurses were absent, but they responded when penalties were real. Repairing enforcement would likely have changed the result.
>
> **Step 4.** **Broken enforcer**, sitting on top of hidden slack. The machines reduced the hiding, but excuses removed the consequence.
>
> **Step 5.** One reasonable remedy: require excused days to be verified by an office above the supervising center, with random checks, and report the results to a body that includes villagers. **Side effects:** real field duties may be wrongly refused, paperwork grows, and nurses may resist or leave.
>
> This is **[Inference]**: the study did not test that remedy. A village alarm could also be weak, because people who have stopped using a clinic have little reason to report its closure.
>
> A second machine would not help. It records absence again without changing who forgives it.

### Boundary Conditions & Failure Modes

**The top principal does not want it fixed.** Ask the survival question: what must leaders do to keep office? If diverted money rewards people whose support they need, a technically good remedy may never be adopted or enforced.

**The failure is not mainly about delegation.** If veto players block a law, you have an adoption failure. If a policy is delivered faithfully and still backfires, the design may be wrong. Tracing handoffs will not repair either.

**The "chain" is really a web.** A president and a legislature may both direct one agency. Courts may overrule it. Separately elected regional governments are not simply agents of the national one, and may hold their own vetoes. Draw every principal.

**Several links are weak.** Fix the one that other fixes depend on. Publishing figures achieves little if nobody can act on them.

**The private-firm shortcut.** "Tie the manager's pay to one number" ignores that public agencies often answer to several principals with different aims. A single number invites gaming.

**The remedy creates a new gap.** Run Step 5 again on your own fix: who carries it out, what do they want, and what can you see them do?

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: waiting lists for veterans  
> In 2014, investigators examined the Phoenix hospital system of the US Department of Veterans Affairs (VA), the agency that provides health care to former soldiers. Staff were working to a goal of scheduling within 14 days. Investigators found that scheduling had been manipulated to make the facility appear to meet its quality targets, while many veterans waited months.  
> [vaoig](https://www.vaoig.gov/sites/default/files/reports/2017-05/VAOIG-14-02890-110.pdf)[psnet.ahrq.gov](https://psnet.ahrq.gov/issue/review-alleged-patient-deaths-patient-wait-times-and-scheduling-practices-phoenix-va-health)  
> A proposed fix is a new daily dashboard of reported wait times, sent to headquarters.
>
> Run all five steps. Judge the proposal.

> [!check]- Answer & Why  
> **1. Draw:** voters → Congress and President → VA headquarters → regional managers → Phoenix leadership → scheduling staff → veterans.
>
> **2. Compare:** headquarters asked for timely care. It received good-looking figures. It could mainly see the reported number, not the veteran's actual wait.
>
> **3. Locate:** the handoff from higher management to the facility and its schedulers, especially the report travelling back up. If waits had been recorded truthfully, the shortage of timely care would have been visible and open to action.
>
> **4. Type:** **gamed measure**. A target with pressure behind it pushed staff to change the record (Goodhart's Law). Overload is a likely second gap to check, by comparing appointment requests with available clinician hours.
>
> **5. Match:** pair the reported wait with independent random checks, such as asking veterans when they first requested care. Review unmet demand openly, and add capacity where it falls short. Stop rewarding the self-reported figure alone. **Side effects:** audits cost time and money, and reported performance may look much worse at first.
>
> **The proposal fails:** a daily dashboard repeats the same corrupted number more often.

> [!question] Transfer: Northmarsh disability benefits (a fictional case)  
> Northmarsh Province has an elected assembly. Its budget committee tells the benefits agency to stop improper payments. Its social affairs committee tells it to approve eligible people quickly. The agency requires a decision within 30 days.
>
> Each of 10 caseworkers receives 80 new files a month and has 160 working hours. A full check takes 3 hours.
>
> The agency reports that 90% of files are decided on time. A random review of 40 denials finds that 18 cited a "missing document" although nobody had contacted the applicant.
>
> The assembly proposes software that tracks every caseworker's activity. Diagnose the failure and propose a better remedy.

> [!check]- Answer & Why  
> **Chain:** voters → assembly and its two committees → agency head → supervisors → caseworkers → applicants.
>
> **The arithmetic:** 80 files × 3 hours = 240 hours needed, against 160 available. A caseworker can fully check 53 files, leaving 27 of 80 (about one third) without a full check.
>
> **Weakest link:** the handoff from the assembly and agency head to caseworkers. The symptom appears at the counter, but the impossible workload and clashing orders come from above.
>
> **Type:** **overload** plus **conflicting principals**, with quick denials as a coping routine. In the review, 18 of 40 (45%) of denials show the shortcut.
>
> **Remedy:** match hours to work. All 800 files need 2,400 hours, which is 15 caseworkers, so 5 more than now. The assembly should also state how to trade speed against accuracy, and the agency should pair the on-time rate with random reviews of denials and approvals. If money is not available, set an open triage rule (which files get checked first and how thoroughly).
>
> **Side effects:** hiring costs money and new staff need screening and training. Lighter checks could let more improper claims through. Longer deadlines would delay eligible people.
>
> **Why tracking software is a poor fit:** it adds no hours. It may increase pressure to look busy and close files, which could produce more hasty denials.

### Retention Anchors

**Decision triggers**

- "The frontline failed." → Draw the whole chain before blaming anyone.
- "They just didn't know." → Test ignorance against incentives.
- "Let's monitor more." → Ask what is missing: information, hours, agreement, or enforcement.
- "The law says they are in charge." → Check who really controls money, jobs, and punishment.

**Invariants**

- The place where failure shows may differ from the place where it starts.
- Type the gap before choosing the remedy.
- Every remedy needs someone to run it and will carry a likely side effect.

**Common error traps**

- Picking the link nearest the victim by habit.
- Treating a reported score as the result itself.
- Adding a checker without asking who acts on the findings.
- Managing a public agency as if it had one boss and one number.

**The one-line version:** *Draw, compare, locate, type, match, then ask what your fix might break.*
