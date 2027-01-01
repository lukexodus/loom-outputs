## Code a Tipping Point, Then Try to Walk It Back

### Advance Organizer

**Goal.** You will write a short program for a system with a tipping point, turn the stress up and then back down, and measure how far apart the flip and the recovery are.

**What you need, refreshed:**

- **Balls and Valleys (ch07.it02):** a system can rest in more than one "valley" (stable state), and a tipping threshold is the point where it leaves one valley for another.
- **Your First Simulation (ch00.it09):** a `for` loop steps through values one at a time, and a variable carries information from one step to the next.

**When to use this procedure.** Use it whenever someone claims that reducing a stress will undo a sudden change, such as a clear lake turning murky. You met that problem in *The Lake That Would Not Clear* (ch07.it01). Now you will build it.

> [!question] Entry Prediction  
> A lake is clear. Phosphorus (a nutrient that feeds algae) washes in from farms, and you raise that amount slowly. At **8 units per year** the lake turns murky. A murky lake also releases extra phosphorus from its bottom mud.
>
> You then cut the farm phosphorus to **7**, just below the value where it flipped. Is the lake clear or murky? Write down your answer and your reason.

> [!check]- Answer & Why  
> **Murky.** The lake at 7 on the way down is not the same lake as at 7 on the way up. Its mud is now adding phosphorus, so the total supply is still high. Undoing the last increase does not undo the change that increase set off. You will calculate how far down you must go.

### Conceptual Why + Worked Example

#### Why the lake remembers

Start with a balance sheet of what feeds the algae. The numbers are made up to keep the arithmetic easy.

| Lake at farm input 7 | From farms | From mud | Total supply |
| --- | --- | --- | --- |
| Arrives clear | 7 | 0 | **7** |
| Arrives murky | 7 | 4 | **11** |

In a murky lake, dead algae use up oxygen near the bottom and fish stir the mud. Both release stored phosphorus. This is a self-maintaining feedback: murkiness creates a supply that helps keep the lake murky.

Our lake follows one rule: **if the total supply is above 7, the lake is murky; otherwise it is clear.**

```mermaid
flowchart LR
    F["Phosphorus from farms<br/>(you control this)"] --> T["Total supply"]
    M["Phosphorus from mud<br/>4 if murky, 0 if clear"] --> T
    T -->|"above 7"| Mu["Lake is murky"]
    T -->|"7 or less"| C["Lake is clear"]
    Mu -->|"mud releases 4"| M
    C -->|"mud releases 0"| M
```

#### New tool: the conditional rule

A **conditional rule** tells the computer to do something only when a test is true. In Python:

- `if test:` runs the indented lines below it when the test is true.
- `else:` runs its own indented lines when the test is false.
- `==` asks "are these equal?", while a single `=` stores a value.

#### New procedure: sweep forward, then backward

A **forward and backward stress sweep** means raising the stress one level at a time, then lowering it the same way, while the system keeps its current state throughout. Here the stress is the farm phosphorus.

#### The complete program

```python
state = "clear"   # Memory: the lake's condition right now

# FORWARD SWEEP: turn farm phosphorus up
for outside in [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10]:
    if state == "murky":      # Step 1: mud depends on the lake as it arrives
        from_mud = 4
    else:
        from_mud = 0
    total = outside + from_mud    # Step 2: add up both supplies
    if total > 7:             # Step 3: apply the threshold rule
        state = "murky"
    else:
        state = "clear"
    print("up", outside, total, state)

# BACKWARD SWEEP: turn it down. Do NOT reset state.
for outside in [10, 9, 8, 7, 6, 5, 4, 3, 2, 1, 0]:
    if state == "murky":
        from_mud = 4
    else:
        from_mud = 0
    total = outside + from_mud
    if total > 7:
        state = "murky"
    else:
        state = "clear"
    print("down", outside, total, state)
```

The square brackets hold the levels, and the loop takes them in order. In your first simulation, a stock was carried from step to step. Here the thing carried is `state`.

#### Reading the results

| Farm input | Going up: total → state | Going down: total → state |
| --- | --- | --- |
| 0 | 0 → clear | 0 → clear |
| 1 | 1 → clear | 1 → clear |
| 2 | 2 → clear | 2 → clear |
| 3 | 3 → clear | 7 → **clear (recovers)** |
| 4 | 4 → clear | 8 → murky |
| 5 | 5 → clear | 9 → murky |
| 6 | 6 → clear | 10 → murky |
| 7 | 7 → clear | 11 → murky |
| 8 | 8 → **murky (tips)** | 12 → murky |
| 9 | 13 → murky | 13 → murky |
| 10 | 14 → murky | 14 → murky |

Between 4 and 7, the same farm input gives two different lakes. History decides which one you have.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 330" width="100%" role="img" aria-label="Lake state against farm phosphorus (svg_diagram): going up the lake turns murky at 8, going down it clears at 3">  
 <title>Two paths, one lake (svg_diagram)</title>  
 <line x1="70" y1="50" x2="70" y2="280" stroke="currentColor" stroke-width="1" />  
 <line x1="70" y1="280" x2="600" y2="280" stroke="currentColor" stroke-width="1" />  
 <path d="M90 236 H474 V96 H570" fill="none" stroke="`#2f7ed8`" stroke-width="4" />  
 <path d="M570 84 H234 V224 H90" fill="none" stroke="`#d9730d`" stroke-width="4" stroke-dasharray="10 6" />  
 <polygon points="336,229 352,236 336,243" fill="`#2f7ed8`" />  
 <polygon points="467,170 474,154 481,170" fill="`#2f7ed8`" />  
 <polygon points="368,77 352,84 368,91" fill="`#d9730d`" />  
 <polygon points="227,154 234,170 241,154" fill="`#d9730d`" />  
 <path d="M240 130 H468 M240 123 V137 M468 123 V137" fill="none" stroke="currentColor" stroke-width="1.5" />  
 <line x1="90" y1="28" x2="124" y2="28" stroke="`#2f7ed8`" stroke-width="4" />  
 <line x1="250" y1="28" x2="284" y2="28" stroke="`#d9730d`" stroke-width="4" stroke-dasharray="10 6" />  
 <g fill="currentColor" font-family="sans-serif" font-size="14">  
 <text x="132" y="33">going up</text>  
 <text x="292" y="33">going down</text>  
 <text x="62" y="95" text-anchor="end">murky</text>  
 <text x="62" y="235" text-anchor="end">clear</text>  
 <text x="354" y="120" text-anchor="middle">gap = 8 − 3 = 5</text>  
 <text x="234" y="262" text-anchor="middle">recovery: 3</text>  
 <text x="474" y="262" text-anchor="middle">tipping: 8</text>  
 <g text-anchor="middle">  
 <text x="90" y="297">0</text><text x="138" y="297">1</text><text x="186" y="297">2</text><text x="234" y="297">3</text><text x="282" y="297">4</text><text x="330" y="297">5</text><text x="378" y="297">6</text><text x="426" y="297">7</text><text x="474" y="297">8</text><text x="522" y="297">9</text><text x="570" y="297">10</text>  
 <text x="330" y="320">phosphorus from farms (units per year)</text>  
 </g>  
 </g>  
</svg>

#### Step 4: measure the gap

The **hysteresis gap** is the difference between the stress where the system tips and the stress where it recovers:

$$
\text{gap} = \text{tipping point} - \text{recovery point} = 8 - 3 = 5 \text{ units per year}
$$

The mud adds 4, yet we measured 5. The extra 1 comes from moving in steps of 1. With steps of 0.5 you would measure 4.5, and with steps of 0.1 you would measure 4.1. A sweep locates each flip only as finely as its steps.

### Faded Example

Now reverse a **trophic cascade** (an effect passed down a food chain). Fishing removes predators such as large lobsters, sea urchins multiply, and the urchins eat down a kelp (large seaweed) forest. What remains is a "barren": bare rock covered in urchins. Barrens can persist because the many urchins eat new kelp before it can grow.

A 2015 study of sites around the world (Ling and colleagues) reported that kelp typically collapsed above roughly **700 g** of live urchin per square metre, but recovered only below roughly **70 g**. Individual sites differ.

Here both thresholds are measured, so the program uses them directly. The word `and` means both tests must be true.

```python
state = "kelp"

for urchins in [0, 200, 400, 600, 800]:            # forward
    if state == "kelp" and urchins > 700:
        state = "barren"
    print("up", urchins, state)

# Line A: what, if anything, should happen to state here?

for urchins in [800, 600, 400, 200, 100, 50, 0]:   # backward
    if state == "barren" and ______:               # Line B
        state = "kelp"
    print("down", urchins, state)
```

> [!question] Faded Steps
>
> 1. What belongs at Line A?
> 2. Fill in the blank at Line B.
> 3. List the state at each level of the backward sweep.
> 4. Report the measured tipping point, recovery point and gap.
> 5. Divers cut urchins from 800 to 600 g per square metre. What happens in this model?

> [!check]- Answer & Why
>
> 1. **Nothing.** The backward sweep must start from the state the forward sweep produced, which is `"barren"`. That carried state is the memory.
> 2. `urchins < 70`. Recovery has its own, much lower threshold.
> 3. 800, 600, 400, 200 and 100 are **barren**. 50 and 0 are **kelp**.
> 4. Tipping point 800, recovery point 50, measured gap $800 - 50 = 750$ g per square metre. The thresholds typed into the code are $700 - 70 = 630$ apart. The difference comes from the coarse, uneven steps.
> 5. **Still barren.** 600 is below the tipping threshold of 700 but far above the recovery threshold of 70. Removing some urchins is not enough to reverse the cascade.

### Boundary Conditions & Failure Modes

| What goes wrong | What you see | What to do |
| --- | --- | --- |
| `state = "clear"` is placed inside the lake loop | Memory is wiped at every level; the lake clears at 7, leaving a gap of only one step | Set the starting state once, before the sweeps |
| Steps are too coarse | Flip points are off by up to one step each | Use smaller steps near the flips |
| Upward sweep stops too early | No tipping appears | Report "not found within this range", not "no tipping point" |
| Lake never clears, even at 0 | There is no recovery value to subtract | Report that cutting this stress alone fails; do not write "gap = 0" |
| Stress changes faster than the system responds | A delayed response can look like a gap | Hold each level until the state settles; a gap caused only by delay shrinks |

Two further limits matter when you judge real claims.

**The program does not prove that a real lake behaves this way.** We typed in the threshold and the mud release. The program shows what follows *if* those are right. Evidence has to come from measurements.

**Not every system has a meaningful gap.** Change the mud release from 4 to 0 and the lake tips at 8 and clears at 7. That remaining difference of 1 is just the step size. In this model, the self-maintaining feedback creates the hysteresis.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> A seagrass meadow keeps its water clear by holding the mud in place. Sewage makes the water cloudy by feeding algae. If the seagrass is lost, the loose bare mud adds **5** more units of cloudiness. If total cloudiness is **above 12**, the bed is bare; otherwise seagrass grows. It starts with seagrass.
>
> 1. Write a program that sweeps the sewage input from 0 to 16 and back in steps of 1.
> 2. Report the tipping point, recovery point and hysteresis gap.
> 3. After tipping, the town cuts sewage from 13 to 11. What is the state?
> 4. What changes if bare mud adds 13 instead of 5?

> [!check]- Answer & Why  
> **1. Program**
>
> 
>
```python
state = "seagrass"
up = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16]
down = [16, 15, 14, 13, 12, 11, 10, 9, 8, 7, 6, 5, 4, 3, 2, 1, 0]

for sewage in up:
    if state == "bare":
        from_mud = 5
    else:
        from_mud = 0
    if sewage + from_mud > 12:
        state = "bare"
    else:
        state = "seagrass"
    print("up", sewage, state)

for sewage in down:
    if state == "bare":
        from_mud = 5
    else:
        from_mud = 0
    if sewage + from_mud > 12:
        state = "bare"
    else:
        state = "seagrass"
    print("down", sewage, state)
```
>
> **2.** It tips at **13** and recovers at **7**, because $7 + 5 = 12$ is not above 12. The measured gap is $13 - 7 = 6$: the 5 from the mud plus one step.
>
> **3. Bare.** The total is $11 + 5 = 16$, still above 12.
>
> **4.** It never recovers, because even with no sewage the total is 13. There is no recovery point to report. Cutting sewage would have to be joined by action on the mud itself.

> [!question] Transfer: Check an Impact Claim  
> A consultant's report says: "This pond turned from clear to algae-covered when fertiliser runoff reached 50 kg per year. Our project will hold runoff at 45 kg per year. Because this is below the tipping point, the clear pond will return."
>
> Is the claim supported, overstated or unverifiable? Name the flaw and the evidence you would request.

> [!check]- Answer & Why  
> **Overstated.** The report's evidence describes the upward path only. It says where the pond tipped, not where it recovers. The conclusion assumes the two values are the same, which is exactly what hysteresis breaks. Keeping a *still-clear* pond below 50 might lower the risk of tipping, but that is a different claim from restoring a murky one.
>
> **Request:**
>
> - Records from this pond or closely matched ponds where runoff was *reduced*, showing the level at which clarity returned.
> - Measurements of phosphorus released from the bottom mud.
> - A monitoring plan with a matched control pond, sampled before and after (BACI), over enough time for a delayed response to appear.
> - The data behind the value of 50, since one observed flip may not locate the threshold well.

### Retention Anchors

**Decision triggers**

- "We will bring the stress back below the tipping point." Ask: **where is the measured recovery point?**
- "The system changed suddenly and now reinforces itself." Run the sweep **up and down**.

**Invariants**

- Set the starting state once, then carry it through both sweeps.
- Gap = tipping point − recovery point, in the units of the stress.
- The same stress level can give different states, depending on history.

**Error traps**

- Assuming that just below the tipping value means recovered.
- Reading a step-size or delay effect as true hysteresis.
- Writing "gap = 0" when no recovery was found.
- Treating a program with typed-in thresholds as evidence about a real place.
