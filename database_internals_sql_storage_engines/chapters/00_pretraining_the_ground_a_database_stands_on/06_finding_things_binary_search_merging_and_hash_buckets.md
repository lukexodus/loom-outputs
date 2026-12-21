## Finding Things: Binary Search, Merging and Hash Buckets

### Advance Organizer

**Goal:** by the end you can trace, step by step and with a count, three ways of finding or combining data. Binary search looks up a value in a sorted list. Merging combines two sorted lists into one. A hash function sends each value to a bucket. You will also be able to say which of these supports range queries ("everything from 10 to 20") and why.

**Refreshers on what you already know:**

- *Reading short pseudocode:* you step through the lines one at a time, tracking each variable's current value.
- *Whole-number arithmetic:* we will add, divide and take remainders.
- *Fractions and percentages:* "half" and "a quarter of what remains" are the key idea in binary search.

**New words, defined as we go:**

- A **key** is the value we look things up by. Here keys are whole numbers.
- A **probe** is one look at one entry.
- A **position** is an entry's place in a list, counted from 1.

**When this applies:** whenever data must be found, combined or grouped without looking at every entry. Later units use all three ideas inside database storage engines.

> [!question] Entry Prediction  
> Guess before reading. A wrong guess is useful, because it shows where your intuition and the mechanism differ.
>
> 1. A list holds 12 keys in sorted order. You repeatedly look at the *middle* entry and throw away the half that cannot contain your target. At most how many probes do you need? (A front-to-back scan needs up to 12.)
> 2. For a sorted list of 1,000 keys the answer is 10 probes at most. If the list doubles to 2,000 keys, how many probes at most?
> 3. A "hash table" files each key into a numbered bucket. Can it cheaply list every key between 10 and 20?

> [!check]- Answer & Why
>
> 1. **4 probes at most.** Each probe discards about half of the remaining candidates: 12 → 6 → 3 → 1 → 0. The worked example below traces it.
> 2. **11, not 20.** Doubling the data adds *one* more halving, because the first probe cuts 2,000 candidates down to 1,000, and you are back to the 10-probe problem. Steps grow by one each time the data doubles.
> 3. **No.** A hash function deliberately scatters neighbouring keys, so keys 10 to 20 sit in unrelated buckets. You must check every bucket. Details below.

### Conceptual Why + Worked Example

#### Why sorted order buys speed

Recall that a bag has no order, and that order is an explicit *extra* property. A **sorted list** is a bag plus one added promise: reading left to right, each key is greater than or equal to the one before.

That promise is the whole trick. If you probe position 6 and see 26, and your target is 34, the promise guarantees that everything at positions 1 to 6 is $\le 26$. So none of it can be 34, and you can discard it all with a single probe.

Our dozen keys for the whole unit:

| Position | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Key | 3 | 8 | 12 | 17 | 21 | 26 | 30 | 34 | 41 | 47 | 53 | 60 |

#### Binary search: the procedure

*Floor* means round down, so floor(6.5) = 6.

```plaintext
low ← 1
high ← n                       # n = number of keys
while low ≤ high:
    mid ← floor((low + high) / 2)
    if list[mid] = target: return mid
    if target < list[mid]: high ← mid − 1     # discard mid and everything right of it
    else:                  low  ← mid + 1     # discard mid and everything left of it
return "not found"
```

**Invariant (always true):** if the target is in the list, it is at a position from `low` to `high`. Each probe shrinks that window, and the invariant is why discarding is safe.

#### Worked example 1: search for 34 (present)

| Probe | low | high | mid | list[mid] | Comparison | Window after |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | 12 | 6 | 26 | 34 > 26, so the target is to the right | positions 7–12 (6 left) |
| 2 | 7 | 12 | 9 | 41 | 34 < 41, so the target is to the left | positions 7–8 (2 left) |
| 3 | 7 | 8 | 7 | 30 | 34 > 30, so go right | position 8 (1 left) |
| 4 | 8 | 8 | 8 | 34 | equal | **found at position 8** |

**Why it took 4:** the window sizes were 12, 6, 2, 1. A front-to-back scan would have needed 8 probes to reach position 8.

#### Worked example 2: search for 20 (absent)

| Probe | low | high | mid | list[mid] | Comparison | Window after |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | 12 | 6 | 26 | 20 < 26 | positions 1–5 |
| 2 | 1 | 5 | 3 | 12 | 20 > 12 | positions 4–5 |
| 3 | 4 | 5 | 4 | 17 | 20 > 17 | position 5 |
| 4 | 5 | 5 | 5 | 21 | 20 < 21 | empty: `low`=5 > `high`=4 |

The loop ends because `low > high`, and the answer is "not found" after 4 probes. Notice that `low` ended at 5, which holds 21, the first key that is $\ge 20$. This fact makes range queries possible, as shown at the end of this section.

#### How the step count grows

Each probe leaves at most half (rounded down) of the candidates. For 12 keys that gives 12 → 6 → 3 → 1 → 0, so 4 probes. The maximum is floor($\log_2 n$) + 1, where $\log_2 n$ asks "how many times can $n$ be halved?". You do not need the formula, only the pattern:

| Keys $n$ | Max probes (binary search) | Max probes (front-to-back scan) |
| --- | --- | --- |
| 12 | 4 | 12 |
| 1,000 | 10 | 1,000 |
| 2,000 | 11 | 2,000 |
| 1,000,000 | 20 | 1,000,000 |
| 2,000,000 | 21 | 2,000,000 |

Doubling the data adds one probe. This refutes the misconception that doubling the data doubles the steps. It holds for scans, not for binary search.

*Link to storage:* in a file on disk, each probe may land in a different block, so probes are random-access reads. Here we only count steps. Later units weigh random against sequential cost.

#### Merging two sorted lists

Merging combines two sorted lists into one sorted list. You never need to search, because each list's front entry is its smallest remaining one. Keep a finger on the front of each list, copy the smaller of the two fronts to the output, and advance that finger.

```plaintext
i ← 1;  j ← 1
while i ≤ length(A) and j ≤ length(B):
    if A[i] ≤ B[j]: output A[i]; i ← i + 1      # ties: take A's first, keep both
    else:           output B[j]; j ← j + 1
output whatever remains in A, then whatever remains in B
```

Ties keep both entries, because a bag may hold duplicates.

**Worked example 3:** A = [3, 12, 26, 41, 53], B = [8, 12, 30, 47].

| Step | Fronts (A vs B) | Output | Why |
| --- | --- | --- | --- |
| 1 | 3 vs 8 | 3 | smaller is A's |
| 2 | 12 vs 8 | 8 | smaller is B's |
| 3 | 12 vs 12 | 12 (from A) | tie, A first |
| 4 | 26 vs 12 | 12 (from B) | B's 12 is now smallest |
| 5 | 26 vs 30 | 26 | A's |
| 6 | 41 vs 30 | 30 | B's |
| 7 | 41 vs 47 | 41 | A's |
| 8 | 53 vs 47 | 47 | B's; B is now empty |
| — | (no comparison) | 53 | copy the rest of A |

The result is **3, 8, 12, 12, 26, 30, 41, 47, 53**: 9 entries, which is 5 + 4, using 8 comparisons. Every entry is output exactly once, so the work is at most (length of A) + (length of B). Each list is read once, front to back, which is *sequential* access.

#### Hash function into buckets

A **hash function** $h$ turns a key into a bucket number using a fixed recipe. Our toy recipe uses a **remainder** (written *mod*): $h(k) = k \bmod 5$ is the remainder after dividing $k$ by 5. For example, $47 = 9 \times 5 + 2$, so $47 \bmod 5 = 2$. There are 5 buckets, numbered 0 to 4. The recipe is *deterministic*: the same key always lands in the same bucket.

| Key | 3 | 8 | 12 | 17 | 21 | 26 | 30 | 34 | 41 | 47 | 53 | 60 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $k \bmod 5$ | 3 | 3 | 2 | 2 | 1 | 1 | 0 | 4 | 1 | 2 | 3 | 0 |

```mermaid
flowchart LR
  K["lookup key 47"] --> H["h(47) = 47 mod 5 = 2"]
  H --> B2
  subgraph Buckets
    B0["bucket 0: 30, 60"]
    B1["bucket 1: 21, 26, 41"]
    B2["bucket 2: 12, 17, 47"]
    B3["bucket 3: 3, 8, 53"]
    B4["bucket 4: 34"]
  end
```

**Lookup procedure:** compute the bucket, then compare the target against only that bucket's entries.

```plaintext
b ← h(target)
for each entry in bucket b:
    if entry = target: return found
return not found
```

**Worked example 4:**

- *Lookup 47:* $47 \bmod 5 = 2$. Bucket 2 holds 12, 17, 47, so 3 comparisons, found.
- *Lookup 34:* bucket 4 holds only 34, so 1 comparison.
- *Lookup 20:* $20 \bmod 5 = 0$. Bucket 0 holds 30, 60, so 2 comparisons, not found.

We still compare inside the bucket because of **collisions**: different keys (like 12, 17 and 47) can land in the same bucket, so landing in a bucket does not prove the key is there. With 12 keys in 5 buckets the average is $12 / 5 = 2.4$ entries per bucket. The lookup cost is the short bucket scan, not a scan of all 12.

#### Which one supports range queries?

**Range query:** all keys from 10 to 20, inclusive.

- **Sorted list:** from example 2, a failed or successful search ends with `low` at the first key $\ge$ the target. Searching for 10 takes 4 probes and ends at position 3 (key 12). Then read forward: 12 (in range), 17 (in range), 21 (too big, stop). Result: **12, 17**, using 4 probes plus 3 reads. The work depends on the answer size, not on all the data.
- **Hash buckets:** neighbouring keys such as 12 and 13 go to buckets 2 and 3, so nothing about "between 10 and 20" points at particular buckets. You must examine all 5 buckets and all 12 keys. The hash gives up key order to spread keys out.

This refutes the misconception that a hash table can efficiently return all keys between 10 and 20. Hashing is built for exact-match lookup, and order is the price.

### Faded Example

> [!question] Fill in the missing steps (use the dozen keys and buckets above)  
> **Part 1, binary search for 47.** Probe 1 is done for you.
>
| Probe | low | high | mid | list[mid] | Comparison | Window after |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | 12 | 6 | 26 | 47 > 26 | positions 7–12 |
| 2 | ? | ? | ? | ? | ? | ? |
| 3 | ? | ? | ? | ? | ? | ? |
| 4 | ? | ? | ? | ? | ? | ? |
>
> **Part 2, hash lookup of 41.** Compute $41 \bmod 5$, name the bucket, and count the comparisons made.
>
> **Part 3, merge C = [4, 10, 15] with D = [6, 10, 18, 20].** Steps 1–3 are given: 4 vs 6 → output 4 (C); 10 vs 6 → output 6 (D); 10 vs 10 → output 10 (from C, tie). Finish the trace, then state the final list and the total number of entries.

> [!check]- Answer & Why  
> **Part 1.**
>
| Probe | low | high | mid | list[mid] | Comparison | Window after |
| --- | --- | --- | --- | --- | --- | --- |
| 2 | 7 | 12 | 9 | 41 | 47 > 41 | positions 10–12 |
| 3 | 10 | 12 | 11 | 53 | 47 < 53 | positions 10–10 |
| 4 | 10 | 10 | 10 | 47 | equal | found at position 10 |
>
> 4 probes. The window sizes were 12, 6, 3, 1. Each probe discarded the probed entry and one whole side, which the sorted-order invariant makes safe.
>
> **Part 2.** $41 = 8 \times 5 + 1$, so $41 \bmod 5 = 1$. Bucket 1 holds 21, 26, 41, so **3 comparisons**, found. Collisions force the within-bucket scan.
>
> **Part 3.** Continue from the fronts C: 15, D: 10 (D's first 10 is still waiting):
>
> - 15 vs 10 → output 10 (from D)
> - 15 vs 18 → output 15 (from C); C is now empty
> - Copy the rest of D without comparing: 18, 20
>
> Final list: **4, 6, 10, 10, 15, 18, 20**: 7 entries, which is 3 + 4. There were 5 comparisons. Both 10s are kept because duplicates in a bag are never dropped by merging.

### Boundary Conditions & Failure Modes

| Technique | Breaks when | What goes wrong |
| --- | --- | --- |
| Binary search | The list is **not sorted** | The discard step is no longer safe. Example: searching for 8 in [26, 8, 30], the middle probe sees 8 and works, but searching for 26 probes 8 and wrongly discards position 1, so 26 is never found. |
| Binary search | You cannot jump to the middle | The method needs a direct probe at a computed position. Walking to the middle one entry at a time loses the saving. |
| Binary search | Entries are inserted often | Keeping the list sorted may mean shifting many entries to make room. |
| Merging | An input is **not sorted** | The "smaller front is the smallest remaining" argument fails, and the output is not sorted. |
| Hash lookup | **Collisions pile up** | Extreme case: with $h(k) = k \bmod 5$ and keys 10, 20, 30, 40, 50, 60, every key lands in bucket 0, and a lookup scans all 6, no better than a plain scan. A hash function must spread real keys evenly. |
| Hash lookup | You want a **range** or sorted output | Hashing destroys key order. Only exact-match lookup is cheap. |
| Hash lookup | Keys outgrow the buckets | The average bucket size is keys divided by buckets, so more keys in fixed buckets means longer scans. Hash tables generally add buckets as data grows. |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Exit Check: solve unaided  
> Use this sorted list of 10 keys (positions 1–10):
>
| Position | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Key | 5 | 9 | 14 | 20 | 25 | 31 | 38 | 44 | 52 | 57 |
>
> **A.** Trace binary search (`low`, `high`, `mid`, `list[mid]`) for **44**, then for **40**. How many probes does each take?
>
> **B.** Merge [5, 14, 25, 38] with [9, 14, 30]. Show each step's fronts, give the final list, and count the comparisons.
>
> **C.** Using $h(k) = k \bmod 4$ (4 buckets, numbered 0–3), place all 10 keys from the table into buckets. Then count the comparisons to look up 38 and 40. Finally, which structure would you use to list every key from 20 to 40, and why?

> [!check]- Answer & Why  
> **A.** For 44: probe 1 has `low`=1, `high`=10, `mid`=5, key 25, and 44 > 25, so `low`=6. Probe 2 has `mid`=floor(16/2)=8, key 44, equal. **2 probes**, found at position 8.
>
> For 40: probe 1 has `mid`=5, key 25, so `low`=6. Probe 2 has `mid`=8, key 44, and 40 < 44, so `high`=7. Probe 3 has `mid`=6, key 31, and 40 > 31, so `low`=7. Probe 4 has `mid`=7, key 38, and 40 > 38, so `low`=8. Now `low`=8 > `high`=7, so the answer is **not found after 4 probes**. The window sizes were 10, 3, 2, 1, 0, and `low` ends at the first key $\ge 40$ (44).
>
> **B.** Fronts and outputs:
>
> - 5 vs 9 → 5
> - 14 vs 9 → 9
> - 14 vs 14 → 14 (from the first list, tie)
> - 25 vs 14 → 14 (from the second list)
> - 25 vs 30 → 25
> - 38 vs 30 → 30; the second list is now empty
> - Copy 38 without a comparison.
>
> Final: **5, 9, 14, 14, 25, 30, 38**: 7 entries, which is 4 + 3. **6 comparisons**. The count never exceeds the total number of entries, because each comparison outputs one entry.
>
> **C.** Remainders mod 4: 5→1, 9→1, 14→2, 20→0, 25→1, 31→3, 38→2, 44→0, 52→0, 57→1. Buckets:
>
> - bucket 0: 20, 44, 52
> - bucket 1: 5, 9, 25, 57
> - bucket 2: 14, 38
> - bucket 3: 31
>
> That is $3 + 4 + 2 + 1 = 10$ entries. **Lookup 38:** $38 \bmod 4 = 2$, bucket 2 holds 14, 38, so 2 comparisons, found. **Lookup 40:** $40 \bmod 4 = 0$, bucket 0 holds 20, 44, 52, so 3 comparisons, not found.
>
> **Range 20–40:** use the **sorted list**. Binary search finds the first key $\ge 20$ (position 4, in 4 probes), then you read forward through 20, 25, 31, 38 and stop at 44. The matching keys 20, 25, 31, 38 sit in buckets 0, 1, 3 and 2, so with buckets you would have to check all four buckets and all 10 keys. Hashing destroys key order.

> [!question] Transfer: a new situation  
> A table of 3,000,000 sensor events is kept sorted by timestamp, which is a whole number. Task 1: find the single event with timestamp 1,700,000,042. Task 2: list all events with timestamps from 1,700,000,000 to 1,700,000,300. (a) At most how many probes does binary search need for Task 1? (Hint: $2^{21} = 2{,}097{,}152$ and $2^{22} = 4{,}194{,}304$.) (b) Explain how to do Task 2. (c) Someone proposes replacing the sorted list with a hash table keyed on timestamp. Which task gets worse, and which stays about the same?

> [!check]- Answer & Why  
> **(a)** Count the halvings: 3,000,000 is between $2^{21}$ and $2^{22}$, so floor($\log_2 3{,}000{,}000$) = 21 and the maximum is $21 + 1 = $ **22 probes**. A front-to-back scan could need 3,000,000.
>
> **(b)** Binary search for 1,700,000,000, or for the first timestamp above it if absent, which is where `low` ends. Then read forward, one entry after another, until a timestamp exceeds 1,700,000,300. The cost is about 22 probes plus one read per matching event.
>
> **(c)** **Task 2 gets worse**: hashing scatters nearby timestamps across unrelated buckets, so you must examine every bucket (all 3,000,000 entries) or hash every possible timestamp in the range, 301 lookups, which fails for non-integer or unbounded keys. **Task 1 stays about the same or improves**: one hash plus a short bucket scan is an exact-match lookup, which is what hashing does well.

### Retention Anchors

**Decision triggers**

- Need one exact key, with no ordering needs → **hash buckets** (compute bucket, scan the short bucket).
- Need a range, a sorted result, or "next larger key" → keep the data **sorted**, then binary search plus a forward read.
- Have two sorted lists and need one sorted list → **merge**: compare fronts, output the smaller, advance.

**Invariants to check against**

- Binary search: if the target exists, it lies in positions `low` to `high`. When `low > high`, the target is absent, and `low` is the first key larger than the target.
- Merge: every output entry is $\le$ everything still waiting in either list, and each entry is output exactly once, so work $\le$ (length of A) + (length of B).
- Hash: the same key always yields the same bucket, but one bucket can hold many keys.

**Counting rules**

- Doubling the data adds **one** probe to binary search (1,000 → 10, 2,000 → 11, 1,000,000 → 20, 2,000,000 → 21), not double.
- Average bucket size = keys ÷ buckets (12 ÷ 5 = 2.4).

**Common error traps**

- Running binary search on an unsorted list (the discard step silently loses the target).
- Forgetting to update `low` or `high` past `mid` (use `mid + 1` or `mid − 1`, otherwise the loop can repeat forever).
- Assuming a hash bucket match proves the key is present (collisions: compare inside the bucket).
- Expecting a hash table to return keys in order or in a range.
- Dropping duplicates during a merge, or using only strict "<" and losing a tied entry.
