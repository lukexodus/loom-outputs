## Rules of the Game and the Players

### Advance Organizer

In **Choices Under Constraints** you saw that an actor picks among the options its constraints leave open, leaning toward what its incentives reward.

This unit separates two things that government stories often blur: the **rules** that shape the choices and the **players** who make them. Without that split, it is tempting to think every failure can be fixed by replacing people or passing one more law.

| You will learn to tag | Question it answers |
| --- | --- |
| Written rule | What does an official text require or allow? |
| Unwritten norm | What do people expect, though no official rule says so? |
| Player | Who can choose and act? |

> [!question] Entry Prediction  
> A government health agency writes a target: new patients should be seen within 14 days. Managers' reviews and bonuses depend partly on meeting it. There are too few appointment slots.
>
> 1. What do you expect to happen to the **real** waits and to the **reported** waits?
> 2. Would the main problem be that staff did not know the waits were long?

> [!check]- Answer & Why
>
> 1. The target adds no appointment slots, so real waits need not shorten. It does reward a short reported number, so the two can drift apart.
> 2. Probably not. The people booking appointments are in a good position to see the real wait. The trouble is what they are rewarded for writing down.
>
> If you predicted "staff will simply work harder," check the constraint: effort may help a little, but it does not create enough slots.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete case

This happened at the US Department of Veterans Affairs (VA), the agency that runs health care for military veterans. In 2014 its Inspector General (an official internal watchdog) examined the Phoenix hospital system.

For one sample of 226 veterans, Phoenix had reported an average wait of 24 days, with 43% waiting more than 14 days. The review found an actual average of 115 days, with 84% waiting more than 14. [taskandpurpose](https://taskandpurpose.com/news/9-damning-details-inspector-generals-report-va-scandal/)

About 1,700 veterans needing care had been left off the official electronic waiting list. The watchdog reported that the 14-day target encouraged staff to game the booking system, with bonuses tied to on-time performance. A wider audit judged the target impossible to meet, given rising demand and poor planning. [csmonitor](https://www.csmonitor.com/USA/Latest-News-Wires/2014/0609/VA-investigation-finds-120-000-vets-are-waiting-for-their-first-medical-visits)[proof.csmonitor.com](https://proof.csmonitor.com/USA/Latest-News-Wires/2014/0528/Veterans-watchdog-Phoenix-VA-missed-care-for-1-700-vets)

This pattern has a nickname, **Goodhart's Law**: once a measure becomes a target, people have a reason to improve the number instead of the thing it was measuring.

#### Step 2: Sort the story

| Feature of the story | Tag | Why |
| --- | --- | --- |
| The 14-day target | Written rule | An official standard with consequences attached |
| "Record the true date" | Rule that should hold, but was not honored | The official record is only useful if entries are honest |
| "Make the number look good" | Unwritten norm `[Inference]` | A widespread practice can become "how we do it here" |
| Schedulers and managers | Players | They choose what gets entered and what gets checked |
| The VA | Player | A group that acts, answers, and can be blamed as one body |
| Too few appointment slots | None of the three | A plain constraint: no one "expects" a shortage |

The last row matters. Not everything in a story is a rule or a player.

```mermaid
flowchart TD
    T["Written rule: 14-day target tied to rewards"] --> S["Players: schedulers and managers"]
    C["Constraint: too few slots"] --> S
    S --> R["Real wait stays long"]
    S --> N["Practice spreads: make the number look good"]
    N --> O["Official record shows shorter waits"]
    R -. "gap hidden by" .-> O
    O --> L["Leaders and lawmakers see a distorted picture"]
```

#### Step 3: The general rule

An **institution** is a rule of the game: a shared expectation about what players may, must, or must not do, with some consequence behind it. An **organization** is a group of people who act together as one player. The economist Douglass North drew this line: institutions include written rules, unwritten limits on behavior, and the ways they are enforced, while organizations are the players, groups held together by shared aims. [ub.uni-muenchen.de](https://econwpa.ub.uni-muenchen.de/econ-wp/eh/papers/9509/9509001.html)[ub.uni-muenchen.de](https://econwpa.ub.uni-muenchen.de/econ-wp/eh/papers/9509/9509001.pdf)

Institutions come in two kinds:

|  | **Formal rule** | **Informal norm** |
| --- | --- | --- |
| Where it lives | An official text: constitution, law, regulation, agency manual | Shared expectations and habits of response |
| Who enforces it | Officials using an official procedure | Other players, through refusal, criticism, retaliation, or lost trust |
| Test question | "Which document says so?" | "If someone did the opposite, who would object, and how?" |

An organization is both a player **and** a place with its own rules inside. The VA is the player. Its booking procedures are formal rules. Its habits are informal norms.

#### Step 4: Worked example, when a norm stops

**Story.** George Washington left the US presidency after two terms. The Constitution then set no limit, yet later presidents generally treated two as the maximum. Franklin Roosevelt won a third term in 1940 and a fourth in 1944. An amendment limiting presidents to two elected terms was ratified in 1951.

| Move | What you do | Result here | Why this move |
| --- | --- | --- | --- |
| 1. Players | List who can act | Presidents, parties, voters, Congress, state legislatures | Rules do nothing until someone follows or enforces them |
| 2. Written rules | Find the text in force at the time | Four-year terms, no limit on how many | This shows what was legally possible |
| 3. Norm | Find the expectation the text did not require | "Stop after two" | This shows what was politically expected |
| 4. Gap | Ask what opens up if the norm goes | A president may keep running | The text does not block it |
| 5. Reaction | Ask who can object, and whether they do | Voters could reject him, but elected him anyway | A norm lasts only if breaking it costs something |
| 6. Resting place | Ask where things settle | Later, the limit was written into the Constitution | Those worried about repeat terms replaced a norm with a formal rule |

> [!question] Faded Example: you finish it  
> **Australia, 1975.** The national Senate has members from each state. When a senator died or resigned mid-term, the written constitution let the **state** parliament choose the replacement. It did not say which party the replacement had to come from. By long habit, states picked the person nominated by the departed senator's party.
>
> A Labor senator from Queensland died. The Queensland premier (head of the state government), who strongly opposed the Labor national government, would not accept Labor's nominee. The state parliament chose a critic of that government instead.
>
> - Players: the Queensland premier, the state parliament, the Labor Party, the Senate
> - Written rule: ______
> - Norm: ______
> - Gap opened: ______
> - One way things could later settle: ______

> [!check]- Answer & Why
>
> - **Written rule:** the state parliament fills the vacancy.
> - **Norm:** fill it with the departed senator's party nominee.
> - **Gap:** once the norm is ignored, a state government opposed to the national one can change the balance in the Senate without any national election.
> - **What happened:** the appointment of Albert Field played a significant role in bringing on the 1975 constitutional crisis, in which the national government was dismissed. A referendum (a direct public vote) followed in 1977 on changing the constitution so replacements come from the same party. It passed, so the norm became a written requirement, applying as far as possible.  
>   [Albert Field +3](https://www.wikipedia.org/wiki/Albert_Field)  
>   **Why it matters:** the old text was not broken. What broke was the expectation that had limited how the text was used.

### First-Principles Mechanism & Misconceptions

#### Why a rule binds at all

A rule shapes behavior when a player expects others to respond to a breach. The response changes that player's incentives (what breaking the rule costs) or constraints (what others will let happen). Ink alone does neither.

So a norm can give way when a player expects the gain from breaking it to be worth more than the reaction. The written rules remain, and they may permit far more than anyone had been doing.

```mermaid
flowchart TD
    A["A player stops honoring a norm"] --> B["Gap: what written rules still permit"]
    B --> C{"How do other players respond?"}
    C -->|"Impose a cost that changes behavior"| D["Norm restored"]
    C -->|"Accept it"| E["New behavior becomes usual"]
    C -->|"Object but cannot stop it"| F["Open dispute"]
    D -. "may then" .-> G["Write a formal rule"]
    E -. "may then" .-> G
    F -. "may then" .-> G
```

This gives you possibilities to check, not a guaranteed forecast.

#### Boundary conditions

- **Not every habit is a norm.** If nobody would object to the opposite, it is only a habit.
- **A norm need not be good.** "We all adjust the dates" can bind as firmly as "we all tell the truth."
- **Written does not always mean enforceable.** The UK case under Contrasting Cases shows this.

#### Misconception 1: "An institution is a building or an organization"

> [!question] Predict  
> The VA keeps every building and employee but drops the 14-day target. Has an institution changed?

> [!check]- Refute & Repair  
> **Yes.** A rule of the game changed, although no building or person did. The VA in fact moved to remove the 14-day scheduling goal.  
> [CNN](https://www.cnn.com/2014/06/09/politics/va-audit)  
> **Repair:** call the VA an *organization* (a player). Call the target and the booking rules *institutions*. Everyday speech often calls a famous organization "an institution," but that is not the meaning used here.

#### Misconception 2: "Unwritten expectations do not really bind"

> [!question] Predict  
> If no court would punish a breach, will players ignore the expectation?

> [!check]- Refute & Repair  
> **Not necessarily.** Australia's same-party habit guided appointments for years with no written requirement. The US two-term habit shaped presidents' choices for well over a century.
>
> **Repair:** "binding" means that departing from it is costly, not that departing is impossible. Written rules can be broken too.

#### Misconception 3: "Bad policy mostly comes from not knowing enough"

> [!question] Predict  
> Would a training course on why short waits matter have fixed Phoenix?

> [!check]- Refute & Repair  
> **Unlikely.** A course adds no slots and leaves the reward for a short reported number in place.
>
> **Repair:** before blaming ignorance, ask what each player could actually do and what each was rewarded for doing. Knowledge can still be missing, especially among leaders who see only the altered numbers.

#### Misconception 4: "The constitution's text tells you who has power"

> [!question] Predict  
> Two governments have identical written rules. Must power work the same way in both?

> [!check]- Refute & Repair  
> **No.** If one honors a limiting norm and the other does not, the same text produces different behavior. Australia in 1975 shows one country moving from the first situation to the second.
>
> **Repair:** read the text to learn what is *permitted*. Read the norms and the players to learn what is *likely to be done*.

#### Misconception 5: "Run a public agency like a private firm and it will work"

> [!question] Predict  
> A firm and a public hospital both have more customers than slots. Do their managers have the same options?

> [!check]- Refute & Repair  
> **Usually not.** A firm can often raise prices or stop taking new customers. An agency manager generally works within a budget, eligibility rules, and hiring rules that others wrote. A bonus for hitting a target does not remove those limits.
>
> **Repair:** firms can game targets too. The point is to check which rules the manager is allowed to change before copying a management tool.

### Contrasting Cases

**A standoff between two levels of government.** The UK Parliament has given Scotland's Parliament power over certain subjects. Under the **Sewel convention** (*convention* is a common word for a political norm), the UK Parliament should not normally pass laws on those subjects without Scotland's agreement. This wording was even placed in the Scotland Act 2016. Yet in 2017 the UK Supreme Court held that putting it in a law had not turned it into a rule courts could enforce. [centreonconstitutionalchange](https://centreonconstitutionalchange.ac.uk/opinions/brexit-legislation-supreme-court-tale-two-withdrawal-acts)[parliament](https://www.parliament.scot/-/media/files/committees/constitution-europe-external-affairs-and-culture-committee/annex-c--briefing-from-prof-aileen-mcharg.pdf)

In 2018 the UK Parliament passed a major Brexit law, about leaving the European Union, despite Scotland's refusal of consent. The norm still usually operates: from 1999 to May 2026, the Scottish Parliament granted consent for 217 acts and withheld it 15 times. [centreonconstitutionalchange](https://centreonconstitutionalchange.ac.uk/opinions/brexit-legislation-supreme-court-tale-two-withdrawal-acts)[instituteforgovernment](https://www.instituteforgovernment.org.uk/explainers/sewel-convention)

| Case | Written rule | Norm | Players | What happened when the norm was not honored |
| --- | --- | --- | --- | --- |
| US terms | No term limit (before 1951) | Stop after two | President, voters, Congress, states | Later written into the Constitution |
| Australian Senate | State parliament fills vacancy | Same-party nominee | Premier, parliaments, parties | Crisis, then written into the Constitution |
| UK and Scotland | UK Parliament keeps legal power to legislate | Do not normally override consent | Two parliaments, two governments, courts | Dispute; courts would not enforce the norm |
| VA waits | 14-day target | Honest recording displaced by gaming `[Inference]` | Schedulers, managers, watchdog, leaders | Exposure, investigation, move to drop the target |

**Non-example.** A president always drinks coffee before signing bills. Switching to tea breaks no institution: it is a personal habit, and no player expects otherwise in any way that matters. Refusing to sign is different, because written rules say what a signature does and what happens without it.

### Exit Check (Unassisted Production)

Write your answers before opening any of them.

> [!question] 1. Recall the mechanism  
> Explain in two or three sentences how a rule that appears in no document can still shape what a powerful official does.

> [!check]- Answer & Why  
> Other players expect a certain behavior and can respond to a breach, for example by refusing cooperation, criticizing, retaliating, or voting the official out. The official anticipates that response, so it changes what breaking the norm would cost. An answer that says only "people are used to it" is incomplete, because it gives no reason the behavior would survive a strong incentive to break it.

> [!question] 2. Sort and discriminate  
> In a fictional city, tag each item as written rule, unwritten norm, player, or none:  
> (a) the city's road department  
> (b) an ordinance (local law) requiring public bidding for road contracts  
> (c) council members expect each other not to steer repairs toward their own relatives' streets, though no text mentions it  
> (d) the department's office building  
> (e) heavy rains that damaged the roads

> [!check]- Answer & Why  
> (a) **Player**, specifically an organization: it acts as a body.  
> (b) **Written rule**: an official text with official enforcement.  
> (c) **Unwritten norm**: an expectation about conduct that others could punish.  
> (d) **None**: a building neither chooses nor states what anyone should do.  
> (e) **None**: rain is a condition that constrains players, not an expectation among them.

> [!question] 3. Transfer to a new case  
> In a fictional province, the legislature's written rules say a majority vote chooses every committee chair. By long custom, the committee that audits government spending is chaired by an opposition member. After an election, the governing party gives that chair to one of its own members.
>
> Tag the features. Then predict: what gap opens, what could the opposition do, and where could things settle?

> [!check]- Answer & Why
>
> - **Written rule:** majority vote chooses chairs.
> - **Norm:** the opposition chairs the audit committee.
> - **Players:** governing party, opposition party, legislature, committee, and possibly news outlets and voters.
> - **Gap:** the governing side can now lead the body that examines its own spending. This weakens the legislature's check on the executive, even though no law was broken. Weaker scrutiny is a risk to watch, not proof that money will be misused.
> - **Possible responses:** the opposition might boycott meetings, publicize the change, delay other business where the rules allow, or campaign to make the custom a written rule.
> - **Possible resting places:** the custom returns, the new practice becomes usual, the dispute stays open, or a formal rule is adopted.
>
> A strong answer names *who* can impose *what cost*. "People will be upset" is not enough.

> [!question] 4. Link back to Choices Under Constraints  
> For a Phoenix scheduler, name the actor, one incentive, and two constraints. Which of these is a written rule?

> [!check]- Answer & Why  
> **Actor:** the scheduler. **Incentive:** make reported waits look short, because performance rewards and supervisors' reviews depend on it. **Constraints:** too few appointment slots and the official booking rules. The booking rules (including the 14-day target) are written; the shortage is not a rule. The distinction matters because rewriting a target and adding capacity are different remedies.

### Retention Anchors

**Primitives**

- **Institution:** a rule of the game.
- **Formal rule:** written in an official text and backed by official procedure.
- **Informal norm:** an unwritten expectation backed by other players' reactions.
- **Organization:** a group that acts as one player, with rules of its own inside.

**Causal edges**

- Expected reaction → cost of breaking → whether a rule holds
- Norm not honored → text's full permissions open → restore, accept, dispute, or formalize
- Rewarded measure + limited capacity → pressure to improve the number instead of the service

**Refuted**

- An institution is not a building.
- Unwritten does not mean powerless.
- Constitutional text alone does not show how power is used.
- Knowing better does not by itself change what players are rewarded for.
- A public agency manager cannot be assumed to have a firm manager's options.
