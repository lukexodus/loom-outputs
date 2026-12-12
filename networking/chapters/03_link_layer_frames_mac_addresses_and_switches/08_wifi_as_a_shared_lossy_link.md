## Wi-Fi as a shared, lossy link

### Advance Organizer

**Where this fits.** You have already followed a frame across one link: destination MAC, source MAC, EtherType, payload, and a frame check sequence (FCS) that makes a receiver silently discard damaged frames. You have also seen that a hub shares one collision domain while a switch gives each port its own path. Wi-Fi is a *link layer* that runs over radio, and radio changes the rules.

**Refreshers from earlier units.**

- *Channel limits and media (ch02.it02):* every medium has noise, and the signal-to-noise ratio (SNR) caps how many bits per second you can recover. Radio is the noisiest and most shared of the media you compared.
- *Ethernet frames (ch03.it02):* a frame is one link's unit, and the FCS detects corruption but does not repair it.
- *Collision and broadcast domains (ch03.it04):* a hub makes everyone share one medium, and a switch gives each port its own full-duplex path.

**The problem this unit solves.** Many devices share the same airwaves, they cannot hear each other perfectly, and the signal weakens with distance. This unit covers three new ideas that handle this:

1. **CSMA/CA with per-frame acknowledgments and retries**: how stations take turns and confirm delivery.
2. **Association, SSIDs, and roaming**: how a device joins a network and moves between access points.
3. **Signal quality (RSSI, SNR) and rate adaptation**: how the link speed adjusts to conditions.

> [!question] Entry Prediction  
> A laptop sends a frame to its Wi-Fi router, and a burst of noise corrupts it in flight. On a wired Ethernet link, the receiver would find an FCS mismatch and silently discard the frame. Before reading on, predict two things. What does a *Wi-Fi* link do differently, and what will the user see when this happens often?

> [!check]- Answer & Why  
> Wi-Fi does not leave recovery to higher layers. The receiver sends a short **acknowledgment (ACK)** for every good frame, and if the sender gets no ACK it **retries**. The loss is hidden from higher layers, but each retry costs time on a shared channel. The user therefore sees no obvious errors, only **jitter** (delays that vary from packet to packet) and **lower throughput**. This is why Wi-Fi can feel "slow and stuttery" instead of "broken."

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a living-room conversation

Picture one room with a router in the corner (the **access point**, or AP), a laptop, and a phone. Everyone talks on the same radio channel, as if the room held one conversation where only one person can speak intelligibly at a time.

- If two people speak at once, both are garbled, as on an Ethernet hub.
- A person who is speaking cannot listen well. Their own voice is far louder than anyone else's, so they cannot notice "someone else started talking too."
- So the polite rule is: **listen first, wait a random moment, speak, and wait for the other side to say "got it."** No "got it" means you repeat yourself.

#### Representational: one frame's life

```mermaid
sequenceDiagram
    participant L as Laptop
    participant A as Access point
    L->>L: Listen: is the channel idle?
    L->>L: Count down a random backoff
    L->>A: Data frame (attempt 1)
    Note over A: Noise corrupts it, FCS mismatch, silently discarded
    Note over L: No ACK arrives, timeout event
    L->>L: Wait a longer random backoff
    L->>A: Data frame (attempt 2)
    A->>L: ACK
    Note over L: Frame delivered, higher layers never saw the loss
```

#### Abstract: the invariant rules

**CSMA/CA** stands for *carrier sense multiple access with collision avoidance*:

1. **Carrier sense:** listen before sending, and send only if the channel is idle.
2. **Random backoff:** wait a random number of short time slots, pausing the countdown whenever the channel turns busy. Randomness makes two waiting stations unlikely to pick the same moment.
3. **Acknowledge every unicast frame:** the receiver replies with an ACK after a good FCS check. A missing ACK is the *only* evidence of failure.
4. **Retry on timeout:** the sender doubles its backoff range after each failure and resends, up to a limit, then gives up.

*Collision avoidance* replaces Ethernet's *collision detection* (CSMA/CD) because a transmitting radio cannot hear a collision. Wi-Fi therefore avoids collisions up front and infers failure afterward from missing ACKs. A radio also cannot send and receive on the same channel at once, so Wi-Fi is **half duplex**.

### First-Principles Mechanism & Misconceptions

#### Joining a network: association

A Wi-Fi network is identified by an **SSID** (service set identifier), a human-readable name like `HomeNet`. The SSID is only a label. Each AP radio also has its own MAC address, called a BSSID, and many APs can share one SSID.

```mermaid
stateDiagram-v2
    [*] --> Scanning
    Scanning --> Joining: SSID found in AP announcements
    Joining --> Associated: AP accepts the device
    Joining --> Scanning: rejected (e.g. wrong password)
    Associated --> Scanning: signal lost, or device decides to roam
    note right of Associated
        Link layer is up here.
        An IP address is a separate step after this state.
    end note
```

**Association** is the AP registering your device as one of its clients. After that, the AP acts as a **bridge**: it converts between Wi-Fi frames and Ethernet frames, so your laptop appears on the same link-layer network as the wired devices behind the AP. Your device keeps its own MAC address.

**Roaming** means moving from one AP to another that has the same SSID, for example walking down a hallway. The *device* decides when to move, usually when the signal weakens. The new AP bridges onto the same wired network, so the move can happen without changing your network identity. If the device is slow to decide, it clings to a distant AP, which causes the "full bars on the wrong AP" problem below.

#### Signal quality and rate adaptation

**RSSI** (received signal strength indicator) is how strongly your radio hears the other side, reported in **dBm**. dBm is a logarithmic scale where every 10 dB step is a factor of 10 in power. So −50 dBm is $10^4$ (10,000) times stronger than −90 dBm.

**SNR** is signal minus noise, also in dB. With signal at −60 dBm:

| Noise floor | SNR | Meaning |
| --- | --- | --- |
| −95 dBm (quiet) | 35 dB | clean link |
| −75 dBm (heavy interference) | 15 dB | same signal, much harder to decode |

The signal did not change, but the link got worse. This is the ch02.it02 lesson applied to radio.

**Rate adaptation.** Faster rates pack more bits into each symbol, so the symbols sit closer together and noise confuses them more easily. Slower rates use widely spaced symbols that survive noise. The sender watches its recent ACK successes and moves up or down, and the algorithms are vendor-specific. The following values are illustrative, since real thresholds vary by hardware:

| SNR | Rate the sender settles on | Why |
| --- | --- | --- |
| ~35 dB | fastest (e.g. 300 Mbit/s) | symbols can be packed tightly |
| ~20 dB | middle (e.g. 150 Mbit/s) | some packing, some margin |
| ~8 dB | slowest (e.g. 6 Mbit/s) | only robust spacing survives |

#### Worked Example: why a middle rate beats the fastest

Assumptions: 1500-byte frames, and we ignore backoff, ACK time, and preamble to keep the arithmetic visible. A device sees poor SNR and can pick one of three rates, each with a measured success probability per attempt.

**Step 1: frame size in bits.** $1500 \times 8 = 12{,}000$ bits.

**Step 2: effective throughput.** Each attempt costs the same airtime whether it succeeds or not. Delivered rate is therefore the rate times the fraction of attempts that succeed.

| Rate | Success per attempt | Expected attempts $1/p$ | Effective rate |
| --- | --- | --- | --- |
| 300 Mbit/s | 10% | 10 | $300 \times 0.10 = 30$ Mbit/s |
| 150 Mbit/s | 70% | ≈1.43 | $150 \times 0.70 = 105$ Mbit/s |
| 30 Mbit/s | 99% | ≈1.01 | $30 \times 0.99 \approx 29.7$ Mbit/s |

**Step 3: conclusion.** The fastest rate wastes airtime on failures, the slowest wastes it on needless caution, and the middle rate wins. Rate adaptation is a search for this middle.

**Step 4: where jitter appears.** In the middle row, 30% of frames need at least one retry. Each retry adds a transmission time (here 80 µs) plus a longer backoff. The frame that needed three tries arrives measurably later than its neighbors, and ordered delivery makes the frames behind it wait too. That is jitter.

#### Faded Example 1

Using the same method, a device at 300 Mbit/s has 40% success per attempt, and at 150 Mbit/s it has 55%.

> [!question] Faded Step  
> Which rate is better, by effective rate? What does your answer imply about whether "faster rate" and "faster delivery" are the same thing?

> [!check]- Answer & Why  
> At 300 Mbit/s: $300 \times 0.40 = 120$ Mbit/s. At 150 Mbit/s: $150 \times 0.55 = 82.5$ Mbit/s. Here the *faster* rate wins, so the fastest rate is not automatically wasteful. The rule is to maximize rate × success, and which row wins depends on how success drops as rate rises. The worked example shows that a high rate can lose, and this example shows that it can also win.

#### Faded Example 2: shared airtime

A phone is stuck at 6 Mbit/s, and a laptop could run at 300 Mbit/s. They take turns sending one 12,000-bit frame each.

> [!question] Faded Step  
> Compute the airtime for one phone frame and one laptop frame. Then compute the laptop's delivered rate per round of turns.

> [!check]- Answer & Why  
> Phone: $12{,}000 / 6{,}000{,}000 = 2000$ µs. Laptop: $12{,}000 / 300{,}000{,}000 = 40$ µs. One round takes 2040 µs, and the laptop delivers 12,000 bits per round, so its delivered rate is $12{,}000 / 0.00204 \approx 5.9$ Mbit/s. The slow device occupies the shared channel for 98% of the round. Equal *turns* are not equal *time*. Some APs add airtime fairness to soften this, but it is a shared-medium effect Ethernet switches do not have.

#### Reading real output (audit level)

```plaintext
$ iw dev wlan0 link          # Linux; trimmed output
Connected to 3c:84:6a:12:ab:cd (on wlan0)
	SSID: HomeNet
	signal: -72 dBm
	rx bitrate: 58.5 MBit/s
	tx bitrate: 26.0 MBit/s
```

On Windows, `netsh wlan show interfaces` shows similar fields: SSID, BSSID, signal as a percentage, and receive and transmit rates.

> [!question] Audit  
> What can you conclude about association, signal, and direction of the weaker path? What can you *not* conclude?

> [!check]- Answer & Why  
> The device is **associated** with `HomeNet` through the AP whose radio MAC is `3c:84:6a:12:ab:cd`. Signal of −72 dBm is on the weak side. The transmit rate (26.0) is lower than the receive rate (58.5), so the laptop-to-AP direction is the weaker path. This fits a laptop radio that is quieter than the AP's. You cannot conclude that the device has an IP address or that the internet works, because those are later steps outside the link layer.

#### Misconception 1: full bars mean fast and reliable

> [!question] Predict  
> A phone shows full signal bars but a call keeps stuttering. A friend says "bars are full, so it must be the internet." Predict three Wi-Fi reasons this could be wrong.

> [!check]- Refute & Repair  
> **Refute:** Bars summarize *RSSI*, which is how loudly *you* hear the AP, in the vendor's own mapping. They ignore three things:
>
> 1. **Noise:** interference lowers SNR even when the signal is strong.
> 2. **The other direction:** the AP may be loud, but your phone's weak reply may not reach it, and your ACKs and uploads suffer.
> 3. **Crowding:** other stations share the airtime, and your own rate may have adapted down.
>
> **Repair:** use the pair *SNR + chosen rate* (and retry behavior) in place of bars. Strong signal is necessary but not sufficient.

#### Misconception 2: Wi-Fi is switched, full-duplex Ethernet

> [!question] Predict  
> Two laptops each upload a large file through the same AP while a third streams a video from it. On a wired switch with three ports, each would get a full-rate path. Predict what happens on Wi-Fi.

> [!check]- Refute & Repair  
> **Refute:** a switch port is a private full-duplex link, so the three flows do not compete at the link. Wi-Fi is a single half-duplex shared channel, and the three flows plus the AP's own transmissions take turns by backoff. Each flow's throughput drops, and variable waits create jitter.
>
> **Repair:** think of Wi-Fi as a *hub-like* shared medium (with avoidance, not detection), whose only link-layer evidence of loss is a missing ACK. Capacity is divided among everyone in range.

### Contrasting Cases

| Case | RSSI | SNR | Rate chosen | Retries | What the user feels |
| --- | --- | --- | --- | --- | --- |
| **A.** Laptop near AP, quiet area | −45 dBm | ~45 dB | highest | rare | fast, steady |
| **B.** Same laptop, far room | −80 dBm | ~15 dB | low | frequent | slow, bursts of jitter |
| **C.** Laptop near AP, heavy interference | −50 dBm | ~12 dB | low | frequent | full bars, yet slow and stuttery |
| **Non-example:** wired switch port | n/a | n/a | fixed by negotiation | none at link layer | steady; collisions do not occur on full duplex |

B and C look similar to the user, but the causes differ. B is attenuation (weak signal), and C is noise. Rate adaptation lowers the rate in both because SNR is low. The non-example shows what Wi-Fi lacks: a private, dedicated path per device.

**Association versus IP failures.** Both can produce "connected, but nothing works." Separate them by asking what stage of the ordered chain has completed:

| Observation | Layer that failed | Reasoning |
| --- | --- | --- |
| Wi-Fi list shows no `HomeNet` | **Radio / scanning** | out of range, AP off, or heavy noise |
| Joining keeps failing or retrying | **Association** | e.g. wrong password, so the AP rejects the device |
| Shows connected to `HomeNet` but has no IP address | **Network address step** | link layer is up, and the address was never assigned |
| Has an IP address and the router replies, but a website does not load | **Beyond the link** | not a Wi-Fi problem |
| Connected and fine, but slow and stuttery | **Radio quality** | retries and low rate, not a failure to connect |

Note the three symptom signatures: *nothing arrives* (first three rows), *wrong thing arrives* (joining a similarly named neighbor network by mistake), and *right thing arrives late* (the last row).

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Narrate, from memory, what happens from the moment a laptop wants to send one frame to the moment it considers it delivered. Include the roles of listening, backoff, ACK, and retry.

> [!check]- Answer & Why  
> The laptop senses the channel, and if busy it waits. When idle, it counts down a random backoff, pausing whenever the channel goes busy. It then sends the frame. The AP checks the FCS and, if good, replies with an ACK. If the laptop sees the ACK, the frame is delivered. If a timeout passes with no ACK, it retries with a larger random backoff, up to a limit. Avoidance is used because a transmitting radio cannot hear collisions, so the missing ACK is the failure signal.

> [!question] 2. Discrimination  
> A user sees "connected to HomeNet" but pages never load. Another user's laptop shows full bars and loads pages, but video calls stutter. For each, name the most likely layer of the problem and the first check you would run.

> [!check]- Answer & Why  
> First user: the link layer is up (associated), so suspect the **network-address step** or something beyond the link. Check whether the device has an IP address and whether the router replies. Second user: association and addressing work, so suspect **radio quality** (low SNR, retries, rate drop, or crowding). Check SNR and the chosen rates in `iw dev wlan0 link` or `netsh wlan show interfaces`, and compare near the AP versus far.

> [!question] 3. Novel transfer  
> Your AP's rate-adaptation is stuck at the lowest rate even though you are standing right next to it. A neighbor started a microwave oven. Explain which quantity changed, what the sender observes, and why this reduces everyone's throughput on the channel, not only yours.

> [!check]- Answer & Why  
> The **noise floor** rose, so SNR dropped even though RSSI stayed high. Frames fail the FCS more often, ACKs go missing, and the sender adapts to a lower, more robust rate. At the lowest rate every frame occupies the shared channel much longer (as in the 2000 µs versus 40 µs example), so all stations lose airtime. This is both a noise effect and a shared-medium effect.

> [!question] 4. Spiral link (CRC and FCS)  
> In ch03.it03 you saw that a CRC detects corruption but cannot repair it, and that mismatching frames are discarded silently. How does Wi-Fi use the same FCS mechanism to *produce* reliability, and what does it still cost?

> [!check]- Answer & Why  
> The receiver uses the FCS check as its pass/fail test. A pass triggers an ACK, and a fail triggers nothing, which the sender notices as a timeout. The retry loop *builds* reliability from detection plus resending, not from correcting bits. The cost is airtime and delay: every retry repeats the transmission and lengthens backoff, which shows up as jitter and lower throughput.

### Retention Anchors

- **Primitives:** SSID (name label), BSSID (AP radio's MAC), association (AP registers the client), RSSI (how strongly you hear), SNR (signal minus noise), rate (bits per symbol the sender chose), ACK (the only success evidence), retry (response to timeout).
- **Causal edges:**
  - Shared half-duplex channel → listen, back off, ACK, retry (avoidance in place of detection).
  - Lower SNR → more FCS failures → more retries and a lower chosen rate → less throughput and more jitter.
  - Effective rate ≈ rate × success probability, so the best rate is usually a middle one.
  - AP as bridge: association is a link-layer fact, and getting an IP address is a separate later step.
- **Refuted misconceptions:**
  - Bars show only how loudly you hear the AP. They say nothing about noise, the reverse direction, or crowding.
  - Wi-Fi is a shared, half-duplex medium, not a full-duplex switched link. It hides loss behind retries, which appears as jitter and lower throughput.
- **Next:** ch03.it09 turns these ideas into diagnosis: using interface evidence to decide *which* link-layer cause fits a symptom.
