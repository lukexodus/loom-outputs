## Choices Under Constraints

**Refresher from *One Decision, Many Hands*:** one government decision passes through many people, such as lawmakers, appointees, civil servants and frontline workers, and each handles a piece of it.

### Advance Organizer

A policy says what *should* happen. It does not tell you what the people carrying it out *will* do. A city can order every restaurant inspected and still have dirty kitchens.

This unit gives you a tool for that gap: pick one person and predict their choice. You will use it on mayors, inspectors, judges and rulers.

| So far | This unit | Next |
| --- | --- | --- |
| Many hands touch a decision | What will one pair of hands do? | Rules of the Game and the Players |

> [!question] Entry Prediction  
> *(Invented case.)* Rosa is a city food inspector. Her job description says to inspect all 400 restaurants each year and close any that fail. She has time for about 150 full inspections. Her boss praises inspectors who log many visits. The last inspector who closed a restaurant owned by the mayor's friend was moved to night duty.
>
> What will Rosa most likely do?
>
> - (a) Fully inspect all 400 and close every failure
> - (b) Make many quick visits and rarely close anyone well-connected
> - (c) Stop inspecting altogether
>
> Choose one, and give your reason before opening the answer.

> [!check]- Answer & Why  
> **(b) is the best prediction.** Option (a) is impossible: 150 out of 400 is only three-eighths. Option (c) would lose her the praise and probably her job. Quick visits raise her visit count, and going easy on well-connected owners protects her from night duty.
>
> It is a prediction, not a certainty. A very determined inspector might take the risk. If you chose (a) because "that is her job," keep that reason in mind for later.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the mayor and the bus lane

*(Invented case.)* Mayor Ortiz wants faster bus trips, and she wants to win an election 10 months from now. She has three options:

- **A.** Paint a bus lane on Main Avenue. This road belongs to the *national* government, so the city needs approval from a national road agency. Approval takes over a year.
- **B.** Paint a bus lane on Market Street, a city road. This removes parking outside shops whose owners volunteer for her campaign.
- **C.** Announce a study and formally ask the national agency to approve Main Avenue.

#### Worked example, step by step

**Step 1: Name the one who chooses.** It is Mayor Ortiz, not "the city." *Why:* "the city" includes shopkeepers and bus riders who want different things.

**Step 2: List what she wants.** Faster buses and reelection. *Why:* you cannot tell what attracts her without this.

**Step 3: Cross out what she cannot do.** A lane on Main Avenue cannot open before the election. *Why:* wanting it more will not give a mayor power over a national road.

**Step 4: Weigh what is left.**

| Option | Can she do it? | What rewards her | What punishes her |
| --- | --- | --- | --- |
| A: Main Avenue lane | **No, not in time** | (not reached) | (not reached) |
| B: Market Street lane | Yes | Bus riders' approval | Loses shopkeeper volunteers |
| C: Study and request | Yes | Looks active; can point to national delay | Riders see no change yet |

**Step 5: Predict, and say what would change it.** She will likely choose **C**. If the national agency handed Main Avenue to the city, redo the list, because A becomes possible. If the shopkeepers stopped opposing B, B becomes much more likely.

Notice the deadlock between levels of government. The mayor wants buses to move, but part of the power to move them sits elsewhere.

#### Abstract: the three ideas

| Idea | Plain meaning | Question to ask |
| --- | --- | --- |
| **Actor** | A person, or a group deciding as one, whose choice affects the result | Who exactly is choosing? |
| **Incentive** | A reward or punishment that makes an option more or less attractive | What do they gain or lose by doing it? |
| **Constraint** | A limit that puts an option out of reach: no legal power, time, money, staff, skill or information | Could they do it even if they badly wanted to? |

```mermaid
flowchart TD
    A[Actor: one specific chooser] --> B[List the possible options]
    K[Constraints: what the actor cannot do] --> C{Is the option within reach?}
    B --> C
    C -- No --> D[Cross it out]
    C -- Yes --> E[Compare the open options]
    W[Wants] --> E
    I[Incentives: rewards and punishments] --> E
    E --> P[Predicted choice]
```

**The rule that stays the same across cases:**

$$
\text{Predicted choice} = \text{the most attractive option among those within reach}
$$

"Most attractive" counts both what the actor wants and what rewards or punishes them.

#### Your turn: a faded example

> [!question] Finish the analysis  
> *(Invented case.)* Ben is a building inspector with 300 sites to check this year.
>
> - **Actor:** Ben.
> - **Wants:** to keep his job, avoid trouble and keep buildings safe.
> - **Constraint:** he has time for only 120 thorough inspections. A quick walk-through takes a quarter as long.
> - **Facts:** his monthly report counts "sites visited." Delayed builders complain to local councillors, who then call his boss. A badly built wall might not fail for years.
>
> Fill in: (1) What fraction of sites can he inspect thoroughly? (2) What are his incentives? (3) What will he do? (4) If his boss starts re-checking sites and punishes him for missed faults, what changes?

> [!check]- Answer & Why
>
> 1. $120/300 = 2/5$, or 40%.
> 2. The visit count rewards speed. Complaints punish delay. Blame for a failed wall is distant and uncertain, so it pushes on him only weakly.
> 3. Mostly quick walk-throughs, with thorough checks where danger is obvious. This fills the report and limits complaints.
> 4. He has a reason to be more careful, but **he still has time for only 120 thorough inspections.** He might inspect fewer sites properly and leave the rest waiting, which brings more complaints. Punishment changes what is attractive; it does not create more hours. A real fix may also need more trained inspectors or a shorter list.

### First-Principles Mechanism & Misconceptions

#### Why the tool works

A job description states a goal. It does not supply the hours to meet it, or protect the worker from what happens if they try. People choose while facing all of these at once.

#### Misconception 1: "Officials do what their job description says"

**Predict:** Teachers are supposed to give tests honestly. What happens when school staff face high test-score targets?

**Refute:** In Atlanta, state investigators reported in 2011 that they had confirmed cheating in 44 of 56 schools they examined, naming 178 educators, including 38 principals. Their report traced it mainly to pressure to hit targets in a setting driven by test data. [NPR](https://www.npr.org/sections/thetwo-way/2011/07/06/137655343/governors-report-details-widespread-organized-cheating-in-atlanta-schools)[csmonitor](https://www.csmonitor.com/USA/USA-Update/2015/0401/Atlanta-educators-convicted-of-racketeering-in-test-cheating-scandal)

A testing expert interviewed about the case argued that the targets could not be reached by honest means. In our terms, a constraint blocked the honest route to the target, while incentives still demanded the number. [PBS](https://www.pbs.org/newshour/show/how-some-atlanta-students-are-getting-extra-help-years-after-a-massive-cheating-scandal)

**Repair:** A job description tells you what is *asked*. Wants, incentives and constraints tell you what is *likely*. Likely does not mean forced, and it does not excuse cheating.

This case shows a pattern called **Goodhart's Law**, after the economist Charles Goodhart. In everyday words: once people are rewarded or punished for a number, they tend to find ways to move the number without improving what it was meant to measure.

#### Misconception 2: "Incentives mean money"

**Predict:** If Atlanta had paid no score bonuses, would all the pressure have vanished?

**Refute:** Money was only one possible pull. Job security, praise and public embarrassment matter too. Silence had its own incentive: administrators reportedly ignored staff who reported cheating and sometimes retaliated against them. [edweek](https://edweek.org/leadership/state-investigation-reveals-widespread-cheating-in-atlanta-schools/2011/07)

**Repair:** An incentive is *anything* gained or lost by a choice: pay, job, rank, votes, reputation, friendship, safety or power.

#### A related trap: "Just run the agency like a business"

A firm can set a sales target and also watch whether it is making money. A school has several goals, such as learning, safety and fairness, and no single number captures them all. It also usually cannot turn away the students who are hardest to teach. Private firms can game targets too, but copying their targets into a public agency without checking these limits invites trouble.

#### Where the tool has limits

- **Values count.** Honesty and pride in good work belong on the list of wants. Two people facing the same pressures can choose differently.
- **You can list the wrong wants.** A failed prediction is a reason to recheck your lists.
- **Harsh punishment can feel like a constraint.** If someone *could* act but would pay terribly, still call it an incentive, and note how strong it is.
- **A bad result does not show that someone lacked knowledge.** An official may understand the harm and still choose it.

### Contrasting Cases

#### Same kind of written power, different results

**Georgia, 1832.** In *Worcester v. Georgia*, the US Supreme Court struck down the Georgia laws under which a missionary, Samuel Worcester, had been imprisoned for living on Cherokee land. Georgia ignored the ruling and kept him locked up, and President Andrew Jackson did not step in to enforce it. Worcester was freed in January 1833 after accepting a pardon. [Worcester v. Georgia +2](https://www.georgiaencyclopedia.org/articles/history-archaeology/worcester-v-georgia-1832/)

**Little Rock, 1957.** Federal courts had ordered a high school to admit Black students. The Arkansas governor used state troops to keep nine of them out. President Eisenhower sent US Army soldiers, and the students went in under guard.

|  | Georgia | Little Rock |
| --- | --- | --- |
| Court had ruled | Yes | Yes |
| State leaders resisted | Yes | Yes |
| Court had its own army | No | No |
| President used his power to enforce | **No** | **Yes** |
| Ruling carried out at the time | No | Yes, for those students |

The US separates powers: judges decide, while the executive controls the forces that can make people obey. So the written text alone does not tell you who will get their way. Ask what each actor wants and can actually do.

#### A ruler with little money

*(Invented case.)* A ruler stays in power only while army officers back her. She cannot pay both officers and teachers on time. She will probably pay the officers first, even if she knows schools will suffer. Her strongest incentive is **staying in power**, and her constraint is an empty treasury.

#### Non-example

"The government wants safe food, so food will be safe."

This names no specific **actor**, lists no **incentive** and checks no **constraint**. It states a hope. A usable version starts: "Rosa, the inspector, has time for 150 visits and risks night duty if..."

### Exit Check (Unassisted Production)

> [!question] 1. Recall  
> From memory, what three lists do you make to predict an official's choice? How do you tell an incentive from a constraint?

> [!check]- Answer & Why  
> List what they **want**, what **rewards or punishes** them, and what they **cannot do**, after naming the actor and the options.
>
> Ask: "Could they do it if they badly wanted to?" If not, it is a constraint. If they could but would gain or lose something, it is an incentive. The difference matters because offering a bigger reward will not make an impossible option possible.

> [!question] 2. Sort the facts  
> A school principal must raise reading results. Label each fact as **incentive**, **constraint** or **neither yet**:  
> (a) She has no reading teacher and no money to hire one.  
> (b) She may be removed if scores fall.  
> (c) Her job description says "improve literacy."  
> (d) A newspaper publishes school rankings, and she dreads being last.

> [!check]- Answer & Why
>
> - (a) **Constraint.** Hiring a reading teacher is out of reach.
> - (b) **Incentive.** A punishment is attached to the result.
> - (c) **Neither yet.** It states what is asked. It becomes an incentive only if something follows from meeting or missing it.
> - (d) **Incentive.** Reputation is at stake, with no money involved.

> [!question] 3. New case  
> A police commander will be promoted if *recorded* crime falls. He has no money for more officers. Officers under him decide whether a complaint gets written down and how serious to call it. Nobody checks those records.
>
> Predict what he will encourage. Then propose one change that would alter your prediction, and say what it still would not fix.

> [!check]- Answer & Why  
> **Prediction:** pressure, perhaps unspoken, to record fewer complaints or label them as less serious. Truly reducing crime is hard with no extra officers. Changing records is within reach, rewards him and risks little. This is Goodhart's Law.
>
> **One change:** have outsiders compare police records with a survey asking residents what happened to them, and penalize mismatches. This makes false recording less attractive.
>
> **Still unfixed:** the shortage of officers. Better checking can give truer numbers without producing less crime.

> [!question] 4. Connect back  
> You correctly predict that Mayor Ortiz will announce a study. Have you predicted what the whole government will do about the bus lane?

> [!check]- Answer & Why  
> **No.** The decision passes through many hands. The national road agency, city staff and councillors may each make their own choices. Repeat the analysis for each person whose choice affects the result.

### Retention Anchors

**Core ideas**

- **Actor:** who is choosing.
- **Incentive:** what makes a choice more or less attractive.
- **Constraint:** what puts a choice out of reach.
- **Goodhart's Law:** rewarding a number invites moving the number instead of the real goal.

**Cause and effect**

- Constraints narrow the options; wants and incentives rank what remains.
- A new reward cannot by itself create time, staff or legal power.
- A court ruling changes events only when people with the power to act follow or enforce it.

**Ideas to discard**

- "The job description tells me what they will do."
- "Incentives are money."
- "The written law shows who will get their way."
- "A target that works for a business will work for a public agency."
