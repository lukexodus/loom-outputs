---
deck: Learning::semiconductors_cyberphysical_automation
tags: [weave, ch06]
status: draft
---

Q: [Ch6 / Feedback basics] What makes a heater controller closed-loop rather than open-loop?

A: The measured result changes its next action.

Extra: An open loop acts the same way whatever happens, so it cannot respond to an upset it did not anticipate.

---

Q: [Ch6 / Proportional action] Why does a proportional-only controller on a leaking heater settle short of its target?

A: Holding temperature takes power, and proportional action supplies power only while some error remains.

Extra: Zero error would mean zero proportional output, so the leak would pull the temperature down again.

---

Q: [Ch6 / Proportional action] A leaky plate needs 20 power units to hold steady. Power = 5 × error (°C). How far below target does it rest?

A: 4 °C.

Extra: The loop rests where 5 × error equals the 20 units lost, so more gain shrinks the gap only while the loop stays stable.

---

Q: [Ch6 / Sensor bias] A stable temperature loop reads exactly on target, but its sensor reads 3 °C high. What is the true temperature?

A: 3 °C below target.

Extra: The loop steers the reading, so higher gain cannot fix a false measurement.

---

Q: [Ch6 / Closed loop: boundary] "Less sensitive to upsets" vs "on target": which does closing a loop offer by itself?

A: Less sensitivity to upsets.

Extra: Being on target also depends on the control action and on the truth of the sensor.

---

Q: [Ch6 / Dead time] Why can dead time make a sensible-looking controller overshoot?

A: It keeps correcting from old information while earlier corrections have yet to show up, so they stack.

Extra: Higher gain loads more correction into the system during the wait.

---

Q: [Ch6 / Dead time transfer] A sensor is moved farther downstream, lengthening the delay. What happens to the highest usable gain?

A: It falls.

Extra: Delay alone does not doom a loop, because a gentle enough gain can still settle it.

---

Q: [Ch6 / Oscillation vs instability] What separates an unstable loop from one that is merely oscillating?

A: In instability the swings grow, while oscillation alone can also shrink and die out.

Extra: A flat sampled chart can still hide a swing that happens between samples.

---

Q: [Ch6 / Settling] A delayed loop reads on target right now. What must you check before calling it settled?

A: Which earlier corrections are still in the pipe.

Extra: Actions already taken can carry the output past target after a perfect reading.

---

Q: [Ch6 / Integral action] Why can integral action hold a nonzero output when the current error is zero?

A: Its output comes from the accumulated past error, which remains stored.

Extra: This closes a lasting gap only if the target is physically reachable.

---

Q: [Ch6 / Derivative action] Why can adding derivative action make an actuator chatter?

A: Noisy readings create large reading-to-reading changes, and the controller reacts to them.

Extra: Filtering reduces chatter but adds lag, which delays braking.

---

Q: [Ch6 / Windup] A heater sat at maximum for a long warm-up and then badly overshot. What in its integral controller would explain this?

A: Windup: the integral memory kept growing while the heater could not deliver any more.

Extra: The excess memory delays the release after the target is reached, so protect it during saturation.

---

Q: [Ch6 / Tampering] Why does fully correcting every miss in a process with independent random noise widen the spread?

A: Each result then carries two noise draws: the new one and the one copied into the correction.

Extra: The average squared miss doubles, so the typical miss grows about 1.41 times.

---

Q: [Ch6 / Correction boundary] Random scatter vs a persistent shift: which one justifies changing the setting?

A: The persistent shift.

Extra: The test is whether this measurement tells you something about what comes next.

---

Q: [Ch6 / Feedforward vs feedback] What timing advantage does feedforward have over feedback?

A: It measures a cause and compensates before that cause affects the result.

Extra: It misses unmeasured causes and inherits errors in its measurement and assumed effect.

---

Q: [Ch6 / Calibration vs validation] You adjust a model's numbers until it matches a dataset. Why can that same match not validate it?

A: The data used for tuning is no longer an independent test.

Extra: Validation freezes the numbers and uses unseen conditions with a pass mark set in advance.

---

Q: [Ch6 / Hidden model error] How can a model that leaves out a real effect still fit its tuning data well?

A: A fitted number absorbs the missing effect.

Extra: The disguise can fail once that effect changes in size.

---

Q: [Ch6 / Thermal feedback] Why can chip leakage turn a small temperature rise into a larger one?

A: Heat increases leakage, and leakage produces more heat.

Extra: This is a self-reinforcing loop, so a model that omits it can miss badly at hotter conditions.

---

Q: [Ch6 / Digital twin] What distinguishes a digital twin from a general model of the same kind of machine?

A: A twin represents one particular physical system and is updated with its live data.

Extra: Live updating does not add causes that the model structure lacks.

---

Q: [Ch6 / Twin limits] A twin is re-tuned continuously under steady conditions. Why might it still fail after an operating change?

A: Re-tuning may have hidden a missing cause inside a correction that only works under the old conditions.

Extra: More data from one condition cannot show what happens at another.

---

Q: [Ch6 / Twin verification] A twin agrees closely with the sensor that feeds it. Why can the machine still be wrong?

A: If that sensor is biased, re-tuning makes the twin agree with the bias.

Extra: Check against evidence independent of the feeding sensor.

---

Q: [Ch6 / Pitch audit: validation] A vendor shows a twin's lifelike display and close fit to history. What evidence should you ask for instead?

A: Predictions made before the answers were known, under conditions like the proposed ones.

Extra: A realistic picture only displays what the model already believes.

---

Q: [Ch6 / Pitch audit: demo] A demo pauses for each measurement before the next run, but production will not. Why is the demo weak evidence of stability?

A: It removes the measurement delay that production corrections will face.

Extra: With more runs processed before results return, there is less room for gain.

---

Q: [Ch6 / Pitch audit: latency] A vendor says updates take 1 second to compute, but measurements arrive 10 minutes later. Which delay matters to the loop?

A: The whole delay from a change to the controller acting on its measured effect.

Extra: Fast computing cannot make late measurements current.

---

Q: [Ch6 / Fallback design] A plan says, "If the sensor looks faulty, freeze the heater command." Which part of a complete fallback is missing?

A: The condition for resuming automatic control.

Extra: A fallback needs a trigger and an action as well, and the chosen action must itself be checked for safety.

---

Q: [Ch6 / Fallback boundary] Why is "switch it off" not automatically a safe fallback?

A: Removing control can itself leave the physical process in a harmful state.

Extra: The safe action depends on the machine and on what it is doing at the moment of failure.
