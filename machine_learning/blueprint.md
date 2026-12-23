# Course Blueprint: Machine Learning

- **Expertise Level:** `novice`
- **Learning Goal:** Derive and implement core classical ML algorithms from the mathematics (linear/logistic regression, gradient descent, regularization, trees/ensembles, SVMs, clustering, PCA) and design leak-free evaluation harnesses with no black boxes — unaided.
- **Assumed Prerequisites:** Arithmetic with fractions, negative numbers, exponents and square roots, Rearranging a single equation to isolate one variable, Reading points and straight lines on x-y axes, Reading and auditing short programs (variables, conditionals, loops, function calls), Running a Python script or notebook in a working environment
- **Detected Pre-Training Gaps:** Writing Python from a blank file: functions, indexing, loops, classes with state, assert tests, Summation notation and multi-step algebra, Exponentials and logarithms, Vectors, dot products, distance and projection, NumPy shapes, broadcasting, axis reductions and seeded randomness, Matrix multiplication, transpose, linear systems, independence, rank and invertibility, Limits, derivatives and minimization, Chain rule, partial derivatives and gradients, Proof technique: definitions, assumptions, direct proof and counterexample, Probability: events, conditioning, independence and Bayes' rule, Random variables, distributions, area under a density, expectation, variance and covariance, Sampling, estimators, estimator bias and variance, standard error

## Learner Baseline

Target Expertise Level: novice
General Background: Computer Science student and software engineer with broad, mostly reading-level exposure across software engineering, computer systems, mathematics, natural sciences, economics, accounting, political science, history, and systems thinking. I have just started using constitutional Loom Weave; there may still be gaps in my foundations, so treat me as a novice in every domain and explicitly teach and reinforce prerequisites and fundamentals from first principles rather than assuming mastery.
Do NOT Assume (teach from scratch if needed): Mastery of any domain's foundations or prerequisites — reinforce fundamentals explicitly even if I have encountered the domain before, Syntax-level code recall — I audit code but cannot write it unaided; make me produce it, never assume it, Manual derivation of formulas, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production
Domain [Machine Learning | novice]: known=none specified (Prior exposure only; treat as novice and reinforce foundations from first principles.)

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Writing Functions from a Blank File"]
    ch00_it02["ch00.it02: Objects That Remember: Your Own fit and predict"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Summation Notation and Multi-Step Algebra"]
    ch00_it01 --> ch00_it03
    ch00_it04["ch00.it04: Exponentials and Logarithms"]
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: Vectors, Dot Products and Distance"]
    ch00_it03 --> ch00_it05
    ch00_it06["ch00.it06: NumPy Shapes, Broadcasting and Axes"]
    ch00_it01 --> ch00_it06
    ch00_it05 --> ch00_it06
    ch00_it07["ch00.it07: Matrix Multiplication as Batched Dot Products"]
    ch00_it05 --> ch00_it07
    ch00_it06 --> ch00_it07
    ch00_it08["ch00.it08: Solving Linear Systems by Elimination"]
    ch00_it07 --> ch00_it08
    ch00_it09["ch00.it09: Independence, Rank and Non-Unique Answers"]
    ch00_it07 --> ch00_it09
    ch00_it08 --> ch00_it09
    ch00_it10["ch00.it10: Derivatives as Local Slopes"]
    ch00_it03 --> ch00_it10
    ch00_it04 --> ch00_it10
    ch00_it11["ch00.it11: The Chain Rule, Node by Node"]
    ch00_it10 --> ch00_it11
    ch00_it12["ch00.it12: Partial Derivatives, Gradients and Gradient Checks"]
    ch00_it05 --> ch00_it12
    ch00_it06 --> ch00_it12
    ch00_it11 --> ch00_it12
    ch00_it13["ch00.it13: Claims, Proofs and Counterexamples"]
    ch00_it03 --> ch00_it13
    ch00_it14["ch00.it14: Probability, Conditioning and Independence"]
    ch00_it06 --> ch00_it14
    ch00_it15["ch00.it15: Random Variables and Distributions"]
    ch00_it04 --> ch00_it15
    ch00_it06 --> ch00_it15
    ch00_it14 --> ch00_it15
    ch00_it16["ch00.it16: Expectation, Variance and Covariance"]
    ch00_it03 --> ch00_it16
    ch00_it15 --> ch00_it16
    ch00_it17["ch00.it17: Samples, Estimators and Sampling Noise"]
    ch00_it13 --> ch00_it17
    ch00_it16 --> ch00_it17
    ch01_it01["ch01.it01: Data as Matrices: Rows, Features and Targets"]
    ch00_it07 --> ch01_it01
    ch01_it02["ch01.it02: Loss, Empirical Risk and the Best Constant"]
    ch00_it10 --> ch01_it02
    ch00_it13 --> ch01_it02
    ch01_it01 --> ch01_it02
    ch01_it03["ch01.it03: First Learner: k-Nearest Neighbours from Scratch"]
    ch00_it02 --> ch01_it03
    ch00_it05 --> ch01_it03
    ch00_it06 --> ch01_it03
    ch01_it02 --> ch01_it03
    ch01_it04["ch01.it04: Training Error, Test Error and Generalization"]
    ch00_it17 --> ch01_it04
    ch01_it03 --> ch01_it04
    ch02_it01["ch02.it01: One Feature: Deriving Slope and Intercept"]
    ch00_it11 --> ch02_it01
    ch00_it12 --> ch02_it01
    ch01_it02 --> ch02_it01
    ch02_it02["ch02.it02: Many Features: The Normal Equations"]
    ch00_it07 --> ch02_it02
    ch00_it08 --> ch02_it02
    ch00_it09 --> ch02_it02
    ch00_it12 --> ch02_it02
    ch02_it01 --> ch02_it02
    ch02_it03["ch02.it03: Geometry of Least Squares and Residual Diagnosis"]
    ch00_it05 --> ch02_it03
    ch00_it09 --> ch02_it03
    ch02_it02 --> ch02_it03
    ch02_it04["ch02.it04: Least Squares as Maximum Likelihood"]
    ch00_it04 --> ch02_it04
    ch00_it15 --> ch02_it04
    ch02_it02 --> ch02_it04
    ch02_it05["ch02.it05: Feature Maps: Curves from Linear Weights"]
    ch01_it04 --> ch02_it05
    ch02_it02 --> ch02_it05
    ch03_it01["ch03.it01: Walking Downhill in One and Two Dimensions"]
    ch00_it12 --> ch03_it01
    ch02_it02 --> ch03_it01
    ch03_it02["ch03.it02: Convexity: When Downhill Is Enough"]
    ch00_it13 --> ch03_it02
    ch02_it02 --> ch03_it02
    ch03_it01 --> ch03_it02
    ch03_it03["ch03.it03: Conditioning and Leak-Safe Feature Scaling"]
    ch00_it16 --> ch03_it03
    ch01_it04 --> ch03_it03
    ch03_it02 --> ch03_it03
    ch03_it04["ch03.it04: Stochastic and Mini-Batch Gradient Descent"]
    ch00_it17 --> ch03_it04
    ch03_it03 --> ch03_it04
    ch04_it01["ch04.it01: The Bias-Variance Decomposition"]
    ch00_it16 --> ch04_it01
    ch00_it17 --> ch04_it01
    ch01_it04 --> ch04_it01
    ch02_it05 --> ch04_it01
    ch04_it02["ch04.it02: Validation, Cross-Validation and Learning Curves"]
    ch03_it03 --> ch04_it02
    ch04_it01 --> ch04_it02
    ch04_it03["ch04.it03: Ridge Regression: Shrinking Weights"]
    ch00_it09 --> ch04_it03
    ch02_it02 --> ch04_it03
    ch03_it03 --> ch04_it03
    ch04_it02 --> ch04_it03
    ch04_it04["ch04.it04: The Kink at Zero: Why L1 Gives Exact Zeros"]
    ch00_it10 --> ch04_it04
    ch04_it03 --> ch04_it04
    ch04_it05["ch04.it05: Lasso by Coordinate Descent and Regularization Paths"]
    ch00_it16 --> ch04_it05
    ch04_it02 --> ch04_it05
    ch04_it04 --> ch04_it05
    ch05_it01["ch05.it01: From Scores to Probabilities: Odds and the Sigmoid"]
    ch00_it04 --> ch05_it01
    ch00_it14 --> ch05_it01
    ch02_it02 --> ch05_it01
    ch05_it02["ch05.it02: Cross-Entropy from Likelihood and Its Gradient"]
    ch00_it11 --> ch05_it02
    ch00_it12 --> ch05_it02
    ch02_it04 --> ch05_it02
    ch05_it01 --> ch05_it02
    ch05_it03["ch05.it03: A Regularized Logistic Classifier from Scratch"]
    ch03_it02 --> ch05_it03
    ch03_it04 --> ch05_it03
    ch04_it03 --> ch05_it03
    ch05_it02 --> ch05_it03
    ch05_it04["ch05.it04: Many Classes: Softmax Regression"]
    ch05_it03 --> ch05_it04
    ch06_it01["ch06.it01: Confusion Matrices, Thresholds and Costs"]
    ch00_it14 --> ch06_it01
    ch05_it03 --> ch06_it01
    ch06_it02["ch06.it02: Ranking Quality versus Probability Quality"]
    ch06_it01 --> ch06_it02
    ch06_it03["ch06.it03: A Taxonomy of Leakage"]
    ch01_it01 --> ch06_it03
    ch03_it03 --> ch06_it03
    ch04_it02 --> ch06_it03
    ch06_it01 --> ch06_it03
    ch06_it04["ch06.it04: Building the Harness: Pipelines and Splitters"]
    ch00_it02 --> ch06_it04
    ch04_it02 --> ch06_it04
    ch06_it03 --> ch06_it04
    ch06_it05["ch06.it05: Nested Cross-Validation and the Sealed Test Set"]
    ch00_it17 --> ch06_it05
    ch06_it04 --> ch06_it05
    ch06_it06["ch06.it06: Uncertainty and Honest Model Comparison"]
    ch00_it17 --> ch06_it06
    ch06_it01 --> ch06_it06
    ch06_it05 --> ch06_it06
    ch07_it01["ch07.it01: Margins: How Far Is a Point from a Boundary?"]
    ch00_it05 --> ch07_it01
    ch00_it13 --> ch07_it01
    ch05_it01 --> ch07_it01
    ch07_it02["ch07.it02: Soft Margins and Hinge Loss by Subgradient Descent"]
    ch03_it04 --> ch07_it02
    ch04_it04 --> ch07_it02
    ch07_it01 --> ch07_it02
    ch07_it03["ch07.it03: Constrained Optimization and the Lagrangian"]
    ch00_it12 --> ch07_it03
    ch00_it13 --> ch07_it03
    ch03_it02 --> ch07_it03
    ch07_it04["ch07.it04: Deriving the SVM Dual"]
    ch07_it02 --> ch07_it04
    ch07_it03 --> ch07_it04
    ch07_it05["ch07.it05: Solving the Dual by Coordinate Ascent"]
    ch04_it05 --> ch07_it05
    ch07_it04 --> ch07_it05
    ch07_it06["ch07.it06: The Kernel Trick: Features You Never Build"]
    ch02_it05 --> ch07_it06
    ch03_it02 --> ch07_it06
    ch07_it05 --> ch07_it06
    ch07_it07["ch07.it07: RBF Kernels and Tuning Flexibility Honestly"]
    ch06_it05 --> ch07_it07
    ch07_it06 --> ch07_it07
    ch08_it01["ch08.it01: Choosing a Split: Impurity and Information Gain"]
    ch00_it04 --> ch08_it01
    ch00_it14 --> ch08_it01
    ch00_it16 --> ch08_it01
    ch01_it02 --> ch08_it01
    ch08_it02["ch08.it02: Growing a Classification Tree by Recursion"]
    ch00_it02 --> ch08_it02
    ch01_it04 --> ch08_it02
    ch08_it01 --> ch08_it02
    ch08_it03["ch08.it03: Regression Trees and Tree Instability"]
    ch01_it02 --> ch08_it03
    ch04_it01 --> ch08_it03
    ch08_it02 --> ch08_it03
    ch08_it04["ch08.it04: Bagging and Random Forests"]
    ch00_it16 --> ch08_it04
    ch06_it06 --> ch08_it04
    ch08_it03 --> ch08_it04
    ch08_it05["ch08.it05: Boosting as Gradient Descent on Predictions"]
    ch03_it01 --> ch08_it05
    ch04_it02 --> ch08_it05
    ch08_it03 --> ch08_it05
    ch08_it06["ch08.it06: Gradient Boosting for Classification"]
    ch05_it02 --> ch08_it06
    ch08_it05 --> ch08_it06
    ch08_it07["ch08.it07: Feature Importance Without Fooling Yourself"]
    ch06_it04 --> ch08_it07
    ch08_it04 --> ch08_it07
    ch09_it01["ch09.it01: k-Means as Alternating Minimization"]
    ch00_it05 --> ch09_it01
    ch00_it13 --> ch09_it01
    ch01_it02 --> ch09_it01
    ch03_it02 --> ch09_it01
    ch09_it02["ch09.it02: Soft Clustering: Gaussian Mixtures and EM"]
    ch00_it14 --> ch09_it02
    ch00_it15 --> ch09_it02
    ch02_it04 --> ch09_it02
    ch09_it01 --> ch09_it02
    ch09_it03["ch09.it03: Choosing k and Doubting Clusters"]
    ch06_it06 --> ch09_it03
    ch09_it01 --> ch09_it03
    ch09_it04["ch09.it04: Covariance Matrices and Eigenvectors"]
    ch00_it07 --> ch09_it04
    ch00_it09 --> ch09_it04
    ch00_it16 --> ch09_it04
    ch09_it05["ch09.it05: PCA: Directions of Maximum Variance"]
    ch02_it03 --> ch09_it05
    ch07_it03 --> ch09_it05
    ch09_it04 --> ch09_it05
    ch09_it06["ch09.it06: Capstone: A From-Scratch, Leak-Free Model Comparison"]
    ch06_it05 --> ch09_it06
    ch06_it06 --> ch09_it06
    ch07_it07 --> ch09_it06
    ch08_it04 --> ch09_it06
    ch08_it06 --> ch09_it06
    ch09_it01 --> ch09_it06
    ch09_it05 --> ch09_it06
```

## Chapter 0: Foundations: Code, Algebra, Vectors, Calculus and Chance *(Pre-Training)*

Build, by producing rather than reading, the code and mathematics tools that every later derivation reuses.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Writing Functions from a Blank File | `procedural` | Function contract and return value, Indexing and accumulator loop, Assert-based self-check | Reading and auditing short programs (variables, conditionals, loops, function calls), Running a Python script or notebook in a working environment | Being able to follow code means being able to write it; print and return are interchangeable |
| `ch00.it02` | Objects That Remember: Your Own fit and predict | `procedural` | Class and instance, State stored by a method, fit/predict separation | ch00.it01 | predict may recompute statistics from whatever data it receives; Two instances of a class share learned state |
| `ch00.it03` | Summation Notation and Multi-Step Algebra | `procedural` | Sigma notation and index, Linearity of sums, Expanding and regrouping a square | Rearranging a single equation to isolate one variable, ch00.it01 | (a + b)² equals a² + b²; A sum of products equals the product of the sums |
| `ch00.it04` | Exponentials and Logarithms | `procedural` | Exponential function and e, Logarithm as its inverse, Logs turn products into sums | Arithmetic with fractions, negative numbers, exponents and square roots, ch00.it03 | log(a + b) = log a + log b; Taking a log changes where a positive function peaks |
| `ch00.it05` | Vectors, Dot Products and Distance | `mixed` | Vector as one data row, Dot product, Norm and Euclidean distance, Projection onto a direction | Reading points and straight lines on x-y axes, ch00.it03 | A dot product returns a vector; Distance is unaffected by the units of each feature |
| `ch00.it06` | NumPy Shapes, Broadcasting and Axes | `procedural` | Array shape and axis, Broadcasting rule, Vectorized reduction, Seeded random generator | ch00.it01, ch00.it05 | Shapes (n,) and (n,1) behave identically; Code that runs without error has the right shapes |
| `ch00.it07` | Matrix Multiplication as Batched Dot Products | `mixed` | Matrix product, Shape compatibility, Transpose | ch00.it05, ch00.it06 | Matrix multiplication is element-wise; AB equals BA |
| `ch00.it08` | Solving Linear Systems by Elimination | `procedural` | Linear system Aw = b, Gaussian elimination with row swaps, Back substitution | Rearranging a single equation to isolate one variable, ch00.it07 | Solving Aw = b requires computing the inverse of A first; Row order never matters numerically |
| `ch00.it09` | Independence, Rank and Non-Unique Answers | `conceptual` | Linear combination and independence, Rank, Invertibility | ch00.it07, ch00.it08 | Every square matrix has an inverse; More equations than unknowns always means no solution |
| `ch00.it10` | Derivatives as Local Slopes | `procedural` | Limit of a difference quotient, Derivative rules for sums, powers, exp and log, Stationary point and second-derivative test | Reading points and straight lines on x-y axes, ch00.it03, ch00.it04 | A zero derivative always means a minimum; A function has the same slope everywhere |
| `ch00.it11` | The Chain Rule, Node by Node | `procedural` | Composite function, Chain rule, Adding contributions across paths | ch00.it10 | The derivative of f(g(x)) is f′(x)·g′(x); Only one path matters when a variable appears twice |
| `ch00.it12` | Partial Derivatives, Gradients and Gradient Checks | `mixed` | Partial derivative, Gradient vector, Steepest-ascent direction, Central finite-difference check | ch00.it05, ch00.it06, ch00.it11 | The negative gradient points straight at the minimum; A smaller finite-difference step is always more accurate |
| `ch00.it13` | Claims, Proofs and Counterexamples | `conceptual` | Definition, assumption and claim, Direct proof by justified steps, Counterexample | ch00.it03 | Several working examples amount to a proof; A statement and its converse are equivalent |
| `ch00.it14` | Probability, Conditioning and Independence | `mixed` | Sample space and event, Conditional probability, Independence, Bayes' rule | Arithmetic with fractions, negative numbers, exponents and square roots, ch00.it06 | P(A|B) equals P(B|A); Independent and mutually exclusive mean the same thing |
| `ch00.it15` | Random Variables and Distributions | `conceptual` | Random variable, Discrete distributions (Bernoulli, categorical), Density as area (uniform, Gaussian) | ch00.it04, ch00.it06, ch00.it14 | A density value is a probability; Measured data is Gaussian by default |
| `ch00.it16` | Expectation, Variance and Covariance | `mixed` | Expectation and its linearity, Variance, Covariance and correlation | ch00.it03, ch00.it15 | Var(X + Y) always equals Var(X) + Var(Y); Zero correlation implies independence |
| `ch00.it17` | Samples, Estimators and Sampling Noise | `conceptual` | Population versus i.i.d. sample, Estimator as a random variable, Bias and variance of an estimator, Standard error | ch00.it13, ch00.it16 | An unbiased estimator is correct on every sample; Quadrupling the data quarters the standard error |

## Chapter 1: The Learning Problem and the First Honest Test

Learning is choosing a function from data by reducing a loss, and the evidence that it works must come from data that had no say in the choice.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | Data as Matrices: Rows, Features and Targets | `conceptual` | Feature matrix X and target vector y, Model as a parameterized function, Supervised versus unsupervised task, Prediction-time availability | ch00.it07 | Every column in the table is a legitimate feature; A model that predicts well has found the cause |
| `ch01.it02` | Loss, Empirical Risk and the Best Constant | `mixed` | Loss function, Empirical risk and argmin, Squared versus absolute loss, Baseline predictor | ch00.it10, ch00.it13, ch01.it01 | There is one objectively correct loss; A small error number is good even without a baseline |
| `ch01.it03` | First Learner: k-Nearest Neighbours from Scratch | `procedural` | Distance-based prediction, Hyperparameter k, Model flexibility | ch00.it02, ch00.it05, ch00.it06, ch01.it02 | k = 1, with its near-perfect training score, is the best setting; Changing a feature's units cannot change predictions |
| `ch01.it04` | Training Error, Test Error and Generalization | `conceptual` | Expected risk on unseen data, Held-out test set, Overfitting and underfitting | ch00.it17, ch01.it03 | Training error estimates performance on new data; The test set can be consulted repeatedly at no cost |

## Chapter 2: Linear Regression from the Mathematics

Least squares is one bowl-shaped problem that calculus, geometry and probability each solve or explain.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | One Feature: Deriving Slope and Intercept | `procedural` | Residual, Squared error as a function of parameters, Closed-form slope and intercept | ch00.it11, ch00.it12, ch01.it02 | The fit minimizes perpendicular distance to the points; A non-zero slope shows that x causes y |
| `ch02.it02` | Many Features: The Normal Equations | `procedural` | Design matrix with intercept column, Matrix form of squared error, Gradient of a quadratic, Normal equations | ch00.it07, ch00.it08, ch00.it09, ch00.it12, ch02.it01 | You must compute the explicit inverse of XᵀX; The largest coefficient marks the most important feature |
| `ch02.it03` | Geometry of Least Squares and Residual Diagnosis | `conceptual` | Column space, Orthogonal projection of y, Coefficient of determination R², Residual plot | ch00.it05, ch00.it09, ch02.it02 | A high R² means the model form is right; R² cannot be negative |
| `ch02.it04` | Least Squares as Maximum Likelihood | `mixed` | Noise model, Likelihood of parameters, Maximum likelihood estimation, Log-likelihood | ch00.it04, ch00.it15, ch02.it02 | Likelihood is the probability that the parameters are correct; Linear regression requires Gaussian features |
| `ch02.it05` | Feature Maps: Curves from Linear Weights | `mixed` | Feature map (basis expansion), Linear in the parameters, Interaction terms | ch01.it04, ch02.it02 | Linear regression can only fit straight lines; Raising the degree always improves test error |

## Chapter 3: Gradient Descent and the Shape of Loss Surfaces

When you cannot or should not solve for the minimum directly, walk downhill and let the shape of the surface govern the step.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Walking Downhill in One and Two Dimensions | `procedural` | Update rule w ← w − η∇L, Learning rate, Convergence and divergence, Stopping criterion | ch00.it12, ch02.it02 | A larger learning rate always converges faster; A small gradient guarantees a near-optimal solution |
| `ch03.it02` | Convexity: When Downhill Is Enough | `conceptual` | Convex function, Local versus global minimum, Hessian and non-negative curvature | ch00.it13, ch02.it02, ch03.it01 | Gradient descent always finds the global minimum; A convex loss has exactly one solution |
| `ch03.it03` | Conditioning and Leak-Safe Feature Scaling | `mixed` | Ill-conditioned loss surface, Standardization, Statistics fitted on training data only | ch00.it16, ch01.it04, ch03.it02 | Standardize the whole dataset before splitting; Scaling changes what ordinary least squares can represent |
| `ch03.it04` | Stochastic and Mini-Batch Gradient Descent | `procedural` | Mini-batch gradient as an estimator, Epoch and shuffling, Learning-rate decay | ch00.it17, ch03.it03 | A noisy loss curve always means a bug; Each mini-batch gradient equals the full gradient |

## Chapter 4: Generalization: Bias, Variance and Regularization

Test error splits into irreducible noise, bias from rigidity and variance from sensitivity, and regularization trades the last two.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | The Bias-Variance Decomposition | `mixed` | Irreducible noise, Bias of a learner, Variance of a learner, Expected squared-error decomposition | ch00.it16, ch00.it17, ch01.it04, ch02.it05 | Bias and variance can be read off one trained model; More data cures underfitting from a too-rigid model |
| `ch04.it02` | Validation, Cross-Validation and Learning Curves | `procedural` | Validation set, k-fold cross-validation, Learning curve | ch03.it03, ch04.it01 | Cross-validation hands back the final trained model; Tuning on the test set is acceptable when data is scarce |
| `ch04.it03` | Ridge Regression: Shrinking Weights | `mixed` | L2 penalty, Regularization strength λ, Ridge closed form, Shrinkage | ch00.it09, ch02.it02, ch03.it03, ch04.it02 | Regularization always lowers test error; The intercept should be penalized like any weight |
| `ch04.it04` | The Kink at Zero: Why L1 Gives Exact Zeros | `mixed` | L1 penalty, Subgradient, Soft-thresholding | ch00.it10, ch04.it03 | L1 and L2 penalties shrink weights the same way; The derivative of |w| at zero is zero |
| `ch04.it05` | Lasso by Coordinate Descent and Regularization Paths | `procedural` | Coordinate descent, Regularization path, Selection instability under correlation | ch00.it16, ch04.it02, ch04.it04 | A zero lasso weight proves the feature is irrelevant; The best λ for prediction recovers the true feature set |

## Chapter 5: Logistic Regression and Classification

Squash a linear score into a probability and choose the weights that make the observed labels most likely.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | From Scores to Probabilities: Odds and the Sigmoid | `conceptual` | Odds and log-odds, Sigmoid function, Linear decision boundary | ch00.it04, ch00.it14, ch02.it02 | Logistic regression is least squares on 0/1 labels; Each unit of a feature adds a fixed amount of probability |
| `ch05.it02` | Cross-Entropy from Likelihood and Its Gradient | `procedural` | Bernoulli likelihood, Cross-entropy (negative log-likelihood), Gradient Xᵀ(p − y), Numerically stable log computation | ch00.it11, ch00.it12, ch02.it04, ch05.it01 | Squared error on sigmoid outputs is just as good; log(sigmoid(z)) is safe to compute directly for any z |
| `ch05.it03` | A Regularized Logistic Classifier from Scratch | `procedural` | Penalized log-loss objective, Convexity of log loss, Convergence monitoring | ch03.it02, ch03.it04, ch04.it03, ch05.it02 | Gradient descent here maximizes training accuracy directly; Logistic regression cannot overfit |
| `ch05.it04` | Many Classes: Softmax Regression | `mixed` | One-hot targets, Softmax function, Multiclass cross-entropy | ch05.it03 | Softmax gives each class an independent probability; Softmax outputs are automatically trustworthy confidences |

## Chapter 6: Leak-Free Evaluation Harnesses

An evaluation is a rehearsal of deployment, and using anything that could not be known then is a leak.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Confusion Matrices, Thresholds and Costs | `mixed` | Confusion matrix, Precision and recall, Decision threshold, Cost-based metric choice | ch00.it14, ch05.it03 | High accuracy means a useful classifier; 0.5 is always the right threshold |
| `ch06.it02` | Ranking Quality versus Probability Quality | `mixed` | ROC curve and AUC, Precision-recall curve, Calibration | ch06.it01 | AUC 0.9 means 90% of predictions are correct; Good ranking implies good probabilities |
| `ch06.it03` | A Taxonomy of Leakage | `conceptual` | Target leakage, Preprocessing contamination, Group leakage, Temporal leakage | ch01.it01, ch03.it03, ch04.it02, ch06.it01 | Leakage only means test rows appearing in training; A surprisingly high score is a success |
| `ch06.it04` | Building the Harness: Pipelines and Splitters | `procedural` | fit/transform/predict contract, Fold-local preprocessing, Stratified, group and time-ordered splits, Shuffled-label leak test | ch00.it02, ch04.it02, ch06.it03 | Selecting features before cross-validation is harmless; Random shuffling is right for time-ordered data |
| `ch06.it05` | Nested Cross-Validation and the Sealed Test Set | `mixed` | Selection optimism, Nested cross-validation, Test-set budget | ch00.it17, ch06.it04 | The best cross-validation score is an honest forecast; Peeking at the test set a few times is harmless |
| `ch06.it06` | Uncertainty and Honest Model Comparison | `mixed` | Confidence interval, Bootstrap resampling, Paired model comparison, Null hypothesis of no difference | ch00.it17, ch06.it01, ch06.it05 | A higher point score proves a better model; Overlapping per-model intervals prove there is no difference |

## Chapter 7: Support Vector Machines and Kernels

Choose the widest-margin boundary; its solution rests on a few points and can be written with dot products alone, so it can bend.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Margins: How Far Is a Point from a Boundary? | `conceptual` | Signed distance to a hyperplane, Functional versus geometric margin, Maximum-margin objective, Support vectors | ch00.it05, ch00.it13, ch05.it01 | Every training point shapes the boundary equally; The SVM score is a probability |
| `ch07.it02` | Soft Margins and Hinge Loss by Subgradient Descent | `procedural` | Slack and the parameter C, Hinge loss, Primal subgradient training | ch03.it04, ch04.it04, ch07.it01 | A larger C means stronger regularization; Correctly classified points never incur hinge loss |
| `ch07.it03` | Constrained Optimization and the Lagrangian | `mixed` | Lagrange multiplier, KKT conditions and complementary slackness, Primal and dual problems | ch00.it12, ch00.it13, ch03.it02 | Zeroing the objective's gradient still works under constraints; Every constraint influences the optimum |
| `ch07.it04` | Deriving the SVM Dual | `procedural` | Dual objective in α, Weights as a combination of training points, Box constraint from C | ch07.it02, ch07.it03 | The dual yields a different classifier from its primal; The dual is always the cheaper problem to solve |
| `ch07.it05` | Solving the Dual by Coordinate Ascent | `procedural` | One-variable dual update, Clipping to the box, Reading support vectors from α | ch04.it05, ch07.it04 | Every training point ends with a non-zero α; One pass over the data is enough to converge |
| `ch07.it06` | The Kernel Trick: Features You Never Build | `conceptual` | Kernel as a feature-space dot product, Gram matrix, Positive semidefinite validity condition | ch02.it05, ch03.it02, ch07.it05 | A kernel first computes the high-dimensional features; Any similarity function is a valid kernel |
| `ch07.it07` | RBF Kernels and Tuning Flexibility Honestly | `mixed` | RBF kernel, Bandwidth γ, Joint search over γ and C | ch06.it05, ch07.it06 | A more flexible kernel always generalizes better; γ and C can be tuned independently of one another |

## Chapter 8: Decision Trees and Ensembles

A tree is a greedy sequence of questions; averaging many trees tames variance, while adding them in sequence chips away at bias.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Choosing a Split: Impurity and Information Gain | `procedural` | Axis-aligned split, Gini impurity, Entropy, Impurity decrease | ch00.it04, ch00.it14, ch00.it16, ch01.it02 | Trees need standardized features; The best split now guarantees the best tree overall |
| `ch08.it02` | Growing a Classification Tree by Recursion | `procedural` | Recursion and base case, Leaf prediction, Depth and leaf-size limits | ch00.it02, ch01.it04, ch08.it01 | Zero training error marks a good tree; Every branch must grow to the same depth |
| `ch08.it03` | Regression Trees and Tree Instability | `mixed` | Squared-error split criterion, Piecewise-constant prediction, High variance of single trees | ch01.it02, ch04.it01, ch08.it02 | A regression tree continues a trend beyond the data; A tree's structure is a stable fact about the data |
| `ch08.it04` | Bagging and Random Forests | `mixed` | Bootstrap aggregation, Variance of correlated averages, Random feature subsets, Out-of-bag estimate | ch00.it16, ch06.it06, ch08.it03 | Adding trees to a forest overfits it the way adding depth does; Bagging rescues an underfitting learner |
| `ch08.it05` | Boosting as Gradient Descent on Predictions | `procedural` | Additive stagewise model, Negative gradient as pseudo-residual, Per-tree step size, Early stopping | ch03.it01, ch04.it02, ch08.it03 | Boosted trees are trained independently; Each boosted tree predicts the target itself |
| `ch08.it06` | Gradient Boosting for Classification | `procedural` | Boosting in log-odds space, Pseudo-residual y − p, Newton-step leaf value | ch05.it02, ch08.it05 | Summed tree outputs are already probabilities; The mean pseudo-residual is the right leaf value for every loss |
| `ch08.it07` | Feature Importance Without Fooling Yourself | `conceptual` | Impurity-based importance, Permutation importance, Correlated-feature masking | ch06.it04, ch08.it04 | An important feature causes the outcome; Impurity importance treats all feature types fairly |

## Chapter 9: Clustering, PCA and the Capstone Harness

Without labels an algorithm still optimizes something specific, so know exactly what it is and never let it see held-out data.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch09.it01` | k-Means as Alternating Minimization | `procedural` | Within-cluster sum of squares, Assignment and update steps, Never-increasing objective argument, k-means++ initialization | ch00.it05, ch00.it13, ch01.it02, ch03.it02 | k-means finds the best possible clustering; Cluster numbers correspond to real class labels |
| `ch09.it02` | Soft Clustering: Gaussian Mixtures and EM | `mixed` | Mixture model, Responsibility via Bayes' rule, Expectation-maximization updates | ch00.it14, ch00.it15, ch02.it04, ch09.it01 | Responsibilities are hard assignments; Higher likelihood from more components means a better model |
| `ch09.it03` | Choosing k and Doubting Clusters | `conceptual` | Elbow heuristic, Silhouette score, Stability across resamples | ch06.it06, ch09.it01 | The elbow reveals the true number of clusters; If an algorithm returns clusters, the data has clusters |
| `ch09.it04` | Covariance Matrices and Eigenvectors | `mixed` | Covariance matrix of centred data, Eigenvector and eigenvalue, Power iteration with deflation | ch00.it07, ch00.it09, ch00.it16 | An eigenvector is left unchanged by its matrix; Centring is optional when computing covariance |
| `ch09.it05` | PCA: Directions of Maximum Variance | `procedural` | Variance along a unit direction, Lagrangian derivation of components, Reconstruction-error equivalence, Explained variance ratio | ch02.it03, ch07.it03, ch09.it04 | PCA selects a subset of the original features; Top components are always the most useful for prediction |
| `ch09.it06` | Capstone: A From-Scratch, Leak-Free Model Comparison | `mixed` | Evaluation plan fixed before modelling, Fold-fitted unsupervised transforms, Report with stated limits | ch06.it05, ch06.it06, ch07.it07, ch08.it04, ch08.it06, ch09.it01, ch09.it05 | Unsupervised preprocessing cannot leak because it ignores labels; The top-scoring model should always ship |
