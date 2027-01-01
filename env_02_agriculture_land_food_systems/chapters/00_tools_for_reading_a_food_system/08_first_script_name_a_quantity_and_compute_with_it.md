## First script: name a quantity and compute with it

### Advance Organizer

**Goal.** Starting from a blank file, write a short program that works out a harvest in tonnes, run it, and read the result.

**Prerequisite refresher (amounts per something).** A rate such as "4 tonnes per hectare" says that each hectare goes with 4 tonnes.

**When to use this procedure.** Use it when you know a rate and how much of the thing the rate applies to, and you want the total.

$$
4\ \frac{\text{tonnes}}{\text{hectare}} \times 3\ \text{hectares} = 12\ \text{tonnes}
$$

The hectares cancel and tonnes remain. That is your unit-cancellation check.

**Three new ideas:**

1. A **variable**
2. An **arithmetic expression**
3. **Running a script** and **printing output**

A **script** is a text file of instructions. **Python** is the program that carries them out, normally from top to bottom. This unit assumes Python 3 is installed with **IDLE**, its basic editor. All farm numbers here are invented for practice.

**Why bother?** Suppose one plot brings in more tonnes per hectare, but another is bigger. Which gives more food? How much fertiliser does each use in total? A script lets you state your numbers openly, change them, and recalculate.

> [!question] Entry Prediction  
> Read these lines as you normally would, and guess what number appears at the end.
>
> 
>
```python
area_hectares = 3
harvest_tonnes = 4 * area_hectares
area_hectares = 5
print(harvest_tonnes)
```
>
> (`*` means multiply.)

> [!check]- Answer & Why  
> It shows **12**, not 20.
>
> Line 2 calculates `4 * 3` at that moment and stores the result, 12. Line 3 changes the area, but nothing tells Python to calculate the harvest again.
>
> If you guessed 20, you read `=` as a permanent link, as in "harvest is always 4 times area". In Python, `=` is an instruction to **store a value now**.

### Conceptual Why + Worked Example

#### Idea 1: a variable is a name for a stored value

```python
area_hectares = 3
```

This says: store the value 3 under the name `area_hectares`. That name is a **variable**. Read `=` as "gets": *area_hectares gets 3*.

Think of a labelled jar that holds one thing at a time. Putting in a new value replaces the old one. The comparison breaks in one place: using a variable in a calculation does not empty it.

The right side is worked out first, and the result is then stored under the name on the left.

```mermaid
flowchart LR
    A["Line: harvest_tonnes = 4 * area_hectares"] --> B["Step 1: look up area_hectares, which holds 3"]
    B --> C["Step 2: calculate 4 * 3, giving 12"]
    C --> D["Step 3: store 12 under harvest_tonnes"]
```

#### Idea 2: an arithmetic expression is a calculation Python can work out

`4 * area_hectares` is an **arithmetic expression**: numbers or variables joined by arithmetic signs.

| You mean | You type | Example | Result |
| --- | --- | --- | --- |
| add | `+` | `2 + 3` | `5` |
| subtract | `-` | `9 - 4` | `5` |
| multiply | `*` | `4 * 3` | `12` |
| divide | `/` | `12 / 3` | `4.0` |
| do this part first | `( )` | `(2 + 3) * 4` | `20` |

Without brackets, multiplying and dividing happen before adding and subtracting, so `2 + 3 * 4` gives `14`.

A result such as `4.0` is the number four written as a decimal. Division with `/` gives a decimal result, and so does a calculation involving a decimal, such as `2.5 * 4`, which gives `10.0`.

> [!question] Checkpoint  
> In your own words, what happens when Python reads `total = 2 + 3 * 4`?

> [!check]- Answer & Why  
> Python first works out the right side: `3 * 4` is 12, then `2 + 12` is 14. It then stores 14 under the name `total`. Nothing appears on screen, because no line asked for it to be shown.

#### Idea 3: running a script and printing output

`print(...)` is the instruction that **shows** something on screen. Storing and showing are separate actions.

**Worked example.** A rice field gives 4 tonnes per hectare over 3 hectares. How many tonnes is the harvest?

1. Open IDLE and choose **File → New File**. A blank window opens.
2. Type the script below.
3. Save it as `harvest.py`. The ending `.py` marks a Python file.
4. Choose **Run → Run Module** (or press F5).

```python
# Harvest from one rice field (invented numbers)
tonnes_per_hectare = 4
area_hectares = 3
harvest_tonnes = tonnes_per_hectare * area_hectares
print("Harvest in tonnes:", harvest_tonnes)
```

Output:

```
Harvest in tonnes: 12
```

| Line | What it does | Why write it this way |
| --- | --- | --- |
| `# Harvest from...` | A **comment**: Python ignores text after `#` | Tells a human reader what the script is for |
| `tonnes_per_hectare = 4` | Stores the rate | The name carries the unit, so you can check it |
| `area_hectares = 3` | Stores the area | It must come **before** the line that uses it |
| `harvest_tonnes = ...` | Multiplies and stores | Tonnes per hectare × hectares gives tonnes |
| `print(...)` | Shows a label and the value | Text in quotes appears as typed; the comma separates it from the value |

**Now change one input.** Edit the area to `5`, save, and run again. The output becomes `20`. Running the script again carries out every line afresh, so the harvest is recalculated.

The pattern to remember is **name the inputs → calculate → print → run**.

### Faded Example

> [!question] Faded Example A: maize harvest  
> A maize field gives 2.5 tonnes per hectare over 4 hectares. Fill in the two blanks, then predict the output.
>
> 
>
```python
tonnes_per_hectare = 2.5
area_hectares = ______
harvest_tonnes = ______________________
print("Harvest in tonnes:", harvest_tonnes)
```

> [!check]- Answer & Why
>
> 
>
```python
area_hectares = 4
harvest_tonnes = tonnes_per_hectare * area_hectares
```
>
> Output: `Harvest in tonnes: 10.0`
>
> Use the variable names in the calculation instead of retyping `2.5 * 4`. Then editing an input and rerunning updates the result. The `.0` appears because one input was a decimal.

> [!question] Faded Example B: irrigation water  
> Water is often the bottleneck in a field, so you may want the volume being applied.
>
> One millimetre of water over one hectare is 10 cubic metres, because 0.001 m deep × 10,000 m² = 10 m³.
>
> Write the missing lines to find the volume for 50 mm of water on 3 hectares.
>
> 
>
```python
cubic_metres_per_mm_per_hectare = 10
# store the water depth
# store the area
# calculate the volume
# print it with a label
```

> [!check]- Answer & Why
>
> 
>
```python
cubic_metres_per_mm_per_hectare = 10
depth_mm = 50
area_hectares = 3
water_cubic_metres = cubic_metres_per_mm_per_hectare * depth_mm * area_hectares
print("Water in cubic metres:", water_cubic_metres)
```
>
> Output: `Water in cubic metres: 1500`
>
> The procedure is the same as for the harvest. The rate says how much volume goes with each millimetre on each hectare, and you multiply by both amounts. Your names may differ; the order (store, calculate, show) matters.

### Boundary Conditions & Failure Modes

#### Errors Python tells you about

An **error message** means Python could not carry out your instructions. Read its last line first.

| You typed | Error type | Fix |
| --- | --- | --- |
| `4 x 3` | `SyntaxError` (Python cannot read the line) | Use `*` |
| `area hectares = 3` | `SyntaxError` | No spaces in names; use `_` |
| `a * b = h` | `SyntaxError` | The name being stored goes on the left: `h = a * b` |
| `print(area_hectares)` before storing it | `NameError` (unknown name) | Store the value on an earlier line |

Capital letters count: `Area_hectares` and `area_hectares` are different names.

#### Mistakes that may give no error

These are riskier, because the script runs and shows something.

| Mistake | What happens | Check |
| --- | --- | --- |
| `area_hectares = 1,200` | Python reads two values and prints `(1, 200)` | Type `1200`, with no comma |
| `print("harvest_tonnes")` | Shows the words `harvest_tonnes` | Remove the quotes to show the value |
| Area entered as `30000` square metres instead of 3 hectares | `4 * 30000` gives `120000` | Python does not check your units; you do |
| Changing an input *below* the calculation | The old result stays | Set inputs above the calculation |

#### Where the calculation itself stops

One rate times one area assumes that the rate fairly describes the whole area. If two fields have different rates, calculate each harvest separately and then add them.

A correct harvest figure also answers only one question. It says nothing about the water used, the fertiliser applied, or what happened to the soil.

### Exit Check (Unassisted Problem & Transfer)

Open a blank file and do not look back at the examples.

> [!question] 1. Unassisted problem  
> A cassava field gives 12 tonnes per hectare over 2.5 hectares. Write, save and run a script that shows the harvest with a label.

> [!check]- Answer & Why
>
> 
>
```python
tonnes_per_hectare = 12
area_hectares = 2.5
harvest_tonnes = tonnes_per_hectare * area_hectares
print("Harvest in tonnes:", harvest_tonnes)
```
>
> Output: `Harvest in tonnes: 30.0`
>
> The inputs are stored before they are used, and the units cancel to tonnes. Different names or label text are fine.

> [!question] 2. Transfer: a claim about fertiliser
>
| Plot | Area (hectares) | Harvest rate (tonnes per hectare) | Fertiliser (kg per hectare) |
| --- | --- | --- | --- |
| A | 3 | 4 | 100 |
| B | 5 | 3 | 70 |
>
> Someone claims: "Plot B uses less fertiliser per hectare, so it uses less fertiliser."
>
> Write a script that finds each plot's total harvest and total fertiliser. Is the claim right?

> [!check]- Answer & Why
>
> 
>
```python
area_a = 3
area_b = 5

harvest_a = 4 * area_a
harvest_b = 3 * area_b
fertiliser_a = 100 * area_a
fertiliser_b = 70 * area_b

print("A: tonnes", harvest_a, "fertiliser kg", fertiliser_a)
print("B: tonnes", harvest_b, "fertiliser kg", fertiliser_b)
```
>
> Output:
>
> 
>
```
A: tonnes 12 fertiliser kg 300
B: tonnes 15 fertiliser kg 350
```
>
> **The claim is wrong here.** B uses less on each hectare but has more hectares, so its total is higher: 350 kg against 300 kg.
>
> B also harvests more. Per tonne, A uses 300 / 12 = 25 kg and B uses 350 / 15, about 23.3 kg. So "which uses less?" depends on whether you mean per hectare, in total, or per tonne. Say which one you mean.
>
> None of these figures alone tells you which plot does less environmental harm overall.

### Retention Anchors

**Decision trigger.** If you have a rate and the amount it applies to, write: name the inputs → calculate → print → run.

**Invariants (always true in your scripts):**

- `name = expression` means work out the right side, then store the result under the left name.
- A stored result stays the same until a line stores a new value under that name.
- `print` shows a value; storing alone shows nothing.
- You are responsible for the units.

**Common traps:**

- Reading `=` as a permanent equality
- Using a name before storing it
- Typing `x` for multiply, or a comma inside a large number
- Putting quotes around a variable you wanted to see
- Treating a per-hectare figure as a total

**Before moving on,** explain aloud why the Entry Prediction script shows 12, and change it so that it shows 20. (Move `area_hectares = 5` above the harvest calculation.) The next unit builds on this to follow a stock through time in code.
