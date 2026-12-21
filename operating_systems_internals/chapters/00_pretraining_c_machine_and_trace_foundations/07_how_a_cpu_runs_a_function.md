## How a CPU Runs a Function

### Advance Organizer

Later units on scheduling, synchronisation and memory faults all depend on one question: **while code is executing, where exactly is its information?** An operating system can pause a computation and resume it correctly only if it knows what must be kept safe. A concurrency bug makes sense only if you know which values another part of the machine can touch.

**Two refreshers**

- **Writing functions:** a call passes *copies* of argument values into parameters, the function body computes, and `return` sends a value back to the caller.
- **Memory and pointers:** memory is a large array of bytes, each with an address, and `*p` means "the contents at the address stored in `p`".

**Terms you need first**

- The **CPU** (processor) is the chip part that carries out work.
- A **machine instruction** is one tiny command the CPU understands, such as "copy this value" or "add these two". The compiler turns your C into these.
- A **caller** is the function making a call, and the **callee** is the function being called.

**Default machine for this unit:** 64-bit x86 (called x86-64) with the rules Linux uses. A `long` is 8 bytes here. The machine instructions are hand-written for teaching, so your compiler's output will differ.

---

### Entry Prediction

> [!question] Commit before reading on
>
> 
>
```c
long twice(long n)            { return n + n; }
long combine(long a, long b)  { return a + twice(b); }
```
>
> The program calls `combine(3, 4)`. Pause in the middle of `twice`, and write down your answers.
>
> 1. Does `twice` get its own fresh set of the CPU's fast storage slots?
> 2. Where is `a = 3` while `twice` works?
> 3. Must `n` be stored somewhere in memory?

> [!check]- Answer & Why
>
> 1. **No.** One core has one set of these slots (registers), and every function takes turns using them.
> 2. **Somewhere `twice` will not overwrite it.** In the version traced below, `combine` copies it into memory before the call.
> 3. **No.** `n` can stay in a register from start to finish.
>
> If you guessed differently, keep your guess in mind. The trace below lets you check it line by line.

---

### Intuition to Formalism (Concreteness Fading)

#### Step A: The concrete problem

To compute `combine(3, 4)` by hand, you would note "I still owe an addition of 3", go work out `twice(4) = 8`, then come back and compute `3 + 8 = 11`.

The CPU must remember the same two things:

- **The unfinished value** (the 3).
- **The place to come back to** (the addition inside `combine`).

#### Step B: The parts of the machine

A **register** is a named storage slot inside the CPU itself. There are only a few, and each general-purpose one here holds 8 bytes. They are not part of the memory array, so a register has **no address**.

| Register | Role in this unit |
| --- | --- |
| `rip` | **Program counter** (instruction pointer): the address of the next instruction |
| `rsp` | **Stack pointer**: the address of the top of the stack |
| `rdi`, `rsi` | Carry the first and second arguments |
| `rax` | Carries the return value |
| `rcx` | A spare slot for temporary work |

The **stack** is an ordinary region of memory used in "last in, first out" order. Your linked-list queue was the opposite: first in, first out. On x86-64 the stack **grows toward lower addresses**, so adding an item makes `rsp` *smaller*.

Which register carries what is an agreement between compiled functions, called the **calling convention**. The behaviour of `rip`, `rsp`, `call` and `ret` is built into the hardware.

#### Step C: Four instructions that move the stack

In these instructions, `[rsp]` means "the 8 bytes of memory at the address held in `rsp`", much like `*p` in C.

| Instruction | What the CPU does, in order |
| --- | --- |
| `push X` | `rsp = rsp - 8`, then `[rsp] = X` |
| `pop X` | `X = [rsp]`, then `rsp = rsp + 8` |
| `call F` | push the address of the instruction *after* the call, then `rip = F` |
| `ret` | pop the top of the stack into `rip` |

The address pushed by `call` is the **return address**. It is how the CPU knows where to come back to.

#### Step D: Worked example

Here is `combine(3, 4)` as machine instructions. The number on the left is the address where each instruction sits in memory. Instructions have different lengths, so the gaps vary.

```text
combine:                    ; a arrives in rdi, b in rsi
0x2000  push rdi            ; save a
0x2001  mov  rdi, rsi       ; copy rsi into rdi (argument n = b)
0x2004  call twice
0x2009  pop  rcx            ; get a back, into rcx
0x200a  add  rax, rcx       ; rax = rax + rcx
0x200d  ret

twice:                      ; n arrives in rdi
0x3000  mov  rax, rdi       ; rax = n
0x3003  add  rax, rdi       ; rax = n + n
0x3006  ret
```

**Starting state.** Some caller has just executed `call combine`, so its return address (`0x1005`) is on top of the stack. The addresses are small made-up numbers to keep them readable.

Each row shows the state **after** the instruction. `rsi` stays 4 throughout, and `?` means "some leftover value we do not care about".

| Step | Instruction | `rip` | `rsp` | `rdi` | `rax` | `rcx` |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | (entry) | `0x2000` | `0x7ff8` | 3 | ? | ? |
| 1 | `push rdi` | `0x2001` | `0x7ff0` | 3 | ? | ? |
| 2 | `mov rdi, rsi` | `0x2004` | `0x7ff0` | 4 | ? | ? |
| 3 | `call twice` | `0x3000` | `0x7fe8` | 4 | ? | ? |
| 4 | `mov rax, rdi` | `0x3003` | `0x7fe8` | 4 | 4 | ? |
| 5 | `add rax, rdi` | `0x3006` | `0x7fe8` | 4 | 8 | ? |
| 6 | `ret` | `0x2009` | `0x7ff0` | 4 | 8 | ? |
| 7 | `pop rcx` | `0x200a` | `0x7ff8` | 4 | 8 | 3 |
| 8 | `add rax, rcx` | `0x200d` | `0x7ff8` | 4 | **11** | 3 |
| 9 | `ret` | `0x1005` | `0x8000` | 4 | **11** | 3 |

**Why each step happens**

1. `combine` needs `a` after the call, but is about to reuse `rdi`. It saves 3 on the stack.
2. The convention says the first argument travels in `rdi`, so `b` is copied there.
3. `call` pushes `0x2009`, the address of the `pop`, then jumps to `twice`.
4. and 5. `twice` builds its result in `rax`, where the caller expects to find it.
5. `ret` pops `0x2009` into `rip`, so `combine` continues where it left off.
6. The saved 3 is now on top of the stack, so `pop` retrieves it.
7. The unfinished addition is completed.
8. `combine` returns to *its* caller with the answer in `rax`.

#### Step E: The stack as a picture

| Address | At entry | After step 1 | After step 3 | After step 6 |
| --- | --- | --- | --- | --- |
| `0x7ff8` | `0x1005` ← `rsp` | `0x1005` | `0x1005` | `0x1005` |
| `0x7ff0` | unused | 3 ← `rsp` | 3 | 3 ← `rsp` |
| `0x7fe8` | unused | unused | `0x2009` ← `rsp` | old `0x2009`, now free |

A **stack frame** is the part of the stack belonging to one unfinished call. In this unit we count it as the return address plus whatever that function places below it.

- `combine`'s frame holds `0x1005` and the saved 3.
- `twice`'s frame holds only `0x2009`.

Popping does not erase anything. It only moves `rsp`, so old bytes linger until something overwrites them.

Here is the whole machine just after step 4:

```mermaid
flowchart LR
  subgraph CORE["Inside the CPU: registers"]
    IP["rip = 0x3003"]
    SP["rsp = 0x7fe8"]
    DATA["rdi = 4, rax = 4"]
  end
  subgraph MEM["Memory"]
    CODE["Instruction at 0x3003: add rax, rdi"]
    subgraph STACK["Stack"]
      A["0x7ff8: 0x1005, return into the caller of combine"]
      B["0x7ff0: 3, saved a"]
      C["0x7fe8: 0x2009, return into combine"]
      A --- B --- C
    end
  end
  IP -->|"next instruction"| CODE
  SP -->|"top of stack"| C
```

#### Step F: The abstract rules

1. A core has **one** set of registers, shared in turn by all the functions it executes.
2. `rip` selects the next instruction, and `rsp` marks the top of the stack.
3. Each `call` pushes one return address, and the matching `ret` pops it. So at the moment of `ret`, `rsp` must be back where it was on entry.
4. A value needed after a call must be kept where the callee is guaranteed not to destroy it.

On rule 4: the convention lets a callee freely overwrite some registers (including `rax`, `rcx`, `rdi` and `rsi`). Others (such as `rbx`) it must restore before returning. A caller can therefore protect a value in its own frame or in a register of the second kind.

#### Faded example: you fill the gaps

> [!question] Complete steps 2, 5 and 6
>
> 
>
```c
long inc(long n) { return n + 1; }
long f(long a)   { return inc(a) + a; }
```
>
> 
>
```text
f:                              inc:
0x4000  push rdi                0x5000  mov rax, rdi
0x4001  call inc                0x5003  add rax, 1
0x4006  pop  rcx                0x5007  ret
0x4007  add  rax, rcx
0x400a  ret
```
>
> At entry: `rdi = 6`, `rsp = 0x6ff8`, and `[0x6ff8] = 0x1234`.
>
| Step | Instruction | `rip` after | `rsp` after | Other change |
| --- | --- | --- | --- | --- |
| 1 | `push rdi` | `0x4001` | `0x6ff0` | `[0x6ff0] = 6` |
| 2 | `call inc` | ___ | ___ | ___ |
| 3 | `mov rax, rdi` | `0x5003` | (same) | `rax = 6` |
| 4 | `add rax, 1` | `0x5007` | (same) | `rax = 7` |
| 5 | `ret` | ___ | ___ | none |
| 6 | `pop rcx` | `0x4007` | ___ | ___ |
>
> Then give the final value returned by `f(6)`.

> [!check]- Answer & Why
>
> - **Step 2:** `rip = 0x5000`, `rsp = 0x6fe8`, `[0x6fe8] = 0x4006`. The pushed address is the instruction *after* the call, not the call itself. Otherwise returning would repeat the call forever.
> - **Step 5:** `rip = 0x4006`, `rsp = 0x6ff0`. `ret` consumes the return address and exposes the saved 6 again.
> - **Step 6:** `rsp = 0x6ff8`, `rcx = 6`. `pop` reads first, then moves `rsp` up.
> - **Result:** `7 + 6 = 13`. Then `ret` takes `0x1234` from the stack, leaving `rsp = 0x7000`.

---

### First-Principles Mechanism & Misconceptions

#### Why a stack fits function calls

The most recently started call is always the first to finish. `twice` must end before `combine` can continue. "Last started, first finished" is exactly "last in, first out", so one moving pointer is enough to manage the storage.

This also explains why each *unfinished call*, not each function name, gets its own frame.

#### Misconception 1: "Each function has its own private registers"

**Predict.** Suppose `combine` keeps `a` in `rcx` instead of saving it on the stack. Suppose also that `twice` happens to use `rcx` for its own work.

> [!question] What does `combine(3, 4)` return now?
>
> 
>
```text
combine:                        twice:
    mov  rcx, rdi   ; keep a        mov rcx, rdi   ; scratch copy of n
    mov  rdi, rsi                   mov rax, rcx
    call twice                      add rax, rcx
    add  rax, rcx                   ret
    ret
```

> [!check]- Answer & Why  
> **Refute:** it returns **12**, not 11. `combine` put 3 in `rcx`, then `twice` wrote 4 into the *same* `rcx`. The final addition is `8 + 4`. With private registers, the 3 would have survived.
>
> **Repair:** there is one `rcx` per core. It seems private only when compilers follow the convention and save what must survive. The hardware does not save ordinary registers for you on `call`.

#### Misconception 2: "Local variables always live in memory"

**Predict.** In the worked example, at which address was `n` stored?

**Refute.** At none. `n` arrived in `rdi`, the result was built in `rax`, and `twice` wrote no data to memory. The only memory in its frame was the return address placed there by `call`.

**Repair.** A local variable is a promise about your program's behaviour, not a reserved memory slot. The compiler chooses where the value lives. It typically needs memory when:

- its address is needed (`&x`), because a register has no address;
- it must survive a call and no preserved register is used for it;
- there are too many live values, or the object is too large, such as a big array.

#### Several cores, one memory

A **core** is an independent instruction-executing unit inside the CPU chip. Modern chips usually have several. Each core has **its own complete set of registers**, including its own `rip` and `rsp`. All cores read and write **the same memory**.

So "one set of registers" means one set *per core*. Two cores can execute the same function at the same time, each at a different instruction.

```mermaid
flowchart TB
  C0["Core 0: own rip, rsp, rax"]
  C1["Core 1: own rip, rsp, rax"]
  subgraph MEM["One shared memory"]
    CODE["Instructions of bump"]
    S0["Stack region used by Core 0"]
    S1["Stack region used by Core 1"]
    G["Global variable: counter"]
  end
  C0 -->|"rsp"| S0
  C1 -->|"rsp"| S1
  C0 -->|"rip"| CODE
  C1 -->|"rip"| CODE
  C0 <-->|"load and store"| G
  C1 <-->|"load and store"| G
```

The two stacks are separate only because the two stack pointers point to different regions (how that is arranged comes later). The hardware does not make a stack private just because it is a stack.

#### Worked trace: two cores, one counter

Both cores call `bump` once. The global `counter` starts at 7.

```text
bump:
    mov rax, [counter]    ; load: memory -> register
    add rax, 1            ; change the register only
    mov [counter], rax    ; store: register -> memory
    ret
```

The cores are not automatically coordinated. This is one possible order:

| Order | Core 0 | Core 1 | Core 0 `rax` | Core 1 `rax` | `counter` |
| --- | --- | --- | --- | --- | --- |
| 1 | load |  | 7 | ? | 7 |
| 2 |  | load | 7 | 7 | 7 |
| 3 | add |  | 8 | 7 | 7 |
| 4 |  | add | 8 | 8 | 7 |
| 5 | store |  | 8 | 8 | 8 |
| 6 |  | store | 8 | 8 | **8** |

Two additions happened, but the counter rose by one. Each core worked on a private register copy, and the second store replaced the first with the same number.

> [!question] Change the order  
> What is the final value if Core 1 does its load only after Core 0's store?

> [!check]- Answer & Why  
> **9.** Core 1 loads 8, the value Core 0 already wrote, then stores 9. The same instructions give a different result depending on their order across cores. Later units give you tools to force a safe order.

#### Where this model breaks

- **Inlining.** An optimising compiler may copy the body of `twice` into `combine`. Then there is no `call`, no return address and no frame for `twice`.
- **Register-only locals.** A local may never appear in memory, or may disappear entirely after the compiler simplifies the arithmetic.
- **Below `rsp`.** "Below `rsp` is free" is a simplification. Under the Linux rules, a function that calls nothing may use up to 128 bytes there without moving `rsp`.
- **Single instructions.** Writing `add [counter], 1` as one instruction does not by itself make it safe across cores. It still has to read and then write memory.
- **Visibility between cores.** Real hardware can delay when one core's write becomes visible to another. The table above is a simplified picture.
- **Other machines.** Other processor families and operating systems use different register names and conventions.

---

### Contrasting Cases

#### Case 1: A local that can stay in a register

```c
long square(long n) { long r = n * n; return r; }
```

A compiler can compute `r` directly in `rax`. No data needs a memory slot.

#### Case 2: A local that needs an address

```c
void set_to_five(long *p) { *p = 5; }
long demo(void) { long x = 0; set_to_five(&x); return x; }
```

```text
demo:                                   set_to_five:
    sub  rsp, 8      ; reserve room for x     mov qword [rdi], 5   ; *p = 5
    mov  qword [rsp], 0  ; x = 0              ret
    mov  rdi, rsp    ; argument is &x
    call set_to_five
    mov  rax, [rsp]  ; read x back
    add  rsp, 8      ; release the room
    ret
```

Here `qword` means "8 bytes". If `rsp` is `0x5ff0` after the `sub`, then `&x` is `0x5ff0`, and that number travels in `rdi`. The callee changes the caller's frame through the pointer.

#### Non-example: a call in C, but no call in the machine

An optimising compiler may turn all of `combine` (with `twice` inlined) into something like this:

```text
combine:
    lea rax, [rdi + rsi*2]   ; here lea just does arithmetic: rax = a + 2*b
    ret
```

The answer is still 11, but `twice` never gets a frame. Reading C source alone does not tell you what is on the stack.

|  | Case 1 | Case 2 | Inlined non-example |
| --- | --- | --- | --- |
| Local or parameter needs memory? | No | Yes, `x` | No |
| Why | Value only | Address is passed on | Arithmetic done in registers |
| Separate frame for the inner function? | (no inner call) | Yes | No |

---

### Exit Check (Unassisted Production)

Answer each on paper before opening its key.

> [!question] 1. Mechanism recall  
> A 5-byte `call 0x9000` sits at address `0x7100`, and `rsp = 0x3ff0`.
>
> 1. List every change the `call` makes.
> 2. List every change made by the matching `ret`.
> 3. What goes wrong if the callee does one extra `push` and no `pop` before `ret`?

> [!check]- Answer & Why
>
> 1. `rsp` becomes `0x3fe8`, `[0x3fe8]` becomes `0x7105` (`0x7100 + 5`), and `rip` becomes `0x9000`.
> 2. `rip` becomes `0x7105` and `rsp` returns to `0x3ff0`.
> 3. `ret` takes whatever is on top and treats it as a return address. It would jump to the pushed *data value*, because `ret` cannot tell data from addresses. The program would likely crash or behave wildly.

> [!question] 2. Discrimination  
> Core 0 and Core 1 are both executing. Which of these can Core 1 directly read or change?
>
> - (a) A value held only in Core 0's `rax`
> - (b) A global variable
> - (c) A local of Core 0's function that exists only in a register
> - (d) A local on Core 0's stack whose address was stored in a global pointer, while that function is still unfinished

> [!check]- Answer & Why  
> **(b) and (d).** The test is whether the value is in shared memory *and* Core 1 can obtain its address.
>
> - (a) and (c) are in Core 0's registers, which have no address and belong to that core alone.
> - (b) is ordinary shared memory.
> - (d) is also ordinary memory. Being on "Core 0's stack" gives no hardware protection once the address is known.

> [!question] 3. Novel transfer: read a stack dump
>
> 
>
```c
long sum(long n) { if (n == 0) return 0; return n + sum(n - 1); }
```
>
> In the compiled form, a call with `n > 0` does `push rdi`, then `call sum`. After that call returns (at `0x6010`), it does `pop rcx`, `add rax, rcx`, `ret`. A call with `n == 0` sets `rax = 0` and does `ret`.
>
> You pause with `rip = 0x6000` (the first instruction of `sum`), `rdi = 0`, `rsp = 0x8fc8`:
>
| Address | Contents |
| --- | --- |
| `0x8fc8` | `0x6010` |
| `0x8fd0` | 1 |
| `0x8fd8` | `0x6010` |
| `0x8fe0` | 2 |
| `0x8fe8` | `0x6010` |
| `0x8ff0` | 3 |
| `0x8ff8` | `0x1005` |
>
> 1. How many calls to `sum` are unfinished, and what was the first argument?
> 2. Why does the same return address appear three times?
> 3. Give each value returned, the final `rip` and the final `rsp`.

> [!check]- Answer & Why
>
> 1. **Four** calls: `sum(3)`, `sum(2)`, `sum(1)` and the just-entered `sum(0)`. The first argument was 3, the oldest saved value, at the highest address.
> 2. All three recursive calls come from the **same call instruction**, so they return to the same place. They are still different frames, each with its own saved `n`.
> 3. `sum(0)` returns 0, `sum(1)` returns `0 + 1 = 1`, `sum(2)` returns `1 + 2 = 3`, and `sum(3)` returns `3 + 3 = 6`. The last `ret` sets `rip = 0x1005` and leaves `rsp = 0x9000`.

> [!question] 4. Spiral link: pointers and pass-by-value
>
> 
>
```c
long *make(void) { long x = 42; return &x; }
void reset(long n) { n = 0; }
```
>
> 1. Why is using the pointer from `make` a bug, even if it sometimes appears to give 42?
> 2. Using registers or frames, why does `reset(a)` leave the caller's `a` unchanged?

> [!check]- Answer & Why
>
> 1. `x` stops existing when `make` returns, and its slot becomes free stack space. A later call may overwrite it with a return address or saved value. Old bytes can linger, which is why it may *seem* to work. C calls this undefined behaviour (the language promises nothing), and a compiler may warn you or even return a null pointer.
> 2. The callee receives a **copy** of the value, here in `rdi`. Setting that copy to 0 does not touch wherever the caller keeps `a`. To change the caller's variable, pass its address, as `set_to_five` does.

---

### Retention Anchors

**Primitives**

- **Register:** a small, named slot inside a core, with no memory address.
- **`rip`:** where the next instruction is.
- **`rsp`:** where the top of the stack is.
- **Return address:** where to continue after `ret`.
- **Stack frame:** the stack storage of one unfinished call.
- **Core:** its own registers, shared memory.

**Causal edges**

- `call` → pushes the return address → jumps to the callee.
- `ret` → pops into `rip` → the caller resumes.
- Registers are reused → values needed later must be preserved.
- Address needed (`&x`) → the value needs a place in memory.
- Private register copies + shared memory + no coordination → updates can be lost.

**Refuted misconceptions**

- ~~Each function has private registers.~~ Each *core* has one set, and functions share it by convention.
- ~~Locals always live in memory.~~ Many live only in registers or are optimised away.

**One-line self-test:** for any value, ask "Is it in a register of one core, or at an address in shared memory?"
