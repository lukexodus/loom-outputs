## The receive path: DMA, interrupts, and demultiplexing

### Advance Organizer

In the previous unit, you followed bytes *down* the stack. An application wrote data, headers were prepended in place in a packet buffer, and a transmit descriptor ring told the network card (NIC) to fetch the bytes from memory by DMA. This unit runs the film backward: a frame arrives on the wire and ends up as bytes returned by the application's `read` call.

Two problems make this harder than transmit:

1. **The NIC cannot wait.** A frame arrives when the sender sends it, not when the CPU is ready.
2. **Nobody told the receiver what the frame is for.** The kernel must work out, from header fields alone, which handler and which socket should get it.

Terms used throughout, defined once here:

- **DMA (Direct Memory Access):** a device writes into RAM itself over the memory bus, with no CPU copying each byte.
- **Interrupt:** a hardware signal that makes the CPU pause its current work, save its place, and run a designated kernel routine.
- **Polling:** the CPU checks "anything new?" on its own schedule instead of waiting to be signaled.
- **Demultiplexing:** choosing among several possible receivers by reading a selector field. You have already met this idea in EtherType, the IP protocol field, and ports.

This unit uses Linux-style vocabulary. Other operating systems differ in detail, but the shape is the same.

> [!question] Entry Prediction  
> A frame arrives at a NIC while the CPU is busy running a video player. The NIC has no program of its own to run. (a) How do the frame's bytes get into memory, and into *which* memory? (b) How does the kernel learn the frame is there? (c) A 1 Gbit/s link can deliver about 81,000 full-size frames per second. Should the CPU be interrupted 81,000 times per second? Commit to an answer before reading on.
>
> > [!check]- Answer & Why  
> > (a) The NIC DMA-writes the frame into a buffer that the kernel set aside *in advance*. The NIC cannot ask for memory mid-frame, because the bits keep arriving at line rate whether or not memory is ready. (b) Normally the NIC raises an interrupt. (c) Surprisingly, no. Under heavy load the kernel switches interrupts *off* and polls, because the cost of entering an interrupt, paid 81,000 times a second, would eat a large share of a CPU. The sections below make this concrete.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one frame, byte by byte

A host at 10.0.0.1 listens on UDP port 5000. Here is the frame that arrives. Offsets are in decimal and bytes in hex.

```
off  bytes
  0  02 00 00 00 00 01        destination MAC (ours)
  6  02 00 00 00 00 02        source MAC
 12  08 00                    EtherType: IPv4
 14  45 00 00 24              version 4, IHL 5 (20 bytes), total length 0x24 = 36
 18  00 00 00 00              identification, flags/fragment offset
 22  40 11 xx xx              TTL 64, protocol 0x11 = 17 (UDP), header checksum
 26  0a 00 00 02              source IP 10.0.0.2
 30  0a 00 00 01              destination IP 10.0.0.1
 34  c3 50 13 88              source port 50000, destination port 5000
 38  00 10 xx xx              UDP length 16, UDP checksum
 42  "hello!!\n"              8 payload bytes
 50  00 00 00 00 00 00 00 00 00 00   padding to reach 60 bytes (+4 FCS = 64)
```

**Worked trace.** Each step names the decision and why it is safe:

1. **NIC, on the wire.** It checks the frame check sequence (FCS). A mismatch would mean silent discard, with the interface error counter rising. It also checks that the destination MAC `02:00:00:00:00:01` is its own. *Why here:* rejecting bad or foreign frames early saves memory and CPU.
2. **NIC, ring.** It finds a pre-posted empty buffer, DMA-writes all 64 bytes, and marks that slot "done." No CPU cycle has been spent yet.
3. **Interrupt, then driver.** The CPU is told once. The driver collects "done" slots and hands each frame upward.
4. **EtherType.** Bytes 12–13 are `08 00`, so the IPv4 handler gets it. The handler advances its start pointer 14 bytes. This is the transmit-side idea of prepending headers in place, run in reverse: decapsulation moves a pointer and copies nothing.
5. **IP.** The IHL of 5 means 20 header bytes. Total length 36 means the IP packet ends at offset $14 + 36 = 50$, so the 10 padding bytes are ignored. Destination 10.0.0.1 is ours, and protocol 17 selects UDP.
6. **UDP and socket lookup.** The kernel searches its sockets for protocol UDP, local port 5000 (and local address 10.0.0.1). It finds one.
7. **Socket buffer.** The 8 payload bytes are appended to that socket's receive buffer, and any process blocked in `recv` is woken.
8. **Application.** `recv` copies the bytes across the user/kernel boundary into the process's private memory.

### Representational: the ring, and the whole path

The receive ring is an array of **descriptors**. Each descriptor holds the address of one empty buffer plus a status flag. Two positions move around it in a circle. The NIC advances at the **next-to-fill** slot, and the driver advances at **next-to-collect**. The driver also refills each slot it collects, which is why buffers are called *pre-posted*.

Take a ring of 4 slots, with 5 frames arriving back to back before the CPU runs:

| Frame | Free slots before | What the NIC does | Ring afterward |
| --- | --- | --- | --- |
| F1 | 4 | DMA into slot 0, mark done | 3 free |
| F2 | 3 | slot 1 | 2 free |
| F3 | 2 | slot 2 | 1 free |
| F4 | 1 | slot 3 | 0 free |
| F5 | 0 | **no buffer: frame dropped, NIC tally rises** | 0 free |
| (driver runs) | 0 | collects slots 0–3 and reposts fresh buffers | 4 free |

Real rings hold hundreds or thousands of slots. A 512-slot ring at 1 Gbit/s with full-size frames buys time of $512 \times 12.3\ \mu s \approx 6.3$ ms. (One full-size frame occupies $1538 \times 8 = 12{,}304$ bits on the wire, including preamble and gap, and 12,304 bits ÷ $10^9$ bit/s ≈ 12.3 µs.) If the CPU is stalled longer than that, frames die in the ring.

```mermaid
flowchart TD
  W["Wire: frame arrives"] --> N{"NIC: FCS ok and MAC ours?"}
  N -- no --> X0["discarded: interface error or filter tally"]
  N -- yes --> R{"free ring slot?"}
  R -- no --> X1["DROP 1: ring full"]
  R -- yes --> D["DMA into posted buffer, mark done"]
  D --> I["interrupt, then batched polling"]
  I --> L{"backlog queue has room? (paths that use one)"}
  L -- no --> X2["DROP 2: backlog full"]
  L -- yes --> E{"EtherType"}
  E -- "0x0806" --> A["ARP handler"]
  E -- "0x0800 / 0x86DD" --> P{"IP protocol"}
  P -- "1" --> IC["ICMP handler, no socket involved"]
  P -- "6 or 17" --> S{"socket lookup"}
  S -- none --> X3["DROP 3: no socket, RST or ICMP unreachable sent back"]
  S -- found --> B{"socket buffer space?"}
  B -- no --> X4["DROP 4: socket buffer full"]
  B -- yes --> Q["append bytes, wake process"] --> U["read/recv copies to user memory"]
```

#### Abstract invariant

> **Receive rule.** Every stage hands a frame to the next stage only if (a) the next stage's queue has room, and (b) the selector field in the current header names a handler that exists. If either fails, the frame is dropped or answered with an error, *at that stage*, and the stages above never learn it existed.

> [!question] Faded Example 1: a frame for nobody  
> A TCP SYN (protocol 6) arrives for 10.0.0.1, destination port 8080. No process is listening on 8080. Steps 1 and 2 are given. Complete steps 3–5.
>
> 1. NIC accepts (FCS good, MAC ours) and DMA-writes it to the ring.
> 2. EtherType `08 00` → IPv4; protocol 6 → TCP.
> 3. What does the socket lookup return?
> 4. What does the kernel send back, and to whom?
> 5. What does the sender's `connect` report, and does the server application see anything?
>
> > [!check]- Answer & Why  
> > 3. **Nothing matches** the key (TCP, 10.0.0.1, port 8080), so the frame reaches the last stage but has no receiver. 4. For TCP, the kernel replies with a **RST** (for UDP it would be ICMP "port unreachable"), so the sender learns quickly. 5. The sender's `connect` fails with *connection refused*, the earlier "refused" signature. The server application sees nothing, because it was never involved. This is a drop that *talks back*, unlike the silent drops in the ring.

> [!question] Faded Example 2: the stall  
> A ring has 256 slots. Full-size frames arrive at 1 Gbit/s (one per 12.3 µs). The CPU is stuck on other work for 4 ms. Step 1 is given. Complete the rest.
>
> 1. Frames arriving during the stall: $4000\ \mu s \div 12.3\ \mu s \approx 325$.
> 2. How many fit in the ring?
> 3. How many are dropped, and who is told?
>
> > [!check]- Answer & Why  
> > 2. At most 256 (one per free slot). 3. About $325 - 256 = 69$ frames are dropped. The NIC raises its own drop tally, but the sender is **not** told. Ethernet gives no signal, so TCP will discover the loss through missing acknowledgments, and UDP never will.

### First-Principles Mechanism & Misconceptions

#### Why pre-posted buffers and DMA

A frame's bits arrive at a fixed rate and cannot be paused. If the NIC had to interrupt the CPU, wait for it to allocate memory, and then store the bytes, the wire would keep sending in the meantime. So the kernel posts empty buffers *before* traffic arrives (typically about 2 KB each, enough for the largest standard frame), and the NIC fills them on its own. This also explains why the ring is a hard limit. Once the posted buffers are used up, the NIC has nowhere to put the next frame.

#### Why interrupts must give way to polling

An interrupt is a notification with a fixed cost. The CPU saves its place, runs a kernel routine, and restores its place. Assume an illustrative 5 µs of CPU for each entry and exit (the real figure varies with hardware).

- At 1 Gbit/s with full-size frames, 81,274 interrupts per second would cost $81{,}274 \times 5\ \mu s \approx 0.41$ s of CPU every second, about 41% of one core, *before any packet is processed*.
- At 10 Gbit/s with minimum-size frames, each frame occupies 672 bits (64 bytes plus 8 preamble plus 12 gap, times 8), so 14.88 million frames arrive per second. One interrupt each would need about 74 CPU-seconds per second. That is impossible.

The fix is **batching**. When the first interrupt fires, the driver switches the interrupt *off* and polls the ring in rounds, handling up to a fixed budget of frames (say 64) each round. When the ring is empty, it switches interrupts back *on*. (Linux calls this scheme NAPI.) The 5 µs entry cost is then shared across up to 64 frames, about 0.08 µs each. NICs can also batch in hardware by waiting for a few frames or a few microseconds before raising the interrupt at all. The trade-off is that at low traffic you want an immediate interrupt for low delay, and at high traffic you want polling for low overhead.

#### Misconception 1: "The CPU is interrupted once per packet, at any rate"

**Predict:** At 1 Gbit/s with full-size frames, a learner who believes this expects about 81,000 interrupts per second.  
**Refute:** That would take about 41% of a core in interrupt entry alone, and at higher rates it would be physically impossible. Systems under load would collapse, which is the reason drivers poll.  
**Repair:** An interrupt is a *doorbell that is silenced while there is work queued*. One ring is drained per ring, not one packet per ring.

#### Misconception 2: "A packet that reaches the NIC always reaches a socket"

**Predict:** The frame has a valid FCS and the right MAC. Does the application get it?  
**Refute:** Not necessarily. The path above has four separate places where a healthy frame can vanish: the **ring is full**, the **backlog is full**, **no socket matches**, or the **socket buffer is full**. The first two are silent to the sender. The third generates a reply. The fourth, for TCP, is usually prevented earlier by the advertised window (the receiver told the sender to stop), while for UDP it is another silent drop.  
**Repair:** Delivery is a chain of conditions, and each link has its own room-and-selector test. A packet "arriving" only means it passed the first link.

Which stage failed determines which tally moves. The ring and the backlog each have their own drop tally, the no-socket case triggers a reply, and a full socket buffer shows up as receive overflows on that socket. Later units map each of these to the specific commands that read it. For now, the skill is reasoning *which stage* from the symptom.

### Contrasting Cases

| Case | Where the frame ends | Does the sender learn? | Why |
| --- | --- | --- | --- |
| **A.** UDP datagram to bound port 5000, buffer has room | Appended to socket, `recv` returns it | Not needed | Every test passed |
| **B.** TCP SYN to port with no listener | Dropped at socket lookup | **Yes**, RST → "refused" | Kernel has no receiver, but can answer |
| **C.** Burst arrives while CPU stalled | Dropped at ring | **No** | The drop happens before any software sees the frame |
| **D.** ICMP echo (protocol 1) | Handled inside the kernel | Reply sent | ICMP has no ports, so no socket lookup occurs at all |
| **Non-example:** frame to a different destination MAC | Never enters the ring | No | The NIC's address filter rejects it. This is *not* a ring or socket drop |

What to notice: the same "packet lost" feeling at the application hides very different causes, and only B and D are *answered*. In C and in the non-example, the host never "decided" anything, which is why they leave only a counter behind.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> List, in order, the stages from wire to `read`, and for each say what it needs in order to pass the frame on.
>
> > [!check]- Answer & Why  
> > NIC filter (FCS good, MAC ours) → free ring slot → DMA, then interrupt/poll → backlog room (where used) → EtherType picks IPv4/IPv6/ARP → IP protocol picks ICMP/TCP/UDP → socket lookup finds a match → socket buffer has room → process wakes and `read` copies into user memory. Each hand-off needs *room* downstream and a *known selector*, which is the receive rule.

> [!question] 2. Discrimination  
> Which stage best explains each symptom? (a) The client instantly gets "connection refused." (b) A UDP sender sends 1,000 datagrams; the receiving app logged only 700; no errors anywhere on the sender. (c) The interface's drop tally rises in bursts while the application is mostly idle.
>
> > [!check]- Answer & Why  
> > (a) **No socket** (nothing listening), because a refusal is an answer, so a handler existed to send it. (b) Most likely **socket buffer full** because the app reads too slowly, though a ring or backlog drop would look similar from the sender's side. Distinguishing them is the job of the per-stage tallies in later units. (c) **Ring full**: the CPU is not draining the ring fast enough during bursts, even though the app is idle, so the bottleneck is polling and interrupt handling, not the application.

> [!question] 3. Novel transfer  
> A 1 Gbit/s link receives minimum-size frames at line rate: $1{,}488{,}095$ frames/s. Using the illustrative 5 µs per entry, compare (i) one interrupt per frame with (ii) polling rounds of 64 frames. What happens if the CPU can't keep up?
>
> > [!check]- Answer & Why  
> > (i) $1{,}488{,}095 \times 5\ \mu s \approx 7.4$ s of CPU per second, so more than seven cores just entering interrupts. That is infeasible. (ii) $1{,}488{,}095 \div 64 \approx 23{,}251$ rounds/s, and $23{,}251 \times 5\ \mu s \approx 0.12$ s, about 12% of one core in entry cost, so it is feasible, with per-frame work on top. If the CPU still falls behind, the ring fills, and the NIC drops frames silently.

> [!question] 4. Spiral link (Ethernet frame anatomy)  
> In the worked frame, (a) which bytes did the NIC use to decide whether to accept it, and which did the kernel use to pick the IP handler? (b) Why does a 50-byte payload appear as a 64-byte frame, and how does the IP layer avoid treating the padding as data?
>
> > [!check]- Answer & Why  
> > (a) The NIC uses the **destination MAC** (bytes 0–5) and FCS; the kernel uses **EtherType** (bytes 12–13) to select IPv4. (b) Ethernet requires at least 64 bytes including the 4-byte FCS, so 10 padding bytes were added. IP ignores them because its **total length** field says the packet ends at offset 50. The link layer knows only "a frame," and the network layer knows where its own data stops.

### Retention Anchors

- **Primitives:** receive ring = array of descriptors pointing at pre-posted buffers; DMA = NIC writes RAM without the CPU; interrupt = doorbell; polling = CPU drains in batches.
- **Causal edges:** the wire cannot pause → buffers must be posted in advance → ring-full means silent drop. Interrupt cost × packet rate → too much CPU → switch interrupts off and poll in batches.
- **Demultiplexing chain:** MAC filter → EtherType → IP protocol (1, 6, 17) → socket lookup (protocol, address, port) → socket buffer → `read` copy.
- **Four vanishing points:** ring full, backlog full, no socket, socket buffer full. Only "no socket" sends something back.
- **Refuted:** "one interrupt per packet at any rate" (arithmetic makes it infeasible); "reaching the NIC means reaching the socket" (four independent drop points).
- **Next:** offloads, and why a capture can show frames that don't match what the wire carried.
