## Launch Day: Auditing a Rollout

### Advance Organizer

**Where this sits.** This unit is in Chapter 5, *Can the State Deliver?* It asks why a law that has passed and has funding can still fail the people it was meant to serve.

**What you bring:**

- **Discretion at the Counter:** frontline workers' choices and shortcuts shape the policy people actually receive.
- **Why an Agency Is Not a Firm:** public agencies juggle many goals and rules, with no profit figure to tell them whether they are succeeding.
- **What Capacity Is Made Of:** delivery needs things such as expertise, information and reach.
- **Likely Steps, Unlikely Success:** when every step must work, you multiply the success rates.

**What you will be able to do.** Audit a **rollout** (the move from plan to real-world operation) by finding its tightest choke point, its missing owner, and the risks its testing could not reveal.

> [!question] Entry Prediction  
> The US government must open a website for buying health insurance by a set date. Several private companies, hired as contractors, build different parts. It fails on opening day. An official review later names one factor as **most critical**. Which do you predict?
>
> A. Badly written computer code  
> B. Nobody had warned that there were problems  
> C. No clear leadership  
> D. Not enough computers
>
> Commit to one letter and one sentence of reasoning.

> [!check]- Answer & Why  
> **C.** The health department's Inspector General (an internal watchdog) concluded that the most critical misstep was the lack of clear leadership.  
> [oversight](https://www.oversight.gov/sites/default/files/documents/reports/2017-09/oei-06-14-00350.pdf)  
> A and D were real problems, but they are partly *results*. Someone has to notice weak code, decide how much computing power is needed, and stop or change the plan. B is false: there were many warnings.

---

### Concrete-to-Abstract Model

#### The case

HealthCare.gov opened on October 1, 2013. It served people whose states did not run their own insurance "marketplace" (an official shopping site). Federal health officials had once imagined that as few as eight states would rely on the federal site. In the end, 36 did. State-level choices had moved a much bigger job to the national government. [oversight](https://www.oversight.gov/sites/default/files/documents/reports/2017-09/oei-06-14-00350.pdf)

Outages and technical faults greeted users at launch. Internal notes released by a congressional committee showed that just six people enrolled on the first day. Officials described that figure as unofficial. [oversight](https://www.oversight.gov/sites/default/files/documents/reports/2017-09/oei-06-14-00350.pdf)[ABC News](https://abcnews.go.com/blogs/politics/2013/10/memo-reveals-only-6-people-signed-up-for-obamacare-on-first-day)

The agency in charge was the Centers for Medicare & Medicaid Services (**CMS**). Its work was split: one division wrote policy, another handled technology, and a separate office managed contracts. When the Inspector General's staff asked who led the project, several people named positions that were unfilled. Asked which division led it, staff named four different ones. [oversight](https://www.oversight.gov/sites/default/files/documents/reports/2017-09/oei-06-14-00350.pdf)

#### Who owned the joins?

```mermaid
flowchart TB
  subgraph BEFORE["At launch: many owners of parts"]
    P["CMS policy division"] -->|"late rule changes"| K1["CGI Federal: core marketplace"]
    T["CMS technology division"] --> K1
    T --> K2["QSSI: accounts and data links"]
    C["CMS contracting office"] --> K1
    K1 -.->|"who makes these fit?"| K2
  end
  subgraph AFTER["Repair phase: one integrator"]
    I["QSSI as general contractor and integrator"] --> W1["Core marketplace work"]
    I --> W2["Account and data work"]
    I --> W3["Other contractor work"]
  end
  BEFORE ==> AFTER
```

The dotted line is a **seam**: a place where one group's work must connect with another's. Each group can finish its own piece while the whole still fails.

**New concept: single accountable integrator.** This is one named person or team that does all four of these:

1. Sees the whole chain, start to finish.
2. Has authority to settle conflicts and cut features across groups.
3. Makes the parts work *together*.
4. Answers for the end result.

A title alone is not enough. In early 2013, CMS asked its chief operating officer to lead the project, but the assignment was not formally announced, had unclear duties, and was added to an already large job. During the repair, CMS appointed the contractor QSSI to coordinate all activity, and a White House official, Jeff Zients, was brought in to oversee the fix. [oversight](https://www.oversight.gov/sites/default/files/documents/reports/2017-09/oei-06-14-00350.pdf)[cms](https://cms.gov/newsroom/press-releases/healthcaregov-progress-and-performance-report)

#### The narrowest point

Now picture an application as water moving through joined pipes. The numbers below are **invented for practice**. Each shows how many people a step can handle per hour.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 220" role="img" style="max-width:100%;height:auto">  
<title>Capacity bottleneck as pipe widths (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="220" rx="8" fill="`#ffffff`" />  
<text x="320" y="22" text-anchor="middle" font-size="14" font-weight="bold" fill="`#1f2937`">Capacity bottleneck (svg_diagram): people per hour</text>  
<text x="20" y="48" font-size="12" fill="`#1f2937`">10,000 arrive →</text>  
<rect x="20" y="103" width="135" height="24" fill="`#f59e0b`" stroke="`#92400e`" stroke-width="2" />  
<rect x="175" y="85" width="135" height="60" fill="`#bfdbfe`" stroke="`#1e40af`" />  
<rect x="330" y="97" width="135" height="36" fill="`#bfdbfe`" stroke="`#1e40af`" />  
<rect x="485" y="67" width="135" height="96" fill="`#bfdbfe`" stroke="`#1e40af`" />  
<text x="165" y="120" text-anchor="middle" font-size="16" fill="`#1f2937`">›</text>  
<text x="320" y="120" text-anchor="middle" font-size="16" fill="`#1f2937`">›</text>  
<text x="475" y="120" text-anchor="middle" font-size="16" fill="`#1f2937`">›</text>  
<text x="87" y="182" text-anchor="middle" font-size="12" fill="`#1f2937`">Account: 2,000</text>  
<text x="242" y="182" text-anchor="middle" font-size="12" fill="`#1f2937`">ID check: 5,000</text>  
<text x="397" y="182" text-anchor="middle" font-size="12" fill="`#1f2937`">Application: 3,000</text>  
<text x="552" y="182" text-anchor="middle" font-size="12" fill="`#1f2937`">Plan choice: 8,000</text>  
<text x="320" y="208" text-anchor="middle" font-size="13" font-weight="bold" fill="`#92400e`">Whole chain finishes at most 2,000 per hour</text>  
</svg>

**New concept: capacity bottleneck.** This is the step that can handle the fewest cases in a given time, and so limits the whole chain.

- **Double plan choice** to 16,000: the chain still finishes 2,000.
- **Raise account creation** to 6,000: the chain now finishes 3,000. The bottleneck has *moved* to the application step.

Keep this separate from your earlier chain arithmetic:

| Question | What to do | Example |
| --- | --- | --- |
| What **share** of people gets through? | Multiply the success rates | Four steps at 9 in 10: $0.9 \times 0.9 \times 0.9 \times 0.9 \approx 0.66$ |
| How **many per hour** can get through? | Take the smallest capacity | $\min(2000, 5000, 3000, 8000) = 2000$ |

The real launch had a severe version of this problem:

| HealthCare.gov measure | People at the same moment |
| --- | --- |
| Officials' expectation | About 60,000 |
| Test report, day before launch | About 1,100 before the system slowed too much |
| Reported launch demand | 250,000 [oversight.house.gov](https://oversight.house.gov/release/aca-testing-bulletin-healthcare-gov-handle-1100-users-day-launch)[dailysignal](https://www.dailysignal.com/?p=32567) |

#### What the small version could not show

In 2010 the government had launched a much simpler HealthCare.gov for browsing plan information, and it ran smoothly. Staff later said that this ease may have contributed to underestimation of what the 2013 site would require. Browsing is not the same job as checking identity, judging eligibility and enrolling. [oversight](https://www.oversight.gov/sites/default/files/documents/reports/2017-09/oei-06-14-00350.pdf)

The 2013 system also never had a full **end-to-end test**, meaning a trial that follows a case through every connected part. The pieces arrived too late. [oversight](https://www.oversight.gov/sites/default/files/documents/reports/2017-09/oei-06-14-00350.pdf)

**New concept: pilot-to-scale gap.** A **pilot** is a small trial run. The gap is the difference between how something performs in a small trial and how it performs at full size. Look for it in five places:

| Check | What changes at full size? |
| --- | --- |
| **Volume** | Many cases arrive at once |
| **Joins** | All the parts must connect |
| **Supplies** | Skilled staff, rooms or equipment run short |
| **People** | Ordinary users and staff replace selected or closely watched ones |
| **Places** | Conditions differ from the trial site |

#### The invariant (the rule that carries to other cases)

> A rollout delivers only what gets through its **narrowest step**. Its **seams** need an owner with real authority. A trial is evidence only about the **conditions it actually included**.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked audit: HealthCare.gov

**Pass 1: Find the bottleneck.**  
*Action:* trace one person's path: account → identity → application → plan → insurer. Compare demand with what each step can handle.  
*Finding:* account creation was an early, major choke point. Demand also far exceeded what the system was ready for.  
*Why this comes first:* improving a step that is not limiting the flow helps little.

**Pass 2: Find the missing owner.**  
*Action:* ask for a name, then test it against the four integrator duties.  
*Finding:* CMS technical leaders believed the agency itself was already acting as integrator, but responsibility was scattered.  
*Why:* "the agency" cannot settle a dispute at 4 p.m. on Tuesday. A person or team with authority can. [oversight](https://www.oversight.gov/sites/default/files/documents/reports/2017-09/oei-06-14-00350.pdf)

**Pass 3: Find the untested risks.**  
*Action:* list what testing left out.  
*Finding:* the joins were not fully tested, and capacity problems surfaced very late.  
*Why:* "each part ran" does not show that "the parts run together under load."

**Then ask why warnings did not change course.** CMS received 18 documented warnings between July 2011 and July 2013. So a simple ignorance explanation fails the information test. But information travelled badly: some consultants' findings never reached technical staff. Incentives mattered too. Staff grew reluctant to report bad news, and some officials feared that a delay might strengthen efforts to repeal the law. [oversight](https://www.oversight.gov/sites/default/files/documents/reports/2017-09/oei-06-14-00350.pdf)

`[Inference]` The opening date acted like a proxy measure. "Launched on October 1" could be achieved while "people can enroll" was not.

#### Faded audit: your turn

*This city is fictional.* Riverton puts business permits online.

- **Demand:** 300 applications per day.
- **Web form:** handles 500 per day.
- **Document check:** 6 reviewers, each clearing 20 per day.
- **Payment:** handles 900 per day.
- **Permit printing:** handles 200 per day.
- **Management:** the IT, records and finance departments each run their own part. A committee meets monthly to "share updates."
- **Pilot:** 40 applications from city employees over one week. All succeeded.

> [!question] Complete the audit  
> Pass 1 is started for you: document check handles $6 \times 20 = 120$ per day.
>
> 1. Which step is the bottleneck, and how large is the waiting pile after 10 working days?
> 2. The city hires 6 more reviewers. What happens?
> 3. Who is the integrator?
> 4. Name two things the pilot could not show.

> [!check]- Answer & Why
>
> 1. **Document check**, since 120 is the smallest capacity. The pile grows by $300 - 120 = 180$ a day, or $180 \times 10 = 1{,}800$ after 10 days.
> 2. Review rises to 240, so **printing (200)** becomes the bottleneck. Output improves, but the pile still grows by $300 - 200 = 100$ a day. *Why:* relieving one bottleneck exposes the next.
> 3. **No one.** The committee shares information but is not described as having authority to decide or as answering for results.
> 4. **Volume:** 40 a week never stressed review or printing. **People:** city employees may know the forms far better than ordinary applicants.
>
> **Counter-level warning:** as the pile grows, reviewers may skim documents or set hard cases aside. If managers count only "files cleared," speed may look better while the policy as delivered gets worse.

#### Misconception repair

**"A successful pilot guarantees success at scale."**

Tennessee tested small classes in 79 schools, with classes of 13 to 17 compared with 22 to 25, and found gains. California then launched a statewide program in 1996, using a target of 20 pupils. Smaller classes required many more teachers: the early-grade teaching force grew 38 percent in two years while average qualifications fell, most sharply in schools serving disadvantaged pupils. Early gains were small, and the later evaluation found no effect on achievement. [muse.jhu.edu +2](https://muse.jhu.edu/article/214682/summary)

The repair: a pilot shows something *can* work under its conditions. It does not show those conditions will survive expansion. California also used a different class size in a different state, so scale is not the only possible explanation for the different result.

**"Big technology failures come from bad code alone."**

The code really was flawed. But ask the counterfactual: with cleaner code, would the project still have had late rule changes, untested joins, poor capacity planning and no clear leader? Those problems would remain. Code is one link, and management decides whether its flaws are found and fixed in time.

**"Just run the agency like a company."**

A clear leader helps, but cannot remove public constraints. CMS had a legal start date for insurance coverage, uncertain funding, government contracting rules and close political oversight. An integrator has to work within these.

**Did the integrator fix the site?** By December 1, officials reported it could support 50,000 people at once. The repair also added expert help, hardware, software fixes and tighter priorities. `[Inference]` The integrator likely mattered, but this one case cannot separate its effect from the other changes. [cms](https://cms.gov/newsroom/press-releases/healthcaregov-progress-and-performance-report)

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A minister says: "The site crashed because of bad code. Hire better programmers and future launches will be fine." In three or four sentences, explain what this misses.

> [!check]- Answer & Why  
> A strong answer connects causes to effects. For example: "Good code in separate parts does not make the parts work together. Without an integrator who has authority, conflicts at the seams can go unresolved and warnings may not lead to action. Demand can still exceed the narrowest step's capacity. Without full-scale and end-to-end testing, these problems may first appear in front of the public."
>
> If your answer only says "management was also bad," add the mechanism: *which* decision or check did not happen, and what followed.

> [!question] 2. Audit a new case  
> *This case is fictional.* A province piloted free school lunches in 5 schools near its central kitchen, run by volunteer principals. It will now expand to all schools.
>
> - **Needed:** 40,000 meals a day
> - **Kitchen:** can cook 30,000
> - **Trucks:** 45 trucks, each delivering 500
> - **Schools:** can serve 50,000
> - **Management:** Education hires the kitchen, Transport runs the trucks, principals run serving. A task-force chair has no say over budgets or contracts.
>
> (a) How many meals can be delivered? (b) What happens if the truck fleet doubles? (c) What would you change about ownership? (d) Name two pilot-to-scale risks. (e) The province plans to report "schools enrolled." What should it measure too?

> [!check]- Answer & Why  
> (a) Trucks carry $45 \times 500 = 22{,}500$, the smallest capacity. The shortfall is **17,500 meals a day**.
>
> (b) Trucks could carry 45,000, so the **kitchen (30,000)** becomes the bottleneck. The shortfall is still 10,000. Both limits need action.
>
> (c) Name **one lead** with authority across the kitchen, delivery and serving, access to information about all three, and responsibility for children receiving safe meals. Giving the current chair a grander title would change nothing.
>
> (d) **Places:** distant schools may face delays and spoiled food. **People:** other principals may have less time or support than volunteers. Supplier shortages are another valid risk.
>
> (e) Measure **safe meals actually received or eaten**, checked by random school visits. A school can be "enrolled" while its children get nothing.

---

### Retention Anchors

**Core primitives**

- **Single accountable integrator:** sees the whole, has authority, connects the parts and answers for the result.
- **Capacity bottleneck:** the lowest-capacity step on the path every case must take.
- **Pilot-to-scale gap:** what changes between a small trial and full operation.

**Causal edges**

- Split ownership → seam problems unresolved → parts work separately but the whole fails.
- Demand above bottleneck capacity → queues or failures → staff improvise → policy as delivered may change.
- Testing omits full-scale conditions → risks stay hidden → failures can appear after launch.

**Boundary conditions**

- The smallest-capacity rule applies to steps every case must pass. Alternative routes, such as phone and paper applications, can add capacity if they do not rely on the same bottleneck.
- An integrator without authority or accurate information is mostly a label.
- Testing in stages can reveal risks earlier, but cannot guarantee success.

**Three audit questions:** *What is narrowest? Who owns the whole? What has not been tried under real conditions?*
