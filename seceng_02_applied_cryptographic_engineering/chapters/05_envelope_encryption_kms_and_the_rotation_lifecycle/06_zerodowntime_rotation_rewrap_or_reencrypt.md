## Zero-Downtime Rotation: Re-wrap or Re-encrypt

### Advance Organizer

**Goal.** Given a system that stores encrypted rows, choose the correct rotation operation and order it as deploy steps so that every row stays readable, including during a rollback. Then prove the work is finished.

**What you are building on:**

- **Failing closed (ch00.it04):** when a check fails, raise an error and stop, and never guess or continue with partial results.
- **Key states (ch05.it05):** an *active* key may protect new data, a *decrypt-only* key may only open old data, and a *destroyed* key is gone for good.
- **Envelope encryption (ch05.it02):** a data encryption key (DEK) encrypts the data, and a key-encryption key (KEK) held in a key management service (KMS) wraps the DEK.
- **Self-describing header (ch05.it04):** each stored record says which format version and which KEK it needs.

**When this applies.** A rotation trigger has fired (a cryptoperiod ended, a key may be exposed, or an algorithm must change), and the service cannot be switched off while you respond.

**Words used here:**

| Term | Meaning |
| --- | --- |
| Instance | One running copy of your application |
| Rolling deploy | Replacing instances a few at a time, so old and new code run together |
| Rollback | Returning to the previous code or setting after a problem |
| Backfill | A background job that converts data already stored |

> [!question] Entry Prediction  
> This script runs in a service with 8 instances, upgraded by rolling deploy. The old code had `WRITE_KEK = "kek-1"`. Users keep editing notes while it runs. List every way a row can become unreadable or the job can fail.
>
> 
>
```python
WRITE_KEK = "kek-2"                      # was "kek-1"

def read_note(row):
    ctx = context_for(row)
    dek = kms.unwrap(WRITE_KEK, row.wrapped_dek, ctx)
    return aead_open(dek, row.nonce, row.ct, aad=ctx)

def rotate():
    for row in db.all_rows():
        ctx = context_for(row)
        dek = kms.unwrap("kek-1", row.wrapped_dek, ctx)
        row.wrapped_dek = kms.wrap("kek-2", dek, ctx)
        row.kek_id = "kek-2"
        db.save(row)
    kms.destroy("kek-1")
```

> [!check]- Answer & Why
>
> 1. **New instances cannot read old rows.** The reader picks the key from its own setting and ignores `row.kek_id`.
> 2. **Old instances cannot read new rows.** During the rolling deploy they still ask for `kek-1`.
> 3. **A concurrent edit can be destroyed.** The job reads a row, a user saves a new body under a new DEK, then `db.save` writes the job's stale copy over it, losing the edit. If the save writes only the key columns, it is worse: the *old* wrapped DEK lands beside the *new* body, which then cannot be opened.
> 4. **The job cannot restart.** After a crash, it tries `kek-1` on rows already wrapped under `kek-2` and raises.
> 5. **Destruction is unproven and permanent.** Rows written during the loop, and backups, may still need `kek-1`.
>
> The root error is assuming that code, settings, and stored data all change at one instant. They never do.

### Conceptual Why + Worked Example

#### Two operations that change different things

**KEK re-wrap** unwraps the DEK with the old KEK and wraps the *same* DEK with the new KEK. **DEK re-encryption** opens the data with the old DEK and seals it again under a *new* DEK.

| Stored item | KEK re-wrap | DEK re-encryption |
| --- | --- | --- |
| `kek_id` | Changes | Changes only if the active KEK also changed |
| `wrapped_dek` | Changes | Changes |
| DEK itself | **Same** | New |
| `nonce`, ciphertext, tag | **Same** | New |
| Work grows with | Number of records | Number of records and total data size |

Use this rule to choose:

| Trigger | Operation | Why |
| --- | --- | --- |
| KEK cryptoperiod ended, no exposure | Re-wrap | Only the outer lock is being retired |
| A plaintext DEK leaked | Re-encrypt | The leaked DEK must stop being the key to the live data |
| Old KEK exposed, and the attacker could have reached wrapped DEKs | Re-encrypt under a new KEK | Assume they may already hold the DEKs |
| Body algorithm, DEK length, or body context must change | Re-encrypt | These are properties of the ciphertext itself |

**Re-wrapping does nothing for a leaked DEK.** Suppose an attacker holds DEK `D` and later obtains the row. You re-wrapped `D` under a brand-new 256-bit KEK. The body is still sealed under `D`, so the attacker opens it without touching any KEK. A longer or newer KEK cannot help with a secret that sits below it.

#### The invariant that orders every step

**Every key ID and format version found in stored data must be readable by every code version that is running, or that you might roll back to.**

This forces a **read-old, write-new migration**:

1. Teach all readers to accept both old and new.
2. Only then make writers produce new.
3. Convert the stored old records.
4. Prove none remain.
5. Only then remove the old.

Reading ability *widens first* and *narrows last*.

```mermaid
flowchart TD
    S0["0. Create kek-2 and grant access"] --> S1["1. Deploy readers for kek-1 and kek-2"]
    S1 -->|"gate: all instances upgraded"| S2["2. Activate kek-2 and switch writers"]
    S2 -->|"gate: kek-1 made decrypt-only"| S3["3. Backfill old rows"]
    S3 -->|"gate: zero failures"| S4["4. Verify completion"]
    S4 -->|"gate: all evidence holds"| S5["5. Disable kek-1"]
    S5 -->|"gate: no backup needs it"| S6["Destroy kek-1"]
    S2 -. "rollback: writer setting to kek-1" .-> S1
    S3 -. "rollback: stop job, leave rows" .-> S2
    S5 -. "rollback: re-enable kek-1" .-> S4
```

#### Worked example: retiring `kek-1` at the end of its cryptoperiod

**Situation.** A `notes` table holds 2,000,000 rows with bodies averaging 50 KB. Each write uses a fresh DEK. Readers cache unwrapped DEKs for at most 5 minutes. No key is exposed.

**Decision.** Re-wrap. Re-encrypting would read about 100 GB and write about 100 GB. Re-wrapping changes only two small columns per row.

**Step 0: prepare.** Create `kek-2` in the *pre-active* state. Let readers unwrap with it and writers generate data keys with it once it is active.  
*Why:* a missing permission looks exactly like an unreadable row.

**Step 1: deploy readers that accept both.**

```python
ALLOWED_KEKS = {"kek-1", "kek-2"}

def context_for(row):
    # length-prefixed, and deliberately contains no key ID
    return encode(["notes", row.tenant_id, row.id, "body"])

def read_note(row):
    if row.env_ver != 1 or row.kek_id not in ALLOWED_KEKS:
        raise DecryptError("unsupported envelope")      # fail closed
    ctx = context_for(row)
    dek = kms.unwrap(row.kek_id, row.wrapped_dek, ctx)  # key named by the row
    return aead_open(dek, row.nonce, row.ct, aad=ctx)

def write_note(row, plaintext):
    kek_id = config.write_kek_id                        # still "kek-1"
    ctx = context_for(row)
    dek, wrapped = kms.generate_data_key(kek_id, ctx)
    nonce = random_bytes(12)
    ct = aead_seal(dek, nonce, plaintext, aad=ctx)
    saved = db.update_if_version(row.id, row.version, env_ver=1,
                                 kek_id=kek_id, wrapped_dek=wrapped,
                                 nonce=nonce, ct=ct)
    if not saved:
        raise ConflictError("row changed, reload and retry")
```

*Why:* the header chooses the key, and the allow-list limits what the header may choose. There is no "try each key until one works" fallback.

`update_if_version` is a **compare-and-swap**: it writes only if the row's `version` is still the value you read, and it increases `version` when it does.

**Gate:** every instance, worker, and scheduled job runs this code. It is now your **rollback floor**, the oldest version you may return to.

**Step 2: switch writers.** Make `kek-2` *active*. Have every instance unwrap a throwaway test value wrapped under it. Then set `config.write_kek_id = "kek-2"`.

*Why:* instances notice the new setting at different moments, which is harmless because all of them read both keys.

*Rollback:* set it back to `kek-1`. Rows already written under `kek-2` remain readable. Keep `kek-1` active during a trial period so this stays legal.

**Gate:** the trial period passes and logs show no new data keys under `kek-1`. Then move `kek-1` to *decrypt-only*, removing its wrap and generate permissions. From here you fix problems by moving forward.

**Step 3: backfill with KEK re-wrap.**

```python
def rewrap_one(row_id):
    row = db.read(row_id)
    if row.kek_id == "kek-2":
        return "done"                                   # safe to rerun
    if row.kek_id != "kek-1":
        raise RotationError("unexpected key ID")
    ctx = context_for(row)
    dek = kms.unwrap("kek-1", row.wrapped_dek, ctx)
    new_wrapped = kms.wrap("kek-2", dek, ctx)

    check = kms.unwrap("kek-2", new_wrapped, ctx)       # before committing
    if not constant_time_equal(check, dek):
        raise RotationError("re-wrap changed the DEK")

    ok = db.update_if_version(row.id, row.version,
                              kek_id="kek-2", wrapped_dek=new_wrapped)
    return "done" if ok else "retry"
```

*Why each part matters:*

- The body, nonce, and context are untouched. If the new wrapped key yields the same DEK, the row is exactly as readable as before.
- No new seal happens, so no nonce is used.
- `"retry"` means someone else changed the row. Read it again instead of overwriting it.
- Errors stay visible. Record the row ID and alert, and never overwrite a row that failed.

At 200 rows per second the job takes $2{,}000{,}000 / 200 = 10{,}000$ seconds, about 2 hours 47 minutes. Limit the rate so the job does not use up the KMS request quota that live traffic needs. Some KMSs can re-wrap internally, so the plaintext DEK never enters your process.

*Rollback:* stop the job. A mix of `kek-1` and `kek-2` rows is fully readable, so nothing needs undoing.

**Step 4: backfill verification.** "The script exited" is not proof. Collect all of this evidence:

| Claim | Evidence |
| --- | --- |
| No new old-key rows can appear | `kek-1` cannot wrap or generate, and in-progress writes have finished |
| No old-key rows remain | A full count of `kek_id = "kek-1"` returns 0 |
| No row was skipped | The failure list is empty |
| Rows really open | A read-only pass opens every row (sampling gives confidence, not proof) |
| No forgotten consumer exists | KMS audit log shows no `kek-1` unwraps after the job, for longer than the cache lifetime and the longest job cycle |
| Other copies are handled | Replicas, backups, queues, and exports are listed, each with a plan |

A quiet audit log alone proves little. A row nobody has read for a year generates no requests but still needs its key.

**Step 5: narrow.** First *disable* `kek-1`, a reversible KMS switch that makes requests on it fail. Watch for errors. Destroy it, and drop it from `ALLOWED_KEKS`, only after every backup that needs it has expired or been converted.

*Why:* disabling can be undone, but destruction cannot.

### Faded Example

A debug statement wrote plaintext DEKs to a log. You are given `leaked_wrapped`, a table from each affected row ID to the `wrapped_dek` that row had when its DEK was logged. The KEK was not exposed. Fill in blanks **A** to **G**.

> [!question] Complete the DEK re-encryption  
> **A.** What must you fix before starting the job?
>
> 
>
```python
def reencrypt_one(row_id):
    row = db.read(row_id)
    if row.wrapped_dek != leaked_wrapped[row_id]:
        return "already replaced"
    ctx = context_for(row)
    old_dek = kms.unwrap(row.kek_id, row.wrapped_dek, ctx)
    plaintext = ________                       # B
    kek_id = config.write_kek_id
    new_dek, new_wrapped = ________            # C
    new_nonce = ________                       # D
    new_ct = aead_seal(new_dek, new_nonce, plaintext, aad=ctx)
    ________                                   # E: check before commit
    ok = db.update_if_version(________)        # F
    return "done" if ok else "retry"
```
>
> **G.** Do readers need a new deploy first? What proves completion, and what does this job *not* protect?

> [!check]- Answer & Why  
> **A.** Remove the logging statement from every instance and restrict access to the log. Otherwise the new DEKs may leak too.
>
> **B.** `aead_open(old_dek, row.nonce, row.ct, aad=ctx)`. Opening verifies the tag first. If it fails, stop, because sealing unverified data again would give it a fresh, valid tag.
>
> **C.** `kms.generate_data_key(kek_id, ctx)`. A new DEK is the point of the operation.
>
> **D.** `random_bytes(12)`. Never carry the old nonce forward. It is harmless only by luck under a new key, and catastrophic if a bug leaves the old key in place while the plaintext differs.
>
> **E.** Unwrap `new_wrapped`, use the result to open `new_ct` with `new_nonce` and `ctx`, and require the output to equal `plaintext`. This tests the exact values you are about to store.
>
> **F.** `row.id, row.version, kek_id=kek_id, wrapped_dek=new_wrapped, nonce=new_nonce, ct=new_ct`. All fields change together or not at all.
>
> **G.** No reader deploy is needed if the format and KEK IDs are unchanged, because readers already take the DEK from each row. Completion means every affected row (unless deleted) has a different `wrapped_dek` from the logged one, opens correctly, and no failures remain. The job does **not** protect copies the attacker already has, or old ciphertext in backups. The leaked DEK still opens those.

### Boundary Conditions & Failure Modes

| Condition | What breaks | Response |
| --- | --- | --- |
| Body AAD includes `kek_id` or `wrapped_dek` | Re-wrap changes the AAD, so the old tag fails | Re-encrypt into a new format version that leaves them out |
| Writers cache data keys | Old-key or leaked-DEK rows keep appearing after the switch | Clear the caches or wait out their lifetime, then count |
| A backup is restored, or an "undo" copies an old envelope | Old key IDs return | Keep the old key until those sources are gone, and rerun the backfill |
| Storage cannot be rewritten | Backfill is impossible | Keep the old KEK decrypt-only for as long as the data must be readable |
| A row fails to open | Completion cannot be claimed | Keep the old key, investigate, and do not skip |
| Old key is actively being abused | A long overlap extends the exposure | Do not roll writes back to it, and consider pausing access even at the cost of downtime |

Two limits are easy to miss:

- **A successful re-wrap says nothing about body integrity.** It never opens the body, so a row tampered with earlier stays tampered. Only AEAD open detects that.
- **"Zero downtime" depends on overlap.** While both keys are accepted, the old key still has power. Rotation is not finished at the writer switch.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Audit and repair  
> A file service stores `env_ver=1, kek_id, wrapped_dek, nonce, ct`. The body AAD is a length-prefixed encoding of `(tenant_id, file_id, kek_id)`. Readers cache DEKs for 10 minutes. The KEK's cryptoperiod has ended, with no exposure.
>
> The team's plan: "Deploy new readers and writers together. Run a script that re-wraps every DEK and skips files that raise errors. Delete the old KEK when the script exits."
>
> Find the flaws and write a safe sequence with gates and rollback.

> [!check]- Answer & Why  
> **Flaws**
>
> - Re-wrap breaks every file it touches. Readers build the AAD from `kek_id`, which changes, while the old tag was computed with the old ID.
> - "Together" is impossible during a rolling deploy.
> - Skipping errors hides files that may still depend on the old key.
> - Script exit is not verification, and deletion is irreversible.
> - Nothing handles concurrent writes, backups, or rollback.
>
> **Safe sequence**
>
> 1. Create the new KEK and permissions.
> 2. Deploy readers that handle version 1 (old AAD) and version 2 (AAD without `kek_id`), choosing by the allow-listed `env_ver` and `kek_id`. Gate: all instances upgraded. This is the rollback floor.
> 3. Activate the new KEK and switch writers to version 2 under it. Rollback: return the writer setting to version 1 and the old KEK. After a trial period, make the old KEK decrypt-only.
> 4. **Re-encrypt** version 1 files: verify and open, use a fresh DEK and nonce, seal, check, then commit with a conditional write (compare-and-swap). Record failures. Rollback: stop the job.
> 5. Verify: zero version 1 or old-KEK files, zero failures, every file opens, audit log quiet for well over 10 minutes and the longest job cycle, and other copies accounted for.
> 6. Disable the old KEK, then destroy it once no backup needs it.
>
> **Why leaving `kek_id` out is safe:** a changed `kek_id` makes unwrapping fail, or is rejected by the allow-list. The context still binds both the body and the wrapped key to one tenant and file. Future KEK rotations can now be re-wraps.

> [!question] Transfer: rotating a shared HMAC key  
> A billing service sends messages over HTTPS to a shipping service. Each carries an HMAC tag. Failed deliveries wait in a queue for up to 24 hours with their **original** tags. Rotate the key with no rejected messages. How do you prove completion? What changes if the old key has leaked?

> [!check]- Answer & Why
>
> 1. Generate a new random key and give it to both services. Deploy the **receiver** first so it accepts old and new, selected by an allow-listed key ID, with constant-time tag comparison.
> 2. Switch the sender to the new key and key ID. Rollback: switch the sender back while the receiver still accepts both.
> 3. Wait more than 24 hours after the last old-key tag was created. Confirm that the queue holds none and that the receiver has seen none recently.
> 4. Remove the old key from the receiver, then destroy the copies.
>
> **Why:** the receiver is the reader and the sender is the writer. Queued messages are the "old rows", and they either drain or get tagged again.
>
> **If the old key leaked:** every moment the receiver accepts it, an attacker can create messages that pass. Switch the sender, remove old-key acceptance immediately, and have the sender re-tag its queued messages from its own trusted records. Some rejections may be unavoidable. HTTPS does not remove this problem: it protects the connection, while the HMAC is what shows the receiver that a holder of the shared key made the message.

### Retention Anchors

**Decision triggers**

- Retiring a healthy KEK → **re-wrap**.
- Leaked DEK, or a change to the body's cryptography or context → **re-encrypt**.
- Readers must recognize a new key ID or format → **deploy readers first**.

**Invariants**

- Whatever is stored must be readable by every running and rollback-eligible version.
- Readers widen first and narrow last.
- Ciphertext, nonce, wrapped DEK, and key ID stay consistent through atomic, conditional writes.
- Completion is demonstrated with evidence before anything irreversible.

**Error traps**

| Tempting thought | Correction |
| --- | --- |
| "We re-wrapped, so the leak is handled." | The DEK and ciphertext did not change. |
| "We'll switch everything at once." | Instances, settings, caches, and queues change at different times. |
| "No errors in the log, so we're done." | Unread data makes no noise. Count and open it. |
| "Roll back the code if anything fails." | Never roll back below the version that reads the new data. |
