# Course Blueprint: Gov 01 - Political Institutions & State Capacity

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen policy reform, coalition breakdown, or bureaucratic failure, diagnose the veto players, selectorate incentives, principal-agent gaps, and implementation constraints unaided.
- **Assumed Prerequisites:** General adult reading comprehension of short narrative accounts, Whole-number arithmetic, simple fractions, and percentages, Everyday experience of following rules, relying on others to do tasks, and making group decisions
- **Detected Pre-Training Gaps:** Branches, levels, and parties in government, and what each does, Agencies, political appointees, career civil servants, and frontline workers, Explaining behavior through actors, incentives, and constraints, Institutions (formal rules and informal norms) versus organizations, Status quo, preferred positions on a line, and comparing distances, Decision thresholds, coalitions, and shares as odds, without probability formalism, Causal mechanisms, counterfactuals, and rival explanations, without statistics

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production
Domain [Political Science | novice]: known=none specified (Teach from first principles; assume no prior exposure in this domain.)

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: One Decision, Many Hands"]
    ch00_it02["ch00.it02: Who Actually Delivers"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Choices Under Constraints"]
    ch00_it01 --> ch00_it03
    ch00_it04["ch00.it04: Rules of the Game and the Players"]
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: Status Quo and Preferred Points"]
    ch00_it03 --> ch00_it05
    ch00_it06["ch00.it06: Counting Who You Need"]
    ch00_it03 --> ch00_it06
    ch00_it07["ch00.it07: Explaining, Not Blaming"]
    ch00_it03 --> ch00_it07
    ch00_it04 --> ch00_it07
    ch01_it01["ch01.it01: The Crop Board: Testing the Ignorance Story"]
    ch00_it03 --> ch01_it01
    ch00_it07 --> ch01_it01
    ch01_it02["ch01.it02: Loud Winners, Scattered Losers"]
    ch01_it01 --> ch01_it02
    ch00_it06 --> ch01_it02
    ch01_it03["ch01.it03: Three Ways a Policy Fails"]
    ch00_it01 --> ch01_it03
    ch00_it02 --> ch01_it03
    ch01_it01 --> ch01_it03
    ch01_it04["ch01.it04: Four Questions for Any Failure"]
    ch01_it02 --> ch01_it04
    ch01_it03 --> ch01_it04
    ch02_it01["ch02.it01: Anatomy of a Government Shutdown"]
    ch00_it01 --> ch02_it01
    ch00_it05 --> ch02_it01
    ch01_it03 --> ch02_it01
    ch02_it02["ch02.it02: Spotting the Veto Players"]
    ch02_it01 --> ch02_it02
    ch00_it04 --> ch02_it02
    ch00_it06 --> ch02_it02
    ch02_it03["ch02.it03: The Zone of Agreement"]
    ch00_it05 --> ch02_it03
    ch02_it02 --> ch02_it03
    ch02_it04["ch02.it04: Why Some Systems Freeze"]
    ch02_it03 --> ch02_it04
    ch02_it05["ch02.it05: Traps Between Levels of Government"]
    ch00_it01 --> ch02_it05
    ch02_it04 --> ch02_it05
    ch03_it01["ch03.it01: The Rat-Tail Bounty"]
    ch00_it03 --> ch03_it01
    ch01_it03 --> ch03_it01
    ch03_it02["ch03.it02: Goodhart's and Campbell's Laws"]
    ch03_it01 --> ch03_it02
    ch03_it03["ch03.it03: Four Ways to Game a Number"]
    ch03_it02 --> ch03_it03
    ch03_it04["ch03.it04: What You Don't Measure Withers"]
    ch03_it03 --> ch03_it04
    ch03_it05["ch03.it05: Building a Harder-to-Game Scorecard"]
    ch03_it04 --> ch03_it05
    ch04_it01["ch04.it01: The Gap Between Order and Action"]
    ch00_it02 --> ch04_it01
    ch03_it04 --> ch04_it01
    ch04_it02["ch04.it02: Wrong Hire or Hidden Slack"]
    ch04_it01 --> ch04_it02
    ch00_it07 --> ch04_it02
    ch04_it03["ch04.it03: Police Patrols and Fire Alarms"]
    ch00_it01 --> ch04_it03
    ch04_it02 --> ch04_it03
    ch04_it04["ch04.it04: Many Bosses, More Slack"]
    ch02_it04 --> ch04_it04
    ch04_it01 --> ch04_it04
    ch04_it05["ch04.it05: Discretion at the Counter"]
    ch00_it02 --> ch04_it05
    ch03_it04 --> ch04_it05
    ch04_it02 --> ch04_it05
    ch04_it06["ch04.it06: Tracing a Delegation Chain"]
    ch04_it03 --> ch04_it06
    ch04_it04 --> ch04_it06
    ch04_it05 --> ch04_it06
    ch05_it01["ch05.it01: Spoils or Merit"]
    ch00_it02 --> ch05_it01
    ch04_it02 --> ch05_it01
    ch05_it02["ch05.it02: Why an Agency Is Not a Firm"]
    ch03_it04 --> ch05_it02
    ch04_it04 --> ch05_it02
    ch05_it03["ch05.it03: What Capacity Is Made Of"]
    ch00_it02 --> ch05_it03
    ch05_it01 --> ch05_it03
    ch05_it04["ch05.it04: Autonomy or Capture"]
    ch01_it02 --> ch05_it04
    ch04_it04 --> ch05_it04
    ch05_it01 --> ch05_it04
    ch05_it05["ch05.it05: Oakland's Chain of Clearances"]
    ch01_it03 --> ch05_it05
    ch02_it01 --> ch05_it05
    ch05_it06["ch05.it06: Likely Steps, Unlikely Success"]
    ch05_it05 --> ch05_it06
    ch00_it06 --> ch05_it06
    ch05_it07["ch05.it07: Launch Day: Auditing a Rollout"]
    ch04_it05 --> ch05_it07
    ch05_it02 --> ch05_it07
    ch05_it03 --> ch05_it07
    ch05_it06 --> ch05_it07
    ch06_it01["ch06.it01: Whom Must a Leader Keep?"]
    ch00_it06 --> ch06_it01
    ch01_it01 --> ch06_it01
    ch02_it02 --> ch06_it01
    ch06_it02["ch06.it02: Envelopes or Roads?"]
    ch06_it01 --> ch06_it02
    ch06_it03["ch06.it03: The Loyalty Norm"]
    ch06_it02 --> ch06_it03
    ch00_it06 --> ch06_it03
    ch06_it04["ch06.it04: Bad Policy, Good Politics"]
    ch06_it03 --> ch06_it04
    ch01_it02 --> ch06_it04
    ch06_it05["ch06.it05: Will the Leader Back the Reform?"]
    ch06_it04 --> ch06_it05
    ch07_it01["ch07.it01: Same Text, Different Power"]
    ch00_it04 --> ch07_it01
    ch02_it02 --> ch07_it01
    ch07_it02["ch07.it02: Separated or Fused Powers"]
    ch07_it01 --> ch07_it02
    ch00_it01 --> ch07_it02
    ch07_it03["ch07.it03: Recounting Veto Players After an Election"]
    ch02_it04 --> ch07_it03
    ch07_it02 --> ch07_it03
    ch07_it04["ch07.it04: Restraint and Hardball"]
    ch00_it04 --> ch07_it04
    ch07_it03 --> ch07_it04
    ch07_it05["ch07.it05: Building a Governing Coalition"]
    ch00_it06 --> ch07_it05
    ch02_it03 --> ch07_it05
    ch07_it02 --> ch07_it05
    ch07_it06["ch07.it06: Why Coalitions Crack"]
    ch06_it03 --> ch07_it06
    ch07_it05 --> ch07_it06
    ch08_it01["ch08.it01: Choosing Lenses and Ranking Causes"]
    ch01_it04 --> ch08_it01
    ch02_it04 --> ch08_it01
    ch04_it06 --> ch08_it01
    ch05_it07 --> ch08_it01
    ch06_it05 --> ch08_it01
    ch07_it06 --> ch08_it01
    ch08_it02["ch08.it02: Unaided Case: A Policy Reform"]
    ch08_it01 --> ch08_it02
    ch08_it03["ch08.it03: Unaided Case: A Coalition Breakdown"]
    ch08_it01 --> ch08_it03
    ch07_it06 --> ch08_it03
    ch08_it04["ch08.it04: Unaided Case: A Bureaucratic Failure"]
    ch08_it01 --> ch08_it04
    ch04_it06 --> ch08_it04
    ch05_it07 --> ch08_it04
    ch08_it05["ch08.it05: Cold Diagnosis: Unlabeled Cases"]
    ch08_it02 --> ch08_it05
    ch08_it03 --> ch08_it05
    ch08_it04 --> ch08_it05
```

## Chapter 0: The Working Parts of a Government Story *(Pre-Training)*

Before any theory, learn to name who acts, what they want, which rules bind them, and how to test an explanation.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | One Decision, Many Hands | `factual` | Policy, Legislative, executive, and judicial roles, National, regional, and local government, Political party | - | 'The government' is a single actor with one mind | - |
| `ch00.it02` | Who Actually Delivers | `factual` | Public agency, Political appointee vs. career civil servant, Frontline worker | ch00.it01 | Elected leaders personally carry out policy; Everyone who works for government is a politician | - |
| `ch00.it03` | Choices Under Constraints | `conceptual` | Actor, Incentive, Constraint | ch00.it01 | Officials simply do what their job description says; Incentives mean money only | - |
| `ch00.it04` | Rules of the Game and the Players | `conceptual` | Institution, Formal rule vs. informal norm, Organization | ch00.it03 | 'Institution' just means a building or organization; Unwritten expectations do not really bind anyone | - |
| `ch00.it05` | Status Quo and Preferred Points | `procedural` | Status quo, Preferred position on a line, Closer-than-status-quo test | ch00.it03 | An actor accepts any move in their preferred direction, even one that overshoots | - |
| `ch00.it06` | Counting Who You Need | `procedural` | Decision threshold, Coalition, Share of a group as odds | ch00.it03 | A larger pool of possible supporters makes each one's place more secure | - |
| `ch00.it07` | Explaining, Not Blaming | `conceptual` | Causal mechanism, Counterfactual question, Rival explanation | ch00.it03, ch00.it04 | Naming a villain explains the outcome; Whatever happened just before must have caused it | - |

## Chapter 1: Why Capable Governments Choose Badly

Many policy failures are chosen or tolerated by informed actors responding to who gains, who loses, and who can act.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | The Crop Board: Testing the Ignorance Story | `conceptual` | Ignorance explanation, Incentive explanation, Information test | ch00.it03, ch00.it07 | Bad policy happens mainly because officials don't know better; Publishing better evidence is enough to end a harmful policy | `scene`: A farmer selling a sack of crop to a state buying station at a low posted price while trucks carry produce to a crowded, restless city, so gainers and losers appear as people in places |
| `ch01.it02` | Loud Winners, Scattered Losers | `conceptual` | Concentrated benefits, Diffuse costs, Free-rider problem | ch01.it01, ch00.it06 | Whatever hurts the majority will be reversed because the majority is larger | - |
| `ch01.it03` | Three Ways a Policy Fails | `mixed` | Adoption failure, Delivery failure, Backfire | ch00.it01, ch00.it02, ch01.it01 | Once a law passes, the policy has happened | - |
| `ch01.it04` | Four Questions for Any Failure | `procedural` | Blocker question, Survival question, Delegation question, Delivery question | ch01.it02, ch01.it03 | One cause is enough to explain any policy failure | - |

## Chapter 2: Deadlock: Who Can Say No?

Policy stays put when no possible change is preferred by every actor whose consent is required.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Anatomy of a Government Shutdown | `conceptual` | Deadlock, Veto player, Default outcome | ch00.it01, ch00.it05, ch01.it03 | Deadlock only happens because politicians are irrational or childish; If talks fail, things always continue as before | `metaphor_illustration`: A door to a new budget with several different locks, each key held by a different actor, and a darkening office on the near side showing the default while the door stays shut |
| `ch02.it02` | Spotting the Veto Players | `procedural` | Institutional veto player, Partisan veto player, Agenda setter | ch02.it01, ch00.it04, ch00.it06 | Only actors named in the constitution can block change; Everyone with a loud opinion is a veto player | - |
| `ch02.it03` | The Zone of Agreement | `procedural` | Acceptance range, Win set, Agenda-setter advantage | ch00.it05, ch02.it02 | Splitting the difference between two sides always passes; The final policy lands at the average of everyone's preferences | - |
| `ch02.it04` | Why Some Systems Freeze | `conceptual` | Number of veto players, Distance between veto players, Policy stability | ch02.it03 | More checks and balances always produce better policy | `comparison`: Two rooms with the same crate: two movers who favor nearby corners easily agree on a new spot, while four who each want it nearer a different wall find no spot all accept |
| `ch02.it05` | Traps Between Levels of Government | `mixed` | Intergovernmental veto, Joint-decision trap, Blame shifting | ch00.it01, ch02.it04 | A national government can always order lower levels to comply; Sharing responsibility across levels speeds up solutions | - |

## Chapter 3: When the Number Becomes the Goal

Attach rewards to a measure and people improve the measure, sometimes by damaging what it was meant to track.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | The Rat-Tail Bounty | `conceptual` | Proxy measure, Gaming, Perverse incentive | ch00.it03, ch01.it03 | A clear numeric target guarantees progress toward the goal | `scene`: A bounty desk busily paying for rat tails while live tailless rats scurry past the window, the tally rising as the problem grows |
| `ch03.it02` | Goodhart's and Campbell's Laws | `conceptual` | Goodhart's Law, Campbell's Law, High-stakes pressure | ch03.it01 | A precise enough metric cannot be gamed; Only dishonest people game numbers | - |
| `ch03.it03` | Four Ways to Game a Number | `mixed` | Record falsification, Cream-skimming, Threshold bunching, Reclassification | ch03.it02 | Better numbers mean better service | - |
| `ch03.it04` | What You Don't Measure Withers | `conceptual` | Multitasking, Unmeasured output, Effort substitution | ch03.it03 | Rewarding one good behavior leaves other duties unchanged; Public servants can be paid on commission like salespeople | - |
| `ch03.it05` | Building a Harder-to-Game Scorecard | `procedural` | Paired measures, Random audit, Qualitative review | ch03.it04 | The cure for gaming is to stop measuring; A well-designed metric is game-proof | - |

## Chapter 4: Delegation Gaps and Oversight

Principals must rely on agents whose goals and knowledge differ from theirs, and oversight narrows but never erases that gap.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | The Gap Between Order and Action | `conceptual` | Principal and agent, Goal divergence, Information asymmetry | ch00.it02, ch03.it04 | If an agency drifts, its staff must be corrupt or disloyal; Giving an order is the same as getting it done | `annotated_object`: A cutaway building where the principal's office has one small window onto a busy workshop, leaving most of the agent's work outside the line of sight |
| `ch04.it02` | Wrong Hire or Hidden Slack | `conceptual` | Adverse selection, Moral hazard, Bureaucratic drift | ch04.it01, ch00.it07 | Careful hiring removes the need to monitor | - |
| `ch04.it03` | Police Patrols and Fire Alarms | `mixed` | Police-patrol oversight, Fire-alarm oversight, Advance (ex ante) procedural control | ch00.it01, ch04.it02 | Overseers who don't constantly inspect aren't overseeing; Once citizens can complain, problems get fixed | - |
| `ch04.it04` | Many Bosses, More Slack | `conceptual` | Multiple principals, Conflicting mandates, Discretion zone | ch02.it04, ch04.it01 | More overseers always means tighter control | - |
| `ch04.it05` | Discretion at the Counter | `conceptual` | Street-level discretion, Coping routines, Policy as delivered | ch00.it02, ch03.it04, ch04.it02 | Frontline staff simply apply the written rules | - |
| `ch04.it06` | Tracing a Delegation Chain | `procedural` | Delegation chain, Weakest link, Gap-to-remedy matching | ch04.it03, ch04.it04, ch04.it05 | More monitoring fixes every delegation problem | - |

## Chapter 5: Can the State Deliver? Capacity and Implementation

Delivery depends on who staffs the state, what it can see and reach, and how many fragile handoffs separate a decision from a citizen.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Spoils or Merit | `mixed` | Patronage appointment, Merit recruitment, Tenure protection | ch00.it02, ch04.it02 | Job protection mainly breeds laziness; Loyal appointees always carry out a leader's goals better | - |
| `ch05.it02` | Why an Agency Is Not a Firm | `conceptual` | Multiple vague goals, Missing profit signal, Captive clientele, Fairness and process obligations | ch03.it04, ch04.it04 | Public agencies can be managed like private firms; Red tape exists only because bureaucrats like paperwork | `comparison`: A coffee shop with one owner, a till, and customers free to walk next door, beside a licensing office with a thick rulebook, several overseers, and a queue with nowhere else to go |
| `ch05.it03` | What Capacity Is Made Of | `conceptual` | State capacity, Legibility, Territorial reach, Professional expertise | ch00.it02, ch05.it01 | A bigger budget or payroll automatically means more capacity; A strong state just means a coercive one | `concept_diagram`: A territory seen through a state registry: some households recorded and connected by road, others missing from the ledger or cut off, so programs cannot find or reach them |
| `ch05.it04` | Autonomy or Capture | `conceptual` | Bureaucratic autonomy, Regulatory capture, Embedded autonomy | ch01.it02, ch04.it04, ch05.it01 | Agencies stay honest only by cutting all contact with those they regulate | - |
| `ch05.it05` | Oakland's Chain of Clearances | `mixed` | Clearance point, Implementation chain, Compounding delay | ch01.it03, ch02.it01 | Implementation fails only when someone sabotages it | - |
| `ch05.it06` | Likely Steps, Unlikely Success | `procedural` | Per-step success rate, Multiplying across steps | ch05.it05, ch00.it06 | If every step is 90% likely, the whole program is about 90% likely | - |
| `ch05.it07` | Launch Day: Auditing a Rollout | `mixed` | Single accountable integrator, Capacity bottleneck, Pilot-to-scale gap | ch04.it05, ch05.it02, ch05.it03, ch05.it06 | A successful pilot guarantees success at scale; Big technology failures come from bad code alone | - |

## Chapter 6: Staying in Power: Selectorate Incentives

Leaders survive by keeping an essential group loyal, and that group's size shapes whether they buy loyalty privately or serve the public.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Whom Must a Leader Keep? | `conceptual` | Selectorate, Winning coalition, Regime survival | ch00.it06, ch01.it01, ch02.it02 | Dictators rule alone and need no one; In a democracy the winning coalition is every citizen | `metaphor_illustration`: A leader's chair resting on a few load-bearing pillars amid a much larger crowd: the chair tips if pillars leave, while most of the crowd bears no weight |
| `ch06.it02` | Envelopes or Roads? | `mixed` | Private goods to supporters, Public goods, Private share per supporter | ch06.it01 | Large-coalition leaders provide public goods mainly because they are more virtuous | - |
| `ch06.it03` | The Loyalty Norm | `procedural` | Challenger's promise, Loyalty norm | ch06.it02, ch00.it06 | Supporters abandon a leader as soon as policy turns bad | - |
| `ch06.it04` | Bad Policy, Good Politics | `conceptual` | Survival-driven harmful policy, Income independent of citizens | ch06.it03, ch01.it02 | A leader presiding over economic decline must simply be incompetent | - |
| `ch06.it05` | Will the Leader Back the Reform? | `procedural` | Elite defection threat, Mass uprising threat, Removal channel | ch06.it04 | Leaders adopt any reform that grows the economy | - |

## Chapter 7: Paper Rules, Real Power

Constitutions name offices, but parties, majorities, and unwritten norms shape who actually holds power and when coalitions break.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Same Text, Different Power | `conceptual` | Formal power, Effective power, Dominant party | ch00.it04, ch02.it02 | The constitutional text tells you who holds power | `comparison`: The identical three-branch building drawn twice: one with a single party's color in every office and inner doors propped open, one with offices split and doors that must be negotiated |
| `ch07.it02` | Separated or Fused Powers | `mixed` | Presidential separation of powers, Parliamentary fusion of powers, Confidence vote, Semi-presidential hybrid | ch07.it01, ch00.it01 | Parliamentary governments face no checks on power | - |
| `ch07.it03` | Recounting Veto Players After an Election | `procedural` | Party discipline, Divided government and cohabitation, Absorbed veto player | ch02.it04, ch07.it02 | Each branch or chamber is always a separate veto player | - |
| `ch07.it04` | Restraint and Hardball | `conceptual` | Forbearance, Constitutional hardball, Informal channel of power | ch00.it04, ch07.it03 | If an action is legal, the institutions are working as intended | - |
| `ch07.it05` | Building a Governing Coalition | `procedural` | Minimal winning coalition, Policy-connected coalition, Portfolio bargaining | ch00.it06, ch02.it03, ch07.it02 | The largest party automatically leads the government | - |
| `ch07.it06` | Why Coalitions Crack | `conceptual` | Outside option, Pivotal partner, Credible exit threat | ch06.it03, ch07.it05 | Coalitions collapse mainly because leaders dislike each other | - |

## Chapter 8: The Full Diagnosis

Combine veto players, survival incentives, delegation gaps, and delivery constraints, then test rival explanations on cases never seen before.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Choosing Lenses and Ranking Causes | `procedural` | Lens triage, Binding constraint, Rival-lens test | ch01.it04, ch02.it04, ch04.it06, ch05.it07, ch06.it05, ch07.it06 | Every lens matters equally in every case | `scene`: One busy, unlabeled reform scene with a clue for each lens (a split chamber, a leader glancing at a few backers, a scoreboard being polished, an overloaded service counter) for learners to mark up |
| `ch08.it02` | Unaided Case: A Policy Reform | `procedural` | Feasibility forecast, Loser compensation, Reform sequencing | ch08.it01 | A technically sound design guarantees adoption and success | - |
| `ch08.it03` | Unaided Case: A Coalition Breakdown | `procedural` | Trigger vs. underlying cause, Successor-government forecast | ch08.it01, ch07.it06 | The scandal or quarrel just before a collapse is its cause | - |
| `ch08.it04` | Unaided Case: A Bureaucratic Failure | `procedural` | System diagnosis vs. blame, Layered failure | ch08.it01, ch04.it06, ch05.it07 | Replacing the responsible official fixes the failure | - |
| `ch08.it05` | Cold Diagnosis: Unlabeled Cases | `procedural` | Case-type recognition, Disconfirming evidence | ch08.it02, ch08.it03, ch08.it04 | One confident story beats a ranked diagnosis that admits gaps | - |
