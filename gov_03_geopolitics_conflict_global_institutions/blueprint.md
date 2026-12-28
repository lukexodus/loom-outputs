# Course Blueprint: Gov 03 - Geopolitics, Conflict & Global Institutions

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen geopolitical crisis, alliance dispute, treaty standoff, or intelligence estimate, evaluate escalation dynamics, deterrence credibility, and multilateral constraints unaided.
- **Assumed Prerequisites:** Reading comprehension of adult-level English prose, Basic arithmetic including fractions and percentages, Rearranging a single equation with one unknown, Reading a labeled map and a simple table
- **Detected Pre-Training Gaps:** What states and sovereignty are, and why relations between states lack a higher enforcer, Turning a crisis report into actors, interests, capabilities, and a dated timeline, Strategic choice where each side's best move depends on the other's, Separating what was observed from what was inferred or assumed, Reasoning about likelihood with counts, base rates, and updating, Trade, tariffs, sanctions, and chokepoints as sources of leverage

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: States, Sovereignty, and No World Police"]
    ch00_it02["ch00.it02: Actors, Interests, and Capabilities on a Timeline"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: When My Best Move Depends on Yours"]
    ch00_it02 --> ch00_it03
    ch00_it04["ch00.it04: Observed, Inferred, or Assumed"]
    ch00_it02 --> ch00_it04
    ch00_it05["ch00.it05: Likelihood as Counts"]
    ch00_it04 --> ch00_it05
    ch00_it06["ch00.it06: Leverage: Trade, Sanctions, and Chokepoints"]
    ch00_it02 --> ch00_it06
    ch01_it01["ch01.it01: Cuba 1962: Reconstructing the Choices"]
    ch00_it02 --> ch01_it01
    ch00_it03 --> ch01_it01
    ch01_it02["ch01.it02: Deterrence as Changing the Calculation"]
    ch01_it01 --> ch01_it02
    ch01_it03["ch01.it03: Deriving How Believable a Threat Must Be"]
    ch01_it02 --> ch01_it03
    ch00_it05 --> ch01_it03
    ch01_it04["ch01.it04: Denial versus Punishment"]
    ch01_it02 --> ch01_it04
    ch01_it05["ch01.it05: Deterrence versus Compellence"]
    ch01_it01 --> ch01_it05
    ch01_it02 --> ch01_it05
    ch01_it06["ch01.it06: When Deterrence Fails: Korea 1950 and the Falklands 1982"]
    ch00_it04 --> ch01_it06
    ch01_it03 --> ch01_it06
    ch01_it05 --> ch01_it06
    ch02_it01["ch02.it01: Cheap Talk versus Costly Signals"]
    ch01_it03 --> ch02_it01
    ch02_it02["ch02.it02: Tying Hands and Sinking Costs"]
    ch02_it01 --> ch02_it02
    ch02_it03["ch02.it03: Extended Deterrence and Tripwires"]
    ch01_it04 --> ch02_it03
    ch02_it02 --> ch02_it03
    ch02_it04["ch02.it04: The Alliance Dilemma"]
    ch00_it03 --> ch02_it04
    ch02_it03 --> ch02_it04
    ch02_it05["ch02.it05: Reading Commitment Texts"]
    ch00_it01 --> ch02_it05
    ch02_it04 --> ch02_it05
    ch03_it01["ch03.it01: Thresholds and Escalation Ladders"]
    ch01_it05 --> ch03_it01
    ch02_it02 --> ch03_it01
    ch03_it02["ch03.it02: The Security Dilemma and Spirals"]
    ch00_it03 --> ch03_it02
    ch03_it01 --> ch03_it02
    ch03_it03["ch03.it03: Greedy or Insecure? Diagnosing the Adversary"]
    ch01_it06 --> ch03_it03
    ch03_it02 --> ch03_it03
    ch03_it04["ch03.it04: Inadvertent and Accidental Escalation"]
    ch03_it01 --> ch03_it04
    ch03_it05["ch03.it05: Brinkmanship: Threats That Leave Something to Chance"]
    ch02_it02 --> ch03_it05
    ch03_it04 --> ch03_it05
    ch03_it06["ch03.it06: Nuclear Forces and Crisis Stability"]
    ch01_it04 --> ch03_it06
    ch03_it01 --> ch03_it06
    ch03_it07["ch03.it07: Gray-Zone Pressure and Salami Tactics"]
    ch02_it05 --> ch03_it07
    ch03_it01 --> ch03_it07
    ch03_it08["ch03.it08: Off-Ramps and De-escalation"]
    ch03_it03 --> ch03_it08
    ch03_it05 --> ch03_it08
    ch04_it01["ch04.it01: Grading Sources and Reports"]
    ch00_it04 --> ch04_it01
    ch04_it02["ch04.it02: Mirror Imaging, Confirmation, and Anchoring"]
    ch03_it03 --> ch04_it02
    ch04_it01 --> ch04_it02
    ch04_it03["ch04.it03: Key Assumptions Check: Yom Kippur 1973"]
    ch01_it06 --> ch04_it03
    ch04_it02 --> ch04_it03
    ch04_it04["ch04.it04: Analysis of Competing Hypotheses"]
    ch00_it05 --> ch04_it04
    ch04_it03 --> ch04_it04
    ch04_it05["ch04.it05: Estimative Language: Likelihood versus Confidence"]
    ch00_it05 --> ch04_it05
    ch04_it04 --> ch04_it05
    ch04_it06["ch04.it06: Indicators, Warning, and Deception"]
    ch03_it07 --> ch04_it06
    ch04_it04 --> ch04_it06
    ch04_it07["ch04.it07: Post-Mortem: Iraq Weapons Estimate, 2002"]
    ch04_it05 --> ch04_it07
    ch04_it06 --> ch04_it07
    ch05_it01["ch05.it01: Where International Obligations Come From"]
    ch00_it01 --> ch05_it01
    ch05_it02["ch05.it02: Compliance Without a Police Force"]
    ch00_it03 --> ch05_it02
    ch05_it01 --> ch05_it02
    ch05_it03["ch05.it03: Courts and Tribunals: Borrowed Jurisdiction"]
    ch05_it02 --> ch05_it03
    ch05_it04["ch05.it04: Law of the Sea: Zones and Features"]
    ch00_it06 --> ch05_it04
    ch05_it01 --> ch05_it04
    ch05_it05["ch05.it05: The South China Sea Arbitration"]
    ch03_it07 --> ch05_it05
    ch05_it03 --> ch05_it05
    ch05_it04 --> ch05_it05
    ch05_it06["ch05.it06: When Treaties Break Down"]
    ch03_it06 --> ch05_it06
    ch05_it02 --> ch05_it06
    ch05_it07["ch05.it07: Verification and Arms Control"]
    ch00_it03 --> ch05_it07
    ch04_it06 --> ch05_it07
    ch05_it06 --> ch05_it07
    ch06_it01["ch06.it01: Who Decides, by What Rule, With What Tools"]
    ch00_it03 --> ch06_it01
    ch05_it02 --> ch06_it01
    ch06_it02["ch06.it02: UN Security Council: The Veto by Design"]
    ch06_it01 --> ch06_it02
    ch06_it03["ch06.it03: The Law on Using Force"]
    ch05_it01 --> ch06_it03
    ch06_it02 --> ch06_it03
    ch06_it04["ch06.it04: NATO: Consensus, Article 5, and Allied Forces"]
    ch02_it05 --> ch06_it04
    ch06_it01 --> ch06_it04
    ch06_it05["ch06.it05: ASEAN: Consensus and Non-Interference"]
    ch05_it05 --> ch06_it05
    ch06_it01 --> ch06_it05
    ch06_it06["ch06.it06: African Union: Power to Intervene on Paper"]
    ch06_it01 --> ch06_it06
    ch06_it03 --> ch06_it06
    ch07_it01["ch07.it01: EU: Pooled Sovereignty and Supranational Law"]
    ch05_it02 --> ch07_it01
    ch06_it01 --> ch07_it01
    ch07_it02["ch07.it02: WTO: Disputes and the Missing Appeal"]
    ch00_it06 --> ch07_it02
    ch05_it02 --> ch07_it02
    ch06_it01 --> ch07_it02
    ch07_it03["ch07.it03: IMF: Weighted Votes and Conditions"]
    ch06_it01 --> ch07_it03
    ch07_it04["ch07.it04: APEC: Voluntary Commitments Among Economies"]
    ch06_it01 --> ch07_it04
    ch07_it05["ch07.it05: Eight Designs Side by Side"]
    ch06_it02 --> ch07_it05
    ch06_it04 --> ch07_it05
    ch06_it05 --> ch07_it05
    ch06_it06 --> ch07_it05
    ch07_it01 --> ch07_it05
    ch07_it02 --> ch07_it05
    ch07_it03 --> ch07_it05
    ch07_it04 --> ch07_it05
    ch07_it06["ch07.it06: Does Trade Prevent War?"]
    ch00_it05 --> ch07_it06
    ch00_it06 --> ch07_it06
    ch01_it02 --> ch07_it06
    ch07_it07["ch07.it07: Sanctions and Weaponized Networks"]
    ch01_it05 --> ch07_it07
    ch07_it06 --> ch07_it07
    ch08_it01["ch08.it01: Naming the Lenses: Realism and Liberal Institutionalism"]
    ch03_it03 --> ch08_it01
    ch07_it05 --> ch08_it01
    ch07_it06 --> ch08_it01
    ch08_it02["ch08.it02: Norms, Identity, and Leaders"]
    ch08_it01 --> ch08_it02
    ch08_it03["ch08.it03: The Full Crisis Assessment"]
    ch01_it03 --> ch08_it03
    ch02_it04 --> ch08_it03
    ch03_it08 --> ch08_it03
    ch04_it05 --> ch08_it03
    ch05_it06 --> ch08_it03
    ch07_it05 --> ch08_it03
    ch07_it07 --> ch08_it03
    ch08_it02 --> ch08_it03
    ch08_it04["ch08.it04: Unseen Case: Crisis and Alliance Dispute"]
    ch08_it03 --> ch08_it04
    ch08_it05["ch08.it05: Unseen Case: Treaty Standoff and Intelligence Estimate"]
    ch08_it04 --> ch08_it05
```

## Chapter 0: Tools for Reading a Crisis *(Pre-Training)*

Before any theory, learners build the habits needed to describe who can do what to whom and how sure anyone can be.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | States, Sovereignty, and No World Police | `conceptual` | State, Sovereignty, Anarchy as no higher enforcer | Reading comprehension of adult-level English prose | Anarchy means constant chaos; The United Nations is a world government standing above states | - |
| `ch00.it02` | Actors, Interests, and Capabilities on a Timeline | `procedural` | Actor and interest, Capability versus intention, Crisis timeline | ch00.it01, Reading a labeled map and a simple table | Having a capability proves an intention to use it; A state has one obvious, unified motive | - |
| `ch00.it03` | When My Best Move Depends on Yours | `mixed` | Payoff ranking, Best response, Mutually worse outcome | ch00.it02, Basic arithmetic including fractions and percentages | One side can choose the outcome alone; If both sides are rational, the result must be good for both | - |
| `ch00.it04` | Observed, Inferred, or Assumed | `procedural` | Observation, Inference, Assumption | ch00.it02 | A confident official statement proves the fact it asserts | - |
| `ch00.it05` | Likelihood as Counts | `procedural` | Natural frequency, Base rate, Updating on a warning sign | ch00.it04, Basic arithmetic including fractions and percentages | The chance of the sign given an attack equals the chance of an attack given the sign; A dramatic clue makes a rare event likely | - |
| `ch00.it06` | Leverage: Trade, Sanctions, and Chokepoints | `mixed` | Imports and exports, Tariff and sanction, Chokepoint | ch00.it02, Reading a labeled map and a simple table | Cutting trade hurts only the target | - |

## Chapter 1: Deterrence Inside Real Crises

Reconstructing standoffs shows deterrence as an attempt to change what an adversary expects to gain or lose by acting.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | Cuba 1962: Reconstructing the Choices | `mixed` | Status quo, Challenger and defender, Crisis stakes | ch00.it02, ch00.it03 | The stronger side simply forced a one-sided retreat; The outcome was inevitable | `scene`: A schematic sea chart showing Cuba, its missile sites, the quarantine line, and approaching cargo ships, so the learner sees that the next move fell to the other side. |
| `ch01.it02` | Deterrence as Changing the Calculation | `conceptual` | Deterrence, Resolve, Acting versus waiting comparison | ch01.it01 | Deterrence just means having overwhelming force; A frightening threat deters even when waiting is intolerable to the challenger | - |
| `ch01.it03` | Deriving How Believable a Threat Must Be | `procedural` | Expected value, Probability of resistance, Credibility threshold | ch01.it02, ch00.it05, Rearranging a single equation with one unknown | Credibility is all-or-nothing, so a doubtful threat never deters; Payoff numbers are measured facts rather than contestable judgments | - |
| `ch01.it04` | Denial versus Punishment | `conceptual` | Deterrence by denial, Deterrence by punishment | ch01.it02 | Only the power to destroy cities deters | `comparison`: Two coastlines side by side: defenses that make a landing fail, versus a landing that succeeds but triggers a costly strike from a distant force. |
| `ch01.it05` | Deterrence versus Compellence | `conceptual` | Compellence, Deadline, Cost of visible reversal | ch01.it01, ch01.it02 | Every threat is deterrence | - |
| `ch01.it06` | When Deterrence Fails: Korea 1950 and the Falklands 1982 | `mixed` | Unclear commitment, Misjudged resolve, Unacceptable status quo | ch00.it04, ch01.it03, ch01.it05 | A failed deterrent shows the attacker was irrational; Military superiority guarantees deterrence | - |

## Chapter 2: Credibility, Commitment, and Alliances

A threat or promise moves an adversary only when believed, and belief depends on what backing down would cost and who else is bound.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Cheap Talk versus Costly Signals | `conceptual` | Cheap talk, Costly signal, Bluff | ch01.it03 | Louder or more extreme rhetoric is more credible | - |
| `ch02.it02` | Tying Hands and Sinking Costs | `conceptual` | Sunk-cost signal, Tied hands, Audience cost | ch02.it01 | Keeping every option open always strengthens a position | `metaphor_illustration`: Two cars on a collision course, one driver visibly throwing the steering wheel out of the window, so losing the option to swerve shifts the burden to the other. |
| `ch02.it03` | Extended Deterrence and Tripwires | `conceptual` | Extended deterrence, Tripwire force, Decoupling | ch01.it04, ch02.it02 | A forward force too small to win is useless | `annotated_object`: West Berlin as a small enclave deep inside opposing territory, its garrison annotated as unable to win yet impossible to attack without hitting the patron's soldiers. |
| `ch02.it04` | The Alliance Dilemma | `conceptual` | Abandonment risk, Entrapment risk, Burden-sharing | ch00.it03, ch02.it03 | Allies share identical interests; A stronger commitment costs the guarantor nothing | - |
| `ch02.it05` | Reading Commitment Texts | `mixed` | Mutual-defense clause, Security assurance, Strategic ambiguity | ch00.it01, ch02.it04 | A security assurance is a promise to fight; NATO Article 5 automatically sends every member to war | - |

## Chapter 3: Escalation and Crisis Management

Crises climb through thresholds, and fear, misperception, chance, and deliberate risk-taking can push both sides further than either planned.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Thresholds and Escalation Ladders | `conceptual` | Escalation, Threshold, Vertical and horizontal escalation | ch01.it05, ch02.it02 | Escalation is a smooth dial with equal steps; Every escalation is an irrational loss of temper | - |
| `ch03.it02` | The Security Dilemma and Spirals | `conceptual` | Security dilemma, Spiral model, Offense-defense distinguishability | ch00.it03, ch03.it01 | Defensive intentions are obvious to the other side | `comparison`: One coastal missile battery drawn twice: as its owner sees it, a shield over home waters, and as the neighbor sees it, a spear over shared sea lanes. |
| `ch03.it03` | Greedy or Insecure? Diagnosing the Adversary | `procedural` | Deterrence model versus spiral model, Motive-diagnostic evidence, Reassurance | ch01.it06, ch03.it02 | Firmness is right whatever the adversary's motive; Any concession invites further aggression | - |
| `ch03.it04` | Inadvertent and Accidental Escalation | `mixed` | Misperception under time pressure, Loss of control, Inadvertent escalation | ch03.it01 | Wars start only when leaders deliberately choose them | - |
| `ch03.it05` | Brinkmanship: Threats That Leave Something to Chance | `conceptual` | Brinkmanship, Shared risk, Risk manipulation | ch02.it02, ch03.it04 | A threat that would also ruin the threatener can never influence anyone | `metaphor_illustration`: Two climbers roped together near a cliff edge, one stepping closer to the drop to raise the shared chance of a fall. |
| `ch03.it06` | Nuclear Forces and Crisis Stability | `conceptual` | Second-strike capability, First-strike incentive, Crisis stability | ch01.it04, ch03.it01 | More weapons always means more stability; Missile defenses are purely defensive and therefore always stabilizing | - |
| `ch03.it07` | Gray-Zone Pressure and Salami Tactics | `mixed` | Gray-zone action, Salami slicing, Fait accompli | ch02.it05, ch03.it01 | Anything short of armed attack has no strategic weight; Alliance trigger wording automatically covers coercion short of force | - |
| `ch03.it08` | Off-Ramps and De-escalation | `procedural` | Off-ramp, Face-saving concession, Crisis communication channel | ch03.it03, ch03.it05 | De-escalation requires one side to admit defeat | - |

## Chapter 4: Structured Intelligence Judgment

Analysts turn partial and possibly deceptive evidence into auditable estimates that state likelihood, confidence, and what would change the judgment.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Grading Sources and Reports | `procedural` | Source reliability, Information credibility, Circular reporting | ch00.it04 | A reliable source cannot be wrong; Matching reports prove independent confirmation | - |
| `ch04.it02` | Mirror Imaging, Confirmation, and Anchoring | `conceptual` | Mirror imaging, Confirmation bias, Anchoring | ch03.it03, ch04.it01 | Experts with more information are immune to bias | - |
| `ch04.it03` | Key Assumptions Check: Yom Kippur 1973 | `procedural` | Key assumption, Linchpin test, Governing concept | ch01.it06, ch04.it02 | Surprise attacks happen because there were no warning signs | - |
| `ch04.it04` | Analysis of Competing Hypotheses | `procedural` | Competing hypotheses, Diagnostic evidence, Disconfirmation | ch00.it05, ch04.it03 | The hypothesis with the most supporting items wins | - |
| `ch04.it05` | Estimative Language: Likelihood versus Confidence | `procedural` | Estimative probability terms, Analytic confidence, Calibration | ch00.it05, ch04.it04 | High confidence means high likelihood; A phrase like serious possibility means the same to every reader | - |
| `ch04.it06` | Indicators, Warning, and Deception | `mixed` | Indicator, Warning threshold, Denial and deception | ch03.it07, ch04.it04 | Troop movements alone reveal intent | `annotated_object`: An overhead reconnaissance frame of a border area with annotated field hospitals, fuel depots, and inflatable decoys, separating costly preparations from cheap fakes. |
| `ch04.it07` | Post-Mortem: Iraq Weapons Estimate, 2002 | `mixed` | Collection gap, Alternative analysis, Hindsight bias | ch04.it05, ch04.it06 | The correct answer was obvious at the time | - |

## Chapter 5: Law and Treaties Without a World Sovereign

International law works through consent, reciprocity, reputation, and lawful self-help rather than a global police force, and agreements can erode or end in distinct ways.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Where International Obligations Come From | `factual` | Treaty, Customary international law, State consent | ch00.it01 | UN General Assembly resolutions are binding legislation; A treaty binds non-parties simply because most states joined it | - |
| `ch05.it02` | Compliance Without a Police Force | `conceptual` | Reciprocity, Reputation cost, Countermeasure | ch00.it03, ch05.it01 | International law has a sovereign enforcer like domestic courts and police; Without an enforcer, international law never changes behavior | `comparison`: A domestic judgment carried out by an officer seizing property, beside an international award where the officer's place is empty and other states decide whether to apply pressure. |
| `ch05.it03` | Courts and Tribunals: Borrowed Jurisdiction | `conceptual` | Consent to jurisdiction, Binding judgment versus advisory opinion, Non-participation | ch05.it02 | Refusing to participate voids a ruling; Any state can take any other to the International Court of Justice | - |
| `ch05.it04` | Law of the Sea: Zones and Features | `factual` | Territorial sea, Exclusive economic zone, Maritime feature status | ch00.it06, ch05.it01, Reading a labeled map and a simple table | Building on a reef gives it a 200-nautical-mile zone; An exclusive economic zone is sovereign territory | `annotated_object`: A coast-to-ocean cross-section with 12 and 200 nautical mile limits and an island, a rock, and a low-tide elevation, each showing which zones it generates. |
| `ch05.it05` | The South China Sea Arbitration | `mixed` | Arbitral award, Historic-rights claim, Legal entitlement versus physical control | ch03.it07, ch05.it03, ch05.it04 | The award decided who owns the disputed islands and reefs; A favorable award enforces itself | - |
| `ch05.it06` | When Treaties Break Down | `mixed` | Material breach, Withdrawal clause, Suspension, Expiry | ch03.it06, ch05.it02 | Leaving a treaty is always illegal; A treaty's collapse automatically starts an arms race | - |
| `ch05.it07` | Verification and Arms Control | `conceptual` | Verification, Breakout time, Political commitment versus treaty | ch00.it03, ch04.it06, ch05.it06 | Verification must be perfect to be worthwhile; An agreement without inspections constrains as much as one with them | - |

## Chapter 6: Security Institutions as Contrasting Designs

The UN, NATO, ASEAN, and African Union distribute votes, obligations, and capabilities differently, so member power passes through each in a different way.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Who Decides, by What Rule, With What Tools | `conceptual` | Decision rule, Delegated authority, Means of implementation | ch00.it03, ch05.it02 | Multilateral bodies act independently of member power; Multilateral bodies are mere puppets with no effect of their own | `comparison`: One proposal in three rooms: a single veto card stops it, it passes only if no seat objects, or weighted vote stacks carry it past a line. |
| `ch06.it02` | UN Security Council: The Veto by Design | `mixed` | Permanent-member veto, Chapter VII resolution, General Assembly alternative route | ch06.it01 | The veto is a malfunction rather than a deliberate design choice; The UN has a standing army it can deploy on its own | - |
| `ch06.it03` | The Law on Using Force | `factual` | Prohibition on force, Self-defense, Council authorization | ch05.it01, ch06.it02 | Claiming self-defense makes a use of force lawful; Any state may use force to punish a breach of international law | - |
| `ch06.it04` | NATO: Consensus, Article 5, and Allied Forces | `mixed` | Article 4 consultation, Integrated command, National force contribution | ch02.it05, ch06.it01 | NATO's military power belongs to the organization rather than its members | - |
| `ch06.it05` | ASEAN: Consensus and Non-Interference | `mixed` | Non-interference, ASEAN centrality, Dialogue forum function | ch05.it05, ch06.it01 | A forum that cannot reach consensus has no function | - |
| `ch06.it06` | African Union: Power to Intervene on Paper | `mixed` | Article 4(h) intervention, Peace and Security Council, Suspension for unconstitutional change | ch06.it01, ch06.it03 | A written right to intervene means the organization will intervene | - |

## Chapter 7: Economic Institutions, Interdependence, and Coercion

The EU, WTO, IMF, and APEC show how economic ties create rules and leverage without guaranteeing peace.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | EU: Pooled Sovereignty and Supranational Law | `conceptual` | Supranationalism, Qualified majority voting, Primacy of EU law | ch05.it02, ch06.it01 | The EU decides everything by unanimity; EU law binds members no differently from an ordinary treaty | - |
| `ch07.it02` | WTO: Disputes and the Missing Appeal | `mixed` | Dispute panel, Authorized retaliation, Appeal into the void | ch00.it06, ch05.it02, ch06.it01 | The WTO can fine a country or force it to change its law | - |
| `ch07.it03` | IMF: Weighted Votes and Conditions | `conceptual` | Quota-weighted voting, Supermajority blocking power, Loan conditionality | ch06.it01, Basic arithmetic including fractions and percentages | Each IMF member has one equal vote; IMF lending decisions are purely technical | - |
| `ch07.it04` | APEC: Voluntary Commitments Among Economies | `factual` | Non-binding commitment, Member economy, Peer pressure | ch06.it01 | A leaders' declaration is a binding treaty | - |
| `ch07.it05` | Eight Designs Side by Side | `mixed` | Binding-to-voluntary spectrum, Blocking power, Forum choice | ch06.it02, ch06.it04, ch06.it05, ch06.it06, ch07.it01, ch07.it02, ch07.it03, ch07.it04 | Stronger legal obligation is always better design; Institutions are interchangeable stages that yield the same outcome | - |
| `ch07.it06` | Does Trade Prevent War? | `conceptual` | Opportunity cost of war, Trade expectations, Asymmetric dependence, Reverse causation | ch00.it05, ch00.it06, ch01.it02 | Trade interdependence prevents war; Trade has no bearing on war | `metaphor_illustration`: Two houses linked by water pipes with shut-off valves, first with valves split evenly, then mostly held by one side as it announces closure. |
| `ch07.it07` | Sanctions and Weaponized Networks | `mixed` | Economic compellence, Network chokepoint, Target adaptation | ch01.it05, ch07.it06 | Sanctions that cause heavy economic pain reliably change behavior | - |

## Chapter 8: Integrated Judgment on Unseen Cases

Theory labels arrive only after their mechanisms are familiar, and learners then assess unfamiliar cases end to end without scaffolding.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Naming the Lenses: Realism and Liberal Institutionalism | `conceptual` | Realism, Liberal institutionalism | ch03.it03, ch07.it05, ch07.it06 | A school of thought is a proven description of the world rather than a partial model | - |
| `ch08.it02` | Norms, Identity, and Leaders | `conceptual` | Constructivism, Norms and identity, Leader-level explanation | ch08.it01 | Norms are only rhetoric and never constrain action | `metaphor_illustration`: One crisis scene viewed through three lenses that sharpen force balances, rules and ties, or identities respectively, while blurring the rest. |
| `ch08.it03` | The Full Crisis Assessment | `procedural` | Assessment protocol, Scenario branches, Scenario signposts | ch01.it03, ch02.it04, ch03.it08, ch04.it05, ch05.it06, ch07.it05, ch07.it07, ch08.it02 | A good assessment delivers one certain forecast | - |
| `ch08.it04` | Unseen Case: Crisis and Alliance Dispute | `procedural` | Analogy testing, Counter-estimate | ch08.it03 | The most familiar historical analogy settles the new case | - |
| `ch08.it05` | Unseen Case: Treaty Standoff and Intelligence Estimate | `procedural` | Estimate critique, Revision on new reporting | ch08.it04 | Changing an estimate after new evidence shows weak analysis | - |
