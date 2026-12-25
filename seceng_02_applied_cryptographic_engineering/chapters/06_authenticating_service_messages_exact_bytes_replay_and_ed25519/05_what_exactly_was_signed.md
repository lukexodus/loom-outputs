## What Exactly Was Signed?

### Advance Organizer

**Where you are.** You can check that a service message is unaltered, fresh and not a repeat. This unit asks what a passing signature check actually tells you.

**What you bring:**

- **Domain-separation labels:** putting a purpose label into key derivation gives each purpose its own key.
- **Replay:** a message with a valid tag or signature can arrive twice, so you need a time limit and a record of used message IDs.
- **Ed25519:** the private key signs exact bytes, and the public key can only check the 64-byte signature.

**The problem.** A service receives a signed message and must decide whether to act. A correct Ed25519 call can sit inside code that still accepts forged or misdirected messages.

**Three new ideas:**

| Idea | Plain meaning |
| --- | --- |
| Signed token with a header | One string carrying a description, a statement and a signature |
| Verifier-pinned algorithm and key | The checking service decides in advance *how* to check |
| Purpose and audience binding | The signed bytes say *what* the message is for and *who* should act on it |

**Words used throughout.** A **token** is that one string. The **signer** creates it, and the **verifier** checks it and acts. **JSON** is a text format for name–value pairs such as `{"amount": 500}`. **Base64url** is Base64 with two symbols swapped so the text is safe inside web addresses.

> [!question] Entry Prediction  
> An orders service signs refund approvals with Ed25519. The refunds service checks them with the orders service's public key, which is not secret. Here is the production code.
>
> 
>
```python
def handle_refund(token):
    h_b64, b_b64, s_b64 = token.split(".")
    header = json.loads(b64url_decode(h_b64))
    signed = f"{h_b64}.{b_b64}".encode()
    sig = b64url_decode(s_b64)

    if header["alg"] == "Ed25519":
        Ed25519PublicKey.from_public_bytes(ORDERS_PUBLIC_BYTES).verify(sig, signed)
    elif header["alg"] == "HS256":   # HMAC-SHA256
        expected = hmac.new(ORDERS_PUBLIC_BYTES, signed, sha256).digest()
        if not hmac.compare_digest(expected, sig):
            raise Rejected("bad tag")

    claims = json.loads(b64url_decode(b_b64))
    refund(claims["order"], claims["amount"])
```
>
> An attacker has the public key but not the private key. Can they make `refund` run with an amount of their choice? Name the line or lines that allow it.

> [!check]- Answer & Why  
> Yes, in two ways.
>
> 1. They write `"alg": "HS256"` and compute an HMAC using the public key bytes as the HMAC key. The verifier computes the same value and accepts.
> 2. They write any other value, such as `"banana"`. Neither branch runs, nothing raises, and execution continues to `refund`. This is **failing open**.
>
> The shared root cause is that `header["alg"]`, which the sender writes, decides what checking happens.

### Concrete-to-Abstract Model

#### A grounded case

Before encoding, a token has a **header** (how it claims to be made) and a **body**. The body holds **claims**, which are the statements the signer is making.

```text
header: {"alg": "Ed25519"}
body:   {"purpose": "refund-approval",
         "aud": "refunds.prod",
         "exp": 1798156800,
         "id": "r-7f3a",
         "order": "A-1001",
         "amount": 500}
```

| Claim | Meaning |
| --- | --- |
| `purpose` | What kind of statement this is |
| `aud` (**audience**) | The one service that should act on it |
| `exp` (**expiry**) | The time, in seconds since 1 January 1970, from which it must be refused |
| `id` | A unique message ID, used to stop repeats |

On the wire it becomes three parts joined by dots:

```text
base64url(header) . base64url(body) . base64url(signature)
```

The signature covers the characters of the first two parts, including the dot between them. Base64url never produces a dot, so splitting on dots is unambiguous. The verifier checks the characters **as received** and never rebuilds the JSON first. This is raw-body verification again.

#### A real-world form

The widely used **JWT** (JSON Web Token) standard has this three-part shape in its signed form. Its best-practice document, RFC 8725, is being revised, and the replacement had not yet been published as an RFC when checked for this unit. The revision draft requires that no key ever serves two algorithms. In real JWT libraries, note that the older algorithm name `EdDSA` has been marked deprecated in favor of exact names such as `Ed25519`. [datatracker.ietf.org](https://datatracker.ietf.org/doc/draft-ietf-oauth-rfc8725bis/)[datatracker.ietf.org](https://datatracker.ietf.org/doc/draft-ietf-jose-fully-specified-algorithms/13/)

#### The structure

```mermaid
flowchart TD
    subgraph CONFIG["Verifier settings, fixed before any token arrives"]
        R["Algorithm: Ed25519<br/>Key: orders public key"]
        M["Purpose: refund-approval<br/>My name: refunds.prod"]
    end
    T["Token: header, body, signature<br/>(anyone can write these)"] --> V{"Signature valid?"}
    R --> V
    V -- no --> X["Reject"]
    V -- yes --> C{"Header, purpose,<br/>audience, expiry OK?"}
    M --> C
    C -- no --> X
    C -- yes --> O{"ID unused?"}
    O -- no --> X
    O -- yes --> A["Do the action once"]
```

Look for the arrow that is **missing**: nothing in the token selects the algorithm or the key. To **pin** them means to write them into the verifier's own settings.

#### The invariant

**Rules come from the verifier. Facts come from the token, and only after its signature passes.**

$$
\text{accept} \iff \text{SigOK}_{\text{pinned alg, pinned key}} \land (\text{purpose} = \text{mine}) \land (\text{aud} = \text{me}) \land (\text{now} < \text{exp})
$$

An action that must happen only once also needs the ID claimed in one atomic step.

A valid signature establishes one thing: a holder of the private key signed these exact bytes. It does not say who they are for, what they are for, or whether they were used already. Those answers must be **inside the signed bytes** and **checked by the verifier**.

#### Two connections

- **Domain separation.** With HKDF, you separated purposes through the `info` input. Plain Ed25519 signing has no such input, so the purpose label goes inside the message. Using a separate signing key for each purpose adds a second wall and limits the blast radius.
- **Envelope headers.** Your ciphertext envelope named its algorithm, and the reader allowed only listed values. Here the verifier can be stricter: one key, one algorithm, no choice.

### Worked -> Faded Practice + Misconception Repair

#### Worked example, part 1: break the verifier

| Step | What the attacker does | Why it works |
| --- | --- | --- |
| 1. Collect | Obtains the public key and learns the token format | Neither is secret, and the design must survive both being known |
| 2. Find the choice | Sees that `alg` in the header picks the code path | The sender controls the header |
| 3. Pick the weak path | Chooses `HS256` | With HMAC, the key that checks a tag can also create one |
| 4. Forge | Writes any claims, then computes HMAC-SHA256 over `header.body` with the public key bytes as key | Every input is known to the attacker |
| 5. Submit | Sends `header.body.tag` | The verifier repeats step 4 and gets the same tag |

The constant-time comparison is correct, and so is HMAC. The bug is in how they were **composed**: Ed25519 promised "checking gives no forging power," and the code let the sender swap in an algorithm without that promise.

#### Worked example, part 2: fix it

```python
import base64, json, time
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PublicKey
from cryptography.exceptions import InvalidSignature

# Settings: fixed before any token arrives
ORDERS_KEY      = Ed25519PublicKey.from_public_bytes(ORDERS_PUBLIC_BYTES)
EXPECTED_HEADER = {"alg": "Ed25519"}
MY_PURPOSE      = "refund-approval"
MY_NAME         = "refunds.prod"

def b64url_decode(s):
    return base64.urlsafe_b64decode(s + "=" * (-len(s) % 4))

def verify_refund_token(token, now):
    try:
        h_b64, b_b64, s_b64 = token.split(".")
        signed = f"{h_b64}.{b_b64}".encode("ascii")
        ORDERS_KEY.verify(b64url_decode(s_b64), signed)   # 1
        header = json.loads(b64url_decode(h_b64))
        claims = json.loads(b64url_decode(b_b64))
    except (ValueError, InvalidSignature):
        raise Rejected("bad token")

    if header != EXPECTED_HEADER:                          # 2
        raise Rejected("unexpected header")
    if claims.get("purpose") != MY_PURPOSE:                # 3
        raise Rejected("wrong purpose")
    if claims.get("aud") != MY_NAME:                       # 4
        raise Rejected("wrong audience")
    exp = claims.get("exp")
    if type(exp) is not int or now >= exp:                 # 5
        raise Rejected("expired or no expiry")
    return claims

def handle_refund(token):
    claims = verify_refund_token(token, int(time.time()))
    if not claim_once(claims["id"], keep_until=claims["exp"]):   # 6
        raise Rejected("already used")
    refund(claims["order"], claims["amount"])
```

`claim_once` is your atomic deduplication store: it returns true only for the first caller with a given ID.

| Line | Causal reason |
| --- | --- |
| 1 | One key and one algorithm, so there is no branch for a sender to steer. No claim is read before this passes. |
| 2 | The header is **compared**, never **obeyed**. |
| 3 | Stops another kind of statement being read as a refund approval. |
| 4 | Stops an approval for another service being used here. |
| 5 | A missing expiry is a rejection, not "never expires." |
| 6 | Expiry limits *when* a token works; the ID record limits *how many times*. |

#### Misconception 1: "The signature is valid, so the message was meant for us"

Each token below carries a **genuine** signature from the orders key.

| Genuine token | Where someone sends it | What stops it |
| --- | --- | --- |
| A warehouse pick list | Refunds | `purpose` and `aud` |
| A test approval for `refunds.staging` | Production refunds | `aud` |
| Last month's approval | Refunds | `exp` |
| Today's approval, already paid | Refunds | `id` record |

Replay defense alone misses the first row: the refunds store has never seen the warehouse token's ID. HTTPS does not help either, because an attacker can send a token through their own encrypted connection. The pipe protects bytes in transit and says nothing about what the token was meant for.

#### Misconception 2: "The header tells us how to verify, and it is signed anyway"

This reasoning is circular:

1. To trust the header, you must first verify the signature.
2. To verify the signature, you must already know the algorithm and key.
3. So at the moment of choosing them, the header is **unverified input**.

An allow-list of `{"Ed25519", "HS256"}` rejects `"banana"` but still lets the sender choose HMAC. Pinning removes the choice.

> [!question] Faded Step 1: the token brings its own key  
> A warehouse service uses this code. The algorithm is fixed to Ed25519.
>
> 
>
```python
key = Ed25519PublicKey.from_public_bytes(b64url_decode(header["key"]))
key.verify(sig, signed)
```
>
> How is a token forged? What replaces these two lines?

> [!check]- Answer & Why  
> The attacker generates their **own** key pair, puts their public key in `header["key"]`, and signs with their private key. Verification succeeds, and it proves only that the sender holds the private key matching a key the sender supplied.
>
> 
>
```python
ORDERS_KEY.verify(sig, signed)
```
>
> Also require `header == {"alg": "Ed25519"}`, so a token carrying an unexpected `key` field is refused. A correct algorithm with a sender-chosen key is still no authentication.

> [!question] Faded Step 2: complete the warehouse checks  
> Signature verification is already correct. The warehouse service is named `warehouse.prod` and acts on pick lists, labelled `pick-list`. Fill the blanks.
>
> 
>
```python
if claims.get("purpose") != ______:  raise Rejected("wrong purpose")
if claims.get("aud")     != ______:  raise Rejected("wrong audience")
exp = claims.get("exp")
if type(exp) is not int or ______:   raise Rejected("expired or no expiry")
```

> [!check]- Answer & Why  
> The blanks are `"pick-list"`, `"warehouse.prod"` and `now >= exp`.
>
> The first two values are constants in the warehouse's own settings. Reading the expected value from the token would compare the sender's claim with the sender's claim. `now >= exp` refuses the token from the expiry second onward.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> A teammate says: "We allow only Ed25519 and HS256, both are strong with 256-bit security levels or close to it, and the header is covered by the signature. Reading `alg` from it is safe." Identify each error.

> [!check]- Answer & Why
>
> - **Strength is not the issue.** HMAC-SHA256 is strong when its key is **secret**. Here the key is a public key, so key length and algorithm strength protect nothing.
> - **The allow-list still offers a choice.** The sender selects the path where the verifying key can also forge.
> - **"Covered by the signature" comes too late.** The header selects the check before anything has been verified. On the HMAC path, an Ed25519 signature is never checked at all.
>
> The fix is to pin one algorithm with one key, then compare the header with the expected value.

> [!question] Apply it to a new system  
> A build server signs two kinds of tokens with **the same key**: a `build-report` after every build, including failed ones, and a `deploy-approval` only after all checks pass. Staging and production each run a deployer.
>
> 
>
```python
ALLOWED = {"Ed25519", "HS256"}

def handle_deploy(token):
    header, claims, signed, sig = parse(token)   # decodes only, checks nothing
    if header["alg"] not in ALLOWED:
        raise Rejected("bad alg")
    verify(header["alg"], BUILD_PUBLIC_BYTES, sig, signed)   # raises if invalid
    if claims["exp"] <= time.time():
        raise Rejected("expired")
    if claims["aud"] != "deployer":   # staging and production share this name
        raise Rejected("wrong audience")
    deploy(claims["artifact_sha256"])
```
>
> List each way a wrong deployment can happen. Then specify the token and the production verifier.

> [!check]- Answer & Why  
> **Flaws**
>
| Flaw | Consequence |
| --- | --- |
| Sender chooses `alg` | An HMAC forgery keyed with the public bytes deploys any artifact hash |
| No `purpose` check | A report for a **failed** build can pass as an approval, if its other fields fit |
| Shared audience name | A staging approval deploys to production |
| No single-use record | An old, unexpired approval can roll production back to a vulnerable build |
>
> **Specification**
>
> - Header: exactly `{"alg": "Ed25519"}`.
> - Claims: `purpose = "deploy-approval"`, `aud = "deployer.prod"`, a short `exp`, a unique `id`, and `artifact_sha256`.
> - Verifier settings: Ed25519, one pinned public key, expected purpose, and its own name.
> - Accept only if the signature, header, purpose, audience and expiry all pass, then claim the `id` atomically before deploying.
> - Hash the artifact actually fetched and require it to equal `artifact_sha256`. The signature covers the hash, so unchecked file bytes are not authenticated.
> - Use separate signing keys for reports and approvals, and for staging and production approvals. A mistake in one check or a theft of one key then reaches less.

### Retention Anchors

**Core primitives**

- **Token:** `header.body.signature`, verified over the received characters.
- **Pinning:** the verifier fixes the algorithm **and** the key.
- **Binding:** `purpose` says what, `aud` says who, `exp` says until when, and `id` supports "once."

**Causal edges**

- Sender chooses the algorithm → a public key can become an HMAC secret → forgery.
- Sender supplies the key → the signature proves only possession of the sender's own key.
- No purpose or audience check → a genuine signature is accepted in the wrong place.
- No ID record → a genuine, unexpired token works again.

**Boundary conditions**

- Signed claims are readable by anyone holding the token. Signing does not provide confidentiality.
- Purpose and audience protect only the verifiers that check them.
- If you tolerate small clock differences, keep each used ID at least as long as the token can still be accepted.
- Record the signed `id`, not the token string.
- With a library, confirm that you can set the algorithm, key and audience yourself and require an expiry.
- Everything here assumes the private key stays private and the verifier holds the right public key. **Next:** publishing, rotating and revoking message keys.
