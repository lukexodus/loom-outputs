## Write a Calculation as a Program

### Advance Organizer

**Goal.** Starting from a blank file, you will write a few lines that turn a plant's power and running hours into energy and money.

**What you bring:**

- **Reading quantities (ch00.it01):** `500 MW` and `900 kWh` are each a number plus a unit, and the unit says what the number measures.
- **Power and energy (ch00.it02):** Power is a rate and energy is an amount, so power × time = energy (MW × hours = MWh).

**When to use this.** Use a program when you will repeat a calculation, change its inputs, or want someone else to check your steps. A power plant proposal is a good case: change the running hours, run the file again, and read the new answer.

**Words you need first:**

| Word | Meaning here |
| --- | --- |
| **Program** | Instructions typed as lines of text, carried out from top to bottom |
| **Python** | The programming language used here |
| **Run** | Tell the computer to carry out the file |
| **Output** | What the program shows on screen |

To get a blank file, you can use IDLE, an editor that comes with the standard Python download. Choose **File → New File**, type your lines, save the file, and press **F5** to run it.

> [!question] Entry Prediction  
> In Python, `*` means multiply, `=` gives the name on the left to the value on the right, and `print(...)` shows a value on screen. What number appears?
>
> 
>
```python
hours = 10
energy_MWh = 400 * hours
hours = 20
print(energy_MWh)
```

> [!check]- Answer & Why  
> **4000.** Line 2 was carried out while `hours` was 10. The computer worked out `400 * 10` and kept the result, 4000. It did not keep the recipe "400 times whatever `hours` is". Line 3 changes `hours` and nothing else.
>
> If you said 8000, you were probably thinking of a spreadsheet, where a formula cell recalculates. A Python line does its work when it runs, and only then.

---

### Conceptual Why + Worked Example

#### The case, by hand first

A proposal says: *a 400 MW plant will run at full power for 20 hours a day and receive USD 50 for each MWh.* How much energy and money is that per day?

$$
400\ \text{MW} \times 20\ \tfrac{\text{h}}{\text{day}} = 8000\ \tfrac{\text{MWh}}{\text{day}}
$$

$$
8000\ \tfrac{\text{MWh}}{\text{day}} \times 50\ \tfrac{\text{USD}}{\text{MWh}} = 400000\ \tfrac{\text{USD}}{\text{day}}
$$

A program records these same steps, using three ideas.

#### Idea 1: Variable

A **variable** is a name attached to a value, so you can use the value later by writing the name.

```python
power_MW = 400
```

Read this as "give the name `power_MW` to 400". It is an instruction, not an equation to solve. The right side is worked out first, then the name on the left is attached to the result.

Names may use letters, digits and underscores (`_`). They cannot contain spaces or start with a digit. Capitals matter, so `power_MW` and `power_mw` are different names.

#### Idea 2: Arithmetic expression

An **arithmetic expression** is a piece of code made of numbers, names and operation signs that the computer works out to one value.

| Sign | Meaning | Example | Value |
| --- | --- | --- | --- |
| `+` | add | `20 + 4` | 24 |
| `-` | subtract | `24 - 4` | 20 |
| `*` | multiply | `400 * 20` | 8000 |
| `/` | divide | `8000 / 1000` | 8.0 |
| `( )` | do this first | `(16 + 4) * 400` | 8000 |

Multiplication and division happen before addition and subtraction unless parentheses say otherwise.

#### Idea 3: Printed result with its unit

Working out a value in a file does not show it to you. `print` does. Text inside quotation marks appears exactly as typed, and commas separate the items to show.

```python
print("Energy:", 8000, "MWh per day")
```

This shows `Energy: 8000 MWh per day`. A bare `8000` would leave the reader guessing what was counted.

#### The complete program

Text after `#` is a **comment**: a note for people, which the computer ignores.

```python
# Daily energy and money for a proposed plant
power_MW = 400              # power while running
hours_per_day = 20          # hours at full power each day
price_USD_per_MWh = 50      # money received per MWh

energy_MWh_per_day = power_MW * hours_per_day
money_USD_per_day = energy_MWh_per_day * price_USD_per_MWh

print("Energy:", energy_MWh_per_day, "MWh per day")
print("Money:", money_USD_per_day, "USD per day")
```

Output:

```text
Energy: 8000 MWh per day
Money: 400000 USD per day
```

| Step | What you write | Why |
| --- | --- | --- |
| 1 | The three inputs, at the top | A reader can see and change every assumption in one place |
| 2 | Units inside the names | You can check that the units cancel correctly |
| 3 | Energy from power × hours | An amount is a rate multiplied by time |
| 4 | Money from energy × price | The price is per MWh, so it must multiply MWh, not MW |
| 5 | `print` with a label and unit | The output can be understood without reading the code |

The order matters. A name must be given a value **before** any line uses it.

```mermaid
flowchart LR
    P["power_MW: 400"] --> E["energy_MWh_per_day: 8000"]
    H["hours_per_day: 20"] --> E
    E --> M["money_USD_per_day: 400000"]
    R["price_USD_per_MWh: 50"] --> M
    E --> O1["Screen: 8000 MWh per day"]
    M --> O2["Screen: 400000 USD per day"]
```

Each arrow means "was used when that line ran". It is not a live connection.

#### Variables do not update themselves

Suppose a revised proposal says 24 hours, and you add lines at the **bottom** of the program. Follow the stored values:

| Line just run | `hours_per_day` | `energy_MWh_per_day` |
| --- | --- | --- |
| `hours_per_day = 20` | 20 | not created yet |
| `energy_MWh_per_day = power_MW * hours_per_day` | 20 | 8000 |
| `hours_per_day = 24` | **24** | **8000** (out of date) |
| `energy_MWh_per_day = power_MW * hours_per_day` | 24 | **9600** |

The energy changes only when its own line runs again. The money is still 400000 until its line runs again too. The simplest fix is to edit the input **at the top** and run the whole file.

#### The computer does not keep track of units

To Python, `power_MW` is only a spelling. The letters `MW` inside it mean nothing to the computer. This line runs without complaint:

```python
print("Energy:", energy_MWh_per_day, "kWh per day")
```

It shows `Energy: 8000 kWh per day`, which is wrong by a factor of 1000. To report kWh, you must do the conversion yourself:

```python
energy_kWh_per_day = energy_MWh_per_day * 1000
print("Energy:", energy_kWh_per_day, "kWh per day")
```

This shows `Energy: 8000000 kWh per day`. The computer does the arithmetic; **you** are responsible for the units.

---

### Faded Example

A second proposal: a 150 MW plant runs at full power 8 hours a day for a 30-day month and receives USD 80 per MWh.

> [!question] Step A: Fill the blanks, then predict the output
>
> 
>
```python
power_MW = 150
hours_per_day = 8
days_per_month = 30
price_USD_per_MWh = 80

energy_MWh_per_month = power_MW * ________ * ________
money_USD_per_month = ________ * ________

print("Energy:", ________, "________ per month")
print("Money:", money_USD_per_month, "________ per month")
```

> [!check]- Answer & Why
>
> 
>
```python
energy_MWh_per_month = power_MW * hours_per_day * days_per_month
money_USD_per_month = energy_MWh_per_month * price_USD_per_MWh

print("Energy:", energy_MWh_per_month, "MWh per month")
print("Money:", money_USD_per_month, "USD per month")
```
>
> Output:
>
> 
>
```text
Energy: 36000 MWh per month
Money: 2880000 USD per month
```
>
> **Why:** MW × (hours per day) × (days per month) leaves MWh per month. Without `hours_per_day`, you would be multiplying MW by days, which does not give MWh. Money uses the energy, because the price is per MWh.

> [!question] Step B: The price rises  
> You add these two lines to the bottom of the finished program. What appears, and what is missing?
>
> 
>
```python
price_USD_per_MWh = 90
print("Money:", money_USD_per_month, "USD per month")
```

> [!check]- Answer & Why  
> It shows `Money: 2880000 USD per month`, the old amount. The new price was stored, but the money was never worked out again. Put this line between the two you added:
>
> 
>
```python
money_USD_per_month = energy_MWh_per_month * price_USD_per_MWh
```
>
> Now the output is `Money: 3240000 USD per month`. The energy line need not run again, because energy does not depend on price.

---

### Boundary Conditions & Failure Modes

#### When the program stops or looks odd

| What you typed or see | What happened | What to do |
| --- | --- | --- |
| `NameError: name 'power_mw' is not defined` | The name is misspelled, has different capitals, or was used before it was created | Match the spelling and check the line order |
| `"400" * 3` shows `400400400` | Quotation marks made 400 into text, so it was repeated | Write numbers without quotation marks |
| `price = 1,000` then shows `(1, 0)` | The comma split it into two values | Write `1000` |
| `8000 / 4` shows `2000.0` | Division gives a decimal-style number | Nothing is wrong |
| `0.1 * 3` shows `0.30000000000000004` | Many decimals are stored only approximately | The tiny tail is not an error in your method |

The most dangerous failures show **no error message**: a wrong unit label, an out-of-date variable, or the wrong formula. Check one result by hand with units.

#### When the calculation itself is too simple

- **Power that changes.** `power × hours` assumes one steady power level. When power varies through the day, you need to add up the hourly rectangles from the power-versus-time graph.
- **Money is not profit, or full cost.** `energy × price` is money received. It leaves out fixed costs, marginal costs and repaying the money spent to build the plant.
- **MWh is not a stockpile.** The result counts energy delivered over time. It does not show that the electricity can be kept like fuel in a tank and sold later. Keeping it would need storage equipment, which loses some energy along the way.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: start from a blank file  
> A 250 MW plant runs at full power 12 hours a day, 365 days a year, and receives USD 40 per MWh. Write a program that prints:
>
> 1. yearly energy in MWh
> 2. the same energy in GWh
> 3. yearly money in USD
>
> Run it, or work through it line by line, before opening the answer.

> [!check]- Answer & Why
>
> 
>
```python
power_MW = 250
hours_per_day = 12
days_per_year = 365
price_USD_per_MWh = 40

energy_MWh_per_year = power_MW * hours_per_day * days_per_year
energy_GWh_per_year = energy_MWh_per_year / 1000
money_USD_per_year = energy_MWh_per_year * price_USD_per_MWh

print("Energy:", energy_MWh_per_year, "MWh per year")
print("Energy:", energy_GWh_per_year, "GWh per year")
print("Money:", money_USD_per_year, "USD per year")
```
>
> Output:
>
> 
>
```text
Energy: 1095000 MWh per year
Energy: 1095.0 GWh per year
Money: 43800000 USD per year
```
>
> **Why:** A GWh is 1000 MWh, so converting to the larger unit divides by 1000. Money multiplies the **MWh** figure because the price is per MWh. Using the GWh figure would make the money 1000 times too small, with no warning. Your names may differ, but each should make its unit clear.

> [!question] Transfer: check someone else's household tariff program  
> A **tariff** is a supplier's set of prices. This one has a fixed monthly charge plus a price for each kWh. A friend's 2 kW heater was planned for 3 hours a day, then changed to 5.
>
> 
>
```python
power_kW = 2
hours_per_day = 3
days_per_month = 30
price_USD_per_kWh = 0.25
fixed_USD_per_month = 5

energy_kWh = power_kW * hours_per_day * days_per_month
bill_USD = fixed_USD_per_month + energy_kWh * price_USD_per_kWh

hours_per_day = 5
print("Energy:", energy_kWh, "MWh")
print("Bill:", bill_USD, "USD")
```
>
> (a) What exactly does it print? (b) Find both mistakes. (c) Give the correct output for 5 hours a day.

> [!check]- Answer & Why  
> **(a)**
>
> 
>
```text
Energy: 180 MWh
Bill: 50.0 USD
```
>
> **(b)** First, `hours_per_day = 5` comes after the energy and bill were worked out, so both still reflect 3 hours. Second, the label says MWh but the number is in kWh. The computer cannot detect either problem.
>
> **(c)** Set `hours_per_day = 5` at the top, delete the later line, and change the label to `"kWh"`:
>
> 
>
```text
Energy: 300 kWh
Bill: 80.0 USD
```
>
> Energy is 2 × 5 × 30 = 300 kWh. The bill is 5 + 300 × 0.25 = 80. The fixed charge is added once and does not change with use.

---

### Retention Anchors

**The pattern, in order:**

1. Name the inputs, with units in the names.
2. Write expressions that use those names.
3. Print each result with a label and unit.
4. Check one result by hand.

**Always true:**

- A variable holds the value it was last given. It does not follow later changes to its ingredients.
- The computer handles the number. You handle the unit.
- MW × hours gives MWh.

**Error traps:**

| If you notice... | Ask... |
| --- | --- |
| You changed an input and the answer stayed the same | Did the calculation line run **after** the change? |
| An answer is off by 1000 | Did I convert the number, or only change the label? |
| A money figure looks odd | Does the price's unit match the energy's unit? |
| A proposal gives MW and a price per MWh | Where are the running hours? |
