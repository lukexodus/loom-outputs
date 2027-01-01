## Your First Simulation: A Stock Stepped Through Time

### Advance Organizer

**Goal.** Starting from a blank editor, write a short program that moves a stored quantity forward year by year, and predict its output before you run it.

**What you already have**

- **The Ledger Rule:** only inflows and outflows change a stock, so change in stock = inflows − outflows.
- **Rates and units:** rate × time = amount, and matching time units cancel.
- **Basic computer use:** you can open a program, type, and save a file.

**When to use this procedure.** Use it when you know a starting amount and the flows, and want the amount at later times. It is especially useful when the flows change along the way.

**Words you need**

| Word | Meaning here |
| --- | --- |
| Simulation | A program that steps a simplified picture of something forward in time |
| Python | The programming language used here (version 3) |
| Editor | A program where you type and save plain-text code |
| Run | Tell the computer to carry out your code |
| `print(...)` | An instruction that shows values on the screen |
| `#` | Starts a comment, a note for humans that Python ignores |
| `*` | Multiply |
| t C | Tonnes of carbon (1 tonne = 1000 kg) |

> [!question] Entry Prediction  
> In school algebra, what is odd about the line `stock = stock + 5`? Now predict what this program shows. Choose an error, 100, 105, or 110.
>
> 
>
```python
stock = 100
stock = stock + 5
stock = stock + 5
print(stock)
```

> [!check]- Answer & Why  
> It shows **110**.
>
> Read as algebra, `stock = stock + 5` would mean $0 = 5$, which is impossible. In Python it is not a claim that two things are equal. It is an **instruction**: work out the right side using the value stored now, then store the result under the name on the left.
>
> So 100 becomes 105, and then 105 becomes 110.

### Conceptual Why + Worked Example

#### Start with the balance sheet

A forest plot stores **500 t C**. Each year, growing trees take in 20 t C. Decay and the breathing of living things release 8 t C. These numbers are invented for practice.

| Year | Stock at start | In | Out | Stock at end |
| --- | --- | --- | --- | --- |
| 1 | 500 | 20 | 8 | 512 |
| 2 | 512 | 20 | 8 | 524 |
| 3 | 524 | 20 | 8 | 536 |
| 4 | 536 | 20 | 8 | 548 |

Notice the pattern: **the end of one row becomes the start of the next**, and every row uses the same rule.

$$
S_{\text{new}} = S_{\text{old}} + (\text{inflow} - \text{outflow}) \times \Delta t
$$

Here $S$ is the stock and $\Delta t$ is the length of one time step, in this case 1 year. The units work out: (t C per year) × years = t C.

#### Three ideas that turn the table into code

1. A **variable** is a name that holds a value, like a labelled box. `stock = 500` puts 500 in the box named `stock`.
2. An **update assignment** replaces the value in a box using its old value, as in `stock = stock + 12`. The old value is gone afterwards. (Python asks "are these equal?" with a different symbol, `==`.)
3. A **`for` loop** repeats a block of lines once for each time step. The repeated lines are **indented** (pushed right, usually by four spaces).

```mermaid
flowchart TD
    A["Set starting values once"] --> B{"Another year left?"}
    B -- "yes" --> C["Read the old stock"]
    C --> D["Add (inflow − outflow) × step"]
    D --> E["Store the result back in stock"]
    E --> F["Show the year and stock"]
    F --> B
    B -- "no" --> G["Finished"]
```

The arrow back to the question is the loop. The stored result is what carries one year into the next.

#### The complete program

```python
stock = 500      # t C at the start
inflow = 20      # t C per year
outflow = 8      # t C per year
step = 1         # years in one time step

print(0, stock)
for year in range(1, 5):
    stock = stock + (inflow - outflow) * step
    print(year, stock)
```

| Line | What it does | Why it is there |
| --- | --- | --- |
| `stock = 500` | Creates the stock variable | A ledger needs an opening balance. It sits **before** the loop so it happens once. |
| `inflow`, `outflow` | Name the two rates | Names make the rule readable and the numbers easy to change. |
| `step = 1` | Sets the step length | It turns a rate (per year) into an amount. |
| `print(0, stock)` | Shows the starting state | You can check the starting point. |
| `for year in range(1, 5):` | Repeats with `year` equal to 1, 2, 3, 4 | `range` stops **before** its second number. The colon opens the block. |
| `stock = stock + ...` | Applies the Ledger Rule once | This is one row of the table. |
| `print(year, stock)` | Shows the result of that row | It is indented, so it happens every year. |

Before running it, predict the output from your table:

```text
0 500
1 512
2 524
3 536
4 548
```

To run it, save the code as `forest.py` and press your editor's Run button. If your prediction and the screen disagree, find the **first** line where they differ. The mistake starts there.

### Faded Example

A reservoir (a stored body of water) holds 400 million m³. It receives 90 million m³ per year. People withdraw 70 million m³ in the first year, and the yearly withdrawal then rises by 10 million m³ each year.

> [!question] Fill the three blanks, then predict all the output
>
> 
>
```python
stock = 400      # million m³ at the start
inflow = 90      # million m³ per year
outflow = 70     # million m³ per year, in year 1
step = 1         # years

print(0, stock)
for year in range(1, ____):      # blank 1: run years 1 to 5
    stock = ____                 # blank 2: the Ledger Rule
    outflow = ____               # blank 3: withdrawal for next year
    print(year, stock)
```

> [!check]- Answer & Why
>
> - **Blank 1:** `6`, because `range` stops before its second number.
> - **Blank 2:** `stock + (inflow - outflow) * step`, the old stock plus the net change.
> - **Blank 3:** `outflow + 10`. A flow can be updated just as a stock can.
>
> 
>
```text
0 400
1 420
2 430
3 430
4 420
5 400
```
>
> The reservoir rises, pauses, then falls, although inflow never changes. It rises while inflow exceeds outflow, holds when they match, and falls once outflow is larger.
>
> Using only the first year's rates gives $400 + (90 - 70) \times 5 = 500$, which is wrong by 100 million m³. The loop handles the change because it uses the current outflow at every step.

### Boundary Conditions & Failure Modes

#### When the code runs but is wrong

| Slip | What you see | Fix |
| --- | --- | --- |
| `stock = 500` placed inside the loop | Every year shows the same value | Set starting values before the loop |
| `print` not indented | Only the final year appears after year 0 | Indent every line that should repeat |
| `outflow` updated before `stock` in the reservoir | 410, 410, 400, 380, 350 instead of 420, 430, 430, 420, 400 | Use this year's flow, then prepare next year's |
| Monthly rate with a yearly step | Flow is 12 times too small | Convert first: 5 t per month = 60 t per year |

#### When the arithmetic is right but the world disagrees

- **Impossible values.** A loop will happily report −20 million m³ of water. A real reservoir cannot keep releasing water it does not have, so a negative stock means your flow rule has stopped applying.
- **Missing flows.** The program includes only what you typed. Leave out fire or leakage and it never happens in your results.
- **Weather is not climate.** Weather is conditions over hours or days. Climate is the long-run pattern over decades. A yearly inflow hides the days inside it, and one dry week does not show that the long-run inflow has changed.

#### Reversing the cause may not reverse the path

Suppose predators are removed, deer multiply, and young willows are eaten. This chain reaction down a food chain is called a **trophic cascade**. Later the predators return.

> [!question] Predict the final willow carbon stock  
> The numbers are invented. Does the stock get back to 200 t C?
>
> 
>
```python
stock = 200
for year in range(1, 9):
    stock = stock - 10      # heavy browsing
for year in range(1, 9):
    stock = stock + 3       # slow recovery
print(stock)
```

> [!check]- Answer & Why  
> It shows **144**. The first loop brings the stock to 120, and the second adds only 24.
>
> Equal lengths of time do not undo each other when the rates differ. Real ecosystems can be more complicated still: recovery may be curved, delayed, or incomplete. In northern Yellowstone, for example, researchers still debate how far willows have recovered since wolves returned. A recovery rate needs evidence. You cannot get it by flipping the sign of the loss rate.

### Exit Check (Unassisted Problem & Transfer)

Close the examples and start from a blank editor. Write down your predicted output **before** running each program.

> [!question] 1. Unassisted: a drying reservoir  
> A reservoir starts with 250 million m³. Inflow is 80 million m³ in year 1 and then falls by 5 million m³ per year each year. Outflow stays at 70 million m³ per year. Simulate 6 years, showing year 0 and every later year.

> [!check]- Answer & Why
>
> 
>
```python
stock = 250
inflow = 80
outflow = 70
step = 1

print(0, stock)
for year in range(1, 7):
    stock = stock + (inflow - outflow) * step
    inflow = inflow - 5
    print(year, stock)
```
>
> 
>
```text
0 250
1 260
2 265
3 265
4 260
5 250
6 235
```
>
> The stock keeps rising for a while even though inflow is falling. Its direction depends on inflow **compared with outflow**, not on whether inflow is going up or down.

> [!question] 2. Transfer: test a carbon-offset claim  
> A carbon offset is a payment for a project that is said to make up for emissions elsewhere. A seller says: "Our plot holds 100 t C, gains 10 and loses 2 each year, so it is guaranteed to store 80 extra t C after 10 years."
>
> Now suppose a fire at the end of year 6 releases 60 t C. In years 7 to 10 the plot gains 5 and loses 2 each year. Simulate all 10 years and judge the claim.

> [!check]- Answer & Why
>
> 
>
```python
stock = 100
step = 1
print(0, stock)
for year in range(1, 7):
    stock = stock + (10 - 2) * step
    print(year, stock)

stock = stock - 60      # fire, happens once
print(6, stock)         # year 6 again, after the fire

for year in range(7, 11):
    stock = stock + (5 - 2) * step
    print(year, stock)
```
>
> 
>
```text
0 100
1 108
2 116
3 124
4 132
5 140
6 148
6 88
7 91
8 94
9 97
10 100
```
>
> The claim predicts 180 t C. This scenario ends at **100 t C**, so the net gain is zero. The fire is not indented, so it happens once, between the two loops.
>
> An offset does not guarantee net removal. The claim depends on flows actually occurring and the carbon staying stored.

> [!question] 3. Transfer: debug an impact assessment  
> An environmental impact assessment is a study of how a project may affect its surroundings. One says a drained wetland starts with 800 t C and loses 30 t C every year. It concludes that the stock is 770 t C in every year, so there is no continuing loss. Find the error and give the year-10 stock.
>
> 
>
```python
for year in range(1, 11):
    stock = 800
    stock = stock - 30
    print(year, stock)
```

> [!check]- Answer & Why  
> `stock = 800` is inside the loop, so the ledger is reset every year and the previous loss is erased. Move it above the loop:
>
> 
>
```python
stock = 800
for year in range(1, 11):
    stock = stock - 30
    print(year, stock)
```
>
> The year-10 stock is $800 - 30 \times 10 = 500$ t C. The flat result came from the code, not from the wetland.

### Retention Anchors

**Decision trigger.** "I know the starting amount and the flows, and need later amounts" → set up, loop, update, show.

**The procedure**

1. Name the stock and flows, with units.
2. Set starting values **before** the loop.
3. Inside the loop, update the stock with this step's flows.
4. Then update any flow that changes for the next step.
5. Show the result.
6. Predict the first few lines by hand, then run.

**Invariant.** New stock = old stock + (inflow − outflow) × step. A one-off event, such as a fire, is a separate change in the ledger.

**Error traps**

- `=` in Python means "store this", not "these are equal".
- `range(1, 5)` gives 1, 2, 3, 4.
- Indentation decides what repeats.
- Running without an error does not show that the model is right.
