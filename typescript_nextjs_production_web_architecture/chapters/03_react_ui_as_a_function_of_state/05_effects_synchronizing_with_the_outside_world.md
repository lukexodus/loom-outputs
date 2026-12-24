## Effects: Synchronizing with the Outside World

### Advance Organizer

**Where this sits.** So far in this chapter, a component has been a calculation: props and state go in, and JSX (a description of the screen) comes out.

**What you already have:**

- **State and snapshots (ch03.it02):** each render sees its own fixed copy of state, and calling a setter queues a new render.
- **Async work (ch00.it08):** code pauses at `await`, other code runs meanwhile, and results can arrive in an unexpected order.

**The problem.** Some things live outside React, such as the browser tab's title, a repeating timer, a network connection, or a keyboard listener on the whole window. React calls these **external systems**, meaning anything it does not manage for you. Calculating JSX does not update them. An **Effect** is the tool for keeping an external system matched to what is on screen.

**Three ideas in this unit:**

1. Effects run after commit.
2. Dependencies control when an Effect restarts, and cleanup undoes it.
3. If a value can be calculated, calculate it instead of syncing it.

Two words used throughout: a component **mounts** when it first appears on screen and **unmounts** when it is removed.

---

> [!question] Entry Prediction  
> `useEffect(setup, list)` asks React to run the `setup` function later. The function that `setup` returns is called the **cleanup**.
>
> 
>
```tsx
function Room({ roomId }: { roomId: string }) {
  useEffect(() => {
    console.log("join", roomId);
    return () => console.log("leave", roomId);
  }, [roomId]);

  return <p>Room: {roomId}</p>;
}
```
>
> `Room` appears with `"general"`, then receives `"random"`, then is removed. Ignoring any special development checks, write the log lines in order.

> [!check]- Answer & Why
>
> 
>
```text
join general
leave general
join random
leave random
```
>
> React ends the old synchronization before starting the new one. The second line says `general`, not `random`, because that cleanup function was created during the earlier render and remembers that render's `roomId` (a closure over a snapshot).

---

### Concrete-to-Abstract Model

#### A grounded case: the tab title

```tsx
import { useEffect, useState } from "react";

function Inbox() {
  const [unread, setUnread] = useState(0);

  useEffect(() => {
    document.title = `${unread} unread`; // the text on the browser tab
  }, [unread]);

  return <button onClick={() => setUnread(unread + 1)}>New mail</button>;
}
```

Here is one click, traced:

| Step | Who acts | What happens |
| --- | --- | --- |
| 1. Event | Your handler | Queues `unread` to become `1` |
| 2. Render | React calls `Inbox` | Calculates JSX. Nothing outside changes yet |
| 3. Commit | React | Applies any needed changes to the DOM |
| 4. Effect | React calls your setup | Tab title becomes `1 unread` |

**Commit** is the step where React makes the real page match the JSX. An Effect runs after it, so the Effect acts on a result React has actually applied. Do not assume whether the browser has already repainted the screen at that moment.

Why not set the title during render? Render should only calculate. React may call your component more than once, or discard a render before committing it.

#### The structure

```mermaid
flowchart TD
    R["Render: calculate JSX"] --> C["Commit: update the DOM"]
    C --> M{"Just mounted?"}
    M -- yes --> S["Run setup"]
    M -- no --> D{"A dependency changed?"}
    D -- no --> K["Keep the current setup running"]
    D -- yes --> X["Run previous cleanup with old values"]
    X --> S2["Run setup with new values"]
    U["Component unmounts"] --> L["Run the latest cleanup"]
```

#### Dependencies

The second argument is the **dependency list**. React compares each entry with its value from the previous render using `Object.is`, which behaves like `===` for almost all values. Two separate objects with identical contents count as different.

| You write | Setup runs again |
| --- | --- |
| No list | After every committed render of this component |
| `[]` | Not because of a re-render |
| `[a, b]` | When `a` or `b` differs from last time |

The list is not a free choice. It must include every prop, state value, or component-level variable or function that the Effect reads. Leaving one out means the Effect keeps using an old snapshot.

**The invariant** (the rule that should always hold): every setup has a cleanup that fully undoes whatever it left running, so at most one copy is ever active. Setting a title leaves nothing running, so `Inbox` needs no cleanup.

#### Deriving instead of syncing

A **derived value** is one you can calculate from props or state you already have.

```tsx
const total = price * quantity; // correct: calculated during render, no Effect
```

Use this to decide where code belongs:

| The code's job | Where it goes |
| --- | --- |
| Calculate a value from props or state | In the component body, during render |
| React to a particular user action | In the event handler |
| Keep an external system matched to the screen | In an Effect |

---

### Worked → Faded Practice + Misconception Repair

#### Set up a lab

Vite is a tool that creates a starter project and serves it to your browser. Run:

```bash
npm create vite@latest effects-lab -- --template react-ts
cd effects-lab
npm install
npm run dev
```

Accept the defaults if it asks questions. Open the printed address, then open the browser's **console**, the panel where `console.log` output appears (usually F12, then "Console"). The starter wraps the app in `<StrictMode>` inside `src/main.tsx`. Strict Mode is a set of extra checks used during development.

#### Worked example: a timer

Replace `src/App.tsx` with:

```tsx
import { useEffect, useState } from "react";

function Stopwatch({ stepMs }: { stepMs: number }) {
  const [ticks, setTicks] = useState(0);

  useEffect(() => {
    console.log("setup", stepMs);
    const id = window.setInterval(() => setTicks((t) => t + 1), stepMs);

    return () => {
      console.log("cleanup", stepMs);
      window.clearInterval(id);
    };
  }, [stepMs]);

  return <p>Ticks: {ticks}</p>;
}

export default function App() {
  const [stepMs, setStepMs] = useState(1000);
  const [visible, setVisible] = useState(true);

  return (
    <>
      <button onClick={() => setStepMs(stepMs === 1000 ? 250 : 1000)}>
        Change speed
      </button>
      <button onClick={() => setVisible(!visible)}>Show or hide</button>
      {visible && <Stopwatch stepMs={stepMs} />}
    </>
  );
}
```

#### Why each line is there

1. **An Effect**, because the browser's timer system is outside React.
2. **`setInterval`** asks the browser to queue your callback repeatedly, every `stepMs` milliseconds. Each call runs later as a task on the event loop.
3. **`setTicks((t) => t + 1)`** passes a function to the setter, and React gives it the latest value. The Effect never reads `ticks`, so `ticks` is not a dependency.
4. **`clearInterval(id)`** stops that exact timer. Without it, the timer keeps firing after it is no longer wanted.
5. **`[stepMs]`**, because a new speed requires a new timer.

#### Trace it

| Action | Console in development with Strict Mode | Reason |
| --- | --- | --- |
| Page loads | `setup 1000`, `cleanup 1000`, `setup 1000` | Extra test cycle on mount |
| Change speed | `cleanup 1000`, `setup 250` | Dependency changed |
| Hide | `cleanup 250` | Unmount |
| Show | `setup 250`, `cleanup 250`, `setup 250` | A new mount. `ticks` starts at 0 again |

In development, Strict Mode runs one additional setup and cleanup cycle for every Effect to expose missing cleanup. The production build (the version your users get) does not do this. [react](https://react.dev/reference/react/StrictMode)

**Break it on purpose.** Delete the whole `return () => { ... };` block and reload. Two timers now run, so the count rises by 2 per second. Changing speed adds yet another. Restore the block when you are done.

#### Faded step: close a panel with Escape

`window.addEventListener(name, fn)` tells the browser to call `fn` on every such event. Fill both blanks.

> [!question] Complete the Effect
>
> 
>
```tsx
function Panel({ onClose }: { onClose: () => void }) {
  useEffect(() => {
    function handleKey(event: KeyboardEvent) {
      if (event.key === "Escape") onClose();
    }
    window.addEventListener("keydown", handleKey);
    return ______;
  }, ______);

  return <p>Press Escape to close.</p>;
}
```

> [!check]- Answer & Why
>
> 
>
```tsx
return () => window.removeEventListener("keydown", handleKey);
}, [onClose]);
```
>
> Removal needs the **same function reference** that was added. A new function with identical code would remove nothing.
>
> `onClose` is a prop that the Effect reads, so it is a dependency. If the parent creates a new `onClose` function on every render, the listener is removed and added again each time. That is still correct behavior.

#### Misconception 1: "Effects are where I compute derived values"

```tsx
function Cart({ price }: { price: number }) {
  const [quantity, setQuantity] = useState(1);
  const [total, setTotal] = useState(0);

  useEffect(() => {
    setTotal(price * quantity); // unnecessary Effect
  }, [price, quantity]);

  return (
    <button onClick={() => setQuantity(quantity + 1)}>
      {quantity} items: {total}
    </button>
  );
}
```

With `price` equal to 50, one click produces:

| Moment | `quantity` | `total` | Correct? |
| --- | --- | --- | --- |
| Before the click | 1 | 50 | Yes |
| First render and commit after the click | 2 | 50 | **No** |
| Effect calls `setTotal(100)` |  |  | Queues another render |
| Second render and commit | 2 | 100 | Yes |

React commits an out-of-date total, then has to repair it. **Repair:** delete the `total` state and the Effect, and write `const total = price * quantity;`. One render, and the two numbers cannot disagree.

#### Misconception 2: "`[]` means it runs exactly once, everywhere"

`[]` says only that the Effect reads no changing values, so re-renders do not restart it. Setup can still run again:

- Strict Mode performs the extra cycle on mount in development.
- Removing a component and showing it again is a new mount.
- While you edit code, the development server's live update can restart Effects.
- React 19.2's `<Activity>`, which hides part of the screen while keeping its state, cleans up Effects on hiding and recreates them on showing. [hackernoon](https://hackernoon.com/react-activity-when-a-render-no-longer-guarantees-an-effect)

**Repair:** do not try to block the second run. Make `setup → cleanup → setup` behave the same as a single `setup`.

**Boundary.** Cleanup can stop a timer or remove a listener, but it cannot unsend an email. An action that should happen because the user did something, such as sending or buying, belongs in the event handler.

---

### Exit Check (Production & Transfer)

Answer these without looking back.

> [!question] 1. Trace and explain
>
> 
>
```tsx
function Feed({ topic, theme }: { topic: string; theme: string }) {
  useEffect(() => {
    console.log("subscribe", topic);
    return () => console.log("unsubscribe", topic);
  }, [topic]);

  return <p className={theme}>{topic}</p>;
}
```
>
> In development with Strict Mode: mount with `news` and `light`, change the theme to `dark`, change the topic to `sport`, then unmount.
>
> (a) Write the log. (b) Explain why the extra cycle helps find bugs.

> [!check]- Answer & Why
>
> 
>
```text
subscribe news
unsubscribe news
subscribe news
unsubscribe news
subscribe sport
unsubscribe sport
```
>
> The first three lines come from mounting. The theme change logs nothing: the component renders again, but `theme` is not used by the Effect. The topic change produces lines four and five, and unmounting produces the last.
>
> The extra cycle forces a restart immediately. If cleanup is missing or incomplete, two subscriptions pile up where you can see them, not later after a user has navigated around for a while. In production, lines two and three would not appear.

> [!question] 2. Remove what does not belong  
> `names` is a prop of type `string[]`.
>
> 
>
```tsx
const [query, setQuery] = useState("");
const [matches, setMatches] = useState<string[]>([]);

useEffect(() => {
  setMatches(names.filter((n) => n.includes(query)));
}, [names, query]);

useEffect(() => {
  document.title = `${matches.length} results`;
}, [matches]);
```
>
> Which Effect should go? Rewrite the code and justify each choice.

> [!check]- Answer & Why
>
> 
>
```tsx
const [query, setQuery] = useState("");
const matches = names.filter((n) => n.includes(query));

useEffect(() => {
  document.title = `${matches.length} results`;
}, [matches.length]);
```
>
> The first Effect only calculated data, so it becomes an ordinary line in render. The second updates something outside React, so it stays.
>
> `filter` now creates a new array on every render. Depending on `[matches]` would rerun the Effect every time. The Effect reads only the length, a number, so depend on that.

> [!question] 3. New situation: the late reply  
> This stand-in for a network request answers slowly for `ana` and quickly for everyone else.
>
> 
>
```tsx
function loadName(userId: string): Promise<string> {
  const delayMs = userId === "ana" ? 2000 : 200;
  return new Promise((resolve) =>
    setTimeout(() => resolve(`Name of ${userId}`), delayMs),
  );
}

function ProfileName({ userId }: { userId: string }) {
  const [name, setName] = useState("Loading…");

  useEffect(() => {
    async function run() {
      const result = await loadName(userId);
      setName(result);
    }
    run();
  }, [userId]);

  return <h2>{name}</h2>;
}
```
>
> `userId` starts as `ana` and changes to `ben` after half a second. What appears in the end, and why? Fix it.

> [!check]- Answer & Why  
> The screen ends on `Name of ana` even though `userId` is `ben`. Ben's reply arrives first, then Ana's older reply overwrites it.
>
> 
>
```tsx
useEffect(() => {
  let isStale = false;

  async function run() {
    const result = await loadName(userId);
    if (!isStale) setName(result);
  }
  run();

  return () => {
    isStale = true;
  };
}, [userId]);
```
>
> Each setup has its own `isStale` variable. When `userId` changes, the old cleanup marks only the old request as outdated. The request still finishes, but its result is ignored.
>
> The setup function itself is not `async`, because an `async` function returns a promise, and React expects a cleanup function or nothing.
>
> While Ben's request is loading, Ana's name could still show if it had already arrived. Writing `<ProfileName key={userId} userId={userId} />` in the parent resets the state to `Loading…` for each user. A real request can also fail, so it would need `try/catch`.

---

### Retention Anchors

**Core primitives**

- **Effect:** code that keeps an external system matched to the screen.
- **Setup and cleanup:** start it, then undo it.
- **Dependency list:** every changing value the Effect reads.
- **Derived value:** calculate it during render.

**Causal chain**

- State or props change → render → commit → old cleanup → new setup.
- The last two steps happen only if a dependency changed.
- Unmount → latest cleanup.

**Boundary conditions**

- The extra Strict Mode cycle on mount is development only.
- `[]` does not promise one run for the life of the app.
- No external system usually means no Effect.

**One question to ask first:** *What outside React am I keeping in step?* If you cannot name it, look for a calculation or an event handler instead.
