## Run It, Read It: Terminal, Node.js, and Error Messages

### Advance Organizer

**Goal.** You will predict which file a command runs and what it prints. When it fails, you will find the cause and fix it.

**What you already have.** You can manage files and folders and install software. You can recognise variables, conditionals, loops and function calls when you read code.

**When to use this procedure.** Use it whenever you run a program by typing a command, and whenever that program does something you did not expect.

| Term | Plain meaning |
| --- | --- |
| **Terminal** | A window where you type instructions as text |
| **Command** | One typed instruction, run when you press Enter |
| **Directory** | A folder |
| **Path** | The address of a file or folder, such as `/home/you/projects` |
| **Working directory** | The folder your terminal is currently "standing in" |
| **Node.js** | A program that reads a JavaScript file and carries out its instructions |
| **Error message** | The program's report of what went wrong |
| **Stack trace** | The list of places in the code that led to the failure |

This unit uses plain JavaScript files (`.js`), the language TypeScript is built on.

**Setup.** Install the long-term support (LTS) release from nodejs.org, then type `node --version`. A version number means it works. The outputs below were captured on v26.15.1. Paths are shortened to `/home/you`, and some of Node's internal lines are trimmed.

> [!question] Entry Prediction  
> You have two files with the same name:
>
| File | Saved contents |
| --- | --- |
| `projects/hello.js` | `console.log("Hello from projects");` |
| `projects/practice/hello.js` | `console.log("Hello from practice");` |
>
> `console.log(...)` prints a line in the terminal. Your editor has `practice/hello.js` open. You changed its text to `"Hello from the editor"` but **did not save**.
>
> Your terminal's working directory is `practice`. What does `node hello.js` print? You then type `cd ..` (move up one folder) and run the same command. What prints now?

> [!check]- Answer & Why  
> First `Hello from practice`, then `Hello from projects`.
>
> Node reads the **saved file on disk**, so your unsaved edit does not exist for it. It looks for `hello.js` starting from the **working directory**, so moving folders changes which file runs. What your editor shows plays no part in the choice.

### Conceptual Why + Worked Example

#### Why location matters

In `node hello.js`, the first word names the program to start (`node`). The second says which file to give it (`hello.js`). A bare file name is not a full address, so it is completed using your working directory.

```mermaid
flowchart LR
    E["Editor text (unsaved)"] -- "Save" --> D["Files on disk"]
    W["Working directory:<br/>/home/you/projects/practice"] --> P["Full path:<br/>.../practice/hello.js"]
    C["You type: node hello.js"] --> P
    P -- "selects one file" --> D
    D -- "saved contents" --> N["Node runs them"]
    N --> O["Output or error in terminal"]
```

These commands work in macOS and Linux terminals and in Windows PowerShell:

| Command | What it does | Question it answers |
| --- | --- | --- |
| `pwd` | Prints the working directory | Where am I? |
| `ls` | Lists what is in it | What is here? |
| `cat hello.js` | Shows a file's saved contents | What will Node read? |
| `cd practice` | Moves into the folder `practice` |  |
| `cd ..` | Moves up to the containing folder |  |
| `mkdir stall` | Makes a new folder `stall` |  |

Put quotes around names containing spaces: `cd "My Projects"`. Windows paths use `\` and start with a drive letter such as `C:`.

#### The run-and-read loop

1. **Where:** `pwd`
2. **What:** `ls`
3. **Run:** `node filename.js`
4. **Read:** the error message first, then the trace
5. **Fix:** change one thing and **save**
6. **Rerun:** confirm the output is now what you expected

#### Worked example: the fruit stall

From `projects`, run `mkdir stall`. In your editor, save this as `receipt.js` inside `stall`. Do not type the numbers on the left. Blank lines count.

```text
 1  function shout(name) {
 2    console.log(name.toUpperCase());
 3  }
 4
 5  function printItem(item) {
 6    shout(item.name);
 7  }
 8
 9  console.log("Start");
10  printItem({ name: "mango" });
11  printItem({ nmae: "banana" });
12  console.log("Done");
```

`{ name: "mango" }` is a small record holding the text `"mango"` under the label `name`. `item.name` reads what is stored under that label. `.toUpperCase()` produces the text in capital letters.

**Step 1: check where you are.**

```text
$ pwd
/home/you/projects
$ ls
hello.js  practice  stall
```

*Why:* this shows that `receipt.js` is not directly here. The `$` marks where you type; do not type it.

**Step 2: run from the wrong folder, on purpose.**

```text
$ node receipt.js
node:internal/modules/cjs/loader:1607
  throw err;
  ^

Error: Cannot find module '/home/you/projects/receipt.js'
    at Module._resolveFilename (node:internal/modules/cjs/loader:1603:15)
    ... more node: lines ...
  code: 'MODULE_NOT_FOUND',
```

*Why this is useful:* the message gives the **full path Node tried**. Here "module" just means a code file. The path lacks `stall`, so you are in the wrong folder.

Lines starting `node:` point into Node's own code. No line mentions your code, because your code never started.

**Step 3: move, confirm, run.**

```text
$ cd stall
$ ls
receipt.js
$ node receipt.js
Start
MANGO
/home/you/projects/stall/receipt.js:2
  console.log(name.toUpperCase());
                   ^

TypeError: Cannot read properties of undefined (reading 'toUpperCase')
    at shout (/home/you/projects/stall/receipt.js:2:20)
    at printItem (/home/you/projects/stall/receipt.js:6:3)
    at Object.<anonymous> (/home/you/projects/stall/receipt.js:11:1)
    ... more node: lines ...

Node.js v26.15.1
```

*Why the first two lines matter:* `Start` and `MANGO` show how far the program got. `Done` is missing, because this error stopped the program.

**Step 4: take the report apart.**

| Part | What it tells you |
| --- | --- |
| `receipt.js:2` | The failure is in this file, on line 2 |
| The code line and `^` | The spot on that line |
| `TypeError` | The kind of error: something was the wrong sort of thing for what the code tried to do |
| `undefined` | JavaScript's word for "nothing has been put here" |
| `reading 'toUpperCase'` | The code asked that "nothing" for `toUpperCase` |
| `at shout (...:2:20)` | Inside `shout`, line 2, character 20 |
| `at printItem (...:6:3)` | `shout` was called from line 6 |
| `at Object.<anonymous> (...:11:1)` | `printItem` was called from line 11. This label means code outside your functions |

**Step 5: follow the bad value backwards.** Read your `at` lines from top to bottom. At each one, ask, "Where did this line get the value?"

```mermaid
flowchart TD
    A["Line 11: record is labelled nmae, not name<br/>(the mistake)"] --> B["Line 6: item.name finds nothing,<br/>hands undefined to shout"]
    B --> C["Line 2: name.toUpperCase() fails<br/>(the error surfaces)"]
```

*Why:* line 2 is correct for the first fruit, so rewriting it would be treating the symptom. The typo is on line 11.

**Step 6: fix, save, rerun.** Change `nmae` to `name` on line 11 and save.

```text
$ node receipt.js
Start
MANGO
BANANA
Done
```

> [!warning] "Error text is noise. Run it again."  
> Rerunning an unchanged file here reads the same instructions and the same data, so it fails the same way. Programs that depend on outside things, such as a network, can vary between runs. A run that happens to succeed still has not told you what was wrong. Read the report first.

### Faded Example

Make a folder `parcels` inside `projects`, and save this there as `send.js`:

```text
 1  function stamp(city) {
 2    console.log("To: " + city.toUpperCase());
 3  }
 4
 5  function ship(parcel) {
 6    stamp(parcel.city);
 7  }
 8
 9  console.log("Packing");
10  ship({ city: "Cebu" });
11  ship({ town: "Davao" });
12  console.log("Shipped");
```

> [!question] Fill the blanks before running it  
> Your terminal is still in `/home/you/projects/stall`.
>
> 
>
```text
$ cd ________
$ node ________
________            (first line printed)
________            (second line printed)
/home/you/projects/parcels/send.js:2
TypeError: Cannot read properties of undefined (reading 'toUpperCase')
    at stamp (/home/you/projects/parcels/send.js:2:29)
    at ship (/home/you/projects/parcels/send.js:6:3)
    at Object.<anonymous> (/home/you/projects/parcels/send.js:11:1)
```
>
> Done for you: the message says that whatever sits before `.toUpperCase()` was `undefined`. On line 2, that is `city`.
>
> Your turn:
>
> 1. The error surfaced on line ___.
> 2. Line 6 read the label ___ from the record.
> 3. The mistake was made on line ___.
> 4. The one edit that fixes it is ___.

> [!check]- Answer & Why  
> Commands: `cd ../parcels` (up one folder, then into `parcels`) and `node send.js`.
>
> Printed first: `Packing`, then `To: CEBU`. Lines run before the failing one still take effect.
>
> 1. Line 2.
> 2. `city`.
> 3. Line 11. The record uses `town`, so reading `city` finds nothing.
> 4. Change `town` to `city` on line 11, then save.
>
> After the fix you see `Packing`, `To: CEBU`, `To: DAVAO`, `Shipped`.

### Boundary Conditions & Failure Modes

**A trace shows where an error surfaced, which may not be where the bad value was created.** Reading a label that does not exist gives `undefined` without any complaint. The failure comes later, when code tries to use it. Sometimes the top line is the mistake and sometimes it is only the victim, so check where its values came from.

**A `SyntaxError` behaves differently.** It means Node could not make sense of the file's written form, like a sentence with broken punctuation.

> [!question] Quick check  
> This file is missing a quotation mark on line 2. Does `Opening` get printed?
>
> 
>
```js
console.log("Opening");
console.log("Welcome);
console.log("Closing");
```

> [!check]- Answer & Why  
> No. Node must be able to read the whole file before it runs any of it, so nothing prints.
>
> 
>
```text
/home/you/projects/a/syntax.js:2
console.log("Welcome);
            ^^^^^^^^^^

SyntaxError: Invalid or unexpected token
    at wrapSafe (node:internal/modules/cjs/loader:1900:18)
```
>
> Every `at` line here is Node's own code. Your clue is the **top** of the report: `syntax.js:2`. The reported spot is where Node got stuck. For other punctuation mistakes, such as a missing `}`, that can be well after the real slip.

**Other limits to remember:**

- The first `at` line may be inside `node:`. Look for the first one that names **your** file.
- Line numbers inside `node:` files and some wording differ between Node versions.
- Some editors save automatically. The rule still holds: Node runs what is on disk when you press Enter.

### Exit Check (Unassisted Problem & Transfer)

Attempt both without opening the keys or looking back. You pass when your file, output, origin line and fix are all correct.

> [!question] Problem 1: the menu  
> Save this as `menu.js` in a new folder `menu` inside `projects`. Your terminal is in `/home/you/projects/parcels`.
>
> 
>
```text
 1  function printDish(dish) {
 2    console.log("Dish: " + dish.name);
 3    printPrice(dish.price);
 4  }
 5
 6  function printPrice(amount) {
 7    console.log("Price: " + amount.toFixed(2));
 8  }
 9
10  console.log("Menu");
11  printDish({ name: "Adobo", price: 120 });
12  printDish({ name: "Sinigang", cost: 150 });
13  console.log("End");
```
>
> `.toFixed(2)` writes a number with two decimal places.
>
> **Before running**, write down the commands you need, every line that prints before any error, and the line where it fails. **Then run it**, use the trace to find the mistake, fix it and rerun.

> [!check]- Answer & Why  
> Commands: `cd ../menu`, then `node menu.js`.
>
> Output before the error:
>
> 
>
```text
Menu
Dish: Adobo
Price: 120.00
Dish: Sinigang
```
>
> The second dish's name prints because line 2 runs before line 3 reaches the price.
>
> Your lines in the trace are `7:34` (in `printPrice`), then `3:3` (in `printDish`), then `12:1`. The error surfaces on line 7. The mistake is on line 12, where the label is `cost` but line 3 reads `price`.
>
> Fix line 12 and save. The last lines become `Price: 150.00` and `End`. Editing line 7 would be the wrong repair, since it worked for the first dish.

> [!question] Problem 2 (transfer): no crash  
> `projects/shop/order.js` contains:
>
> 
>
```text
1  function printOrder(order) {
2    console.log("Buyer: " + order.name);
3    console.log("Item: " + order.item);
4  }
5
6  printOrder({ name: "Ana", item: "rice" });
7  printOrder({ nmae: "Ben", item: "eggs" });
8  console.log("Done");
```
>
> Your terminal is in `projects`. Give the command, predict the full output, say whether there is a stack trace, and explain how you would find the mistake.

> [!check]- Answer & Why  
> Command: `node shop/order.js`. A path can include a folder, starting from the working directory. Moving with `cd shop` and then running `node order.js` also works.
>
> 
>
```text
Buyer: Ana
Item: rice
Buyer: undefined
Item: eggs
Done
```
>
> There is **no stack trace**. Joining text to `undefined` is allowed, so nothing fails. To find the mistake, start from the wrong output. `Buyer: undefined` comes from line 2, which reads `name`. It is the second order, so check line 7, where the label is misspelled `nmae`. Fix it, save and rerun.
>
> The lesson: a run without errors can still be wrong, so compare the output with what you expected.

### Retention Anchors

| When you see this | Do this |
| --- | --- |
| `Cannot find module '...'` | Compare the path shown with `pwd` and `ls` |
| Your change had no effect | Check that you saved, then check which file you ran with `pwd` and `cat` |
| An error with a trace | Read the message, then the first `at` line naming your file, then follow the lines down |
| `SyntaxError` | Read the file and line at the top; no line of the file has run |
| `undefined` in the output, no error | Find the line that printed it and trace where its value came from |

**Invariants**

- Node runs **saved files**, located from your **working directory**.
- The top of your part of the trace is where the failure **surfaced**. The **cause** may be further back.

**Traps**

- Rerunning instead of reading.
- Changing the line that crashed before asking where its value came from.
- Treating "no error" as "correct".

**Next:** Values, Bindings, and Control Flow as a State Trace, where you follow how a program's stored information changes line by line.
