## The Reorg That Moved Every Box and Changed Nothing

### Advance Organizer

A **reorg** (reorganization) redraws which teams exist and who reports to whom.

You have seen two related problems:

- **The Deal Both Firms Wanted and Nobody Signed:** something can be good for a firm and still bad for the person who has to approve it.
- **The VP Who Could Not Get a Server:** a title matters less than you might expect when you depend on someone you cannot easily replace.

A reorg combines both. One person can announce it, but many people have to *carry it out*, and each of them is affected differently.

**The problem this unit solves:** why a change that is logical, approved, and announced can still leave the work exactly as it was.

The companies below are invented teaching cases.

### Entry Prediction

Coldline repairs restaurant refrigerators. A repair takes 9 days on average. The chief operating officer (COO) blames slow handoffs between the Service department (technicians) and the Parts department, led by Dana.

The COO abolishes both departments and creates three regional teams. Each has a manager responsible for repair time, plus its own technicians and a new parts clerk. Dana becomes "Parts Advisor" with no staff. She is asked to teach the clerks the supplier codes, which only she knows well. Technicians must now log each job in a system before a part is ordered.

> [!question] Entry Prediction  
> Whose behavior will most decide whether repair time falls: (A) the COO, (B) the three regional managers, or (C) Dana and the technicians? What do you expect them to do? Commit to an answer before reading on.

> [!check]- Answer & Why  
> **C.** The COO can redraw the chart, and the managers can ask for results, but parts get ordered by the people doing the daily work. Dana holds knowledge the new design needs, and she has just lost her department. Technicians have gained a logging chore, and their old shortcut (text Dana) still works.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: six months later

Repair time is still 9 days. Every box on the chart has moved. Yet technicians still text Dana, because she answers with the right code and the new clerk often cannot. Dana helps with today's urgent job but never finds time to write the codes down or train anyone. Jobs get logged on Friday afternoons, after the parts have already been ordered.

#### Representational: two maps of the same company

```mermaid
flowchart TB
    subgraph chart["New chart: who reports to whom"]
        COO["COO"] --> RM["3 regional managers"]
        RM --> TECH["Technicians"]
        RM --> CLK["New parts clerks"]
    end
    subgraph work["Actual path: how a part gets ordered"]
        T2["Technician"] -->|"texts"| DANA["Dana: knows the codes"]
        DANA -->|"orders"| SUP["Supplier"]
    end
```

The top map changed. The bottom map did not.

Now list who gains and who loses. This is the first new idea, the **winners and losers of a change**: for each person, compare the new arrangement with *how things were before*, on three things. These are **budget** (money and staff they control), **status** (rank, standing, being the expert), and **workload**.

| Person | Budget | Status | Workload | Overall | Needed to do what? |
| --- | --- | --- | --- | --- | --- |
| Dana | Loses her team | Head becomes advisor | Adds training | Loses | Pass on the codes |
| Technicians | No change | No clear change | Adds logging | Lose | Log before ordering |
| Regional managers | Gain a team | Gain a title | More to manage | Probably gain | Enforce the process |
| Parts clerks | None | New role | New job | Unclear | Order correctly |

The last column is the second new idea, **dependence on implementers**. An **implementer** is someone whose own actions are required for the change to work. The design depends on them to the degree that nobody else can do their part and nobody can tell or act when they don't.

#### Abstract: the rule

A step in a redesign is **at risk** when all three are true:

1. **Needed:** the new design fails without this step.
2. **Loses:** the person doing it is worse off doing it the new way than the old way.
3. **Free to slip:** they are hard to replace or go around, and falling short is hard to see or carries little cost.

```mermaid
flowchart TD
    A{"Does the design need this step?"} -->|"No"| OK["Low concern"]
    A -->|"Yes"| B{"Is the doer worse off the new way?"}
    B -->|"No"| SK["Check skill and tools instead"]
    B -->|"Yes"| C{"Can the old way continue cheaply?"}
    C -->|"No"| HOLD["Likely to happen, though resented"]
    C -->|"Yes"| RISK["At risk: expect it to stall here"]
```

In one line: **work changes where doing it the new way beats carrying on as before, or where carrying on as before is no longer possible.**

#### Worked example: testers move into product teams

A software firm disbands its central testing group. Testers join product teams, and developers must now write the first tests of their own code. A reviewer checks that a test file exists.

**Step 1: Name the behavior that must change.** Developers must write tests that actually catch errors.  
*Why first:* "Better quality culture" cannot be observed. A specific action by a specific person can.

**Step 2: List winners and losers.** Product managers gain testers on their own team. The former test lead loses a team and standing. Developers gain workload.  
*Why:* the memo lists benefits to the firm, while people respond largely to what changes for them.

**Step 3: Find the implementers.** Developers, above all.  
*Why:* the test lead is upset, but developers write the tests. The loudest loser and the riskiest one can differ.

**Step 4: Compare the two ways, from the developer's side.** These are illustrative estimates in hours per week. A real test costs 3. A hollow test (a file that checks nothing important) costs 0.25. The reviewer catches a hollow test 1 time in 10, and being caught costs the equivalent of 4 hours.

$$
\text{cost of hollow} = 0.25 + (0.1 \times 4) = 0.65 \text{ hours}
$$

*Why:* 0.65 is far less than 3, so the fallback beats compliance.

**Step 5: Predict, specifically.** Test files will appear for nearly all work, and errors reaching customers will barely fall.  
*Why:* the reviewer checks a **proxy metric** (a stand-in measure: the file exists), so developers can satisfy the proxy without doing the work.

**Step 6: Ask what would change the prediction.** If reviewers read the tests and catch hollow ones 8 times in 10, the cost becomes $0.25 + (0.8 \times 4) = 3.45$ hours. That exceeds 3, so writing a real test is now the better choice. The reviewer's own workload rises, though, so run the same check on the reviewer.

#### Faded example: central appointment booking

A clinic group moves booking from each site's receptionist to one call center. Receptionists must write each doctor's booking preferences into a shared guide. Their weekly hours will be cut once the call center takes over.

- **Behavior that must change (given):** receptionists record accurate, complete preferences.
- **Winners and losers (given):** the finance director gains lower cost. Receptionists lose hours and their standing as the person who "knows the doctors."

> [!question] Your turn  
> Finish the analysis. Is this step needed, a loss, and free to slip? Where will the change stall, and what would you expect to see?

> [!check]- Answer & Why  
> **Needed:** yes, because call center staff cannot book correctly without the preferences. **Loses:** yes, since a complete guide helps make their own hours unnecessary. **Free to slip:** yes, because only the receptionist knows what was left out.
>
> Expect a guide that looks filled in but omits the exceptions ("Dr. Reyes never takes new patients after 3"), followed by wrong bookings and calls back to the sites. The evidence to look for is whether the gaps cluster in the knowledge that made receptionists hard to replace.

### First-Principles Mechanism & Misconceptions

#### Why this happens

A reporting line changes who can instruct, rate, and reward someone. By itself, it does not move knowledge, create time, shut down an old shortcut, or make effort visible.

The person at the top also usually cannot see each action (**information asymmetry**, where one side knows things the other does not). In that gap, each implementer weighs the new way against their fallback. Here the fallback works like a BATNA: the better it is for them, the less the request can move them.

No meeting or plot is required. Twenty technicians can each make the same small, sensible choice on their own.

#### Misconception 1: "Redraw the reporting lines and the work changes"

> [!question] Predict  
> Dana now formally reports to the Central regional manager. Does that manager now control the supplier knowledge?

> [!check]- Answer & Why  
> **Refute:** No. The manager can ask Dana to write it down but may be unable to judge whether what she writes is complete. Formal authority moved, while the dependence stayed where it was.
>
> **Repair:** Trace how one real task gets done, person by person. Then ask which links the new chart actually changes.

#### Misconception 2: "Resistance is mostly fear or poor communication"

> [!question] Predict  
> The COO holds more town halls explaining why regional teams serve customers better. Technicians understand and agree. Will they log jobs before ordering?

> [!check]- Answer & Why  
> **Refute:** Not necessarily. Agreeing that a change is good for the company does not remove the chore it adds to your day. A sound argument also does little for Dana if accepting it means accepting that her expertise no longer counts.
>
> **Repair:** Treat "they don't understand" as one explanation to test against a rival. Confusion predicts honest errors that fall with training. A personal loss predicts that people who *can* do the new step skip it, mainly where skipping is cheap.

#### Misconception 3: "If the company gains overall, there is no real conflict"

> [!question] Predict  
> Suppose the new design would save 100 staff hours a week in total while costing Dana her department. Does the large total settle Dana's objection?

> [!check]- Answer & Why  
> **Refute:** No. The total says nothing about who receives the hours saved and who bears the loss. Creating value and dividing it are separate questions.
>
> **Repair:** Score each needed person separately. A positive total can contain a large loss for exactly the person the design depends on.

#### Where the rule stops

- **Losers do not always let a change fail.** Pride in the work, loyalty, or a real chance of being caught can outweigh the loss. Treat your prediction as a forecast to check, with an evidence grade.
- **Winners can fail too.** Missing skill, broken tools, or honest confusion will stall a change that everyone wants.
- **Reorgs can work.** They are more likely to when the redesign also changes what implementers gain, what they can see, or whether the old way remains open.
- **Fear and communication still matter.** People may wrongly believe they will lose. Accurate information can correct that belief, but it cannot remove a real loss.

### Contrasting Cases

| Feature | A: chart changes, work doesn't | B: chart changes, work does | C: non-example |
| --- | --- | --- | --- |
| Change | Coldline regional teams | Same regional teams at another firm | New ordering software, same teams |
| Who loses | Dana, technicians | Parts lead, technicians | Hardly anyone: it saves time |
| Old way | Text Dana | Closed: supplier ships only against a logged job | Still open |
| Needed knowledge | Only in Dana's head | Already written down | Available |
| What you see | Logging after the fact | Grumbling, but jobs logged first | Eager users hit crashes, then give up |
| Diagnosis | Needed, loses, free to slip | Needed, loses, **not** free to slip | Tool failure |

B shows that losing is not enough to stall a change. C shows that stalling is not proof of anyone's resistance. In C, fix the software before looking for hidden motives.

Closing the old way also has limits. In B, technicians could log a job with careless details. A system can force an entry to exist more easily than it can force the entry to be good.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, state the three conditions that put a step at risk. Then explain why a new reporting line alone may change none of them.

> [!check]- Answer & Why  
> The step is **needed**, its doer is **worse off** the new way, and they are **free to slip** (hard to replace or go around, with shortfalls hard to see or penalize). A reporting line changes who may give instructions. It does not by itself transfer knowledge, reduce the doer's loss, close the old shortcut, or reveal what they actually do.

> [!question] 2. Discrimination  
> After a reorg, two teams are missing a new weekly report. Team X submits reports with many errors, and the errors shrink each week. Team Y submitted one flawless report during an audit and has sent thin ones ever since. The report is used to decide which team's budget gets cut. Diagnose each.

> [!check]- Answer & Why  
> **Team X** looks like a learning problem: they are trying, and errors fall with practice. **Team Y** has shown it *can* produce a good report, so lack of skill is a weak explanation. Full reporting may expose it to a budget cut, and thin reports are cheap outside audits. This is still an inference. A rival explanation is that Team Y became overloaded, which you could test by comparing its other work over the same weeks.

> [!question] 3. Novel transfer  
> A hospital memo reads: "Discharge coordination will be streamlined. Ward nurses will complete discharge plans by 11 a.m. The discharge office is dissolved, and its two planners join the bed management team. Faster discharge will free beds." Who gains, who loses, and where will this likely stall? Name one piece of evidence that would test your forecast.

> [!check]- Answer & Why  
> **Gains:** bed managers and patients waiting for beds, plus whoever is judged on bed availability.  
> **Losses:** ward nurses take on added work during a busy part of the day. The planners lose their own office and perhaps their standing.  
> **Likely stall:** the 11 a.m. plan. It is needed, it costs nurses time, and a rushed or late plan may carry little consequence for them. The planners' know-how (arranging home care or transport) may also fail to reach the wards. "Will be streamlined" is an agentless sentence that hides who does the added work.  
> **Test:** check whether plans are late or incomplete mainly on busy wards, and whether nurses there know how to fill them in. Skilled nurses skipping under load points to workload. Errors even on quiet wards point to training or tools. If nurses get time or help for the task, your forecast should change.

> [!question] 4. Spiral link  
> At Coldline, regional managers are now rated on average days to close a repair ticket. Using **When the Number Becomes the Job** and **The VP Who Could Not Get a Server**, predict one way the number could improve while customers wait just as long, and explain why managers might take that route.

> [!check]- Answer & Why  
> Managers could close a ticket after a temporary fix and open a new one when the part arrives. Average days per ticket falls while the fridge stays broken just as long. They are held to a number that depends on Dana's knowledge, which they do not control, so changing how tickets are counted is easier than changing how parts arrive. Being a winner on title and status does not guarantee that someone will carry out the change as intended. Checking total days from the first call to a working fridge would expose the gap.

### Retention Anchors

**Primitives**

- **Winners and losers of a change:** compare each person's budget, status, and workload with what they had before.
- **Dependence on implementers:** the design needs particular people to act, and may not be able to replace, bypass, or check them.

**Causal edges**

- Needed step + personal loss + cheap old way → expect the step to stall.
- Unchanged knowledge and shortcuts → the old path of work survives the new chart.
- Weak check on a stand-in measure → the measure is met while the goal is missed.

**Refuted**

- "New reporting lines mean new behavior." Trace the actual work.
- "Resistance is mainly fear or bad communication." Test for real losses as well.
- "A gain for the company is a gain for everyone needed." Score each person.

**Five questions to carry:** What must be done differently? By whom? What do they gain or lose? Can the old way continue? What evidence would show I am wrong?

**Next:** you have found where a change is likely to stall. The next unit looks at the different choices open to people who are losing from it.
