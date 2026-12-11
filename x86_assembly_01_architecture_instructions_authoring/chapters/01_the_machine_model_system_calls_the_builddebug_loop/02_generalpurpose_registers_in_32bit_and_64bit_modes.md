## General-Purpose Registers in 32-bit and 64-bit Modes

### Advance Organizer

You already know that a register is one of a few fast, named storage slots inside the CPU, and that memory is the large addressed array of bytes. You also know that every value has a width (byte, word, dword, qword) and that hex digits come in pairs per byte. This unit adds one idea to that picture: **a register's name chooses which part of the storage you see, and a single slot has several names.**

Three terms first:

- **Mode:** which instruction set the CPU is running. A program is built for **x86-32** (32-bit mode) or **x86-64** (64-bit mode).
- **GPR (general-purpose register):** a register that ordinary data can live in. `EIP`/`RIP`, the instruction-fetch position you met earlier, is *not* a GPR.
- **Alias:** another name for the same storage, covering all of it or only a slice.

Bit positions are counted from 0 at the right (the least significant bit). "Bits 15:8" means positions 15 down to 8 inclusive, which is the second byte from the right.

> [!question] Entry Prediction  
> A 64-bit register holds `0x1122334455667788`. A program then stores the byte `0x99` into the register's name **AL**. Predict two things: (1) does the full 64-bit value change, and (2) if so, what is it afterward? Commit to a guess before opening the answer.
>
> > [!check]- Answer & Why  
> > Yes, the full value changes, to `0x1122334455667799`. AL is not a separate register that happens to sit nearby. It is a window onto the lowest byte of the same storage, so writing through it changes that byte and leaves the other seven untouched. If AL were its own slot, RAX would still read `0x...7788`. The rest of this unit explains why it doesn't.

---

### Chunked Structure & Dual Coding

#### Chunk 1: x86-32 has eight GPRs, in two groups of four

The 32-bit names start with `E` (for "extended" from the older 16-bit chips). Each name also has smaller windows.

**Group A, the four "lettered" registers** (all have byte windows):

| 32-bit | 16-bit (bits 15:0) | High byte (bits 15:8) | Low byte (bits 7:0) |
| --- | --- | --- | --- |
| `EAX` | `AX` | `AH` | `AL` |
| `EBX` | `BX` | `BH` | `BL` |
| `ECX` | `CX` | `CH` | `CL` |
| `EDX` | `DX` | `DH` | `DL` |

**Group B, the four index/pointer registers** (16-bit windows only in 32-bit mode):

| 32-bit | 16-bit (bits 15:0) | Byte windows |
| --- | --- | --- |
| `ESI` | `SI` | none in 32-bit mode |
| `EDI` | `DI` | none in 32-bit mode |
| `EBP` | `BP` | none in 32-bit mode |
| `ESP` | `SP` | none in 32-bit mode |

`ESP` and `EBP` have conventional special jobs (stack bookkeeping), which a later unit covers. For now they are storage slots with names.

#### Chunk 2: x86-64 widens the slots and adds registers

In 64-bit mode every slot becomes 64 bits wide, the `E` becomes `R`, and the old windows keep their names and positions.

| 64-bit | 32-bit | 16-bit | High byte | Low byte |
| --- | --- | --- | --- | --- |
| `RAX` | `EAX` | `AX` | `AH` | `AL` |
| `RBX` | `EBX` | `BX` | `BH` | `BL` |
| `RCX` | `ECX` | `CX` | `CH` | `CL` |
| `RDX` | `EDX` | `DX` | `DH` | `DL` |
| `RSI` | `ESI` | `SI` | none | **`SIL`** (new) |
| `RDI` | `EDI` | `DI` | none | **`DIL`** (new) |
| `RBP` | `EBP` | `BP` | none | **`BPL`** (new) |
| `RSP` | `ESP` | `SP` | none | **`SPL`** (new) |

The four **new byte aliases** `SIL`, `DIL`, `BPL`, `SPL` exist only in 64-bit mode.

#### Chunk 3: eight brand-new registers, `R8` to `R15` (64-bit mode only)

They have no letter names. The window suffix tells you the width:

| 64-bit | 32-bit (`d`) | 16-bit (`w`) | 8-bit (`b`) |
| --- | --- | --- | --- |
| `R8` | `R8D` | `R8W` | `R8B` |
| `R9` | `R9D` | `R9W` | `R9B` |
| … | … | … | … |
| `R15` | `R15D` | `R15W` | `R15B` |

(Some manuals write the byte name as `R8L`. It means the same window.) These registers have **no** high-byte (`AH`-style) window. Add `R8` to `R15` and the 8 older registers and you get 16 GPRs in 64-bit mode, against 8 in 32-bit mode.

**Platform note:** Linux and Windows use identical register names and window layouts. They differ in which registers carry function arguments and which must be preserved across calls. That belongs to the calling-convention units, so nothing here depends on the operating system.

#### Chunk 4: one slot, nested windows (the structural diagram)

```mermaid
flowchart TB
  subgraph RAX["RAX = bits 63:0 (whole slot)"]
    direction LR
    HI["bits 63:32 — no alias of their own"]
    subgraph EAX["EAX = bits 31:0"]
      direction LR
      MID["bits 31:16 — no alias of their own"]
      subgraph AX["AX = bits 15:0"]
        direction LR
        AH["AH = bits 15:8"]
        AL["AL = bits 7:0"]
      end
    end
  end
```

Every smaller name is a slice of the one storage location, and **all slices are anchored at the right (low) end** except `AH`, which sits just left of `AL`. Note the two unnamed regions. In `RAX` there is no alias for bits 63:32, and in `EAX` there is no alias for bits 31:16.

---

#### Worked Example 1: reading every alias from a full value

Let `RAX = 0x1122334455667788`. Use the rule from hex: **counting from the right, 2 hex digits = 1 byte, 4 = word, 8 = dword, 16 = qword.**

Split the value into byte lanes:

| Bits | 63:56 | 55:48 | 47:40 | 39:32 | 31:24 | 23:16 | 15:8 | 7:0 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Value | `11` | `22` | `33` | `44` | `55` | `66` | `77` | `88` |

1. **`AL` = bits 7:0.** This is the last lane, `0x88`. *Reason:* the low byte is always the rightmost two hex digits.
2. **`AH` = bits 15:8.** This is the lane just left of `AL`, `0x77`. *Reason:* `AH` is the high byte of the 16-bit window `AX`, not of the whole register.
3. **`AX` = bits 15:0.** This is the last two lanes, `0x7788`. *Reason:* it is `AH` and `AL` side by side.
4. **`EAX` = bits 31:0.** This is the last four lanes, `0x55667788`. *Reason:* eight hex digits from the right.
5. **`RAX` = all 64 bits**, `0x1122334455667788`.

Now a second register with the `R8` family. Let `R8 = 0xA1B2C3D4E5F60718`:

- `R8D` is the last 8 hex digits: `0xE5F60718`.
- `R8W` is the last 4: `0x0718`.
- `R8B` is the last 2: `0x18`.

*Reason for the leading zero in `R8W`:* a 16-bit window always has exactly 4 hex digits, and `0x0718` just keeps the digit count visible.

#### Worked Example 2: writing through a window

The instruction that performs stores arrives in the next unit. Here we only track the *state rule*. Start each case from `RAX = 0x1122334455667788` in **64-bit mode**:

| Store this into… | Resulting `RAX` | What happened |
| --- | --- | --- |
| `AL` ← `0x99` | `0x1122334455667799` | Only bits 7:0 replaced. |
| `AH` ← `0x5A` | `0x1122334455665A88` | Only bits 15:8 replaced. |
| `AX` ← `0xABCD` | `0x112233445566ABCD` | Only bits 15:0 replaced. |
| `EAX` ← `0xFFFFFFFF` | `0x00000000FFFFFFFF` | Bits 31:0 replaced **and bits 63:32 cleared to zero.** |
| `RAX` ← `0x0F` | `0x000000000000000F` | The whole slot replaced. |

The `EAX` row is the surprising one. In **64-bit mode, writing a 32-bit name zeroes the upper 32 bits**, while writing a 16-bit or 8-bit name leaves everything outside the window alone. In **32-bit mode** there is no upper half. `EAX` *is* the whole register, so the question never arises.

#### Spiral: wraparound belongs to the window

From the wraparound unit, a result is kept modulo $2^n$ and the carry-out is discarded. Here $n$ is the **width of the window you work in**. Let `AX = 0x12FF`:

- Increase `AL` by 1 as an **8-bit** operation. The mod is $2^8$, so `AL` wraps from `0xFF` to `0x00`, the carry is discarded, and `AX` becomes `0x1200`. `AH` is untouched.
- Increase `AX` by 1 as a **16-bit** operation. The mod is $2^{16}$, so `AX` becomes `0x1300`.

Same storage, same starting bits, different answers. The window sets the width, and the width sets where wraparound happens.

---

#### Faded Example 1 (steps partly given)

Let `RBX = 0x0123456789ABCDEF`.

1. `BL` is the last two hex digits: `0xEF`.
2. `BH` is the two digits just left of those: ______
3. `BX` is `BH` and `BL` together: ______
4. `EBX` is the last eight hex digits: ______

> [!question] Fill in steps 2–4 before opening.
>
> > [!check]- Answer & Why  
> > `BH = 0xCD`, `BX = 0xCDEF`, `EBX = 0x89ABCDEF`. The digits from the right are `EF`, `CD`, `AB`, `89`, `67`, `45`, `23`, `01`. `BH` is the *second* byte from the right (bits 15:8), not the leftmost one. `EBX` takes the first four bytes from the right.

#### Faded Example 2 (fewer steps given)

Let `RSI = 0xFEDCBA9876543210`, in 64-bit mode.

> [!question] Give `ESI`, `SI`, and `SIL`. Then say whether any of these names is a valid *register name* in 32-bit mode.
>
> > [!check]- Answer & Why  
> > `ESI = 0x76543210`, `SI = 0x3210`, `SIL = 0x10`. In 32-bit mode, `ESI` and `SI` exist, but `SIL` does not: byte windows on `SI`, `DI`, `BP`, `SP` were added only with x86-64. In 32-bit mode the slot is just `ESI`, so `RSI` isn't a name either. The values come from the same right-anchored digit-counting rule as before.

---

### Discriminative Contrast

**Contrast 1: the four names for one slot's low part**

| Name | Bits covered | Width | Exists in 32-bit mode? | Exists in 64-bit mode? |
| --- | --- | --- | --- | --- |
| `AL` | 7:0 | 8 | yes | yes |
| `AX` | 15:0 | 16 | yes | yes |
| `EAX` | 31:0 | 32 | yes | yes |
| `RAX` | 63:0 | 64 | **no** | yes |

**Contrast 2: `AH` versus "the upper half of `EAX`"**

|  | `AH` | Upper half of `EAX` |
| --- | --- | --- |
| Bits | 15:8 | 31:16 |
| Has an alias? | yes | **no** |
| Position | Just left of `AL`, inside `AX` | Left of `AX` |

**Contrast 3: what a write does to the bits outside its window**

| Written name | Bits outside the window |
| --- | --- |
| `AL`, `AH`, `AX` (either mode) | **Preserved** |
| `EAX` in 32-bit mode | Nothing outside (it is the whole register) |
| `EAX` in 64-bit mode | Bits 63:32 **cleared to zero** |
| `RAX` | Nothing outside |

**Misconception 1 refuted: "`AL`, `AX`, `EAX`, and `RAX` are four separate registers."**  
They are overlapping windows onto **one** storage location. Entry Prediction showed this: writing `AL` changed `RAX`. If they were separate, the value seen through `RAX` would stay put.

**Misconception 2 refuted: "`AH` is the upper half of `EAX`."**  
`AH` is bits 15:8, the high byte of `AX`. The upper half of `EAX` is bits 31:16, and it has no alias.

---

### Exit Check (Retrieval & Discrimination)

> [!question] 1. (Production) `RAX = 0xCAFEBABE12345678`. Give `EAX`, `AX`, `AH`, `AL`.
>
> > [!check]- Answer & Why  
> > `EAX = 0x12345678`, `AX = 0x5678`, `AH = 0x56`, `AL = 0x78`. The last eight hex digits are `12345678`. The last four are `5678`, which split into `AH = 56` (higher byte) and `AL = 78` (lowest byte). A common slip is answering `AH = 0xCA`, which treats `AH` as the top of the register. It is the top of `AX` only.

> [!question] 2. (Production, R-registers) `R10 = 0xFFEEDDCC00112233`. Give `R10D`, `R10W`, `R10B`.
>
> > [!check]- Answer & Why  
> > `R10D = 0x00112233`, `R10W = 0x2233`, `R10B = 0x33`. The same right-anchored rule applies. Zeros in the middle matter: `R10D` is the *full* eight digits `00112233`, even though it would be shorter without the leading zeros.

> [!question] 3. (Discrimination) Which of these names exist in **32-bit mode**: `AH`, `SIL`, `R8D`, `SP`, `RAX`? Which exist in **64-bit mode**?
>
> > [!check]- Answer & Why  
> > 32-bit mode: `AH` and `SP` only. 64-bit mode: all five. `SIL`, `R8D`, and `RAX` belong to the x86-64 extension. `AH` and `SP` are older names that both modes keep.

> [!question] 4. (Discrimination) Start with `RAX = 0xFFFFFFFFFFFFFFFF` in 64-bit mode. What is `RAX` after storing `0x1` into **`EAX`**? After storing `0x1` into **`AX`** instead (starting over from the same value)?
>
> > [!check]- Answer & Why  
> > Via `EAX`: `0x0000000000000001`, because a 32-bit write zeroes bits 63:32. Via `AX`: `0xFFFFFFFFFFFF0001`, because a 16-bit write preserves everything outside bits 15:0. The two outputs differ because the rule for writing depends on the window width, even though the stored value is the same.

> [!question] 5. (Unassisted Production) `RCX = 0x8877665544332211`. State `ECX`, `CX`, `CH`, `CL`. Then write the value of `RCX` after a 64-bit-mode store of `0xAA` into `CH`.
>
> > [!check]- Answer & Why  
> > `ECX = 0x44332211`, `CX = 0x2211`, `CH = 0x22`, `CL = 0x11`. After storing `0xAA` into `CH` (bits 15:8), `RCX = 0x887766554433AA11`. Only the second byte from the right changed (`22` became `AA`), and every other byte stayed as it was.

> [!question] 6. (Spiral) `AX = 0x34FF`. After an 8-bit increase of `AL` by 1, what is `AX`? After a 16-bit increase of `AX` by 1, what is `AX`?
>
> > [!check]- Answer & Why  
> > 8-bit on `AL`: `AX = 0x3400` (`AL` wraps within its own $2^8$ window, `AH` untouched). 16-bit on `AX`: `AX = 0x3500`. The carry out of bit 7 stays inside `AX` only if the work is done in the 16-bit window.

---

### Retention Anchors

- **One slot, many names.** `AL`, `AX`, `EAX`, and `RAX` overlap. They are not separate registers.
- **Right-anchored rule.** Count hex digits from the right: 2 = byte, 4 = word, 8 = dword, 16 = qword.
- **`AH` = bits 15:8.** It is the high byte of `AX`. Bits 31:16 of `EAX` have no alias.
- **Windows by mode.** 32-bit mode has 8 GPRs (`EAX`…`ESP`). 64-bit mode has 16 (`RAX`…`RSP` plus `R8`…`R15`).
- **Suffix code for `R8`–`R15`.** `D` = 32-bit, `W` = 16-bit, `B` = 8-bit.
- **64-bit-only names.** `SIL`, `DIL`, `BPL`, `SPL`, `R8`…`R15` and their windows, and the `R`-prefixed full names.
- **Write rule.** `AL`/`AH`/`AX` writes preserve the rest. In 64-bit mode, an `EAX`-style (32-bit) write zeroes bits 63:32.
- **Wraparound follows the window.** An 8-bit operation on `AL` wraps at $2^8$ and never disturbs `AH`.
- **Next unit:** the instruction that performs these stores, and how its operands are ordered and written in both major notations.
