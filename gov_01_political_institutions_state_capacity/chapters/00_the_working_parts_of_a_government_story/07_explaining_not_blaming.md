## Explaining, Not Blaming

### Advance Organizer

You already have two tools. **Choices Under Constraints** asks what an actor wanted and which options were open to them. **Rules of the Game and the Players** asks who was involved and which written rules or unwritten habits shaped their moves.

This unit joins those tools into an **explanation**. News stories often hand you a culprit ("corrupt officials") or a timeline ("first this, then that"). Neither tells you what to change so it doesn't happen again. A useful explanation has three parts:

| Part | Plain meaning |
| --- | --- |
| **Causal mechanism** | The step-by-step chain showing *how* one thing led to another |
| **Counterfactual question** | "If this one thing had been different, would the outcome have changed?" |
| **Rival explanation** | A different account that could also produce what we saw |

Next, Chapter 1 uses these on a crop board to test a popular story about why capable governments choose badly.

### Entry Prediction

> [!question] Commit before reading on  
> A national hospital system for military veterans sets a goal: new patients should be seen within 14 days. Meeting the goal counts in staff performance reviews. Investigators later find records that make waits look much shorter than they were.
>
> 1. What is your best explanation for the false records?
> 2. What **one** change would most likely have prevented them?

> [!check]- Answer & Why  
> There is no single required wording. Check your answer for two things. Does it show **steps**, where someone does something for a reason? Or does it only name a quality, such as "dishonesty"? And does your one change remove one of those steps? If you wrote "fire the bad people," keep that answer in mind. You will test it below.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the veterans' waiting list

This case is the US Department of Veterans Affairs (VA). Staff bonuses came to depend on the 14-day number after senior officials adopted it in 2011. The department's own 2014 review found that too few appointment openings for a growing number of patients put the goal out of reach. [csmonitor](https://www.csmonitor.com/USA/Latest-News-Wires/2014/0609/VA-investigation-finds-120-000-vets-are-waiting-for-their-first-medical-visits)[www.va.gov](https://www.va.gov/health/docs/vaaccessauditfindingsreport.pdf)

The records could be bent in a simple way. The system measured waiting from the date the veteran *wanted* to be seen. With made-up dates:

- A veteran calls on 1 March and wants to be seen now. The first opening is 10 April.
- Honest record: the wait is **40 days**.
- Altered record: enter 10 April as the date "wanted." The wait is **0 days**.

Investigators documented exactly this move: putting the next open slot in the "wanted" field made the wait vanish on paper. Across the system, about one scheduler in eight reported being told to record a date other than the veteran's own, although some such changes could be allowed under the rules. [vaoig](https://www.vaoig.gov/sites/default/files/reports/2016-03/wait-times-14-02890-243.pdf)[www.va.gov](https://www.va.gov/health/docs/vaaccessauditfindingsreport.pdf)

#### Representational: draw the chain

```mermaid
flowchart TD
    A["Patients grow faster than appointment openings"] --> B["14-day goal cannot be met honestly"]
    B --> C["Reviews and bonuses depend on meeting it"]
    C --> D["Staff face a choice: report a miss or change the date"]
    D --> E["Some record the open date as the wanted date"]
    E --> F["Reports show short waits"]
    F --> G["Leaders see less of the shortage"]
    G --> H["Shortage is slower to get fixed"]
    H --> A
```

The last two links are `[Inference]`: hidden waits plausibly weakened the signal that more capacity was needed. **Capacity** means having enough trained people, equipment, and know-how to do the job.

This chain also shows **Goodhart's Law**: once people are rewarded or punished for a number, the number tends to stop measuring what it used to. The wait figure was meant to *report* service. It became something staff had to *produce*.

#### Worked example: all three parts

**Step 1. Name the outcome precisely.** There are two here: **long waits** and **false records**. They need different explanations. *Why this matters:* a fix for one may leave the other untouched.

**Step 2. Write the mechanism.** Too few openings, plus a goal tied to reviews, gave staff a reason to alter dates. *Why this counts:* every link has someone acting under a limit, for a reason.

**Step 3. Ask counterfactual questions.** Change one thing and hold the rest fixed. These answers are reasoned estimates `[Inference]`, since history cannot be rerun.

| One change | False records? | Long waits? |
| --- | --- | --- |
| Replace the managers; keep goal, bonuses, and shortage | Probably still some, because the pressure remains | Still long |
| Keep the goal, but stop tying it to reviews | Much less reason to alter dates | Still long, but visible |
| Add enough openings | Little need to alter dates | Much shorter |

In 2014 the department did take the 14-day measure out of over 13,000 staff performance plans. That changed one link. By itself it added no appointments. [news.va.gov](https://news.va.gov/press-room/va-outlines-actions-taken-to-improve-access-to-care-implement-recommendations-from-the-office-of-inspector-general-2/)

**Step 4. State a rival and how to tell them apart.** Rival: "The odd dates were honest mistakes caused by confusing software and rules."

- If true, errors should be scattered, some making waits look longer and some shorter.
- If deliberate, they should lean toward meeting the goal, and staff should describe instructions.

The evidence favors pressure for much of the pattern. At one Arizona clinic, the department's internal investigator confirmed that managers had ordered waits recorded as zero, against written policy. The rival still deserves some weight: staff did call the software outdated, but rated it a smaller obstacle than the lack of openings. [oversight](https://www.oversight.gov/sites/default/files/oig-reports/VAOIG-14-02890-72.pdf)[www.va.gov](https://www.va.gov/health/docs/vaaccessauditfindingsreport.pdf)

#### Abstract: the rule to carry

> **Chain:** starting condition → actor, limit, reason → action → next actor → outcome
>
> **Test:** change one link, keep the others, and trace the chain again
>
> **Challenge:** write another chain to the same outcome, then name evidence that would separate the two

#### Faded example: your turn on Flint

Flint is a city in Michigan. Managers appointed by the state, rather than officials elected by residents, decided to draw water from the Flint River, starting in April 2014. The state environmental agency told the city that treatment to stop pipe corrosion (metal being eaten away) could wait. Lead from pipes and fixtures dissolved into the corrosive water. Residents complained early and were often brushed aside. The city returned to its earlier Detroit supply in October 2015. [michigan](https://www.michigan.gov/documents/snyder/FWATF_FINAL_REPORT_21March2016_517805_7.pdf)

> [!question] Complete the explanation  
> Chain: State-appointed managers switch to river water → **(a) ______** → corrosive water meets lead pipes → **(b) ______** → complaints are dismissed → **(c) ______**
>
> Then: (d) ask one counterfactual question and answer it. (e) Test this rival: "Old lead pipes caused the crisis."

> [!check]- Answer & Why  
> **(a)** The state agency does not require anti-corrosion treatment. *Why:* this is the step that leaves the pipes unprotected.
>
> **(b)** Lead enters tap water. *Why:* it connects the chemistry to harm in homes.
>
> **(c)** Exposure continues until the supply is changed. *Why:* dismissing warnings lengthens the harm.
>
> **(d)** "If treatment had been applied from April 2014, with the same managers and river, would lead levels have been as high?" Very likely much lower `[Inference]`. It would not have solved every problem with river water.
>
> **(e)** The pipes were **necessary** (without lead, there is nothing to dissolve), but they had been there long before 2014. They explain why Flint was *vulnerable*. The change in water and treatment explains why harm happened *then*. Here the rival is better seen as a background link in the chain.

### First-Principles Mechanism & Misconceptions

#### Why chains beat labels

A government outcome usually passes through many hands. Each person sees some things, can do some things, and has reasons for choosing. A chain shows **where those hands connect**, so it shows where a change could interrupt the result.

Three limits keep your tests honest:

- **Keep the change realistic.** "If nobody were ever tempted to cheat" tells a reformer nothing.
- **Change one thing.** If you change the leader, budget, and rule together, you cannot tell which mattered.
- **Watch for backup causes.** If either of two pressures would have been enough alone, removing one may change nothing. That does not show it played no part.

#### Misconception 1: "Naming the villain explains it"

> [!question] Predict  
> Someone says, "Flint happened because officials did not care." If you swapped in caring officials who followed the same advice from the state agency, what would happen?

> [!check]- Answer & Why  
> **Refute:** Caring officials who trusted advice that treatment could wait might still have sent untreated water. Caring more might have made them act sooner on complaints, but that is a specific link you would need to show.
>
> **Repair:** Say who did what, with what information, under which limits, for what reason. A state task force concluded that the environmental agency carried the main responsibility for the contamination. Responsibility and mechanism fit together: **blame says who must answer for it; explanation says how it happened.** [michigan](https://www.michigan.gov/documents/snyder/FWATF_FINAL_REPORT_21March2016_517805_7.pdf)

A related shortcut is "they just didn't know." Test it rather than assume it. In Flint, the task force did find that the agency misread the federal rule on lead. Yet some of its own staff had raised health concerns about river water internally in 2013. Missing knowledge may be one link without being the whole chain. [Time](https://time.com/4269300/flint-task-force-report-water-crisis/)[michigan](https://www.michigan.gov/documents/snyder/FWATF_FINAL_REPORT_21March2016_517805_7.pdf)

#### Misconception 2: "What happened just before caused it"

In this **invented** case, Town A installs street cameras. Burglaries then fall from 200 to 150 a year.

> [!question] Predict  
> Town B next door installs no cameras. Over the same period its burglaries fall from 120 to 90. What did Town A's cameras do?

> [!check]- Answer & Why  
> **Refute:** Town A fell by $50/200 = 25\%$. Town B fell by $30/120 = 25\%$. Had A followed B's pattern without cameras, it would expect $200 \times \tfrac{3}{4} = 150$ burglaries, which is what happened. This comparison shows **no sign** that cameras added anything.
>
> **Repair:** Ask what would have happened *without* the step. A similar place gives a rough answer. It is only rough, because the towns may differ in other ways.

> [!question] Faded step  
> Suppose Town B had fallen only 5%. How many burglaries would you then expect in Town A without cameras, and how many might the cameras have prevented?

> [!check]- Answer & Why  
> Expected: $200 \times 0.95 = 190$. Observed: 150. The cameras **might** have prevented about $190 - 150 = 40$. *Why "might":* another difference between the towns, such as more police in A, is a rival explanation.

Causes can also sit far back in time. The VA goal dates to 2011, three years before the 2014 review.

### Contrasting Cases

#### Same written separation of powers, different behavior

Mexico's 1917 constitution gave lawmaking, executive, and court powers to separate branches. Yet for decades the president dominated, with one party, the PRI, holding power. One scholar, Jeffrey Weldon, traced that strength less to constitutional powers than to decision-making concentrated inside the party. [revistamexicanadesociologia.unam.mx](https://revistamexicanadesociologia.unam.mx/index.php/rms/article/download/6075/5596)

```mermaid
flowchart TD
    subgraph Before["Before 1997"]
        A["Lawmakers cannot serve back-to-back terms"] --> B["Next job depends on party leaders"]
        B --> C["President leads the ruling party"]
        C --> D["Ruling majority backs the president"]
    end
    subgraph After["After the 1997 election"]
        E["Ruling party loses lower-house majority"] --> F["President needs other parties' votes"]
        F --> G["Congress can check the president"]
    end
    Before --> After
```

The July 1997 election cost the PRI its outright majority in the lower house. The relevant branches still existed on paper, but who had to cooperate with whom had changed. This chain also helps explain how a ruling group stays in power: control over people's next jobs keeps them loyal. [muse.jhu.edu](https://muse.jhu.edu/journals/journal_of_democracy/v008/8.4lawson.html)

#### Side by side

| Case | Outcome explained | One-change question | Rival to test |
| --- | --- | --- | --- |
| VA | False wait records | No link to staff reviews? | Honest software errors |
| Flint: state, city, and national agencies involved | Lead in tap water | Treatment applied from the start? | Old pipes alone |
| Mexico | Stronger check by Congress | PRI keeps its majority? | Wider democratic reforms changed behavior |

The Mexico rival is serious. Election reforms and rising opposition support helped produce the lost majority. These may be **earlier links** as well as rivals.

A public agency also cannot simply be run like a private firm. Firms can game targets too. But a private clinic with too many patients may be able to raise prices or stop taking new ones. A public agency's duties, budget, and hiring are bound much more tightly by law and elected officials, so "manage the staff harder" may leave the main limit in place.

#### Non-examples

| Looks like an explanation | What is missing | Better start |
| --- | --- | --- |
| "The VA had a bad culture." | No actors or steps | "Supervisors, facing a goal they could not meet, told staff to..." |
| "The river switch came, then complaints, then lead findings." | Order only | "Untreated water corroded pipes, which released lead..." |

"Culture" can matter if you show how it works, for example as an unwritten habit of punishing people who report bad numbers.

### Exit Check (Unassisted Production)

Write your answers before opening any box.

> [!question] 1. Mechanism recall  
> Name the three parts of this unit's method. For each, give one sign that it has been done well.

> [!check]- Answer & Why
>
> - **Causal mechanism:** every link shows an actor doing something for a reason, within limits.
> - **Counterfactual question:** it changes one realistic thing and traces the result.
> - **Rival explanation:** it could produce the same outcome, and you can name evidence separating it from yours.
>
> *Why:* the first shows how, the second tests what mattered, and the third guards against accepting the first neat story.

> [!question] 2. Discrimination  
> A city's trains are often late. Which statement is a mechanism?
>
> - A: "The transit director is incompetent."
> - B: "A new director arrived in May, and delays rose in June."
> - C: "A repair budget cut left worn signals in place; signals failed more often, so drivers had to stop and wait."

> [!check]- Answer & Why  
> **C.** It links a decision to equipment, to failures, to delays. A names a culprit. B gives only order in time. C could still be **wrong**: check signal failure records, and test a rival such as a rise in passengers slowing boarding.

> [!question] 3. New case  
> *(Invented.)* Two parties govern as a coalition with 55 of 100 seats: the larger has 45 and the smaller 10. The smaller party draws its votes mainly from farmers. To close a budget gap, the government ends cheap fuel for farm machinery. Farmers protest. A week later, the smaller party leaves. A commentator says, "Its leader is a traitor."
>
> Give a mechanism, one counterfactual question, and one rival, with evidence that would separate them.

> [!check]- Answer & Why  
> **Mechanism:** Budget gap → government ends cheap fuel → farmers' costs rise → the smaller party's supporters protest → its leader expects to lose support by staying → the party leaves → the government drops to 45 seats, below the 51 needed for a majority.
>
> **Counterfactual:** "If farm fuel had stayed cheap, with everything else the same, would the party have left?"
>
> **Rival:** The leader had already agreed to join the opposition, and the fuel cut was a convenient public reason.
>
> **Evidence:** Talks with the opposition *before* the cut would support the rival. Complaints inside the party that began *after* the cut, with no earlier talks, would support the first chain. Both could be partly true.
>
> *Why "traitor" falls short:* it does not say why the leader left now, or what might have kept the coalition together.

> [!question] 4. Link back  
> Take the VA step "a supervisor tells a scheduler to change the date." Identify the actor, limit, reason, written rule, and unwritten habit at work.

> [!check]- Answer & Why
>
> - **Actor:** the supervisor, who directs a scheduler.
> - **Limit:** not enough appointment openings.
> - **Reason:** avoid reporting a missed goal that affects reviews.
> - **Written rule:** record the veteran's actual wanted date.
> - **Unwritten habit:** where the practice was common, "make the number meet the goal."
>
> *Why:* your earlier tools supply the inside of each link. The mechanism connects one link to the next.

### Retention Anchors

**Primitives**

- **Causal mechanism:** who did what, why, and what it led to.
- **Counterfactual question:** change one thing; would the outcome differ?
- **Rival explanation:** another route to the same outcome, plus evidence to tell them apart.

**Causal edges**

- Unreachable goal + rewards tied to the number → pressure to alter the number.
- Changed water + no corrosion treatment + lead pipes → lead in tap water.
- Lost party majority → president needs other parties → Congress can check more.

**Refuted misconceptions**

- A villain's name is not a chain.
- "Just before" is not proof of "because of."
- "They didn't know" is a claim to test.
- A constitution's text does not by itself show where power sits.
- A public agency's limits differ from a private firm's.
