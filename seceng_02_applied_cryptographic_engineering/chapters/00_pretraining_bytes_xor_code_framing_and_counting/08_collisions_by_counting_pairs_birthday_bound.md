## Collisions by Counting Pairs (Birthday Bound)

### Advance Organizer

**Goal.** By the end of this unit you can do two calculations without notes:

1. Estimate the chance that $n$ random picks from $N$ possible values contain a repeat.
2. Find the largest $n$ that keeps that chance under a chosen limit.

**Prerequisite refresher.**

- From *Powers of Two and Brute-Force Cost*: a value made of $b$ bits has $2^b$ possible settings.
- From algebra: you can rearrange one equation to isolate one unknown.

**When this procedure applies.** Use it whenever a system picks values at random and something goes wrong if **any two** are the same, such as record IDs, ticket numbers or upload filenames.

**Terms used here.**

| Term | Plain meaning |
| --- | --- |
| **Collision** | Two separate picks come out with the same value |
| $N$ | The number of possible values (the size of the search space) |
| $n$ | The number of picks made |
| **Chance** | A number from 0 (never) to 1 (always), so 0.01 means 1% |
| **Random pick** (in this unit) | Every value is equally likely, and no pick affects another |

Here is a production snippet with a bug. It stores incoming webhook callbacks in `events`, a lookup table holding one body per ID.

```python
def save_event(raw_body):
    event_id = random_bytes(4)    # random pick: 4 bytes = 32 bits
    events[event_id] = raw_body   # same ID? the old body is silently replaced
    return event_id
```

> [!question] Entry Prediction  
> There are $2^{32}$, about 4.3 billion, possible IDs. Roughly how many callbacks must be stored before the chance that **some two** got the same ID reaches one half?
>
> A. About 4.3 billion  
> B. About 2 billion  
> C. About 400 million  
> D. About 77,000

> [!check]- Answer & Why  
> **D, about 77,000.** (This figure comes from an exact calculation. The shortcut in this unit gives a slightly cautious 65,536.)
>
> A and B picture one particular ID waiting to be hit. A collision can happen between **any two** stored events, and the number of possible twosomes grows much faster than the number of events.

---

### Conceptual Why + Worked Example

#### Step 1: Count pairs, not picks

A collision is something that happens to a **pair** of picks. With 4 picks, there are 6 pairs that could match.

```mermaid
graph TD
    A((Pick A)) --- B((Pick B))
    A --- C((Pick C))
    A --- D((Pick D))
    B --- C
    B --- D
    C --- D
```

Each line is one separate opportunity for a collision.

For $n$ picks, each pick can partner with $n-1$ others, giving $n(n-1)$. That counts every pair twice (A with B, then B with A), so divide by 2:

$$
\text{pairs} = \frac{n(n-1)}{2}
$$

| Picks $n$ | Pairs |
| --- | --- |
| 4 | 6 |
| 23 | 253 |
| 100 | 4,950 |
| 1,000 | 499,500 |

Ten times as many picks gives about **a hundred times** as many pairs.

#### Step 2: Give each pair its chance

Take one pair. Whatever value the first pick has, the second matches it in exactly 1 of $N$ equally likely cases. So each pair has chance $1/N$.

Adding $1/N$ once for every pair gives the shortcut (≈ means "approximately"):

$$
\text{chance of a collision} \approx \frac{\text{pairs}}{N} = \frac{n(n-1)}{2N}
$$

**Why only approximately?** If two different pairs both match in the same run, the sum counts that run twice. So the shortcut is never below the true chance. When the result is small, such double matches are rare and the estimate is close.

Check it on a tiny case with $N = 100$ and $n = 4$:

- Shortcut: $6/100 = 0.060$.
- Exact: each new pick must avoid all earlier values, so the chance of no repeat is $0.99 \times 0.98 \times 0.97 \approx 0.941$. The chance of a repeat is therefore about $0.059$.

This is why it is called the **birthday** bound. With 365 possible birthdays, only 23 people are needed for a better-than-even chance that two share one. Those 23 people form 253 pairs.

#### Step 3: Worked example on the broken snippet

**Part A. What is the collision chance after 10,000 callbacks?**

1. $N = 2^{32} = 4{,}294{,}967{,}296$. *Why: 4 bytes are 32 bits.*
2. $\text{pairs} = \dfrac{10{,}000 \times 9{,}999}{2} = 49{,}995{,}000$. *Why: any two events could collide.*
3. $\text{chance} \approx \dfrac{49{,}995{,}000}{4{,}294{,}967{,}296} \approx 0.0116$. *Why: each pair contributes $1/N$.*
4. The result, about 1.2%, is small, so the shortcut is trustworthy here.

**Part B. What is the largest $n$ that keeps the chance at or below one in a million?**

Call the limit $L$. Here $L = 0.000001 = 10^{-6}$.

1. Write the requirement: $\dfrac{n(n-1)}{2N} \le L$ (≤ means "at most").
2. Rearrange: $n(n-1) \le 2LN$. *Why: this leaves only the unknown on the left.*
3. Since $n(n-1)$ is close to $n \times n$, a good first guess is the **square root**, the number that gives $2LN$ when multiplied by itself: $n \approx \sqrt{2LN}$.
4. $2LN \approx 8{,}590$, and $\sqrt{8{,}590} \approx 92.7$.
5. Test whole numbers against $\text{pairs} \le LN \approx 4{,}295$. *Why: step 3 was only a first guess.*

| $n$ | Pairs | At most 4,295? |
| --- | --- | --- |
| 92 | 4,186 | Yes |
| 93 | 4,278 | Yes |
| 94 | 4,371 | No |

The answer is **93 callbacks**. A space of 4.3 billion values supports only 93 picks at this limit.

#### Step 4: Repair the design

Suppose the service must hold 1,000,000 callbacks with collision chance at most $10^{-6}$.

1. Rearrange the same shortcut for $N$: $N \ge \text{pairs} / L$ (≥ means "at least").
2. $\text{pairs} \approx 5 \times 10^{11}$, so $N \ge 5 \times 10^{17}$.
3. $2^{58} \approx 2.9 \times 10^{17}$ is too small, while $2^{59} \approx 5.8 \times 10^{17}$ is enough. You need 59 bits.
4. Round up to whole bytes: **8 bytes** (64 bits).

```python
def save_event(raw_body):
    event_id = random_bytes(8)        # N = 2^64
    if event_id in events:            # still check
        raise RuntimeError("duplicate event ID; refusing to overwrite")
    events[event_id] = raw_body
    return event_id
```

The larger $N$ makes a collision rare. The check makes it **fail closed** if it happens anyway. If several servers share one store, the store itself must reject a duplicate as part of the save, so that two servers cannot both pass the check first.

---

### Faded Example

A service gives each upload ticket a random **3-byte** ID. Complete each step before opening its answer.

> [!question] Faded Step 1: Size and pairs  
> The service has issued 1,000 tickets. What are $N$ and the number of pairs?

> [!check]- Answer & Why  
> $N = 2^{24} = 16{,}777{,}216$, because 3 bytes are 24 bits.
>
> $\text{pairs} = 1{,}000 \times 999 / 2 = 499{,}500$, because a collision can occur between any two tickets.

> [!question] Faded Step 2: Chance  
> Estimate the collision chance. Is the shortcut trustworthy here?

> [!check]- Answer & Why  
> $499{,}500 / 16{,}777{,}216 \approx 0.030$, about 3%.
>
> It is trustworthy because the result is small. Notice that 1,000 tickets use under 0.01% of the IDs, yet the collision chance is 3%.

> [!question] Faded Step 3: Solve for the limit  
> What is the largest $n$ that keeps the chance at or below 0.001?

> [!check]- Answer & Why  
> $2LN = 2 \times 0.001 \times 16{,}777{,}216 \approx 33{,}554$, and its square root is about 183.2.
>
> Test against $LN \approx 16{,}777$:
>
> - $n = 183$ gives 16,653 pairs, which passes.
> - $n = 184$ gives 16,836 pairs, which fails.
>
> The answer is **183**. Testing the neighbours confirms that you have the largest passing whole number.

---

### Boundary Conditions & Failure Modes

#### The result is not small

For 100,000 picks with 4-byte IDs, the shortcut gives $4{,}999{,}950{,}000 / 2^{32} \approx 1.16$. A chance cannot exceed 1. The result means "far too many picks", not "116%".

As a working rule, treat the number as a close estimate up to about 0.1. Above that, read it as a warning that the overestimate is becoming large.

#### The picks are not equally likely

If a 4-byte ID always begins with two zero bytes, only 16 bits vary. The real $N$ is $2^{16} = 65{,}536$. Count the values that can actually occur, not the width of the field. If some values are favoured over others, collisions become more likely than the formula says.

The same care applies to text: 8 hexadecimal characters describe 4 bytes, so they give $2^{32}$ values, not $2^{64}$.

#### The values are not random picks

IDs handed out in order (1, 2, 3, …) do not repeat until the numbering wraps around, as in clock arithmetic. The birthday formula does not describe them.

#### Picks are split across machines

$n$ means **all picks that must be different from one another**. Suppose 10 servers each store 10,000 events in one shared table with 4-byte IDs. Then $n = 100{,}000$, not 10,000. Pairs that span two servers count too.

#### The question is about one particular value

| Question | Approximate chance when small | Becomes substantial when $n$ is around |
| --- | --- | --- |
| Does any pick equal **one chosen value**? | $n/N$ | $N$ |
| Do **any two picks** equal each other? | $n(n-1)/2N$ | $\sqrt{N}$ |

This connects to brute-force cost. Finding one particular $b$-bit value takes work on the scale of $2^b$. A repeat among random values becomes likely on the scale of $2^{b/2}$, so **halve the bits**. For 32 bits, that is $2^{16}$, not $2^{32}$.

A repeat is only **guaranteed** at $N+1$ picks. It becomes **likely** far earlier.

---

### Exit Check (Unassisted Problem & Transfer)

Work both without looking back. A calculator for ordinary arithmetic is fine.

> [!question] Unassisted Problem  
> A system issues random **6-byte** ticket numbers.
>
> 1. Estimate the collision chance after 2,000,000 tickets.
> 2. Find the largest $n$ that keeps the chance at or below 1 in 10,000.
> 3. Find the smallest whole number of bytes that keeps 2,000,000 tickets at or below 1 in a million.

> [!check]- Answer & Why  
> **1.** $N = 2^{48} \approx 2.81 \times 10^{14}$. There are about $2.0 \times 10^{12}$ pairs. The chance is about $0.0071$, or 0.71%. It is small, so the estimate is sound.
>
> **2.** $\sqrt{2LN} = \sqrt{2 \times 0.0001 \times 2^{48}} \approx 237{,}266$. An answer of about 237,000 shows the right method. Testing neighbouring whole numbers gives exactly 237,266.
>
> **3.** $N \ge 2.0 \times 10^{12} / 10^{-6} = 2.0 \times 10^{18}$. Since $2^{60} \approx 1.15 \times 10^{18}$ is too small and $2^{61} \approx 2.3 \times 10^{18}$ is enough, you need 61 bits. That rounds up to **8 bytes**.

> [!question] Transfer: Review a colleague's claim  
> A service names each uploaded file with 10 random hexadecimal characters:
>
> 
>
```python
name = random_hex_chars(10)
storage[name] = file_bytes
```
>
> There are 20 servers sharing one storage area. Each saves 5,000 files per day, and files are never deleted. The requirement: over 30 days, the chance of any two files getting the same name must be at most 1 in 1,000.
>
> Your colleague says: "We will use only about 0.0003% of the names, so we are safe."
>
> Judge the claim, and propose a repair.

> [!check]- Answer & Why  
> **The claim is wrong.**
>
> - $n = 20 \times 5{,}000 \times 30 = 3{,}000{,}000$, counting all servers together.
> - Each hex character carries 4 bits, so $N = 2^{40} \approx 1.1 \times 10^{12}$.
> - $\text{pairs} \approx 4.5 \times 10^{12}$.
> - $\text{pairs} / N \approx 4.1$.
>
> A value above 1 means the shortcut has left its accurate range. A collision is close to certain (an exact-style calculation gives about 98%).
>
> **Why the colleague was misled:** 0.0003% is roughly the fraction of names occupied at the end. That is about the risk for **one** new file at that point. The requirement covers all 3,000,000 files and every pair among them.
>
> **Repair:**
>
> - You need $N \ge 4.5 \times 10^{12} / 0.001 = 4.5 \times 10^{15}$.
> - $2^{52}$ (13 hex characters) only barely meets this. Using **16 characters** (64 bits) leaves room for growth.
> - Also reject an existing name as part of the save, so that a collision raises an error instead of destroying a file.

---

### Retention Anchors

**Decision triggers**

- "Random ID" plus "must be unique" means **count pairs**.
- "How big should this field be?" means you need both the lifetime number of picks and the acceptable chance.

**Invariants** (for equally likely picks that do not affect one another)

- $\text{pairs} = n(n-1)/2$
- Small collision chance $\approx \text{pairs}/N$
- Largest $n$ under limit $L$: start at $\sqrt{2LN}$, then test whole numbers.
- Repeats become likely around $\sqrt{N}$, which is $2^{b/2}$ for $b$ bits.

**Common error traps**

| Trap | Correction |
| --- | --- |
| "Repeats need roughly $N$ picks." | They become likely around $\sqrt{N}$. |
| Using $n/N$ | That answers the question about one chosen value. |
| Counting picks per server | Count every pick that shares the space. |
| Counting characters as bytes | Work out how many bits actually vary. |
| Reporting a chance above 1 | The shortcut is outside its accurate range. |
| "The chance is tiny, so overwriting is fine." | Still reject duplicates and fail closed. |
