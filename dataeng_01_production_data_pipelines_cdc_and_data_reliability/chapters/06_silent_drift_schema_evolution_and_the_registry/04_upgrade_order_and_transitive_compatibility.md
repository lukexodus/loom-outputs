## Upgrade Order and Transitive Compatibility

### Advance Organizer

**The incident.** An orders database feeds a pipeline. Changes are captured from the database and appended to a log, where two jobs read them: a revenue dashboard and a machine-learning feature job.

The record shape has changed twice. Each change passed a compatibility check against the version before it, and each deploy was quiet. Weeks later, a bug is found in the revenue job. The team fixes it and rewinds the job to the start of the log to recompute. The job crashes on an old record.

Nothing corrupted that record. It is exactly as it was written. The newest code cannot read it.

**Where this fits.** Two refreshers:

- **Classifying changes (ch06.it03):** adding, removing, renaming or retyping a field can each be safe for new readers, old readers, both or neither, depending on defaults, aliases and type promotion.
- **Durable partitioned log (ch04.it02):** records stay in the log after they are read, so a consumer can move its offset back and read them again.

This unit answers two operational questions:

1. **Which side gets the new code first?**
2. **Which old versions must the new shape be checked against?**

Three terms are used throughout:

- A **producer** is a program that writes records. A **consumer** is a program that reads them.
- To **deploy** is to install and start a new version of a program.
- A **rolling deploy** replaces running copies one at a time, so old and new code run side by side for a while.

> [!question] Entry Prediction  
> Version 3 of a record shape passes both the backward and forward checks against version 2. Version 2 passed against version 1.
>
> Can a consumer using version 3 safely replay the whole log, including version 1 records? Answer yes or no, and give one reason before reading on.

> [!check]- Answer & Why  
> **Not necessarily.** The checks compared neighbors: 2 with 1, and 3 with 2. Nobody compared 3 with 1. Version 2 can carry a "helper", such as a default value, that lets it read version 1. Version 3 can drop that helper and still get along with version 2.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: three versions of one order

The **writer schema** is the shape used to encode a record. The **reader schema** is the shape the consuming code expects. In Avro notation:

```json
// v1
{"type":"record","name":"Order","fields":[
  {"name":"order_id","type":"long"},
  {"name":"amount_cents","type":"long"}]}

// v2 adds this field
{"name":"currency","type":"string","default":"USD"}

// v3 keeps the field but removes the default
{"name":"currency","type":"string"}
```

The reason for v3 sounds sensible: "Every producer sets `currency` now, so stop allowing it to be left out."

#### Representational: who can read whom

Each cell asks whether this reader can decode a record from this writer.

| Record written with | v1 reader | v2 reader | v3 reader |
| --- | --- | --- | --- |
| **v1** | ✅ | ✅ fills `"USD"` | ❌ no value, no default |
| **v2** | ✅ ignores `currency` | ✅ | ✅ |
| **v3** | ✅ ignores `currency` | ✅ | ✅ |

There is one failing cell, and it is between two versions that are not neighbors.

This is what the replaying v3 consumer meets in one partition:

```mermaid
flowchart LR
    subgraph P["Partition 0, oldest to newest"]
        A["offsets 0 to 499<br/>written with v1"] --> B["offsets 500 to 899<br/>written with v2"] --> C["offsets 900 onward<br/>written with v3"]
    end
    R["Consumer with v3 reader"] -->|"live: reads new records, succeeds"| C
    R -->|"replay from offset 0: decode fails"| A
```

#### Abstract: the invariant

Call a writer version $w$ and a reader version $r$ a **meeting pair** if a reader using $r$ can ever receive a record written with $w$.

$$
\text{Safe} \iff \text{for every meeting pair } (w, r),\ r \text{ can decode } w
$$

Meeting pairs come from two sources:

| Source of pairs | When it happens | What controls it |
| --- | --- | --- |
| Old and new code running together | During a deploy or rollback | **Deploy order** |
| Old records still stored | Replay, backfill, a new consumer, a lagging consumer | **Checking depth** |

---

### First-Principles Mechanism & Misconceptions

#### Consumer-first versus producer-first rollout

The rule follows from one idea: **upgrade first the side that can cope with the other side still being old.**

| The new version is | What is guaranteed | Deploy first | Why |
| --- | --- | --- | --- |
| Backward compatible only | New readers read old data | **Consumers** | New consumers handle old records now and new records later |
| Forward compatible only | Old readers read new data | **Producers** | Old consumers handle the new records until they are upgraded |
| Both | Both | Either | No pairing of these two versions fails |
| Neither | Nothing | No safe order | Reordering the deploy cannot fix a pair that fails both ways |

"Consumers first" means **every** consumer that reads this data. One forgotten ML job is enough to break.

#### Worked example: ordering a removal

**Change:** the old shape has `note: string` with no default. The new shape removes `note`.

1. **Can a new reader read old data?** Yes. It ignores the extra `note`. *Reason: resolution matches fields by name and skips what the reader does not ask for.*
2. **Can an old reader read new data?** No. It expects `note`, finds none and has no default. *Reason: the reader cannot invent a value.*
3. **Classify:** backward only.
4. **Order:** deploy all consumers, confirm no old consumer copies remain, then deploy producers.
5. **Check rollback:** once new records exist, rolling a consumer back to the old code would make it fail on them. *Reason: rollback recreates the pair that step 2 rejected.*

#### The catch with producers-first

Suppose you add a required field with no default. This is forward compatible only, so producers go first. The new consumer still cannot read any old record.

Before upgrading a consumer, its committed offset must be past the last old record in every partition. No producer may still be writing the old shape. After the upgrade, that consumer cannot replay the old records.

> [!question] Predict  
> A teammate says: "Producers can always deploy first. They create the data, and consumers catch up." Apply this to the `note` removal. What happens?

> [!check]- Answer & Why  
> **Refute:** new producers write records without `note`. Old consumers require it, so decoding fails as soon as they reach the first new record.
>
> **Repair:** deploy order is decided by the direction of compatibility, not by which way the data flows. This change needs consumers first.

#### Full compatibility

Two versions are **fully compatible** when each can read the other's data: backward **and** forward. In Avro, adding or removing a field that has a default is the typical case.

Full compatibility lets you deploy either side first and roll either side back. It is a statement about **the versions that were compared**. By itself it says nothing about older ones.

#### Transitive compatibility

In everyday logic, a relation is *transitive* if "A to B" and "B to C" guarantee "A to C". **Compatibility does not guarantee this.** A transitive check therefore tests the new version directly against **every earlier version**, not only the latest.

| Mode | New version must satisfy | Compared with |
| --- | --- | --- |
| `BACKWARD` | New reads old | Latest only |
| `BACKWARD_TRANSITIVE` | New reads old | All earlier |
| `FORWARD` | Old reads new | Latest only |
| `FORWARD_TRANSITIVE` | Old reads new | All earlier |
| `FULL` | Both | Latest only |
| `FULL_TRANSITIVE` | Both | All earlier |

These are the setting names used by Confluent Schema Registry, a common tool for enforcing such checks. Its default is `BACKWARD`, which is **not** transitive.

#### Worked example: finding the unprotected record

**Proposal:** v3 removes the default from `currency`.

1. **List the versions that still have stored records.** v1 and v2. *Reason: only data that can still be read can break a reader. Look in the log, the raw change table and any archive you might replay.*
2. **Compare v3 with v2.** Both directions pass. *A `FULL` check stops here and accepts.*
3. **Compare the v3 reader with v1 data.** v1 has no `currency`, and v3 has no default. Fail.
4. **Name the breaking record.** Any v1 order, such as `{order_id: 17, amount_cents: 2500}`.
5. **Choose the repair.** Stored v1 records are not rewritten, so the reader must cope: keep the default. If v3 has already shipped, publish v4 with the default restored and move the consumers to it before replaying.

Changing the mode to transitive later does not repair a bad version that was already accepted.

> [!question] Predict  
> "The new version passed against the previous one, and that one passed against the one before. So a full replay is protected." Which cell of the 3 × 3 table disproves this?

> [!check]- Answer & Why  
> **Refute:** the v1 record read by a v3 reader. Both neighbor checks passed, and this pair still fails. v2's default bridged the gap, and v3 removed the bridge.
>
> **Repair:** to replay with new code, the new reader must be checked against every stored writer version. That requires `BACKWARD_TRANSITIVE` or `FULL_TRANSITIVE`.

#### Boundary conditions

- **Versions interleave.** During a rolling producer deploy, old and new copies write at the same time. There may be no single offset where one version ends and the next begins.
- **Retention changes what exists, not what a tool compares.** If every v1 record is gone from every store, v1 can no longer break a replay. A transitive check may still compare against it, which is stricter than necessary.
- **Decoding is not meaning.** A default of `"USD"` decodes every v1 order. It is *correct* only if those orders really were in US dollars.
- **Library support matters.** Renames that depend on aliases work only if the consumer's decoding library applies aliases. Test with the library you run.

---

### Contrasting Cases

| Change from the previous version | New reads old | Old reads new | Rollout | Watch for |
| --- | --- | --- | --- | --- |
| Add `coupon` with default `""` (name never used before) | ✅ | ✅ | Either | Still run the transitive check |
| Remove `note`, which had no default | ✅ | ❌ | Consumers first | Consumer rollback after new data exists |
| Add required `channel`, no default | ❌ | ✅ | Producers first | New readers cannot replay old data |
| Rename `total` to `amount_cents`, with alias `total` | ✅ | ❌ | Consumers first | Dropping the alias later |
| **Non-example:** retype `amount_cents` from `long` to `string` | ❌ | ❌ | No order works | Do not ship it as an in-place change |

Compare the first and third rows. Both "add a field", yet they differ completely. **The default decides**, not the word "add".

> [!question] Faded example  
> v1 has `{sku: string}`. v2 adds `region: string` with default `"GLOBAL"`. v3 removes that default. Records from all three versions are stored.
>
> 1. v3 compared with v2 is compatible in direction(s): ____
> 2. The old record that a v3 reader cannot decode is from version: ____
> 3. The reason is: ____
> 4. The least strict mode from the table that rejects v3 is: ____

> [!check]- Answer & Why
>
> 1. **Both.** v2 always writes `region`, so v3 never needs a default for it, and v2 can read v3.
> 2. **v1.**
> 3. v1 wrote no `region`, and the v3 reader has no default.
> 4. **`BACKWARD_TRANSITIVE`.** The failure is "new reads old", against a non-neighbor. `FULL_TRANSITIVE` also rejects it but demands more. `FORWARD_TRANSITIVE` would accept v3.

---

### Exit Check (Unassisted Production)

Write your answers before opening any of them.

> [!question] 1. Mechanism recall  
> Explain why a backward-only change requires consumers to deploy first, and a forward-only change requires producers to deploy first.

> [!check]- Answer & Why  
> **Backward only:** new readers understand old and new shapes, while old readers may fail on new data. So make the readers new before any new data appears.
>
> **Forward only:** old readers understand new data, while new readers may fail on old data. So writers can change while readers stay old. Readers upgrade only after they have passed all old data and will not need to replay it.

> [!question] 2. Discrimination  
> A version was accepted under `FORWARD_TRANSITIVE`. A teammate concludes that the new consumer can replay all history. Is that justified?

> [!check]- Answer & Why  
> **No.** That mode proves that every **old reader** can read **new data**. Replay needs the opposite: the **new reader** reading **old data**. "Transitive" sets how far back the check goes. It does not change its direction.

> [!question] 3. Novel transfer  
> An inventory stream has these versions:
>
> - v1: `qty: int`
> - v2: `quantity: long`, alias `qty`
> - v3: `quantity: long`, alias removed
>
> Records from all three are retained. v3 passed a `FULL` check.
>
> (a) In what order should v1 to v2 have been deployed?  
> (b) Which record breaks a v3 reader, and why?  
> (c) Would your answer to (b) change if every v1 record had expired from every store and no v1 producer remained?

> [!check]- Answer & Why  
> **(a) Consumers first.** A v2 reader finds `qty` through the alias and promotes `int` to `long`, so it reads v1. A v1 reader expects `qty`, which v2 data does not provide, and it has no default. The change is backward only.
>
> **(b) Any v1 record.** The v3 reader looks for `quantity`. The record has `qty`, and nothing connects the two names. v3 and v2 use the same field name, so their `FULL` check passed.
>
> **(c) Yes.** No record would remain that triggers the failure, so a replay would decode. This depends on that fact staying true, including no restore from an old archive.

> [!question] 4. Spiral link  
> Every consumer's committed offset is past the last v1 record. A teammate says, "v1 is finished. Stop supporting it." Using what you know about the durable log, what should you check first?

> [!check]- Answer & Why  
> Check whether v1 records **still exist and could be read again**. A committed offset records progress; it does not delete anything. An offset reset, a backfill or a new consumer starting from the beginning would meet v1. Check every partition's retention, plus stored copies such as raw change tables and archives. Also confirm that no old producer can still write v1.

---

### Retention Anchors

**Primitives**

- **Consumers first:** the change is backward compatible.
- **Producers first:** the change is forward compatible, and old data must be drained before consumers upgrade.
- **Full:** both directions, for the versions compared.
- **Transitive:** compare with all earlier versions, in the chosen direction.

**Causal edges**

- Deploy order → which old and new programs can meet.
- Retained records → which old writer versions a reader can still meet.
- Removing a default or alias → can cut the path to a non-neighbor version.
- Replay with new code → needs the new reader to decode every stored version.

**Refuted**

- ~~"Checking the previous version protects a full replay."~~ A v3 reader can accept v2 and fail on v1.
- ~~"Producers can always deploy first."~~ A backward-only change breaks old consumers that way.

**One-line test:** *Who can meet whom, and can that reader decode that writer?*
