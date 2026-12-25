## What TLS Hides and What It Shows

*Refresher (ch03.it02):* a flow record says who talked to whom, when, and how many bytes moved each way, but nothing about what was said.

### Advance Organizer

Process logs show what ran, cloud audit logs show which API calls were made, and flow records show which machines talked. **TLS** (Transport Layer Security) is the standard way programs encrypt a network connection, and attackers use it too.

This unit answers one question: **what can you still learn from an encrypted connection, and how far can you trust it?**

Two assumptions apply throughout. TLS runs over TCP, the ordinary connection-based transport. The log formats are simplified for teaching and do not copy any one product.

A **passive sensor** receives a copy of the network traffic. It does not change the traffic, answer it, or hold any secrets of either side.

> [!question] Entry Prediction  
> A program on your server sends a file over TLS 1.3 (the newest TLS version) to `203.0.113.50`. Which of these can a passive sensor read?
>
> (a) destination IP address (b) the server name the client asked for (c) the server's identity document, called a certificate (d) the file contents (e) the number of bytes
>
> Then decide: if the requested name is `updates.example.com`, did the file go to your real update server?

> [!check]- Answer & Why  
> **Readable:** (a), (b), and (e). **Hidden:** (c) and (d).
>
> The network needs the IP address to deliver packets, and anyone can count packet sizes. The name travels in the client's first message, before encryption starts. TLS 1.3 starts encrypting before the certificate is sent.
>
> **No**, the name does not show where the file went. The client program writes that name itself and can write anything. If you answered "yes", that is the main idea this unit repairs.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Five records from one intrusion

`web-07` is a cloud virtual machine at `10.0.4.17`. It runs a Java web service and has a virtual machine instance role. All times are UTC.

**A. Process tree (from execve events)**

```text
2026-12-11T06:00:02.000Z pid=2210 ppid=1    user=app exe=/usr/bin/java
2026-12-18T02:14:07.380Z pid=5120 ppid=2210 user=app exe=/usr/bin/dash argv="sh -c '/tmp/.c/agent; rm -f /tmp/.c/cfg'"
2026-12-18T02:14:07.391Z pid=5121 ppid=5120 user=app exe=/tmp/.c/agent argv="agent"
```

**B. DNS log**

```json
{"ts":"2026-12-18T01:00:03Z","src":"10.0.4.17","qname":"updates.example.com","qtype":"A","rcode":"NOERROR","answer":["198.51.100.20"]}
```

**C. TLS sensor log**

```json
{"ts":"2026-12-18T02:14:09Z","src":"10.0.4.17","sport":51844,"dst":"203.0.113.50","dport":443,"tls_version":"1.3","sni":"updates.example.com","cert_names":null,"cert_issuer":null}
```

**D. Flow record**

```json
{"start":"2026-12-18T02:14:09Z","end":"2026-12-18T02:16:41Z","src":"10.0.4.17","sport":51844,"dst":"203.0.113.50","dport":443,"proto":"tcp","bytes_out":48213000,"bytes_in":31400}
```

**E. Cloud API audit log**

```json
{"eventTime":"2026-12-18T02:21:55Z","eventName":"AssumeRole","userIdentity":{"type":"AssumedRole","arn":"arn:aws:sts::111122223333:assumed-role/web-app-role/i-0a1b2c3d4e5f67890"},"sourceIPAddress":"203.0.113.50","requestParameters":{"roleArn":"arn:aws:iam::111122223333:role/backup-reader","roleSessionName":"sync"}}
```

Record C has a field called `sni` and two empty certificate fields. The next step explains both.

#### Step 2: What happens on the wire

A TLS connection opens with a **handshake**: a short exchange in which the two sides agree on secret keys. A **key** is a value used to scramble and unscramble data. Everything sent after the keys take effect is the **encrypted payload** or encrypted handshake, unreadable to your sensor.

Two handshake items matter most:

- **Server Name Indication (SNI):** a field in the client's opening message (the *ClientHello*) naming the site it wants. One IP address can host many sites, so the server needs this to choose the right certificate.
- **Server certificate:** a signed document that ties the server's public key to one or more names. The **issuer** is whoever signed it. A **self-signed** certificate was signed by its own holder, so no outside party vouches for the name.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over C,S: TLS 1.2 full handshake
    C->>S: ClientHello with SNI (READABLE)
    S-->>C: ServerHello (READABLE)
    S-->>C: Certificate (READABLE)
    S-->>C: Server key material (READABLE)
    C->>S: Client key material (READABLE)
    Note over C,S: Encryption switches on
    C->>S: Finished (HIDDEN)
    S-->>C: Finished (HIDDEN)
    C->>S: Application data (HIDDEN)
    S-->>C: Application data (HIDDEN)
```

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over C,S: TLS 1.3 full handshake
    C->>S: ClientHello with SNI and key material (READABLE)
    S-->>C: ServerHello with key material (READABLE)
    Note over C,S: Encryption switches on
    S-->>C: Server settings (HIDDEN)
    S-->>C: Certificate (HIDDEN)
    S-->>C: Proof of key and Finished (HIDDEN)
    C->>S: Finished (HIDDEN)
    C->>S: Application data (HIDDEN)
    S-->>C: Application data (HIDDEN)
```

| What you want to know | TLS 1.2, passive | TLS 1.3, passive | Who sets the value |
| --- | --- | --- | --- |
| IP addresses and ports | Read | Read | Endpoints and network |
| Byte counts, start, duration | Read | Read | Observed by sensor |
| SNI | Read, if sent | Read, if sent and not hidden by ECH (below) | **Client** |
| Negotiated TLS version | Read | Read | Server picks |
| Server certificate | Read on a full handshake | **Hidden** | Server |
| Client certificate, if requested | Read | **Hidden** | Client |
| Paths, commands, files, passwords | Hidden | Hidden | Endpoints |

#### Step 3: The invariant

1. **Visibility:** a passive sensor can read handshake fields sent *before* encryption switches on. TLS 1.3 switches it on earlier.
2. **Trust:** *readable* does not mean *verified*. SNI is what the client asked for. The certificate is what the server presented. The destination IP is where the packets were addressed.

---

### First-Principles Mechanism & Misconceptions

#### Why the first message is readable

Encryption needs a shared secret. When the client sends its first message, the two sides do not have one yet. Each side must first send public **key material**, from which both can compute the same secret while an onlooker cannot.

- **TLS 1.3:** the client sends its key material in the very first message. The server can therefore compute the secret immediately and encrypt everything after ServerHello, including the certificate.
- **TLS 1.2:** the certificate is sent before the key exchange finishes, so it goes in the clear.

#### Boundary conditions

- **No SNI.** A client that connects to a bare IP address normally sends none. Some software omits it for other reasons. Absence alone is not proof of malice.
- **Resumed sessions.** A client that reconnects can reuse earlier secrets. No certificate is sent then, in either version.
- **Encrypted Client Hello (ECH).** This extension to TLS 1.3 became a Proposed Standard, RFC 9849, in March 2026. The server side publishes a public key in advance, which lets the client encrypt its real opening message. What you can read is an outer message holding harmless stand-in values, so the SNI you log may be a provider's general name. ECH works only when both sides support it. [draft ietf tls esni +2](https://datatracker.ietf.org/doc/draft-ietf-tls-esni/)
- **TLS inspection proxy.** A device that ends the client's connection and opens a second one to the server can read contents. It is an active participant, not a passive sensor.

#### Misconception 1: "Encrypted traffic gives a defender nothing"

> [!question] Predict  
> Using records C and D only, and decrypting nothing, list what you know.

> [!check]- Answer & Why  
> **Refute:** you know the source, destination, port, TLS version, requested name, start time, a duration of 152 seconds, and that about 48 MB left the host.
>
> **Repair:** encryption removes *content*. It leaves *who, where, when, how much*, and part of the opening exchange. Those are enough to join this connection to process, DNS, and cloud records.

#### Misconception 2: "SNI proves which server was reached"

> [!question] Predict  
> What will a sensor log as SNI and destination for this command?
>
> 
>
```bash
# --resolve: use this IP for this name, without asking DNS
# --insecure: do not check the server's certificate
curl --insecure --resolve updates.example.com:443:203.0.113.50 https://updates.example.com/
```

> [!check]- Answer & Why  
> **SNI:** `updates.example.com`. **Destination:** `203.0.113.50`. The command also makes no DNS query for that name.
>
> **Refute:** the SNI is text the client chose. Nothing forces it to match the machine at the other end.
>
> **Repair:** treat SNI as a *claim* and test it against other evidence: what DNS told this host, the certificate if readable, and who operates the IP. Even a truthful SNI does not reveal which page or action was requested inside the encrypted channel.

#### Misconception 3: "Block the bad IP and file hash, and we are covered"

> [!question] Predict  
> You block `203.0.113.50` and the hash of `/tmp/.c/agent`. The attacker returns tomorrow. What must they change?

> [!check]- Answer & Why  
> **Refute:** only cheap things. They can rent another address and rebuild the program, which changes its hash. A blocklist stops the *same* artifacts, not the same attack.
>
> **Repair:** keep blocklists as short-term containment, and detect behavior that is harder to change. The "Pyramid of Pain" is a common name for ranking indicators by how much trouble it costs an attacker to change them. Hashes and IP addresses rank low. Behavior such as "a web service starts a shell, which starts a program that opens an outbound connection" ranks high.

---

### Worked Example: Reading the Incident

**1. Join C to D on the five-tuple.** Both have the same addresses, ports, and protocol at the same time. *Why:* this is a strong join key, so both records describe one connection.

**2. Check the version before reading empty fields.** It is TLS 1.3, so `cert_names: null` is expected. *Why:* null here means "the sensor could not read it", not "the server had none".

**3. Label the SNI as a claim.** The client asked for `updates.example.com`. *Why:* the client wrote it.

**4. Test the claim against B.** DNS answered `198.51.100.20`, but the connection went to `203.0.113.50`. *Why:* a genuine update client would normally connect to an address it had been given. The claim is **unsupported**.

**5. Match A by time.** `agent` started about 2 seconds before the connection. *Why it is only an inference:* neither record C nor D names a process.

**6. Join E on the IP address.** The instance role of `web-07` was used from `203.0.113.50` to assume `backup-reader`. *Why:* instance role credentials used from an outside address indicate off-instance credential use, assuming that address is not one of your own.

| Confidence | Statement |
| --- | --- |
| **Observed** | Java started a shell, which ran a program from `/tmp`. |
| **Observed** | `web-07` sent about 48 MB to `203.0.113.50`. |
| **Observed** | The `web-app-role` session for this instance was used from that address. |
| **Inference** | `agent` opened the connection. |
| **Inference** | The Java service was exploited, and credentials left the host. |
| **Unknown** | What the 48 MB contained, and which flaw let the attacker in. |

> [!question] Faded Example: your turn
>
> 
>
```json
{"ts":"2026-12-19T11:40:02Z","src":"10.0.7.5","dst":"198.51.100.99","dport":443,"tls_version":"1.2","resumed":false,"sni":"api.example.net","cert_names":["api.example.net"],"cert_issuer":"api.example.net","cert_self_signed":true}
```
>
> DNS for `10.0.7.5`, one minute earlier: `api.example.net` answered `192.0.2.10`.
>
> Step 1 (done): TLS 1.2 with a full handshake, so the certificate is readable.  
> Step 2: What does the certificate establish?  
> Step 3: What does DNS say about the SNI claim?  
> Step 4: Write one observed statement and one unknown.

> [!check]- Answer & Why  
> **Step 2:** very little. The name matches, but the certificate is self-signed, so its holder could have typed any name into it.
>
> **Step 3:** unsupported. DNS gave `192.0.2.10`, and the connection went to `198.51.100.99`.
>
> **Step 4:** *Observed:* `10.0.7.5` connected to `198.51.100.99`, asked for `api.example.net`, and received a self-signed certificate. *Unknown:* who runs that server and what was sent.
>
> **Why it matters:** a matching name in two attacker-controllable places is not two independent confirmations.

---

### Contrasting Cases

All three connections ask for `updates.example.com`.

|  | Case 1 | Case 2 | Case 3 |
| --- | --- | --- | --- |
| Version | 1.2, full | 1.2, full | 1.3, full |
| Certificate seen | Right name, trusted public issuer, passes validation | Right name, self-signed | Not visible |
| Destination in DNS answers? | Yes | No | No |
| Reading | Evidence agrees | Two warning signs | One warning sign, and the certificate cannot help |

"Evidence agrees" does not mean "safe". It shows nothing about what was sent.

**Non-example:** a log line that shows `POST /upload?file=payroll.csv` for an HTTPS connection did not come from a passive TLS sensor. Something with access to the decrypted data produced it, such as the server itself or an inspection proxy.

---

### From Reading to Detecting

#### A small streaming check

A **streaming** check handles records one at a time as they arrive. This one asks: *did this host's DNS ever give it this IP address for the name it is now claiming?* It assumes each JSON line has a `type` field.

```python
import json, sys
from datetime import datetime, timedelta

LOOKBACK = timedelta(hours=24)   # how long a DNS answer stays usable
seen = {}                        # lookup index: (host, name, ip) -> last answer time

for line in sys.stdin:           # one record per line, oldest first
    e = json.loads(line)
    t = datetime.fromisoformat(e["ts"].replace("Z", "+00:00"))

    if e["type"] == "dns":
        name = e["qname"].lower().rstrip(".")    # same spelling on both sides
        for ip in e["answer"]:
            seen[(e["src"], name, ip)] = t       # remember what DNS said

    elif e["type"] == "tls":
        if not e.get("sni"):
            continue                             # no claim to test
        key = (e["src"], e["sni"].lower(), e["dst"])   # join key
        last = seen.get(key)
        if last is None or t - last > LOOKBACK:  # time-bounded match
            print("ALERT sni_not_backed_by_dns", e["ts"], *key)
```

On records B and C it raises an alert, because no entry exists for `203.0.113.50`.

**Known causes of false alerts:**

- The host used a resolver you do not log, or a local hosts file.
- The host kept an answer longer than the lookback window.
- A DNS record was lost, or arrived after its TLS record. Delivery delay means a real pipeline should wait briefly before judging.
- ECH put a provider's stand-in name in the SNI.

#### How many alerts are real?

Assume these illustrative daily figures: 1,000,000 TLS connections, 20 malicious, recall 80%, false positive rate 0.1%.

- True positives: $0.80 \times 20 = 16$
- False positives: $0.001 \times 999{,}980 \approx 1{,}000$
- Precision: $16 / (16 + 1{,}000) \approx 1.6\%$

About 63 of every 64 alerts are false. Analysts will soon stop trusting the rule.

> [!question] Faded calculation  
> You now also require that the same host started a child of a service program in the previous 10 seconds. Recall falls to 70% and the false positive rate falls to 0.002%. Find the precision. What did you give up?

> [!check]- Answer & Why  
> True positives: $0.70 \times 20 = 14$. False positives: $0.00002 \times 999{,}980 \approx 20$. Precision: $14 / 34 \approx 41\%$.
>
> You gave up 2 of the 20 malicious connections (recall fell from 16 caught to 14).
>
> **Why it works:** the process log helped because it was *joined* by host and time to narrow the condition. Collecting more logs without consistent field names, a join, and a picture of normal behavior only adds volume.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why the server certificate is readable in TLS 1.2 but not in TLS 1.3. Then explain why SNI is readable in both (without ECH).

> [!check]- Answer & Why  
> TLS 1.3 clients send key material in the first message, so encryption can start right after ServerHello, before the certificate. TLS 1.2 sends the certificate before the key exchange finishes. SNI sits in the first message, when no shared secret exists yet. The key idea is **timing relative to encryption**.

> [!question] 2. Discrimination  
> A TLS 1.2 record shows `"resumed": true` and `"cert_names": null`. A colleague says, "No certificate, so this is malicious." Respond.

> [!check]- Answer & Why  
> A resumed session reuses earlier secrets and sends no certificate, so null is expected. Look for the earlier full handshake between the same client and server, then test the SNI against DNS. An empty field means something only after you know whether it *should* have been filled.

> [!question] 3. Novel transfer  
> A build server connects to `192.0.2.77:443` using TLS 1.3 with no SNI, and you find no DNS answer containing that address. State what you know and what you do not. Does the script above alert? If an attacker knew your rule, what follows?

> [!check]- Answer & Why  
> **Known:** the connection, its timing and size, the version, and the lack of SNI and matching DNS answer. **Unknown:** the server's identity (the certificate is hidden) and the contents.
>
> The script **does not alert**, because it skips records without SNI. An attacker can evade it by connecting to a bare IP. Add a second rule for outbound connections with no SNI and no matching DNS answer, then measure its false positive rate on your normal traffic before enabling alerts. A rule is only as evasion-resistant as the cases it does not skip.

> [!question] 4. Spiral link: blind spots  
> Link flow records (ch03.it02) and host sensor gaps (ch01.it05). For record A and for record C, name one thing each cannot tell you. Why does the host log not simply fill the TLS gap?

> [!check]- Answer & Why  
> **A** shows that `agent` ran, but not what it sent. It can also miss events under load. **C** shows a connection, but not which process made it or what it carried. Execve records hold the arguments given at program start, not data the program later reads and sends. Combining sources narrows the explanations but does not remove every blind spot.

> [!question] 5. Containment rehearsal  
> You have just seen records A to E and the intrusion may still be active. Order your first moves. Choose from: power off `web-07`; cut its network access while leaving it running; revoke existing sessions for `web-app-role` and `backup-reader`; block `203.0.113.50` at your network edge.

> [!check]- Answer & Why
>
> 1. **Cut the network access of `web-07` but keep it running.** This stops further traffic from the host and preserves the running processes and memory. Confirm that already-open connections are actually dropped, because some cloud firewall changes leave them running.
> 2. **Revoke the existing sessions of both roles**, in quick succession with step 1. The stolen credentials work from the attacker's own machine, so isolating your host does not stop them. Expect legitimate users of these roles to be disrupted.
> 3. **Then preserve evidence and scope:** capture process and memory state, and review what `backup-reader` did.
>
> Blocking the IP is a reasonable extra step, but it does not stop cloud API calls made from that address to your provider, since those never cross your network edge.
>
> **Why not power off first:** it destroys volatile evidence and leaves the stolen credentials valid until they expire or are revoked. Removing the program and closing the original flaw come after containment.

---

### Retention Anchors

**Primitives**

- **Handshake:** the opening exchange that sets up encryption.
- **SNI:** the server name the client asks for, readable unless ECH hides it.
- **Server certificate:** passively readable on a full TLS 1.2 handshake, hidden in TLS 1.3.
- **Payload:** hidden from a passive sensor in both.

**Causal edges**

- No shared secret yet → first message is readable.
- Key material sent in the first TLS 1.3 message → earlier encryption → hidden certificate.
- Client writes SNI → SNI is a claim → test it against DNS, certificate, and destination.
- Narrower joined condition → fewer false positives → higher precision, possibly lower recall.

**Refuted**

- ✗ "Encryption leaves nothing to work with." Metadata and part of the handshake remain.
- ✗ "SNI proves the destination." It records what was requested.
- ✗ "IP and hash blocks are durable detection." Attackers change them cheaply.
- ✗ "More logs means more signal." Signal comes from joins and baselines.
- ✗ "Kill the host first." Isolate it, and revoke what has already left it.
