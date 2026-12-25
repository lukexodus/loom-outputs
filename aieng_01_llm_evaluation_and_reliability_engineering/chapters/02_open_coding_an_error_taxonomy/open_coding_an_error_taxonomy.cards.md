---
deck: Learning::aieng_01_llm_evaluation_and_reliability_engineering
tags: [weave, ch02]
status: draft
---

Q: [Ch2 / Open coding] Why write free-form notes on new traces instead of ticking a predefined failure checklist?
A: A checklist mainly finds what you already expected. Open notes can expose problems nobody has named yet.
Extra: Category names come after observations, so the categories are shaped by this application's failures.

---

Q: [Ch2 / Open coding] A note says "the model hallucinated the refund policy." How does a usable open code differ?
A: It states which words appeared, in which step, and what source or requirement they conflict with.
Extra: "Hallucination" is a verdict that another reader cannot check without the comparison behind it.

---

Q: [Ch2 / Open coding] A booking bot searches the wrong date, gets no slots, then tells the user the venue is full. Which event should the trace's note center on?
A: The search using the wrong date.
Extra: It is the first upstream failure, and the false "full" reply follows from it.

---

Q: [Ch2 / Open coding] A final reply looks correct. Why still inspect the tool inputs and earlier steps?
A: A correct-looking reply can hide a wrong action or a result reached by chance.
Extra: For example, the bot may confirm the right date in its reply after sending a different date to the booking tool.

---

Q: [Ch2 / Open coding] "The tool returned an empty list" vs "the database was probably down": how should the note treat these?
A: Record the first as an observation and label the second separately as a guess.
Extra: A guess recorded as fact can send the fix to the wrong component.

---

Q: [Ch2 / Open coding] A tool result is cut off in the log just before the price. The reply states a price. What can you conclude about the price's accuracy?
A: Nothing from this trace; it cannot be judged.
Extra: Missing data is neither evidence of fabrication nor evidence of correctness.

---

Q: [Ch2 / Sampling] What separates a random review sample from a signal-driven sample?
A: In a random sample, chance picks and every trace in the pool is equally likely; in a signal-driven one, a complaint, retry or outlier picks.
Extra: Signals help you discover failures, while random draws support estimates of how often they happen.

---

Q: [Ch2 / Sampling] Why can reading only complaint traces miss an important failure entirely?
A: Users may not notice the problem, or may not mind it enough to complain.
Extra: A confidently stated wrong fact can produce a satisfied user and no signal.

---

Q: [Ch2 / Sampling] A team reads 100 traces chosen for user retries and finds 40 wrong-date failures. Why is 40% not the production rate?
A: Selection depended on trouble, so failing traces could be over-represented.
Extra: Mixing sources is fine for reading, but count prevalence only from the random draw.

---

Q: [Ch2 / Sampling] You estimate a 10% failure rate from a random sample of last week's English-language traces. Does it apply to this week's Tagalog users?
A: No, not without sampling that population.
Extra: A random estimate describes only the pool it was drawn from.

---

Q: [Ch2 / Sampling] Requests that crash are never written to the log. Can a larger random sample of the log reveal how often crashes happen?
A: No. Those requests are absent from the pool.
Extra: The fix is in instrumentation, because sample size cannot repair a coverage gap.

---

Q: [Ch2 / Sampling] A latency column mixes "2.1", "2100ms" and blanks. Why can this distort a latency flag but not a random draw over all rows?
A: The flag depends on reading the values correctly, while the random draw ignores them.
Extra: Unparsed values can silently drop slow traces from the flagged set.

---

Q: [Ch2 / Axial coding] One trace cancels the wrong booking; another refuses a valid cancellation. Why should "cancellation problems" not yet be a failure mode?
A: It groups by topic, and the two failures may need different fixes.
Extra: Write each fix separately and compare them before merging.

---

Q: [Ch2 / Axial coding] A sauna booking and a tennis booking both fail because relative dates are resolved in the wrong time zone. One mode or two?
A: One mode.
Extra: The same part of the system broke and the same remedy applies, despite unrelated topics.

---

Q: [Ch2 / Axial coding] Why is "improve the prompt" a poor test of whether two notes belong together?
A: It is vague enough to fit almost any failure, so it cannot separate them.
Extra: A useful fix names a specific change that could succeed on one note and fail on another.

---

Q: [Ch2 / Axial coding] Several traces show wrong prices, and you suspect a stale cache. What status should "stale cache" have?
A: A hypothesis until a fix or direct evidence confirms it.
Extra: Name the mode after what the traces show, so it survives if the suspected cause is wrong.

---

Q: [Ch2 / Axial coding] One note fits none of your groups. What should you do with it?
A: Keep it on its own instead of forcing it into the nearest group.
Extra: Forced fits blur a definition and can hide a rare mode.

---

Q: [Ch2 / Codebook] A mode's name seems self-explanatory. How can you test whether its definition is usable?
A: Have another person apply the entry to a borderline trace.
Extra: Easy cases rarely reveal where two readers draw the line differently.

---

Q: [Ch2 / Codebook] Why is "mark yes if the reply contains 'sorry'" a weak rule for a failure to complete a task?
A: It tracks a keyword instead of what happened to the task.
Extra: An apology can follow a success, and a failure can come with no apology.

---

Q: [Ch2 / Codebook] A rule asks whether the bot got user consent, but the consent step is missing from the trace. What label applies?
A: "Can't tell."
Extra: A missing record does not show that the step never happened.

---

Q: [Ch2 / Codebook] Two careful readers disagree on whether offering an unrequested alternative is a failure, and the spec says nothing. What has this exposed?
A: A specification gap.
Extra: Get the requirement decided, then write it into the codebook entry.

---

Q: [Ch2 / Codebook] Of 100 traces, two readers both mark "no" on 90, both mark "yes" on 2 and disagree on 8. Why is 92% agreement not reassuring?
A: Of the 10 traces that either reader marked "yes", they share only 2.
Extra: With rare modes, matching "no" labels can dominate raw agreement.

---

Q: [Ch2 / Codebook] Two readers agree on every label. What does this still not establish?
A: That the rule captures the actual requirement.
Extra: Both can consistently apply the same wrong rule.

---

Q: [Ch2 / Saturation] You revise a mode's definition but add no new mode names. Why can the quiet streak not simply continue?
A: Earlier labels may now be wrong under the new definition.
Extra: Re-code, recount and restart the streak.

---

Q: [Ch2 / Saturation] A mode occurs in 2% of the pool. What is the chance that 50 independent random traces contain none?
A: $0.98^{50} \approx 36\%$.
Extra: A quiet run can easily miss a rare mode, since the miss probability is $(1-p)^n$.

---

Q: [Ch2 / Saturation] New-mode counts quickly fall to zero while reading only weekday mobile traces. Why is stopping premature for the whole application?
A: Failures specific to the unsampled traffic have had no chance to appear.
Extra: Saturation is relative to what you sampled, not proof that every failure was found.

---

Q: [Ch2 / Prevalence] Why give each failure mode its own yes/no column instead of one "failure type" column?
A: One trace can exhibit several modes, and a single column hides co-occurrence.
Extra: Still avoid counting a downstream symptom again if it is only the effect of one upstream failure.

---

Q: [Ch2 / Prevalence] In 100 random traces, a column has 12 yes, 68 no and 20 blank. What is the observed prevalence among judged traces?
A: $12/80 = 15\%$.
Extra: Blank means unjudged, not "no", and the estimate can be biased if unjudged traces differ systematically.

---

Q: [Ch2 / Prevalence] A mode appears in 0 of 80 judged traces. Why is a percentile bootstrap interval of 0% to 0% misleading?
A: Every resample also has zero cases, although the true rate may be above zero.
Extra: The interval collapses because resampling cannot create an outcome absent from the data.

---

Q: [Ch2 / Priority] Mode A is in 12% of traces with severity 2. Mode B is in 3%. At what severity does B tie A?
A: Severity 8.
Extra: $100 \times 0.12 \times 2 = 24$, so any weight above 8 makes B rank higher.

---

Q: [Ch2 / Priority] A 95% prevalence interval is narrow. Which uncertainty in the priority score can it still not reflect?
A: Whether the severity weight is justified.
Extra: Vary the disputed weights and check whether the ranking changes.

---

Q: [Ch2 / Priority] A common formatting preference outscores a rare, confirmed action that cannot be undone. Which goes first?
A: The irreversible violation.
Extra: Confirmed injury or irreversibility overrides the weighted score.

---

Q: [Ch2 / Transfer] You move from a booking bot to a medical-intake assistant. Why not start with the booking bot's taxonomy?
A: It would steer you toward old categories and away from this application's failures.
Extra: Read the new specification first, then its traces.

---

Q: [Ch2 / Transfer] A codebook rule changes in a way that could flip labels. Which already-judged labels must be revisited?
A: The labels in that mode's column, under the new codebook version.
Extra: Record the change in a changelog so that counts from different rules are not mixed.

---

Q: [Ch2 / Transfer] The application's tools and prompt have changed since prevalence was measured. What sample do you need for the current rate?
A: A fresh random sample from the changed application.
Extra: Old traces describe the old system, even when the codebook still applies.
