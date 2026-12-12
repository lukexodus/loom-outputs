## Caching and conditional requests

### Advance Organizer

**Goal.** Given a response's headers and a timeline of later requests, decide for each request whether a cache may **reuse** the stored copy, must **revalidate** it (ask the origin whether it is still good), or must **refetch** it in full. You will also state exactly what a `304` saves and what it does not.

**Last unit, in one sentence.** Headers such as `Host`, `Accept`, `Content-Encoding`, and `Cookie` let a request say what it wants and what state it carries, and response headers describe the representation that came back.

**When this applies.** Use it when a page still shows old content after a deploy, when reloads feel slow, or when one user sees another user's data.

**Vocabulary, pre-trained:**

- A **cache** is a store of earlier responses, kept to answer later requests without repeating all the work.
- A **private cache** serves one user, such as your browser's cache. A **shared cache** sits between many users and the origin, such as a content delivery node or an office's caching intermediary.
- A stored response is **fresh** while its age is below its allowed lifetime and **stale** after. Stale means "ask before reusing," not "wrong."

> [!question] Entry Prediction  
> A server answers `GET /logo.png` with `Cache-Control: no-cache` and `ETag: "v7"`. Later the browser needs the logo again and the file has not changed.  
> (a) Did the browser store the logo at all?  
> (b) What body bytes cross the network on the second request?

> [!check]- Answer & Why  
> (a) **Yes, it stored it.** `no-cache` does *not* mean "do not store." It means "you may keep a copy, but check with the origin before every reuse." The directive that forbids storing is `no-store`.  
> (b) **Zero body bytes.** The browser sends `If-None-Match: "v7"`, the origin sees no change, and it replies `304 Not Modified`. That reply has no body, and the browser reuses its stored copy. Both common intuitions are wrong because they treat caching as all-or-nothing. There are three outcomes: reuse, revalidate, refetch.

### Conceptual Why + Worked Example

Every request costs a round trip (the time for a message to reach the origin and for the reply to return) plus the time to send the body. Recall from the delay unit that propagation delay depends on distance and does not shrink when the data is small. Transmission delay depends on size. Caching attacks these costs in two steps:

1. **Freshness** removes the whole request. If the origin said "this stays valid for 60 seconds," the cache can answer locally with no network time.
2. **Validation** removes only the body. When freshness runs out, the cache asks "has it changed?" If not, only a tiny reply travels back.

DNS caching followed the same idea. A TTL said "reuse this without asking until it runs out." HTTP adds a cheap second step after expiry, because asking "is it still good?" costs far less than re-sending a large body.

**The headers involved**

| Header | Direction | Meaning |
| --- | --- | --- |
| `Cache-Control: max-age=60` | response | Fresh for 60 seconds after it was received |
| `Cache-Control: no-cache` | response | May store; must revalidate before every reuse |
| `Cache-Control: no-store` | response | Do not keep a copy anywhere |
| `Cache-Control: private` | response | Only a private cache (one user's browser) may store it |
| `Cache-Control: public` | response | Shared caches may store it too |
| `ETag: "v7"` | response | An opaque label for this exact version, often built from a hash of the bytes |
| `If-None-Match: "v7"` | request | "Send the body only if the current label is *not* `"v7"`" |

**The decision, as a flow**

```mermaid
flowchart TD
  A["Request arrives"] --> B{"Stored copy under this cache key?"}
  B -- no --> F["Refetch: full request, full body"]
  B -- yes --> C{"Fresh? age below max-age and no no-cache"}
  C -- yes --> D["Reuse: zero network"]
  C -- no --> E{"Stored copy has an ETag?"}
  E -- no --> F
  E -- yes --> G["Revalidate: send If-None-Match"]
  G --> H{"Origin answer"}
  H -- "304" --> I["Reuse stored body, refresh stored headers and freshness clock"]
  H -- "200" --> J["Replace stored copy with the new body"]
```

**Worked example.** The setup is a browser's private cache, a round-trip time (RTT) of 80 ms, and a 20 Mbit/s link. The origin sent this first response at $t=0$:

```
HTTP/1.1 200 OK
Content-Type: image/png
Content-Length: 500000
Cache-Control: max-age=60
ETag: "v7"
```

The body's transmission time is size divided by rate:

$$
\frac{500{,}000 \times 8\ \text{bits}}{20{,}000{,}000\ \text{bit/s}} = \frac{4{,}000{,}000}{20{,}000{,}000} = 0.2\ \text{s} = 200\ \text{ms}
$$

| Time | Situation | Decision | Network cost | Why |
| --- | --- | --- | --- | --- |
| $t=0$ | First request | **Refetch** | $80 + 200 = 280$ ms | Nothing is stored yet. The browser saves the body, the `ETag`, and the receive time. |
| $t=30$ | Age 30 s < 60 s | **Reuse** | 0 ms, 0 bytes | The copy is fresh, so no request is sent. |
| $t=90$ | Age 90 s ≥ 60 s | **Revalidate** | about 80 ms | The copy is stale but has an `ETag`. The browser sends `If-None-Match: "v7"`. The origin's version is unchanged, so it answers `304` (headers only, a few hundred bytes). The browser reuses its stored body, and the freshness clock restarts. |
| $t=200$ | File replaced, now `"v8"` | **Revalidate, then refetch** | about 280 ms | The copy is stale, so the browser sends `"v7"`. The origin's label differs, so it answers `200` with the full body, and the cache replaces its copy. |

At $t=90$ the `304` saved the **body** (the 200 ms of transmission). It did **not** save the **round trip** (the 80 ms). Only freshness removes the round trip. Likewise, a `304` never carries a body. The cache pairs it with the copy it already holds.

### Cache Keys and `Vary`

A cache needs a rule for "is this stored copy the right answer for this request?" By default the **cache key** is the method plus the URL. Last unit showed that one URL can have several representations, for example gzip-compressed or not, depending on the request's `Accept-Encoding`. A key of only the URL would let a cache hand compressed bytes to a client that cannot decode them.

`Vary` fixes this. `Vary: Accept-Encoding` tells caches that the response depends on that request header, so the header's value becomes part of the cache key. A stored gzip variant answers only requests that asked for gzip.

Two practical consequences:

- **Each variant has its own `ETag`**, because the bytes differ.
- `Vary: Cookie` makes nearly every user a different key, so a shared cache stops sharing. This is correct, but it removes most of the benefit.

### Faded Example

A shared cache serves many users. The origin sent this response to the first user, Ana, at $t=0$:

```
Cache-Control: public, max-age=30
ETag: "c4"
Vary: Accept-Language
```

The catalog file never changes during this timeline. Fill in the decision and the traffic to the origin for each row. The $t=0$ row is done for you.

| Time | Who (`Accept-Language`) | Decision | Traffic to origin |
| --- | --- | --- | --- |
| 0 | Ana (en) | Refetch | Full request, full `200`. The `en` variant is stored. |
| 10 | Ben (en) | ? | ? |
| 15 | Chloe (fr) | ? | ? |
| 40 | Ana (en) | ? | ? |
| 45 | Ben (en) | ? | ? |

> [!question] Faded Step  
> Complete the four blank rows. For each, name the rule you used: key match, freshness, or validation.

> [!check]- Answer & Why
>
| Time | Decision | Traffic to origin |
| --- | --- | --- |
| 10 | **Reuse** | None. Same key (`en`), and age 10 < 30, so the copy is fresh. |
| 15 | **Refetch** | Full request and full `200`. `fr` is a different cache key, so the stored `en` copy does not qualify. The `fr` variant is stored separately. |
| 40 | **Revalidate** | `If-None-Match: "c4"` goes out. The copy's age is 40 > 30 so it is stale, but the origin answers `304` with no body. The cache serves its stored body, and the `en` clock restarts. |
| 45 | **Reuse** | None. Age since the $t=40$ revalidation is 5 s < 30 s. |
>
> The key-match rule decides first (Chloe's miss). Freshness decides second. Validation is used only when a stale copy exists and carries a validator.

### Boundary Conditions & Failure Modes

- **No `Cache-Control` at all.** Caches may *guess* a freshness lifetime, typically from how old the file already was via `Last-Modified`. This causes mysterious staleness, so state your policy explicitly.
- **A long `max-age` on a URL whose content changes.** The origin cannot recall copies already stored. Everyone keeps the old version until the lifetime ends. The usual fix is to put a version in the file name (`app.3f9a.js`) so a new version is a new URL, and to give the page that references it `no-cache`.
- **No validator.** A stale copy with neither `ETag` nor `Last-Modified` cannot be revalidated, so every stale reuse becomes a full refetch.
- **Personalized responses.** If a response depends on who is asking (cookies, logins) and a shared cache may store it, one user can receive another's page. Mark such responses `private`, or `no-store` for sensitive data. Do not rely on `Vary` alone.
- **Reload buttons.** Browsers treat a normal reload, a hard reload, and ordinary navigation differently, so testing "does my cache work?" by pressing reload can mislead you. Check the real request timeline instead.
- **Terminal check.** `curl` does not cache, so you can test the origin's answers by hand:

```
curl -sI https://shop.example/logo.png
curl -sI -H 'If-None-Match: "v7"' https://shop.example/logo.png
```

The first shows the `ETag` and `Cache-Control`. The second should show `304 Not Modified` if the label still matches.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem  
> A site sends two responses:
>
> - `/index.html`: `Cache-Control: no-cache`, `ETag: "h9"`
> - `/app.3f9a.js`: `Cache-Control: public, max-age=31536000`, `ETag: "j1"`
>
> A user opens the site at $t=0$ and again at $t=3600$ s with nothing changed. Then the team ships a new script as `/app.7c21.js` and a new `index.html` that references it.  
> (a) What travels on the wire for each file at $t=3600$?  
> (b) How many seconds is the script's lifetime?  
> (c) How does the user get the new script after the deploy?

> [!check]- Answer & Why  
> (a) For `index.html`, `no-cache` forces revalidation every time, so the browser sends `If-None-Match: "h9"` and receives a headerless-body `304`. That costs one round trip and saves the body. For `app.3f9a.js`, the age of 3600 s is far below its lifetime, so it is **reused with no request at all**.  
> (b) $365 \times 24 \times 3600 = 31{,}536{,}000$ s, which is one year.  
> (c) On the next visit, `index.html` is revalidated and the origin answers `200` with the new body, because its `ETag` changed. That page references `/app.7c21.js`, a URL with no stored copy, so the browser **refetches** it. The old script's year-long lifetime never matters because nothing asks for that URL anymore. Revalidating the small entry page while giving versioned files a long lifetime is how sites get both fast reloads and prompt updates.

> [!question] Transfer  
> `/account` returns a personalized page (the same URL gives each logged-in user different content). A shared cache sits between users and the origin. The origin sends only `Cache-Control: max-age=600`.  
> (a) What can go wrong?  
> (b) What would you send instead, and why not just `Vary: Cookie`?

> [!check]- Answer & Why  
> (a) Without `private`, a shared cache may store the page that Ana's request produced and serve it to Ben within 600 seconds. That leaks Ana's data. The cache key is only method plus URL, and both users use the same URL.  
> (b) Send `Cache-Control: private` so only each user's own browser may store it, or `no-store` if the page is sensitive enough that no copy should persist anywhere. `Vary: Cookie` splits the cache key per cookie value and would technically separate users, but it relies on every cache in the path honoring it correctly and gains nothing, because each user's key matches only that user's own requests. `private` states the intent directly.

### Retention Anchors

**Decision triggers**

- Age below lifetime and no `no-cache` → **reuse**, with zero network.
- Stale and a validator exists → **revalidate**, and the answer is `304` (reuse the stored body) or `200` (replace it).
- Nothing stored, a different `Vary` value, or no validator → **refetch**.

**Invariants**

- A `304` has no body. It saves transmission time, never the round trip.
- Only freshness avoids the round trip.
- Cache key = method + URL + the request headers named in `Vary`.

**Error traps**

- ❌ "`no-cache` means don't store." It means store, but revalidate first. `no-store` means don't store.
- ❌ "A `304` resends the content." The body never travels. The cache already holds it.
- ❌ "Stale means the content changed." Stale only means the cache must ask before reusing.
- ❌ "Shared caches are safe by default for logged-in pages." Use `private` or `no-store` for personalized responses.
