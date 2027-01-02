---
deck: Learning::brain_systems_cognitive_architecture
tags: [weave, ch02]
status: draft
---

# [Inference] Applies to the whole file: these cards are synthesized from your chapter anchors. I cannot verify this against primary sources here. Practice scenarios and numbers are invented.


Q: [Ch2 / Subtraction] A spot is colored in a "phone pictures minus clock pictures" map. What does the color say?
A: The signal there was higher for phones than for clocks, by enough to pass the cutoff.
Extra: The color is a thresholded difference, so it has no meaning without both conditions.

---

Q: [Ch2 / Control condition] Why can the map for phone pictures change when a blank screen is swapped for clock pictures?
A: The map shows what differs from the control, so a new control removes a different set of shared activity.
Extra: Seeing any object is shared with clock pictures but not with a blank screen.

---

Q: [Ch2 / Gray areas] A region stays gray. Why can't you conclude it was idle?
A: It may have been active about equally in both conditions, or its difference may have missed the cutoff.
Extra: Gray means no difference passed the bar, not that no work occurred.

---

Q: [Ch2 / BOLD mechanism] Active tissue uses more oxygen. Why can the BOLD signal still rise?
A: Fresh blood delivery rises more than oxygen use, so there is less oxygen-poor hemoglobin.
Extra: Hemoglobin is the oxygen carrier in blood, and its oxygen-poor form weakens the scanner signal.

---

Q: [Ch2 / Input vs output] Why can an area's BOLD rise without a matching rise in the spikes it sends out?
A: BOLD can reflect incoming signals and local processing, which differ from output firing.
Extra: A spike is a neuron's outgoing electrical pulse, and fMRI does not count it.

---

Q: [Ch2 / Excitation boundary] A "stop yourself" task raises BOLD in an area. Can you conclude its neurons became more excited overall?
A: No. Braking (inhibitory) work can also contribute to the signal.
Extra: BOLD does not reveal which kind of processing caused the blood response.

---

Q: [Ch2 / Timing] Why can fMRI lose the order of two events a split second apart?
A: The slow blood responses to them overlap.
Extra: The response to a brief event peaks about 5 s later.

---

Q: [Ch2 / Timing transfer] Area A's BOLD signal rises before area B's. Does this show that A's neurons acted first?
A: No. Blood-response lag can differ between areas.
Extra: The difference may come from the blood supply rather than neural order.

---

Q: [Ch2 / Voxels] Why can't one voxel's value tell you what an individual neuron did?
A: A voxel, a small 3D box of brain, pools a very large number of neurons into one reading.
Extra: Different patterns of neural activity can be hidden inside the same pooled value.

---

Q: [Ch2 / Averaging] Why does averaging many trials not remove the blood-response delay?
A: Averaging reduces random noise, but the delay is systematic and repeats on every trial.
Extra: The same limit applies to pooling within a voxel.

---

Q: [Ch2 / Many tests] You test 50,000 voxels with a false-alarm chance of 0.001 each, and no real effects exist. About how many false alarms should you expect?
A: About 50.
Extra: 50,000 × 0.001 = 50, which is an average and not an exact count for every study.

---

Q: [Ch2 / Dead salmon] What warning comes from "brain activity" appearing in a dead salmon's scan?
A: Many tests without proper correction can produce colored spots from noise.
Extra: [Unverified] This example comes from background knowledge, since your anchors name it without describing it.

---

Q: [Ch2 / Double dipping] Voxels are picked for a strong trait link, then the link is measured in the same data. Why is it likely inflated?
A: The lucky noise that got those voxels picked is counted again in the measurement.
Extra: Picking in one dataset and measuring in another avoids this selection bias.

---

Q: [Ch2 / Small groups] A study of 30 people reports a very strong brain-trait link. What should you expect in new people?
A: The number is likely to change, often by shrinking.
Extra: Small groups give unstable estimates, and striking ones are more likely to be noticed.

---

Q: [Ch2 / Flag vs false] A study reports no correction for many tests. Does that prove its claim false?
A: No. It means the study has not established the claim.
Extra: Check the full methods before deciding that correction was missing.

---

Q: [Ch2 / Reverse inference] Why doesn't "love activates region R" let you conclude "R is active, so this is love"?
A: Other states may also activate R.
Extra: This flips the direction of the "if", so you need to know how often R is active without love.

---

Q: [Ch2 / Reverse inference calculation] Of 100 cases, 20 involve love. R is active in 80% of love cases and 40% of the others. If R is active, what is the chance of love?
A: One third, or about 33%.
Extra: 16 hits ÷ (16 hits + 32 false alarms) = 1/3, up from a starting 20%.

---

Q: [Ch2 / Selectivity] R is active in 60% of love cases and 60% of non-love cases. What does seeing R active tell you about love?
A: Nothing new. Your belief stays where it started.
Extra: Reverse inference can shift belief only when the activity rates differ.

---

Q: [Ch2 / EEG vs fMRI] You need to know which of two brain responses came first, milliseconds apart. Why choose EEG over fMRI?
A: EEG records voltage changes almost instantly, while BOLD is delayed and smeared.
Extra: The trade-off is that EEG locates the source less precisely.

---

Q: [Ch2 / EEG location] Why is it hard to pin an EEG signal to a precise source?
A: Electrical signals spread through the head before reaching the scalp sensors.
Extra: Different source arrangements can produce similar scalp patterns.

---

Q: [Ch2 / TMS vs fMRI] What causal question can TMS (brief magnetic pulses to cortex) test that an fMRI contrast alone cannot?
A: Whether disrupting the targeted area changes performance, which is evidence that it is needed.
Extra: Compare with sham (fake) stimulation, and remember that effects can spread to connected areas.

---

Q: [Ch2 / Necessary vs sole] TMS over one area worsens a task. Why doesn't this make it the task's only center?
A: The task can also depend on other, connected areas.
Extra: Evidence that an area is needed does not show that it is sufficient by itself.

---

Q: [Ch2 / Converging evidence] Why is agreement between methods with different weaknesses more convincing than repeating one method?
A: One method's particular flaw is less likely to explain the result from all of them.
Extra: Repeating the same method can reproduce the same blind spot.

---

Q: [Ch2 / Clashing methods] fMRI shows activity in an area, but disrupting it leaves the task unchanged. What should you do?
A: Lower confidence that the area is needed, and check what each method tested.
Extra: A null result can also come from missed targeting, weak stimulation, or other areas compensating.

---

Q: [Ch2 / Group vs individual] A group's average signal is higher for phone pictures. What is missing before claiming a scan can read your feelings?
A: A test of individual readings on new people, including how often false alarms occur.
Extra: Group averages can differ while individuals overlap heavily.

---

Q: [Ch2 / Cause claims] Which design step could let a brain study claim that a week without phones changes a response?
A: Randomly assigning people to go without phones or to a comparison group.
Extra: The causal claim covers the assigned change and measured outcome, not every mechanism behind them.

---

Q: [Ch2 / Headline rewrite] Rewrite "Your neurons fire with love for your phone" for a study finding higher insula BOLD for phones than clocks.
A: "On average, an insula blood signal was higher for phone pictures than for clock pictures."
Extra: Neither firing nor love was directly measured.

---

Q: [Ch2 / Hedging] Why is "Brain scans may show you love your phone" still a weak rewrite?
A: "May" leaves the unsupported love claim in place without saying what was measured.
Extra: State the finding, then name the limit that blocks the stronger claim.
