---
deck: Learning::seceng_01_threat_modeling_and_access_control_design
tags: [weave, ch04]
status: draft
---

Q: [Ch04 / Delegation] Why does giving a third-party app your password break least privilege, even if the app only means to read one thing?
A: Its requests look like yours to the resource server, so it gets all your power.
Extra: A limited token gives the resource server a boundary it can enforce.

---

Q: [Ch04 / Four Roles] The authorization server issued a valid token, and the client now asks to delete invoice 42. Which role decides whether this request proceeds?
A: The resource server, which checks this action on this object.
Extra: A valid token is an input to the decision, not the decision itself.

---

Q: [Ch04 / Revocation] An API validates JWTs by signature and claims only. The user disconnects the app. What happens to an already issued access token?
A: It keeps working until it expires.
Extra: Immediate revocation needs server-side state; a short lifetime only narrows the window.

---

Q: [Ch04 / Threat Modeling] A design review concludes, "We use OAuth, so access control is threat-modeled." What work is still missing?
A: State the invariant that must hold, then search for a path that breaks it.
Extra: A protocol supplies mechanisms, not your system's definition of who may reach what.

---

Q: [Ch04 / Scopes] An app holds `invoices:write`, but the user it acts for is a read-only viewer. Should a write succeed?
A: No. The scope cannot give the app authority the user lacks.
Extra: A scope is a ceiling on delegation; the API must still check the user's current permission.

---

Q: [Ch04 / Scopes] An admin grants an app only `invoices:read`. The app tries to delete an invoice the admin could delete. Allow or deny?
A: Deny. The action was never delegated.
Extra: Effective authority must satisfy both the grant and the user's permissions, within the right tenant.

---

Q: [Ch04 / Scope Meaning] The consent screen says "Read your profile," but the API also accepts `profile:read` on a bulk export endpoint. What has the user actually delegated?
A: Bulk export too.
Extra: A scope's real meaning is the API's endpoint mapping, not its name or consent text.

---

Q: [Ch04 / Service Accounts] A nightly job calls an API with no user involved. With no user permissions to cap it, what must limit it?
A: A policy defined for the program itself.
Extra: Without one, the scope is the only remaining ceiling and may be far too broad.

---

Q: [Ch04 / Code Flow] The browser must carry something back to the client. Why send an authorization code instead of an access token?
A: The front channel is observable, so it should carry only a short-lived, single-use value that is exchanged over the back channel.
Extra: The exchange adds a point where the server can check the client and the flow.

---

Q: [Ch04 / Client Authentication] Why can't `client_id` alone prove which confidential client is redeeming a code?
A: It is visible in the front channel, so anyone can copy it.
Extra: A confidential client authenticates at the token endpoint with a credential such as a secret.

---

Q: [Ch04 / Single-Use Codes] Why can't an authorization server enforce single-use codes with a purely self-contained code?
A: It must remember which codes have already been redeemed.
Extra: A valid signature looks just as valid the second time.

---

Q: [Ch04 / TLS Boundary] A code travels only over HTTPS. How can it still leak?
A: It is exposed at the endpoints, for example in browser history or server logs.
Extra: TLS protects data in transit, not what either end records.

---

Q: [Ch04 / PKCE] Why can the code challenge safely appear in the front channel?
A: It is a SHA-256 hash of a random verifier, so seeing it does not reveal the verifier.
Extra: This depends on using `S256` and a high-entropy verifier.

---

Q: [Ch04 / PKCE] What attack becomes possible if a client reuses one verifier across logins?
A: A verifier learned from one session can redeem a code bound in another.
Extra: A fresh verifier per login is what ties each code to one flow instance.

---

Q: [Ch04 / Code Injection] An attacker puts a victim's stolen code into the attacker's own session at your web app. Why doesn't the app's client secret stop the exchange?
A: Your own backend attaches the secret and redeems the code for the attacker.
Extra: PKCE stops it because the attacker session's verifier does not match the victim code's challenge.

---

Q: [Ch04 / PKCE Downgrade] When must an authorization server require a `code_verifier` at the token endpoint, and when must it refuse one?
A: Require it if the authorization request had a challenge; refuse it if there was none.
Extra: Server-side enforcement stops someone from removing one half of PKCE to bypass it.

---

Q: [Ch04 / PKCE Boundary] An access token is copied from an application log. Does PKCE limit its use?
A: No. PKCE protects only the code-for-token exchange.
Extra: Token theft needs other controls, such as redaction, short lifetimes, or sender-constrained tokens.

---

Q: [Ch04 / Redirect URIs] The authorization server accepts any redirect URI under your domain, and one page there is an open redirect. What can an attacker obtain?
A: The victim's authorization code, forwarded to the attacker's site.
Extra: Exact full-string matching keeps codes from being delivered to unintended pages.

---

Q: [Ch04 / PKCE vs Redirect URI] An attacker builds the authorization request, gets the victim to approve it, and captures the code through loose redirect matching. Why doesn't PKCE help?
A: The challenge is the attacker's, so the attacker's flow holds the matching verifier.
Extra: PKCE binds a code to who built the request, not to who approved it.

---

Q: [Ch04 / Exact Matching vs state] What does exact redirect matching control that session-bound `state` does not?
A: Where the authorization server may send the code.
Extra: `state` controls something else: whether this browser session started the flow now returning.

---

Q: [Ch04 / state Validation] A callback runs `if state and state != session.state: reject`. How is it bypassed?
A: Omit `state`, and the check is skipped.
Extra: A security check must require the value, match it to the session, and consume it once.

---

Q: [Ch04 / Login CSRF] A victim's browser is tricked into completing a login with the attacker's code. Why is this harmful if the attacker gains none of the victim's data at that moment?
A: The victim may then enter data or link resources into the attacker's account.
Extra: The broken property is that the session's identity was not chosen by its user.

---

Q: [Ch04 / SameSite and Callbacks] Why doesn't `SameSite=Lax` block a forged OAuth callback?
A: The callback is a top-level GET navigation, which still sends Lax cookies.
Extra: The application must tie the callback to a pending flow in that session.

---

Q: [Ch04 / Public Clients] A mobile app ships with an embedded client secret. Is it a confidential client?
A: No. Users can extract the secret, so it is a public client.
Extra: Confidentiality depends on who can read the credential, not on calling it a secret.

---

Q: [Ch04 / BFF] Hostile script runs in a page backed by a BFF. What can it still do without reading any token?
A: Send requests that act with the user's session.
Extra: A BFF prevents token theft, not XSS acting through the page.

---

Q: [Ch04 / BFF Tradeoff] Moving tokens out of the browser and using a session cookie creates which new defense requirement?
A: CSRF protection.
Extra: The browser attaches cookies automatically, so another page may cause them to be used without reading them.

---

Q: [Ch04 / Site vs Origin] Attacker-controlled `evil.example.com` posts to your BFF at `app.example.com`. Does `SameSite=Strict` withhold the session cookie?
A: No. Both hosts belong to the same site.
Extra: Use an origin-level check or a CSRF token, because different origins can be same-site.

---

Q: [Ch04 / Implicit Grant] What exposure does the authorization code flow remove by replacing the implicit grant?
A: Access tokens delivered in a URL, where history and scripts can reach them.
Extra: The code flow returns tokens from the token endpoint instead of the redirect.

---

Q: [Ch04 / ID vs Access Token] An ID token and an access token come from the same issuer and signing key. Which claim check keeps an API from confusing them?
A: Audience: the access token must be meant for this API; the ID token is meant for the client.
Extra: A good signature proves who signed, not what the token is for.

---

Q: [Ch04 / Token Substitution] Your client logs a user in because it received a working access token. What can a malicious second app do with a token that user granted to it?
A: Present it to your client and sign in as that user.
Extra: An access token permits API calls; it is not proof of a login to your client.

---

Q: [Ch04 / nonce vs state] `state` ties a callback to a browser session. What does `nonce` tie to the login attempt?
A: The ID token.
Extra: Without the nonce check, an ID token from a different login can be accepted.

---

Q: [Ch04 / Identity Key] Why should a local account be keyed by issuer and subject rather than email?
A: Email can be changed or reassigned, letting a new holder inherit the account.
Extra: `sub` is meaningful only with its issuer, and may differ between applications.

---

Q: [Ch04 / Session Lifetime] The IdP disables an employee an hour after they signed in to your app. Is your app's session automatically over?
A: No. It lasts until your app expires or revokes it.
Extra: Login is a past event; ongoing access needs your own session and revocation policy.

---

Q: [Ch04 / Cross-Tenant Takeover] Tenant A controls its own IdP, and your app links SSO logins to existing accounts by email. How does A reach tenant B?
A: Its IdP asserts a tenant B user's email and is logged into that account.
Extra: Link by `(connection, sub)` and limit each connection to its own tenant.

---

Q: [Ch04 / Key Isolation] What breaks if signing keys from all customer IdPs share one cache searched by `kid`?
A: One IdP can sign tokens claiming to be another and pass verification.
Extra: Select keys from the pinned issuer of the expected connection.

---

Q: [Ch04 / Shared Issuer] Several customer organizations use the same `iss`. What must be checked to bind a login to the right tenant?
A: The IdP's organization value, against your stored binding for that tenant.
Extra: Here a correct issuer shows the provider, not the customer organization.

---

Q: [Ch04 / IdP Mix-up] A client supports several authorization servers. What must it establish about a returned code before sending it to any token endpoint?
A: That it came from the server this flow started with.
Extra: Otherwise the code can be sent to the wrong server; a validated response `iss` is one defense.

---

Q: [Ch04 / Tenant-Bound Session] A user belongs to tenants A and B and signs in through A's IdP. Why shouldn't the session open B?
A: A's IdP has authority to authenticate only for A.
Extra: Otherwise a weaker or hostile IdP gains every membership linked to that user.

---

Q: [Ch04 / IdP Blast Radius] If a customer's IdP lies about everything, what should be the most it can reach?
A: Only that customer's own tenant.
Extra: Impersonating its own users is accepted trust that token validation cannot remove.

---

Q: [Ch04 / Verification Keys] A service reads `iss` from an unverified token, fetches keys from that URL, and verifies the signature. What is the flaw?
A: The sender chooses who judges the token.
Extra: Accept only a preconfigured issuer before using its discovery data or keys.

---

Q: [Ch04 / Tenant Source] After login, an API takes the tenant ID from a request header and queries it. What should decide the tenant instead?
A: The server's own session or membership record.
Extra: A client may request a tenant, but the server must authorize that choice.

---

Q: [Ch04 / Composed Checks] A callback passes both `state` and PKCE checks. Why can it still log someone into the wrong account?
A: Neither check governs how the authenticated identity is mapped to a local account.
Extra: Browser, flow, issuer, identity, tenant, and data each need their binding on every path.
