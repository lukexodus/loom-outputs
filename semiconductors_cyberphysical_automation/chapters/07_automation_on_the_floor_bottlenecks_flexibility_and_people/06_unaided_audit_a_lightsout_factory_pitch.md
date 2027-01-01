## Unaided: audit a lights-out factory pitch

### Advance Organizer

A **lights-out** pitch proposes a factory with no workers on the floor, so the lights could be off.

**Goal:** given a pitch you have not seen, sort its tasks into **automate**, **assist** (a machine helps, a person decides) or **keep manual**. Then name the slowest step and the failure costs the pitch left out.

**What you need already:**

- **Volume, variety and changeovers (ch07.it04):** high volume of one stable product favours dedicated machines, while frequent product switches favour flexible machines or people.
- **People in the loop (ch07.it05):** people who only watch a machine lose attention and skill, yet may be called in for the hardest moments.

**Use this procedure** when someone proposes replacing people with machines. It reuses your habit from *cross-examine a smart-control pitch* (ch06.it07): find what the claim silently assumes.

### A reversal to keep in mind

This connects to *The factory that took robots out* (ch07.it01). In 2018, Tesla's CEO Elon Musk admitted the company had relied too heavily on robots to build the Model 3, and it scrapped a complex conveyor system ([Fortune](https://www.fortune.com/2018/04/13/tesla-elon-musk-robot-human-model-3/)). One robot placed fibreglass padding on battery packs. It frequently failed to pick up the material and stopped the line, and Musk said the part turned out to be unnecessary ([BGR](https://bgr.com/?p=5627900)). [Fortune](https://www.fortune.com/2018/04/13/tesla-elon-musk-robot-human-model-3/)[bgr](https://bgr.com/?p=5627900)

[Inference] This is a company's own account plus press reporting, not a controlled comparison. It shows that over-automation can hurt, not that people always beat robots.

> [!question] Entry Prediction  
> A plant builds thermostat circuit boards in four stations, one after another. Each rate is the good boards per hour that station can handle today.
>
| Station | Task | Today | Rate |
| --- | --- | --- | --- |
| A | Place chips on the board | Machine | 500 |
| B | Check solder joints | Camera plus person | 450 |
| C | Plug a floppy ribbon cable into the screen | People | 400 |
| D | Power up and test | Machine | 360 |
>
> The pitch says: "A 500-per-hour robot replaces the cable team. Zero operators. Output up 50%." What happens to output?

> [!check]- Answer & Why  
> Output cannot rise 50%, and it will probably **fall**. Station D is the **bottleneck** (the slowest step), so the line makes at most 360 per hour however fast C becomes. A robot that struggles with floppy parts can also drop below 360 and become the new bottleneck.
>
> The naive mistake is to compare the robot's top speed with the people it replaces, instead of asking what limits the whole line.

### Conceptual Why + Worked Example

#### Three tools

**1. Task-by-task automation fit.** Judge each task separately, never "the factory". One line can contain a task ideal for a machine next to one that defeats it.

**2. Failure-cost inventory.** For each proposed machine, list what can go wrong, how often, how it is noticed, who recovers it and what each event loses. A pitch usually describes the machine while it is running. This list describes it when it is not.

**3. Hybrid work cell design.** A **work cell** is a group of neighbouring stations run as one unit. In a hybrid cell, machines and people each have named tasks, named handoffs, a **buffer** (a small stock of parts waiting between stations) and a **fallback** (what happens when a machine stops).

Here is the thermostat line kept as a hybrid cell. Follow a board from the placement station to the tester, and notice where the person judges and where the parts wait.

<!-- tapestry-visual:start id=ch07.it06.v1 -->
![Top view of a line where a machine places chips, a camera flags boards for a person, people plug in cables, boards wait in a small rack, then an automated tester checks them.](Attachments/ch07_it06_v1.jpg)
*A hybrid cell: each task has its own owner, and a buffer absorbs short stops.*
<!-- tapestry-visual:end id=ch07.it06.v1 -->

#### The sorting path

The questions below are a teaching rule of thumb, not an industry standard.

```mermaid
flowchart TD
    T["Take one task"] --> N{"Does it need to exist?"}
    N -- "No" --> X["Remove it"]
    N -- "Yes" --> H{"Can a person do it safely and precisely enough?"}
    H -- "No" --> M["Automate, with a safe stop and a person to diagnose"]
    H -- "Yes" --> V{"How well can a machine sense and handle it?"}
    V -- "Poorly" --> K["Keep manual"]
    V -- "Routine cases only" --> S["Assist: machine does routine part, person decides the rest"]
    V -- "Reliably" --> W{"Still worth it after failure costs?"}
    W -- "No" --> K
    W -- "Yes" --> A["Automate"]
```

"Reliably" means across the **validated operating range**: the conditions under which the machine has actually been tested.

#### Step 1: sort each task

| Station | What the task is like | Sort | Why |
| --- | --- | --- | --- |
| A: place chips | Identical parts, fixed positions | Automate | Little variation |
| B: check joints | Most joints clear, some ambiguous | Assist | Camera screens, person judges doubtful ones |
| C: plug cable | Cable bends differently each time | Keep manual | Hard to grip and align |
| D: test | Same electrical test every time | Automate | Clear pass or fail rule |

#### Step 2: find the bottleneck

Do this before pricing anything, because speeding up a non-bottleneck adds no output. Today the line rate is the smallest of 500, 450, 400 and 360, which is **360 at station D**.

#### Step 3: take inventory of the cable robot's failures

The numbers are invented for practice. The robot's top speed is 500 per hour. It runs 14 minutes on average between jams, and a nearby person clears a jam in 6 minutes. With nobody on the floor, getting someone there adds 9 minutes.

**Uptime** is the share of time the machine is running:

$$
\text{uptime}=\frac{\text{run time}}{\text{run time}+\text{stop time}}
$$

- Person nearby: $14/(14+6)=0.70$, so $500\times0.70=350$ per hour.
- Lights out: $14/(14+15)\approx0.48$, so $500\times14/29\approx241$ per hour.

The key step is that **removing the person changes the uptime itself**. A robot figure measured with engineers standing beside it does not carry over to an empty floor.

This is generous to the pitch: it assumes full speed, perfect quality and no new stops at other stations. Buffers cannot rescue it either. They cover short stops, but if station C *averages* less than station D needs, any buffer eventually empties.

#### Step 4: extend the inventory to the other losses

| Failure | How big | What the pitch must answer |
| --- | --- | --- |
| Cable jam | 24 per 8-hour shift with a person nearby | Who clears it, and how fast? |
| Camera with no person: good boards flagged | See below | Scrap them, or pass doubtful ones? |
| Placement machine or tester stops | Not given | Ask for stop frequency and length |
| Robot out for a whole day | Not given | Can anyone still plug cables by hand? |

For the camera, suppose 1% of boards are bad, it catches all of those, and it wrongly flags 5% of good ones. At 360 boards per hour:

$$
\text{real flags}=360\times0.01=3.6 \qquad \text{false flags}=360\times0.99\times0.05\approx17.8
$$

Most flagged boards are good, because good boards vastly outnumber bad ones (the **base rate**). Without a person, about 18 good boards an hour are discarded, or the camera is loosened and risks passing bad ones.

The last row matters too. Lisanne Bainbridge's 1983 paper *Ironies of Automation* argued that automating most of the work leaves operators responsible for what cannot be automated, while they no longer practise the needed skills ([Automatica 19(6)](https://doi.org/10.1016/0005-1098(83)90046-8)). [wikipedia](https://wikipedia.com/wiki/Lisanne_Bainbridge)

#### Step 5: design the cell and answer the pitch

| Option | Rate at C | Line rate | Change from today |
| --- | --- | --- | --- |
| Today | 400 | 360 | none |
| Cable robot, person nearby | 350 | 350 | about 3% lower |
| The pitch, lights out | 241 | 241 | about 33% lower |
| Keep cable team, add second tester (D = 720) | 400 | 400 | about 11% higher |

The best output here comes from adding machinery **at the bottleneck**, keeping people where parts vary, and keeping a person on the camera's doubtful cases. The goal is good output at acceptable cost and risk, **not the highest share of automated tasks**.

A model reply: *"Testing limits this line, so a faster cable station adds nothing. Unattended, your robot becomes the bottleneck at about 241 per hour. Show us jam rates, recovery times and what happens to flagged boards."*

### Faded Example

A chip test-and-pack plant ships **trays** (flat holders of chips). The pitch: "A robot arm packs every order. Lights out."

- Testers handle 280 trays per hour, and manual packing handles 300.
- The robot's top speed is 400. It runs 27 minutes between stops. A stop lasts 3 minutes with a person nearby and 13 minutes without.
- The robot has a one-time cost of $480,000 and claims to save $0.12 per tray.
- With a person nearby, clearing and repacking costs average $0.04 per tray.
- The plant expects to pack 5,000,000 trays before the tray design changes.

> [!question] Fill Step 1: sort these three tasks  
> (a) Carry identical trays along a fixed route. (b) Decide what to do with a tray that arrived cracked in an unfamiliar way. (c) Pack mixed orders with frequently changing contents.

> [!check]- Answer & Why  
> (a) **Automate:** same object, same path.  
> (b) **Keep manual:** rare and varied, so there is little to program or test against.  
> (c) **Assist** is a sensible start: a screen and scanner tell the packer what goes in and catch mistakes, while hands absorb the variety. Full automation needs evidence about changeover time and stops across the real product mix.

> [!question] Fill Steps 2 and 3: rates and bottleneck  
> Find the robot's rate with and without a person. What is the line rate in each case?

> [!check]- Answer & Why  
> With a person: $27/30=0.90$, so $400\times0.90=360$. The line stays at **280**, limited by the testers.  
> Lights out: $27/40=0.675$, so $400\times0.675=270$. The line falls to **270**.
>
> A robot with a higher top speed than the testers still becomes the bottleneck once recovery is slow.

> [!question] Fill Step 4: break-even with failure costs  
> Keep a person nearby. Find the break-even volume as claimed, then with failure costs included. Does the choice flip?

> [!check]- Answer & Why  
> As claimed: $480{,}000/0.12=4{,}000{,}000$ trays.  
> With failures: the saving is $0.12-0.04=0.08$, so $480{,}000/0.08=6{,}000{,}000$ trays.
>
> At 5,000,000 expected trays, the choice **flips**: the claim says the robot pays for itself, but the failure costs say it does not. A design that stays in use for longer, or fewer failures, could flip it back.

### Boundary Conditions & Failure Modes

| Where the simple procedure breaks | What to do instead |
| --- | --- |
| People cannot do the task: placement is too fine, chemicals are hazardous, or people would shed particles that cause killer defects | Automate. The fallback is a **safe stop**, not hand work |
| No buffers between stations | Do not just take the slowest rate. Uptimes of stations in series multiply: two at 0.90 give about 0.81, if they stop independently |
| Stop data come from a lab demo or short trial | Treat volume-production uptime as unknown |
| New product, so failure frequencies are unknown | Write "unknown" in the inventory, never zero, and find the flip point |
| Volume, variety or machine ability changes | Sort again. "Keep manual" is not permanent |
| Pitch says a **digital twin** (a live-updated computer model) removes the need for people | Ask where it was validated. Live data cannot add a failure cause the model leaves out |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A lamp-electronics line has three stations in series with ample buffers.
>
| Station | Today | Today's rate per hour | Proposed robot |
| --- | --- | --- | --- |
| Screw on a metal cooling plate (identical parts) | People | 200 | Top speed 300; runs 57 min between stops; 3 min to clear |
| Solder two loose wires (positions vary) | People | 260 | Top speed 320; runs 12 min between stops; 4 min to clear |
| Light-up check | Machine | 500 | No change |
>
> With nobody on the floor, each stop lasts 8 minutes longer. The pitch automates both manual stations, runs lights out and claims 250 per hour.
>
> Sort the tasks, test the claim, propose a cell and list two omitted costs.

> [!check]- Answer & Why  
> **Sort:** screwing: automate. Wire soldering: keep manual, or assist with a holder that positions the board. Light check: stays automated.
>
> **Pitch:** screwing gets $300\times57/68\approx251$. Soldering gets $320\times12/24=160$. The line makes **160**, which is 20% below today and far below 250.
>
> **Hybrid cell:** the screw robot with a person nearby gets $300\times57/60=285$. Manual soldering stays at 260. The line makes **260**, 30% above today, beating the pitch's own claim with less automation. Screwing was the bottleneck, so automating it helps. Soldering is the next bottleneck.
>
> Keeping the soldering robot, even attended, gives $320\times12/16=240$, which is less than 260.
>
> **Omitted costs (any two):** jam recovery labour, parts damaged in jams, slower recovery when unattended, loss of hand-soldering skill, no fallback if a robot is down for long.

> [!question] Transfer: a new setting  
> A packaging firm pitches: "Our lights-out line joins five small chips (**chiplets**) into each 3 nm product. A digital twin predicts every fault, so no engineers are needed on site."
>
> Each attach step normally succeeds 98% of the time, independently. Suppose an unnoticed drift lowers this to 93% on a new, larger base plate. What do you sort where, what is lost per 1,000 packages, and what is wrong with the reasoning?

> [!check]- Answer & Why  
> **Sort:** moving parts and attaching chiplets: automate, because hands cannot place them finely or consistently enough. Routine image checks: assist. Diagnosing an unfamiliar defect pattern and deciding to restart: keep with an engineer, helped by the data.
>
> **Loss:** $0.98^5\approx0.904$ and $0.93^5\approx0.696$, so about 904 good packages become 696. That is about 208 more failed packages, and each may waste chiplets that had already tested good.
>
> **Reasoning:** a new, larger plate may bend differently when heated. If the twin was never validated on it, or omits that bending, it can report normal operation while failures pile up. The inventory needs inspection delay, who responds and how the line stops safely. "3 nm" is a product label and says nothing about how reliably the parts can be joined.

### Retention Anchors

**Decision triggers**

| When you hear | Do this |
| --- | --- |
| "No workers needed" | Split the line into tasks |
| "Our robot is faster" | Find the line's bottleneck first |
| "99% uptime" | Ask who was nearby when it was measured |
| "AI or a twin handles exceptions" | Ask which exceptions were tested |

**Invariants**

- With ample buffers, the slowest average station sets the line rate.
- Longer recovery lowers uptime, even if the machine is unchanged.
- Every automated task needs a named fallback: hand work or a safe stop.

**Common error traps**

- Treating a higher automation percentage as the goal.
- Comparing a robot's top speed with people's real rate.
- Forgetting that skills fade before the day they are needed.
- Swinging to the opposite error: some tasks really must be automated.

**The whole procedure:** split, sort, find the bottleneck, inventory the failures, design the cell, answer the claim.
