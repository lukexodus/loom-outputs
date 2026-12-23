## Grids on Paper: Shape, Indices, Row-Major Order

### Advance Organizer

**Where this sits:** Chapter 0, unit 9 of 72. Images, tables of measurements and matrices are all grids. The array work later in this course depends on knowing where each grid cell lives.

**What you already have:**

- From "Bytes in Memory": memory is **one line** of numbered byte slots, and a stored number occupies a fixed count of them.
- From algebra: you can rearrange $p = 4r + 2$ into $r = (p - 2)/4$.

**The problem solved:** a grid has two directions (down and across), but memory has only one. You need a rule that translates between them, in both directions.

**Words used in this unit:**

| Word | Plain meaning |
| --- | --- |
| Grid | A rectangle of cells in which every row has the same length |
| Row | A horizontal line of cells |
| Column | A vertical line of cells |
| Shape | The size of a grid, written (number of rows, number of columns) |
| Index | A number that says which row, column or box you mean |
| Flat position | A cell's box number after the grid is laid out in one line |

This unit uses no array library. The code needs only `def`, `for` with `range`, `//`, `%` and `assert`.

### Entry Prediction

> [!question] Commit before reading on  
> A grid has shape (3, 4). Its rows are copied one after another into a single line of boxes, and the first box is numbered 0.
>
> 1. Is the grid 3 cells wide or 3 cells tall?
> 2. Which box number receives the cell in row 2, column 1, counting rows and columns from 0?
>
> Write both answers down.

> [!check]- Answer & Why  
> The grid is **3 cells tall** (3 rows) and 4 cells wide. The cell lands in **box 9**.
>
> Rows 0 and 1 come first. Each holds 4 cells, so they fill 8 boxes (numbers 0 to 7). Row 2 starts at box 8, and column 1 is one step further: box 9.
>
> - If you got **7**, you multiplied by the number of rows (3) instead of the length of a row (4).
> - If you got **4 or 5**, you treated "row 2" as the second row. Counting from 0, row 2 is the third row.

### Concrete-to-Abstract Model

#### Concrete: a seating chart

A small room has 3 rows of seats with 4 seats in each row. Each seat holds one person, named by a letter.

|  | col 0 | col 1 | col 2 | col 3 |
| --- | --- | --- | --- | --- |
| **row 0** | A | B | C | D |
| **row 1** | E | F | G | H |
| **row 2** | I | J | K | L |

The **shape** is (3, 4): rows first, columns second. The number of cells is $3 \times 4 = 12$.

A cell's address is written (row, column), also rows first. Both numbers start at **0**, because an index counts **how many steps you are past the start**.

| Everyday phrase | Index |
| --- | --- |
| first row | row 0 |
| second row | row 1 |
| third (last) row | row 2 |
| first column | column 0 |
| fourth (last) column | column 3 |

So G, in the second row and third column, is at (1, 2). The largest valid row index is one less than the number of rows. The same holds for columns.

#### Representational: unroll the grid into a line

**Row-major order** means: copy all of row 0, then all of row 1, then all of row 2.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 270" width="100%" role="img">  
<title>Row-major unrolling of a (3, 4) grid (svg_diagram)</title>  
<g fill="`#4c78a8`" fill-opacity="0.3"><rect x="180" y="40" width="240" height="36" /><rect x="24" y="200" width="184" height="36" /></g>  
<g fill="`#f58518`" fill-opacity="0.3"><rect x="180" y="76" width="240" height="36" /><rect x="208" y="200" width="184" height="36" /></g>  
<g fill="`#54a24b`" fill-opacity="0.3"><rect x="180" y="112" width="240" height="36" /><rect x="392" y="200" width="184" height="36" /></g>  
<g fill="none" stroke="currentColor" stroke-width="1">  
<path d="M180 40H420M180 76H420M180 112H420M180 148H420M180 40V148M240 40V148M300 40V148M360 40V148M420 40V148" />  
<path d="M24 200H576M24 236H576M24 200V236M70 200V236M116 200V236M162 200V236M208 200V236M254 200V236M300 200V236M346 200V236M392 200V236M438 200V236M484 200V236M530 200V236M576 200V236" />  
</g>  
<g fill="none" stroke="currentColor" stroke-width="3"><rect x="300" y="76" width="60" height="36" /><rect x="300" y="200" width="46" height="36" /></g>  
<g fill="currentColor" font-family="sans-serif" font-size="14" text-anchor="middle">  
<text x="210" y="30">col 0</text><text x="270" y="30">col 1</text><text x="330" y="30">col 2</text><text x="390" y="30">col 3</text>  
<text x="145" y="63">row 0</text><text x="145" y="99">row 1</text><text x="145" y="135">row 2</text>  
<text x="210" y="63">A</text><text x="270" y="63">B</text><text x="330" y="63">C</text><text x="390" y="63">D</text>  
<text x="210" y="99">E</text><text x="270" y="99">F</text><text x="330" y="99">G</text><text x="390" y="99">H</text>  
<text x="210" y="135">I</text><text x="270" y="135">J</text><text x="330" y="135">K</text><text x="390" y="135">L</text>  
<text x="47" y="223">A</text><text x="93" y="223">B</text><text x="139" y="223">C</text><text x="185" y="223">D</text><text x="231" y="223">E</text><text x="277" y="223">F</text><text x="323" y="223">G</text><text x="369" y="223">H</text><text x="415" y="223">I</text><text x="461" y="223">J</text><text x="507" y="223">K</text><text x="553" y="223">L</text>  
<text x="47" y="254">0</text><text x="93" y="254">1</text><text x="139" y="254">2</text><text x="185" y="254">3</text><text x="231" y="254">4</text><text x="277" y="254">5</text><text x="323" y="254">6</text><text x="369" y="254">7</text><text x="415" y="254">8</text><text x="461" y="254">9</text><text x="507" y="254">10</text><text x="553" y="254">11</text>  
<text x="300" y="180">lay rows end to end; numbers below are flat positions</text>  
</g>  
</svg>

The outlined cell G is at (1, 2) in the grid and at flat position 6 in the line.

#### Abstract: from address to position

To reach (row, col) in the line:

1. Skip every complete row before yours. There are `row` of them.
2. Each complete row is as long as the **number of columns**, `n_cols`.
3. Then step `col` boxes into your own row.

$$
\text{position} = \text{row} \times n_{\text{cols}} + \text{col}
$$

For G: $1 \times 4 + 2 = 6$.

#### Abstract: from position back to address

Position 6 is in a grid whose rows are 4 long. Ask two questions:

- How many **complete** rows fit before it? `6 // 4` gives 1, so the row is 1.
- How many boxes are **left over**? `6 % 4` gives 2, so the column is 2.

Why not just rearrange the equation? Rearranging gives $\text{row} = (\text{position} - \text{col}) / n_{\text{cols}}$, which still contains the unknown `col`. One equation has two unknowns. The extra rule $0 \le \text{col} < n_{\text{cols}}$ is what leaves exactly one answer, and `//` and `%` find it.

```mermaid
flowchart LR
    A["Address<br/>row = 1, col = 2"] -->|"position = row * n_cols + col"| B["Flat position<br/>6"]
    B -->|"row = position // n_cols<br/>col = position % n_cols"| A
```

#### The invariant

An **invariant** is a statement that stays true in every valid case. For shape $(n_{\text{rows}}, n_{\text{cols}})$:

| Quantity | Allowed values or rule |
| --- | --- |
| row | $0$ to $n_{\text{rows}} - 1$ |
| col | $0$ to $n_{\text{cols}} - 1$ |
| position | $0$ to $n_{\text{rows}} \times n_{\text{cols}} - 1$ |
| right neighbour (same row) | position $+ 1$ |
| neighbour below | position $+ n_{\text{cols}}$ |

The range rules matter. In shape (3, 4), the address (0, 5) does not exist, yet the formula returns $0 \times 4 + 5 = 5$. That is the box belonging to (1, 1). No error appears, only a wrong answer.

#### Connecting to bytes

Position counts **cells**, not bytes. Suppose each cell is a 64-bit floating-point number, which takes 8 bytes, and the grid is packed into one unbroken block starting at byte 0:

$$
\text{starting byte} = \text{position} \times 8
$$

G at position 6 occupies bytes 48 to 55. NumPy, a library introduced later, stores its grids in row-major order by default.

### Worked -> Faded Practice + Misconception Repair

#### Worked example 1: both directions by hand

**Task:** in shape (4, 5), find the position of (2, 3), then recover the address.

| Step | Work | Why |
| --- | --- | --- |
| 1. Read the shape | 4 rows, 5 columns | Rows come first |
| 2. Check the address | row 2 is within 0 to 3; col 3 is within 0 to 4 | The formula does not check this for you |
| 3. Skip full rows | $2 \times 5 = 10$ | Two earlier rows, each 5 long |
| 4. Step into the row | $10 + 3 = 13$ | Column 3 is three steps past the row's start |
| 5. Recover the row | `13 // 5` is 2 | Two complete rows fit in 13 |
| 6. Recover the column | `13 % 5` is 3 | Three boxes remain |

**Check on a drawn grid** filled with flat positions:

|  | col 0 | col 1 | col 2 | col 3 | col 4 |
| --- | --- | --- | --- | --- | --- |
| **row 0** | 0 | 1 | 2 | 3 | 4 |
| **row 1** | 5 | 6 | 7 | 8 | 9 |
| **row 2** | 10 | 11 | 12 | **13** | 14 |
| **row 3** | 15 | 16 | 17 | 18 | 19 |

#### Worked example 2: a runnable module

Save this as `grid.py` and run `python grid.py`.

```python
def flat_position(row, col, n_rows, n_cols):
    assert 0 <= row and row < n_rows, "row out of range"
    assert 0 <= col and col < n_cols, "col out of range"
    return row * n_cols + col

def row_of(position, n_cols):
    return position // n_cols

def col_of(position, n_cols):
    return position % n_cols

def check_round_trip(n_rows, n_cols):
    for row in range(n_rows):
        for col in range(n_cols):
            position = flat_position(row, col, n_rows, n_cols)
            assert row_of(position, n_cols) == row
            assert col_of(position, n_cols) == col

check_round_trip(3, 4)
check_round_trip(4, 5)
print(flat_position(2, 3, 4, 5))
print(row_of(13, 5))
print(col_of(13, 5))
print("round trips passed")
```

Output:

```plaintext
13
2
3
round trips passed
```

`check_round_trip` has a loop inside a loop. For **each** row, the inner loop runs through **every** column. The first few passes for shape (3, 4):

| row | col | position |
| --- | --- | --- |
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 0 | 2 | 2 |
| 0 | 3 | 3 |
| 1 | 0 | 4 |

The column changes fastest, so the positions come out as 0, 1, 2, 3, 4. That visiting order is row-major order.

#### Faded practice 1: address to position

> [!question] Fill the blanks: shape (5, 3), address (3, 1)
>
> 1. Range check: row 3 is within 0 to 4, and col 1 is within 0 to 2.
> 2. Full rows to skip: 3, each ___ cells long, for ___ cells.
> 3. Position: ___

> [!check]- Answer & Why  
> Each row is **3** long, so skip **9** cells. The position is $9 + 1 = $ **10**.
>
> A row's length is the number of columns, the second number in the shape. Using 5 gives $3 \times 5 + 1 = 16$, which cannot be right: a grid of 15 cells ends at position 14.

#### Faded practice 2: position to address

> [!question] Fill the blanks: shape (4, 6), position 17
>
> 1. row = 17 ___ ___ = ___
> 2. col = 17 ___ ___ = ___
> 3. Check by going forward again.

> [!check]- Answer & Why  
> row = `17 // 6` = **2** and col = `17 % 6` = **5**. Check: $2 \times 6 + 5 = 17$.
>
> Both operations use 6, the row length. `//` counts the full rows and `%` gives what is left inside the next row.

#### Shape debugging: find the planted bug

> [!question] This function has one wrong name in it
>
> 
>
```python
def flat_position(row, col, n_rows, n_cols):
    return row * n_rows + col
```
>
> For shape (3, 4), find two different addresses that receive the same position. Then say which kind of grid would hide the bug completely.

> [!check]- Answer & Why  
> (0, 3) gives $0 \times 3 + 3 = 3$, and (1, 0) gives $1 \times 3 + 0 = 3$. Two seats claim one box.
>
> The multiplier must be `n_cols`. Using 3 makes row 1 start one box too early, on top of the end of row 0.
>
> A **square** grid, such as (4, 4), hides the bug because `n_rows` equals `n_cols`. Test with a shape whose two numbers differ.

#### Misconception 1: "Shape (3, 4) means 3 columns and 4 rows"

It means **3 rows and 4 columns**. This mistake survives because both readings give 12 cells, so counting cells never exposes it. The addresses do:

|  | Shape (3, 4) | Shape (4, 3) |
| --- | --- | --- |
| Picture | 3 tall, 4 wide | 4 tall, 3 wide |
| Cells | 12 | 12 |
| Position of (2, 1) | $2 \times 4 + 1 = 9$ | $2 \times 3 + 1 = 7$ |
| Does (2, 3) exist? | Yes, the last cell | No, there is no column 3 |

**Repair:** shape and address use the same order, **down first, then across**.

#### Misconception 2: "Index 1 is the first element"

Index **0** is the first. An index is the number of steps from the start, and the first element is zero steps away.

In the seating chart, (1, 1) is F, not A. The formula agrees: $1 \times 4 + 1 = 5$, while the first box is 0.

**Repair:** when a sentence says "2nd row, 3rd column", subtract 1 from each before calculating: (1, 2).

#### Boundary: row-major is one convention

A **convention** is an agreed choice that could have been made differently. **Column-major** order copies column 0 first, top to bottom, then column 1, and so on. The seating chart becomes:

`A E I B F J C G K D H L`

$$
\text{position} = \text{col} \times n_{\text{rows}} + \text{row}
$$

G at (1, 2) moves to $2 \times 3 + 1 = 7$.

|  | Row-major | Column-major |
| --- | --- | --- |
| Adjacent in the line | left and right neighbours | upper and lower neighbours |
| Right neighbour | position $+ 1$ | position $+ n_{\text{rows}}$ |
| Neighbour below | position $+ n_{\text{cols}}$ | position $+ 1$ |
| Examples | C arrays, NumPy default | Fortran, MATLAB, R, Julia |

The row-major formula also stops applying if rows have unequal lengths, if there are gaps between rows, or if a system counts from 1.

### Exit Check (Production & Transfer)

Close the sections above before answering.

> [!question] 1. Explain the cause  
> Why does the row-major formula multiply `row` by `n_cols`? And is position $+ 1$ **always** the right-hand neighbour?

> [!check]- Answer & Why  
> Reaching a row means skipping all earlier rows in full. Each row contains one cell per column, so each skip is `n_cols` boxes long.
>
> Position $+ 1$ is the right-hand neighbour **only if the cell is not in the last column**. In shape (3, 4), position 3 is (0, 3). Position 4 is (1, 0), the start of the next row. The line has no marker where one row ends.

> [!question] 2. Produce from a blank file  
> Create `seats.py` without copying. Write:
>
> - `position_of(row, col, n_rows, n_cols)`, rejecting addresses outside the grid.
> - `row_of(position, n_cols)` and `col_of(position, n_cols)`.
> - `below(position, n_rows, n_cols)`, returning the flat position of the cell directly underneath. It must reject positions outside the grid and cells in the last row.
>
> Add `assert` lines that test shape (3, 4), then run `python seats.py`.

> [!check]- Answer & Why
>
> 
>
```python
def position_of(row, col, n_rows, n_cols):
    assert 0 <= row and row < n_rows, "row out of range"
    assert 0 <= col and col < n_cols, "col out of range"
    return row * n_cols + col


def row_of(position, n_cols):
    return position // n_cols


def col_of(position, n_cols):
    return position % n_cols


def below(position, n_rows, n_cols):
    assert 0 <= position and position < n_rows * n_cols, "outside grid"
    assert row_of(position, n_cols) < n_rows - 1, "no cell below"
    return position + n_cols


assert position_of(2, 1, 3, 4) == 9
assert row_of(9, 4) == 2
assert col_of(9, 4) == 1
assert below(1, 3, 4) == 5
assert below(7, 3, 4) == 11
print("all checks passed")
```
>
> Moving down one row keeps the column and adds one full row length, `n_cols`. The second `assert` in `below` is needed because position 8 is in the last row, and $8 + 4 = 12$ is past the final position 11.
>
> To see a rejection, temporarily add `below(8, 3, 4)`. The traceback should end in `AssertionError: no cell below`.

> [!question] 3. Transfer: an image  
> A grey image has shape (480, 640), stored row-major, one cell per pixel (picture dot).
>
> 1. What is the flat position of the pixel at (10, 25)?
> 2. What address is at position 1285?
> 3. If each pixel takes 8 bytes, at which byte does pixel (10, 25) start?

> [!check]- Answer & Why
>
> 1. $10 \times 640 + 25 = $ **6425**. Ten full rows of 640 come first.
> 2. `1285 // 640` is 2 and `1285 % 640` is 5, so **(2, 5)**.
> 3. $6425 \times 8 = $ **51400**. Position counts pixels, so multiply by the bytes per pixel to get bytes.
>
> The image is 480 pixels tall and 640 wide, because rows come first.

> [!question] 4. Shape debugging: recover a lost shape  
> A row-major grid has 30 cells. You observe that the cell at address (2, 0) is at flat position 12. What is the shape?

> [!check]- Answer & Why  
> Put the facts into the formula: $12 = 2 \times n_{\text{cols}} + 0$, so $n_{\text{cols}} = 6$. Then $n_{\text{rows}} = 30 / 6 = 5$. The shape is **(5, 6)**.
>
> The first cell of row 2 sits after exactly two full rows, which reveals the row length. Answering (6, 5) swaps the order and would put (2, 0) at position 10.

**Pass condition:** all four answered without looking back, and `seats.py` runs cleanly. If question 2 failed, delete the file and write it again from blank after a short break.

### Retention Anchors

**Core primitives**

- Shape = (number of rows, number of columns).
- Address = (row, column), both starting at 0.
- `position = row * n_cols + col`
- `row = position // n_cols`
- `col = position % n_cols`

**Causal edges**

- Rows are laid end to end → each skipped row costs `n_cols` boxes.
- `col` is always smaller than `n_cols` → `//` and `%` recover one unique address.
- The formula does not check ranges → a bad address can silently land on another cell.
- Cells have a fixed byte size → starting byte = position × bytes per cell, counted from the grid's first byte.

**Boundary conditions**

- Valid positions run from 0 to `n_rows * n_cols - 1`.
- Position $+ 1$ wraps to the next row after the last column.
- Column-major order uses `col * n_rows + row`, making vertical neighbours adjacent.
- Square grids can hide a swapped `n_rows` and `n_cols`, so test with unequal sides.
