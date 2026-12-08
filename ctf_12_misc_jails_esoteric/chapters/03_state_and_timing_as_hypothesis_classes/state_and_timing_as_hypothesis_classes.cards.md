---
deck: Learning::ctf_12_misc_jails_esoteric
tags: [weave, ch03]
status: draft
---

Q: [Ch03 / Persistent hidden state] A service's output depends on $(\text{input}, S)$. What single experiment shows that $S$ matters?
A: Change only $S$ (wipe or withhold it), repeat the same input, and see whether the output changes.
Extra: Holding the input fixed isolates $S$ as the only variable, so any output change is attributable to it.

---

Q: [Ch03 / State-reset test] Why does the reset you choose decide which location of hidden state you are testing?
A: Each location for $S$ (cookie, session, file on disk, process memory) is cleared by a different reset, so a reset only tests the location it actually clears.
Extra: A reset that doesn't touch the real location gives a false "no state" result.

---

Q: [Ch03 / Replay vs state-reset] How do *replay* and the *state-reset test* differ in what they do to hidden state?
A: Replay restores an earlier piece of the state. The reset test wipes or withholds it. Both then repeat an input.
Extra: Replay shows what an old state produces; reset shows what no state produces.

---

Q: [Ch03 / Refuted misconception] A `/counter` endpoint returns something different on every call. Why is "it's random" the wrong conclusion?
A: The values follow a pattern (+1), and deleting the state file reset the output to `hit 1`. Random output wouldn't reset on demand.
Extra: Changing output only shows it depends on something other than your input; the pattern and the reset test show what.

---

Q: [Ch03 / Refuted misconception] After restarting a service, `/counter` printed `hit 4` instead of `hit 1`. What does this show about restart as a reset?
A: Restart does not clear everything: the state was on disk, so it survived.
Extra: A restart only clears in-memory state, so it is the wrong reset for disk-backed state.

---

Q: [Ch03 / Transfer] An endpoint's output increments on each call. Which first move best separates "hidden state" from "randomness"?
A: Wipe or withhold the suspected state (e.g. delete the state file) and repeat the same input; a deterministic return to the starting value indicates state.
Extra: Randomness has no state to wipe, so it would not return to a fixed baseline.

---

Q: [Ch03 / Honesty ledger] Why separate "verified by my own runs" from "verified via public writeups only" when documenting a technique?
A: A writeup is someone else's observation and may not reproduce in your environment; only your own runs are first-hand evidence.
Extra: Labeling the evidence tier tells a future reader how much to trust each claim.

---

Q: [Ch03 / Timing channel triage] Which combination of observations should add "timing side-channel" to your hypothesis set first?
A: An interactive prompt that gives byte-identical replies to different wrong guesses, and replaying an input gives the same answer both times.
Extra: Identical replies leave no content signal, and stable replay rules out hidden state, so the only remaining signal is latency.

---

Q: [Ch03 / Timing channel triage] Why does "replay gives the same answer both times" matter when you suspect a timing channel?
A: It rules out hidden state as the explanation for the behavior.
Extra: Hidden state would make the second identical input behave differently from the first.

---

Q: [Ch03 / Timing evidence] Why is one slow response not evidence of a correct character?
A: A single measurement is an anecdote; jitter alone can produce it. Evidence is a cluster of repeated trials compared against a known-wrong baseline.
Extra: Only repeated trials let you tell a real per-character signal from noise.

---

Q: [Ch03 / Timing vs crypto] True or false: timing side-channels only matter in cryptography challenges. Give the boundary.
A: False. DamCTF's was a plain misc password prompt and Google CTF's `avr` was embedded-firmware login code; neither involved a cipher.
Extra: Any check that exits early on the first mismatch can leak timing, whatever the domain.

---

Q: [Ch03 / Cost estimation] Why is keyspace size a misleading cost metric before you've checked for a side channel?
A: A channel that reveals one character at a time turns an exponential brute force into a cheap linear sweep.
Extra: Check for a side channel before estimating brute-force time, or you may reject a feasible attack.

---

Q: [Ch03 / Timing error trap] Why must you re-baseline as your known prefix grows?
A: Absolute latency can drift as the prefix lengthens even though the per-character signal is still real, so comparisons against an old baseline mislead.
Extra: Compare candidates against a baseline measured at the same prefix length.

---

Q: [Ch03 / Timing stop signal] All candidates cluster within your jitter floor with no clear outlier after a reasonable trial count. What should you do?
A: Re-triage: widen the experiment or abandon the timing hypothesis rather than keep staring at the same numbers.
Extra: Without an outlier more reading won't help, so change the experiment or the hypothesis.

---

Q: [Ch03 / Race conditions] What does a race condition's outcome depend on, and where does it live?
A: It depends on the interleaving of overlapping operations, and it lives in a check-then-act gap.
Extra: If operations are atomic, there is no gap for interleaving to exploit.

---

Q: [Ch03 / Race vs state vs non-determinism] After a reset and a sequential first run (identical and unremarkable), overlapping the requests produces results that differ from sequential and vary between trials. What is the likely class?
A: A race condition.
Extra: Only overlap introduces the difference, and the variation between trials reflects different interleavings.

---

Q: [Ch03 / Race vs state vs non-determinism] A sequential transcript reproduces the oddity itself, identically each time. Which class is it, and why does overlap add nothing?
A: Hidden state. The oddity follows from the order of inputs, so if operations are atomic, overlapping them changes nothing.
Extra: Sequential reproducibility means the cause is carried in state, not in timing between operations.

---

Q: [Ch03 / Race vs state vs non-determinism] Sequential runs of the same input already differ from each other. Race, state, or something else?
A: Non-determinism: neither a race nor hidden state.
Extra: A race needs overlap to differ, and state makes sequential runs repeatable, so differences with no overlap point to randomness in the target.

---

Q: [Ch03 / Refuted misconception] Why is "any inconsistency is a race" wrong?
A: A server that returns varying output with no overlapping requests is simply non-deterministic. The inconsistency was there in sequential runs.
Extra: Check sequential runs first; a race requires overlap to produce the difference.

---

Q: [Ch03 / Race boundary] True or false: race conditions are mainly a binary-exploitation topic. What examples refute it?
A: False. CVE-2016-5195 is kernel-level, CVE-2018-15664 is a path check-then-use in a container tool, and the same shape fits plain web coupons.
Extra: The shape (check, gap, act) appears wherever a validated condition can change before use.

---

Q: [Ch03 / Transfer] A web coupon is validated, then marked used in a later step. Which hypothesis class does this suggest, and what is the discriminating test?
A: A race (check-then-act gap). Reset, run sequentially first (expect one successful redeem), then overlap the requests and see whether the outcome differs from sequential.
Extra: The coupon check and the "used" update are separate operations, which is exactly the gap overlap can exploit.

---

Q: [Ch03 / Time rule] When should you stop and re-triage a race hypothesis?
A: After about 20 minutes, if sequential runs disagree with each other, or if dozens of overlapped trials never differ from sequential.
Extra: Sequential disagreement points to non-determinism; no overlapped difference suggests no usable gap.

---

Q: [Ch03 / Hypothesis-class ordering] You see identical replies to wrong guesses, stable replay, and no oddity in sequential transcripts. Which class do you add next, and which two do you set aside?
A: Add timing side-channel. Set aside hidden state (stable replay) and non-determinism (repeatable behavior).
Extra: Each hypothesis class predicts a different pattern across replay, sequential, and overlapped runs.
