## Code It: SQL Tables, Filters, Joins, and Parameters

### Advance Organizer

**Goal.** By the end, you can predict exactly which rows a query returns, and write a query that combines two tables and safely accepts values from a request.

**Refresher (ch00.it04).** A small decision function takes inputs, checks conditions, returns early when one fails, and otherwise returns its answer.

**When this applies.** Use it whenever a program answers a request by reading stored records.

**Words you need first:**

- A **database** is a program or file that stores records and lets you search them.
- A **table** is a grid of records. Each **row** is one record, and each **column** is one named piece of information.
- **SQL** is the language used to ask a database for data. One such request is a **query**.

This unit uses Python's built-in `sqlite3` library. Later units on sign-in and access rules rest on this skill, so they are left for later.

```mermaid
flowchart LR
    C["Browser or program<br/>sends request and session ID"] --> A["Application<br/>works out who is asking<br/>decides what they may see"]
    A -->|"query text and values,<br/>over the app's own connection"| D["Database<br/>runs the query"]
    D -->|"rows"| A
    A -->|"status code and JSON"| C
```

---

> [!question] Entry Prediction  
> One notes app serves two organisations. Ana works at Acme Bakery and is signed in. Note 12 belongs to Birch Clinic.
>
> 
>
```http
GET /notes?id=12 HTTP/1.1
Host: notes.example
Cookie: session_id=k3f9
```
>
> The server does this. The `?` is a blank that gets filled with `note_id`.
>
> 
>
```python
user_id = sessions["k3f9"]   # Ana
row = db.execute("SELECT title FROM notes WHERE id = ?", (note_id,)).fetchone()
```
>
> Does the database return note 12, refuse, or return nothing? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **It returns note 12's title.** The query asks for "the note whose id is 12" and says nothing about Ana. The program looked up `user_id` and then never used it.
>
> The database does not see your session cookie or know which person the application is serving. The `?` keeps the value from being read as SQL, but it does **not** check whether Ana may see the note.

---

### Conceptual Why + Worked Example

#### 1. Tables and keys

Here is the whole database. You can run this.

```python
import sqlite3

db = sqlite3.connect(":memory:")          # a temporary practice database
db.execute("PRAGMA foreign_keys = ON")    # SQLite checks foreign keys only if asked

db.executescript("""
CREATE TABLE orgs (
    id     INTEGER PRIMARY KEY,
    name   TEXT NOT NULL                  -- NOT NULL: cannot be left empty
);
CREATE TABLE users (
    id     INTEGER PRIMARY KEY,
    name   TEXT NOT NULL,
    org_id INTEGER NOT NULL REFERENCES orgs(id)
);
CREATE TABLE notes (
    id        INTEGER PRIMARY KEY,
    org_id    INTEGER NOT NULL REFERENCES orgs(id),
    author_id INTEGER NOT NULL REFERENCES users(id),
    title     TEXT NOT NULL,
    status    TEXT NOT NULL
);
INSERT INTO orgs  VALUES (1,'Acme Bakery'), (2,'Birch Clinic');
INSERT INTO users VALUES (1,'Ana',1), (2,'Ben',1), (3,'Chi',2), (4,'Dee',2);
INSERT INTO notes VALUES
    (10,1,1,'Flour order','open'),
    (11,1,2,'Oven repair','done'),
    (12,2,3,'Patient rota','open'),
    (13,2,3,'Key codes','done'),
    (14,1,1,'Price list','open');
""")

# session ID -> user id (real session IDs are long and random)
sessions = {"k3f9": 1, "m7q2": 3}
```

**users**

| id | name | org_id |
| --- | --- | --- |
| 1 | Ana | 1 |
| 2 | Ben | 1 |
| 3 | Chi | 2 |
| 4 | Dee | 2 |

**notes** (`orgs` holds 1 = Acme Bakery, 2 = Birch Clinic)

| id | org_id | author_id | title | status |
| --- | --- | --- | --- | --- |
| 10 | 1 | 1 | Flour order | open |
| 11 | 1 | 2 | Oven repair | done |
| 12 | 2 | 3 | Patient rota | open |
| 13 | 2 | 3 | Key codes | done |
| 14 | 1 | 1 | Price list | open |

A **primary key** is the column that identifies one row in its own table. No two users share an `id`.

A **foreign key** is a column that points to a key in another table. `notes.author_id = 3` means "the user whose `id` is 3". The form `notes.author_id` reads as *table.column*.

```mermaid
flowchart RL
    U["users<br/>primary key: id"] -->|"org_id points to orgs.id"| O["orgs<br/>primary key: id"]
    N["notes<br/>primary key: id"] -->|"org_id points to orgs.id"| O
    N -->|"author_id points to users.id"| U
```

**Why keys matter:** names can repeat or change. A key lets one row refer to exactly one other row, so Ana's name is stored once instead of on every note.

#### 2. SELECT with WHERE: a decision made for every row

```sql
SELECT id, title            -- which columns to show
FROM notes                  -- which table to read
WHERE org_id = 1            -- which rows to keep
  AND status = 'open'
ORDER BY id;                -- sort the result
```

`WHERE` works like your decision function from ch00.it04, run on each row:

```python
def keep(row):
    if row["org_id"] != 1:
        return False
    if row["status"] != "open":
        return False
    return True
```

| note | org_id = 1? | status = 'open'? | kept? |
| --- | --- | --- | --- |
| 10 | yes | yes | **yes** |
| 11 | yes | no | no |
| 12 | no | yes | no |
| 13 | no | no | no |
| 14 | yes | yes | **yes** |

The result is `(10, 'Flour order')` and `(14, 'Price list')`.

**To predict any single-table query:** start with all rows, test each against `WHERE`, keep the true ones, then pick the columns.

#### 3. JOIN: follow the foreign key

The `notes` table has author numbers, not author names. A **JOIN** pairs rows from two tables wherever the `ON` condition is true.

```sql
SELECT notes.title, users.name
FROM notes
JOIN users ON notes.author_id = users.id
WHERE notes.org_id = 1
ORDER BY notes.id;
```

Work it in three steps.

| note | step 1: `ON` finds its author | step 2: `WHERE notes.org_id = 1` | step 3: columns shown |
| --- | --- | --- | --- |
| 10 | user 1, Ana | keep | Flour order, Ana |
| 11 | user 2, Ben | keep | Oven repair, Ben |
| 12 | user 3, Chi | drop |  |
| 13 | user 3, Chi | drop |  |
| 14 | user 1, Ana | keep | Price list, Ana |

**Why this works:** `ON` says which rows belong together, and `WHERE` says which of those pairs you want. The database may compute it in a faster order internally, but these steps predict the same rows. Picture step 1 as looking up `author_id` in a dictionary of users.

#### 4. Parameterized query: keep values out of the query text

Suppose a search builds SQL by gluing strings together:

```python
sql = "SELECT id, title FROM notes WHERE org_id = 1 AND title = '" + title + "'"
```

The sender puts this in the JSON body:

```json
{"title": "x' OR '1'='1"}
```

The database receives:

```sql
SELECT id, title FROM notes WHERE org_id = 1 AND title = 'x' OR '1'='1'
```

The sender's quote mark ended the text early, so the rest became SQL. `AND` is applied before `OR`, giving:

`(org_id = 1 AND title = 'x') OR ('1' = '1')`

The right side is always true, so **all five notes** come back, including Birch Clinic's. This bug is called **SQL injection**.

A **parameterized query** sends the query with blanks, and supplies the values separately:

```python
db.execute("SELECT id, title FROM notes WHERE org_id = ? AND title = ?",
           (1, title)).fetchall()
```

The result is `[]`. The database looks for a note whose title is literally `x' OR '1'='1`.

**Why this works:** the structure of the query is fixed by your text. A value can fill a blank, but it cannot add an `OR`.

#### 5. Complete worked example: a safe search

```http
POST /notes/search HTTP/1.1
Host: notes.example
Cookie: session_id=k3f9
Content-Type: application/json

{"status": "open", "org_id": 2}
```

This app's rule is that **a user may see only their own organisation's notes**. Notice that the sender has asked for organisation 2.

```python
def search_notes(session_id, body):
    # Step 1: who is asking? No valid session means stop.
    if session_id not in sessions:
        return 401, None
    user_id = sessions[session_id]

    # Step 2: which organisation is that user in? Read it from OUR records.
    # body["org_id"] is ignored, because the sender can type any number.
    user = db.execute("SELECT org_id FROM users WHERE id = ?",
                      (user_id,)).fetchone()        # one row, or None
    if user is None:
        return 401, None
    org_id = user[0]

    # Step 3: accept only the status values the app understands.
    status = body.get("status")
    if status not in ("open", "done"):
        return 400, None

    # Step 4: put the access rule INTO the query, with values in blanks.
    rows = db.execute(
        "SELECT notes.id, notes.title, users.name "
        "FROM notes JOIN users ON notes.author_id = users.id "
        "WHERE notes.org_id = ? AND notes.status = ? "
        "ORDER BY notes.id",
        (org_id, status),                           # filled left to right
    ).fetchall()                                    # a list of rows

    # Step 5: build the JSON reply.
    result = []
    for note_id, title, author in rows:
        result.append({"id": note_id, "title": title, "author": author})
    return 200, result
```

The reply:

```http
HTTP/1.1 200 OK
Content-Type: application/json

[{"id": 10, "title": "Flour order", "author": "Ana"},
 {"id": 14, "title": "Price list",  "author": "Ana"}]
```

Three separate jobs happened here:

| Job | Question answered | Done by |
| --- | --- | --- |
| Sign-in check | Who is asking? | session lookup |
| Permission rule | Which rows may they see? | `notes.org_id = ?`, using **their** organisation |
| Parameters | Can a value rewrite the query? | the `?` blanks |

Knowing who someone is does not decide what they may see. The same holds when the caller is a program, such as a nightly report script. The application must work out what that program may read and put the limit into the query.

---

### Faded Example

> [!question] Fill blanks A to D, then predict  
> `GET /notes/13` should return the note only if it belongs to the viewer's organisation.
>
> 
>
```python
def get_note(session_id, note_id):
    if session_id not in sessions:
        return 401, None
    user = db.execute("SELECT org_id FROM users WHERE id = ?",
                      (sessions[session_id],)).fetchone()
    if user is None:
        return 401, None
    row = db.execute(
        "SELECT notes.title, users.name "
        "FROM notes JOIN users ON ___A___ "
        "WHERE notes.id = ? AND ___B___",
        (___C___),
    ).fetchone()
    if row is None:
        return ___D___, None
    return 200, {"title": row[0], "author": row[1]}
```
>
> Then predict the reply for Chi (`m7q2`) and for Ana (`k3f9`), each requesting note 13.

> [!check]- Answer & Why
>
> - **A:** `notes.author_id = users.id`. This follows the foreign key to the author.
> - **B:** `notes.org_id = ?`. This is the permission rule.
> - **C:** `note_id, user[0]`. The order must match the order of the two blanks.
> - **D:** `404`. A missing note and someone else's note get the same reply, so the reply does not reveal that note 13 exists. `403` (forbidden) is also meaningful, but it would confirm existence if used only for other organisations' notes.
>
> **Chi** gets `200` with `{"title": "Key codes", "author": "Chi"}`. **Ana** gets `404`, because note 13 passes the id test but fails the organisation test.

---

### Boundary Conditions & Failure Modes

#### Filters and joins that surprise you

**Mixing `AND` and `OR`.** This looks limited to organisation 1:

```sql
WHERE org_id = 1 AND status = 'done' OR status = 'open'
```

It returns notes 10, 11, **12**, and 14. Write `org_id = 1 AND (status = 'done' OR status = 'open')`.

**A JOIN can repeat or drop rows.** `FROM users JOIN notes ON notes.author_id = users.id` gives five rows. Ana and Chi appear twice, Ben once, and Dee not at all. This plain `JOIN` keeps only matching pairs.

**Empty cells.** `NULL` means "no value". `column = NULL` never matches; use `column IS NULL`. A `NULL` foreign key also matches nothing in a JOIN.

**Order.** Without `ORDER BY`, do not rely on rows arriving in any particular order.

#### What parameters and keys do not do

**Blanks hold values only.** A `?` cannot stand for a table name, column name, or keyword. To let a sender choose sorting, pick from a fixed dictionary:

```python
columns = {"title": "title", "newest": "id DESC"}   # DESC: largest first
if choice not in columns:
    return 400, None
sql = "SELECT id, title FROM notes WHERE org_id = ? ORDER BY " + columns[choice]
```

Only text you wrote reaches the query.

**Pattern searches.** With `title LIKE ?`, a `%` in the value still means "any text". It cannot add SQL, but it can widen the match.

**Foreign keys check existence, not sense.** The database would accept a note with `org_id = 1` and `author_id = 3`, although Chi belongs to organisation 2.

**Stored text is still untrustworthy on a page.** A parameter stores `\<script\>...` exactly as written. You still need your XSS defences when displaying it.

**Database-side rules.** Some database servers can filter rows automatically. They rely on the account that connected or on values the application passes in. A shared application account alone does not tell them which person is being served. SQLite has no user accounts.

---

### Exit Check (Unassisted Problem & Transfer)

Try both without scrolling up to the worked code.

> [!question] Problem 1: Predict the rows  
> Using the notes database:
>
> 
>
```sql
SELECT users.name, notes.title
FROM users
JOIN notes ON notes.author_id = users.id
WHERE users.org_id = 2 OR notes.status = 'done' AND users.name = 'Ben'
ORDER BY notes.id;
```
>
> List every row in order.

> [!check]- Answer & Why
>
> 1. `('Ben', 'Oven repair')`
> 2. `('Chi', 'Patient rota')`
> 3. `('Chi', 'Key codes')`
>
> The condition reads as `users.org_id = 2 OR (notes.status = 'done' AND users.name = 'Ben')`. Dee is in organisation 2 but has no notes, so the JOIN produces no pair for her.

> [!question] Problem 2: A new system  
> A gym chain has lobby screens. Each screen is a program that signs in and has its own session ID. A screen may show only its own club's classes.
>
> **screens:** `(id, club_id)` holds (5, 1) and (6, 2).  
> **coaches:** `(id, name)` holds (7, Ife) and (8, Jun).  
> **classes:**
>
| id | club_id | coach_id | day | title |
| --- | --- | --- | --- | --- |
| 21 | 1 | 7 | Mon | Spin |
| 22 | 1 | 8 | Tue | Yoga |
| 23 | 2 | 7 | Mon | Boxing |
| 24 | 1 | NULL | Mon | Open gym |
| 25 | 1 | 8 | Mon | Pilates |
>
> `screen_sessions = {"s-91": 5}`
>
> 
>
```http
POST /screen/classes HTTP/1.1
Cookie: session_id=s-91
Content-Type: application/json

{"day": "Mon", "club_id": 2}
```
>
> 1. Write `screen_classes(session_id, body)` from a blank page. Return each class title with its coach's name, sorted by class id.
> 2. Which rows does this request return?
> 3. A colleague skips the day check and glues `day` into `... WHERE classes.club_id = 1 AND classes.day = '` + `day` + `'`. What returns for `x' OR '1'='1`?
> 4. Another version uses blanks correctly but takes the club from `body["club_id"]`. Is it safe?

> [!check]- Answer & Why  
> **1.**
>
> 
>
```python
def screen_classes(session_id, body):
    if session_id not in screen_sessions:
        return 401, None
    screen = db.execute("SELECT club_id FROM screens WHERE id = ?",
                        (screen_sessions[session_id],)).fetchone()
    if screen is None:
        return 401, None
    day = body.get("day")
    if day not in ("Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"):
        return 400, None
    rows = db.execute(
        "SELECT classes.title, coaches.name "
        "FROM classes JOIN coaches ON classes.coach_id = coaches.id "
        "WHERE classes.club_id = ? AND classes.day = ? "
        "ORDER BY classes.id",
        (screen[0], day),
    ).fetchall()
    result = []
    for title, coach in rows:
        result.append({"title": title, "coach": coach})
    return 200, result
```
>
> The club comes from the screen's stored record, so the sender cannot choose it.
>
> **2.** (Spin, Ife) and (Pilates, Jun). Open gym is missing because its `NULL` coach matches no coach row. If the screen should show it, this plain `JOIN` is the wrong tool for that requirement.
>
> **3.** Spin, Yoga, Boxing, and Pilates, each with its coach. The added `OR` defeats both the club and day filters. Open gym is still missing, because the `ON` condition still needs a coach match.
>
> **4.** No. It returns (Boxing, Ife), which belongs to the other club. No injection happens; the program simply asks for the wrong rows. **Parameters are not permission checks.**

---

### Retention Anchors

**Decision triggers**

| When you see... | Do this |
| --- | --- |
| A value going into a query | Use a blank and pass the value separately |
| A request for stored records | Ask who is asking, then which rows they may see |
| An id or organisation number sent in a request | Do not treat it as proof of permission |
| Information split across tables | Join on the foreign key |
| `AND` together with `OR` | Add parentheses |
| A sender choosing a column or sort order | Select from a fixed list you wrote |

**Rules that always hold**

- `WHERE` keeps only rows for which the condition is true.
- A plain `JOIN` produces one row for every matching pair and none for an unmatched row.
- The database answers the query it receives, not the one you meant.
- A permission rule must be enforced somewhere explicit. Signing in and using parameters do not supply it.

**Common error traps**

- Looking up the user and then leaving them out of the decision.
- Writing `(value)` where Python needs a one-item tuple, `(value,)`.
- Testing only with your own records, so missing filters go unnoticed. Always try to fetch another organisation's row.
