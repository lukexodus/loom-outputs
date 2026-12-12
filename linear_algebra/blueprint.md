# Course Blueprint: Linear Algebra

- **Expertise Level:** `novice`
- **Learning Goal:** Derive and compute by hand: vectors, matrix operations, eigen-decomposition, with geometric intuition before formalism and worked-to-unassisted practice.
- **Assumed Prerequisites:** whole-number arithmetic, rearranging a single equation
- **Detected Pre-Training Gaps:** [Inference] Signed-number and fraction arithmetic, [Inference] Powers, like terms, and distribution, [Inference] Linear equations and two-variable systems, [Inference] Coordinate plane and graphs of lines, [Inference] Area, square roots, and the Pythagorean theorem, [Inference] Angles, cosine, and sine, [Inference] Quadratic equations, [Inference] Functions and composition, [Inference] Subscript and summation notation, [Inference] Derivation, counterexample, and if-then reasoning

## Learner Baseline

Target Expertise Level: novice
General Background: Computer Science student and software engineer with broad, mostly reading-level exposure across software engineering, computer systems, mathematics, natural sciences, economics, accounting, political science, history, and systems thinking. I have just started using constitutional Loom Weave; there may still be gaps in my foundations, so treat me as a novice in every domain and explicitly teach and reinforce prerequisites and fundamentals from first principles rather than assuming mastery.
Do NOT Assume (teach from scratch if needed): Mastery of any domain's foundations or prerequisites — reinforce fundamentals explicitly even if I have encountered the domain before, Syntax-level code recall — I audit code but cannot write it unaided; make me produce it, never assume it, Manual derivation of formulas, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production
Domain [Linear Algebra | novice]: known=none specified (Prior exposure only; treat as novice and reinforce foundations from first principles.)

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Signed Numbers and Fractions"]
    ch00_it02["ch00.it02: Variables, Powers, and Distribution"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Solving One Linear Equation"]
    ch00_it02 --> ch00_it03
    ch00_it04["ch00.it04: Points, Axes, and Lines"]
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: Two Equations, Two Unknowns"]
    ch00_it03 --> ch00_it05
    ch00_it04 --> ch00_it05
    ch00_it06["ch00.it06: Area, Square Roots, and Pythagoras"]
    ch00_it02 --> ch00_it06
    ch00_it04 --> ch00_it06
    ch00_it07["ch00.it07: Angles, Cosine, and Sine"]
    ch00_it06 --> ch00_it07
    ch00_it08["ch00.it08: Quadratic Equations"]
    ch00_it03 --> ch00_it08
    ch00_it06 --> ch00_it08
    ch00_it09["ch00.it09: Functions and Composition"]
    ch00_it02 --> ch00_it09
    ch00_it10["ch00.it10: Subscripts and Summation"]
    ch00_it02 --> ch00_it10
    ch00_it11["ch00.it11: From Examples to Derivations"]
    ch00_it02 --> ch00_it11
    ch00_it03 --> ch00_it11
    ch00_it12["ch00.it12: Readiness Gate: Unaided Mixed Practice"]
    ch00_it05 --> ch00_it12
    ch00_it07 --> ch00_it12
    ch00_it08 --> ch00_it12
    ch00_it09 --> ch00_it12
    ch00_it10 --> ch00_it12
    ch00_it11 --> ch00_it12
    ch01_it01["ch01.it01: Vectors as Movements"]
    ch00_it04 --> ch01_it01
    ch00_it12 --> ch01_it01
    ch01_it02["ch01.it02: Adding, Scaling, and Subtracting"]
    ch01_it01 --> ch01_it02
    ch00_it01 --> ch01_it02
    ch01_it03["ch01.it03: Deriving Vector Algebra Rules"]
    ch01_it02 --> ch01_it03
    ch00_it11 --> ch01_it03
    ch01_it04["ch01.it04: Length and Unit Vectors"]
    ch01_it02 --> ch01_it04
    ch00_it06 --> ch01_it04
    ch01_it05["ch01.it05: The Dot Product as a Shadow"]
    ch01_it04 --> ch01_it05
    ch00_it07 --> ch01_it05
    ch01_it06["ch01.it06: Deriving the Component Formula"]
    ch01_it05 --> ch01_it06
    ch01_it03 --> ch01_it06
    ch01_it07["ch01.it07: Unaided Vector Workshop"]
    ch01_it06 --> ch01_it07
    ch02_it01["ch02.it01: Linear Combinations and Span"]
    ch01_it02 --> ch02_it01
    ch01_it07 --> ch02_it01
    ch02_it02["ch02.it02: Linear Independence"]
    ch02_it01 --> ch02_it02
    ch00_it05 --> ch02_it02
    ch02_it03["ch02.it03: Basis and Coordinates"]
    ch02_it02 --> ch02_it03
    ch02_it04["ch02.it04: Three Dimensions and Beyond"]
    ch02_it03 --> ch02_it04
    ch01_it06 --> ch02_it04
    ch02_it05["ch02.it05: Unaided Reachability Workshop"]
    ch02_it04 --> ch02_it05
    ch03_it01["ch03.it01: Linear Transformations"]
    ch00_it09 --> ch03_it01
    ch02_it05 --> ch03_it01
    ch03_it02["ch03.it02: Matrix-Vector Multiplication"]
    ch03_it01 --> ch03_it02
    ch00_it10 --> ch03_it02
    ch01_it06 --> ch03_it02
    ch03_it03["ch03.it03: A Gallery of Motions"]
    ch03_it02 --> ch03_it03
    ch00_it07 --> ch03_it03
    ch03_it04["ch03.it04: Matrix Sums, Multiples, and Identity"]
    ch03_it02 --> ch03_it04
    ch02_it04 --> ch03_it04
    ch03_it05["ch03.it05: Unaided: Motion to Matrix and Back"]
    ch03_it03 --> ch03_it05
    ch03_it04 --> ch03_it05
    ch04_it01["ch04.it01: Multiplication as Composition"]
    ch03_it05 --> ch04_it01
    ch00_it09 --> ch04_it01
    ch04_it02["ch04.it02: Products of Compatible Shapes"]
    ch04_it01 --> ch04_it02
    ch03_it04 --> ch04_it02
    ch00_it10 --> ch04_it02
    ch04_it03["ch04.it03: Which Algebra Rules Survive"]
    ch04_it02 --> ch04_it03
    ch00_it11 --> ch04_it03
    ch04_it04["ch04.it04: Transpose and Symmetry"]
    ch04_it02 --> ch04_it04
    ch01_it06 --> ch04_it04
    ch04_it05["ch04.it05: Unaided Matrix Operations Workshop"]
    ch04_it03 --> ch04_it05
    ch04_it04 --> ch04_it05
    ch05_it01["ch05.it01: Determinant as Area Scaling"]
    ch04_it05 --> ch05_it01
    ch00_it06 --> ch05_it01
    ch05_it02["ch05.it02: Inverse Matrices"]
    ch05_it01 --> ch05_it02
    ch04_it01 --> ch05_it02
    ch00_it05 --> ch05_it02
    ch05_it03["ch05.it03: Gaussian Elimination"]
    ch00_it05 --> ch05_it03
    ch04_it02 --> ch05_it03
    ch05_it04["ch05.it04: Null Space, Column Space, and Rank"]
    ch05_it03 --> ch05_it04
    ch05_it01 --> ch05_it04
    ch02_it02 --> ch05_it04
    ch05_it05["ch05.it05: 3×3 Determinants"]
    ch05_it01 --> ch05_it05
    ch02_it04 --> ch05_it05
    ch04_it02 --> ch05_it05
    ch05_it06["ch05.it06: Unaided Synthesis: When Can a Motion Be Undone?"]
    ch05_it02 --> ch05_it06
    ch05_it04 --> ch05_it06
    ch05_it05 --> ch05_it06
    ch06_it01["ch06.it01: Directions That Do Not Turn"]
    ch05_it06 --> ch06_it01
    ch03_it03 --> ch06_it01
    ch06_it02["ch06.it02: Deriving the Characteristic Equation"]
    ch06_it01 --> ch06_it02
    ch03_it04 --> ch06_it02
    ch05_it06 --> ch06_it02
    ch00_it08 --> ch06_it02
    ch06_it03["ch06.it03: Finding Eigenvectors"]
    ch06_it02 --> ch06_it03
    ch05_it04 --> ch06_it03
    ch06_it04["ch06.it04: Trace and Determinant Checks"]
    ch06_it02 --> ch06_it04
    ch06_it05["ch06.it05: Missing and Repeated Eigen-Directions"]
    ch06_it03 --> ch06_it05
    ch06_it06["ch06.it06: 3×3 Eigen-Problems"]
    ch06_it03 --> ch06_it06
    ch05_it05 --> ch06_it06
    ch05_it03 --> ch06_it06
    ch06_it07["ch06.it07: Unaided Eigen Workshop"]
    ch06_it04 --> ch06_it07
    ch06_it05 --> ch06_it07
    ch06_it06 --> ch06_it07
    ch07_it01["ch07.it01: Change of Basis"]
    ch06_it07 --> ch07_it01
    ch02_it03 --> ch07_it01
    ch05_it02 --> ch07_it01
    ch07_it02["ch07.it02: Diagonalization"]
    ch07_it01 --> ch07_it02
    ch06_it03 --> ch07_it02
    ch06_it05 --> ch07_it02
    ch07_it03["ch07.it03: Matrix Powers and Long-Run Behavior"]
    ch07_it02 --> ch07_it03
    ch07_it04["ch07.it04: Orthonormal Bases and Orthogonal Matrices"]
    ch07_it01 --> ch07_it04
    ch04_it04 --> ch07_it04
    ch01_it06 --> ch07_it04
    ch07_it05["ch07.it05: Symmetric Matrices"]
    ch07_it02 --> ch07_it05
    ch07_it04 --> ch07_it05
    ch07_it06["ch07.it06: Capstone: Decompose from a Blank Page"]
    ch07_it03 --> ch07_it06
    ch07_it05 --> ch07_it06
```

## Chapter 0: Foundations: Algebra, Geometry, and Reasoning *(Pre-Training)*

[Inference] Secure the number, symbol, picture, and argument skills that later derivations rest on.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Signed Numbers and Fractions | `procedural` | signed-number arithmetic, absolute value, order of operations, fraction arithmetic | whole-number arithmetic | [Inference] −3² and (−3)² are equal.; [Inference] Fractions are added by adding tops and adding bottoms. |
| `ch00.it02` | Variables, Powers, and Distribution | `procedural` | variable as placeholder, integer powers, like terms, distributive property | ch00.it01 | [Inference] A minus sign before a bracket changes only the first term inside.; [Inference] (a + b)² equals a² + b². |
| `ch00.it03` | Solving One Linear Equation | `procedural` | equation as balance, inverse operations, check by substitution | ch00.it02, rearranging a single equation | [Inference] Moving a term across the equals sign is unrelated to doing the same thing to both sides. |
| `ch00.it04` | Points, Axes, and Lines | `mixed` | axes and origin, ordered pair, line as all solutions of an equation | ch00.it03 | [Inference] The order inside (x, y) does not matter. |
| `ch00.it05` | Two Equations, Two Unknowns | `procedural` | simultaneous solution, substitution method, elimination method, zero or infinitely many solutions | ch00.it03, ch00.it04 | [Inference] Two equations in two unknowns always have exactly one solution. |
| `ch00.it06` | Area, Square Roots, and Pythagoras | `mixed` | area of rectangles and triangles, square root, Pythagorean theorem, distance between points | ch00.it02, ch00.it04 | [Inference] √(a² + b²) equals a + b. |
| `ch00.it07` | Angles, Cosine, and Sine | `conceptual` | angle in degrees, cosine and sine on the unit circle, key angle values | ch00.it06 | [Inference] Cosine and sine are never negative because they come from triangle sides. |
| `ch00.it08` | Quadratic Equations | `procedural` | factoring, zero-product property, quadratic formula, discriminant | ch00.it03, ch00.it06 | [Inference] The zero-product property also works when a product equals a nonzero number. |
| `ch00.it09` | Functions and Composition | `conceptual` | function as input-output rule, composition, order of composition | ch00.it02 | [Inference] In f(g(x)), f acts first because it is written first. |
| `ch00.it10` | Subscripts and Summation | `factual` | indexed names, row-column double subscript, summation sign Σ | ch00.it02 | [Inference] The first subscript of a matrix entry names the column. |
| `ch00.it11` | From Examples to Derivations | `conceptual` | definition versus consequence, general argument with symbols, counterexample, if-then and its converse | ch00.it02, ch00.it03 | [Inference] A few working examples prove a rule.; [Inference] If 'A implies B' is true, then 'B implies A' is also true. |
| `ch00.it12` | Readiness Gate: Unaided Mixed Practice | `mixed` | method selection, self-checking | ch00.it05, ch00.it07, ch00.it08, ch00.it09, ch00.it10, ch00.it11 | [Inference] Following a worked solution means being able to produce it unaided. |

## Chapter 1: Vectors: Arrows First, Numbers Second

[Inference] Every vector formula should be traceable back to a movement you can draw.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | Vectors as Movements | `conceptual` | vector as displacement arrow, components, vector equality | ch00.it04, ch00.it12 | [Inference] The same arrow drawn from a different start is a different vector.; [Inference] A vector is a location rather than a movement. |
| `ch01.it02` | Adding, Scaling, and Subtracting | `mixed` | tip-to-tail addition, scalar multiplication, vector subtraction | ch01.it01, ch00.it01 | [Inference] The length of u + v is always the sum of the two lengths. |
| `ch01.it03` | Deriving Vector Algebra Rules | `conceptual` | commutativity of addition, distributivity of scaling, component-wise derivation | ch01.it02, ch00.it11 | [Inference] Checking one numeric pair of vectors proves the rule. |
| `ch01.it04` | Length and Unit Vectors | `procedural` | length (norm), unit vector, normalization | ch01.it02, ch00.it06 | [Inference] Scaling by −2 gives a negative length. |
| `ch01.it05` | The Dot Product as a Shadow | `conceptual` | projection as shadow, dot product, perpendicularity test | ch01.it04, ch00.it07 | [Inference] The dot product of two vectors is another vector. |
| `ch01.it06` | Deriving the Component Formula | `mixed` | standard unit vectors, symmetry and linearity of the dot product, component formula, cosine of the angle between vectors | ch01.it05, ch01.it03 | [Inference] The component formula is unrelated to the shadow picture. |
| `ch01.it07` | Unaided Vector Workshop | `procedural` | choosing an operation from a geometric question, sketch-based sanity check | ch01.it06 | [Inference] A familiar formula guarantees a correct answer without checking the picture. |

## Chapter 2: Reachability: Span, Independence, and Basis

[Inference] One question organizes the chapter: which points can you reach by scaling and adding these arrows?

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Linear Combinations and Span | `conceptual` | linear combination, span, span as point, line, or plane | ch01.it02, ch01.it07 | [Inference] Any two vectors span the whole plane. |
| `ch02.it02` | Linear Independence | `mixed` | redundant vector, linear dependence and independence, zero-combination test | ch02.it01, ch00.it05 | [Inference] Vectors that are not perpendicular must be dependent. |
| `ch02.it03` | Basis and Coordinates | `mixed` | basis, coordinates relative to a basis, dimension | ch02.it02 | [Inference] A vector's coordinates are the same in every basis. |
| `ch02.it04` | Three Dimensions and Beyond | `mixed` | n-component vectors, lines, planes, and span in 3D, dot product and length in n dimensions | ch02.it03, ch01.it06 | [Inference] Any three nonzero vectors span all of 3D. |
| `ch02.it05` | Unaided Reachability Workshop | `mixed` | span and independence diagnosis, defending a claim with picture and algebra | ch02.it04 | [Inference] Adding more vectors always enlarges the span. |

## Chapter 3: Matrices as Motions of Space

[Inference] A matrix is first a record of how space moves, and only then a grid of numbers.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Linear Transformations | `conceptual` | transformation of vectors, linearity, fixed origin and evenly spaced grid | ch00.it09, ch02.it05 | [Inference] Sliding the whole plane sideways is a linear transformation. |
| `ch03.it02` | Matrix-Vector Multiplication | `mixed` | columns as landing places of basis vectors, product as a combination of columns, row-dot-column shortcut | ch03.it01, ch00.it10, ch01.it06 | [Inference] The rows of a matrix show where the basis vectors land. |
| `ch03.it03` | A Gallery of Motions | `mixed` | scaling, shear, rotation matrix, reflection and projection | ch03.it02, ch00.it07 | [Inference] Every linear transformation preserves lengths and angles. |
| `ch03.it04` | Matrix Sums, Multiples, and Identity | `procedural` | matrix shape m×n, entry-wise addition and scaling, identity matrix | ch03.it02, ch02.it04 | [Inference] A − cI subtracts c from every entry of A. |
| `ch03.it05` | Unaided: Motion to Matrix and Back | `mixed` | building a matrix from a description, test-vector verification | ch03.it03, ch03.it04 | [Inference] Checking one input vector is enough to pin down a 2×2 matrix. |

## Chapter 4: Combining Motions: Matrix Operations

[Inference] Multiplication rules are derived from doing one motion after another rather than memorized.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Multiplication as Composition | `conceptual` | composing transformations, columns of AB as A applied to columns of B, right-to-left order | ch03.it05, ch00.it09 | [Inference] AB means apply A first, then B.; [Inference] AB equals BA, as with numbers. |
| `ch04.it02` | Products of Compatible Shapes | `procedural` | shape compatibility, row-by-column rule, entry formula with Σ | ch04.it01, ch03.it04, ch00.it10 | [Inference] Matrices are multiplied entry by entry. |
| `ch04.it03` | Which Algebra Rules Survive | `conceptual` | associativity, distributivity, non-commutativity, failure of cancellation | ch04.it02, ch00.it11 | [Inference] AB = 0 forces A = 0 or B = 0. |
| `ch04.it04` | Transpose and Symmetry | `mixed` | transpose, symmetric matrix, dot product as uᵀv, transpose of a product | ch04.it02, ch01.it06 | [Inference] (AB)ᵀ equals AᵀBᵀ. |
| `ch04.it05` | Unaided Matrix Operations Workshop | `procedural` | planning shapes and order, checking a product with test vectors | ch04.it03, ch04.it04 | [Inference] Factors may be reordered to make a calculation easier. |

## Chapter 5: Undoing and Collapsing: Determinants, Inverses, and Systems

[Inference] Asking whether a motion can be undone links determinants, inverses, elimination, and rank.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Determinant as Area Scaling | `conceptual` | area scale factor, orientation flip, 2×2 determinant formula, zero determinant as collapse | ch04.it05, ch00.it06 | [Inference] A determinant cannot be negative because area is positive.; [Inference] det(A + B) equals det A + det B. |
| `ch05.it02` | Inverse Matrices | `mixed` | inverse as undo, 2×2 inverse formula, invertibility condition | ch05.it01, ch04.it01, ch00.it05 | [Inference] The inverse is found by taking the reciprocal of each entry. |
| `ch05.it03` | Gaussian Elimination | `procedural` | augmented matrix, row operations, echelon form, pivot and free variables | ch00.it05, ch04.it02 | [Inference] A row of all zeros means there is no solution. |
| `ch05.it04` | Null Space, Column Space, and Rank | `conceptual` | null space, column space, rank | ch05.it03, ch05.it01, ch02.it02 | [Inference] A nonzero matrix can send only the zero vector to zero. |
| `ch05.it05` | 3×3 Determinants | `procedural` | volume scale factor, linearity in each column, cofactor expansion, triangular shortcut | ch05.it01, ch02.it04, ch04.it02 | [Inference] Every term in a cofactor expansion has a plus sign. |
| `ch05.it06` | Unaided Synthesis: When Can a Motion Be Undone? | `conceptual` | Ax = b as a reachability question, equivalent invertibility conditions | ch05.it02, ch05.it04, ch05.it05 | [Inference] A zero determinant means Ax = b never has a solution. |

## Chapter 6: Eigenvalues and Eigenvectors

[Inference] Look for the directions a motion does not turn, then derive the algebra that finds them.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Directions That Do Not Turn | `conceptual` | eigenvector, eigenvalue, negative and zero eigenvalues | ch05.it06, ch03.it03 | [Inference] An eigenvector is always left completely unchanged by the matrix.; [Inference] The zero vector counts as an eigenvector. |
| `ch06.it02` | Deriving the Characteristic Equation | `mixed` | rewriting Av = λv as (A − λI)v = 0, nonzero solutions require zero determinant, characteristic polynomial | ch06.it01, ch03.it04, ch05.it06, ch00.it08 | [Inference] Av − λv factors as (A − λ)v. |
| `ch06.it03` | Finding Eigenvectors | `procedural` | null space of A − λI, eigenspace, freedom of scale | ch06.it02, ch05.it04 | [Inference] Each eigenvalue has exactly one eigenvector. |
| `ch06.it04` | Trace and Determinant Checks | `mixed` | trace, eigenvalue sum equals trace, eigenvalue product equals determinant | ch06.it02 | [Inference] The eigenvalues are always the diagonal entries. |
| `ch06.it05` | Missing and Repeated Eigen-Directions | `conceptual` | no real eigenvalues, repeated eigenvalue, defective matrix | ch06.it03 | [Inference] Every 2×2 matrix has two independent real eigenvectors.; [Inference] A repeated eigenvalue always means only one eigenvector direction. |
| `ch06.it06` | 3×3 Eigen-Problems | `procedural` | 3×3 characteristic polynomial, keeping factored form, eigenspaces in 3D | ch06.it03, ch05.it05, ch05.it03 | [Inference] The cubic should be multiplied out before looking for roots. |
| `ch06.it07` | Unaided Eigen Workshop | `procedural` | blank-page eigen workflow, verifying eigenpairs | ch06.it04, ch06.it05, ch06.it06 | [Inference] Row-reducing A first leaves its eigenvalues unchanged. |

## Chapter 7: Eigen-Decomposition

[Inference] In the right coordinates, many complicated motions become independent stretches along separate directions.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Change of Basis | `conceptual` | basis matrix P, P⁻¹ as coordinate translator, same motion in new coordinates | ch06.it07, ch02.it03, ch05.it02 | [Inference] P converts standard coordinates into new-basis coordinates. |
| `ch07.it02` | Diagonalization | `mixed` | diagonal matrix, AP = PD, diagonalizability condition | ch07.it01, ch06.it03, ch06.it05 | [Inference] The order in D need not match the order of eigenvectors in P.; [Inference] Only matrices with distinct eigenvalues can be diagonalized. |
| `ch07.it03` | Matrix Powers and Long-Run Behavior | `mixed` | Aⁿ = PDⁿP⁻¹, dominant eigenvalue, growth, decay, and steady direction | ch07.it02 | [Inference] Aⁿ is found by raising each entry of A to the power n. |
| `ch07.it04` | Orthonormal Bases and Orthogonal Matrices | `mixed` | orthonormal basis, coordinates by dot products, orthogonal matrix with Qᵀ = Q⁻¹ | ch07.it01, ch04.it04, ch01.it06 | [Inference] Perpendicular columns of any length make a matrix orthogonal. |
| `ch07.it05` | Symmetric Matrices | `mixed` | real eigenvalues, perpendicular eigenvectors, A = QDQᵀ, circle-to-ellipse picture | ch07.it02, ch07.it04 | [Inference] Every matrix has perpendicular eigenvectors. |
| `ch07.it06` | Capstone: Decompose from a Blank Page | `mixed` | choosing a decomposition, end-to-end derivation and verification | ch07.it03, ch07.it05 | [Inference] A correct calculation alone shows understanding of the geometry. |
