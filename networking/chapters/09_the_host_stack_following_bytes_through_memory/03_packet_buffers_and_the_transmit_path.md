## Packet buffers and the transmit path

### Advance Organizer

**Where this fits.** Chapter 9 follows bytes through a machine's memory. The previous unit showed that the kernel keeps a *socket buffer*, a region of kernel memory where data waits before it is sent. Earlier chapters gave you two lookups. The first is the **route lookup**, which uses longest-prefix match to decide whether a destination is on-link or reached through a gateway. The second is the **neighbor lookup** (ARP), which finds the MAC address of the chosen next hop. This unit chains them together and follows one `send()` call from the application's memory to the first bit on the wire.

**The problem it solves.** A 1 Gbit/s link moves 125 million bytes every second. If every layer re-copied every byte, a CPU would spend its life copying. The design that avoids this has four parts, and each gets a plain definition when it first appears:

- a **packet buffer** (a block of memory that headers are written into without moving the payload),
- a **queueing discipline** (the rule for the waiting line in front of an interface),
- a **transmit descriptor ring** (a circular to-do list in memory for the network hardware),
- **DMA**, short for *direct memory access* (the hardware reading RAM by itself).

**Defaults used in this unit:** Ethernet with a 1500-byte MTU, TCP with no options (so the MSS is 1460), and an ARP cache that already holds the next hop. The buffer sizes and the "64 bytes of headroom" below are illustrative; real systems choose their own numbers.

> [!question] Entry Prediction  
> An application calls `send()` with 3,000 bytes on an established TCP connection over 1 Gbit/s Ethernet. Commit to three guesses: (a) how many frames end up on the wire, (b) how many times the CPU copies the 3,000 payload bytes between the application's buffer and the wire, and (c) which component reads the bytes out of RAM for transmission, the CPU or the network hardware?
>
> > [!check]- Answer & Why  
> > (a) Three frames, with payloads of 1,460 + 1,460 + 80 bytes, because the MSS caps each segment. (b) Typically **one** CPU copy, from the application's private memory into kernel memory. Crossing the user/kernel boundary requires it, and no later layer copies the payload again. (c) The **network hardware**: the NIC reads the frame bytes straight from RAM with DMA. The CPU only writes small headers and a small to-do record.

### Intuition to Formalism (Concreteness Fading)

#### Concrete scenario: the letter with wide margins

A clerk prints a letter in the middle of a sheet and leaves a wide blank margin above it. The transport desk stamps its address block into the margin, then the network desk stamps its block above that, then the link desk stamps its block above that. Nobody retypes the letter. Each desk writes into reserved empty space, so the letter's text stays exactly where it was printed.

A **packet buffer** is that sheet. It is a block of kernel memory with three pieces:

1. an empty region at the front, called **headroom**,
2. the payload, placed after the headroom,
3. a **start marker**, an offset saying where the packet currently begins.

**Prepending a header in place** means moving the start marker backward by the header's size and writing the header's fields into those bytes. The payload does not move.

#### Representational: the path as a diagram

```mermaid
flowchart TD
  A["App buffer (user memory)"] -->|"send(): the one CPU copy across the boundary"| B["Socket buffer (kernel memory)"]
  B -->|"segmentation: cut into pieces of at most MSS bytes"| C["Packet buffer: payload placed after headroom"]
  C -->|"TCP header prepended in place"| D["IP header prepended in place"]
  D -->|"route lookup: next hop and outgoing interface"| E["Neighbor lookup: next hop MAC from ARP cache"]
  E -->|"Ethernet header prepended in place"| F["Queueing discipline: waiting line for the interface"]
  F -->|"driver fills in one descriptor"| G["Transmit descriptor ring (in RAM)"]
  G -->|"NIC reads descriptor, then DMA-reads the frame bytes"| H["NIC serializes bits onto the wire"]
```

In practice the stack may do the route lookup before it writes the IP header, because the lookup also fixes the source address and the interface MTU. The diagram shows the logical dependencies, not the exact order of instructions.

### Worked Example: 3,000 bytes, start to finish

Every step below is shown with its causal reason.

**Step 1: the `send()` copy.** `send()` is a system call, so the CPU switches to kernel mode. The application's memory is private to its process and the program may overwrite it the moment `send()` returns, so the kernel copies the 3,000 bytes into the socket buffer. This is the only per-byte CPU copy in the whole path.

**Step 2: segmentation.** Segmentation means cutting a byte stream into pieces that each fit one frame. The MSS is $1460 = 1500 - 20 - 20$ (MTU minus IP header minus TCP header). Then $3000 = 1460 + 1460 + 80$. Suppose the first data byte has sequence number 5000. The segments start at 5000, $5000+1460 = 6460$, and $6460+1460 = 7920$. The next byte expected is $7920+80 = 8000$. The stack may not send all three at once if window rules say wait, but here assume it does.

**Step 3: packet buffers and headroom.** Each segment gets a packet buffer with the payload at offset 64. We reserved 64 bytes in front, enough for $14 + 20 + 20 = 54$ bytes of headers.

| Step | Start marker moves to | Bytes written | Region now holding it |
| --- | --- | --- | --- |
| Payload placed (segment 1) | 64 | 1460 | 64–1523 |
| TCP header | 44 | 20 | 44–63 |
| IP header | 24 | 20 | 24–43 |
| Ethernet header | 10 | 14 | 10–23 |

The payload sits at 64–1523 in every row. Only the start marker moves. The finished frame spans offsets 10–1523, which is $1523 - 10 + 1 = 1514$ bytes.

### Worked Example, continued: the rest of the path

**Step 4: TCP and IP headers.** The TCP layer writes ports, sequence number 5000, the acknowledgment number, flags, window, and checksum into 44–63. The IP layer writes version 4, IHL 5, total length $20+20+1460 = 1500$, protocol 6 (TCP), a TTL, and the source and destination addresses into 24–43.

**Step 5: route and neighbor lookup.** The destination IP address is run through longest-prefix match to get a **next hop** and an outgoing interface. If the destination is on-link, the next hop is the destination itself. Otherwise it is the gateway. The next hop's IP is then looked up in the neighbor cache to get its MAC. If there is no entry, the packet buffer is held while an ARP request goes out, and it resumes when the reply arrives.

**Step 6: Ethernet header.** The link layer writes destination MAC (the next hop's), source MAC (this interface's), and EtherType 0x0800 (IPv4) into 10–23.

**Step 7: queueing discipline.** The CPU can finish a frame in far less time than the wire needs to carry one, so frames must wait somewhere. A **queueing discipline** is the policy for that waiting line: which frame leaves next, and which gets dropped when the line is full. The simplest policy is first-in, first-out. The CPU runs far faster than the wire, so this queue is where the next section's rate mismatch shows up.

**Step 8: ring, DMA, wire.** The driver (the kernel's code for this NIC) takes the frame at the head of the queue and writes a descriptor. It then tells the NIC to look. The NIC reads the descriptor, uses DMA to pull the 1,514 bytes out of RAM, and **serializes** them, sending bits one after another at the line rate. As it sends, it adds the preamble and the 4-byte frame check sequence. That gives 1,518 bytes, or 12,144 bits, and $t = \text{size}/\text{rate} = 12{,}144 / 10^9 \text{ bit/s} = 12.144\ \mu\text{s}$.

### The ring and DMA, made concrete

A **transmit descriptor ring** is an array of $N$ small fixed-size records (commonly around 16 bytes each) in RAM, used circularly. Each **descriptor** holds the address and length of a frame's bytes plus status flags. It does not hold the frame itself, so it is a pointer, not a copy.

Two indexes track the ring. The driver adds at the **tail** and the NIC consumes at the **head**. Because the ring is circular, an index wraps using the remainder: $\text{next} = (i + 1) \bmod N$.

**Worked example.** Take a tiny ring with $N = 8$ and tail at slot 6. The driver posts our three frames into slots 6, 7, and 0. The new tail is $(6 + 3) \bmod 8 = 1$. The driver then writes a small value into a NIC register (a device address the NIC watches), which signals that work is waiting. The NIC fetches descriptors starting at its head, and each descriptor tells it where in RAM to read.

When the NIC finishes a frame it sets a "done" flag in that descriptor, and the driver can later reuse the slot and free the buffer. How the driver gets nudged to check those flags is a topic for the next unit.

**Ring full.** If advancing the tail would land on the head, the ring is full. The driver stops posting, and frames wait in the queueing discipline above it. If that queue fills too, new frames are dropped there. This is why the queue and the ring are separate things: the ring is the hardware's short to-do list, and the queue is the software policy layer in front of it.

> [!question] Faded Example 1 (steps 2–3 given, you finish)  
> An app sends 4,000 bytes; the first data byte has sequence number 9000; MSS is 1460. (a) How many segments, and what are their sequence numbers? (b) What is the length of the last frame (all headers, no FCS)? (c) At which offset does that last frame start in its packet buffer, given payload at offset 64?
>
> > [!check]- Answer & Why  
> > (a) $4000 = 1460 + 1460 + 1080$, so three segments with sequence numbers 9000, 10460, and 11920. The next expected byte is $11920 + 1080 = 13000 = 9000 + 4000$, which confirms the count. (b) $14 + 20 + 20 + 1080 = 1134$ bytes. (c) Offset 10. The three headers always total 54 bytes in front of offset 64, regardless of the payload size, so $64 - 54 = 10$.

> [!question] Faded Example 2 (only the goal given)  
> The same host (address 192.168.1.10/24, gateway 192.168.1.1) sends a segment to 203.0.113.9. Which IP address is the destination in the IP header, and whose MAC address goes in the Ethernet destination field? What does the neighbor lookup ask ARP about?
>
> > [!check]- Answer & Why  
> > The IP destination is 203.0.113.9. The prefix check (AND with the mask) shows the destination is not on-link, so the route says "via 192.168.1.1" and the Ethernet destination is the **gateway's** MAC. The neighbor lookup asks about 192.168.1.1, the next hop, not about 203.0.113.9. IP addresses name the final destination, while the MAC names only the next link-level step.

#### The abstract invariant

For every outgoing segment: **payload placed once, headers written into reserved front space, one descriptor posted, hardware does the byte moving.** The CPU's per-packet work is writing about 54 header bytes and one descriptor, which does not grow with the payload size.

### First-Principles Mechanism & Misconceptions

**Why headroom exists.** Header sizes are known ahead of time (14, 20, 20), so the stack can reserve space before the payload arrives. Writing headers in front without moving the payload only works if that space exists. The alternative is allocating a new buffer and copying everything every time a header is added.

**Why a ring and DMA.** A descriptor is tiny and fixed in size, so a hardware engine can fetch it in a predictable way. DMA lets the NIC fetch frame bytes from RAM itself, so the CPU is free for other work while the wire is busy for 12 µs per frame.

**Why a queue.** Frames can be produced in bursts far faster than the wire drains them. Something has to hold the excess, and a queueing discipline decides what that something does when it fills.

> [!question] Misconception 1: Predict, Refute, Repair  
> *Predict:* "The CPU pushes each byte onto the wire itself." If that were true, what would sustaining 1 Gbit/s require of the CPU? Then explain what the descriptor ring tells you about who really moves the bytes.
>
> > [!check]- Answer & Why  
> > *Refute:* 1 Gbit/s is $10^9 / 8 = 125$ million bytes per second. The CPU would need at least 125 million store operations each second, locked to the wire's pace, and could do nothing else. *Evidence against:* a descriptor holds an **address and a length**, not data. That is only useful if something other than the CPU will go and read RAM at that address. *Repair:* the CPU writes headers and one descriptor per frame. The NIC reads the frame bytes by DMA and serializes them.

> [!question] Misconception 2: Predict, Refute, Repair  
> *Predict:* "Each layer (TCP, IP, Ethernet) copies the packet into a new buffer to add its header." For a 1,460-byte payload, how many bytes would be copied under that model, and what does the offset table say about it?
>
> > [!check]- Answer & Why  
> > *Refute:* Under that model the stack copies roughly $1460 + 1480 + 1500 = 4440$ bytes per segment just to add 54 header bytes. The offset table shows the payload at 64–1523 in every row, so it never moved. *Repair:* each layer moves the start marker back and writes into headroom. **Boundary conditions:** if headroom runs out (for example, a tunnel or a 4-byte VLAN tag adds more than reserved), the stack must allocate a larger buffer and copy, which is why headroom is sized generously. Also, TCP must keep payload until it is acknowledged (in case of retransmission), so real stacks hand the lower layers a second handle onto the same payload bytes rather than the original. Details vary by operating system.

### Contrasting Cases

|  | **Case A: TCP to an on-link host** | **Case B: TCP to an off-subnet host** | **Non-example: TCP to 127.0.0.1 (loopback)** |
| --- | --- | --- | --- |
| IP destination | 192.168.1.20 | 203.0.113.9 | 127.0.0.1 |
| Route lookup result | On-link; next hop = destination | Via gateway 192.168.1.1 | The loopback interface |
| Neighbor lookup asks about | 192.168.1.20 | 192.168.1.1 | Nothing: no MAC is needed to reach the host's own stack |
| Ethernet destination MAC | Destination's | Gateway's | Not applicable to a physical link |
| Segmentation, headroom, in-place headers | Same | Same | Same up to the IP layer |
| Descriptor, DMA, serialization | Yes | Yes | **None**: the packet is handed back inside the kernel and never reaches a NIC |

Cases A and B differ in exactly one place, which next hop the lookups name. Everything before and after (segmentation, in-place headers, queue, ring, DMA) is identical. The loopback case shows the ring and DMA are not part of "sending" in general. They belong only to packets that actually leave through a physical interface.

### Exit Check (Unassisted Production)

> [!question] Mechanism recall  
> From memory, list the steps from `send()` to the first bit on the wire. For each step, name what is created or written and where. Say which single step involves a CPU copy of payload bytes.
>
> > [!check]- Answer & Why  
> > (1) `send()` copies the payload from user memory into the kernel socket buffer. This is the one CPU copy. (2) Segmentation cuts it into MSS-sized pieces, each placed in a packet buffer after headroom. (3) The TCP header is written in place in front of the payload. (4) The IP header is written in place. (5) Route lookup picks the next hop and interface, and neighbor lookup finds the next hop's MAC. (6) The Ethernet header is written in place. (7) The frame waits in the queueing discipline. (8) The driver writes a descriptor (address and length) into the ring and signals the NIC. (9) The NIC DMA-reads the bytes and serializes them. Only step 1 copies payload by CPU, because only the user/kernel boundary requires it.

> [!question] Discrimination  
> The host's ring has all slots occupied by frames the NIC has not yet sent, and the stack now has three more frames ready. (a) Where do those three frames wait, and which component decides their order? (b) A colleague says "the CPU is slow because it is moving the bytes to the NIC." Which kind of evidence in the memory layout contradicts that claim?
>
> > [!check]- Answer & Why  
> > (a) They wait in the queueing discipline (software, in front of the ring). Its policy (first-in, first-out by default) decides order, and it decides what to drop if it fills too. The ring does not decide order; it is just the hardware's short to-do list. (b) The descriptor holds only an address and a length, and the frame bytes stay in the packet buffer in RAM. Hardware that reads by address is DMA, so the CPU is not moving bytes.

> [!question] Novel transfer  
> A host sends 4,500 bytes of TCP data (first byte sequence number 20000, MSS 1460, 14+20+20 header bytes, 1,518-byte maximum wire size including FCS). (a) How many segments, with what sequence numbers? (b) How big is the last frame (without FCS)? (c) On a 100 Mbit/s link, how long does it take to serialize all four frames, ignoring preamble and the gaps between frames? (d) The ring has $N = 8$ slots with the tail at slot 5. After posting these four frames, where is the tail?
>
> > [!check]- Answer & Why  
> > (a) $4500 = 1460 \times 3 + 120$, so four segments at sequence numbers 20000, 21460, 22920, 24380; the next expected byte is $24380 + 120 = 24500 = 20000 + 4500$. (b) $14 + 20 + 20 + 120 = 174$ bytes. (c) Three full frames of 1,518 bytes plus one of $174 + 4 = 178$ bytes gives $4554 + 178 = 4732$ bytes $= 37{,}856$ bits, and $37{,}856 / 10^8 = 378.56\ \mu\text{s}$. (d) $(5 + 4) \bmod 8 = 1$, because slots 5, 6, 7, and 0 are used and the tail points at slot 1.

> [!question] Spiral link: encapsulation and memory as addressed bytes  
> In the offset table, which header sits at the lowest address, and why does the NIC send that header first? Connect your answer to what you learned about encapsulation (ch01.it04) and about headers as fields at fixed offsets in a byte buffer (ch00.it04).
>
> > [!check]- Answer & Why  
> > The Ethernet header is at the lowest address (offset 10), and the NIC reads the frame from its lowest address upward, so the Ethernet header goes out first. Encapsulation says the outermost layer wraps everything inside it, and in memory "outermost" means written last, at the lowest address. Each header is a named set of fields at fixed offsets and widths, so prepending is just writing those fields at known positions in front of the existing bytes.

### Retention Anchors

**Lean primitives**

- Packet buffer = headroom + payload + a start marker.
- Prepending in place = move the start marker back, write the header, leave the payload where it is.
- Segmentation: payload size per segment $\le$ MSS $= \text{MTU} - 20 - 20$ (default case).
- Queueing discipline = the policy for the waiting line before the NIC (order and drop).
- Descriptor = address + length + flags; the ring is a circular array with head and tail; $\text{next} = (i+1) \bmod N$.
- DMA = hardware reads RAM by itself; serialization time $= \text{size} / \text{rate}$.

**Causal edges**

- Header sizes are known $\Rightarrow$ headroom can be reserved $\Rightarrow$ no per-layer copy.
- The user/kernel boundary and private process memory $\Rightarrow$ one copy at `send()`.
- Route lookup $\Rightarrow$ next hop $\Rightarrow$ neighbor lookup $\Rightarrow$ the Ethernet destination MAC.
- Producers are faster than the wire $\Rightarrow$ queue; ring full $\Rightarrow$ frames wait in the queue, and queue full $\Rightarrow$ drop.

**Refuted misconceptions**

- "The CPU copies each byte onto the wire": it writes headers and descriptors, and the NIC does the byte moving by DMA.
- "Each layer copies the packet into a new buffer": layers write into headroom in place, and the payload does not move.
