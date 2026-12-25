## Designing a Key Hierarchy

### Advance Organizer

**Where you are:** Chapter 4 (Key Strength, Derivation, and Hierarchies), Unit 39 of 72.

**What you bring:**

- **Random nonces and the birthday budget (ch03.it05):** random nonces can collide, so each key may only be used for a limited number of messages.
- **Domain separation (ch04.it05):** giving HKDF different `info` labels produces independent-looking keys from one secret.

**The problem.** In ch04.it03 you saw one key doing every job. Here is that mistake in a service that otherwise looks careful. A **tenant** is one customer organisation sharing your service.

```python
# BROKEN: one key for every tenant and every job
MASTER = load_master_key()                  # 32 secure random bytes

def save_note(tenant_id, note_id, text):
    nonce = random_bytes(12)
    aad = encode_fields(tenant_id, note_id, "body")
    box = aes_gcm_seal(MASTER, nonce, text, aad)
    db.put(tenant_id, note_id, nonce, box)

def session_tag(session_bytes):
    return hmac_sha256(MASTER, session_bytes)
```

It uses authenticated encryption, fresh nonces, and context binding. It still has two structural faults:

1. **Total blast radius.** If `MASTER` leaks, every tenant's notes and every session tag fall together.
2. **One shared nonce budget.** Every save by every tenant counts against the same key.

The 256-bit length of `MASTER` fixes neither. Key length makes guessing hard, but it does nothing once the key has been copied.

**Words used in this unit:**

| Word | Meaning |
| --- | --- |
| Root | The one starting secret |
| Parent, child | A child key is computed from its parent key |
| Sibling | Another child of the same parent |
| Leaf | A key with no children; it actually seals or tags data |
| Subtree | A key plus everything computed below it |
| Compromised | An attacker has a copy of the key's bytes |

> [!question] Entry Prediction  
> A redesign computes keys in this order: root → tenant key → notes key → one key per note. All steps use HKDF.
>
> 1. An attacker steals tenant A's **notes key**. Which of these fall: A's notes, A's session tags, B's notes, the root?
> 2. Later the **root** leaks. A developer changes the label `"notes"` to `"notes-new"` and redeploys. Are notes saved from now on safe?
>
> Commit to both answers before opening.

> [!check]- Answer & Why
>
> 1. **Only A's notes.** The per-note keys are computed *from* A's notes key, so the attacker can recompute them. A's session key is a sibling, B's keys sit in another branch, and the root is above. Reaching any of those would require running HKDF backwards.
> 2. **No.** The attacker holds the root and can run the same HKDF steps with any label. Labels keep keys *different*; they do not keep keys *secret*.

### Concrete-to-Abstract Model

#### Concrete: three lines of derivation

The root here is already 32 secure random bytes, so HKDF's expand step alone is enough to make children from it.

```python
def child(parent, *fields):
    return hkdf_expand(parent, info=encode_fields(*fields), length=32)

tenant_a = child(root,     "tenant", "A")
a_notes  = child(tenant_a, "notes")
a_note_7 = child(a_notes,  "note", "7")
```

Each output becomes the parent for the next step. `encode_fields` length-prefixes each field, so two different field lists can never produce the same bytes. No child needs to be stored: the same parent and fields always give the same key.

#### Representational: the derivation tree

This structure is a **derivation tree from a root**.

```mermaid
flowchart TD
    R["Root: only derives"] -->|HKDF-Expand| A["Tenant A key"]
    R --> B["Tenant B key"]
    A --> AN["A notes key"]
    A --> AS["A session MAC key (leaf)"]
    AN --> A1["A note 1 key (leaf)"]
    AN --> A2["A note 2 key (leaf)"]
    B --> BN["B notes key"]
    B --> BS["B session MAC key (leaf)"]
    BN --> B1["B note 1 key (leaf)"]
```

Keys with children only **derive**. Leaf keys only **seal or tag**. This is key separation applied at every level.

#### Why compromise travels only downward

This is **downward-only spread of compromise**:

- **Down is easy.** A child is computed from the parent plus `info`. Assume the attacker knows `info`, because it sits in your code. With the parent, they have everything needed.
- **Up is infeasible.** HKDF is built from HMAC. Seeing an HMAC output does not let anyone recover a random 32-byte HMAC key.
- **Sideways is infeasible.** A sibling is computed from the parent, which the attacker cannot recover.

| Compromised node | Exposed | Still protected |
| --- | --- | --- |
| A note 1 key | Note 1 of A | Everything else |
| A notes key | All of A's notes | A's sessions, all of B |
| Tenant A key | All of A | All of B |
| Root | Everything | Nothing under this root |

"Exposed" means the attacker can **read** any ciphertext they obtain and **forge** data that passes verification. It covers future objects too, since the attacker can derive keys for IDs that do not exist yet. Associated data does not stop this, because a key holder can supply the correct AAD.

> **Invariant:** a compromised node exposes what its subtree protects, and nothing outside it.

This holds only if (a) each step is one-way, (b) the root is high-entropy, (c) sibling `info` values are distinct and unambiguous, and (d) whoever leaked the node did not also hold an ancestor.

#### Smaller leaves reset the nonce count

A nonce collision matters only when both messages use the **same key**. So **per-object subkeys reset nonce budgets**: each new object key starts its own count at zero.

For $q$ random 96-bit nonces under one key, there are about $q^2/2$ pairs among $2^{96}$ possible values:

$$
P(\text{collision}) \approx \frac{q^2}{2^{97}}
$$

For AES-GCM with random nonces, NIST's limit is $2^{32}$ encryptions per key.

The reset has a boundary. The count belongs to the **key**, so every edit and re-save of one object adds to it. An object ID that gets reused produces the same key again, and the old count continues.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a document service

**Requirement:** 1,024 tenants. Documents are saved $2^{36}$ times a year in total. Each tenant also receives webhook callbacks that it must be able to authenticate. One tenant's leaked key must not affect another.

**Step 1: split by tenant first.**  
*Why:* the stated damage limit is per tenant, so each tenant needs its own subtree.

**Step 2: split by job under each tenant.**  
*Why:* sealing documents and tagging webhooks are different jobs. The webhook key will be shared with the customer, who must get nothing else.

**Step 3: give each document a leaf key.**  
*Why:* this shrinks both the blast radius and the nonce count per key.

```python
tenant_key = child(root,       "tenant", tenant_id)
docs_key   = child(tenant_key, "document-seal")
hook_key   = child(tenant_key, "webhook-mac")         # leaf
doc_key    = child(docs_key,   "document", doc_id)    # leaf

nonce = random_bytes(12)                              # fresh on EVERY save
aad   = encode_fields(tenant_id, doc_id, "body")
box   = aes_gcm_seal(doc_key, nonce, body, aad)
```

The customer verifies webhooks with `hook_key` using a constant-time comparison.

**Step 4: check the nonce budget.**  
Under a single key, $q = 2^{36}$ gives $2^{72}/2^{97} = 2^{-25}$, and $q$ is 16 times over the limit.

Now cap each document at $2^{20}$ saves and reject further saves. One document key then has risk at most $2^{40}/2^{97} = 2^{-57}$. The worst case is $2^{16}$ documents all at the cap, for a total of about $2^{-41}$.  
*Why:* many small counts produce far fewer same-key pairs than one huge count.

**Step 5: hand each component the lowest node that covers its job.**  
The customer gets `hook_key` only. An indexing worker for one tenant gets that tenant's `docs_key`.  
*Why:* a component can leak only what it holds.

Be honest about the limit: a web server that holds `root` to serve every tenant exposes **every tenant** if its memory is copied. The tree on paper does not shrink that.

> [!question] Faded step 1: complete a chat service  
> Each room gets its own key, and messages can be edited.
>
> 
>
```python
team_key = child(root,     "team", team_id)
chat_key = child(team_key, "chat-seal")
files    = child(team_key, "file-seal")
room_key = child(chat_key, ______, ______)
nonce    = ______
```
>
> Fill the blanks. Then state what a leaked `chat_key` for team 7 exposes.

> [!check]- Answer & Why  
> `room_key = child(chat_key, "room", room_id)` and `nonce = random_bytes(12)`, generated for every send and every edit.
>
> The label says what kind of object this is, and the ID makes each sibling distinct. A fresh nonce is still required because one room key seals many messages.
>
> A leaked `chat_key` for team 7 exposes **all chat rooms of team 7**, existing and future. Team 7's files are in a sibling branch, and other teams are under other team keys, so both stay protected.

> [!question] Faded step 2: audit this derivation
>
> 
>
```python
tenant_key = xor_bytes(root, sha256(tenant_id))
```
>
> Every tenant gets a different 32-byte key. Tenant A's key leaks. What is exposed?

> [!check]- Answer & Why  
> **Everything.** `tenant_id` is not secret, so the attacker computes `sha256("A")` and then:
>
> `tenant_key XOR sha256("A") = root`
>
> XOR cancels itself, so this step is reversible and compromise travels **upward**. From the root the attacker computes every tenant's key. Different outputs are not enough; the step must be one-way. Use `child(root, "tenant", tenant_id)`.

#### Misconception repair

**"The root leaked, so we will change the child labels."**  
This fails for data old and new. Old ciphertexts were sealed under old keys, which the attacker can derive. New keys come from the same leaked root and a label the attacker may learn or guess. You need a **new, independently generated random root**. Computing `child(old_root, "new-root")` is not independent. A new root also cannot take back data the attacker has already copied and read.

**"One derived key leaked, so all its siblings are exposed."**  
With HKDF and a random parent, siblings stay protected. Treat them as exposed if a condition of the invariant is broken:

- **Reversible derivation**, as in the XOR snippet.
- **Guessable root**, such as a password. An attacker can guess roots offline and test each against the leaked child. Stretching a password properly needs Argon2id, and even then its strength depends on the password.
- **The leaking process also held the parent.** Then the parent leaked too, and you apply the rule from the parent.

### Exit Check (Production & Transfer)

> [!question] Explain, then apply  
> **A. Explain:** Why does a leaked parent expose all its children, while a leaked child exposes neither parent nor siblings?
>
> **B. Apply:** Review this clinic platform.
>
> 
>
```python
clinic_key  = child(root,        "clinic", clinic_id)
results_key = child(clinic_key,  "lab-results")
msg_key     = child(clinic_key,  "messages")
patient_key = child(results_key, "patient", patient_id)

def save_result(patient_key, result):   # results get corrected later
    nonce = bytes(12)                   # "safe: one key per patient"
    return nonce, aes_gcm_seal(patient_key, nonce, result, aad_for(result))

start_export_worker(root)   # exports every clinic's lab results
```
>
> 1. The export worker's memory is copied. What is exposed?
> 2. What is wrong with the nonce?
> 3. Redesign so that the worker holds no more than its job needs.

> [!check]- Answer & Why  
> **A.** Derivation needs only the parent and the `info` value. A parent holder therefore has what is needed to compute every child. A child holder would have to reverse an HMAC-based step to find the parent, and without the parent cannot compute a sibling.
>
> **B1.** **Everything under the root:** every clinic's results and messages, past and future, for both reading and forging. The worker needs only results but was given the top of the tree.
>
> **B2.** A per-patient key does not make a fixed nonce safe. A correction, or a second result for the same patient, reuses the same (key, nonce) pair. This leaks the XOR of the plaintexts and can enable forgery. Use `random_bytes(12)` for every save and store it with the ciphertext.
>
> **B3.** One good design puts the job **above** the clinic:
>
> 
>
```python
results_root   = child(root,           "lab-results")
messages_root  = child(root,           "messages")
clinic_results = child(results_root,   "clinic", clinic_id)
patient_key    = child(clinic_results, "patient", patient_id)
```
>
> Give the worker `results_root`. A leak still exposes all clinics' results, which its job requires, but no messages.
>
> Keeping the original order is also valid if a separate component holding the root gives the worker only each clinic's `results_key`. The exposure is the same set of results, but the worker must receive one key per clinic.
>
> The lesson: branch order decides which sets of data a **single node** can cover. Choose it from the access each component needs and the damage you must contain. Changing the order produces different keys, so existing data would not open under the new tree without being re-sealed.

### Retention Anchors

**Core primitives**

- Derivation step: `child = HKDF-Expand(parent, length-prefixed fields, 32)`
- Inner keys derive; leaf keys seal or tag.

**Causal edges**

- Parent known → every descendant computable.
- One-way derivation + random parent → a child reveals neither parent nor siblings.
- New object key → new nonce count.
- Lower node handed to a component → smaller blast radius if it leaks.

**Boundary conditions**

- A leaked root is not repaired by new labels.
- Reversible derivation or a guessable root lets compromise travel upward.
- Edits count against the same object key. A reused object ID recreates the same key.
- The tree limits damage only when the thing that leaks is **below** the root.

**Audit in four questions:** What does this component hold? What can be computed from it? Is every step one-way? How many seals can each leaf key perform?
