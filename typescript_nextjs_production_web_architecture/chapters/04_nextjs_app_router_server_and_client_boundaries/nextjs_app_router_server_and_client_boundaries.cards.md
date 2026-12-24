---
deck: Learning::typescript_nextjs_production_web_architecture
tags: [weave, ch04]
status: draft
---

Q: [Ch04 / Rendering Strategies] What separates static rendering from SSR, given that both send ready-made HTML?
A: When the HTML is produced: static renders at build time, SSR renders for each request.
Extra: Build-time output is fast to serve but can go stale; request-time output can be current and personal but costs server work each time.

---

Q: [Ch04 / Hydration] A server-rendered button is visible but ignores clicks for a moment. Why?
A: Its HTML has been painted, but React has not yet hydrated it.
Extra: Hydration attaches React's behavior to existing HTML, so visible does not imply interactive.

---

Q: [Ch04 / Hydration] Why can `typeof window === "undefined" ? "light" : localStorage.theme` in render cause a hydration mismatch?
A: The server takes one branch and the browser's first render takes the other.
Extra: The check prevents a server crash but does not make the two first renders agree.

---

Q: [Ch04 / Hydration] A component must show a theme stored in `localStorage`. How do you avoid a mismatch?
A: Render the same placeholder on server and client, then read storage in an effect and update state.
Extra: Effects do not run during the server render, so the browser-only value arrives after the matching first render.

---

Q: [Ch04 / Routing] `app/reports/chart.tsx` exists, but `/reports` returns not found. What is missing?
A: A `page.tsx` in `app/reports/` (or a `route` file if the URL should return a non-page response).
Extra: Folders build the path; only `page` and `route` files open it.

---

Q: [Ch04 / Layouts] Two screens need the same sidebar to persist between them. Where does the `layout.tsx` go?
A: In their closest common folder.
Extra: A layout wraps everything below it through `children`, so placing it higher also wraps unrelated routes.

---

Q: [Ch04 / Layouts] `app/teams/[teamId]/layout.tsx` persists from `/teams/1/members` to `/teams/1/files`. Why not to `/teams/2/files` through `Link`?
A: The layout's filled-in path changes from `/teams/1` to `/teams/2`.
Extra: Persistence follows the concrete path, not only the folder pattern.

---

Q: [Ch04 / Params] Why can't `app/shop/layout.tsx` read `itemId` from `app/shop/[itemId]/page.tsx` through `params`?
A: A file receives slot values only from its own folder and the folders above it.
Extra: `[itemId]` is below the layout.

---

Q: [Ch04 / Params] `params.id` is typed as `string`, but the URL is `/documents/does-not-exist`. What must the page still do?
A: Look up the record and call `notFound()` if there is none.
Extra: A type describes shape, not whether the string identifies anything.

---

Q: [Ch04 / Server Components] Why can't a Server Component use `useState` or `onClick`?
A: Its component code is never sent to the browser, where state and event handling would have to run.
Extra: Move the interactive part into a Client Component.

---

Q: [Ch04 / Server Components] A Server Component ships no component JavaScript. Does that mean its page ships no JavaScript?
A: No.
Extra: The claim covers that component's code, not the framework runtime or Client Components on the page.

---

Q: [Ch04 / Server Components] A page queries data, reads nothing request-specific, and runs without Cache Components. Why might users see old values?
A: The page may have been rendered at build time and saved.
Extra: Querying inside a Server Component does not by itself mean querying on every request.

---

Q: [Ch04 / Waterfalls] Two independent queries are awaited one after the other. How should they be restructured?
A: Start both before awaiting either, for example with `Promise.all`.
Extra: Total wait then approaches the slower query instead of the sum of both.

---

Q: [Ch04 / Waterfalls] Query B needs an ID returned by query A. Why won't `Promise.all` remove the wait?
A: B cannot start until A has produced the ID.
Extra: A real dependency chain adds its delays.

---

Q: [Ch04 / Waterfalls] A parent awaits its own query before returning a child that fetches independent data. Why is this a waterfall?
A: The child cannot start its query until the parent returns it.
Extra: Waterfalls can come from component structure, not only from consecutive lines.

---

Q: [Ch04 / Suspense] Does wrapping a slow component in `<Suspense>` shorten its query?
A: No. It lets content outside the boundary paint earlier.
Extra: The boundary changes when users see things, not how long the work takes.

---

Q: [Ch04 / Suspense] A layout awaits slow data, and `loading.tsx` in the same folder never covers that wait. Why?
A: `loading.tsx` wraps the page, not the layout in its own folder.
Extra: Move the await into a child inside `<Suspense>`, or place a boundary above the layout.

---

Q: [Ch04 / Streaming] Why can `notFound()` fail to produce a 404 status during a streamed response?
A: The status code and headers are fixed once the first chunk is sent.
Extra: The not-found UI can still appear while the status remains 200.

---

Q: [Ch04 / Client Boundary] A file without `'use client'` is imported by a Client Component. Is it server code there?
A: No. It joins the client bundle.
Extra: The importer decides; a missing directive does not guarantee a Server Component.

---

Q: [Ch04 / Client Boundary] How can a Client Component wrapper display server-rendered content without importing the Server Component?
A: A server-side parent passes it in as `children`.
Extra: Imports determine the module boundary; visual nesting does not.

---

Q: [Ch04 / Client Boundary] Why can reading `window` during render break a Client Component on the server?
A: Client Components also run on the server to produce initial HTML, where `window` does not exist.
Extra: `'use client'` does not mean browser-only.

---

Q: [Ch04 / Client Boundary] Why place `'use client'` on small leaf components instead of a whole page?
A: Less code enters the browser bundle, and data loading can remain on the server.
Extra: Everything a client file imports comes across the boundary with it.

---

Q: [Ch04 / Serializable Props] Why can't a Server Component pass an ordinary callback to a Client Component?
A: An ordinary function cannot be serialized and rebuilt in the browser.
Extra: Server Functions marked with `'use server'` are the exception because React passes a reference.

---

Q: [Ch04 / Data Exposure] A prop is typed `Pick<User, "name">`, but the full `user` object is passed. What reaches the browser?
A: The full object, including its extra fields.
Extra: Types do not strip data; construct a smaller value such as `{ name: user.name }`.

---

Q: [Ch04 / Data Exposure] A client table hides the `salary` column for non-admins but receives it in every row. Is salary protected?
A: No. The browser already has it.
Extra: Filter on the server before passing props.

---

Q: [Ch04 / Leak Tracing] Expanding a panel triggers no network request. Why doesn't this show its data was absent from the browser?
A: The data may already have arrived in the HTML, RSC payload, or JavaScript bundle.
Extra: Recording must begin before the first load.

---

Q: [Ch04 / Leak Tracing] Why check for leaked marker values in a production build instead of development mode?
A: Development output differs from what production actually serves.
Extra: Search documents, RSC payloads, and chunks after using every control.

---

Q: [Ch04 / Secrets] You change a `NEXT_PUBLIC_` value on the host, but the browser still shows the old one. Why?
A: The value was inlined into the client bundle at build time.
Extra: Client code that names the variable needs a rebuild to get the new value.

---

Q: [Ch04 / Secrets] A variable lacks `NEXT_PUBLIC_`. How can it still reach a user?
A: Server code can render it, return it, or pass it as a client prop.
Extra: The missing prefix stops automatic bundle inlining, not explicit transmission.

---

Q: [Ch04 / Server-Only] What does `import "server-only"` protect against, and what does it leave possible?
A: It blocks browser-bound imports but not sending a value obtained on the server.
Extra: A Server Component can legally import a secret and then leak it as a prop.

---

Q: [Ch04 / Secrets] A marker secret is absent from all build output. Why is the leak test still incomplete?
A: It can appear in responses generated at request time.
Extra: Inspect live production responses as well as build artifacts.

---

Q: [Ch04 / Configuration] Why validate `process.env` with a schema at startup?
A: Missing or malformed names are reported early, before a later request depends on them.
Extra: Validation checks configuration shape; it does not keep values secret.

---

Q: [Ch04 / Expected Outcomes] A form submission is rejected because the title is already taken. Return or throw?
A: Return a value that the form can render.
Extra: Nameable outcomes get designed UI; `throw` is for conditions that should not happen.

---

Q: [Ch04 / Error Boundaries] Why doesn't a segment's `error.tsx` catch an error thrown by that segment's `layout.tsx`?
A: The boundary sits inside the layout.
Extra: Handle it with a boundary higher up; the root layout requires `global-error.tsx`.

---

Q: [Ch04 / Error Boundaries] An ordinary `onClick` handler's request fails. Why handle it locally instead of relying on `error.tsx`?
A: Error boundaries do not catch ordinary event-handler errors.
Extra: Catch the failure where it happens and set state.

---

Q: [Ch04 / Error Exposure] In production, why does a thrown server error show a generic message and digest instead of its original text?
A: The original message is withheld to avoid exposing server details to the browser.
Extra: Use the digest to match server logs; text you explicitly return or render is not redacted.

---

Q: [Ch04 / Cache Components] With Cache Components enabled, an uncached query sits outside any Suspense boundary. What should you expect by default?
A: Next.js flags it.
Extra: Put the wait behind `<Suspense>` or cache the data when reuse is acceptable.
