## Writing Functions

### Advance Organizer

**Goal:** Write a program made of several functions without help, then predict exactly what the calling code sees after each call.

**What you already have (ch00.it02):** You can start from a blank file and write a complete C program with `main`, typed variables, `printf`, and the compile-run cycle.

**Defaults used in this unit:** Every example uses `int` values and compiles with `gcc -Wall -o prog prog.c`, so warnings are switched on.

**When this procedure applies:**

- You are writing a program with a piece of work you want to name, reuse, or test on its own.
- You are reading someone else's call, such as `add_fee(cost)`. Later traces from operating-system code will show calls as a name, argument values, and a returned value. This unit teaches you to read that notation.

**Vocabulary, defined once here:**

| Term | Plain meaning | Example |
| --- | --- | --- |
| expression | any piece of code that produces a value | `price + 5` |
| function | a named, reusable piece of work | `add_fee` |
| call | running a function by writing its name and parentheses | `add_fee(cost)` |
| caller / callee | the code making the call / the function being run | `main` / `add_fee` |
| parameter | a variable in the function's header that receives an input | `price` |
| argument | the value written inside the call's parentheses | `cost`, whose value is `100` |
| return value | the single value a call hands back | `105` |
| return type | the type written before the function's name; `void` means "hands nothing back" | `int` |
| local variable | a variable declared inside a function; only that function can see it | `total` inside `main` |

> [!question] Entry Prediction  
> Read this program and predict the **two lines** it prints. (`void` only means `bump` hands no value back.)
>
> 
>
```c
#include <stdio.h>

void bump(int n) {
    n = n + 1;
    printf("inside:  n=%d\n", n);
}

int main(void) {
    int n = 7;
    bump(n);
    printf("outside: n=%d\n", n);
    return 0;
}
```

> [!check]- Answer & Why
>
> 
>
```
inside:  n=8
outside: n=7
```
>
> The `n` in `bump` is a **different variable** that happens to share a name with the `n` in `main`. When `bump(n)` runs, a fresh parameter `n` is created and filled with a copy of the value `7`. The `n = n + 1` line changes only that copy.
>
> If you predicted `outside: n=8`, you treated the parameter as a second name for the caller's variable. It is a photocopy, not a nickname. The rest of the unit builds the precise model.

---

### Conceptual Why + Worked Example

#### Concrete: the photocopy clerk

You hand a clerk a **photocopy** of your form, which says `balance: 100`. The clerk crosses out `100`, writes `105` on the copy, and gives you back a sticky note that says `105`. Your original form still says `100`. To update the original, you must copy the number from the sticky note onto it yourself.

| Photocopy story | C |
| --- | --- |
| your original form | the caller's variable, `cost` |
| the photocopy | the parameter, `price` |
| the clerk's work on the copy | `price = price + 5` |
| the sticky note | the return value |
| you copying the note onto the form | assignment: `total = add_fee(cost)` |

This is why a function cannot silently damage the caller's variables. It can only change its own copies, and the only way to get a result out is to return it. That rule is called **pass-by-value**: the call passes the *value* of the argument, not the variable itself. It is also what lets you audit a large program one function at a time. You can know `cost` is untouched without reading the body of `add_fee`.

#### Representational: the same story as a diagram

```mermaid
graph LR
    subgraph MAIN["main (caller)"]
        A["cost = 100 (stays 100)"]
        D["total = 105 (assigned by main)"]
    end
    subgraph FEE["add_fee (callee)"]
        B["price = 100 (a copy)"]
        C["price = 105 (copy changed)"]
    end
    A -->|"call: copy the value 100"| B
    B -->|"price = price + 5"| C
    C -->|"return 105"| D
```

#### Abstract: the rule for tracing any call

1. **Evaluate the arguments.** In the caller, each argument expression becomes a plain value.
2. **Create the callee's variables.** Each parameter is a brand-new variable initialized with one of those values, in order. Every local variable the callee declares is also new.
3. **Run the body top to bottom.** `return expr;` evaluates `expr` and ends the call immediately, so later lines never run.
4. **Replace the call with its value.** The call expression in the caller now *is* the returned value, and you can use it anywhere a value fits.
5. **Throw the callee's variables away.** The caller's variables are exactly as before, unless the caller itself assigns the result.

#### Worked Example 1: one call, fully traced

```c
#include <stdio.h>

int add_fee(int price) {      // header: returns an int, takes one int named price
    price = price + 5;        // changes only this call's own copy
    return price;             // hands back the value of price and ends the call
}

int main(void) {
    int cost = 100;
    int total = add_fee(cost);    // copy of 100 goes in, 105 comes out
    printf("cost=%d total=%d\n", cost, total);
    return 0;
}
```

| # | Where | Event | `cost` | `price` | `total` | Why |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `main` | `int cost = 100;` | 100 | n/a | n/a | An ordinary variable is created. |
| 2 | call | Argument `cost` is evaluated, and `price` is created holding that value | 100 | 100 | n/a | Rule steps 1 and 2: `price` gets a copy of the value, not the variable. |
| 3 | `add_fee` | `price = price + 5;` | 100 | 105 | n/a | Only the copy changes. |
| 4 | `add_fee` | `return price;` | 100 | 105, then discarded | n/a | The call ends and its variables are thrown away. |
| 5 | `main` | The call becomes `105`, so `total = 105` | 100 | n/a | 105 | Only this assignment moves the result into the caller. |
| 6 | `main` | `printf(...)` | 100 | n/a | 105 | Prints `cost=100 total=105`. |

`cost` is 100 at every row. Only the assignment in row 5 gives the caller a new value.

#### Worked Example 2: splitting a task into functions

**Task:** Given a size in bytes, print it as whole KiB plus leftover bytes. You will use integer division and remainder, as in earlier units.

Instead of one long `main`, split the task so each function does **one job** and has a name that says what the job is:

```c
#include <stdio.h>

int whole_kib(int bytes) {
    return bytes / 1024;          // division throws away the remainder
}

int leftover_bytes(int bytes) {
    return bytes % 1024;          // % keeps only the remainder
}

void print_size(int bytes) {
    int kib  = whole_kib(bytes);
    int rest = leftover_bytes(bytes);
    printf("%d bytes = %d KiB + %d bytes\n", bytes, kib, rest);
}

int main(void) {
    print_size(5000);
    print_size(1023);
    return 0;
}
```

Output:

```
5000 bytes = 4 KiB + 904 bytes
1023 bytes = 0 KiB + 1023 bytes
```

Trace of `print_size(5000)`, in the order calls are made:

| # | Call | Made by | Parameter `bytes` holds | Returns |
| --- | --- | --- | --- | --- |
| 1 | `print_size(5000)` | `main` | 5000 | nothing (`void`) |
| 2 | `whole_kib(5000)` | `print_size` | 5000 (a copy) | 4, because $5000 \div 1024 = 4$ and $4 \times 1024 = 4096$ |
| 3 | `leftover_bytes(5000)` | `print_size` | 5000 (another copy) | 904, because $5000 - 4096 = 904$ |

**Why this split is good:**

- `main` now reads like an outline of the task.
- `whole_kib` can be checked alone with a known input.
- The name `bytes` appears as a parameter in three functions. Those are three separate variables, so there is no clash.

**Building rule (from the compile-run cycle):** Add one function at a time. Compile, fix any warnings, and run it on one input you can verify by hand before you write the next function. A bug is then always in the function you just added.

---

### Faded Example

A file is stored in fixed-size chunks called **blocks**. Given a file's size in bytes and a block size in bytes, how many blocks are needed? You can't use plain division, because it rounds *down*, and a partly filled block still takes a whole block.

**Step 1 (done for you): the rounding trick.** Write the size as $k \times s + r$, where $s$ is the block size and $0 \le r < s$. Adding $s - 1$ before dividing changes nothing when $r = 0$, and bumps the result up by exactly 1 when $r \ge 1$. Check with 4096 bytes and 1024-byte blocks: $(4096 + 1023) / 1024 = 5119 / 1024 = 4$ blocks, which is right.

> [!question] Faded Example: fill in the missing steps
>
> 
>
```c
#include <stdio.h>

int blocks_needed(int bytes, int block_size) {
    bytes = bytes + block_size - 1;    // line A
    return ________;                   // line B  <-- fill in
}

int main(void) {
    int file_size = 5000;
    int blocks = blocks_needed(file_size, 2048);
    printf("%d %d\n", file_size, blocks);
    return 0;
}
```
>
> 1. What expression goes in line B?
> 2. After line A runs, what does the parameter `bytes` hold? Is it the caller's `file_size` or a copy?
> 3. What does `blocks_needed(5000, 2048)` return?
> 4. What exactly does `printf` print?

> [!check]- Answer & Why
>
> 1. `bytes / block_size`. Line A has already added `block_size - 1` to the copy, so one plain integer division finishes the rounding trick.
> 2. `bytes` holds $5000 + 2048 - 1 = 7047$, and it is a **copy**. Line A changed the callee's variable only.
> 3. $7047 / 2048 = 3$, because $3 \times 2048 = 6144 \le 7047 < 8192$. Sanity check: two blocks hold only 4096 bytes, which is less than 5000, and three blocks hold 6144, which is enough.
> 4. `5000 3`. `file_size` is still 5000 because line A modified the parameter's copy. This is the same lesson as the entry prediction, in a case where changing the parameter was *useful* inside the function but invisible outside it.

---

### Boundary Conditions & Failure Modes

The model above holds for single `int` values passed to functions. Here is where it breaks, or where beginners break it:

| Situation | What happens | Rule or fix |
| --- | --- | --- |
| **Misconception 1:** assigning to a parameter (`n = 0;`) to change the caller's variable | The copy changes and the caller's variable does not | Return the new value and assign it in the caller: `x = f(x);` |
| **Misconception 2:** calling a function and ignoring the result (`add_fee(cost);`) | The call computes `105` and the value vanishes, so `cost` is still `100` | A returned value only helps if the caller stores it or uses it in an expression |
| Defining a function and expecting it to run | Nothing runs until `main` calls it. Output order follows the calls, not the order of definitions in the file | A definition describes work. A call performs it |
| Calling a function above the line where it is defined | Depending on the compiler version, this is a warning or an error | Treat either as a stop sign. Define helper functions above `main` |
| A function with a non-`void` return type that finishes without `return` | `-Wall` warns, and using the result gives an unpredictable value | Every path through a non-`void` function must end in `return value;` |
| Needing to hand back **two** results | A call returns exactly one value, so one function can't hand back both a quotient and a remainder | Make two functions, as `whole_kib` and `leftover_bytes` did. Other techniques come in later units |
| Needing a function that changes a caller's variable in place, such as a `swap` | It cannot be written with what you know. Pass-by-value forbids it | Later units supply the missing tool |
| Passing a collection of values, such as an array | **Outside this model.** Arrays behave differently when passed, and the pointer unit explains how | Until then, pass only single `int` values |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Exit Problem 1: Write It Unaided  
> Write a complete program with **three functions** besides `main`'s own work:
>
> - `int is_power_of_two(int n)` returns `1` if `n` is 1, 2, 4, 8, 16 and so on, and `0` otherwise. It must return `0` for any `n` below 1. Use a loop that repeatedly halves `n` while it is even.
> - `void print_verdict(int n)` calls `is_power_of_two(n)`, then prints either `<n> is a power of two` or `<n> is not a power of two`, using the **original** `n`.
> - `main` calls `print_verdict(64)` and then `print_verdict(96)`.
>
> Then state the two lines your program prints. Close the page and write it before opening the answer.

> [!check]- Answer & Why
>
> 
>
```c
#include <stdio.h>

int is_power_of_two(int n) {
    if (n < 1) {
        return 0;
    }
    while (n % 2 == 0) {
        n = n / 2;
    }
    return n == 1;
}

void print_verdict(int n) {
    int yes = is_power_of_two(n);
    if (yes == 1) {
        printf("%d is a power of two\n", n);
    } else {
        printf("%d is not a power of two\n", n);
    }
}

int main(void) {
    print_verdict(64);
    print_verdict(96);
    return 0;
}
```
>
> Output:
>
> 
>
```
64 is a power of two
96 is not a power of two
```
>
> **Why it works:**
>
> - `is_power_of_two` halves its own copy of `n`. For 64 the copy goes 64, 32, 16, 8, 4, 2, 1. For 96 it goes 96, 48, 24, 12, 6, 3 and stops there because 3 is odd.
> - The comparison `n == 1` is an expression whose value is `1` when true and `0` when false, so `return n == 1;` returns exactly the `1`/`0` the task asked for. The final copy is 1 for 64 and 3 for 96.
> - `print_verdict` can print the **original** `n` because pass-by-value means the halving never touched its variable. If your version printed a halved number, you were reading the caller's variable through the wrong mental model.
> - The early `return 0;` for `n < 1` matters because `0 % 2 == 0` is always true, so without it the loop would never end.

> [!question] Exit Problem 2: Transfer to a New Case  
> **(a)** Predict the output of this program, tracing each call:
>
> 
>
```c
#include <stdio.h>

int halve(int n) {
    n = n / 2;
    return n;
}

int main(void) {
    int x = 40;
    int y = halve(x);
    halve(x);
    x = halve(halve(x));
    printf("%d %d\n", x, y);
    return 0;
}
```
>
> **(b)** A teammate wants `score` doubled and writes the code below. State what it prints, explain why, and rewrite **only the call line and, if needed, the function** so it prints `20`.
>
> 
>
```c
void double_it(int n) {
    n = n * 2;
}

int main(void) {
    int score = 10;
    double_it(score);
    printf("%d\n", score);
    return 0;
}
```

> [!check]- Answer & Why  
> **(a)** The output is `10 20`.
>
> - `int y = halve(x);` passes a copy of 40. The call returns 20, which is stored in `y`. `x` is still 40.
> - `halve(x);` runs and returns 20, but nothing stores it, so the value is discarded. `x` is still 40.
> - In `x = halve(halve(x));` the inner call is evaluated first and becomes 20. The outer call then receives a copy of 20 and returns 10. Only the assignment stores that 10 into `x`.
>
> The wrong answers come from two sources. Predicting `x` as something other than 10 means treating a call as if it changed `x`. Predicting `y` as other than 20 means forgetting that every call starts from a fresh copy of whatever value it is handed.
>
> **(b)** It prints `10`. `double_it` doubles its own copy, which is then discarded, and it returns nothing, so `score` never changes. This is the same failure as the entry prediction. A repair:
>
> 
>
```c
int double_it(int n) {     // return type changed from void to int
    return n * 2;
}
```
>
> and in `main`: `score = double_it(score);`. That prints `20`, because the result travels back through the return value and the **assignment** in the caller does the updating.

---

### Retention Anchors

**Decision triggers**

- You need a caller's variable to end up with a new value: **return the value and assign it**, as in `x = f(x);`.
- A task has "first this, then that" parts: **split it**, with one function per job and a verb-style name.
- You are reading any call: **replace it with its return value** and treat the callee's variables as gone after it ends.
- You wrote a helper function: **compile and test it alone** before building on it.

**Invariants**

- Every call creates **new** parameters and local variables, and they are discarded when the call ends.
- Parameters start as **copies of the argument values**. For plain `int` values, nothing the callee does to its variables reaches the caller's variables.
- A call evaluates to **one** value, or to nothing if it is `void`.
- Two variables with the same name in different functions are **unrelated**.

**Common error traps**

- Reading `n = n + 1` inside a callee as if it edits the caller's `n`.
- Writing `f(x);` and expecting `x` to change.
- Treating a function definition as if it were a call.
- Falling off the end of a non-`void` function without `return`.
- Reusing this model for arrays, which is outside what this unit covers.

**Next:** ch00.it04 (Splitting a Number into Fields) relies on small single-job functions like the ones you just wrote.
