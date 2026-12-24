## Chapter 7 Synthesis: Identity, Sessions, and Authorization

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Signup or login<br/>salted, slow password hash"] -->|success| B["Issue a fresh random token<br/>store only its hash"]
    B --> C["Cookie<br/>HttpOnly, Secure, SameSite=Lax"]
    C -->|browser attaches it automatically| D["Request reaches the server"]

    D -.->|early redirect only| P["Proxy and layout<br/>user experience, not enforcement"]
    D --> V{"Session row exists and<br/>is within both deadlines?"}
    V -->|no| R["Refuse"]
    V -->|yes: VerifiedSession| Z{"DAL: may this user do<br/>this action to this row?"}
    Z -->|no| R
    Z -->|yes| DB["Read or change data"]

    L["Logout: delete the row"] -->|next check fails| V
    J["Alternative: signed JWT"] -.->|no lookup, so valid until exp| V

    X["XSS: script runs at your origin"] -->|sends requests as the user| D
    F["CSRF: another page triggers a request"] -->|rides the automatic cookie| D
    XD["Escaping, sanitizing, CSP"] -.->|limits| X
    FD["Origin check and SameSite"] -.->|limits| F

    T["Negative tests with positive controls"] -.->|prove refusals| V
    T -.->|prove refusals| Z
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure if confused |
| --- | --- | --- | --- |
| **A:** Slow password hash **B:** Fast token hash | Input is a human-chosen password | Input is a long, random token | Fast password hashes make guessing cheap. Slow token hashes add load to every request for little gain. |
| **A:** Hashing **B:** Encryption | You only need to check a match | You must recover the original value | Encrypted passwords can all be recovered if the key leaks. |
| **A:** Authentication **B:** Authorization | Asking who is calling | Asking whether they may act on this row | Any logged-in user can reach other users' data. |
| **A:** Server-side session **B:** Stateless JWT | You need immediate logout or bans | You can accept validity until `exp` in exchange for no session lookup | A "logged out" token keeps working. |
| **A:** Idle expiry **B:** Absolute expiry | Ending abandoned sessions | Capping total session life, even when active | With only idle expiry, a stolen and regularly used token can live indefinitely. |
| **A:** `HttpOnly` **B:** `SameSite` | Stopping scripts from reading a cookie | Restricting cross-site sending | `HttpOnly` stops neither CSRF nor a script acting as the user. |
| **A:** XSS **B:** CSRF | Attacker's script runs inside your origin | Another page causes the browser to send a request | Origin checks do not fix XSS. |
| **A:** Escaping **B:** Sanitizing | Showing input as plain text | Allowing a limited set of HTML | Escaping breaks intended formatting. Skipping sanitizing permits script execution. |
| **A:** Proxy or layout check **B:** DAL check | Redirecting early for a smoother experience | Protecting data | A route, action, or navigation can reach data without the check you relied on. |

### Interleaved Practice Set

> [!question] Problem 1: The hidden delete button  
> The layout checks that the user is signed in, and the page shows "Delete" only to a post's author. A teammate says this action is safe because its SQL checks ownership.
>
> 
>
```ts
"use server";

export async function deletePost(formData: FormData) {
  const postId = String(formData.get("postId"));
  const userId = String(formData.get("userId"));
  await db.query("DELETE FROM posts WHERE id = $1 AND author_id = $2", [postId, userId]);
}
```
>
> What is wrong, how would you fix it, and what test proves the fix?

> [!check]- Answer & Why  
> **The flaw:** `userId` comes from the caller. Anyone can invoke the action with another author's ID, so the ownership condition compares against a value the attacker chose. Neither the layout nor the hidden button protects the action.
>
> **The fix:** take identity from the verified session and keep the rule inside the write.
>
> 
>
```ts
// Data access layer
export async function deleteOwnPost(session: VerifiedSession, postId: string) {
  const result = await db.query(
    "DELETE FROM posts WHERE id = $1 AND author_id = $2",
    [postId, session.userId],
  );
  return result.rowCount === 1;
}
```
>
> The action verifies the session, then calls this function.
>
> **The test:** with real Postgres, user B attacks user A's post. Assert both the refusal and that the row still exists. As a positive control, A can delete it. Then remove the ownership condition, watch the test fail for that reason, and restore it.

> [!question] Problem 2: "The cookie is HttpOnly, so we're fine"  
> Comments are rendered with `dangerouslySetInnerHTML`. The session cookie is `HttpOnly; Secure; SameSite=Lax`, and state-changing requests check `Origin`. An admin views a malicious comment. Is the admin safe?

> [!check]- Answer & Why  
> **No.** The injected script runs at your origin. It cannot read the cookie, but the browser still attaches it to the script's requests. Those requests carry your own origin and are same-site, so both the `Origin` check and `SameSite` allow them.
>
> The DAL sees a real admin session and permits whatever that admin may do.
>
> **Fix the sink:** render comments as text. If formatting is required, sanitize with a maintained HTML sanitizer. Add a nonce-based CSP as a second line of defense.

> [!question] Problem 3: Three problems in one login  
> A login handler:
>
> 1. Returns "No such account" immediately for unknown emails.
> 2. Checks passwords using SHA-256 with a unique salt.
> 3. On success, attaches the user ID to the token the visitor already had before logging in.
>
> Name the risk in each and the repair.

> [!check]- Answer & Why
>
> 1. **Account enumeration.** The message and the timing both reveal which emails exist. Return the same response, and do comparable hashing work for unknown emails by checking against a dummy hash.
> 2. **Cheap offline guessing.** The salt prevents shared work, but SHA-256 is still fast. Use Argon2id or scrypt. Upgrade each hash when its owner next submits the correct password. Accounts that never log in keep the weak hash, so consider forcing a reset.
> 3. **Session fixation.** An attacker who planted or knows the earlier token gains the login's rights. Issue a fresh token and invalidate the old one.
>
> Also limit login attempts. Slow hashing does not do that for you, and repeated attempts consume server resources.

> [!question] Problem 4: A passing logout test  
> A test visits `GET /logout`, then asserts that the browser no longer has the session cookie. It passes. Are you satisfied?

> [!check]- Answer & Why  
> **No, for two reasons.**
>
> - **The test proves too little.** It only shows that one browser dropped its copy. Save the token first and confirm it can access protected data (positive control). Log out, replay the saved token, and assert that access is refused. Then disable the row deletion, watch the test fail, and restore it.
> - **The route uses the wrong method.** `GET` should not change state. `Lax` sends the cookie on top-level cross-site `GET` navigation, so another site could log the user out. Use a `POST` with CSRF protection.

### Novel Transfer Challenge

> [!question] The one-tap repair approval  
> A property app serves many landlords. When a tenant requests a repair, the landlord receives an email link:
>
> `GET /approve?token=<JWT>`
>
> The JWT holds `{ repairId, role: "admin" }` and lasts 7 days. Opening the link immediately approves the repair and the cost.
>
> Landlords want to keep approving from email without logging in. Find the flaws and redesign it. State what your design still cannot guarantee.

> [!check]- Answer & Why  
> **Flaws**
>
> - `GET` changes data. An email security scanner that opens links could approve the repair before the landlord reads the message.
> - The token grants a broad `admin` role that is not tied to a landlord or organization.
> - A stateless token cannot be revoked and can be replayed until `exp`.
> - Anyone holding a forwarded or leaked link can read the payload and use it.
>
> **Redesign**
>
> - Email a random 32-byte token. Store only its hash, with the repair ID, intended landlord, expiry, and `used_at`. Scope it to one repair and one action.
> - `GET` only displays a confirmation page. A `POST` performs the approval, with an origin check.
> - In one transaction, consume the link and approve the repair. Roll back both if either update affects no row.
>
> 
>
```sql
UPDATE approval_links SET used_at = now()
WHERE token_hash = $1 AND used_at IS NULL AND expires_at > now()
RETURNING repair_id, landlord_id;

UPDATE repairs r SET status = 'approved'
FROM buildings b
WHERE r.id = $1 AND r.status = 'pending'
  AND b.id = r.building_id AND b.landlord_id = $2;
```
>
> - The second statement checks, at the time of approval, that this landlord still owns the building.
> - Delete the link if the repair is cancelled or its price changes.
>
> **Tests:** expired link, reused link, two simultaneous submissions, a landlord who no longer owns the building, and a bare `GET` that must change nothing. Include one valid approval as the positive control.
>
> **Remaining limit:** whoever holds a live link is accepted. The app cannot tell the landlord from someone who received a forwarded email. A shorter lifetime narrows the risk. For expensive repairs, require a login, which changes the convenience requirement and should be agreed with the landlords.
