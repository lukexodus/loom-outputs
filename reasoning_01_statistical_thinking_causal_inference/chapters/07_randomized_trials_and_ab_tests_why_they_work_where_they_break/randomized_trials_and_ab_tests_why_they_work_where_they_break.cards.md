---
deck: Learning::reasoning_01_statistical_thinking_causal_inference
tags: [weave, ch07]
status: draft
---

Q: [Ch07 / Cutting arrows] Why can't a hidden trait such as motivation confound treatment that was assigned by coin flip?
A: The coin replaces the causes of treatment, so motivation no longer influences who is assigned to it.
Extra: Motivation can still affect the outcome, but confounding needs a link to treatment as well.

---

Q: [Ch07 / Sampling vs assignment] Researchers randomly sample 2,000 adults, then record who chooses to take vitamins. Why is the vitamin comparison still open to confounding?
A: People were randomly selected for study but not randomly assigned to vitamins.
Extra: Random sampling supports generalizing to a population; random assignment supports the causal comparison.

---

Q: [Ch07 / Balance] A 20-person coin-flip trial ends up with noticeably older people in one arm. Does that show randomization failed?
A: No. Randomization balances traits on average, and a single deal can be lopsided by luck.
Extra: A fair procedure does not guarantee that this particular estimate is free of chance imbalance.

---

Q: [Ch07 / Noise vs bias] Why does making a biased comparison much larger fail to repair it?
A: More data shrinks random noise, but the systematic difference remains.
Extra: The result can become a very precise wrong answer.

---

Q: [Ch07 / p-value] A randomized A/B test reports p = 0.03. What does the 0.03 describe?
A: If there were no true effect and the test's assumptions held, a result at least this extreme would occur about 3% of the time.
Extra: It is not the probability that the effect is real, and it does not certify the design.

---

Q: [Ch07 / Placebo effect] A pain trial has a real-pill arm, a sugar-pill arm, and a no-pill arm. Which comparison estimates the placebo effect?
A: Sugar pill minus no pill.
Extra: The no-pill arm accounts for changes that would happen without any pill, such as natural recovery.

---

Q: [Ch07 / Ingredient effect] In a blinded trial, 60% recover on the real pill and 45% on an identical sugar pill. What is the estimated contribution of the ingredient?
A: 15 percentage points, not the full 60%.
Extra: This reading depends on blinding holding and on the gap being more than luck.

---

Q: [Ch07 / Blinding the scorer] A randomized trial hides group membership from patients, but the doctor scoring their skin knows it. What can still go wrong?
A: The doctor's expectations can tilt recorded scores differently by group.
Extra: The coin cannot prevent bias that enters when outcomes are scored afterward.

---

Q: [Ch07 / Participant vs scorer] How does a participant knowing their group threaten a trial differently from a scorer knowing it?
A: The participant's knowledge can change what happens; the scorer's knowledge can change what gets written down.
Extra: After the flip, ask who knew and what that knowledge could affect.

---

Q: [Ch07 / Post-assignment filtering] Why can dropping people who ignored their assigned treatment bias a randomized comparison?
A: Following instructions may depend on hidden traits that also affect the outcome.
Extra: Selecting on later behavior can make the remaining groups unlike each other.

---

Q: [Ch07 / Intention-to-treat] Half of new users are assigned a tutorial, but only 40% of them open it. Which groups preserve the randomized comparison?
A: Everyone assigned the tutorial versus everyone assigned no tutorial, whether or not it was opened.
Extra: Openers selected themselves, and their counterparts in the control group cannot simply be picked out.

---

Q: [Ch07 / Offer vs use] A trial randomly offers free gym passes and analyzes everyone as assigned. What effect does it estimate?
A: The effect of being offered a pass.
Extra: It does not by itself give the effect of actually going to the gym.

---

Q: [Ch07 / Diluted harm] Most people assigned a drug never took it, and the as-assigned analysis finds no clear increase in side effects. Why is that weak reassurance?
A: Non-use can dilute harm among takers and make it harder to detect.
Extra: Non-compliance can water down benefits and harms alike.

---

Q: [Ch07 / Attrition] Why does listing dropouts in their assigned groups not solve missing outcomes?
A: Their results are still unknown, so the comparison must rely on those observed or on assumptions about the missing.
Extra: Intention-to-treat requires follow-up of outcomes, even for people who quit the treatment.

---

Q: [Ch07 / Safe vs unsafe slicing] In an A/B test, why is filtering by age at sign-up safer than filtering by logins during the test?
A: Sign-up age was fixed before assignment, while the assigned version can change login behavior.
Extra: Trying many pre-assignment slices still raises the chance of a false alarm.

---

Q: [Ch07 / Adjustment vs coin] An observational study "controlled for" age and income. What protection does randomization offer that this adjustment does not?
A: It also balances unrecorded traits on average.
Extra: Adjustment can only work with the traits that were listed and measured.

---

Q: [Ch07 / Spillover] A ride app randomly gives some riders a discount, and all riders share the same drivers. How could this inflate the measured lift in completed rides?
A: Discounted riders take up more drivers, leaving control riders with fewer completed rides.
Extra: Ask whether each person would still get the same benefit if everyone were treated.

---

Q: [Ch07 / Cluster randomization] A new feature spreads its effects among people in the same city. What should be randomized, if cities interact little?
A: Whole cities.
Extra: Put the cluster boundary where sharing mostly stops, since remaining leakage can still bias the result.

---

Q: [Ch07 / Cluster noise] Why can a test with a million users in only 10 randomized cities still be noisy?
A: Only 10 units were assigned by chance, and users in the same city tend to share influences.
Extra: Adding users within those cities does not replace adding independent cities.

---

Q: [Ch07 / Audit assignment] An "A/B test" finds that users who switched to layout B bought more than users who kept A. Why is this not a randomized comparison?
A: Users chose their own layout.
Extra: Ask who decided each unit's version; the label "A/B test" is not a method.

---

Q: [Ch07 / Split check] A test planned as 50/50 assigns 10,000 users but records 5,300 in A and 4,700 in B. What should you do before trusting the lift?
A: Investigate the split: A's share is 3 points from 50%, three times the 1-point luck margin.
Extra: The shortcut 1/√n approximates the 95% margin on one arm's share for a 50/50 plan only.

---

Q: [Ch07 / Optional stopping] Why does checking a standard A/B test daily and stopping at the first p < 0.05 inflate false alarms?
A: Each look gives luck another chance to cross the threshold.
Extra: Fix the end rule in advance or use a method designed for repeated looks.

---

Q: [Ch07 / Test span] A lift is large in days 1–3 and nearly gone by day 14. Why is the 3-day figure a poor basis for launch?
A: The early effect may not last.
Extra: Run the full planned weeks so that fading effects and day-of-week differences can show.

---

Q: [Ch07 / Guardrails] A new checkout raises purchases but pushes refunds past a preset harm limit. Should the purchase lift alone decide the launch?
A: No. Resolve the guardrail breach before shipping.
Extra: A rise in the main metric does not cancel harm elsewhere.

---

Q: [Ch07 / Internal vs external validity] A trial gives a fair estimate for its participants. What separate question does external validity ask?
A: Whether that effect carries to the people and conditions you care about.
Extra: Random assignment alone does not establish transfer.

---

Q: [Ch07 / Transporting effects] When should a different mix of people lead you to expect a different average effect?
A: When the traits that differ also change the size of the effect.
Extra: A population difference matters for transfer when it bears on how the treatment works.

---

Q: [Ch07 / Dose] A randomized trial finds that 10 mg helps. Why does it not show that 40 mg helps more?
A: The 40 mg dose was not tested; benefit might level off or harm might grow.
Extra: A larger sample at 10 mg adds no direct evidence about 40 mg.

---

Q: [Ch07 / Surrogate outcome] A drug improves a blood marker associated with heart attacks. Why is that not enough to show it prevents them?
A: The drug may change the marker without producing the expected change in heart attacks.
Extra: Count heart attacks, or show that the marker link holds for this kind of treatment.

---

Q: [Ch07 / Limits of experiments] You cannot ethically assign people to smoke. Does that make smoking's causal effect unknowable?
A: No. Other designs and lines of evidence can support a causal conclusion, with their assumptions examined.
Extra: Some questions cannot be randomized for ethical or practical reasons.
