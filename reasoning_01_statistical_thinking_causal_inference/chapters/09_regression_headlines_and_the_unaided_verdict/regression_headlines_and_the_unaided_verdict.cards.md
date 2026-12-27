---
deck: Learning::reasoning_01_statistical_thinking_causal_inference
tags: [weave, ch09]
status: draft
---

Q: [Regression Headlines / Reading a slope] A survey finds that weekly study hours and exam score have a slope of 3 points per hour. Why can't you tell one student that an extra hour will raise their score by 3 points?
A: The slope compares *different students* who study different amounts. It does not show what happens when one student changes.
Extra: Those students may also differ in prior grades, sleep or motivation.

---

Q: [Regression Headlines / Slope vs forecast] What is the difference between "people with one more unit of X average more Y" and "adding one unit of X raises your Y"?
A: The first describes a difference between people. The second claims the effect of a change.
Extra: The second needs support from how X was set, such as random assignment, and stays within the limits of that design.

---

Q: [Regression Headlines / Confounding] A fitted line between X and Y slopes upward. Can X still have no effect, or even a harmful effect, on a Y where higher is better?
A: Yes. A confounder linked to both X and Y can produce the upward slope or reverse the direction of the true effect.
Extra: The line accurately summarizes who has what, but that summary alone does not say why.

---

Q: [Controlling for Age / Mechanism] In the slicing picture, what does a slope "adjusted for age" combine?
A: The X–Y slopes found within age slices, using a weighted combination.
Extra: Comparing within slices reduces the distortion from age differences, as far as the slices are fine enough.

---

Q: [Controlling for Age / Crude measurement] A study adjusts for age using only "under 50" and "50 or over." Why can age still confound the result?
A: People within each band can still differ widely in age, and those differences can remain tied to both X and Y.
Extra: A variable can be "controlled for" and still be controlled too roughly.

---

Q: [Controlling for Age / Omitted variable] A coffee and clinic-visits study adjusts for age but not short sleep. When can short sleep still distort the adjusted slope?
A: When, among people of the same age, short sleep is related to both coffee drinking and clinic visits.
Extra: Age adjustment handles only the part of the sleep problem that travels with age.

---

Q: [Where the Line Breaks / Extrapolation] A study of 1 to 5 hours of weekly exercise finds that more exercise goes with better fitness. A headline promises even more benefit at 20 hours. What is the break?
A: Extrapolation: 20 hours lies far outside the observed data.
Extra: This does not show the claim is false; the study simply has no observations there.

---

Q: [Where the Line Breaks / Flat slope] Why can a straight-line slope of zero hide a strong relationship between X and Y?
A: Y may rise over one range of X and fall over another, so the two trends cancel.
Extra: Look at the shape of the dots before trusting one number to describe it.

---

Q: [Where the Line Breaks / Outlier pull] A positive slope seems to depend on one school with far higher funding than all the others. What check tests this?
A: Refit without that school and compare the two slopes.
Extra: A large change shows dependence on one point, but is not by itself a reason to delete it.

---

Q: [Where the Line Breaks / Random assignment] An experiment randomly assigns people to 0 or 100 mg of a substance. Why can't it tell you the effect of 400 mg?
A: Randomization supports the comparison actually tested, not an untested dose.
Extra: The effect could level off or reverse between 100 and 400 mg.

---

Q: [Bad Controls / Confounder vs mediator] You want the *whole* effect of X on Y. Why hold a confounder Z fixed but leave a mediator Z free?
A: A confounder creates a non-causal link between X and Y, while a mediator carries part of X's effect to Y.
Extra: X ← Z → Y is a confounder; X → Z → Y is a mediator.

---

Q: [Bad Controls / Collider] A firm hires people for strong interview skills *or* strong test scores. Why can studying only hired people create a negative link between the two?
A: Among the hired, someone weak on one usually had to be strong on the other to get in.
Extra: Hiring is a collider, and filtering on it can create a link that the full applicant pool does not have.

---

Q: [Bad Controls / Timing] Why might you adjust for body weight measured before an exercise program but not weight measured afterward, when estimating the program's whole effect on blood pressure?
A: Earlier weight may be a confounder. Later weight may be a step through which exercise changes blood pressure.
Extra: The same kind of measurement can play a different causal role depending on when it was taken.

---

Q: [Bad Controls / Backward arrow] A report says stress causes poor sleep, after adjusting for age and income. Why is the arrow still open to challenge?
A: Poor sleep could also raise stress, and adjusting for age and income does not by itself rule that out.
Extra: Knowing which came first, or randomly changing one of them, gives stronger evidence about direction.

---

Q: [Verdict / Noise vs bias] A biased online poll grows from 1,000 to 100,000 replies collected the same way. What improves, and what stays unresolved?
A: Random noise shrinks. The bias from who chose to reply remains.
Extra: A very large sample can give a very precise estimate of the wrong quantity.

---

Q: [Verdict / Many measures] A study tracks 20 outcomes and headlines the one with p < 0.05. Why should this lower your confidence in that finding?
A: With many tries, at least one result can easily look significant through luck alone.
Extra: Ask whether the outcome, test and stopping time were fixed beforehand.

---

Q: [Cold Cases / Base rate] A condition affects 1% of people. A test catches 90% of cases but also flags 10% of people without it. About what share of flagged people have the condition?
A: About 8%.
Extra: Per 10,000 people, there are 90 true flags and 990 false flags, so 90 out of 1,080 are real.

---

Q: [Cold Cases / Relative vs absolute risk] A headline says a habit "doubles your risk." What must you know to judge how much risk it adds?
A: The starting risk.
Extra: Going from 1 to 2 in 10,000 and from 20 to 40 in 100 are both doublings with very different stakes.

---

Q: [Cold Cases / Regression to the mean] The 10 worst-scoring schools get coaching and score higher next year. Why might they have improved without it?
A: Schools picked for extreme scores may have had unusually bad luck that year and then drifted back toward their usual level.
Extra: Compare them with similarly low-scoring schools that did not get coaching.

---

Q: [Cold Cases / Missing people] A tutoring program reports high average scores among finishers, but many struggling students quit. Which way does this likely push the program's apparent success?
A: Upward, making the program look better than it would if the students who quit were counted.
Extra: Name the direction of the flaw, then judge whether it is large enough to explain the result.

---

Q: [Cold Cases / Randomization boundary] In a randomized trial, many more people quit the treatment group than the comparison group because of side effects. Why is comparing only finishers risky?
A: The remaining groups may no longer be comparable, even though they were randomly formed.
Extra: Random assignment does not protect against uneven loss that happens later.

---

Q: [Unaided Verdict / Flaw vs falsehood] You find that a study could be confounded. Why is "therefore the claim is false" the wrong verdict?
A: The flaw leaves a rival explanation open; it does not establish the opposite claim.
Extra: A "cannot tell" verdict should name the open rival and the evidence that would settle it.

---

Q: [Unaided Verdict / Transfer] A headline says, "Breakfast boosts grades," based on students who chose whether to eat it. What is your verdict on the causal claim, and what is one rival to name?
A: Cannot tell from this evidence alone. Family circumstances could affect both breakfast habits and grades.
Extra: A well-run randomized breakfast offer could change the verdict for the students and conditions tested.

---

Q: [Unaided Verdict / Claim wording] A study reports that people who own gardens have lower stress. How does the verdict on that sentence differ from the verdict on "gardening lowers stress"?
A: The first can stand as a description of the people studied. The second also needs evidence that rules out rivals to a causal effect.
Extra: Judge each claim as worded; support for an association does not automatically transfer to a cause.
