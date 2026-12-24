## Chapter 0 Synthesis: Pre-training: Code, Runtime, Wire, and Tables

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    subgraph SETUP["Run the code"]
        FILE["Saved files"] --> NODE["Node runs them from your working directory"]
        PKG["package.json and lockfile"] -->|"decide which versions are installed"| MOD["Imports load modules"]
        NODE --> MOD
    end

    subgraph STATE["Change state"]
        BIND["Bindings and control flow"] -->|"each call creates an environment"| FUNC["Functions and closures"]
        BIND -->|"a binding may hold a reference"| REF["Shared objects and mutation"]
        FUNC -->|"captured variables persist"| SHARED["State that outlives one call"]
        REF --> SHARED
    end

    subgraph TIME["Order work in time"]
        STACK["Call stack runs to completion"] --> LOOP["Event loop runs queued callbacks"]
        LOOP --> AWAIT["await leaves a gap"]
        AWAIT -->|"other code may run"| RACE["Shared state may have changed"]
    end

    subgraph WIRE["Cross the trust boundary"]
        DOM["DOM and form submit"] -->|"only text travels"| REQ["HTTP request"]
        REQ -->|"sender controls every field"| CHECK["Server parses and checks"]
        CHECK -->|"accepted values"| DB["Keys and queries"]
        DB -->|"rows and change count"| RES["HTTP response"]
        RES -->|"browser code updates the page"| DOM
    end

    MOD --> BIND
    FUNC --> STACK
    SHARED --> RACE
    CHECK -->|"runs on"| STACK
    CHECK -->|"invalid input"| ERR["throw, catch, status code"]
    STACK -->|"uncaught error shows a trace"| TRACE["Read message and first line naming your file"]
    ERR -->|"behavior stated in the spec"| TEST["Tests check predictions"]
```

The chapter comes down to one question asked in different places: **where does this value come from, who else can change it, and when?**

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure if you mix them up |
| --- | --- | --- | --- |
| `return` vs. `console.log` | Code needs the result | A person needs to see it | The caller receives `undefined` |
| Reassignment vs. mutation | One name should hold something new | The object itself should change for everyone who can reach it | Data changes somewhere you did not expect |
| Shared reference vs. shallow copy | Both names should see the same changes | The outer object must be independent | Spread is assumed to protect nested arrays, but they stay shared |
| State outside vs. inside a repeatedly called function | It must survive between calls | Each call needs a fresh start | A counter keeps resetting, or data leaks between calls |
| `catch` vs. let it propagate | You can name a correct recovery | You cannot | The failure is hidden and the program continues with bad state |
| Sequential `await` vs. `Promise.all` | The second step needs the first to succeed | The operations are independent | Needless delay, or effects that happen when they should not |
| Microtask vs. task | It is a `.then` callback or code resuming after `await` | It is a timer callback | Wrong prediction of output order |
| Browser check vs. server check | You want quick, friendly feedback | A rule must be enforced | A hand-written request gets past the rule |
| Editing a returned row vs. `UPDATE` | You need a temporary value in memory | The change must be saved in the database | The edit is missing on the next query |
| 4xx vs. 5xx | The request has a problem | The server failed | The client is blamed for your bug, or the reverse |
| `npm install` vs. `npm ci` | You are adding or changing dependencies | You want exactly what the lockfile records | Your versions drift from what you meant to reproduce |

### Interleaved Practice Set

Write your prediction before opening each answer.

> [!question] Problem 1: Two carts
>
> 
>
```js
const defaults = { tags: [], count: 0 };

function makeCart() {
  const cart = { ...defaults };
  return function add(tag) {
    cart.tags.push(tag);
    cart.count += 1;
    return cart;
  };
}

const addA = makeCart();
const addB = makeCart();
addA("pen");
const b = addB("ink");
console.log(b.count, b.tags.length, defaults.count, defaults.tags.length);
```
>
> What prints? Which line would you change?

> [!check]- Answer & Why  
> It prints `1 2 0 2`.
>
> - Each call to `makeCart` creates a new environment with its own `cart`, and each `add` closes over its own one.
> - Spread copies one level. `count` is a number, so each cart gets its own value.
> - `tags` is a reference, so `defaults` and both carts reach **the same array**.
>
> Change the copy to `const cart = { ...defaults, tags: [] };`. The output becomes `1 1 0 0`.
>
> The closures were separate, but the data they reached was not.

> [!question] Problem 2: The last item
>
> 
>
```js
let stock = 1;
const sold = [];

function pause() {
  return new Promise((resolve) => setTimeout(resolve, 0));
}

async function buy(name) {
  if (stock <= 0) throw new Error("sold out");
  await pause();
  stock -= 1;
  sold.push(name);
}

console.log("A");
const p = Promise.all([buy("Ana"), buy("Ben")]);
console.log("B", stock);
p.then(() => console.log("C", stock, sold.join(",")));
Promise.resolve().then(() => console.log("D"));
console.log("E");
```
>
> Give the output in order. Then say how to stop the overselling.

> [!check]- Answer & Why
>
> 
>
```plaintext
A
B 1
E
D
C -1 Ana,Ben
```
>
> - Both `buy` calls run up to their `await` immediately. Both see `stock` equal to `1`.
> - The script finishes (`A`, `B 1`, `E`), then microtasks run (`D`).
> - The timers fire later. Each caller resumes and subtracts, without checking again.
>
> **Fix:** check and reserve with no `await` between them:
>
> 
>
```js
if (stock <= 0) throw new Error("sold out");
stock -= 1;
await pause();
sold.push(name);
```
>
> Now Ben's call rejects, so `p` rejects. Add a `.catch` to `p`, or Node will report an unhandled rejection and by default stop the program. Ana's purchase still continues, because `Promise.all` cancels nothing.
>
> If the step after reserving can fail, you must also give the stock back. A `catch` does not undo the subtraction for you.
>
> With a database, the same idea is `UPDATE items SET stock = stock - 1 WHERE id = ? AND stock > 0`, followed by a check that `changes` is `1`.

> [!question] Problem 3: "Saved"  
> The table is `notes(id, owner_id, text)`. This code is inside an `async` request handler:
>
> 
>
```js
const body = JSON.parse(await readBody(request));
db.prepare("UPDATE notes SET text = ? WHERE id = ?")
  .run(body.text, body.id);
response.writeHead(200);
response.end("saved");
```
>
> Imagine someone types the request by hand and lies in every field. List at least three problems.

> [!check]- Answer & Why
>
> 1. **Bad JSON throws.** With nothing to catch it, the error can stop the server.
> 2. **No shape or type checks.** `text` and `id` may be missing or the wrong type.
> 3. **No ownership check.** Anyone who can send a request can overwrite any note.
> 4. **False success.** It says "saved" even when no row changed.
> 5. **No body size limit** in the teaching version of `readBody`.
>
> A repair for the first four, where `userId` comes from the server's own identity check and never from the body:
>
> 
>
```js
function reply(status, message) {
  response.writeHead(status);
  response.end(message);
}

let body;
try {
  body = JSON.parse(await readBody(request));
} catch {
  return reply(400, "could not read JSON");
}
if (body === null || typeof body.text !== "string" || !Number.isInteger(body.id)) {
  return reply(400, "invalid fields");
}
const result = db
  .prepare("UPDATE notes SET text = ? WHERE id = ? AND owner_id = ?")
  .run(body.text, body.id, userId);
if (result.changes !== 1) {
  return reply(404, "note not found");
}
reply(200, "saved");
```
>
> The size limit still has to be added inside `readBody`.

> [!question] Problem 4: Fix one bug, find another  
> These values arrived from a form:
>
> 
>
```js
function totalCents(entries) {
  let total = 0;
  for (let i = 0; i <= entries.length; i++) {
    total += entries[i].cents;
  }
  return total;
}

totalCents([{ cents: "250" }, { cents: "100" }]);
```
>
> What error appears? After you fix that error, is the function correct? What test would you write?

> [!check]- Answer & Why  
> First you get `TypeError: Cannot read properties of undefined (reading 'cents')`. The condition `<=` allows `i` to be `2`, and `entries[2]` is `undefined`.
>
> Changing it to `<` removes the error, but the function returns the **string** `"0250100"`. Form values are text, so `+` joins them.
>
> Convert and check each value inside a loop that uses `<`:
>
> 
>
```js
const text = entries[i].cents;
const cents = Number(text);
if (text.trim() === "" || !Number.isInteger(cents) || cents < 0) {
  throw new Error("invalid amount");
}
total += cents;
```
>
> The blank check matters because `Number("")` is `0`.
>
> Test the spec, including the type of the result:
>
> 
>
```js
assert.strictEqual(totalCents([{ cents: "250" }, { cents: "100" }]), 350);
assert.throws(() => totalCents([{ cents: "" }]), /invalid amount/);
```

### Novel Transfer Challenge

> [!question] The repair café queue  
> A volunteer repair café gives each visitor a numbered ticket. The table is `tickets(number INTEGER, name TEXT)`, and the server runs this:
>
> 
>
```js
let lastTicket = 0;

async function takeTicket(name) {
  const number = lastTicket + 1;
  await notifyVolunteer(name);
  lastTicket = number;
  db.prepare("INSERT INTO tickets (number, name) VALUES (?, ?)")
    .run(number, name);
  return number;
}
```
>
> Volunteers report that:
>
> - two visitors sometimes get the same number,
> - numbering starts again at 1 after the server restarts,
> - when the notification service is down, nobody can get a ticket.
>
> Explain each symptom. Redesign the function, and describe a test that would have caught the first one.

> [!check]- Answer & Why  
> **Causes**
>
> - **Duplicates:** `lastTicket` is read before the `await` and written after it. Two overlapping calls can both read the same old value. The table has no key to reject the second row.
> - **Restart:** `lastTicket` lives in the program's memory, while the rows live in the database.
> - **Outage:** a rejected `notifyVolunteer` leaves the function before the `INSERT`.
>
> **Redesign:** make the database assign the number, using `number INTEGER PRIMARY KEY, name TEXT NOT NULL`. When an `INSERT` leaves that column out, SQLite chooses a value, and `run` reports it as `lastInsertRowid`.
>
> 
>
```js
async function takeTicket(name) {
  if (typeof name !== "string" || name.trim() === "") {
    throw new Error("name is required");
  }
  const result = db
    .prepare("INSERT INTO tickets (name) VALUES (?)")
    .run(name.trim());
  const number = Number(result.lastInsertRowid);

  try {
    await notifyVolunteer(name.trim());
  } catch (error) {
    console.error("ticket saved, notification failed:", number, error.message);
  }
  return number;
}
```
>
> Catching is justified here **if** the café agrees that a saved ticket is still valid without a notification, for example because volunteers can also check the queue.
>
> **Test:** start both calls before waiting for either one.
>
> 
>
```js
const [a, b] = await Promise.all([takeTicket("Ana"), takeTicket("Ben")]);
assert.notStrictEqual(a, b);
```
>
> The old code gives both callers the same number, so this test fails. Awaiting one call before starting the next would miss the bug.
>
> **Limits of this design:** a double click can still create two tickets with different numbers. Also, a plain `INTEGER PRIMARY KEY` can reuse the highest number if that row is deleted.
