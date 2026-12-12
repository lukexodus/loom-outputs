## Special-purpose and private address space

### Advance Organizer

You already know that a prefix such as `10.0.0.0/8` names a block of addresses, and that ANDing an address with the mask gives its network address. This unit adds one more question to ask of any address: **how far is it meant to travel?** An address is only useful if the sender and receiver agree on what it identifies. Some blocks are deliberately set aside so that they identify things only within a limited **scope**, meaning the region in which the address is meaningful and unique.

This extends the identifier scopes from Chapter 1. A MAC address is unique on one link, a port is unique within one host, and a public IP address is unique on the whole internet. The blocks below fill in the middle: addresses that are unique only *inside* a host, a link, an organization, or a carrier.

> [!question] Entry Prediction  
> **(a)** Using hosts $= 2^{32-n}$, how many addresses are in `10.0.0.0/8`, `172.16.0.0/12`, and `192.168.0.0/16`?  
> **(b)** A laptop joins your Wi-Fi and its address reads `169.254.37.8`. You did not type that address. Guess what happened, and whether the cable (or radio) is bad.
>
> > [!check]- Answer & Why  
> > **(a)** $2^{24} = 16{,}777{,}216$; $2^{20} = 1{,}048{,}576$; $2^{16} = 65{,}536$. A shorter prefix leaves more host bits, so the same rule you used for subnet sizing also tells you how much room each reserved block gives an organization.  
> > **(b)** The laptop asked for an address and nobody answered, so it gave itself one from a block reserved for exactly this situation. A bad cable is *not* the likely cause: the laptop could only ask for an address because the link was up. The rest of this unit explains why.

---

### Chunked Structure & Dual Coding

Three groups follow, each with at most four chunks. Read the diagram first. Each scope contains the one before it.

```mermaid
flowchart LR
  H["This host only<br/>127.0.0.0/8 loopback"] --> L["This link only<br/>169.254.0.0/16 link-local"]
  L --> O["One organization<br/>10/8, 172.16/12, 192.168/16"]
  O --> C["One carrier network<br/>100.64.0.0/10 shared space"]
  C --> G["Whole internet<br/>public routable addresses"]
```

(Multicast `224.0.0.0/4` is not a wider scope. It is a different *kind* of address, covered in Group C.)

#### Group A: Reusable-by-anyone address space (concept 1)

| Block | Size | Scope | Defined by |
| --- | --- | --- | --- |
| `10.0.0.0/8` | $2^{24}$ | Inside one organization | RFC 1918 |
| `172.16.0.0/12` (172.16.0.0 to 172.31.255.255) | $2^{20}$ | Inside one organization | RFC 1918 |
| `192.168.0.0/16` | $2^{16}$ | Inside one organization (home and small office) | RFC 1918 |
| `100.64.0.0/10` | $2^{22}$ | Inside one *carrier's* network | RFC 6598 |

**What "private" means.** Anyone may use these addresses without asking a registry. The price is that the global internet carries no routes to them. Two companies can both run `10.0.0.0/8` internally, and neither conflicts with the other, because neither is visible outside.

**Refuting a misconception: "private addresses cannot communicate, even inside the same organization."** They communicate freely. Inside the organization, hosts and routers know how to reach `10.x.x.x`, and `10.1.2.3` and `10.9.8.7` exchange packets exactly like any other pair. The limit applies only at the organization's *border*. A packet that leaves with a private source address would reach a public internet router with no path back to that source, so the reply could never return.

The usual fix is **NAT** (network address translation). A device at the border rewrites the private source address into a public one on the way out and reverses the rewrite on the way back. You will study NAT in later chapters. For now, note only that it exists *because* private addresses are not reachable from outside.

**Why a separate block for carriers?** Home routers already use `192.168.x.x` on the inside. If an internet provider (ISP) also used RFC 1918 space between its own devices and your router, the two could overlap and clash. `100.64.0.0/10` was reserved as **shared address space** for carrier-grade NAT, where the *provider* runs a large NAT for many customers at once. It is neither public nor your private space.

---

#### Worked Example: is `172.31.255.9` private? What about `172.32.0.1`?

1. **Write the block.** `172.16.0.0/12` has 12 prefix bits. The first octet uses 8, and the second octet uses the remaining 4, so its mask bits are `11110000` = 240. The mask is `255.240.0.0`.
2. **AND the second octet of the first address.** $31 = 00011111$, and $00011111 \;\text{AND}\; 11110000 = 00010000 = 16$. The first octet is 172, so the network address is `172.16.0.0`. That equals the RFC 1918 block, so **private**.
3. **Repeat for the second address.** $32 = 00100000$, and $00100000 \;\text{AND}\; 11110000 = 00100000 = 32$. The network address is `172.32.0.0`, which is not `172.16.0.0`. It is **outside** the block, so a public address.

*Rationale:* this is the same-subnet test you already know. "Is this address private?" is simply "does it match a reserved network address under that block's mask?" The block ends at `172.31`, not at `172.255`, because the /12 spans only 16 second-octet values (16 to 31).

#### Faded Example 1

Is `100.100.5.5` in the shared carrier block `100.64.0.0/10`? Steps 1 and 2 are done for you: 10 prefix bits means the second-octet mask is `11000000` = 192, and $100 = 01100100$.

> [!question] Finish it: AND the second octet with 192 and decide.
>
> > [!check]- Answer & Why  
> > $01100100 \;\text{AND}\; 11000000 = 01000000 = 64$. The network address is `100.64.0.0`, so yes, it is shared carrier space. Not public, and not RFC 1918 either. The 10-bit prefix leaves 22 host bits ($2^{22}$ addresses), which is why the block covers second-octet values 64 through 127.

#### Faded Example 2

> [!question] Classify `100.128.0.1`. Set up the mask and the AND yourself.
>
> > [!check]- Answer & Why  
> > Mask for the second octet is 192 (`11000000`). $128 = 10000000$, and $10000000 \;\text{AND}\; 11000000 = 10000000 = 128$. The block's network address has second octet 64, not 128, so this address is **outside** `100.64.0.0/10` and is an ordinary public address. A quick look at "starts with 100." would have misled you; you have to check how many mask bits fall in the second octet.

---

#### Group B: Special addresses with a single, fixed meaning (concept 2)

| Block | Meaning | Where it is valid |
| --- | --- | --- |
| `0.0.0.0` (`0.0.0.0/8` reserved) | **Unspecified**: "no address / any address" | Never as a real destination. As a *source*, "I don't have an address yet." As a *listen* setting, "all my addresses." |
| `127.0.0.0/8` | **Loopback**: "this very host" | Inside this host only |
| `169.254.0.0/16` | **Link-local**: self-assigned when no address was given | This one link only |

**Loopback.** Send to `127.0.0.1` and the operating system hands the data straight back through the kernel. It never reaches a network card, a cable, or a switch. So a `127.x` address in a packet on the wire, or a service reachable at `127.0.0.1` but not at the machine's own LAN address, tells you something precise: the service is bound only to loopback, and *no other machine can ever reach it*.

**Link-local, and the cable misconception.** A host joining a network normally asks **DHCP** (a service that hands out addresses when a host connects) for an address. A host that has no address yet can't use a real source address, so it sends its request from `0.0.0.0`. If no DHCP answer arrives, the operating system picks an address at random from `169.254.0.0/16` and uses it only for talking to neighbors on the same link. Routers do not forward `169.254.x.x` traffic off the link.

**Refuting a misconception: "169.254.x.x means the cable is bad."** The reverse is the stronger inference. Evidence that DHCP was *attempted* generally means the host believed the link was up. What a `169.254` address actually reports is: **"I asked for an address and no usable answer arrived."** Candidates: the DHCP service is down or unreachable, the port is in the wrong VLAN, the host joined the wrong SSID, or the answer was lost. A discriminating test is to check link state and counters first. If the link is up and clean, stop blaming the cable and look at DHCP and VLAN membership.

---

#### Group C: Group delivery, and what "public" means (concept 3)

| Block | Meaning |
| --- | --- |
| `224.0.0.0/4` (224.0.0.0 to 239.255.255.255) | **Multicast**: the address names a *group*, not one host |
| `240.0.0.0/4` | Reserved for future use; not for ordinary hosts |
| Everything left over, outside every block above | **Public**: globally unique, announced to the whole internet |

**Multicast.** Its first four bits are `1110`, which is why the block is `/4`. A sender transmits once to a group address, and every host that has *opted in* to that group receives a copy. Hosts that did not join ignore it. Some multicast groups are used for discovery on just one link, and routers do not pass those on.

**"Public" versus "routable."** Careful: *routable* is not a property of an address alone. It means "some router, within this scope, carries traffic toward it." `10.4.4.4` is perfectly routable inside the organization. It is not *publicly* routable, because no internet router has a path to it. **Public** means unique worldwide *and* reachable from anywhere on the internet. This is the Chapter 1 distinction between name, address, and route, now with scope attached: an address can be valid and still have no route from where you are.

---

### Discriminative Contrast

| Confusable twins | How to tell them apart |
| --- | --- |
| `192.168.x.x` (RFC 1918) vs `169.254.x.x` (link-local) | Looks similar, means opposite things. `192.168` is a *deliberately configured* address that works across the organization's routers. `169.254` is *self-assigned after failure* and works only on one link. |
| `10.x.x.x` vs `100.64.0.0/10` | `10/8` is yours to use inside your organization. `100.64/10` is the *carrier's* shared space. If your router's WAN-side address is `100.x`, a provider NAT sits above you. |
| `127.0.0.1` vs your LAN address (say `192.168.1.20`) | Both reach "this machine" from the machine itself. Only the LAN address can be reached by *other* hosts. A service bound to `127.0.0.1` is invisible to them. |
| `0.0.0.0` as source vs as listen address | As a **source**: "I have no address yet." As a **listen** address: "accept on all my addresses." Same bits, opposite roles, so the context tells you which. |
| Private vs public | Private: reusable, unique only within one organization, not routed by the internet. Public: globally unique and reachable. |

> [!question] You run `ip addr` on a freshly plugged-in desktop and see this. What does each line tell you?
>
> 
>
```
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> ...
    inet 169.254.18.200/16 scope link
```
>
> > [!check]- Answer & Why  
> > `LOWER_UP` means the physical link is up, so the cable and port are working at the signaling level. `scope link` and `169.254/16` mean the OS self-assigned a link-local address because no DHCP answer arrived. Diagnosis: the problem is above the cable. Check the DHCP service, the VLAN the port is in, and whether DHCP replies can reach this host.

---

### Exit Check (Retrieval & Discrimination)

> [!question] **1. Classify each address by scope**, answering host-only, link-only, organization-private, carrier-shared, multicast, or public: (a) `172.20.4.4` (b) `100.72.0.9` (c) `8.8.8.8` (d) `239.1.2.3` (e) `172.32.1.1` (f) `127.3.4.5`
>
> > [!check]- Answer & Why  
> > (a) Organization-private: second octet 20 is within 16 to 31. (b) Carrier-shared: $72 \;\text{AND}\; 192 = 64$. (c) Public: it matches none of the special blocks. (d) Multicast: its first octet 239 is in 224 to 239 (`1110...`). (e) Public: 32 is outside 16 to 31. (f) Host-only loopback: all of `127.0.0.0/8` is loopback, not just `127.0.0.1`.

> [!question] **2.** A home PC at `192.168.1.5` can talk to a printer at `192.168.1.9` and also load a public website. In terms of scope, explain why both work even though `192.168.1.5` is private.
>
> > [!check]- Answer & Why  
> > The printer is inside the same private scope, so ordinary delivery works. For the website, the border device (the home router) rewrites the private source into a public address on the way out (NAT) and reverses it on the way back. Private addresses are not forbidden from communicating. They simply have no route *from the public internet*, so a translation step makes replies possible.

> [!question] **3.** Your home router's WAN-side address is `100.68.14.2`. A friend tries to reach a web server you set up at home and fails, even though you forwarded the port on your router. Why?
>
> > [!check]- Answer & Why  
> > `100.64.0.0/10` is carrier-shared space, which means your provider runs a NAT *above* your router. Your port-forward rule affects only your own device. Inbound traffic from the internet never reaches your router, because the provider's NAT has no entry directing it to you. You would need a public address from the provider, or a different access method.

> [!question] **4. Diagnose.** A web app on a server works when you browse to `http://127.0.0.1:8080` on that server but times out from a coworker's PC at `http://10.0.5.20:8080`. Name the most likely cause and one test to confirm it.
>
> > [!check]- Answer & Why  
> > The service is likely bound only to loopback, so it accepts only connections that stay inside the host. A discriminating test: on the server, try the LAN address `10.0.5.20:8080` locally. If that fails but `127.0.0.1` works, the service is listening on loopback only. Reconfiguring it to listen on `0.0.0.0` (all addresses) or on the LAN address is the fix. This is a negative-evidence argument: it rules out the network because the failure shows up before any packet leaves the machine.

---

### Retention Anchors

- **Scope ladder:** host (`127/8`) → link (`169.254/16`) → organization (`10/8`, `172.16/12`, `192.168/16`) → carrier (`100.64/10`) → internet (public).
- **RFC 1918 trio, with sizes:** $2^{24}$, $2^{20}$, $2^{16}$. The middle one ends at `172.31`.
- **169.254.x.x** = "I asked for an address and nobody answered." Check DHCP and VLAN before the cable.
- **127.x** never leaves the host. A service reachable only at `127.0.0.1` is invisible to everyone else.
- **0.0.0.0:** as a source, "no address yet." As a listen address, "all my addresses."
- **Private ≠ isolated:** private addresses work fine inside; the limit is the border, where NAT bridges the gap.
- **`100.x` on your WAN side** means a carrier NAT sits above you.
- **Multicast** (`224.0.0.0/4`, first bits `1110`) names a group, and only hosts that joined receive it.
- **Routable depends on scope:** an address is routable *somewhere*; public means routable *from everywhere*.
