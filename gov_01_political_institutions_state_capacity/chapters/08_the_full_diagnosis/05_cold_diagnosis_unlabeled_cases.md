## Cold Diagnosis: Unlabeled Cases

### Advance Organizer

**Goal.** You will read a case that nobody has labeled. You will then write a ranked diagnosis, state the best competing explanation, and name the evidence that would prove your top answer wrong.

**Refreshers from the last three units:**

- **Policy reform:** find who must agree, and who prefers the **status quo** (how things are now).
- **Coalition breakdown:** separate the **trigger** (what set it off) from the underlying cause, and check what else each partner could do.
- **Bureaucratic failure:** follow the task from the person who ordered it to the person who does it, and find where it changed.

**The four lenses** are the Four Questions for Any Failure under their full names.

| Question | Lens | Ask this |
| --- | --- | --- |
| Blocker | **Veto players** (anyone whose "yes" is needed) | Who can stop a change, and do they prefer things as they are? |
| Survival | **Selectorate** (those with a say in choosing a leader) | Whose support keeps the decision maker in the job, and what do they want? |
| Delegation | **Principal and agent** (the one who assigns a task and the one who does it) | Where do their goals differ, and what can the principal not see? |
| Delivery | **Implementation** (turning a decision into a result) | If everyone were willing, could they actually do it? |

The rule from "Explaining, Not Blaming" still applies. Describe what each actor faced before you judge anyone's character.

**Use this procedure** when you have an outcome that needs explaining and no one has reliably told you what kind of problem it is.

> [!question] Entry Prediction  
> A government launches a digital land registry. Six months later, only 1 in 10 applications has been processed. A headline reads "Clerks Sabotage Reform." You find the story convincing. What could go wrong if you write it up as your diagnosis now?

> [!check]- Answer & Why  
> Several explanations produce the same 1-in-10 result. Clerks may resist because the old paper system paid them side fees (delegation). The software may crash, or each file may need five offices to sign (delivery). A court or a local government may be blocking transfers (blocker). A minister may not want powerful landowners' titles exposed (survival).
>
> The headline picks one and offers nothing that separates it from the others. If you are wrong, you punish clerks and the registry stays stuck.

### Conceptual Why + Worked Example

#### Why rank instead of telling one story?

It is tempting to think that **one confident story beats a ranked diagnosis that admits gaps**. It does not. A single story can absorb almost any new fact, and when it fails it leaves you with no second option.

| Style | Sounds like | What you can do with it |
| --- | --- | --- |
| One confident story | "The clerks are sabotaging it." | Act on it, with no way to notice an error |
| Shapeless list | "Many factors are involved." | Nothing, because no factor comes first |
| Ranked diagnosis | "Mostly delivery, then delegation. Survival is unknown. This finding would change my mind." | Choose a first fix, and know what to check |

Two new tools make ranking work.

**Case-type recognition** means identifying the kind of problem from the *shape of the outcome*, not from its topic or headline. It tells you which lens to test **first**. You still test all four.

**Disconfirming evidence** is a specific observation that would count *against* your explanation if you found it.

#### The procedure

```mermaid
flowchart TD
    A["Write the outcome with no causes in it"] --> B{"What shape is it?"}
    B -->|"Change wanted but not adopted"| C["Test Blocker first"]
    B -->|"A ruling group or deal splits or clings on"| D["Test Survival first"]
    B -->|"People acted, but toward a different goal"| E["Test Delegation first"]
    B -->|"People tried, but little arrived"| F["Test Delivery first"]
    C --> G["Run all four lenses"]
    D --> G
    E --> G
    F --> G
    G --> H["Rank them and mark the gaps"]
    H --> I["State the strongest rival account"]
    I --> J["Name the evidence that would overturn rank 1"]
    J --> K{"Evidence found?"}
    K -->|"Yes"| H
    K -->|"No or not yet"| L["Keep the ranking, with stated confidence"]
```

A good piece of disconfirming evidence passes four checks:

1. You could actually observe it.
2. Your top explanation says you should *not* see it.
3. The rival says you *should*.
4. If you saw it, you would change your ranking.

"I would be wrong if things turned out differently" fails these checks. It names nothing to look for.

Researchers who trace causes within a single case have a related idea called a *hoop test*. Passing one does not confirm an explanation, but failing a strong one can rule it out, like a hoop the explanation must get through to stay in the running. [is.muni.cz](https://is.muni.cz/el/fss/jaro2021/BSSn4495/um/mahoney_pt.pdf?lang=en)

#### Worked example: Case A

All cases in this unit are invented, so you cannot recognize them.

> A health ministry orders public clinics to cut average waiting time below 30 minutes. Managers who hit the target earn a bonus. Six months later, reported waits have fallen from 90 minutes to 25. Complaints have not fallen. A reporter photographs lines outside clinic gates, where staff hand out numbered tickets before check-in. Follow-up visits for diabetes patients have dropped. The minister says staff are lazy. An opposition leader says the ministry did not know clinics were short of nurses.

**Step 1: State the outcome.** "The reported wait improved, but patients' experience apparently did not."  
*Why:* "Lazy staff caused long waits" would slip a conclusion into the question.

**Step 2: Recognize the case type.** An order was adopted and people acted on it, but they seem to have served the number instead of the goal. Test **Delegation** first.  
*Why:* the topic is health, but the shape is a gap between what was ordered and what was done.

**Step 3: Run all four lenses.**

| Lens | For | Against or missing | Why it matters |
| --- | --- | --- | --- |
| Delegation | Bonus rides on one number; ministry sees only reports; tickets come before check-in | Need to know when the clock starts | A measure used as a high-stakes target invites gaming (Goodhart's Law) |
| Delivery | Opposition reports a nurse shortage | No staffing figures given | Too few nurses would keep true waits long |
| Blocker | None seen | The order was issued and acted on | A blocker explains change that was stopped |
| Survival | A minister may want a good number to show supporters | No evidence either way | Record it as a gap, without inventing a motive |

**Step 4: Rank.**

1. Delegation: the target is being gamed.
2. Delivery: staff shortage, plausible but unverified.
3. Survival: unknown.
4. Blocker: unlikely.

The drop in follow-up visits fits **effort substitution**: time moves toward what is counted and away from what is not.

**Step 5: State the rival.** "Clinics are honestly doing their best with too few nurses."

**Step 6: Name the overturning evidence.** At randomly chosen clinics, auditors time patients from arrival at the gate. If the total is close to the reported 25 minutes, the gaming explanation fails.

**Step 7: Update.** Suppose the audit finds patients wait 60 minutes outside before the clock starts. The true wait is $60 + 25 = 85$ minutes, only 5 minutes better than before. Gaming survives the test.

That explains the **false report**. It does not fully explain the **long wait**, where staffing is still a live cause. Loosening each constraint shows the difference: honest measurement alone would reveal long waits without shortening them.

**What this corrects.** Managing clinics like a sales team, with a bonus on one number, ignores that a public clinic has several goals and patients who often cannot go elsewhere. It also is not mainly ignorance among managers: telling them that tickets hide waiting time would change nothing, because they already know. The better fix pairs measures (arrival-to-care time *and* follow-up visits) with random audits.

### Faded Example

> **Case B.** A parliament has 100 seats, and a government needs 51 to survive a **confidence vote** (a vote on whether it keeps its job). The Civic Party (42 seats), Rural Alliance (12) and Green List (5) govern together. The constitution says the prime minister "directs all government policy." The prime minister announces a farmland tax. Two weeks later the Rural Alliance quits, saying the tax betrayed farmers. It had been sliding in polls for a year. Reporters also learn that last month the opposition bloc (41 seats) offered it two major ministries.

**Filled in for you:**

- **Outcome:** the governing coalition split.
- **Case type:** breakdown, so test Survival first.
- **Delivery lens:** no evidence about carrying out the tax, so it ranks low.

> [!question] Your turn: fill the four blanks before opening the key
>
> 1. Can the government survive without the Rural Alliance? Can the Alliance join a different majority? Show the sums.
> 2. Rank Survival, Blocker and Delegation, with one reason each.
> 3. Write the strongest rival account.
> 4. Name one observation that would overturn your top rank.

> [!check]- Answer & Why  
> **1. Seats.** Without the Alliance: $42 + 5 = 47$, short of 51. With the opposition: $41 + 12 = 53$, a majority. The Alliance is a **pivotal partner** with an **outside option** (somewhere else to go), so its threat to leave is believable.
>
> **2. Ranking.**
>
> - *Survival first:* falling polls give Alliance leaders a reason to defend farm voters, and the offer gives them a place to land.
> - *Blocker second:* the Alliance can bring the government down, so in practice it can veto the tax. The constitution's wording gives the prime minister **formal power**, while **effective power** (what an actor can really make happen) depends on the seats.
> - *Delegation last:* nothing shows an assigned task being bent by whoever carried it out.
>
> **3. Rival.** "The tax alone caused the split. Without it, the coalition would have lasted."
>
> **4. Overturning evidence.** The prime minister fully withdraws the tax, the offer stays open, and the Alliance returns and stays. That would suggest the policy dispute mattered more than the outside option, so you would re-rank. If it leaves anyway, the tax looks more like a trigger.
>
> **Why this is a good test:** the two accounts predict different behavior. "They will stay angry" would not separate them.

### Boundary Conditions & Failure Modes

A ranked diagnosis can still mislead you. Watch for these situations.

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Very thin evidence | Your ranking is mostly guesswork | Say "low confidence" and name the fact that would separate the top two |
| Layered failure | A reform is first blocked, later passed, then poorly delivered | Diagnose each stage separately |
| Cause outside the lenses | A disaster, price shock or honest technical error matters most | Add it as a named rival |
| Real ignorance | You dismiss it because incentives seem cleverer | Apply the information test: would the actor act differently if told? |
| Interested narrator | The source describes only what supports its side | Separate observed events from claimed motives |
| Test cannot be run | Records are secret or destroyed | Keep the ranking provisional |
| Hunting only for support | You collect facts that fit rank 1 | Search first for the fact that would break it |

Bad policy does sometimes come from not knowing. The error is assuming that it *mainly* does, before testing what the actors stood to gain or lose.

A diagnosis also explains **why something happened**. It does not by itself decide who deserves blame or which goals a society should prefer.

### Exit Check (Unassisted Problem & Transfer)

Write each answer in full before opening its key. Use this blank form:

- Outcome (no causes):
- Case type:
- Ranked lenses, 1 to 4, with evidence and gaps:
- Rival account:
- Evidence that would overturn rank 1:
- Confidence (low, medium or high):

> [!question] Unassisted problem: Case C  
> A river floods the same district three years running. Each year the legislature, where the president's party holds 92 of 100 seats, approves $60 million for a levee (a flood wall). Foreign engineers have supplied a full design. No levee exists. In the same period, the public works department finished army officers' housing ahead of schedule. The president, a former general, depends on about 200 officers and regional party bosses. Most state income comes from a foreign mining company. An editorial says the department lacks the skill to build a levee.

> [!check]- Answer & Why  
> **Outcome:** money was approved three times and no levee was built.
>
> **Case type:** it looks like a Delivery failure, which is worth testing. The political details make Survival an equally urgent first test.
>
> **Ranking:**
>
> 1. **Survival.** The president needs a small **winning coalition** (the supporters necessary to stay in power), and mining income does not depend on flooded citizens prospering. Rewards aimed at insiders may beat a **public good** that protects everyone nearby. For scale, $60 million shared among 200 people would be $300,000 each.
> 2. **Delegation.** The department may be following the president's real priorities and not the legislature's vote.
> 3. **Delivery.** The housing shows some ability to build, though a levee is harder than housing.
> 4. **Blocker.** The legislature approves the money, so no formal blocker is visible. An informal one, such as a boss who owns land on the route, is unchecked.
>
> **Key gap:** the case never says where the money went. Do not claim it was stolen or handed to the 200.
>
> **Rival:** the department cannot build levees.
>
> **Overturning evidence:** spending records show the money reached the department and was spent on levee work, with qualified contractors, and the structure failed for engineering reasons. That would move Delivery above Survival.
>
> **Confidence:** medium at most, because the money trail is missing.
>
> **Why:** an approval vote is a formal act. It does not show that funds were released or that anyone powerful wanted the wall.

> [!question] Transfer: Case D  
> A dairy cooperative links four villages. Its rulebook says the elected chair "decides all investments." The chair proposes one central milk-chilling plant to replace four unreliable coolers. A report read aloud in every village finds that total income would rise. The plant breaks even only if it receives at least 70% of members' milk. Village 4 supplies 35% and would lose the jobs at its cooler. Its committee says it will sell to a private buyer if the plant goes ahead. The chair can be re-elected without Village 4.
>
> Diagnose the case, forecast what happens to the plan as written, and propose one change.

> [!check]- Answer & Why  
> **Outcome so far:** a proposed change faces refusal from one supplier group.
>
> **Case type:** a reform that may not be adopted, so test Blocker first.
>
> **Ranking:**
>
> 1. **Blocker.** Without Village 4 the plant gets $100\% - 35\% = 65\%$, below the 70% needed. The village therefore holds an effective veto, whatever the rulebook says. Its job losses are concentrated and immediate.
> 2. **Survival.** The chair does not need Village 4's votes and so has weaker reason to protect it.
> 3. **Delivery.** Power supply, transport and construction ability are unknown.
> 4. **Delegation.** No task has been handed over yet.
>
> **Rival:** "Village 4 does not understand the report." The reading aloud weakens this but does not eliminate it, since hearing is not the same as understanding or believing.
>
> **Overturning evidence:** no private buyer is able or willing to take Village 4's milk. Then the exit threat is not credible and the veto may disappear.
>
> **Forecast:** if the threat is real and carried out, the plant as written misses break-even.
>
> **One change:** **loser compensation**, such as guaranteed jobs at the new plant or a collection station in Village 4, written so the chair cannot easily withdraw it later. If Village 4 still refuses, look for another cause, such as distrust of the promise.
>
> **Why this transfers:** no government appears, yet the same questions work wherever people can block, choose leaders, hand over tasks and carry them out.

**Grade your two answers.** Give one point for each:

- The outcome sentence contains no cause.
- All four lenses appear, in a clear order.
- At least one gap is admitted.
- The rival is one a sensible person could believe.
- The overturning evidence is observable and would change your ranking.

Your lens order below rank 1 may differ from the key if your reasons come from the case.

### Retention Anchors

**Decision triggers**

| When you see | Test first |
| --- | --- |
| Wide talk of change, but nothing adopted | Blocker |
| Partners leaving, or a leader rewarding a small group | Survival |
| A target met while the purpose is missed | Delegation |
| Willing people, many steps, little result | Delivery |

**Things that stay true**

- The case type chooses where to start, never where to stop.
- Delegation asks whether agents *would* do what was wanted. Delivery asks whether they *could*.
- Written rules tell you who has formal power. Check seats, money, exit options and habits to find effective power.
- "Unknown" is a legitimate entry in a ranking.

**Error traps**

- Treating the headline as the diagnosis
- Assuming the actors simply did not know better
- Running a public agency as if one bonus number could stand for all its goals
- Naming evidence that could never change your mind

**Your one-line routine:** *Outcome, shape, four lenses, rank, rival, breaker.*
