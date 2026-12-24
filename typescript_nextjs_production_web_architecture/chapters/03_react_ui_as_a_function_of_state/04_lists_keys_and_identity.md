## Lists, Keys, and Identity

*Chapter 3 · Unit 28 of 69. Examples assume the React + TypeScript project you have been using in this chapter.*

### Advance Organizer

**Refresher:** each render reads a fixed snapshot of state, and calling a state setter asks React to render again with the new value.

That raises a question. If your component functions run again from scratch, **how does React know which remembered state belongs to which component on screen?** With one counter the answer seems obvious. With a list that can be sorted, filtered, or added to, it is not, and a wrong answer means a note, a checkmark, or a half-typed message appears on the wrong row.

Four terms first:

| Term | Plain meaning |
| --- | --- |
| **Instance** | One particular occurrence of a component on screen, with its own memory. Three rows means three instances of one component. |
| **Siblings** | Elements that sit directly inside the same parent. |
| **UI tree** | The nesting of parents and children that your JSX describes. |
| **Reconciliation** | React's process of matching the new render's description against what already exists. |

### Entry Prediction

Each row below remembers two things: a star (React state) and whatever you type in its note box (held by the browser's input element).

```tsx
import { useState } from "react";

type Task = { readonly id: string; readonly title: string };

function TaskRow({ title }: { title: string }) {
  const [starred, setStarred] = useState(false);
  return (
    <li>
      <button onClick={() => setStarred(!starred)}>{starred ? "★" : "☆"}</button>
      {title} <input placeholder="note" />
    </li>
  );
}

export function TaskList() {
  const [tasks, setTasks] = useState<readonly Task[]>([
    { id: "t1", title: "Pay rent" },
    { id: "t2", title: "Buy rice" },
  ]);

  function addToTop() {
    const task: Task = { id: crypto.randomUUID(), title: "Call Mom" };
    setTasks([task, ...tasks]);
  }

  return (
    <div>
      <button onClick={addToTop}>Add to top</button>
      <ul>
        {tasks.map((task, index) => (
          <TaskRow key={index} title={task.title} />
        ))}
      </ul>
    </div>
  );
}
```

> [!question] Commit before reading on  
> You star **Pay rent**, type `due Friday` in its box, then click **Add to top**. Which row now shows the star and the note?  
> (A) Pay rent (B) Call Mom (C) Neither, because both are cleared

> [!check]- Answer & Why  
> **(B) Call Mom.** The key is the array index. Before the click, key `0` meant "Pay rent". After the click, key `0` means "Call Mom". React sees the same key and the same component type, so it keeps that instance, with its star and its input, and only hands it a new `title`.
>
> If you chose (A), you expected React to follow the *data*. It follows the *identity you give it*, and here the identity was "first place in line".

### Intuition to Formalism (Concreteness Fading)

#### The concrete picture

Picture numbered desks in an office. You leave a sticky note on desk 1. Overnight a new employee is seated at desk 1 and everyone else shifts down one. The sticky note does not move, so the new person now has your note.

If notes were attached to **employee ID badges** instead, they would follow each person to any desk. Array indexes are desk numbers. Data IDs are badges.

#### The same event, drawn two ways

```mermaid
flowchart LR
  subgraph INDEX["key = index (wrong row keeps the memory)"]
    direction LR
    A0["old key 0<br/>Pay rent, starred"] -->|same key| B0["new key 0<br/>Call Mom, starred"]
    A1["old key 1<br/>Buy rice"] -->|same key| B1["new key 1<br/>Pay rent"]
    N1["no old match"] -.->|create| B2["new key 2<br/>Buy rice"]
  end
  subgraph ID["key = task.id (memory follows the task)"]
    direction LR
    C1["old t1<br/>Pay rent, starred"] -->|same key| D1["new t1<br/>Pay rent, starred"]
    C2["old t2<br/>Buy rice"] -->|same key| D2["new t2<br/>Buy rice"]
    N2["no old match"] -.->|create| D3["new t3<br/>Call Mom"]
  end
```

#### A runnable model of the matching

This is a **toy model**, not React's real code. It shows only the matching decision. Save it as `model.ts` and run `node model.ts` (Node.js 24 runs this kind of TypeScript file directly).

```ts
type Rendered = { key: string; type: string; title: string };
type Instance = Rendered & { note: string };

function reconcile(previous: readonly Instance[], next: readonly Rendered[]): Instance[] {
  return next.map((child) => {
    const match = previous.find((p) => p.key === child.key && p.type === child.type);
    return { ...child, note: match ? match.note : "" };
  });
}

const rows = [
  { id: "t1", title: "Pay rent", note: "due Friday" },
  { id: "t2", title: "Buy rice", note: "" },
];
const after = [{ id: "t3", title: "Call Mom" }, ...rows];

function trial(label: string, keyOf: (id: string, index: number) => string) {
  const previous = rows.map((r, i) => ({
    key: keyOf(r.id, i), type: "TaskRow", title: r.title, note: r.note,
  }));
  const next = after.map((r, i) => ({ key: keyOf(r.id, i), type: "TaskRow", title: r.title }));
  console.log(label, reconcile(previous, next).map((p) => `${p.title}: "${p.note}"`));
}

trial("index keys", (_id, index) => String(index));
trial("id keys", (id) => id);
```

Trace the `index keys` run:

| New child | Key | Old instance with that key | Note it ends up with |
| --- | --- | --- | --- |
| Call Mom | `"0"` | Pay rent | `due Friday` (wrong) |
| Pay rent | `"1"` | Buy rice | empty (lost) |
| Buy rice | `"2"` | none | empty (fresh) |

In the `id keys` run, `"t1"` finds `"t1"`, so `due Friday` stays with Pay rent.

#### The abstract rule

```text
identity of a child = its parent + its key (or, with no key, its position)

same identity AND same component type  → KEEP the instance (state survives, new props arrive)
anything else                          → CREATE a fresh instance; DISCARD unmatched old ones
```

```mermaid
flowchart TD
  C["A child in the new render"] --> Q{"Old child under this parent<br/>with the same key,<br/>or same position if unkeyed?"}
  Q -->|no| F["Create fresh, initial state"]
  Q -->|yes| T{"Same component type?"}
  T -->|yes| K["Keep state and DOM node,<br/>pass new props"]
  T -->|no| D["Discard old instance and everything inside it,<br/>then create fresh"]
```

#### Worked Example: repairing the task list

1. **Find the memory.** `starred` lives in `TaskRow`'s state. The note text lives in the row's DOM input. Both belong to an instance.
2. **Ask what changes the order.** "Add to top" shifts every existing task down, so index identity is unsafe.
3. **Find a value that belongs to the task itself.** `task.id` plays the role of a primary key.
4. **Check when that value is made.** `crypto.randomUUID()` runs once, inside the click handler, when the task is created. It is then stored with the task and never regenerated.
5. **Put the key on the element that `map` returns.** That is `TaskRow`, not the `<li>` inside it, because React is comparing the siblings produced by `map`.

```tsx
{tasks.map((task) => (
  <TaskRow key={task.id} title={task.title} />
))}
```

6. **Repeat the experiment.** Star Pay rent, type a note, add to top. Both stay with Pay rent. React moves the existing row down and creates one new row for Call Mom.

Note that `key` is an instruction to React, **not a prop**. `TaskRow` cannot read it. If a row needs the ID, pass it separately: `<TaskRow key={task.id} taskId={task.id} ... />`.

### First-Principles Mechanism & Misconceptions

#### Why React needs a rule at all

Your JSX produces new element objects on every render. Those objects are descriptions and remember nothing. The memory (state, DOM nodes) is held by React and the browser between renders. So each time, React must pair **new descriptions** with **old memory**.

React cannot read your intent. Two renders showing `[Pay rent, Buy rice]` and then `[Call Mom, Pay rent, Buy rice]` could mean "one task was inserted" or "two tasks were renamed and one was appended". Position is a cheap default guess. A key is you stating the answer.

A good key is:

- **Stable:** the same item gets the same key on every render.
- **Unique among siblings:** it does not need to be unique across the whole app.
- **Tied to the item,** not to the slot it occupies.

#### Boundary conditions

- **Index keys are safe only when items never reorder and are never inserted or removed mid-list.** Sorting, filtering, prepending, and deleting from the middle all break this.
- If rows hold no memory at all, index keys can still *look* correct, because props overwrite everything visible. The bug appears as soon as someone adds an input or state to the row.
- Keys only match **within one parent**. Moving a row from a "Todo" list to a separate "Done" list creates a fresh instance, even with the same key.
- A discarded instance is gone. Bringing the same key back later starts from initial state.

#### Misconception 1: "Keys only silence a console warning"

> [!question] Predict  
> Rows A, B, C use `key={index}`, so the console shows no missing-key warning. Each row is starred or not. Only **A** is starred. You delete A. Which rows show a star?

> [!check]- Answer & Why  
> **B shows the star.** The keys were `0, 1, 2` and are now `0, 1`. React keeps instances `0` and `1` and discards instance `2`, which was **C's** instance, not A's. Instance `0`, still starred, now receives B's title.

**Refute:** the warning was silent and the program was still wrong. When you give no key, React already falls back to position, so writing `key={index}` usually changes only the warning, not the behavior.

**Repair:** treat a key as a claim, "this is the same thing as last time". Make sure the claim is true.

#### Misconception 2: "Toggling a condition always resets a component's state"

```tsx
function Counter({ label }: { label: string }) {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>{label}: {count}</button>;
}

function Match() {
  const [isHome, setIsHome] = useState(true);
  return (
    <div>
      {isHome ? <Counter label="Home" /> : <Counter label="Away" />}
      <button onClick={() => setIsHome(!isHome)}>Switch team</button>
    </div>
  );
}
```

> [!question] Predict  
> You click the counter three times, then click **Switch team**. What does the counter button read?

> [!check]- Answer & Why  
> **`Away: 3`.** The ternary has two `<Counter>` tags in the source code, but each render produces only one, in the same position, with the same type. React sees one instance whose `label` prop changed.

**Refute:** React compares what was *rendered*, not which line of code produced it.

**Repair:** if the two are different things, say so with `key="home"` and `key="away"`. Switching then discards one instance and creates the other. Switching back starts at 0 again, not at the old score.

A related surprise: in `{showHint && <p>Hint</p>}<Counter label="Home" />`, hiding the hint does **not** shift the counter. The `false` left behind still occupies the first position.

#### Faded Example: the wrong-recipient draft

This is a reliability problem with real consequences: a reply typed for one customer gets sent to another.

```tsx
type Customer = { readonly id: string; readonly name: string };

const ana: Customer = { id: "c1", name: "Ana" };
const ben: Customer = { id: "c2", name: "Ben" };

function ReplyBox({ customerName }: { customerName: string }) {
  const [draft, setDraft] = useState("");
  return (
    <label>
      Reply to {customerName}
      <textarea value={draft} onChange={(e) => setDraft(e.target.value)} />
    </label>
  );
}

function Inbox() {
  const [selected, setSelected] = useState<Customer>(ana);
  return (
    <div>
      <button onClick={() => setSelected(ana)}>Ana</button>
      <button onClick={() => setSelected(ben)}>Ben</button>
      <ReplyBox /* ??? */ customerName={selected.name} />
    </div>
  );
}
```

**Step 1 (done for you):** `ReplyBox` has the same type and position for both customers, so a draft typed for Ana stays in the box when you pick Ben.

> [!question] Step 2 (yours)  
> What replaces `/* ??? */`?

> [!check]- Answer & Why  
> `key={selected.id}`. A different customer now means a different identity, so React creates a fresh `ReplyBox` with an empty draft. Use the ID rather than the name, since two customers can share a name.

> [!question] Step 3 (yours)  
> After the fix, you type for Ana, visit Ben, and return to Ana. Is her draft there? If the product requires it, where should drafts live?

> [!check]- Answer & Why  
> **No.** Her instance was discarded when you switched. To keep drafts, store them in `Inbox` state, organized by customer ID (type `{ [customerId: string]: string }`), update that object immutably, and pass the selected draft and a change handler down to `ReplyBox`. The data then survives regardless of which instance is on screen.
>
> The key prevents an accidental mix-up in the interface. It is **not** a security control: the server must still check who is allowed to message whom.

### Contrasting Cases

#### Three keys for the same list

| Code | After a sort | Verdict |
| --- | --- | --- |
| `key={task.id}` | State follows each task | Correct |
| `key={index}` | State stays in each position | Wrong for this list |
| `key={Math.random()}` | Every row is recreated on **every render** | Non-example: it is not an identity at all |

With random keys, typed notes and stars vanish whenever the parent re-renders. Duplicate keys are also invalid: React warns, and rows may be duplicated or dropped.

#### Preserve or reset?

| Change between renders (`flag` flips) | Result | Reason |
| --- | --- | --- |
| `flag ? <Counter label="A" /> : <Counter label="B" />` | Preserved | Same position, same type |
| `flag ? <Counter label="A" /> : <p>Closed</p>` | Reset | Type changes |
| `{flag && <Counter label="A" />}{!flag && <Counter label="B" />}` | Reset | Two different positions |
| `flag ? <div><Counter label="A" /></div> : <section><Counter label="A" /></section>` | Reset | Parent type changes, so everything inside is discarded |

#### Non-example: a component defined inside a component

```tsx
function Form() {
  const [clicks, setClicks] = useState(0);

  function NameField() {            // a NEW function object on every Form render
    const [name, setName] = useState("");
    return <input value={name} onChange={(e) => setName(e.target.value)} />;
  }

  return (
    <div>
      <NameField />
      <button onClick={() => setClicks(clicks + 1)}>Clicked {clicks}</button>
    </div>
  );
}
```

Type a name, click the button, and the field empties. "Same component type" means **the same function reference**. Two functions with identical code are still different objects, just as two `{}` literals are not `===`. Move `NameField` outside `Form` to fix it.

### Exit Check (Unassisted Production)

Answer each one before opening its key.

> [!question] 1 · Mechanism recall  
> In your own words: what two things must match for React to keep an instance's state, and what stands in for identity when there is no key?

> [!check]- Answer & Why  
> Under the same parent, the **identity** (key) and the **component type** must both match. With no key, **position** among the siblings is the identity. The data shown in the props plays no part, which is why the same instance can be handed a completely different task.

> [!question] 2 · Discrimination  
> In which of these are index keys safe?  
> (a) The seven weekday names, fixed  
> (b) A log that only ever appends to the end  
> (c) The same log, trimmed to drop the oldest entry once it holds 100  
> (d) A product table sortable by price

> [!check]- Answer & Why  
> **(a) and (b).** In both, an existing item never changes index. **(c)** removes from the front, so every remaining item shifts. **(d)** reorders. A stable ID would be correct in all four, so prefer it whenever you have one.

> [!question] 3 · Novel transfer  
> This playlist has identity bugs. **First predict:** you like "Anak", type "slow intro" in the note box while "Anak" is selected, select "Himala", and then remove "Anak". What is in the note box after selecting "Himala", and which song shows as liked after the removal? **Then fix the code.**
>
> 
>
```tsx
type Song = { readonly id: string; readonly title: string };

function SongRow(props: { title: string; onSelect: () => void; onRemove: () => void }) {
  const [liked, setLiked] = useState(false);
  return (
    <li>
      <button onClick={() => setLiked(!liked)}>{liked ? "♥" : "♡"}</button>
      <button onClick={props.onSelect}>{props.title}</button>
      <button onClick={props.onRemove}>Remove</button>
    </li>
  );
}

function NoteEditor({ title }: { title: string }) {
  const [note, setNote] = useState("");
  return <label>Note for {title}<input value={note} onChange={(e) => setNote(e.target.value)} /></label>;
}

export function Playlist() {
  const [songs, setSongs] = useState<readonly Song[]>([
    { id: "s1", title: "Anak" },
    { id: "s2", title: "Himala" },
    { id: "s3", title: "Tala" },
  ]);
  const [selectedId, setSelectedId] = useState("s1");
  const selected = songs.find((s) => s.id === selectedId);

  return (
    <div>
      <ul>
        {songs.map((song, index) => (
          <SongRow
            key={index}
            title={song.title}
            onSelect={() => setSelectedId(song.id)}
            onRemove={() => setSongs(songs.filter((s) => s.id !== song.id))}
          />
        ))}
      </ul>
      {selected && <NoteEditor title={selected.title} />}
    </div>
  );
}
```

> [!check]- Answer & Why  
> **Prediction:** the note box still says "slow intro", now labelled "Himala". After removing "Anak", **"Himala" shows as liked**.
>
> - `NoteEditor` keeps the same type and position, so only its `title` changes.
> - Row keys go from `0, 1, 2` to `0, 1`. React discards instance `2` (originally Tala's), and the liked instance `0` receives Himala's title.
>
> **Fix:** two keys.
>
> 
>
```tsx
<SongRow key={song.id} /* other props unchanged */ />
{selected && <NoteEditor key={selected.id} title={selected.title} />}
```
>
> The first makes the like follow its song. The second deliberately resets the editor per song. Resetting stops the wrong-song display but does not *save* notes. To save them, keep notes in `Playlist` state by song ID.

> [!question] 4 · Spiral link (Objects, Arrays, and References)  
> With `key={task.id}`, you run `setTasks(tasks.map((t) => t.id === "t1" ? { ...t, title: "Pay rent today" } : t))`. The `t1` object is now a **new reference**. Does its row lose its star? Why does a new *component function* reference behave differently?

> [!check]- Answer & Why  
> **The star stays.** React matches this row by key (`"t1"`) and type (`TaskRow`), not by the reference of the data object. The new object simply supplies a new `title`.
>
> A component function **is** the type, and types are compared by reference. A new function means a different type, so React discards the old instance.

### Retention Anchors

**Primitives**

- State belongs to an **instance**, and an instance is located by parent, key or position, and type.
- A key is an identity claim among siblings.

**Causal edges**

- Same identity and type → state preserved, props updated.
- Different key or type → old instance discarded, fresh state.
- Index key + insert, remove, or reorder mid-list → state lands on the wrong item.
- New key on purpose → clean reset.

**Refuted**

- ~~Keys only silence a warning.~~ They decide which state survives and where it goes.
- ~~Toggling a condition always resets state.~~ Same type in the same position keeps it.
- ~~Two `<Counter>` tags in the code mean two instances.~~ Only what is rendered counts.
