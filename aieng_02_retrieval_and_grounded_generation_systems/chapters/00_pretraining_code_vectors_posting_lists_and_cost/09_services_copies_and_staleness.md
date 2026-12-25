## Services, Copies, and Staleness

### Advance Organizer

So far your scripts have loaded records, worked on them, and finished. A real document search system is usually several programs that stay running, ask each other for things, and keep their own copies of the data.

| You already have | This unit adds |
| --- | --- |
| Records you load and look up by ID | Which **copy** of a record a reader actually sees |
| Posting lists built from documents | What happens when documents change after the lists are built |
| Latency percentiles (p50, p95) | What you know, and don't know, when an answer never comes |

**Refresher (ch00.it02):** a JSON record loads into a Python dictionary, you look up records by ID, and you take the top-k by sorting with a tie-break.

> [!question] Entry Prediction  
> A shop's help desk has a document D7: "Return unopened items within 30 days." A search tool works from an index that is rebuilt every hour, on the hour.
>
> At 10:05 the owner changes "30" to "14" and saves the file. At 10:20 a customer searches for "return".
>
> Which number does the customer see? Which would you expect at 11:01? Commit to both answers.

> [!check]- Answer & Why  
> At 10:20 the customer sees **30**. The index was built at 10:00, before the edit, and saving the file did not touch the index.
>
> At 11:01 you would expect **14**, because the index was rebuilt at 11:00. That holds only if nothing else kept its own copy. You will soon see a case where the customer still gets 30.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: who asks whom

A **service** is a program that stays running and waits for other programs to ask it something. The program that asks is the **client**. In the help desk, the customer's app is the client and the search tool is the service.

- A **request** is the message the client sends: "search for *return*".
- A **response** is the message the service sends back: the matching text, or an error such as "no such record".
- A **timeout** is the longest the client is willing to wait. When that time passes with no response, the client stops waiting.

#### Concrete: where the fact lives

The number "30" is stored in three places.

1. **The file `docs.json`.** The owner edits this. The shop has agreed that whatever it says is correct, which makes it the **source of truth**.
2. **The search index.** It holds posting lists and, in this design, its own copy of each document's text. It is built from the file.
3. **A cache.** This is a store of recent responses, kept so that a repeated request can be answered without doing the work again. Here each saved entry may be used for 10 minutes.

The index and the cache are **derived copies**: their contents were made from something else, at some earlier moment.

#### Representational: the chain of copies

```mermaid
flowchart LR
    O["Owner"] -->|saves edit| S[("Source of truth<br/>docs.json")]
    S -->|rebuild every 60 min| I["Derived copy 1<br/>search index"]
    I -->|response saved on a miss| C["Derived copy 2<br/>cache, 10 min per entry"]
    Q["Request"] -->|1. looks here first| C
    C -.->|2. if no usable entry| I
```

Notice that no arrow goes from the request to the source. A customer's search never reads `docs.json`.

| Place | Changes when | Read by |
| --- | --- | --- |
| Source | The owner saves | The rebuild step |
| Index | A rebuild runs | A request that finds no usable cache entry |
| Cache | A response is saved, or an entry expires | Every request, first |

#### Abstract: three rules

1. **Reading:** a request sees the value in the copy it reads, which may differ from the value in the source.
2. **Updating:** a copy changes only when some step writes to it or throws its contents away.
3. **Silence:** a timeout tells the client that its waiting ended. It does not tell the client what the service did.

### First-Principles Mechanism & Misconceptions

#### Why copies exist, and why they lag

Without an index, every request would have to read all $N$ documents, and that work grows as $N$ grows. Building posting lists once and reusing them is much cheaper per request. A cache goes further and skips even the lookup.

The price is that a copy records the source **as it was when the copy was made**. Nothing about saving a file reaches out and changes other data built from it earlier. Someone has to write code that does that, and that code takes time to run.

#### Worked Example 1: trace a stale read

A value is **stale** when it differs from what the source says now. Count time in minutes, with rebuilds at minute 0 and minute 60.

| Min | Event | Source | Index | Cache | Why |
| --- | --- | --- | --- | --- | --- |
| 0 | Rebuild | 30 | 30 | empty | The rebuild copies what the source says now |
| 1 | Owner saves "14" | **14** | 30 | empty | A save writes to the source only |
| 59 | Ana asks, sees **30** | 14 | 30 | 30, saved at 59 | No cache entry, so read the index and save the response |
| 60 | Rebuild | 14 | **14** | 30, saved at 59 | The rebuild writes to the index, not the cache |
| 65 | Ben asks, sees **30** | 14 | 14 | 30, saved at 59 | The entry is 6 minutes old, under the 10-minute limit |
| 69 | Cara asks, sees **14** | 14 | 14 | 14, saved at 69 | The entry is 10 minutes old, so it has expired |

Here is the same trace as a script. To keep it short, a request asks for one document by ID instead of searching by word.

```python
source = {"D7": "return window: 30 days"}   # source of truth
index = {}                                   # derived copy 1
cache = {}                                   # derived copy 2
LIFETIME = 10                                # minutes an entry may be used

def rebuild_index():
    index.clear()
    index.update(source)                     # copy every record as it is NOW

def ask(doc_id, now):
    if doc_id in cache:
        text, saved_at = cache[doc_id]       # each entry is a pair
        if now - saved_at < LIFETIME:
            return text, "cache"
    text = index[doc_id]                     # reads the index, not the source
    cache[doc_id] = (text, now)
    return text, "index"

rebuild_index()                              # minute 0
source["D7"] = "return window: 14 days"      # minute 1
print(ask("D7", 59))    # ('return window: 30 days', 'index')
rebuild_index()                              # minute 60
print(ask("D7", 65))    # ('return window: 30 days', 'cache')
print(ask("D7", 69))    # ('return window: 14 days', 'index')
```

#### The staleness window

The **staleness window** is the stretch of time after the source changes during which a reader can still get the old value. Its worst case for this chain is:

$$
W_{\max} = R + B + L
$$

- $R$ is the time from the start of one rebuild to the start of the next.
- $B$ is how long a rebuild takes. Assume it reads the source when it starts, and the new index goes into use when it finishes.
- $L$ is the lifetime of a cache entry.

The delays add because of bad timing at each link. The edit lands just **after** a rebuild has read the source, so it waits almost $R$ for the next one, then $B$ for that one to finish. A request just before the new index is ready saves the old value, which then lives for another $L$.

In the worked example $R = 60$, $B = 0$ (treated as instant) and $L = 10$, so $W_{\max} = 70$ minutes. The actual window ran from minute 1 to minute 69, which is 68 minutes.

**Boundary conditions.** The formula is a limit only while its assumptions hold.

- If a rebuild fails or is skipped, the old index stays in use and the window keeps growing.
- If each read restarts an entry's 10-minute clock, a popular entry may never expire. The script above counts from when the entry was **saved**.
- A response already on the customer's screen is also a copy. It does not change when the source does.

#### Faded Example

> [!question] Complete the trace  
> Now $R = 15$, $B = 2$, $L = 5$. Rebuilds start at 9:00 and 9:15. The owner saves "14" (replacing "30") at 9:01. The cache is empty until a request arrives at 9:16.
>
> 1. When does the new index go into use?
> 2. What do requests at 9:16, 9:18 and 9:21 see?
> 3. What is $W_{\max}$, and does this trace stay within it?

> [!check]- Answer & Why
>
> 1. **9:17.** The 9:00 rebuild read the source before the edit, so the 9:15 rebuild is the first to pick it up, and it takes 2 minutes.
> 2. **9:16 sees 30:** the old index is still in use, and the response is cached. **9:18 sees 30:** the new index is ready, but the cache is read first and the entry is 2 minutes old. **9:21 sees 14:** the entry is 5 minutes old, so it has expired and the new index is read.
> 3. $15 + 2 + 5 = 22$ minutes. Old values were possible from 9:01 to 9:21, which is 20 minutes, so yes.

#### Misconception 1: "Updating the original updates every copy"

> [!question] Predict  
> In Worked Example 1, the owner is annoyed by stale answers. At minute 2 she empties the cache, right after her edit at minute 1. Will the next customer see 14?

> [!check]- Answer & Why  
> **No.** The next request finds no cache entry, reads the index, gets **30**, and saves 30 in the cache again. The index has not been rebuilt yet.
>
> **Refuted:** neither saving the source nor clearing one copy updates the rest of the chain.
>
> **Repair:** refresh copies in order, starting nearest the source. Rebuild the index first, *then* clear the cache:
>
> 
>
```python
rebuild_index()
cache.clear()
```
>
> Doing this right after each edit closes the gap for the next request in our one-step-at-a-time script. A system handling many requests at once still has a short delay while the rebuild runs.

#### When no answer comes

Suppose the owner's editing app is a client. It sends "set D7 to 14 days" to a service that manages the file, and waits 2 seconds. Nothing arrives. At least three different histories produce that same silence.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Service
    alt History A - request lost on the way
        C-xS: set D7 to 14 days
        Note over S: nothing changes
        Note over C: timeout
    else History B - response lost on the way back
        C->>S: set D7 to 14 days
        Note over S: D7 changes
        S--xC: done
        Note over C: timeout
    else History C - service is slow
        C->>S: set D7 to 14 days
        Note over C: timeout
        Note over S: D7 changes later
        S-->>C: done, but no longer awaited
    end
```

The client can only observe whether a response arrived in time. In A nothing happened, in B it already happened, and in C it had not happened yet but will. So the honest label for a timeout is **outcome unknown**.

A slow service can cause this even when nothing is broken. If the p95 latency is 2 seconds and the timeout is also 2 seconds, about 5 of every 100 requests will take longer than the client waits.

#### Misconception 2: "A request that timed out never happened"

> [!question] Predict  
> A client asks a service to **add** the sentence "Keep your receipt." to the end of D7. The service takes 3 seconds. The client times out at 2 seconds, assumes failure, and sends the request again. Both requests reach the service. How many times does the sentence appear?

> [!check]- Answer & Why  
> **Twice.** The client stopped waiting, but the service did not stop working. It carries out the first request and then the second.
>
> **Refuted:** a timeout does not cancel or undo anything by itself.
>
> **Repair:** give each intended change its own request ID, reuse that ID when resending, and have the service remember which IDs it has applied.

```python
applied = set()     # IDs of changes already made

def add_sentence(request_id, doc_id, sentence):
    if request_id in applied:
        return "already done"
    source[doc_id] = source[doc_id] + " " + sentence
    applied.add(request_id)
    return "done"
```

This sketch assumes requests are handled one at a time and that the program does not crash between the last two changes to its data.

#### Worked Example 2: handle a timed-out change

The request "set D7 to 14 days" has timed out.

| Step | Action | Why |
| --- | --- | --- |
| 1 | Record the outcome as **unknown** | Histories A, B and C look identical from the client |
| 2 | Read D7 from the **source** | A cache or index could show 30 even though the change succeeded |
| 3 | If it says 14, stop | The result you wanted is in place |
| 4 | If it says 30, resend with the same request ID | The request may be lost or still in progress, and the ID check stops it being applied twice |
| 5 | Check the source again, and report "unconfirmed" if you still cannot tell | Claiming success or failure without evidence misleads the user |

"Set D7 to 14" is less risky to repeat than "add a sentence", because doing it twice in a row gives the same text. It is still not always safe: if someone else changed D7 to "7 days" in between, a late resend would overwrite their change.

### Contrasting Cases

The same edit (30 becomes 14) behaves differently depending on **what each copy holds**. Assume no rebuild has run since the edit.

| Design | Where the request reads text | What the customer sees | Stale part |
| --- | --- | --- | --- |
| A. Index holds its own text | Index | 30 | Matching and text |
| B. Index holds only document IDs | Source, looked up by ID | 14 | Matching only |
| C. Design A plus a cache | Cache, then index | 30, possibly even after a rebuild | The whole saved response |
| **Non-example:** no index, no cache | Source, scanned on every request | 14 | No derived copy to lag |

Design B is easy to misread as "always fresh". If the owner adds the word "refund" to D7, a search for "refund" will not find it until a rebuild, because the posting list for that word has not changed.

The non-example avoids stale copies but pays for it by scanning every document on each request.

Three endings to a request also need to be kept apart:

| What the client gets | What it knows |
| --- | --- |
| "done" | The service reports it made the change |
| "error: no document D99" | The service received the request and answered it |
| Nothing before the timeout | Only that no answer arrived in time |

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Explain why an index rebuilt every hour, with a 10-minute cache in front of it, can serve an old value for **more** than an hour.

> [!check]- Answer & Why  
> An edit made just after a rebuild waits almost a full hour for the next one. A request just before that rebuild reads the old index and caches the result, which can be served for up to 10 more minutes. The delays add, giving 70 minutes plus however long the rebuild takes. The cache copied from a copy.

> [!question] 2. Discrimination  
> Classify each as **stale read**, **unknown outcome**, or **neither**.
>
> - (a) The source says 14, and a search returns 30.
> - (b) A client waits 2 seconds for a save and gets nothing.
> - (c) The service replies "error: no document D99", and the source has no D99.
> - (d) The owner has typed 14 but not saved, and a search returns 30.

> [!check]- Answer & Why
>
> - (a) **Stale read:** the value returned differs from the source now.
> - (b) **Unknown outcome:** the save may have happened, may happen later, or may never happen.
> - (c) **Neither:** this is an answer, and it matches the source. If the service had checked only an old copy, "no document" could itself be stale.
> - (d) **Neither:** the source file still says 30. An unsaved edit has not changed it.

> [!question] 3. Novel transfer  
> A school keeps room assignments in one master file. A website is rebuilt from it every night at 00:00, taking 30 minutes. A phone app keeps each page it downloads from the website for 6 hours.
>
> - (a) What is the worst-case staleness window?
> - (b) At 00:10 an administrator's request to move a class from Room 2 to Room 5 times out. What should she do?
> - (c) The school wants a window of at most 8 hours, keeping the 30-minute build and 6-hour cache. How often must rebuilds start?

> [!check]- Answer & Why
>
> - (a) $24 + 0.5 + 6 = 30.5$ hours. The master file is the source, the website is derived copy 1, and the app's saved page is derived copy 2.
> - (b) Treat the outcome as unknown and read the **master file**, not the website or app. If it still says Room 2, resend in a way that is safe to repeat and check again. The website cannot confirm anything yet, since its 00:00 build read the file before her request.
> - (c) Rearrange $8 = R + 0.5 + 6$ to get $R = 1.5$. Rebuilds must start at least every 1.5 hours.

> [!question] 4. Spiral link to ch00.it02  
> A copy was made when ratings were A = 4.8, B = 4.5, C = 4.5. The source then changed A to 4.0. A program picks the top 2 (highest rating first, ties by ID in alphabetical order) using the **copy**, then prints each one's rating from the **source**.
>
> What does it print? What should the result be?

> [!check]- Answer & Why  
> It prints **A 4.0, then B 4.5**. The copy chose and ordered A and B using old ratings, while the printed numbers are current. The list looks wrongly sorted even though the sorting code is correct.
>
> Using the source throughout gives **B 4.5, then C 4.5**: B and C tie, and the ID breaks the tie. When output looks impossible, trace which copy each step read.

### Retention Anchors

**Primitives**

- **Request, response, timeout:** ask, answer, and the limit on waiting.
- **Source of truth:** the place agreed to be correct.
- **Derived copy:** an index or cache made from the source, or from another copy, at an earlier time.
- **Staleness window:** how long after a change the old value can still be read.

**Causal edges**

- Source changes → copies stay as they were → until something rewrites or discards them.
- Copies built from copies → worst-case delays add ($R + B + L$ for this chain).
- No response in time → outcome unknown → check the source, and resend only in a way that is safe to repeat.

**Refuted**

- ~~Updating the original updates every copy.~~ Each copy needs its own refresh, in order from the source outward.
- ~~A timed-out request never happened.~~ It may be done, still running, or lost.

**One question to carry forward:** *which copy did this request read, and when was that copy made?*
