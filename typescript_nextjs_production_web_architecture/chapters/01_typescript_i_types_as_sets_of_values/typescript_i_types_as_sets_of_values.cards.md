---
deck: Learning::typescript_nextjs_production_web_architecture
tags: [weave, ch01]
status: draft
---

Q: [Ch01 / Type Erasure] Why can't running code test whether a value matches your `type User = {...}`?
A: The type is erased, so `User` does not exist at runtime. You need a check written in JavaScript.
Extra: `tsc` never sees data that arrives while the program runs.

---

Q: [Ch01 / Type Erasure] A `.ts` file runs successfully on a Node version that strips types. What does this tell you about its type correctness?
A: Nothing. Node removes the types without checking them.
Extra: Running (`node`) and checking (`tsc`) are separate steps.

---

Q: [Ch01 / Type Erasure] Your app must not start if type checking fails. How do you chain the check and `node server.ts`?
A: `tsc --noEmit && node server.ts`
Extra: `&&` runs the second command only if the first succeeds.

---

Q: [Ch01 / Type Erasure] How does the emitted JavaScript for an `enum` differ from that for a type annotation?
A: An annotation disappears, but a regular `enum` generates JavaScript code.
Extra: This is a boundary of the rule that TypeScript syntax simply erases.

---

Q: [Ch01 / Type Erasure] Why can `tsc` report a type error inside a branch that will never execute?
A: `tsc` analyzes the source without running it.
Extra: A static error and a runtime failure are different events.

---

Q: [Ch01 / Literals] Why does `const mode = "dark"` infer the type `"dark"` rather than `string`?
A: A `const` binding cannot be reassigned, so this text value stays `"dark"`.
Extra: With `let mode = "dark"`, later strings must be allowed, so the inferred type is `string`.

---

Q: [Ch01 / Assignability] Why is a value of type `string` not assignable to `"on" | "off"`?
A: Some strings, such as `"maybe"`, fall outside the target set.
Extra: One possible counterexample is enough for `tsc` to reject the assignment.

---

Q: [Ch01 / Unions] `id` has type `string | number`. Why is `id.toUpperCase()` rejected?
A: `id` could be a number, and numbers have no `toUpperCase`.
Extra: Without narrowing, an operation must be safe for every member of the union.

---

Q: [Ch01 / Structural Typing] `UserId` and `OrderId` are both declared as `{ id: string }`. Can a `UserId` be passed where an `OrderId` is expected?
A: Yes. Their members match, and the different names do not matter.
Extra: TypeScript compares these object types by structure.

---

Q: [Ch01 / Structural Typing] Why is `{ id: string; name: string }` assignable to `{ id: string }`, but not the reverse?
A: Every object with `id` and `name` has `id`, but not every object with `id` has `name`.
Extra: More required members describe a smaller set of objects.

---

Q: [Ch01 / Excess Property Check] The target is `{ id: string }`. Why can a stored variable with an extra `role` property be assigned to it, while the same object literal written directly there is rejected?
A: The excess property check applies to the fresh literal, not to the previously stored value.
Extra: The stored value still has the required `id`, so it is structurally compatible.

---

Q: [Ch01 / Object Shapes] A full user record is typed as `PublicUser`, which lists only `id` and `name`. Why can `JSON.stringify` still send `passwordHash`?
A: The annotation removes no properties from the actual object.
Extra: Types are erased, so serialization works on the runtime object.

---

Q: [Ch01 / Object Shapes] How do you stop `passwordHash` from leaving the server in a user response?
A: Build a new object that lists only the safe fields, such as `{ id: user.id, name: user.name }`.
Extra: Changing the type alone does not change the data.

---

Q: [Ch01 / readonly] A property is declared `readonly tags: string[]`. Why does `post.tags.push("new")` still type-check?
A: `readonly` blocks reassigning `tags`, not changing the array it refers to.
Extra: The protection is one level deep; `readonly string[]` would also block `push`.

---

Q: [Ch01 / Shared References] A value is viewed through a `readonly` property, but another mutable reference points to the same object. What happens if the mutable reference changes it?
A: The `readonly` view sees the new value.
Extra: `readonly` restricts writes through that type; it does not copy or freeze the object.

---

Q: [Ch01 / Callback Inputs] A slot expects `(x: string) => void`. Why is a callback accepting `string | number` safe there?
A: The caller supplies only strings, all of which the callback accepts.
Extra: A callback may accept the same input or a wider one.

---

Q: [Ch01 / Callback Outputs] A caller expects a callback returning `string`. Why is one returning `string | null` rejected under `strict`?
A: It might return `null`, which the caller is not prepared to use.
Extra: A callback may return the same output or a narrower one.

---

Q: [Ch01 / Function Parameters] Why can a one-parameter callback be passed to `map`, which supplies three arguments?
A: JavaScript ignores the extra arguments.
Extra: Declaring fewer parameters is different from requiring more than the caller supplies.

---

Q: [Ch01 / void] Does `const f: () => void = () => 42;` type-check?
A: Yes. Callers going through `f` must ignore the result.
Extra: In a function type, `void` does not require the implementation to return nothing.

---

Q: [Ch01 / Async Callbacks] Why can't a surrounding `try/catch` handle rejections from `ids.forEach(async (id) => save(id))`?
A: `forEach` ignores the returned Promises and does not await them.
Extra: A `void` callback slot accepts `async` functions, so this can pass type checking.

---

Q: [Ch01 / Promises] What does the return type `Promise<User>` tell you about rejection reasons?
A: Nothing. It describes only the fulfillment value.
Extra: An awaited rejected Promise throws, so failure handling is still your job.

---

Q: [Ch01 / Method vs Property Syntax] Under `strict`, why prefer `handle: (x: Input) => void` over `handle(x: Input): void` for a callback member?
A: Property syntax checks parameter direction strictly. Method syntax allows unsafe narrower parameters.
Extra: Method parameters are checked bivariantly, meaning either direction of assignability is accepted.

---

Q: [Ch01 / Narrowing] `count` is `number | null`. Why is `if (count)` wrong for testing whether a count is present?
A: It also excludes `0`, which may be a valid count.
Extra: Test absence explicitly with `count !== null`.

---

Q: [Ch01 / Fallbacks] A configured port may be `0`. Why use `port ?? 3000` instead of `port || 3000`?
A: `??` keeps `0`, while `||` replaces it with `3000`.
Extra: `??` falls back only for `null` or `undefined`.

---

Q: [Ch01 / typeof] `value` is `User | null`. Why does `typeof value === "object"` not remove `null`?
A: `typeof null` is also `"object"`.
Extra: Add `value !== null` to the guard.

---

Q: [Ch01 / in] Outside data passes `"email" in data`. Why is it still unsafe to treat `data.email` as a string?
A: The test shows that the property exists, not what type its value has.
Extra: Also check `typeof data.email === "string"`.

---

Q: [Ch01 / Control Flow] `value` is `string | number | null`. After one guard returns for `null` and another returns for strings, what type remains?
A: `number`
Extra: A `return` removes that path from the lines below.

---

Q: [Ch01 / Stale Narrowing] You check `session.user !== null`, then `await`, then read `session.user.name`. Why can this crash even if it compiles?
A: Other code may set `session.user` to `null` during the `await`.
Extra: Recheck after the `await`; property narrowing is not proof that the value is still current.

---

Q: [Ch01 / Non-null Assertion] How does `user!.name` differ from guarding `user` with an `if`?
A: `!` only silences the static null check; an `if` actually tests the running value.
Extra: If `user` is `null`, the assertion does not prevent the property access from throwing.

---

Q: [Ch01 / Discriminated Unions] Why can separate `isLoading`, `data?` and `error?` properties represent impossible request states?
A: They permit unwanted combinations, such as loading with both data and an error.
Extra: Use one variant per real state, with only the properties that state needs.

---

Q: [Ch01 / Discriminants] Why can't `status: string` in every variant serve as a useful discriminant?
A: A check such as `status === "success"` cannot rule out the other variants.
Extra: Give each variant a distinct literal type.

---

Q: [Ch01 / Exhaustiveness] Why does `const unhandled: never = value;` in `default` catch a newly added, unhandled variant?
A: The new variant reaches `default` and is not assignable to `never`.
Extra: A plain `default` can silently absorb the new case.

---

Q: [Ch01 / State Boundaries] Does a `"idle" | "loading" | "success"` state union prevent jumping from `"idle"` straight to `"success"`?
A: No. It limits which states exist, not the order in which they change.
Extra: Transition rules must be enforced separately.

---

Q: [Ch01 / any vs unknown] Both accept every value. How do they differ when you try to use that value?
A: `any` permits unchecked use; `unknown` requires narrowing or an assertion before specific use.
Extra: Use `unknown` for untrusted input so that the missing check stays visible.

---

Q: [Ch01 / any Propagation] `data` is `any`, and at runtime `data.price` is `"5"`. Why can `const price: number = data.price; price + 1` silently produce `"51"`?
A: The `any` value is accepted as `number` without conversion, so JavaScript concatenates the string.
Extra: The wrong result can surface far from where the unchecked data entered.

---

Q: [Ch01 / JSON Boundary] Why doesn't `const user: User = JSON.parse(body)` validate `body` as a `User`?
A: `JSON.parse` returns `any`, and the annotation adds no runtime check.
Extra: Receive the result as `unknown`, then narrow it with real checks.

---

Q: [Ch01 / Assertions] What does `value as User` do to verify or convert the running value?
A: Nothing. It changes only how the checker treats the expression.
Extra: `tsc` rejects some clearly unrelated assertions, but an accepted one is not runtime evidence.

---

Q: [Ch01 / satisfies] For a route object, why choose `satisfies Record<string, string>` over annotating it with that type if misspelled route names should be errors?
A: `satisfies` checks the values while keeping the object's known keys.
Extra: The broader annotation forgets which specific keys were written.
