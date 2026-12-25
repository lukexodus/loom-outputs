---
deck: Learning::aieng_01_llm_evaluation_and_reliability_engineering
tags: [weave, ch00]
status: draft
---

Q: [Ch00 / Raw replies] Why store a suspicious model reply raw in a variable before cleaning or inspecting it?
A: So the evidence stays unchanged and every later check runs against what the model actually returned.
Extra: Early cleanup can remove the very defect, such as stray spaces, that caused the failure.

---

Q: [Ch00 / Python comparisons] `reply` and `"yes"` look identical when printed and both are strings, yet `reply == "yes"` is `False`. What do you check next?
A: Compare their lengths with `len` to find hidden extra characters, such as spaces or a newline.
Extra: `==` compares every character, including ones that are hard to see.

---

Q: [Ch00 / Python errors] How does a `SyntaxError` differ from an error raised while the script is running, in terms of earlier output?
A: A `SyntaxError` stops the file before any line runs. A runtime error keeps the output already produced and skips the rest.
Extra: Python must be able to parse the file before it can execute it.

---

Q: [Ch00 / Containers] You need to keep one reply's ID, text and verdict together, each retrievable by name. List or dictionary?
A: Dictionary.
Extra: A dictionary labels facts about one item, while a list keeps many items in order.

---

Q: [Ch00 / Loop counters] A loop over 20 replies sets `fails = 0` inside the loop body, before the `if`. What does `fails` describe afterward?
A: Only the last reply.
Extra: Each pass erases the earlier matches and no error warns you, so initialize before the loop.

---

Q: [Ch00 / Text-match checks] A check fails any reply containing "guarantee". The reply says "We cannot guarantee delivery dates." What kind of error can this produce?
A: A false alarm, if the rule was meant to catch only promises.
Extra: Matching a word does not establish what the sentence means.

---

Q: [Ch00 / Slices] The total pass count rose after a prompt change. Why can you still not conclude that nothing got worse?
A: Gains in some topics can hide losses in another.
Extra: Compare the slices you care about, not only the total.

---

Q: [Ch00 / Functions] A check function prints `True` or `False` but never returns it. Why can the program not use its verdict?
A: The function hands back `None`; printing only displays the value to you.
Extra: `return` is what makes a result available to `assert`, counters and other code.

---

Q: [Ch00 / Assert] An `assert` on your check runs silently. What has been established?
A: Only that this one comparison was true.
Extra: It says nothing about other inputs, and a weak expectation can also pass silently.

---

Q: [Ch00 / Should-fail examples] For a should-fail reply, should the `assert` itself crash when the check works correctly?
A: No. The check returns the failing verdict, which matches your expectation, so the `assert` is silent.
Extra: "Should-fail" describes the reply's label, not the test's execution.

---

Q: [Ch00 / Test design] Why write down an example's expected label before running the check on it?
A: So the check's output cannot steer what you decide the correct answer is.
Extra: Label first, predict second, run third.

---

Q: [Ch00 / Regression] You edit a check to catch a new bad reply, and it now catches it. What must you do before trusting the edit?
A: Rerun all saved examples, both old and new.
Extra: A fix for one case can silently break an earlier should-pass or should-fail case.

---

Q: [Ch00 / CSV parsing] Why does `line.split(",")` fail on a reply log when the `csv` module does not?
A: `split` also cuts at commas inside quoted fields.
Extra: Model replies often contain commas, which are data rather than column boundaries.

---

Q: [Ch00 / CSV types] A CSV cell reads `false`. Why is `bool(cell)` the wrong conversion?
A: It returns `True`, because the cell is a non-empty string.
Extra: Compare the text against the accepted values explicitly and reject anything else.

---

Q: [Ch00 / Missing data] A row's score cell is blank. Why record `None` with a reason instead of `0`?
A: `0` would turn an unknown score into a claimed failing or lowest score.
Extra: Missing values must stay visibly missing, or they distort later counts and rates.

---

Q: [Ch00 / Row accounting] A log has 50 data rows; you load 46 records and list 3 rejections with reasons. What does this tell you?
A: One row was lost silently, so the loader has a bug.
Extra: Every input row must end up either accepted or rejected with a reason.

---

Q: [Ch00 / Validation] `json.loads` succeeds on a cell. Why is that not enough to accept the record?
A: Valid JSON can still have the wrong shape, keys or value types.
Extra: Parsing checks syntax; validation checks what your program requires.

---

Q: [Ch00 / Rerun variation] Why can two reruns of the same request differ completely after starting with similar text?
A: Tokens are drawn one at a time, and one different early draw changes the context for all later ones.
Extra: Sampling variation can therefore compound through a reply.

---

Q: [Ch00 / Temperature] You set temperature to 0. Can your evaluation assume identical replies on every rerun?
A: No. It usually reduces variation but does not guarantee identical output.
Extra: Some models and API versions also reject the `temperature` setting altogether.

---

Q: [Ch00 / Truncation] A reply ends halfway through a JSON object. Which response field do you inspect to see whether the token cap caused it?
A: `stop_reason`.
Extra: A cap-truncated reply is a different failure from a finished reply with bad formatting.

---

Q: [Ch00 / Secrets] Your API key appears in a shared screenshot. Why is deleting the screenshot not enough?
A: The key may already have been copied, so revoke it in the provider's console.
Extra: A leaked key stays usable until it is revoked or expires.

---

Q: [Ch00 / Reruns vs coverage] You rerun one user message 100 times and it always passes. What can you conclude about other messages?
A: Nothing directly.
Extra: Reruns probe variation for one input, not performance across inputs.

---

Q: [Ch00 / Estimation] You get 18 passes on 20 graded cases. Why should you not report the system's true pass rate as exactly 90%?
A: 90% is the observed rate of this sample; another draw of cases and replies could give a different rate.
Extra: The true rate is the long-run figure for one fixed setup.

---

Q: [Ch00 / Independence] Why are 10 rephrasings of one question weaker evidence than 10 separate real cases?
A: Their results tend to succeed or fail together, so they carry less independent information.
Extra: The simple sampling simulation assumes one result does not affect another.

---

Q: [Ch00 / Representativeness] You evaluate a customer bot on 5,000 questions written by engineers. Why might the pass rate mislead despite the large count?
A: It estimates performance on engineers' questions, not customers' questions.
Extra: More cases reduce sampling noise but do not fix a wrong source.

---

Q: [Ch00 / Confusion matrix] The positive class is "bad reply". The check flags a reply that is truly good. Which cell is it?
A: False positive.
Extra: "Positive" reports what the check said, and "false" says that it was wrong.

---

Q: [Ch00 / Error costs] With "bad reply" as positive, how does the harm from a false negative differ from a false positive?
A: A false negative lets a bad reply through; a false positive holds back a good one.
Extra: Counting both only as "errors" hides which cost you are paying.

---

Q: [Ch00 / Unreadable labels] Why should an unreadable truth label be skipped and counted rather than handled by the final `else` branch?
A: The `else` branch would silently assign it a real class and corrupt that cell.
Extra: TP + FP + FN + TN + skipped must equal the rows in the log.

---

Q: [Ch00 / LLM judges] A judge model marks a reply as hallucinated. Why is that not yet a truth label?
A: The judge is itself a check that can make false positives and false negatives.
Extra: Test its verdicts against trusted labels before relying on them.

---

Q: [Ch00 / Recall] With "bad" as positive, TP=4, FN=1, FP=6, TN=39. What is recall?
A: 4 / (4 + 1) = 80%.
Extra: Recall divides by the truly bad items.

---

Q: [Ch00 / Precision] With "bad" as positive, TP=4, FN=1, FP=6, TN=39. What is precision?
A: 4 / (4 + 6) = 40%.
Extra: Precision divides by the flagged items.

---

Q: [Ch00 / TNR] A release owner asks, "What share of good replies does the check let through?" Which metric answers this?
A: TNR, which is TN / (TN + FP).
Extra: Its denominator is the truly good items.

---

Q: [Ch00 / Accuracy trap] Only 5 of 50 replies are bad. Why can a check that flags nothing still look strong?
A: It scores 45/50 = 90% accuracy while catching none of the bad replies.
Extra: When failures are rare, recall has little weight in accuracy.

---

Q: [Ch00 / Metric trade-offs] You keep all old flags and add more, on the same rows and labels. Why can recall not fall?
A: Every truly bad item already caught stays caught, and the number of truly bad items is unchanged.
Extra: TNR, by contrast, can hold or fall because extra flags may hit good items.

---

Q: [Ch00 / Precision movement] Old precision is 60%, and only 30% of the newly added flags are truly bad. What happens to precision?
A: It falls.
Extra: Precision rises only if the new flags are bad more often than the old precision.

---

Q: [Ch00 / Undefined rates] A check flags nothing. Why is its precision not 0%?
A: The denominator, the number of flagged items, is zero, so precision is undefined.
Extra: There are no flags whose correctness could be measured.

---

Q: [Ch00 / Bootstrap replacement] Why would resampling all rows without replacement fail to show how a pass rate varies?
A: Each redraw is the same rows reordered, so the pass rate never changes.
Extra: Replacement lets rows repeat or be left out while the sample size stays fixed.

---

Q: [Ch00 / Bootstrap rows] Why resample whole rows instead of resampling truth labels and check verdicts separately?
A: Separate draws break the pairing between each item's truth and its verdict.
Extra: TP, FP, FN and TN only exist for labels that belong to the same item.

---

Q: [Ch00 / Bootstrap replicates] You raise the number of replicates from 10,000 to 1,000,000 on the same 40 rows. Why does this add no evidence about the system?
A: Every replicate is redrawn from the same 40 observations.
Extra: More replicates reduce simulation noise, not uncertainty from having few cases.

---

Q: [Ch00 / Seeds] What does setting a random seed buy you in a bootstrap analysis, given the same code and data?
A: Repeatable results.
Extra: Repeatable does not mean correct; a buggy or biased analysis reproduces too.

---

Q: [Ch00 / Percentile interval] You have 10,000 bootstrap pass rates. How do you get a 95% percentile interval?
A: Sort them and take the 2.5th and 97.5th percentiles.
Extra: This keeps the middle 95% and leaves 2.5% in each tail.

---

Q: [Ch00 / Confidence meaning] What does the "95%" in a 95% confidence interval describe?
A: The approximate long-run share of samples for which the method's interval captures the true rate.
Extra: It is not a 95% forecast range for future evaluation scores.

---

Q: [Ch00 / Interval width] You want a confidence interval about half as wide. Roughly how many more cases do you need?
A: About 4 times as many cases in total.
Extra: Width shrinks roughly with the square root of the sample size.

---

Q: [Ch00 / Degenerate interval] All 15 cases pass, giving a percentile bootstrap interval of 100% to 100%. Why is this not certainty?
A: Resampling all passes can only produce passes, even if the system could fail on unseen cases.
Extra: The bootstrap cannot create an outcome that is absent from the sample.

---

Q: [Ch00 / Interval limits] An overall pass rate has a narrow confidence interval. Why can this not reveal that many of the verdicts are wrong?
A: The bootstrap resamples the recorded verdicts and treats them as given.
Extra: A narrow interval reflects low resampling spread, not accurate grading.
