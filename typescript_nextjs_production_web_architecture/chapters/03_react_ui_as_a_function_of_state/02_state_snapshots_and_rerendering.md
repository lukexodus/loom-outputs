## State, Snapshots, and Re-rendering

### Advance Organizer

**Where this fits:** You can already write a **component**: a function that returns a description of some UI. So far that description depends only on **props**, the inputs handed to the component. This unit adds **state**: data that React remembers for a component between calls, and that can change while the user is looking at the page.

**The problem it solves:** A normal local variable is created fresh each time a function runs, and changing it does not tell React to redraw anything. A counter or a task list needs a value that survives between calls *and* causes a redraw when it changes.

**Refreshers**

- **Elements and components:** React **renders** (calls your component to get element objects) and then **commits** (writes the needed changes into the DOM).
- **Closures:** A function keeps access to the variables of the scope where it was created.
- **References:** A variable holding an object or array holds a reference to it, so copying the variable does not copy the object.

**Lab setup.** The examples use a small React and TypeScript project made with Vite, a tool that serves your files to the browser.

```bash
npm create vite@latest state-lab -- --template react-ts
cd state-lab
npm install
npm run dev
```

Paste each example into `src/App.tsx`, replacing its contents. `console.log` output appears in the console inside your browser's developer tools. The dev server removes types without checking them, so run `npm run build` to see type errors.

---

> [!question] Entry Prediction  
> `useState(0)` asks React to remember a value that starts at `0`. It returns two things: the current value and a function that requests a new one (the **setter**). The square brackets give them names.
>
> 
>
```tsx
import { useState } from "react";

export default function App() {
  const [count, setCount] = useState(0);

  function handleClick() {
    setCount(count + 1);
    setCount(count + 1);
    setCount(count + 1);
    console.log(count);
  }

  return <button onClick={handleClick}>Count: {count}</button>;
}
```
>
> You click once. What is logged, and what does the button show? Write down both answers before continuing.

> [!check]- Answer & Why  
> It logs **0**, and the button shows **Count: 1**.
>
> `count` is a `const` belonging to one call of `App`. No line in the handler can change it, so all three lines mean `setCount(0 + 1)`. If you predicted 3, you pictured the setter as an assignment. The rest of this unit replaces that picture.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one click, frame by frame

Think of each render as one **frame** of a film: a still picture with fixed values. (This is unrelated to the "stack frames" in error traces.)

**Frame 1.** React calls `App`. Inside this call, `count` is `0`. The call creates a `handleClick` that closes over that `0`.

**The click.** Frame 1's handler runs:

| Line executed | `count` in this handler | What React has queued |
| --- | --- | --- |
| first `setCount(count + 1)` | 0 | set to 1 |
| second `setCount(count + 1)` | 0 | set to 1, set to 1 |
| third `setCount(count + 1)` | 0 | set to 1, set to 1, set to 1 |
| `console.log(count)` | 0 | unchanged |

A **queue** is a waiting list processed in the order items arrived.

**After the handler finishes,** React works through the queue: `0 → 1 → 1 → 1`.

**Frame 2.** React calls `App` again. This call gets a *new* `count` constant equal to `1`, and a *new* `handleClick` that closes over `1`.

#### Representational: the cycle

```mermaid
sequenceDiagram
    participant U as User
    participant H as Handler from frame 1
    participant R as React memory
    participant C as App function
    R->>C: render with value 0
    C-->>U: screen shows 0 and creates handler with count 0
    U->>H: click
    H->>R: queue "set to 1"
    H->>R: queue "set to 1"
    H->>R: queue "set to 1"
    Note over H: count is still 0 here
    H-->>R: handler finishes
    R->>C: render again, processing the queue
    C-->>U: frame 2 shows 1
```

Waiting until the handler finishes, then processing all requests together, is called **batching**.

#### Concrete again: several quick clicks

Now the handler waits three seconds before reading the value:

```tsx
async function handleClick() {
  setCount(count + 1);
  await new Promise((resolve) => setTimeout(resolve, 3000));
  console.log("this handler sees", count);
}
```

Put it in `App` and click three times, about half a second apart.

| Click | Handler comes from | Captured `count` | Screen right after | Logged 3 s later |
| --- | --- | --- | --- | --- |
| 1 | frame 1 | 0 | 1 | 0 |
| 2 | frame 2 | 1 | 2 | 1 |
| 3 | frame 3 | 2 | 3 | 2 |

When the first log finally prints, the screen already shows 3. It still prints `0`, because that handler belongs to frame 1.

#### Abstract: the invariant rules

1. **Snapshot.** Each render receives one fixed value for each piece of state. Everything created during that render, including handlers, sees that value forever.
2. **Request.** A setter changes no variable in your code. It queues an update and asks React to render again.
3. **Batch.** React waits for your currently running code to finish before processing the queue.
4. **Queue processing.** A plain value *replaces* the pending result. A function, called an **updater function**, *computes* the next result from the pending one.

With updates $u_1, u_2, \dots, u_n$ in order:

$$
s_{\text{next}} = u_n(\dots u_2(u_1(s_{\text{current}})))
$$

A plain value acts like a function that ignores its input. So `setCount((c) => c + 1)` three times, starting at 0, gives $0 \to 1 \to 2 \to 3$.

#### Faded step: you complete the trace

> [!question] Move the setter after the wait
>
> 
>
```tsx
async function handleClick() {
  await new Promise((resolve) => setTimeout(resolve, 3000));
  setCount(count + 1);
}
```
>
> Starting at 0, you click three times within one second.
>
> 1. What `count` does each of the three handlers capture?
> 2. What does the screen show after all three finish?
> 3. Change one line so that it shows 3.

> [!check]- Answer & Why
>
> 1. **0, 0, 0.** Nothing is queued during that first second, so no new frame exists. All three clicks use frame 1's handler.
> 2. **1.** Each handler eventually requests "set to 0 + 1".
> 3. `setCount((c) => c + 1);`. The updater receives the pending value when React processes it, so it does not depend on the captured `count`: 0 → 1 → 2 → 3.
>
> Compare this with the previous table. There, each click caused a new frame before the next click. Here it did not. **Ask which frame the handler came from, not how many times you clicked.**

---

### First-Principles Mechanism & Misconceptions

#### Why a snapshot?

React cannot reach into a function call that already happened and rewrite its `const`. Instead, React keeps the state value *outside* your function. On each render, `useState` hands the current value to a new call, which stores it in a new local constant.

This also gives you consistency: a handler that started while the user saw certain data keeps working with that data, even if the screen changes while it waits.

Call `useState` at the top level of your component, never inside an `if` or a loop. React matches each call to its stored value by the order of the calls.

#### Runnable experiment: a 30-line model

This is **not React's source code**. It is a simplified model of the rules above, with one state value. Save it as `model.ts` and run `node model.ts` (Node 22.18 or newer).

```ts
type Update = number | ((previous: number) => number);
type Frame = { shown: string; handleClick: () => void };

let stored = 0;              // React's memory, outside the component
let queue: Update[] = [];

function setCount(update: Update): void {
  queue.push(update);        // only records a request
}

function render(): Frame {
  const count = stored;      // this frame's snapshot
  return {
    shown: `Count: ${count}`,
    handleClick() {
      setCount(count + 1);
      setCount(count + 1);
      console.log("inside handler:", count);
    },
  };
}

function click(frame: Frame): Frame {
  frame.handleClick();
  let next = stored;
  for (const u of queue) next = typeof u === "function" ? u(next) : u;
  queue = [];
  if (Object.is(next, stored)) return frame; // same value: no new frame
  stored = next;
  return render();
}

const first = render();
const second = click(first);
console.log(first.shown, "|", second.shown);
```

It prints `inside handler: 0` and then `Count: 0 | Count: 1`. The old frame still exists with its old value.

> [!question] Experiment  
> Replace both setter lines with `setCount((c) => c + 1);`. Predict both printed lines, then run it.

> [!check]- Answer & Why  
> `inside handler: 0`, then `Count: 0 | Count: 2`. The updaters chain inside the queue (0 → 1 → 2). The handler's own `count` is still 0, because updaters change what the *next* frame receives, not what this one holds.

#### Misconception 1: "Calling the setter changes the variable immediately"

This fragment belongs inside a component. `saveToServer` stands for any function that sends data over the network.

```ts
const [badges, setBadges] = useState<readonly string[]>([]);

async function addBadge() {
  setBadges([...badges, "starter"]);
  await saveToServer(badges);
}
```

> [!question] Predict  
> On the first click, what list does the server receive?

> [!check]- Answer & Why  
> **An empty list.** The screen will show `starter`, but `badges` in this handler is still the frame's empty array. The user sees one thing while the server stores another.

**Repair:** compute the next value once, give it a name, and use that name in both places.

```ts
async function addBadge() {
  const next = [...badges, "starter"];
  setBadges(next);
  await saveToServer(next);
}
```

The server must still validate what it receives. Browser state sits on the untrusted side of the client trust boundary.

#### Misconception 2: "Mutate the object, set it again, and React redraws"

To **mutate** means to change an existing object in place.

```tsx
import { useState } from "react";

export default function App() {
  const [bag, setBag] = useState<string[]>(["map"]);

  function addRope() {
    bag.push("rope");
    setBag(bag);
  }

  return <button onClick={addRope}>{bag.join(", ")}</button>;
}
```

> [!question] Predict  
> What does the button show after one click?

> [!check]- Answer & Why  
> Still **map**. React compares the old and new values with `Object.is`, which for arrays and objects asks "is this the very same one in memory?" It is the same array, so React sees no change. The contents are never compared.
>
> React may call your component once more while checking this, then discard the result.

The mutation still happened. If something else later causes a redraw, `rope` may suddenly appear, which makes this bug look random.

**Repair:** build a new array. This is an **immutable update**.

```ts
setBag([...bag, "rope"]);
```

**Make the compiler catch it.** Declare the state as `useState<readonly string[]>(["map"])`. Now `bag.push` is a type error, because a `readonly` array type has no `push`. This protection exists only during type checking; types are erased when the code runs.

#### Copy every level you change

To change one task, you need a new array *and* a new object for that task. Unchanged objects can be shared safely, as long as nobody mutates them.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 270" role="img" font-family="sans-serif" font-size="14">  
 <title>(svg_diagram) Changing one task: new array, one new object, untouched object shared</title>  
 <g fill="none" stroke="currentColor">  
 <rect x="15" y="50" width="190" height="44" rx="6" />  
 <rect x="15" y="190" width="190" height="44" rx="6" stroke-dasharray="6 4" />  
 <rect x="410" y="25" width="215" height="44" rx="6" />  
 <rect x="410" y="112" width="215" height="44" rx="6" />  
 <rect x="410" y="205" width="215" height="44" rx="6" stroke-dasharray="6 4" />  
 <line x1="205" y1="66" x2="410" y2="42" marker-end="url(#tip)" />  
 <line x1="205" y1="80" x2="410" y2="134" marker-end="url(#tip)" />  
 <line x1="205" y1="204" x2="410" y2="58" stroke-dasharray="6 4" marker-end="url(#tip)" />  
 <line x1="205" y1="218" x2="410" y2="228" stroke-dasharray="6 4" marker-end="url(#tip)" />  
 </g>  
 <g fill="currentColor">  
 <text x="30" y="77">old array (frame 1)</text>  
 <text x="30" y="217">new array (frame 2)</text>  
 <text x="422" y="52">A: Read, done: false</text>  
 <text x="422" y="139">B: Practice, done: false</text>  
 <text x="422" y="232">B': Practice, done: true</text>  
 </g>  
</svg>

#### Boundary conditions

- **Batching covers one uninterrupted run of code.** Setters for different state values in the same run produce one redraw. Code after an `await` runs later, in a separate batch.
- **Separate clicks are separate batches.** React does not merge two clicks into one.
- **Updaters fix "next depends on previous".** They do not refresh a variable you captured earlier.
- **Updaters must be pure:** same input, same output, with no mutation and no outside effects such as network calls. In development, this lab's Strict Mode (a React checking mode) calls updaters and components twice to help expose violations.

---

### Contrasting Cases

#### Which of these redraws correctly?

| Code | New frame? | Result |
| --- | --- | --- |
| `let clicks = 0;` in the component, then `clicks += 1` in a handler | No | **Non-example of state.** Screen unchanged, and a later render resets it to 0 |
| `items.push(x); setItems(items);` | No | Same reference, so no update |
| `setItems([...items, x]);` | Yes | Correct for one addition per frame |
| `setItems((prev) => [...prev, x]);` | Yes | Correct even when additions stack up |
| `const copy = [...items]; copy[0].done = true; setItems(copy);` | Yes | **Trap:** looks right, but also mutates the object the old frame holds |

The last row is dangerous because the screen appears correct. Spreading an array copies the list of references, not the objects behind them.

#### Worked example: a stateful task list

The list is drawn as one block of text so you can focus on state.

```tsx
import { useState } from "react";

type Task = {
  readonly id: number;
  readonly title: string;
  readonly done: boolean;
};

function nextId(list: readonly Task[]): number {
  return Math.max(0, ...list.map((t) => t.id)) + 1;
}

export default function App() {
  const [tasks, setTasks] = useState<readonly Task[]>([]);

  function addTask() {
    setTasks((prev) => [
      ...prev,
      { id: nextId(prev), title: "Practice", done: false },
    ]);
  }

  function finishNext() {
    setTasks((prev) => {
      const target = prev.find((t) => !t.done); // first match, or undefined
      if (!target) return prev;
      return prev.map((t) => (t === target ? { ...t, done: true } : t));
    });
  }

  function clearDone() {
    setTasks((prev) => prev.filter((t) => !t.done));
  }

  const lines = tasks.map(
    (t) => `${t.done ? "[x]" : "[ ]"} ${t.id}. ${t.title}`,
  );

  return (
    <main>
      <button onClick={addTask}>Add</button>
      <button onClick={finishNext}>Finish next</button>
      <button onClick={clearDone}>Clear done</button>
      <pre>{lines.join("\n")}</pre>
    </main>
  );
}
```

**Why each decision:**

1. `useState<readonly Task[]>([])`: an empty array gives TypeScript nothing to infer from, so you state the element type. Without it, the type is `never[]`.
2. `addTask` uses an updater because the new list and ID both depend on the previous list.
3. `finishNext` returns `prev` when there is nothing to do. Same reference means no visible update, which is intended here.
4. `map` creates a new array, `{ ...t, done: true }` creates a new object for the one changed task, and the others are reused.
5. `filter` creates a new array without touching the old one.

#### Faded example

> [!question] Fill the blanks  
> Add these functions to the task list.
>
> 
>
```ts
function reopenAll() {
  setTasks((prev) => prev.______((t) => ______));
}

function removeLast() {
  // slice(start, end) returns a new array; -1 means "stop before the last"
  setTasks((prev) => ______);
}

function addTwo() {
  addTask();
  addTask();
}
```
>
> Fill the blanks. Then explain whether `addTwo` adds one task or two.

> [!check]- Answer & Why
>
> 
>
```ts
setTasks((prev) => prev.map((t) => ({ ...t, done: false })));
setTasks((prev) => prev.slice(0, -1));
```
>
> `map` returns a new array, and the spread gives each task a new object. The extra parentheses make the arrow function return an object instead of reading `{` as the start of a block.
>
> `addTwo` adds **two**, with different IDs. The second updater receives the list produced by the first. Had `addTask` used `[...tasks, newTask]`, both calls would start from the same snapshot and only one task would be added.

---

### Exit Check (Unassisted Production)

Answer without scrolling up.

> [!question] 1. Mechanism recall  
> Explain what happens between calling a setter and seeing the new value on screen. Where is the new value at each stage?

> [!check]- Answer & Why  
> The setter adds an update to React's queue, and your current variables stay unchanged. Your code finishes. React renders the component again, processing the queue to produce the new value, which `useState` returns into a new constant. React then commits any differences to the DOM.
>
> If your answer included "the variable changes", revisit the frame table.

> [!question] 2. Discrimination  
> `count` is 0. Give the resulting value for each separate handler.
>
> 
>
```ts
// A
setCount(count + 5);
setCount((c) => c + 1);

// B
setCount((c) => c + 1);
setCount(count + 5);

// C
setCount((c) => c + 1);
setCount(count);
```

> [!check]- Answer & Why
>
> - **A = 6:** replace with 5, then add 1.
> - **B = 5:** add 1, then replace with 5. The replacement discards the earlier result.
> - **C = 0:** add 1, then replace with the captured 0. The final value equals the current one, so nothing visibly changes.
>
> Order matters, and a plain value never looks at what is pending.

> [!question] 3. Novel transfer: undoing a failed "Like"  
> This handler shows the new like before the server confirms it, and undoes it on failure. `sendLike` takes 2 seconds and may throw.
>
> 
>
```ts
async function like() {
  setLikes(likes + 1);
  try {
    await sendLike();
  } catch {
    setLikes(likes);
  }
}
```
>
> The screen shows 10. You click, then click again half a second later. The first request fails and the second succeeds. What does the screen show, what should it show, and how do you fix it?

> [!check]- Answer & Why
>
| Event | Handler's `likes` | Screen |
| --- | --- | --- |
| click 1 | 10 | 11 |
| click 2 | 11 | 12 |
| request 1 fails | 10 | **10** |
| request 2 succeeds | 11 | 10 |
>
> It shows **10** but should show **11**. The failure restored an old snapshot and erased the second like too.
>
> 
>
```ts
setLikes((n) => n + 1);
try {
  await sendLike();
} catch {
  setLikes((n) => n - 1);
}
```
>
> **Reliability rule:** undo your own change; do not restore everything to how it looked earlier.

> [!question] 4. Spiral link: closures and references
>
> 
>
```ts
const [user, setUser] = useState({ name: "Ana", tags: ["new"] });

function promote() {
  const copy = { ...user };
  copy.tags.push("admin");
  setUser(copy);
}
```
>
> Does the screen update? What is wrong anyway? Write the fix. Then explain why `user` inside `promote` never becomes `copy`.

> [!check]- Answer & Why  
> It **updates**, because `copy` is a new object. But `copy.tags` and `user.tags` refer to the same array, so the old snapshot was mutated.
>
> 
>
```ts
setUser({ ...user, tags: [...user.tags, "admin"] });
```
>
> `promote` closes over the `user` constant of the render that created it. The next render creates a different constant and a different `promote`.

> [!question] 5. Production: write a packing list from a blank file  
> Write `App.tsx` without copying the worked example.
>
> - An item has `id`, `name`, and `packed`. The list starts empty, and `items.push(...)` must be a type error.
> - **Add socks** adds one item.
> - **Add two shirts** adds two items with different IDs in one click.
> - **Pack next** marks the first unpacked item.
> - **Rotate** moves the first item to the end.
> - **Remove packed** removes every packed item.
> - Show the list as text, including each ID and packed status.
>
> Test these: click every button on an empty list; add two shirts, pack one, rotate, then remove packed. Run `npm run build`.

> [!check]- Answer & Why
>
> 
>
```tsx
import { useState } from "react";

type Item = {
  readonly id: number;
  readonly name: string;
  readonly packed: boolean;
};

export default function App() {
  const [items, setItems] = useState<readonly Item[]>([]);

  function add(name: string) {
    setItems((prev) => {
      const id = Math.max(0, ...prev.map((i) => i.id)) + 1;
      return [...prev, { id, name, packed: false }];
    });
  }

  function addSocks() {
    add("socks");
  }

  function addTwoShirts() {
    add("shirt");
    add("shirt");
  }

  function packNext() {
    setItems((prev) => {
      const target = prev.find((i) => !i.packed);
      if (!target) return prev;
      return prev.map((i) => (i === target ? { ...i, packed: true } : i));
    });
  }

  function rotate() {
    setItems((prev) => {
      const first = prev[0];
      return first ? [...prev.slice(1), first] : prev;
    });
  }

  function removePacked() {
    setItems((prev) => prev.filter((i) => !i.packed));
  }

  const text = items
    .map((i) => `${i.packed ? "[x]" : "[ ]"} ${i.id}. ${i.name}`)
    .join("\n");

  return (
    <main>
      <button onClick={addSocks}>Add socks</button>
      <button onClick={addTwoShirts}>Add two shirts</button>
      <button onClick={packNext}>Pack next</button>
      <button onClick={rotate}>Rotate</button>
      <button onClick={removePacked}>Remove packed</button>
      <pre>{text}</pre>
    </main>
  );
}
```
>
> Check your own version for these properties:
>
> - No `push`, `splice`, or property assignment on existing state.
> - Updaters wherever the next list comes from the previous one.
> - No duplicate IDs after adding two shirts.
> - Empty-list clicks cause no errors.
>
> Different code is fine if it keeps these properties.

---

### Retention Anchors

**Primitives**

- **State:** a value React keeps for a component between renders.
- **Snapshot:** the fixed state value that one render sees.
- **Setter:** queues an update and requests a render.
- **Updater function:** computes the next value from the pending one.
- **Immutable update:** new references for everything that changed; unchanged parts may be shared.

**Causal edges**

- Setter call → queued update → current code finishes → new render → commit
- Handler created in frame N → sees frame N's values, even after later frames appear
- Next value depends on previous → use an updater
- Same reference → React sees no change

**Refuted misconceptions**

- ~~The setter changes my variable now.~~ It affects what a later render receives.
- ~~Mutating and setting again redraws.~~ React compares identity, not contents.
- ~~A spread copies everything.~~ It copies one level.

**One question for debugging:** *Which frame did this code come from, and what did that frame hold?*
