## Objects, Arrays, and References

### Advance Organizer

**Where you are.** You have traced how names get values as a program runs, and how functions keep access to names. So far most values were single things, like a number or a string. Real applications work with *grouped* data: a user with a name and settings, or a list of tasks.

**The problem this solves.** Two parts of a program can hold the *same* group of data. If one part changes it, the other sees the change, even if it never asked for one. In a web application, that could mean one screen quietly altering data that another screen relies on.

| You already know | This unit adds | Later you will use it for |
| --- | --- | --- |
| A name is bound to a value | Some values are *shared* rather than duplicated | Reasoning about who can see a change |
| Functions receive values | A function can change its caller's data | Writing predictable functions |
| Closures keep access to names | A kept name can lead to data that changes | Updating screen and server data safely |

**Prerequisite refresher:** a *closure* is a function that keeps access to the names around the place where it was created, so it sees their current values rather than a snapshot.

All code here is plain JavaScript, which TypeScript also builds on. Save a snippet as a `.js` file and run it with `node file.js`.

### Entry Prediction

Two terms first:

- An **object** is a group of named slots, written with `{ }`. Each slot is a **property**. `player.score` means "the `score` slot of `player`".
- A **primitive** is a single value, such as a number, string, or boolean.

> [!question] Commit before reading on  
> Write down the two lines this program prints.
>
> 
>
```js
const score = 10;
let scoreCopy = score;
scoreCopy = 11;

const player = { name: "Ana", score: 10 };
const samePlayer = player;
samePlayer.score = 11;

console.log(score, scoreCopy);
console.log(player.score, samePlayer.score);
```

> [!check]- Answer & Why
>
> 
>
```
10 11
11 11
```
>
> `scoreCopy = 11` gives the name `scoreCopy` a new value, and `score` is untouched. But `const samePlayer = player` did **not** make a second player. Both names lead to one object, so a change made through either name is visible through both.

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete scenario

Imagine a room of lockers.

- A **primitive** is like a number written directly on your sticky note. Copy the note, change your copy, and the first note stays the same.
- An **object** is like the contents of a locker. Your sticky note only says *which locker*. Copy the note, and you now have two notes leading to **one** locker.

That "which locker" information is called a **reference**: a value that leads to an object. Unlike a real locker number, JavaScript never shows it to you and you cannot do arithmetic with it.

#### Stage 2: Memory diagram

In this diagram, a box stands for one object. The box letters are our own labels.

```mermaid
flowchart LR
  score["score: 10"]
  scoreCopy["scoreCopy: 11"]
  player["player"] --> A["Box A<br/>name: Ana<br/>score: 11"]
  samePlayer["samePlayer"] --> A
```

Primitives sit next to their names. Object names have **arrows**.

#### Two different kinds of change

An **array** is an ordered list, written with `[ ]`. Its slots are numbered from 0, so `list[0]` is the first item. `list.push(x)` adds `x` to the end of the existing array.

```js
let a = [1, 2];
let b = a;
a.push(3);   // line 3
a = [9];     // line 4
console.log(a, b); // [ 9 ] [ 1, 2, 3 ]
```

| After line | `a` leads to | `b` leads to | Box A | Box B |
| --- | --- | --- | --- | --- |
| 1 | A | (not yet created) | `[1, 2]` | none |
| 2 | A | A | `[1, 2]` | none |
| 3 | A | A | `[1, 2, 3]` | none |
| 4 | **B** | A | `[1, 2, 3]` | `[9]` |

- Line 3 is a **mutation**: it changes what is inside a box. Every name with an arrow to that box sees it.
- Line 4 is a **reassignment**: it moves one name's arrow. Other names are unaffected.

#### Stage 3: The abstract rules

To draw a memory diagram for any code in this unit:

1. Each `{ }` or `[ ]` object or array written as a value creates a **new box** every time it runs.
2. `=`, passing an argument, and returning copy **what the name holds**: a primitive value, or an arrow. They never copy a box.
3. Writing to `x.slot` or `x[0]`, or calling `push`, follows the arrow and **mutates the box**.
4. Writing `x = ...` moves **only the arrow of `x`**.
5. For two objects, `===` asks "is this the same box?", not "do the contents match?". So `{ n: 1 } === { n: 1 }` is `false`.

#### Worked example: the same rules inside a function

```js
function rename(user) {
  user.name = "Bo";       // step 2
  user = { name: "Cy" };  // step 3
  return user;
}

const original = { name: "Ana" };
const returned = rename(original);  // step 1

console.log(original.name);         // Bo
console.log(returned.name);         // Cy
console.log(original === returned); // false
```

1. The call copies the arrow into the parameter `user`. **Why:** rule 2. Now `original` and `user` lead to Box A.
2. `user.name = "Bo"` mutates Box A. **Why:** rule 3. The caller can see this.
3. `user = ...` points the parameter at new Box B. **Why:** rule 4. `original` still leads to Box A.
4. `return user` hands back the arrow to Box B, so `returned` and `original` are different boxes.

### First-Principles Mechanism & Misconceptions

#### Why sharing happens

A primitive cannot be changed from the inside: you can only give a name a different one. An object *can* be changed from the inside, so it matters which object you have. JavaScript gives each object its own identity and passes around arrows to it. This avoids duplicating large data on every call and lets functions work on the same object. The cost is that a change can reach further than you intended.

#### Misconception 1: "`const` makes an object's contents unchangeable"

> [!question] Predict  
> What happens, line by line?
>
> 
>
```js
const cart = ["pen"];
cart.push("ink");
console.log(cart);
cart = [];
console.log("after");
```

> [!check]- Answer & Why  
> **Refute:** it prints `[ 'pen', 'ink' ]`, so the contents of a `const` array did change. Then `cart = []` stops the program with `TypeError: Assignment to constant variable.`, and `"after"` never prints.
>
> **Repair:** `const` fixes the **name's arrow**. It says nothing about the box at the end of the arrow. `push` mutates the box (allowed). `cart = []` tries to move the arrow (not allowed).

#### Immutable updates and spread

An **immutable update** means building a new value that includes your change, while leaving the existing objects as they were. It is a habit you follow. `const` does not enforce it.

The **spread** syntax `...` copies the slots of one object or array into a new one:

```js
const user = { name: "Ana", visits: 1 };
const next = { ...user, visits: 2 };

console.log(user); // { name: 'Ana', visits: 1 }
console.log(next); // { name: 'Ana', visits: 2 }
```

Read it in order: make a new box, copy every slot of `user` into it, then set `visits` to 2. A later entry wins over an earlier one with the same name. For arrays, `[...list, "x"]` makes a new array with the old items followed by `"x"`.

#### Misconception 2: "Spread makes a deep copy"

A **deep copy** would duplicate every box, including boxes inside boxes.

> [!question] Predict  
> What does the last line print?
>
> 
>
```js
const original = { name: "Ana", prefs: { theme: "light" }, tags: ["new"] };
const copy = { ...original };
copy.name = "Bo";
copy.prefs.theme = "dark";
copy.tags.push("vip");
console.log(original);
```

> [!check]- Answer & Why  
> **Refute:**
>
> 
>
```
{ name: 'Ana', prefs: { theme: 'dark' }, tags: [ 'new', 'vip' ] }
```
>
> `name` stayed, but `theme` and `tags` changed.
>
> **Why:** spread copies what each slot **holds**. The `name` slot holds a primitive. The `prefs` and `tags` slots hold arrows, so the arrows were copied and the inner boxes are shared. This is called a **shallow copy**: one level only.
>
> 
>
```mermaid
flowchart LR
  original["original"] --> A["Box A<br/>name: Ana"]
  copy["copy"] --> B["Box B<br/>name: Bo"]
  A -- prefs --> P["Box P<br/>theme: dark"]
  B -- prefs --> P
  A -- tags --> T["Box T<br/>new, vip"]
  B -- tags --> T
```

**Repair:** create a new box for **every level on the path** to what you change. Reuse boxes you do not change.

```js
const original = { name: "Ana", prefs: { theme: "light" }, tags: ["new"] };
const updated = {
  ...original,                                  // new outer box
  prefs: { ...original.prefs, theme: "dark" },  // new prefs box
  tags: [...original.tags, "vip"],              // new tags array
};

console.log(original.prefs.theme, original.tags); // light [ 'new' ]
console.log(updated.prefs.theme, updated.tags);   // dark [ 'new', 'vip' ]
```

#### Updating lists: `map`, `filter`, `reduce`

Each of these is built into arrays. You give it a function, and it calls that function on the items. The short form `(n) => n * 2` is a function that takes `n` and returns `n * 2`.

| Tool | Question it answers | Result |
| --- | --- | --- |
| `map` | What should each item become? | New array, same length |
| `filter` | Which items should stay? (`true` keeps) | New array, same length or shorter |
| `reduce` | What single result do the items build up to? | Whatever your function accumulates |

#### Worked example: a task list

```js
const tasks = [
  { id: 1, done: false, minutes: 30 },
  { id: 2, done: false, minutes: 20 },
  { id: 3, done: false, minutes: 10 },
];

// Step A: mark task 2 as done
const marked = tasks.map((task) =>
  task.id === 2 ? { ...task, done: true } : task
);

// Step B: keep unfinished tasks
const open = marked.filter((task) => !task.done);

// Step C: add up their minutes
const openMinutes = open.reduce((total, task) => total + task.minutes, 0);

console.log(openMinutes);              // 40
console.log(tasks[1].done);            // false
console.log(marked[0] === tasks[0]);   // true
console.log(marked[1] === tasks[1]);   // false
```

**Step A.** `condition ? x : y` means "if the condition is true, use `x`, otherwise `y`". `map` builds a new array. Task 2 gets a new box because it changes. Tasks 1 and 3 are returned as they are, so their arrows are reused.

```mermaid
flowchart LR
  tasks["tasks"] --> L1["Array L1"]
  marked["marked"] --> L2["Array L2 (new)"]
  L1 -- "0" --> A["id 1<br/>done: false"]
  L2 -- "0" --> A
  L1 -- "1" --> B["id 2<br/>done: false"]
  L2 -- "1" --> B2["id 2 (new)<br/>done: true"]
  L1 -- "2" --> C["id 3<br/>done: false"]
  L2 -- "2" --> C
```

**Step B.** `!` means NOT. `filter` builds another new array holding arrows to tasks 1 and 3. It does not duplicate those tasks.

**Step C.** `reduce` carries a running value, here `total`, starting at the `0` you supplied:

| Visit | `total` coming in | `task.minutes` | `total` going out |
| --- | --- | --- | --- |
| task 1 | 0 | 30 | 30 |
| task 3 | 30 | 10 | 40 |

Always supply the starting value. Without it, `reduce` on an empty array stops with a `TypeError`.

#### Faded example: you complete the path

> [!question] Fill the four blanks  
> Make project `p2` public without mutating `account`.
>
> 
>
```js
const account = {
  owner: "Ana",
  projects: [
    { id: "p1", settings: { isPublic: false, color: "blue" } },
    { id: "p2", settings: { isPublic: false, color: "red" } },
  ],
};

const next = {
  ...account,
  projects: account.projects.map((project) =>
    project.id === "p2"
      ? { ...____, settings: { ...____, isPublic: ____ } }
      : ____
  ),
};
```

> [!check]- Answer & Why  
> In order: `project`, `project.settings`, `true`, `project`.
>
> The path to the change is account → projects array → project `p2` → its settings. All four need new boxes: the outer `{ }`, the array from `map`, the new project, and the new settings. Project `p1` is off the path, so returning `project` safely reuses it.

> [!question] Now predict sharing  
> Using your completed code, give `true` or `false`:
>
> 1. `next.projects === account.projects`
> 2. `next.projects[0] === account.projects[0]`
> 3. `next.projects[1].settings === account.projects[1].settings`

> [!check]- Answer & Why
>
> 1. `false`: `map` always creates a new array.
> 2. `true`: `p1` was returned unchanged, so it is the same box.
> 3. `false`: the settings box is where the change happened, so it had to be new.

#### Boundary conditions

- **Sharing is not automatically a bug.** After an immutable update, reusing unchanged boxes is intended. It stays safe as long as nobody mutates them.
- **Mutation can be fine.** If your function just created an object and no other code has an arrow to it yet, changing it surprises nobody.
- **Some array tools mutate.** `push`, `pop`, `splice`, `sort`, and `reverse` change the existing array.
- **`map` and `filter` do not protect items.** If your function writes to `task.done`, the original task changes.
- **Scope of this model.** It covers plain objects and arrays. Other kinds of objects can behave differently when spread.

### Contrasting Cases

Assume `order` is `{ count: 1, items: ["pen"] }` at the start of **each** column.

|  | Example: change a flat slot | Example: add to a nested list | Non-example: only looks safe |
| --- | --- | --- | --- |
| Code | `const next = { ...order, count: 2 };` | `const next = { ...order, items: [...order.items, "ink"] };` | `const next = { ...order }; next.items.push("ink");` |
| New outer box? | Yes | Yes | Yes |
| New `items` box? | No, not needed | Yes | **No** |
| Did `order` change? | No | No | **Yes**, it now lists `ink` |

"I used spread" is not the test. The test is: **did I write into any box that already existed?**

> [!question] Contrast two sorts  
> `sort` puts an array in order. What are `first` and `second` at the end?
>
> 
>
```js
const first = ["c", "a", "b"];
const sortedFirst = first.sort();

const second = ["c", "a", "b"];
const sortedSecond = [...second].sort();
```

> [!check]- Answer & Why  
> `first` is `["a", "b", "c"]`. `second` is still `["c", "a", "b"]`.
>
> `sort` mutates the array it is called on and returns an arrow to that **same** array, so `sortedFirst === first` is `true`. A new name does not mean a new box. `[...second]` makes a new array first, and `sort` rearranges only that one.

### Exit Check (Unassisted Production)

Work without scrolling up or running code. Run it afterward to compare.

> [!question] 1. Mechanism recall  
> In your own words: what does `const b = a` copy when `a` holds a number, and when `a` holds an object? What exactly does `const` forbid?

> [!check]- Answer & Why  
> For a number, `b` gets the primitive value. For an object, `b` gets a reference to the same object, so no object is duplicated. `const` forbids reassigning that name. It does not forbid mutating the object the name leads to.

> [!question] 2. Discrimination  
> Draw the memory diagram, then write the three printed lines.
>
> 
>
```js
let a = { n: 1, box: { n: 1 } };
const b = a;
const c = { ...a };
a.n = 2;
c.box.n = 3;
a = { n: 4, box: { n: 4 } };
console.log(a.n, a.box.n);
console.log(b.n, b.box.n);
console.log(c.n, c.box.n);
```

> [!check]- Answer & Why
>
> 
>
```
4 4
2 3
1 3
```
>
> - `b` shares the original outer box, so it sees `n = 2`.
> - `c` has its own outer box, made while `n` was 1, so its `n` stays 1.
> - `c` shares the inner box with `b`, so both see 3.
> - The final line assigning `a` only moves `a` to new boxes.

> [!question] 3. Novel transfer: write it yourself  
> Given this cart, write `setQuantity(cart, sku, qty)` and `cartTotal(cart)`. A `sku` is a short code naming a product.
>
> - `setQuantity` returns a new cart and removes any item whose quantity is 0.
> - `cartTotal` returns the sum of `qty * price`.
> - Neither may mutate its input.
>
> 
>
```js
const cart = {
  user: "Ana",
  items: [
    { sku: "pen", qty: 1, price: 2 },
    { sku: "ink", qty: 3, price: 5 },
  ],
};
```
>
> Check your work with `console.log`: the original total is 17, setting `ink` to 1 gives 7, setting `pen` to 0 gives 15, and the original total is **still** 17.

> [!check]- Answer & Why
>
> 
>
```js
function setQuantity(cart, sku, qty) {
  const changed = cart.items.map((item) =>
    item.sku === sku ? { ...item, qty: qty } : item
  );
  return { ...cart, items: changed.filter((item) => item.qty > 0) };
}

function cartTotal(cart) {
  return cart.items.reduce((sum, item) => sum + item.qty * item.price, 0);
}
```
>
> - `map` creates a new array, and spread creates a new box only for the matching item.
> - `filter` removes empty entries without altering the input.
> - The outer spread gives a new cart that points to the new list.
> - `reduce` only reads, and starting at `0` also handles an empty cart.
>
> If your original total changed, look for a write such as `item.qty = qty` into an existing box.

> [!question] 4. Spiral link: closures meet references  
> What prints? Say which names lead to which box.
>
> 
>
```js
function makeReader(settings) {
  return () => settings.theme;
}

let settings = { theme: "light" };
const read = makeReader(settings);

settings.theme = "dark";
console.log(read());

settings = { theme: "blue" };
console.log(read());
```

> [!check]- Answer & Why  
> It prints `dark`, then `dark`.
>
> The closure keeps the **parameter** `settings`, a separate name from the outer `settings`. The call copied the arrow, so both first led to Box A. The mutation changed Box A, which the closure sees. The reassignment moved only the outer name to Box B.
>
> A function written as `() => settings.theme` directly beside the outer `let` would keep the outer name instead, and would print `blue` after the reassignment. As in your earlier state traces, first ask **which binding** is being read, then where it leads.

### Retention Anchors

**Primitives**

- **Reference:** a value that leads to an object.
- **Mutation:** changes the inside of a box.
- **Reassignment:** changes what one name holds.
- **Shallow copy:** a new outer box whose inner arrows are shared.

**Causal edges**

- Copying a reference → two routes to one object → mutation is visible through both.
- Changing nested data immutably → new box at every level on the path → unchanged branches are reused.
- `map` or `filter` → new array → items inside may still be shared.

**Refuted misconceptions**

- ~~`const` freezes contents.~~ It only blocks reassigning the name.
- ~~Spread makes a deep copy.~~ It copies one level.

**One question to ask of any line:** *Am I writing into a box that someone else can reach?*
