---
deck: Learning::networking
tags: [weave, ch02]
status: draft
---

Q: [Ch02 / Signals: clock drift] Why can a receiver that agrees on the nominal bit rate still lose its place in a long transmission?
A: The two clocks differ slightly, so the sampling error accumulates with every bit until a sample falls in the wrong bit cell.
Extra: With relative mismatch $\varepsilon$, drift is $N\varepsilon T$, so it grows with the number of bits since the last alignment.

---

Q: [Ch02 / Signals: slip limit] Sender and receiver clocks differ by 100 ppm, the first sample is mid-bit, and there is no resynchronization. After about how many bits does sampling slip?
A: About 5,000 bits.
Extra: $N_{\max} = 0.5/\varepsilon = 0.5/10^{-4}$, the point where drift reaches half a bit time.

---

Q: [Ch02 / Signals: clock recovery] Why do edges in the data signal stop clock drift from building up indefinitely?
A: Each edge carries the sender's timing, so the receiver re-aligns to it and restarts the drift count from zero.
Extra: The agreed rate sets only the nominal pace; edges correct the actual alignment.

---

Q: [Ch02 / Signals: Manchester decoding] Using 1 = L→H and 0 = H→L, the mid-cell edges are L→H, H→L, H→L, L→H. What are the bits?
A: 1001
Extra: Read only the mid-cell edges; boundary transitions between cells carry no data.

---

Q: [Ch02 / Signals: Manchester trade-off] What does Manchester coding pay to guarantee synchronization for any data pattern?
A: More level changes per bit, up to two per bit time.
Extra: The guaranteed mid-cell edge keeps the gap between usable timing edges at no more than $1T$.

---

Q: [Ch02 / Signals: symbol rate vs bit rate] A link sends 25 million symbols per second using 16 distinct levels. What is its bit rate?
A: 100 Mbit/s
Extra: 16 levels encode $\log_2 16 = 4$ bits per symbol.

---

Q: [Ch02 / Signals: voltage vs rate] A sender doubles its voltage swing but keeps the same symbol rate and encoding. What happens to the bit rate?
A: It stays the same.
Extra: A larger swing may raise SNR and permit a denser encoding, but the rate changes only if symbols per second or bits per symbol change.

---

Q: [Ch02 / Channel: attenuation] Why can a longer cable force a lower data rate even when the noise level is unchanged?
A: Attenuation weakens the signal, lowering SNR, so fewer levels can be reliably distinguished.
Extra: The receiver separates levels against the noise, so shrinking the gaps between levels causes more misreads.

---

Q: [Ch02 / Channel: two bandwidths] How does bandwidth in Hz differ from "bandwidth" in bit/s?
A: Hz is the width of usable frequencies; bit/s is the data rate achieved over the channel.
Extra: They are related through SNR and encoding, so equal Hz does not imply equal bit/s.

---

Q: [Ch02 / Channel: decibels] A channel's SNR is 20 dB. What value of $S/N$ goes into the Shannon formula?
A: 100
Extra: Each +10 dB multiplies the power ratio by 10, and the formula takes the plain ratio.

---

Q: [Ch02 / Channel: Shannon ceiling] A channel has $B = 1$ MHz and $S/N = 1023$. What is its capacity?
A: 10 Mbit/s
Extra: $C = 10^6 \log_2(1024)$; this is a ceiling that real systems sit below.

---

Q: [Ch02 / Channel: bandwidth vs SNR] At $S/N = 1000$, which raises capacity more: doubling $B$ while holding SNR fixed, or doubling SNR while holding $B$ fixed?
A: Doubling $B$. It doubles capacity, while doubling SNR adds only about 10%.
Extra: Boundary on the unit's "direct proportion" claim: it assumes fixed SNR, and at fixed signal power a wider band usually admits more noise.

---

Q: [Ch02 / Media: delay] Why would replacing a copper run with fiber of the same length barely change propagation delay?
A: Signals travel at broadly similar speeds in both.
Extra: Fiber's main advantages are reach, noise immunity and achievable rate.

---

Q: [Ch02 / Duplex: full vs half] On an otherwise idle link at the same rate, why does full duplex not halve the time of an idealized one-way transfer?
A: Each direction still runs at the link rate, so $t = \text{size}/\text{rate}$ is unchanged.
Extra: Full duplex removes contention between directions, which matters when both are sending.

---

Q: [Ch02 / Autonegotiation: mismatch] One end is forced to 100 Mbit/s full duplex and the other autonegotiates. Which duplex does the autonegotiating end choose?
A: Half duplex, which creates a mismatch.
Extra: It can detect the speed from the signal but gets no duplex announcement. [Unverified] This forced-mode case applies to 10/100; 1000BASE-T relies on autonegotiation.

---

Q: [Ch02 / Autonegotiation: symptom] Why can a duplex mismatch look like a software fault under two-way traffic?
A: The link stays up, but lost data causes higher-layer timeouts and resends that collapse throughput.
Extra: "Up" means signal and link setup are present, not that the two ends use matching modes.

---

Q: [Ch02 / Link state: flapping] An application freezes periodically and `carrier_changes` rises with each freeze. What is happening at the link?
A: The link is flapping: it repeatedly drops, renegotiates and comes back up.
Extra: A marginal SNR is one cause, so use a wiggle test, `dmesg` timestamps and one-part-at-a-time swaps.

---

Q: [Ch02 / Diagnosis: counters] Why is a single reading of a high RX error counter not evidence of a current fault?
A: The counter is cumulative, so the errors may all be old.
Extra: Compare two snapshots to see whether it is still rising.

---

Q: [Ch02 / Diagnosis: errors vs drops] RX drops are rising while RX errors stay flat. Where do you investigate first?
A: Host load and queues.
Extra: A drop means data was discarded; by itself it proves neither a damaged signal nor network congestion.

---

Q: [Ch02 / Diagnosis: isolation] RX errors keep rising at the same rate after you swap only the cable. What did the test accomplish?
A: It made the original cable an unlikely cause, so you can move to the next suspect.
Extra: [Inference] This assumes the replacement cable is good and the measurement used comparable traffic.

---

Q: [Ch02 / Diagnosis: loopback] Why is a successful `ping 127.0.0.1` useless as a cable test?
A: The traffic stays inside the host and never reaches the network port or cable.
Extra: A hardware loopback plug is different because it sends the signal out through the physical port and back.

---

Q: [Ch02 / Diagnosis: captures] Why can a packet capture look clean while the CRC error counter is rising?
A: The network card usually discards damaged frames before the capture tool sees them.
Extra: Use interface counters to judge physical-layer health, not the capture alone.

---

Q: [Ch02 / Diagnosis: slow but error-free] A gigabit-capable link is slow, but all error and drop counters are flat. What physical-layer fact should you check before moving up a layer?
A: The negotiated speed (for example, with `ethtool`).
Extra: Correction to the unit's decision table: flat counters do not prove Layer 1 is clean. [Unverified] A faulty wire pair can leave a link running error-free at 100 Mbit/s.
