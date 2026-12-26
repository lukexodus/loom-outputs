## APIs and Databases: Requests, Rows, and Side Effects

### Advance Organizer

**Where this sits.** You can already write programs that compute things. This unit is about programs that **change** things, such as saving an order or sending a message.

**Refresher (ch00.it02).** Branches choose what to do, loops repeat it, and `try/except` lets a program react to an error instead of stopping.

**The problem.** A program asks another program to save an order, and no answer comes back. Should it ask again? A wrong guess can mean a customer gets two orders, or none.

**What you will be able to do:**

- Label each step of a small order workflow (a fixed series of steps that completes one job) as a **read** or a **write**.
- Write the read, insert, and update commands against a database on your own computer.
- State what you know, and what you don't, when no reply arrives.

Later in the course, programs that pick their own next step will run operations like these. The read/write label will help decide what they may do without approval.

---

> [!question] Entry Prediction  
> A program's **log** (its written record of what it did, also called a **trace**) shows this:
>
> 
>
```text
send   create order B-200 (2 mugs)      attempt 1
wait   no reply after 5 seconds
note   "order failed, sending again"
send   create order B-200 (2 mugs)      attempt 2
got    reply: created
```
>
> How many B-200 orders are now saved: 0, 1, 2, or can't you tell? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **You can't tell from this log. It could be 1 or 2.** The reply to attempt 2 shows that at least that order was saved. Attempt 1 may or may not have been saved too.
>
> The line "order failed" is the mistake. The program never learned that it failed. It only learned that **no reply arrived**.

---

### Concrete-to-Abstract Model

#### 1. Request and reply

A **server** is a program that waits for other programs to ask it for things. The program asking is the **caller**. The set of things a server lets callers ask for is its **API** (application programming interface). A shop's API might offer "create an order" and "look up an order."

One exchange has two halves. The caller sends a **request** (what it wants), and the server sends back a **reply**. The reply carries a **status code**, a number summarizing what happened. These common ones come from HTTP, the rules web programs use to talk to each other.

| Status code | Name | What the caller should take from it |
| --- | --- | --- |
| 200 | OK | The request succeeded. |
| 201 | Created | A new record was made. |
| 400 | Bad Request | The request is faulty. Fix it, because sending the same thing again won't help. |
| 404 | Not Found | The thing asked for isn't there. |
| 500 | Internal Server Error | The server hit a problem. It **may or may not** have changed something first, so check. |

A **timeout** is the longest the caller is willing to wait for a reply. When that time runs out, the caller stops waiting. A timeout has **no status code**, because no reply arrived to carry one.

#### 2. Tables, rows, and queries

A **database** is a program or file that keeps data after your program ends. It organizes data into **tables**. Each table has named **columns**, and each **row** is one record.

Table `stock`:

| item | quantity |
| --- | --- |
| mug | 10 |

A **query** is a command sent to a database. It is written here in **SQL**, a language for talking to databases.

| Query | What it does | Label | Example |
| --- | --- | --- | --- |
| `SELECT` | looks at rows | **read** | `SELECT quantity FROM stock WHERE item = 'mug'` |
| `INSERT` | adds a new row | **write** | `INSERT INTO stock (item, quantity) VALUES ('cup', 5)` |
| `UPDATE` | changes existing rows | **write** | `UPDATE stock SET quantity = 7 WHERE item = 'mug'` |

`WHERE` picks which rows the query applies to. An `UPDATE` with no `WHERE` changes **every row** in the table.

#### 3. Side effects

A **side effect** is a change that persists outside the program. A variable disappears when your script ends. A saved row does not.

- A **write** causes a side effect. So does sending an email or charging a card.
- A **read** leaves the data as it was.

The practical test is this: "If I run this step twice, is the outside world different from running it once?" Adding an order row twice gives two rows. Reading the stock twice changes nothing.

Some writes pass the test safely. Setting a quantity to 7 twice still leaves 7. Subtracting 2 twice removes 4. Both are still writes.

#### 4. What a timeout hides

```mermaid
sequenceDiagram
    participant C as Caller
    participant S as Server
    participant D as Database
    alt Case 1 - request lost on the way
        C-xS: create order
        Note over D: nothing saved
    else Case 2 - reply lost on the way back
        C->>S: create order
        S->>D: save order
        S--xC: status 201
        Note over D: order saved
    else Case 3 - server is slow
        C->>S: create order
        Note over C: stops waiting
        S->>D: save order later
        Note over D: order saved late
    end
    Note over C: In all three cases the caller sees only a timeout
```

**The invariant** (the rule that holds in every case):

> **No reply to a write means the outcome is unknown. It does not mean the write failed.**

---

### Worked -> Faded Practice + Misconception Repair

The examples use Python with **SQLite**, a small database that comes with Python and stores everything in one file. Put all the files in one folder.

#### Setup (provided)

Save this as `setup_shop.py` and run it. It **erases** the two practice tables and rebuilds them, so you can rerun it for a clean start. `TEXT` means the column holds text, and `INTEGER` means whole numbers.

```python
import sqlite3   # loads Python's built-in database tools

db = sqlite3.connect("shop.db")   # opens the file, creating it if needed
db.execute("DROP TABLE IF EXISTS stock")
db.execute("DROP TABLE IF EXISTS orders")
db.execute("CREATE TABLE stock (item TEXT, quantity INTEGER)")
db.execute("CREATE TABLE orders (order_ref TEXT, item TEXT, quantity INTEGER, status TEXT)")
db.execute("INSERT INTO stock (item, quantity) VALUES ('mug', 10)")
db.commit()
db.close()
print("shop.db is ready")
```

`order_ref` is an **order reference**: a label such as `A-100` that the caller picks **before** sending, so it has something to search for later.

#### Worked Example 1: label and write an order workflow

Save this as `place_order.py`:

```python
import sqlite3

db = sqlite3.connect("shop.db")
order_ref = "A-100"
item = "mug"
wanted = 2

# Step 1: READ the stock
row = db.execute("SELECT quantity FROM stock WHERE item = ?", (item,)).fetchone()

# Step 2: decide
if row is None:
    print("unknown item")
elif row[0] < wanted:
    print("not enough stock")
else:
    # Step 3: WRITE a new order
    db.execute(
        "INSERT INTO orders (order_ref, item, quantity, status) VALUES (?, ?, ?, ?)",
        (order_ref, item, wanted, "placed"),
    )
    # Step 4: WRITE the lower stock
    db.execute(
        "UPDATE stock SET quantity = quantity - ? WHERE item = ?",
        (wanted, item),
    )
    db.commit()   # make both writes permanent
    print("order saved")

db.close()
```

Reading the new syntax:

- Each `?` is a blank, filled in order from the values that follow the query. Use blanks instead of gluing text into the query, so that a value can't change what the query means.
- `(item,)` is a group holding one value. The comma is required.
- `.fetchone()` gives the first matching row, or `None` (Python's "nothing here" value). `row[0]` is the first column of that row.
- `commit` makes the changes permanent. If you close without it, these writes are thrown away.

| Step | Label | Why |
| --- | --- | --- |
| 1. Look up stock | read | Nothing changes. |
| 2. Compare numbers | neither | It happens only inside your program. |
| 3. Insert order | write | A new row persists. |
| 4. Update stock | write | A stored number changes. |

Both writes sit before one `commit`, so they become permanent together. You won't get a saved order with unchanged stock.

Now save this as `show.py`:

```python
import sqlite3

db = sqlite3.connect("shop.db")
print("orders:", db.execute("SELECT * FROM orders").fetchall())   # * means all columns
print("stock: ", db.execute("SELECT * FROM stock").fetchall())    # fetchall gives every row
db.close()
```

Run `place_order.py`, then `show.py`:

```text
orders: [('A-100', 'mug', 2, 'placed')]
stock:  [('mug', 8)]
```

`show.py` is a separate run, yet it sees the order. That persistence is the side effect.

#### Worked Example 2: the duplicate write

Save this as `order_server.py`. It is a **stand-in** for a server on another computer. To stay short, it skips the stock check. When `lose_reply` is true, it saves the order and then raises `TimeoutError` (without really waiting), which imitates Case 2.

```python
import sqlite3

def order_server(request, lose_reply):
    db = sqlite3.connect("shop.db")
    db.execute(
        "INSERT INTO orders (order_ref, item, quantity, status) VALUES (?, ?, ?, ?)",
        (request["order_ref"], request["item"], request["quantity"], "placed"),
    )
    db.execute(
        "UPDATE stock SET quantity = quantity - ? WHERE item = ?",
        (request["quantity"], request["item"]),
    )
    db.commit()
    db.close()
    if lose_reply:
        raise TimeoutError("no reply within the time limit")
    return {"status": 201, "order_ref": request["order_ref"]}
```

Here is a caller that looks reasonable. Save it as `unsafe_caller.py`:

```python
from order_server import order_server   # use the function from that file

request = {"order_ref": "B-200", "item": "mug", "quantity": 2}

for attempt in [1, 2, 3]:
    try:
        reply = order_server(request, lose_reply=(attempt == 1))
        print("attempt", attempt, "-> status", reply["status"])
        break   # leave the loop
    except TimeoutError:
        print("attempt", attempt, "-> timed out, sending again")
```

Run `setup_shop.py`, `unsafe_caller.py`, then `show.py`:

```text
attempt 1 -> timed out, sending again
attempt 2 -> status 201
orders: [('B-200', 'mug', 2, 'placed'), ('B-200', 'mug', 2, 'placed')]
stock:  [('mug', 6)]
```

There are two orders and four mugs gone, yet nothing reported an error. This is a **silent duplicate write**.

Now picture `while True:` in place of the `for` loop, with every reply lost. The loop never ends, and each pass saves another order. After six passes the stock reads -2. A limit of three attempts caps the damage, but it can still save three copies.

#### The repair: read before doing anything else

Save this as `safer_caller.py`:

```python
import sqlite3
from order_server import order_server

def count_orders(order_ref):
    db = sqlite3.connect("shop.db")
    rows = db.execute(
        "SELECT order_ref FROM orders WHERE order_ref = ?", (order_ref,)
    ).fetchall()
    db.close()
    return len(rows)   # how many rows matched

request = {"order_ref": "C-300", "item": "mug", "quantity": 2}

try:
    reply = order_server(request, lose_reply=True)
    print("status", reply["status"])
except TimeoutError:
    if count_orders(request["order_ref"]) > 0:
        print("timed out, but the order IS saved: do not send it again")
    else:
        print("timed out, order not found: outcome still unknown")
```

Run `setup_shop.py`, then `safer_caller.py`:

```text
timed out, but the order IS saved: do not send it again
```

Here `count_orders` opens the database directly. With a real remote server, you would send a "look up order" **request** instead, which can itself time out. Because it is a read, repeating it a few times is safe.

Notice the second message says "still unknown," not "failed." In Case 3, a slow server might save the order **after** you looked. If the order still isn't there after a few checks, record it as unknown and have a person look. A later unit shows how to make a repeated write harmless.

#### Misconception repair: "A timeout means the server did nothing"

`safer_caller.py` just disproved it: the caller got a timeout **and** the order was saved.

| What really happened | Saved? | What the caller sees |
| --- | --- | --- |
| Request never arrived | no | timeout |
| Server saved it, reply was lost | yes | timeout |
| Server is still working | not yet, maybe later | timeout |

The three rows look the same from the caller's side. Thinking harder inside the caller can't separate them, because the missing information never arrived. Only new information, such as a later read, can help.

So the log line should say `B-200: no reply, outcome unknown`, not `order failed`.

#### Faded Practice: cancel an order

> [!question] Your turn  
> Cancelling marks an order `cancelled` and puts its mugs back in stock. Fill in the three blanks, label each numbered step, and then say what you know if a cancel request times out.
>
> 
>
```python
import sqlite3
db = sqlite3.connect("shop.db")
order_ref = "C-300"

# Step 1
row = db.execute(
    "SELECT item, quantity, status FROM orders WHERE order_ref = ?", (order_ref,)
).fetchone()

# Step 2
if row is None:
    print("no such order")
elif row[2] == "cancelled":
    print("already cancelled")
else:
    # Step 3: mark the order
    db.execute("______", ("cancelled", order_ref))
    # Step 4: return the mugs (row[1] is quantity, row[0] is item)
    db.execute("______", (row[1], row[0]))
    ______
    print("order cancelled")
db.close()
```

> [!check]- Answer & Why
>
> 
>
```python
db.execute("UPDATE orders SET status = ? WHERE order_ref = ?", ("cancelled", order_ref))
db.execute("UPDATE stock SET quantity = quantity + ? WHERE item = ?", (row[1], row[0]))
db.commit()
```
>
> **Labels:** Step 1 is a read. Step 2 is neither. Steps 3 and 4 are writes. `commit` is what makes those writes permanent.
>
> **Why `UPDATE` and not `INSERT`:** the order row already exists, and you are changing it.
>
> **Why `WHERE` matters:** without it, Step 3 would cancel every order.
>
> **After a timeout:** you don't know whether the cancel happened. Read the order's status. If it is `cancelled`, the change was saved. If it still says `placed`, the outcome is unknown, because the server may still be working.
>
> **Why Step 2 helps:** a second cancel that arrives after the first has finished sees `cancelled` and doesn't return the mugs twice. This check alone does not protect two cancels running at the same moment.

---

### Exit Check (Production & Transfer)

> [!question] A new workflow: booking a gym class  
> A program does this:
>
> 1. Looks up how many seats a class has left.
> 2. Checks that the number is above 0.
> 3. Saves a booking.
> 4. Lowers the seat count by 1, then commits steps 3 and 4.
> 5. Asks a separate messaging server to text the member.
>
> **A.** Label each step read, write, or neither.  
> **B.** Write the query for step 4, using a table `classes` with columns `class_id` and `seats_left`.  
> **C.** Step 5 times out. What do you know, what don't you know, and what do you do next?  
> **D.** Explain *why* a timeout can't tell you whether the text was sent.  
> **E.** Suppose step 5 had returned status 400 instead. How does your next move change?

> [!check]- Answer & Why  
> **A.** 1 is a read. 2 is neither. 3 and 4 are writes. 5 is a write in the side-effect sense: it asks for a change in the outside world, and a delivered text stays delivered.
>
> **B.** `UPDATE classes SET seats_left = seats_left - 1 WHERE class_id = ?`  
> Without `WHERE`, every class would lose a seat.
>
> **C.** You know the booking and seat change are committed, and a timeout at step 5 does not undo them. You don't know whether the text was sent or will be sent. If the messaging server offers a lookup, read it using a reference you chose. If the message is there, don't resend. If it isn't, or there is no lookup, record the outcome as unknown. Resending automatically risks a second text. Don't book again.
>
> **D.** A lost request, a lost reply, and a slow server all produce the same observation: nothing arrived in time. One observation shared by three causes can't identify which one occurred.
>
> **E.** A 400 is an actual reply saying the request is faulty. A well-built server will have sent nothing. Fix the request (for example, a badly formed phone number) before sending again. Repeating it unchanged won't help.

---

### Retention Anchors

**Core primitives**

- **Request and reply:** a caller asks a server, and the reply carries a status code.
- **Timeout:** the caller's waiting limit ran out, so there is no reply and no status code.
- **Table and row:** `SELECT` reads, `INSERT` adds, `UPDATE` changes.
- **Side effect:** a change that persists outside the program.

**Cause and effect**

- Write sent → no reply → outcome **unknown**.
- Unknown outcome → blind resend → possible **duplicate**.
- Unknown outcome → read by reference → found means it happened; not found means not seen **yet**.

**Boundary conditions**

- Repeating a read changes no data. Repeating a write might.
- A 500 reply does not promise that nothing changed.
- `UPDATE` without `WHERE` changes every row.
- A write through `sqlite3` as used here needs `commit` to persist.

**Next:** you will meet the call to a language model. It is also a request with a reply, so it can time out too.
