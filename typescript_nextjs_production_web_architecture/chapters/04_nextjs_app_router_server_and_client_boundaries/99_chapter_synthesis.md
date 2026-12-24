## Chapter 4 Synthesis: Next.js App Router: Server and Client Boundaries

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    REQ["URL requested"] --> ROUTE["File-system routing picks layouts, page, params"]
    ROUTE --> WHEN{"When is it rendered?"}
    WHEN -->|"build time"| STATIC["Static: saved output, can go stale"]
    WHEN -->|"request time"| DYN["Per request: current, costs server work"]
    STATIC --> SC["Server Components read data"]
    DYN --> SC

    SC --> WAIT{"Slow await?"}
    WAIT -->|"independent work"| PAR["Start together: less total time"]
    WAIT -->|"boundary above it"| SUS["Suspense: earlier paint, same query time"]

    SC --> OUT{"Outcome?"}
    OUT -->|"expected"| VAL["Return a value"]
    OUT -->|"missing"| NF["notFound"]
    OUT -->|"unexpected"| ERR["throw to error boundary"]

    SC --> BOUND["'use client' boundary"]
    BOUND -->|"serializable props"| SENT["Readable by the user"]
    SC -->|"rendered values"| SENT
    BOUND -->|"imported modules"| BUNDLE["Browser JavaScript bundle"]
    GUARD["server-only"] -.->|"fails build on browser import"| BUNDLE

    SENT --> HTML["HTML: visible first"]
    SENT --> RSC["RSC payload"]
    HTML --> HYD["Hydration: interactive"]
    RSC --> HYD
    BUNDLE --> HYD
    HYD -->|"first renders differ"| MIS["Hydration mismatch"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure if confused |
| --- | --- | --- | --- |
| **Static** vs **SSR** | Everyone can get the same saved output | Output must be current or personal | Stale data, or needless server work |
| **Server-rendered HTML** vs **Server Component** | You mean *where the initial HTML came from* | You mean *code that runs only on the server* | Assuming a Client Component never runs on the server |
| **Server** vs **Client Component** | Reading data or secrets | Using state, effects, handlers or browser APIs | Build or runtime errors, or extra JavaScript shipped |
| **Visible** vs **interactive** | HTML has arrived | React has hydrated it | Expecting a button to work before hydration |
| **`Promise.all`** vs **`<Suspense>`** | You want independent work to overlap | You want ready content shown sooner | A skeleton appears, but the waterfall remains |
| **`layout.tsx`** vs **`page.tsx`** | UI is shared and should persist | UI is the visitable screen itself | A missing URL, or duplicated shared UI |
| **Narrow type** vs **narrow object** | You want the compiler to limit what code reads | You want to limit what is sent | Extra fields reach the browser |
| **`server-only`** vs **`NEXT_PUBLIC_`** | A module must never enter browser code | A value is safe for everyone to read | A published secret, or a false sense of safety |
| **Return** vs **`notFound()`** vs **`throw`** | Return: an expected outcome you can describe | `notFound()`: the thing is absent. `throw`: something broke | A generic error screen for an ordinary situation |

### Interleaved Practice Set

> [!question] 1. The late skeleton  
> Both files are in `app/products/[id]/`, next to a `loading.tsx`. Cache Components is off.
>
> 
>
```tsx
// layout.tsx
export default async function ProductLayout({ children }: { children: React.ReactNode }) {
  const user = await getCurrentUser(); // 800 ms
  return (<><Header name={user.name} />{children}</>);
}

// page.tsx
export default async function Page({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const product = await getProduct(id); // 300 ms
  const reviews = await getReviews(id); // 600 ms
  return <ProductView product={product} reviews={reviews} />;
}
```
>
> Why is the skeleton late, and what else is slow?

> [!check]- Answer & Why
>
> - `loading.tsx` wraps the page, **not the layout in its own folder**. The layout's `await` is outside that boundary, so the skeleton waits for it.
> - The page has a waterfall: about 300 + 600 = 900 ms, although neither query needs the other's result.
>
> 
>
```tsx
// layout.tsx
export default function ProductLayout({ children }: { children: React.ReactNode }) {
  return (
    <>
      <Suspense fallback={<HeaderSkeleton />}>
        <UserHeader /> {/* awaits getCurrentUser itself */}
      </Suspense>
      {children}
    </>
  );
}

// page.tsx
const [product, reviews] = await Promise.all([getProduct(id), getReviews(id)]);
```
>
> The boundary improves **when something appears**. `Promise.all` cuts the page's data wait to about 600 ms.

> [!question] 2. The profile card
>
> 
>
```tsx
// page.tsx
const user = await getUser(); // { name, email, passwordHash, joinedAt }
return <ProfileCard user={user} format={(d: Date) => d.toDateString()} />;

// profile-card.tsx
"use client";
type Props = {
  user: Pick<User, "name" | "joinedAt">;
  format: (d: Date) => string;
};
export function ProfileCard({ user, format }: Props) {
  return <p>{user.name}, joined {format(user.joinedAt)}</p>;
}
```
>
> Find the error and the leak.

> [!check]- Answer & Why
>
> - **Error:** `format` is an ordinary function, which cannot be serialized across the boundary.
> - **Leak:** `Pick` removes nothing at runtime. The whole `user`, including `passwordHash`, is sent in the RSC payload.
> - **Hidden risk:** if you move the formatting into the client, server and browser time zones can produce different dates, causing a hydration mismatch.
>
> Format on the server and send only what is needed:
>
> 
>
```tsx
return <ProfileCard name={user.name} joined={user.joinedAt.toDateString()} />;
```
>
> Update `ProfileCard` to accept those two strings.

> [!question] 3. Frozen morning  
> This route is statically rendered. It was built at 9:00, and a visitor opens it at 15:00.
>
> 
>
```tsx
// page.tsx
export default async function Shop() {
  const stock = await countStock();
  return (<><p>{stock} in stock</p><Greeting /></>);
}

// greeting.tsx
"use client";
export function Greeting() {
  const hour = new Date().getHours();
  return <p>{hour < 12 ? "Good morning" : "Hello"}</p>;
}
```
>
> What goes wrong with each line of text?

> [!check]- Answer & Why
>
> - **Stock:** it is the count from build time, so it can be stale.
> - **Greeting:** the saved HTML says "Good morning", but the browser's first render says "Hello". This is a hydration mismatch.
>
> Render the stock per request:
>
> 
>
```tsx
import { connection } from "next/server";
// inside Shop, before reading the stock:
await connection();
```
>
> Give the greeting the same first render on both sides:
>
> 
>
```tsx
const [text, setText] = useState("Welcome");
useEffect(() => {
  setText(new Date().getHours() < 12 ? "Good morning" : "Hello");
}, []);
return <p>{text}</p>;
```
>
> Rendering per request alone would not fully fix the greeting, because server and visitor clocks can differ.

> [!question] 4. The coupon button  
> `lib/coupons.ts` begins with `import "server-only"`.
>
> 
>
```tsx
"use client";
import { findCoupon } from "@/lib/coupons";

export function Apply() {
  async function onClick() {
    const coupon = await findCoupon("SAVE10");
    if (!coupon) throw new Error("Invalid coupon");
  }
  return <button onClick={onClick}>Apply</button>;
}
```
>
> Name two design problems and repair them.

> [!check]- Answer & Why
>
> - A Client Component imports a guarded module, so **the build fails**. Keep the guard.
> - An invalid coupon is an **expected outcome**. Throwing it in a click handler also does not reach `error.tsx`.
>
> Put the lookup behind a route handler:
>
> 
>
```tsx
// app/api/coupons/[code]/route.ts
import { findCoupon } from "@/lib/coupons";

export async function GET(_req: Request, { params }: { params: Promise<{ code: string }> }) {
  const { code } = await params;
  const coupon = await findCoupon(code);
  return Response.json({ valid: Boolean(coupon) });
}
```
>
> Call it from the client and show the result through state:
>
> 
>
```tsx
const [message, setMessage] = useState("");

async function onClick() {
  try {
    const res = await fetch("/api/coupons/SAVE10");
    if (!res.ok) throw new Error("Request failed");
    const { valid }: { valid: boolean } = await res.json();
    setMessage(valid ? "Coupon is valid." : "That code is not valid.");
  } catch {
    setMessage("Something went wrong. Try again.");
  }
}
// render {message} beside the button
```

### Novel Transfer Challenge

> [!question] The animal shelter  
> Design `/pets/[petId]` with these requirements:
>
> 1. A pet record holds `name`, `photoUrls`, `adoptionDay` and private `staffNotes`.
> 2. Visitors can click through the photos.
> 3. A countdown shows the days until adoption day.
> 4. Vet records come from a slow service that is sometimes unavailable.
> 5. A removed pet must return a real **404 status**.
> 6. The pet record must be current, and staff notes must never reach the browser.
>
> Decide the component boundaries, waiting strategy, failure handling and leak test.

> [!check]- Answer & Why
>
> 
>
```tsx
// app/pets/[petId]/page.tsx (Server Component)
export default async function Page({ params }: { params: Promise<{ petId: string }> }) {
  const { petId } = await params;
  const pet = await getPet(petId);
  if (!pet) notFound();

  return (
    <>
      <h1>{pet.name}</h1>
      <Gallery photoUrls={pet.photoUrls} />
      <Countdown adoptionDay={pet.adoptionDay.toISOString()} />
      <Suspense fallback={<p>Loading vet records…</p>}>
        <VetRecords petId={pet.id} />
      </Suspense>
    </>
  );
}
```
>
> - **Boundaries:** `Gallery` and `Countdown` are Client Components. The page and `VetRecords` stay on the server. Only the needed fields cross over.
> - **Countdown:** render the same placeholder on server and browser, then calculate the days in an effect.
> - **404:** look up the pet and call `notFound()` before any streaming starts. Do not place a `loading.tsx` or other Suspense boundary above this lookup.
> - **Slow service:** wrap only `VetRecords`, so the rest of the page can appear first.
> - **Unavailable service:** treat it as an expected outcome and show "Records are temporarily unavailable." Let unrelated, unexpected errors throw.
> - **Freshness:** check that the production build renders this route per request.
> - **Leak test:** put a marker in `staffNotes`, build for production, record from the first load, use every control, and search the documents, payloads and chunks. The marker should never appear.

**Next Steps:** Rebuild the shelter page from memory, then run the leak test on it. Next, move on to having Postgres enforce rules on data as it is saved.
