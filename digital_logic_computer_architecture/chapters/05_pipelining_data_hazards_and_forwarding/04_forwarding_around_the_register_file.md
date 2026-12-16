## Forwarding Around the Register File

### Advance Organizer

**Goal.** For each input of the ALU (arithmetic logic unit), in each cycle, you will choose where its value comes from, write the logic that makes that choice, and draw the matching arrow on the pipeline chart.

**What you need from last unit.** A *read-after-write dependence* means a later instruction reads a register that an earlier one writes. In a pipeline, the later instruction can read before the write has happened and get the old value. Waiting (stall cycles filled with empty *bubbles*) fixes this, but costs time.

**When this procedure applies.** An instruction is in EX, and an older instruction still in the pipeline is going to write one of the registers it reads.

**Notation and assumptions used throughout:**

| Item | Meaning |
| --- | --- |
| `add r1, r2, r3` | r1 ← r2 + r3 |
| `rd` | number of the **destination** register (here 1) |
| `rs1`, `rs2` | numbers of the first and second **source** registers (here 2 and 3) |
| `RegWrite` | control signal that is 1 if the instruction writes a register |
| Register file | 8 registers, `r0` to `r7`, so a register number is 3 bits. `r0` is hardwired to zero: it always reads 0, and writes to it are thrown away |
| Same-cycle rule | the register file writes in the first half of a cycle and reads in the second half, so a read gets a value written in that same cycle |

> [!question] Entry Prediction  
> Start with r1 = 10, r2 = 1, r3 = 2, r4 = 3. The pipeline has **no** stalls and no extra hardware.
>
> 
>
```
I1: add r1, r1, r2
I2: add r1, r1, r3
I3: add r1, r1, r4
```
>
> 1. What value ends up in r1?
> 2. During cycle 4, when I2 is in EX, does I1's correct result exist anywhere in the processor?

> [!check]- Answer & Why
>
> 1. **13**, although the correct answer is 16. I2 reads r1 in cycle 3 and I3 reads it in cycle 4. I1 does not write r1 until cycle 5, so both read the old value 10. I3 writes last: 10 + 3 = 13.
> 2. **Yes.** I1 computed 11 during cycle 3. At the clock edge ending that cycle, 11 was stored in the EX/MEM pipeline register. It exists, but it has not reached the register file yet.
>
> Stalling would give 16, but needs 4 bubbles and 11 cycles instead of 7. We can do better by taking the value from where it already is.

### Conceptual Why + Worked Example

#### Where is the value?

A pipeline register is named after the two stages it sits between. **During** a cycle, it holds information about the instruction now in the stage on its right.

- **EX/MEM** holds the result of the instruction now in **MEM** (one instruction older than the one in EX).
- **MEM/WB** holds the result of the instruction now in **WB** (two instructions older).

**Forwarding** (also called *bypassing*) adds wires from these two registers back to the ALU inputs. These wires are the **EX/MEM bypass path** and the **MEM/WB bypass path**. A multiplexer on each ALU input picks one of three sources.

```mermaid
flowchart LR
    IDEX["ID/EX: values read from<br/>register file in ID"]
    EXMEM["EX/MEM: ALU result of<br/>instruction now in MEM"]
    MEMWB["MEM/WB: write-back value of<br/>instruction now in WB"]
    FA{{"Forward mux A"}}
    FB{{"Forward mux B"}}
    SRC{{"Immediate mux"}}
    IMM["Sign-extended immediate"]
    ALU["ALU"]
    ST["Store data, passed on to MEM"]
    IDEX -->|"00"| FA
    EXMEM -->|"10"| FA
    MEMWB -->|"01"| FA
    IDEX -->|"00"| FB
    EXMEM -->|"10"| FB
    MEMWB -->|"01"| FB
    FA --> ALU
    FB --> SRC
    IMM --> SRC
    SRC --> ALU
    FB --> ST
```

The labels 00, 10 and 01 are the values on each mux's two **select lines**. "Register file" as a choice means code 00: the value read back in ID and carried in ID/EX.

#### Worked trace: three adds to one register

| Cycle | Instruction in EX | EX/MEM holds | MEM/WB holds | Input A (r1) | Input B | ALU result |
| --- | --- | --- | --- | --- | --- | --- |
| 3 | I1 `add r1,r1,r2` | nothing relevant | nothing relevant | register file: 10 | register file: 1 | **11** |
| 4 | I2 `add r1,r1,r3` | I1: r1 = 11 | nothing relevant | **EX/MEM: 11** | register file: 2 | **13** |
| 5 | I3 `add r1,r1,r4` | I2: r1 = 13 | I1: r1 = 11 | **EX/MEM: 13** | register file: 3 | **16** |

The reasons, row by row:

- **Cycle 3.** No older instruction is producing r1 or r2, so the values read in ID are correct.
- **Cycle 4.** I2's copy of r1 from ID is 10, which is out of date. The instruction in MEM writes register 1, and I2 reads register 1, so mux A takes EX/MEM. Register 3 matches nothing, so input B stays on the register file.
- **Cycle 5.** *Both* older instructions write register 1. In program order, I3 must see the effect of I2, which came after I1. So EX/MEM wins. This rule is **newest-value priority**.

The register writes still happen normally: r1 becomes 11 in cycle 5, 13 in cycle 6 and 16 in cycle 7. Forwarding only supplies early copies.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 270" width="100%" role="img">  
<title>Forwarding arrows for three back-to-back adds (svg_diagram)</title>  
<rect x="0" y="0" width="660" height="270" fill="`#ffffff`" />  
<g font-family="monospace" font-size="13" fill="`#111827`" text-anchor="middle">  
<text x="80" y="28">cycle</text><text x="182" y="28">1</text><text x="252" y="28">2</text><text x="322" y="28">3</text><text x="392" y="28">4</text><text x="462" y="28">5</text><text x="532" y="28">6</text><text x="602" y="28">7</text>  
</g>  
<g font-family="monospace" font-size="13" fill="`#111827`">  
<text x="10" y="73">I1 add r1,r1,r2</text><text x="10" y="143">I2 add r1,r1,r3</text><text x="10" y="213">I3 add r1,r1,r4</text>  
</g>  
<g fill="`#e5e7eb`" stroke="`#374151`">  
<rect x="150" y="50" width="64" height="36" /><rect x="220" y="50" width="64" height="36" /><rect x="290" y="50" width="64" height="36" fill="`#fde68a`" /><rect x="360" y="50" width="64" height="36" /><rect x="430" y="50" width="64" height="36" />  
<rect x="220" y="120" width="64" height="36" /><rect x="290" y="120" width="64" height="36" /><rect x="360" y="120" width="64" height="36" fill="`#fde68a`" /><rect x="430" y="120" width="64" height="36" /><rect x="500" y="120" width="64" height="36" />  
<rect x="290" y="190" width="64" height="36" /><rect x="360" y="190" width="64" height="36" /><rect x="430" y="190" width="64" height="36" fill="`#fde68a`" /><rect x="500" y="190" width="64" height="36" /><rect x="570" y="190" width="64" height="36" />  
</g>  
<g font-family="monospace" font-size="13" fill="`#111827`" text-anchor="middle">  
<text x="182" y="73">IF</text><text x="252" y="73">ID</text><text x="322" y="73">EX</text><text x="392" y="73">MEM</text><text x="462" y="73">WB</text>  
<text x="252" y="143">IF</text><text x="322" y="143">ID</text><text x="392" y="143">EX</text><text x="462" y="143">MEM</text><text x="532" y="143">WB</text>  
<text x="322" y="213">IF</text><text x="392" y="213">ID</text><text x="462" y="213">EX</text><text x="532" y="213">MEM</text><text x="602" y="213">WB</text>  
</g>  
<line x1="357" y1="86" x2="377" y2="119" stroke="`#c2410c`" stroke-width="2.5" marker-end="url(#fwdHead)" />  
<line x1="422" y1="156" x2="442" y2="189" stroke="`#c2410c`" stroke-width="2.5" marker-end="url(#fwdHead)" />  
<polyline points="427,86 427,160 470,189" fill="none" stroke="`#6b7280`" stroke-width="2" stroke-dasharray="5 4" marker-end="url(#oldHead)" />  
<g font-family="sans-serif" font-size="12">  
<text x="352" y="108" text-anchor="end" fill="`#c2410c`">11 via EX/MEM</text>  
<text x="420" y="177" text-anchor="end" fill="`#c2410c`">13 via EX/MEM wins</text>  
<text x="478" y="177" fill="`#4b5563`">11 via MEM/WB ignored</text>  
<text x="330" y="255" text-anchor="middle" fill="`#111827`">Solid: chosen path. Dashed: register number matches, but the value is older.</text>  
</g>  
</svg>

#### Two misconceptions to remove

**"Forwarding sends a value backward in time."** It does not. In a hardware drawing, the wire runs right to left, from a later stage to the ALU. On the time chart, every arrow runs **left to right**: 11 is stored at the end of cycle 3 and used in cycle 4. An arrow that had to point left would describe impossible hardware.

**"If both match, the older MEM/WB value should win because it is further along."** Being closer to the register file says nothing about being correct. In cycle 5, choosing MEM/WB gives 11 + 3 = 14 instead of 16.

#### The rule as logic

The hardware cannot tell from the number 10 that it is out of date. Instead it does **register-number comparison**: it checks which register each older instruction will write.

For input A:

```
E = EX/MEM.RegWrite AND (EX/MEM.rd ≠ 0) AND (EX/MEM.rd = ID/EX.rs1)
M = MEM/WB.RegWrite AND (MEM/WB.rd ≠ 0) AND (MEM/WB.rd = ID/EX.rs1)
```

For input B, replace `rs1` with `rs2`.

- **Equal?** XOR the two register numbers bit by bit, then NOR the three results. The output is 1 only if no bit differs.
- **Not zero?** OR the three bits of `rd`.

Now turn the choice into a truth table, with select lines $S_1 S_0$:

| $E$ | $M$ | $S_1$ | $S_0$ | Source |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | register file |
| 0 | 1 | 0 | 1 | MEM/WB |
| 1 | 0 | 1 | 0 | EX/MEM |
| 1 | 1 | 1 | 0 | EX/MEM (newest wins) |

Sum of products, then the combining law:

$$
S_1 = E\overline{M} + EM = E \qquad S_0 = \overline{E}M
$$

The priority rule is simply the $\overline{E}$ in $S_0$. All of this is combinational: it remembers nothing and is recomputed every cycle.

#### The procedure

1. Draw the chart and find the instruction in EX. **Why:** this is where values are consumed.
2. Write its `rs1` and `rs2`. Treat them separately. **Why:** each ALU input has its own mux.
3. Test $E$ against the instruction in MEM. **Why:** it is the newest possible producer.
4. Only if $E = 0$, test $M$ against the instruction in WB. If both are 0, use the register file.
5. Draw an arrow from the producer's pipeline register to the consumer's EX.

### Faded Example

> [!question] Fill in the blanks  
> Start with r2 = 12, r3 = 5, r5 = 100, r6 = 200.
>
> 
>
```
I1: sub r5, r2, r3     (r5 ← r2 − r3)
I2: add r6, r5, r2
I3: add r7, r6, r5
```
>
| Cycle | In EX | EX/MEM (rd, value) | MEM/WB (rd, value) | Mux A | Mux B | Result |
| --- | --- | --- | --- | --- | --- | --- |
| 3 | I1 | none | none | 00 (12) | 00 (5) | 7 |
| 4 | I2 | r5, 7 | none | 10 (7) | ______ | ______ |
| 5 | I3 | ______ | ______ | ______ | ______ | ______ |
>
> Then list every forwarding arrow as *producer → consumer, path, input*.

> [!check]- Answer & Why
>
| Cycle | In EX | EX/MEM | MEM/WB | Mux A | Mux B | Result |
| --- | --- | --- | --- | --- | --- | --- |
| 4 | I2 | r5, 7 | none | 10 (7) | 00 (12) | **19** |
| 5 | I3 | r6, 19 | r5, 7 | 10 (19) | 01 (7) | **26** |
>
> Arrows:
>
> - I1 → I2, EX/MEM, input A
> - I2 → I3, EX/MEM, input A
> - I1 → I3, MEM/WB, input B
>
> **Why cycle 4, input B is 00:** no older instruction writes r2.
>
> **Why cycle 5 uses both paths:** the two inputs read different registers with different producers. Priority matters only when both producers match the *same* input.
>
> Without forwarding or stalls, I3 would compute 200 + 100 = 300.

### Boundary Conditions & Failure Modes

#### Forwarding moves only values that already exist

A load, `load r6, 0(r2)` (r6 ← memory[r2 + 0]), gets its value from data memory during MEM. If the **very next** instruction needs r6, it is in EX during that same cycle, so the value is not ready when the ALU needs it. EX/MEM holds only the load's **address**, which must not be forwarded as data. The conditions above do not catch this case. The next unit handles it. A load two instructions ahead is fine, because its data is in MEM/WB.

#### Guards that are easy to forget

| Situation | What goes wrong without care |
| --- | --- |
| `add r0, r2, r3` then `add r4, r0, r2`, with r2 = 12, r3 = 5 | Without the `rd ≠ 0` test, the discarded 17 is forwarded and r4 becomes 29 instead of 12 |
| Older instruction is a store or branch (`RegWrite = 0`) | The bits in the `rd` position are not a destination. They may look like a matching register number |
| Consumer uses an immediate | The immediate mux comes **after** forward mux B, so a forwarded value never replaces the immediate |
| Consumer is a store | The register being stored may need forwarding, even though the ALU's second input is the offset |

#### Limits of this design

- **Three or more instructions apart** (with no stalls between): the register file supplies the value, thanks to the same-cycle rule. A register file without that rule would need more forwarding or waiting.
- **Not free:** the forward muxes add propagation delay to the EX stage. If EX is on the critical path, the clock period may have to grow.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Start with r0 = 0, r1 = 3, r2 = 4, r3 = 5, r4 = 10.
>
> 
>
```
I1: add r4, r1, r3
I2: add r4, r4, r1
I3: add r0, r4, r2
I4: add r2, r0, r4
```
>
> For each instruction, give both mux selections, both ALU input values and the result. Draw or list every arrow. State which part of a condition blocks forwarding from I3 to I4.

> [!check]- Answer & Why
>
| Cycle | In EX | Mux A | Mux B | Result |
| --- | --- | --- | --- | --- |
| 3 | I1 | 00 (3) | 00 (5) | 8 |
| 4 | I2 | 10 (8) | 00 (3) | 11 |
| 5 | I3 | 10 (11) | 00 (4) | 15, discarded |
| 6 | I4 | 00 (0) | 01 (11) | 11 |
>
> Arrows:
>
> - I1 → I2, EX/MEM, input A
> - I2 → I3, EX/MEM, input A
> - I2 → I4, MEM/WB, input B
>
> **Cycle 5:** both I1 and I2 write r4. I2 is newer, so EX/MEM wins. Choosing I1's value would give 12.
>
> **Cycle 6:** `EX/MEM.rd ≠ 0` is false for I3, so $E = 0$ for input A. Without that test, I4 would compute 15 + 11 = 26.

> [!question] Transfer: new instruction types, then a new pipeline  
> **A.** Start with r2 = 1000, r5 = 2000, r6 = 9, memory[1000] = 77. `addi` adds an immediate. `store r6, 0(r5)` means memory[r5 + 0] ← r6.
>
> 
>
```
I1: addi r5, r5, 4
I2: load r6, 0(r2)
I3: addi r5, r5, 4
I4: store r6, 0(r5)
```
>
> What address does I4 write, what data does it write, and which paths deliver them?
>
> **B.** A different pipeline has stages IF, ID, EX, M1, M2, WB (memory access split in two). For ALU-result instructions only, with the same-cycle register file, how many sources does each forward mux need, and in what priority?

> [!check]- Answer & Why  
> **A.** I4 writes **77** to address **2008**.
>
> - I3 gets r5 = 2004 from **MEM/WB** (I1 is in WB; the load in MEM writes r6, not r5).
> - I4 gets its base r5 = 2008 from **EX/MEM** (from I3).
> - I4 gets its store data r6 = 77 from **MEM/WB** (from the load) through mux B. The ALU's second input is still the offset 0.
>
> The load's value can be forwarded here because it was read in cycle 5 and is used in cycle 6.
>
> **B.** **Four sources**, in this priority: EX/M1, then M1/M2, then M2/WB, then the register file. An extra stage between EX and WB means one more place where a finished but unwritten result can be. Among matches, the youngest producer still wins. Four sources use all four codes of two select lines.

### Retention Anchors

**Decision triggers** (ask these for each ALU input, in order):

1. Does the instruction in MEM write my source register, and is that register not r0? Use **EX/MEM**.
2. Otherwise, does the instruction in WB do so? Use **MEM/WB**.
3. Otherwise, use the **register file** value.

**Invariants:**

- Each input sees the value from the most recent earlier instruction that writes that register.
- Every forwarding arrow runs forward in time.
- Forwarding changes what the ALU reads, not when registers are written.

**Common traps:**

| Trap | Correction |
| --- | --- |
| Comparing register values | Compare register **numbers** |
| Letting MEM/WB win a double match | Newest wins: EX/MEM |
| Forwarding a write to r0 | Test `rd ≠ 0` |
| Ignoring `RegWrite` | A matching bit pattern is not necessarily a destination |
| Forwarding EX/MEM from a load | That is an address, not the loaded value |

**Three-add memory hook:** 11 comes from EX/MEM; then 13 and 11 compete, and 13 wins.
