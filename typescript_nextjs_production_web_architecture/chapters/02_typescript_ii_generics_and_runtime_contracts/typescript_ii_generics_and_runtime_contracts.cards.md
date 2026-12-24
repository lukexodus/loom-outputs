---
deck: Learning::typescript_nextjs_production_web_architecture
tags: [weave, ch02]
status: draft
---

Q: [Ch2 / Generics] When does adding a type parameter `<T>` earn its place in a signature?
A: When it relates two or more places, such as an argument and the result.
Extra: A `T` used in only one parameter links nothing, so a concrete type or `unknown` usually says the same thing.

---

Q: [Ch2 / Generics] Why is `function load<T>(json: string): T` unsafe?
A: `T` appears only in the result, so the caller chooses a type that nothing checks.
Extra: It behaves like a hidden cast, because no runtime value proves the claim.

---

Q: [Ch2 / Generics] In `groupBy(orders, o => o.status)`, where `orders: Order[]`, how are the item type `T` and key type `K` inferred?
A: `T` is `Order`, and `K` is `Order["status"]`.
Extra: The array solves `T`, which types `o`, and the callback's return then solves `K`.

---

Q: [Ch2 / Generics] Why can't the body of `function size<T>(x: T)` read `x.length`?
A: `T` is opaque, and not every allowed `T` has `length`.
Extra: `T extends { length: number }` lets the body rely on that one promise.

---

Q: [Ch2 / Generics] For returning the item you were given, what does `<T extends { id: string }>(item: T): T` preserve that `(item: { id: string }): { id: string }` loses?
A: The caller's specific type, including its other properties.
Extra: The constraint limits what may come in without replacing `T` with the constraint.

---

Q: [Ch2 / Generics] Why must `groupBy` receive a key function instead of deriving its behaviour from `T`?
A: Types are erased, so `T` does not exist at runtime.
Extra: Runtime behaviour has to come from a value or function that you pass in.

---

Q: [Ch2 / Indexed Access] In `get<T, K extends keyof T>(obj: T, key: K)`, why return `T[K]` rather than `T[keyof T]`?
A: `T[K]` is the type for the particular key passed, while `T[keyof T]` is the union of all property types.
Extra: `K` keeps the link between the key argument and the result.

---

Q: [Ch2 / Mapped Types] `const view: Omit<User, "passwordHash"> = user;` compiles. What does sending `view` as JSON expose?
A: Every property on `user`, including `passwordHash`.
Extra: `Omit` changes only the type, and structural typing accepts the fuller object.

---

Q: [Ch2 / Mapped Types] A new secret field is added to `User`. Which view type picks it up automatically, `Pick` or `Omit`?
A: `Omit`, because it keeps every key you did not name.
Extra: `Pick` is an allowlist in the type, but the response still needs a runtime allowlist copy.

---

Q: [Ch2 / Mapped Types] Under `Partial<{ address: { city: string; zip: string } }>`, is `{ address: { city: "Cebu" } }` valid?
A: No. `address` may be omitted, but if present it still needs `zip`.
Extra: `Partial` changes one level only.

---

Q: [Ch2 / Shallow Copy] After `const copy = { ...user }`, why can `copy.address.city = "Davao"` change `user`?
A: Spread copies the reference to `address`, not the nested object.
Extra: Nested data that must be independent or filtered needs its own copy step.

---

Q: [Ch2 / Conditional Types] Given `type ToArray<T> = T extends unknown ? T[] : never`, what is `ToArray<string | number>`?
A: `string[] | number[]`
Extra: A bare `T` distributes, so each union member is evaluated separately.

---

Q: [Ch2 / Conditional Types] How do you change `T extends unknown ? T[] : never` so a union produces one mixed array type?
A: Wrap both sides: `[T] extends [unknown] ? T[] : never`.
Extra: Wrapping stops distribution, giving `(string | number)[]` for `string | number`.

---

Q: [Ch2 / Conditional Types] Why does `type IsNever<T> = T extends never ? true : false` give `never` for `IsNever<never>`?
A: A bare `T` distributes over `never`, which has no members to evaluate.
Extra: `[T] extends [never]` tests the whole type and returns `true`.

---

Q: [Ch2 / infer] Given `type Unwrap<T> = T extends Promise<infer V> ? V : T`, what is `Unwrap<Promise<number> | string>`?
A: `number | string`
Extra: The promise member binds `V` to `number`, and the `string` member takes the false branch.

---

Q: [Ch2 / Trust Boundary] Why does `const order: Order = JSON.parse(body)` compile even when `body` has the wrong shape?
A: `JSON.parse` returns `any`, which is assignable to `Order` without a check.
Extra: Store the result as `unknown` so the compiler forces you to prove the shape.

---

Q: [Ch2 / Parsers] `typeof x === "object"` passes. Which two non-record values must you still rule out?
A: `null` and arrays.
Extra: Use `x !== null && !Array.isArray(x)` before treating `x` as a record.

---

Q: [Ch2 / Parsers] A `quantity` passes `typeof q === "number"`. Why is that not enough for an order line?
A: The type check says nothing about the business rule, so `-2`, `1.5` or `Infinity` can pass.
Extra: Check the rule too, for example `Number.isInteger(q) && q > 0`.

---

Q: [Ch2 / Parsers] After validating every required field, why return a new object instead of `input`?
A: `input` may carry extra properties that were never checked.
Extra: Copying listed fields stops something like `isAdmin: true` from travelling downstream.

---

Q: [Ch2 / Type Predicates] `isShort(x: string | number): x is string` returns true only for short strings. What goes wrong in the `else` branch?
A: TypeScript types `x` as `number`, although a long string can get there.
Extra: A predicate's "no" answer narrows too, and `tsc` trusts its body for both answers.

---

Q: [Ch2 / Parsers] Why return a `Result` for invalid user input instead of throwing?
A: Failure is expected, and the return type makes the caller check `ok` before using the value.
Extra: A function's TypeScript signature does not say what it may throw.

---

Q: [Ch2 / Schema-First] What maintenance risk of a hand-written type plus parser does `z.infer<typeof S>` remove?
A: Drift between the declared shape and the runtime check.
Extra: One schema supplies both, although rules about existence or permission still need separate checks.

---

Q: [Ch2 / Zod Objects] An API must fail a request that contains unknown keys. Which object schema should it use?
A: `z.strictObject`
Extra: `z.object` strips unknown keys, and `z.looseObject` keeps them.

---

Q: [Ch2 / Zod Types] For `const S = z.string().transform(s => s.length)`, how do `z.input<typeof S>` and `z.infer<typeof S>` differ?
A: The input type is `string`, and the inferred output type is `number`.
Extra: Transforms can make what goes in differ from what comes out.

---

Q: [Ch2 / safeParse] After `const parsed = S.safeParse(body)` succeeds, which value should the handler use?
A: `parsed.data`, not `body`.
Extra: Stripping, coercion and transforms apply to the output, not to the original input.

---

Q: [Ch2 / Coercion] Why does `z.coerce.boolean()` turn the string `"false"` into `true`?
A: It applies JavaScript's `Boolean()`, and any non-empty string is truthy.
Extra: For text flags, match the allowed strings explicitly and then convert.

---

Q: [Ch2 / Coercion] A required price field arrives as `""`. What does `z.coerce.number()` produce?
A: A successful `0`.
Extra: `Number("")` is `0`, so reject blank input before converting it.

---

Q: [Ch2 / Validation Limits] A schema accepts an email and a lookup shows it is unused. What prevents two concurrent requests from both inserting it?
A: A unique constraint in the database.
Extra: The lookup can be out of date by the time of the write.

---

Q: [Ch2 / Branded Types] `UserId` and `OrderId` are both aliases of `string`. Why does a swapped argument compile, and what stops it?
A: The two aliases are structurally identical. Giving each a different brand stops the swap.
Extra: A brand is a type-only distinction, so the runtime value is still a plain string.

---

Q: [Ch2 / Smart Constructors] What makes a smart constructor's `as Email` safer than casting at each call site?
A: The cast happens only after a real runtime test, in one place.
Extra: The guarantee is only as strong as that test, and an `any` or a stray cast can still forge the brand.

---

Q: [Ch2 / Brand Boundaries] A value branded `FutureDate` is checked today and used next month. Why might the brand now be false?
A: The brand records that a test passed earlier, not that the fact still holds.
Extra: Recheck facts that time or later changes can invalidate.

---

Q: [Ch2 / Brand Boundaries] A request's ID parses successfully as `OrderId`. What must still be checked before returning the order?
A: That the order exists and this user is allowed to access it.
Extra: Skipping the permission check lets a user read someone else's order with a well-formed ID.

---

Q: [Ch2 / Type Erasure] A branded `Email` is saved to storage and read back later. Why parse it again?
A: The brand is not stored with the value, so what returns is untrusted data.
Extra: Parse wherever data re-enters from outside what the compiler checked.
