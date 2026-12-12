## Latency, bandwidth, and the four delays

### Advance Organizer

**Goal.** Given link rates, distances, a packet size and a queue length, you will compute how long a packet takes to get from one end to the other, and say which part of that time matters most.

**Refreshers**

- In store-and-forward switching, each node receives a whole packet before sending it on.
- Delay = size / rate, and time = distance / speed.

**When this applies.** Use this procedure when something is slow and you need to know whether a faster link, a shorter path or less waiting would help.

**Words used in this unit**

| Term | Plain meaning |
| --- | --- |
| Link | A connection that carries bits between two nodes |
| Router | A node in the middle that receives packets and sends them onward |
| Hop | One crossing of one link |
| Link rate $R$ | How many bits per second can be pushed onto the link |
| One-way delay | Time from starting at the sender until the last bit arrives at the destination |

**Units used here:** 1 byte = 8 bits, 1 KB = 1,000 bytes, 1 Mbit/s = $10^6$ bit/s, 1 Gbit/s = $10^9$ bit/s, 1 ms = 1,000 µs. Bits travel through cable at about $2 \times 10^8$ m/s.

> [!question] Entry Prediction  
> You can send over one of two links.
>
> - **Link A:** 1 Gbit/s, 10,000 km long
> - **Link B:** 10 Mbit/s, 100 km long
>
> Which delivers a 1,000-byte message first? Which delivers a 100 MB file first? Commit to both answers before opening.

> [!check]- Answer & Why  
> **Message: B wins**, at about 1.3 ms against 50 ms. **File: A wins**, at about 0.85 s against 80 s.
>
|  | Push bits onto link | Travel the distance | Total |
| --- | --- | --- | --- |
| A, message | 0.008 ms | 50 ms | 50.008 ms |
| B, message | 0.8 ms | 0.5 ms | 1.3 ms |
| A, file | 0.8 s | 0.05 s | 0.85 s |
| B, file | 80 s | 0.0005 s | 80.0005 s |
>
> A higher rate shortens the time to push bits onto the link. It does nothing to the time they spend travelling. So "more bandwidth always means lower delay" is false.

### Conceptual Why + Worked Example

#### Start with a picture

A group of people must leave through a doorway and then walk down a long corridor.

- A **wider doorway** gets the whole group out sooner.
- A **longer corridor** makes every person arrive later.
- Widening the doorway does not shorten the corridor.

The doorway is the link rate. The corridor is the distance.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 290" width="100%" role="img" aria-label="Timing diagram of one packet crossing one link (svg_diagram)" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>One packet crossing one link (svg_diagram)</title>  
<text x="340" y="18" text-anchor="middle" font-weight="bold">One packet crossing one link (svg_diagram)</text>  
<text x="190" y="45" text-anchor="middle">Sender</text>  
<text x="450" y="45" text-anchor="middle">Receiver</text>  
<text x="20" y="62">time ↓</text>  
<line x1="190" y1="55" x2="190" y2="265" stroke="currentColor" stroke-width="2" />  
<line x1="450" y1="55" x2="450" y2="265" stroke="currentColor" stroke-width="2" />  
<polygon points="190,70 450,170 450,240 190,140" fill="currentColor" fill-opacity="0.15" stroke="currentColor" />  
<text x="325" y="108" text-anchor="middle">first bit</text>  
<text x="315" y="210" text-anchor="middle">last bit</text>  
<path d="M180 70 H172 V140 H180" fill="none" stroke="currentColor" />  
<text x="164" y="103" text-anchor="end">transmission</text>  
<text x="164" y="119" text-anchor="end">(push bits on)</text>  
<line x1="450" y1="70" x2="625" y2="70" stroke="currentColor" stroke-dasharray="4 4" />  
<line x1="450" y1="240" x2="625" y2="240" stroke="currentColor" stroke-dasharray="4 4" />  
<path d="M460 70 H468 V170 H460" fill="none" stroke="currentColor" />  
<text x="476" y="118">propagation</text>  
<text x="476" y="134">(first bit travels)</text>  
<path d="M460 170 H468 V240 H460" fill="none" stroke="currentColor" />  
<text x="476" y="203">transmission</text>  
<text x="476" y="219">(rest arrives)</text>  
<path d="M617 70 H625 V240 H617" fill="none" stroke="currentColor" />  
<text x="632" y="159">total</text>  
</svg>

Read it downward. The first bit leaves, then travels. The last bit leaves one transmission time later, then travels for the same duration. So for the last bit, the two times **add**.

#### The four delays

At each node, a packet can lose time in four ways. The diagram follows the packet's last bit.

```mermaid
flowchart LR
    A["Whole packet is at a node"] --> B["1. Processing<br/>read header, pick outgoing link"]
    B --> C["2. Queuing<br/>wait behind earlier packets"]
    C --> D["3. Transmission<br/>push all bits onto the link"]
    D --> E["4. Propagation<br/>travel the distance"]
    E --> F["Whole packet is at the next node"]
```

| Delay | How to get it | What changes it |
| --- | --- | --- |
| Processing $d_{proc}$ | Usually given or measured | The device and how much work it does per packet |
| Queuing $d_{queue}$ | Bits waiting ahead / $R$ of the **outgoing** link | Other traffic |
| Transmission $d_{trans}$ | $L / R$, where $L$ is packet length in bits | Packet size and link rate |
| Propagation $d_{prop}$ | $D / s$, distance over speed | Distance and material |

For one hop:

$$
d_{hop} = d_{proc} + d_{queue} + d_{trans} + d_{prop}
$$

For a path, add up every hop. Store-and-forward is why transmission is paid again at each one.

Router processing is **usually not** the dominant delay. Hardware routers typically need microseconds or less, while long distances and busy queues cost milliseconds.

#### Bandwidth, latency, throughput

| Term | Question it answers | Unit |
| --- | --- | --- |
| **Bandwidth** (here: link rate) | How fast *can* bits be pushed on? | bit/s |
| **Latency** (here: one-way delay) | How long until it gets there? | seconds |
| **Throughput** | How many bits per second *actually* arrived? | bit/s |

$$
\text{throughput} = \frac{\text{bits delivered}}{\text{total time taken}}
$$

In the Entry Prediction, the message on Link A achieved only $8{,}000 / 0.050008 \approx 0.16$ Mbit/s on a 1 Gbit/s link. Nearly all the time was spent travelling.

On a path with several links, a long stream cannot go faster than the slowest one, called the **bottleneck**.

#### Bits in flight: the bandwidth-delay product

While the first bit is still travelling, a busy sender keeps pushing more bits behind it. The number of bits on the link at once is:

$$
\text{BDP} = R \times d_{prop}
$$

Think of a pipe: rate is its width, delay is its length, and BDP is how much it holds.

BDP is also a useful dividing line for one transfer on one idle link:

- Size **much smaller** than BDP: propagation dominates.
- Size **much larger** than BDP: transmission dominates.
- Size **equal** to BDP: the two are equal.

You may also see BDP computed with **round-trip time** (there and back). That version tells you how much a sender must have outstanding to stay busy while waiting for a reply. This unit uses one-way delay unless it says otherwise.

#### Worked example

A laptop sends one 1,500-byte packet to a server through one router. Assume no processing or waiting at the laptop.

|  | Laptop → router | Router → server |
| --- | --- | --- |
| Link rate | 100 Mbit/s | 10 Mbit/s |
| Distance | 100 m | 3,000 km |

The router takes 20 µs to process. Four 1,500-byte packets are already waiting for the outgoing link, and none is partly sent.

| Step | Calculation | Result | Why |
| --- | --- | --- | --- |
| 0. Convert size | $1{,}500 \times 8$ | 12,000 bits | Rates are in bits |
| 1. Transmission, link 1 | $12{,}000 / 10^8$ | 0.12 ms | All bits must leave the laptop |
| 2. Propagation, link 1 | $100 / (2 \times 10^8)$ | 0.0005 ms | The last bit must cross 100 m |
| 3. Processing | given | 0.02 ms | Router chooses the outgoing link |
| 4. Queuing | $4 \times 12{,}000 / 10^7$ | 4.8 ms | The line drains at the **outgoing** rate |
| 5. Transmission, link 2 | $12{,}000 / 10^7$ | 1.2 ms | Store-and-forward pays this again |
| 6. Propagation, link 2 | $3 \times 10^6 / (2 \times 10^8)$ | 15 ms | Metres divided by metres per second |
| **7. Add** | steps 1 to 6 | **21.14 ms** | The stages happen one after another for the last bit |

**Interpret the result.**

- Propagation is about 71% of the total, queuing 23%, transmission 6% and processing 0.1%.
- Throughput for this single packet is $12{,}000 \text{ bits} / 21.14 \text{ ms} \approx 0.57$ Mbit/s.
- BDP of link 2 is $10^7 \times 0.015 = 150{,}000$ bits, or 18,750 bytes. That is 12.5 packets of this size.

### Faded Example

> [!question] Fill the missing steps  
> A phone sends a 500-byte packet through a router to a server. Ignore delays at the phone other than transmission.
>
> - Link 1: 20 Mbit/s, 1 km
> - Router: 10 µs processing, with ten 1,000-byte packets waiting ahead (none partly sent)
> - Link 2: 40 Mbit/s, 800 km
>
| Step | Calculation | Result |
| --- | --- | --- |
| Size | $500 \times 8$ | 4,000 bits |
| Transmission, link 1 | $4{,}000 / (2 \times 10^7)$ | 0.2 ms |
| Propagation, link 1 | $1{,}000 / (2 \times 10^8)$ | 0.005 ms |
| Processing | given | 0.01 ms |
| Queuing | **?** | **?** |
| Transmission, link 2 | **?** | **?** |
| Propagation, link 2 | **?** | **?** |
| Total | **?** | **?** |
>
> Also find the dominant delay and the BDP of link 2.

> [!check]- Answer & Why
>
| Step | Calculation | Result |
| --- | --- | --- |
| Queuing | $10 \times 8{,}000 / (4 \times 10^7)$ | 2 ms |
| Transmission, link 2 | $4{,}000 / (4 \times 10^7)$ | 0.1 ms |
| Propagation, link 2 | $8 \times 10^5 / (2 \times 10^8)$ | 4 ms |
| **Total** | $0.2 + 0.005 + 0.01 + 2 + 0.1 + 4$ | **6.315 ms** |
>
> - **Queuing** uses the size of the packets *ahead of you* (1,000 bytes), not your own (500 bytes).
> - **Propagation** dominates: $0.005 + 4 = 4.005$ ms, about 63%.
> - **BDP of link 2** is $4 \times 10^7 \times 0.004 = 160{,}000$ bits, or 20,000 bytes.

### Boundary Conditions & Failure Modes

**Many packets overlap.** Do not multiply one packet's total delay by the number of packets. While one packet is travelling, the next is already being sent. For $N$ equal packets sent back to back over $H$ links of the same rate, with no other traffic and negligible processing:

$$
\text{total} = (N + H - 1)\frac{L}{R} + \text{sum of all propagation delays}
$$

A real transfer may take longer, for example if the sender pauses to wait for replies.

**Queues change from moment to moment.** As a link's utilization approaches 100% with bursty traffic, waiting time can rise sharply. If packets keep arriving faster than they can leave, the queue fills and the router drops packets.

**Processing is not always tiny.** An overloaded device, or one doing heavy inspection of each packet in software, can add noticeable delay. Measure before ruling it out.

**Real distances are longer than map distances.** Cables rarely run in straight lines, so a map-based propagation figure is an optimistic estimate.

**Measuring with `ping`.** This command sends a small message and times the reply.

```bash
ping -c 4 example.com    # Linux or macOS
ping -n 4 example.com    # Windows
```

- It reports **round-trip** time, so halving it gives only a rough one-way figure. The two directions can differ.
- Times that jump around, especially during a large download, suggest queuing.
- No reply does not prove the machine is down, since some machines or networks block these messages.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A camera sends a 2,500-byte packet through a router to a storage server. Ignore delays at the camera other than transmission.
>
> - Link A: 50 Mbit/s, 4 km
> - Router: 30 µs processing, with six 2,500-byte packets waiting ahead (none partly sent)
> - Link B: 5 Mbit/s, 1,200 km
>
> 1. Find the total one-way delay.
> 2. Name the dominant delay.
> 3. Find the BDP of link B.
> 4. Link A is upgraded to 500 Mbit/s and the queue stays the same. How much time is saved?

> [!check]- Answer & Why  
> $L = 20{,}000$ bits.
>
| Part | Calculation | ms |
| --- | --- | --- |
| Transmission A | $20{,}000 / (5 \times 10^7)$ | 0.4 |
| Propagation A | $4{,}000 / (2 \times 10^8)$ | 0.02 |
| Processing | given | 0.03 |
| Queuing | $6 \times 20{,}000 / (5 \times 10^6)$ | 24 |
| Transmission B | $20{,}000 / (5 \times 10^6)$ | 4 |
| Propagation B | $1.2 \times 10^6 / (2 \times 10^8)$ | 6 |
>
> 1. **34.45 ms**
> 2. **Queuing**, about 70% of the total.
> 3. $5 \times 10^6 \times 0.006 = 30{,}000$ bits, or **3,750 bytes**.
> 4. Transmission A drops from 0.4 to 0.04 ms, saving only **0.36 ms**, about 1%. The upgrade misses the bottleneck. Shortening the queue or speeding up link B would matter far more.

> [!question] Transfer: a courier against a cable  
> You must move 2 TB ($2 \times 10^{12}$ bytes) to an office 300 km away.
>
> - A courier delivers a drive in 6 hours. Ignore the time to copy data on and off it.
> - A 100 Mbit/s link has a one-way propagation delay of 1.5 ms.
>
> Which has higher throughput for this job? Which should carry an urgent 1,000-byte message?

> [!check]- Answer & Why  
> **Courier throughput:** $1.6 \times 10^{13}$ bits / 21,600 s ≈ **741 Mbit/s**.
>
> **Link time:** $1.6 \times 10^{13} / 10^8 = 160{,}000$ s, about **44 hours**. Its throughput is at most 100 Mbit/s.
>
> **Urgent message:** use the link. It takes $0.08 + 1.5 = 1.58$ ms, while the courier takes 6 hours.
>
> The courier has very high throughput and very high latency at the same time. The two measure different things, so ranking one does not rank the other.

### Retention Anchors

**Decision triggers**

| When you see | Think first about | Likely remedy |
| --- | --- | --- |
| Small messages, long distance | Propagation | Move the two ends closer, or make fewer trips |
| Large transfer on a slow link | Transmission | Raise the bottleneck rate, or send less data |
| Delay that varies with load | Queuing | Reduce competing traffic, or add capacity where the queue forms |
| Steady extra delay at one busy device | Processing | Measure that device |

**Invariants**

- One-way delay = sum over every hop of processing + queuing + transmission + propagation.
- Transmission depends on **size and rate**. Propagation depends on **distance and speed**.
- BDP = rate × delay, and its unit is **bits**.

**Error traps**

- Forgetting to multiply bytes by 8.
- Using the incoming link's rate to drain the outgoing queue.
- Treating a round-trip measurement as a one-way delay.
- Assuming that a faster link fixes a slow response.
