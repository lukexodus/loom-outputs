---
deck: Learning::typescript_nextjs_production_web_architecture
tags: [weave, ch08]
status: draft
---

Q: [Cache Fundamentals / Keys] A price lookup is cached by product ID, but the result also depends on the visitor's currency. What fails?
A: One visitor can receive a price computed for another visitor's currency. Put currency in the key.
Extra: Every input that can change the answer is part of "the same question".

---

Q: [Cache Fundamentals / Hits] You add an access check to an endpoint whose response a CDN already caches publicly. Why can the check be bypassed?
A: On a CDN hit, the request never reaches your code.
Extra: Make protected responses non-shareable and deal with copies that are already stored.

---

Q: [Cache Fundamentals / HTTP] How do `no-cache` and `no-store` differ?
A: `no-cache` allows storing but requires a check before reuse. `no-store` forbids storing.
Extra: The name `no-cache` suggests the stronger rule, but it is the weaker one.

---

Q: [Cache Fundamentals / Layers] A server cache reuses data for 60 s, and the response built from it is HTTP-fresh for another 60 s. Roughly how old can the data a reader sees become?
A: About 120 s.
Extra: HTTP age does not include how long the data already sat in the server cache.

---

Q: [Cache Fundamentals / Layers] A CDN has held a `max-age=60` response for 50 s before a browser receives it. Why does the browser not get a fresh 60 s?
A: The `Age` header says 50 s have already passed, leaving about 10 s.
Extra: This assumes `Age` is passed along correctly.

---

Q: [Cache Fundamentals / Versioned URLs] Why does putting a content hash in an asset URL make a long TTL safe?
A: Changed content gets a new URL, so new references look up a new key.
Extra: Old copies still exist, and pages that reference the old URL can still use them.

---

Q: [Cache Components / Shell] Why can't a user's name be part of the static shell?
A: The shell is produced before the request and served to every visitor.
Extra: Request-time content belongs in a part that renders behind `<Suspense>`.

---

Q: [Cache Components / Request data] A cached function needs the region stored in a cookie. How should you structure it?
A: Read the cookie outside the cache, inside a `<Suspense>` boundary, and pass the region as an argument.
Extra: The argument becomes part of the key, so regions do not share a result.

---

Q: [Cache Components / URL data] For a static shell, how do `params` and `searchParams` differ?
A: `params` values can be listed at build with `generateStaticParams`. `searchParams` are known only at request time.
Extra: This is narrower than the unit anchor, which grouped both as possibly known at build.

---

Q: [Cache Components / Authorization] A membership check runs inside a `'use cache'` function. A member is removed. What can happen?
A: The stored "allowed" decision is reused, so the removed member keeps access.
Extra: Check permission on each request, outside the cached work.

---

Q: [Cache Components / `cacheLife`] How does `revalidate` differ from `expire`?
A: After `revalidate`, old data can be served while a refresh runs. After `expire` with no traffic, the next request waits for fresh data.
Extra: The request that triggers a background refresh still sees the old copy.

---

Q: [Cache Components / `cacheLife`] Which `cacheLife` setting controls how long the browser may reuse content without asking the server?
A: `stale`.
Extra: Invalidating the server cache does not push a change into a browser that is still reusing its copy.

---

Q: [Cache Components / Reuse] You increment a view counter inside a `'use cache'` function. Why does it undercount?
A: On a hit, the function body does not run.
Extra: Reuse is also not promised, so code must be correct with or without a hit.

---

Q: [Invalidation / Ordering] Why must you invalidate after the database commit rather than before it?
A: A request between the invalidation and the commit can refill the cache with the old value.
Extra: Commit-then-invalidate still needs care for reads that began before the commit.

---

Q: [Invalidation / Read-your-writes] A user saves their display name in a Server Action and must see it on the next request. `updateTag` or `revalidateTag(tag, 'max')`?
A: `updateTag(tag)`.
Extra: `'max'` can serve the old value once more while refreshing.

---

Q: [Invalidation / Route handlers] A webhook route handler withdraws a product, and the next reader must not see the old entry. Which call fits?
A: `revalidateTag(tag, { expire: 0 })`.
Extra: `updateTag` is only for Server Actions.

---

Q: [Invalidation / External writes] An admin script updates Postgres directly, and the app keeps showing old data. Why?
A: A write outside the app invalidates nothing by itself.
Extra: The script needs a path that triggers invalidation, or readers wait for time-based refresh.

---

Q: [Redis / Atomicity] Two requests each run `GET`, `await` other work, then `SET` count + 1. How should you fix the lost update?
A: Use `INCR`.
Extra: A single command leaves no gap for another client between read and write.

---

Q: [Redis / Expiry] A session key had a TTL, then a plain `SET` updated its value. What happens to the deadline?
A: It is removed.
Extra: Use `KEEPTTL` to preserve the existing deadline.

---

Q: [Redis / Expiry] What is the difference between a `TTL` result of `-1` and `-2`?
A: `-1` means the key exists with no expiry. `-2` means the key does not exist.
Extra: An unexpected `-1` can reveal a key that will never clean itself up.

---

Q: [Redis / One-time tokens] Why use `GETDEL` rather than `GET` followed by `DEL` to redeem a one-time token?
A: `GETDEL` lets only one caller receive the value.
Extra: With two commands, concurrent callers can both read before either deletes.

---

Q: [Redis / Scripts] When is a script needed instead of a single command?
A: When a decision based on the current value must control a later write, and no single command does both.
Extra: Keep it short, because a slow script stalls other clients.

---

Q: [Redis / Atomicity boundary] A script writes one key and then hits a runtime error. Is the first write rolled back?
A: No.
Extra: Atomic here means no interleaving, not rollback or durability.

---

Q: [Cache-Aside / Race] Writers delete the cache entry after commit. How can old data still be cached?
A: A reader loads the old value before the commit and fills the cache after the delete.
Extra: Delete removes the current entry but does not block a later fill.

---

Q: [Cache-Aside / Version check] The app crashes after committing but before invalidating. Why does a version check not catch the stale entry?
A: The version never changed, so the old entry still looks current.
Extra: A TTL can limit how long that entry survives.

---

Q: [Cache-Aside / Stampede] Each of 10 instances shares one in-process promise per missing key. How many loads can one popular miss still cause?
A: Up to 10.
Extra: A promise is shared only within its own process.

---

Q: [Cache-Aside / Locks] Why can an expiring Redis lock still allow two loaders?
A: The lock can expire while the first loader is still working.
Extra: The lock reduces duplicate work but does not guarantee fresh data.

---

Q: [Rate Limiting / Multiple instances] A limit of 5 is stored in a `Map` on each of 4 instances. How many attempts can get through in one window?
A: Up to 20.
Extra: A limit across instances needs a shared counter.

---

Q: [Rate Limiting / Choosing keys] Why does an IP limit alone fail against distributed guessing of one account?
A: The attacker changes IPs, while the target account stays the same. Limit by account too.
Extra: Ask what the attacker varies and key on what stays fixed.

---

Q: [Rate Limiting / Fixed window] How can a "5 per minute" fixed window allow 10 attempts within two seconds?
A: Five arrive just before the window resets and five just after.
Extra: A fixed window does not promise a limit over every rolling 60 s.

---

Q: [Rate Limiting / Token bucket] A full bucket holds 5 tokens and refills 5 per minute. Why can about 10 attempts succeed within 60 s?
A: Five spend the stored burst, and about five more spend tokens refilled during that minute.
Extra: Capacity sets the burst, and refill rate sets the sustained rate.

---

Q: [Rate Limiting / Login] The limiter is unavailable during a login. What should this design do?
A: Return without checking the password (fail closed).
Extra: This protects against unlimited guessing at the cost of login availability.

---

Q: [Designing for Failure / Timeouts] Your deadline fires while waiting for a payment write. Why can't you assume it failed?
A: The write may have succeeded and only the reply was delayed or lost.
Extra: Retrying safely needs an idempotency key that the receiver honors.

---

Q: [Designing for Failure / Deadlines] How does a deadline differ from cancellation?
A: A deadline limits how long you wait. Cancellation asks the underlying work to stop.
Extra: Work can continue after the caller has stopped waiting.

---

Q: [Designing for Failure / Retry layers] Three nested layers each make up to 3 attempts. How many calls can reach the failing dependency for one request?
A: Up to 27.
Extra: Retry at one layer, because attempts multiply across layers.

---

Q: [Designing for Failure / Backoff] Why add jitter to exponential backoff?
A: It spreads out clients that failed together so they do not all retry at once.
Extra: A limit on attempts is still needed.

---

Q: [Designing for Failure / Health checks] Why can checking a shared database in every instance's readiness probe worsen an outage?
A: All instances can be removed from traffic together, including for features that could still work.
Extra: Liveness asks whether to restart, and readiness asks whether to send traffic.

---

Q: [Observability / Redaction] A TypeScript type lists only `id` and `name`. Why can logging that object still leak a password hash?
A: Types are erased, so extra properties remain on the runtime object.
Extra: Build log events from explicitly chosen fields.

---

Q: [Observability / Errors] Why can `JSON.stringify(error)` on a plain `Error` produce `{}`?
A: Its standard `message` and `stack` properties are not enumerable.
Extra: Choose the safe error fields to log explicitly.

---

Q: [Observability / Request IDs] Why return the request ID with an error response?
A: A user's report can then be matched to that request's log lines.
Extra: The ID should be server-created and present on every line from the request.

---

Q: [Hardening and Shipping / Migrations] New code reads a new column. What fails if it deploys before the migration?
A: Its queries fail because the column does not exist yet.
Extra: Code rollback later does not undo database changes.

---

Q: [Hardening and Shipping / Rotation] Why must verifiers accept a new signing key before signers start using it?
A: Otherwise some verifiers reject valid new signatures.
Extra: Keep accepting the old key until its legitimate signatures no longer need to work.

---

Q: [Hardening and Shipping / Leaked keys] Why should a leaked signing key not get the usual overlap period?
A: The attacker could keep creating accepted signatures during the overlap. Revoke it.
Extra: Revocation can invalidate legitimate signatures, which is the cost of containment.

---

Q: [Hardening and Shipping / CSP] Why does a nonce-based CSP conflict with serving prebuilt HTML?
A: The nonce must be fresh per response, so the page needs per-request rendering.
Extra: The stricter script policy costs static reuse.

---

Q: [Capstone I / Concurrency] Two requests check that a username is free, then both insert it. What should enforce uniqueness?
A: A database unique constraint.
Extra: A separate check can be outdated by the time of the write.

---

Q: [Capstone I / Row locks] One code path locks an account row before checking a rule, but another updates without that protocol. Why is the invariant unsafe?
A: The second path can bypass the check even if its update must wait for the lock.
Extra: Every writer must follow the protocol, or the database must enforce the rule.

---

Q: [Capstone II / Testing caches] Why can an authorization test on a cold cache miss a data leak?
A: It may never exercise one user receiving an entry filled for another.
Extra: Fill the cache as the allowed user, then request as the disallowed user.

---

Q: [Capstone II / UI tests] A test asserts that private text is absent and passes while the page is still loading. What is wrong?
A: The content had no chance to appear. Wait for a settled state before asserting absence.
Extra: Temporarily break the access rule and confirm the test fails for that reason.

---

Q: [Capstone II / New read paths] You add a CSV export of data already shown on a protected page. Why test authorization again?
A: The export is a new path that can bypass the page's access checks.
Extra: Enforce the rule where every read path passes through it.
