## A Row as Bytes

### Advance Organizer

**Where you are.** You have spent the course so far on what a row *means*: tuples, NULL, keys, queries. Chapter 4 is about where rows *physically live*. This is the first unit, and it looks at one row only: the exact bytes PostgreSQL writes for it.

**Two refreshers.**

- *Bytes, blocks and the price of a trip (ch00.it04):* storage moves data in fixed-size blocks, so the fewer bytes each row costs, the more rows ride along on every trip.
- *NULL and three-valued logic (ch01.it03):* NULL means "no value here", and a comparison against it gives UNKNOWN.

**The problem this unit solves.** Two tables with the same columns and the same data can take different amounts of space. A column of type `int8` does not cost "8 bytes" in any simple way. To estimate a table's size, or to explain why one table is bigger than its twin, you need to lay a row out byte by byte.

**Three new ideas.**

1. The **tuple header** (fixed bookkeeping at the front of every row) and the **null bitmap** (one bit per column saying whether it is NULL).
2. A **variable-length field** (a value whose size differs from row to row, so it carries its own length).
3. **Alignment padding** (unused filler bytes inserted so a value starts at a convenient offset).

**Scope.** These details are PostgreSQL's. Other engines encode rows differently, as the boundary section at the end explains.

> [!question] Entry Prediction  
> Two tables are created:  
> `loose (c bool, a int8, d bool, b int8)` and `tight (a int8, b int8, c bool, d bool)`.  
> One row with the same values is inserted into each. A `bool` is 1 byte and an `int8` is 8 bytes, so the declared widths add up to $1+8+1+8 = 18$ bytes.  
> (1) Do you predict the rows are 18 bytes, or something else? (2) Will `loose` and `tight` have the same size? Commit to numbers before reading on.

> [!check]- Answer & Why  
> Neither row is 18 bytes. Both carry a 24-byte header before any column data, so the floor is 24 + 18 = 42. `tight` is exactly **42** bytes. `loose` is **56** bytes, because 14 bytes of padding are forced between its columns. The order of the columns changes the size even though the data is identical. The rest of the unit shows why.

### Concrete-to-Abstract Model

#### Step 1: a runnable experiment

Use your disposable database. In `psql`, run:

```sql
CREATE TABLE loose (c bool, a int8, d bool, b int8);
CREATE TABLE tight (a int8, b int8, c bool, d bool);
INSERT INTO loose VALUES (true, 1, true, 2);
INSERT INTO tight VALUES (1, 2, true, true);
SELECT pg_column_size(l.*) AS loose_bytes FROM loose l;
SELECT pg_column_size(t.*) AS tight_bytes FROM tight t;
```

`pg_column_size(t.*)` reports the byte length of the whole row. On a typical 64-bit PostgreSQL build you should see 56 and 42. This 8-byte alignment is a 64-bit-build detail.

#### Step 2: the structural picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 210" role="img" aria-label="(svg_diagram) Byte layout of two rows with identical data but different column order" font-family="sans-serif" font-size="11">  
<title>(svg_diagram) Byte layout: loose = 56 bytes, tight = 42 bytes</title>  
<rect x="0" y="0" width="600" height="210" fill="`#ffffff`" />  
<text x="20" y="30" fill="#111">loose (c bool, a int8, d bool, b int8): 56 bytes</text>  
<rect x="20" y="50" width="240" height="40" fill="`#cfd8dc`" stroke="#333" />  
<text x="140" y="75" text-anchor="middle" fill="#111">header (24 B)</text>  
<rect x="260" y="50" width="10" height="40" fill="`#90caf9`" stroke="#333" />  
<text x="265" y="44" text-anchor="middle" fill="#111">c</text>  
<rect x="270" y="50" width="70" height="40" fill="`#ffcdd2`" stroke="#333" />  
<text x="305" y="75" text-anchor="middle" fill="#111">7 pad</text>  
<rect x="340" y="50" width="80" height="40" fill="`#a5d6a7`" stroke="#333" />  
<text x="380" y="75" text-anchor="middle" fill="#111">a int8</text>  
<rect x="420" y="50" width="10" height="40" fill="`#90caf9`" stroke="#333" />  
<text x="425" y="44" text-anchor="middle" fill="#111">d</text>  
<rect x="430" y="50" width="70" height="40" fill="`#ffcdd2`" stroke="#333" />  
<text x="465" y="75" text-anchor="middle" fill="#111">7 pad</text>  
<rect x="500" y="50" width="80" height="40" fill="`#a5d6a7`" stroke="#333" />  
<text x="540" y="75" text-anchor="middle" fill="#111">b int8</text>  
<text x="20" y="106" fill="#111">0</text>  
<text x="260" y="106" text-anchor="middle" fill="#111">24</text>  
<text x="580" y="106" text-anchor="end" fill="#111">56</text>  
<text x="20" y="130" fill="#111">tight (a int8, b int8, c bool, d bool): 42 bytes</text>  
<rect x="20" y="145" width="240" height="40" fill="`#cfd8dc`" stroke="#333" />  
<text x="140" y="170" text-anchor="middle" fill="#111">header (24 B)</text>  
<rect x="260" y="145" width="80" height="40" fill="`#a5d6a7`" stroke="#333" />  
<text x="300" y="170" text-anchor="middle" fill="#111">a int8</text>  
<rect x="340" y="145" width="80" height="40" fill="`#a5d6a7`" stroke="#333" />  
<text x="380" y="170" text-anchor="middle" fill="#111">b int8</text>  
<rect x="420" y="145" width="10" height="40" fill="`#90caf9`" stroke="#333" />  
<text x="425" y="139" text-anchor="middle" fill="#111">c</text>  
<rect x="430" y="145" width="10" height="40" fill="`#90caf9`" stroke="#333" />  
<text x="435" y="139" text-anchor="middle" fill="#111">d</text>  
<text x="20" y="201" fill="#111">0</text>  
<text x="260" y="201" text-anchor="middle" fill="#111">24</text>  
<text x="440" y="201" text-anchor="end" fill="#111">42</text>  
</svg>

Pink boxes are padding. They hold no data, but they are still bytes in the row.

#### Step 3: the three ideas, stated precisely

**1. Header and null bitmap.** Every row starts with 23 bytes of fixed bookkeeping. It records which transactions created and removed the row (you will need this in the MVCC chapters), how many columns the row has, and some flag bits. If at least one column in the row is NULL, a **null bitmap** follows the header. It has one bit per column, where 1 means "value present" and 0 means "NULL". The data area must start on a multiple of 8, so the header, including any bitmap, is rounded up:

$$
H = \begin{cases} 24 & \text{no NULLs in the row} \\ \text{roundup}_8\!\left(23 + \lceil n/8 \rceil\right) & \text{at least one NULL, } n \text{ columns} \end{cases}
$$

Here $\text{roundup}_8$ rounds up to the next multiple of 8. For 1 to 8 columns, 23 + 1 = 24, so the bitmap fits into what was already padding and costs nothing extra. At 9 columns, 23 + 2 = 25 rounds up to **32**.

**2. Variable-length field.** `text` and `varchar` values differ in size from row to row, so each stores a length prefix. For values up to 126 data bytes, the prefix is 1 byte and the value needs no alignment. So `'hi'` costs 1 + 2 = 3 bytes. Longer values use a 4-byte prefix and different rules, so this unit stays under that limit. The `n` in `varchar(n)` is a limit on what is allowed. It does not reserve space.

**3. Alignment padding.** Computers read a multi-byte number most efficiently when its starting offset is a multiple of its size. PostgreSQL enforces this by inserting filler before a value. For a value with alignment $A$ that would start at offset $o$:

$$
\text{pad}(o, A) = (A - (o \bmod A)) \bmod A
$$

| Type | Size (bytes) | Alignment (bytes) |
| --- | --- | --- |
| `bool` | 1 | 1 |
| `int2` | 2 | 2 |
| `int4`, `date` | 4 | 4 |
| `int8`, `float8`, `timestamptz` | 8 | 8 |
| `text`, `varchar` (short) | 1 + data length | none |

**Invariant:** row size = $H$ + the sum of the *present* column sizes + all padding. The columns are laid out in declared order. PostgreSQL never reorders them for you.

> [!note] Footprint versus size  
> When rows are stored one after another, each row begins on a multiple of 8. So a 42-byte row effectively occupies 48 bytes of room. With an 8192-byte block and ignoring the block's own bookkeeping (next unit), that is roughly $8192/56 \approx 146$ rows for `loose` versus $8192/48 \approx 170$ rows for `tight`. That is about 16% more rows per trip to storage, from reordering alone.

### Worked → Faded Practice + Misconception Repair

#### Worked example: one table, three rows

```sql
CREATE TABLE ev (id int4, score int8, note text);
```

Walk each row left to right. At each present column, compute the padding with $\text{pad}(o, A)$, then place the value.

**Row 1: `(1, 100, 'hi')`, no NULLs, so $H = 24$.**

| Column | Offset $o$ | Align | Pad | Bytes occupied | Next offset |
| --- | --- | --- | --- | --- | --- |
| header | 0 | n/a | n/a | 0–23 | 24 |
| `id` int4 | 24 | 4 | 0 | 24–27 | 28 |
| `score` int8 | 28 | 8 | 4 | 32–39 | 40 |
| `note` | 40 | none | 0 | 40–42 (1 prefix + 2 data) | 43 |

Size **43**. The declared widths and data (4 + 8 + 2) add up to just 14.

**Row 2: `(1, 100, NULL)`.** A NULL exists, so there is a bitmap. With 3 columns it is 1 byte, holding the bits for (present, present, NULL). $H = \text{roundup}_8(23+1) = 24$, the same as before. `id` sits at 24–27, then 4 bytes of padding, then `score` at 32–39. `note` is NULL and contributes zero bytes. Size **40**.

**Row 3: `(NULL, 100, 'hi')`.** Again $H = 24$. `id` is absent, so `score` starts at offset 24, which is already a multiple of 8, so there is no padding. `note` takes bytes 32–34. Size **35**, which is 8 bytes smaller than Row 1. The NULL removed the 4-byte `id` *and* the 4 padding bytes that existed only to carry the next value past it.

You can check all three with `pg_column_size`.

#### Faded step

> [!question] Your turn  
> Compute the size of `(7, NULL, 'hi')` in `ev`. Fill in: header $H$ = ?; `id` occupies bytes ?–?; padding before `note` = ?; `note` occupies ? bytes; total = ?

> [!check]- Answer & Why  
> $H = 24$ (one NULL, 3 columns, so a 1-byte bitmap fits in the padding). `id` takes bytes 24–27, ending at offset 28. `score` is NULL, so it takes nothing and forces no padding. `note` has no alignment requirement, so it starts right at 28 and takes 3 bytes (28–30). The total is **31**. The padding in Row 1 existed only because an `int8` followed the `int4`. Remove the `int8` and the padding disappears.

#### Misconception repair

**Myth 1: "A row occupies the sum of its declared column widths."**  
Refuted by the experiment: 18 declared bytes became 42 (best order) or 56 (worst). Three things make the sum wrong: a 24-byte header, alignment padding, and variable-length values that cost only what they contain. A `varchar(1000)` holding `'hi'` still costs 3 bytes. The one trap running the other way is `char(n)`, which pads its value with blanks up to $n$ characters, so there the declared width really is paid.

**Myth 2: "A NULL column takes the same space as a value."**  
Refuted by Rows 2 and 3. A NULL stores **zero data bytes**, only a 0 bit in the bitmap, so `IS NULL` is answered by reading one bit. This extends your ch01.it03 picture of NULL as "missing value": at the byte level, missing literally means *absent*. NULL is also not an empty string or a zero. `''` costs 1 byte (just the length prefix), and an `int4` zero costs 4 bytes plus any padding.

NULLs are not always free, though. The bitmap hides inside the header's padding only up to 8 columns. Crossing to 9 columns with a NULL present grows the header from 24 to 32 bytes, a cost of 8.

### Exit Check (Production & Transfer)

> [!question] Causal explanation  
> Without looking back, explain in your own words *why* reordering columns can shrink a row, and state the ordering rule of thumb that follows. Also say why variable-length columns are best placed last.

> [!check]- Answer & Why  
> Each value must start at an offset that is a multiple of its alignment. If a narrow column (say a 1-byte `bool`) comes right before a wide-alignment column (an `int8`), the engine inserts up to $A - 1$ bytes of padding to reach the next valid offset. Padding is wasted space that the data does not need. Putting the widest-alignment columns first (8-byte types, then 4-byte, then 2-byte, then 1-byte) keeps each value landing on an offset it already satisfies, so little or no padding is created. Variable-length columns go last because their size differs per row. Anything fixed-width placed after them would start at an unpredictable offset and need an unpredictable amount of padding. The data is the same either way. Only the gaps change.

> [!question] Novel application  
> Table: `events (is_ok bool, created timestamptz, qty int2, id int8, tag text)`, with one row `(true, <a timestamp>, 5, 99, 'ab')`, no NULLs.  
> (a) What is the row size in the declared order?  
> (b) What is the size in the best order, and what is that order?  
> (c) A second table `w` has 9 `int8` columns. Compare the size of a row with all 9 values present against a row where the 9th is NULL.

> [!check]- Answer & Why  
> **(a) 59 bytes.** $H = 24$. `is_ok` takes 1 byte (24), ending at 25. `created` needs alignment 8, so pad 7, and it occupies 32–39. `qty` (align 2) takes 40–41. `id` needs alignment 8, so pad 6 (42 to 48), and it occupies 48–55. `tag` is `'ab'`, which takes 3 bytes (56–58). Total: 24+1+7+8+2+6+8+3 = 59.
>
> **(b) 46 bytes**, with the order `created, id, qty, is_ok, tag`. `created` takes 24–31 and `id` 32–39, with no padding. `qty` takes 40–41 and `is_ok` takes 42. The short `tag` takes 43–45 and needs no alignment. Total 46, a saving of 13 bytes.
>
> **(c) Both are 96 bytes.** All 9 present: no bitmap, $H = 24$, and 9 × 8 = 72 data bytes, so 24 + 72 = 96. With the 9th NULL: a NULL exists and $n = 9$, so the bitmap is 2 bytes and $H = \text{roundup}_8(23+2) = 32$. The data is 8 × 8 = 64 bytes, so 32 + 64 = 96. The NULL saved 8 data bytes but pushed the header up by 8, so the net saving is zero. This is the 9th-column cliff in action.

### Retention Anchors

**Core primitives**

- Row size $= H + \text{present column bytes} + \text{padding}$. $H$ is 24 with no NULLs, and $\text{roundup}_8(23 + \lceil n/8 \rceil)$ with any NULL.
- A NULL costs 0 data bytes and 1 bitmap bit. A short `text` value costs 1 + its length with no alignment. Fixed-width types cost their size plus any padding before them.
- $\text{pad}(o, A) = (A - (o \bmod A)) \bmod A$. Use this to trace any row by hand.

**Causal edges**

- Alignment rule → padding whenever a wide type follows a narrow one → column order changes size.
- Fewer bytes per row → more rows per fixed-size block → fewer trips to storage.
- The bitmap exists only when a NULL does → it fits inside header padding up to 8 columns → at 9 columns it can cost 8 more bytes.
- Dropping a value (NULL) can remove the padding that existed only to carry the next value past it.

**Boundary conditions**

- Everything here is **PostgreSQL-specific** and assumes a typical 64-bit build with 8-byte maximum alignment.
- The model covers short variable-length values (up to 126 data bytes). Very large values follow different rules, covered later in the chapter.
- Other engines differ. For example, SQLite stores values with compact variable-width integer encodings and no alignment padding, so these byte counts would not transfer.
- Your estimate covers only the row's own bytes. How rows are placed inside a block, and what bookkeeping the block itself adds, is the subject of the next unit, **ch04.it02**.
