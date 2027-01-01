## Step Through a Day: Lists, Loops and Conditions

### Advance Organizer

A town's supply cable is built to carry at most 55 megawatts (MW). You have yesterday's record of the town's power demand, one value for each of the 24 hours. You want to know:

- How much energy did the town use?
- What was the highest demand?
- For how many hours was demand above the cable's limit, and by how much energy?

You could answer with a calculator, but you would have to repeat the same steps 24 times. A short program can repeat them for you.

**Goal:** write a program that steps through 24 hourly values, totals the energy, finds the peak and applies a limit.

**What you already know:**

- From the power-versus-time graph: energy is the area under the graph, so with hourly values you add up one rectangle (power × 1 hour) for each hour.
- From writing a calculation as a program: a variable holds a number, an expression calculates with it, and a printed result carries its unit.

**Four new tools** (the examples use Python 3):

| Tool | Plain meaning | Looks like |
| --- | --- | --- |
| List of hourly values | Numbers kept in order under one name | `demand_mw = [30, 28, 26]` |
| For loop | "Do these lines once for each number" | `for power_mw in demand_mw:` |
| Running total | A variable that keeps growing as you go | `total = total + power_mw` |
| If condition | "Do these lines only when this is true" | `if power_mw > 55:` |

**Use this procedure when** you have a series of readings over equal time steps and need totals, extremes or checks against a limit.

> [!question] Entry Prediction  
> Read `for power_mw in readings_mw:` as "take each number in the list in turn, call it `power_mw`, and run the indented lines below". **Indented** means the line starts with spaces.
>
> 
>
```python
readings_mw = [30, 50, 40]     # three hours, 1 h each
for power_mw in readings_mw:
    total_mwh = 0
    total_mwh = total_mwh + power_mw * 1
print(total_mwh, "MWh")
```
>
> What does it print: 120 MWh, 40 MWh or 30 MWh? Decide before opening the answer.

> [!check]- Answer & Why  
> It prints **40 MWh**, although the three hours hold 30 + 50 + 40 = 120 MWh.
>
> The line `total_mwh = 0` is indented, so it runs again for **every** number. Each time, it wipes out what was collected before. After the last number, only that number's 40 MWh is left.
>
> The program gives no error message. It runs normally and reports a wrong answer.

### Conceptual Why + Worked Example

#### Why it works: start by hand

Imagine 24 cards in a stack, one for each hour, and a notepad.

1. Before touching the cards, write "total: 0" on the notepad.
2. Turn over **one** card. Add its energy to the total.
3. Repeat step 2 until no cards are left.
4. Read the total.

The stack is the **list**. Turning cards one by one is the **loop**. The notepad number is the **running total**. It behaves like a stock, and each hour's energy is a flow into it.

A loop does **not** handle the whole list in one step. It takes one value, finishes all the indented lines for that value, and only then takes the next. One trip through those lines is called a **pass**, so 24 values mean 24 passes.

That is why an `if` inside the loop works: at any moment `power_mw` is a single number that can be compared with the limit. Writing `if demand_mw > 55:` for the whole list stops Python with an error, because a list is not one number.

#### Picture the day

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 310" role="img" aria-labelledby="t1 d1" width="100%" font-family="sans-serif" font-size="12" fill="currentColor">  
<title id="t1">Hourly demand against a 55 MW limit (svg_diagram)</title>  
<desc id="d1">Twenty-four bars, one per hour. Only hours 17 to 20 rise above the dashed limit line at 55 MW.</desc>  
<text x="50" y="20" font-size="14">Town demand by hour (svg_diagram)</text>  
<text x="10" y="45">MW</text>  
<g opacity="0.35">  
<rect x="52" y="180" width="20" height="90" /><rect x="76" y="186" width="20" height="84" /><rect x="100" y="192" width="20" height="78" /><rect x="124" y="192" width="20" height="78" /><rect x="148" y="186" width="20" height="84" /><rect x="172" y="174" width="20" height="96" /><rect x="196" y="150" width="20" height="120" /><rect x="220" y="126" width="20" height="144" /><rect x="244" y="120" width="20" height="150" /><rect x="268" y="132" width="20" height="138" /><rect x="292" y="138" width="20" height="132" /><rect x="316" y="138" width="20" height="132" /><rect x="340" y="132" width="20" height="138" /><rect x="364" y="138" width="20" height="132" /><rect x="388" y="144" width="20" height="126" /><rect x="412" y="138" width="20" height="132" /><rect x="436" y="120" width="20" height="150" /><rect x="460" y="105" width="20" height="165" /><rect x="484" y="105" width="20" height="165" /><rect x="508" y="105" width="20" height="165" /><rect x="532" y="105" width="20" height="165" /><rect x="556" y="120" width="20" height="150" /><rect x="580" y="150" width="20" height="120" /><rect x="604" y="168" width="20" height="102" />  
</g>  
<g fill="`#e8590c`">  
<rect x="460" y="96" width="20" height="9" /><rect x="484" y="78" width="20" height="27" /><rect x="508" y="72" width="20" height="33" /><rect x="532" y="90" width="20" height="15" />  
</g>  
<line x1="50" y1="270" x2="628" y2="270" stroke="currentColor" />  
<line x1="50" y1="105" x2="628" y2="105" stroke="`#e8590c`" stroke-width="2" stroke-dasharray="6 4" />  
<text x="56" y="99">limit 55 MW</text>  
<text x="440" y="58">above the limit</text>  
<text x="30" y="274">0</text><text x="24" y="214">20</text><text x="24" y="154">40</text><text x="24" y="94">60</text>  
<text x="58" y="286">0</text><text x="202" y="286">6</text><text x="343" y="286">12</text><text x="487" y="286">18</text><text x="607" y="286">23</text>  
<text x="300" y="304">hour of the day</text>  
</svg>

The loop visits these bars from left to right. It adds the area of every bar to the energy total, but adds only the orange tops to the "above the limit" total.

#### The order of steps

```mermaid
flowchart TD
    A["Before the loop: set totals, peak and counter to 0"] --> B{"Any value left in the list?"}
    B -- yes --> C["Take the next value"]
    C --> D["Add its energy to the total"]
    D --> E{"Higher than the peak so far?"}
    E -- yes --> F["Store it as the new peak"]
    E -- no --> G{"Above the limit?"}
    F --> G
    G -- yes --> H["Add 1 h, and add the energy above the limit"]
    G -- no --> B
    H --> B
    B -- no --> I["After the loop: calculate the average and print"]
```

Notice that the arrows returning to the question "Any value left?" never pass back through the box that sets things to 0.

#### The complete program

Lines starting with `#`, and text after `#`, are notes for people. Python ignores them.

```python
# Average power in each hour, in MW, hour 0 first
demand_mw = [30, 28, 26, 26, 28, 32, 40, 48, 50, 46, 44, 44,
             46, 44, 42, 44, 50, 58, 64, 66, 60, 50, 40, 34]
limit_mw = 55        # most the cable is built to carry
step_h = 1           # each value covers 1 hour

total_mwh = 0        # set up BEFORE the loop
peak_mw = 0
hours_over = 0
excess_mwh = 0

for power_mw in demand_mw:
    total_mwh = total_mwh + power_mw * step_h
    if power_mw > peak_mw:
        peak_mw = power_mw
    if power_mw > limit_mw:
        hours_over = hours_over + step_h
        excess_mwh = excess_mwh + (power_mw - limit_mw) * step_h

average_mw = total_mwh / (len(demand_mw) * step_h)

print("Energy:", total_mwh, "MWh")
print("Peak:", peak_mw, "MW")
print("Average:", round(average_mw, 1), "MW")
print("Time above limit:", hours_over, "h")
print("Energy above limit:", excess_mwh, "MWh")
```

Output:

```text
Energy: 1040 MWh
Peak: 66 MW
Average: 43.3 MW
Time above limit: 4 h
Energy above limit: 28 MWh
```

#### Why each part is there

| Part | Reason |
| --- | --- |
| `step_h = 1` | Makes "power × time" visible, so MW × h gives MWh |
| Zeros before the loop | They must happen once, not once per hour |
| `power_mw * step_h` | One rectangle of area under the graph |
| First `if` | Replaces the stored peak only when a higher value appears |
| Second `if` | Counts only the hours above the cable's limit |
| `power_mw - limit_mw` | Only the part above the limit is excess, not the whole bar |
| `len(demand_mw)` | `len` counts the values in a list, here 24 |
| `round(average_mw, 1)` | Keeps one decimal place |
| Lines with no indent after the loop | They run once, after all passes are done |

#### Watch the variables change

| Hour | `power_mw` | `total_mwh` | `peak_mw` | `hours_over` | `excess_mwh` |
| --- | --- | --- | --- | --- | --- |
| 0 | 30 | 30 | 30 | 0 | 0 |
| 1 | 28 | 58 | 30 | 0 | 0 |
| … | … | … | … | … | … |
| 16 | 50 | 668 | 50 | 0 | 0 |
| 17 | 58 | 726 | 58 | 1 | 3 |
| 18 | 64 | 790 | 64 | 2 | 12 |
| 19 | 66 | 856 | 66 | 3 | 23 |
| 20 | 60 | 916 | 66 | 4 | 28 |
| … | … | … | … | … | … |
| 23 | 34 | 1040 | 66 | 4 | 28 |

At hour 20 the peak stays at 66, because 60 is not higher. The hour still counts as above the limit, because 60 is higher than 55. The two `if` tests are independent.

**Sanity check:** the average (43.3 MW) cannot exceed the peak (66 MW). The energy (1040 MWh) cannot exceed peak × 24 h (1584 MWh).

### Faded Example

> [!question] Fill in the five blanks  
> A school's demand in kilowatts (kW) is recorded for 24 hours. Its supply is limited to 100 kW.
>
> 
>
```python
demand_kw = [20, 20, 20, 20, 20, 20, 20, 60, 110, 110, 110, 110,
             90, 120, 120, 100, 70, 40, 20, 20, 20, 20, 20, 20]
limit_kw = 100
step_h = 1

total_kwh = ____                  # blank 1
peak_kw = 0
hours_over = 0

for power_kw in ____:             # blank 2
    total_kwh = ____              # blank 3
    if power_kw > peak_kw:
        peak_kw = ____            # blank 4
    if ____:                      # blank 5
        hours_over = hours_over + step_h

print("Energy:", total_kwh, "kWh")
print("Peak:", peak_kw, "kW")
print("Time above limit:", hours_over, "h")
```
>
> Fill the blanks, then predict all three printed results.

> [!check]- Answer & Why
>
> 1. `0`, because nothing has been collected before the first pass.
> 2. `demand_kw`, the list that the loop steps through.
> 3. `total_kwh + power_kw * step_h`, meaning the old total plus this hour's energy. Leaving out `total_kwh +` would keep only the latest hour.
> 4. `power_kw`, because the current value has just proved higher than the stored peak.
> 5. `power_kw > limit_kw`, which compares one hour's value with the limit.
>
> Results: **1300 kWh**, **120 kW**, **6 h**.
>
> The six hours are the four at 110 kW and the two at 120 kW. The hour at exactly 100 kW does not count, because `>` means "strictly above".

### Boundary Conditions & Failure Modes

A program does exactly what is written, including mistakes. Many of these failures produce no error message.

| Failure | What happens | Fix |
| --- | --- | --- |
| Total set to 0 inside the loop | Only the last hour survives | Set it before the loop |
| `print` indented inside the loop | Prints on every pass, 24 times | Remove its indent |
| `if` placed after the loop with no indent | Tests only the last value | Indent it inside the loop |
| `>` confused with `>=` | Values exactly at the limit are counted differently | Decide whether "at the limit" is acceptable (`>=` means "at or above") |
| A value missing from the list | The total covers only 23 hours | Check that `len` gives 24 |
| Half-hour readings with `step_h = 1` | Energy and time come out doubled | Set `step_h = 0.5` |
| kW and MW mixed in one list | Totals and peak are meaningless | Convert to one unit first |

#### Finding the lowest value

Copying the peak method with `lowest = 0` and `if power_mw < lowest:` fails for ordinary demand readings. No positive value is below 0, so the answer stays 0. Start instead with a number larger than any possible reading, such as `lowest_mw = 1000000`.

#### What hourly values cannot show

Each value here is an average over one hour. A few minutes above 55 MW inside an hour that averages 52 MW would be invisible to this program. "No hourly value above the limit" does not prove that demand never exceeded it.

Python also has built-in `sum` and `max` commands. They are useful for checking your total and peak. They too go through the values one at a time, although you do not see the passes.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Without copying from above, write a program for this day (values in MW, 1 hour each). The limit is 30 MW.
>
> `12, 11, 10, 10, 11, 14, 18, 22, 24, 23, 22, 21,`  
> `20, 21, 22, 23, 25, 29, 33, 35, 31, 25, 18, 14`
>
> Print the energy, peak, **lowest value**, average, time above the limit and energy above the limit, each with its unit.

> [!check]- Answer & Why
>
> 
>
```python
demand_mw = [12, 11, 10, 10, 11, 14, 18, 22, 24, 23, 22, 21,
             20, 21, 22, 23, 25, 29, 33, 35, 31, 25, 18, 14]
limit_mw = 30
step_h = 1

total_mwh = 0
peak_mw = 0
lowest_mw = 1000000
hours_over = 0
excess_mwh = 0

for power_mw in demand_mw:
    total_mwh = total_mwh + power_mw * step_h
    if power_mw > peak_mw:
        peak_mw = power_mw
    if power_mw < lowest_mw:
        lowest_mw = power_mw
    if power_mw > limit_mw:
        hours_over = hours_over + step_h
        excess_mwh = excess_mwh + (power_mw - limit_mw) * step_h

average_mw = total_mwh / (len(demand_mw) * step_h)

print("Energy:", total_mwh, "MWh")
print("Peak:", peak_mw, "MW")
print("Lowest:", lowest_mw, "MW")
print("Average:", round(average_mw, 1), "MW")
print("Time above limit:", hours_over, "h")
print("Energy above limit:", excess_mwh, "MWh")
```
>
> Results: **494 MWh**, peak **35 MW**, lowest **10 MW**, average **20.6 MW**, **3 h** above the limit, **9 MWh** above it.
>
> Why these hold: the hours above 30 MW are 33, 35 and 31, so the excess is 3 + 5 + 1 = 9 MWh. The average lies between the lowest value and the peak, as it must.

> [!question] Transfer: audit a colleague's bill calculator  
> A home's demand is read every **half hour**. Every kilowatt-hour (kWh) costs $0.20. Energy drawn above 4 kW costs an **extra** $0.30 per kWh. A colleague says, "The loop processes all eight readings together, so it doesn't matter where I put the zeros."
>
> 
>
```python
readings_kw = [2, 3, 6, 8, 5, 4, 2, 2]
for power_kw in readings_kw:
    energy_kwh = 0
    extra_kwh = 0
    energy_kwh = energy_kwh + power_kw
    if power_kw > 4:
        extra_kwh = extra_kwh + power_kw - 4
cost = energy_kwh * 0.20 + extra_kwh * 0.30
print("Cost:", round(cost, 2), "dollars")
```
>
> What does it print? Find every fault, and give the correct cost.

> [!check]- Answer & Why  
> It prints **Cost: 0.4 dollars**. There are two faults.
>
> 1. **The zeros are inside the loop.** The loop handles one reading per pass, so each pass erases the earlier ones. Only the last reading, 2, survives. The colleague's claim is false.
> 2. **The time step is missing.** Each reading lasts 0.5 h, so its energy is power × 0.5. Adding bare kW values does not give kWh.
>
> 
>
```python
readings_kw = [2, 3, 6, 8, 5, 4, 2, 2]
step_h = 0.5
energy_kwh = 0
extra_kwh = 0
for power_kw in readings_kw:
    energy_kwh = energy_kwh + power_kw * step_h
    if power_kw > 4:
        extra_kwh = extra_kwh + (power_kw - 4) * step_h
cost = energy_kwh * 0.20 + extra_kwh * 0.30
print("Cost:", round(cost, 2), "dollars")
```
>
> Energy is 16 kWh and the energy above 4 kW is 3.5 kWh. The cost is 16 × 0.20 + 3.5 × 0.30 = **$4.25**.
>
> Fixing only the first fault would give $8.50, exactly double. That result looks reasonable, which is why you should check units and time steps even after a program runs.

### Retention Anchors

**Decision triggers**

| When you need… | Use… |
| --- | --- |
| The same steps for every reading | A for loop over the list |
| A sum or a count | A running total, set to 0 before the loop |
| A highest or lowest value | An `if` that replaces the stored value |
| To act only past a limit | An `if` comparing one value with the limit |

**Invariants (things that must stay true)**

- **Before** the loop: set up. **Inside**: work on one value. **After**: report.
- Energy = the sum of power × time step over all values.
- Lowest ≤ average ≤ peak.
- Energy above a limit counts only the part above it.

**Common error traps**

- "The loop does the whole list at once." It does one value per pass.
- "Resetting the total inside the loop is harmless." It keeps only the last value.
- "It ran without an error, so it is right." Check the list length, units, time step and one hand calculation.

**Next:** you will follow electricity from power plant to wall socket through three documents from a working grid.
