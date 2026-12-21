## Heap Files, Free Space and Oversized Values

**Refresher (The Slotted Page):** a page is a fixed block, 8 KiB in a default PostgreSQL build, with a slot directory at the front, tuples packed from the back, free space between them, and each tuple addressed by a record id `(page, slot)`.

### Advance Organizer

You know how rows sit inside **one** page. A table usually needs **many** pages, stored in a file. This unit answers three questions:

1. Which page does a new row go into?
2. What if a row, or one value in it, is too big?
3. Why does finding a row sometimes mean reading every page?

| Level | Question | Where |
| --- | --- | --- |
| Tuple inside a page | How are the bytes laid out? | Previous unit |
| **Pages inside a table's file** | **Where do rows go?** | **This unit** |
| Pages in memory | Which pages stay cached? | Next unit |

Three new terms:

- **Heap file:** a table's collection of pages, in which a row may live on any page with room. "Heap" means "unordered pile" here. It is not the memory heap of a program, and not the heap data structure from algorithms.
- **Free space map (FSM):** a small side file noting roughly how much room each heap page has.
- **TOAST** (The Oversized-Attribute Storage Technique): PostgreSQL's method for shrinking or relocating large values.

### Entry Prediction

> [!question] Entry Prediction  
> A table has primary key `id`. Page 0 is completely full and holds ids 10, 20 and 30.
>
> 1. You insert id 15. Where can it go?
> 2. You then store a 20,000-byte text value, but a page is only 8,192 bytes. What happens?
>
> Write down both answers before opening the next block.

> [!check]- Answer & Why
>
> 1. On **some other page with enough room**, or on a new page. PostgreSQL does not push 20 and 30 aside to make space between 10 and 30. The primary key says ids are unique. It says nothing about position.
> 2. PostgreSQL first tries to **compress** the value (encode it in fewer bytes without losing information). If it is still too big, the value is cut into pieces stored in a separate side table, and the row keeps a short pointer to them.

### Intuition to Formalism

#### Concrete: finding room for one row

Table `member` has three pages. A new row needs **100 bytes**, counting its slot.

The free space map does not store exact byte counts. It stores one small number per page, counting whole steps of 32 bytes:

$$
\text{recorded} = \left\lfloor \frac{\text{free bytes}}{32} \right\rfloor \qquad \text{needed} = \left\lceil \frac{\text{row bytes}}{32} \right\rceil
$$

Here $\lfloor\ \rfloor$ means round down and $\lceil\ \rceil$ means round up.

**Worked Example 1**

The row needs $\lceil 100/32 \rceil = 4$ steps.

| Page | Actual free bytes | Map records | At least 4? | Why |
| --- | --- | --- | --- | --- |
| 0 | 40 | 1 | No | Too full |
| 1 | 120 | 3 | No | 120 bytes would fit, but rounding hides it |
| 2 | 1,300 | 40 | **Yes** | Enough room for certain |

The row goes to page 2. That page now has $1300 - 100 = 1200$ free bytes, which records as 37.

**Why round this way?** Rounding the page's room down and the row's need up means an up-to-date map never promises room that is not there. The price is that a little usable space is sometimes overlooked.

#### Faded Example

> [!question] Complete the placement  
> Pages have these free bytes: page 0 = 590, page 1 = 64, page 2 = 610. The map is up to date.
>
> 1. A row needs 600 bytes. How many steps must a page record, and which page qualifies?
> 2. A second 600-byte row arrives after the first is placed. Where does it go?

> [!check]- Answer & Why
>
> 1. $\lceil 600/32 \rceil = 19$. The pages record 18, 2 and 19, so only **page 2** qualifies.
> 2. Page 2 now has 10 free bytes. No existing page can hold 600 bytes, so the file is **extended** with page 3. The 590 bytes on page 0 and the 10 on page 2 cannot be combined, because one row is not split across pages.

#### Representational: the whole write path

```mermaid
flowchart TD
    A["New row is built"] --> B{"Wider than about 2 kB?"}
    B -- yes --> C["TOAST: compress or move large values out"]
    B -- no --> D{"Last-used page has room?"}
    C --> D
    D -- yes --> W["Write tuple and slot"]
    D -- no --> E{"Free space map offers a page?"}
    E -- yes --> F{"Does the real page fit it?"}
    F -- yes --> W
    F -- no --> G["Correct the map entry"]
    G --> E
    E -- no --> H["Try the last page, else add a new page"]
    H --> W
```

The "last-used page" is a shortcut: a database session remembers where it last inserted into this table and tries there first. So you can predict **which pages are allowed** to receive a row, but not always which one of them will.

#### Abstract invariant

> A new tuple may be placed on **any** heap page that has enough room for it. If none is found, the file grows. Neither key values nor insertion time guarantees a position.

### The Sequential Scan

A **sequential scan** reads a table's pages one after another and tests every row that has not been deleted.

**Worked Example 2:** `SELECT id FROM member WHERE name = 'Ana';`

Assume there is no extra lookup structure on `name` (those are indexes, in Chapter 5).

| Step | Page read | Rows on it | Output so far | Why continue? |
| --- | --- | --- | --- | --- |
| 1 | 0 | (1, Ana), (2, Ben) | 1 | Another Ana could be anywhere |
| 2 | 1 | (9, Cy) | 1 | Same reason |
| 3 | 2 | none, all deleted | 1 | An empty page is still part of the file |
| 4 | 3 | (4, Ana) | 1, 4 | End of file |

All four pages are read. An unordered file gives no rule for skipping a page or stopping early.

> [!question] Faded: change the ending  
> How many pages must be read if you add (a) `LIMIT 1`, or (b) `ORDER BY id LIMIT 1`? Assume the scan starts at page 0.

> [!check]- Answer & Why  
> (a) **One page** in this trace. Any Ana satisfies the query, so the scan can stop at the first match. Which Ana you get is not guaranteed.
>
> (b) **All four.** A smaller id could be on the last page, and only reading everything can rule that out.

A large table's scan may even begin partway through the file and wrap around, so "starts at page 0" is an assumption of this trace, not a promise.

### Oversized Values: TOAST

A PostgreSQL row cannot span multiple pages. A wide value therefore has to be made smaller or moved. [postgresql](https://postgresql.org/docs/current/storage-toast.html)

TOAST starts when the **whole row** is wider than a threshold, normally 2 kB. In simplified form, it works on the largest eligible values first: [postgresql](https://www.postgresql.org/docs/18//storage-toast.html)

1. Try to compress.
2. If the row is still too wide, move values out of line (outside the row).
3. Stop when the row is small enough or nothing more can be gained.

Only variable-length types such as `text`, `bytea` and `jsonb` are eligible. An `integer` always stays in the row.

A moved value is cut into **chunks** of about 2,000 bytes (1,996 by default). Each chunk is an ordinary row in the table's **TOAST table**, which is itself a heap. The original row keeps an 18-byte pointer. [postgresql](https://www.postgresql.org/docs/12/storage-toast.html)[postgresql](https://www.postgresql.org/docs/9/storage-toast.html)

**Worked Example 3:** a row has an `id`, a short `name` and a 5,000-byte `bio` that does not compress.

| Step | Action | Reason |
| --- | --- | --- |
| 1 | Row is over 5,000 bytes | Above the threshold, so TOAST runs |
| 2 | Compression gains too little | The data has no useful repetition |
| 3 | Move `bio` out | It is the large value |
| 4 | Cut into 1,996 + 1,996 + 1,008 | $\lceil 5000/1996 \rceil = 3$ chunks |
| 5 | Row keeps `id`, `name`, pointer | Now well under 100 bytes |

```mermaid
flowchart LR
    R["Main heap row: id, name, pointer"] --> C0["TOAST row: chunk 0, 1996 bytes"]
    R --> C1["TOAST row: chunk 1, 1996 bytes"]
    R --> C2["TOAST row: chunk 2, 1008 bytes"]
```

The arrows mean "leads to these chunks". The pointer identifies the value, and the chunks are found by that identifier and numbered in order.

> [!question] Faded: two medium values  
> A row has two `text` columns holding 1,500 and 900 incompressible bytes. Neither exceeds 2,000 on its own.
>
> 1. Does TOAST run?
> 2. What moves?
> 3. Separately, how many chunks does a 9,000-byte moved value need, and how big is the last one?

> [!check]- Answer & Why
>
> 1. **Yes.** The threshold applies to the row, which is over 2,400 bytes.
> 2. The **1,500-byte** value, because it is the largest. The row then holds 900 bytes plus an 18-byte pointer and small overhead, which is small enough, so the 900-byte value stays.
> 3. $\lceil 9000/1996 \rceil = 5$ chunks. Four full chunks hold 7,984 bytes, so the last holds **1,016**.

### First-Principles Mechanism & Misconceptions

#### Why these designs

| Design choice | Cause | Consequence |
| --- | --- | --- |
| Unordered heap | Keeping rows sorted would mean moving existing rows to make gaps | Cheaper inserts, but no order to exploit when searching |
| Free space map | Opening every page to find room grows slower as the table grows | One byte summarises each 8,192-byte page |
| Map is only a hint | Keeping it exact on every change would add work | The real page is always checked, so a stale entry costs a retry or wasted space, not an overwritten row |
| TOAST | Rows cannot cross pages | Main rows stay narrow, so scans that skip the big value walk fewer pages |

A `DELETE` does not make space reusable instantly. A later cleanup pass, called `VACUUM`, reclaims the bytes and records them in the map.

#### Misconception 1: "Heap rows stay sorted by primary key"

Run this in your disposable database. `ctid` is PostgreSQL's name for the record id.

```sql
DROP TABLE IF EXISTS member;
CREATE TABLE member (id int PRIMARY KEY, name text NOT NULL);
INSERT INTO member VALUES (3, 'Cy'), (1, 'Ana'), (2, 'Ben');
SELECT ctid, id, name FROM member;

UPDATE member SET name = 'Cyrus' WHERE id = 3;
SELECT ctid, id, name FROM member;
```

> [!question] Predict both outputs  
> List the ids in order for each `SELECT`. For an `UPDATE`, PostgreSQL writes a **new copy** of the row and leaves the old one for later cleanup (the reason comes in the transactions chapter).

> [!check]- Answer & Why  
> First: `(0,1) 3`, `(0,2) 1`, `(0,3) 2`. The order is 3, 1, 2, not sorted by key.
>
> Second: `(0,2) 1`, `(0,3) 2`, `(0,4) 3`. The new copy of row 3 took a new slot. It now appears last although its key did not change.
>
> **Repair:** the output followed physical position in this small table. Only `ORDER BY` guarantees an order. `ctid` can change, so never use it as a row's identity. Use the key.

#### Misconception 2: "Every value is stored inside its row, whatever its size"

In this script, `repeat` copies a string, and the second insert glues 320 random 32-character strings together. The size query reports the bytes used by the table's TOAST table.

```sql
DROP TABLE IF EXISTS note;
CREATE TABLE note (id int, body text);

INSERT INTO note VALUES (1, repeat('x', 10000));
SELECT pg_relation_size(reltoastrelid) AS toast_bytes
FROM pg_class WHERE oid = 'note'::regclass;

INSERT INTO note
SELECT 2, string_agg(md5(random()::text), '')
FROM generate_series(1, 320);
SELECT pg_relation_size(reltoastrelid) AS toast_bytes
FROM pg_class WHERE oid = 'note'::regclass;
```

> [!question] Predict both sizes  
> Both values are about 10,000 bytes long. Will `toast_bytes` be zero or nonzero after each insert?

> [!check]- Answer & Why  
> First: **0**. Thousands of identical characters compress so well that the value stays inside the row.
>
> Second: **nonzero**, expected 16384 (two pages). Random text barely compresses, so it is cut into chunks and moved out.
>
> **Repair:** where a value lives depends on the row's total width, how well the value compresses and the column's storage setting. Its length alone does not decide.

On compression methods: PostgreSQL 19 uses the faster `lz4` method by default when built with LZ4 support. Older releases default to `pglz`. [postgresql](https://postgresql.org/about/news/postgresql-19-released-3449)

#### Boundary conditions

- **MySQL InnoDB is different.** Its ordinary tables are not heaps. Rows live in the leaves of a B+tree (a sorted tree, Chapter 5) organised by primary key. InnoDB can also store long values outside the row, by its own rules.
- **Sorting on request is not maintenance.** PostgreSQL can rewrite a table in a chosen order (`CLUSTER`, or `REPACK` in version 19), but later writes do not keep that order.
- **TOAST is not unlimited.** One value is capped at about 1 GB. A row can still be "too big" if, for example, it has a huge number of values that cannot be moved.

### Contrasting Cases

| Case | What happens | Deciding factor |
| --- | --- | --- |
| 200-byte row (non-example of TOAST) | Stored whole in the row | Under the threshold |
| 10,000 repeated `x` characters | Compressed, stays in the row | Compresses very well |
| 10,240 random characters | Moved to the TOAST table | Still too wide after trying compression |
| Two 1,200-byte random values | At least one moves | Combined row width |

| Question | PostgreSQL heap | InnoDB table (non-example of a heap) |
| --- | --- | --- |
| What decides where a row goes? | Available room | Primary key value |
| Where is id 15? | Any page | Among neighbouring keys in the tree |
| Do you still need `ORDER BY`? | Yes | Yes, SQL promises no order without it |

### Exit Check (Unassisted Production)

Close the notes above. Write each answer before opening its key.

> [!question] 1. Mechanism recall  
> Explain how PostgreSQL finds room for a new row, and why a wrong free space map entry does not cause one row to overwrite another.

> [!check]- Answer & Why  
> It tries the page it last used, then asks the map for a page with enough room, then checks the last page or extends the file. Before writing, it checks the **actual page**. The map only suggests where to look, and the page itself decides whether the row fits.

> [!question] 2. Discrimination  
> True or false, with a reason:  
> (a) A 3,000-byte `text` value is always moved out of line.  
> (b) A row whose columns are each under 2,000 bytes never triggers TOAST.  
> (c) Rows inserted later are always on later pages.

> [!check]- Answer & Why  
> All three are **false**.  
> (a) Compression may shrink it enough to stay in the row.  
> (b) The threshold is about total row width.  
> (c) Reclaimed room on an early page can receive a newer row.

> [!question] 3. Novel transfer  
> `event(id, level, payload)` stores a `payload` of about 30,000 incompressible bytes per row. Old rows are deleted and vacuumed regularly. There is no extra lookup structure on `level`.
>
> 1. Compare what `SELECT id FROM event WHERE level = 'error'` and `SELECT * FROM event WHERE level = 'error'` must read.
> 2. A teammate says the last row returned by `SELECT * FROM event` is the newest. Judge this.

> [!check]- Answer & Why
>
> 1. Both walk **every main heap page**, because matching rows could be anywhere. The first never needs the payload, so it need not fetch TOAST chunks. The second must also fetch the chunks for each matching row, about $\lceil 30000/1996 \rceil = 16$ per row.
> 2. **Wrong.** Vacuumed space on early pages gets reused, and no order was requested. The table needs a column recording creation time, and the query must sort by it.

> [!question] 4. Spiral link: relations and keys, plus production  
> A relation is a set of tuples. Explain how a heap fits that definition and what a primary key does or does not promise. Then write, from memory, a query on `member` that shows each row's record id, listed by ascending `id`.

> [!check]- Answer & Why  
> A set has no order, so the database is free to place rows wherever there is room. A primary key promises each row a unique, non-null identifier. It does not promise a storage position or an output order.
>
> 
>
```sql
SELECT ctid, id, name
FROM member
ORDER BY id;
```
>
> `ORDER BY` adds order to the result. It does not rearrange the heap, so the `ctid` values may look shuffled.

### Retention Anchors

**Primitives**

- Heap file: pages of unordered rows.
- Free space map: a rounded, approximate hint about room.
- TOAST: compress, or chunk into a side table and keep a pointer.

**Causal edges**

- No required order → a row can go wherever it fits.
- No order to exploit → a full search without a lookup structure reads every page.
- No row spanning pages → wide values must shrink or move.
- Value moved out → it is fetched only when needed.

**Refuted**

- ~~The primary key keeps the heap sorted.~~ Keys identify rows, and `ORDER BY` orders results.
- ~~Every value sits inside its row.~~ Large values may be compressed or stored elsewhere.

**Boundary:** this is the PostgreSQL heap model. InnoDB keeps rows in the primary key's B+tree.
