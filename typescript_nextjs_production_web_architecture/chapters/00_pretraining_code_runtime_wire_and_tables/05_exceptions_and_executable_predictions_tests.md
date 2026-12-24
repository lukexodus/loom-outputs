## Exceptions and Executable Predictions (Tests)

### Advance Organizer

**Goal.** By the end you can do two things without help:

1. Predict which lines run after an error, and where the error is caught.
2. Turn a **spec** (a plain statement of what code must do) into tests that fail, then write code that makes them pass. This is the course's default exit gate.

**What you already have**

- **ch00.it03 (functions, scope, closures):** a function can be stored, passed around and called later, and it can still see the variables around the place where it was written.
- **ch00.it04 (objects, arrays, references):** two objects with the same contents are still two different objects, and `...` copies an object's properties into a new one.
- **ch00.it01 (errors and stack traces):** when Node.js crashes, it prints an error message and a list of the functions that were in progress. This unit explains how an error travels along that list.

**Three new ideas**

| Term | Plain meaning |
| --- | --- |
| `throw` and `try`/`catch` | Stop normal execution, and choose where it resumes |
| Assertion | A line that states what must be true, and throws if it is not |
| Test case (`node:test`) | A named function containing assertions, run and reported by Node |

**When to use this.** Use it whenever code can receive something it cannot sensibly work with, such as a quantity of `"two"`, and whenever you want to check a claim about code by running it instead of by rereading it.

**Setup.** Use plain JavaScript files and a currently supported Node.js release (22 or newer). Check yours with `node --version`.

> [!question] Entry Prediction  
> Write down the exact output, line by line, before opening the answer. `new Error("no price")` builds an object that describes a problem and has a `message` property.
>
> 
>
```js
function readPrice() {
  console.log("A");
  throw new Error("no price");
  console.log("B");
}

function showCart() {
  console.log("C");
  readPrice();
  console.log("D");
}

try {
  console.log("E");
  showCart();
  console.log("F");
} catch (error) {
  console.log("G", error.message);
}
console.log("H");
```

> [!check]- Answer & Why
>
> 
>
```
E
C
A
G no price
H
```
>
> `throw` abandons the rest of `readPrice`, so **B** is skipped. `showCart` has no `try`, so it is abandoned too and **D** is skipped. The `try` block was waiting on `showCart()`, so **F** is skipped and `catch` runs. After `catch` finishes, the program carries on normally with **H**.
>
> If you predicted **D** or **F**, you pictured the error as a message printed on the side. It is actually a jump.

### Conceptual Why + Worked Example

#### Step 1: Follow the error outward

```mermaid
flowchart TD
    T["readPrice: throw<br/>B is skipped"] -->|"no try here, leave readPrice"| S["showCart, at the readPrice call<br/>D is skipped"]
    S -->|"no try here, leave showCart"| U["try block, at the showCart call<br/>F is skipped"]
    U -->|"this try has a catch"| C["catch runs: G"]
    C --> H["program continues: H"]
    U -.->|"if there were no try at all"| X["Node prints the stack trace and stops"]
```

The rule has three parts:

1. `throw` stops the current line of work immediately.
2. JavaScript looks for the closest `try` block that is **still running**: first in this function, then in whoever called it, then in that caller's caller.
3. The first one found runs its `catch`. If none is found, the program crashes.

**Why this design helps:** `readPrice` knows something is wrong but may not know what to do about it. A caller further out often does. `throw` moves the problem there without every function in between having to check for it.

The stack trace you learned to read in ch00.it01 lists this route from the inside outward.

#### Step 2: Decide what "handled" means

**Misconception to refute: "I logged the error, so I handled it."**

Two tools appear below. `Number(text)` converts text to a number, giving `NaN` ("not a number") if it cannot. `Number.isInteger(n)` is `true` only for whole numbers.

```js
function readQuantity(text) {
  const number = Number(text);
  if (!Number.isInteger(number)) {
    throw new Error("quantity must be a whole number");
  }
  return number;
}

function lineTotal(priceCents, text) {
  try {
    return priceCents * readQuantity(text);
  } catch (error) {
    console.log(error.message); // logs, then falls off the end
  }
}

console.log(lineTotal(500, "two") + 200);
```

Output:

```
quantity must be a whole number
NaN
```

After the `catch`, the function reached its end without `return`, so it gave back `undefined`. Then `undefined + 200` became `NaN`. The log told a human something, but the program carried on with a broken value.

An error is handled only when the code afterward is in a state you **chose**. You have three honest options:

| Choice | Code shape | Use it when |
| --- | --- | --- |
| Recover | `return` a meaningful fallback | The spec says what the fallback is |
| Pass it on | `throw error;` inside `catch` (called rethrowing) | This function cannot fix it |
| Stay out | No `try` at all | You have nothing to add |

#### Step 3: An assertion is a `throw` with a purpose

You can build assertions and a tiny test runner from what you now know. Save this as `tiny.js` and run `node tiny.js`:

```js
function assertEqual(actual, expected) {
  if (actual !== expected) {
    throw new Error("expected " + expected + " but got " + actual);
  }
}

function check(name, body) {
  try {
    body(); // run the function that was passed in
    console.log("pass:", name);
  } catch (error) {
    console.log("FAIL:", name, "-", error.message);
  }
}

check("two mugs", () => {
  assertEqual(500 * 2, 1000);
});
check("three mugs", () => {
  assertEqual(500 * 3, 1000); // deliberately wrong claim
});
```

```
pass: two mugs
FAIL: three mugs - expected 1000 but got 1500
```

So a test **passes when its function finishes without throwing**. It follows that a test with no assertions passes as long as nothing else throws.

Now run `echo $?` right after `node tiny.js` (in Windows PowerShell, `echo $LASTEXITCODE`). This shows the **exit status**, a number a finished program hands back to the terminal, where `0` means success. You will see `0` even though a check failed. Your runner only logged the failure, which is Step 2's mistake again. Node's real test runner reports a failing status.

#### Step 4: Spec → failing tests → passing code

**The spec** for `parseQuantity(text)`:

| Input text | Required result |
| --- | --- |
| A whole number from 1 to 100, written plainly | Return it as a number |
| A plain whole number outside that range | Throw `quantity out of range` |
| Anything else, including shortcuts such as `1e2` | Throw `quantity must be a whole number` |

"Written plainly" means the way JavaScript itself writes the number: no spaces, no extra zeros, no special notation.

**4a. Write the tests against an empty function.** Save as `quantity.test.cjs`. The two `require` lines fetch tools that ship with Node; copy them as written, since the next unit explains them. The `.cjs` ending makes Node read the file in the style those lines need.

```js
const test = require("node:test");
const assert = require("node:assert/strict");

function parseQuantity(text) {} // empty on purpose

test("accepts a plain whole number", () => {
  assert.strictEqual(parseQuantity("3"), 3);
});

test("accepts both ends of the range", () => { // edges are where < and <= go wrong
  assert.strictEqual(parseQuantity("1"), 1);
  assert.strictEqual(parseQuantity("100"), 100);
});

test("rejects words", () => {
  assert.throws(
    () => parseQuantity("two"), // a function for assert to call
    { message: "quantity must be a whole number" } // which error we expect
  );
});

test("rejects numbers just outside the range", () => {
  assert.throws(() => parseQuantity("0"), { message: "quantity out of range" });
  assert.throws(() => parseQuantity("101"), { message: "quantity out of range" });
});
```

Run `node quantity.test.cjs`. All four fail, and the summary includes counts like these (layout varies between Node versions):

```
ℹ tests 4
ℹ pass 0
ℹ fail 4
```

**Why see them fail first?** A test that has never failed might be unable to fail. Read the failure messages too: the tests should fail because the behavior is missing, not because of a typo.

> [!question] Why the extra `() =>`?  
> What goes wrong with `assert.throws(parseQuantity("two"), ...)`, once `parseQuantity` is written correctly?

> [!check]- Answer & Why  
> Arguments are worked out **before** a function is called. `parseQuantity("two")` runs first and throws, so `assert.throws` never starts and has no chance to catch anything. The test fails with the raw error. Wrapping it in `() => ...` hands over a function that `assert.throws` can call inside its own `try`.

**4b. Write the simplest code that satisfies these tests.** Replace the empty function:

```js
function parseQuantity(text) {
  const number = Number(text);
  if (!Number.isInteger(number)) {
    throw new Error("quantity must be a whole number");
  }
  if (number < 1 || number > 100) {
    throw new Error("quantity out of range");
  }
  return number;
}
```

Run again: 4 pass, 0 fail.

**4c. Misconception to refute: "The tests pass, so the code is correct."** It is not. `parseQuantity("1e2")` returns `100`, and `parseQuantity("0x10")` returns `16`, because `Number` understands those notations. The spec forbids them, and no test asked.

Add the missing case and watch it fail:

```js
test("rejects number shortcuts and padding", () => {
  for (const text of ["1e2", "0x10", " 7 ", "007"]) { // try each in turn
    assert.throws(() => parseQuantity(text), {
      message: "quantity must be a whole number",
    });
  }
});
```

Then tighten the first check. `String(number)` turns the number back into text, so it must match what came in:

```js
  if (!Number.isInteger(number) || String(number) !== text) {
```

For `"1e2"`, `String(100)` is `"100"`, which differs from `"1e2"`, so it is rejected. All 5 tests now pass. That shows these cases behave as claimed, and it says nothing certain about cases you did not run.

### Faded Example

**Spec** for `reserveStock(product, quantity)`, where `quantity` is already a valid positive whole number:

- Return a **new** product object with `stock` reduced by `quantity`.
- Leave the original object unchanged.
- If `quantity` is greater than `stock`, throw `not enough stock`.

One new tool: `strictEqual` asks whether two values are identical, which for objects means the very same object (ch00.it04). `deepStrictEqual` compares their contents.

> [!question] Fill blanks 1 to 6  
> Save as `stock.test.cjs`. Fill blanks 4 to 6 first, replace the function body with nothing, and run to see the tests fail. Then fill blanks 1 to 3.
>
> 
>
```js
const test = require("node:test");
const assert = require("node:assert/strict");

function reserveStock(product, quantity) {
  if (/* 1 */) {
    /* 2 */
  }
  return /* 3 */;
}

test("reduces stock without changing the original", () => {
  const mug = { name: "mug", stock: 5 };
  const result = reserveStock(mug, 2);
  assert./* 4 */(result, { name: "mug", stock: 3 });
  assert.strictEqual(/* 5 */, 5);
});

test("allows taking the last items", () => {
  const result = reserveStock({ name: "mug", stock: 2 }, 2);
  assert.strictEqual(result.stock, 0);
});

test("refuses to oversell", () => {
  assert.throws(/* 6 */, { message: "not enough stock" });
});
```

> [!check]- Answer & Why
>
> 1. `quantity > product.stock`. Using `>=` would wrongly refuse the last item, and the second test catches that.
> 2. `throw new Error("not enough stock");`. Returning the unchanged product would look like success to the caller.
> 3. `{ ...product, stock: product.stock - quantity }`. The spread makes a new object, then `stock` is replaced in the copy.
> 4. `deepStrictEqual`, because the expected object is a different object with the same contents.
> 5. `mug.stock`. This checks that the original was not changed.
> 6. `() => reserveStock({ name: "mug", stock: 1 }, 2)`. The arrow delays the call until `assert.throws` is ready to catch.

### Boundary Conditions & Failure Modes

**`try` covers what runs during the block, not what is merely written inside it.**

> [!question] Is this caught?
>
> 
>
```js
let pay;
try {
  pay = () => {
    throw new Error("card declined");
  };
} catch (error) {
  console.log("caught");
}
pay();
```

> [!check]- Answer & Why  
> No. The program crashes with `card declined`. The `try` block only **stored** a function, then finished. The `throw` happens during `pay()`, which is outside any `try`.
>
> Compare this with ch00.it03: **variables** are found according to where a function is written, but **errors** are caught according to where it is running from.

Some JavaScript work finishes after the surrounding block is already over. Later units cover it, so do not stretch this rule to it yet.

| Failure mode | What happens | What to do |
| --- | --- | --- |
| Changes made before a `throw` | They remain; nothing is undone | Check first, change afterward, or build new values |
| `try` around too much code | A misspelled function name gets reported as "bad input" | Keep the block small and rethrow what you did not expect |
| Failure that does not throw | `Number("two")` quietly gives `NaN` | Check the value and throw yourself |
| `throw "oops"` (plain text) | No `message` property and no stack trace | Throw `new Error("...")` |
| `assert.throws` with no expected error | Any error passes it, including one from your own typo | State the expected `message` |
| Matching on message text | Rewording the message changes behavior | Keep code and tests in agreement; treat messages as part of the spec |
| Untested input | Tests are silent about it | Add edges and hostile-looking inputs from the spec |

### Exit Check (Unassisted Problem & Transfer)

Work without looking back. You pass when you have seen your tests fail, then pass, and your transfer prediction matches.

> [!question] Problem: coupons at checkout  
> `Math.floor(x)` rounds a number down to a whole number.
>
> **`applyCoupon(totalCents, code)`**, checked in this order:
>
> 1. If `totalCents` is not a whole number, or is below 0, throw `invalid total`.
> 2. If `code` is `""`, return the total unchanged.
> 3. If `code` is `"SAVE10"`, subtract one tenth of the total, with the discount rounded down.
> 4. Otherwise throw `unknown coupon`.
>
> **`checkoutTotal(totalCents, code)`**:
>
> - Normally, return `{ total: <result>, warning: "" }`.
> - For an unknown coupon, return `{ total: totalCents, warning: "unknown coupon" }`.
> - Any other error must reach the caller.
>
> Write the tests first, run them against two empty functions, then implement.

> [!check]- Answer & Why
>
> 
>
```js
const test = require("node:test");
const assert = require("node:assert/strict");

function applyCoupon(totalCents, code) {
  if (!Number.isInteger(totalCents) || totalCents < 0) {
    throw new Error("invalid total");
  }
  if (code === "") {
    return totalCents;
  }
  if (code === "SAVE10") {
    return totalCents - Math.floor(totalCents / 10);
  }
  throw new Error("unknown coupon");
}

function checkoutTotal(totalCents, code) {
  try {
    return { total: applyCoupon(totalCents, code), warning: "" };
  } catch (error) {
    if (error.message === "unknown coupon") {
      return { total: totalCents, warning: "unknown coupon" };
    }
    throw error;
  }
}

test("no code leaves the total alone, including zero", () => {
  assert.strictEqual(applyCoupon(0, ""), 0);
  assert.strictEqual(applyCoupon(500, ""), 500);
});

test("SAVE10 rounds the discount down", () => {
  assert.strictEqual(applyCoupon(999, "SAVE10"), 900);
});

test("rejects invalid totals and unknown codes", () => {
  assert.throws(() => applyCoupon(-1, ""), { message: "invalid total" });
  assert.throws(() => applyCoupon(2.5, ""), { message: "invalid total" });
  assert.throws(() => applyCoupon(500, "FREE"), { message: "unknown coupon" });
});

test("checkout succeeds with a good code", () => {
  assert.deepStrictEqual(checkoutTotal(1000, "SAVE10"), { total: 900, warning: "" });
});

test("checkout recovers from an unknown code", () => {
  assert.deepStrictEqual(checkoutTotal(1000, "FREE"), {
    total: 1000,
    warning: "unknown coupon",
  });
});

test("checkout passes other errors on", () => {
  assert.throws(() => checkoutTotal(-1, "SAVE10"), { message: "invalid total" });
});
```
>
> **Why:** the unknown coupon has a fallback named in the spec, so recovering is right. An invalid total has none, so it is rethrown. A `catch` that recovered from everything would pass the other checkout tests and fail the last one. `999` is a useful input because one tenth of it is not a whole number, so it actually exercises the rounding.

> [!question] Transfer: a batch that fails halfway  
> `push` adds an item to the end of an array. Predict all output.
>
> 
>
```js
const audit = [];

function charge(cents) {
  if (cents <= 0) {
    throw new Error("bad amount " + cents);
  }
  return cents;
}

function chargeAll(amounts) {
  return amounts.map((cents) => {
    audit.push("trying " + cents);
    const charged = charge(cents);
    audit.push("charged " + cents);
    return charged;
  });
}

let result = "none";
try {
  result = chargeAll([300, -5, 200]);
} catch (error) {
  console.log(error.message);
}
console.log(result);
console.log(audit);
```
>
> Then answer: if a test of `chargeAll([300, 200])` passes, what does it tell you about this run?

> [!check]- Answer & Why
>
> 
>
```
bad amount -5
none
[ 'trying 300', 'charged 300', 'trying -5' ]
```
>
> The error leaves `charge`, then the function given to `map`, then `map`, then `chargeAll`, and reaches the `catch`.
>
> - `result` is still `"none"` because `chargeAll` never returned, so the assignment never happened.
> - `200` was never tried, because `map` was abandoned.
> - `"charged 300"` is still recorded, because a `throw` undoes nothing. With real money, you would have a partly completed batch to deal with.
>
> The passing test tells you nothing about failure partway through, because it never exercised it.

### Retention Anchors

**Decision triggers**

- "This function cannot produce a meaningful result" → `throw new Error(...)`.
- "I can name a correct fallback" → `catch` and recover.
- "I cannot name one" → rethrow, or do not catch.
- "The spec has a sentence" → write a test for it and see it fail.

**Invariants**

- `throw` skips forward to the nearest still-running `try` with a `catch`.
- A test passes when its function finishes without throwing.
- Passing tests cover only the cases they exercise.

**Error traps**

- Logging is not handling.
- Pass `assert.throws` a function, not the result of a call.
- Name the expected error.
- A `catch` does not reverse earlier changes.

**Next:** ch00.it06 splits code and tests into separate files and explains the `require` lines you copied here.
