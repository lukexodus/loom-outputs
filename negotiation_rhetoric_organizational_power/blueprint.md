# Course Blueprint: Negotiation, Rhetoric & Organizational Power

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen multi-party negotiation, executive memo, organizational change conflict, or PR crisis, diagnose BATNA leverage, hidden incentives, rhetorical framing, and coalition dynamics unaided.
- **Assumed Prerequisites:** reading everyday English prose such as emails, news accounts, and short memos, basic arithmetic including percentages, reading a simple table, everyday experience of bargaining, disagreeing, and working in a group
- **Detected Pre-Training Gaps:** how organizations assign authority: reporting lines, sign-off, stakeholders, scoring options, including non-money terms, against a fallback, valuing an uncertain outcome with a weighted average derived from counted cases, splitting an argument into claim, reason, and unstated assumption, separating what was said or done from what is inferred about motives

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Who Reports, Who Signs, Who Gets Hit"]
    ch00_it02["ch00.it02: Better Than What? Two Job Offers and a Do-Nothing Option"]
    ch00_it03["ch00.it03: Pricing a Maybe: Should the Freelancer Sue?"]
    ch00_it02 --> ch00_it03
    ch00_it04["ch00.it04: Taking a Pitch Apart"]
    ch00_it05["ch00.it05: Said, Done, or Guessed?"]
    ch00_it04 --> ch00_it05
    ch01_it01["ch01.it01: The Lease That Would Not Close"]
    ch00_it05 --> ch01_it01
    ch01_it02["ch01.it02: BATNA: The Best You Can Do Without Them"]
    ch00_it02 --> ch01_it02
    ch01_it01 --> ch01_it02
    ch01_it03["ch01.it03: Reservation Points and the Zone of Agreement"]
    ch01_it02 --> ch01_it03
    ch01_it04["ch01.it04: Reading the Other Side's Exits"]
    ch00_it03 --> ch01_it04
    ch00_it05 --> ch01_it04
    ch01_it03 --> ch01_it04
    ch01_it05["ch01.it05: Moving the Exits: The Supplier With One Customer"]
    ch01_it04 --> ch01_it05
    ch02_it01["ch02.it01: Forty Rounds Over One Number"]
    ch01_it03 --> ch02_it01
    ch02_it02["ch02.it02: 'Final Offer' and Other Corners"]
    ch01_it05 --> ch02_it02
    ch02_it01 --> ch02_it02
    ch02_it03["ch02.it03: The Payment-Terms Standoff"]
    ch00_it04 --> ch02_it03
    ch01_it03 --> ch02_it03
    ch02_it04["ch02.it04: Trade What Is Cheap to You for What Is Dear to Them"]
    ch00_it02 --> ch02_it04
    ch02_it03 --> ch02_it04
    ch02_it05["ch02.it05: Win-Win, and Then the Fight"]
    ch01_it05 --> ch02_it05
    ch02_it01 --> ch02_it05
    ch02_it04 --> ch02_it05
    ch02_it06["ch02.it06: The Negotiator's Dilemma"]
    ch02_it05 --> ch02_it06
    ch03_it01["ch03.it01: The Deal Both Firms Wanted and Nobody Signed"]
    ch00_it01 --> ch03_it01
    ch02_it03 --> ch03_it01
    ch03_it02["ch03.it02: The Agent Who Wants You to Say Yes"]
    ch00_it02 --> ch03_it02
    ch03_it01 --> ch03_it02
    ch03_it03["ch03.it03: The Table Behind the Table"]
    ch01_it03 --> ch03_it03
    ch03_it02 --> ch03_it03
    ch03_it04["ch03.it04: When the Number Becomes the Job"]
    ch03_it01 --> ch03_it04
    ch03_it05["ch03.it05: Autopsy of a Stalled Deal"]
    ch02_it02 --> ch03_it05
    ch02_it06 --> ch03_it05
    ch03_it03 --> ch03_it05
    ch03_it04 --> ch03_it05
    ch04_it01["ch04.it01: The Flawless Consolidation Plan That Died"]
    ch00_it04 --> ch04_it01
    ch03_it01 --> ch04_it01
    ch04_it02["ch04.it02: When the Conclusion Is About Me"]
    ch04_it01 --> ch04_it02
    ch04_it03["ch04.it03: Same Facts, Different Question"]
    ch00_it04 --> ch04_it03
    ch04_it02 --> ch04_it03
    ch04_it04["ch04.it04: Who Speaks, What Is at Stake, Why It Follows"]
    ch04_it03 --> ch04_it04
    ch04_it05["ch04.it05: Change the Cost of Yes, Not Just the Words"]
    ch02_it02 --> ch04_it05
    ch03_it02 --> ch04_it05
    ch04_it04 --> ch04_it05
    ch05_it01["ch05.it01: The Realignment Memo Read Four Ways"]
    ch00_it01 --> ch05_it01
    ch04_it03 --> ch05_it01
    ch05_it02["ch05.it02: 'Reductions Will Be Implemented'"]
    ch05_it01 --> ch05_it02
    ch05_it03["ch05.it03: What the Memo Does Not Say"]
    ch00_it05 --> ch05_it03
    ch05_it02 --> ch05_it03
    ch05_it04["ch05.it04: The Memo as a Move"]
    ch02_it02 --> ch05_it04
    ch05_it01 --> ch05_it04
    ch05_it05["ch05.it05: Cold Read: Dissect an Unseen Memo"]
    ch03_it01 --> ch05_it05
    ch04_it04 --> ch05_it05
    ch05_it03 --> ch05_it05
    ch05_it04 --> ch05_it05
    ch06_it01["ch06.it01: The VP Who Could Not Get a Server"]
    ch00_it01 --> ch06_it01
    ch00_it05 --> ch06_it01
    ch06_it02["ch06.it02: Power Is Dependence"]
    ch01_it02 --> ch06_it02
    ch06_it01 --> ch06_it02
    ch06_it03["ch06.it03: Brokers and Gatekeepers"]
    ch06_it02 --> ch06_it03
    ch06_it04["ch06.it04: Killed Without a Single No"]
    ch06_it03 --> ch06_it04
    ch06_it05["ch06.it05: Draw the Real Map"]
    ch00_it05 --> ch06_it05
    ch06_it04 --> ch06_it05
    ch07_it01["ch07.it01: The Reorg That Moved Every Box and Changed Nothing"]
    ch03_it01 --> ch07_it01
    ch06_it01 --> ch07_it01
    ch07_it02["ch07.it02: Leave, Speak Up, or Drag Your Feet"]
    ch01_it02 --> ch07_it02
    ch07_it01 --> ch07_it02
    ch07_it03["ch07.it03: Counting to Enough"]
    ch00_it01 --> ch07_it03
    ch06_it04 --> ch07_it03
    ch07_it04["ch07.it04: The Member Both Sides Court"]
    ch01_it05 --> ch07_it04
    ch07_it03 --> ch07_it04
    ch07_it05["ch07.it05: Whom to Call First"]
    ch04_it05 --> ch07_it05
    ch07_it04 --> ch07_it05
    ch07_it06["ch07.it06: Post-Mortem Before the Fact"]
    ch05_it05 --> ch07_it06
    ch06_it05 --> ch07_it06
    ch07_it02 --> ch07_it06
    ch07_it05 --> ch07_it06
    ch08_it01["ch08.it01: Three Statements That Made It Worse"]
    ch04_it03 --> ch08_it01
    ch05_it02 --> ch08_it01
    ch08_it02["ch08.it02: Deny, Diminish, or Repair"]
    ch00_it03 --> ch08_it02
    ch05_it03 --> ch08_it02
    ch08_it01 --> ch08_it02
    ch08_it03["ch08.it03: Inside the War Room"]
    ch03_it02 --> ch08_it03
    ch07_it04 --> ch08_it03
    ch08_it02 --> ch08_it03
    ch08_it04["ch08.it04: One Method, Mixed Case"]
    ch03_it05 --> ch08_it04
    ch05_it05 --> ch08_it04
    ch07_it06 --> ch08_it04
    ch08_it03 --> ch08_it04
    ch08_it05["ch08.it05: Capstone: The Merger, the Memo, and the Recall"]
    ch08_it04 --> ch08_it05
```

## Chapter 0: Groundwork: Authority, Scores, Odds, and Arguments *(Pre-Training)*

Every later case needs five tools: who can decide, what an option is worth, what a gamble is worth, what an argument assumes, and what the evidence shows.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Who Reports, Who Signs, Who Gets Hit | `factual` | reporting line, sign-off authority, stakeholder | reading everyday English prose such as emails, news accounts, and short memos | The most senior person present can approve anything; Only people with a formal role in a decision are stakeholders | - |
| `ch00.it02` | Better Than What? Two Job Offers and a Do-Nothing Option | `procedural` | gain over a fallback, money-equivalent scoring | basic arithmetic including percentages, reading a simple table | The bigger headline number is the better offer; Terms without a price tag cannot be compared and can be ignored | - |
| `ch00.it03` | Pricing a Maybe: Should the Freelancer Sue? | `procedural` | chance as a count out of many tries, weighted average of outcomes | ch00.it02 | The most likely outcome is what the gamble is worth; A 70% chance of winning means this case will be won | - |
| `ch00.it04` | Taking a Pitch Apart | `conceptual` | claim, supporting reason, unstated assumption | reading everyday English prose such as emails, news accounts, and short memos | Confident wording counts as a reason; If every stated fact is true, the conclusion must be true | - |
| `ch00.it05` | Said, Done, or Guessed? | `mixed` | observation versus inference, rival explanation | ch00.it04 | A stated motive is the real motive; A hidden motive that fits the story is thereby shown to be true | - |

## Chapter 1: Walking Away: Where Leverage Lives

Leverage comes largely from what each side can do if there is no deal, not from who sounds toughest at the table.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | The Lease That Would Not Close | `conceptual` | leverage, no-deal consequence | everyday experience of bargaining, disagreeing, and working in a group, ch00.it05 | The richer or bigger party automatically holds the power; The most stubborn negotiator has the most leverage | - |
| `ch01.it02` | BATNA: The Best You Can Do Without Them | `mixed` | BATNA (best alternative to a negotiated agreement), aspiration versus alternative | ch00.it02, ch01.it01 | My BATNA is the outcome I am aiming for; Any fallback I can imagine counts, whether or not I could carry it out | `metaphor_illustration`: Two people at a table, each with an open door behind them: one door leads to a ready second café site, the other to a bare brick wall. What lies through the door, not the person's size or suit, sets leverage. |
| `ch01.it03` | Reservation Points and the Zone of Agreement | `procedural` | reservation point, zone of possible agreement (ZOPA), surplus | ch01.it02 | Two reasonable parties can always find a deal; The reservation point is the opening offer | - |
| `ch01.it04` | Reading the Other Side's Exits | `mixed` | estimated range for the other side's limit, bluff versus verifiable alternative | ch00.it03, ch00.it05, ch01.it03 | Whatever the other side says its alternative is, it is; If their limit cannot be known exactly, estimating it is pointless | - |
| `ch01.it05` | Moving the Exits: The Supplier With One Customer | `procedural` | BATNA improvement, weakening the other side's alternative, uneven time pressure | ch01.it04 | Leverage is a fixed property of the parties; Claiming a rival offer you do not have is as good as having one | - |

## Chapter 2: A Bigger Pie Still Has to Be Cut

Trading on different priorities can enlarge what is available, but the parties still compete over who gets the gain.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Forty Rounds Over One Number | `conceptual` | distributive (fixed-total) bargaining, anchor, concession pattern | ch01.it03 | The first offer does not matter because the price ends at true value; Splitting the difference is automatically fair | - |
| `ch02.it02` | 'Final Offer' and Other Corners | `mixed` | threat credibility, commitment tactic, face-saving exit | ch01.it05, ch02.it01 | The harshest threat is the most effective; Cornering the other side forces agreement | - |
| `ch02.it03` | The Payment-Terms Standoff | `conceptual` | position, interest | ch00.it04, ch01.it03 | Once interests are uncovered, they turn out to be compatible; Asking why reliably produces a candid answer | - |
| `ch02.it04` | Trade What Is Cheap to You for What Is Dear to Them | `procedural` | priority difference, package trade (logrolling), joint value | ch00.it02, ch02.it03 | Meeting halfway on each issue is the best possible deal; Any gain for me on an issue makes the other side worse off overall | - |
| `ch02.it05` | Win-Win, and Then the Fight | `conceptual` | no-waste deal, claiming the created value | ch01.it05, ch02.it01, ch02.it04 | Creating value makes distributive conflict disappear; Claiming tactics belong only to unsophisticated win-lose negotiators | `comparison`: Two panels with the same two people: first they tug over a small loaf; then, after a smart trade, over a visibly larger loaf, with both hands still on the knife. |
| `ch02.it06` | The Negotiator's Dilemma | `mixed` | negotiator's dilemma, equivalent package offers, reciprocal disclosure | ch02.it05 | With a friendly counterpart, full transparency is always wise; Revealing nothing is always the safe choice | - |

## Chapter 3: Behind the Table: Hidden Incentives and Deadlock

Organizations do not negotiate by themselves; people with bonuses, bosses, and constituencies do.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | The Deal Both Firms Wanted and Nobody Signed | `conceptual` | individual incentive, gap between firm and personal interest | ch00.it01, ch02.it03 | A company negotiates as one mind with one interest; Stalling that hurts the firm proves the staller is irrational | - |
| `ch03.it02` | The Agent Who Wants You to Say Yes | `mixed` | principal and agent, information asymmetry | ch00.it02, ch03.it01 | Someone paid a percentage wants exactly what I want; A hidden incentive implies dishonesty | - |
| `ch03.it03` | The Table Behind the Table | `conceptual` | ratification, set of approvable deals | ch01.it03, ch03.it02 | A handshake between negotiators closes the deal; Less freedom to concede always means a weaker hand | `concept_diagram`: A bargaining room with a door on each side into a back room where that negotiator's approvers sit; a proposed deal must fit through both doors, and one doorway is much narrower. |
| `ch03.it04` | When the Number Becomes the Job | `conceptual` | proxy metric, metric gaming | ch03.it01 | If the metric improved, the thing it was meant to measure improved; Only bad employees game metrics | - |
| `ch03.it05` | Autopsy of a Stalled Deal | `procedural` | deadlock type, discriminating evidence | ch02.it02, ch02.it06, ch03.it03, ch03.it04 | Every deadlock is cured by more concessions; A stall has exactly one cause | - |

## Chapter 4: Why the Better Argument Lost

Listeners weigh what accepting a conclusion would cost them, and that cost colors how they judge the reasons.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | The Flawless Consolidation Plan That Died | `conceptual` | cost of agreeing, argument quality versus acceptance | ch00.it04, ch03.it01 | A sound argument with good data persuades reasonable people whatever their stake; Those who reject evidence simply did not understand it | - |
| `ch04.it02` | When the Conclusion Is About Me | `conceptual` | identity threat, motivated reasoning | ch04.it01 | Enough facts will overcome identity-based resistance; Only emotional or uneducated people reason this way | `comparison`: The same chart shown to two colleagues: one with nothing at stake leans in; the other, whose team built the criticized system, folds their arms and hunts for a flaw in one data point. |
| `ch04.it03` | Same Facts, Different Question | `mixed` | frame, gain versus loss framing, problem definition | ch00.it04, ch04.it02 | Framing is spin added after the facts are settled; A perfectly neutral wording exists and would end the dispute | `metaphor_illustration`: One factory yard seen through two differently placed window frames: one shows workers arriving for retained jobs, the other shows workers carrying boxes out. |
| `ch04.it04` | Who Speaks, What Is at Stake, Why It Follows | `conceptual` | ethos (speaker credibility), pathos (felt stakes), logos (reasoning) | ch04.it03 | Emotional appeals are manipulation while logic is neutral; A job title alone gives credibility | - |
| `ch04.it05` | Change the Cost of Yes, Not Just the Words | `procedural` | identity-safe path to agreement, incentive redesign, trusted messenger | ch02.it02, ch03.it02, ch04.it04 | Persuasion is mainly a matter of better wording; Acknowledging the listener's concern weakens the case | - |

## Chapter 5: Reading the Executive Memo

A memo is a move aimed at several audiences, and its grammar, hedges, and silences are evidence.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | The Realignment Memo Read Four Ways | `conceptual` | layered audiences, signal | ch00.it01, ch04.it03 | A memo means only what its words literally say; A memo has one intended reader | - |
| `ch05.it02` | 'Reductions Will Be Implemented' | `procedural` | agentless sentence, nominalization (action turned into a noun), euphemism | ch05.it01 | Passive voice is only a style flaw; Vague wording is always accidental | `metaphor_illustration`: A stage spotlight falls on a lever being pulled while the person pulling it stands just outside the light. |
| `ch05.it03` | What the Memo Does Not Say | `mixed` | strategic omission, hedge versus commitment, strategic ambiguity | ch00.it05, ch05.it02 | Silence on a topic means it is not an issue; 'No current plans' is a promise | - |
| `ch05.it04` | The Memo as a Move | `conceptual` | public commitment, preemption, fait accompli | ch02.it02, ch05.it01 | Memos merely report decisions; Announcing a change makes it happen | - |
| `ch05.it05` | Cold Read: Dissect an Unseen Memo | `procedural` | actor-audience audit, rival reading | ch03.it01, ch04.it04, ch05.it03, ch05.it04 | The most cynical reading is the most accurate; Naming the rhetorical devices completes the diagnosis | - |

## Chapter 6: The Org Chart Is Not the Power Map

Real power follows whom others depend on and cannot route around, which the formal chart shows only in part.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | The VP Who Could Not Get a Server | `conceptual` | formal authority, informal influence | ch00.it01, ch00.it05 | The org chart shows who has power; A senior title guarantees compliance | `comparison`: Left: a framed org chart with the VP near the top. Right: the office that afternoon, with a queue at a mid-level infrastructure lead's desk and the VP's request waiting in a tray. |
| `ch06.it02` | Power Is Dependence | `conceptual` | dependence, substitutability | ch01.it02, ch06.it01 | Power is a personality trait such as confidence; A person has power in general rather than over particular people on particular matters | - |
| `ch06.it03` | Brokers and Gatekeepers | `mixed` | network tie, broker, gatekeeper | ch06.it02 | Information flows along reporting lines; The person with the most contacts is always the most powerful | - |
| `ch06.it04` | Killed Without a Single No | `conceptual` | veto player, agenda control, default | ch06.it03 | If nobody openly opposes a plan, it has support; Only the final decision maker matters | - |
| `ch06.it05` | Draw the Real Map | `procedural` | power map, evidence grade for each link | ch00.it05, ch06.it04 | Informal power makes formal authority irrelevant; A power map stays true once drawn | - |

## Chapter 7: Coalitions and the Failed Reorganization

A change succeeds only if enough of the right people back it and carry it out, and those who lose by it have options.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | The Reorg That Moved Every Box and Changed Nothing | `conceptual` | winners and losers of a change, dependence on implementers | ch03.it01, ch06.it01 | Redrawing reporting lines changes how work gets done; Resistance to change is mostly fear or poor communication | - |
| `ch07.it02` | Leave, Speak Up, or Drag Your Feet | `conceptual` | exit, voice, quiet noncompliance | ch01.it02, ch07.it01 | Silence means acceptance; Open complaint is the most damaging response to a change | - |
| `ch07.it03` | Counting to Enough | `procedural` | coalition, winning coalition, blocking coalition | ch00.it01, ch06.it04 | The largest party controls the outcome; Everyone who shares a goal will join the coalition for it | - |
| `ch07.it04` | The Member Both Sides Court | `mixed` | pivotal member, rival-coalition offer | ch01.it05, ch07.it03 | Shares of the gain simply follow size or contribution; A coalition, once formed, stays together | `concept_diagram`: A stakeholder terrain where distance shows closeness of interests; loops enclose possible winning coalitions, and one member sits in their overlap, courted from both sides. |
| `ch07.it05` | Whom to Call First | `procedural` | sequencing, bandwagon effect, side payment | ch04.it05, ch07.it04 | Presenting to everyone at once is always the fairest and most effective route; Side payments have to be money | - |
| `ch07.it06` | Post-Mortem Before the Fact | `procedural` | failure-point forecast, coalition repair plan | ch05.it05, ch06.it05, ch07.it02, ch07.it05 | Better communication alone can fix a change that creates losers; A well-designed plan can make every stakeholder a winner | - |

## Chapter 8: Crisis Communication and the Full Diagnosis

A crisis packs every lens into a few public sentences, then tests whether your diagnosis predicted what happened next.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Three Statements That Made It Worse | `conceptual` | crisis audiences, responsibility attribution | ch04.it03, ch05.it02 | Saying as little as possible is always safest; The facts will speak for themselves | `scene`: A spokesperson at one microphone while an affected parent, a frontline employee, a regulator, and an investor react differently to the same sentence. |
| `ch08.it02` | Deny, Diminish, or Repair | `mixed` | denial, diminishing responsibility, repair through apology and corrective action | ch00.it03, ch05.it03, ch08.it01 | A firm denial safely buys time; The legally safest wording is also the safest for trust | - |
| `ch08.it03` | Inside the War Room | `conceptual` | statement as internal compromise, legal-reputation conflict | ch03.it02, ch07.it04, ch08.it02 | A bad statement means the communications team is incompetent; An organization speaks with one voice | - |
| `ch08.it04` | One Method, Mixed Case | `procedural` | diagnostic sequence, decisive lens | ch03.it05, ch05.it05, ch07.it06, ch08.it03 | Every framework matters equally in every case; Filling in every heading is the same as explaining the outcome | - |
| `ch08.it05` | Capstone: The Merger, the Memo, and the Recall | `procedural` | falsifiable forecast, second-order effect | ch08.it04 | A move that satisfies one party leaves the others unaffected; A story that explains the past has thereby predicted the future | - |
