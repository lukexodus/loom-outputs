## Hashing and Modulo: Deterministic Placement

### Advance Organizer

**Goal.** You will assign any key to one of $N$ numbered **buckets** (containers numbered $0$ to $N-1$), by hand and in code. You will also predict which keys move when $N$ changes.

**The concrete problem.** Order records arrive one at a time, and you have 4 files to put them in. All of Ana's orders must go to the same file, so that one program can total them by reading that file alone. You also don't want to maintain a lookup list saying which customer went where.

The **key** is the value you use to decide placement, here the customer name. It need not be unique: Ana can have many orders.

**Refreshers.**

- From ch00.it01: a record can be a dictionary, and an accumulator loop starts with a running value and updates it once per item.
- From arithmetic: $17 = 4 \times 4 + 1$ rearranges to $1 = 17 - 4 \times 4$, so dividing 17 by 4 leaves a remainder of 1.

**Use this procedure when** you need many writers to send equal keys to the same place without asking each other.

> [!question] Entry Prediction  
> Commit to an answer for both before opening the key.
>
> 1. Python has a built-in `hash()` that turns a value into an integer. You run `python3 -c 'print(hash("ana"))'` three times. Do you get the same number each time?
> 2. You have keys spread over 4 buckets and add a 5th, using the same rule with 5 instead of 4. Roughly what share of keys changes bucket: 20%, 50% or 80%?

> [!check]- Answer & Why
>
> 1. **Normally no.** By default, Python mixes a random value, chosen when each process starts, into the hashes of strings. A *process* is one running copy of a program. One test gave three different numbers in three runs.
> 2. **About 80%.** It is tempting to say 20%, because the new bucket only "needs" a fifth of the keys. But changing the divisor changes the remainder for most numbers, so keys also shuffle among the old buckets.

### Conceptual Why + Worked Example

The procedure has three steps.

```mermaid
flowchart LR
    K["key: 'ana'"] -->|encode| B["bytes: 97, 110, 97"]
    B -->|hash function| H["one integer h"]
    H -->|"h % N"| P["bucket 0 to N-1"]
```

#### Step 1: Turn the key into bytes, then into a number

A **hash function** takes some bytes and computes an integer from them. A **deterministic hash** gives the same integer for the same bytes every time, in every process and on every machine.

To see the idea, use a toy hash: add up the byte values. This is an accumulator loop.

```python
def toy_hash(key):
    total = 0                        # running value
    for byte in key.encode("utf-8"): # each byte reads as a number
        total = total + byte
    return total
```

For plain English lowercase letters, `a` is 97, `b` is 98, and so on in order. So `"ana"` gives $97 + 110 + 97 = 304$.

#### Step 2: Take the remainder

The hash can be any size, but you have only $N$ buckets. **Modulo** means "the remainder after division", written `%` in Python and $h \bmod N$ in math. The remainder is always between $0$ and $N-1$, which is exactly the range of bucket numbers.

**Modulo bucketing** is the whole rule:

$$
\text{bucket} = \text{hash}(\text{key}) \bmod N
$$

#### Step 3: Worked trace with 4 buckets, then 5

| key | byte sum $h$ | $h \bmod 4$ | $h \bmod 5$ | moved? |
| --- | --- | --- | --- | --- |
| ana | 97+110+97 = 304 | 0 | 4 | yes |
| ben | 98+101+110 = 309 | 1 | 4 | yes |
| dan | 100+97+110 = 307 | 3 | 2 | yes |
| ann | 97+110+110 = 317 | 1 | 2 | yes |
| nan | 110+97+110 = 317 | 1 | 2 | yes |

Why each step works:

- **Same bytes give the same sum**, so every order from `ana` goes to the same bucket while $N$ stays at 4.
- **No lookup list is needed**, because any writer can recompute the bucket from the key.
- **Moving is decided per key:** a key moves exactly when $h \bmod N_{old} \neq h \bmod N_{new}$.

#### Two kinds of sharing

A **collision** is two different keys getting the same result. Keep these two cases apart.

| kind | example | what happens when $N$ changes |
| --- | --- | --- |
| **Hash collision**: same hash | `ann` and `nan`, both 317 | They stay together for every $N$. |
| **Bucket collision**: different hashes, same remainder | `ben` (309) and `ann` (317) with $N=4$ | They may separate. With $N=5$, `ben` goes to 4 and `ann` to 2. |

Bucket collisions are expected: with more keys than buckets, some keys must share. A program that needs to tell keys apart must compare the **actual keys** inside the bucket, never only the hashes.

#### The same procedure with a real hash

The toy hash collides too easily, because reordering letters doesn't change a sum. Python's standard library has `zlib.crc32`, a deterministic function that takes order into account.

```python
import zlib

def bucket_for(key, n):
    data = key.encode("utf-8")   # fix the exact bytes
    h = zlib.crc32(data)         # same bytes -> same integer
    return h % n                 # squeeze into 0..n-1

for name in ["ana", "ben", "dan", "ann", "nan"]:
    print(name, bucket_for(name, 4), bucket_for(name, 5))
```

Output:

```text
ana 2 0
ben 1 3
dan 3 1
ann 3 2
nan 1 0
```

`ann` and `nan` no longer have the same hash. CRC32 can still collide, just not in this example. It is suitable for this placement exercise, but not for security.

#### Why most keys move from 4 to 5

The pair of remainders (mod 4, mod 5) repeats every 20 numbers, so checking $h \bmod 20$ from 0 to 19 covers every case.

```text
h mod 20:  0 1 2 3 | 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19
h mod 4:   0 1 2 3 | 0 1 2 3 0 1  2  3  0  1  2  3  0  1  2  3
h mod 5:   0 1 2 3 | 4 0 1 2 3 4  0  1  2  3  4  0  1  2  3  4
           stays   | moves
```

Only 4 of 20 cases stay, so **80% move**, assuming hashes are spread evenly. In general, going from $N$ to $N+1$ moves about $\frac{N}{N+1}$ of the keys. In a test of 100,000 keys named `cust-0` to `cust-99999`, CRC32 moved 80,186.

**Where you will meet this.** PostgreSQL can split one table into pieces by hash. It uses its own hash function, so its bucket numbers will not match your Python results.

```sql
CREATE TABLE orders (customer_id text, amount numeric)
  PARTITION BY HASH (customer_id);

CREATE TABLE orders_p0 PARTITION OF orders
  FOR VALUES WITH (MODULUS 4, REMAINDER 0);
-- also create the pieces for remainders 1, 2 and 3
```

### Faded Example

You are growing from **3 buckets to 6**. Fill in the two code blanks and the table.

> [!question] Complete the code and trace
>
> 
>
```python
def toy_hash(key):
    total = 0
    for byte in key.encode("utf-8"):
        total = ________
    return total

def bucket_for(key, n):
    return ________
```
>
| key | $h$ | $h \bmod 3$ | $h \bmod 6$ | moved? |
| --- | --- | --- | --- | --- |
| eve | 320 | 2 | 2 | no |
| joe | 318 | ? | ? | ? |
| kim | 321 | ? | ? | ? |
| lea | ? | ? | ? | ? |
>
> Byte values: `l` = 108, `e` = 101, `a` = 97. Then explain where a key that moves can go.

> [!check]- Answer & Why  
> Code: `total = total + byte` and `return toy_hash(key) % n`.
>
| key | $h$ | mod 3 | mod 6 | moved? |
| --- | --- | --- | --- | --- |
| joe | 318 | 0 | 0 | no |
| kim | 321 | 0 | 3 | yes |
| lea | 306 | 0 | 0 | no |
>
> **Why:** when the bucket count doubles from 3 to 6, a key in old bucket $b$ can only stay at $b$ or move to $b+3$. The new remainder differs from the old one by either 0 or 3. About half the keys move when hashes are evenly spread, and none shuffle between old buckets.

### Boundary Conditions & Failure Modes

#### Misconception 1: "`hash()` gives a string the same value everywhere"

It is stable *within* one running Python process, but by default not *across* processes. Never use it to decide where stored data goes. A test inside a single run will not reveal this bug.

#### Misconception 2: "Hashing gives equal-sized buckets"

Put 12 customers into 4 buckets:

```python
counts = {0: 0, 1: 0, 2: 0, 3: 0}
for i in range(1, 13):                  # cust-1 ... cust-12
    b = bucket_for(f"cust-{i}", 4)      # the CRC32 version
    counts[b] = counts[b] + 1
print(counts)                           # {0: 2, 1: 4, 2: 2, 3: 4}
```

A perfect split would be 3 each. A good hash tends to even out **many distinct keys**, but guarantees nothing exact.

#### The boundary: keys are spread, rows are not

Suppose 10 order rows have these keys: `walk-in` seven times, then `ana`, `ben` and `dan` once each. With CRC32 and $N=4$:

| bucket | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| rows | 7 | 1 | 1 | 1 |

All `walk-in` rows have identical bytes, so they **must** share a bucket. A better hash or a larger $N$ cannot split them. Splitting them requires a different key, which also gives up the promise that all `walk-in` rows are in one place.

#### Other ways placement breaks

| situation | what goes wrong | what to do |
| --- | --- | --- |
| `"ana"` versus `"ana "` | Different bytes are different keys, even if a person reads them as the same. | Agree on trimming, letter case and encoding before hashing. |
| Missing key (`None`) | It has no `.encode`, so the code stops with an error. | Choose a rule: reject the record or set it aside. |
| Writers use different hash functions | One key lands in two places. | All writers must agree on bytes, function and $N$. |
| $N$ changes | New writes go to new buckets, while old data stays put. | Plan to move old data before readers rely on the new rule. |
| $N = 0$ | Division by zero. | Require $N \geq 1$. |

The different-functions row is a practical risk with **Kafka**, a system that carries streams of records in numbered buckets it calls *partitions*. Client libraries for different programming languages can have different default hash rules. Check the setting instead of assuming they match.

### Exit Check (Unassisted Problem & Transfer)

Work without looking back.

> [!question] Problem: trace, then write
>
> 1. Five keys have hashes 14, 27, 40, 45 and 58. $N$ changes from **6 to 4**. Give each old and new bucket, and list the movers.
> 2. The key `bo` uses the toy byte-sum hash (`b` = 98, `o` = 111). Find its bucket for $N=6$ and $N=4$.
> 3. From a blank file, write `moved(keys, old_n, new_n)` using CRC32. It returns a list of the keys whose bucket changes.

> [!check]- Answer & Why  
> 1.
>
| $h$ | mod 6 | mod 4 | moved? |
| --- | --- | --- | --- |
| 14 | 2 | 2 | no |
| 27 | 3 | 3 | no |
| 40 | 4 | 0 | yes |
| 45 | 3 | 1 | yes |
| 58 | 4 | 2 | yes |
>
> Removing buckets 4 and 5 does not only move their keys. The key with hash 45 was in bucket 3, which still exists, yet it moves.
>
> 2. $h = 209$. $209 \bmod 6 = 5$ and $209 \bmod 4 = 1$, so it moves.
>
> 
>
```python
import zlib

def moved(keys, old_n, new_n):
    result = []
    for key in keys:
        h = zlib.crc32(key.encode("utf-8"))
        if h % old_n != h % new_n:
            result.append(key)
    return result

print(moved(["ana", "ben", "dan", "ann", "nan"], 4, 6))
# ['ana', 'ben', 'dan']
```
>
> **Why:** hash the key once, then compare its two remainders. The empty list plus the loop is the accumulator pattern.

> [!question] Transfer: the vanishing shopping carts  
> A shop keeps shopping carts on 3 servers. Two copies of a routing program choose a server with `hash(user_id) % 3`, where `user_id` is a string. Carts often seem to disappear.
>
> 1. Explain the cause.
> 2. Give the fix, and say what must happen to existing carts.
> 3. Later you add a 4th server. About what share of users map to a different server?
> 4. All signed-out visitors use the ID `guest`, and their server is overloaded. Will adding more servers split that load?

> [!check]- Answer & Why
>
> 1. The two processes can compute different hashes for the same ID. One saves the cart on one server and the other looks on another. The cart still exists, but the lookup goes to the wrong place.
> 2. Use a deterministic hash such as `zlib.crc32(user_id.encode("utf-8")) % 3` in **both** programs. Existing carts were placed by the old rule, so find them on all three servers and move them to their correct server. If one user has two partial carts, you also need a rule for combining them. Pause cart changes during this switch so none are missed.
> 3. About $\frac{3}{4}$, or 75%. Those carts must move too. A deterministic hash fixes disagreement between processes, but not movement caused by changing $N$.
> 4. **No.** One key has one hash, so it gets one bucket. You would need a more specific key, such as a separate ID for each visitor.

### Retention Anchors

**Decision triggers**

- "Equal keys must meet in one place" → hash the key, then take modulo $N$.
- "We are changing $N$" → work out which keys move before changing anything.
- "One bucket is much larger" → count rows per key before blaming the hash function.

**Invariants** (things that stay true)

- Same bytes, same deterministic function and same $N$ give the same bucket.
- The bucket is always from $0$ to $N-1$.
- Sharing a bucket does not mean two keys are equal.

**Error traps**

- Using Python's `hash()` for placement that must outlast one process.
- Expecting exactly equal buckets.
- Expecting only about $\frac{1}{N+1}$ of keys to move when adding one bucket. With this rule, about $\frac{N}{N+1}$ move.
