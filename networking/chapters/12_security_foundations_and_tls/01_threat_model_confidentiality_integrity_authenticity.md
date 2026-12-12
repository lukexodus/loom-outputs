## Threat model: confidentiality, integrity, authenticity

### Advance Organizer

**Where this fits.** Chapters 1 to 11 answered one question: how do bytes get from a program on one machine to a program on another, correctly? Every failure we studied was an *accident*: noise on a cable, a full queue, a lost packet, a stale route. This chapter asks a different question: what if someone is *trying* to make it go wrong?

**Quick refresher (ch01.it06).** A web fetch moves through ordered phases (resolve, connect, secure, request, respond, close) across links and routers that each receive a whole packet, store it, and forward it.

Until now, "secure" was a placeholder box on that list. This unit does not build the box. It states what the box must achieve and against whom. We need the goal first because a defense is only meaningful against an attacker with a stated capability.

**Earlier ideas we lean on:**

- **Store-and-forward:** every hop holds a complete copy of your packet in memory.
- **Capture point:** what you can see depends on where you stand.
- **The failure model and its checks:** CRC and checksums, which detect accidental corruption.

**Two terms, defined now:**

- A **threat model** is a written answer to three questions: who might attack, what can they do, and what are we protecting?
- An **attacker** (or adversary) is any party deliberately trying to learn or change your traffic.

> [!question] Entry Prediction  
> A teammate says: "Every Ethernet frame has a CRC, every IPv4 header has a checksum, TCP and UDP have checksums, and TCP numbers every byte. So if an attacker on the path changed my data, the receiver would notice."
>
> Commit before reading on: is the claim true or false? If false, what single fact about these mechanisms would you point to?

> [!check]- Answer & Why  
> **False.** None of these mechanisms contains a secret. They are public recipes that anyone can recompute, and they were designed against random accidents, not against someone who chooses the change. The rest of the unit makes this precise.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1 (Concrete): Priya at the café

Priya sits in a café on the open (no-password) Wi-Fi and sends her bank a request as plain HTTP, meaning readable text with no protection. The request says `SEND 100` to her friend Sam. Three other people matter:

- **Dev** sits two tables away and runs a packet capture. He only *watches*. He sends nothing.
- **Mallory** has set up a fake access point with the café's network name. Priya's laptop joined it. Mallory relays Priya's traffic to the real internet, and could edit it on the way.
- **An engineer at a transit network** runs a router that Priya's packets cross. She isn't malicious, but her router holds a full copy of every packet it forwards.

**Optional hands-on.** You can see the "Dev" view on your own machine. Linux and macOS are shown. On macOS, use `lo0` instead of `lo`.

1. Terminal 1: `python3 -m http.server 8000`
2. Terminal 2: `sudo tcpdump -i lo -A -s0 'tcp port 8000'`
3. Terminal 3: `curl http://localhost:8000/`

> [!question] Predict  
> What will the `-A` output (packet contents as ASCII) show in Terminal 2?

> [!check]- Answer & Why  
> You will see the request line (`GET / HTTP/1.1`), the headers, and the HTML of the directory listing, all as readable text. Plain HTTP puts the application bytes straight into the TCP payload. Anyone at a capture point reads them. This is "capture point determines what you can see," used by an attacker.

#### Stage 2 (Representational): the path and where it can be reached

```mermaid
flowchart LR
  A["Laptop (endpoint)"] -->|"1 radio link"| B["Wi-Fi access point"]
  B -->|"2 local network"| C["Home router + NAT"]
  C -->|"3 access link to ISP"| D["ISP routers"]
  D -->|"4 transit routers"| E["Other networks"]
  E -->|"5 routing decides this path"| F["Server network"]
  F --> G["Server (endpoint)"]
  A -.->|"6 DNS lookup (separate packets)"| H["DNS resolver"]
```

| # | Position | Who can **observe** | Who can **alter** | Why (from earlier chapters) |
| --- | --- | --- | --- | --- |
| 1 | Wi-Fi radio | Anyone in range with a listening radio | Anyone who injects frames, or runs a fake AP with the same SSID | Radio is a shared medium; association is by network name |
| 2 | Local network | A neighbor, mostly only broadcasts and flooded frames | A neighbor who sends *lying ARP replies* so your frames come to them, or who overflows the MAC table so the switch floods | ARP accepts replies; switches flood unknown destinations |
| 3 | Home router, ISP link | Whoever controls the device (owner, provider, malware) | Same party | Store-and-forward: the whole packet sits in memory |
| 4 | Every transit router | The operator of that network, or anyone tapping its cable | Same | Same, once per hop |
| 5 | Routing system | A network that falsely announces your destination's prefix | Same, since traffic now detours through it | Hijacks and leaks |
| 6 | DNS | The resolver's operator; anyone on path (UDP 53 is readable) | Anyone who races a forged answer | Classic DNS carries no proof of origin |

The two endpoints are the exception. If the laptop or the server itself is compromised, the attacker *is* an endpoint, and path protections cannot help.

#### Stage 3 (Abstract): two attackers, three properties

We name two attacker types by what they do to a packet:

- A **passive eavesdropper** only reads copies. The endpoints cannot tell it exists.
- An **active attacker** may also change, insert, delete, or redirect packets. When it sits in the path and relays traffic between two parties who think they talk directly, it is a **man-in-the-middle (MITM)**.

We name three properties by what they promise:

| Property | Promise | Attacker it answers |
| --- | --- | --- |
| **Confidentiality** | Only the intended endpoints can read the content | Passive eavesdropper (and the *reading* half of a MITM) |
| **Integrity** | The receiver can detect that content was changed in transit | Tampering by an active attacker |
| **Authenticity** | The receiver can tell who it is really talking to (or who really sent this) | Impersonation by an active attacker |

**Invariant rule.** A MITM is not a fourth property. It is a *position* reachable through any of the spots 1 to 6, and from that position the attacker can read, change, and pretend. So all three properties are needed together. Each one alone leaves a gap.

> [!question] Checkpoint  
> Dev only captures. Mallory edits `100` to `900` on the fly. A fake DNS answer sends Priya to a perfect copy of the bank's site. Match each to one property and say passive or active.

> [!check]- Answer & Why  
> Dev is passive and is stopped by confidentiality. Mallory's edit is active tampering and is caught by integrity. The fake site is active impersonation and is stopped by authenticity. The impersonator changes no packets in transit. It simply *is* the other end, so integrity cannot expose it.

---

### First-Principles Mechanism & Misconceptions

#### Why the earlier checks cannot be repurposed

Checks like CRC (ch03.it03) and the IP/TCP/UDP checksums answer one question: "does this data still match the check value computed from it?" Three facts defeat them as security:

1. **They model noise, not choice.** A random bit flip is unlikely to leave the check value unchanged. An attacker picks the new content *and then* the matching check value.
2. **There is no secret input.** The recipe is published, so recomputing it costs the attacker exactly what it costs the sender.
3. **Honest devices rewrite them.** Each hop builds a fresh frame with a fresh frame check sequence (FCS). A router decrements TTL and recomputes the IPv4 header checksum (ch05.it02). So a valid check can only mean "consistent right now." It cannot mean "unchanged since the sender."

TCP's sequence and acknowledgment numbers sit in plaintext headers. They guard against *confusion* (duplicates, reordering), not against someone who can read them and craft a matching segment. This is how an injected RST works.

#### Misconception 1: "Checksums and CRCs protect against an attacker"

> [!question] Predict  
> Mallory wants to change `100` to `900` and have the receiver accept it. The check value has no secret in it. What does Mallory need to know?

> [!check]- Answer & Why  
> Only the public recipe. Mallory changes the data, recomputes the check value, and replaces the old one. The receiver's verification passes because the recipe is the same on both sides.

**Refute (worked example).** We use a toy check: add all byte values, keep the remainder mod 256. CRC and the Internet checksum use different recipes (a polynomial remainder, a one's-complement sum) but share the key property: public recipe, no secret.

1. **Message** `SEND 100` as ASCII values: S=83, E=69, N=78, D=68, space=32, `1`=49, `0`=48, `0`=48.
2. **Sender sums:** 83+69+78+68+32+49+48+48 = 475.
3. **Sender reduces:** $475 \bmod 256 = 475 - 256 = 219$. It transmits the message plus the check byte 219.
4. **Mallory changes** the first `1` (49) to `9` (57). The sum rises by 8: 483. The new check is $483 - 256 = 227$. Mallory replaces 219 with 227.
5. **Receiver recomputes** over `SEND 900`: 483, so 227. It compares with the received 227, finds a match, and accepts.

*Causal point:* the check was never tied to *who* computed it. Against accidents the toy still works. A single flipped bit changes the sum by $\pm 2^i$ with $0 \le i \le 7$, which is never a multiple of 256, so it is always caught.

**Repair.** CRC and checksums answer "was there an accident?" Integrity against an attacker needs a check that the attacker *cannot recompute*. We don't yet have the tools to build that. Later units supply them.

#### Misconception 2: "Encryption alone prevents tampering and impersonation"

Here "encryption" means scrambling the bytes so a watcher cannot read them. How it is built comes next unit. Today we only ask what it *promises*.

> [!question] Predict  
> Suppose Priya's traffic is scrambled so Mallory cannot read it. Name two harmful things Mallory could still do.

> [!check]- Answer & Why  
> (1) Change the scrambled bytes and hope, or guess, that the receiver gets something useful to Mallory. (2) Sit in the middle and relay, if Priya cannot tell whether the party she is scrambling *to* is the bank or Mallory. (Also: Mallory still sees who talked to whom, how many bytes, and when. Routers need readable headers to forward.)

**Refute (faded example).** Toy scrambling uses XOR with a secret byte $k = \texttt{0x5A}$ that Mallory does not know (reversible mixing, ch01 concepts: $a \oplus k \oplus k = a$).

1. **Plain byte** `1` = `0x31`.
2. **Sender scrambles:** $\texttt{0x31} \oplus \texttt{0x5A} = \texttt{0x6B}$.
3. **Mallory's goal:** turn `1` into `9` (`0x39`). The difference pattern is $\texttt{0x31} \oplus \texttt{0x39} = \texttt{0x08}$. Mallory only needs to guess that a `1` sits at this position.
4. **Mallory XORs the scrambled byte with `0x08`:** $\texttt{0x6B} \oplus \texttt{0x08} = \;?$
5. **Receiver unscrambles:** $? \oplus \texttt{0x5A} = \;?$

> [!question] Complete steps 4 and 5  
> Fill in both values and say what the receiver sees.

> [!check]- Answer & Why  
> Step 4: $\texttt{0x6B} \oplus \texttt{0x08} = \texttt{0x63}$. Step 5: $\texttt{0x63} \oplus \texttt{0x5A} = \texttt{0x39}$, which is `9`. The receiver reads `900`. Mallory never learned $k$. XOR changes the same bit positions on both sides, so Mallory's edit passes straight through the unscrambling.

**Repair.** This is a toy. The general lesson is about the *contract*: "only the intended party can read it" says nothing about "and it arrives unchanged," nor "and it came from the party you think." Integrity and authenticity must be promised separately. Real designs add them deliberately.

#### Boundary conditions

- **Endpoint compromise** is outside these three properties.
- **Availability** (an attacker dropping or flooding packets) is a separate concern. TCP cannot fix it either.
- **Readable headers.** Content can be hidden, but routers still need addresses and ports, so who talked to whom, when, and how much stays visible.
- **Passive attacks leave no trace** for the endpoints to notice.

---

### Contrasting Cases

|  | **A. Café eavesdropper** | **B. Fake-AP editor** | **C. Forged-DNS fake site** | **Non-example: line noise** |
| --- | --- | --- | --- | --- |
| Position | Spot 1 | Spots 1 and 2 | Spot 6 | Anywhere on the cable |
| Passive or active | Passive | Active | Active | Neither (no adversary) |
| Reads content? | Yes | Yes | Yes (Priya sends it to them) | No |
| Changes packets? | No | Yes (`100` to `900`) | No, it *is* the server | Randomly, by accident |
| Defeated by | Confidentiality | Integrity | Authenticity | Existing CRC and checksums |
| Do CRC, checksum, TCP numbers help? | No | No (recomputable) | No (all packets are well formed) | **Yes**, this is what they are for |

**What varies, what stays.** A, B, and C differ in position and capability, yet none is stopped by the checks from earlier chapters. The non-example shows what those checks *are* for. Calling line noise an "integrity attack" mislabels an accident as an adversary. A denial-of-service flood is another non-example: harmful, but none of the three properties addresses it.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, give three reasons a valid CRC or checksum does not show that no attacker touched a packet.

> [!check]- Answer & Why  
> (1) They are designed for random accidents, while an attacker chooses the change. (2) The recipe is public and has no secret input, so the attacker recomputes it. (3) Honest hops rewrite FCS and header checksums, so a valid value only means "consistent now." Together these mean the checks carry no information about *who* produced the data.

> [!question] 2. Discrimination  
> Name the missing property (and passive or active) in each:  
> (a) A coworker on the same open Wi-Fi reads your chat messages from a capture.  
> (b) Hotel Wi-Fi inserts an ad banner into a plain web page you load.  
> (c) A forged DNS answer sends you to a flawless fake login page.  
> (d) A memory fault in a router flips one payload bit.

> [!check]- Answer & Why  
> (a) Confidentiality; passive. (b) Integrity; active, on-path rewriting. Whether the editor is "malicious" doesn't change the property, only that content changed. (c) Authenticity; active impersonation. Every packet is internally consistent. (d) None: an accident, already covered by the CRC and checksums.

> [!question] 3. Novel transfer  
> A company says: "Our app scrambles every message, so we don't worry about who runs the routers between us and the server." Describe one attack still possible even if the scrambling hides content perfectly, and name the property missing.

> [!check]- Answer & Why  
> Option 1: an on-path attacker flips bits or edits the scrambled bytes, as in the XOR toy, so integrity is missing. Option 2: the client cannot tell whether it is scrambling *to* the real server or to an attacker relaying traffic, so authenticity is missing. Option 3: addresses, ports, sizes, and timing remain visible. Any one suffices.

> [!question] 4. Spiral link (ch03.it03, ch05.it02)  
> A router decrements TTL and updates the IPv4 header checksum. Each hop also writes a new frame with a new FCS. Why does this make the header checksum useless for detecting a malicious rewrite?

> [!check]- Answer & Why  
> The checksum is *meant* to be recomputed by every legitimate hop, so a changed header with a freshly valid checksum is normal. The receiver cannot separate an honest TTL update from an attacker's edit by checking validity. The same holds for the FCS: it is regenerated per link and covers only that one hop.

---

### Retention Anchors

**Primitives**

- **Threat model** = who, what they can do, what we protect.
- **Passive** = reads copies. **Active** = also changes, inserts, drops, or redirects. **MITM** = an active attacker positioned between two endpoints.
- **Confidentiality** = only the intended parties read it. **Integrity** = changes are detectable. **Authenticity** = you know who you're talking to.

**Causal edges**

- Store-and-forward gives every hop a full copy, so any hop's controller can read and alter.
- Observation points are spots 1 to 6 on the path: radio, LAN, router, transit, routing, DNS.
- CRC, checksums, and TCP numbers use public recipes with no secret, so an attacker recomputes them.
- Honest hops rewrite FCS and checksums, so "valid" means "consistent now."
- A MITM combines reading, changing, and impersonating, so all three properties are needed together.

**Refuted misconceptions**

- ✗ "Checksums and CRCs protect against an attacker." They detect accidents only.
- ✗ "Encryption alone prevents tampering and impersonation." It promises hiding content, nothing more.

**Next:** ch12.it02 begins building confidentiality, with symmetric encryption and authenticated encryption.
