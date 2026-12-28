## Building a Harder-to-Game Scorecard

### Advance Organizer

**Goal.** You will take a measure that is failing, redesign it, and then attack your own design.

**What you already have.** The last unit showed that unmeasured work tends to wither as effort moves to whatever is counted. Before that came four ways to game a number:

- **Record falsification:** writing down what did not happen.
- **Cream-skimming:** picking the easy cases.
- **Threshold bunching:** crowding effort around the pass line and neglecting cases far from it.
- **Reclassification:** relabeling a case so it counts differently.

**When to use this procedure.** Use it when rewards or punishments ride on a number, and people can raise the number without doing the job. First apply the information test: did the people involved already know about the problem? If they truly did not, fix that first.

**Three new tools**

| Tool | Plain meaning | Classroom example |
| --- | --- | --- |
| **Paired measures** | Two numbers read together, chosen so a trick that flatters one does not flatter the other | Pass rate *and* share of enrolled pupils who sat the test |
| **Random audit** | Checking cases picked by chance against evidence the measured people do not control | An outsider re-marks 30 scripts drawn by lot |
| **Qualitative review** | Informed people examine whole cases and record a judgment in words, using set questions | Experienced teachers read pupils' essays for actual reasoning |

> [!question] Entry Prediction  
> The US Department of Veterans Affairs (VA) runs hospitals for former soldiers. It set a goal of appointments within 14 days, and managers were assessed partly on waiting times. In 2010, a headquarters memo listed known scheduling tricks and said they would not be tolerated. **Predict:** what did inspectors find in Phoenix in 2014, and why?

> [!check]- Answer & Why  
> The tricks were still in use. Inspectors drew a random sample of 226 appointments. Official data showed an average wait of 24 days, but the inspectors found 115 days.  
> [kff](https://www.kff.org/wp-content/uploads/sites/2/2014/05/vaoig-14-02603-178.pdf)  
> **Why:** the memo changed the written rule but left the payoff alone. A good-looking number still helped the people producing it, and faking it remained easier than finding more appointment slots. A formal rule against gaming is not the same as making gaming unprofitable.

### Conceptual Why + Worked Example

#### Why the procedure works

Gaming pays when a trick is **cheaper** than the real work and **unlikely to be noticed**. Each guard attacks one of those conditions.

- A paired measure makes the damage from a trick show up somewhere.
- A random audit makes faking risky, because nobody knows which case will be checked.
- A qualitative review looks for failures that no count records.
- Lowering the stakes on any one number reduces the reward for cheating. Campbell's Law gives the reason: the more decisions ride on a number, the more pressure there is to corrupt it.

```mermaid
flowchart TD
    A["1. GOAL: say what success looks like, without numbers"] --> B["2. CHEAT: find the cheapest way to fake success"]
    B --> C["3. PAIR: add a number the trick cannot flatter"]
    C --> D["4. AUDIT: check random cases against outside evidence"]
    D --> E["5. REVIEW: informed people judge whole cases"]
    E --> F{"6. ATTACK: is cheating still easier than honest work?"}
    F -->|"Yes, and another guard is worth its cost"| B
    F -->|"No, or further guards cost more than they save"| G["Launch, record leftover risks, set a review date"]
    G -->|"Review date or warning sign"| B
```

#### Worked example: redesigning the waiting-time measure

The findings below are real. The redesign and its numbers are an illustration, not VA policy.

**Diagnosis.** Inspectors found 1,700 veterans waiting for care who were not on the official electronic list, many traceable through other records inside the same system. Schedulers also entered the next open slot as the date the veteran wanted, producing a false zero-day wait. This is not mainly ignorance. Headquarters had described such tricks years earlier. [kff](https://www.kff.org/wp-content/uploads/sites/2/2014/05/vaoig-14-02603-178.pdf)

**Step 1, Goal.** A veteran who asks for care gets it soon enough to help.  
*Why:* if you start from "14 days," you will protect the number instead of the veteran.

**Step 2, Cheapest cheat.** Type in a false date, or leave the person off the list so the clock never starts.  
*Why:* both take seconds, while hiring a doctor takes months.

**Step 3, Pair.**

- Number A: share of new patients seen within 14 days of **first contact**.
- Number B: how many people asked over 30 days ago and still have no visit, plus the longest wait.

Both start from the automatic enrollment or phone record, not the scheduler's list.  
*Why:* leaving someone off the list no longer removes them. B also stops staff from abandoning people who have already missed the 14-day line.

**Step 4, Random audit.** Each quarter, an outside team draws 100 people by lot from those first-contact records, checks their files, and phones them. Suppose the clinic reports 90 of 100 seen on time and the audit finds 60. The gap is 30 percentage points (90% minus 60%). A rule set in advance says any gap above 10 points triggers a full investigation.  
*Why:* drawing only from the official waiting list could never find people who were left off it.

**Step 5, Qualitative review.** Two clinicians from another region read 15 randomly chosen cases each quarter. Was urgency judged correctly? Did the visit deal with the problem? They write their reasons.  
*Why:* a rushed visit on day 13 counts as success in Number A.

#### Step 6: attack your own design

| Next cheap trick | What might catch it | Patch | What remains |
| --- | --- | --- | --- |
| Tell callers to "try next month" before logging them | Nothing yet | Auditors make test calls and compare call counts with logged requests | Walk-ins turned away unrecorded |
| Hold rushed visits to beat day 14 | Review, in a few cases | Pair with repeat visits for the same problem | Rushed care that brings no return visit |
| Delay existing patients to fit in new ones | Nothing yet | Track existing patients' waits separately | Delays in unmeasured services |
| Friendly reviewers go easy | Weak protection | Rotate reviewers and publish reasons without patient names | Shared professional blind spots |

**Set the stakes last.** Do not tie a manager's reward to Number A alone. Let an honest bad number trigger help, such as more staff, as well as scrutiny. A VA review in 2014 judged that the 14-day target could not be reached given rising demand and weak planning. When honest success is impossible, extra checks alone will not produce it. [csmonitor](https://www.csmonitor.com/USA/Latest-News-Wires/2014/0609/VA-investigation-finds-120-000-vets-are-waiting-for-their-first-medical-visits)

**A detail about audits.** If auditors check 50 of 1,000 files, any single fake has a 1 in 20 chance of being drawn. If 200 files are fake, you would expect about 10 of them in the sample. A random audit is good at exposing widespread cheating and much weaker against a rare case.

#### Two tempting conclusions, both wrong

**"Gaming happens, so stop measuring."** Researchers compared England, which adopted tough hospital waiting targets, with Scotland. They reported that the targets cut waiting times without shifting activity away from less closely watched care. England also had documented gaming. Real improvement and cheating can happen together. Dropping measurement can give up the first in order to escape the second. [econpapers.repec.org](https://econpapers.repec.org/RePEc:eee:pubeco:v:94:y:2010:i:3-4:p:318-335)

**"Design it well and it cannot be gamed."** In an Indonesian experiment on village road building, the chance of a government audit rose from 4 percent to 100 percent in selected villages. Money unaccounted for fell by 8 percentage points, about 30 percent of its starting level. However, hiring of relatives of project leaders and village officials increased. The check worked, and some of the advantage-taking moved elsewhere. (This tested near-certain audits, not small random samples.) [povertyactionlab](https://povertyactionlab.org/media/3636)[nber](https://www.nber.org/reporter/2010number4/empirical-analysis-corruption)

### Faded Example

England set a target that at least 75% of life-threatening ambulance calls be reached within 8 minutes. Reported problems included the following: [bmj](https://www.bmj.com/lookup/ijlink/YTozOntzOjQ6InBhdGgiO3M6MTQ6Ii9sb29rdXAvaWpsaW5rIjtzOjU6InF1ZXJ5IjthOjQ6e3M6ODoibGlua1R5cGUiO3M6NDoiRlVMTCI7czoxMToiam91cm5hbENvZGUiO3M6MzoiYm1qIjtzOjU6InJlc2lkIjtzOjEyOiIzMzIvNzUzOC80MTkiO3M6NDoiYXRvbSI7czoyMzoiL2Jtai8zMzcvYm1qLmEyNjE2LmF0b20iO31zOjg6ImZyYWdtZW50IjtzOjA6IiI7fQ==)

- A third of ambulance trusts (ambulance organisations) had "corrected" times to fall under 8 minutes. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC1370980)
- The share of calls classed as life-threatening differed more than fivefold between trusts. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC1370980)

**Step 1, Goal (done).** People in danger get effective help fast enough to matter, wherever they live.

**Step 2, Cheapest cheats (done).** Edit the recorded time, or label hard-to-reach calls as less serious.

> [!question] Complete Steps 3 to 6  
> 3. Which paired measures would you add?  
> 4. What would you audit, and against what evidence?  
> 5. Who reviews whole cases, and what do they ask?  
> 6. Name one cheat that survives your design, and patch it.

> [!check]- Answer & Why  
> **3. Pair.** Read the 8-minute share alongside (a) how long the slowest calls take, shown separately for rural and urban areas, and (b) the share of calls classed as life-threatening. *Why:* (a) exposes neglect of distant patients, and (b) exposes unusual labeling. An odd share is a reason to investigate, not proof of cheating.
>
> **4. Audit.** Draw calls by lot and compare recorded arrival times with automatic vehicle location logs, assuming crews and managers cannot edit them. Draw from **all** calls, not only those labeled life-threatening. *Why:* otherwise reclassified calls escape the check.
>
> **5. Review.** Outside paramedics and emergency doctors read sampled calls. Was the seriousness label right? Did the person who arrived have what the patient needed? *Why:* a fast arrival is not the same as useful help.
>
> **6. Attack.** Send a lone responder on a bike to stop the clock while the ambulance arrives much later. Patch by also timing the arrival of a vehicle able to take the patient to hospital. A further trick could be delaying the moment the clock starts, so start it automatically when the call connects.
>
> Your answers may differ. They pass if each guard names the trick it targets and uses evidence that trick cannot easily alter.

### Boundary Conditions & Failure Modes

| The procedure breaks when | Why | What to do |
| --- | --- | --- |
| The goal is impossible with current staff or money | Honest work cannot meet it | Change the resources or the target |
| The audit exists only on paper | The 2010 VA memo suggested random audits, yet problems remained in 2014 [kff](https://www.kff.org/wp-content/uploads/sites/2/2014/05/vaoig-14-02603-178.pdf) | Name who audits, how often, and what follows |
| The measured people control the evidence | They can fake both record and check | Use a separately held source |
| Leaders who like the good number control the auditor | Findings can be buried or funding cut | Ask who can block the audit, and protect its budget and publication |
| There are too many measures | Attention scatters and reporting crowds out work | Keep the few tied to likely tricks |
| Reviewers are biased or cases are staged | Judgment can be gamed too | Draw cases by lot, rotate reviewers, require written reasons |

**Public agencies are not private firms.** A firm may sometimes drop customers who cost too much to serve. A public ambulance service cannot treat remote residents that way. Its scorecard must keep hard cases visible, and no single profit-like number captures everything it owes the public.

**Written independence is not enough.** A law may call an auditor independent while other officials control its staff or access to records. Check what happens in practice.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: vaccination bonuses  
> A national government pays each province a bonus based on the share of children its own health office records as vaccinated against measles. A province reports 95%. Outbreaks continue. An outside team visits 200 randomly chosen children and can confirm vaccination for 130.
>
> Calculate the gap. Then carry out all six steps, including one trick that survives your design.

> [!check]- Answer & Why  
> **Gap:** 130 of 200 is 65%, so the gap from 95% is 30 percentage points. Sampling chance and lost vaccine cards could explain part of it, so investigate before alleging fraud.
>
> 1. **Goal:** children are actually protected, including those who are hard to reach.
> 2. **Cheapest cheats:** invent vaccination entries, or remove remote children from the total you divide by.
> 3. **Pair:** recorded coverage with measles cases, and with the number of children listed compared with birth records. *Why:* fake entries do not stop disease, and a shrinking child list becomes visible. Check case reporting too, since a province could hide outbreaks.
> 4. **Audit:** national or outside staff draw children from birth or household records, then check cards and ask families. *Why:* the province's vaccination register cannot reveal children it omitted.
> 5. **Review:** nurses and community members examine why sampled children were missed, such as distance, supply shortages or distrust. *Why:* a percentage does not explain what to repair.
> 6. **Attack:** staff could mark cards without giving the injection. Compare vaccine stock used with doses claimed. Staff could also discard unused doses to make the stock match, so this risk remains. Blood testing of a sample may help where ethical and affordable.
>
> **Stakes:** pay partly for accurate reporting and improvement in missed areas, and send help where honest coverage is low.

> [!question] Transfer: a court scorecard  
> A justice ministry proposes bonuses for judges based on cases closed per month. An opponent says courts should not be measured at all. Propose a redesign, attack it, and identify a new danger that the ambulance case did not highlight.

> [!check]- Answer & Why  
> **Goal:** disputes are decided fairly and without needless delay.
>
> **Likely cheats:** dismiss difficult cases, split one dispute into several "cases," or postpone complex ones indefinitely.
>
> **Pair:** closures with the age of the oldest open cases, and with cases reopened. Count disputes as well as filings.
>
> **Audit:** check randomly drawn files against filing-desk records and hearing logs, including dismissed and still-open cases.
>
> **Review:** a rotating panel of judges and experienced lawyers asks whether parties were heard and reasons were given.
>
> **Attack:** judges could pressure parties to "voluntarily" withdraw. Interview a random sample of withdrawing parties. Some may still fear speaking honestly, so record that leftover risk.
>
> **New danger:** whoever controls the score may gain power over judges. A ministry could label disfavored rulings "poor quality." Keep bonuses off individual rulings, give review to a body protected from ministry control, and use delay data mainly to direct staff and resources. A constitution promising judicial independence does not by itself prevent this pressure.
>
> **Reply to the opponent:** without any measures, long delays can stay hidden. Measure, but limit what the numbers can be used to do.

### Retention Anchors

**Sequence:** Goal → Cheat → Pair → Audit → Review → Attack.

**Decision triggers**

- A number rises but lived results do not: look for gaming, and also consider rival explanations.
- A trick changes the records: audit against separately held evidence.
- A trick lowers quality without changing records: pair measures and review whole cases.
- Honest success is out of reach: revisit resources or the target.

**Invariants**

- Say which trick each guard is meant to catch.
- Draw audit cases from a list that includes people the official count might omit.
- State what remains gameable.

**Error traps**

- Two numbers from the same editable record can be falsified together.
- "We added an audit" says nothing about who controls it or what follows.
- "No cheating found" in a small sample does not mean no cheating exists.
- Stopping measurement does not by itself improve the work.
- A design that passed last year may fail after people learn how it works.

**Sources**

- [VA Inspector General, interim report on Phoenix, May 2014](https://www.kff.org/wp-content/uploads/sites/2/2014/05/vaoig-14-02603-178.pdf)
- [Christian Science Monitor on the VA's June 2014 audit](https://www.csmonitor.com/USA/Latest-News-Wires/2014/0609/VA-investigation-finds-120-000-vets-are-waiting-for-their-first-medical-visits)
- [Bevan and Hood, "Have targets improved performance in the English NHS?", BMJ 2006 (ambulance trust problems)](https://pmc.ncbi.nlm.nih.gov/articles/PMC1370980)
- [Bevan and Hood, BMJ 2006 (the ambulance target)](https://www.bmj.com/content/332/7538/419)
- [Propper and colleagues, Journal of Public Economics 2010](https://econpapers.repec.org/RePEc:eee:pubeco:v:94:y:2010:i:3-4:p:318-335)
- [Olken, Journal of Political Economy 2007](https://povertyactionlab.org/media/3636)
- [Olken, NBER Reporter 2010](https://www.nber.org/reporter/2010number4/empirical-analysis-corruption)
