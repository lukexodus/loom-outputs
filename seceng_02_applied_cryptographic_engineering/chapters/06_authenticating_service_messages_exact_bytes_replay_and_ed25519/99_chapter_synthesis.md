## Chapter 6 Synthesis: Authenticating Service Messages: Exact Bytes, Replay, and Ed25519

A receiver has to answer four separate questions: **Who could have made this? Is it exactly what they made? Is it meant for me, now? Have I already done it?** Passing one does not answer the others.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    T["Trust choice: may the verifier create messages?"]
    T -->|"Yes, acceptable"| M["MAC: shared secret key"]
    T -->|"No"| S["Ed25519: private signs, public verifies"]

    L["Key lifecycle: add, switch, wait, remove"] --> K["Your key table: key, algorithm, sender"]
    E["Key stolen: block, replace, resend, review"] --> K
    M --> K
    S --> K

    A["Raw bytes arrive"] --> B["Key ID selects a row in your table"]
    K --> B
    B --> C{"Tag or signature valid over exact bytes?"}
    C -->|"No"| R["Reject: no write, no action"]
    C -->|"Yes"| D["Parse the same bytes once, strictly"]
    D --> F{"Sender, purpose, audience and time all correct?"}
    F -->|"No"| R
    F -->|"Yes"| G{"Atomic claim of sender and message ID"}
    G -->|"Already claimed"| H["No second effect"]
    G -->|"New"| I["Claim and effect commit together"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use or rely on the first for | Use or rely on the second for | What breaks if you confuse them |
| --- | --- | --- | --- |
| **MAC** vs **signature** | Parties that may both create messages | Verifiers that must not be able to create them | A compromised verifier with a MAC key can forge |
| **Authentic** vs **fresh** | Who made it and whether it changed | Whether it is recent and unused | A copied valid message runs again |
| **Time window** vs **ID claim** | Rejecting old messages | Rejecting repeats, including recent ones | Copies inside the window succeed |
| **Raw bytes** vs **re-serialized JSON** | Verification and parsing | Neither, for checking a received tag | Honest messages fail, or different readers see different things |
| **Framed fields** vs **joined strings** | Unambiguous tag input | Never safe for variable-length fields | Characters move across a field boundary |
| **Key ID** vs **trusted key** | Selecting a row | Actually verifying | The sender gets to choose what you trust |
| **Purpose** vs **audience** | What the message is for | Who should accept it | A genuine message is used for the wrong action or service |
| **Planned rotation** vs **emergency revocation** | Replacing a healthy key with overlap | Cutting off a stolen key at once | Overlap keeps the thief's signatures valid |
| **HTTPS** vs **message signature** | Protecting one connection in transit | Proving authorship after storage or forwarding | A trusted connection is mistaken for a trusted author |

### Interleaved Practice Set

> [!question] 1. Review this handler
>
> 
>
```python
def handle(headers, raw):
    msg = json.loads(raw)
    if msg["id"] in seen:
        return 200
    seen.add(msg["id"])
    canonical = json.dumps(msg, sort_keys=True).encode()
    public_key = keys[headers["key-id"]]
    try:
        public_key.verify(bytes.fromhex(headers["signature"]), canonical)
    except InvalidSignature:
        return 401
    apply_credit(msg["account"], msg["amount"])
    return 200
```
>
> Find at least three defects. For each, say what can go wrong.

> [!check]- Answer & Why
>
> - **State is written before verification.** A forger can send a bad signature with a future ID. The genuine message is later dropped as a duplicate.
> - **The verified bytes are not the received bytes.** An honest sender with different spacing or key order is rejected. The parser also reads input that nobody has authenticated yet.
> - **The replay check is not atomic.** Two copies arriving together can both pass the check.
> - **The claim and effect are separate.** If `apply_credit` fails, the retry is treated as done and the credit is lost.
> - **The memory is weak.** An in-process `seen` set disappears on restart, is not shared between instances, and ignores the sender.
> - **Bad headers crash the handler.** An unknown key ID or invalid hex raises an uncaught error instead of a clean refusal.
> - **Nothing binds the signer to the request.** There is no check that this key's owner may credit this account, and no purpose, audience or time check.
>
> **Repair order:** look up the key (refuse if unknown or revoked), verify `raw`, parse `raw` strictly, check the bindings, then claim the ID and apply the credit in one transaction.

> [!question] 2. One compromised partner  
> A payments service and five partners all share one HMAC key. Partner C is compromised.
>
> 1. What can the attacker now do?
> 2. You switch to Ed25519, with only the payments service holding the private key. What is fixed, and what still needs a defence?

> [!check]- Answer & Why
>
> 1. The attacker can create messages that **every holder of that key** accepts, including messages that appear to come from the payments service. The tag cannot show which holder made it.
> 2. **Fixed:** partners hold only the public key, so compromising C gives no signing power.
>
> **Still needed:**
>
> - C can forward a genuine event meant for C to partner A. A must check a signed **audience**.
> - Genuine events can still be repeated, so each partner needs a time check and an atomic ID claim.
> - The signature hides nothing. C's attacker can read whatever C receives.
>
> A separate HMAC key per partner would also contain the damage to C's link. It still would not give verify-only power: C could create tags that look valid on that link.

> [!question] 3. Two different timers  
> A sender retries a delivery for up to 24 hours. Each attempt keeps the **same message ID** but gets a fresh timestamp and a new signature from the current key. The receiver accepts timestamps up to 5 minutes old. Assume the clocks agree.
>
> The sender switches keys at 10:00, but one lagging instance makes its last old-key signature at 10:07.
>
> 1. How long must the receiver remember an ID?
> 2. When is the earliest the old public key can be removed?
> 3. What changes if you learn at 10:07 that the old key was stolen?

> [!check]- Answer & Why
>
> 1. **At least 24 hours 5 minutes.** A retry signed at the 24-hour mark is still acceptable for 5 more minutes. The 5-minute window alone is far too short.
> 2. **10:12**, which is 10:07 plus the 5-minute window. A real system adds a safety margin. The timer starts at the last old signature, not at 10:00.
> 3. **Block the old key immediately**, with no overlap. Replace it, resend legitimate messages under the new key, and review what was accepted while the thief could sign. A thief can write any timestamp, so the window offers no protection.
>
> The ID memory survives the key change because it is keyed on sender and message ID, not on signature or key.

> [!question] 4. The green test  
> A receiver computes its tag over `(account + amount).encode()` and compares with `==`. The only test sends a valid message and expects acceptance. A genuine message has account `"41"` and amount `"1900"`.
>
> 1. Produce a changed message with the same tag, without knowing the key.
> 2. What would you change, and which tests would you add?

> [!check]- Answer & Why
>
> 1. Send account `"411"` and amount `"900"`. Both versions join to `411900`, so the original tag still verifies. The attacker only moved the field boundary.
> 2. **Changes:**
>    - Tag the raw received body, or frame every field with its length under a fixed label.
>    - Cover everything that steers behaviour, such as method, path and action.
>    - Compare with `hmac.compare_digest`.
>
> **Tests:** keep the accepted control. Add the shifted boundary, a changed path, a wrong tag, a stale timestamp and a repeated ID. In each refusal test, only one check should have a reason to refuse. Constant-time comparison needs code review, because an ordinary accept or reject test will not reveal the difference.

### Novel Transfer Challenge

> [!question] The offline irrigation controller  
> A farm cooperative controls water valves that have no network connection. The office creates a command such as "run zone 3 for 20 minutes." A technician carries it to the controller on a phone that you do **not** trust.
>
> Some controllers are visited only once a month. A power cut can reset a controller's clock. Anyone with physical access might open a controller and read its stored data.
>
> Design the command check. Cover:
>
> 1. MAC or signature?
> 2. What must the command bind?
> 3. How do you stop a second run, including when power fails during watering?
> 4. How do you rotate or revoke the office key?
> 5. What can your design **not** guarantee?

> [!check]- Answer & Why  
> **1. Signature.** A controller can be opened. If it holds only a public key, reading its data gives no power to create commands. An attacker who can *change* its data could still replace the trusted key, so the stored key needs protection from writes.
>
> **2. Bindings.** Sign the exact command bytes, including purpose, controller ID (audience), zone, duration, command ID and expiry. Pin Ed25519 and the key in the controller. The phone only carries the bytes.
>
> **3. Repeats.** Store used command IDs in storage that survives power loss. A database transaction cannot include a physical valve, so you must choose:
>
> - **Claim, then water:** a power cut may cause too little water, but no repeat run.
> - **Water, then claim:** a power cut may cause the same command to run again.
>
> Claim first if over-watering is the greater harm, and report incomplete runs so the office can issue a new command.
>
> **Time.** After a clock reset, the controller cannot judge expiry. It should refuse expiring commands until the time is restored from a trusted source. The phone's clock is not one.
>
> **4. Keys.**
>
> - **Planned:** add the new public key through a trusted path, confirm that **every** controller has it, switch signing, wait out old commands, then remove the old key. The slowest visit sets the pace.
> - **A new key arriving by phone** must be authenticated by something the controller already trusts.
> - **Emergency:** block the old key at each controller as soon as the block can reach it, replace it, reissue commands and review logs.
>
> **5. Limits.**
>
> - An offline controller cannot learn of a theft until an authenticated update arrives, so revocation might take a month or longer.
> - The signature cannot make the technician deliver a command, or deliver it promptly.
> - It cannot prove that water actually flowed.
> - It does not hide the command from the phone.
>
> A strong answer states these limits instead of claiming that signing solves them.
