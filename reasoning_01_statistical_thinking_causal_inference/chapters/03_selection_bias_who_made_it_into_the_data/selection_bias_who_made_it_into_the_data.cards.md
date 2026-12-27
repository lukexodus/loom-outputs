---
deck: Learning::reasoning_01_statistical_thinking_causal_inference
tags: [weave, ch03]
status: draft
---

Q: [Selection Bias / Survivorship] Returning planes show many holes in the wings and few in the engines. If enemy hits land roughly evenly, why armor the engines?
A: Planes hit in the engines were less likely to return, so that damage is underrepresented among survivors.
Extra: The inference depends on outside knowledge of where hits land; the returning planes alone cannot supply it.

---

Q: [Selection Bias / Survivorship] Nine in ten successful founders in a profile series took big risks. What comparison do you need before crediting risk-taking?
A: The share of failed founders who also took big risks.
Extra: A trait common among survivors may be just as common, or more common, among those who did not survive.

---

Q: [Selection Bias / Filters] Cases of type A pass into a dataset more often than cases of type B. What happens to the visible mix?
A: Type A is overrepresented relative to the full population.
Extra: The tilt comes from unequal passing shares; merely losing cases does not by itself shift the mix.

---

Q: [Selection Bias / Missing Cases] Why can two analysts with identical visible data reasonably need more than that data to settle what the full population looks like?
A: Different sets of missing cases can produce the same visible records.
Extra: Choosing between them takes outside information, such as how many cases entered or why some vanished.

---

Q: [Selection Bias / Sample Size] A biased collection process runs ten times longer. What improves, and what does not?
A: Random wobble shrinks, but the selection bias remains.
Extra: If the filter is unchanged, extra data gives a steadier estimate of the wrong quantity.

---

Q: [Sampling / Target Population] A claim is about all city commuters, but the survey invitation went only to transit-app users. Where can bias enter before anyone replies?
A: The list sampled leaves out part of the target population.
Extra: This biases the result if those left off would answer differently.

---

Q: [Sampling / Coverage vs Nonresponse] How does nonresponse bias differ from bias caused by a bad contact list?
A: Nonresponse arises among people who were asked; a bad list affects who could be asked at all.
Extra: A perfect list can still give biased results if willingness to reply is linked to the answer.

---

Q: [Sampling / Response Rate] Only 15% reply to a survey. Under what condition would their silence-filtered average still be close to the whole group's?
A: When non-repliers would have answered much like repliers on the thing measured.
Extra: A low response rate raises the risk but does not prove bias, and the replies alone cannot verify the condition.

---

Q: [Sampling / Self-Selection] An open website poll shows 80% opposing a new fee. Why might people's choice to vote distort this?
A: Those upset by the fee may be more motivated to respond than those who accept it or do not care.
Extra: Bias arises when motivation to take part is tied to the opinion being measured.

---

Q: [Sampling / 1936 Poll] The huge 1936 Literary Digest poll named the wrong winner. Which problem does the best available evidence mainly blame?
A: Nonresponse: those who returned ballots differed in voting preference from those who did not.
Extra: The contact list also had problems, so "only rich phone owners were asked" is too simple.

---

Q: [Colliders / Recognition] What causal shape makes a variable a collider?
A: Two causes both point into it.
Extra: Selecting or adjusting on it can create a link between causes that were otherwise unrelated.

---

Q: [Colliders / Berkson] A club admits people who are either very funny or very athletic. Humor and athleticism are unrelated outside. Why do they seem to trade off inside?
A: The door removes people with neither, so a member lacking one trait must have the other.
Extra: This is Berkson's paradox: the filter makes a negative link among those admitted.

---

Q: [Colliders / Transfer] Among restaurants that survived, those in poor locations tend to have better food. What should you check before concluding good locations make cooks lazy?
A: Whether either great food or a great location could keep a restaurant open.
Extra: If so, restaurants weak on both disappeared, which can create the apparent trade-off.

---

Q: [Colliders / Adjustment] Why can adjusting for a collider do harm, while adjusting for a common cause can help?
A: Conditioning on a common effect opens a spurious link; conditioning on a common cause can block one.
Extra: Decide what to adjust for from the causal structure, not from how many variables are available.

---

Q: [Attrition / Completers Only] Dieters quit when they lose little weight. Why does the finishers' average flatter the diet?
A: Poor results are disproportionately removed before the average is taken.
Extra: The bias comes from who left and why, not just from the smaller sample.

---

Q: [Attrition / Calculation] 100 people start a diet; 60 finish, losing 6 kg on average. If the 40 quitters lost 0 kg on average, what was the average for all starters?
A: 3.6 kg.
Extra: (60 × 6 + 40 × 0) / 100; the quitters' value here is an assumption, not something finisher data reveals.

---

Q: [Attrition / Direction] When could a completers-only result make an effective program look worse?
A: When the most successful participants leave early because they no longer need it.
Extra: Dropout bias can go either way; its direction depends on which outcomes are lost.

---

Q: [Attrition / Randomized Trials] A coin flip assigns the diets fairly. How can the final comparison still be biased?
A: People can drop out differently across the groups afterward.
Extra: Randomization balances groups at assignment, not necessarily among those who remain.

---

Q: [Attrition / Subgroups] Why does comparing finishers of the same age and starting weight fail to fully repair dropout?
A: Within each subgroup, quitting may still depend on progress.
Extra: Adjustment cannot recover unmeasured outcomes without further assumptions about the missing people.

---

Q: [Attrition / All Starters] Every starter is weighed at the end of a single-diet study. Why is the average loss still not the diet's causal effect?
A: There is no comparison showing what would have happened without the diet.
Extra: Complete follow-up removes dropout bias but does not supply a control group.

---

Q: [Dataset Audit / Code] An analysis joins customers to satisfaction responses with an inner join, then reports average satisfaction for all customers. What is the flaw?
A: The join silently keeps only customers who have a matching response.
Extra: `WHERE` and `dropna()` can be selection gates too; compare row counts before and after.

---

Q: [Dataset Audit / Denominators] A trial assigns 200 people but reports a success rate out of 140. What is your next question?
A: What happened to the other 60, and did the losses differ by group?
Extra: A missing denominator matters most when the reason for leaving is tied to the outcome.

---

Q: [Dataset Audit / Tilt] A treatment group loses mostly failures, while the control group loses mostly successes. Which way is the comparison tilted?
A: Toward the treatment.
Extra: Losing failures flatters a group; losing successes penalizes it.

---

Q: [Dataset Audit / Limits] You audit a dataset and find no selection gate. Why does that not establish a causal claim?
A: Other explanations, such as confounding or chance, can still produce the pattern.
Extra: Ruling out one source of bias, even successfully, does not rule out the others.
