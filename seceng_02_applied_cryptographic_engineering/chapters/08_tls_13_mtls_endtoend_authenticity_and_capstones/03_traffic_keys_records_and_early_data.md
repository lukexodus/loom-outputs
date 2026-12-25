## Traffic Keys, Records, and Early Data

### Advance Organizer

The handshake (last unit) leaves the client and server with shared secret material and an authenticated server. This unit covers three questions:

1. How do those secrets become the keys that seal actual data?
2. How does each sealed chunk get a nonce that never repeats?
3. Why is one speed-up feature, early data, unsafe for some requests?

**What you already know**

- **Many writers, one key:** parties sharing a key must never produce the same nonce.
- **Key hierarchy:** one root secret can be expanded into separate keys for separate purposes, and compromise spreads only downward.
- **Replay:** a valid tag proves the bytes are genuine, not that they are new.
- **TLS 1.3 handshake:** fresh key shares create a shared secret, the server signs the transcript (the record of the handshake messages), and Finished checks confirm that both sides saw the same one.

**New words**

| Term | Plain meaning |
| --- | --- |
| Record | One chunk of the TLS byte stream, sealed by itself with an AEAD |
| Sequence number | A count of records: 0, 1, 2, … |
| PSK (pre-shared key) | A secret both sides already hold, usually saved from an earlier connection |
| Session ticket | What the server sends so the client can later say which PSK it means |
| Early data (0-RTT) | Application data sent in the client's very first message, with zero round trips of waiting |
| Idempotent | Doing it twice in a row leaves the same state as doing it once |

> **Source note.** The current TLS 1.3 specification is RFC 9846 (July 2026), which obsoletes RFC 8446. It describes itself as a minor update that keeps the same version number and is backward compatible. It also renames the old "master secret" to "main secret". [Verified] The early-data description was checked against RFC 9846. The key schedule, nonce, usage-limit and anti-replay details come from RFC 8446, and the HTTP rules from RFC 8470. I did not re-read those parts for this unit. [Unverified against current text] [mailarchive.ietf.org](https://mailarchive.ietf.org/arch/msg/ietf-announce/saMiKaxaZQdG9mwSzeCL5jNyUzM/)[datatracker.ietf.org](https://datatracker.ietf.org/doc/html/rfc9846)

> [!question] Entry Prediction  
> A client resumes a TLS 1.3 connection. It sends `POST /transfers` as early data, then later sends a second `POST /transfers` after the handshake finishes. An attacker records every byte. The attacker cannot decrypt anything, but can open new connections to the server and resend what was recorded.
>
> Which transfer can the attacker make happen again: the early one, the later one, both, or neither? Assume the server keeps no memory of past requests. Commit to an answer and a reason.

> [!check]- Answer & Why  
> **Only the early one.** The keys for early data are built from the saved PSK and the client's first message. A copy of that message produces the same keys, so the copied data verifies again. The keys for later data also depend on a fresh value the server chooses on each connection, so old records fail on a new connection.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a broken home-made channel

Two internal services share a secret and both run this code.

```ts
// BROKEN
const key = hkdf(sharedSecret, "channel");   // one key for everything
let sendCounter = 0;                         // both sides start at 0

function send(plaintext: Uint8Array) {
  const nonce = encodeNonce(sendCounter++);
  return aeadSeal(key, nonce, plaintext);
}
```

The client's first message uses (`key`, nonce 0). The server's first reply also uses (`key`, nonce 0). That is a nonce reuse on the very first exchange.

With AES-GCM or ChaCha20-Poly1305, the same key and nonce give the same keystream. Take one byte, with a made-up keystream byte `0x9c`:

| Sender | Plaintext | XOR keystream | Ciphertext |
| --- | --- | --- | --- |
| Client | `0x50` (`P`) | `0x9c` | `0xcc` |
| Server | `0x48` (`H`) | `0x9c` | `0xd4` |

An eavesdropper computes `0xcc XOR 0xd4 = 0x18`, which equals `0x50 XOR 0x48`. The keystream has cancelled out. Nonce reuse also lets an attacker forge tags.

There is a second bug. An attacker can send the client's own record back to the client. It was sealed with the key the client uses to open, so it can pass as a server message. This is called **reflection**.

A 256-bit key fixes neither bug.

#### Representational: the TLS 1.3 key schedule

TLS avoids both bugs with a **key schedule**: a fixed tree of HKDF steps. Recall that **Extract** mixes input secrets into one strong secret, and **Expand** grows that secret into outputs, each separated by its label.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 510" role="img" font-family="sans-serif" font-size="13">  
<title>TLS 1.3 key schedule (svg_diagram)</title>  
<rect x="0" y="0" width="760" height="510" fill="`#ffffff`" />  
<text x="380" y="28" text-anchor="middle" font-size="16" font-weight="bold" fill="#111">TLS 1.3 key schedule (svg_diagram)</text>  
<g fill="`#f2f2f2`" stroke="#666">  
<rect x="20" y="60" width="160" height="46" rx="6" />  
<rect x="20" y="210" width="160" height="46" rx="6" />  
<rect x="20" y="360" width="160" height="46" rx="6" />  
</g>  
<g text-anchor="middle" fill="#111">  
<text x="100" y="80">PSK</text><text x="100" y="97">(zeros if none)</text>  
<text x="100" y="238">(EC)DHE secret</text>  
<text x="100" y="388">zeros</text>  
</g>  
<g fill="`#e8eefc`" stroke="`#35589c`">  
<rect x="245" y="60" width="180" height="46" rx="6" />  
<rect x="245" y="210" width="180" height="46" rx="6" />  
<rect x="245" y="360" width="180" height="46" rx="6" />  
</g>  
<g text-anchor="middle" fill="#111" font-weight="bold">  
<text x="335" y="88">Early Secret</text>  
<text x="335" y="238">Handshake Secret</text>  
<text x="335" y="388">Main Secret</text>  
</g>  
<g stroke="#333" stroke-width="1.5" fill="none" marker-end="url(#ah-ks)">  
<path d="M180,83 L243,83" /><path d="M180,233 L243,233" /><path d="M180,383 L243,383" />  
<path d="M335,106 L335,208" /><path d="M335,256 L335,358" />  
<path d="M425,83 L498,83" />  
<path d="M425,228 L498,208" /><path d="M425,240 L498,264" />  
<path d="M425,378 L498,358" /><path d="M425,390 L498,414" />  
<path d="M400,406 L498,472" />  
</g>  
<g fill="#333" font-size="12">  
<text x="345" y="160">Expand "derived",</text><text x="345" y="176">used as next salt</text>  
<text x="345" y="310">Expand "derived",</text><text x="345" y="326">used as next salt</text>  
</g>  
<rect x="500" y="58" width="240" height="50" rx="6" fill="`#ffe3c2`" stroke="`#b35c00`" />  
<g fill="`#d9f2dd`" stroke="`#2e7d32`">  
<rect x="500" y="184" width="240" height="48" rx="6" />  
<rect x="500" y="240" width="240" height="48" rx="6" />  
<rect x="500" y="334" width="240" height="48" rx="6" />  
<rect x="500" y="390" width="240" height="48" rx="6" />  
<rect x="500" y="448" width="240" height="48" rx="6" />  
</g>  
<g fill="#111" text-anchor="middle">  
<text x="620" y="79" font-weight="bold">"c e traffic": client early</text><text x="620" y="98" font-size="12">context: ClientHello only</text>  
<text x="620" y="204" font-weight="bold">"c hs traffic": client handshake</text><text x="620" y="222" font-size="12">context: ClientHello…ServerHello</text>  
<text x="620" y="260" font-weight="bold">"s hs traffic": server handshake</text><text x="620" y="278" font-size="12">context: ClientHello…ServerHello</text>  
<text x="620" y="354" font-weight="bold">"c ap traffic": client data</text><text x="620" y="372" font-size="12">context: …server Finished</text>  
<text x="620" y="410" font-weight="bold">"s ap traffic": server data</text><text x="620" y="428" font-size="12">context: …server Finished</text>  
<text x="620" y="468" font-weight="bold">"res master": future PSKs</text><text x="620" y="486" font-size="12">context: …client Finished</text>  
</g>  
<rect x="20" y="440" width="16" height="16" fill="`#ffe3c2`" stroke="`#b35c00`" />  
<text x="44" y="453" fill="#111">no fresh server input</text>  
<rect x="20" y="466" width="16" height="16" fill="`#d9f2dd`" stroke="`#2e7d32`" />  
<text x="44" y="479" fill="#111">includes fresh server input</text>  
</svg>

The diagram shows the main outputs and omits a few used for other purposes. Read it from top to bottom: each stage adds new input, and knowing a lower secret does not let you climb back up.

#### Worked example: from Main Secret to the client's data key

Suite: AES-128-GCM with SHA-256.

```ts
const th      = transcriptHash(clientHello, /* … */ serverFinished);
const cSecret = expandLabel(mainSecret, "c ap traffic", th, 32);
const cKey    = expandLabel(cSecret,    "key",          "", 16);
const cIv     = expandLabel(cSecret,    "iv",           "", 12);
```

| Step | What it does | Why it is needed |
| --- | --- | --- |
| 1. Hash the transcript | Summarizes this exact handshake in 32 bytes | A different handshake gives different keys |
| 2. Expand with `"c ap traffic"` | Makes the secret for client-to-server data | The server direction uses another label, so the outputs are unrelated |
| 3. Expand with `"key"` | Makes the 16-byte AEAD key | The key has one job |
| 4. Expand with `"iv"` | Makes a 12-byte value used to build nonces | The IV and the key must be independent outputs |

`expandLabel` is HKDF Expand with a carefully encoded `info`. For step 2 it is:

| Field | Bytes | Meaning |
| --- | --- | --- |
| Output length | `00 20` | 32 bytes wanted |
| Label length | `12` | 18 bytes follow |
| Label | `"tls13 c ap traffic"` | Protocol prefix plus purpose |
| Context length | `20` | 32 bytes follow |
| Context | transcript hash | Which handshake |

The length prefixes mean that no two different (label, context) pairs can encode to the same bytes.

> [!question] Faded example  
> Derive the key and IV that protect the **server's handshake messages**. Name the parent secret, the label, the transcript range, and the two final expansions.

> [!check]- Answer & Why  
> Parent: the **Handshake Secret**. Label: `"s hs traffic"`. Range: ClientHello through ServerHello. Then expand the result with `"key"` and with `"iv"`.
>
> The range stops at ServerHello because these keys are needed to encrypt the messages that come right after it. The server cannot derive a key from messages it has not yet protected and sent.

#### Concrete: building a record nonce

Each direction keeps its own 64-bit sequence number. To build a nonce:

1. Write the sequence number as bytes, most significant first.
2. Pad it with zeros on the left to 12 bytes.
3. XOR it with that direction's IV.

With a made-up IV of `a1 b2 c3 d4 e5 f6 07 18 29 3a 4b 5c`:

| Sequence number | Last two bytes of padded number | Nonce |
| --- | --- | --- |
| 0 | `00 00` | `a1 b2 c3 d4 e5 f6 07 18 29 3a 4b 5c` |
| 1 | `00 01` | `a1 b2 c3 d4 e5 f6 07 18 29 3a 4b 5d` |
| 258 (`0x0102`) | `01 02` | `a1 b2 c3 d4 e5 f6 07 18 29 3a 4a 5e` |

> [!question] Faded example  
> Using the same IV, give the nonces for sequence numbers 3 and 256.

> [!check]- Answer & Why  
> Sequence 3 ends in `4b 5f`, because `0x5c XOR 0x03 = 0x5f`. Sequence 256 is `0x0100`, so it ends in `4a 5c`. All earlier bytes are unchanged.
>
> Different sequence numbers always give different nonces: XOR with a fixed IV can be undone, so two inputs cannot land on one output.

#### Abstract: the two invariants

$$
\text{nonce} = \text{IV}_{\text{direction}} \oplus \text{pad}(\text{sequence number})
$$

- **Key separation:** every direction and phase gets its own traffic secret, and therefore its own key, IV and counter.
- **Nonce uniqueness:** under one key the counter only moves forward. It returns to 0 only when the key changes.

### First-Principles Mechanism & Misconceptions

#### Why the restart problem disappears

With counter nonces, the danger was a process that restarts, forgets its counter, and keeps its old long-lived key.

In TLS the traffic key and its counter belong to one connection and are normally held only in memory. A restart loses both together. The next connection derives new keys, so starting again at 0 is safe. No counter ranges need to be reserved on disk.

One boundary remains. If a running virtual machine is snapshotted and two copies both continue the same connection, both hold the same key and counter. The network would probably break one of them, but the design does not rule out reuse. [Inference]

#### The counter also catches tampering with order

The sequence number is **not sent**. The receiver counts for itself and computes the nonce it expects.

| Attacker action within a connection | Result |
| --- | --- |
| Resends an earlier record | Receiver has moved on to a new nonce, so the tag fails |
| Swaps two records | Expected nonce does not match, so the tag fails |
| Removes a record from the middle | The next record fails |
| Reflects a record to its sender | Wrong direction key, so the tag fails |

Cutting off the end of the stream is different, since no later record arrives to fail. TLS uses an authenticated closing message (`close_notify`) for that.

#### Rekeying a long connection

An AEAD key has a usage budget. For AES-GCM, the stated TLS figure is about $2^{24.5}$ full-size records, roughly 23.7 million. At 16,384 bytes each, that is about 389 GB. RFC 9846 makes it mandatory to start a key update before exceeding the usage limits. [rfc-editor](https://www.rfc-editor.org/rfc/rfc9846.txt)

A **KeyUpdate** replaces one direction's secret:

```ts
nextSecret = expandLabel(currentSecret, "traffic upd", "", 32);
// derive a new key and IV from nextSecret, then set sequence = 0
```

The step is one-way. If old secrets are erased, stealing the current one does not reveal earlier records. It does reveal later ones derived by this same step.

#### Early data: the broken handler

The setting names below are invented pseudocode.

```ts
// BROKEN: early data is accepted and every route runs it
server.listen({ tls: { earlyData: "accept" } });

server.post("/transfers", async (req) => {
  await ledger.transfer(req.body.from, req.body.to, req.body.amount);
});
```

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Attacker on the network
    participant S as Server with no replay memory
    C->>S: Earlier connection, full handshake
    S->>C: Session ticket, both sides can now form the PSK
    Note over C,S: Later
    C->>S: ClientHello plus early data, POST transfer 500
    Note over A: Copies the bytes without reading them
    S->>S: Early keys from PSK and ClientHello, tag OK, transfer runs
    A->>S: New TCP connection, same bytes
    S->>S: Same early keys, sequence 0, tag OK, transfer runs AGAIN
    S-->>A: Handshake reply that the attacker cannot complete
    Note over A,S: The money has already moved
```

The attacker never learns a key and never finishes the handshake. Neither is needed, because the server acts before the handshake ends.

#### Why early data differs

Ask one question of any key: **did the receiver contribute something fresh to it?**

| Data | Key depends on | Fresh server input? | Copy works on a new connection? |
| --- | --- | --- | --- |
| Early data | PSK and ClientHello | No | Yes, unless the server remembers |
| Data after the handshake | Also the server's hello, and the new (EC)DHE secret if one is used | Yes | No |

The standard says early data has no guarantee of non-replay between connections, while ordinary data is protected by the server's Random value. Early data also has no guaranteed forward secrecy: if the PSK is exposed, recorded early data may be readable. [rfc-editor](https://www.rfc-editor.org/rfc/rfc9846.txt)

#### Server defenses and their limits

| Defense | How it works | Limit |
| --- | --- | --- |
| Single-use tickets | Accept each ticket once, then delete it | All server instances need one consistent store |
| Remember ClientHellos | Atomically record a unique value from each accepted one | Same shared-state problem |
| Freshness check | Reject if the reported ticket age does not fit the elapsed time | A copy inside the allowed window still passes |

Even perfect TLS-level memory leaves one path. The server processes the early data, the attacker makes the connection appear to fail, and the client's **application** sends the request again on a new connection. TLS sees two genuine messages. The specification says a TLS library should not automatically resend early data and leaves that decision to the application. [rfc-editor](https://www.rfc-editor.org/rfc/rfc9846.txt)

So an operation that must happen once needs its own atomic request-ID check, whatever TLS does.

#### Deciding what may be early data

Send a request as early data only if **every** answer is "no":

1. Could running it again, at a later time the attacker chooses, change anything that matters (data, money, messages, quotas)?
2. Does it carry a secret that must stay forward secret, such as a password or long-lived token?
3. Could repeating it help an attacker learn something, for example from changes in response size or timing?

If you are unsure, do not send it early. For HTTP, RFC 8470 says that without other information a client must not send unsafe methods (such as `POST`, `PUT`, `DELETE`) as early data. A server can answer `425 Too Early`, and the client can retry after the handshake.

The server cannot take just part of the early data at the TLS level: it is all or none. Per-request filtering therefore belongs in the application. [rfc-editor](https://www.rfc-editor.org/rfc/rfc9846.txt)

```ts
// FIXED (pseudocode): allow-list, checked before any side effect
const EARLY_SAFE = new Set(["GET /public/notices", "GET /public/office-hours"]);

server.addHook("onRequest", async (req, reply) => {
  if (req.arrivedAsEarlyData && !EARLY_SAFE.has(req.routeKey)) {
    return reply.code(425).send();   // fail closed
  }
});
```

This stops execution. It cannot take back bytes already sent, so the **client** must also keep secrets out of early data. The simplest safe setting is to leave early data off.

#### Misconception 1: "Early data has the same replay protection as the rest"

- **Predict:** "It is inside TLS, encrypted and tagged, so a copy will be rejected."
- **Refute:** A tag check asks whether the bytes were sealed under this key. A copied first message recreates the same key and starts at sequence 0, so the answer is yes again.
- **Repair:** Sequence numbers stop replay **within** a connection. A fresh server contribution stops replay **across** connections. Early data has the first and lacks the second.

#### Misconception 2: "One traffic key protects both directions"

- **Predict:** "Client and server share one session key."
- **Refute:** Both would count from 0, reusing nonces immediately, and records could be reflected.
- **Repair:** They share the ability to derive **both** keys. The client's write key is the server's read key, and the server's write key is the client's read key.

### Contrasting Cases

#### What may go early?

| Case | Early data? | Deciding reason |
| --- | --- | --- |
| `GET /public/office-hours`, no credentials | Acceptable | Repeating it changes nothing and exposes little |
| `POST /transfers` | No | Each replay moves money |
| `GET /vouchers/redeem?code=…` | No | `GET` is only a name, and this one changes state |
| `PUT /accounts/7/daily-limit` set to 1000 | No | Idempotent, yet a later replay can undo a newer limit of 100 |
| `POST /login` with a password | No | The secret lacks forward secrecy |

The fourth row matters most: **idempotent is not the same as replay-safe**. Idempotence compares doing something twice in a row. An attacker chooses when the second time happens.

#### Three things that look like replay protection

| Mechanism | Stops | Does not stop |
| --- | --- | --- |
| Record sequence number | Copies inside one connection | A copied early-data opening on a new connection |
| Atomic request-ID check | The same operation running twice, including client retries | Reading of exposed early data |
| KeyUpdate (**not** replay defense for early data) | Overuse of one application key | Any 0-RTT replay |

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain how a record nonce is formed, why both directions can safely start at sequence 0, and what would happen if both application secrets were expanded with the label `"c ap traffic"` from the same inputs.

> [!check]- Answer & Why  
> The sequence number is padded to 12 bytes and XORed with the direction's IV. Both directions can start at 0 because each has a **different key**, and uniqueness is required per (key, nonce) pair.
>
> With identical label, parent and context, Expand returns identical secrets. Both directions would get the same key and IV, so record 0 in each direction would reuse a nonce, and reflection would work. The label is what separates them.

> [!question] 2. Audit  
> Find the flaw and give the repair.
>
> 
>
```ts
function beforeSend(conn) {
  if (conn.sequence >= RECORD_LIMIT) {
    conn.sequence = 0;            // "rekey"
  }
}
```

> [!check]- Answer & Why  
> The counter resets but the key and IV stay the same, so every later nonce repeats an earlier one. This is catastrophic nonce reuse.
>
> Repair: derive the next traffic secret with `"traffic upd"`, derive a new key and IV from it, tell the peer with KeyUpdate, and only then set the counter to 0. If a new key cannot be installed, close the connection.

> [!question] 3. Novel transfer  
> A field kiosk designs its own fast reconnect. It holds a key saved yesterday. Its first message contains a fresh random value `r` and a sealed command `release permit 4411`. The message key is `HKDF(savedKey, info = "kiosk-up" || r)`, with a counter nonce starting at 0. The server executes on arrival. What is sound, what is broken, and how do you fix it?

> [!check]- Answer & Why  
> **Sound:** an honest kiosk picking a new random `r` gets a new key each time, so counter 0 does not repeat under one key. The label separates the upload direction.
>
> **Broken:** `r` comes from the sender. A copied message carries the same `r`, so the server derives the same key and runs the command again. The server contributed nothing fresh.
>
> **Fixes:** either the server first sends a fresh challenge that goes into the key derivation (costs a round trip), or the command carries a unique ID that the server records atomically in the same transaction as the release. The second also handles honest retries. A timestamp window alone only limits how long a copy stays usable. Replies also need their own direction label.

> [!question] 4. Spiral link  
> You protected webhooks with an authenticated timestamp window and atomic message-ID deduplication. A service runs four server instances, each keeping its own in-memory list of accepted ClientHellos. How many times can one captured early-data opening be executed while it is still fresh, and what does the webhook lesson say to do?

> [!check]- Answer & Why  
> Up to **four** times, once per instance, if the attacker can steer copies to each. More if an instance restarts and loses its list.
>
> The webhook lesson: deduplication works only if every consumer checks **one shared, atomic** record that lasts at least as long as copies remain acceptable. Put that check on the operation itself, or reject the operation in early data.

### Retention Anchors

**Primitives**

- Traffic secret → key and IV, one set per direction and phase
- Nonce = IV XOR sequence number
- Early keys = PSK plus ClientHello

**Causal edges**

- Distinct labels → distinct directional keys → both sides may count from 0
- Key and counter live and die together → an ordinary restart does not repeat a nonce
- Receiver counts on its own → replayed or reordered records fail
- Fresh server input in the key → old data fails on a new connection
- No fresh server input → early data can be replayed

**Refuted**

- ✗ "Early data is as replay-proof as other TLS data."
- ✗ "One key serves both directions."
- ✗ "Idempotent means safe to send early."
- ✗ "A valid tag means the request is new."
