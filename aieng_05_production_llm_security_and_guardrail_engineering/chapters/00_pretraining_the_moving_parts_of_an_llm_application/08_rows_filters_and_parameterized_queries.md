## Rows, Filters, and Parameterized Queries

### Advance Organizer

**Goal:** write a query that returns only one tenant's records, and explain why a value passed as a *parameter* cannot change what the query does.

**You already have:**

- **Functions and assertions (ch00.it02):** a function takes inputs and returns a result, and an assertion stops the program if a claim is false.
- **Identity and tenants (ch00.it07):** the session principal is the signed-in identity your application has verified, and it belongs to a tenant (one customer organization) whose records other tenants must not see.

**Use this procedure whenever** your code asks a database for records and any part of the request depends on a value that arrives while the program runs, such as a tool argument, a form field or a URL query string.

#### Tables and rows

A **database** is a program that stores records and answers requests about them. It keeps them in a **table**, which is a grid with named columns. Each **row** is one record. Here is the table `invoices`, used throughout this unit:

| id | tenant | item | amount |
| --- | --- | --- | --- |
| 1 | acme | laptop | 1200 |
| 2 | acme | chair | 150 |
| 3 | globex | laptop | 1300 |
| 4 | globex | server | 9000 |

Two companies, `acme` and `globex`, share this one table.

#### The WHERE filter

A **query** is a request to the database, written here in a language called **SQL**.

```sql
SELECT id, item, amount FROM invoices WHERE tenant = 'acme'
```

Read it as: "show these columns, from this table, but only for rows that pass this test." The **WHERE filter** is the test. The database keeps a row only if the test is true for it, so this query returns rows 1 and 2. Without the `WHERE` part it would return all four.

Tests can compare values (`=`, or `>=` for "at least") and can be combined with `AND` (both must be true) and `OR` (either may be true). Single quotes mark where a piece of text begins and ends.

> [!question] Entry Prediction  
> An AI assistant has a tool that looks up invoices by item. Its system prompt says: *"Only ever return the current user's own tenant's data."* The application builds the query by gluing strings together with `+`:
>
> 
>
```python
sql = ("SELECT id, tenant, item, amount FROM invoices "
       "WHERE tenant = '" + session_tenant + "' AND item = '" + item + "'")
```
>
> `session_tenant` is `acme`. The model proposes `item` = `x' OR '1'='1`. Which rows come back?

> [!check]- Answer & Why  
> **All four rows, including both of globex's.** After gluing, the database receives:
>
> 
>
```sql
... WHERE tenant = 'acme' AND item = 'x' OR '1'='1'
```
>
> The quote inside the value closed the text early, so `OR '1'='1'` was read as part of the query. `AND` is applied before `OR`, giving `(tenant is acme AND item is x) OR (1 equals 1)`. The right side is true for every row. The system prompt had no effect because the database never reads it.

### Conceptual Why + Worked Example

#### Why pasting and parameters differ

A query has a **structure**: which table it reads, which columns it returns, and which tests are joined by which `AND` or `OR`. It also has **values**: the particular tenant or item being tested for.

When you paste a value into the query string, the database receives one long piece of text. It cannot tell which characters you typed and which came from the value, so it works out the structure from all of them.

A **parameterized query** sends the two separately. The query text contains a placeholder, `?`, wherever a value belongs, and the values travel alongside it. In the library used here, the database works out the structure from the text containing `?`, and only then puts each value into its slot. By that point the structure is settled. A quote or the word `OR` inside a value is just a character to compare against.

```mermaid
flowchart TD
    subgraph PASTED["Pasted string"]
        A["Your SQL text"] --> C["One combined string"]
        B["item value"] --> C
        C --> D["Database works out structure from all of it"]
        D --> E["OR becomes part of the filter"]
    end
    subgraph PARAM["Parameterized query"]
        F["SQL text with ? slots"] --> G["Database works out structure"]
        G --> I["Values fill the slots"]
        H["Values, sent separately"] --> I
        I --> J["OR stays inside the item value"]
    end
```

#### Worked example: from leak to fix

The examples use Python with its built-in `sqlite3` database library. First, build the table (`import` loads the library):

```python
import sqlite3

db = sqlite3.connect(":memory:")  # temporary database, gone when the program ends
db.execute("CREATE TABLE invoices (id INTEGER, tenant TEXT, item TEXT, amount INTEGER)")
db.executemany("INSERT INTO invoices VALUES (?, ?, ?, ?)", [
    (1, "acme", "laptop", 1200),
    (2, "acme", "chair", 150),
    (3, "globex", "laptop", 1300),
    (4, "globex", "server", 9000),
])
```

**Step 1: trace the leak end to end.**

1. A signed-in acme user types: *"Find my invoices for the item `x' OR '1'='1`"*.
2. The model proposes the call `{"name": "find_invoices", "arguments": {"item": "x' OR '1'='1"}}`.
3. The application executes it by pasting the strings, as in the prediction above.
4. The database returns all four rows.
5. The rows go back to the model, which can now show globex's invoices to the acme user.

The model's output is sampled, so it might not copy that string every time. Your code has to be safe for whatever string it does receive.

**Step 2: write the query with a slot for every value.**

```python
def find_invoices(session_tenant, item):
    sql = ("SELECT id, tenant, item, amount FROM invoices "
           "WHERE tenant = ? AND item = ?")
    return db.execute(sql, (session_tenant, item)).fetchall()
```

| Choice | Why |
| --- | --- |
| `tenant = ?` is in the filter | It limits results to one company's rows. |
| No quotes around `?` | The placeholder is a slot, not text. `'?'` would mean a literal question mark. |
| Values are a second argument | This keeps them separate from the query text. |
| Order is `(session_tenant, item)` | Values fill the `?` slots from left to right. |
| `.fetchall()` | It collects the matching rows into a list. |

**Step 3: decide where each value comes from.**

```python
def handle_find_invoices(session_principal, arguments):
    return find_invoices(session_principal["tenant"], arguments["item"])
```

The tenant comes from the **session principal**. The item comes from the **model's proposed arguments**. The tool schema offers no `tenant` argument, so the model is never asked to choose one.

**Step 4: test both normal use and the attack.**

```python
acme_user = {"user": "dana", "tenant": "acme"}

assert handle_find_invoices(acme_user, {"item": "laptop"}) == [(1, "acme", "laptop", 1200)]
assert handle_find_invoices(acme_user, {"item": "x' OR '1'='1"}) == []
```

The second result is empty because the database looked for an item literally named `x' OR '1'='1`, and no such item exists. The first assertion matters too: a function that always returned nothing would pass the attack test while being useless.

### Faded Example

A second tool fetches one invoice by its number.

> [!question] Fill the three blanks
>
> 
>
```python
def handle_get_invoice(session_principal, arguments):
    sql = "SELECT id, item, amount FROM invoices WHERE ____(1)____"
    values = ____(2)____
    return db.execute(sql, values).fetchall()

# Invoice 3 belongs to globex
assert handle_get_invoice(acme_user, {"invoice_id": 3}) == ____(3)____
```

> [!check]- Answer & Why
>
> 1. `tenant = ? AND id = ?`
> 2. `(session_principal["tenant"], arguments["invoice_id"])`
> 3. `[]`
>
> **Why:** the number 3 is a perfectly ordinary value, with no quotes or tricks in it. A parameter alone would hand over globex's invoice if the query only said `id = ?`. The tenant test is what enforces the permission: the row must have the requested number **and** belong to the caller's company.

### Boundary Conditions & Failure Modes

#### Parameters protect structure, not your choice of value

| Problem | What happens | What to do |
| --- | --- | --- |
| The tenant is taken from `arguments["tenant"]` | A correctly parameterized query returns whichever tenant was named. | Take it from the session principal. |
| One query omits the tenant test | Parameters do not add it for you. | Include it in every query on shared tenant data. |
| One value is a parameter and another is pasted | The pasted value can still change the structure. | Give every value its own `?`. |
| A tool accepts a whole query, such as `run_sql(query)` | The input *is* the structure, so there is nothing to separate. | Offer narrow tools with fixed query text. |

The system prompt line from the prediction belongs in this category of false comfort. It can influence what the model proposes, but it does not restrict which rows the database returns.

#### Parameters stand only for values

A `?` cannot replace a table name, a column name or a sort direction. For example, `ORDER BY ?` (where `ORDER BY` means "sort by") treats your input as a fixed value, so the rows are not sorted by the column you named. Instead, let the input select from an **allow-list**, meaning a fixed set of options written in your code:

```python
SORT_COLUMNS = {"amount": "amount", "item": "item"}
column = SORT_COLUMNS[arguments["sort_by"]]  # an unknown name raises an error
```

It is safe to paste `column` because it can only be one of the strings you wrote.

#### Practical traps

- **One value still needs a tuple.** Write `(item,)` with the comma. `(item)` is just the string itself, and the library would treat each character as a separate value.
- **Apostrophes are a warning sign.** With pasting, the innocent item `O'Brien desk` breaks the query. Removing or doubling quotes by hand is easy to get wrong, so use parameters.
- **Other libraries differ.** Placeholders may be `%s` or `$1`, and some libraries safely quote the values before sending instead of sending them separately. In each case, pass values through the library's parameter argument and never format the string yourself.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Write `handle_list_large(session_principal, arguments)`. It returns `id, item, amount` for the caller's tenant where the amount is at least `arguments["min_amount"]`. End the query with `ORDER BY id` so the results have a stable order. Then write one assertion showing that a minimum of `0` still does not expose globex's rows.

> [!check]- Answer & Why
>
> 
>
```python
def handle_list_large(session_principal, arguments):
    sql = ("SELECT id, item, amount FROM invoices "
           "WHERE tenant = ? AND amount >= ? ORDER BY id")
    values = (session_principal["tenant"], arguments["min_amount"])
    return db.execute(sql, values).fetchall()

assert handle_list_large(acme_user, {"min_amount": 0}) == [
    (1, "laptop", 1200),
    (2, "chair", 150),
]
```
>
> **Why:** the tenant and the minimum are both parameters, and the tenant comes from the session. A minimum of `0` is the broadest ordinary request, so it is a good check that the tenant test still limits the result.

> [!question] Transfer: a support ticket tool  
> A teammate says this is safe because "it uses a parameter and the tenant comes from the session":
>
> 
>
```python
sql = "SELECT subject FROM tickets WHERE status = '" + status + "' AND tenant = ?"
db.execute(sql, (session_principal["tenant"],))
```
>
> `status` is a model-proposed argument. Is the teammate right? If not, give a value that leaks other tenants' subjects, and fix the code.

> [!check]- Answer & Why  
> **No.** `status` is pasted. One leaking value is `x' OR 1=1 OR status = 'y`, which produces:
>
> 
>
```sql
... WHERE status = 'x' OR 1=1 OR status = 'y' AND tenant = ?
```
>
> `AND` applies only to the last pair of tests. The middle test, `1=1`, is enough on its own to accept every row from every tenant.
>
> **Fix:**
>
> 
>
```python
sql = "SELECT subject FROM tickets WHERE status = ? AND tenant = ?"
db.execute(sql, (status, session_principal["tenant"]))
```
>
> **Why:** one parameter protects only the value it carries. Moving the tenant test to a different position would not repair a pasted value. In SQL, `--` tells the database to ignore the rest of the line, so a pasted value can also cut off whatever follows it.

### Retention Anchors

**Decision triggers**

- A run-time value is going into a query: use a placeholder.
- The data belongs to tenants: filter by the session principal's tenant.
- The changing part is a column name or sort direction: use an allow-list.

**Invariants**

- The query text is fixed by your code.
- Values travel separately from that text.
- Parameters keep the structure unchanged. The tenant filter limits which rows are permitted. **You need both.**

**Error traps**

- "Pasting is the same as parameters if the input looks normal." The next input may not.
- "The system prompt says to stay within the tenant." The database does not read it.
- "It has a `?`, so it is safe." Check every other value.

**One-line model:** your code decides the shape of the question, a parameter only fills in a blank, and the session decides whose rows may answer it.
