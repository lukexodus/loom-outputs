## Names, addresses, ports, and routes: what identifies what

### Advance Organizer

In the previous unit you saw that each layer wraps the data from the layer above in its own header (**encapsulation**). Each of those headers has fields, and most of those fields exist to answer one question: *who or what is this for?* Different layers answer it with different kinds of identifiers.

This unit sorts those identifiers into four **scopes**. A scope is the region within which an identifier is meaningful.

| Identifier | Scope (where it means something) | Looks like |
| --- | --- | --- |
| Hostname (name) | Human-facing, worldwide | `example.com` |
| IP address | The internet (the whole connected set of networks) | `198.51.100.7` |
| MAC address | One link only (one cable, one Wi-Fi network) | `00:00:5e:00:53:01` |
| Port | One machine (which program) | `443` |

A **name** says *what* you want, an **address** says *where* it is, and a **route** says *how to get there from here*. Because a human supplies only the name, something must translate it into the other identifiers. The three translators are DNS, ARP, and the operating system. This unit explains who maps what.

The addresses below come from ranges reserved for documentation. They are illustrative, not real hosts.

> [!question] Entry Prediction  
> You type `example.com` into a browser. The network cards, the routers, and the web server program each need *something* to act on. Without looking ahead, predict: **(a)** how many different kinds of identifier are involved, and **(b)** whether the name `example.com` itself is what the network card uses to deliver the bytes.
>
> > [!check]- Answer & Why  
> > At least four kinds are involved: a name, an IP address, a MAC address, and a port number. The network card never uses the name. A card only understands the fixed-width binary identifier of its own link, which is a MAC address. The name is for humans and must be translated into numbers before any header can carry a destination.

### Intuition to Formalism (Concreteness Fading)

**Concrete: sending a paper letter.** You want to send a letter to "Dana at the Acme office."

- "Dana at Acme" is a **name**. It is easy for you to remember, but the postal system cannot deliver it.
- You look it up and get "12 Elm Street, Springfield." That is an **address**, and it says *where*.
- The post office decides which truck, plane, or sorting center comes next. That is the **route**, and it says *how to get there from here*.
- The letter is marked "Attn: Dana, Room 4." That is the equivalent of a **port**: it selects one recipient *inside* the building.
- The truck driver only knows the next depot's loading dock. That is the equivalent of a **MAC address**: a local, short-range target.

**Representational: the same idea as header fields.** Recall that each layer prepends its own header.

```plaintext
[ link header: dest MAC ][ IP header: dest IP ][ transport header: dest port ][ application data ]
   scope: one link          scope: internet        scope: one machine           (the name may appear here)
```

Each header names its destination in the vocabulary of its own scope.

**Abstract rule.** An identifier is only meaningful *inside its scope*. A MAC means something on one link. An IP means something on the internet. A port means something on one machine. A name means something to people, and software must translate it before delivery. Translation between scopes is done by dedicated mechanisms, not by the identifiers themselves.

### First-Principles Mechanism & Misconceptions

**Why separate identifiers at all?** Each layer solves a different problem. The link layer must pick one device out of the few on a cable, so a short flat identifier is enough. The internet layer must find a location among billions of devices, so its identifier is structured by where it sits in the topology. The transport layer must pick one program out of the many on a machine. The name layer exists only because people cannot memorize numbers.

**Who maps between them?**

| Translation | Mechanism | Question it answers |
| --- | --- | --- |
| name → IP address | **DNS** (Domain Name System): a distributed lookup service | "What is the address for this name?" |
| IP address → MAC address | **ARP** (Address Resolution Protocol, used with IPv4): asks on the local link | "Which device on *this link* owns this IP?" |
| port → process | The **operating system** (kernel): keeps a table of which program holds which port | "Which running program gets these bytes?" |

IPv6 uses a similar mechanism called Neighbor Discovery in place of ARP.

```mermaid
flowchart LR
  N["Hostname: example.com"] -->|"DNS"| I["IP address: 198.51.100.7"]
  I -->|"ARP, on the local link only"| M["MAC of a neighbor on my link"]
  P["Port: 443"] -->|"OS socket table"| S["Server process"]
```

**Misconception 1 (Predict → Refute → Repair).**

> [!question] Predict  
> Your laptop is on home Wi-Fi with IP `192.0.2.10`. You carry it to a café and reconnect. Is the IP address still `192.0.2.10`?
>
> > [!check]- Answer & Why  
> > No. The café's network hands the laptop a different address. **Refute:** an IP address does not name the machine. It names an **interface** (one network connection point, such as a Wi-Fi adapter) *at a particular place in the topology*. **Repair:** think of an IP as "street address," not "person." Move to a new street and you get a new one. A machine with two interfaces has two IPs.

**Misconception 2.**

> [!question] Predict  
> Your laptop sends a request to a server thousands of kilometres away. Is the *server's* MAC address the destination MAC in the frame your laptop builds?
>
> > [!check]- Answer & Why  
> > No. **Refute:** ARP can only ask questions on your own link, so your laptop has no way to learn a distant server's MAC. A MAC is meaningful only on one link and is not an internet-wide identifier. **Repair:** the destination MAC in your frame names a *neighbor on your own link*. The IP address in the packet names the far destination. Exactly what happens after that neighbor receives the frame is the subject of later units.

A MAC is usually assigned at manufacture, but software can change it. Many phones deliberately randomize it per Wi-Fi network for privacy. This is another reason it is not a permanent identity of the machine.

### Worked Example: what a browser needs

Task: your browser wants `https://example.com`. List each identifier the layers need and who supplies it. Illustrative values: your laptop is `192.0.2.10`, the server is `198.51.100.7`, and a neighbor on your link is `192.0.2.1`.

1. **Application layer knows only a name.** It has `example.com`. Neither IP nor link headers can carry a name, so a translation is required.
2. **Name → IP (DNS).** The OS asks a DNS server and gets back `198.51.100.7`. Now the IP header's destination field can be filled.
3. **Port from convention.** The scheme `https` conventionally uses port **443**. The destination port is therefore 443, and the OS also picks an unused local source port, say 51724, so replies can find this browser.
4. **IP → MAC (ARP).** The link header needs a MAC. `198.51.100.7` is not on your link, so ARP is asked about a *neighbor on your link*, such as `192.0.2.1`, and answers with its MAC `00:00:5e:00:53:01`. (Which neighbor to choose is the *route* decision, covered in detail later.)
5. **Port → process (OS, at the server).** When the bytes arrive, the server's OS looks up port 443 and hands them to the program that registered for it.

You can check these on a Linux terminal (output is illustrative):

```
$ dig +short example.com
198.51.100.7
$ ip neigh
192.0.2.1 dev wlan0 lladdr 00:00:5e:00:53:01 REACHABLE
$ ss -tnp
ESTAB  192.0.2.10:51724  198.51.100.7:443  users:(("firefox",pid=2210,fd=47))
```

Each command exposes one translation: `dig` shows DNS, `ip neigh` shows the ARP results, and `ss` shows the OS's port table with the process attached.

**Byte-level view (spiral link: byte order).** All of these identifiers are multi-byte integers. Header fields use **network byte order** (big-endian).

| Value | Width | Bytes on the wire |
| --- | --- | --- |
| Port 443 = $0\text{x}01\text{BB} = 1\times256+187$ | 2 bytes | `01 BB` |
| IP `192.0.2.10` | 4 bytes | `C0 00 02 0A` |
| MAC `00:00:5e:00:53:01` | 6 bytes | `00 00 5E 00 53 01` |

> [!question] Faded Example  
> Now you do it. Your laptop wants to open `https://files.example.org` and the DNS answer is `198.51.100.9`. Without running anything, list which of the three translators (DNS, ARP, OS) are used **on your laptop**, and what each produces.
>
> > [!check]- Answer & Why  
> > DNS turns `files.example.org` into `198.51.100.9`. ARP turns the IP of a neighbor on your own link into a MAC for the link header. The OS chooses a free local source port and tracks which program owns it. The server's OS does the port-to-process step on its side. ARP is *never* asked about `198.51.100.9` itself, because that is not on your link.

### Contrasting Cases

| Case | What stays the same | What differs | Lesson |
| --- | --- | --- | --- |
| **A.** Laptop moves from home Wi-Fi to café | MAC (usually), the hostname you type | IP address | The IP depends on *where you attach*, not which machine you are. |
| **B.** One server with two network interfaces | One machine, one hostname | Two IPs, two MACs | Addresses identify interfaces, not machines. A name can map to several IPs. |
| **C.** One machine runs a web server and an SSH server | One IP, one MAC | Ports 443 and 22 | Ports select the program inside the machine. |
| **Non-example:** using a MAC like `00:00:5e:00:53:01` to find a server across the internet |  |  | **This fails.** A MAC has meaning only on a single link, so it cannot locate anything beyond that link. |

### Exit Check (Unassisted Production)

> [!question] Mechanism recall  
> Name the translator and the direction of translation for each: (a) `example.com` → `198.51.100.7`; (b) `192.0.2.1` → `00:00:5e:00:53:01`; (c) port 443 → a running program.
>
> > [!check]- Answer & Why  
> > (a) DNS, name to IP. (b) ARP, IP to MAC, answered on the local link. (c) The operating system, port to process via its table of open sockets. Each translator works within its own scope, so none of them can do another's job.

> [!question] Discrimination  
> Label the scope of each value (link, internet, machine, or human): `51724`, `00:00:5e:00:53:01`, `198.51.100.7`, `files.example.org`.
>
> > [!check]- Answer & Why  
> > `51724` is a port (machine scope). `00:00:5e:00:53:01` is a MAC (link scope). `198.51.100.7` is an IP (internet scope). `files.example.org` is a hostname (human scope). A useful test is width and format: 2 bytes is a port, 6 bytes is a MAC, 4 bytes (IPv4) is an IP, and text is a name.

> [!question] Novel transfer  
> You open two browser tabs to the same site at the same time. `ss -tn` shows two connections from your laptop to `198.51.100.7:443`. What must differ between them, and why does this show that ports identify programs' connections, not just programs?
>
> > [!check]- Answer & Why  
> > The local source port must differ (for example 51724 and 51730). Both connections share the same source IP, destination IP, and destination port, so the source port is the only thing the OS can use to tell the two replies apart and route each to the correct tab's socket.

> [!question] Spiral link: byte order  
> Port 443 is sent as `01 BB`. A buggy program on a little-endian machine reads those two bytes as a little-endian integer instead of converting from network byte order. What port number does it see, and why?
>
> > [!check]- Answer & Why  
> > It reads `BB 01` as $0\text{x}BB01 = 187\times256+1 = 47873$. Little-endian puts the *first* byte in the *least* significant position, which reverses the intended meaning. Network byte order is big-endian, so receivers must convert (the host/network conversion functions) before using multi-byte fields.

### Retention Anchors

- **Four scopes:** name (human), IP (internet), MAC (one link), port (one machine).
- **Name = what, address = where, route = how to get there from here.**
- **Three translators:** DNS (name → IP), ARP (IP → MAC, local link only), OS (port → process).
- **Causal edge:** every header names its destination in its *own scope's* vocabulary, so translation must happen before a header can be filled in.
- **Refuted:** an IP does *not* permanently identify a machine. It names an interface at a place in the topology.
- **Refuted:** a MAC is *not* used across the internet. It has meaning only on one link.
