## Cache Fundamentals: Keys, Freshness, and Layers

**Two refreshers before you start**

- **HTTP and the untrusted client:** a request (method, URL, headers) gets a response (status, headers, body). Each request stands alone, and the server cannot trust what the client sends.
- **App Router data flow:** a first page load receives HTML, a later client navigation receives an RSC payload, and the browser also downloads JavaScript bundle files.

### Advance Organizer

A **cache** is a saved copy of an answer, kept so the next asker does not have to wait for the answer to be produced again.

| Term | Plain meaning |
| --- | --- |
| **Source of truth** | The place holding the real, current data (here, your database) |
| **Origin** | Your own server, which builds responses from that data |
| **Hit** | The cache has a usable copy and answers with it |
| **Miss** | The cache has no usable copy and asks the next place along |

A web request can pass through several caches before it reaches your data.

```mermaid
flowchart LR
    B["1. Browser cache<br/>on the user's device"] -->|miss| C["2. CDN cache<br/>near many users"]
    C -->|miss| S["3. Server cache<br/>memory in your app"]
    S -->|miss| D["4. Database<br/>source of truth, with its own page cache"]
```

A **CDN** (content delivery network) is a set of servers, run by a provider, that sit between users and your origin and keep copies of responses. This unit models a single CDN location.

The problem caching solves is repeated work and long travel. The problem it creates is that **a cache answers without checking the source**. This unit teaches you to predict when that answer is right.

---

> [!question] Entry Prediction  
> A bakery's price page is sent with `Cache-Control: public, max-age=60, s-maxage=300`. These headers tell the browser to reuse it for 60 seconds and the CDN for 300 seconds.
>
> - At second 0, Ana visits the page. The price is ₱120.
> - At second 100, the owner changes the price to ₱150 and restarts the server, wiping the server's memory.
> - At second 200, Ana visits again by clicking a link.
> - At second 210, Ben visits for the first time.
>
> What price does each of them see? Write down your answer and your reason.

> [!check]- Answer & Why  
> **Both see ₱120.** Ana's browser copy is older than 60 seconds, so her browser asks the CDN. The CDN copy is only 200 seconds old, which is under 300, so the CDN answers with it. Ben has no browser copy, and the CDN answers him the same way.
>
> Neither request reaches your server, so restarting it changed nothing they can see.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: One cache, one clock

Save this as `cache.ts` and run `node cache.ts` (Node 22.18 or newer runs this TypeScript directly). Time is passed in as a number, so you do not have to wait.

```ts
type Entry = { value: string; storedAt: number };

const store = new Map<string, Entry>(); // the cache
const TTL = 30;                         // seconds a copy may be reused
let price = "120";                      // stands in for the database

function get(key: string, now: number): string {
  const entry = store.get(key);
  if (entry && now - entry.storedAt < TTL) {
    return `HIT  ${entry.value}`;
  }
  store.set(key, { value: price, storedAt: now });
  return `MISS ${price}`;
}

console.log(get("/price", 0));
console.log(get("/price", 10));
price = "150";
console.log(get("/price", 20));
console.log(get("/price", 30));
```

**TTL** means "time to live": how long a copy may be reused without asking again. The **age** of a copy is how long ago it was made.

| Time | Age of copy | Is age < 30? | Result | Why |
| --- | --- | --- | --- | --- |
| 0 | no copy | n/a | `MISS 120` | Nothing saved yet, so read and save |
| 10 | 10 | yes | `HIT 120` | Reuse the copy |
| 20 | 20 | yes | `HIT 120` | The price is now 150, but the cache never looked |
| 30 | 30 | **no** | `MISS 150` | The copy expired, so read again |

The third row shows that two different words are needed.

- **Stale** means the copy's age has reached its TTL. It is a statement about the clock.
- **Outdated** means the copy no longer matches the source. It is a statement about the data.

|  | Matches source | Differs from source |
| --- | --- | --- |
| **Fresh** (age < TTL) | The ideal hit | **A wrong answer served confidently** (second 20) |
| **Stale** (age ≥ TTL) | Still correct, but must be checked | Must not be reused as is |

A cache can measure staleness. It cannot detect outdatedness without asking the source.

#### Step 2: One cache, two different questions

Now the same URL can show pesos or US dollars. Save this as `keys.ts` and run it.

```ts
type Currency = "PHP" | "USD";
const store = new Map<string, string>();

function get(key: string, currency: Currency): string {
  const saved = store.get(key);
  if (saved !== undefined) return `HIT  ${saved}`;
  const value = currency === "PHP" ? "PHP 120" : "USD 2.10";
  store.set(key, value);
  return `MISS ${value}`;
}

console.log(get("/price", "PHP")); // MISS PHP 120
console.log(get("/price", "USD")); // HIT  PHP 120   <- wrong
```

The **cache key** is the label under which a copy is filed and looked up. The cache treats two requests with the same key as the same question.

Here the answer depends on the currency, but the key does not mention it. Build the key from both values instead, and each currency gets its own copy.

```ts
console.log(get("/price?currency=PHP", "PHP")); // MISS PHP 120
console.log(get("/price?currency=USD", "USD")); // MISS USD 2.10
```

#### The two abstract rules

**Key rule.** Let $k(r)$ be the key of request $r$, and $A(r, s)$ the correct answer to it when the data is in state $s$:

$$
k(r_1) = k(r_2) \implies A(r_1, s) = A(r_2, s)
$$

In words: **if two requests share a key, they must deserve the same answer.** Putting extra detail in a key is safe for correctness but costs hits. A key containing a unique request number would never hit at all.

**Freshness rule.** A copy may be reused without asking only while $\text{age} < \text{TTL}$.

#### Step 3: Four layers

| Layer | Who shares a copy | Looked up by | Who sets freshness | How a copy gets removed early |
| --- | --- | --- | --- | --- |
| **Browser** | One browser profile | Method and URL, plus headers named by `Vary` | Response headers | The user clears it. Your code cannot simply reach in |
| **CDN** | Everyone using that location | URL, plus CDN settings and possibly `Vary` | Response headers and CDN settings | The CDN's **purge** (delete) feature |
| **Server** | Every request handled by that process | Whatever string your code builds | Your code | Your code deletes it, or a restart |
| **Database** | Every query | Which block of which table or index | Postgres itself | Postgres manages it |

`Vary` is a response header listing request headers that must also be part of the key. For example, `Vary: Accept-Language` keeps separate copies per requested language.

The database row is different from the others. Postgres keeps recently used **pages** (fixed-size blocks of tables and indexes) in memory. Your writes go through that same memory, so this cache does not hand your queries outdated data. It also does not save query results. `EXPLAIN (ANALYZE, BUFFERS)` reports `shared hit` for pages found in Postgres memory and `read` for pages fetched from outside it.

#### Step 4: The header vocabulary

You control the browser and CDN layers mainly through the `Cache-Control` response header.

| Directive | Meaning |
| --- | --- |
| `max-age=N` | Fresh for N seconds |
| `s-maxage=N` | For **shared** caches (CDN) only, overrides `max-age` |
| `public` | Shared caches may store it |
| `private` | Only the user's own browser may store it |
| `no-store` | No cache should store it |
| `no-cache` | May be stored, but **must be checked with the server before every reuse** |
| `immutable` | The content at this URL will not change while fresh |

Two mechanisms complete the picture.

- **Age travels with the copy.** A CDN adds an `Age` header saying how old its copy already is. The browser counts that time against `max-age`.
- **Checking a copy.** A server can label a version of a response with an `ETag`. A cache holding a stale copy asks "is this label still current?" If so, the server replies `304 Not Modified` with no body, and the copy is reused. This saves bytes, but still costs a trip.

#### Worked Example: tracing all the layers

Setup: the server cache has TTL 30. The response header is `public, max-age=60, s-maxage=300`. The price changes from 120 to 150 at second 100.

| Time, user | Browser | CDN | Server cache | Sees | Causal reason |
| --- | --- | --- | --- | --- | --- |
| 0, Ana | miss | miss | miss | 120 | All empty, so the database is read and every layer saves a copy |
| 20, Ben | miss | **hit** (age 20) | not asked | 120 | Ben gets the CDN copy marked `Age: 20` |
| 45, Ana | **hit** (age 45) | not asked | not asked | 120 | 45 < 60 |
| 200, Ana | stale | **hit** (age 200) | not asked | 120, outdated | 200 < 300, so the CDN never learns of the change |
| 210, Ana | stale | **hit** (age 210) | not asked | 120, outdated | Her copy from second 200 arrived already older than 60 |
| 300, Ben | stale | stale | miss | 150 | The CDN copy reached 300, so the request travels to the database |
| 310, Ana | stale | **hit** (age 10) | not asked | 150 | The CDN now holds the new copy |

**Worst case for outdated data.** The server cache sends no `Age` here, so the CDN thinks a 29-second-old server copy is brand new. That delay **adds**. The CDN and browser share one age count through `Age`, so they do **not** add.

$$
\text{worst case} = T_{server} + \max(T_{CDN}, T_{browser}) = 30 + \max(300, 60) = 330 \text{ seconds}
$$

This formula assumes all three layers are present, each follows the rules above, and no extra delay-allowing directives are used.

#### Faded Example

> [!question] Complete the last two rows  
> There is **no server cache**. The header is `public, max-age=120, s-maxage=30`. The data changes from A to B at second 50.
>
| Time, user | Who answers | Sees | Reason |
| --- | --- | --- | --- |
| 0, Cara | origin | A | Everything is empty |
| 40, Dan | origin | A | CDN copy has age 40, which is at least 30 |
| 90, Cara | ? | ? | ? |
| 100, Eve | ? | ? | ? |

> [!check]- Answer & Why
>
| Time, user | Who answers | Sees | Reason |
| --- | --- | --- | --- |
| 90, Cara | her browser | A (outdated) | Age 90 < 120. The browser does not ask anyone |
| 100, Eve | origin | B | The CDN copy made at second 40 has age 60, which is at least 30 |
>
> A newer visitor sees B while Cara still sees A. A shorter CDN lifetime cannot shorten a lifetime already given to a browser.

---

### First-Principles Mechanism & Misconceptions

A cache saves work by **not** consulting the source. That single fact produces the two ways it can be wrong in this model:

1. **The key is too coarse.** The cache was never told that some input changes the answer.
2. **The copy is too old.** The data changed after the copy was made.

#### Misconception 1: "Caching changes speed, never correctness"

> [!question] Predict  
> `/api/me` returns the signed-in user's name and orders, identifying the user by a session cookie. It is sent with `public, max-age=60`. Ana requests it, then Ben requests it 10 seconds later through the same CDN, which keys by URL and follows the header. What does Ben receive?

> [!check]- Answer & Why  
> **Ana's name and orders.** Both requests have the key "GET `/api/me`". The cookie changes the answer but is not in the key. Your login and ownership code never runs for Ben, because his request stops at the CDN.

**Refute:** the response arrived faster, and it was also a data leak.

**Repair:** send `private, no-store` for personal data. `private` keeps it out of shared caches, and `no-store` also keeps it out of the browser cache.

Note that `private` alone does not mean "one copy per logged-in account". If Ana logs out and Ben logs in on the same browser, a fresh `private, max-age=3600` copy under the same URL can be shown to Ben.

#### Misconception 2: "Clearing the server cache clears every layer"

> [!question] Predict  
> In the Worked Example, the owner runs `store.clear()` on the server at second 100, right after changing the price. What does Ana see at second 200?

> [!check]- Answer & Why  
> **Still 120.** `store.clear()` empties one `Map` inside your server process. Ana's request is answered by the CDN and never reaches that process. Clearing sends no message to the CDN or to any browser.

**Repair:** choose a tool that matches the layer.

| Layer | Your options |
| --- | --- |
| Server | Delete the entry in your code |
| CDN | Call the CDN's purge feature, or keep `s-maxage` short |
| Browser | Keep `max-age` short, or publish changed content at a **new URL** (a new key) |

A browser `max-age` is a promise you cannot easily take back. Choose it as the length of outdatedness you can accept.

#### Boundary conditions

- This model covers reusing responses to `GET` requests. Do not expect `POST` responses to be reused.
- A missing `Cache-Control` header does not reliably mean "do not cache". Caches may guess a lifetime, so state your intent.
- CDNs differ. Some ignore parts of `Vary`, drop query strings from keys, or apply their own rules. Check the provider's documentation and test.
- Reload buttons can force extra checks. The traces here assume ordinary link navigation.
- Browsers honor a `Cache-Control` header only for HTTP responses. Your server's `Map` obeys your code and nothing else.

#### Where this appears in Next.js

One URL can produce HTML or an RSC payload, so the URL alone is an incomplete key. Next.js sends a `Vary` header that includes `rsc`, the request header asking for an RSC payload instead of HTML. Because many CDNs need extra setup to honor `Vary`, Next.js also adds an `_rsc` query parameter, derived from those headers, which your CDN must keep in its cache key. [nextjs](https://nextjs.org/docs/app/guides/cdn-caching)[app.unpkg.com](https://app.unpkg.com/next@16.5.3/files/dist/docs/app/guides/cdn-caching.md)

---

### Contrasting Cases

#### Writing headers for three resources

Ask these questions in order.

```mermaid
flowchart TD
    Q1{"Does the answer depend<br/>on who is asking?"}
    Q1 -->|yes| P["private, no-store"]
    Q1 -->|no| Q2{"Can the content at this<br/>URL ever change?"}
    Q2 -->|no| I["public, max-age=31536000, immutable"]
    Q2 -->|yes| Q3["Set max-age and s-maxage from the<br/>outdatedness you can accept"]
```

| Resource | Header | Why |
| --- | --- | --- |
| `/assets/app.3f9a1c.js` | `public, max-age=31536000, immutable` | The code in the filename comes from the content. New content gets a new URL, so one year is safe |
| `/api/price` | `public, max-age=60, s-maxage=300` | Same for everyone. A few minutes of delay is acceptable to this bakery |
| `/api/me` | `private, no-store` | Personal data |

Next.js already handles headers for its own content-named build files. In a route handler, you set the header yourself:

```ts
// app/api/price/route.ts
export async function GET(): Promise<Response> {
  return Response.json(
    { pricePhp: 120 },
    { headers: { "Cache-Control": "public, max-age=60, s-maxage=300" } },
  );
}
```

Run a production build (`next build`, then `next start`) and inspect the result with `curl -i http://localhost:3000/api/price`. Plain `curl` keeps no HTTP cache, so it shows what your server sends.

If you may keep a personal copy but must check it every time, `private, no-cache` with an `ETag` is an alternative. Use `no-store` when the data should not be saved at all.

#### Same URL, different verdicts

| Case | What changes the answer | Is URL alone a safe key? | Fix |
| --- | --- | --- | --- |
| `/products?page=2`, identical for all | Page number, already in the URL | Yes | None needed |
| `/menu` in the visitor's language | `Accept-Language` header | No | `Vary: Accept-Language`, or separate URLs such as `/en/menu` |
| `/report`, where admins see extra fields | The signed-in role | No | `private, no-store` |

#### A hidden cache and a non-example

| Item | Is it a cache in this unit's sense? | Why |
| --- | --- | --- |
| `const menu = await loadMenu();` at the top of a server module | **Yes, a hidden one** | The result is reused by later requests with no TTL. Price changes do not appear until it is loaded again |
| A B-tree index | **No** | It is an extra structure for faster lookup, but the database updates it as part of each write. It has no TTL and does not fall behind |

---

### Exit Check (Unassisted Production)

Answer each one before opening it. Do not scroll back.

> [!question] 1. Mechanism recall  
> A browser receives a response with `Cache-Control: public, max-age=60, s-maxage=300` and `Age: 200`. Is its new copy fresh? Then explain the difference between *stale* and *outdated*.

> [!check]- Answer & Why  
> It is **already stale**. A browser ignores `s-maxage` and uses `max-age=60`, and age counts from when the response was made, so 200 ≥ 60.
>
> *Stale* means the age has reached the TTL. *Outdated* means the copy differs from the source. A copy can be fresh and outdated, or stale and still correct.

> [!question] 2. Discrimination  
> Label each as **key problem**, **freshness working as configured**, or **no cache fault**.
>
> - A. A visitor asking for Filipino gets the English page saved for the previous visitor.
> - B. A price changed 20 seconds ago, and a CDN with `s-maxage=60` still serves the old one.
> - C. A query shows `shared hit` after an update and returns the new value.
> - D. On a shared computer, Ben sees Ana's `/api/me` data from a `private, max-age=3600` copy.

> [!check]- Answer & Why
>
> - A is a **key problem**: language changes the answer and is missing from the key.
> - B is **freshness working as configured**: the old value is outdated but still within its allowed 60 seconds. If that is unacceptable, the setting is wrong for the business need.
> - C has **no cache fault**: Postgres served the current page from memory.
> - D is a **key problem**: the signed-in account changes the answer but is not in the browser's key. The long TTL lets the mistake last. Use `private, no-store`.

> [!question] 3. Unassisted trace  
> The server cache has TTL 100. The header is `public, max-age=200, s-maxage=50`. The data changes from X to Y at second 30. For each request, state which layer answers and what the user sees.
>
> - Second 0: Fe (new)
> - Second 60: Gil (new)
> - Second 120: Fe
> - Second 130: Hana (new)
> - Second 150: Gil
>
> Then give the worst-case outdatedness.

> [!check]- Answer & Why
>
| Time, user | Answered by | Sees | Why |
| --- | --- | --- | --- |
| 0, Fe | database | X | All layers empty |
| 60, Gil | server cache | X (outdated) | CDN age 60 ≥ 50, but server age 60 < 100 |
| 120, Fe | browser | X (outdated) | Age 120 < 200 |
| 130, Hana | database | Y | CDN copy from second 60 has age 70 ≥ 50, and server age 130 ≥ 100 |
| 150, Gil | browser | X (outdated) | His copy counts from second 60, so age 90 < 200 |
>
> Worst case is $100 + \max(50, 200) = 300$ seconds. Hana sees Y while Gil still sees X, because each copy expires on its own clock.

> [!question] 4. Novel transfer: write three headers  
> A clinic site has no server cache.
>
> - A. A font file at `/fonts/body.7d2e.woff2`, where the code in the name changes whenever the file changes.
> - B. Public opening hours at `/api/hours`. A change must reach ordinary visitors within 10 minutes without relying on a purge.
> - C. A patient's appointments at `/api/me/appointments`.
>
> Write each `Cache-Control` value and justify it.

> [!check]- Answer & Why
>
> - A: `public, max-age=31536000, immutable`. A changed file gets a new URL and therefore a new key.
> - B: for example, `public, max-age=60, s-maxage=600`. The worst case is $\max(600, 60) = 600$ seconds. Any pair whose larger value is at most 600 meets the limit. Smaller values give fresher data and more requests to your server.
> - C: `private, no-store`. The answer depends on who is signed in, and it is sensitive.

> [!question] 5. Spiral link: the untrusted client  
> To stop users sharing one cached copy, a developer changes `/api/me` to `/api/me?userId=42` and keeps `public, max-age=60`. Each user now has a different key. Why is this still unsafe?

> [!check]- Answer & Why  
> The client chooses the URL, so anyone can type `userId=43`. If that copy is cached, the CDN returns it **without running your server's ownership check**. Separate keys prevent accidental mix-ups, not deliberate requests.
>
> Derive the user from the validated session on the server, check ownership in the data access layer, and send `private, no-store`.

---

### Retention Anchors

**Primitives**

- **Key:** what the cache considers "the same question".
- **TTL:** how long a copy may be reused without asking.
- **Layers:** browser, CDN, server, database.

**Causal edges**

- An input missing from the key → one request can receive another's answer.
- A hit → the source is not consulted, and neither is any code behind the cache.
- A fresh copy plus changed data → an outdated answer.
- Server cache delay **adds** to HTTP delay; CDN and browser ages are **shared** through `Age`.
- New URL → new key → old copies are no longer looked up for it.

**Refuted misconceptions**

- ~~Caching only changes speed.~~ A wrong key or an old copy changes the answer.
- ~~Clearing the server cache clears everything.~~ Each layer has its own copies and its own controls.
- ~~`no-cache` means "do not store".~~ That is `no-store`; `no-cache` means "check before reuse".
