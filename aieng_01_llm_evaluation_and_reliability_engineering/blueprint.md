# Course Blueprint: AIEng 01 — LLM Evaluation and Reliability Engineering

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen LLM application specification and raw production failure traces, design and implement an automated evaluation harness—including an open-coded error taxonomy, stratified test slices, deterministic checks, human-calibrated LLM-as-a-judge rubrics, and statistically valid regression gating for CI—unaided, without off-the-shelf evaluation frameworks.
- **Assumed Prerequisites:** Everyday computer use: files, folders, a text editor, and a web browser, Arithmetic with fractions, decimals, and percentages, Rearranging a single linear equation, Reading and writing technical English
- **Detected Pre-Training Gaps:** Writing and running small Python programs from a blank file, and reading error messages, Loading and writing CSV and JSON data, including missing and malformed values, What a model API call sends and returns, and why repeated calls differ, Pass rates as sample estimates of an unknown true rate, 2x2 contingency tables and the choice of positive class, TPR, TNR, precision, recall, and accuracy under class imbalance, Bootstrap resampling and percentile confidence intervals in Python

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Python from zero: hold one raw model reply in a variable"]
    ch00_it02["ch00.it02: Lists, dictionaries, and loops over a batch of replies"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Functions and assert: your first automated check"]
    ch00_it02 --> ch00_it03
    ch00_it04["ch00.it04: Opening a messy 50-row log: CSV and JSON"]
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: One model call: raw request, raw reply, and why reruns differ"]
    ch00_it04 --> ch00_it05
    ch00_it06["ch00.it06: Pass rate as an estimate from a sample"]
    ch00_it02 --> ch00_it06
    ch00_it05 --> ch00_it06
    ch00_it07["ch00.it07: The 2x2 table: a check's verdict against the truth"]
    ch00_it02 --> ch00_it07
    ch00_it06 --> ch00_it07
    ch00_it08["ch00.it08: TPR, TNR, precision, recall: name the denominator"]
    ch00_it07 --> ch00_it08
    ch00_it09["ch00.it09: The bootstrap loop: resample with replacement"]
    ch00_it03 --> ch00_it09
    ch00_it06 --> ch00_it09
    ch00_it10["ch00.it10: Percentile confidence intervals and their limits"]
    ch00_it09 --> ch00_it10
    ch01_it01["ch01.it01: From spec to promises: what 'correct' means here"]
    ch00_it05 --> ch01_it01
    ch01_it02["ch01.it02: Anatomy of a trace: turns, retrieval, and tool calls"]
    ch00_it04 --> ch01_it02
    ch00_it05 --> ch01_it02
    ch01_it03["ch01.it03: Finding the first broken step in a failure trace"]
    ch01_it01 --> ch01_it03
    ch01_it02 --> ch01_it03
    ch01_it04["ch01.it04: Unclear instructions or unreliable model?"]
    ch01_it03 --> ch01_it04
    ch01_it05["ch01.it05: Why five good spot checks prove little"]
    ch00_it06 --> ch01_it05
    ch01_it03 --> ch01_it05
    ch01_it06["ch01.it06: Why a leaderboard rank does not predict your task"]
    ch01_it01 --> ch01_it06
    ch01_it05 --> ch01_it06
    ch02_it01["ch02.it01: Open coding: note what you see before naming categories"]
    ch01_it03 --> ch02_it01
    ch02_it02["ch02.it02: Which traces to read: sampling for discovery"]
    ch02_it01 --> ch02_it02
    ch00_it06 --> ch02_it02
    ch02_it03["ch02.it03: Axial coding: grouping notes into failure modes"]
    ch02_it01 --> ch02_it03
    ch02_it04["ch02.it04: Writing a codebook someone else can apply"]
    ch02_it03 --> ch02_it04
    ch02_it05["ch02.it05: When to stop reading: saturation"]
    ch02_it02 --> ch02_it05
    ch02_it04 --> ch02_it05
    ch02_it06["ch02.it06: From taxonomy to priorities: prevalence and severity"]
    ch02_it02 --> ch02_it06
    ch02_it04 --> ch02_it06
    ch00_it10 --> ch02_it06
    ch02_it07["ch02.it07: Unaided: taxonomy for an unseen application"]
    ch02_it05 --> ch02_it07
    ch02_it06 --> ch02_it07
    ch03_it01["ch03.it01: Profiling and cleaning a messy 50-row production log"]
    ch00_it04 --> ch03_it01
    ch00_it06 --> ch03_it01
    ch03_it02["ch03.it02: Dimensions of variation and slices"]
    ch01_it01 --> ch03_it02
    ch02_it06 --> ch03_it02
    ch03_it03["ch03.it03: When the average improves and a slice breaks"]
    ch03_it02 --> ch03_it03
    ch00_it06 --> ch03_it03
    ch03_it04["ch03.it04: Stratified sampling: giving rare slices enough cases"]
    ch03_it03 --> ch03_it04
    ch00_it09 --> ch03_it04
    ch03_it05["ch03.it05: Filling coverage gaps with synthetic inputs"]
    ch03_it02 --> ch03_it05
    ch00_it05 --> ch03_it05
    ch03_it06["ch03.it06: What goes into a test case"]
    ch03_it04 --> ch03_it06
    ch03_it05 --> ch03_it06
    ch03_it07["ch03.it07: Leakage: development cases versus held-out cases"]
    ch03_it06 --> ch03_it07
    ch03_it08["ch03.it08: Unaided: a sliced dataset from a fresh log"]
    ch02_it07 --> ch03_it08
    ch03_it01 --> ch03_it08
    ch03_it07 --> ch03_it08
    ch04_it01["ch04.it01: Choosing the evaluator: code, model judge, or human"]
    ch01_it04 --> ch04_it01
    ch02_it06 --> ch04_it01
    ch04_it02["ch04.it02: Text and pattern checks"]
    ch04_it01 --> ch04_it02
    ch00_it03 --> ch04_it02
    ch00_it07 --> ch04_it02
    ch04_it03["ch04.it03: Structure checks: parsing, fields, and business rules"]
    ch04_it01 --> ch04_it03
    ch00_it04 --> ch04_it03
    ch04_it04["ch04.it04: Tool-call checks: did it really act?"]
    ch04_it03 --> ch04_it04
    ch01_it02 --> ch04_it04
    ch04_it05["ch04.it05: Retrieval and grounding checks"]
    ch04_it04 --> ch04_it05
    ch00_it08 --> ch04_it05
    ch04_it06["ch04.it06: Testing your checks against labeled traces"]
    ch02_it06 --> ch04_it06
    ch04_it02 --> ch04_it06
    ch04_it03 --> ch04_it06
    ch00_it08 --> ch04_it06
    ch04_it07["ch04.it07: The harness core: dataset in, results out"]
    ch03_it06 --> ch04_it07
    ch04_it03 --> ch04_it07
    ch00_it05 --> ch04_it07
    ch04_it08["ch04.it08: Running a stochastic system: trials, errors, and caching"]
    ch04_it07 --> ch04_it08
    ch04_it09["ch04.it09: Unaided: a deterministic harness for a new spec"]
    ch04_it05 --> ch04_it09
    ch04_it06 --> ch04_it09
    ch04_it08 --> ch04_it09
    ch05_it01["ch05.it01: Pass/fail rubrics for one failure mode"]
    ch02_it04 --> ch05_it01
    ch04_it01 --> ch05_it01
    ch05_it02["ch05.it02: Independent labeling and human ground truth"]
    ch05_it01 --> ch05_it02
    ch05_it03["ch05.it03: Why percent agreement misleads"]
    ch05_it02 --> ch05_it03
    ch00_it07 --> ch05_it03
    ch01_it05 --> ch05_it03
    ch05_it04["ch05.it04: Deriving and coding Cohen's kappa"]
    ch05_it03 --> ch05_it04
    ch05_it05["ch05.it05: Reading kappa with care"]
    ch05_it04 --> ch05_it05
    ch00_it10 --> ch05_it05
    ch02_it06 --> ch05_it05
    ch05_it06["ch05.it06: Adjudication: disagreement improves the rubric"]
    ch05_it04 --> ch05_it06
    ch05_it07["ch05.it07: Unaided: produce a ground-truth set"]
    ch03_it04 --> ch05_it07
    ch05_it05 --> ch05_it07
    ch05_it06 --> ch05_it07
    ch06_it01["ch06.it01: Anatomy of a judge prompt"]
    ch05_it01 --> ch06_it01
    ch04_it03 --> ch06_it01
    ch00_it05 --> ch06_it01
    ch06_it02["ch06.it02: The uncalibrated judge is not ground truth"]
    ch06_it01 --> ch06_it02
    ch05_it07 --> ch06_it02
    ch00_it08 --> ch06_it02
    ch06_it03["ch06.it03: Train, development, and test splits for judges"]
    ch06_it02 --> ch06_it03
    ch03_it07 --> ch06_it03
    ch06_it04["ch06.it04: Improving a judge with TPR and TNR"]
    ch06_it03 --> ch06_it04
    ch00_it08 --> ch06_it04
    ch06_it05["ch06.it05: Probing for judge biases"]
    ch06_it04 --> ch06_it05
    ch06_it06["ch06.it06: Judge instability, injection, and version change"]
    ch06_it04 --> ch06_it06
    ch04_it08 --> ch06_it06
    ch06_it07["ch06.it07: Correcting a judge's pass rate"]
    ch06_it04 --> ch06_it07
    ch00_it06 --> ch06_it07
    ch06_it08["ch06.it08: Confidence intervals for corrected rates"]
    ch06_it07 --> ch06_it08
    ch00_it10 --> ch06_it08
    ch06_it09["ch06.it09: Unaided: build and certify a judge"]
    ch06_it05 --> ch06_it09
    ch06_it06 --> ch06_it09
    ch06_it08 --> ch06_it09
    ch07_it01["ch07.it01: Same system, different score"]
    ch04_it08 --> ch07_it01
    ch06_it06 --> ch07_it01
    ch00_it10 --> ch07_it01
    ch07_it02["ch07.it02: Paired comparison: the same cases before and after"]
    ch07_it01 --> ch07_it02
    ch00_it07 --> ch07_it02
    ch07_it03["ch07.it03: The paired bootstrap"]
    ch07_it02 --> ch07_it03
    ch00_it09 --> ch07_it03
    ch00_it10 --> ch07_it03
    ch07_it04["ch07.it04: From interval to release decision"]
    ch07_it03 --> ch07_it04
    ch07_it05["ch07.it05: How many cases are enough?"]
    ch07_it04 --> ch07_it05
    ch01_it05 --> ch07_it05
    ch07_it06["ch07.it06: Slice gates and the many-comparisons trap"]
    ch07_it05 --> ch07_it06
    ch03_it03 --> ch07_it06
    ch07_it07["ch07.it07: Comparing versions through a fallible judge"]
    ch07_it03 --> ch07_it07
    ch06_it05 --> ch07_it07
    ch06_it08 --> ch07_it07
    ch07_it08["ch07.it08: Composing the gate: hard rules before statistics"]
    ch07_it06 --> ch07_it08
    ch07_it07 --> ch07_it08
    ch04_it09 --> ch07_it08
    ch07_it09["ch07.it09: Unaided: prove the gate works"]
    ch07_it08 --> ch07_it09
    ch08_it01["ch08.it01: Naming versions: commits, hashes, and run manifests"]
    ch03_it06 --> ch08_it01
    ch06_it06 --> ch08_it01
    ch07_it08 --> ch08_it01
    ch08_it02["ch08.it02: Continuous integration from first principles"]
    ch08_it01 --> ch08_it02
    ch07_it08 --> ch08_it02
    ch00_it01 --> ch08_it02
    ch08_it03["ch08.it03: Tiered pipelines under cost and time budgets"]
    ch08_it02 --> ch08_it03
    ch04_it08 --> ch08_it03
    ch07_it05 --> ch08_it03
    ch08_it04["ch08.it04: Monitoring production and growing the suite"]
    ch08_it01 --> ch08_it04
    ch06_it08 --> ch08_it04
    ch08_it05["ch08.it05: Capstone I: unseen spec and traces to taxonomy and slices"]
    ch02_it07 --> ch08_it05
    ch03_it08 --> ch08_it05
    ch08_it04 --> ch08_it05
    ch08_it06["ch08.it06: Capstone II: checks and a calibrated judge"]
    ch04_it09 --> ch08_it06
    ch06_it09 --> ch08_it06
    ch08_it05 --> ch08_it06
    ch08_it07["ch08.it07: Capstone III: gate, CI wiring, and defense"]
    ch07_it09 --> ch08_it07
    ch08_it03 --> ch08_it07
    ch08_it06 --> ch08_it07
```

## Chapter 0: Pre-training: Code, Counts, and Uncertainty *(Pre-Training)*

Before judging a stochastic system, you must be able to load its raw outputs, count them, and say how unsure the count is.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Python from zero: hold one raw model reply in a variable | `procedural` | Running a script from a terminal, Variables and types (text, number, true/false), Reading a traceback | Everyday computer use: files, folders, a text editor, and a web browser | An error message means the whole program is wrong; The text '5' and the number 5 behave the same |
| `ch00.it02` | Lists, dictionaries, and loops over a batch of replies | `procedural` | Lists and dictionaries, for loop with an if condition, Running counter | ch00.it01 | A counter created inside the loop still holds a running total |
| `ch00.it03` | Functions and assert: your first automated check | `procedural` | Function with inputs and a return value, assert statement, Should-pass and should-fail examples | ch00.it02 | print and return do the same job; A check that has never failed is proven to work |
| `ch00.it04` | Opening a messy 50-row log: CSV and JSON | `procedural` | Reading and writing CSV rows, Parsing and writing JSON with try/except, Missing and malformed values | ch00.it03 | Splitting each line on commas reads a CSV correctly; Values arrive already typed as numbers or true/false |
| `ch00.it05` | One model call: raw request, raw reply, and why reruns differ | `mixed` | System message, user message, and completion, API request and response with a secret key, Sampling randomness and temperature | ch00.it04 | A model returns the same answer every time, like a calculator; Temperature 0 guarantees identical outputs |
| `ch00.it06` | Pass rate as an estimate from a sample | `mixed` | Pass rate as a proportion, Observed rate versus true rate, Probability as long-run fraction, by simulation | ch00.it02, ch00.it05, Arithmetic with fractions, decimals, and percentages | The pass rate measured on a sample is the system's true pass rate |
| `ch00.it07` | The 2x2 table: a check's verdict against the truth | `procedural` | Contingency table of two yes/no labels, Choosing the positive class, TP, FP, FN, TN | ch00.it02, ch00.it06 | 'Positive' means good or desirable; A false alarm and a miss are the same kind of error |
| `ch00.it08` | TPR, TNR, precision, recall: name the denominator | `mixed` | True positive rate (recall) and true negative rate, Precision, Accuracy under class imbalance | ch00.it07, Arithmetic with fractions, decimals, and percentages | High accuracy means rare failures are being caught; Precision and recall divide by the same group |
| `ch00.it09` | The bootstrap loop: resample with replacement | `procedural` | Resampling with replacement, Bootstrap replicate of a statistic, Random seed | ch00.it03, ch00.it06 | Bootstrapping creates new information or a larger sample; Drawing without replacement would work just as well |
| `ch00.it10` | Percentile confidence intervals and their limits | `mixed` | Percentiles from sorted replicates, 95% confidence interval, Interval width versus sample size | ch00.it09 | 95% confidence means 95% of future runs will score inside this interval; A narrow interval shows the sample was representative |

## Chapter 1: Reading Failure: Promises, Traces, and Misleading Shortcuts

Reliability is defined by this application's promises and observed in its raw traces, not inferred from reputation or a few lucky tries.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | From spec to promises: what 'correct' means here | `conceptual` | Application specification, Testable behavioral requirement, Hard constraint versus quality preference | ch00.it05 | 'Be helpful and accurate' is already a testable requirement |
| `ch01.it02` | Anatomy of a trace: turns, retrieval, and tool calls | `mixed` | Trace as the full execution record, Retrieved context, Tool call and tool result | ch00.it04, ch00.it05 | Only the final reply needs inspecting |
| `ch01.it03` | Finding the first broken step in a failure trace | `procedural` | Expected versus observed behavior, First upstream failure, Quoted trace evidence | ch01.it01, ch01.it02 | A wrong final answer means the final generation step is at fault |
| `ch01.it04` | Unclear instructions or unreliable model? | `conceptual` | Specification gap, Generalization failure, Analyze-measure-improve loop | ch01.it03 | Every observed failure needs its own automated evaluator; Evaluation is a one-time step before launch |
| `ch01.it05` | Why five good spot checks prove little | `mixed` | Independent events multiply, Chance of seeing no failures, Hand-picked sample bias | ch00.it06, ch01.it03 | If the examples I tried look good, the system is reliable |
| `ch01.it06` | Why a leaderboard rank does not predict your task | `conceptual` | Benchmark inputs versus your application's inputs, What a benchmark scores versus what you need, Task-specific evaluation set | ch01.it01, ch01.it05 | The top public-leaderboard model will be the most reliable in my application |

## Chapter 2: Open Coding an Error Taxonomy

Failure categories are discovered by reading traces, then grouped, defined, and counted.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Open coding: note what you see before naming categories | `procedural` | Open code (free-form failure note), Grounding notes in trace evidence, Withholding predefined categories | ch01.it03 | Error analysis should start from a ready-made list such as hallucination and toxicity; 'Bad answer' is a useful note |
| `ch02.it02` | Which traces to read: sampling for discovery | `mixed` | Random review sample, Signal-driven sample (complaints, retries, outliers), Discovery versus frequency estimation | ch02.it01, ch00.it06 | Failure rates computed from a pile of complaints reflect production |
| `ch02.it03` | Axial coding: grouping notes into failure modes | `procedural` | Axial coding, Failure mode, Split-or-merge test by cause and fix | ch02.it01 | Notes that share words belong in the same category |
| `ch02.it04` | Writing a codebook someone else can apply | `procedural` | Category definition, Inclusion and exclusion rules, Boundary example | ch02.it03 | A good category name explains itself |
| `ch02.it05` | When to stop reading: saturation | `conceptual` | New failure modes per batch, Theoretical saturation, Re-coding after a taxonomy revision | ch02.it02, ch02.it04 | Saturation means every possible failure has been found |
| `ch02.it06` | From taxonomy to priorities: prevalence and severity | `mixed` | One yes/no column per failure mode, Prevalence with an interval, Severity-weighted priority | ch02.it02, ch02.it04, ch00.it10 | The most frequent failure is always the most important |
| `ch02.it07` | Unaided: taxonomy for an unseen application | `procedural` | End-to-end error analysis, Versioned taxonomy with changelog | ch02.it05, ch02.it06 | A taxonomy from one application transfers unchanged to another |

## Chapter 3: From Messy Logs to Stratified Test Slices

A test set is a deliberate design that gives every important kind of input enough cases to fail visibly.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Profiling and cleaning a messy 50-row production log | `procedural` | Column profiling, Duplicate and near-duplicate rows, Cleaning audit trail | ch00.it04, ch00.it06 | Silently dropping rows that fail to parse is harmless |
| `ch03.it02` | Dimensions of variation and slices | `conceptual` | Input dimension (intent, user type, difficulty), Slice as a filtered subset, Combination of dimension values | ch01.it01, ch02.it06 | Slices should be whatever columns the log happens to contain |
| `ch03.it03` | When the average improves and a slice breaks | `mixed` | Overall rate as a size-weighted mix of slice rates, Slice regression (a change that worsens one subset), Input mix shift | ch03.it02, ch00.it06 | A higher mean score means nothing important got worse |
| `ch03.it04` | Stratified sampling: giving rare slices enough cases | `procedural` | Strata and quotas, Oversampling rare high-risk slices, Reweighting to production frequencies | ch03.it03, ch00.it09 | The raw pass rate of an oversampled test set estimates production quality |
| `ch03.it05` | Filling coverage gaps with synthetic inputs | `procedural` | Generating inputs from dimension combinations, Human realism filter, Real-versus-synthetic provenance tag | ch03.it02, ch00.it05 | Asking a model for 100 test cases yields good coverage |
| `ch03.it06` | What goes into a test case | `mixed` | Test case record (input, context, slice tags), Acceptance criteria versus exact reference answer, Versioned JSONL dataset | ch03.it04, ch03.it05 | Every test case needs one exact expected string |
| `ch03.it07` | Leakage: development cases versus held-out cases | `conceptual` | Development split, Held-out split, Contamination through prompt tuning | ch03.it06 | Passing the cases I tuned against shows a general improvement |
| `ch03.it08` | Unaided: a sliced dataset from a fresh log | `procedural` | Coverage table by slice, Dataset notes on assumptions and gaps | ch02.it07, ch03.it01, ch03.it07 | A larger dataset automatically has better coverage |

## Chapter 4: Deterministic Checks and the Harness Core

What code can decide reliably, code should decide, inside a harness you wrote and tested yourself.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Choosing the evaluator: code, model judge, or human | `conceptual` | Deterministic code check, LLM judge (a model grading outputs), Criteria that need interpretation, Cheapest-reliable-evaluator rule | ch01.it04, ch02.it06 | An LLM judge is the right tool for every failure mode; Generic similarity or helpfulness scores capture my application's failures |
| `ch04.it02` | Text and pattern checks | `procedural` | Text normalization, Regular expressions, False alarms and misses from brittle patterns | ch04.it01, ch00.it03, ch00.it07 | Matching a keyword detects the meaning behind it |
| `ch04.it03` | Structure checks: parsing, fields, and business rules | `procedural` | Parse check, Hand-written schema check (fields and types), Value and cross-field rules | ch04.it01, ch00.it04 | Valid JSON means a correct answer |
| `ch04.it04` | Tool-call checks: did it really act? | `procedural` | Tool choice and argument assertions, Claimed action versus logged action, Forbidden-action check | ch04.it03, ch01.it02 | A reply saying a refund was issued shows that it was |
| `ch04.it05` | Retrieval and grounding checks | `procedural` | Labeled relevant documents, Recall at k, Tracing quoted values back to context | ch04.it04, ch00.it08 | A wrong answer in a retrieval app is always the generator's fault; Finding a quoted number somewhere in the context proves it was used correctly |
| `ch04.it06` | Testing your checks against labeled traces | `procedural` | Should-pass and should-fail fixtures, A check's TPR and TNR, Precision of its flags | ch02.it06, ch04.it02, ch04.it03, ch00.it08 | A code check is correct because it is deterministic |
| `ch04.it07` | The harness core: dataset in, results out | `procedural` | Adapter around the system under test, Registry of named checks, Per-case result record with raw output | ch03.it06, ch04.it03, ch00.it05 | Saving only the final score is enough |
| `ch04.it08` | Running a stochastic system: trials, errors, and caching | `mixed` | Repeated trials per case, Infrastructure error versus quality failure, Record-and-replay cache | ch04.it07 | Timed-out calls can be skipped without affecting the score; Caching replies makes the system deterministic |
| `ch04.it09` | Unaided: a deterministic harness for a new spec | `procedural` | Check-to-failure-mode map, Residual modes left for judges | ch04.it05, ch04.it06, ch04.it08 | Passing every code check means the output is good |

## Chapter 5: Human Ground Truth and Agreement

Before a machine can judge, people must show they can apply one rubric consistently.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Pass/fail rubrics for one failure mode | `procedural` | Single-criterion rubric, Pass and fail definitions with borderline examples, Written critique with each verdict | ch02.it04, ch04.it01 | A 1-to-5 quality scale is more reliable than pass/fail |
| `ch05.it02` | Independent labeling and human ground truth | `mixed` | Human ground truth, Blind independent annotation, Domain expert as labeler | ch05.it01 | Labeling together and agreeing as you go gives cleaner ground truth |
| `ch05.it03` | Why percent agreement misleads | `conceptual` | Observed agreement, Each rater's pass rate (marginals), Agreement expected by chance | ch05.it02, ch00.it07, ch01.it05 | 85% agreement shows the rubric is reliable |
| `ch05.it04` | Deriving and coding Cohen's kappa | `procedural` | Agreement achieved above chance (p_o - p_e), Agreement available above chance (1 - p_e), Cohen's kappa as their ratio | ch05.it03 | Kappa is the percentage of items the raters agreed on |
| `ch05.it05` | Reading kappa with care | `conceptual` | Prevalence effect on kappa, Bootstrap interval for kappa, Thresholds as context-dependent conventions | ch05.it04, ch00.it10, ch02.it06 | One fixed kappa cutoff certifies any rubric; Kappa computed from 20 items is a precise number |
| `ch05.it06` | Adjudication: disagreement improves the rubric | `procedural` | Disagreement review by cause, Rubric revision and re-test on fresh items, Adjudicated label | ch05.it04 | Majority vote settles disagreement, so the rubric can stay unchanged |
| `ch05.it07` | Unaided: produce a ground-truth set | `procedural` | Labeled sample with enough passes and fails, Label provenance record | ch03.it04, ch05.it05, ch05.it06 | A sample with almost no failures can test a failure detector; Obviously broken invented failures give a realistic TNR |

## Chapter 6: LLM-as-a-Judge: Build, Distrust, Calibrate

A model judge is a noisy classifier whose verdicts mean something only after measurement against human labels.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Anatomy of a judge prompt | `procedural` | One judge per criterion, Choosing the evidence the judge sees, Critique-then-verdict structured output, Handling unparseable verdicts | ch05.it01, ch04.it03, ch00.it05 | One prompt asking 'is this good?' can cover every criterion |
| `ch06.it02` | The uncalibrated judge is not ground truth | `conceptual` | Judge as a fallible classifier, Judge-versus-human 2x2 table, Persuasive but wrong critiques | ch06.it01, ch05.it07, ch00.it08 | A strong model's scores can be treated as ground truth; A fluent rationale shows the verdict is right |
| `ch06.it03` | Train, development, and test splits for judges | `conceptual` | Prompt examples drawn only from train, Iteration on the development split, One-time test measurement | ch06.it02, ch03.it07 | Every labeled example should go into the judge prompt |
| `ch06.it04` | Improving a judge with TPR and TNR | `procedural` | Review of false passes and false fails, TPR-TNR trade-off, Acceptance bar fixed before testing | ch06.it03, ch00.it08 | Overall accuracy is a sufficient target when failures are rare |
| `ch06.it05` | Probing for judge biases | `mixed` | Length and style bias, Order bias in side-by-side comparisons, Self-preference bias, Perturbation probe pairs | ch06.it04 | A judge grades outputs from its own model family neutrally |
| `ch06.it06` | Judge instability, injection, and version change | `mixed` | Verdict flip rate across reruns, Prompt injection from the text being judged, Pinned judge version and recalibration trigger | ch06.it04, ch04.it08 | A calibrated judge stays calibrated after its underlying model changes |
| `ch06.it07` | Correcting a judge's pass rate | `mixed` | Observed passes as correct passes plus false passes, Corrected pass rate (Rogan-Gladen estimator), Breakdown when TPR + TNR is near 1 | ch06.it04, ch00.it06, Rearranging a single linear equation | The pass rate the judge reports is the system's pass rate |
| `ch06.it08` | Confidence intervals for corrected rates | `procedural` | Bootstrapping the human-labeled test set, Carrying judge uncertainty into the estimate, Values falling outside 0 to 1 | ch06.it07, ch00.it10 | Judging more traces removes uncertainty that comes from the judge |
| `ch06.it09` | Unaided: build and certify a judge | `procedural` | Judge card (version, rates, known limits), Decision on whether it may block releases | ch06.it05, ch06.it06, ch06.it08 | Any judge that has been calibrated is good enough to block releases |

## Chapter 7: Detecting Real Change: Paired Statistics and Regression Gates

A release decision must separate real change from noise, both overall and in every critical slice.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Same system, different score | `conceptual` | Variation from which cases were sampled, Variation from generation and judging, A/A comparison | ch04.it08, ch06.it06, ch00.it10 | Any score drop after a change was caused by the change |
| `ch07.it02` | Paired comparison: the same cases before and after | `procedural` | Baseline and candidate versions, Per-case difference, Discordant pairs (fixed versus broken) | ch07.it01, ch00.it07 | An unchanged overall pass rate means no case changed; Scores from two different sets of cases compare just as well |
| `ch07.it03` | The paired bootstrap | `procedural` | Resampling whole cases to keep pairs intact, Distribution of mean differences, Confidence interval for the change | ch07.it02, ch00.it09, ch00.it10 | Each version's results can be resampled separately; Repeated trials of one case count as independent cases |
| `ch07.it04` | From interval to release decision | `conceptual` | Release gate, Practically important difference, Non-inferiority margin, Pass, fail, or inconclusive | ch07.it03 | An interval that includes zero proves the two versions are equal |
| `ch07.it05` | How many cases are enough? | `mixed` | Smallest detectable drop, Detection power estimated by simulation, Failure ceiling after zero failures (rule of three) | ch07.it04, ch01.it05 | Zero failures, with a zero-width bootstrap interval, means a zero failure rate; A 50-case suite reliably detects small regressions |
| `ch07.it06` | Slice gates and the many-comparisons trap | `mixed` | A paired interval per slice, False alarms piling up across slices, Pre-declared critical slices | ch07.it05, ch03.it03 | A significant overall improvement rules out a catastrophic slice regression; Checking more slices at the same threshold costs nothing |
| `ch07.it07` | Comparing versions through a fallible judge | `conceptual` | Judge error shrinking measured differences, Judge bias that differs between versions, Human audit of flipped cases | ch07.it03, ch06.it05, ch06.it08 | Judge errors cancel out in a before-and-after comparison |
| `ch07.it08` | Composing the gate: hard rules before statistics | `procedural` | Zero-tolerance critical check, Layered gate policy, Thresholds declared before the run | ch07.it06, ch07.it07, ch04.it09 | Thresholds may be loosened after seeing an inconvenient result |
| `ch07.it09` | Unaided: prove the gate works | `procedural` | Injected-fault test of the gate, The gate's own false-alarm and miss rates | ch07.it08 | A gate that has never blocked a release is working well |

## Chapter 8: Continuous Integration, Monitoring, and the Unseen-Spec Capstone

The harness becomes engineering when it runs on every change, learns from production, and can be rebuilt unaided for a new application.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Naming versions: commits, hashes, and run manifests | `procedural` | Commit and merge in version control, Content hash, Run manifest (model, prompt, data, judge, gate) | ch03.it06, ch06.it06, ch07.it08 | Recording the model's name is enough to reproduce a result |
| `ch08.it02` | Continuous integration from first principles | `mixed` | Run triggered automatically by a change, Exit code as allow-or-block signal, Failure report listing flipped cases, Baseline promotion and cumulative slippage | ch08.it01, ch07.it08, ch00.it01 | Continuous integration is a dashboard someone remembers to check; If every change passed the gate, quality cannot have declined |
| `ch08.it03` | Tiered pipelines under cost and time budgets | `conceptual` | Cheap-first evaluation tiers, Fast subset versus full suite, Cost and latency budget | ch08.it02, ch04.it08, ch07.it05 | A small per-commit suite gives the same assurance as the full suite |
| `ch08.it04` | Monitoring production and growing the suite | `mixed` | Random production sampling with corrected rates, Drift in inputs or behavior, Turning new failures into regression cases | ch08.it01, ch06.it08 | A passing pipeline proves production is healthy |
| `ch08.it05` | Capstone I: unseen spec and traces to taxonomy and slices | `procedural` | Evaluation plan derived from a spec, Assumption and risk log | ch02.it07, ch03.it08, ch08.it04 | The last project's categories and slices can be reused as they are |
| `ch08.it06` | Capstone II: checks and a calibrated judge | `procedural` | Evaluator allocation across the failure table, Labeling budget trade-off | ch04.it09, ch06.it09, ch08.it05 | Adding more judges always makes a better harness |
| `ch08.it07` | Capstone III: gate, CI wiring, and defense | `procedural` | Harness validation evidence, Reliability claim with stated limits | ch07.it09, ch08.it03, ch08.it06 | A passing gate proves the application is safe and correct |
