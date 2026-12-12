## Chapter 4 Synthesis: IPv4 Addressing and Subnetting

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["IPv4 address = one 32-bit integer"] --> B["Written as 4 octets (dotted decimal)"]
    A --> C["Leading bits = network, trailing bits = host"]
    C --> D["Prefix /n says where the cut falls"]
    D --> E["Mask = n ones, then 32 - n zeros"]
    E --> F["Address AND mask = network address"]
    D --> G["Block size = 2^(32 - n)"]
    F --> H["Host bits all 1 = broadcast address"]
    F --> I{"Same network address?"}
    I -->|"Yes"| J["Deliver directly on the local link"]
    I -->|"No"| K["Send to a router"]
    G --> L["Size a subnet for H hosts"]
    G --> M["Split a block into smaller subnets"]
    F --> N["Merge blocks into one summary"]
    N --> O["Routers keep shorter lists"]
    D --> P["Special ranges are prefixes with a set scope"]
    P --> Q["Host, link, organization, carrier, internet"]
```

**Reading the map:** almost every task in this chapter is the same move. Decide where the cut falls, then look at the bits on each side of it.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure mode if mixed up |
| --- | --- | --- | --- |
| **A:** IP address / **B:** MAC address | You need to reach a destination across networks | You need to identify an interface on the local link | Expecting a MAC's vendor bits to tell you a location |
| **A:** Prefix length `/n` / **B:** Host count | Saying how many bits are network bits | Saying how many devices fit: usually $2^{32-n} - 2$ | Reading `/26` as 26 hosts (it has 62) |
| **A:** Network address / **B:** Broadcast address | Naming the block (host bits all `0`) | Addressing every host in the block (host bits all `1`) | Assigning either one to a device |
| **A:** Splitting / **B:** Aggregating | You need more, smaller networks (`n` goes up) | You need fewer route entries (`n` goes down) | Writing a summary that covers addresses you don't have |
| **A:** Adjacent blocks / **B:** Mergeable blocks | Their number ranges touch | They also share the same shorter-prefix network address | Merging blocks that straddle a boundary |
| **A:** Private (RFC 1918) / **B:** Public | Addressing hosts inside an organization | The address must be reachable from the whole internet | Expecting a private address to work from outside without NAT |
| **A:** `169.254/16` / **B:** RFC 1918 | The host gave itself an address because none was offered | An address was deliberately planned or handed out | Treating `169.254.x.x` as a working LAN setup |
| **A:** `100.64/10` / **B:** RFC 1918 | A carrier numbers the link to its customers | You number your own network | Thinking a `100.64.x.x` WAN address is public |
| **A:** `127.0.0.1` / **B:** `0.0.0.0` (listening) | Only programs on this machine should connect | Connections on any of the machine's IPv4 addresses are wanted | A service that works locally and is unreachable for everyone else |
| **A:** Broadcast / **B:** Multicast | Every host on the subnet should receive it | Only hosts that joined the group should receive it | Treating a `224.x` to `239.x` address as a single host |

### Interleaved Practice Set

Try each one on paper before opening the answer.

> [!question] Problem 1: The printer next door  
> A laptop is configured as `192.168.10.61/26`. A printer on the desk beside it is `192.168.10.70/26`.
>
> 1. Can the laptop deliver to the printer directly, or must it go through a router?
> 2. What is the largest prefix number `/n` that would put both in one subnet?

> [!check]- Answer & Why  
> **1. Through a router.** `/26` puts the split inside the last octet, with mask value `192` (`11000000`).
>
> - `61` = `00111101`, AND `11000000` = `0`. The network is `192.168.10.0/26` (broadcast `.63`).
> - `70` = `01000110`, AND `11000000` = `64`. The network is `192.168.10.64/26` (broadcast `.127`).
>
> The network addresses differ, so the subnets differ. Sitting on neighboring desks makes no difference.
>
> **2. `/25`.** The mask value becomes `128`, and both `61 AND 128` and `70 AND 128` equal `0`. Both fall in `192.168.10.0/25`.
>
> **Trap:** the first three octets match, but that only settles the question if the prefix is `/24` or a smaller number.

> [!question] Problem 2: Four floors  
> You are given `172.20.8.0/22` for a building with four floors. Each floor needs its own subnet for up to 200 devices.
>
> 1. Is this block private or public?
> 2. What prefix does each floor get, and what are the four network addresses?
> 3. Is `172.20.9.255` a usable host address before the split? After it?

> [!check]- Answer & Why  
> **1. Private.** It lies inside `172.16.0.0/12`, which runs from `172.16.0.0` to `172.31.255.255`.
>
> **2. `/24` for each floor.** The smallest $h$ with $2^h - 2 \ge 200$ is $8$, so $n = 32 - 8 = 24$. Splitting `/22` into `/24` gives $2^{24-22} = 4$ subnets:  
> `172.20.8.0/24`, `172.20.9.0/24`, `172.20.10.0/24`, `172.20.11.0/24`
>
> **3. Before: yes. After: no.** In the `/22`, the block runs from `172.20.8.0` to `172.20.11.255`, so `172.20.9.255` sits in the middle. After the split, it is the broadcast address of `172.20.9.0/24`.
>
> **Why:** whether an address is reserved depends on the prefix, not on how the number looks.

> [!question] Problem 3: The port forward that does nothing  
> Your home router reports its WAN address in binary:  
> `01100100.01001000.00001100.00000001`  
> You set up port forwarding on the router, but friends on the internet still cannot reach your game server. Why?

> [!check]- Answer & Why  
> **Convert octet by octet:** the address is `100.72.12.1`.
>
> **Test it against `100.64.0.0/10`:** the split is in the second octet, with mask value `192`. `72 AND 192 = 64`, so the address is inside the carrier range.
>
> **Conclusion:** your provider runs its own NAT above your router. Your port forward handles only your router's layer, and incoming connections from the internet are not passed through the carrier's NAT to it.
>
> **What to do:** ask the provider for a public IPv4 address, or use a relay or tunnel service that your server connects out to.

> [!question] Problem 4: Tidying the route list  
> A router reaches `10.4.2.0/24`, `10.4.3.0/24`, and `10.4.4.0/24` through the same neighbor. A colleague proposes replacing all three with one entry. What is the smallest accurate list of entries?

> [!check]- Answer & Why  
> **Two entries: `10.4.2.0/23` and `10.4.4.0/24`.**
>
> - `.2` and `.3`: with the `/23` mask (third octet `254`), both give `2`. They merge.
> - `.3` and `.4`: they give `2` and `4`. They are adjacent but cannot merge as a pair.
>
> **Why not one entry?** The smallest single block holding all three is `10.4.0.0/21`, which covers `10.4.0.0` to `10.4.7.255`. That is eight `/24`s when you only have three, so the router would claim to reach five networks it may not have.

### Novel Transfer Challenge

> [!question] Two offices, one tunnel  
> Two small offices are joined by a VPN (an encrypted tunnel between their routers). Both were set up with default settings and use `192.168.1.0/24`.
>
> A laptop in Office A (`192.168.1.20`) tries to open a web app on a server in Office B (`192.168.1.50`). It fails.
>
> 1. Explain the failure using the laptop's own decision process.
> 2. Choose a new `/24` for Office B so that a head-office router, reaching both offices through the same path, can list them as **one** entry.
> 3. After renumbering, the laptop can reach the server machine, but the web app still refuses connections. On the server itself, `http://127.0.0.1:8080` works. What is wrong?

> [!check]- Answer & Why  
> **1. The laptop never sends the traffic to its router.** It ANDs both addresses with `/24` and gets `192.168.1.0` each time. It concludes that the server is local and tries to deliver directly. The tunnel is never used. The attempt either gets no answer or, worse, reaches a different device in Office A that happens to use `.50`.
>
> Private addresses can be reused by separate organizations or sites **while they stay separate**. Once you connect them, their blocks must not overlap.
>
> **2. `192.168.0.0/24`.** With the `/23` mask, third octets `0` and `1` both give `0`, so the two offices summarize to `192.168.0.0/23`. The size checks out: $256 + 256 = 512 = 2^9$.
>
> `192.168.2.0/24` would fix the overlap but would not merge with `192.168.1.0/24`, because `1 AND 254 = 0` while `2 AND 254 = 2`.
>
> **3. The app is listening only on `127.0.0.1`.** Traffic to that address never leaves the host, and other machines cannot connect to a loopback-only listener. Configure the app to listen on the server's new address, or on `0.0.0.0` for all its IPv4 addresses. If you use `0.0.0.0`, check that the firewall allows only the access you intend.
>
> **The lesson:** troubleshoot in layers. First ask whether the addressing sends the packet the right way, then ask whether anything is listening where it arrives.
