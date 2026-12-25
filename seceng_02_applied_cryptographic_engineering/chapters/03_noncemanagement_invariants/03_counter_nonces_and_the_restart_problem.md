## Counter Nonces and the Restart Problem

### Advance Organizer

**Goal.** By the end of this unit you can:

- spot nonce reuse in a service whose counter resets,
- write an allocator (the small piece of code that hands out nonces) that saves a range to disk *before* using it, and
- explain why rewinding the whole disk still defeats that allocator.

**Refreshers.**

- **Failing closed:** when a safety step fails, the code raises an error and does not carry on with the risky action.
- **Two messages, one nonce:** sealing two messages with AES-GCM under the same key and nonce leaks the XOR of the plaintexts and opens the door to forged tags.

**When this applies.** You use a counter to make nonces for an AEAD key, and that key lives longer than one run of your program. Throughout this unit, **one program, handling one request at a time, is the only user of the key**. The next unit covers many writers.

**Words you need.**

| Term | Plain meaning |
| --- | --- |
| Process | One running copy of a program |
| Memory (RAM) | Fast working space, **erased** when the process ends |
| Disk | Storage that survives the process ending |
| Crash | The process stops suddenly, possibly between any two lines |
| Restart | A new process starts, with fresh memory |
| Persist / durable write | Save to disk so that it survives a crash or power cut |

A **counter nonce** is a nonce made from a number that goes up by one for each message. A nonce is public, so it is fine for an attacker to guess the next one. It only has to **never repeat under the same key**.

### The broken service

This code is in production. The key is loaded from configuration, so it is the same after every restart.

```python
class Sealer:
    def __init__(self, key):
        self.key = key
        self.counter = 0                      # lives only in memory

    def seal(self, plaintext, aad):
        nonce = self.counter.to_bytes(12, "big")   # number -> 12 bytes, biggest byte first
        self.counter += 1
        return nonce + aead_seal(self.key, nonce, plaintext, aad)
```

> [!question] Entry Prediction
>
> 1. The service seals 3 messages, is redeployed (restarted), then seals 2 more. Which nonces are used twice?
> 2. A colleague proposes: "Save the counter to disk right after each encryption." Is that enough?

> [!check]- Answer & Why
>
> 1. Nonces **0 and 1** are reused. Before the restart the service used 0, 1, 2. The new process runs `self.counter = 0` and uses 0, 1 again, with the same key.
> 2. **No.** A crash can land after the encrypted message has left the service but before the new counter value reaches disk. The restarted process then reads the old value and uses it again.

### Conceptual Why + Worked Example

#### Step 1: See the damage

"The counter only goes up, so every value is unique" is **false**. It only goes up *within one process*. The uniqueness rule covers **the whole life of the key**, across every restart.

Here are two 4-byte messages sealed with nonce 0, one before the restart and one after. Same key and nonce give the same keystream. (The keystream bytes are made up for illustration.)

|  | Byte 1 | Byte 2 | Byte 3 | Byte 4 |
| --- | --- | --- | --- | --- |
| Plaintext 1, `"4821"` | `34` | `38` | `32` | `31` |
| Plaintext 2, `"0000"` | `30` | `30` | `30` | `30` |
| Keystream (same for both) | `9C` | `1F` | `77` | `A0` |
| Ciphertext 1 | `A8` | `27` | `45` | `91` |
| Ciphertext 2 | `AC` | `2F` | `47` | `90` |
| Ciphertext 1 XOR Ciphertext 2 | `04` | `08` | `02` | `01` |

The keystream cancels out. An attacker who only recorded the traffic, and who knows message 2 was `"0000"`, computes `04 08 02 01` XOR `30 30 30 30` = `34 38 32 31`, which is `"4821"`.

A longer key does not help. AES-256 with a resetting counter fails in the same way as AES-128, because the attacker never needs the key to do this.

#### Step 2: Reject "save after encrypting"

Suppose the disk holds the next number to use, currently 41.

| Order of events | Disk says |
| --- | --- |
| Read 41 from disk | 41 |
| Seal message A with nonce 41 and send it | 41 |
| **Crash before saving 42** | 41 |
| Restart, read 41 | 41 |
| Seal message B with nonce 41 | reuse |

**The rule:** disk must record that a number is taken **before** the number is used. A crash in between then only wastes a number. Wasting is harmless, because nonces must be *different*, not *consecutive*.

#### Step 3: Reserve a range, not one number

You could do a durable write before every message. That is safe, but a durable write is typically far slower than encrypting a small message.

A **durably reserved counter range** fixes this. You write one number to disk that means "everything below this may already be used". Then you hand out that whole block from memory.

**The invariant** (a statement that must always stay true):

$$
\text{every number ever used} < \text{number stored on disk}
$$

After a restart you cannot know how much of the old block was used, so you **skip all of it** and reserve a new one.

```mermaid
flowchart TD
    A["take() called"] --> B{"next == limit?"}
    B -- "no, numbers left in block" --> F["hand out next, then add 1"]
    B -- "yes, block used up" --> C["durably write limit + BLOCK"]
    C -- "write fails" --> X["raise error, nothing is encrypted"]
    C -- "write confirmed" --> D["limit = limit + BLOCK"]
    D --> F
```

#### Step 4: Make "durable" real

An ordinary file write may sit in temporary buffers for a while and vanish in a power cut. This Linux-style code forces it to the storage device.

```python
import os

def durable_write(path, value):
    tmp = path + ".tmp"
    with open(tmp, "wb") as f:
        f.write(value.to_bytes(12, "big"))
        f.flush()                 # program's buffer -> operating system
        os.fsync(f.fileno())      # operating system -> storage device
    os.replace(tmp, path)         # swap in the whole new file, never half of it
    folder = os.open(os.path.dirname(path) or ".", os.O_RDONLY)
    try:
        os.fsync(folder)          # make the swap itself durable
    finally:
        os.close(folder)

def read_state(path):
    with open(path, "rb") as f:   # a missing file raises an error
        data = f.read()
    if len(data) != 12:
        raise RuntimeError("counter state is damaged")
    return int.from_bytes(data, "big")
```

This assumes the storage device really does keep what it says it has saved.

#### Step 5: The allocator

```python
BLOCK = 1000

class NonceAllocator:
    def __init__(self, path):
        self.path = path
        saved = read_state(path)      # no fallback to 0
        self.next = saved             # skip everything possibly used
        self.limit = saved            # nothing reserved yet in this run

    def take(self):
        if self.next == self.limit:
            new_limit = self.limit + BLOCK
            durable_write(self.path, new_limit)   # 1. record on disk
            self.limit = new_limit                # 2. only then allow use
        value = self.next
        self.next += 1
        return value.to_bytes(12, "big")

def seal(allocator, key, plaintext, aad):
    nonce = allocator.take()          # if this raises, we never encrypt
    return nonce + aead_seal(key, nonce, plaintext, aad)
```

Why each choice matters:

- **`read_state` has no fallback.** A missing file means "I don't know what was used", which is very different from "nothing was used".
- **`next = limit = saved`** forces a fresh reservation before the first nonce of every run.
- **The write comes before `self.limit` changes.** If the write raises, `next == limit` still holds, so no number escapes. This is failing closed.

The file is set to zero **once**, by a deliberate setup step, when the key is brand new:

```python
durable_write("counter.state", 0)   # never part of normal startup
```

#### Trace it through a crash

| Event | `next` after | `limit` after | Disk | Nonce used |
| --- | --- | --- | --- | --- |
| Start | 0 | 0 | 0 | none |
| First `take()` | 1 | 1000 | 1000 | 0 |
| Two more calls | 3 | 1000 | 1000 | 1, 2 |
| **Crash** | lost | lost | 1000 |  |
| Restart | 1000 | 1000 | 1000 | none |
| `take()` | 1001 | 2000 | 2000 | 1000 |

Numbers 3 to 999 are never used. That is the intended price.

### Faded Example

> [!question] Fill the blanks, then trace  
> An audit-log service uses blocks of 500. Complete (A) to (E).
>
> 
>
```python
class LogNonces:
    def __init__(self, path):
        self.path = path
        saved = ____(A)____
        self.next = saved
        self.limit = ____(B)____

    def take(self):
        if ____(C)____:
            new_limit = self.limit + 500
            ____(D)____
            ____(E)____
        value = self.next
        self.next += 1
        return value.to_bytes(12, "big")
```
>
> Then: the disk starts at 0. The service takes 3 nonces, crashes, restarts, and takes 1. Which number is that, and what does the disk say?

> [!check]- Answer & Why
>
> - **(A)** `read_state(path)`. It raises if the state is missing or the wrong size, so the service does not guess.
> - **(B)** `saved`. The new run starts with an empty range.
> - **(C)** `self.next == self.limit`. The reserved numbers are used up.
> - **(D)** `durable_write(self.path, new_limit)`. Disk must know first.
> - **(E)** `self.limit = new_limit`. This is reached only if (D) succeeded. Swapping (D) and (E) would let a later call hand out unrecorded numbers after a failed write.
>
> **Trace:** the nonce is **500** and the disk says **1000**. The first run reserved everything below 500, so the restart skips to 500 and reserves the next block before using it.

### Boundary Conditions & Failure Modes

#### Ordinary operational mistakes

| Situation | Danger | Correct behaviour |
| --- | --- | --- |
| State file missing on a new server or a fresh container | Code assumes 0 and reuses nonces | Refuse to start |
| Setup script writes 0 on **every** deploy | Same reset, hidden in tooling | Write 0 only when the key is created |
| Disk full, write fails | Code logs the error and continues | Let the error stop encryption |
| Write without `fsync` | Power cut brings back an old value | Confirm durability before use |
| A second process uses the same key and file | Both may hand out the same numbers | Outside this design (next unit) |

A larger `BLOCK` means fewer slow writes and more wasted numbers per restart. Waste is tiny compared with the space: a million restarts, each wasting a million numbers, use about $10^{12}$ values out of $2^{96}$ (about $8 \times 10^{28}$).

#### Snapshot restore: the failure this code cannot fix

A **snapshot** is a saved copy of a machine's disk (sometimes its memory too) at one moment. **Restoring** it, also called a **rollback**, rewinds the machine to that moment. The counter file rewinds with everything else.

```mermaid
sequenceDiagram
    participant S as Service
    participant D as Disk
    participant P as Snapshot
    D->>P: snapshot taken while file says 1000
    S->>D: later reservations raise file to 5000
    Note over S: nonces used up to 4200
    P->>D: restore, file says 1000 again
    D->>S: restarted service reads 1000
    Note over S: hands out 1000 a second time
```

Nonces 1000 through 4200 will now be issued again, which is 3201 reused values.

**Why the allocator cannot notice:** after the restore, the disk looks exactly as it did at an earlier, legitimate moment. A program given identical information cannot tell that time has passed. The invariant is broken, and nothing on that disk can show it.

To survive this, something must **not rewind**:

- Keep the reserved limit in a separate durable store that is not restored along with this machine. If that store can also be rolled back, you have only moved the problem.
- Or make the recovery procedure block the restored machine from encrypting with that key.

A snapshot that includes **memory** is worse. The resumed process gets its old `next` and `limit` back and continues handing out numbers from the old block without reading *any* store. An external store does not help until the next reservation, so such a resumed image must be prevented from encrypting with that key. Cloning a running machine creates the same hazard.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: audit this allocator  
> Find every way it can reuse or mishandle a nonce. Give a concrete crash trace, then state the fix.
>
> 
>
```python
class TicketNonces:
    def __init__(self, path):
        self.path = path
        try:
            self.next = read_state(path)
        except FileNotFoundError:
            self.next = 0

    def take(self):
        value = self.next
        self.next += 1
        if self.next % 100 == 0:
            durable_write(self.path, self.next)
        return value.to_bytes(12, "big")
```

> [!check]- Answer & Why  
> **Bug 1: the disk lags behind use.** It records where the counter *has been*, and only every 100 messages. Suppose 150 messages use nonces 0 to 149, then the process crashes. Disk says 100. The restart reissues **100 to 149**. The durable write is real, but it happens in the wrong order.
>
> **Bug 2: missing state becomes 0.** A crash during the first 99 messages leaves no file, so the restart begins at 0. Losing the file at any later time does the same.
>
> **Bug 3: it fails open.** If `durable_write` raises, `self.next` has already moved on. That one call errors, but the next 99 calls succeed with numbers the disk never recorded.
>
> **Fix:** remove the fallback, initialise the file once at key creation, and durably write the *upper limit* of a block before handing out any number in it, updating the in-memory limit only after the write succeeds.

> [!question] Transfer: the clinic kiosk  
> A kiosk encrypts patient intake forms with AES-256-GCM. It runs in a virtual machine (a software-simulated computer). The developer implemented range reservation correctly, with the state file on the machine's own disk. The IT runbook says: "If the kiosk misbehaves, restore last night's machine image and carry on."
>
> Is this safe? Say what happens and what you would require.

> [!check]- Answer & Why  
> **Not safe.** The image restores the key **and** yesterday's counter file. Every nonce used since last night's image can be issued again for *different* patient forms. That leaks XORs of plaintexts and permits forgeries. The correct allocator code and the 256-bit key change neither.
>
> **Require**, before the kiosk encrypts again after a restore, one of these:
>
> - the reserved limit lives in a durable store outside the machine image, which the runbook never rolls back, and the kiosk refuses to encrypt if it cannot read and update it, or
> - the restored kiosk is blocked from encrypting with the old key.
>
> With the external store, the runbook must also require a **fresh boot**. Resuming a saved memory image would bring back a partly used block without consulting the store.

### Retention Anchors

**Decision triggers.** Ask "where does this number come from after a restart?" whenever you see:

- `counter = 0` in a constructor,
- `except FileNotFoundError:` followed by a default value,
- a save that comes *after* encryption,
- the words *restore, snapshot, clone, redeploy* near a long-lived key.

**Invariants.**

- No (key, nonce) pair repeats for the whole life of the key.
- The durable limit is above every number ever used.
- Record first, use second.
- If you cannot prove a number is unused, do not encrypt.

**Error traps.**

| Tempting thought | Reality |
| --- | --- |
| "It only increases, so it is unique." | Only within one process run |
| "I save it right after encrypting." | A crash fits in the gap |
| "Skipped numbers are a bug." | Skipping is how safety is kept |
| "It's on disk, so it's safe." | A disk rollback rewinds it |
| "We use a 256-bit key." | Key length does not repair nonce reuse |
