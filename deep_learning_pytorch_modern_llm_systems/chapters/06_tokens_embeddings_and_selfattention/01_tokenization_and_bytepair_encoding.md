## Tokenization and Byte-Pair Encoding

### Advance Organizer

**Where you are.** This is the first unit of the chapter on tokens, embeddings, and self-attention. So far your models have taken numbers as input. Text is not yet numbers in a form we can choose and control, and this unit builds that conversion.

**What you need from earlier.**

- **Python functions:** a function takes arguments and returns a value, and `assert` stops the program if a claim is false.
- **Bytes:** a byte is 8 bits, so it holds one of 256 values, 0 through 255.

**The problem.** We need to turn any string into a list of whole numbers, and turn that list back into exactly the same string. Each piece of text that gets one number is called a **token**. The question is how big a piece should be.

| Piece size | How many different pieces? | Length of the number list | Main problem |
| --- | --- | --- | --- |
| Whole words | Huge, and new words keep appearing | Short | A new word has no number |
| Single bytes | Only 256 | Long | Common patterns are spelled out every time |
| Learned chunks (this unit) | You choose | In between | Unfamiliar text breaks into small chunks |

**Byte-pair encoding (BPE)** builds the learned chunks. It starts from single bytes and repeatedly glues together the adjacent pair that occurs most often.

> [!question] Entry Prediction  
> A tokenizer learns from the text `low low lower slow` by gluing the most frequent neighboring pair, three times in a row. Commit to answers before reading on.
>
> 1. How many tokens will the word `lower` take: 1, 3, or 5?
> 2. Can a single token contain a space?

> [!check]- Answer & Why
>
> 1. **Three:** `low`, `e`, `r`. The letters `l o w` occur four times, so they get glued. The ending `e r` occurs only once, so three merges never reach it.
> 2. **Yes.** A space is just another byte (value 32). If it often follows `low`, the two get glued like any other pair.

### Concrete-to-Abstract Model

#### Step 1: Text is already bytes

**UTF-8** is the standard rule for writing each text character as 1 to 4 bytes. In Python, `"low".encode("utf-8")` gives those bytes.

| Text | Bytes (as numbers) | Byte count |
| --- | --- | --- |
| `low` | 108, 111, 119 | 3 |
| `é` | 195, 169 | 2 |
| `🙂` | 240, 159, 153, 130 | 4 |

So every string, in any language, can already be written using only 256 different numbers.

#### Step 2: Vocabulary and token IDs

The **vocabulary** is the complete list of tokens a tokenizer knows. Each token's number is its **token ID**.

Our vocabulary starts with 256 entries, one per byte: ID 108 stands for `l`, ID 111 for `o`, and so on.

#### Step 3: One byte-pair merge

A **byte-pair merge** is a rule saying "wherever ID A is immediately followed by ID B, replace both with a new ID". The first new ID is 256, because 0 to 255 are taken.

Concrete case, using the rule (108, 111) → 256:

```text
before:  108 111 119      "l" "o" "w"
after:   256     119      "lo"    "w"
```

The name is "byte-pair", but after the first merge either side of a pair may itself be a merged chunk. Three merges build a small family tree:

```mermaid
flowchart TD
    B1["ID 108: l"] --> M1["ID 256: lo"]
    B2["ID 111: o"] --> M1
    M1 --> M2["ID 257: low"]
    B3["ID 119: w"] --> M2
    M2 --> M3["ID 258: low + space"]
    B4["ID 32: space"] --> M3
```

#### Step 4: The invariant

An **invariant** is something that stays true no matter how many steps you run. Here it is:

> Joining the bytes of all the tokens, in order, always gives the original bytes.

A merge never deletes or reorders text. It only changes where the boundaries between pieces fall. That is why decoding can recover the input exactly.

```mermaid
flowchart LR
    T["text"] -->|"UTF-8 encode"| B["bytes"]
    B -->|"apply merges in learned order"| I["token IDs"]
    I -->|"look up each ID's bytes and join"| B2["same bytes"]
    B2 -->|"UTF-8 decode"| T2["same text"]
```

### Worked → Faded Practice + Misconception Repair

#### Worked example: three merges by hand

A **corpus** is the text a tokenizer learns from. Ours is `low low lower slow`. Below, `␣` marks a space so you can see it.

The procedure for each merge is:

1. Count every neighboring pair.
2. Pick the pair with the highest count. On a tie, pick the one that appears first in the text.
3. Replace it everywhere with the next free ID.

The tie rule is a choice we make so that every run gives the same result.

**Start (18 tokens)**

```text
l o w ␣ l o w ␣ l o w e r ␣ s l o w
```

**Merge 1.** The top counts are `(l,o)` = 4 and `(o,w)` = 4. It is a tie, and `(l,o)` appears first. So `lo` becomes ID **256**.

```text
lo w ␣ lo w ␣ lo w e r ␣ s lo w          (14 tokens)
```

**Merge 2.** You must **recount**, because the old pairs `(l,o)` and `(o,w)` no longer exist. Now `(lo,w)` = 4 is the clear winner. So `low` becomes ID **257**.

```text
low ␣ low ␣ low e r ␣ s low               (10 tokens)
```

**Merge 3.** `(low,␣)` = 2 and `(␣,low)` = 2 tie, and `(low,␣)` appears first. So `low␣` becomes ID **258**.

```text
low␣ low␣ low e r ␣ s low                 (8 tokens)
[258, 258, 257, 101, 114, 32, 115, 257]
```

**What you produced:** an ordered list of three rules. That list, plus the 256 starting bytes, *is* the trained tokenizer.

#### Worked example: encoding a new word

To encode `slower`, do not count anything. Replay the learned rules in the order they were learned.

| After | Tokens | Why |
| --- | --- | --- |
| Start | `s l o w e r` | One token per byte |
| Rule 256 | `s lo w e r` | `l` is followed by `o` |
| Rule 257 | `s low e r` | `lo` is followed by `w` |
| Rule 258 | `s low e r` | No space follows `low` |

The result is `[115, 257, 101, 114]`. Order matters because rule 257 needs the `lo` that rule 256 creates.

#### Faded practice: your three merges

> [!question] Complete merges 2 and 3  
> Corpus: `hug hug hugs bug`
>
> Merge 1 is done for you. `(u,g)` occurs 4 times, so `ug` = ID 256:
>
> `h ug ␣ h ug ␣ h ug s ␣ b ug`
>
> Do merges 2 and 3. Write the counts, the winner, and the new token list each time. Then write the final IDs. Byte values: space = 32, b = 98, g = 103, h = 104, s = 115, u = 117.

> [!check]- Answer & Why  
> **Merge 2:** `(h,ug)` = 3 is the highest, so `hug` = 257.
>
> `hug ␣ hug ␣ hug s ␣ b ug`
>
> The `ug` inside `bug` stays as it is, because it follows `b`, not `h`.
>
> **Merge 3:** `(hug,␣)` = 2 ties with `(␣,hug)` = 2. `(hug,␣)` appears first, so `hug␣` = 258.
>
> `hug␣ hug␣ hug s ␣ b ug`
>
> **IDs:** `[258, 258, 257, 115, 32, 98, 256]`
>
> If you got a different merge 2, check that you recounted after merge 1. Pairs containing the new token did not exist before.

#### Worked code: learning the merges

Four Python tools appear here:

- A **list** is an ordered row of items.
- A **tuple** such as `(108, 111)` is a fixed pair.
- A **dictionary** maps a key to a value and remembers the order in which keys were added.
- `zip(ids, ids[1:])` lines a list up against itself shifted by one, which produces every neighboring pair.

```python
def count_pairs(ids):
    counts = {}
    for pair in zip(ids, ids[1:]):
        counts[pair] = counts.get(pair, 0) + 1   # .get gives 0 for a new pair
    return counts

def merge(ids, pair, new_id):
    out = []
    i = 0
    while i < len(ids):                          # repeat until we pass the end
        if i + 1 < len(ids) and (ids[i], ids[i + 1]) == pair:
            out.append(new_id)
            i += 2                               # both old tokens are used up
        else:
            out.append(ids[i])
            i += 1
    return out

def train(text, num_merges):
    ids = list(text.encode("utf-8"))
    merges = {}                                  # (left, right) -> new ID
    for k in range(num_merges):
        counts = count_pairs(ids)                # recount every round
        if not counts:                           # fewer than 2 tokens left
            break
        best = max(counts, key=counts.get)       # a tie goes to the first seen
        new_id = 256 + k
        ids = merge(ids, best, new_id)
        merges[best] = new_id
    return merges
```

These are the same three steps you did by hand: count, pick, replace.

#### Faded code: write encode and decode

> [!question] Fill the three blanks
>
> 
>
```python
def encode(text, merges):
    ids = list(text.encode("utf-8"))
    for pair, new_id in merges.items():    # training order
        ids = ________                     # blank 1
    return ids

def build_vocab(merges):                   # ID -> the bytes it stands for
    vocab = {i: bytes([i]) for i in range(256)}
    for (left, right), new_id in merges.items():
        vocab[new_id] = ________           # blank 2
    vocab[256 + len(merges)] = b"<|end|>"  # a special token, explained below
    return vocab

def decode(ids, merges):
    vocab = build_vocab(merges)
    data = b"".join(________)              # blank 3
    return data.decode("utf-8", errors="replace")
```
>
> `bytes([108])` is the single byte `l`. Adding two byte strings with `+` joins them, and `b"".join(...)` joins many.

> [!check]- Answer & Why  
> **Blank 1:** `merge(ids, pair, new_id)`. Encoding reuses the training rules in the same order, so later rules find the chunks they depend on.
>
> **Blank 2:** `vocab[left] + vocab[right]`. A merged token stands for its two parts written back to back. Both parts are already in `vocab`, because they were created earlier.
>
> **Blank 3:** `vocab[i] for i in ids`. Join all the bytes **first**, then turn them into text. One character such as `é` can be split across two tokens, and neither half is readable alone.
>
> `errors="replace"` prints a `�` mark instead of crashing when a hand-made or model-made ID list ends in the middle of a character.

#### The round-trip test

A **round trip** means encoding and then decoding, and checking that you get the input back.

```python
merges = train("low low lower slow", 3)

# Exact answers from the hand trace
assert merges == {(108, 111): 256, (256, 119): 257, (257, 32): 258}
assert encode("slower", merges) == [115, 257, 101, 114]

# Round trips, including text the tokenizer never saw
for text in ["low low lower slow", "lowest bow", "", "café 🙂"]:
    assert decode(encode(text, merges), merges) == text
```

You need both kinds of assert. An `encode` that applied **no merges at all** would still pass every round trip.

In PyTorch, the IDs become an integer tensor with one axis, the position in the sequence:

```python
import torch
ids = torch.tensor(encode("low low lower slow", merges), dtype=torch.long)
assert ids.shape == (8,)
```

#### Special tokens

A **special token** is an ID reserved for a marker that is not learned from text. A common one means "a document ends here".

Without it, two documents placed one after the other look like one continuous text. With three merges, the next free ID is 259:

```python
END_ID = 256 + len(merges)          # 259

def encode_documents(docs, merges):
    ids = []
    for doc in docs:
        ids += encode(doc, merges)
        ids.append(END_ID)          # added by our code, not by a merge
    return ids

assert encode_documents(["low", "slow"], merges) == [257, 259, 115, 257, 259]
assert END_ID not in encode("<|end|>", merges)
```

The second assert matters. If someone's text happens to contain the characters `<|end|>`, `encode` treats them as ordinary bytes. Only your program inserts the real marker.

The vocabulary size is therefore:

$$
V = 256 + M + S
$$

Here $M$ is the number of merges and $S$ the number of special tokens. Ours is $256 + 3 + 1 = 260$. GPT-2's is $256 + 50{,}000 + 1 = 50{,}257$.

#### Misconception repair

**Misconception 1: "One token is one word."**

It is false in both directions, and our tokenizer shows it:

| Text | Tokens | What it shows |
| --- | --- | --- |
| `lower` | `low`, `e`, `r` | One word can be several tokens |
| `low␣` | `low␣` | A token can include a space |
| `é` | byte 195, byte 169 | One character can be several tokens |

A token is whatever chunk the merge rules produce. Real tokenizers often add a step that splits text into word-like parts before merging, so their chunks look different from ours. GPT-2's tokens, for example, tend to carry the space at the **front**. Even then, one word need not be one token.

**Misconception 2: "Token IDs that are close in number have similar meanings."**

An ID records *when or where an entry was added*, like a ticket number in a queue. ID 101 is `e` and ID 102 is `f` only because of byte order. ID 256 meant `lo` in the first corpus and `ug` in the second.

Consequently, averaging or subtracting IDs tells you nothing. PyTorch will not even track gradients for an integer tensor. A model must treat each ID as a name, not as a quantity.

#### Boundary: unfamiliar text splits into more pieces

The same three-merge tokenizer gives very different results on different 7-byte strings:

| Input | Tokens | Bytes per token |
| --- | --- | --- |
| `low low` | 2 | 3.5 |
| `LOW LOW` | 7 | 1.0 |
| `hug bug` | 7 | 1.0 |

Capital `L` is a different byte from small `l`, so no rule matches `LOW`. Large real tokenizers know far more chunks, but the pattern remains: text unlike the training data usually needs many more tokens. It still round-trips correctly. The cost is length, not lost information.

### Exit Check (Production & Transfer)

Work these without scrolling up.

> [!question] 1. Explain the cause  
> Why does `decode(encode(t))` return `t` even when `t` looks nothing like the training corpus?

> [!check]- Answer & Why  
> Encoding starts from the UTF-8 bytes of `t`, and the 256 byte tokens cover every possible byte. So nothing is ever "unknown". Each merge swaps two tokens for one that stands for exactly their bytes joined in order. Decoding joins those bytes and so recovers the original sequence. Unfamiliar text only means that fewer rules apply.

> [!question] 2. Train and encode by hand  
> Corpus: `the then them`. Run three merges with the same tie rule. Then encode `then the`. Byte values: e = 101, h = 104, m = 109, n = 110, t = 116.

> [!check]- Answer & Why  
> **Merge 1:** `(t,h)` = 3 ties with `(h,e)` = 3. `(t,h)` appears first, so `th` = 256.
>
> **Merge 2:** `(th,e)` = 3, so `the` = 257. The list is now `the ␣ the n ␣ the m`.
>
> **Merge 3:** `(␣,the)` = 2, so `␣the` = 258.
>
> **Corpus IDs:** `[257, 258, 110, 258, 109]`
>
> **`then the`:** `[257, 110, 258]`, meaning `the`, `n`, `␣the`.
>
> Notice that `the` has ID 257 at the start of the text and ID 258 after a space. They are different byte sequences, so they are different tokens.

> [!question] 3. Find the bug  
> A teammate's `encode` applies the merge rules in **reverse** order. All round-trip tests pass. Why, and what test would catch it?

> [!check]- Answer & Why  
> Round trips pass because every merge preserves the bytes, whatever order you use. But in reverse order, the rules for `low␣` and `low` run before the chunks they need exist, so only `lo` ever forms. The output is valid but too long, and it does not match the IDs the tokenizer was trained to produce. Assert the exact IDs for a known string, such as `encode("slower", merges) == [115, 257, 101, 114]`. The buggy version returns `[115, 256, 119, 101, 114]`.

> [!question] 4. Transfer to a new situation  
> A tokenizer has 100,000 merges and 4 special tokens. You want to save 2,000,000 token IDs to disk. A 16-bit unsigned integer holds 0 to 65,535. Is it enough? If you use 4 bytes per ID, how large is the data?

> [!check]- Answer & Why  
> $V = 256 + 100{,}000 + 4 = 100{,}260$, so the largest ID is 100,259. That exceeds 65,535, so 16 bits are **not** enough, and larger IDs could not be stored correctly. With 4 bytes each, the data takes $2{,}000{,}000 \times 4 = 8{,}000{,}000$ bytes, about 8 MB.

> [!question] 5. Blank-file gate  
> Open an empty file. From memory, write `count_pairs`, `merge`, `train`, `encode`, and `decode`, plus one exact-ID assert and one round-trip assert. Run it.

> [!check]- Answer & Why  
> Compare with the code above. Your names may differ, but check four behaviors:
>
> - `train` recounts after every merge, because merging creates new pairs and destroys old ones.
> - `merge` advances by 2 after a match, so no token is used twice.
> - `encode` follows training order, because later rules depend on earlier chunks.
> - `decode` joins all bytes before converting to text, because a character can span tokens.
>
> If any of these failed, redo the gate tomorrow from an empty file.

### Retention Anchors

**Core primitives**

- **Token:** a chunk of bytes. **Token ID:** its number.
- **Vocabulary:** the full ID-to-bytes list, of size $256 + M + S$.
- **Byte-pair merge:** an adjacent pair becomes one new token.
- **Special token:** a reserved marker inserted by your program.

**Causal edges**

- Frequent pair → merged → that pattern takes fewer tokens.
- Later merges build on earlier ones → encoding must keep training order.
- Merges preserve bytes → round trips are exact.
- Round trips are exact even with some bugs → also test exact IDs.

**Boundary conditions**

- Unfamiliar text usually splits into many more tokens.
- A token need not be a word, or even a whole character.
- The size of an ID carries no meaning, and IDs from one tokenizer do not transfer to another.
- Pair counts can overlap: `aaa` contains `(a,a)` twice but allows only one replacement.

**Next unit:** Next-Token Prediction and the Bigram Baseline, which builds the first model that works on these IDs.
