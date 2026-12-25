## Audit Drill: Broken Certificate Validation

### Advance Organizer

**Goal.** Given unfamiliar connection code, you will find where it accepts a server it should reject, fix it, and write the whole accept-or-reject decision from memory.

**When this applies.** Use it whenever code opens an HTTPS or other TLS connection and contains any trust setting, custom check, or pin.

**Refreshers**

- **Failing closed:** if a security check fails, errors, or cannot finish, the answer is "no".
- **Name matching:** the name *you* intended to call must match a Subject Alternative Name (SAN) entry in the server's certificate.
- **Revocation:** a certificate can be withdrawn before it expires, and short lifetimes limit how long a bad one stays usable.

**Three terms for this unit**

- A **callback** (or **hook**) is a function you hand to a library, which the library calls later.
- The **handshake** is TLS's setup exchange before any application data flows. It stays a black box here.
- A **self-signed certificate** is signed with its own key. Anyone can create one with any name written inside.

---

> [!question] Entry Prediction  
> A developer adds "extra safety" to a client. The library uses **whatever this function returns** as its final verdict. `lib_ok` is the library's own conclusion.
>
> 
>
```python
def extra_check(cert, lib_ok):
    if cert.organization == "Example Corp":
        return True
    return lib_ok
```
>
> An attacker in the middle presents a self-signed certificate with organization "Example Corp". Accept or reject? Why?

> [!check]- Answer & Why  
> **Accept.** The library correctly concluded `lib_ok = False`, but the function never consulted that answer. The attacker typed "Example Corp" into their own certificate.
>
> The intent was "the library's check **and** mine". The code means "the library's check **or** mine". The connection is still encrypted, but it is encrypted *to the attacker*. A longer encryption key would not help.

---

### Conceptual Why + Worked Example

#### A callback can widen trust

"A custom callback can only add checks" is false. What a hook does depends on the library's contract.

| Library says | Meaning | Can it accept what the default rejects? |
| --- | --- | --- |
| **Add** | Runs after default checks pass, and may only reject | No |
| **Override** | Your return value can overrule a failure | **Yes** |
| **Replace** | Your code runs *instead of* a default check | **Yes** |

The same idea as a truth table:

| Library passes? | Your check passes? | `lib OR mine` | `lib AND mine` |
| --- | --- | --- | --- |
| yes | yes | accept | accept |
| yes | no | accept | reject |
| no | yes | **accept (hole)** | reject |
| no | no | reject | reject |

An added restriction always has the **AND** shape.

#### Real hooks to recognize

| Code you may see | Effect |
| --- | --- |
| Python `requests`: `verify=False` | Turns certificate validation off |
| Python `ssl`: `CERT_NONE` | Turns chain validation off |
| Python `ssl`: `check_hostname = False` | Turns name checking off |
| OpenSSL verify callback | **Override:** returning 1 ignores the reported error |
| Java `HostnameVerifier` (`HttpsURLConnection`) | **Override:** returning `true` rescues a name mismatch |
| Java custom `X509TrustManager` | **Replace:** your code becomes the chain check |
| Node `checkServerIdentity` | **Replace:** your code becomes the name check |
| Node `rejectUnauthorized: false` | Proceeds despite validation errors |
| Go `VerifyPeerCertificate`, normal settings | **Add** |
| Go `InsecureSkipVerify: true` plus that callback | **Replace:** your callback is the only certificate check |

#### Worked example: the payments client

This hook follows the OpenSSL style. The library calls it while checking the chain, where `depth 0` is the server's own (**leaf**) certificate. The library already knows the expected host name and reports failures through `lib_ok` and `lib_error`. **The return value is the verdict.**

```python
# BROKEN: do not copy
def on_verify(cert, depth, lib_ok, lib_error):
    try:
        if depth == 0:
            if "payments.example.com" in cert.subject_text:   # A
                return True                                   # B
        if lib_error == "certificate has expired":
            log.warning("expired, continuing")
            return True                                       # C
        return lib_ok
    except Exception as e:
        log.warning("verify problem: %s", e)
        return True                                           # D
```

**Step 1: Find who decides.** The hook's return value does. *Why first:* a secure default elsewhere means nothing if this function can overrule it.

**Step 2: Classify it.** Override. *Why:* this tells you that every `True` is a potential bypass.

**Step 3: Trace every way to accept.** Check each `return True`, each error handler, and each log-and-continue. *Why:* attackers need only one path.

**Step 4: Name an attacker for each path.** This turns "looks odd" into a demonstrated flaw.

| Path | Flaw | What gets through |
| --- | --- | --- |
| A→B | Substring test on the wrong field, overriding errors | A self-signed certificate containing the text. Also a genuine CA-issued one for `payments.example.com.attacker.net` |
| C | Expiry ignored | Someone holding the key of an old, expired certificate for this name, perhaps from a forgotten backup |
| D | Swallowed error | A certificate that makes the code crash. If `subject_text` is `None`, line A raises an error and D accepts |

**Step 5: Fix by deleting.** The default already does the job, so remove the hook.

```python
import socket, ssl

HOST = "payments.example.com"            # chosen by us, never read from the peer

ctx = ssl.create_default_context()       # requires a trusted chain and a name match
raw = socket.create_connection((HOST, 443), timeout=5)
conn = ctx.wrap_socket(raw, server_hostname=HOST)   # raises if validation fails
```

For a company's private certificate authority (CA), change **which roots are trusted**, not whether checking happens: `ssl.create_default_context(cafile="corp-root.pem")` trusts the roots in that file.

**Step 6: Test the rejections.** A successful connection proves little, because accept-all code also connects. Confirm failure for a self-signed certificate, a wrong name, an expired certificate, a chain through a non-CA certificate, and a certificate issued for the wrong purpose.

#### The ordered validation decision

Before connecting, **you** fix two inputs: the expected name and the trusted roots. Then every check below must pass.

```mermaid
flowchart TD
    S["Caller fixes expected name and trusted roots"] --> A{"1. Path from leaf to one of OUR roots?"}
    A -->|yes| B{"2. Every issuer signature verifies?"}
    B -->|yes| C{"3. Within validity period?"}
    C -->|yes| D{"4. Each issuer allowed to be a CA, within path length?"}
    D -->|yes| E{"5. Leaf allowed for server authentication?"}
    E -->|yes| F{"6. Expected name matches a SAN entry?"}
    F -->|yes| G{"7. Revocation policy satisfied?"}
    G -->|yes| H{"8. Peer proves it holds the leaf private key?"}
    H -->|yes| I{"9. Pin matches, if pinning is used?"}
    I -->|yes| OK["ACCEPT: now send data"]
    A -->|no| R["REJECT: close, send nothing"]
    B -->|no| R
    C -->|no| R
    D -->|no| R
    E -->|no| R
    F -->|no| R
    G -->|no| R
    H -->|no| R
    I -->|no| R
```

Remember it in groups:

| Group | Checks | Question answered |
| --- | --- | --- |
| **Path** | 1 root, 2 signatures | Did someone I trust vouch for this? |
| **Rules** | 3 dates, 4 CA power, 5 purpose | Was the vouching allowed, and is it still in date? |
| **Who** | 6 name, 7 revocation, 8 possession | Is this the live, unrevoked party I meant? |
| **Extra** | 9 pin | Is it also within my narrower set? |

This is an order for reasoning, and libraries may run the checks in a different sequence. Three things do not vary: certificate contents are only claims until validated, every required check must pass, and no application data goes out before acceptance.

Your library performs the standard checks. Your job is to supply the right inputs, keep the checks on, and know which ones it leaves to you. Revocation is often one of those.

#### Pinning: a narrower set, not a shortcut

**Pinning** means additionally requiring a particular certificate or public key. Code usually stores a SHA-256 hash of it, called a **fingerprint** or pin.

| What you pin | Survives | Breaks when |
| --- | --- | --- |
| Leaf certificate | Nothing changing | Every renewal |
| Leaf public key | Renewal that reuses the key | The key changes |
| Intermediate or root public key | Leaf renewal and key changes under that CA | The CA hierarchy changes |

A key pin is normally a hash of the certificate's **SPKI** (SubjectPublicKeyInfo), the field holding the public key and its algorithm label.

The safe shape is `accept = standard_validation AND pin_matches`. Keep a **backup pin** for a spare key held safely offline, so you can replace the live key without locking clients out. Pin only if you can deliver new pins to clients before old ones stop working.

### Faded Example

A team says, "We pin the partner's key, so CA validation is unnecessary."

```python
# BROKEN
ctx = ssl.create_default_context()
ctx.check_hostname = False
ctx.verify_mode = ssl.CERT_NONE
conn = ctx.wrap_socket(raw, server_hostname=HOST)

presented = get_presented_chain(conn)      # helper: every certificate the peer sent
if not any(spki_sha256(c) in PINS for c in presented):
    conn.close()
    raise PinMismatch(HOST)
```

**Given:** the hook style is *replace*, since the pin test is now the only certificate check. The handshake still makes the peer prove possession of the **leaf** private key.

> [!question] Fill the gaps
>
> 1. Certificates are ____, so an attacker can send their own leaf followed by ____. The `any(...)` test then ____.
> 2. Complete the repair:
>
> 
>
```python
ctx = ssl.__________()
conn = ctx.wrap_socket(raw, server_hostname=______)
cert = conn.getpeercert(binary_form=True)   # which certificate is this? ______
if spki_sha256(cert) ______ PINS:
    conn.close()
    ______ PinMismatch(HOST)
```
>
> 3. Would checking only the leaf, while leaving `CERT_NONE`, be equivalent to the repair?

> [!check]- Answer & Why
>
> 1. Certificates are **public**, so the attacker sends their own leaf followed by **a copy of the real partner's certificate**. The test **passes**. Possession is proved for the attacker's leaf, while the pin matches a certificate the attacker merely copied. Android's OkHttp library had a related pinning bypass (CVE-2016-2402).
> 2. The repair:
>
> 
>
```python
ctx = ssl.create_default_context()
conn = ctx.wrap_socket(raw, server_hostname=HOST)
cert = conn.getpeercert(binary_form=True)   # the leaf
if spki_sha256(cert) not in PINS:
    conn.close()
    raise PinMismatch(HOST)
```
>
> Standard validation runs first inside `wrap_socket`. The pin can then only remove acceptable servers.
>
> 3. **No.** An exact leaf-key check would stop the copied-certificate trick, because the attacker lacks the matching private key. But expiry, revocation, purpose, and name checks would be gone, so a stolen old pinned key could stay accepted until every client changed its pins.
>
> If you pin an intermediate or root instead, compare against the chain the library **validated**, never the raw list the peer sent.

### Boundary Conditions & Failure Modes

| Situation | Tempting shortcut | Sound response |
| --- | --- | --- |
| Private or internal CA | Turn checking off | Trust that CA's root explicitly |
| Development server with a self-signed certificate | Add a "skip verification" switch | Make a development CA and trust it only in development, so no bypass switch can reach production |
| Device clock is wrong | Ignore expiry | Fix the time source, since date checks depend on it |
| Revocation status unavailable | Catch every error and continue | State a hard-fail or soft-fail policy for "unknown". "Revoked" always rejects |
| Pinned key must change | Disable the pin in a hurry | Switch to the pre-shipped backup key |

**Soft-fail** is a deliberate, narrow weakness: someone who can block the status check may get a revoked certificate accepted. Write that risk down. Python's default context, for example, does not check revocation, so meeting a revocation requirement takes extra configuration or another mechanism.

**Direct key trust** is a bounded exception to CA validation. A closed system may deliberately trust one exact public key instead of a CA. That design needs its own expiry, revocation, and rotation plan. It is not "accept everything, then pin".

**Do not hand-write path validation.** Real validators enforce more rules than this unit lists, such as limits on which names a CA may issue for.

**What acceptance does not prove:** that the server is honest or uncompromised, or that the content it sends is true. It authenticates the other end of this connection.

### Exit Check (Unassisted Problem & Transfer)

Close the material above before attempting these.

> [!question] Unassisted audit  
> This is Node (JavaScript). `(host, cert) => {...}` defines a function. For `checkServerIdentity`, which replaces the built-in name check, returning `undefined` means **accept** and returning an `Error` means reject. It runs after the chain check succeeds.
>
> 
>
```javascript
const options = {
  host: "ledger.internal.example.net",
  port: 443,
  ca: fs.readFileSync("corp-root.pem"),
  checkServerIdentity: (host, cert) => {
    try {
      const names = cert.subjectaltname;   // "DNS:a.example.net, DNS:b.example.net"
      if (names.endsWith("internal.example.net")) return undefined;
      return new Error("name mismatch");
    } catch (e) {
      console.warn(e);
      return undefined;
    }
  },
};
```
>
> 1. Classify the hook and say what is still checked.
> 2. Find every way a wrong server is accepted.
> 3. Fix it.
> 4. From memory, write the complete validation decision.

> [!check]- Answer & Why  
> **1.** *Replace.* The chain is still checked against the company root, but your function is now the whole name check.
>
> **2.** Flaws:
>
> - `evilinternal.example.net` passes, because a suffix test ignores the dot boundary between name parts.
> - Any internal host, such as `wiki.internal.example.net`, can impersonate the ledger. A compromised wiki server holding its own valid certificate is enough.
> - A missing `subjectaltname` makes `names.endsWith` raise an error, which is swallowed and accepted.
> - The test reads the whole list as one string, so only the *last* entry counts. It can also reject the real ledger if its matching name is listed earlier and an unrelated name comes last.
> - `host`, the name you meant to call, is never used.
>
> **3.** Delete `checkServerIdentity` entirely. The built-in check compares the intended host with the SAN entries. Keep `ca`, which limits trust to the company root.
>
> **4.** Fix the expected name and trusted roots. Require: a path to a trusted root; valid signatures; valid dates; CA permission and path length for each issuer; a leaf allowed for server authentication; an expected-name match in the SAN; the revocation policy satisfied; proof of private-key possession; and the pin, if used. Any failure or unexpected error means reject and send nothing.

> [!question] Transfer: the thermostat fleet  
> Thermostats download updates from `updates.example.com`. The proposal: disable CA validation and pin the current leaf **certificate** fingerprint. If the pin function throws an error, log it and continue. The certificate renews every 90 days, and this connection is the only way to update devices.
>
> Identify the failures and write a replacement specification.

> [!check]- Answer & Why  
> **Failures**
>
> - At the next renewal the fingerprint changes. Devices reject the server and cannot download the new pin through the only update path.
> - A thrown error accepts the peer, so the code fails open.
> - Without standard validation, expiry and revocation no longer protect the devices.
>
> **Replacement**
>
> - Run standard validation with a fixed expected name, `updates.example.com`, and a maintained set of trusted roots.
> - Provide a trustworthy time source, because a device may start with a wrong clock.
> - State the revocation policy, including what "unknown" does.
> - Reject on every validation or pin-processing error.
> - Pin only if the risk justifies it. If so, add it with AND, pin public keys, ship a backup pin, and deliver replacement pins before changing keys.
> - Test the rejection cases and rehearse a renewal and a key change before release.
>
> Why not pin by default? Here a pinning mistake can cut off the entire fleet, so pinning needs a clear benefit and a proven way to change pins.

### Retention Anchors

**Decision triggers.** Search code for: `verify=False`, `CERT_NONE`, `check_hostname = False`, `InsecureSkipVerify`, `rejectUnauthorized`, `checkServerIdentity`, `TrustManager`, `HostnameVerifier`, and verify callbacks.

**Audit moves:** find who decides → add, override, or replace → trace every accept path → name an attacker → delete or narrow → test rejections.

**Decision recall:** **Path** (root, signatures), **Rules** (dates, CA power, purpose), **Who** (name, revocation, possession), **Extra** (pin).

**Invariants**

- The expected name and trusted roots come from you, not the peer.
- Extra checks combine with **AND**.
- Errors reject.
- No application data goes out before acceptance.

| Error trap | Correction |
| --- | --- |
| "My callback only adds safety" | Read the contract: it may override or replace |
| "We pin, so validation can go" | Pin in addition to validation |
| "The name contains our domain" | Use the library's SAN matching |
| "It connects, so it works" | Show that bad certificates fail |
| "It's encrypted, so it's safe" | First ask *who holds the other end* |
