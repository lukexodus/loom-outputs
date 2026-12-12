## Diagnosing the host stack

### Advance Organizer

**Goal:** When data "arrives but the application never sees it," or throughput sits far below the link rate, find the one place inside the host where the bytes disappeared, and name the counter and tool that prove it.

**Prerequisites, one line each:**

- *Offloads (ch09.it05):* the NIC and kernel may merge or split packets and skip checksums, so a capture inside the host can look different from the wire.
- *Transport diagnosis (ch08.it10):* "refused," "timed out," "reset," and "stalled" are different symptoms, and `ss` plus a capture can tell them apart.

**Use this procedure when:**

- A capture shows traffic reaching the machine, but the program behaves as if it never came.
- A transfer is slow, and the network looks healthy.

**New ideas in this unit:**

1. **Drop counters by stage.** Each place in the host that can discard a packet keeps its own tally.
2. **Host firewall hooks.** These are checkpoints inside the kernel where rules can discard a packet *before* any socket sees it.
3. **One tool per stage:** `tcpdump`, `ip -s`, `ethtool -S`, `nstat`, `ss`.

> [!question] Entry Prediction  
> A server's `tcpdump` shows the client's SYN arriving once per second. The client's `connect()` call keeps timing out, and the server's program is listening on that port. A teammate says, "The packet reached the server, so the application had its chance. The bug must be in the application." List every place inside the host where that SYN could still vanish.

> [!check]- Answer & Why  
> Several places remain. A capture tap sits *partway* up the receive path, not at the top. Packets can still be discarded afterwards by the IP layer's checks, by a firewall hook, by a full listen queue, or by a full socket buffer. The teammate's claim is the misconception this unit refutes: seeing a packet in a capture proves only that it reached the tap.

### Conceptual Why + Worked Example

**Why the procedure works.** A received frame passes through a fixed sequence of memory handoffs, and each handoff can fail in its own way. Because every stage keeps its own tally, the stage that discarded the data is the one whose counter moves. `tcpdump` sits in the middle of the path, so it splits the problem in half.

This re-narrates the skeleton from ch01.it06 with the host's memory paths expanded:

```mermaid
flowchart TB
  W["Frame arrives on the wire"] --> R["Stage 1: NIC receive ring, DMA into pre-posted buffers"]
  R --> Q["Stage 2: driver poll, per-CPU backlog queue"]
  Q --> T["tcpdump taps here (a copy is made)"]
  T --> F["Stage 3: IP checks, then firewall input hook"]
  F --> S["Stage 4: protocol and socket lookup, listen queue"]
  S --> B["Stage 5: socket receive buffer in kernel memory"]
  B --> A["Stage 6: recv copies bytes into the application's memory"]
  R -.-> C1["ethtool -S, ip -s link"]
  Q -.-> C2["softnet_stat file"]
  F -.-> C3["firewall rule counters"]
  S -.-> C4["nstat, ss -lnt"]
  B -.-> C5["ss -m, nstat, Recv-Q"]
```

| Stage | What discards data | Where the tally lives |
| --- | --- | --- |
| 1. NIC ring | Ring full; the host did not refill buffers fast enough | `ethtool -S` (names like `rx_missed_errors`; they vary by driver), `ip -s link` (`dropped`, `missed`) |
| 2. Backlog | Per-CPU waiting line full (used with software packet steering and virtual devices; many NIC drivers skip it) | Second column of `/proc/net/softnet_stat` |
| 3. Firewall hook | A rule says discard | The rule's own packet counter, not `nstat` |
| 4. Transport | Listen queue full, bad checksum, no matching socket | `nstat` (`TcpExtListenOverflows`, `TcpExtListenDrops`, `TcpInCsumErrors`), `ss -lnt` |
| 5. Socket buffer | Buffer full | UDP drops it (`ss -m` field `d`, `nstat` `UdpRcvbufErrors`). TCP shrinks its advertised window instead. |

A **firewall hook** is a checkpoint where the kernel pauses an incoming packet and lets rules inspect it. A rule can discard the packet there, and nothing downstream, including every transport and socket counter, ever hears about it.

#### Worked Example: the SYN that arrives but is never answered

**Symptom:** The client's `connect()` to port 8443 on the server *times out*. That is not "refused," since no reset came back. Something discards the SYN without replying.

**Step 1: place the tap.** `tcpdump -ni eth0 'tcp port 8443'` shows `SYN` once per second and no `SYN-ACK`. *Rationale:* the packet got past stages 1 and 2, so the ring is not the culprit. Everything from stage 3 upward is still suspect.

**Step 2: check the socket.** `ss -ltn` prints:

```
State  Recv-Q Send-Q Local Address:Port
LISTEN 0      4096   0.0.0.0:8443
```

*Rationale:* a listener exists, and its listen queue is empty (`Recv-Q 0`). The program is waiting for connections, so it is not the blocker.

**Step 3: check transport counters, twice.** Run `nstat -az TcpExtListenOverflows TcpExtListenDrops` now and again 10 seconds later. Both read 0 both times. *Rationale:* counters are cumulative, so you compare two samples. The listen queue never overflowed.

**Step 4: check the lower stages.** `ip -s link show dev eth0` shows `dropped 0 missed 0`, and `ethtool -S eth0` shows flat drop counters. Stages 1–2 are cleared a second time.

**Step 5: ask the firewall.** `nft list ruleset` prints:

```
chain input {
    type filter hook input priority filter; policy accept;
    tcp dport 8443 counter packets 37 bytes 2220 drop
}
```

*Rationale:* the `input` hook runs after the tap and before the socket. The rule's own counter reads 37, matching the 37 SYNs sent so far (37 × 60 bytes = 2,220). Every other counter stayed silent because the packet never got that far. The `policy accept` part means packets no rule matched pass through.

**Conclusion:** The firewall rule discarded the SYNs. Removing or correcting it fixes the timeout. The "network" and the application were both innocent.

### Faded Example

**Symptom:** A UDP sender transmits 50,000 datagrams per second of 1,000 bytes each. The receiving program logs only 31,000 per second. The link rate is not the limit: $50{,}000 \times 1{,}000 \times 8 = 400\ \text{Mbit/s}$.

**Evidence collected (Steps 1–2 done for you):**

- `tcpdump` on the receiver counts about 50,000 datagrams per second, so the tap saw everything.
- `ip -s link` and `ethtool -S` show 0 drops, and no firewall rule counter moves.
- `nstat -az UdpRcvbufErrors` rises by about 19,000 per second.
- `ss -uamn 'sport = :9000'` shows:

```
UNCONN 212352 0 0.0.0.0:9000
   skmem:(r212352,rb212992,t0,tb212992,f0,w0,o0,bl0,d571204)
```

> [!question]  
> Fill in the missing steps:  
> 3. Which stage dropped the data, and which two counters prove it?  
> 4. Why did `tcpdump` still count all 50,000 per second?  
> 5. Name two changes that could help, and one that would not.

> [!check]- Answer & Why  
> 3. **Stage 5, the socket receive buffer.** The `UdpRcvbufErrors` counter and the `d` (drops) field both climb, and `Recv-Q` of 212,352 sits almost at the buffer size `rb` of 212,992. The loss rate is $19{,}000 / 50{,}000 = 38\%$, which matches the missing datagrams.  
> 4. The tap is a *copy made earlier* in the path. It counts packets arriving, not packets read, so it cannot see this drop.  
> 5. Helpful: make the receiving program read faster (more readers, fewer wakeups per datagram), or enlarge the socket buffer. A bigger buffer only absorbs short bursts. If the reader is permanently slower than the sender, the buffer fills again. Not helpful: a faster cable or NIC, because stages 1–2 show zero drops.

### Boundary Conditions & Failure Modes

- **Counter names differ by driver.** `ethtool -S` output is vendor-specific, and multi-queue NICs report one counter per queue. Add the queues up, and search the output for words like `miss`, `drop`, `fifo`, `no_buffer`.
- **Cumulative counters are not rates.** A counter that reads 40,000 may have stopped moving last week. Always take two samples and subtract. (By default `nstat` prints changes since its previous run.)
- **Not every drop is counted where you look.** Firewall discards show only in rule counters, and a rule with no counter attached leaves no trace at all.
- **TCP hides socket-buffer pressure.** A full TCP buffer produces a shrinking window and eventually a zero window, so throughput collapses with *no* loss. UDP, with no window, drops instead.
- **`tcpdump` has its own drop line.** "Packets dropped by kernel" refers to the capture's private buffer. It says nothing about whether your application received the data.
- **Bypassed paths.** If a program talks to the NIC directly, skipping the kernel's stack, or the traffic passes through virtual devices, some of these counters do not exist.
- **Flat host counters mean the host is not guilty.** The data may never have arrived (see the transfer case below).

### Exit Check (Unassisted Problem & Transfer)

> [!question]  
> **Problem.** A TCP download on a 10 Gbit/s link is stuck near 2 Gbit/s. On the receiver:
>
> - `tcpdump` shows missing sequence numbers followed by retransmissions.
> - `ethtool -S` shows `rx_missed_errors` rising by about 3,000 per second.
> - `ss` shows `Recv-Q` near 0.
> - `nstat` shows `TcpExtListenOverflows` at 0, and no firewall counter moves.
> - The sender's `TcpRetransSegs` is rising.
>
> (a) Which stage lost the data? (b) Why is `Recv-Q` near zero? (c) Why would a larger socket buffer not help? (d) Why does a loss *inside the host* slow the sender?
>
> **Transfer.** A UDP sender reports 1,000,000 datagrams sent. The receiver's `tcpdump` shows none of them. `ip -s link` RX packets rises only by background chatter, and `ethtool -S` drop counters are flat. Is the loss in this host? Where do you look next?

> [!check]- Answer & Why  
> **Problem.**  
> (a) **Stage 1, the NIC receive ring.** `rx_missed_errors` means frames arrived but no free buffer was waiting. Data lost there never reaches the tap's copy, which is why the capture shows gaps.  
> (b) The socket buffer is nearly empty because the data never got that far, and the application is keeping up.  
> (c) The buffer is not the full stage, so enlarging it changes nothing. The levers are the ring size (`ethtool -G`, if the driver allows) and how fast the host drains the ring.  
> (d) The sender cannot tell where a loss happened. It reads the gaps as network congestion and cuts its congestion window multiplicatively, so throughput falls. A host-internal drop is therefore misread as a network problem.
>
> **Transfer.** **No.** Counters at stage 1 only count frames that *reached* the NIC, and a flat counter is negative evidence that nothing is being dropped here. The loss is upstream: the sender's own transmit side (check its `ip -s link` TX `dropped` and its egress queue), the switch, or the cable. Apply the link-layer diagnosis from ch03.it09, and capture on the sender or a mirror port to find the last point where the datagrams exist.

### Retention Anchors

**Decision triggers**

- Seen by `tcpdump` → stages 1–2 are cleared, and stages 3–5 remain. Not seen → check ring counters, and if those are flat, the host is not to blame.
- "Timed out" with a listener present → check firewall rule counters before the application.
- Throughput far below link rate → compare `Recv-Q` (slow reader), ring drops (slow draining), and retransmissions (loss somewhere).

**Invariants**

- Every stage has its own counter, and the stage that drops the data is the one whose counter moves, if that stage counts at all.
- Firewall discards appear only in rule counters.
- A full buffer slows TCP (smaller window) and drops UDP.
- Always compare two samples of a counter.

**Error traps**

- "`tcpdump` saw it, so the application could read it." The tap is a copy made before stages 3–6.
- "Packet loss always happens in the network." The ring, the firewall hook, and the socket buffer all drop packets inside the host.
- Reading `tcpdump`'s "dropped by kernel" line as application loss.
- Reading a cumulative counter's value as a rate.
