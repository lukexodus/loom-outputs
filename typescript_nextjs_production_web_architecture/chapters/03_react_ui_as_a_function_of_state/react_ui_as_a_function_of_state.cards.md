---
deck: Learning::typescript_nextjs_production_web_architecture
tags: [weave, ch03]
status: draft
---

Q: [Ch03 React / JSX] A variable holds `"<b>Sale</b>"` and you render `<p>{label}</p>`. What appears on screen, and why?
A: The literal characters `<b>Sale</b>`, because a braced string is treated as text, not parsed as markup.
Extra: JSX compiles to calls that build element objects; it is not an HTML string template.

---

Q: [Ch03 React / Elements] After `const view = <Card />` runs, what has been produced: DOM nodes, the result of `Card`, or something else?
A: An element object describing a `Card` to be rendered.
Extra: Creating the element does not call `Card`; React calls it when it renders that element.

---

Q: [Ch03 React / Element Types] You define `function card()` and write `<card />`. Why does your function not run?
A: A lowercase tag makes `type` the string `"card"`, so React treats it as a DOM tag.
Extra: Capitalize the component so `type` refers to your function.

---

Q: [Ch03 React / Render vs Commit] React has called your component, but the screen has not changed yet. Which phase has finished, and which applies the change?
A: Render has finished; commit applies the result to the DOM.
Extra: Render works out the description, so calling a component is not itself a DOM update.

---

Q: [Ch03 React / Snapshots] With `count` equal to 0, a click handler runs `setCount(count + 1)` three times. What is the next `count`, and why?
A: 1, because all three calls read the same snapshot value, 0.
Extra: Each call queues "set to 1"; the variable in the current render never changes.

---

Q: [Ch03 React / Updaters] With `count` equal to 0, a handler runs `setCount(c => c + 1)` three times. Why is the next value 3?
A: Each updater receives the pending value produced by the one before it.
Extra: Use an updater when the next value depends on the previous one.

---

Q: [Ch03 React / Stale Handlers] A click starts a 3-second timer that logs `count`, and you update `count` before it fires. Which value is logged?
A: The value from the render that created the handler.
Extra: Later renders make new variables; they do not rewrite the ones an older closure captured.

---

Q: [Ch03 React / Immutability] Why can `items.push(x); setItems(items)` leave the screen unchanged?
A: The array reference is the same, so React sees no change.
Extra: React compares identity (`Object.is`), not contents; pass a new array such as `[...items, x]`.

---

Q: [Ch03 React / Shallow Copy] After `const next = { ...user }`, why does `next.address.city = "Cebu"` also alter the old snapshot?
A: Spread copies one level, so both objects still share the same `address`.
Extra: Copy every level on the path to the change; unchanged branches can stay shared.

---

Q: [Ch03 React / Event Props] What is the behavioral difference between `onClick={save}` and `onClick={save()}`?
A: The first passes `save` to be called on click; the second calls it during render and passes its result.
Extra: To supply arguments, pass a function: `onClick={() => save(id)}`.

---

Q: [Ch03 React / Controlled Inputs] A field needs a live character count. A second field is only read on submit. How should each be handled?
A: Control the first with state; give the second a `name` and read it from `FormData`.
Extra: The trigger for controlling an input is needing its value while the user types.

---

Q: [Ch03 React / FormData Names] A visibly filled input is missing from `new FormData(form)`. What attribute should you check first?
A: `name`.
Extra: An `id` alone does not put a control's value into `FormData`.

---

Q: [Ch03 React / FormData Types] A number input holds 30. Why does `formData.get("age")` need conversion or schema coercion before arithmetic?
A: It returns the string `"30"`, not a number.
Extra: Handle blanks explicitly, since `Number("")` and therefore `z.coerce.number()` turn an empty string into 0.

---

Q: [Ch03 React / Checkboxes] What does `formData.get("agree")` return for an unticked `agree` checkbox?
A: `null`, because the field is absent rather than `false`.
Extra: A schema expecting a boolean must account for the missing entry.

---

Q: [Ch03 React / Repeated Names] Several checkboxes share `name="topic"`. Why is `formData.get("topic")` the wrong read for all selections?
A: `get` returns only the first value; use `getAll("topic")`.
Extra: `getAll` returns an array, which is empty when nothing is selected.

---

Q: [Ch03 React / Validation Boundary] A form already passes browser validation. Why must the server still validate it?
A: A client can bypass the browser and send any request.
Extra: Browser checks give feedback; server checks enforce rules.

---

Q: [Ch03 React / Keys] Rows keyed by array index each hold a local draft. Why can inserting a row at the top move drafts to the wrong items?
A: State stays with the index key while the item at that index changes.
Extra: Use a stable ID from the data when items can be inserted, removed or reordered.

---

Q: [Ch03 React / Unstable Keys] A list uses `key={Math.random()}`. What happens to each row's local state on re-render, and why?
A: It is lost, because every new key tells React this is a new instance.
Extra: A key must stay the same for the same item across renders.

---

Q: [Ch03 React / Position Identity] In `{fancy ? <Counter fancy /> : <Counter />}`, does toggling `fancy` reset the count?
A: No. It is the same type in the same position, so state is kept and props update.
Extra: Two tags in source code do not imply two instances.

---

Q: [Ch03 React / Intentional Reset] A profile editor must start with fresh local state whenever `userId` changes. What small change does this without an Effect?
A: Render `<ProfileEditor key={userId} />`.
Extra: A new key discards the old instance, including all state inside its subtree.

---

Q: [Ch03 React / Derived Values] `fullName` depends only on `first` and `last`. Why calculate it during render instead of syncing it with an Effect?
A: It involves no external system, and an Effect would add a second state copy and an extra render.
Extra: Before writing an Effect, name what outside React it keeps in step.

---

Q: [Ch03 React / Effect vs Handler] A purchase request should be sent because the user clicked Buy. Does it belong in an event handler or an Effect?
A: In the event handler, because a specific user action causes it.
Extra: Effects synchronize with what is on screen, however the screen came to be that way.

---

Q: [Ch03 React / Cleanup Order] A chat Effect depends on `roomId`, which changes from `A` to `B`. After the new commit, what happens before connecting to `B`?
A: The previous Effect's cleanup disconnects from `A`.
Extra: That cleanup belongs to the older render, so it sees that render's `roomId`.

---

Q: [Ch03 React / Dependencies] An Effect connects using `roomId` but declares `[]`. What goes wrong when `roomId` changes?
A: The Effect does not resynchronize, so the connection stays on the old room.
Extra: List every reactive value the Effect reads; the list describes dependencies, not a preferred schedule.

---

Q: [Ch03 React / Effects and Snapshots] An Effect with `[]` starts an interval calling `setCount(count + 1)`, initially 0. Why does the display stick at 1?
A: The interval callback keeps reading `count` as 0 from the first render.
Extra: `setCount(c => c + 1)` removes the dependency on the captured value; cleanup should still clear the interval.

---

Q: [Ch03 React / Strict Mode] In development, an Effect connects, disconnects, then connects again on mount. What is this checking?
A: That cleanup properly undoes setup, so the Effect survives being run again.
Extra: This extra cycle is development only, but `[]` still does not promise one run per app lifetime.
