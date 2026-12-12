## Offloads and why captures can mislead

### Advance Organizer

You have followed bytes down the transmit path: build headers in place, look up the route and neighbor, then hand a descriptor to the NIC. You have also followed the receive path (ch09.it04): DMA into pre-posted buffers, interrupts, and upward demultiplexing. Two older facts matter here. Checksums protect specific fields, and routers must refresh them when those fields change (ch05.it02). The MTU caps how large one IP packet can be on a link (ch05.it03).

This unit solves one puzzle. A capture taken *on a host* can show packets larger than the 1500-byte MTU and checksums flagged "incorrect," even though the link works perfectly.

An **offload** hands a repetitive chore from the host's general software path to specialized hardware, or to a batched software path. You will meet three ideas:

- **Checksum offload:** the NIC fills in checksums.
- **Segmentation and receive offload (TSO/GSO/GRO):** one big buffer is split into wire-sized frames, or many frames are merged into one buffer.
- **Capture point inside the host versus on the wire:** where your capture tool sits decides which version of the bytes it sees.

> [!question] Entry Prediction  
> A Linux server (interface MTU 1500) sends a file to a client. A capture running *on the server itself* shows one TCP segment with an IP total length of 58,440 bytes and a checksum flagged "incorrect." The transfer is fast and the client reports no errors.  
> Predict before reading on: (a) What frame sizes actually leave the server's cable? (b) Does the checksum flag show corruption?

> [!check]- Answer & Why  
> (a) Frames of at most 1514 bytes (1500 of IP packet plus 14 of Ethernet header). A 58,440-byte packet cannot cross a 1500-MTU link, and the client would never accept one. (b) No. The capture point sits *before* the NIC finishes its work. The checksum was not yet final when the tool copied the packet, and the NIC completes it per frame. The rest of this unit builds that picture.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a loading dock

A manager hands a loading dock one huge pallet. A sticky note says: "cut this into 40 boxes of 1,460 items each, and stamp a label on every box." A photographer stands at the *manager's desk* and photographs the pallet. The photo is accurate about the desk, but it shows no boxes and no stamps.

| Dock story | Host stack |
| --- | --- |
| Manager | TCP/IP software |
| Pallet | One oversized buffer |
| Dock crew | NIC (or a late software step) |
| Stamps | Checksums |
| Photographer at the desk | Capture tool on the host |

Why not have the manager box everything? Per-packet work (route lookup, neighbor lookup, queueing, one descriptor, one interrupt) costs about the same for a small packet as for a large one. Doing it once for 58,400 bytes beats doing it 40 times.

#### Representational: where the tap sits

```mermaid
flowchart TD
    A["Socket send: 58,400 payload bytes"] --> B["TCP and IP build ONE buffer: IP length 58,440, checksum field holds only a partial value"]
    B --> C["Capture tap on the host sees the buffer HERE"]
    B --> D["Segmentation: NIC hardware (TSO) or kernel software (GSO)"]
    D --> E["Each piece gets its own sequence number, lengths, and completed checksums"]
    E --> F["Wire: 40 frames of 1514 bytes"]
```

| Property | Host capture (before segmentation) | On the wire |
| --- | --- | --- |
| Number of packets | 1 | 40 |
| IP total length | 58,440 | 1,500 each |
| TCP payload | 58,400 | 1,460 each |
| TCP sequence number | One start value | Start $+\ 1460k$ for segment $k$ |
| TCP checksum | Partial placeholder | Complete and valid per segment |

### First-Principles Mechanism & Misconceptions

#### Worked example: transmit side

Assume no TCP options. The stack holds 58,400 payload bytes and the MTU is 1500.

1. **Find the MSS (maximum payload per segment):** $1500 - 20\ (\text{IP}) - 20\ (\text{TCP}) = 1460$. Rationale: the MTU limits the whole IP packet, so headers eat into it. (With a 12-byte timestamp option the payload shrinks to 1448.)
2. **Count the wire segments:** $58{,}400 / 1460 = 40$. Rationale: every piece except the last must be a full MSS, so the division tells you the frame count.
3. **Check that one buffer is legal:** the IP total length is $58{,}400 + 40 = 58{,}440$. The field is 16 bits, so its ceiling is $2^{16} - 1 = 65{,}535$. Rationale: this is why oversized buffers top out near 64 KB. [Unverified] Newer kernels can exceed this in some configurations (BIG TCP), so check your kernel's documentation.
4. **Compute each frame's size:** $14 + 20 + 20 + 1460 = 1514$ bytes. Capture tools usually do not show the 4-byte CRC trailer.
5. **Find the third segment's sequence offset:** $2 \times 1460 = 2{,}920$ bytes past the first. Rationale: sequence numbers count bytes, so each piece starts where the previous one ended.

#### Why the checksum looks wrong

A TCP checksum covers the pseudo-header (addresses, protocol, TCP length) plus the segment's header and payload. A single 58,440-byte buffer cannot carry a correct checksum for 40 different payloads with 40 different lengths and sequence numbers. So the stack leaves a *partial* value and tells the NIC where to finish it. The kernel documentation says TCP segmentation depends on partial checksum offload, so TSO is normally disabled when transmit checksum offload is disabled. [kernel](https://kernel.org/doc/html/v7.0-rc5/networking/segmentation-offloads.html)

The Wireshark guide explains that checksum offloading often confuses people because outgoing packets reach Wireshark before they are handed to the hardware. Its wiki adds that such packets show up as outgoing packets marked with a note that the checksum may be caused by offload. [wireshark](https://www.wireshark.org/docs/wsug%5Fhtml%5Fchunked/ChAdvChecksums.html)[wiki.wireshark.org](https://wiki.wireshark.org/CaptureSetup/Offloading)

#### Hardware, software, and the receive direction

TSO has a device split one large frame into several frames of a payload size set by the stack. GSO is the fallback: a pure software offload for cases where the device driver cannot do it. Receive offload (GRO) runs the other way. The documentation calls it the complement of GSO. Consecutive wire frames of one flow are merged into one buffer *before* upper layers, and usually the capture tap, see them. [Segmentation Offloads +2](https://kernel.org/doc/html/v5.17/networking/segmentation-offloads.html)

> [!question] Faded Example: receive side  
> A client receives 12 back-to-back frames of one TCP flow, each carrying 1460 payload bytes. GRO merges all 12 (in practice it may merge fewer). Complete the steps; steps 1 and 2 are done.
>
> 1. Merged payload $= 12 \times 1460 = 17{,}520$ bytes.
> 2. Merged IP total length $= 17{,}520 + 40 = 17{,}560$.
> 3. What frame length (with the 14-byte Ethernet header) would a capture on the client show?
> 4. Did the sender violate the MTU?

> [!check]- Answer & Why  
> 3. $17{,}560 + 14 = 17{,}574$ bytes. 4. No. The wire carried twelve 1514-byte frames. The big packet exists only inside the receiving host, *after* merging. Rationale: GRO changes the bytes before the tap, exactly as TSO changes them after the tap on the transmit side. The merged buffer's checksum field is no longer valid for the combined payload [Inference: from how GRO combines frames; confirm on your own capture].

#### Misconception 1: "A host capture shows exactly the frames on the wire"

> [!question] Predict  
> You capture on the *sender* and see 58,440-byte packets. A teammate says, "Our host is violating the MTU, the switch must be dropping these." Is that a sound conclusion?

> [!check]- Answer & Why  
> No. The teammate treated the capture point as the wire. On transmit, the tap sits before segmentation. The cable carries 1514-byte frames, and the switch never sees an oversized one. A genuine MTU violation would show as missing traffic at the *far end*, not merely as a large packet in a local capture.

**Repair:** a capture shows the bytes *at its own tap, at that moment*. A transmit tap is before the NIC, and a receive tap is after GRO.

#### Misconception 2: "A bad-checksum flag proves corruption"

> [!question] Predict  
> Every outgoing segment is flagged "incorrect," yet the peer acknowledges all of them. What does that mean?

> [!check]- Answer & Why  
> It is strong negative evidence against corruption. A receiver discards a segment whose checksum fails, so a flood of acknowledgments means the checksums were fine *on the wire*. The flag is cosmetic here. Corruption looks different: the problem shows on a capture taken *beyond* the sender's NIC, and the peer fails to acknowledge, so you see retransmissions of the same data.

**Repair:** a checksum verdict is only as meaningful as the point where the bytes were captured.

#### Two confirmations

1. **Second capture point.** Capture on the peer, or on a machine or mirror port on the same link. On-wire frames should be at most 1514 bytes with valid checksums.
2. **Disable offloads.** List features with `ethtool -k <interface>`. A bug report shows this output listing rx-checksumming, tx-checksumming, scatter-gather, and tcp-segmentation-offload. Then try `ethtool -K <interface> tso off gso off gro off tx off` and recapture. Treat this as a diagnostic test, not a fix, and restore the settings afterward because it costs CPU. Feature names and which ones can be changed vary by driver. [Unverified] With only TSO off and software GSO still on, the kernel usually splits packets before the tap. You would see MTU-sized frames but still-partial checksums, so confirm on your system. [bugzilla.kernel.org](https://bugzilla.kernel.org/show_bug.cgi?id=42595)

### Contrasting Cases

| Case | Capture point | Frame size seen | Checksum seen | Trust as wire truth? |
| --- | --- | --- | --- | --- |
| A: sender, TSO and TX checksum on | Sender host | 58,454 | Flagged incorrect | No: before the NIC |
| B: receiver, GRO on | Receiver host | 17,574 | May look wrong | No: after merging |
| C: separate machine on the link | Observer | 1514 each | Valid | Yes: past both NICs |
| Non-example: jumbo-frame network, interface MTU 9000 | Any | Up to 9014 | Valid | Yes: large because the MTU is large |
| Non-example: real corruption | Observer or peer | 1514 | Invalid at observer, peer silent, sender retransmits | Yes: it is a wire problem |

The discriminating test is the interface MTU. Large frames with correct checksums on a 9000-MTU link are legitimate, while large packets on a 1500-MTU interface point to an offload at the tap.

### Exit Check (Unassisted Production)

> [!question] Mechanism recall  
> In your own words, explain why a transmit-side capture can show a 64 KB segment with a "bad" checksum, using the terms *capture tap*, *segmentation*, and *partial checksum*.

> [!check]- Answer & Why  
> The stack builds one large buffer with a partial checksum and the tap copies it. Only afterward does the NIC (TSO) or a late software step (GSO) split it into MTU-sized segments and finish each checksum. One checksum cannot be valid for many different payloads, so the pre-segmentation copy cannot show a final one.

> [!question] Discrimination  
> Capture X shows 1514-byte frames and invalid TCP checksums, and the peer never acknowledges them. Capture Y shows one 40,000-byte packet with an invalid checksum, and the peer acknowledges everything. Which one points to a real wire problem, and what makes the other benign?

> [!check]- Answer & Why  
> X. The frame size is normal, so offload cannot explain the bad checksums, and the peer's silence agrees with a receiver discarding failed frames. Y is benign: the packet is larger than the MTU, which is the signature of an unsplit buffer, and the acknowledgments show the on-wire checksums passed.

> [!question] Novel transfer  
> A server's `ethtool -k` output shows TSO on. You capture on the *client* and see 1514-byte frames with valid checksums, but a capture on the *server* shows 60,000-byte packets. Which capture reflects the wire, and why is the other not wrong, just different?

> [!check]- Answer & Why  
> The client's capture, because it sits past the server's NIC. The server's capture is accurate about the stack's pre-segmentation buffer. Both tell the truth about their own tap, and they disagree only because the NIC's segmentation sits between them.

> [!question] Spiral link (ch01.it07, ch03.it03)  
> A colleague says "I'll just capture on the sender because that's closest to the source, so it's the most trustworthy." Using the capture-point idea and what a checksum or CRC check guarantees, give one reason this is the *least* reliable spot for judging frame integrity.

> [!check]- Answer & Why  
> Capture point determines what you can see (ch01.it07). On transmit, the sender's tap precedes the NIC, which is the step that completes checksums and computes the link's CRC. Error detection (ch03.it03) only means something where the check can actually be evaluated, and the receiver's discard decision is the real verdict. The sender's capture cannot show that verdict.

### Retention Anchors

- **Primitives:** offload (work moved to NIC or a batched path), TSO/GSO (split big buffer into MSS pieces), GRO (merge frames into a big buffer), partial checksum (finished later by the NIC), capture tap (where bytes are copied).
- **Causal edges:** per-packet cost → batch into big buffers; big buffer → no single valid checksum → partial value; transmit tap precedes the NIC → host sees oversized, unfinished packets; receive tap follows GRO → host sees merged packets.
- **Refuted:** "host capture equals the wire" (it equals the bytes at the tap); "bad checksum equals corruption" (check the capture point and whether the peer acknowledges).
- **Confirm:** second capture point past the NIC, or `ethtool -k` then `ethtool -K` to turn offloads off and recapture.
