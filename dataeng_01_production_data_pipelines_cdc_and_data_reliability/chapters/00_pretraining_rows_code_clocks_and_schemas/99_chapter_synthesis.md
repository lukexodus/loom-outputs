## Chapter 0 Synthesis: Pre-Training: Rows, Code, Clocks and Schemas

This chapter follows one thread: **a real event becomes a record, the record becomes a row, and rows become a number someone trusts.** Each step can fail, and many failures raise no error.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    EVT["Something happens<br/>(event time)"] -->|"written with key, offset and schema"| REC["JSON record"]
    EVT -.->|"unequal delays"| ARR["Seen later or out of order<br/>(processing time)"]
    COMP["Writer and reader compatibility"] -->|"affects whether it can be read"| READ["Python reads and validates"]
    REC --> READ

    READ -->|"required field missing"| LOUD["Fail loudly"]
    READ -->|"values passed through ? parameters"| TXN["Transaction: all or none"]

    KEY["Source key declared as primary key"] -->|"refuses repeats"| TXN
    TXN -->|"COMMIT"| TAB["Table of rows"]
    TXN -->|"error, then no commit"| NONE["No changes kept"]
    NONE -->|"fix and rerun"| READ

    TAB --> JOIN["JOIN: matches per key set the row count"]
    JOIN -->|"one row matches many"| FAN["Repeated amounts"]
    JOIN --> WHERE["WHERE: choose rows"]
    FAN --> WHERE
    WHERE --> WIN["Half-open window on a chosen clock"]
    WIN --> AGG["GROUP BY with SUM or COUNT"]
    AGG --> REP["Report"]

    ARR -->|"late rows can change past totals"| REP
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure if you mix them up |
| --- | --- | --- | --- |
| **Primary key** vs **foreign key** | Identifying a row in its own table | Pointing from a row to a key | Treating a repeatable reference as unique, or the reverse |
| **Primary key** vs **`DISTINCT`** | Stopping a repeated key from being stored | Asking a query for unique result rows | `DISTINCT` can remove two real sales that look alike |
| **Inner join** vs **left join** | You want only matched rows | Every left row must survive | Unmatched rows vanish from the total |
| **`COUNT(*)`** vs **`COUNT(column)`** | Counting rows | Counting non-`NULL` values | Missing values change what you counted |
| **Transaction** vs **`try`/`except`** | Database changes must succeed or fail together | Choosing what the program does after an error | Catching an error leaves earlier committed rows in place |
| **Event time** vs **processing time** | Asking when it happened | Asking when your system saw it | A delayed sale lands on the wrong business day |
| **Optional** vs **nullable** | The key may be absent | The value may be `null` | Code handles one case and breaks on the other |
| **Backward** vs **forward** | A new reader must read old data | An old reader must read new data | The wrong side gets upgraded first |
| **Conforms** vs **correct** | Checking shape and types | Checking agreement with what really happened | A well-formed wrong amount is accepted |

### Interleaved Practice Set

Write your answer before opening each one. Decide for yourself which ideas apply.

> [!question] Problem 1: The loader that was run twice  
> The table `payments(payment_id, pesos)` has **no** primary key. The connection is in autocommit mode.
>
> 
>
```python
for line in file:
    payment = json.loads(line)
    con.execute("INSERT INTO payments VALUES (?, ?)",
                (payment["payment_id"], int(payment["pesos"])))
```
>
> The file has three lines:
>
> 
>
```json
{"payment_id": "p1", "pesos": "100"}
{"payment_id": "p2", "pesos": "250"}
{"payment_id": "p3", "peso": "50"}
```
>
> The script stops. You correct line 3 and run it again.
>
> 1. How many rows are there now, and what is their total?
> 2. What if `payment_id` had been a primary key, still with autocommit?
> 3. What if it had the primary key **and** one transaction around the whole loop?

> [!check]- Answer & Why
>
> 1. **5 rows, total 750.** The first run stored p1 and p2, then raised `KeyError` on p3. The rerun added all three. The true total is 400.
> 2. **2 rows, total 350.** The rerun raises `IntegrityError` at p1 and stops. There are no duplicates, but p3 never loads.
> 3. **3 rows, total 400.** The first run never commits, so nothing is kept. The rerun loads all three. Running it yet again is refused at p1, and nothing changes.
>
> The key stops repeats. The transaction stops half-finished loads. They solve different problems.

> [!question] Problem 2: Three orders, three joined rows  
> Local time is UTC+8. All timestamps are on 1 March 2026.
>
| order_id | pesos | created_at | shipments |
| --- | --- | --- | --- |
| A | 500 | `15:30Z` | 2 |
| B | 200 | `16:10Z` | 1 |
| C | 300 | `17:00Z` | 0 |
>
> A report inner joins orders to shipments, then sums `pesos` per **local** day. The analyst says: "Three orders in, three rows out, so the join is fine."
>
> What does the report show, and what should it show?

> [!check]- Answer & Why  
> Local times are A at 23:30 on 1 March, B at 00:10 on 2 March and C at 01:00 on 2 March.
>
| Local day | Report | Correct |
| --- | --- | --- |
| 1 March | 1000 | 500 |
| 2 March | 200 | 500 |
| **Total** | **1200** | **1000** |
>
> A appears twice and C disappears. The gain of one row and the loss of one row cancel, so the row count misleads.
>
> Order revenue does not need the shipments table, so remove the join. A `LEFT JOIN` alone would keep C but still count A twice.
>
> Grouping by UTC date would also be wrong here: it puts everything on 1 March.

> [!question] Problem 3: A rename nobody announced  
> An old reader runs this:
>
> 
>
```python
total = Decimal("0")
for order in orders:
    total += Decimal(order.get("pesos", "0"))
```
>
> A new writer renames `pesos` to `amount`. The reader receives:
>
> 
>
```json
{"order_id": "o1", "pesos": "120"}
{"order_id": "o2", "amount": "80"}
```
>
> 1. What is `total`, and does the script raise an error?
> 2. Which compatibility direction is being tested?
> 3. How would you make the change safely?

> [!check]- Answer & Why
>
> 1. **`Decimal("120")`, with no error.** The default of `"0"` hides the missing money. The correct total is 200.
> 2. **Forward:** an old reader is reading new data. The result is readable to the program but wrong.
> 3. First use `order["pesos"]` so that drift fails loudly. Then upgrade readers to accept either name, and only after that switch the writer. The new reader must still require that one of the two names is present. Another route is for the writer to send both fields until every old reader is gone.

> [!question] Problem 4: Find both bugs, then ask the database
>
> 
>
```python
rows = [
    {"shop": "Ani", "pesos": "100"},
    {"shop": "Ben", "pesos": "40"},
    {"shop": "Ani", "pesos": "60"},
]

for row in rows:
    totals = {}
    shop = row["shop"]
    totals[shop] = totals.get(shop, "") + row["pesos"]
```
>
> 1. What is `totals` after the loop?
> 2. Fix it.
> 3. The same data is in a table `sales(shop, pesos)` with numeric `pesos`. Write the Python call that gets the total for the shop held in the variable `shop`.

> [!check]- Answer & Why
>
> 1. **`{"Ani": "60"}`.** The dictionary is erased on every pass, and the values are text. Moving only `totals = {}` out of the loop would give `"10060"` for Ani.
> 2. 
>
   ```python
   totals = {}
   for row in rows:
       shop = row["shop"]
       totals[shop] = totals.get(shop, 0) + int(row["pesos"])
   ```
>
>    The result is `{"Ani": 160, "Ben": 40}`.
> 3. 
>
   ```python
   con.execute("SELECT SUM(pesos) FROM sales WHERE shop = ?", (shop,))
   ```
>
>    The comma makes `(shop,)` a tuple. The `?` keeps the value separate from the command text.

### Novel Transfer Challenge

> [!question] The water-refill kiosks  
> Solar-powered kiosks sell drinking water. Each sale gets a `sale_id` **at the kiosk**. A kiosk uploads its sales when it has signal, and sends the same file again if it gets no confirmation. Local time is UTC+8.
>
| sale_id | kiosk_id | pesos | sold (local) | received (local) |
| --- | --- | --- | --- | --- |
| S1 | K7 | 20 | 4 May, 23:50 | 5 May, 09:00 |
| S2 | K7 | 30 | 5 May, 08:00 | 5 May, 09:00 |
>
> - The file holding S1 and S2 was loaded **twice**. The `sales` table has no primary key.
> - The `kiosks(kiosk_id, area)` table was copied from a spreadsheet and lists K7 **twice**, with the same area.
> - The report joins the two tables and sums pesos per area per **received** date.
>
> 1. What does the report show for 5 May? What are the true daily sales?
> 2. What would you change?
> 3. New kiosk software will add a `payment` field (`"cash"` or `"card"`). Kiosks will update at different times. What do you upgrade first?

> [!check]- Answer & Why  
> **1. The report shows 200 for 5 May. The truth is 20 on 4 May and 30 on 5 May.**
>
> The double load turns 2 sales into 4 rows. Each row then matches 2 kiosk rows, giving 8. The total of 50 is multiplied by 2 and then by 2 again. Grouping by received date also moves S1 to the wrong day.
>
> **2. Fix each cause separately.**
>
> - Make `sales.sale_id` a primary key and load each file in one transaction. An identical resend is then refused. Check that the stored rows match the file before confirming it to the kiosk. A file mixing old and new sales would be rejected as a whole, so it needs separate handling.
> - Make `kiosks.kiosk_id` a primary key, after removing the repeated row.
> - Bucket by **sale** time using local day boundaries. Keep the received time too, so you can measure delay.
> - Insert values through `?` parameters.
>
> Adding `DISTINCT` is not a fix. It hides repeats in one query and can merge separate sales that happen to look the same.
>
> **3. Upgrade the head-office reader first.** It must accept old records without `payment` (backward compatibility), including files still waiting on offline kiosks. Use a stand-in such as `"unknown"`, not `"cash"`, because a missing value is not evidence of cash. The reader must also accept the new field before any kiosk sends it.
>
> Even after all these fixes, a kiosk with a wrong clock would put valid-looking sales on the wrong day. Passing the checks does not prove the data is correct.
