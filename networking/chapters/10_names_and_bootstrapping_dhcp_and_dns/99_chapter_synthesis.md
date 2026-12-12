## Chapter 10 Synthesis: Names and Bootstrapping: DHCP and DNS

This chapter covers one bootstrapping chain. A host with nothing gets a lease (DHCP), the lease points it at a resolver, the resolver turns names into addresses (DNS), and a failure at any link looks like "the internet is broken" until you test each link separately.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Link up: host has no address, source 0.0.0.0"] --> B["DISCOVER and REQUEST are broadcast, port 68 to 67"]
    B -->|"routers drop broadcasts"| C["Relay agent unicasts with giaddr"]
    B --> D["OFFER and ACK come back, port 67 to 68"]
    C --> D
    D -->|"address applied only after ACK"| E["Lease bundle: address, mask, gateway, DNS server, lease time"]
    E -->|"mask and gateway"| F["Forwarding decision: local, via gateway, or Network is unreachable"]
    E -->|"lease time"| G["Renew at T1 unicast, fall back at T2 broadcast"]
    E -->|"DNS server address"| H["Stub resolver asks ONE recursive resolver"]
    H --> I{"Cached?"}
    I -->|"yes, TTL still counting down"| M["Answer returned from cache"]
    I -->|"no"| J["Walk the tree: root refers to TLD, TLD refers to authoritative"]
    J --> K["Authoritative server gives the final record, aa flag set"]
    K -->|"cached for TTL, owner chosen"| M
    H -.->|"one UDP datagram, ID matches reply, TC falls back to TCP"| L["Wire format: 12-byte header plus Question, Answer, Authority, Additional"]
    L -.-> J
    M -->|"CNAME restarts lookup at target"| N["IP address known: phase 1 done"]
    N --> F
    F --> O["Phase 2: connect, request, respond"]
    P["Diagnosis: three queries, OS path then your resolver then the authority"] -.->|"tests"| H
    P -.->|"tests"| J
    Q["Name error: NXDOMAIN or SERVFAIL"] -->|"phase-1 problem, not server down"| P
```

Read the map in two passes. The **solid arrows** are the causal chain from nothing to a connected socket. The **dashed arrows** show what the diagnostic queries test and how the wire format underlies the resolver's walk.

### Side-by-Side Discrimination Table

| Confusable pair | A | B | How to tell them apart | Failure mode if mixed up |
| --- | --- | --- | --- | --- |
| DHCP packets | DISCOVER / REQUEST | OFFER / ACK | The first two are broadcast from `0.0.0.0:68` to `255.255.255.255:67`. The last two come from the server's port 67 to the client's port 68. | Capturing only on the client and blaming the server, when DISCOVERs never reached it. |
| Link state vs. lease | "Wi-Fi connected" / link up | ACK received | The address is applied only after the ACK. A `169.254.x.y` address means no ACK arrived. | Treating link-up as proof DHCP worked. |
| Missing address vs. missing gateway | No address or `169.254.x.y` | Address present but no default route | In the first, nothing works. In the second, the local subnet works and off-subnet gives "Network is unreachable". | Debugging DNS when the lease bundle lacked the gateway option. |
| Renewal timers | $T_1$ | $T_2$ | $T_1$ is a unicast to the same server. $T_2$ is a broadcast to any server. | Expecting a renewal to behave like a first-time DORA. |
| Resolver roles | Stub | Recursive resolver | The stub asks once and hands off. The resolver walks the tree and caches. | Believing "my computer asks the root for every lookup." |
| Server answers | Referral | Final answer | A referral says "ask these servers instead." An authoritative answer carries the data and the `aa` flag. | Reading a referral as a failure. |
| Where an answer came from | Cache | Authority | A TTL that counts down on repeat queries means cache. `aa` means the zone's owner. | Expecting a record change to appear everywhere at once. |
| Negative answers | NXDOMAIN (RCODE 3) | NOERROR with zero answers | The first means the name does not exist. The second means the name exists but has no record of that type. | Concluding "the site is gone" when only the AAAA record is missing. |
| Failure signals | Timeout | NXDOMAIN or SERVFAIL | A timeout means no reply. NXDOMAIN and SERVFAIL are replies, so something answered. | Calling a replying resolver "down". |
| Record types | CNAME (5) | A (1) / AAAA (28) | A CNAME is an alias and makes the resolver restart at the target. A and AAAA hold addresses. | Adding other record types at a name that already has a CNAME. |
| Test tools | OS path (`getent hosts`, `ping`) | `dig` | `dig` skips the hosts file and the search list. The OS path uses both. | "dig works, so DNS is fine." |
| Cache clearing | Flush | Hosts file | A flush clears only local cache layers. The hosts file is not a cache. | "Flush fixes stale answers" when the stale answer comes from `/etc/hosts` or an upstream resolver. |
| Differing answers | Broken | Deliberate | Split-horizon and location-based answers are designed. Compare what each resolver returns and whether that fits the zone owner's intent. | Filing a bug for a feature. |

### Interleaved Practice Set

> [!question]  
> **Problem 1.** A laptop joins the office Wi-Fi. `ping 192.168.1.20` (a printer on the same subnet) works. `ping 8.8.8.8` fails immediately with "Network is unreachable". A capture shows a normal DISCOVER, OFFER, REQUEST, ACK exchange. (a) Is this a DNS problem? (b) What do you check next? (c) Why was the IP-literal ping a useful test?

> [!check]- Answer & Why  
> **(a) No.** An IP literal skips phase 1 (name lookup) entirely, so DNS never ran. "Network is unreachable" is a local forwarding decision. The host found no route covering `8.8.8.8`.
>
> **(b)** The DORA exchange completed, so DHCP ran, but a lease is a bundle. Check whether the ACK or OFFER **included the gateway (router) option**, and whether the host installed a default route (`ip route`). The local subnet works because the address and mask alone create an on-link route. Off-subnet needs the gateway. The fix belongs on the DHCP server's scope, not in DNS.
>
> **(c)** It separates the phases. It shows the host has an address and the local network works, and it points at the lease contents rather than name resolution. It proves only that *that* address's path works, so a later success would not prove DNS is healthy.

> [!question]  
> **Problem 2.** You change the A record for `app.example.org` and its TTL is 3600 seconds. Ten minutes later, a phone on cellular reaches the new server, but a laptop on the office network still reaches the old one. Your colleague says "DNS is broken, flush everything." (a) Is anything broken? (b) Using the three-query method, what do you run, and what do you expect each to show? (c) Why might a flush not help?

> [!check]- Answer & Why  
> **(a) Probably nothing is broken.** The two devices use different resolvers. Caches expire up to one TTL after they last fetched the record, so ten minutes into a 3600-second TTL, some copies are legitimately still valid. Different answers do not mean broken.
>
> **(b)** Run (1) the OS path, `getent hosts app.example.org`, to see what the laptop's real path returns. (2) `dig @OFFICE_RESOLVER app.example.org`. Expect the old IP with a **TTL counting down** on repeat, meaning it is served from that resolver's cache. (3) `dig @AUTHORITATIVE_NS app.example.org` (or `dig +trace`). Expect the new IP with the `aa` flag, proving the zone itself is correct. The first layer that disagrees with the next one shows where the stale copy lives. Here it is the office resolver.
>
> **(c)** A flush clears only *local* layers (the OS or stub cache). The stale copy is in the office *resolver*, which a laptop flush does not touch. Also, if the stale answer came from `/etc/hosts`, a flush would not help either, because the hosts file is not a cache. The honest fix is to wait out the TTL (or have the resolver's operator clear it).

> [!question]  
> **Problem 3.** You capture two DNS responses to queries for `shop.example.org`. Both have the same header layout, with a matching ID, QR=1, QDCOUNT=1, ANCOUNT=0. Response X has flags `0x8183`. Response Y has flags `0x8180`. (a) Decode the RCODE in each (it lives in the low 4 bits). (b) Say what each tells you about the name. (c) A user says "the server timed out." Does either capture support that?

> [!check]- Answer & Why  
> **(a)** `0x8183` ends in binary `0011`, so RCODE = **3 (NXDOMAIN)**. `0x8180` ends in `0000`, so RCODE = **0 (NOERROR)**.
>
> **(b) X:** the name does not exist, so look for a typo or a missing record or zone. **Y:** the name **exists**, but there are zero answers for the type asked (for example, it was queried for AAAA but only has an A record). Both have ANCOUNT=0, but the RCODE is what separates "no such name" from "no such record type."
>
> **(c) No.** Both captures are *replies*. A timeout means no reply at all, so the UDP datagram got no response and the client retries after its timeout. Receiving NXDOMAIN or NOERROR means something answered. "Server down" is the wrong phase here, because this is a phase-1 outcome.

> [!question]  
> **Problem 4.** A Linux machine has a valid address, a working default route, and `ping 203.0.113.50` succeeds. But `ping app.corp.example` fails with "Temporary failure in name resolution", and `getent hosts app.corp.example` returns nothing. A colleague runs `dig @8.8.8.8 app.corp.example` on the same machine and gets a good answer, and says "DNS is fine, so it must be the app." (a) Where is the real fault likely to be? (b) Why does the colleague's `dig` mislead them? (c) What would you inspect to confirm, and where is the fix?

> [!check]- Answer & Why  
> **(a)** The OS path is failing at phase 1 while connectivity works. The likely culprit is the **resolver configuration the machine received**. The lease bundle's DNS server option may be missing or may point at an unreachable or wrong resolver, so the stub has nothing useful to ask. (The error text suggests no usable reply, not an NXDOMAIN, which makes a missing or unreachable resolver more likely than a bad name.)
>
> **(b)** `dig @8.8.8.8` explicitly chooses a different resolver and bypasses the machine's configured resolver, the hosts file, and the search list. It proves only that a public resolver can answer that name, which is not what the OS path is using. This is the "dig works, so DNS is fine" trap.
>
> **(c)** Look at the resolver the OS is actually configured with (for example, `resolvectl status` or `/etc/resolv.conf`) and at the DHCP lease's DNS option. Then query that specific resolver with `dig @CONFIGURED_RESOLVER`. If it times out, the resolver is unreachable or wrong. The fix is in the **DHCP scope's DNS server option** (or the machine's manual override), not in the application.

### Novel Transfer Challenge

> [!question]  
> A company adds a branch office on a new subnet, `10.20.0.0/24`, behind a router. The only DHCP server sits at headquarters on `10.10.0.0/24`. Three things happen in order:
>
> 1. New branch laptops show `169.254.x.y` addresses. A capture on a branch laptop shows DISCOVERs repeating with no OFFER. A capture on the HQ DHCP server shows nothing arriving.
> 2. An engineer enables a relay agent on the branch router. Laptops now get addresses and can ping both branch and HQ IPs.
> 3. However, `intranet.corp.example` returns **NXDOMAIN** on branch laptops, while HQ laptops resolve it fine. From a branch laptop, `dig @10.10.0.53 intranet.corp.example` (HQ's internal resolver) returns the right answer.
>
> (a) Explain step 1 using the chapter's mechanics. (b) Explain why step 2 fixed it, including what the relay adds. (c) Diagnose step 3 and say how you would confirm it. (d) Is a branch laptop's later lease renewal at $T_1$ also dependent on the relay broadcasting? Explain.

> [!check]- Answer & Why  
> **(a)** DISCOVER is a **broadcast** from `0.0.0.0:68` to `255.255.255.255:67`. Routers do not forward broadcasts, so the DISCOVERs died at the branch router and never reached HQ. This matches the trigger "DISCOVERs leave the client but never reach the server → look for a missing relay." The captures on both sides confirm it: the client sees repeated DISCOVERs with no OFFER, and the server sees nothing. With no ACK, no address was ever applied, so the OS fell back to `169.254.x.y`.
>
> **(b)** A **relay agent** on the branch router receives the broadcast and converts it into a **unicast packet to the DHCP server** carrying `giaddr` (the router's address on the branch subnet). The server uses `giaddr` to pick the correct scope for `10.20.0.0/24`, then replies via the relay, which delivers the OFFER and later the ACK to the client. After the ACK, the address is applied. The lease bundle gave an address, mask, and gateway, which is why branch and HQ IP pings now work. Note that this success only proves phases 2-3 (connectivity), not name resolution, so step 3 is a separate problem.
>
> **(c)** NXDOMAIN is a *reply*, so something answered. The tell is that `dig @10.10.0.53` works but the laptops' own lookups fail, so the branch laptops are using a **different resolver** than HQ laptops. The most likely cause is that the branch scope's **DNS server option** points at a resolver that does not know the internal zone (for example, a public resolver). That resolver authoritatively or recursively reports no such name, which is a deliberate-looking split-horizon outcome from its point of view, not a broken one. Confirm with the three queries from a branch laptop: the OS path (`getent hosts intranet.corp.example`, expect NXDOMAIN), the configured resolver (`dig @CONFIGURED_RESOLVER`, expect NXDOMAIN, with its address visible in the lease or `resolvectl status`), and the internal resolver (`dig @10.10.0.53`, expect the right answer). The first layer that disagrees with the next one shows the cause. The fix belongs in the **branch scope's DNS option** on the DHCP server, not in the zone.
>
> **(d)** No. Renewal at $T_1$ is a **unicast to the same server** that granted the lease. By then the client has an address and a default route, so the packet is routed normally to the HQ server and does not rely on the relay converting a broadcast. Only if that fails does the client fall back at $T_2$ to a **broadcast to any server**, and that broadcast would again depend on the relay, the same way the first DISCOVER did.
