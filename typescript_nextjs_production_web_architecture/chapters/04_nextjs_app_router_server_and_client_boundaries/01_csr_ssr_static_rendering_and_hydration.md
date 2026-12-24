## CSR, SSR, Static Rendering, and Hydration

**You already have these three ideas:**

- Each React render sees one snapshot of state, and a state update queues another render.
- An effect runs after React commits, which makes it the place to reach things outside React.
- HTTP is a request followed by a response, and the server cannot trust the client.

### Advance Organizer

You know that a component returns elements, which are plain objects describing UI (ch03.it01). This unit asks **who turns that description into something on screen, and when**. The answer affects how soon visitors see content, how soon buttons work, how fresh the data is, and a whole family of bugs.

| Term | Plain meaning |
| --- | --- |
| **Client** | Here, the visitor's browser |
| **Server** | A program that waits for requests and sends responses |
| **Render** (React) | Call your components to work out what the UI should be |
| **Paint** (browser) | Draw pixels on the screen |
| **Build** | A preparation step you run once, before the server takes visitors |
| **Bundle** | One JavaScript file made by combining your code and its imports, for the browser to download |
| **Interactive** | Your code responds to clicks and typing |

> [!question] Entry Prediction  
> A server sends a page that already shows a button reading `Likes: 0`. It is a React button with an `onClick` that adds 1. The JavaScript file arrives 3 seconds late. You click at second 1. What will the button read at second 5?
>
> - (a) `Likes: 1`, because the button was on screen when you clicked
> - (b) `Likes: 1`, because the click is saved and applied when the JavaScript arrives
> - (c) `Likes: 0`

> [!check]- Answer & Why  
> **(c).** At second 1 the browser has a button but none of your code, so nothing is listening for the click. In the lab below, the early click is lost. It is not applied later. A second click, after the JavaScript runs, gives `Likes: 1`.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one button, three deliveries

Make an empty folder, open a terminal in it, and install three packages:

```bash
npm init -y
npm install react@19.3.1 react-dom@19.3.1 esbuild@0.28.2
```

`esbuild` is the tool that makes bundles. It also removes TypeScript types without checking them.

Create these five files.

```tsx
// LikeButton.tsx: the component, shared by server and browser
import { useState } from "react";

export function LikeButton() {
  const [likes, setLikes] = useState(0);
  return <button onClick={() => setLikes(likes + 1)}>{`Likes: ${likes}`}</button>;
}
```

```ts
// html.ts: wraps some content in a complete page
export function htmlDocument(rootContent: string): string {
  const madeAt = new Date().toISOString();
  return `<!doctype html><meta charset="utf-8"><p>HTML made at ${madeAt}</p><div id="root">${rootContent}</div><script src="/client.js" defer>\</script\>`;
}
```

`defer` tells the browser to keep reading the page and run the script afterwards.

```tsx
// build.tsx: runs once, before any visitor
import { writeFileSync } from "node:fs";
import { renderToString } from "react-dom/server";
import { LikeButton } from "./LikeButton";
import { htmlDocument } from "./html";

writeFileSync("static.html", htmlDocument(renderToString(<LikeButton />)));
console.log("BUILD: wrote static.html");
```

`renderToString` calls your component and returns HTML as a string of text.

```tsx
// server.tsx: runs continuously and answers requests
import { createServer } from "node:http";
import { readFileSync } from "node:fs";
import { renderToString } from "react-dom/server";
import { LikeButton } from "./LikeButton";
import { htmlDocument } from "./html";

createServer((request, response) => {
  console.log("REQUEST:", request.url);

  if (request.url === "/client.js") {
    response.setHeader("content-type", "text/javascript");
    // Pretend the network is slow: send the JavaScript 3 seconds late.
    setTimeout(() => response.end(readFileSync("client.js")), 3000);
    return;
  }

  response.setHeader("content-type", "text/html");
  if (request.url === "/csr") response.end(htmlDocument(""));
  else if (request.url === "/ssr") response.end(htmlDocument(renderToString(<LikeButton />)));
  else if (request.url === "/static") response.end(readFileSync("static.html"));
  else {
    response.statusCode = 404;
    response.end("Not found");
  }
}).listen(3000, () => console.log("Open http://localhost:3000/ssr"));
```

```tsx
// client.tsx: runs in the browser
import { createRoot, hydrateRoot } from "react-dom/client";
import { LikeButton } from "./LikeButton";

const container = document.getElementById("root");
if (!container) throw new Error("No #root element");

if (container.hasChildNodes()) {
  hydrateRoot(container, <LikeButton />); // HTML is already there: reuse it
} else {
  createRoot(container).render(<LikeButton />); // empty box: create the elements
}
console.log("JavaScript ran");
```

Now bundle, build, and start:

```bash
npx esbuild client.tsx --bundle --jsx=automatic --outfile=client.js
npx esbuild build.tsx server.tsx --bundle --platform=node --packages=external --format=esm --jsx=automatic --outdir=out --out-extension:.js=.mjs
node out/build.mjs
node out/server.mjs
```

#### What comes back

These are the important parts of the three responses:

```html
<!-- /csr    --> <div id="root"></div>
<!-- /ssr    --> <div id="root"><button>Likes: 0</button></div>
<!-- /static --> <div id="root"><button>Likes: 0</button></div>
```

Here is what headless Chrome (Chrome run by a script, with no window) showed with React 19.3.1:

| URL | At 1 second | Early click | After the JavaScript runs | Click again |
| --- | --- | --- | --- | --- |
| `/csr` | No button | Nothing to click | `Likes: 0` | `Likes: 1` |
| `/ssr` | `Likes: 0` | Lost | `Likes: 0` | `Likes: 1` |
| `/static` | `Likes: 0` | Lost | `Likes: 0` | `Likes: 1` |

`/ssr` and `/static` look identical. To tell them apart, reload each one and watch the "HTML made at" line. On `/ssr` it changes every time. On `/static` it stays frozen at the moment you ran the build. (The `Z` at the end means UTC, which is 8 hours behind Manila.)

#### Representational: the timelines

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 350" role="img" font-family="sans-serif" font-size="12">  
<title>Three rendering timelines (svg_diagram)</title>  
<rect width="720" height="350" fill="`#ffffff`" />  
<text x="12" y="20" font-size="14" font-weight="bold" fill="`#111111`">Where time goes: CSR vs SSR vs Static (svg_diagram)</text>  
<text x="150" y="44" text-anchor="middle" fill="`#444444`">BUILD TIME (before visitors)</text>  
<text x="475" y="44" text-anchor="middle" fill="`#444444`">REQUEST TIME (one visitor) →</text>  
<line x1="230" y1="34" x2="230" y2="290" stroke="`#111111`" stroke-width="2" stroke-dasharray="5 4" />  
<text x="12" y="92" font-size="14" font-weight="bold" fill="`#111111`">CSR</text>  
<text x="12" y="167" font-size="14" font-weight="bold" fill="`#111111`">SSR</text>  
<text x="12" y="242" font-size="14" font-weight="bold" fill="`#111111`">Static</text>  
<rect x="234" y="70" width="60" height="34" rx="4" fill="`#ffffff`" stroke="`#333333`" />  
<text x="264" y="91" text-anchor="middle" fill="`#111111`">send file</text>  
<rect x="296" y="70" width="264" height="34" rx="4" fill="`#d9d9d9`" stroke="`#333333`" />  
<text x="428" y="91" text-anchor="middle" fill="`#111111`">blank box, waiting for JS</text>  
<rect x="562" y="70" width="146" height="34" rx="4" fill="`#b7e4b0`" stroke="`#333333`" />  
<text x="635" y="91" text-anchor="middle" fill="`#111111`">interactive</text>  
<rect x="234" y="145" width="100" height="34" rx="4" fill="`#cfe0ff`" stroke="`#333333`" />  
<text x="284" y="166" text-anchor="middle" fill="`#111111`">make HTML</text>  
<rect x="336" y="145" width="256" height="34" rx="4" fill="`#ffe2a8`" stroke="`#333333`" />  
<text x="464" y="166" text-anchor="middle" fill="`#111111`">visible, buttons dead</text>  
<rect x="594" y="145" width="114" height="34" rx="4" fill="`#b7e4b0`" stroke="`#333333`" />  
<text x="651" y="166" text-anchor="middle" fill="`#111111`">interactive</text>  
<rect x="96" y="220" width="110" height="34" rx="4" fill="`#cfe0ff`" stroke="`#333333`" />  
<text x="151" y="241" text-anchor="middle" fill="`#111111`">make HTML</text>  
<path d="M206 237 H232" stroke="`#333333`" stroke-width="1.5" fill="none" />  
<rect x="234" y="220" width="60" height="34" rx="4" fill="`#ffffff`" stroke="`#333333`" />  
<text x="264" y="241" text-anchor="middle" fill="`#111111`">send file</text>  
<rect x="296" y="220" width="264" height="34" rx="4" fill="`#ffe2a8`" stroke="`#333333`" />  
<text x="428" y="241" text-anchor="middle" fill="`#111111`">visible, buttons dead</text>  
<rect x="562" y="220" width="146" height="34" rx="4" fill="`#b7e4b0`" stroke="`#333333`" />  
<text x="635" y="241" text-anchor="middle" fill="`#111111`">interactive</text>  
<text x="296" y="118" fill="`#333333`">▲ empty HTML arrives</text>  
<text x="336" y="193" fill="`#333333`">▲ full HTML arrives</text>  
<text x="296" y="268" fill="`#333333`">▲ full HTML arrives</text>  
<text x="562" y="118" fill="`#333333`">▲ JS has run</text>  
<text x="594" y="193" fill="`#333333`">▲ hydrated</text>  
<text x="562" y="268" fill="`#333333`">▲ hydrated</text>  
<text x="12" y="312" fill="`#333333`">Dashed line = the visitor asks for the page. Widths are illustrative, not measured.</text>  
<text x="12" y="332" fill="`#333333`">All three still have to download and run JavaScript before React handlers work.</text>  
</svg>

#### Abstract: the rule

Ask two questions of any page: **where** is the content first turned into HTML or screen elements, and **when**?

| Strategy | Content first rendered | When | First HTML response contains |
| --- | --- | --- | --- |
| **CSR** (client-side rendering) | In the browser | After the JavaScript runs | An empty container |
| **SSR** (server-side rendering) | On the server | **Request time**: each time someone asks | The content |
| **Static rendering** (also called prerendering) | On the machine running the build | **Build time**: once, in advance | The content |

SSR and static rendering both produce **server-rendered HTML**: the content is in the text that arrives. CSR produces **client-rendered** content: the browser creates it with JavaScript.

### First-Principles Mechanism & Misconceptions

#### Why server-rendered buttons start out dead

HTML is text. Your handler `() => setLikes(likes + 1)` is a closure, a live function that remembers variables, and `renderToString` does not put it in that text. Look at the response again: `<button>Likes: 0</button>` has no trace of `onClick`.

**Hydration** is how the browser gets the behavior back. `hydrateRoot` runs your component again in the browser, matches the elements it returns against the page elements already there, and connects your event handlers to them. It reuses what is on screen instead of creating it again.

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Server
    B->>S: GET /ssr
    S->>S: renderToString calls LikeButton
    S-->>B: HTML with the button
    Note over B: Visible, not yet interactive
    B->>S: GET /client.js
    S-->>B: JavaScript bundle
    B->>B: hydrateRoot calls LikeButton again
    Note over B: Handlers connected, now interactive
```

So your component ran **twice, on two different computers**. That leads to the central rule. React expects the rendered content to be identical with the server-rendered content:

$$
\text{server's render} = \text{browser's first render}
$$

A difference is called a **hydration mismatch**. Clocks, random numbers, and browser-only objects such as `window` are typical causes, because the two computers get different answers.

#### Misconception 1: "Server-rendered pages need no JavaScript to be interactive"

**Predict:** You delete the `\<script\>` tag from the `/ssr` page. Does the Like button still count?

**Refute:** No. The button appears and can be pressed, but the number never changes.

**Repair:** Server rendering gets content **visible** early. Hydration makes React handlers **work**. One boundary: features built into the browser, such as following a link or submitting a form (ch00.it10), work without your JavaScript.

#### Misconception 2: "SSR and prerendering are the same thing"

**Predict:** A shop's price changes at noon. You do not rebuild. What do `/ssr` and `/static` show at 1 p.m., if both read that price while rendering?

**Refute:** `/ssr` shows the new price because it renders for each request. `/static` shows the old one because its HTML is a saved file. Your frozen "HTML made at" line is the same effect.

**Repair:** Both put content in the HTML. They differ in **when the component ran**, and so in which data it could see. At build time there is no visitor yet, so static HTML cannot depend on who is asking.

#### Boundaries of the model

- **Only the first render must match.** After hydration, clicking changes the page from what the server sent. That is normal.
- **The "HTML made at" line causes no mismatch** because it is outside `#root`, so React never hydrates it.
- **CSR is about where content is rendered.** Its empty HTML file could itself be prepared at build time.
- **A static file is the same for every visitor.** Never build one person's private data into it.
- **`client.js` can be downloaded by anyone.** In this setup it contains your component code, so never put passwords or secret keys there.
- **Frameworks automate these steps.** Next.js prerenders pages at build time by default and handles hydration for you. It can also mix strategies within one page, which later units cover.

### Worked Example: fixing a clock mismatch

Temporarily replace the component in `LikeButton.tsx` with this, keeping the name so the other files still work:

```tsx
export function LikeButton() {
  return <p>{`Time: ${new Date().toISOString()}`}</p>;
}
```

Stop the server with Ctrl+C, rerun the four commands, open `/ssr`, and open the browser's developer console (usually F12). The error begins: `Hydration failed because the server rendered text didn't match the client.`

**Step 1: find the input that differs.** `new Date()` reads the clock. The server reads it at one moment and the browser reads it later.

**Step 2: see what React does.** For mismatched text like this, React throws away the server's version of that part and renders it again in the browser. The page may look fine, but you paid for server rendering and then discarded it.

**Step 3: make both first renders return the same thing, then add the browser's value afterwards.**

```tsx
import { useEffect, useState } from "react";

export function LikeButton() {
  const [now, setNow] = useState<string | null>(null);

  useEffect(() => {
    setNow(new Date().toISOString());
  }, []);

  return <p>{now === null ? "Time: loading" : `Time: ${now}`}</p>;
}
```

| Order | Where | `now` | Output |
| --- | --- | --- | --- |
| 1. `renderToString` | Server | `null` | `Time: loading` |
| 2. First render during hydration | Browser | `null` | `Time: loading`, a match |
| 3. Effect runs | Browser | Update queued |  |
| 4. Re-render | Browser | A time string | `Time: 2026-…` |

**Why it works:** `renderToString` never runs effects, and in the browser the effect runs after hydration has committed. The clock is therefore read only once the match has already succeeded.

This does not contradict "derive instead of syncing". The browser's clock is outside React, and the server's render cannot supply its value.

**The cost:** visitors briefly see the placeholder.

### Faded Example

This component mismatches. Fill in the four blanks.

```tsx
// Broken
export function LikeButton() {
  const width = typeof window === "undefined" ? 0 : window.innerWidth;
  return <p>{`Width: ${width}`}</p>;
}
```

```tsx
// Repair
export function LikeButton() {
  const [width, setWidth] = useState<number | null>(/* 1 */);
  useEffect(() => { /* 2 */ }, /* 3 */);
  return <p>{width === null ? /* 4 */ : `Width: ${width}`}</p>;
}
```

> [!question] Faded Step  
> Why does the broken version mismatch, and what goes in blanks 1 to 4?

> [!check]- Answer & Why  
> The server has no `window`, so it renders `Width: 0`. The browser has one and renders its real width.
>
> 1. `null`: both first renders start from the same value.
> 2. `setWidth(window.innerWidth);`: effects run only in the browser here, so `window` exists.
> 3. `[]`: read it once after mounting. Following later window resizes would also need an event listener and cleanup.
> 4. A fixed placeholder such as `"Width: measuring"`.
>
> A `typeof window` check prevents a crash on the server. It does **not** prevent a mismatch, because it deliberately sends the two computers down different branches.

### Contrasting Cases

| Page | Good fit | Deciding reason |
| --- | --- | --- |
| Help article, changes when you redeploy | Static | Same for everyone, and can be made in advance |
| Account balance | SSR | Depends on who is asking and must be current |
| Photo cropper reading a file on the visitor's device | CSR | The input exists only in the browser |
| Product description with an "Add to cart" button | Static, then hydrate | Content is shared, and the button needs behavior |

A per-person SSR response also must not be saved and handed to a different person.

**Non-examples**, which look similar but are not what they seem:

| Situation | Why it is not that thing |
| --- | --- |
| A server sends JSON, then the browser builds the list | A server is involved, but this is **CSR**: no content HTML was rendered there |
| `createRoot` fills an empty `<div>` | Not hydration: there is no existing content to reuse |
| The count reads 1 while the server sent 0, after a click | Not a mismatch: the first renders agreed |

#### A quieter kind of mismatch

```tsx
<p className={typeof window === "undefined" ? "light" : "dark"}>Hello</p>
```

With a mismatched **attribute** like this one, the development build logs a warning and **leaves the server's value in place**. The page stays `light`.

React offers `suppressHydrationWarning` for differences you truly cannot avoid. It only applies one level deep, and React will not patch mismatched text content on that element. It hides the report without making the two renders agree.

### Exit Check (Unassisted Production)

Close the material above before answering.

> [!question] 1. Mechanism recall  
> On paper, draw the timeline for CSR, SSR, and static rendering. Mark the request, when the HTML is made, when content is visible, when JavaScript arrives, and when the page is interactive. Then say in one sentence what hydration does.

> [!check]- Answer & Why
>
> - **CSR:** request → empty HTML → JavaScript → content appears and becomes interactive at about the same time.
> - **SSR:** request → server renders → full HTML, visible → JavaScript → hydrated, interactive.
> - **Static:** build renders HTML → later, request → saved HTML, visible → JavaScript → hydrated, interactive.
>
> Hydration runs the components in the browser, matches the result to the existing page elements, and connects the handlers. If your SSR and static lines differ anywhere other than when the HTML is made (and the server work that follows from it), check why.

> [!question] 2. Discrimination  
> Classify each one. (a) A file written during the build is sent unchanged to all visitors. (b) A server calls `renderToString` inside its request handler. (c) A page shows a spinner, fetches JSON, then draws a table with React in an initially empty container. (d) A visitor types in a hydrated input, so the page now differs from the server's HTML. Is (d) a mismatch?

> [!check]- Answer & Why  
> (a) Static: rendering happened at build time. (b) SSR: rendering happens per request. (c) CSR: the browser creates the content, wherever the data came from. (d) No. A mismatch is a disagreement between the server's render and the browser's **first** render. Later changes are ordinary state updates.

> [!question] 3. Novel transfer (write the code)  
> A server-rendered component should say `Welcome back` if `localStorage.getItem("visited")` returns a value, and `Welcome` otherwise. (`localStorage` is a small store kept by the browser.) Write it so it hydrates cleanly. State what the server's HTML contains, and name one drawback.

> [!check]- Answer & Why
>
> 
>
```tsx
import { useEffect, useState } from "react";

export function Greeting() {
  const [visited, setVisited] = useState(false);

  useEffect(() => {
    setVisited(localStorage.getItem("visited") !== null);
  }, []);

  return <h1>{visited ? "Welcome back" : "Welcome"}</h1>;
}
```
>
> The server's HTML says `Welcome`. The server cannot read this browser's storage, so the first browser render must also assume `false`. Reading storage during render, even behind a `typeof window` check, would mismatch for returning visitors.
>
> Drawback: returning visitors may see `Welcome` flash before it changes. (Recording the visit would be a separate step.)

> [!question] 4. Spiral link: forms and the browser runtime  
> A server-rendered login form has an `onSubmit` that calls `event.preventDefault()`. It has no `method` or `action` attribute, and its password input has `name="password"`. A visitor presses Enter on a slow connection, **before hydration**. What happens, and why does it matter?

> [!check]- Answer & Why  
> Your handler is not connected yet, so `preventDefault` never runs and the browser performs its **default action**. With no `method`, that is a GET to the current URL, which puts `?password=...` in the address. It can then be recorded in browser history and server logs.
>
> Add `method="post"`, with a server that handles that request properly, or keep the submit button disabled until an effect marks the page as ready. Server-rendered markup must be safe to use before JavaScript arrives.

### Retention Anchors

**Primitives**

- **Server-rendered:** content is already in the HTML. **Client-rendered:** JavaScript creates it in the browser.
- **Build time:** once, before visitors. **Request time:** when someone asks.
- **Hydration:** attach React's behavior to existing HTML.

**Cause and effect**

- Static = render at build → saved file → fast to send, can go stale.
- SSR = render per request → current and can be personal → server work each time.
- CSR = empty container → JavaScript → content.
- Different first renders → hydration mismatch.
- Browser-only value → same placeholder on both sides → read it in an effect.

**Refuted**

- ✗ "Visible means interactive."
- ✗ "SSR and static rendering are the same."
- ✗ "A `typeof window` check fixes hydration."

Sources: [React: hydrateRoot](https://react.dev/reference/react-dom/client/hydrateRoot?ref=code-frontend) · [Next.js: production checklist](https://nextjs.org/docs/app/guides/production-checklist) · [Next.js 16.5.3: hydration error](https://app.unpkg.com/next@16.5.3/files/dist/docs/messages/react-hydration-error.md)
