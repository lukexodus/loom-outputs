## Fingerprinting the Client Handshake

> [Unverified] This label covers the whole unit, because parts of it are inferred or invented for teaching. All logs, hosts, counts and programs are constructed. Sentences marked [Inference] are reasoning, not sourced fact. Fingerprint values were computed from the constructed inputs with a short script that follows the published definitions, not with an official tool.

### Advance Organizer

You are investigating encrypted traffic leaving your network. You cannot read the content, and the attacker can rename programs and move servers. **What else can you observe about the client software that opened a connection?**

Two refreshers come first:

- **What TLS shows:** TLS encrypts the content, but the client's opening message, including the server name (SNI), normally crosses the network readable.
- **Names lie:** `comm` and `argv` are self-reported, while executable path and file hash are harder evidence that answer narrower questions.

One new term is needed. A **TLS library** is reusable code that a program calls to do TLS for it, so the program's author does not write TLS from scratch.

This unit builds in order. You need the **offer list** before you can understand a **fingerprint**, and you need the fingerprint before you can understand a **collision**.

> [!question] Entry Prediction  
> A malicious program connects to `updates.cdn-sync.example`. Which of these changes would alter how its opening TLS message "looks"?
>
> 1. The attacker moves to a new domain name.
> 2. The program connects to a bare IP address instead of a name.
> 3. The attacker rebuilds the program with a different TLS library.
>
> Write down yes or no for each.

> [!check]- Answer & Why
>
> 1. **Normally no.** The name's text changes, but the standard fingerprints do not include that text.
> 2. **Yes.** The server name field is normally left out, so the list of fields changes.
> 3. **Usually yes.** A different library usually offers different options, though this is not guaranteed.
>
> The fingerprint describes **how the client asks**, not **whom it asks**.

### Intuition to Formalism (Concreteness Fading)

#### The scene: three records

```json
{"src":"exec","ts":"2026-12-14T03:14:05Z","host_ip":"10.0.4.17","pid":4121,"ppid":880,"comm":"sh","exe":"/usr/bin/dash"}
{"src":"exec","ts":"2026-12-14T03:14:06Z","host_ip":"10.0.4.17","pid":4122,"ppid":4121,"comm":"apt-get","exe":"/tmp/.cache/apt-get"}
{"src":"tls","ts":"2026-12-14T03:14:07Z","orig_ip":"10.0.4.17","dst_ip":"203.0.113.50","dst_port":443,"sni":"updates.cdn-sync.example","ja4":"t13d0507h2_c96ac5133cd7_5e6a61e7dae5"}
{"src":"cloud","eventTime":"2026-12-14T03:16:40Z","eventName":"AssumeRole","sourceIPAddress":"198.51.100.23","caller":"web-instance-role","roleArn":"arn:aws:iam::111122223333:role/backup-reader","roleSessionName":"sync"}
```

The first two are process records, the third describes a connection, and the fourth is a cloud audit record. They are simplified, and the collector has added `host_ip` to the process records.

Read them in order:

1. Process 880 (say it is the web server) started a shell, and the shell started something calling itself `apt-get` from `/tmp`. The name says "package manager", but the path says otherwise.
2. One second later, the same host IP opened a TLS connection. This time-bounded match fits, but it does **not** prove that process 4122 made the connection.
3. Later, the web server's instance role was used from an outside address to assume another role. Your network sensor has no `ja4` for that call, because it did not cross your network.

What is that `ja4` string?

#### Concept 1: the ClientHello offer list

The first TLS message a client sends is the **ClientHello**. It works like a menu of everything the client is able to do. We call that menu the **offer list**.

Here is a deliberately small one (real ones are usually longer). The values are written in hexadecimal, the base-16 notation you saw in hex-encoded audit fields.

| Field | Plain meaning | Our client offers |
| --- | --- | --- |
| Version | Newest TLS version supported | TLS 1.3 |
| Cipher suites | Encryption recipes it can use | `1301 1302 1303 c02f c030` |
| Extensions | Optional add-on fields, each with a type number | `0000 000a 000b 000d 0010 002b 0033` |
| Supported groups | Key-exchange options | `001d 0017` |
| Point formats | A legacy key-encoding option | `00` |
| Signature algorithms | How it can check the server's signature | `0403 0804 0401` |
| ALPN | Which application protocol it wants to speak | `h2` (HTTP/2) |

Two extension numbers matter most here: `0000` is SNI (the server name) and `0010` is ALPN.

> [!question] Checkpoint  
> Is the offer list chosen by the server or by the client? Is it sent before or after encryption starts?

> [!check]- Answer & Why  
> The **client** chooses it and sends it **before** encryption is set up, because the two sides have not yet agreed how to encrypt. That is why a network sensor can read it.

#### Concept 2: the TLS client fingerprint

Comparing long lists by eye is slow. A **TLS client fingerprint** condenses selected parts of the offer list into a short string. You already know that a file hash turns a file into a short value. This applies the same idea to a menu of options.

Two methods are common.

**JA3** joins five things, version, ciphers, extensions, elliptic curves (the supported groups) and curve formats, **in the order sent**, then applies the MD5 hash. Salesforce archived its JA3 repository in May 2025, but you may still meet JA3 values in logs. [github](https://github.com/salesforce/ja3)

**Worked example (JA3):**

1. Convert each hex value to decimal. For example, `1301` becomes `4865`, and TLS's older version field `0303` becomes `771`.
2. Join values with `-` and fields with `,`, keeping the original order:  
   `771,4865-4866-4867-49199-49200,0-10-11-13-16-43-51,29-23,0`
3. Hash the string: `c6bd763d890627902307abe2c7e6a8ea`

**JA4** has three parts, `a_b_c`. Under its published definition: [raw.githubusercontent.com](https://raw.githubusercontent.com/FoxIO-LLC/ja4/v0.18.2/technical_details/JA4.md)

| Part | How to build it | Why it is built this way | Result |
| --- | --- | --- | --- |
| a: `t` | TCP (`q` would mean QUIC, which carries TLS over UDP) | Records the transport | `t` |
| a: `13` | Newest offered version | Readable at a glance | `13` |
| a: `d` | SNI present (`i` if absent) | Name-based or not | `d` |
| a: `05` | Count the ciphers | Survives without a lookup | `05` |
| a: `07` | Count the extensions, including SNI and ALPN | Same | `07` |
| a: `h2` | First and last character of first ALPN value | Hints at the protocol | `h2` |
| b | **Sort** ciphers, SHA-256 hash, keep 12 characters | Order no longer matters | `c96ac5133cd7` |
| c | **Sort** extensions, **remove `0000` and `0010`**, append signature algorithms in sent order, hash, keep 12 | Order of extensions no longer matters | `5e6a61e7dae5` |

The result is `t13d0507h2_c96ac5133cd7_5e6a61e7dae5`, the value in the TLS record above.

Both methods ignore GREASE values. GREASE values are random-looking dummy entries that clients add so that servers keep tolerating unfamiliar options. [raw.githubusercontent.com](https://raw.githubusercontent.com/FoxIO-LLC/ja4/v0.18.2/technical_details/JA4.md)

> [!question] Faded Example: build part a yourself  
> TCP. Newest version TLS 1.3. No SNI. Three real cipher suites plus one GREASE value. Five real extensions (one is ALPN, first value `h2`) plus one GREASE extension. What is JA4 part a?

> [!check]- Answer & Why  
> `t13i0305h2`. The missing SNI gives `i`. GREASE is not counted, so the counts are `03` and `05`. ALPN is counted in part a even though it is removed from the list hashed in part c.

#### From picture to rule

(svg-free structural view: which inputs reach which fingerprint)

```mermaid
flowchart LR
    CH["ClientHello offer list"]
    CH --> A["Cipher and extension type numbers"]
    CH --> B["Supported groups and point formats"]
    CH --> C["Signature algorithms and first ALPN value"]
    CH --> D["Server name text"]
    A -->|"in sent order"| J3["JA3"]
    B --> J3
    A -->|"sorted and counted"| J4["JA4"]
    C --> J4
    D --> N["Used by neither"]
```

**The abstract rule:**

$$
\text{fingerprint} = f(\text{selected parts of the ClientHello})
$$

**If a selected input changes, expect the fingerprint to change. If only unselected things change, it stays the same.** The destination IP, the program's name and the file hash are not inputs.

### First-Principles Mechanism & Misconceptions

#### Why it works, and where it stops

A program's author usually calls a TLS library and accepts its default options. [Inference] The offer list therefore tends to reflect the **library, its version and its settings** more than the program's purpose.

That causal chain explains both the value and the limits:

- **Stable across servers:** moving infrastructure does not touch the library's defaults.
- **Changes without an attack:** a library update can change what a legitimate program offers.
- **Chosen by the client:** like `argv`, it is something the client says about itself. It is read from the wire rather than from the process, but a determined client can still choose what to say.
- **Order can be deliberately shuffled:** Chrome randomizes extension order, and JA4's sorting keeps that from changing the fingerprint. [docs.netcap.io](https://docs.netcap.io/master/tls-fingerprinting)
- **Only what the sensor sees:** [Inference] with Encrypted Client Hello (an option that encrypts an inner ClientHello), a passive sensor can fingerprint only the readable outer one.

#### Concept 3: fingerprint collision

A **fingerprint collision** happens when different programs produce the same fingerprint. The main cause is not bad luck in the hash. The inputs really are the same, often because clients share a TLS library. [blog.gcrawlai.com](https://blog.gcrawlai.com/ja3-ja4-tls-fingerprints-explained/)

> [!question] Predict  
> A colleague says: "This JA4 was seen in a malware sample, so it identifies that malware family. Alert on it and you will only catch that malware." Do you agree? What could break the claim?

> [!check]- Answer & Why  
> **Refute.** A TLS fingerprint does not uniquely identify a malware family. If the malware uses an ordinary library with default settings, every legitimate program built the same way can match. In our scene, the company's inventory agent on `10.0.7.8` sends exactly the same `ja4` to `inventory.corp.example`.
>
> **Repair.** Read a match as "this client's handshake is consistent with that sample". Then look for independent evidence, such as which executable ran on the host.

#### Quantify the alert fatigue

Suppose one constructed day has 2,000,000 TLS connections. The fingerprint matches 20,000 of them, and only 4 come from the implant.

$$
\text{precision} = \frac{4}{20{,}000} = 0.02\%
$$

$$
\text{false positive rate} = \frac{19{,}996}{1{,}999{,}996} \approx 1.0\%
$$

A 1% false positive rate sounds small. At 10 minutes per alert, however, 19,996 false alerts need about 3,333 analyst hours for one day of traffic. The cause is the tiny base rate.

Now add one condition: **the same host ran something from `/tmp` or `/dev/shm` in the previous 60 seconds.** Say this leaves 9 alerts, including all 4 true ones, because cron relaunched the implant before each connection.

$$
\text{precision} = \frac{4}{9} \approx 44\%
$$

The improvement came from **one relevant, joinable piece of evidence**, not from more data. Collecting every handshake byte and every log would not help by itself. You need named fields you can filter on, a way to join them, and a record of what is normal on each host.

#### Turn it into a streaming rule

A **streaming** rule checks events as they arrive instead of searching stored logs later. Read this program line by line.

```python
import json, sys
from datetime import datetime, timedelta

WATCH = {"t13d0507h2_c96ac5133cd7_5e6a61e7dae5"}  # fingerprint under investigation
WINDOW = timedelta(seconds=60)
temp_execs = {}  # lookup index: host IP -> list of (time, exe path)

def when(event):
    return datetime.fromisoformat(event["ts"].replace("Z", "+00:00"))

for line in sys.stdin:  # one JSON event per line
    e = json.loads(line)
    if e["src"] == "exec" and e["exe"].startswith(("/tmp/", "/dev/shm/")):
        temp_execs.setdefault(e["host_ip"], []).append((when(e), e["exe"]))
    elif e["src"] == "tls" and e["ja4"] in WATCH:
        for started, exe in temp_execs.get(e["orig_ip"], []):
            if timedelta(0) <= when(e) - started <= WINDOW:
                print("ALERT", e["ts"], e["orig_ip"], e["sni"], exe)
                break
```

On the scene's records it alerts for `10.0.4.17` and stays silent for the inventory agent.

It has real limits. It assumes the exec record **arrives** before the TLS record, so delivery delay can cause a miss. It never discards old entries, so its memory keeps growing. Dropped eBPF events leave it blind.

#### Detection as code

**Detection as code** means keeping a rule in a reviewable file with its requirements, limits and tests.

```yaml
rule: temp-exec-then-watched-ja4
version: 1
requires:
  exec: [ts, host_ip, exe]
  tls: [ts, orig_ip, ja4, sni]
logic: watched ja4, same host IP, temp-directory exec 0 to 60 s earlier
false_positives: installers or updaters that run from /tmp on hosts using this library
known_misses:
  - implant launched more than 60 s before connecting
  - implant installed outside /tmp and /dev/shm
  - implant changes its offer list
tests:
  - {case: temp exec 1 s before matching TLS, expect: alert}
  - {case: inventory agent with same ja4, expect: silent}
  - {case: temp exec 10 min before matching TLS, expect: silent}
```

#### Durability: why a fingerprint blocklist is not enough

A **blocklist** is a fixed list of bad values. It is tempting to believe that blocking known hashes, IPs or fingerprints gives lasting detection.

The **Pyramid of Pain** ranks clues by how costly they are for an attacker to change. It runs from file hashes at the fragile bottom, through IP addresses, domains, artifacts and tools, to the attacker's techniques at the top. [rfc-editor](https://www.rfc-editor.org/rfc/rfc9424.html)

[Inference] A TLS fingerprint usually costs more to change than an IP address, but much less than changing what the attacker needs to *do*. Ready-made tooling exists: the uTLS library can imitate popular browsers or randomize its handshake. [sources.debian.org](https://sources.debian.org/src/golang-refraction-networking-utls/1.2.1-2/README.md)

So a static fingerprint list is a useful lead, not a durable defence. The path-based condition above is also easy to evade by installing elsewhere, which is why the rule records its misses.

#### Containment rehearsal

> [!question] What do you do first?  
> The rule fires on `web-07` (`10.0.4.17`). The role-assumption record appears two minutes later. A teammate says: "Terminate the server now." What order do you propose?

> [!check]- Answer & Why  
> Do not start by killing the host. Move quickly, in this order:
>
> 1. **Check the match.** Confirm the executable and rule out a legitimate program sharing the fingerprint.
> 2. **Restrict the host's network traffic**, keeping only the access responders need. This limits the attacker while the machine's state survives.
> 3. **Revoke the exposed cloud sessions**, both the instance role's and the assumed `backup-reader` role's. [Inference] Credentials already copied elsewhere do not depend on the running process, so terminating the server does not by itself stop their use.
> 4. **Preserve evidence**: running processes, memory, the `/tmp` file and its hash.
> 5. **Remove persistence and rebuild**, after you know how the web server was first exploited.
>
> Terminating first destroys evidence held in memory and can leave the outside credential use untouched. With active theft in progress, steps 2 and 3 can run in parallel. With only a fingerprint match and no other evidence, investigate before disrupting anything.

### Contrasting Cases

> [!question] Predict before opening  
> Start with our teaching client. For each change, say whether JA3 changes, whether JA4 changes, both or neither.
>
> 1. New destination domain
> 2. Bare IP with no SNI
> 3. Extensions shuffled
> 4. One cipher removed
> 5. ALPN changed from `h2` to `http/1.1`
> 6. Signature algorithms reordered
> 7. Different TLS library with a different offer list

> [!check]- Answer & Why  
> Baseline: JA3 `c6bd763d…`, JA4 `t13d0507h2_c96ac5133cd7_5e6a61e7dae5`
>
| Change | JA3 | JA4 | Why |
| --- | --- | --- | --- |
| 1. New domain | same | same | Name text is not an input |
| 2. Bare IP | `327f315d…` | `t13i0506h2_c96ac5133cd7_5e6a61e7dae5` | The SNI extension disappears |
| 3. Shuffle extensions | `67756023…` | same | Only JA4 sorts |
| 4. Remove a cipher | `a7078755…` | `t13d0407h2_77f0cd3447db_5e6a61e7dae5` | Both include the cipher list |
| 5. ALPN value | same | `t13d0507h1_c96ac5133cd7_5e6a61e7dae5` | JA3 sees only that ALPN exists |
| 6. Reorder signature algorithms | same | `t13d0507h2_c96ac5133cd7_ddeebf46859f` | JA3 ignores them, JA4 keeps their order |
| 7. Different library | `418e2167…` | `t13d0710h1_04ca88ad2b9b_2ef03f8dbe49` | Many inputs differ |
>
> The standard that defines SNI (RFC 6066) does not allow a literal IP address as the server name. A client can still connect to any IP while sending a name, so `d` does not prove that DNS was used.

**The non-example:** renaming `/tmp/.cache/apt-get` to `/tmp/.cache/systemd-helper` changes the path and possibly `comm`. It changes **neither** fingerprint, because the offer list is untouched.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why changing the server's domain leaves JA4 unchanged, but dropping SNI changes it.

> [!check]- Answer & Why  
> JA4 records **whether** SNI is present and counts it as an extension, but does not use the name's text. A new domain keeps both facts the same. Dropping SNI turns `d` into `i` and lowers the extension count by one. Parts b and c stay the same if nothing else changes, since SNI is excluded from part c.

> [!question] 2. Discrimination  
> Two hosts show identical JA4 values. An analyst concludes that both are infected with the same malware. What can you actually conclude, and what would you check?

> [!check]- Answer & Why  
> Only that both clients presented offer lists that match on JA4's inputs. They may share a library. Check the executable path, file hash, process ancestry and destination on each host. Identical fingerprints also do not mean identical full offer lists, because JA4 leaves some values out.

> [!question] 3. Novel transfer  
> The attacker rebuilds the implant to imitate a popular browser's ClientHello. It runs on a database server from `/var/lib/.x/agent`. What happens to your rule, and what would you hunt for?

> [!check]- Answer & Why  
> The rule misses it twice: the fingerprint is no longer on the watch list, and the path is outside both temporary directories. Adding the browser fingerprint may collide with real browsers elsewhere. Hunt for behavior that conflicts with the host's role, such as a browser-like handshake from a database server with no browser, then check the responsible executable and its ancestry. [Inference] Such a mismatch is a lead to investigate, not proof.

> [!question] 4. Spiral link  
> Compare `comm`, file hash and JA4. What does each describe, and what changes it?

> [!check]- Answer & Why
>
| Evidence | Describes | Changes when |
| --- | --- | --- |
| `comm` | A process's self-reported name | The program or launcher renames it |
| File hash | The exact bytes of a file | Any byte changes |
| JA4 | Selected parts of a connection's offer list | Those inputs change |
>
> A recompiled implant can have a new file hash and the same JA4. An unchanged file given a different TLS setting can keep its hash and show a new JA4. They answer different questions, so combine them.

### Retention Anchors

**Primitives**

- **Offer list:** the options a client announces in its ClientHello.
- **TLS client fingerprint:** a short string built from selected parts of that list.
- **Fingerprint collision:** different programs with the same fingerprint.

**Causal edges**

- Library and settings → offer list → fingerprint.
- Sent order affects JA3. JA4 sorts ciphers and extensions, but keeps signature algorithm order.
- Shared library → possible collision → low precision when the malicious base rate is tiny.
- Independent host evidence → better precision, with new ways to miss.

**Refuted misconceptions**

- "A fingerprint identifies one malware family." It describes a handshake that many programs may share.
- "A blocklist gives durable detection." The client can change what it offers.
- "More logs mean more signal." Relevant, named and joinable evidence does.
- "Kill the host first." Contain in an order that stops the harm and keeps the evidence.

**Next:** a borrowed fingerprint can hide *what kind* of client is talking. The next unit, on beaconing, examines *when* it talks.
