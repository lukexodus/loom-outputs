---
deck: Learning::reasoning_01_statistical_thinking_causal_inference
tags: [weave, ch08]
status: draft
---

# [Inference] This label covers the whole response. I built these cards from your unit anchors; the Extra lines and scenarios are my own reasoning, and scenario numbers are invented. I cannot verify that they match the full chapter.


Q: [Ch08 / Confounder] Coffee drinkers get more of a disease. What must be true of smoking for it to confound this comparison?
A: It must differ between drinkers and non-drinkers, and affect the disease by a route that does not result from coffee.
Extra: A trait that differs between groups but cannot reach the outcome cannot create the gap.

---

Q: [Ch08 / Natural experiment] A city adopts a program, and each neighborhood chooses whether to join. Why is this a weak natural experiment?
A: The neighborhoods could steer their exposure, so their traits may drive both joining and the outcome.
Extra: A new policy creates as-if random sorting only if something unrelated to the outcome decides who is exposed.

---

Q: [Ch08 / Balance check] Why compare groups on traits fixed *before* the sorting rather than traits measured afterward?
A: Later traits may have been changed by the exposure itself.
Extra: A gap in a later trait could be an effect of treatment, so it does not show that the sorting was unfair.

---

Q: [Ch08 / Balance check limits] Winners and losers match on age and income. What does this leave open?
A: They may still differ on traits that were not measured.
Extra: Balance on observed traits supports the as-if random story but cannot prove it.

---

Q: [Ch08 / Lottery within ticket type] Some people buy more lottery tickets than others. Why compare winners with losers who held the same number of tickets?
A: Ticket count changes the chance of winning and may reflect traits that also affect the outcome.
Extra: Among people with the same odds, the draw decides who wins.

---

Q: [Ch08 / Sample size vs bias] A self-selected comparison grows from 1,000 to 1,000,000 people. What improves, and what does not?
A: Random noise shrinks; the bias from self-selection does not go away.
Extra: More people chosen the same way give a more precise version of the same mixed comparison.

---

Q: [Ch08 / p-values and design] A comparison of volunteers and non-volunteers gives p < 0.05. Why is causation still unsettled?
A: The p-value does not test who chose or whether the groups were comparable.
Extra: A confounder can produce a gap that is very unlikely to be luck alone.

---

Q: [Ch08 / Cutoff comparison] Why compare people just above and just below a scholarship line instead of everyone above and below?
A: People near the line should be similar, while people far apart may differ greatly in preparation.
Extra: Preparation affects both score and graduation; widening the comparison lets more of that difference in.

---

Q: [Ch08 / Gaming the cutoff] Students who know the line can retake a test until they pass. Why can this break the comparison?
A: Traits such as persistence may decide which side they land on and also affect graduation.
Extra: The danger is precise control over crossing; merely trying harder without controlling the side need not break it.

---

Q: [Ch08 / Gaming check] Far more students score just above a line than just below it. What should you suspect?
A: Some people or graders may be pushing scores across the line.
Extra: Smooth counts would be reassuring but would not rule out all gaming.

---

Q: [Ch08 / Local effect] A scholarship raises graduation for students near an 80-point line. Can you claim the same effect for students scoring 50?
A: No; the estimate is about students near 80.
Extra: Students far from the line may respond differently, and the cutoff comparison does not observe that.

---

Q: [Ch08 / Difference-in-differences] Accidents fall from 50 to 40 in a treated town and from 30 to 26 in its twin. What is the estimated effect?
A: A fall of 6 accidents: (−10) − (−4) = −6.
Extra: This is causal only if the treated town would have changed like the twin without the policy.

---

Q: [Ch08 / Twin town: level vs change] Why can a twin town be useful even if it started with fewer accidents?
A: It only needs to represent how the treated town's accidents would have *changed*.
Extra: Subtracting each town's starting value removes a fixed gap, but not differences in trends.

---

Q: [Ch08 / Parallel trends] Two towns moved together for five years before a policy. Why does this not prove parallel trends?
A: The assumption concerns what would have happened afterward without the policy, which is never observed.
Extra: Something new could hit only one town when the policy starts.

---

Q: [Ch08 / Regression to the mean] A town starts a safety program after its worst year, and accidents then fall. What rival explanation should you check?
A: An unusually bad year is likely to be followed by a less extreme one even without the program.
Extra: Longer history shows whether the starting year was typical or a spike.

---

Q: [Ch08 / Spillover] A tax in one town sends shoppers to buy the taxed item in the twin town. Why is the twin compromised?
A: The policy changed the twin's outcome too.
Extra: The twin no longer shows what would have happened without the policy.

---

Q: [Ch08 / Points vs shares] A rate falls from 20% to 15% in the treated town and from 10% to 7.5% in the twin. Why does the conclusion depend on the scale?
A: In points the treated town fell 2.5 more; in proportional terms both fell 25%.
Extra: Parallel change in points and parallel proportional change are different assumptions, so state and justify which you use.

---

Q: [Ch08 / Instrument checks] A random reminder raises clinic visits and also gives diet advice that can affect health. Which instrument check fails for estimating the effect of visits?
A: The one-door check.
Extra: The reminder can reach health without a clinic visit, despite being random and moving visits.

---

Q: [Ch08 / Relevance vs as-if random] Living near a gym raises attendance. Why is distance not automatically a good instrument?
A: People may choose where to live based on traits that also affect health.
Extra: Moving treatment is only one check; the nudge must also be as-if random and have one door.

---

Q: [Ch08 / Instrument ratio] A random nudge raises uptake from 20% to 60% and the success rate from 30% to 34%. What is the estimated effect of uptake for those moved?
A: 10 percentage points: 4 ÷ 0.40.
Extra: This needs all three checks, and assumes the nudge pushes nobody away from treatment.

---

Q: [Ch08 / Whom an instrument moved] A discount persuades hesitant people to enroll. Why might the estimate not apply to eager people who would enroll anyway?
A: The nudge did not change their treatment, so it reveals nothing direct about their effect.
Extra: The estimate belongs to the people the nudge moved, whose response may differ from others'.

---

Q: [Ch08 / Lottery with partial uptake] Only some voucher winners use the voucher. Why is comparing users with nonusers risky?
A: People choose whether to use it, which brings self-selection back.
Extra: Compare by draw result, then scale by the uptake gap if the instrument checks hold.

---

Q: [Ch08 / Rival explanation] A new school rule and a new tutoring program start together for the same students. What makes tutoring a serious rival for a score rise?
A: It follows the same split and timing and can affect scores.
Extra: A comparison cannot separate two changes that always arrive together.

---

Q: [Ch08 / Placebo test] A score line unlocks both a scholarship and dorm access. Where could you test whether dorm access alone affects graduation?
A: At a comparable place where the line grants dorm access but no scholarship.
Extra: The scholarship is absent and the suspect is present, so a null effect of dorm access predicts a gap near zero.

---

Q: [Ch08 / Weak placebo test] A placebo test with 12 people finds no clear gap. Why is this poor reassurance?
A: It may be too small to detect a gap that matters.
Extra: Check the uncertainty range; "no clear difference" is not evidence of exactly zero.

---

Q: [Ch08 / Subtracting a placebo gap] When can subtracting a placebo gap fail to recover the true effect?
A: When the rival has a different effect in the placebo group than in the main group.
Extra: Subtraction assumes the measured gap transfers; noise or other biases can also remain.

---

Q: [Ch08 / Scope] A study of large lottery prizes is used to predict the effect of a small monthly payment. What is the main boundary problem?
A: The change studied differs in size and form from the change proposed.
Extra: A credible effect in one setting does not by itself establish who else, or what other change, it applies to.
