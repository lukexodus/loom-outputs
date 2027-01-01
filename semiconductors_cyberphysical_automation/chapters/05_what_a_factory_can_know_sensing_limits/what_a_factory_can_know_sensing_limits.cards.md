---
deck: Learning::semiconductors_cyberphysical_automation
tags: [weave, ch05]
status: draft
---

Q: [Ch05 / Noise, bias, drift] An oven's readings scatter tightly and calmly, but all sit 4 °C above a trusted reference by the same amount at every check. Which sensing error is this?
A: Bias, a constant offset.
Extra: A calm screen shows little noise; it says nothing about offset.

---

Q: [Ch05 / Drift detection] Why can one comparison with a trusted reference reveal bias but not establish drift?
A: Drift is a change in the offset over time, so it takes repeated reference checks to see it move.
Extra: One check gives the offset at that moment only.

---

Q: [Ch05 / Noise and control] Why can a noisy sensor make a heater work erratically while the oven temperature is steady?
A: The controller reacts to random jumps in the readings as if they were real temperature changes.
Extra: Noise enters the physical process when control acts on it.

---

Q: [Ch05 / Averaging] A sensor has 2 °C of independent noise. What typical noise remains after averaging 16 readings of a steady temperature?
A: 0.5 °C, since 2/√16 = 0.5.
Extra: Halving it again takes 64 readings, and no bias is removed.

---

Q: [Ch05 / Filter lag] A temperature climbs steadily at 0.4 °C per reading through an 11-reading moving average. Ignoring noise, how far behind is the screen?
A: 2 °C: the lag is (11 − 1)/2 = 5 readings, and 5 × 0.4 = 2.
Extra: A larger window calms noise but increases this error on a moving signal.

---

Q: [Ch05 / Step response] After a sudden temperature jump, when does a 20-reading moving average show half the change, and when all of it?
A: Half after 10 new readings; all after 20.
Extra: Old readings keep pulling the average until they leave the window (noise ignored).

---

Q: [Ch05 / Choosing N] No window length is both calm enough and fast enough for a process. What should change?
A: The sensor or the requirements.
Extra: Tuning N only trades noise against delay.

---

Q: [Ch05 / Aliasing] A steady 9 Hz vibration is sampled evenly 10 times per second. What does the record appear to show?
A: A slow 1 Hz oscillation.
Extra: Sampling at more than twice the highest frequency present prevents this disguise.

---

Q: [Ch05 / Anti-alias smoothing] Why must the smoothing that prevents aliasing act on the electrical signal before sampling?
A: Once sampled, a fast pattern can be indistinguishable from a real slow one, so later filtering cannot separate them.
Extra: Pre-sampling smoothing removes the fast detail; it does not reveal it.

---

Q: [Ch05 / Information age] With the filter's reading count fixed, you double the sampling rate. Which delays shrink: sensor response, sample wait, filter filling or computing?
A: Sample wait and filter filling.
Extra: Sensor response and computing time do not depend on the sample interval.

---

Q: [Ch05 / Digital twin] Why can a detailed computer model of a machine still show a false slow oscillation?
A: It is fed aliased readings and inherits their false pattern.
Extra: Model detail cannot restore information lost between samples.

---

Q: [Ch05 / Metrology exposure] One wafer in 25 is measured, results take 2 hours, and the tool processes 30 wafers per hour. What is the worst-case number of wafers exposed to a persistent fault?
A: 85 wafers: 25 + (30 × 2).
Extra: Assumes a steady rate, certain detection on a measured wafer and an immediate stop when the result arrives.

---

Q: [Ch05 / Sampling plan] Wafers alternate strictly between chambers A and B, and every 10th wafer is measured. Why can a chamber fault go unseen?
A: Every measured wafer comes from the same chamber.
Extra: A regular sample can lock onto a regular pattern, so track which chamber each sample came from.

---

Q: [Ch05 / Inferred vs measured] A rule predicts film thickness from tool settings and sensor logs. When will it miss a real thickness change?
A: When the cause leaves no trace in the rule's inputs.
Extra: An inferred value is not evidence that the wafer itself was looked at.

---

Q: [Ch05 / Two vs three sensors] One sensor drifts. What can three sensors with median voting do that two sensors with plain averaging cannot?
A: Reject the outlier, instead of passing half its drift into the result.
Extra: Two can show a disagreement but cannot say which is wrong; the median of three assumes the other two are healthy.

---

Q: [Ch05 / Trust weighting] Two independent, unbiased sensors have noise σ = 1 °C and σ = 2 °C. What weights should they get under 1/σ² combining?
A: 80% and 20% (a 4:1 ratio).
Extra: Weighting reduces noise but cannot detect or remove an unknown offset.

---

Q: [Ch05 / Common-cause failure] Three temperature sensors share one reference voltage, which shifts so that all read 5 °C high. Why does voting fail?
A: All three err together, so they still agree and the median is also 5 °C high.
Extra: The controller may then cool the real process by mistake; ask what the sensors share.

---

Q: [Ch05 / Accuracy vs flag quality] Defects occur in 1% of parts; an inspector catches 99% of bad parts and falsely flags 1% of good ones. What share of flagged parts is bad?
A: 50%: per 10,000 parts, there are 99 true flags and 99 false alarms.
Extra: Catch rate is measured on bad parts; flag quality is read from the flagged pile.

---

Q: [Ch05 / Base-rate transfer] An inspector moves to a line where defects are much rarer, with the same catch and false-alarm rates. What happens to the meaning of a flag?
A: A flagged part becomes less likely to be bad.
Extra: False alarms now come from a relatively larger good pile.

---

Q: [Ch05 / Threshold trade-off] A vendor reports fewer false alarms from the same inspection signal after raising the flagging threshold. What must you check?
A: How many more defects are now missed.
Extra: Moving a threshold trades errors; improving both generally needs a better signal or classifier.

---

Q: [Ch05 / Review vs scrap] A flagged part is 50% likely bad, a good part is worth $50 and perfect human review costs $5 per flag. Review or scrap automatically?
A: Review: it costs $5, while automatic scrapping destroys an expected $25 of good product per flag.
Extra: They break even when the probability bad is 90% (10% × $50 = $5), assuming scrapping a bad part costs nothing extra.

---

Q: [Ch05 / Shared blind spots] Why can't you multiply the miss rates of two inspectors that use the same camera and lighting?
A: Their misses are likely correlated: a defect hidden from one may be hidden from both.
Extra: Multiplying miss rates requires independent failures among the defective parts.
