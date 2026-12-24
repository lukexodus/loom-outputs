---
deck: Learning::typescript_nextjs_production_web_architecture
tags: [weave, ch00]
status: draft
---

Q: [Ch00 / Errors] You edit a file and rerun it, but the output is exactly as before. What two things do you verify before touching the logic?
A: That the edit is saved, and that the file you ran is the one you edited (`pwd`, `cat`).
Extra: Node runs what is on disk, so unsaved editor changes don't exist to it.

---

Q: [Ch00 / Errors] A trace shows the crash on a line in your function. Why might that line be the wrong one to change?
A: It is where the failure surfaced. The bad value may have been produced earlier, often by a caller.
Extra: Follow the lower `at` lines and ask where the value came from.

---

Q: [Ch00 / Errors] You run a file that has `console.log("start")` on line 1 and a syntax mistake on line 20. Is `start` printed?
A: No. The whole file must parse before any of it runs.
Extra: A runtime error on line 20 would instead let line 1 run first.

---

Q: [Ch00 / Paths] In `node src/app.js` versus `require("./util")` inside `app.js`, where does each relative path start?
A: The command-line path starts at your working directory. The `require` path starts at the folder containing `app.js`.
Extra: This is why changing directory can break the command but not the `require`.

---

Q: [Ch00 / State Trace]

```js
let price = 100;
let total = price * 2;
price = 150;
```

What is `total`, and why?  
A: `200`. It stored the computed value, not the formula.
Extra: A binding changes only when something assigns to it.

---

Q: [Ch00 / Loops] A spec says "charge a fee for each of days 1 through `daysLate`". With `let day = 1`, should the condition be `day < daysLate` or `day <= daysLate`?
A: `day <= daysLate`
Extra: `<` silently drops the last day, so test with `daysLate = 1`.

---

Q: [Ch00 / Money] Why store prices as integer cents instead of fractional `number` amounts?
A: Many decimal fractions have no exact binary form, so sums and comparisons can be slightly off.
Extra: Integer cents still need a stated rounding rule for percentages and division.

---

Q: [Ch00 / Functions] What is the difference between a function that prints its result and one that returns it?
A: Printing shows the value to a person. Returning hands it to the calling code.
Extra: A function with no `return` gives its caller `undefined`.

---

Q: [Ch00 / Functions] Why does `setTimeout(save(), 1000)` not delay `save`?
A: `save()` calls it immediately and passes its return value to `setTimeout`. Pass `save` instead.
Extra: `f` is the function value, while `f()` is a call.

---

Q: [Ch00 / Closures]

```js
let rate = 5;
const fee = (days) => days * rate;
rate = 10;
```

What does `fee(2)` return?  
A: `20`
Extra: A closure keeps access to the variable, not a snapshot of its value.

---

Q: [Ch00 / Closures] A counter function always returns `1`. It declares `let count = 0` inside the function that is called each time. Why does this happen?
A: Every call creates a new environment, so `count` starts over. Move it to an enclosing function and return the inner one.
Extra: The returned closure keeps that outer environment available between calls.

---

Q: [Ch00 / References] Inside a function, how do `cart.items.push(x)` and `cart = { items: [x] }` differ for the caller, when `cart` is a parameter?
A: `push` mutates the shared array, so the caller sees it. Reassigning `cart` only changes the local name.
Extra: Ask whether the line writes into an object someone else can reach.

---

Q: [Ch00 / References]

```js
const a = { user: { name: "Ana" } };
const b = { ...a };
b.user.name = "Ben";
```

What is `a.user.name`?  
A: `"Ben"`
Extra: Spread copies one level, so both outer objects point to the same `user`.

---

Q: [Ch00 / Immutability] To change `state.user.address.city` without mutation, which objects need new copies?
A: `state`, `user` and `address`, which are all the objects on the path to the change.
Extra: Branches off that path can safely be reused.

---

Q: [Ch00 / Exceptions] When is catching an error the wrong choice?
A: When you cannot name a correct way to recover. Let it propagate, or rethrow it.
Extra: Logging and carrying on can turn a visible failure into bad data.

---

Q: [Ch00 / Exceptions] A function updates a balance and then throws. The caller catches the error. What happens to the balance?
A: It stays updated.
Extra: `catch` redirects control flow and does not undo earlier effects.

---

Q: [Ch00 / Tests] Why is `assert.throws(withdraw(-1), RangeError)` wrong?
A: `withdraw(-1)` runs before `assert.throws` can catch anything. Pass `() => withdraw(-1)`.
Extra: `assert.throws` has to make the call itself.

---

Q: [Ch00 / Tests] Why watch a new test fail before making it pass?
A: It shows the test can detect the behavior being wrong.
Extra: A test that finishes without throwing passes, even if it checks nothing.

---

Q: [Ch00 / Packages] `package.json` and `package-lock.json` both mention a dependency. What does each decide?
A: `package.json` states the accepted versions. The lockfile records the exact version chosen.
Extra: A lockfile does not pin Node or the operating system.

---

Q: [Ch00 / Packages] For a clean CI build that must match the committed lockfile, which install command do you use?
A: `npm ci`
Extra: It fails if `package.json` and the lockfile disagree, instead of rewriting the lockfile.

---

Q: [Ch00 / Modules] Two files import the same module, which holds `let visits = 0`. Within one running program, do they get separate counters?
A: No. The module runs once and both importers share it.
Extra: A restart or a second process gets its own copy, so this is not durable storage.

---

Q: [Ch00 / Event Loop]

```js
console.log("A");
setTimeout(() => console.log("B"), 0);
Promise.resolve().then(() => console.log("C"));
console.log("D");
```

What is the output order?  
A: A, D, C, B
Extra: Current code runs first, then all microtasks, then the next task.

---

Q: [Ch00 / Event Loop] Why can one request's long synchronous loop delay every other request in a Node process?
A: It occupies the call stack of the main thread, so no other request's callback can start.
Extra: Wrapping the loop in a Promise does not move it off that thread.

---

Q: [Ch00 / Async] Two independent operations take 200 ms and 300 ms. What is the rough total if awaited one by one, versus started together?
A: About 500 ms one by one, and about 300 ms together.
Extra: Overlap them only if the second needs neither the first's result nor its success.

---

Q: [Ch00 / Async Failure] Why can `try { return loadUser(); } catch { return guest; }` miss a rejected promise in an `async` function?
A: Without `await`, the function leaves the `try` before the promise rejects. Use `return await loadUser()`.
Extra: The rejection then reaches the caller, not this `catch`.

---

Q: [Ch00 / Async Failure] One of three writes in `Promise.all` rejects. What happens to the other two?
A: They keep running and may still take effect.
Extra: `Promise.all` reports the first rejection early but cancels nothing.

---

Q: [Ch00 / Interleaving] `total` starts at 0. Two overlapping calls run `total += await amount`, receiving 5 and 10. Why is the result not 15?
A: Each reads the old `total` (0) before suspending, so the later write overwrites the earlier one.
Extra: Await into a local first, then update `total` with no `await` in between.

---

Q: [Ch00 / HTTP] A response is `400` in one case and `500` in another. What does each class say about where the problem lies?
A: 4xx means a problem with the request. 5xx means the server failed to handle it.
Extra: Bad user input that crashes a handler into a 500 shows missing validation.

---

Q: [Ch00 / Trust Boundary] A checkout form sends `productId`, `quantity` and `price`. How should the server treat `price`?
A: Ignore it and look up the price from its own data using `productId`.
Extra: Anyone can send a hand-written request, and `quantity` needs checking too.

---

Q: [Ch00 / Trust Boundary] What does HTTPS protect, and what does it not prove?
A: It protects messages in transit from being read or altered. It does not prove the sender's values are truthful or allowed.
Extra: A hostile client can send lies over a perfectly secure connection.

---

Q: [Ch00 / JSON] You send an object containing a `Date` through `JSON.stringify` and `JSON.parse`. What is that field on arrival?
A: A string.
Extra: Only text travels, so the receiver must check and rebuild richer values.

---

Q: [Ch00 / Browser Events] Why does calling `event.preventDefault()` after an `await` in a submit handler fail to stop the page submission?
A: Event handling has already finished by then, so the default action has gone ahead.
Extra: Call `preventDefault()` before the first `await`.

---

Q: [Ch00 / Forms] An input is visible and filled in, but its value never reaches the server. Which two control properties do you check first?
A: Whether it has a `name`, and whether it is disabled.
Extra: An `id` alone does not put a value into the form entries.

---

Q: [Ch00 / DOM] A script changes a price on the page. Why is the stored price unchanged?
A: The DOM is the browser's local copy. The server changes only if a later request asks it to and it accepts.
Extra: For the same reason, a reload can discard the DOM edit.

---

Q: [Ch00 / Keys] Why refer to a customer by ID in each order row instead of copying their address into all of them?
A: The fact then lives in one place, so copies cannot drift apart.
Extra: A historical fact, such as the shipping address actually used, may rightly be stored on the order.

---

Q: [Ch00 / Queries] Why is `ORDER BY created_at` not enough when rows can share a timestamp?
A: Tied rows have no guaranteed order. Add a unique tie-breaker such as the primary key.
Extra: Without any `ORDER BY`, insertion order is not promised either.

---

Q: [Ch00 / Writes] An `UPDATE ... WHERE id = ?` raises no error. How do you know it updated the intended row?
A: Check that `changes` is 1.
Extra: Matching zero rows is a successful query, not an error.

---

Q: [Ch00 / Synthesis: Async + Tables] Two buyers request the last item. Each handler reads `stock`, awaits payment, then writes `stock - 1`. How do you prevent overselling at the database step?
A: Reserve before payment with one conditional write, `UPDATE ... SET stock = stock - 1 WHERE id = ? AND stock > 0`, and continue only if `changes` is 1.
Extra: If payment then fails, the reservation must be explicitly released.

---

Q: [Ch00 / Synthesis: References + Server] A handler gets a product object from an in-memory cache and sets `product.price` to a user's discounted price. What can go wrong?
A: Later requests from other users can see the discounted price. Copy the object before changing it.
Extra: A shared reference in a long-running server can leak state across requests.
