## Table of Contents: AIEng 01 — LLM Evaluation and Reliability Engineering

### Pre-training: Code, Counts, and Uncertainty

- Python from zero: hold one raw model reply in a variable
- Lists, dictionaries, and loops over a batch of replies
- Functions and assert: your first automated check
- Opening a messy 50-row log: CSV and JSON
- One model call: raw request, raw reply, and why reruns differ
- Pass rate as an estimate from a sample
- The 2x2 table: a check's verdict against the truth
- TPR, TNR, precision, recall: name the denominator
- The bootstrap loop: resample with replacement
- Percentile confidence intervals and their limits

### Reading Failure: Promises, Traces, and Misleading Shortcuts

- From spec to promises: what 'correct' means here
- Anatomy of a trace: turns, retrieval, and tool calls
- Finding the first broken step in a failure trace
- Unclear instructions or unreliable model?
- Why five good spot checks prove little
- Why a leaderboard rank does not predict your task

### Open Coding an Error Taxonomy

- Open coding: note what you see before naming categories
- Which traces to read: sampling for discovery
- Axial coding: grouping notes into failure modes
- Writing a codebook someone else can apply
- When to stop reading: saturation
- From taxonomy to priorities: prevalence and severity
- Unaided: taxonomy for an unseen application

### From Messy Logs to Stratified Test Slices

- Profiling and cleaning a messy 50-row production log
- Dimensions of variation and slices
- When the average improves and a slice breaks
- Stratified sampling: giving rare slices enough cases
- Filling coverage gaps with synthetic inputs
- What goes into a test case
- Leakage: development cases versus held-out cases
- Unaided: a sliced dataset from a fresh log

### Deterministic Checks and the Harness Core

- Choosing the evaluator: code, model judge, or human
- Text and pattern checks
- Structure checks: parsing, fields, and business rules
- Tool-call checks: did it really act?
- Retrieval and grounding checks
- Testing your checks against labeled traces
- The harness core: dataset in, results out
- Running a stochastic system: trials, errors, and caching
- Unaided: a deterministic harness for a new spec

### Human Ground Truth and Agreement

- Pass/fail rubrics for one failure mode
- Independent labeling and human ground truth
- Why percent agreement misleads
- Deriving and coding Cohen's kappa
- Reading kappa with care
- Adjudication: disagreement improves the rubric
- Unaided: produce a ground-truth set

### LLM-as-a-Judge: Build, Distrust, Calibrate

- Anatomy of a judge prompt
- The uncalibrated judge is not ground truth
- Train, development, and test splits for judges
- Improving a judge with TPR and TNR
- Probing for judge biases
- Judge instability, injection, and version change
- Correcting a judge's pass rate
- Confidence intervals for corrected rates
- Unaided: build and certify a judge

### Detecting Real Change: Paired Statistics and Regression Gates

- Same system, different score
- Paired comparison: the same cases before and after
- The paired bootstrap
- From interval to release decision
- How many cases are enough?
- Slice gates and the many-comparisons trap
- Comparing versions through a fallible judge
- Composing the gate: hard rules before statistics
- Unaided: prove the gate works

### Continuous Integration, Monitoring, and the Unseen-Spec Capstone

- Naming versions: commits, hashes, and run manifests
- Continuous integration from first principles
- Tiered pipelines under cost and time budgets
- Monitoring production and growing the suite
- Capstone I: unseen spec and traces to taxonomy and slices
- Capstone II: checks and a calibrated judge
- Capstone III: gate, CI wiring, and defense
