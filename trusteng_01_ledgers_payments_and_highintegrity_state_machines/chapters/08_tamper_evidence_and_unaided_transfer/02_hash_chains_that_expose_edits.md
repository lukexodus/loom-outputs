## Hash Chains That Expose Edits

### Advance Organizer

**Goal.** Build a log in which changing, removing or reordering an earlier record makes a check fail, and predict *where* it fails.

**When this applies.** Use it for records that should never change after they are written, such as journal entries, approval records and audit records.

**Prerequisites, in one line each:**

- **Idempotent server (ch04.it03):** a repeated request has its effect once, and you stored a *request fingerprint* (a hash) to catch a reused key with a different body.
- **Audit trail (ch08.it01):** it must answer who did what, when and why.
- **Also assumed:** append-only journal, zero-sum posting lines, detection versus prevention, and short programs with loops and functions.

**The path.** We need **hashes** first, because a chain is made of them. We then need one **fixed way to write a record**, because a hash reads bytes, not records. Only then can we build the **chain**.

**Scope for this unit:** one program appends records, one at a time.

All code outputs and digests shown below come from actually running the code.

> [!question] Entry Prediction  
> A journal has four entries. Next to each one you store a fingerprint of *that entry only*. A checker recomputes every fingerprint and compares.
>
> Someone with full database access deletes the second entry, fingerprint and all. What does the checker report?

> [!check]- Answer & Why  
> It reports that everything is fine. Each surviving entry still matches its own fingerprint, and nothing that survives ever mentioned the deleted one. To notice a removal, the remaining records must **remember** what came before them.

### Conceptual Why + Worked Example

#### Step 0: The failure that gets past your other checks

Here is a sale in your journal, using debit positive and credit negative, in minor units:

| Account | Amount |
| --- | --- |
| `wallet:cara` | +2500 |
| `payable:ana` | −2250 |
| `revenue:fees` | −250 |

Someone changes `payable:ana` to `payable:ben`. The entry still sums to zero. The system-wide total is still zero. If they also update both stored balances, the recomputation check agrees too. Ana's money is now Ben's.

Append-only privileges stop your application's database role from doing this. They do not stop everyone: in PostgreSQL, a superuser bypasses all permission checks except the right to log in. So besides **preventing** edits, we want to **detect** them. [postgresql](https://www.postgresql.org/docs/17/role-attributes.html)

#### Step 1: What a hash is

A **hash function** is a program that takes any input and returns a short, fixed-length fingerprint called a **digest**. We use one specific function, **SHA-256**. Its digest is usually written as 64 characters from `0-9` and `a-f`.

```python
import hashlib
hashlib.sha256(b"pay ana 2250").hexdigest()   # starts a90506593962...
hashlib.sha256(b"pay ana 2251").hexdigest()   # starts 4658d7cf727e...
```

The `b` means "give me **bytes**", the raw numbers that files and networks actually carry.

| Property | Plain meaning | Why we care |
| --- | --- | --- |
| Deterministic | Same bytes in, same digest out | A check can be repeated later |
| Fixed length | A short or huge input gives the same size digest | Cheap to store |
| Change-sensitive | A changed message will very probably give a different digest | Edits show up |
| Preimage resistance | Given a random digest, finding an input that produces it is computationally infeasible | A digest cannot simply be run backwards |
| Collision resistance | Finding two different inputs with the same digest is computationally infeasible | A forger cannot swap in a different record with the same digest [fips180 4 +2](https://csrc.nist.gov/files/pubs/fips/180-4/final/docs/fips180-4.pdf) |

"Computationally infeasible" means too much computing work to carry out in practice. It does not mean mathematically impossible.

#### Hashing is not encryption

**Encryption** scrambles data so that someone holding a key can recover it. SHA-256 has no key and no "decrypt" step. Your record stays stored, fully readable, beside its digest.

A digest also does not reliably *hide* a value. If the possibilities are few, an attacker can hash each one and compare:

```python
def h(text):
    return hashlib.sha256(text.encode()).hexdigest()

target = h("payee=ana;amount=2250")
for n in range(1_000_000):
    if h(f"payee=ana;amount={n}") == target:
        print("recovered", n)      # prints: recovered 2250
        break
```

> [!question] Checkpoint 1  
> A teammate says, "We hash the card holder's record, so the data is protected if the database leaks." Name two things wrong with this.

> [!check]- Answer & Why  
> First, hashing adds a fingerprint and does not transform the stored record, so a leaked record is as readable as before. Second, even if only the digest leaked, predictable contents can be guessed by hashing candidates, as the loop above did. The preimage property describes a *random* digest, not a value drawn from a small, guessable set.

#### Step 2: One record, one byte sequence

We need this before chaining because a hash sees **bytes**. Two programs can hold the same record yet write it out differently:

| Text written | Digest starts |
| --- | --- |
| `{"amount": 2500, "currency": "USD"}` | `53ceb18ec8b1` |
| `{"currency": "USD", "amount": 2500}` | `c9cc8933dc1b` |

Nothing was tampered with, yet a checker would raise an alarm.

The opposite failure is worse. If you glue fields together with no boundaries, **different** records can produce the **same** text. Unit `1` with amount `25000` and unit `12` with amount `5000` both become `125000`.

**Canonical serialization** is a fixed rule that turns a record into exactly one byte sequence, keeping field boundaries clear. "Serialization" just means writing data out as a sequence of bytes. Our rule:

1. Write the record as JSON, so every value has a name and clear boundaries.
2. Sort object keys.
3. Add no optional spaces.
4. Encode as **UTF-8**, the standard way to turn text into bytes.
5. Reject floating-point numbers. Money stays in integer minor units.

A published standard for this job is RFC 8785, the JSON Canonicalization Scheme. The Python below is a restricted version for this unit, **not** a full implementation of that standard. If programs in different languages must agree, use a tested implementation of the standard. [rfc-editor](https://www.rfc-editor.org/rfc/rfc8785)

> [!question] Checkpoint 2  
> Your canonical function sorts keys. A record's posting lines are a **list**, loaded with a `SELECT` that has no `ORDER BY`. Is the output still guaranteed to be the same each time?

> [!check]- Answer & Why  
> No. Sorting keys orders the names inside an object. It leaves list items in the order you supplied, and a query without `ORDER BY` has no guaranteed row order. Store a line number and always load lines by it.

#### Step 3: Make each fingerprint remember the last one

Picture a bound journal where each page gets a wax seal. Before pressing a page's seal, you copy an imprint of the **previous page's seal** into it.

<!-- tapestry-visual:start id=ch08.it02.v1 -->
![Four journal pages with wax seals, each containing a miniature of the previous seal. Page 3 was replaced, so the miniature inside page 4's seal no longer matches page 3's new seal.](Attachments/ch08_it02_v1.jpg)
*Replacing page 3 leaves page 4 remembering a seal that is no longer there.*
<!-- tapestry-visual:end id=ch08.it02.v1 -->

**How the picture maps:** a page is a record, a seal is its digest, and the imprint is the previous digest fed into the next hash. **Where it breaks:** a real wax seal stays intact if you alter the writing, while a digest is computed *from* the writing. A real seal may need a private stamp, while anyone can compute a SHA-256 digest.

That is a **hash chain**. In symbols:

$$
h_n = H(h_{n-1} \,\Vert\, \text{record}_n)
$$

- $H$ is SHA-256.
- $\Vert$ means "join end to end".
- $\text{record}_n$ is the canonical bytes of record number $n$.
- $h_0$ is an agreed starting value called the **genesis value**. We use 64 zeros.

```mermaid
flowchart LR
    G["h0: genesis value"] --> H1["h1 = H(h0 + record 1)"]
    R1["record 1"] --> H1
    H1 --> H2["h2 = H(h1 + record 2)"]
    R2["record 2"] --> H2
    H2 --> H3["h3 = H(h2 + record 3)"]
    R3["record 3"] --> H3
```

#### Step 4: The complete worked example

First, canonical serialization:

```python
import hashlib, json

GENESIS = "0" * 64

def check_types(value):
    if isinstance(value, float):
        raise TypeError("floats are not allowed")
    if isinstance(value, dict):
        for key, item in value.items():
            if not (isinstance(key, str) and key.isascii()):
                raise TypeError("keys must be ASCII text")
            check_types(item)
    elif isinstance(value, list):
        for item in value:
            check_types(item)
    elif value is not None and not isinstance(value, (str, int)):
        raise TypeError("unsupported type")

def canonical(record):
    check_types(record)                    # fail loudly, never guess
    text = json.dumps(record, sort_keys=True,
                      separators=(",", ":"), ensure_ascii=False)
    return text.encode("utf-8")
```

Next, the chain itself:

```python
def link_hash(prev_hash, record):
    # prev_hash is always 64 characters, so the join point is unambiguous
    data = prev_hash.encode("ascii") + canonical(record)
    return hashlib.sha256(data).hexdigest()

def append(log, record):
    prev = log[-1]["hash"] if log else GENESIS    # remember the past
    log.append({"record": record, "hash": link_hash(prev, record)})

def verify(log):
    prev = GENESIS
    for position, row in enumerate(log, start=1):
        if link_hash(prev, row["record"]) != row["hash"]:
            return position                # first place that does not fit
        prev = row["hash"]                 # carry the STORED hash forward
    return None                            # every link fits
```

Now four real entries:

```python
def entry(ref, lines):
    assert sum(amount for _, amount in lines) == 0   # still balanced
    return {"v": 1, "ref": ref, "actor": "checkout",
            "currency": "USD", "lines": lines}

records = [
    entry("topup-101", [["clearing:provider", 5000], ["wallet:cara", -5000]]),
    entry("sale-102",  [["wallet:cara", 2500], ["payable:ana", -2250],
                        ["revenue:fees", -250]]),
    entry("topup-103", [["clearing:provider", 4000], ["wallet:dev", -4000]]),
    entry("sale-104",  [["wallet:dev", 1200], ["payable:ben", -1080],
                        ["revenue:fees", -120]]),
]
log = []
for r in records:
    append(log, r)
```

| Position | Reference | Digest starts |
| --- | --- | --- |
| 1 | `topup-101` | `8c18228549e7` |
| 2 | `sale-102` | `24d7e9e0a8e1` |
| 3 | `topup-103` | `baa593278be4` |
| 4 | `sale-104` | `c6ed166c574a` |

`verify(log)` returns `None`. In a database, you would keep a position column and read rows with `ORDER BY` on it.

#### Step 5: Predict the failure position

To predict, walk the rows and ask one question at each: **"Was this row's digest made from the digest now above it, and from the record now beside it?"**

| Tampering | First failure | Why |
| --- | --- | --- |
| Edit entry 2 (Ana → Ben), leave its digest | 2 | Record no longer matches its digest |
| Edit entry 2 **and** recompute its digest | 3 | Row 3 was built on the old digest |
| Delete entry 2 | 2 | Old row 3 moves up, but remembers row 2 |
| Swap entries 2 and 3 | 2 | The new row 2 was built on a different predecessor |
| Insert a forged, correctly hashed row after entry 2 | 4 | The forged row fits; old row 3, now fourth, does not |

The position tells you **where the chain first stops fitting**. It does not say what kind of change happened or who made it.

> [!question] Checkpoint 3  
> Why does editing entry 2 and recomputing only its digest move the failure to row 3, instead of removing it?

> [!check]- Answer & Why  
> The edit changes $h_2$. Row 3's stored digest was computed from the **old** $h_2$. Hiding the change means recomputing $h_3$, which then breaks row 4, and so on to the end. One edit forces a rewrite of every later digest.

### Faded Example

A different workflow: an approval log for refunds. Each row now **also stores** the previous digest in a `prev` field. This lets the checker say *which kind* of mismatch it found.

```python
def append(log, record):
    prev = log[-1]["hash"] if log else GENESIS
    log.append({"record": record, "prev": prev,
                "hash": link_hash(prev, record)})

def diagnose(log):
    expected = GENESIS
    for position, row in enumerate(log, start=1):
        if ______(a)______ != expected:
            return ("link", position)
        if ______(b)______ != row["hash"]:
            return ("content", position)
        expected = ______(c)______
    return None
```

The log holds three approvals. Each record includes actor, action, time, reason, correlation ID, currency and integer amount.

> [!question] Fill the blanks, then predict  
> Fill (a), (b) and (c). Then give the output of `diagnose` for each case, starting from a clean log each time unless stated:
>
> 1. The amount in row 2 is edited.
> 2. After case 1, row 2's digest is also recomputed.
> 3. Row 2 is deleted.
> 4. Rows 2 and 3 are swapped.

> [!check]- Answer & Why  
> **(a)** `row["prev"]`. This asks whether the row points at the digest that really precedes it.
>
> **(b)** `link_hash(row["prev"], row["record"])`. This asks whether the stored digest matches the row's own contents.
>
> **(c)** `row["hash"]`. The next row must remember this one.
>
> 1. `("content", 2)`: the pointer is fine, the contents changed.
> 2. `("link", 3)`: row 2 now agrees with itself, but row 3 still points at its old digest.
> 3. `("link", 2)`: the row now second points at a digest that is gone.
> 4. `("link", 2)`: the row now second points at the row that used to be above it.
>
> Cases 3 and 4 look identical. The extra field narrows the diagnosis but does not reconstruct what happened. It also adds no protection by itself, since someone who can edit digests can edit `prev` too.

### Boundary Conditions & Failure Modes

#### Changes this chain does not catch

| Situation | `verify` result | Why |
| --- | --- | --- |
| Newest entry deleted | Passes | No later row remembers it |
| Entry 2 edited, digests 2 to 4 all recomputed | Passes | The chain is consistent again |
| `sale-102` appended a second time | Passes | A duplicate is a validly linked new row |
| Entry was wrong when first written | Passes | The chain records what was written, not whether it was right |

The first two matter a great deal. A chain stored entirely where the attacker can write is only a partial defence. Closing that gap is the next unit's job.

For duplicates, keep the **unique business reference** and idempotent handling from ch04.it03. For wrong entries, append a **reversing entry**; never edit the original.

#### The keyed variant

From ch04.it04, **HMAC** is a hash that also needs a secret key. A plain SHA-256 needs no key, so anyone who can write rows can recompute them. Building the chain with HMAC means a rewriter also needs the key. It does not help against someone who has that key, and deleting the newest row still passes.

#### False alarms from your own system

- **Storage that rewrites text.** PostgreSQL's `jsonb` type does not preserve white space or the order of object keys. Never assume the bytes you read back are the bytes you wrote; load the values and canonicalize again. [postgresql](https://postgresql.org/docs/9.4/static/datatype-json.html)
- **Changed values or formats.** A timestamp read back in another format, or `2500` returned as `2500.0`, is a different input. Fix one format for each field.
- **Look-alike text.** The same visible character can be encoded in more than one way. RFC 8785 requires systems to preserve Unicode string data "as is", so do not silently "clean" stored text. [rfc-editor](https://www.rfc-editor.org/rfc/inline-errata/rfc8785.html)
- **Changing the rule.** If you alter `canonical`, old rows may stop verifying. The `"v"` field records which rule to use, so keep the old rules available.

#### Placement

Write the chain row **in the same database commit** as the journal entry. Otherwise a crash between the two leaves money recorded without evidence, or evidence of money that was never recorded.

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before trying these.

> [!question] Problem 1: predict  
> A clean chain has five rows and uses `verify`. For each separate change, give the returned value and a reason.
>
> 1. The record in row 4 is edited.
> 2. Row 2 is edited and its digest recomputed.
> 3. Row 3 is deleted.
> 4. Rows 4 and 5 are swapped.
> 5. Row 5 is deleted.
> 6. Row 3 is edited and digests 3, 4 and 5 are recomputed.
>
> Then write `append` and `verify` from memory, assuming `canonical` exists.

> [!check]- Answer & Why
>
> 1. `4`: the record does not match its digest.
> 2. `3`: row 3 was built on the old $h_2$.
> 3. `3`: the old row 4 now sits third but was built on the deleted $h_3$.
> 4. `4`: the old row 5 now follows $h_3$, not the $h_4$ it was built on.
> 5. `None`: nothing later depends on row 5.
> 6. `None`: every link was rebuilt.
>
> Your code is right if it starts from a fixed genesis value, hashes the previous digest joined with the canonical record, and reports the first mismatch. Compare it with Step 4.

> [!question] Problem 2: transfer  
> A property company logs approvals to release tenant deposits. Each row stores:
>
> `sha256(f"{approver}{unit}{amount_cents}".encode()).hexdigest()`
>
> A nightly job recomputes each row's digest on its own. The table also holds action, time and reason. A client that times out resends its approval request.
>
> Find the design's weaknesses, give a concrete attack or failure for each, propose a repair, and state what your repair still cannot detect.

> [!check]- Answer & Why
>
| Weakness | Concrete failure | Repair |
| --- | --- | --- |
| Rows are not linked | Delete or reorder rows and the job still passes | Chain each digest to the previous one |
| Field boundaries are lost | Unit `1`, 25000 cents and unit `12`, 5000 cents give the same input for one approver | Canonical serialization with named fields |
| Action, time and reason are not hashed | Change "deny" to "approve" unnoticed | Hash the whole record, with a format version |
| Retry can append twice | Two valid rows for one intent | Unique business reference and idempotent handling |
>
> Also write the chain row in the same commit as the approval. A chain alone would **not** fix the retry problem, because it accepts any correctly linked row.
>
> Still undetected: removal of the newest rows, a full recomputation from the edited row onward, and an approval that was wrong when first recorded.

### Retention Anchors

**Decision triggers**

| When you hear... | Think... |
| --- | --- |
| "This record must never change" | Append-only **plus** a chain for detection |
| "We hash each row" | What notices a missing row? |
| "We concatenate the fields" | Where are the boundaries? |
| "It's hashed, so it's secret" | It is not encrypted, and it may be guessable |

**Invariants**

- $h_n = H(h_{n-1} \Vert \text{record}_n)$, starting from a fixed genesis value.
- The same record must always produce the same bytes.
- A journal entry and its chain row commit together.
- Corrections are new rows.

**Common traps**

- Treating a passing check as proof that nothing was removed from the end.
- Treating the failure position as proof of which row someone touched.
- Treating the chain as a replacement for balance checks, unique references or reconciliation.

**Explain it back:** in two sentences, say why a per-row digest misses a deleted row and why a chain catches a deleted middle row. If you can also name one change the chain misses, you are ready for the next unit.
