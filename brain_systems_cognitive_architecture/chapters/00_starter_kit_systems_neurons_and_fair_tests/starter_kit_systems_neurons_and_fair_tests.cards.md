---
deck: Learning::brain_systems_cognitive_architecture
tags: [weave, ch00]
status: draft
---

Q: [Starter Kit / Parts and Links] Two systems have the same parts. Why might removing the same part from each have different effects?
A: Their links differ, so different things downstream rely on that part.
Extra: A parts list alone cannot predict the result; trace who passes what to whom.

---

Q: [Starter Kit / Lesion Inference] Damaging area X stops ability Y. Why does this not show that X does Y by itself?
A: X may only supply or connect something that other parts use to produce Y.
Extra: "Y depends on X" is a weaker claim than "X performs Y."

---

Q: [Starter Kit / Redundancy] A part is removed and performance looks unchanged. Why can't you conclude it contributed nothing?
A: A backup may have had enough capacity to cover for it.
Extra: The loss might show up at a heavier load or if the backup also fails.

---

Q: [Starter Kit / Backup Capacity] A main route fails and output continues, but more slowly. What does this suggest about the remaining route?
A: It can do the job but has less capacity than needed at this load.
Extra: If no route remained, that output would be lost rather than slowed.

---

Q: [Starter Kit / Bottlenecks] A stage can handle 10 items per minute and 12 arrive each minute. Starting empty, how long is the queue after 5 minutes?
A: 10 items.
Extra: The queue grows by 2 per minute for as long as arrivals exceed capacity.

---

Q: [Starter Kit / Feedback vs Parallel Processing] What distinguishes a feedback loop from parallel processing?
A: In a loop, a result changes what an earlier part does next; parallel processing is work handled at the same time.
Extra: Neither one by itself requires a central boss.

---

Q: [Starter Kit / Spikes] If a neuron's spikes are all-or-nothing and similar in size, how can it usually signal a stronger input?
A: By firing more often.
Extra: Recruiting more neurons and changing spike timing can also carry information.

---

Q: [Starter Kit / Firing Rate] A neuron produces 30 spikes in 2 seconds. What is its firing rate?
A: 15 spikes per second.
Extra: Rate is spikes divided by seconds, so a raw count means little without the time window.

---

Q: [Starter Kit / Neurotransmitters] Why can the same neurotransmitter have different effects in different places?
A: Its effect depends on the receptors it reaches and the circuit they sit in.
Extra: No neurotransmitter has one fixed "feeling."

---

Q: [Starter Kit / Selective Neurons] A neuron fires strongly for one face and rarely for others. What stronger claim is still unproven?
A: That this neuron by itself holds the whole idea or memory of that person.
Extra: Being highly selective is different from being sufficient.

---

Q: [Starter Kit / Synapse Types] How does an electrical synapse differ from a chemical synapse in passing a message?
A: It passes the electrical signal directly, without a neurotransmitter messenger.
Extra: Not every synapse is chemical, and not every neuron signals with spikes.

---

Q: [Starter Kit / Go and Brake] In a simple model, a cell's threshold is 5, excitation adds 8 and inhibition subtracts 4. Does it fire?
A: No. The net push is 4, which is below 5.
Extra: Inhibition is an active input that counts against excitation, not an off switch.

---

Q: [Starter Kit / Brake on a Brake] A inhibits B, and B is actively inhibiting C. What does activating A tend to do to C?
A: It releases C, making C more likely to fire.
Extra: C still needs enough excitatory drive to reach threshold.

---

Q: [Starter Kit / Feedback Inhibition] A cell excites an inhibitory neuron that connects back to it. What is the likely effect?
A: The original cell's activity is limited.
Extra: The more the cell drives the brake, the more braking it tends to receive.

---

Q: [Starter Kit / Synaptic Strength] How can the same cells produce different behavior after practice?
A: Use can change synaptic strengths, so different input combinations now reach threshold.
Extra: A part's role depends on its connections and current activity.

---

Q: [Starter Kit / Brain Claims] An ad says a product "boosts brain activity." What must it show before this counts as a benefit?
A: A measured improvement in an outcome that matters, such as performance.
Extra: More activity is not automatically better; ask which signal, acting on what.

---

Q: [Starter Kit / Confounds] Students who sleep longer score higher. What makes family stress a possible confound here?
A: It could differ between short and long sleepers and also affect scores.
Extra: It is a rival explanation to test, not a proven cause.

---

Q: [Starter Kit / Random Assignment] Why does assigning people to groups by chance strengthen a causal claim?
A: It tends to balance other differences between groups, including ones nobody measured.
Extra: Chance imbalances can remain, especially in small groups, and conditions must still be matched.

---

Q: [Starter Kit / Control Condition] A group's memory improves after a month of training. Why is a comparison group needed?
A: To show how much change would have happened without the training.
Extra: Practice on the test or the passage of time could produce the improvement.

---

Q: [Starter Kit / Whether vs How] A fair experiment shows that training improves recall. What question about mechanism remains open?
A: How changes in neurons or synapses produced the improvement.
Extra: Showing that X changes an outcome does not by itself show the pathway.

---

Q: [Starter Kit / Generalization] A trial in university students finds a study method helps word recall. Why be cautious about applying it to older adults learning a motor skill?
A: Both the people and the outcome differ from what was tested.
Extra: This limits confidence in the transfer; it does not show the method will fail.

---

Q: [Starter Kit / Reversed Conditionals] "90% of fires trigger the alarm." Which different question tells you how much to trust a ringing alarm?
A: Of all the times the alarm rings, what fraction are fires?
Extra: The group named after "if" or "of" goes on the bottom of the fraction.

---

Q: [Starter Kit / Base Rates] Of 1,000 nights, 20 have fires. An alarm rings on 90% of fire nights and 10% of other nights. If it rings, what is the chance of fire?
A: 18 / (18 + 98) = about 16%.
Extra: False alarms outnumber true ones because non-fire nights are far more common.

---

Q: [Starter Kit / Brain Activity Inference] Why doesn't one active brain area prove that a person is having one particular feeling?
A: The area may also be active during other thoughts or feelings.
Extra: Reasoning backwards needs to count how often the activity occurs without that feeling.

---

Q: [Starter Kit / Averaging] Why does averaging independent repeated trials give a steadier estimate of a signal?
A: Random upward and downward noise partly cancels.
Extra: A signal that changes across trials can be blurred by averaging.

---

Q: [Starter Kit / Noise vs Bias] A scale reads 2 kg too heavy every time. Why won't averaging more readings fix it?
A: The error is a consistent bias, so it does not cancel.
Extra: Averaging reduces random noise, not bias or confounds.

---

Q: [Starter Kit / Many Tests] You run 200 tests with no real effects, each with a 5% false-alarm chance. How many false alarms do you expect?
A: 10.
Extra: This is a long-run average; one batch may give more or fewer.

---

Q: [Starter Kit / Replication] Why retest a "winning" result on new data?
A: A lucky hit is unlikely to win again, while a real effect has a better chance of reappearing.
Extra: One failed retest does not prove there is no effect, since measurements are noisy.
