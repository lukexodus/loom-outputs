## Chapter 6 Synthesis: Why Projects Run Late

A project's finish date depends on **which work waits on what**, including waits for people. Variation can push that chain later, and both the way work is run and the way it is rescued can add delay.

### Cross-Unit Mental Model Map

```mermaid
graph TD
    DEP["Tasks wait on task outputs"] --> CP["Critical path and slack"]
    SHARE["Shared people make work queue"] --> CC["Critical chain"]
    CP -->|"add resource waits"| CC

    WIP["Too many things started"] --> MT["Multitasking and switching"]
    MT --> LATE["Later task finishes"]

    VAR["Task durations vary"] --> MERGE["Merge steps wait for the latest input"]
    FIXED["Fixed start dates"] --> LOST["Early finishes are not passed on"]
    MERGE --> LATE
    LOST --> LATE

    LATE -->|"on the chain, uses up"| BUF["Pooled project buffer"]
    CC -->|"is protected by"| BUF
    BUF --> SIG["Buffer used compared with chain done"]
    SIG -->|"ahead of progress"| ACT["Investigate and choose a response"]

    ACT --> CAP["Cap active work and protect the constraint"]
    CAP -->|"reduces"| MT

    ACT --> ADD["Add people"]
    ACT --> PUSH["Add pressure"]
    ADD --> DRAG["Onboarding and coordination drag"]
    PUSH --> FAST["More output in the short run"]
    PUSH --> SKIP["Sustained overtime or skipped checks"]
    SKIP --> REWORK["Rework"]
    DRAG --> LATE
    REWORK --> LATE
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure if you mix them up |
| --- | --- | --- | --- |
| **Critical path** vs **critical chain** | Only task outputs create waits | Shared people or equipment also create waits | You trust slack that a queue has already taken away |
| **Slack** vs **project buffer** | Asking how far one task can slip without moving the end date | Protecting the promised date against delays along the chain | You treat spare time on a side path as safety for the whole project |
| **Merge-point delay** vs **early finish not passed on** | A step needs several inputs and waits for the last | A step could start early but waits for its calendar date | You fix the handoff rule and expect the merge risk to vanish |
| **Padding each task** vs **pooling a buffer** | A specific task has a known need for more time, so fix its estimate | General uncertainty is shared across the chain | Safety time gets hidden and used up locally |
| **Multitasking** vs **parallel work** | One person alternates between unfinished tasks | Different people progress independent tasks at once | You either ban useful parallel work or overload one person |
| **Switching cost** vs **onboarding and coordination drag** | Time is lost because one person changes tasks | Time is lost because people must teach and align with each other | You cap projects when the real load is training, or the reverse |
| **More output** vs **more sound work** | Counting items marked done | Counting items that will not come back as rework | A rush looks successful until the flaws return |

### Interleaved Practice Set

> [!question] Problem 1: The hidden queue  
> A project has two paths that both feed a 2-day **Integrate** step:
>
> - Path 1: **Design** (Dana, 3 days), then **Build** (Eli, 5 days)
> - Path 2: **Data setup** (Dana, 4 days), then **Scripts** (Fay, 2 days)
>
> Eli also does Integrate. Dana can do only one task at a time and does Design first.
>
> 1. When does the project finish?
> 2. Data setup now takes 5 days. A teammate says, "That path had 2 days of slack, so we're fine." Are they right?

> [!check]- Answer & Why  
> **1. Day 11.** Design runs from day 0 to 3 and Build from 3 to 8. Data setup waits for Dana, running from 3 to 7, and Scripts runs from 7 to 9. Integrate runs from 9 to 11.
>
> The critical chain is **Design → Data setup → Scripts → Integrate**. The link from Design to Data setup exists only because Dana is shared.
>
> **2. No. The finish moves to day 12.** Data setup now ends on day 8, Scripts on day 10, and Integrate on day 12. The 2 days of slack came from a plan that ignored Dana's queue (that plan showed a day 10 finish).

> [!question] Problem 2: Three good odds  
> Three independent paths must all finish before system testing can start. Each has an 80% chance of being ready on time.
>
> 1. What is the chance testing starts on time?
> 2. The manager adds padding to every task and gives each one a fixed start date. What is the weakness?
> 3. Later, 30% of the critical chain is done and 70% of the project buffer is used. What should happen?

> [!check]- Answer & Why  
> **1. About 51%.** All three must succeed: 0.8 × 0.8 × 0.8 = 0.512.
>
> **2.** Padding may absorb some lateness, but fixed start dates throw away early finishes. Late finishes can still travel downstream. A visible shared buffer, with early work handed on as soon as the next person can take it, uses safety time better.
>
> **3. Investigate now**, and act if the agreed limit has been reached. Buffer use is running far ahead of progress. Find out what is delaying the chain before choosing a remedy.

> [!question] Problem 3: Everyone gets a start  
> Sam has three projects, P, Q and R, each needing 6 days of focused work. A second team is waiting for P. Sam could finish them one at a time (P, Q, R), or rotate P, Q, R, one day each. Ignore switching cost.
>
> When does each project finish under each plan, and why does it matter to the second team?

> [!check]- Answer & Why
>
| Plan | P | Q | R |
| --- | --- | --- | --- |
| One at a time | Day 6 | Day 12 | Day 18 |
| Daily rotation | Day 16 | Day 17 | Day 18 |
>
> Rotation makes P and Q much later and does not finish R any sooner. The second team gets P on day 16 instead of day 6. If their work is waiting on it and has less than 10 days of slack, their finish can move too. Real switching cost would make rotation worse.

> [!question] Problem 4: Help for the specialist  
> Rosa is the only database specialist, and her tasks are on the critical chain. The project is behind. The manager wants to add two newcomers, whom Rosa would train, and require weekend work for everyone.
>
> What would you check, and what would you try first?

> [!check]- Answer & Why  
> **Check** whether the newcomers can return more sound work *before the finish* than they cost in Rosa's time and team coordination. Also check whether weekend work is likely to create rework.
>
> **Try first** to protect Rosa's time: cap her active work, remove interruptions, and give non-specialist tasks to people who can already do them. Rosa is the constraint, so training that takes her away from chain work can move the finish later.
>
> Adding people is not always wrong. It has a better case when the work is separable, training is light, and enough time remains.

### Novel Transfer Challenge

> [!question] The museum opening  
> A museum exhibit opens at the end of **day 20**. Two paths feed a 2-day **Installation**:
>
> - **Conserve objects** (Mara, 6 days), then **Mount objects** (technician, 4 days)
> - **Check loaned items** (Mara, 4 days), then **Build cases** (carpenter, 3 days)
>
> Mara is the only conservator and does conservation first. The team's plan finishes on day 15, leaving a 5-day project buffer.
>
> Conservation actually takes 8 days. The worried director proposes:
>
> - Mara should alternate between the loan checks and work for next year's exhibit.
> - Two new volunteers should join, trained by Mara.
> - Loan checks should be shortened by skipping some inspections.
>
> What is the new forecast, how serious is the buffer signal, and what would you advise?

> [!check]- Answer & Why  
> **Forecast: day 17.** Loan checks run from day 8 to 12, cases from 12 to 15, and Installation from 15 to 17. Mounting finishes on day 12, so it has 3 days of slack before Installation.
>
> **Buffer signal:** 2 of 5 days are used, or **40%**. Conservation was 6 of the 15 planned chain days, so **40%** of the chain is done. Buffer use is level with progress. Keep watching and prepare a response, but this alone does not justify a drastic rescue.
>
> **Advice on each proposal:**
>
> - **Alternating:** reject it for now. Next year's work would sit inside the loan-check span and delay the cases and Installation.
> - **Volunteers:** be cautious. Teaching them uses Mara's time, which is on the chain. They help only if they can take on useful work with little training or supervision.
> - **Skipping inspections:** reject it. It risks damage or missed problems, followed by rework.
>
> **Do this instead:** keep Mara on the loan checks, move any non-specialist paperwork to someone else, and have the carpenter ready to start as soon as the checks are done. Update the forecast after each handoff.
>
> **The connecting idea:** find the real chain, compare the delay with the buffer, then ask whether a proposed rescue helps the constraint or takes time from it.
