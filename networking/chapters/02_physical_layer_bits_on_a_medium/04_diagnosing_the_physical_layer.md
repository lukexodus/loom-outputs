## Diagnosing the physical layer

### Advance Organizer

**Goal.** When a machine reports "no link," "the link keeps dropping," or "it's connected but slow," you will pick the next physical test, read the interface counters, and name the likely culprit: cable, transceiver, port, or negotiation. You will also be able to say what layer 1 contributes to the whole web-fetch journey.

**Prerequisites, one line each.**

- *Duplex, autonegotiation, and link state (ch02.it03):* two ends agree on speed and duplex, and a link is up, down, or flapping (bouncing between up and down).
- *Observing packets (ch01.it07):* what you can see depends on where you capture.
- *A layered diagnosis method (ch01.it08):* form a hypothesis, run a test that separates it from the alternatives, and treat "this didn't change anything" as evidence too.

**Three new tools.**

1. **Interface counters.** These are numbers the operating system increments each time something happens on a network interface. They are cumulative since boot or driver load, so you read them as *differences* between two snapshots.
2. **Isolation by swapping.** You replace one part at a time (cable, port, transceiver) and re-measure.
3. **Loopback tests and link indicators.** These check whether your own end works without involving anything else.

**When this applies.** Use it whenever the symptom is "nothing arrives" or "arrives late" and a cable or radio is in the path. It starts at the bottom of the bottom-up method you already know.

### The tools in your hands

Run these on a Linux host. Replace `eth0` with your interface name.

| Command | Shows | Why you care |
| --- | --- | --- |
| `ip -s link show eth0` | State plus RX/TX counters | Errors, drops, and carrier loss |
| `ethtool eth0` | Negotiated speed, duplex, `Link detected` | Whether the two ends agreed, and on what |
| `ethtool -S eth0` | Driver-specific detailed counters (names vary) | Names like `rx_crc_errors` pin down the kind of damage |
| `ethtool -m eth0` | Pluggable optical module info (if present) | Transceiver health, such as received light level |
| `cat /sys/class/net/eth0/carrier_changes` | How many times the signal appeared or vanished | Flapping evidence |

**Reading `ip -s link` output.** Trimmed to the relevant columns:

```
RX:  bytes   packets  errors  dropped  missed
     ...
TX:  bytes   packets  errors  dropped  carrier
     ...
```

Here is what each counter implies.

| Counter rising | What it implies | Layer-1 suspect? |
| --- | --- | --- |
| **errors**, especially **CRC** | Bits arrived *damaged* | Yes: cable, connector, transceiver, noise, negotiation mismatch |
| **dropped**, with errors flat | Intact data was discarded by the host: a full queue, or nothing wanted that type of packet | Usually no |
| **carrier** or `carrier_changes` | The signal itself disappeared | Yes: flapping |
| Everything flat, still slow | The wire is delivering cleanly | No, so go up a layer |

A **CRC error** means the receiver checked a verification value the sender attached and the check failed, so the bits changed on the way. How that check is computed is a Chapter 3 topic. For now, treat it as "the bits arrived damaged." A packet capture only shows what the card handed up as usable data, so a capture can look clean while CRC errors climb. The counters see what the capture cannot.

> [!question] Entry Prediction  
> A desktop is "slow." A teammate proposes replacing the cable, the wall port, and the transceiver *at once* to save time. Separately, `ip -s link` shows the RX `dropped` counter rising, and they conclude "the network is congested."  
> Predict what goes wrong with each idea.
>
> > [!check]- Answer & Why  
> > **Replacing everything at once:** If the problem disappears, you learn *that* one of three parts was bad but not *which*. That matters because the bad one may be a shared part you will reinstall elsewhere. If it doesn't disappear, you have changed three variables and cleared none of them. A single replacement can also be miswired or faulty, so a bulk swap can add a new fault. One change followed by one measurement gives clean evidence either way.
> >
> > **"Dropped means congestion":** `dropped` counts intact arrivals the host discarded, which includes a full receive queue, but also packets for a type of traffic nothing on the host wanted. It is not the damaged-bits signal. Congestion is a load problem (the queuing delay you already know), and cable faults show up in *errors*, not drops. Always ask which counter moved, and whether it moved *now*.

### Conceptual Why + Worked Example

**Why the procedure works.** A physical fault has a small set of suspects in series: *near-end card and port → cable → far-end port → far-end card*, plus a transceiver at either end if the link uses pluggable optics. Each swap removes one suspect. Counters then give you an objective before/after number, so you don't depend on "it feels faster." Because counters are cumulative, you measure *change over a fixed interval*.

```mermaid
flowchart TD
    S["Symptom reported"] --> L{"ethtool: Link detected?"}
    L -- "no" --> N["No link: check LEDs, reseat cable, loopback plug test, then swap cable, port, transceiver one at a time"]
    L -- "yes" --> F{"carrier_changes rising?"}
    F -- "yes" --> FL["Flapping: wiggle test, dmesg timestamps, swap one part at a time"]
    F -- "no" --> P{"Speed and duplex as expected?"}
    P -- "no" --> NG["Negotiation or cable pair problem: check both ends, swap cable"]
    P -- "yes" --> C{"Counter deltas over 10 s"}
    C -- "errors rising" --> E["Damaged bits: swap one part at a time, re-measure each time"]
    C -- "drops only" --> D["Load or host queue: look above layer 1"]
    C -- "all flat" --> U["Layer 1 clean: go up a layer"]
```

#### Worked example: "slow, with rising CRC errors"

**Situation.** A 1 Gbit/s link should move a file at several hundred Mbit/s. It moves at about 40 Mbit/s.

**Step 1: Check negotiation.** `ethtool eth0` reports `Speed: 1000Mb/s`, `Duplex: Full`, `Link detected: yes`.  
*Why:* a healthy negotiation rules out the most common cause of "slow" in one command. A gigabit link that had fallen back to 100 Mbit/s would suggest a damaged wire pair, because gigabit twisted-pair uses all four pairs.

**Step 2: Take two counter snapshots, 10 seconds apart.**

|  | RX errors | RX packets |
| --- | --- | --- |
| t = 0 s | 3,100 | 1,204,000 |
| t = 10 s | 9,100 | 1,244,000 |
| **Delta** | **6,000** | **40,000** |

*Why deltas:* the old total includes weeks of history. Only the change tells you whether the fault is active *now*.

**Step 3: Turn counts into a rate.** The loss ratio is $\frac{6{,}000}{40{,}000 + 6{,}000} \approx 13\%$. Counting conventions vary by driver, so treat this as approximate. A 13% damage rate is enormous. Every damaged arrival must be resent by the sending side, which costs extra time, and that explains throughput far below the negotiated 1 Gbit/s.

**Step 4: Read the other counters.** TX `carrier` is 0 and `carrier_changes` is stable, so the signal never vanished. The problem is damaged bits on a link that stays up, not flapping.

**Step 5: List suspects and pick the cheapest discriminating test.** The suspects are cable, far-end port, near-end card, and transceiver (none here, since it is copper). A cable swap is cheapest and most often guilty, so swap the cable *only*.

**Step 6: Swap and re-measure.** With the new cable, another 10-second delta shows RX errors +0 and a file copy at 900+ Mbit/s.

**Step 7: Confirm by reversal.** Put the *old* cable back. Errors return at the same rate. That is a discriminating test: the fault follows the cable.

**Step 8: Re-narrate the skeleton with layer 1's contribution.** Resolve → connect → secure → request → respond → close. Every phase moved as signals on a medium. With 13% of arrivals damaged, no phase *failed*, but every phase ran late. This is the "right thing arrives late" signature. Layer 1 contributes the *delivery quality* underneath every other step.

### Link indicators and loopback tests

**Link LEDs.** An LED beside the port usually means: off = no link (or no power), steady = link up, blinking = traffic. Colors often encode speed, but the meaning is vendor-specific, so check the manual. Treat LEDs as a fast hint and `ethtool` as the authoritative reading.

**Loopback** means sending your own transmit signal back into your own receiver, so you test one part without involving anything else. There are two kinds.

- **Software loopback** (`ping 127.0.0.1`, interface `lo`) exercises only the operating system's own code. It never touches the cable or the card's wire interface, so it *cannot* tell you anything about layer 1.
- **Hardware loopback** uses a small plug that wires the port's transmit contacts to its receive contacts, or a short fiber patch from transmit to receive. If the link comes up with the plug, your card and port are working, and the fault is in the cable or the far end. If it does not, the near end is suspect. Use the plug made for your optics, since a fiber receiver can be overloaded by too much light.

> [!question] Check Your Understanding  
> The link light on a card is off. `ping 127.0.0.1` works. Does that result clear the cable?
>
> > [!check]- Answer & Why  
> > No. `127.0.0.1` never leaves the operating system, so it succeeds even with the card unplugged. To test the near end use a hardware loopback plug. To test the cable, swap it for a known-good one.

### Faded Example

**Situation.** A workstation's connection drops for a few seconds roughly every minute, then returns. `dmesg` shows alternating `Link is Down` / `Link is Up` lines. `carrier_changes` reads 412 after two days of uptime. `ethtool` shows 1000 Mb/s full duplex whenever the link is up.

**Step 1 (given).** Symptom signature: the signal itself appears and vanishes, so this is a flapping link. Negotiation is fine when up.

**Step 2 (you fill in).** Which counter confirms the signal is vanishing, and which counter would you *not* expect to be the main evidence?

**Step 3 (you fill in).** Name two quick, no-tools tests to try before swapping anything, and say what each would tell you.

**Step 4 (given).** You swap the cable for a known-good one. Flapping continues, with `carrier_changes` still rising about once a minute.

**Step 5 (you fill in).** What did the cable swap tell you? What would you swap next?

**Step 6 (given).** You plug the *new* cable into a different port on the far-end device. The link is stable for an hour, with `carrier_changes` flat.

**Step 7 (you fill in).** What is your conclusion, and what single test would confirm it?

> [!question] Fill in Steps 2, 3, 5, and 7  
> Write your answers before opening the key.
>
> > [!check]- Answer & Why  
> > **Step 2:** `carrier_changes` (and TX `carrier`) confirm the signal vanishing. Error counters are not the main evidence, because a link that is *down* is not delivering damaged data. It is delivering nothing.
> >
> > **Step 3:** (a) A *wiggle test*: gently flex the cable and connector while watching the LED or `dmesg`. If the link drops on movement, a connector or cable break is likely. (b) *Reseat* both ends. Dirty or loose contacts cause exactly this. Both cost nothing and each points to a specific suspect.
> >
> > **Step 5:** It *cleared* the cable by negative evidence: the fault did not follow the cable. Next swap the far-end port, because the near end and the far end are the remaining suspects, and a port change is cheaper than replacing a card.
> >
> > **Step 7:** The original far-end port (or its socket) is faulty. Confirm by plugging the cable back into the original port: if flapping returns, the port is at fault. Because you changed one variable at a time, the result isolates a single part.

### Boundary Conditions & Failure Modes

- **All counters flat, still slow.** Layer 1 is delivering cleanly. Go up a layer: queuing delay at a busy hop, slow name resolution, or an overloaded server.
- **Drops without errors.** This usually means a full queue or unwanted traffic, which is a load or host issue. Judge by *which* counter moved.
- **Counters reset or not supported.** Reloading a driver resets some counters. Virtual interfaces (VMs, containers) have no real wire, so a missing CRC count there proves nothing. Counter names also differ between drivers.
- **Intermittent faults that vanish while you test.** A bad connector that works while you handle it, or a fault that depends on temperature or nearby electrical noise, may need long observation. Keep a log of `carrier_changes` over hours.
- **Two faults at once.** After one swap clears *some* errors but not all, keep going with the next suspect. Still change one thing at a time.
- **Radio links.** Wi-Fi resends in ways that these wire counters don't capture. The one-change-at-a-time discipline still applies, but the counters differ.
- **Safety.** Don't run an offline self-test (`ethtool -t eth0 offline`) on the interface carrying your own remote session, since it interrupts the link. Never look into a fiber end or transceiver port. The light is invisible and can damage eyes.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> A server's uplink is a pluggable optical transceiver on fiber. Users report intermittent slowness. You collect two snapshots 10 seconds apart:
>
> - RX errors: 80 → 4,480; RX packets: 500,000 → 560,000
> - RX dropped: 12 → 12; TX carrier: 0 → 0
> - `ethtool`: `Speed: 10000Mb/s`, `Duplex: Full`, `Link detected: yes`
>
> (a) What do these numbers say? (b) Which suspects remain, and in what order would you test them? (c) What is the one mistake to avoid?
>
> > [!check]- Answer & Why  
> > **(a)** The link is up and stable (no carrier loss, healthy negotiation), drops are flat, but errors rose by 4,400 against 60,000 packets, about $\frac{4{,}400}{64{,}400} \approx 6.8\%$. Bits are arriving damaged, so this is a layer-1 quality problem, and not congestion (drops flat).
> >
> > **(b)** Suspects: the fiber patch cable (dirty or damaged end faces, tight bends), the transceiver (aging or failing), and the far-end port or transceiver. Start by reading the optical levels with `ethtool -m eth0`, since low received light points to dirt, a bad cable, or a weak transmitter. Then clean and reseat, then swap one part at a time: patch cable first, then your transceiver, then the far-end transceiver, re-measuring a 10-second delta after each.
> >
> > **(c)** Don't swap cable, transceiver, and port together. You would lose the ability to say which one was at fault.

> [!question] Transfer  
> A different host shows RX `dropped` climbing by 2,000 per second at peak hours, while errors and carrier stay at zero, and the negotiated speed is correct. A colleague says "replace the cable." Is that a good next step? What would you check instead?
>
> > [!check]- Answer & Why  
> > It isn't. A cable fault would raise *errors* (damaged bits), and the link is healthy by every layer-1 measure. Drops that climb at peak hours with clean wires point to the host or device being unable to take arrivals as fast as they come in. That is a load problem, not a cable problem. Check CPU load, receive-queue settings, and whether bursts of traffic exceed what the host can handle. Replacing the cable would waste time and might even mask the real cause by coincidence.

### Retention Anchors

**Decision triggers.**

| If you see… | Then do… |
| --- | --- |
| No link, LED off | Reseat, then hardware loopback plug, then swap cable, port, transceiver (one at a time) |
| `carrier_changes` rising | Wiggle test, `dmesg` timestamps, swap one part at a time |
| RX **errors** rising | Check negotiation, then swap suspects cheapest-first, re-measuring each time |
| **Drops** rising, errors flat | Look at load and host queues, not the wire |
| All counters flat but slow | Layer 1 is clean, so move up a layer |

**Invariants.**

- Counters are cumulative, so always compare two snapshots.
- Change one variable, then measure.
- A test that does *not* change the symptom still earned its keep, because it removed a suspect.

**Common error traps.**

- Reading "dropped" as proof of congestion.
- Replacing several parts at once.
- Using `ping 127.0.0.1` as a cable test.
- Trusting a clean packet capture when the counters are rising.

**Where this leads.** Chapter 3 explains how the data is packaged into units and how the receiver checks whether it arrived intact. That is the machinery behind the CRC counter you just used.
