## Registers and the Register File

### Advance Organizer

**Where you are:** Chapter 3 (Sequential Logic), unit 19 of 55. You can already store **one bit**. This unit stores **several numbers**, lets you choose which one to change, and lets you choose which ones to look at.

**What you need from earlier:**

- **D flip-flop:** it copies its input $D$ to its output $Q$ at each **rising edge** (the moment the clock goes from 0 to 1) and holds that value until the next rising edge.
- **Multiplexer and decoder:** a multiplexer (mux) passes along the one data input named by its select bits, and a decoder turns on the one output line named by its input bits.
- **Hexadecimal:** one hex digit stands for 4 bits, so $\texttt{0xA} = 1010$.

**The problem to solve:** a flip-flop takes a new value at *every* rising edge. A useful storage unit must be able to say "keep what you have".

> [!question] Entry Prediction  
> A small storage unit has four 4-bit slots, R0 to R3. R1 holds `0111` and R2 holds `0101`. It has a control bit called **write enable (WE)**, and WE = 0. The value `1100` sits on the data input, aimed at R2. You also want to see the values of both R2 and R1.
>
> 1. What does R2 hold after the next rising edge?
> 2. What is the smallest number of rising edges needed before both values are visible?

> [!check]- Answer & Why
>
> 1. **R2 still holds `0101`.** WE = 0 means "keep". The `1100` is present on the input wires, but the circuit does not route it into storage.
> 2. **Zero**, if the unit has two separate output paths. Looking at a stored value uses only gates and wires, so no clock edge is involved. The sections below build the circuit that makes both answers true.

### Concrete-to-Abstract Model

#### Step 1: Four flip-flops side by side

Take four D flip-flops, connect all of them to the same clock, and give each one bit of a number. This group is a **multi-bit register**: several flip-flops that store one value together. Here it is a 4-bit register.

| Rising edge | Input before the edge | Stored after the edge |
| --- | --- | --- |
| 1 | `1001` (0x9) | `1001` |
| 2 | `0110` (0x6) | `0110` |
| 3 | `0000` (0x0) | `0000` |

The `1001` is lost at edge 2. This plain register cannot hold a value while its input changes.

#### Step 2: Add a choice in front of each flip-flop

Place a 2-to-1 mux before each flip-flop. The mux chooses between the **new bit** and the bit **already stored**. Its select line is the **write enable**: a control bit that decides whether the register takes a new value at the next rising edge.

```mermaid
flowchart LR
    IN["In: new bit"] -->|"mux input 1"| M{"2-to-1 mux"}
    WE["WE: write enable"] -->|"select"| M
    M -->|"D"| FF["D flip-flop"]
    CLK["Clock"] --> FF
    FF --> Q["Q: stored bit"]
    Q -->|"mux input 0: feedback"| M
```

$$
D = \overline{WE}\cdot Q + WE\cdot In
$$

- **WE = 0:** $D = Q$. The flip-flop captures its own value again, so nothing visibly changes.
- **WE = 1:** $D = In$. The flip-flop captures the new bit.

The flip-flop still captures at every rising edge. The mux controls **what** it captures. A 4-bit register has four of these cells sharing one WE and one clock.

#### Step 3: Four registers, one of them chosen for writing

A **register file** is a small set of registers with shared wiring for choosing among them. A **port** is one independent way in or out: the select bits that name a register, plus the data wires for its value.

Four registers need 2 select bits, because $2^2 = 4$. The left bit of the select is the high bit and the right bit is the low bit, so `10` names R2.

The **write port** has three inputs:

| Signal | Width | Meaning |
| --- | --- | --- |
| WD (write data) | 4 bits | the value offered for storage |
| WS (write select) | 2 bits | which register is the target |
| WE (write enable) | 1 bit | whether to store at all |

A decoder turns WS into four lines, exactly one of which is 1. ANDing each line with WE gives a **load** line for each register:

$$
load_2 = WE \cdot WS_1 \cdot \overline{WS_0}
$$

WD is wired to **all four** registers. Only a register whose load line is 1 takes it.

#### Step 4: Choosing what to look at

A **read port** is a 4-to-1 mux. Its two select bits pick which register's value appears on the output. Because a value is 4 bits wide, the port is really four one-bit muxes sharing the same select bits.

Two read ports are two such muxes, each with its own select (RS1, RS2) and its own output (RD1, RD2).

```mermaid
flowchart LR
    subgraph STORE["Storage: four 4-bit registers"]
        R0["R0"]
        R1["R1"]
        R2["R2"]
        R3["R3"]
    end
    WS["WS: write select"] --> DEC["2-to-4 decoder"]
    DEC --> GATE["4 AND gates"]
    WE["WE: write enable"] --> GATE
    GATE -->|"load0 to load3"| STORE
    WD["WD: write data"] --> STORE
    CLK["Clock"] --> STORE
    STORE -->|"all four values"| M1["Read port 1: 4-to-1 mux"]
    STORE -->|"all four values"| M2["Read port 2: 4-to-1 mux"]
    RS1["RS1"] --> M1
    RS2["RS2"] --> M2
    M1 --> RD1["RD1"]
    M2 --> RD2["RD2"]
```

#### The invariant (what is always true)

- **Writing:** at a rising edge, at most one register takes a new value, namely the one named by WS, and only if WE = 1. All others keep their values.
- **Reading:** RD1 and RD2 show the current contents of the registers named by RS1 and RS2. Reading changes nothing and waits for no edge. The signals only need their propagation delay to pass through the mux.

#### Boundary: reading and writing the same register in one cycle

Suppose R1 holds `0x7`, and during one cycle you write `0xC` to R1 while also reading R1. What should the read port show **before** the edge? There are two reasonable answers, and **the designer must state which one applies**.

| Rule | RD shows during the cycle | R1 after the edge | Hardware |
| --- | --- | --- | --- |
| Old-value rule | `0x7` (stored value) | `0xC` | the circuit above, unchanged |
| New-value rule | `0xC` (incoming WD) | `0xC` | extra gates and a mux on each read port |

The new-value rule needs the port to detect "WE is on **and** I am reading the register being written". Two bits match when their XOR is 0, so:

$$
same = \overline{(WS_1 \oplus RS_1) + (WS_0 \oplus RS_0)} \qquad useNew = WE \cdot same
$$

```mermaid
flowchart LR
    WS["WS"] --> EQ["same select? XOR, XOR, NOR"]
    RS["RS"] --> EQ
    EQ --> AND["AND"]
    WE["WE"] --> AND
    OLD["Stored value from read mux"] -->|"input 0"| BM{"2-to-1 mux"}
    WD["WD"] -->|"input 1"| BM
    AND -->|"useNew"| BM
    BM --> RD["RD"]
```

### Worked -> Faded Practice + Misconception Repair

#### Worked example: trace four cycles

**Design:** 4 registers × 4 bits, one write port, two read ports, **old-value rule**.  
**Starting contents (already stored):** R0 = 3, R1 = 7, R2 = 5, R3 = A (all hex).  
**Convention:** one row is one clock cycle. Inputs stay steady during the row. RD1 and RD2 are the values seen **before** the rising edge that ends the row. The last four columns show contents **after** that edge.

**Method for each row, and why in this order:**

1. **Read first.** Use the contents from the previous row, because nothing new has been stored yet.
2. **Check WE.** If it is 0, no load line can be 1, so copy all four contents down.
3. **If WE = 1,** change only the register named by WS to WD.

| Cycle | WE | WS | WD | RS1 | RS2 | RD1 | RD2 | R0 | R1 | R2 | R3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| start |  |  |  |  |  |  |  | 3 | 7 | 5 | A |
| 1 | 1 | 01 | C | 01 | 11 | 7 | A | 3 | **C** | 5 | A |
| 2 | 0 | 10 | F | 01 | 10 | C | 5 | 3 | C | 5 | A |
| 3 | 1 | 11 | 1 | 11 | 11 | A | A | 3 | C | 5 | **1** |
| 4 | 1 | 00 | 8 | 11 | 00 | 1 | 3 | **8** | C | 5 | 1 |

**Cycle 1 at gate level:**

- The decoder receives WS = `01` and turns on line 1 only.
- ANDing with WE = 1 gives load0 to load3 = 0, 1, 0, 0.
- R1's muxes pass WD = `1100`. The other registers' muxes pass their own stored bits.
- RS1 = `01` selects R1, which **still** holds 7. RS2 = `11` selects R3, which holds A.

**Cycle 3:** both ports may name the same register. They are two separate muxes looking at the same stored bits, so they do not interfere.

#### Faded practice: you finish it

Same design and rules. Starting contents: R0 = 2, R1 = 9, R2 = 4, R3 = E.

> [!question] Complete rows 2 and 3, then write one equation
>
| Cycle | WE | WS | WD | RS1 | RS2 | RD1 | RD2 | R0 | R1 | R2 | R3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| start |  |  |  |  |  |  |  | 2 | 9 | 4 | E |
| 1 | 1 | 10 | 6 | 10 | 01 | 4 | 9 | 2 | 9 | 6 | E |
| 2 | 0 | 01 | B | 10 | 01 | ? | ? | ? | ? | ? | ? |
| 3 | 1 | 00 | D | 00 | 11 | ? | ? | ? | ? | ? | ? |
>
> Then write $load_3$ using WE, $WS_1$, and $WS_0$.

> [!check]- Answer & Why
>
| Cycle | RD1 | RD2 | R0 | R1 | R2 | R3 |
| --- | --- | --- | --- | --- | --- | --- |
| 2 | 6 | 9 | 2 | 9 | 6 | E |
| 3 | 2 | E | D | 9 | 6 | E |
>
> - **Row 2:** RD1 shows the 6 stored at the end of cycle 1. WE = 0 forces every load line to 0, so the B aimed at R1 is ignored.
> - **Row 3:** RD1 reads R0 and shows the old 2, because the old-value rule applies. D is stored only at the edge that ends the row.
> - $load_3 = WE \cdot WS_1 \cdot WS_0$. R3 is named by `11`, so both select bits appear uncomplemented.

#### Misconception 1: "A register captures whatever is on its input, even when write enable is off"

**Counterexample:** in cycle 2 of the worked example, WD = F and WS names R2, yet R2 stays 5.

**Why:** with WE = 0, each mux feeds the flip-flop its **own** output. The flip-flops do capture at that edge, but what they capture is the old value. WD never reaches their $D$ inputs.

**Where the idea comes from:** it is true of the plain register in Step 1, which has no write enable.

#### Misconception 2: "Reading two registers always takes two clock cycles"

**Counterexample:** in cycle 4, RD1 = 1 and RD2 = 3 appear in the same cycle.

**Why:** each read port is its own mux, wired to all four registers. The two selections happen side by side, and neither needs a rising edge.

**Boundary:** this requires **two read ports**. With one read port there is only one output, so two different values cannot be shown at the same time. A second port costs more multiplexers.

### Exit Check (Production & Transfer)

Answer both without looking back.

> [!question] 1. Explain the cause  
> A classmate builds the four-register file, but wires input 0 of every write-enable mux to the constant 0 where the feedback from $Q$ should go. Everything else is correct. What happens to the stored values when WE = 1 and WS = `10`? What happens when WE = 0? Explain why.

> [!check]- Answer & Why
>
> - **WE = 1, WS = `10`:** at the rising edge R2 takes WD, but R0, R1, and R3 all become `0000`.
> - **WE = 0:** all four registers become `0000`.
>
> **Why:** a flip-flop captures its $D$ input at every rising edge. "Keeping" a value means handing its own output back to that input. Without the feedback path, a register that is not loading has nothing to capture except 0.

> [!question] 2. Design and trace a new case  
> A scoreboard stores the scores of **8 teams**, each **6 bits** wide. A keypad changes one team's score at a time, and two screens show any two teams at once. It uses the **new-value rule**.
>
> 1. How many flip-flops, select bits per port, and one-bit write-enable muxes are needed? What size is the decoder?
> 2. Write the load equation for team 5.
> 3. Team 5 holds 17 and team 2 holds 9. In cycle A: WE = 1, WS = `101`, WD = `010100`, RS1 = `101`, RS2 = `010`. In cycle B: WE = 0, WS = `010`, WD = `111111`, with the same read selects. Give both screen values in each cycle and both scores after each edge.
> 4. Can the keypad wiring change two teams' scores at the same rising edge?

> [!check]- Answer & Why  
> **1. Sizes**
>
> - Flip-flops: $8 \times 6 = 48$.
> - Select bits: 3 per port, because $2^3 = 8$.
> - Write-enable muxes: 48, one per flip-flop.
> - Decoder: 3-to-8, with 8 AND gates to combine its lines with WE.
> - Each read port uses six one-bit 8-to-1 muxes, one for each bit of a score.
>
> **2.** $load_5 = WE \cdot WS_2 \cdot \overline{WS_1} \cdot WS_0$, because team 5 is `101`.
>
> **3. Trace** (scores in decimal; `010100` is 20)
>
| Cycle | Screen 1 | Screen 2 | Team 5 after edge | Team 2 after edge |
| --- | --- | --- | --- | --- |
| A | 20 | 9 | 20 | 9 |
| B | 20 | 9 | 20 | 9 |
>
> - In cycle A, screen 1 reads the register being written while WE = 1, so the new-value rule sends WD to the screen. Under the old-value rule it would show 17.
> - Screen 2 reads a different register, so it shows the stored 9.
> - In cycle B, WE = 0. The selects match for screen 2, but useNew = 0, so the 63 on WD is neither shown nor stored.
>
> **4. No.** There is one write port: one WS value makes the decoder turn on exactly one line. Changing two scores at the same edge would need a second write port.

### Retention Anchors

**Core primitives**

- **Multi-bit register:** flip-flops sharing a clock that store one value together.
- **Write enable:** the mux select that chooses between a new value (1) and the stored value (0).
- **Write port:** WD, WS, and WE, built from a decoder and AND gates.
- **Read port:** a select and an output, built from multiplexers.

**Causal edges**

- WE = 0 → every load line is 0 → each flip-flop recaptures its own value → contents unchanged.
- WE = 1 → the decoder line named by WS goes to 1 → only that register takes WD at the rising edge.
- RS changes → the read mux picks another register → output changes after propagation delay, with no edge needed.
- $N$ registers → $n$ select bits where $2^n = N$.

**Boundary conditions**

- Same register read and written in one cycle: the output before the edge is old or new **by design choice**, so state the rule before you trace.
- The number of values you can read at once equals the number of read ports.
- The number of registers you can write at one edge equals the number of write ports.
- In this design the clock reaches every flip-flop unchanged, and write enable acts only through the muxes.
