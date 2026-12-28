## Spoils or Merit

### Advance Organizer

**Where you are.** Chapter 5 asks whether a government can do what it has decided to do. This unit starts with the people doing the work: **who gets the job, and who can take it away?**

**Two refreshers.**

- *Who Actually Delivers:* a policy reaches people through agencies and frontline workers, so their choices shape the policy as delivered.
- *Wrong Hire or Hidden Slack:* **adverse selection** means picking the wrong agent because you can't see their qualities beforehand, while **moral hazard** means the agent's hidden behavior changes after hiring.

**Problem solved.** You will be able to predict what a hiring or firing rule does to **skill**, **loyalty** and **institutional memory** (the know-how about past cases, exceptions and fixes that an organization holds, often in its long-serving people).

> [!question] Entry Prediction  
> A benefits office has 10 caseworkers, most with years on the job. A new governor wins on a promise to shorten waiting times. She replaces 8 of the 10 with eager campaign volunteers who believe in her plan.
>
> Six months later, are waits shorter or longer? What one fact would you most want to know?

> [!check]- Answer & Why  
> **Most likely longer**, at least for a while. The volunteers may *want* shorter waits more than anyone, but wanting a result and knowing how to produce it are different things.
>
> Useful facts include whether the newcomers already had relevant skills, and whether the departing workers' know-how was written down. If both are true, the damage could be small.

---

### Concrete-to-Abstract Model

#### The case: an office after an election (constructed example)

Each week **360** applications arrive.

|  | Before the election | Just after |
| --- | --- | --- |
| Experienced workers | 10, clearing 40 each | 2, clearing 40 each |
| New workers | none | 8, clearing 20 each |
| Files cleared per week | $10 \times 40 = 400$ | $(2 \times 40) + (8 \times 20) = 240$ |
| Backlog | not growing | grows by $360 - 240 = 120$ a week |

After 10 weeks, **1,200 files** are waiting. Nobody opposed the governor's goal, and the rulebook is still on the shelf. What left was the practiced knowledge of how to use it: which employer's pay slips are confusing, which computer field drops data, which unusual cases need a second look.

#### Three terms

- A **patronage appointment** is a job given for political support or personal connection, usually held only while the patron wants you there. A **spoils system** fills many government jobs this way, as prizes for winning.
- **Merit recruitment** fills a job through open competition on job-relevant ability, such as an exam or a work test.
- **Tenure protection** means a worker can be removed only for stated reasons, such as misconduct or poor performance, through a set procedure. It is not a guaranteed job for life.

#### Two separate doors

One rule governs the way **in**, another the way **out**. You can change either one without the other.

|  | Removable at will | Removable only for cause |
| --- | --- | --- |
| **Patron chooses** | Classic spoils: loyal, exposed, high turnover | Protected loyalists: one party's picks stay after it loses |
| **Open competition** | Screened for skill, but exposed to pressure | Classic career civil service: screened and protected |

```mermaid
flowchart TD
    IN["Way IN: patron choice or open competition"] --> SKILL["Skill of new hires"]
    IN --> OWE["Whom the worker feels they owe"]
    OUT["Way OUT: at will or only for cause"] --> OWE
    OUT --> TURN["Turnover after elections"]
    OUT --> COST["Cost of removing a slacker or resister"]
    TURN --> MEM["Institutional memory"]
    OWE --> NEWS["Willingness to report bad news"]
    COST --> ROOM["Room for slack or drift"]
    SKILL --> DEL["Policy as delivered"]
    MEM --> DEL
    NEWS --> DEL
    ROOM --> DEL
```

**The invariant:** to predict how a public worker will behave, ask *what got them in* and *what could get them thrown out*. The second is the **survival question** applied to a single job.

---

#### The US turn, from 1883

For much of the 1800s, winning politicians rewarded party loyalists with government jobs. In 1881 President James Garfield was assassinated by Charles Guiteau, who was motivated partly by a belief that Garfield owed him an appointment. Reformers used the killing to push for change. [benny.aeaweb.org](https://benny.aeaweb.org/research/state-capacity-gilded-age)

The **Pendleton Act** of 1883 required competitive exams for covered jobs. It also barred firing covered workers for refusing to give money or labor to a party. Two limits matter:

- It started small, covering roughly 1 in 10 federal positions, and later grew to cover nearly all of them. [aeaweb](https://www.aeaweb.org/research/state-capacity-gilded-age)
- It did not create today's full removal protections. Broader "only for cause" rules came later, notably in 1897 and 1912.

#### What happened at the Post Office

Economists Abhay Aneja and Guo Xu compared post offices as the reform reached them. Delivery errors fell by roughly 20 percent. The main apparent reason was lower turnover: clerks and carriers were no longer swept out with elections. The gains were largest in election years, when the old system would have caused the most disruption. [Research Highlights Article +2](https://benny.aeaweb.org/research/state-capacity-gilded-age)

This fits the causal path in the diagram: **protection → less election turnover → more retained know-how → fewer errors**.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: the quiet inspectors (constructed case)

*A mayor wants safer restaurants and announces that she expects violations to fall. Her health inspectors are campaign supporters, removable at will. Within a year, recorded violations drop by half. Food poisoning cases do not drop.*

**Step 1: Check both doors.** Entry is by patronage and exit is at will.  
*Why:* this tells you what was screened and what keeps the job safe.

**Step 2: Ask the survival question.** An inspector stays by keeping the mayor's circle pleased. A rising violation count looks like bad news.  
*Why:* the incentive attaches to what the patron *sees*.

**Step 3: Check skill and memory.** Nobody was screened for food safety, and earlier inspectors who knew the repeat offenders are gone.  
*Why:* even an honest inspector may miss hazards.

**Step 4: Name the mechanism.** Violations are a **proxy measure** for safety. Pressure to lower the number invites gaming or record falsification, as Goodhart's Law warns.

**Step 5: Test a rival explanation.** Perhaps restaurants really did get cleaner. If so, illness should tend to fall, and random audits should agree with inspectors' records. Flat illness counts cast doubt, though they cannot settle it alone, so order the audits.

**Step 6: Match the remedy to the gap.** Open competition addresses the skill problem. Protection lets an inspector record bad news with less fear. Random audits are still needed, because neither rule makes hidden work visible.

> [!question] Faded Example: your turn  
> A finance minister wins office promising a simpler tax-filing system. The tax agency's officers were all hired by exam and can be removed only for cause. Many think the reform is a mistake. They raise no formal objection, but months pass and little happens.
>
> 1. What do the two doors tell you to expect?
> 2. Is this mainly a wrong hire or hidden behavior?
> 3. Name one remedy that keeps tenure protection.

> [!check]- Answer & Why
>
> 1. **Skill and memory should be relatively strong**, but the minister cannot quickly replace people who drag their feet. The same protection that resists improper pressure can also resist a legitimate elected goal.
> 2. **Mainly hidden behavior**: moral hazard, appearing here as bureaucratic drift. Passing an exam shows ability, not agreement with the minister. Check the rival explanation too: the officers may be right that the design is unworkable.
> 3. Options include dated milestones with reporting, fire-alarm channels for taxpayers, a small layer of political appointees to direct the work, or documented removal for refusing lawful instructions. Each targets **visibility or direction** without returning every job to patronage.

---

#### Misconception 1: "Job protection mainly breeds laziness"

**What is right about it:** protection raises the cost of removing a poor worker. If the removal procedure barely works, slack can be sheltered.

**What it misses:**

- "Only for cause" still allows removal for poor performance.
- Being removable at will does not ensure that the lazy are the ones removed. The inspector who reports too many violations may go first.
- Protection also changes turnover and memory. At the Post Office, reform came with higher productivity. [economics.harvard.edu](https://www.economics.harvard.edu/resource/guoxustrengtheningstatecapacitypdf)

**Better rule:** protection trades easy removal for steadiness. Whether slack follows depends on whether performance can be observed and acted on.

#### Misconception 2: "Loyal appointees always carry out a leader's goals better"

Loyalty can narrow **goal divergence**, but delivery also needs other things:

| Loyalty may supply | It does not guarantee |
| --- | --- |
| Willingness to follow | Ability to do the task |
| Speed in changing direction | Memory of why earlier attempts failed |
| Shared political aims | Honest bad news |
| Attachment to a patron | That the patron is *this* leader rather than a local party boss |

A study of Brazilian public employment found that political considerations led to less competent people being selected. David Lewis's 2007 study of US federal programs found that those run by political appointees received lower performance grades than those run by career managers. The grades are themselves a proxy, so read them with care. [aeaweb](https://www.aeaweb.org/doi/10.1257/aer.20181491)

Appointees still have a real use: elections should be able to change direction. The design question is **which jobs** should turn over, and how many.

#### Boundary: an exam is not a cure-all

At large US customs districts, Pendleton exams improved hires' professional backgrounds and reduced turnover, but did not raise the cost-effectiveness of revenue collection. Districts also shifted hiring into positions exempt from exams. A rule covering only some jobs can move patronage next door. [nber](https://www.nber.org/papers/w28665)

#### A live test of the two doors

In 2026 the US created **Schedule Policy/Career** for certain policy-related career jobs. A June order moved about 8,000 senior positions into it. The White House says hiring stays non-partisan and removals will not depend on political affiliation, but the jobs become at-will. In the table above, that is a move from the lower right to the lower left: **merit entry, weaker exit protection**. [whitehouse](https://www.whitehouse.gov/fact-sheets/2026/06/fact-sheet-president-donald-j-trump-increases-accountability-in-the-federal-workforce/)

Supporters argue this makes policy officials answerable to an elected president. Critics argue it will politicize the workforce. The policy has been challenged in court, so its legal position may change. The model tells you what to watch: turnover, candor of advice, speed of policy change and quality of delivery. [federalnewsnetwork](https://federalnewsnetwork.com/workforce/2026/02/trump-administration-advances-plan-to-strip-job-protections-from-career-federal-employees/?readmore=1)

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> An inspector's skill stays exactly the same, but her job changes from "removable only for cause" to "removable at will." Why might her written reports change? Give the chain in three or four links, and say what could stop it.

> [!check]- Answer & Why  
> **Chain:** removal gets easier → keeping the job depends more on pleasing whoever can remove her → unwelcome findings become riskier → she may soften or omit them.
>
> **What could stop it:** superiors who reward accurate reports, random audits, outside complaint channels, or strong professional norms.
>
> *Why it matters:* the rule can change behavior without changing ability. It creates pressure, not certainty.

> [!question] 2. Transfer: a coalition and a water ministry  
> Two parties govern together. The smaller one controls the water ministry and fills its engineering jobs with supporters, who also campaign for it. A reformer proposes exams and tenure protection for all engineers. The larger party cannot pass it alone.
>
> 1. Who is likely to block it, and why?
> 2. Compare what happens to repairs if the coalition collapses **before** versus **after** reform.
> 3. Name one way the reform could succeed on paper but fail in practice.

> [!check]- Answer & Why
>
> 1. **The smaller party is a likely veto player.** Its votes are needed, and it may prefer the status quo because the jobs reward and hold together its supporters. That benefit is concentrated, while the cost of poor repairs is spread across households. It might accept a deal that protects current staff or gives it something else it values.
> 2. **Before reform,** a new controlling party can remove the engineers, so expect turnover, lost knowledge of the pipes and slower repairs. **After reform,** the minister changes but most engineers can stay, so repairs should be steadier. Funding or parts could still be disrupted.
> 3. The ministry could hire supporters as "temporary consultants" outside the exam rule. Protection could also lock in the current party picks if they are covered without being tested. Either way, check **which jobs and which people** the rule actually reaches.
>
> *Why:* a strong answer traces both doors, then asks whose agreement the change requires.

---

### Retention Anchors

**Core primitives**

- **Patronage appointment:** support or connection gets you in.
- **Merit recruitment:** demonstrated ability gets you in.
- **Tenure protection:** removal requires a stated cause and a procedure.

**Causal edges**

- Open competition → better screening against the wrong hire.
- At-will removal → easier redirection, but more pressure to please and more exposure to turnover.
- Less turnover → more institutional memory → often better delivery.
- Stronger protection → harder to remove slackers or resisters.

**Boundary conditions**

- Entry and exit rules are separate, so diagnose each one.
- An exam measures only part of what a job needs.
- Partial coverage can push patronage into exempt jobs.
- Neither loyalty nor protection replaces the ability to observe performance.

**One line to keep:** *Ask what gets a worker in, what gets them out, and what knowledge leaves with them.*
