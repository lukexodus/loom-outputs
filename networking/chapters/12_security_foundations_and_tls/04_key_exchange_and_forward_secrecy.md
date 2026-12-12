## Key exchange and forward secrecy

### Advance Organizer

**Where you are.** Chapter 12 builds the security machinery that rides on top of the TCP byte stream you already understand. The previous unit gave you three tools: a hash (a fixed-size fingerprint of data), a MAC (a keyed hash that proves integrity and origin), and key derivation (expanding one secret into several independent keys). The cipher and the MAC both assume that **both ends already hold the same secret**. From clock arithmetic (ch00.it10) you also have the other ingredient: modular exponentiation is easy to compute forward and infeasible to reverse at scale.

**The problem this unit solves.** Two machines that have never met want a shared secret. The only channel between them is the internet, where any router on the path can copy every packet (the passive eavesdropper from the threat model in ch12.it01). If the secret must travel to the peer before use, the eavesdropper copies it too.

**What you will be able to do.**

- Run a small Diffie-Hellman (DH) exchange by hand.
- Explain why an eavesdropper who sees every packet still cannot compute the secret.
- Explain why throwaway (ephemeral) values protect recorded traffic from a later theft.
- Say what DH does *not* give you: proof of who is on the other end.

> [!question] Entry Prediction  
> Alice and Bob will each send one number to the other over a link that Eve watches. Afterward Alice and Bob will hold an identical secret, and Eve, who saw both numbers, will not. **Predict:** what kind of operation could make this possible? Why can't it simply be "Alice sends the secret to Bob"?
>
> > [!check]- Answer & Why  
> > Sending the secret fails because Eve copies it in transit. The workable idea is that each side keeps a private number that never leaves its machine and sends only a *transformed* version of it. The transform must be easy to compute but infeasible to undo, which is the modular exponentiation from ch00.it10. Each side then combines its own private number with the other side's transformed number. If the transform has the right algebraic property, both sides land on the same result. Eve holds only the transformed numbers and cannot undo them.

### Concrete-to-Abstract Model

**Concrete: the paint analogy.** Alice and Bob publicly agree on a common paint color, say yellow. Each secretly picks a private color, mixes it into the yellow, and hands the mixture across the room. Eve sees the yellow and both mixtures. Each person then adds their own private color to the mixture they *received*. Both end up with yellow + Alice's color + Bob's color, so the final shades match. Eve would have to un-mix paint, which is the hard direction. (The analogy fails where it says mixing order doesn't matter. In real DH, the mathematics must guarantee that, which is what the next part shows.)

**Representational: the same flow with numbers.**

```mermaid
sequenceDiagram
    participant A as Alice
    participant E as Eve (sees the wire)
    participant B as Bob
    Note over A,B: Public and agreed in the open: p = 23, g = 5
    Note over A: picks private a = 6 (never sent)
    Note over B: picks private b = 15 (never sent)
    A->>B: A = g^a mod p = 8
    B->>A: B = g^b mod p = 19
    Note over E: sees 23, 5, 8, 19 only
    Note over A: s = B^a mod p = 2
    Note over B: s = A^b mod p = 2
```

**Abstract: the invariant.** Writing $p$ for a prime modulus and $g$ for a fixed base:

$$
A = g^a \bmod p,\qquad B = g^b \bmod p
$$

$$
B^a \bmod p = g^{ba} \bmod p = g^{ab} \bmod p = A^b \bmod p
$$

Exponents commute ($ab = ba$), so each side reaches $g^{ab} \bmod p$ using only its own private exponent and the other side's public value. The shared secret is *computed on both ends*, never transmitted.

| Value | Who knows it | On the wire? |
| --- | --- | --- |
| $p$, $g$ | everyone | yes (public) |
| $a$ | Alice only | never |
| $b$ | Bob only | never |
| $A$, $B$ | everyone | yes |
| $s = g^{ab} \bmod p$ | Alice and Bob | never |

### Worked → Faded Practice + Misconception Repair

**Lookup table.** To keep arithmetic small, here is every power of 5 modulo 23 (the exponent is the top row).

| e | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $5^e \bmod 23$ | 5 | 2 | 10 | 4 | 20 | 8 | 17 | 16 | 11 | 9 | 22 |

| e | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $5^e \bmod 23$ | 18 | 21 | 13 | 19 | 3 | 15 | 6 | 7 | 12 | 14 | 1 |

**Worked example (Alice $a=6$, Bob $b=15$).** The technique is *reduce after every multiplication*. Reducing early keeps numbers small, and the remainder is the same as reducing at the end.

| Step | Computation | Why |
| --- | --- | --- |
| 1. Alice's public value | $5^2=25\to 2$; $5^4=2^2=4$; $5^6=5^4\cdot5^2=4\cdot 2=8$. So $A=8$. | Repeated squaring builds large exponents from small ones. |
| 2. Bob's public value | $5^{15}$ is $5^8\cdot5^4\cdot5^2\cdot5$, which is $16\cdot4\cdot2\cdot5$. Reduce as you go: $64\to18$, $36\to13$, $65\to19$. So $B=19$. | 15 = 8+4+2+1 in binary, so the factors are the powers of two in 15. |
| 3. Swap | The wire carries 8 and 19. | Only transformed values travel. |
| 4. Alice's secret | $19^2=361\to16$; $19^4=16^2=256\to3$; $19^6=3\cdot16=48\to 2$. So $s=2$. | She combines the public value she received with her private $a$. |
| 5. Bob's secret | $8^2\to18$; $8^4\to2$; $8^8\to4$; $8^{15}=4\cdot2\cdot18\cdot8\to 2$. So $s=2$. | He combines the public value he received with his private $b$. |

Both sides computed $g^{90}=2$. Alice's route is $(g^{15})^6$ and Bob's is $(g^{6})^{15}$.

**What Eve can do.** She sees 23, 5, 8, 19. To recover $a$ she must find the exponent with $5^a \equiv 8$. The table gives $a=6$ at a glance, after which $19^6 = 2$. This works **only because $p=23$ is tiny**. There are just 22 exponents to try. Real exchanges use a modulus of 2048 bits or more, where trial is hopeless and no efficient classical method for reversing the operation is known. This one-way property is the whole security argument.

**Faded step.** Now Alice picks $a=3$ and Bob picks $b=10$, with the same $p=23$ and $g=5$.

> [!question] Faded Step  
> Using the table: (1) what are $A$ and $B$? (2) Compute Alice's secret $B^a \bmod 23$ by squaring and reducing. (3) Confirm it with the shortcut $5^{ab}$.
>
> > [!check]- Answer & Why  
> > (1) $A=5^3=10$ and $B=5^{10}=9$, both read from the table.  
> > (2) $9^2=81\to12$ (since $81-69=12$), then $9^3=12\cdot9=108\to 16$ (since $108-92=16$). So $s=16$.  
> > (3) $ab=30$. The table repeats every 22 exponents because $5^{22}=1$, so $5^{30}=5^{8}=16$. ✓  
> > The shortcut works because $g^{ab}$ is the same number whichever private exponent is applied first. That is the invariant doing its work.

**Ephemeral keys and forward secrecy.** An *ephemeral* value is generated fresh for one connection and deleted afterward. Suppose recordings of encrypted traffic sit in an archive, and years later an attacker steals a long-term secret from the server. **Forward secrecy** is the property that this theft does *not* unlock the old recordings.

| Design | What the server holds long-term | After theft, old recordings are... |
| --- | --- | --- |
| Static DH (same $b$ forever) | $b$ itself | **readable**: for every recorded $A$, compute $A^b$ |
| Ephemeral DH (new $b$ per connection, then erased) | nothing that determines any past $b$ | **still protected**: each $b$ is gone |

Ephemeral exchange adds almost no extra cost, and the abbreviations DHE and ECDHE (the E means ephemeral) mark it in cipher-suite names.

**The elliptic-curve version.** An elliptic-curve exchange runs the same protocol in a different mathematical group. The "combine" operation is adding points on a curve rather than multiplying numbers modulo $p$. "Repeated multiplication $g^a$" becomes "repeated point addition $a\cdot G$" from a public starting point $G$. Forward is fast, and recovering $a$ from $a\cdot G$ is infeasible at real sizes. The invariant is unchanged: $b\cdot(a\cdot G)=a\cdot(b\cdot G)$. The payoff is size: an elliptic-curve exchange at about 128-bit security uses roughly 32-byte public values (X25519 is the common example), where modular DH needs around 3072 bits. You will not do curve arithmetic here. The contract is identical.

| Modular DH | Elliptic-curve DH |
| --- | --- |
| public base $g$ | public starting point $G$ |
| public value $g^a \bmod p$ | public value $a\cdot G$ |
| shared $g^{ab}$ | shared $ab\cdot G$ |
| hard to reverse: given $g^a$, find $a$ | hard to reverse: given $a\cdot G$, find $a$ |

**Misconception repair 1: "Diffie-Hellman proves who the other party is."** It does not. DH defeats a *passive* eavesdropper, but an *active* man-in-the-middle (Mallory, who can alter packets) simply runs two separate exchanges. Here Mallory picks $m=9$, so $M=5^9=11$.

| Event | Alice side | Bob side |
| --- | --- | --- |
| Alice sends $A=8$ | Mallory intercepts it and sends $M=11$ to Bob | Bob believes $11$ is Alice's value |
| Bob sends $B=19$ | Mallory intercepts it and sends $M=11$ to Alice | Alice believes $11$ is Bob's value |
| Secret computed | Alice: $11^6 \to 9$ (Mallory: $8^9\to9$) | Bob: $11^{15}\to10$ (Mallory: $19^9\to10$) |

Alice shares **9** with Mallory and Bob shares **10** with Mallory. Mallory can decrypt, read, and re-encrypt everything while both victims see a perfectly valid exchange. Nothing in the numbers says *whose* they are. This is the authenticity gap from the threat model, and plain DH cannot close it. The next unit begins the work of tying an exchange to an identity.

**Misconception repair 2: "A shared secret must be sent to the peer before it can be used."** The shared secret never crosses the network. Each side *derives* it from a private number plus a public value. This is also why the output still goes through key derivation (ch12.it03): the raw $s$ is turned into independent cipher and MAC keys rather than used directly.

### Exit Check (Production & Transfer)

> [!question] Exit Check  
> A server reuses the *static* value $b=15$ for every client (with $p=23$, $g=5$). An attacker recorded two sessions, in which clients sent public values $A_1=8$ and $A_2=10$. Months later the attacker steals $b$.
>
> (a) Compute both session secrets. (b) In one or two sentences, explain why ephemeral exchange would have prevented this. (c) Name which part of the threat model (confidentiality, integrity, authenticity) ephemeral DH protects and which it leaves open.
>
> > [!check]- Answer & Why  
> > (a) Session 1: $8^{15}\bmod 23=2$ (worked above). Session 2: $10^{15}\bmod23$. Since $10=5^3$, this is $5^{45}=5^{1}=5$ (45 mod 22 = 1), so the secret is **5**. The attacker needs only the stolen $b$ and the public values already in the recording.  
> > (b) With ephemeral exchange, the server would have used a fresh $b$ for each session and erased it afterward. The stolen long-term material would contain no past $b$, so nothing would link the recorded public values to their secrets.  
> > (c) Ephemeral DH protects **confidentiality** of recorded sessions against later key theft, and against a passive eavesdropper in general. It leaves **authenticity** open: Mallory's two-exchange attack still works, because the numbers do not identify their sender.  
> > (Caveat: with $p=23$ the attacker could also have brute-forced the exponents. The theft scenario matters at real sizes, where brute force is infeasible.)

### Retention Anchors

**Core primitives**

- Public parameters $p, g$ (or the curve and $G$), private exponents $a, b$, public values $g^a, g^b$, shared secret $g^{ab}$.
- Easy forward, infeasible-to-reverse exponentiation is the only security assumption here. Quantum computers running Shor's algorithm would break both modular and elliptic-curve versions, which is why post-quantum alternatives exist.

**Causal edges**

- Exponents commute, so both sides compute the same $g^{ab}$.
- The secret is derived, never sent, so a wire observer cannot copy it.
- Fresh $a, b$ per connection, erased after use, so later theft of long-term material cannot decrypt recorded traffic (forward secrecy).
- Raw $s$ feeds key derivation to produce independent keys.

**Boundary conditions**

- Plain DH is unauthenticated: an active man-in-the-middle can run two separate exchanges.
- Small $p$ (like 23) can be brute-forced. Real security needs 2048+ bit moduli or 255-bit curves.
- Forward secrecy protects *past* sessions, not the session in which a private value is exposed while it still exists.
- Elliptic-curve DH is the same protocol in a different group, chosen for smaller, faster values.

**Next:** ch12.it05 adds digital signatures and public-key identity, the missing piece for knowing *who* ran the exchange with you.
