## Checker vs Runtime: Type Erasure

### Advance Organizer

You can already run a `.js` file with Node and read its error messages. TypeScript adds **types** to JavaScript: labels such as `number` (a number), `string` (text) and `boolean` (true or false) that say what kind of value is expected.

Those labels are read by one program and thrown away by another. If you confuse the two, you will believe your app is protected when it isn't.

| Term | Plain meaning |
| --- | --- |
| **`tsc`** | The TypeScript checker and compiler, a program that reads your code and reports type problems |
| **Static** | Done by reading the code, without running it |
| **Runtime** | While the program is actually running |
| **Type erasure** | Removing the type labels so that plain JavaScript is left |

Two refreshers: a binding (`const` or `let`) holds a value that you can trace line by line, and `package.json` describes a project whose tools npm installs.

> [!question] Entry Prediction  
> Here is `price.ts` (`.ts` marks a TypeScript file). The `: number` parts are the type labels.
>
> 
>
```ts
function addTax(price: number): number {
  return price + price * 0.1;
}

const fromForm: number = "100";
console.log(addTax(fromForm));
```
>
> Write down your answers before opening the key:
>
> 1. What happens with `node price.ts`: a crash, `110`, or something else?
> 2. What happens when `tsc` checks the file?

> [!check]- Answer & Why
>
> 1. Node prints `10010` and reports no error. It deletes the labels, so `fromForm` really holds the text `"100"`. `*` converts that text to a number, giving `10`. `+` with text on one side joins, so `"100" + 10` becomes `"10010"`.
> 2. `tsc` reports an error on line 5, because text was put where a number was declared. It runs nothing.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: set up the lab

You need Node 22.18 or newer (24 or 26 recommended). The outputs below come from Node 26.15.1 and TypeScript 7.1.2.

```bash
node --version
mkdir erasure-lab
cd erasure-lab
npm init -y
npm pkg set type=module
npm install -D typescript@7
npx tsc --version
```

`-D` records TypeScript as a development tool. `npx` runs a tool installed in this project. `type=module` makes each file with your code a separate module, so names in one file don't collide with names in another.

Create `tsconfig.json`, the settings file for `tsc`:

```json
{
  "compilerOptions": {
    "strict": true,
    "target": "esnext",
    "module": "nodenext",
    "erasableSyntaxOnly": true
  }
}
```

| Setting | What it tells `tsc` |
| --- | --- |
| `strict` | Turn on a group of stricter checks |
| `target` | Which version of JavaScript to aim for |
| `module` | Follow Node's rules for `import` and `export` |
| `erasableSyntaxOnly` | Reject TypeScript that can't simply be deleted |

#### Worked example: one file, two readers

Save `price.ts` from above, then run both commands:

```bash
node price.ts
npx tsc --noEmit
```

`--noEmit` means "check only, write no files". The results:

```text
10010
price.ts(5,7): error TS2322: Type 'string' is not assignable to type 'number'.
```

Read the second line as file `price.ts`, line 5, column 7, error code `TS2322`. "Not assignable to" means "can't be put where this is expected".

**What `tsc` did, and why:**

1. It read line 1 and noted that `addTax` expects a number.
2. It reached line 5. You declared a number but supplied text, so it reported this.
3. It reached line 6. `fromForm` is *declared* as a number, so passing it to `addTax` looks fine. That is why there is only one error.
4. It never computed `10010`, because it never ran the program.

Run `npx tsc` without a file name. It then reads `tsconfig.json` and checks every `.ts` file in the folder. So as you add files, look for the lines that name the file you are studying.

#### See the erasure yourself

Node has a function that shows what its type remover produces. Save this as `strip.js`:

```js
import { readFileSync } from "node:fs";
import { stripTypeScriptTypes } from "node:module";

const source = readFileSync("price.ts", "utf8");
console.log(stripTypeScriptTypes(source));
```

`node strip.js` reads `price.ts` as text and prints this (plus a warning that the *function* is experimental):

```text
function addTax(price        )         {
  return price + price * 0.1;
}

const fromForm         = "100";
console.log(addTax(fromForm));
```

The labels became **blank spaces**. Every remaining character keeps its line and column, so a stack trace still points to the right place in your `.ts` file. Node's documentation confirms that it swaps the TypeScript syntax for whitespace and does no type checking. Node also ignores `tsconfig.json`. [nodejs](https://nodejs.org/download/nightly/v28.0.0-nightly20261201d4318d93f3/docs/api/typescript.json)[nodejs](https://nodejs.org/api/typescript.md)

#### Representational: two separate paths

```mermaid
flowchart LR
    S["price.ts<br/>code with types"] --> C["npx tsc --noEmit<br/>reads the types"]
    S --> N["node price.ts<br/>blanks out the types"]
    C --> R["Report errors or stay silent<br/>Runs nothing"]
    N --> J["Plain JavaScript"]
    J --> X["Runs: output or crash"]
```

No arrow connects the two paths. Running `node` does not call `tsc`.

#### Annotations and inference

An **annotation** is a type you write, such as `price: number`. **Inference** is `tsc` working out a type you did not write. Save this as `retries.ts`:

```ts
let retries = 3;
retries = "many";
console.log(retries);
```

```text
node  →  many
tsc   →  retries.ts(2,1): error TS2322: Type 'string' is not assignable to type 'number'.
```

No label appears anywhere, yet `tsc` objects. It saw the starting value `3` and inferred that `retries` is a `number`. Function parameters have no starting value to learn from here, so you annotate them.

#### Abstract rule

> **Types are claims that `tsc` compares by reading your code. They are gone, or ignored, when the code runs.**

#### Faded example: your turn to finish

Save this as `seats.ts`:

```ts
let seats = 10;
function reserve(count: number): number {
  return seats - count;
}
seats = reserve("3");
console.log(seats + 1);
```

Steps 1 and 2 are done for you:

1. **Types:** `seats` is inferred as `number`. `count` and the returned value are annotated as `number`.
2. **Erasure:** line 2 keeps `function reserve(count)`, with blanks where the labels were.

> [!question] Complete steps 3 and 4  
> 3. **Runtime:** trace line 5, then line 6. What prints?  
> 4. **Check:** which line does `tsc` report, and why that one?

> [!check]- Answer & Why  
> 3. `10 - "3"` is `7`, because `-` converts text to a number. `seats` becomes `7`, and line 6 prints `8`.  
> 4. Line 5: `seats.ts(5,17): error TS2345: Argument of type 'string' is not assignable to parameter of type 'number'.` That is where text is handed to a parameter declared as a number. The correct-looking `8` does not make the call pass the check.

---

### First-Principles Mechanism & Misconceptions

**Why is nothing checked at runtime?** JavaScript has no syntax for these labels. To run TypeScript, something must first remove them. After removal, `price: number` is just `price`, and there is no instruction left that could test it.

#### Misconception 1: "Annotations validate values while the program runs"

**Predict.** `JSON.parse` turns text into a value, as when a server reads a request body. Save this as `order.ts`:

```ts
const body = '{"quantity": "2"}';
const order = JSON.parse(body);
const quantity: number = order.quantity;
console.log(quantity + 1);
console.log(quantity.toFixed(2));
```

> [!question] Predict both tools  
> What does `tsc` report for `order.ts`? What does Node do? (`toFixed(2)` is something numbers can do and text cannot: format with two decimals.)

> [!check]- Answer & Why  
> `tsc` reports **nothing** for this file. It cannot see what the text will contain, so it accepts your label without proof.
>
> Node prints `21`, then stops with `TypeError: quantity.toFixed is not a function`. `quantity` holds `"2"`, so `+ 1` joined text, and text has no `toFixed`.

**Refute.** Line 3 says `number`, but the value is text, and line 3 did not stop it.

**Repair.** A runtime check must be ordinary JavaScript, because that survives erasure. Add this between lines 3 and 4:

```ts
if (!Number.isFinite(quantity)) {
  throw new Error("quantity must be a number");
}
```

`Number.isFinite` returns `true` only for an actual, ordinary number. Now bad input stops with your own error before anything uses it. This matters for the trust boundary you already know: a label on request data does not restrain what a client sends.

#### Misconception 2: "If the code runs, it passed the type checker"

**Predict.** Save this as `branch.ts`. The `: string` after the parentheses says the function returns text.

```ts
function describe(isAdmin: boolean): string {
  if (isAdmin) {
    return 42;
  }
  return "visitor";
}
console.log(describe(false));
```

> [!question] Predict both tools  
> What does `node branch.ts` print? What does `tsc` say?

> [!check]- Answer & Why  
> Node prints `visitor`. The faulty line never executes on this run.
>
> `tsc` reports `branch.ts(3,5): error TS2322: Type 'number' is not assignable to type 'string'.` It reads every branch, whether or not a particular run takes it.

**Refute further.** `tsc` can also *produce* JavaScript (called **emitting**). By default it does so even when it finds errors:

```bash
npx tsc --outDir out
```

You will see the errors, and `out/branch.js` will still exist, with the labels removed and the `return 42` intact. (The added `export {};` line only marks the file as a module.)

**Repair.** Make the check a gate that must pass before the program starts:

```bash
npm pkg set scripts.check="tsc --noEmit" scripts.start="npm run check && node branch.ts"
npm start
```

A command finishes with an **exit code**, where `0` means success. `&&` runs the right side only after a success. Here `tsc` fails, so Node never starts. An error in *any* checked file closes the gate.

#### Strict compiler settings

**Compiler settings** change how much `tsc` checks. Save this as `loose.ts`:

```ts
function shout(word) {
  return word.toUpperCase();
}
console.log(shout(7));
```

| Command | What it says about `loose.ts` |
| --- | --- |
| `npx tsc --noEmit` (strict on) | `loose.ts(1,16): error TS7006: Parameter 'word' implicitly has an 'any' type.` |
| `npx tsc --noEmit --strict false` | Nothing |
| `node loose.ts` | `TypeError: word.toUpperCase is not a function` |

`any` is TypeScript's name for "don't check this" (a later unit covers it). `word` has no label and no starting value. Strict mode refuses to skip it silently. With strict off, `tsc` lets it through.

From TypeScript 6 onward, and so in 7, `strict` is on by default. Writing it in the file still makes the choice visible. Strict means **more static checking**. It adds no runtime checks. [devblogs.microsoft.com](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/)

#### Boundary: some TypeScript does emit code

An `enum` is a TypeScript keyword for a named list of constants. Save this as `color.ts`:

```ts
enum Color {
  Red,
  Green,
}
console.log(Color.Green);
```

Blanking this out would leave `Color.Green` with no `Color`. `tsc` has to **generate** JavaScript for it, which you can see in `out/color.js` after running `npx tsc --outDir out` again:

```js
var Color;
(function (Color) {
    Color[Color["Red"] = 0] = "Red";
    Color[Color["Green"] = 1] = "Green";
})(Color || (Color = {}));
```

You don't need to decode it. The point is that real code appeared.

- `node color.ts` runs nothing and reports `SyntaxError [ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX]`.
- With `erasableSyntaxOnly`, `tsc` reports `TS1294`, so you learn this at check time.
- Older tutorials suggest the flag `--experimental-transform-types` for this. Node 26.0.0 removed it. [nodejs](https://nodejs.org/api/typescript.md)

So "types are erased" is true of annotations, but not of every construct TypeScript adds.

---

### Contrasting Cases

| File | `tsc` | `node` | Lesson |
| --- | --- | --- | --- |
| `price.ts` | Error | Runs, wrong answer | A mistake need not crash |
| `order.ts` (original) | Silent | Crashes | A silent check is not proof about outside data |
| `branch.ts` | Error | Output looks right | One good run is not a check |
| `order.ts` (repaired) | Silent | Throws *your* error | A runtime check is real code |
| `color.ts` (non-example of erasure) | Error under our settings | Refuses to start | Not all TypeScript can be deleted |

---

### Exit Check (Unassisted Production)

Answer without scrolling up, and write each answer before opening its key.

> [!question] 1. Mechanism recall  
> Explain in two sentences why `price: number` cannot stop text from arriving while the program runs.

> [!check]- Answer & Why  
> The annotation is removed before the JavaScript runs, so no instruction remains to test the value. `tsc` only compares claims it can see by reading the code, and it does that without running anything.

> [!question] 2. Discrimination  
> For each file, does `tsc` report an error, and what does Node print?
>
> 
>
```ts
// A
function half(n: number) { return n / 2; }
console.log(half("8"));
```
>
> 
>
```ts
// B
const age: number = JSON.parse('"old"');
console.log(age);
```
>
> 
>
```ts
// C
let done = false;
done = "yes";
console.log(done);
```

> [!check]- Answer & Why
>
> - **A:** `tsc` reports text passed to a number parameter. Node prints `4`, because `/` converts `"8"`.
> - **B:** `tsc` is silent and Node prints `old`. Neither tool complains, yet the label is false. The value's source is text that `tsc` can't inspect.
> - **C:** `tsc` reports an error, because it inferred `boolean` from `false`. Node prints `yes`.

> [!question] 3. Novel transfer  
> `number[]` means a list of numbers, and `void` means the function returns nothing useful.
>
> 
>
```ts
function total(prices: number[]): number {
  return prices.reduce((sum, p) => sum + p, 0);
}
const cart: number[] = JSON.parse('[5, "10", 1]');
console.log(total(cart));
function unusedReport(): void {
  const label: string = total([1, 2]);
  console.log(label);
}
```
>
> (a) What does Node print? (b) Which line does `tsc` report? (c) Write a runtime check that stops the bad cart.

> [!check]- Answer & Why  
> (a) `5101`. The steps are `0 + 5 = 5`, then `5 + "10" = "510"`, then `"510" + 1 = "5101"`.
>
> (b) Only line 7, a number put into a `string`. `tsc` checks the function even though nothing calls it. It misses the real bug on line 4, which comes from parsed text.
>
> (c) Place this before line 5:
>
> 
>
```ts
for (const price of cart) {
  if (!Number.isFinite(price)) {
    throw new Error("every price must be a number");
  }
}
```
>
> It works because it is JavaScript, so it is still there at runtime.

> [!question] 4. Produce your own  
> From a blank file, write (a) a program that `tsc` accepts but that crashes, and (b) a program that `tsc` rejects but that runs as you intended. Run both tools on each.

> [!check]- Answer & Why  
> One possible pair, saved as two files:
>
> 
>
```ts
// (a): tsc silent, Node throws TypeError
const title: string = JSON.parse("42");
console.log(title.toUpperCase());
```
>
> 
>
```ts
// (b): tsc reports line 2, Node prints 5
// The label on the next line is wrong on purpose.
const size: string = 5;
console.log(size);
```
>
> In (b), the comments are lines 1 and 2, so the error is reported on line 3 if you keep both. Your tool output is the authority on line numbers. (a) needs a value `tsc` can't see into. (b) needs a false claim that does no harm when erased.

> [!question] 5. Spiral link: reading errors  
> You learned to read a stack trace in "Run It, Read It". Which tool produced each message, and did your program run?
>
> - `TypeError: quantity.toFixed is not a function ... order.ts:5:22`
> - `order.ts(5,22): error TS...`
> - `SyntaxError [ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX]`

> [!check]- Answer & Why
>
> - The first is from Node at runtime. The program ran up to line 5.
> - The second has the `tsc` format, `file(line,column)` plus a `TS` code. Nothing ran.
> - The third is from Node while preparing the file. None of your lines ran.

---

### Retention Anchors

**Primitives**

- **Annotation:** a type you write.
- **Inference:** a type `tsc` works out.
- **`tsc --noEmit`:** check only.
- **Erasure:** the labels are removed and plain JavaScript remains.
- **`strict`:** more static checks.

**Causal edges**

- Node blanks the types → no type test exists at runtime.
- `tsc` reads without running → it can flag branches that never execute.
- Outside data is invisible to `tsc` → you need checks written in JavaScript.
- A failed check doesn't stop `node` by itself → gate the start with `&&`.

**Refuted**

- ~~Annotations validate running values.~~
- ~~Code that runs has passed the checker.~~

**Boundary:** annotations erase cleanly. A few constructs, such as `enum`, generate code.

**Next:** a closer look at what `tsc` means by "is not assignable to".
