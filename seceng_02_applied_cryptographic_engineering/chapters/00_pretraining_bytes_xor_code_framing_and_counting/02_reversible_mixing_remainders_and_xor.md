## Reversible Mixing: Remainders and XOR

### Advance Organizer

**Goal.** By the end you can do three things by hand:

- XOR two bytes.
- Show why mixing with the same key twice returns the original.
- Predict when a shared value cancels out and exposes information.

**Prerequisite refresher (ch00.it01).** A byte is a number from 0 to 255, written as two hex digits, and encodings such as Base64 hide nothing because anyone can reverse them without a secret.

**When this applies.** Many encryption methods finish by combining your data with secret bytes using XOR. If you can trace that step, you can spot one of the most damaging mistakes in live systems (often called "production" systems).

Three words used throughout:

| Term | Meaning |
| --- | --- |
| **Plaintext** ($P$) | The readable bytes before mixing |
| **Key** ($K$) | The secret bytes mixed in |
| **Ciphertext** ($C$) | The result after mixing |

> [!question] Entry Prediction  
> A deliberately broken system "protects" 4-digit PINs. Each PIN is stored as 4 text bytes, one per digit, and each byte is mixed with a secret key byte. **Every row uses the same 4 key bytes.**
>
> 
>
```text
# customer table export
row 1041   pin_protected = 6B 0E 9A 37
row 1042   pin_protected = 6B 0E 9C 31
```
>
> Without knowing the key, what can you say about these two PINs?

> [!check]- Answer & Why  
> The first two digits of the two PINs are **identical**, and the last two digits **differ**.
>
> At each position, both rows used the same key byte. With XOR, equal inputs give equal outputs, and different inputs give different outputs. You can learn even more than this, because the key can be removed from the comparison completely. The worked example shows how.

### Conceptual Why + Worked Example

#### Step 1: Remainder (clock) arithmetic

On a 12-hour clock, 5 hours after 10 o'clock is 3 o'clock. You add $10 + 5 = 15$, divide by 12, and keep only the **remainder**, 3. This is written $15 \bmod 12 = 3$, where "mod" means "the remainder after dividing by".

A byte can be treated as a clock with 256 positions, numbered 0 to 255.

| Action | Arithmetic | Result |
| --- | --- | --- |
| Mix 200 with key 100 | $200 + 100 = 300$, remainder after dividing by 256 | 44 |
| Undo with the same key | $44 - 100 = -56$, then add 256 to get back on the clock | 200 |

**Why it is reversible:** moving forward 100 steps can always be cancelled by moving back 100 steps. No two starting points end up in the same place.

Now shrink the clock to **2 positions**, 0 and 1. Here, moving forward 1 step and moving back 1 step land on the same spot. So **adding is its own undo**. That tiny clock is XOR.

#### Step 2: XOR is addition without carry

**XOR** (short for "exclusive or", symbol $\oplus$) adds two bits on the 2-position clock.

| Bit A | Bit B | Ordinary sum | A ⊕ B (remainder after dividing by 2) |
| --- | --- | --- | --- |
| 0 | 0 | 0 | **0** |
| 0 | 1 | 1 | **1** |
| 1 | 0 | 1 | **1** |
| 1 | 1 | 2 | **0** |

In short, the result is 1 when the two bits **differ**. To XOR two bytes, apply this table to each of the 8 bit columns separately. Nothing is carried into the next column.

To get the bits, turn each hex digit into 4 bits:

| Hex | Bits | Hex | Bits | Hex | Bits | Hex | Bits |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 0000 | 4 | 0100 | 8 | 1000 | C | 1100 |
| 1 | 0001 | 5 | 0101 | 9 | 1001 | D | 1101 |
| 2 | 0010 | 6 | 0110 | A | 1010 | E | 1110 |
| 3 | 0011 | 7 | 0111 | B | 1011 | F | 1111 |

**Worked example.** Mix the letter `H` (byte `0x48`; the `0x` prefix means "this is hex") with the key byte `0x5A`.

```text
P = 0x48    0100 1000     (split 4 and 8 into bits)
K = 0x5A    0101 1010     (split 5 and A into bits)
            ---------
C = 0x12    0001 0010     (1 only where the columns differ)
```

- **Second column from the left:** 1 and 1 give 0. Nothing carries left.
- **Fourth column:** 0 and 1 give 1, because the bits differ.
- **Compare with ordinary addition:** $72 + 90 = 162$ (`0xA2`), but XOR gives 18 (`0x12`). The difference comes from the carries.

#### Step 3: XOR cancels itself

Why does applying $K$ a second time return $P$? A bit has only two possible values, so we can check **every** case:

| $P$ | $K$ | $C = P \oplus K$ | $C \oplus K$ |
| --- | --- | --- | --- |
| 0 | 0 | 0 | **0** |
| 0 | 1 | 1 | **0** |
| 1 | 0 | 1 | **1** |
| 1 | 1 | 0 | **1** |

The last column matches $P$ in all four rows. Since the 8 columns of a byte never affect each other, this holds for every byte and every key:

$$
(P \oplus K) \oplus K = P
$$

Check it on the worked example:

```text
C = 0x12    0001 0010
K = 0x5A    0101 1010
            ---------
    0x48    0100 1000     = 'H' again
```

```mermaid
flowchart LR
    P["P = 0x48"] --> X1(("XOR"))
    K1["K = 0x5A"] --> X1
    X1 --> C["C = 0x12"]
    C --> X2(("XOR"))
    K2["Same K = 0x5A"] --> X2
    X2 --> R["0x48 = P again"]
```

Three rules follow from the bit table:

| Rule | In words |
| --- | --- |
| $X \oplus X = 0$ | A value cancels itself |
| $X \oplus 0 = X$ | Zero changes nothing |
| Order and grouping do not matter | In each column, the answer is 1 if the number of 1s is odd, and counting ignores order |

So $(P \oplus K) \oplus K = P \oplus (K \oplus K) = P \oplus 0 = P$.

#### Step 4: A shared value drops out

Now reuse `0x5A` on a second letter, `O` (`0x4F`). This gives $C_2 = $ `0x15`, while the first result was $C_1 = $ `0x12`. XOR the two ciphertexts together:

$$
C_1 \oplus C_2 = (P_1 \oplus K) \oplus (P_2 \oplus K) = P_1 \oplus P_2 \oplus (K \oplus K) = P_1 \oplus P_2
$$

The numbers agree: `0x12 ⊕ 0x15 = 0x07`, and `0x48 ⊕ 0x4F = 0x07`. **The key has vanished.** Anyone who sees both ciphertexts learns how the two plaintexts differ, bit by bit.

```mermaid
flowchart TD
    P1["P1"] --> C1["C1 = P1 XOR K"]
    K["One reused K"] --> C1
    K --> C2["C2 = P2 XOR K"]
    P2["P2"] --> C2
    C1 --> D["C1 XOR C2"]
    C2 --> D
    D --> E["K appears twice and cancels, leaving P1 XOR P2"]
```

### Faded Example

> [!question] Fill in the missing steps  
> **Part A (clock).** On the 256-position clock, mix 250 with key 10, then undo it.
>
> $250 + 10 = 260$, so the mixed value is **___**. To undo, compute **___**, then **___**.
>
> **Part B (XOR round trip).** `A` is byte `0x41`, and the key is `0x3C`.
>
> 
>
```text
P = 0x41    0100 0001
K = 0x3C    0011 1100
            ---------
C = 0x??    ???? ????
```
>
> Then XOR your $C$ with $K$ again.
>
> **Part C (reuse).** The letter `C` (`0x43`) is mixed with the same key, giving `0x7F`. Find the XOR of the two ciphertexts, and compare it with the XOR of the two plaintexts.

> [!check]- Answer & Why  
> **Part A.** The mixed value is $260 - 256 = 4$. To undo, compute $4 - 10 = -6$, then add 256 to get **250**. Wrapping past the end of the clock loses nothing, because you can step back by the same amount.
>
> **Part B.** $C$ = `0111 1101` = **`0x7D`**. Applying the key again:
>
> 
>
```text
0111 1101  ⊕  0011 1100  =  0100 0001  =  0x41
```
>
> The two copies of the key cancel, leaving $P$.
>
> **Part C.** `0x7D ⊕ 0x7F = 0x02`, and `0x41 ⊕ 0x43 = 0x02`. They match because $K \oplus K = 0$. You did not need the key to get this.

### Boundary Conditions & Failure Modes

#### "XOR destroys information": it does not

Compare it with two other bit operations. **AND** gives 1 only if both bits are 1. **OR** gives 1 if at least one bit is 1.

| Operation with key `0x5A` | Input `0x48` | Input `0x0A` | Can you recover the input? |
| --- | --- | --- | --- |
| OR | `0x5A` | `0x5A` | No: two inputs landed on one output |
| XOR | `0x12` | `0x50` | Yes: apply `0x5A` again |

OR forces bits to 1, and AND forces bits to 0, so the old values are lost. XOR only **keeps** a bit (key bit 0) or **flips** it (key bit 1), and a flip can always be flipped back.

#### "Any XOR key makes data secure": it does not

| Misuse | What happens |
| --- | --- |
| Key is `00` | $C = P$, so nothing is hidden |
| Key is publicly known | Anyone can reverse it, so it protects no better than Base64 |
| Key is reused | $C_1 \oplus C_2 = P_1 \oplus P_2$ |
| One plaintext and its ciphertext are known | $P \oplus C = K$, which exposes the key bytes at those positions |

A **longer key does not fix reuse**. A 1,000-byte key used twice still cancels at every position where the two messages overlap.

XOR *can* hide content extremely well. If the key is secret, truly random, at least as long as the data, and **used only once**, the ciphertext reveals nothing about the content beyond its length. This is called a *one-time pad*. Its safety depends on all of those conditions.

A widely used encryption method called AES-GCM, covered much later, can fall into this same reuse leak if an input meant to be used once is repeated with the same key.

#### Hiding is not protecting from change

Suppose the digit `1` (`0x31`) is mixed with `0x5A`, giving `0x6B`. Someone **without the key** edits the stored byte by XORing it with `0x08`, producing `0x63`. The rightful owner then removes the key:

```text
0x63 ⊕ 0x5A = 0x39 = '9'
```

The `1` became a `9`, and nothing warned anyone. A bit flipped in $C$ is the same bit flipped in $P$. **Encryption by itself does not guarantee that data is unaltered.**

The wrong key also produces no warning. `0x12 ⊕ 0x5B` gives `0x49`, the letter `I`, which looks perfectly reasonable even though the original was `H`.

### Exit Check (Unassisted Problem & Transfer)

Work these without looking back at the tables, apart from the hex-to-bits table if needed.

> [!question] Problem 1: Round trip  
> Compute `0xB7 ⊕ 0x4E`, then show that applying `0x4E` again returns the original.

> [!check]- Answer & Why
>
> 
>
```text
1011 0111  (B7)
0100 1110  (4E)
---------
1111 1001  (F9)
```
>
> `F9 ⊕ 4E` = `1011 0111` = **`B7`**. In every column, the key bit was applied twice. A 0 bit changed nothing either time, and a 1 bit flipped and then flipped back.

> [!question] Problem 2: The PIN export  
> You own the test account in row 1041, and you know its PIN is `4071`, stored as text bytes `34 30 37 31`. Recover the PIN in row 1043 without first being told the key. The digits `0` to `9` are bytes `30` to `39`.
>
> 
>
```text
row 1041   pin_protected = 6B 0E 9A 37
row 1043   pin_protected = 66 0C 98 35
```

> [!check]- Answer & Why  
> The key is shared, so XORing the two rows cancels it. XORing with your known PIN then leaves the other PIN:
>
> $$
> P_{1043} = C_{1043} \oplus C_{1041} \oplus P_{1041}
> $$
>
| Position | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| $C_{1043} \oplus C_{1041}$ | `0D` | `02` | `02` | `02` |
| ⊕ known PIN | `34` | `30` | `37` | `31` |
| Result | `39` | `32` | `35` | `33` |
>
> The PIN is **9253**. One known row exposes every other row that used the same key bytes. A longer key would not help if it were reused in the same way.

> [!question] Problem 3: A new setting (lost drive)  
> A storage system keeps one byte on each of three drives, plus a fourth "recovery" byte equal to $D_1 \oplus D_2 \oplus D_3$. Drive 2 fails. You still have $D_1$ = `C4`, $D_3$ = `0F`, and recovery = `9D`. Find $D_2$, and explain why your method works.

> [!check]- Answer & Why  
> XOR the recovery byte with the two surviving bytes:
>
> - `9D ⊕ C4 = 59`
> - `59 ⊕ 0F = 56`
>
> So $D_2$ = **`56`**.
>
> The recovery byte contains $D_1$, $D_2$ and $D_3$. XORing with $D_1$ and $D_3$ makes each of those appear twice, so both cancel and only $D_2$ remains. This is the same property that broke the PIN system. Here it is useful, because the goal is recovery and nothing was meant to be secret.

### Retention Anchors

**Decision triggers**

- When you see the **same key bytes used twice**, XOR the two outputs: the key cancels.
- When you see a **known plaintext next to its ciphertext**, XOR them: the key bytes appear.
- When someone says "it's encrypted, so it can't be tampered with", remember the `1` that became `9`.

**Invariants (always true)**

- XOR adds each bit column on a 2-position clock, with no carry.
- $X \oplus X = 0$ and $X \oplus 0 = X$.
- $(P \oplus K) \oplus K = P$.

**Common traps**

| Trap | Correction |
| --- | --- |
| Carrying a 1 into the next column | XOR columns are independent |
| Treating XOR like OR, where 1 and 1 give 1 | 1 ⊕ 1 = 0 |
| Undoing a 256-clock addition by adding again | Subtract on that clock; only XOR is undone by repeating it |
| Judging safety by key length alone | Also ask whether the key is secret, random and used once |
