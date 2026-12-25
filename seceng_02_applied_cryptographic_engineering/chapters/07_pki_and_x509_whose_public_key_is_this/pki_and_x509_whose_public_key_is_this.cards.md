---
deck: Learning::seceng_02_applied_cryptographic_engineering
tags: [weave, ch07]
status: draft
---

Q: [Ch7 / verify=False] A client disables certificate verification. Why can a man-in-the-middle read traffic even though it is encrypted?
A: The client accepts the attacker's public key, so it sets up the encrypted session with the attacker.
Extra: The attacker opens a second connection to the real server and relays, reading or changing data in between.

---

Q: [Ch7 / verify=False] During interception, why don't longer RSA or ECC keys help an unverifying client?
A: Nothing is being cracked. The attacker's own key was accepted in place of the server's.
Extra: Key strength protects a key pair, not the decision about which key pair to trust.

---

Q: [Ch7 / verify=False] Traffic passes through an interceptor who has a separate TLS connection to each side. What does a valid record tag at the server prove?
A: Only that the record was not changed on the connection it arrived on.
Extra: The interceptor can alter plaintext before sealing it again, so TLS protection ends at each connection's endpoints.

---

Q: [Ch7 / verify=False] A review finds that an API token was sent for a week with verification off. Verification is now fixed. What must still happen to the token?
A: Revoke it and issue a replacement, treating it as exposed.
Extra: Fixing the check protects future connections but cannot recall a secret already sent.

---

Q: [Ch7 / verify=False] A client retries with verification disabled after a certificate error. Why is the verified first attempt worthless as protection?
A: An attacker only has to cause that error, and the client then accepts their key on the retry.
Extra: A verification failure must end in an abort.

---

Q: [Ch7 / Certificates] A server presents a genuine certificate. Why does this alone not show that the server is the subject?
A: Certificates are public, so anyone can copy one. The peer must also prove possession of the matching private key.
Extra: The proof is a fresh signature bound to this exchange.

---

Q: [Ch7 / Certificates] Why must a proof-of-possession signature be bound to the current exchange?
A: Otherwise an old signature could be replayed by someone who does not hold the private key.
Extra: In TLS 1.3, `CertificateVerify` signs the handshake transcript.

---

Q: [Ch7 / Certificates] An app trusts an identity header set by a certificate-checking proxy. An attacker can reach the app directly. What goes wrong?
A: The attacker forges the header and is treated as any identity they choose.
Extra: Requests must be unable to bypass the proxy, and the proxy must overwrite client-supplied identity headers.

---

Q: [Ch7 / Certificates] A client certificate validates and proves it belongs to `report-service`. Why may a delete request still be refused?
A: Authentication establishes who is calling, not what that caller is allowed to do.
Extra: Authorization is a separate decision made using the authenticated identity.

---

Q: [Ch7 / Chains] A server sends a complete, correctly signed chain ending in a self-signed root you have never trusted. Accept or reject, and why?
A: Reject. No key you already trusted verifies the top of the chain.
Extra: An attacker can generate a whole self-consistent hierarchy.

---

Q: [Ch7 / Chains] A presented root has the same name as your trust anchor but a different public key. What decides whether the chain is anchored?
A: Whether your stored key verifies the signature at the top of the chain.
Extra: Names only suggest candidate issuers, and signatures test them.

---

Q: [Ch7 / Chains] What distinguishes a trust anchor from an intermediate CA?
A: An anchor is trusted because you stored it beforehand. An intermediate is trusted only through a valid path up to an anchor.
Extra: Receiving a certificate during a connection never makes it an anchor.

---

Q: [Ch7 / Time and Authority] The holder of an ordinary leaf key for `attacker.example` signs a certificate for `bank.example`. The signature verifies. Why reject it?
A: The leaf is not authorized to act as a CA.
Extra: A valid signature shows who signed, not that they were permitted to issue. A missing CA flag means no.

---

Q: [Ch7 / Time and Authority] With the leaf at position 0, can a CA at position 2 with `pathLen = 0` anchor this part of the path?
A: No. It would have one CA below it, and `i - 1 = 1` exceeds 0.
Extra: The limit counts CA certificates below, not the leaf.

---

Q: [Ch7 / Time and Authority] A leaf is in date, but an intermediate in its chain expired yesterday. What is the verdict?
A: Reject the chain.
Extra: Validity periods apply along the whole chain, not only to the leaf.

---

Q: [Ch7 / Time and Authority] A valid certificate restricted to server authentication is presented as a client identity. Why refuse it?
A: It was not issued for that purpose.
Extra: A trusted path does not make a certificate usable for every job.

---

Q: [Ch7 / Name Matching] Does `*.example.com` match `a.b.example.com`?
A: No. The wildcard covers exactly one label.
Extra: It replaces the whole leftmost label only.

---

Q: [Ch7 / Name Matching] A certificate lists only `*.example.com`. Will it validate for `https://example.com`?
A: No. The bare domain has no label for the wildcard to cover.
Extra: `example.com` needs its own SAN entry.

---

Q: [Ch7 / Name Matching] A client connects to `https://10.0.0.5`, and the certificate has `10.0.0.5` only as a DNS-type SAN. Does it match?
A: No. An IP address must match an IP-type SAN entry.
Extra: SAN entries are typed, so identical text is not enough.

---

Q: [Ch7 / Name Matching] Why must the expected server name never be taken from the certificate the peer presents?
A: The peer would be choosing the answer it is checked against, so any certificate it legitimately holds would pass.
Extra: Fix the expected identity from a trusted source before connecting.

---

Q: [Ch7 / Name Matching] Your configuration mistakenly names `examp1e.com`, and its owner has a valid certificate. Why does every check pass?
A: The verifier confirms the name it was given, and that name is wrong.
Extra: Correct validation cannot repair a wrong expectation.

---

Q: [Ch7 / Revocation] With soft-fail status checking, how can an attacker use a stolen key after its certificate has been revoked?
A: Block the status lookup, so the client gets no answer and accepts the certificate.
Extra: This works until expiry for a client with no other knowledge of the revocation.

---

Q: [Ch7 / Revocation] A hard-fail client accepts status up to 4 hours old. A certificate is revoked at 10:00 and expires at 12:00. By what time is it certainly rejected?
A: 12:00.
Extra: The bound is the earlier of revocation plus freshness limit (14:00) and expiry (12:00).

---

Q: [Ch7 / Revocation] What do you give up by tightening the maximum accepted age of revocation status in a hard-fail client?
A: Tolerance of status-service outages.
Extra: Revocations take effect sooner, but cached answers become unusable sooner too.

---

Q: [Ch7 / Revocation] A service rotates to a new certificate after a key theft but does not revoke the old one. Can the thief still impersonate it?
A: Yes, until the old certificate expires.
Extra: Issuing a replacement does nothing to invalidate its predecessor.

---

Q: [Ch7 / Private CA] A CSR for `payments.internal` has a valid signature. Why is that not enough to issue the certificate?
A: It shows the requester holds the private key, not that they are entitled to the name.
Extra: The CA needs authorization evidence from outside the CSR.

---

Q: [Ch7 / Private CA] Certificates are renewed when 8 hours of validity remain. Can the fleet ride out a 12-hour CA outage?
A: No. A certificate due for renewal as the outage begins expires 4 hours before the CA returns.
Extra: Remaining lifetime at renewal must exceed the longest survivable outage, with margin.

---

Q: [Ch7 / Private CA] During root rotation, why must verifiers trust the new root before any server uses a chain under it?
A: A verifier without the new root would reject those servers.
Extra: Confirm the bundle is loaded by the process, not merely pushed to the host.

---

Q: [Ch7 / Private CA] During planned root rotation, what condition permits removing the old root?
A: Nothing still valid depends on it.
Extra: Removing it earlier breaks peers that have not moved to the new chain.

---

Q: [Ch7 / Private CA] A root's private key is stolen. Why is the overlap used in planned rotation dangerous here?
A: While verifiers still trust the old root, the thief's certificates keep being accepted.
Extra: Compromise response prioritizes removing trust, even where that costs availability.

---

Q: [Ch7 / Private CA] Why do short leaf lifetimes not contain a stolen CA key?
A: The thief can keep issuing fresh certificates.
Extra: Short lifetimes bound the use of an already issued certificate and its stolen leaf key.

---

Q: [Ch7 / Audit] Python code keeps `CERT_REQUIRED` but sets `check_hostname = False`, with no replacement name check. Who can now impersonate the server?
A: Anyone holding a private key and trusted certificate for any other name.
Extra: The chain is still checked, but nothing ties it to the intended server.

---

Q: [Ch7 / Audit] A Node client's custom `checkServerIdentity` logs the hostname and returns `undefined`. What is the effect?
A: Every hostname is accepted.
Extra: The function replaces the default name check, and returning `undefined` signals success.

---

Q: [Ch7 / Audit] A verify callback catches its own exception and returns success. Why is this a bypass?
A: A certificate that triggers the exception is accepted without the check completing.
Extra: Every error path must reject.

---

Q: [Ch7 / Audit] Why is it unsafe to accept a connection merely because a pinned CA certificate appears among those the peer sent?
A: An attacker can attach that public certificate to an unrelated leaf that it never signed.
Extra: Check pins against the validated path, in addition to normal validation.

---

Q: [Ch7 / Audit] A client sends its bearer token and then runs a custom certificate check that aborts on failure. Why is this still broken?
A: The token has already reached an unverified peer.
Extra: No application data may leave before the certificate is accepted.

---

Q: [Ch7 / Audit] An integration test connects successfully to the real server. Why does this not show that validation works?
A: A client that accepts every certificate would pass the same test.
Extra: Test that wrong-name, untrusted and expired certificates are rejected.
