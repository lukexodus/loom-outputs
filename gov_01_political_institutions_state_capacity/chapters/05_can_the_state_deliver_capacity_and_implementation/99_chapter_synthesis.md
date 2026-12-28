## Chapter 5 Synthesis: Can the State Deliver? Capacity and Implementation

A policy delivers when the state has people who can do the work, can see and reach its targets, can judge independently and can carry each case through every required step.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Entry and exit rules<br/>patronage, merit, tenure"] --> B["Staff skill, loyalty pressure<br/>and institutional memory"]
    C["Agency setting<br/>no profit signal, no exit,<br/>vague goals, process duties"] --> D["Substitute measures<br/>and room to choose"]

    B --> E["State capacity for a task<br/>see, reach, staff"]
    D -->|"shapes effort and feedback"| E

    F["Contact with regulated firms"] --> G{"Skill, independent rewards,<br/>outside oversight?"}
    B --> G
    G -->|"stronger"| H["Better chance of<br/>informed independence"]
    G -->|"weaker"| I["Greater capture risk"]

    E --> J["Policy design meets<br/>the implementation chain"]
    H --> J
    I -->|"can bend the aim"| J

    J --> K["Required clearances<br/>delay and reopened steps"]
    J --> L["Many required steps<br/>lower joint odds"]
    J --> M["Launch conditions<br/>integrator, bottleneck, scale gap"]

    K --> N["Result actually delivered"]
    L --> N
    M --> N
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when you ask... | Use the second when you ask... | Failure if confused |
| --- | --- | --- | --- |
| **Merit entry** vs **tenure protection** | How did this worker get in? | What does it take to remove this worker? | Assuming an exam protects someone from arbitrary firing |
| **Capacity gap** vs **measurement problem** | Can the state see, reach and do the task? | What is effort being steered toward? | Adding staff while they chase the wrong count |
| **Legibility** vs **reach** | Do we know who and where the target is? | Can we actually get to the target? | Building a better list for people no one can serve |
| **Autonomy** vs **capture** | Can the agency judge for itself? | Has industry influence pulled decisions away from the public aim? | Treating every contact or industry win as corruption |
| **Clearance chain** vs **bottleneck** | Whose yes is needed, and what waits on it? | Which required step handles the fewest cases? | Removing a signature when the queue is at inspection |
| **Joint odds** vs **bottleneck capacity** | What share gets through all the steps? (combine the rates) | How many cases can pass per day? (take the smallest capacity) | Multiplying capacities, or quoting the lowest rate as the whole chance |
| **Parallel required tracks** vs **alternative routes** | Must every track finish? | Will any one route do? | Counting either-or routes as two required hurdles |

### Interleaved Practice Set

> [!question] Problem 1: The permit queue  
> A city permit office gets 50 applications a day. Every application passes intake (80 a day), then inspection (30 a day), then signing (60 a day). The mayor proposes hiring more intake clerks and ranking the office by the number of permits issued.
>
> How fast does the backlog grow, what would you change first, and what is risky about the ranking?

> [!check]- Answer & Why
>
> - **Backlog:** Inspection is narrowest, so 50 − 30 = **20 applications a day** pile up. After 20 working days, that is 400.
> - **First change:** Expand inspection, not intake. At 70 inspections a day, signing (60) becomes the limit, which covers new demand. The spare 10 a day would clear 400 old cases in 40 working days.
> - **Ranking risk:** Counting permits may reward rushed or weak inspections. Track waiting time and inspection quality too, for example by rechecking a sample.
> - **Why it matters:** More staff raises capacity only if it loosens the binding limit.

> [!question] Problem 2: "Ninety percent on track"  
> A clinic program needs five steps: site approval, funding release, procurement, hiring and opening. Assume each step succeeds for 90% of the projects that reach it. After funding, procurement takes 4 months and hiring takes 6 months, side by side. Both must finish before opening.
>
> An official says, "We are 90% likely to succeed, and the remaining work takes 10 months." What is wrong?

> [!check]- Answer & Why
>
> - **Odds:** 100 → 90 → 81 → 72.9 → 65.6 → 59.0. About **59 of 100** projects open. The official quoted one step as the whole chain.
> - **Time:** The tracks run side by side, so opening waits for the slower one: **6 months**, plus any time for opening itself.
> - **Limits:** The 90% rates are assumptions. Delays could also expire approvals and reopen steps.
> - **Useful action:** Name one integrator with real authority and accurate information to watch the links between tracks.

> [!question] Problem 3: The inspector who lost her job  
> A food safety agency hires inspectors by competitive exam, but its director can dismiss them at will. Large processors often hire former inspectors. Soon after one inspector reports violations at a major processor, she is dismissed.
>
> Is this a merit system? Is it capture?

> [!check]- Answer & Why
>
> - **Merit:** Entry is merit-based. Exit is weakly protected. The exam does not shield her from dismissal.
> - **Capture:** The facts show risk and a suspicious sequence, but they do not yet prove capture.
> - **Evidence needed:** Identify the public aim, show a shift toward the firm, trace industry influence and weigh rival explanations such as poor performance.
> - **Delivery cost:** Other inspectors may hesitate to report, and her knowledge of the plant may leave with her.
> - **Possible safeguards:** Require a stated cause and review for removal, limit moves into regulated firms and add outside audits.

### Novel Transfer Challenge

> [!question] Saving the lake fishery  
> A province wants to enforce a catch limit on a large lake.
>
> - Only 60% of boats are registered, and wardens can check only registered boats against the limit.
> - The single patrol boat covers 50% of the fishing area.
> - The only biologist relies on catch data from the largest fishing company.
> - Wardens are replaced after each local election.
> - A new license needs approval from four offices.
>
> The governor proposes buying a second patrol boat and launching everywhere next month. Assume registration is unrelated to where a boat fishes.
>
> What share of boats is both registered and within patrol coverage now? Would the second boat solve the problem? Draft a better plan.

> [!check]- Answer & Why  
> **Coverage now:** 0.60 × 0.50 = **30%**. This is potential enforcement coverage, not the share of boats that obey.
>
> **The second boat:** If it covers the whole remaining area, coverage rises to **60%**. That is a real gain, since patrol reach is the lower of the two rates. Registration then limits coverage, and other weaknesses remain.
>
> **A better plan:**
>
> - **See:** Register more boats, and ask what each of the four approvals protects before simplifying any.
> - **Reach:** Add the patrol boat if crews, fuel and maintenance are funded.
> - **Staff:** Recruit wardens by demonstrated ability and require cause for removal, while still checking their performance.
> - **Judge independently:** Keep company data but test it against landing checks or independent samples.
> - **Deliver:** Give one integrator authority over licensing, patrols and data. Pilot at a few landing sites, including busy fishing periods, before expanding.
>
> **Why:** The boat addresses reach. It does not by itself fix missing records, lost experience or dependence on company data. Even complete coverage would not show that the catch limit is well designed.
