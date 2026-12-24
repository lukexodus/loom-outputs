## The Browser Runtime: DOM, Events, and Forms

### Advance Organizer

**Where you are.** You know that a client sends an HTTP request, a server answers, and the server cannot trust the client. This unit opens up the most common client, the **web browser**.

**Two refreshers:**

- **Event loop (ch00.it07):** JavaScript runs one task to completion at a time, and `await` pauses one function so that other work can run.
- **Untrusted client (ch00.it09):** a server must check every request, because anyone can send any bytes.

**Problem solved.** You will be able to look at a page's source and predict two things: the structure the browser builds from it, and the request it sends when a form is submitted. Then you can write code that changes what happens.

**Words used in this unit:**

| Term | Plain meaning |
| --- | --- |
| **HTML** | Text that describes a page using tags such as `<p>` |
| **Element** | One thing on the page, usually written as a start tag, content, and an end tag |
| **Attribute** | A setting inside a start tag, such as `name="qty"` |
| **Parser** | The part of the browser that reads HTML text and builds objects from it |
| **Form** | An element that groups input boxes and buttons so their values can be sent |
| **DevTools** | The browser's built-in inspector (press F12, or right-click and choose Inspect) |

---

> [!question] Entry Prediction  
> A user presses the button on this form without typing anything.
>
> 
>
```html
<form action="/orders" method="post">
  <input name="item" value="jasmine tea">
  <input name="qty" type="number" value="2">
  <input name="coupon" value="VIP" disabled>
  <input value="ring the bell">
  <input name="price" type="hidden" value="120">
  <button>Place order</button>
</form>
```
>
> Write down the method, the path, and the exact body you expect.

> [!check]- Answer & Why  
> `POST /orders` with body `item=jasmine+tea&qty=2&price=120`.
>
> - `coupon` is missing because **disabled** controls are not sent.
> - "ring the bell" is missing because that input has **no `name`**, so there is no label to send it under.
> - `price` is sent even though it is invisible. Hidden means "not displayed", not "secret" or "locked".
> - The space became `+` because of the encoding that forms use by default.

---

### Concrete-to-Abstract Model

#### 1. A concrete case: text becomes a tree

The server sends plain text:

```html
<body>
  <h1>Menu</h1>
  <p>Tea is <strong>hot</strong></p>
</body>
```

The parser turns it into objects arranged by containment:

```text
body
├── h1
│   └── "Menu"
└── p
    ├── "Tea is "
    └── strong
        └── "hot"
```

This tree is the **DOM** (Document Object Model). Each item in it is a **node**: either an element or a piece of text. Line breaks and indentation also produce whitespace text nodes, which these diagrams leave out.

The tree is not always a literal copy of the text. The parser repairs input by fixed rules. For example, `<p>one<p>two` produces two **sibling** paragraphs (side by side), not one inside the other, because a new `<p>` closes the previous one. A full document with no `<head>` or `<body>` tags still gets those elements.

#### 2. JavaScript works on the tree, not on the text

```js
const heading = document.querySelector("h1"); // find the first h1 node
heading.textContent = "Today's menu";          // change that object
```

The screen updates because the browser draws from the DOM. The HTML file on the server is untouched.

#### 3. Events and default actions

An **event** is the browser's notice that something happened, such as a click or a form submission. An **event handler** is a function you hand to the browser to run when that event occurs.

```js
element.addEventListener("click", () => console.log("clicked"));
```

This is a function passed as a value. When the user acts, the handler runs on the same call stack you already know.

Some events also have a **default action**: what the browser does on its own.

| User action | Event | Default action |
| --- | --- | --- |
| Clicks a link | `click` | Loads the linked page |
| Submits a form | `submit` | Sends a request and shows the response as a new page |
| Clicks a plain `<button type="button">` | `click` | Nothing |

Calling `event.preventDefault()` in a handler cancels the default action. It does not stop your handler from running.

#### 4. A form submission is an HTTP request

The browser builds the request from the form:

| Part of request | Comes from | If omitted |
| --- | --- | --- |
| Method | `method` attribute | `GET` |
| Target URL | `action` attribute | The current page's URL |
| Data | Each enabled control that has a `name`, using its **current** value, in page order |  |
| Body encoding (POST) | `enctype` attribute | `application/x-www-form-urlencoded` |

Three details matter:

- A checkbox or radio button is sent only if it is checked.
- A button's `name` and value are sent only if that button submitted the form.
- With `GET`, the data goes into the **query string** (the part of the URL after `?`), and there is no body.

```mermaid
flowchart TD
    A["User presses a submit button or Enter"] --> B{"Browser's input checks pass?"}
    B -- No --> C["Browser shows a warning.<br/>No submit event, no request"]
    B -- Yes --> D["submit event: your handler runs"]
    D --> E{"preventDefault called<br/>before the handler returned or paused?"}
    E -- No --> F["Browser sends the request<br/>and replaces the page with the response"]
    E -- Yes --> G["No automatic request.<br/>Your code decides what happens"]
```

> [!important] Invariant  
> The server receives **requests**, never your DOM. Everything in the browser, including the HTML, the DOM, and your JavaScript, can be read and changed by the person using it.

---

### Worked → Faded Practice + Misconception Repair

#### Worked Example: a tea order, from plain form to handler

Make a new folder with two files.

**`page.html`**

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title>Tea order</title>
  </head>
  <body>
    <h1>Order tea</h1>
    <form id="order" action="/orders" method="post">
      <label>Item <input name="item" value="jasmine tea" readonly></label>
      <label>Quantity
        <input name="qty" type="number" value="2" min="1" max="10" required>
      </label>
      <input name="price" type="hidden" value="120">
      <button>Place order</button>
    </form>
    <p id="status"></p>
  </body>
</html>
```

**`server.mjs`**

```js
import { createServer } from "node:http";
import { readFile } from "node:fs/promises";

const server = createServer((req, res) => {
  let body = "";
  req.setEncoding("utf8");
  req.on("data", (piece) => { body += piece; }); // the body arrives in pieces
  req.on("end", async () => {                    // the whole body is here
    console.log(req.method, req.url, req.headers["content-type"] || "-",
      JSON.stringify(body));

    if (req.method === "GET" && req.url === "/") {
      const html = await readFile("page.html", "utf8");
      res.writeHead(200, { "content-type": "text/html; charset=utf-8" });
      res.end(html);
    } else if (req.method === "POST" && req.url === "/orders") {
      const fields = new URLSearchParams(body); // decodes the form body
      const item = fields.get("item");
      const qty = Number(fields.get("qty"));
      const valid = item === "jasmine tea" &&
        Number.isInteger(qty) && qty >= 1 && qty <= 10;
      res.writeHead(valid ? 200 : 400,
        { "content-type": "text/plain; charset=utf-8" });
      res.end(valid ? `Accepted: total ${qty * 120}` : "Rejected: bad order");
    } else {
      res.writeHead(404);
      res.end();
    }
  });
});

server.listen(3000, () => console.log("Open http://localhost:3000"));
```

Notice that the server **never reads the submitted `price`**. It uses its own value of 120, because the price is the server's decision.

**Step 1: run it.** In that folder, run `node server.mjs`, then open `http://localhost:3000`.

**Step 2: predict the native request.** Change the quantity to 3 and press the button. The terminal shows:

```text
POST /orders application/x-www-form-urlencoded "item=jasmine+tea&qty=3&price=120"
```

The page is **replaced** by `Accepted: total 360`. That replacement is the default action. (You may also see a request for `/favicon.ico`, the browser asking for a tab icon.)

**Step 3: add a handler.** Go back to the form. In `page.html`, paste this just before `</body>`. Placing it there matters: the parser runs a script when it reaches it, so only elements **above** the script exist in the tree at that moment.

```html
\<script\>
  const form = document.querySelector("#order");        // "#order" = id is order
  const statusLine = document.querySelector("#status");

  form.addEventListener("submit", async (event) => {
    event.preventDefault();                                // 1
    const body = new URLSearchParams(new FormData(form));  // 2
    statusLine.textContent = "Sending…";                   // 3
    try {
      const response = await fetch(form.action, { method: "POST", body }); // 4
      const text = await response.text();
      statusLine.textContent = response.ok                 // 5
        ? text
        : `Error ${response.status}: ${text}`;
    } catch {
      statusLine.textContent = "Could not confirm the order."; // 6
    }
  });
\</script\>
```

| Line | What it does | Why |
| --- | --- | --- |
| 1 | Cancels the page replacement | Must happen before any `await` |
| 2 | `FormData` collects the form's entries, and `URLSearchParams` encodes them | Matches the fields the browser would have sent |
| 3 | Shows progress | `textContent` treats the string as text, never as HTML |
| 4 | `fetch` sends an HTTP request from code | Returns a promise for the response |
| 5 | Checks `response.ok` (true for 2xx) | `fetch` does **not** throw on a 400 or 500 |
| 6 | Handles failures such as a lost connection | The server may or may not have received the order |

Reload and submit. The server log shows the same body, but the page stays put and only the status line changes.

---

#### Faded Practice: a search form

Replace the contents of `<body>` in a copy of your page (keep the original) with:

```html
<form id="search" action="/search">
  <input name="q" value="green tea &amp; mint">
  <input name="instock" type="checkbox" checked>
  <input name="sale" type="checkbox">
  <button name="go" value="1">Search</button>
</form>
<p id="output"></p>
```

(`&amp;` is how HTML text writes a literal `&`. The value in the DOM is `green tea & mint`.)

> [!question] Faded step 1: predict the request  
> Before adding any script, the user presses **Search**. Write the request line (method and path with query string).

> [!check]- Answer & Why  
> `GET /search?q=green+tea+%26+mint&instock=on&go=1`
>
> - There is no `method`, so it is `GET`.
> - The `&` inside the value becomes `%26`. A bare `&` would look like the separator between fields.
> - A checked checkbox with no `value` sends `on`. The unchecked `sale` sends nothing.
> - `go=1` appears because this named button submitted the form.
>
> Your server has no `/search` path, so it answers 404. The log still shows the request.

> [!question] Faded step 2: fill the four blanks  
> Show the URL on the page instead of going to it.
>
> 
>
```js
const search = document.querySelector("#search");
const output = document.querySelector("#output");

search.addEventListener("______", (event) => {
  event.______();
  const query = new URLSearchParams(new FormData(______, event.submitter));
  output.textContent = `${______.action}?${query}`;
});
```

> [!check]- Answer & Why  
> The blanks are `submit`, `preventDefault`, `search`, `search`.
>
> - Listen for `submit` on the **form**, not `click` on the button, so that pressing Enter is covered by the same code.
> - `preventDefault` stops the navigation.
> - `FormData` needs the form to collect from. `event.submitter` is the button that submitted it, so `go=1` is included.
> - `search.action` is the full target URL.

---

#### Misconception Repair 1: "Editing the DOM changes data on the server"

**Test it.** Load your original page. In DevTools, open the **Elements** panel, change the heading to `Free tea`, and change the hidden price to `1`. Watch the terminal: **nothing is logged**. Reload, and both edits vanish.

**Why.** The DOM is the browser's private, in-memory copy, built from one response. Reloading builds a new one.

**The precise boundary.** An edit can change what the **next request** contains. If you edit the price and submit without reloading, the server receives `price=1`. Your server ignores it. A server that trusted it would be charging whatever the customer typed.

#### Misconception Repair 2: "`required` and `disabled` protect the server"

**Test it.** Skip the page entirely. Save this as `direct.mjs` and run it in a second terminal while the server is running:

```js
const response = await fetch("http://localhost:3000/orders", {
  method: "POST",
  body: new URLSearchParams({ item: "jasmine tea", qty: "-5", price: "0" }),
});
console.log(response.status, await response.text());
```

It prints `400 Rejected: bad order`. No form, `min`, or `required` was involved. Only the server's `if` condition stopped a negative order.

| Browser feature | What it helps with | What the server may assume |
| --- | --- | --- |
| `required`, `min`, `max` | Quick feedback to honest users | Nothing |
| `disabled`, `readonly` | Guiding what can be edited | Nothing |
| `type="hidden"` | Carrying a value without displaying it | Nothing |
| Your submit handler | A smoother page | Nothing |

**Boundary for validation:** the browser's input checks run when a user submits through the form. They do not apply to requests made by other code. Even inside the page, calling `form.submit()` from JavaScript skips both the checks and the `submit` event.

---

### Exit Check (Production & Transfer)

Attempt both without looking back.

> [!question] 1. Causal explanation  
> A teammate writes this, and the page still reloads on submit. Explain the chain of causes.
>
> 
>
```js
form.addEventListener("submit", async (event) => {
  await checkStock();
  event.preventDefault();
});
```

> [!check]- Answer & Why  
> The handler runs until `await checkStock()`, where it pauses and hands control back to the browser. As far as the event is concerned, the handler is finished for now, and `preventDefault` has not been called. The browser therefore performs the default action. When the function later resumes, calling `preventDefault` is too late to have any effect.
>
> **Fix:** call `event.preventDefault()` as the first line, then `await`.

> [!question] 2. Novel application: seat booking
>
> 
>
```html
<section>
  <h2>Book seats</h2>
  <p>Show <strong>7 pm</strong>
  <form id="booking" action="/bookings" method="post">
    <input name="email" type="email" value="ana@example.com">
    <input name="seats" type="number" value="2" min="1" max="4">
    <input name="discount" value="50" disabled>
    <button type="button">Help</button>
    <button>Book</button>
  </form>
  <p id="result"></p>
</section>
```
>
> 1. Draw the DOM tree under `section`.
> 2. The user sets seats to 4 and presses **Book**. Write the method, path, content type, and body.
> 3. The user types 9 instead and presses **Book**. What reaches the server?
> 4. Write a submit handler that keeps the page in place and reports the result in `#result`.
> 5. Write a server-side function `isValidBooking(body)` and two `node:test` tests for it.

> [!check]- Answer & Why  
> **1. Tree**
>
> 
>
```text
section
├── h2 ── "Book seats"
├── p
│   ├── "Show "
│   └── strong ── "7 pm"
├── form
│   ├── input (email)
│   ├── input (seats)
│   ├── input (discount)
│   ├── button ── "Help"
│   └── button ── "Book"
└── p (id="result")
```
>
> The `p` has no end tag, but a `<form>` start tag closes an open paragraph. So the form is its **sibling**, not its child.
>
> **2. Request**  
> `POST /bookings`, `application/x-www-form-urlencoded`, body `email=ana%40example.com&seats=4`. The `@` is encoded as `%40`. The disabled discount is left out, and neither button has a name.
>
> **3. Nothing.** 9 exceeds `max`, so the browser shows a warning, with no `submit` event and no request. Another program could still send `seats=9`.
>
> **4. Handler**
>
> 
>
```js
const booking = document.querySelector("#booking");
const result = document.querySelector("#result");

booking.addEventListener("submit", async (event) => {
  event.preventDefault();
  const body = new URLSearchParams(new FormData(booking));
  try {
    const response = await fetch(booking.action, { method: "POST", body });
    result.textContent = response.ok
      ? "Booked"
      : `Not booked (${response.status})`;
  } catch {
    result.textContent = "Could not confirm the booking";
  }
});
```
>
> **5. Server check** (`booking.mjs`)
>
> 
>
```js
export function isValidBooking(body) {
  const fields = new URLSearchParams(body);
  const email = fields.get("email") || ""; // empty string if missing
  const seats = Number(fields.get("seats"));
  return email.includes("@") &&
    Number.isInteger(seats) && seats >= 1 && seats <= 4;
}
```
>
> `booking.test.mjs`
>
> 
>
```js
import test from "node:test";
import assert from "node:assert/strict";
import { isValidBooking } from "./booking.mjs";

test("accepts four seats", () => {
  assert.equal(isValidBooking("email=ana%40example.com&seats=4"), true);
});

test("rejects nine seats", () => {
  assert.equal(isValidBooking("email=ana%40example.com&seats=9"), false);
});
```
>
> Run it with `node --test`. The `@` test is only a minimal shape check and does not prove the address exists.

---

### Retention Anchors

**Core primitives**

- **DOM:** the tree of objects the browser builds from HTML.
- **Handler:** your function that runs when an event occurs.
- **Default action:** what the browser does unless you cancel it.
- **Form entries:** name and value pairs from enabled, named controls.

**Causal edges**

- HTML text → parser (with repairs) → DOM → screen
- Submit → input checks → `submit` event → handler → default action unless cancelled
- DOM edit → local change only → reaches the server only through a later request

**Boundary conditions**

- `preventDefault` works only while the event is still being handled, so call it before any `await`.
- The request rules above cover ordinary HTML forms. File uploads need a different encoding (`multipart/form-data`).
- The demo server is for learning. Among other gaps, a production server must limit how large a request body can be.
- Browser checks improve the experience. **Server checks enforce the rules.**
