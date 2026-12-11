## Defining Data: Directives, .bss, and Memory Images

### Advance Organizer

**Where you are.** Chapter 2 is about data: how bytes get into memory, and (in the next units) how instructions reach them. This unit covers the first half only: *writing* data so you can predict, byte by byte, what the loaded program holds.

**Two facts you already own.**

- Memory is a numbered array of bytes, and a multi-byte value is stored little-endian, with its least significant byte at the lowest address (ch00.it06).
- `db` places bytes, a bare label is an address constant, and `equ $ - label` measures a length (ch01.it06).

**The problem this unit solves.** You can already print a string. Real programs also need 16-, 32-, and 64-bit numbers, repeated filler, and large scratch buffers. For each of these you must be able to say exactly which bytes exist, at which offsets, and whether they cost space in the executable file.

**New vocabulary, pre-trained.**

- A **directive** is a line that tells the assembler to emit bytes or reserve space. It is not an instruction the CPU runs.
- **Initialized data** lives in `.data`: the assembler writes your bytes into the file.
- **Uninitialized data** lives in `.bss`: the assembler records only a size.
- A **memory image** is the exact byte sequence that sits at consecutive addresses.

> [!question] Entry Prediction  
> A program defines `val32: dd 0x12345678`. Separately, it needs a 1,000,000-byte scratch area and is considering two ways to write it: `scratch: resb 1000000` in `.bss`, or `scratch: times 1000000 db 0` in `.data`.
>
> (a) After `starti` in GDB, which four bytes does `x/4xb &val32` print, in order?  
> (b) Which of the two scratch definitions makes the executable file about a megabyte larger?
>
> Commit to both answers before opening the check.
>
> > [!check]- Answer & Why  
> > (a) `78 56 34 12`. The least significant byte, `0x78`, goes at the lowest address. The digits in your source are the value written the way humans write numbers. Memory order is different.
> >
> > (b) The `times 1000000 db 0` version in `.data`. Every `db` emits a real byte that must be stored in the file. `resb` in `.bss` records only "reserve 1,000,000 bytes", a size, not contents. The loader supplies those bytes as zeros when it maps the program.

---

### Concrete-to-Abstract Model

#### Step 1: Directive sizes and the memory-image rule

| Intel (NASM) | Size | Emits | AT&T (GAS) equivalent |
| --- | --- | --- | --- |
| `db` | 1 byte | one byte per item | `.byte` |
| `dw` | 2 bytes | 16-bit value, low byte first | `.word` (2 bytes on x86) |
| `dd` | 4 bytes | 32-bit value, low byte first | `.long` |
| `dq` | 8 bytes | 64-bit value, low byte first | `.quad` |
| `db "Hi", 0` | 3 bytes | ASCII text, then an explicit NUL | `.asciz "Hi"` (`.ascii` adds no NUL) |
| `times 3 db 0xAA` | 3 bytes | repeats the item that follows | `.fill 3, 1, 0xAA` |

These directives emit the **same bytes in 32-bit and 64-bit builds**. `dq` is legal in `-f elf32` too. It is simply 8 bytes of data and involves no 64-bit register. Only the *code* around the data differs between the two modes.

Two NASM behaviors matter here:

- It places items **back to back**. It inserts no padding between labels unless you ask for it.
- It warns and keeps only the low byte if a value is too big for the directive, for example `db 0x1234`. Check your version's exact warning text.

#### Step 2: Initialized versus reserved storage

| Reserve directive | Reserves | Example | Total bytes |
| --- | --- | --- | --- |
| `resb n` | n bytes | `resb 16` | 16 |
| `resw n` | n words | `resw 4` | 8 |
| `resd n` | n dwords | `resd 4` | 16 |
| `resq n` | n qwords | `resq 2` | 16 |

The count `n` is in units of the directive, not in bytes. `resd 4` is 16 bytes, not 4. In GAS, the equivalent in `.bss` is `.skip 16` (or `.space 16`, or `.lcomm name, 16`).

#### Step 3: Where each kind of storage ends up

```mermaid
flowchart LR
  S[".asm source"] --> N["nasm"]
  N --> D["Data bytes stored in object file"]
  N --> B["BSS: a size number only, no bytes"]
  D --> L["ld"]
  B --> L
  L --> E["ELF file: data bytes present, BSS recorded as size"]
  E --> K["Loader maps pages at run time"]
  K --> M1["Data pages: filled from the file bytes"]
  K --> M2["BSS pages: zero-filled by the OS"]
```

**Invariant.** A data section's memory image is the concatenation of its items in source order. Each multi-byte number contributes its bytes low-byte-first, and each `db` item contributes one byte. `.data` contributes bytes to the file. `.bss` contributes only a length, and it starts as zeros because the Linux loader zero-fills it, not because your source said so.

> **Windows contrast.** `nasm -f win64` accepts the same `db/dw/dd/dq` and `res*` directives, and the bytes are laid out identically (the CPU is little-endian either way). What changes is the container (PE rather than ELF) and the fact that a Windows program does not issue a `write` syscall of its own. It calls an API in a DLL. Treat the image rules above as universal, and the `write` plumbing below as Linux-specific.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: from listing to byte image

Here is `data64.asm` (x86-64). It defines one block of initialized data and one `.bss` buffer, then writes both to standard output so you can inspect them from the terminal.

```nasm
section .data
msg:    db "Hi", 0              ; 'H'=0x48, 'i'=0x69, then NUL
val16:  dw 0x1234
val32:  dd 0x12345678
val64:  dq 0x1122334455667788
pad:    times 3 db 0xAA
neg:    dd -2                   ; two's complement: 0xFFFFFFFE
img_len equ $ - msg             ; length of the whole block

section .bss
buf:    resb 4
buf_len equ $ - buf

section .text
global _start
_start:
    mov rax, 1                  ; write
    mov rdi, 1                  ; fd 1 = stdout
    mov rsi, msg                ; address constant
    mov rdx, img_len
    syscall                     ; clobbers RCX, R11; RAX = bytes written

    mov rax, 1                  ; reload RAX: it held the return value
    mov rdi, 1
    mov rsi, buf
    mov rdx, buf_len
    syscall

    mov rax, 60                 ; exit
    mov rdi, 0
    syscall
```

**Step 1: Size each item.**

- `msg` is 3 bytes ("H", "i", NUL).
- `val16` is 2 bytes.
- `val32` is 4 bytes.
- `val64` is 8 bytes.
- `pad` is 3 bytes.
- `neg` is 4 bytes.
- Total: 24, which is what `img_len` will hold.

**Step 2: Assign offsets** (a running total from `msg`, since nothing is padded).

| Offset | Label | Directive | Bytes emitted | Why |
| --- | --- | --- | --- | --- |
| 0–2 | `msg` | `db "Hi", 0` | `48 69 00` | text in written order, then NUL |
| 3–4 | `val16` | `dw 0x1234` | `34 12` | low byte first |
| 5–8 | `val32` | `dd 0x12345678` | `78 56 34 12` | low byte first |
| 9–16 | `val64` | `dq 0x1122334455667788` | `88 77 66 55 44 33 22 11` | low byte first |
| 17–19 | `pad` | `times 3 db 0xAA` | `AA AA AA` | repetition |
| 20–23 | `neg` | `dd -2` | `FE FF FF FF` | $-2 \bmod 2^{32} = 0\text{xFFFFFFFE}$, low byte first |

**Step 3: Cut into GDB's rows.** `x/24xb` prints 8 bytes per row. Predicted rows (offsets 0–7, 8–15, 16–23):

```
48 69 00 34 12 78 56 34
12 88 77 66 55 44 33 22
11 AA AA AA FE FF FF FF
```

Notice that `val32` straddles the first and second rows (`78 56 34` then `12`). A row break can split a multi-byte value, so read by offsets, not by row.

**Step 4: Predict the `.bss` result.** The 4 bytes of `buf` are reserved, not stored in the file. The second `write` sends whatever those bytes hold at run time, which the OS zero-filled. Expected second output: `00 00 00 00`.

**Step 5: Check your prediction** (run these yourself and compare):

```bash
nasm -f elf64 data64.asm -o data64.o
ld data64.o -o data64
./data64 | od -An -tx1          # expect 28 bytes: your 24-byte image, then 4 zeros
objdump -s -j .data data64      # bytes in memory order; the 4-byte grouping is cosmetic
objdump -h data64               # compare the .data and .bss rows and flags
size data64                     # text / data / bss byte counts

gdb -q ./data64
(gdb) set disassembly-flavor intel
(gdb) starti
(gdb) x/24xb &msg
(gdb) x/4xb &val32              # storage order
(gdb) x/xw &val32               # GDB reassembles the same bytes as one value
(gdb) x/4xb &buf
```

If GDB complains about the symbol's type, run `p/x &msg` and give `x/24xb` that address instead. `x/4xb` shows storage order, while `x/xw` shows the value after little-endian reassembly (`0x12345678`). That pair is the cleanest way to see both views of one dword.

> **x86-32 version.** Keep `.data` and `.bss` *unchanged*. Assemble with `nasm -f elf32 data32.asm -o data32.o`, link with `ld -m elf_i386 data32.o -o data32`, and use this `.text`:
>
> 
>
```nasm
section .text
global _start
_start:
    mov eax, 4              ; write
    mov ebx, 1
    mov ecx, msg
    mov edx, img_len
    int 0x80
    mov eax, 4              ; reload: EAX held the return value
    mov ebx, 1
    mov ecx, buf
    mov edx, buf_len
    int 0x80
    mov eax, 1              ; exit
    mov ebx, 0
    int 0x80
```
>
> The `od` output should be byte-for-byte identical to the x86-64 build. The data image does not depend on the CPU mode, and only the syscall plumbing does.

#### Faded practice 1: finish the image

Listing (offsets counted from `a`):

```nasm
section .data
a:  db 'OK', 10, 0        ; 'O'=0x4F  'K'=0x4B  10=0x0A
b:  dw 0xBEEF
c:  dd 0xCAFEBABE
d:  times 2 dw 0x0102
```

Done for you: `a` occupies offsets 0–3 as `4F 4B 0A 00`, and `b` occupies offsets 4–5 as `EF BE`.

> [!question] Your turn  
> Give the offsets and bytes for `c` and `d`, the total size, and what `x/xw &c` prints.
>
> > [!check]- Answer & Why
> >
> > - `c` is at offsets 6–9: `BE BA FE CA`. Its value `0xCAFEBABE` is stored low byte first.
> > - `d` is at offsets 10–13: `02 01 02 01`. Each `dw 0x0102` is `02 01`, and `times 2` emits it twice. The repetition copies the whole little-endian image, so the pattern does not reverse.
> > - Total size is 14 bytes.
> > - `x/xw &c` prints `0xcafebabe`, because GDB reads the four stored bytes back as one little-endian value.

#### Faded practice 2: a `.bss` layout

```nasm
section .bss
p:  resb 3
q:  resw 2
r:  resd 1
s:  resq 1
```

> [!question] Your turn  
> How many bytes does this reserve in total, how many of them are stored in the executable file as contents, and what should `x/19xb &p` show after `starti`?
>
> > [!check]- Answer & Why
> >
> > - Total is $3 + (2 \times 2) + 4 + 8 = 19$ bytes. The `w`, `d`, and `q` counts are multiplied by 2, 4, and 8.
> > - Zero of those bytes are stored as contents. `.bss` records only a size. `objdump -h` should list `.bss` as allocated but without file contents. `readelf -S` marks the type NOBITS. In `readelf -lW`, the loadable segment's MemSiz should exceed its FileSiz.
> > - `x/19xb &p` should show nineteen `00` bytes (three rows: 8 + 8 + 3), because the Linux loader zero-fills `.bss` pages.

#### Misconception repair

**Misconception 1: "`dd 0x12345678` appears in memory as `12 34 56 78`."**  
This confuses the written form of a number with its stored form. The source digits put the most significant byte first, which is how people write numbers. The x86 stores the *least* significant byte at the lowest address, so memory holds `78 56 34 12`.

You can test this: `x/4xb &val32` shows `78 56 34 12`, and `x/xw &val32` shows `0x12345678`. They are the same storage read two ways.

Do not over-generalize. A sequence of separate `db` items is *not* reversed. `db 0x12, 0x34, 0x56, 0x78` stores `12 34 56 78`, because each item is its own byte. Text is the same: `db "Hi"` is `48 69`. Only the bytes *within one multi-byte number* are reordered.

**Misconception 2: "`.bss` variables get initial values from the source and take space in the file."**  
Both halves are wrong. `resb`, `resw`, `resd`, and `resq` accept only a *count*, so there is no value to initialize with. If you try to put initialized data in `.bss`, NASM warns and discards it (exact wording varies by version). And `.bss` costs no file bytes. The program starts with zeros because the loader supplies zero-filled pages, not because the source requested them. If you need a nonzero starting value, or a *guaranteed-in-the-file* zero, use `.data`.

---

### Exit Check (Production & Transfer)

> [!question] Causal explanation  
> Explain in two or three sentences why `buf: resb 4096` and `buf: times 4096 db 0` give the same zeros at run time but different executable files. Then say which one a program should use for an output scratch area that it will overwrite before reading.
>
> > [!check]- Answer & Why  
> > `times 4096 db 0` in `.data` emits 4096 real bytes, so those zeros are stored in the file and copied into memory. `resb 4096` in `.bss` stores only the number 4096, and the loader creates 4096 zeroed bytes at run time. Choose `.bss` for the scratch area. Its starting contents never matter because the program overwrites them first, so storing zeros in the file would be pure waste. A `.data` zero block is justified only when you need the zeros *as file contents*, for example a template whose layout you want to inspect with `objdump -s`.

> [!question] Novel application  
> A routine's data spec is:
>
> 
>
```nasm
section .data
name:   db "root", 0
uid:    dw 1000
mask:   dd 0xFFFF0001
section .bss
scratch: resd 3
```
>
> (a) Give the 11-byte image of `.data` with offsets.  
> (b) What do `x/xh &uid` and `x/xw &mask` print?  
> (c) How many bytes does `scratch` reserve, and how many does it add to the file?  
> (d) Does the image change if you assemble with `-f elf32`?
>
> > [!check]- Answer & Why  
> > (a) `name` is offsets 0–4: `72 6F 6F 74 00` (r, o, o, t, NUL). `uid` is offsets 5–6: $1000 = 0\text{x}03\text{E}8$, so `E8 03`. `mask` is offsets 7–10: `01 00 FF FF`. Full image: `72 6F 6F 74 00 E8 03 01 00 FF FF`.
> >
> > (b) `x/xh &uid` prints `0x03e8` and `x/xw &mask` prints `0xffff0001`. GDB reassembles little-endian bytes into the value you wrote.
> >
> > (c) `resd 3` reserves $3 \times 4 = 12$ bytes, and it adds none as file contents because it is a `.bss` size record.
> >
> > (d) No. `db`, `dw`, and `dd` emit the same bytes in both modes. Only the instructions that print or access them would change.

---

### Retention Anchors

**Core primitives**

- `db/dw/dd/dq` emit 1/2/4/8 bytes per item. `times n` repeats the following item. `db "text", 0` stores text in written order and needs an explicit NUL.
- `resb/resw/resd/resq n` reserve $n \times$ (1/2/4/8) bytes in `.bss`.
- A memory image is the concatenation of items in source order, with no padding unless you request it.

**Causal edges**

- Little-endian storage makes `dd 0x12345678` appear as `78 56 34 12`, so `x/4xb` shows storage order and `x/xw` shows the reassembled value.
- `.bss` is a size record, so it adds no file bytes. The loader zero-fills it, so its contents start as zeros.
- Mode-independence: the data bytes are the same for x86-32 and x86-64. Only the syscall plumbing in `.text` differs (`int 0x80` with `EAX/EBX/ECX/EDX` versus `syscall` with `RAX/RDI/RSI/RDX`).

**Boundary conditions**

- Reserve counts are in units, not bytes: `resd 4` is 16 bytes.
- Separate `db` items are never reversed. Only bytes *within* one multi-byte number are.
- `.bss` accepts no initial values. Use `.data` for nonzero starting contents.
- A value too big for its directive is truncated, with a warning from NASM.
- Row breaks in `x/…xb` output can split a multi-byte value, so read by offsets.
- A `write` sends raw bytes, so a `.bss` buffer appears in `od` as `00` bytes, not as printable text.
- AT&T lens: `.byte/.word/.long/.quad`, `.asciz` (NUL added) versus `.ascii` (no NUL), `.fill`, and `.skip`/`.space`/`.lcomm`.
- Windows: the same directives and bytes apply in `win64` objects, but there is no direct `write` syscall to rely on.

The next unit (ch02.it02) shows how instructions read and write these bytes: memory operands, operand sizes, and the load/store discipline.
