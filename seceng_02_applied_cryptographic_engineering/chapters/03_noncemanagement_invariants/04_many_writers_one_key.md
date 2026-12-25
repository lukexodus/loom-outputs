## Many Writers, One Key

### Advance Organizer

**Where you are:** Chapter 3, Nonce-Management Invariants, unit 29 of 72.

**What you already have:**

- **Powers of two (ch00.it07):** a field of $n$ bits can hold $2^n$ different values.
- **Counter nonces and restarts (ch03.it03):** a counter nonce must never go backwards, so its progress has to survive a restart, for example by durably reserving ranges.

**The problem:** one counter works for one program. Production systems often run many copies of a program at once, all sealing with the same AEAD key. You need those copies to never pick the same nonce, without asking each other before every message.

**Three new ideas:**

1. A **fixed-field plus counter** nonce layout.
2. A **unique writer identity**.
3. **Exhaustion** as a trigger for **rekeying** (switching to a new key).

#### A broken production snippet

A document service encrypts records with AES-256-GCM. It is **autoscaled**, which means the platform starts and stops copies of the program as traffic changes. Each running copy is called an **instance**.

```ts
// BROKEN: do not ship
import { createCipheriv } from "node:crypto";

let counter = 0n; // lives only in this program's memory

export function seal(key: Buffer, plaintext: Buffer, aad: Buffer) {
  const nonce = Buffer.alloc(12);       // 12 bytes = 96 bits, all zero
  nonce.writeBigUInt64BE(counter++, 4); // counter goes in the last 8 bytes
  const cipher = createCipheriv("aes-256-gcm", key, nonce);
  cipher.setAAD(aad);
  const ciphertext = Buffer.concat([cipher.update(plaintext), cipher.final()]);
  return { nonce, ciphertext, tag: cipher.getAuthTag() };
}
```

> [!question] Entry Prediction  
> Instances A and B start from the same program and load the same key. Each seals its first record.
>
> 1. What nonce does each one use?
> 2. A teammate proposes writing the **process ID** (the number the operating system gives a running program) into the first 4 bytes. Does that fix it?

> [!check]- Answer & Why
>
> 1. Both use 12 zero bytes. Each instance has its own `counter` in its own memory, and both begin at 0. This repeats a (key, nonce) pair.
> 2. No. A **container** (an isolated box that a program runs inside) numbers its processes independently of other containers. The main program is often process 1, or another small number that is the same in every copy. A and B can easily write the same "identity".
>
> The 256-bit key does not help. The failure is a repeated input, and no key length repairs that.

### Concrete-to-Abstract Model

#### Concrete: what the collision costs

Suppose A seals `PAID` and B seals `VOID` under the same key and nonce. Both get the same keystream. The keystream bytes below are made up for illustration.

| Item | Byte 1 | Byte 2 | Byte 3 | Byte 4 |
| --- | --- | --- | --- | --- |
| A's plaintext `PAID` | `50` | `41` | `49` | `44` |
| B's plaintext `VOID` | `56` | `4F` | `49` | `44` |
| Shared keystream | `9A` | `3C` | `71` | `E5` |
| A's ciphertext | `CA` | `7D` | `38` | `A1` |
| B's ciphertext | `CC` | `73` | `38` | `A1` |
| Ciphertext A XOR ciphertext B | `06` | `0E` | `00` | `00` |

The last row equals `PAID` XOR `VOID`. The keystream has cancelled itself out. An attacker who knows A's record says `PAID` can now read `VOID` without the key. As you saw earlier in this chapter, GCM nonce reuse also opens the door to forged records, so the authentication tag can no longer be trusted either.

#### Words used in the fix

| Term | Plain meaning |
| --- | --- |
| **Writer** | Anything that keeps its own nonce counter |
| **Writer ID** | A number that names one writer and is never given to another under the same key |
| **Allocator** | The single place that hands out writer IDs and remembers what it has handed out |
| **Worker thread** | A second line of execution inside one program, here with its own separate variables |
| **Big-endian** | Writing a number's most significant byte first |

A writer is not the same as a server. One server running 4 worker threads, each with its own counter, contains **4 writers**. All 4 share one process ID.

#### Representational: split the 12 bytes

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 195" role="img">  
<title>Nonce layout (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="195" fill="`#ffffff`" />  
<g font-family="monospace" font-size="13" fill="`#111111`" text-anchor="middle">  
<text x="320" y="22" font-size="15">96-bit nonce layout (svg_diagram)</text>  
<text x="184" y="52">writer ID: 4 bytes</text>  
<text x="436" y="52">counter: 8 bytes</text>  
<g stroke="`#333333`">  
<rect x="100" y="66" width="168" height="34" fill="`#dbeafe`" />  
<rect x="268" y="66" width="336" height="34" fill="`#fef3c7`" />  
<rect x="100" y="112" width="168" height="34" fill="`#dbeafe`" />  
<rect x="268" y="112" width="336" height="34" fill="`#fef3c7`" />  
</g>  
<text x="50" y="88">Writer 7</text>  
<text x="184" y="88">00 00 00 07</text>  
<text x="436" y="88">00 00 00 00 00 00 00 00</text>  
<text x="50" y="134">Writer 8</text>  
<text x="184" y="134">00 00 00 08</text>  
<text x="436" y="134">00 00 00 00 00 00 00 00</text>  
<text x="320" y="175">Same counter, different writer ID, so different nonce</text>  
</g>  
</svg>

The front part stays the same for the whole life of a writer, so it is called the **fixed field**. The back part is the counter.

The fields have **fixed widths**. This is the framing lesson from ch00.it05. If you glued decimal text together instead, writer `1` with counter `23` and writer `12` with counter `3` would both produce `123`. With exactly 4 bytes and then exactly 8 bytes, there is only one way to read the nonce.

#### Abstract: the invariant

> **For one key, no (writer ID, counter) pair is ever used twice.**

Why this is enough: take any two seal operations under the key.

- If **different writers** did them, the writer IDs differ.
- If the **same writer** did both, the counter values differ.

Either way the nonces differ. This argument depends on two promises: writer IDs are never shared or reissued, and each counter never repeats or wraps around to 0.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 230" role="img">  
<title>Allocator and writers (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="230" fill="`#ffffff`" />  
<g font-family="monospace" font-size="12" fill="`#111111`" text-anchor="middle">  
<text x="320" y="20" font-size="14">Who gets which ID (svg_diagram)</text>  
<rect x="20" y="82" width="200" height="66" fill="`#dbeafe`" stroke="`#333333`" />  
<text x="120" y="110">Allocator</text>  
<text x="120" y="130">remembers last ID</text>  
<line x1="220" y1="115" x2="358" y2="56" stroke="`#333333`" marker-end="url(#arw)" />  
<line x1="220" y1="115" x2="358" y2="121" stroke="`#333333`" marker-end="url(#arw)" />  
<line x1="220" y1="115" x2="358" y2="188" stroke="`#333333`" marker-end="url(#arw)" />  
<text x="286" y="74">ID 7</text>  
<text x="300" y="111">ID 8</text>  
<text x="280" y="170">ID 9</text>  
<rect x="360" y="34" width="260" height="44" fill="`#fef3c7`" stroke="`#333333`" />  
<text x="490" y="60">Writer 7: counts 0, 1, 2 (dies)</text>  
<rect x="360" y="99" width="260" height="44" fill="`#fef3c7`" stroke="`#333333`" />  
<text x="490" y="125">Writer 8: counts 0, 1, 2</text>  
<rect x="360" y="166" width="260" height="44" fill="`#fef3c7`" stroke="`#333333`" />  
<text x="490" y="192">Replacement for 7: ID 9, not 7</text>  
</g>  
</svg>

A replacement can safely start its counter at 0 **because its writer ID has never been used**. Writers talk to the allocator once at startup, not once per message.

#### Capacity

With $w$ bits of writer ID, the counter gets $96 - w$ bits. You then have $2^w$ writer IDs, and each writer has $2^{96-w}$ counter values.

| Split (writer / counter) | Writer IDs | Messages per writer |
| --- | --- | --- |
| 16 / 80 bits | 65,536 | about $1.2 \times 10^{24}$ |
| 32 / 64 bits | about $4.3 \times 10^{9}$ | about $1.8 \times 10^{19}$ |
| 48 / 48 bits | about $2.8 \times 10^{14}$ | about $2.8 \times 10^{14}$ |
| 64 / 32 bits | about $1.8 \times 10^{19}$ | about $4.3 \times 10^{9}$ |

No split is best for every system. Choose it from how many writers you will ever start and how much each one seals. This fixed-plus-counter construction is described in RFC 5116 §3.2 and NIST SP 800-38D §8.2.1. [Unverified: section numbers are from recall and were not re-checked for this unit.]

### Worked -> Faded Practice + Misconception Repair

#### Worked example

**Requirement (assumed figures):** AES-256-GCM. Between 2 and 40 instances, each with 4 worker threads. About 200 instance starts per day. Each thread seals at most 500 records per second.

**Step 1: count writers, not servers.** Each thread has its own counter, so each thread is a writer. That is $200 \times 4 = 800$ new writer IDs per day. *Why:* capacity is used up by every writer ever started, not only by those running now.

**Step 2: choose a split.** Take 32 bits for the writer ID and 64 for the counter.

**Step 3: check both fields.**

- Writer IDs last $2^{32} / 800 \approx 5.4$ million days, about 14,700 years.
- One counter lasts $2^{64} / 500 \approx 3.7 \times 10^{16}$ seconds, over a billion years.

*Why check both:* whichever field runs out first is your limit.

**Step 4: choose the allocator.** A PostgreSQL **sequence** is a database counter that hands each caller a different number. Make one per key version.

```sql
CREATE SEQUENCE writer_id_seq_k1
  AS bigint MINVALUE 0 MAXVALUE 4294967295 START WITH 0
  NO CYCLE; -- raise an error at the end instead of starting over
```

*Why:* the database is the one shared place that remembers, and it keeps remembering after instances die.

**Step 5: implement it, failing closed.**

```ts
import { createCipheriv } from "node:crypto";
import type { Pool } from "pg";

const MAX_WRITER_ID = 0xffff_ffffn;         // 2^32 - 1
const MAX_COUNTER = 0xffff_ffff_ffff_ffffn; // 2^64 - 1

// Call ONCE per writer (here: once per worker thread, at startup).
export async function createSealer(pool: Pool, key: Buffer, keyVersion: number) {
  const { rows } = await pool.query(
    "SELECT nextval($1::regclass) AS id",
    [`writer_id_seq_k${keyVersion}`],
  );
  const writerId = BigInt(rows[0].id);
  if (writerId > MAX_WRITER_ID) throw new Error("Writer IDs exhausted: rekey");
  let counter = 0n;

  return function seal(plaintext: Buffer, aad: Buffer) {
    if (counter > MAX_COUNTER) throw new Error("Counter exhausted: retire writer");
    const nonce = Buffer.alloc(12);
    nonce.writeUInt32BE(Number(writerId), 0); // bytes 0-3
    nonce.writeBigUInt64BE(counter, 4);       // bytes 4-11
    counter += 1n; // spend the value BEFORE using it

    const cipher = createCipheriv("aes-256-gcm", key, nonce);
    cipher.setAAD(aad);
    const ciphertext = Buffer.concat([cipher.update(plaintext), cipher.final()]);
    return { keyVersion, nonce, ciphertext, tag: cipher.getAuthTag() };
  };
}
```

Three details carry the safety:

- **Spend first.** If encryption throws an error, that counter value is skipped. Gaps are harmless; repeats are not.
- **No `await` between reading and increasing the counter.** Another request in the same thread cannot slip in and read the same value.
- **Once per writer.** Calling `createSealer` for every request at 500 per second would use up all $2^{32}$ IDs in about 99 days.

**Step 6: say what forces a new key.**

| Event | New key? | Reason |
| --- | --- | --- |
| Instances are added, removed or restarted | No | New writers get unused IDs |
| One counter reaches its maximum | No, if a fresh writer ID exists | Retire that writer and start another |
| Writer IDs are exhausted | **Yes** | No unused fixed field remains |
| Allocator may have gone backwards (backup restore, or switching to a database copy that was behind) | **Yes**, unless you can prove no ID will be reissued | You no longer know which IDs are unused |
| Two writers are found to have shared an ID | **Yes** | Repeats may already have happened |
| The key is leaked | **Yes** | A separate reason, unrelated to nonces |

The short rule: **rekey when you run out of never-used nonces, or can no longer prove which ones are unused.**

Plan the switch before the last ID is gone, for example with an alert at half capacity. [Inference: the right threshold depends on how long your rollout takes.]

A new key gets a new sequence. Store `keyVersion` with each record so old records can still be opened. A new key stops **future** repeats only. Ciphertexts that already repeated a nonce stay exposed. In that case, re-seal the genuine records under the new key, after checking them against a trusted source where you can, and stop accepting the old key.

#### Faded example

A file export system starts a **fresh container for every job**. Each one seals at most 10,000 files and exits. About 2,000,000 containers start per day.

> [!question] Faded step
>
> 1. How long do the writer IDs last with a 16 / 80 split? With 32 / 64? With 48 / 48?
> 2. Pick a split and fill in the blanks. `writeUIntBE(value, offset, byteLength)` writes a number into `byteLength` bytes.
>
> 
>
```ts
nonce.writeUIntBE(writerId, ___, ___);
nonce.writeUIntBE(counter,  ___, ___);
```
>
> 3. What should the program do if the allocator returns an ID too large for the field?

> [!check]- Answer & Why
>
> 1. $65{,}536 / 2{,}000{,}000$ of a day is about **47 minutes**. $2^{32} / 2{,}000{,}000 \approx 2{,}147$ days, about **5.9 years**. $2^{48} / 2{,}000{,}000 \approx 1.4 \times 10^{8}$ days, about **385,000 years**.
> 2. 48 / 48 fits well: many short-lived writers, few messages each.
>
> 
>
```ts
nonce.writeUIntBE(writerId, 0, 6);
nonce.writeUIntBE(counter,  6, 6);
```
>
> 3. Raise an error and seal nothing. Cutting the number down to fit would map a new ID onto an old one.
>
> 32 / 64 is also safe if you rekey before about 5.9 years. It would then be a planned duty that someone must own.

#### Misconception repair

**"A hostname or process ID is a unique writer identity."** A **hostname** is the name a machine or container calls itself. These values tell some things apart *right now*. The invariant needs something never repeated *for the whole life of the key*.

| Candidate identity | How it repeats |
| --- | --- |
| Hostname | A replacement can take the old name (Kubernetes StatefulSets do this by design); cloned machines can start with the same name |
| Process ID | Numbers are reused, match across containers, and are shared by all threads in a process |
| Network address | Addresses are recycled |
| Instance slot (`api-0`, `api-1`) | The new `api-0` follows the old `api-0` |
| Start time | Two writers can start in the same clock tick, and clocks can be set back |
| Random number chosen at startup | Nothing checks it against earlier choices, so uniqueness is not guaranteed |

A stable name can work only if you **also** keep its counter durably, as in ch03.it03, **and** ensure only one live writer ever holds that name.

**"Each server only needs unique nonces among its own messages."** The rule belongs to the **key**, not to the server. GCM computes the keystream from the key and nonce alone. It has no idea which machine asked. In the table above, A and B each had perfectly unique nonces *locally*, and the records were still exposed.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> Writers never compare counters with each other. Why can they still never produce the same nonce? Name one event that breaks this even though the code is unchanged.

> [!check]- Answer & Why  
> Each writer holds a different value in a fixed-width field at a fixed position, so nonces from two writers differ in those bytes whatever their counters are. Within one writer, the counter supplies the difference. The coordination happened once, when the allocator gave out the ID.
>
> Breaking events include restoring the allocator from an old backup, or copying a running machine's memory. In both cases the code is correct, but the promise "this ID belongs to one writer" has become false.

> [!question] Apply it to a new system  
> A records service runs in two regions, Manila and Singapore. Each region has its **own separate database and sequence**, but both seal with the **same key**. To scale quickly, the team also wants to create new instances from a **memory snapshot** (a saved copy of a running machine, variables included). Each region starts about 5,000 writers per day.
>
> Design the 96-bit layout, compute its capacity, handle the snapshot, and list what forces a new key.

> [!check]- Answer & Why  
> **The hidden bug:** both sequences start at 0, so Manila writer 7 and Singapore writer 7 would collide.
>
> **One sound layout:** 1 byte region, 3 bytes writer ID, 8 bytes counter.
>
> 
>
```ts
nonce.writeUInt8(regionId, 0);       // fixed per region, never shared
nonce.writeUIntBE(writerId, 1, 3);   // from that region's sequence
nonce.writeBigUInt64BE(counter, 4);
```
>
> Set each sequence's maximum to $2^{24} - 1$.
>
> **Capacity:** $2^{24} = 16{,}777{,}216$ writer IDs per region. At 5,000 per day that is about 3,355 days, or **9.2 years**. Each writer has $2^{64}$ counter values. Up to 256 region values are possible.
>
> **Snapshot:** a copy of a running writer carries the same ID **and** the same counter, so both copies would produce identical nonces. Take the snapshot **before** any writer ID is requested, and request one only after the new copy starts running.
>
> **A new key is forced when:**
>
> - either region runs out of writer IDs (the key is shared, so both regions switch);
> - an allocator may have gone backwards and you cannot prove that no ID will be reissued;
> - two writers are found sharing a region and writer ID, including through a wrongly configured region byte or a copied database used with the production key;
> - the key is leaked.
>
> One full counter does not force a new key while fresh writer IDs remain.

### Retention Anchors

**Core pieces**

- Nonce = fixed field (writer ID) followed by a counter, each with a fixed width.
- Writer = anything with its own counter.
- Allocator = the one durable source of writer IDs.

**Causal links**

- Different writer ID **or** different counter → different nonce.
- Shared writer ID + counters starting at 0 → repeated (key, nonce) → leaked plaintext relationships and possible forgery.
- $w$ writer bits → $2^w$ writers, each with $2^{96-w}$ messages.

**Boundary conditions**

- Unique means across all places and all time **for that key**.
- Never wrap, cut down or reissue a value. Stop with an error instead.
- A full counter needs a new writer ID. Full writer IDs need a new key.
- Lost certainty about what was used needs a new key.
