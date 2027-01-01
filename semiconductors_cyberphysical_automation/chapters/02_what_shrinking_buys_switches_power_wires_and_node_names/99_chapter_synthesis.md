## Chapter 2 Synthesis: What Shrinking Buys: Switches, Power, Wires and Node Names

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    G["Gate voltage forms a channel"] --> L["Switches in series or parallel make logic"]
    G --> F["One flip moves charge"]
    F --> D["Switching delay: about CV / I"]
    F --> P["Switching power: aCV²f"]
    G --> K["Leakage power: V x leak current"]

    S["Shrink the technology"] --> VF["Voltage floor: low threshold means more leakage"]
    VF --> H["Heat per area can rise"]
    P --> H
    K --> H
    H --> W["Power wall: limit clocks, add cores, idle parts"]

    S --> R["Thinner wires have more resistance"]
    R --> T["Path delay = switching time + wire time"]
    D --> T

    S --> A["Logic, memory and analog shrink differently"]
    A --> N["Node name is a label, not a ruler"]
    A --> C["New die area = sum of shrunk blocks"]
    C --> M["Cost per transistor: wafer price, area, yield"]
    M --> B["Break-even volume"]
    T --> B
    W --> B
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode if mixed up |
| --- | --- | --- | --- |
| **Series** vs **parallel** switches | *All* conditions must hold | *Any* one condition is enough | An interlock that should block operation gets bypassed |
| **Switching delay** ($CV/I$) vs **switching power** ($\alpha CV^2 f$) | Asking how fast a flip can happen | Asking what the flips cost per second | Lowering $V$ to save power and forgetting the slower clock |
| **Switching power** vs **leakage power** | Cost grows with activity | Cost is paid whenever powered | A mostly idle device gets optimized for the wrong cost |
| **Transistor delay** vs **wire delay** | The path is short and switch-dominated | The path has long or thin wires | Promising that a faster switch speeds the whole chip by as much |
| **Same power** vs **same speed** | You want more performance within a power budget | You want the same performance for less power | Claiming both headline gains at once |
| **Node name** vs **pitch and density** | Identifying a product generation | Comparing physical spacing or packing | Treating "3 nm" as a measured length |
| **Block shrink** vs **die shrink** | Describing one circuit type | Describing the whole chip | Applying the logic figure to memory and analog |
| **Cost per die** vs **cost per transistor** | Pricing one chip | Comparing value across designs | Calling a smaller chip cheaper without checking wafer price and yield |

### Interleaved Practice Set

> [!question] Problem 1: The faster switch that lost  
> A signal path takes 100 ps: 60 ps of switching and 40 ps of wire. In a new process, switching time falls to 0.7 of its old value. Wire width and height also become 0.7 of their old values.
>
> Find the new path delay if (a) the wire length also shrinks to 0.7, and (b) the wire must stay the same length. Assume the same material and the same capacitance per millimetre.

> [!check]- Answer & Why  
> Switching time becomes $60 \times 0.7 = 42$ ps.
>
> **(a)** Resistance changes by $0.7 / (0.7 \times 0.7) \approx 1.43$, and capacitance by $0.7$. Their product is 1, so wire delay stays 40 ps. **Total: 82 ps**, so the clock limit rises about 1.22 times, not 1.43 times.
>
> **(b)** Resistance changes by $1 / 0.49 \approx 2.04$, with the same capacitance. Wire delay is about 82 ps. **Total: about 124 ps**, which is *slower* than the old path.
>
> **Why:** only the switching share gets the transistor's improvement. A long wire may need boosters or a different layout.

> [!question] Problem 2: Which chip for a sleepy sensor?  
> Both chips run at the same clock, meet timing and stay powered all the time.
>
| Chip | Supply | Switching power while working | Leakage current |
| --- | --- | --- | --- |
| P | 1.0 V | 100 mW | 5 mA |
| Q (lower threshold) | 0.8 V | ? | 20 mA |
>
> The switched capacitance and activity while working are the same. Which chip uses less average power if it works 1% of the time? If it works all the time?

> [!check]- Answer & Why  
> Q's switching power is $100 \times 0.8^2 = 64$ mW. Leakage is $1.0 \times 5 = 5$ mW for P and $0.8 \times 20 = 16$ mW for Q.
>
| Working share | P | Q |
| --- | --- | --- |
| 1% | $1 + 5 = 6$ mW | $0.64 + 16 = 16.64$ mW |
| 100% | $105$ mW | $80$ mW |
>
> **P wins when mostly idle. Q wins when always working.** They tie where $100d + 5 = 64d + 16$, at a working share $d$ of about 31%.
>
> **Why:** lowering voltage cuts switching energy, but the lower threshold used to keep speed costs leakage all the time.

> [!question] Problem 3: "Our logic is half the size!"  
> A 100 mm² die has 50 mm² of logic, 30 mm² of memory (SRAM) and 20 mm² of analog. In the new node their area factors are 0.5, 0.8 and 1.0. The wafer costs 1.5 times as much. Yield is 85% both before and after.
>
> Does each chip become cheaper? Ignore wafer-edge losses.

> [!check]- Answer & Why  
> New area $= 50(0.5) + 30(0.8) + 20(1.0) = 25 + 24 + 20 = 69$ mm².
>
> Cost per good die changes by about $1.5 \times 0.69 = 1.035$, since yield is unchanged. The chip is about **3.5% dearer**. It has the same transistors, so cost per transistor rises by the same share.
>
> **Why:** the logic claim describes half of this die. The whole die shrinks only 31%, which does not cover a 50% dearer wafer. A move would need another gain, such as lower power or a higher selling price.

> [!question] Problem 4: Heat under a smaller label  
> A roadmap moves from "5 nm" to "3 nm". Measured lengths actually scale to $s = 0.7$, voltage to $v = 0.9$ and clock to $f = 1.4$. The same chip area is filled with switches, with the same activity.
>
> What happens to switching heat per area? What clock factor would keep it flat?

> [!check]- Answer & Why  
> $v^2 f / s = 0.81 \times 1.4 / 0.7 = 1.62$, so heat per area rises **62%**.
>
> To keep it flat: $f = s / v^2 = 0.7 / 0.81 \approx 0.86$. The clock would have to *fall* about 14%, unless activity drops or some parts stay idle.
>
> **Why:** voltage did not fall in step with length. Also, $s$ must come from real measurements. You cannot take it from $3/5$, because node names are labels. This rule also leaves out leakage.

### Novel Transfer Challenge

> [!question] The irrigation-pump controller  
> A company will build 40,000 pump controllers, which sit in sealed outdoor cabinets.
>
> **Rule:** the pump runs if (the tank is low **OR** someone presses manual) **AND** the source has water.
>
> A vendor proposes a "smaller node" chip:
>
|  | Current chip | New chip |
| --- | --- | --- |
| Switching power while working | 40 mW | 20 mW |
| Leakage power at room temperature | 10 mW | 20 mW |
>
> The controller works 5% of the time and is always powered. In the hot cabinet, assume leakage triples for both chips. Moving costs an extra $600,000 once and saves $0.50 per chip.
>
> 1. How should the three inputs be wired in a simple switch model?
> 2. If the "source has water" switch is stuck on, which single test exposes it?
> 3. Should the company move?

> [!check]- Answer & Why  
> **1. Wiring:** put *tank low* and *manual* in parallel, then put that pair in series with *source has water*.
>
> **2. Test:** set water = 0 and request the pump (tank low or manual = 1). The correct output is 0. With the stuck switch it is 1, so the pump could run dry. A test with water present would never reveal this fault.
>
> **3. Power in the hot cabinet:**
>
> - Current: $0.05 \times 40 + 30 = 32$ mW
> - New: $0.05 \times 20 + 60 = 61$ mW
>
> **Money:** break-even is $600{,}000 / 0.50 = 1.2$ million chips. At 40,000 chips the saving is only $20,000, leaving $580,000 unrecovered.
>
> **Verdict: do not move.** The new chip draws nearly twice the average power in service, and the volume is far too small. The halved switching power applies only 5% of the time.
>
> **Would change the answer:** measured hot leakage well below this assumption, a much higher working share, or another benefit that customers will pay for. Check timing at the hot temperature too.
