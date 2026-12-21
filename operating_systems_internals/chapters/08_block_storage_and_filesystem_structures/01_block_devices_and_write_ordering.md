## Block Devices and Write Ordering

### Advance Organizer

In virtual memory you worked with RAM, which forgets everything when power is lost. **Storage** (an SSD or a hard disk) is supposed to remember. This unit asks exactly *when* it remembers, and *in what order*.

The problem it solves: the kernel saves a record, then saves a "ready" flag. The power fails. After restart the flag says ready, but the record is old garbage.

Three refreshers:

- **Bytes and hex:** a byte is 8 bits, and `0x200` is hexadecimal for 512.
- **Processes from user space:** a program cannot drive the disk itself, so it asks the kernel.
- **Interrupts:** a device can signal the CPU asynchronously, which is how it reports that a request has finished.

```mermaid
flowchart LR
    K["Kernel"] -->|"write command"| C["Device write cache<br/>(lost on power cut)"]
    C -->|"later, in the device's order"| M["Stable media<br/>(kept without power)"]
    C -.->|"done (interrupt)"| K
```

Two words used throughout:

- The kernel **issues** a command when it sends it to the device.
- A command **completes** when the device reports "done".

### Entry Prediction

> [!question] Commit before reading on  
> The kernel writes record **A** and waits until the device says "done". Then it writes flag **B** and waits for "done". Then the power is cut. The device has its own temporary memory for incoming writes.
>
> Which results are possible after restart?
>
> 1. Neither, A only, or both
> 2. Both, guaranteed
> 3. Neither, A only, B only, or both

> [!check]- Answer & Why  
> **Option 3.** "Done" can mean only that the device has *received* the data into temporary memory. The device may copy B to permanent storage before A. Waiting told the kernel that both writes arrived, not that either one is safe.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Sectors and blocks

A **block device** stores data as a numbered row of fixed-size chunks. You read or write whole chunks by number, not single bytes.

- A **sector** is the unit the device reads and writes, commonly 512 or 4096 bytes.
- A **block** is a larger unit the kernel works in, made of consecutive sectors, commonly 4 KiB.

**Worked example.** Where is byte 10,000, with 512-byte sectors and 4 KiB blocks?

| Step | Calculation | Why |
| --- | --- | --- |
| Sector | $10000 = 19 \times 512 + 272$, so sector 19, offset 272 | The device addresses sectors |
| Block | $10000 = 2 \times 4096 + 1808$, so block 2, offset 1808 | The kernel manages blocks |
| Check | Block 2 is sectors 16 to 23, and $3 \times 512 + 272 = 1808$ | Sector 19 is the fourth sector of block 2 |

To change that one byte, the kernel reads at least sector 19 into RAM, changes the byte, and writes the whole sector back. This is a read-modify-write, the same three-step shape you saw with shared variables.

> [!question] Faded example  
> Locate byte 21,000. Give its sector, its offset in the sector, its block, and the sectors that block covers.

> [!check]- Answer & Why  
> $21000 = 41 \times 512 + 8$, so **sector 41, offset 8**. $21000 = 5 \times 4096 + 520$, so **block 5, offset 520**. Each block holds 8 sectors, so block 5 covers **sectors 40 to 47**. The quotient picks the chunk and the remainder picks the position inside it.

#### Step 2: The volatile device write cache

Many devices contain a **volatile write cache**: a small memory inside the device that holds incoming writes. *Volatile* means its contents vanish without power. **Stable media** is the part that keeps data without power.

Here A is a sector holding a record and B is a sector holding a flag. Both start as `old`.

| Time | Event | In cache, not yet saved | A on media | B on media |
| --- | --- | --- | --- | --- |
| 1 | write A completes | A | old | old |
| 2 | write B completes | A, B | old | old |
| 3 | device saves B first | A | old | **new** |
| 4 | power cut | (lost) | old | **new** |

The flag survived and the record did not.

#### Step 3: Flush as an ordering point

A **flush** is a command meaning "put your cached writes on stable media". When it completes, every write that had **completed before the flush was issued** is safe.

```mermaid
sequenceDiagram
    participant K as Kernel
    participant C as Device cache
    participant M as Stable media
    K->>C: write A
    C-->>K: A done
    K->>C: flush
    C->>M: save A
    C-->>K: flush done
    K->>C: write B
    C-->>K: B done
    Note over C,M: B reaches media later, or never if power fails first
```

Now cut the power at every possible moment. Results are written as (A, B).

| Power cut happens | Possible results |
| --- | --- |
| Before write A is issued | (old, old) |
| After A is issued, before the flush completes | (old, old), (new, old) |
| After the flush completes, before B is issued | (new, old) |
| After B is issued, with no second flush | (new, old), (new, new) |
| After a second flush completes | (new, new) |

**(old, new) appears in no row.** The flag can never survive without the record.

#### Step 4: The abstract rule

For a power cut at any moment:

- **Guaranteed set $G$:** writes that completed before the issue of a flush, where that flush completed before the cut.
- **Possible set $P$:** all other writes issued before the cut.
- **Excluded:** writes not yet issued.

The result is **all of $G$, plus any subset of $P$**. If $P$ holds $n$ writes, each changing a different single sector, there are $2^{n}$ possible results.

To ensure "if B survived, then A survived":

$$
\text{write A} \rightarrow \text{wait} \rightarrow \text{flush} \rightarrow \text{wait} \rightarrow \text{write B}
$$

To also ensure B itself is safe, wait for B, flush again, and wait again.

#### Worked example: counting results

A record occupies sectors R1 and R2. A flag occupies sector F. The sequence is: write R1 and R2, wait for both, flush, wait, write F, wait.

| Cut moment | $G$ | $P$ | Count | Reasoning |
| --- | --- | --- | --- | --- |
| Flush still running | none | R1, R2 | $2^2 = 4$ | The flush promises nothing until it completes |
| After F completes | R1, R2 | F | $2^1 = 2$ | The record is fixed, the flag may or may not survive |
| Same, but the flush was omitted | none | R1, R2, F | $2^3 = 8$ | Completion alone guarantees nothing here |

> [!question] Faded example  
> Issue writes X and Y. Wait for **X only**. Issue a flush while Y is still unfinished. Wait for the flush. Issue Z, and wait for Y and Z. Cut the power. What are $G$ and $P$, and how many results are possible? Each write changes a different sector.

> [!check]- Answer & Why  
> $G = \{X\}$ and $P = \{Y, Z\}$, giving **4 results**. Y was issued before the flush but had not *completed* when the flush was issued, so the flush need not cover it. The fact that Y completed later does not move it into $G$.

### First-Principles Mechanism & Misconceptions

**Why have a cache at all?** [Inference] Saving to media is much slower than receiving data into the cache. Reporting "done" early lets the kernel continue, and lets the device group and schedule its saving work efficiently. The price is that "done" and "safe" become two separate events.

**Why two waits?**

- Without the wait *before* the flush, the flush may not cover A.
- Without the wait *after* the flush, B may reach media while the flush is still working on A.

> [!question] Misconception 1. Predict first  
> "I issued A before B, so B cannot be on media unless A is." True or false?

> [!check]- Answer & Why  
> **Refute:** in the Step 2 table, A was issued first, yet only B survived.  
> **Repair:** issue order is not persistence order. Put a completed flush between A and B, with a wait on each side of it.

> [!question] Misconception 2. Predict first  
> The completion interrupt for a write has arrived. Can the kernel now promise that the data will survive a power cut?

> [!check]- Answer & Why  
> **Refute:** with a volatile cache, the data may exist only inside that cache.  
> **Repair:** completion means "the device has it". A later flush that completes means "the media has it".

#### Boundary conditions

- **No volatile cache.** Some devices save before reporting "done" (*write-through*). Others have backup power that protects the cache. There, a completed write is safe if the device keeps that promise. You must **still wait** for A before issuing B, because two unfinished writes may land in either order.
- **Single sectors.** This model *assumes* each sector ends up entirely old or entirely new. Check that assumption against the device's documentation.
- **Several sectors.** [Unverified] Do not assume a multi-sector write is all-or-nothing without a device-specific guarantee. An unguaranteed 4 KiB write over 512-byte sectors has 8 sectors, so up to $2^8 = 256$ old/new mixtures under this model.
- **Repeated writes to one sector.** It ends with one of the candidate values, so the simple $2^{n}$ count no longer applies.
- **Honest hardware.** The model assumes a completed flush really did what it claims.
- **User programs.** A program's `write()` returning is weaker still, because the bytes may only be in the page cache in RAM. This unit covers what the kernel sends to the device.

**Optional, read-only check on a Linux machine** (replace `sda` with your device name):

```bash
lsblk -d -o NAME,LOG-SEC,PHY-SEC
cat /sys/block/sda/queue/write_cache
```

The first command shows the sector sizes the device reports. The second prints `write back` (the kernel treats the cache as volatile and uses flushes) or `write through`.

### Contrasting Cases

The requirement in every row is: **if the flag survives, the record survives**. Assume a volatile cache.

| Sequence | Safe? | Why |
| --- | --- | --- |
| write R, write F | No | Nothing controls which is saved first |
| write R, wait, write F, wait | No | Both may still be only in the cache |
| write R, write F, wait, flush, wait | **No** | Both are safe *at the end*, but a cut before the flush completes can leave only F |
| write R, flush (without waiting for R), wait for flush, write F | No | The flush may not cover R |
| write R, wait, flush, wait, write F | **Yes** | R is on media before F even exists at the device |

The third row is the key non-example. A flush makes earlier completed writes **durable** (safe without power). It creates **ordering** only between what completed before it and what you issue after it completes.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> State what a completed flush guarantees. Then name the two waits needed to order write A before write B, and say what each prevents.

> [!check]- Answer & Why  
> A completed flush guarantees that writes **completed before it was issued** are on stable media. Wait for **A's completion** before issuing the flush, or the flush may miss A. Wait for the **flush's completion** before issuing B, or B may be saved while A is still only in the cache.

> [!question] 2. Discrimination  
> Sector 800 holds a record and sector 900 holds a flag. The cache is volatile.
>
| Time (ms) | Design P | Design Q |
| --- | --- | --- |
| 0.0 | issue write 800 | issue write 800 |
| 0.1 | 800 done, issue flush | 800 done, issue write 900 |
| 0.2 |  | 900 done, issue flush |
| 3.0 | flush done, issue write 900 |  |
| 3.1 | 900 done |  |
| 5.0 |  | flush done |
>
> List the possible results for each design with a cut at 1.0 ms, then at 6.0 ms. Which design meets the requirement?

> [!check]- Answer & Why  
> Results are (record, flag).
>
| Cut | Design P | Design Q |
| --- | --- | --- |
| 1.0 ms | (old, old), (new, old) | all four, including (old, new) |
| 6.0 ms | (new, old), (new, new) | (new, new) |
>
> **Only P is safe.** Q looks better at 6.0 ms because both sectors are guaranteed by then. A design must hold at **every** cut moment, and Q fails at 1.0 ms. P can lose the flag, but that is allowed: a missing flag never claims that a bad record is ready.

> [!question] 3. Novel transfer  
> A settings record fills 8 sectors. There are two storage slots, S1 and S2, and a one-sector **selector** naming the slot to read. The selector currently says S1. Design an update such that, after any power cut, the selector names a complete record. The update must be safe on media before you report "saved". State your assumption.

> [!check]- Answer & Why
>
> 1. Write the new record to the unused slot **S2** (8 sectors).
> 2. Wait for all 8 to complete.
> 3. Flush, and wait.
> 4. Write the selector to say S2.
> 5. Wait for it to complete.
> 6. Flush, and wait.
> 7. Report "saved".
>
> Before step 3 finishes, S2 may be any mixture, but the selector still names the untouched S1. After step 3, S2 is wholly safe, so either selector value names a complete record.
>
> Step 6 matters for both the "saved" promise and the *next* update. Without it, the next update could start overwriting S1 while the selector's change is still only in the cache. A cut could then leave the selector naming a half-overwritten S1.
>
> **Assumption:** the one-sector selector is all-or-nothing, and the device honors flushes.

> [!question] 4. Spiral link: memory ordering  
> A programmer says: "I set the ready flag with a **release** store, and the reader uses an **acquire** load. So after a power cut, a surviving flag implies surviving data." Is this right? What is similar, and what is different?

> [!check]- Answer & Why  
> **Wrong.** Acquire and release create happens-before between threads on a *running* machine. They control what another core is allowed to observe in memory. They send no flush to a storage device and make nothing survive power loss.
>
> **Similar:** both follow the pattern "make the data ready before publishing the flag", and in both, program order alone is not enough.  
> **Different:** memory ordering is about *visibility to other threads*. Flush ordering is about *survival on media*.

### Retention Anchors

**Primitives**

- **Sector:** the device's read/write unit. **Block:** a group of consecutive sectors.
- **Volatile write cache:** holds received writes and loses them without power.
- **Flush:** makes previously *completed* writes safe.

**Causal edges**

- Volatile cache → "done" does not mean "safe".
- Device chooses when to save → issue order does not mean persistence order.
- Wait → flush → wait → next write → ordering across power cuts.
- Result after a cut = all of $G$ + any subset of $P$.

**Refuted misconceptions**

- ✗ "Writes persist in the order issued."
- ✗ "A completed write is on stable media."
- ✗ "One flush after both writes orders them."

**Test for any design:** cut the power between every pair of steps and ask whether any allowed result breaks the requirement.
