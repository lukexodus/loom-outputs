## First Programs: Variables and Loops

### Advance Organizer

**Goal.** Starting from a blank file, you will write a short program that compounds a balance year after year, and you will work out every value it produces *before* you run it.

**What you bring.** In *Multipliers, Compounding and Roots*, a 10% gain became "multiply by 1.1", and three such years became three multiplications. Here you write the instruction once and have the computer repeat it.

**When this applies.** Use it when the same calculation happens again and again, and each round starts from the previous round's result: a debt, a fund, a population, a budget.

**Words you need first:**

| Term | Meaning |
| --- | --- |
| Program | A text file of instructions, normally carried out from top to bottom |
| Python 3 | The programming language used here. It must be installed (from python.org). |
| Terminal | A window where you type commands to the computer |
| Run | Tell the computer to carry out your file |

To run a program, save it as `grow.py` in your text editor, open a terminal in the same folder, and type `python3 grow.py` (on Windows, `py grow.py`).

> [!question] Entry Prediction  
> The symbol `*` means multiply. A reader who knows algebra says the third line below is impossible, because no number equals itself plus 100.
>
> 
>
```python
balance = 200
balance = 500
balance = balance + 100
print(balance)
```
>
> What appears on the screen? Write your answer down before opening the key.

> [!check]- Answer & Why  
> It shows `600`.
>
> The `=` sign in Python is an **instruction**: work out the right side, then store the result under the name on the left.
>
> - Line 1 stores 200 under `balance`.
> - Line 2 stores 500, which replaces the 200. The 200 is gone.
> - Line 3 reads the current 500, adds 100, and stores 600.
>
> Read as algebra, line 3 is nonsense. Read as "new balance comes from old balance", it is ordinary bookkeeping.

### Conceptual Why + Worked Example

#### Three ideas

**1. Variable assignment.** A *variable* is a name that holds a value. *Assignment* puts a value there with `=`. Read `balance = balance * 1.1` as "balance **becomes** the old balance times 1.1". The right side is always worked out first, using the old value.

**2. For loop.** A *for loop* repeats a block of lines a set number of times. `for year in range(1, 4):` runs its block with `year` set to 1, then 2, then 3. It stops **before** 4. The colon opens the block, and the lines indented by four spaces belong to it.

**3. Printed output.** `print(...)` shows values on the screen. Text in quotes appears as written. A name without quotes shows the value it currently holds. A program can calculate correctly and show you nothing if you never print.

#### Worked example

*A plan says a fund of 1,000 grows 10% a year. What is it after each of 3 years?*

Text after `#` is a note for people, which Python ignores.

```python
balance = 1000                 # set the start once, before repeating
for year in range(1, 4):       # year is 1, then 2, then 3
    balance = balance * 1.1    # 10% gain: overwrite old with new
    print(year, balance)       # indented: shows every year
print("final", balance)        # not indented: runs once, afterwards
```

**Trace it before running it.** *Tracing* means acting as the computer: go line by line and record what each name holds.

| Turn | `year` | `balance` before | Calculation | `balance` after | Screen shows |
| --- | --- | --- | --- | --- | --- |
| start | none yet | none yet | store 1000 | 1000 | nothing |
| 1 | 1 | 1000 | 1000 × 1.1 | 1100.0 | `1 1100.0` |
| 2 | 2 | 1100.0 | 1100 × 1.1 | 1210.0 | `2 1210.0` |
| 3 | 3 | 1210.0 | 1210 × 1.1 | 1331.0 | `3 1331.0` |
| after | 3 | 1331.0 | none | 1331.0 | `final 1331.0` |

The `.0` shows that Python is holding a number in decimal form.

```mermaid
flowchart TD
    S["Once, before the loop: balance holds 1000"]
    A["Turn 1: read 1000, multiply by 1.1, store 1100.0"]
    B["Turn 2: read 1100.0, multiply by 1.1, store 1210.0"]
    C["Turn 3: read 1210.0, multiply by 1.1, store 1331.0"]
    E["Once, after the loop: print final 1331.0"]
    S --> A --> B --> C --> E
```

**Why it works.** Each turn's stored result is the next turn's starting value. That carry-over *is* compounding.

**Independent check.** Three turns of × 1.1 should match $1000 \times 1.1^3 = 1331$. If your loop and the power disagree by more than a tiny rounding amount, look for a mistake.

> [!question] Quick check: does `=` create a lasting link?
>
> 
>
```python
start = 1000
balance = start
balance = balance * 2
print(start, balance)
```
>
> What is shown?

> [!check]- Answer & Why  
> `1000 2000`.
>
> Line 2 stores the value that `start` holds **at that moment**. It does not declare that the two names stay equal. Changing `balance` later leaves `start` alone.

### Faded Example

*A budget of 5,000 shrinks by 20% each year for 3 years.* Fill in the four blanks, then predict the three lines of output.

> [!question] Complete and trace
>
> 
>
```python
balance = ____                  # (1)
for year in range(1, ____):     # (2)
    balance = ____              # (3)
    print(____, balance)        # (4)
```

> [!check]- Answer & Why
>
> 
>
```python
balance = 5000
for year in range(1, 4):
    balance = balance * 0.8
    print(year, balance)
```
>
> Output:
>
> 
>
```
1 4000.0
2 3200.0
3 2560.0
```
>
> - **(1)** The start goes before the loop so it is set only once.
> - **(2)** You write 4 to get turns 1, 2 and 3, because the stop number is left out.
> - **(3)** Losing 20% leaves 80%, so the multiplier is 0.8. Writing `0.2` would keep only what should have been lost.
> - **(4)** `year` labels each line so you can match it to your trace.
>
> The yearly loss gets smaller (1000, 800, 640) because each 20% is taken from a smaller balance.

### Boundary Conditions & Failure Modes

A program does what you **wrote**, which may differ from what you meant. Each row starts from the worked example and changes one thing.

| Change | What happens | Why |
| --- | --- | --- |
| `balance = 1000` moved inside the loop | Shows 1100.0 on all three turns | The start is restored every turn, so nothing carries over |
| `balance * 1.1` without `balance =` | Shows 1000 every time | The product is worked out, then thrown away |
| `balance * 0.1` in place of `* 1.1` | 100.0, 10.0, 1.0 | 0.1 is the size of the gain, not the multiplier |
| `balance + 1.1` | About 1001.1, 1002.2, 1003.3 | This adds 1.1 units, not 10% |
| Yearly `print` not indented | Only the last year's values appear, once | The line is outside the loop |
| `range(3)` in place of `range(1, 4)` | Still three turns, labelled 0, 1, 2 | With one number, counting starts at 0 |

**Messages that stop the program:**

- A missing colon after `range(...)` gives a `SyntaxError`, meaning Python cannot read the line.
- A missing indent under `for` gives an `IndentationError`.
- Writing `Balance` where you meant `balance` on the right side gives a `NameError`. Capital letters make a different name.

**Tiny trailing digits.** Run the worked example for a fourth year and you will see `1464.1000000000001`. The computer stores most decimals very slightly inexactly. Treat this as 1464.1.

**Where this tool stops.** The loop above applies the same multiplier every turn, for a number of turns you chose in advance. It is only as sound as that assumption. A printed table of ten years of 10% growth is not evidence that any year will deliver 10%.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. From a blank file  
> A reserve of 800 grows 25% a year for 4 years. Without looking above, write a program that shows the year and balance each year, then the final balance once. Trace all the values on paper **before** running it.

> [!check]- Answer & Why
>
> 
>
```python
balance = 800
for year in range(1, 5):
    balance = balance * 1.25
    print(year, balance)
print("final", balance)
```
>
> Output:
>
> 
>
```
1 1000.0
2 1250.0
3 1562.5
4 1953.125
final 1953.125
```
>
> The stop number is 5 so that year 4 is included. The check $800 \times 1.25^4 = 1953.125$ agrees.
>
> If your names differ, that is fine. What matters is that the start is set before the loop, the update is stored, and the last `print` is not indented.

> [!question] 2. Transfer: test a memo  
> A memo proposes a venture. Its good years gain 50% and its bad years lose 40%, and they alternate, good first. It argues: "The average yearly change is +5%, so 1,000 will grow steadily over 10 years."
>
> Write a loop with one turn for each **pair** of years, 5 turns in all. Trace the first two turns, run it, and judge the memo.

> [!check]- Answer & Why
>
> 
>
```python
balance = 1000
for pair in range(1, 6):
    balance = balance * 1.5    # good year
    balance = balance * 0.6    # bad year
    print(pair, balance)
```
>
> Output:
>
> 
>
```
1 900.0
2 810.0
3 729.0
4 656.1
5 590.49
```
>
> **Trace:** 1000 → 1500 → 900, then 900 → 1350 → 810.
>
> **Judgment:** the memo is wrong. The mean of +50% and −40% really is +5%. But one balance does not receive the average each year. It receives each multiplier in turn, and $1.5 \times 0.6 = 0.9$, so every pair **loses 10%**.
>
> Compounding the average would give $1000 \times 1.05^{10} \approx 1628.89$. The stated sequence gives 590.49.
>
> Putting the bad year first changes the values in between (600, then 900) but not the end of each pair, because multiplication gives the same result in either order.
>
> **Limit of this finding:** it holds for the alternating sequence the memo described. A different mix of good and bad years would need its own calculation.

### Retention Anchors

**Decision triggers**

- "Each period builds on the last" → set the start once, then update inside a loop.
- A memo quotes an **average yearly change** → compound the actual sequence of multipliers before believing the end value.

**Invariants**

- `=` means "work out the right side, then store it under the left name". The old value of that name is replaced.
- Indented lines repeat. Lines that are not indented, before or after the loop, run once.
- `range(1, n + 1)` gives turns 1 through $n$.
- With one fixed multiplier $m$, the final value should match $\text{start} \times m^n$, apart from tiny rounding.

**Common error traps**

- Reading `=` as a claim that two things are equal
- Setting the starting value inside the loop
- Calculating without storing the result
- Using 0.1 where you need 1.1
- Running first and tracing afterwards, which lets the screen do your predicting for you
