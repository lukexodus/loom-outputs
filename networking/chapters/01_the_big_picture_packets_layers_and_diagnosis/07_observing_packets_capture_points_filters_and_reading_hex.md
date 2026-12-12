## Observing packets: capture points, filters, and reading hex

### Advance Organizer

**Goal.** After this unit you can (1) capture a short web fetch and say which layer owns each byte range, (2) say whether a capture can show a given fact, given where it was taken, and (3) tell a filter that decides what gets *recorded* from one that only decides what you *look at*.

**Refreshers.**

- *Layering and encapsulation (ch01.it04):* each layer wraps the data from the layer above in its own header, so a packet is headers stacked in front of a payload.
- *Memory as addressed bytes (ch00.it04):* a header is a run of bytes in which each named field sits at a fixed **offset** (distance in bytes from the start) and has a fixed width.
- *Terminal:* you only need to run one command and read its text output.

**When this applies.** Use it whenever you need evidence of what a machine actually sent or received, not a guess.

**Three new ideas.**

1. The *capture point* (where the observer sits) decides what a capture can and cannot show.
2. A *capture filter* limits what is recorded at all. A *display filter* limits what you view of what was already recorded.
3. A decoded packet view maps one-to-one onto *byte ranges* in the hex dump.

> [!question] Entry Prediction  
> You run a capture program **on a web server's own machine**. It shows a request packet for `GET /` arriving at the server's network interface. The web application's log shows no request at all. A colleague says: "The capture proves the server received it, so the application is ignoring requests."
>
> Before reading on, give at least two different reasons the packet could appear in the capture and still never reach the application's code.

> [!check]- Answer & Why  
> A capture tap copies packets at the network **interface**, the boundary between the machine and the wire. Several things can still happen after that point, and none of them appear in the capture:
>
> - The operating system may have a **firewall** (a rule set that discards some packets). It can drop the packet after the tap copied it.
> - No process may be listening on that port. The kernel then has nowhere to deliver the bytes.
> - A process may be listening but has not yet called `read` on its file descriptor. The bytes sit in a kernel buffer and the application has not seen them.
>
> "Seen in a capture" means "arrived at the interface." It does not mean "delivered to the application." This unit makes that distinction precise.

### Conceptual Why + Worked Example

#### Why a capture is an observation from somewhere

A capture program asks the operating system for a *copy* of each packet crossing one network interface. It needs administrator rights because it can see every process's traffic, which is the user-mode/kernel-mode boundary at work. The copy is taken at that interface. A capture therefore cannot show the application's memory before headers were added, and it cannot show anything that happens after the interface hands the packet up.

```mermaid
flowchart LR
  subgraph CH["Client host"]
    APP1["curl (process)"] --> K1["Kernel: TCP/IP"] --> NIC1["Interface"]
  end
  NIC1 --> RT["Routers on the path"]
  RT --> NIC2
  subgraph SH["Server host"]
    NIC2["Interface"] --> K2["Kernel: TCP/IP"] --> APP2["web server (process)"]
  end
  CPA(["Point A: client interface"]) -.-> NIC1
  CPB(["Point B: a link in the middle"]) -.-> RT
  CPC(["Point C: server interface"]) -.-> NIC2
```

The same request packet looks different at each point:

| Capture point | Can show | Cannot show |
| --- | --- | --- |
| **A** (sender's interface) | Exactly what the sender's kernel handed to the interface, including packets the network later loses. Some fields (such as checksums) may hold placeholders because the network hardware fills them in afterward. | Whether anything arrived. |
| **B** (a link in the middle) | Only traffic crossing that spot, with the TTL already reduced by the routers before it. | Anything on other links, or anything inside either host. |
| **C** (receiver's interface) | What actually arrived, with the TTL reduced by every router on the path. | Whether the firewall, a listening process, or `read` ever took it. |

This is the "what changes per hop versus what stays" rule from earlier, now used as evidence. The IP addresses, ports and payload are the same at A and C, but the TTL (time-to-live, a countdown that each router lowers by 1) is lower at C.

#### Why filters come in two kinds

|  | Capture filter | Display filter |
| --- | --- | --- |
| **Applied** | While recording | After recording, on stored packets |
| **Effect** | Non-matching packets are never stored | Non-matching packets are hidden, not deleted |
| **Reversible?** | No. You must re-capture. | Yes. Change the filter and they return. |
| **Example syntax** | `tcp port 80` | `tcp.port == 80` |

The two use different filter languages, so a filter that works in one fails in the other. Use a narrow capture filter only when you are sure what you need. Otherwise capture broadly and narrow with display filters.

#### Worked example: one web fetch, byte by byte

**Setup.** We fetch a plain-HTTP page, because an encrypted fetch would hide the payload bytes. The addresses are from reserved documentation ranges so the example is reproducible on paper. Substitute your own on a real machine.

```text
sudo tcpdump -i <iface> -nn -X -c 10 'host 203.0.113.80 and tcp port 80'
```

- `-nn` shows raw numbers instead of looking up names.
- `-X` prints hex plus an ASCII column, starting at the IP header.
- `-c 10` stops after 10 packets.
- The quoted text is the *capture filter*.

**Step 1: read the decoded summary.** The tool decodes the bytes and prints one line for the packet carrying the request:

```text
14:02:11.481209 IP 192.0.2.10.52344 > 203.0.113.80.80: Flags [P.], seq 1:57, ack 1, win 502, length 56
```

Source address and port, destination address and port, and a payload `length 56` are all decoded from bytes. The `Flags`, `seq`, `ack` and `win` items belong to later chapters.

**Step 2: look at the raw bytes.** These are the same 96 bytes, 16 per row:

```text
0x0000:  4500 0060 1c46 4000 4006 1ff7 c000 020a  E..`.F@.@.......
0x0010:  cb00 7150 cc78 0050 1a2b 3c4d 5e6f 7a8b  ..qP.x.P.+<M^oz.
0x0020:  5018 01f6 40ee 0000 4745 5420 2f20 4854  P...@...GET / HT
0x0030:  5450 2f31 2e31 0d0a 486f 7374 3a20 6578  TP/1.1..Host: ex
0x0040:  616d 706c 652e 636f 6d0d 0a43 6f6e 6e65  ample.com..Conne
0x0050:  6374 696f 6e3a 2063 6c6f 7365 0d0a 0d0a  ction: close....
```

The left column is the offset of each row's first byte, in hex. Row `0x0010` starts at byte 16. A byte's offset is its row start plus its position in the row.

**Step 3: find the layer boundaries using two small fields.** Byte 0 is `0x45`. Shift and mask it:

- `0x45 >> 4 = 4`, so this is IPv4.
- `0x45 & 0x0F = 5`, and the header length is counted in 4-byte units, so $5 \times 4 = 20$ bytes.

The IP header is bytes 0–19, so TCP starts at byte 20. TCP has the same trick. Byte 32 is `0x50`, and `0x50 >> 4 = 5`, so $5 \times 4 = 20$ bytes. The TCP header is bytes 20–39, and the payload starts at byte 40.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 170" role="img" aria-labelledby="bytemap">  
 <title id="bytemap">(svg_diagram) Byte ranges of the 96-byte request packet: IP header bytes 0 to 19, TCP header bytes 20 to 39, HTTP text bytes 40 to 95</title>  
 <rect x="20" y="20" width="125" height="50" fill="`#cfe8ff`" stroke="`#34495e`" />  
 <rect x="145" y="20" width="125" height="50" fill="`#ffe3b3`" stroke="`#34495e`" />  
 <rect x="270" y="20" width="350" height="50" fill="`#d6f5d6`" stroke="`#34495e`" />  
 <text x="82" y="42" font-size="13" text-anchor="middle" fill="`#1a1a1a`">IP header</text>  
 <text x="82" y="60" font-size="12" text-anchor="middle" fill="`#1a1a1a`">20 bytes</text>  
 <text x="207" y="42" font-size="13" text-anchor="middle" fill="`#1a1a1a`">TCP header</text>  
 <text x="207" y="60" font-size="12" text-anchor="middle" fill="`#1a1a1a`">20 bytes</text>  
 <text x="445" y="42" font-size="13" text-anchor="middle" fill="`#1a1a1a`">HTTP request text (payload)</text>  
 <text x="445" y="60" font-size="12" text-anchor="middle" fill="`#1a1a1a`">56 bytes</text>  
 <text x="20" y="90" font-size="12" text-anchor="middle" fill="`#888888`">0</text>  
 <text x="145" y="90" font-size="12" text-anchor="middle" fill="`#888888`">20</text>  
 <text x="270" y="90" font-size="12" text-anchor="middle" fill="`#888888`">40</text>  
 <text x="620" y="90" font-size="12" text-anchor="middle" fill="`#888888`">96</text>  
 <text x="20" y="125" font-size="12" fill="`#888888`">Byte 0 low nibble: 5 × 4 = 20, so TCP starts at 20.</text>  
 <text x="20" y="145" font-size="12" fill="`#888888`">Byte 32 high nibble: 5 × 4 = 20, so payload starts at 40.</text>  
</svg>

**Step 4: decode the named fields.** Multi-byte fields are in network byte order (big-endian), so the first byte is the most significant.

| Offsets | Hex | Field | Decoded |
| --- | --- | --- | --- |
| 0 | `45` | version, header length | IPv4, 20 bytes |
| 2–3 | `00 60` | total length | $0x0060 = 96$ |
| 8 | `40` | TTL | 64 |
| 9 | `06` | protocol of the payload | 6 = TCP |
| 12–15 | `c0 00 02 0a` | source IP | 192.0.2.10 |
| 16–19 | `cb 00 71 50` | destination IP | 203.0.113.80 |
| 20–21 | `cc 78` | source port | $0xcc78 = 52344$ |
| 22–23 | `00 50` | destination port | $0x0050 = 80$ |
| 40–95 | `47 45 54 …` | HTTP text | `GET / HTTP/1.1 …` |

The other IP and TCP fields (identification, sequence numbers, flags, window, checksums) are left for later units. You can read the layers without decoding every field.

**Step 5: sanity-check with arithmetic and byte order.**

- Payload length: $96 - 20 - 20 = 56$, matching `length 56` in the summary line.
- If you misread the length bytes `00 60` as little-endian, you would get $0x6000 = 24576$, far more than the 96 bytes captured. Impossible values like this are a quick sign of a byte-order mistake.

**Step 6: read the payload.** Bytes 40–95 are ASCII text, one `GET` line and two headers. The final `0d 0a 0d 0a` (offsets 92–95) is CRLF followed by CRLF. That empty line is the delimiter that tells the server the request headers are finished.

**Step 7: the same packet at point C.** On the server's interface, the packet would be identical except for the TTL. If four routers each subtract 1, byte 8 reads `3c` (60). The IP header checksum covers that byte, so bytes 10–11 change from `1f f7` to `23 f7`. Every other byte is unchanged, assuming nothing on the path rewrites them.

> [!question] Hands-on, optional  
> Run `python3 -m http.server 8000` in one terminal. In another, run `sudo tcpdump -i lo -nn -X 'tcp port 8000'` (the loopback interface is `lo0` on macOS), then `curl http://127.0.0.1:8000/`. Find the packet whose payload begins `GET`. Because client and server share one machine, this packet never touches a physical link.

> [!check]- Answer & Why  
> You should see your own `GET / HTTP/1.1` request in the ASCII column, with the same layer structure as above: an IP header, a TCP header, then the text. The ports will differ, with 8000 (`1f40`) as the destination port. The same layers and offsets apply wherever you capture.

### Faded Example

Here is the server's **reply**, captured at the *client's* interface (point C from the client's perspective). Assume the server started the packet at TTL 64.

```text
0x0000:  4500 0053 9d02 4000 3c06 a347 cb00 7150  E..S..@.<..G..qP
0x0010:  c000 020a 0050 cc78 5e6f 7a8b 1a2b 3c85  .....P.x^oz..+<.
0x0020:  5018 03ec be10 0000 4854 5450 2f31 2e31  P.......HTTP/1.1
0x0030:  2032 3030 204f 4b0d 0a43 6f6e 7465 6e74   200 OK..Content
0x0040:  2d4c 656e 6774 683a 2035 0d0a 0d0a 6865  -Length: 5....he
0x0050:  6c6c 6f                                  llo
```

> [!question] Fill in the blanks
>
> 1. *(done)* Byte 0 is `0x45`: IPv4 with a 20-byte header.
> 2. *(done)* Bytes 2–3 are `00 53`, so the total length is $0x53 = 83$.
> 3. The TCP header length comes from the byte at offset ___, which is `0x__`. Its high nibble is ___, so the header is ___ bytes.
> 4. The payload starts at offset ___, and its length is $83 - ___ = ___$ bytes.
> 5. Source port (offsets 20–21) = `____` = ___. Destination port (offsets 22–23) = `____` = ___. How do these compare with the request?
> 6. TTL (offset 8) = `0x__` = ___. How many routers lowered it?
> 7. Find the `0d 0a 0d 0a` bytes. Which offsets are they, where does the body begin, and what in the packet tells you how long the body is?

> [!check]- Answer & Why  
> 3. Offset **32**, value `0x50`, high nibble **5**, so $5 \times 4 = $ **20** bytes. TCP spans 20–39.  
> 4. The payload starts at **40**, and its length is $83 - 40 = $ **43**. This matches the dump: the last row holds offsets 80–82, so the final byte is offset 82 and there are 83 bytes in total.  
> 5. `00 50` = **80** is now the *source* port, and `cc 78` = **52344** is the *destination* port. They are swapped relative to the request, because the roles of sender and receiver are swapped.  
> 6. `0x3c` = **60**. The server sent it at 64, so **4** routers each subtracted 1. This works only because we assumed the starting value. The capture shows the final TTL, not the starting one.  
> 7. The bytes are at offsets **74–77**: the last header line ends with CRLF at 74–75, then the empty line (CRLF) at 76–77. The body `hello` is at offsets **78–82**. The `Content-Length: 5` header gives the body length (a length prefix), and the empty line marks where the body begins (a delimiter). The two agree: 5 bytes (offsets 78–82).

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| **Wrong starting point for offsets** | `tcpdump -X` starts at the IP header, but tools like Wireshark show the link header first (14 bytes on common wired links; its fields are a later unit's topic). Every offset shifts by that amount. | Measure offsets *relative to the start of each layer*. Field positions inside a layer never change. |
| **Capture at the sender** | Checksums may hold placeholders, and the capture can show a "packet" the network hardware has not finished preparing. A "bad checksum" label here is often not a real fault. | Cross-check with a capture at point B or C before blaming the sender. |
| **Capture filter too narrow** | Packets that do not match are never stored. A filter of `tcp port 80` hides the name lookup (phase 1 of the fetch) entirely. | Capture broadly, then use display filters. Use a narrow capture filter only when you are certain. |
| **Encrypted payload (HTTPS)** | The payload bytes look random. They are reversibly scrambled with a key, like XOR with a key you do not have, and no capture point can undo that. | You can still read the IP and TCP headers. Reading the payload needs a key from an endpoint, which is a later unit. |
| **Capture program overloaded** | The tool can lose packets under heavy load, so an "absent" packet may be missing from the *file*, not the network. | Check the tool's end-of-run counts for packets dropped by the kernel. |
| **Packet cut short** | Some setups store only the first N bytes of each packet, so the payload looks truncated. | Look for a "capture length" option (`-s`). |
| **Claiming delivery** | Appearing in a capture at C shows arrival at the interface, not delivery to the application. | Use evidence from inside the host (firewall counters, the application log) for the last step. |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem and novel case  
> **Part 1 (unassisted).** In Wireshark, the hex pane starts at the link header, which is 14 bytes long. Using the request packet from the worked example, at what offset in that pane does the **destination port** begin, and what bytes do you expect there?
>
> **Part 2 (novel case).** Your client-side capture (filter: none) shows the request leaving three times. A colleague captures on the server with the capture filter `tcp port 8080` and finds no matching packets. The web service actually listens on port 80. The colleague concludes: "The network is dropping your requests." Which parts of this conclusion does the evidence support? What would you do next?

> [!check]- Answer & Why  
> **Part 1.** In the IP-start layout the destination port is at offsets 22–23. Add the 14-byte link header: $14 + 22 = 36$, which is `0x24`, so it occupies offsets `0x24`–`0x25` and holds `00 50` (80). The principle is that a field's position within its layer is fixed, and only the anchor moves.
>
> **Part 2.** The evidence does *not* support the conclusion. The server capture filter selected port 8080, but the service uses port 80, so even packets that arrived intact would be discarded and never stored. Absence from a capture only means something if the filter could have let that packet through. The client capture shows the requests were *sent* (point A). It says nothing about arrival. Next, re-capture on the server with a broad filter (for example, only `host 192.0.2.10`) and look for the requests there. If they are present, use a display filter such as `tcp.port == 80`. If they are still absent, the evidence starts to point at the path. If they are present, the question moves inside the host: firewall, listening process, application read.

### Retention Anchors

**Decision triggers**

- Before trusting a capture, name the capture point and ask what lies *beyond* it that it cannot show.
- Before trusting an *absence*, check the capture filter.
- To find a layer boundary, read the length nibble (IP byte 0 low nibble, TCP byte 12 high nibble) and multiply by 4.
- To check a payload length, subtract the header lengths from the total length.

**Invariants**

- A decoded view and the hex dump describe the same bytes. Every decoded field maps to a fixed offset and width inside its layer's header.
- Multi-byte fields in headers are in network byte order (big-endian).
- Per hop, only the TTL (and the checksum that covers it) changes in the IP header. Addresses, ports and payload do not, absent a device that rewrites them.
- A capture filter's effect is permanent. A display filter's effect is reversible.

**Common error traps**

- "The capture shows what's on the wire, wherever it was taken." It shows what passed *that point*, and a sender-side capture can show a packet before the hardware finishes it.
- "It's in the capture, so the application got it." The capture stops at the interface.
- Using `tcp port 80` (capture syntax) in a display-filter box, or `tcp.port == 80` in a capture filter. They are different languages.
- Measuring offsets from the wrong anchor when the tool shows the link header.
