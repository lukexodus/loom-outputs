# Course Blueprint: Probability & Statistics 01 — Probability, Random Variables & Distributions

- **Expertise Level:** `novice`
- **Learning Goal:** Build probability intuition from counting and simulation before formalism: compute conditional probabilities, Bayes updates, distributions, expectations, and variance by hand and defend every independence/model assumption — unaided.
- **Assumed Prerequisites:** Calculator arithmetic with whole numbers and decimals, Rearranging a single equation for one unknown, Reading short Python code line by line, Running a provided Python script and reading its output, Reading a table by row and column
- **Detected Pre-Training Gaps:** Proportions and the reference whole (fractions, decimals, percentages), Multiplying proportions and restating rates as whole-number counts, Exponents, factorials, squares and square roots, Function notation, inequality phrases and Σ summation, Set operations: union, intersection and complement, Writing a Monte Carlo simulation from a blank file, Histograms and area as proportion (in place of calculus), Stating assumptions and refuting claims with counterexamples

## Learner Baseline

Target Expertise Level: novice
General Background: Computer Science student and software engineer with broad, mostly reading-level exposure across software engineering, computer systems, mathematics, natural sciences, economics, accounting, political science, history, and systems thinking. I have just started using constitutional Loom Weave; there may still be gaps in my foundations, so treat me as a novice in every domain and explicitly teach and reinforce prerequisites and fundamentals from first principles rather than assuming mastery.
Do NOT Assume (teach from scratch if needed): Mastery of any domain's foundations or prerequisites — reinforce fundamentals explicitly even if I have encountered the domain before, Syntax-level code recall — I audit code but cannot write it unaided; make me produce it, never assume it, Manual derivation of formulas, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production
Domain [Probability & Statistics | novice]: known=none specified (Prior exposure only; treat as novice and reinforce foundations from first principles.)

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Proportions and the 'Out of What?' Question"]
    ch00_it02["ch00.it02: A Fraction of a Fraction"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Powers, Factorials and Square Roots"]
    ch00_it02 --> ch00_it03
    ch00_it04["ch00.it04: Decoding Notation: f(x), Inequalities and Σ"]
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: Sets as Filters: OR, AND, NOT"]
    ch00_it01 --> ch00_it05
    ch00_it06["ch00.it06: Your First Trial Loop From a Blank File"]
    ch00_it01 --> ch00_it06
    ch00_it07["ch00.it07: Trial Functions, Tallies and Seeds"]
    ch00_it06 --> ch00_it07
    ch00_it08["ch00.it08: Histograms and Area: Our Stand-In for Calculus"]
    ch00_it01 --> ch00_it08
    ch00_it07 --> ch00_it08
    ch00_it09["ch00.it09: Assumptions, Examples and Counterexamples"]
    ch00_it05 --> ch00_it09
    ch00_it06 --> ch00_it09
    ch01_it01["ch01.it01: Flip, Roll, Repeat: Long-Run Frequency"]
    ch00_it07 --> ch01_it01
    ch00_it09 --> ch01_it01
    ch01_it02["ch01.it02: List Every Outcome: Sample Spaces and Events"]
    ch00_it05 --> ch01_it02
    ch01_it01 --> ch01_it02
    ch01_it03["ch01.it03: Equally Likely Counting: Favorable Over Total"]
    ch00_it01 --> ch01_it03
    ch01_it02 --> ch01_it03
    ch01_it04["ch01.it04: Counting in Stages: Trees and the Product Rule"]
    ch00_it03 --> ch01_it04
    ch01_it03 --> ch01_it04
    ch01_it05["ch01.it05: Does Order Matter? Arrangements and Selections"]
    ch01_it04 --> ch01_it05
    ch01_it06["ch01.it06: The Birthday and Hash-Collision Experiment"]
    ch00_it07 --> ch01_it06
    ch01_it04 --> ch01_it06
    ch02_it01["ch02.it01: NOT and OR: Complement and Addition Rules"]
    ch00_it05 --> ch02_it01
    ch01_it03 --> ch02_it01
    ch02_it02["ch02.it02: Three Axioms Behind Every Rule"]
    ch00_it09 --> ch02_it02
    ch02_it01 --> ch02_it02
    ch02_it03["ch02.it03: Unequal Outcomes: Build a Model, Then Test It"]
    ch00_it04 --> ch02_it03
    ch00_it07 --> ch02_it03
    ch02_it02 --> ch02_it03
    ch03_it01["ch03.it01: Filter, Then Recount"]
    ch00_it07 --> ch03_it01
    ch02_it01 --> ch03_it01
    ch02_it03 --> ch03_it01
    ch03_it02["ch03.it02: The Inversion Trap: P(A | B) Is Not P(B | A)"]
    ch00_it02 --> ch03_it02
    ch03_it01 --> ch03_it02
    ch03_it03["ch03.it03: Multiply Along the Branches"]
    ch00_it02 --> ch03_it03
    ch01_it04 --> ch03_it03
    ch03_it01 --> ch03_it03
    ch03_it04["ch03.it04: Total Probability: A Weighted Average Across Groups"]
    ch02_it02 --> ch03_it04
    ch03_it03 --> ch03_it04
    ch04_it01["ch04.it01: The Rare-Condition Test in 10,000 People"]
    ch00_it02 --> ch04_it01
    ch03_it02 --> ch04_it01
    ch03_it04 --> ch04_it01
    ch04_it02["ch04.it02: Bayes' Rule, Rebuilt From the Tree"]
    ch03_it03 --> ch04_it02
    ch03_it04 --> ch04_it02
    ch04_it01 --> ch04_it02
    ch04_it03["ch04.it03: How Did You Learn That? Monty Hall"]
    ch00_it07 --> ch04_it03
    ch04_it02 --> ch04_it03
    ch05_it01["ch05.it01: Does Knowing B Change A?"]
    ch03_it01 --> ch05_it01
    ch03_it03 --> ch05_it01
    ch05_it02["ch05.it02: Many Independent Trials and 'At Least One'"]
    ch00_it03 --> ch05_it02
    ch01_it06 --> ch05_it02
    ch05_it01 --> ch05_it02
    ch05_it03["ch05.it03: Shared Causes: Independent Inside, Dependent Overall"]
    ch03_it04 --> ch05_it03
    ch05_it02 --> ch05_it03
    ch05_it04["ch05.it04: A Second Piece of Evidence: Sequential Updating"]
    ch04_it02 --> ch05_it04
    ch05_it03 --> ch05_it04
    ch06_it01["ch06.it01: Random Variables: Numbers Attached to Outcomes"]
    ch00_it04 --> ch06_it01
    ch01_it02 --> ch06_it01
    ch02_it03 --> ch06_it01
    ch06_it02["ch06.it02: Distributions: PMF and CDF"]
    ch00_it08 --> ch06_it02
    ch06_it01 --> ch06_it02
    ch06_it03["ch06.it03: Expectation: The Long-Run Average"]
    ch00_it04 --> ch06_it03
    ch01_it01 --> ch06_it03
    ch06_it02 --> ch06_it03
    ch06_it04["ch06.it04: Expectation of a Transformed Value"]
    ch00_it03 --> ch06_it04
    ch06_it03 --> ch06_it04
    ch06_it05["ch06.it05: Linearity and Indicator Counting"]
    ch01_it05 --> ch06_it05
    ch01_it06 --> ch06_it05
    ch05_it01 --> ch06_it05
    ch06_it04 --> ch06_it05
    ch06_it06["ch06.it06: Variance and Standard Deviation"]
    ch00_it03 --> ch06_it06
    ch06_it05 --> ch06_it06
    ch06_it07["ch06.it07: Two Variables: Joint Tables and Sums"]
    ch05_it01 --> ch06_it07
    ch06_it06 --> ch06_it07
    ch06_it08["ch06.it08: Why Your Simulations Worked: Law of Large Numbers"]
    ch00_it08 --> ch06_it08
    ch01_it01 --> ch06_it08
    ch05_it02 --> ch06_it08
    ch06_it07 --> ch06_it08
    ch07_it01["ch07.it01: Binomial: Count the Paths"]
    ch01_it05 --> ch07_it01
    ch05_it02 --> ch07_it01
    ch06_it02 --> ch07_it01
    ch07_it02["ch07.it02: Binomial Mean and Spread From Indicators"]
    ch06_it05 --> ch07_it02
    ch06_it07 --> ch07_it02
    ch07_it01 --> ch07_it02
    ch07_it03["ch07.it03: Geometric: Waiting for the First Success"]
    ch05_it02 --> ch07_it03
    ch06_it03 --> ch07_it03
    ch07_it04["ch07.it04: Poisson: Rare Events in Many Tiny Slots"]
    ch00_it03 --> ch07_it04
    ch05_it02 --> ch07_it04
    ch07_it02 --> ch07_it04
    ch07_it05["ch07.it05: Which Story Is It? Choose and Defend a Model"]
    ch01_it05 --> ch07_it05
    ch02_it03 --> ch07_it05
    ch07_it02 --> ch07_it05
    ch07_it03 --> ch07_it05
    ch07_it04 --> ch07_it05
    ch08_it01["ch08.it01: From Histograms to Density"]
    ch00_it08 --> ch08_it01
    ch06_it02 --> ch08_it01
    ch08_it02["ch08.it02: Uniform: CDF, Mean and Spread by Slicing"]
    ch06_it06 --> ch08_it02
    ch08_it01 --> ch08_it02
    ch08_it03["ch08.it03: Exponential: Waiting in Continuous Time"]
    ch07_it03 --> ch08_it03
    ch07_it04 --> ch08_it03
    ch08_it02 --> ch08_it03
    ch08_it04["ch08.it04: The Normal Curve and z-Scores"]
    ch06_it06 --> ch08_it04
    ch08_it02 --> ch08_it04
    ch08_it05["ch08.it05: Why Bells Appear: The Central Limit Theorem"]
    ch06_it08 --> ch08_it05
    ch07_it02 --> ch08_it05
    ch08_it03 --> ch08_it05
    ch08_it04 --> ch08_it05
    ch08_it06["ch08.it06: Capstone: Model, Compute, Simulate, Defend"]
    ch04_it03 --> ch08_it06
    ch05_it04 --> ch08_it06
    ch07_it05 --> ch08_it06
    ch08_it05 --> ch08_it06
```

## Chapter 0: Pre-training: Proportions, Notation, Sets, Simulation Code and Area *(Pre-Training)*

Build the arithmetic, notation, set, coding, area and reasoning tools that every later chapter depends on, so that nothing is silently assumed.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Proportions and the 'Out of What?' Question | `mixed` | Proportion as part over a reference whole, Fraction–decimal–percent conversion, Changing the reference whole | Calculator arithmetic with whole numbers and decimals | A percentage is meaningful without knowing what it is a percentage of; Percentages from groups of different sizes can be added or averaged directly |
| `ch00.it02` | A Fraction of a Fraction | `procedural` | Fraction of a fraction as multiplication, Unit-square picture of a product, Natural frequencies (counts out of 1,000) | ch00.it01 | Nested percentages are combined by adding or subtracting; A rate measured across everyone also holds inside any subgroup |
| `ch00.it03` | Powers, Factorials and Square Roots | `procedural` | Exponent as repeated multiplication, Factorial, including 0! = 1, Square and square root | ch00.it02 | 2^n means 2 × n; √(a² + b²) equals a + b |
| `ch00.it04` | Decoding Notation: f(x), Inequalities and Σ | `mixed` | Function notation f(x), At-least, at-most and strictly-more-than ranges, Σ as an accumulator loop | ch00.it03, Rearranging a single equation for one unknown, Reading short Python code line by line | 'At least 3' and 'more than 3' describe the same values; f(x) means f multiplied by x |
| `ch00.it05` | Sets as Filters: OR, AND, NOT | `conceptual` | Membership within a declared universe, Union and intersection, Complement | ch00.it01, Reading a table by row and column | 'A or B' leaves out items that are in both; The size of A ∪ B is always the size of A plus the size of B |
| `ch00.it06` | Your First Trial Loop From a Blank File | `procedural` | Pseudo-random draw, Repeated-trial loop with a condition, Success counter divided by trials | ch00.it01, Reading short Python code line by line, Running a provided Python script and reading its output | A simulation gives the exact probability rather than an estimate that varies; One random draw made before the loop gives a new value on every trial |
| `ch00.it07` | Trial Functions, Tallies and Seeds | `procedural` | One-trial function that returns an outcome, Tally of counts per outcome, Random seed for reproducibility | ch00.it06 | Fixing the seed makes the estimate more accurate; A fair generator gives every outcome exactly the same count |
| `ch00.it08` | Histograms and Area: Our Stand-In for Calculus | `conceptual` | Binning values into a histogram, Rectangle and triangle area, Bar area as proportion with total area 1 | ch00.it01, ch00.it07 | The tallest bar always holds the largest share, whatever its width; Changing bin width changes the total proportion |
| `ch00.it09` | Assumptions, Examples and Counterexamples | `conceptual` | Explicit assumption, Counterexample to an 'always' claim, Supporting examples versus a general argument | ch00.it05, ch00.it06 | Many confirming examples prove a general claim; One counterexample refutes a claim that something usually happens |

## Chapter 1: Counting and Experiments: Where Probabilities Come From

Probability first appears as a long-run proportion you can simulate and a fraction of outcomes you can count, before any axiom is named.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | Flip, Roll, Repeat: Long-Run Frequency | `conceptual` | Random experiment and trial, Relative frequency, Settling of relative frequency as trials accumulate | ch00.it07, ch00.it09 | After a run of heads, tails is due (gambler's fallacy); Ten flips should already land close to half heads |
| `ch01.it02` | List Every Outcome: Sample Spaces and Events | `conceptual` | Outcome, Sample space with no gaps or overlaps, Event as a set of outcomes | ch00.it05, ch01.it01 | Each two-dice sum from 2 to 12 is equally likely; An event can only be a single outcome |
| `ch01.it03` | Equally Likely Counting: Favorable Over Total | `mixed` | Equally-likely assumption from symmetry, Favorable-over-total probability, Cross-checking a count by simulation | ch00.it01, ch01.it02 | Two possibilities always means 50–50; HT and TH are one outcome, so P(exactly one head) = 1/3 |
| `ch01.it04` | Counting in Stages: Trees and the Product Rule | `procedural` | Counting tree, Multiplication principle, With versus without replacement | ch00.it03, ch01.it03 | Choices at successive stages are added rather than multiplied; The number of choices is unchanged after drawing without replacement |
| `ch01.it05` | Does Order Matter? Arrangements and Selections | `procedural` | Ordered arrangements, Unordered selections by dividing out orderings, 'n choose k' | ch01.it04 | Order either always matters or never matters; An ordered count can be divided by an unordered total |
| `ch01.it06` | The Birthday and Hash-Collision Experiment | `mixed` | 'At least one' by counting the complement, Any-pair match versus a specific match, All-assignments-equally-likely assumption | ch00.it07, ch01.it04 | With n people the chance of a shared birthday is about n/365; 'Some pair shares a birthday' is the same as 'someone shares mine' |

## Chapter 2: From Counting Pictures to Probability Rules

The rules are read off Venn and count pictures, named as axioms, and then carried over to outcomes that are not equally likely.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | NOT and OR: Complement and Addition Rules | `mixed` | Complement rule, Addition for mutually exclusive events, Overlap correction | ch00.it05, ch01.it03 | P(A or B) is always P(A) + P(B); A total above 1 just means 'very likely' rather than an error |
| `ch02.it02` | Three Axioms Behind Every Rule | `conceptual` | Non-negativity, Total probability of 1, Additivity over disjoint events | ch00.it09, ch02.it01 | The axioms determine the numerical probability of an event; A table that obeys the axioms must describe reality |
| `ch02.it03` | Unequal Outcomes: Build a Model, Then Test It | `mixed` | Probability model as outcomes plus weights, Event probability as a sum of weights, Predicted versus observed frequencies | ch00.it04, ch00.it07, ch02.it02 | Listing n outcomes gives each probability 1/n; Any gap between data and model proves the model wrong |

## Chapter 3: Conditional Probability: Shrinking the World

Conditioning discards what the evidence rules out and re-measures proportions inside what remains, in one specific direction.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Filter, Then Recount | `conceptual` | Conditioning as restricting the sample space, P(A | B) = P(A and B) / P(B), Two-way frequency table | ch00.it07, ch02.it01, ch02.it03 | P(A | B) is the same as P(A and B); Conditioning on B means B caused A |
| `ch03.it02` | The Inversion Trap: P(A | B) Is Not P(B | A) | `conceptual` | Direction of conditioning, Row share versus column share of one cell, Base rates as the source of the gap | ch00.it02, ch03.it01 | P(A | B) equals P(B | A) (conditional-inversion error); If most bugs come from module X, then most of module X is buggy |
| `ch03.it03` | Multiply Along the Branches | `procedural` | Multiplication rule for joint events, Conditional probabilities on tree branches, Adding the paths that satisfy an event | ch00.it02, ch01.it04, ch03.it01 | Second-stage branches repeat the first-stage probabilities; Probabilities along a single path are added |
| `ch03.it04` | Total Probability: A Weighted Average Across Groups | `procedural` | Partition of the sample space, Law of total probability, Weighting group rates by group share | ch02.it02, ch03.it03 | The overall rate is the plain average of the group rates; If no group's rate changes, the overall rate cannot change |

## Chapter 4: Bayes' Rule: Updating With Evidence

To reverse a conditional honestly, weigh how common each hypothesis was against how well it predicted what you actually observed.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | The Rare-Condition Test in 10,000 People | `conceptual` | Prior (base rate), Sensitivity and false-positive rate, Posterior as the true share among positives | ch00.it02, ch03.it02, ch03.it04 | A 99%-accurate test makes a positive result 99% likely to be right (base-rate neglect); Sensitivity is the probability of having the condition given a positive result |
| `ch04.it02` | Bayes' Rule, Rebuilt From the Tree | `procedural` | Likelihood of the evidence under each hypothesis, Bayes' rule, Normalizing over all hypotheses | ch03.it03, ch03.it04, ch04.it01 | The hypothesis with the largest likelihood must have the largest posterior; The denominator includes only the favored hypothesis |
| `ch04.it03` | How Did You Learn That? Monty Hall | `conceptual` | Evidence-generating protocol, Likelihood of what was actually revealed, Answer sensitivity to stated assumptions | ch00.it07, ch04.it02 | Two closed doors remain, so each must be 50–50; Only what was revealed matters, not how it came to be revealed |

## Chapter 5: Independence: An Assumption You Must Defend

Independence is a testable claim about information that needs a mechanism behind it and often fails through shared causes.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Does Knowing B Change A? | `conceptual` | Independence as P(A | B) = P(A), Product test P(A and B) = P(A) × P(B), Independent versus mutually exclusive | ch03.it01, ch03.it03 | Mutually exclusive events are independent; Events that sound unrelated are automatically independent |
| `ch05.it02` | Many Independent Trials and 'At Least One' | `procedural` | Multiplying across independent trials, At least one as 1 − P(none), Same-probability, independent-trials assumption | ch00.it03, ch01.it06, ch05.it01 | The chance of at least one failure in n trials is n × p; HHHHHH is less likely than HTHTTH for a fair coin |
| `ch05.it03` | Shared Causes: Independent Inside, Dependent Overall | `conceptual` | Common cause, Conditional independence given that cause, Dependence created by mixing conditions | ch03.it04, ch05.it02 | Redundant components fail independently, so P(both fail) = p²; Independence within each condition implies independence overall |
| `ch05.it04` | A Second Piece of Evidence: Sequential Updating | `procedural` | Posterior reused as the next prior, Odds and likelihood ratio, Conditional independence needed to multiply evidence | ch04.it02, ch05.it03 | Repeating the same test always adds the full weight of new evidence; Odds and probability are the same number |

## Chapter 6: Random Variables, Expectation and Spread

Attaching numbers to outcomes gives a distribution you can summarize by its long-run average, its spread and how sample averages settle.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Random Variables: Numbers Attached to Outcomes | `conceptual` | Random variable as a rule from outcomes to numbers, {X = x} as an event, Set of possible values (support) | ch00.it04, ch01.it02, ch02.it03 | A random variable is an unknown number to solve for; X and one observed value x are the same thing |
| `ch06.it02` | Distributions: PMF and CDF | `mixed` | Probability mass function (PMF), Cumulative distribution function (CDF), Interval probability as a CDF difference | ch00.it08, ch06.it01 | The CDF at x is the probability that X equals x; < and ≤ always give the same probability |
| `ch06.it03` | Expectation: The Long-Run Average | `mixed` | Probability-weighted average, Expectation E[X], Balance point of the bar chart | ch00.it04, ch01.it01, ch06.it02 | The expected value is the most likely value; The expected value must be a value X can take |
| `ch06.it04` | Expectation of a Transformed Value | `procedural` | E[g(X)] as a weighted average of g(x), Rescaling rule E[aX + b] = aE[X] + b, E[g(X)] versus g(E[X]) | ch00.it03, ch06.it03 | E[g(X)] equals g(E[X]) for every g; Adding a constant leaves the expectation unchanged |
| `ch06.it05` | Linearity and Indicator Counting | `mixed` | Linearity of expectation, Indicator variable (1 if it happens, else 0), Counting by summing indicators | ch01.it05, ch01.it06, ch05.it01, ch06.it04 | Expectations add only when the variables are independent; E[XY] always equals E[X] × E[Y] |
| `ch06.it06` | Variance and Standard Deviation | `mixed` | Squared deviation from the mean, Variance, Standard deviation in original units | ch00.it03, ch06.it05 | Variance is the average signed deviation from the mean; Equal means imply similar behaviour |
| `ch06.it07` | Two Variables: Joint Tables and Sums | `mixed` | Joint table and its margins, Independent random variables, Variance of scaled values and independent sums | ch05.it01, ch06.it06 | Var(X + Y) = Var(X) + Var(Y) in every case; X + X has the same spread as the sum of two independent copies |
| `ch06.it08` | Why Your Simulations Worked: Law of Large Numbers | `conceptual` | Sample mean as a random variable, Standard deviation of the mean, σ/√n, Law of large numbers | ch00.it08, ch01.it01, ch05.it02, ch06.it07 | Later trials compensate for earlier imbalance; The head count itself gets closer to exactly half of n as n grows |

## Chapter 7: Discrete Distributions as Stories With Assumptions

Each named distribution is a reusable generating story that is valid only when its assumptions match the system.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Binomial: Count the Paths | `mixed` | Bernoulli (success/failure) trial, Binomial setting: fixed n, same p, independent, PMF C(n, k) p^k (1 − p)^(n − k) | ch01.it05, ch05.it02, ch06.it02 | p^k (1 − p)^(n − k) alone is the probability of k successes; Every count of successes is binomial |
| `ch07.it02` | Binomial Mean and Spread From Indicators | `procedural` | Bernoulli mean p and variance p(1 − p), Binomial mean np, Binomial variance np(1 − p) | ch06.it05, ch06.it07, ch07.it01 | The count will almost always be exactly np; np(1 − p) holds even when trials are dependent |
| `ch07.it03` | Geometric: Waiting for the First Success | `mixed` | Geometric PMF and tail (1 − p)^k, Memorylessness, First-step equation for the mean wait | ch05.it02, ch06.it03, Rearranging a single equation for one unknown | After many failures, success becomes more likely; A mean wait of 1/p guarantees success within 1/p tries |
| `ch07.it04` | Poisson: Rare Events in Many Tiny Slots | `mixed` | Binomial with many slots and small p, The number e as a settling value, Poisson PMF with rate λ | ch00.it03, ch05.it02, ch07.it02 | λ stays the same when the time window changes; Any count of events over time is Poisson |
| `ch07.it05` | Which Story Is It? Choose and Defend a Model | `conceptual` | Matching a generating mechanism to assumptions, When binomial approximates sampling without replacement, Mean, variance and tally diagnostics | ch01.it05, ch02.it03, ch07.it02, ch07.it03, ch07.it04 | The shape of the numbers alone picks the distribution; A similar histogram shows that the assumptions hold |

## Chapter 8: Continuous Distributions, the Normal and Model Defense

On a continuum probability becomes area, computed with geometry, slices and tables instead of calculus, and the course closes by defending a full model.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | From Histograms to Density | `conceptual` | Density as proportion per unit width, Probability as area under the curve, Zero probability of any single exact value | ch00.it08, ch06.it02 | The density height at x is P(X = x); Probability zero means that a value is impossible |
| `ch08.it02` | Uniform: CDF, Mean and Spread by Slicing | `procedural` | Continuous CDF as accumulated area, Uniform distribution, Mean and variance from thin slices | ch06.it06, ch08.it01 | The CDF goes down wherever the density goes down; Any quantity with a fixed minimum and maximum is uniform |
| `ch08.it03` | Exponential: Waiting in Continuous Time | `mixed` | Survival probability P(T > t) = e^(−λt), Gap between Poisson arrivals, with mean 1/λ, Continuous memorylessness | ch07.it03, ch07.it04, ch08.it02 | A component that has survived a long time is overdue to fail; The mean wait 1/λ is also the median wait |
| `ch08.it04` | The Normal Curve and z-Scores | `procedural` | Normal curve set by μ and σ, z-score, Standard normal table | ch06.it06, ch08.it02 | Real-world data is normally distributed by default; A z-score is itself a probability |
| `ch08.it05` | Why Bells Appear: The Central Limit Theorem | `conceptual` | Shape of sums of many independent terms, Normal approximation with matched mean and SD, Continuity correction, Conditions for trusting the approximation | ch06.it08, ch07.it02, ch08.it03, ch08.it04 | With a large sample the raw data itself becomes normal; n = 30 is always enough |
| `ch08.it06` | Capstone: Model, Compute, Simulate, Defend | `mixed` | Written model with listed assumptions, Simulation as an independent check of hand arithmetic, Stress-testing an assumption | ch04.it03, ch05.it04, ch07.it05, ch08.it05 | A matching simulation proves the real-world model is right; A precise number is trustworthy regardless of its assumptions |
