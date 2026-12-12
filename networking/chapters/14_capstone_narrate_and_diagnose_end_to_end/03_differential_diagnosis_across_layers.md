## Differential diagnosis across layers

### Advance Organizer

**Goal.** Take the evidence from a broken web fetch (counters, route and neighbor tables, `ss` output, a capture, a certificate chain, `curl` timings) and name the failing layer and the mechanism. Rule out two alternatives with evidence, and change your mind when a test contradicts your first guess.

**Prerequisites, in one sentence each.**

- *Narrating the full flow (ch14.it01):* a cold HTTPS fetch is an ordered series of phases (resolve, connect, secure, request, respond), each wrapped in headers from the layer below.
- *A layered diagnosis method (ch01.it08):* you form a hypothesis, run a test that could prove it wrong, and treat "this should have appeared and didn't" as evidence.

**When this applies.** A fetch fails or is slow and you have measurements in hand. It does not help if you can't measure anything. In that case, your first job is to get an artifact.

**Three new ideas.**

1. *Cross-layer symptom signatures:* the same cause leaves a recognizable pattern at several layers.
2. *The evidence trail:* every step is written as claim, test, result, conclusion.
3. *Hypothesis revision:* when a result contradicts your leading guess, you go back to the list of candidate causes, and you sample repeatedly when the fault comes and goes.

---

> [!question] Entry Prediction  
> `curl -v https://shop.example.net/` prints `Connected to shop.example.net port 443`, then `TLS handshake, Client hello`, then nothing for 10 seconds, then `Operation timed out`. A teammate says: "The error is in TLS, so inspect the server's TLS configuration." Predict where this plan fails.

> [!check]- Answer & Why  
> The plan fails because `curl` only reports where it **gave up waiting**, not where the fault is. The last thing curl did was wait for the server's reply to the hello, and many causes produce that same silence: a lossy link, a dead server process, or large packets being dropped on the path. Inspecting TLS settings can't separate them, because no TLS message from the server ever arrived to inspect. You need tests whose results differ depending on which cause is real. The worked example below does this.

---

### Conceptual Why + Worked Example

#### Why the error message is a poor locator

**Concrete.** A bakery's flour truck is 3.0 m tall. A tunnel on the only route allows 2.8 m, and the warning sign that would have told the driver to turn around has been removed. The truck never arrives. The bakery's only message is "flour not delivered". That message says where the bakery noticed the failure, not where it happened. It can't distinguish a forgetful supplier, a broken truck, or the tunnel.

**Representational.** Each layer reports only "the service I depend on didn't work", so a low-layer fault surfaces as a high-layer error. Here are three signatures. A *signature* is the combination of observations one cause leaves across layers.

| Real cause | What the lower layers show | Where the error message appears | Discriminating test |
| --- | --- | --- | --- |
| Wi-Fi retries (ch03.it08) | Low RSSI/SNR and a high frame-retry count; segments arrive late or not at all, so TCP shows retransmissions and a growing retransmission timeout | Application: "timed out", slow loads, for *many* destinations | Repeat over a cable; compare retries and retransmissions to unrelated hosts |
| Wrong host clock | Everything below TLS is healthy; the handshake reaches the certificate | TLS: "not yet valid" or "expired" | Compare `date` to a trusted time source; check the same certificate from another device |
| MTU black hole (ch05.it03) | Small packets fine, so the handshake completes; the first full-size packet vanishes; the "fragmentation needed" ICMP notice never arrives | TLS or HTTP phase hangs, then times out | Send probes with the DF bit set at increasing sizes; lower the host MTU and retest |

A *black hole* is a spot where packets vanish without any error notice, like the tunnel with its sign removed.

#### The method: differential diagnosis, evidence trail, revision

*Differential diagnosis* is a term borrowed from medicine. You list several causes that could explain the symptom, then pick tests that the causes would **answer differently**. A *discriminating test* is one whose result changes depending on which hypothesis is true. `ping` working fine does not discriminate an MTU black hole from "everything is healthy", because ping's packets are tiny.

Write each step as an **evidence trail** row: **claim** (what you suspect), **test** (what you run), **result** (what you saw, verbatim), **conclusion** (what that does to your list). A missing expected event counts as evidence, but it only says "consistent with", never "proves where".

When a result contradicts the leading hypothesis, you don't patch it with an excuse. You return to the list, strike it, and re-rank. If the fault is intermittent, one sample proves nothing, so you repeat the test and correlate results with time or with which destination you used.

```mermaid
flowchart TD
  S["Symptom plus artifacts"] --> L["List 2-4 candidate causes at different layers"]
  L --> T["Pick a discriminating test"]
  T --> R["Read the result"]
  R -->|"supports one, contradicts others"| C["Predict a fix, apply it, confirm"]
  R -->|"contradicts the leading guess"| L
  R -->|"noisy or intermittent"| M["Repeat, sample more, correlate with time"]
  M --> T
```

---

#### Worked example: the hang after ClientHello

A laptop at home on Wi-Fi (192.168.1.20) fetches `https://shop.example.net/` (server 203.0.113.10).

**Artifacts.**

```
$ curl -sS -o /dev/null -w 'dns %{time_namelookup}  connect %{time_connect}  tls %{time_appconnect}  first-byte %{time_starttransfer}  total %{time_total}\n' https://shop.example.net/
curl: (28) Operation timed out after 10001 milliseconds with 0 bytes received
dns 0.012  connect 0.044  tls 0.000  first-byte 0.000  total 10.001
```

```
capture on the laptop (relative sequence numbers)
1  192.168.1.20.51522 > 203.0.113.10.443  [S]   mss 1460
2  203.0.113.10.443 > 192.168.1.20.51522  [S.]  mss 1460
3  192.168.1.20.51522 > 203.0.113.10.443  [.]   ack 1
4  192.168.1.20.51522 > 203.0.113.10.443  [P.]  seq 1:518, len 517   (ClientHello)
5  203.0.113.10.443 > 192.168.1.20.51522  [.]   ack 518
   ... 10 seconds of silence; no ICMP messages at all
```

**Step 0: read the artifacts and list candidates.** The `curl` timings are cumulative. `connect 0.044` means TCP finished. `tls 0.000` means the handshake never completed, so the stall is in the "secure" phase. In the capture, packet 5 acknowledges byte 518, so the server's TCP received our whole hello. After that, nothing came back.

Candidates:

- **H1:** the Wi-Fi link is lossy.
- **H2:** the server's TLS side isn't answering.
- **H3:** full-size packets are dying on the path.
- Clock skew is dismissed on sight: it produces an explicit certificate error *after* a certificate arrives, and no certificate arrived.

The first plausible explanation is H2, because the last line curl printed was about TLS. We'll test it instead of trusting it.

**The evidence trail.**

| # | Claim | Test | Result | Conclusion |
| --- | --- | --- | --- | --- |
| 1 | H2: server TLS is broken | Run the identical `curl` from a phone hotspot | Finishes in 0.09 s, HTTP 200 | **H2 contradicted.** Same server, same hello, works from another path. The fault depends on the path from home. Revise. |
| 2 | H1: home Wi-Fi is lossy | 20 pings; wireless retry counter; repeat `curl` over an Ethernet cable | 0% loss, 31 ms average; 1.8% retries; the cable fetch hangs identically | **H1 out.** Cable removes Wi-Fi and the fault stays. Also, loss at 1.8% would hit the SYN and small packets too, and the handshake worked. |
| 3 | H3: packets above some size die | `ping -M do -s N 203.0.113.10` (on Linux, `-M do` sets the DF bit; N is payload bytes, +28 for IP and ICMP headers) | N=1472: 100% loss. 1400: 100% loss. 1372: 0% loss. 1373: 100% loss | **H3 supported.** Largest surviving packet is $1372 + 28 = 1400$ bytes, so path MTU is 1400. |
| 4 | Prediction from H3: if the host never sends or invites packets above 1400, curl succeeds | Set the laptop interface MTU to 1400, rerun `curl` | 0.21 s total, HTTP 200 | **Confirmed.** |

**Why row 3 and row 4 work.** The server's reply is a flight of full-size segments: $1460 + 20 + 20 = 1500$ bytes on the wire, which is more than 1400, so the first one dies. The small ClientHello and the handshake packets fit, which is why the connection looked healthy. In row 4, the laptop announces a smaller MSS in its SYN (the segment-size option from ch07), so the server sends segments that fit.

**What stays uncertain.** The capture shows no ICMP "fragmentation needed" message, which is consistent with a filter somewhere eating it. It doesn't prove *where* [Inference]. The test gave us the mechanism and a workaround, and the owner of the filtering device would have to fix it properly.

---

### Faded Example

Same method, different cause. A laptop that was off for a long time now fails to load an internal billing site.

```
$ curl -v https://billing.example.net/
* Connected to billing.example.net (198.51.100.7) port 443
* TLSv1.3 (IN), TLS handshake, Server hello (2)
* TLSv1.3 (IN), TLS handshake, Certificate (11)
* SSL certificate problem: certificate is not yet valid
curl: (60) SSL certificate problem: certificate is not yet valid

$ date
Thu Jan  1 00:03:12 UTC 2026

$ openssl s_client -connect billing.example.net:443 -servername billing.example.net </dev/null 2>/dev/null | openssl x509 -noout -dates -issuer
notBefore=Nov 20 00:00:00 2026 GMT
notAfter=Feb 18 23:59:59 2027 GMT
issuer=C=US, O=Example Trust, CN=Example Trust CA R3
```

A coworker's phone loads the same URL without complaint. Here is the partly filled trail:

| # | Claim | Test | Result | Conclusion |
| --- | --- | --- | --- | --- |
| 1 | D: the network is dropping packets | Read the `curl -v` log | Server hello and Certificate both arrived | D out: data flows both ways and the handshake got as far as certificate checking. |
| 2 | A: the server's certificate is invalid, **or** B: the laptop's clock is wrong | *(you fill in)* | *(you fill in)* | *(you fill in)* |
| 3 | C: a middlebox is substituting its own certificate | *(you fill in)* | *(you fill in)* | *(you fill in)* |
| 4 | Prediction and fix | *(you fill in)* | *(you fill in)* | *(you fill in)* |

> [!question]  
> Fill in rows 2 to 4: which artifacts separate A from B, what rules out C, and what single action should make `curl` succeed?

> [!check]- Answer & Why  
> **Row 2.** Compare `date` with the certificate's validity window. The laptop says Jan 1 2026, which is *before* `notBefore` (Nov 20 2026), so "not yet valid" is exactly what a correct validator would say about that clock. The phone, whose clock is correct, accepts the same certificate. A single certificate that is valid for one device and not another can't be a server fault. **Conclusion: B (wrong clock) wins over A.**
>
> **Row 3.** The issuer is the expected public CA (`Example Trust CA R3`). A substituting middlebox would typically present a different or unknown issuer, and the error would be "unknown issuer" or "unable to get local issuer certificate", not a date error. The date complaint comes after a chain that is otherwise acceptable. **Conclusion: C out.**
>
> **Row 4.** Prediction: if the clock is the only fault, resyncing it makes the identical command succeed with no other change. Resync it, for example by turning on automatic time sync through the Network Time Protocol (NTP, the service that lets a computer ask others for the correct time), then rerun `curl`.
>
> **Layer lesson:** the message appeared in TLS, but the fault is host configuration (a wrong clock). No network element is broken.

---

### Boundary Conditions & Failure Modes

- **Two faults at once.** Ruling out one hypothesis doesn't prove the other explains everything. After a fix, check that the *whole* symptom went away, not just part of it.
- **Evidence you can't see.** A capture on the client can't show what the server received. Absence of an ICMP message means "filtered or never sent", and you can't tell which from one side. Say so instead of claiming a location.
- **Measurement artifacts.** In a capture taken *inside* the host, you may see frames larger than the MTU (segmentation offload) or bad checksums (checksum offload). These are artifacts of where you captured, not faults. Confirm on the wire or by checking the NIC counters before chasing them.
- **Tests that destroy evidence.** Rebooting a router clears counters, tables, and the fault itself. Save the artifacts first.
- **Intermittent faults.** One clean sample doesn't clear a hypothesis. Repeat the test, record when it fails, and see whether failures line up with a destination, a time, or a load.
- **A test that all hypotheses predict.** If every candidate would give the same result, the test has taught you nothing. Choose a different one.

---

### Exit Check (Unassisted Problem & Transfer)

**Problem.** A laptop on home Wi-Fi loads `https://shop.example.net/` quickly about three times in four. The other loads take 5 seconds longer. The laptop's resolver is configured to wait 5 seconds for an answer before retrying. Artifacts:

```
eight consecutive curl runs: time_namelookup
0.011  0.012  5.021  0.010  0.011  5.018  0.012  0.011

For the same runs: connect-minus-dns about 0.03 s, tls-minus-connect about 0.04 s, first-byte-minus-tls about 0.05 s (all runs, no outliers)

wireless: RSSI -48 dBm, frame retries 1%
ss -ti, during slow loads: no retransmissions

10 x dig shop.example.net @192.168.1.1  (the router)   -> 4 timeouts
10 x dig shop.example.net @1.1.1.1      (public)       -> 0 timeouts
```

> [!question]  
> (a) What was your *first* plausible explanation, and which artifact contradicts it? (b) Name the failing layer and mechanism. (c) Rule out two alternatives, each with a specific artifact.

> [!check]- Answer & Why  
> **(a)** The first plausible guess is "flaky Wi-Fi", since the problem is intermittent and the laptop is wireless. It is contradicted by the 1% retry rate and the absence of TCP retransmissions, and by the fact that `1.1.1.1` over the *same radio* never times out.
>
> **(b)** Failing layer: application-level name resolution, specifically the router's DNS forwarding. About 40% of queries to the router time out, and each timeout costs the stub resolver's 5-second wait before it retries and succeeds. That matches the two 5.0-second `namelookup` outliers; every other phase is normal in every run.
>
> **(c) Alternatives ruled out.** *Lossy link:* queries to a different resolver over the same link never fail, and retries are low. *Slow server or TCP/TLS trouble:* the `connect`, `tls`, and `first-byte` differences are the same in slow and fast runs, so the extra time is entirely before the connection starts.
>
> **Why this tests revision:** the intermittent pattern invites a link-level guess, and the right move is to sample repeatedly (eight runs, ten digs) and compare resolvers instead of trusting one run.

> [!question]  
> **Transfer.** `curl https://app.example.com/` works. `curl https://203.0.113.10/` (the same server, by IP address) fails with `certificate subject name does not match target host name '203.0.113.10'`. `openssl s_client -connect 203.0.113.10:443` shows a certificate for `default.example.org`; adding `-servername app.example.com` shows the certificate for `app.example.com`, and verification returns code 0. Name the fault, the layer where it really lives, and one alternative you can rule out.

> [!check]- Answer & Why  
> **Fault.** The server hosts many sites behind one IP address and chooses a certificate using the name the client sends in the ClientHello (SNI). When you connect by IP, the client has no hostname to send, so the server presents its default certificate, which doesn't name `203.0.113.10`.
>
> **Layer.** The message appears in TLS, but the cause is *how the client named its target*. Nothing in the network or the server is broken.
>
> **Alternative ruled out.** "Untrusted or expired chain": with `-servername app.example.com`, verification returns code 0, and the error is a name mismatch, not an issuer or date problem. The discriminating test was the same server queried with and without the name.

---

### Retention Anchors

**Decision triggers**

- An error message names a layer: treat it as *where the program gave up*, and write at least two candidate causes at different layers before testing.
- Handshake completes but the next big thing hangs: suspect size-dependent loss and run a DF-bit size probe.
- Certificate error with a healthy connection: compare the host clock to the certificate window before blaming the server.
- Slowness that comes and goes: take repeated samples per phase and see which phase carries the outliers.
- A result contradicts your leading guess: strike it, re-rank, and do not rescue it with an extra assumption.

**Invariants**

- Every trail row has claim, test, result, conclusion.
- A good test gives *different* results under different hypotheses.
- A confirmed prediction (a fix that works) is stronger evidence than a plausible story.

**Error traps**

- Believing the fault lives in the layer named by the error message.
- Accepting the first plausible explanation without a test that could refute it.
- Reading "no ICMP seen" as proof of a filter at a particular spot.
- Trusting host-local captures that show oversized frames or bad checksums.
