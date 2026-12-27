## Anchors and Independent Verification

### Advance Organizer

You have built two defences for the ledger's history:

- **Make the Database Refuse Bad History (ch02.it08):** constraints and append-only privileges stop ordinary application code from posting unbalanced entries or editing old ones.
- **Hash Chains That Expose Edits (ch08.it02):** each entry stores a hash computed from the previous entry's hash plus its own content in canonical form, so editing one entry breaks the links from that point on.

Both live inside the ledger database. This unit asks what happens when the person attacking the history **controls that database**.

We call this person an **insider**: someone who already has legitimate access. Our insider, Mallory, is a database administrator who owns the tables. She can switch off privileges and checks, edit any row and run any code against it. Her sign-in (OAuth, OIDC or anything else) works correctly, because she really is who she says she is.

| Stage | Question it answers |
| --- | --- |
| Database rules | Can the application damage history? |
| Hash chain | Was one entry edited carelessly? |
| **Anchor and verifier (this unit)** | **Was the whole history rewritten carefully?** |
| Next unit | How do many requests append to one chain safely? |

---

> [!question] Entry Prediction  
> Mallory edits journal entry 2 of 5. She then recomputes the stored hashes of entries 2, 3, 4 and 5 using the same hash recipe as the application. Your `verify_chain()` function walks the whole table, checking every link.
>
> What does it report? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **It reports that everything is fine.** The function checks that each stored hash agrees with the content and the previous hash. Mallory made them all agree again. The recipe contains no secret, so anyone who can write the rows can redo it.
>
> A hash chain checked by itself proves only that the history is **consistent with itself**. It cannot prove that this is the **same history as yesterday's**.

---

### Intuition to Formalism

#### Concrete: a marketplace ledger

A marketplace collects money through a payment provider, owes most of it to sellers and keeps a fee. Amounts are integer cents. Debits are positive and credits are negative.

| Entry | Order | Provider receivable | Seller payable | Fee revenue |
| --- | --- | --- | --- | --- |
| 1 | A, Rosa's shop | +10000 | −9000 | −1000 |
| 2 | B, Mallory's side shop | +20000 | −18000 | −2000 |
| 3 | C, Ben's shop | +5000 | −4500 | −500 |
| 4 | D, Rosa's shop | +8000 | −7200 | −800 |
| 5 | E, Mallory's side shop | +30000 | −27000 | −3000 |

At **10:00**, after entry 3 and before entry 4, a small job copies two facts to a store that Mallory cannot change: the entry number `3` and its hash `h3`.

That copy is an **external anchor**: a record of the latest hash at some moment, kept outside the reach of whoever can rewrite the ledger.

At **10:30**, before the sellers are paid, Mallory rewrites entry 2 so that her shop is owed 19500 and the fee is only 500. She gains 1500 cents ($15.00).

#### Worked example: why she is caught

**Step 1. She edits the content of entry 2.** The new lines are `+20000, −19500, −500`. They still sum to zero, so a balance check has nothing to object to.

**Step 2. She recomputes every later hash.** Entry 2's new hash `h2′` feeds into entry 3, giving `h3′`, which feeds into entry 4, and so on. If she skips one, a link breaks.

**Step 3. The database checks itself.** All stored hashes agree with all contents, so the self-check passes.

**Step 4. Reconciliation runs.** The provider still reports 20000 collected, so the money coming in matches. Mallory changed only how that money is **split** inside your books, which the provider's report does not know about.

**Step 5. An outside program recomputes the chain and looks at the anchor.**

| Position | Originally | After the rewrite | External anchor |
| --- | --- | --- | --- |
| 1 | h1 | h1 |  |
| 2 | h2 | **h2′** |  |
| 3 | h3 | **h3′** | **h3** ← mismatch |
| 4 | h4 | **h4′** |  |
| 5 | h5 | **h5′** |  |

**Why she cannot avoid the mismatch:** she needs either different content that still produces `h3`, which a cryptographic hash makes computationally infeasible, or a changed anchor, which she has no access to.

The program doing Step 5 is an **independent verifier**: a check that the insider cannot control, which recomputes hashes from the raw entry contents and compares them with anchors it reads directly from the external store.

#### Representational: who can reach what

```mermaid
flowchart LR
    subgraph reach["Mallory can change this"]
        L[("Ledger: entries and stored hashes")]
        S["App's own self-check"]
    end
    subgraph outside["Mallory cannot change this"]
        A[("Anchor store: entry number, hash, time")]
        V["Independent verifier"]
        X["Alarm to someone independent"]
    end
    L -->|"copy of latest hash"| A
    L -->|"raw entry contents, read only"| V
    A -->|"anchors"| V
    V -->|"mismatch"| X
    L --> S
```

#### Worked example, part 2: the change that slips through

Suppose Mallory instead rewrites **entry 5**, written after the 10:00 anchor, so her shop is owed 29500.

1. She changes entry 5 and recomputes only `h5`.
2. The self-check passes.
3. The verifier recomputes entries 1 to 3, gets `h3`, and the anchor matches.
4. Nothing is reported. If the next anchor is taken at 11:00, it records `h5′` and **preserves the forged version as if it were the original**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 230" role="img" aria-label="Timeline of eight entries with anchors at entry 3 and entry 6 (svg_diagram)">  
<title>Covered and exposed entries (svg_diagram)</title>  
<rect x="0" y="0" width="720" height="230" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="14" text-anchor="middle" fill="`#1f2933`">  
<rect x="173" y="20" width="120" height="30" rx="4" fill="`#e6ecfa`" stroke="`#35539c`" />  
<text x="233" y="40">anchor (3, h3)</text>  
<line x1="233" y1="50" x2="233" y2="88" stroke="`#35539c`" stroke-width="2" />  
<rect x="425" y="20" width="120" height="30" rx="4" fill="`#e6ecfa`" stroke="`#35539c`" />  
<text x="485" y="40">anchor (6, h6)</text>  
<line x1="485" y1="50" x2="485" y2="88" stroke="`#35539c`" stroke-width="2" />  
<g fill="`#d8f0dd`" stroke="`#2e7d46`">  
<rect x="30" y="90" width="70" height="46" />  
<rect x="114" y="90" width="70" height="46" />  
<rect x="198" y="90" width="70" height="46" />  
<rect x="282" y="90" width="70" height="46" />  
<rect x="366" y="90" width="70" height="46" />  
<rect x="450" y="90" width="70" height="46" />  
</g>  
<g fill="`#fde3c8`" stroke="`#b8620b`">  
<rect x="534" y="90" width="70" height="46" />  
<rect x="618" y="90" width="70" height="46" />  
</g>  
<text x="65" y="118">1</text><text x="149" y="118">2</text><text x="233" y="118">3</text><text x="317" y="118">4</text><text x="401" y="118">5</text><text x="485" y="118">6</text><text x="569" y="118">7</text><text x="653" y="118">8</text>  
<path d="M30 152 v10 h490 v-10" fill="none" stroke="`#2e7d46`" stroke-width="2" />  
<text x="275" y="185">Covered: a later change causes a mismatch</text>  
<path d="M534 152 v10 h154 v-10" fill="none" stroke="`#b8620b`" stroke-width="2" />  
<text x="611" y="185">Exposed: no trace yet</text>  
<text x="360" y="215" font-size="13">Each anchor vouches for every entry up to its number, as they were when it was taken.</text>  
</g>  
</svg>

#### Abstract: the rule

Let $e_i$ be entry $i$, $c(e_i)$ its canonical bytes, $H$ the hash function and $\|$ "joined end to end". With a fixed starting value $h_0$:

$$
h_i = H\big(h_{i-1} \,\|\, c(e_i)\big)
$$

Each external anchor $(n, a_n)$ demands that recomputing entries $1$ to $n$ **today** still gives $h_n = a_n$.

A change to entry $k$ is caught by anchoring only when all four hold:

1. **Covered:** some anchor has $n \ge k$.
2. **Earlier:** that anchor was stored before the change.
3. **Out of reach:** the person making the change cannot alter or remove it.
4. **Checked:** a verifier that person cannot control actually compares it.

---

### First-Principles Mechanism & Misconceptions

#### Why one small hash protects a long history

`h3` depends on `h2`, which depends on `h1`. So one short value commits you to the exact content and order of every entry before it. You can give it to outsiders without sending them the ledger.

This also catches **cutting off the end**. A chain with its last entries deleted is still perfectly consistent. An anchor that names a now-missing entry exposes the deletion.

#### A verifier in code

```python
import hashlib, json

START = "0" * 64   # fixed value standing in before entry 1

def link(prev_hash, content):
    body = json.dumps(content, sort_keys=True, separators=(",", ":"))
    return hashlib.sha256((prev_hash + body).encode()).hexdigest()

def verify(rows, anchor_records):
    """rows: [(content, stored_hash)] in chain order, from the ledger.
    anchor_records: [(entry_no, hash)], read from the external store."""
    anchors, problems = {}, []
    for no, h in anchor_records:
        if anchors.setdefault(no, h) != h:
            problems.append(f"conflicting anchors for entry {no}")

    prev, matched, present = START, set(), set()
    for content, stored in rows:
        no = content["no"]              # the number is part of the hashed content
        present.add(no)
        prev = link(prev, content)      # recompute; never build on `stored`
        if prev != stored:
            problems.append(f"stored hash disagrees at entry {no}")
        if no in anchors:
            if prev == anchors[no]:
                matched.add(no)
            else:
                problems.append(f"anchor mismatch at entry {no}")

    for no in sorted(set(anchors) - present):
        problems.append(f"anchored entry {no} is missing")

    return problems, max(matched, default=0)   # second value: covered up to here
```

Posting lines inside `content` must be listed in a fixed order, because `sort_keys` sorts field names, not list items.

With no anchors at all, the result is `([], 0)`. Read that as "no problems found, and **nothing** vouched for", not as a pass.

#### What "independent" requires

Independence is about **who can change something**, not which machine it sits on. The verifier must not borrow these from the people it is checking:

| It needs its own | Otherwise |
| --- | --- |
| Anchors, read directly from the external store | The insider hands it matching fakes |
| Computation, in code they cannot redeploy | The check is edited to always pass |
| Alarm route | The warning is deleted before anyone sees it |

It should also read the same tables that payouts are calculated from, not a convenient copy.

#### Tamper-evident versus tamper-proof

- **Tamper-proof** means the change cannot be made.
- **Tamper-evident** means the change can be made, but it leaves a detectable sign.

A chain with anchors is **tamper-evident**, and only under the four conditions above. Mallory's edit succeeded: the database now holds false data. The anchor tells you so but cannot restore the original, because it holds only a hash. Recovery needs a trusted backup or other records, followed by investigation and correction.

---

#### Misconception 1: "A hash chain makes tampering impossible"

> [!question] Predict  
> Someone says: "Our ledger is a hash chain, so nobody can tamper with it." Mallory deletes the last two entries and touches nothing else. Does the chain's self-check fail?

> [!check]- Answer & Why  
> **No.** Entries 1 to 3 still link correctly. Nothing inside a shortened chain says it used to be longer.
>
> **Refute:** she has now tampered in two ways the chain alone accepts, a full recompute and a cut-off end.
>
> **Repair:** say "a change to anchored history is **detectable** by an independent verifier."

#### Misconception 2: "An anchor stored beside the chain is enough"

> [!question] Predict  
> Anchors go into an `anchor` table in the ledger database, with `UPDATE` and `DELETE` revoked from the application. What does Mallory do?

> [!check]- Answer & Why  
> **She updates the anchor too.** She owns the tables, so she can restore her own permissions, or bypass them, and rewrite entries and anchors together.
>
> **Refute:** a revoked privilege restricts the application, not the administrator. A second schema, a file on the same server or another database with the same administrator has the same flaw.
>
> **Repair:** put anchors where the people who can rewrite the ledger **can add but cannot change or remove**, or cannot write at all.

---

#### What remains exposed

| Exposure | Why anchoring misses it | What helps |
| --- | --- | --- |
| Entries newer than the last stored anchor | Nothing outside refers to them yet | Anchor more often |
| An entry that was false when first written | The anchor faithfully preserves the lie | Reconciliation, approvals |
| A verifier that never runs | No comparison happens | Schedule it, alert if it stops |
| A publisher that silently stops | The exposed stretch keeps growing | Alert on the age of the newest anchor |
| One person controlling ledger, anchors and verifier | No independence | Separate the control |

A shorter anchoring interval **shrinks** the exposed stretch but does not remove it. An insider who controls the publishing job can also stop it or send false values from then on. They still cannot alter anchors already stored.

A mismatch is an alarm, not a verdict. A software change that alters the canonical form (say, writing `500` as `500.0`) also causes one. Record which serialization version each entry used.

---

### Contrasting Cases

| Setup | Can the DBA change the anchor? | Who checks? | Catches a full rewrite of covered entries? |
| --- | --- | --- | --- |
| ✅ Anchors go to **write-once storage** (it refuses overwrite and delete for a set period) in an account run by the audit team | No | Audit team's verifier | Yes |
| ✅ A **timestamping service** (an outside party that vouches it saw a hash at a given time), with its receipts kept by the auditor | No | Auditor's verifier | Yes |
| ✅ Each seller's monthly statement prints the latest entry number and hash | Not the copies sellers have saved | Someone who collects a saved copy and verifies | Yes, but only when someone does |
| ❌ Anchor table in the ledger database | Yes | Anyone | No |
| ❌ Anchors in separate storage where the DBA is also the administrator with delete rights | Yes | Audit team | No |
| ❌ Safe anchor store, but the "check" is an app endpoint the DBA can redeploy | No | Effectively the DBA | Not reliably |

The first three differ in technology but share one property: **the person who can change the records cannot also change the evidence**.

#### Faded example

> [!question] Locate the change  
> The auditor holds anchors for entries 100, 200 and 300. The ledger now ends at entry 340. The verifier matches at 100 but mismatches at 200 and 300.
>
> 1. Which range definitely contains a change?
> 2. Why does 300 mismatch too?
> 3. What can you say about entries 301 to 340?

> [!check]- Answer & Why
>
> 1. **Entries 101 to 200.** The match at 100 shows that entries 1 to 100 are as anchored. The first mismatch is at 200.
> 2. Each hash feeds the next, so one change before 200 alters every later recomputed hash. There **may or may not** be further changes in 201 to 300; these mismatches alone cannot tell you.
> 3. **No anchor covers them.** Even if their links agree with one another, that does not show they are original.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why recomputing all later hashes defeats a self-check but not an anchor check.

> [!check]- Answer & Why  
> A self-check compares the database **with itself**, and the insider can rewrite both sides. An anchor check compares the recomputed history with a value stored **earlier and out of reach**. Rewritten content produces a different hash at the anchored position, and the insider cannot change the stored value to match.

> [!question] 2. Discrimination  
> Which setup detects a careful rewrite of covered entries?
>
> A. Anchors in a protected table in the ledger database.  
> B. Anchors in storage where the ledger team can only add; the auditor's script recomputes from raw entries.  
> C. Same storage as B, but the DBA maintains the checking script.  
> D. Same storage as B, but nothing ever reads it.

> [!check]- Answer & Why  
> **B.** A fails "out of reach". C fails independence, because the insider can change the check. D fails "checked": the evidence exists but nobody is alerted.

> [!question] 3. Novel transfer  
> A rental platform collects rent through a provider and owes it to landlords. It takes an anchor every 6 hours, and storing it can take up to 10 minutes. An independent verifier runs daily at 02:00. Payouts run on Fridays.
>
> a. About how long can a new entry be altered without the anchors ever showing it?  
> b. About how long can a rewrite of a covered entry go unnoticed?  
> c. What should the payout job require?  
> d. Name one fraud that these anchors will not expose.

> [!check]- Answer & Why  
> **a. Up to about 6 hours 10 minutes.** An entry written just after one anchor is taken waits 6 hours for the next, plus up to 10 minutes for it to be stored.
>
> **b. Up to about 24 hours.** A rewrite made just after one verifier run waits for the next. How long an entry is *exposed* depends on anchoring frequency. How long detection *takes* depends on verification frequency.
>
> **c.** Verify immediately before paying, stop on any problem, and pay only from entries covered by a matching anchor. Calculate payouts from the same rows that were verified (for example, one transaction snapshot), or you reopen a check-then-act gap. Newer entries wait for the next run.
>
> **d.** A wrong landlord or fee split entered at the moment of posting, or altered before the first anchor covering it. The anchor preserves it as written. You need checks against something else, such as the rental agreement or an approval record.

> [!question] 4. Spiral link to ch02.it08  
> Why did the database's refusal rules not stop Mallory, and why keep them anyway?

> [!check]- Answer & Why  
> The rules are enforced by the database, and Mallory controls the database, so she can switch off what restricts her. Her rewritten entry also still summed to zero.
>
> Keep them because they **prevent** bugs and ordinary application accounts from damaging history. Anchors only **detect** changes afterwards. Prevention handles the common mistakes; detection covers someone who can get around prevention.

---

### Retention Anchors

**Primitives**

- **External anchor:** an entry number and its hash, stored where the ledger's writers cannot change it.
- **Independent verifier:** recomputes from raw contents and compares with anchors, outside the insider's control.
- **Tamper-evident:** change is possible but detectable. **Tamper-proof:** change is impossible.

**Causal edges**

- Chain only → full rewrite or cut-off end passes the self-check.
- Earlier external anchor + independent check → rewrite of covered history is detected.
- Longer anchor interval → more entries exposed.
- Less frequent verification → slower detection.
- False at entry time → anchored as false → needs a check against another source.

**Refuted**

- ✗ "A hash chain makes tampering impossible."
- ✗ "An anchor beside the chain is enough."

**One sentence to keep:** *Covered, earlier, out of reach, and checked.*
