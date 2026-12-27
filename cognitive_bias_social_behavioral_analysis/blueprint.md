# Course Blueprint: Cognitive Bias & Social Behavioral Analysis

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen consumer campaign, pricing frame, group failure, or viral narrative, diagnose the cognitive heuristics, memory limits, and social-influence mechanisms driving behavior unaided.
- **Assumed Prerequisites:** Reading and writing short descriptions of everyday events, Whole-number arithmetic: adding, subtracting, multiplying, dividing, Everyday experience shopping, joining groups, and seeing shared posts
- **Detected Pre-Training Gaps:** Separating observed behavior from proposed explanations, Controlled comparison, random assignment, and confounds, Proportions, percentage points, and natural-frequency counting, Probability as long-run share and expected value, Chance variation, sample size, and replication

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: What People Did Versus Why They Did It"]
    ch00_it02["ch00.it02: Fair Comparisons: Changing One Thing at a Time"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Counting People: Proportions and Natural Frequencies"]
    ch00_it04["ch00.it04: Chance and Expected Value From a Tally"]
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: Signal or Noise: Sample Size and Repeat Studies"]
    ch00_it02 --> ch00_it05
    ch00_it03 --> ch00_it05
    ch01_it01["ch01.it01: Two Labels, One Package: Equivalent Frames"]
    ch00_it02 --> ch01_it01
    ch00_it03 --> ch01_it01
    ch01_it02["ch01.it02: Gain or Loss Compared With What?"]
    ch01_it01 --> ch01_it02
    ch01_it03["ch01.it03: Sure Thing or Gamble: The Reversal"]
    ch00_it04 --> ch01_it03
    ch01_it02 --> ch01_it03
    ch01_it04["ch01.it04: Owning It Raises the Price"]
    ch00_it02 --> ch01_it04
    ch01_it02 --> ch01_it04
    ch01_it05["ch01.it05: Frame Audit: Neutralize and Flip a Message"]
    ch00_it02 --> ch01_it05
    ch01_it01 --> ch01_it05
    ch01_it03 --> ch01_it05
    ch01_it04 --> ch01_it05
    ch02_it01["ch02.it01: A Number You Should Ignore: Anchoring"]
    ch00_it02 --> ch02_it01
    ch01_it02 --> ch02_it01
    ch02_it02["ch02.it02: The Option Nobody Picks: Decoys and Middles"]
    ch00_it03 --> ch02_it02
    ch01_it02 --> ch02_it02
    ch02_it03["ch02.it03: The Box Already Ticked: Defaults"]
    ch00_it02 --> ch02_it03
    ch01_it02 --> ch02_it03
    ch01_it04 --> ch02_it03
    ch02_it04["ch02.it04: Fees at the Till: Drip and Partitioned Pricing"]
    ch00_it03 --> ch02_it04
    ch02_it01 --> ch02_it04
    ch02_it05["ch02.it05: Free and 99: Numbers That Punch Above Their Value"]
    ch00_it02 --> ch02_it05
    ch02_it04 --> ch02_it05
    ch02_it06["ch02.it06: Money Already Gone: Sunk Costs and Mental Accounts"]
    ch01_it02 --> ch02_it06
    ch01_it04 --> ch02_it06
    ch02_it07["ch02.it07: Pricing Page Teardown"]
    ch02_it01 --> ch02_it07
    ch02_it02 --> ch02_it07
    ch02_it03 --> ch02_it07
    ch02_it04 --> ch02_it07
    ch02_it05 --> ch02_it07
    ch02_it06 --> ch02_it07
    ch03_it01["ch03.it01: The Narrow Gate: Attention and Capacity"]
    ch00_it02 --> ch03_it01
    ch03_it02["ch03.it02: First and Last: Order and Delay"]
    ch03_it01 --> ch03_it02
    ch03_it03["ch03.it03: Memory Rebuilds: Wording Changes Recall"]
    ch01_it01 --> ch03_it03
    ch03_it01 --> ch03_it03
    ch03_it04["ch03.it04: Familiar Feels True: Repetition and Fluency"]
    ch00_it02 --> ch03_it04
    ch03_it03 --> ch03_it04
    ch03_it05["ch03.it05: The Experience You Remember: Peaks and Endings"]
    ch03_it02 --> ch03_it05
    ch04_it01["ch04.it01: Easy to Recall, So Surely Common"]
    ch00_it03 --> ch04_it01
    ch03_it02 --> ch04_it01
    ch03_it04 --> ch04_it01
    ch04_it02["ch04.it02: It Looks the Part: Ignoring Base Rates"]
    ch00_it03 --> ch04_it02
    ch04_it01 --> ch04_it02
    ch04_it03["ch04.it03: The Richer Story That Cannot Be Likelier"]
    ch04_it02 --> ch04_it03
    ch04_it04["ch04.it04: Due for a Win? Streaks and Small Samples"]
    ch00_it04 --> ch04_it04
    ch00_it05 --> ch04_it04
    ch04_it05["ch04.it05: Only Looking for Yes: Testing Beliefs"]
    ch00_it02 --> ch04_it05
    ch04_it06["ch04.it06: When Shortcuts Get It Right"]
    ch04_it01 --> ch04_it06
    ch04_it02 --> ch04_it06
    ch04_it03 --> ch04_it06
    ch04_it05 --> ch04_it06
    ch05_it01["ch05.it01: Obvious Lines, Uncertain Lights: Why People Agree"]
    ch00_it01 --> ch05_it01
    ch00_it02 --> ch05_it01
    ch05_it02["ch05.it02: One Dissenter Changes the Room"]
    ch05_it01 --> ch05_it02
    ch05_it03["ch05.it03: Everyone Waits: Bystanders and Silent Rooms"]
    ch00_it03 --> ch05_it03
    ch05_it01 --> ch05_it03
    ch05_it04["ch05.it04: Step by Step: Obedience and Its Conditions"]
    ch00_it02 --> ch05_it04
    ch05_it02 --> ch05_it04
    ch05_it05["ch05.it05: Small Gifts and Small Yeses"]
    ch00_it02 --> ch05_it05
    ch05_it01 --> ch05_it05
    ch05_it06["ch05.it06: Only Three Left, Thousands Sold"]
    ch04_it01 --> ch05_it06
    ch05_it01 --> ch05_it06
    ch06_it01["ch06.it01: What Others Do Versus What Others Approve"]
    ch01_it02 --> ch06_it01
    ch05_it06 --> ch06_it01
    ch06_it02["ch06.it02: When Pay Buys More Effort"]
    ch00_it02 --> ch06_it02
    ch06_it03["ch06.it03: When a Fine Becomes a Price"]
    ch01_it02 --> ch06_it03
    ch06_it01 --> ch06_it03
    ch06_it02 --> ch06_it03
    ch06_it04["ch06.it04: Paying the Measure, Missing the Goal"]
    ch02_it01 --> ch06_it04
    ch06_it02 --> ch06_it04
    ch06_it05["ch06.it05: Will This Reward Help or Hurt?"]
    ch00_it02 --> ch06_it05
    ch06_it03 --> ch06_it05
    ch06_it04 --> ch06_it05
    ch07_it01["ch07.it01: What Everyone Knows Drowns What One Knows"]
    ch00_it03 --> ch07_it01
    ch05_it01 --> ch07_it01
    ch07_it02["ch07.it02: Talking Each Other Further"]
    ch05_it01 --> ch07_it02
    ch07_it01 --> ch07_it02
    ch07_it03["ch07.it03: Copying That Locks In"]
    ch00_it04 --> ch07_it03
    ch05_it01 --> ch07_it03
    ch07_it04["ch07.it04: Hits by Accident: Visible Popularity"]
    ch00_it02 --> ch07_it04
    ch05_it06 --> ch07_it04
    ch07_it03 --> ch07_it04
    ch07_it05["ch07.it05: Why This Story Travels"]
    ch03_it04 --> ch07_it05
    ch04_it01 --> ch07_it05
    ch07_it03 --> ch07_it05
    ch07_it06["ch07.it06: Our Side, Our Facts"]
    ch04_it05 --> ch07_it06
    ch05_it01 --> ch07_it06
    ch07_it07["ch07.it07: Groupthink: A Famous Label With Thin Tests"]
    ch00_it05 --> ch07_it07
    ch05_it02 --> ch07_it07
    ch07_it01 --> ch07_it07
    ch07_it02 --> ch07_it07
    ch08_it01["ch08.it01: Fast Answers and Second Looks"]
    ch02_it01 --> ch08_it01
    ch04_it02 --> ch08_it01
    ch04_it06 --> ch08_it01
    ch05_it01 --> ch08_it01
    ch08_it02["ch08.it02: Knowing the Name Is Not a Shield"]
    ch02_it01 --> ch08_it02
    ch03_it04 --> ch08_it02
    ch05_it02 --> ch08_it02
    ch07_it01 --> ch08_it02
    ch08_it01 --> ch08_it02
    ch08_it03["ch08.it03: Where a Finding Stops"]
    ch00_it05 --> ch08_it03
    ch01_it04 --> ch08_it03
    ch04_it06 --> ch08_it03
    ch05_it03 --> ch08_it03
    ch08_it04["ch08.it04: The Diagnosis Routine: Rivals and Tests"]
    ch00_it01 --> ch08_it04
    ch00_it02 --> ch08_it04
    ch08_it02 --> ch08_it04
    ch08_it03 --> ch08_it04
    ch08_it05["ch08.it05: Unaided Case: Campaign and Pricing Frame"]
    ch01_it05 --> ch08_it05
    ch02_it07 --> ch08_it05
    ch03_it01 --> ch08_it05
    ch03_it05 --> ch08_it05
    ch05_it05 --> ch08_it05
    ch05_it06 --> ch08_it05
    ch06_it01 --> ch08_it05
    ch06_it05 --> ch08_it05
    ch08_it04 --> ch08_it05
    ch08_it06["ch08.it06: Unaided Case: Group Failure and Viral Narrative"]
    ch03_it04 --> ch08_it06
    ch05_it03 --> ch08_it06
    ch05_it04 --> ch08_it06
    ch07_it04 --> ch08_it06
    ch07_it05 --> ch08_it06
    ch07_it06 --> ch08_it06
    ch07_it07 --> ch08_it06
    ch08_it04 --> ch08_it06
```

## Chapter 0: Evidence and Counting Toolkit *(Pre-Training)*

Before diagnosing anyone, learn to separate what happened from why, compare fairly, count honestly, and doubt small differences.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | What People Did Versus Why They Did It | `conceptual` | observed behavior, candidate mechanism, rival explanation | Reading and writing short descriptions of everyday events, Everyday experience shopping, joining groups, and seeing shared posts | A believable story about motives counts as evidence of the cause | - |
| `ch00.it02` | Fair Comparisons: Changing One Thing at a Time | `conceptual` | comparison condition, random assignment, confound | ch00.it01 | A rise after a campaign proves the campaign caused it; Random assignment means picking participants haphazardly | - |
| `ch00.it03` | Counting People: Proportions and Natural Frequencies | `procedural` | proportion and its denominator, percentage points versus percent change, natural-frequency tree | Whole-number arithmetic: adding, subtracting, multiplying, dividing | The share of buyers who saw the ad equals the share of ad viewers who bought; A large percent increase must mean many more people | - |
| `ch00.it04` | Chance and Expected Value From a Tally | `procedural` | probability as long-run share, expected value as average per try | ch00.it03 | Expected value is what you will get on the next try | - |
| `ch00.it05` | Signal or Noise: Sample Size and Repeat Studies | `conceptual` | chance variation, sample size, replication | ch00.it02, ch00.it03 | Any gap between two groups is a real effect; A published experiment is settled fact | - |

## Chapter 1: Same Facts, Different Choices

Paired messages with identical outcomes show that wording and starting point, not only facts, steer choice.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | Two Labels, One Package: Equivalent Frames | `conceptual` | outcome equivalence check, framing effect, attribute framing | ch00.it02, ch00.it03 | If wording changes choices, the messages must contain different information; Careful, educated people are unaffected by wording | - |
| `ch01.it02` | Gain or Loss Compared With What? | `conceptual` | reference point, gain-loss coding | ch01.it01 | People judge final amounts, not changes from a starting point | `metaphor_illustration`: Two people on the same stair landing, one who climbed up to it and one who walked down to it, so one position registers as a gain for one and a loss for the other |
| `ch01.it03` | Sure Thing or Gamble: The Reversal | `mixed` | sure versus risky option, risk aversion for gains, risk seeking for losses | ch00.it04, ch01.it02 | Each person is simply a risk taker or a cautious type regardless of framing | - |
| `ch01.it04` | Owning It Raises the Price | `conceptual` | loss aversion, endowment effect, exchange-good boundary | ch00.it02, ch01.it02 | Loss aversion operates with the same strength for every stake, item, and person | - |
| `ch01.it05` | Frame Audit: Neutralize and Flip a Message | `procedural` | neutral restatement, flipped-frame prediction | ch00.it02, ch01.it01, ch01.it03, ch01.it04 | Once you can call something framing, it no longer moves you; Every persuasive message works through framing | - |

## Chapter 2: Price Tags and Choice Menus

Pricing traps show that judged value is built from nearby numbers, neighboring options, preset choices, and how payment is presented.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | A Number You Should Ignore: Anchoring | `conceptual` | anchor, insufficient adjustment, anchor-consistent recall | ch00.it02, ch01.it02 | An obviously irrelevant number cannot move a judgment; Being warned about anchoring cancels it | - |
| `ch02.it02` | The Option Nobody Picks: Decoys and Middles | `conceptual` | dominated option, attraction (decoy) effect, compromise effect | ch00.it03, ch01.it02 | Adding an option that no one chooses cannot change the choice between the others | `comparison`: Two otherwise identical snack counters with numerically labeled sizes and prices: one offers small and large, the other adds a medium priced just under the large |
| `ch02.it03` | The Box Already Ticked: Defaults | `conceptual` | default option, effort and inertia, implied recommendation, sign-up versus outcome gap | ch00.it02, ch01.it02, ch01.it04 | Defaults work only because people are lazy; A higher sign-up rate guarantees an equally higher real-world outcome | - |
| `ch02.it04` | Fees at the Till: Drip and Partitioned Pricing | `mixed` | price salience, partitioned price, drip pricing | ch00.it03, ch02.it01 | Shoppers always add up every fee before deciding | `scene`: A ticket buyer moving along a counter where a small headline price tag is joined by separate fee tags that only come into view near the till |
| `ch02.it05` | Free and 99: Numbers That Punch Above Their Value | `conceptual` | zero-price effect, left-digit effect | ch00.it02, ch02.it04 | A very small price change always has a proportionally small effect | - |
| `ch02.it06` | Money Already Gone: Sunk Costs and Mental Accounts | `conceptual` | sunk cost, mental account, forward-looking comparison | ch01.it02, ch01.it04 | Money is treated the same whatever purpose it was mentally assigned to; Every decision to continue after spending is a sunk-cost error | - |
| `ch02.it07` | Pricing Page Teardown | `procedural` | mechanism inventory, counterfactual redesign | ch02.it01, ch02.it02, ch02.it03, ch02.it04, ch02.it05, ch02.it06 | Every price design that sells well must be exploiting a bias | - |

## Chapter 3: What Gets In and What Stays

Limited attention and reconstructive memory decide which parts of a message still exist for the person who later chooses.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | The Narrow Gate: Attention and Capacity | `conceptual` | selective attention, inattentional blindness, working-memory capacity, chunk | ch00.it02 | Anything in front of my eyes gets noticed | - |
| `ch03.it02` | First and Last: Order and Delay | `conceptual` | primacy effect, recency effect, delay condition | ch03.it01 | The most recent item is always remembered best | - |
| `ch03.it03` | Memory Rebuilds: Wording Changes Recall | `conceptual` | reconstructive memory, misinformation effect, source confusion | ch01.it01, ch03.it01 | Memory replays events like a recording; A vivid, confident memory must be accurate | `metaphor_illustration`: A mosaic being rebuilt from a few saved tiles while a bystander's differently shaded tiles slip into the gaps unnoticed |
| `ch03.it04` | Familiar Feels True: Repetition and Fluency | `conceptual` | processing fluency, illusory truth effect | ch00.it02, ch03.it03 | Knowing the facts fully protects against repeated falsehoods | - |
| `ch03.it05` | The Experience You Remember: Peaks and Endings | `conceptual` | peak-end rule, duration neglect | ch03.it02 | A longer unpleasant episode is always remembered as worse | - |

## Chapter 4: Shortcuts for Judging How Likely

Asked how likely or how common, people often answer an easier question about recall, resemblance, or agreement, with accuracy that depends on the setting.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Easy to Recall, So Surely Common | `conceptual` | question substitution, availability heuristic, vividness | ch00.it03, ch03.it02, ch03.it04 | Examples that come to mind are a fair sample of what happens | `metaphor_illustration`: A flashlight beam in a dark storeroom picking out a few bright, unusual crates while many plain crates stay barely visible around them |
| `ch04.it02` | It Looks the Part: Ignoring Base Rates | `mixed` | representativeness heuristic, base rate, base-rate neglect | ch00.it03, ch04.it01 | A description that fits a category well makes membership likely | - |
| `ch04.it03` | The Richer Story That Cannot Be Likelier | `conceptual` | conjunction rule, conjunction fallacy | ch04.it02 | Adding plausible detail makes a claim more probable | - |
| `ch04.it04` | Due for a Win? Streaks and Small Samples | `conceptual` | law-of-small-numbers belief, gambler's fallacy, independence check | ch00.it04, ch00.it05 | After several heads, tails is due; Every streak is pure illusion, even in skilled performance | - |
| `ch04.it05` | Only Looking for Yes: Testing Beliefs | `mixed` | confirmation bias, disconfirming test, content effect on reasoning | ch00.it02 | Piling up agreeing examples establishes a rule; An error seen in an abstract puzzle appears the same in every context | - |
| `ch04.it06` | When Shortcuts Get It Right | `conceptual` | cue validity, ecological rationality, frequency format | ch04.it01, ch04.it02, ch04.it03, ch04.it05 | Shortcuts always produce mistakes; Lab heuristics generalize without context boundaries | - |

## Chapter 5: Following Others and Authority

Conformity and bystander failures come first, then the influence mechanisms that explain when other people's behavior overrides one's own judgment.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Obvious Lines, Uncertain Lights: Why People Agree | `conceptual` | informational influence, normative influence, public compliance versus private acceptance | ch00.it01, ch00.it02 | Conformity shows weak character; In conformity experiments nearly everyone yields on every trial | `comparison`: One side: a group pointing at a clearly short stick as the match for a long one while the last person hesitates; other side: people in a dark room unsure how far a tiny light moved, leaning toward one another |
| `ch05.it02` | One Dissenter Changes the Room | `conceptual` | unanimity, ally effect, private response | ch05.it01 | A dissenter only helps if the dissenter is correct | - |
| `ch05.it03` | Everyone Waits: Bystanders and Silent Rooms | `conceptual` | pluralistic ignorance, diffusion of responsibility, per-person versus anyone-helps rate | ch00.it03, ch05.it01 | Bystanders hold back because they do not care; A bigger crowd always makes it less likely that the victim gets any help | `comparison`: The same ambiguous mishap seen by a lone passer-by and by a crowd whose members glance sideways at one another's calm faces |
| `ch05.it04` | Step by Step: Obedience and Its Conditions | `conceptual` | legitimate authority, incremental escalation, situational moderators | ch00.it02, ch05.it02 | Only unusually cruel people follow harmful instructions; People obey any authority under any conditions | - |
| `ch05.it05` | Small Gifts and Small Yeses | `conceptual` | reciprocity, commitment and consistency, foot-in-the-door | ch00.it02, ch05.it01 | A token gift or tiny pledge is too small to affect a later decision | - |
| `ch05.it06` | Only Three Left, Thousands Sold | `conceptual` | social proof, scarcity cue, informative versus manufactured signal | ch04.it01, ch05.it01 | Every popularity or scarcity message is deception; Adding such a cue always increases demand | - |

## Chapter 6: Norms, Incentives, and Effort

Messages about what others do, and rewards or fines, can push behavior either way depending on what they signal.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | What Others Do Versus What Others Approve | `conceptual` | descriptive norm, injunctive norm, boomerang effect | ch01.it02, ch05.it06 | Stressing how many people misbehave will discourage misbehavior; A norm message that worked in one setting will work in all | - |
| `ch06.it02` | When Pay Buys More Effort | `conceptual` | incentive effect, effort-responsive task, reward-performance link | ch00.it02 | Paying for a task always destroys motivation | - |
| `ch06.it03` | When a Fine Becomes a Price | `conceptual` | intrinsic and social motives, market reframing, crowding out | ch01.it02, ch06.it01, ch06.it02 | Incentives always crowd in effort; A small penalty and a large one differ only in strength, never in meaning | `comparison`: A late parent at a daycare door before and after a posted late fee: hurrying and apologetic versus relaxed and paying at the desk |
| `ch06.it04` | Paying the Measure, Missing the Goal | `conceptual` | multitask distortion, metric gaming, limits of stakes as debiasing | ch02.it01, ch06.it02 | If the stakes are high enough, people stop relying on shortcuts | - |
| `ch06.it05` | Will This Reward Help or Hurt? | `procedural` | crowd-in versus crowd-out conditions, pilot comparison | ch00.it02, ch06.it03, ch06.it04 | One rule about incentives fits every task | - |

## Chapter 7: Groups, Crowds, and Viral Spread

Individual shortcuts and social influence combine into group errors and runaway stories, especially when people stop adding independent information.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | What Everyone Knows Drowns What One Knows | `conceptual` | shared information, unique information, hidden profile | ch00.it03, ch05.it01 | Group discussion automatically pools everything members know | `concept_diagram`: A meeting table where duplicate shared cards pile up at the center while each member's single unique card stays face down at their own seat |
| `ch07.it02` | Talking Each Other Further | `conceptual` | group polarization, one-sided argument pool, social comparison | ch05.it01, ch07.it01 | Discussion pulls a like-minded group toward the middle | - |
| `ch07.it03` | Copying That Locks In | `mixed` | private clue, visible choice history, information cascade | ch00.it04, ch05.it01 | A thousand people choosing the same thing means a thousand independent judgments | `metaphor_illustration`: A deepening dirt path across a lawn where walkers follow the first few footprints while a shorter route lies untouched beside it |
| `ch07.it04` | Hits by Accident: Visible Popularity | `conceptual` | cumulative advantage, outcome unpredictability | ch00.it02, ch05.it06, ch07.it03 | What goes viral is simply what is best | - |
| `ch07.it05` | Why This Story Travels | `conceptual` | emotional arousal and sharing, single-story pull, availability cascade | ch03.it04, ch04.it01, ch07.it03 | One vivid victim always moves people more than statistics do; Widely repeated concern must track the actual size of a risk | - |
| `ch07.it06` | Our Side, Our Facts | `conceptual` | group identity, motivated reasoning, asymmetric scrutiny | ch04.it05, ch05.it01 | The same evidence moves opposing sides the same way; Corrections usually make people believe the false claim more strongly | - |
| `ch07.it07` | Groupthink: A Famous Label With Thin Tests | `conceptual` | suppressed dissent, hindsight in case studies, structured dissent | ch00.it05, ch05.it02, ch07.it01, ch07.it02 | Any bad group decision was caused by groupthink; Close-knit groups always decide badly | - |

## Chapter 8: Models, Boundaries, and Unaided Diagnosis

With many cases in hand, name the dual-process account, mark where findings stop, and diagnose new situations with rival mechanisms and tests.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Fast Answers and Second Looks | `conceptual` | intuitive processing, reflective processing, override | ch02.it01, ch04.it02, ch04.it06, ch05.it01 | Fast thinking is wrong and slow thinking is right; The two modes are two separate places in the head | - |
| `ch08.it02` | Knowing the Name Is Not a Shield | `conceptual` | bias blind spot, procedural safeguard, consider-the-opposite | ch02.it01, ch03.it04, ch05.it02, ch07.it01, ch08.it01 | Naming a bias immunizes you against it; Because warnings are weak, no intervention can reduce bias | - |
| `ch08.it03` | Where a Finding Stops | `conceptual` | boundary condition, population and setting fit, replication status, scale-up shrinkage | ch00.it05, ch01.it04, ch04.it06, ch05.it03 | Lab heuristics generalize without context boundaries; One failed replication means all behavioral findings are worthless | `metaphor_illustration`: A detailed harbor chart that fits its own shoreline exactly, carried to a differently shaped coast where a boat runs aground |
| `ch08.it04` | The Diagnosis Routine: Rivals and Tests | `procedural` | mechanism families, ordinary-reason check, discriminating prediction | ch00.it01, ch00.it02, ch08.it02, ch08.it03 | Finding one bias that fits completes the diagnosis; Every surprising choice is a bias | - |
| `ch08.it05` | Unaided Case: Campaign and Pricing Frame | `procedural` | mechanism stacking, leading-driver ranking | ch01.it05, ch02.it07, ch03.it01, ch03.it05, ch05.it05, ch05.it06, ch06.it01, ch06.it05, ch08.it04 | The most dramatic-sounding mechanism is the main driver | - |
| `ch08.it06` | Unaided Case: Group Failure and Viral Narrative | `procedural` | individual-to-crowd chain, chain-breaking intervention | ch03.it04, ch05.it03, ch05.it04, ch07.it04, ch07.it05, ch07.it06, ch07.it07, ch08.it04 | Crowd behavior is just one individual bias multiplied | - |
