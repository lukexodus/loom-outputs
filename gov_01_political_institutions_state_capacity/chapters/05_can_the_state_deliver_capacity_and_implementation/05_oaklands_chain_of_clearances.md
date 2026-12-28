## Oakland's Chain of Clearances

### Advance Organizer

**Where you are:** Chapter 5 asks whether a government can do what it has decided to do. This unit follows a program after the decision has been made and the money set aside.

**Two refreshers:**

- A policy can fail at **adoption** (it never passes), at **delivery** (it passes but doesn't arrive), or by **backfire** (it makes things worse). This unit is about delivery.
- In a government shutdown, **veto players** (actors whose agreement is required) fail to agree, so a **default outcome** takes over. After a law passes, many more required agreements remain, and the usual default is quiet waiting.

**Problem solved:** You will learn to explain why funded work can stall when nobody is trying to stop it.

> [!question] Entry Prediction  
> In 1966 a US federal agency announces about $23 million for public works in Oakland, California, to create jobs for unemployed residents. Local partners want the money. Years later the two main projects are not even being built. Which cause would you bet on?
>
> A. Someone sabotaged the program or stole the money.  
> B. Political opponents repealed it.  
> C. Many cooperating actors each had to agree to many things, one after another.

> [!check]- Answer & Why  
> **C** is the main explanation given in the classic study of this case, Jeffrey Pressman and Aaron Wildavsky's *Implementation* (1973). They found the causes ordinary and everyday: agreements had to be kept up after they were reached, and many approvals had to be obtained. A and B are dramatic and easy to picture, which is why people reach for them first. [law-journals-books.vlex.com](https://law-journals-books.vlex.com/vid/the-eda-in-oakland-900916244)

### Concrete-to-Abstract Model

#### The promise

The agency was the Economic Development Administration (EDA), part of the US Department of Commerce. Its plan had four pieces: [scribd](https://www.scribd.com/document/901736062/10-1525-9780520353497-fm-2)

| Project | Announced amount |
| --- | --- |
| Aircraft hangar, built by the Port of Oakland and leased to World Airways | $10,650,000 |
| Marine terminal and access roads | $10,125,000 |
| Port industrial park | $2,100,000 |
| Road to the sports coliseum | $414,000 |

The start was fast, partly because of a deadline. The money came from a yearly budget that would expire on June 30, 1966, and unused funds would be lost. [scribd](https://www.scribd.com/document/901736062/10-1525-9780520353497-fm-2)

Notice the measure that this pressure rewards. "Money committed by June 30" is a **proxy** (a stand-in) for the real aim, "residents holding jobs." The first can succeed while the second has barely begun.

#### Two tracks to one job

A hangar creates the promised jobs only if it gets **built** and the right people get **hired**. This simplified map shows the two tracks.

```mermaid
flowchart TD
    A["Money announced"] --> B["Design criteria agreed"]
    A --> H["Hiring plan negotiated"]
    B --> C["Plans and contracts approved"]
    C --> D{"Cost still within budget?"}
    D -- "Yes" --> E["Hangar built"]
    D -- "No" --> F["Request more money"]
    F -- "Approved" --> C
    H --> I["Hiring plan approved"]
    I --> J["Workers recruited and trained"]
    E --> K["Residents hold jobs"]
    J --> K
```

Read it from the bottom. "Residents hold jobs" has two arrows coming in, so a stall on either side stalls the result. The loop through "Request more money" sends the project back to approvals it had already passed through.

#### The invariant

An **invariant** is the pattern that stays true when the names change. Here it has three parts.

| Term | Plain meaning | Oakland example |
| --- | --- | --- |
| **Clearance point** | A place where one particular actor must say yes before work can move on | EDA must approve the hiring plan |
| **Implementation chain** | The linked clearance points and tasks between funding and the real-world result, including side branches | The whole map above |
| **Compounding delay** | One wait creates further waits, because something expires, changes, or must be reopened | Costs rise while approvals wait, so the budget must be argued again |

Pressman and Wildavsky counted 30 decision points requiring 70 separate agreements. [scribd](https://www.scribd.com/document/536268875/Book-Review-Pressman2)

Two distinctions keep these ideas sharp:

- A **clearance point** describes a place in the chain. Its holder can block like a veto player, but can also stall by saying "not yet," "revise this," or "after my other work."
- A **delegation chain** runs from a principal (the one assigning work) down to agents (those doing it). An implementation chain also runs **sideways**, through partners who take no orders from the funder, such as a port, a private airline, or another agency.

This is why managing it like a single private firm misleads: no one boss could order every participant to finish. Nor would reading the US Constitution reveal this chain. It is built from laws, agency rules, contracts, and control of land and facilities.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: audit the hangar

**Step 1. Name the result in the world.**  
The result is Oakland residents working, not dollars announced.  
*Why:* starting from the announcement makes the job look nearly done.

**Step 2. Walk backward and list each required yes.**  
A job needs a finished hangar and a hiring arrangement. The hangar needs agreed design criteria, approved plans, contracts, and enough money.  
*Why:* walking backward exposes requirements that a press release leaves out.

**Step 3. Ask what a willing holder needs before saying yes.**

| Holder | A reasonable need [Inference] | What waits |
| --- | --- | --- |
| EDA | Evidence that hiring promises mean something | Hangar funds |
| Port | Terms it can accept as owner of the building | Design and contracts |
| World Airways | A building that fits its business plans | Design criteria |

The record shows this kind of friction. World Airways wanted a broader building program worked out before fixing criteria for the hangar. The hiring plan agreed by EDA, the port, and the airline was formally signed on December 14, 1966, more than seven months after the April announcement.  
*Why:* each holder can want the project and still want a different thing settled first. [scribd](https://www.scribd.com/document/901736062/10-1525-9780520353497-fm-2)

**Step 4. Trace what reopens.**  
The hangar estimate rose from $10,650,000 in 1966 to about $15,196,520 in 1968. That gap of roughly $4.5 million needed a new decision. The request for added design funding involved EDA offices in Oakland, Seattle, and Washington, from April 1968 to February 1969.  
*Why:* this is compounding delay. Time changed the price, and the price reopened the agreement. [wikipreneurship](https://www.wikipreneurship.eu/index.php/Pressman_and_wildavsky)[scribd](https://www.scribd.com/document/901736062/10-1525-9780520353497-fm-2)

#### Faded practice: you finish the audit

This case is **invented**. A city wins a grant to build a bus depot that will employ trained local residents.

| Track | Steps in order (months) | Total |
| --- | --- | --- |
| Building | Environmental review 5, design approval 3, contract award 2, construction 12 | 22 |
| Hiring | Hiring agreement 8, training class 6 | 14 |

Steps within a track happen one after another, so you add them: $5+3+2+12=22$. The tracks run side by side, so jobs wait for the **longer** one: month 22.

> [!question] Your step  
> Design approval takes 7 months instead of 3. Training still ends at month 14. When the depot finally opens, the city discovers that the trainees have taken other jobs, and only then starts a new 6-month class. When do residents start work? How much later than planned is that?

> [!check]- Answer & Why  
> The building track becomes $5+7+2+12=26$ months. The trainees finished at month 14, leaving a 12-month wait. The new class starts at month 26 and ends at month **32**, which is **10 months** later than planned.
>
> The first slip was only 4 months. The other 6 came from a finished step that had to be done again. No one refused anything.

#### Misconception repair: "Implementation fails only when someone sabotages it"

Sabotage can stall a program, but it is not **necessary** for a stall. Test this with a counterfactual: suppose every actor in Oakland had sincerely wanted jobs. Each would still have had other duties, its own calendar, legal checks, and its own view of a good design. The required agreements would not have disappeared.

| If sabotage is the cause, look for | If the chain is the cause, look for |
| --- | --- |
| An actor trying to defeat the goal | Actors asking for revisions or further review |
| Refusals that persist after concerns are met | Movement once a concern is met, then a new wait elsewhere |
| Hidden or false reasons for delay | Stated reasons tied to real duties |

One observation may not settle it, since a saboteur can cite a real rule. Compare the pattern over time.

#### Limits on this explanation

- **The chain was not the only problem.** The authors also faulted the program's design: it subsidized business capital on a promise of later hiring, when it could have subsidized the wages of people actually hired. Faster signatures would not repair that. Ask both "Can it get through?" and "Would it work if it did?" [nber](https://www.nber.org/system/files/chapters/c9244/c9244.pdf)
- **The final verdict was disputed.** Oakland's mayor objected in 1973, citing a Port report of more than 5,000 jobs from the marine terminal and industrial park. A later reviewer considered the competing claims hard to evaluate. The early delay and the long-run effect are separate questions. [nber](https://www.nber.org/system/files/chapters/c9244/c9244.pdf)

### Exit Check (Production & Transfer)

> [!question] 1. Explain the mechanism  
> In two or three sentences, explain how a funded program can run late even when every actor is willing and honest.

> [!check]- Answer & Why  
> A strong answer says that the program must pass a series of clearance points held by different actors, each with legitimate needs and timing. Later work waits for earlier approvals. Waiting can also expire a permit, raise a price, or lose trained people, which creates new work and more waiting.
>
> If your answer says only "bureaucracy is slow," it names no mechanism: say **what waits on what**, and **what reopens**.

> [!question] 2. Transfer to a new case  
> A national government funds rural internet service. A company must get three permissions, all applied for at month 0:
>
> - Use of a utility's poles: 4 months
> - A county road permit: 3 months to issue, valid for 6 months after issue
> - An environmental sign-off: expected in 7 months
>
> Construction takes 6 months and can start only when all three are valid. The environmental sign-off actually takes 11 months. The county accepts a new road application only after the old permit expires, and the company reapplies at once. A headline says, "Someone is blocking rural internet."
>
> (a) Compare planned and actual completion. (b) Explain the gap. (c) What would you check before accepting the headline? (d) Propose one fix.

> [!check]- Answer & Why  
> **(a)** Planned: construction starts at month 7 and ends at month **13**. Actual: the road permit, issued at month 3, expires at month 9. The new one arrives at month 12, so construction ends at month **18**, which is **5 months** late.
>
> **(b)** The environmental delay holds back construction long enough for the road permit to expire. That adds a second clearance round, so a 4-month slip becomes 5 months.
>
> **(c)** Ask why the review took longer. Was new information needed? Was there a backlog? Did the reviewer keep adding demands after concerns were met, or give reasons that proved false? The delay alone does not show that anyone meant to block the project. Note too that the county office need not be an agent of the national funder, so tighter supervision by the funder may not reach it.
>
> **(d)** Match the fix to the gap. The county could keep the permit valid until the other reviews finish, or allow renewal before it expires. Either targets the reopening. Speeding the environmental review targets the original wait. Simply skipping the review would also drop whatever protection it provides.

### Retention Anchors

**Core primitives**

- **Clearance point:** one actor's required yes.
- **Implementation chain:** everything linking funding to the real result, including parallel tracks.
- **Compounding delay:** waiting that creates more work and more waiting.

**Causal edges**

- Required agreement missing → dependent work waits.
- Long wait → expired permits, higher costs, or lost people → reopened steps.
- Pressure to commit money quickly → early success on paper, while delivery remains unfinished.

**Boundary conditions**

- Many clearances create opportunities for delay; they do not prove that a program must fail.
- Parallel steps need not add their times together, but the result waits for the slowest required track.
- Some clearances protect safety, fairness, or public money. Ask what each protects before removing it.
- A short chain cannot rescue a design that would not produce the intended result.

**The five-question audit:** What result must exist? Who must say yes? What do they need first? What waits on them? What reopens if they are late?

**Sources:**

- [Book review of Pressman and Wildavsky](https://www.scribd.com/document/536268875/Book-Review-Pressman2)
- [O'Toole, "The EDA in Oakland: A Case That Catalyzed a Field"](https://law-journals-books.vlex.com/vid/the-eda-in-oakland-900916244)
- [Uploaded copy of *Implementation*, excerpts](https://www.scribd.com/document/901736062/10-1525-9780520353497-fm-2)
- [Miernyk, "EDA and the Objectives of Regional Development Policy," NBER](https://www.nber.org/system/files/chapters/c9244/c9244.pdf)
- [Wikipreneurship summary, hangar cost figures](https://www.wikipreneurship.eu/index.php/Pressman_and_wildavsky)
