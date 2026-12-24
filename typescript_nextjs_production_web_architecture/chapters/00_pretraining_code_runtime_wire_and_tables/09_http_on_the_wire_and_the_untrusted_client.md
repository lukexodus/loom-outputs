## HTTP on the Wire and the Untrusted Client

### Advance Organizer

**Where you are:** Chapter 0, unit 9 of 69. So far your code has run inside one program. Now two programs talk to each other.

**Two refreshers:**

- **Modules and setup (ch00.it06):** `import` brings code from another file or from Node itself into your file.
- **Async (ch00.it08):** `await` pauses one function, and other work can run during the pause.

**The problem this unit solves:** your app will receive messages from programs you did not write. You need to know what those messages look like and how much of them to believe.

**Words you need first**

| Word | Plain meaning |
| --- | --- |
| **Client** | The program that *sends* a message asking for something |
| **Server** | The program that *waits* for those messages and replies |
| **HTTP** | The agreed rules for how those messages are written |
| **Request / response** | The client's message / the server's reply |
| **`curl`** | A terminal program that sends any request you type |
| **`127.0.0.1`** | An address meaning "this same computer" |
| **Port** (`:3000`) | A number that picks which program on the computer gets the message |

**Setup:** you need Node.js and `curl` (check with `node --version` and `curl --version`). The commands use macOS, Linux, or Git Bash quoting. Windows PowerShell quotes differently, so use Git Bash there.

> [!question] Entry Prediction  
> Your app's screen only lets a user pick a quantity from 1 to 20. Coffee costs 45 pesos. The server runs this:
>
> 
>
```js
const total = 45 * data.quantity; // data came from the request
```
>
> 1. Can a quantity of `-5` ever reach this line?
> 2. If it does, what total comes out?
>
> Commit to both answers before opening the key.

> [!check]- Answer & Why
>
> 1. **Yes.** The limit exists only inside your screen. A different program, such as `curl`, can send any text to the server without ever using that screen.
> 2. **-225.** The multiplication has no idea what a sensible order is. Unless the server checks, it may treat this as a real order, perhaps as money owed *to* the customer.

---

### Concrete-to-Abstract Model

#### A grounded case: ordering two coffees

This is the text a client sends:

```http
POST /orders HTTP/1.1
Host: 127.0.0.1:3000
Content-Type: application/json
Content-Length: 30

{"item":"coffee","quantity":2}
```

This is the text the server sends back:

```http
HTTP/1.1 201 Created
Content-Type: application/json
Content-Length: 41

{"item":"coffee","quantity":2,"total":90}
```

A real exchange carries a few more lines, such as the date. These are the ones to learn first.

#### Request and response anatomy

Both messages have the same four-part shape:

| Part | In the request | In the response |
| --- | --- | --- |
| **1. Start line** | `POST /orders HTTP/1.1`: **method** (the kind of action), **path** (what it acts on), version | `HTTP/1.1 201 Created`: version, **status code**, short label |
| **2. Headers** | `Name: value` lines that describe the message | Same |
| **3. Blank line** | Marks the end of the headers | Same |
| **4. Body** | The data being sent (may be empty) | The data being returned (may be empty) |

Two common methods are `GET` (give me something) and `POST` (here is data, act on it).

`Content-Type` is a label saying what format the body claims to be. `Content-Length` is the body's size in **bytes**, the units computers use to store text. Plain English letters take one byte each, while some symbols, such as `₱`, take more.

#### Status code classes

The first digit tells you the general outcome, even if you do not know the exact code.

| Class | Meaning | Examples |
| --- | --- | --- |
| **1xx** | "Received so far, keep going" (you will rarely handle these) | `100 Continue` |
| **2xx** | It worked | `200 OK`, `201 Created` |
| **3xx** | Look somewhere else, or use your saved copy | `301 Moved Permanently`, `304 Not Modified` |
| **4xx** | The **request** has a problem | `400 Bad Request`, `404 Not Found`, `409 Conflict` |
| **5xx** | The **server** failed | `500 Internal Server Error` |

The server's code chooses the number. A badly written server can answer `200` to a failure, so choosing honest codes is your job.

#### JSON serialization

Objects live inside one program's memory. Only a stream of bytes can travel to another program. **Serialization** turns a value into text, and **parsing** turns text back into a value. **JSON** is the common text format for this.

```js
// json-boundary.mjs
const order = {
  item: "coffee",
  placedAt: new Date("2026-01-15T08:30:00Z"), // a date-and-time object
  note: undefined,
  total() { return 90; },                     // a function property
};

const wire = JSON.stringify(order); // value -> text
const copy = JSON.parse(wire);      // text -> new value

console.log(wire);
console.log(typeof order.placedAt, typeof copy.placedAt); // typeof names the kind of value
console.log("note" in copy, "total" in copy);             // "in" asks: does this property exist?
console.log(copy === order);                              // same object?
```

Run `node json-boundary.mjs`:

```text
{"item":"coffee","placedAt":"2026-01-15T08:30:00.000Z"}
object string
false false
false
```

**Boundary: JSON is not a perfect copy.**

| You put in | The other side gets |
| --- | --- |
| A date object | A string |
| A property holding `undefined` or a function | Nothing: the property is gone |
| `undefined` or a function inside an array | `null` |
| `NaN` ("not a number", for example from `0 / 0`) | `null` |

The last line of output links to ch00.it04. Parsing builds a **new** object, so no reference is shared between client and server. Changing one side's object never changes the other's.

#### Statelessness and the client trust boundary

**Stateless** means HTTP treats each request as complete on its own. The protocol does not say "this is the same person as last time." If the server needs to know something, the request has to carry it.

The **trust boundary** is the line between code you control and input you do not. Everything in a request (method, path, headers, body) was written by the sender.

```mermaid
flowchart LR
  subgraph outside["Sender side: you do not control this"]
    A["Your app's screen"]
    B["curl"]
    C["Any other program"]
  end
  subgraph inside["Your server: you control this"]
    D{"Valid JSON?"}
    E{"Allowed values?"}
    F["Act using the server's own data"]
    R["Reject with 400"]
  end
  A --> D
  B --> D
  C --> D
  D -- no --> R
  D -- yes --> E
  E -- no --> R
  E -- yes --> F
```

**Invariant (a rule that must always hold):** *nothing from a request is used until the server has checked it, and facts the server already owns, such as prices, are never taken from the client.*

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: a tiny server that does not believe the client

Save this as `order-server.mjs`:

```js
import { createServer } from "node:http";

const prices = { coffee: 45, pandesal: 5 }; // owned by the server
const orders = [];                          // lives only while the server runs

// Step 1: one function that writes every reply
function send(res, status, data) {
  res.statusCode = status;
  res.setHeader("Content-Type", "application/json");
  res.end(JSON.stringify(data));
}

// Step 2: the body can arrive in pieces, so collect them all
async function readBody(req) {
  req.setEncoding("utf8"); // read the bytes as text
  let text = "";
  for await (const piece of req) { // a loop that waits for each piece
    text += piece;
  }
  return text;
}

async function handle(req, res) {
  // Step 3: accept only the one action we offer (req.url holds the path)
  if (req.method !== "POST" || req.url !== "/orders") {
    return send(res, 404, { error: "no such route" });
  }

  const text = await readBody(req);

  // Step 4: the text may not be JSON at all
  let data;
  try {
    data = JSON.parse(text);
  } catch {
    return send(res, 400, { error: "body is not valid JSON" });
  }

  // Step 5: valid JSON may still not be an object
  if (typeof data !== "object" || data === null) {
    return send(res, 400, { error: "body must be an object" });
  }

  // Step 6: check each value you plan to use
  const item = data.item;
  const quantity = data.quantity;
  if (typeof item !== "string" || !Object.hasOwn(prices, item)) {
    return send(res, 400, { error: "unknown item" });
  }
  if (!Number.isInteger(quantity) || quantity < 1 || quantity > 20) {
    return send(res, 400, { error: "quantity must be a whole number, 1 to 20" });
  }

  // Step 7: compute from the server's data
  const order = { item, quantity, total: prices[item] * quantity };
  orders.push(order);
  send(res, 201, order);
}

// Step 8: Node calls this function once for every request
const server = createServer((req, res) => {
  handle(req, res).catch((error) => {
    console.error(error);
    if (!res.headersSent) send(res, 500, { error: "server error" });
  });
});

server.listen(3000, "127.0.0.1", () => console.log("listening on port 3000"));
```

#### Why each step exists

| Step | Cause → effect |
| --- | --- |
| 1 | One reply function means status, label, and body are always set together. |
| 2 | Large bodies arrive in pieces. Parsing only one piece would fail. |
| 3 | `return send(...)` replies **and stops**, so later code cannot run. |
| 4 | `JSON.parse` throws on bad text. That is the sender's fault, so answer 4xx. |
| 5 | `null` is valid JSON, but reading `null.item` throws an error. |
| 6 | `Object.hasOwn` asks whether `prices` itself has that name. A plain `prices[item]` lookup would also find built-in names such as `toString`. |
| 7 | The client chooses *what* to order. The server decides *what it costs*. |
| 8 | `.catch` handles unexpected failures. Without it, a rejected promise that nobody handles stops Node, taking the server down for everyone. |

#### Run it and send what no screen would send

In terminal 1, run `node order-server.mjs`. In terminal 2:

```bash
curl -v http://127.0.0.1:3000/orders \
  -H "Content-Type: application/json" \
  -d '{"item":"coffee","quantity":2}'
```

`-H` adds a header. `-d` supplies a body and makes the method `POST`. `-v` shows lines you sent with `>` and lines you received with `<`.

Now change only the text after `-d`:

| Body sent | Reply | Which check acted |
| --- | --- | --- |
| `{"item":"coffee","quantity":-5}` | 400 | Range |
| `{"item":"coffee","quantity":"2"}` | 400 | `"2"` is text, not a number |
| `{"item":"toString","quantity":1}` | 400 | `Object.hasOwn` |
| `{"item":"coffee","quantity":2,"total":1}` | 201, total **90** | The client's `total` is never read |
| `null` | 400 | Object check |
| `{oops` | 400 | JSON parsing |

#### Faded step: accept an optional pickup time

JSON has no date type, so the client sends a string. Fill the three blanks, then place this just above Step 7:

```js
let pickupAt; // stays undefined if the client sends none
if (data.pickupAt !== undefined) {
  if (typeof data.pickupAt !== ______) {
    return send(res, ____, { error: "pickupAt must be text" });
  }
  pickupAt = new Date(data.pickupAt);
  if (Number.isNaN(pickupAt.getTime())) { // getTime() is NaN for an unreadable date
    return send(res, ____, { error: "pickupAt is not a readable date" });
  }
}
```

Then change Step 7's object to `{ item, quantity, total: prices[item] * quantity, pickupAt }`.

> [!question] Faded Check
>
> 1. What goes in the blanks?
> 2. What `pickupAt` comes back if you send `"2026-12-25T09:00:00+08:00"`?
> 3. What happens to the property if you send no `pickupAt`?

> [!check]- Answer & Why
>
> 1. `"string"`, `400`, `400`. The type check matters because `new Date(null)` produces a valid date in 1970, so checking only the date would accept nonsense. Both failures come from the request, so both are 4xx.
> 2. `"2026-12-25T01:00:00.000Z"`. It is the same moment, written in UTC (the world reference time, shown by `Z`). The `+08:00` meant eight hours ahead of it.
> 3. It is missing from the reply, because `JSON.stringify` drops properties holding `undefined`.
>
> **Limit of this check:** it proves Node can read the string as a date. It does not enforce one exact format or require a future time. Add those rules if your app needs them.

#### Misconception 1: "Only my web page can send requests to my server"

**False.** A server receives bytes. It cannot see which screen, if any, produced them. You have just sent requests with `curl`, including values your screen would block.

A header naming the sending program does not help, because the sender writes that too:

```bash
curl http://127.0.0.1:3000/orders -H "User-Agent: MyOfficialApp" -d 'anything I like'
```

Checks on the screen help honest users fix mistakes early. Checks on the server protect the system. Keep both, and rely only on the server's.

**Boundary:** a server listening on `127.0.0.1` is reachable only from your own computer. Network rules can also restrict who reaches a deployed server. For a public app, assume anyone can send it anything.

#### Misconception 2: "The server remembers who I am between requests"

Run this as `whoami.mjs`:

```js
import { createServer } from "node:http";

let lastName = "nobody"; // ONE variable shared by every request

createServer((req, res) => {
  if (req.url.startsWith("/hello/")) {
    lastName = req.url.slice("/hello/".length); // the text after /hello/
  }
  res.end(`You are ${lastName}\n`);
}).listen(3001, "127.0.0.1");
```

Call `/hello/ana`, then `/hello/ben`, then `/me` as Ana (use `curl http://127.0.0.1:3001/me`):

```mermaid
sequenceDiagram
  participant A as Ana's terminal
  participant S as Server with one lastName
  participant B as Ben's terminal
  A->>S: GET /hello/ana
  S-->>A: You are ana
  B->>S: GET /hello/ben
  S-->>B: You are ben
  A->>S: GET /me
  S-->>A: You are ben (wrong person)
```

The server *can* keep values in memory. What it lacks is any built-in way to know which value belongs to the sender of `/me`. Requests from different people can also interleave at every `await`, so a shared "current user" can change while your function is paused.

The repair is for **each request to carry identifying proof that the server checks**. A header such as `X-User: ana` is only a claim, since anyone can type it. Later chapters build real proof.

---

### Exit Check (Production & Transfer)

Work without looking back, and write your answers before opening a key.

> [!question] 1. Explain the cause  
> A teammate says: "Our screen already limits quantity to 1–20, so delete the server's check. It's duplicate code." Explain what goes wrong, naming a specific request.

> [!check]- Answer & Why  
> The two checks run in different places. The screen's check runs on the sender's side, which the sender can change or skip. A `curl` command sending `{"item":"coffee","quantity":-5}` never touches the screen. Without the server check, the server computes -225 and stores that order. Only the server's check sits inside the trust boundary.

> [!question] 2. Build a new action  
> Design `POST /bookings`. Room `A` has 4 seats and room `B` has 8. **Total booked seats must never exceed capacity.**
>
> 1. Write the raw request and success response for booking 3 seats in room A.
> 2. Write the handler logic after the body has been parsed and confirmed to be an object, with status codes.
> 3. Name three hostile or unusual tests and their expected replies.
> 4. Explain why two requests cannot both slip past your capacity check in this single server program.

> [!check]- Answer & Why  
> **1. Raw messages**
>
> 
>
```http
POST /bookings HTTP/1.1
Host: 127.0.0.1:3000
Content-Type: application/json
Content-Length: 22

{"room":"A","seats":3}
```
>
> 
>
```http
HTTP/1.1 201 Created
Content-Type: application/json
Content-Length: 22

{"room":"A","seats":3}
```
>
> **2. Logic**
>
> 
>
```js
// outside handle, so bookings accumulate
const capacity = { A: 4, B: 8 };
const booked = { A: 0, B: 0 };

// inside handle, after the object check
const room = data.room;
const seats = data.seats;
if (typeof room !== "string" || !Object.hasOwn(capacity, room)) {
  return send(res, 400, { error: "unknown room" });
}
if (!Number.isInteger(seats) || seats < 1) {
  return send(res, 400, { error: "seats must be a positive whole number" });
}
if (booked[room] + seats > capacity[room]) {
  return send(res, 409, { error: "not enough seats" });
}
booked[room] += seats;
send(res, 201, { room, seats });
```
>
> `409 Conflict` fits because the request is well formed but clashes with the current bookings.
>
> **3. Tests**
>
> - `seats: -1` → 400. A negative booking would otherwise free up seats.
> - `room: "toString"` → 400. It is a built-in name, not a room.
> - Book 3 seats in A twice → 201, then 409. Each request is valid alone, but together they exceed 4.
>
> **4. Why the check holds:** there is no `await` between the capacity check and `booked[room] += seats`. That stretch runs to completion before another request's code can run. Adding an `await` there would let two requests both pass the check.
>
> **Boundary:** this protection covers one running server program. Restarting it erases `booked`, and two copies of the server would each keep a separate count.

> [!question] 3. Predict the wire  
> What does the receiver get after `JSON.parse(JSON.stringify(x))`?
>
> 
>
```js
const x = {
  due: new Date("2026-03-01T00:00:00Z"),
  reminder: undefined,
  format: () => "short",
  tags: ["a", undefined],
  score: 0 / 0,
};
```

> [!check]- Answer & Why
>
> 
>
```js
{ due: "2026-03-01T00:00:00.000Z", tags: ["a", null], score: null }
```
>
> The date becomes a string. The `undefined` and function **properties** disappear. Inside the array, `undefined` becomes `null` so that positions stay the same. `NaN` has no JSON form, so it also becomes `null`.

---

### Retention Anchors

**Core primitives**

- **Message:** start line, headers, blank line, optional body.
- **Status class:** 2xx worked, 3xx look elsewhere, 4xx request problem, 5xx server failure.
- **JSON:** `stringify` turns a value into text, and `parse` builds a new value from text.
- **Trust boundary:** all request content is the sender's claim until the server checks it.

**Causal edges**

- Sender controls the bytes → screen limits can be bypassed → the server must check.
- HTTP is stateless → each request must carry what identifies it → the server must verify that.
- Only text travels → types and references can be lost → rebuild and check values on arrival.
- Unexpected input → unhandled error → the whole server can stop.

**Boundary conditions**

- The readable line format shown here is **HTTP/1.1**. HTTP/2 and HTTP/3 carry the same ideas in a compact form that is not plain lines.
- A connection may be reused for several requests. That does not make HTTP remember who you are.
- **HTTPS** scrambles messages in transit so outsiders cannot read or alter them. It does not make the sender's values truthful.
- These teaching servers are **not production ready**. For example, `readBody` accepts a body of any size, so a huge one could exhaust memory.

**One-line test for any handler:** *"What happens if someone types this request by hand and lies in every field?"*
