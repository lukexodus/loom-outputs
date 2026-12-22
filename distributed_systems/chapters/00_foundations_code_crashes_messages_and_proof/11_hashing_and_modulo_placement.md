## Hashing and Modulo Placement

### Advance Organizer

**Goal.** Write, from a blank file, a function `place(key, n)` that returns which of `n` numbered slots a key belongs to. Every machine must get the same answer on every run.

**Terms used here, defined up front:**

- A **key** is the label you look data up by, such as `"alice"`.
- A **node** is one machine or process with its own in-memory dictionary. There are `n` of them, numbered `0` to `n-1`.
- A **bucket** is one of those numbered slots. In this unit, bucket `3` means "the dictionary on node 3".
- A **hash function** turns any key into a whole number.
- A **stable** hash function gives the same number for the same key on any machine, in any run, and under any program that uses it.

**Prerequisites in one sentence each.**

- *State and handlers (ch00.it01):* a handler updates a dictionary of state. Placement decides which node's dictionary a given key lives in.
- *Arithmetic:* dividing $H$ by $N$ gives $H = qN + r$ with $0 \le r < N$. The remainder $r$ is written $H \bmod N$ and always lands in $0 \ldots N-1$.

**When this applies.** Many nodes each hold some of the keys, and any process must find a key's node without asking anyone.

> [!question] Entry Prediction  
> You run `python3 -c "print(hash('alice'))"` three separate times on one laptop. Then you compute the bucket for `user1`, `user2`, `user3`, … on 4 nodes, using the sum of each key's byte values as the number.
>
> 1. Do the three runs print the same number?
> 2. Do `user1`, `user2`, `user3` land in neighboring buckets?
> 3. If two processes disagree on question 1, what goes wrong when one writes `alice` and the other reads it?

> [!check]- Answer & Why
>
> 1. **No.** Python deliberately salts the built-in `hash` for strings with a random value chosen at process start. In the run used to write this unit, the three runs printed `3790930991743090619`, `1747638250157717390` and `-2367077823639405204`. Your values will differ.
> 2. **Yes, for the byte-sum hash.** The sums are 496, 497, 498, and so on, so the buckets go 0, 1, 2, 3, 0, … A well-mixed hash does not do this.
> 3. **The reader looks in the wrong node's dictionary and reports "not found".** The data was never lost. The two processes simply disagree about where it is.

### Conceptual Why + Worked Example

**Concrete first: the failure.** Suppose a writer and a reader are separate processes. Each computes the node as `hash(key) % 3` with Python's built-in `hash`. The numbers below are illustrative:

```mermaid
sequenceDiagram
  participant W as Writer process (random salt X)
  participant R as Reader process (random salt Y)
  participant N as Nodes 0, 1, 2
  W->>N: put "alice" at node hash("alice") % 3 = 2
  R->>N: get "alice" from node hash("alice") % 3 = 0
  N-->>R: node 0 says: not found
```

Nothing crashed and no message was lost. The only fault is that the two sides ran different placement functions. The fix has two parts:

1. A hash that depends only on the key's bytes.
2. A remainder by the node count, which turns any whole number into a valid bucket.

**Representational: the pipeline.**

```mermaid
flowchart LR
  K["key: alice"] --> B["bytes: 97 108 105 99 101"]
  B --> H["SHA-256, keep first 8 hex digits: 2bd806c9"]
  H --> I["integer: 735577801"]
  I --> M["mod N, here N = 3"]
  M --> Bk["bucket 1"]
```

**Abstract rule:**

$$
\text{bucket}(k, N) = H(k) \bmod N
$$

Here $H$ is a stable hash that maps a key's bytes to a whole number. Each arrow in the pipeline has its own job, as the trace below shows.

**Worked example: place `"alice"` on 3 nodes.**

1. **Key to bytes.** `"alice".encode("utf-8")` gives the byte values 97, 108, 105, 99, 101. *Why:* a hash function reads bytes, not text. Fixing the encoding to UTF-8 means every machine starts from the same bytes.
2. **Bytes to digest.** SHA-256 produces 64 hex digits. We keep the first 8, which is `2bd806c9`. *Why:* SHA-256 is defined by a public standard, so every correct implementation in every language returns the same digest. That is what makes it stable. Eight hex digits make a 32-bit number, which is small enough to handle easily.
3. **Hex to integer.** Each hex digit is worth 0 to 15, and each position is a power of 16:
   - $2\cdot16^7 + 11\cdot16^6 + 13\cdot16^5 + 8\cdot16^4 + 0\cdot16^3 + 6\cdot16^2 + 12\cdot16 + 9 = 735577801$.
4. **Integer to bucket.** $735577801 = 3 \cdot 245192600 + 1$, so the remainder is $1$. *Why:* the remainder is always in $0 \ldots N-1$, so it is always a real node number.

Result: `alice` goes to node 1. Save this as `place.py` and run `python3 place.py`:

```python
import hashlib

def stable_hash(key: str) -> int:
    digest = hashlib.sha256(key.encode("utf-8")).hexdigest()
    return int(digest[:8], 16)

def place(key: str, n: int) -> int:
    return stable_hash(key) % n

for k in ["alice", "bob", "carol", "dave"]:
    print(k, stable_hash(k), place(k, 3), place(k, 4))
```

| key | hash integer | bucket, N=3 | bucket, N=4 |
| --- | --- | --- | --- |
| alice | 735577801 | 1 | 1 |
| bob | 2176202712 | 0 | 0 |
| carol | 1277614343 | 2 | 3 |
| dave | 1642727427 | 0 | 3 |

You can check the table by hand. A number's remainder mod 3 equals its digit sum's remainder mod 3, and its remainder mod 4 depends only on its last two digits.

#### Refuting "similar keys get neighboring buckets"

Here is the same experiment on `user1` to `user8` with 4 nodes. One column uses the byte-sum hash, the other uses the SHA-based hash.

| key | byte sum | mod 4 | SHA-based integer | mod 4 |
| --- | --- | --- | --- | --- |
| user1 | 496 | 0 | 168041364 | 0 |
| user2 | 497 | 1 | 1613091215 | 3 |
| user3 | 498 | 2 | 1482750704 | 0 |
| user4 | 499 | 3 | 1382674328 | 0 |
| user5 | 500 | 0 | 1513733805 | 1 |
| user6 | 501 | 1 | 3971254812 | 0 |
| user7 | 502 | 2 | 845681950 | 2 |
| user8 | 503 | 3 | 4127914569 | 1 |

The remainder only keeps neighbors together if the hash numbers are already neighbors. The byte-sum hash is perfectly stable, but it leaks the structure of the key: `"abc"` and `"cba"` both sum to 294 and always collide. SHA-256 sends them to buckets 3 and 0. **Stable and well-mixed are separate properties, and placement needs both.**

#### Refuting "a built-in hash is the same everywhere"

Python's built-in `hash` exists so that its own dictionaries work inside one process. Python randomizes it for strings and bytes at each process start. You can pin it with `PYTHONHASHSEED`, but that is a per-process setting. It does not make the function a shared agreement across machines. Use `hash` for in-process dictionaries and a specified algorithm for placement.

### Faded Example

> [!question] Faded Example, Part A (fill the two blanks)
>
> 
>
```python
def stable_hash(key):
    digest = hashlib.sha256(key.______("utf-8")).hexdigest()   # blank 1
    return int(digest[:8], 16)

def place(key, n):
    return stable_hash(key) ______ n                            # blank 2
```
>
> **Part B.** Five nodes hold the data (`n = 5`). Suppose these keys hash to the integers shown. Compute each bucket:  
> `a` → 1000003, `b` → 1000004, `c` → 2500000, `d` → 47.
>
> **Part C.** `a` and `b` land in neighboring buckets here. Does that contradict the claim above that neighbors don't happen?

> [!check]- Answer & Why  
> **Part A.** Blank 1 is `encode`, which turns text into bytes. Blank 2 is `%`, the remainder operator.
>
> **Part B.** Only the last digit matters mod 5, because 5 divides 10.
>
> - $1000003 \bmod 5 = 3$
> - $1000004 \bmod 5 = 4$
> - $2500000 \bmod 5 = 0$
> - $47 \bmod 5 = 2$
>
> **Part C.** No contradiction. The remainder preserves adjacency of the integers: 1000003 and 1000004 differ by 1, so their buckets differ by 1. The claim concerns key text. A good hash makes texts like `user1` and `user2` produce unrelated integers, so neighbors in text do not become neighbors in bucket. These two integers were handed to you as neighbors, which is the situation the byte-sum hash creates and SHA-256 avoids.

### Boundary Conditions & Failure Modes

| Situation | What breaks | Guard |
| --- | --- | --- |
| Built-in, salted, or per-process hash | Writer and reader pick different nodes (the trace above) | Use a specified algorithm such as SHA-256 over UTF-8 bytes |
| `42` versus `"42"` | Different bytes, so different hashes and different buckets | Convert every key to one canonical string before hashing |
| Negative remainders | In Java and C, `-7 % 3` is `-1`, which is not a node number. Python gives `2`. | Use floor-modulo (`Math.floorMod` in Java), or keep the integer non-negative as above |
| **Changing the node count $N$** | $N$ is inside the formula, so a different $N$ moves most keys | Treat $N$ as fixed and agreed (see below) |
| Swapping the hash algorithm | Every key's bucket changes | Version the hash function with the data it placed |
| One very busy key | All requests for it hit one bucket however good the hash is | Hashing spreads *distinct keys*, not repeated requests for one key |
| Only a handful of keys | Even spread needs many keys: `bob` and `dave` both land on node 0 with N=3 | Judge balance over many keys |

**The $N$ boundary, as a trace.** Growing from 4 nodes to 5 on the four sample hashes:

- `alice`: $735577801 \bmod 4 = 1$ and $\bmod\ 5 = 1$. Stays.
- `bob`: $2176202712 \bmod 4 = 0$ and $\bmod\ 5 = 2$. **Moves.**

Over keys `user0` to `user999`, the experiment in `place.py` showed **801 of 1000 keys changed bucket** going from 4 to 5 nodes. Placement by `H mod N` only works while every process agrees on the same $N$. Later units examine how to change the node set without moving most of the data. Here, treat $N$ as a fixed part of the placement rule.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem
>
> 1. From a blank file, write `place(key, n)` so that two different machines always agree on the bucket.
> 2. With `n = 6`, compute the buckets for the hash integers `alice` = 735577801, `bob` = 2176202712, `carol` = 1277614343, `dave` = 1642727427.

> [!check]- Answer & Why
>
> 
>
```python
import hashlib

def place(key: str, n: int) -> int:
    digest = hashlib.sha256(key.encode("utf-8")).hexdigest()
    return int(digest[:8], 16) % n
```
>
> Each line does one job. `encode("utf-8")` fixes the bytes. SHA-256 is stable because a standard defines it. `% n` forces a valid bucket.
>
> With $n=6$:
>
> - $735577801 = 6\cdot122596300 + 1$, so **alice → 1**.
> - $2176202712 = 6\cdot362700452$, so **bob → 0**.
> - $1277614343 = 6\cdot212935723 + 5$, so **carol → 5**.
> - $1642727427 = 6\cdot273787904 + 3$, so **dave → 3**.

> [!question] Transfer  
> **(a)** Two Python services, one writing carts and one reading them, both compute `hash(cart_id) % 4`. They are separate processes. A reader asks for a cart the writer just stored. Predict the outcome and name the faulty component.
>
> **(b)** Your cluster grows from 3 nodes to 4. Using the N=3 and N=4 columns of the worked-example table, which of the four sample keys change bucket?

> [!check]- Answer & Why  
> **(a)** The reader will usually look in the wrong node and report "not found". Each process has its own random salt, so the two `hash` values are unrelated. They agree only by coincidence. The faulty component is the placement function, because it is not stable across processes. The nodes and the network are fine. The fix is `place` from the Unassisted Problem.
>
> **(b)** Comparing the N=3 and N=4 columns:
>
> - `alice` 1→1 and `bob` 0→0 stay.
> - `carol` 2→3 and `dave` 0→3 **move**.
>
> Half the keys moved from adding one node. The remainder depends on $N$, so changing $N$ reshuffles placement.

### Retention Anchors

**Decision triggers**

- Two processes must agree on where a key lives → use a specified hash over canonical UTF-8 bytes, then `% n`.
- Tempted to call the language's built-in `hash` → ask whether the answer must survive a process boundary. If it must, don't.
- The node count is about to change → expect most keys to move.

**Invariants**

- $\text{bucket} = H(k) \bmod N$ depends only on the key and $N$. It does not depend on the machine, the run, the clock, or the data already stored.
- The result is always in $\{0, \ldots, N-1\}$.

**Error traps**

- Believing "similar keys give neighboring buckets". Neighbors in bucket come from neighbors in the hash integer, and a good hash breaks that link.
- Believing "same language means same hash". A salted per-process hash breaks agreement.
- Believing "stable means well-mixed". Byte-sum is stable and still collides on `abc` and `cba`.
- Forgetting that `%` can be negative in some languages.
- Treating $N$ as a free setting. It is part of the placement rule.
