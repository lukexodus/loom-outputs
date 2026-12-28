## What Capacity Is Made Of

### Advance Organizer

You already know that a policy becomes real only when agencies and frontline workers carry it out (*Who Actually Delivers*), and that hiring rules shape who those people are (*Spoils or Merit*). This unit asks what a government needs before its people can deliver anything.

The answer is **state capacity**: a government's ability to actually carry out what it has decided, for a particular task. Officials can know what would work and want it to happen, and still fail. A constitution can grant the power to tax, but that grant does not produce a list of taxpayers.

| You already have | This unit adds |
| --- | --- |
| Delivery failure: a policy is adopted but does not happen as intended | Three things to check for one source of that failure |
| Incentives: do officials *want* to deliver? | Capacity: *can* they deliver? |

> [!question] Entry Prediction  
> Two provinces adopt the same child grant. Each has 10,000 eligible children and enough staff to process payments.
>
> - **Province A** budgets for 10,000 grants. Its official list includes 4,000 of the eligible children.
> - **Province B** budgets for 8,000 grants. Its list includes 9,000 of them, and local post offices can pay everyone listed.
>
> Payments go only to listed children. Which province can pay more children? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **Province B.** A can pay at most 4,000, because money cannot be sent to a child the government has no record of. B can pay at most 8,000, where its budget runs out. Money matters, but it is only one limit. A's extra money sits unused unless A also finds the missing children.

### Intuition to Formalism

#### Worked example: the soil voucher

A district offers fertilizer vouchers to 1,000 eligible farm households. Each household needs a soil test first, so it gets the right fertilizer. The budget covers all 1,000.

<!-- tapestry-visual:start id=ch05.it03.v1 -->
![Map of a district showing an office with a registry, households that are listed and road-connected, households missing from the registry, and listed households cut off by a washed-out road.](Attachments/ch05_it03_v1.jpg)
*The state can act only on households it can both find in its records and physically get to.*
<!-- tapestry-visual:end id=ch05.it03.v1 -->

In the picture, the **state registry** is the government's official list. An **unlisted household** is real and farming, but the program cannot find it. A household that is **listed but cut off** has a name on paper and no way to receive the service.

**Step 1: Can the state see them?** The registry lists 700 of the 1,000.  
*Why it matters:* the other 300 cannot be invited, tested or paid. This is a problem of **legibility**: whether the state has usable records of who and what it is dealing with, and where.

**Step 2: Can the state reach them?** Of the 700 listed, 100 are beyond the washed-out road, so 600 remain.  
*Why it matters:* this is **territorial reach**, the ability to get staff, services and money to people across the whole territory, and to get information back.

**Step 3: Can the state staff the technical work?** The district has 2 trained soil technicians. Each can test 150 households before planting, so together they test 300.  
*Why it matters:* this is **professional expertise**, meaning staff with the specific skill the task requires. An extra office clerk cannot read a soil sample.

**Result:** at most **300** households are served correctly.

#### What would change the result?

| Proposed fix | Households served (at most) | Why |
| --- | --- | --- |
| Double the budget, change nothing else | 300 | Money was not the limit |
| Hire 10 more clerks | 300 | Clerks cannot test soil |
| Add 2 technicians (4 total) | 600 | Testing capacity now matches reach |
| Add 4 technicians (6 total) | 600 | 900 could be tested, but only 600 can be found and reached |

The limit **moves**. After you fix the weakest link, another check becomes the weakest one.

#### The general rule

Before judging an ambitious program's design, ask three questions:

```mermaid
flowchart TD
    A[Program adopted] --> B{See: can the state<br/>identify its targets?}
    B -- No --> B1[Targets are missed or misidentified]
    B -- Yes --> C{Reach: can it physically<br/>get to them?}
    C -- No --> C1[Listed, but not served]
    C -- Yes --> D{Staff: can skilled people<br/>do the technical work?}
    D -- No --> D1[Reached, but served badly or not at all]
    D -- Yes --> E[Now judge the design and incentives]
```

As a counting shortcut, where $\min$ means "the smallest of":

$$
\text{served} \le \min(\text{found},\ \text{found and reachable},\ \text{what skilled staff can handle})
$$

This is a teaching simplification. Money, legal authority and willing officials can limit delivery too.

### First-Principles Mechanism & Misconceptions

#### Why seeing matters

A distant office does not act on people directly. It acts on records about them. Denmark's tax system shows what records can do. **Third-party reporting** means someone other than the taxpayer, such as an employer or bank, sends the income figure to the tax office. A large study there found evasion of only 0.3% on income reported this way, against 37% on income people reported themselves. About 95% of all income was third-party reported. Warning letters and past audits changed self-reported income but had no effect on third-party reported income. There was little room to hide what the office already knew. [nber](https://www.nber.org/papers/w15769.pdf)[researchonline.lse.ac.uk](https://researchonline.lse.ac.uk/id/eprint/36623)

#### Why reach matters

In the Indian state of Andhra Pradesh, payments from a jobs program and pensions often went astray. The government introduced "Smartcards": recipients proved identity by fingerprint, and payment moved into the village. This improved both seeing (who is collecting) and reaching (where they collect). Even with incomplete rollout, jobs-program payments became faster, more predictable and less corrupt. [econpapers.repec.org](https://econpapers.repec.org/RePEc:aea:aecrev:v:106:y:2016:i:10:p:2895-2929)

#### Why expertise matters

Some work cannot be done by adding general staff. The US website for buying health insurance, HealthCare.gov, broke down at its 2013 launch. The government's inspector general named absent clear leadership as the most critical problem, so expertise was not the whole story. But the report also found poor technical decisions, including a type of database that few developers had experience building on. Outside experts later joined the repair. [oversight](https://www.oversight.gov/sites/default/files/documents/reports/2017-09/oei-06-14-00350.pdf)

#### Boundary conditions

- **Capacity belongs to a task.** A state may tax salaries well and tax street vendors badly.
- **Capacity is not willingness.** A skilled official with a bad incentive may still not deliver.
- **Capacity is not goodness.** Records that help deliver a benefit can also help target people for harm.
- **A state is not a firm.** A firm can often drop customers who are costly to find. A public program usually owes service to everyone eligible, including the hardest to see and reach.

#### Misconception 1: "More budget or payroll means more capacity"

> [!question] Predict  
> A health ministry has a nurse on the payroll for every rural clinic. Does that show it can deliver rural health care?

> [!check]- Answer & Why  
> **No.** A payroll shows who is paid, not who is present, skilled or able to work.

**Refute.** Researchers made unannounced visits to schools and clinics in several developing countries. On average, about 19 percent of teachers and 35 percent of health workers were absent. Money can also achieve more without increasing: in the Smartcard study, jobs-program recipients with cards reported 24% higher weekly earnings while government spending did not change. [econ.ucsd.edu](https://econ.ucsd.edu/~kamurali/papers/Published%20Articles/jep_missing_in_action.pdf)[researchonline.lse.ac.uk](https://researchonline.lse.ac.uk/id/eprint/81938/1/Biometric%20payment%20systems%20and%20welfare%20benefits%20-%20IGC.pdf)

**Repair.** Budget and headcount are *inputs*. Ask which limit the new input actually raises: seeing, reaching, staffing, or money itself.

#### Misconception 2: "A strong state is a coercive state"

> [!question] Predict  
> A government can force farmers to hand over grain. Does that mean it knows how much grain they can spare?

> [!check]- Answer & Why  
> **No.** Force can extract what officials demand without telling them whether the demand is based on true numbers.

**Refute.** During China's Great Leap Forward, the state compelled farmers on a vast scale. Yet local officials competed to inflate reported harvests. One study argues that the center therefore did not grasp the famine or organize systematic relief until two years in. Scholars weigh the causes differently; another study stresses an inflexible system of compulsory grain collection. Estimated deaths range from 16.5 to 45 million. [bcf.princeton.edu +2](https://bcf.princeton.edu/?p=4525)

**Repair.** Keep two questions apart: *How hard can the state push?* and *Can it accomplish the task accurately?* Fear can even damage sight, by rewarding people for reporting what superiors want to hear.

### Contrasting Cases

| Case | See | Reach | Staff | Lesson |
| --- | --- | --- | --- | --- |
| Danish tax on salaries | Strong: others report income | Not the issue here | Not the issue here | Good records can do work that force otherwise would |
| Andhra Pradesh Smartcards | Improved: fingerprint identity | Improved: village payment | New system needed setup and operation | Capacity can be built, unevenly |
| HealthCare.gov | Not the main failure | Online access broke down | Technical weaknesses, alongside weak leadership | A large, rich government can lack task-specific skill |
| **Non-example:** a nutrition bill blocked by an upper house | Untested | Untested | Untested | A veto player caused *adoption* failure; delivery never began |

The Smartcard success had limits: only about half of payments used the new system after two years, partly because of trouble enrolling recipients. [povertyactionlab](https://www.povertyactionlab.org/print/pdf/node/1696?lang=en)

#### Faded example: flood rebuilding grants

2,000 households qualify. The national government pays grants but uses an old list. Town governments hold newer lists and will not share them without extra funds. Each side blames the other.

- **See (done for you):** the national list contains 1,200 eligible households. The other 800 are invisible to the program.

> [!question] Step 2: Reach  
> A suspended ferry cuts off 300 of the listed households. How many can be found and reached?

> [!check]- Answer & Why  
> **900** (1,200 − 300). Only listed households count, because reach cannot help with a household the program has not identified.

> [!question] Step 3: Staff and diagnosis  
> A licensed engineer must inspect each house. There are 3 engineers, and each can inspect 200 houses in time. How many households can receive grants? Would getting the town lists raise that number now?

> [!check]- Answer & Why  
> **At most 600** (3 × 200). Town lists alone would not raise it, because inspection is the tightest limit. Adding 2 engineers would allow 1,000 inspections, but delivery would stop at 900 because of reach. The list dispute is real and will matter once the other limits are loosened.

### Exit Check (Unassisted Production)

Answer each without looking back.

> [!question] 1. Mechanism recall  
> Name the three checks. Why can a large new budget leave delivery unchanged?

> [!check]- Answer & Why  
> **See, reach, staff.** Delivery is held down by the tightest limit. Money helps only if it is that limit, or if it is spent on loosening it, for example by training technicians or repairing a road. Spending takes time to become records, roads or skills.

> [!question] 2. Discrimination  
> Which check fails, if any?  
> (a) A tax office has no record of what informal traders earn.  
> (b) A clinic's villages are known, but floods block access for months.  
> (c) A water agency collects samples, but nobody can analyze them.  
> (d) A president vetoes a school-meals bill.

> [!check]- Answer & Why  
> (a) **See:** the targets' relevant facts are unrecorded. (b) **Reach:** known but inaccessible. (c) **Staff:** the technical skill is missing. (d) **None of the three:** a veto blocked adoption, so capacity to deliver was never tested.

> [!question] 3. Novel transfer  
> A city promises that during heat waves it will phone every resident over 75 who lives alone, and send a nurse to anyone at risk. What would you check before praising the design?

> [!check]- Answer & Why
>
> - **See:** Do records show who is over 75 *and* lives alone, with current phone numbers? A pension list may give age but not living arrangements.
> - **Reach:** What happens if someone does not answer or has no phone? Can a nurse get to them quickly?
> - **Staff:** Are there enough nurses trained to recognize heat illness during the peak, when many residents need help at once?
>
> A generous budget answers none of these by itself.

> [!question] 4. Spiral link: Three Ways a Policy Fails, plus Goodhart  
> To "build capacity," a ministry rewards offices for the number of households registered. Registrations soar, but aid to eligible households does not improve. Which kind of policy failure is this, what may have happened, and what would you check?

> [!check]- Answer & Why  
> **Delivery failure:** the program was adopted but is not producing its intended result. The registration count was a proxy that became a target. Offices may have entered duplicates, ineligible people or invented households (Goodhart's Law). A rival explanation is that registration is accurate but reach or staffing limits delivery. A random audit separates these: visit a sample of entries to see whether they exist and qualify. Then pair the count with a measure of eligible households actually served.

### Retention Anchors

**Primitives**

- **State capacity:** ability to carry out a decision, judged task by task.
- **Legibility:** can the state *see* its targets?
- **Territorial reach:** can it *get to* them?
- **Professional expertise:** can its staff *do* the technical work?

**Causal edges**

- No usable record → target missed or misidentified
- Record but no access → target not served
- Access but no skill → service fails or is done badly
- Loosening the tightest limit → delivery can rise until another limit binds
- Rewarding false or convenient reports → the state sees less clearly

**Refuted misconceptions**

- "More money or staff equals more capacity." Check what the input changes.
- "Strong means coercive." A state can force much and still know little.

**One-line audit:** *See, reach, staff, and only then judge the design.*

**Sources:**

- [Kleven et al., tax audit experiment in Denmark](https://www.nber.org/papers/w15769.pdf)
- [Muralidharan, Niehaus and Sukhtankar, Smartcards study](https://econpapers.repec.org/RePEc:aea:aecrev:v:106:y:2016:i:10:p:2895-2929)
- [J-PAL summary of the Smartcards evaluation](https://www.povertyactionlab.org/print/pdf/node/1696?lang=en)
- [Authors' IGC summary of the Smartcards results](https://researchonline.lse.ac.uk/id/eprint/81938/1/Biometric%20payment%20systems%20and%20welfare%20benefits%20-%20IGC.pdf)
- [HHS Inspector General, HealthCare.gov case study](https://www.oversight.gov/sites/default/files/documents/reports/2017-09/oei-06-14-00350.pdf) (first third read)
- [Chaudhury et al., Missing in Action](https://econ.ucsd.edu/~kamurali/papers/Published%20Articles/jep_missing_in_action.pdf)
- [Study of inflated grain reports during China's famine](https://bcf.princeton.edu/?p=4525)
- [Meng, Qian and Yared, causes of China's Great Famine](https://www.kellogg.northwestern.edu/faculty/qian/resources/MPQY_FINAL.pdf)
