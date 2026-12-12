## Layering and encapsulation

### Advance Organizer

You know that data crosses a network as packets (header plus payload), and that each forwarding device receives a whole packet before sending it on. You also know that an interface is a contract: it states what is promised and hides how the promise is kept.

**The problem.** Fetching a web page requires several separate jobs:

- Get bytes across one link.
- Get them across many links to the right machine.
- Recover anything lost and keep it in order.
- Keep it secret and detect tampering.
- Say what is being asked for.

One program doing all of this would need rewriting whenever any one job changed.

**The solution.** Split the jobs into **layers** stacked on each other. Each layer does one job and relies on the layer below for the rest. The set of layers on one machine is called its **protocol stack**.

**Where this sits.** This unit gives you the map of the whole stack. Later units examine each part.

### Entry Prediction

> [!question] Commit before reading on  
> A browser produces a 100-byte request and sends it securely. Between the browser and the server are a **switch** (a device that joins several links within one local network) and a **router** (a device that joins different networks).
>
> 1. How many bytes cross the first link: exactly 100, fewer, or more?
> 2. Which of the two devices needs to read the words of the request: the switch, the router, both, or neither?

> [!check]- Answer & Why
>
> 1. **More.** Each layer adds its own bytes around the request. In the worked example below, 100 bytes become 180.
> 2. **Neither.** Each device reads only the header that helps it do its own forwarding job. The request text sits deeper inside, and here it is also encrypted.

### Intuition to Formalism (Concreteness Fading)

#### The cast

| Layer | What it is | Its job | Name of its unit |
| --- | --- | --- | --- |
| **HTTP** (Hypertext Transfer Protocol) | The web's request and response format | Say what is wanted | message |
| **TLS** (Transport Layer Security) | A protection layer | Encrypt and detect tampering | record |
| **TCP** (Transmission Control Protocol) | A delivery layer | Provide an ordered stream of bytes, resending losses | segment |
| **IP** (Internet Protocol) | A cross-network layer | Carry a packet toward a destination machine | packet |
| **Link** (here, Ethernet) | The one-link layer | Carry bytes across the local network | frame |

#### Worked example: wrapping one request

**Setup.** The browser already has a working conversation open with the server. The HTTP message starts with the line `GET /index.html HTTP/1.1` and is 100 bytes in total. Headers carry no optional extras.

| Step | Action | Size | Why this step happens |
| --- | --- | --- | --- |
| 1 | The browser writes the HTTP message | 100 | The server must know which page is wanted |
| 2 | TLS adds a 5-byte header in front and 17 bytes behind (1 byte naming the content type, 16 bytes of tamper check), then encrypts everything after the header | 5 + 100 + 17 = **122** | Others on the path must not read or silently alter the request |
| 3 | TCP adds a 20-byte header | 20 + 122 = **142** | The receiver needs information to order the bytes and notice gaps |
| 4 | IP adds a 20-byte header | 20 + 142 = **162** | Routers need to know the final destination |
| 5 | The link layer adds a 14-byte header and a 4-byte **trailer** (bytes placed after the payload, here an error check) | 14 + 162 + 4 = **180** | The local network needs to know which device gets the frame, and whether it arrived damaged |

This wrapping is called **encapsulation**: the whole unit from the layer above becomes the payload of the layer below. Here 80 of the 180 bytes are overhead, so the request is $100/180 \approx 55.6\%$ of the frame.

#### The same thing as a picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 740 250" font-family="sans-serif" font-size="12" text-anchor="middle">  
<title>Nested headers of one web request (svg_diagram)</title>  
<rect x="0" y="0" width="740" height="250" fill="`#ffffff`" />  
<text x="370" y="18" font-size="13" fill="`#111111`">Nested headers, sizes in bytes, not to scale (svg_diagram)</text>  
<g fill="`#111111`">  
<text x="60" y="55">HTTP message</text>  
<text x="60" y="95">TLS record</text>  
<text x="60" y="135">TCP segment</text>  
<text x="60" y="175">IP packet</text>  
<text x="370" y="240">Bottom row = link frame (180 bytes on the link)</text>  
</g>  
<g stroke="`#333333`" fill="`#dbeafe`">  
<rect x="420" y="35" width="160" height="30" />  
<rect x="420" y="75" width="160" height="30" />  
<rect x="340" y="115" width="320" height="30" />  
<rect x="230" y="155" width="430" height="30" />  
<rect x="120" y="195" width="540" height="30" />  
</g>  
<g stroke="`#333333`" fill="`#fde68a`">  
<rect x="340" y="75" width="80" height="30" />  
<rect x="580" y="75" width="80" height="30" />  
<rect x="230" y="115" width="110" height="30" />  
<rect x="120" y="155" width="110" height="30" />  
<rect x="10" y="195" width="110" height="30" />  
<rect x="660" y="195" width="70" height="30" />  
</g>  
<g fill="`#111111`">  
<text x="500" y="55">HTTP 100</text>  
<text x="380" y="95">TLS hdr 5</text>  
<text x="500" y="95">HTTP 100 (encrypted)</text>  
<text x="620" y="95">type+tag 17</text>  
<text x="285" y="135">TCP hdr 20</text>  
<text x="500" y="135">TLS record 122</text>  
<text x="175" y="175">IP hdr 20</text>  
<text x="445" y="175">TCP segment 142</text>  
<text x="65" y="215">Frame hdr 14</text>  
<text x="390" y="215">IP packet 162</text>  
<text x="695" y="215">Check 4</text>  
</g>  
</svg>

In memory, the frame is one byte buffer, and each header starts at an offset:

| Byte offsets | Contents |
| --- | --- |
| 0–13 | Frame header |
| 14–33 | IP header |
| 34–53 | TCP header |
| 54–58 | TLS header |
| 59–175 | Encrypted: HTTP (59–158), content type (159), tamper check (160–175) |
| 176–179 | Frame trailer |

#### Worked example: unwrapping at the server

**Decapsulation** is the reverse: each layer reads its own header, removes it, and hands the payload upward.

1. **Link** checks the trailer and discards the frame if damaged. A type field at offsets 12–13 holds `0x0800` (bytes `08 00`, big-endian), meaning "the payload is an IPv4 packet". IPv4 is the version of IP used in this unit.
2. **IP** confirms the packet is for this machine. A field at offset 9 of its header (buffer offset 23) holds `6`, meaning "the payload is TCP".
3. **TCP** puts the bytes in order and delivers them to the server program that owns this conversation.
4. **TLS** uses the length in its header to find the whole record, checks it for tampering, and decrypts it.
5. **HTTP** reads `GET /index.html`.

The causal point: a lower layer cannot interpret what it carries, so it needs a **label** or stored conversation information to know which upper layer receives the payload.

#### Where the headers are added and removed

```mermaid
flowchart TD
  H1["Browser: HTTP"] -->|"message"| T1["Browser: TLS"]
  T1 -->|"adds TLS header and tag"| P1["Browser OS: TCP"]
  P1 -->|"adds TCP header"| I1["Browser OS: IP"]
  I1 -->|"adds IP header"| L1["Browser: link"]
  L1 -->|"adds frame"| SW["Switch: reads frame header only, passes frame on"]
  SW --> R1["Router, incoming side: removes frame"]
  R1 -->|"IP packet"| R2["Router: reads IP header, chooses next link"]
  R2 -->|"IP packet"| R3["Router, outgoing side: adds a new frame"]
  R3 --> L2["Server: link removes frame"]
  L2 --> I2["Server OS: IP removes IP header"]
  I2 --> P2["Server OS: TCP removes TCP header"]
  P2 --> T2["Server: TLS removes header and tag, decrypts"]
  T2 --> H2["Server: HTTP reads request"]
```

So a basic **switch inspects the link layer only**. A **router inspects the link and IP layers**: it removes the arriving frame, reads the IP header, and builds a new frame for the next link.

#### The abstract rule

Let $\Vert$ mean "placed one after the other", $H$ a header and $T$ a trailer (which may be empty):

$$
U_{\text{lower}} = H_{\text{lower}} \,\Vert\, U_{\text{upper}} \,\Vert\, T_{\text{lower}}
$$

- Sending applies this from the top of the stack to the bottom.
- Receiving removes the wrappers in the opposite order.
- A layer treats everything from above as opaque payload. It may transform the bytes (TLS encrypts them) provided the receiving peer restores them exactly.

### First-Principles Mechanism & Misconceptions

#### Two different relationships

Every layer takes part in two agreements. Its **peer** is the same layer on the other machine.

|  | **Service interface** | **Peer protocol** |
| --- | --- | --- |
| Between | A layer and the layer above it, on one machine | The same layer on two machines |
| Direction | Vertical | Horizontal |
| Says | What you may ask of me and what I promise | What my header fields mean and how to respond |
| Example | TCP offers TLS an ordered byte stream | Two TCPs agree where in the header the ordering number sits |

The separation matters because the two can change independently. If IP keeps the same promise to TCP, the link technology underneath can be replaced and TCP needs no rewrite.

Note how weak a promise can be: IP offers **best effort**, meaning it tries to deliver but may lose packets. TCP builds a stronger promise on top of that weaker one.

#### Misconception 1: "A layer talks directly to its peer"

> [!question] Predict  
> The browser's TLS produces a record for the server's TLS. The cable from the browser machine is then unplugged, before TCP sends anything. Can TLS still get the record to its peer, given that the two share a protocol?

> [!check]- Answer & Why  
> **No.** TLS has no path of its own to the server. Its only option is to hand bytes to TCP, which hands segments to IP, which hands packets to the link. A shared protocol is an agreement about meaning; it moves nothing.

**Refute.** The only thing that crosses between the machines is bits on links.

**Repair.** Data travels **down, across, then up**. Peer communication is *logical*: each layer behaves as if it were speaking to its peer, because the layers below deliver its header intact.

```mermaid
flowchart TD
  A1["Browser TLS"] ==>|"real handoff"| A2["Browser TCP"]
  A2 ==>|"real handoff"| W["IP, link, cables, devices"]
  W ==>|"real handoff"| B2["Server TCP"]
  B2 ==>|"real handoff"| B1["Server TLS"]
  A1 -.-|"logical: TLS peer protocol"| B1
  A2 -.-|"logical: TCP peer protocol"| B2
```

#### Two models of the layers

A **model** is a naming scheme for the jobs. The **TCP/IP model** describes the Internet in four layers. The **OSI reference model** (Open Systems Interconnection) uses seven.

| OSI number and name | TCP/IP layer | In our request |
| --- | --- | --- |
| 7 Application | Application | HTTP |
| 6 Presentation (data form) | Application | TLS fits awkwardly around 5–6 |
| 5 Session (ongoing dialogue) | Application | (no separate piece) |
| 4 Transport | Transport | TCP |
| 3 Network | Internet | IP |
| 2 Data link | Link | Ethernet frame |
| 1 Physical | Link | Moving the raw bits |

Some books use a five-layer mix that keeps Physical separate. Engineers borrow OSI's numbers as shorthand: "layer 2 switch", "layer 3 router", "layer 7" for application matters.

#### Misconception 2: "Seven layers means seven software modules"

> [!question] Predict  
> On a typical web server, how many separate programs or components would you expect to find for OSI layers 5, 6 and 7: three, one for each?

> [!check]- Answer & Why  
> **Not three in any fixed one-to-one way.** Typically the web server program handles HTTP and calls a TLS **library** (reusable code loaded into the program). There is no standalone "session module" or "presentation module" for this request.

**Refute.** OSI describes *kinds of work*. It does not dictate how code is divided.

**Repair.** A typical real layout:

| Work | Usually done by |
| --- | --- |
| HTTP | The application program (user mode) |
| TLS | A library inside that program (user mode) |
| TCP and IP | The operating system kernel (kernel mode) |
| Link | The network card and its driver (the kernel code that operates it) |

The system-call boundary falls between TLS and TCP here: the program hands encrypted bytes to the kernel through a file descriptor.

#### Boundary conditions

- **One message is not always one frame.** An Ethernet frame normally carries at most 1500 bytes of payload, so a large response is split across several. TCP delivers a *stream* with no message boundaries, which is why the TLS header includes a length (length-prefix framing).
- **Placement can move.** Linux can do TLS record encryption in the kernel, and many network cards take over parts of TCP's work. The header nesting stays the same.
- **Some devices look deeper on purpose.** A **firewall** (a device that filters traffic by rules) may read TCP or higher. "Switch" and "router" above mean the basic forwarding roles.

### Contrasting Cases

| Case | Stack on the link (outermost first) | What a basic router reads | Lesson |
| --- | --- | --- | --- |
| **A:** Secure web request | Frame, IP, TCP, TLS, HTTP | Frame and IP | The full stack of this unit |
| **B:** Plain web request, no TLS | Frame, IP, TCP, HTTP | Frame and IP | A layer can be left out. HTTP text is now readable to anyone who can see the bytes |
| **C:** Secure email transfer | Frame, IP, TCP, TLS, mail message | Frame and IP | Lower layers are reused by a different application |
| **Non-example:** Two length-prefixed records back to back | `[len][A][len][B]` | Not applicable | **Side by side is not nested.** B is not inside A's payload, so A does not encapsulate B |

The test for encapsulation: is one unit, header and all, sitting **inside the payload** of another?

### Exit Check (Unassisted Production)

#### Faded example: you finish it

> [!question] A 1000-byte response  
> The server sends a 1000-byte HTTP message. TLS adds 5 bytes in front and 17 behind. TCP's header is 32 bytes this time (it carries options, which are optional extra fields). IP's header is 20. The frame adds 14 in front and 4 behind.
>
> 1. TLS record size = ?
> 2. TCP segment size = ?
> 3. IP packet size = ?
> 4. Frame size = ?
> 5. What percentage of the frame is HTTP, and why does it differ from the request's 55.6%?

> [!check]- Answer & Why
>
> 1. $5 + 1000 + 17 = 1022$
> 2. $32 + 1022 = 1054$
> 3. $20 + 1054 = 1074$
> 4. $14 + 1074 + 4 = 1092$
> 5. $1000/1092 \approx 91.6\%$. The overhead barely grew (80 to 92 bytes) while the useful data grew tenfold, so overhead is a much smaller share.

#### Mechanism recall

> [!question] Draw it from memory  
> Draw the nested stack for a secure web request. For each wrapper, say who adds it and who removes it. Then mark what a switch and a router inspect.

> [!check]- Answer & Why  
> Outermost first: `[Frame hdr [IP hdr [TCP hdr [TLS hdr [HTTP] type+tag]]] check]`
>
| Wrapper | Added by | Removed by |
| --- | --- | --- |
| TLS | Sender's TLS | Receiver's TLS |
| TCP | Sender's TCP | Receiver's TCP |
| IP | Sender's IP | Destination's IP |
| Frame | Link layer of whoever sends onto that link | Link layer of the router or final machine that receives it |
>
> HTTP creates the message itself, including its own header lines. A switch inspects the frame header. A router handles the frame and inspects the IP header. **Why:** each device reads only as deep as its forwarding job requires.

#### Discrimination

> [!question] Service interface or peer protocol?
>
> 1. "The TLS header's length field is 2 bytes, big-endian."
> 2. "IP accepts bytes and a destination from TCP, with no promise of arrival."
> 3. "The receiving TCP sends back a header stating which bytes have arrived."
> 4. "TCP hands the program above it bytes in the order they were sent."

> [!check]- Answer & Why
>
> 1. **Peer protocol:** it is syntax that both TLS sides must agree on.
> 2. **Service interface:** it is what the lower layer promises, and does not promise, to the layer above.
> 3. **Peer protocol:** it is one TCP communicating meaning to the other TCP.
> 4. **Service interface:** it is a promise made upward, on one machine.

#### Novel transfer

> [!question] A packet inside a packet  
> In a technique called IP-in-IP, a whole IP packet is carried as the payload of another IP packet. Our secure web request is sent this way. Write the stack, outermost first. Which IP header does a router in the middle use?

> [!check]- Answer & Why  
> `Frame, outer IP, inner IP, TCP, TLS, HTTP` (the frame trailer and TLS tag follow the payload as before).
>
> The router uses the **outer** IP header. To it, the inner packet, header included, is opaque payload. **Why:** the encapsulation rule does not require the wrapper to be a different kind of layer from what it wraps. The receiver of the outer packet removes it and recovers the inner one.

#### Spiral link: offsets and bit fields

> [!question] Find the TLS header  
> A received buffer starts with a 14-byte frame header. The first byte of the IP header is `0x46`: the high 4 bits give the version, and the low 4 bits give the header length in 4-byte units. Byte 12 of the TCP header is `0x80`: its high 4 bits give the TCP header length in 4-byte units.  
> At what offsets do the TCP header and the TLS header start?

> [!check]- Answer & Why
>
> - Version: `0x46 >> 4 = 4`.
> - IP header length: `(0x46 & 0x0F) * 4 = 6 * 4 = 24`.
> - TCP starts at $14 + 24 = 38$.
> - TCP header length: `(0x80 >> 4) * 4 = 8 * 4 = 32`.
> - TLS starts at $38 + 32 = 70$.
>
> **Why read the lengths:** these headers can vary in size. Code that assumed 20 bytes each would start reading TLS at offset 54, in the middle of the earlier headers.

### Retention Anchors

**Primitives**

- **Service interface:** what a layer promises to the layer above, on the same machine.
- **Peer protocol:** what the same layer on two machines agrees its header means.
- **Encapsulation:** the upper unit becomes the lower layer's payload.
- **Decapsulation:** headers are read and removed in reverse order.
- **Secure web request, outermost first:** Frame, IP, TCP, TLS, HTTP.

**Causal edges**

- Separate jobs → separate layers → one can change while its interface holds.
- Each added wrapper → more bytes on the link → a larger overhead share for small messages.
- A layer cannot interpret its payload → it needs a label or conversation information to deliver it upward.
- Switch forwards using the frame → router forwards using IP → neither needs the HTTP text.

**Refuted misconceptions**

- ~~A layer sends straight to its peer.~~ Data goes down, across, then up.
- ~~OSI's seven layers are seven software modules.~~ They name kinds of work; real code is divided differently.
