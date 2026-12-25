## Chapter 3 Synthesis: Network Evidence: DNS and Encrypted Egress

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Client wants to reach a service"] --> B["DNS lookup<br/>(may be cached, saved or bypassed)"]
    A --> C["Network connection"]
    B -->|"reaches logged resolver"| D["DNS log<br/>name, type, reply, client, time"]
    C --> E["Flow record<br/>five-tuple, bytes each way, time"]
    C --> F["TLS handshake"]
    F --> G["SNI: requested name, a claim"]
    F --> H["Offer list to client fingerprint"]
    F --> I["Payload stays hidden"]
    D --> J["Unique subdomains per client,<br/>parent and window: tunneling"]
    E --> K["Sorted time gaps: beaconing"]
    E --> L["Grouped totals: volume and ratio"]
    D --> M["Destination identity and rarity"]
    G --> M
    E --> M
    J --> N["Joined, baselined detection"]
    K --> N
    L --> N
    M --> N
    H --> N
    N --> O["A lead to test, not a verdict"]
    O --> P["Host evidence:<br/>which process, what data"]
    P --> Q["Contain, preserve evidence,<br/>revoke what has left"]
```

The chapter in one line: **each source answers a narrow question, and confidence comes from joining the answers.**

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode |
| --- | --- | --- | --- |
| **DNS log** vs **flow record** | You ask which name was looked up | You ask whether traffic moved, and how much | A lookup is not a connection, and a connection may have no new lookup |
| **`NXDOMAIN`** vs **empty `NOERROR`** | The reply says the name does not exist | The name exists but has no record of the requested type | Treating either as `SERVFAIL`, which means the lookup failed |
| **SNI** vs **server certificate** | You need the name the client requested | You need the identity the server presented (passively visible on a full TLS 1.2 handshake) | SNI can be false or hidden by ECH; TLS 1.3 encrypts the certificate |
| **JA3** vs **JA4** | Your tooling or old indicators use JA3 | You need stability when a client reorders ciphers or extensions | Both can collide across programs, and the client can change its offer |
| **Client fingerprint** vs **destination rarity** | You ask what kind of TLS stack is talking | You ask whether this destination is unusual here | A common library hides in the first; shared server names defeat the second |
| **Jitter ratio** vs **upload-to-download ratio** | You ask whether the timing is scheduled | You ask which direction most bytes went | Regular is not malicious; upload-heavy is not theft |
| **Unique subdomain count** vs **grouped byte totals** | Data may be hiding inside DNS names | Data may be leaving over ordinary connections | Slow or spread-out sending can stay under either threshold |
| **Precision** vs **recall** | You ask how many alerts are real | You ask how much real activity you caught | Narrowing a rule can raise one while lowering the other |
| **Isolate** vs **power off** | You need to stop traffic and keep volatile evidence | Only when the harm cannot be stopped another way | Powering off can destroy the link between a connection and its process |

### Interleaved Practice Set

> [!question] Problem 1: One lookup, six connections  
> At 08:59:58 the resolver log shows host `10.20.4.15` looking up `sync.example.net`. The answer is `203.0.113.50` with a TTL of 3600 seconds. Flow logs show that host connecting to that address on TCP 443, listed here in the order the rows **arrived**:
>
> 09:05:10, 09:00:00, 09:09:55, 09:24:58, 09:15:03, 09:29:58
>
> 1. Compute the jitter ratio (MAD divided by median gap).
> 2. A colleague says, "There was only one lookup, so there was only one real connection." Respond.
> 3. What can you conclude?

> [!check]- Answer & Why  
> **1.** Sort first: 09:00:00, 09:05:10, 09:09:55, 09:15:03, 09:24:58, 09:29:58.
>
> - Gaps in seconds: 310, 285, 308, 595, 300
> - Sorted gaps: 285, 300, **308**, 310, 595, so the median is 308
> - Distances from the median, sorted: 0, 2, **8**, 23, 287, so the MAD is 8
> - Ratio: 8 / 308 ≈ **0.026**
>
> The 595-second gap looks like one missed check-in. It barely moves the score because median and MAD resist single outliers.
>
> **2.** The colleague is wrong. The client can reuse a cached answer for up to the TTL, so later connections need not produce new lookup lines. The flow rows are the evidence of traffic. Check that they are separate connections and not reporting slices of one long connection, for example by looking at source ports and TCP flags if logged.
>
> **3.** This is very regular timing to one destination. It does not show malice, since update checkers and sync clients also run on timers. Ask who scheduled it, then get host evidence for the process.

> [!question] Problem 2: Two noisy parent domains  
> In the same 10-minute window:
>
> - **Parent A:** one client sends 1,800 queries with 1,750 unique subdomains. Each has one 50-character base32 label.
> - **Parent B:** 200 clients send 1,600 queries in total, with 1,500 unique subdomains. A security product on those hosts is documented to look up file reputations this way.
>
> 1. Which do you investigate first?
> 2. Estimate the most data Parent A's unique names could carry.
> 3. The firewall already blocks the client from connecting directly to Parent A's server. Are you safe?

> [!check]- Answer & Why  
> **1.** **Parent A.** One client produces many unique names with no known explanation. Parent B's count is just as striking, but it has a documented legitimate cause spread across many hosts. Verify that explanation instead of assuming it.
>
> **2.** Base32 carries 5 bits per character:
>
> - 50 × 5 = 250 bits per query = 31.25 bytes
> - 31.25 × 1,750 = 54,687.5 bytes, about **55 kB**
>
> This is what *could* fit, before protocol overhead. It is not a measurement of what was stolen.
>
> **3.** No. The client asks the internal resolver, and the resolver forwards the query to the parent's authoritative server. The data travels on that relayed path. Flow logs may show only client-to-resolver traffic, so the DNS log is the key evidence here.

> [!question] Problem 3: A popular provider  
> A workstation connects with SNI `tk-7781.storage.example.com`. Four flow rows fall in one hour:
>
| Row | Out (MB) | In (MB) |
| --- | --- | --- |
| 1 | 30 | 0.5 |
| 2 | 42 | 0.7 |
| 3 | 38 | 0.6 |
| 4 | 40 | 0.7 |
>
> The rule fires if one hour has more than 100 MB out, an out/in ratio above 10, **and** a destination name no internal host used before. About 400 internal hosts use other names under `storage.example.com`. None has used this one. The client fingerprint matches a common HTTP library.
>
> 1. Does the rule fire?
> 2. Name two implementation mistakes that would silence it.
> 3. Does the common fingerprint clear the host?

> [!check]- Answer & Why  
> **1.** Yes. Out is 150 MB, in is 2.5 MB, and the ratio is 60. The exact name is new.
>
> **2.** First, filtering each row before summing: no single row exceeds 100 MB. Second, measuring rarity on the parent domain: 400 hosts would make the new bucket look familiar.
>
> **3.** No. A common library is shared by legitimate and malicious programs, so the fingerprint neither convicts nor clears. A trusted provider can still hold an untrusted recipient's bucket. Next, find the process on the host, the files it read, and whether this bucket belongs to an approved business use.

> [!question] Problem 4: Is the blocklist worth it?  
> Out of 100,000 connections, 10 are malicious and all use fingerprint F. Another 2,000 benign connections also use F. A second rule requires F **and** an unsigned sending process. It matches 8 malicious and 12 benign connections.
>
> 1. Compute precision for both rules, and recall for the second.
> 2. What new data does the second rule depend on, and how can it miss?

> [!check]- Answer & Why  
> **1.**
>
> - F alone: 10 / 2,010 ≈ **0.5%** precision
> - F plus unsigned process: 8 / 20 = **40%** precision
> - Second rule's recall: 8 / 10 = **80%**
>
> **2.** It needs host evidence joined to the connection, because a flow row has no process ID. It misses when the attacker uses a signed program, when the host has no agent, or when the join fails. Keeping the broad F match as low-priority hunting context can help cover the gap.

### Novel Transfer Challenge

> [!question] The camera that changed its habits  
> A building has 40 identical IP cameras with no host agent. Each normally uploads about 2 GB per day to the vendor cloud at an out/in ratio near 40, sends a heartbeat every 60 seconds, and looks up only three names. The same TLS fingerprint has appeared on all 40 for a month.
>
> Today, camera 17 shows:
>
> - Normal vendor uploads and heartbeat
> - Three connections to `198.51.100.77:443`, with no matching DNS answer in your logs, totaling 180 MB out and 2 MB in
> - A second TLS fingerprint on those connections
> - About 40 unique long subdomains per hour under **each** of two unfamiliar parent domains
>
> Your DNS rule fires at 100 unique subdomains per client, parent and hour. Your beacon scorer needs at least 5 gaps.
>
> 1. Which normal-looking or silent signals should not reassure you?
> 2. What is your strongest evidence, and what can you claim?
> 3. Propose a detection improvement and a containment order.

> [!check]- Answer & Why  
> **1.** Four things can mislead you:
>
> - **High upload ratio is normal here.** A generic "ratio above 10" rule is useless for cameras. Compare with the camera's own history and its 39 peers.
> - **The DNS rule is silent.** Each parent stays near 40 per hour, and even the combined 80 is under 100. If it continued all day, that would be about 960 unique names per parent.
> - **The beacon scorer cannot score.** Three timestamps give two gaps. Report "not scored", not "not beaconing".
> - **No DNS line does not mean no name was ever resolved.** The address may be saved, supplied another way, or resolved somewhere you do not log.
>
> **2.** The strongest evidence is several independent **changes on one device that its identical peers do not share**: a new destination, a new fingerprint and a new DNS pattern.
>
> - **You can claim** that camera 17's behaviour departed from its baseline and that about 180 MB went to a new address.
> - **You cannot claim** what the bytes contained, which process sent them, or that the DNS names carried data.
>
> Before concluding compromise, check for a firmware update, configuration change or approved maintenance that applied only to camera 17. Also confirm that the clocks behind these records agree before building a sequence from them.
>
> **3. Detection:** for this device class, alert when a camera contacts a destination **and** presents a fingerprint that neither it nor its peers have used. Add a longer-window count of unique long names per client, summed across unfamiliar parents. This should improve recall for slow spreading. A firmware rollout could cause false positives, so join it to change records.
>
> **Containment:**
>
> 1. Save the DNS, flow and TLS records, and start a packet capture if it takes only moments.
> 2. Isolate camera 17 at its switch port or with a quarantine network. Cut **both** direct egress and the resolver relay.
> 3. Keep it powered while you collect what the vendor's tools allow.
> 4. Revoke or rotate any credentials and tokens the camera held.
> 5. Hunt the other 39 cameras for the same destination, fingerprint and parent domains.
>
> If harm is ongoing, isolate immediately and do not wait for the capture.
