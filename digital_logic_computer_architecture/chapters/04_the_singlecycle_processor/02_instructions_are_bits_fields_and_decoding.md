## Instructions Are Bits: Fields and Decoding

### Advance Organizer

**Goal.** Given a 32-bit instruction written in hexadecimal, work out which operation it asks for, which registers it names, and what constant it carries, including a negative one.

**Three refreshers**

- **ch04.it01:** An *instruction set architecture* (ISA) is the contract listing which instructions a processor understands and what state each one changes.
- **ch00.it03:** A *bit field* is a run of neighboring bits inside a larger pattern that is read as its own small value.
- **ch02.it04:** In *two's complement*, the top bit of a pattern has a negative weight, so a top bit of 1 means the number is negative.

**When this applies.** Use this procedure when an instruction has a fixed width and the ISA publishes where each field sits.

**Default for this unit.** The encodings come from the 32-bit base instruction set of RISC-V (pronounced "risk five"), a published, real ISA. It has 32 registers, named `x0` to `x31`.

> [!question] Entry Prediction
>
> 1. A program contains the line `lw x5, -8(x10)`. Do you think the processor's circuits receive the letters `l` and `w`?
> 2. The 4-bit two's-complement pattern `1101` means $-3$. You must widen it to 8 bits. If you put four zeros in front, what value do you get?

> [!check]- Answer & Why
>
> 1. **No.** The circuits receive 32 voltage levels, each read as 0 or 1. The letters are for people. A translating program called an **assembler** turns each line of text into bits before the processor runs it.
> 2. `00001101` is $+13$, not $-3$. The new top bit is 0, so nothing has a negative weight any more. The correct widening is `11111101`, which is $-3$.

---

### Conceptual Why + Worked Example

#### The load we will decode

`lw x5, -8(x10)` means "load word": copy a 4-byte value from memory into register `x5`. The line also names register `x10` and the constant $-8$, which together say *where* in memory. How the processor combines those two is a later unit. Here the job is only to **recover them from the bits**.

As 32 bits, this line is `0xFF852283`.

#### Three kinds of field

| Term | Plain meaning |
| --- | --- |
| **Opcode field** | Bits that say what kind of instruction this is |
| **Register-number fields** | 5-bit groups that each name one register, since $2^5 = 32$ |
| **Immediate** | A constant stored inside the instruction itself |

For a load, the ISA fixes these positions. Bit 31 is the leftmost and bit 0 the rightmost.

| Bits | 31–20 | 19–15 | 14–12 | 11–7 | 6–0 |
| --- | --- | --- | --- | --- | --- |
| Name | `imm` | `rs1` | `funct3` | `rd` | `opcode` |
| Width | 12 | 5 | 3 | 5 | 7 |
| Role | constant | source register | extra opcode bits | destination register | main opcode |

`rs1` stands for "register source 1" and `rd` for "register destination". The opcode information is split in two: `opcode` says "this is a load", and `funct3` says how much to load (`010` means a 4-byte word).

#### Worked decode of `0xFF852283`

**Step 1: Expand each hex digit into 4 bits.**

```text
hex      F    F    8    5    2    2    8    3
binary   1111 1111 1000 0101 0010 0010 1000 0011
```

*Why:* fields are defined by bit positions, and hex is only shorthand.

**Step 2: Read the opcode (bits 6–0) first.**

```text
opcode = 0000011  ->  load
```

*Why:* the opcode tells you which layout to use for everything else.

**Step 3: Cut the same 32 bits at the load's boundaries.**

```text
  31..20         19..15   14..12   11..7    6..0
  111111111000   01010    010      00101    0000011
  imm            rs1      funct3   rd       opcode
```

*Why:* the cuts do not follow the hex digit edges. You must cut the binary, not the hex.

**Step 4: Read the register numbers as ordinary non-negative binary.**

- `rs1 = 01010` $= 8 + 2 = 10$, so register `x10`.
- `rd = 00101` $= 4 + 1 = 5$, so register `x5`.

*Why:* a register number is a name, so it is never negative. These 5 bits can drive the select lines of the register file directly.

**Step 5: Widen the immediate from 12 bits to 32.**

The field is `111111111000`. Its top bit (bit 11 of the constant) is 1, so copy a 1 into all 20 new positions.

```text
12-bit:                        1111 1111 1000
32-bit:  1111 1111 1111 1111 1111 1111 1111 1000  =  0xFFFFFFF8  =  -8
```

*Why:* the rest of the machine works on 32-bit values, so the constant must be 32 bits wide **and keep its value**. This operation is called **sign extension**, and the result is the **sign-extended immediate**.

**Result:** a word load, destination `x5`, naming `x10` and $-8$. This matches the original line.

#### Why copying the top bit keeps the value

Widen by just one bit, from 12 to 13, when the top bit is 1.

- Before: the old top bit contributes $-2048$.
- After: that same bit now contributes $+2048$, and the new top bit contributes $-4096$.
- Total: $-4096 + 2048 = -2048$.

The contribution is unchanged. Repeating this 20 times reaches 32 bits. When the top bit is 0, the copies are zeros and add nothing.

#### Where the bits go

```mermaid
flowchart TB
    W["32-bit instruction 0xFF852283"]
    W -->|"bits 31 to 20"| IMM["imm = 0xFF8"]
    W -->|"bits 19 to 15"| RS1["rs1 = 10"]
    W -->|"bits 14 to 12"| F3["funct3 = 010"]
    W -->|"bits 11 to 7"| RD["rd = 5"]
    W -->|"bits 6 to 0"| OP["opcode = 0000011"]
    IMM -->|"12 bits pass straight through"| EXT["32-bit immediate = -8"]
    IMM -->|"bit 11 is copied onto 20 upper wires"| EXT
    RS1 --> RP["Register file: read port number"]
    RD --> WP["Register file: write port number"]
    OP --> KIND["Kind of instruction: word load"]
    F3 --> KIND
```

Splitting out a field takes no calculation in hardware: it is just choosing which wires go where. Sign extension is also wiring, with one wire branching to many places.

#### Two misconceptions to drop

**"The hardware reads the text `lw`."** The text `lw x5, -8(x10)` is 14 characters, which is 112 bits at one byte per character. The instruction is 32 bits and contains no letters. `lw` is a human-friendly label (a **mnemonic**) for a particular pattern of opcode bits.

**"Widening means adding zeros."** Zero-padding `0xFF8` gives `0x00000FF8`, which is $4088$, not $-8$.

---

### Faded Example

> [!question] Fill the blanks: decode `0xFEC12383`  
> **Given (Steps 1 and 2):**
>
> 
>
```text
1111 1110 1100 0001 0010 0011 1000 0011
opcode (bits 6..0) = 0000011  ->  load
```
>
> **Your turn:**
>
> - Step 3: `imm` = ______ `rs1` = ______ `funct3` = ______ `rd` = ______
> - Step 4: source register `x`**, destination register `x`**
> - Step 5: 32-bit immediate in hex = ______, in decimal = ______
> - Assembly line: `lw x__, ___(x__)`

> [!check]- Answer & Why
>
> - **Step 3:** `imm = 111111101100`, `rs1 = 00010`, `funct3 = 010`, `rd = 00111`. The widths are 12, 5, 3, 5, which with the 7 opcode bits make 32.
> - **Step 4:** source `x2`, destination `x7`. Register numbers are read as non-negative.
> - **Step 5:** `0xFFFFFFEC` $= -20$. Bit 11 of the constant is 1, so the upper 20 bits are all 1. To check: inverting `111111101100` gives `000000010011`, and adding 1 gives `000000010100` $= 20$.
> - **Line:** `lw x7, -20(x2)`

---

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| A different ISA | The same 32 bits mean something else, because field layout is a design choice | Get that ISA's format table |
| A different kind of instruction in the same ISA | A field position may hold something else | Read the opcode first |
| x86 processors | Instructions vary in length, from 1 to 15 bytes, so there are no fixed cut positions | The decoder must work out the length as it goes |
| RISC-V's optional compressed instructions | Some instructions are only 16 bits long | Outside this unit |
| A constant outside $-2048$ to $2047$ | It does not fit in a 12-bit signed field | It cannot be encoded in this one instruction |
| An ISA instruction defined to **zero-extend** its constant | Copying the top bit gives the wrong value | Follow the ISA's rule; some MIPS logic instructions do this |

#### A second layout: the store

`sw` ("store word") copies a register's value into memory. It needs **two source registers** (`rs1` as in the load, and `rs2`, which holds the value to store) and **no destination register**. RISC-V therefore arranges the bits differently:

| Bits | 31–25 | 24–20 | 19–15 | 14–12 | 11–7 | 6–0 |
| --- | --- | --- | --- | --- | --- | --- |
| Name | `imm` upper 7 | `rs2` | `rs1` | `funct3` | `imm` lower 5 | `opcode` |

The constant is split into two pieces. Join them, upper piece first, **and then** sign-extend. The store's main opcode is `0100011`.

The split lets `rs1` and `rs2` stay in the same bit positions across formats. The sign bit of the constant is also still bit 31, which keeps the wiring simple.

---

### Exit Check (Unassisted Problem & Transfer)

Work both on paper before opening the answers.

> [!question] Problem 1: unassisted  
> Decode `0xFC01A603`. Give each field in binary, the 32-bit immediate in hex and decimal, and the assembly line.

> [!check]- Answer & Why
>
> 
>
```text
1111 1100 0000 0001 1010 0110 0000 0011
imm = 111111000000 | rs1 = 00011 | funct3 = 010 | rd = 01100 | opcode = 0000011
```
>
> - The opcode `0000011` with `funct3 = 010` means a word load, so the load layout applies.
> - `rs1` is `x3` and `rd` is `x12`.
> - The constant's top bit is 1, so it sign-extends to `0xFFFFFFC0` $= -64$.
> - **Line:** `lw x12, -64(x3)`
>
> If you got $4032$, you padded with zeros.

> [!question] Problem 2: transfer  
> Decode `0xFE552A23`. A classmate slices it with the load layout and reports "destination `x20`, constant $-27$". Find the correct reading and explain the mistake.

> [!check]- Answer & Why
>
> 
>
```text
1111 1110 0101 0101 0010 1010 0010 0011
opcode = 0100011  ->  store, so use the store layout
imm upper = 1111111 | rs2 = 00101 | rs1 = 01010 | funct3 = 010 | imm lower = 10100
```
>
> - Joined constant: `1111111` followed by `10100` gives `111111110100`.
> - Sign-extended: `0xFFFFFFF4` $= -12$.
> - `rs2` is `x5` and `rs1` is `x10`.
> - **Line:** `sw x5, -12(x10)`
>
> **The mistake:** the classmate skipped the opcode. In a store, bits 11–7 are the lower part of the constant, not a destination register, and bits 24–20 name a register rather than belonging to the constant.

---

### Retention Anchors

**Decision triggers**

- Given an instruction in hex: expand to binary, then **read the opcode first**.
- A signed field must feed a wider circuit: **copy its top bit** into every new position.
- The constant is split: **join the pieces, then extend**.

**Invariants**

- The field widths add up to 32.
- A 5-bit register-number field always gives a value from 0 to 31.
- Sign extension changes the width, never the value.

**Error traps**

- Cutting fields along hex digit edges.
- Padding a negative constant with zeros.
- Reading bits 11–7 as `rd` in every instruction.
- Treating one ISA's layout as universal.
- Thinking the processor reads mnemonic text.

**One-line anchor:** `lw x5, -8(x10)` is `0xFF852283`, and its top field `0xFF8` widens to `0xFFFFFFF8`.
