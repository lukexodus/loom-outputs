## Certificates, chains of trust, and revocation

### Advance Organizer

**Where you are.** This is Chapter 12 (Security Foundations and TLS). In a web fetch (resolve, connect, **secure**, request, respond, close), the secure phase is run by a protocol called TLS, which the next unit opens. This unit covers the identity evidence that phase carries: the **certificate**.

**Two refreshers.**

- *ch12.it05:* A digital signature, made with a private key and checked with the matching public key, proves the holder of that key signed something. A bare public key does not say *whose* it is (the identity gap).
- *ch10.it03:* A hostname such as `www.example.test` is a sequence of labels. DNS records map it to data (A/AAAA addresses) or alias it to another name (CNAME).

**The problem.** Your laptop reaches a server it has never met and receives a public key. It cannot phone a person to ask whose key that is. A certificate fills the gap with a signed statement from an *issuer* your laptop already trusts: "this public key belongs to these names, for this period, for these uses."

**Three new ideas:**

1. The fields of an **X.509 certificate** (X.509 is the standard format).
2. **Chain building** from a leaf certificate up to a root your device already holds.
3. **Expiry, revocation, and automated renewal** (ACME).

**Target:** given a chain, run the checks and predict the failure for expired, wrong-name, self-signed, and incomplete-chain cases.

> [!question] Entry Prediction  
> Your laptop's list of trusted certificates contains only **Toy Root CA**. A server for `www.example.test` sends one certificate: its own (the *leaf*), signed by **Toy Issuing CA**. Toy Issuing CA's own certificate was signed by Toy Root CA, but the server does not send it. Nothing in the leaf is wrong, and the dates are fine. Will a strict client accept it? Commit to yes or no, and name the missing piece.

> [!check]- Answer & Why  
> **No.** To check the leaf's signature, the laptop needs Toy Issuing CA's *public key*. The leaf only names its issuer; it does not contain the issuer's key. The laptop holds only the root, and the root has no way to hand over an intermediate it never saw. The path from leaf to a trusted root has a hole in the middle, so the signature cannot be verified. The failure comes from *missing evidence*, not from bad evidence. The lab below reproduces it with a real error.

### Concrete-to-Abstract Model

#### 1. Grounded case: one certificate read as fields

A certificate is a data file with named fields, plus the issuer's signature over all of them. This excerpt comes from a toy certificate built in the lab below (observed with OpenSSL 3.0.13 on Ubuntu 24.04):

```
$ openssl x509 -in leaf.pem -noout -subject -issuer -dates -ext subjectAltName,keyUsage,extendedKeyUsage,basicConstraints
subject=CN = shop.example.test
issuer=CN = Toy Issuing CA
notBefore=Dec 12 05:07:57 2026 GMT
notAfter=Mar 12 05:07:57 2027 GMT
X509v3 Basic Constraints:
    CA:FALSE
X509v3 Key Usage: critical
    Digital Signature
X509v3 Extended Key Usage:
    TLS Web Server Authentication
X509v3 Subject Alternative Name:
    DNS:www.example.test, DNS:*.api.example.test
```

| Field | Lab value | Question it answers | Used for |
| --- | --- | --- | --- |
| **Subject** (CN) | `shop.example.test` | A free-text label for the holder (CN = Common Name). | Display and legacy only. **Not** used for hostname matching. |
| **Subject Alternative Name (SAN)** | `www.example.test`, `*.api.example.test` | Which hostnames may this key answer to? | The **name check**. |
| **Issuer** | `Toy Issuing CA` | Who signed this? | **Chain building**: find the certificate whose subject equals this issuer. |
| **Validity** | notBefore to notAfter (90 days) | During which window is the statement in force? | The **date check**, on every certificate in the chain. |
| **Public key** | (omitted from the excerpt) | The key being vouched for. | Later used to set up secrecy with the server. |
| **Key usage / basic constraints** | Digital Signature; `CA:FALSE` | What may this key do? May it sign other certificates? | A leaf must not act as a CA; an issuer must have `CA:TRUE`. |
| **Signature** | (omitted) | The issuer's private-key signature over all fields above. | Verified with the issuer's public key. |

A certificate names a *hostname* (the "what"), not an IP address (the "where"). If DNS makes `www.example.test` a CNAME alias of `edge7.cdn.test`, the certificate must still cover `www.example.test`, the name the user asked for.

**Wildcards.** `*.api.example.test` stands for exactly **one** label in the left-most position. In the lab, `v2.api.example.test` matched. `a.b.api.example.test` and the bare `api.example.test` both failed.

#### 2. Structural model: who vouches for whom

```mermaid
graph TD
  subgraph STORE["Client trust store - ships with the OS or browser"]
    R["Root CA certificate<br/>subject = issuer, self-signed"]
  end
  subgraph BUNDLE["Server sends this bundle"]
    I["Intermediate certificate<br/>subject: Toy Issuing CA<br/>issuer: Toy Root CA"]
    L["Leaf certificate<br/>names: www.example.test<br/>issuer: Toy Issuing CA"]
  end
  R -->|"signature over I"| I
  I -->|"signature over L"| L
```

The **trust store** is the list of root certificates that ships with the operating system or browser. A **root** is a certificate that signed itself and is trusted *because it is in that list*, not because of any math. An **intermediate** is a certificate whose key signs other certificates. A **leaf** is the server's own certificate.

This resembles the DNS hierarchy (ch10.it02): a small, stable top (root hints there, root certificates here) and a huge, fast-changing bottom. The two answer different questions. DNS delegation says *where to ask*. A chain says *whose key this is*.

**Why servers must send intermediates:**

- Roots stay offline and sign rarely, because replacing a root means updating every device's trust store.
- Day-to-day issuing is done by intermediates, which can be replaced without touching devices.
- A leaf names its issuer but does not carry the issuer's certificate.
- Some clients and operating systems cache intermediates or try to fetch missing ones. Many libraries and command-line tools do not.
- The server omits the root. A client trusts a root only if it already holds it, so sending one adds nothing.

#### 3. The invariant, as five checks

> A client accepts a certificate only if **(1)** a path of issuer-to-subject links leads from the leaf to a certificate in its trust store, **(2)** every signature on that path verifies with the next certificate's public key, **(3)** every certificate on the path is inside its validity window, **(4)** every issuing certificate is allowed to issue and the leaf is allowed to serve, and **(5)** the requested hostname matches one of the leaf's SAN names. Any single failure means rejection.

A sixth check, revocation status, applies where a client's policy requires it (next section). The root's own signature is never what makes it trusted. Its presence in the store is.

#### 4. Expiry, revocation, and renewal

A certificate moves through simple states. Expiry is a *timer event* that needs no network message. Revocation is a *message event* that does.

```mermaid
stateDiagram-v2
  [*] --> Valid: issued
  Valid --> Expired: notAfter passes - timer event
  Valid --> Revoked: CA publishes revocation - message event
  Expired --> [*]
  Revoked --> [*]
```

**Revocation** exists for certificates that must die before notAfter (a stolen private key, a mistaken issuance). Each certificate has a **serial number**, and two classic mechanisms use it:

- **CRL** (Certificate Revocation List): the CA publishes a signed list of revoked serial numbers, which clients download in bulk.
- **OCSP** (Online Certificate Status Protocol): the client asks the CA about one serial and gets good, revoked, or unknown. This reveals to the CA which sites you visit.

Both need the network, and an attacker can block them. Clients that cannot get an answer usually continue anyway ("soft-fail"), because failing hard would break every site whenever a CA's responder went down. Revocation is therefore a best-effort backstop. The dependable bound is the certificate's own lifetime.

**Where this stands as of December 2026.** In 2023 the CA/Browser Forum made OCSP service optional for publicly trusted CAs. Let's Encrypt then shut down its OCSP service in August 2025 and publishes revocation data only through CRLs. Browsers generally do not query the CA on each visit. They use revocation lists they compile and distribute themselves (Chrome's CRLSets, Firefox's CRLite). [letsencrypt](https://letsencrypt.org/2024/07/23/replacing-ocsp-with-crls/)[letsencrypt](https://letsencrypt.org/2025/08/06/ocsp-service-has-reached-end-of-life.html)

**Lifetimes keep shrinking.** Publicly trusted server certificates issued on or after March 15, 2026 may last at most 200 days. The cap falls to 100 days on March 15, 2027 and to 47 days on March 15, 2029. Certificates issued before the cutoff keep their original expiry and are still accepted. A certificate from a private CA that you run yourself falls outside these public rules. [securew2](https://securew2.com/blog/tls-certificate-news-key-updates-and-ssl-tls-guide)[uit.stanford.edu](https://uit.stanford.edu/service/ssl/199daycerts)

If you renew when one-third of the lifetime remains (an assumed policy for this table), a lifetime of $L$ days gives $365 / (\tfrac{2}{3}L)$ renewals per year:

| Max lifetime $L$ (days) | Renewal at age (days) | Renewals per year |
| --- | --- | --- |
| 398 | 265 | 1.4 |
| 200 | 133 | 2.7 |
| 100 | 67 | 5.5 |
| 47 | 31 | 11.7 |

Eleven or more renewals a year is not a manual job, which is why automation matters.

#### 5. Automation: ACME

**ACME** (Automatic Certificate Management Environment, RFC 8555) lets a program on the server obtain and renew certificates from a CA with no human in the loop.

1. The program generates a fresh key pair. The private key never leaves the server.
2. It sends an order listing the names, plus a **CSR** (certificate signing request): the public key and names, signed with the private key to show possession.
3. The CA issues a **challenge** per name. In *DNS-01*, the program publishes a TXT record at `_acme-challenge.<name>`. In *HTTP-01*, it serves a CA-specified token file on port 80 of that name.
4. The CA looks the name up through DNS and checks the proof.
5. The CA signs, and the program installs the certificate and the intermediates, then sets a timer for the next renewal.

Two failure habits follow from earlier units. A DNS-01 check can miss a new TXT record that is still hidden behind cached TTLs. An HTTP-01 check fails if port 80 is blocked. Either failure is silent until the old certificate expires.

What the CA verified is **control of the name** at issuance. It did not verify the operator's honesty. This matters for the second misconception below.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: build a toy chain, then break it

**Setup.** Read it for structure; the pattern is what matters. A root self-signs, the root signs an intermediate, and the intermediate signs a leaf. The leaf's CN is deliberately `shop.example.test`, which is *not* in its SAN list.

```bash
EC="-newkey ec -pkeyopt ec_paramgen_curve:prime256v1 -nodes"

# Root: self-signed, allowed to sign certificates
openssl req -x509 $EC -keyout root.key -out root.pem -days 3650 -subj "/CN=Toy Root CA" \
  -addext "basicConstraints=critical,CA:TRUE" -addext "keyUsage=critical,keyCertSign,cRLSign"

# Intermediate: request, then root signs it
openssl req $EC -keyout int.key -out int.csr -subj "/CN=Toy Issuing CA"
printf "basicConstraints=critical,CA:TRUE,pathlen:0\nkeyUsage=critical,keyCertSign,cRLSign\nsubjectKeyIdentifier=hash\nauthorityKeyIdentifier=keyid\n" > int.ext
openssl x509 -req -in int.csr -CA root.pem -CAkey root.key -CAcreateserial -days 1825 -extfile int.ext -out int.pem

# Leaf: 90 days, SAN excludes the CN on purpose, intermediate signs it
openssl req $EC -keyout leaf.key -out leaf.csr -subj "/CN=shop.example.test"
printf "basicConstraints=CA:FALSE\nkeyUsage=critical,digitalSignature\nextendedKeyUsage=serverAuth\nsubjectAltName=DNS:www.example.test,DNS:*.api.example.test\nsubjectKeyIdentifier=hash\nauthorityKeyIdentifier=keyid\n" > leaf.ext
openssl x509 -req -in leaf.csr -CA int.pem -CAkey int.key -CAcreateserial -days 90 -extfile leaf.ext -out leaf.pem
```

**Runs.** `-CAfile` is the trust store, `-untrusted` is the bundle the server sent, and `-attime` pretends the clock reads a different moment. In OpenSSL's output, *depth* 0 is the leaf, 1 the intermediate, and 2 the root.

```
$ openssl verify -CAfile root.pem -untrusted int.pem leaf.pem
leaf.pem: OK

$ openssl verify -CAfile root.pem leaf.pem
CN = shop.example.test
error 20 at 0 depth lookup: unable to get local issuer certificate
error leaf.pem: verification failed

$ openssl verify -CAfile root.pem -untrusted int.pem -attime $(date -d '+120 days' +%s) leaf.pem
CN = shop.example.test
error 10 at 0 depth lookup: certificate has expired
error leaf.pem: verification failed

$ openssl verify -CAfile root.pem -untrusted int.pem -verify_hostname shop.example.test leaf.pem
CN = shop.example.test
error 62 at 0 depth lookup: hostname mismatch
error leaf.pem: verification failed
```

A fifth run used a certificate that signed itself for `www.example.test` and was not in the trust store. It gave `error 18 at 0 depth lookup: self-signed certificate`.

| Run | Change from the good run | Check that fired | Causal reason |
| --- | --- | --- | --- |
| Missing intermediate | Dropped `-untrusted int.pem` | Path building (1) | No certificate has the subject "Toy Issuing CA", so the leaf's signature cannot be verified. The path stalls at depth 0. |
| Expired | Pretend the clock is +120 days | Date check (3) | The leaf lasts 90 days, so 120 days later it is past notAfter. The intermediate (1825 days) is still fine. Expiry is per certificate. |
| Wrong name | Asked for `shop.example.test` | Name check (5) | The SAN list exists and lacks the name, so the matching CN is ignored. |
| Self-signed | The certificate signed itself | Path building (1) | Its issuer equals its own subject, but it is not in the trust store, and self-signing adds no trust. |

#### Faded practice 1: SAN matching

A different leaf lists `example.test` and `*.example.test` in its SAN. **Solved:** requested `example.test` matches by the exact entry. The wildcard does not cover the bare name, which is why both are listed (compare the bare `api.example.test` failure above). Now predict three more.

> [!question] Faded Step  
> Does this leaf match each of these requested names: (a) `www.example.test`, (b) `a.b.example.test`, (c) `Example.Test`?

> [!check]- Answer & Why  
> (a) **Match.** The wildcard stands for exactly one label, and `www` is one label. (b) **No match.** Two labels (`a.b`) sit where the wildcard allows one, as in the lab's `a.b.api.example.test` failure. (c) **Match.** DNS names compare case-insensitively, and `example.test` is an exact SAN entry.

#### Faded practice 2: why does the browser work but the script fail?

You have the site's leaf file. A command-line tool reports "unable to get local issuer certificate" for `portal.example.test`, but a browser loads it without complaint.

> [!question] Faded Step  
> Name the most likely failing check, explain why a browser might still succeed, and give one test that separates this cause from an expired or wrong-name cause.

> [!check]- Answer & Why  
> **Path building (1) is the likely failure.** The server sends only its leaf and omits the intermediate. A browser may have the intermediate cached from earlier visits or may fetch it, so it completes the path. The strict tool does neither. **Test:** `openssl verify -CAfile <roots> leaf.pem` should fail with error 20, and adding `-untrusted <intermediate>.pem` should turn it to `OK`. That shows the only missing piece is the intermediate. **Negative evidence:** an expired certificate (error 10) or a wrong name (error 62) would fail in the browser too. **Fix:** configure the server to send the leaf plus intermediates. For example, certbot's `fullchain.pem` is the leaf plus intermediates, while `cert.pem` is the leaf alone.

#### Misconception repair

**Misconception 1: "Browsers match the hostname against the Common Name."**

- **Evidence against:** In the lab run, the CN was exactly the requested name, `shop.example.test`, yet the result was `hostname mismatch`. Once a SAN list exists, the CN is ignored.
- **Why:** The CN is a free-text label. It cannot cleanly hold several names or distinguish a hostname from an IP address. The SAN holds typed entries.
- **Current practice:** Chrome stopped falling back to the CN in version 58 (2017). Public CAs put every name in the SAN.
- **Correct model:** The requested hostname must match a DNS-type SAN entry. The CN does not decide the match.

**Misconception 2: "A certificate proves the site is trustworthy."**

- **What it proves:** key K belongs to name N, vouched for by an issuer your device trusts, in this time window.
- **Why that is all:** The CA checked that the applicant controlled N (see ACME above), not that the operator is honest. A phishing site with a look-alike name, `shopp-example.test`, can hold a perfectly valid certificate for *that* name.
- **Link to last unit:** The certificate closes the identity gap between a key and a name. It does not close the gap between a name and good intent.
- **A related fact:** Anything in your trust store can vouch for *any* name. Trusting a root means trusting every certificate issued beneath it.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1 (causal explanation)  
> An operator says: "Our certificate is valid until next year and our CA is in every browser's trust store, so installing just our leaf is enough." Explain, using what the client holds and what the leaf says, why a strict client rejects this. Then explain why the fix is not "ship every intermediate inside every device's trust store."

> [!check]- Answer & Why  
> The client holds roots; the leaf holds only the *name* of its issuer and a signature made by the intermediate's private key. Without the intermediate's certificate, the client has no public key to verify that signature, so the path from leaf to root has a gap. The leaf's dates and the CA's reputation are irrelevant to that gap. Shipping all intermediates in trust stores would fail for structural reasons. They are numerous and get replaced, while trust-store updates are slow. Each new entry also expands what every device trusts permanently. The design keeps the root key offline and rarely used, so a compromised or retired intermediate can be swapped by changing what servers send instead of changing every device. The server's bundle is therefore the right place for intermediates.

> [!question] Exit Check 2 (transfer)  
> A team runs `docs.internal.test` with a certificate from a root they created themselves (a private CA). Laptop A opens it fine. Laptop B rejects it, though the file and dates are identical. Separately, the team requests a *public* certificate today, December 12, 2026, at the maximum lifetime. (a) Why do the laptops differ? (b) What is the latest notAfter, and does the March 15, 2027 rule change this certificate? (c) With renewal at two-thirds of lifetime, when does the next renewal occur, and what is the maximum lifetime of the renewed certificate?

> [!check]- Answer & Why  
> **(a)** Acceptance depends on the *client's trust store*, not on the certificate alone. Laptop A has the team's private root installed; Laptop B does not. For B, the path ends at a root it does not hold, the same stall as the self-signed run. The fix is to install the private root deliberately on B. **(b)** Issuing today at the 200-day cap gives $\text{Dec 12, 2026} + 200 \text{ days} = $ June 30, 2027. The cap applies by *issuance date*, so the March 15, 2027 change does not shorten this certificate. **(c)** Renewal at $\tfrac{2}{3} \times 200 \approx 133$ days is about April 24, 2027. That falls after March 15, 2027, so the renewed certificate is limited to 100 days.

### Retention Anchors

**Core primitives**

- A certificate is a signed statement: this key belongs to these names, in this window, for these uses.
- Fields to read: SAN (names), issuer, validity, public key, key usage and the CA flag, plus the signature.
- Trust store means roots the client already holds. Chain means leaf, then intermediate(s), then a root.

**Causal edges**

- Leaf names its issuer, but not the issuer's key, so the server must send intermediates.
- No path to a held root leads to a stalled chain, such as error 20 or error 18.
- notAfter passes, so the certificate is rejected with no network needed (error 10).
- SAN list exists, so the CN is ignored and the name check uses the SAN (error 62).
- Revocation is soft-fail and best-effort, so shorter lifetimes bound the damage, and shorter lifetimes require ACME automation.

**Boundary conditions**

- The root is trusted by possession, not by its signature.
- A valid certificate means a controlled name, not an honest operator.
- A certificate is public, so anyone can copy it. Checking a chain shows only that the key is bound to the name. Proving that the other side actually holds the matching private key is a separate step, covered next.
- The public lifetime caps (200, 100, 47 days) apply by issuance date and only to publicly trusted certificates. Private CAs set their own.
- Different clients differ in cached or fetched intermediates, so "works in my browser" is weak evidence about the server's bundle.

**Next unit:** ch12.it07 follows how a connection uses this evidence to establish a secure session.
