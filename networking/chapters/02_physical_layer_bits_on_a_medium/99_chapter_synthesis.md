## Chapter 2 Synthesis: Physical Layer: Bits on a Medium

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Signal over time<br/>(symbols per time slot)"] --> B["Bit rate = symbol rate × bits per symbol"]
    A --> C["Receiver samples at chosen instants"]
    C --> D{"Separate clocks?"}
    D -->|"yes"| E["Mismatch ε → drift d = NεT"]
    E --> F["Slip after N_max = 0.5/ε bits"]
    G["Guaranteed edges<br/>(e.g. Manchester)"] --> H["Receiver re-aligns → N reset to 0"]
    H --> F
    F -. "prevented by" .-> H
    G -. "cost: more level changes per bit" .-> B
    I["Distance"] --> J["Attenuation ↑"]
    J --> K["SNR ↓"]
    L["Noise"] --> K
    K --> M["Fewer distinguishable levels"]
    M --> N["Lower achievable rate<br/>more misread samples"]
    O["Bandwidth B in Hz"] --> P["Capacity C = B·log2(1 + S/N)"]
    K --> P
    P --> Q["Ceiling on bit rate<br/>(real systems sit below)"]
    N --> R["Bit errors never exactly zero"]
    S["Duplex mode:<br/>half vs full"] --> T["Autonegotiation:<br/>announce capabilities, pick best common mode"]
    T --> U["Link state:<br/>Down → Negotiating → Up"]
    V["Forced end sends no announcement"] --> W["Partner guesses half → duplex mismatch"]
    W --> X["Clashes + two-way traffic → loss"]
    X --> Y["Timeouts and resends<br/>→ throughput collapse"]
    K -->|"marginal"| Z["Signal repeatedly lost → flapping"]
    Z --> U
    R --> AA["Diagnosis: counters (errors, drops, carrier_changes)"]
    X --> AA
    Z --> AA
    AA --> AB["Two snapshots → change one variable → measure"]
    R --> AC["Chapter 3: framing + CRC<br/>detect what Layer 1 cannot promise"]
```

### Side-by-Side Discrimination Table

| Concept pair | Use / mean A when… | Use / mean B when… | Failure mode if confused |
| --- | --- | --- | --- |
| **Bit rate vs symbol rate** | A, bit rate (bit/s): you count information delivered per second. | B, symbol rate (symbols/s): you count how often the signal changes level per second. | Assuming higher voltage or more level changes means more bits per second. Bit rate = symbol rate × bits per symbol. |
| **Bandwidth in Hz vs bandwidth in bit/s** | A, Hz: width of usable frequencies, an input to $C = B\log_2(1+S/N)$. | B, bit/s: the rate you actually achieve (or advertise). | Plugging a bit/s figure into the capacity formula, or expecting more Hz to be the same as more bit/s. |
| **SNR as ratio vs SNR in dB** | A, ratio: the form $C = B\log_2(1+S/N)$ needs. | B, dB: a log-style scale where +10 dB = ×10. | Putting 30 (dB) into the formula instead of 1000 (ratio). |
| **Capacity ceiling vs achieved rate** | A, ceiling: the theoretical maximum for a given B and S/N. | B, achieved: what real hardware reaches, always below A. | Treating the ceiling as a guarantee, or expecting a rate above it. |
| **Self-clocked encoding (Manchester) vs separate clocks only** | A, Manchester: the data guarantees an edge in every bit cell, so the receiver re-aligns constantly. | B, separate clocks: the receiver relies on its own clock and slips after $N_{\max} = 0.5/\varepsilon$ bits. | Believing an "agreed rate" alone keeps the receiver aligned. Boundaries are inferred from edges. |
| **Half vs full duplex** | A, half: one direction at a time on a shared channel; clashes are possible. | B, full: each direction has its own channel; no sharing between directions. | Expecting full duplex to double one flow's speed. $t = \text{size}/\text{rate}$ per direction is unchanged. |
| **Forced setting vs autonegotiation** | A, forced: the end sends no announcement. | B, autonegotiation: the ends announce capabilities and pick the best common mode. | A forced end next to an autonegotiating partner → the partner guesses half → mismatch. |
| **Link "Up" vs link healthy** | A, Up: signal present and negotiation finished at each end. | B, healthy: matched modes, stable link, low errors. | Reading "Up" as proof there is no mismatch or flapping. |
| **RX errors vs drops** | A, errors: frames received damaged. Check negotiation, then cable, port, transceiver. | B, drops: frames discarded, often by load or host queues, with errors flat. | Reading "dropped" as proof of congestion, or chasing the wire when the queue is the problem. |
| **No link vs flapping link** | A, no link (LED off): reseat, loopback plug, then swap one part at a time. | B, flapping (`carrier_changes` rising): wiggle test, check `dmesg` timestamps, swap one part at a time. | Treating an intermittent fault as a static one, and missing it because a single snapshot looks fine. |

### Interleaved Practice Set

> [!question] Problem 1: The "software" slowdown  
> A server's uplink shows as Up at 1 Gbit/s. File transfers in one direction are fine, but whenever the server sends and receives heavily at the same time, throughput collapses and applications report timeouts. A colleague wants to profile the application code. Another colleague says the port on the switch was hard-coded to "1000 full" last month, but the server NIC is still on autonegotiation. Explain the likely chain of cause and effect, and name the first counter-based check you would run.

> [!check]- Answer & Why  
> **Likely cause:** a duplex mismatch. The forced switch port sends no announcement, so the autonegotiating server cannot learn the duplex setting and guesses half duplex.
>
> **Chain:** mismatch + two-way traffic → the half-duplex end treats incoming frames as clashes and detects them late → frames lost or damaged → higher layers time out and resend → throughput collapses. One-way transfers work because there is no simultaneous opposing traffic to clash with. That is why this looks like a software fault.
>
> **First check:** take two snapshots of the interface counters a short interval apart during a heavy two-way transfer (counters are cumulative, so one snapshot is meaningless) and see whether RX **errors** are climbing. Rising errors point to negotiation first, which matches the decision trigger "RX errors rising → check negotiation." Then fix the mismatch by configuring both ends the same way, and re-measure.
>
> **Why not profile the code:** "Up" means signal present and negotiation finished at each end, not matched modes. The link state does not rule out Layer 1/2 negotiation faults.

> [!question] Problem 2: Two clocks, one transmission  
> Two devices send bits at a nominal 10 Mbit/s over separate clocks with a mismatch of $\varepsilon = 0.0001$ (100 ppm). (a) With no edges in the data to re-align on, after about how many bits could the receiver slip by half a bit time? (b) Over the span of that many bits, how much time does that represent at 10 Mbit/s? (c) Why does Manchester avoid this problem, and what does it cost?

> [!check]- Answer & Why  
> **(a)** $N_{\max} = 0.5/\varepsilon = 0.5/0.0001 = 5000$ bits.
>
> **(b)** $T = 1/R = 1/(10 \times 10^6) = 0.1\,\mu\text{s}$ per bit. So 5000 bits take $5000 \times 0.1\,\mu\text{s} = 500\,\mu\text{s}$. (Check on drift: $d = N\varepsilon T = 5000 \times 0.0001 \times T = 0.5\,T$, which is half a bit time, as expected.)
>
> **(c)** Manchester puts an edge in every bit cell (1 = L→H, 0 = H→L), so the longest gap between edges is at most $1\,T$. The edges are timestamps from the sender's clock, so the receiver re-aligns constantly and $N$ resets to 0 long before drift accumulates to half a bit. This works regardless of the data pattern.
>
> **Cost:** more level changes per bit, so for the same bit rate the signal changes level more often, which demands more from the medium than a signal that changes less often.

> [!question] Problem 3: Which knob helps?  
> A link has bandwidth $B = 4$ MHz and SNR of 30 dB. (a) Convert the SNR to a ratio and compute the capacity ceiling, using $\log_2(1001) \approx 10$. (b) Engineers propose either doubling $B$ to 8 MHz, or improving SNR by another 30 dB (to 60 dB). Which gives the larger ceiling, and why? (c) A vendor claims the real product runs at exactly the ceiling. What is wrong with that claim?

> [!check]- Answer & Why  
> **(a)** 30 dB means +10 dB three times, so the ratio is $10^3 = 1000$. Capacity $C = B\log_2(1 + S/N) = 4\times10^6 \times \log_2(1001) \approx 4\times10^6 \times 10 = 40$ Mbit/s.
>
> **(b)**
>
> - Doubling $B$: capacity scales in direct proportion → about **80 Mbit/s**.
> - Adding 30 dB: the ratio goes from 1000 to $10^6$, so $\log_2(10^6+1) \approx 20$ and $C \approx 4\times10^6 \times 20 = $ **80 Mbit/s**.
>
> Both give about the same ceiling here, but the cost differs sharply. Doubling the bandwidth doubles the ceiling directly. Raising SNR has to multiply the signal-to-noise power ratio by 1000 to get the same doubling, because SNR helps only logarithmically. This is why extra Hz is typically the more efficient lever at already-high SNR.
>
> **(c)** The ceiling cannot be exceeded and real systems sit below it. With nonzero noise the chance of a wrong bit is never exactly zero, so the ceiling is a limit, not a delivered rate.

> [!question] Problem 4: Reading the counters  
> You take two snapshots of an interface 60 seconds apart. Between them: `rx_errors` rose by 0, `rx_dropped` rose by 4,200, `carrier_changes` rose by 0, and users report slowness. Another interface on a different host, over the same 60 s, shows `rx_errors` +3,800 and `carrier_changes` +6. For each interface, say which layer to look at next and what you would do first. Also state one trap each to avoid.

> [!check]- Answer & Why  
> **Interface 1 (drops rising, errors flat, carrier stable):** the wire is not the problem. Look at load and host queues (for example whether the host is receiving faster than it can process). *Trap:* assuming "dropped" is proof of congestion on the network, or swapping cables, which would be a change that cannot fix a host-side drop.
>
> **Interface 2 (errors rising, `carrier_changes` rising):** this is a physical-layer fault with intermittent signal loss. Start with the flapping procedure: wiggle test on the cable, check `dmesg` timestamps to see when carrier is lost, then swap one part at a time (cheapest first: cable, then port, then transceiver), re-measuring after each change. Also check negotiation since errors are rising. *Trap:* replacing several parts at once, which leaves you unable to tell which one mattered. An unsuccessful single swap still earns its keep because it removes a suspect.
>
> **Common to both:** the counters are cumulative, which is why the diagnosis needed two snapshots. Both diagnoses came from the *difference*, not the absolute values.

### Novel Transfer Challenge

> [!question] The warehouse robot link  
> A warehouse deploys a robot that connects to a charging dock over a short serial link through a slip-ring connector (a rotating contact). The designers use **separate clocks** on each side, send bits at a nominal rate with **no encoding guarantee of edges** (long runs of identical bits are possible), and rely on both ends being "set to the same rate." They are puzzled by two symptoms:
>
> 1. Occasionally, long messages arrive with the last part garbled, while short messages are always fine.
> 2. The link status LED on the dock blinks off and on a few times each hour, and the dock log shows "link up" events at roughly the same times the robot rotates through one particular angle.
>
> Using concepts from this chapter, explain both symptoms with separate causal chains, say what single change to the signaling scheme would address symptom 1 and what you would do to confirm the cause of symptom 2, and explain why fixing symptom 1 would *not* fix symptom 2 and vice versa.

> [!check]- Answer & Why  
> **Symptom 1: late garbling in long messages (clock drift).**
>
> - Separate clocks have a small mismatch $\varepsilon$. Drift accumulates as $d = N\varepsilon T$ with $N$ the number of bits since the receiver last re-aligned.
> - With no guaranteed edges, a long run of identical bits gives the receiver nothing to re-align on, so $N$ keeps growing.
> - Once $N$ reaches $N_{\max} = 0.5/\varepsilon$, the sampling instant slips by half a bit time and the receiver misreads bits or loses count.
> - Short messages end before $N$ gets that large, so they are fine. This matches the symptom.
> - "Set to the same rate" only sets the nominal pace. It does not give the receiver the boundaries between bits, which it must infer from edges.
>
> **Fix for symptom 1:** use an encoding that guarantees edges regardless of data, such as Manchester (1 = L→H, 0 = H→L), so that every bit cell has an edge, the longest gap is at most $1\,T$, and the receiver re-aligns constantly, resetting $N$ to 0. The cost is more level changes per bit, so the medium must tolerate a higher change rate for the same bit rate.
>
> **Symptom 2: link status flapping tied to the rotation angle (marginal signal).**
>
> - At that angle the slip-ring contact is poor, which increases attenuation and/or noise. The SNR falls to a marginal level, so the signal is repeatedly lost.
> - The link state machine then cycles Down → Negotiating → Up as the signal drops out and returns, which is flapping and appears as the LED blinking and "link up" events in the log.
> - The correlation with angle is the strong clue that the cause is physical and position-dependent rather than a data or timing issue.
>
> **Confirming symptom 2:** snapshot the counters at two points while holding the robot at the suspect angle versus other angles; look for `carrier_changes` rising (and errors rising) only at that angle; do a wiggle test on the connector; compare `dmesg`/dock log timestamps against the rotation. Then swap one part at a time (for example the slip ring or its cable) and re-measure after each change.
>
> **Why the fixes are independent:**
>
> - Manchester addresses *timing alignment* when the signal is present. It does not improve SNR, so a marginal contact still drops the signal and the link still flaps.
> - Repairing the contact addresses *signal quality*. It does not give the receiver edges, so the long-run drift problem on long messages would remain.
> - Both are Layer 1 problems, but they sit on different causal chains (clock mismatch versus attenuation, noise, and SNR), which is why they need separate diagnosis.
