# Course Blueprint: Reasoning 02 - Risk, Uncertainty & Decision Analysis

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen high-stakes forecast, strategic bet, or policy risk memo, evaluate the decision unaided using expected value, Bayesian updating, ergodicity, and fat-tail failure modes.
- **Assumed Prerequisites:** arithmetic with whole, decimal and negative numbers using a calculator, rearranging a single equation, basic computer use: files and a text editor, reading plain-English prose
- **Detected Pre-Training Gaps:** proportions, percentages and natural frequencies, multipliers, compounding, powers and roots, mean, weighted mean and median, writing minimal Python from a blank file: variables, loops, branches, random draws, lists and functions, building and reading histograms

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Out of How Many? Proportions and Percentages"]
    ch00_it02["ch00.it02: Multipliers, Compounding and Roots"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Mean, Weighted Mean and Median"]
    ch00_it01 --> ch00_it03
    ch00_it04["ch00.it04: First Programs: Variables and Loops"]
    ch00_it02 --> ch00_it04
    ch00_it05["ch00.it05: Making Chance Happen in Code"]
    ch00_it04 --> ch00_it05
    ch00_it06["ch00.it06: Thousands of Runs: Lists, Functions and Histograms"]
    ch00_it03 --> ch00_it06
    ch00_it05 --> ch00_it06
    ch01_it01["ch01.it01: Choices, Chances and Consequences"]
    ch01_it02["ch01.it02: Drawing a Decision Tree"]
    ch01_it01 --> ch01_it02
    ch01_it03["ch01.it03: Good Decision, Bad Outcome"]
    ch01_it02 --> ch01_it03
    ch01_it04["ch01.it04: Known Chances, Contested Chances and Missing Branches"]
    ch01_it02 --> ch01_it04
    ch02_it01["ch02.it01: Probability as a Share of Futures"]
    ch00_it01 --> ch02_it01
    ch01_it02 --> ch02_it01
    ch02_it02["ch02.it02: Multiplying Along Paths, Adding Across Them"]
    ch02_it01 --> ch02_it02
    ch00_it05 --> ch02_it02
    ch02_it03["ch02.it03: Expected Value from Repeated Plays"]
    ch00_it03 --> ch02_it03
    ch02_it01 --> ch02_it03
    ch02_it04["ch02.it04: Rolling Back the Tree"]
    ch02_it02 --> ch02_it04
    ch02_it03 --> ch02_it04
    ch02_it05["ch02.it05: Flip Points: How Wrong Can a Number Be?"]
    ch02_it04 --> ch02_it05
    ch02_it06["ch02.it06: The Ruin Bet: Great Average, Shrinking Players"]
    ch02_it03 --> ch02_it06
    ch00_it06 --> ch02_it06
    ch03_it01["ch03.it01: Your First Calibration Test"]
    ch02_it01 --> ch03_it01
    ch00_it06 --> ch03_it01
    ch03_it02["ch03.it02: Calibration Tables"]
    ch03_it01 --> ch03_it02
    ch03_it03["ch03.it03: Reference Classes and Base Rates"]
    ch03_it01 --> ch03_it03
    ch00_it01 --> ch03_it03
    ch03_it04["ch03.it04: Scoring Forecasts with the Brier Score"]
    ch03_it02 --> ch03_it04
    ch03_it03 --> ch03_it04
    ch02_it03 --> ch03_it04
    ch03_it05["ch03.it05: Breaking Down and Combining Forecasts"]
    ch02_it02 --> ch03_it05
    ch03_it03 --> ch03_it05
    ch03_it04 --> ch03_it05
    ch04_it01["ch04.it01: Among the Alarms, How Many Are Real?"]
    ch02_it02 --> ch04_it01
    ch03_it03 --> ch04_it01
    ch04_it02["ch04.it02: Deriving Bayes' Rule"]
    ch04_it01 --> ch04_it02
    ch04_it03["ch04.it03: Odds and Likelihood Ratios"]
    ch04_it02 --> ch04_it03
    ch04_it04["ch04.it04: Chains of Evidence and Echoes"]
    ch04_it03 --> ch04_it04
    ch02_it02 --> ch04_it04
    ch04_it05["ch04.it05: Learning a Failure Rate from a Short Record"]
    ch04_it02 --> ch04_it05
    ch00_it06 --> ch04_it05
    ch05_it01["ch05.it01: Crowd Average Versus Lifetime Average"]
    ch02_it06 --> ch05_it01
    ch05_it02["ch05.it02: Growth Along One Path"]
    ch05_it01 --> ch05_it02
    ch00_it02 --> ch05_it02
    ch05_it03["ch05.it03: Ruin and Repeated Exposure"]
    ch05_it01 --> ch05_it03
    ch02_it02 --> ch05_it03
    ch05_it04["ch05.it04: How Much to Stake"]
    ch05_it02 --> ch05_it04
    ch00_it06 --> ch05_it04
    ch05_it05["ch05.it05: Sharing Risk and Hidden Common Causes"]
    ch05_it03 --> ch05_it05
    ch05_it04 --> ch05_it05
    ch06_it01["ch06.it01: Why Many Small Pushes Make a Bell"]
    ch00_it06 --> ch06_it01
    ch02_it02 --> ch06_it01
    ch06_it02["ch06.it02: Spread and Sigma Claims"]
    ch06_it01 --> ch06_it02
    ch00_it03 --> ch06_it02
    ch06_it03["ch06.it03: Fat Tails and Power Laws"]
    ch06_it02 --> ch06_it03
    ch00_it02 --> ch06_it03
    ch06_it04["ch06.it04: When the Average Will Not Settle"]
    ch06_it03 --> ch06_it04
    ch00_it06 --> ch06_it04
    ch06_it05["ch06.it05: What Fattens a Tail"]
    ch06_it03 --> ch06_it05
    ch05_it05 --> ch06_it05
    ch06_it06["ch06.it06: Reading Tail Summaries"]
    ch06_it03 --> ch06_it06
    ch05_it03 --> ch06_it06
    ch02_it03 --> ch06_it06
    ch07_it01["ch07.it01: Risk Attitude and Certainty Equivalents"]
    ch02_it04 --> ch07_it01
    ch05_it02 --> ch07_it01
    ch07_it02["ch07.it02: Utility and Expected Utility"]
    ch07_it01 --> ch07_it02
    ch00_it02 --> ch07_it02
    ch05_it04 --> ch07_it02
    ch07_it03["ch07.it03: What Is Information Worth?"]
    ch02_it04 --> ch07_it03
    ch04_it02 --> ch07_it03
    ch07_it04["ch07.it04: Choosing Without Trustworthy Odds"]
    ch01_it04 --> ch07_it04
    ch02_it04 --> ch07_it04
    ch07_it05["ch07.it05: Irreversibility, Precaution and Staged Bets"]
    ch05_it03 --> ch07_it05
    ch06_it05 --> ch07_it05
    ch07_it04 --> ch07_it05
    ch08_it01["ch08.it01: Reconstructing the Real Decision"]
    ch01_it04 --> ch08_it01
    ch02_it04 --> ch08_it01
    ch05_it01 --> ch08_it01
    ch08_it02["ch08.it02: Auditing Probabilities and Evidence"]
    ch08_it01 --> ch08_it02
    ch03_it05 --> ch08_it02
    ch04_it04 --> ch08_it02
    ch04_it05 --> ch08_it02
    ch08_it03["ch08.it03: Stress-Testing for Ruin and Tails"]
    ch08_it01 --> ch08_it03
    ch02_it05 --> ch08_it03
    ch05_it05 --> ch08_it03
    ch06_it04 --> ch08_it03
    ch06_it06 --> ch08_it03
    ch08_it04["ch08.it04: Writing a Defensible Verdict"]
    ch08_it02 --> ch08_it04
    ch08_it03 --> ch08_it04
    ch07_it02 --> ch08_it04
    ch07_it03 --> ch08_it04
    ch07_it05 --> ch08_it04
    ch08_it05["ch08.it05: Capstone: Unseen Memos, No Scaffolding"]
    ch08_it04 --> ch08_it05
    ch07_it04 --> ch08_it05
```

## Chapter 0: Numbers and Code You Will Reason With *(Pre-Training)*

Every later judgment rests on counting cases, multiplying changes and letting a program repeat chance thousands of times.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Out of How Many? Proportions and Percentages | `mixed` | proportion as part out of whole, fraction, decimal and percent conversion, natural frequency | arithmetic with whole, decimal and negative numbers using a calculator | A percentage is meaningful without knowing what it is a percentage of | - |
| `ch00.it02` | Multipliers, Compounding and Roots | `mixed` | percentage change as a multiplier, compounding by repeated multiplication, powers and roots | ch00.it01 | A 50% loss is cancelled by a 50% gain | - |
| `ch00.it03` | Mean, Weighted Mean and Median | `mixed` | mean, weighted mean, median | ch00.it01 | The average describes the typical case | - |
| `ch00.it04` | First Programs: Variables and Loops | `procedural` | variable assignment, for loop, printed output | basic computer use: files and a text editor, ch00.it02 | The = sign states an equality instead of overwriting a stored value | - |
| `ch00.it05` | Making Chance Happen in Code | `procedural` | random draw, if/else branch, tally counter | ch00.it04 | A short run of flips must already match the long-run proportion | - |
| `ch00.it06` | Thousands of Runs: Lists, Functions and Histograms | `mixed` | list of results, function, histogram of a distribution | ch00.it03, ch00.it05 | One simulated run shows what will happen | - |

## Chapter 1: Decisions as Trees

Every high-stakes memo hides a tree of choices, chance events and consequences that can be drawn before any formula is used.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | Choices, Chances and Consequences | `conceptual` | choice we control, chance event we do not control, consequence | reading plain-English prose | Whatever happens next is a result of the choice alone | `comparison`: Four side-by-side end scenes of one storm-evacuation call: evacuated and the storm hits, evacuated and it misses, stayed and it hits, stayed and it misses. |
| `ch01.it02` | Drawing a Decision Tree | `procedural` | decision and chance nodes, path to a leaf, branches that cover every case exactly once | ch01.it01 | The unlikely 'everything else' branch can be left off | - |
| `ch01.it03` | Good Decision, Bad Outcome | `conceptual` | decision quality, outcome quality, information available at the time | ch01.it02 | A bad outcome proves the decision was bad | - |
| `ch01.it04` | Known Chances, Contested Chances and Missing Branches | `conceptual` | risk with well-founded chances, deep uncertainty, model error | ch01.it02 | A number printed in a memo means the chances are known | - |

## Chapter 2: Counting Futures: Probability, Expected Value and the First Ruin Bet

Probabilities are shares of imagined futures and expected value is their average, which is not always what one player gets.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Probability as a Share of Futures | `conceptual` | long-run proportion, degree of belief, complement rule | ch00.it01, ch01.it02 | A 70% forecast was simply wrong if the event did not happen | - |
| `ch02.it02` | Multiplying Along Paths, Adding Across Them | `mixed` | multiply along a path, add across paths, independence versus dependence | ch02.it01, ch00.it05 | The chance of two events both happening is always the product of their separate chances | - |
| `ch02.it03` | Expected Value from Repeated Plays | `mixed` | net payoff, expected value, break-even probability | ch00.it03, ch02.it01, rearranging a single equation | Expected value is the result to expect on a single play | - |
| `ch02.it04` | Rolling Back the Tree | `procedural` | fold-back procedure, expected value of each choice, dominated option | ch02.it02, ch02.it03 | The option with the largest possible payoff has the highest expected value | - |
| `ch02.it05` | Flip Points: How Wrong Can a Number Be? | `procedural` | flip point, one-input-at-a-time sensitivity | ch02.it04, rearranging a single equation | A precise-looking expected value means the recommendation is robust | - |
| `ch02.it06` | The Ruin Bet: Great Average, Shrinking Players | `mixed` | all-in repeated bet, ruin, mean player versus median player | ch02.it03, ch00.it06 | A positive expected value makes a bet safe to repeat | `scene`: A gaming hall after many rounds of the same bet: a rare player sits behind towering chip stacks while most hold only a few chips. |

## Chapter 3: Calibration: Testing Your Own Confidence

Stated confidence is a testable claim, and scoring many forecasts shows how far it sits from the truth.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Your First Calibration Test | `mixed` | resolvable forecast, confidence level, hit rate | ch02.it01, ch00.it06 | Higher confidence means higher accuracy; Feeling certain is evidence of being right | `comparison`: Two forecasters side by side: one turns a certainty dial to maximum above a record wall full of misses, the other sets a modest dial above a record that matches it. |
| `ch03.it02` | Calibration Tables | `procedural` | confidence bins, calibration gap, small-sample noise | ch03.it01 | A couple of surprises prove a forecaster is miscalibrated | - |
| `ch03.it03` | Reference Classes and Base Rates | `conceptual` | reference class, base rate, outside view before case-specific adjustment | ch03.it01, ch00.it01 | This case is unique, so past frequencies do not apply; The first reference class found is the right one | - |
| `ch03.it04` | Scoring Forecasts with the Brier Score | `mixed` | Brier score, proper scoring rule, skill beyond the base rate | ch03.it02, ch03.it03, ch02.it03 | Always quoting the base rate is skilled forecasting because it is calibrated | - |
| `ch03.it05` | Breaking Down and Combining Forecasts | `mixed` | decomposition into linked steps, chain of required conditions, averaging independent forecasts | ch02.it02, ch03.it03, ch03.it04 | A plan made of individually likely steps is itself likely | - |

## Chapter 4: Bayesian Updating from Counts

New evidence should move a forecast only as far as that evidence is more common in one possible world than in another.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Among the Alarms, How Many Are Real? | `mixed` | conditional probability, detection rate and false-alarm rate, reversing the condition | ch02.it02, ch03.it03 | The chance of an alarm given a problem equals the chance of a problem given an alarm | `metaphor_illustration`: A sieve working through a heap that hides a few gold flakes among many look-alike pebbles: it keeps the gold, yet what it holds is mostly pebbles. |
| `ch04.it02` | Deriving Bayes' Rule | `mixed` | prior, likelihood, posterior | ch04.it01, rearranging a single equation | Striking evidence makes the prior irrelevant | - |
| `ch04.it03` | Odds and Likelihood Ratios | `procedural` | odds, likelihood ratio, odds-form update | ch04.it02 | Evidence that fits a hypothesis must support it | - |
| `ch04.it04` | Chains of Evidence and Echoes | `conceptual` | sequential updating, independent evidence, double counting | ch04.it03, ch02.it02 | Five reports saying the same thing are five separate pieces of evidence | - |
| `ch04.it05` | Learning a Failure Rate from a Short Record | `mixed` | grid of candidate rates, posterior spread, zero observed failures | ch04.it02, ch00.it06 | No failures so far means the failure rate is essentially zero | - |

## Chapter 5: Ergodicity: One Life Is Not the Average

The average across many people can point the opposite way from what happens to one person over time.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Crowd Average Versus Lifetime Average | `conceptual` | ensemble average, time average, ergodic versus non-ergodic | ch02.it06 | Average outcomes across a population equal what one individual will get over time | `comparison`: Left, a row of copies of one person each flipping a coin at the same moment; right, that person alone flipping round after round along a path as the coin pile changes. |
| `ch05.it02` | Growth Along One Path | `mixed` | per-round growth factor, volatility drag, irrelevance of win-loss order | ch05.it01, ch00.it02 | A positive average return guarantees long-run growth | - |
| `ch05.it03` | Ruin and Repeated Exposure | `mixed` | absorbing state, cumulative risk over many exposures, survival probability | ch05.it01, ch02.it02 | A 1% annual risk is negligible over a system's lifetime | `metaphor_illustration`: A walker crossing a frozen lake with hidden thin patches: each step is probably safe, but one fall ends the whole journey. |
| `ch05.it04` | How Much to Stake | `procedural` | bet fraction, growth-optimal (Kelly) fraction, overbetting | ch05.it02, ch00.it06 | A bigger stake on a favorable bet always builds more long-run wealth | - |
| `ch05.it05` | Sharing Risk and Hidden Common Causes | `conceptual` | pooling and insurance, diversification across independent bets, common cause | ch05.it03, ch05.it04 | Spreading money across many bets always removes ruin risk | - |

## Chapter 6: Fat Tails and Extreme Events

Some quantities are tamed by averaging and others are ruled by their largest case, and the bell curve describes only the first kind.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Why Many Small Pushes Make a Bell | `mixed` | sum of many small independent effects, bell-shaped (normal) pattern, tail of a distribution | ch00.it06, ch02.it02 | Anything measured enough times follows a bell curve | `annotated_object`: A peg board with balls deflecting left or right at each peg and piling into a bell in the bins, thin at the far edges. |
| `ch06.it02` | Spread and Sigma Claims | `mixed` | standard deviation, k-sigma claim, vanishing bell tails | ch06.it01, ch00.it03 | A once-in-10,000-years figure is an observed fact rather than a model's extrapolation | - |
| `ch06.it03` | Fat Tails and Power Laws | `conceptual` | fat tail, power-law doubling rule, dominance by the largest case | ch06.it02, ch00.it02 | A normal distribution fits extreme events well enough | `comparison`: Side-by-side crowds: adult heights, where the tallest barely stands above the rest, beside wealth drawn as height, where one figure dwarfs everyone. |
| `ch06.it04` | When the Average Will Not Settle | `mixed` | law of large numbers, running average, slow or failed convergence | ch06.it03, ch00.it06 | A long quiet track record reveals the true average risk | - |
| `ch06.it05` | What Fattens a Tail | `conceptual` | correlated failure, cascade and feedback, multiplicative growth | ch06.it03, ch05.it05 | Components that rarely fail alone will rarely fail together | - |
| `ch06.it06` | Reading Tail Summaries | `procedural` | exceedance probability and return period, percentile loss, average loss beyond the threshold | ch06.it03, ch05.it03, ch02.it03 | The 99th-percentile loss is the worst that can happen; A 100-year event cannot recur for another century | - |

## Chapter 7: Formal Decision Rules

With trees, probabilities and tails made concrete, formal rules show how stakes, missing information and unknown odds change the right choice.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Risk Attitude and Certainty Equivalents | `conceptual` | certainty equivalent, risk premium, risk aversion | ch02.it04, ch05.it02 | Turning down a positive-expected-value bet is always irrational | - |
| `ch07.it02` | Utility and Expected Utility | `mixed` | utility of an outcome, expected utility, diminishing value of money | ch07.it01, ch00.it02, ch05.it04 | Utility is just money under another name | - |
| `ch07.it03` | What Is Information Worth? | `procedural` | value of perfect information, value of imperfect information, decision relevance | ch02.it04, ch04.it02 | More information is always worth getting | - |
| `ch07.it04` | Choosing Without Trustworthy Odds | `conceptual` | payoff table of choices by states, maximin, minimax regret | ch01.it04, ch02.it04 | Giving unknown scenarios equal odds is a neutral move; Without probabilities no reasoned choice is possible | - |
| `ch07.it05` | Irreversibility, Precaution and Staged Bets | `conceptual` | irreversible harm, staged commitment, capped downside with open upside | ch05.it03, ch06.it05, ch07.it04 | Precaution always means doing nothing | `metaphor_illustration`: A door that clicks shut and locks behind a walker, beside a door that swings both ways, standing for irreversible and reversible commitments. |

## Chapter 8: Auditing High-Stakes Memos Unaided

A repeatable audit turns an unfamiliar forecast, strategic bet or policy memo into a defended verdict.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Reconstructing the Real Decision | `procedural` | unstated alternatives including doing nothing, ledger of numbers and sources, who bears the downside | ch01.it04, ch02.it04, ch05.it01 | The options a memo presents are the only options | - |
| `ch08.it02` | Auditing Probabilities and Evidence | `procedural` | base-rate and track-record check, updating check, source-independence check | ch08.it01, ch03.it05, ch04.it04, ch04.it05 | An expert's confidence substitutes for a track record | - |
| `ch08.it03` | Stress-Testing for Ruin and Tails | `procedural` | ruin screen, tail-assumption check, flip points under heavier tails | ch08.it01, ch02.it05, ch05.it05, ch06.it04, ch06.it06 | If the most likely scenario is fine, the plan is fine | `metaphor_illustration`: An engineer loading a model bridge with ever-heavier trucks until a hidden weak joint begins to crack. |
| `ch08.it04` | Writing a Defensible Verdict | `mixed` | recommendation with stated flip points, evidence that would change the verdict, calibrated confidence statement | ch08.it02, ch08.it03, ch07.it02, ch07.it03, ch07.it05 | A good evaluation ends in an unconditional yes or no | - |
| `ch08.it05` | Capstone: Unseen Memos, No Scaffolding | `mixed` | transfer across forecast, strategic-bet and policy memos, unprompted method selection | ch08.it04, ch07.it04 | Expected value alone settles every high-stakes decision | - |
