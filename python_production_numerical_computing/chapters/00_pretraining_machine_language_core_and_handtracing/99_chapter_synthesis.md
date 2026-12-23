## Chapter 0 Synthesis: Pre-training: Machine, Language Core, and Hand-Tracing

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Terminal and working directory"] -->|"finds the file"| B["Python interpreter runs the saved script"]
    V["Virtual environment"] -->|"decides which interpreter and packages"| B
    B -->|"import loads modules for"| C["Names bound to objects"]
    C --> D["Expressions and comparisons"]
    D -->|"True or False chooses"| E["Indented branches"]
    E -->|"repeated by"| F["Loops and accumulators"]
    F -->|"packaged as"| G["Functions with return values"]
    G --> H["Sum, mean, and spread"]
    D -->|"// and % convert positions"| I["Grids in row-major order"]
    I -->|"traversed by"| F
    J["Bytes and types"] -->|"limit range and precision of"| C
    J -->|"cell size sets byte position in"| I
    F -->|"nesting controls growth of"| K["Step counts"]
    G -->|"fail with a traceback or wrong answer"| L["Hypothesis and assert"]
    L -->|"evidence guides the fix"| G
    G --> M["Blank-file gate: build from a spec"]
    H --> M
    L --> M
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure if you mix them up |
| --- | --- | --- | --- |
| Terminal (`$`) vs REPL (`>>>`) | Running files, installing packages | Trying a line of Python | `pip install` typed at `>>>` gives `SyntaxError` |
| `=` vs `==` | Binding a name | Asking whether two values are equal | `if x = 3:` is a `SyntaxError` |
| `//` vs `%` | You need the number of full groups, or the row | You need the leftover, or the column | A valid-looking but wrong cell |
| `if`/`elif` vs separate `if`s | Exactly one category should win | Several checks can all be true | Extra labels, or missed ones |
| `for` vs `while` | The range or collection is known | You stop when a condition changes | A `while` that never ends |
| `print` vs `return` | A person needs to see it | The program needs to use it | The caller receives `None` |
| `import` vs `pip install` | Loading a module that is available | Adding a package to an environment | `ModuleNotFoundError` remains |
| `==` vs `math.isclose` | Exact values such as integers and strings | Computed floats | A correct calculation looks wrong |
| Python `int` vs `uint8` | Values may grow large | Values are known to fit in 0 to 255 | Silent wrapping in fixed-width arrays |
| Mean vs standard deviation | You want the center | You want the spread around the center | Very different data sets look alike |
| Loops in sequence vs nested | Each pass over the data is independent | Every item must meet every other item or column | Predicting linear work when it is quadratic |
| Traceback vs `assert` | The program crashed and you need to locate it | You need to check an answer against hand work | A wrong answer goes unnoticed |

### Interleaved Practice Set

> [!question] Problem 1: What gets printed?  
> Trace by hand before running anything.
>
> 
>
```python
def tally(limit):
    total = 0
    count = 0
    for i in range(1, limit):
        if i % 3 == 0:
            total = total + i
        elif i % 2 == 0:
            count = count + 1
    print(total, count)

result = tally(10)
saved = result
result = 5
print(saved, result)
```

> [!check]- Answer & Why
>
> 
>
```text
18 3
None 5
```
>
> - `range(1, 10)` gives 1 to 9.
> - The multiples of 3 are 3, 6 and 9, so `total` is 18.
> - The `elif` counts 2, 4 and 8. The number 6 was already taken by the first branch.
> - `tally` has no `return`, so `result` is bound to `None`.
> - `saved` points to that same `None`. Rebinding `result` to 5 does not move `saved`.

> [!question] Problem 2: No crash, still wrong  
> A grid with 2 rows and 3 columns is stored in one list.
>
> 
>
```python
def row_mean(grid, n_rows, n_cols, row):
    total = 0
    for col in range(n_cols):
        total = total + grid[row * n_rows + col]
    return total / n_cols

scores = [2, 4, 6,
          10, 20, 30]
```
>
> 1. What does the function return for row 0 and for row 1?
> 2. Write one `assert` that exposes the bug.
> 3. Why might a test on a 3 × 3 grid miss it?

> [!check]- Answer & Why
>
> 1. Row 0 returns `4.0`, which is correct. Row 1 reads positions 2, 3 and 4, so it returns `(6 + 10 + 20) / 3 = 12.0`.
> 2. The expected value comes from hand work, `(10 + 20 + 30) / 3 = 20`:
>
>    
>
   ```python
   assert row_mean(scores, 2, 3, 1) == 20.0
   ```
>
>    The fix is `row * n_cols + col`, because each skipped row holds `n_cols` values.
> 3. In a square grid, `n_rows` equals `n_cols`, so the wrong formula gives the right positions.
>
> Testing only row 0 would also miss it, since `0 * anything` is 0.

> [!question] Problem 3: Three errors in one morning  
> Mia's project is in a folder called `project`, with its own `.venv` where she installed `requests` yesterday. Today she opens a new terminal. For each symptom, name the likely cause and one check.
>
> 1. `python report.py` says it can't open the file.
> 2. After moving into `project`, the script raises `ModuleNotFoundError: No module named 'requests'`.
> 3. With that fixed, `statistics.mean(values)` raises `AttributeError`. Her folder contains a file she named `statistics.py`.

> [!check]- Answer & Why
>
> 1. **Wrong working directory.** The relative path starts where the terminal is. Check with `pwd` and `ls`, then `cd project`.
> 2. **Environment not activated.** Activation does not carry over to a new terminal. Activate it (`source .venv/bin/activate` on macOS or Linux, `.venv\Scripts\Activate.ps1` in PowerShell), then check the interpreter:
>
>    
>
   ```text
   python -c "import sys; print(sys.executable)"
   ```
>
>    The path should be inside `.venv`. Reinstalling without checking could put the package somewhere else.
> 3. **Her file shadows the standard module.** Check `print(statistics.__file__)`. If it points to her folder, rename her file.

> [!question] Problem 4: The hidden loop
>
> 
>
```python
def mean(values):
    total = 0
    for v in values:
        total = total + v
    return total / len(values)

def sum_of_squares(values):
    result = 0
    for v in values:
        result = result + (v - mean(values)) ** 2
    return result
```
>
> How many times does `total = total + v` run for 100 values? For 200 values? Change the code so the work grows linearly.

> [!check]- Answer & Why  
> It runs **10,000** times for 100 values and **40,000** times for 200. Only one loop is visible in `sum_of_squares`, but each iteration calls `mean`, which loops again. The loops are nested, so the growth is quadratic.
>
> The mean does not change during the loop, so compute it once:
>
> 
>
```python
def sum_of_squares(values):
    m = mean(values)
    result = 0
    for v in values:
        result = result + (v - m) ** 2
    return result
```
>
> Now `total = total + v` runs 100 times for 100 values, followed by 100 iterations of the second loop.

### Novel Transfer Challenge

> [!question] The freezing greenhouse  
> A greenhouse logger takes 4 temperature readings per day. It saves each one as **tenths of a degree** in a `uint8`, so 21.4 °C is saved as 214. Two days are stored row by row:
>
> 
>
```python
log = [214, 238, 251, 226,
       219, 247,  12, 231]
```
>
> The report claims the greenhouse dropped to 1.2 °C, but the plants are fine and nothing crashed.
>
> 1. Which day and reading number (both starting at 0) is the odd value?
> 2. What was the likely true temperature, and what happened to it?
> 3. Compare the reported and true mean temperatures for that day.
> 4. Write `day_mean(log, n_cols, day)` to return degrees, with one `assert`. Would this function fix the problem?
> 5. What change would fix it?

> [!check]- Answer & Why
>
> 1. The value 12 is at position 6. `6 // 4 = 1` and `6 % 4 = 2`, so it is day 1, reading 2.
> 2. It was probably **26.8 °C**. That is 268 tenths, which does not fit in 0 to 255. It wrapped to `268 - 256 = 12`.
> 3. Reported: `(219 + 247 + 12 + 231) / 4 / 10 = 17.725 °C`. True: `(219 + 247 + 268 + 231) / 4 / 10 = 24.125 °C`.
> 4. 
>
   ```python
   import math

   def day_mean(log, n_cols, day):
       total = 0
       for slot in range(n_cols):
           total = total + log[day * n_cols + slot]
       return total / n_cols / 10

   assert math.isclose(day_mean([219, 247, 268, 231], 4, 0), 24.125)
   ```
>
>    This does **not** fix the report. The function is correct, but the stored data has already lost information: 1.2 °C and 26.8 °C are both saved as 12.
> 5. Store the readings in a wider type before they are saved. `uint16` holds 0 to 65,535, which is enough for these above-zero readings. If temperatures can go below zero, use a signed type such as `int16`.
>
> **The transferable habit:** when a result is impossible but the code runs, check the data's type and range as well as the formulas.
