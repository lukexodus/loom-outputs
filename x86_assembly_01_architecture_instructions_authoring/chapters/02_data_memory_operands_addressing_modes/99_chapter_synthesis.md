## Chapter 2 Synthesis: Data, Memory Operands & Addressing Modes

### Cross-Unit Mental Model Map

The chapter follows one pipeline: **lay out bytes → form an address → decide whether to access memory → choose a width → control the rest of the register.**

```mermaid
flowchart TD
    A["Directives: db, dw, dd, dq, times"] --> C["Memory image: bytes in source order, little-endian within each item"]
    B[".bss: resb, resw, resd, resq"] --> C2["Zero-filled space, no file bytes"]
    C --> D["Label = address of a byte"]
    C2 --> D
    D --> E["Effective address: base + index*scale + disp, or RIP-relative"]
    E --> F{"What happens to the address?"}
    F -->|"LEA"| G["Keep the number: pointer or arithmetic"]
    F -->|"MOV with brackets"| H["Access memory"]
    H --> I{"How wide is the access?"}
    I -->|"Same width as register"| J["Plain MOV"]
    I -->|"Narrower than register"| K{"Signed or unsigned?"}
    K -->|"Unsigned"| L["MOVZX"]
    K -->|"Signed"| M["MOVSX or MOVSXD"]
    J --> N{"Destination register width?"}
    L --> N
    M --> N
    N -->|"8 or 16 bit"| O["Merge: other bits stay"]
    N -->|"32 bit in x86-64"| P["Bits 63:32 become zero"]
    N -->|"64 bit"| Q["Whole register replaced"]
    G --> N
    O -.->|"stale bits in a later index"| E
    M -.->|"signed 32-bit index needs 64 bits"| E
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | Failure if swapped |
| --- | --- | --- | --- |
| `.data` (`dd`) vs `.bss` (`resd`) | You need a starting value | You only need zeroed space | `dd 4` is one item holding 4. `resd 4` is 16 zero bytes. |
| `label` vs `[label]` | You want the address | You want the contents | You treat text bytes as a pointer, or a pointer as data. |
| `LEA` vs `MOV` (same brackets) | You want the computed number | You want what is stored there | A wrong value, or a fault when the number is not a valid address. |
| Element number vs byte offset | You are thinking "item `i`" | You are writing inside brackets | `[arr+2]` on a dword array lands in the middle of element 0. |
| Scale vs stride | The element size is 1, 2, 4 or 8 | Records have another size, such as 12 | You build the index first (for example with `LEA`), or you read the wrong record. |
| `[rel x]` vs `[base + i*size]` | One fixed global in x86-64 | Indexed access | RIP-relative has no index slot, so load the base with `LEA` first. |
| `MOVZX` vs `MOVSX` | The source is unsigned | The source is signed | It assembles, then gives a wrong number when the source's top bit is 1. |
| `MOVSXD` vs `mov eax, ...` | A signed dword must become a qword | An unsigned dword must become a qword | -1 turns into 4294967295, or the reverse. |
| Write `AL`/`AX` vs write `EAX` | You mean to keep the other bits | You want a clean x86-64 register | Stale high bits corrupt a later 64-bit use. |

### Interleaved Practice Set

Assume x86-64 NASM unless stated otherwise. Write your prediction before opening each answer.

> [!question] Problem 1: One register, four writes
>
> 
>
```nasm
section .data
a:  dw 0x80FF, 0x1234
b:  db "AB", 0
c:  dd -2
```
>
> First write the memory image starting at `a`. Then give the full value of the destination register after each marked line.
>
> 
>
```nasm
mov    rax, -1
mov    ax, [rel a + 1]          ; (1) RAX = ?
movzx  eax, byte [rel a + 1]    ; (2) RAX = ?
movsx  eax, byte [rel a + 1]    ; (3) RAX = ?
movsxd rdx, dword [rel c]       ; (4) RDX = ?
```

> [!check]- Answer & Why  
> **Image (11 bytes):** `FF 80 34 12 41 42 00 FE FF FF FF`
>
> 1. `RAX = 0xFFFFFFFFFFFF3480`. Offset 1 holds `80 34`, which reassembles as `0x3480`. A 16-bit write merges.
> 2. `RAX = 0x0000000000000080`. The byte is zero-extended into EAX, and the 32-bit write clears bits 63:32.
> 3. `RAX = 0x00000000FFFFFF80`. Sign extension stops at bit 31 because the destination is EAX. The upper half is then zeroed.
> 4. `RDX = 0xFFFFFFFFFFFFFFFE`. This is -2 as a signed qword.
>
> **Key idea:** a load can start in the middle of an item. Memory has bytes, not variable boundaries.

> [!question] Problem 2: The wrong temperature  
> Each record is `id` (dword), `temp` (signed word), `status` (byte), and one padding byte.
>
> 
>
```nasm
section .data
sensors:
    dd 101
    dw 25
    db 1, 0
    dd 102
    dw -5
    db 1, 0
    dd 103
    dw -40
    db 0, 0
```
>
> A student wants `temp` of record 2 as a 32-bit signed number and writes:
>
> 
>
```nasm
lea rbx, [rel sensors]
mov rcx, 2
mov eax, [rbx + rcx*2 + 4]
```
>
> What lands in EAX? Find every mistake and fix the load.

> [!check]- Answer & Why  
> **EAX = 102.** The offset is 2×2+4 = 8, which is the start of record 1, so the load reads its `id`.
>
> - **Wrong stride:** records are 8 bytes, so the index term is `rcx*8`.
> - **Wrong width:** `temp` is 2 bytes. A dword load would also pull in `status` and the padding.
> - **Signedness:** the value is signed, so it needs sign extension.
>
> 
>
```nasm
movsx eax, word [rbx + rcx*8 + 4]   ; EAX = 0xFFFFFFD8 = -40
```
>
> **Key idea:** check three things separately: *where* (address), *how wide* (access), and *how to extend* (signedness).

> [!question] Problem 3: Follow the pointer, then the number
>
> 
>
```nasm
section .data
x:  dd 7, 20
section .bss
y:  resd 2
section .text
    lea rsi, [rel x]
    mov eax, [rsi]
    mov ecx, [rsi + 4]
    lea edx, [rax + rax*4]
    lea edx, [rdx + rcx + 1]
    mov [rel y + 4], edx
```
>
> 1. What does `x/8xb &y` show afterwards?
> 2. How many of the three `lea` instructions read memory?
> 3. What changes if the first line becomes `mov rsi, [rel x]`?

> [!check]- Answer & Why
>
> 1. `00 00 00 00 38 00 00 00`. EDX is 7×5 = 35, then 35+20+1 = 56 = `0x38`. The first four bytes keep their `.bss` zeros.
> 2. **None.** The first computes an address, and the other two do plain arithmetic.
> 3. RSI receives the eight *data* bytes, `0x0000001400000007`. The next line treats that number as an address and will almost certainly segfault.
>
> **Key idea:** the same bracket syntax can mean "make a pointer", "do arithmetic", or "read memory". The mnemonic and the later use decide which.

> [!question] Problem 4: Rejected, wrong, or fine?  
> Classify each as **rejected by NASM**, **assembles but is wrong**, or **correct**. `count` is `resd 1`, `dst` is `resd 1`, and `delta` is `db -1`.
>
> - **A.** `mov [rel count], 0`
> - **B.** `movzx rax, dword [rel count]`
> - **C.** `lea eax, [rbx + rcx*3]`
> - **D.** `mov dword [rel dst], [rel count]`
> - **E.** `mov al, [rel count]` then `mov dl, [rbx + rax]` (goal: index by that byte)
> - **F.** `movsx eax, byte [rel delta]` (goal: RAX = -1)
> - **G.** `mov eax, ebx` (goal: copy the low half of RBX and clear the upper half of RAX)

> [!check]- Answer & Why
>
| Line | Verdict | Reason and fix |
| --- | --- | --- |
| A | Rejected | No width. Write `mov dword [rel count], 0`. |
| B | Rejected | No such form. `mov eax, [rel count]` already zero-extends. |
| C | Rejected | 3 is not a legal scale next to a base. Use two `LEA` steps. |
| D | Rejected | Two memory operands. Go through a register. |
| E | Wrong | The upper 56 bits of RAX are stale. Use `movzx eax, byte [rel count]`. |
| F | Wrong | RAX = `0x00000000FFFFFFFF`. Use `movsx rax, byte [rel delta]`. |
| G | Correct | A 32-bit write zeroes bits 63:32. |

### Novel Transfer Challenge

> [!question] Rewind the flight recorder  
> A recorder stores 12-byte records:
>
| Offset | Field | Type |
| --- | --- | --- |
| 0 | timestamp | unsigned dword |
| 4 | altitude change | signed word |
| 6 | sensor code | unsigned byte |
| 7 | correction | signed byte |
| 8 | drift | signed dword |
>
> 
>
```nasm
section .data
log:    db 0xE8,0x03,0,0, 0x9C,0xFF, 0xC8, 0xFD, 0xFF,0xFF,0xFF,0xFF
        times 24 db 0
back:   dd -2
section .bss
total:  resd 1
```
>
> RBX starts at `log + 24` (record 2). The signed variable `back` says how many records to move.
>
> 1. Decode all five fields of record 0 by hand.
> 2. Write code that moves to the target record using `back`, then stores *altitude change + correction* in `total`. Also load the sensor code into ESI.
> 3. Predict RAX after the sum and the output of `x/4xb &total`.
> 4. What happens if you load `back` with `mov ecx, [rel back]`?

> [!check]- Answer & Why  
> **1. Fields:** timestamp = 1000, altitude change = -100 (`0xFF9C`), sensor code = 200 (`0xC8`), correction = -3 (`0xFD`), drift = -1.
>
> **2. Code:**
>
> 
>
```nasm
section .text
global _start
_start:
    lea    rbx, [rel log + 24]
    movsxd rcx, dword [rel back]    ; RCX = -2
    lea    rcx, [rcx + rcx*2]       ; RCX = -6
    lea    rbx, [rbx + rcx*4]       ; RBX = log + 24 - 24

    movsx  eax, word [rbx + 4]      ; -100
    movsx  edx, byte [rbx + 7]      ; -3
    lea    eax, [rax + rdx]         ; -103
    mov    [rel total], eax
    movzx  esi, byte [rbx + 6]      ; 200

    mov    eax, 60
    xor    edi, edi
    syscall
```
>
> Stop before `mov eax, 60` to inspect RAX, because that line overwrites it.
>
> **3. Result:** `RAX = 0x00000000FFFFFF99`, and `total` shows `99 FF FF FF`.
>
> **4. Failure:** RCX becomes `0x00000000FFFFFFFE`, which is 4294967294 rather than -2. After scaling by 12, the pointer lands about 48 GiB *ahead*, and the first load will almost certainly fault.
>
> **Why this works:** 12 is not a legal scale, so you split it into 3 × 4. `LEA` does the ×3 without touching memory. Each field then gets its own offset, width and extension rule.
