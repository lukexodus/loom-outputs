## Chapter 0 Synthesis: Toolkit: Scale, Chance, Electricity, Waves and Cost

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Length units: mm, µm, nm"] --> B["Shrink both sides to fit n per old side: n × n as many squares"]
    C["Repeated factors multiply: f × f × f"] --> B
    C --> D["Chain of must-succeed steps: p to the power n"]

    E["Charge, voltage, current, resistance"] --> F["Capacitance: C = Q / V"]
    E --> G["Heating in a resistance: I² × R"]
    F --> H["Switching power per wire: C × V² × f"]
    B -->|"more parts on the same area"| I["Total heat to remove"]
    H --> I
    G --> I

    J["Waves add and cancel"] --> K["Narrower gap: light spreads more"]
    J --> L["Counting brightness cycles measures movement"]
    L --> M["Readings carry random scatter and consistent offset"]
    N["Averaging"] -->|"reduces scatter only"| M

    D --> O["Fraction of items that work"]
    P["All-in cost per unit: F / n + v"] --> Q["Preview: cost per working unit"]
    O --> Q

    R["Graphs: axes, slope, linear or log"] -.->|"check the trend"| I
    R -.->|"check the trend"| O
    R -.->|"check the trend"| Q
```

The thread running through the chapter is to **find what is being counted, find what multiplies, then check which assumption makes the multiplication valid.**

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | What goes wrong if you mix them |
| --- | --- | --- | --- |
| Count grows by $n$ vs by $n \times n$ | Only one direction shrinks | Both directions shrink | You badly under-count or over-count what fits |
| Adding percentages vs multiplying factors | The percentages share the same starting base and add separate amounts | Each change acts on the previous result | Two 30% cuts appear to leave 40% instead of 49% |
| Linear axis vs log axis | Equal gaps mean equal **differences** | Equal gaps mean equal **ratios** | Repeated multiplying gets read as steady adding |
| Independent failures vs shared cause | One failure does not change the other chances | One problem can affect several steps or items | $p^n$ can give a misleading answer |
| Random scatter vs consistent offset | Readings jump above and below a centre | Readings lean the same way | You average many readings and stay wrong |
| Voltage vs current | You mean push **across** two points | You mean charge per second **through** a point | You may think current is used up or voltage flows |
| Fixed voltage vs fixed current | The source holds volts steady: more $R$ means **less** heating | The source holds amps steady: more $R$ means **more** heating | You predict the heat changing in the wrong direction |
| Energy vs power | You want the total spent (J) | You want the rate of spending (W) | A small cost per switch hides a large heat load |
| Per-unit cost vs all-in cost per unit | You need $v$, the extra cost of one more | You need $F/n + v$ at a stated volume | A costly machine looks cheap at any volume |

### Interleaved Practice Set

> [!question] 1. Smaller parts, cooler chip?  
> A square region 1 mm on each side is tiled with square switching blocks 100 nm on a side. A new design uses blocks 70 nm on a side and fills the same region. These are made-up measured lengths, not generation labels.
>
> a) How many old blocks fit?  
> b) By about what factor does the block count rise?  
> c) Each new block has 0.7 times the old capacitance, with the same voltage and switching rate. All blocks switch every cycle. What happens to total switching power?  
> d) What if voltage also falls to 0.8 times its old value?

> [!check]- Answer & Why  
> a) 1 mm = 1,000,000 nm, so 10,000 blocks fit per row. The total is $10{,}000 \times 10{,}000 = 100{,}000{,}000$.
>
> b) Both directions shrink, so the count rises by $1 / 0.7^2 \approx 2.04$.
>
> c) Total power factor $= 2.04 \times 0.7 \approx 1.43$. Each block uses less, but the region uses about **43% more**.
>
> d) Voltage is squared: $1.43 \times 0.8^2 \approx 0.91$. Total power is now about **9% lower**.
>
> **Why:** "Each part is more efficient" and "the chip runs cooler" are different claims. You need the number of parts too.

> [!question] 2. The very repeatable wrong position  
> A moving mirror gives one brightness cycle for every half wavelength it travels. The light's actual wavelength is 633 nm, but the software assumes 640 nm. The sensor counts 2,000 cycles.
>
> a) What distance is reported, and what is the true distance?  
> b) An engineer suggests averaging 100 repeated moves. Will this fix it?  
> c) If you plot error against true distance, what shape do you expect?

> [!check]- Answer & Why  
> a) Reported: $2{,}000 \times 320 = 640{,}000$ nm, or 640 µm. True: $2{,}000 \times 316.5 = 633{,}000$ nm, or 633 µm. The error is **7 µm**.
>
> b) No. Averaging can reduce random scatter, but every reading shares the same wrong wavelength. Correct the setting or check it against a trusted reference.
>
> c) A straight line starting at zero on linear axes. Each cycle adds the same 3.5 nm of error, so longer moves collect more of it.

> [!question] 3. Is the upgrade worth buying?  
> A product must pass 5 independent steps, each succeeding 98% of the time. An upgrade costing USD 60,000 once would make each step 99%. Every failed item loses USD 40. There are no repairs, other costs are unchanged, and you expect to start 20,000 items.

> [!check]- Answer & Why
>
> - Before: $0.98^5 \approx 0.9039$ work.
> - After: $0.99^5 \approx 0.9510$ work.
> - Extra working fraction: about 0.0471.
> - Expected saving per started item: $0.0471 \times 40 \approx$ USD 1.88.
> - Break-even: $60{,}000 / 1.88 \approx 31{,}900$ started items.
>
> At 20,000 items, the saving is only about USD 37,700, so the upgrade **does not pay back** in this model. It could if the equipment served later production too. If one shared cause drives the failures, recheck the chain calculation.

> [!question] 4. The warming connection  
> A source holds current at 2 A through a connection. Its measured resistance over four months is 0.05, 0.10, 0.20 and 0.40 Ω.
>
> a) What pattern is this, and what would it look like with a log resistance axis?  
> b) What is the heating power in the first and fourth months?  
> c) If the source instead held **voltage** fixed, would rising resistance increase the heating?

> [!check]- Answer & Why  
> a) Each month the value doubles. With evenly spaced months and a log resistance axis, it is a straight line. This does not promise that the doubling will continue.
>
> b) $P = I^2R$. First month: $4 \times 0.05 = 0.2$ W. Fourth month: $4 \times 0.40 = 1.6$ W, which is 8 times as much.
>
> c) No. Since $I = V/R$, power is $V \times I = V^2/R$. With fixed voltage, higher resistance lowers the current and the total heating in this single resistance.

### Novel Transfer Challenge

> [!question] The robot stacking pitch  
> A supplier offers a robot that builds stacks of thin chips. Each stack needs **8 bonds**, and one bad bond makes the whole stack unusable.
>
|  | Current method | Robot |
| --- | --- | --- |
| Success per bond | 98% | 99.5% |
| Material per started stack | USD 50 | USD 50 |
| Running cost per started stack | USD 6 | USD 2 |
| Extra one-time cost | none | USD 900,000 |
>
> The supplier says, "It saves USD 4 per stack, and its light-based height sensor is exact because it averages 1,000 readings."
>
> Assume independent bonds, no repairs and no resale value. **Cost per working stack = total spending ÷ number of working stacks.**
>
> a) What fraction of stacks works under each method?  
> b) Compare cost per working stack at 50,000 and at 200,000 started stacks.  
> c) What is wrong with the sensor claim?  
> d) What could make the 99.5% calculation misleading?

> [!check]- Answer & Why  
> **a) Working fraction**  
> Current: $0.98^8 \approx 0.851$. Robot: $0.995^8 \approx 0.961$.
>
> **b) Cost per working stack**
>
| Started stacks | Current method | Robot |
| --- | --- | --- |
| 50,000 | $56 / 0.851 \approx 65.8$ | $(18 + 52) / 0.961 \approx 72.9$ |
| 200,000 | $56 / 0.851 \approx 65.8$ | $(4.5 + 52) / 0.961 \approx 58.8$ |
>
> All values are in USD. The robot loses at the lower volume and wins at the higher one. Break-even is about **80,000 started stacks**.
>
> Dividing USD 900,000 by the USD 4 running saving gives 225,000. That misses the value of producing more working stacks from the same number of starts.
>
> **c) Sensor claim**  
> Averaging can reduce random scatter. It cannot remove a consistent offset, such as a wrong assumed wavelength or a badly set zero point. Ask for a comparison against a trusted reference height.
>
> **d) Independence and evidence**  
> A wrong height setting, a contaminated batch or a drifting machine could damage several bonds together. Then $0.995^8$ may not describe the real stacks. Ask for measured **whole-stack** success over a long, realistic production run.
>
> **Decision:** do not accept the pitch on the USD 4 saving or the averaging claim. First establish the expected volume, the measured working fraction and the sensor's accuracy. Also check that the robot has enough capacity and how often product changes would add new one-time costs.
