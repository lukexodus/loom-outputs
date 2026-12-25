---
deck: Learning::aieng_01_llm_evaluation_and_reliability_engineering
tags: [weave, ch08]
status: draft
---

Q: [Ch8 / Run Manifests] You have recovered an old commit and want to confirm a data file is byte-for-byte the one used in a scored run. What lets you check this?

A: Compare the file's content hash with the hash recorded in that run's manifest.

Extra: Commits recover files, hashes check them, and manifests connect them to a result.

---

Q: [Ch8 / Run Manifests] Two runs report different scores. Why compare their manifests before reading anything into the gap?

A: To confirm the instrument was held fixed (same cases, checks and judge) and to see what else changed.

Extra: If the measuring setup changed, the score gap cannot be attributed to the system change alone.

---

Q: [Ch8 / Run Manifests] Two runs have identical manifests but different raw outputs. What wrong assumption would make this surprising?

A: That the same manifest guarantees the same outputs.

Extra: A manifest records the recorded inputs; it does not remove model or service nondeterminism.

---

Q: [Ch8 / Run Manifests] Branch A and branch B each passed evaluation, and they merge without conflicts. Why must you still evaluate the result?

A: The combined files are a new state that no run has tested.

Extra: A clean textual merge says nothing about how the changes interact in behavior.

---

Q: [Ch8 / Run Manifests] After comparing manifests and raw outputs, you still cannot explain a score difference. What should you report?

A: That the difference is unexplained.

Extra: An honest unknown is a finding; an invented cause can send later work in the wrong direction.

---

Q: [Ch8 / CI Basics] An evaluation script detects failures and prints them, then ends with a successful `echo`. The required CI check passes. Why?

A: The wrapper returned the `echo` command's exit code `0`, hiding the evaluator's non-zero code.

Extra: CI acts on the exit code, not on the text in the log; this assumes the shell was not set to stop at the first error.

---

Q: [Ch8 / CI Basics] A CI run exits non-zero, yet the change can still be merged. What configuration is missing?

A: The run has not been made a required check for merging.

Extra: A non-zero exit reports failure; repository rules are what turn it into a block.

---

Q: [Ch8 / CI Basics] A provider model is switched outside the repository and no evaluation starts. How do you make the next switch visible to CI?

A: Pin the exact model version in a repository file that the trigger watches.

Extra: A change the trigger does not see starts no run.

---

Q: [Ch8 / Baseline vs Anchor] What is the key difference in how a baseline and an anchor move?

A: The baseline updates after an accepted merge; the anchor moves only when a person moves it.

Extra: The baseline measures the latest step; the anchor measures total change.

---

Q: [Ch8 / Baseline vs Anchor] The gate allows a 2-point drop from baseline. Five accepted changes each lose 1.5 points and are promoted. What happens, and what reveals it?

A: Every change passes while quality falls 7.5 points in total; comparison with the anchor reveals it.

Extra: Each promotion grants a fresh margin, so small losses can accumulate.

---

Q: [Ch8 / CI Basics] A pull request lowers the gate's pass threshold and then passes. Why is the green result insufficient?

A: The change is grading itself, so a human must review the gate edit.

Extra: The same applies to edits of the margin or other gate logic.

---

Q: [Ch8 / Tiered Pipelines] In a commit, merge and release pipeline, which tier first adds the calibrated judge, and which runs the full suite?

A: The merge tier adds the judge; the release tier runs the full suite.

Extra: The commit tier uses cheap code checks, so it cannot see failures that only the judge detects.

---

Q: [Ch8 / Tiered Pipelines] Why should a fast subset oversample critical slices instead of mirroring everyday traffic?

A: It gives more chances to catch failures where they matter most, within a limited budget.

Extra: The subset's overall pass rate then no longer estimates production frequency.

---

Q: [Ch8 / Tiered Pipelines] You run a fast subset hundreds of times. Why does this still not replace the full suite?

A: Repeats never exercise the inputs that were left out.

Extra: The full suite may also differ in evaluators and trial count.

---

Q: [Ch8 / Tiered Pipelines] A failure appears independently in 20% of trials. How much does moving from 1 to 5 trials of that case reduce the chance of never seeing it?

A: From 80% to about 33% (0.8⁵).

Extra: More trials buy detection at higher cost and waiting time; correlated trials would help less.

---

Q: [Ch8 / Tiered Pipelines] You change the prompt and the run finishes unusually fast by reusing cached outputs. What is wrong?

A: The cache holds outputs from the old prompt, so the new system was not evaluated.

Extra: A new prompt or model must invalidate the cached outputs it produced differently.

---

Q: [Ch8 / Tiered Pipelines] A run hits its cost budget after scoring 90% of cases, all passing. Should the gate pass?

A: No. An incomplete run blocks.

Extra: The unrun cases are unknown, and unknown is not a pass.

---

Q: [Ch8 / Production Monitoring] Why can a signal-driven sample, such as user complaints, not tell you the production failure rate?

A: It is selected for signs of trouble, so it does not represent all traffic.

Extra: Use it to find failures to read; use a random sample to estimate rates.

---

Q: [Ch8 / Production Monitoring] A judge passes 80% of a random sample. Its TPR (good passed) is 0.90 and TNR (bad caught) is 0.80. What is the corrected true pass rate?

A: About 85.7%: (0.80 + 0.80 − 1) / (0.90 + 0.80 − 1).

Extra: Report it with an interval, and only trust the correction while TPR and TNR still apply to this traffic.

---

Q: [Ch8 / Drift] Production starts receiving a new input type. Why might the judge's corrected pass rate now mislead?

A: The TPR and TNR measured on old inputs may not hold on the new ones.

Extra: Hand-label the new traffic and recalibrate before relying on the correction.

---

Q: [Ch8 / Drift] CI stays green while users of a new use case are failing. How can both be true?

A: The frozen suite no longer represents the inputs users actually send.

Extra: Green covers only the cases and checks that were run.

---

Q: [Ch8 / Drift] A monitor detects a clear shift in input distribution. What conclusion is justified?

A: That it needs investigation, not yet that users are harmed.

Extra: A shift shows that traffic changed, not that behavior got worse.

---

Q: [Ch8 / Production Monitoring] A small production sample gives a wide interval for the change in failure rate that includes zero. What do you conclude?

A: The result is inconclusive.

Extra: "Inconclusive" means the data cannot settle it, not that nothing changed.

---

Q: [Ch8 / Growing the Suite] You turn a real production failure into a regression case, and it passes on its first run against the unfixed system. What must you do?

A: Fix the case or its check until you have seen it fail on that failure.

Extra: A test never seen to fail has not shown it can detect anything; for intermittent failures, this may take repeated trials.

---

Q: [Ch8 / Suite Versioning] You add harder cases and the pass rate falls, although the system is unchanged. What should happen before this suite gates changes?

A: Publish it as a new version and re-baseline on it.

Extra: Scores from different suite versions are not a like-for-like comparison.

---

Q: [Ch8 / Capstone I: Unseen Spec] On an unfamiliar project, what should you write from the spec before reading any traces?

A: The system's promises, each traced to a spec sentence, with a decision log started.

Extra: This separates what was required from what you merely saw the system do.

---

Q: [Ch8 / Capstone I: Error Analysis] Why record observations on traces before naming failure categories?

A: Early category names steer what you notice and can carry over the last project's assumptions.

Extra: Every failure mode should trace back to quoted evidence or an open code.

---

Q: [Ch8 / Capstone I: Taxonomy] Two open codes describe similar-looking bad answers. What test decides whether to merge them?

A: Whether they share a cause and a fix.

Extra: Similar surface symptoms can need different handlers.

---

Q: [Ch8 / Capstone I: Spec Gaps] A trace shows behavior the spec neither allows nor forbids. What do you do?

A: Log it as a gap and ask the spec owner.

Extra: Labeling it pass or fail on your own creates an unconfirmed requirement.

---

Q: [Ch8 / Capstone I: Synthetic Cases] A dangerous promise has no real traces, so you write synthetic cases. Why must they stay tagged?

A: So they are never read as evidence of how often the failure happens in production.

Extra: Synthetic cases can test whether a failure occurs under chosen inputs, not its prevalence.

---

Q: [Ch8 / Capstone I: Trace Evidence] A required action's log entry is missing, but the run is marked "passed". Why is it not verified?

A: There is no evidence that the action happened.

Extra: Missing evidence should be reported as unverified, never silently counted as success.

---

Q: [Ch8 / Capstone II: Handler Choice] A requirement is too vague to check. What should you ask before reaching for an LLM judge?

A: Whether a design change can make the requirement exactly checkable.

Extra: For example, a required structured field can replace judging intent from free text; if correct behavior is undefined, ask the spec owner.

---

Q: [Ch8 / Capstone II: Fixtures] Why does a check need a should-fail fixture as well as a should-pass fixture?

A: A check that always passes would satisfy the should-pass fixture alone.

Extra: The pair shows both that it accepts good output and that it catches bad output.

---

Q: [Ch8 / Capstone II: Judge Metrics] A judge passes nearly every good output but also passes many bad ones. Which metric is low?

A: TNR, the share of bad outputs caught.

Extra: TPR here means good outputs passed, so it can be high while failures slip through.

---

Q: [Ch8 / Capstone II: Judge Validation] You tune a judge after seeing its test-set errors and re-score that same set. Why is the new number not a clean validation?

A: The test set has influenced the judge, so it is no longer unseen.

Extra: Tune on development data, set the bar beforehand, and use the test set once.

---

Q: [Ch8 / Capstone II: Coverage] Why does adding another judge not automatically add coverage?

A: Without human labels for calibration, you do not know what it actually catches or misses.

Extra: Ask who will label for it, and which failure mode it primarily handles.

---

Q: [Ch8 / Capstone III: Gate Validation] Before a new gate may block merges, what does an A/A run test that planted faults do not?

A: How often it raises a false alarm when nothing meaningful has changed.

Extra: A catch rate means little without its false-alarm rate.

---

Q: [Ch8 / Capstone III: End-to-End Detection] An evaluator flags a planted fault, but the gate still allows the change. Why does the pipeline count as having missed it?

A: Detection is end to end: the gate policy must also act on the evaluator's finding.

Extra: An aggregate margin can absorb a serious broken case.

---

Q: [Ch8 / Capstone III: Gate Policy] A change raises the mean score. What two things must you still inspect?

A: Every critical slice and the list of broken cases.

Extra: Gains elsewhere can hide a serious local regression.

---

Q: [Ch8 / Capstone III: CI Wiring] The gate log prints "FAIL". What must you confirm to show that the block works?

A: That CI actually refused the merge.

Extra: Exit-code handling and required-check settings sit between a printed verdict and enforcement.

---

Q: [Ch8 / Capstone III: Spot Checks] 5% of cases are broken and you spot-check 10 at random. Why is a clean sample weak evidence?

A: You would still see no broken case about 60% of the time (0.95¹⁰).

Extra: This assumes independent random draws; hand-picked checks give no such estimate.

---

Q: [Ch8 / Capstone III: Model Selection] A candidate model ranks higher on a public benchmark. What evidence should decide whether you adopt it?

A: Its results on your inputs against your requirements, including critical slices.

Extra: A public ranking measures a different task mix and standard.

---

Q: [Ch8 / Capstone III: Defense] When defending an evaluation system, what should you state besides what it would likely catch?

A: What it might miss and what it cannot see, with evidence for each claim.

Extra: A green result means no detected drop within scope, not that the system is safe.
