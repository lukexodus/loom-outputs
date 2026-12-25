## Reuse Also Breaks Forgery Protection

### Advance Organizer

In the last unit, two messages sealed with one AES-GCM nonce leaked information about their contents. This unit shows that the same mistake also lets an attacker **forge**: create a message and tag that pass verification although no key holder made them.

| Where you are | Question answered |
| --- | --- |
| Previous unit | What does nonce reuse reveal? |
| **This unit** | **What can an attacker fake after nonce reuse?** |
| Next unit | How do you produce nonces that never repeat? |

Three refreshers:

- **MACs and HMAC:** a tag is a short check value that only key holders should be able to make.
- **One nonce, two messages:** AES-GCM then uses the same keystream twice, so XORing the ciphertexts gives the XOR of the plaintexts.
- **Rearranging:** if you know everything in an equation except one value, you can solve for it.

Here is the production code under review:

```python
KEY = load_key("refunds-v1")        # 32 secure random bytes
NONCE = b"refunds-0001"             # 12 bytes, and it never changes

def issue_token(refund_text):
    sealed = aesgcm_seal(KEY, NONCE, refund_text, aad=b"refund-v1")
    return NONCE + sealed           # sealed = ciphertext + 16-byte tag

def redeem(token):
    nonce, sealed = token[:12], token[12:]
    text = aesgcm_open(KEY, nonce, sealed, aad=b"refund-v1")  # raises if tag is bad
    pay(text)
```

A reviewer comments: *"Reusing the nonce leaks plaintext, but refund text isn't secret. The tag still stops tampering. Ship it."*

> [!question] Entry Prediction  
> An attacker sees two different tokens from this service and never learns `KEY`. Can they create a third, new token that `redeem` accepts?
>
> A. No, because forging a tag requires the key.  
> B. Only by guessing the 16-byte tag.  
> C. Yes, by calculating a valid tag.
>
> Commit to one answer and a reason before continuing.

> [!check]- Answer & Why  
> **C.** GCM's tag is built from secret values that are *not* the key itself. Two tags made with the same nonce can be combined so that one secret cancels out, leaving an equation for the other. The rest of the unit performs that calculation.

---

### Intuition to Formalism (Concreteness Fading)

#### What goes into a GCM tag

Besides the ciphertext and associated data (AAD), GCM uses two secret values.

| Ingredient | How AES-GCM makes it | When it changes |
| --- | --- | --- |
| **Authentication subkey** $H$ (a secret value derived from the key) | AES-encrypt a block of 16 zero bytes under the key | Only when the **key** changes |
| **Tag mask** (a secret value combined in to hide the rest) | AES-encrypt a counter block built from the nonce | When the **key or nonce** changes |

In words: the AAD and ciphertext are mixed together using $H$, and the result is then hidden under the mask.

```mermaid
flowchart TD
    K["Secret key"] -->|"encrypt zero block"| H["Subkey H<br/>one per key"]
    K --> M["Tag mask<br/>one per nonce"]
    N["Nonce"] --> M
    D["AAD and ciphertext<br/>public"] --> X["Mix using H"]
    H --> X
    X -->|"combine with mask"| T["Tag<br/>public"]
    M --> T
```

The attacker sees the AAD format, ciphertext, nonce and tag, but not $H$ or the mask.

#### A toy model you can calculate by hand

> **TOY MODEL: this is not real AES-GCM and must never be used as code.** It keeps the shape of the tag equation and replaces GCM's special 16-byte arithmetic with clock arithmetic.

Each message is one number called a **block** (standing for the ciphertext). All arithmetic keeps the remainder after dividing by 101:

$$
\text{tag} = (\text{block} \times H + \text{mask}) \bmod 101
$$

We use 101 because it is prime (divisible only by 1 and itself). That guarantees the division step below has exactly one answer whenever the two blocks differ.

#### Worked example: recover $H$, then forge

The attacker observes two messages under the same nonce:

| Message | Block (public) | Tag (public) |
| --- | --- | --- |
| 1 | 20 | 91 |
| 2 | 25 | 74 |

**Step 1. Write what is known.** Both lines contain the same unknown $H$ and the same unknown mask $m$.

$$
91 = 20H + m \qquad 74 = 25H + m \qquad (\bmod\ 101)
$$

**Step 2. Subtract to remove the mask.** It is identical in both lines, so it cancels.

$$
74 - 91 = (25 - 20)H
$$

The left side is $-17$. Add 101 to bring it onto the clock: $84 = 5H$.

**Step 3. Solve for $H$.** We need a number that, multiplied by 5, lands on 84. Keep adding 101 to 84 until 5 divides it evenly. Adding 101 is allowed because it does not change the clock position.

$$
84 \rightarrow 185, \qquad 185 / 5 = 37, \qquad H = 37
$$

**Step 4. Recover this nonce's mask.** With $H$ known, message 1 has only one unknown.

$$
m = 91 - 20 \times 37 = -649 \equiv 58
$$

(The sign $\equiv$ means "same position on the clock".)

**Step 5. Forge a third message.** The attacker picks block 90 and computes its tag exactly as the server would.

$$
90 \times 37 + 58 = 3388 \equiv 55
$$

The pair (block 90, tag 55) passes verification, and no key holder ever made it.

#### The damage spreads to other nonces

Later, the server correctly uses a **new** nonce, once: block 40, tag 80. The mask is new, but $H$ is not, because the key is unchanged.

$$
m_{\text{new}} = 80 - 40 \times 37 \equiv 14
$$

The attacker can now forge under that nonce too. For block 7: $7 \times 37 + 14 = 273 \equiv 71$.

#### Faded example: your turn

> [!question] Complete the attack  
> Same toy model, clock size 101, one repeated nonce. You observe (block 10, tag 43) and (block 17, tag 87).
>
> 1. Subtract: ___ = ___ × $H$
> 2. Solve: $H$ = ___
> 3. Recover the mask: ___
> 4. Forge the tag for block 50: ___

> [!check]- Answer & Why
>
> 1. $44 = 7H$. The shared mask cancels because both tags used the same key and nonce.
> 2. Add 101 repeatedly: 44, 145, 246, 347, 448. Then $448/7 = 64$, so $H = 64$.
> 3. $43 - 10 \times 64 = -597 \equiv 9$. Once $H$ is known, one tag reveals its mask.
> 4. $50 \times 64 + 9 = 3209 \equiv 78$. The forger now has every value the tag formula needs.

#### The abstract rule

> **Under one GCM key, every nonce must be used for at most one sealing operation.** Two different inputs sealed under one (key, nonce) pair can expose $H$. An exposed $H$, plus one observed tag under any nonce of that key, allows forgeries under that nonce.

---

### First-Principles Mechanism & Misconceptions

#### Why it works

The mask hides the mixing result only while each mask is used once. With two **different** masks, subtraction gives

$$
t_1 - t_2 = (c_1 - c_2)H + (m_1 - m_2)
$$

where $t$ is a tag, $c$ a block and $m$ a mask. This has two unknowns: $H$ and the mask difference. Every guess for $H$ has a mask difference that makes it fit, so the guess cannot be checked. A repeated nonce makes the mask difference zero and removes that protection.

#### From the toy back to real GCM

| Toy | Real AES-GCM |
| --- | --- |
| Add and subtract on a 101-position clock | Addition and subtraction are both XOR, so equal masks self-cancel |
| Ordinary multiplication, then remainder | A special multiplication on 16-byte blocks |
| One block, only $H$ | Several AAD and ciphertext blocks plus a length block, using $H$, $H^2$, $H^3$ and so on |
| Exactly one answer for $H$ | Possibly several candidates, no more than the highest power of $H$ in the equation |

Candidates can be narrowed with another repeated-nonce observation or by testing forgeries. A computer does this solving efficiently. This is established: a 2016 Internet-wide study by Böck and colleagues found 184 HTTPS servers repeating GCM nonces and demonstrated forgery.

#### Misconception: "After nonce reuse, the tag still protects integrity"

**Predict.** The reviewer expects a changed refund token to fail in `aesgcm_open`.

**Refute.** The attacker takes two steps:

1. **Build the ciphertext.** If they know one token's refund text, XORing it with that ciphertext gives the keystream. XORing the keystream with their own text, no longer than the known part, gives the forged ciphertext.
2. **Build the tag.** They solve for $H$, recover the mask, and compute a valid tag.

`open` accepts it, and `pay` runs on the attacker's text. It checks that the tag equation holds, not who calculated the tag.

**Repair.** Using AES-256 does not help, since this code may already use a 32-byte key and the attack never recovers it. Fixing only the nonce does not help either, since $H$ stays the same. You need **a new key and nonces that never repeat**, and you must stop accepting tokens under the old key.

```python
KEY = load_key("refunds-v2")            # new key, therefore new H
AAD = b"refund-v2"

def issue_token(refund_text):
    nonce = new_unused_nonce(KEY)       # placeholder: must never repeat under KEY
    return nonce + aesgcm_seal(KEY, nonce, refund_text, aad=AAD)

def redeem(token):
    nonce, sealed = token[:12], token[12:]
    pay(aesgcm_open(KEY, nonce, sealed, aad=AAD))   # v1 tokens now fail
```

This repair addresses forgery only. It does not stop a genuine token from being redeemed twice.

#### Boundary conditions

- Recovering $H$ does **not** reveal the AES key.
- The attacker cannot calculate the mask for a nonce they have never seen a tag for.
- Sealing the exact same input twice under one nonce gives the same ciphertext and tag. It reveals the repetition but provides no second equation for $H$.

---

### Contrasting Cases

| Case | Can secrecy suffer? | Can tags be forged? | Cause |
| --- | --- | --- | --- |
| AES-GCM, same key and nonce, different messages | Yes | **Yes**, and $H$ affects other observed nonces | Mask cancels, $H$ belongs to the key |
| ChaCha20-Poly1305, same key and nonce, different messages | Yes | **Yes**, under that repeated nonce | Its tag secrets are all derived per nonce |
| AES-GCM, same key, unique nonces | Not from reuse | Not from reuse | Masks do not cancel |
| **Non-example:** counter-block (CTR) encryption with repeated counter blocks, then HMAC with a separate key | Yes | **No** new tags from this mistake | HMAC does not depend on the reused encryption value |

The last two rows of the "forged" column look alike, but the systems do not. The final system still leaks plaintext information and is still broken. Its integrity survives because encryption and authentication fail independently here.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why two tags under one nonce can expose $H$, and why $H$ matters for other nonces.

> [!check]- Answer & Why  
> The same key and nonce give the same mask. Subtracting the tags cancels it, leaving an equation in which $H$ is the only unknown (real GCM may give a few candidates). $H$ depends only on the key, so it is shared by all nonces. One observed tag under another nonce then reveals that nonce's mask.

> [!question] 2. Discrimination  
> Which of these AES-GCM logs gives an attacker an equation for recovering $H$?
>
> A. A retry: same key, nonce, AAD and plaintext  
> B. Same nonce, two different keys  
> C. Same key, nonce and plaintext, but different AAD  
> D. Same key and plaintext, two different nonces

> [!check]- Answer & Why  
> **Only C.** The AAD enters the tag calculation, so the two tags differ in a known way while the mask cancels. This holds even though the ciphertexts are identical.
>
> A produces the same equation twice. B has a different $H$ and mask for each key. D has different masks, which do not cancel.

> [!question] 3. Novel transfer  
> A session-cookie service had a repeated nonce. The team fixed the nonce bug but kept the key. An attacker had already recovered $H = 37$ in the toy model. They now see a fresh cookie: block 15, tag 30. Forge the tag for block 16 under the same nonce, and state what the team missed.

> [!check]- Answer & Why  
> **Tag 67.** The mask is unchanged between the observed cookie and the forgery, so only the block term changes: $30 + (16 - 15) \times 37 = 67$.
>
> The team left $H$ exposed. They must replace the key and reject cookies sealed with the old one. An old cookie passing verification is no proof that it is genuine.

> [!question] 4. Spiral link  
> Earlier, an attacker edited an encrypted amount, and adding a tag stopped it. How does nonce reuse bring that attack back, and which promise of a MAC (message authentication code) has failed?

> [!check]- Answer & Why  
> Encryption still lets the attacker change the plaintext predictably by changing ciphertext bits. The tag was the barrier. With $H$ and a mask, the attacker calculates a matching tag for the edited ciphertext.
>
> The failed promise is that **only key holders can make valid tags**. The attacker still lacks the key but has the secret values needed to make a tag.

---

### Retention Anchors

**Primitives**

- $H$: the authentication subkey, one per key.
- Tag mask: one per (key, nonce) pair.
- Forgery: an accepted message and tag that no key holder made.

**Causal chain**

- Repeated nonce → same mask → subtract tags → solve for $H$.
- $H$ + one observed tag → that nonce's mask → forged tags.
- Exposed $H$ → replace the key and stop accepting the old one.

**Refuted beliefs**

- "Nonce reuse only hurts secrecy." It can destroy forgery protection too.
- "A 256-bit key prevents this." The attack does not need the key.
- "Fixing the nonce is enough." The old $H$ remains.
