## Chapter 1 Synthesis: The Big Picture: Packets, Layers, and Diagnosis

This sheet pulls the whole chapter into one picture. Read the map first, use the table to separate the pairs that are easy to confuse, then do the practice problems. The problems mix ideas from different units on purpose, because mixing is what makes them stick.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    N["Nodes and links form paths: bits can move but nothing is agreed"]
    PR["Protocols: format, meaning, order, timeouts"]
    PK["Packets: header + payload, store-and-forward"]
    Q["Queues and drops: no reservation, bursts coincide"]
    DL["Four delays per hop: processing, queuing, transmission, propagation"]
    LY["Layers and encapsulation: each layer wraps the one above"]
    ID["Names, IPs, MACs, ports, with DNS, ARP and the OS as translators"]
    JR["The journey: Resolve, Connect, Secure, Request, Respond, Close"]
    OB["Observation: capture point, filters, hex offsets"]
    DG["Layered diagnosis: classify, cheapest test, ledger, verify the fix"]

    N -->|"a working link gives bits only"| PR
    PR -->|"messages are cut into"| PK
    PR -->|"separate jobs become"| LY
    PK -->|"each hop receives the whole packet first"| DL
    PK -->|"arrivals exceed link rate"| Q
    Q -->|"makes delay vary with load"| DL
    LY -->|"every header uses its own scope's vocabulary"| ID
    ID -->|"translation must happen before headers can be filled"| JR
    LY -->|"wrappers added per phase"| JR
    DL -->|"each phase pays these delays"| JR
    PR -->|"timeouts and retries shape failures"| DG
    JR -->|"phases leave packets as evidence"| OB
    JR -->|"a failure names the earliest broken promise"| DG
    OB -->|"evidence replaces inference"| DG
    DL -->|"the dominant delay picks the remedy"| DG
```

**How to read it:** the top of the map is the "what exists" half (links, protocols, packets). The middle is the "how it behaves" half (delays, queues, layers, identifiers). The bottom is the "what you do about it" half (observe, diagnose). Every arrow is a cause, so if you can't say *why* an arrow points where it does, revisit that unit.

### Side-by-Side Discrimination Table

| Pair | Reach for the first when… | Reach for the second when… | Classic failure when confused |
| --- | --- | --- | --- |
| **Transmission vs propagation delay** | The message is big or the link is slow (size ÷ rate) | The distance is long, even for tiny messages (distance ÷ speed) | Buying a faster link to fix a distance problem, which changes almost nothing |
| **Queuing vs processing delay** | Delay changes with load or time of day | Delay is steady and sits at one busy device | Adding capacity everywhere when only one device is slow, or measuring one device when the problem is a queue |
| **Latency vs bandwidth** | The complaint is "each click feels slow" for small messages | The complaint is "big downloads take forever" | Assuming a faster link fixes a slow response |
| **Packet vs circuit switching** | Capacity is shared and bursts are expected (queues and drops possible) | Capacity is reserved per conversation | Believing the network reserves a path for you, then being surprised by queues and reordering |
| **Service interface vs peer protocol** | Asking what a layer promises to the layer *above it* on the same machine | Asking what the same layer on the *other machine* agrees a header means | Thinking a layer sends straight to its peer instead of down, across, then up |
| **Encapsulation vs decapsulation** | Sending: the upper unit becomes the lower layer's payload | Receiving: headers are read and removed in reverse order | Reading headers in the wrong order, or expecting a router to read HTTP text |
| **Name vs address vs route** | You mean *what* (a name) | You mean *where* (an address), or *how to get there from here* (a route) | Treating an IP as a permanent identity for a machine |
| **IP vs MAC vs port** | IP: finding the destination across networks. MAC: the next hop on one link. Port: the right process on one machine | (pick by scope) | Expecting a MAC to mean anything across the internet, or a port to find a machine |
| **DNS vs ARP vs OS port lookup** | DNS: name → IP. ARP: IP → MAC, local link only | OS: port → process | Blaming DNS for a problem on the local link, or the reverse |
| **Switch vs router** | A switch forwards using the frame (MAC) | A router forwards using IP and decrements TTL | Expecting either one to need the HTTP text |
| **Capture filter vs display filter** | Capture filter: limiting what is recorded (permanent) | Display filter: hiding what is shown (reversible) | Using `tcp port 80` in a display box or `tcp.port == 80` in a capture filter, or trusting an *absence* the capture filter caused |
| **Capture point vs "the wire"** | Ask what passed *this* point | (a capture never shows the whole wire) | "It's in the capture, so the application got it" |
| **Failure message vs failure cause** | A message names the earliest broken promise | The real cause may be a different layer | Fixing the layer named in the error when the cause is elsewhere (and a 404 means the network worked) |
| **Round-trip vs one-way delay** | One-way: the sum of delays along the path in one direction | Round-trip: out and back, including the other side's response time | Reading a ping time as a one-way delay |

### Interleaved Practice Set

> [!question]  
> **Problem 1: The photo chunk.**  
> A phone sends a 6,000-byte message across a path of 3 links (2 routers between them). Every link runs at 12 Mbps. The total propagation delay along the whole path is 10 ms. Ignore headers, processing, and queuing, and assume store-and-forward.  
> (a) How long does the message take if it is sent whole, as one unit?  
> (b) How long if it is cut into four 1,500-byte packets?  
> (c) A coworker says, "Just buy 120 Mbps links." Roughly how long would the four-packet version take then? What does that tell you about where the real cost is?

> [!check]- Answer & Why  
> Convert bytes to bits first. This is the most common slip, so do it before anything else.
>
> **(a)** The whole message is $6{,}000 \times 8 = 48{,}000$ bits. At 12 Mbps, one hop takes $48{,}000 / 12{,}000{,}000 = 4$ ms. Store-and-forward means each of the 3 hops must receive the whole message before the next hop starts, so transmission is $3 \times 4 = 12$ ms. Add 10 ms of propagation: **22 ms**.
>
> **(b)** Each packet is $1{,}500 \times 8 = 12{,}000$ bits, so $T = 12{,}000 / 12{,}000{,}000 = 1$ ms. With $n = 3$ hops and $L = 4$ packets, transmission is $(n + L - 1)\,T = (3 + 4 - 1) \times 1 = 6$ ms. Add 10 ms of propagation: **16 ms**. Splitting lets hops overlap, because while hop 2 sends packet 1, hop 1 is already sending packet 2.
>
> **(c)** At 120 Mbps, $T = 0.1$ ms, so transmission is $6 \times 0.1 = 0.6$ ms and the total is about **10.6 ms**. Propagation (10 ms) is now almost everything. A ten-times faster link only removes the transmission share, and the distance cost stays. If you wanted lower delay beyond this, you would have to move the two ends closer together or make fewer trips.

> [!question]  
> **Problem 2: "Server not found."**  
> On your laptop, the browser shows "server not found" for `https://portal.example.org`. A coworker's laptop on the same office network loads the page fine. From your laptop, `ping` to the server's IP address succeeds.  
> (a) Using the three report types, how do you classify this?  
> (b) Which phase of the journey does the error message point to, and why doesn't the successful ping clear that phase?  
> (c) What is the cheapest test whose outcomes point to different suspects?  
> (d) What would your ledger look like after that test fails to resolve the name?

> [!check]- Answer & Why  
> **(a)** *Nothing arrives.* No page comes back at all.
>
> **(b)** The message points to **Resolve**, the first phase: turning the name into an IP address. A failure message names the *earliest broken promise*, and nothing can happen after that because no IP address means no connection, no key exchange, and no request. The ping doesn't clear Resolve because you pinged the IP *directly*, skipping name lookup entirely. It tested a different path than the real action. "Ping works, so the network is fine" is the trap here.
>
> **(c)** Ask your laptop to look up the name directly (and compare with the coworker's laptop). This is cheap, and its outcomes split the suspects: *no answer* points at the laptop's DNS settings or the resolver it uses, while *an answer with a different IP than the coworker's* points at a stale cache or a wrong record. The "works from here, not from there" rule applies: list what differs between the two laptops (DNS settings, cache, path) and test each difference.
>
> **(d)** Resolve: **failing (suspect)**. The IP path from your laptop: **ruled in** by the ping (for that IP only). Connect, Secure, Request, Respond: **untested**, not healthy, because they come after a failure. The fix isn't done until the browser loads `https://portal.example.org` on your laptop, the original failing action.

> [!question]  
> **Problem 3: Reading a capture at the server.**  
> A capture taken on the server's own network interface shows one incoming packet. Its first IP bytes are `45 00 01 45 ...`, and byte 12 of the TCP header (counted from the start of the TCP header) is `50`. The engineer writes: "The server's application received 285 bytes of HTTP text." Also, the capture was recorded with the capture filter `tcp port 443`, and the engineer noticed no DNS traffic and concluded "DNS never happened."  
> (a) How long is the IP header? The TCP header?  
> (b) How many bytes follow the two headers?  
> (c) What is wrong with the engineer's two conclusions?

> [!check]- Answer & Why  
> **(a)** The low nibble of IP byte 0 is `5`, and $5 \times 4 = 20$ bytes. The high nibble of TCP byte 12 is `5`, and $5 \times 4 = 20$ bytes. Lengths are counted in 4-byte units.
>
> **(b)** Bytes 2 and 3 of the IP header are `01 45`. In network byte order (big-endian) that is $0x0145 = 256 + 64 + 5 = 325$ bytes total. Subtract both headers: $325 - 20 - 20 = 285$ bytes. So the engineer's *number* is right.
>
> **(c)** Two mistakes. First, "it's in the capture, so the application got it" confuses the capture point with the application: the capture stops at the interface, so it shows the packet *arrived at the interface*, not that the application read it. Second, port 443 means the bytes are TLS, not plain HTTP text, so they would not be readable as HTTP anyway. Third, the absence of DNS proves nothing, because the capture filter `tcp port 443` excluded everything else, and DNS usually travels on a different port and also happens on the *client's* side before this packet exists. A capture filter's effect is permanent, so an absence under a filter is only evidence about what the filter let through.

> [!question]  
> **Problem 4: The double payment.**  
> A client sends the request "add 500 pesos to account 17" and waits 2 seconds. No reply arrives, so it retries once. Later the account shows 1,000 pesos added. Server logs show both requests arrived and both ran. The first reply eventually reached the client at 2.4 seconds, after the retry.  
> (a) Which of the four delays most likely made the first reply late, and why does it vary?  
> (b) Why was the retry harmful here?  
> (c) Give two changes to the *protocol* that would prevent the double payment.

> [!check]- Answer & Why  
> **(a)** **Queuing delay.** Packet switching reserves nothing, so when bursts from other conversations coincide at a router, arrivals exceed the outgoing link rate and a queue forms. Queue length depends on current load, which is why the delay varies and a reply can be on time once and late next time.
>
> **(b)** A timeout turns silence into an event, but it is a *decision under uncertainty*: the client couldn't know whether the request was lost or just slow. A retry is safe only if repeating the request does no harm, and "add 500" is not safe to repeat. The server did the work twice.
>
> **(c)** Any two of these: give each request a unique ID so the server recognizes a repeat and answers without redoing it (this makes the retry harmless). Rewrite the request as a state the server can repeat safely ("set the balance to X" style, or "apply request #123 once"). Add a row to the protocol's timing table saying what the client does when a reply arrives *after* a retry (accept it, ignore the duplicate). The lesson is that a late arrival needs an explicit row in the table.

### Novel Transfer Challenge

> [!question]  
> **The island weather sensor.**  
> A weather sensor on a remote island sends a 20-byte reading to a mainland dashboard once a minute over a single satellite link. The link runs at 64 kbps, and its one-way propagation delay is 250 ms. Each reading travels wrapped in a TCP header (20 bytes), an IP header (20 bytes), and a link frame header (14 bytes). The sensor expects a short acknowledgement and retries the reading if none arrives within 200 ms. Ignore processing and queuing, and assume this one link dominates the path.
>
> The island team reports: "The dashboard shows two copies of almost every reading, the link looks congested, and the project manager wants to upgrade the link to 1 Mbps."
>
> (a) What fraction of each packet is header, and what does that tell you about small messages?  
> (b) Compute the transmission delay of one reading, and compare it to propagation. Which dominates?  
> (c) Would the 1 Mbps upgrade fix the complaint? Explain with numbers.  
> (d) Explain the duplicate readings using the timeout, and propose a fix at the protocol level.  
> (e) What single piece of evidence would confirm your explanation, and where must it be captured to be trustworthy?

> [!check]- Answer & Why  
> **(a)** Each packet is $20 + 20 + 14 = 54$ bytes of header around a 20-byte payload, so 74 bytes in total. The header is $54 / 74 \approx 73\%$ of every packet. Small messages pay a large overhead share because each layer's wrapper adds bytes. That is the cost of layering, and for tiny readings it is a real one.
>
> **(b)** The packet is $74 \times 8 = 592$ bits. Transmission is $592 / 64{,}000 \approx 0.00925$ s, about **9.25 ms**. Propagation is **250 ms**. Propagation dominates by a factor of roughly 27, because distance, not size, is the cost here.
>
> **(c)** No. At 1 Mbps, transmission becomes $592 / 1{,}000{,}000 \approx 0.6$ ms, saving only about 8.7 ms from a delay that is over 250 ms. The round trip stays near $2 \times (250 + \text{small}) \approx 520$ ms. A faster link does not fix a distance problem, and the upgrade would spend money while leaving the real fault in place. (Note too that the link is probably not congested at all: one 74-byte packet a minute is a tiny load, so the "congested" diagnosis is untested at best.)
>
> **(d)** The timeout is 200 ms, but the acknowledgement cannot possibly arrive in under about 520 ms. The sensor's silence-turned-event fires *every time*, before the first copy's ack could return, so it retries every reading. Both copies reach the dashboard, and the dashboard stores both because storing a reading is not safe to repeat. Fixes: set the timeout comfortably above the round-trip time (for example, around 1 s), and make repeats harmless by giving each reading an ID so the dashboard stores it once. Sending several readings per trip would also reduce both the number of trips and the header overhead share.
>
> **(e)** A capture showing the first packet leaving, the retry leaving about 200 ms later, and the first acknowledgement arriving about 500 ms after the first send would confirm it. It must be captured at the sensor's own interface, because that is where the timeout decision happens. Be careful that this capture point shows what passed *the sensor*, not what the dashboard stored. To check the duplication on the mainland side you would need a second capture, or the dashboard's own records. Until the original action (one reading in, one reading shown) works again, the fix is not done.
