## Power Takes Every Path

### Advance Organizer

**Where you are:** Chapter 4, on the transmission system, the high-voltage wires between generation and load.

**Two refreshers:**

- **Networks of independent parts:** A network is nodes joined by links, and its parts can respond to what happens locally without a central command.
- **High-voltage transmission:** Raising voltage moves the same power with less current, which cuts the heat lost in the wire.

**The problem:** On 14 August 2003, three 345 kV lines in Ohio went out of service between 3:05 and 3:41 pm EDT. When a line **opens** (is disconnected, like a switch turned off), where does its power go? And what makes a line open?

### Entry Prediction

> [!question] Commit before reading on  
> A plant sends 300 MW to a city over two power lines built the same way. The North line is short. The South line is **twice as long**. The sales contract says the power travels "via South."
>
> 1. How much flows on South: 300 MW, 150 MW or 100 MW?
> 2. If North opens, what happens to South?

> [!check]- Answer & Why
>
> 1. **100 MW.** North is twice as easy to flow through, so it takes twice as much: 200 MW North and 100 MW South. The contract does not steer anything.
> 2. **South jumps to 300 MW.** The plant is still sending and the city is still taking 300 MW, and South is the only path left. Its flow triples.

### Intuition to Formalism

#### Concrete: one plant, one city, three routes

A plant sends 700 MW to a city. There are three routes:

- **Path A:** a short direct line.
- **Path B:** a direct line twice as long.
- **Path C:** two lines joined at a midway **substation** (a site where lines connect and switch).

Each path has some **opposition** to alternating current (engineers call it **impedance**). For similar lines, twice the length means twice the opposition. When lines sit end to end, their oppositions add.

On big transmission lines, opposition comes mostly from a magnetic effect around the wire. It is different from resistance, the part that turns current into heat.

#### Representational: draw it, then tabulate it

```mermaid
flowchart LR
    P["Plant<br/>sends 700 MW"] -->|"A: opposition 10<br/>carries 400, limit 450"| X["City<br/>takes 700 MW"]
    P -->|"B: opposition 20<br/>carries 200, limit 350"| X
    P -->|"C1: opposition 15<br/>carries 100, limit 200"| M["Midway substation"]
    M -->|"C2: opposition 25<br/>carries 100, limit 200"| X
```

Define the **ease** of a path as 1 divided by its opposition. Each path's share is its ease compared with the total ease.

| Path | Opposition | Ease | Share | Flow | Limit |
| --- | --- | --- | --- | --- | --- |
| A | 10 | 4/40 | 4/7 | 400 MW | 450 MW |
| B | 20 | 2/40 | 2/7 | 200 MW | 350 MW |
| C | 15 + 25 = 40 | 1/40 | 1/7 | 100 MW | 200 MW |
| **Total** |  | **7/40** | **1** | **700 MW** |  |

#### Abstract: the flow split rule

**Flow split across parallel paths:** when several paths join the same two points, power uses all of them, and easier paths carry more.

$$
\text{flow on a path} = \text{total transfer} \times \frac{\text{ease of that path}}{\text{sum of eases of all connected paths}}
$$

When a path opens, delete its ease from the bottom of the fraction and recalculate every share.

### First-Principles Mechanism & Misconceptions

#### Why the flow splits

No wire knows where the power is "meant" to go, and nothing picks a route. All three paths connect the same two points, so they all feel the same **push** between those points. Each lets through an amount that matches its ease.

In an alternating-current grid, that push is a small timing offset between the voltage waves at the two ends.

When a line opens, the plant and city have not yet changed anything. The same 700 MW must still cross, so it redistributes over what remains, with no command from anyone.

#### Why a busy line sags

The **thermal limit** is the most a line is allowed to carry without getting too hot. Physically it is a limit on current. At a steady voltage, current and MW rise together, so this unit states it in MW.

The chain runs like this:

1. Current heats the wire at a rate of $I^2R$, so doubling current gives four times the heating.
2. Heat is a stock: current pours it in, and the surrounding air carries it away.
3. If more comes in than leaves, the wire's temperature climbs over **minutes**, not instantly.
4. Hot metal expands, so the wire between two towers gets longer.
5. A longer wire hangs lower. This is **sag**.
6. If the gap to a tree or the ground gets too small, electricity can jump across (a **flashover**).
7. Protective equipment detects the surge and opens the line.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 300" role="img" style="width:100%;max-width:640px;height:auto;">  
<title>Conductor sag: cool wire versus hot wire (svg_diagram)</title>  
<line x1="30" y1="270" x2="610" y2="270" stroke="currentColor" stroke-width="2" />  
<line x1="80" y1="270" x2="80" y2="60" stroke="currentColor" stroke-width="5" />  
<line x1="560" y1="270" x2="560" y2="60" stroke="currentColor" stroke-width="5" />  
<path d="M80,70 Q320,190 560,70" fill="none" stroke="`#3b82f6`" stroke-width="3" />  
<path d="M80,70 Q320,310 560,70" fill="none" stroke="`#ef4444`" stroke-width="3" stroke-dasharray="9 6" />  
<line x1="320" y1="270" x2="320" y2="255" stroke="`#16a34a`" stroke-width="8" />  
<circle cx="320" cy="230" r="28" fill="none" stroke="`#16a34a`" stroke-width="3" />  
<line x1="248" y1="219" x2="317" y2="197" stroke="currentColor" stroke-width="1" />  
<text x="320" y="115" text-anchor="middle" font-size="14" fill="currentColor">Cool wire: higher</text>  
<text x="370" y="220" font-size="14" fill="currentColor">Hot wire: longer, lower</text>  
<text x="150" y="228" font-size="14" fill="currentColor">Small gap</text>  
<text x="320" y="292" text-anchor="middle" font-size="14" fill="currentColor">Tree under the line (svg_diagram)</text>  
</svg>

The limit changes with the weather. A hot, still day removes less heat than a cold, windy one, so the same wire can safely carry less.

#### Worked example: Path A opens

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Fix the transfer | Still 700 MW | Opening a line does not by itself change what the plant sends or the city takes. |
| 2. Remove A | B ease 2/40, C ease 1/40 | An open path can carry nothing. |
| 3. New shares | B = 2/3, C = 1/3 | Shares are taken from the remaining total, 3/40. |
| 4. New flows | B = 466.7 MW, C = 233.3 MW | They must still add to 700. |
| 5. Check limits | B over 350, C over 200 | A connected path can receive more than it is allowed to carry. |
| 6. Check heating | (7/3)² ≈ 5.4 times as much | Both flows grew by 7/3, and heat follows current squared. |

A's 400 MW did **not** split in half. B gained 266.7 MW and C gained 133.3 MW, in the same 2-to-1 ratio as their eases.

**How much transfer would fit with A open?** Solve for the total, $T$, on each path:

- B: $\frac{2}{3}T \le 350$, so $T \le 525$ MW.
- C: $\frac{1}{3}T \le 200$, so $T \le 600$ MW.

Both must be satisfied, so take the smaller value: **525 MW**.

#### Faded example: your turn

> [!question] Path B opens instead (A and C stay connected)  
> Start from 700 MW. Find the new shares and flows, identify any line over its limit, and find the largest transfer that fits with B open.

> [!check]- Answer & Why
>
> - Eases are A = 4/40 and C = 1/40, so the shares are **4/5 and 1/5**.
> - Flows are **A = 560 MW** and **C = 140 MW**.
> - **A is over** its 450 MW limit. C is within its 200 MW limit.
> - A requires $\frac{4}{5}T \le 450$, so $T \le 562.5$ MW. C would allow 1,000 MW, so A sets the answer at **562.5 MW**.
>
> A takes most of B's lost flow because A is the easiest remaining path. Spare room on C does not attract extra power.

#### Misconception 1: "Power follows the contract"

> [!question] Predict  
> Start with an otherwise empty version of the three-path network. A city buys 350 MW from the plant, and the contract names Path B, whose limit is 350 MW. How much actually flows on B?

> [!check]- Answer & Why  
> **Refute:** Only **100 MW** flows on B (2/7 of 350). A carries 200 MW and C carries 50 MW.
>
> **Repair:** Keep two ideas separate.
>
> - The **contract path** is the route written into the agreement, used for booking and payment.
> - The **physical path** is where the power flows, set by the network and by every injection and withdrawal.
>
> The difference is often called **loop flow**. If another company owns A, its line carries 200 MW of a deal it may not be part of. Nor is any power labeled as this buyer's: the contract is bookkeeping about who put in and who took out.

#### Misconception 2: "A line goes out only if something cuts it"

> [!question] Predict  
> Ohio's Harding–Chamberlin line opened on 14 August 2003 while carrying only about 44% of its rating (its stated limit). Nobody cut it. What could have happened?

> [!check]- Answer & Why  
> **Refute:** The line contacted a tree. The U.S.–Canada investigation found that trees had not been kept clear enough.
>
> **Repair:** A rating assumes the required clearance exists. A line can leave service because of heat and sag, overgrown vegetation, lightning, protective equipment reacting to high current, or a planned shutdown. Physical cutting is only one possibility.

#### Where the simple rule stops

- **It is a simplified model.** It treats voltage as steady and ignores the small effect of losses on the split.
- **Real grids have cross-links.** Computers solve all the paths together using the same physics.
- **Many sales happen at once.** Each spreads over the network. On any one line, same-direction flows add and opposite flows subtract.
- **Some equipment can steer power.** A direct-current (one-way, not alternating) link carries an amount set by its controls. Special transformers can also shift flow between alternating-current paths.
- **Heat is only one limit on a line.** It is the one covered here.

### Contrasting Cases

| Case | What sets the route or amount? | What happens if a piece fails? |
| --- | --- | --- |
| Parallel alternating-current lines | Relative ease of each path | Remaining paths pick up the flow automatically |
| Two lines end to end (C1 and C2) | No choice: the same flow crosses both | Opening either one stops all of Path C |
| Direct-current link beside alternating-current lines (special case) | Controls set the link's amount | If the link fails, the other lines pick up the flow |
| Delivery truck (**non-example**) | A dispatcher picks one road | The load waits or is deliberately rerouted |

The key test is whether there is **another connected route between the same points**. Lines in series depend on one another. Parallel lines can take over for one another, but only by carrying more.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain (a) why one line's flow rises when a parallel line opens, and (b) how a line can leave service from heavy current with nothing cutting it.

> [!check]- Answer & Why  
> **(a)** The same transfer remains, but there are fewer paths. Their shares are recalculated by ease.
>
> **(b)** More current creates more heat. Temperature rises over minutes, the metal expands, the wire sags, clearance shrinks, a flashover can occur, and protection opens the line.

> [!question] 2. Discrimination  
> True or false? Give a reason for each.
>
> 1. "The contract uses the eastern line, so the western line is unaffected."
> 2. "If C1 opens, C2 takes over its flow."
> 3. "A direct-current link can carry an amount chosen through its controls."

> [!check]- Answer & Why
>
> 1. **False.** A contract does not change the physical ease of any path.
> 2. **False.** C1 and C2 are end to end, so opening C1 also stops flow through C2.
> 3. **True.** Its controls set the flow, within the equipment's limits, unlike an ordinary alternating-current line.

> [!question] 3. Novel transfer: review a proposal  
> A new plant proposes to send 600 MW to a town over three parallel alternating-current paths with no other power flows:
>
| Path | Opposition | Limit |
| --- | --- | --- |
| East | 30 | 340 MW |
| West | 30 | 340 MW |
| Long | 60 | 220 MW |
>
> The proposal says: "All power is contracted on East, so West and Long are unaffected."
>
> Find the normal flows, then the flows with East open. What is the largest transfer that fits with East open?

> [!check]- Answer & Why
>
> - **The claim is false.** The eases are in the ratio 2 : 2 : 1, giving East **240**, West **240** and Long **120 MW**.
> - **East open:** West carries **400 MW**, over its limit. Long carries **200 MW**, within its limit.
> - **Largest transfer:** West requires $\frac{2}{3}T \le 340$, so $T \le 510$ MW. Long allows 660 MW. The answer is **510 MW**.
>
> The proposal looks acceptable with every line connected, but that does not show it remains within limits after East opens.

> [!question] 4. Spiral link  
> In the 2003 Harding–Chamberlin outage, classify (a) the poorly cleared trees and (b) the moment of tree contact as a trigger or a contributing condition. Then explain what "independent parts" means for the flow that line had been carrying.

> [!check]- Answer & Why  
> **(a)** Poor clearance was a **contributing condition**: it existed beforehand and made failure possible.
>
> **(b)** Tree contact was the **trigger** for that line opening.
>
> The line's protection acted on what it measured locally. The flow then moved to other connected paths through physics, without waiting for a central instruction.

### Retention Anchors

**Primitives**

- **Flow split:** all connected parallel paths carry power; easier paths carry more.
- **Thermal limit:** the allowed loading that keeps a line from getting too hot.
- **Contract path vs. physical path:** the booked route vs. the actual flow.

**Causal edges**

- Line opens → remaining shares change → flows on parallel paths rise.
- Current rises → heating rises → wire warms over minutes → sag increases → clearance shrinks.
- Clearance too small → flashover → protection opens the line.

**Refuted misconceptions**

- ~~Power follows the contract.~~ It follows the physical network.
- ~~Only cutting removes a line from service.~~ Sag, trees, lightning, protection and planned work can too.

**One-line test:** When a line opens, ask what transfer remains, which paths are still connected, how they share it, and whether each stays within its limit.
