## Channel limits and media

### Advance Organizer

**Where we are.** Chapter 2 asks how bits travel over a physical medium. The previous unit, *From bits to signals*, showed that a sender turns bits into symbols (distinct values of a physical quantity such as voltage) and a receiver recovers the bits by sampling those values at the right moments.

**The problem this unit solves.** That picture assumed the receiver sees the signal exactly as it was sent. Real media never deliver that. This unit gives you three tools:

1. **Attenuation, noise, and signal-to-noise ratio** (why received signals are imperfect).
2. **Bandwidth in Hz versus bit rate, and the capacity ceiling** (what limits how fast bits can go).
3. **Media trade-offs** (why you pick twisted pair, fiber, or radio for different jobs).

By the end you should be able to predict, without running anything, whether a link will get faster, slower, or more error-prone when you change its distance, its noise, or its frequency range.

> [!question] Entry Prediction  
> A copper cable of a given type carries 1 Gbit/s cleanly over 100 m. You replace it with a 1 km run of the same cable type, still sending 1 Gbit/s. Using only the ideas of the previous unit and the delay equation from chapter 1, predict what changes. Is the main trouble that bits arrive much later, or that the receiver misreads some of them? Commit to an answer and a reason.

> [!check]- Answer & Why  
> The main trouble is misreading, not lateness. Propagation delay is distance / speed, and signals in copper travel at roughly $2 \times 10^8$ m/s. For 1 km that is $1000 / (2 \times 10^8) = 5$ microseconds, which is tiny and nothing like a 10-times penalty. What does change is that the signal weakens along the wire while random disturbances stay the same size. Weak symbols are harder to tell apart, so sampling gives wrong values more often. The rest of this unit builds that cause-and-effect chain.

### Concrete-to-Abstract Model

**Concrete case: shouting across a field.** You say "yes" or "no" to a friend by voice. Standing 5 m away, they hear you clearly. At 200 m, your voice has gotten quieter (**attenuation**: the signal's strength drops as it travels), while the wind and traffic are as loud as before (**noise**: unwanted random disturbance added to the signal). Your friend now hears a faint word on top of a constant hiss, and sometimes guesses wrong. You could speak more slowly, or use only two clearly different words instead of ten similar ones. Both tricks trade speed for reliability.

**Representational model.** Engineers compare the two loudness levels as a ratio called the **signal-to-noise ratio (SNR)**: signal power divided by noise power. Because the ratios span huge ranges, they are often written in **decibels (dB)**, where every +10 dB means "10 times bigger as a ratio": 10 dB is a ratio of 10, 20 dB is 100, and 30 dB is 1000.

```mermaid
graph LR
  D["Longer distance"] --> A["Attenuation: weaker signal at receiver"]
  A --> S["Lower SNR = signal / noise"]
  N["Noise: interference, heat, crosstalk"] --> S
  S --> L["Fewer symbol levels tell-apart-able"]
  H["Bandwidth in Hz: width of usable frequencies"] --> R["Fewer or more symbols per second"]
  L --> C["Capacity ceiling in bit/s"]
  R --> C
  S --> E["Chance of a wrong sample is never zero"]
```

**Two knobs set the bit rate.** Bit rate = (symbols per second) × (bits per symbol).

- **Symbols per second** is limited by **bandwidth in Hz**. A **hertz (Hz)** means one cycle per second. A channel's bandwidth is the width of the range of frequencies it passes without crushing them. A channel passing 3100 Hz of frequencies can carry at most about $2 \times 3100 = 6200$ symbols per second before symbols blur into each other.
- **Bits per symbol** is limited by SNR. With $M$ distinguishable levels, each symbol carries $\log_2 M$ bits. Here $\log_2 M$ asks "2 to what power gives $M$?", so 16 levels give 4 bits because $2^4 = 16$. Noise blurs levels together, so lower SNR means fewer levels you can safely tell apart.

**The invariant (Shannon capacity).** Combining both knobs, the best any scheme can do on a noisy channel is

$$
C = B \log_2\!\left(1 + \frac{S}{N}\right)
$$

where $C$ is the capacity ceiling in bit/s, $B$ is bandwidth in Hz, and $S/N$ is the plain ratio (not dB). Capacity grows in direct proportion to $B$, but only slowly (logarithmically) with SNR.

### Worked -> Faded Practice + Misconception Repair

**Worked example: an old telephone line.** The line passes about $B = 3100$ Hz and has an SNR of 30 dB.

1. *Convert dB to a ratio.* 30 dB = three steps of ×10, so $S/N = 1000$. The formula needs the ratio, not the dB number.
2. *Add one.* $1 + 1000 = 1001$.
3. *Take the log.* $\log_2 1001$ is a little under 10, because $2^{10} = 1024$. It is about 9.97.
4. *Multiply by bandwidth.* $C \approx 3100 \times 9.97 \approx 30{,}900$ bit/s, about 31 kbit/s.
5. *Sanity-check with the two knobs.* At most 6200 symbols/s. With 16 levels, that is 4 bits per symbol, so $6200 \times 4 = 24{,}800$ bit/s. That is below the ceiling, so a real modem can do it. Claiming 40 kbit/s on this line would break the ceiling.

> [!question] Faded Step  
> A radio channel is $B = 20$ MHz wide (that is 20,000,000 Hz) with $S/N = 255$ (as a ratio). Fill in the blanks: (a) what is $1 + S/N$ and its $\log_2$? (b) what is $C$ in Mbit/s? (c) Predict, without recomputing fully, the new ceiling if the bandwidth doubles to 40 MHz, and separately if SNR roughly doubles to 511 instead. Which change helps more?

> [!check]- Answer & Why  
> (a) $1 + 255 = 256 = 2^8$, so $\log_2 256 = 8$. (b) $C = 20{,}000{,}000 \times 8 = 160{,}000{,}000$ bit/s = 160 Mbit/s. (c) Doubling $B$ to 40 MHz doubles the ceiling to 320 Mbit/s, because $B$ multiplies everything. Doubling SNR to 511 gives $1 + 511 = 512 = 2^9$, so $\log_2$ becomes 9 and $C = 20{,}000{,}000 \times 9 = 180$ Mbit/s, only 12.5% more. Extra spectrum pays off far more than extra signal strength, which is why wider channels are the main route to higher rates.

**Misconception 1: "Bandwidth in Hz and bandwidth in bit/s are the same thing."** They are different quantities that share a word. Hz bandwidth is a physical property of the channel (a width of frequencies). Bit/s "bandwidth" (the sense used in chapter 1) is a rate you achieve. The formula $C = B\log_2(1+S/N)$ shows the link: the same 3100 Hz line gave about 31 kbit/s at one SNR and would give far less at a lower SNR. If you see "bandwidth" with Hz, it is the channel; with bit/s, it is the rate.

**Misconception 2: "Signals travel far faster in fiber than in copper."** Propagation speed is similar in both, about two-thirds the speed of light, roughly $2 \times 10^8$ m/s. Over 1000 km, either takes $10^6 / (2 \times 10^8) = 5$ ms. Radio in air is somewhat faster, near $3 \times 10^8$ m/s. Fiber differs in **attenuation** (light in glass loses about 0.2 dB per km, so after 50 km it has lost 10 dB, a factor of 10, and still arrives usable) and in the very wide frequency range it can carry. Fiber wins on reach and rate, not on delay.

### Media trade-offs

| Medium | What carries the signal | Typical reach at high rates | Main strength | Main weakness |
| --- | --- | --- | --- | --- |
| **Twisted pair** (copper wire pairs) | Electrical voltage | About 100 m for Ethernet at 1 to 10 Gbit/s | Cheap, easy to install | Attenuation rises steeply with frequency; picks up electrical noise |
| **Optical fiber** | Light pulses in glass | Hundreds of m (multimode) to 10 km or more (single-mode) | Low attenuation, huge usable frequency range, immune to electrical noise | Costlier equipment, careful installation |
| **Radio** | Electromagnetic waves through air | Meters to kilometers, depending on power and frequency | No cable, supports moving devices | Signal spreads out (power falls with the square of distance), walls absorb it, and others share the same spectrum |

Two details explain the table. Twisted pair twists its two wires so that interference hits both equally. The receiver looks at the *difference* between them, so the shared disturbance cancels. Radio's trouble is that its "noise" includes other people's transmissions on the same frequencies, so spectrum is a shared resource.

**Why error-free delivery is never guaranteed here.** Noise is random and the SNR is finite, so there is always some small chance that a sample lands on the wrong side of a decision boundary. Engineers make this chance tiny but cannot make it zero. A bit error rate of 1 wrong bit in $10^9$ sounds excellent, yet at 1 Gbit/s ($10^9$ bit/s) it means about one wrong bit every second. This layer's contract is "do your best to move these bits", not "the bits arrive correct". Higher layers must cope with that, and later units show how.

> [!question] Exit Check (Production & Transfer)  
> (1) In your own words, explain why moving from 100 m to 1 km of the same copper cable at the same bit rate causes more wrong bits, even though signal speed barely matters. Name attenuation, noise, and SNR in the chain.
>
> (2) A factory needs a 10 Gbit/s link between two buildings 400 m apart. The path passes heavy electric motors. Choose among twisted pair, fiber, and radio, and justify with distance, noise, and rate. Also estimate the propagation delay.

> [!check]- Answer & Why  
> (1) Over a longer cable, attenuation lowers the signal's strength at the receiver, while noise stays about the same size. So SNR falls. With lower SNR, fewer symbol levels can be told apart, and each sample has a greater chance of landing on the wrong level, so more bits are misread. The 5 µs of extra delay is negligible by comparison.
>
> (2) Choose fiber. Twisted pair reaches about 100 m, so 400 m is too far at 10 Gbit/s, and motors generate electrical noise that would add to its disturbances. Radio at 10 Gbit/s would struggle with limited shared spectrum, interference, and obstacles. Fiber has low attenuation, is unaffected by electrical interference, and has ample frequency range. At this length, check that the fiber type is rated for 400 m at 10 Gbit/s, since single-mode is the safe choice. Propagation delay is $400 / (2 \times 10^8) = 2$ µs, so the medium choice is about reach and noise, not speed.

### Retention Anchors

- **Core primitives.**
  - Attenuation: signal strength falls with distance.
  - Noise: unwanted random disturbance added to the signal.
  - SNR: signal power ÷ noise power (as a ratio; dB is the same ratio on a log-style scale where +10 dB = ×10).
  - Bandwidth in Hz: width of usable frequencies.
  - Bit rate in bit/s: what you achieve on that channel.
  - Capacity ceiling: $C = B\log_2(1 + S/N)$.
- **Causal edges.**
  - Longer distance → more attenuation → lower SNR → fewer distinguishable levels → lower achievable rate and more misread samples.
  - Wider Hz bandwidth → more symbols per second → higher ceiling, in direct proportion.
  - Higher SNR → higher ceiling, but only logarithmically.
  - Propagation speed is similar across copper, fiber, and air, so medium choice is about reach, noise, and rate rather than delay.
- **Boundary conditions.**
  - Hz bandwidth and bit/s bandwidth are different quantities.
  - The formula uses SNR as a plain ratio, not in dB.
  - The ceiling cannot be exceeded, but real systems sit below it.
  - At nonzero noise, the chance of a wrong bit is never exactly zero, so error-free delivery is not this layer's promise.
