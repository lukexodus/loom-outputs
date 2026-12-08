---
deck: Learning::ctf_05_network_traffic_analysis
tags: [weave, ch05]
status: draft
---

Q: [Ch5 / TLS handshake visibility] Why are the ClientHello and ServerHello always readable on the wire, in both TLS 1.2 and 1.3?
A: The two sides share no keys yet, so the first messages that negotiate the keys cannot be encrypted.
Extra: Whatever is sent before key agreement completes is plaintext by necessity, so this is where the SNI, version, and suite are exposed.

---

Q: [Ch5 / Certificate exposure] Why can you read the server certificate's names in a TLS 1.2 capture but not in a TLS 1.3 capture?
A: TLS 1.2 sends the Certificate before encryption starts. TLS 1.3 sends it after the ServerHello, already under handshake keys.
Extra: In TLS 1.3 the key schedule completes earlier, so more of the handshake falls inside the encrypted part.

---

Q: [Ch5 / SNI] A colleague says "TLS 1.3 hides the SNI by default." What is the correction, and what evidence supports it?
A: The SNI sits in the ClientHello, which stays plaintext in TLS 1.3. It is hidden only if the client uses Encrypted Client Hello (ECH). Capture C showed the SNI readable in a TLS 1.3 session.
Extra: The version of TLS does not hide the SNI. Only ECH does, and ECH needs both client and server support.

---

Q: [Ch5 / Negotiated version] The ClientHello is labelled `TLSv1`. Why can't you report that as the negotiated version, and where do you look instead?
A: That label is a legacy compatibility field, not the outcome. Read the ServerHello version (`0x0303`) and, for TLS 1.3, its `supported_versions` extension.
Extra: The server decides the version and suite, so the ServerHello is the authority. The ClientHello only lists what the client offers.

---

Q: [Ch5 / Metadata after encryption] Once encryption has started, which observables remain, and why do they survive?
A: Record sizes, timing, direction, and who spoke first. Encryption hides content, not the framing and scheduling of the packets that carry it.
Extra: This is why "encrypted means nothing to see" is false. These are the only features available when no key exists.

---

Q: [Ch5 / Triage trigger] A capture has no ClientHello (it starts mid-connection). What is the right move, and why?
A: Stop and re-triage. Decryption is likely impossible because the negotiation material is missing.
Extra: The key or key log is tied to the handshake's random values and exchange, so a capture without that handshake gives the key nothing to attach to.

---

Q: [Ch5 / RSA key eligibility] ServerHello shows `TLS_RSA_…`, TLS 1.2, and a handshake type-16 frame exists. Why is the server's RSA private key now eligible?
A: With RSA key exchange, the client sent the pre-master secret encrypted to the server's public key, and that ClientKeyExchange (type 16) is on the wire. The private key can decrypt it.
Extra: Anything recoverable from the capture plus the long-term key means there is no forward secrecy.

---

Q: [Ch5 / Key log vs RSA key] Why does a key log work for ECDHE and TLS 1.3 sessions when an RSA private key does not?
A: With ephemeral exchanges the session secret is never sent in recoverable form, and the long-term key only signs. A key log hands you the session secrets directly, so the exchange type is irrelevant.
Extra: Rule of thumb: `TLS_RSA_` and TLS ≤1.2 means the key is eligible. ECDHE, DHE, or TLS 1.3 means you need a key log.

---

Q: [Ch5 / Choosing the method] You hold a server private key, but the ServerHello suite starts with `ECDHE`. What do you do, and what would you expect if you loaded the key anyway?
A: Stop and look for a key log. Loading the key anyway gives zero decrypted hits, not garbled output.
Extra: The key never touches an ephemeral session secret, so the decryptor finds nothing to decrypt and stays silent.

---

Q: [Ch5 / Proof of decryption] After setting `-o` with a key, why is a before/after hit count the only acceptable proof that it worked?
A: Decryption is silent on failure. A saved preference or a clean run proves nothing, so success means the count of decrypted protocol frames (e.g. HTTP) rises above 0.
Extra: Run the same filter without the `-o` option first and with it second, then compare the counts.

---

Q: [Ch5 / Zero hits] A decrypt run returns zero HTTP hits. Why is "there is no HTTP in this capture" the wrong first conclusion?
A: Zero hits is what a wrong key, wrong suite, or missing handshake looks like. Recheck the key file, then the ServerHello suite, then confirm the handshake is in the capture.
Extra: Reading failure as absence makes you abandon a capture that holds the answer. Check the suite line rather than retrying blindly.

---

Q: [Ch5 / tshark options] You decrypted successfully in one tshark command, then ran a second command to export objects and got nothing. What is the likely cause?
A: Each tshark invocation needs its own `-o` settings, because preferences do not carry over between runs.
Extra: Put the same `-o` in every command, including the export step.

---

Q: [Ch5 / Export verification] Why verify exported files with `file` and a hash instead of trusting their extensions?
A: Extensions come from the URL, not the content. Here 3 of 11 files named `.png` or `.ico` were really 404 HTML pages.
Extra: `file` identifies the real type, and the hash gives a stable identity for lookups and for reporting.

---

Q: [Ch5 / Timing analysis] What is the gap g_i in metadata-only analysis, and why is a narrow band of gaps worth a closer look?
A: g_i = t_{i+1} − t_i, the time between consecutive connection starts. Timer-driven software produces near-constant gaps, which show as a narrow band.
Extra: A band is a reason to investigate, not a verdict, because legitimate timers (updates, health checks) produce the same shape.

---

Q: [Ch5 / Regularity vs malware] A flow's gaps cluster tightly at about 60 s. Why can't you call it beaconing malware on that alone?
A: Regular timing is produced by any scheduler, benign or malicious. You need corroborating evidence, such as SNI, certificate claims, and per-connection byte counts.
Extra: Treat regularity as a pointer. Identity claims and size patterns decide whether it is suspicious.

---

Q: [Ch5 / Timing artifacts] You see many gaps near 1 s in a gap list. What artifact might this be, and how do you rule it in or out?
A: SYN retransmissions create spurious short gaps near 1 s. Count only connection starts that completed the handshake (e.g. filter on ClientHellos).
Extra: Jitter widens the band, while retransmissions inject false gaps. Both distort the band you are trying to measure.

---

Q: [Ch5 / Certificate trust limits] The server certificate is valid, with a matching DNS name and a reputable issuer. What does that establish and what does it not?
A: It establishes the claimed name and issuer. It does not establish what the encrypted payload contains.
Extra: A valid certificate speaks to identity only. Attackers can obtain valid certificates too.

---

Q: [Ch5 / Boundary condition] Port 443 shows zero `tls` hits in tshark. What should you conclude, and why?
A: The traffic is not TLS, so re-triage the protocol rather than hunting for keys.
Extra: Port numbers are conventions, so confirm the protocol from the protocol hierarchy before applying TLS techniques.

---

Q: [Ch5 / Transfer: when to quit] Metadata analysis shows no pattern after three different views. What is the correct decision?
A: Mark it unresolved and move on, and at the 15-minute mark leave the flow regardless.
Extra: The time cap prevents one stubborn flow from consuming the budget for the others.

---

Q: [Ch5 / Transfer: first command] You are handed an unknown encrypted capture and a clock. Which command gives you the SNI, version, and suite first, and which field decides your decryption method?
A: `tshark -r FILE -Y tls.handshake`. The suite in the ServerHello decides: `TLS_RSA_…` allows a private key, anything ECDHE/DHE/TLS 1.3 requires a key log.
Extra: Starting from the handshake tells you in seconds whether decryption is even possible and which secret you need.

---

Q: [Ch5 / Transfer: isolating the flow] What display filter isolates ClientHellos so you can compute connection gaps for a flow?
A: `tls.handshake.type == 1`.
Extra: Handshake type 1 is ClientHello and type 2 is ServerHello, and filtering on ClientHellos gives one timestamp per connection start.
