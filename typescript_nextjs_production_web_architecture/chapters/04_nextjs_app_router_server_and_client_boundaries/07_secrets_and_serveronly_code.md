## Secrets and Server-Only Code

### Advance Organizer

**Where you are:** Chapter 4, Unit 36. You can split a page into Server and Client Components, and you can inspect what the browser receives.

**What you need from earlier units:**

- **Tracing the Data Flow (ch04.it06):** a page reaches the browser as HTML, an RSC payload, and a JavaScript bundle.
- **Schema-First Contracts (ch02.it05):** you describe valid data once as a schema, then check real input against it.

**The problem:** your server needs private values, such as the password for a payment service. Anyone can read whatever you send to their browser. You need to keep those values out, and you need a way to **check** that you did.

| Term | Plain meaning |
| --- | --- |
| **Secret** | A value that gives power to whoever holds it, such as a password or API key (a password that programs use). |
| **Environment variable** | A named value given to a program from outside its code. Node.js code reads it as `process.env.NAME`. |
| **`.env.local`** | A text file of `NAME=value` lines that Next.js loads into `process.env`. Never share it or put it in a shared code repository. |
| **Build / start** | `next build` prepares the app. `next start` runs what was built. |
| **Canary** | A fake secret with unusual text, planted so you can search for it. |

> [!question] Entry Prediction  
> The page using this component is **prerendered** (its HTML is produced during the build).
>
> 
>
```text
# .env.local
API_KEY=CANARY_123
```
>
> 
>
```tsx
"use client";
export function Status() {
  return <p>{process.env.API_KEY ?? "missing"}</p>;
}
```
>
> Does `CANARY_123` reach the browser?  
> **A.** No, because the name has no `NEXT_PUBLIC_` prefix.  
> **B.** Yes, inside the JavaScript bundle.  
> **C.** Yes, inside the HTML, but not inside the bundle.

> [!check]- Answer & Why  
> **C.** Client Components also run on the server during prerendering. There, `process.env.API_KEY` holds the real value, so it is written into the HTML.  
> [nextjs](https://nextjs.org/docs/app/guides/data-security)  
> In the browser, the same code finds no `API_KEY` and renders `missing`. React then sees that the two results differ (a hydration mismatch). The secret has already been delivered.
>
> If you chose A, keep that reason in mind. This unit repairs it.

### Concrete-to-Abstract Model

#### A grounded case

A small shop has two values:

```text
# .env.local
PAYMENT_KEY=CANARY_pay_111
NEXT_PUBLIC_SHOP_NAME=CANARY_shop_222
```

- `PAYMENT_KEY` can charge money. Only the server should ever hold it.
- `NEXT_PUBLIC_SHOP_NAME` is printed on the page. Everyone is meant to see it.

**Concept 1: server variables vs `NEXT_PUBLIC_`.** A variable without the prefix is a *server variable*: Next.js does not copy it into browser JavaScript. With the prefix, the build replaces references to it in browser code with the actual value. This replacement is called **inlining**. [nextjs](https://nextjs.org/docs/pages/guides/environment-variables)

So this line in a Client Component:

```ts
const shop = process.env.NEXT_PUBLIC_SHOP_NAME;
```

becomes, in effect, this line in the bundle:

```ts
const shop = "CANARY_shop_222";
```

#### The routes to the browser

```mermaid
flowchart LR
  E[".env.local"] -->|"loaded into"| S["Server: process.env"]
  E -->|"build inlines NEXT_PUBLIC_ values<br/>into client code that names them"| J["JavaScript bundle"]
  S -->|"rendered as text"| H["HTML"]
  S -->|"passed as a prop to<br/>a Client Component"| H
  S -->|"passed as a prop to<br/>a Client Component"| R["RSC payload"]
  S -->|"used only inside server code"| K["Stays on the server"]
  J --> B["Browser"]
  H --> B
  R --> B
```

**Invariant (the rule that must always hold):** a secret stays secret only if it is absent from **everything** the server sends: bundle, HTML, and RSC payload.

The prefix controls only one route, the copy into the bundle. It does nothing about the other routes.

#### Where to search

| Place | What it holds | Sent to browsers? |
| --- | --- | --- |
| `.next/static/` | JavaScript bundle | Yes |
| `.next/server/app/` files ending `.html` | Prerendered HTML | Yes |
| `.next/server/app/` files ending `.rsc` | Prerendered RSC payload | Yes |
| Other JavaScript in `.next/server/` | Server code | No |
| Responses made at request time | Not saved as build files | Yes |

This folder layout is internal to Next.js and can change between versions. The results in this unit were checked on Next.js 16.5.3 in December 2026.

### Worked → Faded Practice + Misconception Repair

#### Worked example: build, plant, search

Use a throwaway Next.js app (`npx create-next-app@latest`, choosing TypeScript and App Router, without a `src/` folder). Keep the generated `app/layout.tsx`. Install the two packages:

```bash
npm install zod server-only
```

Create `.env.local` with the two canary lines shown above.

**Step 1: read configuration in one guarded file.**

```ts
// lib/env.ts
import "server-only";
import { z } from "zod";

const Env = z.object({
  PAYMENT_KEY: z.string().min(1),
});

const result = Env.safeParse(process.env);

if (!result.success) {
  const names = result.error.issues.map((issue) => issue.path.join("."));
  throw new Error(`Invalid server configuration: ${names.join(", ")}`);
}

export const env = result.data;
```

| Line | Why it is there |
| --- | --- |
| `import "server-only"` | **Concept 2: the import guard.** If browser-bound code imports this file, even through other files, the build fails. |
| `z.object(...)` | Environment variables come from outside your code, so they are untrusted input. TypeScript types cannot check them at run time. |
| `names` | The error says *which* variable is wrong without printing any value into your logs. |
| `export const env` | The rest of the server gets a checked, typed object: `env.PAYMENT_KEY` is a `string`, not `string | undefined`. [nextjs](https://nextjs.org/docs/app/guides/data-security) |

**Step 2: check when the server starts.**

```ts
// instrumentation.ts  (project root, next to package.json)
export async function register() {
  await import("./lib/env");
}
```

**Concept 3: validating configuration at startup.** Next.js calls `register` when a server instance starts. Importing `lib/env` runs the check before a customer's payment depends on it.

I started a test app with a required variable missing. The log showed the validation error and every request got status `500`, although the process stayed running and had first printed "Ready". So read the logs and request a page; "Ready" alone proves nothing.

**Step 3: use the secret on the server and send only a result.**

```tsx
// app/page.tsx  (Server Component)
import { env } from "../lib/env";
import { Banner } from "./banner";

export default function Page() {
  const paymentsReady = env.PAYMENT_KEY.startsWith("CANARY_");
  return <Banner paymentsReady={paymentsReady} />;
}
```

The key stays inside this function. Only `true` or `false` crosses to the client. The `startsWith` check is a stand-in for real payment work.

**Step 4: read the public value in the Client Component.**

```tsx
// app/banner.tsx
"use client";

export function Banner({ paymentsReady }: { paymentsReady: boolean }) {
  const shop = process.env.NEXT_PUBLIC_SHOP_NAME;
  return (
    <button onClick={() => alert(`Welcome to ${shop}`)}>
      {shop}: payments {paymentsReady ? "ready" : "off"}
    </button>
  );
}
```

Write the full name, `process.env.NEXT_PUBLIC_SHOP_NAME`, so the build can recognize and replace it.

**Step 5: predict, then search.**

> [!question] Predict before running  
> After `npm run build`, which of `CANARY_pay` and `CANARY_shop` appear in (a) `.next/static` and (b) the `.html` and `.rsc` files?

> [!check]- Answer & Why  
> `CANARY_pay` appears in **neither**. Server code read it, but never put it into any output.
>
> `CANARY_shop` appears in **both**: inlined into the bundle, and rendered as text into the HTML.

Run the search. `grep -r` looks through every file in a folder for some text, and `-l` prints only the names of matching files.

```bash
npm run build
grep -rl "CANARY_pay" .next/static
grep -rl "CANARY_pay" .next/server/app --include="*.html" --include="*.rsc"
grep -rl "CANARY_shop" .next/static
grep -rl "CANARY_shop" .next/server/app --include="*.html" --include="*.rsc"
```

The first two print nothing. The last two print file names. Always search for the public canary too: it proves your search can find something, so an empty result means more.

In Windows PowerShell, use this form and change the search text as needed:

```powershell
Get-ChildItem -Recurse .next\static, .next\server\app -File | Select-String -List "CANARY" | Select-Object Path
```

**Step 6: change the public value without rebuilding.** Edit the shop name to `NEWNAME`, run `npm run start`, and reload. You still see `CANARY_shop_222`, because the old text was written into the built files. Run `npm run build` again to change it.

#### Faded practice

> [!question] Fill the two blanks, then predict  
> A button needs a price quote that the server makes using the payment key.
>
> 
>
```ts
// lib/quote.ts
______  // (1) make any browser-bound import of this file fail the build
import { env } from "./env";

export function makeQuote(amount: number): string {
  // Stand-in for signing the quote with the key
  return env.PAYMENT_KEY ? `quote-for-${amount}` : "unavailable";
}
```
>
> 
>
```tsx
// app/quote-button.tsx
"use client";
export function QuoteButton({ quote }: { quote: string }) {
  return <button onClick={() => alert(quote)}>Show quote</button>;
}
```
>
> 
>
```tsx
// app/page.tsx
import { makeQuote } from "../lib/quote";
import { QuoteButton } from "./quote-button";

export default function Page() {
  return <QuoteButton ______ />;  // (2) quote for 500
}
```
>
> **(3)** Where will `CANARY_pay` and `quote-for-500` be found?  
> **(4)** If you also passed `secret={env.PAYMENT_KEY}` (and added that prop to the button's type), would `server-only` stop the build?

> [!check]- Answer & Why  
> **(1)** `import "server-only";` The guard goes on the module that must never enter the browser's chain of imports.
>
> **(2)** `quote={makeQuote(500)}` The server calls the function and sends the finished string.
>
> **(3)** `CANARY_pay` is in no browser-bound output. `quote-for-500` is in the prerendered HTML and RSC payload because it is a prop to a Client Component. The button does not show it on screen, but it is still delivered. It is not in the JavaScript bundle.
>
> **(4)** **No.** `server-only` checks **imports**, not **values**. `page.tsx` is a Server Component, so its import is legal, and a string is a serializable prop. The key would be sent in the HTML and RSC payload.

#### Misconception repair

**Misconception 1: "A variable in a `.env` file is secret, whatever its name."**

The file is only where the value is stored. The **name** and the **way your code uses it** decide where it travels.

| Code | Bundle | HTML of a prerendered page |
| --- | --- | --- |
| Client Component names `NEXT_PUBLIC_X` and renders it | Contains value | Contains value |
| Client Component renders plain `X` | No value | **Contains value** |
| Server Component passes plain `X` as a prop to a Client Component | No value | **Contains value** |
| Server Component only tests whether `X` exists | No value | No value |

A `NEXT_PUBLIC_` value that no client code names may not appear in today's build. Still treat it as public, since one new line of code can publish it.

**Misconception 2: "A module is server-only because of the folder it sits in."**

Test it. Create this file:

```ts
// server/keys.ts
export const region = "CANARY_folder_333";
```

In `banner.tsx`, add `import { region } from "../server/keys";` and render `{region}` inside the button. The build **succeeds**, and the canary is in `.next/static`. A folder named `server` is just a name.

Now add `import "server-only";` as the first line of `keys.ts` and build again. The build fails with a message that includes:

```text
'server-only' cannot be imported from a Client Component module
```

This follows the module graph from the `'use client'` unit. What matters is **who imports the file**, not where it lives. Undo the test edits afterwards.

#### Boundary conditions

| Situation | What changes |
| --- | --- |
| A page is produced at request time | A search of the build files can come up clean while the live response leaks. Search the response in the browser's Network tab, for both the first load and client navigation. |
| A prerendered page displays a server value | The value is frozen into HTML at build time, so changing it also needs a rebuild. |
| A prerendered page imports `lib/env` | `next build` runs the check too, so the build environment needs those variables. |
| Your search finds nothing | This is evidence, not proof. It misses altered text (such as a reversed or encoded key) and responses you never requested. |
| A plain Node script or `node:test` imports a `server-only` file | The installed package throws an error. Keep logic you want to test this way in a file that needs no secrets and no guard. |
| A real secret has already been sent to browsers | Removing the code is not enough. Get a new key from the provider and cancel the old one (**rotate** it). |

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A teammate finds `NEXT_PUBLIC_REPORT_TOKEN` in the bundle. They rename it to `REPORT_TOKEN`, leave the Client Component rendering it, rebuild the prerendered page, and report that it is fixed.
>
> Explain what now happens in the bundle, in the HTML, and in the browser. Then give the full repair.

> [!check]- Answer & Why
>
> - **Bundle:** the value is gone, because only prefixed names are inlined.
> - **HTML:** the value is still there. The Client Component runs on the server during prerendering and reads the real variable.
> - **Browser:** the code finds no value, so its render does not match the HTML.
>
> **Repair:** stop reading the token in client code. Use it only in server code, send the client only the result, and add `server-only` to the module that reads it. Rotate the token, because it was already public. Rebuild, then search both the bundle and the HTML and RSC files.
>
> The rename removed one route to the browser and left another open.

> [!question] 2. Build it unaided  
> Close the examples. In a fresh app, build a weather card:
>
> - `WEATHER_KEY` (secret) and `WEATHER_URL` (server setting, an `https` address).
> - `NEXT_PUBLIC_DEFAULT_CITY`, shown on the card.
> - A button that switches between Celsius and Fahrenheit. Use a fixed temperature of 31 °C; no real weather service is needed.
> - Missing or malformed server settings must be reported by name when the server starts.
>
> Plant three canaries. Write down your predicted search results **before** building. Then verify, and break one setting on purpose.

> [!check]- Answer & Why
>
> 
>
```text
# .env.local
WEATHER_KEY=CANARY_key
WEATHER_URL=https://CANARY_url.example.test
NEXT_PUBLIC_DEFAULT_CITY=CANARY_city
```
>
> 
>
```ts
// lib/env.ts
import "server-only";
import { z } from "zod";

const Env = z.object({
  WEATHER_KEY: z.string().min(1),
  WEATHER_URL: z.url({ protocol: /^https$/ }),
});

const result = Env.safeParse(process.env);
if (!result.success) {
  const names = result.error.issues.map((i) => i.path.join("."));
  throw new Error(`Invalid server configuration: ${names.join(", ")}`);
}
export const env = result.data;
```
>
> 
>
```ts
// instrumentation.ts
export async function register() {
  await import("./lib/env");
}
```
>
> 
>
```tsx
// app/page.tsx
import { env } from "../lib/env";
import { Weather } from "./weather";

export default function Page() {
  const serviceReady = env.WEATHER_KEY.length > 0;
  return <Weather celsius={31} serviceReady={serviceReady} />;
}
```
>
> 
>
```tsx
// app/weather.tsx
"use client";
import { useState } from "react";

type Props = { celsius: number; serviceReady: boolean };

export function Weather({ celsius, serviceReady }: Props) {
  const [useF, setUseF] = useState(false);
  const city = process.env.NEXT_PUBLIC_DEFAULT_CITY ?? "unknown city";
  const degrees = useF ? (celsius * 9) / 5 + 32 : celsius;

  return (
    <section>
      <h1>{city}</h1>
      <p>{degrees} {useF ? "°F" : "°C"}</p>
      <p>{serviceReady ? "Service configured" : "Service off"}</p>
      <button onClick={() => setUseF(!useF)}>Switch units</button>
    </section>
  );
}
```
>
> **Expected search results:** `CANARY_key` and `CANARY_url` are in neither the bundle nor the HTML/RSC files. `CANARY_city` is in the bundle and the HTML.
>
> **Break test:** delete `WEATHER_KEY` and build. The build fails and names `WEATHER_KEY`, because this prerendered page imports `lib/env`.
>
> **Why this shape works:** the secret is read only behind the guard, only a boolean crosses to the client, and the interactive state lives in the Client Component.
>
> **You pass** if your predictions matched, or you can explain each mismatch by naming the route the value took.

### Retention Anchors

**Core primitives**

- **Server variable:** not copied into browser JavaScript, but your code can still send it.
- **`NEXT_PUBLIC_`:** public, and inlined at build time into client code that names it.
- **`import "server-only"`:** fails the build when the file enters browser-bound imports.
- **Startup validation:** parse `process.env` with a schema and report bad names early.

**Causal edges**

- Prefix plus a reference in client code → value in bundle → rebuild needed to change it.
- Secret rendered or passed as a client prop → value in HTML or RSC payload.
- Browser-bound import of a guarded file → failed build.

**Boundary conditions**

- A folder name protects nothing.
- `server-only` guards imports, not values.
- A clean build search does not cover request-time responses.

**One habit:** plant, predict, build, search.
