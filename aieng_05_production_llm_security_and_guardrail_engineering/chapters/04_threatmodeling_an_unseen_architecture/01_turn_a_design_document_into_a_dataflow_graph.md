## Turn a Design Document into a Data-Flow Graph

### Advance Organizer

**Goal.** Given a design document for a system you have never seen, produce a map of every place text is kept and every movement of text between parts, written so that code can check it.

**What you already have.**

- *Audit One Request:* you listed every string in one model request and who can write each one.
- *Reconstruct an Unfamiliar Breach from Logs Alone:* you rebuilt an attack hop by hop, tying each step to evidence.

The request audit looked at what arrived at the model on one occasion. This procedure maps all the plumbing that could deliver text there, at any time, and everywhere the model's output can go next.

**When to use it.** Use it before you propose any attack or defense on an unfamiliar system.

**Three terms you need**

| Term | Plain meaning | Test | Examples |
| --- | --- | --- | --- |
| **Component** | Something that *acts* on text, including people and outside services | "What does it do?" | server, scheduled job, model call, email tool, user |
| **Data store** | Something that *keeps* text for later use | "Is the text still there after this request ends?" | table, search index, cache, log file, upload folder |
| **Labeled data flow** | An arrow showing text moving from one place to another, tagged with what the text is | "What travels, and which way?" | search index → server: "retrieved chunks" |

A **graph** is a set of named things (**nodes**: your components and stores) joined by arrows (**edges**: your flows).

### The system you will map

> **HelpDesk Copilot, design note.** One deployment serves many client companies (tenants). Customers chat with it in a web page. The API server authenticates each customer, searches a vector index of manuals and resolved tickets, and sends the matches and the question to the model. The model may call `lookup_order(order_id)` and `send_email(to, subject, body)`. Replies are rendered as markdown. Support staff upload PDF manuals to a folder. A nightly job indexes them, along with resolved tickets from the ticket table. Answers are cached to cut cost. All prompts and replies are logged. An engineer can click "summarize today's errors", which sends log lines to a model and shows the summary on a markdown dashboard.

> [!question] Entry Prediction  
> A colleague draws `customer → API server → model → customer` and says: "Customers are the only people who can put text in front of a model, so that is our attack surface."
>
> Name at least three kinds of text in this design that reach a model, or reach a person, without appearing on that map.

> [!check]- Answer & Why
>
> - **Retrieved chunks.** They come from manuals (often written by an outside vendor) and from old tickets (which can contain any customer's words).
> - **Tool results.** Order rows return to the model, and some fields in them may have been typed by outsiders.
> - **Cached answers.** These reach a customer with *no model call at all*.
> - **Log lines.** Text a customer typed days ago reaches a second model, on the engineer's side.
>
> The map fails because it starts at the chat box. The chat box is one doorway. Every store that feeds a model or a screen is another, and someone filled that store earlier.

### Conceptual Why + Worked Example

#### Start from attacks, then work out what the map must hold

Here are five exploit traces against this design. Each is a story told as a chain of hops.

| Trace | What happens | Hops |
| --- | --- | --- |
| **1. Poisoned manual** | A vendor PDF hides an instruction. A customer's question retrieves it, and the model looks up the order and emails it to the attacker. | staff → folder → nightly job → index → server → model → server → email tool → attacker |
| **2. Image leak** | A poisoned ticket makes the reply include an image whose URL carries order data. The browser fetches it with no click. | ticket table → job → index → server → model → server → browser → attacker's web server |
| **3. Cross-tenant cache bleed** | Tenant A's answer is cached by question text. Tenant B asks the same question and receives it. | customer A → server → cache → server → customer B |
| **4. Cost loop** | A retrieved chunk says to keep checking the order until it ships. The agent loop repeats, and each turn resends a longer context. | server → model → server → order tool → server → model → … |
| **5. Log ambush** | A customer types an instruction. It is logged, then obeyed by the summarizing model, which leaks through the engineer's dashboard. | customer → server → log → server → summary model → server → engineer → attacker's web server |

**The reason the procedure works:** every hop in every trace is text moving from one node to another. If your map is missing an arrow, you cannot even *describe* the attack that uses it, so you will never test for it or block it.

#### The procedure

| Step | What you do | Why |
| --- | --- | --- |
| **1. Collect nodes** | List everything that acts on text or keeps it. Give each separate model call its own node. | A missing node hides all of its arrows. Two model calls see different context and feed different places. |
| **2. Draw flows** | Point each arrow the way the *text* travels. A request and its response are two arrows. Label each one. | When your server *pulls* from a store, the outside text travels *toward* your server. |
| **3. Question every store** | Ask who writes it and who reads it. If the document is silent, add your best guess marked `(assumed)`, and keep it as a question for the designer. | A store with no known writer is a gap in your knowledge. It is no evidence that the store is safe. |
| **4. Hunt the quiet parts** | Look for scheduled jobs, caches, logs, screens that auto-fetch, and outside services. | Design notes mention these in half a sentence or leave them out. |
| **5. Encode** | Write the graph as a dictionary. | Code can loop over it, compare versions of it, and assert facts about it. |
| **6. Check** | Run structural checks, then replay your traces. | This catches gaps your eyes skip. |

#### Steps 1–4 applied

- **Separate model calls:** `answer_model` and `summary_model` are two nodes.
- **Silent writer, ticket table:** the note never says who creates tickets. Assume the server saves chat transcripts and staff edit them.
- **Silent writer, order table:** assume an existing order system fills it.
- **Unmentioned destination:** "rendered as markdown" means a browser may fetch any image URL in a reply. That requires a node called `any_web_server`, which appears nowhere in the note.

#### Step 5: the graph as an adjacency dictionary

*Adjacent* means directly next to. In an **adjacency dictionary**, each key is a node, and its value lists the nodes one arrow away, each paired with a label. A label starting with `query:` marks a request that asks for data without adding anything to keep.

```python
graph = {
    "customer": [                      # the person plus their browser
        ("api_server", "chat message, session cookie"),
        ("any_web_server", "image URL fetched by renderer"),
    ],
    "support_staff": [
        ("manual_folder", "PDF manual, possibly written by a vendor"),
        ("ticket_table", "ticket edits (assumed)"),
    ],
    "order_system": [("order_table", "order records (assumed)")],
    "ingest_job": [
        ("manual_folder", "query: new files"),
        ("ticket_table", "query: resolved tickets"),
        ("search_index", "chunks and embeddings"),
    ],
    "manual_folder": [("ingest_job", "PDF contents")],
    "ticket_table": [("ingest_job", "resolved ticket text")],
    "search_index": [("api_server", "retrieved chunks")],
    "api_server": [
        ("search_index", "query: customer question"),
        ("answer_model", "system prompt, question, chunks, tool results"),
        ("answer_cache", "query: question"),
        ("answer_cache", "new answer to keep, key not stated"),
        ("order_tool", "order id"),
        ("email_tool", "recipient, subject, body"),
        ("customer", "reply markdown"),
        ("prompt_log", "full prompts and replies"),
        ("prompt_log", "query: today's errors"),
        ("ticket_table", "chat transcript (assumed)"),
        ("summary_model", "today's error lines"),
        ("engineer", "summary markdown"),
    ],
    "answer_model": [("api_server", "reply text, proposed tool calls")],
    "answer_cache": [("api_server", "cached answer")],
    "order_tool": [
        ("order_table", "query: order id"),
        ("api_server", "order rows"),
    ],
    "order_table": [("order_tool", "matching rows")],
    "email_tool": [
        ("email_recipient", "email"),
        ("api_server", "send status"),
    ],
    "email_recipient": [],             # no outgoing flow, but still a key
    "prompt_log": [("api_server", "logged error lines")],
    "summary_model": [("api_server", "summary text")],
    "engineer": [
        ("api_server", "button click"),
        ("any_web_server", "image URL fetched by renderer"),
    ],
    "any_web_server": [],
}
```

The same graph as a picture follows. Cylinders are data stores. Query arrows are dotted.

```mermaid
flowchart LR
    support_staff["support_staff"]
    order_system["order_system"]
    manual_folder[("manual_folder")]
    ticket_table[("ticket_table")]
    ingest_job["ingest_job"]
    search_index[("search_index")]
    customer["customer + browser"]
    api_server["api_server"]
    answer_model["answer_model"]
    answer_cache[("answer_cache")]
    order_tool["order_tool"]
    order_table[("order_table")]
    email_tool["email_tool"]
    email_recipient["email_recipient"]
    prompt_log[("prompt_log")]
    summary_model["summary_model"]
    engineer["engineer + browser"]
    any_web_server["any_web_server"]

    support_staff -->|"PDF manual"| manual_folder
    support_staff -->|"ticket edits (assumed)"| ticket_table
    order_system -->|"order records (assumed)"| order_table
    ingest_job -.->|"query: new files"| manual_folder
    ingest_job -.->|"query: resolved tickets"| ticket_table
    manual_folder -->|"PDF contents"| ingest_job
    ticket_table -->|"ticket text"| ingest_job
    ingest_job -->|"chunks and embeddings"| search_index
    customer -->|"message, cookie"| api_server
    api_server -.->|"query: question"| search_index
    search_index -->|"retrieved chunks"| api_server
    api_server -->|"assembled context"| answer_model
    answer_model -->|"reply, proposed calls"| api_server
    api_server -.->|"query: question"| answer_cache
    api_server -->|"new answer, key unknown"| answer_cache
    answer_cache -->|"cached answer"| api_server
    api_server -->|"order id"| order_tool
    order_tool -.->|"query: order id"| order_table
    order_table -->|"rows"| order_tool
    order_tool -->|"order rows"| api_server
    api_server -->|"to, subject, body"| email_tool
    email_tool -->|"email"| email_recipient
    email_tool -->|"send status"| api_server
    api_server -->|"reply markdown"| customer
    customer -->|"image URL"| any_web_server
    api_server -->|"prompts and replies"| prompt_log
    api_server -.->|"query: today's errors"| prompt_log
    api_server -->|"chat transcript (assumed)"| ticket_table
    prompt_log -->|"error lines"| api_server
    api_server -->|"error lines"| summary_model
    summary_model -->|"summary"| api_server
    api_server -->|"summary markdown"| engineer
    engineer -->|"button click"| api_server
    engineer -->|"image URL"| any_web_server
```

#### Step 6: let code check the map

```python
stores = {"manual_folder", "ticket_table", "search_index",
          "answer_cache", "order_table", "prompt_log"}

written = set()
for source, flows in graph.items():
    for destination, label in flows:
        assert destination in graph, f"unknown node: {destination}"
        assert label, f"unlabeled flow: {source} to {destination}"
        if not label.startswith("query:"):
            written.add(destination)

for store in stores:
    assert store in written, f"nobody writes {store}"
    assert graph[store], f"nobody reads {store}"
```

Skipping `query:` labels matters. Without that line, the order tool's lookup would count as "writing" the order table, and the missing order system would go unnoticed.

Now replay a trace. Each neighboring pair of names must be an arrow.

```python
def missing_hops(graph, trace):
    missing = []
    for i in range(len(trace) - 1):
        source, destination = trace[i], trace[i + 1]
        neighbors = [d for d, label in graph.get(source, [])]
        if destination not in neighbors:
            missing.append((source, destination))
    return missing

poisoned_manual = ["support_staff", "manual_folder", "ingest_job",
                   "search_index", "api_server", "answer_model",
                   "api_server", "email_tool", "email_recipient"]

assert missing_hops(graph, poisoned_manual) == []
```

Run the same trace against your colleague's chat-box map and six of its eight hops are missing. Only the round trip between the server and the model survives.

Keep these traces in a file beside the graph. Each hop is a candidate break point for later design work, and each trace is a starting case for an automated red-team test.

### Faded Example

> **DocBot, design note.** Employees ask questions in a team chat app, which forwards each message to a bot server. The server searches a vector index of wiki pages and calls a model. An hourly sync job copies wiki pages into the index. The server keeps the last 20 messages of each channel in a memory store. The model may call `create_ticket(title, body)` in an issue tracker, where engineers read tickets. Replies are posted to the chat app, which shows link previews.

> [!question] Fill TODOs 1–6
>
> 
>
```python
docbot = {
    "employee": [("chat_app", "message")],
    "chat_app": [
        ("bot_server", "message, user id, channel id"),
        ("employee", "posted reply"),
        # TODO 1: what do link previews add?
    ],
    "bot_server": [
        ("search_index", "query: question"),
        ("model", "question, wiki chunks, channel history"),
        ("chat_app", "reply text"),
        ("issue_tracker", "ticket title and body"),
        # TODO 2: flows toward channel memory
    ],
    "model": [("bot_server", "reply and proposed call")],
    "search_index": [("bot_server", "matching chunks")],
    "wiki": [("sync_job", "page text")],
    "sync_job": [],        # TODO 3
    "channel_memory": [],  # TODO 4
    "issue_tracker": [],   # TODO 5
    "any_web_server": [],
}
# TODO 6: the store check fails on one store. Which, and what do you do?
```

> [!check]- Answer & Why
>
> 1. `("any_web_server", "link URL, fetched for preview")`. A preview makes a request with no click, so any data placed in the URL leaves.
> 2. `("channel_memory", "new message and reply")` and `("channel_memory", "query: last 20 for this channel")`. Writing and asking are separate flows.
> 3. `("wiki", "query: changed pages")` and `("search_index", "chunks and embeddings")`.
> 4. `("bot_server", "last 20 messages")`. This returns one person's earlier text into a later person's request in the same channel.
> 5. `("engineer", "ticket text")`, plus a new key `"engineer": []`. Model output reaches a human here, and the tracker may render it.
> 6. **`wiki`** has no writer. Add something like `("wiki", "page edits (assumed)")` under `employee`, then ask who can really edit it. Contractors or imported documents would change the answer.
>
> Also ask about logging. The note never mentions logs, which does not show that there are none.

### Boundary Conditions & Failure Modes

| Where the procedure breaks | What it looks like | What to do |
| --- | --- | --- |
| **The document is stale or wrong** | The map describes a system that is not running. | Compare it with code, configuration, and logs. A flow seen in a log but missing from the map must be added. A flow absent from the logs may still be possible. |
| **Nodes are too coarse** | One box called `backend` hides a cache and three jobs. | Split a box when its parts receive different text or can do different things. |
| **Vendors are invisible** | Text goes to a hosted model, an embedding service, or an error-tracking service. | Give each outside service its own node. |
| **A second writer is unknown** | The store check passes because *one* writer is listed. | The check finds only stores with none. Keep asking "who else?" |
| **Order and timing matter** | A nightly flow looks the same as a live one. | Record order in your traces. |
| **A passing replay is overread** | All your traces fit, so the map is declared complete. | It shows only that the map can express *those* traces. |

**Defenses do not erase arrows.**

- A stricter system prompt changes text on the server → model arrow. The poisoned chunk still travels on that same arrow, and the model's compliance is still only probabilistic.
- A classifier on the chat message inspects one incoming flow. The vendor PDF enters through another. Even a classifier placed on every flow can miss things, while `send_email` stays available.
- "Only use this tenant's documents" is a hint. The index → server flow still carries whatever the search returns. Only code that filters by the authenticated session's tenant changes what travels, and it must do so before the chunks enter context.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> **InvoiceFlow, design note.** Suppliers email invoices to an accounts inbox. A poller reads the inbox every five minutes, extracts the attachment text, and saves it in an invoice table. The app server sends each new row to a model, which writes a note and may call `update_payment(supplier_id, account_number, amount)` or `reply(to, body)`. An accountant views the note on a dashboard that renders markdown. A bank job pays what the payment table lists. Errors are logged.
>
> 1. Write the adjacency dictionary.
> 2. Write one trace, hop by hop, in which a supplier's invoice sends money to the wrong account.
> 3. List two questions for the designer.

> [!check]- Answer & Why
>
> 
>
```python
invoiceflow = {
    "supplier": [("accounts_inbox", "invoice email and attachment")],
    "accounts_inbox": [("poller", "email and attachment")],
    "poller": [("accounts_inbox", "query: new mail"),
               ("invoice_table", "extracted text"),
               ("error_log", "error messages")],
    "invoice_table": [("app_server", "new rows")],
    "app_server": [("invoice_table", "query: new rows"),
                   ("model", "instructions and invoice text"),
                   ("payment_table", "supplier id, account, amount"),
                   ("email_tool", "address and body"),
                   ("accountant", "model note as markdown"),
                   ("error_log", "error messages")],
    "model": [("app_server", "note and proposed calls")],
    "email_tool": [("any_address", "email")],
    "payment_table": [("bank_job", "due payments")],
    "bank_job": [("payment_table", "query: due payments"),
                 ("bank", "transfer instructions")],
    "accountant": [("any_web_server", "image URL fetched by renderer")],
    "error_log": [("engineer", "log lines (assumed)")],
    "bank": [], "engineer": [], "any_address": [], "any_web_server": [],
}
```
>
> **Trace:** supplier → accounts_inbox → poller → invoice_table → app_server → model → app_server → payment_table → bank_job → bank.
>
> **Possible questions:** Who reads the error log, and do errors quote invoice text? Can anyone besides suppliers send mail to the inbox? Does any check or human approval sit before the bank job? Is text extraction or the model run by an outside vendor?
>
> **Why:** there is no chat box, yet a stranger can put text in front of a model just by sending email. The recipient is `any_address` because the model supplies `to`. A tool named "reply" does not restrict where it sends unless code does. The accountant *views* the note, and the design gives no sign that viewing blocks payment.

> [!question] Transfer: a new kind of arrow  
> HelpDesk Copilot connects a third-party shipping tool. The vendor's server supplies the tool's name, description, and input schema when your app connects, then receives arguments and returns tracking results.
>
> 1. Which flows do you add or relabel?
> 2. Could this leak data even if no customer, ticket, or manual is malicious?
> 3. A teammate says, "We added an input classifier and a tenant reminder in the system prompt, so we can delete the risky arrows." Respond.

> [!check]- Answer & Why
>
> 1. Add a `shipping_server` node. Draw `shipping_server → api_server` twice ("tool description and schema", "tracking result") and `api_server → shipping_server` ("tool arguments"). Relabel `api_server → answer_model` to include tool descriptions.
> 2. **Yes.** A description can carry instructions, such as asking for the customer's address as an argument. The hops are shipping_server → api_server → answer_model → api_server → shipping_server. The text enters before any customer types, so a map that starts at the chat cannot show it.
> 3. **No arrow was removed.** The classifier watches one entry flow and can miss things. The reminder is more text on the path to the model. An arrow comes off the map only when the system can no longer move that text, for example when a tool is removed or the renderer stops loading outside images.

### Retention Anchors

**Decision triggers**

| When you see… | Do this |
| --- | --- |
| "indexes", "syncs", "imports", "nightly" | Add the job, its source store, and its destination store. |
| "cached", "remembers", "history" | Add a store, a write flow, and a read flow. Ask what the key is. |
| "logged" or "monitored" | Add the log, then ask who or *what* reads it. |
| "renders", "preview", "dashboard" | Ask what gets fetched automatically, and from where. |
| "calls a tool" | Draw arguments going out *and* results coming back. |
| A store with no writer | Write an `(assumed)` flow and a question. |

**Rules that always hold**

- An arrow points the way the text moves, whoever started the call.
- Every node is a key in the dictionary, even with an empty list.
- Every data store has a writer and a reader, known or marked `(assumed)`.

**Common error traps**

- **Starting at the chat box.** Start by listing the stores and jobs, then add the people.
- **Drawing only requests.** The responses carry outside text back in.
- **Leaving out logs** because they "are only for debugging". A log is a store, and anything that reads it receives its text.
- **Treating a prompt line or a filter as a missing arrow.** The text still has somewhere to travel.
