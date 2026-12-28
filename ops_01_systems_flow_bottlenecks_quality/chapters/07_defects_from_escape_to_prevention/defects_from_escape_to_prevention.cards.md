---
deck: Learning::ops_01_systems_flow_bottlenecks_quality
tags: [weave, ch07]
status: draft
---

Q: [Ch07 / Escape and Cost] Why does a wrong label tend to cost more per item the further it travels from where it was made?

A: More work and possible harm build up around it, so finding and correcting it takes more.

Extra: This is a tendency, not a fixed multiplier. Trace the actual path to see what each catch point costs.

---

Q: [Ch07 / Detection Delay] A labeller starts printing a wrong price at 9:00 and makes 40 items an hour. The source hears of it at 11:30, and the fault persists throughout. How many bad items exist?

A: 100 (40 per hour × 2.5 hours).

Extra: Detection delay runs from the first bad item until the source finds out, not until someone downstream first sees it.

---

Q: [Ch07 / Detection Delay] Why can shrinking the pile in front of a check reduce the number of defects, even if the check is no more accurate?

A: Items reach the check sooner, so the source can learn of a persisting fault and fix it sooner.

Extra: This depends on the result being reported back promptly. Slow feedback can erase the gain.

---

Q: [Ch07 / Final Inspection] A team proposes a final inspection as its guarantee of quality. What are the two limits of that guarantee?

A: It can miss defects, and it finds them only after they have been made.

Extra: Catching a defect protects what lies downstream but does not by itself remove its cause.

---

Q: [Ch07 / Compounded Yield] A path has three steps, each with 90% first-pass yield on problem-free arrivals. What share of items gets through without any redo?

A: About 73% (0.9 × 0.9 × 0.9).

Extra: Multiply along the path. Averaging the step yields hides the accumulation.

---

Q: [Ch07 / First-Pass Yield vs Final Quality] Every shipped order is correct. Why does this not show that first-pass yield is high?

A: Orders may have been redone before shipping. First-pass yield counts only those that needed no redo.

Extra: "Everything ships correct, but we're behind" is a cue to look for redo loops.

---

Q: [Ch07 / Redo Capacity] Why does a successful redo still have a cost?

A: It uses capacity on an extra attempt without adding another finished item.

Extra: The cost matters most for output when the redo takes bottleneck time.

---

Q: [Ch07 / Yield and Bottleneck] Step A can finish 60 good items an hour with no redos. Step B can make 66 attempts an hour, but each item needs 1.2 attempts on average. Which limits good output?

A: Step B, at 55 good items an hour (66 ÷ 1.2).

Extra: Compare good items per hour, not attempts per hour.

---

Q: [Ch07 / Defect Priority] You want more output. Why might a less frequent defect deserve fixing before a more frequent one?

A: Its redos may use bottleneck time, while the frequent defect's redos use only spare capacity.

Extra: This ranking is for output. Severity or customer harm can change the priority.

---

Q: [Ch07 / Run Chart] What is the difference between common-cause and special-cause variation?

A: Common cause is the process's usual wobble. Special cause is a distinct change from it.

Extra: A special cause can be helpful as well as harmful, and a signal does not identify what it is.

---

Q: [Ch07 / No Signal] A run chart shows no signal, but the defect level is unacceptably high. What should you do?

A: Change the process itself instead of reacting to individual points.

Extra: A stable process can be consistently poor. No signal also does not prove that nothing changed.

---

Q: [Ch07 / Tampering] Why can correcting a process after every ordinary high or low result widen its spread?

A: Each adjustment carries the last random deviation into the next result, adding it to the new wobble.

Extra: For independent wobble, fully correcting each deviation widens the spread.

---

Q: [Ch07 / Testing a Change] After changing a process, why extend the earlier median forward instead of recalculating it at once?

A: The earlier median is the baseline that shows whether results have shifted after the change.

Extra: Recalculating with the new points pulls the median toward them and can hide the shift.

---

Q: [Ch07 / Containment vs Adjustment] A serious defect appears, but the run chart shows only ordinary frequency variation. What needs immediate action, and what should not be tweaked in response to that one point?

A: Contain the bad item to protect the customer. Do not adjust the process on that point alone.

Extra: A stable defect rate can still be unacceptable and call for a deliberate process change.

---

Q: [Ch07 / Causal Analysis] An incident report ends with "the operator was careless." What test shows whether the setup deserves investigation?

A: Imagine a different person in the same setup and ask whether the same error could happen.

Extra: Look at design, workload, information and incentives. Human error is where the questions start.

---

Q: [Ch07 / Occurrence vs Escape] A defective order reaches a customer. Why is explaining how the error was made not enough?

A: You must also explain why it was not caught.

Extra: Making the defect and letting it escape can have different causes and need different fixes.

---

Q: [Ch07 / Shared Conditions] Why might three safeguards give less protection than their number suggests?

A: One shared condition, such as rushing, can weaken all of them at once.

Extra: A single chain of whys can miss this. Ask what else had to be true.

---

Q: [Ch07 / Fix Strength] A form warns "enter the unit" in one version and will not submit without a unit in another. Why is the second fix stronger?

A: It blocks the wrong action instead of relying on attention and memory.

Extra: A required field forces an entry, not a correct one.

---

Q: [Ch07 / Force vs Eliminate] What separates forcing a transcription step to be checked from eliminating that step?

A: Forcing stops a detected error from continuing. Elimination removes that chance of transcription error.

Extra: Whatever replaces the step still needs checking for new ways to fail.

---

Q: [Ch07 / Stop-and-Signal] How can stopping a line increase its long-run good output?

A: The stop brings help to remove the cause, leading to fewer later stops and defects.

Extra: Stopping and then restarting without removing the cause does not earn this gain.

---

Q: [Ch07 / FMEA Timing] A clinic is about to introduce a new sample-labelling process. Why build the FMEA before the first sample rather than after the first mix-up?

A: It lets the team find and reduce likely failures before anyone is harmed by them.

Extra: Revisit the table when the process changes. It is a working design tool, not a form to file.

---

Q: [Ch07 / FMEA Chain] In "similar bottles → wrong ingredient added → customer has an allergic reaction", which part is the failure mode?

A: Wrong ingredient added.

Extra: The chain runs cause → failure mode → effect.

---

Q: [Ch07 / FMEA Detection] Why is a D score of 9 worse than a D score of 2?

A: A higher D means the failure is harder to catch.

Extra: Better checks lower D. They do not make the effect less severe.

---

Q: [Ch07 / FMEA Ratings] A team adds an automatic scanner that catches wrong labels but changes nothing else. Which rating should improve: S, O or D?

A: D, because the failure is now easier to catch.

Extra: Prevention lowers O. Only a change to the effect lowers S.

---

Q: [Ch07 / RPN Boundary] A row has severity 9 but a low RPN because it is rare and easy to detect. Why act on it anyway?

A: A severity of 9 or 10 calls for action regardless of the overall score.

Extra: RPN = S × O × D, and multiplying can hide a severe effect behind low O or D.

---

Q: [Ch07 / FMEA and Buffers] Why is adding extra stock not automatically a risk reduction?

A: It can also create new chances for failure, such as added delay or handling.

Extra: Ask what the buffer protects against and what it adds to delay, workload and reliance on others.
