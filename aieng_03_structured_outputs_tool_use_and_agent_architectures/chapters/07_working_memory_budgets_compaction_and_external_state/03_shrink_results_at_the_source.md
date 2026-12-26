## Shrink Results at the Source

### Advance Organizer

**Goal.** Take a tool that dumps 500 rows and redesign it so it returns a compact answer plus a clear way to get more.

**What you already have**

- **Tool contract:** a tool declares its input shape, output shape, side effects and preconditions.
- **State handle:** a short name that stands for something kept on the server. It is passed as an argument, and it grants no permission by itself.
- **Context budget:** the context window is divided among instructions, tool list, history, results and reserved room for the reply.

**Words used here**

- A **field** is one named value in a row, such as `total_cents`.
- **At the source** means inside the tool, before the result is appended to the message list.
- **To truncate** is to cut something off.
- A **page** is one slice of a long list.
- A **cursor** is a bookmark that says where the next page starts.

**When to use this procedure:** whenever the size of a tool result depends on the data. "All orders for a day" might be 5 rows in testing and 500 in production.

### The failing run

An online shop's agent is asked: *"How many orders from 24 December are paid but not shipped?"* The tool `list_orders(day)` returns every order with all 20 fields. At about 200 **tokens** per row, 500 rows is about 100,000 tokens. The budget for results is 14,000.

Someone "fixes" this in the harness by keeping only the first 50 rows.

```text
step 1  model    call list_orders(day="2026-12-24")
step 1  tool     returns 500 rows
step 1  harness  keeps rows 1–50, adds no note
step 2  model    reads the rows and writes its answer
```

In the database, 23 orders are stuck. Only two of them, ORD-0011 and ORD-0038, are among the first 50 rows.

> [!question] Entry Prediction  
> What will the model most likely answer? Which check will raise an error: parsing, shape validation or none?

> [!check]- Answer & Why  
> It will most likely answer **"2 orders"** and name them. **No check raises an error.** The cut fell between rows, so the result is still valid JSON with the right shape.
>
> The model's only input is the message list, and nothing there says 450 rows are missing. It reasons correctly over what it was given and misses 21 of 23 stuck orders. This is a silent failure: shape validity is not factual validity.

So **silently cutting a long result is not harmless.** It turns "too much data" into "wrong data that looks complete."

### Conceptual Why + Worked Example

#### Why fix it inside the tool

The tool can still see all the data. That gives it three abilities the harness's blind cut lacks:

1. It can **count and add up every matching row** with ordinary code.
2. It can **choose** which rows and fields matter.
3. It can **say what it left out** and how to get it.

A smaller result also costs less on every later step, because history is re-sent. It leaves less irrelevant text to dilute the instructions.

```mermaid
flowchart LR
    DB[(Orders table<br/>500 rows)] --> F[Tool keeps matches<br/>23 rows]
    F --> C[Code counts and sums<br/>all 23]
    F --> P[One page<br/>10 rows, 3 fields]
    C --> R[Compact result<br/>totals, rows, marker]
    P --> R
    R --> M[Model]
    M -->|next page: cursor| F
    M -->|one full order: order_id| G[get_order]
    G --> M
```

The diagram shows the two ways back to more data: ask for the next page, or ask for one full record.

#### The redesigned tool

`ORDERS` stands in for the database table and is already sorted by `order_id`. The ids are zero-padded (`ORD-0007`), so comparing them as text gives the correct order.

```python
PAGE_SIZE = 10
MAX_CHARS = 200

def clip(text, order_id):
    if len(text) <= MAX_CHARS:
        return text
    hidden = len(text) - MAX_CHARS
    # text[:MAX_CHARS] means "the first 200 characters"
    return text[:MAX_CHARS] + f" [CUT: {hidden} more characters; call get_order('{order_id}')]"

def find_stuck_orders(day, after_order_id=""):
    matches = []
    for row in ORDERS:
        if row["day"] == day and row["status"] == "paid_not_shipped":
            matches.append(row)

    total_cents = 0
    for row in matches:                       # ALL matches, not just one page
        total_cents += row["total_cents"]

    remaining = []
    for row in matches:
        if row["order_id"] > after_order_id:  # rows after the bookmark
            remaining.append(row)

    page = []
    for row in remaining[:PAGE_SIZE]:         # at most 10
        page.append({
            "order_id": row["order_id"],
            "total_cents": row["total_cents"],
            "carrier_error": clip(row["carrier_error"], row["order_id"]),
        })

    more = len(remaining) > PAGE_SIZE
    return {
        "total_matches": len(matches),
        "total_cents_all_matches": total_cents,
        "returned": len(page),
        "truncated": more,
        "next_cursor": page[-1]["order_id"] if more else "",  # page[-1] is the last row
        "rows": page,
    }
```

#### Why each step works

| Step | Change | Reason |
| --- | --- | --- |
| 1 | Keep only matching rows | The question is about stuck orders, so the other 477 are noise. |
| 2 | Count and sum in code, over all matches | The totals stay correct however small the page is. |
| 3 | **Return only the needed fields** | 3 fields instead of 20 keep each row small. |
| 4 | **Page** the rows | Caps the number of rows in one result. |
| 5 | **Mark truncation visibly** | The model can tell "this is all" from "there is more." |
| 6 | **Offer a handle** (`order_id`) | Full detail is fetched on demand, one record at a time. |

The second half of the handle is its own tool:

```python
def get_order(order_id, caller):          # caller comes from the signed-in session
    if not may_read(caller, order_id):    # permission is checked on every call
        return {"error": "order not found or not available"}
    return ORDERS_BY_ID[order_id]         # all 20 fields of one row
```

Knowing an `order_id` does not give permission to read that order.

#### Update the contract

These changes alter the tool contract, so update what the model and the validator see:

- **Description:** "Returns up to 10 paid-but-unshipped orders, oldest first. Totals cover all matches. If `truncated` is true, pass `next_cursor` as `after_order_id`. Use `get_order` for full details."
- **Input schema:** `day` (required) and `after_order_id` (optional).
- **Output schema:** require `total_matches`, `total_cents_all_matches`, `returned`, `truncated`, `next_cursor` and `rows`, with `additionalProperties: false` on each object.
- **Side effect:** none. This is a read-tier tool.

#### The same question, after the redesign

```text
{ "total_matches": 23, "total_cents_all_matches": 184500,
  "returned": 10, "truncated": true, "next_cursor": "ORD-0231",
  "rows": [ {"order_id": "ORD-0011", ...}, {"order_id": "ORD-0038", ...},
            [8 more rows not printed in this lesson] ] }
```

The model can answer "23 orders" after **one call**, without reading any further page.

Assume about 30 tokens per typical row and 60 for the totals and marker. The result is about $10 \times 30 + 60 = 360$ tokens instead of 100,000, roughly 280 times smaller. More important, it has an **upper limit**: more matching orders change the totals, but never add more than 10 rows to a page.

### Faded Example

A tool fetches a day's log from a delivery company's API: 800 entries, numbered from 1. Assume the company limits each entry to under 200 characters.

Here the handle names a **saved copy of the whole result**, so later reads do not call the API again.

```python
SAVED = {}                              # handle -> saved result, kept by the tool server

def search_log(day, caller):
    lines = fetch_carrier_log(day)      # e.g. {"line": 17, "level": "ERROR", "text": "..."}
    log_ref = new_handle()              # fresh, hard-to-guess name such as "log_9c41e2"
    SAVED[log_ref] = ____A____

    errors = []
    for entry in lines:
        if entry["level"] == "ERROR":
            errors.append(entry)

    return {
        "log_ref": log_ref,
        "total_lines": len(lines),
        "error_count": ____B____,
        "first_errors": errors[:5],
        "errors_truncated": ____C____,
    }

def read_log(log_ref, after_line, caller):
    saved = SAVED.get(log_ref)          # .get gives None if the name is not there
    if ____D____:
        return {"error": "log_ref unknown or not available; call search_log again"}

    remaining = []
    for entry in saved["lines"]:
        if entry["line"] > after_line:
            remaining.append(entry)
    page = remaining[:20]
    more = len(remaining) > 20
    return {"rows": page, "truncated": more,
            "next_after_line": page[-1]["line"] if more else 0}
```

> [!question] Fill in blanks A–D  
> For D, remember what a handle does **not** grant.

> [!check]- Answer & Why  
> **A:** `{"owner": caller, "lines": lines}`. Save the full data, so nothing is lost, and record who it belongs to.
>
> **B:** `len(errors)`. Count every error, not only the five shown.
>
> **C:** `len(errors) > 5`. The marker is true exactly when some errors were left out of `first_errors`.
>
> **D:** `saved is None or saved["owner"] != caller`. The handle only names the data, so ownership is checked on each read. Both failures give the same message, which avoids revealing that someone else's handle exists. If `saved` is `None`, Python stops at the first test and never looks inside it.

### Boundary Conditions & Failure Modes

#### Data changes between pages

Suppose pages are chosen by position: rows 1–10, then rows 11–20. After page 1, the third order ships and leaves the list. Every later row moves up one place. The old row 11 is now row 10, so page 2 **skips it**.

The bookmark "after ORD-0231" does not shift this way. It still cannot show an order that *becomes* stuck with an id before the bookmark. If `total_matches` changes between pages, treat earlier pages as possibly stale.

#### The model ignores the marker

`truncated: true` informs the model but forces nothing. If a task must handle **every** item, such as re-sending all 23 shipments, do not rely on the model to remember to page.

Loop over the pages in code. Give each write an idempotency key, and add a gate that compares the number processed with the number expected.

#### Pages too small for the job

Reading all 500 unfiltered rows at 10 per page takes 50 calls. If each step succeeds 99% of the time and steps do not affect each other, all 50 succeed with chance $0.99^{50} \approx 0.605$. The pages also pile up in history: $50 \times 360 = 18{,}000$ tokens, over the 14,000 allowed.

Paging limits **one result**, not the whole run. Filter and total first.

#### Other traps

- **Too few fields.** Dropping `carrier_error` might force 23 extra `get_order` calls.
- **Cutting JSON text by characters.** This breaks the JSON. Cut whole rows, or clip individual text values and mark them.
- **Expired or old handles.** A saved copy shows the data as of when it was fetched. Return a clear error after expiry, and fetch again before acting on facts that may have changed.
- **An unbounded full record.** `get_order` needs its own limit if a field can be huge.
- **Untrusted text.** Clipping does not make `carrier_error` safe. It may still contain injected instructions.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Unassisted problem  
> `list_tickets()` returns 1,200 support tickets with 18 fields each, about 150 tokens per ticket. The budget for results is 6,000 tokens. The task is: *"How many open urgent tickets are there, and what does the oldest one say?"* Ticket ids are assigned in opening order.
>
> Redesign the tool. State the filter, the returned fields, the marker, the way to get more, the calls the model makes and the approximate result size. Then explain why "just keep the first 40 tickets" fails.

> [!check]- Answer & Why  
> **Filter** inside the tool to `status = open` and `priority = urgent`, sorted by `ticket_id`, so the oldest comes first.
>
> **Return** `total_matches`, `returned`, `truncated`, `next_cursor` and a page of, say, 5 rows holding `ticket_id`, `opened_at` and a clipped, marked `subject`.
>
> **Get more** with `find_urgent_tickets(after_ticket_id)` for the next page, or `get_ticket(ticket_id)` for one full ticket, with a permission check.
>
> **Calls:** the first gives the count and the oldest id. A `get_ticket` call on that id gives what it says.
>
> **Size:** at an assumed 40 tokens per row plus 50 for totals and marker, $5 \times 40 + 50 = 250$ tokens, compared with $1{,}200 \times 150 = 180{,}000$.
>
> **Why the blind cut fails:** 40 tickets fill the 6,000-token budget exactly, but they are not chosen by the question. Urgent tickets further down are missed, the count can be wrong, and nothing says so.

> [!question] 2. Transfer  
> A tool runs a program's test suite and returns 30,000 lines of text. Failure messages appear near the **end**. The harness keeps the first 200 lines, and the agent reports "no failures." There is no database here. Redesign the result. Should "get more" run the tests again?

> [!check]- Answer & Why  
> Have code read the test results and return `passed_count`, `failed_count`, the first few failures (name and clipped message), `failures_truncated` and a `run_ref` handle. A separate read tool pages through the **saved output** of that run.
>
> "Get more" should **not** rerun the tests. A rerun costs time, repeats any side effects the tests have and could give a different result from the one being investigated.
>
> The old design failed because it cut away exactly the part that mattered without saying so. Also check the program's exit status. If the run crashed before finishing, report "run incomplete", because a failure count of zero would mislead.

### Retention Anchors

**Decision triggers**

- The result size grows with the data: bound it inside the tool.
- The question asks "how many" or "how much": compute it in code over all matches.
- Detail is needed for only a few items: return ids and a fetch tool.
- The source is costly or unsafe to run again: save the result and return a handle.
- Every item must be acted on: loop in code.

**Rules that always hold**

- Every cut is visible.
- Every cut has a way to get the rest.
- Totals say what they cover.
- A handle names data and grants no permission.

**Common error traps**

- "It's still valid JSON, so the cut is fine."
- Counting only the rows on the page.
- Paging by position through a list that changes.
- Assuming the model will always follow `next_cursor`.

**One sentence to keep:** *answer from all the data, show a little of it, say what is hidden and offer a way to reach it.*
