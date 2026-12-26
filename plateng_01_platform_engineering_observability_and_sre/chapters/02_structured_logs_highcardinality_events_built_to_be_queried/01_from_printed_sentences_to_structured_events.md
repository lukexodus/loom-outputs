## From Printed Sentences to Structured Events

### Advance Organizer

In Chapter 1 you read raw lines from a failing system and named the failure mechanism, citing lines as evidence (ch01.it08). You did the reading yourself.

Chapter 2 is about writing those lines so that a program can do the searching and counting for you. A **log** is the running record of lines a program writes about things that happened. You can read seven lines by eye, but not seventy thousand.

This unit covers three ideas: **events as key-value records**, **stable field names and types**, and **filtering and grouping by field**.

### Entry Prediction

A payment service has two instances. It calls two banks, `north` and `south`, and retries when a call times out.

```text
L1  12:00:01 payment-1  Calling bank north, attempt 1
L2  12:00:04 payment-1  Bank north timed out after 3000 ms (attempt 1)
L3  12:00:04 payment-1  Retrying north... this is try #2
L4  12:00:05 payment-2  timeout talking to south after 3000ms, 1st attempt
L5  12:00:07 payment-1  north still silent, gave up waiting at 3 seconds on attempt 2
L6  12:00:08 payment-2  south OK on attempt 2
L7  12:00:10 payment-1  Timeout! bank=north attempt=3
```

> [!question] Commit before reading on  
> How many calls to `north` timed out? You may only use a plain text search (find lines containing some characters, ignoring upper and lower case). Which single search returns exactly those lines?

> [!check]- Answer & Why  
> Three calls timed out: L2, L5 and L7. None of these obvious searches finds exactly them.
>
| Search | Lines returned | What went wrong |
| --- | --- | --- |
| `timed out` | L2 | Misses L5 and L7 |
| `timeout` | L4, L7 | Includes `south`, misses L2 and L5 |
| `north` | L1, L2, L3, L5, L7 | Includes lines that are not timeouts |
>
> You understood all seven lines because you read for meaning. A text search compares characters only. One kind of occurrence was written three different ways.

### Intuition to Formalism

#### Concrete: the same lines as records

**JSON** is a common text format for writing named values: `{"name": value}`. Text goes in quotes and numbers do not. Here are L2 and L4 rewritten, one record per line:

```json
{"time":"12:00:04","instance":"payment-1","event":"bank_call_timed_out","bank":"north","attempt":1,"timeout_ms":3000}
{"time":"12:00:05","instance":"payment-2","event":"bank_call_timed_out","bank":"south","attempt":1,"timeout_ms":3000}
```

Times are shortened here. Real records should carry the date and time zone too.

- An **event** is a record of one thing that happened.
- A **field** is one name-value pair inside it, such as `"bank":"north"`. The name is also called the **key**, which gives the term **key-value record**.
- The `event` field says *what kind of thing* happened. The other fields hold the details.

#### Representational: events as a table

| Line | instance | event | bank | attempt | timeout_ms |
| --- | --- | --- | --- | --- | --- |
| L1 | payment-1 | bank_call_started | north | 1 |  |
| L2 | payment-1 | bank_call_timed_out | north | 1 | 3000 |
| L3 | payment-1 | bank_call_started | north | 2 |  |
| L4 | payment-2 | bank_call_timed_out | south | 1 | 3000 |
| L5 | payment-1 | bank_call_timed_out | north | 2 | 3000 |
| L6 | payment-2 | bank_call_succeeded | south | 2 |  |
| L7 | payment-1 | bank_call_timed_out | north | 3 | 3000 |

Now two operations become mechanical.

**Filtering** keeps only the events whose fields meet a condition. `event = bank_call_timed_out` AND `bank = north` returns L2, L5 and L7, which is exactly right.

**Grouping** splits events into piles by the value of a field, so that you can count each pile. Take all timeouts (L2, L4, L5, L7):

| Group by `bank` | Count |  | Group by `attempt` | Count |
| --- | --- | --- | --- | --- |
| north | 3 |  | 1 | 2 |
| south | 1 |  | 2 | 1 |
|  |  |  | 3 | 1 |

The left side shows where the trouble is concentrated. The right side shows that some work reached a third try, so retries are adding calls to a bank that is already not answering. That is the load amplification you met earlier.

In JavaScript, the same filter and group look like this:

```js
const timeouts = events.filter(e => e.event === "bank_call_timed_out");
const perBank = {};
for (const e of timeouts) {
  perBank[e.bank] = (perBank[e.bank] ?? 0) + 1; // start at 0 if new
}
// perBank is { north: 3, south: 1 }
```

#### Abstract: the invariant rule

```mermaid
flowchart LR
    V["Values in the program:<br/>bank, attempt, timeout"]
    V --> S["Printed sentence:<br/>values mixed into words"]
    V --> E["Structured event:<br/>values stored under names"]
    S --> G["Reader guesses where<br/>each value sits"]
    E --> R["Reader looks up<br/>each value by name"]
    G --> B["Breaks when wording changes"]
    R --> K["Breaks when a name, type<br/>or meaning changes"]
```

> **Rule:** A field filter or grouping can answer a question reliably when every value the question depends on is a field, and every event that should match records it under the **same name**, with the **same type** and the **same meaning**.

### First-Principles Mechanism & Misconceptions

#### Why sentences break

A printed sentence glues your values into words chosen for a human. To get the values back, a program has to guess their position from the surrounding words. This is **text matching**: searching for characters or for a pattern of characters. It is **fragile** because it depends on wording, and wording can change while behaviour stays the same.

#### Misconception: "A readable sentence is the best log format"

> [!question] Predict  
> An automatic alert fires when lines containing `timed out` appear. A teammate deploys an edit that changes the message to `No response from north within 3 s`. The bank is still failing. What does the alert do?

> [!check]- Answer & Why  
> **It goes quiet.** The search now matches nothing from that statement, and no error tells you so. This is a silent failure in your monitoring, triggered by a deployment, and it looks the same as recovery.

**Refute:** A sentence is easy to read one at a time, but poor for finding, counting and comparing many.

**Repair:** Store every value you may filter or group on as its own field. You may still add a human sentence, for example `"message":"North did not answer"`. The mistake is letting a value exist *only* inside the sentence.

#### Stable names and types

Structure alone is not enough. Each of these breaks the rule:

| Drift | Example | Result |
| --- | --- | --- |
| Name | `bank` in one service, `bank_name` in another | Filtering on `bank` silently omits the second service |
| Type | `3000` in one place, `"3000"` in another | Comparisons may be wrong or records skipped, depending on the tool |
| Unit | `3000` (milliseconds) and `3` (seconds) both called `timeout` | Comparisons mix unlike amounts |
| Meaning | `attempt` starts at 0 in one service, 1 in another | Group `1` mixes first tries with retries |

Type matters because text is compared character by character:

```js
900 > 3000      // false: compared as numbers
"900" > "3000"  // true: compared as text, and "9" comes after "3"
```

#### Worked example: rewriting a print statement

The original uses backticks and `${...}` to glue variables into a sentence:

```js
console.log(`Bank ${bank} timed out after ${timeoutMs} ms (attempt ${attempt})`);
```

The rewrite prints one JSON record. `JSON.stringify` turns an object into JSON text.

```js
console.log(JSON.stringify({
  time: new Date().toISOString(),
  instance: instanceName,
  event: "bank_call_timed_out",
  bank: bank,
  attempt: attempt,
  timeout_ms: Number(timeoutMs),
}));
```

| Step | Decision | Why |
| --- | --- | --- |
| 1 | Turn the fixed meaning into `event` | With no variables in the name, every occurrence matches |
| 2 | Give `bank` and `attempt` their own fields | Each can now be filtered and grouped |
| 3 | Put the unit in the name: `timeout_ms` | A reader cannot mistake seconds for milliseconds |
| 4 | Convert with `Number(...)` | Settings read from environment variables arrive as text in Node.js |
| 5 | Add `time` and `instance` | You can order events and group them by where they happened |

#### Faded example 1: cache stampede

> [!question] Fill the blanks  
> A popular cache entry expires and many calls go to the database at once.
>
> 
>
```js
console.log(`cache miss for ${cacheKey}, going to database`);
```
>
> Complete the rewrite, then say which field you would group by to find the entry causing the stampede.
>
> 
>
```js
console.log(JSON.stringify({
  time: new Date().toISOString(),
  instance: instanceName,
  event: ______,
  ______: cacheKey,
}));
```

> [!check]- Answer & Why  
> Use `event: "cache_missed"` (any fixed, clear name works) and `cache_key: cacheKey`. Filter to `event = cache_missed`, then **group by `cache_key`** and count. One pile far larger than the rest points to the entry. The key stays out of the event name, because `missed_price_list` would create a different kind of event for every entry.

#### Faded example 2: memory pressure

> [!question] Write the whole record
>
> 
>
```js
console.log("memory at " + used + " of " + limit + " MB on " + instanceName);
```
>
> Rewrite it. Then write a filter and grouping that shows which instances have been above 450 MB.

> [!check]- Answer & Why
>
> 
>
```js
console.log(JSON.stringify({
  time: new Date().toISOString(),
  instance: instanceName,
  event: "memory_checked",
  memory_used_mb: Number(used),
  memory_limit_mb: Number(limit),
}));
```
>
> Filter `event = memory_checked` AND `memory_used_mb > 450`, then group by `instance`. This works because the amount is a number with its unit in the name. Inside the original sentence, you would first have to cut the characters out and convert them.

#### Where field filtering stops

- **A value never recorded cannot be filtered.** Structure does not invent information.
- **Lines you do not control may be plain sentences.** For a third-party program, text matching may be your only option. Treat its results as fragile.
- **Fields do not show connections by themselves.** In the table above, nothing states which events belong to the same purchase.

### Contrasting Cases

#### Is it structured enough to count `north` timeouts?

| Record | Verdict | Reason |
| --- | --- | --- |
| `{"event":"bank_call_timed_out","bank":"north"}` | **Yes** | Both conditions are fields |
| `{"message":"Bank north timed out"}` | **Non-example** | It is JSON, but the values are still trapped in a sentence |
| `{"event":"north_timed_out"}` | **Poor** | The bank is hidden inside the name, so you cannot group by bank |

#### Grouping can expose a bad canary

A checkout service runs two normal instances and one canary. The events are grouped by `instance` and `event`:

| instance | checkout_succeeded | checkout_failed | Failure share |
| --- | --- | --- | --- |
| checkout-1 | 495 | 5 | 1% |
| checkout-2 | 495 | 5 | 1% |
| checkout-canary | 40 | 10 | **20%** |

Across all instances the share is:

$$
\frac{20}{1050} \approx 1.9\%
$$

The total hides how badly the canary is failing. Grouping by `instance` reveals it. Counting only failures would show 5, 5 and 10, which understates the gap, so compare each pile with its own total.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Why can a text search stop working when the system's behaviour has not changed?

> [!check]- Answer & Why  
> The search depends on the wording used to *describe* the behaviour. Someone can edit that wording without changing what the code does. A field filter depends on names, types and meanings, so it survives a reworded message, but it still breaks if those change.

> [!question] 2. Discrimination  
> Your events have only `time`, `instance`, `event`, `bank`, `attempt` and `timeout_ms`. Which questions can field filtering and grouping answer?  
> a) How many third-attempt timeouts did each bank have?  
> b) Which instance recorded the most timeouts?  
> c) Did larger payments time out more often?  
> d) How often does an outside library print `connection reset` in its plain-text lines?

> [!check]- Answer & Why  
> **a) Yes:** filter on `event` and `attempt = 3`, then group by `bank`.  
> **b) Yes:** filter to timeouts, group by `instance`, compare counts. In L1 to L7 it is `payment-1` with 3.  
> **c) No:** no field records the payment amount. Text matching cannot recover it from these records either.  
> **d) Not by field:** the phrase sits in unstructured text, so you need text matching and should expect it to be fragile.

> [!question] 3. Novel transfer  
> You want every timeout on calls to `inventory`. Your filter is `event = call_timed_out` AND `dependency = inventory`. It returns records from `cart` but none from `search`, which you know is timing out. A `search` record reads:  
> `{"event":"timeout","target":"inventory","timeout":"2s"}`  
> Explain the miss and repair the record.

> [!check]- Answer & Why  
> Two names differ: the event is `timeout` instead of `call_timed_out`, and the field is `target` instead of `dependency`. The filter returns no error, only an incomplete answer. A third problem would appear when comparing timeouts: `"2s"` is text with the unit inside the value.
>
> Repair:  
> `{"event":"call_timed_out","dependency":"inventory","timeout_ms":2000}`
>
> A real record would also keep `time` and `instance`. Fix the program that writes it, so that future records agree. Records already written keep the old shape, so searches over that period must allow for both.

> [!question] 4. Spiral link: rebuild a fault timeline (ch01.it07)  
> Order these events, state one mechanism hypothesis citing them, and give one disconfirming observation.
>
> 
>
```text
A {"time":"12:00:06","service":"checkout","event":"call_started","dependency":"payment","attempt":2}
B {"time":"12:00:04","service":"payment","event":"bank_call_timed_out","bank":"north","attempt":1}
C {"time":"12:00:03","service":"checkout","event":"call_timed_out","dependency":"payment","attempt":1}
D {"time":"12:00:01","service":"payment","event":"bank_call_started","bank":"north","attempt":1}
```

> [!check]- Answer & Why  
> **Order by `time`:** D, C, B, A. This assumes the machines' clocks agree closely enough.
>
> **Hypothesis:** `checkout` gives up (C) while `payment` is still waiting for the bank (D to B), then retries (A). The retry can add work while the dependency is already slow.
>
> **Disconfirming observation:** evidence that C concerns a different purchase from D and B, or that `payment` had already answered that purchase before `checkout` timed out. These fields alone do not establish that the events belong together, so the link remains a hypothesis.

### Retention Anchors

**Primitives**

- **Event:** one occurrence recorded as name-value fields.
- **Stable field:** same name, type, unit and meaning everywhere and over time.
- **Filter:** keep the events that match a condition.
- **Group:** split events by a field's value, then count or compare.

**Causal edges**

- Value stored under a name → it can be filtered and grouped.
- Value buried in a sentence → text matching → rewording can silently break the search.
- Name or type drift → incomplete or wrong results.
- Grouping by `instance` → can expose a failing subset that a total hides.

**Refuted misconception**

- "A readable sentence is the best log format." Readability for one line does not make thousands of lines searchable. Put values in fields, and treat any sentence as an optional extra.

**Rewrite habit:** fixed meaning goes in `event`, each variable gets its own field, units go in names, and numbers stay numbers.
