# Course Blueprint: Brain Systems & Cognitive Architecture

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen pop-neuroscience claim, fMRI headline, or learning/sleep/attention intervention, judge its biological plausibility from neural-circuit, plasticity, and measurement limits unaided.
- **Assumed Prerequisites:** Reading comprehension of short news headlines and plain-English paragraphs, Basic arithmetic: counting, multiplying, dividing, and reading percentages, Everyday experience of remembering, forgetting, sleeping, and getting distracted
- **Detected Pre-Training Gaps:** Systems thinking: parts, links, and behavior that emerges from their interaction, Distributed processing: parallel routes, redundancy, bottlenecks, and feedback loops, Neuron signaling: spikes, synapses, excitation, inhibition, and adjustable connection strength, Causal evidence: control conditions, random assignment, and confounds, Counting-based conditional reasoning: base rates, and why 'fires set off alarms' differs from 'alarms mean fire' (no formal probability assumed), Noise, averaging, and false alarms when many things are tested (no statistics formalism assumed)

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production
Domain [Distributed Systems | novice]: known=none specified (Teach from first principles; assume no prior exposure in this domain.)
Domain [Systems Thinking | novice]: known=none specified (Teach from first principles; assume no prior exposure in this domain.)

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Parts, Links, and What a System Does"]
    ch00_it02["ch00.it02: Many Routes at Once: Backups, Bottlenecks, and Loops"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: The Neuron: A Cell That Sends Pulses"]
    ch00_it01 --> ch00_it03
    ch00_it04["ch00.it04: Go, Brake, and Adjustable Connections"]
    ch00_it02 --> ch00_it04
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: Fair Tests: What Actually Caused the Difference?"]
    ch00_it06["ch00.it06: Counting Backwards: Fires Trigger Alarms, but Many Alarms Aren't Fires"]
    ch00_it07["ch00.it07: Noise, Averaging, and Lucky Hits"]
    ch00_it06 --> ch00_it07
    ch01_it01["ch01.it01: Learning Without Remembering: The Mirror-Drawing Case"]
    ch00_it01 --> ch01_it01
    ch00_it05 --> ch01_it01
    ch01_it02["ch01.it02: What the Damage Spared: Holding, Storing, and Keeping"]
    ch01_it01 --> ch01_it02
    ch01_it03["ch01.it03: Double Dissociations: Two Patients, Opposite Losses"]
    ch01_it02 --> ch01_it03
    ch00_it05 --> ch01_it03
    ch01_it04["ch01.it04: Necessary Is Not 'Located Here'"]
    ch01_it03 --> ch01_it04
    ch00_it02 --> ch01_it04
    ch01_it05["ch01.it05: Case Lab: Rewriting 'Brain Center' Claims"]
    ch01_it04 --> ch01_it05
    ch00_it07 --> ch01_it05
    ch02_it01["ch02.it01: 'Brain Scan Shows You Love Your Phone': Headline vs. Experiment"]
    ch00_it05 --> ch02_it01
    ch01_it05 --> ch02_it01
    ch02_it02["ch02.it02: Blood, Not Spikes: The BOLD Signal"]
    ch02_it01 --> ch02_it02
    ch00_it04 --> ch02_it02
    ch02_it03["ch02.it03: Slow and Blurry: Limits in Time and Space"]
    ch02_it02 --> ch02_it03
    ch00_it07 --> ch02_it03
    ch02_it04["ch02.it04: Thousands of Tests, Small Groups, and a Dead Salmon"]
    ch02_it01 --> ch02_it04
    ch00_it07 --> ch02_it04
    ch02_it05["ch02.it05: Reverse Inference: Why an Active Insula Can't Prove Love"]
    ch02_it01 --> ch02_it05
    ch00_it06 --> ch02_it05
    ch01_it05 --> ch02_it05
    ch02_it06["ch02.it06: Converging Evidence: Timing Tools and Temporary Disruption"]
    ch02_it03 --> ch02_it06
    ch02_it05 --> ch02_it06
    ch01_it04 --> ch02_it06
    ch02_it07["ch02.it07: Autopsy Lab: Rewrite the Broken Headline"]
    ch02_it04 --> ch02_it07
    ch02_it06 --> ch02_it07
    ch03_it01["ch03.it01: Does Sleep Shield Memories or Strengthen Them?"]
    ch01_it02 --> ch03_it01
    ch00_it05 --> ch03_it01
    ch03_it02["ch03.it02: The Sleeping Brain Replays the Maze"]
    ch03_it01 --> ch03_it02
    ch00_it03 --> ch03_it02
    ch03_it03["ch03.it03: Cued in the Night: Targeted Memory Reactivation"]
    ch03_it02 --> ch03_it03
    ch03_it04["ch03.it04: Fast Notebook, Slow Library: Two Learners Working Together"]
    ch03_it02 --> ch03_it04
    ch00_it04 --> ch03_it04
    ch03_it05["ch03.it05: Before and After: Sleep Loss and Rival Accounts"]
    ch03_it04 --> ch03_it05
    ch03_it06["ch03.it06: Audit a Sleep-Boosting Gadget"]
    ch03_it03 --> ch03_it06
    ch03_it05 --> ch03_it06
    ch04_it01["ch04.it01: Two Roads from the Eyes"]
    ch01_it03 --> ch04_it01
    ch00_it02 --> ch04_it01
    ch04_it02["ch04.it02: Many-to-Many: One Region, Many Jobs; One Job, Many Regions"]
    ch04_it01 --> ch04_it02
    ch02_it05 --> ch04_it02
    ch01_it04 --> ch04_it02
    ch04_it03["ch04.it03: Networks, Hubs, and Connectivity Claims"]
    ch04_it02 --> ch04_it03
    ch02_it02 --> ch04_it03
    ch00_it05 --> ch04_it03
    ch04_it04["ch04.it04: Testing Architecture Myths"]
    ch04_it03 --> ch04_it04
    ch05_it01["ch05.it01: Connections That Strengthen and Weaken"]
    ch00_it04 --> ch05_it01
    ch03_it04 --> ch05_it01
    ch05_it02["ch05.it02: Visible Changes: Taxi Drivers and Jugglers"]
    ch05_it01 --> ch05_it02
    ch02_it04 --> ch05_it02
    ch00_it05 --> ch05_it02
    ch05_it03["ch05.it03: Specificity and Transfer: Why Brain Games Disappoint"]
    ch05_it02 --> ch05_it03
    ch00_it05 --> ch05_it03
    ch05_it04["ch05.it04: Windows and Gates: When Change Comes Easily"]
    ch05_it03 --> ch05_it04
    ch03_it05 --> ch05_it04
    ch05_it05["ch05.it05: Audit a 'Rewire Your Brain' Program"]
    ch05_it04 --> ch05_it05
    ch03_it06 --> ch05_it05
    ch06_it01["ch06.it01: Missing the Obvious: Selection Under Load"]
    ch00_it02 --> ch06_it01
    ch04_it03 --> ch06_it01
    ch06_it02["ch06.it02: Biased Competition: How Goals Tilt the Contest"]
    ch06_it01 --> ch06_it02
    ch00_it04 --> ch06_it02
    ch06_it03["ch06.it03: Working Memory and the Multitasking Bottleneck"]
    ch06_it02 --> ch06_it03
    ch06_it04["ch06.it04: Arousal, Expectation, and 'Focus Hack' Claims"]
    ch06_it03 --> ch06_it04
    ch05_it03 --> ch06_it04
    ch02_it06 --> ch06_it04
    ch07_it01["ch07.it01: Wanting Without Liking"]
    ch01_it03 --> ch07_it01
    ch00_it04 --> ch07_it01
    ch07_it02["ch07.it02: Prediction Errors: Dopamine as a Teaching Signal"]
    ch07_it01 --> ch07_it02
    ch07_it03["ch07.it03: Reward Loops: Where Dopamine Meets Plasticity"]
    ch07_it02 --> ch07_it03
    ch05_it01 --> ch07_it03
    ch04_it03 --> ch07_it03
    ch07_it04["ch07.it04: One Chemical, Many Jobs: Neuromodulation"]
    ch07_it03 --> ch07_it04
    ch04_it02 --> ch07_it04
    ch07_it05["ch07.it05: Audit a 'Dopamine Detox' Claim"]
    ch07_it04 --> ch07_it05
    ch02_it07 --> ch07_it05
    ch08_it01["ch08.it01: Three Lenses, One Calibrated Verdict"]
    ch02_it07 --> ch08_it01
    ch03_it06 --> ch08_it01
    ch04_it04 --> ch08_it01
    ch05_it05 --> ch08_it01
    ch06_it04 --> ch08_it01
    ch07_it05 --> ch08_it01
    ch08_it02["ch08.it02: Look-Alike Claims, Unequal Evidence"]
    ch08_it01 --> ch08_it02
    ch08_it03["ch08.it03: Unseen Claims, Unaided Verdicts"]
    ch08_it02 --> ch08_it03
```

## Chapter 0: Starter Kit: Systems, Neurons, and Fair Tests *(Pre-Training)*

Every brain claim leans on three tools: how parts make a system, how neurons signal, and how evidence can mislead.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Parts, Links, and What a System Does | `conceptual` | component (node), connection (link), function emerging from interaction | - | Each part has one job, so listing the parts explains the whole; The part whose removal breaks something is the part that does that thing | - |
| `ch00.it02` | Many Routes at Once: Backups, Bottlenecks, and Loops | `conceptual` | parallel processing, redundancy, bottleneck, feedback loop | ch00.it01 | A working system needs one central boss that makes every decision; If removing a part changes nothing, the part was doing nothing | - |
| `ch00.it03` | The Neuron: A Cell That Sends Pulses | `mixed` | neuron, spike (action potential) and firing rate, synapse and neurotransmitter | ch00.it01 | A stronger stimulus makes each spike bigger; A single neuron holds a whole idea or memory by itself | - |
| `ch00.it04` | Go, Brake, and Adjustable Connections | `conceptual` | excitatory input, inhibitory input, adjustable synaptic strength | ch00.it02, ch00.it03 | More brain activity always means better performance; Inhibition means that part of the brain is switched off | - |
| `ch00.it05` | Fair Tests: What Actually Caused the Difference? | `mixed` | correlation versus causation, control condition, random assignment, confound | - | If two things go together, one must cause the other; Improvement from before to after proves the intervention worked | - |
| `ch00.it06` | Counting Backwards: Fires Trigger Alarms, but Many Alarms Aren't Fires | `procedural` | counting out of 1,000 cases (natural frequencies), base rate, direction of an 'if' statement | Basic arithmetic: counting, multiplying, dividing, and reading percentages | If most cases of X show signal Y, then seeing Y means X is probably happening | - |
| `ch00.it07` | Noise, Averaging, and Lucky Hits | `mixed` | measurement noise, averaging repeated trials, false alarm, many-tests multiplication | ch00.it06 | A result that passes the cutoff cannot be a fluke; Testing more things can only make findings more trustworthy | - |

## Chapter 1: Broken Brains as Experiments: Lesion Dissociations

What survives and what fails after damage reveals how abilities are divided, without showing that any one spot 'is' a function.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | Learning Without Remembering: The Mirror-Drawing Case | `conceptual` | brain lesion as a natural experiment, preserved versus impaired ability, event memory versus skill memory | ch00.it01, ch00.it05 | Memory is one storage box that either works or doesn't; If you can't remember practicing, you didn't learn anything | - |
| `ch01.it02` | What the Damage Spared: Holding, Storing, and Keeping | `conceptual` | short-term holding versus long-term storage, forming new memories versus keeping old ones, cortex and hippocampus | ch01.it01 | The hippocampus is where all memories are stored | - |
| `ch01.it03` | Double Dissociations: Two Patients, Opposite Losses | `mixed` | single dissociation, double dissociation, task-difficulty confound | ch01.it02, ch00.it05 | One patient losing A but keeping B proves A and B are separate; A double dissociation proves each ability lives in its own sealed-off module | `comparison`: Two people at a tilted slot, side by side: one posts a card through it accurately but cannot match its angle from a distance; the other matches the angle correctly but misaims the hand when posting. |
| `ch01.it04` | Necessary Is Not 'Located Here' | `conceptual` | necessary versus sufficient, disconnection (cut wiring), remote disruption of connected areas, reorganization after injury | ch01.it03, ch00.it02 | If damaging R removes F, then R is the brain's 'F center'; Recovery after damage means the damaged area was unimportant | - |
| `ch01.it05` | Case Lab: Rewriting 'Brain Center' Claims | `procedural` | claim-strength ladder (involved, necessary, sufficient), single-case versus group evidence | ch01.it04, ch00.it07 | One dramatic patient settles how every brain works | - |

## Chapter 2: Headline Autopsy: What fMRI Can and Cannot Tell You

A colored blob is a delayed, blurred, statistical difference in blood oxygenation, not a photograph of a thought.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | 'Brain Scan Shows You Love Your Phone': Headline vs. Experiment | `mixed` | claim-measurement gap, task-minus-control contrast, activation map | ch00.it05, ch01.it05 | The colored spot is the only part of the brain that is working; Blob color shows how hard that area is working in absolute terms | - |
| `ch02.it02` | Blood, Not Spikes: The BOLD Signal | `conceptual` | blood-flow response to neural activity, BOLD (blood-oxygen-level-dependent) signal, input and local processing versus output firing | ch02.it01, ch00.it04 | fMRI directly records neurons firing; A stronger BOLD signal means the neurons there are more excited | `metaphor_illustration`: A few windows on a city block flicker briefly; seconds later, supply trucks crowd the whole block, and the observer's camera can see only the trucks. |
| `ch02.it03` | Slow and Blurry: Limits in Time and Space | `conceptual` | hemodynamic (blood-response) delay, temporal resolution, voxel and spatial resolution | ch02.it02, ch00.it07 | fMRI shows the brain working in real time, like a video; Each voxel is like a camera pixel showing single neurons | - |
| `ch02.it04` | Thousands of Tests, Small Groups, and a Dead Salmon | `procedural` | multiple-comparisons correction, circular voxel selection, small-sample instability | ch02.it01, ch00.it07 | If the software colors a voxel, the activation is real; A striking brain-trait correlation in 20 people will hold in the next 20 | - |
| `ch02.it05` | Reverse Inference: Why an Active Insula Can't Prove Love | `procedural` | forward inference, reverse inference, region selectivity | ch02.it01, ch00.it06, ch01.it05 | Because fear can activate the amygdala, amygdala activation means fear; Once a study links a region to an emotion, seeing that region active elsewhere proves the emotion | `metaphor_illustration`: One kitchen smoke alarm sounding for burnt toast, a smoking pan, shower steam, and a real fire, so that the beep alone cannot say which. |
| `ch02.it06` | Converging Evidence: Timing Tools and Temporary Disruption | `conceptual` | EEG (fine timing, coarse location), TMS (temporary causal disruption), converging evidence | ch02.it03, ch02.it05, ch01.it04 | One striking scan is enough to prove a region causes a behavior; All brain tools see the same thing, just at different prices | - |
| `ch02.it07` | Autopsy Lab: Rewrite the Broken Headline | `procedural` | group average versus individual reading, downgrading a claim to match its design | ch02.it04, ch02.it06 | Rejecting an overclaim means the underlying finding is fake; A group-average difference lets you read any one person's mind from their scan | - |

## Chapter 3: Memory While You Sleep: Consolidation Experiments

Sleep experiments catch memories being reprocessed after learning and show where sleep-learning promises overreach.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Does Sleep Shield Memories or Strengthen Them? | `conceptual` | memory consolidation, interference account, active-consolidation account | ch01.it02, ch00.it05 | A memory is finished the moment you learn it; Less forgetting after sleep proves by itself that sleep strengthens memories | - |
| `ch03.it02` | The Sleeping Brain Replays the Maze | `mixed` | sleep stages (deep slow-wave versus REM), neural replay, sharp-wave ripples | ch03.it01, ch00.it03 | The brain switches off during sleep; Replay is a literal video rerun of the day | - |
| `ch03.it03` | Cued in the Night: Targeted Memory Reactivation | `mixed` | targeted memory reactivation, cue-specificity control, strengthening old versus learning new | ch03.it02 | Playing lessons all night can teach you a new language | `scene`: A learner studying card-pair locations beside a rose scent, then in deep sleep receiving the same scent, next to a matched control night without it. |
| `ch03.it04` | Fast Notebook, Slow Library: Two Learners Working Together | `conceptual` | fast hippocampal learning, slow cortical integration, catastrophic interference (overwriting) | ch03.it02, ch00.it04 | Memories are moved like files between folders, leaving nothing behind | - |
| `ch03.it05` | Before and After: Sleep Loss and Rival Accounts | `conceptual` | impaired encoding after sleep loss, synaptic downscaling account, weighing rival explanations | ch03.it04 | Sleep helps memory only by making connections stronger; Catch-up sleep fully restores whatever a sleepless night cost | - |
| `ch03.it06` | Audit a Sleep-Boosting Gadget | `procedural` | plausible-but-unproven verdict, promised versus demonstrated effect size | ch03.it03, ch03.it05 | If a gadget's mechanism is real, its advertised benefit must be real | - |

## Chapter 4: Circuits, Not Spots: How the Brain Divides Labor

Regions are specialized but never solo: each can serve many jobs, and each ability emerges from interacting circuits.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Two Roads from the Eyes | `conceptual` | regional specialization, ventral (identify) pathway, dorsal (guide action) pathway | ch01.it03, ch00.it02 | The two visual pathways are sealed pipelines that never exchange information | - |
| `ch04.it02` | Many-to-Many: One Region, Many Jobs; One Job, Many Regions | `conceptual` | reuse (one region, many functions), degeneracy (many routes to one function), specialization without isolation | ch04.it01, ch02.it05, ch01.it04 | Each brain region is an isolated module with a single job; Since regions do many things, any region can do anything | `metaphor_illustration`: A transit system with a busy hub serving several lines and two different routes to one destination; closing a stop reroutes some journeys and breaks others. |
| `ch04.it03` | Networks, Hubs, and Connectivity Claims | `conceptual` | structural connectivity (wiring), functional connectivity (signals moving together), network hub | ch04.it02, ch02.it02, ch00.it05 | Areas whose activity correlates must be directly wired and driving each other | - |
| `ch04.it04` | Testing Architecture Myths | `mixed` | lateralization (real but partial), distributed whole-brain use | ch04.it03 | People are either logical left-brain types or creative right-brain types; We use only 10% of our brains | - |

## Chapter 5: Plasticity: What Experience Can and Cannot Rewire

Learning changes connections in specific, gated, age-dependent ways, so 'it rewires your brain' is never by itself evidence of benefit.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Connections That Strengthen and Weaken | `conceptual` | timing-based (Hebbian) change, long-term potentiation (lasting strengthening), long-term depression (lasting weakening, unrelated to mood) | ch00.it04, ch03.it04 | Learning only ever adds or strengthens connections; Any two things active at the same time automatically get wired together | - |
| `ch05.it02` | Visible Changes: Taxi Drivers and Jugglers | `mixed` | structural plasticity, before-and-after (longitudinal) design, partial reversal without use | ch05.it01, ch02.it04, ch00.it05 | A bigger region in experts proves that training grew it; Volume changes on a scan show exactly which cells or connections changed | - |
| `ch05.it03` | Specificity and Transfer: Why Brain Games Disappoint | `conceptual` | training specificity, near versus far transfer, active control group | ch05.it02, ch00.it05 | Playing memory games makes you smarter in general, like building a muscle | `metaphor_illustration`: A meadow where daily walking wears one clear footpath and slightly flattens the grass beside it, while the rest of the field stays untouched. |
| `ch05.it04` | Windows and Gates: When Change Comes Easily | `conceptual` | sensitive periods, adult plasticity and its limits, gating by attention, sleep, and chemical signals | ch05.it03, ch03.it05 | After childhood the brain's wiring is fixed; Neuroplasticity means any ability can be rewired quickly at any age | - |
| `ch05.it05` | Audit a 'Rewire Your Brain' Program | `procedural` | 'changes the brain' is not 'benefits you', spaced retrieval practice as a well-supported contrast case | ch05.it04, ch03.it06 | Any program that changes brain scans must be helping you; Every brain-based learning claim is hype | - |

## Chapter 6: Attention and Working Memory: The Narrow Gate

Attention is competition for limited processing, so every focus or multitasking claim must fit a system that cannot process everything at once.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Missing the Obvious: Selection Under Load | `conceptual` | selective attention, inattentional blindness, limited processing capacity | ch00.it02, ch04.it03 | Whatever reaches your eyes gets noticed and stored | - |
| `ch06.it02` | Biased Competition: How Goals Tilt the Contest | `conceptual` | competition between signals, top-down bias from frontal and parietal areas, gain boost and suppression | ch06.it01, ch00.it04 | One attention center at the front of the brain shines a spotlight on things | - |
| `ch06.it03` | Working Memory and the Multitasking Bottleneck | `conceptual` | working memory limit (about 3–4 chunks), task-switching cost, automaticity | ch06.it02 | Skilled multitaskers do two demanding tasks at full quality at the same time; Trying harder expands working memory without limit | `metaphor_illustration`: A single turnstile where two demanding task queues must alternate and lose time at every swap, while a well-practiced task slips through a side gate. |
| `ch06.it04` | Arousal, Expectation, and 'Focus Hack' Claims | `mixed` | arousal and performance (rough inverted-U), expectation effects, claimed-mechanism check | ch06.it03, ch05.it03, ch02.it06 | A beat at a brain-wave frequency automatically tunes the brain into focus; Attention spans have shrunk to a few seconds, so sustained focus is biologically gone | - |

## Chapter 7: Dopamine Beyond Pleasure

Dopamine helps teach predictions and energize pursuit rather than acting as a pleasure meter, and a brain chemical's effect depends on where and how it acts.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Wanting Without Liking | `conceptual` | dopamine as a signaling chemical, wanting (pursuit), liking (pleasure reaction) | ch01.it03, ch00.it04 | Dopamine is the brain's pleasure chemical | `comparison`: Two panels of a dopamine-depleted rat: a sweet drop on its tongue still draws contented licking, while food a short walk away goes unpursued. |
| `ch07.it02` | Prediction Errors: Dopamine as a Teaching Signal | `procedural` | expected versus received reward, reward prediction error, signal shift to the predicting cue | ch07.it01, Basic arithmetic: counting, multiplying, dividing, and reading percentages | Dopamine responds more the nicer a reward is, whether or not it was expected | - |
| `ch07.it03` | Reward Loops: Where Dopamine Meets Plasticity | `conceptual` | cortex–basal ganglia loop, dopamine-gated synaptic change, habit learning | ch07.it02, ch05.it01, ch04.it03 | Habits are stored as a pleasant feeling inside one 'reward center' | - |
| `ch07.it04` | One Chemical, Many Jobs: Neuromodulation | `conceptual` | neuromodulation (slower, broader tuning), receptor- and location-dependent effects, open questions about dopamine's roles | ch07.it03, ch04.it02 | Each brain chemical carries one specific emotion; Eating 'dopamine foods' tops up pleasure in the brain | - |
| `ch07.it05` | Audit a 'Dopamine Detox' Claim | `procedural` | behavioral versus neurochemical claim, unmeasured-mechanism flag | ch07.it04, ch02.it07 | Avoiding fun drains and refills a dopamine tank; A reward-area blob on fMRI measures dopamine release | - |

## Chapter 8: The Plausibility Audit: Judging Unseen Claims

Fuse the circuit, plasticity, and measurement lenses into calibrated, unaided verdicts on claims you have never seen.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Three Lenses, One Calibrated Verdict | `procedural` | claim split by lens (circuit, plasticity, measurement), verdict scale (implausible to well-supported), plausibility versus proof | ch02.it07, ch03.it06, ch04.it04, ch05.it05, ch06.it04, ch07.it05 | A claim is either proven true or completely false; A plausible mechanism is proof that something works | - |
| `ch08.it02` | Look-Alike Claims, Unequal Evidence | `mixed` | evidence strength independent of brain imagery, decisive next test | ch08.it01 | A brain image or neuroscience jargon makes a claim better supported | `comparison`: Two near-identical claim cards carrying the same brain picture: beneath one, a single uncontrolled scan of a few people; beneath the other, repeated randomized trials measuring real-world outcomes. |
| `ch08.it03` | Unseen Claims, Unaided Verdicts | `procedural` | mixed-domain transfer, written justification with a confidence level | ch08.it02 | Without reading the original study, I can't judge anything about a claim; Finding one flaw is enough to declare the whole claim false | - |
