## Chapter 3 Synthesis: Tokens: Signed Claims, Validation, and Revocation

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    LOGIN["User signs in"] --> ISS["Issuer"]
    ISS -->|"signs claims"| AT["Access token: bearer JWT"]
    ISS -->|"issues"| RT["Refresh token: shown only to the issuer"]

    AT -->|"travels, gets written down"| LEAK["A copy leaks"]
    LEAK --> REPLAY["Anyone holding the copy can replay it"]

    AT --> VAL["Service validates: allowed algorithm and key, signature, iss, aud, purpose, exp, required claims"]
    REPLAY --> VAL
    VAL -->|"a check fails"| REJECT["Reject"]
    VAL -->|"all checks pass"| REV["Read revocation state, if this service has any"]
    REV -->|"revoked or too stale"| REJECT
    REV -->|"not listed"| AUTHZ["Authorize this action, object and tenant"]
    AUTHZ -->|"denied"| REJECT
    AUTHZ -->|"allowed"| ACT["Action runs"]

    EVENT["Logout, firing or theft report"] -->|"must change"| STATE["State the service reads"]
    STATE --> REV
    EVENT -->|"must block renewal"| ISS

    RT -->|"rotates on each use"| REUSE{"Spent token presented again?"}
    REUSE -->|"yes"| FAMILY["Revoke token family"]
    FAMILY -->|"stops new tokens"| ISS

    LIFE["Lifetime plus leeway"] --> WINDOW["Exposure window"]
    CACHE["Age of cached revocation answers"] --> WINDOW
    WINDOW -->|"how long new checks still accept"| REV
    ACT -->|"long job or open stream"| RECHECK["Keeps running unless it checks again"]
```

Read the map as one question asked twice: **will this request be accepted**, and **for how long after we change our minds?**

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure if you swap them |
| --- | --- | --- | --- |
| **Decode** vs **verify** | Inspecting claims while debugging | Making any decision based on claims | An invented payload is trusted |
| **Valid token** vs **authorized action** | Establishing who the caller is | Deciding what this caller may do now, to this object | One tenant reads another's data |
| **`aud` check** vs **purpose check** | Asking "is this meant for my service?" | Asking "is this the right kind of token for this use?" | Another service's token, or an email-link token, gets in |
| **Expiry** vs **revocation** | Every token needs a built-in end | Access must end before that | A fired user keeps access until `exp` |
| **`jti` denylist** vs **per-user token version** | Killing one specific token | Killing all of one user's older tokens | Other stolen tokens survive, or you log out more than intended |
| **Local validation** vs **introspection** | A window of lifetime plus leeway is acceptable | The service needs a fresher answer from the issuer | Missed deadline, or an unnecessary dependency on the issuer |
| **Access token** vs **refresh token** | Calling a service | Asking the issuer for new tokens | A long-lived credential is spread across many services |
| **Family revocation** vs **access token revocation** | Stopping further renewal from one login | Stopping tokens already issued | The thief's current access token keeps working |
| **Poll interval** vs **enforced maximum age** | Describing how often you *try* to refresh | Stating what you can *guarantee* | A failed fetch leaves old data in use indefinitely |

### Interleaved Practice Set

> [!question] Problem 1: The pasted ticket  
> A support engineer pastes a live access token into a ticket. Its payload is:  
> `iss: auth.example`, `sub: user-41`, `aud: docs-api`, `tenant: blue`, `exp: 10 minutes from now`
>
> `billing-api` trusts the same issuer. It verifies the signature, `iss` and `exp`, but not `aud`.
>
> 1. What can a ticket reader learn?
> 2. Can they change `tenant` to `red`?
> 3. What happens if they send the unchanged token to `billing-api`?
> 4. The user clicks "log out." Is the problem solved?

> [!check]- Answer & Why
>
> 1. **Everything in the payload.** Decoding needs no key.
> 2. **Not successfully** at a service that verifies the signature with a properly restricted algorithm and key. The edit breaks the signature.
> 3. **It passes validation.** The signature is good, the issuer is trusted and the token is unexpired. Authorization may still refuse the action, but the `aud` check that should have stopped the request is missing.
> 4. **Only for services that read something the logout changed.** Deleting the browser's copy does nothing to the ticket's copy. Without a revocation check, the copy works until `exp` plus any leeway.
>
> Deleting the ticket text is worthwhile, but you cannot know who already copied it.

> [!question] Problem 2: Two paths, one deadline  
> Access tokens live **900 s** and leeway is **60 s**. Refresh is blocked the moment a user is removed, and the revocation list updates at once.
>
> - **Path A:** a gateway caches revocation answers for 120 s. A service behind it caches the gateway's answer for another 300 s.
> - **Path B:** a second service validates tokens locally with no revocation check.
>
> Assume both paths check expiry and all cache refreshes succeed.
>
> 1. What is the worst-case window for each path, and for the system?
> 2. Does the system meet a 600 s cutoff?
> 3. With at most 2 revocations per second, how large can a `jti` denylist need to be?

> [!check]- Answer & Why
>
> 1. **Path A:** caches in series add, so 120 + 300 = 420 s. Expiry would allow up to 960 s, so the bound is min(960, 420) = **420 s**.  
>    **Path B:** 900 + 60 = **960 s**.  
>    **System:** services side by side take the largest, so **960 s**.
> 2. **No.** Improving Path A changes nothing. Either give Path B a revocation check with an enforced maximum age of at most 600 s, or shorten the lifetime to at most 540 s so that 540 + 60 = 600.
> 3. N ≤ r × (L + ℓ) = 2 × 960 = **1,920 entries**.
>
> These figures cover new checks only. An export already running needs its own recheck or time limit.

> [!question] Problem 3: The thief moves first  
> A thief copies refresh token R1. Rotation and reuse detection are on. Access tokens live 15 minutes with 30 s leeway.
>
> - **09:00:** the thief presents R1 and receives R2 and access token A.
> - **09:05:** the real app presents R1.
>
> 1. What happens at 09:05?
> 2. At 09:06, can the thief use R2? Can the thief use A?
> 3. What changes if the real app never returns?

> [!check]- Answer & Why
>
> 1. R1 is spent, so this is **reuse**. The issuer revokes the token family.
> 2. **R2 is refused**, because it belongs to the revoked family. **A still works until 09:15:30** at any service that only validates it locally. To cut it off sooner, services must read revocation state that covers A.
> 3. **No second presentation means no detection.** The thief can keep rotating until something else ends the family, such as a maximum family age or a manual revocation.
>
> Note that the issuer cannot tell from reuse alone which presenter was the thief. That is why the whole family goes.

> [!question] Problem 4: Dana leaves  
> Dana is removed, with a 5-minute cutoff requirement. The team bumps her per-user token version.
>
> - The main API checks the version on every request, with no caching.
> - A report service verifies her JWTs locally (lifetime 1 hour, leeway 60 s).
> - A nightly script uses an API key Dana created. The key never expires and is not tied to her token version.
>
> Where does the requirement fail? Does the version bump affect her colleague Lee?

> [!check]- Answer & Why
>
> - **Main API, user tokens:** meets the requirement for new requests, assuming the bump happens in time.
> - **Report service:** fails. A token may be accepted for up to **61 minutes**, because the service never reads the version. Add the check, or make lifetime plus leeway at most 5 minutes and block renewal.
> - **API key:** fails with **no bound**. Anyone holding it keeps its authority. Revoke it now. Going forward, give keys an owner and a maximum age, and include them in offboarding.
> - **Lee:** unaffected. Only Dana's version number changed.
>
> The trap is treating "we bumped the version" as the outcome. The outcome is what each service **reads** before it accepts a request.

### Novel Transfer Challenge

> [!question] The offline lab  
> A research lab issues visiting researchers a signed QR pass. Door readers and a microscope console verify it without contacting the issuer.
>
> - Pass lifetime is **24 h** and leeway is **5 min**.
> - Devices try to fetch a signed revocation list every **10 min**. If the fetch fails, they keep using the old list.
> - One device's clock runs **8 min slow**.
> - The microscope does not check `aud`, so it accepts door passes.
> - A microscope session runs until the researcher logs out.
>
> **Requirement:** within **1 hour** of removal, a researcher can no longer open doors *or keep operating* the microscope. Removal immediately blocks new passes and updates the issuer's list.
>
> 1. Find the traces that break the requirement or grant unintended access.
> 2. What is the current worst-case window for *new* checks?
> 3. Design a fix and show the arithmetic.
> 4. At up to 3 revocations per hour, how big can the denylist need to be?
> 5. What risk remains if someone photographs a QR pass?

> [!check]- Answer & Why  
> **1. Breaking traces**
>
> - A device loses its network, the researcher is removed, and the device keeps trusting the old list.
> - The researcher starts a microscope session, is removed, and never logs out.
> - A door-only visitor presents a door pass to the microscope, which accepts it. This is unintended access even without any removal.
>
> **2. Current window**  
> If fetches keep failing, only expiry helps: 24 h + 5 min + 8 min = **24 h 13 min** on the slow device. The 10-minute poll guarantees nothing. A running session has **no bound**.
>
> **3. One workable design**
>
> - Each device **refuses access** if its list is older than M = 30 min, judged from the issue time signed into the list.
> - The slow clock underestimates that age by 8 min, so new checks are bounded by 30 + 8 = **38 min**.
> - The microscope rechecks running sessions every 10 min and locks safely on failure: 38 + 10 = **48 min**. This is within the hour.
> - Require the correct `aud` on every device, and separately authorize this researcher for this instrument.
> - Monitor failed fetches and clock drift. Failing closed protects access control but can lock out legitimate users during an outage, so plan a supervised fallback.
>
> If removal could take some time to reach the issuer, that delay counts too. This design leaves at most 12 minutes for it.
>
> **4. Denylist size**  
> Retention must cover the slow clock: 24 h 13 min ≈ 24.22 h. Then 3 × 24.22 ≈ 72.7, so planning for **73 entries** is enough.
>
> **5. Photographed pass**  
> The pass is a **bearer token**, so the photo may work as well as the original until expiry or revocation. A signature does not show who is holding it. Narrow permissions and a shorter lifetime reduce the damage. A second check of the holder, such as a PIN or staff ID, makes the photo alone insufficient.
