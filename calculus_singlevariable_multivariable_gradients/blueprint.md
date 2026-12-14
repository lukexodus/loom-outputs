# Course Blueprint: Calculus — Single-Variable & Multivariable Gradients

- **Expertise Level:** `novice`
- **Learning Goal:** Derive derivatives, integrals, partial derivatives, gradients, and Jacobians from limits and accumulation, and apply the multivariable chain rule to optimization problems by hand — unaided.
- **Assumed Prerequisites:** Arithmetic with integers, fractions, and decimals, including order of operations, Plotting and reading points (x, y) on a Cartesian coordinate plane, Rearranging a single linear equation to isolate one unknown, The Pythagorean theorem for right triangles, Area of rectangles, triangles, and circles; volume of a box, Tracing a short input-to-output code snippet by hand (audit-level reading)
- **Detected Pre-Training Gaps:** Function notation, evaluating f at expressions such as f(x+h), domain and range, and graphs as point sets, Composition and decomposition of functions (inside-out evaluation, outer and inner functions), Multi-step algebra: expanding products and binomial powers, and testing identities with numbers and counterexamples, Factoring and completing the square, Algebra with fractions and radicals: common denominators, cancelling factors, conjugates, Solving beyond one linear equation: zero-product property, quadratics, and systems of two equations, Lines, slope as a rate, and secant lines (average rate of change), Exponent laws, inverse functions, and logarithms, Trigonometry from the unit circle: radians, sine and cosine, the Pythagorean identity, Absolute value as distance, inequalities, and interval notation, Summation (sigma) notation and closed-form sums, Vectors, the dot product, norms, and angles, Matrices as linear maps: matrix-vector products, matrix products as composition, rotations

## Learner Baseline

Target Expertise Level: novice
General Background: Computer Science student and software engineer with broad, mostly reading-level exposure across software engineering, computer systems, mathematics, natural sciences, economics, accounting, political science, history, and systems thinking. I have just started using constitutional Loom Weave; there may still be gaps in my foundations, so treat me as a novice in every domain and explicitly teach and reinforce prerequisites and fundamentals from first principles rather than assuming mastery.
Do NOT Assume (teach from scratch if needed): Mastery of any domain's foundations or prerequisites — reinforce fundamentals explicitly even if I have encountered the domain before, Syntax-level code recall — I audit code but cannot write it unaided; make me produce it, never assume it, Manual derivation of formulas, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production
Domain [Calculus | novice]: known=none specified (Prior exposure only; treat as novice and reinforce foundations from first principles.)

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Functions as input-output rules: notation, domain, range, graphs"]
    ch00_it02["ch00.it02: Composition and decomposition: building and splitting function pipelines"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Expanding products and binomial powers, and testing algebra with numbers"]
    ch00_it01 --> ch00_it03
    ch00_it04["ch00.it04: Factoring and completing the square"]
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: Fractions and radicals with variables: common denominators, cancellation, conjugates"]
    ch00_it04 --> ch00_it05
    ch00_it06["ch00.it06: Solving equations: the zero-product property and systems of two equations"]
    ch00_it04 --> ch00_it06
    ch00_it07["ch00.it07: Lines, slope, and secant lines: average rate of change"]
    ch00_it01 --> ch00_it07
    ch00_it08["ch00.it08: Exponent laws, inverse functions, and logarithms"]
    ch00_it02 --> ch00_it08
    ch00_it05 --> ch00_it08
    ch00_it09["ch00.it09: Trigonometry from the unit circle: radians, sine, cosine, Pythagorean identity"]
    ch00_it01 --> ch00_it09
    ch00_it10["ch00.it10: Absolute value, distance, and inequalities"]
    ch00_it01 --> ch00_it10
    ch00_it11["ch00.it11: Summation notation and closed-form sums"]
    ch00_it03 --> ch00_it11
    ch00_it12["ch00.it12: Vectors, the dot product, norm, and angle"]
    ch00_it09 --> ch00_it12
    ch00_it03 --> ch00_it12
    ch00_it13["ch00.it13: Matrices as linear maps: composition, products, and rotations"]
    ch00_it12 --> ch00_it13
    ch00_it02 --> ch00_it13
    ch00_it09 --> ch00_it13
    ch01_it01["ch01.it01: The speedometer problem: average rate over a shrinking interval"]
    ch00_it01 --> ch01_it01
    ch00_it03 --> ch01_it01
    ch00_it07 --> ch01_it01
    ch01_it02["ch01.it02: Computing limits by algebra: substitution, factor-and-cancel, conjugates"]
    ch01_it01 --> ch01_it02
    ch00_it04 --> ch01_it02
    ch00_it05 --> ch01_it02
    ch01_it03["ch01.it03: The closeness game: the epsilon-delta definition of a limit"]
    ch01_it02 --> ch01_it03
    ch00_it10 --> ch01_it03
    ch01_it04["ch01.it04: Limit laws, one-sided limits, and limits at infinity"]
    ch01_it02 --> ch01_it04
    ch01_it03 --> ch01_it04
    ch01_it05["ch01.it05: Continuity: when the limit equals the value"]
    ch01_it04 --> ch01_it05
    ch02_it01["ch02.it01: The derivative at a point: the limit of secant slopes"]
    ch01_it01 --> ch02_it01
    ch01_it02 --> ch02_it01
    ch00_it07 --> ch02_it01
    ch02_it02["ch02.it02: The derivative as a function: notation, power rule, and linearity"]
    ch02_it01 --> ch02_it02
    ch01_it04 --> ch02_it02
    ch00_it03 --> ch02_it02
    ch02_it03["ch02.it03: Local linearity: the derivative as the best linear approximation"]
    ch02_it02 --> ch02_it03
    ch02_it04["ch02.it04: When derivatives fail: continuity, corners, cusps, vertical tangents"]
    ch02_it03 --> ch02_it04
    ch01_it05 --> ch02_it04
    ch03_it01["ch03.it01: The product rule from rectangles and limits"]
    ch02_it02 --> ch03_it01
    ch02_it04 --> ch03_it01
    ch03_it02["ch03.it02: The reciprocal and quotient rules"]
    ch03_it01 --> ch03_it02
    ch00_it05 --> ch03_it02
    ch03_it03["ch03.it03: The chain rule: composing local linear approximations"]
    ch00_it02 --> ch03_it03
    ch02_it02 --> ch03_it03
    ch02_it03 --> ch03_it03
    ch03_it04["ch03.it04: Exponentials and logarithms: defining e, then differentiating e^x, ln x, a^x"]
    ch00_it08 --> ch03_it04
    ch02_it01 --> ch03_it04
    ch03_it03 --> ch03_it04
    ch03_it05["ch03.it05: The squeeze theorem and the limit sin(θ)/θ → 1"]
    ch00_it09 --> ch03_it05
    ch01_it04 --> ch03_it05
    ch03_it06["ch03.it06: Derivatives of sine, cosine, and tangent from limits"]
    ch03_it02 --> ch03_it06
    ch03_it03 --> ch03_it06
    ch03_it05 --> ch03_it06
    ch00_it13 --> ch03_it06
    ch04_it01["ch04.it01: Critical points and the shape of a graph"]
    ch02_it03 --> ch04_it01
    ch02_it04 --> ch04_it01
    ch04_it02["ch04.it02: Curvature and quadratic approximation: the second-derivative test"]
    ch04_it01 --> ch04_it02
    ch02_it03 --> ch04_it02
    ch04_it03["ch04.it03: Implicit differentiation and related rates"]
    ch03_it03 --> ch04_it03
    ch02_it02 --> ch04_it03
    ch04_it04["ch04.it04: Optimization by modeling: objective, constraint, and endpoints"]
    ch04_it01 --> ch04_it04
    ch04_it02 --> ch04_it04
    ch01_it05 --> ch04_it04
    ch00_it06 --> ch04_it04
    ch05_it01["ch05.it01: Accumulation from rates: distance from speed and area under a rate graph"]
    ch01_it01 --> ch05_it01
    ch00_it07 --> ch05_it01
    ch05_it02["ch05.it02: Riemann sums and the definite integral as a limit"]
    ch05_it01 --> ch05_it02
    ch00_it11 --> ch05_it02
    ch01_it04 --> ch05_it02
    ch05_it03["ch05.it03: Properties of the integral: signed area, additivity, linearity, bounds"]
    ch05_it02 --> ch05_it03
    ch05_it04["ch05.it04: The Fundamental Theorem, part 1: the derivative of accumulated area"]
    ch05_it03 --> ch05_it04
    ch02_it01 --> ch05_it04
    ch01_it05 --> ch05_it04
    ch03_it03 --> ch05_it04
    ch05_it05["ch05.it05: The Fundamental Theorem, part 2: antiderivatives and evaluating integrals"]
    ch05_it04 --> ch05_it05
    ch02_it02 --> ch05_it05
    ch03_it04 --> ch05_it05
    ch03_it06 --> ch05_it05
    ch05_it06["ch05.it06: Substitution: the chain rule run backward"]
    ch05_it05 --> ch05_it06
    ch03_it03 --> ch05_it06
    ch06_it01["ch06.it01: Functions of two variables: surfaces, level curves, and slices"]
    ch00_it01 --> ch06_it01
    ch00_it07 --> ch06_it01
    ch06_it02["ch06.it02: Partial derivatives from the limit definition"]
    ch06_it01 --> ch06_it02
    ch02_it01 --> ch06_it02
    ch02_it02 --> ch06_it02
    ch06_it03["ch06.it03: Higher-order partials, mixed partials, and many variables"]
    ch06_it02 --> ch06_it03
    ch01_it05 --> ch06_it03
    ch07_it01["ch07.it01: Linear approximation in two variables: the tangent plane"]
    ch06_it02 --> ch07_it01
    ch02_it03 --> ch07_it01
    ch01_it05 --> ch07_it01
    ch07_it02["ch07.it02: The gradient and the directional derivative"]
    ch07_it01 --> ch07_it02
    ch00_it12 --> ch07_it02
    ch07_it03["ch07.it03: Steepest ascent: why the gradient points uphill"]
    ch07_it02 --> ch07_it03
    ch07_it04["ch07.it04: Gradients and level sets: perpendicularity and contour spacing"]
    ch07_it03 --> ch07_it04
    ch06_it01 --> ch07_it04
    ch08_it01["ch08.it01: The chain rule along a path: d/dt f(x(t), y(t))"]
    ch07_it02 --> ch08_it01
    ch03_it03 --> ch08_it01
    ch08_it02["ch08.it02: Vectors of functions and the Jacobian matrix"]
    ch08_it01 --> ch08_it02
    ch00_it13 --> ch08_it02
    ch08_it03["ch08.it03: The multivariable chain rule: Jacobians multiply"]
    ch08_it01 --> ch08_it03
    ch08_it02 --> ch08_it03
    ch00_it13 --> ch08_it03
    ch09_it01["ch09.it01: Critical points and the Hessian test for two variables"]
    ch04_it02 --> ch09_it01
    ch06_it03 --> ch09_it01
    ch07_it02 --> ch09_it01
    ch08_it01 --> ch09_it01
    ch00_it04 --> ch09_it01
    ch00_it06 --> ch09_it01
    ch09_it02["ch09.it02: Constrained optimization: the chain rule along a constraint gives Lagrange's condition"]
    ch04_it04 --> ch09_it02
    ch07_it04 --> ch09_it02
    ch08_it01 --> ch09_it02
    ch00_it06 --> ch09_it02
    ch09_it03["ch09.it03: Gradient descent by hand: update rule, step size, and divergence"]
    ch07_it03 --> ch09_it03
    ch09_it01 --> ch09_it03
    ch01_it04 --> ch09_it03
    ch09_it04["ch09.it04: Backpropagation by hand: the Jacobian chain rule on a tiny computational graph"]
    ch08_it03 --> ch09_it04
    ch03_it02 --> ch09_it04
    ch03_it04 --> ch09_it04
    ch09_it05["ch09.it05: Physics bridge: force as negative gradient, power by the chain rule, equilibria as critical points"]
    ch08_it01 --> ch09_it05
    ch09_it01 --> ch09_it05
    ch05_it05 --> ch09_it05
    ch09_it06["ch09.it06: Capstone: derive, optimize, and verify a multivariable problem unaided"]
    ch09_it02 --> ch09_it06
    ch09_it03 --> ch09_it06
    ch09_it04 --> ch09_it06
    ch09_it05 --> ch09_it06
```

## Chapter 0: Pre-training: the algebra, functions, trigonometry, summation, vectors, and matrices calculus silently assumes *(Pre-Training)*

Rebuild every pre-calculus skill the later derivations lean on, through worked traces and unaided drills, so no later step rests on an unexplained manipulation.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Functions as input-output rules: notation, domain, range, graphs | `mixed` | Function as a rule giving exactly one output per input, written f(x), Domain and range: where the rule works and what it can produce, Graph as the set of points (x, f(x)) | Arithmetic with integers, fractions, and decimals, including order of operations, Plotting and reading points (x, y) on a Cartesian coordinate plane, Tracing a short input-to-output code snippet by hand (audit-level reading) | f(x+h) means f(x) + h; Every equation relating x and y defines y as a function of x |
| `ch00.it02` | Composition and decomposition: building and splitting function pipelines | `mixed` | Composition (f∘g)(x) = f(g(x)), evaluated inside-out, Decomposing a formula into an inner and an outer function, Order matters: f∘g and g∘f usually differ | ch00.it01 | f(g(x)) is the product f(x)·g(x); f(g(x)) = g(f(x)) |
| `ch00.it03` | Expanding products and binomial powers, and testing algebra with numbers | `procedural` | Distributive law: expanding (a+b)(c+d) term by term, Binomial expansions (a+b)^2, (a+b)^3 and the leading pattern of (a+b)^n, Substitution check: testing an identity with numbers, refuting a false one with a counterexample | ch00.it01, Arithmetic with integers, fractions, and decimals, including order of operations | (a+b)^2 = a^2 + b^2; Checking one numeric example proves an identity for all values |
| `ch00.it04` | Factoring and completing the square | `procedural` | Common factors and the difference of squares, Factoring quadratics by reversing expansion, Completing the square, which yields the quadratic formula and the discriminant | ch00.it03 | x^2 - 9 = (x - 3)^2; x^2 + 9 factors over the real numbers as (x + 3)(x - 3) |
| `ch00.it05` | Fractions and radicals with variables: common denominators, cancellation, conjugates | `procedural` | Combining fractions over a common denominator and simplifying complex fractions, Cancel common factors, never common terms, Conjugate multiplication to remove a radical from a numerator or denominator | ch00.it04 | (x+3)/3 = x + 1 (cancelling a term); sqrt(a+b) = sqrt(a) + sqrt(b) |
| `ch00.it06` | Solving equations: the zero-product property and systems of two equations | `procedural` | Zero-product property: a·b = 0 means a = 0 or b = 0 (solving by factoring or the quadratic formula), Substitution: solve one equation for a variable, then substitute into the other, Elimination, and checking every candidate in all original equations | ch00.it04, Rearranging a single linear equation to isolate one unknown | Dividing both sides of x^2 = 3x by x is harmless; A solution of one equation in a system is a solution of the system |
| `ch00.it07` | Lines, slope, and secant lines: average rate of change | `mixed` | Slope as rise over run, Δy/Δx, with units (meters per second), Point-slope form of a line, Secant line through two points of a curve as the average rate of change over an interval | ch00.it01, Plotting and reading points (x, y) on a Cartesian coordinate plane, Rearranging a single linear equation to isolate one unknown | Slope is y/x rather than the ratio of changes Δy/Δx; The average rate over an interval equals the rate at every moment inside it |
| `ch00.it08` | Exponent laws, inverse functions, and logarithms | `mixed` | Exponent laws, including negative and fractional exponents, and the exponential function a^x, Inverse function as an undo-pipeline: f(f^-1(y)) = y, Logarithm as the inverse of an exponential, with the product and power laws | ch00.it02, ch00.it05 | a^m · a^n = a^(mn); log(a + b) = log(a) + log(b) |
| `ch00.it09` | Trigonometry from the unit circle: radians, sine, cosine, Pythagorean identity | `mixed` | Radian measure as arc length on the unit circle, with sector area θ/2, cos θ and sin θ as the (x, y) coordinates of a point on the unit circle, Pythagorean identity sin^2 θ + cos^2 θ = 1, Exact values at 0, π/6, π/4, π/3, π/2 from special triangles | ch00.it01, Plotting and reading points (x, y) on a Cartesian coordinate plane, The Pythagorean theorem for right triangles | sin(a + b) = sin a + sin b; Radians are just another unit like degrees, so any formula survives changing the angle unit |
| `ch00.it10` | Absolute value, distance, and inequalities | `mixed` | Absolute value |a - b| as the distance between numbers; |x - a| < δ means a - δ < x < a + δ, Solving linear inequalities (flip the direction when multiplying by a negative) and interval notation, Triangle inequality |a + b| ≤ |a| + |b| and the tolerance budget it enables | ch00.it01, Rearranging a single linear equation to isolate one unknown | |a + b| = |a| + |b|; Multiplying both sides of an inequality by a negative number keeps its direction |
| `ch00.it11` | Summation notation and closed-form sums | `mixed` | Sigma notation as a compact loop over an index, with linearity (pull out constants, split sums), Sum of the first n integers, n(n+1)/2, by pairing, Sum of squares, n(n+1)(2n+1)/6, by telescoping (k+1)^3 - k^3 | ch00.it03, Arithmetic with integers, fractions, and decimals, including order of operations | Σk^2 = (Σk)^2; A sum from k = 0 to n has n terms |
| `ch00.it12` | Vectors, the dot product, norm, and angle | `mixed` | Vectors as ordered lists and as arrows, with addition and scaling, Dot product u·v = Σ u_i v_i, norm |u| = sqrt(u·u), and unit vectors, Angle formula u·v = |u||v|cos θ, derived from the law of cosines | ch00.it09, ch00.it03, The Pythagorean theorem for right triangles | The dot product of two vectors is a vector; u·v = 0 only when u or v is the zero vector |
| `ch00.it13` | Matrices as linear maps: composition, products, and rotations | `mixed` | Matrix-vector product as a linear map (each row dots the input vector), Matrix product as composition of maps; shapes (m×k)(k×n) = m×n, Rotation matrices, and the angle-addition identities derived by composing rotations | ch00.it12, ch00.it02, ch00.it09 | AB = BA for matrices; A matrix product multiplies entries position by position |

## Chapter 1: Limits: from average change to instantaneous change

Replace the impossible zero-length interval with a limit: the value a quotient settles toward as the interval shrinks.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | The speedometer problem: average rate over a shrinking interval | `conceptual` | Average rate over [t, t+h] for s(t) = t^2, computed in a table with h = 1, 0.1, 0.01, 0.001, Limit as the value a quantity settles toward, not its value at h = 0, 0/0 as a signal to simplify first, not an answer | ch00.it01, ch00.it03, ch00.it07 | Instantaneous speed is undefined because no time elapses; The limit is the value obtained by plugging in h = 0 |
| `ch01.it02` | Computing limits by algebra: substitution, factor-and-cancel, conjugates | `procedural` | Direct substitution when the expression is well-behaved at the point, Factor-and-cancel to resolve 0/0; the limit ignores the point itself, Conjugate multiplication for radicals and simplification of complex fractions | ch01.it01, ch00.it04, ch00.it05 | 0/0 means the limit does not exist; In (x^2 - 4)/(x - 2) you may cancel the x^2 against the x |
| `ch01.it03` | The closeness game: the epsilon-delta definition of a limit | `conceptual` | Limit as a challenge-response game: for every tolerance ε there is a closeness δ, Why 0 < |x - a| < δ excludes x = a, A full ε-δ proof for a linear function | ch01.it02, ch00.it10 | δ is one fixed small number that works for every ε; The definition tells you what the limit is |
| `ch01.it04` | Limit laws, one-sided limits, and limits at infinity | `mixed` | Limit laws (sum, product, quotient), justified by an error budget, with the nonzero-denominator condition, One-sided limits; a two-sided limit exists only if both sides agree, Limits as n → ∞: 1/n → 0, and r^n → 0 when |r| < 1 | ch01.it02, ch01.it03 | If the left-hand limit exists, the limit exists; Infinity is a number you can plug in (∞/∞ = 1) |
| `ch01.it05` | Continuity: when the limit equals the value | `conceptual` | Continuity at a point: f(a) exists, the limit exists, and they are equal, Removable, jump, and infinite discontinuities, Sums, products, quotients, and compositions of continuous functions are continuous where defined | ch01.it04 | If the limit exists at a, f is continuous at a; 1/x is a discontinuous function |

## Chapter 2: The derivative from first principles

Define the derivative as the limit of secant slopes and read it as the best local linear approximation that every later chapter generalizes.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | The derivative at a point: the limit of secant slopes | `mixed` | Difference quotient (f(a+h) - f(a))/h as the slope of a secant line, f'(a) as the limit of the difference quotient, derived by hand for x^2, 1/x, and sqrt(x), Tangent line as the limit of secants; derivative as instantaneous rate with units | ch01.it01, ch01.it02, ch00.it07 | A tangent line meets the curve at exactly one point and never crosses it; The difference quotient at a small h already is the derivative |
| `ch02.it02` | The derivative as a function: notation, power rule, and linearity | `procedural` | Derivative function f'(x) and notation f', dy/dx, d/dx, Power rule d/dx x^n = n·x^(n-1) derived by binomial expansion for positive integers, Linearity: constant-multiple and sum rules from the limit laws | ch02.it01, ch01.it04, ch00.it03 | d/dx 5 = 5; The power rule applies to 2^x because it contains a power |
| `ch02.it03` | Local linearity: the derivative as the best linear approximation | `conceptual` | Linear approximation f(a+h) ≈ f(a) + f'(a)h, Error that shrinks faster than h (exactly h^2 for x^2); 'differentiable' means locally linear, Differentials dy ≈ f'(x)dx as bookkeeping for small changes | ch02.it02 | The tangent-line estimate is as accurate far from a as near a; Halving h halves the approximation error |
| `ch02.it04` | When derivatives fail: continuity, corners, cusps, vertical tangents | `conceptual` | Differentiable implies continuous, derived by multiplying the quotient by h, Failure modes: corner (|x|), cusp, vertical tangent (x^(1/3)), jump, One-sided derivatives and the zoom-in test for local linearity | ch02.it03, ch01.it05 | Every continuous function is differentiable; A graph with no visible corners must be differentiable everywhere |

## Chapter 3: Differentiation rules and the chain rule

Derive each rule from the limit or from local linearity so the derivative of any composite formula can be produced unaided.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | The product rule from rectangles and limits | `mixed` | Product rule (fg)' = f'g + fg', Derivation by adding and subtracting f(x+h)g(x), and by a rectangle whose sides change, Why the corner term Δf·Δg vanishes in the limit | ch02.it02, ch02.it04 | (fg)' = f'g'; The tiny corner rectangle Δf·Δg survives in the derivative |
| `ch03.it02` | The reciprocal and quotient rules | `procedural` | Reciprocal rule (1/g)' = -g'/g^2 derived from the difference quotient, Quotient rule (f/g)' = (f'g - fg')/g^2 from f·(1/g), Domain caveat: valid only where g(x) ≠ 0 | ch03.it01, ch00.it05 | (f/g)' = f'/g'; The numerator can be written f·g' - f'·g |
| `ch03.it03` | The chain rule: composing local linear approximations | `mixed` | (f∘g)'(x) = f'(g(x))·g'(x): rates multiply along a pipeline, Derivation by feeding the inner linear approximation into the outer, with the repair for Δu = 0, Outer-inner bookkeeping with each layer labeled | ch00.it02, ch02.it02, ch02.it03 | (f∘g)'(x) = f'(x)·g'(x); d/dx (3x+1)^5 = 5(3x+1)^4 |
| `ch03.it04` | Exponentials and logarithms: defining e, then differentiating e^x, ln x, a^x | `mixed` | The constant e as the base where (e^h - 1)/h → 1, located by a numeric experiment, d/dx e^x = e^x, and d/dx a^x = a^x·ln a via a^x = e^(x ln a), d/dx ln x = 1/x by differentiating e^(ln x) = x with the chain rule | ch00.it08, ch02.it01, ch03.it03 | d/dx e^x = x·e^(x-1); d/dx ln(g(x)) = 1/g(x) |
| `ch03.it05` | The squeeze theorem and the limit sin(θ)/θ → 1 | `mixed` | Squeeze theorem: a function trapped between two functions with the same limit shares it, Area comparison on the unit circle: sin θ < θ < tan θ for 0 < θ < π/2, lim sin θ/θ = 1 and lim (cos θ - 1)/θ = 0 as θ → 0 | ch00.it09, ch01.it04 | sin θ/θ → 0 because the numerator → 0; The limit is still 1 when θ is measured in degrees |
| `ch03.it06` | Derivatives of sine, cosine, and tangent from limits | `mixed` | d/dx sin x = cos x via the angle-addition identity and the two trig limits, d/dx cos x = -sin x, and tan x via the quotient rule, Chain rule with trig layers, such as d/dx sin(3x^2) | ch03.it02, ch03.it03, ch03.it05, ch00.it13 | d/dx cos x = +sin x; d/dx sin(3x) = cos(3x) |

## Chapter 4: Using derivatives: shape, implicit relations, and one-variable optimization

Turn derivative values into decisions about where a function rises, bends, and attains extremes under constraints.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Critical points and the shape of a graph | `mixed` | The sign of f' gives local increase or decrease, from the difference quotient, Fermat's theorem: an interior local extremum forces f'(c) = 0 (or f' undefined), Critical points, and why f' = 0 alone is not enough (x^3) | ch02.it03, ch02.it04 | f'(c) = 0 guarantees a local max or min; Every maximum occurs where f' = 0 |
| `ch04.it02` | Curvature and quadratic approximation: the second-derivative test | `mixed` | Second derivative as the rate of change of slope (concavity), Quadratic approximation f(a+h) ≈ f(a) + f'(a)h + (1/2)f''(a)h^2 by matching value, slope, and curvature, Second-derivative test, and why f'' = 0 is inconclusive (x^3 versus x^4) | ch04.it01, ch02.it03 | f'' > 0 means f is increasing; f'' = 0 means an inflection point |
| `ch04.it03` | Implicit differentiation and related rates | `procedural` | Differentiate both sides of F(x, y) = c, treating y as an unknown function of x, Solve for dy/dx to get the slope of a curve that is not a function graph, Related rates: differentiate every quantity with respect to time using the chain rule | ch03.it03, ch02.it02 | d/dx (y^2) = 2y; Plug in the instantaneous values before differentiating a related-rates relation |
| `ch04.it04` | Optimization by modeling: objective, constraint, and endpoints | `procedural` | Objective and constraint: translate a word problem into f(x, y) and g(x, y) = c, Eliminate the constraint to get a one-variable objective with its domain, Closed-interval method: compare critical points and endpoints | ch04.it01, ch04.it02, ch01.it05, ch00.it06 | The first critical point found is the optimum without checking endpoints; Differentiating with the second variable held constant is fine even though the constraint ties it to the first |

## Chapter 5: Accumulation: the integral and the Fundamental Theorem of Calculus

Build the integral as a limit of accumulating small contributions, then show that accumulation and rate of change are inverse operations.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Accumulation from rates: distance from speed and area under a rate graph | `conceptual` | Accumulation = rate × time when the rate is constant, Area under a rate graph as accumulated quantity, with units (m/s × s = m), Approximating a varying rate by constant-rate slices (left, right, midpoint) | ch01.it01, ch00.it07, Area of rectangles, triangles, and circles; volume of a box | The area under a velocity graph is the area of the region the object moves through; A left-endpoint sum always underestimates |
| `ch05.it02` | Riemann sums and the definite integral as a limit | `mixed` | Riemann sum Σ f(x_i)Δx with Δx = (b - a)/n, Definite integral as the limit of Riemann sums as n → ∞, Computing the integral of x^2 from 0 to b from the definition, using the sum-of-squares formula | ch05.it01, ch00.it11, ch01.it04 | Left and right endpoint sums converge to different values; A very large finite n gives the exact integral |
| `ch05.it03` | Properties of the integral: signed area, additivity, linearity, bounds | `mixed` | Signed (net) area versus total area; swapping limits flips the sign, Additivity over intervals and linearity of the integral, Bounds m(b - a) ≤ integral ≤ M(b - a) and average value | ch05.it02 | The integral of f·g equals the integral of f times the integral of g; An integral cannot be negative because area is never negative |
| `ch05.it04` | The Fundamental Theorem, part 1: the derivative of accumulated area | `mixed` | Accumulation function A(x), the integral of f(t) from a to x, A'(x) = f(x): the sliver over [x, x+h] is about f(x)·h, squeezed by continuity, Variable upper limit with the chain rule: d/dx of the integral up to g(x) is f(g(x))·g'(x) | ch05.it03, ch02.it01, ch01.it05, ch03.it03 | d/dx of the integral of f from a to x equals f(x) - f(a); d/dx of the integral of f from 0 to x^2 equals f(x^2) |
| `ch05.it05` | The Fundamental Theorem, part 2: antiderivatives and evaluating integrals | `mixed` | Antiderivative F with F' = f; any two differ by a constant C, Evaluation theorem: integral from a to b of f = F(b) - F(a), derived from A(x) = F(x) + C, Reversing the derivative table: x^n (n ≠ -1), e^x, 1/x giving ln|x|, sin, cos | ch05.it04, ch02.it02, ch03.it04, ch03.it06 | The integral of x^n is x^(n+1)/(n+1) for every n, including -1; The constant C can always be dropped |
| `ch05.it06` | Substitution: the chain rule run backward | `procedural` | Spot an inner function u(x) whose derivative appears as a factor, du = u'(x)dx bookkeeping justified by the chain rule, Definite integrals: change the limits to u-values | ch05.it05, ch03.it03 | Any inner function works as u even when its derivative is absent; After substituting in a definite integral, keep the original x-limits |

## Chapter 6: Functions of several variables and partial derivatives

Extend 'rate of change' to many inputs by freezing all but one and reusing the single-variable limit.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Functions of two variables: surfaces, level curves, and slices | `conceptual` | z = f(x, y) as a height surface over the plane, Level curves f(x, y) = c as contour lines; contour spacing shows steepness, Slices: freezing one variable gives a one-variable function | ch00.it01, ch00.it07 | Level curves are paths that climb the surface; Closer contour lines mean flatter terrain |
| `ch06.it02` | Partial derivatives from the limit definition | `mixed` | ∂f/∂x = lim [f(x+h, y) - f(x, y)]/h: vary one input, freeze the rest, Computing partials by treating other variables as constants, checked against the limit first, Geometric meaning: slope of a cross-section along an axis | ch06.it01, ch02.it01, ch02.it02 | Other variables are set to zero when taking ∂/∂x; If both partials exist at a point, f is continuous there and has a tangent plane |
| `ch06.it03` | Higher-order partials, mixed partials, and many variables | `mixed` | Second partials f_xx, f_xy, f_yx, f_yy and the order-of-differentiation notation, Equality of mixed partials when second partials are continuous, checked by hand, Partials in n variables: ∂/∂x_i and a parameter vector w = (w_1, ..., w_n) | ch06.it02, ch01.it05 | f_xy and f_yx are equal for every function; ∂²f/∂x∂y means differentiate with respect to x first |

## Chapter 7: Gradients, directional derivatives, and tangent planes

Show that a differentiable multivariable function is locally a linear function of the step and that the gradient is the vector encoding it.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Linear approximation in two variables: the tangent plane | `mixed` | f(a+h, b+k) ≈ f(a, b) + f_x·h + f_y·k, from two single-variable linearizations, Tangent plane z = f(a, b) + f_x(x - a) + f_y(y - b); a tangent hyperplane in n variables, Differentiable means the error shrinks faster than the step length; continuous partials suffice | ch06.it02, ch02.it03, ch01.it05 | Having ∂f/∂x and ∂f/∂y at a point guarantees a tangent plane; The tangent plane is accurate far from the point of tangency |
| `ch07.it02` | The gradient and the directional derivative | `mixed` | Gradient ∇f as the vector of partial derivatives, Directional derivative D_u f = lim [f(p + t·u) - f(p)]/t for a unit vector u, D_u f = ∇f · u, derived from the linear approximation | ch07.it01, ch00.it12 | Any direction vector works without normalizing it; The gradient lives in graph space rather than in the input plane |
| `ch07.it03` | Steepest ascent: why the gradient points uphill | `conceptual` | D_u f = |∇f| cos θ, so the rate depends on the angle between u and ∇f, Steepest ascent direction ∇f/|∇f| at rate |∇f|; steepest descent is -∇f, Zero first-order change perpendicular to ∇f; ∇f = 0 means no preferred direction | ch07.it02 | The gradient points toward the global maximum; The steepest rate of ascent equals the larger partial derivative |
| `ch07.it04` | Gradients and level sets: perpendicularity and contour spacing | `mixed` | ∇f is perpendicular to the level curve, derived from zero first-order change along it, Normal vector of a level curve or surface gives its tangent line or plane, Closer contours mean larger |∇f| | ch07.it03, ch06.it01 | The gradient is tangent to the level curve; Level curves of different heights can cross |

## Chapter 8: Jacobians and the multivariable chain rule

Compose local linear maps: the derivative of a composition is the product of derivatives, now as a product of Jacobian matrices.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | The chain rule along a path: d/dt f(x(t), y(t)) | `mixed` | Path r(t) = (x(t), y(t)) and its velocity r'(t), d/dt f(r(t)) = ∇f(r(t)) · r'(t), derived from the linear approximation, Total derivative df/dt versus partial derivative ∂f/∂t when f also depends on t explicitly | ch07.it02, ch03.it03 | Only one term matters: df/dt = f_x·x'(t); ∂f/∂t and df/dt are the same thing |
| `ch08.it02` | Vectors of functions and the Jacobian matrix | `mixed` | Maps F from n inputs to m outputs (polar to Cartesian, a neural-network layer), Jacobian J_ij = ∂F_i/∂x_j: rows are component gradients, columns are input partials, Local linear approximation F(x + h) ≈ F(x) + J(x)h, and det J as the local area scale factor (|det J| = r for polar) | ch08.it01, ch00.it13 | Any arrangement of the partials is an equally valid Jacobian; The Jacobian determinant gives exact area scaling for large regions |
| `ch08.it03` | The multivariable chain rule: Jacobians multiply | `procedural` | For F = G∘H, J_F(x) = J_G(H(x)) · J_H(x), derived by composing linear approximations, Matrix shapes track dependencies; tree diagram: multiply along paths, add across paths, Worked case: ∂f/∂r and ∂f/∂θ for f(r cos θ, r sin θ) | ch08.it01, ch08.it02, ch00.it13 | ∂f/∂r = (∂f/∂x)(∂x/∂r), cancelling ∂x and ignoring the y path; Jacobians can be multiplied in either order |

## Chapter 9: Multivariable optimization and the bridge to Physics 02 and Machine Learning

Use gradients, Hessians, and the chain rule to locate, classify, and reach optima, and recognize the same machinery in force fields and neural-network training.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch09.it01` | Critical points and the Hessian test for two variables | `mixed` | Critical point ∇f = 0, from Fermat's argument along every line through the point, Second-order approximation f(p+h) ≈ f(p) + ∇f · h + (1/2)hᵀHh, Classification by f_xx and D = f_xx·f_yy - f_xy^2, derived by completing the square; D = 0 is inconclusive | ch04.it02, ch06.it03, ch07.it02, ch08.it01, ch00.it04, ch00.it06 | A zero gradient implies a minimum or maximum; A minimum along both the x-slice and the y-slice means a local minimum |
| `ch09.it02` | Constrained optimization: the chain rule along a constraint gives Lagrange's condition | `mixed` | Constraint curve g(x, y) = c as a path; an optimum means d/dt f(r(t)) = 0, ∇f = λ∇g, since both are normal to the constraint curve, Solving {∇f = λ∇g, g = c} by hand and cross-checking by substitution | ch04.it04, ch07.it04, ch08.it01, ch00.it06 | At a constrained optimum ∇f must be zero; Lagrange multipliers always find the global optimum |
| `ch09.it03` | Gradient descent by hand: update rule, step size, and divergence | `mixed` | Update x ← x - η∇f(x): the steepest-descent step, On f = (1/2)(a·x^2 + b·y^2) each coordinate is multiplied by (1 - ηa) and (1 - ηb) per step, Convergence iff 0 < η < 2/max(a, b); zig-zag when curvatures differ | ch07.it03, ch09.it01, ch01.it04 | A larger step size always converges faster; Gradient descent always reaches the global minimum |
| `ch09.it04` | Backpropagation by hand: the Jacobian chain rule on a tiny computational graph | `procedural` | Computational graph: a loss as a composition of simple local functions, Forward pass stores values; backward pass multiplies local derivatives along paths and sums over paths, Worked loss L = (σ(wx + b) - y)^2, with σ' = σ(1 - σ) derived from the quotient and chain rules | ch08.it03, ch03.it02, ch03.it04 | Backpropagation is a different calculus from the chain rule; Local derivatives are evaluated at the inputs rather than at the stored forward-pass values |
| `ch09.it05` | Physics bridge: force as negative gradient, power by the chain rule, equilibria as critical points | `conceptual` | F = -∇U: force points down the potential landscape (1-D: U = -∫F dx), dU/dt = ∇U · v along a trajectory, from the path chain rule, Equilibria are critical points of U; stability is read from the Hessian | ch08.it01, ch09.it01, ch05.it05 | Force points toward higher potential energy; Every force is the negative gradient of some potential |
| `ch09.it06` | Capstone: derive, optimize, and verify a multivariable problem unaided | `procedural` | Draw the dependency graph before differentiating, Central-difference gradient check (f(x+h) - f(x-h))/(2h), with O(h^2) error from Taylor expansion, End-to-end workflow: model, gradient, update or constraint, verify (units, special cases, numeric check) | ch09.it02, ch09.it03, ch09.it04, ch09.it05 | A numerical match at one point proves the derivation is right everywhere; Smaller h always gives a better numerical derivative |
