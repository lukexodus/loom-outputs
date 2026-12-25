## Analyzers: Deciding What Counts as a Term

### Advance Organizer

**Where you are.** You are starting to build lexical retrieval (retrieval by shared terms) from the ground up. This unit settles what a "term" is, before any ranking happens.

**Refreshers.**

- An **inverted index** maps each term to a posting list, which is the list of chunk IDs containing that term.
- In the **exact-ID miss**, dense retrieval treated look-alike identifiers such as `ERR_TLS_0042` and `ERR_TLS_0043` as nearly the same thing.

**The problem.** Lexical retrieval can tell those two codes apart, but only if each code survives as a distinct term. Dense vectors do not replace this exact string matching, and exact matching can be broken by one careless line of text splitting.

An **analyzer** is the function that turns raw text into the terms an index stores and looks up. It does two jobs:

1. **Tokenizing:** cutting text into pieces. This search tokenizer is separate from a language model's tokenizer.
2. **Normalizing:** rewriting pieces so that different spellings become the same term.

> [!question] Entry Prediction  
> Two chunks are indexed:
>
> - D1: `Upgrade the gateway to v2.14.1 to fix ERR_TLS_0042.`
> - D4: `ERR_TLS_0043 means the certificate expired.`
>
> The query is `ERR_TLS_0042`, and a chunk is returned if it contains **any** query term (OR). Which chunks come back under each analyzer?
>
> - **A:** lowercase everything, keep only runs of letters and digits.
> - **B:** cut only at spaces, change nothing else.

> [!check]- Answer & Why  
> **A returns D1 and D4.** The query becomes `err`, `tls`, `0042`. D4 shares `err` and `tls`, so the wrong error code comes back.
>
> **B returns nothing.** D1 stored `ERR_TLS_0042.` with the sentence's period attached. The query has no period, so the two strings differ.
>
> A cut too much. B cleaned too little.

### Concrete-to-Abstract Model

#### Grounded case

Add three more chunks to the two above:

- D2: `v2.14.10 release: step 1, raise max retries.`
- D3: `Call get_users() to list accounts.`
- D5: `Call get_user() to fetch one account.`

Now require **every** query term to be present (AND):

| Query | Cut at spaces only | Keep only letter and digit runs | What you want |
| --- | --- | --- | --- |
| `ERR_TLS_0042` | nothing (miss) | D1 | D1 |
| `v2.14.1` | D1 | D1 **and D2** (false match) | D1 |
| `get_users` | nothing (miss) | D3 | D3 |

D2 is a false match because `v2.14.1` was shattered into `v2`, `14`, `1`. D2 contains `v2` and `14` from its version number and a stray `1` from "step 1". AND did not save you.

#### The three kinds of normalization

| Kind | What it does | Helps | Can hurt |
| --- | --- | --- | --- |
| **Case** | `ERR` → `err` | Users type in any case | Merges names that differ only by case |
| **Punctuation** | `0042.` → `0042` | Removes sentence marks | Destroys symbols that carry meaning |
| **Stemming** (trimming word endings) | `retries`, `retry` → `retri` in the widely used Porter stemmer | Word forms find each other | Different names collapse into one |

**Identifier-preserving tokenization** means that a code, version string, or function name stays together as one term. Punctuation *inside* it is kept, and punctuation *around* it is dropped.

#### Structure

```mermaid
flowchart TD
    A["Offline: chunk text<br/>'fix ERR_TLS_0042.'"] --> B["Index-side analyzer"]
    E["Online: query<br/>'ERR_TLS_0042'"] --> F["Query-side analyzer"]
    R["One shared set of rules:<br/>where to cut, case, stemming"] -.-> B
    R -.-> F
    B -->|"stores err_tls_0042"| D[("Inverted index<br/>term → chunk IDs")]
    F -->|"looks up err_tls_0042"| D
    D --> G["Match: D1"]
```

#### Invariant

**Use the same analyzer at index time and query time.** The index never compares meanings or original text. It only checks whether two term strings are exactly equal.

Stated precisely: every term the query side produces from a string must also be produced by the index side from that same string. Calling one function on both sides is the simplest way to guarantee this.

To predict any match:

1. Write the terms the index side produces from the chunk.
2. Write the terms the query side produces from the query.
3. Compare the strings character by character.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: design an analyzer for this corpus

**Step 1. List the identifier shapes in the corpus.** You see underscores (`ERR_TLS_0042`, `get_users`) and dots (`v2.14.1`). Hyphens are common in ticket IDs, so include them too. *Why first:* you cannot protect a shape you have not listed.

**Step 2. Write match and no-match pairs before any code.** `v2.14.1` must find D1 and must not find D2. `get_user` must find D5 and must not find D3. *Why:* this gives you a pass or fail test for every later change.

**Step 3. Choose the cutting pattern.** A **regular expression** is a compact pattern that describes which runs of characters to pick out.

```
[a-z0-9]+ (?: [._-] [a-z0-9]+ )*
```

(Spaces are added here for reading.) It means: take letters or digits, then any number of "one joiner (`.`, `_`, `-`) followed by more letters or digits". *Why:* a joiner counts only when something follows it, so the final period in `ERR_TLS_0042.` is left out.

**Step 4. Normalize with a guard.** Lowercase everything. Stem only tokens made purely of letters. *Why:* this protects anything containing digits or joiners.

**Step 5. Store the pieces too, on the index side only.** Index `get_users` as the whole name **plus** `get` and `user`. *Why:* someone typing `get users` can still find it, while someone typing `get_users` asks for the whole name only.

**Step 6. Run it.**

```python
import re

TOKEN = re.compile(r"[a-z0-9]+(?:[._-][a-z0-9]+)*")
SEP = re.compile(r"[._-]")

def norm(token):
    # Toy stemmer for teaching: drops a final "s" from letter-only words
    if token.isalpha() and len(token) > 3 and token.endswith("s"):
        return token[:-1]
    return token

def tokenize(text):
    return TOKEN.findall(text.lower())

def analyze_query(text):
    return [norm(t) for t in tokenize(text)]

def analyze_index(text):
    terms = []
    for token in tokenize(text):
        terms.append(norm(token))            # the whole
        pieces = SEP.split(token)
        if len(pieces) > 1:                  # compound tokens only
            terms.extend(norm(p) for p in pieces)
    return terms

def build_index(chunks):                     # {chunk_id: text}
    index = {}
    for chunk_id, text in chunks.items():
        for term in analyze_index(text):
            index.setdefault(term, set()).add(chunk_id)
    return index

def search(index, query):                    # AND over query terms
    postings = [index.get(t, set()) for t in analyze_query(query)]
    return set.intersection(*postings) if postings else set()
```

**Trace the results:**

| Query | Query terms | Result | Why |
| --- | --- | --- | --- |
| `ERR_TLS_0042` | `err_tls_0042` | D1 | D4 stored `err_tls_0043` |
| `v2.14.1` | `v2.14.1` | D1 | D2 stored `v2.14.10` |
| `get_user()` | `get_user` | D5 | D3 stored `get_users` |
| `get users` | `get`, `user` | D3, D5 | Both stored these pieces |
| `tls` | `tls` | D1, D4 | A broad query gets a broad answer |

#### Faded step: file paths

Two new chunks arrive:

- D6: `Token refresh lives in src/auth/token.py.`
- D7: `Copy src and auth folders, then edit token.py.`

> [!question] Fill the three blanks  
> Right now `/` cuts the path apart, so the query `src/auth/token.py` also matches D7. Make the full path one term, while the query `token.py` still finds D6.
>
> 
>
```python
TOKEN = re.compile(r"[a-z0-9]+(?:[____][a-z0-9]+)*")
SEP = re.compile(r"[____]")

def analyze_index(text):
    terms = []
    for token in tokenize(text):
        terms.append(norm(token))
        pieces = SEP.split(token)
        if len(pieces) > 1:
            terms.extend(norm(p) for p in pieces)
        segments = ____          # parts between slashes
        if len(segments) > 1:
            terms.extend(norm(s) for s in segments)
    return terms
```

> [!check]- Answer & Why  
> The blanks are `._/-`, `._/-`, and `token.split("/")`.
>
> - Adding `/` to `TOKEN` keeps `src/auth/token.py` whole, so D7 no longer matches the full-path query.
> - `SEP` yields the smallest pieces: `src`, `auth`, `token`, `py`.
> - The slash split yields the middle level, including `token.py`. Without it, the query `token.py` would find nothing in D6, because D6 would hold `token` and `py` but never `token.py`.
>
> The query `token.py` now returns D6 and D7, which is correct because both mention that file. You must **rebuild the index** after this change.

#### Misconception repair

**"BM25 will match identifiers correctly however the text is tokenized."**  
False. BM25, the ranking formula this chapter is building toward, works only with the terms the analyzer hands it. It never sees the original characters. A shattered ID gets ranked on its fragments. An ID stored with a stray period has no matching term at all. A ranking formula cannot repair either one.

**"Aggressive stemming always helps."**  
False. Delete the `token.isalpha() and` guard from `norm`. Now `get_users` becomes `get_user`, and a search for one function also returns the other. Real stemmers can merge ordinary words too: Porter reduces both `university` and `universe` to `univers`.

The guard is not complete protection. It still turns the product name `Windows` into `window`, so letter-only names may need a do-not-stem list. Judge stemming by comparing Recall@k and inspecting false matches on your own queries, changing only the stemmer between runs.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Your team upgrades from "letter and digit runs only" to the identifier-preserving analyzer. The query service is deployed, but the old index is left in place. Ordinary word searches mostly work, yet `ERR_TLS_0042` now returns nothing. Why, and what prevents a repeat?

> [!check]- Answer & Why  
> The old index holds `err`, `tls`, and `0042`. The new query side looks up `err_tls_0042`, which has no posting list. Plain words are often unchanged by the upgrade, so the failure is easy to miss.
>
> The index is a **derived copy** of the chunks, produced by a particular analyzer. Changing the analyzer makes that copy stale even though no document changed. Rebuild the index, save an analyzer version with it, and refuse to query when the versions differ.

> [!question] 2. Apply it somewhere new  
> A hiring tool indexes résumés:
>
> - E1: `Senior C++ developer.`
> - E2: `Senior C# developer.`
> - E3: `Embedded C developer.`
>
> Using the worked-example analyzer, the query `C#` returns all three. Diagnose the stage at fault, then fix it without breaking `ERR_TLS_0042`.

> [!check]- Answer & Why  
> **The analyzer is at fault.** The pattern drops `+` and `#`, so all three languages become the term `c`. Ranking cannot recover a distinction that was erased before indexing.
>
> List the special names ahead of the general pattern:
>
> 
>
```python
TOKEN = re.compile(r"c\+\+|c#|[a-z0-9]+(?:[._-][a-z0-9]+)*")
```
>
> Now `C++` finds E1, `C#` finds E2, and `C` finds E3. The general branch is unchanged, so `ERR_TLS_0042` still stays whole. Rebuild the index and rerun all your match and no-match pairs.
>
> Simply allowing any `+` or `#` everywhere would be riskier, because it also changes how unrelated text is cut. The cost of the short list is that you have to maintain it.

### Retention Anchors

**Core primitives**

- **Analyzer:** tokenizing plus normalizing, which turns text into terms.
- **Normalization:** case, punctuation, and stemming.
- **Identifier-preserving tokenization:** keep the whole identifier, and optionally add its pieces at index time.

**Causal edges**

- Cutting too much → unrelated chunks share fragments → false matches.
- Cleaning too little → attached punctuation or different case → misses.
- Aggressive stemming → distinct names become one term → false matches.
- Index and query rules drift apart → looked-up term was never stored → silent misses.

**Boundary conditions**

- The pattern here handles only unaccented English letters and digits. Other languages and symbol-heavy names need their own rules and tests.
- `getUserById` becomes `getuserbyid`, so the query `get user by id` will miss it unless you split at capital letters before lowercasing.
- Search engine libraries have their own default splitting rules. Test them with your identifiers.
- Never pass tenant IDs or access-control values through this analyzer. Compare them exactly: splitting a tenant ID such as `acme-eu` into pieces could let it match tenant `acme` and leak restricted text.
