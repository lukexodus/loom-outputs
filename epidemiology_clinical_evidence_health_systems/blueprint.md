# Course Blueprint: Epidemiology, Clinical Evidence & Health Systems

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen medical study, screening test claim, outbreak metric, or health-financing proposal, judge the real effect size, predictive value, transmission risk, and system incentive flaws unaided.
- **Assumed Prerequisites:** plain-English reading, whole-number arithmetic with a calculator, everyday experience of shopping and visiting a clinic or pharmacy
- **Detected Pre-Training Gaps:** Proportions, percentages, and per-1,000 frequencies, Nested groups and two-way tables, Differences versus ratios, and rearranging a single equation, Rates over time, repeated multiplication, and linear versus ratio graph scales, Probability as a long-run share, averages, chance variation, and sample size, How an ordinary consumer market is supposed to work, Incentives, stocks and flows, and feedback loops

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production
Domain [Distributed Systems | novice]: known=none specified (Teach from first principles; assume no prior exposure in this domain.)
Domain [Systems Thinking | novice]: known=none specified (Teach from first principles; assume no prior exposure in this domain.)

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Out of 1,000 People: Fractions, Percentages, and Frequencies"]
    ch00_it02["ch00.it02: Groups Inside Groups: The 'Of Those' Move"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Two Ways to Compare: Subtract or Divide"]
    ch00_it01 --> ch00_it03
    ch00_it04["ch00.it04: Adding Versus Multiplying Over Time"]
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: Luck Alone: Chance, Averages, and Wobbly Small Groups"]
    ch00_it01 --> ch00_it05
    ch00_it06["ch00.it06: How an Ordinary Market Is Supposed to Work"]
    ch00_it07["ch00.it07: Incentives and Feedback Loops"]
    ch00_it04 --> ch00_it07
    ch01_it01["ch01.it01: A '99% Accurate' Test That Is Usually Wrong"]
    ch00_it02 --> ch01_it01
    ch00_it05 --> ch01_it01
    ch01_it02["ch01.it02: Naming a Test's Hits and Misses"]
    ch01_it01 --> ch01_it02
    ch01_it03["ch01.it03: Deriving Predictive Value From the Crowd"]
    ch01_it02 --> ch01_it03
    ch00_it03 --> ch01_it03
    ch01_it04["ch01.it04: Same Test, Different Crowd"]
    ch01_it03 --> ch01_it04
    ch01_it05["ch01.it05: Testing Twice and Moving the Cutoff"]
    ch01_it04 --> ch01_it05
    ch01_it06["ch01.it06: Auditing a Test Advertisement"]
    ch01_it05 --> ch01_it06
    ch02_it01["ch02.it01: 'Cuts Your Risk in Half!' as Head Counts"]
    ch00_it03 --> ch02_it01
    ch02_it02["ch02.it02: Risk, Odds, and Their Ratios"]
    ch02_it01 --> ch02_it02
    ch02_it03["ch02.it03: How Many Must Be Treated for One to Benefit?"]
    ch02_it01 --> ch02_it03
    ch02_it04["ch02.it04: Risk Over Time: Survival Curves and Hazard Ratios"]
    ch02_it01 --> ch02_it04
    ch00_it04 --> ch02_it04
    ch02_it05["ch02.it05: Your Baseline, Not the Trial's"]
    ch02_it03 --> ch02_it05
    ch01_it04 --> ch02_it05
    ch02_it06["ch02.it06: Rewrite the Headline, Unaided"]
    ch02_it04 --> ch02_it06
    ch02_it05 --> ch02_it06
    ch03_it01["ch03.it01: Survival Went Up. Did Anyone Live Longer?"]
    ch02_it04 --> ch03_it01
    ch03_it02["ch03.it02: Why Screening Catches the Slow Ones"]
    ch03_it01 --> ch03_it02
    ch00_it05 --> ch03_it02
    ch03_it03["ch03.it03: Finding Disease That Would Never Hurt"]
    ch03_it02 --> ch03_it03
    ch03_it04["ch03.it04: Count Deaths, Not Survival"]
    ch03_it03 --> ch03_it04
    ch02_it03 --> ch03_it04
    ch03_it05["ch03.it05: The Screening Ledger"]
    ch03_it04 --> ch03_it05
    ch01_it06 --> ch03_it05
    ch04_it01["ch04.it01: Could Luck Have Done This?"]
    ch00_it05 --> ch04_it01
    ch02_it01 --> ch04_it01
    ch04_it02["ch04.it02: Ranges, Not Points"]
    ch04_it01 --> ch04_it02
    ch02_it03 --> ch04_it02
    ch04_it03["ch04.it03: The Coffee Drinkers Who Also Smoke"]
    ch00_it02 --> ch04_it03
    ch00_it07 --> ch04_it03
    ch02_it01 --> ch04_it03
    ch04_it04["ch04.it04: Who Got Counted, and How?"]
    ch04_it03 --> ch04_it04
    ch03_it02 --> ch04_it04
    ch04_it05["ch04.it05: Why Things Improve on Their Own"]
    ch04_it03 --> ch04_it05
    ch00_it05 --> ch04_it05
    ch04_it06["ch04.it06: Study Designs as Comparison Machines"]
    ch04_it04 --> ch04_it06
    ch04_it05 --> ch04_it06
    ch02_it02 --> ch04_it06
    ch04_it07["ch04.it07: Randomization: Making Groups Alike on Purpose"]
    ch04_it06 --> ch04_it07
    ch05_it01["ch05.it01: Better Number, Better Life?"]
    ch04_it07 --> ch05_it01
    ch02_it03 --> ch05_it01
    ch05_it02["ch05.it02: Painting the Bullseye After Throwing"]
    ch04_it02 --> ch05_it02
    ch00_it04 --> ch05_it02
    ch05_it03["ch05.it03: The Studies You Never See"]
    ch05_it02 --> ch05_it03
    ch05_it04["ch05.it04: Weighing a Body of Evidence"]
    ch05_it03 --> ch05_it04
    ch02_it05 --> ch05_it04
    ch05_it05["ch05.it05: Audit an Unseen Study"]
    ch05_it01 --> ch05_it05
    ch05_it04 --> ch05_it05
    ch02_it06 --> ch05_it05
    ch06_it01["ch06.it01: Reading an Outbreak Curve"]
    ch00_it04 --> ch06_it01
    ch06_it02["ch06.it02: New Cases, Existing Cases, and Attack Rates"]
    ch06_it01 --> ch06_it02
    ch01_it01 --> ch06_it02
    ch00_it07 --> ch06_it02
    ch06_it03["ch06.it03: Deadliness Depends on the Denominator"]
    ch06_it02 --> ch06_it03
    ch04_it04 --> ch06_it03
    ch06_it04["ch06.it04: R: How Many Does Each Case Infect?"]
    ch06_it02 --> ch06_it04
    ch00_it04 --> ch06_it04
    ch06_it05["ch06.it05: Speed Versus Reach"]
    ch06_it04 --> ch06_it05
    ch06_it06["ch06.it06: Firebreaks: Herd Immunity and Control Layers"]
    ch06_it04 --> ch06_it06
    ch00_it03 --> ch06_it06
    ch06_it07["ch06.it07: Averages Hide Superspreaders"]
    ch06_it04 --> ch06_it07
    ch00_it05 --> ch06_it07
    ch06_it08["ch06.it08: Judge an Outbreak Dashboard"]
    ch06_it03 --> ch06_it08
    ch06_it05 --> ch06_it08
    ch06_it06 --> ch06_it08
    ch06_it07 --> ch06_it08
    ch07_it01["ch07.it01: One Huge Bill Among a Thousand People"]
    ch00_it05 --> ch07_it01
    ch00_it03 --> ch07_it01
    ch07_it02["ch07.it02: The Free-Visit Case: When Someone Else Pays"]
    ch07_it01 --> ch07_it02
    ch00_it06 --> ch07_it02
    ch00_it07 --> ch07_it02
    ch07_it03["ch07.it03: What Gets Skipped When Patients Pay?"]
    ch07_it02 --> ch07_it03
    ch04_it07 --> ch07_it03
    ch07_it04["ch07.it04: The Premium Death Spiral"]
    ch07_it01 --> ch07_it04
    ch00_it07 --> ch07_it04
    ch07_it05["ch07.it05: When the Seller Also Says What You Need"]
    ch07_it02 --> ch07_it05
    ch00_it06 --> ch07_it05
    ch07_it06["ch07.it06: Which Market Assumptions Survive?"]
    ch07_it03 --> ch07_it06
    ch07_it04 --> ch07_it06
    ch07_it05 --> ch07_it06
    ch06_it06 --> ch07_it06
    ch08_it01["ch08.it01: Paid per Brick, per House, or per Month"]
    ch07_it05 --> ch08_it01
    ch00_it07 --> ch08_it01
    ch08_it02["ch08.it02: Gaming the Target"]
    ch08_it01 --> ch08_it02
    ch05_it01 --> ch08_it02
    ch08_it03["ch08.it03: Who Pays, Who Provides, Who Waits?"]
    ch07_it04 --> ch08_it03
    ch07_it06 --> ch08_it03
    ch08_it04["ch08.it04: What Does the Extra Health Cost?"]
    ch02_it03 --> ch08_it04
    ch05_it04 --> ch08_it04
    ch08_it05["ch08.it05: Audit a Financing Proposal"]
    ch08_it02 --> ch08_it05
    ch08_it03 --> ch08_it05
    ch08_it04 --> ch08_it05
    ch08_it06["ch08.it06: Capstone: Unseen Claims, No Scaffolds"]
    ch01_it06 --> ch08_it06
    ch03_it05 --> ch08_it06
    ch05_it05 --> ch08_it06
    ch06_it08 --> ch08_it06
    ch08_it05 --> ch08_it06
```

## Chapter 0: Pretraining: Counting, Comparing, and Tracing Cause *(Pre-Training)*

Every later judgment comes down to counting the right people, comparing the right groups, and tracing what pushes on what.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Out of 1,000 People: Fractions, Percentages, and Frequencies | `procedural` | proportion as part over whole, percentage, per-1,000 natural frequency | plain-English reading, whole-number arithmetic with a calculator | A percentage makes sense without saying what it is a percentage of; 0.5% means one half | - |
| `ch00.it02` | Groups Inside Groups: The 'Of Those' Move | `procedural` | nested subgroup, two-way table, switching denominators | ch00.it01 | The share of A that are B equals the share of B that are A | - |
| `ch00.it03` | Two Ways to Compare: Subtract or Divide | `procedural` | absolute difference, ratio, percent change, solving one equation for an unknown | ch00.it01 | '50% higher' means 50 percentage points higher | - |
| `ch00.it04` | Adding Versus Multiplying Over Time | `mixed` | rate per unit of time, repeated multiplication, doubling time, linear versus ratio (log) axis | ch00.it03 | Small early numbers mean growth is slow | - |
| `ch00.it05` | Luck Alone: Chance, Averages, and Wobbly Small Groups | `conceptual` | probability as long-run share, average, random variation, sample size | ch00.it01 | Any gap between two groups must have a cause; After a run of heads, tails is due | - |
| `ch00.it06` | How an Ordinary Market Is Supposed to Work | `conceptual` | price as a signal, demand and supply response, informed buyer who can walk away | everyday experience of shopping and visiting a clinic or pharmacy | A higher price always signals higher quality | - |
| `ch00.it07` | Incentives and Feedback Loops | `conceptual` | incentive, stock and flow, reinforcing loop, balancing loop | ch00.it04 | A new rule changes only the behavior it names, and people do not adapt around it | - |

## Chapter 1: The Positive-Test Paradox

A test result means little until you know how common the condition was among the people tested.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | A '99% Accurate' Test That Is Usually Wrong | `mixed` | base rate (prevalence), true positive, false positive | ch00.it02, ch00.it05 | A positive result on a 99% accurate test means a 99% chance of having the disease | `metaphor_illustration`: A metal detector sweeping a beach where lost rings are very rare and bottle caps are everywhere, so most beeps dig up junk even though the detector almost never misses a ring. |
| `ch01.it02` | Naming a Test's Hits and Misses | `conceptual` | false negative, true negative, sensitivity, specificity | ch01.it01 | Sensitivity is the chance that a positive person is sick; A highly sensitive test cannot raise many false alarms | - |
| `ch01.it03` | Deriving Predictive Value From the Crowd | `procedural` | positive predictive value, negative predictive value, reading across results versus down truth | ch01.it02, ch00.it03 | Predictive value is a fixed property of the test kit | - |
| `ch01.it04` | Same Test, Different Crowd | `mixed` | pre-test probability, post-test probability, mass versus targeted testing | ch01.it03 | A test that performs well in a specialist clinic is just as informative when screening healthy people | - |
| `ch01.it05` | Testing Twice and Moving the Cutoff | `conceptual` | confirmatory testing, independent versus shared errors, cutoff trade-off | ch01.it04 | Repeating the same test always multiplies certainty; Moving the cutoff can shrink both kinds of error at once | - |
| `ch01.it06` | Auditing a Test Advertisement | `procedural` | reference standard, spectrum effect, single-accuracy-figure trap | ch01.it05 | One accuracy percentage is enough to judge a test; Performance on very sick versus clearly healthy volunteers carries over to early, borderline cases | - |

## Chapter 2: Half of What? Reading Risk Claims

'Cuts risk in half' cannot be judged until you know half of what, for whom, and over how long.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | 'Cuts Your Risk in Half!' as Head Counts | `mixed` | baseline risk, absolute risk reduction, relative risk reduction | ch00.it03 | A 50% relative risk reduction means I personally have a 50% chance of benefiting | `metaphor_illustration`: Identical half-off tags on a cheap pencil and on an expensive car: the same relative cut with wildly different amounts saved, mirroring low and high baseline risk. |
| `ch02.it02` | Risk, Odds, and Their Ratios | `procedural` | risk ratio, odds, odds ratio | ch02.it01 | An odds ratio of 3 always means three times the risk | - |
| `ch02.it03` | How Many Must Be Treated for One to Benefit? | `procedural` | number needed to treat, number needed to harm, time horizon | ch02.it01 | A drug that works prevents the event in most people who take it; NNT is a fixed property of a drug, whatever the baseline risk or follow-up length | - |
| `ch02.it04` | Risk Over Time: Survival Curves and Hazard Ratios | `conceptual` | person-time rate, survival curve, hazard ratio | ch02.it01, ch00.it04 | A hazard ratio of 0.75 means people live 25% longer; A hazard ratio of 0.75 means 25 fewer events per 100 people | - |
| `ch02.it05` | Your Baseline, Not the Trial's | `mixed` | applying a relative effect to a new baseline, constant-relative-effect assumption | ch02.it03, ch01.it04 | The absolute benefit seen in a trial applies unchanged to everyone | - |
| `ch02.it06` | Rewrite the Headline, Unaided | `procedural` | mismatched framing of benefits and harms, missing-baseline detection | ch02.it04, ch02.it05 | If the number in a headline is accurate, the headline cannot mislead | - |

## Chapter 3: Does Screening Save Lives?

Earlier detection can raise survival statistics without postponing a single death, so screening must be judged by outcomes per person screened.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Survival Went Up. Did Anyone Live Longer? | `conceptual` | survival measured from diagnosis, lead time, lead-time bias | ch02.it04 | Screening always saves lives because it catches disease early; Higher five-year survival among screened patients proves they live longer | - |
| `ch03.it02` | Why Screening Catches the Slow Ones | `conceptual` | detectable window, length-time bias, variation in disease speed | ch03.it01, ch00.it05 | Screen-found and symptom-found cases are otherwise alike | `metaphor_illustration`: A park path photographed once an hour: slow strollers show up in snapshots while sprinters dash through unseen, like slow disease lingering in the detectable window. |
| `ch03.it03` | Finding Disease That Would Never Hurt | `conceptual` | overdiagnosis, overtreatment harm, more diagnoses without fewer deaths | ch03.it02 | Every detected abnormality would eventually have caused harm; Anyone treated after a screen-detected finding was saved by screening | - |
| `ch03.it04` | Count Deaths, Not Survival | `mixed` | disease-specific mortality, all-cause mortality, number needed to screen | ch03.it03, ch02.it03 | Fewer deaths from one disease guarantees longer life overall | - |
| `ch03.it05` | The Screening Ledger | `procedural` | benefit-harm ledger, follow-up cascade, criteria for a worthwhile program | ch03.it04, ch01.it06 | The only cost of screening is the test itself; Because screening statistics can mislead, no screening program works | - |

## Chapter 4: Is the Difference Real and Causal?

Before believing an effect, rule out luck, hidden third factors, natural change, and a lopsided comparison.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Could Luck Have Done This? | `conceptual` | no-effect world, label-shuffling simulation, p-value as surprise | ch00.it05, ch02.it01 | p = 0.05 means a 5% chance the result is a fluke; A non-significant result proves there is no effect | - |
| `ch04.it02` | Ranges, Not Points | `conceptual` | confidence interval, precision and sample size, statistical versus practical importance | ch04.it01, ch02.it03 | Statistically significant means large or important; An interval that includes no effect shows the intervention does nothing | - |
| `ch04.it03` | The Coffee Drinkers Who Also Smoke | `conceptual` | association versus causation, confounder, reverse causation, stratification | ch00.it02, ch00.it07, ch02.it01 | A strong association in a huge study must be causal; 'Adjusted for confounders' means no confounding remains | `comparison`: One mixed crowd where coffee and illness seem to travel together, beside the same people sorted into smoking and non-smoking rooms where the link disappears. |
| `ch04.it04` | Who Got Counted, and How? | `conceptual` | selection and survivorship bias, healthy-user effect, recall and measurement bias, loss to follow-up | ch04.it03, ch03.it02 | A bigger sample fixes bias | `scene`: A remedy shop wall crowded with glowing thank-you notes, while a larger group of unimpressed customers who never wrote stands faded and unnoticed outside the door. |
| `ch04.it05` | Why Things Improve on Their Own | `conceptual` | regression to the mean, natural recovery, expectation (placebo) response, concurrent control group | ch04.it03, ch00.it05 | Feeling better after trying something shows that it worked | - |
| `ch04.it06` | Study Designs as Comparison Machines | `conceptual` | cohort study, case-control study, cross-sectional survey, ecological comparison | ch04.it04, ch04.it05, ch02.it02 | A typical case-control study can tell you what share of exposed people get sick; A pattern across countries must hold for individuals | - |
| `ch04.it07` | Randomization: Making Groups Alike on Purpose | `conceptual` | random allocation, allocation concealment, blinding, intention-to-treat analysis | ch04.it06 | Randomized means participants were randomly sampled from the public; Dropping people who did not follow their assignment gives a truer result | - |

## Chapter 5: Auditing the Evidence

A correct calculation can still answer the wrong question, so check what was measured, how it was analyzed, what stayed unpublished, and whom it applies to.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Better Number, Better Life? | `conceptual` | surrogate endpoint, composite endpoint, patient-important outcome | ch04.it07, ch02.it03 | Improving a biomarker guarantees improved health | - |
| `ch05.it02` | Painting the Bullseye After Throwing | `mixed` | multiple comparisons, planned versus after-the-fact analysis, subgroup mirage | ch04.it02, ch00.it04 | A striking subgroup result is a discovery rather than a lead to be tested | `metaphor_illustration`: A dart thrower painting a target around wherever the darts happened to cluster, then claiming perfect aim. |
| `ch05.it03` | The Studies You Never See | `conceptual` | publication bias, selective outcome reporting, pre-registration, conflict of interest | ch05.it02 | Peer review means a finding is reliable; Industry funding alone proves a result is false | - |
| `ch05.it04` | Weighing a Body of Evidence | `conceptual` | systematic review, meta-analysis, certainty of evidence, external validity | ch05.it03, ch02.it05 | A meta-analysis is trustworthy even when its input studies are biased | - |
| `ch05.it05` | Audit an Unseen Study | `procedural` | question framing (population, intervention, comparator, outcome), structured evidence verdict | ch05.it01, ch05.it04, ch02.it06 | Finding one flaw makes a study worthless | - |

## Chapter 6: Outbreaks: Curves, Denominators, and Chains

An outbreak is a chain that multiplies, so judge it by who was counted, how fast it branches, and how many links are being cut.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Reading an Outbreak Curve | `mixed` | epidemic curve by onset date, incubation period, shared-source versus person-to-person pattern, reporting delay | ch00.it04 | A dip in the most recent days means the outbreak is ending | `comparison`: A picnic where one contaminated dish sickens many guests at once, beside an illness hopping household to household along a street. |
| `ch06.it02` | New Cases, Existing Cases, and Attack Rates | `procedural` | incidence, prevalence as a stock, attack rate, secondary attack rate | ch06.it01, ch01.it01, ch00.it07 | Rising prevalence always means spread is accelerating | - |
| `ch06.it03` | Deadliness Depends on the Denominator | `mixed` | case fatality ratio, infection fatality ratio, under-ascertainment, death lag | ch06.it02, ch04.it04 | The case fatality ratio is your chance of dying if infected | - |
| `ch06.it04` | R: How Many Does Each Case Infect? | `conceptual` | basic reproduction number, effective reproduction number, threshold at one | ch06.it02, ch00.it04 | R0 is a fixed property of the pathogen, the same in every setting; R just below 1 means new cases stop at once | - |
| `ch06.it05` | Speed Versus Reach | `procedural` | generation interval, serial interval, growth speed versus reproduction number | ch06.it04 | A higher R always means a faster-growing outbreak | - |
| `ch06.it06` | Firebreaks: Herd Immunity and Control Layers | `procedural` | susceptible fraction, herd immunity threshold, layered transmission control | ch06.it04, ch00.it03 | Above the herd threshold nobody can catch the disease; A measure that is not 100% effective is useless | `metaphor_illustration`: A forest fire meeting cleared firebreaks: a few nearby trees may still burn, but with too few reachable trees the blaze dies out, as chains do among immune people. |
| `ch06.it07` | Averages Hide Superspreaders | `conceptual` | overdispersion, superspreading event, backward contact tracing | ch06.it04, ch00.it05 | If R is 2, each infected person passes it to about two others | - |
| `ch06.it08` | Judge an Outbreak Dashboard | `procedural` | test positivity, testing-effort artifact, excess mortality | ch06.it03, ch06.it05, ch06.it06, ch06.it07 | More reported cases always means more infections | - |

## Chapter 7: Why Health Care Is Not a Normal Market

When bills are unpredictable, someone else pays, and sellers know more than buyers, ordinary market logic bends.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | One Huge Bill Among a Thousand People | `mixed` | skewed health spending, risk pooling, break-even premium | ch00.it05, ch00.it03 | Insurance is wasted money if you stay healthy | - |
| `ch07.it02` | The Free-Visit Case: When Someone Else Pays | `conceptual` | third-party payment, moral hazard | ch07.it01, ch00.it06, ch00.it07 | Moral hazard means insured people are behaving immorally; All extra use under insurance is waste | `metaphor_illustration`: A pay-per-plate diner stops early, a prepaid-buffet diner piles up extra plates, and a previously hungry diner finally eats, showing where the idea of pure waste breaks down. |
| `ch07.it03` | What Gets Skipped When Patients Pay? | `mixed` | deductibles and copayments, price response of care use, high-value versus low-value care | ch07.it02, ch04.it07 | Charging patients more makes them drop only unnecessary care | - |
| `ch07.it04` | The Premium Death Spiral | `conceptual` | hidden risk information, adverse selection, premium death spiral, mandates, subsidies, and risk adjustment | ch07.it01, ch00.it07 | Adverse selection and moral hazard are the same problem; Letting people join only when they want to keeps premiums fair for everyone | - |
| `ch07.it05` | When the Seller Also Says What You Need | `conceptual` | information asymmetry, agency relationship, supplier-induced demand | ch07.it02, ch00.it06 | Patients can shop for care the way they shop for phones | `comparison`: A shopper comparing labeled phones on a shelf, beside a car owner staring into an unfamiliar engine while a paid mechanic says what must be replaced. |
| `ch07.it06` | Which Market Assumptions Survive? | `conceptual` | externality, urgent, price-insensitive need, provider market power, assumption-by-assumption market test | ch07.it03, ch07.it04, ch07.it05, ch06.it06 | Health care behaves like a normal consumer market once prices are published; Markets have no useful role anywhere in health care | - |

## Chapter 8: Judging Health-System Proposals

Every payment and financing rule rewards some behavior, so a sound judge predicts the adaptation before it happens.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Paid per Brick, per House, or per Month | `conceptual` | fee-for-service, capitation, salary and global budget | ch07.it05, ch00.it07 | Salaried or capitated providers face no incentive problems | `metaphor_illustration`: Three builders paid per brick, per finished house, and per month, producing an overbuilt wall, a corner-cut house, and an unhurried site. |
| `ch08.it02` | Gaming the Target | `conceptual` | bundled payment, pay-for-performance, target gaming (Goodhart's law), risk selection | ch08.it01, ch05.it01 | Paying for measured quality guarantees better care | - |
| `ch08.it03` | Who Pays, Who Provides, Who Waits? | `conceptual` | tax, social-insurance, and private financing, public versus private provision, rationing by price, queue, or rule, single-purchaser bargaining power | ch07.it04, ch07.it06 | Universal coverage requires government-run hospitals; Only market-based systems ration care | - |
| `ch08.it04` | What Does the Extra Health Cost? | `procedural` | incremental cost-effectiveness, quality-adjusted life year, opportunity cost, budget impact | ch02.it03, ch05.it04 | Prevention always saves money | - |
| `ch08.it05` | Audit a Financing Proposal | `procedural` | stakeholder adaptation trace, distributional effect, verdict-changing evidence | ch08.it02, ch08.it03, ch08.it04 | A proposal can be judged by its stated intentions | - |
| `ch08.it06` | Capstone: Unseen Claims, No Scaffolds | `procedural` | matching the analysis to the claim, calibrated verdict with stated assumptions | ch01.it06, ch03.it05, ch05.it05, ch06.it08, ch08.it05 | One checklist fits every health claim; Good skepticism means rejecting claims by default | - |
