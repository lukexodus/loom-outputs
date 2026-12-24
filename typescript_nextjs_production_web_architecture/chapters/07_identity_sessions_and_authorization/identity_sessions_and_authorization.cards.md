---
deck: Learning::typescript_nextjs_production_web_architecture
tags: [weave, ch07]
status: draft
---

Q: [Ch07 / Password Storage] Why is a fast hash a poor choice for storing passwords, even though it is one-way?
A: An attacker with the stored hashes can test guesses very cheaply and recover weak passwords.
Extra: One-way prevents direct reversal, not guess-hash-compare.

---

Q: [Ch07 / Password Storage] Two users choose the same password. What does a unique random salt per user change for an attacker holding the leaked table?
A: The hashes differ, so work spent on one user's password cannot be reused for the other.
Extra: The salt is stored openly. Its job is uniqueness, not secrecy.

---

Q: [Ch07 / Password Storage] You want to raise the hashing cost for existing accounts without knowing their passwords. When can each account's hash be upgraded?
A: At its next successful login, while the correct password is available to rehash.
Extra: Storing the settings beside each hash lets old and new settings coexist.

---

Q: [Ch07 / Password Storage] A login endpoint uses Argon2id but allows unlimited attempts. Which attack does the slow hash leave insufficiently controlled?
A: Online guessing through the login endpoint.
Extra: Slow hashing raises the cost per guess. Attempt limits restrict how many guesses are accepted.

---

Q: [Ch07 / Cookies] Injected script cannot read an `HttpOnly` session cookie. Why can it still act as the user?
A: It can send requests from the page, and the browser attaches the cookie automatically.
Extra: `HttpOnly` restricts reading, not use.

---

Q: [Ch07 / Cookies] Why must GET handlers avoid changing data when the session cookie is `SameSite=Lax`?
A: `Lax` still sends the cookie on a cross-site top-level GET navigation.
Extra: A link on another site could otherwise trigger the change as the signed-in user.

---

Q: [Ch07 / Cookies] A login cookie set by `app.example.com` should not reach `blog.example.com`. What should you do with the `Domain` attribute?
A: Omit it, making the cookie host-only.
Extra: `Domain=example.com` sends the cookie to every subdomain.

---

Q: [Ch07 / Cookies] For `https://app.example.com` and `https://api.example.com`, how do "same-origin" and "same-site" classify the pair?
A: They are cross-origin but same-site.
Extra: `SameSite` does not isolate sibling subdomains. Public suffixes such as `github.io` change where the site boundary falls.

---

Q: [Ch07 / Server Sessions] Why does the sessions table store a hash of the session token instead of the token itself?
A: So a leaked table does not directly provide usable cookie values.
Extra: A stolen live token is still accepted. Hashing only protects the stored copy.

---

Q: [Ch07 / Server Sessions] Why is a fast hash acceptable for a 32-byte random session token but not for a password?
A: The random token is impractical to guess, while human-chosen passwords often are guessable.
Extra: The token must come from a cryptographically secure random generator.

---

Q: [Ch07 / Server Sessions] A stolen session is used every few minutes, so its idle deadline keeps moving. What still forces it to expire?
A: The absolute deadline.
Extra: Idle expiry catches inactivity. Absolute expiry caps total session lifetime.

---

Q: [Ch07 / Server Sessions] A user's token was copied to another machine. Why is deleting the user's browser cookie insufficient, and what ends both copies?
A: Cookie deletion affects one copy. Deleting the server session row revokes the token everywhere.
Extra: Every verification must consult the row for revocation to take effect.

---

Q: [Ch07 / Signed Tokens] A teammate puts a private internal note in a signed JWT payload because "the signature protects it." What is wrong?
A: A holder can read the payload. Signing does not encrypt it.
Extra: The signature detects changes. It provides no confidentiality.

---

Q: [Ch07 / Signed Tokens] A JWT has a valid signature from a trusted issuer, but its `aud` names a different service. Should your service accept it?
A: No. The token was not issued for your service.
Extra: A valid signature is only one part of verification. Algorithm, claims, and shape must also pass.

---

Q: [Ch07 / Signed Tokens] In a purely stateless JWT design, a token is copied before the user logs out. How long can the copy remain usable?
A: Until the token's `exp`, assuming the verification key and rules remain unchanged.
Extra: Logout removes the browser's copy. It does not invalidate other copies.

---

Q: [Ch07 / Signed Tokens] You add a server-side denylist check to every JWT request. What design property do you gain, and what do you give up?
A: You gain immediate revocation and give up fully stateless verification.
Extra: Short lifetimes without a lookup reduce the exposure window but do not close it immediately.

---

Q: [Ch07 / Authorization] A signed-in user changes `documentId` in a request and receives another user's private document. Did authentication or authorization fail?
A: Authorization.
Extra: A valid session identifies the caller. It does not grant access to every ID the caller sends.

---

Q: [Ch07 / Authorization] The delete button is hidden from non-admins. Why must the delete data function still check permission?
A: Clients can send requests without using the button.
Extra: UI visibility is convenience. Enforcement belongs where the row is touched.

---

Q: [Ch07 / Authorization] Why put an ownership condition inside an `UPDATE` statement instead of checking ownership in an earlier query?
A: It makes the check and change one operation, closing the gap between them.
Extra: Treat zero affected rows as a change that did not happen.

---

Q: [Ch07 / Authorization] A data function requires a branded `VerifiedSession` parameter. Why is the brand alone not runtime security?
A: TypeScript types are erased, so runtime safety still depends on verifying the cookie and checking the row.
Extra: The brand helps `tsc` flag callers that skipped the intended verification path.

---

Q: [Ch07 / Authorization] A single-organization app becomes multi-organization. What additional boundary must an admin permission enforce?
A: The target row must belong to an organization in which the caller holds that admin role.
Extra: A global `role === "admin"` check can permit cross-tenant access.

---

Q: [Ch07 / Proxy and Layouts] A proxy redirects requests that have no session cookie. Why does passing this check not prove the caller is signed in?
A: A cookie's presence does not show that it is genuine, unexpired, or unrevoked.
Extra: A cheap cookie-only check is an optimistic redirect, not enforcement.

---

Q: [Ch07 / Proxy and Layouts] Why can a session check in a shared layout miss a session that expired before the user navigated to a sibling page?
A: The layout can be reused during client navigation, so its check does not necessarily run again.
Extra: Verify in the data access layer for each protected data operation.

---

Q: [Ch07 / Proxy and Layouts] A refactor moves a protected route outside the proxy matcher. What design keeps its data protected?
A: The data access function verifies the session and authorizes the requested action itself.
Extra: Matcher coverage is separate from data ownership and can drift.

---

Q: [Ch07 / XSS and CSRF] A React app renders a user's text safely in JSX, then passes the same string to `dangerouslySetInnerHTML`. What protection is needed for allowed HTML?
A: Sanitize it with an HTML sanitizer before it reaches the sink.
Extra: JSX escaping does not protect raw HTML sinks.

---

Q: [Ch07 / XSS and CSRF] A user-supplied profile link will become an `href`. Which URL rule prevents it from using an executable scheme?
A: Parse the URL and allow only approved schemes, such as `https:`.
Extra: Text escaping does not make a `javascript:` destination safe.

---

Q: [Ch07 / XSS and CSRF] Why does a restrictive CORS policy not by itself prevent CSRF?
A: A simple cross-origin request can still reach and change the server even if the page cannot read the response.
Extra: State-changing route handlers need their own CSRF defense, such as an origin check.

---

Q: [Ch07 / XSS and CSRF] Why can XSS defeat both `SameSite` and origin checks?
A: The malicious script sends requests from your own trusted origin.
Extra: A nonce-based CSP is a second line of defense, not a replacement for safe sinks.

---

Q: [Ch07 / Auth Flows] A visitor already holds a session token before logging in. What should successful login do with the session identity?
A: Issue a fresh token for the authenticated session.
Extra: A token known before login must never gain rights from that login.

---

Q: [Ch07 / Auth Flows] Unknown emails and wrong passwords return the same message, but unknown emails return much faster. What can an attacker learn?
A: Which email addresses have accounts.
Extra: Enumeration resistance covers wording, behavior, and timing.

---

Q: [Ch07 / Auth Flows] A `"use server"` action accepts `userId` from the form and updates that user's email. Where should the identity come from instead?
A: From the session verified on the server.
Extra: Treat an exported action as callable with attacker-chosen arguments.

---

Q: [Ch07 / Auth Flows] A successful Next.js login calls `redirect()` inside `try`, and the `catch` reports "login failed." Why does this happen?
A: `redirect()` works by throwing, and the `catch` intercepts it.
Extra: Call `redirect()` outside the `try/catch`.

---

Q: [Ch07 / Negative Tests] A requirement says a user may edit only their own documents. Which negative test proves more than "the owner can edit"?
A: A second user attempts the edit, and the test asserts both refusal and unchanged data.
Extra: A refusal response alone cannot show that no write occurred.

---

Q: [Ch07 / Negative Tests] An endpoint rejects every request, including the owner's. Why can its "stranger is refused" test still pass, and what exposes the problem?
A: The test sees only refusal. A positive control showing the owner succeeds exposes the breakage.
Extra: The control shows the test setup reaches working behavior.

---

Q: [Ch07 / Negative Tests] Why deliberately remove an authorization condition and rerun its negative test?
A: To confirm the assertion detects the missing protection.
Extra: It must fail for the intended reason, not because of a crash. Restore the condition afterward.

---

Q: [Ch07 / Negative Tests] An invariant depends on a unique constraint or SQL predicate. Why is a mocked database insufficient to prove it?
A: The mock does not execute the real Postgres behavior that enforces the rule.
Extra: Use real Postgres and assert both the response and resulting state.
