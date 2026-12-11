# Course Blueprint: Foundations of Mathematics

- **Expertise Level:** `novice`
- **Learning Goal:** Build unaided algebra-to-calculus readiness: rearrange, solve, and justify every step without references, then use it as the base for calculus and probability.
- **Assumed Prerequisites:** whole-number arithmetic, place value of whole numbers
- **Detected Pre-Training Gaps:** Signed-number order, arithmetic, and absolute value, Factors, primes, GCF, and LCM, Meaning and arithmetic of fractions, Decimals, percents, ratios, and proportion, Powers, grouping, and order of operations

## Learner Baseline

Target Expertise Level: novice
General Background: Computer Science student and software engineer with broad, mostly reading-level exposure across software engineering, computer systems, mathematics, natural sciences, economics, accounting, political science, history, and systems thinking. I have just started using constitutional Loom Weave; there may still be gaps in my foundations, so treat me as a novice in every domain and explicitly teach and reinforce prerequisites and fundamentals from first principles rather than assuming mastery.
Do NOT Assume (teach from scratch if needed): Mastery of any domain's foundations or prerequisites — reinforce fundamentals explicitly even if I have encountered the domain before, Syntax-level code recall — I audit code but cannot write it unaided; make me produce it, never assume it, Manual derivation of formulas, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production
Domain [Foundations of Mathematics | novice]: known=none specified (Prior exposure only; treat as novice and reinforce foundations from first principles.)

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Signed Numbers on the Number Line"]
    ch00_it02["ch00.it02: Adding and Subtracting Signed Numbers"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Multiplying and Dividing Signed Numbers"]
    ch00_it02 --> ch00_it03
    ch00_it04["ch00.it04: Factors, Primes, GCF, and LCM"]
    ch00_it05["ch00.it05: Fractions as Numbers"]
    ch00_it03 --> ch00_it05
    ch00_it04 --> ch00_it05
    ch00_it06["ch00.it06: Adding and Subtracting Fractions"]
    ch00_it05 --> ch00_it06
    ch00_it07["ch00.it07: Multiplying and Dividing Fractions"]
    ch00_it05 --> ch00_it07
    ch00_it08["ch00.it08: Decimals, Percents, and Proportion"]
    ch00_it07 --> ch00_it08
    ch00_it09["ch00.it09: Powers, Grouping, and Order of Operations"]
    ch00_it03 --> ch00_it09
    ch01_it01["ch01.it01: Variables and Substitution"]
    ch00_it09 --> ch01_it01
    ch01_it02["ch01.it02: Expression Trees: Terms and Factors"]
    ch01_it01 --> ch01_it02
    ch01_it03["ch01.it03: Properties That License Rearrangement"]
    ch01_it02 --> ch01_it03
    ch01_it04["ch01.it04: The Distributive Property"]
    ch01_it03 --> ch01_it04
    ch01_it05["ch01.it05: Like Terms and the Justification Ledger"]
    ch01_it04 --> ch01_it05
    ch02_it01["ch02.it01: Statements, Quantifiers, and Counterexamples"]
    ch01_it05 --> ch02_it01
    ch02_it02["ch02.it02: Implication and Equivalence"]
    ch02_it01 --> ch02_it02
    ch02_it03["ch02.it03: Equality and Solution Sets"]
    ch02_it02 --> ch02_it03
    ch02_it04["ch02.it04: Your First Direct Proofs"]
    ch02_it02 --> ch02_it04
    ch01_it05 --> ch02_it04
    ch03_it01["ch03.it01: Moves That Preserve Solutions"]
    ch02_it03 --> ch03_it01
    ch03_it02["ch03.it02: Solving Linear Equations"]
    ch03_it01 --> ch03_it02
    ch00_it06 --> ch03_it02
    ch00_it07 --> ch03_it02
    ch03_it03["ch03.it03: One, None, or Every Number"]
    ch03_it02 --> ch03_it03
    ch03_it04["ch03.it04: Rearranging Formulas"]
    ch03_it02 --> ch03_it04
    ch03_it05["ch03.it05: From Words to Equations"]
    ch03_it02 --> ch03_it05
    ch00_it08 --> ch03_it05
    ch04_it01["ch04.it01: Order and Inequality Moves"]
    ch03_it01 --> ch04_it01
    ch04_it02["ch04.it02: Linear Inequalities and Intervals"]
    ch04_it01 --> ch04_it02
    ch03_it02 --> ch04_it02
    ch04_it03["ch04.it03: Absolute Value as Distance"]
    ch04_it02 --> ch04_it03
    ch05_it01["ch05.it01: The Coordinate Plane and Graphs"]
    ch02_it03 --> ch05_it01
    ch03_it02 --> ch05_it01
    ch05_it02["ch05.it02: Similar Triangles"]
    ch00_it08 --> ch05_it02
    ch03_it02 --> ch05_it02
    ch05_it03["ch05.it03: Slope as Rate of Change"]
    ch05_it01 --> ch05_it03
    ch05_it02 --> ch05_it03
    ch05_it04["ch05.it04: Equations of Lines"]
    ch05_it03 --> ch05_it04
    ch03_it04 --> ch05_it04
    ch05_it05["ch05.it05: Systems: Substitution and Elimination"]
    ch05_it01 --> ch05_it05
    ch03_it02 --> ch05_it05
    ch05_it06["ch05.it06: Counting a System's Solutions"]
    ch05_it04 --> ch05_it06
    ch05_it05 --> ch05_it06
    ch03_it03 --> ch05_it06
    ch06_it01["ch06.it01: Exponent Laws from Counting Factors"]
    ch00_it09 --> ch06_it01
    ch01_it02 --> ch06_it01
    ch06_it02["ch06.it02: Zero and Negative Exponents"]
    ch06_it01 --> ch06_it02
    ch00_it07 --> ch06_it02
    ch06_it03["ch06.it03: Roots, Real Numbers, and Rational Exponents"]
    ch06_it02 --> ch06_it03
    ch04_it03 --> ch06_it03
    ch06_it04["ch06.it04: Simplifying Radicals"]
    ch06_it03 --> ch06_it04
    ch00_it04 --> ch06_it04
    ch07_it01["ch07.it01: Polynomial Anatomy and Addition"]
    ch01_it05 --> ch07_it01
    ch06_it01 --> ch07_it01
    ch07_it02["ch07.it02: Multiplying Polynomials"]
    ch07_it01 --> ch07_it02
    ch07_it03["ch07.it03: Factoring by Common Factors and Grouping"]
    ch07_it02 --> ch07_it03
    ch00_it04 --> ch07_it03
    ch07_it04["ch07.it04: Factoring Quadratic Trinomials"]
    ch07_it03 --> ch07_it04
    ch07_it05["ch07.it05: The Zero Product Property"]
    ch07_it04 --> ch07_it05
    ch03_it01 --> ch07_it05
    ch07_it06["ch07.it06: Polynomial Division and the Factor Theorem"]
    ch07_it05 --> ch07_it06
    ch02_it02 --> ch07_it06
    ch08_it01["ch08.it01: Simplifying Rational Expressions"]
    ch07_it05 --> ch08_it01
    ch00_it05 --> ch08_it01
    ch08_it02["ch08.it02: Arithmetic with Rational Expressions"]
    ch08_it01 --> ch08_it02
    ch00_it06 --> ch08_it02
    ch00_it07 --> ch08_it02
    ch08_it03["ch08.it03: Rational Equations and Extraneous Solutions"]
    ch08_it02 --> ch08_it03
    ch03_it02 --> ch08_it03
    ch09_it01["ch09.it01: Completing the Square"]
    ch07_it05 --> ch09_it01
    ch06_it03 --> ch09_it01
    ch09_it02["ch09.it02: Deriving the Quadratic Formula"]
    ch09_it01 --> ch09_it02
    ch06_it04 --> ch09_it02
    ch08_it02 --> ch09_it02
    ch05_it05 --> ch09_it02
    ch09_it03["ch09.it03: Radical and Hidden-Quadratic Equations"]
    ch07_it05 --> ch09_it03
    ch06_it03 --> ch09_it03
    ch09_it04["ch09.it04: Sign Analysis for Nonlinear Inequalities"]
    ch07_it05 --> ch09_it04
    ch04_it02 --> ch09_it04
    ch08_it01 --> ch09_it04
    ch10_it01["ch10.it01: The Pythagorean Theorem and Its Converse"]
    ch05_it02 --> ch10_it01
    ch06_it03 --> ch10_it01
    ch07_it02 --> ch10_it01
    ch10_it02["ch10.it02: Distance, Midpoint, and Circles"]
    ch10_it01 --> ch10_it02
    ch05_it01 --> ch10_it02
    ch06_it04 --> ch10_it02
    ch10_it03["ch10.it03: Area, Circumference, and Volume"]
    ch05_it02 --> ch10_it03
    ch06_it01 --> ch10_it03
    ch03_it04 --> ch10_it03
    ch11_it01["ch11.it01: What Counts as a Function"]
    ch05_it01 --> ch11_it01
    ch01_it01 --> ch11_it01
    ch11_it02["ch11.it02: Domain, Range, and Piecewise Rules"]
    ch11_it01 --> ch11_it02
    ch06_it03 --> ch11_it02
    ch09_it04 --> ch11_it02
    ch11_it03["ch11.it03: Transforming Graphs"]
    ch11_it01 --> ch11_it03
    ch04_it03 --> ch11_it03
    ch06_it03 --> ch11_it03
    ch11_it04["ch11.it04: Composing and Decomposing Functions"]
    ch11_it02 --> ch11_it04
    ch11_it05["ch11.it05: Inverse Functions"]
    ch11_it04 --> ch11_it05
    ch03_it04 --> ch11_it05
    ch12_it01["ch12.it01: Quadratic Functions and Optimization"]
    ch11_it03 --> ch12_it01
    ch09_it01 --> ch12_it01
    ch09_it02 --> ch12_it01
    ch10_it03 --> ch12_it01
    ch12_it02["ch12.it02: Polynomial Graphs"]
    ch11_it02 --> ch12_it02
    ch07_it06 --> ch12_it02
    ch09_it04 --> ch12_it02
    ch12_it03["ch12.it03: Rational Function Graphs"]
    ch12_it02 --> ch12_it03
    ch08_it01 --> ch12_it03
    ch13_it01["ch13.it01: Exponential Growth and Decay"]
    ch11_it01 --> ch13_it01
    ch06_it03 --> ch13_it01
    ch00_it08 --> ch13_it01
    ch13_it02["ch13.it02: Logarithms as Inverse Exponentials"]
    ch13_it01 --> ch13_it02
    ch11_it05 --> ch13_it02
    ch13_it03["ch13.it03: Deriving the Log Laws"]
    ch13_it02 --> ch13_it03
    ch06_it01 --> ch13_it03
    ch13_it04["ch13.it04: Solving Exponential and Log Equations"]
    ch13_it03 --> ch13_it04
    ch03_it02 --> ch13_it04
    ch13_it05["ch13.it05: The Number e and the Natural Log"]
    ch13_it04 --> ch13_it05
    ch14_it01["ch14.it01: Right-Triangle Ratios"]
    ch10_it01 --> ch14_it01
    ch05_it02 --> ch14_it01
    ch14_it02["ch14.it02: Radians and the Unit Circle"]
    ch14_it01 --> ch14_it02
    ch10_it02 --> ch14_it02
    ch10_it03 --> ch14_it02
    ch11_it01 --> ch14_it02
    ch14_it03["ch14.it03: Special and Reference Angles"]
    ch14_it02 --> ch14_it03
    ch06_it04 --> ch14_it03
    ch14_it04["ch14.it04: Graphs of Trigonometric Functions"]
    ch14_it02 --> ch14_it04
    ch11_it03 --> ch14_it04
    ch14_it05["ch14.it05: Core Identities"]
    ch14_it03 --> ch14_it05
    ch08_it02 --> ch14_it05
    ch02_it04 --> ch14_it05
    ch14_it06["ch14.it06: Inverse Trig and Trig Equations"]
    ch14_it04 --> ch14_it06
    ch14_it05 --> ch14_it06
    ch11_it05 --> ch14_it06
    ch07_it05 --> ch14_it06
    ch15_it01["ch15.it01: Sequences"]
    ch11_it01 --> ch15_it01
    ch13_it01 --> ch15_it01
    ch05_it03 --> ch15_it01
    ch15_it02["ch15.it02: Sigma Notation"]
    ch15_it01 --> ch15_it02
    ch01_it04 --> ch15_it02
    ch15_it03["ch15.it03: Arithmetic and Geometric Series"]
    ch15_it02 --> ch15_it03
    ch08_it02 --> ch15_it03
    ch04_it03 --> ch15_it03
    ch15_it04["ch15.it04: Mathematical Induction"]
    ch15_it02 --> ch15_it04
    ch02_it04 --> ch15_it04
    ch15_it05["ch15.it05: Contrapositive and Contradiction"]
    ch02_it04 --> ch15_it05
    ch06_it03 --> ch15_it05
    ch16_it01["ch16.it01: Sets and Events"]
    ch02_it02 --> ch16_it01
    ch16_it02["ch16.it02: Counting Ordered Choices"]
    ch16_it01 --> ch16_it02
    ch00_it07 --> ch16_it02
    ch16_it03["ch16.it03: Combinations and the Binomial Theorem"]
    ch16_it02 --> ch16_it03
    ch07_it02 --> ch16_it03
    ch15_it02 --> ch16_it03
    ch16_it04["ch16.it04: Probability from Counting"]
    ch16_it03 --> ch16_it04
    ch00_it08 --> ch16_it04
    ch16_it05["ch16.it05: Conditional Probability"]
    ch16_it04 --> ch16_it05
    ch16_it06["ch16.it06: Random Variables and Expected Value"]
    ch16_it05 --> ch16_it06
    ch15_it02 --> ch16_it06
    ch11_it01 --> ch16_it06
    ch17_it01["ch17.it01: The Difference Quotient"]
    ch11_it04 --> ch17_it01
    ch05_it03 --> ch17_it01
    ch08_it02 --> ch17_it01
    ch06_it04 --> ch17_it01
    ch07_it02 --> ch17_it01
    ch17_it02["ch17.it02: Limits as Approach"]
    ch12_it03 --> ch17_it02
    ch04_it03 --> ch17_it02
    ch11_it02 --> ch17_it02
    ch17_it03["ch17.it03: Evaluating Limits with Algebra"]
    ch17_it01 --> ch17_it03
    ch17_it02 --> ch17_it03
    ch17_it04["ch17.it04: From Secant to Tangent"]
    ch17_it03 --> ch17_it04
    ch17_it05["ch17.it05: Accumulation and Area"]
    ch17_it02 --> ch17_it05
    ch15_it03 --> ch17_it05
    ch10_it03 --> ch17_it05
    ch17_it06["ch17.it06: Capstone: Unaided Readiness"]
    ch17_it04 --> ch17_it06
    ch17_it05 --> ch17_it06
    ch16_it06 --> ch17_it06
    ch14_it06 --> ch17_it06
    ch13_it05 --> ch17_it06
    ch15_it04 --> ch17_it06
    ch15_it05 --> ch17_it06
    ch05_it06 --> ch17_it06
    ch12_it01 --> ch17_it06
```

## Chapter 0: Pretraining: Numbers and Notation *(Pre-Training)*

Every later algebra move is an arithmetic move on a number not yet known, so arithmetic must be explainable, not just remembered.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Signed Numbers on the Number Line | `conceptual` | Order as position on the number line, Opposite of a number, Absolute value as distance from zero | whole-number arithmetic, place value of whole numbers | −x always names a negative number; −8 is greater than −3 because 8 is greater than 3 |
| `ch00.it02` | Adding and Subtracting Signed Numbers | `procedural` | Addition as signed movement, Subtraction as adding the opposite | ch00.it01 | 'Two negatives make a positive' applies to sums, so −3 + (−4) = 7; a − b and b − a are interchangeable |
| `ch00.it03` | Multiplying and Dividing Signed Numbers | `conceptual` | Sign rules from consistent patterns, Division as the inverse of multiplication, Why division by zero is undefined | ch00.it02 | Sign rules are arbitrary conventions; 5 ÷ 0 equals 0 |
| `ch00.it04` | Factors, Primes, GCF, and LCM | `mixed` | Factor and multiple, Prime factorization, Greatest common factor, Least common multiple | whole-number arithmetic | 1 is a prime number; The LCM of two numbers is always their product |
| `ch00.it05` | Fractions as Numbers | `conceptual` | a/b as a copies of 1/b, Equivalent fractions as multiplication by 1, Reducing by a common factor | ch00.it03, ch00.it04 | A larger denominator means a larger fraction; (2 + 3)/2 = 3 by cancelling the 2s |
| `ch00.it06` | Adding and Subtracting Fractions | `procedural` | Common denominator as a shared unit, Least common denominator | ch00.it05 | a/b + c/d = (a + c)/(b + d) |
| `ch00.it07` | Multiplying and Dividing Fractions | `mixed` | A fraction of a fraction, Reciprocal, Division as multiplication by the reciprocal | ch00.it05 | Multiplication always makes bigger and division always makes smaller; Either fraction may be flipped when dividing |
| `ch00.it08` | Decimals, Percents, and Proportion | `mixed` | Decimals as base-ten fractions, Percent as a multiplier, Ratio and proportion | ch00.it07, place value of whole numbers | A 20% rise followed by a 20% fall restores the original; 0.45 is greater than 0.5 because 45 is greater than 5 |
| `ch00.it09` | Powers, Grouping, and Order of Operations | `procedural` | Powers as repeated multiplication, Operation precedence, Grouping symbols and the fraction bar | ch00.it03 | −3² = 9; All multiplication is done before any division |

## Chapter 1: The Language of Algebra

An expression is a tree of operations, and every rewrite needs a named property that licenses it.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | Variables and Substitution | `conceptual` | Variable as an unspecified number, Substitution with parentheses, Expression versus equation | ch00.it09 | A letter labels an object, so 3a means three apples; Different letters must stand for different numbers |
| `ch01.it02` | Expression Trees: Terms and Factors | `conceptual` | Last operation names the expression, Terms are added parts, Factors are multiplied parts | ch01.it01 | Any matching symbol above and below a fraction bar cancels |
| `ch01.it03` | Properties That License Rearrangement | `mixed` | Commutative property, Associative property, Identities, Inverses | ch01.it02 | Subtraction and division can be reordered or regrouped freely; Commutative and associative mean the same thing |
| `ch01.it04` | The Distributive Property | `mixed` | Distribution as an area picture, Expanding, Factoring out a common factor | ch01.it03 | −(a − b) = −a − b; a(b + c) = ab + c |
| `ch01.it05` | Like Terms and the Justification Ledger | `procedural` | Coefficients and like terms, A reason written beside every line | ch01.it04 | 3x + 2 = 5x; x + x = x² |

## Chapter 2: Logic: What Makes a Step True

Justifying work requires knowing exactly what a statement claims and which direction an implication runs.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Statements, Quantifiers, and Counterexamples | `conceptual` | Statements and truth values, 'For all' and 'there exists', Counterexample | ch01.it05 | Several confirming examples prove a claim for all numbers; A counterexample is just an exception to a true rule |
| `ch02.it02` | Implication and Equivalence | `conceptual` | If-then implication, Converse and contrapositive, If and only if | ch02.it01 | A statement and its converse say the same thing |
| `ch02.it03` | Equality and Solution Sets | `conceptual` | Equality as a reversible, chainable relation, Solution set, Equivalent equations | ch02.it02 | The = sign means the answer comes next; = is assignment as in code, so x = x + 1 is a sensible equation |
| `ch02.it04` | Your First Direct Proofs | `mixed` | Definitions of even and odd, Arbitrary-element reasoning, Hypothesis-to-conclusion chain | ch02.it02, ch01.it05 | Checking examples counts as a proof; A proof may start by assuming its conclusion |

## Chapter 3: Linear Equations and Rearrangement

Solving replaces an equation with simpler equivalent ones until the target stands alone.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Moves That Preserve Solutions | `conceptual` | Same operation on both sides, Reversible versus irreversible moves, Hidden division by zero | ch02.it03 | Moving a term across and flipping its sign needs no justification; Dividing both sides by x is always safe |
| `ch03.it02` | Solving Linear Equations | `procedural` | Undoing operations from the outside in, Collecting the unknown on one side, Verification by substitution | ch03.it01, ch00.it06, ch00.it07 | Dividing one term instead of the whole side; An operation applied to only one side is acceptable |
| `ch03.it03` | One, None, or Every Number | `conceptual` | Conditional equation, Identity, Contradiction | ch03.it02 | 0 = 0 means x = 0; Every equation has exactly one solution |
| `ch03.it04` | Rearranging Formulas | `procedural` | Other letters as fixed numbers, Factoring out a repeated target, Nonzero-divisor conditions | ch03.it02 | The target may remain on both sides of the answer; (a + b)/a = b |
| `ch03.it05` | From Words to Equations | `mixed` | Naming the unknown with units, Translating relationships rather than word order, Reasonableness check | ch03.it02, ch00.it08 | 'Six students per professor' translates to 6S = P; A single keyword determines the operation |

## Chapter 4: Inequalities and Absolute Value

Inequalities describe sets of numbers, and every move must respect position on the number line.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Order and Inequality Moves | `conceptual` | Order as position, Order-preserving moves, Reversal under negative factors | ch03.it01 | Any negative number in sight flips the sign |
| `ch04.it02` | Linear Inequalities and Intervals | `procedural` | Solution sets as intervals, Interval and endpoint notation, 'And' versus 'or' conditions | ch04.it01, ch03.it02 | x < 2 or x > 5 can be written as 2 > x > 5; An inequality has a single answer |
| `ch04.it03` | Absolute Value as Distance | `mixed` | |x − a| as distance from a, Case analysis, Equivalent compound inequalities | ch04.it02 | |a + b| = |a| + |b| for all a and b; |x| < −3 has solutions if split into cases |

## Chapter 5: Graphs, Lines, and Systems

A graph is the picture of a solution set, so algebra and geometry can check each other.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | The Coordinate Plane and Graphs | `conceptual` | Ordered pairs, Graph as the set of all solutions, Intercepts | ch02.it03, ch03.it02 | A graph is a picture of the physical scene; Only the plotted points belong to the graph |
| `ch05.it02` | Similar Triangles | `conceptual` | Triangle angle sum, Similarity, Equal ratios of corresponding sides | ch00.it08, ch03.it02 | Similar shapes come from adding the same length to each side |
| `ch05.it03` | Slope as Rate of Change | `conceptual` | Output change per unit of input, Constant slope from similar triangles, Units of a rate | ch05.it01, ch05.it02 | Slope is the height of the line; Slope is run over rise |
| `ch05.it04` | Equations of Lines | `procedural` | Point-slope form, Slope-intercept and standard forms, Parallel and perpendicular lines | ch05.it03, ch03.it04 | In y = mx + b, b is the x-intercept; A vertical line has slope zero |
| `ch05.it05` | Systems: Substitution and Elimination | `procedural` | Simultaneous solution, Substitution, Elimination | ch05.it01, ch03.it02 | Finding one variable finishes the problem; The single combined equation is equivalent to the whole system |
| `ch05.it06` | Counting a System's Solutions | `conceptual` | Intersecting, parallel, and coincident lines, One, none, or infinitely many solutions | ch05.it04, ch05.it05, ch03.it03 | Every two lines meet exactly once |

## Chapter 6: Exponents and Radicals

Exponent rules are counting arguments, extended so that the same laws keep holding.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Exponent Laws from Counting Factors | `mixed` | Product law, Quotient law, Power of a power, Power of a product or quotient | ch00.it09, ch01.it02 | aᵐ · aⁿ = aᵐⁿ; (a + b)ⁿ = aⁿ + bⁿ |
| `ch06.it02` | Zero and Negative Exponents | `conceptual` | Zero exponent, Negative exponent as reciprocal | ch06.it01, ch00.it07 | A negative exponent makes the value negative; a⁰ = 0 |
| `ch06.it03` | Roots, Real Numbers, and Rational Exponents | `conceptual` | Principal and nth roots, Rational and irrational numbers, Rational exponents | ch06.it02, ch04.it03 | √9 = ±3; √(x²) = x for every x |
| `ch06.it04` | Simplifying Radicals | `procedural` | Roots of products and quotients, Extracting perfect powers, Rationalizing a denominator | ch06.it03, ch00.it04 | √(9 + 16) = 3 + 4 |

## Chapter 7: Polynomials and Factoring

Expanding and factoring are the distributive property run forward and backward.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Polynomial Anatomy and Addition | `mixed` | Degree and leading term, Adding and subtracting polynomials | ch01.it05, ch06.it01 | x² and x³ are like terms; Subtracting a polynomial negates only its first term |
| `ch07.it02` | Multiplying Polynomials | `procedural` | Term-by-term distribution, Square of a binomial, Difference of squares | ch07.it01 | (a + b)² = a² + b²; FOIL covers every polynomial product |
| `ch07.it03` | Factoring by Common Factors and Grouping | `procedural` | Factoring as reverse expansion, Greatest common factor extraction, Grouping | ch07.it02, ch00.it04 | Factoring out a whole term leaves 0 instead of 1 |
| `ch07.it04` | Factoring Quadratic Trinomials | `procedural` | Sum-product pattern, The ac method, Special-product recognition | ch07.it03 | Every quadratic factors over the integers; x² + 9 = (x + 3)² |
| `ch07.it05` | The Zero Product Property | `conceptual` | Zero product property, Solving by factoring, Cases joined by 'or' | ch07.it04, ch03.it01 | (x − 2)(x − 3) = 6 gives x − 2 = 6 or x − 3 = 6; Dividing x² = 5x by x keeps every solution |
| `ch07.it06` | Polynomial Division and the Factor Theorem | `mixed` | Long division with remainder, Remainder theorem, Factor theorem | ch07.it05, ch02.it02 | A root r corresponds to the factor (x + r) |

## Chapter 8: Rational Expressions

Fraction logic still applies to algebraic fractions, provided every denominator stays nonzero.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Simplifying Rational Expressions | `conceptual` | Excluded values, Cancelling factors, never terms | ch07.it05, ch00.it05 | (x + 3)/3 = x; A cancelled factor no longer restricts x |
| `ch08.it02` | Arithmetic with Rational Expressions | `procedural` | Algebraic products and quotients, Polynomial common denominators, Complex fractions | ch08.it01, ch00.it06, ch00.it07 | 1/x + 1/y = 1/(x + y) |
| `ch08.it03` | Rational Equations and Extraneous Solutions | `mixed` | Clearing denominators, Extraneous solutions | ch08.it02, ch03.it02 | Every value the algebra produces is a solution |

## Chapter 9: Quadratics and Nonlinear Equations

Harder equations are reduced to solvable cases while tracking whether each step is reversible.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch09.it01` | Completing the Square | `procedural` | Square-root property, Completing the square | ch07.it05, ch06.it03 | x² = 16 means only x = 4; A term may be added to one side alone |
| `ch09.it02` | Deriving the Quadratic Formula | `mixed` | General derivation of the formula, Discriminant, Line-parabola intersections | ch09.it01, ch06.it04, ch08.it02, ch05.it05 | Only the square-root part is divided by 2a; A negative discriminant signals an arithmetic mistake |
| `ch09.it03` | Radical and Hidden-Quadratic Equations | `procedural` | Irreversibility of squaring, Checking for extraneous roots, Substitution into quadratic form | ch07.it05, ch06.it03 | Squaring both sides preserves the solution set; A two-term side is squared term by term |
| `ch09.it04` | Sign Analysis for Nonlinear Inequalities | `procedural` | Critical points, Sign chart, Endpoint inclusion | ch07.it05, ch04.it02, ch08.it01 | x² > 4 means x > ±2; Multiplying by an expression of unknown sign keeps the direction |

## Chapter 10: Geometry You Will Reuse

A few geometric facts underpin distance, trigonometry, and calculus word problems.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch10.it01` | The Pythagorean Theorem and Its Converse | `mixed` | Area proof of the theorem, Converse of the theorem | ch05.it02, ch06.it03, ch07.it02 | a + b = c in a right triangle; The relation holds in every triangle |
| `ch10.it02` | Distance, Midpoint, and Circles | `mixed` | Distance formula, Midpoint formula, Circle equation | ch10.it01, ch05.it01, ch06.it04 | √(a² + b²) = a + b; (x − 2)² + (y + 1)² = 9 is centered at (−2, 1) |
| `ch10.it03` | Area, Circumference, and Volume | `factual` | Area formulas, Circumference and π, Volume formulas | ch05.it02, ch06.it01, ch03.it04 | Doubling every length doubles area and volume |

## Chapter 11: Functions

Functions are input-output rules that can be composed and sometimes reversed, and they are what calculus acts on.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch11.it01` | What Counts as a Function | `conceptual` | One output per input, Function notation, Formula, table, and graph views | ch05.it01, ch01.it01 | f(x) means f times x; f(a + b) = f(a) + f(b) |
| `ch11.it02` | Domain, Range, and Piecewise Rules | `mixed` | Natural domain, Range, Piecewise definitions | ch11.it01, ch06.it03, ch09.it04 | The domain is only the inputs that were plotted; A piecewise rule is several separate functions |
| `ch11.it03` | Transforming Graphs | `conceptual` | Parent graphs, Shifts, Reflections and stretches | ch11.it01, ch04.it03, ch06.it03 | f(x − 2) shifts the graph left; The order of transformations never matters |
| `ch11.it04` | Composing and Decomposing Functions | `mixed` | Composition order, Domain of a composite, Splitting into inner and outer layers | ch11.it02 | f(g(x)) = f(x) · g(x); f(g(x)) = g(f(x)) |
| `ch11.it05` | Inverse Functions | `conceptual` | One-to-one, Inverse as undoing, Domain restriction, Reflection in y = x | ch11.it04, ch03.it04 | f⁻¹(x) = 1/f(x); Every function has an inverse function |

## Chapter 12: Polynomial and Rational Behavior

A factored formula predicts the shape of a graph before any point is plotted.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch12.it01` | Quadratic Functions and Optimization | `mixed` | Vertex form, Maximum or minimum, Axis of symmetry | ch11.it03, ch09.it01, ch09.it02, ch10.it03 | (x + 3)² puts the vertex at x = 3 |
| `ch12.it02` | Polynomial Graphs | `conceptual` | Zeros and factors, Multiplicity, End behavior | ch11.it02, ch07.it06, ch09.it04 | The graph crosses the axis at every zero; The constant term controls end behavior |
| `ch12.it03` | Rational Function Graphs | `conceptual` | Vertical asymptotes, Holes, Horizontal asymptotes | ch12.it02, ch08.it01 | A graph can never cross a horizontal asymptote; Every excluded value gives a vertical asymptote |

## Chapter 13: Exponentials and Logarithms

Exponentials multiply by a constant factor per step, and logarithms count the steps.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch13.it01` | Exponential Growth and Decay | `conceptual` | Constant ratio versus constant difference, Initial value and growth factor, Doubling time and half-life | ch11.it01, ch06.it03, ch00.it08 | Exponential just means fast; 5% decay means multiplying by 0.05 each step |
| `ch13.it02` | Logarithms as Inverse Exponentials | `conceptual` | Logarithm as an exponent, Domain of a logarithm, Log graph as a reflection | ch13.it01, ch11.it05 | log is a quantity multiplied by x; The log of a negative number is a negative number |
| `ch13.it03` | Deriving the Log Laws | `mixed` | Log of a product, Log of a quotient, Log of a power, Change of base | ch13.it02, ch06.it01 | log(a + b) = log a + log b; (log x)² = 2 log x |
| `ch13.it04` | Solving Exponential and Log Equations | `procedural` | Matching bases, Taking logs of both sides, Domain check | ch13.it03, ch03.it02 | ln(2ˣ + 1) simplifies to x ln 2 |
| `ch13.it05` | The Number e and the Natural Log | `conceptual` | Compounding more often, e as a limiting growth factor, Natural logarithm | ch13.it04 | Compounding more often grows without bound |

## Chapter 14: Trigonometry for Calculus

Sine and cosine are coordinates of a point moving around a circle, which explains their signs and periodicity.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch14.it01` | Right-Triangle Ratios | `conceptual` | Sine, Cosine, Tangent | ch10.it01, ch05.it02 | sin(2θ) = 2 sin θ; Scaling a triangle changes its ratios |
| `ch14.it02` | Radians and the Unit Circle | `conceptual` | Radian measure, Unit-circle coordinates, Angles of any size and sign | ch14.it01, ch10.it02, ch10.it03, ch11.it01 | π radians is about 3.14 degrees; Sine exists only for acute angles |
| `ch14.it03` | Special and Reference Angles | `mixed` | 30-60-90 and 45-45-90 triangles, Reference angles, Quadrant signs | ch14.it02, ch06.it04 | sin(π/6 + π/3) = sin(π/6) + sin(π/3) |
| `ch14.it04` | Graphs of Trigonometric Functions | `conceptual` | Periodicity, Amplitude and midline, Period and phase shift, Tangent asymptotes | ch14.it02, ch11.it03 | sin(2x) has double the period of sin x; sin(2x − π) is shifted by π |
| `ch14.it05` | Core Identities | `mixed` | Pythagorean identity, Quotient and reciprocal identities, Angle-sum and double-angle formulas | ch14.it03, ch08.it02, ch02.it04 | sin²θ means sin(sin θ); An identity can be proved by assuming it and operating on both sides |
| `ch14.it06` | Inverse Trig and Trig Equations | `procedural` | Inverses on restricted domains, All solutions from symmetry and period | ch14.it04, ch14.it05, ch11.it05, ch07.it05 | sin⁻¹x = 1/sin x; A trig equation has only one solution |

## Chapter 15: Sequences, Sums, and Deeper Proof

Counting-number patterns supply calculus with sums and supply proof with induction.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch15.it01` | Sequences | `conceptual` | Sequence as a function on integers, Explicit rule, Recursive rule | ch11.it01, ch13.it01, ch05.it03 | The index n and the term aₙ are interchangeable |
| `ch15.it02` | Sigma Notation | `procedural` | Index and bounds, Index shifting, Linearity of sums | ch15.it01, ch01.it04 | Σaᵢbᵢ = (Σaᵢ)(Σbᵢ); A sum from 0 to n has n terms |
| `ch15.it03` | Arithmetic and Geometric Series | `mixed` | Pairing argument, Shift-and-subtract argument, Convergence when |r| < 1 | ch15.it02, ch08.it02, ch04.it03 | Infinitely many positive terms must sum to infinity |
| `ch15.it04` | Mathematical Induction | `conceptual` | Base case, Inductive hypothesis, Inductive step | ch15.it02, ch02.it04 | The hypothesis assumes the claim for every n; The base case is optional |
| `ch15.it05` | Contrapositive and Contradiction | `mixed` | Proof by contrapositive, Proof by contradiction | ch02.it04, ch06.it03 | Contradiction means assuming the converse; √2 is irrational because its decimal looks long |

## Chapter 16: Counting and Probability On-Ramp

Finite probability is careful counting of well-defined sets.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch16.it01` | Sets and Events | `conceptual` | Sets and membership, Union, intersection, and complement, Sample space and events | ch02.it02 | 'A or B' excludes outcomes in both |
| `ch16.it02` | Counting Ordered Choices | `procedural` | Multiplication principle, Factorial, Permutations | ch16.it01, ch00.it07 | Choices at successive steps are added |
| `ch16.it03` | Combinations and the Binomial Theorem | `mixed` | Combinations, Dividing out order, Binomial theorem | ch16.it02, ch07.it02, ch15.it02 | Order matters in every selection |
| `ch16.it04` | Probability from Counting | `conceptual` | Equally likely model, Complement rule, Addition rule | ch16.it03, ch00.it08 | All outcomes are equally likely by default; After a run of heads, tails is due |
| `ch16.it05` | Conditional Probability | `conceptual` | Conditioning as a smaller sample space, Multiplication rule, Independence, Bayes' rule | ch16.it04 | P(A|B) = P(B|A); Mutually exclusive events are independent |
| `ch16.it06` | Random Variables and Expected Value | `mixed` | Random variable, Expected value | ch16.it05, ch15.it02, ch11.it01 | Expected value is the most likely outcome; Expected value must be a possible outcome |

## Chapter 17: Calculus On-Ramp and Readiness

Calculus asks what happens as a change shrinks toward zero, using exactly the algebra built so far.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch17.it01` | The Difference Quotient | `procedural` | Average rate of change, Difference quotient, Conjugate multiplication | ch11.it04, ch05.it03, ch08.it02, ch06.it04, ch07.it02 | f(x + h) = f(x) + h; h cancels even when some term lacks it |
| `ch17.it02` | Limits as Approach | `conceptual` | Limits from tables and graphs, One-sided limits, Limit versus value, Continuity | ch12.it03, ch04.it03, ch11.it02 | The limit is f(a) by definition; A limit can never actually be reached |
| `ch17.it03` | Evaluating Limits with Algebra | `procedural` | Substitution when continuous, Indeterminate form 0/0, Rewrite before substituting | ch17.it01, ch17.it02 | 0/0 equals 0 or 1 |
| `ch17.it04` | From Secant to Tangent | `conceptual` | Instantaneous rate of change, Tangent slope as a limit, Derivative notation | ch17.it03 | Instantaneous rate means dividing by h = 0; A tangent line can meet a curve only once |
| `ch17.it05` | Accumulation and Area | `conceptual` | Rectangle sums, Refinement, Area as a limit | ch17.it02, ch15.it03, ch10.it03 | Area under a curve can only ever be approximate |
| `ch17.it06` | Capstone: Unaided Readiness | `mixed` | Choosing a method from structure, Self-verification without references | ch17.it04, ch17.it05, ch16.it06, ch14.it06, ch13.it05, ch15.it04, ch15.it05, ch05.it06, ch12.it01 | Following a worked solution means being able to produce it |
