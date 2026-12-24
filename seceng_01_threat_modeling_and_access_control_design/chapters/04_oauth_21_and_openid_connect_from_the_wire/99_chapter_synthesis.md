## Chapter 4 Synthesis: OAuth 2.1 and OpenID Connect from the Wire

### Cross-Unit Mental Model Map

Read it from top to bottom. Each arrow means "creates the need for" or "feeds into."

```mermaid
flowchart TD
    A["Password sharing gives an app the user's full power"] --> B["Delegate with limited tokens across four roles"]
    B --> C["Scopes and consent set a ceiling on actions"]
    B --> D["Code flow: code in the front channel, tokens in the back channel"]
    T["Client type: can it keep a secret?"] --> U["Decides client authentication and token storage"]
    U --> D
    U --> V["BFF keeps tokens on the server, so the cookie needs CSRF defense"]
    D --> E["Exact redirect URI controls where the code goes"]
    D --> F["state ties the callback to this browser session"]
    D --> G["PKCE ties the code to this flow"]
    D --> H["OIDC adds an ID token that says who logged in"]
    H --> I["nonce ties the ID token to this login"]
    H --> J["Identify the account by issuer plus subject"]
    J --> K["Many IdPs: bind each issuer to its tenant"]
    E --> L["Trustworthy session or token"]
    F --> L
    G --> L
    I --> L
    K --> L
    V --> L
    C --> M["Decision on every request: valid token, scope, user permission, tenant, object"]
    L --> M
    M --> N["Revocation: expiry alone, or a server-side state check"]
```

### Side-by-Side Discrimination Table

**The three "tie it together" values.** These are not alternatives to choose between. Each closes a different gap.

| Value | Who checks it | What it ties together | If missing or wrong |
| --- | --- | --- | --- |
| `state` | Client, at the callback | Callback ↔ browser session | A forged callback can log the victim into the attacker's account |
| PKCE | Authorization server, at the token endpoint | Code ↔ the flow that requested it | A stolen or swapped code can be redeemed |
| `nonce` | Client, inside the ID token | ID token ↔ login attempt | An ID token from another login can be accepted |

**Other pairs that are easy to mix up**

| Pair | Use the first for | Use the second for | Failure when confused |
| --- | --- | --- | --- |
| ID token vs. access token | Telling the client who logged in | Calling an API | One app's login token opens another system's data |
| Scope vs. user permission | Limiting what the app was delegated | Limiting what the person may do | The app or user gets more than intended |
| Exact redirect URI vs. `state` | Controlling where responses go | Checking who started the flow | One gap stays open while the other looks fixed |
| Client secret vs. PKCE | Proving which client is calling | Proving the code belongs to this flow | Your own backend redeems an injected code |
| Public vs. confidential client | Code the user can inspect | A server that can protect a credential | An embedded "secret" is copied |
| Token in browser vs. BFF | Designs that accept script access to tokens | Keeping tokens out of script's reach | Treating a BFF as a cure for XSS |
| `iss` + `sub` vs. email | Identifying the account | Display and contact | A reassigned or falsely asserted email takes over an account |
| Grant revocation vs. token expiry | Stopping new tokens | Ending an old self-contained token | Assuming access stopped when it has not |

### Interleaved Practice Set

Write your answer before opening each one.

> [!question] Problem 1: The lunch poll and the payslips  
> A company's payroll API accepts any unexpired JWT signed by the company IdP. A lunch poll app uses the same IdP for sign-in.
>
> 1. The lunch poll's developer takes Ana's ID token and calls the payroll API. What happens, and why?
> 2. After you fix that, Ana uses a proper access token with `payslips.read` to request Ben's payslip. What must stop her?

> [!check]- Answer & Why
>
> 1. **The call succeeds.** The signature and expiry are fine, but nobody asked who the token was for. Its audience is the lunch poll. The payroll API must require the expected issuer, its own audience, an access token rather than an ID token, and a valid lifetime.
> 2. **An object-level permission check.** `payslips.read` names a kind of action, not whose payslips. The API must check that Ana may read this particular record, within the right tenant.
>
> **Why it matters:** fixing authentication of the token does not fix authorization of the request.

> [!question] Problem 2: "But we have a client secret"  
> A server-side web app uses the code flow with a client secret, but no `state` and no PKCE. An attacker gets a code for **their own** account, stops before it is redeemed, and lures the victim's browser to the app's real callback with that code.
>
> What happens? Would the client secret or exact redirect URI matching stop it? What would?

> [!check]- Answer & Why  
> The victim is signed in as the attacker. Anything the victim then uploads or types lands in the attacker's account.
>
> - **The client secret does not help.** Your own backend redeems the code and supplies the secret for the attacker.
> - **Exact matching does not help.** The browser went to the genuine registered address.
> - **What helps:** a random `state` saved in the starting session, required, and used once. Add PKCE with a fresh verifier per session, enforced by the provider. Reject any callback when this session has no pending flow.

> [!question] Problem 3: Ten minutes before offboarding  
> A single-page app keeps tokens in browser storage. Access tokens are one-hour JWTs that the API validates locally. After an XSS bug is found, the team moves to a BFF.
>
> 1. What does the BFF fix, and what does it leave open?
> 2. An access token was issued at 9:50 and copied by an attacker. At 10:00 you revoke the grant. When does that token stop working?

> [!check]- Answer & Why
>
> 1. The BFF keeps tokens away from page script, so new tokens cannot be copied from the browser. Hostile script can still send requests **through** the page using the user's session. You must still fix the XSS, add CSRF defense for the cookie, and authorize every request at the API. Moving the design also does not cancel tokens already stolen.
> 2. At **10:50**, ignoring any allowed clock skew. Revoking the grant stops new tokens, but the API never asks about the old one. To stop it sooner, the API must check server-side revocation state.

> [!question] Problem 4: Every check passes  
> A multi-tenant product lets each customer connect its own IdP. After validating the ID token, it finds the user by `email` and takes the tenant from the URL. Tenant B's IdP administrator issues a token containing a Tenant A employee's email.
>
> Which token and flow checks fail? What should change?

> [!check]- Answer & Why  
> **Possibly none of them fail.** B's signature is valid, the issuer really is B, the audience is your app, and B can echo the correct `nonce`. `state` and PKCE can pass too. The flaw is in what your app **believes** the token is allowed to say.
>
> - Take the tenant from your stored binding for the connection used, not from the URL.
> - Look up the user by `(connection, sub)`, never by email.
> - Fix the session to that tenant, and scope every query and action to it.
>
> Because there are several IdPs, also verify which issuer returned the authorization response (or use a distinct redirect URI per issuer) before sending the code anywhere. That closes a separate mix-up attack.

### Novel Transfer Challenge

> [!question] The scheduling assistant  
> You are reviewing an AI assistant sold to several veterinary clinic chains.
>
> - Staff sign in through their chain's IdP, and the app finds them by email.
> - "Connect calendar" sends them to a calendar provider with `state` set to their internal user ID. The callback stores the tokens under whichever ID `state` names.
> - The app requests `calendar.full` (read, create, delete, share), although it only needs to read availability and create events.
> - The AI model calls a tool `get_calendar(user_id)`, choosing `user_id` from the conversation. The backend uses that user's stored token.
> - To offboard someone, the chain disables them in its IdP. Nightly jobs keep preparing schedules.
>
> Find at least four flaws. For each, give the path to harm and a fix. Then state one invariant the design must keep.

> [!check]- Answer & Why
>
| Flaw | Path to harm | Fix |
| --- | --- | --- |
| Lookup by email | One chain's IdP asserts another chain's employee | Link by `(connection, sub)` and bind each connection to one tenant |
| User ID as `state` | An attacker sends a victim a connect link carrying the attacker's ID. The victim approves, and their calendar is attached to the attacker | Random, single-use `state` tied to the session, plus PKCE. Store tokens under the session's user |
| Overbroad scope | A bug or stolen token can delete or share calendars | Request the narrowest scopes the provider offers for reading availability and creating events |
| Model picks `user_id` | A chat message, or hidden text in an event, steers the tool to someone else's calendar | Take user and tenant from the server's own record. Check any request for a colleague's availability in code |
| Offboarding only at the IdP | App sessions, calendar tokens and nightly jobs carry on | Send deprovisioning to the app, end sessions, revoke grants, delete tokens, and check the user is active before each job |
>
> **The new idea here:** treat the model's tool arguments like values returning through a browser. They are untrusted input. The model may *ask* for an action, but your code decides whether it is allowed.
>
> **Nightly jobs** have no user at the keyboard, so your own policy must say which tenants, users and actions each job may touch.
>
> **One good invariant:** every calendar read or write is for a currently active user, within their own tenant, using a calendar that they connected themselves, for an action the policy allows.
