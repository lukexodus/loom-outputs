## Heat and assembly losses

### Advance Organizer

**Where you are.** You have seen that chiplets (several smaller dies working as one product) can sit side by side or be stacked. Both layouts promise better products, and both have a physical bill to pay.

**What you already have:**

- Power in watts (W) is energy used per second, and in a chip it ends up as heat.
- Voltage, current and resistance are linked by $V = I \times R$.
- When independent things must *all* succeed, you multiply their chances.

**The problem this unit solves.** A roadmap says, "We will stack more dies and add more chiplets." You will be able to ask two questions with numbers: *How hot does it get?* and *How many assembled parts actually work?*

> [!question] Entry Prediction  
> Commit to both answers before reading on.
>
> 1. Two identical 50 W dies sit side by side under one cooler. You stack them under the same cooler instead. Does the hottest die get **cooler**, **stay the same**, or get **hotter**?
> 2. A product needs 12 chiplets attached, and each attachment succeeds 99% of the time. Is the share of working assemblies closest to **99%**, **89%** or **50%**?

> [!check]- Answer & Why
>
> 1. **Hotter.** The total power is unchanged, but all of it must now leave through the area of one die instead of two. The lower die also has an extra layer between it and the cooler.
> 2. **About 89%.** All 12 attachments must succeed, so you multiply 0.99 by itself 12 times: $0.99^{12} \approx 0.886$.

---

### Concrete-to-Abstract Model

#### Concrete case: one die under a cooler

A die uses 50 W. On top of it sit a soft paste that fills air gaps, a metal lid, and a **heat sink** (a finned metal block that passes heat to the air). The air is at 40 °C.

After a few minutes the die settles at 62.5 °C, which is 22.5 °C above the air. At 100 W on the same cooler, this simple model gives a rise of 45 °C. Twice the heat flow needs twice the temperature difference to push it out.

That gives a single number for the cooling path:

$$
R_{\text{th}} = \frac{\text{temperature rise}}{\text{power}} = \frac{22.5\ \text{°C}}{50\ \text{W}} = 0.45\ \text{°C/W}
$$

This is **thermal resistance**: how many degrees of temperature difference it takes to push each watt of heat through something. Lower is better.

It behaves like the electrical resistance you already know:

| Electricity | Heat |
| --- | --- |
| Voltage difference (V) | Temperature difference (°C) |
| Current (A) | Heat flow (W) |
| Resistance (Ω) | Thermal resistance (°C/W) |
| $V = I \times R$ | $\Delta T = P \times R_{\text{th}}$ |

Here $\Delta T$ just means "temperature difference." As with a wire, a longer path (a thicker layer) raises resistance, and a wider path (more area) lowers it.

#### Representation: the heat path through a stack

A **heat path** is the chain of layers heat crosses to reach the air. Resistances one after another add up.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 300" role="img" aria-label="Heat paths for two dies side by side and stacked" style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px">  
<title>Side by side versus stacked heat paths (svg_diagram)</title>  
<g fill="none" stroke="currentColor" stroke-width="1.5">  
<rect x="30" y="50" width="280" height="40" />  
<rect x="50" y="100" width="100" height="30" />  
<rect x="190" y="100" width="100" height="30" />  
<rect x="50" y="140" width="100" height="40" />  
<rect x="190" y="140" width="100" height="40" />  
<rect x="30" y="190" width="280" height="20" />  
<rect x="370" y="50" width="280" height="40" />  
<rect x="460" y="100" width="100" height="30" />  
<rect x="460" y="140" width="100" height="40" />  
<rect x="460" y="183" width="100" height="14" />  
<rect x="460" y="200" width="100" height="40" />  
<rect x="370" y="250" width="280" height="20" />  
</g>  
<g stroke="`#e8710a`" stroke-width="3" fill="none">  
<path d="M64 160 V68 M58 77 L64 68 L70 77" />  
<path d="M204 160 V68 M198 77 L204 68 L210 77" />  
<path d="M474 220 V68 M468 77 L474 68 L480 77" />  
</g>  
<g fill="currentColor" text-anchor="middle">  
<text x="170" y="25" font-weight="bold">Side by side</text>  
<text x="510" y="25" font-weight="bold">Stacked</text>  
<text x="170" y="74">shared heat sink: 0.25</text>  
<text x="108" y="120">lid: 0.20</text>  
<text x="248" y="120">lid: 0.20</text>  
<text x="108" y="165">die 50 W</text>  
<text x="248" y="165">die 50 W</text>  
<text x="170" y="205">substrate (base)</text>  
<text x="545" y="74">same sink: 0.25</text>  
<text x="518" y="120">lid: 0.20</text>  
<text x="518" y="165">top 50 W</text>  
<text x="610" y="195">bond: 0.10</text>  
<text x="518" y="225">bottom 50 W</text>  
<text x="510" y="265">substrate (base)</text>  
<text x="340" y="292">All resistances in °C/W. "Lid" includes the paste. Orange arrows show heat flow.</text>  
</g>  
</svg>

#### Abstract rule

$$
T_{\text{die}} = T_{\text{air}} + \sum (\text{heat crossing each layer} \times R_{\text{th of that layer}})
$$

The symbol $\sum$ means "add these up for every layer between the die and the air." **Each layer is charged for all the heat that crosses it**, including heat from other dies.

We assume all heat leaves upward. In real packages some leaks down into the circuit board, which lowers temperatures. Pulling the other way, hotter chips leak more current and so make more heat. Treat the results as first estimates.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: side by side versus stacked

Use the values in the diagram, with 40 °C air.

**Side by side**

1. **Shared sink:** it carries both dies' heat. $100 \times 0.25 = 25$ °C.
2. **Each die's own lid area:** it carries only that die's heat. $50 \times 0.20 = 10$ °C.
3. **Die temperature:** $40 + 25 + 10 = 75$ °C.

**Stacked**

1. **Shared sink:** the total heat is the same, so the rise is still 25 °C.
2. **Lid area:** there is now only *one* die-sized exit, carrying 100 W. $100 \times 0.20 = 20$ °C. The top die is at $40 + 25 + 20 = 85$ °C.
3. **Bond layer between the dies:** only the bottom die's heat crosses it. $50 \times 0.10 = 5$ °C.
4. **Bottom die:** $85 + 5 = 90$ °C.

The hottest point went from 75 °C to 90 °C with the same total power and the same cooler.

> **Misconception repair: "Stacking adds performance with no thermal penalty."**  
> Stacking does bring real gains: shorter connections, more bandwidth and less energy per bit moved. Those savings can trim some power. They do not remove the heat of the two dies, which now shares one exit. If the limit is 95 °C, each stacked die here can use at most **55 W**, while each side-by-side die could use about **79 W**.

> [!question] Faded Practice 1: which die goes on top?  
> Stack an 80 W logic (computing) die and a 10 W memory die, using the same cooler and air.
>
> - Sink rise: $90 \times 0.25 = 22.5$ °C
> - Lid rise: $90 \times 0.20 = 18$ °C
> - Top die: $40 + 22.5 + 18 = 80.5$ °C
>
> **You finish:** find the bottom die's temperature (a) with logic on top and (b) with memory on top. Which order is better?

> [!check]- Answer & Why  
> (a) Only the memory's 10 W crosses the bond: $80.5 + 10 \times 0.10 = 81.5$ °C.
>
> (b) The logic's 80 W crosses the bond: $80.5 + 80 \times 0.10 = 88.5$ °C.
>
> **Put the hungry die next to the cooler**, so that less heat crosses the bond. Still check each die against its own limit, since memory may tolerate less heat than logic. A real example is AMD's Ryzen 7 9800X3D (2024), which moved the added memory die underneath the processor die so the processor sits closer to the cooler.

#### From tiny squares to assembly joins

You built die yield by cutting a die into tiny squares: the die works only if *every* square escapes a killer defect, so the chances multiply.

A package follows the same logic. It works only if *every* attachment (**join**) succeeds. This is **assembly yield compounding**. Start 1,000 four-chiplet packages with 99% success per join:

| After joining | Still good (rounded) |
| --- | --- |
| chiplet 1 | 990 |
| chiplet 2 | 980 |
| chiplet 3 | 970 |
| chiplet 4 | 961 |

For $n$ joins that each succeed with chance $j$, and fail independently:

$$
Y_{\text{assembly}} = j^{\,n}
$$

Testing dies first helps, but no test is perfect. If a die that passed is truly good with chance $q$, then $Y_{\text{package}} = (q \times j)^n$. In this model, one failure scraps the whole package, including its good dies.

#### Worked example: how far should you split?

Take 600 mm² (6 cm²) of circuitry and a defect density of $D = 0.1$ per cm². Let $j = 0.97$. Assume perfect testing ($q = 1$), and ignore wafer edge loss and the extra area needed for links between chiplets.

For 4 chiplets:

1. **Die yield:** each die is 1.5 cm², so $e^{-1.5 \times 0.1} = 0.861$. Failed dies are discarded before assembly.
2. **Assembly yield:** $0.97^4 = 0.885$.
3. **Share of manufactured silicon that ends up in working packages:** $0.861 \times 0.885 = 0.762$.

The same three steps for other splits:

| Chiplets | Die yield | Assembly yield | Silicon in working packages |
| --- | --- | --- | --- |
| 1 | 0.549 | 0.970 | 53% |
| 2 | 0.741 | 0.941 | 70% |
| 4 | 0.861 | 0.885 | **76%** |
| 8 | 0.928 | 0.784 | 73% |
| 16 | 0.963 | 0.614 | 59% |

```mermaid
flowchart LR
    A["Split into more chiplets"] --> B["Each die is smaller"]
    B --> C["Die yield rises: less silicon rejected at test"]
    A --> D["More joins needed"]
    D --> E["Assembly yield falls: more whole packages scrapped"]
    C --> F["Share of silicon in working packages"]
    E --> F
```

> **Misconception repair: "Adding more chiplets can only improve yield."**  
> It improves *die* yield while adding chances to fail at *assembly*. Early splits gain a lot because a large die wastes so much silicon. Later splits gain little at the die level but keep paying for every join. Here the best listed choice is 4. A different $D$ or $j$ moves that answer.

> [!question] Faded Practice 2: eight chiplets with imperfect testing  
> Let $q = 0.99$ and $j = 0.98$ with 8 chiplets.
>
> - Success per chiplet position: $0.99 \times 0.98 = 0.9702$
>
> **You finish:** (a) find the package yield. (b) Find it again if better equipment raises $j$ to 0.99.

> [!check]- Answer & Why  
> (a) $0.9702^8 \approx 0.785$, or about 78.5%.
>
> (b) $(0.99 \times 0.99)^8 = 0.9801^8 \approx 0.851$, or about 85.1%.
>
> A one-point gain per join became more than six points per package, because the improvement applies at all 8 positions.

---

### Exit Check (Production & Transfer)

> [!question] Audit this pitch  
> "Our old product has one 30 W die. Our new one stacks **three** such dies, each the same size as before, under the **same cooler**. You get triple the computing, and yield improves because we use chiplets."
>
> Given: air 35 °C; sink 0.30 °C/W; lid 0.40 °C/W; each bond between neighboring dies 0.20 °C/W; die limit 95 °C; $q = 0.99$; $j = 0.98$ per die attached. All heat leaves upward.
>
> 1. In one or two sentences, explain *why* the bottom die is the hottest.
> 2. Find the old die's temperature and the new bottom die's temperature.
> 3. Compare old and new package yield.
> 4. What is the largest equal power per die that keeps the stack within its limit?

> [!check]- Answer & Why  
> **1. Cause.** The bottom die's heat crosses every layer above it, and each of those layers also carries other dies' heat. Its temperature includes all those rises added together.
>
> **2. Temperatures.**
>
> - Old: $35 + 30 \times 0.30 + 30 \times 0.40 = 56$ °C.
> - New top die: $35 + 90 \times 0.30 + 90 \times 0.40 = 98$ °C.
> - Middle die: the upper bond carries 60 W, so $98 + 60 \times 0.20 = 110$ °C.
> - Bottom die: the lower bond carries 30 W, so $110 + 30 \times 0.20 = 116$ °C.
>
> Even the top die exceeds the limit.
>
> **3. Yield.** Old: $0.99 \times 0.98 = 0.970$. New: $0.9702^3 \approx 0.913$. Yield **falls** from about 97% to 91%. The dies did not get smaller than the old one, so there is no die-yield gain. There are simply three chances to fail instead of one.
>
> **4. Power limit.** With $P$ watts per die, the bottom temperature is:
>
> $$
> 35 + 3P(0.30 + 0.40) + 2P(0.20) + P(0.20) = 35 + 2.7P
> $$
>
> Setting this to 95 gives $P \approx 22$ W, down from 30 W.
>
> **Verdict.** "Triple the computing" is unsupported. It assumes each die can run as before, and at that power the stack overheats. The claim needs a stated power per die, a better cooler or lower-resistance bonds, and a named baseline for "yield improves."

---

### Retention Anchors

**Core primitives**

- **Thermal resistance:** $\Delta T = P \times R_{\text{th}}$, measured in °C/W.
- **Heat path:** add the temperature rise of every layer between the die and the air, using the heat that actually crosses each layer.
- **Assembly yield compounding:** $Y_{\text{package}} = (q \times j)^n$.

**Causal edges**

- Stacking → one shared exit area and extra layers → hotter dies at the same power.
- Hungry die nearer the cooler → less heat through the bonds → lower peak temperature.
- More chiplets → higher die yield **and** more joins → a trade-off, not a free gain.

**Boundary conditions**

- $R_{\text{th}}$ here gives the settled temperature, not how fast the chip warms up.
- The one-direction heat path ignores heat spreading sideways or leaving through the board.
- Multiplying join chances assumes independent failures. A warped base or a faulty bonding machine can make failures arrive together.
- "Silicon in working packages" measures waste only. It does not by itself say which design is the better business choice.
