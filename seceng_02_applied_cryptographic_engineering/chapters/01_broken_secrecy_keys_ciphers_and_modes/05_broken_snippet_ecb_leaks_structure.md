## Broken Snippet: ECB Leaks Structure

### Advance Organizer

**Where you are:** Chapter 1, unit 13 of 72. The home-made XOR cipher failed because its key repeated, so patterns in the data showed through. You then replaced it with AES.

**Refresher:** AES is a keyed, reversible mapping of one 16-byte block to another, and the same key and input always give the same output.

**The problem:** AES accepts exactly 16 bytes, but real records are longer. A **mode of operation** is the rule for using a block cipher on data longer than one block. A strong cipher used with a bad rule gives a broken system.

Here is production code with a bad rule. Audit it before reading on.

```python
# user_store.py   (BROKEN: do not ship)
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes

def field(text):
    # Each field is exactly one 16-byte block; short values are filled with dots
    data = text.encode("utf-8")
    if len(data) > 16:
        raise ValueError("field too long")          # fail closed
    return data.ljust(16, b".")

def encrypt_user(key, uid, dept, role):             # key: 32 random bytes (AES-256)
    record = field("uid=" + uid) + field("dept=" + dept) + field("role=" + role)
    enc = Cipher(algorithms.AES(key), modes.ECB()).encryptor()
    return enc.update(record) + enc.finalize()

def is_admin(key, stored):
    dec = Cipher(algorithms.AES(key), modes.ECB()).decryptor()
    record = dec.update(stored) + dec.finalize()
    return record[32:48] == b"role=admin......"     # third block
```

The values below are real AES-256 outputs from this layout under a throwaway key. Each block is shortened to its first 8 hex digits, and blocks that match in those digits match in full.

| Stored record | Block 1 (uid) | Block 2 (dept) | Block 3 (role) |
| --- | --- | --- | --- |
| Alice | `b291186d…` | `cf2e17de…` | `da3c88f3…` |
| Bob | `b8807723…` | `4feb8e0f…` | `23f48376…` |
| Mallory | `05bddb69…` | `cf2e17de…` | `23f48376…` |

> [!question] Entry Prediction  
> Mallory is the attacker. She can **read and write** the stored bytes, and she has seen the source code. She knows her own record says `dept=finance`, `role=member`, and she knows from the company org chart that Alice is an administrator. She does **not** have the key, and AES-256 is unbroken.
>
> Commit to an answer for each:
>
> 1. What can she learn about Alice and Bob?
> 2. Can she make herself an administrator?
> 3. Will decryption raise an error if she tries?

> [!check]- Answer & Why
>
> 1. Alice is in finance, because her dept block equals Mallory's. Bob is not in finance. Bob is a `member`, because his role block equals Mallory's. **Why:** equal ciphertext blocks come from equal plaintext blocks.
> 2. Yes. She replaces her third block with Alice's third block. **Why:** that block decrypts to `role=admin......` wherever it is placed.
> 3. No. **Why:** nothing in this design checks which record or position a block came from.

### Concrete-to-Abstract Model

#### Concrete: replace bytes with labels

Give each distinct ciphertext block a letter. You need no key to do this.

| Record | uid | dept | role |
| --- | --- | --- | --- |
| Alice | U1 | **X** | Y |
| Bob | U2 | Z | **W** |
| Mallory | U3 | **X** | **W** |

Mallory knows her own plaintext, so she now has a small lookup table: **X** means `dept=finance` and **W** means `role=member`. Every other record containing X or W is partly readable. Such a lookup table is called a **codebook**, which is where the name **Electronic Codebook (ECB)** comes from.

#### Representational: separate lanes

ECB cuts the data into 16-byte blocks and encrypts each one **on its own**, with the same key.

```mermaid
flowchart LR
    P1["Plaintext block 1: uid"] --> E1["AES encrypt with K"] --> C1["Ciphertext block 1"]
    P2["Plaintext block 2: dept"] --> E2["AES encrypt with K"] --> C2["Ciphertext block 2"]
    P3["Plaintext block 3: role"] --> E3["AES encrypt with K"] --> C3["Ciphertext block 3"]
```

The key fact is what is **missing**: no arrow crosses from one lane to another. A ciphertext block depends on only two things, its own 16 plaintext bytes and the key.

#### Abstract: the invariant

Write $E_K$ for "AES encrypt with key $K$", $P_i$ for plaintext block $i$, and $C_i$ for its ciphertext block:

$$
C_i = E_K(P_i)
$$

Under one key, this gives:

$$
C_i = C_j \iff P_i = P_j
$$

The symbol $\iff$ means "each side is true exactly when the other is."

- Equal plaintext gives equal ciphertext, because AES is **deterministic**.
- Equal ciphertext proves equal plaintext, because AES is **reversible**. Two different inputs can never share an output, so a match is certain, not a lucky collision.

This holds between any two blocks, whether they are in the same record or in different records.

Two weaknesses follow:

- **ECB equal-block leakage:** anyone who can read the ciphertext can see which plaintext blocks are equal.
- **Ciphertext block splicing:** anyone who can write the ciphertext can copy, move, or swap whole blocks, and each one still decrypts to its original content.

### Worked → Faded Practice + Misconception Repair

#### Worked example: from audit to forged admin

**Step 1. Identify the mode.** The code says `modes.ECB()`.  
*Why first:* the mode tells you whether blocks are independent. In ECB they are.

**Step 2. Cut the ciphertext every 32 hex digits.** One byte is 2 hex digits, so one block is 32. Alice's full record is:

```text
b291186d727bddac3fd2dad8fbf94c47 cf2e17de8eb7955fc84f3a4810b908bb da3c88f38be7adefe7838c85df9a760c
|---------- uid block ---------| |--------- dept block ---------| |--------- role block ---------|
```

*Why:* comparisons and moves only work on exact block boundaries. (The spaces are added for reading.)

**Step 3. Mark equal blocks.** `cf2e17de…` and `23f48376…` each appear twice.  
*Why:* each match is a proven equality of plaintexts.

**Step 4. Attach meaning using known data.** Mallory's own record turns those matches into `finance` and `member`.  
*Why:* this recovers meanings, not the key. She needs no key.

**Step 5. Splice.** Keep bytes 0–31 of her record and take bytes 32–47 of Alice's.

```python
forged = mallory_stored[0:32] + alice_stored[32:48]
```

*Why:* the fields line up exactly with blocks, so one field can be replaced without disturbing the others.

**Step 6. Trace the decryption.**

```text
uid=1007........   dept=finance....   role=admin......
(Mallory's)        (Mallory's)        (from Alice)
```

`is_admin` returns `True`, with no error.  
*Why:* decryption computes $D_K(C_i)$ ($D_K$ is AES decrypt) for each block separately. It never asks whether these blocks belong together.

In the unit on framing, you made field boundaries unambiguous. That tells a parser **where** fields are. It does not tell anyone whether a field was **replaced**.

#### Faded example: your turn

This service never mentions ECB:

```python
def protect(key, record):                 # len(record) is a multiple of 16
    out = b""
    for start in range(0, len(record), 16):
        out += aes_encrypt_block(key, record[start:start + 16])
    return out
```

Each record is two blocks: `acct=NNNN.......` then `plan=NAME.......` (16 bytes each).

| Record | Block 1 | Block 2 | What you know |
| --- | --- | --- | --- |
| R1 | `2070984f…` | `ad72eecc…` | Yours: account 5521, `free` plan |
| R2 | `8ac3f0af…` | `0004aecb…` | Account 8830, publicly known to be on `enterprise` |
| R3 | `bd32990d…` | `ad72eecc…` | Account 4417, plan unknown |

> [!question] Faded step: finish the audit
>
> - **Step 1 (done for you):** each loop pass uses only the key and 16 bytes of the record.
> - **Step 2:** the mode is therefore ______.
> - **Step 3:** account 4417 is on the ______ plan, because ______.
> - **Step 4:** to get the enterprise plan, `forged = R1[__:__] + R__[__:__]`
> - **Step 5:** the forged record decrypts to ______.

> [!check]- Answer & Why
>
> - **Mode:** ECB, written by hand. **Why:** the mode is defined by what the code does, not by whether the word appears.
> - **Account 4417:** `free`. **Why:** its second block equals yours, so the plaintexts are equal.
> - **Splice:** `forged = R1[0:16] + R2[16:32]`. **Why:** keep your account block and take the enterprise plan block.
> - **Result:** `acct=5521.......plan=enterprise.` **Why:** each block decrypts independently. This was checked against real AES-256 output.

#### Spot ECB during review

| What you see | What it means |
| --- | --- |
| `modes.ECB()` (Python) | ECB |
| `"aes-256-ecb"` (Node.js and others) | ECB |
| `Cipher.getInstance("AES")` (Java, standard provider) | Silently defaults to ECB |
| A loop encrypting each 16-byte piece independently | Hand-written ECB |

#### Misconception repair

**"We use AES-256, so the mode doesn't matter."** False. Key length sets how hard it is to guess the key: there are $2^{256}$ possibilities. Mallory made **zero** guesses. AES protects the contents of one block; the mode decides what happens across a whole message and between messages.

**"The ciphertext looks random, so it reveals nothing."** False. One block viewed alone looks random, but **relationships** between blocks survive exactly. As with the repeating-key XOR cipher, repetition in the plaintext shows through. The difference is that here it shows in whole 16-byte blocks, at any position.

**"It's encrypted, so nobody can tamper with it."** False. The forged record decrypted cleanly. Hiding data (confidentiality) and detecting changes (integrity) are separate properties.

**"We use HTTPS, so we're covered."** HTTPS protects bytes while they travel. Mallory changed bytes where they were stored.

**What a repair must achieve:** hide equality between data, reject any altered or rearranged bytes, and tie each ciphertext to the record it belongs to. Do not patch ECB. In production, use a vetted library's **authenticated encryption** (called AEAD), a single operation that both hides data and rejects alterations. Chapter 3 covers how to use it safely, including tying data to its record.

### Exit Check (Production & Transfer)

A payroll system encrypts each column value separately with `protect` (above), using **one AES-256 key** for the whole table:

| Column | Size | Contents |
| --- | --- | --- |
| `salary_band` | 1 block | The pay grade |
| `bank_details` | 2 blocks | Block 1: bank and branch. Block 2: account number |

A contractor has read and write access to the table but no key. She has her own payroll row, and she knows which row is the director's.

> [!question] Exit Check
>
> 1. **Explain causally:** why can she compare and move blocks between different rows?
> 2. **Apply:** name two facts she can learn and two changes she can make, including one that redirects money.
> 3. **Judge a proposed fix:** "Use a different AES-256 key for each column, and require HTTPS to the database." Which attacks survive?

> [!check]- Answer & Why  
> **1. Cause.** Every value is processed as $C = E_K(P)$ with the same $K$, and nothing about the row goes into the calculation. So equal plaintexts look equal everywhere, and a block decrypts the same way in any row.
>
> **2. Facts** (any two):
>
> - Who shares a salary band. Anyone matching her band block has her pay grade.
> - Who uses the same bank and branch (matching first bank blocks).
> - Whether two employees are paid into the same account (both bank blocks match).
>
> **Changes:**
>
> - Copy the director's `salary_band` block into her own row, giving herself that grade.
> - Copy **her own** two bank blocks into the director's row, so the director's pay goes to her account.
>
> She never needs to decrypt anything.
>
> **3. What survives.** Separate column keys stop matching and moving **between columns**. Within one column, every row still shares a key, so both changes above still work. HTTPS does not help, because she writes to the table with real access. **Why:** the flaw is independent, unchecked blocks. Neither key length, column keys, nor transport protection changes that.

### Retention Anchors

**Core primitives**

- **Mode of operation:** the rule for applying a block cipher to data longer than one block.
- **ECB:** $C_i = E_K(P_i)$, with every block encrypted on its own.
- **ECB equal-block leakage:** same key and same block give the same ciphertext.
- **Ciphertext block splicing:** whole ciphertext blocks can be copied or rearranged without the key.

**Causal edges**

- Independent blocks + deterministic AES → visible equality → a codebook built from known records.
- Independent blocks + no tamper check → moved blocks are accepted → forged roles, plans, or payees.

**Boundary conditions**

- Leakage needs only **read** access. Splicing also needs **write** access, or control of where the ciphertext is kept.
- Matching requires the **same key** and an **identical 16-byte block**. Blocks differing by even one byte look unrelated.
- Splicing moves **whole blocks**. If fields straddle block boundaries, forging is more awkward, but ECB is still unsafe.
- One-block values are **not** exempt: they still leak equality across records and can still be swapped.

**Audit question to carry forward:** "If I copy this piece of ciphertext somewhere else, what stops the system from accepting it?"

**Next:** ch01.it06 examines a mode designed to link blocks together, and you will audit what that does and does not fix.
