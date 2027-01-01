# Course Blueprint: Media Ecosystems & Public Persuasion Analysis

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen viral campaign, state public-diplomacy push, or media-platform controversy, diagnose the distribution incentives, agenda-setting mechanisms, and persuasion limits unaided.
- **Assumed Prerequisites:** Reading news-level English prose, Whole-number arithmetic with a calculator: add, subtract, multiply, divide, Everyday use of a social feed, video app, or news site
- **Detected Pre-Training Gaps:** Actors in a media system: outlets, platforms, audiences, funders, Incentives, revenue, cost, and profit, Counts vs rates, percent vs percentage points, per-thousand figures, and base rates, Networks: nodes, links, hubs, and reach, Systems thinking: stocks, flows, delays, and feedback loops, Cause and evidence in plain words: counterfactuals, comparison groups, random assignment, confounders, Basic political vocabulary: state, government, party, partisan identity, policy issue

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production
Domain [Distributed Systems | novice]: known=none specified (Teach from first principles; assume no prior exposure in this domain.)
Domain [Systems Thinking | novice]: known=none specified (Teach from first principles; assume no prior exposure in this domain.)

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Who's Who in a Media Story"]
    ch00_it02["ch00.it02: Follow the Incentive"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Counts, Shares, and Base Rates"]
    ch00_it04["ch00.it04: Networks: Nodes, Links, and Hubs"]
    ch00_it01 --> ch00_it04
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: Loops and What They Leave Behind"]
    ch00_it04 --> ch00_it05
    ch00_it06["ch00.it06: Would It Have Happened Anyway?"]
    ch00_it03 --> ch00_it06
    ch00_it07["ch00.it07: States, Parties, and Issues"]
    ch00_it01 --> ch00_it07
    ch01_it01["ch01.it01: Case: The Paper That Lost Its Classifieds"]
    ch00_it01 --> ch01_it01
    ch00_it02 --> ch01_it01
    ch01_it02["ch01.it02: Two Customers, One Product"]
    ch01_it01 --> ch01_it02
    ch01_it03["ch01.it03: Derive the Newsroom's Break-Even"]
    ch00_it03 --> ch01_it03
    ch01_it02 --> ch01_it03
    ch01_it04["ch01.it04: Case: LittleThings and the Feed That Moved"]
    ch00_it04 --> ch01_it04
    ch01_it03 --> ch01_it04
    ch01_it05["ch01.it05: Who Pays Shapes What Gets Made"]
    ch00_it07 --> ch01_it05
    ch01_it03 --> ch01_it05
    ch01_it06["ch01.it06: Diagnose a Squeeze: Answers Without Clicks"]
    ch01_it04 --> ch01_it06
    ch01_it05 --> ch01_it06
    ch02_it01["ch02.it01: Case: Kony 2012"]
    ch00_it04 --> ch02_it01
    ch02_it02["ch02.it02: The Outcome Ladder"]
    ch00_it06 --> ch02_it02
    ch02_it01 --> ch02_it02
    ch02_it03["ch02.it03: Ice Bucket Arithmetic"]
    ch00_it03 --> ch02_it03
    ch00_it05 --> ch02_it03
    ch02_it01 --> ch02_it03
    ch02_it04["ch02.it04: Broadcast or Chain?"]
    ch00_it04 --> ch02_it04
    ch02_it03 --> ch02_it04
    ch02_it05["ch02.it05: Friction, Formats, and Built-In Nominations"]
    ch02_it03 --> ch02_it05
    ch02_it06["ch02.it06: Diagnose a New Campaign's Reach"]
    ch02_it02 --> ch02_it06
    ch02_it04 --> ch02_it06
    ch02_it05 --> ch02_it06
    ch03_it01["ch03.it01: Case: The Meaningful-Interactions Change"]
    ch00_it05 --> ch03_it01
    ch01_it04 --> ch03_it01
    ch03_it02["ch03.it02: Write the Ranking Rule Yourself"]
    ch00_it03 --> ch03_it02
    ch03_it01 --> ch03_it02
    ch03_it03["ch03.it03: When the Score Becomes the Target"]
    ch00_it02 --> ch03_it03
    ch00_it05 --> ch03_it03
    ch03_it02 --> ch03_it03
    ch03_it04["ch03.it04: Clicks Versus Wishes"]
    ch00_it07 --> ch03_it04
    ch03_it02 --> ch03_it04
    ch03_it05["ch03.it05: The Moderator's Sieve"]
    ch00_it03 --> ch03_it05
    ch03_it01 --> ch03_it05
    ch03_it06["ch03.it06: Controversy Map: Who Pushes Where"]
    ch01_it02 --> ch03_it06
    ch03_it03 --> ch03_it06
    ch03_it04 --> ch03_it06
    ch03_it05 --> ch03_it06
    ch04_it01["ch04.it01: Case: The Summer of the Shark"]
    ch00_it03 --> ch04_it01
    ch01_it02 --> ch04_it01
    ch04_it02["ch04.it02: Gatekeepers and Scarce Space"]
    ch01_it05 --> ch04_it02
    ch04_it01 --> ch04_it02
    ch04_it03["ch04.it03: Chapel Hill: What to Think About"]
    ch00_it06 --> ch04_it03
    ch04_it02 --> ch04_it03
    ch04_it04["ch04.it04: Priming: Changing the Yardstick"]
    ch00_it07 --> ch04_it04
    ch04_it03 --> ch04_it04
    ch04_it05["ch04.it05: Framing: Same Facts, Different Story"]
    ch04_it03 --> ch04_it05
    ch04_it06["ch04.it06: Who Feeds the Press?"]
    ch02_it04 --> ch04_it06
    ch04_it03 --> ch04_it06
    ch05_it01["ch05.it01: Case: Operation INFEKTION"]
    ch00_it04 --> ch05_it01
    ch04_it06 --> ch05_it01
    ch05_it02["ch05.it02: Read the Source Mark"]
    ch05_it01 --> ch05_it02
    ch05_it03["ch05.it03: Public Diplomacy and Soft Power"]
    ch00_it07 --> ch05_it03
    ch05_it02 --> ch05_it03
    ch05_it04["ch05.it04: Changing the Subject: China's 50-Cent Posts"]
    ch04_it03 --> ch05_it04
    ch05_it02 --> ch05_it04
    ch05_it05["ch05.it05: Case: The Internet Research Agency"]
    ch00_it03 --> ch05_it05
    ch02_it02 --> ch05_it05
    ch05_it02 --> ch05_it05
    ch05_it06["ch05.it06: Diagnose a State Campaign"]
    ch05_it03 --> ch05_it06
    ch05_it04 --> ch05_it06
    ch05_it05 --> ch05_it06
    ch06_it01["ch06.it01: The Panic That Mostly Wasn't"]
    ch00_it06 --> ch06_it01
    ch01_it02 --> ch06_it01
    ch06_it02["ch06.it02: One Broadcast, Opposite Effects"]
    ch00_it06 --> ch06_it02
    ch06_it01 --> ch06_it02
    ch06_it03["ch06.it03: Reinforce, Activate, Rarely Convert"]
    ch00_it07 --> ch06_it03
    ch02_it02 --> ch06_it03
    ch06_it01 --> ch06_it03
    ch06_it04["ch06.it04: Natural Experiment: Cable News Arrives"]
    ch00_it03 --> ch06_it04
    ch00_it06 --> ch06_it04
    ch06_it02 --> ch06_it04
    ch06_it05["ch06.it05: What a Fact-Check Can Move"]
    ch02_it02 --> ch06_it05
    ch06_it02 --> ch06_it05
    ch06_it06["ch06.it06: When Media Effects Grow Large"]
    ch06_it02 --> ch06_it06
    ch06_it03 --> ch06_it06
    ch06_it04 --> ch06_it06
    ch07_it01["ch07.it01: Case: Three Feed Experiments, Three Answers"]
    ch00_it06 --> ch07_it01
    ch02_it02 --> ch07_it01
    ch03_it02 --> ch07_it01
    ch07_it02["ch07.it02: The Follow List Remembers"]
    ch00_it05 --> ch07_it02
    ch07_it01 --> ch07_it02
    ch07_it03["ch07.it03: Rising Before the Feeds"]
    ch00_it03 --> ch07_it03
    ch07_it01 --> ch07_it03
    ch07_it04["ch07.it04: Elites, Cable, and Sorting"]
    ch00_it07 --> ch07_it04
    ch07_it03 --> ch07_it04
    ch07_it05["ch07.it05: Echo Chambers: Audit the Diet"]
    ch00_it03 --> ch07_it05
    ch07_it03 --> ch07_it05
    ch07_it06["ch07.it06: Map the Polarization Loops"]
    ch07_it02 --> ch07_it06
    ch07_it04 --> ch07_it06
    ch07_it05 --> ch07_it06
    ch08_it01["ch08.it01: The Three-Lens Protocol"]
    ch01_it06 --> ch08_it01
    ch02_it06 --> ch08_it01
    ch04_it06 --> ch08_it01
    ch06_it06 --> ch08_it01
    ch08_it02["ch08.it02: Worked Diagnosis: A Breakout Challenge"]
    ch02_it06 --> ch08_it02
    ch08_it01 --> ch08_it02
    ch08_it03["ch08.it03: Faded Diagnosis: A Public-Diplomacy Push"]
    ch05_it06 --> ch08_it03
    ch08_it02 --> ch08_it03
    ch08_it04["ch08.it04: Faded Diagnosis: A Feed-Change Uproar"]
    ch03_it06 --> ch08_it04
    ch07_it06 --> ch08_it04
    ch08_it03 --> ch08_it04
    ch08_it05["ch08.it05: Calibrated Verdicts"]
    ch00_it06 --> ch08_it05
    ch08_it04 --> ch08_it05
    ch08_it06["ch08.it06: Cold Case: Unaided Diagnosis"]
    ch08_it05 --> ch08_it06
```

## Chapter 0: Toolkit: Money, Numbers, Networks, Loops, and Cause *(Pre-Training)*

The few ideas that every later diagnosis reuses.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Who's Who in a Media Story | `factual` | Outlet (maker), Platform (carrier), Audience, Funder | Reading news-level English prose, Everyday use of a social feed, video app, or news site | The platform that shows a story is the one that wrote it | - |
| `ch00.it02` | Follow the Incentive | `conceptual` | Incentive, Revenue and cost, Profit | ch00.it01 | Organizations act on their stated mission regardless of what rewards them; An incentive-driven outcome proves deliberate plotting | - |
| `ch00.it03` | Counts, Shares, and Base Rates | `procedural` | Count vs rate, Percent vs percentage point, Base rate, Per-thousand figure | Whole-number arithmetic with a calculator: add, subtract, multiply, divide | Millions reached means a large share of what people saw; Rising from 2% to 3% is a 1% increase | - |
| `ch00.it04` | Networks: Nodes, Links, and Hubs | `conceptual` | Node and link, Hub, Reach | ch00.it01, ch00.it03 | Every account has roughly the same power to spread a message | - |
| `ch00.it05` | Loops and What They Leave Behind | `conceptual` | Stock and flow, Reinforcing loop, Balancing loop, Delay | ch00.it04 | Removing a cause instantly undoes everything it built up; Feedback loops only make things grow | - |
| `ch00.it06` | Would It Have Happened Anyway? | `conceptual` | Counterfactual, Comparison group, Random assignment, Confounder | ch00.it03 | Two things rising together means one caused the other; A before-and-after change proves the message did it | - |
| `ch00.it07` | States, Parties, and Issues | `factual` | State and government, Party and partisan identity, Policy issue | ch00.it01 | Party loyalty is just the sum of a person's issue opinions | - |

## Chapter 1: When Media Businesses Collapse

Outlets live or die by who pays them and who controls the route to their audience.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | Case: The Paper That Lost Its Classifieds | `mixed` | Cross-subsidy bundle, Unbundling | ch00.it01, ch00.it02 | Newspapers declined mainly because people stopped wanting news | `annotated_object`: A generic printed newspaper pulled apart into sections, with the classified section lifting away and taking most of the coins with it |
| `ch01.it02` | Two Customers, One Product | `conceptual` | Two-sided market, Attention as inventory, Subsidized side | ch01.it01 | A free service has no paying customer it must satisfy | - |
| `ch01.it03` | Derive the Newsroom's Break-Even | `procedural` | Ad impression, CPM (price per thousand impressions), Fixed vs per-story cost | ch00.it03, ch01.it02 | More traffic always means a healthier business | - |
| `ch01.it04` | Case: LittleThings and the Feed That Moved | `mixed` | Platform dependency, Referral traffic, Rented vs owned audience | ch00.it04, ch01.it03 | A large follower count is an audience the publisher controls | - |
| `ch01.it05` | Who Pays Shapes What Gets Made | `conceptual` | Subscription funding, Patron and state funding, Incentive drift | ch00.it07, ch01.it03 | Subscription funding exerts no pull on content; A funder matters only if it dictates individual stories | - |
| `ch01.it06` | Diagnose a Squeeze: Answers Without Clicks | `mixed` | Zero-click answer, Disintermediation, Business-model stress test | ch01.it04, ch01.it05 | Falling traffic means the journalism got worse | - |

## Chapter 2: How Messages Travel

Reach depends on who passes a message to whom, and reach is not persuasion.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Case: Kony 2012 | `mixed` | Seeding, Hub amplification, Views-to-action gap | ch00.it04 | Viral videos spread mostly friend to friend among ordinary viewers | - |
| `ch02.it02` | The Outcome Ladder | `conceptual` | Exposure, Factual belief, Attitude, Behavior | ch00.it06, ch02.it01 | Seeing a message means believing it, and believing it means acting on it | `annotated_object`: A ladder for exposure, belief, attitude, and behavior, with widening gaps between rungs and a crowd thinning as it climbs |
| `ch02.it03` | Ice Bucket Arithmetic | `procedural` | Cascade generation, Reproduction number R, R = 1 threshold | ch00.it03, ch00.it05, ch02.it01 | A fast start guarantees continued growth; R is a fixed property of the content | - |
| `ch02.it04` | Broadcast or Chain? | `conceptual` | Broadcast spread, Person-to-person chain, Cascade depth | ch00.it04, ch02.it03 | Popular content became popular by passing through many hands in sequence | `comparison`: Two equal crowds: one person handing flyers to nearly everyone, versus flyers passing hand to hand in long branching lines |
| `ch02.it05` | Friction, Formats, and Built-In Nominations | `conceptual` | Sharing friction, Participation format, Platform affordance | ch02.it03 | Only the message's content decides whether it spreads | - |
| `ch02.it06` | Diagnose a New Campaign's Reach | `mixed` | Organic vs orchestrated seeding, Distribution map | ch02.it02, ch02.it04, ch02.it05 | A campaign that looks spontaneous must be spontaneous; Any planned seeding makes a campaign fake | - |

## Chapter 3: Platforms as Editors

A ranked feed is an editing system whose scoring rule reshapes what creators make.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Case: The Meaningful-Interactions Change | `mixed` | Chronological vs ranked feed, Engagement signal, Ranking side effect | ch00.it05, ch01.it04 | A platform's stated aim for a ranking change describes its actual effects | `comparison`: Two phone screens with identical plain post cards, one in time order and one reshuffled so the argument-sparking card sits on top |
| `ch03.it02` | Write the Ranking Rule Yourself | `procedural` | Predicted action, Signal weight, Ranking score | ch00.it03, ch03.it01 | Ranking measures whether a post is true or important; A feed only mirrors user wishes and makes no choices of its own | - |
| `ch03.it03` | When the Score Becomes the Target | `conceptual` | Proxy metric, Goodhart's law, Creator adaptation loop | ch00.it02, ch00.it05, ch03.it02 | Ranking only sorts existing posts and cannot change what gets made | - |
| `ch03.it04` | Clicks Versus Wishes | `conceptual` | Out-group hostility content, Engagement vs stated preference | ch00.it07, ch03.it02 | High engagement proves users value the content | - |
| `ch03.it05` | The Moderator's Sieve | `procedural` | Wrongful removal, Missed violation, Removal threshold | ch00.it03, ch03.it01 | A filter that is 99% accurate makes few mistakes at platform scale; The right setting removes all harm with no wrongful takedowns | `metaphor_illustration`: A sieve sorting marbles from pebbles: a fine mesh traps good marbles too, a coarse mesh lets pebbles through |
| `ch03.it06` | Controversy Map: Who Pushes Where | `mixed` | Stakeholder pressure, Governance lever (ranking, moderation, labels) | ch01.it02, ch03.it03, ch03.it04, ch03.it05 | Platform controversies reduce to whether the company is good or bad | - |

## Chapter 4: What Gets Talked About: Agenda-Setting and Framing

Media influence often works through which issues and angles come to the front, before any change of sides.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Case: The Summer of the Shark | `mixed` | Coverage volume, Underlying event trend, Coverage-reality gap | ch00.it03, ch01.it02 | The amount of news about a danger tracks how often it happens | - |
| `ch04.it02` | Gatekeepers and Scarce Space | `conceptual` | Gatekeeping, News values, Limited news slots | ch01.it05, ch04.it01 | The news is a mirror of everything that happened | - |
| `ch04.it03` | Chapel Hill: What to Think About | `mixed` | Issue salience, Agenda-setting, Direction-of-cause problem | ch00.it06, ch04.it02 | Agenda-setting means media tell people which side to take; The Chapel Hill correlation alone proved that media caused the ranking | `metaphor_illustration`: One spotlight on one of several chairs, each holding an issue object, while audience members visibly disagree about the lit one |
| `ch04.it04` | Priming: Changing the Yardstick | `conceptual` | Media priming, Evaluation yardstick | ch00.it07, ch04.it03 | Priming plants a new opinion about the leader out of nowhere | - |
| `ch04.it05` | Framing: Same Facts, Different Story | `conceptual` | Framing, Episodic frame, Thematic frame | ch04.it03 | Framing requires false information; A story can be written with no frame at all | `comparison`: One eviction scene cropped two ways: a close-up of one family's belongings versus a whole street of moving boxes |
| `ch04.it06` | Who Feeds the Press? | `conceptual` | Intermedia agenda-setting, Indexing to official debate, Source agenda-building | ch02.it04, ch04.it03 | Journalists set the agenda with no upstream influence | - |

## Chapter 5: Influence Campaigns and Public Diplomacy

States persuade both openly and covertly, and source, goal, and route tell the campaigns apart.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Case: Operation INFEKTION | `mixed` | Disinformation vs misinformation, Story laundering, Exploited grievance | ch00.it04, ch04.it06 | It spread because audiences can be brainwashed into believing any claim | - |
| `ch05.it02` | Read the Source Mark | `conceptual` | Propaganda, White (open source), Gray (hidden source), Black (false source) | ch05.it01 | Propaganda is always false; A true message cannot be propaganda | `comparison`: Three identical leaflets: one with a plain government-style seal, one with no sender, one signed by an invented neighborhood group |
| `ch05.it03` | Public Diplomacy and Soft Power | `conceptual` | Public diplomacy, State broadcaster, Soft power, Credibility trade-off | ch00.it07, ch05.it02 | Open public diplomacy and covert propaganda are interchangeable; More state-media spending reliably buys more influence | - |
| `ch05.it04` | Changing the Subject: China's 50-Cent Posts | `mixed` | Distraction flooding, Cheerleading posts, Agenda displacement | ch04.it03, ch05.it02 | Every influence campaign tries to convince people of a false claim | - |
| `ch05.it05` | Case: The Internet Research Agency | `mixed` | Astroturfing, Media diet share, Concentrated exposure | ch00.it03, ch02.it02, ch05.it02 | A reach figure in the millions shows the campaign swung the 2016 election | - |
| `ch05.it06` | Diagnose a State Campaign | `mixed` | Campaign objective, Target audience, Channel mix | ch05.it03, ch05.it04, ch05.it05 | Naming the sponsoring state completes the analysis | - |

## Chapter 6: Persuasion Limits

Media effects are real but conditional, neither mind control nor nothing.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | The Panic That Mostly Wasn't | `mixed` | Hypodermic-needle model, Evidence of scale, Rival-medium incentive | ch00.it06, ch01.it02 | Media inject beliefs into passive audiences like a hypodermic needle; The 1938 broadcast proved that one program can panic a nation | - |
| `ch06.it02` | One Broadcast, Opposite Effects | `conceptual` | Predisposition, Conditional effect, Backlash | ch00.it06, ch06.it01 | Propaganda brainwashes every listener alike; Conditional effects mean propaganda is harmless | `metaphor_illustration`: Identical rain falling on soaked ground that floods, firm ground that barely changes, and a taut tarp that bounces drops back |
| `ch06.it03` | Reinforce, Activate, Rarely Convert | `conceptual` | Reinforcement, Activation, Conversion, Two-step flow | ch00.it07, ch02.it02, ch06.it01 | Campaigns mainly work by switching people from one side to the other | - |
| `ch06.it04` | Natural Experiment: Cable News Arrives | `procedural` | Natural experiment, Difference in changes, Small but decisive effect | ch00.it03, ch00.it06, ch06.it02 | Comparing viewers with non-viewers shows what the channel did; A shift under one point is the same as no effect | - |
| `ch06.it05` | What a Fact-Check Can Move | `conceptual` | Factual correction, Attitude persistence, Decay, Backfire effect | ch02.it02, ch06.it02 | A fact-check reverses partisans' beliefs and loyalties; Corrections usually backfire, so checking facts is pointless | - |
| `ch06.it06` | When Media Effects Grow Large | `conceptual` | Information monopoly, Weakly held issue, Trusted messenger, Mobilizing the already willing | ch06.it02, ch06.it03, ch06.it04 | Limited effects means media never matter | - |

## Chapter 7: Polarization Has Many Engines

Feeds are one driver among several, and the kind of polarization measured changes the answer.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Case: Three Feed Experiments, Three Answers | `mixed` | Issue attitude, Affective polarization, Experiment design difference | ch00.it06, ch02.it02, ch03.it02 | Algorithmic ranking is the sole driver of polarization; One null feed experiment proves ranking never matters | - |
| `ch07.it02` | The Follow List Remembers | `conceptual` | Follow list as a stock, Persistent exposure, Asymmetric effect | ch00.it05, ch07.it01 | Turning off the algorithm restores the earlier state | `metaphor_illustration`: A bathtub that a tap has filled with floating account tokens, still full after the tap is shut |
| `ch07.it03` | Rising Before the Feeds | `conceptual` | Pre-platform trend, Age-group comparison, Cross-country comparison | ch00.it03, ch07.it01 | Polarization began with social media | - |
| `ch07.it04` | Elites, Cable, and Sorting | `conceptual` | Elite polarization, Partisan media, Identity sorting | ch00.it07, ch07.it03 | Only online media can polarize people | - |
| `ch07.it05` | Echo Chambers: Audit the Diet | `procedural` | Echo chamber, Cross-cutting exposure | ch00.it03, ch07.it03 | Most people live inside sealed echo chambers | - |
| `ch07.it06` | Map the Polarization Loops | `mixed` | Multi-driver causal map, Leverage point | ch07.it02, ch07.it04, ch07.it05 | Fixing the ranking algorithm would end polarization | - |

## Chapter 8: Diagnosing the Unseen

Combine three lenses on new cases as the scaffolds come away.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | The Three-Lens Protocol | `procedural` | Distribution-incentive lens, Agenda-setting lens, Persuasion-limit lens | ch01.it06, ch02.it06, ch04.it06, ch06.it06 | One strong lens, usually money, explains a whole case | `metaphor_illustration`: One town square seen through three hand lenses: message paths, the topic on every noticeboard, and passersby who remain unmoved |
| `ch08.it02` | Worked Diagnosis: A Breakout Challenge | `procedural` | Evidence grade (observed, inferred, unknown), Rival explanation | ch02.it06, ch08.it01 | A fluent story counts as evidence | - |
| `ch08.it03` | Faded Diagnosis: A Public-Diplomacy Push | `procedural` | Transparency check, Objective inference | ch05.it06, ch08.it02 | Any foreign state messaging must be covert | - |
| `ch08.it04` | Faded Diagnosis: A Feed-Change Uproar | `procedural` | Claim audit, Evidence-matched remedy | ch03.it06, ch07.it06, ch08.it03 | The loudest account of what the algorithm does is the accurate one | - |
| `ch08.it05` | Calibrated Verdicts | `conceptual` | Calibrated claim, Overturning evidence, Scope limit | ch00.it06, ch08.it04 | A good analyst always delivers one definitive verdict | - |
| `ch08.it06` | Cold Case: Unaided Diagnosis | `mixed` | Integrated diagnosis, Transfer to a hybrid case | ch08.it05 | A new case can be solved by matching it to the most similar famous one | - |
