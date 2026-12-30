---
deck: Learning::epidemiology_clinical_evidence_health_systems
tags: [weave, ch02]
status: draft
---

Q: [Ch2 / Baseline Risk / Why] Why can't "cuts your risk in half" tell you how many people are spared?

A: It gives the share of events removed, not how many events there were to remove.

Extra: Ask "Half of what?" The baseline is the events per 1,000 without the treatment.

---

Q: [Ch2 / Relative Reduction / Apply] Hypothetical: risk is 20 per 1,000 untreated and 15 per 1,000 treated. What is the relative risk reduction (RRR)?

A: 25%, because (20 − 15) ÷ 20 = 0.25.

Extra: The subtracted gap, 5 per 1,000, is the absolute risk reduction (ARR). Dividing by the baseline makes it relative.

---

Q: [Ch2 / Per 1,000 / Transfer] Hypothetical: 12 of 400 untreated people and 9 of 600 treated people had the event. What is the ARR per 1,000?

A: 15 per 1,000, because the risks are 30 and 15 per 1,000.

Extra: Subtracting 9 from 12 fails because the groups differ in size. Counts this small can also differ by chance.

---

Q: [Ch2 / Baseline Risk / Why] With the same relative risk reduction, why does a higher-risk group have more people spared per 1,000?

A: It has more expected events, so the same share removes a larger number.

Extra: A rare event leaves few events to prevent, even when the relative reduction is large.

---

Q: [Ch2 / Personal Benefit / Boundary] Why does a 50% RRR not mean that each user has a 50% chance of benefiting?

A: The 50% applies only to the events that would have happened, not to all users.

Extra: As a group average, the share of all users who benefit is the ARR.

---

Q: [Ch2 / Risk vs Odds / Contrast] Hypothetical: 20 of 100 people have the outcome. What are the odds?

A: 20 ÷ 80 = 0.25.

Extra: The risk is 20 ÷ 100 = 0.20. Odds divide by the rest, while risk divides by everyone.

---

Q: [Ch2 / Odds Ratio / Why] Why is the odds ratio close to the risk ratio when the outcome is rare in both groups?

A: In each group, "the rest" is nearly the same as "everyone", so odds are close to risk.

Extra: Check both groups. Rarity in only one is not enough.

---

Q: [Ch2 / Odds Ratio / Transfer] Hypothetical: the comparison risk is 80% and the odds ratio is 3. What is the risk ratio?

A: About 1.15.

Extra: Comparison odds are 4, so exposed odds are 12. Risk is 12 ÷ 13 ≈ 92%, and 92% ÷ 80% ≈ 1.15.

---

Q: [Ch2 / Study Design / Boundary] A researcher chooses to include 100 sick and 100 well people. Why can't this table give the risk of being sick?

A: The researcher set the proportion of sick people, so it does not show how often sickness occurs.

Extra: An odds ratio comparing exposure can still be calculated from such a table.

---

Q: [Ch2 / Number Needed to Treat / Apply] Hypothetical: treatment lowers 5-year risk from 4% to 3%. What is the number needed to treat (NNT)?

A: 100 treated for 5 years to prevent one event.

Extra: NNT = 1 ÷ ARR = 1 ÷ 0.01. Using the 25% relative reduction would wrongly give 4.

---

Q: [Ch2 / NNT and Time / Contrast] Hypothetical: two drugs each have an NNT of 50 for the same event, group and comparison. One is over 1 year and the other over 10 years. Why are they not equivalent?

A: The first prevents one event per 50 treated in 1 year, while the second takes 10 years to do so.

Extra: An NNT without its time period is incomplete.

---

Q: [Ch2 / Number Needed to Harm / Apply] Hypothetical: a side effect occurs in 30 per 1,000 on a drug and 10 per 1,000 on placebo over the same year. What is the number needed to harm (NNH)?

A: 50 treated for 1 year for one extra side effect.

Extra: NNH = 1,000 ÷ (30 − 10). Some people would have had the symptom without the drug.

---

Q: [Ch2 / Benefit vs Harm / Transfer] Hypothetical: over 1 year, a drug halves a 4 per 1,000 heart attack risk and adds 10 serious bleeds per 1,000. Which count is larger?

A: Extra bleeds: 10 per 1,000, compared with 2 heart attacks prevented per 1,000.

Extra: Put both on the same scale first. The final choice also depends on how serious each event is.

---

Q: [Ch2 / Person-Time / Why] Why use a person-time rate when people are watched for different lengths of time?

A: It divides events by the total time people were watched while at risk.

Extra: For example, 6 events in 300 person-years is 2 per 100 person-years.

---

Q: [Ch2 / Pool at Risk / Why] Hypothetical: 1,000 people start, and each year 10% of those still event-free have the event. Why are there 100 events in year 1 but only 90 in year 2?

A: Only 900 people remain at risk at the start of year 2.

Extra: The rate among those at risk can stay the same while the event count falls.

---

Q: [Ch2 / Survival Curve / Apply] Hypothetical: at 5 years, 80% of treated and 70% of comparison patients are event-free. How many more per 100 are event-free with treatment?

A: 10 more per 100 at 5 years.

Extra: This is the vertical gap between the curves, and it can differ at another time.

---

Q: [Ch2 / Survival Curve / Contrast] To find time gained rather than people spared, how do you compare two survival curves?

A: Pick the same event-free share, often 50%, and compare the times at which each curve reaches it.

Extra: People are compared vertically at one time. Time is compared horizontally at one share.

---

Q: [Ch2 / Hazard Ratio / Boundary] Why does a hazard ratio (HR) of 0.75 not mean 25 fewer events per 100?

A: It compares event speeds among those still at risk, not head counts.

Extra: The head-count gap also depends on the comparison curve and the time chosen.

---

Q: [Ch2 / Hazard Ratio / Boundary] Why does an HR of 0.75 not mean 25% longer survival?

A: Time gained depends on the shape of the underlying survival curve as well as the HR.

Extra: In the special case of constant hazards, an HR of 0.75 makes median survival about 33% longer.

---

Q: [Ch2 / HR vs Risk Ratio / Contrast] If everyone in both groups eventually dies, why can the risk ratio approach 1 while the HR stays at 0.75?

A: Total risk of death approaches 100% in both groups, although deaths still occur more slowly in one.

Extra: A risk ratio counts who has had the event by a chosen time. A hazard ratio compares speed.

---

Q: [Ch2 / Curve Reading / Boundary] Why be cautious about a large gap at the far right of a survival curve?

A: Few people may still be under observation, so a small number of events can move the curve sharply.

Extra: Look for the number still at risk at each time.

---

Q: [Ch2 / Your Baseline / Apply] Hypothetical: your group's 5-year risk is 8%, and a trial's 5-year risk ratio is 0.75. If the ratio carries over, what is your ARR?

A: 2 percentage points, from 8% to 6%.

Extra: Bring your group's baseline and borrow the ratio. The result is only as good as that assumption.

---

Q: [Ch2 / Transporting Effects / Boundary] Your group takes far fewer of its doses than trial patients did. Which assumption is now doubtful?

A: That the trial's relative effect holds in your group.

Extra: A different cause of risk, kind of patient or dose can also break it.

---

Q: [Ch2 / Time Span / Transfer] A 1-year trial gives a risk ratio of 0.8, and your baseline is a 10-year risk. How should a 10-year benefit calculation be presented?

A: As an "if" scenario that assumes the 0.8 ratio lasts for 10 years.

Extra: The 1-year trial alone does not show that the effect persists.

---

Q: [Ch2 / Applying an Odds Ratio / Transfer] Hypothetical: your baseline risk is 60% and the treatment odds ratio is 0.5. If that ratio applies to you, what is your treated risk?

A: About 43%.

Extra: Convert 60% to odds of 1.5, halve to 0.75, then calculate 0.75 ÷ 1.75. Multiplying 60% by 0.5 wrongly gives 30%.

---

Q: [Ch2 / Headline Rewrite / Transfer] Hypothetical: "Drug doubles your risk of a clot!" The comparison risk is 2 per 1,000 per year. How many extra clots per 1,000 is that?

A: 2 extra per 1,000 per year, from 2 to 4.

Extra: A relative rise needs a baseline before you can judge its size.

---

Q: [Ch2 / Missing Harm / Boundary] A headline reports a benefit but says nothing about harm. What belongs in the harm slot?

A: "Not reported, so harm cannot be judged."

Extra: A blank is not zero.
