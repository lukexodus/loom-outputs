## Chapter 5 Synthesis: The Stack & Procedure Mechanics

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
  A["PUSH / POP<br/>SP moves by W, slot arithmetic"] -->|"one stack, plain memory slots"| B["CALL / RET<br/>return address stored in a slot"]
  A -->|"net SP change = W x (pushes - pops)"| C["Frames<br/>prologue, locals below, epilogue"]
  B -->|"RET trusts SP, so SP must be balanced"| C
  D["Initial process stack<br/>argc, argv, envp at _start"] -->|"no CALL reached _start, so no return address"| E["End with the exit syscall, not RET"]
  D -->|"a CALL or PUSH shifts every offset by W"| B
  B -->|"callee shares the one register file"| F["Clobbers and contracts<br/>caller-saved vs callee-saved"]
  F -->|"save with PUSH, restore in reverse order"| A
  C -->|"values needed after a call live in the frame"| G["Lab: nested and recursive routines<br/>contract card, audit every RET"]
  F -->|"contract card: preserved vs clobbered"| G
  C -->|"a bad write into the frame can reach the return slot"| H["Failure at or after RET"]
  B --> H
  G -->|"those contracts were invented by you"| I["Next: contracts other compilers follow (ch06)"]
```

Read the map from top to bottom. The stack is just memory with a moving pointer (PUSH/POP). `CALL` and `RET` store and trust a return address in that memory. Frames organize the space below that address. Contracts decide who protects shared registers. The initial stack is the special case where nothing called you.

### Side-by-Side Discrimination Table

| Pair | Choose the first when… | Choose the second when… | Failure mode if confused |
| --- | --- | --- | --- |
| `mov eax, [esp+k]` vs `pop eax` | You want to **read** a slot without changing `SP` (address = `SP + k`). | You want to **take** the top item and shrink the stack (load, then add). | Using `pop` to peek leaves `SP` off by `W`, so `ret` later pops the wrong slot. |
| `call` vs `jmp` | The target must come back to the next instruction (stores the return address, then jumps). | You never want to return. | `jmp` into a routine that ends in `ret` pops whatever sits on top of the stack. |
| `ret` vs exit syscall | You were entered by a `call`, so `[SP]` is a return address. | You were entered by the kernel at `_start`. | `ret` at `_start` pops `argc` into `EIP`/`RIP` and faults. |
| `mov reg, [ebp-k]` vs `lea reg, [ebp-k]` | You need the local's **value**. | You need the local's **address**, such as a buffer passed to a syscall. | `mov` hands the syscall a data value as if it were a pointer. |
| `[ebp-k]` vs `[ebp+4]` (`[rbp+8]` on x86-64) | Negative offsets are this frame's locals. | The return address sits just above the saved frame pointer. | Putting locals at positive offsets overwrites the saved `ebp` and return address. |
| Stack at `_start` vs stack at routine entry | At `_start`, `[SP]` = `argc`, and `argv[i]` is at `[rsp+8+8*i]`. | After a `call`, `[SP]` = return address, so `argc` is one slot higher. | Reading `argc` from `[rsp]` after a `call` returns an address instead. |
| Caller-saved vs callee-saved | The callee may change the register, so the **caller** saves it around the `CALL`. | The callee must return it unchanged, so the **callee** saves it at entry and restores it before `RET`. | Nobody saves: silent clobber. Both save: wasted work. |
| Value kept in a register vs in the frame | The value is consumed before any `call` or syscall. | The value is needed after a `call`, a recursive call, or a syscall. | A recursive call overwrites the register and the result is wrong. |
| x86-32 slot vs x86-64 slot | `W = 4`, `push eax`, `x/wx $esp`, `[ebp+4]`. | `W = 8`, `push rax`, `x/gx $rsp`, `[rbp+8]`. | `push eax` is invalid in 64-bit mode. A 4-byte dump of 8-byte slots shows half-addresses. |
| "Balanced" vs "correct" | `SP` at `ret` equals `SP` at entry. | The right registers also hold the right values. | A routine can be balanced yet swap or clobber a preserved register, and `EAX` can be right while `ret` pops garbage. |

AT&T spellings (`pushl`, `pushq`, `4(%esp)`) follow the same slot arithmetic.

### Interleaved Practice Set

> [!question]  
> **Problem 1: Trace a whole routine (PUSH/POP + CALL/RET + frames).**  
> x86-32. Just after a `call` enters routine `f`, `ESP = 0x1000`. The routine runs:
>
> 
>
```
push ebp
mov  ebp, esp
sub  esp, 8
push ebx
; ... body ...
pop  ebx
mov  esp, ebp
pop  ebp
ret
```
>
> (a) Give `ESP` after each of the four prologue instructions. (b) Which addresses hold the return address, the saved `ebp`, the two 4-byte locals, and the saved `ebx`? (c) Give `ESP` after each epilogue instruction and after `ret`.

> [!check]- Answer & Why  
> **(a)** `push ebp` → `0xFFC`. `mov ebp, esp` → `ESP` stays `0xFFC` and `EBP = 0xFFC`. `sub esp, 8` → `0xFF4`. `push ebx` → `0xFF0`.
>
> **(b)** Using `EBP = 0xFFC`:
>
| Address | Contents | Expression |
| --- | --- | --- |
| `0x1000` | return address | `[ebp+4]` |
| `0xFFC` | saved `ebp` | `[ebp]` |
| `0xFF8` | local 1 | `[ebp-4]` |
| `0xFF4` | local 2 | `[ebp-8]` |
| `0xFF0` | saved `ebx` | `[ebp-12]` |
>
> **(c)** `pop ebx` → `0xFF4`. `mov esp, ebp` → `0xFFC`. `pop ebp` → `0x1000`. `ret` → `0x1004`.
>
> **Why:** Each push subtracts 4 before storing and each pop loads before adding 4. Locals sit at negative offsets from `ebp`, and the return address is at `[ebp+4]`. Just before `ret`, `ESP` is back at its entry value (`0x1000`), so `ret` finds the return address, and afterward `ESP = entry + 4`. Net change from the pushes and pops alone is `4 × (2 − 2) = 0`, plus the 8 bytes released by `mov esp, ebp`.

> [!question]  
> **Problem 2: The first instruction of a program (initial stack + CALL + slot width).**  
> x86-64 Linux, program started as `./tool ab "" c`. Let `S` be `RSP` at the first instruction of `_start`. (a) What is `argc`, and at which address is the pointer to `"c"`? (b) Which slot holds the pointer for `""`, and why can't a loop that stops at the first empty string find `"c"`? (c) `_start` immediately executes `call print_args`. Inside `print_args`, at its first instruction, where is `argc`? (d) What happens if `_start` ends with `ret`? (e) Give one GDB command to dump the first 6 slots.

> [!check]- Answer & Why  
> **(a)** `argc = 4` (`tool`, `ab`, `""`, `c`). The pointer to `"c"` is `argv[3]` at `S + 8 + 8*3 = S + 32`.
>
> **(b)** `argv[2]` at `S + 24` holds a **non-NULL** pointer to a string that is just `"\0"`. An empty argument is not the end of the array. Only the NULL slot at `S + 40` is. Stopping at the empty string would skip `"c"`. Stop on NULL, or count `argc` slots.
>
> **(c)** The `call` pushed an 8-byte return address, so `[rsp]` is now that address and `argc` is at `[rsp+8]`. Every offset shifts by `W = 8`.
>
> **(d)** No `CALL` reached `_start`, so there is no return address. `ret` pops `argc` (the value 4) into `RIP` and faults. The program must end with the exit syscall.
>
> **(e)** `x/6gx $rsp`. The `g` size matches the 8-byte slots. The first value printed is the lowest address, which is the top of the stack.
>
> **Why:** The layout is exact only at the first instruction, and `CALL`, `PUSH`, or `sub rsp` before you read it shifts the offsets.

> [!question]  
> **Problem 3: Silent swap (clobbers + LIFO + balance).**  
> A routine's contract card says: *preserves `EBX` and `ESI`, result in `EAX`*. On entry `EBX = 0xAAAA` and `ESI = 0xBBBB`. The routine does:
>
> 
>
```
push ebx
push esi
; ... body that changes ebx and esi ...
pop  ebx
pop  esi
ret
```
>
> (a) Is the stack balanced at `ret`? Does `ret` work? (b) What do `EBX` and `ESI` hold when the caller resumes? (c) Fix it. (d) Who saved these registers, caller or callee, and is it the right party under this contract?

> [!check]- Answer & Why  
> **(a)** Yes, balanced: 8 bytes pushed, 8 popped, so net `SP` change is 0. `ret` finds the return address and works normally.
>
> **(b)** `pop ebx` takes the most recent push, which was `ESI`'s value, so `EBX = 0xBBBB`. Then `pop esi` gets the older value, so `ESI = 0xAAAA`. The caller's values are silently swapped.
>
> **(c)** Restore in reverse order: `pop esi` first, then `pop ebx`.
>
> **(d)** The callee saved them, which is right because the contract makes them callee-saved. The routine must return them unchanged. Exactly one party should save each live register.
>
> **Why:** `pop` has no address operand, so it can only return the latest push. That forces reverse-order (LIFO) restores. "Balanced" does not mean "correct": a shared register file can be corrupted while the stack looks perfect.

> [!question]  
> **Problem 4: Recursion and the base case (frames + clobbers + audit every RET).**  
> x86-32. `sum(n)` takes `n` in `EAX` (no stack arguments). Each activation uses `push ebp / mov ebp, esp / sub esp, 4`. The 4-byte local holds `n` across the recursive call, because `EAX` is overwritten. Before the first `call sum` from the caller, `ESP = 0x2000`. (a) How many bytes does one activation consume, counting the return address? (b) For `sum(5)`, which stops at `n = 0`, how many activations exist at the deepest point, how many bytes of stack are used, and what is `ESP` there (after the `sub`)? (c) The author's base-case path is `cmp eax, 0 / jne recurse / ret`, placed after the prologue and skipping the epilogue, with `EAX = 0` already set. The answer is correct, so is the stack fine? (d) Why store `n` in the frame rather than in `ECX`?

> [!check]- Answer & Why  
> **(a)** 4 (return address) + 4 (saved `ebp`) + 4 (local) = **12 bytes**.
>
> **(b)** Activations are `n = 5, 4, 3, 2, 1, 0`, so **6**. Depth is `6 × 12 = 72` bytes (`0x48`). Deepest `ESP = 0x2000 − 0x48 = 0x1FB8`.
>
> **(c)** No. After the prologue, `ESP` points at the local slot, not at the return address. `ret` pops that slot's stale contents into `EIP`, and those bytes could be an old return address from an earlier call, so it may jump somewhere wrong and keep running. `EAX` can be right while `ret` pops garbage. The base-case path needs the same epilogue as every other exit.
>
> **(d)** The recursive `call` runs the same code, which freely overwrites registers. Only a frame slot is private to each activation, because each activation has its own frame.
>
> **Why:** Recursion is a plain `call` to your own label, so depth is activations × frame size, counted along the longest chain. Auditing every `RET` means checking that `ESP` equals its entry value on *every* exit path.

### Novel Transfer Challenge

> [!question]  
> **A "echo-16" routine (never seen before).**  
> An x86-64 Linux author writes `_start` as `call echo16` followed by an exit syscall. Inside `echo16`:
>
> 
>
```
push rbp
mov  rbp, rsp
sub  rsp, 16            ; 16-byte buffer at [rbp-16]
xor  ecx, ecx           ; ecx = running count of bytes handled
lea  rsi, [rbp-16]      ; buffer address
mov  edx, 32            ; read up to 32 bytes
xor  edi, edi           ; fd 0
xor  eax, eax           ; syscall number 0 = read
syscall
; ... uses ecx here, expecting the count it set before the syscall ...
mov  rsp, rbp
pop  rbp
ret
```
>
> (a) Draw the frame with offsets from `rbp`. (b) A user sends exactly 32 bytes of input. Which input bytes (counting from 0) overwrite the saved `rbp`, and which overwrite the return address? (c) If all 32 bytes are the letter `A`, what happens at `ret`? (d) If bytes 24–31 instead encode, in little-endian order, the address `0x0000000000401020`, which happens to be a valid instruction in this program, what happens, and what does that tell you about "no crash"? (e) Name a second, unrelated bug in the listing. (f) Give two distinct fixes for the overflow.

> [!check]- Answer & Why  
> **(a)** From high to low addresses:
>
| Address | Contents | Expression |
| --- | --- | --- |
| `rbp+8` | return address (8 bytes) | `[rbp+8]` |
| `rbp+0` | saved `rbp` (8 bytes) | `[rbp]` |
| `rbp-8` to `rbp-1` | upper half of the buffer |  |
| `rbp-16` to `rbp-9` | lower half of the buffer | `[rbp-16]` is the buffer start |
>
> `rsp = rbp − 16`, so the buffer fills the reserved space exactly.
>
> **(b)** The buffer starts at `rbp−16`, which is input byte 0. Bytes 0–15 fill the buffer. **Bytes 16–23** land on the saved `rbp` (`rbp+0` to `rbp+7`). **Bytes 24–31** land on the return address (`rbp+8` to `rbp+15`). `read` copies bytes upward from the lower address, so the overflow runs toward higher addresses, into the frame's older contents.
>
> **(c)** `pop rbp` loads `0x4141414141414141`. Then `ret` loads that same value into `RIP`. It is not a valid code address, so the CPU faults at or right after `ret` (a segmentation fault). The slot to inspect is the return-address slot, `[rbp+8]`.
>
> **(d)** The bytes in order are `20 10 40 00 00 00 00 00`, since the lowest byte comes first. `ret` loads `0x401020` into `RIP`, and execution continues there with no crash. The stack is balanced and `ret` "worked", but control went to the wrong place. A bad `ret` does not always crash; a wrong-but-valid address runs on silently.
>
> **(e)** `syscall` clobbers `RCX` and `R11`, so the count in `ecx` is destroyed before the code that expects it. Under a contract that doesn't preserve `RCX` across a syscall, a value needed afterward must be kept in the frame (or saved and restored), not in `RCX`. Also, `read` returns its byte count in `RAX`, which the code never saves.
>
> **(f)** Either of these works:
>
> - Make `edx` match the buffer size (`mov edx, 16`).
> - Reserve a larger buffer (`sub rsp, 32` and keep `lea rsi, [rbp-32]`).
>
> **Why:** This combines four units. Frame layout puts locals below the saved `rbp` and return address (frames). `ret` trusts whatever is in that slot (CALL/RET). Slot width 8 sets the byte counts (PUSH/POP), and the `RCX` clobber is a contract violation (preservation contracts). A routine can have a perfectly balanced `SP` and still be wrong if a write reaches the return slot or a shared register is overwritten.
