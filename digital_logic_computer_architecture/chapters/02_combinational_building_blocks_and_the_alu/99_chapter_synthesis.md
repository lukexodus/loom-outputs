## Chapter 2 Synthesis: Combinational Building Blocks and the ALU

This chapter built one idea in five steps. Decoders and muxes let bits **choose**. Adders let bits **add**. Gate delay shows what adding **costs**. Two's complement lets the same wires carry **negatives**. The ALU puts it all together: it computes several candidate answers and a mux picks one.

### Cross-Unit Mental Model Map

```mermaid
graph TD
  SOP["Sum of products from ch01"]
  DEC["Decoder: one-hot minterms"]
  MUX["Mux: decoder + AND with data + OR"]
  XG["XOR and AND gates"]
  HA["Half adder: two bits"]
  FA["Full adder: one column with carry-in"]
  RC["Ripple-carry adder: carry-out feeds next carry-in"]
  DLY["Gate delay: critical path runs along the carry chain"]
  TC["Two's complement: negative = invert bits + 1"]
  OVF["Signed overflow vs carry-out"]
  SUB["Subtract: XOR on B plus carry-in of 1"]
  ALU["ALU: compute candidates, mux selects result R"]
  FLG["Flags: Z, V, C"]
  MEM["Next chapter: remembering a bit"]

  SOP -->|"each minterm is an AND term"| DEC
  DEC -->|"add data bits to the AND terms"| MUX
  XG -->|"S = XOR, C = AND"| HA
  HA -->|"add a carry-in pin"| FA
  FA -->|"chain the columns"| RC
  RC -->|"each column waits for the carry below"| DLY
  TC -->|"x - y = x + inverted y + 1"| SUB
  RC -->|"the adder does the arithmetic"| SUB
  SUB -->|"arithmetic candidate"| ALU
  MUX -->|"picks which candidate becomes R"| ALU
  DEC -->|"decodes the control code"| ALU
  DLY -->|"limits how fast the ALU settles"| ALU
  RC -->|"carries c3 and c4"| OVF
  TC -->|"signed reading of the top bits"| OVF
  OVF -->|"V and C"| FLG
  ALU -->|"Z from R"| FLG
  ALU -->|"forgets when inputs change"| MEM
```

**How to read the map:** the left side is *selecting*, the middle is *adding*, and the right side is *interpreting results*. The ALU is where all three meet.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when… | Use B when… | Failure mode if you mix them up |
| --- | --- | --- | --- |
| **Mux vs Decoder** | **Mux:** you must *pass one of several values* to a single output. | **Decoder:** you need a *one-hot signal* saying which pattern appeared. | Expecting a decoder to pass data, or a mux to give several enables. A decoder alone never has two outputs at 1. |
| **Choosing vs Combining** | **Mux:** the answers already exist and you pick one. | **Adder or gates:** you need a *new* value built from inputs. | A mux cannot add. It also does not stop the unpicked circuits from computing (the adder still runs during AND). |
| **Half adder vs Full adder** | **Half:** two bits only, like the rightmost column. | **Full:** two bits *plus* an incoming carry. | Using a half adder mid-word silently drops the carry. Writing the carry in the same column instead of to the left. |
| **XOR vs OR for the sum** | **XOR:** $S$ is 1 when an *odd* number of inputs are 1. | **OR:** used inside $C_{out}$ to merge carry cases. | OR for $S$ gives the wrong answer on rows with two 1s. |
| **Unsigned vs signed reading** | **Unsigned:** weights $8,4,2,1$. Check the *carry-out*. | **Signed:** weights $-8,4,2,1$. Compare the *top three bits* ($c_3$ vs $c_4$). | `1011` is 11 unsigned but $-5$ signed, not $-3$. |
| **Carry-out vs signed overflow** | **Carry-out ($C$):** unsigned result did not fit. | **Overflow ($V = S_1(c_3 \oplus c_4)$):** signed result did not fit. | $(-2)+(-3)$ carries out yet is correct. $5+4$ has no carry yet is wrong. |
| **Invert vs Negate** | **Invert only:** the bitwise NOT used for logic. | **Negate:** invert *and add 1*. | Flipping $B$ but skipping the $+1$ makes subtraction one too small. |
| **Worst-case vs actual delay** | **Worst case:** $(2n+1)d$ bounds *all* inputs under the stated model. | **Actual:** a particular input may settle sooner. | Treating $(2n+1)d$ as exact for every input, or applying it to a different adder design. |

### Interleaved Practice Set

> [!question]  
> **Problem 1.** The 4-bit ALU is set to SUB (so $sub = 1$) with $A = 0101$ and $B = 0111$.  
> (a) What are $B'$ and $c_0$?  
> (b) Ripple through the four columns to find $R$ and the carries $c_1$ to $c_4$.  
> (c) Read $R$ as a signed number and say whether it is correct. Give $Z$, $V$ and $C$.  
> (d) What would the ALU output if the designer forgot the $+1$?

> [!check]- Answer & Why  
> (a) The XOR flips every bit of $B$, so $B' = 1000$. $sub = 1$ also drives $c_0 = 1$.
>
> (b) Column by column, starting at the right:
>
> - Bit 0: $1 + 0 + 1 = 2$, so $S = 0$ and $c_1 = 1$.
> - Bit 1: $0 + 0 + 1 = 1$, so $S = 1$ and $c_2 = 0$.
> - Bit 2: $1 + 0 + 0 = 1$, so $S = 1$ and $c_3 = 0$.
> - Bit 3: $0 + 1 + 0 = 1$, so $S = 1$ and $c_4 = 0$.
>
> So $R = 1110$.
>
> (c) Signed, $1110 = -8 + 4 + 2 = -2$, and $5 - 7 = -2$, so it is correct. $Z = 0$ because $R$ is not all zeros. $V = S_1(c_3 \oplus c_4) = 1 \cdot (0 \oplus 0) = 0$. $C = S_1 c_4 = 0$. Both flags are 0, and here the lack of a carry-out is not a problem, because $V$ is the signed check.
>
> (d) Without the $+1$ the sum is $0101 + 1000 = 1101 = -3$, which is one too small. A flipped $B$ alone equals $-B - 1$.
>
> *Blends: two's complement, full-adder columns, ALU subtract trap.*

> [!question]  
> **Problem 2.** You have an 8-to-1 mux and want to build a full adder's $S$ and $C_{out}$ from it, with no other gates.  
> (a) Which signals go on the select lines, and in what order?  
> (b) What constants go on $D_0$ to $D_7$ for $S$? For $C_{out}$?  
> (c) Test $A=1, B=0, C_{in}=1$ and check it with the invariant $2C_{out} + S = A + B + C_{in}$.  
> (d) The mux is "doing the adding." True or false?

> [!check]- Answer & Why  
> (a) Three select lines are needed because $2^3 = 8$ rows. Order them $A, B, C_{in}$ with $A$ as the most significant bit, so the select number is the row index of the truth table.
>
> (b) Write one data constant per row, indexed by the binary number $ABC_{in}$:
>
> - $S$ (odd number of 1s): $D_0 \dots D_7 = 0,1,1,0,1,0,0,1$.
> - $C_{out}$ (two or more 1s): $D_0 \dots D_7 = 0,0,0,1,0,1,1,1$.
>
> (c) $101$ is index 5. $S = D_5 = 0$ and $C_{out} = D_5 = 1$. The invariant: $2\cdot 1 + 0 = 2 = 1 + 0 + 1$. ✓
>
> (d) False. The mux only *picks* values that already exist (the constants). The "arithmetic" was done in advance when you wrote the truth table. This is sum-of-products with data bits attached to the AND terms.
>
> *Blends: mux as decoder + AND + OR, full-adder truth table, the invariant as a self-check.*

> [!question]  
> **Problem 3.** A designer widens the ripple-carry adder inside the ALU from 4 bits to 8 bits. Assume every gate delay is $d$, wires are instant, and the adder uses the chapter's full-adder design with worst-case delay $(2n+1)d$.  
> (a) How long is the worst-case path at each width?  
> (b) A teammate says "doubling the width doubles the delay." Is that right?  
> (c) Another says "adding $0000 + 0000$ will always take the full $17d$." Is that right?  
> (d) The team swaps in a faster adder. What should they expect?

> [!check]- Answer & Why  
> (a) $n=4$ gives $9d$ and $n=8$ gives $17d$.
>
> (b) No. It grows by $8d$, which is four extra columns at $2d$ each. The delay is about $2d$ per column plus a fixed part, so it is not exactly proportional to width.
>
> (c) No. $(2n+1)d$ is a worst-case bound. With no carries to propagate, the output can settle sooner.
>
> (d) Faster adders usually spend extra or wider gates to shorten the carry chain. The critical path may then move to another part of the circuit, such as the XOR on $B$ or the result mux, so only shortening the *current* critical path reduces the worst case.
>
> *Blends: ripple-carry structure, critical path, ALU as a whole.*

> [!question]  
> **Problem 4.** The ALU is set to AND with $A = 1111$ and $B = 0001$ (so $sub = 0$). Assume, as in the chapter's original encoding, that $S_1 = 0$ for the logic operations.  
> (a) What is $R$?  
> (b) Is the adder inside the ALU still computing? What are its $c_4$ and sum?  
> (c) What are $Z$, $V$ and $C$?  
> (d) A classmate says the mux "turns off" the adder during AND. What is wrong?

> [!check]- Answer & Why  
> (a) The control code is decoded and the mux passes the AND candidate. $R = 1111 \cdot 0001 = 0001$.
>
> (b) Yes. The adder always sees $A$ and $B'$ (here $B' = B$), so it computes $1111 + 0001 = 10000$. That gives $c_4 = 1$ and sum $0000$. This result is simply not selected.
>
> (c) $Z$ comes from $R$, and $R = 0001$ is not zero, so $Z = 0$. The flag formulas include $S_1$: $C = S_1 c_4 = 0 \cdot 1 = 0$, and likewise $V = 0$. This stops the ALU from reporting adder carries during AND or OR.
>
> (d) A mux chooses which value reaches the output. It does not stop the circuits that produce the unpicked values from computing. That is why the flags must be gated explicitly.
>
> *Blends: mux boundary condition, decoded control, flag invariants, carry traps.*

### Novel Transfer Challenge

> [!question]  
> A designer needs a small **"negate-or-pass" unit** for 4-bit signed numbers. A control bit $m$ chooses the output: when $m = 0$ it outputs $X$ unchanged, and when $m = 1$ it outputs $-X$. The designer may reuse the chapter's pieces (a 4-bit ripple-carry adder, XOR gates, a mux) but no new kinds of parts.
>
> (a) Show how to build it with the adder and XOR gates only, without a mux. What goes on the adder's $A$ input, $B$ input and $c_0$?  
> (b) Run $X = 0110$ with $m = 1$. Show the carries and $R$.  
> (c) Run $X = 1000$ ($-8$) with $m = 1$. What is $R$, and what does $V$ say?  
> (d) An alternative design computes $-X$ separately and uses a 2-to-1 mux to choose. What does that design need that the first one doesn't, and when might you still prefer it?

> [!check]- Answer & Why  
> (a) Tie the adder's $A$ input to $0000$. Feed $X$ into the $B$ side through XOR gates controlled by $m$, so $b'_i = x_i \oplus m$. Drive $c_0 = m$. This is the ALU's subtract trick: when $m = 1$ it computes $0 + \bar X + 1 = -X$, and when $m = 0$ it computes $0 + X + 0 = X$.
>
> (b) $B' = 1001$ and $c_0 = 1$, so:
>
> - Bit 0: $0 + 1 + 1 = 2$, so $S = 0$ and $c_1 = 1$.
> - Bit 1: $0 + 0 + 1 = 1$, so $S = 1$ and $c_2 = 0$.
> - Bit 2: $0 + 0 + 0 = 0$, so $S = 0$ and $c_3 = 0$.
> - Bit 3: $0 + 1 + 0 = 1$, so $S = 1$ and $c_4 = 0$.
>
> $R = 1010 = -8 + 2 = -6$. ✓
>
> (c) $B' = 0111$ and $c_0 = 1$. Every column gives sum 0 with a carry until the top column, so $R = 1000$, which is still $-8$. The carries are $c_3 = 1$ and $c_4 = 0$, so $c_3 \oplus c_4 = 1$ and overflow is flagged. This matches the trap "expecting $-(-8)$ to be $+8$ in 4 bits": $+8$ does not exist with weights $-8, 4, 2, 1$. As a check, the operands $0$ and $b'_3 = 0$ have the same top bit, but the result's top bit is 1, which is exactly the overflow pattern.
>
> (d) The mux design needs a *second* circuit that already computes $-X$ (an inverter bank plus its own incrementer), because a mux only picks values that exist. It cannot create $-X$ from $X$. The XOR-plus-carry-in design folds negation into one adder, so it is smaller. The mux design could be preferable if both $X$ and $-X$ are needed at the same time, since the first design produces only one at once.
>
> *Synthesizes: two's complement (invert + 1), XOR-controlled B with $c_0$ from the ALU, ripple carries and the $c_3, c_4$ overflow check, and the mux boundary (choosing vs creating).*
