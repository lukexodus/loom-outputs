## Wrong Hire or Hidden Slack

### Advance Organizer

The last unit showed that giving an order and getting it carried out are two separate events, because the person ordering (the **principal**) relies on someone else (the **agent**) who may want different things and know things the principal does not.

This unit asks **where the trouble entered**. Did the principal pick the wrong agent? Or did the agent, once picked, make choices nobody could see? "Slack" in the title means an agent doing less than, or something other than, what was asked.

The difference matters because a government can spend heavily on a tougher hiring exam when the real problem is that nobody can tell whether staff show up.

As in *Explaining, Not Blaming*, the job is to explain conduct through what people knew, wanted and could get away with, rather than stopping at "they were bad."

> [!question] Entry Prediction  
> A town health office hires rural nurses using a hard exam and careful interviews. Six months later, one clinic is often locked in the afternoons. Nobody from the office ever visits.
>
> Will a harder exam fix this? Commit to yes, no, or "it depends on ______."

> [!check]- Answer & Why  
> The best answer is **"it depends on why the clinic is locked."** A harder exam changes *who gets hired*. It does nothing about what a hired nurse does when nobody can see the clinic.
>
> Also check for a reason that has nothing to do with slack. The nurse may have been ordered to do home visits every afternoon. A locked door is a symptom, not yet a diagnosis.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two inspectors, one bad result

A city building office finds that two inspectors have approved unsafe buildings.

- **Inspector Ana** lied about her engineering training. She visits every site and works honestly, but she cannot recognize a dangerous crack.
- **Inspector Ben** is an excellent engineer. He signs approvals from his car, because nobody checks whether he went inside.

The paperwork looks the same: an approval on an unsafe building. Watching Ana more closely would show a hardworking person still missing cracks. Testing Ben again would show that he knows exactly what a crack looks like.

#### Representational: when was the key fact hidden?

```mermaid
flowchart LR
    A["Before the choice<br/>Hidden: what is this agent like?"] --> B["Principal chooses agent"]
    B --> C["After the choice<br/>Hidden: what is the agent doing?"]
    C --> D["Bad result"]
    A -.-> E["Adverse selection<br/>Learn more before choosing"]
    C -.-> F["Moral hazard<br/>Reveal actions or change the payoff"]
```

|  | Ana | Ben |
| --- | --- | --- |
| What the city could not see | Her real training | His real site visits |
| When it mattered | Before hiring | After hiring |
| Useful fix | Verify credentials, then retrain or replace | Random audits, proof of visits, consequences |

#### Abstract: the rule

**Adverse selection** happens when an agent's relevant traits are hidden at the time of choosing, so the principal ends up with the kind it did not want. "Adverse" means working against you. The offer itself can make this worse: a low-paid inspector job with many chances to collect bribes may attract people who want bribes.

**Moral hazard** happens when, after the agreement, the agent can take actions the principal cannot see, and those actions serve the agent at the principal's expense. The phrase comes from insurance. It names a situation that invites certain conduct, and is not by itself a verdict on anyone's morals.

> **Invariant:** Hidden *kind of agent* before the choice points to adverse selection. Hidden *action* after the choice points to moral hazard.

### First-Principles Mechanism & Misconceptions

#### Why the problem arises

Moral hazard needs two things together:

1. **Goal divergence:** Ben would rather save time than climb through a building.
2. **Information asymmetry:** Ben knows whether he went inside, and the city does not.

If Ben wants exactly what the city wants, secrecy does little harm. If the city can see everything and can act on it, a difference in goals is much harder to indulge.

Adverse selection runs on information asymmetry at an earlier moment: Ana knows her training is fake, and the city does not.

#### The misconception: "Hire carefully and you can stop checking"

> [!question] Predict  
> A mayor says, "Our new hiring process is excellent, so we can end surprise site audits." What could still go wrong?

> [!check]- Answer & Why  
> **Refute:** Hiring tests show something about a person *before* the job. They do not remove the pressures that appear *on* the job: heavy workloads, distant sites, offers of bribes, and the knowledge that nobody will look.
>
> Take invented numbers. Of 100 new inspectors, 95 are well chosen and 5 slip through. After a year without checks, suppose 1 in 5 of the well-chosen inspectors starts skipping visits. That is 19 more unreliable inspectors, far more than the 5 hiring mistakes.
>
> **Repair:** Careful hiring improves *who holds the job*. Checking affects *what they can do unnoticed*. One does not replace the other. The reverse also holds: watching an untrained inspector all day does not give her the training.

#### Worked example: absent teachers in rural India

In Udaipur, India, a non-government organization ran small one-teacher schools. Teachers were often absent. This was not a government agency, but the principal-agent structure is the same.

| Step | Reasoning | Why take this step |
| --- | --- | --- |
| 1. Name the parties | Principal: the organization. Agent: the teacher. | You cannot find hidden information without knowing who lacks it. |
| 2. Name the gap | The school should be open with a teacher present. Often it was not. | This fixes what failed. |
| 3. Locate the hidden part | Daily attendance happened after hiring and was hard to observe. | This makes moral hazard the first suspect. |
| 4. Test it | Change visibility and payoff for existing teachers. | If conduct changes, replacing people was not the only way to improve it. |

Researchers randomly chose some schools for a new system. Teachers got cameras that stamped date and time, a child photographed the class at the start and end of each day, and salary depended on attendance. Teacher absence fell by 21 percentage points compared with the other schools, and children's test scores rose. [nber](https://www.nber.org/papers/W11880)[hks.harvard.edu](https://www.hks.harvard.edu/publications/incentives-work-getting-teachers-come-school)

The limit: the program combined **cameras with pay**. It shows that the package worked in this setting, not that watching alone would have.

#### A third term: where did the policy end up?

**Bureaucratic drift** is a public agency moving policy away from what the lawmakers intended and toward what the agency prefers.

Picture food-stall inspection on a strictness line from 0 (no rule) to 100 (extremely strict). There was no rule at first. The council wanted 30, the mayor wanted 60, and a law set at 30 passed because the mayor liked it better than nothing. The agency then enforces it at 55. Assume changing the law needs both council and mayor.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 190" role="img" fill="currentColor" style="width:100%;max-width:680px;font-family:sans-serif">  
<title>Why drift to 55 lasts (svg_diagram)</title>  
<text x="340" y="18" text-anchor="middle" font-size="15">Why drift to 55 lasts (svg_diagram)</text>  
<rect x="220" y="85" width="180" height="30" opacity="0.15" />  
<line x1="40" y1="100" x2="640" y2="100" stroke="currentColor" stroke-width="2" />  
<line x1="220" y1="60" x2="361" y2="60" stroke="currentColor" stroke-width="2" />  
<polygon points="370,60 359,54 359,66" />  
<text x="295" y="50" text-anchor="middle" font-size="13">drift</text>  
<circle cx="40" cy="100" r="5" />  
<circle cx="220" cy="100" r="6" />  
<circle cx="370" cy="100" r="6" />  
<circle cx="400" cy="100" r="6" />  
<text x="370" y="80" text-anchor="middle" font-size="13">Agency 55</text>  
<text x="40" y="138" text-anchor="start" font-size="13">No rule 0</text>  
<text x="220" y="138" text-anchor="middle" font-size="13">Council 30</text>  
<text x="400" y="138" text-anchor="middle" font-size="13">Mayor 60</text>  
<text x="640" y="138" text-anchor="end" font-size="13">100</text>  
<text x="310" y="170" text-anchor="middle" font-size="13">Shaded 30–60: no change that both prefer</text>  
</svg>

The council wants to pull strictness down toward 30. The mayor, a veto player, likes 55 better than any of the lower numbers, so she blocks the change. The agency's choice becomes the lasting result, even if **everyone can see it**.

> [!question] Faded step  
> Now the agency enforces at **85**. The council proposes **40**. Apply the closer-than-status-quo test to each player, treating 85 as the new status quo. Does the drift survive?

> [!check]- Answer & Why
>
> - Council: 40 is 10 away from 30, while 85 is 55 away. It accepts.
> - Mayor: 40 is 20 away from 60, while 85 is 25 away. She accepts.
>
> The change passes, so drift to 85 **does not survive**. An agency is protected only as far as some veto player prefers its choice to the proposed replacement. Here, 60 is the strictest level the agency could hold.

So drift describes **where the policy moved**, while the first two terms describe **what was hidden and when**. Drift may follow from a poorly chosen agency head or from unseen conduct. It can also happen in full view when lawmakers cannot agree to reverse it. To claim drift, you need evidence of what the lawmakers intended.

### Contrasting Cases

A real adverse selection case: in January 2023, US authorities alleged a scheme selling false nursing credentials. 25 people were charged over more than 7,600 fake diplomas, which let buyers sit the national board exam and, if they passed, obtain licenses and jobs. Licensing boards and employers could not see that the required training was missing. The investigation followed a Florida state audit that found poor exam pass rates at the three schools. [ons](https://www.ons.org/publications-research/voice/advocacy/03-2023/thousands-fraudulent-nursing-diplomas-distributed-fake)[beckershospitalreview](https://www.beckershospitalreview.com/legal-regulatory-issues/operation-nightingale-feds-charge-25-in-sweeping-nurse-diploma-scheme)

| Case | Diagnosis | Deciding clue | Fix that targets it | Fix that misses |
| --- | --- | --- | --- | --- |
| Fake nursing credentials | Adverse selection | Missing training was hidden at licensing and hiring | Confirm training at its source | Attendance cameras |
| Absent teachers | Moral hazard | Attendance was a hard-to-see choice after hiring | Make attendance visible and rewarding | Checking diplomas again |
| Stall rules enforced at 55 | Bureaucratic drift | Policy moved from 30, and the mayor blocks reversal | Change what the veto players will accept, or who holds those seats | Surveillance of something already visible |
| **Non-example:** vaccines spoil after a storm cuts power | None of the three, on these facts | No hidden trait, hidden self-serving act, or policy shift | Backup power | Punishing the nurse |

Two boundaries apply. One failure can involve several problems at once: an untrained inspector may also skip visits. And a bad result alone proves none of them. Check rival explanations first, such as an unclear order, missing tools, or an honest mistake.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Explain the difference between adverse selection and moral hazard. Why does careful hiring not remove the second?

> [!check]- Answer & Why  
> Adverse selection comes from hidden traits at the time of choosing. Moral hazard comes from hidden, self-serving actions afterward. A carefully chosen agent can still have goals that differ from the principal's and still act where nobody can see. Hiring does not make later actions visible.

> [!question] 2. Discrimination  
> Classify each:
>
> - **A.** A driver with a forged license is hired to drive an ambulance.
> - **B.** A qualified driver uses the ambulance for private errands on unlogged night shifts.
> - **C.** Lawmakers fund ambulances mainly for rural calls. The agency openly shifts most of them downtown, and the lawmakers cannot agree on a reversal.

> [!check]- Answer & Why
>
> - **A: Adverse selection.** The driver's real qualification was hidden before hiring.
> - **B: Moral hazard.** The action happens after hiring and goes unseen.
> - **C: Bureaucratic drift.** Policy moved toward the agency's preference. It lasts because of deadlock, not secrecy.

> [!question] 3. Novel transfer  
> A road department replaces its site engineers with top exam scorers and, to save money, ends random testing of pavement thickness. Contractors are paid per finished kilometre. A year later, roads are cracking. Which problem would you investigate first, between which parties, and what evidence would settle it?

> [!check]- Answer & Why  
> Investigate **moral hazard between the department and its contractors**. Contractors can save money by laying thinner pavement, which is hidden once covered, and testing has stopped. Better engineers do not reveal thickness if they never measure it.
>
> Take random core samples (small cylinders drilled from the road) and compare them with the contract. Thin layers support the diagnosis. Correct thickness sends you to rival explanations, such as poor design, floods or overloaded trucks. Also check whether engineers knew about thin work and allowed it, which would add a second agent problem.

> [!question] 4. Spiral link: explaining, not blaming  
> Explain Inspector Ben's conduct without using "lazy" or "corrupt." What would make you suspect ignorance instead?

> [!check]- Answer & Why  
> Ben gains time by skipping visits, faces little chance of discovery, and his signature is accepted as proof of work. This explains his conduct without excusing it.
>
> Suspect ignorance if he did not know that a site visit was required. Test this by stating the requirement clearly while leaving checks and payoffs unchanged. If visits then happen reliably, missing knowledge mattered. If Ben already knew, or keeps skipping them, information alone does not explain the failure.

### Retention Anchors

**Primitives**

- **Adverse selection:** hidden kind of agent, before the choice.
- **Moral hazard:** hidden action, after the agreement.
- **Bureaucratic drift:** agency-driven movement away from lawmakers' intent.

**Causal edges**

- Hidden traits → poor choice of agent → need for better information before choosing.
- Different goals + unseen action → slack → need to reveal action or change the payoff.
- Agency moves policy + a veto player prefers that move to the alternative → drift lasts.

**Refuted:** "Careful hiring removes the need to monitor." Choosing well and checking conduct solve different problems.

**One question to carry forward:** *Was the problem who got the job, what they did unseen, or where they moved the policy and why nobody reversed it?*
