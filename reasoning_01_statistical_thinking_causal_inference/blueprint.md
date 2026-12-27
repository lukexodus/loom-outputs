# Course Blueprint: Reasoning 01 - Statistical Thinking & Causal Inference

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen empirical study, A/B test report, or regression headline, judge unaided whether the causal claim holds by diagnosing confounding, selection bias, base-rate neglect, and statistical noise without calculus or software crutches.
- **Assumed Prerequisites:** Whole-number arithmetic: adding, subtracting, multiplying, and dividing, Reading everyday English news headlines and short study summaries, Rearranging a single simple equation to find one unknown
- **Detected Pre-Training Gaps:** Shares written as fractions, decimals, percentages, and rates with a named denominator, Absolute (percentage-point) versus relative differences, Two-way tables and the direction of 'of those who…' proportions, Averages, spread, and weighted averages derived from totals, Squares and square roots, Chance as long-run frequency and combining independent chances, Units of observation, variables, scatterplots, and association

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production
Domain [Systems Thinking | novice]: known=none specified (Teach from first principles; assume no prior exposure in this domain.)

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Out of How Many? Shares and Rates"]
    ch00_it02["ch00.it02: Gaps and Multiples: Two Ways to Report One Change"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Slicing a Two-Way Table: 'Of Those Who…'"]
    ch00_it01 --> ch00_it03
    ch00_it04["ch00.it04: Averages, Spread, and Why Group Sizes Matter"]
    ch00_it01 --> ch00_it04
    ch00_it05["ch00.it05: Squares and Square Roots From Tiles"]
    ch00_it06["ch00.it06: Chance as Long-Run Counting"]
    ch00_it01 --> ch00_it06
    ch00_it07["ch00.it07: Who Is Each Dot? Reading Scatterplots"]
    ch00_it04 --> ch00_it07
    ch01_it01["ch01.it01: 'Reminder Users Study More!' Three Kinds of Claim"]
    ch00_it02 --> ch01_it01
    ch00_it07 --> ch01_it01
    ch01_it02["ch01.it02: 'I Took It and Got Better': The Road Not Taken"]
    ch01_it01 --> ch01_it02
    ch00_it04 --> ch01_it02
    ch01_it03["ch01.it03: '90% Recovered!' Compared to What?"]
    ch01_it02 --> ch01_it03
    ch00_it03 --> ch01_it03
    ch01_it04["ch01.it04: Arrow Sketches: Drawing What Nudges What"]
    ch01_it03 --> ch01_it04
    ch01_it05["ch01.it05: Breakfast and Grades: Rival Stories Behind One Link"]
    ch01_it04 --> ch01_it05
    ch01_it06["ch01.it06: Stress and Sleep: Loops That Unroll Over Time"]
    ch01_it05 --> ch01_it06
    ch02_it01["ch02.it01: Ice Cream, Drownings, and the Summer Sun"]
    ch01_it05 --> ch02_it01
    ch02_it02["ch02.it02: Vitamin Fans and Sicker Patients: Which Way Is the Bias?"]
    ch02_it01 --> ch02_it02
    ch01_it03 --> ch02_it02
    ch02_it03["ch02.it03: Like With Like: Splitting Into Slices"]
    ch02_it01 --> ch02_it03
    ch00_it03 --> ch02_it03
    ch02_it04["ch02.it04: The Kidney Stone Table That Flips"]
    ch02_it03 --> ch02_it04
    ch00_it04 --> ch02_it04
    ch02_it05["ch02.it05: Rebuilding a Fair Overall Rate by Hand"]
    ch02_it04 --> ch02_it05
    ch02_it06["ch02.it06: Split or Pool? The Arrows Decide"]
    ch02_it04 --> ch02_it06
    ch01_it04 --> ch02_it06
    ch03_it01["ch03.it01: The Planes That Came Back"]
    ch01_it05 --> ch03_it01
    ch03_it02["ch03.it02: Two Million Replies, Wrong Winner"]
    ch03_it01 --> ch03_it02
    ch00_it01 --> ch03_it02
    ch03_it03["ch03.it03: Inside the Hospital Door: Colliders"]
    ch03_it01 --> ch03_it03
    ch01_it04 --> ch03_it03
    ch00_it03 --> ch03_it03
    ch03_it04["ch03.it04: The Dieters Who Quit"]
    ch03_it01 --> ch03_it04
    ch03_it05["ch03.it05: Find the Filter: Audit a Dataset Cold"]
    ch03_it02 --> ch03_it05
    ch03_it03 --> ch03_it05
    ch03_it04 --> ch03_it05
    ch04_it01["ch04.it01: The Positive Test That Is Probably Wrong"]
    ch00_it03 --> ch04_it01
    ch04_it02["ch04.it02: Frequency Trees: Deriving Bayes by Counting"]
    ch04_it01 --> ch04_it02
    ch04_it03["ch04.it03: The Prosecutor's Flipped Question"]
    ch04_it02 --> ch04_it03
    ch04_it04["ch04.it04: 'Doubles Your Risk!' Of What?"]
    ch04_it01 --> ch04_it04
    ch00_it02 --> ch04_it04
    ch01_it02 --> ch04_it04
    ch05_it01["ch05.it01: Deal Again: Same Deck, Different Results"]
    ch00_it04 --> ch05_it01
    ch00_it06 --> ch05_it01
    ch05_it02["ch05.it02: Coin Steps: Why Noise Shrinks Like a Square Root"]
    ch05_it01 --> ch05_it02
    ch00_it05 --> ch05_it02
    ch00_it06 --> ch05_it02
    ch05_it03["ch05.it03: Tiny Schools at the Top and the Bottom"]
    ch05_it02 --> ch05_it03
    ch05_it04["ch05.it04: The Worst Stores Improved: Regression to the Mean"]
    ch05_it01 --> ch05_it04
    ch01_it03 --> ch05_it04
    ch05_it05["ch05.it05: Tight but Wrong: Noise Versus Bias"]
    ch05_it02 --> ch05_it05
    ch03_it02 --> ch05_it05
    ch06_it01["ch06.it01: The Shuffle Test: Could Random Labels Do This?"]
    ch05_it01 --> ch06_it01
    ch00_it06 --> ch06_it01
    ch06_it02["ch06.it02: What p < 0.05 Does Not Say"]
    ch06_it01 --> ch06_it02
    ch04_it02 --> ch06_it02
    ch06_it03["ch06.it03: Twenty Subgroups, One 'Discovery'"]
    ch06_it02 --> ch06_it03
    ch00_it06 --> ch06_it03
    ch06_it04["ch06.it04: Peeking and Forking Paths"]
    ch06_it03 --> ch06_it04
    ch06_it05["ch06.it05: How Big, and How Sure?"]
    ch06_it01 --> ch06_it05
    ch05_it02 --> ch06_it05
    ch00_it02 --> ch06_it05
    ch06_it06["ch06.it06: 'No Significant Difference' Is Not 'No Difference'"]
    ch06_it02 --> ch06_it06
    ch06_it05 --> ch06_it06
    ch07_it01["ch07.it01: Let a Coin Choose: Cutting the Arrows"]
    ch01_it04 --> ch07_it01
    ch02_it03 --> ch07_it01
    ch05_it01 --> ch07_it01
    ch07_it02["ch07.it02: Sugar Pills and Hopeful Scorers"]
    ch07_it01 --> ch07_it02
    ch07_it03["ch07.it03: After the Coin Flip: Quitters and Rule-Breakers"]
    ch07_it01 --> ch07_it03
    ch03_it04 --> ch07_it03
    ch07_it04["ch07.it04: When Test Groups Touch: Spillovers"]
    ch07_it01 --> ch07_it04
    ch01_it06 --> ch07_it04
    ch07_it05["ch07.it05: Audit an A/B Test Report"]
    ch07_it03 --> ch07_it05
    ch07_it04 --> ch07_it05
    ch06_it04 --> ch07_it05
    ch06_it05 --> ch07_it05
    ch07_it06["ch07.it06: True in the Trial, True for Us?"]
    ch07_it01 --> ch07_it06
    ch06_it05 --> ch07_it06
    ch08_it01["ch08.it01: Lottery Winners: When the World Flips the Coin"]
    ch07_it01 --> ch08_it01
    ch08_it02["ch08.it02: Just Over the Line: Cutoff Comparisons"]
    ch08_it01 --> ch08_it02
    ch08_it03["ch08.it03: Before, After, and a Twin Town"]
    ch08_it01 --> ch08_it03
    ch08_it04["ch08.it04: Outside Nudges With Only One Door"]
    ch08_it01 --> ch08_it04
    ch07_it03 --> ch08_it04
    ch08_it05["ch08.it05: Stress-Test the 'As-If Random' Story"]
    ch08_it02 --> ch08_it05
    ch08_it03 --> ch08_it05
    ch08_it04 --> ch08_it05
    ch09_it01["ch09.it01: The Line Through the Cloud"]
    ch00_it04 --> ch09_it01
    ch00_it07 --> ch09_it01
    ch01_it01 --> ch09_it01
    ch09_it02["ch09.it02: 'Controlling for Age': What It Really Does"]
    ch09_it01 --> ch09_it02
    ch02_it05 --> ch09_it02
    ch09_it03["ch09.it03: Where the Line Breaks"]
    ch09_it01 --> ch09_it03
    ch09_it04["ch09.it04: Bad Controls and Backward Arrows"]
    ch09_it02 --> ch09_it04
    ch02_it06 --> ch09_it04
    ch03_it03 --> ch09_it04
    ch09_it05["ch09.it05: Build Your Own Verdict Checklist"]
    ch09_it03 --> ch09_it05
    ch09_it04 --> ch09_it05
    ch04_it04 --> ch09_it05
    ch06_it06 --> ch09_it05
    ch07_it05 --> ch09_it05
    ch08_it05 --> ch09_it05
    ch09_it06["ch09.it06: Cold Cases: Judge Studies You Have Never Seen"]
    ch09_it05 --> ch09_it06
```

## Chapter 0: Counting Carefully: The Arithmetic Under Every Study *(Pre-Training)*

Before judging any study, learn to ask 'out of how many?', 'compared with what?', and 'what could luck do?' using only hand arithmetic.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Out of How Many? Shares and Rates | `procedural` | Denominator (the group a count comes out of), Share as fraction, decimal, or percentage, Rate per 1,000 or 100,000 | Whole-number arithmetic: adding, subtracting, multiplying, and dividing, Reading everyday English news headlines and short study summaries | The group with more cases must have the higher risk, even when the groups differ in size. | - |
| `ch00.it02` | Gaps and Multiples: Two Ways to Report One Change | `procedural` | Percentage-point (absolute) difference, Relative change (one rate compared with another) | ch00.it01, Rearranging a single simple equation to find one unknown | A 50% increase means many more people are affected.; Percent and percentage points mean the same thing. | - |
| `ch00.it03` | Slicing a Two-Way Table: 'Of Those Who…' | `procedural` | Two-way table, Row versus column proportion, Direction of an 'of those who…' question | ch00.it01 | 'Most Y are X' means the same as 'most X are Y'. | - |
| `ch00.it04` | Averages, Spread, and Why Group Sizes Matter | `mixed` | Average (mean), Spread around the average, Weighted average derived from totals | ch00.it01, Rearranging a single simple equation to find one unknown | The overall rate is always the midpoint of the group rates.; The average describes what happens to each typical individual. | - |
| `ch00.it05` | Squares and Square Roots From Tiles | `procedural` | Squaring (tiles in a square), Square root (side length from tile count) | Whole-number arithmetic: adding, subtracting, multiplying, and dividing | Quadrupling a number quadruples its square root. | - |
| `ch00.it06` | Chance as Long-Run Counting | `conceptual` | Chance as long-run frequency, Chance that something does not happen, Multiplying independent chances | ch00.it01 | After several heads in a row, tails is due. | - |
| `ch00.it07` | Who Is Each Dot? Reading Scatterplots | `mixed` | Unit of observation, Variable, Association (correlation) | ch00.it04 | A trend across a group applies to every individual in it.; A trend across cities or countries must hold for individual people. | - |

## Chapter 1: What a Causal Claim Promises

A causal claim promises what would differ if someone acted, so judging it starts with the missing comparison and the rival stories.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | 'Reminder Users Study More!' Three Kinds of Claim | `conceptual` | Descriptive claim, Predictive claim, Causal claim | ch00.it02, ch00.it07 | If two things move together, changing one will change the other (correlation implies causation). | - |
| `ch01.it02` | 'I Took It and Got Better': The Road Not Taken | `conceptual` | Counterfactual (what would have happened otherwise), Individual effect is never directly seen, Average causal effect | ch01.it01, ch00.it04 | Getting better after taking something shows that it worked. | `metaphor_illustration`: One person at a forked path: the walked branch solid and detailed, the unwalked branch faint, with the causal effect as the unseeable gap between the two endpoints |
| `ch01.it03` | '90% Recovered!' Compared to What? | `conceptual` | Comparison (control) group, Stand-in test: would the groups have matched anyway?, Observing versus intervening | ch01.it02, ch00.it03 | A high success rate on its own shows a treatment works.; Any untreated group makes a fair comparison. | - |
| `ch01.it04` | Arrow Sketches: Drawing What Nudges What | `procedural` | Causal arrow (wiggling this would shift that), Causal diagram (DAG), A missing arrow is itself an assumption | ch01.it03 | An arrow just means two things are correlated. | - |
| `ch01.it05` | Breakfast and Grades: Rival Stories Behind One Link | `mixed` | Reverse causation, Common cause, Coincidence and filtered data as rivals | ch01.it04 | Once one plausible causal story fits, the others can be dropped.; A correlation tells us nothing at all about causes. | - |
| `ch01.it06` | Stress and Sleep: Loops That Unroll Over Time | `conceptual` | Feedback loop, Time-unrolled diagram, Coming first is needed but not enough | ch01.it05 | Whatever happens first must be the cause. | - |

## Chapter 2: Confounding: The Third Thing Behind the Pattern

When something drives both the treatment and the outcome, a raw comparison can invent, inflate, hide, or reverse an effect.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Ice Cream, Drownings, and the Summer Sun | `conceptual` | Confounder, Fork (one cause, two effects), Spurious association | ch01.it05 | Any extra variable is a confounder, even one linked only to the outcome. | `scene`: One hot beach where the blazing sun visibly fills both the ice-cream queue and the water, so the learner finds the shared driver before seeing any arrows |
| `ch02.it02` | Vitamin Fans and Sicker Patients: Which Way Is the Bias? | `mixed` | Healthy-user bias, Confounding by indication (sicker people get treated), Direction of bias: inflate, mask, or flip | ch02.it01, ch01.it03 | Confounding only ever makes effects look bigger than they are. | - |
| `ch02.it03` | Like With Like: Splitting Into Slices | `procedural` | Stratum (a slice with the confounder held fixed), Within-slice comparison, Leftover and unmeasured confounding | ch02.it01, ch00.it03 | Splitting on one variable removes all confounding. | - |
| `ch02.it04` | The Kidney Stone Table That Flips | `conceptual` | Simpson's paradox (reversal on pooling), Unequal case mix, Pooled versus sliced comparison | ch02.it03, ch00.it04 | A reversal between slices and totals must be an arithmetic mistake. | `metaphor_illustration`: Two schematic balance beams on a success-rate axis, weights sized by patient count: each of Treatment A's weights sits right of B's matching weight, yet A's balance point sits left of B's |
| `ch02.it05` | Rebuilding a Fair Overall Rate by Hand | `procedural` | Common (standard) case mix, Adjusted rate derived as a weighted average | ch02.it04 | Re-weighting can also fix confounders that were never recorded. | - |
| `ch02.it06` | Split or Pool? The Arrows Decide | `conceptual` | Chain and mediator, Over-adjustment (blocking the effect you want), Choosing what to hold fixed from the diagram | ch02.it04, ch01.it04 | Controlling for more variables always gets closer to the truth.; In a Simpson reversal the sliced answer is always the right one. | - |

## Chapter 3: Selection Bias: Who Made It Into the Data

Every dataset passed through filters, and a filter tied to what you are studying can manufacture or erase the pattern you see.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | The Planes That Came Back | `conceptual` | Selection filter, Survivorship bias, Missing but crucial cases | ch01.it05 | The cases we can observe fairly represent all the cases that existed. | `annotated_object`: A schematic returning bomber with damage clustered on wings and fuselage and clean engine areas, annotated to ask where the planes that never returned were hit |
| `ch03.it02` | Two Million Replies, Wrong Winner | `conceptual` | Target population versus the list actually sampled, Self-selection, Nonresponse bias | ch03.it01, ch00.it01 | A large enough sample cancels out bias. | - |
| `ch03.it03` | Inside the Hospital Door: Colliders | `conceptual` | Collider (two causes, one effect), Selecting on a shared effect, Berkson's paradox (a link made by the filter) | ch03.it01, ch01.it04, ch00.it03 | A correlation inside a selected group reflects a link in the wider world.; Selecting or adjusting on a variable can only remove bias. | `comparison`: A whole street where two traits are mixed independently, beside the room behind a door that admits anyone with either trait, where having one now goes with lacking the other |
| `ch03.it04` | The Dieters Who Quit | `mixed` | Attrition (dropout), Differential dropout between groups, Completers-only analysis | ch03.it01 | Analyzing only those who finished gives the cleanest estimate of a program's effect. | - |
| `ch03.it05` | Find the Filter: Audit a Dataset Cold | `procedural` | Path from the real world to the spreadsheet, Marking selection in a causal diagram, Predicted direction of selection bias | ch03.it02, ch03.it03, ch03.it04 | Selection bias only matters in surveys. | - |

## Chapter 4: Base Rates: Out of Which Group?

How much a test result, a match, or a risk headline should worry you depends on how common the thing was to begin with.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | The Positive Test That Is Probably Wrong | `conceptual` | Base rate, Detection rate of real cases (sensitivity), False-alarm rate | ch00.it03 | A 90% accurate test means a positive result is 90% likely to be right. | `metaphor_illustration`: A vast haystack holding a few needles and many scraps of foil, so that most beeps from a sensitive metal detector come from foil |
| `ch04.it02` | Frequency Trees: Deriving Bayes by Counting | `procedural` | Natural-frequency tree, Share of positives that are real, Bayes' rule derived from counts | ch04.it01, Rearranging a single simple equation to find one unknown | A very accurate test makes the base rate irrelevant. | - |
| `ch04.it03` | The Prosecutor's Flipped Question | `conceptual` | Flipped conditional, Prosecutor's fallacy | ch04.it02 | A one-in-a-million match means a one-in-a-million chance of innocence. | - |
| `ch04.it04` | 'Doubles Your Risk!' Of What? | `mixed` | Baseline risk, Absolute risk change, Number needed to treat, derived | ch04.it01, ch00.it02, ch01.it02 | A large relative risk means a large danger or benefit for an individual. | - |

## Chapter 5: Noise: What Luck Alone Can Do

Chance creates gaps and extremes on its own, and more data shrinks that luck but cannot straighten a tilted design.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Deal Again: Same Deck, Different Results | `conceptual` | Sampling variability, True value versus one sample's estimate, Noise | ch00.it04, ch00.it06 | A sample result is the true value for the population.; A random sample should match the population almost exactly. | - |
| `ch05.it02` | Coin Steps: Why Noise Shrinks Like a Square Root | `mixed` | Coin-step (random) walk, Typical wiggle grows like √n, Rough luck margin of about 1/√n for a percentage | ch05.it01, ch00.it05, ch00.it06 | Doubling the sample halves the noise. | - |
| `ch05.it03` | Tiny Schools at the Top and the Bottom | `conceptual` | Small-sample volatility, Extremes cluster in small groups, Funnel-shaped scatter | ch05.it02 | An extreme rate reveals something special about that group. | - |
| `ch05.it04` | The Worst Stores Improved: Regression to the Mean | `conceptual` | A score as skill plus luck, Regression to the mean, Selecting on extremes | ch05.it01, ch01.it03 | Improvement after helping the worst performers shows the help worked. | - |
| `ch05.it05` | Tight but Wrong: Noise Versus Bias | `conceptual` | Random error, Systematic error (bias), Precision versus accuracy | ch05.it02, ch03.it02 | Larger samples eliminate bias.; A narrow margin of error means the estimate is correct. | `comparison`: Archery targets side by side: arrows scattered around the bullseye, arrows tightly grouped off-center, and many more arrows making the off-center group denser but no closer |

## Chapter 6: p-Values Without Superstition

A p-value measures how surprising data would be if nothing were going on; alone it cannot say a claim is true or important.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | The Shuffle Test: Could Random Labels Do This? | `procedural` | The 'nothing is going on' story (null), Shuffle test, p-value as the share of shuffles at least as extreme | ch05.it01, ch00.it06 | The p-value is the probability that the result was due to chance.; p = 0.03 means a 3% chance the treatment does nothing. | - |
| `ch06.it02` | What p < 0.05 Does Not Say | `conceptual` | Significance threshold, False positive, False share of significant findings depends on plausibility | ch06.it01, ch04.it02 | p < 0.05 means the claim is true, or 95% likely to be true. | `comparison`: The same detector swept over a gold-rich field and a nearly barren one: identical false-beep habits, very different shares of beeps that are real gold |
| `ch06.it03` | Twenty Subgroups, One 'Discovery' | `mixed` | Multiple comparisons, Chance of at least one false alarm, derived, Fixing the test before looking (pre-registration) | ch06.it02, ch00.it06 | A significant subgroup found afterward is as trustworthy as a planned main result. | `metaphor_illustration`: A marksman painting a bullseye around the tightest cluster of holes after firing wildly at a barn wall |
| `ch06.it04` | Peeking and Forking Paths | `conceptual` | Optional stopping (peeking until significant), Forking analysis paths chosen after seeing data | ch06.it03 | Checking a running test and stopping once it turns significant is harmless. | - |
| `ch06.it05` | How Big, and How Sure? | `mixed` | Effect size, Compatible range (estimate plus or minus luck margin), Practical importance | ch06.it01, ch05.it02, ch00.it02 | Statistically significant means large or important. | - |
| `ch06.it06` | 'No Significant Difference' Is Not 'No Difference' | `conceptual` | Power (chance of catching a real effect), Underpowered study, Winner's curse (inflated small-study hits) | ch06.it02, ch06.it05 | A non-significant result proves there is no effect. | - |

## Chapter 7: Randomized Trials and A/B Tests: Why They Work, Where They Break

Random assignment cuts the arrows into treatment, but events after the coin flip and beyond the sample can still sink a claim.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Let a Coin Choose: Cutting the Arrows | `conceptual` | Random assignment, Hidden traits balance on average, Cutting arrows into treatment | ch01.it04, ch02.it03, ch05.it01 | Random assignment guarantees identical groups.; Random sampling and random assignment are the same thing. | `comparison`: People choosing their own queue, with hidden traits shown as colored badges piling up on one side, beside a coin dealing the same people so the badges spread across both |
| `ch07.it02` | Sugar Pills and Hopeful Scorers | `conceptual` | Placebo effect, Blinding, Biased outcome measurement | ch07.it01 | Randomizing alone removes every source of bias. | - |
| `ch07.it03` | After the Coin Flip: Quitters and Rule-Breakers | `mixed` | Non-compliance, Analyze as assigned (intention-to-treat), Post-assignment filtering breaks randomization | ch07.it01, ch03.it04 | Excluding people who did not follow instructions gives the purest test. | - |
| `ch07.it04` | When Test Groups Touch: Spillovers | `conceptual` | Spillover (one unit's treatment affects another), Contamination through a shared resource, Randomizing whole clusters | ch07.it01, ch01.it06 | Random assignment guarantees one group cannot affect the other. | - |
| `ch07.it05` | Audit an A/B Test Report | `procedural` | Sample ratio mismatch (group counts off the planned split), Novelty effect, Guardrail metrics | ch07.it03, ch07.it04, ch06.it04, ch06.it05 | If it is labeled an A/B test, the groups must have been properly randomized. | - |
| `ch07.it06` | True in the Trial, True for Us? | `conceptual` | External validity (who, where, what dose), Surrogate outcome, Ethical and practical limits of experiments | ch07.it01, ch06.it05 | A randomized trial result applies to everyone everywhere.; Improving a proxy measure means improving what it stands for. | - |

## Chapter 8: Natural Experiments: Borrowing the World's Coin Flips

A lottery, cutoff, or rollout can stand in for randomization only if its 'as-if random' story survives attack.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Lottery Winners: When the World Flips the Coin | `conceptual` | Natural experiment, 'As-if random' assignment, Balance check on earlier traits | ch07.it01 | Any policy change or real-world event counts as a natural experiment. | - |
| `ch08.it02` | Just Over the Line: Cutoff Comparisons | `conceptual` | Cutoff comparison (regression discontinuity), Gaming the cutoff, Effect is local to people near the line | ch08.it01 | Comparing everyone above the cutoff with everyone below is just as fair.; The effect at the cutoff applies to everyone. | `metaphor_illustration`: Two children a finger's width apart at a ride's height bar, one let on and one turned away, while much taller and shorter children stand far off |
| `ch08.it03` | Before, After, and a Twin Town | `procedural` | Difference-in-differences (subtracting the shared change), Parallel-trends assumption | ch08.it01 | Whatever changed after a policy began is the policy's effect. | - |
| `ch08.it04` | Outside Nudges With Only One Door | `conceptual` | Instrument (an outside nudge into treatment), One-door condition: reaches the outcome only through treatment, Effect applies to those the nudge moved | ch08.it01, ch07.it03 | Anything that shifts who gets treated works as a natural coin flip. | - |
| `ch08.it05` | Stress-Test the 'As-If Random' Story | `procedural` | A second change arriving at the same time, Placebo test (look where no effect should appear), Scope of the claim | ch08.it02, ch08.it03, ch08.it04 | A natural experiment is automatically as strong as a randomized trial. | - |

## Chapter 9: Regression Headlines and the Unaided Verdict

Learn what a fitted line and its 'controls' can and cannot show, then combine every diagnostic into a verdict produced without help.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch09.it01` | The Line Through the Cloud | `mixed` | Fitted line as a smoothed average of Y at each X, Slope derived as rise over run, Meaning of 'associated with' | ch00.it04, ch00.it07, ch01.it01 | The slope says what will happen to a person if you change their X. | - |
| `ch09.it02` | 'Controlling for Age': What It Really Does | `conceptual` | Adjusted slope (compare within slices, then combine), Omitted variable, Leftover confounding from crude measures | ch09.it01, ch02.it05 | 'Controlled for' means confounding has been eliminated. | `annotated_object`: A sorting tray with one compartment per age band, coffee drinkers and non-drinkers compared inside each, while differences in sleep and income stay jumbled within |
| `ch09.it03` | Where the Line Breaks | `conceptual` | Extrapolating beyond the data, Curved relationships forced straight, Pull of an outlier | ch09.it01 | A relationship seen within the data keeps going outside it. | - |
| `ch09.it04` | Bad Controls and Backward Arrows | `mixed` | Mediator as a bad control, Collider as a bad control, Reverse causation hiding in a regression | ch09.it02, ch02.it06, ch03.it03 | A regression with more controls is more causal. | - |
| `ch09.it05` | Build Your Own Verdict Checklist | `procedural` | Ordered triage of failure modes, Three-way verdict: holds, fails, or cannot tell, Evidence that would change the verdict | ch09.it03, ch09.it04, ch04.it04, ch06.it06, ch07.it05, ch08.it05 | Every study can be settled as simply true or false. | - |
| `ch09.it06` | Cold Cases: Judge Studies You Have Never Seen | `procedural` | Several flaws stacked in one study, Calibrated confidence, Best case for the claim before attacking it | ch09.it05 | Finding one flaw proves the causal claim is false.; A tidy study with p < 0.05 settles the question. | - |
