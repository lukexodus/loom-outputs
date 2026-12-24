## Values, Bindings, and Control Flow as a State Trace

### Advance Organizer

**Goal.** By the end of this unit you can do two things without help:

1. Hand-trace a loop as a table showing what every name holds after each step.
2. Write that loop from a written description, starting with a blank file.

**What you already have**

- From ch00.it01, you run a file with `node file.js` from its folder. When it fails, the error message names the kind of error, and the stack trace points to the file and line.
- From boolean logic, you know AND, OR and NOT. JavaScript writes them `&&`, `||` and `!`.

**When to use this procedure.** Use it whenever code changes something over several steps and you cannot say for certain what it will print.

**Terms used here**

| Term | Plain meaning | Example |
| --- | --- | --- |
| Statement | One instruction | `day = day + 1;` |
| Expression | Code that produces a value | `price * 3` |
| Value | A piece of data | `42`, `"hello"`, `true` |
| Binding | A name attached to a value | `price` attached to `500` |
| State | What all bindings hold right now, plus which line runs next | `day` is 2, `fee` is 500 |
| Trace | A written record of state, step by step | A table |

The files here are plain JavaScript (`.js`). TypeScript is JavaScript with type labels added. These lines behave the same way when run, although TypeScript's checker would reject some of them before they run.

> [!question] Entry Prediction  
> Write down the three lines this program prints before opening the answer.
>
> 
>
```js
let price = 500;
const quantity = 3;
const total = price * quantity;
price = 800;
console.log(total);
console.log(quantity == "3");
console.log(quantity === "3");
```

> [!check]- Answer & Why  
> It prints `1500`, `true`, `false`.
>
> - `total` was calculated once, when its line ran, using the price at that moment (500). Changing `price` later does not reach back to `total`.
> - `==` converts the text `"3"` into a number before comparing, so it says `true`.
> - `===` does not convert. A number and a piece of text are different kinds of value, so it says `false`.

### Conceptual Why + Worked Example

#### 1. Primitive values

A **primitive value** is a single, simple piece of data that cannot be edited from the inside. The `typeof` operator tells you which kind you have.

| Kind | Examples | `typeof` gives | Meaning |
| --- | --- | --- | --- |
| number | `42`, `0.5`, `-7` | `"number"` | Whole and fractional numbers alike |
| string | `"42"`, `"hello"` | `"string"` | Text, written in quotes |
| boolean | `true`, `false` | `"boolean"` | A yes or no answer |
| undefined | `undefined` | `"undefined"` | Nothing has been put here yet |
| null | `null` | `"object"` | Deliberately empty |

The last row is a long-standing quirk of the language: `null` is a primitive even though `typeof` says `"object"`. Two other primitive kinds, `bigint` and `symbol`, are not needed here.

Notice that `42` and `"42"` look alike on screen but are different values. This matters because text typed into a web page or received over a network arrives as strings.

#### 2. Bindings: `const` and `let`

In code, `=` is an **instruction**, not a mathematical claim. It means "work out the right side now, then attach that value to the name on the left."

- `let` creates a binding that you may **reassign** (attach to a different value later).
- `const` creates a binding that you may not reassign.

Here is the entry program as a trace. A dash means the binding does not exist yet.

| After this line | `price` | `quantity` | `total` |
| --- | --- | --- | --- |
| `let price = 500;` | 500 | — | — |
| `const quantity = 3;` | 500 | 3 | — |
| `const total = price * quantity;` | 500 | 3 | 1500 |
| `price = 800;` | **800** | 3 | 1500 |

Only the column you assign to changes. A binding stores a **result**, not the formula that produced it. To get a new total, you must run an instruction that calculates it again.

Now break something on purpose. Save this as `const.js` and run `node const.js`:

```js
const price = 500;
console.log("before");
price = 200;
console.log("after");
```

The output looks like this (path shortened, stack trace trimmed):

```plaintext
before
/your/folder/const.js:3
price = 200;
      ^

TypeError: Assignment to constant variable.
```

`:3` means line 3. `before` printed, but `after` did not, because the error stopped the program.

**Habit:** start with `const`. Switch to `let` only when the value must change. A reader can then spot the moving parts immediately.

#### 3. Comparing values: `===` and `==`

`===` (strict equality) asks whether both sides are the same kind **and** the same value. `==` (loose equality) may convert one side first, using rules that are hard to remember.

| Comparison | with `==` | with `===` |
| --- | --- | --- |
| `5` and `"5"` | `true` | `false` |
| `0` and `""` (empty text) | `true` | `false` |
| `0` and `"0"` | `true` | `false` |
| `""` and `"0"` | `false` | `false` |
| `null` and `undefined` | `true` | `false` |

Look at rows 2 to 4 under `==`. Zero "equals" both strings, yet the strings do not equal each other. That makes `==` hard to reason about. Use `===`, and use `!==` for "not equal".

#### 4. Conditionals and loops change state

A **conditional** (`if`, `else if`, `else`) chooses which statements run. A **loop** (`while`) repeats statements for as long as its condition is true. Neither one is mysterious in a trace: they only decide which line runs next.

```mermaid
flowchart TD
    A[Set starting bindings] --> B{Loop condition true now?}
    B -- yes --> C[Run body: choose a branch, update bindings]
    C --> D[Move the counter forward]
    D --> B
    B -- no --> E[Continue after the loop]
```

The condition is checked **between rounds**, including before the first one. It is not watched continuously while the body runs.

#### Worked example: late fees

**Spec.** A library charges 500 cents per day for late days 1 to 3, and 1000 cents per day from day 4 onward. Calculate the fee for 5 days late.

Turn the description into code by answering these questions in order:

| Question | Answer | Why ask it |
| --- | --- | --- |
| What is fixed? | `daysLate` is 5 | It becomes a `const` |
| What is the result, and where does it start? | `feeCents` is 0 | Before counting any day, nothing is owed |
| What tracks progress? | `day` is 1 | The first day to charge |
| When do we keep going? | `day <= daysLate` | Day 5 must be included |
| What happens each round? | Add 500 or 1000 | The rate depends on `day` |
| What guarantees an end? | `day` grows by 1 | The condition eventually becomes false |

Save this as `fee.js`:

```js
const daysLate = 5;      // input: never reassigned
let feeCents = 0;        // running result
let day = 1;             // the day about to be charged

while (day <= daysLate) {
  if (day <= 3) {
    feeCents = feeCents + 500;   // old value + rate, stored back
  } else {
    feeCents = feeCents + 1000;
  }
  day = day + 1;                 // progress toward stopping
}

console.log("fee in cents:", feeCents);
console.log("day after loop:", day);
```

Trace it one round per row:

| Round | `day` at check | `day <= 5` | `day <= 3` | `feeCents` after body | `day` after body |
| --- | --- | --- | --- | --- | --- |
| start | — | — | — | 0 | 1 |
| 1 | 1 | true | true | 500 | 2 |
| 2 | 2 | true | true | 1000 | 3 |
| 3 | 3 | true | true | 1500 | 4 |
| 4 | 4 | true | false | 2500 | 5 |
| 5 | 5 | true | false | 3500 | 6 |
| exit | 6 | **false** | — | 3500 | 6 |

The program prints `fee in cents: 3500` and `day after loop: 6`. The counter ends one past the last day charged, because 6 is the first value that fails the condition.

**Check your trace against the machine:** add `console.log(day, feeCents);` just above `day = day + 1;` and run it. Each printed line should match a row.

**The same loop written with `for`** puts the start, condition and step on one line. It runs them in the same order. To use it here, replace everything from `let day = 1;` to the loop's closing brace with:

```js
let day;                 // holds undefined for now
for (day = 1; day <= daysLate; day = day + 1) {
  if (day <= 3) {
    feeCents = feeCents + 500;
  } else {
    feeCents = feeCents + 1000;
  }
}
```

### Faded Example

One new operator first: `%` gives the **remainder** after division. `7 % 3` is `1`, and `6 % 3` is `0`, so `week % 3 === 0` means "week is a multiple of 3".

> [!question] Fill blanks A to D, then trace  
> **Spec.** Savings start at 0. Each week you deposit 2000 cents. Every third week you also get a 500 cent bonus. Stop once savings reach at least 8500 cents. Print the week number and the savings.
>
> 
>
```js
const targetCents = 8500;
let savedCents = ____;          // A
let week = 0;

while (____) {                  // B
  week = week + 1;
  savedCents = savedCents + 2000;
  if (____) {                   // C
    ____;                       // D
  }
}

console.log(week, savedCents);
```
>
> Then write one trace row per round, with columns `week` and `savedCents`.

> [!check]- Answer & Why
>
> - **A:** `0`. Nothing has been deposited yet.
> - **B:** `savedCents < targetCents`. The condition says when to **continue**, which is while you are still short.
> - **C:** `week % 3 === 0`.
> - **D:** `savedCents = savedCents + 500`.
>
| Round | `week` | `savedCents` |
| --- | --- | --- |
| start | 0 | 0 |
| 1 | 1 | 2000 |
| 2 | 2 | 4000 |
| 3 | 3 | 6500 (deposit and bonus) |
| 4 | 4 | 8500 |
>
> It prints `4 8500`. At the next check, `8500 < 8500` is false. If you wrote `<=`, a fifth round runs and you get `5 10500`. "At least 8500" means 8500 is already enough.

### Boundary Conditions & Failure Modes

#### Loops that never end

A loop ends only if its condition can become false. Forgetting `day = day + 1` is one cause. Stepping past the stopping value is another:

```js
let day = 1;
while (day !== 6) {
  day = day + 2;     // 1, 3, 5, 7, ... never equals 6
}
```

Press `Ctrl+C` in the terminal to stop it. Writing `day < 6` would have ended the loop.

#### Zero rounds and off-by-one

With `daysLate = 0`, the first check `1 <= 0` is false, so the body never runs and the fee stays 0. Always trace the smallest input, and the inputs on both sides of each cutoff. For the late fee, those are days 3 and 4.

#### Values that count as false

An `if` or `while` accepts any value as its condition. `false`, `0`, `""`, `null`, `undefined` and `NaN` ("Not a Number", the result of impossible arithmetic) are treated as false. The text `"0"` is treated as **true**, because it is not empty. Writing an explicit comparison such as `count > 0` avoids surprises.

#### Numbers are floating point

JavaScript's `number` is **floating point**: it stores numbers in binary with a limited number of digits. Many decimal fractions have no exact binary form, so tiny errors appear.

```js
console.log(0.1 + 0.2);                 // 0.30000000000000004
console.log(0.1 + 0.2 === 0.3);         // false
console.log(9007199254740992 + 1);      // 9007199254740992
```

For money, count in **integer minor units**, meaning whole cents instead of fractional dollars. This still has limits:

- Division can produce fractions again. `1000 / 3` is not a whole number of cents, so you need a stated rule, such as splitting into 333, 333 and 334.
- Whole numbers are only reliably exact up to 9007199254740991.
- In a database, use an exact type, such as PostgreSQL's `numeric` for decimals or `bigint` for large whole numbers. Values must also stay exact when they travel from the database into JavaScript.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: write it from a blank file  
> Close the examples above.
>
> **Spec.** A parking garage charges as follows. Hour 1 is free. Hours 2 to 4 cost 3000 cents each. Hour 5 and every later hour cost 5000 cents each. The total is never more than 20000 cents. Given `hoursParked`, print the total in cents.
>
> 1. Before coding, trace `hoursParked = 5` by hand.
> 2. Write `parking.js` and run it.
> 3. Change `hoursParked` and run again with 0, 1, 4 and 7. Predict each result first.

> [!check]- Answer & Why
>
> 
>
```js
const hoursParked = 5;
let totalCents = 0;
let hour = 1;

while (hour <= hoursParked) {
  if (hour === 1) {
    totalCents = totalCents + 0;
  } else if (hour <= 4) {
    totalCents = totalCents + 3000;
  } else {
    totalCents = totalCents + 5000;
  }
  hour = hour + 1;
}

if (totalCents > 20000) {
  totalCents = 20000;
}

console.log(totalCents);
```
>
> Trace of `totalCents` for 5 hours: 0, 3000, 6000, 9000, 14000.
>
| `hoursParked` | Output | What it tests |
| --- | --- | --- |
| 0 | 0 | The loop runs zero times |
| 1 | 0 | The free hour |
| 4 | 9000 | The last hour at the middle rate |
| 5 | 14000 | The first hour at the high rate |
| 7 | 20000 | 24000 before the cap |
>
> The cap works after the loop because only the final total is printed. Your code may differ and still be correct if all five results match.

> [!question] Problem 2: transfer to a new case  
> **Part A.** Trace this and predict the output.
>
> 
>
```js
let stock = 10;
const isLow = stock < 5;
while (stock > 0) {
  stock = stock - 4;
}
console.log(stock, isLow);
```
>
> **Part B.** Change the program so that stock never goes below 0 and `isLow` describes the **final** stock.
>
> **Part C.** A web form sends the quantity as text. Predict both lines.
>
> 
>
```js
const quantityText = "3";
console.log(quantityText + 1);
console.log(quantityText === 3);
```

> [!check]- Answer & Why  
> **Part A:** `-2 false`. Stock goes 10, 6, 2, -2. The check `2 > 0` passes, so one more full round runs. `isLow` was calculated once, when stock was 10, and never again.
>
> **Part B:**
>
> 
>
```js
let stock = 10;
while (stock > 0) {
  if (stock >= 4) {
    stock = stock - 4;
  } else {
    stock = 0;
  }
}
const isLow = stock < 5;
console.log(stock, isLow);   // 0 true
```
>
> The guard inside the loop prevents overshooting. Moving the `isLow` line after the loop means it reads the final state.
>
> **Part C:** `31`, then `false`. With a string on one side, `+` joins text instead of adding. `===` sees two different kinds of value. Loose equality would have said `true` for the comparison and hidden the fact that you are holding text.

### Retention Anchors

**Decision triggers**

| When you see or need | Do this |
| --- | --- |
| A value that will not be reassigned | `const` |
| A running total or counter | `let`, declared with its starting value before the loop |
| An equality test | `===` or `!==` |
| A loop you cannot predict | Draw a table with one column per changing binding |
| Money | Integer cents, plus a stated rounding rule |

**Invariants** (statements that stay true every time)

- A binding holds its last assigned value until another assignment changes it.
- In the late fee loop, at each condition check, `feeCents` is the fee for all days before `day`.
- The loop condition is checked between rounds, not during them.

**Error traps**

- Expecting `total` to update because `price` changed.
- Treating `==` and `===` as the same.
- Using `<` where the spec means `<=`, or the reverse.
- Forgetting to move the counter.
- Comparing fractional `number` results with `===`.

This unit's model covers primitive values. To check that you own it, rewrite `fee.js` from the spec tomorrow without looking, then compare its trace with the table above.
