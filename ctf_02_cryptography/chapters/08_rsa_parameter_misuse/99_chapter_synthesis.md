## Chapter 8 Synthesis: RSA Parameter Misuse

### Cross-Unit Mental Model Map

<svg xmlns="http://www.w3.org/2000/svg" fill="none" height="20" viewbox="0 0 20 20" width="20"><path d="M15.6779 1.54347C16.4878 1.63939 17.1934 1.83691 17.8097 2.28468C18.1832 2.55605 18.512 2.88484 18.7833 3.25832C19.2473 3.89713 19.4425 4.63159 19.5343 5.47902C19.6243 6.30991 19.6232 7.35182 19.6232 8.64406V11.356C19.6232 12.6479 19.6243 13.6893 19.5343 14.52C19.4425 15.3677 19.2474 16.1028 18.7833 16.7417C18.512 17.1152 18.1832 17.444 17.8097 17.7153C17.1707 18.1796 16.4358 18.3755 15.588 18.4673C14.7571 18.5573 13.7152 18.5552 12.423 18.5552H7.5763C7.27438 18.5552 6.98614 18.5552 6.71106 18.5542L10.5812 11.2124L17.6398 14.9556C17.6825 14.7787 17.7186 14.5725 17.7452 14.3267C17.8223 13.6153 17.8234 12.6882 17.8234 11.356V8.64406C17.8234 7.31181 17.8223 6.38478 17.7452 5.67336C17.67 4.97876 17.5305 4.59695 17.3263 4.31593C17.166 4.09533 16.9717 3.90104 16.7511 3.74074C16.4702 3.53673 16.0888 3.39801 15.3947 3.32277C15.2018 3.30188 14.9931 3.28711 14.7648 3.2759L15.6779 1.54347ZM13.0177 1.44386L12.0685 3.24465H7.5763C6.24398 3.24465 5.31703 3.2457 4.60559 3.32277C3.91097 3.39803 3.52919 3.53656 3.24817 3.74074C3.02747 3.9011 2.83333 4.09523 2.67297 4.31593C2.46882 4.59695 2.33026 4.97876 2.25501 5.67336C2.17794 6.38478 2.17688 7.31178 2.17688 8.64406V11.647C2.2472 11.5791 2.33529 11.4992 2.47083 11.3775L2.96008 10.938C3.9972 10.0064 4.51573 9.54028 5.12708 9.34426C5.48622 9.22914 5.86404 9.18272 6.24036 9.20754C6.83273 9.24667 7.40373 9.52966 8.46008 10.0884L4.06751 18.4214C3.36338 18.3148 2.74138 18.1155 2.19055 17.7153C1.81703 17.444 1.4883 17.1152 1.21692 16.7417C0.752707 16.1027 0.556817 15.3678 0.464967 14.52C0.375004 13.6893 0.376099 12.6479 0.376099 11.356V8.64406C0.376099 7.35182 0.374951 6.30991 0.464967 5.47902C0.556824 4.63147 0.75282 3.89719 1.21692 3.25832C1.4883 2.88479 1.81703 2.55607 2.19055 2.28468C2.82944 1.82056 3.56369 1.62459 4.41126 1.53273C5.24215 1.44271 6.28403 1.44386 7.5763 1.44386H13.0177ZM14.3282 5.89211C15.4251 5.89211 16.3146 6.7816 16.3146 7.87844C16.3144 8.9751 15.425 9.86379 14.3282 9.86379C13.2317 9.86365 12.3431 8.97501 12.3429 7.87844C12.3429 6.78168 13.2315 5.89225 14.3282 5.89211Z" fill="currentColor" /></svg>

**How to read the map.** Everything descends from the inverse/gcd primitive (it01) and the toy RSA cycle (it02). The chapter then splits into two recover-the-key paths (factor directly, or steal a factor via gcd) and two recover-the-message-without-the-key paths (small-e root, broadcast CRT). Every path funnels into the audit signature (it07), whose *order* is the whole point: cheap, modulus-size-independent checks first, factoring last.

---

### Side-by-Side Discrimination Table

| Pair | A vs B — when to pick which | Failure mode if you pick wrong |
| --- | --- | --- |
| **Factorable modulus (it03) vs Shared primes (it04)** | One modulus only → factor it (check bitlen first). Two or more moduli in the bundle → gcd sweep *before* any factoring. | Factoring a bundle key wastes minutes when a pairwise gcd answers in microseconds; gcd sweep on a single modulus is meaningless. |
| **Shared primes (it04) vs Common-modulus (it07 near-miss)** | Shared primes: *different* n, shared factor p. Common-modulus: *same* n, *different* e. | Applying a gcd sweep across a same-n/different-e pair returns n itself (full duplicate) or 1 — not the bug; you need the extended-euclid/common-modulus relation. |
| **Small-e root (it05) vs Broadcast (it06)** | k=1 ciphertext → single integer e-th root. k≥e ciphertexts, same message, distinct pairwise-coprime moduli → CRT first, *then* root. | Rooting each of k ciphertexts individually fails (each has wrapped); running CRT on k<e moduli gives a non-perfect power → root check fails. |
| **Integer root by binary search vs float root** | Always binary search on integers, verify `m**e == c`. Never floating point at any precision. | Float corruption yields trailing-byte garbage with no error signal; you debug precision instead of re-triaging to a different misuse class. |
| **`e·d ≡ 1 mod φ` vs `mod n`** | The inverse is taken modulo φ=(p−1)(q−1). n is public and wrong for this. | d is wrong, decrypt gives garbage; `e*d % phi == 1` check catches it immediately. |
| **Bit-length triage vs factoring** | 269–270 bits → lookup/tool feasible; 1024+ bits → stop, look elsewhere. | Burning an hour on a tool that cannot finish, or trusting a digit-mis-copied factor (always re-run `p*q==n`). |

---

### Interleaved Practice Set

> [!question] Problem 1 — Bundle triage (it03 + it04 + it07)  
> A CTF drops `values.txt` with three lines: `n1 = 0x…` (270 bits), `n2 = 0x…` (270 bits), `c = 0x…`, `e = 65537`. No primes given. You have 20 minutes. What is your *first* command, and why not run `factor n1` first?

> [!check]- Answer & Why  
> First command: compute `gcd(n1, n2)`. Rationale is the it07 audit order — gcd is a cheap, modulus-size-independent check that answers a question factoring a *single* key can never answer (it04's decision trigger: the moment a bundle has ≥2 moduli, sweep before factoring). Only if `gcd(n1,n2) == 1` do you fall through to the factor-DB / bit-length check on n1 (it03). With e=65537 the small-exponent path (it05/it06) is already ruled out — large e means no no-wrap root. Confirm the gcd result satisfies `1 < g < min(n1,n2)` before declaring shared-prime confirmed (it04's false-positive check).

> [!question] Problem 2 — Two ciphertexts, one modulus (it02 + it07 near-miss)  
> You receive `n` (1024 bits), `e1 = 3`, `e2 = 65537`, `c1`, `c2`, and a note "same flag, encrypted twice." Bit-length triage says 1024 is infeasible to factor, and there is only one modulus. Which attack class is this, and which cheap check do you run?

> [!check]- Answer & Why  
> This is the **common-modulus** signature: same n, different e, same message — the it07 near-miss twin of broadcast. Do *not* run a gcd sweep across moduli (there is only one modulus) and do *not* try CRT across moduli (wrong axis). Instead use the extended-euclid relation on the exponents: since gcd(e1,e2)=1, find a,b with `a·e1 + b·e2 = 1`, then `c1^a · c2^b mod n = m`. The cheap check that distinguishes this from broadcast is "how many distinct n's?" — one here, many there. The it01 inverse primitive underlies the exponent Bezout step.

> [!question] Problem 3 — Broadcast with a twist (it05 + it06)  
> Three ciphertexts of the same short message under e=3 with moduli N1, N2, N3. Your gcd sweep returns 1 for all pairs. You run CRT, get X, take the integer cube root, and `root**3 == X` **fails** — the root is not exact. What are the two most likely causes, and what do you check?

> [!check]- Answer & Why  
> (1) **k < e in effect** — one of the three moduli may be corrupt/mis-copied, effectively leaving fewer than 3 valid pairwise-coprime congruences, so CRT output is only a congruence class, not the true m³ (it06 boundary condition). Re-verify each N is prime-product-consistent and distinct. (2) **Different underlying plaintexts** — the three ciphertexts do not share the same m, so combination is mechanically valid but produces a non-perfect-power number (it06 boundary condition: "that failure *is* the signal"). The exact-root-verify step (it05's non-negotiable `m**e == c` discipline) is precisely what surfaces both failures — a float root would have silently returned garbage. Do not tune precision; re-triage.

> [!question] Problem 4 — Small e, big modulus, but wrapped (it05 boundary + it02)  
> e=3, N is 64 bits, flag integer m is 40 bits. You attempt the small-exponent no-wrap root and `root**3 == c` fails. Is the attack wrong, or is your premise wrong? What does the prediction heuristic say?

> [!check]- Answer & Why  
> The premise is wrong. The it05 prediction heuristic: `e × bitlen(m) = 3 × 40 = 120` vs `bitlen(N) = 64` — 120 is *comfortably over* 64, predicting **wraparound**. So `c = m³ mod N ≠ m³`, and no integer root can recover m; the exact-root verify correctly fails. This is not a bug to fix — it is out of the no-wrap procedure's scope, so re-triage (it05 error trap #2). With one modulus, e=3, and wraparound, none of the chapter's no-key paths apply; you'd need the factors (it03/it04) or escalate (it07).

---

### Novel Transfer Challenge

> [!question] Transfer — The multi-signal bundle  
> A challenge hands you five artifacts: `N1, N2, N3` (all 512 bits, all distinct), `c1, c2, c3` under **e=3**, plus a fourth `N4` (300 bits) with its own `c4` and `e=65537`. There is no stated relation between the four moduli. The flag is stated to be the *same message* in c1, c2, c3. Design your full attack plan in audit order, state which checks you run and what result would confirm each misuse class, and explain why you should *not* start by factoring N4. (No forward units — use only this chapter.)

> [!check]- Answer & Why  
> **Audit order (it07), cheapest first:**
>
> 1. **Pairwise gcd across all four moduli** — ⁶⁄₂ = 15 comparisons (it04: the sweep is C(n,2), not n−1; the common trap is checking only n−1 pairs). This runs in microseconds regardless of size and must come before factoring. If any `1 < gcd < min` → shared-prime confirmed (it04), recover p, φ, d, decrypt. If a gcd equals the smaller modulus → full key duplication (different bug, same family).
> 2. **Assume gcds all = 1** (the likely setup). Now split by exponent, not by size:
>
>    - c1,c2,c3 have **e=3 and k=3** with stated same message and pairwise-coprime moduli (gcd=1 confirmed in step 1) → **broadcast attack** (it06): CRT combine → X, integer cube root, verify `root**3 == X`. This is the intended primary path.
>    - c4 has **e=65537** — it05's decision trigger fires *against* the small-exponent path (large e), so the no-wrap root is out. N4 at 300 bits is factorable by lookup *in principle* (it03: sub-~270 is trivial, 300 is borderline — try gp/ecm with a timebox), but that is a **separate** challenge component, not part of recovering the shared flag.
> 3. **Why not factor N4 first:** factoring is the only test whose cost scales with modulus size (it07 causal edge); it answers nothing about c1–c3, which are a same-message broadcast problem already solvable with no key at all. it07's refuted misconception applies directly — NahamCon's e=3 cube-root broke the ciphertext with n *never* factored. Leading with a 300-bit factor attempt burns the timebox on the wrong axis.  
>    **Boundary/verification discipline:** confirm pairwise coprimality *before* trusting CRT (it06); always exact integer root + cube-back check (it05), never float; if the cube-back fails, suspect k<e or mismatched plaintexts (it06) rather than tuning precision. If N4's factor attempt is timeboxed out, escalate it rather than forcing a script (it07).
