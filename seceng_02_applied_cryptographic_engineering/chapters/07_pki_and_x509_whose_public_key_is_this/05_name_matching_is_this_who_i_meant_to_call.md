## Name Matching: Is This Who I Meant to Call?

### Advance Organizer

**Where you are.** A certificate ties a **subject** to a **public key**, and an issuer signs that pairing. You can build the chain to a root you trust and check the time and authority rules.

**Two refreshers.**

- Your program calls a server by its domain name over HTTPS, which so far you have treated as an encrypted pipe.
- A certificate must be within its validity period, and whoever signed it must have been allowed to sign certificates.

**The problem this unit solves.** Every one of those checks can pass on a certificate that belongs to *somebody else*. One question remains: **is this certificate for the party I meant to reach?**

Here is a payment client that shipped without asking it:

```python
# BROKEN
conn = open_connection(settings.PAY_HOST, 443)   # PAY_HOST = "api.paybank.example"
chain = conn.peer_certificates()
verify_chain(chain, trusted_roots)               # signatures, dates, CA rules, key usage
conn.send(api_key=settings.API_KEY, body=payment)
```

Assume the connection setup already makes the other side prove it holds the private key, and that `verify_chain` raises an error on any failure.

> [!question] Entry Prediction  
> An attacker in the middle redirects this connection to their own server. It presents a genuine, unexpired certificate for `attacker.example`, issued by a publicly trusted CA, and the attacker holds its private key.
>
> Does the client send the API key? Name the line that stops it, or explain why no line does.

> [!check]- Answer & Why  
> **It sends the key.** No line stops it.
>
> The signatures are real, the dates are fine, the CA was allowed to issue, and the attacker really does hold the private key. All of that is true *of `attacker.example`*.
>
> Look at the inputs to `verify_chain`: it receives the certificates and the roots, but never `"api.paybank.example"`. A function that is never told whom you wanted cannot check that you got them.
>
> The traffic is still encrypted. It is encrypted to the attacker.

---

### Concrete-to-Abstract Model

#### Concrete: what the attacker's certificate says

| Field | Real bank's certificate | Attacker's certificate |
| --- | --- | --- |
| Names it is valid for | `api.paybank.example` | `attacker.example` |
| Signed by a trusted chain? | yes | yes |
| Within validity period? | yes | yes |
| Holder has the private key? | yes (the bank) | yes (the attacker) |

Only the first row differs, so that row has to be checked.

#### Where the names live: Subject Alternative Name

The **Subject Alternative Name (SAN)** is the field in a certificate that lists the identities it is valid for. It is a list, and each entry has a type:

- A **DNS entry** holds a domain name, such as `api.paybank.example`.
- An **IP entry** holds a numeric network address, such as `10.0.4.7`.

The issuer's signature covers this list along with the public key. This is the "what exactly was signed?" question again: an attacker cannot add your name to their certificate without breaking the signature.

Certificates also have an older subject field called the **Common Name (CN)**, which often contains something that looks like a domain. Do not match against it. The current matching standard, RFC 9525, tells clients to use SAN entries and not the CN, although some older software still falls back to it.

#### Who decides the name: the caller

The **expected identity** is the name or address the *caller* (the code starting the connection) wants to reach. It must be fixed from a source the other side cannot influence.

| Sound source | Unsound source |
| --- | --- |
| Hostname written in your configuration or code | A name read from the certificate just presented |
| Hostname in a URL the user typed | A name the other server tells you over this connection |
|  | A name looked up from the IP address you happened to reach |

You saw this pattern with associated data (AAD). To open a record, you rebuild the context from what *you asked for* (tenant, record, field). You do not believe whatever label arrives with the ciphertext. Here, you bring the expected name and the certificate has to satisfy it.

#### Structure

```mermaid
flowchart TD
    C["Your configuration or URL<br/>fixed BEFORE connecting"] --> E["Expected identity<br/>api.paybank.example"]
    P["The server you actually reached<br/>(could be anyone)"] --> X["Presented certificate"]
    X --> V{"Chain, validity, CA rules,<br/>key usage, key possession<br/>all pass?"}
    X --> S["SAN list"]
    E --> M{"Does any SAN entry<br/>match the expected identity?"}
    S --> M
    V -->|yes| A{"Both answers yes?"}
    M -->|yes| A
    A --> OK["Accept and send data"]
    V -->|no| R["Reject and send nothing"]
    M -->|no| R
```

> **Invariant:** send nothing until the certificate is valid **and** one of its SAN entries matches the identity **you chose** before connecting.

---

### Worked -> Faded Practice + Misconception Repair

#### The matching rules

A **label** is one dot-separated piece of a domain name. `api.paybank.example` has three labels: `api`, `paybank`, `example`.

1. **Exact entry:** every label must be equal, ignoring upper/lower case.
2. **Wildcard entry:** a `*` may stand in only as the **whole leftmost label**, and it covers **exactly one** label.
3. **IP address:** it must equal an IP entry exactly. Wildcards do not apply, and DNS entries do not count.

The code below assumes plain ASCII names. `split(".")` cuts a string at each dot, and `e[1:]` means "every label after the first".

```python
def dns_name_matches(expected, san_entry):
    e = expected.lower().split(".")
    p = san_entry.lower().split(".")
    if len(e) != len(p):                 # "*" can never absorb extra labels
        return False
    if p[0] == "*":                      # whole leftmost label only
        return e[0] != "" and e[1:] == p[1:]
    return e == p                        # otherwise, exact match
```

A partial pattern such as `api*.paybank.example` gets no special treatment here. It is compared as literal text, so a normal hostname never matches it.

In production, let your TLS library do this comparison. Real verifiers may add stricter rules, such as refusing very broad patterns like `*.com`. Your job is to supply the right expected name and leave the check on.

#### Worked example

The certificate's SAN list is `DNS:paybank.example`, `DNS:*.paybank.example`.

| Expected identity | Reasoning | Result |
| --- | --- | --- |
| `api.paybank.example` | Three labels against `*.paybank.example`. `*` takes `api`, and the rest are equal. | **Accept** |
| `paybank.example` | The wildcard needs a label of its own, but the first SAN entry matches exactly. | **Accept** |
| `eu.api.paybank.example` | Four labels. The entries have two and three. | **Reject** |
| `apipaybank.example` | Two labels, but `apipaybank` is not `paybank`. | **Reject** |
| `api.paybank.example.attacker.example` | Five labels. Containing your name is not matching it. | **Reject** |

The method for each row:

1. Start from the expected identity, because that is the requirement.
2. Try each SAN entry, because a certificate may serve several names and one match is enough.
3. Compare label counts first, because this is what limits a wildcard to one level.
4. Compare labels as whole units, because substring or "ends with" tests accept lookalikes.
5. If nothing matches, raise an error. This is fail-closed control flow.

#### Faded practice

> [!question] Complete the table  
> SAN list: `DNS:*.svc.internal.example`, `DNS:internal.example`, `IP:10.0.4.7`
>
> The first row is done. Decide the other five and give a one-line reason for each.
>
| Expected identity | Result |
| --- | --- |
| `ledger.svc.internal.example` | Accept: `*` covers `ledger` |
| `svc.internal.example` | ? |
| `eu.ledger.svc.internal.example` | ? |
| `INTERNAL.example` | ? |
| `10.0.4.7` | ? |
| `10.0.4.8` | ? |

> [!check]- Answer & Why
>
| Expected identity | Result | Why |
| --- | --- | --- |
| `svc.internal.example` | **Reject** | It has three labels. The wildcard entry needs four, and `internal.example` has two. |
| `eu.ledger.svc.internal.example` | **Reject** | It has five labels, and `*` covers only one. |
| `INTERNAL.example` | **Accept** | Exact DNS entry, since case is ignored. |
| `10.0.4.7` | **Accept** | It equals the IP entry. |
| `10.0.4.8` | **Reject** | No IP entry equals it. A neighbouring address earns no trust. |

#### Worked repair: the "temporary fix"

An engineer connects to an internal service by IP address, gets a "certificate doesn't match" error, and ships this:

```python
# BROKEN
ctx = ssl.create_default_context(cafile="internal-root.pem")
ctx.check_hostname = False              # "fixes" the error
sock = socket.create_connection(("10.0.4.7", 443))
tls = ctx.wrap_socket(sock)
```

The chain is still verified. But now **any** certificate from the internal CA is accepted, so one compromised low-value service can impersonate the ledger.

The error arose because the caller expected an address while the certificate lists a name. The repair is to state the name you mean:

```python
# FIXED
ctx = ssl.create_default_context(cafile="internal-root.pem")   # name check stays on
sock = socket.create_connection(("10.0.4.7", 443))             # where to send bytes
tls = ctx.wrap_socket(sock, server_hostname="ledger.svc.internal.example")  # whom to expect
```

*Where you connect* and *whom you require* are separate inputs.

#### Misconception repair

**"A trusted chain is enough; the name is cosmetic."** A trusted chain says an accepted authority vouched for *this key belonging to these names*. It says nothing about any other name. Attackers can get valid certificates for domains they control. Without the name check, every such certificate works against you. A longer or stronger key in the wrong certificate changes nothing.

**"`*.example.com` also covers `a.b.example.com`."** It does not. One `*` fills one label. It also does not cover bare `example.com`. If you need those names, the certificate must list entries that match them.

**Boundary to remember.** A passing name check authenticates the far end of *this connection*. If that end is a gateway that forwards requests onward, the check says nothing about later hops. An incoming webhook still needs its own HMAC or signature check over the raw body.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A certificate is unexpired, correctly signed, and chains to your root. Its only SAN is `DNS:reports.corp.example`. You meant to call `payroll.corp.example`. Why must this fail, even though both names belong to your company?

> [!check]- Answer & Why  
> The signature binds the public key to `reports.corp.example` only. Its private-key holder has shown they are the reports endpoint, not payroll.
>
> Accepting it would let anyone who compromises the reports server impersonate payroll, so the blast radius of one stolen key would grow to every service your CA has certified. Shared company ownership does not make two services the same identity.

> [!question] 2. Audit unfamiliar code  
> Find the flaw and specify the fix. `lookup_address` asks an unauthenticated directory where the billing service is.
>
> 
>
```python
addr = lookup_address("billing")
conn = open_connection(addr, 443)
cert = conn.peer_certificates()[0]
expected = cert.san_dns_names[0]
verify(conn.peer_certificates(), roots, expected_name=expected)
conn.send(invoice)
```

> [!check]- Answer & Why  
> **The name check is circular.** The expected name comes from the certificate being judged, so it matches itself for an ordinary DNS name. The code appears to check the name but lets the other side choose the answer. Anyone who can poison the directory answer and holds any certificate trusted by `roots` receives the invoice.
>
> **Fix:** set the expected name from your own configuration, for example `expected = settings.BILLING_HOSTNAME`, before connecting. The unauthenticated lookup may still suggest an *address*, because a wrong address now leads to a rejected certificate. The result is a failed connection, not a leaked invoice.

> [!question] 3. Design the SAN list  
> A service must answer at `api.shop.example`, at `acme.api.shop.example` (one host per customer), and at `eu.acme.api.shop.example` (regional hosts for the customer Acme only). Which DNS entries are needed? What risk does a wildcard add?

> [!check]- Answer & Why
>
> - `api.shop.example`, because a wildcard does not cover the name one level up from its matches.
> - `*.api.shop.example`, which covers `acme` and every other single-label customer host.
> - `*.acme.api.shop.example`, which covers `eu.acme` and other single-label regions under Acme.
>
> `*.*.api.shop.example` is not a valid shortcut, because only one wildcard is allowed, as the whole leftmost label.
>
> **Risk:** whoever holds the private key can impersonate *every* name the wildcard matches, including hosts that do not exist yet. If customers or services need to be isolated from each other, use separate certificates and keys with narrower names.

---

### Retention Anchors

**Core primitives**

- **SAN:** the signed, typed list of names and addresses a certificate is valid for.
- **Expected identity:** chosen by the caller, before connecting, from a trusted source.
- **Wildcard:** the whole leftmost label, covering exactly one label.

**Causal edges**

- A trusted chain proves a key-to-name binding, so you must still compare that name with the one you wanted.
- If the expected name comes from the other side, the other side controls the result.
- A broader certificate name means a larger blast radius if its key is stolen.

**Boundary conditions**

- `*.example.com` matches `a.example.com`, but not `a.b.example.com` or `example.com`.
- IP addresses match only IP entries.
- A correct match cannot rescue a wrong expectation. If your configuration names a lookalike domain, its valid certificate will pass.
- When a name check fails, correct the expected name or the certificate. Never turn the check off.

**Next:** a certificate can pass every check here while its private key is in a thief's hands. The next unit addresses how to stop trusting it.
