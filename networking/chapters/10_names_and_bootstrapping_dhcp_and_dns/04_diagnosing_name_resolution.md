## Diagnosing name resolution

### Advance Organizer

**Goal.** When someone says "site not found" or "it works on my phone but not my laptop," you will be able to do three things:

1. Separate three fault zones using specific queries. The zones are **host configuration** (the laptop's own settings, files, and caches), the **resolver** (the DNS server the laptop asks), and the **authoritative servers** (the servers that hold the real records).
2. Explain why an **IP literal** (a raw address such as `203.0.113.50` typed instead of a name) can work while the name fails.
3. Retell the whole web fetch from memory with the "resolve" step opened up.

**One-line refreshers.**

- *DNS records and messages (ch10.it03):* a stub resolver sends a question (name plus record type) over UDP 53 to a recursive resolver, and the reply carries a response code (NOERROR, NXDOMAIN, SERVFAIL) and a TTL.
- *Sockets API (ch09.it01):* applications don't speak DNS themselves. They call an operating-system lookup function (`getaddrinfo` on Linux and macOS) and get back addresses or an error code.
- *Layered diagnosis (ch01.it08):* name the symptom, form a hypothesis, run a test that tells hypotheses apart, and treat a failed test as evidence.

**The skeleton (ch01.it06).** A web fetch has six ordered phases: **resolve → connect → secure → request → respond → close**. The *secure* phase is the TLS handshake, which a later chapter teaches. This unit lives entirely inside phase 1. If resolve fails, phases 2 to 6 never start.

**When this applies.** Use it for any error that mentions a name: "could not resolve host," "server not found," `ERR_NAME_NOT_RESOLVED`, "Temporary failure in name resolution." Also use it when a site loads on one device but not another, or loads the *old* server.

> [!question] Entry Prediction  
> Chrome shows `ERR_NAME_NOT_RESOLVED` for `shop.example.com`. A colleague says, "The server must be down." You run `curl http://203.0.113.50/` (the server's address as a literal) and get a normal web page.  
> (a) Which phase failed? (b) Has your laptop sent any packet to the web server? (c) Is your colleague right? (d) Will "flush the DNS cache" certainly fix it?

> [!check]- Answer & Why  
> (a) **Resolve**, phase 1. The browser never obtained an address to connect to.  
> (b) **No.** Only DNS packets, if any, went out. No TCP handshake to the server was attempted.  
> (c) **No.** A down server fails in a *later* phase, with messages like "connection timed out" or "connection refused." The working literal shows the server and the path to it are fine. Only the name-to-address step is broken, or it points somewhere else.  
> (d) **No.** The wrong answer may sit in the hosts file, the browser, an upstream resolver, or the authoritative data. A local flush clears only some of those places. The next sections show how to find which one.

### Conceptual Why + Worked Example

#### Concrete: finding a phone number

You need a friend's number. You glance at a sticky note on the fridge. If it isn't there, you check your phone's recent calls. If it isn't there either, you call directory assistance, who may look in their own notes or call the friend's company switchboard.

- The first source that has an answer wins, and nobody further along is asked.
- The sticky note never expires, even when it's wrong.
- A wrong answer can come from *any* source, so "I got the wrong number" doesn't say which one failed.

#### Representational: the lookup pipeline

```mermaid
flowchart TD
  A["App asks OS: addresses for shop.example.com?"] --> B{"1. App cache hit?"}
  B -- yes --> Z["Addresses or an error code returned to app"]
  B -- no --> C{"2. hosts file line for this exact name?"}
  C -- yes --> Z
  C -- no --> D["3. Search list: choose which names to try"]
  D --> E{"4. Stub cache hit?"}
  E -- yes --> Z
  E -- no --> F["5. Ask configured recursive resolver over UDP 53"]
  F --> G{"Resolver cache hit?"}
  G -- yes --> Y["Reply: records or NXDOMAIN, with TTL"]
  G -- no --> H["6. Resolver iterates: root, TLD, authoritative"]
  H --> Y
  Y --> I["Stub and app caches store it for the TTL"]
  I --> Z
```

Each diamond is a place where an answer can appear *without anything below it being asked*. Exact order and cache locations differ by operating system (Windows loads its hosts file into its cache, for example), but the idea holds everywhere.

#### Abstract: what each stage is

| Stage | What it is | Key property |
| --- | --- | --- |
| App cache | A small cache inside the browser or program. Some browsers can be set to ask a resolver of their own choosing, bypassing the OS. | Can differ from what the OS would say |
| **hosts file** | A plain text file mapping names to addresses, read before DNS (`/etc/hosts` on Linux and macOS, `C:\Windows\System32\drivers\etc\hosts` on Windows) | No TTL. It overrides DNS forever, and flushing never removes it |
| **Search domains** | Suffixes such as `corp.example.com` that the OS may append to what you typed. DHCP, a VPN, or manual settings supply them. | Decides which *name* is actually asked |
| Stub cache | A local caching helper (on Linux with systemd-resolved it listens at `127.0.0.53`) | Holds answers for their TTL |
| Recursive resolver | The server named in your network settings, usually delivered by DHCP | Has its own cache, shared by everyone using it |
| Authoritative servers | The servers that own the zone's records | The ground truth for the name |

In the classic Linux resolver, a typed name with at least `ndots` dots (default 1, set in `/etc/resolv.conf`) is tried as typed first. A name with fewer dots, like `intranet`, gets the suffixes tried first. A trailing dot (`shop.example.com.`) means "complete, append nothing."

#### Tools: ask one layer at a time

| Command | Exercises | Skips |
| --- | --- | --- |
| `getent hosts NAME` (Linux), `ping NAME`, `curl NAME` | The full OS path, as applications see it | Nothing |
| `dig NAME` | The resolver in your network settings. It prints status, TTL, and which server answered. | The hosts file and, by default, search domains |
| `dig @SERVER NAME` | Exactly one chosen server | Everything on your host, including the stub cache |
| `dig +trace NAME` | You walk root → TLD → authoritative yourself, and each referral is shown | Your resolver's cache and its "view" |
| `dig NAME NS`, then `dig @NS NAME` | Asks an authoritative server directly. Look for the `aa` flag in the header. | Your resolver |
| `dig +norecurse @RESOLVER NAME` | Asks only for what the resolver already knows (it may refuse) | Recursion |
| `nslookup NAME [SERVER]` | Similar to dig, with terser output. It may apply the search list, so compare the full name each tool printed. | The hosts file |

A **dig** reply header has a `status:` field (the response code) and `flags:`. In `flags`, `qr` means "this is a response," `rd` means "recursion desired" (the client set it), `ra` means "recursion available" (the server offers it), and `aa` means "authoritative answer": the answering server says it *owns* this zone's data.

#### Failure signatures

| What you see | What it literally means | Likely zone | Next discriminating test |
| --- | --- | --- | --- |
| **NXDOMAIN** (`status: NXDOMAIN`; curl "Could not resolve host"; Linux "Name or service not known") | The server asked says the name does not exist. That could be true authoritative data, a **negative cache** (a remembered "no," kept for the TTL in the SOA record), or a different "view" | Resolver or authoritative | Ask another resolver; `dig +trace`; check `aa` |
| **NOERROR with ANSWER: 0** (called NODATA) | The name exists but has no record of the type you asked for (say AAAA but no A) | Authoritative data | Query each type (`A`, `AAAA`) separately |
| **SERVFAIL** (the resolver replied but could not produce an answer) | The resolver tried and failed. Common causes are unreachable or broken authoritative servers, or a sick resolver. Other causes exist, such as signature-validation failures, which this unit does not cover. | Resolver or authoritative | `dig @AUTH NAME` and `dig +trace NAME` to find where the chain breaks |
| **Timeout** (`;; communications error ... timed out`, `no servers could be reached`) | *No reply at all* from the server asked: wrong address, server down, or packets dropped | Host config or path to resolver | `ping` the resolver; `dig @1.1.1.1 NAME` |
| **"connection refused"** from dig | The machine answered "nothing listens on port 53" | Resolver service | Same as above |
| **Stale answer** (resolves, but to an old address; the TTL *counts down* across repeated queries) | Some layer is serving a cached copy | Any caching layer | Ask each layer; compare with `dig @AUTH` |
| **Different answers by asker** (**split horizon**) | One organization serves *different versions of the same zone* to different askers, for example internal addresses inside the office and public ones outside | Resolver or authoritative | Same query to each resolver; `aa` flag; compare SOA records |

The `getaddrinfo` error code carries the same split. "Name or service not known" (`EAI_NONAME`) usually means NXDOMAIN or NODATA. "Temporary failure in name resolution" (`EAI_AGAIN`) usually means a timeout or SERVFAIL.

#### Worked example: "Works on my phone, not on my laptop"

*Outputs below are invented but realistically shaped; real formats vary by tool version.*

**Scenario.** On office Wi-Fi, the laptop's browser shows `ERR_NAME_NOT_RESOLVED` for `shop.example.com`. The phone on mobile data loads it.

**Step 1: Name the phase.** The error is a resolve-phase error, so the server hasn't been contacted. *Why:* this retires "server down" as the opening theory, since the phone proves the site works from elsewhere.

**Step 2: Reproduce below the browser, using the OS path.**

```
$ getent hosts shop.example.com
$ echo $?
2
```

*Why:* `getent` follows the same path applications use (hosts file, search list, stub, resolver). It fails too, so this is not a browser-only cache.

**Step 3: Rule out a local override.**

```
$ grep -i shop /etc/hosts
$ resolvectl status
Link 2 (wlp3s0)
  Current DNS Server: 10.20.0.2
          DNS Domain: corp.example.com
```

*Why:* the hosts file has no line for the name, so it isn't a local override. The status shows the resolver DHCP delivered (`10.20.0.2`) and a search domain. `shop.example.com` has two dots, so it is tried as typed first, and the search domain isn't the issue.

**Step 4: Ask that resolver directly.**

```
$ dig @10.20.0.2 shop.example.com
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN
;; flags: qr aa rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 1
;; AUTHORITY SECTION:
example.com.  300 IN SOA ns-int.corp.example.com. admin.corp.example.com. 77 3600 900 604800 300
```

*Why:* `@` removes the hosts file, search list, and stub cache from the picture. The resolver itself says NXDOMAIN, so host configuration is working and the question is *why the resolver says no*.

**Step 5: Ask a different resolver.**

```
$ dig @1.1.1.1 shop.example.com +short
203.0.113.50
```

*Why:* the same question gets a different answer, so the difference lives on the resolver side.

**Step 6: Tell a stale cache from split horizon.** In Step 4, the flags include `aa`, so the office server claims to *own* `example.com`. A pure cache wouldn't set `aa`. Compare the two SOA records:

```
$ dig @10.20.0.2 example.com SOA +short
ns-int.corp.example.com. admin.corp.example.com. 77 3600 900 604800 300
$ dig @1.1.1.1 example.com SOA +short
ns1.example.net. hostmaster.example.com. 2026121201 7200 3600 1209600 300
```

*Why:* the primary server name and serial numbers differ, so there are two separate copies of the zone. The office copy lacks `shop`. This is split horizon.

**Step 7: Prove the server is healthy.**

```
$ curl -I --resolve shop.example.com:80:203.0.113.50 http://shop.example.com/
HTTP/1.1 200 OK
```

*Why:* `--resolve` supplies the name-to-address mapping by hand, skipping DNS while still sending the real name in the request. The server answers, so it is up.

**Conclusion.** The fault is in the **resolver zone**: the office's internal copy of the zone is missing a record. The fix is to have the DNS administrators add `shop` to the internal zone. Flushing the laptop's cache would have changed nothing, because the stub would simply have asked the same resolver again.

### Faded Example

> [!question] Fill in the missing steps: "It worked at home, not at the café"  
> The laptop moves to café Wi-Fi. The browser shows `ERR_NAME_NOT_RESOLVED` for every site. `ping 1.1.1.1` works, and `curl http://203.0.113.50/` loads a page. `dig example.com` pauses about 15 seconds (5 seconds per try, 3 tries by default) and then prints `;; communications error to 192.168.50.1#53: timed out` and `;; no servers could be reached`. `resolvectl status` shows the DHCP-delivered DNS server `192.168.50.1`.
>
> **Step 1 (given):** The phase is resolve. The literal works, so the server and path are fine, and the zone isn't the server.  
> **Step 2 (given):** `dig @1.1.1.1 example.com` returns quickly. Public resolvers and authoritative data are fine, and the laptop *can* send UDP 53 out.  
> **Step 3 (you):** What does "timed out," rather than NXDOMAIN or SERVFAIL, tell you about `192.168.50.1`?  
> **Step 4 (you):** Which single command separates "that machine is unreachable" from "reachable but not answering DNS"?  
> **Step 5 (you):** Which zone is faulty, what is a temporary workaround, and why wouldn't a cache flush help?

> [!check]- Answer & Why  
> **Step 3:** NXDOMAIN and SERVFAIL are *replies*, and only a working resolver sends them. A timeout means no reply arrived at all. Either the address is wrong, the resolver is down or hung, or the packets are being dropped.  
> **Step 4:** `ping 192.168.50.1`. If ping fails, the problem is the path to that machine (an earlier-layer problem). If ping succeeds but `dig @192.168.50.1 ...` still times out, the machine is up and its DNS service is not answering, or something drops UDP 53. A "connection refused" from dig would instead mean the machine is up and nothing listens on port 53.  
> **Step 5:** The **resolver zone**, or the path to it. The host configuration only *delivered* the address, via DHCP. A temporary workaround is to point the laptop at a working resolver, for example `resolvectl dns wlp3s0 1.1.1.1`, which lasts until the network settings refresh. A flush would not help because nothing stale is being served. There is no answer at all, so there is nothing cached to clear.

### Boundary Conditions & Failure Modes

- **The "flush fixes it" trap.** A flush clears only the local layers. Flush commands include `resolvectl flush-caches` (Linux with systemd-resolved), `ipconfig /flushdns` (Windows), and `sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder` (macOS). They do *not* clear a hosts-file line (no cache, no TTL), a browser's separate cache, or the resolver's cache. After a flush the stub re-asks the resolver, which may return the same cached answer. Remaining TTL shrinks as $\text{TTL}_{\text{left}} = \text{TTL}_{\text{original}} - t_{\text{elapsed}}$, so a TTL that counts down across repeated queries is the fingerprint of a cache.
- **"dig works but the app fails."** dig skips the hosts file and (by default) the search list, and it isn't the app's own resolver. Check `getent hosts`, the hosts file, and the browser's DNS settings next. The reverse also happens: `ping intranet` can work while `dig intranet` fails, because only ping applies the search list.
- **Different answers are not always a fault.** Large sites often return different addresses to different locations or at different times. Split horizon is a *deliberate* design, and it becomes a fault only when a record is missing from one view.
- **Name resolves, connection is still slow or wrong.** A name can have an AAAA record (IPv6) whose route is broken. The resolve phase succeeded, and the delay is in connect, so this is a "right thing arrives late" case. Also, a bare-IP request may return a default site, because the request carries the name in its `Host` header and one server address can host many sites.
- **Long-lived connections.** A program that already holds an open connection to the old address doesn't ask DNS again until it reconnects.
- **Large answers.** A reply too big for UDP is truncated and the resolver retries over TCP 53. If TCP 53 is blocked, large answers fail while small ones work. Test with `dig +tcp`.
- **Noise is normal.** Search-list expansion can generate several NXDOMAINs for names you never typed. Only the final result matters.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: The stale address (unassisted)  
> At 09:00 you change `api.example.com` from `198.51.100.10` to `198.51.100.20`. The record's TTL was 86400 s. At 12:00 Dana flushes her laptop's cache and *still* reaches the old address, while Raj on another network reaches the new one.  
> (a) Is flushing the wrong remedy here? (b) Suppose Dana's resolver cached the old record at 08:30. How many seconds of TTL remain at 12:00, and when does it expire? (c) Which queries show where the old answer lives, and what would each show? (d) Name two other places the old address could survive that a flush wouldn't touch.

> [!check]- Answer & Why  
> (a) Yes. Dana's stub re-asks her resolver, which still holds the old record. Her local cache was never the problem.  
> (b) From 08:30 to 12:00 is 3.5 h = 12600 s. Remaining = 86400 − 12600 = **73800 s (20.5 h)**. The record expires at 08:30 the next day, unless an admin clears the resolver or the resolver caps long TTLs.  
> (c) `dig api.example.com` shows `198.51.100.10` with a TTL near 73800 that falls on repeat. `dig @NS api.example.com`, using an NS found with `dig example.com NS`, shows `198.51.100.20`, `aa` set, and TTL 86400. Together these prove the stale copy is in the resolver, not in the zone.  
> (d) The hosts file (a pinned line has no TTL), and the browser or application cache. A program holding an *already open* connection to the old address also never re-resolves. The lesson is to lower the TTL *before* a planned change.

> [!question] Problem 2: A new tool, and the full retelling (transfer)  
> A command-line database client prints `could not translate host name "db.example.com" to address: Temporary failure in name resolution`.  
> (a) Which fault zone does this error point to, and what do you run first? (b) From memory, retell the fetch of `https://shop.example.com/` from a freshly booted laptop, with *resolve* expanded into its sub-steps. Name one failure signature per phase.

> [!check]- Answer & Why  
> (a) This message is the `EAI_AGAIN` family: a **temporary** failure, meaning a timeout or SERVFAIL, not "the name doesn't exist." That points at the resolver (or the path to it), not at the name being wrong. Run `getent hosts db.example.com` (the app's own path), then `dig db.example.com` to see a timeout versus SERVFAIL, then `dig @1.1.1.1 db.example.com` to compare. An application that isn't a browser still goes through the same OS lookup, so the same method applies.  
> (b) **Resolve** has sub-steps. Check the app cache, then the hosts file (no TTL), then choose names via the search list. Check the stub cache, then ask the configured resolver over UDP 53 (falling back to TCP). If the resolver's cache misses, it iterates root → TLD → authoritative, and the answer returns with a TTL and is cached at each level. The OS hands the app an address list. *Signatures:* NXDOMAIN, SERVFAIL, timeout, stale answer.  
> **Connect:** the TCP handshake to the address on port 443. *Signature:* timed out or refused.  
> **Secure:** the TLS handshake, taught in a later chapter.  
> **Request:** the HTTP request, which carries the name in its `Host` header.  
> **Respond:** status line, headers, and body. *Signature:* HTTP error codes.  
> **Close:** a graceful shutdown with FIN.  
> A name error means the later phases never started.

### Retention Anchors

**Decision triggers**

- A name error (`could not resolve`, `not found`, `NXDOMAIN`) means a **phase-1 problem**. Don't blame the server until the name resolves.
- A symptom that differs by device or network points to different **resolvers**, so ask each resolver the same question.
- Run the **three queries**: the OS path (`getent hosts` or `ping`), your resolver (`dig @RESOLVER`), and the authority (`dig +trace` or `dig @NS`). The first one that disagrees with the next shows the zone.

**Invariants**

- The first layer with an answer wins, and layers below it are never asked.
- TTL counting down means "from a cache." `aa` means "from the zone's owner."
- Timeouts mean no reply. NXDOMAIN and SERVFAIL are replies.
- An IP literal skips phase 1 entirely, so it proves connect, request, and respond work, but only for *that* address.

**Error traps**

- "Server down" from a name error: wrong phase.
- "Flush fixes stale answers": it clears only local layers, and the hosts file isn't a cache at all.
- "dig works, so DNS is fine": dig skips the hosts file and the search list.
- "Different answers mean broken": split horizon and location-based answers are deliberate.

Next, ch11 turns to devices in the middle of the path that can rewrite or restrict traffic after the name has already been resolved.
