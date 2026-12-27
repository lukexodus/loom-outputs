---
deck: Learning::reasoning_01_statistical_thinking_causal_inference
tags: [weave, ch01]
status: draft
---

Q: [Ch01 / Three Claims] "Gym members have lower blood pressure, so joining will lower yours." Which kind of claim does the advice depend on?
A: A causal claim, about what would change if you acted.
Extra: The observed difference only reports what is. It could appear even if joining did nothing.

---

Q: [Ch01 / Prediction vs Causation] An app's reminder users tend to study more. Why can this help predict a user's study time yet fail to justify turning reminders on for everyone?
A: Prediction needs the pattern to hold for new cases like these. The advice needs reminders to change study time.
Extra: Keen students might both enable reminders and study more. Forcing reminders on others would also change how users came to have them.

---

Q: [Ch01 / Counterfactual] You took a remedy and recovered. What exact comparison defines its effect on you?
A: Your outcome with the remedy minus your outcome without it, for the same person at the same time.
Extra: You can take only one road, so this individual effect is never directly seen.

---

Q: [Ch01 / Before vs Otherwise] A headache fades an hour after a pill. Why is your condition before the pill not the counterfactual?
A: The counterfactual is how you would feel an hour later without the pill, not how you felt at the start.
Extra: Headaches can change on their own, so "before" need not equal "otherwise."

---

Q: [Ch01 / Testimonials] Why can't 10,000 "I took it and got better" stories show that a treatment works?
A: They show only treated people who recovered, with nothing to stand in for what would have happened without it.
Extra: They also leave out users who did not recover. More stories of the same kind fix neither problem.

---

Q: [Ch01 / Average vs Individual] A treatment has a positive average causal effect. What can you conclude about whether it helped one particular recipient?
A: Nothing certain from the average alone.
Extra: A positive average can include people with no benefit or even harm.

---

Q: [Ch01 / Comparison Group] What job does a control group do in a causal comparison?
A: It stands in for the treated group's unseen untreated outcome.
Extra: It is a good stand-in only if the two groups would have matched without the treatment.

---

Q: [Ch01 / Stand-in Test] Volunteers for a study program score higher than non-volunteers. What question tests whether this gap is the program's effect?
A: Would the two groups have scored the same if neither had taken the program?
Extra: Motivation could drive both volunteering and scores, mixing an "anyway" difference into the gap.

---

Q: [Ch01 / Sample Size vs Design] A self-selected comparison grows from 200 people to 2 million. What improves, and what need not?
A: Chance wobble shrinks. The bias from how people entered the groups need not shrink.
Extra: A huge sample can give a very precise estimate of the wrong quantity.

---

Q: [Ch01 / Observing vs Intervening] What separates an intervention study from simply watching who takes a treatment?
A: The study sets who gets the treatment instead of recording choices people or circumstances made.
Extra: A chance-based rule cuts the usual links between people's traits and their treatment.

---

Q: [Ch01 / Blind Assignment] Why does a coin flip make treatment groups a fairer comparison than self-selection?
A: The flip ignores everything about the people, so their traits cannot steer which group they join.
Extra: Balance is expected rather than guaranteed, and chance differences can be sizeable in small groups.

---

Q: [Ch01 / Arrow Meaning] What does the arrow X → Y claim that "X is correlated with Y" does not?
A: Changing X would shift Y for at least some units.
Extra: Correlation can arise with no arrow from X to Y, for example through a common cause.

---

Q: [Ch01 / Missing Arrow] In a causal sketch there is no direct arrow from X to Y. What are you asserting?
A: Changing X would not change Y with the other variables held fixed.
Extra: This is a substantive claim to defend, not a mark for "unknown." X may still affect Y through another variable.

---

Q: [Ch01 / Reach of Randomization] A lottery assigns tutoring, and you draw tutoring → study hours → grades. Why doesn't the lottery alone establish the arrow study hours → grades?
A: The lottery set tutoring, not study hours.
Extra: Something such as motivation could still affect both hours and grades.

---

Q: [Ch01 / Reverse Causation] Towns with more police record more crime. What reverse-causation story could explain this?
A: High crime leads towns to hire more police.
Extra: The link alone does not give the arrow's direction, and both directions could operate.

---

Q: [Ch01 / Common Cause] Breakfast eaters get better grades. How could this happen if breakfast had no effect on grades?
A: A third factor, such as a stable home routine, could make both breakfast and good grades more likely.
Extra: This is a candidate story that needs evidence, not an established explanation.

---

Q: [Ch01 / Filtered Data] A school admits students for high test scores or strong portfolios. Among those admitted, the two skills look negatively related. What could produce this?
A: Admission filtering: someone weak on one measure usually had to be strong on the other to get in.
Extra: The link can appear even if the two are unrelated among all applicants.

---

Q: [Ch01 / Luck vs Filtering] Why can a larger sample reduce a coincidental link but leave a filtering link intact?
A: More data averages out luck, but the same entry rule keeps shaping who is counted.
Extra: Fixing filtering requires data on those left out or a justified adjustment for selection.

---

Q: [Ch01 / Limits of Experiments] A small coin-flip study loses many treated participants before measuring outcomes. Why is randomization no longer enough?
A: Dropping out may depend on the treatment and the outcome, so the remaining groups may no longer be comparable.
Extra: Chance error and a narrow study setting are separate concerns that also remain.

---

Q: [Ch01 / Feedback Loops] Stress worsens sleep and poor sleep raises stress. How can you draw this without a circular arrow diagram?
A: Give each variable a box per time: stress today → sleep tonight → stress tomorrow.
Extra: Influence only runs forward in time. The arrows themselves remain proposed causal claims.

---

Q: [Ch01 / Timing] Why can a barometer drop before a storm without causing it?
A: Falling air pressure moves the barometer first and also contributes to the storm that follows.
Extra: Holding the needle still would not stop the rain.

---

Q: [Ch01 / Timing Asymmetry] A happens before B. What can this order rule out, and what can it not prove?
A: It rules out that this later B caused this earlier A. It does not prove that A caused B.
Extra: An earlier state of B, or a common cause, could still explain the pattern.

---

Q: [Ch01 / Transfer] Users who start a sleep app after a bad week sleep better the next week. What comparison would best test the app's effect?
A: Randomly assign similar people after a bad week to use the app or not, then compare the next week's sleep.
Extra: Sleep might improve after a bad week anyway, and the comparison group shows by how much.
