## Chapter 4 Synthesis: Wires, Voltage and Cascading Failure

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Power must travel from plants to users"] --> B["Current I = P / V"]
    B --> C["Losses and heating: I²R"]
    A --> D["Power splits across all connected paths"]

    N["N−1 test: remove one, recalculate"] --> M["Security margin limits transfer"]
    D --> M
    M --> G["Congestion: costlier local plants run"]
    G -->|"import plus local supply too small"| S["Load shedding"]

    C --> T["Wire warms and sags"]
    T --> O["Fault or protection opens equipment"]
    D -->|"heavy flow"| VL["Voltage falls"]
    D -->|"light flow"| VH["Voltage rises"]
    VL --> O
    VH --> O
    F["Supply and demand mismatch"] --> FQ["Frequency moves"]
    FQ --> O

    O -->|"flow redistributes"| D
    O -->|"link opens"| I["Islands, each must self-balance"]
    I --> F
    I -->|"cannot balance"| K["Blackout"]
    K --> R["Black start: restore in blocks, then rejoin"]

    L["Operators lose sight"] -->|"no timely brake"| O
```

The loop to notice is **equipment opens → flows and voltages change → more equipment opens**. N−1 testing aims to stop it before it starts, and islanding changes its shape.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure if mixed up |
| --- | --- | --- | --- |
| **A:** $I^2R$ **vs B:** $V^2/R$ | You know the current through the line, $I = P/V$ | You know the voltage *drop across* the line's resistance | Using operating voltage in $V^2/R$ gives a nonsense loss |
| **A:** Contract path **vs B:** physical path | Asking who booked or pays for a transfer | Asking which lines heat up | An "unrelated" line overloads unnoticed |
| **A:** Congestion **vs B:** supply shortfall | A grid limit stops cheap power from arriving | Total available generation is below demand | Building plants on the wrong side of the limit |
| **A:** Redispatch **vs B:** load shedding | Other plants can make up the power where it is needed | Imports plus local capability cannot meet demand in time | Cutting customers needlessly, or waiting too long |
| **A:** Survived a loss **vs B:** secure | Everything is within limits *now* | It would also stay within limits after the *next* listed loss | Relaxing while one trip from a cascade |
| **A:** Frequency problem **vs B:** voltage problem | Real power is out of balance across the connected grid | Reactive power is out of balance in a particular place | Adding MW or inertia when local voltage control is needed |
| **A:** Thermal limit **vs B:** voltage band | Checking whether a line gets too hot | Checking whether each location is between floor and ceiling | Passing line loadings while voltage runs away |
| **A:** Interconnect **vs B:** island | Neighbours can supply help | Separation keeps trouble from spreading | A link carries trouble, or an island lacks the balance to survive |

### Interleaved Practice Set

For these exercises, ignore reactive effects unless mentioned, and use the simplified $I = P/V$ model from this chapter.

> [!question] Problem 1: The half-empty lines  
> A city needs 900 MW. Two identical lines, each rated 500 MW, bring in power costing USD 30/MWh. A local plant can produce up to 600 MW at USD 80/MWh. The operator must survive the loss of either line with no time to redispatch, and the line rating is the same before and after the loss. Ignore losses.
>
> 1. How much must the local plant produce?
> 2. A manager says, "Each line is only half loaded. That's waste." Respond.
> 3. If this condition lasts 300 hours a year, what running-cost saving could a fix claim?
> 4. Would a third identical line remove this constraint?

> [!check]- Answer & Why
>
> 1. After one line is lost, the other can carry 500 MW. So the local plant must produce at least $900 - 500 = 400$ MW.
> 2. Each line carries 250 MW, or 50%. If one trips, the other jumps to 500 MW, exactly its rating. The spare room is the security margin.
> 3. $300 \times 400 \times (80 - 30) =$ **USD 6 million a year**.
> 4. Yes, for line losses at this demand. Losing one of three leaves 1,000 MW of rating, enough for 900 MW if the identical lines share equally.
>
> **Why it matters:** USD 6 million is a benefit to compare with the new line's yearly cost and with alternatives. It does not prove the line should be built. A full study would also test losing the local plant and check voltage.

> [!question] Problem 2: After the first trip  
> Three parallel paths carry 900 MW.
>
| Line | Flow | Rating | Share of X's lost flow |
| --- | --- | --- | --- |
| X | 400 MW | 500 MW | n/a |
| Y | 300 MW | 550 MW | 0.6 |
| Z | 200 MW | 300 MW | 0.4 |
>
> X trips.
>
> 1. Find the new flows.
> 2. By what factor does resistive heating in Z rise, at unchanged voltage and resistance?
> 3. What total transfer gets Y and Z within their ratings now?
> 4. Is that transfer N−1 secure? Assume Y and Z are the only paths, and either one takes the whole transfer if the other trips.

> [!check]- Answer & Why
>
> 1. $Y = 300 + 0.6(400) = 540$ MW, within 550. $Z = 200 + 0.4(400) = 360$ MW, above 300.
> 2. $(360/200)^2 = 1.8^2 = 3.24$ times.
> 3. Z takes 40% of the remaining transfer, so $0.4P \le 300$ gives $P \le 750$ MW. That is a 150 MW cut. Y then carries 450 MW.
> 4. No. If Z trips, Y gets 750 MW. If Y trips, Z gets 750 MW. To pass both tests, $P$ must be at most **300 MW**, the smaller rating.
>
> **Why it matters:** "No line is overloaded now" and "secure" are different claims. Heating and sag take time, which may give operators a window to redispatch or shed load.

> [!question] Problem 3: Read the order  
> Lines are lightly loaded, and a region's voltage is climbing while frequency is steady. Then:
>
| Time | Event |
| --- | --- |
| 12:00:40 | A plant that was absorbing reactive power trips on high voltage |
| 12:00:50 | Voltage rises faster, and two more plants trip |
| 12:01:00 | Frequency starts falling |
| 12:01:05 | The link to the neighbouring grid opens |
| 12:01:10 | Blackout |
>
> What class of problem came first? A commentator says, "Frequency collapsed, so more inertia would have prevented it." Evaluate that claim, and name the earliest missing defense.

> [!check]- Answer & Why  
> **Voltage** came first.
>
> - **Order:** voltage rose before frequency moved.
> - **Mechanism:** losing an absorbing plant raises voltage, which can trip more plants. The lost generation then pulls frequency down.
> - **Removal:** if enough reactive absorption had held voltage inside its band, the first trip plausibly would not have happened.
>
> Inertia slows frequency change but does not by itself control local voltage. The earliest missing defense shown is **enough fast, local voltage control**.
>
> **Boundary:** the table does not show *why* voltage began climbing beyond the light loading, or whether available controls failed or were never scheduled. It also does not prove that this was the only cause.

> [!question] Problem 4: The upgrade pitch  
> A line has $R = 10\ \Omega$ and runs at 220 kV. It carries 440 MW for 4,380 hours a year and 220 MW for the other 4,380 hours. Raising it to 440 kV would cost the equivalent of USD 10 million a year. Lost energy is worth USD 50/MWh, and resistance is unchanged.
>
> Does loss reduction alone justify the upgrade? (kA² × Ω = MW)

> [!check]- Answer & Why
>
| Period | Current at 220 kV | Loss | Annual energy lost |
| --- | --- | --- | --- |
| High load | 2 kA | 40 MW | 175,200 MWh |
| Low load | 1 kA | 10 MW | 43,800 MWh |
| **Total** |  |  | **219,000 MWh** |
>
> Doubling voltage quarters the loss, to 54,750 MWh. The saving is 164,250 MWh, worth about **USD 8.2 million a year**.
>
> That is less than USD 10 million, so **losses alone do not justify it**. It could still be worthwhile if it also relieves congestion or improves security, but those benefits must be shown.
>
> **Trap:** using the 330 MW average gives only 197,100 MWh, which understates the loss because loss depends on power squared.

### Novel Transfer Challenge

> [!question] The customers who vanished  
> Distant generators send 1,000 MW over two long lines into a region. Of this, 600 MW serves a cluster of data centres and 400 MW serves other users. A brief voltage disturbance makes every data centre switch to its own backup power within a second.
>
> 1. Which way does frequency move at first?
> 2. What happens to line flow, line losses and voltage?
> 3. An engineer says, "We passed N−1 for every line and generator, so we tested this." Did they?
> 4. The data centres want to reconnect all 600 MW at once. What would you advise?

> [!check]- Answer & Why
>
> 1. **Up.** Generators are briefly producing about 600 MW more than is being used.
> 2. Line flow into the region falls from 1,000 to about 400 MW. At similar voltage, current falls to 0.4 of its old value and losses to $0.4^2 = 0.16$. The lighter lines absorb less reactive power, so **voltage tends to rise**. If high voltage trips equipment that was absorbing reactive power, it can rise further.
> 3. **Not from what they described.** Their list covers lines and generators. This is a sudden loss of load, spread across many sites but triggered by one shared cause. It should be added as a contingency and checked for frequency, voltage and line flows.
> 4. Reconnect **in blocks**, confirming after each that generation can follow, frequency has settled, and voltage and line loadings are within limits. One 600 MW step could cause the opposite problem: a sharp frequency fall.
>
> **The synthesis:** nothing was overloaded and no power plant failed at the start, yet the grid was stressed. Losing *demand* can be a disturbance too. Ask what changed, which way frequency and voltage moved, and what trips next.
