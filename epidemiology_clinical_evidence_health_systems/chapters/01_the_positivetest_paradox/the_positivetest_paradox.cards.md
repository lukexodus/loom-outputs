---
deck: Learning::epidemiology_clinical_evidence_health_systems
tags: [weave, ch01]
status: draft
---

Q: [Ch1 · The paradox] Why can a test that is right for 99% of sick people and 99% of healthy people still give mostly false positives?

A: When the condition is rare enough, 1% of the very large healthy group outnumbers 99% of the tiny sick group.

Extra: Each error rate acts on its own group, so the group sizes decide which kind of positive dominates.

---

Q: [Ch1 · Metal detector] A sweep produces about 10 beeps from rings and about 100 from bottle caps. You hear one beep. Roughly what is the chance it is a ring?

A: About 10 in 110, or roughly 9%.

Extra: The denominator is every beep, because a beep alone does not tell you which pile you are in.

---

Q: [Ch1 · Predictive value] Of 10,000 people, 1% have a condition. Sensitivity is 90% and specificity is 95%. What is the PPV?

A: 90 ÷ (90 + 495) ≈ 15%.

Extra: The 495 false positives are 5% of the 9,900 healthy people, not of all 10,000.

---

Q: [Ch1 · Negative results] Of 1,000 people, 20% have a condition. Sensitivity and specificity are both 90%. What is the chance that a negative result is correct?

A: 720 ÷ (720 + 20) ≈ 97%.

Extra: NPV divides true negatives by all negatives, including the 20 missed cases.

---

Q: [Ch1 · Sensitivity vs PPV] A maker says, "Our test detects 90% of cases." Why does this not tell you whether your positive result is true?

A: It is sensitivity, which starts from sick people. Your question starts from positive results and needs PPV.

Extra: PPV also depends on the false positives and on how common the condition is in your group.

---

Q: [Ch1 · False positives] When building the crowd, why is the false-positive count based on (1 − specificity) rather than (1 − sensitivity)?

A: False positives come from healthy people, and (1 − specificity) is the share of healthy people wrongly flagged.

Extra: (1 − sensitivity) belongs to the sick group and gives the missed cases.

---

Q: [Ch1 · Kinds of error] A healthy person has a harmless feature that looks like disease and trips the test. Which of sensitivity or specificity does this lower?

A: Specificity, because it creates a false positive.

Extra: A faint sign in a sick person is the opposite problem: a false negative, which lowers sensitivity.

---

Q: [Ch1 · Crowd size] Why can you choose 1,000 or 1,000,000 imaginary people and get the same PPV, while changing prevalence changes it?

A: Crowd size scales every box equally, but prevalence changes how the crowd is split between sick and healthy.

Extra: A common factor cancels in a ratio; a change in the mix does not.

---

Q: [Ch1 · Same test, different crowd] The same test is positive in a randomly screened person and in a patient referred for typical symptoms. Whose result is more likely true, and why?

A: The referred patient's, because their pre-test probability is higher.

Extra: This assumes sensitivity and specificity are about the same in both groups.

---

Q: [Ch1 · Same test, different crowd] A test moves from general screening to a high-risk clinic, with unchanged sensitivity and specificity. Why is a negative result now less reassuring?

A: There are more sick people to miss and fewer healthy people to clear, so missed cases make up more of the negatives.

Extra: Higher pre-test probability raises PPV and lowers NPV.

---

Q: [Ch1 · Boundary] Under what condition would a positive result remain certain however rare the disease is?

A: The test never produces a false positive (specificity of 100%) in that population.

Extra: Rarity can then reduce how many positives occur, but every one that does occur is real.

---

Q: [Ch1 · Confirmatory testing] A look-alike substance causes a false positive, and the same kit is rerun on the same sample. Why does a second positive add little?

A: The rerun is likely to fail for the same reason, so the false alarm survives.

Extra: A confirmatory test helps most when its errors are independent of the first among people with the same true status.

---

Q: [Ch1 · Confirmatory testing] After one positive, the chance of disease is 10%. An independent second test with 90% sensitivity and 90% specificity is also positive. What is the chance now?

A: 50%.

Extra: In 1,000 such people, 90 of the 100 sick and 90 of the 900 healthy test positive again.

---

Q: [Ch1 · Cutoff] Higher scores suggest disease, and a lab raises the score needed for a positive. What is traded for fewer false alarms?

A: A risk of more missed cases.

Extra: Moving one line over the same scores cannot reduce both kinds of error.

---

Q: [Ch1 · Cutoff vs better test] What kind of change can reduce both missed cases and false alarms?

A: A test or measurement that separates sick from healthy people better.

Extra: Less overlap between the groups' scores improves what any cutoff has to work with.

---

Q: [Ch1 · Study population] A test performed well at telling very ill patients from very healthy volunteers. Why might it do worse in an ordinary clinic?

A: Real patients include faint early cases and healthy people with look-alike signs, which are harder to classify.

Extra: Sensitivity and specificity are measured in particular people at a particular cutoff.

---

Q: [Ch1 · Reference standard] Why do mistakes in a study's reference standard distort the new test's sensitivity and specificity?

A: The reference decides who counts as sick or healthy, so the new test can be scored wrong when it is right, or right when it is wrong.

Extra: A comparison is only as trustworthy as the "truth" it compares against.

---

Q: [Ch1 · Auditing an advertisement] A study with half its participants sick reports a PPV of 95%. Why should a home-test buyer not expect the same figure?

A: Buyers probably have a much lower pre-test probability than 50%, which would give a lower PPV.

Extra: With 95% sensitivity and specificity, PPV is 95% at 50% prevalence but only about 16% at 1%.

---

Q: [Ch1 · Meaning of "accurate"] In a group where 1% are sick, how can a test that calls everyone negative be advertised as 99% accurate?

A: It is correct for the 99% who are healthy, although it catches none of the sick.

Extra: Overall accuracy can hide a sensitivity of zero, so ask what the percentage measures.

---

Q: [Ch1 · Detection vs benefit] A new screening test finds more true cases than the old one. Why does this not yet show that it improves health?

A: Finding disease is different from changing what happens to the people found.

Extra: Benefit needs evidence of better outcomes, weighed against harms such as false alarms and unneeded treatment.
