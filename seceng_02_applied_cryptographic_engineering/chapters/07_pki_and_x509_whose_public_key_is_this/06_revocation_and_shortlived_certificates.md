## Revocation and Short-Lived Certificates

**Refresher (ch07.it04):** a client rejects a certificate that is outside its validity period, or that is used beyond the authority its CA flag, path length and key-usage fields allow.

### Advance Organizer

Your checks so far answer one question: **was this certificate properly issued for this name and purpose, and is it in date?**

They do not answer a second one: **has something gone wrong since it was issued?** If a thief copies a server's private key, the certificate still has a valid signature, name and dates.

This unit uses these terms:

| Term | Plain meaning |
| --- | --- |
| **Revocation** | The CA announces that a certificate must no longer be trusted, even though it has not expired |
| **Serial number** | The ID number a CA gives each certificate it issues |
| **Cache** | A saved copy, kept for reuse instead of fetching again |
| **Exposure window** | How long a stolen key keeps being accepted |

This connects to two earlier units. In ch05.it07 you responded to a compromised key, and in ch06.it06 you revoked message keys. Here the problem is that **many clients** must each find out that a key has gone bad.

> [!question] Entry Prediction  
> The billing service connects to `ledger.internal.example`.
>
> - Monday 09:00: an attacker copies the ledger server's private key. The certificate has 89 days left.
> - Monday 10:00: the CA revokes that certificate, and the ledger server gets a new key and certificate.
> - Monday 10:06: the attacker intercepts billing's connection and presents the **old** certificate.
>
> Billing checks the chain, dates, authority, name and proof of key possession. Does billing accept the attacker? Commit to yes or no, with a reason.

> [!check]- Answer & Why  
> **Yes.** All five checks pass, and none of them asks whether the certificate was revoked. Giving the real server a new certificate does not change the old one. Unless billing does something more, the attacker can be accepted until the old certificate expires, 89 days after the theft.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two broken snippets

The helper names are illustrative and do not come from a real library.

**Broken snippet 1: nothing asks about revocation.**

```python
def accept_server(chain, expected_name, now):
    verify_signatures_to_root(chain)
    check_validity_periods(chain, now)
    check_authority_fields(chain)
    check_name(chain[0], expected_name)
    check_key_possession(chain[0])
    return True      # BUG: a revoked certificate passes all of these
```

**Broken snippet 2: it asks, but ignores silence.**

```python
def is_revoked(cert):
    try:
        status = ask_ca_status(cert.serial, timeout_seconds=2)
    except NetworkError:
        return False      # BUG: "no answer" is treated as "not revoked"
    return status == "revoked"
```

The author of snippet 2 wanted to avoid an outage when the CA's status service is down. But an attacker who can intercept billing's connections may also be able to **block the status request**. The check then disappears exactly when it is needed.

#### Representational: how a client can find out

There are two standard ways to publish revocation.

|  | **Certificate revocation list (CRL)** | **Online status check (OCSP, Online Certificate Status Protocol)** |
| --- | --- | --- |
| What the client gets | A list of revoked serial numbers | An answer about one serial number: good, revoked or unknown |
| Who vouches for it | A signature from the CA or its delegate | A signature from the CA or its delegate |
| How it ages | Carries an issue time and a next-update time | Carries a time window too |
| Can it be cached? | Yes | Yes |

The signature stops an attacker from **forging** an answer. It does not stop an attacker from **blocking** new answers, or from **replaying** an old "good" answer that is still accepted as fresh.

That gives the client a policy decision: what should happen when it cannot get a fresh, valid answer?

- **Soft-fail:** carry on and accept the certificate.
- **Hard-fail:** reject the connection.

```mermaid
sequenceDiagram
    participant B as Billing (client)
    participant X as Attacker with stolen key
    participant S as CA status service
    X->>B: Old certificate and proof of key possession
    B-xS: Status of this serial number?
    Note over X,S: Attacker blocks the request
    alt Soft-fail
        B->>X: Accepts and sends ledger data
    else Hard-fail
        B->>X: Rejects and closes the connection
    end
```

#### Representational: the other lever, lifetime

A **short certificate lifetime** means issuing certificates that expire after hours or days instead of months. A stolen key stops working with its certificate at expiry. The client needs no new information, only its ordinary date check and a correct clock.

The diagram compares four policies for the same theft. For the 24-hour case, the certificate was issued Monday 00:00.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 250" role="img" width="100%">  
<title>Exposure window under four policies (svg_diagram)</title>  
<g fill="currentColor" font-family="sans-serif" font-size="13">  
<text x="10" y="18" font-weight="bold">Exposure window (svg_diagram, not to scale)</text>  
<text x="200" y="42" text-anchor="middle">Theft 09:00</text>  
<text x="300" y="42" text-anchor="middle">Revoked 10:00</text>  
<text x="10" y="75">No check, 90-day cert</text>  
<rect x="200" y="62" width="430" height="18" opacity="0.35" />  
<text x="415" y="75" text-anchor="middle">accepted for 89 days</text>  
<text x="10" y="115">Soft-fail, status blocked</text>  
<rect x="200" y="102" width="430" height="18" opacity="0.35" />  
<text x="415" y="115" text-anchor="middle">accepted for 89 days</text>  
<text x="10" y="155">Hard-fail, 1 h freshness</text>  
<rect x="200" y="142" width="160" height="18" opacity="0.35" />  
<text x="370" y="155">rejected by 11:00 at the latest</text>  
<text x="10" y="195">24 h cert, no check</text>  
<rect x="200" y="182" width="260" height="18" opacity="0.35" />  
<text x="470" y="195">expires Tue 00:00</text>  
<text x="10" y="232">Shaded bar = time the attacker's certificate can still be accepted.</text>  
</g>  
<g stroke="currentColor" stroke-width="1" stroke-dasharray="4 4" fill="none">  
<line x1="200" y1="50" x2="200" y2="210" />  
<line x1="300" y1="50" x2="300" y2="210" />  
</g>  
</svg>

#### Abstract: the invariant rule

Name four times:

- $S$: the key is stolen.
- $R$: revocation is published.
- $E$: the certificate expires.
- $A$: the oldest status answer the client will accept, counted from when the CA issued it.

A client stops accepting the certificate no later than:

$$
T_{\text{reject}} = \begin{cases} \min(E,\ R + A) & \text{hard-fail with a freshness limit} \\ E & \text{soft-fail, fresh status blocked} \\ E & \text{no revocation check} \end{cases}
$$

The exposure window is $T_{\text{reject}} - S$.

The hard-fail bound holds because after $R + A$, any answer issued before the revocation is too old to use. Any answer fresh enough to use says "revoked". This assumes the client verifies the answer's signature, enforces $A$, and has a correct clock.

The soft-fail line assumes the client holds no earlier answer saying "revoked".

### First-Principles Mechanism & Misconceptions

#### Why revocation is hard

A certificate is a signed file, and clients verify it **without calling the CA**. That is useful, because connections still work when the CA is offline. It also means the CA cannot reach into copies of the certificate and change them.

Revocation is therefore **separate information** that each client must go and get.

#### Misconception: "Revocation takes effect everywhere immediately"

**Predict:** the CA revokes at 10:00. At 10:01, do all clients reject the certificate?

**Refute:** no.

- A client that never checks does not notice.
- A client holding a list fetched at 09:50 may keep using it until that list is too old.
- A soft-fail client whose request is blocked carries on.

**Repair:** revocation is a **publication**. Rejection happens client by client, when each one obtains the news and acts on it.

#### The fix, in code

```python
MAX_STATUS_AGE = 60 * 60      # A, in seconds

def require_not_revoked(cert, issuer_cert, crl, now):
    if crl is None:
        raise Reject("no revocation list")
    if not signed_by(crl, issuer_cert):
        raise Reject("list not signed by the issuer")
    if now - crl.issued_at > MAX_STATUS_AGE or now > crl.next_update:
        raise Reject("revocation list is stale")
    if cert.serial in crl.revoked_serials:
        raise Reject("certificate revoked")
```

Every path without good, fresh evidence ends in rejection. Intermediate CA certificates can be revoked too, so apply the check to each certificate below the root, using that certificate's issuer.

#### What each choice costs

| Choice | What you gain | What you pay |
| --- | --- | --- |
| Soft-fail | Status outages do not stop traffic | No protection against an attacker who blocks status |
| Hard-fail | Bounded exposure after revocation | A long status outage stops connections |
| Smaller $A$ | Faster rejection | Less tolerance for outages |
| Short lifetime | Bounded exposure even if nobody notices the theft | Constant replacement, and failures if new certificates cannot be obtained before the old ones expire |

Short lifetimes have a boundary. If the attacker **still has access to the server**, they can copy each new key too. You have to remove that access first.

A longer key does not help with any of this. A stolen 4096-bit key works as well for the thief as a shorter one. An encrypted connection does not help either if the other end of it is the attacker.

#### What real systems do

- **Defaults:** in Python's `ssl` module and the OpenSSL library beneath it, the default verification mode does not check revocation lists. Check your own library's behavior. [python](https://www.python.org/pipermail/python-checkins/2015-March/134789.html)
- **Browsers:** Chrome turned off online OCSP checks back in 2012. Firefox uses a compact local summary of revoked public certificates, with no network request while connecting. [feistyduck](https://www.feistyduck.com/newsletter/issue_121_the_slow_death_of_ocsp)[wolfssl](https://www.wolfssl.com/browser-grade-revocation-for-wolfssl-a-look-at-upki/?utm_source=rss&utm_medium=rss&utm_campaign=browser-grade-revocation-for-wolfssl-a-look-at-upki)
- **A large public CA:** Let's Encrypt moved to publishing revocation only through CRLs, and scheduled its OCSP service to shut down on August 6, 2025. [letsencrypt](https://letsencrypt.org/2024/12/05/ending-ocsp.html)[abetterinternet](https://www.abetterinternet.org/post/ending-ocsp)
- **Public website certificates:** the maximum lifetime is 200 days from March 15, 2026, then 100 days in 2027 and 47 days in 2029. Under the same industry rules, a certificate issued from March 15, 2026 counts as short-lived if it lasts 7 days or less, and revocation support for those is optional. [encryptionconsulting](https://www.encryptionconsulting.com/education-center/what-is-ca-b-forum/)[cabforum](https://cabforum.org/2025/04/11/ballot-sc081v3-introduce-schedule-of-reducing-validity-and-data-reuse-periods/BR-SC081v3-redlined.pdf)

Those last rules govern publicly trusted certificates. For internal services with a private CA, you choose the numbers yourself.

#### Worked example: choosing an internal policy

**Requirements** for billing connecting to the ledger:

1. A revoked key must be rejected within 1 hour.
2. A theft that nobody notices must stop working within 24 hours.
3. A 30-minute outage of the list server must not stop traffic.

| Step | Decision | Why |
| --- | --- | --- |
| 1 | Certificate lifetime of 24 hours | Requirement 2 has no revocation event, so only expiry can bound it |
| 2 | Add a revocation check | Lifetime alone allows up to 24 hours, which misses requirement 1 |
| 3 | Hard-fail | With soft-fail, an attacker who blocks the list removes the 1-hour bound |
| 4 | $A = 60$ minutes | This gives rejection by $R + 1$ hour |
| 5 | CA publishes every 5 minutes, billing fetches every 5 minutes | At the start of an outage, the cached list is at most about 10 minutes old |
| 6 | Check the outage | 10 minutes of age, plus 30 of outage, plus up to 5 until the next fetch, is 45 minutes, which is under 60 |

**Default for internal services:** start with short lifetimes. If the lifetime is longer than the exposure you can tolerate after revocation, add a hard-fail check against a cached signed list. Do not rely on soft-fail to meet a security deadline.

#### Faded example

A team uses 30-day certificates, a hard-fail CRL check and $A = 12$ hours. A key is stolen Tuesday 08:00 with 20 days left on its certificate. Revocation is published Tuesday 14:00.

> [!question] Complete steps 2 and 3
>
> 1. Identify the times: $S$ is Tue 08:00, $R$ is Tue 14:00, $E$ is 20 days after $S$.
> 2. Latest rejection time: ______
> 3. Longest exposure window: ______

> [!check]- Answer & Why  
> 2. $\min(E,\ R + 12\text{ h})$ is **Wednesday 02:00**.  
> 3. From Tuesday 08:00 to Wednesday 02:00 is **18 hours**. That is 6 hours before revocation was published plus 12 hours of allowed staleness. Shrinking $A$ cannot remove the first 6 hours. Faster detection or a shorter lifetime would be needed.

> [!question] Audit this change  
> To survive outages, a developer supplies the list this way and removes the age and next-update checks:
>
> 
>
```python
def current_list(cache):
    fresh = try_fetch_list()
    if fresh is None:
        return cache
    return fresh
```
>
> The code still rejects when the list is `None`. Is it hard-fail?

> [!check]- Answer & Why  
> **No.** Once any list is cached, a blocked fetch means that list is used forever. If it was issued before the revocation, the revoked certificate stays accepted until it expires. This is soft-fail in disguise. Caching is safe only with an enforced maximum age.

### Contrasting Cases

The theft and revocation times are the same as in the diagram.

| Case | Policy | Is the stolen key accepted at 12:00 Monday? | Deciding feature |
| --- | --- | --- | --- |
| **Example A** | Hard-fail, $A = 1$ h | No | Lists old enough to omit the revocation are refused |
| **Example B** | 24 h lifetime, no check | Yes, until Tue 00:00 | Only expiry ends trust |
| **Example C** | 1 h lifetime issued at 09:00, no check | No | The certificate expired at 10:00 |
| **Non-example** | New key and certificate on the real server, 90-day old certificate, no check | Yes | Replacing a certificate (rotation) does not revoke the old one |

Compare B and C: the mechanism is identical, and the lifetime sets the exposure. Compare A with the non-example: A changes what the **client** will accept, while the non-example changes only what the **real server** presents.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> From memory, explain why a correctly signed, unexpired, revoked certificate can still be accepted. Then give the latest rejection time under hard-fail.

> [!check]- Answer & Why  
> Revocation does not alter the certificate. It is separate information that the client must fetch and enforce. A client that does not check, or that soft-fails when blocked, sees a valid certificate. Under hard-fail with freshness limit $A$, rejection happens by $\min(E,\ R + A)$.

> [!question] 2. Discrimination  
> A key is stolen and **nobody ever notices**. Which helps: (a) a hard-fail CRL check on a 1-year certificate, or (b) a 24-hour certificate with no revocation check?

> [!check]- Answer & Why  
> **(b).** Without detection there is no revocation, so no list will ever contain the serial number. Expiry still arrives within 24 hours. This assumes the attacker cannot keep copying new keys.

> [!question] 3. Novel transfer  
> Warehouse scanners connect to an internal inventory server. The scanners often cannot reach any status service for two days, but they can reach the server, and their clocks are reliable. The server can reach the CA. A stolen server key must stop working within three days of the theft. Choose a policy.

> [!check]- Answer & Why  
> Use a server certificate with a **lifetime of at most three days**, replaced early enough that the server does not present an expired one. The scanners' ordinary date check enforces the deadline, even if the theft goes unnoticed. A hard-fail online check with a short freshness limit would stop scanners from working when disconnected. A soft-fail check could be blocked, so it could not guarantee the deadline.

> [!question] 4. Spiral link  
> In ch05.it07 and ch06.it06 you dealt with compromised keys. Why does destroying your own copy of a stolen server key not protect clients? How does certificate revocation differ from removing a message key ID from a verifier's accepted list?

> [!check]- Answer & Why  
> The thief has a separate copy, which you cannot destroy. Crypto-shredding helps make data unreadable when you control all usable copies of the needed key.
>
> Removing a key ID takes a key off an **allow-list**. Revocation adds a serial number to a **deny-list**, while the certificate's signature stays valid. In both cases each verifier must receive the update. A client that misses a revocation update keeps trusting unless it rejects stale information.

### Retention Anchors

**Primitives**

- **CRL:** a signed, dated list of revoked serial numbers.
- **Online status check:** a signed, dated answer about one certificate.
- **Soft-fail:** no usable answer means accept.
- **Hard-fail:** no usable answer means reject.
- **Short lifetime:** expiry limits exposure without needing detection.

**Causal edges**

- Attacker blocks status + soft-fail → accepted until expiry.
- Hard-fail + freshness limit $A$ → rejected by $R + A$ or expiry, whichever comes first.
- Smaller $A$ → faster rejection and less outage tolerance.
- Shorter lifetime → smaller exposure and more dependence on timely replacement.

**Refuted misconceptions**

- "Revocation is instant everywhere." Each client must learn of it and enforce it.
- "A new certificate cancels the old one." Rotation is not revocation.
- "We check revocation, so we are covered." Ask what happens when the check gets no fresh answer.

**Next Steps:** ch07.it07, Running a Private CA.
